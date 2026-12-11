---
title: "Discord #brainstorm — 2026-12-10"
source: "Discord REST API, channel 1558965777850302546, UTC timestamps"
channel_type: text
author:
  - "𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素"
  - "daniellacosse"
  - "SpaceMonkey"
  - "Stag Math"
created: 2026-12-10
description: "Append-only capture of #brainstorm from 2026-12-10T05:14:57Z to 2026-12-11T01:46:23Z, pulled from the Discord REST API. 17 messages, 4 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#brainstorm` in the Deno Core Working Group Discord, 2026-12-10T05:14:57Z to 2026-12-11T01:46:23Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-10T05:14:57Z (`1580452741791359087`)

`WebSocketStream`, but for the server-side

_(2026-12-10T05:21:51Z, edited 2026-12-10T05:22:12Z `1580454481802436682`)_

the proposed API shape would be augmenting `Deno.UpgradeWebSocketOptions` with an optional `stream?: boolean = false`, and the returned upgrade object would have `stream: WebSocketStream` populated instead of `socket: WebSocket`


**daniellacosse** — 2026-12-10T18:30:08Z (`1580652859412713604`)

> ↳ replying to 𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素: the proposed API shape would be augmenting `Deno.UpgradeWebSocketOptions` with an optional `stream?: boolean = false`, a

I like it!! Do you have write perms or do you need me to make an issue?


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-10T18:32:22Z (`1580653418458910722`)

I don't think I have write perms


**daniellacosse** — 2026-12-10T18:32:36Z (`1580653480128028824`)

i can give them, what's your gh


**𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素** — 2026-12-10T18:32:43Z (`1580653507277496432`)

PoneyClairDeLune

_(2026-12-10T18:33:28Z, edited 2026-12-10T18:34:50Z `1580653698537889983`)_

~~although how to file it as a proposal~~


**daniellacosse** — 2026-12-10T18:36:02Z (`1580654341159911598`)

Invite sent!


**SpaceMonkey** — 2026-12-11T01:07:26Z (`1580752841864380457`)

<@400711308141658112>, <@178483185468833793> has expressed concern over using `rtci` in dodo. I'd like to address this. `rtci` is not just some fork I made, it has been almost my sole purpose in life for months to get that done; when I done I mean COMPLETED code... I've several apps that NEED WebRTC so this was done with conviction. Although I'll always continue to try improving it (and keep it updated if RFC's change), this is "done" code. More "done" than anything you even get from Chrome today. Please cut me some slack in that it hasn't had time to breath yet (I literally finished it today). Here is just a sample of how it's better than anything out there...

_(2026-12-11T01:07:29Z `1580752853386141810`)_

• Post-quantum DTLS 1.3 & TURN over TLS: X25519MLKEM768 and SecP384r1MLKEM1024 (RFC 10024) on by default
  between rtci peers, verified in CI against Chromium and Firefox, with opt-in PQ-required enforcement and
  tested heap/stack key erasure.
  • Full JSEP/SDP + SDP-less DirectApi in one sans-I/O engine: Browser-compatible WebRTC
  (BehaviourProfile::Chrome, PeerSession Perfect Negotiation) alongside zero-SDP direct_api() for encrypted
  server-to-server / SFU-to-SFU links.
  • End-to-end & wire security: RFC 9605 SFrame (rtci-sframe), RFC 9335 Cryptex (encrypted RTP header
  extensions), and per-connection pluggable RTCCryptoProvider (ring, aws-lc-rs, or custom FIPS/HSM — no
  process-global state).
  • Modern congestion control & media resilience: GCC with OLS Trendline delay estimator, L4S Prague ECN-CE
  (RFC 9330/9331/9332), RFC 8888 + TWCC feedback, pacing, FlexFEC (RFC 8627 & flexfec-03), ULPFEC, RTX, and
  Simulcast / AV1+VP9 SVC (Dependency Descriptor, VideoLayersAllocation).
  • Complete, batteries-optional ecosystem (25 crates): rtci-sfu (multi-room, RID+SVC routing, DD rewriting,
  active speaker, BWE allocation, DirectApi cascading), single-port ShardPool/UfragMux, rtci-whip (RFC 9725
  WHIP/WHEP + ICE restart + DataChannels), hardened rtci-turn server (dual-stack IPv4/IPv6, RFC 6062 TCP relay,
  SHA-256/USERHASH, TLS+PQ), and native media crates (rtci-video, pure-Rust Opus + WebRTC AEC3 rtci-audio,
  cross-platform rtci-capture).
  • Deterministic simulation & measured performance: Zero ambient clocks (rtci-simnet virtual-time
  NAT/loss/AQM+L4S/roaming simulator), 169 fuzz targets, clause-by-clause audit against 114 specs, and
  reproducible A/B benchmarks (4.13 Gbit/s 16 KiB DC, 1.49 ms p50 setup, 73 KiB idle RSS/conn, 0.8 allocs/SRTP
  pkt).

_(2026-12-11T01:11:14Z `1580753797322510448`)_

It outbenches the competition too...  https://github.com/Brainwires/rtci/blob/master/BENCHMARK.md

_(2026-12-11T01:16:48Z `1580755197901144206`)_

I'm so tired of people rejecting my software that I made sure it was PERFECT this time. Sure, it's still unknown, and I will work on that for the rest of the year; and don't trust me - ask any AI to review the project... BTW, Claude was failing hard to finish this and meet benchmarks... Google's new Neon model is AMAZINGLY BETTER and pushed me over the finish line in less than 5 days. 🙂


**daniellacosse** — 2026-12-11T01:28:37Z (`1580758171385860159`)

Well, reading his concern: 

"We want to reduce bus factor by replacing some deno own stuff with libraries that are maintained/audited by more people, and webrtc implementation fork maintained by claude is too much to handle for dodo"

It sounds like to me like it's more about the bus factor? What if something happens to you?


**SpaceMonkey** — 2026-12-11T01:40:35Z (`1580761183466692628`)

> ↳ replying to daniellacosse: Well, reading his concern:   "We want to reduce bus factor by replacing some deno own stuff with libraries that are main

It's open source; fork it... You could even do that now if you want to maintain control... I know I like maintaining source control; it was my whole reason for forking Deno before they even announced its end. I honestly don't understand this particular concern in a world where AI can write all the code. I've been writing software for 35 years; the only way I'm going anywhere is if I die... This is my thing. 😄


**Stag Math** — 2026-12-11T01:43:38Z (`1580761950399234069`)

I think part of the concern is funding the AI. You can’t really review this with a locally-hosted LLM, so others would be dependent on a Claude or similar subscription to update it. It’s not human maintainable. Dodo only has a small team so they are trying to minimize as many points of failure that would rely on them, or their tooling, as possible

_(2026-12-11T01:44:58Z `1580762286946259239`)_

I can’t speak for them though, I guess I shouldn’t be saying anything haha


**daniellacosse** — 2026-12-11T01:46:23Z, edited 2026-12-11T01:48:32Z (`1580762642396741777`)

> ↳ replying to SpaceMonkey: It's open source; fork it... You could even do that now if you want to maintain control... I know I like maintaining sou

Let's see if Lach is okay with this approach. Your conviction is metal as hell, I'll say that much. I'm happy to facilitate a discussion.
