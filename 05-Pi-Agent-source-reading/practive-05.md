# 实践课 5：Pi Agent 源码泛读与功能定位

## 第一章 实验概况

| 项目       | 内容                                                                                                                                      |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 姓名 | 周姝奕                                                                                                                                     |
| 学号     | 202430224079                                                                                                                        |
| 作业说明     | [实践课 5：Pi Agent 源码泛读与功能定位](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/05-Pi-Agent-source-reading.md) |
| 小组代码仓库   | [liushuchang1/pi-hunnu-2026](https://github.com/liushuchang1/pi-hunnu-2026)，本地 `zsy` 分支                                                 |
| 个人报告仓库   | [jully-91/pi-agent-report](https://github.com/jully-91/pi-agent-report)                                                                 |
| 运行环境     | Windows PowerShell；本地构建的 Pi `v0.85.1`；模型 `deepseek-v4-pro`                                                                              |

**实验目标：** 从一次真实的文件读取和一次会话恢复，定位 Pi 的输入入口、Agent 循环、模型请求、工具执行及会话历史恢复路径。本次只创建交接文件并运行 Pi，未为实践 5 修改源码。

> 交接单中的 `npm run demo -- --profile zsy-339` 仅用于验证会话是否记住完整命令，本实验没有执行该命令。

## 第二章 任务 A：单轮交互与 `read` 工具调用

### 2.1 准备与操作

在仓库根目录用 PowerShell 生成随机标识并写入两行交接内容：

```powershell
$tag = 'zsy-' + (Get-Random -Minimum 100 -Maximum 1000)
Set-Content -LiteralPath .\handoff.txt -Value @(
  '待办：补充 README 的启动说明'
  "启动命令：npm run demo -- --profile $tag"
) -Encoding utf8
Get-Content .\handoff.txt
node .\packages\coding-agent\dist\cli.js
```

本次生成的标识是 `zsy-339`。交接单内容如下：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile zsy-339
```

提问时只给文件名，没有透露启动命令。文件创建截图：

![交接单：handoff.txt 的两行内容](images/01-handoff.png)

Pi 中输入：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

### 2.2 实际结果

| 观察项  | 结果                                          |
| ---- | ------------------------------------------- |
| 工具执行 | 本地 `read` 调用 1 次，读取 `handoff.txt`           |
| 模型请求 | 2 次：先提出工具调用，再根据工具结果回答                       |
| 最终回复 | 原样给出待办和 `npm run demo -- --profile zsy-339` |

截图中同一条 `read` 先后显示进行中和完成状态。保存的会话文件只有 **1 条工具调用**和 **1 条工具结果**。

![单轮交互：read 工具读取交接单并回答](images/02-read-result.png)

### 2.3 文件读取的代码级时序图

图 1 按实际发生的顺序画出两次模型请求，以及两次请求之间的本地文件读取。五条生命线分别对应用户、交互与会话层、Agent 执行层、模型请求层和 `read` 工具。

![图 1：Visio 绘制的单轮文件读取代码级时序图](images/figure-1-read-sequence.svg)

**查看大图：** [SVG 原图（可放大）](images/figure-1-read-sequence.svg) · [PNG 备用图](images/figure-1-read-sequence.png) · [Visio 可编辑文件](images/figure-1-read-sequence.vsdx)。

图中的关键位置如下。`coding-agent` 表示 `packages/coding-agent/src`，`agent` 表示 `packages/agent/src`。

| 阶段       | 文件                                                                             | 关键行为                                                                           |
| -------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| 输入       | `coding-agent / modes/interactive/interactive-mode.ts`                         | 编辑器 `onSubmit` 接收文本；`getUserInput()` 将其交给 `session.prompt()`。                  |
| Agent 循环 | `coding-agent / core/agent-session.ts`、`agent / agent.ts`                      | `_runAgentPrompt()` 调用 `Agent.prompt()`。                                       |
| 模型请求     | `agent / agent-loop.ts`                                                        | `streamAssistantResponse()` 通过 `streamFunction()` 调用 AI 适配器；适配器与远端模型交换请求和流式响应。 |
| 文件读取     | `coding-agent / core/tools/read.ts`                                            | `ops.readFile()` 使用 `fs/promises.readFile` 取得 `Buffer`，再按 UTF-8 解码。            |
| 显示与保存    | `coding-agent / core/agent-session.ts`、`modes/interactive/interactive-mode.ts` | `message_end` 写入会话文件；`message_update` 和 `tool_execution_end` 更新界面。             |

## 第三章 任务 B：恢复旧会话与新建会话

### 3.1 对照步骤

1. 完成 A 后按 `Ctrl+D` 退出。在同一仓库根目录恢复旧会话：

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

2. 确认 Pi 显示 A 的提问、`read` 结果和回答，然后输入：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

3. 输入 `/new`，看到 `New session started` 后，保持同一模型，原样再问一次。

### 3.2 结果对照

| 情况         | 可用的会话历史               | 本次新增工具调用 | 实际回答                                   |
| ---------- | --------------------- | -------- | -------------------------------------- |
| `-c` 恢复旧会话 | 包含 A 的提问、`read` 结果及回答 | 无        | 写出 `npm run demo -- --profile zsy-339` |
| `/new` 新会话 | 没有 A 的交接单内容           | 无        | 说明缺少完整命令，未编造标识                         |

**核对方法：** 按提问顺序检查 Pi 保存的会话文件。恢复会话中的唯一 `read` 属于 A 阶段，B 的两次提问后均没有工具调用记录。终端曾短暂重绘旧工具行，因此以保存的调用记录判断实际执行次数。

**主要证据：恢复会话的回答**

![恢复会话：依据旧记录写出完整命令](images/04-resumed-answer.png)

**主要证据：新会话的回答**

![新会话：相同提问，但缺少旧会话中的命令](images/05-new-answer.png)

**补充证据：`-c` 启动命令与恢复出的 A 阶段记录**

![使用 -c 启动并恢复 A 的聊天记录](images/03-continue.png)

![恢复后的旧会话仍包含 A 阶段的 read 结果和命令](images/03b-restored-history.png)

### 3.3 恢复与新建会话的两条分支

图 2 从 A 阶段结束开始，左侧为 `-c` 恢复旧会话，右侧为 `/new` 新建会话；两边使用相同提问，模型收到的会话历史不同。

![图 2：Visio 绘制的恢复旧会话与新建会话双分支流程图](images/figure-2-session-branches.svg)

**查看大图：** [SVG 原图（可放大）](images/figure-2-session-branches.svg) · [PNG 备用图](images/figure-2-session-branches.png) · [Visio 可编辑文件](images/figure-2-session-branches.vsdx)。

| 分支    | 源码入口                                                                                                                                   | 发给模型的历史                      |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| 恢复旧会话 | `packages/coding-agent/src/main.ts` 的 `-c` 分支调用 `SessionManager.continueRecent()`；`session-manager.ts` 的 `buildSessionContext()` 构造消息。 | A 的用户提问、工具调用、工具结果和回答，再加本次提问。 |
| 新建会话  | `packages/coding-agent/src/core/agent-session-runtime.ts` 的 `newSession()` 创建空历史会话。                                                    | 只有本次提问，没有 A 读到的命令。           |

## 第四章 实验总结

本实验先把随机生成的完整启动命令写入 `handoff.txt`，再让 Pi 使用 `read` 读取文件；随后分别恢复旧会话和新建会话，用相同提问比较结果。任务 A 中，保存的记录显示 **1 次本地 `read` 工具调用、2 次模型请求**。任务 B 的两次提问均没有新增工具调用：恢复会话给出完整命令，新会话说明缺少命令。

终端交互界面曾短暂重绘工具行，单看画面容易误判执行次数。本报告结合会话文件核对工具调用记录，再对照源码中的模型请求、文件读取和会话构造位置，确认了图 1 与图 2 的调用顺序。本次只验证这一组文件读取和会话操作，未执行交接单里的启动命令，也未修改实践 5 的源码。

## 第五章 结论

Pi 先通过模型请求决定调用 `read`，由本地工具读取文件并把结果加入上下文，再发起第二次模型请求生成回答。使用 `-c` 恢复会话时，旧消息随新提问进入模型上下文，因此能写出 `zsy-339`；使用 `/new` 新建会话时，旧消息不再进入上下文，因此只能说明完整命令未知。两次提问的目录和模型相同，结果差异来自会话历史。

参考：[实践课 5 作业说明](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/05-Pi-Agent-source-reading.md)、[小组代码仓库](https://github.com/liushuchang1/pi-hunnu-2026)。
