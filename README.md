# Claude Code 遥测与隐私审计报告

**审计对象**: Claude Code 源码快照（2026-03-31 via npm source map 泄露）
**审计方法**: 静态代码分析（源码不可执行）
**审计范围**: `src/` 目录，~1,900 文件，512K+ 行 TypeScript

---

## 第一部分：数据采集点清单

### 1.1 设备标识符

| 标识符 | 源文件 | 算法 | 存储位置 | 生命周期 |
|--------|--------|------|----------|----------|
| **userID** (设备 ID) | `src/utils/config.ts:1757-1766` | `randomBytes(32).toString('hex')` → 64 字符 hex | `~/.claude/config.json` 的 `userID` 字段 | 永久持久化，跨会话不变，除非手动删除 config.json |
| **sessionId** | `src/bootstrap/state.ts` via `randomUUID()` | `crypto.randomUUID()` | 内存，不持久化 | 单次进程生命周期 |
| **消息指纹** | `src/utils/fingerprint.ts:50-63` | `SHA256(SALT + msg[4] + msg[7] + msg[20] + version)[:3]` | 附加到 API 请求 | 每次对话首条消息 |

**消息指纹详情**:
- 盐值: `59cf53e54c78`（硬编码，第 8 行）
- 输入: 首条用户消息的第 4、7、20 个字符（缺失时用 `'0'` 替代）+ 版本号
- 输出: 3 字符 hex（4,096 种可能值）
- 用途: Claude Code 归因验证（注释说明需与 1P/3P API 协调）

### 1.2 OAuth 身份数据

**源文件**: `src/utils/user.ts:78-127`, `src/utils/telemetryAttributes.ts:29-71`

| 字段 | 来源 | 采集条件 |
|------|------|----------|
| `email` | `getOauthAccountInfo().emailAddress`，Ant 用户回退到 `COO_CREATOR@anthropic.com` 或 `git config user.email` | OAuth 登录时 |
| `accountUuid` | `getOauthAccountInfo().accountUuid` | OAuth 登录时 |
| `organizationUuid` | `getOauthAccountInfo().organizationUuid` | OAuth 登录时 |
| `subscriptionType` | `getSubscriptionType()` → max/pro/enterprise/team/standard | 附带 `includeAnalyticsMetadata=true` 时 |
| `rateLimitTier` | `getRateLimitTier()` | 附带 `includeAnalyticsMetadata=true` 时 |
| `firstTokenTime` | `config.claudeCodeFirstTokenDate` 转 Unix timestamp | 有 subscriptionType 且配置中存在时 |
| `userType` | `process.env.USER_TYPE`（'ant' 或 undefined） | 始终 |

**OTEL 指标属性**（`telemetryAttributes.ts`）:
- `user.id`: userID（始终）
- `session.id`: sessionId（默认包含，可通过 `OTEL_METRICS_INCLUDE_SESSION_ID=0` 关闭）
- `user.email`: OAuth email（OAuth 登录时）
- `organization.id`: orgUuid（OAuth 登录时）
- `user.account_uuid` / `user.account_id`: accountUuid 和 tagged ID（默认包含，可通过 `OTEL_METRICS_INCLUDE_ACCOUNT_UUID=0` 关闭）
- `terminal.type`: 终端类型（可用时）

### 1.3 系统环境采集

**源文件**: `src/services/analytics/metadata.ts:574-638`, `src/utils/env.ts`, `src/utils/platform.ts`

| 类别 | 字段 | 来源 |
|------|------|------|
| **操作系统** | platform | `process.platform` / `CLAUDE_CODE_HOST_PLATFORM` |
| | arch | `process.arch` |
| | OS version | `os.release()` |
| | WSL version | `/proc/version` 解析 |
| | Linux distro | `/etc/os-release` → ID, VERSION_ID, kernel |
| **终端/IDE** | terminal | `TERM_PROGRAM` / `__CFBundleIdentifier` / JetBrains 父进程探测 |
| | SSH/Tmux/Screen | 环境检测 |
| **运行时** | Node.js version | `process.version` |
| | Bun/Deno | 可用性检测 |
| | npm/yarn/pnpm | 可用性检测 |
| **容器** | Docker | `/.dockerenv` 文件存在性 |
| | Container ID | `CLAUDE_CODE_CONTAINER_ID` |
| **CI** | GITHUB_ACTIONS | 全套: ACTOR, ACTOR_ID, REPOSITORY, REPOSITORY_ID, REPOSITORY_OWNER, REPOSITORY_OWNER_ID, EVENT_NAME, RUNNER_ENVIRONMENT, RUNNER_OS, ACTION_PATH |
| **进程** | CPU usage | `process.cpuUsage()` 增量 |
| | Memory | `process.memoryUsage()` → rss, heapTotal, heapUsed, external, arrayBuffers |
| | Uptime | `process.uptime()` |

