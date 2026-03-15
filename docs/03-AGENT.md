# OpenCode Agent 系统

## 概述

Agent 是 OpenCode 的核心概念，代表一个具有特定能力和权限的 AI 助手。每个 Agent 有自己的系统提示词、可用工具和权限配置。

## Agent 定义

**源码位置：** `packages/opencode/src/agent/agent.ts`

```typescript
export const Agent = z.object({
  name: z.string(),
  description: z.string().optional(),
  mode: z.enum(["subagent", "primary", "all"]),
  native: z.boolean().optional(),
  hidden: z.boolean().optional(),
  topP: z.number().optional(),
  temperature: z.number().optional(),
  color: z.string().optional(),
  permission: PermissionNext.Ruleset,
  model: z
    .object({
      modelID: ModelID.zod,
      providerID: ProviderID.zod,
    })
    .optional(),
  variant: z.string().optional(),
  prompt: z.string().optional(),
  options: z.record(z.string(), z.any()),
  steps: z.number().int().positive().optional(),
})
```

## Agent 模式

| 模式       | 说明                                     |
| ---------- | ---------------------------------------- |
| `primary`  | 主 Agent，直接与用户交互                 |
| `subagent` | 子 Agent，由主 Agent 或其他子 Agent 调度 |
| `all`      | 兼有 primary 和 subagent 特性            |

## 内置 Agent

### 1. build (默认主 Agent)

```typescript
{
  name: "build",
  description: "The default agent. Executes tools based on configured permissions.",
  mode: "primary",
  native: true,
  permission: PermissionNext.merge(defaults, user, {
    question: "allow",
    plan_enter: "allow",
  }),
}
```

**特点：**

- 默认使用的 Agent
- 拥有完整的工具权限
- 可执行任何已授权的工具

### 2. plan (计划模式)

```typescript
{
  name: "plan",
  description: "Plan mode. Disallows all edit tools.",
  mode: "primary",
  native: true,
  permission: PermissionNext.merge(defaults, user, {
    question: "allow",
    plan_exit: "allow",
    edit: { "*": "deny" },  // 禁止编辑
  }),
}
```

**特点：**

- 禁止使用编辑工具
- 用于计划和分析任务
- 允许读取和搜索

### 3. explore (探索 Agent)

```typescript
{
  name: "explore",
  description: "Fast agent specialized for exploring codebases.",
  mode: "subagent",
  native: true,
  prompt: PROMPT_EXPLORE,
  permission: PermissionNext.merge(defaults, user, {
    "*": "deny",
    grep: "allow",
    glob: "allow",
    list: "allow",
    bash: "allow",
    webfetch: "allow",
    websearch: "allow",
    codesearch: "allow",
    read: "allow",
  }),
}
```

**特点：**

- 专门用于代码探索
- 禁止编辑操作
- 适合搜索和理解代码

**使用场景：**

- 快速查找文件
- 搜索代码模式
- 回答关于代码库的问题

### 4. general (通用子 Agent)

```typescript
{
  name: "general",
  description: "General-purpose agent for researching and executing multi-step tasks.",
  mode: "subagent",
  native: true,
  permission: PermissionNext.merge(defaults, user, {
    todoread: "deny",
    todowrite: "deny",
  }),
}
```

**特点：**

- 通用任务执行
- 不允许任务管理
- 可并行执行多个任务

### 5. 其他隐藏 Agent

| Agent        | 用途         |
| ------------ | ------------ |
| `compaction` | 上下文压缩   |
| `title`      | 生成会话标题 |
| `summary`    | 生成会话摘要 |

## Agent 配置

### YAML 配置

```yaml
agent:
  build:
    model:
      providerID: anthropic
      modelID: claude-sonnet-4-20250514
    temperature: 0.5

  my-agent:
    description: "Custom agent description"
    mode: subagent
    prompt: |
      You are a specialized assistant for...
    permission:
      bash: allow
      read: allow
      edit: deny
```

### 配置字段说明

| 字段          | 类型   | 说明             |
| ------------- | ------ | ---------------- |
| `name`        | string | Agent 名称       |
| `description` | string | 描述             |
| `mode`        | string | 运行模式         |
| `model`       | object | 指定使用的模型   |
| `prompt`      | string | 自定义系统提示词 |
| `temperature` | number | 采样温度         |
| `topP`        | number | Top-P 采样       |
| `color`       | string | UI 颜色          |
| `permission`  | object | 权限规则         |
| `options`     | object | 额外选项         |
| `steps`       | number | 最大步数         |

## Agent 调用

### 通过 Task 工具调用子 Agent

```typescript
// 使用 Task 工具启动子 Agent
{
  tool: "task",
  args: {
    description: "Explore the codebase",
    agent: "explore",  // 指定 explore agent
    prompt: "Find all API endpoints in the project"
  }
}
```

### 动态选择 Agent

```typescript
// 根据任务类型选择 Agent
const agent = isAnalysisTask ? "explore" : "build"
```

## 权限系统

每个 Agent 都有独立的权限配置：

```typescript
permission: {
  "*": "allow",           // 默认允许
  "bash": "allow",        // 允许执行命令
  "edit": "deny",         // 禁止编辑
  "question": "ask",      // 询问用户
  "*.env": "ask",         // .env 文件询问
}
```

### 权限动作

| 动作    | 说明           |
| ------- | -------------- |
| `allow` | 直接允许       |
| `deny`  | 直接拒绝       |
| `ask`   | 询问用户后决定 |

## Agent 与工具的关系

```
┌─────────────────────────────────────┐
│              Agent                   │
│  ┌─────────────────────────────────┐│
│  │ name: "explore"                 ││
│  │ mode: "subagent"                ││
│  │ permission: { read: "allow",    ││
│  │               edit: "deny" }    ││
│  └─────────────────────────────────┘│
└───────────────┬─────────────────────┘
                │ 决定可用工具
                ↓
┌─────────────────────────────────────┐
│          ToolRegistry               │
│  + MCP.tools()                      │
│  → 过滤: permission.check()         │
│  → 返回授权工具列表                  │
└─────────────────────────────────────┘
```

## 自定义 Agent 示例

### 1. 代码审查 Agent

```yaml
agent:
  review:
    description: "Code review specialist"
    mode: subagent
    prompt: |
      You are a code review expert.
      Analyze code for bugs, security issues, and best practices.
      Provide constructive feedback.
    permission:
      read: allow
      grep: allow
      glob: allow
      webfetch: allow
      bash: allow
      edit: deny
```

### 2. 测试生成 Agent

```yaml
agent:
  test:
    description: "Test generation specialist"
    mode: subagent
    prompt: |
      You are a testing expert.
      Generate comprehensive tests for the given code.
    permission:
      read: allow
      write: allow
      glob: allow
      bash: allow
```

## 系统提示词

Agent 可以通过 `prompt` 字段自定义系统提示词：

```typescript
// 源码中定义
prompt: PROMPT_EXPLORE  // 从文件加载

// YAML 中配置
agent:
  my-agent:
    prompt: |
      You are a {role} assistant.
      Your expertise includes: {expertise}
      Always {behavior}.
```

## 相关文档

- [项目架构](./02-ARCHITECTURE.md)
- [工具系统](./TOOLS.md)
- [权限系统](./PERMISSION.md)
- [源码分析指南](./GUIDE.md)
