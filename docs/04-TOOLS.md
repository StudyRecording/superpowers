# OpenCode 工具系统

## 概述

工具 (Tool) 是 Agent 与外部世界交互的桥梁。每个工具提供特定的能力，如执行命令、读写文件、搜索代码等。

## 工具架构

**源码位置：** `packages/opencode/src/tool/`

```
tool/
├── tool.ts         # 工具接口定义
├── registry.ts     # 工具注册中心
├── bash.ts         # Shell 命令工具
├── read.ts         # 读取文件
├── write.ts        # 写入文件
├── edit.ts         # 编辑文件
├── glob.ts         # 文件搜索
├── grep.ts         # 代码搜索
├── task.ts         # 启动子 Agent
├── skill.ts        # 加载 Skill
├── webfetch.ts     # 网页抓取
├── websearch.ts    # 网络搜索
├── codesearch.ts   # 代码搜索
├── todo.ts         # 任务管理
├── question.ts    # 询问用户
├── batch.ts        # 批量执行
├── lsp.ts          # LSP 工具
└── ...
```

## 工具定义

**源码：** `packages/opencode/src/tool/tool.ts`

### 接口定义

```typescript
export namespace Tool {
  // 初始化上下文
  interface InitContext {
    agent?: Agent.Info
  }

  // 工具信息
  interface Info<Parameters extends z.ZodType, M extends Metadata> {
    id: string
    init: (ctx?: InitContext) => Promise<{
      description: string // 工具描述
      parameters: Parameters // 参数 schema
      execute( // 执行函数
        args: z.infer<Parameters>,
        ctx: Context,
      ): Promise<{
        title: string
        metadata: M
        output: string
        attachments?: FilePart[]
      }>
    }>
  }

  // 执行上下文
  type Context<M extends Metadata = Metadata> = {
    sessionID: SessionID
    messageID: MessageID
    agent: string
    abort: AbortSignal
    callID?: string
    messages: MessageV2.WithParts[]
    metadata(input: { title?: string; metadata?: M }): void
    ask(input: PermissionRequest): Promise<void>
  }
}
```

### 定义工具

使用 `Tool.define()` 创建新工具：

```typescript
import { Tool } from "./tool"
import z from "zod"

export const MyTool = Tool.define("my_tool", async (ctx) => {
  return {
    description: "This is my custom tool",
    parameters: z.object({
      input: z.string().describe("Input parameter"),
      count: z.number().optional().describe("Optional count"),
    }),
    async execute(params, ctx) {
      // 工具逻辑
      return {
        title: "Tool Result",
        output: `Processed: ${params.input}`,
        metadata: {},
      }
    },
  }
})
```

### Tool.define 内部机制

```typescript
export function define(id, init) {
  return {
    id,
    init: async (initCtx) => {
      const toolInfo = await init(initCtx)

      // 自动参数验证
      toolInfo.execute = async (args, ctx) => {
        try {
          toolInfo.parameters.parse(args) // 验证参数
        } catch (error) {
          throw new Error(`Invalid arguments: ${error}`)
        }

        const result = await toolInfo.execute(args, ctx)

        // 自动截断输出
        const truncated = await Truncate.output(result.output, {}, initCtx?.agent)
        return {
          ...result,
          output: truncated.content,
          metadata: {
            ...result.metadata,
            truncated: truncated.truncated,
          },
        }
      }

      return toolInfo
    },
  }
}
```

## 工具注册

**源码：** `packages/opencode/src/tool/registry.ts`

### 注册流程

```typescript
export namespace ToolRegistry {
  const state = Instance.state(async () => {
    // 1. 扫描自定义工具目录
    const matches = await Glob.scanSync("{tool,tools}/*.{js,ts}", ...)

    // 2. 加载插件工具
    const plugins = await Plugin.list()

    return { custom: [...] }
  })

  // 获取所有内置工具
  async function all() {
    return [
      BashTool,
      ReadTool,
      WriteTool,
      EditTool,
      GlobTool,
      GrepTool,
      TaskTool,
      SkillTool,
      // ... 更多工具
    ]
  }

  // 获取工具 (带权限过滤)
  async function tools(model, agent) {
    const allTools = await all()

    return Promise.all(
      allTools.map(async (t) => {
        const tool = await t.init({ agent })
        return {
          id: t.id,
          ...tool
        }
      })
    )
  }
}
```

