# Claude Code 源码百科全书

> **版本**：基于 `@anthropic-ai/claude-code 999.0.0-restored` 还原源码树  
> **代码规模**：~2,015 个 TypeScript/TSX 源文件，约 52 万行代码  
> **运行时**：Bun ≥ 1.3.5 / Node.js ≥ 24.0.0  
> **文档结构**：Onion Model（从核心向外层层展开）  
> **生成日期**：2026-07-02

---

## 目录

- **Layer 0 — Agent Loop 核心**
  - [1. Agent Loop：AsyncGenerator 状态机](#chapter-1)
  - [2. QueryEngine：多轮会话管理器](#chapter-2)
- **Layer 1 — LLM 通信层**
  - [3. API 调用与流式响应](#chapter-3)
  - [4. 多 Provider 抽象](#chapter-4)
- **Layer 2 — 工具执行层**
  - [5. Tool Interface 与 buildTool 工厂](#chapter-5)
  - [6. StreamingToolExecutor：并发调度器](#chapter-6)
  - [7. 核心内置工具详解](#chapter-7)
- **Layer 3 — 状态持久化层**
  - [8. 上下文压缩：五级递进管线](#chapter-8)
  - [9. 持久化记忆系统](#chapter-9)
  - [10. Session 存储与恢复](#chapter-10)
- **Layer 4 — 扩展能力层**
  - [11. MCP 协议与外部工具池](#chapter-11)
  - [12. Skill 与 Plugin 系统](#chapter-12)
  - [13. Hook 系统](#chapter-13)
- **Layer 5 — 多 Agent 协作层**
  - [14. 子 Agent 与上下文隔离](#chapter-14)
  - [15. Agent Team 架构](#chapter-15)
  - [16. Coordinator 模式](#chapter-16)
  - [17. Worktree 隔离与远程模式](#chapter-17)
- **Layer 6 — UI 渲染层**
  - [18. 自研 Ink 渲染引擎](#chapter-18)
  - [19. React 组件架构与状态管理](#chapter-19)
- **Layer 7 — 宿主集成层**
  - [20. 启动与引导链路](#chapter-20)
  - [21. CLI 命令系统](#chapter-21)
  - [22. Bridge 远程控制](#chapter-22)
- **横切关注点**
  - [23. 权限与安全模型](#chapter-23)
  - [24. KV-Cache 感知设计](#chapter-24)
  - [25. 错误恢复策略](#chapter-25)
  - [26. 成本追踪与 Token 预算](#chapter-26)
  - [27. 可观测性与遥测](#chapter-27)
- **附录**
  - [A. 端到端数据流追踪](#appendix-a)
  - [B. 关键文件速查表](#appendix-b)
  - [C. 设计决策总表](#appendix-c)
  - [D. 术语表](#appendix-d)

---

<a name="chapter-1"></a>
# Chapter 1 — Agent Loop：AsyncGenerator 状态机

## 为什么这一层存在

Agent Loop 是整个 Harness 的心脏。它将 LLM 输出解析为工具调用，执行工具，收集结果，决定是否继续循环。没有它，LLM 只是一个无法行动的文本生成器。

## 架构图

```mermaid
flowchart TD
    A[用户消息] --> B[Phase 1: Setup]
    B --> C[Phase 2: Context 压缩管线]
    C --> D[Phase 3: API 流式调用]
    D --> E{工具调用?}
    E -->|是| F[Phase 5: 工具执行]
    F --> G[Phase 6: 附件与记忆]
    G --> H{需要继续?}
    H -->|是| C
    H -->|否| I[return Terminal]
    E -->|否| I
    D --> J[Phase 4: 错误恢复]
    J -->|恢复成功| C
    J -->|恢复失败| I
```

## 核心源码

**文件**：`src/query.ts`（1,888 行）

```typescript
// src/query.ts:301-321
export async function* query(
  params: QueryParams,
): AsyncGenerator<
  | StreamEvent
  | RequestStartEvent
  | Message
  | TombstoneMessage
  | ToolUseSummaryMessage,
  Terminal
>
```

**State 类型定义**（src/query.ts:271-284）：

```typescript
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined
  maxOutputTokensRecoveryCount: number
  hasAttemptedReactiveCompact: boolean
  maxOutputTokensOverride: number | undefined
  pendingToolUseSummary: Promise<ToolUseSummaryMessage | null> | undefined
  stopHookActive: boolean | undefined
  turnCount: number
  transition: Continue | undefined
}
```

**主循环结构**（src/query.ts:323-1888）：

```typescript
// queryLoop() 核心结构
while (true) {
  // Phase 1: Setup — 初始化 StreamingToolExecutor、构建模型名
  // Phase 2: Context — L0-L4 压缩管线
  // Phase 3: API — 流式调用 + 边收边执行
  // Phase 4: Recovery — prompt_too_long / max_output_tokens / media_size
  // Phase 5: Tools — 收集剩余工具结果
  // Phase 6: Attachments — 记忆预取、技能发现
  // Phase 7: Transition — continue 或 return

  state = { ...state, messages: newMessages, transition: { reason: 'next_turn' } }
  continue  // 原子状态替换，进入下一轮
}
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| AsyncGenerator 而非 Promise | `async function*` | 支持真正的流式输出，UI 可实时更新；工具执行可与 LLM 生成重叠 | Promise 方式需等完整响应才能处理 |
| while(true) 而非递归 | 尾调用模拟 | 无限深度无栈溢出；多字段原子更新防止 partial-update bug | 递归方式有调用栈深度限制 |
| State 不可变替换 | `state = { ...state, field: newVal }` | 保证 continue 点的多字段更新是原子的 | 直接 mutation 容易遗漏字段 |
| 错误扣押（Withhold） | 可恢复错误不立即 yield | 给恢复策略机会，防止 SDK 消费者看到中间错误 | 直接 yield 后要求调用方处理恢复 |
| 双模型降级 | Primary → Fallback | FallbackTriggeredError 时透明切换模型 | 单模型失败直接报错 |

## 函数调用链

| # | 函数 | 文件:行 | 用途 |
|---|------|---------|------|
| 1 | `query()` | src/query.ts:301 | AsyncGenerator 入口 |
| 2 | `queryLoop()` | src/query.ts:323 | while(true) 主循环 |
| 3 | `applyToolResultBudget()` | src/query.ts:481 | L0: 工具输出预算 |
| 4 | `snipCompactIfNeeded()` | src/query.ts:505 | L1: 历史裁剪 |
| 5 | `deps.microcompact()` | src/query.ts:518 | L2: 时间衰减压缩 |
| 6 | `contextCollapse.applyCollapsesIfNeeded()` | src/query.ts:546 | L3: 折叠压缩 |
| 7 | `deps.autocompact()` | src/query.ts:560 | L4: 全量摘要 |
| 8 | `deps.callModel()` | src/query.ts:773 | API 流式调用 |
| 9 | `streamingToolExecutor.addTool()` | src/query.ts:~850 | 边收边执行 |
| 10 | `streamingToolExecutor.getRemainingResults()` | src/query.ts:1133 | 收集剩余结果 |

## 转移原因（Transition Reasons）

| 转移原因 | 触发场景 | 含义 |
|---------|---------|------|
| `next_turn` | 有工具结果需要继续 | 正常循环 |
| `reactive_compact_retry` | prompt_too_long 响应式压缩后 | 重试 API 调用 |
| `max_output_tokens_escalate` | 输出 token 升级（8K→64K） | 放宽限制重试 |
| `max_output_tokens_recovery` | 注入续写提示（最多3次） | 续写恢复 |
| `stop_hook_blocking` | Stop Hook 返回阻塞错误 | Hook 驱动的额外轮次 |
| `token_budget_continuation` | Token 预算续写 | 模型预算内继续 |
| `collapse_drain_retry` | Context Collapse 释放空间后 | 重试 API 调用 |

---

<a name="chapter-2"></a>
# Chapter 2 — QueryEngine：多轮会话管理器

## 为什么这一层存在

`query()` 处理单轮 LLM 交互。QueryEngine 在其上封装多轮会话状态：消息历史、累计 token 用量、文件读取缓存、预算检查和 transcript 持久化。它是面向 SDK 消费者的主要接口。

## 架构图

```mermaid
classDiagram
    class QueryEngine {
        -config: QueryEngineConfig
        -mutableMessages: Message[]
        -abortController: AbortController
        -totalUsage: NonNullableUsage
        -readFileState: FileStateCache
        +submitMessage(prompt, options): AsyncGenerator~SDKMessage~
        +ask(prompt): static helper
    }
    
    class query {
        <<AsyncGenerator>>
        +params: QueryParams
        yields StreamEvent | Message | Terminal
    }
    
    QueryEngine --> query : 每轮调用
    QueryEngine --> FileStateCache : 跨轮共享
    QueryEngine --> TranscriptPersist : 每轮持久化
```

## 核心源码

**文件**：`src/QueryEngine.ts`（~1,295 行）

```typescript
// src/QueryEngine.ts — 架构注释（lines 2-12）
// query.ts          → 单轮 LLM 调用（streaming + tool execution + error recovery + compact trigger）
// QueryEngine       → 多轮 session state（message history, cumulative usage, file cache, budget, transcript persist）
// ask()             → 一次性便利封装（无需外部实例管理）
```

**跨轮状态 vs 每轮重建**：

| 状态 | 跨轮保留 | 每轮重建 |
|------|:-------:|:-------:|
| `mutableMessages` | ✓ | — |
| `readFileState`（文件 LRU 缓存） | ✓ | — |
| `totalUsage` | ✓ | — |
| `permissionDenials` | ✓ | — |
| `ToolUseContext`（含权限快照） | — | ✓ |
| `ToolPermissionContext` | — | ✓ |
| Skill 发现缓存 | — | ✓ |

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| FileStateCache 跨轮共享 | LRU 缓存 | 避免同一文件在多轮中重复读取；mtime 检查保证新鲜度 | 每轮重新读取（浪费 token） |
| ToolPermissionContext 每轮重建 | 不可变快照 | 用户可能在轮间修改权限设置 | 共享引用（权限变更不生效） |
| 依赖注入（QueryEngineConfig） | 构造器注入 | 避免全局状态读取，便于测试 | 直接读取全局 singleton |
| Transcript 每轮持久化 | 增量写入 | 崩溃恢复不丢失对话；支持 /resume | 仅会话结束写入（崩溃丢全部） |

## 函数调用链

| # | 函数 | 文件:行 | 用途 |
|---|------|---------|------|
| 1 | `submitMessage()` | src/QueryEngine.ts:~150 | 接收用户消息 |
| 2 | `buildEffectiveSystemPrompt()` | src/utils/systemPrompt.ts:41 | 组装 System Prompt |
| 3 | `loadMemoryPrompt()` | src/QueryEngine.ts:~48 | 加载记忆上下文 |
| 4 | `query()` | src/query.ts:301 | 执行单轮 Agent Loop |
| 5 | `recordTranscript()` | src/QueryEngine.ts:~200 | 持久化 transcript |
| 6 | `flushSessionStorage()` | src/QueryEngine.ts:~220 | 刷新 session 存储 |

---

<a name="chapter-3"></a>
# Chapter 3 — API 调用与流式响应

## 为什么这一层存在

将 LLM API 的网络通信细节封装为统一的 AsyncGenerator 接口，屏蔽 Provider 差异、重试逻辑和 KV-Cache 控制。上层只需 `for await (const msg of callModel(...))` 即可消费流式响应。

## 架构图

```mermaid
sequenceDiagram
    participant Q as query()
    participant CM as callModel()
    participant SDK as Anthropic SDK
    participant API as LLM API

    Q->>CM: messages + systemPrompt + tools
    CM->>SDK: create({stream: true, ...})
    SDK->>API: POST /v1/messages (streaming)
    loop 每个 SSE 事件
        API-->>SDK: content_block_delta / tool_use
        SDK-->>CM: StreamEvent
        CM-->>Q: yield StreamEvent
    end
    API-->>SDK: message_stop
    SDK-->>CM: 完整 AssistantMessage
    CM-->>Q: yield AssistantMessage
```

## 核心源码

**文件**：`src/services/api/claude.ts`

**KV-Cache 控制**（cache_control 标记）：

```typescript
// 三层 cache_control 标记
// 1. System Prompt 末尾
systemPrompt[systemPrompt.length - 1].cache_control = getCacheControl({ querySource })

// 2. 工具列表末尾
tools[tools.length - 1].cache_control = getCacheControl({ querySource })

// 3. 消息列表最后一条
messages[messages.length - 1].cache_control = getCacheControl({ querySource })
```

**cache_control 配置**：

```typescript
getCacheControl({ scope, querySource }) → {
  type: 'ephemeral',
  ttl?: '1h',     // 满足条件时（ANT 用户或订阅用户）
  scope?: 'org'   // 组织级 Cache 共享
}
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| 三层 cache_control | System/Tools/Messages 各一个 | 形成分层缓存，任一层变化只影响其后内容 | 单一 cache_control（粒度太粗） |
| TTL 启动时锁定 | 会话内不变 | 防止中途 TTL 变化导致 Cache Miss | 动态调整（每次变化都 Miss） |
| 流式传输 | SSE + AsyncGenerator | 实时 UI 更新；边收边执行工具 | 非流式（延迟高） |
| 双模型降级 | Primary → Fallback | 高负载时透明切换 | 失败直接报错 |

## 函数调用链

| # | 函数 | 文件:行 | 用途 |
|---|------|---------|------|
| 1 | `deps.callModel()` | src/query.ts:773 | 入口 |
| 2 | `getAnthropicClient()` | src/services/api/client.ts | 创建 SDK 客户端 |
| 3 | `client.messages.create({stream: true})` | @anthropic-ai/sdk | API 调用 |
| 4 | `getCacheControl()` | src/services/api/claude.ts | 计算 cache_control |
| 5 | `promptCacheBreakDetection.recordPromptState()` | src/services/api/promptCacheBreakDetection.ts | Cache 断裂检测预录 |
| 6 | `promptCacheBreakDetection.checkResponseForCacheBreak()` | 同上:~400 | 响应后分析 |

---

<a name="chapter-4"></a>
# Chapter 4 — 多 Provider 抽象

## 为什么这一层存在

Claude Code 支持 8 种 LLM Provider，从 Anthropic 直连到 AWS Bedrock、Google Vertex、Azure Foundry、GitHub Models/Copilot。Provider 层将认证、端点、模型映射和 SDK 差异统一封装。

## 架构图

```mermaid
flowchart LR
    subgraph Providers
        FP[firstParty<br/>api.anthropic.com]
        BR[bedrock<br/>AWS SDK]
        VX[vertex<br/>Google Auth]
        FD[foundry<br/>Azure Identity]
        GM[github-models<br/>OpenAI compat]
        GC[github-copilot<br/>Copilot API]
    end
    
    PC[providerConfig.ts] --> FP
    PC --> BR
    PC --> VX
    PC --> FD
    PC --> GM
    PC --> GC
    
    FP --> SDK[getAnthropicClient]
    BR --> SDK
    VX --> SDK
    FD --> SDK
    GM --> OAI[OpenAI compat shim]
    GC --> OAI
```

## 核心源码

**文件**：`src/utils/model/providerConfig.ts`（408 行）

```typescript
// src/utils/model/providerConfig.ts:7-46
export type ConfiguredProviderType =
  | 'firstParty'
  | 'bedrock'
  | 'vertex'
  | 'foundry'
  | 'anthropic-compatible'
  | 'openai-compatible'
  | 'github-models'
  | 'github-copilot'

export type ConfiguredProvider = {
  type?: ConfiguredProviderType
  name?: string
  baseURL?: string
  apiKeyEnv?: string
  authTokenEnv?: string
  defaultModel?: string
  models?: string[]
  smallFastModel?: string
  region?: string
  projectId?: string
  resource?: string
}
```

**内置 Provider 配置**（src/utils/model/providerConfig.ts:91-117）：

```typescript
'github-copilot': {
  type: 'github-copilot',
  baseURL: 'https://api.githubcopilot.com',
  authTokenEnv: 'GITHUB_COPILOT_TOKEN',
  defaultModel: 'claude-sonnet-4.6',
  smallFastModel: 'claude-haiku-4.5',
  models: [
    'claude-sonnet-4.6', 'claude-opus-4.6', 'claude-haiku-4.5',
    'claude-sonnet-4.5', 'claude-opus-4.5', 'claude-sonnet-4',
  ],
}
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| Provider 声明式配置 | JSON 对象 + type 字段 | 用户可通过 settings 添加自定义 Provider | 硬编码 switch-case |
| 认证链 | Provider 专属 → GH_TOKEN → GITHUB_TOKEN → CLI | 灵活适配不同环境 | 单一 env var |
| OpenAI 兼容 shim | 消息格式转换层 | GitHub Models 使用 OpenAI 格式 | 完全独立实现 |
| 内置 Provider 顺序 | firstParty 优先 | 默认最佳体验 | 字母序（用户困惑） |

## 函数调用链

| # | 函数 | 文件:行 | 用途 |
|---|------|---------|------|
| 1 | `getActiveProviderConfig()` | src/utils/model/providerConfig.ts:334 | 获取当前 Provider |
| 2 | `getActiveProviderType()` | 同上:159 | 返回 Provider 类型 |
| 3 | `getConfiguredProviderApiKey()` | 同上:366 | 获取 API Key |
| 4 | `isOpenAICompatibleProviderType()` | 同上:149 | 判断是否走 OpenAI shim |
| 5 | `getAnthropicClient()` | src/services/api/client.ts | 创建 SDK 客户端 |
| 6 | `getAPIProvider()` | src/utils/model/providers.ts:9 | 底层 Provider 检测 |

---

<a name="chapter-5"></a>
# Chapter 5 — Tool Interface 与 buildTool 工厂

## 为什么这一层存在

Tool Interface 是 Agent 与外部世界交互的合约。它定义了工具如何声明能力、如何执行、如何验证权限、如何渲染 UI。`buildTool()` 工厂确保所有工具拥有一致的默认行为。

## 架构图

```mermaid
classDiagram
    class Tool~Input, Output, P~ {
        +name: string
        +inputSchema: Input
        +maxResultSizeChars: number
        +call(args, context, canUseTool, parent, onProgress): Promise~ToolResult~
        +isConcurrencySafe(input): boolean
        +isReadOnly(input): boolean
        +checkPermissions(input, context): Promise~PermissionResult~
        +description(input, options): Promise~string~
        +userFacingName(input): string
    }
    
    class ToolResult~T~ {
        +data: T
        +newMessages?: Message[]
        +contextModifier?: function
        +mcpMeta?: object
    }
    
    class buildTool {
        <<factory>>
        +TOOL_DEFAULTS: object
        +buildTool(def): BuiltTool
    }
    
    Tool --> ToolResult : returns
    buildTool --> Tool : creates
```

## 核心源码

**文件**：`src/Tool.ts`（792 行）

```typescript
// src/Tool.ts:757-769 — TOOL_DEFAULTS（失败安全默认值）
const TOOL_DEFAULTS = {
  isEnabled: () => true,
  isConcurrencySafe: (_input?: unknown) => false,  // 默认假设不可并发
  isReadOnly: (_input?: unknown) => false,          // 默认假设有写操作
  isDestructive: (_input?: unknown) => false,
  checkPermissions: () => Promise.resolve({ behavior: 'allow', updatedInput }),
  toAutoClassifierInput: () => '',
  userFacingName: () => def.name,
}

// src/Tool.ts:783-792 — buildTool 工厂
export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return {
    ...TOOL_DEFAULTS,
    userFacingName: () => def.name,
    ...def,
  } as BuiltTool<D>
}
```

**ToolUseContext**（src/Tool.ts:158-300）— 工具执行的完整运行时上下文：

```typescript
export type ToolUseContext = {
  options: {
    commands: Command[]
    tools: Tools
    mainLoopModel: string
    mcpClients: MCPServerConnection[]
    isNonInteractiveSession: boolean
    agentDefinitions: AgentDefinitionsResult
    maxBudgetUsd?: number
    querySource?: QuerySource
    refreshTools?: () => Tools
  }
  abortController: AbortController
  readFileState: FileStateCache
  getAppState(): AppState
  setAppState(f: (prev: AppState) => AppState): void
  agentId?: AgentId
  agentType?: string
  messages: Message[]
  // + 50 个 UI 回调、追踪、Hook 字段
}
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| 失败安全默认值 | `isConcurrencySafe: false`, `isReadOnly: false` | 新工具忘写这些字段时走安全路径 | 无默认（编译错误但忘改也危险） |
| buildTool 工厂 | 展开 defaults + 用户定义 | 类型层面保证所有方法存在，消费方无需 `?.()` | 抽象基类（TypeScript 中不灵活） |
| maxResultSizeChars | 工具自声明 | 不同工具输出大小差异极大（Read: ∞, Bash: 100K） | 统一上限（对 Read 不合理） |
| ToolResult.contextModifier | 函数回调 | 非并发工具可修改后续工具的上下文 | 全局 state mutation |

## 工具注册

**文件**：`src/tools.ts`（350+ 行）

```typescript
// src/tools.ts:193-250 — getAllBaseTools()
export function getAllBaseTools(): Tools {
  return [
    AgentTool, TaskOutputTool, BashTool,
    ...(hasEmbeddedSearchTools() ? [] : [GlobTool, GrepTool]),
    FileReadTool, FileEditTool, FileWriteTool,
    // 40+ 更多工具，通过 feature() 门控
  ]
}

// src/tools.ts:345-350 — assembleToolPool()
export function assembleToolPool(permissionContext, mcpTools): Tools {
  const builtInTools = getTools(permissionContext)
  const allowedMcpTools = filterToolsByDenyRules(mcpTools, permissionContext)
  // 分区排序：内置工具在前（稳定 Cache Prefix），MCP 在后
  return uniqBy(
    [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
    'name',
  )
}
```

## 函数调用链

| # | 函数 | 文件:行 | 用途 |
|---|------|---------|------|
| 1 | `getAllBaseTools()` | src/tools.ts:193 | 获取全部内置工具 |
| 2 | `getTools()` | src/tools.ts:271 | 过滤后的工具集 |
| 3 | `assembleToolPool()` | src/tools.ts:345 | 合并内置+MCP |
| 4 | `buildTool()` | src/Tool.ts:783 | 工厂创建单个工具 |
| 5 | `filterToolsByDenyRules()` | src/tools.ts:262 | Deny 规则过滤 |

---

<a name="chapter-6"></a>
# Chapter 6 — StreamingToolExecutor：并发调度器

## 为什么这一层存在

LLM 响应是流式的，`tool_use` 块通常在响应前段出现。传统方式需等响应结束再执行工具。StreamingToolExecutor 在收到工具调用时**立即开始执行**，将工具执行时间与 LLM 生成时间重叠，降低体感延迟。

## 架构图

```mermaid
stateDiagram-v2
    [*] --> queued: addTool()
    queued --> executing: canExecuteTool() = true
    executing --> completed: 工具完成
    completed --> yielded: getCompletedResults()
    
    note right of queued
        非并发工具必须等待
        所有执行中工具完成
    end note
    
    note right of executing
        并发安全工具可并行
        非并发工具独占
    end note
```

## 核心源码

**文件**：`src/services/tools/StreamingToolExecutor.ts`（530 行）

```typescript
// src/services/tools/StreamingToolExecutor.ts:40-72
type TrackedTool = {
  id: string
  block: ToolUseBlock
  assistantMessage: AssistantMessage
  status: 'queued' | 'executing' | 'completed' | 'yielded'
  isConcurrencySafe: boolean
  promise?: Promise<void>
  results?: Message[]
  pendingProgress: Message[]
  contextModifiers?: Array<(context: ToolUseContext) => ToolUseContext>
}
```

**并发调度算法**（src/services/tools/StreamingToolExecutor.ts:140-151）：

```typescript
private canExecuteTool(isConcurrencySafe: boolean): boolean {
  const executingTools = this.tools.filter(t => t.status === 'executing')
  return (
    executingTools.length === 0 ||
    (isConcurrencySafe && executingTools.every(t => t.isConcurrencySafe))
  )
}
```

**错误级联**（src/services/tools/StreamingToolExecutor.ts:~380）：

```typescript
// Bash 错误级联到兄弟工具
if (isErrorResult && tool.block.name === BASH_TOOL_NAME) {
  this.hasErrored = true
  this.siblingAbortController.abort('sibling_error')
}
// 其他工具错误不级联（独立模型）
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| Bash 错误级联 | 仅 Bash 触发兄弟中止 | Shell 命令有隐式依赖（mkdir 失败→后续无意义） | 全部级联（过于激进）|
| 其他工具不级联 | Read/WebFetch 独立 | 文件读取、网络请求通常独立 | 全部级联（浪费已完成的工作） |
| 结果有序输出 | 按接收顺序 yield | 消息历史确定性，保护 KV Cache 稳定性 | 按完成顺序（Cache 不稳定） |
| Progress 立即 yield | 不排队 | 用户看到实时进度 | 与结果一起 yield（延迟高） |

## 并发不变量

| 场景 | 行为 |
|------|------|
| 队列为空 | 任何工具立即执行 |
| 并发工具 vs 并发工具 | 并行执行 |
| 非并发工具进入队列 | 等待所有执行中工具完成，独占执行 |
| 非并发工具执行中 | 后续所有工具排队 |

## 函数调用链

| # | 函数 | 文件:行 | 用途 |
|---|------|---------|------|
| 1 | `addTool()` | StreamingToolExecutor.ts:76 | 接收工具调用块 |
| 2 | `processQueue()` | 同上:140 | 调度循环 |
| 3 | `canExecuteTool()` | 同上:~130 | 并发判断 |
| 4 | `executeTool()` | 同上:265 | 执行单个工具 |
| 5 | `getCompletedResults()` | 同上:412 | 同步获取已完成结果 |
| 6 | `getRemainingResults()` | 同上:453 | 异步等待剩余结果 |

---

<a name="chapter-7"></a>
# Chapter 7 — 核心内置工具详解

## 为什么这一层存在

内置工具是 Agent 感知和操作外部世界的基本能力。每个工具的设计直接影响 Agent 的行为质量和安全性。

## 工具属性速查表

| 工具 | isConcurrencySafe | isReadOnly | maxResultSizeChars | 关键特性 |
|------|:-----------------:|:----------:|:------------------:|---------|
| BashTool | 依赖 isReadOnly | 启发式 | 30,000 | 沙箱支持；15s 自动后台化；搜索命令检测 |
| FileReadTool | ✓ | ✓ | Infinity | mtime 去重；拦截 /dev/zero；支持 PDF/图像/Notebook |
| FileEditTool | ✗ | ✗ | 100,000 | 原子性读-改-写；mtime 过期检查 |
| FileWriteTool | ✗ | ✗ | 100,000 | 文件历史备份；LSP 通知 |
| GlobTool | ✓ | ✓ | 100,000 | 结果上限 100；路径相对化 |
| GrepTool | ✓ | ✓ | 100,000 | ripgrep 集成；head_limit 250 |
| WebFetchTool | ✓ | ✓ | 100,000 | Deferred 工具；15 分钟缓存 |
| AgentTool | ✗ | 依赖 | 100,000 | 派生子 Agent；120s 自动后台化 |
| SkillTool | ✗ | 依赖 | 100,000 | Fork 子 Agent 执行技能 |
| MCPTool | 依赖 hint | 依赖 hint | 100,000 | 运行时从 MCP 服务器创建 |

## BashTool 详解

**文件**：`src/tools/BashTool/BashTool.tsx`（~1,143 行）

```typescript
// 关键常量
const PROGRESS_THRESHOLD_MS = 2000     // 2s 后显示 spinner
const AUTO_BACKGROUND_MS = 15_000      // 15s 后自动后台化（在 Agent 中）

// 搜索/读取命令启发式
const BASH_SEARCH_COMMANDS = new Set(['find', 'grep', 'rg', 'ag', ...])
const BASH_READ_COMMANDS = new Set(['cat', 'head', 'tail', 'jq', ...])
```

**BashTool 的 isReadOnly 决策链**：
1. 解析命令为 AST
2. 检查是否包含 `cd`（目录变更不是只读）
3. 检查命令是否全部在 READ_COMMANDS 集合中
4. 检查是否有写操作语法（`>`, `>>`, `|` 到写命令）

## FileReadTool 详解

**文件**：`src/tools/FileReadTool/FileReadTool.ts`

```typescript
// maxResultSizeChars: Infinity — 永不持久化（避免 Read→文件→Read 死循环）
// 去重：相同文件/偏移/限制 + mtime 未变 → FILE_UNCHANGED_STUB
// 拦截危险设备
const BLOCKED_DEVICES = ['/dev/zero', '/dev/urandom', '/dev/stdin', '/dev/tty']
```

支持的文件类型：文本（cat -n 格式）、图像（base64）、Jupyter Notebook、PDF（逐页提取）

---

<a name="chapter-8"></a>
# Chapter 8 — 上下文压缩：五级递进管线

## 为什么这一层存在

LLM 上下文窗口是有限资源（200K tokens）。一次工程会话可能产生数百次工具调用，每次 1-50K tokens。五级递进策略在**保护信息完整性**和**最小化 LLM 调用成本**之间取得平衡。

## 架构图

```mermaid
flowchart TD
    subgraph "每轮自动执行（零 LLM 开销）"
        L0[L0: Tool Output Budget<br/>持久化超大输出到磁盘]
        L1[L1: Snip Compact<br/>裁剪旧消息保留 Cache Prefix]
        L2[L2: MicroCompact<br/>时间衰减压缩 tool_result]
    end
    
    subgraph "按需触发（需 LLM 调用）"
        L3[L3: Context Collapse ~85%<br/>折叠式摘要]
        L4[L4: AutoCompact ~90%<br/>六阶段全量摘要]
    end
    
    L0 --> L1 --> L2 --> CHECK{token 使用率}
    CHECK -->|< 85%| DONE[继续]
    CHECK -->|85-90%| L3
    CHECK -->|> 90%| L4
    L3 --> DONE
    L4 --> DONE
```

## 核心源码

**L0 — Tool Output Budget**（src/constants/toolLimits.ts）：

```typescript
const DEFAULT_MAX_RESULT_SIZE_CHARS = 50_000        // 单工具上限
const MAX_TOOL_RESULTS_PER_MESSAGE_CHARS = 200_000  // 单消息聚合上限
const PREVIEW_SIZE_BYTES = 2_000                    // 持久化后的预览大小
```

**L2 — MicroCompact**（src/services/compact/microCompact.ts:41, 531 行）：

```typescript
const COMPACTABLE_TOOLS = new Set([
  'File read', 'Shell tools', 'Grep', 'Glob',
  'Web search', 'Web fetch', 'File edit', 'File write'
])
const TIME_BASED_MC_CLEARED_MESSAGE = '[Old tool result content cleared]'
```

**L4 — AutoCompact 阈值**（src/services/compact/autoCompact.ts:62-91）：

```typescript
export const AUTOCOMPACT_BUFFER_TOKENS = 13_000
const MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3
const MAX_OUTPUT_TOKENS_FOR_SUMMARY = 20_000

export function getAutoCompactThreshold(model: string): number {
  return getEffectiveContextWindowSize(model) - AUTOCOMPACT_BUFFER_TOKENS
}
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| 五级递进 | 从轻到重 | 大多数情况 L0-L2 就够，避免不必要的 LLM 调用 | 单一策略（要么浪费要么信息损失大） |
| L0 磁盘持久化 | 超大输出写 tool-results/ | 上下文中只保留预览，原始数据不丢失 | 直接截断（信息丢失不可逆） |
| L2 时间衰减 | 越旧压缩越狠 | 近期工具结果更可能被引用 | 统一压缩率（对新内容不公平） |
| L4 熔断器 | 连续 3 次失败停止 | 防止不可恢复场景浪费 API 调用 | 无限重试（浪费资源） |
| 压缩方向 `'from'` | 保留前缀裁剪中段 | 保护 KV Cache 已缓存的历史 prefix | `'to'` 方向（Cache 全量失效） |

## 函数调用链

| # | 函数 | 文件:行 | 用途 |
|---|------|---------|------|
| 1 | `applyToolResultBudget()` | src/query.ts:481 | L0 执行 |
| 2 | `snipCompactIfNeeded()` | src/query.ts:505 | L1 执行 |
| 3 | `deps.microcompact()` | src/query.ts:518 | L2 执行 |
| 4 | `contextCollapse.applyCollapsesIfNeeded()` | src/query.ts:546 | L3 执行 |
| 5 | `deps.autocompact()` | src/query.ts:560 | L4 执行 |
| 6 | `getAutoCompactThreshold()` | src/services/compact/autoCompact.ts:72 | 阈值计算 |
| 7 | `getEffectiveContextWindowSize()` | 同上:33 | 有效窗口计算 |

---

<a name="chapter-9"></a>
# Chapter 9 — 持久化记忆系统

## 为什么这一层存在

会话结束后，有价值的上下文（用户偏好、项目约定、外部系统指针）应当在未来会话中可用。记忆系统实现跨会话的知识持久化和检索。

## 架构图

```mermaid
flowchart LR
    subgraph 记忆存储
        MD[MEMORY.md<br/>索引入口<br/>≤200行/25KB]
        Files[*.md<br/>记忆文件<br/>含 frontmatter]
    end
    
    subgraph 记忆类型
        U[user — 用户画像]
        F[feedback — 工作指导]
        P[project — 项目状态]
        R[reference — 外部指针]
    end
    
    subgraph 检索
        Find[findRelevantMemories<br/>Sonnet 评分]
        Scan[memoryScan<br/>最新 200 个文件]
    end
    
    MD --> Files
    Files --> U & F & P & R
    Find --> Scan --> Files
```

## 核心源码

**文件**：`src/memdir/memdir.ts`（21,681 bytes）

```typescript
// 关键常量
const ENTRYPOINT_NAME = 'MEMORY.md'
const MAX_ENTRYPOINT_LINES = 200
const MAX_ENTRYPOINT_BYTES = 25_000
```

**记忆检索算法**（src/memdir/findRelevantMemories.ts）：

```typescript
async function findRelevantMemories(
  query: string,
  memoryDir: string,
  alreadySurfaced: string[] = []
): Promise<MemoryResult[]> {
  // Step 1: 扫描最新 200 个 .md 文件，读取 frontmatter
  const files = await memoryScan(memoryDir, 200)
  // Step 2: 构建清单 [type] filename (timestamp): description
  const manifest = formatManifest(files)
  // Step 3: Sonnet 选择相关记忆
  const selected = await callSonnetWithSchema(manifest, { query, count: 5 })
  // Step 4: 过滤已展示的，返回最多 5 条
  return selected.filter(f => !alreadySurfaced.includes(f)).slice(0, 5)
}
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| 文件系统存储 | Markdown + frontmatter | 人类可读可编辑；Git 友好 | 数据库（过重） |
| LLM 驱动检索 | Sonnet 评分 | 理解语义相关性 | 关键词匹配（语义差） |
| 索引上限 200 行 | 硬限制 | 防止 system prompt 膨胀 | 无限制（token 爆炸） |
| 四种类型分类 | user/feedback/project/reference | 便于检索时优先级排序 | 无分类（检索噪音大） |

---

<a name="chapter-10"></a>
# Chapter 10 — Session 存储与恢复

## 为什么这一层存在

支持 `/resume` 恢复上一次会话、崩溃恢复不丢失进度、多会话并行管理。

## 核心机制

- **Transcript 持久化**：每轮 `recordTranscript()` 增量写入 JSONL 格式到 `~/.claude/sessions/{sessionId}/transcript.jsonl`
- **Cost 状态持久化**：`saveCurrentSessionCosts()` 在会话结束时保存费用数据
- **恢复路径**：`/resume` → 读取 transcript → 重建 `mutableMessages` → 恢复 `totalUsage`
- **Session ID 生成**：UUID v4，通过 `--resume {id}` 指定恢复目标

---

<a name="chapter-11"></a>
# Chapter 11 — MCP 协议与外部工具池

## 为什么这一层存在

MCP（Model Context Protocol）让 Claude Code 能连接任意外部工具服务器，无需修改核心代码。从数据库查询到 Slack 消息，任何遵循 MCP 协议的服务都可成为 Agent 的工具。

## 架构图

```mermaid
flowchart TD
    subgraph Claude Code
        Client[MCP Client<br/>src/services/mcp/client.ts]
        Pool[assembleToolPool]
    end
    
    subgraph Transports
        STDIO[Stdio<br/>本地进程]
        SSE[SSE<br/>HTTP 流]
        WS[WebSocket<br/>双向]
        HTTP[StreamableHTTP]
    end
    
    subgraph MCP Servers
        S1[Slack MCP]
        S2[GitHub MCP]
        S3[DB MCP]
    end
    
    Client --> STDIO & SSE & WS & HTTP
    STDIO --> S1
    SSE --> S2
    WS --> S3
    Client --> Pool
```

## 核心源码

**文件**：`src/services/mcp/client.ts`（2,600+ 行）

**工具命名约定**：
```
mcp__{serverName}__{toolName}
```

**MCP 工具实例化**（src/services/mcp/client.ts:1743-1998）：

```typescript
// 每个 MCP 服务器工具 → 包装为标准 Tool 接口
{
  name: `mcp__${serverName}__${toolName}`,
  call: async (args) => {
    await ensureConnectedClient()
    return callMCPToolWithUrlElicitationRetry(args)
  },
  checkPermissions: () => ({ behavior: 'passthrough' }),
  // 使用 MCP annotations：readOnlyHint, destructiveHint
}
```

**关键常量**：
```typescript
const DEFAULT_MCP_TOOL_TIMEOUT_MS = 100_000_000  // ~27.8 小时（实际不超时）
const MAX_MCP_DESCRIPTION_LENGTH = 2048
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| 工具名双下划线分隔 | `mcp__server__tool` | 防止与内置工具冲突；支持服务器级权限规则 | 直接用原名（冲突风险） |
| Permission passthrough | MCP 工具默认 passthrough | 让通用权限系统统一处理 | 每个 MCP 工具自行判断（重复逻辑） |
| 超长超时 | 27.8 小时 | MCP 工具可能涉及长时间操作（审批流） | 短超时（误杀合法操作） |
| Transport 抽象 | 4 种传输层 | 适配不同部署场景 | 仅支持一种（灵活性差） |

---

<a name="chapter-12"></a>
# Chapter 12 — Skill 与 Plugin 系统

## 为什么这一层存在

Skill 是以 Markdown 定义的 PromptCommand，让用户和社区可以不写 TypeScript 就扩展 Agent 的能力。Plugin 是 Skill 的集合，支持启用/禁用管理。

## 架构图

```mermaid
flowchart TD
    subgraph 发现优先级
        Managed[Managed<br/>企业策略]
        User[User<br/>~/.claude/skills/]
        Project[Project<br/>.claude/skills/]
        Bundled[Bundled<br/>内置 20 个]
        PluginSkills[Plugin Skills]
        MCPSkills[MCP Skills]
    end
    
    Managed --> Loader[loadSkillsDir.ts]
    User --> Loader
    Project --> Loader
    Bundled --> Loader
    PluginSkills --> Loader
    MCPSkills --> Loader
    
    Loader --> Commands[Command[]]
    Commands --> SkillTool[SkillTool.call]
    SkillTool --> Fork[Fork SubAgent]
```

## 核心源码

**文件**：`src/skills/loadSkillsDir.ts`（500+ 行）

**Skill Frontmatter 字段**（src/skills/loadSkillsDir.ts:185-265）：

```yaml
---
name: commit-push-pr
description: 创建 commit、push 并开 PR
allowed-tools:
  - Bash(git add:*)
  - Bash(git commit:*)
model: claude-opus-4
context: fork
paths:
  - "**/*.ts"
hooks:
  PostToolUse:
    - matcher: Bash
      hooks:
        - type: command
          command: echo "Tool used"
---
```

**Plugin 结构**（src/plugins/builtinPlugins.ts:~20）：

```typescript
interface BuiltinPluginDefinition {
  name: string
  description: string
  version: string
  skills?: BundledSkillDefinition[]
  hooks?: HooksConfig
  mcpServers?: ManagedMcpServer[]
  defaultEnabled?: boolean
  isAvailable?(): boolean
}
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| Markdown 定义 | Frontmatter + 内容 | 零代码扩展；人类可读 | JSON/YAML（不直观） |
| 条件激活 (paths) | gitignore 语法匹配 | 仅在相关项目中激活 | 始终可见（噪音大） |
| Fork 执行 | 子 Agent 隔离 | Skill 执行不污染父上下文 | Inline 执行（上下文膨胀） |
| 去重 (realpath) | 符号链接检测 | 防止同一文件注册两次 | 按名称去重（漏检） |

---

<a name="chapter-13"></a>
# Chapter 13 — Hook 系统

## 为什么这一层存在

> **"Hook around the loop, never rewrite the loop"**

Hook 系统允许用户在 Agent Loop 关键节点注入自定义逻辑，而不修改主循环。这是 Harness 可扩展性的核心机制。

## 架构图

```mermaid
sequenceDiagram
    participant Loop as Agent Loop
    participant Pre as PreToolUse Hook
    participant Tool as Tool.call()
    participant Post as PostToolUse Hook
    participant Stop as Stop Hook

    Loop->>Pre: 工具调用前
    Pre-->>Loop: allow/deny/modify input
    Loop->>Tool: 执行工具
    Tool-->>Loop: ToolResult
    Loop->>Post: 工具调用后
    Post-->>Loop: 后处理
    Loop->>Stop: 模型输出结束
    Stop-->>Loop: block/continue
```

## 核心源码

**文件**：`src/utils/hooks.ts`（2,678+ 行）

**Hook 类型**（src/types/hooks.ts）：

```typescript
// 四种 Hook 执行方式
type HookDef =
  | { type: 'command'; command: string; timeout?: number; async?: boolean }
  | { type: 'prompt'; prompt: string; model?: string }
  | { type: 'http'; url: string; headers?: Record<string, string> }
  | { type: 'agent'; prompt: string; model?: string }
```

**Hook 事件**（20+ 种）：

| 事件 | 触发位置 | 说明 |
|------|---------|------|
| `SessionStart` | setup.ts | 会话开始 |
| `PreToolUse` | 工具执行前 | 可修改输入/阻止执行 |
| `PostToolUse` | 工具执行后 | 后处理 |
| `Stop` | 模型输出结束 | 可阻塞循环继续 |
| `PermissionRequest` | 权限询问时 | 自定义审批流 |
| `UserPromptSubmit` | 用户发送消息 | 预处理 |

**关键常量**：
```typescript
const TOOL_HOOK_EXECUTION_TIMEOUT_MS = 600_000  // 10 分钟超时
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| 信任门控 | 所有 Hook 需工作区信任 | 防止 RCE 漏洞 | 无门控（安全风险） |
| 错误隔离 | 单个 Hook 失败不崩循环 | 健壮性 | 严格模式（一个失败全停） |
| 去重 | pluginRoot + payload 为 key | 防止重复执行 | 无去重（浪费资源） |
| Async Hook | 首行 `{"async": true}` | 后台执行不阻塞 | 所有阻塞（延迟高） |

---

<a name="chapter-14"></a>
# Chapter 14 — 子 Agent 与上下文隔离

## 为什么这一层存在

子 Agent 让主 Agent 可以委派复杂子任务，而不污染自己的上下文窗口。子 Agent 独立执行后只需返回精炼的结论。

## 架构图

```mermaid
flowchart TD
    Parent[父 Agent<br/>messages: [...历史...]] --> |AgentTool.call| Fork{Fork 模式?}
    Fork -->|是| ForkAgent[Fork Agent<br/>共享 CacheSafeParams<br/>继承上下文]
    Fork -->|否| IndAgent[独立 Agent<br/>fresh messages[]<br/>隔离上下文]
    
    ForkAgent --> Result[返回结论]
    IndAgent --> Result
    Result --> Parent
```

## 核心源码

**文件**：`src/tools/AgentTool/AgentTool.tsx`

```typescript
// AgentTool Input Schema
{
  description: string,     // 3-5 词任务描述
  prompt: string,          // 完整任务指令
  subagent_type?: string,  // 'Explore' | 'Plan' | 'code-reviewer' | 自定义
  model?: 'sonnet' | 'opus' | 'haiku',
  run_in_background?: boolean,
  isolation?: 'worktree' | 'remote',
}
```

**CacheSafeParams**（父子复用 Cache）：

```typescript
type CacheSafeParams = {
  systemPrompt: SystemPrompt     // 与父 Agent 完全相同
  userContext: { [k: string]: string }
  systemContext: { [k: string]: string }
  toolUseContext: ToolUseContext  // 含相同工具列表
  forkContextMessages: Message[] // Fork 模式下的父上下文
}
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| 上下文隔离 | fresh messages[] | 子任务的大量工具输出不污染父上下文 | 共享历史（父上下文爆炸） |
| Fork 模式 | 共享 CacheSafeParams | 共享 KV Cache，节省成本 | 完全独立（Cache Miss） |
| 自动后台化 | 120s 后自动 | 长任务不阻塞用户交互 | 始终前台（阻塞） |
| Agent 类型 | 可自定义 system prompt | 专用 Agent 如 Explore 有优化的指令 | 统一 system prompt（通用但非最优） |

---

<a name="chapter-15"></a>
# Chapter 15 — Agent Team 架构

## 为什么这一层存在

复杂任务需要多个 Agent 并行协作。Team 架构通过 Mailbox 异步通信、共享任务列表和自组织认领机制实现多 Agent 协作。

## 架构图

```mermaid
flowchart TD
    Leader[Leader Agent<br/>team-lead@my-team] --> |TeamCreateTool| TF[TeamFile<br/>.claude/teams/my-team.json]
    Leader --> |SendMessage| MB1[Mailbox A]
    Leader --> |SendMessage| MB2[Mailbox B]
    
    subgraph 队友
        A[researcher@my-team] --> MB1
        B[implementer@my-team] --> MB2
    end
    
    subgraph 共享任务列表
        T1[Task 1: pending]
        T2[Task 2: in_progress → A]
        T3[Task 3: completed]
    end
    
    A --> |认领| T2
    B --> |等待| T1
```

## 核心源码

**Mailbox**（src/utils/mailbox.ts:19-72）：

```typescript
type Message = {
  id: string
  source: 'user' | 'teammate' | 'system' | 'tick' | 'task'
  content: string
  from?: string
  color?: string
  timestamp: string
}

class Mailbox {
  send(msg): void     // 有 waiter 直接 resolve；否则入队
  receive(fn): Promise<Message>  // 有匹配项立即返回；否则等待
  poll(fn): Message | undefined  // 非阻塞
}
```

**TeamFile 结构**（src/utils/swarm/teamHelpers.ts:64-90）：

```typescript
type TeamFile = {
  name: string
  leadAgentId: string            // "team-lead@my-team"
  leadSessionId?: string
  members: Array<{
    agentId: string              // "researcher@my-team"
    name: string
    agentType?: string
    model?: string
    planModeRequired?: boolean
    backendType?: 'tmux' | 'iterm2' | 'in-process'
    subscriptions: string[]
  }>
}
```

**Agent ID 格式**（src/utils/agentId.ts:38）：

```typescript
formatAgentId(agentName, teamName): string  // → "agentName@teamName"
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| Mailbox 模式 | waiter + queue | 异步友好；先 receive 后 send 也能工作 | 轮询（CPU 浪费） |
| 自组织认领 | idle 状态自动认领 pending 任务 | Leader 无需逐一分配 | 中心调度（Leader 瓶颈） |
| UI 消息上限 | TEAMMATE_MESSAGES_UI_CAP = 50 | 防止 RSS 内存爆炸 | 无限制（内存泄漏） |
| 三种后端 | tmux / iTerm2 / in-process | 适配不同终端环境 | 仅一种（兼容性差） |

---

<a name="chapter-16"></a>
# Chapter 16 — Coordinator 模式

## 为什么这一层存在

Coordinator 模式是一种特殊的 Agent 编排方式：一个 Coordinator Agent 管理多个 Worker Agent，将研究任务并行化、实现任务串行化，并在 Worker 之间综合结论。

## 核心源码

**文件**：`src/coordinator/coordinatorMode.ts`

```typescript
// 激活条件
isCoordinatorMode(): boolean {
  return feature('COORDINATOR_MODE') &&
    isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)
}
```

**Coordinator 角色定义**：
- 通过 `Agent` 工具派发 Worker
- 通过 `SendMessage` 工具继续 Worker
- 研究任务并行化，写操作串行化
- 接收 `<task-notification>` XML 块获取 Worker 状态

---

<a name="chapter-17"></a>
# Chapter 17 — Worktree 隔离与远程模式

## 为什么这一层存在

并行 Agent 修改同一目录会产生冲突。Git Worktree 为每个 Agent 提供独立的工作目录和 Git 分支。

## 核心源码

**文件**：`src/tools/EnterWorktreeTool/EnterWorktreeTool.ts`

```typescript
// Input
{ name?: string }  // 可选 worktree 名，省略则自动生成

// Output
type Output = {
  worktreePath: string
  worktreeBranch?: string
  message: string
}
```

**Worktree 目录结构**：
```
主仓库:     /project/              (main 分支)
Worktree A: /project/.claude/worktrees/feature-a/  (feature-a 分支)
Worktree B: /project/.claude/worktrees/feature-b/  (feature-b 分支)
```

---

<a name="chapter-18"></a>
# Chapter 18 — 自研 Ink 渲染引擎

## 为什么这一层存在

标准 ink.js 的渲染策略和布局能力不满足 Claude Code 的复杂 TUI 需求。自研版本提供帧级 Diff 渲染、Facebook Yoga Flexbox 布局、虚拟滚动和两阶段事件系统。

## 架构图

```mermaid
flowchart LR
    React[React 组件] --> DOM[自研 DOM<br/>ink-root/box/text]
    DOM --> Yoga[Yoga Layout<br/>纯 TS 移植]
    Yoga --> Frame[Frame<br/>字符网格]
    Frame --> Diff[Diff<br/>新旧帧差异]
    Diff --> ANSI[ANSI 转义序列]
    ANSI --> stdout
```

## 核心源码

**文件**：`src/ink/dom.ts`（15,610 bytes）

```typescript
// src/ink/dom.ts:12-91
export type ElementNames =
  | 'ink-root' | 'ink-box' | 'ink-text' | 'ink-virtual-text'
  | 'ink-link' | 'ink-progress' | 'ink-raw-ansi'

export type DOMElement = {
  nodeName: ElementNames
  attributes: Record<string, DOMNodeAttribute>
  childNodes: DOMNode[]
  dirty: boolean
  yogaNode?: LayoutNode
  scrollTop?: number
  focusManager?: FocusManager
}
```

**Layout Node 接口**（src/ink/layout/node.ts:93-152）：

```typescript
export type LayoutNode = {
  calculateLayout(width?, height?): void
  setMeasureFunc(fn: LayoutMeasureFunc): void
  setFlexDirection(dir): void
  setFlexGrow(value): void
  setOverflow(overflow): void
  getComputedLeft(): number
  getComputedTop(): number
  getComputedWidth(): number
  getComputedHeight(): number
}
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| 自研 DOM | 自定义节点类型 | 精确控制渲染管线 | 标准 ink.js（性能不足） |
| Yoga TS 移植 | 纯 TypeScript 2,500 行 | 避免 C++ 原生依赖 | WASM Yoga（启动慢） |
| 帧级 Diff | 新旧帧比较 | 最小化终端写入 | 全量重绘（闪烁） |
| 两阶段事件 | 捕获→冒泡（仿 react-dom） | 支持 stopPropagation | 简单回调（无传播控制） |

---

<a name="chapter-19"></a>
# Chapter 19 — React 组件架构与状态管理

## 为什么这一层存在

Claude Code 的 TUI 使用 React 组件模型管理复杂的 UI 状态。AppState 是全局状态容器，通过 Zustand store 提供响应式更新。

## 核心源码

**文件**：`src/state/AppStateStore.ts`（22,416 bytes）

```typescript
// AppState 核心字段（100+ 字段，按分组）
type AppState = DeepImmutable<{
  // 设置与模型
  settings: SettingsJson
  mainLoopModel: ModelSetting

  // UI 状态
  expandedView: 'none' | 'tasks' | 'teammates'
  footerSelection: FooterItem | null

  // Agent 与团队
  toolPermissionContext: ToolPermissionContext
  tasks: { [taskId: string]: TaskState }
  agentNameRegistry: Map<string, AgentId>

  // 远程与桥接
  replBridgeEnabled: boolean
  replBridgeConnected: boolean
  remoteConnectionStatus: 'connecting' | 'connected' | 'reconnecting' | 'disconnected'

  // MCP
  mcp: { clients[], tools[], commands[], resources[] }
}>
```

---

<a name="chapter-20"></a>
# Chapter 20 — 启动与引导链路

## 为什么这一层存在

启动链路决定了首次交互延迟。Claude Code 的设计原则是：**让 `--version` 在零模块加载的情况下立即返回**，同时通过并行预取隐藏冷启动开销。

## 架构图

```mermaid
flowchart TD
    Entry[bootstrap-entry.ts<br/>6 行] --> Macro[bootstrapMacro.ts<br/>注入 MACRO]
    Macro --> CLI[entrypoints/cli.tsx<br/>快速路径分发]
    
    CLI --> |--version| V[MACRO.VERSION<br/>~5ms 返回]
    CLI --> |--daemon| D[daemonMain]
    CLI --> |remote-control| B[bridgeMain]
    CLI --> |默认| Main[main.tsx<br/>4,690 行]
    
    Main --> MDM[startMdmRawRead<br/>并行子进程]
    Main --> KC[startKeychainPrefetch<br/>并行子进程]
    Main --> Init[init()<br/>memoized]
    Init --> Setup[setup.ts]
    Setup --> REPL[launchRepl]
    REPL --> Defer[startDeferredPrefetches<br/>首帧后执行]
```

## 核心源码

**bootstrap-entry.ts**（6 行）：
```typescript
import { ensureBootstrapMacro } from './bootstrapMacro'
ensureBootstrapMacro()
await import('./entrypoints/cli.tsx')
```

**快速路径表**（src/entrypoints/cli.tsx）：

| 参数 | 加载模块 | 延迟 |
|------|---------|------|
| `--version` | 零 | ~5ms |
| `--dump-system-prompt` | 最小集 | ~50ms |
| `--daemon-worker` | Daemon Worker | ~100ms |
| `remote-control` | Bridge | ~200ms |
| 默认（交互式） | main.tsx | ~500ms |

**并行预取**（src/main.tsx:8-19）：

```typescript
profileCheckpoint('main_tsx_entry')     // T=0
startMdmRawRead()                        // 并行：macOS MDM 策略
startKeychainPrefetch()                  // 并行：Keychain OAuth Token
// → 50-200ms 的外部进程调用完全隐藏在模块加载时间内
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| 快速路径分发 | cli.tsx 零加载路径 | --version 5ms 返回 | 全量加载后判断（慢） |
| 并行预取 | import 链期间 spawn 子进程 | 隐藏外部 I/O 延迟 | 串行等待（首交互延迟高） |
| Memoized init() | 单次执行保证 | 重复调用安全 | 全局 flag（容易遗忘检查） |
| Deferred prefetch | 首帧后执行 | 不阻塞 TUI 显示 | 启动时全部加载（白屏久） |

## 函数调用链

| # | 函数 | 文件:行 | 用途 |
|---|------|---------|------|
| 1 | `ensureBootstrapMacro()` | src/bootstrapMacro.ts:24 | 注入 MACRO 全局 |
| 2 | `main()` (cli) | src/entrypoints/cli.tsx:33 | 快速路径分发 |
| 3 | `startMdmRawRead()` | src/utils/settings/mdm/rawRead.ts | MDM 预取 |
| 4 | `startKeychainPrefetch()` | src/utils/secureStorage/keychainPrefetch.ts | Keychain 预取 |
| 5 | `main()` (REPL) | src/main.tsx:585 | 主 REPL 入口 |
| 6 | `init()` | src/entrypoints/init.ts:57 | 系统初始化 |
| 7 | `setup()` | src/setup.ts:56 | 会话设置 |
| 8 | `startDeferredPrefetches()` | src/main.tsx:388 | 延迟预取 |

---

<a name="chapter-21"></a>
# Chapter 21 — CLI 命令系统

## 为什么这一层存在

命令系统统一管理所有用户可触发的操作（`/commit`、`/clear`、`/model` 等），支持静态注册和运行时动态注入（Skills、Plugins）。

## 核心源码

**文件**：`src/commands.ts`（~410 行）

**命令类型**：
```typescript
type Command =
  | PromptCommand      // /commit, /review — 向 LLM 发送提示
  | LocalCommand       // /clear — 同步本地操作
  | LocalJSXCommand    // /model, /config — React UI 面板
  | LocalMCPCommand    // MCP 工具命令
  | LocalPluginCommand // 插件命令
```

**动态命令发现**：
```typescript
async function getSkillToolCommands(cwd: string): Promise<Command[]> {
  const [skillDirCommands, pluginSkills, bundledSkills, builtinPluginSkills] =
    await Promise.all([
      getSkillDirCommands(cwd),
      getPluginSkills(),
      getBundledSkills(),
      getBuiltinPluginSkillCommands(),
    ])
  return [...skillDirCommands, ...pluginSkills, ...bundledSkills, ...builtinPluginSkills]
}
```

---

<a name="chapter-22"></a>
# Chapter 22 — Bridge 远程控制

## 为什么这一层存在

Bridge 模式允许远程客户端（Claude.ai Web 端、移动端）控制本地 Claude Code 实例。它通过长轮询获取工作、spawning 会话、心跳保活和权限桥接实现远程 Agent 执行。

## 核心源码

**文件**：`src/bridge/bridgeMain.ts`（2,999 行）

```typescript
// src/bridge/types.ts:81-115
export type BridgeConfig = {
  dir: string
  machineName: string
  maxSessions: number
  spawnMode: 'single-session' | 'worktree' | 'same-dir'
  bridgeId: string
  workerType: 'claude_code' | 'claude_code_assistant'
  environmentId: string
  apiBaseUrl: string
  sessionIngressUrl: string
  sessionTimeoutMs?: number
}

// Backoff 配置
const DEFAULT_BACKOFF: BackoffConfig = {
  connInitialMs: 2_000,
  connCapMs: 120_000,       // 最大 2 分钟
  connGiveUpMs: 600_000,    // 10 分钟后放弃
  generalInitialMs: 500,
  generalCapMs: 30_000,
}
```

**Bridge 主循环**：
```typescript
while (!aborted) {
  await pollForWork()              // 获取新会话
  await heartbeatActiveWorkItems() // 保持活跃
  await sleep(POLL_INTERVAL_MS)
}
```

---

<a name="chapter-23"></a>
# Chapter 23 — 权限与安全模型

## 为什么这一层存在

Agent 拥有文件写入、Shell 执行等强大能力。权限系统确保在安全约束下给 Agent 最大行动自由，同时防止意外的破坏性操作。

## 架构图

```mermaid
flowchart TD
    Call[工具调用] --> V[validateInput]
    V --> CP[checkPermissions<br/>工具自身逻辑]
    CP --> Rules{规则引擎}
    
    Rules --> Deny[alwaysDeny → 拒绝]
    Rules --> Ask[alwaysAsk → 询问]
    Rules --> Allow[alwaysAllow → 允许]
    Rules --> Mode{Permission Mode}
    
    Mode --> |bypass| AllowAll[全部允许]
    Mode --> |auto| Classifier[ML 分类器]
    Mode --> |default| UserAsk[询问用户]
    Mode --> |plan| ReadOnly[仅读操作]
    
    Classifier --> |safe| AllowAll
    Classifier --> |risky| UserAsk
```

## 核心源码

**文件**：`src/utils/permissions/permissions.ts`（1,487 行）

**权限模式**：
```typescript
type PermissionMode = 'default' | 'acceptEdits' | 'dontAsk' | 'auto' | 'plan' | 'bypassPermissions' | 'bubble'
```

**规则优先级**（从高到低）：
```
policySettings > localSettings > userSettings > projectSettings > flagSettings > cliArg > command > session
```

**ML 安全分类器**（auto 模式）：

```typescript
type YoloClassifierResult = {
  shouldBlock: boolean
  reason: string
  stage?: 'fast' | 'thinking'  // 两阶段管道
  unavailable?: boolean
}
// 熔断器：连续 3 次失败后停止重试
```

## 设计决策表

| 决策 | 选择 | 理由 | 替代方案 |
|------|------|------|---------|
| 不可变 PermissionContext | DeepImmutable 快照 | 防止 Agent 运行时篡改规则 | 可变引用（安全风险） |
| ML 分类器 + 熔断器 | 两阶段 + 3 次失败停止 | 平衡自动化和安全 | 无分类器（全部询问，体验差） |
| Bubble 模式 | 子 Agent 权限冒泡到父 | 统一审批点 | 子 Agent 独立审批（用户疲劳） |
| Deny 规则最高优先 | 任何来源的 deny 都生效 | 安全不可妥协 | Allow 可覆盖 deny（危险） |

---

<a name="chapter-24"></a>
# Chapter 24 — KV-Cache 感知设计

## 为什么这一层存在

> **"Claude Code 的所有设计决策都围绕'如何最大化 Prompt Cache 命中'展开。"**

Cache Hit 降低 90% 费用和 80% 首 token 延迟。这不是一个可选优化——它是 Agent 可用性的基础。

## 架构图

```mermaid
flowchart TD
    subgraph "API 请求结构（按 Token 顺序）"
        SP[System Prompt<br/>cache_control ①]
        Tools[工具列表（按名排序）<br/>cache_control ②]
        Msgs[消息历史<br/>最后一条 cache_control ③]
    end
    
    SP --> Tools --> Msgs
    
    subgraph "Cache 命中条件"
        C1[① 命中：System Prompt 未变]
        C2[② 命中：工具列表未变]
        C3[③ 命中：历史消息前缀未变]
    end
```

## 全系统 Cache 优化策略

| 设计决策 | 文件 | Cache 价值 |
|---------|------|-----------|
| System Prompt 静态/动态分区 | src/constants/systemPromptSections.ts | 静态区全局共享 |
| 工具列表分区排序 | src/tools.ts:345 | 内置工具 Prefix 稳定 |
| cache_control 仅放最后一条消息 | src/services/api/claude.ts | 保护历史消息 |
| Fork Agent 复用 CacheSafeParams | src/tools/AgentTool/ | 父子共享 Cache |
| 压缩方向选 'from' | src/services/compact/ | 保护已缓存前缀 |
| TTL 启动时锁定 | src/services/api/claude.ts | 防止中途变化 |
| MicroCompact 固定占位符 | src/services/compact/microCompact.ts | 占位内容不变 |
| 工具名字典序 | src/tools.ts | 新增工具不改现有顺序 |

## Cache 断裂检测

**文件**：`src/services/api/promptCacheBreakDetection.ts`（728 行）

```typescript
// Phase 1：预调用状态录制
recordPromptState(snapshot) → {
  systemPromptHash, toolSchemaHash, cacheControlHash,
  perToolHashes, betaFlags, autoModeState
}

// Phase 2：后调用分析
checkResponseForCacheBreak(querySource, cacheReadTokens, ...) → {
  // 检测：cacheReadTokens < prevCacheRead * 0.95
  // 最小 2,000 tokens 下降才触发
  // 发送 tengu_prompt_cache_break 分析事件
}
```

---

<a name="chapter-25"></a>
# Chapter 25 — 错误恢复策略

## 为什么这一层存在

Agent 在长时间运行中不可避免地遇到各种错误。良好的错误恢复让 Agent 能从 prompt_too_long、max_output_tokens 等可恢复错误中自动恢复，而无需用户干预。

## 恢复策略树

```
prompt_too_long 错误
    ├── Tier 1: Context Collapse drain（零 API 调用）
    │     成功 → collapse_drain_retry
    ├── Tier 2: Reactive Compact（一次 LLM 调用）
    │     成功 → reactive_compact_retry
    └── Tier 3: 放弃 → yield 错误

max_output_tokens 错误
    ├── Tier 1: Token 升级 8K→64K（每轮仅一次）
    │     成功 → max_output_tokens_escalate
    ├── Tier 2: 续写注入（最多 3 次）
    │     成功 → max_output_tokens_recovery
    └── Tier 3: 正常继续

media_size_error
    └── Reactive Compact + 图像剥离
```

## 核心源码

```typescript
// src/query.ts — max_output_tokens 恢复
const MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3

// 策略一：升级
if (!hasEscalated && !maxOutputTokensOverride) {
  maxOutputTokensOverride = ESCALATED_MAX_TOKENS
  transition = { reason: 'max_output_tokens_escalate' }
  continue
}

// 策略二：续写注入
if (maxOutputTokensRecoveryCount < MAX_OUTPUT_TOKENS_RECOVERY_LIMIT) {
  maxOutputTokensRecoveryCount++
  // 注入："Resume directly from where you left off..."
  transition = { reason: 'max_output_tokens_recovery' }
  continue
}
```

---

<a name="chapter-26"></a>
# Chapter 26 — 成本追踪与 Token 预算

## 为什么这一层存在

API 调用有成本。成本追踪让用户了解花费，Token 预算机制防止 Agent 无限循环消耗资源。

## 核心源码

**文件**：`src/cost-tracker.ts`

```typescript
type StoredCostState = {
  totalCostUSD: number
  totalAPIDuration: number
  totalAPIDurationWithoutRetries: number
  totalToolDuration: number
  totalLinesAdded: number
  totalLinesRemoved: number
  modelUsage: { [modelName: string]: ModelUsage }
}
```

**Token 预算**（src/query/tokenBudget.ts:94 行）：

```typescript
function checkTokenBudget(tracker, budget, globalTurnTokens): TokenBudgetDecision {
  const isDiminishing = continuationCount >= 3 &&
    deltaSinceLastCheck < 500  // 边际递减阈值
  
  if (!isDiminishing && turnTokens < budget * 0.9) {
    return { action: 'continue', nudgeMessage }
  }
  return { action: 'stop' }
}
```

---

<a name="chapter-27"></a>
# Chapter 27 — 可观测性与遥测

## 为什么这一层存在

生产环境的 Agent 需要可观测性来诊断问题、优化性能和理解用户行为。

## 核心机制

**Analytics 事件**（src/services/analytics/index.ts）：

```typescript
// 同步（不阻塞）
export function logEvent(eventName: string, metadata: LogEventMetadata): void
// 异步（等待发送）
export function logEventAsync(eventName: string, metadata: LogEventMetadata): Promise<void>

// 元数据类型：禁止 string！防止 PII 泄露
type LogEventMetadata = Record<string, number | boolean | undefined>
```

**多 Sink 路由**：Datadog（生产指标）、BigQuery（内部分析）

**OpenTelemetry**：分布式 Trace + Metrics + Logs，通过 OTLP 导出

**启动 Profiler**：
```
T=0ms    main_tsx_entry
T=~100ms imports_loaded
T=~300ms cli_after_main_import
T=~500ms cli_after_main_complete
```

---

<a name="appendix-a"></a>
# 附录 A — 端到端数据流追踪

## 一次完整请求的生命周期

```
用户在 REPL 输入 "fix the bug in auth.ts"
    │
    ▼
src/screens/REPL.tsx — React 组件捕获输入
    │
    ▼
src/QueryEngine.ts::submitMessage("fix the bug in auth.ts")
    │ 追加用户消息到 mutableMessages
    │ 重建 ToolUseContext
    ▼
src/query.ts::query(params) — 进入 Agent Loop
    │
    ├── Phase 2: 压缩管线
    │   L0: applyToolResultBudget() — 无超大输出
    │   L1: snipCompact() — 历史较短，不触发
    │   L2: microcompact() — 清除最旧的 tool_result
    │
    ├── Phase 3: API 流式调用
    │   → POST api.anthropic.com/v1/messages (streaming)
    │   ← assistant: "Let me read auth.ts first"
    │   ← tool_use: { name: "Read", input: { file_path: "src/auth.ts" } }
    │   
    │   StreamingToolExecutor.addTool() — 边收边执行
    │   → FileReadTool.call("src/auth.ts")
    │   ← 文件内容（1,200 行）
    │
    ├── Phase 7: needsFollowUp = true
    │   state.transition = { reason: 'next_turn' }
    │   continue → 第二轮
    │
    ├── Phase 3 (第二轮):
    │   → 发送含 tool_result 的消息
    │   ← assistant: "Found the bug on line 42..."
    │   ← tool_use: { name: "Edit", input: { file_path: "src/auth.ts", ... } }
    │   
    │   → FileEditTool.call(...)
    │   ← 编辑成功
    │
    ├── Phase 7: needsFollowUp = true → 第三轮
    │
    └── Phase 3 (第三轮):
        ← assistant: "Fixed. The issue was..."
        ← 无 tool_use
        
        Phase 7: needsFollowUp = false
        return { reason: 'completed' }
    │
    ▼
src/QueryEngine.ts — 累计 usage，持久化 transcript
    │
    ▼
React 组件 re-render → Ink DOM → Yoga → Frame → Diff → ANSI → stdout
```

---

<a name="appendix-b"></a>
# 附录 B — 关键文件速查表

## 核心执行链路

| 文件 | 行数 | 职责 |
|------|------|------|
| src/bootstrap-entry.ts | 6 | 最小入口 |
| src/bootstrapMacro.ts | 30 | MACRO 全局注入 |
| src/entrypoints/cli.tsx | 302 | 快速路径分发器 |
| src/main.tsx | 4,690 | 主 REPL 循环 |
| src/query.ts | 1,888 | Agent Loop 核心 |
| src/QueryEngine.ts | ~1,295 | 多轮会话管理 |
| src/Tool.ts | 792 | 工具框架 |
| src/tools.ts | ~350 | 工具注册 |
| src/commands.ts | ~410 | 命令注册 |
| src/setup.ts | ~478 | 会话设置 |

## 重要服务

| 文件 | 行数 | 职责 |
|------|------|------|
| src/services/mcp/client.ts | 2,600+ | MCP 客户端 |
| src/services/tools/StreamingToolExecutor.ts | 530 | 并发工具执行 |
| src/services/compact/autoCompact.ts | 352 | 自动压缩 |
| src/services/compact/microCompact.ts | 531 | 时间衰减压缩 |
| src/services/api/promptCacheBreakDetection.ts | 728 | Cache 断裂检测 |
| src/utils/permissions/permissions.ts | 1,487 | 权限系统 |
| src/utils/hooks.ts | 2,678+ | Hook 执行 |
| src/skills/loadSkillsDir.ts | 500+ | 技能加载 |
| src/bridge/bridgeMain.ts | 2,999 | Bridge 远程控制 |

## UI 层

| 文件 | 大小 | 职责 |
|------|------|------|
| src/ink/dom.ts | 15,610B | 自研 DOM 层 |
| src/ink/layout/yoga.ts | 7,708B | Yoga 布局绑定 |
| src/state/AppStateStore.ts | 22,416B | 全局状态 |
| src/state/AppState.tsx | 23,679B | React 状态 Provider |

---

<a name="appendix-c"></a>
# 附录 C — 设计决策总表

| 领域 | 决策 | 选择 | 关键理由 |
|------|------|------|---------|
| 架构 | Agent Loop 模式 | AsyncGenerator + while(true) | 流式输出 + 无栈溢出 |
| 架构 | 状态更新 | 不可变替换 | 原子性保证 |
| 性能 | 工具执行 | 边收边执行 | 重叠 LLM 生成与工具执行 |
| 性能 | 启动 | 并行预取 + 延迟加载 | 首交互 <500ms |
| 成本 | 上下文管理 | 五级递进压缩 | 渐进降级，最小化 LLM 调用 |
| 成本 | Cache | 全系统 KV-Cache 感知 | 90% 费用降低 |
| 安全 | 权限 | DeepImmutable + ML 分类器 | 防篡改 + 自动化 |
| 安全 | Hook | 信任门控 | 防止 RCE |
| 扩展 | 工具 | MCP 协议 | 无需改代码即可扩展 |
| 扩展 | 技能 | Markdown 定义 | 零代码扩展 |
| 协作 | 多 Agent | Mailbox + 自组织 | 异步 + 去中心化 |
| 隔离 | 并行 Agent | Git Worktree | 无冲突并行 |
| 健壮性 | 错误恢复 | 三级降级 + 熔断器 | 自动恢复 + 防级联 |
| UI | 渲染 | 自研 Ink + Yoga TS | 精确控制 + 无原生依赖 |

---

<a name="appendix-d"></a>
# 附录 D — 术语表

| 术语 | 定义 |
|------|------|
| **Harness** | 给 LLM 提供工具、知识、权限边界的执行环境（不是 Agent 本身） |
| **Agent Loop** | while(true) 的 AsyncGenerator 查询循环 |
| **Turn** | 一次 LLM API 调用的完整周期 |
| **StreamingToolExecutor** | 边接收 LLM 响应边执行工具的并发执行器 |
| **Tool Output Budget** | L0 压缩：单工具/单消息的输出字符上限 |
| **MicroCompact** | L2 压缩：基于时间衰减的工具结果压缩 |
| **Context Collapse** | L3 压缩：85% 窗口时触发的折叠式摘要 |
| **AutoCompact** | L4 压缩：90% 窗口时触发的六阶段全量摘要 |
| **KV-Cache** | Anthropic API 的 Prompt 缓存机制 |
| **Cache Prefix** | API 请求中被缓存的前缀部分 |
| **cache_control** | 标记缓存分界点的 API 字段 |
| **CacheSafeParams** | Fork Agent 用于共享父请求 Cache 的参数集 |
| **Withheld Error** | 被暂扣的错误消息（等待恢复后再决定是否 yield） |
| **Transition** | 状态机的轮次转移原因 |
| **Mailbox** | Agent 间异步消息队列 |
| **DreamTask** | 后台记忆整合 Agent 任务 |
| **Worktree** | Git 工作树，为并行 Agent 提供独立工作目录 |
| **Bridge** | 远程客户端控制本地 Claude Code 的桥接协议 |
| **Shim** | 原生模块的 JavaScript/TypeScript 垫片实现 |
| **Feature Gate** | 编译期（feature()）或运行时（GrowthBook）功能开关 |
| **PermissionMode** | 权限操作模式（default/auto/bypass/plan 等） |
| **ToolUseContext** | 工具执行的完整运行时上下文对象 |
| **MCP** | Model Context Protocol — 外部工具服务器连接协议 |
| **Skill** | Markdown 定义的可复用 Prompt 指令 |
| **Provider** | LLM 服务提供方（Anthropic/Bedrock/Vertex/GitHub 等） |
| **Coordinator** | 管理多个 Worker Agent 的编排者 |
| **InProcessTeammate** | 同一进程内通过 AsyncLocalStorage 隔离的队友 Agent |

---

*文档基于 `@anthropic-ai/claude-code 999.0.0-restored` 还原源码树全量分析生成。*

*覆盖范围：src/ 下全部 39 个子目录、22 个根级文件、shims/ 下 11 个原生模块垫片。*
