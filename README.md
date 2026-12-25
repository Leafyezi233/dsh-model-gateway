# 模型中转站（`@leaf233/dsh-model-gateway`）

给 DeepSeek Harness（DSH）加上一套标准模型中转接口，把 DSH 里已经接入的大模型（比如 `@tnnevol/dsh-codebuddy` 等 provider）转成标准的 **OpenAI Chat Completions**、**OpenAI Responses** 和 **Anthropic Messages** 接口，方便外部脚本、SDK 和各种 Agent 工具直接调用。

插件**不会接触任何账号密码或凭据**：所有请求都通过 DSH 内部的 `ctx.llm` 转发，直接复用上游插件原有的会话、token 自动刷新、账号切换和附件处理，不会和 Web 界面抢登录态。

## 快速开始

### 安装

```
# 从 npm 安装
dsh plugin --profile web add @leaf233/dsh-model-gateway

# 本地开发（file: 链接）
dsh plugin --profile web add /绝对路径/dsh-model-gateway

```

装好后重启 Web profile，默认监听在本机：

```
http://127.0.0.1:3080/v1

```

打开 **设置 → 模型中转站** 可以查看接口地址、管理模型分组、创建或吊销 API 密钥、开关验证以及查看当前可用模型。

> 安装时用的包名是 `@leaf233/dsh-model-gateway`，但配置文件 `cordis.patch.yml` 里的 `id` 和 DSH 模型选择器里的 provider 名称都是不带前缀的 `dsh-model-gateway`，不用改旧配置和分组名。

### 支持的接口

| 方法 | 路径 | 说明 | 
| ----- | ----- | ----- | 
| `GET` | `/v1/models` | 列出所有已注册 provider 的模型和已启用的模型分组 | 
| `POST` | `/v1/chat/completions` | OpenAI Chat Completions（支持 `stream: true`、工具调用、图片与文件输入） | 
| `POST` | `/v1/responses` | OpenAI Responses（支持 `stream: true`、`function_call` / `function_call_output` 与 `input_file`） | 
| `POST` | `/v1/messages` | Anthropic Messages（支持 `stream: true`、`tool_use` / `tool_result`、`document` 与 `thinking` 映射） | 

这三个接口共用同一套路由、分组切换和用量统计（缓存读写的 token 会一并算进 input）。没建密钥也没配固定密钥时默认不验证；创建第一个密钥后会自动开启验证，请求时支持用 `Authorization: Bearer` 或 `x-api-key` 传密钥。

#### OpenAI SDK 示例

```
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:3080/v1", api_key="sk-dshgw-...")
resp = client.chat.completions.create(
    model="codebuddy_deepseek-v4.1-flash",  # 也可以直接填分组名，如 "fast-chat"
    messages=[{"role": "user", "content": "你好"}],
)
print(resp.choices[0].message.content)

```

#### Anthropic SDK 示例

```
import anthropic

client = anthropic.Anthropic(base_url="http://127.0.0.1:3080", api_key="sk-dshgw-...")
msg = client.messages.create(
    model="codebuddy_deepseek-v4.1-flash",
    max_tokens=512,
    messages=[{"role": "user", "content": "你好"}],
)
print(msg.content[0].text)

```

#### 图片、文件与思考参数说明

* **图片与文件输入**：除了 `image_url`（data URL 或远程链接），还支持 OpenAI `file`（`file_data` data URL）、Anthropic `document`（`base64` / `url` / `text`）和 Responses `input_file`，都会先存进 DSH 的附件服务再传给模型；暂不支持只传 `file_id` 引用文件，会直接返回 `400 unsupported_content`。

* **Anthropic `thinking`**：`thinking: { type: "enabled", budget_tokens }` 会按预算换算成对应的推理强度（`≤2048` 对应 low，`≤8192` 对应 medium，其余为 high）。