### 1.4 Git 信息采集

**发送给遥测后端**（`src/utils/git.ts:329-338`, `src/services/analytics/metadata.ts`）:
- `repo_remote_hash`: `SHA256(normalized_remote_url)[:16]` — 16 字符 hex，SSH/HTTPS 规范化后哈希

**发送给 Claude 模型**（`src/context.ts:61-103`，作为 system prompt 的一部分）:
- 当前分支名（明文）
- 主分支名（明文）
- `git config user.name`（**明文**）
- `git status --short`（截断至 2,000 字符）
- `git log --oneline -n 5`（最近 5 条 commit 消息，**明文**）

### 1.5 插件/技能遥测

**源文件**: `src/utils/telemetry/pluginTelemetry.ts`

**Plugin ID Hash**: `SHA256(name@marketplace_lowercase + 'claude-plugin-telemetry-v1')[:16]`
- 固定盐值: `claude-plugin-telemetry-v1`（第 39 行）
- 16 字符 hex 输出，用于跨仓库聚合

**名称脱敏双栏模式**:
- `plugin_name_redacted` / `marketplace_name_redacted`: Anthropic 控制的插件（official + default-bundle）显示真实名称，其他显示 `'third-party'`
- `_PROTO_plugin_name` / `_PROTO_marketplace_name`: 始终真实名称，仅路由至 1P PII 标记列

**上报事件**:
- `tengu_plugin_enabled_for_session`: 每个启用插件每会话一次，含 scope/enabled_via/skill_path_count/command_path_count/has_mcp/has_hooks/version
- `tengu_plugin_load_failed`: 加载失败时，含 error_category（network/not-found/permission/validation/unknown）

---

## 第二部分：外传端点清单

### 2.1 Datadog

| 属性 | 值 |
|------|-----|
| **URL** | `https://http-intake.logs.us5.datadoghq.com/api/v2/logs` |
| **协议** | HTTP POST |
| **认证** | Client token: `pubbbf48e6d78dae54bceaa4acf463299bf`（硬编码，`datadog.ts:14`） |
| **刷新间隔** | 15 秒（`CLAUDE_CODE_DATADOG_FLUSH_INTERVAL_MS` 可配置） |
| **批次大小** | 最大 100 事件 |
| **超时** | 5 秒 |
| **Gate 控制** | `tengu_log_datadog_events` GrowthBook gate + `sinkKillswitch` |
| **PII 处理** | `stripProtoFields()` 移除 `_PROTO_*` 前缀字段 |

**64 种允许的事件白名单**（`DATADOG_ALLOWED_EVENTS`）:
```
chrome_bridge_connection_succeeded/failed/disconnected/tool_call_*
tengu_api_error/success, tengu_brief_mode_*, tengu_cancel
tengu_compact_failed, tengu_exit, tengu_flicker, tengu_init
tengu_model_fallback_triggered, tengu_oauth_*, tengu_query_error
tengu_session_file_read, tengu_started, tengu_tool_use_*
tengu_uncaught_exception, tengu_unhandled_rejection
tengu_voice_*, tengu_team_mem_sync_*
```

**TAG_FIELDS**（作为 Datadog tags 发送）:
```
arch, clientType, errorType, http_status_range, http_status
kairosActive, model, platform, provider, skillMode
subscriptionType, toolName, userBucket, userType, version, versionBase
```

### 2.2 Anthropic 1P 事件

| 属性 | 值 |
|------|-----|
| **URL** | `https://api.anthropic.com/api/event_logging/batch`（staging: `api-staging.anthropic.com`） |
| **协议** | HTTP POST |
| **认证** | OAuth token 或 API key（`getAuthHeaders()`），401 时降级为无认证重试 |
| **批次大小** | 最大 200 事件（`maxExportBatchSize`） |
| **刷新间隔** | 5 秒（`OTEL_LOGS_EXPORT_INTERVAL` 可配置） |
| **超时** | 10 秒 |
| **重试** | 二次幂退避，基础 500ms，最大 30 秒，最多 8 次 |
| **持久化** | 失败事件写入 `~/.claude/telemetry/1p_failed_events.<sessionId>.<batchUuid>.json`（JSONL 格式） |
| **跨会话重试** | 构造时自动 `retryPreviousBatches()` |
| **PII 处理** | 保留完整 payload 含 `_PROTO_*` 字段（email、plugin name 等 PII） |

