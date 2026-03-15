# OpenCode Skill 系统

## 概述

Skill 是 OpenCode 的技能系统，允许用户定义领域特定的指令和工作流。Skill 本质上是一个包含 `SKILL.md` 文件的目录，其中定义了技能的名称、描述和详细指令。

## Skill 架构

**源码位置：** `packages/opencode/src/skill/`

```
skill/
├── skill.ts        # Skill 定义与加载
├── discovery.ts    # 远程 Skill 发现
└── index.ts        # 导出
```

## Skill 结构

### SKILL.md 格式

```markdown
---
name: tdd
description: Use test-driven development approach, writing tests before implementation code
---

# Test-Driven Development Skill

## When to Use

Use this skill when:

- Implementing new features
- Fixing bugs
- Refactoring code

## Workflow

1. **Write failing test** - Define the expected behavior
2. **Run tests** - Verify test fails
3. **Write implementation** - Make test pass
4. **Refactor** - Improve code while keeping tests passing

## Guidelines

- Use descriptive test names
- Follow AAA pattern (Arrange, Act, Assert)
- One assertion per test when possible
```

### Frontmatter 字段

| 字段          | 类型   | 说明                  |
| ------------- | ------ | --------------------- |
| `name`        | string | Skill 名称 (唯一标识) |
| `description` | string | Skill 描述            |

## Skill 扫描

**源码：** `packages/opencode/src/skill/skill.ts`

### 扫描路径

```typescript
const EXTERNAL_DIRS = [".claude", ".agents"]
const EXTERNAL_SKILL_PATTERN = "skills/**/SKILL.md"
const OPENCODE_SKILL_PATTERN = "{skill,skills}/**/SKILL.md"
const SKILL_PATTERN = "**/SKILL.md"
```

**优先级 (从低到高)：**

1. 全局外部目录: `~/.claude/skills/`
2. 项目外部目录: `./.claude/skills/`
3. OpenCode 目录: `{skill,skills}/`
4. 配置的自定义路径
5. 远程 URL

### 扫描代码

```typescript
export const state = Instance.state(async () => {
  const skills: Record<string, Info> = {}

  // 1. 扫描外部目录 (.claude, .agents)
  for (const dir of EXTERNAL_DIRS) {
    const root = path.join(Global.Path.home, dir)
    if (await Filesystem.isDir(root)) {
      await scanExternal(root, "global")
    }
  }

  // 2. 扫描项目目录
  for await (const root of Filesystem.up({
    targets: EXTERNAL_DIRS,
    start: Instance.directory,
    stop: Instance.worktree
  })) {
    await scanExternal(root, "project")
  }

  // 3. 扫描 .opencode/skill/ 目录
  for (const dir of await Config.directories()) {
    const matches = await Glob.scan(OPENCODE_SKILL_PATTERN, { cwd: dir })
    for (const match of matches) {
      await addSkill(match)
    }
  }

  // 4. 扫描配置的自定义路径
  for (const skillPath of config.skills?.paths ?? []) {
    // 扫描自定义路径
  }

  // 5. 扫描远程 URL
  for (const url of config.skills?.urls ?? []) {
    const list = await Discovery.pull(url)
    // 扫描下载的 skill
  }

  return { skills, dirs: [...] }
})
```

## Skill 定义

```typescript
export const Skill = {
  const Info = z.object({
    name: z.string(),
    description: z.string(),
    location: z.string(),
    content: z.string(),
  })

  // 获取单个 Skill
  async function get(name: string) {
    return state().then(x => x.skills[name])
  }

  // 获取所有 Skill
  async function all() {
    return state().then(x => Object.values(x.skills))
  }

  // 获取可用 Skill (考虑权限)
  async function available(agent?: Agent.Info) {
    const list = await all()
    if (!agent) return list
    return list.filter(skill =>
      PermissionNext.evaluate("skill", skill.name, agent.permission).action !== "deny"
    )
  }
}
```

## Skill 工具

**源码：** `packages/opencode/src/tool/skill.ts`

### SkillTool 定义

```typescript
export const SkillTool = Tool.define("skill", async (ctx) => {
  // 获取可用 Skill 列表
  const list = await Skill.available(ctx?.agent)

  // 构建描述
  const description = [
    "Load a specialized skill that provides domain-specific instructions.",
    "",
    "Available skills:",
    ...list.map((s) => `- ${s.name}: ${s.description}`),
  ].join("\n")

  return {
    description,
    parameters: z.object({
      name: z.string().describe("The name of the skill"),
    }),
    async execute(params, ctx) {
      // 获取 Skill
      const skill = await Skill.get(params.name)

      if (!skill) {
        const available = await Skill.all()
        throw new Error(`Skill not found. Available: ${available.join(", ")}`)
      }

      // 权限检查
      await ctx.ask({
        permission: "skill",
        patterns: [params.name],
      })

      // 获取 Skill 目录中的其他文件
      const files = await globScan(path.dirname(skill.location))

      return {
        title: `Loaded: ${skill.name}`,
        output: [
          `<skill_content name="${skill.name}">`,
          skill.content,
          "",
          "Additional files:",
          files.join("\n"),
          "</skill_content>",
        ].join("\n"),
        metadata: { name: skill.name },
      }
    },
  }
})
```

## Skill 加载流程