* **错误格式与日志**：`/v1/messages` 报错时统一按 Anthropic 的格式 `{ type: "error", error: { type, message } }` 返回；上游有返回 `system_fingerprint` 或 `x-upstream-request-id` 时会原样带上；如果请求里传了插件不认识的顶层字段，会在日志里打一条 `warn` 列出这些被忽略的字段。

### 模型名写法

不同供应商的模型 ID 可能会重名，建议统一写成 `供应商_模型`（用下划线可以避免被某些客户端当成路径分隔符）：

| 写法 | 示例 | 说明 | 
| ----- | ----- | ----- | 
| `供应商_模型` | `codebuddy_deepseek-v4-flash` | 推荐，不会重名，和 `/v1/models` 返回的一致 | 
| `供应商/模型` | `codebuddy/deepseek-v4-flash` | 旧写法，保持兼容 | 
| 裸模型名 | `glm-5.2` | 先查 `defaultProvider`，再找全局唯一匹配；如果多个供应商都有这个模型，会返回 `400` 并列出可选的全名 | 

## 模型分组与调度

**分组就是一组备选模型加上切换规则。** 调用分组名时，插件按规则依次尝试列表里的模型，谁先正常回复就用谁。插件也会把自己注册成 DSH 里的 `dsh-model-gateway` provider，所以在 **DSH 聊天界面的模型选择器** 和 **外部 `/v1` 接口** 里都能直接选分组。

* **命名规则**：只允许字母、数字、`-` 和 `.`，且必须以字母或数字开头（不能用下划线，避免和 `供应商_模型` 的格式撞车）。

* **普通分组和组合分组**：普通分组里放具体模型；组合分组里放已有的普通分组，写法是 `dsh-model-gateway_<分组名>`（最多套一层，内置了防循环引用检查；如果里面的普通分组被删了或改名了，设置页会把失效项标出来）。

### 调度预设

| 预设 | 行为 | 
| ----- | ----- | 
| 顺序（默认） | 从上到下依次试，前面的用不了就换下一个（适合按额度轮换，也利于保持 prompt cache 命中） | 
| 均衡 | 每次请求轮流从不同模型开始试，把请求摊到各个模型上，失败时依然会按顺序往后试 | 
| 随机 | 每次请求随机打乱顺序，失败时依然会按顺序往后试 | 
| 顺序 + 限流重试 | 按顺序试，遇到 `RATE_LIMIT` 限流时先在当前模型重试，不行再换下一个 | 

> 底层把切换策略（`strategy`：`sequential` / `round-robin` / `random`）和限流重试次数（`retry429`：`0–3`）分开存，需要其他组合可以直接改 `~/.dsh/model-relay-groups.json`。另外，均衡和随机模式会把多轮对话打散到不同模型上，上游的 prompt cache 命中率会下降。

### 切换与统计规则

* **什么时候会切换模型**：只有在当前模型**还没开始输出任何内容**时报错，才会切到下一个模型；一旦已经开始吐出正文、思考过程或工具调用，中途断了就不会重试或切换，避免输出重复内容。只收到 `usage` 不算开始输出；客户端主动取消（`ABORTED`）也不会切换。

* **限流重试（`retry429`）**：只对 `RATE_LIMIT` 生效（`QUOTA` 额度用光不重试），单个模型最多等 2 秒（有 `Retry-After` 就按它的时间等，超过 2 秒直接换下一个）。因为 DSH 聊天界面外层自己还有 `dsh-llm-retry` 重试，给本体聊天用的分组建议把 `retry429` 设为 `1`。

* **上下文和思考档位**：分组对外报的上下文长度取所有成员里的最小值（只要有一个未知就不报，免得误触发压缩）；思考档位取所有成员都支持的交集，不设默认值（通过 `/v1` 调用时，如果选中的模型不支持请求里的 `reasoning_effort`，会忽略这个参数、打一条警告日志后继续请求）。

* **调用统计**：设置页上的实时徽章按每个模型**最近 20 次**调用的成功率算（不算请求参数错误和主动取消）。按天和按小时的汇总数据会异步存到 `~/.dsh/model-relay-stats.json`（默认留 90 天，每次写入前会备份成 `.bak`，不会保存对话内容或密钥）。

