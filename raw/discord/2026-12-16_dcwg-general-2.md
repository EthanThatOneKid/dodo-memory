---
title: "Discord #general — 2026-12-16"
source: "Discord REST API, channel 1558888938842624093, UTC timestamps"
channel_type: text
author:
  - "Tadda"
  - "Sandeep Kumar Kuanar✌🏼"
  - "𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素"
created: 2026-12-16
description: "Append-only capture of #general from 2026-12-16T22:11:36Z to 2026-12-17T06:29:41Z, pulled from the Discord REST API. 9 messages, 3 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#general` in the Deno Core Working Group Discord, 2026-12-16T22:11:36Z to 2026-12-17T06:29:41Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**Tadda** — 2026-12-16T22:11:36Z (`1582882919515562066`)

<@1258271039679369237> Thanks, no worries. Point 1 is already how it works: the vtable takes `const char* const*` and url::Origin never crosses it. For point 2 I currently store the canonical ascii serialization of url::Origin; I'll switch to storing url::Origin itself.

On point 3: origins that are opaque from the URL (data:, file:, about:) are never stored or matched, and are rejected even with trust_any_origin(). Sandboxed documents are only partly handled: the injected script skips them, but on WebView2 and WebKitGTK the receipt check only sees the URL, which looks normal. Ok to leave that for a follow-up, or do you want it in #4?

On #63: it already has the Dodo-side wiring and docs, so after the release it needs the repoint, checksums, lockfile and flake.nix, plus tests if you want them.


**Sandeep Kumar Kuanar✌🏼** — 2026-12-16T22:20:38Z, edited 2026-12-16T22:32:37Z (`1582885193386041345`)

> ↳ replying to Tadda: <@1258271039679369237> Thanks, no worries. Point 1 is already how it works: the vtable takes `const char* const*` and ur

Okay!
I was re-reading and reaching the same conclusion. 

Thanks for repeating for me to see it laid out.


**Tadda** — 2026-12-16T22:27:36Z (`1582886945741348885`)

<@1258271039679369237> Pushed f316867 to laufey#4: trusted origins are now stored and compared as url::Origin, and only serialized when handed to the backends. The C ABI and the public API stay string-based. While at it I found that app:// hosts weren't normalized (app://LocalHost never matched the engine's app://localhost), so they're now parsed like a standard scheme's, with a test.


**Sandeep Kumar Kuanar✌🏼** — 2026-12-16T22:30:39Z, edited 2026-12-16T22:31:10Z (`1582887711839232132`)

<@1559636246362333259>  — nice catch on the `app://` normalization (`app://LocalHost` vs `app://localhost`) and adding the test; that would have been an easy source of silent mismatches for desktop apps. Storing/comparing `url::Origin` internally while keeping C ABI/public API string-based sounds exactly right.

On 3: since that’s a security boundary, I’d prefer sandboxed documents handled before this becomes the default, unless WebView2/WebKitGTK make it non-trivial. If it’s not a quick fix in #4, please open a dedicated follow-up issue describing the WebView2 + WebKitGTK limitation (receipt check only sees the URL) and link it from #4/#63 so it’s tracked explicitly rather than lost. Also just confirm rejecting opaque origins even under `trust_any_origin()` is intentional and documented.

On #63: makes sense. Once API 36 is released, we’ll handle the repoint, checksums/lockfile/flake.nix, and add at least a basic test for the trusted-vs-untrusted origin wiring.

(And for coordination: I’m mainly looking at this from the Dodo #63 integration side — final scope call on #4 is yours / <@400711308141658112> .)


**Tadda** — 2026-12-16T22:39:52Z (`1582890032333586544`)

<@1258271039679369237> I’m taking another look at the official documentation for WebView2 and WebKitGTK to understand the extent of our limitations and what we can actually do.
Considering that the problem still exists today—and, in fact, there are now many more security holes.


**Sandeep Kumar Kuanar✌🏼** — 2026-12-16T22:43:20Z, edited 2026-12-16T22:43:29Z (`1582890903507574847`)

Thank and 

Suggestions:

· Keep laufey#4 scoped to the url::Origin boundary + API 36 + current enforcement.
· Explicitly document the current WebView2/WebKitGTK sandboxed-document limitation as a known gap in #4 (and reference it from Dodo #63).
· Open a separate issue / follow-up PR for the WebView2 + WebKitGTK sandboxed documents and any additional security holes you find, so it gets proper design/review without holding up API 36 and #63.


**Tadda** — 2026-12-16T23:01:29Z (`1582895472413253765`)

<@1258271039679369237> Done: opened laufey#7 for the WebView2/WebKitGTK gap (sandboxed documents, WebKitGTK subframes), listed it under Known limitations in #4 and linked it from #63. Also confirmed in #4 that rejecting opaque origins under trust_any_origin() is intentional. So #4 is ready for review as scoped.

_(2026-12-16T23:17:47Z `1582899575130165384`)_

If there’s anything else I need to do, just give me a ping 🙂


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-17T06:29:41Z (`1583008267662000232`)

is Deno supposed to redirect all stderr writes to stdout when running tests?
