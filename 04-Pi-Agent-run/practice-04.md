# 实践课 4：Pi Agent 的模型调用与运行流程

## 基本信息

| 项目 | 本次实验记录 |
| --- | --- |
| 姓名、GitHub 登录名 | 周姝奕、`jully-91` |
| 个人报告仓库 | [jully-91/pi-agent-report](https://github.com/jully-91/pi-agent-report) |
| 小组源码仓库 | [liushuchang1/pi-hunnu-2026](https://github.com/liushuchang1/pi-hunnu-2026) |
| 本地源码目录 | `D:\pi-agent\pi-hunnu-2026-new` |
| 分支、分析基准提交 | `main`、`e882a42a6f6f5793922d4803384f80d2429ceba4` |
| 本地 Pi 版本、实验模型 | `1.5.2`、`deepseek-v4-pro`（`high`） |

本报告按[实践课 4 作业说明](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/04-Pi-Agent-run.md)的任务一至三整理。两条 `[P4]` 日志是本次在本地源码中加入的实验改动；上表提交号用于标识改动前的源码版本。

## 任务一：给 Agent 循环加两行日志

修改文件：`packages/agent/src/agent-loop.ts`。两处都使用 `console.error` 输出观察信息，没有更改模型调用参数或工具执行逻辑。当前版本的位置与作业说明中的参考行号可能相差一行，以下以本地文件为准。

### 1.1 模型请求前

在 `streamAssistantResponse()` 中，紧贴 `await streamFunction(...)` 上方加入日志，当前为**第 412 行**：

```ts
console.error("[P4] Agent 即将请求模型"); // 新增
const response = await streamFunction(config.model, llmContext, {
```

运行到这里表示 Agent 已整理好传给模型的上下文，正要调用模型。该日志记录的是**发起请求的位置**，不等于模型已经返回。

![S1：agent-loop.ts 第 412 行，日志紧邻 streamFunction 调用](images/S1-model-request.png)

### 1.2 工具结果写入上下文后

在 `runLoop()` 的 `for (const result of toolResults)` 循环内，紧贴 `currentContext.messages.push(result)` 下方加入日志，当前为**第 285 行**：

```ts
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文"); // 新增
    newMessages.push(result);
}
```

每有一条工具结果写入 `currentContext.messages`，这行日志就打印一次。它位于工具执行之后、下一轮模型请求之前。

![S2：agent-loop.ts 第 285 行，工具结果入上下文后的日志](images/S2-tool-result.png)

下图的 `git diff` 将两处新增日志放在同一份差异中；截图顶部的 `git status --short` 同时表明工作区只修改了 `agent-loop.ts`，并新建了实验文件 `practice4.txt`。因此，两处日志之外没有改动其他源码。

![源码差异：两条新增日志及工作区状态](images/source-diff.png)

## 任务二：重新编译并启动

### 2.1 构建结果

在本地源码根目录执行：

```powershell
npm run build
$LASTEXITCODE
```

根目录脚本依次构建各子包，最后构建 `coding-agent`。终端输出 `Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`，命令返回提示符，`$LASTEXITCODE` 为 **0**。这证明本次带日志的源码已完成构建。终端中反复出现 `min-release-age-exclude` 配置警告，但没有中断构建。

![S3a：在新克隆的源码根目录执行 npm run build](images/S3a-build-command.png)

![S3b：构建结束，bundle 已生成且退出码为 0](images/S3b-build-finished.png)

### 2.2 启动结果

按作业说明运行编译后的入口：

```powershell
node .\packages\coding-agent\dist\cli.js
```

Pi 交互界面成功打开，界面显示版本 **1.5.2**，路径为 `D:\pi-agent\pi-hunnu-2026-new`。**取证限制：**S4 截图拍到了界面，但 Pi 重绘终端后，启动命令没有留在同一画面中。

![S4：本地 Pi 1.5.2 交互界面](images/S4-cli-start.png)

### 2.3 额外检查（非本次作业要求）

老师的实践课 4 要求构建和运行，没有要求执行 `npm run check`。本次按源码仓库的 AGENTS.md 额外运行了该命令。Biome 阶段显示检查 2582 个文件且未自动修复；后续 TypeScript 检查报出 **47 个文件中的 95 个错误**，所以**不能记为检查通过**。错误示例是测试文件引用的模型 ID 与当前模型类型不匹配。上面的差异截图中，`git status --short` 只列出本次修改的 `packages/agent/src/agent-loop.ts` 和新增的 `practice4.txt`，未列出这些报错的测试文件。这批错误与两条日志没有直接对应关系；本次实验不修改无关测试文件。若后续要提交源码，需按仓库规则另行处理检查失败。

![补充检查：npm run check 报出 95 个错误](images/check-summary.png)

## 任务三：对比两次运行

### 3.1 准备实验文件

在源码根目录创建 `practice4.txt`，文件中只写实验码。PowerShell 的 `Get-Content` 验证读到 `ZSY-P4-1206-01`：

```powershell
Set-Content -LiteralPath 'D:\pi-agent\pi-hunnu-2026-new\practice4.txt' -Value 'ZSY-P4-1206-01' -Encoding utf8
Get-Content -LiteralPath 'D:\pi-agent\pi-hunnu-2026-new\practice4.txt'
```

![实验文件：PowerShell 读取 practice4.txt 的实际内容](images/practice4-file.png)

两次会话使用相同的 `deepseek-v4-pro` 模型。A 使用启动后的空会话；A 结束后输入 `/new`，界面提示 `New session started`，再做 B。B 的提问只给文件名，未泄露实验码。

### 3.2 会话 A：直接问答

**实际输入：**`请用一句话说明 Git 分支的作用，不要调用工具。`

Pi 直接回答 Git 分支可用于并行开发、试验或修复，完成后再合并回主线。界面没有出现工具调用，观察到一次：

```text
[P4] Agent 即将请求模型
```

因此，A **没有调用工具，进入 1 轮模型请求**。S5 同时显示输入、回答及这条日志。

![S5：会话 A 直接回答及一次模型请求日志](images/S5-direct-answer-and-log.png)

### 3.3 会话 B：读取文件

**实际输入：**`请使用 read 工具读取当前仓库根目录的 practice4.txt，然后只回答文件中的实验码。不要猜测。`

Pi 显示 `read practice4.txt`，随后回答 `ZSY-P4-1206-01`，与文件内容一致。本次运行观察到的日志顺序如下：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

即 **2 轮模型请求、1 次 `read` 工具调用、1 条工具结果写入上下文**。S6 拍到了输入、`read` 记录、回答和后两条 `[P4]` 日志。**首条“即将请求模型”由实验时现场观察到，但终端重绘后无法回溯截图；S6 本身不能单独证明首条日志。**

![S6：会话 B 的 read 调用、实验码与后两条 P4 日志](images/S6-read-result-and-log.png)

| 对比项 | A：直接问答 | B：读取文件 |
| --- | --- | --- |
| 是否调用工具 | 否 | 是，`read practice4.txt` |
| 模型请求次数 | 1 次，截图可见 | 2 次，其中首次请求日志为现场观察 |
| 工具结果入上下文日志 | 0 条 | 1 条，截图可见 |
| 最终结果 | 回答 Git 分支的作用 | 返回文件中的 `ZSY-P4-1206-01` |

**谁读了文件？**远程模型先提出 `read` 工具调用；本机 `coding-agent` 提供并执行该工具。`packages/coding-agent/src/core/tools/read.ts` 中的默认操作使用 Node.js 文件系统接口读取本地文件。远程模型本身没有直接打开本机文件。

**第二次模型请求多带了什么？**`agent` 把 `read` 返回的内容作为工具结果写入 `currentContext.messages`，下一次请求通过 `ai` 将更新后的上下文交给远程模型。模型因此能够回答原本只存放在文件里的实验码。A 没有工具结果，无须这一步。

下图把 A、B 分成两块。A 沿上方一行完成一次请求；B 先沿第一行得到 `read` 调用，再沿折线回到本机读取文件，最后沿第二行把工具结果送回模型。`coding-agent` 接收指令并提供本地工具，`agent` 组织上下文与工具结果，`ai` 转发模型请求。图源可用 Visio 编辑：[下载 `.vsdx` 文件](images/pi-agent-flow-clear.vsdx)。

![Pi Agent 模型请求与 read 工具执行流程](images/pi-agent-flow-clear.png)

## 实验结论：任务完成情况

| 作业要求 | 本次结果 |
| --- | --- |
| 两处 `[P4]` 插桩及源码截图 | 已完成，见 S1、S2 |
| 重新构建、退出码 0 | 已完成，见 S3a、S3b |
| 启动本地编译产物 | 已启动；S4 显示界面，启动命令未同屏拍到 |
| A/B 输入、结果和日志对比 | 已完成；B 的首次请求日志为现场观察，未截到 |
| 包含 `coding-agent`、`agent`、`ai`、远程模型的流程图 | 已完成，附 PNG 和可编辑 Visio 文件 |

## 实验总结

本次实验用两条日志区分了**请求模型**与**工具结果写入上下文**两个时点。直接问答只出现一轮模型请求；读取本地文件时，模型先请求工具，本机工具返回文件内容，`agent` 将结果放入上下文后再请求模型。构建和交互运行成功。额外的全仓库检查未通过；这项限制与 S4、S6 的截图缺口均已在报告中标明。
