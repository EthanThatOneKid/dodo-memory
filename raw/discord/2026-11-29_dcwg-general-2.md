---
title: "Discord #general — 2026-11-29"
source: "Discord REST API, channel 1558888938842624093, UTC timestamps"
channel_type: text
author:
  - "𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素"
  - "netop://ウィビ"
  - "CaptainLach"
  - "daniellacosse"
  - "Sandeep Kumar Kuanar✌🏼"
  - "Tadda"
created: 2026-11-29
description: "Append-only capture of #general from 2026-11-29T23:00:48Z to 2026-11-30T20:49:03Z, pulled from the Discord REST API. 70 messages, 6 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#general` in the Deno Core Working Group Discord, 2026-11-29T23:00:48Z to 2026-11-30T20:49:03Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-11-29T23:00:48Z (`1576734705250865213`)

> ↳ replying to netop://ウィビ: New fork (similar to Ende): https://github.com/ruihe774/de-runtime

removal of `test` and `bench` is a deal breaker for me

_(2026-11-29T23:02:24Z `1576735110357586023`)_

a lack of FFI might also be a deal breaker for someone else


**netop://ウィビ** — 2026-11-29T23:07:10Z (`1576736310264074313`)

> ↳ replying to 𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素: removal of `test` and `bench` is a deal breaker for me

Yeah this feels like a toy fork. I wonder if the creator is looking for to use their fork in embedded environments are some other constrained environment.


**CaptainLach** — 2026-11-29T23:07:44Z (`1576736452451111093`)

> ↳ replying to netop://ウィビ: Yeah this feels like a toy fork. I wonder if the creator is looking for to use their fork in embedded environments are s

(but why would you keep transpiler then, when you have deno compile + denort for this job)

_(2026-11-29T23:12:29Z `1576737649027457035`)_

Decided to release snapshotting support from my own private fork of deno https://github.com/are-we-dodo-yet/dodo/pull/54
It may be opinionated, and the only gains is the startup time in deno compile binaries, which seem to be not very useful to most of the people, but it does work, covers multiple of upstream issues, and most importantly extends capabilities of snapshotting system, making it possible to embed extension specific stuff to those snapshots
[embed] feat: compile to snapshot by CertainLach · Pull Request #54 · are... Rebase of an internal thing I had for a long time. Requires explicit support from codebases, not everything is checked at build time, so it might eat your cat.
Extends compile to be able to execute...

_(2026-11-29T23:15:04Z `1576738297798066458`)_

It also barely works on the current version of deno, because this patch was too big to maintain in a fork


**daniellacosse** — 2026-11-30T15:02:15Z, edited 2026-11-30T15:02:28Z (`1576976662661173321`)

That's cool! Does this/would this improve start up times on Deno Desktop at all? I don't know if desktop uses compile, but i assume so


**CaptainLach** — 2026-11-30T15:02:49Z (`1576976806391849002`)

It can be, but the application needs to be prepared for that, because not all code can be snapshotted


**daniellacosse** — 2026-11-30T15:03:23Z (`1576976950088437905`)

Is there any way we can like... throw compile errors in snapshot mode if, say, someone is using Deno.serve?


**CaptainLach** — 2026-11-30T15:03:36Z (`1576977002567835739`)

It throws, yes

_(2026-11-30T15:04:14Z `1576977163918246081`)_

I will push an update that adds explicit hooks to overcome some of limitations


**daniellacosse** — 2026-11-30T15:04:26Z (`1576977211603423327`)

then if it's well-documented what you can and can't use I don't see why not. I'd present it as an "advanced feature"


**CaptainLach** — 2026-11-30T15:04:49Z (`1576977308328263801`)

But for example you can't

const subtle = crypto.subtle;

export function main() {
subtle...
}

Because CryptoSubtle is not serializable

_(2026-11-30T15:05:01Z `1576977360543023147`)_

Same with wasm imports and stuff like that


**daniellacosse** — 2026-11-30T15:11:19Z (`1576978944823918624`)

ah i see


**CaptainLach** — 2026-11-30T15:12:11Z (`1576979165855485993`)

I plan to add some stubs and necessary helpers for some, but it still won't be as easy as enable and go

_(2026-11-30T15:12:47Z `1576979314790895820`)_

There will be hooks to work around some limitations, similar to hooks in node:v8

_(2026-11-30T15:14:18Z `1576979697689039010`)_

However, unlike node, snapshots would be only available for compiled binaries, it would be too hard and unsafe to implement them in `deno run`

_(2026-11-30T16:36:44Z `1577000443572265040`)_

