# OpenCode 源码分析指南

## 概述

本文档提供 OpenCode 项目的源码分析路径，帮助开发者快速理解项目结构和核心逻辑。

## 目录结构

```
opencode/
├── packages/
│   ├── opencode/           # 核心 CLI 应用
│   │   ├── src/
│   │   │   ├── agent/      # Agent 系统
│   │   │   ├── tool/       # 工具系统
│   │   │   ├── mcp/        # MCP 协议
│   │   │   ├── skill/      # Skill 系统
│   │   │   ├── plugin/     # 插件系统
│   │   │   ├── provider/  # LLM Provider
│   │   │   ├── session/    # 会话管理
│   │   │   ├── config/     # 配置系统
│   │   │   ├── permission/ # 权限系统
│   │   │   ├── storage/    # 存储系统
│   │   │   └── ...
│   │   └── AGENTS.md       # 开发规范
│   ├── console/           # Web 控制台
│   ├── desktop/           # 桌面应用
│   └── sdk/              # JavaScript SDK
├── docs/                  # 文档
└── package.json
```

## 核心模块分析路径

### 路径 1: 从请求到响应

**目标：** 理解用户输入如何被处理并生成响应

```
1. 入口点
   packages/opencode/src/cli/cmd/tui.ts
   或 packages/opencode/src/server/routes/session.ts

2. 会话创建
   packages/opencode/src/session/index.ts
   → Session.create()

3. 消息处理
   packages/opencode/src/session/message-v2.ts
   → MessageV2.create()

4. LLM 调用
   packages/opencode/src/session/llm.ts
   → LLM.stream()

5. 工具处理
   packages/opencode/src/session/processor.ts
   → SessionProcessor.create()

6. 工具执行
   packages/opencode/src/tool/tool.ts
   → Tool.define().execute()
```

### 路径 2: Agent 系统

**目标：** 理解 Agent 的定义和管理

```
1. Agent 定义
   packages/opencode/src/agent/agent.ts
   → Agent.Info (schema)
   → Agent.state (内置 Agent)

2. Agent 权限
   packages/opencode/src/permission/next.ts
   → PermissionNext.evaluate()

3. Agent 调用
   packages/opencode/src/tool/task.ts
   → TaskTool (启动子 Agent)
```

### 路径 3: 工具系统

**目标:** 理解工具的注册和执行

```
1. 工具接口
   packages/opencode/src/tool/tool.ts
   → Tool.define()
   → Tool.Info

2. 工具注册
   packages/opencode/src/tool/registry.ts
   → ToolRegistry.state()
   → ToolRegistry.tools()

3. 工具实现示例
   packages/opencode/src/tool/bash.ts
   → BashTool

4. MCP 工具
   packages/opencode/src/mcp/index.ts
   → MCP.tools()
   → convertMcpTool()
```

### 路径 4: MCP 集成

**目标:** 理解外部工具如何接入

```
1. MCP 配置
   packages/opencode/src/config/config.ts
   → Config.McpLocal
   → Config.McpRemote

2. MCP 客户端
   packages/opencode/src/mcp/index.ts
   → MCP.create() (连接)
   → MCP.tools() (获取工具)

3. OAuth 认证
   packages/opencode/src/mcp/oauth-provider.ts
   → McpOAuthProvider

4. API 端点
   packages/opencode/src/server/routes/mcp.ts
   → McpRoutes()
```

### 路径 5: Skill 系统

**目标:** 理解技能系统

```
1. Skill 定义
   packages/opencode/src/skill/skill.ts
   → Skill.Info
   → Skill.state (加载)

2. Skill 扫描
   packages/opencode/src/skill/skill.ts
   → scanExternal()
   → addSkill()

3. Skill 工具
   packages/opencode/src/tool/skill.ts
   → SkillTool
```

### 路径 6: Plugin 系统

**目标:** 理解扩展机制

```
1. Plugin 接口
   packages/opencode/src/plugin/index.ts
   → Plugin 命名空间
   → Hooks 定义

2. Plugin 加载
   packages/opencode/src/plugin/index.ts
   → Plugin.state()
   → Plugin.trigger()

3. Hook 实现
   packages/opencode/src/session/llm.ts
   → Plugin.trigger("chat.params", ...)
```

