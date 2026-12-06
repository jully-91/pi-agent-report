# 实践课 2：小组组织建仓与 Pi Agent 源码分析

## 基本信息

| 项目 | 内容 |
| --- | --- |
| 姓名、学号 | 周姝奕；202430224079 |
| GitHub 登录名 | `jully-91` |
| 作业说明 | [实践课 2：小组组织建仓与 Pi Agent 源码阅读](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/02-Pi-Agent-fork.md) |
| 小组代码仓库 | [liushuchang1/pi-hunnu-2026](https://github.com/liushuchang1/pi-hunnu-2026) |
| 实际 clone 地址 | https://github.com/liushuchang1/pi-hunnu-2026.git |
| 个人报告仓库 | [jully-91/pi-agent-report](https://github.com/jully-91/pi-agent-report) |
| 本地源码目录 | `D:\pi-agent\pi-hunnu-2026-new` |
| 分支与提交 | `main`；`e882a42a6f6f5793922d4803384f80d2429ceba4` |
| 分析版本 | Pi `1.5.2` |

本报告按作业的任务一、二、三整理。模块功能、构建顺序和直接依赖依据上述提交的文档、`package.json` 与源码分析；构建产物是根据脚本和配置判断，实践课 2 没有执行 `npm run build`。

## 任务一：组长将课程仓库 Fork 到小组组织

### 1.1 小组仓库与 Fork 来源

小组仓库页面显示仓库名为 `liushuchang1/pi-hunnu-2026`，并明确标注 `forked from hunnuOpenSourceSoftware2026/pi-hunnu-2026`。

![小组仓库页面：显示仓库名称与课程仓库 Fork 来源](images/S0-organization-repo.png)

## 任务二：下载小组仓库源码并核对版本

### 2.1 克隆地址与命令说明

本机已将源码克隆到 `D:\pi-agent\pi-hunnu-2026-new`。以下命令用于**在空目录复现**同样的克隆位置；现有目录已经存在，不应在其中再次执行 `git clone`。由于没有保存克隆时的终端记录，这里不把下面的示例写成当时逐字执行的命令。

```bash
cd /d/pi-agent
git clone --branch main https://github.com/liushuchang1/pi-hunnu-2026.git pi-hunnu-2026-new
cd pi-hunnu-2026-new
```

`git clone --branch main` 从小组仓库下载 `main` 分支；最后的 `pi-hunnu-2026-new` 指定新建的本地文件夹名。`cd` 进入仓库根目录，后续核对命令在此运行。

### 2.2 本机实际核对命令与结果

本次 Git Bash 截图记录了以下命令：

```bash
pwd
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

| 命令 | 检查内容 | 本次结果 |
| --- | --- | --- |
| `pwd` | 当前工作目录 | `/d/pi-agent/pi-hunnu-2026-new` |
| `git remote -v` | 源码远端地址 | `origin` 的 fetch、push 均指向小组仓库 |
| `git branch --show-current` | 当前分支 | `main` |
| `git rev-parse HEAD` | 当前提交的完整编号 | `e882a42a6f6f5793922d4803384f80d2429ceba4` |
| `git status --short` | 未提交改动 | 没有输出，表示截图时工作区干净 |

截图同时显示了当前目录、远端、分支和完整提交编号，满足作业的 S1 证据要求。提交课程 Issue 时，应把上表的实际 clone 地址作为普通 URL 文本贴出。

![S1：本地目录、origin、main 分支、完整提交编号与工作区状态](images/S1-repository-info.png)

### 2.3 本地源码目录

仓库根目录包含 `package.json`、`package-lock.json` 和 `packages/` 等文件与目录。`packages/` 下共有 12 个顶层子目录：老师列出的 11 个构建模块均在其中，另有评估包 `evals`。根目录与子目录截图均来自上述新版克隆。

![S2：新版源码根目录](images/S2-local-repo-root.png)

![S3：新版 packages 目录及模块名称](images/S3-packages-tree.png)

## 任务三：分析子模块功能与依赖关系

### 3.1 构建顺序与分析口径

#### 3.1.1 根目录的构建顺序

根目录 `package.json` 的 `scripts.build` 按下列顺序进入 **11 个包**，分别执行各包的 `npm run build`：

```text
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

**先构建不等于直接依赖**，实际依赖以各包的 `package.json` 为准。

#### 3.1.2 与教师清单的差异

| 对比范围 | 数量 | 说明 |
| --- | ---: | --- |
| 教师任务三列出的模块 | 11 | 在本地版本中全部存在。 |
| 本地 `packages/` 的顶层目录 | 12 | 比教师清单多一个 `evals`。 |
| 根目录普通 `build` 涉及的包 | 11 | `evals` 没有 `build` 脚本，也未被根脚本调用。 |

因此，**表格和依赖图展示实际存在的 12 个目录**；其中 `evals` 作为评估与测试包单独标注，不计入普通构建顺序。

#### 3.1.3 依赖与构建产物的统计口径

- **运行依赖：** 前 11 个构建包只统计各自 `package.json` 的 `dependencies` 中指向本仓库的包。
- **开发依赖：** `evals` 在 `devDependencies` 中引用 `ai` 和 `coding-agent`，在表格与图中单独标识。
- **构建产物：** 普通的 `tsc -p tsconfig.build.json` 按子包配置把 `src/` 编译到 `dist/`；根目录 `tsconfig.base.json` 提供共同选项。`ai` 和 `coding-agent` 还有各自脚本规定的额外步骤。
- **验证范围：** 这里根据脚本、配置与源码分析产物；新版实际构建结果留待验证。

### 3.2 十二个目录的功能、构建和依赖

| 子文件夹 | 代码主要实现什么功能 | 本模块 `build` 执行什么、生成什么 | 直接依赖的内部模块 | 依据文件或代码位置 |
| --- | --- | --- | --- | --- |
| `telemetry` | 提供不绑定特定监控后端的追踪、指标和遥测上下文接口。 | `tsc -p tsconfig.build.json`；编译 `src/` 到 `dist/`。 | 无 | `packages/telemetry/README.md`、`package.json`、`src/index.ts` |
| `schema` | 构造并校验 JSON Schema，在不使用 `eval` 的情况下编译验证函数。 | `tsc -p tsconfig.build.json`；生成 `dist/`。 | 无 | `packages/schema/README.md`、`package.json`、`src/index.ts` |
| `chord` | 提供跨进程对象、契约、状态文档、链接和插件运行框架。 | `tsc -p tsconfig.build.json`；生成 `dist/`。 | `schema`、`telemetry` | `packages/chord/README.md`、`package.json`、`src/index.ts` |
| `tui` | 提供终端界面组件及差量渲染。 | `tsc -p tsconfig.build.json`；生成 `dist/`；平台原生构建是单独脚本。 | 无 | `packages/tui/README.md`、`package.json`、`src/tui-main-screen.ts` |
| `codemode` | 在受限的 QuickJS 环境执行模型编写的 JavaScript，只开放注入的工具。 | `tsc -p tsconfig.build.json`；生成 `dist/`。 | 无 | `packages/codemode/README.md`、`package.json`、`src/index.ts` |
| `mcp` | 提供独立的 MCP 客户端和 stdio、HTTP 等传输实现。 | `tsc -p tsconfig.build.json`；生成 `dist/`。 | 无 | `packages/mcp/README.md`、`package.json`、`src/index.ts` |
| `ai` | 统一模型调用、提供方配置、认证、模型目录及用量处理。 | 先 `generate-models`，再校验模型数据、用 `tsc` 编译，并复制提供方数据到 `dist/providers/data/`。 | `schema`、`telemetry` | `packages/ai/README.md`、`package.json`、`src/models.ts` |
| `durable` | 将会话、模型轮次、工具调用和状态持久化，支持中断后恢复。 | `tsc -p tsconfig.build.json`；生成 `dist/`。 | `chord`、`ai`、`codemode`、`schema`、`telemetry` | `packages/durable/README.md`、`package.json`、`src/index.ts` |
| `env` | 通过 SSH 与远端守护进程提供执行环境，让工具在另一台机器运行。 | 普通 `build` 用 `tsc -p tsconfig.build.json` 生成 `dist/`；Rust 守护进程有单独的 `build:daemon`。 | `chord`、`durable` | `packages/env/README.md`、`package.json`、`src/index.ts` |
| `agent` | 实现有状态的 Agent 循环、工具执行和事件流。 | `tsc -p tsconfig.build.json`；生成 `dist/`。 | `ai`、`schema` | `packages/agent/README.md`、`package.json`、`src/agent-loop.ts` |
| `coding-agent` | 提供 Pi 命令行、交互界面、文件与 shell 工具及会话管理。 | 先编译并复制界面资源，再由 `build-coding-agent-bundle.mjs` 生成 `dist/bundle/`；`bin.pi` 指向其中的 `cli.js`。 | `agent`、`ai`、`codemode`、`mcp`、`tui` | `packages/coding-agent/README.md`、`package.json`、`src/index.ts`、`scripts/build-coding-agent-bundle.mjs` |
| `evals`（额外目录） | 用 Vitest 评估 Pi 的行为，包含评测场景、隔离执行和对比报告。 | 无 `build` 脚本，不参加根目录普通构建；`eval:host`、`eval:docs` 等是独立的评测命令。 | 无内部运行依赖；**开发依赖**：`ai`、`coding-agent` | `packages/evals/README.md`、`package.json`、`src/cli.ts`、`src/harness.ts` |

表中前 11 行对应老师的清单和根目录 `scripts.build`；最后一行是本地版本多出的目录。`evals` 的两条内部关联来自 `devDependencies`，不能与前 11 个包的运行依赖混为一谈。

### 3.3 模块层级与直接依赖图

层级按作用划分：`schema`、`telemetry`、`tui`、`codemode`、`mcp` 是基础能力；`ai` 与 `chord` 提供模型和跨进程对象框架；`agent` 与 `durable` 处理执行和持久化；`coding-agent` 是用户入口，`env` 提供远程执行环境；额外的 `evals` 属于开发期评估工具。层级表示职责，不表示同层模块一定互相依赖。

图中箭头统一表示“**使用方 → 被依赖方**”。图按模块层级排列，每行左侧是使用方，右侧列出被依赖方；重复出现的名称仍指同一个包。**实线边框**对应 18 条内部运行依赖，`evals` 行的**虚线边框**对应它对 `ai` 和 `coding-agent` 的 2 条开发依赖。`chord` 的可选 peer 依赖是外部包，未混入内部依赖图。

下图由 Visio 绘制，包含本地实际存在的 12 个目录。

![Pi 1.5.2 的 12 个目录、18 条运行依赖和 2 条开发依赖，使用方指向被依赖方](images/dependency-1.5.2-lanes.png)

[放大查看 SVG 图](images/dependency-1.5.2-lanes.svg) · [下载可编辑的 Visio 图源](images/dependency-1.5.2-lanes.vsdx)。表格保留了每条依赖的文字依据，便于核对。

### 3.4 本人重点分析的两个模块

选取 `coding-agent` 和 `agent`，按“**命令行入口 → 会话提交 → Agent 循环**”追踪请求。`coding-agent/package.json` 中的 `dependencies` 明确包含 `pi-agent-core`，因此两者之间有直接依赖。

#### 3.4.1 `coding-agent`：接收指令并创建会话

**创建会话。** `packages/coding-agent/src/main.ts` 第 905 行调用 `createAgentSessionFromServices(...)`，把模型、工具和会话管理等配置交给会话创建逻辑；第 929 行再用 `createAgentSessionRuntime(...)` 得到运行时。下图用紫框标出这两个调用。

![coding-agent 创建会话及运行时的源码标注](images/S4-coding-agent-runtime.svg)

这说明命令行入口负责准备运行环境，实际 Agent 循环在后续模块中执行。

**选择运行模式。** 同一个 `main.ts` 根据 `appMode` 进入交互、RPC 或打印模式。下图标出第 1049 行的 `interactiveMode.run()` 和第 1052 行的 `runPrintMode(...)`；RPC 分支位于第 1013—1015 行。

![coding-agent 选择交互或打印模式的源码标注](images/S5-coding-agent-mode.svg)

模式决定用户如何与 Pi 交互，三种模式共用前面创建的会话运行时。

**提交消息。** `packages/coding-agent/src/core/agent-session.ts` 第 1982 行调用 `this.agent.prompt(messages)`，将会话整理好的消息交给 `agent`；第 1986、1991 行的 `continue()` 处理后续需要继续的运行。紫框标出跨模块交接位置。

![coding-agent 将消息交给 agent 的源码标注](images/S6-coding-agent-session.svg)

这里是从用户会话进入 Agent 执行逻辑的直接代码证据。

**构建与依赖。** `packages/coding-agent/package.json` 第 33—34 行说明普通 `build` 先编译并复制资源，再生成 CLI bundle；第 44—48 行列出对 `agent`、`ai`、`codemode`、`mcp` 和 `tui` 的直接运行依赖。

![coding-agent 构建命令与内部依赖的源码标注](images/S7-coding-agent-package.svg)

这也解释了根目录构建顺序中，`coding-agent` 为什么排在这些被依赖模块之后。

#### 3.4.2 `agent`：请求模型并执行工具

**执行循环。** `packages/agent/src/agent.ts` 的 `prompt()` 将输入交给 `runAgentLoop()`。在 `packages/agent/src/agent-loop.ts` 中，第 251 行请求模型；第 268 行提取回复中的工具调用；第 279 行执行工具；第 283—285 行把工具结果加入当前上下文。下图依次标出这四处。

![agent 模型请求、工具执行与结果回填的源码标注](images/S8-agent-loop.svg)

工具结果进入上下文后，循环可以再次请求模型。这对应实践课 4 观察到的“首次模型请求 → 工具执行 → 再次模型请求”。第 277—279 行还表明：如果模型回复因长度限制被截断，程序不会直接执行可能不完整的工具参数。

**构建与依赖。** `packages/agent/package.json` 第 21 行显示普通 `build` 是 TypeScript 编译；第 25—27 行显示直接依赖 `ai` 和 `schema`。

![agent 构建命令与内部依赖的源码标注](images/S9-agent-package.svg)

因此，`agent` 负责组织调用和工具结果，底层模型请求能力由 `ai` 提供；依赖箭头为 `coding-agent → agent → ai`。

### 3.5 三个问题的回答

#### 3.5.1 根目录与子模块的 `npm run build` 分别执行什么？

在根目录运行时，npm 读取根目录 `package.json` 的 `scripts.build`，按 3.1 节顺序进入 11 个子包。进入子包后，npm 读取**该子包自己的** `package.json` 的 `scripts.build`。多数包用 `tsc -p tsconfig.build.json` 编译；`ai` 还生成、校验模型数据并复制到产物目录；`coding-agent` 还复制资源并打包 CLI。`tsconfig.build.json` 决定编译范围和输出位置，根目录 `tsconfig.base.json` 提供共同的 TypeScript 选项。

#### 3.5.2 构建顺序与依赖有什么关系？相邻包一定互相依赖吗？

依赖方一般排在被依赖方之后：`ai` 依赖 `schema` 和 `telemetry`，`agent` 依赖 `ai`，`coding-agent` 依赖 `agent`。但相邻构建不一定直接依赖，例如 `schema` 后面是 `chord`，两者有直接依赖；`chord` 后面是 `tui`，而 `tui/package.json` 没有对 `chord` 的依赖。根脚本给出可执行的构建次序，并不是“每个模块都依赖前一个模块”。

#### 3.5.3 一条至少三个模块的依赖路径如何分工？

`coding-agent → agent → ai → schema` 是一条逐段可由 `dependencies` 核对的路径。`coding-agent` 接收用户指令并提供 CLI 与工具；`agent` 组织模型调用和工具执行；`ai` 统一模型与提供方请求；`schema` 为上层数据提供 JSON Schema 构造和校验。箭头表示包依赖，不表示一次用户请求必定执行到每条路径中的每个函数。

## 实验结论：任务完成情况

| 作业要求 | 结论 | 证据或尚缺内容 |
| --- | --- | --- |
| 任务一：仓库直接 Fork 自课程仓库 | 已确认 | 仓库页面 S0 明示 Fork 来源。 |
| 任务一：Owner 为小组 Organization、组员具有访问权限 | 已确认 | 暂无 |
| 任务二：本人获取源码并记录来源、分支、提交和目录 | 已完成 | S1 显示实际目录、`origin`、`main`、完整提交与干净状态；S2、S3 显示源码目录。 |
| 任务三：构建顺序、版本差异、模块分析表和依赖图 | 已完成静态分析 | 第 3.1—3.4 节说明 12 个目录中 11 个参与普通构建；表格和 Visio 图另标出 `evals` 的 2 条开发依赖，并提供 `.vsdx`、PNG、SVG。 |
| 任务三：回答三个分析问题 | 已完成 | 第 3.5 节分别回答配置与执行、顺序与依赖、跨模块分工。 |

## 实验总结

### 主要结果

- **仓库与版本：** 从仓库页面确认 Fork 来源，并在新克隆目录核对远端、分支、提交和工作区状态，确保后续分析基于同一版本。
- **模块与依赖：** Pi `1.5.2` 的 `packages/` 有 12 个目录；其中 11 个参加根目录普通构建，额外的 `evals` 提供评测脚本。依赖图分别标出 18 条内部运行依赖和 2 条开发依赖。
- **重点源码：** `coding-agent` 接收指令并管理会话；`agent` 请求模型、执行工具并将结果加入上下文。源码截图与构建配置共同支持这条分析路径。

### 后续验证

本次结论来自源码与配置分析。新版依赖安装、实际编译和运行结果将在实践课 3 中记录验证。

资料：[课程作业说明](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/02-Pi-Agent-fork.md)；[本次分析的源码提交](https://github.com/liushuchang1/pi-hunnu-2026/tree/e882a42a6f6f5793922d4803384f80d2429ceba4)。
