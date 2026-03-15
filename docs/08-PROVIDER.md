# OpenCode Provider 系统

## 概述

Provider 系统负责管理与各种 LLM 提供商的连接，包括 Anthropic、OpenAI、Google、Azure 等。系统使用 Vercel AI SDK 作为抽象层，提供了统一的接口。

## Provider 架构

**源码位置：** `packages/opencode/src/provider/`

```
provider/
├── provider.ts      # 核心 Provider 管理
├── schema.ts        # Provider/Model 类型定义
├── transform.ts     # 参数转换
├── models.ts       # 模型定义
├── error.ts        # 错误类型
├── auth.ts         # 认证管理
├── auth-service.ts # 认证服务
└── sdk/
    └── copilot/    # GitHub Copilot SDK
```

## Provider 定义

**源码：** `packages/opencode/src/provider/schema.ts`

```typescript
// Provider ID
export const ProviderID = z.enum([
  "openai",
  "anthropic",
  "google",
  "azure",
  "openrouter",
  "groq",
  "mistral",
  "xai",
  "cohere",
  "amazon-bedrock",
  "deepinfra",
  "cerebras",
  "gateway",
  "togetherai",
  "perplexity",
  "vercel",
  "gitlab",
  "github-copilot",
  "opencode",
])

// Model ID
export const ModelID = z.string()
```

## Provider 配置

**源码：** `packages/opencode/src/config/config.ts`

```typescript
// Provider 配置
const Provider = z.object({
  apiKey: z.string().optional(),
  baseURL: z.string().optional(),
  headers: z.record(z.string(), z.string()).optional(),
  // 特定于某些 Provider 的选项
  options: z.record(z.string(), z.any()).optional(),
})

// 完整配置
const Config = z.object({
  provider: z.record(z.string(), Provider).optional(),

  // 或使用简写
  ANTHROPIC_API_KEY: z.string().optional(),
  OPENAI_API_KEY: z.string().optional(),
})
```

### YAML 配置示例

```yaml
# 方式 1: 使用环境变量
ANTHROPIC_API_KEY: "sk-ant-..."

# 方式 2: 配置文件
provider:
  anthropic:
    apiKey: "${ANTHROPIC_API_KEY}"

  openai:
    apiKey: "${OPENAI_API_KEY}"
    baseURL: "https://api.openai.com/v1"

  # 自定义 Provider
  custom:
    baseURL: "https://custom-endpoint.com/v1"
    apiKey: "${CUSTOM_API_KEY}"

  # Azure
  azure:
    apiKey: "${AZURE_API_KEY}"
    baseURL: "https://your-resource.openai.azure.com"
    options:
      apiVersion: "2024-02-01"
```

## Provider 管理

**源码：** `packages/opencode/src/provider/provider.ts`

### 获取 Provider

```typescript
export namespace Provider {
  // 获取 Provider 实例
  async function getProvider(providerID: ProviderID) {
    // 检查缓存
    if (cache[providerID]) return cache[providerID]

    // 创建 Provider
    const provider = await createProvider(providerID)
    cache[providerID] = provider

    return provider
  }

  // 获取模型
  async function getModel(providerID: ProviderID, modelID: ModelID) {
    const provider = await getProvider(providerID)

    return {
      id: modelID,
      providerID,
      provider,
      // 其他属性
    }
  }

  // 获取语言模型 (AI SDK 格式)
  async function getLanguage(model: Model) {
    const provider = await getProvider(model.providerID)
    return provider.languageModel(model.id)
  }
}
```

### 创建 Provider

```typescript
// 内置 Provider 工厂
const BUNDLED_PROVIDERS = {
  "@ai-sdk/anthropic": createAnthropic,
  "@ai-sdk/openai": createOpenAI,
  "@ai-sdk/google": createGoogleGenerativeAI,
  "@ai-sdk/azure": createAzure,
  "@openrouter/ai-sdk-provider": createOpenRouter,
  // ... 更多
}

async function createProvider(providerID: ProviderID, config: ProviderConfig) {
  // 映射 Provider ID 到 SDK
  const sdk = BUNDLED_PROVIDERS[sdkMapping[providerID]]

  // 创建实例
  return sdk({
    apiKey: config.apiKey,
    baseURL: config.baseURL,
    headers: config.headers,
  })
}
```

## 模型管理

### 默认模型

```typescript
export async function defaultModel() {
  const config = await Config.get()

  // 1. 检查配置的默认模型
  if (config.default_model) {
    return Provider.parseModel(config.default_model)
  }

  // 2. 默认使用 Claude
  return {
    providerID: "anthropic",
    modelID: "claude-sonnet-4-20250514",
  }
}
```

### 模型解析

```typescript
export function parseModel(input: string | ModelConfig) {
  if (typeof input === "string") {
    // 解析 "provider/model" 格式
    const [providerID, modelID] = input.split("/")
    return { providerID, modelID }
  }

  return input
}
```

## 参数转换

**源码：** `packages/opencode/src/provider/transform.ts`

```typescript
export namespace ProviderTransform {
  // 转换温度
  export function temperature(model: Model) {
    // 不同模型有不同的默认值
    switch (model.providerID) {
      case "anthropic":
        return 1.0
      case "openai":
        return 0.7
      default:
        return 0.7
    }
  }

  // 转换 Top-P
  export function topP(model: Model) {
    switch (model.providerID) {
      case "anthropic":
        return undefined // Anthropic 不支持 topP
      default:
        return 0.9
    }
  }

  // 转换 Top-K
  export function topK(model: Model) {
    switch (model.providerID) {
      case "anthropic":
        return 40
      default:
        return undefined
    }
  }

  // 最大输出 Token
  export function maxOutputTokens(model: Model) {
    const limits = {
      "claude-opus-4": 200000,
      "claude-sonnet-4": 200000,
      "gpt-4": 16385,
      // ...
    }

    return limits[model.id] || 4096
  }
}
```

