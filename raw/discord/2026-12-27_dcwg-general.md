---
title: "Discord #general — 2026-12-27"
source: "Discord REST API, channel 1558888938842624093, UTC timestamps"
channel_type: text
author:
  - "daniellacosse"
  - "lishaduck"
  - "CaptainLach"
created: 2026-12-27
description: "Append-only capture of #general from 2026-12-27T18:05:22Z to 2026-12-27T22:23:31Z, pulled from the Discord REST API. 3 messages, 3 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#general` in the Deno Core Working Group Discord, 2026-12-27T18:05:22Z to 2026-12-27T22:23:31Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**daniellacosse** — 2026-12-27T18:05:22Z (`1586807220996280330`)

we know about 2.9.10? https://github.com/denoland/deno/releases/tag/v2.9.10
[embed] Release v2.9.10 · denoland/deno 2.9.10 / 2026.12.22

feat(publish): run the jsr CLI for deno publish and deno pack (#37096)
fix(core): keep tick/immediate/timer info backing stores (#37405)
fix(ext/crypto): validate raw EC public...


**lishaduck** — 2026-12-27T18:20:17Z (`1586810973354991907`)

> ↳ replying to daniellacosse: we know about 2.9.10? https://github.com/denoland/deno/releases/tag/v2.9.10

I saw they moved to the jsr cli, anything else notable?


**CaptainLach** — 2026-12-27T22:23:31Z (`1586872185669029970`)

> ↳ replying to daniellacosse: we know about 2.9.10? https://github.com/denoland/deno/releases/tag/v2.9.10

Looked into it, all of the security changes we already have due to dependency updates exposing flaws in the tests
