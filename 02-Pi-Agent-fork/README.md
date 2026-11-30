# 实践课 2：小组组织建仓与 Pi Agent 源码分析

本报告以小组仓库 `liushuchang1/pi-hunnu-2026` 的提交 `71dca871bc80b6bc97be37f0ca3189399d651fff` 为分析版本。构建顺序、模块功能和依赖关系依据该版本的 `package.json`、模块说明及源码整理；构建过程的描述是静态分析，并非本机运行构建的结果。

## 1. 基本信息与源码获取

- GitHub 登录名：`jully-91`
- 小组组织仓库：https://github.com/liushuchang1/pi-hunnu-2026
- 实际 clone 地址：`https://github.com/liushuchang1/pi-hunnu-2026.git`
- 本地目录：`D:\pi-agent\pi-hunnu-2026`
- 当前分支：`main`
- 本地分析所用提交：`71dca871bc80b6bc97be37f0ca3189399d651fff`
- 个人报告仓库：[jully-91/pi-agent-report](https://github.com/jully-91/pi-agent-report)

### 1.1 小组组织仓库

截图显示仓库位于小组组织 `liushuchang1`，名称为 `pi-hunnu-2026`。页面显示的上游名称为 `earendil-works/pi`；仅凭这张页面截图，无法确认建仓时是否从课程仓库的 Fork 页面进入，这一点需要由负责建仓的组长核对。

![小组组织内的代码仓库](images/S0-organization-repo.png)

### 1.2 本人克隆后的仓库信息

我在 `D:\pi-agent\pi-hunnu-2026` 检查了工作目录、`git remote -v`、当前分支、完整提交编号和 `git status --short`。截图中 `origin` 指向小组组织仓库，分支为 `main`，状态命令没有列出改动。报告中记录的完整提交编号与截图一致。提交 Issue 时，实际 clone 地址须以普通 URL 文本写出：

https://github.com/liushuchang1/pi-hunnu-2026.git

![S1：本地目录、origin、分支、提交编号与工作区状态](images/S1-repository-info.png)

### 1.3 本地源码目录

本地根目录有 `package.json`、`packages/` 等文件和文件夹；`packages/` 下的目录见第二张图。后面的构建顺序和模块表以本地这个提交为准。

![本地源码根目录](images/S2-local-repo-root.png)

![本地 packages 目录与当前模块名称](images/S3-packages-tree.png)

## 2. 模块分析

### 2.1 根目录构建顺序

根目录 `package.json` 的 `workspaces` 包含 `packages/*` 及部分嵌套包；其 `build` 脚本按以下顺序执行各包的 `npm run build`：

`chord → tui → telemetry → ai → agent → session-backends/sqlite-node → protocol → client → server → coding-agent`

这些包的 TypeScript 构建配置主要是各自的 `tsconfig.build.json`，继承根目录的 `tsconfig.base.json`，把 `src/` 编译到各包的 `dist/`。根配置启用类型声明和源码映射；具体输出以各包脚本为准。根目录还另有 `build:offline`，与普通 `build` 的主要区别是 `ai` 使用 `build:offline`，跳过在线模型生成步骤。

### 2.2 模块分析表

下表的“直接依赖”取自对应包 `package.json` 的 `dependencies`；开发依赖单独标注。`tsgo` 行的主要构建产物是 `dist/` 下的 JavaScript、类型声明和映射文件。

| 当前模块 | 主要功能 | 本模块 `build` 与产物 | 直接依赖的内部包 | 依据 |
| --- | --- | --- | --- | --- |
| `telemetry` | 提供遥测上下文、跨度接口与类型化 schema 工具，不绑定特定监控后端。 | `tsgo -p tsconfig.build.json`；生成 `dist/`。 | 无 | `packages/telemetry/README.md`、`package.json`、`tsconfig.build.json` |
| `chord` | 提供插件组合、服务、复制状态和远程服务边界。 | `tsgo -p tsconfig.build.json`；生成 `dist/`。 | 无 | `packages/chord/README.md`、`package.json`、`src/index.ts` |
| `tui` | 提供终端界面组件和差量渲染，供交互式命令行使用。 | `tsgo -p tsconfig.build.json`；生成 `dist/`。 | 无 | `packages/tui/README.md`、`package.json`、`src/index.ts` |
| `ai` | 封装多模型和提供方的 LLM 接口、认证、用量统计等。 | 先生成模型数据，再校验、编译，并复制提供方数据到 `dist/providers/data`。 | `telemetry` | `packages/ai/README.md`、`package.json`、`tsconfig.build.json` |
| `agent` | 实现带状态、工具调用、事件流和会话能力的通用 Agent 核心。 | `tsgo -p tsconfig.build.json`；生成 `dist/`。 | `chord`、`ai`、`telemetry` | `packages/agent/README.md`、`package.json`、`src/index.ts` |
| `session-backends/sqlite-node` | 为 Agent 会话提供 Node SQLite 存储后端。 | `tsgo` 编译到 `dist/`，再复制 SQLite migration 文件。 | `ai`、`agent` | `packages/session-backends/sqlite-node/README.md`、`package.json`、`scripts/copy-migrations.mjs` |
| `protocol` | 定义远程会话的路由信封、CBOR 编码和字节流分帧。 | `tsgo -p tsconfig.build.json`；生成 `dist/`。 | `chord` | `packages/protocol/README.md`、`package.json`、`src/index.ts` |
| `client` | 提供基于协议的远程 Pi 客户端及可替换的字节传输接口。 | `tsgo -p tsconfig.build.json`；生成 `dist/`。 | `chord`、`protocol` | `packages/client/README.md`、`package.json`、`src/index.ts` |
| `server` | 提供实验性服务端，实现会话路由与多端连接。 | `tsgo -p tsconfig.build.json`；生成 `dist/`。 | `chord`、`agent`、`protocol` | `packages/server/README.md`、`package.json`、`src/index.ts` |
| `coding-agent` | 提供面向编程任务的 CLI、工具、会话管理和交互模式。 | 先编译与复制资源，再用 `esbuild` 在 `dist/bundle/` 生成打包入口。 | 运行依赖：`chord`、`agent`、`ai`、`tui`；开发依赖：`client`、`protocol`、`server` | `packages/coding-agent/README.md`、`package.json`、`tsconfig.build.json`、`scripts/build-coding-agent-bundle.mjs` |
| `evals` | 放置评估运行与测试工具。 | 没有 `build` 脚本；有 `eval`、`test` 脚本，也不在根目录 `build` 顺序中。 | 无运行依赖；开发依赖：`ai`、`coding-agent` | `packages/evals/package.json`、`scripts/run-evals.mjs` |

### 2.3 与题目模块清单的差异

当前小组仓库与题目列出的模块目录有差异。题目列出的 `schema`、`codemode`、`mcp`、`durable`、`env`，在本次提交的 `packages/` 中没有对应的独立顶层包，也没有这些名称的包 `package.json`。因此不能为它们编造独立 `build` 脚本或包依赖。当前根目录 `build` 实际还包含 `session-backends/sqlite-node`、`protocol`、`client`、`server` 四个构建包；另有 `evals` 包，但它没有 `build` 脚本。`telemetry` 的 README 提到类型化 schema 工具，这不等于存在独立的 `schema` 包。以下图表按本地实际代码绘制，并如实标出缺少的独立模块。

### 2.4 模块层级、依赖关系图与图源

层级按作用划分：基础能力（`chord`、`tui`、`telemetry`）；模型与 Agent 核心（`ai`、`agent`）；会话存储与远程通信（SQLite 后端、`protocol`、`client`、`server`）；面向用户的编程代理入口（`coding-agent`）。`evals` 是根构建顺序之外的评估工具。箭头表示“使用方 → 被依赖方”；紫色实线和方框为 `dependencies`，珊瑚红虚线和方框为 `devDependencies`。图下方注明当前提交中未发现的独立包，因此没有为它们推测依赖边。

![Pi Agent 模块直接依赖关系图](images/dependency.png)

图片按各模块的直接依赖逐行排列，避免交叉线遮挡；同名模块在不同行重复出现，表示不同使用方依赖同一个模块。本图依据当前 fork 的各模块 `package.json` 整理，提供 [可编辑 Visio 文件](images/dependency.vsdx) 作为图源。

## 3. 三个问题的回答

### 3.1 根目录与子模块的 `npm run build` 分别执行什么？

在根目录运行时，npm 读取根目录 `package.json` 的 `scripts.build`，依次进入 10 个包执行各包的构建脚本。进入某个子包运行时，npm 读取该包自己的 `package.json`：大多数包调用 `tsgo -p tsconfig.build.json`，依据子包配置编译 `src/` 并写入 `dist/`。`ai` 还生成和校验模型数据、复制提供方数据；SQLite 后端还复制 migration 文件；`coding-agent` 还复制界面资源并执行打包脚本。依据：根目录及各包的 `package.json`、`tsconfig.build.json`、相关脚本文件。

### 3.2 构建顺序与依赖有什么关系？相邻包一定互相依赖吗？

依赖方通常要在其内部依赖产出类型声明和 JS 后构建。例如 `ai` 在 `telemetry` 后、`agent` 在 `ai` 后、`client` 在 `protocol` 后、`coding-agent` 最后。相邻构建不一定直接依赖：根脚本先构建 `chord` 再构建 `tui`，但两个包的 `package.json` 都没有指向对方的内部包依赖。根脚本给的是满足这些依赖的一个执行顺序，不是“每个包依赖前一个包”的链。

### 3.3 一条至少三个模块的依赖路径如何分工？

`coding-agent → agent → ai → telemetry` 是一条由 `package.json` 直接依赖连接的路径。`coding-agent` 提供用户使用的编程 CLI 和工具；`agent` 管理带状态的代理执行、工具调用与事件；`ai` 负责调用模型及管理提供方；`telemetry` 提供不绑定监控后端的观测接口。这四层把交互入口、代理流程、模型调用和遥测契约分开。

## 4. 本人重点分析的两个模块

我重点分析 `ai` 和 `tui`：前者处理模型调用与提供方适配，后者处理终端界面的组件与渲染。以下结论结合两个模块的配置、说明和具体源码位置得出。

### 4.1 `ai`：模型调用与提供方适配

`ai` 向上层提供统一的模型调用接口。在 `packages/ai/src/models.ts` 中，`ModelsImpl.stream()` 先确认所选模型的提供方，再解析认证信息，最后调用相应提供方的 `stream()`；`complete()` 则等待流式请求的最终结果。这样，使用它的模块可以通过同一组接口调用不同提供方，而认证和请求分发留在 `ai` 内处理。`src/index.ts` 汇总导出模型、认证、消息类型等公共接口。

`packages/ai/package.json` 中的普通 `build` 先运行 `generate-models`，再运行 `build:offline`。后者依次检查模型数据、用 `tsgo -p tsconfig.build.json` 编译 TypeScript，并把 `src/providers/data` 复制到 `dist/providers/data`。`tsconfig.build.json` 指定从 `src/` 编译到 `dist/`。从该包的 `dependencies` 看，本地版本直接依赖的内部模块是 `telemetry`；其他列出的 SDK 属于外部依赖。

**核对位置：**`packages/ai/README.md`、`package.json`、`tsconfig.build.json`、`src/index.ts`、`src/models.ts`（尤其是 `stream()`、`complete()`）。

下面的编辑器截图展示了本地源码 `packages/ai/src/models.ts` 第 672—693 行：`stream()` 选择提供方、应用认证并调用提供方的 `stream()`；`complete()` 复用流式调用获取结果。

![ai 模块的 stream 与 complete 源码截图](images/S4-ai-models-code.png)

### 4.2 `tui`：终端交互与差量渲染

`tui` 提供终端界面的组件和渲染能力。`packages/tui/src/index.ts` 导出了文本、输入框、编辑器、Markdown 展示等组件，也导出了 `TuiMainScreen` 和 `TuiAltScreen`。在 `src/tui-main-screen.ts` 中，主屏幕渲染器保存上一次渲染的 `previousLines`，再与新生成的行逐行比较，找出变化范围；这说明它可以针对变化区域更新终端画面，而不必每次把整个界面重新输出。

`packages/tui/package.json` 的普通 `build` 只执行 `tsgo -p tsconfig.build.json`，构建产物写入 `dist/`。文件中另有不同平台的原生构建脚本，但它们不属于普通 `build` 命令。该包的普通依赖只有外部库 `get-east-asian-width`、`marked`，没有直接依赖本仓库的其他内部模块；`coding-agent` 的 `package.json` 则把 `tui` 列为依赖，说明终端界面能力会被上层应用使用。

**核对位置：**`packages/tui/README.md`、`package.json`、`tsconfig.build.json`、`src/index.ts`、`src/tui-main-screen.ts`（尤其是 `previousLines` 与变化行比较逻辑）。

下面的编辑器截图展示了本地源码 `packages/tui/src/tui-main-screen.ts` 第 362—390 行。代码逐行比较 `newLines` 与 `previousLines`，记录变化的首尾位置。

![tui 模块比较新旧画面的源码截图](images/S5-tui-diff-code.png)

## 5. 总结与资料

根目录 `build` 给出各包的构建顺序，模块 `package.json` 则说明各包的直接依赖；两者需要结合阅读，不能把构建顺序当作逐项依赖链。以 `coding-agent → agent → ai → telemetry` 为例，可以从配置中找到每一条直接依赖，并从源码和模块说明中理解交互入口、Agent 执行、模型调用与遥测接口的分工。

我重点查看的 `ai` 在调用提供方前统一处理认证和请求参数；`tui` 则比较新旧行内容，确定需要重绘的范围。报告中的源码截图分别对应这两个判断。依赖图的 PNG 与可编辑 Visio 文件均放在 `images/`，与其他截图使用相对路径引用。

本报告的构建产物说明依据脚本和配置，未附本机执行 `npm run build` 的日志。小组仓库的 Fork 来源也不能仅由当前仓库页面截图确认，仍需由组长核对建仓记录。

资料：[课程作业说明](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/02-Pi-Agent-fork.md)、[小组源码仓库](https://github.com/liushuchang1/pi-hunnu-2026)、[本次分析的源码提交](https://github.com/liushuchang1/pi-hunnu-2026/tree/71dca871bc80b6bc97be37f0ca3189399d651fff)。
