


将你自己训练的语言模型（LLM）封装成 OpenAI 兼容的 API 接口，是一个非常标准且实用的做法。这样可以无缝接入目前生态中海量的基于 OpenAI API 开发的工具、UI（如 ChatGPT-Next-Web、Chatbox）和框架（如 LangChain、LlamaIndex）。

下面我将为你提供一份完整的开发指南，包含 **OpenAI 接口的核心 Schema 解析**、**FastAPI 的二次封装方法** 以及 **完整的代码样例**。

---

### 第一步：理解 OpenAI Chat Completions 接口 Schema

OpenAI 最核心的推理接口是 `/v1/chat/completions`。你需要了解它的请求体（Request）和响应体（Response）结构。

#### 1. 请求体 Schema (Request)
通常是一个 JSON，核心字段如下：
*   `model` (string, 必填): 调用的模型名称。
*   `messages` (array, 必填): 历史对话列表。每个元素包含 `role` (system/user/assistant) 和 `content` (文本内容)。
*   `temperature` (float, 选填): 采样温度，通常在 0-2 之间。
*   `max_tokens` (int, 选填): 生成的最大 token 数。
*   `stream` (boolean, 选填): **极其关键**。如果是 `false`，则等待全部生成完毕后返回一个完整的 JSON；如果是 `true`，则使用 SSE (Server-Sent Events) 以流式一块一块地返回数据。

#### 2. 非流式响应 Schema (Response - `stream=false`)
```json
{
  "id": "chatcmpl-123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "your-custom-model-name",
  "choices":[{
    "index": 0,
    "message": {
      "role": "assistant",
      "content": "你好！我是你的定制大模型。"
    },
    "finish_reason": "stop"
  }],
  "usage": {
    "prompt_tokens": 9,
    "completion_tokens": 12,
    "total_tokens": 21
  }
}
```

#### 3. 流式响应 Schema (Response - `stream=true`)
返回的数据格式是 `text/event-stream`，每一块内容（chunk）以 `data: ` 开头，最后以 `data: [DONE]` 结束。注意流式返回的字段是 **`delta`** 而不是 `message`。
```text
data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1694268190,"model":"your-custom-model-name", "choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1694268190,"model":"your-custom-model-name", "choices":[{"index":0,"delta":{"content":"你好"},"finish_reason":null}]}

data: [DONE]
```

---

### 第二步：使用 FastAPI 进行封装

你需要使用 `FastAPI` 作为 Web 框架，`Pydantic` 作为 Schema 校验，以及 `sse-starlette` 来实现流式输出（SSE）。

#### 1. 安装依赖
```bash
pip install fastapi uvicorn pydantic sse-starlette
```

#### 2. 完整代码样例 (`main.py`)
下面是一个完整的 FastAPI 封装样例。你只需要在代码中 **"YOUR MODEL INFERENCE LOGIC HERE"** 的地方替换为你自己模型的推理逻辑。

