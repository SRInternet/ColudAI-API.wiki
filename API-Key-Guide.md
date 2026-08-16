# ColudAI API Key 接口指南

> **定位**：本文档是 **ColudAI API**（`https://openwebui.coludai.cn`）的专用调用指南，通过 API Key（`sk-` 前缀）认证全部接口。
> 本文档不同于通用 Open WebUI 文档——所有配置、模型列表、实测数据和代码示例均基于 **ColudAI** 实际环境。
> 浏览器会话（JWT + Cookie）方式见 [API-Documentation](API-Documentation)。
> 服务版本：Open WebUI v0.11.0 · 全部 20 个接口均已用 API Key 实测通过

---

## 1. 概述

### 1.1 两种请求方式对照

| 维度 | API Key（推荐）✅ | JWT + Cookie（浏览器会话） |
|---|---|---|
| 认证头 | `Authorization: Bearer sk-xxx` | `Authorization: Bearer <JWT>` + `Cookie: login_token=...` |
| 有效期 | 由管理员签发，无固定过期（长期/临时） | JWT 约 30 天 / Cookie 约 15 天，过期需重新登录 |
| 获取方式 | 管理员在 Admin 面板创建 | OIDC SSO 登录（ColudAI 使用 OIDC provider "SSO"）后浏览器自动持有 |
| 适用场景 | 脚本、CLI、自动化、第三方服务 | 浏览器交互 |
| 需要 Cookie | 否 | 是 |
| 自动化友好度 | ★★★★★（零维护） | ★★（需 OIDC 重登录） |

> **两种方式权限完全一致**（同一用户身份，可调用相同接口）。

### 1.2 ColudAI 实例专有配置

**API Endpoint**：
```
https://openwebui.coludai.cn
```

**认证配置**（写入 `tests/config.json`）：

```json
{
  "base_url": "https://openwebui.coludai.cn",
  "auth": {
    "api_key": "sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  },
  "default_model": "claude-haiku-4-5"
}
```

> `api_key` 由管理员签发，请替换为你的实际 Key。正式使用建议通过环境变量 `OPENWEBUI_API_KEY` 注入，避免硬编码。

**环境变量注入**：
```bash
export OPENWEBUI_BASE_URL="https://openwebui.coludai.cn"
export OPENWEBUI_API_KEY="sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```

### 1.3 通用请求头

```
Authorization: Bearer sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Accept: application/json                (普通接口)
Accept: text/event-stream               (流式对话)
Content-Type: application/json          (POST 请求)
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/148.0 Safari/537.36
```

---

## 2. 接口速查表（全部实测通过）

| # | 方法 | 路径 | 说明 |
|---|---|---|---|
| 1 | GET | `/api/config` | 系统配置（无需认证） |
| 2 | GET | `/api/version` | 版本信息（无需认证） |
| 3 | GET | `/api/v1/auths/` | 当前用户信息 |
| 4 | POST | `/api/v1/auths/update/timezone` | 更新用户时区 |
| 5 | GET | `/api/v1/users/user/settings` | 用户设置 |
| 6 | GET | `/api/v1/users/user/info` | 用户信息 |
| 7 | GET | `/api/v1/configs/banners` | 公告横幅列表 |
| 8 | GET | `/api/models?` | **模型列表**（对话前必查） |
| 9 | GET | `/api/v1/models/model/profile/image` | 模型头像 |
| 10 | GET | `/api/v1/chats/?page=1` | 会话列表 |
| 11 | GET | `/api/v1/chats/pinned` | 置顶会话 |
| 12 | GET | `/api/v1/chats/{chat_id}` | 会话详情 |
| 13 | POST | `/api/chat/completions` | **聊天补全（流式/非流式，支持 tools）** |
| 14 | GET | `/api/v1/folders/` | 文件夹列表 |
| 15 | GET | `/api/v1/folders/shared` | 共享文件夹 |
| 16 | GET | `/api/v1/tools/` | 工具列表 |
| 17 | GET | `/api/v1/functions/` | 函数列表 |
| 18 | GET | `/api/v1/skills/` | 技能列表 |
| 19 | GET | `/api/v1/terminals/` | 终端列表 |
| 20 | GET | `/api/v1/memories/` | 用户记忆 |

---

## 3. 核心接口详解

### 3.1 获取模型列表

