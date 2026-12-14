---
"@type": schema:TechArticle
schema:name: Dodo project roadmap
schema:description: The now, near and far roadmap that daniellacosse posted to #roadmap on 2026-10-16 and last edited on 2026-10-28, with its owners, its out-of-scope list, and the triage board.
wazoo:source: dodo
wiki:priority: high
---

# Dodo project roadmap

`daniellacosse` posted this roadmap to the `#roadmap` channel on 2026-10-16 (UTC) and edited it as late as 2026-10-28T03:05Z. The archive captured the text as it stood on 2026-10-29, so it shows the latest edit and not the original. Earlier edits are not in the record, and neither is the order in which items were added. It is a plan written by one participant, not a decision of the group.

## Now

- Get CI green again so the project can begin accepting pull requests. Marked in progress, assigned to one participant by Discord mention.
- Create a GitHub project board to triage important Deno issues. In progress, assigned to another participant.
- Set up a basic fundraising mechanism, "such as OSC" (the roadmap does not expand it), with the note "let's see if we can contact Bart first."
- Release a runnable build.

## Near

- Solidify the extensions proposal. In progress, assigned to a participant by mention.
- Dodo's team is equipped to take in security patches as Deno releases them.
- Dodo becomes the most-starred Deno fork.

## Far

- Become equipped to author its own security changes and dependency updates, such as V8 and TypeScript features.
- Dodo gets institutional buy-in.
- Found a sovereign Dodo Foundation for legal protection.
- Deno Desktop and Mobile.

## Out of scope for now

`daniellacosse` added on 2026-10-16:

- Deno Fresh, because "they're moving to npm support." See [Fresh framework migration](Fresh_Framework_Migration.md).
- `@std`, which he said is owned by the `#andromeda` and `#ende` channels. That is a pointer to a shared-ownership idea discussed in [JSR and the package registry](JSR_and_Package_Registry.md), not a settled arrangement.

On 2026-10-17 he posted the link to the triage board, still mostly empty at that point: the `are-we-dodo-yet` organization's project 2.

## Who the assignees are

The roadmap names owners only by Discord user id. The ids are not resolved in this capture. The ids of the first and third assignees appear, in other captures, in messages that `daniellacosse` and `davey` address to `CaptainLach` and `andy`, who then answer, which suggests those two handles. That is an inference from who replied, not something the roadmap says. The second assignee is unidentified.

## How it has aged

The roadmap predates much of the discussion recorded elsewhere. The extensions item is the subject of [Rust core rewrite proposal](Rust_Core_Proposal.md) and [Sandboxed extension boundary](Sandboxed_Extension_Boundary.md), and the fundraising and foundation items depend on the reply the group is waiting for, recorded in [Sustaining the fork](Fork_Sustainability.md). "Most-starred Deno fork" can be checked against live numbers: on 2026-10-29 the GitHub API shows `are-we-dodo-yet/dodo` at 75 stars and `theende/ende` at 116, so the "near" goal is not met on that measure; see [Ende](Ende_Runtime.md).

On 2026-11-10 `daniellacosse` updated the `#roadmap` channel post and asked the group how they felt about it; no objections were recorded in the capture. He also described where the work stands: he is currently only able to give partial focus, so he is in a better position to coordinate and review code, while another participant, named only by Discord mention in the capture, knows the codebase and has been doing maintenance work. He said he is learning the codebase himself while renaming the binary and getting a release CI working, since the current one assumes access to URLs the project does not own. He added that all pull requests are welcome and he is happy to review anything, within reason. The update followed `SpaceMonkey`'s offer of his Denext fork's work for Dodo; see [Deno fork options and naming](Deno_Fork_Options.md).

On 2026-11-11 `andy` said in `#general` that he is probably not going to be super active in Dodo for a while, though he expects to be a lot more active around Christmas and Thanksgiving, and that he is busy rather than anything being wrong. `daniellacosse` answered that he himself has only been able to give roughly 25%, and expects that to be the case for the next 3–6 months, and that the community has to find a way to be resilient to what life throws at each contributor: "apes together strong."

