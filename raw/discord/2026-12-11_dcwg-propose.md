---
title: "Discord #propose — 2026-12-11"
source: "Discord REST API, channel 1559218298128695386, UTC timestamps"
channel_type: forum
author:
  - "daniellacosse"
  - "CaptainLach"
created: 2026-12-11
description: "Append-only capture of #propose from 2026-12-11T14:30:16Z to 2026-12-11T14:43:49Z, pulled from the Discord REST API. 9 messages, 2 participants, across 1 thread."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#propose` in the Deno Core Working Group Discord, 2026-12-11T14:30:16Z to 2026-12-11T14:43:49Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire. Threads are grouped under their own headings below, and a forum post's body is the first message under its heading.

---
## Facilitating PR Reviews (thread 1580954880640815104)

**daniellacosse** — 2026-12-11T14:30:16Z, edited 2026-12-11T14:30:27Z (`1580954880640815104`)

Quick post, but I'd like a pr action that roughly estimates the human review time required for a given change and marks that change with that value on push.

Then, a gh action chron that weekly posts to a discord webhook summarizing what needs reviewing - with the most impactful/shortest reviews sorted towards the top.

_(2026-12-11T14:30:38Z `1580954975784140815`)_

is this something <@1567052398525026398> could do?

_(2026-12-11T14:37:49Z `1580956780127592509`)_

> ↳ replying to daniellacosse: is this something <@1567052398525026398> could do?

ah yes, i said "impactful" just as low-resolution human note to myself as something to define later.

there are multiple goals here - 1) is to get people thinking about the size of their prs. if they push a genuine 8000 line pr and the system tags it as "review time: 4+ hours" they're gonna know that's probably not gonna happen lol

2) is to actually get people reviewing prs. digest is a first step, but tagging people who know certain parts of the codebase, are codeowners, based on their current # of assigned reviews, etc.

the actual "impact" of the PRs being merged matters somewhat less. we can even assume the impact of each review to be "1" for now, so really the core metric becomes time needed. Though as we require 2 approvals per pr, being the second review is slightly more impactful than the first. 

so in service of #2, front-loading the quick wins is great for people who only have time to jump in and look at something and still know that they helped somehow

_(2026-12-11T14:39:10Z `1580957121241944180`)_

> ↳ replying to daniellacosse: ah yes, i said "impactful" just as low-resolution human note to myself as something to define later.  there are multiple

I guess replies don't work - <@1567052398525026398>


**CaptainLach** — 2026-12-11T14:43:00Z (`1580958087161057323`)

> ↳ replying to daniellacosse: I guess replies don't work - <@1567052398525026398>

Replies to his messages work


**daniellacosse** — 2026-12-11T14:43:01Z (`1580958088226279516`)

> ↳ replying to Ayzek [bot]: ```yaml             curl -fsS -H 'Content-Type: application/json' -d @- "$WEBHOOK" ```  `.github/discord-ids.json` is ju

unfortunately, not every pr can be split, but maybe the reminder can be a soft one

_(2026-12-11T14:43:13Z `1580958142051651637`)_

> ↳ replying to CaptainLach: Replies to his messages work

yeah i was just impatient lol


**CaptainLach** — 2026-12-11T14:43:33Z (`1580958222490013927`)

No, you responded to your own 😄
[attachment] image.png (https://cdn.discordapp.com/attachments/1580954880640815104/1580958222158925897/image.png?ex=6b1e0654&is=6b1cb4d4&hm=fa15a9ee4f12abeaaf91bbc71b9676fde4c3464b4025d7f454b569a71cfcf34d&)


**daniellacosse** — 2026-12-11T14:43:49Z (`1580958291629183220`)

oops lol
