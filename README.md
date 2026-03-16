# Claude Code CLI 多轮对话交互深度解析


## 目录

1. [[#一、多轮对话的基本架构]]
2. [[#二、MCP 如何加载到上下文]]
3. [[#三、Skill 如何加载到上下文]]
4. [[#四、消息拼接的完整流程]]
5. [[#五、实际抓包数据分析]]
6. [[#六、Token 消耗与优化策略]]
7. [[#七、最佳实践建议]]

---

## 一、多轮对话的基本架构

### 1.1 核心概念：无状态 API + 有状态客户端

Claude API 本质上是**无状态的**——每次请求都需要发送完整的对话历史。Claude Code CLI 作为客户端，负责维护和管理这个对话状态。

> [!important] 关键设计原则
> Claude API 不会记住之前的对话。你必须在每次 API 调用时发送完整的 `messages` 数组，包含所有历史对话内容。

### 1.2 请求的基本结构

每个 API 请求包含以下核心组件：

```json
{
  "model": "claude-sonnet-4-5-20250929",
  "max_tokens": 4096,
  "system": "这里是系统提示词（独立于 messages 数组）",
  "messages": [
    { "role": "user", "content": "..." },
    { "role": "assistant", "content": "..." },
    // ... 更多历史消息
  ],
  "tools": [
    // 工具定义列表
  ]
}
```

> [!note] System Prompt vs Messages
> - **System Prompt**：作为单独的参数发送，不包含在 `messages` 数组中
> - **Messages**：包含完整的对话历史，包括 user、assistant、tool_use、tool_result 等

### 1.3 多轮对话的消息流转

```
Turn 1:
┌─────────────┐
│ User Input  │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────┐
│ messages: [                     │
│   { role: "user", content: Q1 } │
│ ]                               │
└──────────────────────┬──────────┘
               │
               ▼ API Call
┌─────────────────────────────────┐
│ Assistant Response              │
│ { role: "assistant",            │
│   content: [text + tool_use] }  │
└──────────────────────┬──────────┘
               │
               ▼ Tool Execution
┌─────────────────────────────────┐
│ Tool Result                     │
│ { role: "user",                 │
│   content: [tool_result] }      │
└─────────────────────────────────┘

Turn 2:
┌─────────────────────────────────┐
│ messages: [                     │
│   { role: "user", Q1 },         │
│   { role: "assistant", A1 },    │
│   { role: "user", tool_res },   │
│   { role: "assistant", A2 },    │
│   { role: "user", Q2 }  ← NEW   │
│ ]                               │
└─────────────────────────────────┘
```

---

## 二、MCP 如何加载到上下文

### 2.1 MCP 上下文加载的演进

#### 阶段 1：全量加载（早期）
所有 MCP 工具定义在会话开始时全部加载到上下文中。

> [!warning] 问题：Context Window Bloat
> - 7 个 MCP 服务器可能消耗 **67,300 tokens**（33.7% of 200k context）
> - 在用户输入第一个字符之前，大量上下文已被占用

#### 阶段 2：Lazy Loading（2026年更新）
Claude Code 引入 **MCP Tool Search** 功能，实现工具定义的按需加载。

```json
// 旧方式：所有工具定义全部加载
{
  "tools": [
    { "name": "mcp__docker__container_list", ... },
    { "name": "mcp__docker__container_restart", ... },
    { "name": "mcp__github__list_issues", ... },
    // ... 几十个工具定义
  ]
}

// 新方式：最小化工具定义 + ToolSearch
{
  "tools": [
    {
      "name": "ToolSearch",
      "description": "Search for relevant MCP tools by capability",
      "input_schema": {
        "type": "object",
        "properties": {
          "query": { "type": "string" }
        }
      }
    }
  ]
}
```

### 2.2 MCP 工具的命名规范

MCP 工具在 Claude API 中遵循统一的命名模式：

```
mcp__<server-name>__<tool-name>

示例：
- mcp__docker__container_list
- mcp__github__list_issues
- mcp__filesystem__read_file
```

### 2.3 MCP 加载流程详解

```mermaid
graph TD
    A[Session Start] --> B{Load MCP Config}
    B --> C[Connect to MCP Servers]
    C --> D[Fetch Tool Definitions]
    D --> E{Lazy Loading Enabled?}
    E -->|Yes| F[Load Minimal ToolSearch]
    E -->|No| G[Load All Tool Definitions]
    F --> H[Session Ready - Minimal Context]
    G --> I[Session Ready - Full Context]
    
    J[User Request] --> K{Need Specific Tool?}
    K -->|Yes| L[ToolSearch Query]
    L --> M[Fetch Tool Definition]
    M --> N[Inject into Context]
    N --> O[Execute Tool]
```

### 2.4 MCP Tool Definition 的结构

```json
{
  "name": "mcp__docker__container_logs",
  "description": "Retrieve logs from a Docker container with optional filtering",
  "input_schema": {
    "type": "object",
    "properties": {
      "containerId": {
        "type": "string",
        "description": "Container ID or name"
      },
      "tail": {
        "type": "number",
        "description": "Number of lines to show from end"
      }
    },
    "required": ["containerId"]
  }
}
```

> [!tip] Token 优化建议
> - 精简 `description` 字段，避免冗长描述
> - 使用 `allowedTools` 配置仅加载必需的工具
> - 对于大型 MCP 服务器，考虑使用 MCP Proxy 进行筛选

---

## 三、Skill 如何加载到上下文

### 3.1 Skill 的本质：Prompt-based Context Injection

> [!important] 核心理解
> **Skills 不是传统意义上的工具**。它们是"上下文修改器"（Context Modifiers），通过向对话中注入指令来改变 Claude 的行为。

### 3.2 Skill 激活的完整流程

```
Turn 1: User Request
┌─────────────────────────────────────────────┐
│ User: "Extract text from report.pdf"        │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│ Assistant analyzes and decides to use skill │
│                                             │
│ { role: "assistant", content: [            │
│   { type: "tool_use",                      │
│     id: "toolu_123abc",                    │
│     name: "Skill",                         │
│     input: { "command": "pdf" } }          │
│ ]}                                         │
└──────────────────────┬──────────────────────┘
                       │
                       ▼ Claude Code Runtime
┌─────────────────────────────────────────────┐
│ Skill Tool Execution                        │
│                                             │
│ 1. Load ~/.claude/skills/pdf/SKILL.md      │
│ 2. Process content (prepend/append/etc)    │
│ 3. Prepare injection messages              │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│ Skill Content Injected (Message 2)          │
│                                             │
│ { role: "user", content:                   │
│   "The \"pdf\" skill is loading\npdf"       │
│   // isMeta: false - VISIBLE to user       │
│ }                                           │
│                                             │
│ { role: "user", content:                   │
│   "You are a PDF processing specialist...  │
│    [Full SKILL.md content, 500-5000 words] │
│   ",                                        │
│   isMeta: true  // HIDDEN from user UI     │
│ }                                           │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│ Continue Conversation with Enriched Context │
│                                             │
│ Claude now has full PDF expertise loaded    │
└─────────────────────────────────────────────┘
```

### 3.3 Skill 注入的代码逻辑

```javascript
// Claude Code 内部逻辑（简化版）
async call({command}, context) {
  const skillName = command.trim().replace(/^\//, "");
  const allSkills = await getAllCommands();
  const skill = getSkill(skillName, allSkills);
  
  // 加载 skill prompt
  const promptContent = await skill.getPromptForCommand("", context);
  
  // 生成元数据标签
  const metadata = [
    `The "${skill.userFacingName()}" skill is loading`,
    `${skill.userFacingName()}`
  ].join('\n');
  
  // 创建消息
  const messages = [
    { type: "user", content: metadata },  // 用户可见
    { type: "user", content: promptContent, isMeta: true },  // 隐藏但发送给 API
    // ... attachments, permissions
  ];
  
  // 提取配置
  const allowedTools = skill.allowedTools || [];
  const modelOverride = skill.model;
  
  // 返回结果并修改执行上下文
  yield {
    type: "result",
    messages: messages,
    allowedTools: allowedTools,
    model: modelOverride
  };
}
```

### 3.4 `isMeta: true` 的作用

> [!important] 关键机制
> `isMeta: true` 标记的消息：
> - ✅ **发送给 Claude API**（Claude 能看到）
> - ❌ **不显示在用户界面**（用户看不到）
> - 🎯 用于注入大量指令而不干扰用户体验

### 3.5 Skill vs MCP 的对比

| 特性 | Skill | MCP Tool |
|------|-------|----------|
| **本质** | 上下文修改器 | 可执行工具 |
| **加载方式** | 按需注入到 messages | 工具定义加载到 tools |
| **作用** | 改变 Claude 的行为/知识 | 执行具体操作 |
| **安全性** | ⚠️ 可执行任意 bash 命令 | ✅ 结构化 JSON + Schema 验证 |
| **返回结果** | 新的消息注入上下文 | tool_result 块 |
| **可见性** | 可隐藏（isMeta: true） | 始终可见 |
| **适用场景** | 提供专业指导、工作流程 | API 调用、数据操作 |

### 3.6 ⚠️ Skill 的上下文持久性问题

> [!danger] 重要发现：Skills 一旦加载就会一直保留
> 
> 根据 [GitHub Issue #21583](https://github.com/anthropics/claude-code/issues/21583)，这是 Claude Code 的一个**已知问题**，目前官方还没有提供"卸载" Skill 的机制。

#### 问题的本质

```
Turn 1: 调用 Skill
├── Messages: [
│   { role: "user", content: "调用 skill" },
│   { role: "assistant", tool_use: Skill },
│   { role: "user", content: "Skill loading...", isMeta: false },
│   { role: "user", content: "[完整 SKILL.md 内容]", isMeta: true }
│ ]
└── Token 增加: +500~5000 tokens

Turn 2: 不再使用该 Skill
├── Messages: [
│   { role: "user", content: "调用 skill" },
│   { role: "assistant", tool_use: Skill },
│   { role: "user", content: "Skill loading..." },
│   { role: "user", content: "[SKILL.md 内容]", isMeta: true },  ← 仍然存在！
│   { role: "user", content: "新问题" }
│ ]
└── Token 累积增加

Turn 3, 4, 5... : Skill 内容一直存在
├── 即使不再需要该 Skill
├── 每次请求都会发送这些消息
└── 直到 /clear 或 /compact
```

#### 官方 Feature Request 状态

> **Problem Statement:** Skills are loaded into context and cannot be removed, even if they are definitely no longer needed.
> 
> **Proposed Solution:** Allow skills to be unloaded from context so they don't waste space across a long conversation / workflow.
> 
> **Status:** Open (Feature Request)

#### 当前可行的解决方案

| 方案 | 效果 | 适用场景 |
|------|------|----------|
| **Subagent (context: fork)** | ✅ 完全隔离 | 大型、复杂的 Skill |
| **精简 Skill 内容** | ⚠️ 减少占用 | 必须在主对话使用的 Skill |
| **/clear** | ✅ 完全清除 | 任务完成后的清理 |
| **/compact** | ⚠️ 部分清理 | 长对话压缩 |
| **按任务拆分会话** | ✅ 预防为主 | 多个不同类型的任务 |

### 3.7 AGENTS.md / CLAUDE.md 的加载

```json
// AGENTS.md 或 CLAUDE.md 的注入方式
{
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "\nContents of /path/to/CLAUDE.md:\n\n[your CLAUDE.md content]\n"
        }
      ]
    }
  ]
}
```

> [!tip] 最佳实践
> - **CLAUDE.md / AGENTS.md**：每个对话轮次都加载（常驻上下文）
> - **Skills**：按需加载（触发时才注入）
> - **MCP Tools**：工具定义在 tools 中，工具结果在 messages 中

---

## 四、消息拼接的完整流程

### 4.1 单轮对话的完整消息序列

假设用户请求："Read package.json and check for vulnerabilities"

#### Step 1: 初始请求

```json
{
  "model": "claude-sonnet-4-5-20250929",
  "max_tokens": 4096,
  "system": "[System Prompt - 包含工具定义等]",
  "messages": [
    {
      "role": "user",
      "content": "Read package.json and check for vulnerabilities"
    }
  ],
  "tools": [
    // Read, Bash, Grep 等内置工具定义
    // MCP 工具定义（如果未启用 lazy loading）
  ]
}
```

#### Step 2: Claude 响应 - 决定使用工具

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "I'll read the package.json file first."
    },
    {
      "type": "tool_use",
      "id": "toolu_abc123",
      "name": "Read",
      "input": {
        "file_path": "package.json"
      }
    }
  ]
}
```

#### Step 3: 工具执行结果

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_abc123",
      "content": "{\n  \"name\": \"my-project\",\n  \"dependencies\": {\n    \"lodash\": \"4.17.15\",\n    \"axios\": \"0.19.0\"\n  }\n}"
    }
  ]
}
```

#### Step 4: Claude 继续 - 调用 Skill 或其他工具

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "I found some outdated dependencies. Let me check for known vulnerabilities."
    },
    {
      "type": "tool_use",
      "id": "toolu_def456",
      "name": "Skill",
      "input": {
        "command": "security-audit"
      }
    }
  ]
}
```

#### Step 5: Skill 加载

```json
{
  "role": "user",
  "content": "The \"security-audit\" skill is loading\nsecurity-audit"
},
{
  "role": "user",
  "content": "[SKILL.md 内容 - 关于如何进行安全审计的详细指令...]",
  "isMeta": true
}
```

#### Step 6: Claude 使用 Skill 指导继续工作

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Based on the security audit guidelines, I'll check the versions..."
    },
    {
      "type": "tool_use",
      "id": "toolu_ghi789",
      "name": "Bash",
      "input": {
        "command": "npm audit --json"
      }
    }
  ]
}
```

### 4.2 完整的消息数组结构

```json
{
  "messages": [
    // Turn 1 - 初始问题
    { "role": "user", "content": "Read package.json..." },
    
    // Turn 1 - Claude 决定用工具
    { "role": "assistant", "content": [
      { "type": "text", "text": "I'll read..." },
      { "type": "tool_use", "id": "t1", "name": "Read", "input": {...} }
    ]},
    
    // Turn 1 - 工具结果
    { "role": "user", "content": [
      { "type": "tool_result", "tool_use_id": "t1", "content": "..." }
    ]},
    
    // Turn 1 - Claude 调用 Skill
    { "role": "assistant", "content": [
      { "type": "text", "text": "Let me check vulnerabilities..." },
      { "type": "tool_use", "id": "t2", "name": "Skill", "input": {"command": "security-audit"} }
    ]},
    
    // Turn 1 - Skill 元数据（可见）
    { "role": "user", "content": "The \"security-audit\" skill is loading..." },
    
    // Turn 1 - Skill 内容（隐藏）
    { "role": "user", "content": "[Full SKILL.md content...]", "isMeta": true },
    
    // Turn 1 - Claude 使用 Skill 指导
    { "role": "assistant", "content": [
      { "type": "text", "text": "Based on guidelines..." },
      { "type": "tool_use", "id": "t3", "name": "Bash", "input": {...} }
    ]},
    
    // Turn 1 - Bash 结果
    { "role": "user", "content": [
      { "type": "tool_result", "tool_use_id": "t3", "content": "{...audit results...}" }
    ]},
    
    // Turn 1 - Claude 最终回答
    { "role": "assistant", "content": [
      { "type": "text", "text": "I found 3 vulnerabilities..." }
    ]},
    
    // Turn 2 - 用户追问
    { "role": "user", "content": "How do I fix them?" },
    
    // ... 继续下一轮对话
  ]
}
```

---

## 五、实际抓包数据分析

### 5.1 简单请求的上下文大小

根据 [GitHub Gist 的实际抓包数据](https://gist.github.com/sergei-rastrigin/a7febd3570657fc270745d14f861016b)，一个简单的 "Hello" 请求可能达到 **101KB**：

```json
{
  "model": "claude-sonnet-4-5-20250929",
  "max_tokens": 4096,
  "system": "...", // 大量系统提示内容
  "messages": [
    { "role": "user", "content": "Hello" }
  ],
  "tools": [
    // 101KB 主要来自这里：大量 MCP 工具定义
    {
      "name": "mcp__docker__container_restart",
      "description": "Restart a container",
      "input_schema": {
        "type": "object",
        "properties": {
          "containerId": { "type": "string", "description": "Container ID or name" },
          "timeout": { "type": "number", "description": "Timeout in seconds (default: 10)" }
        },
        "required": ["containerId"]
      }
    },
    // ... 更多工具定义
    {
      "name": "ListMcpResourcesTool",
      "description": "List available resources from configured MCP servers...",
      "input_schema": { ... }
    },
    {
      "name": "ReadMcpResourceTool",
      ...
    }
  ]
}
```

### 5.2 上下文消耗分解

```
总上下文大小: 101KB (约 25,000 tokens)

├── System Prompt: ~30,000 tokens
│   ├── Agent 角色定义
│   ├── 工作流程指导
│   ├── 输出格式规范
│   └── 内置工具使用说明
│
├── Tools 定义: ~67,000 tokens (主要消耗!)
│   ├── 内置工具 (Read, Write, Bash, etc.)
│   ├── MCP 工具定义
│   │   ├── Docker MCP: ~15 tools
│   │   ├── GitHub MCP: ~20 tools
│   │   └── 其他 MCP servers
│   └── Skill 工具
│
└── Messages: ~3,000 tokens (初始请求)
    └── User: "Hello"
```

### 5.3 启用 Lazy Loading 后的对比

```
场景：7 个 MCP 服务器

┌─────────────────────────────────────────┐
│ 全量加载                                  │
├─────────────────────────────────────────┤
│ Token 使用: 67,300 tokens (33.7%)       │
│ 上下文压力: 高                           │
│ 启动速度: 慢                             │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ Lazy Loading                             │
├─────────────────────────────────────────┤
│ Token 使用: ~10,000 tokens (5%)         │
│ 上下文压力: 低                           │
│ 启动速度: 快                             │
│ 需要时再加载具体工具定义                  │
└─────────────────────────────────────────┘

节省: ~57,300 tokens (28.7%)
```

---

## 六、Token 消耗与优化策略

### 6.1 Token 消耗的主要来源

| 来源 | 消耗量 | 加载时机 | 可优化空间 |
|------|--------|----------|------------|
| System Prompt | ~30k tokens | 每次请求 | ⚠️ 有限（核心功能） |
| MCP Tools 定义 | 10k-70k tokens | 会话开始 | ✅ 高（Lazy Loading） |
| Skills 内容 | 500-5000 words/次 | 按需触发 | ✅ 中（精简内容） |
| CLAUDE.md / AGENTS.md | 可变 | 每轮对话 | ✅ 中（拆分到 rules/） |
| 对话历史 | 累积增长 | 每次请求 | ✅ 高（Compaction） |
| Tool Results | 可变 | 工具执行后 | ⚠️ 中（限制输出） |

### 6.2 实际案例分析

#### 案例 1：MCP 工具消耗过多上下文

**问题描述：**
```
用户的 MCP 配置：
- mcp-omnisearch: 20 个工具, 14,214 tokens
- github-mcp: 15 个工具, ~10,000 tokens
- filesystem-mcp: 10 个工具, ~5,000 tokens
- 其他 4 个服务器...

总计: 66,000+ tokens 在会话开始时被占用
```

**优化方案：**

1. **使用 MCP Proxy / McPick**
```bash
# 选择性启用工具
mcpick --select mcp-omnisearch:search,mcp-omnisearch:extract
```

2. **启用 Lazy Loading**
```json
// .claude/settings.json
{
  "enable_tool_search": true
}
```

3. **精简工具描述**
```javascript
// 优化前
description: "This tool searches the web using the Tavily API and returns results formatted as JSON with citations and source URLs, supporting multiple search engines..."

// 优化后
description: "Search the web via Tavily API. Returns JSON with citations."
```

#### 案例 2：Skill 占用大量上下文 ⚠️

> [!important] 重要发现
> **Skills 一旦加载就会一直保留在上下文中**，即使不再使用！
> 
> 这是 Claude Code 的一个已知问题，详见 [GitHub Issue #21583](https://github.com/anthropics/claude-code/issues/21583)

**问题描述：**
```
Turn 1: 用户调用一个 5,000 字的 Skill
├── Skill 内容被注入到 messages 数组
└── Token 增加: +5,000 tokens

Turn 2, 3, 4... : 不再使用该 Skill
├── Skill 内容仍然存在于 messages 数组
├── 每次请求都会发送这些内容
└── 多个 Skill 累积后，上下文迅速膨胀

唯一清理方式: /clear 或 /compact
```

**优化方案：**

1. **使用 Subagent 隔离上下文（推荐 ✅）**
```yaml
---
name: deep-research
context: fork  # ← 关键：创建独立上下文
subagent_type: Explore
---
```

**为什么有效：**
- Subagent 有自己独立的 messages 数组
- Skill 内容只在 Subagent 的上下文中
- 主对话完全不受影响

2. **精简 Skill 内容**
```markdown
<!-- SKILL.md -->
---
name: research
description: Comprehensive research assistant
---

## 核心流程
1. 明确研究问题
2. 收集信息
3. 分析综合
4. 输出报告

<!-- 避免冗长的示例和说明 -->
```

3. **定期清理对话**
```bash
# 清除所有对话历史（包括 Skill 内容）
> /clear

# 或压缩对话历史（保留关键信息）
> /compact
```

4. **按任务拆分会话**
```
Session 1: 使用 skill-a 完成任务 A
↓ /clear
Session 2: 使用 skill-b 完成任务 B
↓ /clear
Session 3: 继续其他工作
```

### 6.3 Context Compaction 机制

当上下文接近限制时，Claude Code 会自动触发 **Compaction**：

```
1. Claude 总结当前对话
2. 生成摘要
3. 替换完整历史为摘要
4. 保留关键决策和文件引用
```

> [!tip] 手动触发 Compaction
> ```
> 用户: /compact
> ```

---

## 七、最佳实践建议

### 7.1 MCP 配置优化

#### ✅ 推荐做法

```json
// .claude.json 或 .mcp.json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-github"],
      "allowedTools": ["list_issues", "create_issue", "create_pr"]
      // 仅加载必要的工具
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-filesystem"],
      "env": {
        "ALLOWED_DIRECTORIES": "/home/user/project"
      }
    }
  }
}
```

#### ❌ 避免的做法

```json
// 不要加载所有工具
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-github"]
      // 没有 allowedTools 限制 → 加载所有工具
    }
  }
}
```

### 7.2 Skills 组织建议

#### 目录结构

```
~/.claude/skills/
├── explain-code/
│   └── SKILL.md          # 简洁的代码解释指导
├── security-audit/
│   ├── SKILL.md          # 安全审计流程
│   └── scripts/
│       └── check-vulns.sh
└── deep-research/
    └── SKILL.md          # 配置 context: fork
```

#### SKILL.md 写法

```markdown
---
name: security-audit
description: Check for security vulnerabilities. Use when auditing code security.
allowedTools: [Bash, Read, Grep]
context: fork  # 可选：创建独立上下文
---

## Security Audit Workflow

### 1. Code Review
- Check for hardcoded secrets
- Validate input sanitization
- Review authentication flows

### 2. Dependency Check
Run: `npm audit` or `pip check`

### 3. Report
Output findings in structured format.

<!-- 保持简洁，避免冗余示例 -->
```

### 7.3 CLAUDE.md / AGENTS.md 拆分策略

#### 原则：常驻内容 vs 按需内容

```
├── .claude/
│   ├── CLAUDE.md           # 核心项目信息（常驻）
│   │                       # 编码规范、架构概览
│   │
│   ├── rules/              # 自动加载的规则
│   │   ├── 00-scope.md     # Agent 职责范围
│   │   ├── 01-git.md       # Git 工作流
│   │   └── 02-testing.md   # 测试规范
│   │
│   └── skills/             # 按需加载
│       ├── deploy/
│       └── refactor/
```

#### 示例

**CLAUDE.md**（常驻，保持精简）
```markdown
# Project: MyCoPaw

## Architecture
- Node.js + TypeScript
- MCP servers for tool integration
- Skills for specialized workflows

## Key Files
- `src/index.ts` - Entry point
- `src/mcp/` - MCP server configurations

## Coding Standards
- Use TypeScript strict mode
- Write tests for new features
```

**rules/01-git.md**（自动加载，但较小）
```markdown
# Git Workflow

- Branch naming: `feature/xxx`, `fix/xxx`
- Commit format: Conventional Commits
- PR reviews required for main branch
```

**skills/deploy/SKILL.md**（按需加载，详细）
```markdown
---
name: deploy
description: Deploy to production. Use when deploying.
---

## Deployment Checklist
1. Run tests
2. Build project
3. Update version
4. Push to registry
5. Update documentation

[详细的部署流程和脚本...]
```

### 7.4 对话管理建议

#### 定期清理

```bash
# 清除当前对话
> /clear

# 查看对话历史
> /history

# 恢复之前的对话
> claude --resume <session-id>

# 删除旧会话文件
rm ~/.claude/projects/-path-to-project/*.jsonl
```

#### 监控 Token 使用

```bash
# 启动时检查上下文使用
> /context

# 输出示例：
# System Prompt: 30,000 tokens
# MCP Tools: 15,000 tokens (Lazy Loading enabled)
# Conversation: 5,000 tokens
# Available: 150,000 tokens
```

---

## 八、总结

### 8.1 核心要点回顾

| 概念 | 位置 | 加载时机 | Token 影响 |
|------|------|----------|------------|
| **System Prompt** | `system` 参数 | 每次请求 | ~30k tokens |
| **MCP Tools** | `tools` 数组 | 会话开始 | 10k-70k tokens |
| **Skills** | `messages` 数组 | 按需触发 | 500-5000 words/次 |
| **CLAUDE.md** | `messages` 数组 | 每轮对话 | 可变 |
| **Tool Results** | `messages` 数组 | 工具执行后 | 可变 |

### 8.2 关键机制

1. **无状态 API**：每次请求发送完整历史
2. **渐进式加载**：Skills 和 MCP Tools 按需加载
3. **`isMeta: true`**：隐藏消息但发送给 API
4. **Lazy Loading**：MCP 工具定义延迟加载
5. **Context Compaction**：自动或手动压缩历史

### 8.3 ⚠️ 重要发现：Skill 的持久性问题

> [!danger] 关键发现
> **Skills 一旦加载就会一直保留在上下文中**，即使不再使用！
> 
> - 目前没有"卸载" Skill 的官方机制
> - 唯一清理方式：`/clear` 或 `/compact`
> - 推荐使用 `context: fork` 创建 Subagent 来隔离上下文

详见 [GitHub Issue #21583](https://github.com/anthropics/claude-code/issues/21583)

### 8.4 优化方向

- ✅ 启用 MCP Lazy Loading (`enable_tool_search: true`)
- ✅ 使用 `allowedTools` 限制工具
- ✅ 精简工具描述和 Skill 内容
- ✅ **使用 Subagent (`context: fork`) 隔离 Skill 上下文**
- ✅ 将详细内容拆分到 `skills/` 而非 `CLAUDE.md`
- ✅ 定期清理对话历史 (`/clear`, `/compact`)
- ✅ 按任务拆分会话，避免多个 Skill 累积

---

## 参考资料

1. [Claude Code Internals, Part 3: Message Structure](https://kotrotsos.medium.com/claude-code-internals-part-3-message-structure-d56172049973) - 消息结构详解
2. [Claude Agent Skills: A First Principles Deep Dive](https://leehanchung.github.io/blogs/2025/10/26/claude-skills-deep-dive/) - Skills 深度解析
3. [MCP Tools Are Eating 82% of Your Context Window](https://ai.gopubby.com/mcp-tools-are-eating-82-of-your-context-window-the-10-minute-fix-for-claude-code-1619733d00dc) - MCP 上下文优化
4. [Lazy-load MCP tool definitions](https://github.com/anthropics/claude-code/issues/11364) - GitHub Issue 讨论
5. [Claude Code API Request Example](https://gist.github.com/sergei-rastrigin/a7febd3570657fc270745d14f861016b) - 实际抓包数据
6. [Using the Messages API](https://platform.claude.com/docs/en/build-with-claude/working-with-messages) - Claude 官方文档

---

*报告生成时间：2025-06-17*
*研究方法：网络搜索 + 技术文档分析 + 架构推导*
