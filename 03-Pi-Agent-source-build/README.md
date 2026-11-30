# 实践课 3：Pi Agent 源码安装与本地编译

本报告使用小组仓库 `liushuchang1/pi-hunnu-2026`。获取源码时位于 `main` 分支，提交为 `71dca871bc80b6bc97be37f0ca3189399d651fff`。首次成功编译使用的是该提交加本地源码修复；随后在 `zsy` 分支将最终修复提交为 `3fecca5f56201c721a263bb87519da9d1764a7df`。构建验证与提交前的完整检查使用了不同的本地模型数据快照，下文分别记录。

## 任务一：实验准备——检查和安装开发工具

在 Windows PowerShell 中检查开发工具，结果如下：

| 工具 | 检查命令 | 本机结果 | 用途 |
| --- | --- | --- | --- |
| Node.js | `node --version` | `v24.16.0` | 运行项目脚本和 Pi |
| npm | `npm --version` | `11.13.0` | 安装依赖和运行构建脚本 |
| Git for Windows | `git --version` | `2.45.1.windows.1` | 获取源码和查看版本状态 |

根目录 `package.json` 的 `engines.node` 要求 `>=22.19.0`；本机满足该要求，并使用课程建议的 Node.js 24 系列。项目未规定固定 npm 版本，因此无需为了匹配教师截图另装 npm 或 fnm。

![S1：Node.js、npm 和 Git 版本](images/S1-tool-versions.png)

运行 `node -e "console.log('Hello, Node.js!')"` 输出 `Hello, Node.js!`，证明 Node.js 能执行程序。下图是任务一的运行检查；`scripts.build` 的截图见任务三。

![S1：Hello, Node.js! 运行输出](images/S1-node-hello.png)

## 任务二：下载课程仓库源码

上一次实践已将源码克隆到 `D:\pi-agent\pi-hunnu-2026`，本次没有重复克隆。在该目录检查 `Get-Location`、`git remote -v`、`git branch --show-current`、`git rev-parse HEAD` 和 `git status --short`：`origin` 指向 `https://github.com/liushuchang1/pi-hunnu-2026.git`，分支为 `main`，提交编号为 `71dca871bc80b6bc97be37f0ca3189399d651fff`。开始安装前，状态命令无输出，说明当时工作区干净。

![S2：本地目录、远端、分支、提交与状态](images/S2-repository.png)

## 任务三：阅读配置，确认安装与编译的依据

根目录 `package.json` 中，`engines.node` 给出 Node.js 最低版本；`scripts.build` 给出 `npm run build` 实际执行的命令。项目使用 npm workspaces 管理多个子包，`package-lock.json` 锁定依赖树。根脚本按 `chord → tui → telemetry → ai → agent → session-backends/sqlite-node → protocol → client → server → coding-agent` 的顺序执行各子包的构建；`&&` 表示前一步成功后才继续。项目的开发依赖包含 TypeScript 编译器和打包工具，它们在根目录安装。

![S3：根目录 package.json 的 Node.js 要求](images/S3-node-engine.png)

![S3：根目录 package.json 的构建脚本](images/S3-build-script.png)

S3 两个问题的回答：

| 问题 | 回答 |
| --- | --- |
| Node.js 版本要求在哪里？ | 小组仓库根目录 `package.json` 的 `engines.node`，当前值为 `>=22.19.0`。 |
| `npm run build` 实际从哪里读取命令？ | 在仓库根目录运行时，npm 读取根目录 `package.json` 的 `scripts.build`；该脚本依次进入各子包，再运行各子包的 `scripts.build`。 |

`packages/coding-agent/package.json` 的 `bin.pi` 指向 `dist/bundle/cli.js`。构建产物位于 `dist/`；源码修改应发生在 `src/`，不能依赖直接修改可能被下次构建覆盖的 `dist/` 文件。

## 任务四：安装项目依赖

在仓库根目录运行 `npm install --ignore-scripts`，退出码为 `0`，`Test-Path .\node_modules` 返回 `True`。命令读取根目录依赖声明和锁文件，将依赖安装到本地 `node_modules` 并连接工作区包；`--ignore-scripts` 跳过安装期间自动触发的生命周期脚本，不妨碍之后主动运行 `npm run build`。该命令没有 `-g`，不会把本地 Pi 安装为全局命令。

安装日志提示 `prebuild-install@7.1.3` 已弃用，并报告 12 个依赖漏洞：4 个 moderate、7 个 high、1 个 critical。它们是审计提示，不等于安装失败；也不能仅凭数量判断由 Node.js 版本造成。本次没有运行可能改动依赖版本的 `npm audit fix --force`。

![S4：首次依赖安装、退出码与 node_modules 检查](images/S4-install.png)

## 任务五：本地编译与构建产物验证

### 5.1 首次构建与报错

首次在仓库根目录运行 `npm run build` 时，前面的 `chord`、`tui`、`telemetry` 子包通过；`ai` 包联网获取模型目录数据后，在 TypeScript 检查阶段报出 28 个错误，根构建中止。此时不能把模型数据生成成功或某个子包编译成功当作整个仓库构建成功。这里下载的是模型目录、能力等配置数据，不是大模型权重。

![首次构建：AI 包的 28 个类型错误](images/S5-first-build-errors.png)

### 5.2 解决依赖文件缺失

此前曾中断过一次依赖安装。虽然再次运行 `npm install --ignore-scripts` 的退出码为 `0`，安装目录里的 OpenAI 类型声明仍有缺失。随后运行 `npm ci --ignore-scripts`，按锁文件重新建立依赖目录；退出码为 `0`，检查 `openai/resources/responses/responses.d.ts` 和 `openai/resources/chat/completions/index.d.ts` 均返回 `True`。这解决了缺失类型文件引起的一批错误。审计结果仍为 12 个漏洞，说明干净重装并未消除这些审计提示。