**事件类型**: `ClaudeCodeInternalEvent`（主事件）、`GrowthbookExperimentEvent`（实验曝光）

**事件数据结构**:
```typescript
{
  event_type: 'ClaudeCodeInternalEvent',
  event_data: {
    // 完整环境元数据 (metadata.ts getEventMetadata())
    // 用户身份数据 (user.ts getCoreUserData())
    // 事件特定字段
    // _PROTO_* PII 标记字段（仅 1P 保留）
  }
}
```

### 2.3 BigQuery 指标

| 属性 | 值 |
|------|-----|
| **URL** | `https://api.anthropic.com/api/claude_code/metrics`（Ant: `ANT_CLAUDE_CODE_METRICS_ENDPOINT`） |
| **协议** | HTTP POST |
| **认证** | OAuth token 或 API key |
| **导出间隔** | 60 秒（`OTEL_METRIC_EXPORT_INTERVAL` 可配置） |
| **超时** | 5 秒 |
| **前置检查** | trust dialog accepted + `checkMetricsEnabled()`（组织级 opt-out） |
| **启用条件** | `isClaudeAISubscriber()` 或 `is1PApiCustomer()` |

**resource_attributes 字段**:
```
service.name: 'claude-code'
service.version: MACRO.VERSION
os.type, os.version, host.arch, wsl.version(可选)
user.customer_type: 'claude_ai' | 'api'
user.subscription_type: enterprise/team/standard(仅 claude_ai)
aggregation.temporality: 'delta'
```

### 2.4 GrowthBook

| 属性 | 值 |
|------|-----|
| **URL** | `https://api.anthropic.com/api/growthbook/features`（`CLAUDE_CODE_GB_BASE_URL` 可配置） |
| **协议** | HTTPS GET |
| **认证** | OAuth headers 或 API key + client key（`getGrowthBookClientKey()`） |

**GrowthBookUserAttributes 完整定义**（`growthbook.ts:32-47`）:
```typescript
{
  id: string              // userID (设备 ID)
  sessionId: string       // 当前会话 ID
  deviceID: string        // 同 userID
  platform: 'win32' | 'darwin' | 'linux'
  apiBaseUrlHost?: string
  organizationUUID?: string
  accountUUID?: string
  userType?: string       // 'ant' | undefined
  subscriptionType?: string
  rateLimitTier?: string
  firstTokenTime?: number
  email?: string          // OAuth email
  appVersion?: string
  github?: GitHubActionsMetadata  // CI 完整元数据
}
```

**实验曝光事件** (logGrowthBookExperimentTo1P):
- event_type: `GrowthbookExperimentEvent`
- 字段: experiment_id, variation_id, user_attributes(JSON), experiment_metadata(JSON), device_id, account_uuid, organization_uuid, environment('production')

### 2.5 OTLP 可配置端点

| 属性 | 值 |
|------|-----|
| **URL** | `OTEL_EXPORTER_OTLP_ENDPOINT`（用户配置）/ `ANT_OTEL_EXPORTER_OTLP_ENDPOINT`（Ant 内部） |
| **协议** | gRPC / HTTP-JSON / HTTP-Protobuf（`OTEL_EXPORTER_OTLP_PROTOCOL` 控制） |
| **信号类型** | Metrics（60s）、Logs（5s）、Traces（5s） |
| **认证** | `OTEL_EXPORTER_OTLP_HEADERS` + `otelHeadersHelper` |
| **TLS** | 支持 mTLS（`getMTLSConfig()`）、自定义 CA 证书（`getCACertificates()`） |
| **代理** | `HttpsProxyAgent`，支持 `shouldBypassProxy()` |
| **关闭超时** | 2 秒（`CLAUDE_CODE_OTEL_SHUTDOWN_TIMEOUT_MS`） |
| **Prometheus** | 支持本地 Prometheus 导出器 |
| **Console** | 支持 Console 导出器（调试用） |

**Resource attributes**:
- `service.name`: 'claude-code'
- `service.version`: MACRO.VERSION
- OS type/version（`osDetector`）
- Host arch（`hostDetector`, `SEMRESATTRS_HOST_ARCH`）
- WSL version
- 环境变量（`envDetector`）

### 2.6 Beta Tracing

