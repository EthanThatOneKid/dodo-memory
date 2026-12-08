---
title: "Discord #general — 2026-12-08"
source: "Discord REST API, channel 1558888938842624093, UTC timestamps"
channel_type: text
author:
  - "CaptainLach"
  - "daniellacosse"
created: 2026-12-08
description: "Append-only capture of #general from 2026-12-08T12:09:31Z to 2026-12-08T14:55:58Z, pulled from the Discord REST API. 83 messages, 2 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#general` in the Deno Core Working Group Discord, 2026-12-08T12:09:31Z to 2026-12-08T14:55:58Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**CaptainLach** — 2026-12-08T12:09:31Z (`1579832298646274092`)

Optimized a large production codebase for dodo snapshot compilation - startup time got from 5seconds to 42ms

_(2026-12-08T12:10:55Z `1579832651181727837`)_

Part of this optimization would've worked without snapshots just fine, but still the gain is huge

_(2026-12-08T12:11:10Z `1579832711470911610`)_

I only wish v8 was able to snapshot wasm 😄


**daniellacosse** — 2026-12-08T14:04:54Z (`1579861332382060766`)

> ↳ replying to CaptainLach: Part of this optimization would've worked without snapshots just fine, but still the gain is huge

snapshots break async, so what's the split?

_(2026-12-08T14:05:01Z `1579861365097496649`)_

> ↳ replying to CaptainLach: I only wish v8 was able to snapshot wasm 😄

and what's the limitation here?


**CaptainLach** — 2026-12-08T14:08:55Z (`1579862346266845185`)

> ↳ replying to daniellacosse: snapshots break async, so what's the split?

They don't break it, they only require that there are no pending promises, you can use promises just fine

In fact a lot of optimization comes from the data files that are usually loaded and parsed at startup in my project, and now they are being loaded and parsed during snapshot creation and loaded directly as V8 heap

_(2026-12-08T14:10:42Z `1579862793698545757`)_

Snapshot works by executing your whole module graph including top-level awaits, executing snapshot hooks, and then recording the v8 heap

After that, during the real startup, it loads v8 heap, executes snapshot hooks again, and calls the exported function main() which can finally serve

_(2026-12-08T14:11:01Z `1579862875105660962`)_

> ↳ replying to daniellacosse: and what's the limitation here?

It is just v8 not supporting serialised wasm

_(2026-12-08T14:12:38Z `1579863279595950120`)_

I have improved the UX significally, it would be great to get some feedback on how intuitive it is
https://github.com/are-we-dodo-yet/dodo/pull/54
[embed] feat: compile to snapshot by CertainLach · Pull Request #54 · are... Rebase of an internal thing I had for a long time. Requires explicit support from codebases, not everything is checked at build time, so it might eat your cat.
Extends compile to be able to execute...


**daniellacosse** — 2026-12-08T14:20:09Z (`1579865169998250085`)

ah right it just kinda prebakes ("hydrates") the initial memory heap of your app


**CaptainLach** — 2026-12-08T14:20:25Z (`1579865239187628033`)

...Snapshots it, yeah


**daniellacosse** — 2026-12-08T14:21:23Z (`1579865482255671386`)

sure. snapshot is just a bit of an overloaded term. there's snapshot testing, some people call screenshots snapshots

_(2026-12-08T14:21:34Z `1579865529328603147`)_

and so on.


**CaptainLach** — 2026-12-08T14:21:48Z (`1579865588841320671`)

> ↳ replying to CaptainLach: I only wish v8 was able to snapshot wasm 😄

Btw, wasm now works in this PR, but only if you don't call it


**daniellacosse** — 2026-12-08T14:22:12Z (`1579865689802674297`)

I think i can do a round of reviews later tonight


**CaptainLach** — 2026-12-08T14:23:33Z (`1579866029331583038`)

> ↳ replying to CaptainLach: Btw, wasm now works in this PR, but only if you don't call it

It provides fake WebAssembly objects, that "works" with wasm-bindgen and some other stuff, until you call it

_(2026-12-08T14:24:21Z `1579866230670757959`)_

Meaning you can import e.g @std/crypto in snapshot, but any attempt to use it will throw an error because wasm is not supported at this stage


**daniellacosse** — 2026-12-08T14:24:58Z, edited 2026-12-08T14:25:04Z (`1579866384874217513`)

you're pushing the compile error into runtime, basically


**CaptainLach** — 2026-12-08T14:25:30Z (`1579866520174067806`)

There also some side effects, e.g

const wasm = WebAssembly;

export function main() {
  assertEquals(wasm, WebAssembly)
}

Will throw, because during snapshot phase WebAssembly object is fake

_(2026-12-08T14:26:02Z `1579866654274486416`)_

