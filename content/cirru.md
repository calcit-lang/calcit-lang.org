### 结构化源码与 AI Agent

Calcit 的源码 Snapshot 用 Cirru EDN 保存。它不是让 Agent 猜缩进并批量改写的大文本：先查询真实 definition 和 AST path，再通过结构化命令修改，最后运行默认严格检查与目标测试。源 AST、宏展开后的 core 和生成 JavaScript 是不同层次，只有源树是应用的可写边界。

在项目根目录确认版本与配置：

```bash
calcit --version
calcit query config
calcit docs agents --contract
```

首次使用或需要完整上下文时读取 `calcit docs agents --full`。CLI 版本应匹配 `deps.cirru :calcit-version`；不要为绕过写入门禁删除版本声明。

一次性验证表达式、类型推导或宏展开时，用 `calcit eval --dep ./ '<expr>'` 显式挂载当前项目定义（不自动执行项目 `init-fn`，位置参数 `calcit calcit.cirru eval ...` 不会自动加载项目上下文）；编写可复用的命令行工具脚本时，用单文件 Snapshot 脚本 `calcit --script <file.cirru> <args...>`（通过 `calcit init --script` 创建带 `#!/usr/bin/env -S calcit --script` shebang 的可执行 Snapshot，静默运行时横幅并将参数原样传给 `get-args`，同时保留完整的 `query`、`edit`、`tree`、`test` 与 `--check-only` 支持）。

`calcit edit format` 按单一事实来源收敛 Snapshot 元数据：入口已声明 `:target` 且运行模式与默认推导一致（`:browser` / `:node` 推导为 `:js`，`:native` / `:wasm` 推导为 `:native`）时省略冗余 `:mode`；同级存在 `deps.cirru` 时自动精简已被 `:dependencies` 覆盖的外部 `:modules`（保留本地 `./*.cirru`、自定义子入口、`:dev-dependencies` 及独立脚本的 `<owner>/<repo>@<ref>` 版本坐标）；所有结构化写回命令均保留文件首行 `#!` shebang 与可执行权限位（收敛后的 Snapshot 需 Calcit >= 0.76.0 读取）。

一个小步工作流（下面的 target 和 path 都是占位符，必须从查询结果替换）：

```bash
calcit query ns
calcit query defs <namespace>
calcit query def <ns/def1> <ns/def2>
calcit query schema <ns/def1> <ns/def2>
calcit query context <namespace/definition> --format edn
calcit query type-at <namespace/definition> --all-bindings
calcit query search '<leaf>' --source project --ns '<namespace>' --exact
calcit query refs '<namespace/Type:field>' --summary-only
calcit query refs '<namespace/definition>' --transitive --max-depth 3
calcit tree show <namespace/definition> --path '<path>' --expanded
calcit tree replace <namespace/definition> --path '<path>' --input-format cirru --code 'quote <node>'
calcit edit rename '<namespace/Type:field>' --to '<new-field>' --dry-run --verify
calcit --check-only --all-defs --include-tests --include-schemas
calcit analyze typed-ir --summary-only
calcit test <namespace/definition> --entry <entry> --backend native --require-match
calcit ir --sources-only --emit-path <dir>
```

其中 `query def` 和 `query schema` 支持单次批量查询多个定义；`query refs` 查找全项目对定义、名义类型、struct 字段、enum 变体或 trait 方法的语义引用，加 `--transitive`（可选 `--max-depth <n>`）可按宽度优先展开多跳反向引用链，汇总上游调用方、受影响的 `:entries` 与附带的 `:tests`；`edit rename` 按语义跨命名空间重命名定义、名义类型、struct 字段或 enum 变体，并支持 `--dry-run` 与 `--verify` / `--verify-tests`；`query type-at --all-bindings` 一次性输出定义内全部参数、局部绑定与返回值的静态类型；`tree show --expanded` 同时展示源树和宏展开结果；`--check-only --include-schemas` 会在诊断中附带相关定义的签名 schema，附加 `--include-tests` 可在静态检查阶段一并校验项目 `:tests` 代码块（按后端标签与入口目标上下文检查，不污染磁盘缓存）；`analyze typed-ir --summary-only` 输出 Typed Core IR 静态核心与 Perceus 复用概览；面向阅读工具或外部分析导出源码与静态元数据时可用 `calcit ir --sources-only --emit-path <dir>`，其 `:sources` 包含定义级依赖与调用/反向引用索引（`:deps`、`:calls`、`:callers`、`:referenced-by`）。`calcit test` 支持 `--backend native|js|wasm|all` 跨后端回放定义附带的 `:tests`，多入口 Snapshot 或传入 `--entry <name>` 时按入口可达命名空间与声明 `:target` 自动过滤并输出 `entry-scope` / `target-scope` / `explicit-filter` / `backend` 排除摘要；只有定义确实包含 `:tests` 时才能用最后一条作为测试证明，空选择不应算成功。JS 项目在 `:js-ffi` 适配边界优先使用 `defexternal`、`defexternal-union`、`to-js-dict`（配合 `calcit.core/JsDictScalar`）与 `JsPromise T` + `calcit.js/js-await`，并结合 `calcit js`、打包与宿主测试完成验证。文档和示例同样需要验证，不应只看生成目录是否存在。

人类输出用 Markdown 区分代码与说明；需要自动分支时，优先显式使用 `--format edn` 保留 Tag、Symbol 等数据语义，只有 JSON-only 工具才选 `--format json`。格式支持以子命令 `--help` 为准。

连续编辑用 `cursor`；同一 Snapshot 的写入必须串行，多步原子修改用 `edit apply`（或 `edit transaction`）配合 `--expect-revision`、`--dry-run` 与 `--verify` / `--verify-tests`，在落盘前完成内存级类型检查和受影响测试。CLI 间共享 `.calcit/cache/` 增量磁盘预处理缓存（覆盖外部依赖与未改动项目命名空间，必要时设 `CALCIT_NO_DISK_CACHE=1` 禁用）。不要把 preview、cursor 标记或生成 JS 写回源码，也不要修改依赖缓存。

升级项目先审阅 `calcit fix --workflow strict --verify` 或 `calcit fix --preset surface-latest-v2 --format edn` 的建议，再按同一 scope 和 revision 应用；不能把猜测的类型、默认值或 `unsafe-coerce` 当作自动修复。函数和 `let` body 可以直接顺序包含多个表达式，返回最后一项，不需要为了类型推断额外包 `do`。

诊断速查与模块/API 文档也能从 CLI 直接查询，减少搬运过期文档：

```bash
calcit docs error E_CALL_ARGUMENT_UNPROVEN
calcit docs search 'typed dispatch' --all
calcit docs remote-libs readme respo.calcit --file docs/Respo-Agent.md --full
calcit query type Option --compact --filter flatten
```

更完整的规范见 [Calcit Agent 指南](https://repo.calcit-lang.org/calcit/docs/CalcitAgent.md)。