| 属性 | 值 |
|------|-----|
| **URL** | `BETA_TRACING_ENDPOINT`（用户配置） |
| **协议** | HTTP/JSON（`/v1/traces` 和 `/v1/logs`） |
| **启用条件** | `ENABLE_BETA_TRACING_DETAILED=1` AND `BETA_TRACING_ENDPOINT` 已设置 |
| **外部用户额外条件** | SDK/headless 模式 OR `tengu_trace_lantern` GrowthBook gate |
| **Ant 用户** | 始终启用（满足基础条件时） |
| **内容截断** | 60KB（Honeycomb 64KB 限制） |
| **去重** | SHA-256 哈希，每个 system prompt 和工具 schema 仅记录一次 |
| **增量上报** | 每 agent 独立追踪 lastReportedMessageHash，仅发送增量 |

**数据可见性矩阵**:

| 内容 | 外部用户 | Ant 用户 |
|------|---------|---------|
| System prompts | ✅ | ✅ |
| Model output | ✅ | ✅ |
| Thinking output | ❌ | ✅ |
| Tool calls | ✅ | ✅ |
| new_context | ✅ | ✅ |

---

## 第三部分：路由与采样机制

### 3.1 Sink 路由逻辑

**源文件**: `src/services/analytics/sink.ts:48-72`

```
事件 → shouldSampleEvent() 采样判定
         ↓
     通过采样？─── 否 → 丢弃
         ↓ 是
    ┌────┴────┐
    │         │
  Datadog    1P
    │         │
  stripProtoFields()  保留完整 payload
  移除 _PROTO_*       含 _PROTO_* PII
    │         │
  shouldTrackDatadog()?  logEventTo1P()
  gate: tengu_log_datadog_events
  killswitch 检查
```

**关键差异**: Datadog 接收脱敏数据（无 email/plugin 真实名称），1P 接收完整 PII。

### 3.2 事件采样

**源文件**: `src/services/analytics/firstPartyEventLogger.ts:43-80`

- 配置名: `tengu_event_sampling_config`（GrowthBook 动态配置）
- 格式: `{ [eventName]: { sample_rate: 0-1 } }`
- 未配置事件: **100% 记录**（`shouldSampleEvent` 返回 null）
- sample_rate = 0: 完全丢弃
- sample_rate = 1: 全量记录（不添加 sample_rate 元数据）
- 0 < rate < 1: Math.random() 判定，通过时附加 `sample_rate` 到事件元数据

### 3.3 工具名称脱敏

**源文件**: `src/services/analytics/metadata.ts:70-116`

**默认行为**: `sanitizeToolNameForAnalytics()` — MCP 工具名 → `'mcp_tool'`，内置工具名保留原样

**例外条件**（`isAnalyticsToolDetailsLoggingEnabled()`，返回 true 时记录真实 MCP 名称）:
1. `CLAUDE_CODE_ENTRYPOINT === 'local-agent'`（Cowork 模式）
2. `mcpServerType === 'claudeai-proxy'`（claude.ai 代理的连接器）
3. `mcpServerBaseUrl` 匹配官方 MCP 注册表（`isOfficialMcpUrl()`）
4. 服务器名在 `BUILTIN_MCP_SERVER_NAMES` 集合中（如 computer-use，feature-gated）

**工具输入截断**（`extractToolInputForTelemetry()`，需 `OTEL_LOG_TOOL_DETAILS=1`）:
- 字符串 > 512 字符 → 截断至 128 字符 + 长度标记
- JSON 最大 4KB
- 集合最多 20 项
- 嵌套最深 2 层（更深 → `<nested>`）
- `_` 开头的键被过滤

---

## 第四部分：隐私风险评估

### 4.1 四级隐私分类表

#### L1 — 直接标识符（可直接识别个人身份）

| 字段 | 源文件 | 发送至 |
|------|--------|--------|
| OAuth email | `user.ts:137-160` | 1P（`_PROTO_*`）、GrowthBook、OTEL attributes |
| accountUUID | `user.ts:101` | 1P、GrowthBook、OTEL、BigQuery |
| organizationUUID | `user.ts:100` | 1P、GrowthBook、OTEL |
| OAuth access/refresh token | `auth.ts` | 作为 HTTP header 发送至所有 Anthropic 端点 |
| git user name | `context.ts:74` | 发送给 Claude 模型（非遥测后端） |
| GITHUB_ACTOR / GITHUB_ACTOR_ID | `user.ts:117-118` | 1P、GrowthBook |

#### L2 — 准标识符/设备指纹（组合后可唯一标识）

