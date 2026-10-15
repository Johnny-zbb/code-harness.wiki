**DeepSeek“暂停后继续”原理：基于 REA 与线上前端脚本的研究**

研究日期：2026-10-15。目标为用户提供的 DeepSeek 会话及其“停止／继续生成”功能。

**结论：客户端把“停止输出”“继续生成”“恢复流”拆成三种操作。继续生成会发起新的 HTTP/SSE 请求，以会话 ID 和原消息 ID 为依据，在原回复上同步和追加内容。前端证据不足以证明 GPU 推理任务或 KV Cache 被原地冻结并恢复。**

本次实际使用 `rea-agents@6.5.0` 分析了线上发布的两个 JavaScript 文件。登录前目标链接跳转到登录页；用户完成登录后，内置浏览器的 DOM 和 CDP 读取持续超时。因此，下述接口、参数和消息处理均为当前线上脚本的静态证据，没有把按钮点击或服务端内部行为写成已复现事实。指定会话的正文未成功读取。

| 用户看到的行为 | 客户端接口 | 含义与证据边界 |
| --- | --- | --- |
| 停止生成 | `POST /api/v0/chat/stop_stream` | 将停止意图与消息标识发给服务端，并标记本地控制器 |
| 继续生成 | `POST /api/v0/chat/continue` | 按原会话／消息发起续写请求，参数含 `fallback_to_resume: true` |
| 网络中断或重新进入会话后恢复 | `POST /api/v0/chat/resume_stream` | 按消息恢复接收；客户端兼容 SSE 和完整消息响应 |

