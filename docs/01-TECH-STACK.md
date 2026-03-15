# OpenCode 项目技术栈介绍

## 概述

OpenCode 是一个 AI 驱动的开发工具 (AI-powered development tool)，帮助开发者通过 AI 能力完成代码编写、调试、重构等任务。本文档介绍项目所使用的核心技术及其作用。

## 核心技术

### 1. AI & LLM 集成

| 技术                            | 版本    | 作用                                                                       |
| ------------------------------- | ------- | -------------------------------------------------------------------------- |
| **ai (Vercel AI SDK)**          | 5.0.124 | 核心LLM集成框架，提供 `streamText`、`generateObject` 等API，支持多Provider |
| **@ai-sdk/anthropic**           | latest  | Anthropic Claude 模型支持                                                  |
| **@ai-sdk/openai**              | latest  | OpenAI GPT 模型支持                                                        |
| **@ai-sdk/google**              | latest  | Google Gemini 模型支持                                                     |
| **@ai-sdk/azure**               | latest  | Azure OpenAI 支持                                                          |
| **@openrouter/ai-sdk-provider** | latest  | OpenRouter 多模型聚合                                                      |

**核心功能：**

- 流式文本生成 (`streamText`)
- 结构化对象生成 (`generateObject`)
- 工具调用 (`tool`)
- 多模型支持

### 2. Web 框架

| 技术             | 版本   | 作用                           |
| ---------------- | ------ | ------------------------------ |
| **hono**         | 4.10.7 | 轻量级 Web 框架，用于 API 服务 |
| **hono-openapi** | 1.1.2  | OpenAPI 规范支持               |

### 3. 数据库

| 技术            | 版本       | 作用           |
| --------------- | ---------- | -------------- |
| **drizzle-orm** | 1.0.0-beta | Type-safe ORM  |
| **drizzle-kit** | 1.0.0      | 数据库迁移工具 |

**特点：**

- 使用 snake_case 命名规范
- 支持 SQLite
- 迁移文件位于 `migration/` 目录

### 4. 前端框架

| 技术                | 版本   | 作用             |
| ------------------- | ------ | ---------------- |
| **solid-js**        | 1.9.10 | 前端 UI 框架     |
| **@solidjs/start**  | latest | SolidJS 全栈框架 |
| **@solidjs/router** | 0.15.4 | 路由管理         |
| **@solidjs/meta**   | 0.29.4 | 元数据管理       |

### 5. 样式

| 技术                  | 版本   | 作用      |
| --------------------- | ------ | --------- |
| **tailwindcss**       | 4.1.11 | CSS 框架  |
| **@tailwindcss/vite** | 4.1.11 | Vite 集成 |

### 6. MCP 协议

| 技术                          | 版本   | 作用                  |
| ----------------------------- | ------ | --------------------- |
| **@modelcontextprotocol/sdk** | latest | MCP 客户端/服务端 SDK |

**功能：**

- STDIO 传输 (本地进程)
- HTTP/SSE 传输 (远程服务器)
- OAuth 认证支持
- 工具/资源/Prompt 列表同步

### 7. 函数式编程

| 技术       | 版本       | 作用                                       |
| ---------- | ---------- | ------------------------------------------ |
| **effect** | 4.0.0-beta | 函数式编程库，提供 Effect、Schema、Service |

**使用规范 (见 AGENTS.md)：**

- `Schema.Class` 用于多字段数据类型
- `Schema.brand` 用于单值类型
- `Schema.TaggedErrorClass` 用于类型化错误
- `Effect.gen` 用于组合

### 8. 验证与类型

| 技术    | 版本  | 作用                    |
| ------- | ----- | ----------------------- |
| **zod** | 4.1.8 | TypeScript-first 验证库 |

### 9. 工具库

| 技术             | 版本   | 作用                  |
| ---------------- | ------ | --------------------- |
| **remeda**       | 2.26.0 | 函数式数组/对象工具库 |
| **shiki**        | 3.20.0 | 代码高亮              |
| **marked**       | 17.0.1 | Markdown 解析         |
| **marked-shiki** | 1.2.1  | Shiki 集成            |
| **fuzzysort**    | 3.1.0  | 模糊搜索              |
| **luxon**        | 3.6.1  | 日期时间处理          |
| **diff**         | 8.0.2  | 差异比较              |
| **dompurify**    | 3.3.1  | HTML 净化             |
| **virtua**       | 0.42.3 | 虚拟列表              |
| **solid-list**   | 0.3.0  | 列表组件              |

### 10. 开发工具

| 技术           | 版本    | 作用                       |
| -------------- | ------- | -------------------------- |
| **bun**        | 1.3.10  | JavaScript 运行时/打包工具 |
| **typescript** | 5.8.2   | 类型系统                   |
| **vite**       | 7.1.4   | 构建工具                   |
| **sst**        | 3.18.10 | 部署框架                   |
| **turbo**      | 2.8.13  | 增量构建                   |
| **prettier**   | 3.6.2   | 代码格式化                 |
| **husky**      | 9.1.7   | Git hooks                  |
| **playwright** | 1.51.0  | E2E 测试                   |

### 11. 认证与安全

| 技术                     | 作用            |
| ------------------------ | --------------- |
| **@openauthjs/openauth** | OAuth/OIDC 认证 |
| **google-auth-library**  | Google 认证     |

### 12. 其他

| 技术                 | 作用                          |
| -------------------- | ----------------------------- |
| **web-tree-sitter**  | 代码解析 (用于 Bash 命令解析) |
| **tree-sitter-bash** | Bash 语法解析                 |
| **ulid**             | 唯一 ID 生成                  |
| **semver**           | 版本号处理                    |

## 技术架构图

```
┌─────────────────────────────────────────────────────────────┐
│                      OpenCode CLI                            │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │  Agent   │  │  Tool    │  │   MCP    │  │  Provider  │  │
│  │  System  │  │ Registry │  │  Client  │  │   Manager  │  │
│  └──────────┘  └──────────┘  └──────────┘  └────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    AI SDK (ai)                              │
├──────────┬──────────┬──────────┬──────────┬───────────────┤
│ Anthropic│  OpenAI  │  Google  │  Azure   │  Other...     │
└──────────┴──────────┴──────────┴──────────┴───────────────┘
```

## 包结构

```
packages/
├── opencode/          # 核心 CLI 应用
├── console/          # Web 控制台
├── desktop/          # 桌面应用
├── desktop-electron/ # Electron 桌面客户端
├── web/              # 文档网站
├── sdk/              # JavaScript SDK
├── ui/               # UI 组件库
├── storybook/        # 组件文档
├── function/         # 云函数
├── enterprise/      # 企业版
├── util/             # 工具函数
└── slack/            # Slack 集成
```

## 相关文档

- [项目架构](./ARCHITECTURE.md)
- [Agent 系统](./AGENT.md)
- [工具系统](./TOOLS.md)
- [MCP 集成](./MCP.md)
- [Skill 系统](./SKILLS.md)
- [Plugin 系统](./PLUGINS.md)
- [Provider 集成](./PROVIDER.md)
- [源码分析指南](./GUIDE.md)
