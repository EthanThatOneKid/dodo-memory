---
title: "Discord #general — 2026-12-02"
source: "Discord REST API, channel 1558888938842624093, UTC timestamps"
channel_type: text
author:
  - "davey"
  - "CaptainLach"
  - "daniellacosse"
  - "netop://ウィビ"
created: 2026-12-02
description: "Append-only capture of #general from 2026-12-02T08:36:11Z to 2026-12-03T01:03:25Z, pulled from the Discord REST API. 20 messages, 4 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#general` in the Deno Core Working Group Discord, 2026-12-02T08:36:11Z to 2026-12-03T01:03:25Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**davey** — 2026-12-02T08:36:11Z (`1577604283925270629`)

> ↳ replying to CaptainLach: https://opensec.in/blog/deno2shell

Oh dear, in a weird way its nice to see Deno getting some attention.


**CaptainLach** — 2026-12-02T10:28:26Z (`1577632529928691723`)

> ↳ replying to davey: Oh dear, in a weird way its nice to see Deno getting some attention.

It is not, this vulnerability was allegedly reported to deno and haven't got any response from deno team which promised to do the security patches D:


**davey** — 2026-12-02T11:25:05Z, edited 2026-12-02T11:26:26Z (`1577646789593665598`)

Im not taking sides, but disclosed 10 days ago, via one communication channel that might be easy to miss after a buyout ... seems a bit rushed to publish.


**CaptainLach** — 2026-12-02T11:26:13Z, edited 2026-12-02T11:26:24Z (`1577647073728405515`)

> ↳ replying to davey: Im not taking sides, but disclosed 10 days ago, via one communication channel that might be easy to miss after a buyout 

I mean, they allegedly reported more:

18 Sep 2026

OpenSec reports earlier Deno vulnerabilities; still unacknowledged

_(2026-12-02T11:27:47Z `1577647469225840691`)_

And given that vulnerabilities ARE here, it is disingenuous to say that deno is the secure runtime right now

_(2026-12-02T11:28:27Z `1577647636939411487`)_

I have updated CEF from 149 to 158 and it seems it fixed multiple vulnerabilities too


**davey** — 2026-12-02T11:34:58Z, edited 2026-12-02T11:35:20Z (`1577649276429934715`)

I agree, its quite sad to be reminded that Deno had such potential.
Let's hope the forks can work out.
Did you validate the exploit claims? Since they didn't publish the methods publicly.


**CaptainLach** — 2026-12-02T11:35:32Z (`1577649415911645287`)

> ↳ replying to davey: I agree, its quite sad to be reminded that Deno had such potential. Let's hope the forks can work out. Did you validate 

I have found 2 of 3 mentioned

_(2026-12-02T11:35:56Z `1577649518479016071`)_

The third is too broad

_(2026-12-02T11:38:27Z `1577650151005364267`)_

I will push the fixes to dodo soon unless we will hear anything from deno

_(2026-12-02T11:38:58Z `1577650283289509970`)_

I don't know who might be susceptible to those problems except deno classic deploy, but they are still annoying


**daniellacosse** — 2026-12-02T15:44:30Z (`1577712071334961284`)

Should I post something to the Deno discord? I'm running around this morning but will finally have my laptop again in a few hours

_(2026-12-02T15:46:06Z `1577712473010606133`)_

I feel like since this has been known for a while, it should be okay?


**netop://ウィビ** — 2026-12-02T18:01:23Z, edited 2026-12-02T18:01:37Z (`1577746521875816600`)

> ↳ replying to CaptainLach: Deno itself added stuff for that to the core, its just those changes were introduced in node compat related commits, and

Got Claude to take a look.
```
1. HTTP/1.1 server double free: the code is in Ende; whether this bug is fixed is unknown.
- The new server came in with upstream commit 92a7dae813 ("add Deno-owned HTTP/1.1 serve path"), first released in v2.8.3. Ende has it.
- It passes raw pointers between JavaScript and Rust and relies on each one being freed exactly once. The main candidate is NativeResponseCell (ext/http/service.rs:341), whose create/take/drop ops are in ext/http/http_next.rs around line 3078. The JavaScript side is in ext/fetch/23_response.js around lines 275–290.
- Ende has many later fixes in this area, but nothing in the tree shows whether the reported double free is one of them.
- I stopped digging into how it could be triggered. That needs a careful, deliberate audit rather than a side quest in this session.

2. Old CVE-2024-27934 coming back: probably closed in Ende.
- The likely cause is the internal loader functions being reachable from user code. Upstream fixed that in dcf76a49f1 (#36013), which is in Ende's history.
- runtime/js/99_main.js:735-736 removes both loaders from the copy of core that scripts can see. __bootstrap is deleted after startup, and the ops scripts can reach are cut down to an allowlist.
- Most of the original CVE's code lived in ext/node, which Ende removed. ext/ffi still uses raw pointers, but only with --allow-ffi.

3. File read without --allow-read: not found.
- The nearest candidate is v2.8.3's "allow non-recursive reads/writes on ancestors of deny" (2655d4480b). It hasn't been checked in depth.

Caveat: all of this is matched against a news write-up's description. With no advisory or proof of concept, I can't confirm Ende is exploitable, or that it isn't.
```

_(2026-12-02T18:01:49Z `1577746630269206652`)_

I'm running a full audit now

_(2026-12-02T18:02:39Z `1577746839698931879`)_

Might also be a great idea to find a collection of Rust best practices and apply that to the Rust side.

_(2026-12-02T19:37:09Z `1577770620710686892`)_

Being forks of Deno, we're gonna keep running into inherited CVEs as long as the core code stays the same. Ensuring the Rust parts are as idiomatic as possible changes a lot and hopefully, reduces attack surface.


**daniellacosse** — 2026-12-02T21:02:46Z (`1577792166334300372`)

> ↳ replying to netop://ウィビ: Might also be a great idea to find a collection of Rust best practices and apply that to the Rust side.

if you find anything, add it to <#1560064232115015760>

_(2026-12-03T01:02:47Z `1577852570851082401`)_

There is some good news - it doesn't look like much yet, but we were approved by Open Collective!

https://opencollective.com/are-we-dodo-yet
[embed] The Dodo Collective - Open Collective The Community Deno Fork

_(2026-12-03T01:03:25Z `1577852726573011115`)_

I'll dress it up a bit and post it to <#1558888988398583978>