以上三个路由及请求体均出自 [DeepSeek 线上主脚本](https://fe-static.deepseek.com/chat/static/main.a6bd2c6c8d.js)。

**停止时发生什么**

压缩脚本中的 `EL` 函数先从当前会话的活动中取得停止目标，再对控制器调用 `markUserStopped()` 和 `cancel()`，随后发送：

```http
POST /api/v0/chat/stop_stream
Content-Type: application/json

{
  "chat_session_id": "<当前会话 ID>",
  "message_id": "<当前活动对应的停止目标 ID>"
}
```

这里的 `message_id` 来自活动的 `stopTarget`，不宜在所有时序下直接等同于页面上已经显示的 assistant ID。脚本还有独立的请求 ID／响应 ID 同步逻辑。

普通的 `abortCompletion` 调用 `EL(..., {stopNetwork: false})`。也就是说，普通停止路径依赖向后端发送停止请求；它并不是只在浏览器里立即执行一次 `abort()`。启用 `stopNetwork: true` 的路径另设了 6 秒后强制中断流的兜底。`cancel()` 在此处记录取消请求，`abortStream()` 才调用底层中断函数。

停止控制器没有清空已生成的正文；尚未变成真实回复的临时占位消息可能被清理。服务端如何处理停止请求、何时停止模型计算，仍须服务端证据或运行时观测确认。

**什么时候出现“继续生成”**

`sN` 是按钮显示条件。它要求：消息存在、角色为 assistant、UI 状态不是 WIP、UI 状态为 `INCOMPLETE`，且没有子消息。可以理解为：这条回复未完成，并且后面还没有接着产生新的消息。

因此，已有半段文字并不自动意味着按钮一定出现；消息状态和分支位置也参与判断。

**点击继续后发生什么**

按钮调用 `continueCompletion`。`Ek.prepare` 绑定原 assistant ID 和其父消息 ID，设置 `isContinuing`，清除本地中断标记，并把已有回复文字交给显示状态管理器。执行器随后以 `scene: "continue"` 发起请求。以下是根据脚本整理的请求体，属于协议摘录：

```http
POST /api/v0/chat/continue
Content-Type: application/json

{
  "chat_session_id": "<原会话 ID>",
  "message_id": "<原 assistant 消息 ID>",
  "fallback_to_resume": true
}
```

这个分支没有提交新的 `prompt`，也没有在前端创建一条内容为“继续”的用户消息。客户端交给服务端的是已有会话和消息的标识。由此可推断，服务端负责根据这些标识定位需要续写／恢复的内容和状态；具体存储介质与上下文重建方法不可从该请求体确定。

`fallback_to_resume` 是脚本明确设置的字段。结合恢复完整消息的处理，可以推断它用于兼容续写与恢复接收的情形；服务端何时选择该回退分支，前端代码没有给出完整规则。

```mermaid
sequenceDiagram
    participant U as 用户
    participant F as 前端消息状态
    participant S as DeepSeek 服务端
    U->>F: 停止
    F->>S: POST stop_stream（会话与停止目标）
    Note over F: 保留已生成内容
    U->>F: 继续生成
    F->>S: POST continue（原会话、原消息、fallback_to_resume）
    S-->>F: SSE 首条 delta：SET 消息快照
    S-->>F: 后续 delta：SET / APPEND
    F-->>U: 在原回复位置继续显示
```

图中展示的是脚本规定的客户端协议流程，不是本次会话的实际网络时间线。

**为什么显示出来像“接着写”**

续写执行器处理首条 `delta` 时调用 `x6`。该函数明确要求首条操作为 `SET`，否则抛出“首条 delta 必须为 SET 操作”。它从 `value.response` 取得消息 ID、状态、fragments 等，构造消息快照，再交给 `upsertAssistantMessage` 同步。

后续增量进入 `applyDeltaToMessage`。该方法按 `path` 修改目标消息，支持 `SET` 和 `APPEND` 两种操作。因此，客户端不是把新请求返回的每个字符串无条件拼到旧文字后面，而是先同步消息，再按补丁更新。这种设计支持旧内容校准、内容片段追加和状态更新，也解释了如何避免把已有前缀再显示一遍。

这里确认的是客户端支持的协议。服务端实际在一次续写中返回哪些字段、是否对旧内容做修改，本次没有抓包验证。

**断线恢复为什么是另一回事**

`Eo` 执行器使用 `scene: "resumeStream"`，发送 `chat_session_id` 与 `message_id`。响应可能继续以 SSE 到来，也可能通过 `resumeMessageGotFullMessage` 事件交给 `completeMessage`，直接同步完整消息。

此外，`resumeLatestMessageAsNeed` 会在读取会话历史后，对仍为 WIP 的消息调用恢复逻辑。流意外结束后也有自动恢复尝试；代码包含时间窗、重试间隔和终止条件。因此，“重新打开页面还接着显示”不能单独作为模型被暂停并恢复的证据：客户端本身就有重新接收／同步已有任务结果的机制。

**能确认到哪一层**

| 判断 | 本次证据支持程度 |
| --- | --- |
| 停止会调用独立的后端停止接口 | 线上脚本明确规定 |
| 继续会发起新的 HTTP/SSE 请求 | 线上脚本明确规定 |
| 续写使用原会话与原消息标识，不发送新的用户 prompt | 线上脚本明确规定 |
| 首条消息快照与后续补丁共同更新回复 | 线上脚本明确规定 |
| 服务端负责按消息标识取得续写所需状态 | 根据请求参数与客户端处理推断 |
| 暂停后保留同一 GPU 任务、KV Cache 或推理调度位置 | 无法从前端证明 |
| 服务端从已有 token 前缀重新构建上下文 | 属于兼容该协议的一种实现，尚未验证 |
| 指定会话中点击按钮的具体网络时序 | 本次未完成抓包 |

如果要进一步区分服务端是否复用推理缓存，需要服务端实现、相关遥测或能够区分两种实现的运行时实验；仅观察 UI 或 SSE 连接重新建立并不足够。

**REA 取证记录**

- 工具：`rea-agents@6.5.0`，使用现有 Node.js `24.19.0` 运行公开 CLI。
- 页面入口：`https://chat.deepseek.com/`。
- 采集时间：2026-10-15 14:40:10，Asia/Shanghai。
- HTML 中的前端 commit：`f92f568b`。
- 主脚本：`main.a6bd2c6c8d.js`，SHA-256 为 `6546b1326cdd4b6dd59eb2d7ad7f2ac32f0974d7a2f0e17b4fb6601bbbe79034`。
- 另一个选定脚本：`default-vendors.3473f64207.js`。
- REA 解析了 2 个 JavaScript 文件，识别 807 个模块，解析失败数为 0。
- 完整分析 Evidence ID：`ev_88d85c86bc1c28ec6058c0fd366a36627417d3f35566110cc02c95fe732a146a`。
- 应用图覆盖为 partial；语义图达到每文件 20,000 节点上限并报告截断。不能据此宣称获得了完整调用图。本文关键判断另行核对了原脚本中的相关函数和请求分支。
- REA 自动可读源码恢复需要当前环境没有的 Wakaru Linux x64 提供器，因此本文没有声称已完成该项恢复。

执行的核心命令如下；路径表示本次本地输入，命令解析脚本而不执行网页代码：

```text
rea analyze-javascript-application <本地脚本目录>
  --source-path main.a6bd2c6c8d.js
  --source-path default-vendors.3473f64207.js
  --format json --full-output
```

配套的 `deepseek-pause-resume-evidence.json` 保存了原始源码摘录、UTF-16 字符偏移、主脚本摘要、REA 的停止接口节点与覆盖范围。它是便于审阅的派生摘录，不是完整 Evidence 的替代品。完整 Evidence 留存在本次工作目录的中间产物中。

方法参考：[REA 浏览器观察](https://github.com/morluto/rea/blob/main/docs/browser-observation.md)、[网页脚本导出与静态分析](https://github.com/morluto/rea/blob/main/docs/website-script-export.md)。
