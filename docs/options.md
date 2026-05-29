# 请求定制化

| 范围 | 用途 |
| --- | --- |
| `BaseURL` | 请求路径 |
| `HTTPClient` | 请求的客户端 |
| `Middlewares` | 请求中间件 |
| `MaxRetries` | 重试请求次数,默认两次,如果设置为0,则不重试 |
| `Header` | 对请求头的 `Set`/`Add`/`Del` |
| `Query` | 对查询参数进行 `Set`/`Add`/`Del` |
| `Body` | 对请求体的 `Set`/`Del` |
| `ResponseBodyInfo` | 保存响应体 |
| `ResponseInfo` | 保存响应信息 |
| `RequestTimeout` | 请求超时时间 |
| `APIKey` | |
| `AdminAPIKey` | |
| `Organization` | |
| `Project` | |
| `WebhookSecret` | |

中间件

此代码由 `Stainless` 生成.

| 名称 | 功能 |
| --- | --- |
| `DebugLog` | 请求构造成功时,输出请求体,请求成功时,输出响应体 |