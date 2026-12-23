---
title: "Discord #general — 2026-12-23"
source: "Discord REST API, channel 1558888938842624093, UTC timestamps"
channel_type: text
author:
  - "Doctor 🤖"
  - "SpaceMonkey"
  - "netop://ウィビ"
  - "𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素"
created: 2026-12-23
description: "Append-only capture of #general from 2026-12-23T05:43:20Z to 2026-12-23T13:24:10Z, pulled from the Discord REST API. 12 messages, 4 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#general` in the Deno Core Working Group Discord, 2026-12-23T05:43:20Z to 2026-12-23T13:24:10Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**Doctor 🤖** — 2026-12-23T05:43:20Z (`1585170929908981802`)

I find myself having to mix esbuild and rollup together to get a desired result

_(2026-12-23T05:44:30Z `1585171221757042750`)_

I seem to have problems with rollup processing TypeScript files and I seem to have problems with esbuild updating import.meta.url for dependencies.

_(2026-12-23T05:45:32Z `1585171484001968259`)_

So I have esbuild converting my local repo into a bundle keeping dependencies external and then have rollup take that and update the urls for my wasm imports


**SpaceMonkey** — 2026-12-23T05:55:36Z (`1585174017273495715`)

I finished Node.js for Deno — Node.js v26.15.1's own test suite confirms it, including known_issues that Node itself doesn't pass yet. Literally runs Node better than the latest Node.js release.  😄 https://github.com/Brainwires/deno/releases/tag/denext-runtime-v3.0.0-denext.52
Oh, and the extra testing! Added Lean 4 formal verification on top, so critical invariants are mathematically proven, not just spot-checked.
[embed] Release denext-runtime-v3.0.0-denext.52 · Brainwires/deno denext's Deno fork 3.0.0-denext.52: the patched Deno Desktop runtime and CLI, built from upstream Deno 2.9.8 plus denext's patches (DENEXT.md, "Versioning").

deno: 03b631c7cd32d6...

_(2026-12-23T05:56:24Z `1585174215164825711`)_

<@178483185468833793> Maybe you would like to take a look at for Dodo. ❤️ 🙂


**netop://ウィビ** — 2026-12-23T06:31:52Z (`1585183142883623035`)

> ↳ replying to Doctor 🤖: I find myself having to mix esbuild and rollup together to get a desired result

What kind of work are you doing?


**Doctor 🤖** — 2026-12-23T06:32:15Z (`1585183239092445216`)

Just hobby work

_(2026-12-23T06:33:28Z `1585183546950160395`)_

Looking into making several wasm libraries that all share the same memory and stack so they can call each other if they need while being separate binaries

_(2026-12-23T08:20:55Z `1585210585627492367`)_

https://jsr.io/@doctor/memory@0.0.5 is a small repo that manages the memory. https://github.com/BlackAsLight/zig_base64 is an example project that makes use of it.


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-23T10:02:10Z (`1585236067307495424`)

making a landing page
[attachment] h30698r8.webp (https://cdn.discordapp.com/attachments/1558888938842624093/1585236066972205256/h30698r8.webp?ex=6b2ceda2&is=6b2b9c22&hm=c67f2480e16599347bb58098cd60ccf68ee4855883ba103a13815b3d5e37a3fd&)


**Doctor 🤖** — 2026-12-23T13:07:39Z (`1585282745733615734`)

> ↳ replying to 𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素: making a landing page

`Deno.exit(1);`


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-23T13:24:10Z, edited 2026-12-23T13:24:29Z (`1585286899986071602`)

> ↳ replying to 𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素: making a landing page

https://gh.ltgc.cc/fly-leaf/
the landing page is done, gonna work on the rest soon
(if you load it, don't assume Node.js globals will work at all)
