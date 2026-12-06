# 实践课 5：Pi Agent 源码泛读与功能定位

## 一、基本信息

| 项目 | 内容 |
| --- | --- |
| 姓名、学号 | 周姝奕，202430224079 |
| 作业要求 | [实践 05：Pi Agent 源码泛读与功能定位](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/05-Pi-Agent-source-reading.md) |
| 小组源码仓库 | [liushuchang1/pi-hunnu-2026](https://github.com/liushuchang1/pi-hunnu-2026)，`main` 分支 |
| 个人报告仓库 | [jully-91/pi-agent-report](https://github.com/jully-91/pi-agent-report) |
| 运行环境 | Windows PowerShell；本地构建的 Pi 1.5.2；模型 `deepseek-v4-pro`，推理级别 `high` |

**复现目录与基线：** `D:\pi-agent\pi-hunnu-2026-new`；提交 `e882a42a6f6f5793922d4803384f80d2429ceba4`。

**目标：** 用一次真实的文件读取，追踪输入、模型请求、工具执行和结果显示；再比较恢复会话与新建会话，把回答差异对应到源码中的历史消息处理。实践 5 没有新增源码改动；运行时出现的 `[P4]` 日志来自实践 4 留在本地工作树的两处调试语句。

## 二、任务 A：一轮提问中的文件读取

### 2.1 准备与提问

在源码仓库根目录创建 `handoff.txt`。本次随机标识为 `zsy-697`，文件实际内容为：

~~~text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile zsy-697
~~~

启动本地构建的 Pi 后，在新会话输入：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

问题里只给文件名，没有给启动命令。这里的命令是交接单中的测试文本；本实验没有执行，也没有验证它能否启动项目。

### 2.2 实际结果与证据

| 观察项 | 本次记录 |
| --- | --- |
| 本地工具调用 | `read` 读取 `handoff.txt` 一次 |
| 模型请求 | 两次：第一次返回 `read` 调用，第二次在工具结果进入上下文后生成回答 |
| 回答 | 复述待办和 `npm run demo -- --profile zsy-697` |

首次请求时，界面出现 `[P4] Agent 即将请求模型`；工具返回后又出现 `[P4] 工具结果已加入上下文` 和第二次请求日志。

![任务 A 的首次模型请求日志](images/02a-first-model-request.png)

下图同时显示用户问题、一次 `read`、交接单的两行内容，以及工具结果进入上下文后的第二次请求日志。它支持“一次工具调用、两次模型请求”的记录。

![任务 A 的 read 调用、文件内容和第二次请求日志](images/02-read-result.png)

### 2.3 从运行结果追到源码

图 1 按本次实际顺序绘制五条生命线。模型请求层包含 AI 适配器与远端模型的边界；`read` 在本地 Node 进程中读取文件，远端模型没有直接打开本地文件。

![图 1：单轮提问中的 read 调用时序](images/figure-1-read-sequence.svg)

| 阶段 | 源码位置 | 对应行为 |
| --- | --- | --- |
| 输入与显示 | `packages/coding-agent/src/modes/interactive/interactive-mode.ts:3325, 3494, 3649, 3685` | `onSubmit` 接收文本并调用 `session.prompt()`；`message_update`、`message_end` 更新界面 |
| 启动 Agent | `packages/coding-agent/src/core/agent-session.ts:1982`；`packages/agent/src/agent.ts:382` | 会话层调用 `Agent.prompt()` 开始一轮处理 |
| 请求模型 | `packages/agent/src/agent-loop.ts:251, 391–418`；`packages/coding-agent/src/core/sdk.ts:412–422` | `streamAssistantResponse()` 将消息转换为模型上下文，再调用 `streamFunction()`；本地的 `[P4]` 日志就在请求前 |
| 执行工具并回填 | `packages/agent/src/agent-loop.ts:267–286` | 模型返回 `toolCall` 后，`executeToolCalls()` 执行 `read`；结果加入 `currentContext.messages`，循环才发起第二次模型请求 |
| 读取文本 | `packages/coding-agent/src/core/tools/read.ts:68–88, 122–127, 296–308` | 默认操作提供 `createReadStream`；本次没有指定偏移或行数，满足流式范围条件，走 `selectLinesFromStream()`。特殊范围或不提供流的自定义操作才走 `Buffer` 分支 |

标注图圈出文本读取的分支。第 301–308 行同时列出流式与缓冲区两条路径；结合第 68–70 行的默认操作和第 122–127 行的范围判断，可确定本次普通文本读取走流式路径。它不等于“所有 read 调用都走流式”。

![read 工具的文本读取分支，红框为关键语句](images/code-read-highlight.png)

## 三、任务 B：恢复旧会话与新建会话

### 3.1 相同提问，两种会话

任务 A 结束后退出 Pi，在同一项目目录执行：

~~~powershell
node .\packages\coding-agent\dist\cli.js -c
~~~

界面重新显示任务 A 的问题、`read` 内容与回答，模型仍为 `deepseek-v4-pro`。

![使用 -c 后恢复出的任务 A 历史](images/03-restored-history.png)

随后输入以下问题；在 `/new` 建立新会话后，保持同一目录和模型，再原样输入一次：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

### 3.2 回答对照

| 会话 | 可用的交接单历史 | 本次回答 | 本次新增工具调用 |
| --- | --- | --- | --- |
| `-c` 恢复 | 有任务 A 读取出的两行内容 | 写出 `npm run demo -- --profile zsy-697` | 截图中未见 |
| `/new` 新建 | 没有任务 A 的内容 | 明确说缺少交接单内容，无法给出完整命令 | 截图中未见 |

恢复会话的回答引用了已存在的命令，并说明只据交接单文本起草；它没有验证该命令的用途或可执行性。

![恢复会话根据旧记录写出完整命令](images/04-resumed-answer.png)

新会话截图同时显示 `New session started` 和相同提问。模型没有臆造 `zsy-697`，而是说明信息不足。

![新会话缺少交接单历史，无法写出完整命令](images/05-new-answer.png)

### 3.3 源码解释与双分支流程图

`main.ts:479–481` 在收到 `-c` 时调用 `SessionManager.continueRecent()`；`session-manager.ts:1811–1818` 从当前项目的会话目录寻找最近文件。红框标出查找与返回会话管理器的代码。

![恢复最近会话的源码位置](images/code-continueRecent-highlight.png)

`sdk.ts:210` 用 `buildSessionContext()` 构造旧消息；`sdk.ts:403–409` 将 `existingSession.messages` 放入 Agent 的初始状态。所以恢复后的新提问能与任务 A 的工具结果一同进入模型上下文。

![恢复出的消息进入 Agent 初始状态](images/code-restored-messages-highlight.png)

输入 `/new` 则进入 `agent-session-runtime.ts:226–251`。其中 `SessionManager.create()` 创建新的会话管理器，再以它重建运行环境；普通 `/new` 没有把旧历史传给新会话。

![新建会话时创建新的 SessionManager](images/code-newSession-highlight.png)

图 2 从“任务 A 已完成”这一共同起点分开。两边输入相同，差别在于模型收到的历史消息：左边包括任务 A 的提问、工具调用、工具结果和回答；右边不包括这些消息。

![图 2：恢复旧会话与新建会话的消息对照](images/figure-2-session-branches.svg)

## 四、实验结论

1. 一轮用户输入可以包含多次模型请求。本次先由模型提出一次 `read` 调用，本地工具读到交接单后，Agent 将结果加入上下文，再请求模型生成回答。
2. 默认 `read` 对本次普通文本读取使用流式路径；源码也保留缓冲区分支，不能把两者混为一谈。
3. `-c` 恢复旧会话后，模型可使用先前读到的命令；`/new` 的新会话缺少该历史，因而无法回答完整命令。本次对照没有新增 `read` 的可见记录。

## 五、实验总结

本次用 `zsy-697` 作为交接单中的识别标记，完成一次 `read` 实验和一次恢复／新建会话对照。运行截图给出实际结果，源码位置解释请求、工具与历史消息的传递，两张图分别呈现调用顺序和会话分支。报告只保留能够对应上述结论的图；命令本身未执行，实践 5 未修改源码。

参考：[实践 05 作业说明](https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/05-Pi-Agent-source-reading.md)。
