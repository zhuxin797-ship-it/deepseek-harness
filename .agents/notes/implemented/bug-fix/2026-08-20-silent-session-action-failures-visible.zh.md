# Agent Note：静默的会话动作失败变为可见

Status: implemented

[English](2026-08-20-silent-session-action-failures-visible.md) | 中文

## 问题

两个客户端动作只把失败写进控制台，用户既看不到原因也没有重试入口。

- **分支**：`forkAt` 调用 `sessions.fork`（业务或传输失败时以 `SessionForkError` 拒绝），空 `.catch` 吞掉了拒绝。`fork-unavailable` 拒绝后源视图看起来没有变化，读者得不到任何提示。
- **加载更早历史**：`Session.loadOlder` 在 `!result.ok` 时直接返回，传输失败只 `console.error`。一页失败（例如 `Failed to fetch (internal)` 的传输场景）后读者看不到错误、也没有重试入口。

## 决策

- `forkAt` 通过会话输入 shell 的提示通道（`inputHub.shell(sessionId).notify('error', …)`）上浮拒绝，携带被抛出的消息。裸 child id 流程不变：`ISessions.fork` 已经解包 manager 的 RPC 信封并在失败时拒绝。
- `Session` 新增 `olderError: RpcError | null` 快照字段。`loadOlder` 每页开始前清除它，业务失败记录 `result.error`，传输失败记录 `transportError(error).error`，并在快照中暴露。`ChatView` 用新的 `chat.loadOlderError` 文案（两种语言）渲染它并给出重试提示；原有"加载更早"按钮即重试入口。
- `SessionManager.fork` 的 JSDoc 现在如实描述其返回：`{ ok: true, value: { sessionId } }` RPC 结果信封，而非裸 child id。

## 备选方案

- **在调用方解包分支信封**：拒绝。`sessions.fork` 是 `ISessions` 服务，已返回裸 `SessionId` 并在失败时拒绝；把它的结果当成 manager 的信封会破坏打开。
- **把历史分页断裂作为 `olderError` 上浮**：暂缓。页面间隙是闭合 `RpcError` 联合之外的客户端数据完整性问题；`loadOlder` 对该分支保留 fail-soft 停止。

## 影响

分支拒绝与更早历史分页失败现在带码带消息可见，"加载更早"按钮同时充当重试。会话快照多一个字段；runtime 与 conversation 客户端 bundle 需从源码重建。

## 测试

本提交是源码变更；此 clone 未安装 workspace（无 `node_modules`），未做类型检查与测试。PR 前的预期验证：runtime 会话套件覆盖 `loadOlder` 业务失败与传输失败记录及重试清除；ui-conversation 分支提示 spec；`ChatView` 的 `chat.loadOlderError` 渲染 spec；组装后的 web 快照（`DSH_SNAPSHOT=replay pnpm run test:web`）。
