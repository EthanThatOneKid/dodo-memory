---
title: "Discord #general — 2026-12-16"
source: "Discord REST API, channel 1558888938842624093, UTC timestamps"
channel_type: text
author:
  - "Sandeep Kumar Kuanar✌🏼"
  - "daniellacosse"
created: 2026-12-16
description: "Append-only capture of #general from 2026-12-16T17:09:49Z to 2026-12-16T18:06:23Z, pulled from the Discord REST API. 5 messages, 2 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#general` in the Deno Core Working Group Discord, 2026-12-16T17:09:49Z to 2026-12-16T18:06:23Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**Sandeep Kumar Kuanar✌🏼** — 2026-12-16T17:09:49Z, edited 2026-12-16T17:10:06Z (`1582806973689364503`)

<@1559636246362333259>  — good question, and you’re right that the real work is on the Laufey side.

For Laufey #4, please focus there first:

· Keep the bindgen/C ABI boundary string-based (`&[String]` / C strings), since `url::Origin` isn’t FFI-safe.
· Inside the Rust implementation, parse those strings once into `url::Origin` and store/compare canonical Origin values rather than raw strings.
· Handle opaque origins (data:, file:, sandboxed) explicitly so they don’t accidentally match named origins; `trustAnyOrigin` stays the explicit opt-out.

Also to close <@400711308141658112>'s  question: `--allow-net` doesn’t replace this—it governs network requests, not which webview origins can call native bindings.

On the Dodo PR #63 side, you don’t need to add fixes yet. Once laufey#4 merges and an API-36 release is cut, we’ll repoint #63 off the fork commit, regenerate the checksums/lockfile, and add the Dodo-side wiring/test/docs.

_(2026-12-16T17:10:15Z `1582807082888077374`)_

I am VERY sorry for the late reply 🙏🏼


**daniellacosse** — 2026-12-16T17:46:25Z (`1582816182317350995`)

> ↳ replying to Sandeep Kumar Kuanar✌🏼: <@1559636246362333259>  — good question, and you’re right that the real work is on the Laufey side.  For Laufey #4, plea

Do you intend to move your reviewing eyes to Laufey #4?


**Sandeep Kumar Kuanar✌🏼** — 2026-12-16T17:56:59Z (`1582818842042835108`)

> ↳ replying to daniellacosse: Do you intend to move your reviewing eyes to Laufey #4?

Okay. 

I will need more time.


**daniellacosse** — 2026-12-16T18:06:23Z (`1582821208402038806`)

Take as much as you need!
