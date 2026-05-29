# 文本生成

从 `ChatService` -> `ChatCompletionService` -> `ChatCompletionMessageService`
构成一套完成的文本生成服务.

请求入口:

`client.Chat.Completions.New` 来发起请求.

请求参数:

```
ChatCompletionNewParams
    Messages
    Model
    FrequencyPenalty
    Logprobs
    MaxCompletionTokens
    MaxTokens
    N
    PresencePenalty
    Seed
```