### 权限过滤

```typescript
async function resolveTools(input) {
  const disabled = PermissionNext.disabled(Object.keys(input.tools), input.agent.permission)

  for (const tool of Object.keys(input.tools)) {
    if (disabled.has(tool)) {
      delete input.tools[tool]
    }
  }
  return input.tools
}
```

## 内置工具详解

### 1. BashTool (执行命令)

**源码：** `packages/opencode/src/tool/bash.ts`

```typescript
export const BashTool = Tool.define("bash", async () => {
  return {
    description: "Execute shell commands...",
    parameters: z.object({
      command: z.string(),
      timeout: z.number().optional(),
      workdir: z.string().optional(),
      description: z.string(),
    }),
    async execute(params, ctx) {
      // 使用 tree-sitter 解析命令
      const tree = await parser.parse(params.command)

      // 提取目录和文件
      const directories = extractDirectories(tree)
      const files = extractFiles(tree)

      // 权限检查
      await checkPermissions(ctx, directories, files)

      // 执行命令
      const result = await Shell.execute(params.command, {
        cwd: params.workdir,
        timeout: params.timeout,
      })

      return {
        title: params.description,
        output: result.stdout + result.stderr,
        metadata: { exitCode: result.exitCode },
      }
    },
  }
})
```

**特点：**

- 使用 tree-sitter 解析命令
- 自动提取操作的目录和文件
- 权限检查
- 输出截断

### 2. ReadTool (读取文件)

```typescript
export const ReadTool = Tool.define("read", async () => {
  return {
    description: "Read files from the filesystem",
    parameters: z.object({
      path: z.string(),
      offset: z.number().optional(),
      limit: z.number().optional(),
    }),
    async execute(params, ctx) {
      const content = await Filesystem.read(params.path)
      return {
        title: params.path,
        output: content,
        metadata: { size: content.length },
      }
    },
  }
})
```

### 3. EditTool (编辑文件)

```typescript
export const EditTool = Tool.define("edit", async () => {
  return {
    description: "Make atomic, reversible edits...",
    parameters: z.object({
      path: z.string(),
      oldString: z.string(),
      newString: z.string(),
    }),
    async execute(params, ctx) {
      // 智能编辑: 精确替换
      // 支持多行编辑
      // 保留缩进
    },
  }
})
```

### 4. GlobTool (文件搜索)

```typescript
export const GlobTool = Tool.define("glob", async () => {
  return {
    description: "Find files by patterns",
    parameters: z.object({
      pattern: z.string(),
      path: z.string().optional(),
    }),
    async execute(params, ctx) {
      const matches = await Glob.scan(params.pattern, {
        cwd: params.path || Instance.directory,
      })
      return {
        title: "Glob results",
        output: matches.join("\n"),
        metadata: { count: matches.length },
      }
    },
  }
})
```

### 5. GrepTool (代码搜索)

```typescript
export const GrepTool = Tool.define("grep", async () => {
  return {
    description: "Search file contents",
    parameters: z.object({
      pattern: z.string(),
      path: z.string().optional(),
      include: z.string().optional(),
      exclude: z.string().optional(),
    }),
    async execute(params, ctx) {
      const results = await Ripgrep.search(params.pattern, {
        path: params.path,
        include: params.include,
        exclude: params.exclude,
      })
      return {
        title: "Grep results",
        output: formatGrep(results),
        metadata: { count: results.length },
      }
    },
  }
})
```

### 6. TaskTool (子 Agent)

