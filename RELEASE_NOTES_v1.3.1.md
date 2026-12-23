# dsh-model-gateway v1.3.1 更新公告 — 保真度 P0

**版本：** v1.3.1（基于 v1.3.0）
**变更人：** workbuddy/deepseek-v4.1-flash

## 背景
网关是"翻译"而非透传：入站请求先转成 DSH 的 `GenerateOptions`（字段很窄），再交给 provider 适配器。v1.3.0 只接 `text`/`image`，file/文档被丢、`thinking` 无效、`/v1/messages` 的错误信封不一致、上游原生信息也没带出。本版做 P0 级修补（只改插件，不动 `dsh-llm` 核心）。

## 变更
- **文件/文档内容块**（此前直接丢）：
  - OpenAI chat `file`（`file.file_data` data URL → DSH `FileBlock`）
  - Anthropic `document`（`base64`/`url` → FileBlock；`text` 源 → 文本块）
  - OpenAI Responses `input_file`（`file_data` → FileBlock）
  - `file_id` 引用式不支持 → 明确 `400 unsupported_content`（不再静默丢）
- **Anthropic thinking**：`thinking:{type:'enabled',budget_tokens}` → `reasoningEffort`（≤2048 low / ≤8192 medium / 否则 high；适配器不支持则按其既有逻辑丢弃并告警）。
- **错误信封统一**：`/v1/messages` 的 400/401/404/405（含校验、鉴权、方法不符、路由解析失败）改为 Anthropic 形状 `{type:"error",error:{type,message}}`；流式开流/累计失败此前已是 Anthropic 形状。
- **上游原生信息**：`accumulate` 捕获 `finish.replayState`；chat 非流式响应补 `system_fingerprint` 与 `x-upstream-request-id` 响应头（存在时）。
- **丢弃可见**：三种协议都按"已消费字段白名单"计算未知顶层字段，出现即 `ctx.logger.warn` 列出被丢弃字段名。

## 文件
- `lib/index.js`：新增保真辅助函数（`saveFileBlock`/`openAiFileBlock`/`responsesFileBlock`/`anthropicDocumentBlock`/`droppedFields`/`mapThinkingBudget`），并在 `partsToBlocks`、`responsesToDsh`、`anthropicToDshMessages`、`buildAnthropicOptions`、`accumulate`、`handleCompletions`、`handleMessages`、`handleResponses`、`serveApi`、`sendAnthropicError` 挂接。
- `test/gateway.test.mjs`：新增 9 个 P0 用例（三种文件块、file_id 拒绝、thinking 映射、Anthropic 错误信封×2、丢弃告警、replayState）。
- `README.md`、`package.json`（v1.3.1）。

## 验证
- `npm run check`：通过。
- `npm test`：**324 passed, 3 failed**；3 个失败在干净 HEAD 上同样失败（Windows：`/proc/net/route`、无 POSIX 0600），与本改动无关。
- `npm pack`：`leaf233-dsh-model-gateway-1.3.1.tgz`。