```
GET https://openwebui.coludai.cn/api/models?
Authorization: Bearer sk-...
```

**ColudAI 当前可用模型**（共 12 个，2026-08-17 实测）：

| 模型 ID | 类型 | 能力特征 |
|---|---|---|
| `claude-haiku-4-5` | 外部 | vision, web_search, builtin_tools, code_interpreter ✅ **默认模型** |
| `gpt-oss:20b` | 外部 | vision, web_search, builtin_tools, code_interpreter ✅ **支持 Function Call** |
| `gpt-5-5` | 外部 | vision, web_search, builtin_tools, code_interpreter |
| `gpt-5-5-mini` | 外部 | vision, web_search, builtin_tools, code_interpreter |
| `gpt-5-6` | 外部 | vision, web_search, builtin_tools, code_interpreter |
| `gpt-5-6-mini` | 外部 | vision, web_search, builtin_tools, code_interpreter |
| `SAI-Coder` | 外部 | builtin_tools, code_interpreter（无 vision/web_search） |
| `SAI-L7` | 外部 | builtin_tools, code_interpreter（无 vision/web_search） |
| `JXW67/TGAI_NB:0.86b` | Ollama | 基础能力，无特殊工具支持，0.86B 轻量模型 |
| `qwen3.5:0.8b-mlx` | Ollama | vision, web_search, builtin_tools, code_interpreter |
| `modelscope.cn/bartowski/Qwen_Qwen3.5-0.8B-GGUF:latest` | Ollama | vision, web_search, builtin_tools, code_interpreter |
| `hf.co/lemonbucket/yuwen-v3:Q4_K_M` | Ollama | builtin_tools, code_interpreter（无 vision/web_search） |

> 对话时 `model` 字段填上表"模型 ID"。建议从 `GET /api/models?` 实时获取最新列表。默认模型为 `claude-haiku-4-5`。

响应结构：

```json
{
  "data": [
    {
      "id": "claude-haiku-4-5",
      "object": "model",
      "owned_by": "openai",
      "connection_type": "external",
      "info": {
        "name": "claude-haiku-4-5",
        "meta": {
          "capabilities": {
            "vision": true, "file_upload": true, "web_search": true,
            "code_interpreter": true, "builtin_tools": true
          }
        }
      }
    }
  ]
}
```

### 3.2 流式对话（SSE）

```
POST https://openwebui.coludai.cn/api/chat/completions
Authorization: Bearer sk-...
Content-Type: application/json
Accept: text/event-stream
```

请求体：

```json
{
  "model": "claude-haiku-4-5",
  "messages": [
    { "role": "user", "content": "你好" }
  ],
  "stream": true
}
```

响应（SSE 流，每行 `data: {...}`，末尾 `data: [DONE]`）：

```
data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk",
       "choices":[{"index":0,"delta":{"role":"assistant"},"finish_reason":null}]}

data: {"id":"chatcmpl-xxx",...,
       "choices":[{"index":0,"delta":{"content":"你好！我是AI助手..."},"finish_reason":null}]}

data: {"id":"chatcmpl-xxx",...,
       "choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

**上下文维护**：`messages` 数组保存完整对话历史（user/assistant 交替），每次请求携带全部历史：

```json
{
  "model": "claude-haiku-4-5",
  "messages": [
    { "role": "user", "content": "我叫小明" },
    { "role": "assistant", "content": "你好小明！" },
    { "role": "user", "content": "我叫什么名字？" }
  ],
  "stream": true
}
```

### 3.3 非流式对话

`"stream": false` 时返回完整 JSON（`choices[0].message.content`），**Function Call 轮次建议使用此模式**（见第 4 章）。

---

## 4. Function Calling 实现指南 ⭐

### 4.1 ColudAI 模型支持矩阵（实测，2026-08-17）

| 模型 | Function Call | 实测结果 |
|---|---|---|
| `gpt-oss:20b` | ✅ 支持 | 完整闭环验证：模型返回 `tool_calls` → 执行工具 → 模型基于结果回答 |
| `claude-haiku-4-5` | ❌ 不支持 | 收到 tools 参数但直接文本回答，不返回 `tool_calls` |
| `gpt-5-6` / `gpt-5-6-mini` | ❌ 不支持 | 同上 |
| `SAI-Coder` / `SAI-L7` | ⚠️ 未实测 | 未进行 tools 参数验证 |

> 结论：**Function Call 能力取决于所选模型**。目前 ColudAI 实例中 `gpt-oss:20b` 是已验证可用的工具调用模型。Open WebUI 对上游模型按 OpenAI 兼容协议透传 `tools` 参数。

### 4.2 实现原理（时序）

```
客户端                          Open WebUI 后端                    大模型
  │ 1. POST messages + tools      │                                │
  │------------------------------>│------------------------------->│
  │ 2. 流式/非流式响应             │ 模型判断需要工具 → 返回        │
  │    tool_calls（不返回正文）    │ tool_calls[name, arguments]    │
  │<------------------------------│<-------------------------------│
  │ 3. 客户端执行本地函数           │                                │
  │    得到结果（如天气数据）       │                                │
  │ 4. POST 追加 assistant(tool_calls) + tool(结果) 两条消息         │
  │------------------------------>│------------------------------->│
  │ 5. 模型基于工具结果生成最终回答 │                                │
  │<------------------------------│<-------------------------------│
