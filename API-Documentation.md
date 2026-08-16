# ColudAI API 文档（浏览器会话方式）

> **定位**：本文档是 **ColudAI API**（`https://openwebui.coludai.cn`）的浏览器会话方式接口文档。
> 使用 **API Key（`sk-` 前缀，推荐）** 请参阅专用文档：[API-Key-Guide](API-Key-Guide)（含 Function Calling 实现指南、模型列表、ColudAI 专有配置）。
> 服务版本：Open WebUI v0.11.0

---

## 1. 环境信息

| 项目 | 值 |
|---|---|
| API Endpoint | `https://openwebui.coludai.cn` |
| 服务版本 | `0.11.0` |
| 部署类型 | Open WebUI（SvelteKit SPA，Nginx 反代，支持 HTTP/3 QUIC，响应压缩 **zstd**） |
| 认证方式 | JWT（Bearer Token + Cookie `login_token`）或 API Key（`sk-` 前缀） |
| 登录方式 | OAuth SSO（provider: oidc，auto_redirect: true）+ 密码登录 |

### 1.1 认证信息

> 两种认证方式均可用：**API Key**（推荐自动化使用）与 **JWT Bearer Token**（浏览器登录会话）。

**Bearer Token**（存于浏览器 localStorage `token` 键，接口请求头使用）：

```
eyJhbGciOiJIUzI1NiJ9.example-jwt-payload.signature
```

JWT Payload 示例：`{"id": "[user-id]", "exp": 9999999999, "jti": "[jti]", "iat": 9999999999}`

**Cookie**：

```
login_token=eyJhbGciOiJIUzI1NiJ9.example-cookie-payload.signature
```

JWT Payload 示例：`{"sub": "[sub]", "iss": "[issuer]", "iat": 9999999999, "exp": 9999999999}`

**API Key**：

```
sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

> ⚠️ 正式使用请申请长期 Key 并通过环境变量 `OPENWEBUI_API_KEY` 注入。

**当前用户信息**（`GET /api/v1/auths/` 返回）：

| 字段 | 值 |
|---|---|
| id | `[user-id]` |
| name | `[用户名称]` |
| email | `[user@example.com]` |
| role | `user` |
| profile_image_url | `/user.png` |
| token_type | `Bearer` |

> ⚠️ 安全提示：测试代码支持通过环境变量注入认证信息，避免硬编码。

### 1.2 通用请求头

**方式 A（API Key，推荐，已验证）**：

```
Authorization: Bearer sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

**方式 B（JWT 浏览器会话）**：

```
Authorization: Bearer <BearerToken>
Cookie: login_token=<CookieToken>
```

---

## 2. 接口总览（20 项）

| # | 方法 | 路径 | 认证 | 说明 |
|---|---|---|---|---|
| 1 | GET | `/api/config` | 无需认证 | 系统配置 |
| 2 | GET | `/api/version` | 无需认证 | 版本信息 |
| 3 | GET | `/api/v1/auths/` | Bearer / API Key | 用户身份（自检） |
| 4 | POST | `/api/v1/auths/update/timezone` | Bearer / API Key | 更新时区 |
| 5 | GET | `/api/v1/users/user/settings` | Bearer / API Key | 用户设置 |
| 6 | GET | `/api/v1/users/user/info` | Bearer / API Key | 用户信息 |
| 7 | GET | `/api/v1/configs/banners` | Bearer / API Key | 公告横幅 |
| 8 | GET | `/api/models?` | Bearer / API Key | 模型列表 |
| 9 | GET | `/api/v1/models/model/profile/image` | Bearer / API Key | 模型头像 |
| 10 | GET | `/api/v1/chats/?page=1` | Bearer / API Key | 会话列表 |
| 11 | GET | `/api/v1/chats/pinned` | Bearer / API Key | 置顶会话 |
| 12 | GET | `/api/v1/chats/{chat_id}` | Bearer / API Key | 会话详情 |
| 13 | POST | `/api/chat/completions` | Bearer / API Key | 聊天补全（SSE） |
| 14 | GET | `/api/v1/folders/` | Bearer / API Key | 文件夹 |
| 15 | GET | `/api/v1/folders/shared` | Bearer / API Key | 共享文件夹 |
| 16 | GET | `/api/v1/tools/` | Bearer / API Key | 工具 |
| 17 | GET | `/api/v1/functions/` | Bearer / API Key | 函数 |
| 18 | GET | `/api/v1/skills/` | Bearer / API Key | 技能 |
| 19 | GET | `/api/v1/terminals/` | Bearer / API Key | 终端 |
| 20 | GET | `/api/v1/memories/` | Bearer / API Key | 用户记忆 |

## 3. 各接口详情

### 3.1 GET /api/config

系统公共配置，无需认证。

响应示例：`{"status": true, "version": "0.11.0", ...}`

### 3.2 GET /api/version

版本信息，无需认证。

响应：`{"version": "0.11.0"}`

### 3.3 认证用户接口

| 接口 | 请求方式 | 响应说明 |
|---|---|---|
| `GET /api/v1/auths/` | GET | 当前用户身份信息 |
| `POST /api/v1/auths/update/timezone` | POST `{"timezone":"Asia/Shanghai"}` | 更新用户时区 |

### 3.4 用户信息

| 接口 | 说明 |
|---|---|
| `GET /api/v1/users/user/settings` | 用户个性化设置 |
| `GET /api/v1/users/user/info` | 用户账号信息 |

### 3.5 模型

### 3.6 聊天会话

### 3.7 聊天补全

详见 [API-Key-Guide](API-Key-Guide) 第 3.2 节（流式对话）和第 4 章（Function Calling）。

### 3.8 工作区资源

包括：`/api/v1/folders/`、`/api/v1/tools/`、`/api/v1/functions/`、`/api/v1/skills/`、`/api/v1/terminals/`、`/api/v1/memories/`

---

## 4. 验证记录

- API Key 实测 4 接口全部 200（`auths/`、`models?`、`chats/`、`chat/completions` SSE）
- 测试用例 `test_openwebui_api.py` 21/21 通过（三种认证模式均支持）
- 详见：[API-Key-Guide 快速开始](API-Key-Guide#5)

---

## 5. 配套资源

- API Key 方式文档（含 Function Calling）：[API-Key-Guide](API-Key-Guide)
- 全量抓包记录：[Captured-Requests-Log](Captured-Requests-Log)
- OAuth SSO 登录分析：[OAuth-Auto-Login-Analysis](OAuth-Auto-Login-Analysis)
- 自动化测试：[tests/test_openwebui_api.py](https://github.com/SRInternet/ColudAI-API/blob/main/tests/test_openwebui_api.py)
- 交互式 MVP：[tests/mvp_chat.py](https://github.com/SRInternet/ColudAI-API/blob/main/tests/mvp_chat.py)