### 路径 7: Provider 系统

**目标:** 理解 LLM 提供商管理

```
1. Provider 定义
   packages/opencode/src/provider/schema.ts
   → ProviderID
   → ModelID

2. Provider 管理
   packages/opencode/src/provider/provider.ts
   → Provider.getProvider()
   → Provider.getModel()

3. 参数转换
   packages/opencode/src/provider/transform.ts
   → ProviderTransform.temperature()
   → ProviderTransform.maxOutputTokens()
```

## 核心文件详解

### 1. Session (会话管理)

**packages/opencode/src/session/index.ts**

```typescript
export namespace Session {
  // 创建会话
  export async function create(input: CreateInput): Promise<Session>

  // 发送消息
  export async function send(sessionID: SessionID, message: string): Promise<void>

  // 中止
  export async function abort(sessionID: SessionID): Promise<void>
}
```

### 2. LLM (语言模型)

**packages/opencode/src/session/llm.ts**

```typescript
export namespace LLM {
  // 流式调用
  export async function stream(input: StreamInput): StreamOutput

  // 输入结构
  interface StreamInput {
    user: MessageV2.User
    sessionID: string
    model: Provider.Model
    agent: Agent.Info
    system: string[]
    abort: AbortSignal
    messages: ModelMessage[]
    tools: Record<string, Tool>
  }
}
```

### 3. Tool (工具)

**packages/opencode/src/tool/tool.ts**

```typescript
export namespace Tool {
  // 定义工具
  export function define<Parameters, Result>(id: string, init: (ctx?: InitContext) => Promise<ToolInfo>): Info

  // 工具信息
  interface Info {
    id: string
    init: (ctx?: InitContext) => Promise<{
      description: string
      parameters: Parameters
      execute: (args: any, ctx: Context) => Promise<Result>
    }>
  }
}
```

### 4. MCP (Model Context Protocol)

**packages/opencode/src/mcp/index.ts**

```typescript
export namespace MCP {
  // 获取所有工具
  export async function tools(): Promise<Record<string, Tool>>

  // 获取资源
  export async function resources(): Promise<Record<string, Resource>>

  // 获取 Prompt
  export async function prompts(): Promise<Record<string, Prompt>>

  // 认证
  export async function authenticate(name: string): Promise<Status>
}
```

### 5. Skill (技能)

**packages/opencode/src/skill/skill.ts**

```typescript
export namespace Skill {
  // 获取 Skill
  export async function get(name: string): Promise<Info | undefined>

  // 获取所有
  export async function all(): Promise<Info[]>

  // 获取可用 (考虑权限)
  export async function available(agent?: Agent.Info): Promise<Info[]>
}
```

### 6. Plugin (插件)

**packages/opencode/src/plugin/index.ts**

```typescript
export namespace Plugin {
  // 触发 Hook
  export async function trigger<Name extends keyof Hooks, Input, Output>(
    name: Name,
    input: Input,
    output: Output,
  ): Promise<Output>

  // 获取所有 Hooks
  export async function list(): Promise<Hooks[]>
}
```

## 数据流分析

### 完整请求流程

```
┌─────────────────────────────────────────────────────────────┐
│                      CLI / TUI                              │
│                  用户输入: "Hello"                          │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                  Session.create()                          │
│  - 创建会话                                                 │
│  - 初始化消息历史                                           │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│              MessageV2.create()                            │
│  - 构建用户消息                                             │
│  - 附加文件                                                 │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│               SystemPrompt.build()                          │
│  - 拼接系统提示词                                           │
│  - 注入 Agent prompt                                       │
│  - 注入 Skills                                             │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│              ToolRegistry.tools()                          │
│  - 获取内置工具                                            │
│  - 获取 MCP 工具                                            │
│  - 获取 Plugin 工具                                         │
│  - 权限过滤                                                 │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                  LLM.stream()                              │
│  - 选择 Provider                                           │
│  - 转换参数                                                 │
│  - 发起请求                                                 │
└──────────────────────────┬──────────────────────────────────┘
                           │
         ┌─────────────────┴─────────────────┐
         │                                   │
         ▼                                   ▼
┌─────────────────────┐          ┌─────────────────────────┐
│    text-delta       │          │      tool-call          │
│  显示 AI 响应       │          │   LLM 决定调用工具      │
└─────────────────────┘          └───────────┬─────────────┘
                                              │
                                              ▼
                               ┌─────────────────────────────┐
                               │   Tool.execute()            │
                               │   - 参数验证                 │
                               │   - 权限检查                 │
                               │   - 执行逻辑                 │
                               │   - 输出截断                 │
                               └───────────┬─────────────────┘
                                           │
                                           ▼
                               ┌─────────────────────────────┐
                               │   tool-result               │
                               │   返回工具结果               │
                               └───────────┬─────────────────┘
                                           │
                                           └─────────────────────┬
                                                             │
                                                             ▼
                                              ┌─────────────────────────────┐
                                              │   继续 LLM.stream()        │
                                              │   (直到完成或中断)          │
                                              └─────────────────────────────┘
```

