Calcit 是以结构化源码为基础的类型化函数式语言，主要用于 JavaScript 应用，也支持 native 脚本。Cirru 提供面向人类的语法，`calcit.cirru` 用 Cirru EDN 保存可查询、可精确修改的程序树；宏展开、类型推断和后端 lowering 由编译器完成，不需要应用维护生成代码。

`Struct` 和 `Enum` 表达领域模型，`Option` 表达缺失，`Result` 表达失败。traits 和方法用于复用能力；集合保持不可变。类型检查默认严格，但外部数据仍需在边界验证：声明类型不等于证明 JavaScript 实现正确，也不等于验证任意运行时对象。

## 安装与运行

本网站示例以 Calcit **0.78.0** 和 `@calcit/procs` **0.78.0** 验证；升级前请查看 [发布说明](https://github.com/calcit-lang/calcit/releases)。开发分支可能包含尚未发布的 API 或更严格的规则；升级应用时应同时审阅编译器、运行时和模块版本。

```bash
cargo install calcit --version 0.78.0 --locked
cargo install calcit-caps --version 0.2.1 --locked
```

资源不足的 Linux 机器可优先使用 [GitHub Releases](https://github.com/calcit-lang/calcit/releases) 的预编译文件，包括 Ubuntu 22.04 的无 WASM 版本；选择匹配系统与架构的文件，不需要本机编译完整工具链。

已有项目应先安装与其 `deps.cirru` 中声明版本一致的 Calcit 和 `@calcit/procs`；本网站使用的 0.78.0 不会自动替代项目的版本要求。在项目目录中安装依赖，再检查或构建：

```bash
caps --strict --ci
calcit --check-only
calcit js
```

`calcit` 根据 Snapshot entry 单次运行或生成目标，`calcit -w` 显式开启 watch。JS 项目还需要匹配的 `@calcit/procs` 和 Node.js；Vite 等工具负责打包和开发服务。

单文件 Snapshot 也可直接作为独立脚本运行，并保留完整的结构化 `query` / `edit` / `tree` / `test` 工具链：

```bash
calcit init --script hello.cirru
./hello.cirru --env prod -n 3
calcit --script hello.cirru -- --help
calcit -q calcit.cirru -- --env prod
```

`calcit init --script` 生成带 `#!/usr/bin/env -S calcit --script` shebang 与可执行权限的紧凑 Snapshot，所有结构化编辑与 `calcit edit format` 写回均保留首行 shebang 和文件权限位。`--script` 自动隐含 `-q` / `--quiet`（静默 stderr 启动与耗时横幅，保留诊断和脚本 `eprintln` 输出），并将脚本路径后的全部参数原样传给 `get-args`；普通直接运行可用 `--` 透传参数。独立 Snapshot 可在 `:modules` 中直接写版本坐标 `<owner>/<repo>@<ref>` 从全局缓存 `~/.config/calcit/module-caches/`（由 `caps download` 预拉取）或全局模块目录 `~/.config/calcit/modules/` 解析依赖。Native、JavaScript 与 WASI 0.3 共享一致的脚本宿主原语：`cwd`、`env-map`、`stdin-tty?`、`stdout-tty?` 和 `read-stdin-line`。

## 不可变数据与类型推断

下面的例子放进项目的 `calcit.cirru` 定义即可使用，网站 CI 通过 `calcit docs check-md` 检查这些 Cirru 代码块。集合参数在前，函数参数在后：

```cirru
let
    total $ -> (range 100)
      map $ fn (x) (* x x)
      foldl 0 &+
  assert= 328350 total
  println total
```

缺失和失败保留在容器中，通过方法组合，而不是在每一步无条件 unwrap；嵌套的 `Option` 和 `Result` 可以直接用 `.flatten` 展平：

```cirru
let
    values $ [] 10 20
  assert= (Option :some 20) $ values.get 1
  assert= (Option :none) $ values.get 2
  assert= 0 $ (values.get 2).unwrap-or 0
  assert= (Option :some 20) $ (Option :some (Option :some 20)).flatten
  assert= true $ (parse-float |not-a-number).err?
```

核心集合和字符串方法覆盖常见的数据转换与集合关系，无需手写样板循环：

- `List`：`.chunks`、`.zip`、`.unzip`、`.enumerate`、`.find-map`、`.partition`、`.frequencies`、`.distinct`、`.take-while`、`.drop-while`
- `Map`：`.map-values`、`.filter-values`、`.merge-with`、`.filter-keys`、`.map-keys`、`.pick`、`.omit`
- `Set`：`.subset?`、`.superset?`、`.disjoint?`、`.symmetric-difference`
- `String`：`.repeat`、`.split-once`；`Option` / `Result`：`.flatten`

```cirru
let
    xs $ [] 1 2 2 3 4
    m $ {} (:a 1) (:b 2) (:c 3)
    s1 $ #{} 1 2
    s2 $ #{} 2 3
  assert= ([] 1 2 3 4) (.distinct xs)
  assert= ([] ([] 1 2) ([] 3 4)) $ .chunks ([] 1 2 3 4) 2
  assert= ({} (:a 10) (:b 20)) $ -> m (.pick ([] :a :b)) (.map-values (fn (v) (* v 10)))
  assert= (#{} 1 3) $ s1.symmetric-difference s2
  assert= |abab $ .repeat |ab 2
  assert= (Option :some ([] |k |v=1)) $ .split-once |k=v=1 |=
```

如果一个值只可能来自几种已知类型，可用 `defunion` 声明成员，例如 `defunion CssValue Number String`。内置的 `CirruNode` 也是联合类型，由字符串叶子和递归列表组成。`match` 的分支可以直接使用各成员的具体类型。

```cirru
let
    node $ decode-map-as ([] |add |1 |2) CirruNode
  assert= 3 $ match node
    (String token) (.len token)
    (List children) (.len children)
```

JSON 边界可以用 `try-parse-json-as` 和 `format-json-as` 一步完成类型化解析与序列化；`defstruct` 声明的字段默认值会在类型化解码缺失字段时自动补齐：

```cirru
let
    parsed $ try-parse-json-as |[1,2,3] (List Number)
  assert= (Result :ok ([] 1 2 3)) parsed
  assert= |[1,2,3] $ format-json-as ([] 1 2 3) (List Number)
```

Cirru EDN 边界同样提供对称的编译期受检编解码原语 `format-cirru-edn-as` 与 `try-parse-cirru-edn-as`，在 Native、JavaScript 和 WASI 三端一步完成静态类型往返：`format-cirru-edn-as` 将 `defstruct` 写出为无 `%` 前缀的 `{}` tag-keyed Map（自动省略 `Option :none` 字段）、枚举写出为 `:variant` 或 `(:: :variant ...)`、`Buffer` 写出为紧凑单叶子 `(buf cafe01)`；`try-parse-cirru-edn-as` 同时宽读这套静态标准写法与历史 `%{} 'StructName` / `%:: 'EnumName` 名义存档：

```cirru
defenum SyncMode (:fast) (:retry Number)

defstruct SyncConfig (:host String) (:mode SyncMode)
  :note $ Option String
  :token Buffer

let
    cfg $ SyncConfig :host |127.0.0.1 :mode (SyncMode :retry 3) :note None :token (&buffer 0xca 0xfe 0x01)
    wire $ format-cirru-edn-as cfg SyncConfig
    legacy "|%{} :SyncConfig (:host |127.0.0.1) (:mode (%:: :SyncMode :retry 3)) (:token (buf ca fe 01))"
  assert= "|{} (:host |127.0.0.1) (:mode (:: :retry 3)) (:token (buf cafe01))" wire
  assert= (Result :ok cfg) (try-parse-cirru-edn-as wire SyncConfig)
  assert= (Result :ok cfg) (try-parse-cirru-edn-as legacy SyncConfig)
```

## JavaScript、native 与 WASI

JavaScript 是当前生态的主要目标，生成 ES Modules，适用于浏览器和 Node.js，并结合 Typed Core IR 优化减少运行时包装开销。重复检查和构建会复用 `.calcit/cache/` 下的跨 CLI 增量磁盘预处理缓存（覆盖外部依赖与未改动项目命名空间，可设 `CALCIT_NO_DISK_CACHE=1` 关闭）。需要宿主能力时，优先复用提供精确 schema 的模块；模块内的 JS FFI 实现收拢在 `:js-ffi` feature 的薄适配层中，向业务代码只返回闭合的 `Struct`、`Enum`、`Option` 或 `Result`：

- `defexternal`（配合 `js-cast` / `try-js-cast`）：声明外部宿主对象的字段、方法签名与 `:target`，替代裸 `JsObject` 属性访问。
- `defexternal-union`：声明外部宿主入参或透传联合类型（如 WebGPU `BufferSource`），成员限定为兼容目标的 `defexternal` 或子联合，在 Typed Core IR 与生成 JS 中零包装、零拷贝透传原引用，不用于运行期 `match` 分派。
- `to-js-dict` 与 `calcit.core/JsDictScalar`：面向描述符驱动的 Web/Node API，在编译期校验闭合名义 `defstruct` 并单态生成普通 JS 字典对象（kebab-case 字段名转 camelCase、`Option :none` 自动省略键、`List` 转原生 JS `Array`、实现 `calcit.core/JsDictScalar` 的名义位掩码或枚举经 `.to-js-scalar` 输出标量，静态拒绝 `Dynamic` 与 `Map`）。
- `JsPromise T` 与 `calcit.js/js-await`：表达外部异步宿主 `Promise<T>` 句柄（支持嵌套 `JsNullish`），经 `calcit.js/js-await` 等待后在类型检查与 Typed Core IR 中精确保留结果类型 `T`，可配合 `try-js` 将宿主异常或 rejection 转为 `Result`。

外部 `.js`/`.mjs` 片段只能是单个函数或表达式，不是相对路径互相 import 的独立 ES Module。模块消费者通过正常 Calcit namespace 引用，JS 实现需要独立的宿主测试。

```bash
calcit query context <namespace/definition> --format edn
calcit docs read js-interop.md --full
```

native 适合脚本和显式 FFI；WASM/WASI（基于 Perceus 引用计数与 WASI 0.3.1 Component 预览）提供受限目标，并在 WASI 0.3.1 下对齐了 `FsPath` 文本/字节与目录文件操作（包括 `.read-text`、`.write-text!`、`.read-dir`、`.walk-dir` 及 `.exists?`、`.read-bytes`、`.write-bytes!`、`.create-dir-all!`、`.remove-file!`、`.rename!`），但并不承诺任意 JS、DOM 或 native 模块可直接迁移。只有面向这些目标时才查询对应能力、宿主和构建方式：

```bash
calcit wasm --help
calcit wasi --help
calcit docs read wasm-component-boundary.md --full
```

在线 [WASM Playground](https://repo.calcit-lang.org/calcit-wasm-play/) 用于体验简单片段，不是完整 WASI 业务应用的验收环境。

## 从小应用开始

[Respo Calcit Workflow](https://github.com/calcit-lang/respo-calcit-workflow) 可作为浏览器 UI 起点。需要状态同步时再参考 [Calcium Workflow](https://github.com/Cumulo/calcium-workflow) 的操作、串行 updater 和投影方案；重连、背压及一致性仍是应用需要测试的协议，不是使用 Calcit 就自动获得的保证。