On 2026-11-11 `daniellacosse` announced in `#news` that the `#roadmap` post had been updated again, and asked for feedback in `#brainstorm`. `lishaduck` replied there that he could not see at first glance what had changed, and asked whether the roadmap made sense somewhere other than Discord — GitHub, or anywhere with revision history. `daniellacosse` answered that in a way that was a good thing, and invited someone to populate a `.github` page so the roadmap could live on the organization's page (`are-we-dodo-yet`), linking an explainer on GitHub profile repositories and the `.github/profile` path. The repository was created the same evening: the GitHub API read on 2026-11-13 shows `are-we-dodo-yet/.github`, described as "About the Dodo Community", created 2026-11-11T18:52:06Z with a `profile/README.md`.[^2] On 2026-11-16 `daniellacosse` said in `#general` that he had made "quick and dirty adjustments" to the organization page and asked for suggestions; none were recorded in the capture.

Later on 2026-11-11 `daniellacosse` asked in `#general` whether anyone could look into the release before he could get to it, and on 2026-11-12 he said he was working on the release.

## First step toward a build

The "release a runnable build" item had its first concrete step on 2026-10-30 (UTC). `daniellacosse` opened `are-we-dodo-yet/dodo` pull request 17, "chore: rename deno cli to dodo," whose description shows `./x build` now producing a `dodo` binary whose REPL prints "Dodo 2.9.7." He said the CI still needs fixing next, and told a newcomer who offered to maintain the standard library that the project is "a little stuck on not having a build for people to use" and that focus time is hard for him to find. On 2026-10-31 the GitHub API showed the pull request open and unmerged, 18 files changed, and the repository with no releases and 77 stars.[^1]

On 2026-11-01 (UTC) the newcomer from 2026-10-30, `Soluble State`, replied in `#brainstorm` that they would discuss it with their team members, take a look at pull request 17, and start exploring the codebase. `daniellacosse` said, to set expectations, that he was working on getting his time back.

## A WebRTC milestone, suggested 2026-11-10

On 2026-11-10 in `#brainstorm` `daniellacosse` said he can't host a local server because Deno doesn't implement WebRTC. `𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素` replied that it sounds like a potential Dodo milestone. Nothing was decided, and WebRTC is not in the roadmap above.

On 2026-11-13 `SpaceMonkey` said he is working on WebRTC in his own Deno fork, and that he had already implemented WebRTC in Rust for another project, `Brainwires/webrtc-rs-rtc`, whose last commit was seven months earlier and which he is auditing and fixing. That is his account of his own work, not checked here.

On 2026-11-14 `SpaceMonkey` said he had made "a crazy amount of progress" on WebRTC with his fork of `webrtc-rs/rtc` and his latest Deno fork (`denext.22`), which he hoped would be in releases within hours at `Brainwires/deno`. That is his account, not checked here. The same day `daniellacosse` found another implementation, `jeff-hykin/deno-webrtc`, and `SpaceMonkey` relayed Claude's take on it: the library is the easy route for stock Deno or Dodo today, but needing `--allow-ffi` works against Dodo's permissions goals, so building WebRTC into the runtime fits Dodo's direction better, while the library's server-side extras (shared UDP port, ICE-lite, raw RTP) are worth borrowing. That is Claude's assessment as relayed by `SpaceMonkey`, not a decision of the group. The dedup pass the same day replaced the board's WebRTC card with the open Deno issue `denoland/deno#1612`; see the triage section below.