```
用户请求: "使用 TDD 方式实现功能"
         ↓
LLM 决定调用 SkillTool
         ↓
SkillTool.execute({ name: "tdd" })
         ↓
Skill.get("tdd")
         ↓
读取 SKILL.md 内容
         ↓
返回格式化的 skill_content
         ↓
Skill 内容注入到 LLM 上下文
         ↓
LLM 使用 Skill 指令继续工作
```

## 远程 Skill

**源码：** `packages/opencode/src/skill/discovery.ts`

### 从 URL 拉取

```typescript
export namespace Discovery {
  async function pull(url: string) {
    // 1. 克隆仓库
    const tempDir = await fs.mkdtemp()
    await $`git clone ${url} ${tempDir}`

    // 2. 返回目录
    return [tempDir]
  }
}
```

### 配置远程 Skill

```yaml
skills:
  urls:
    - "https://github.com/user/skills-repo"
    - "https://gitlab.com/team/skills"
```

## Skill 权限

```typescript
// Agent 配置
agent:
  build:
    permission:
      skill:
        "*": ask        # 默认询问
        tdd: allow     # 允许 TDD skill
        debugging: allow
```

### 权限检查

```typescript
async function loadSkill(name, agent) {
  // 检查权限
  await ctx.ask({
    permission: "skill",
    patterns: [name],
  })

  // 加载 Skill
  const skill = await Skill.get(name)
  return skill
}
```

## 内置 Skills

项目内置了一些常用 Skill：

### 1. brainstorming

```yaml
# 位置: ~/.config/opencode/skills/superpowers/brainstorming/SKILL.md
---
name: brainstorming
description: Use before any creative work - explores user intent, requirements and design
---

# Brainstorming Skill

Use this skill before:
- Creating new features
- Building components
- Adding functionality
- Modifying behavior

## Process

1. Clarify the goal
2. Explore requirements
3. Consider alternatives
4. Define approach
```

### 2. test-driven-development

```yaml
---
name: test-driven-development
description: Use when implementing features or fixing bugs
---
# TDD Workflow

1. Write failing test
2. Run tests (verify failure)
3. Write minimal implementation
4. Run tests (verify pass)
5. Refactor
```

### 3. systematic-debugging

```yaml
---
name: systematic-debugging
description: Use when encountering bugs or unexpected behavior
---
# Debugging Process

1. Reproduce the bug
2. Identify the root cause
3. Form hypothesis
4. Test hypothesis
5. Fix the issue
6. Verify fix
```

### 4. verification-before-completion

```yaml
---
name: verification-before-completion
description: Use before claiming work is complete
---

# Verification Checklist

- [ ] Tests pass
- [ ] Code builds
- [ ] Lint passes
- [ ] Type check passes
- [ ] Manual testing done
```

## 创建自定义 Skill

### 步骤 1: 创建 Skill 目录

```
project/
├── .opencode/
│   └── skills/
│       └── my-skill/
│           ├── SKILL.md
│           ├── reference/
│           │   └── patterns.md
│           └── scripts/
│               └── helper.sh
```

### 步骤 2: 编写 SKILL.md

```markdown
---
name: my-skill
description: Description of what this skill does
---

# My Custom Skill

## When to Use

Use this skill when...

## Instructions

1. First step
2. Second step
3. Third step

## Examples

### Example 1

\`\`\`bash
some command
\`\`\`

### Example 2

\`\`\`typescript
some code
\`\`\`
```

### 步骤 3: 使用 Skill

```markdown
用户: 实现一个用户认证系统

AI: 我将使用 authentication skill 来帮助你。

<skill_content name="authentication">

# Authentication Skill

## Steps

1. Design data model
2. Create migration
3. Implement auth logic
   ...

Skill loaded. Let's start with step 1...
```

## Skill 与 Agent 的关系

```
┌─────────────────────────────────────┐
│              Agent                  │
│  permission: {                      │
│    skill: {                         │
│      "*": "ask",                    │
│      "tdd": "allow"                 │
│    }                                │
│  }                                  │
└───────────────┬─────────────────────┘
                │
                │ 权限检查
                ↓
┌─────────────────────────────────────┐
│           SkillTool                 │
│                                     │
│  Skill.available(agent)              │
│  Skill.get(name)                    │
│                                     │
└───────────────┬─────────────────────┘
                │
                │ 返回 skill_content
                ↓
┌─────────────────────────────────────┐
│         Skill (SKILL.md)            │
│                                     │
│  - name                             │
│  - description                      │
│  - content (markdown)               │
│  - location                         │
└─────────────────────────────────────┘
```

## Skill 最佳实践

### 1. 命名规范

- 使用小写字母
- 使用连字符分隔单词
- 名称要描述性且简洁

```markdown
---
name: code-review
description: Code review best practices
---
```

### 2. 内容结构

```markdown
---
name: skill-name
description: One-line description
---

# Skill Name

## When to Use

- Scenario 1
- Scenario 2

## Workflow

1. Step one
2. Step two

## Guidelines

- Guideline 1
- Guideline 2

## Examples

\`\`\`bash

# Example 1

\`\`\`
```

### 3. 避免内容重复

将常用内容提取到单独文件：

```
skill/
├── SKILL.md
└── reference/
    ├── patterns.md
    └── commands.md
```

## 相关文档

- [项目架构](./02-ARCHITECTURE.md)
- [工具系统](./04-TOOLS.md)
- [MCP 集成](./05-MCP.md)
- [Agent 系统](./03-AGENT.md)
- [源码分析指南](./GUIDE.md)
