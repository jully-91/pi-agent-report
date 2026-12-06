# 实践课 3：Pi Agent 源码安装与本地编译

## 基本信息

| 项目 | 本次实验记录 |
| --- | --- |
| 姓名、学号 | 周姝奕；202430224079 |
| GitHub 登录名 | `jully-91` |
| 作业说明 | [实践课 3：Pi Agent 源码安装与本地编译](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/03-Pi-Agent-source-build.md) |
| 小组源码仓库 | [liushuchang1/pi-hunnu-2026](https://github.com/liushuchang1/pi-hunnu-2026) |
| 个人报告仓库 | [jully-91/pi-agent-report](https://github.com/jully-91/pi-agent-report) |
| 本地源码目录 | `D:\pi-agent\pi-hunnu-2026-new` |
| 分支与提交 | `main`；`e882a42a6f6f5793922d4803384f80d2429ceba4` |
| 构建与运行版本 | Pi `1.5.2` |

本次在**重新克隆的独立目录**中安装、构建和运行小组仓库源码。下文的命令、版本与截图均对应此目录；旧目录 `D:\pi-agent\pi-hunnu-2026` 的构建错误和修复记录不作为新版实验结果。

## 任务一：检查开发工具

在新目录的 PowerShell 中运行 `node --version`、`npm --version` 和 `git --version`。三项工具都能被当前终端找到：

| 工具 | 实测版本 | 本次用途 |
| --- | --- | --- |
| Node.js | `v24.16.0` | 运行脚本、编译产物和本地源码版 Pi |
| npm | `11.13.0` | 安装依赖、执行项目构建脚本 |
| Git for Windows | `2.45.1.windows.1` | 核对源码来源、分支与提交 |

根目录 `package.json` 的 `engines.node` 要求 Node.js `>=22.19.0`，本机版本满足要求。项目没有要求与教师截图使用相同的 npm 补丁版本。

![S1：新目录中的 Node.js、npm 和 Git 版本](images/S1-tool-versions-new.png)

## 任务二：下载并核对小组仓库源码

实践课 2 已将小组仓库克隆到 `D:\pi-agent\pi-hunnu-2026-new`，本次直接使用该目录。旧源码目录保留了先前版本的实验文件，因此另建目录核对新版，避免更新操作覆盖旧实验。以下是从空目录复现这一位置的命令，**不是在现有目录中再次执行的记录**：

```powershell
cd D:\pi-agent
git clone --branch main https://github.com/liushuchang1/pi-hunnu-2026.git pi-hunnu-2026-new
cd .\pi-hunnu-2026-new
```

`git clone --branch main` 指定下载小组仓库的 `main` 分支，最后一个参数指定本地文件夹名。本次实际用以下命令核对已有源码：

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

结果显示目录为 `D:\pi-agent\pi-hunnu-2026-new`，`origin` 指向 `https://github.com/liushuchang1/pi-hunnu-2026.git`，分支为 `main`，提交编号为基本信息表中的完整哈希。`git status --short` 执行后没有列出文件，说明开始实验时工作区干净。

![S2：本地目录、远端、分支、提交与工作区状态](images/S2-repository-new.png)

## 任务三：阅读安装与构建配置

| 查看位置 | 观察结果及作用 |
| --- | --- |
| 根目录 `README.md` 的 Development 小节 | 给出 `npm install --ignore-scripts`、`npm run build`、`npm run build:offline` 和源码运行命令。 |
| 根目录 `package.json` | `engines.node` 规定 Node.js 最低版本；`workspaces` 纳入多个子包；`scripts.build` 定义根构建顺序；`devDependencies` 包含 TypeScript 和打包工具。 |
| 根目录 `package-lock.json` | 记录本次依赖树的锁定版本，应配合根目录安装命令使用。 |
| `packages/` | 实际有 12 个顶层子目录。根构建调用其中 11 个包；`evals` 是评估包，不在 `scripts.build` 的调用链内。 |
| `packages/coding-agent/package.json` | `scripts.build` 先构建未打包文件，再生成 bundle；`bin.pi` 指向 `dist/bundle/cli.js`。 |

**Node.js 版本要求在哪里？** 在根目录 `package.json` 的 `engines.node`，当前值为 `>=22.19.0`。

![S3-1：根目录 package.json 中的 engines.node](images/S3-node-engine-new.png)

**`npm run build` 从哪里读取命令？** 在仓库根目录执行时，npm 读取根目录 `package.json` 的 `scripts.build`；进入子包后，子包的 `npm run build` 再读取各自 `package.json` 的 `scripts.build`。根脚本中的 `&&` 表示上一项成功后才继续。

本版根脚本的构建顺序为：

```text
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

这是**脚本执行顺序**，不能仅凭先后关系认定相邻包都有直接依赖。

![S3-2：根目录 package.json 中的 scripts.build](images/S3-build-script-new.png)

## 任务四：安装项目依赖

在仓库根目录执行以下命令并检查结果：

```powershell
npm install --ignore-scripts
$LASTEXITCODE
Test-Path .\node_modules
```

该命令依据根目录的 `package.json` 和 `package-lock.json` 安装依赖，并连接 npm workspaces 中的本地包。`--ignore-scripts` 跳过安装阶段自动运行的生命周期脚本；它不会阻止之后主动执行 `npm run build`。命令没有 `-g`，所以不会把此源码版 Pi 安装成全局命令。

**实测结果：**依赖首次准备后，为留下本机终端截图再次运行安装命令；截图中的复核结果是 `changed 2 packages, and audited 356 packages in 6s`，`$LASTEXITCODE` 为 `0`，`Test-Path .\node_modules` 为 `True`。因此依赖目录存在，安装命令成功。审计提示为 **6 个漏洞（5 high、1 critical）**；它是风险提示，不是本次安装的失败信息。

![S4：依赖安装复核、退出码与 node_modules 检查](images/S4-install-new.png)

## 任务五：编译源码并验证构建产物

### 5.1 执行根构建

在同一仓库根目录运行 `npm run build`。根脚本按任务三所列顺序构建 11 个包；普通子包主要运行 `tsc -p tsconfig.build.json`。其中 `ai` 包先运行 `generate-models`，联网取得**模型目录及能力配置**，随后检查数据并编译；这一步没有下载大模型权重。最后 `coding-agent` 编译源码、复制资源并生成 CLI bundle。

本次构建末尾显示 `Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`。`build:offline` 可在模型数据已准备好时复用本地数据；本次用于取证的是完整的 `npm run build`。随后执行：

```powershell
$LASTEXITCODE
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

结果依次为 `0`、`True`、`1.5.2`。这说明根构建完成、CLI 入口存在，而且该构建产物可以由 Node.js 启动。`dist/` 是生成目录；需要修改程序时应修改 `src/` 并重新构建。

![S5：根构建结束、退出码、CLI 入口与版本](images/S5-build-success-new.png)

### 5.2 遇到的提示与处理

安装和构建过程中反复出现 `Unknown project/env config "min-release-age-exclude"`。它表示当前 npm 不识别该配置，并提示未来大版本可能停止兼容；本次命令仍以退出码 `0` 完成。安装阶段还报告了上述 6 个依赖漏洞。**本次没有出现导致构建中止的源码错误**，因此没有改动源码，也没有把这些提示写成“已修复”。为保留课程仓库锁定的依赖版本，没有直接运行可能更改依赖树的 `npm audit fix --force`。构建后 `git status --short` 未列出受跟踪文件的改动。

## 任务六：运行本地源码并完成会话

在新目录先检查源码入口版本，再启动交互界面：

```powershell
.\pi-test.bat --version
.\pi-test.bat
```

版本命令输出 `1.5.2`；启动命令进入 Pi 交互界面。`pi-test.bat` 会调用 `pi-test.ps1`，后者通过 Node.js 的源码解析入口运行 `packages/coding-agent/src/cli.ts`，因此这里运行的是**本地源码**；脚本名称中的 `test` 不表示执行完整测试套件。直接输入全局 `pi` 不能单独证明运行的是本仓库源码。

![S6-1：源码启动命令与 Pi 1.5.2 界面](images/S6-source-start-new.png)

进入界面后输入：“请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。”模型实际回答了两者的区别：源码是开发者维护的可读文本，编译产物是经构建生成、供机器或运行时执行的文件。截图显示了提问、回复及新源码目录。界面中的更新提示没有改变本次运行的 `1.5.2` 版本。

![S6-2：本人提问和模型的实际回复](images/S6-source-session-new.png)

**两个入口的用途：**`pi-test.bat` 适合修改 `src/` 后运行本地源码；`node .\packages\coding-agent\dist\bundle\cli.js` 适合核对构建后的 CLI。二者均输出 `1.5.2`，但启动路径不同。

## 实验结论

| 作业任务 | 完成情况与依据 |
| --- | --- |
| 任务一：工具环境 | 已核对 Node.js、npm、Git 版本，Node.js 满足根配置要求；见 S1。 |
| 任务二：源码获取 | 已核对独立克隆目录、远端、`main` 分支、提交编号及干净的工作区；见 S2。 |
| 任务三：配置阅读 | 已确认 `engines.node`、根与子包构建脚本、workspace 和 CLI 入口；见 S3。 |
| 任务四：依赖安装 | `npm install --ignore-scripts` 退出码 `0`，`node_modules` 存在；见 S4。 |
| 任务五：本地构建 | 根构建退出码 `0`，bundle 入口存在，构建版输出 `1.5.2`；见 S5。 |
| 任务六：源码会话 | `pi-test.bat` 启动本地源码版，收到模型的实际回复；见 S6。 |

**结论：**本次在 `e882a42a6f6f5793922d4803384f80d2429ceba4` 版本上完成了依赖安装、完整构建、产物验证和本地源码会话。npm 配置警告与依赖审计提示仍需留意，但没有阻止本次任务完成。

## 实验总结

通过这次实验，我区分了**源码、项目依赖与构建产物**：源码位于新克隆目录，依赖主要安装在根目录 `node_modules`，根 `scripts.build` 顺序调用子包脚本，最终 CLI 位于 `packages/coding-agent/dist/bundle/cli.js`。判断构建成功不能只看某个子包的输出，应同时检查根命令退出码、入口文件和运行版本。运行 `pi-test.bat` 则用于确认本地源码版能够启动并完成实际会话。