> ↳ replying to daniellacosse: you're pushing the compile error into runtime, basically

No, the opposite

_(2026-12-08T14:26:10Z `1579866684272156899`)_

I mean...

_(2026-12-08T14:26:34Z `1579866787002974330`)_

Idk how to explain it better 😄


**daniellacosse** — 2026-12-08T14:27:02Z (`1579866905441992745`)

this is meant to be an intermediate state? personally i would prefer something like - attempt to compile, fails, compiler suggests switching to like quickjs or an engine that works


**CaptainLach** — 2026-12-08T14:27:20Z (`1579866978074763347`)

Right now it just works for most use cases


**daniellacosse** — 2026-12-08T14:27:23Z (`1579866992071024794`)

or maybe this is a v8 only thing idk


**CaptainLach** — 2026-12-08T14:27:26Z (`1579867005912223915`)

And when it doesn't work it shows an error

_(2026-12-08T14:27:35Z `1579867041957945397`)_

Snapshots are v8 only


**daniellacosse** — 2026-12-08T14:27:42Z (`1579867072962240552`)

yeah makes sense

_(2026-12-08T14:28:11Z `1579867194773213265`)_

ill lake a look later tonight


**CaptainLach** — 2026-12-08T14:28:13Z (`1579867203602358314`)

> ↳ replying to CaptainLach: Right now it just works for most use cases

