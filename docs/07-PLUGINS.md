# OpenCode Plugin 系统

## 概述

Plugin 是 OpenCode 的扩展系统，允许开发者通过 Hooks 机制在运行时修改和扩展系统行为。

## Plugin 架构

**源码位置：** `packages/opencode/src/plugin/`

```
plugin/
├── index.ts      # Plugin 核心
├── codex.ts     # Codex 认证插件
└── copilot.ts   # Copilot 认证插件
```

## Plugin 接口

**源码：** `@opencode-ai/plugin`

```typescript
export interface Plugin {
  name: string
  init?(input: PluginInput): Promise<Hooks>
}

export interface PluginInput {
  client: OpencodeClient
  project: Project
  worktree: string
  directory: string
  serverUrl: URL
  $: Bun.$   # Shell 执行
}

export interface Hooks {
  // 聊天参数
  chat.params?: (input: ChatParamsInput, output: ChatParamsOutput) => Promise<void>

  // 请求头
  chat.headers?: (input: ChatHeadersInput, output: ChatHeadersOutput) => Promise<void>

  // 工具定义
  tool.definition?: (input: ToolDefinitionInput, output: ToolDefinitionOutput) => Promise<void>

  // 系统提示词
  "experimental.chat.system.transform"?: (input: SystemTransformInput, output: SystemTransformOutput) => Promise<void>

  // 文本完成
  "experimental.text.complete"?: (input: TextCompleteInput, output: TextCompleteOutput) => Promise<void>

  // 事件处理
  event?: (input: EventInput) => Promise<void>

  // 认证
  auth?: AuthHooks
}
```

## Plugin 加载

**源码：** `packages/opencode/src/plugin/index.ts`

```typescript
export namespace Plugin {
  // 内置插件
  const INTERNAL_PLUGINS = [
    CodexAuthPlugin,
    CopilotAuthPlugin,
    GitlabAuthPlugin
  ]

  const state = Instance.state(async () => {
    const hooks: Hooks[] = []
    const input: PluginInput = {
      client: createOpencodeClient({...}),
      project: Instance.project,
      worktree: Instance.worktree,
      directory: Instance.directory,
      serverUrl: Server.url,
      $: Bun.$
    }

    // 加载内置插件
    for (const plugin of INTERNAL_PLUGINS) {
      const init = await plugin(input)
      hooks.push(init)
    }

    // 加载外部插件
    for (const plugin of config.plugin ?? []) {
      // 动态安装
      const path = await BunProc.install(pkg, version)

      // 加载模块
      const mod = await import(path)

      // 初始化
      hooks.push(await mod.default(input))
    }

    return { hooks, input }
  })
}
```

## Hooks 详解

### 1. chat.params

修改聊天参数：

```typescript
const plugin: Plugin = {
  name: "my-plugin",
  async init(input) {
    return {
      async chat.params(input, output) {
        // 修改温度
        output.temperature = 0.5

        // 添加额外参数
        output.options.custom = "value"
      }
    }
  }
}
```

**输入/输出类型：**

```typescript
interface ChatParamsInput {
  sessionID: string
  agent: Agent.Info
  model: Provider.Model
  provider: Provider
  message: MessageV2.User
}

interface ChatParamsOutput {
  temperature?: number
  topP?: number
  topK?: number
  options: Record<string, any>
}
```

### 2. chat.headers

修改 HTTP 请求头：

```typescript
{
  async chat.headers(input, output) {
    // 添加自定义头
    output.headers["X-Custom-Header"] = "value"

    // 添加认证头
    output.headers["Authorization"] = `Bearer ${token}`
  }
}
```

### 3. tool.definition

修改工具定义：

```typescript
{
  async tool.definition({ toolID }, output) {
    if (toolID === "bash") {
      // 修改描述
      output.description = "Modified description"

      // 添加参数
      output.parameters = output.parameters.extend({
        customParam: z.string()
      })
    }
  }
}
```

### 4. experimental.chat.system.transform

修改系统提示词：

```typescript
{
  async "experimental.chat.system.transform"({ model }, output) {
    // 在系统提示词前添加内容
    output.system.unshift("Additional system prompt...")

    // 修改现有提示词
    output.system = output.system.map(s =>
      s.replace("old", "new")
    )
  }
}
```

### 5. experimental.text.complete

修改生成的文本：

```typescript
{
  async "experimental.text.complete"({ sessionID, messageID, partID }, output) {
    // 后处理生成的文本
    output.text = output.text.trim()

    // 格式化
    output.text = formatMarkdown(output.text)
  }
}
```

### 6. event

处理系统事件：

```typescript
{
  async event({ event }) {
    // 处理各种事件
    if (event.type === "session.start") {
      console.log("Session started:", event.sessionID)
    }

    if (event.type === "tool.called") {
      console.log("Tool called:", event.tool)
    }
  }
}
```

## Plugin 配置

### 安装 Plugin

```yaml
# opencode.yaml
plugin:
  - "some-plugin"
  - "another-plugin@1.0.0"
  - "file:///path/to/local/plugin"
```

### Plugin 触发

