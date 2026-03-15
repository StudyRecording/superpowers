# OpenCode 项目架构

## 整体架构

OpenCode 采用分层架构，从上到下依次为：

```
┌─────────────────────────────────────────────────────────────┐
│                    CLI / TUI / Web                          │
│                    (用户交互层)                              │
├─────────────────────────────────────────────────────────────┤
│                      Session                                │
│                    (会话管理层)                              │
├─────────────────────────────────────────────────────────────┤
│   Agent   │   Tool   │   MCP   │  Skill  │  Plugin         │
│   (Agent) │(工具注册)│(协议接入)│(技能系统)│  (扩展系统)     │
├─────────────────────────────────────────────────────────────┤
│                    Provider                                 │
│                  (模型供应商)                                │
├─────────────────────────────────────────────────────────────┤
│                      AI SDK                                 │
│                  (LLM 集成层)                                │
├─────────────────────────────────────────────────────────────┤
│              Hono Server / Database                         │
│              (服务层 / 数据层)                               │
└─────────────────────────────────────────────────────────────┘
```

## 核心模块

### 1. Agent 系统 (`src/agent/`)

**职责：** 定义和管理不同类型的 Agent

**核心文件：**

- `agent/agent.ts` - Agent 定义与配置

**内置 Agent：**
| Agent | 模式 | 用途 |
|-------|------|------|
| `build` | primary | 默认主 Agent，执行工具 |
| `plan` | primary | 计划模式，禁止编辑工具 |
| `explore` | subagent | 探索代码库 |
| `general` | subagent | 通用任务 |
| `compaction` | hidden | 上下文压缩 |
| `title` | hidden | 生成会话标题 |
| `summary` | hidden | 生成会话摘要 |

**Agent 配置结构：**

```typescript
interface AgentInfo {
  name: string // Agent 名称
  description?: string // 描述
  mode: "primary" | "subagent" | "all" // 运行模式
  native?: boolean // 是否内置
  hidden?: boolean // 是否隐藏
  model?: {
    // 指定模型
    providerID: string
    modelID: string
  }
  prompt?: string // 自定义系统提示词
  permission: PermissionRuleset // 权限规则
  options: Record<string, any> // 额外选项
}
```

### 2. Session 会话 (`src/session/`)

**职责：** 管理用户会话、消息流、LLM 调用

**核心文件：**
| 文件 | 作用 |
|------|------|
| `llm.ts` | LLM 流式调用核心 |
| `processor.ts` | 工具调用处理循环 |
| `prompt.ts` | 系统提示词构建 |
| `message-v2.ts` | 消息结构定义 |
| `system.ts` | 系统提示模板 |
| `summary.ts` | 会话摘要生成 |

**处理流程：**

```
用户输入 → MessageV2 → LLM.stream()
         → 事件循环 (text-delta / tool-call / tool-result)
         → Tool.execute()
         → 继续调用 LLM 或结束
```

### 3. Tool 工具系统 (`src/tool/`)

**职责：** 注册和管理工具

**核心文件：**
| 文件 | 作用 |
|------|------|
| `tool.ts` | 工具接口定义 |
| `registry.ts` | 工具注册中心 |

**内置工具：**

- `bash` - 执行 shell 命令
- `read` - 读取文件
- `write` - 写入文件
- `edit` - 编辑文件
- `glob` - 文件搜索
- `grep` - 代码搜索
- `task` - 启动子 Agent
- `skill` - 加载 Skill
- `webfetch` - 网页抓取
- `websearch` - 网络搜索
- `codesearch` - 代码搜索
- `todo` - 任务管理

### 4. MCP 协议 (`src/mcp/`)

**职责：** 接入外部 MCP 服务器

**核心文件：**
| 文件 | 作用 |
|------|------|
| `index.ts` | MCP 客户端实现 |
| `oauth-provider.ts` | OAuth 认证 |
| `auth.ts` | 凭证存储 |

**支持类型：**

- `local` - STDIO 传输 (本地进程)
- `remote` - HTTP/SSE 传输 (远程服务器)

### 5. Skill 系统 (`src/skill/`)

**职责：** 加载和管理 Skill