```

### 4.3 请求格式（两轮调用）

**第 1 轮：定义工具，触发调用**

```json
{
  "model": "gpt-oss:20b",
  "stream": false,
  "messages": [{"role": "user", "content": "北京天气怎么样？请调用工具"}],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "查询指定城市的当前天气",
        "parameters": {
          "type": "object",
          "properties": {
            "city": {"type": "string", "description": "城市名称"}
          },
          "required": ["city"]
        }
      }
    }
  ],
  "tool_choice": "auto"
}
```

响应：`choices[0].message.tool_calls`：

```json
[
  {
    "id": "call_hvn9f109",
    "type": "function",
    "function": {
      "name": "get_weather",
      "arguments": "{\"city\":\"北京\"}"
    }
  }
]
```

**第 2 轮：携带工具结果，获得最终回答**

追加两条消息后再次请求（**其余参数不变**）：

```json
{
  "model": "gpt-oss:20b",
  "stream": false,
  "messages": [
    { "role": "user", "content": "北京天气怎么样？请调用工具" },
    {
      "role": "assistant",
      "tool_calls": [
        {
          "id": "call_hvn9f109",
          "type": "function",
          "function": { "name": "get_weather", "arguments": "{\"city\":\"北京\"}" }
        }
      ]
    },
    {
      "role": "tool",
      "tool_call_id": "call_hvn9f109",
      "content": "{\"city\":\"北京\",\"weather\":\"晴\",\"temp\":28}"
    }
  ],
  "tools": [ "同第 1 轮" ],
  "tool_choice": "auto"
}
```

响应：`choices[0].message.content` = "北京今天天气晴朗，温度约 28 ℃…"

### 4.4 关键规则（ColudAI 实测经验）

1. **检测轮建议非流式**：`stream: false` 时 `message.tool_calls` 直接完整返回；流式模式需自行聚合增量 `delta.tool_calls`（按 `index` 拼接），且 ColudAI 实例流式下工具闭环不稳定，**推荐工具轮次统一用非流式**，普通对话仍可流式
2. **参数即 JSON 字符串**：`arguments` 是字符串，需 `json.loads` 解析后调用本地函数
3. **闭环消息必须成对**：`role: assistant`（含 `tool_calls`，注意 `content` 字段省略）+ `role: tool`（`tool_call_id` 与上轮 `id` 一致）
4. **可多轮工具调用**：若第 2 轮仍返回 `tool_calls`（如连锁查询），重复"执行工具 → 追加消息 → 再请求"直到出现正文
5. **`tool_choice`**：`"auto"`（模型自主决定，推荐）；也可强制指定 `{"type":"function","function":{"name":"get_weather"}}` 或 `"required"`
6. **模型差异**：ColudAI 中仅 `gpt-oss:20b` 已验证支持 tools；新模型接入前先用最小用例验证
7. **⚠️ 禁用内置工具**：Open WebUI 0.11 会在请求时自动附加其内置工具（如 `tool_weather_newline`）。**请在请求体中显式添加 `"builtin_tools": []`**（实测有效）；同时客户端需对未知工具名兜底（把 `role: tool` 结果设为"工具不可用"告知模型继续），并限制工具闭环最大轮数（如 6 轮）防死循环
8. **实测结论**：`builtin_tools: []` 禁用后，`gpt-oss:20b` 可稳定选择自定义 `get_weather`（但模型行为仍有小概率随机性，兜底逻辑必须保留）

---

## 5. 快速开始（Python 最小示例 — ColudAI 环境可用）

```python
import json
import requests

