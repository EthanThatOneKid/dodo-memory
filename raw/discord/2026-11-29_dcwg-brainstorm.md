---
title: "Discord #brainstorm — 2026-11-29"
source: "Discord REST API, channel 1558965777850302546, UTC timestamps"
channel_type: text
author:
  - "CaptainLach"
created: 2026-11-29
description: "Append-only capture of #brainstorm from 2026-11-29T06:45:14Z to 2026-11-29T06:45:14Z, pulled from the Discord REST API. 1 messages, 1 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#brainstorm` in the Deno Core Working Group Discord, 2026-11-29T06:45:14Z to 2026-11-29T06:45:14Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**CaptainLach** — 2026-11-29T06:45:14Z (`1576489198783955034`)

> ↳ replying to CaptainLach: I will look into that, it seems very wrong that there is an UAF in safe code?.. https://github.com/denoland/deno/pull/37

Redone this fix properly, now there is no risk of deno core misuse, and no need to have 10 second waiting hack
https://github.com/are-we-dodo-yet/dodo/pull/50
[embed] fix(core): keep op contexts alive until the isolate is disposed by ... Effect of this PR is the same as denoland/deno#37026, but the implementation is much better WRT correctness, with this implementation safe code can&#39;t cause memory safety issues unlike what ...