## 密钥安全与局域网访问

* **密钥保存方式**：服务端只在 `~/.dsh/model-relay-keys.json` 里存 SHA-256 哈希（文件权限 `0600`，如果权限被改宽会自动拒用），明文只在创建弹窗里显示一次。把最后一个密钥删掉后接口依然是锁住的，需要手动点「关闭鉴权」才会重新开放。

* **反向代理注意**：外部调用尽量直连 DSH 的监听端口（也就是设置页里显示的 Base URL），别绕过会改写路径前缀的反向代理（比如飞牛统一网关），不然流式输出（SSE）容易出问题。设置页自己走相对路径 `api/model-relay` 并复用 DSH 登录态，不受影响。

* **局域网访问**：DSH Web 默认只监听本机 `127.0.0.1`。如果想让同一局域网里的其他设备连进来，在 `cordis.patch.yml` 里配置 `lanPort`（比如 `3081`），**一定要先创建 API 密钥**，并在系统防火墙里放行对应 TCP 端口。设置页会自动跳过 Docker/libvirt/VPN 等虚拟网卡，优先显示默认网卡的局域网 IP。

## 配置参考

在 `profiles/web/cordis.patch.yml` 里按 `id: dsh-model-gateway` 覆盖配置（所有项都是可选的；**不要**在这里改 `connection`，否则会把默认依赖冲掉）：

```
- id: dsh-model-gateway
  inject:
    - llm
    - webServer
  config:
    path: /v1                        # HTTP 路径前缀，默认 /v1
    apiKeys:                         # 固定密钥（和设置页建的密钥同时生效；填了之后设置页不能关闭鉴权）
      - sk-your-key
    providers:                       # 只对外暴露这些 provider；填 [dsh-model-gateway] 可只暴露分组
      - codebuddy
    defaultProvider: codebuddy       # 填裸模型名时优先查这个 provider
    cors: true                       # 是否返回 CORS 响应头，默认 true
    keysFile: /path/to/keys.json     # 默认 <DSH_HOME>/model-relay-keys.json
    groupsFile: /path/to/groups.json # 默认 <DSH_HOME>/model-relay-groups.json
    lanPort: 3081                    # 局域网独立端口；false 关闭，0 由系统自动分配
    lanHost: 0.0.0.0                 # 局域网监听地址，默认 0.0.0.0
    statsPersist: true               # 是否按天保存统计，默认 true
    statsFile: /path/to/stats.json   # 默认 <DSH_HOME>/model-relay-stats.json
    statsRetentionDays: 90           # 统计保留天数（1–365），默认 90
    explicitEmptyTools: false        # 无 tools 请求是否显式传 tools: []（可填 true 或指定 provider 列表，适配 Agent 类插件）

```

## 使用限制与排查

* **目前不支持的内容**：只做模型列表和对话接口，没有 `/v1/embeddings` 和 `/v1/images`；请求体最大 `32 MiB`（超出会返回 `413`）；传图片和文件需要 DSH 挂载了 `ctx.attachments`；DSH 自己的聊天窗口走内部通道，不经过 `/v1`，开了接口密钥验证也不会影响本体聊天。

* **怎么排查问题**：响应头里的 `x-relay-group` 和 `x-relay-model` 会标出这次实际命中的分组和模型；如果在「设置 → 模型」里看得到卡片，但聊天窗口的模型选择器里选不到，通常是模型目录格式被 DSH 拒掉了，去启动日志里搜 `dsh-model-gateway 加载失败` 就能看到具体原因。

### 各种失败分别会怎样

下表 `/v1` 状态与 DSH 重试行为由 `test/verify-table.mjs` 对真实 `LlmService` 持续校验（若上游自带 HTTP 状态码则优先透传；`Retry-After` 仅在首个流式分片发出前可输出，毫秒向上取整到至少 1 秒）：