```python
import time
import uuid
from typing import List, Optional, Dict, Any, Union
from fastapi import FastAPI, HTTPException, Request
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel, Field
from sse_starlette.sse import EventSourceResponse

# ==========================================
# 1. 定义 OpenAI 兼容的 Pydantic Schema
# ==========================================

class ChatMessage(BaseModel):
    role: str
    content: str

class ChatCompletionRequest(BaseModel):
    model: str
    messages: List[ChatMessage]
    temperature: Optional[float] = 0.7
    top_p: Optional[float] = 1.0
    max_tokens: Optional[int] = None
    stream: Optional[bool] = False
    presence_penalty: Optional[float] = 0.0
    frequency_penalty: Optional[float] = 0.0

class ChatChoice(BaseModel):
    index: int
    message: ChatMessage
    finish_reason: Optional[str] = None

class Usage(BaseModel):
    prompt_tokens: int = 0
    completion_tokens: int = 0
    total_tokens: int = 0

class ChatCompletionResponse(BaseModel):
    id: str
    object: str = "chat.completion"
    created: int
    model: str
    choices: List[ChatChoice]
    usage: Usage

class DeltaMessage(BaseModel):
    role: Optional[str] = None
    content: Optional[str] = None

class ChatCompletionResponseStreamChoice(BaseModel):
    index: int
    delta: DeltaMessage
    finish_reason: Optional[str] = None

class ChatCompletionStreamResponse(BaseModel):
    id: str
    object: str = "chat.completion.chunk"
    created: int
    model: str
    choices: List[ChatCompletionResponseStreamChoice]

# ==========================================
# 2. FastAPI 应用初始化
# ==========================================

app = FastAPI(title="OpenAI-compatible API")

# 允许跨域，方便前端应用如 ChatGPT-Next-Web 直接调用
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# ==========================================
# 3. 核心路由与伪代码集成
# ==========================================

# 【自定义模型推理函数 - 非流式】
def generate_text_sync(messages: List[ChatMessage], max_tokens: int) -> str:
    # TODO: 替换为你自己的模型推理代码 (如 transformers.pipeline, vLLM 等)
    # 输入处理: 将 messages 转换成你模型需要的 prompt 格式
    prompt = "\n".join([f"{m.role}: {m.content}" for m in messages])
    
    # 模拟模型耗时和输出
    time.sleep(1)
    return f"这是你的自定义模型非流式回答。收到了 {len(messages)} 条消息。"

# 【自定义模型推理函数 - 流式】
def generate_text_stream(messages: List[ChatMessage], max_tokens: int):
    # TODO: 替换为你自己的流式推理代码 (使用 yield)
    sample_text = "这是你的自定义模型流式回答。我会一个字一个字地蹦出来。"
    for char in sample_text:
        time.sleep(0.1) # 模拟推理延迟
        yield char

@app.post("/v1/chat/completions")
async def chat_completions(request: ChatCompletionRequest):
    # 生成基础元数据
    request_id = f"chatcmpl-{uuid.uuid4().hex}"
    created_time = int(time.time())

    # 1. 处理流式请求 (stream=True)
    if request.stream:
        async def stream_generator():
            # 先发送第一个包含 role 的 chunk
            yield ChatCompletionStreamResponse(
                id=request_id,
                created=created_time,
                model=request.model,
                choices=[ChatCompletionResponseStreamChoice(
                    index=0,
                    delta=DeltaMessage(role="assistant"),
                    finish_reason=None
                )]
            ).model_dump_json()

            # 遍历你自定义模型的流式输出
            for chunk_text in generate_text_stream(request.messages, request.max_tokens):
                yield ChatCompletionStreamResponse(
                    id=request_id,
                    created=created_time,
                    model=request.model,
                    choices=[ChatCompletionResponseStreamChoice(
                        index=0,
                        delta=DeltaMessage(content=chunk_text),
                        finish_reason=None
                    )]
                ).model_dump_json()

            # 发送结束标志
            yield ChatCompletionStreamResponse(
                id=request_id,
                created=created_time,
                model=request.model,
                choices=[ChatCompletionResponseStreamChoice(
                    index=0,
                    delta=DeltaMessage(),
                    finish_reason="stop"
                )]
            ).model_dump_json()
            
            yield "[DONE]"

        # SSE (Server-Sent Events) 返回
        return EventSourceResponse(stream_generator(), media_type="text/event-stream")

    # 2. 处理非流式请求 (stream=False)
    else:
        # 调用你的模型进行推理
        output_text = generate_text_sync(request.messages, request.max_tokens)
        
        # 组装完整的 JSON 返回
        return ChatCompletionResponse(
            id=request_id,
            created=created_time,
            model=request.model,
            choices=[
                ChatChoice(
                    index=0,
                    message=ChatMessage(role="assistant", content=output_text),
                    finish_reason="stop"
                )
            ],
            usage=Usage(prompt_tokens=0, completion_tokens=0, total_tokens=0) # 你可以在这里加上你模型的 tokenizer 计数逻辑
        )

# 获取模型列表接口 (很多客户端需要请求此接口以确认服务存活和获取可用模型)
@app.get("/v1/models")
async def list_models():
    return {
        "object": "list",
        "data":[
            {
                "id": "my-custom-model",
                "object": "model",
                "created": int(time.time()),
                "owned_by": "my-organization"
            }
        ]
    }

if __name__ == "__main__":
    import uvicorn
    # 启动命令: python main.py
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

---

### 第三步：测试与验证

启动你的 FastAPI 应用后，它会跑在 `http://127.0.0.1:8000`。你可以直接使用官方的 `openai` Python 库来测试它，以验证它是否 100% 兼容。

#### 安装官方客户端
```bash
pip install openai
```

#### 测试脚本
```python
from openai import OpenAI

# 将 base_url 指向你刚刚用 FastAPI 启动的接口地址
client = OpenAI(
    api_key="sk-anything-you-want", # 自定义接口可以随意写，或者在 FastAPI 中加入鉴权拦截
    base_url="http://127.0.0.1:8000/v1"
)

print("=== 测试非流式请求 ===")
response = client.chat.completions.create(
    model="my-custom-model",
    messages=[{"role": "user", "content": "你好"}],
    stream=False
)
print(response.choices[0].message.content)

print("\n=== 测试流式请求 ===")
stream_response = client.chat.completions.create(
    model="my-custom-model",
    messages=[{"role": "user", "content": "请给我讲个故事"}],
    stream=True
)

for chunk in stream_response:
    if chunk.choices[0].delta.content is not None:
        print(chunk.choices[0].delta.content, end="", flush=True)
print()
```

### 开发建议与最佳实践

1. **Token 统计 (Usage)**:
   非流式返回中的 `usage` 字段对于业务场景往往很重要。你可以在内部用你所用基座模型（例如 Llama、Qwen 等）对应的 `AutoTokenizer` 对 `messages` 拼装后的字符串进行 `len(tokenizer.encode(prompt))` 计算，从而返回准确的 `prompt_tokens` 和 `completion_tokens`。
2. **鉴权 (Authentication)**:
   OpenAI 默认在 Header 中传递 `Authorization: Bearer sk-...`。可以在 FastAPI 的路由上添加 `Depends` 来提取这个 Header 并做你自己的白名单或者密钥校验。
3. **性能提升框架 (建议选用 vLLM)**:
   如果你还没写好底层推理服务，强烈建议你不要手写 `transformers` 的循环推理。直接使用 **`vLLM`** 或 **`SGLang`** 这样的高性能推理引擎。它们本身不仅推理速度极快（采用 PagedAttention），并且**原生就提供了 OpenAI 兼容的 API 启动方式** (`python -m vllm.entrypoints.openai.api_server`)，能为你省去自己写这层 FastAPI 包装的大部分精力。