![干净重装依赖及类型文件检查](images/S4-clean-install.png)

### 5.3 解决实时模型目录与源码的兼容问题

重装后用 `tsgo -p packages/ai/tsconfig.build.json --noEmit` 检查，仍有 3 个错误：

1. Google SDK 新增 `FinishReason.TOO_MANY_TOOL_CALLS`，而 `mapStopReason()` 未处理它。
2. 当前在线模型目录未生成 `kimi-coding.models.ts`，原 Kimi 提供方仍直接引用该文件。
3. OpenCode Go 的实时目录出现 `google-generative-ai` 模型，原提供方配置只声明了另外三种 API。

![干净重装后剩余的 3 个类型错误](images/S5-remaining-errors.png)

以下本地源码修改使 AI 包的类型检查通过。每张图左右两侧分别为原始源码和本地修改。在线生成步骤曾改动 `models.generated.ts` 并删除 `kimi-coding.models.ts`；提交前将这两份生成文件恢复为仓库原有版本，最终提交不包含它们的变化。

文件 `packages/ai/src/api/google-shared.ts`：在 `mapStopReason()` 中新增 `FinishReason.TOO_MANY_TOOL_CALLS` 分支，将该结束原因映射为 `error`。

![修复 Google 结束原因映射](images/S5-fix-google.png)

文件 `packages/ai/src/providers/kimi-coding.ts`：改从生成的 `MODELS` 查找 Kimi 模型；目录缺项时返回空列表，避免导入不存在的 `kimi-coding.models.ts`。

![处理 Kimi 模型目录缺项](images/S5-fix-kimi.png)

文件 `packages/ai/src/providers/opencode-go.ts`：增加项目已有的 Google API 适配器，并扩展该提供方支持的 API 类型。

![补充 OpenCode Go 的 Google 适配器](images/S5-fix-opencode-go.png)

### 5.4 再次构建与产物验证

修复后再次在根目录运行 `npm run build`，脚本完成全部子包构建，退出码为 `0`。`Test-Path .\packages\coding-agent\dist\bundle\cli.js` 返回 `True`；执行 `node .\packages\coding-agent\dist\bundle\cli.js --version` 输出 `0.85.1`。这三项共同证明根构建完成、CLI 入口存在且编译版能够运行。该产物是由 Node.js 执行的 JavaScript bundle，不是独立 EXE。

![S5：根构建结束、退出码、入口文件与本地版本](images/S5-build-success.png)

首次成功构建后运行 `npm run check`，全仓库类型检查因在线模型目录与测试文件中的旧模型 ID 不一致而失败。后续按 5.5 节处理本地模型数据后，完整检查通过。OpenCode Go 新模型和 Kimi 服务没有做在线接口调用验证。

### 5.5 提交前完整检查与分支提交

在 `zsy` 分支运行 `npm run check` 时，在线生成的模型目录与测试中引用的旧模型 ID 不一致，出现 160 个 TypeScript 错误。为核对并消除本地数据快照差异，从已发布的 `@earendil-works/pi-ai@0.85.1` 包恢复同版本模型数据到本地的 `packages/ai/src/providers/data/`。该目录被 Git 忽略。两处测试仍与发布快照不一致，因此仅在本地数据中补了 DeepSeek 旧 ID 对应条目，并将 GitHub Copilot 的 `gpt-6-astra` 归入测试预期的 Responses API；这些数据调整没有进入提交。

同时将在线生成时变化的两份文件 `models.generated.ts`、`kimi-coding.models.ts` 恢复为仓库原有版本，并在 `opencode-go.ts` 显式声明四种受支持的 API 类型。再次运行 `npm run check`，退出码为 `0`；检查包含格式、依赖、导入、入口图、全仓库 TypeScript 和浏览器冒烟检查。最终提交只包含四个源码及变更日志文件。由于本地模型数据未纳入 Git，**这次检查通过仅说明当前本地快照的状态**；以后重新在线生成模型目录，测试中的旧 ID 仍可能引发检查错误。

## 任务六：启动本地源码版本并完成一次会话

在仓库根目录运行 `.\pi-test.bat --version`，得到 `0.85.1`；随后运行 `.\pi-test.bat`，进入本地源码版的交互界面。输入“请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。”，收到了模型的中文回答。截图保留了启动命令、Pi 版本、本人提示词和实际回复。界面上的 `pi-web-access` 版本提示与更新提示没有阻止本次会话。

![S6：本地源码入口、提示词与实际模型回复](images/S6-source-session.png)

本次通过明确运行仓库根目录的 `.\pi-test.bat` 来确认使用的是本地源码入口；直接输入 `pi` 可能调用全局安装的其他版本。源码入口适合修改 `src/` 后立即调试；`dist/bundle/cli.js` 适合验证构建后的 CLI 产物。两者的 `--version` 都显示 `0.85.1`，但启动路径不同。

## 总结与提交信息

源码在 `D:\pi-agent\pi-hunnu-2026`，依赖主要安装到根目录 `node_modules`，根目录的 `scripts.build` 顺序调用各包构建脚本，最终 CLI 入口是 `packages/coding-agent/dist/bundle/cli.js`。本机完成了依赖安装、遇错排查、本地修复、根构建验证和一次源码版模型会话。小组源码仓库现位于 `zsy` 分支，修复提交为 `3fecca5f56201c721a263bb87519da9d1764a7df`，工作区干净；该提交目前只在本地，尚未推送到 GitHub。

资料：[实践课 3 作业说明](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/03-Pi-Agent-source-build.md)、[小组仓库](https://github.com/liushuchang1/pi-hunnu-2026)。
