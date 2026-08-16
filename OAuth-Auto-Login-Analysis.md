# ColudAI OAuth SSO 自动登录 / Token 刷新方案可行性分析

> 分析对象：**ColudAI API**（`https://openwebui.coludai.cn`，Open WebUI v0.11.0，OIDC SSO 登录）
> 分析日期：2026-08-17
> 依据：真实抓包数据（205 条请求）+ 官方 SSO 文档 + 前端源码静态分析 + 无头浏览器实测

---

## 1. 结论摘要（TL;DR）

| 问题 | 结论 |
|---|---|
| 能否提取"自动刷新 token"的逻辑？ | **不存在客户端可用的刷新逻辑**。两个 JWT 均为 Open WebUI 后端签发、固定有效期、无 refresh_token、无刷新接口 |
| 模拟完整登录流程是否可行？ | **可行但必须用浏览器自动化**（前端 JS 驱动跳转 + token 写入 localStorage），纯 requests 脚本无法完成 |
| 能否完全无交互自动化？ | **取决于 IdP 的 SSO 会话 cookie 是否仍有效**：有效 → 静默自动完成；失效 → 必须交互（密码/MFA） |
| 正确的目标定位 | 从"自动刷新 token"修正为 **"自动重新登录（re-login）"**，且需接受兜底人工介入 |

---

## 2. 关键证据

### 2.1 JWT 结构解码（抓包确认）

**Bearer Token**（localStorage `token`，有效期约 30 天）：
```
{"id": "[user-id]", "exp": 9999999999, "jti": "...", "iat": 9999999999}
```
**Cookie `login_token`**（有效期约 15 天）：
```
{"sub": "[sub]", "iss": "[issuer]", "iat": 9999999999, "exp": 9999999999}
```

要点：
- 两者都由 **Open WebUI 后端签发**，**不是 IdP 签发的 token**
- 均为**固定生命周期**（约 30 天 / 15 天），签发后不可延长
- `GET /api/v1/auths/` 响应中的 `token` 字段是**当前 token 的回显**（与 localStorage 中为同一个 JWT），并非刷新签发——已通过比对验证
- 抓包 205 条请求中**未出现任何 refresh_token、/refresh、token 续期类端点**

### 2.2 官方文档确认

- Open WebUI 的 OAuth 回调端点：`/oauth/{provider}/callback`（本实例为 oidc）
- **服务端会话管理**（v0.11 新特性）：IdP 的 access_token/refresh_token 加密存于数据库 `oauth_session` 表，浏览器只持有一个 httponly 的 `oauth_session_id` 会话 cookie
- **自动刷新仅发生在服务端**："If the tokens are expired or close to expiring, the system **automatically uses the stored refresh_token** to fetch new ones **from the provider** before forwarding them" —— 该刷新服务于**下游工具/MCP 服务获取 IdP token**，与客户端使用的 Open WebUI JWT **完全无关**
- 结论：客户端侧不存在"用 refresh_token 换新 JWT"的机制，**JWT 过期 = 必须重新登录**

### 2.3 登录链路实测（无头浏览器探测）

| 探测路径 | 结果 | 意义 |
|---|---|---|
| `GET /oauth/oidc/authorize` | 200 SPA（无服务端 302） | 授权跳转由**前端 JS 触发**，非服务端重定向 |
| `GET /auth`、`/auth/signin` | 200 SPA | 登录页为前端路由 |
| `POST /api/v1/auths/signin` | 前端代码中发现（email+password） | 密码登录可用 |
| `/api/v1/auths/oauth/sessions/{provider}` | 前端代码中发现（DELETE） | OAuth 会话登出端点 |
| `/oauth/clients/`、`/oauth/clients/register` | 前端代码中发现 | OAuth 2.1 授权服务器端点（MCP 工具授权用） |

实测还发现：服务器对所有静态资源强制 `content-encoding: zstd`，旧版 Chromium（<123）无法解码导致 SPA 无法渲染——**对自动化工具的浏览器版本有硬性要求**（需 Chrome 123+ / Playwright 最新版）。

### 2.4 完整 OIDC 登录链路

```
[客户端]                        [Open WebUI]                 [IdP (OIDC)]
    |  1. 访问 /auth 登录页            |                           |
    |  (前端 JS 触发)                |                           |
    |  2. GET /oauth/oidc/authorize  |                           |
    |------------------------------->|  3. 302 + state 参数       |
    |                                |-------------------------->|
    |                                |  4. IdP 登录页（密码/MFA/  |
    |                                |     SSO 会话静默通过）      |
    |                                |<--------------------------|
    |  5. 302 回调 /oauth/oidc/callback?code=...&state=...        |
    |<-----------------------------------------------------------|
    |  6. 后端验证 code（authlib 换 token）、查询/创建用户          |
    |  7. 签发 Open WebUI JWT（Bearer 约30天 + login_token cookie 约15天）|
    |  8. 302 到前端；token 由前端 JS 写入 localStorage           |
```