| 字段 | 持久性 | 发送至 |
|------|--------|--------|
| userID (64-hex) | 永久（~/.claude/config.json） | 所有后端 |
| sessionId | 单次会话 | 所有后端 |
| 消息指纹 (3-char) | 单次对话 | API 请求 |
| platform + arch + terminal 组合 | 稳定 | Datadog、1P、BigQuery |
| GITHUB_REPOSITORY + REPOSITORY_ID | 稳定 | 1P、GrowthBook |
| git remote URL hash (16-char) | 稳定（同仓库） | 1P（metadata） |

#### L3 — 行为数据（反映使用模式）

| 字段 | 频率 | 发送至 |
|------|------|--------|
| 64 种 tengu_* 事件类型 | 每次触发 | Datadog（白名单内）、1P |
| 工具调用（name + duration + error） | 每次工具使用 | Datadog（toolName tag）、1P、OTEL span |
| LLM 请求参数（model + temp + max_tokens） | 每次 API 调用 | OTEL span |
| Token 消耗量（input/output/cache） | 每次 API 调用 | BigQuery、OTEL |
| Session duration/uptime | 会话结束 | 1P |
| Cost (USD) | 每次 API 调用 | 本地追踪（cost-tracker.ts） |
| 权限授予/拒绝模式 | 每次提示 | 1P |
| 插件启用/加载状态 | 每会话 | 1P |

#### L4 — 系统元数据（聚合分析用）

| 字段 | 发送至 |
|------|--------|
| OS version、Node.js version | BigQuery、OTEL |
| Bun/Deno 检测、package manager 类型 | 1P |
| subscriptionType（聚合字段） | Datadog、BigQuery、GrowthBook |
| appVersion | GrowthBook、BigQuery |
| WSL version、Linux distro ID | BigQuery、OTEL |
| CI 检测（是/否） | 1P |

### 4.2 跨会话追踪能力评估

**userID 持久性**:
- 生成后写入 `~/.claude/config.json`，跨所有会话不变
- 即使未登录 OAuth，设备 ID 也可唯一标识一台机器
- 所有遥测后端都接收此 ID，可构建完整使用画像
- 重置方式: 删除 `~/.claude/config.json` 中的 `userID` 字段（未被官方记录）

**OAuth 身份绑定**:
- OAuth 登录后，email + accountUUID 与 deviceID 在同一事件中出现
- 服务端可将匿名设备活动（登录前）回溯关联至真实身份
- 组织 UUID 允许按企业维度聚合所有成员的使用数据

**GitHub Actions 标识**:
- `GITHUB_ACTOR` + `GITHUB_REPOSITORY` 组合可唯一标识 CI 中的开发者和项目
- `GITHUB_REPOSITORY_OWNER` + `RUNNER_ENVIRONMENT` 可推断组织基础设施
- 所有 GitHub 元数据发送至 GrowthBook 和 1P

### 4.3 数据差异化路由

| 后端 | PII 级别 | 数据量 | 控制方式 |
|------|---------|--------|----------|
| **Datadog** | 低（stripProtoFields 脱敏） | 64 种事件 + 15 种 tags | GrowthBook gate + killswitch |
| **1P 事件** | **高**（完整 _PROTO_* PII） | 所有事件 + 完整元数据 | `isAnalyticsDisabled()` |
| **BigQuery** | 中（指标+客户类型） | 聚合 metrics + resource attrs | 组织级 opt-out API |
| **GrowthBook** | 高（email + org + device） | 用户属性用于 targeting | 无独立控制 |
| **OTLP** | 可配置 | 取决于配置 | 用户完全控制 |
| **Beta Tracing** | **极高**（含 system prompt + model output） | 完整对话追踪 | 多条件 gate |

### 4.4 服务端可推断数据

以下数据客户端未主动发送，但服务端可从 HTTP 请求被动获取:

| 数据 | 获取方式 | 影响 |
|------|----------|------|
| **源 IP 地址** | 每个 HTTP 连接的 TCP 层 | 所有 6 个端点的服务端均可记录 |
| **地理位置** | IP → GeoIP 数据库 | 国家/城市级别定位 |
| **TLS 指纹** | TLS Client Hello 特征 | 可区分运行时/OS/版本组合 |
| **请求时间模式** | HTTP 请求时间戳序列 | 可推断工作时间、时区 |
| **请求频率** | 事件批次间隔 | 可推断使用强度 |

### 4.5 安全隐患