## 关键类型定义

### 1. MessageV2

```typescript
export const MessageV2 = z.object({
  id: MessageID,
  sessionID: SessionID,
  role: z.enum(["user", "assistant", "system"]),
  agent: z.string().optional(),
  content: z.string(),
  parts: z.array(Part),
  finish: z.string().optional(),
  error: z.unknown().optional(),
})
```

### 2. Part (消息部分)

```typescript
// 文本部分
const TextPart = z.object({
  type: z.literal("text"),
  text: z.string(),
})

// 工具调用部分
const ToolPart = z.object({
  type: z.literal("tool"),
  tool: z.string(),
  callID: z.string(),
  state: z.object({
    status: z.enum(["pending", "running", "completed", "error"]),
    input: z.any(),
    output: z.string().optional(),
    error: z.string().optional(),
  }),
})
```

### 3. ModelMessage (AI SDK)

```typescript
type ModelMessage =
  | { role: "user"; content: string | ContentPart[] }
  | { role: "assistant"; content: string | ContentPart[]; toolCalls?: ToolCall[] }
  | { role: "tool"; toolCallId: string; content: string }
```

## 状态管理

### Instance.state()

```typescript
// 声明周期状态
const state = Instance.state(
  async () => {
    // 初始化
    const clients = {}
    return { clients }
  },
  async (state) => {
    // 清理
    for (const client of Object.values(state.clients)) {
      await client.close()
    }
  },
)

// 使用
const { clients } = await state()
```

## 事件系统

### Bus.publish()

```typescript
// 定义事件
const MyEvent = BusEvent.define(
  "my.event",
  z.object({
    data: z.string(),
  }),
)

// 发布
Bus.publish(MyEvent, { data: "hello" })

// 订阅
Bus.subscribe(MyEvent, (event) => {
  console.log(event.data)
})
```

## 调试技巧

### 1. 查看日志

```bash
# 启用调试日志
OPENCODE_DEBUG=1 opencode ...
```

### 2. 断点调试

```typescript
// 在关键位置添加 debugger
// packages/opencode/src/session/llm.ts
export async function stream(input) {
  debugger // 添加断点
  // ...
}
```

### 3. 追踪工具调用

```typescript
// 启用工具追踪
export async function execute(params, ctx) {
  console.log("Tool called:", ctx.tool)
  console.log("Arguments:", params)
  // ...
}
```

## 相关文档

- [技术栈](./01-TECH-STACK.md)
- [项目架构](./02-ARCHITECTURE.md)
- [Agent 系统](./03-AGENT.md)
- [工具系统](./04-TOOLS.md)
- [MCP 集成](./05-MCP.md)
- [Skill 系统](./06-SKILLS.md)
- [Plugin 系统](./07-PLUGINS.md)
- [Provider 集成](./08-PROVIDER.md)

## 快速入门建议

1. **先读架构文档** - 了解整体结构
2. **理解数据流** - 理解请求到响应的流程
3. **深入核心模块** - 按路径 1-7 依次学习
4. **实践调试** - 用断点跟踪执行
5. **尝试扩展** - 添加自定义工具/Agent

## 开发规范

请参阅 `packages/opencode/AGENTS.md` 了解：

- 代码风格规范
- TypeScript 使用规范
- Effect 使用规范
- Drizzle 使用规范