**核心文件：**
| 文件 | 作用 |
|------|------|
| `skill.ts` | Skill 定义与加载 |
| `discovery.ts` | 远程 Skill 发现 |

**扫描路径：**

- `.claude/skills/`
- `.agents/skills/`
- `{skill,skills}/`
- 配置的额外路径

### 6. Plugin 系统 (`src/plugin/`)

**职责：** 扩展系统功能

**核心文件：**
| 文件 | 作用 |
|------|------|
| `index.ts` | Plugin 加载与 Hooks |

**可用 Hooks：**

- `chat.params` - 修改聊天参数
- `chat.headers` - 修改请求头
- `tool.definition` - 修改工具定义
- `experimental.chat.system.transform` - 修改系统提示
- `event` - 事件处理

### 7. Provider 管理 (`src/provider/`)

**职责：** 管理 LLM 提供商

**核心文件：**
| 文件 | 作用 |
|------|------|
| `provider.ts` | Provider 核心实现 |
| `schema.ts` | Provider/Model 定义 |
| `transform.ts` | 参数转换 |

**内置 Provider：**

- Anthropic (Claude)
- OpenAI (GPT)
- Google (Gemini)
- Azure OpenAI
- OpenRouter
- Groq
- Mistral
- xAI
- Cohere
- Amazon Bedrock
- GitHub Copilot
- 等 20+ 种

### 8. 权限系统 (`src/permission/`)

**职责：** 控制 Agent 和工具的权限

**核心文件：**
| 文件 | 作用 |
|------|------|
| `next.ts` | 新版权限系统 |

**权限动作：**

- `allow` - 允许
- `deny` - 拒绝
- `ask` - 询问用户

### 9. 配置系统 (`src/config/`)

**职责：** 管理应用配置

**核心文件：**
| 文件 | 作用 |
|------|------|
| `config.ts` | 配置定义与加载 |

**配置结构：**

```typescript
interface Config {
  agent: {
    [name: string]: AgentConfig
  }
  mcp: {
    [name: string]: McpConfig
  }
  provider: {
    [name: string]: ProviderConfig
  }
  permission: PermissionConfig
  skills: {
    paths?: string[]
    urls?: string[]
  }
  // ... 更多配置
}
```

### 10. 存储系统 (`src/storage/`)

**职责：** 持久化数据

**核心文件：**
| 文件 | 作用 |
|------|------|
| `db.ts` | 数据库连接 |
| `schema.ts` | 表结构定义 |
| `storage.ts` | 存储抽象 |

## 数据流

### 完整请求流程

```
1. 用户输入 (CLI/TUI/Web)
       ↓
2. Session 创建/恢复
       ↓
3. 构建系统提示词 (SystemPrompt + Agent prompt + Skills)
       ↓
4. 获取可用工具 (ToolRegistry + MCP.tools)
       ↓
5. 调用 LLM.stream()
       ↓
6. 处理流式事件:
   - text-delta → 显示文本
   - tool-call → 执行工具
   - tool-result → 返回结果
       ↓
7. 工具执行完成后，返回 LLM 继续生成
       ↓
8. 循环直到结束或用户中断
```

### 工具调用细节

```
LLM 决定调用工具
       ↓
ToolRegistry 获取工具定义
       ↓
权限检查 (PermissionNext)
       ↓
Tool.execute() 执行
       ↓
结果截断处理 (Truncate)
       ↓
返回结果给 LLM
```

## 状态管理

使用 `Instance.state()` 实现单例状态：

```typescript
const state = Instance.state(
  async () => {
    /* 初始化 */
  },
  async (state) => {
    /* 清理 */
  },
)
```

## 事件系统

使用 `Bus` 进行模块间通信：

```typescript
// 发布
Bus.publish(Event, data)

// 订阅
Bus.subscribe(Event, handler)
```

## 相关文档

- [技术栈](./01-TECH-STACK.md)
- [Agent 系统](./AGENT.md)
- [工具系统](./TOOLS.md)
- [MCP 集成](./MCP.md)
- [Skill 系统](./SKILLS.md)
- [Plugin 系统](./PLUGINS.md)
- [Provider 集成](./PROVIDER.md)
- [源码分析指南](./GUIDE.md)