```typescript
export const TaskTool = Tool.define("task", async () => {
  return {
    description: "Launch a sub-agent to handle complex tasks",
    parameters: z.object({
      description: z.string(),
      agent: z.enum(["explore", "general", ...]),
      prompt: z.string(),
    }),
    async execute(params, ctx) {
      // 创建子会话
      const subSession = await Session.create({
        agent: params.agent,
        messages: [{ role: "user", content: params.prompt }]
      })

      // 执行子会话
      await subSession.run()

      return {
        title: params.description,
        output: subSession.result,
        metadata: {}
      }
    }
  }
})
```

### 7. SkillTool (技能加载)

**源码：** `packages/opencode/src/tool/skill.ts`

```typescript
export const SkillTool = Tool.define("skill", async (ctx) => {
  const list = await Skill.available(ctx?.agent)

  return {
    description: `Available skills: ${list.map((s) => s.name).join(", ")}`,
    parameters: z.object({
      name: z.string().describe("Skill name"),
    }),
    async execute(params, ctx) {
      const skill = await Skill.get(params.name)

      return {
        title: `Loaded: ${skill.name}`,
        output: `<skill_content>${skill.content}</skill_content>`,
        metadata: { name: skill.name },
      }
    },
  }
})
```

### 8. WebFetchTool (网页抓取)

```typescript
export const WebFetchTool = Tool.define("webfetch", async () => {
  return {
    description: "Fetch content from URLs",
    parameters: z.object({
      url: z.string().url(),
      timeout: z.number().optional(),
    }),
    async execute(params, ctx) {
      const response = await fetch(params.url)
      const content = await response.text()
      return {
        title: params.url,
        output: content,
        metadata: { status: response.status },
      }
    },
  }
})
```

## 工具输出截断

**源码：** `packages/opencode/src/tool/truncation.ts`

工具输出可能很大，系统会自动截断：

```typescript
export namespace Truncate {
  const MAX_LINES = 2000
  const MAX_BYTES = 500_000

  async function output(text, options, agent) {
    // 按行数截断
    const lines = text.split("\n")
    if (lines.length > MAX_LINES) {
      return {
        content: lines.slice(0, MAX_LINES).join("\n"),
        truncated: true,
      }
    }

    // 按字节截断
    if (text.length > MAX_BYTES) {
      return {
        content: text.slice(0, MAX_BYTES),
        truncated: true,
      }
    }

    return { content: text, truncated: false }
  }
}
```

## 自定义工具示例

### 创建自定义工具

```typescript
// 文件: tool/myTool.ts

import { Tool } from "./tool"
import z from "zod"

export const MyTool = Tool.define("my_tool", async () => {
  return {
    description: "A custom tool for...",
    parameters: z.object({
      input: z.string().describe("Input description"),
    }),
    async execute(params, ctx) {
      // 工具逻辑
      const result = doSomething(params.input)

      return {
        title: "Result",
        output: result,
        metadata: {},
      }
    },
  }
})
```

### 注册自定义工具

```typescript
// packages/opencode/src/tool/registry.ts

async function all() {
  return [
    // ... 内置工具
    MyTool, // 添加你的工具
  ]
}
```

### 使用自定义工具目录

在项目根目录创建 `tool/` 或 `tools/` 目录：

```
project/
├── tool/
│   └── myTool.ts
├── src/
└── opencode.yaml
```

## 工具与 MCP 的关系

```
┌─────────────────────┐
│    ToolRegistry     │
├─────────────────────┤
│ + 内置工具          │
│   (bash, read...)  │
├─────────────────────┤
│ + 自定义工具        │
│   (tool/ 目录)     │
├─────────────────────┤
│ + 插件工具          │
│   (Plugin.tools)   │
├─────────────────────┤
│ + MCP 工具          │
│   (MCP.tools())    │
└─────────────────────┘
         ↓
   权限过滤
         ↓
   LLM 可用工具
```

## 相关文档

- [项目架构](./02-ARCHITECTURE.md)
- [Agent 系统](./03-AGENT.md)
- [MCP 集成](./04-MCP.md)
- [Skill 系统](./05-SKILLS.md)
- [源码分析指南](./GUIDE.md)
