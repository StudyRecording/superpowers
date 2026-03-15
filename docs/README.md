# OpenCode 源码分析文档

> 帮助开发者快速入门和学习 OpenCode 项目

## 文档导航

### 入门级 (必读)

| 文档                                | 说明                       | 预计时间 |
| ----------------------------------- | -------------------------- | -------- |
| [01-技术栈](./01-TECH-STACK.md)     | 项目使用的所有技术及其作用 | 30 分钟  |
| [02-项目架构](./02-ARCHITECTURE.md) | 整体架构和核心模块         | 30 分钟  |
| [09-源码分析指南](./09-GUIDE.md)    | 源码分析路径和调试技巧     | 45 分钟  |

### 进阶级

| 文档                                | 说明                   | 预计时间 |
| ----------------------------------- | ---------------------- | -------- |
| [03-Agent系统](./03-AGENT.md)       | Agent 定义、配置和权限 | 30 分钟  |
| [04-工具系统](./04-TOOLS.md)        | 工具注册、执行和自定义 | 45 分钟  |
| [05-MCP集成](./05-MCP.md)           | MCP 协议和外部工具接入 | 30 分钟  |
| [06-Skill系统](./06-SKILLS.md)      | 技能系统和工作流       | 30 分钟  |
| [07-Plugin系统](./07-PLUGINS.md)    | 插件扩展机制           | 30 分钟  |
| [08-Provider系统](./08-PROVIDER.md) | LLM 提供商管理         | 30 分钟  |

## 学习路径

### 路径 1: 理解整体架构 (推荐先学)

```
01-技术栈 → 02-项目架构 → 09-源码分析指南
```

### 路径 2: 理解核心功能

```
03-Agent系统 → 04-工具系统 → 05-MCP集成
```

### 路径 3: 理解扩展机制

```
06-Skill系统 → 07-Plugin系统 → 08-Provider系统
```

## 核心概念

### 1. Agent

Agent 是具有特定能力和权限的 AI 助手：

- 内置: `build`, `plan`, `explore`, `general`
- 可自定义: 通过 YAML 配置

### 2. Tool

Tool 是 Agent 与外部世界交互的桥梁：

- 内置: `bash`, `read`, `write`, `edit`, `glob`, `grep` 等
- MCP: 外部 MCP 服务器提供的工具
- 自定义: `tool/` 目录

### 3. MCP

Model Context Protocol - 标准化外部工具接入：

- 本地: STDIO 传输
- 远程: HTTP/SSE 传输
- 认证: OAuth 支持

### 4. Skill

Skill 是包含领域特定指令的技能包：

- 格式: `SKILL.md`
- 扫描: `.claude/`, `.opencode/skills/`
- 使用: 通过 `SkillTool` 加载

### 5. Plugin

Plugin 通过 Hooks 扩展系统行为：

- `chat.params` - 修改聊天参数
- `tool.definition` - 修改工具定义
- `system.transform` - 修改系统提示词

### 6. Provider

Provider 管理 LLM 连接：

- 支持 20+ 种 LLM 提供商
- 统一 AI SDK 接口
- 参数自动转换

## 数据流概览

```
用户输入 → Session → SystemPrompt + Tools
         → LLM.stream() → events
         → tool-call → Tool.execute() → tool-result
         → 继续或结束
```

## 快速开始

### 1. 运行项目

```bash
# 安装依赖
bun install

# 开发模式
bun run dev
```

### 2. 添加自定义 Agent

```yaml
# opencode.yaml
agent:
  my-agent:
    description: "My custom agent"
    mode: subagent
    prompt: |
      You are a specialized assistant for...
    permission:
      read: allow
      bash: allow
```

### 3. 添加 MCP 服务器

```yaml
# opencode.yaml
mcp:
  my-server:
    type: local
    command: ["npx", "-y", "@some/mcp-server"]
```

### 4. 创建 Skill

```yaml
# .opencode/skills/my-skill/SKILL.md
---
name: my-skill
description: Description of skill
---
# My Skill

Instructions...
```

### 5. 添加 Plugin

```yaml
# opencode.yaml
plugin:
  - "some-plugin"
```

## 源码目录

```
packages/opencode/src/
├── agent/         # Agent 系统
├── tool/          # 工具系统
├── mcp/           # MCP 协议
├── skill/        # 技能系统
├── plugin/        # 插件系统
├── provider/      # LLM 提供商
├── session/       # 会话管理
├── config/        # 配置系统
├── permission/   # 权限系统
├── storage/      # 存储系统
└── ...
```

## 相关链接

- [GitHub](https://github.com/anomalyco/opencode)
- [官方文档](https://opencode.ai/docs)
- [AGENTS.md](../packages/opencode/AGENTS.md)

## 贡献指南

1. Fork 项目
2. 创建分支
3. 提交更改
4. 创建 Pull Request
