# 模型

`model.go`

提供对模型的 `List`/`ListAutoPaging`/`Get`/`Delete` 的能力.

返回结构:

```
Model
  ID     通常为模型名称,比如:deepseek-v4-flash
  Created 一般为空
  Object 通常为模型名称,比如:deepseek-v4-flash
  OwnedBy 模型供应商名称,比如:deepseek
```