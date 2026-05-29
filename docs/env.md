# 环境变量

| 变量 | 用途 |
| --- | --- |
| `OPENAI_BASE_URL` | URL 路径 |
| `OPENAI_API_KEY` | API 密钥 |
| `OPENAI_ADMIN_KEY` | |
| `OPENAI_ORG_ID` | |
| `OPENAI_PROJECT_ID` | |
| `OPENAI_WEBHOOK_SECRET` | |
| `OPENAI_CUSTOM_HEADERS` | 请求携带的自定义头部,格式为`key:value\nkey1:value1` |

核心逻辑位于 `requestoption.go`