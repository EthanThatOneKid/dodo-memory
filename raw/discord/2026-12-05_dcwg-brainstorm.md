---
title: "Discord #brainstorm — 2026-12-05"
source: "Discord REST API, channel 1558965777850302546, UTC timestamps"
channel_type: text
author:
  - "𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素"
  - "CaptainLach"
created: 2026-12-05
description: "Append-only capture of #brainstorm from 2026-12-05T04:21:06Z to 2026-12-05T04:32:20Z, pulled from the Discord REST API. 12 messages, 2 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#brainstorm` in the Deno Core Working Group Discord, 2026-12-05T04:21:06Z to 2026-12-05T04:32:20Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-05T04:21:06Z (`1578627251770097764`)

https://github.com/ltgcgo/octavia/blob/main/src/flyLeaf/rt.node/process/common.mjs#L44-L225
had to mimic a `which` variant on Node.js just to attempt to recreate the Deno API shape without crashing
[embed] octavia/src/flyLeaf/rt.node/process/common.mjs at main · ltgcgo/oc... 🎻 State tracker, file parser, file serialiser. Event-driven multi-standard MIDI tool chain with insane support coverage. - ltgcgo/octavia


**CaptainLach** — 2026-12-05T04:22:16Z (`1578627544431730799`)

Why do you want PATH resolution when you can just launch the program and see the error code?


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-05T04:27:01Z (`1578628741964501023`)

> ↳ replying to CaptainLach: Why do you want PATH resolution when you can just launch the program and see the error code?

because Deno errors out synchronously, Node.js errors out *a*synchronously and crashes the whole event loop if unhandled

_(2026-12-05T04:27:14Z `1578628795236356258`)_

and I'm recreating Deno's API on Node.js

_(2026-12-05T04:29:18Z, edited 2026-12-05T04:29:49Z `1578629315308822600`)_

imagine running Deno.spawn("ffmpeg") just crash your whole program because you forgot to install FFmpeg, that's the pain of mismatched paradigms between Deno and Node.js


**CaptainLach** — 2026-12-05T04:30:09Z (`1578629528807276565`)

Can't you catch it in on('error') handler?


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-05T04:30:24Z (`1578629592967680074`)

yes, but like I said, that's _a_synchronous

_(2026-12-05T04:30:37Z, edited 2026-12-05T04:30:45Z `1578629646398787597`)_

Deno throws that synchronously, so does Bun


**CaptainLach** — 2026-12-05T04:31:03Z (`1578629756029505598`)

You still have more errors that you can only catch asynchronously, so why does that matter?..

_(2026-12-05T04:31:29Z `1578629864481886362`)_

Except for just the compatibility sake


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-05T04:31:41Z, edited 2026-12-05T04:33:35Z (`1578629917543890994`)

because I'm recreating Deno APIs on Node.js, and if the error that's synchronous in Deno cannot surface synchronously on Node.js, that's not really recreating Deno's API is it?

_(2026-12-05T04:32:20Z, edited 2026-12-05T04:34:59Z `1578630080358391829`)_

if Deno's subprocess asynchronous spawning APIs (specifically `Deno.Command.spawn` and `Deno.spawn`) are actually promise-based, this wouldn't really be a problem