[attachment] image.png (https://cdn.discordapp.com/attachments/1558888938842624093/1579867203262750921/image.png?ex=6b19657d&is=6b1813fd&hm=1a6af78f4fd37d102ff9a4da408c5bb2febd35d303b0962768a12085230a51a4&)

_(2026-12-08T14:29:52Z `1579867617601261688`)_

[attachment] image.png (https://cdn.discordapp.com/attachments/1558888938842624093/1579867617009733834/image.png?ex=6b1965e0&is=6b181460&hm=cab959074317ac16584932ec9c18bb9f10b660146d391dfe0653d9de54d8c294&)

_(2026-12-08T14:30:37Z `1579867804910227477`)_

It is now also much more lenient, but still not perfect


**daniellacosse** — 2026-12-08T14:31:47Z (`1579868098578874419`)

(i was like "why can't you just wrap everything in an iife" but then i was like "duh then there's no initial heap")

_(2026-12-08T14:32:09Z `1579868190924738703`)_

that's exciting


**CaptainLach** — 2026-12-08T14:32:30Z (`1579868278174650479`)

IIFE is II, so it would just evaluate everything during snapshot phase


**daniellacosse** — 2026-12-08T14:32:55Z, edited 2026-12-08T14:33:03Z (`1579868386953920643`)

right and hanging promises are still a problem then, does nothing


**CaptainLach** — 2026-12-08T14:33:12Z (`1579868457904644219`)

The runtime/comptime split is explicit at export function main() {}


**daniellacosse** — 2026-12-08T14:34:26Z (`1579868764575506494`)

> ↳ replying to daniellacosse: (i was like "why can't you just wrap everything in an iife" but then i was like "duh then there's no initial heap")

i guess i mean put everything in main; in which case then there's no point


**CaptainLach** — 2026-12-08T14:35:20Z (`1579868992921673779`)

Most of the time you only need to put Deno.serve/etc in main export


**daniellacosse** — 2026-12-08T14:35:32Z (`1579869045379825677`)

makes sense


**CaptainLach** — 2026-12-08T14:35:45Z (`1579869097196261500`)

Btw, maybe I should support Deno.serve explicitly for that

_(2026-12-08T14:36:15Z `1579869222585106433`)_

It accepts a closure, so it is possible to make it just a snapshot restoration hook


**daniellacosse** — 2026-12-08T14:36:26Z (`1579869268244172901`)

ooh


**CaptainLach** — 2026-12-08T14:36:27Z (`1579869274485293249`)

Unless it carries CPPGC objects


**daniellacosse** — 2026-12-08T14:38:43Z (`1579869844512186470`)

how hard it would be to make a "snapshot compliance" linter?

_(2026-12-08T14:40:15Z `1579870228555366513`)_

dodo lint could automatically turn it on when "shapshot" is set to to true in the jsonc or osmething


**CaptainLach** — 2026-12-08T14:41:01Z (`1579870423519338587`)

Oh

_(2026-12-08T14:41:21Z `1579870508290146426`)_

We either need to solve the halting problem, or it would be just too strict and annoying


**daniellacosse** — 2026-12-08T14:41:47Z (`1579870616335556798`)

halting problem, that pesky thing

_(2026-12-08T14:41:59Z `1579870665572360327`)_

put anthropic on it

_(2026-12-08T14:44:01Z `1579871177180975218`)_

you could maybe get 80% of the way, though? check for WebAssembly.x in root/iife. known things that return promises?


**CaptainLach** — 2026-12-08T14:44:04Z (`1579871192687583233`)

I don't think it is useful


**daniellacosse** — 2026-12-08T14:44:12Z (`1579871223633019022`)

the halting problem?

_(2026-12-08T14:44:15Z `1579871236740087891`)_

jk


**CaptainLach** — 2026-12-08T14:44:22Z (`1579871266402471939`)

You can just try to create a snapshot and look at the error thrown

_(2026-12-08T14:44:33Z `1579871313244192934`)_

It will tell you why it can't snapshot the project


**daniellacosse** — 2026-12-08T14:44:49Z (`1579871378637852673`)

sure. the point is moreso to reduce the devloop

_(2026-12-08T14:45:01Z `1579871429581734069`)_

longer it takes to get feedback, the harder it is to enter a flow state

_(2026-12-08T14:45:14Z `1579871483360968785`)_

but it's not necessary

_(2026-12-08T14:45:45Z `1579871615888392304`)_

i'm operating on the assumption that this takes several minutes to happen

_(2026-12-08T14:45:49Z `1579871630405009459`)_

but maybe not with hmr


**CaptainLach** — 2026-12-08T14:45:51Z (`1579871639364174039`)

> ↳ replying to daniellacosse: longer it takes to get feedback, the harder it is to enter a flow state

I mean, snapshot creation check takes no longer than deno run


**daniellacosse** — 2026-12-08T14:46:20Z (`1579871760671576226`)

ah, cool


**CaptainLach** — 2026-12-08T14:46:26Z (`1579871788173631532`)

Because it is deno run with extra steps

_(2026-12-08T14:47:18Z `1579872003328966767`)_

> ↳ replying to daniellacosse: but maybe not with hmr

HMR is incompatible with snapshots/compile


**daniellacosse** — 2026-12-08T14:47:28Z (`1579872047419494401`)

> ↳ replying to CaptainLach: HMR is incompatible with snapshots/compile

yeah because it has to be holistic right


**CaptainLach** — 2026-12-08T14:47:29Z (`1579872051546689608`)

It is a replacement for the current run --watch-hmr

_(2026-12-08T14:47:49Z `1579872136531677184`)_

...Except that it works

_(2026-12-08T14:48:48Z `1579872382431142003`)_

...However, unlike --watch-hmr it requires manual instrumentation


**daniellacosse** — 2026-12-08T14:48:52Z (`1579872399468400734`)

> ↳ replying to daniellacosse: longer it takes to get feedback, the harder it is to enter a flow state

i believe this is important cuz it's a major selling point of ts/js imo. if people didn't care about immediate feedback we'd all write rust or native apps or whatever


**CaptainLach** — 2026-12-08T14:49:57Z (`1579872671494180996`)

The feedback is immediate, again, it is not much slower than deno run

_(2026-12-08T14:50:15Z `1579872747948089436`)_

...The check for snapshot feasibility part I mean


**daniellacosse** — 2026-12-08T14:50:16Z (`1579872751697789061`)

> ↳ replying to CaptainLach: The feedback is immediate, again, it is not much slower than deno run

Oh I heard you, I'm just stating my underlying philosophy


**CaptainLach** — 2026-12-08T14:50:26Z (`1579872794907250761`)

The deno compile command itself is pretty slow


**daniellacosse** — 2026-12-08T14:51:21Z (`1579873025082531951`)

right, ofc

_(2026-12-08T14:53:40Z `1579873607302258749`)_

> ↳ replying to CaptainLach: You can just try to create a snapshot and look at the error thrown

presumably one could write, say, a vscode integration that takes this output and then underlines the code

_(2026-12-08T14:54:24Z `1579873792652476427`)_

in a way the snapshot check _is_ the linter, you've already written it

_(2026-12-08T14:54:40Z `1579873857815314499`)_

as is expected of the great captainlach


**CaptainLach** — 2026-12-08T14:55:18Z (`1579874019556073647`)

> ↳ replying to daniellacosse: presumably one could write, say, a vscode integration that takes this output and then underlines the code

Snapshot errors are the runtime errors that happen when runtime is restricted from doing certain things


**daniellacosse** — 2026-12-08T14:55:31Z (`1579874070634303570`)

ohh right so you can't really

_(2026-12-08T14:55:35Z, edited 2026-12-08T14:55:46Z `1579874089529774237`)_

know what line things "came from"


**CaptainLach** — 2026-12-08T14:55:49Z (`1579874149986476217`)

There are stacktraces where possible


**daniellacosse** — 2026-12-08T14:55:58Z (`1579874183964532768`)

right but not always, got it
