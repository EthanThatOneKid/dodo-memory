---
title: "Discord #general — 2026-12-15"
source: "Discord REST API, channel 1558888938842624093, UTC timestamps"
channel_type: text
author:
  - "Sandeep Kumar Kuanar✌🏼"
  - "daniellacosse"
  - "Tadda"
created: 2026-12-15
description: "Append-only capture of #general from 2026-12-15T16:45:59Z to 2026-12-15T23:11:18Z, pulled from the Discord REST API. 24 messages, 3 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#general` in the Deno Core Working Group Discord, 2026-12-15T16:45:59Z to 2026-12-15T23:11:18Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**Sandeep Kumar Kuanar✌🏼** — 2026-12-15T16:45:59Z (`1582438589009231893`)

> ↳ replying to daniellacosse: We could really use some pr reviews!! check out the "in review" column - https://github.com/orgs/are-we-dodo-yet/project

Okay
I will take my time and look into it. 
Well, any deadlines for me to operate on this?

_(2026-12-15T16:46:06Z `1582438618662969405`)_

> ↳ replying to daniellacosse: there are a few that are small and only have one approval and need a second

Okay!


**daniellacosse** — 2026-12-15T16:46:21Z (`1582438679585095761`)

> ↳ replying to Sandeep Kumar Kuanar✌🏼: Okay I will take my time and look into it.  Well, any deadlines for me to operate on this?

just, as soon as possible!


**Sandeep Kumar Kuanar✌🏼** — 2026-12-15T17:09:32Z, edited 2026-12-15T17:11:13Z (`1582444513765630174`)

I will be focusing on 2 open issues for now, which are from the "in review" column. 

1. dodo #38 "Decouple TSC fork; replace with tsrs" by <@178483185468833793> 

2. dodo #63, "fix(desktop): only trusted origins can call bindings" by fraddia on GitHub <@1559636246362333259> 

I will take one day (24 hours) to review them together. 

As I think these 2 are important to and needs to be resolved as soon as possible <@400711308141658112>


I think I will be pinging <@178483185468833793> and <@1559636246362333259> as I keep reading through the changes and merging them.


**daniellacosse** — 2026-12-15T17:10:17Z (`1582444702916018217`)

> ↳ replying to Sandeep Kumar Kuanar✌🏼: I will be focusing on 2 open issues for now, which are from the "in review" column.   1. dodo #38 "Decouple TSC fork; re

it's <@1559636246362333259>


**Sandeep Kumar Kuanar✌🏼** — 2026-12-15T17:10:23Z (`1582444726773096471`)

> ↳ replying to daniellacosse: it's <@1559636246362333259>

Okay!


**daniellacosse** — 2026-12-15T17:11:04Z (`1582444900056572137`)

> ↳ replying to Sandeep Kumar Kuanar✌🏼: I will be focusing on 2 open issues for now, which are from the "in review" column.   1. dodo #38 "Decouple TSC fork; re

there are a couple that are maybe two lines as well - here, i'll grab them


**Sandeep Kumar Kuanar✌🏼** — 2026-12-15T17:11:57Z (`1582445121067286701`)

> ↳ replying to daniellacosse: there are a couple that are maybe two lines as well - here, i'll grab them

Okay! Do let me know the # ids of them, I will locate them, or you can just drop the links, it's fine either way


**daniellacosse** — 2026-12-15T17:12:31Z (`1582445266106192007`)

op! nvm one of em got merged, great

_(2026-12-15T17:12:40Z `1582445302034599987`)_

just this one then https://github.com/are-we-dodo-yet/dodo/pull/48

_(2026-12-15T17:13:31Z `1582445517810696263`)_

this one also seems kinda important and it's short https://github.com/are-we-dodo-yet/dodo/pull/66


**Sandeep Kumar Kuanar✌🏼** — 2026-12-15T17:16:28Z (`1582446259283959860`)

> ↳ replying to daniellacosse: this one also seems kinda important and it's short https://github.com/are-we-dodo-yet/dodo/pull/66

Okay! 

Then I am adding this 2 as well

_(2026-12-15T18:28:29Z, edited 2026-12-15T18:29:08Z `1582464380866396191`)_

> ↳ replying to daniellacosse: this one also seems kinda important and it's short https://github.com/are-we-dodo-yet/dodo/pull/66

I looked into this.
I think we can push it. 
Things that I need to clarify from the person who added
1. Subtle thing to check: separate Cargo invocations can alter feature unification, which is why any accompanying `Cargo.toml` tweaks matter. Checked and working. 
2. One small process note: the `tests/util/server/Cargo.toml` feature-unification change is important context; if it’s in the commit message/history, great. If not, leave a brief merge note so future readers know why it was included. Though the later is more recommended from me to do.


**daniellacosse** — 2026-12-15T18:33:35Z, edited 2026-12-15T18:33:41Z (`1582465665992757352`)

mind leaving those comments on the PR?


**Sandeep Kumar Kuanar✌🏼** — 2026-12-15T18:33:55Z (`1582465748171886622`)

### What I found out
1. I clicked [here](https://github.com/are-we-dodo-yet/dodo/pull/66/changes/027a7059a179b53a2d32249f0fbf45acf8f4d165), and reviewed `ci.ts` and found:
    1. The exact fix recommened by both of the people in the discussion is implemented as it is.
    2. `cargoBuildReleaseDenoCommand` and target ordering are correct
    3. `ci.generated.yml` has no unintended drift
    4. `ci.ts` matches the plan
    5. `.github/workflows/ci.generated.yml` — no unintended drift
2. GitHub Actions are all green and thus I am confident that we can merge it.
3. I have viewed
   1. `.github/workflows/ci.generated.yml`: and everything is in order
   2. `.github/workflows/ci.ts`: and everything is in order
   3. `tests/util/server/Cargo.toml`: and everything is normal, though adding the context around is important in the PR. 

Please merge this <@400711308141658112>


**daniellacosse** — 2026-12-15T18:34:12Z (`1582465822759198904`)

can you not approve it?


**Sandeep Kumar Kuanar✌🏼** — 2026-12-15T18:34:13Z (`1582465824717803551`)

> ↳ replying to daniellacosse: mind leaving those comments on the PR?

Okay, sure.

_(2026-12-15T18:34:23Z, edited 2026-12-15T18:34:33Z `1582465867403235429`)_

> ↳ replying to daniellacosse: can you not approve it?

I haven't checked. I will check it now.


**daniellacosse** — 2026-12-15T18:36:57Z (`1582466511917027381`)

yeah, you should have write permissions 👍


**Sandeep Kumar Kuanar✌🏼** — 2026-12-15T18:42:16Z (`1582467849849413695`)

merged #66. 
the #48 now needs my time...and I think its gonna be easy now as #66 is merged.

_(2026-12-15T19:18:15Z `1582476908090761237`)_

Here <@400711308141658112> 
PR #63 Needs upstream `laufey` API 36 release (`laufey#4` unreviewed) + unresolved API questions (`url::Origin` vs `&[String]`) + Dodo-side test/docs


**Tadda** — 2026-12-15T23:09:05Z (`1582534997213192293`)

<@1258271039679369237> Sorry, based on the various comments, I’m not clear on whether or not I need to include fixes in my PR.

_(2026-12-15T23:09:41Z `1582535147926978561`)_

I am available to make fixes to my work if needed.

_(2026-12-15T23:11:18Z `1582535556708048897`)_

I mean, I see comments from Dodo’s PR side, but what about the PR side for Laufey—which is, after all, where the real development is happening?
