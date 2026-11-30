# 实践课 4：Pi Agent 的模型调用与运行流程

本次在小组仓库 `liushuchang1/pi-hunnu-2026` 的 `zsy` 分支完成实验，使用 Node.js 运行重新编译后的 Pi `v0.85.1`。两次会话均选用 `deepseek-v4-pro`，实验代号 `ZSY-P4-01` 只写在仓库根目录的 `practice4.txt` 中。报告按[实践课 4 作业说明](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/04-Pi-Agent-run.md)的三个任务整理。

## 任务一：给 Agent 循环加两行日志

修改文件：`packages/agent/src/agent-loop.ts`。两处日志都写到标准错误流，不改变模型请求或工具调用的原有参数。

### 1. 模型调用前

在 `streamAssistantResponse()` 中、`await streamFunction(...)` 之前插入日志。当前小组版本的插入位置约为第 307 行；教师说明中的行号仅供定位。

```ts
console.error("[P4] Agent 即将请求模型");
const response = await streamFunction(config.model, llmContext, {
```

下图显示 `agent-loop.ts` 文件名、插入位置和下方的模型调用。

![S1：agent-loop.ts 模型调用前的日志](images/S1-model-request.png)

### 2. 工具结果写入上下文后

在 `runLoop()` 的 `for (const result of toolResults)` 循环内，紧接 `currentContext.messages.push(result)` 插入日志。当前插入位置约为第 239 行。

```ts
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文");
    newMessages.push(result);
}
```

每有一条工具结果进入上下文，就打印一次此日志。下图显示循环与两条相邻语句。

![S2：agent-loop.ts 工具结果加入上下文后的日志](images/S2-tool-result.png)

## 任务二：重新编译并启动

在仓库根目录运行 `npm run build`。构建先生成 AI 包模型目录，再编译各子包，最后输出 `packages\coding-agent\dist\bundle`；命令结束后 `$LASTEXITCODE` 为 `0`。以下截图分别记录构建命令、结束行和退出码。

实际运行的 PowerShell 命令：

```powershell
npm run build
$LASTEXITCODE
```

![S3a：在项目根目录运行 npm run build](images/S3a-build-command.png)

![S3b：全部子包编译完成，生成 coding-agent bundle](images/S3b-build-finished.png)

![S3c：构建退出码为 0](images/S3c-exit-code.png)

随后运行 `node .\packages\coding-agent\dist\cli.js`，成功打开 Pi `v0.85.1` 交互界面。截图同时保留了启动命令和界面，满足 S4。

```powershell
node .\packages\coding-agent\dist\cli.js
```

![S4：执行编译后的 cli.js 并进入 Pi](images/S4-cli-start.png)

交互界面会重绘终端，使 `console.error` 日志不易辨认。为记录会话 A、B 的实际日志，后续启动时使用 `cmd /c` 将标准错误流分别保存为 UTF-8 日志文件；这样不需要修改源码或启动参数中的模型设置。

## 任务三：对比两次运行

先在仓库根目录创建 `practice4.txt`，文件内容为 `ZSY-P4-01`。提问 B 时只提供文件名，不在提示词中透露代号。

```powershell
Set-Content -LiteralPath .\practice4.txt -Value "ZSY-P4-01" -Encoding Ascii
Get-Content .\practice4.txt
```

![实验文件：practice4.txt 中的代号](images/practice4-file.png)

| 会话 | 输入指令 | 工具调用 | 模型请求次数 | 最终结果 |
| --- | --- | --- | ---: | --- |
| A：直接问答 | `请直接用一句话解释什么是 Git 分支。` | 无 | 1 | 回答了 Git 分支的含义 |
| B：读取文件 | `请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。` | `read` 一次 | 2 | 返回 `ZSY-P4-01` |

### A：直接问答

在仓库根目录用 PowerShell 启动新会话。这里通过 `cmd /c` 原样保存 Node.js 的 UTF-8 错误流，避免 PowerShell 重定向时把中文写成乱码：

```powershell
cmd /c 'node .\packages\coding-agent\dist\cli.js 2> "%TEMP%\p4-A-utf8.log"'
```

输入：`请直接用一句话解释什么是 Git 分支。`。回答后按 `Ctrl+D` 退出，运行：

```powershell
Get-Content "$env:TEMP\p4-A-utf8.log" -Encoding utf8 | Select-String -SimpleMatch '[P4]'
```

会话 A 的 Pi 回复：“Git 分支是一个指向某次提交的、可独立移动的引用，让你能在不影响主线的同时并行开发或试验不同的代码版本。”界面未出现工具调用，日志只有一条：

```text
[P4] Agent 即将请求模型
```

因此，A 进入 **1 轮模型调用**。下图同时显示输入、回复和从该会话日志中筛出的 `[P4]` 行。

![S5：会话 A 的输入、直接回复与 1 条模型调用日志](images/S5-direct-answer-and-log.png)

### B：读取文件

另开一个新会话，仍使用同一模型：

```powershell
cmd /c 'node .\packages\coding-agent\dist\cli.js 2> "%TEMP%\p4-B-utf8.log"'
```

输入：`请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。`。回答后按 `Ctrl+D` 退出，运行：

```powershell
Get-Content "$env:TEMP\p4-B-utf8.log" -Encoding utf8 | Select-String -SimpleMatch '[P4]'
```

会话 B 中，Pi 先调用 `read` 读取 `D:/pi-agent/pi-hunnu-2026/practice4.txt:1`，再回答：“文件中的实验代号是：ZSY-P4-01。”按实际出现顺序记录的日志为：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

因此，B 进入 **2 轮模型调用**，中间有 **1 条工具结果** 写入上下文。S6a 显示启动命令与只含文件名的提示词；S6b 显示 `read` 记录、最终回答以及按顺序筛出的三条日志。

![S6a：会话 B 的启动命令和读取文件指令](images/S6a-read-prompt.png)

![S6b：read 工具、实验代号和三条 P4 日志](images/S6b-read-result-and-log.png)

**谁实际读了文件？** 远程模型给出 `read` 工具调用请求；本机 `coding-agent` 提供的 `read` 工具执行文件读取。源码 `packages/coding-agent/src/core/tools/read.ts` 的默认实现调用 `fs/promises.readFile`。`agent` 循环负责执行工具并把结果加入对话上下文。

**下一轮模型请求多带了什么？** B 的第二次请求在原有用户指令和模型工具调用记录之外，加入了 `read` 返回的工具结果，其中包含文件内容 `ZSY-P4-01`。`[P4] 工具结果已加入上下文` 出现在第二条“即将请求模型”之前，正好对应这一步。A 没有工具结果，因此只需一次模型调用。

下图根据 A/B 两次会话的实际记录用 Visio 绘制。横向主流程展示首次模型调用；判断菱形分出 A 的直接回答和 B 的本地 `read`、工具结果回传及第二次模型调用。[下载可编辑的 Visio 原文件](images/pi-agent-flow-horizontal.vsdx)。

![横向 Visio 流程图：直接回答与 read 工具调用的 A/B 分支](images/pi-agent-flow-horizontal.png)

图中的 B 分支对应本次观察：远程模型提出读取请求，本地工具读取文件，结果由 `agent` 加入上下文，再经 `ai` 发起下一次模型请求。

资料：[实践课 4 作业说明](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/04-Pi-Agent-run.md)、[小组代码仓库](https://github.com/liushuchang1/pi-hunnu-2026)。
