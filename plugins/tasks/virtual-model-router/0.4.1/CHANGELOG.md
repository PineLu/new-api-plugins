---
changelogVersion: 1
plugin: "virtual-model-router"
version: "0.4.1"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [0.4.1]

### Added

- Route one virtual model alias to several real upstream models inside a single channel, reusing that channel's Base URL and API key, so clients keep calling one stable model name.
- Priority tiers choose the highest tier first, weighted random spreads traffic inside a tier, and `enabled: false` or `weight: 0` removes a target without deleting it.
- Fail over to the next candidate on configurable upstream HTTP statuses before any output reaches the client, with an optional short-lived in-process cooldown for a target that just failed.
- Mark the targets that accept image input with `vision: true`. A request containing images is then routed only to those targets, so a text-only model no longer answers 400 to image input.
- `imagePolicy` decides what happens when images are present and no target is marked vision-capable: `error` fails the request with an explicit message, `strip` removes the image parts, inserts one text placeholder per message and routes the text-only body.
- `imageDetection` decides which messages count as image-bearing: `all` scans the whole conversation so follow-up questions still reach a vision model, `latest` counts only the last user message and strips earlier images so a text-only follow-up returns to text targets.
- Serve OpenAI Chat Completions, Anthropic Messages and OpenAI Responses through one routing core, using the host protocol converters instead of re-implementing them.
- Pass through real model names that New API already selected for the channel, without retrying them into unrelated virtual groups.
- Optional fallback trace on a terminal failure, and an optional webhook notification for each failover.

### Migration

- This is the first published version, so there is no configuration to migrate. Existing channels that already used an earlier local build keep working: `vision` defaults to false and `imagePolicy` defaults to `error`.
