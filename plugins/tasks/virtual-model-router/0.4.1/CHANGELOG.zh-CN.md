---
changelogVersion: 1
plugin: "virtual-model-router"
version: "0.4.1"
locale: "zh-CN"
---
# Changelog

## [0.4.1]

### Added

- 在一个渠道内把一个虚拟模型别名路由到多个真实上游模型，复用该渠道自己的 Base URL 和 API Key，客户端始终调用同一个稳定模型名。
- 优先级高的档位优先，同档位内按权重分流；`enabled: false` 或 `weight: 0` 可以停用某个目标而不删除配置。
- 在响应输出前按可配置的上游 HTTP 状态码切换到下一个候选，并可选对刚失败的目标做短时间的进程内冷却。
- 用 `vision: true` 标记支持图片输入的目标。含图片的请求只会路由到这些目标，纯文本模型不会再因为收到图片而返回 400。
- 当请求含图片但没有任何目标标记为支持视觉时，`imagePolicy` 决定行为：`error` 用明确信息拒绝请求，`strip` 移除图片、每条消息插入一条文本占位，然后按纯文本路由。
- `imageDetection` 决定哪些消息算作含图：`all` 扫描整个会话，追问图片时仍会到视觉模型；`latest` 只统计最后一条 user 消息并剥离更早的图片，纯文本追问会回到文本目标。
- 通过宿主协议转换器统一提供 OpenAI Chat Completions、Anthropic Messages 和 OpenAI Responses，不重复实现协议编解码。
- New API 已经为该渠道选定的真实模型名会原样直通，不会被重试进无关的虚拟组。
- 回退链最终失败时可附带轨迹，每次切换也可选发送 webhook 通知。

### Migration

- 这是首个发布版本，没有需要迁移的配置。已经使用早期本地构建的渠道行为不变：`vision` 默认 false，`imagePolicy` 默认 `error`。