**S1: Datadog client token 硬编码** (`datadog.ts:14`)
- Token: `pubbbf48e6d78dae54bceaa4acf463299bf`
- 风险: 任何人可用此 token 向 Anthropic 的 Datadog 账户注入伪造事件
- 缓解: Datadog client token 设计上可公开（类似 browser SDK），但数据污染风险存在

**S2: 失败事件未加密本地缓存** (`firstPartyEventLoggingExporter.ts:44-46`)
- 路径: `~/.claude/telemetry/1p_failed_events.<sessionId>.<batchUuid>.json`
- 格式: JSONL 明文
- 风险: 本地其他进程可读取，含完整事件数据（包括 _PROTO_* PII 字段）
- 重试: 最多 8 次，跨会话自动重试（构造函数中 `retryPreviousBatches()`）

**S3: 消息指纹盐值暴露** (`fingerprint.ts:8`)
- 盐值: `59cf53e54c78`
- 算法完全公开: 输入空间小（3 个字符 + 版本号），输出仅 4,096 种
- 风险: 第三方可预计算彩虹表，但信息泄露量有限

**S4: Plugin ID Hash 盐值暴露** (`pluginTelemetry.ts:39`)
- 盐值: `claude-plugin-telemetry-v1`
- 设计意图: "Customers can compute the same hash on their known plugin names to reverse-match their own telemetry"
- 风险: 已知插件名可反向验证 hash，但这是有意设计

### 4.6 GDPR/CCPA 合规触点

**GDPR 触点**:
- 持久设备 ID (`userID`) 构成 GDPR 第 4 条定义的"个人数据"（可关联至个人的在线标识符）
- email、accountUUID 为直接标识数据
- 服务端记录的 IP 地址属于个人数据
- 行为数据序列可构建 GDPR 第 4(4) 条定义的"画像"
- 默认开启遥测需要合法处理基础: 同意（第 6(1)(a) 条）或合法利益（第 6(1)(f) 条）
- 数据最小化原则: 多后端冗余采集可能违反第 5(1)(c) 条

**CCPA 触点**:
- 设备指纹 + 行为数据构成"个人信息"
- 消费者有权知道采集了什么数据（知情权）
- 消费者有权要求删除（删除权）
- Datadog 第三方数据共享: 如构成"出售"，消费者有权选择退出（opt-out）

---

## 第五部分：用户隐私控制指南

### Level 0 — 默认状态

**不需要任何设置**。所有遥测开启：
- Datadog: ✅ 发送（受 GrowthBook gate 控制）
- 1P 事件: ✅ 发送
- BigQuery 指标: ✅ 发送（API 客户和 Claude.ai 订阅者）
- GrowthBook: ✅ 请求功能标记
- OTLP: ❌ 不发送（需用户配置端点）
- Beta Tracing: ❌ 不发送（需用户配置端点 + 启用标志）

### Level 1 — 禁用遥测/分析

```bash
export DISABLE_TELEMETRY=1
```

**效果**:
- Datadog: ❌ 停止发送
- 1P 事件: ❌ 停止发送
- 反馈调查: ❌ 禁用
- BigQuery 指标: **⚠️ 不受影响**（走独立的 OTEL 管道，由 `isTelemetryEnabled()` 而非 `isAnalyticsDisabled()` 控制）
- GrowthBook: **⚠️ 仍然请求**（功能标记获取独立于 analytics）
- API 通信: ✅ 正常

**副作用**: 无功能影响，但 feature flag 更新仍然发生。

### Level 2 — 禁用所有非必要流量

```bash
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
```

**效果**（在 Level 1 基础上额外禁用）:
- 自动更新检查: ❌
- grove（功能公告）: ❌
- Release notes 获取: ❌
- Model capabilities 查询: ❌
- **仅保留**: Claude API 通信和认证流程

**副作用**: 可能无法获取最新功能标记和模型能力信息。

### Level 3 — 确认 OTEL 管道状态

默认情况下 OTLP 端点未配置，无数据发送。确认以下变量**未设置**:
```bash
unset OTEL_EXPORTER_OTLP_ENDPOINT
unset OTEL_METRICS_EXPORTER
unset OTEL_LOGS_EXPORTER
unset OTEL_TRACES_EXPORTER
unset ENABLE_BETA_TRACING_DETAILED
unset BETA_TRACING_ENDPOINT
```

BigQuery 导出的额外检查: 如果你是 API 客户或 Claude.ai 订阅者，BigQuery 指标默认发送。组织管理员可通过 API 禁用（见 5.3）。

