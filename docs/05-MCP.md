# OpenCode MCP 集成

## 概述

MCP (Model Context Protocol) 是一个标准化协议，用于将外部工具和资源接入 AI 系统。OpenCode 通过 MCP 可以连接各种外部服务，扩展其能力。

## MCP 架构

**源码位置：** `packages/opencode/src/mcp/`

```
mcp/
├── index.ts           # MCP 客户端核心
├── oauth-provider.ts  # OAuth 认证提供者
├── oauth-callback.ts  # OAuth 回调处理
└── auth.ts           # 认证凭证存储
```

## MCP 配置

**源码：** `packages/opencode/src/config/config.ts`

### 配置结构

```typescript
// 本地 MCP 服务器
const McpLocal = z.object({
  type: z.literal("local"),
  command: z.string().array(), // 命令和参数
  environment: z.record(z.string(), z.string()).optional(),
  enabled: z.boolean().optional(),
  timeout: z.number().optional(),
})

// 远程 MCP 服务器
const McpRemote = z.object({
  type: z.literal("remote"),
  url: z.string(), // 服务器 URL
  enabled: z.boolean().optional(),
  headers: z.record(z.string(), z.string()).optional(),
  oauth: z.union([McpOAuth, z.literal(false)]).optional(),
  timeout: z.number().optional(),
})

// OAuth 配置
const McpOAuth = z.object({
  clientId: z.string().optional(),
  clientSecret: z.string().optional(),
  scope: z.string().optional(),
})
```

### YAML 配置示例

```yaml
# 本地 MCP 服务器
mcp:
  filesystem:
    type: local
    command: ["npx", "-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
    enabled: true
    timeout: 30000

# 远程 MCP 服务器 (无认证)
mcp:
  remote-api:
    type: remote
    url: "https://api.example.com/mcp"
    enabled: true
    timeout: 30000

# 远程 MCP 服务器 (OAuth 认证)
mcp:
  github:
    type: remote
    url: "https://api.github.com/mcp"
    oauth:
      clientId: "your-client-id"
      clientSecret: "your-client-secret"
      scope: "repo user"
    headers:
      "User-Agent": "OpenCode/1.0"

# 禁用 MCP 服务器
mcp:
  some-server:
    enabled: false
```

## MCP 客户端实现

**源码：** `packages/opencode/src/mcp/index.ts`

### 核心类

```typescript
export namespace MCP {
  // MCP 状态
  const state = Instance.state(async () => {
    const clients: Record<string, MCPClient> = {}
    const status: Record<string, Status> = {}

    // 初始化所有配置的 MCP 服务器
    for (const [key, mcp] of Object.entries(config)) {
      const result = await create(key, mcp)
      status[key] = result.status
      if (result.mcpClient) {
        clients[key] = result.mcpClient
      }
    }

    return { status, clients }
  })

  // 连接 MCP 服务器
  async function create(key: string, mcp: Config.Mcp) {
    if (mcp.type === "local") {
      // STDIO 传输
      const transport = new StdioClientTransport({
        command: mcp.command[0],
        args: mcp.command.slice(1),
        env: { ...process.env, ...mcp.environment },
      })

      const client = new Client({ name: "opencode", version: "1.0" })
      await client.connect(transport)

      return { mcpClient: client, status: { status: "connected" } }
    }

    if (mcp.type === "remote") {
      // HTTP/SSE 传输
      const transports = [new StreamableHTTPClientTransport(new URL(mcp.url)), new SSEClientTransport(new URL(mcp.url))]

      // 尝试连接
      for (const transport of transports) {
        try {
          const client = new Client({ name: "opencode", version: "1.0" })
          await client.connect(transport)
          return { mcpClient: client, status: { status: "connected" } }
        } catch (e) {
          continue
        }
      }
    }
  }
}
```

### 工具转换

MCP 工具需要转换为 AI SDK 格式：

```typescript
async function convertMcpTool(mcpTool, client, timeout) {
  // MCP 工具定义
  const inputSchema = mcpTool.inputSchema

  // 转换为 JSON Schema
  const schema: JSONSchema7 = {
    ...inputSchema,
    type: "object",
    properties: inputSchema.properties || {},
    additionalProperties: false,
  }

  // 创建 AI SDK 工具
  return dynamicTool({
    description: mcpTool.description,
    inputSchema: jsonSchema(schema),
    execute: async (args) => {
      return client.callTool({
        name: mcpTool.name,
        arguments: args,
      })
    },
  })
}
```

### 获取所有工具

```typescript
export async function tools() {
  const result: Record<string, Tool> = {}
  const clientsSnapshot = await clients()

  for (const [clientName, client] of Object.entries(clientsSnapshot)) {
    // 获取工具列表
    const toolsResult = await client.listTools()

    // 转换每个工具
    for (const mcpTool of toolsResult.tools) {
      // 名称冲突处理: clientName_toolName
      const id = `${clientName}_${mcpTool.name}`
      result[id] = await convertMcpTool(mcpTool, client)
    }
  }

  return result
}
```

## MCP 认证

### OAuth 流程

**源码：** `packages/opencode/src/mcp/oauth-provider.ts`

