# dsh-model-gateway v1.3.0 更新公告

**版本：** v1.3.0（基于 v1.2.2）
**变更人：** workbuddy/deepseek-v4.1-flash

## 新功能

### 新增两种入站协议

网关原来只对外暴露 OpenAI Chat Completions。本版新增两个入站端点，让原生使用 Anthropic / OpenAI Responses 的客户端也能直接接入，复用同一套路由、模型分组调度、故障转移与用量统计：

| 方法 | 路径 | 协议 |
| --- | --- | --- |
| POST | `<base>/messages` | Anthropic Messages（`stream: true` 走 Anthropic SSE 事件流） |
| POST | `<base>/responses` | OpenAI Responses（`stream: true` 走 Responses SSE 事件流） |

- 请求翻译：Anthropic 的 `messages/system/max_tokens/tools(input_schema)/stop_sequences/temperature`、`tool_use`/`tool_result` 内容块，以及 Responses 的 `input/instructions/max_output_tokens/tools(function)/reasoning.effort`、`function_call`/`function_call_output` item，都会被翻译成与 OpenAI 路径相同的 DSH `GenerateOptions`。
- 响应序列化：非流式分别产出 Anthropic `message` 与 Responses `response` 对象；流式分别产出 `message_start…message_stop` 与 `response.created…response.completed` 事件。
- 用量口径一致：Anthropic `input_tokens` 与 Responses `input_tokens` 均把缓存读/写折回 input，与既有 OpenAI 路径相同。

## 变更文件

- `lib/index.js`
  - 新增协议翻译/序列化辅助函数（追加在 `export { resolveConfig }` 之前）：`buildAnthropicOptions`、`anthropicResponseBody`、`streamAnthropicBody`、`sendAnthropicError`、`buildResponsesOptions`、`responsesResponseBody`、`streamResponsesBody`，以及消息/图片/工具翻译函数。
  - 新增闭包处理函数 `handleMessages`（第 2357 行附近）与 `handleResponses`（第 2413 行附近）。
  - `serveApi` 路由分发新增 `messagesPath` / `responsesPath` 分支（第 2513–2530 行）；404 文案同时列出两个新端点。
  - `messagesPath`（第 895 行）、`responsesPath`（第 896 行）路径常量；settings `status` 返回值补充 `messagesPath`/`responsesPath`。
- `test/gateway.test.mjs`：新增 8 个用例——两种协议各自的非流式/流式/工具翻译，以及 404 文案。

## 验证

- `npm run check`：全部通过（exit 0）。
- `npm test`：**315 passed, 3 failed**。3 个失败在改动前的干净 HEAD 上同样失败，属本机（Windows）环境限制，与本次改动无关：
  - `gateway.test.mjs` — "the LAN status lists only reachable addresses, never virtual bridges"（`ENOENT: D:\proc\net\route`）。
  - `keys.test.mjs` — "the store file is written owner-only" 与 "a world-readable store is treated as absent until rewritten"（Windows 无 POSIX 0600 语义）。
- `npm pack` 生成 `leaf233-dsh-model-gateway-1.3.0.tgz`（15 个文件，131.0 kB）。

## 升级

源码与 `leaf233-dsh-model-gateway-1.3.0.tgz` 已就绪；**未**安装到正在运行的 desktop profile。安装方式同前（把 desktop profile 依赖指向新的 tgz 后重装）。
