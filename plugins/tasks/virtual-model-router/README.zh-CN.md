# 虚拟模型路由

在一个渠道内，把一个对外模型名路由到多个真实上游模型，支持优先级、权重、按状态码回退和图片能力感知。

## 解决什么问题

New API 自带的模型重定向只能一对一，渠道级负载均衡又只按渠道分流。当多个模型共用同一个供应商、同一个 Base URL 和 API Key 时，没法把一个对外模型名分散到多个上游，也没法跳过处理不了当前请求的目标。

这个插件在渠道内部补上这一层：客户端始终调用一个稳定别名，由插件按请求挑选真实上游模型。

## 渠道配置

- 新建一个 **虚拟模型路由** 类型的插件渠道。
- 填入供应商的 Base URL 和 API Key，组内所有目标共用。
- 在渠道的模型列表里加入要对外暴露的别名，例如 `auto-code`。不要给这个别名配置模型重定向。
- 打开渠道的插件设置，每个上游模型加一行：别名、上游模型名、优先级、权重、是否支持图片。

## 配置示例

可视化表格和 JSON 编辑共用同一份路由，填任意一边即可。

```json
{
  "editorMode": "table",
  "routes": [
    { "alias": "auto-code", "name": "gpt-4o",      "priority": 10, "weight": 30, "vision": true },
    { "alias": "auto-code", "name": "deepseek-v3", "priority": 10, "weight": 70 },
    { "alias": "auto-code", "name": "qwen-max",    "priority": 5,  "weight": 100 }
  ],
  "imagePolicy": "error",
  "imageDetection": "all"
}
```

等价的 JSON 分组写法：

```json
{
  "groups": {
    "auto-code": {
      "models": [
        { "name": "gpt-4o",      "priority": 10, "weight": 30, "vision": true },
        { "name": "deepseek-v3", "priority": 10, "weight": 70 }
      ],
      "imagePolicy": "strip"
    }
  }
}
```

## 路由规则

- 先看最高优先级档位，档位内按权重随机。
- `enabled: false` 或 `weight: 0` 可以停用某个目标，但保留它的配置行。
- 含图片的请求只会路由到标记了 `vision: true` 的目标。
- New API 已经为本渠道选定的真实模型名会原样直通，不会被重试进虚拟组。

## 图片处理

| 配置 | 取值 | 行为 |
| --- | --- | --- |
| `vision`（每个目标） | `true` / `false` | 标记该目标可接收图片，默认 false |
| `imagePolicy` | `error` | 请求含图片但没有视觉目标时，直接拒绝并给出明确错误 |
| `imagePolicy` | `strip` | 移除图片部分，每条消息插入一条文本占位，按纯文本继续请求 |
| `imageDetection` | `all` | 扫描整个会话，贴过图的会话持续使用视觉模型 |
| `imageDetection` | `latest` | 只统计最后一条用户消息，并剥离更早轮次的图片，纯文本追问回到文本模型 |

`strip` 和 `latest` 都是有损的：被移除的图片模型看不到。

## 回退

- `fallbackStatuses`：在响应输出前触发切换的上游 HTTP 状态码，默认 `429, 502, 503, 504`。
- `maxRetries`：一个请求最多尝试几个目标，默认 1。
- `cooldownSeconds`：可选，对刚失败的目标做短暂冷却，仅当前进程有效。
- `400` / `422` 且错误信息明确提到图片或视觉能力时，会切换一次，但只切到其他视觉目标；其余客户端错误仍然直接返回。
- `fallbackTraceEnabled`：整条回退链失败时，在错误信息末尾追加 `vmr_fallback` 摘要。
- `fallbackWebhookUrl`：宿主对 provider 插件开放 `utils.fetch` 时，每次回退发送一次 GET 通知。

## 限制

- 目标必须共用渠道的 Base URL 和 API Key，不支持跨渠道路由。
- 回退会重放原始请求体，超过 `maxReplayBytes`（默认 32KB）的请求不会重放；`strip` 因剥离后体积很小，不受影响。
- 冷却是进程内尽力而为，不跨实例、不跨重启共享。
- 计费和结算仍由 New API 负责，本插件不改变计费。

## 权限说明

插件不读取渠道密钥，路由过程中不自行发起网络请求，也不保存请求体。它只改写模型名；在配置了 `strip` 时，额外移除请求体中的图片部分。
