---
title: "Discord #general — 2026-12-18"
source: "Discord REST API, channel 1558888938842624093, UTC timestamps"
channel_type: text
author:
  - "Sandeep Kumar Kuanar✌🏼"
  - "𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素"
  - "CaptainLach"
  - "Matt Williams (loman)"
created: 2026-12-18
description: "Append-only capture of #general from 2026-12-18T16:44:26Z to 2026-12-18T20:55:35Z, pulled from the Discord REST API. 6 messages, 4 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#general` in the Deno Core Working Group Discord, 2026-12-18T16:44:26Z to 2026-12-18T20:55:35Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**Sandeep Kumar Kuanar✌🏼** — 2026-12-18T16:44:26Z (`1583525362690686977`)

> ↳ replying to 𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素: is Deno supposed to redirect all stderr writes to stdout when running tests?

I have no idea about it actually

_(2026-12-18T16:44:46Z `1583525446799327455`)_

But do you have a big picture on where it should be redirected?


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-18T16:50:35Z (`1583526907528486983`)

thought stdout and stderr would pass through as-is, turns out that's not really the case


**CaptainLach** — 2026-12-18T19:05:34Z (`1583560879419564084`)

> ↳ replying to 𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素: is Deno supposed to redirect all stderr writes to stdout when running tests?

Deno shows test log outputs, and given that stdout and stderr are not synchronized with each other it is better to just bring this stuff together

_(2026-12-18T19:06:02Z `1583560997279375582`)_

At least this is the rationale I expect here

\[system] 7 — 2026-12-18T20:55:35Z
