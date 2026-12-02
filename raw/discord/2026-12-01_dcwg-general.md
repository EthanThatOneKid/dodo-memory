---
title: "Discord #general — 2026-12-01"
source: "Discord REST API, channel 1558888938842624093, UTC timestamps"
channel_type: text
author:
  - "CaptainLach"
  - "𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素"
  - "daniellacosse"
  - "netop://ウィビ"
created: 2026-12-01
description: "Append-only capture of #general from 2026-12-01T08:31:00Z to 2026-12-01T22:26:58Z, pulled from the Discord REST API. 8 messages, 4 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#general` in the Deno Core Working Group Discord, 2026-12-01T08:31:00Z to 2026-12-01T22:26:58Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**CaptainLach** — 2026-12-01T08:31:00Z (`1577240589420724224`)

For now I'm pushing some changes to laufey without review to make it faster, most of those were currently workarounds for laufey bugs on deno side, and some of them are just low-hanging fruits such as tray icons being not configurable on linux (on windows too, but I don't currently have windows to test such changes on here: https://github.com/littledivy/laufey/issues/104)
[embed] Issues · littledivy/laufey Modern web native application framework. Contribute to littledivy/laufey development by creating an account on GitHub.


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-01T09:39:00Z (`1577257701858218014`)

https://jsr.io/@ltgc/fly-leaf/doc/full
a subset of various Deno APIs implemented on Node.js, Bun, Ant and Porffor, version 0.0.5


**CaptainLach** — 2026-12-01T20:47:39Z (`1577425973757083840`)

https://opensec.in/blog/deno2shell
[embed] deno2shell: secure-by-default Deno, one script from a shell | OpenSec A JavaScript file with no permissions breaks out of Deno's sandbox to a shell, and to root via Docker. Unpatched in Deno 2.8.3 to 2.9.8.

_(2026-12-01T21:34:21Z `1577437726112751678`)_

Found out two problems out of three described

_(2026-12-01T21:34:47Z `1577437836947493060`)_

Node support strikes again, this is in their libuv compat


**daniellacosse** — 2026-12-01T21:44:54Z (`1577440381346381836`)

> ↳ replying to CaptainLach: Node support strikes again, this is in their libuv compat

<@125029111839064065> i believe that means ende is ok


**CaptainLach** — 2026-12-01T22:17:19Z (`1577448537988403261`)

> ↳ replying to daniellacosse: <@125029111839064065> i believe that means ende is ok

Deno itself added stuff for that to the core, its just those changes were introduced in node compat related commits, and from a first glance, both affect ende too
Idk about the third one


**netop://ウィビ** — 2026-12-01T22:26:58Z (`1577450967962751057`)

> ↳ replying to CaptainLach: Deno itself added stuff for that to the core, its just those changes were introduced in node compat related commits, and

That remains to be seen. I'm in the process of publishing a release today anyway and a bunch of work was done to implement extensions, which meant exploring security holes.