## LLM 调用

**源码：** `packages/opencode/src/session/llm.ts`

### 流式调用

```typescript
export async function stream(input: StreamInput) {
  // 1. 获取语言模型
  const language = await Provider.getLanguage(input.model)

  // 2. 解析工具
  const tools = await resolveTools(input)

  // 3. 构建消息
  const messages = [...system.map((m) => ({ role: "system" as const, content: m })), ...input.messages]

  // 4. 调用 AI SDK
  return streamText({
    model: language,
    messages,
    tools,
    temperature: input.agent.temperature,
    // ... 其他参数
  })
}
```

### 工具定义转换

```typescript
// 将工具转换为 AI SDK 格式
const tools = {
  bash: tool({
    description: "Execute shell commands",
    parameters: jsonSchema({
      type: "object",
      properties: {
        command: { type: "string" },
      },
    }),
    execute: async (args) => {
      const result = await executeBash(args.command)
      return { output: result }
    },
  }),
}
```

## 认证管理

**源码：** `packages/opencode/src/provider/auth.ts`

### API Key 认证

```typescript
export async function getAuth(providerID: ProviderID) {
  // 从配置获取
  const config = await Config.get()

  // 检查环境变量
  const envKey = `${providerID.toUpperCase()}_API_KEY`
  const apiKey = process.env[envKey]

  if (apiKey) {
    return { type: "api-key", apiKey }
  }

  return null
}
```

### OAuth 认证

```typescript
export async function getOAuthToken(providerID: ProviderID) {
  // 从存储获取 token
  const token = await storage.get(`oauth.${providerID}`)

  // 检查过期
  if (token && token.expires_at < Date.now()) {
    // 刷新 token
    const newToken = await refreshToken(token)
    await storage.set(`oauth.${providerID}`, newToken)
    return newToken
  }

  return token
}
```

## 内置 Provider

### 1. Anthropic (Claude)

```yaml
provider:
  anthropic:
    apiKey: "${ANTHROPIC_API_KEY}"

# 或
ANTHROPIC_API_KEY: "sk-ant-..."
```

**特性：**

- 支持 JSON Schema 输出
- 支持工具调用
- 上下文窗口大

### 2. OpenAI (GPT)

```yaml
provider:
  openai:
    apiKey: "${OPENAI_API_KEY}"
    baseURL: "https://api.openai.com/v1" # 可选
```

### 3. Azure OpenAI

```yaml
provider:
  azure:
    apiKey: "${AZURE_API_KEY}"
    baseURL: "https://your-resource.openai.azure.com"
    options:
      apiVersion: "2024-02-01"
```

### 4. OpenRouter

```yaml
provider:
  openrouter:
    apiKey: "${OPENROUTER_API_KEY}"
```

**特点：**

- 聚合多个模型
- 统一的 API 接口
- 支持 models 查询

### 5. Google (Gemini)

```yaml
provider:
  google:
    apiKey: "${GOOGLE_API_KEY}"
```

### 6. GitHub Copilot

```yaml
provider:
  github-copilot:
    apiKey: "${GITHUB_COPILOT_TOKEN}"
```

## 自定义 Provider

### 添加新 Provider

```typescript
// 1. 在 schema.ts 添加 Provider ID
export const ProviderID = z.enum([
  // ... 现有
  "custom-provider",
])

// 2. 在 provider.ts 添加工厂
const BUNDLED_PROVIDERS = {
  // ... 现有
  "@custom/sdk": createCustomProvider,
}

// 3. 实现创建函数
function createCustomProvider(config) {
  return createOpenAICompatible({
    baseURL: config.baseURL,
    apiKey: config.apiKey,
  })
}
```

### 使用自定义端点

```yaml
provider:
  custom:
    baseURL: "https://your-endpoint.com/v1"
    apiKey: "${CUSTOM_API_KEY}"
    headers:
      "X-Custom-Header": "value"
```

## 错误处理

**源码：** `packages/opencode/src/provider/error.ts`

```typescript
export class ProviderError extends Error {
  constructor(
    message: string,
    public provider: ProviderID,
    public statusCode?: number,
  ) {
    super(message)
  }
}

export class RateLimitError extends ProviderError {
  constructor(
    provider: ProviderID,
    public retryAfter?: number,
  ) {
    super("Rate limit exceeded", provider, 429)
  }
}

export class AuthenticationError extends ProviderError {
  constructor(provider: ProviderID) {
    super("Authentication failed", provider, 401)
  }
}
```

## 最佳实践

### 1. 使用环境变量

```yaml
# 避免硬编码
provider:
  anthropic:
    apiKey: "${ANTHROPIC_API_KEY}"
```

### 2. 配置默认值

```yaml
provider:
  anthropic:
    options:
      # Anthropic 特定选项
      maxTokens: 4096
```

### 3. 错误重试

```typescript
async function callWithRetry(fn, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn()
    } catch (error) {
      if (error.statusCode === 429) {
        await sleep(Math.pow(2, i) * 1000)
        continue
      }
      throw error
    }
  }
}
```

## 相关文档

- [项目架构](./02-ARCHITECTURE.md)
- [工具系统](./04-TOOLS.md)
- [MCP 集成](./05-MCP.md)
- [Agent 系统](./03-AGENT.md)
- [源码分析指南](./GUIDE.md)
