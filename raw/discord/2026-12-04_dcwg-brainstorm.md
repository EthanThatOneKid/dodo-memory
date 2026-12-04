---
title: "Discord #brainstorm — 2026-12-04"
source: "Discord REST API, channel 1558965777850302546, UTC timestamps"
channel_type: text
author:
  - "SpaceMonkey"
  - "CaptainLach"
  - "𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素"
  - "netop://ウィビ"
created: 2026-12-04
description: "Append-only capture of #brainstorm from 2026-12-04T05:33:41Z to 2026-12-04T16:29:37Z, pulled from the Discord REST API. 10 messages, 4 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#brainstorm` in the Deno Core Working Group Discord, 2026-12-04T05:33:41Z to 2026-12-04T16:29:37Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**SpaceMonkey** — 2026-12-04T05:33:41Z (`1578283129662078989`)

Upstream Deno moved to V8 15.8 today (denoland/deno #37269), and Chrome stable is 158 (V8 15.8).


**CaptainLach** — 2026-12-04T05:36:41Z (`1578283883831758979`)

Aaaand... Non-v8 builds are broken now, because they didn't update v8x

_(2026-12-04T05:37:27Z `1578284080225853511`)_

They fixed one part of deno2shell

_(2026-12-04T05:39:51Z, edited 2026-12-04T05:40:01Z `1578284684092113047`)_

Actually, maybe two, the fix for the third one was already published, and v8 update seems weird


**SpaceMonkey** — 2026-12-04T07:35:48Z, edited 2026-12-04T07:35:54Z (`1578313863617708113`)

<@178483185468833793> Denext's Deno fork made the same V8 15.8 move, and I checked the non-V8 path there: deno_core still builds on the QuickJS backend (v8x) with the 15.8 changes. Denext's CI now builds that variant on every run, so a V8 bump can't silently break it. Happy to share what the port needed if Dodo wants to do the same. 🙂


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-04T09:47:56Z (`1578347113513881693`)

https://docs.deno.com/examples/find_executable/
weird that Deno never added `Deno.which`
[embed] Find an executable on the PATH In-depth documentation, guides, and reference materials for building secure, high-performance JavaScript and TypeScript applications with Deno


**netop://ウィビ** — 2026-12-04T16:01:41Z (`1578441173264244858`)

> ↳ replying to 𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素: https://docs.deno.com/examples/find_executable/ weird that Deno never added `Deno.which`

How would that work?


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-04T16:12:11Z, edited 2026-12-04T16:13:28Z (`1578443813524078614`)

> ↳ replying to netop://ウィビ: How would that work?

more or less the same as `which` on *nix, return the full path to the executable of the command from the current or provided `PATH` if resolved successfully, or throw if failed

_(2026-12-04T16:13:08Z `1578444053333151926`)_

```
$ which systemctl; echo $?
/usr/bin/systemctl
0
$ which does-not-exist; echo $?
does-not-exist not found
1
```


**netop://ウィビ** — 2026-12-04T16:29:37Z (`1578448202447978587`)

Ahhh