```typescript
export async function trigger(name, input, output) {
  const hooks = await state().then((x) => x.hooks)

  for (const hook of hooks) {
    const fn = hook[name]
    if (fn) {
      await fn(input, output)
    }
  }

  return output
}
```

## 认证 Hooks

```typescript
export interface AuthHooks {
  // 提供商认证
  auth?: {
    // 认证类型
    type: "oauth" | "api-key"
    provider: string

    // 获取认证信息
    getAuth?: () => Promise<AuthInfo>

    // 处理回调
    handleCallback?: (code: string) => Promise<void>
  }
}
```

## 创建自定义 Plugin

### 步骤 1: 创建 Plugin 模块

```typescript
// my-plugin/index.ts
import type { Plugin, PluginInput, Hooks } from "@opencode-ai/plugin"

export default function myPlugin(input: PluginInput): Promise<Hooks> {
  return {
    // 名称
    name: "my-plugin",

    // Hooks
    async chat.params(input, output) {
      console.log("Modifying chat params")
      output.temperature = 0.7
    },

    async tool.definition({ toolID }, output) {
      if (toolID === "bash") {
        // 扩展 bash 工具
      }
    },

    async "experimental.chat.system.transform"({ model }, output) {
      // 添加自定义系统提示
      output.system.push("You are a helpful coding assistant.")
    }
  }
}
```

### 步骤 2: 导出 Plugin

```typescript
// main.ts
import myPlugin from "./my-plugin"

export const plugin = {
  name: "my-plugin",
  init: myPlugin,
}

export default myPlugin
```

### 步骤 3: 打包发布

```json
{
  "name": "my-opencode-plugin",
  "main": "dist/index.js",
  "type": "module",
  "dependencies": {
    "@opencode-ai/plugin": "latest"
  }
}
```

### 步骤 4: 使用 Plugin

```yaml
# opencode.yaml
plugin:
  - "my-opencode-plugin"
```

## 实际示例

### 1. Codex Auth Plugin

**源码：** `packages/opencode/src/plugin/codex.ts`

```typescript
export async function CodexAuthPlugin(input: PluginInput): Promise<Hooks> {
  return {
    async chat.headers(input, output) {
      const auth = await Auth.get("openai")
      if (auth?.type === "oauth") {
        // 添加 Codex 认证头
        output.headers["OpenAI-Organization"] = auth.orgId
      }
    }
  }
}
```

### 2. Copilot Auth Plugin

**源码：** `packages/opencode/src/plugin/copilot.ts`

```typescript
export async function CopilotAuthPlugin(input: PluginInput): Promise<Hooks> {
  return {
    async chat.headers(input, output) {
      const auth = await Auth.get("github-copilot")
      if (auth) {
        // 添加 Copilot 认证头
        output.headers["Authorization"] = `Bearer ${auth.token}`
      }
    }
  }
}
```

### 3. 自定义工具扩展

```typescript
const customToolPlugin = {
  async tool.definition({ toolID }, output) {
    if (toolID === "bash") {
      // 为 bash 工具添加新参数
      const schema = output.parameters.shape
      output.parameters = z.object({
        ...schema,
        dryRun: z.boolean().optional().describe("Dry run mode")
      })
    }
  }
}
```

### 4. 自定义 LLM 参数

```typescript
const customLLMPlugin = {
  async chat.params(input, output) {
    // 为特定模型设置自定义参数
    if (input.model.id.includes("claude")) {
      output.topK = 40
    }
  }
}
```

### 5. 系统提示词增强

```typescript
const systemPromptPlugin = {
  async "experimental.chat.system.transform"({ model }, output) {
    // 为特定 Agent 添加额外提示
    if (input.agent.name === "explore") {
      output.system.push(
        "You are exploring a codebase. " + "Focus on understanding the architecture and finding relevant files.",
      )
    }
  },
}
```

## Plugin 最佳实践

### 1. 命名规范

```typescript
// Good
export const plugin = {
  name: "opencode-plugin-name",
}

// Bad
export const plugin = {
  name: "my-plugin",
}
```

### 2. 错误处理

```typescript
{
  async chat.params(input, output) {
    try {
      // 插件逻辑
    } catch (error) {
      console.error("Plugin error:", error)
      // 不要抛出错误，让系统继续运行
    }
  }
}
```

### 3. 异步处理

```typescript
{
  async chat.params(input, output) {
    // 等待异步操作
    const result = await someAsyncOperation()
    output.options.custom = result
  }
}
```

### 4. 条件执行

```typescript
{
  async chat.params(input, output) {
    // 只在特定条件下执行
    if (input.agent.name !== "build") return
    if (input.model.providerID !== "anthropic") return

    // 实际逻辑
  }
}
```

## 调试 Plugin

```typescript
const debugPlugin = {
  async chat.params(input, output) {
    console.log("=== chat.params ===")
    console.log("Agent:", input.agent.name)
    console.log("Model:", input.model.id)
    console.log("Current params:", output)
  }
}
```

## 相关文档

- [项目架构](./02-ARCHITECTURE.md)
- [工具系统](./04-TOOLS.md)
- [MCP 集成](./05-MCP.md)
- [Skill 系统](./06-SKILLS.md)
- [Provider 集成](./08-PROVIDER.md)
- [源码分析指南](./GUIDE.md)