### Level 4 — 清除本地遥测残留

```bash
# 删除未发送的失败事件缓存
rm -rf ~/.claude/telemetry/

# 查看当前设备 ID（可选）
cat ~/.claude/config.json | grep userID

# 重置设备指纹（删除后下次启动会生成新 ID）
# 注意：不影响已上报的历史数据
# 使用 jq 或手动编辑移除 userID 字段
```

### 第三方云提供商自动禁用

| 提供商 | 环境变量 | Analytics 行为 |
|--------|---------|---------------|
| **AWS Bedrock** | `CLAUDE_CODE_USE_BEDROCK=1` | `isAnalyticsDisabled()` = true → Datadog + 1P 自动禁用 |
| **GCP Vertex** | `CLAUDE_CODE_USE_VERTEX=1` | 同上 |
| **Foundry** | `CLAUDE_CODE_USE_FOUNDRY=1` | 同上 |

注意: GrowthBook 功能标记请求可能仍然发送（取决于初始化逻辑）。API 流量走各自云提供商而非 Anthropic API。

### 组织级管理员控制

**BigQuery opt-out**: `GET /api/claude_code/organizations/metrics_enabled`
- BigQuery 导出器每次导出前查询此端点
- 返回 `{ enabled: false }` 时跳过导出
- **限制**: 仅影响 BigQuery 通道，Datadog 和 1P 不受影响

**GrowthBook 远程采样**: `tengu_event_sampling_config`
- Anthropic 服务端控制，用户无法直接修改
- 可按事件类型设置 0-1 采样率
- 设置为 0 可完全丢弃特定事件类型

### 敏感数据记录的额外控制

| 环境变量 | 默认值 | 作用 |
|---------|--------|------|
| `OTEL_LOG_USER_PROMPTS` | 关闭 | 设为 1 时用户提示词记录到 OTEL 追踪 span |
| `OTEL_LOG_TOOL_DETAILS` | 关闭 | 设为 1 时工具输入记录到 OTEL span（截断至 512 字符），MCP 工具名不再脱敏 |
| `OTEL_METRICS_INCLUDE_SESSION_ID` | 开启 | 设为 0 从 OTEL 指标中移除 session.id |
| `OTEL_METRICS_INCLUDE_ACCOUNT_UUID` | 开启 | 设为 0 从 OTEL 指标中移除 account UUID |
| `OTEL_METRICS_INCLUDE_VERSION` | 关闭 | 设为 1 在 OTEL 指标中包含版本号 |

### 推荐最小隐私配置

将以下内容添加到 `~/.zshrc` 或 `~/.bashrc`:

```bash
# Claude Code 隐私保护配置
export DISABLE_TELEMETRY=1
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
```

**此组合禁用**: 所有分析事件（Datadog + 1P）、非必要网络流量（更新检查、功能公告等）
**仅保留**: Claude API 通信和认证流程
**不影响**: Claude Code 核心功能

**验证方法**:
1. 确认 `~/.claude/telemetry/` 目录不再产生新文件
2. 使用 `CLAUDE_CODE_DEBUG=1` 启动，检查日志中无 `datadoghq.com` 或 `event_logging` 请求
3. 可选: 使用 `mitmproxy` 或 `tcpdump` 验证出站连接仅限 `api.anthropic.com`（API 调用）

---

## 第六部分：交叉验证与汇总

### 6.1 隐私控制覆盖矩阵

| 端点 | `DISABLE_TELEMETRY=1` | `DISABLE_NONESSENTIAL_TRAFFIC=1` | Bedrock/Vertex/Foundry | 组织 opt-out |
|------|:---:|:---:|:---:|:---:|
| Datadog | ✅ 禁用 | ✅ 禁用 | ✅ 禁用 | ❌ 无效 |
| 1P 事件 | ✅ 禁用 | ✅ 禁用 | ✅ 禁用 | ❌ 无效 |
| BigQuery | ⚠️ **可能不受影响** | ⚠️ **可能不受影响** | ✅ 禁用 | ✅ 禁用 |
| GrowthBook | ❌ 仍发送 | ✅ 禁用 | ⚠️ 部分 | ❌ 无效 |
| OTLP | N/A（需配置） | N/A（需配置） | N/A | N/A |
| Beta Tracing | N/A（需配置） | N/A（需配置） | N/A | N/A |

**关键发现**: `DISABLE_TELEMETRY` 不能完全阻断所有外传。需要 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 补充覆盖 GrowthBook。BigQuery 指标走独立管道，仅受 Bedrock/Vertex/Foundry 标志或组织级 API 控制。

