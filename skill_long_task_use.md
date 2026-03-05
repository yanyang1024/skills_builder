


结合 Anthropic 官方的 `anthropics/skills` 规范（尤其是 `skill_creator` 推荐的 AvdLee 模式），一个优秀的 Agent Skill 并不是一堆零散的 API 接口，而是一个 **“封装了领域知识、API 工具调用规范和异常处理逻辑的标准操作程序（SOP）”**。

在 Anthropic 的 Skills 架构中，Skill 通常是一个包含 `SKILL.md` 文件的独立文件夹。大模型仅通过 YAML 的 `description` 发现技能，被触发后才会读取 Markdown 正文中的“指导手册”并严格遵循。

下面我将前面提到的**“异步长任务（凭证提交 + 状态查询/回调 + 幂等性 + 用户安抚）”**的最佳实践，完整整合为一个标准的 **Anthropic Skill 样本**。

---

### 📂 目录结构示例
```text
skills/async-batch-analyzer/
├── SKILL.md             # 核心指导文件（模型主要读取）
└── schemas.json         # 工具的 JSON Schema 定义（供系统注册使用）
```

---

### 📄 核心技能文件：`SKILL.md`

这个文件是直接喂给 Agent 的 Prompt，它手把手教大模型如何优雅地处理耗时极长的任务，防止它死等或无限重试。

```markdown
---
name: async-batch-analyzer
description: "处理耗时较长的批量数据分析、网站爬取或深度生成任务。当你需要执行预期耗时超过 30 秒的任务时，必须触发此技能。包含任务提交、状态轮询和用户安抚的标准工作流。"
---

# Async Batch Analyzer (异步批量分析器)

本技能定义了处理系统内高耗时、异步任务的标准操作流（SOP）。
由于后端执行可能需要几分钟到几小时不等，你**绝对不能**以同步阻塞的方式等待结果。必须采用“提交 -> 拿号 (Ticket) -> 异步通知/按需轮询”的模式。

## 🎯 When to Use (何时使用)
- 用户要求分析超过 5 个 URL 的数据。
- 用户要求生成包含大量图表的深度行业分析报告。
- 任何通过 `start_batch_analysis` 工具执行的动作。

## ⚠️ Core Principles (核心原则)
1. **强制幂等 (Idempotency)**：每次调用提交工具前，必须生成一个唯一的 UUIDv4 作为 `idempotency_key`，防止网络波动导致你重复提交相同任务。
2. **绝不盲等 (Never Wait Silently)**：拿到 `job_id` 后，必须立刻结束当前思考回合，并用自然语言安抚用户，明确告知预计等待时间。
3. **禁止死循环轮询 (No Infinite Polling)**：不要写代码或用工具死循环检查状态。只有在用户主动问起，或系统通过系统消息(System Message)通知你时，才去处理结果。

## 🔄 Workflow (标准工作流)

### Step 1: 提交任务
使用可用的工具 `start_batch_analysis`。
- 将用户的自然语言诉求转化为结构化参数。
- 生成随机 UUID 填入 `idempotency_key`。
- 调用后，仔细阅读返回体中的 `job_id` 和 `message`。

### Step 2: 立即响应用户 (关键步骤)
调用成功后，**立即**向用户输出以下信息：
1. 告知任务已经成功在后台启动。
2. 提供任务编号（可简写）以便用户查询。
3. 提示预计耗时（参考工具返回的 `estimated_time`）。
4. **明确告知用户：在此期间可以继续和我聊其他话题，任务完成后我会主动通知您。**

### Step 3: 状态检查与结果交付
- **被动接收**：如果系统后端完成了任务，会自动向你的对话上下文中静默注入一条 `[System Notification]`，包含最终结果。看到该通知后，请立刻总结并展示给用户。
- **主动查询**：如果用户主动询问“我的报告做好了吗？”，请使用 `get_analysis_progress` 工具传入 `job_id` 进行查询。如果状态是 `running`，请礼貌地请用户继续稍等。

---

## 🛠️ Error Handling (故障排除)
- **Error 409 (Conflict)**: 如果提交时遇到 `409 Task already exists`，说明你的 `idempotency_key` 冲突或任务已在运行。不要重试，直接告诉用户任务已在进行中。
- **Error 404 (Not Found)**: 如果查询进度时报错找不到 `job_id`，请检查你是否遗漏了字符，并向用户确认任务编号。
```