On 2026-11-16 `daniellacosse` set out what acceptance would look like for a WebRTC addition: the official repository for determining web platform compatibility is [web-platform-tests/wpt](https://github.com/web-platform-tests/wpt), and he said an addition cannot really be considered until it at least passes the respective tests there. He noted a lot of those tests are HTML, so wiring them up into Dodo would be interesting, and that there are other acceptance criteria as well, not just the tests: performance, type safety, whether the code makes sense, and whether the group understands it. He also pointed to Deno's own copy at [denoland/deno `tests/wpt`](https://github.com/denoland/deno/tree/main/tests/wpt). On 2026-11-17 `SpaceMonkey` agreed it should pass WPT before being considered, and said he is running it through `tests/wpt` now and fixing what fails, and will keep the group posted on the results.

On 2026-11-23 `SpaceMonkey` said he had made progress on his WebRTC fork: following the RFC as much as possible, he had pushed past the web-platform-tests and added 100% of the "MUST" tests, with a release pending within 24 hours. He said nobody implements the entire WebRTC standard, adding that not even all the tests exist yet. `daniellacosse` answered that it was not a surprise, "but if you do, great." That is `SpaceMonkey`'s account of his own work, not checked here.

On 2026-11-25 in `#brainstorm` `daniellacosse` asked `SpaceMonkey` to what extent he is using dodo-bindgen for the WebRTC work. `SpaceMonkey` said he is not using it at all: he is porting the built-in extension from his Deno fork (`ext/webrtc` / `deno_webrtc`), wired through `deno_core` ops like WebGPU, so `RTCPeerConnection` is a real global and does not need `--allow-ffi`. He said he plans to use the `Brainwires/rtci` fork of `webrtc-rs/rtc`, published on crates.io, aiming for full W3C spec compliance measured against WPT and performance benchmarking, and that dodo-bindgen is good for userland Rust libraries but cannot provide the web API itself. He added that his implementation carries any number of data channels over one SCTP association and runs the WPT WebRTC suites in CI, and linked [his plan as a gist](https://gist.github.com/nightness/79682acb7394f15a989b5051fb94a13d), saying he had not started it yet because he was trying to get the WebRTC fork right first. That is his account of his own work, not checked here.

Later on 2026-11-25 in `#brainstorm` `daniellacosse` came back to the dodo-bindgen question, asking whether it really exposes globals, and said `SpaceMonkey`'s plan was worth a look from a participant named only by Discord user id in the capture. He suggested doing the work in batches rather than the entire API in one pull request. Early on 2026-11-26 `paula` asked whether Dodo will have WebRTC, saying she had just been looking at making a polyfill for it with FFI; `daniellacosse` answered, "it's being worked on!" `SpaceMonkey` then relayed an AI reply he had pushed back on: the FFI route generates an importable module that loads a native library through `Deno.dlopen`, so it needs `--allow-ffi` and `--unstable-ffi`, and while `globalThis.RTCPeerConnection` could still be assigned from userland as a polyfill, FFI code runs with full trust outside Deno's net permission checks and cannot hook into structured clone or transfer (`RTCCertificate`, a transferable `RTCDataChannel`) or worker globals, whereas as a built-in extension every datagram goes through `--allow-net`. That is an AI reply as relayed by `SpaceMonkey`, not a decision of the group. He added he is not starting until the weekend.

On 2026-11-26 and 2026-11-27 in `#brainstorm` the conversation turned from the built-in extension to a second route. `daniellacosse` suggested the WebRTC implementation be a real-world demo of how deno-bindgen works, if possible, and `SpaceMonkey` agreed: the Rust side would be the same WebRTC engine, built as a dodo-bindgen library, with a JavaScript shim as the single permission gate — before the native side reaches any host or port it asks the shim, which answers from `Deno.permissions` — loaded with `--allow-ffi` scoped to just that library, and installing `RTCPeerConnection` and the other globals. He said he will put that work on its own branch with no runtime changes, so it is easy to review on its own, and benchmark it against the built-in version on throughput, latency, connection setup, CPU, and memory. `daniellacosse` answered, "Sounds good to me!" See [Sandboxed extension boundary](Sandboxed_Extension_Boundary.md) for the per-extension permissions design this grew out of.

On 2026-12-11 (UTC) in `#brainstorm` `SpaceMonkey` said `rtci` was finished that day — "done" code, in his words, after months as almost his sole purpose, because several of his own apps need WebRTC — and asked the group to address a concern another participant had raised about using it in Dodo. His account of what it contains, not checked here: post-quantum DTLS 1.3 and TURN over TLS on by default between `rtci` peers, full JSEP/SDP plus an SDP-less direct API in one sans-I/O engine, SFrame and Cryptex end-to-end and wire security, GCC congestion control with L4S and FlexFEC/ULPFEC/RTX, a 25-crate ecosystem including an SFU and WHIP/WHEP, and deterministic simulation with 169 fuzz targets and a clause-by-clause audit against 114 specs. The performance numbers he gave that day — 4.13 Gbit/s on 16 KiB data channels, 1.49 ms p50 setup, 73 KiB idle RSS per connection — are his, as is the [benchmark file he linked](https://github.com/Brainwires/rtci/blob/master/BENCHMARK.md). He also said an AI model he called Google's new Neon model pushed him over the finish line in under five days where Claude had been failing; that is his account of his tooling, not a measurement recorded here.

`daniellacosse` quoted the concern back as he read it: "We want to reduce bus factor by replacing some deno own stuff with libraries that are maintained/audited by more people, and webrtc implementation fork maintained by claude is too much to handle for dodo". He asked whether it was really about bus factor — what happens if something happens to `SpaceMonkey`. `SpaceMonkey` answered that it is open source and can be forked, now if the group wants to maintain control, and that he does not understand the concern in a world where AI can write the code. `Stag Math` added a different version of the concern, while noting he could not speak for the others: reviewing code like this needs a Claude-class subscription rather than a locally hosted model, so it is not human-maintainable, and a small team should minimize points of failure that depend on its own tooling. `daniellacosse` said he would see whether Lach is okay with the fork-it approach and offered to facilitate a discussion. Later on 2026-12-11 `SpaceMonkey` asked for about a week: he would promote `rtci` starting that day, and if it got good reviews, everyone might be more comfortable using it in Dodo. Nothing was decided in either capture.

On 2026-12-12 in `#brainstorm` `SpaceMonkey` followed up on that promotion: "So here's some marketing, working on more benchmarks to prove it... Recent changes are being updated in the vendored PR, and will be finished soon." He attached an image, whose contents are not in the capture text, so no numbers from it are recorded here. The capture does not identify the vendored pull request or say what the recent changes are, and nothing in it records a group decision on using `rtci` in Dodo.

## A server-side WebSocketStream proposal (2026-12-10)

On 2026-12-10 in `#brainstorm` `𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素` proposed "`WebSocketStream`, but for the server-side": augment `Deno.UpgradeWebSocketOptions` with an optional `stream?: boolean = false`, and have the returned upgrade object carry `stream: WebSocketStream` populated instead of `socket: WebSocket`. `daniellacosse` said he liked it, asked whether the proposer had write permissions or needed him to make an issue, and, on hearing they did not, sent an invite to the GitHub account they named, `PoneyClairDeLune`. Whether an issue was filed is not in the capture. The same participant raised `WebSocketStream` again on 2026-12-11 in `#ende`, as an experimental web API that global-augmentation type files cannot currently support through publish; see [Ende](Ende_Runtime.md).

## A Web MIDI API milestone, suggested 2026-11-13

On 2026-11-13 in `#brainstorm` `𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素` raised the Web MIDI API as a potential Dodo milestone as well, saying there is no MIDI 2.0 support yet and the Web MIDI API is therefore still strictly MIDI 1.0. `SpaceMonkey` said he is looking at it too. Nothing was decided, and it is not in the roadmap above.

## Populating the triage board, 2026-11-13

On 2026-11-13 in `#brainstorm` `SpaceMonkey` suggested starting a project board, saying he had started using one for Denext a few weeks earlier. `daniellacosse` answered that the board already exists — the `are-we-dodo-yet` organization's project 2, "Dodo Triage" — but that he had not had time to fill it out, and offered write access to anyone who asked.

`SpaceMonkey` offered to have Claude transfer the contents of the `#roadmap` channel into tasks on the board, and said he is `nightness` on GitHub. He also proposed a community-to-code bot to manage the board, with guardrails on what gets added, and offered to start one.

`daniellacosse` said using LLMs for project management is not a bad idea overall, as long as they are well supervised. He suggested starting by transferring issues from the Deno codebase onto the board, with everything the bot transfers labeled `bot suggestion` first so one of the group can go over and confirm it, and starting with the triage that `#ende` has already done. They agreed to start by using Claude to populate the board and see how that goes. `daniellacosse` then added `SpaceMonkey` to the board with write access.

On 2026-11-14 `SpaceMonkey` reported the board populated: the Dodo Triage board went from 21 items to 64, with 43 new cards, all in Backlog with Priority and Size set and each marked for a maintainer to confirm through a new Source field (`bot suggestion` or `confirmed`). Claude did the first pass, reading the `#general`, `#brainstorm`, `#roadmap`, and other indexed channels plus the `#propose` threads from 2026-10-11 to 2026-11-13; it skipped three channels and could not read about 150 lines, mostly code snippets and links. The cards cover the whole `#roadmap` channel (first build, GitHub Releases, CI, the TypeScript 7 plan, Bart and the Foundation, extensions, Desktop and Mobile), Summer's security items, requested web APIs (WebRTC, MIDI, Web Audio, OPFS, Gamepad), governance, funding, the AI-use policy, and the website, plus `SpaceMonkey`'s own item curating the `Brainwires/deno` changes that fit Dodo. Two existing cards moved: pull request 17 (the rename to dodo) to In progress, and pull request 20 (dependency updates) to In review.

`daniellacosse` then asked that next time permission be asked before indexing channels with AI: only a couple of channels are marked as AI-indexed in their descriptions, and he had not said to crawl the chat. He had in mind taking the `#roadmap` channel alone and cross-referencing it with Deno's current issues, but said he had not said that explicitly and took part of the blame. He said the board was probably fine to keep — messages are not used to train Claude, which he said was everyone's primary concern — but to double-check with the group before ingesting people's information next time. Some of the cards are useful, he said, and he would curate them when he had time; some are out of date, and some may duplicate open Deno issues. See [Deno Core Working Group](Deno_Core_Working_Group.md) for the consent question this raises about the archive.

Later the same day `SpaceMonkey` reported the dedup follow-up `daniellacosse` had asked for: three bot cards duplicated open Deno issues and were replaced by those issues on the board, keeping the same Backlog, Priority, Size, and `bot suggestion` settings: WebRTC by `denoland/deno#1612`, Desktop `will-navigate` with `preventDefault` by `denoland/deno#36860`, and Desktop sender verification for binding messages by `denoland/deno#36861`. None of the other 40 cards had an open Deno duplicate, by that check. TypeScript 7 is related to Deno's own tsgo work (`#36086`, `#35905`) but not a duplicate, since those cover upstream's migration rather than Dodo's plan; traversal-resistant file APIs match Ende issue `#6`, not a Deno one; and no Deno issue was found for Web MIDI, Web Audio, OPFS, Gamepad, or kernel sandboxing. `daniellacosse` said he would go through and triage the tickets soon.

The next step `SpaceMonkey` proposed was transferring Deno issues: Ende has no published triage list, but its release notes include a long list of Deno bug fixes, so the plan is a "port from Ende" card for each one that applies to Dodo, then cards for recent `denoland/deno` issues, all marked `bot suggestion` the same way. `daniellacosse` noted there is only one issue open against Ende currently, so the release notes, not Ende's issue list, are the source for that step.

On 2026-11-15 in `#brainstorm` `daniellacosse` proposed making the `bot suggestion` marker a GitHub label instead of text in the issue descriptions, so the board can be filtered by what has and has not been triaged by a human. With a label marking issues that still need human review, he said, Claude could safely add as many issues as it likes without overwhelming the group, and the group could review them in batches, removing the label from each issue as it is verified. `SpaceMonkey` agreed. `daniellacosse` said he did not have time to review `SpaceMonkey`'s draft of the next step his agent had recommended — shared as a [gist](https://gist.github.com/nightness/d3031e0b15785234b476eea98bf9bf9c) — right then, and that the draft and the board changes would be reviewed together, in batches.

On 2026-11-16 `SpaceMonkey` reported he had added a "Review" field to the board, with two options — "Needs human review" and "Reviewed" — and set "Needs human review" on all 43 bot-added cards. Anything Claude adds from here on gets "Needs human review" automatically, he said, so the group can filter by it and flip each card to "Reviewed" as it is verified. That is a board field; the day before, `daniellacosse` had proposed a GitHub label for the same purpose.

On 2026-11-16 `daniellacosse` made a further round of board edits in `#brainstorm`: the first tab is "Current Work", showing only what is ready to be worked on or in flight, and a "Review" tab holds a table of all the issues that require human review. He proposed folding the review marker into the status field instead — status "Needs Review", then "Ready", and so on, dropping the separate review property — adding an "owner" field to the project properties, since the project cannot edit tickets that belong to the Deno codebase, and making the "size" property more meaningful, with three schools of thought on offer: splitting it into "complexity" versus "volume", a volunteer-hour estimate or estimated PR count, or enumerating the modules the work would touch as a proxy for complexity and volume. He also proposed a tab for the goals and the roadmap, added to the `.github` repository and linked in the project description, and asked whether Claude had set up the board's workflow automations. He then did the first two himself: he collapsed "needs human review" and backlog into a single "needs review" status and added an "owner" text field so the board can group by it, and said he would add the goals and roadmap to the project readme.

On 2026-11-17 `SpaceMonkey` answered the automations question: there are no automations yet. What the board has are GitHub's seven default project workflows, and they are all disabled. The "automatic" Needs Review was his agent setting the field when it adds cards, so `daniellacosse`'s status change does not break anything; the agent uses Status = Needs Review from now on. If the group also wants every new item, human or AI, to start in Needs Review, he said the built-in "Item added to project" workflow can do that, and he would flip it on.

On 2026-11-23 `daniellacosse` said a first pass had been done on the generated issues, and asked whether anything in denext lines up to the unowned issues in the "current work" tab or anything leftover in the "needs review" tab of the board (the `are-we-dodo-yet` organization's project 2, view 6). No answer is in the capture.

On 2026-11-24 in `#brainstorm` `SpaceMonkey` answered it: the "ready" issues with no owner are a short list — support Bun packages, OPFS support, Gamepad API support, and automating pulling upstream Deno changes. Three of those have nothing in Denext (#24 OPFS, #25 Gamepad, #2 upstream sync), and two partly overlap: #32 webview network restrictions and #13 Bun packages. See [Deno Desktop and Laufey](Deno_Desktop_and_Laufey.md) for the details of that overlap, which are `SpaceMonkey`'s account of his own fork.

## Native statuses, and copying Deno's issues into Dodo's repos (2026-11-24)

Also on 2026-11-24 `lishaduck` asked whether it is worth switching the board from status fields to [native statuses](https://github.blog/changelog/2026-11-23-issue-statuses-and-repository-boards-are-in-public-preview/), linking GitHub's changelog post announcing issue statuses and repository boards in public preview. `daniellacosse` said he wishes they could, but there are some issues in the board from the Deno project that the group cannot edit, so the custom status fields are what let the group set status on issues it does not own.

`lishaduck` then suggested copying those issues into the appropriate repos so the group can generally control its backlog: there are four of them, three of which are bugs in desktop. `daniellacosse` agreed, as long as they link back to the original issue — the hope was to be able to go back to the original issue and inform people that the bug was fixed in Dodo, and they would lose continuity with any updates on the source ticket, but linking back would work there too. `lishaduck` said he would be happy to do it, and later the same day reported, "Filed those issues!" `daniellacosse` said he would give `lishaduck` write permissions sometime that day, and later sent the invite. Whether the copies were filed as Dodo issues or elsewhere is not in the capture.

That promise ran into GitHub's permission model the same evening. `lishaduck` said he had organization permission to write to the board — enough to switch the Deno issues for the Dodo issues — but could not edit the status of `daniellacosse`'s issues, and did not think he had repository write access. In a thread `lishaduck` explained that organization members get the base permission set, which defaults to read, and laid out three options: set the base permission set to write, add people to individual repositories with whatever permissions, or create teams such as `@dodo/triage` and give those teams access to the appropriate repositories. `daniellacosse` said he is minimal-process until the group needs more and chose the first option, then reported the same evening, "done - base permission changed to write!"

## Related

- [Deno Core Working Group](Deno_Core_Working_Group.md): the group the roadmap is for.
- [Sustaining the fork](Fork_Sustainability.md): the fundraising and foundation items.
- [Dodo's identity and the economic reality](Dodo_Identity_and_Economics.md): where the triage board was recommended to new contributors.
- [Deno Desktop and Laufey](Deno_Desktop_and_Laufey.md): the far goal of Deno Desktop and Mobile.
- [TypeScript 7 and type-aware tooling](TypeScript_7_and_Tooling.md): the far goal of authoring its own dependency updates.
- [Foundation outreach and Bart's reply](Foundation_Outreach.md): the foundation and fundraising items.

## Sources

[^1]: [`are-we-dodo-yet/dodo` pull request 17](https://github.com/are-we-dodo-yet/dodo/pull/17), read through the GitHub API on 2026-10-31: open, created 2026-10-30, 261 additions and 259 deletions in 18 files; the repository `are-we-dodo-yet/dodo` had 77 stars and no releases.

[^2]: [`are-we-dodo-yet/.github`](https://github.com/are-we-dodo-yet/.github), read through the GitHub API on 2026-11-13: created 2026-11-11T18:52:06Z, last pushed 2026-11-11T18:55:16Z, description "About the Dodo Community", `profile/README.md` present.
