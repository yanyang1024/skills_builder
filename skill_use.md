



针对大模型（LLM）Agent进行API的二次开发（即让API变得“AI-Friendly”），核心理念是：**将面向机器（代码）或前端的接口，转化为面向“具有自然语言理解能力、但上下文有限且容易产生幻觉的实体”的接口。**

结合 Anthropic 的 Model Context Protocol (MCP) 和 Skills 规范，MCP 的核心思想是将 AI 的能力抽象为 **Resources（资源读取，如文件/数据库）**、**Tools（工具调用，即动作执行）** 和 **Prompts（提示词模板）**。

基于这些理念，我为你整理了针对API二次开发的建设性意见及样例。

---

### 一、 输入参数设计建议（Input Parameters）

大模型通过 JSON Schema 来理解如何调用接口。输入参数设计的核心是**扁平化、强约束和语义化**。

1. **参数结构扁平化，避免深层嵌套**
   - **原因**：深层嵌套的 JSON 容易让大模型产生格式生成错误（如漏掉括号）或幻觉。
   - **建议**：尽量将参数保持在一层或两层。对于复杂的旧接口，可以在你的二次开发层做一个“适配器（Adapter）”，让 Agent 传平铺的参数，你在后端组装成复杂的 JSON 再调用原源码。
2. **使用强类型与枚举（Enum）**
   - **原因**：Agent 不知道你系统里有哪些“魔法数字”或特定状态码。
   - **建议**：将原本的整数类型（如 `status: 1`）重构为枚举字符串（如 `status: "active" | "archived"`），并在 Schema 中列出所有 Enum 值及其含义。
3. **提供极为详尽的 `description`**
   - **原因**：Agent 完全依靠字段的 `description` 来决定填什么。
   - **建议**：在描述中不仅说明“是什么”，还要说明“格式要求”和“默认值”。

#### 💡 输入设计样例对比：
**❌ 旧接口（不友好）：**
```json
{
  "name": "update_user",
  "parameters": {
    "u_id": "string",
    "st": "int",
    "ext": {"type": "dict"}
  }
}
```
**✅ AI-Friendly 接口（基于 MCP/Skills 标准）：**
```json
{
  "name": "update_user_status",
  "description": "更新系统内用户的账户状态。如果不确定用户ID，请先调用 search_users 获取。",
  "inputSchema": {
    "type": "object",
    "properties": {
      "user_id": {
        "type": "string",
        "description": "用户的唯一标识符，通常为 UUID 格式（如：123e4567-e89b...）。"
      },
      "status": {
        "type": "string",
        "enum":["active", "suspended", "deleted"],
        "description": "要更改的目标状态。active=激活, suspended=封禁, deleted=注销。"
      },
      "reason": {
        "type": "string",
        "description": "状态变更的原因，必须填写，用于审计日志。"
      }
    },
    "required":["user_id", "status", "reason"]
  }
}
```

---

### 二、 输出参数设计建议（Output / Return Values）

输出的原则是：**信息密度高、节省 Token（Context Window 友好）、具有引导性。**

1. **精简返回体（去除冗余字段）**
   - **原因**：传统 API 会返回很多前端渲染用的字段（如 `avatar_url`, `css_class`, `created_at_timestamp`），这些对 Agent 毫无用处，只会消耗宝贵的 Context Token 甚至分散注意力。
   - **建议**：在二次开发层过滤掉不需要的字段，只返回核心信息。
2. **强制分页或提供 Summary**
   - **原因**：如果一个查询接口返回 1000 条数据，会瞬间撑爆 Agent 的上下文窗口。
   - **建议**：默认设置 `limit=5` 或 `10`。如果是数据分析型 API，最好在后端算好汇总结果（Summary）直接返回，而不是把明细丢给大模型自己算。
3. **返回“指导性”错误信息（Actionable Errors）**
   - **原因**：Agent 具有自我纠错（Self-Correction）能力。如果你只返回 `{"code": 500, "msg": "Error"}`，它将不知所措；如果你告诉它怎么错了，它会在下一次思考（Thought）中修复并重试。

#### 💡 输出设计样例对比：
**❌ 传统报错：**
```json
{ "error_code": 404, "message": "Record not found" }
```
**✅ AI-Friendly 报错：**
```json
{ 
  "error": true, 
  "message": "找不到用户ID为'Alice'的记录。请注意，user_id 应该是数字格式。您可以尝试调用 search_users(name='Alice') 来获取正确的 user_id。" 
}
```

---