**第 4 步是唯一不确定性**：IdP 若保持 SSO 会话（浏览器 profile 中的 IdP cookie），第 4 步自动通过（静默登录）；否则停留在 IdP 登录页，需要交互。

---

## 3. 方案可行性判定

### 3.1 重新抓包能否提取"刷新逻辑"？

**不能提取出客户端刷新逻辑**（因为不存在）。但可以提取出完整登录链路（上面 2.4），其价值在于：
- 确认 IdP 类型与授权端点（决定自动化策略）
- 确认回调后的 token 传递方式（cookie + localStorage）
- 确认需要持久化的会话状态

### 3.2 自动化程度判断

| 场景 | 自动化 | 说明 |
|---|---|---|
| IdP SSO 会话有效（浏览器 profile 带 IdP cookie） | ✅ 完全自动 | 授权码流程静默完成，脚本只需等待回调 |
| IdP SSO 会话失效 | ⚠️ 半自动 | 需要输入密码/MFA，或由用户手动完成一次登录 |
| 纯 requests 脚本 | ❌ 不可行 | 跳转由前端 JS 驱动；回调后 token 存 localStorage 需 JS 执行；还有 zstd 编码问题 |

### 3.3 需要持久化的会话状态

| 状态 | 存储位置 | 用途 | 生命周期 |
|---|---|---|---|
| Bearer Token | 浏览器 localStorage | 所有 API 请求认证 | 约 30 天 |
| `login_token` Cookie | 浏览器 cookie jar | Open WebUI 会话维持 | 约 15 天 |
| `oauth_session_id` Cookie（httponly） | 浏览器 cookie jar | Open WebUI 服务端会话索引（IdP token 访问） | 跟随会话 |
| IdP SSO Session Cookie | 浏览器 profile | **静默重登录的关键**（第 4 步） | 由 IdP 决定（通常数天~数月） |
| OAuth state 参数 | 临时 | CSRF 防护（授权码流程内） | 单次流程 |

### 3.4 关键风险

1. **浏览器 profile 依赖**：自动化脚本若用全新 profile，IdP cookie 为空 → 必然停在登录页 → 需人工。**必须复用**日常浏览器 profile（或专门维护一个"登录保鲜" profile）
2. **zstd 编码**：Playwright 需 ≥1.44（Chromium 123+）；或请求头强制 `Accept-Encoding: gzip`（实测本实例**忽略**该请求头，仍回 zstd——规避无效）
3. **登出副作用**：测试登出流程会删除 `login_token`/`oauth_session_id`，若重登录失败则**直接丢失会话**，务必先保存旧凭据

---

## 4. Token 刷新策略建议

**结论：无需（也无法）实现 JWT 主动刷新，采用"过期前自动重登录 + 过期兜底"策略。**

```
┌─────────────────────────────────────────────────────────┐
│  JWT 生命周期管理（推荐实现）                            │
│                                                         │
│  1. 每次运行测试前：解码 config.json 中 token 的 exp     │
│  2. 剩余有效期 > 7 天   → 直接使用（无需任何动作）       │
│  3. 剩余有效期 ≤ 7 天   → 触发自动重登录（浏览器复用     │
│                            IdP profile，静默完成）       │
│  4. 重登录成功           → 新 token 写回 config.json     │
│  5. 重登录失败（IdP 交互）→ 提示人工介入；期间旧 token   │
│                            仍可用（≤30 天），不阻塞      │
└─────────────────────────────────────────────────────────┘
```

**✅ API Key 方案（已实测验证）**：

- 管理员开放 API Key 后实测验证
- **实测结果**：仅凭 `Authorization: Bearer sk-...`（无需 Cookie、无需 JWT），全部接口返回 200
- **意义**：API Key 可完全替代 JWT 用于自动化，**彻底摆脱 token 续期问题**，本分析中的 OIDC 自动重登录方案仅作为无 API Key 时的备选
- ⚠️ API Key 泄露等同账号泄露，请妥善保管

---

## 5. 结论

1. **方案目标应修正**：不是"提取自动刷新 token 的逻辑"（不存在），而是"实现自动重新登录"（JWT 过期前用浏览器复用 IdP 会话静默重登录）
2. **技术路线**：Playwright（复用带 IdP cookie 的浏览器 profile）→ 触发 `/auth` 登录流程 → 等待回调 → 从 localStorage 提取新 token + 更新 cookie → 写回配置文件 → 自检
3. **可完全自动化的前提**：IdP SSO 会话保持有效；否则需人工兜底（这是 SSO 架构的固有限制，任何脚本都无法绕过密码/MFA）
4. **✅ 现行最优解（已落地）**：使用管理员签发的 **API Key**（`sk-` 前缀）直接认证——实测仅凭 Key 即可完成全部 API 调用，无需关心 JWT 有效期；OIDC 重登录流程降级为备选方案

配套脚本框架见 [tests/oidc_auto_login.py](https://github.com/SRInternet/ColudAI-API/blob/main/tests/oidc_auto_login.py)。