---

### 💻 补充配套的 API Schemas (`schemas.json`)

这些 Schema 是你在二次开发时，通过 MCP 服务器暴露给大模型的真实工具接口。它们完全遵循我们在前面讨论的 **AI-Friendly** 原则（扁平化、强约束、强引导说明）。

```json[
  {
    "name": "start_batch_analysis",
    "description": "【异步写操作】提交长耗时的数据分析任务。此接口瞬间返回，不会等待任务完成。",
    "inputSchema": {
      "type": "object",
      "properties": {
        "target_urls": {
          "type": "array",
          "items": { "type": "string" },
          "description": "需要分析的目标网页链接数组。"
        },
        "analysis_depth": {
          "type": "string",
          "enum": ["standard", "deep_crawl"],
          "description": "分析深度。standard 耗时约1分钟；deep_crawl 耗时约5分钟。"
        },
        "idempotency_key": {
          "type": "string",
          "description": "【必须】请生成一个随机且唯一的 UUID。防止重复提交。"
        }
      },
      "required":["target_urls", "analysis_depth", "idempotency_key"]
    }
  },
  {
    "name": "get_analysis_progress",
    "description": "【只读查询操作】根据 job_id 查询异步任务的状态和进度。",
    "inputSchema": {
      "type": "object",
      "properties": {
        "job_id": {
          "type": "string",
          "description": "此前 start_batch_analysis 返回的任务凭证 ID。"
        }
      },
      "required": ["job_id"]
    }
  }
]
```

---

### 🤖 预期发生的“人-机-系统”交互效果 (Agent 行为模拟)

通过上面的 Skill 编排，大模型将展现出极高的人类级协同能力，避免了传统 API 开发中常见的 AI “死机”现象：

1. **用户**：帮我深度分析一下苹果、微软、谷歌三家公司的最新财报链接，生成对比。
2. **Agent (思考)**：*这需要使用 `async-batch-analyzer` 技能。我将生成一个 UUID，并调用 `start_batch_analysis`。*
3. **Agent (调用 Tool)**：`start_batch_analysis(target_urls=[...], analysis_depth="deep_crawl", idempotency_key="a1b2c3d4...")`
4. **API (瞬间返回)**：`{"status": "accepted", "job_id": "job_998", "estimated_time": "5 minutes"}`
5. **Agent (回答用户)**：✅ 您的深度分析任务已在后台成功启动！（任务ID: job_998）。这个过程大约需要 5 分钟。您可以先去喝杯咖啡，或者在此期间继续问我其他问题。一旦处理完毕，我会立刻把报告整理给您！
6. *(3分钟后，用户和 Agent 聊了点别的...)*
7. **业务系统 (后台处理完毕，向大模型当前 Thread/Context 静默注入消息)**：
   `{"role": "user", "content": "[System Notification] job_998 completed. Data: { Google: 'revenue up...', Apple: 'flat...', Microsoft: 'AI growth...' }"}`
8. **Agent (被唤醒，主动输出)**：🎉 刚刚收到系统通知，您之前提交的财报深度分析任务已经完成了！根据最新数据，我为您总结了以下几点对比...

### 💡 为什么这种 Skill 设计是最佳实践？
1. **防御性编程**：明确告诉模型“**禁止死循环轮询**”和“**强制幂等**”，这是血泪教训。没有这层 Skill 约束，LLM 极容易在几秒钟内给你发 100 次状态查询请求，或者因为没立刻拿到结果而疯狂提交新任务。
2. **职责分离**：接口只负责业务抽象（Tools），而业务的编排、约束和交互礼仪全部放在 `SKILL.md`（Prompt）中。未来如果想把交互改为“发邮件通知”，只需要改 Markdown，不用动任何代码源码。
3. **符合 MCP 理念**：将耗时操作降级为 `Ticket` 获取机制，完美契合 Anthropic “赋予 Agent 自主规划能力”的终极目标。