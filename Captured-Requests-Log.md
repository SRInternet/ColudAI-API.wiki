# 全量抓包记录

> 抓包时间：2026-08-17
> 请求总数：**205 条**（页面首次加载 183 条 + 发送聊天消息后新增 22 条）
> 相关文档：[API-Documentation](API-Documentation)、[API-Key-Guide](API-Key-Guide)

## 1. 请求统计

| 类别 | 数量 |
|---|---|
| 静态资源（JS/CSS/字体/图片） | 148 |
| API 请求（GET） | 36 |
| API 请求（POST） | 2 |
| 失败（304 Not Modified） | 6 |
| 成功（200） | 199 |

## 2. API 请求明细

### 首次页面加载

| 方法 | URL | 说明 |
|---|---|---|
| GET | `/api/config` | 系统配置 |
| GET | `/api/v1/auths/` | 用户信息 |
| GET | `/api/models?` | 模型列表 |
| GET | `/api/v1/chats/?page=1` | 会话列表 |
| GET | `/api/v1/chats/pinned` | 置顶会话 |
| GET | `/api/v1/folders/` | 文件夹 |
| GET | `/api/v1/folders/shared` | 共享文件夹 |
| GET | `/api/v1/tools/` | 工具列表 |
| GET | `/api/v1/functions/` | 函数列表 |
| GET | `/api/v1/skills/` | 技能列表 |
| GET | `/api/v1/terminals/` | 终端列表 |
| GET | `/api/v1/memories/` | 用户记忆 |
| GET | `/api/v1/users/user/settings` | 用户设置 |
| GET | `/api/v1/users/user/info` | 用户信息 |
| GET | `/api/v1/configs/banners` | 横幅列表 |
| GET | `/api/version` | 版本 |
| GET | `/api/v1/models/model/profile/image` | 模型头像 |
| POST | `/api/v1/auths/update/timezone` | 更新时区 |

### 聊天消息发送

| 方法 | URL | 说明 |
|---|---|---|
| POST | `/api/chat/completions` | 聊天补全（SSE 流式） |

## 3. 认证凭证

- **Bearer Token**：JWT（有效期约 30 天），存于浏览器 localStorage `token`
- **Cookie**：`login_token` JWT（有效期约 15 天），用于会话维持
- **API Key**：`sk-` 前缀，管理员签发，无固定有效期（推荐用于自动化）