### 三、 API 形态与架构建议（遵循 MCP 范式）

参考 Anthropic 的 MCP（Model Context Protocol），你应该将现有的 API 进行分类重构：

1. **区分 Resources 和 Tools**
   - **Resources（资源）**：只读的、Agent 用于获取上下文的数据。比如“获取公司规章制度”。这些接口应设计为 URI 驱动，返回 Markdown 或纯文本，供模型直接注入上下文。
   - **Tools（工具）**：具有副作用或需传递复杂参数的动作。比如“创建 Jira 任务”、“发送邮件”、“查询数据库”。
2. **实现幂等性（Idempotency）**
   - 大模型在网络波动或格式错误时，极易发生 **“重试（Retry）”** 行为。
   - 对于 POST/PUT 等写操作接口，强烈建议你在二次开发时引入 `idempotency_key`（让模型生成一个 UUID）或在业务逻辑上做防重校验，防止 Agent 稍微一抽风就连续创建了 5 个一样的订单。
3. **提供组合拳（Composite / Macro APIs）**
   - Agent 每调用一次 Tool，都需要经过一轮大模型的生成与推理，延迟很高（通常几秒到十几秒）。
   - **建议**：如果你发现模型经常需要“先查A，再查B，最后更新C”，你应该在二次开发时直接写一个粗粒度的接口 `process_A_B_and_update_C`，减少 Agent 的调用步数（Step）。

---

### 四、 综合实战案例：文件搜索与修改接口的重构

假设你有一套旧的源码接口用于文件管理：
- `GET /api/v1/file?id=xxx`
- `POST /api/v1/file/search` (返回所有匹配的冗长JSON)

**如何将它们重构成 AI Agent 友好的 Skills/Tools：**

#### 1. 查找文件工具 (Search Tool)
设计给模型的 Schema 描述：
```json
{
  "name": "search_files",
  "description": "根据关键词搜索文件系统。如果需要修改文件，请先使用此工具获取确切的 file_id。",
  "inputSchema": {
    "type": "object",
    "properties": {
      "keyword": { "type": "string", "description": "要搜索的文本" },
      "file_type": { "type": "string", "enum": ["txt", "md", "pdf"], "description": "文件类型过滤" }
    },
    "required": ["keyword"]
  }
}
```
**二次开发层的输出处理（Python伪代码）：**
```python
def search_files_for_agent(keyword, file_type=None):
    # 1. 调用旧源码接口
    raw_data = old_api.search(keyword, file_type) 
    
    # 2. 截断与精简，防止Token溢出
    results = []
    for item in raw_data[:5]: # 强制只给模型前5个最相关的
        results.append({
            "file_id": item["id"],
            "title": item["title"],
            "snippet": item["content"][:200] + "..." # 只给摘要
        })
    
    # 3. 补充引导信息
    if len(raw_data) > 5:
        meta = "找到了超过5个结果，已截断显示前5个。如果这不是你想要的，请尝试更精确的关键词。"
    else:
        meta = f"共找到 {len(results)} 个结果。"
        
    return {"meta": meta, "data": results}
```

#### 2. 修改文件工具 (Update Tool)
**核心点：加入人类确认/差异对比。**
```json
{
  "name": "update_file_content",
  "description": "更新指定文件的内容。此操作将直接覆盖旧内容。",
  "inputSchema": {
    "type": "object",
    "properties": {
      "file_id": { "type": "string", "description": "必须是真实存在的file_id" },
      "new_content": { "type": "string", "description": "完整的最新文件内容" }
    },
    "required": ["file_id", "new_content"]
  }
}
```

### 总结 Checklist

在动手进行二次开发修改源码前，你可以对照以下列表进行自检：
- [ ] 接口名称是否是动宾短语且表意清晰？（`create_ticket` 而不是 `ticket_handler`）
- [ ] 参数类型是否移除了复杂的嵌套字典/数组，转为平铺结构？
- [ ] 所有的状态码、类别字段是否已转换为带有明确 Enum 列表的字符串？
- [ ] 报错信息是否不仅指出了错误，还告诉了大模型“下一步应该怎样改”？
- [ ] 列表类接口是否加上了强制的分页（Limit）或文本截断（Truncation）机制？
- [ ] 对于具有副作用的写操作，是否做了防重入（幂等性）保护？

通过在这个二次开发层（适配层）做足这些工作，你的 API 会变得对 Claude / GPT-4 等 Agent 极其友好，不仅调用成功率（Accuracy）会大幅上升，消耗的 Token 成本也会显著降低。