| 上游失败码 | `/v1` 状态 | `Retry-After` | DSH 本体是否重试 | 
| ----- | ----- | ----- | ----- | 
| `RATE_LIMIT` | `429` | 有则输出 | 会 | 
| `SERVER` | `502` | 有则输出 | 会 | 
| `TIMEOUT` | `502` | — | 会 | 
| `TRANSPORT` | `502` | — | 会 | 
| `EMPTY_RESPONSE` | `502` | — | 会 | 
| `QUOTA` | `429` | 有则输出 | 不会 | 
| `AUTH` | `401` | — | 不会 | 
| `INVALID_CREDENTIAL` / `MISSING_CREDENTIAL` | `401` | — | 不会 | 
| `UNSUPPORTED_REASONING_EFFORT` | `400` | — | 不会 | 
| `CONTEXT_WINDOW_EXCEEDED` | `400` | — | 不会 | 
| `INVALID_REQUEST` | `400` | — | 不会 | 
| `ABORTED` | `499` | — | 不会 | 
| 其它 / 未知 | `502` | — | 不会 | 

<details>
<summary>DSH 版本兼容说明（0.1.2-rc.1 – 0.3.0-rc.1+）</summary>

`package.json` 的 `engines.dsh` 和六个 `@deepseek-ai/dsh-*` peer 依赖都声明了下面六段版本范围（`compatibility.json` 只是说明文件，实际运行时以 `package.json` 为准）：

```
"engines": {
  "dsh": "0.1.2-rc.1 || ^0.1.5-rc.2 || ^0.1.6-alpha.1 || ^0.1.7-alpha.1 || ^0.2.0-rc.1 || ^0.3.0-rc.1"
}

```

* **0.1.2-rc.1**：改用请求级的 `options.system`（不再引入已移除的 `createSystemMessage`），设置页的 `Tag` 组件换成 `Pill`，去掉了会覆盖依赖的 `connection` 配置。

* **0.1.7+**：通过 `lib/host-compat.js` 在运行时自动识别新版/旧版设置注册接口和 `schemastery` 的 `.volatile()`。

* **0.2.0+**：设置页图标在 `Icon*OutlineRegular` 和旧版 `Icon*Outline16` 之间自动兼容，0.1.5 到 0.3.0 都能正常显示。

* **0.3.0-rc.1+**：已在真实 `0.3.0-rc.4`（Node 24、React 19、Cordis 4.2.x、`dsh-llm` 原生 `role: 'tool'` 消息）环境下测试通过。

</details>

## 开发与测试

```
npm run check   # 语法检查（全部 lib/*.js）
npm test        # 独立进程运行全部 16 个测试套件（单个失败不会中断后面的测试）

```

常用单跑命令：

```
node test/gateway.test.mjs       # 三种接口转换 + 路由 + 分组切换 + 设置页接口 + 状态码/Retry-After
node test/adapter-real.test.mjs  # 直连真实 dsh-llm 服务测试模型能力和思考档位
node test/failure-code.test.mjs  # 验证 GatewayError 的失败码和重试提示能完整传过 DSH 边界
node test/verify-table.mjs       # 核对上面的失败映射表，确保文档和实际代码一致

```

* **Windows 已知测试差异**：Windows 上有 3 个和系统环境相关的已知失败用例（`gateway.test.mjs` 的 `/proc/net/route` 局域网地址过滤、`keys.test.mjs` 的 2 个 POSIX `0600` 权限检查），其余用例都会通过。

* **本地开发硬链接提示**：pnpm 安装 `file:` 本地路径用的是硬链接，部分编辑器保存时「先写临时文件再替换」会把硬链接弄断，导致运行着的还是旧代码。改完代码没生效时，先用 `diff -r lib/ <profile>/node_modules/@leaf233/dsh-model-gateway/lib/` 对比一下，不一致就重新 `remove` 再 `add`，或者改用 `link:` 依赖。

## License

Apache-2.0。本项目最初基于 [qilin-zhu/dsh-model-relay](https://github.com/qilin-zhu/dsh-model-relay) 演进而来。