```typescript
class McpOAuthProvider implements OAuthClientProvider {
  async authorize() {
    // 1. 发现 OAuth 配置
    const config = await this.discoverOAuthConfig()

    // 2. 构建授权 URL
    const authUrl = new URL(config.authorization_endpoint)
    authUrl.searchParams.set("client_id", this.clientId)
    authUrl.searchParams.set("redirect_uri", this.redirectUri)
    authUrl.searchParams.set("response_type", "code")
    authUrl.searchParams.set("scope", this.scope)
    authUrl.searchParams.set("state", await this.state())

    // 3. 返回授权 URL
    return { authorizationUrl: authUrl.toString() }
  }

  async loadTokenSet() {
    // 从存储加载 token
    return await McpAuth.getTokens(this.mcpName)
  }

  async saveTokenSet(tokenSet) {
    // 保存 token
    await McpAuth.updateTokens(this.mcpName, tokenSet)
  }
}
```

### 认证流程

```typescript
export async function authenticate(mcpName: string) {
  // 1. 启动 OAuth 流程
  const { authorizationUrl } = await startAuth(mcpName)

  // 2. 打开浏览器
  await open(authorizationUrl)

  // 3. 等待回调
  const code = await waitForCallback()

  // 4. 完成认证
  return await finishAuth(mcpName, code)
}
```

## MCP 资源

MCP 不仅提供工具，还提供资源：

```typescript
// 获取资源列表
export async function resources() {
  const result = {}
  const clients = await clients()

  for (const [clientName, client] of Object.entries(clients)) {
    const resources = await client.listResources()

    for (const resource of resources.resources) {
      result[`${clientName}:${resource.name}`] = {
        ...resource,
        client: clientName,
      }
    }
  }

  return result
}

// 读取资源
export async function readResource(clientName, resourceUri) {
  const clients = await clients()
  const client = clients[clientName]

  return await client.readResource({ uri: resourceUri })
}
```

## MCP Prompt

MCP 服务器可以提供预设的 Prompt：

```typescript
// 获取 Prompt 列表
export async function prompts() {
  const result = {}
  const clients = await clients()

  for (const [clientName, client] of Object.entries(clients)) {
    const prompts = await client.listPrompts()

    for (const prompt of prompts.prompts) {
      result[`${clientName}:${prompt.name}`] = {
        ...prompt,
        client: clientName,
      }
    }
  }

  return result
}

// 使用 Prompt
export async function getPrompt(clientName, name, args) {
  const clients = await clients()
  const client = clients[clientName]

  return await client.getPrompt({ name, arguments: args })
}
```

## MCP 状态管理

```typescript
// MCP 状态
export const Status = z.discriminatedUnion("status", [
  z.object({ status: z.literal("connected") }),
  z.object({ status: z.literal("disabled") }),
  z.object({ status: z.literal("failed"), error: z.string() }),
  z.object({ status: z.literal("needs_auth") }),
  z.object({ status: z.literal("needs_client_registration"), error: z.string() }),
])

// 获取所有 MCP 状态
export async function status() {
  const s = await state()
  return s.status
}
```

## API 端点

**源码：** `packages/opencode/src/server/routes/mcp.ts`

| 方法   | 路径                       | 说明            |
| ------ | -------------------------- | --------------- |
| GET    | `/mcp`                     | 获取 MCP 状态   |
| POST   | `/mcp`                     | 添加 MCP 服务器 |
| POST   | `/mcp/:name/connect`       | 连接 MCP 服务器 |
| POST   | `/mcp/:name/disconnect`    | 断开 MCP 服务器 |
| GET    | `/mcp/:name/auth/start`    | 开始 OAuth 认证 |
| GET    | `/mcp/:name/auth/callback` | OAuth 回调      |
| DELETE | `/mcp/:name/auth`          | 移除认证        |

## 工具列表变更通知

MCP 支持动态工具列表：

```typescript
// 注册通知处理器
client.setNotificationHandler(ToolListChangedNotificationSchema, async () => {
  log.info("tools list changed", { server: serverName })
  // 重新加载工具
  Bus.publish(ToolsChanged, { server: serverName })
})
```

## 错误处理

```typescript
// 连接错误类型
if (error instanceof UnauthorizedError) {
  // 需要认证
  status = { status: "needs_auth" }
} else if (error.message.includes("registration")) {
  // 需要客户端注册
  status = { status: "needs_client_registration", error: "..." }
} else {
  // 连接失败
  status = { status: "failed", error: error.message }
}
```

## 常用 MCP 服务器

### 1. 文件系统

```yaml
mcp:
  filesystem:
    type: local
    command: ["npx", "-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
```

### 2. GitHub

```yaml
mcp:
  github:
    type: remote
    url: "https://api.github.com/mcp"
    oauth:
      clientId: "${GITHUB_CLIENT_ID}"
      clientSecret: "${GITHUB_CLIENT_SECRET}"
```

### 3. Puppeteer (浏览器)

```yaml
mcp:
  puppeteer:
    type: local
    command: ["npx", "-y", "@modelcontextprotocol/server-puppeteer"]
```

### 4. PostgreSQL

```yaml
mcp:
  postgres:
    type: local
    command: ["npx", "-y", "@modelcontextprotocol/server-postgres", "postgresql://user:pass@localhost/db"]
```

## 与工具系统的集成

```typescript
// packages/opencode/src/tool/registry.ts

async function all() {
  const tools = [
    // ... 内置工具
  ]

  // 合并 MCP 工具
  const mcpTools = await MCP.tools()
  tools.push(...Object.values(mcpTools))

  return tools
}
```

## 相关文档

- [项目架构](./02-ARCHITECTURE.md)
- [工具系统](./04-TOOLS.md)
- [Skill 系统](./05-SKILLS.md)
- [源码分析指南](./GUIDE.md)
