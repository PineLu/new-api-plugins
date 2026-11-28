---
translations:
  zh-CN: README.zh-CN.md
---
# Virtual Model Router

Routes one model name to several real upstream models inside a single channel, with priority, weights, status-based failover and image-aware selection.

## What it solves

New API's model redirection maps one client model to one upstream model, and its channel load balancing works at channel level. When several models sit behind the same provider, Base URL and API key, there is no built-in way to spread one client model name across them or to skip a target that cannot handle the request.

This plugin adds that layer inside the channel: clients keep calling a stable alias, and the plugin picks the real upstream model per request.

## Channel setup

- Create a channel of type **Virtual Model Router** (task plugin).
- Enter the provider Base URL and API key. Every target in the group shares them.
- In the channel model list, add the virtual alias you want clients to call, for example `auto-code`. Do not add model redirection for that alias.
- Open the channel's plugin settings and add one row per upstream model: alias, upstream model name, priority, weight and the image flag.

## Configuration

The visual table and the JSON editor share one routing table, so filling either one is enough.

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

The same table as JSON groups:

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

## How routing works

- The highest priority tier is considered first. Inside a tier, a target is chosen by weight.
- `enabled: false` or `weight: 0` removes a target without deleting its row.
- A request that contains images is routed only to targets marked `vision: true`.
- A request for a real model name that New API already selected for this channel is passed through unchanged and never retried into the virtual group.

## Images

| Setting | Value | Behaviour |
| --- | --- | --- |
| `vision` (per target) | `true` / `false` | Marks the target as accepting image input. Defaults to false. |
| `imagePolicy` | `error` | Fails the request when images are present and no target is vision-capable. |
| `imagePolicy` | `strip` | Removes image parts, inserts one text placeholder per message and routes the text-only body. |
| `imageDetection` | `all` | Scans every message, so a conversation that once carried an image keeps using vision targets. |
| `imageDetection` | `latest` | Counts only the last user message and strips earlier images, so a text-only follow-up returns to text targets. |

`strip` and `latest` are lossy: the model never sees the removed image.

## Failover

- `fallbackStatuses` lists the upstream HTTP statuses that trigger a switch to another target before output starts. Defaults to `429, 502, 503, 504`.
- `maxRetries` bounds how many targets one request may try. Defaults to 1.
- `cooldownSeconds` optionally avoids a target that just failed, for a short time and in this process only.
- A `400` or `422` that explicitly mentions image or vision capability triggers one switch, but only to another vision-capable target. Other client errors stay terminal.
- `fallbackTraceEnabled` appends a `vmr_fallback` summary to the error message when the whole chain fails.
- `fallbackWebhookUrl` sends a GET notification per failover on hosts that expose `utils.fetch` to provider hooks.

## Limits

- Targets must share the channel's Base URL and API key. Cross-channel routing is not supported.
- A failover replays the original request body, so a request larger than `maxReplayBytes` (32 KB by default) is never replayed. `strip` avoids this because the stripped body is small.
- Cooldown is in-process and best effort; it is not shared across instances or restarts.
- Pricing and settlement stay with New API. This plugin does not change billing.

## Permissions

The plugin does not read channel credentials, does not perform its own network requests during routing, and does not store request bodies. It only rewrites the model name and, when configured to strip, the image parts of the body it hands back to the host.