I underestimated the power of snapshots, my dodo desktop app now launches in 200ms instead of 4s
[attachment] image.png (https://cdn.discordapp.com/attachments/1558888938842624093/1577000443266072606/image.png?ex=6b0ef79c&is=6b0da61c&hm=0af1828483383aaca0bfb0b9cfb091692d5e3aea1f911e69ea804a01b62e9e9f&)


**daniellacosse** — 2026-11-30T16:39:12Z (`1577001061405692147`)

wow! that difference is so significant it almost feels like it should be the default

i wonder, is it possible to label each `ext` by whether or not it supports being snapshot`d?


**CaptainLach** — 2026-11-30T16:39:41Z (`1577001183640551625`)

The split should be per-feature, not per-ext

_(2026-11-30T16:40:09Z `1577001299613061381`)_

I added a couple of validators, I will add it to PR soon


**daniellacosse** — 2026-11-30T16:40:11Z (`1577001308450197547`)

i get that, but it's harder to proceduralize per-feature


**CaptainLach** — 2026-11-30T16:41:29Z (`1577001637682086022`)

The problem is, most of the stuff in e.g ext/web can be snapshotted... Except timers, because they are resources
Pending promises can't be snapshotted
WASM can't be snapshotted


**daniellacosse** — 2026-11-30T16:41:36Z (`1577001665469612133`)

i'm imagining a system by which it defaults to snapshot and then falls back to a regular build

_(2026-11-30T16:41:54Z `1577001740841255004`)_

yeah so not really by ext


**CaptainLach** — 2026-11-30T16:42:10Z (`1577001809296232660`)

If the extension has any async function - then it will be possible to use it in incorrect way so snapshot will fail

_(2026-11-30T16:42:41Z `1577001937495130133`)_

I don't think snapshots by default are a good idea, because again, it requires restructuring the code, and more importantly - it executes code during the compilation


**daniellacosse** — 2026-11-30T16:42:42Z (`1577001941848948820`)

is it possible to like... group the async stuff seperately. so the static core is loaded in 200ms and then the rest is loaded async

_(2026-11-30T16:42:49Z `1577001973096390747`)_

mm i see


**CaptainLach** — 2026-11-30T16:44:03Z (`1577002281746964612`)

> is it possible to like... group the async stuff seperately. so the static core is loaded in 200ms and then the rest is loaded async
No, I mean't literally you can't forget await when snapshotting


**daniellacosse** — 2026-11-30T16:44:22Z (`1577002361153396979`)

yeah


**CaptainLach** — 2026-11-30T16:45:04Z (`1577002536647397517`)

So the only solution is just to tell user about why his code doesn't work with snapshots


**daniellacosse** — 2026-11-30T16:45:23Z (`1577002618218090507`)

just spitballing - yeah so back to it being an "advanced feature"

_(2026-11-30T16:46:29Z `1577002897160278189`)_

unless we can think of a better DX

_(2026-11-30T16:46:46Z `1577002968476287060`)_

and even then it shouldn't be default ofc


**CaptainLach** — 2026-11-30T16:48:21Z (`1577003364669988946`)

> ↳ replying to CaptainLach: I underestimated the power of snapshots, my dodo desktop app now launches in 200ms instead of 4s

I expect someone to ask what is the IDE on the screenshot


**daniellacosse** — 2026-11-30T16:48:41Z (`1577003449630072913`)

let me guess, you wrote it


**CaptainLach** — 2026-11-30T16:49:03Z (`1577003540952391813`)

It took me 9 years
https://github.com/CertainLach/SpaceIDE/
[embed] GitHub - CertainLach/SpaceIDE Contribute to CertainLach/SpaceIDE development by creating an account on GitHub.

_(2026-11-30T16:49:17Z `1577003601061093447`)_

But yes, this is my dodo desktop app 😄


**daniellacosse** — 2026-11-30T16:49:25Z (`1577003633160102142`)

Incredible


**CaptainLach** — 2026-11-30T16:49:27Z (`1577003639770452040`)

Ide with realtime collaboration


**daniellacosse** — 2026-11-30T16:50:21Z, edited 2026-11-30T16:51:00Z (`1577003869467312181`)

Look, I like writing software, but I think you love it more than anyone I've ever met 🫶

_(2026-11-30T16:50:36Z `1577003933094772747`)_

It's inspiring


**Sandeep Kumar Kuanar✌🏼** — 2026-11-30T17:34:33Z (`1577014990605651971`)

> ↳ replying to CaptainLach: Ide with realtime collaboration

You the prodigy

_(2026-11-30T17:34:52Z `1577015070079058064`)_

> ↳ replying to daniellacosse: Look, I like writing software, but I think you love it more than anyone I've ever met 🫶

Obviously. 
He has been working.

_(2026-11-30T17:58:23Z `1577020990121058416`)_

> ↳ replying to daniellacosse: Look, I like writing software, but I think you love it more than anyone I've ever met 🫶

My guy, you are my inspiration as well.


**daniellacosse** — 2026-11-30T18:10:41Z (`1577024085257355275`)

aw shucks


**Tadda** — 2026-11-30T19:40:32Z (`1577046695911497802`)

> ↳ replying to CaptainLach: But yes, this is my dodo desktop app 😄

Really? hahah


**CaptainLach** — 2026-11-30T19:42:05Z (`1577047086904385558`)

Its desktop port is not complete yet, it was originally intended for browser (Yes, I like when my code is in browser tab, I loved Cloud9 ide for that until it was bought by AWS!), but now it also builds with CEF

_(2026-11-30T19:43:56Z `1577047552782630922`)_

🥱
[attachment] image.png (https://cdn.discordapp.com/attachments/1558888938842624093/1577047552337903636/image.png?ex=6b0f237c&is=6b0dd1fc&hm=87a16e665b62649133a3baeb83f686da64915afd9a3820cad13a3e31b525f799&)


**Tadda** — 2026-11-30T19:45:40Z (`1577047986213617805`)

Okay, I’m not a fan of CEF or the V8 engine. That’s why, in my projects using Deno Desktop, I only use native webviews and QuickJS (and hopefully, I’ll be able to use Dodo soon).


**CaptainLach** — 2026-11-30T19:47:20Z (`1577048409439735809`)

The problem is, on linux the "native webview" is WebkitGTK, which is not competing with others in standard compliance, and is not really native on KDE with its widgets/accent color/dark-light/etc detection, lack of global menu, etc

_(2026-11-30T19:48:00Z `1577048575425384612`)_

So personally I prefer CEF until we get gecko 😄


**Tadda** — 2026-11-30T19:49:59Z (`1577049074526331066`)

Yeah, I know, but I find the amount of RAM and disk space used just to run and keep even a simple, basic application installed to be absurd.


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-11-30T20:22:36Z (`1577057280929570848`)

> ↳ replying to CaptainLach: The problem is, on linux the "native webview" is WebkitGTK, which is not competing with others in standard compliance, a

is that a GNOME thing? KDE apps seem to use QtWebEngine (Chromium wrapper) instead


**CaptainLach** — 2026-11-30T20:23:08Z (`1577057416120500286`)

I don't think laufey supports qtwebengine


**Tadda** — 2026-11-30T20:37:44Z (`1577061090947497995`)

Laufey does not integrate with QtWebEngine because it is not a dependency that is always present in Linux distributions.


**CaptainLach** — 2026-11-30T20:37:57Z (`1577061145314070529`)

Neither is WebkitGTK 😄


**Tadda** — 2026-11-30T20:39:22Z (`1577061501603156021`)

True, but given the nature of Linux distributions, it’s much more common and straightforward for it to be there. Of course, it’s not present in a basic Linux installation—heheh—but then again, nothing related to it is there either—heheh.


**CaptainLach** — 2026-11-30T20:40:00Z (`1577061662698115164`)

My installations is far from basic, but there is no webkit gtk here, despite gtk being present for firefox and couple of other programs


**Tadda** — 2026-11-30T20:41:01Z (`1577061918764437525`)

Is absurd...


**CaptainLach** — 2026-11-30T20:41:04Z (`1577061928088502479`)

I also use NixOS so there is no impure gtk dependency anyway, and CEF isn't any worse


**Tadda** — 2026-11-30T20:43:01Z (`1577062421993099357`)

U use gnome like to de?


**CaptainLach** — 2026-11-30T20:43:35Z (`1577062561680064575`)

KDE


**Tadda** — 2026-11-30T20:43:52Z (`1577062635852267644`)

Ah sorry im stupid hahah

_(2026-11-30T20:45:57Z `1577063158110097600`)_

It triggered me that you said Firefox uses WebKitGTK... I don't think that's true.

_(2026-11-30T20:46:42Z `1577063349735137352`)_

I believe it uses Gecko, but on macOS it uses WebKit because Apple mandates it.


**CaptainLach** — 2026-11-30T20:47:52Z (`1577063639918317630`)

> ↳ replying to Tadda: It triggered me that you said Firefox uses WebKitGTK... I don't think that's true.

No, I told you that firefox uses GTK, but not webkitgtk

Also, on macos firefox still uses gecko, only on ios it uses webkit


**Tadda** — 2026-11-30T20:49:03Z (`1577063940872208405`)

Ah, sorry, I was imprecise—forgive me.