# === ColudAI API 配置（替换 API_KEY 为实际值即可直接运行） ===
BASE_URL = "https://openwebui.coludai.cn"
API_KEY = "sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
DEFAULT_MODEL = "claude-haiku-4-5"

def chat_stream(messages, model=DEFAULT_MODEL):
    """SSE 流式对话，返回完整回答文本。"""
    r = requests.post(
        f"{BASE_URL}/api/chat/completions",
        headers={"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json",
                 "Accept": "text/event-stream"},
        json={"model": model, "messages": messages, "stream": True},
        timeout=120, stream=True,
    )
    r.raise_for_status()
    answer = ""
    for line in r.iter_lines(decode_unicode=True):
        if not line or not line.startswith("data: "):
            continue
        payload = line[6:]
        if payload == "[DONE]":
            break
        delta = json.loads(payload)["choices"][0]["delta"]
        answer += delta.get("content", "")
    return answer

if __name__ == "__main__":
    history = [{"role": "user", "content": "你好，请用一句话介绍你自己"}]
    print("AI:", chat_stream(history))
```

> 完整 MVP（模型选择 + 上下文对话 + 流式 + Function Call）见 [tests/mvp_chat.py](https://github.com/SRInternet/ColudAI-API/blob/main/tests/mvp_chat.py)，支持 ColudAI 全部 12 个模型，使用 `tests/config.json` 中的 base_url。

---

## 6. ColudAI 实例特殊说明

### 与通用 Open WebUI 的差异

| 特性 | ColudAI 实例 | 标准 Open WebUI |
|---|---|---|
| 部署地址 | `https://openwebui.coludai.cn` | 用户自建地址 |
| 登录方式 | OIDC SSO（provider: "SSO"，auto_redirect: true）+ 密码登录 | 取决于配置 |
| 响应压缩 | **强制 zstd**（`content-encoding: zstd`，忽略 `Accept-Encoding: gzip`） | 通常 gzip（可配置） |
| HTTP 版本 | **HTTP/3 QUIC** | 取决于 Nginx 配置 |
| 内置工具 | `tool_weather_newline` 等（需 `builtin_tools: []` 禁用） | 取决于版本和配置 |
| API Key 认证 | 管理员签发，已验证全部接口 | 取决于管理员是否开启 |

### 已知问题与适配建议

1. **zstd 压缩**：Playwright 自动化时需使用系统 Chrome 123+ 或 Playwright ≥1.44，旧版 Chromium 无法解码 zstd → SPA 页面空白。纯 API Key 调用（requests）无此问题。
2. **SPA 404 兜底**：所有不存在的路径返回 200 HTML（SvelteKit SPA 行为），检测时需根据 content-type 判断而非状态码。
3. **SSE 流中断**：上游模型偶尔中断 SSE 流，客户端需做好部分内容接收和续问容错。

---

## 7. 常见错误

| 状态码 | 含义 | 处理 |
|---|---|---|
| 200+HTML | SPA 404 兜底 | 非 API 路径，核对接口速查表 |
| 401 | Key 无效/已吊销 | 检查 Key 或向管理员重新申请 |
| 403 | 无权限（角色受限） | 联系管理员调整角色 |
| 429 | 频率限制 | 退避重试（建议指数退避） |
| 500/502 | 服务端/上游模型异常 | 重试或换模型 |
| SSE 流中断 | 上游模型中断 | 使用已收到的内容，可续问 |

## 8. 配套资源

- 完整抓包记录：[Captured-Requests-Log](Captured-Requests-Log)（205 条请求，ColudAI 环境实测）
- JWT/Cookie 方式文档：[API-Documentation](API-Documentation)
- 自动化测试：[tests/test_openwebui_api.py](https://github.com/SRInternet/ColudAI-API/blob/main/tests/test_openwebui_api.py)（21/21 通过）
- 交互式 MVP：[tests/mvp_chat.py](https://github.com/SRInternet/ColudAI-API/blob/main/tests/mvp_chat.py)（模型选择 + 流式 + Function Call）
- OAuth 分析：[OAuth-Auto-Login-Analysis](OAuth-Auto-Login-Analysis)