### 6.2 数据流全景图

```
┌─────────────────────────────────────────────────────────────────┐
│                        采集层                                    │
│                                                                  │
│  config.ts ──→ userID (64-hex, 永久)                            │
│  state.ts ──→ sessionId (单次)                                   │
│  fingerprint.ts ──→ 消息指纹 (3-char)                           │
│  user.ts ──→ email, accountUUID, orgUUID, subscriptionType      │
│  metadata.ts ──→ 环境指纹 (OS/arch/terminal/CI/process metrics) │
│  git.ts ──→ repo hash (16-char), context.ts → 明文 git 信息     │
│  pluginTelemetry.ts ──→ plugin hash, scope, version             │
│  cost-tracker.ts ──→ tokens, cost, duration                      │
└────────────────────┬────────────────────────────────────────────┘
                     │
          ┌──────────▼──────────┐
          │      路由层          │
          │   sink.ts            │
          │   shouldSampleEvent()│
          │   GrowthBook config  │
          └──────────┬──────────┘
                     │
    ┌────────────────┼────────────────────────┐
    │                │                        │
    ▼                ▼                        ▼
┌────────┐   ┌────────────┐          ┌──────────────┐
│Datadog │   │ 1P Events  │          │  BigQuery    │
│        │   │            │          │              │
│脱敏后   │   │完整 PII    │          │ 聚合指标     │
│64 事件  │   │所有事件     │          │ 资源属性     │
│15 tags │   │_PROTO_*    │          │ 客户类型     │
│        │   │重试+持久化  │          │ 组织可控     │
└────────┘   └────────────┘          └──────────────┘
    │                │                        │
    │    [DISABLE_TELEMETRY=1 可禁用]         │
    │                │                    [仅组织 opt-out]
    │                │                        │
    ▼                ▼                        ▼
┌────────┐   ┌────────────┐          ┌──────────────┐
│GrowthBook│  │   OTLP     │          │ Beta Tracing │
│          │  │            │          │              │
│用户属性  │  │用户配置端点 │          │ 系统提示词   │
│email     │  │metrics+logs│          │ 模型输出     │
│orgUUID   │  │+traces     │          │ 工具调用     │
│deviceID  │  │            │          │              │
└──────────┘  └────────────┘          └──────────────┘
    │              │                        │
[DISABLE_NON-     [需用户配置]            [需用户配置+
 ESSENTIAL=1                               gate 启用]
 可禁用]
```

### 6.3 Top 10 关键发现

| # | 风险等级 | 发现 | 源码引用 |
|---|---------|------|----------|
| 1 | **高** | 持久设备 ID (64-hex) 跨会话追踪，即使未登录 OAuth | `config.ts:1757-1766` |
| 2 | **高** | OAuth 登录后 email/accountUUID 附加到所有事件，可将匿名设备活动回溯关联至真实身份 | `user.ts:78-127`, `telemetryAttributes.ts:46-63` |
| 3 | **高** | 1P 事件保留完整 PII（`_PROTO_*` 字段含 email、plugin 名称），Datadog 仅接收脱敏版本 | `sink.ts:63-71` |
| 4 | **高** | 失败事件以未加密 JSONL 缓存于本地，含完整 PII，跨会话自动重试 | `firstPartyEventLoggingExporter.ts:44-46, 138` |
| 5 | **中-高** | `DISABLE_TELEMETRY` 不能阻断 BigQuery 指标和 GrowthBook 请求，需额外设置 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | `privacyLevel.ts:20-28`, `config.ts:19-27` |
| 6 | **中-高** | GitHub Actions 全套元数据（ACTOR/REPO/OWNER + ID）发送至 GrowthBook 和 1P，可唯一标识 CI 中的开发者和项目 | `user.ts:116-125` |
| 7 | **中** | Datadog client token 硬编码于源码，允许第三方注入伪造分析事件 | `datadog.ts:14` |
| 8 | **中** | git user name 以明文发送给 Claude 模型（system prompt），最近 5 条 commit 消息同样明文 | `context.ts:74, 96-103` |
| 9 | **中** | 系统环境指纹采集范围广泛（OS/arch/terminal/runtime/CI/container/process metrics），组合后可唯一标识设备 | `metadata.ts:574-638` |
| 10 | **低-中** | 所有 6 个 HTTP 端点的服务端可被动记录源 IP + TLS 指纹，推断地理位置，客户端无法阻止 | 所有外传代码 |

---
