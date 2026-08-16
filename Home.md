# ColudAI API Wiki

欢迎访问 **ColudAI API**（`https://openwebui.coludai.cn`）的 Wiki 文档。
本文档基于真实抓包与实测编写，区别于通用 Open WebUI 文档——所有内容均针对 ColudAI 实例。

## 快速导航

| 文档 | 说明 |
|---|---|
| [API-Key-Guide](API-Key-Guide) | **API Key 方式**完整接口指南（推荐）— 含 20 项接口、流式对话、Function Calling |
| [API-Documentation](API-Documentation) | 浏览器会话（JWT + Cookie）方式接口文档 |
| [OAuth-Auto-Login-Analysis](OAuth-Auto-Login-Analysis) | OAuth SSO 自动登录 / Token 刷新方案可行性分析 |
| [Captured-Requests-Log](Captured-Requests-Log) | 全量抓包记录（205 条请求明细） |

## 环境概览

| 项目 | 值 |
|---|---|
| API Endpoint | `https://openwebui.coludai.cn` |
| 服务版本 | Open WebUI v0.11.0 |
| 部署类型 | SvelteKit SPA + FastAPI 后端 + Nginx 反代（HTTP/3 QUIC，响应压缩 zstd） |
| 认证方式 | API Key（推荐）/ JWT (Bearer Token + Cookie) |
| 登录方式 | OIDC SSO（provider: SSO，auto_redirect: true）+ 密码登录 |
| 代码仓库 | [tests/](https://github.com/SRInternet/ColudAI-API/tree/main/tests) — 测试用例、交互式 MVP、OIDC 重登录脚本 |

## 快速链接

- [测试用例：test_openwebui_api.py](https://github.com/SRInternet/ColudAI-API/blob/main/tests/test_openwebui_api.py) — 21 项接口全自动验证
- [交互式 MVP：mvp_chat.py](https://github.com/SRInternet/ColudAI-API/blob/main/tests/mvp_chat.py) — 模型选择 + 流式对话 + Function Call
- [OIDC 重登录：oidc_auto_login.py](https://github.com/SRInternet/ColudAI-API/blob/main/tests/oidc_auto_login.py) — JWT 到期自动重登录框架