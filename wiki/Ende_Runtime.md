---
"@type": schema:SoftwareApplication
schema:name: Ende
schema:description: A Deno fork by Paul Anthony Webb that keeps the Deno namespace and drops Node compatibility, Deno Deploy, KV, and Jupyter; public since 2026-10-13, first release v2026.10.14, with its own docs site and standard library and a community forum announced 2026-12-16.
schema:applicationCategory: DeveloperApplication
schema:author:
  schema:name: Paul Anthony Webb
schema:sameAs:
  - https://blog.webb.page/WM-105
wazoo:source: dodo
wiki:priority: high
---

# Ende

The first concrete fork to come out of the working group, announced in [WM-105, "Beginning of the Ende"](https://blog.webb.page/WM-105) by Paul Anthony Webb (`netop://ウィビ` in the group, [NetOpWibby](https://github.com/NetOpWibby) on GitHub), and shared into the group's channel on 2026-10-11.

## What it is

A drop-in Deno fork. It keeps the namespace so existing imports resolve, and strips everything else. `netop://ウィビ` stated that Ende's identity "has been decided" as a runtime "for people who don't want all the extra stuff," serving as "a foundation for TypeScript apps" (2026-10-18).

## Roadmap as published

- No Node compatibility. The post's argument is that it was added for adoption and is not worth carrying.
- Deno Deploy, KV, and Jupyter are dropped.
- Per-module permissions, extending the permission model rather than replacing it.
- Sandboxes for running untrusted code, which is the use case the group's `w` described doing with Deno itself.
- Post-quantum cryptography in Web Crypto.
- Better binary output.

When the post was written, development happened on the author's own infrastructure at `eol.sh` and the post described a soft launch in December 2026. The project has since moved faster than that plan, as the next section records. `netop://ウィビ` also said in `#ende` on 2026-10-12 that `ChronVer` replaces `SemVer`, and that "no more distractions, period" is the scope rule.

## What has shipped

The `#ende` channel was opened for the project on 2026-10-12, and `netop://ウィビ` reported progress there as it happened. Times are UTC.

- **Public repositories, 2026-10-13.** He posted `theende/ende` and `theende/std` (the Ende standard library). The GitHub API read on 2026-10-29 shows `theende/ende` created 2026-10-13, written in Rust, last pushed 2026-10-27, with 116 stars, and `theende/std` created the same day with 6 stars.[^1]
- **Not a GitHub fork.** `CaptainLach` noticed on 2026-10-20 that the repository is not marked as a fork. `netop://ウィビ` said he forked it the ordinary way and then left the fork network in the repository settings, and `CaptainLach` confirmed it still has history. The API on 2026-10-29 reports `fork: false` for both Ende and Dodo.
- **CI.** His first green CI run on 2026-10-14 took over thirty minutes. After applying a set of optimizations an AI assistant suggested (warm caches on the primary branch, lint on Linux only, macOS jobs weekly and on demand, skip CI for documentation-only pushes) it dropped from 34 to 13 minutes by his own two linked runs. macOS jobs now run on Mondays at 06:00 UTC and Linux jobs on every push. See [CI and release cadence](CI_and_Release_Cadence.md).
- **First release, `v2026.10.14`,** announced 2026-10-17. By his description Ende was forked from Deno 2.9.7 with Deploy, KV, Jupyter, and especially Node.js compatibility removed. The release workflow ran for almost an hour. The API on 2026-10-29 shows `v2026.10.22` as the latest release.
- **Publishing and registry.** `ende publish` to JSR worked on 2026-10-15, under the `@ende` scope. See [JSR and the package registry](JSR_and_Package_Registry.md).
- **Documentation, 2026-10-21.** He made an Ende-first static site generator called Satz for the docs, with no npm packages or bundler and no bundled CSS framework, rather than use Lume. The docs went live at `docs.ende.sh`, and a "Coming from Deno" migration guide followed on 2026-10-28.
- **First product built on it.** On 2026-10-24 he said Disc, his schema-first TypeScript database, is the first released product built with Ende, and on 2026-10-22 that Disc and his API for `eol.sh` both ran on it.
- **Presence.** A Mastodon account on 2026-10-25, a Bluesky account on 2026-10-26, and a Lobsters thread he said he was pleasantly surprised was not hostile. `daniellacosse` shared a Reddit thread about Ende on 2026-10-22, and `netop://ウィビ` reported on 2026-10-23 that a comment on it was removed by the moderators.

## How it differs in practice

- **The `Deno` global is aliased,** so existing code that uses it should keep working (2026-10-17).
- **Anything that requests Node errors.** `npm:` specifiers fail with a message that npm packages are not supported. He found on 2026-10-21 that this also applies to dependencies of dependencies, so a project is only portable if nothing in its dependency graph uses `npm:`. He confirmed to `paula` on 2026-10-28 that a JSR package that itself uses npm packages therefore cannot be used either.
- **Not a drop-in replacement.** He said on 2026-10-22 that the homepage needs to make that clear, and `daniellacosse` suggested the image of a dinosaur too big to fit through the front door.
- **No bundling.** `paula` tried Ende for a game on 2026-10-26 and found it works the same as Deno except that it has no bundler: she used `Deno.bundle` to package client code for the browser and for a standalone app, and `Ende.transpile` does not exist (the `ende transpile` command does, but only transpiles TypeScript and JSX, as `daniellacosse` noted, and does not package files together). `netop://ウィビ` pointed out that `compile` produces a single executable. `daniellacosse` observed that `Deno.bundle` just wraps esbuild, so importing esbuild is a possible substitute, and said he also relies on bundling to build routes just in time. `netop://ウィビ` also said on 2026-10-26 that he migrated his blog from Deno to Ende, and `andy` suggested `esm.sh` for packages that used `npm:`. `Summer` gave the reason for the removal on 2026-11-10; see the release section below.
- **No nightlies or canaries.** He said on 2026-10-14 he saw no point and was ending them. `daniellacosse` answered that some people like them and noted that dynamic extensions would need nightlies to track V8's changes.

## The node-compatibility flag

On 2026-10-28 a participant proposed hiding Node compatibility behind a flag such as `--enable-node`. `daniellacosse` replied that this is roughly the plan for Dodo, toggling features including Node compatibility, but that Dodo had no build yet and was in a holding pattern awaiting a reply from "Bart". `netop://ウィビ` answered that such a flag would be load-bearing: removing Node from Ende took six commits and touched several places. `paula` said node support sits somewhere in between, that supporting npm is good, but some changes are insane, citing a change to `setTimeout` in Deno 2.8. `Summer` noted that losing `node:sqlite`, which Deno implemented natively, would hurt because it avoided needing a C FFI, and `netop://ウィビ` said SQLite is probably a good candidate for Ende's first extension. `daniellacosse` characterized the community as split on Node support with an emerging consensus on embeddability. These are participants' views, not measurements.

## Homepage live, SQLite, and npm migration (2026-10-29 to 2026-11-03)

- **Homepage.** `netop://ウィビ` shared a sneak peek of the new Ende homepage on 2026-10-29, saying he still had to make it responsive before deploying, and then that he had forgotten to add the logo to the footer. `lishaduck` suggested citing the Dahl quote used on it, pointing to a Hacker News item,[^2] so it would read less like a criticism of Deno's direction and more like Dahl's own view; `netop://ウィビ` replied that the "+" below the quote is a link for precisely that reason. On 2026-10-31 he announced: "WE'RE LIVE https://ende.sh".
- **Built-in SQLite.** On 2026-10-31 he said he had received another request for built-in SQLite, so it was on the roadmap. `andy` asked whether it makes sense as part of the runtime rather than a library, saying the requests are probably because "bun does it". `netop://ウィビ` replied that he had not figured that out yet, that scope creep is how Deno got to where it is now, and that if SQLite requires more than what web standards need, built-in makes sense, otherwise he would add it to Ende's standard library. `paula` said it would be good to test a native SQLite implementation against one with FFI, and pointed to `denodrivers/sqlite3`, which she said claims to be faster than `node:sqlite`.
- **Using npm packages without npm support.** `davey` asked on 2026-10-29 how he would use Ende if he relies on npm packages such as drizzle and zod: whether he would need to mirror them onto JSR and potentially fork them to remove Node-isms. The answers in the channel were: use `jsr:@zod/zod` (`paula`), use `esm.sh` (`netop://ウィビ`), and that JSR, regular HTTP(S) imports, and vendoring are all options, each potentially requiring removal of `node:` and `npm:` imports (another participant). On 2026-11-03 `Philakot` said he had noticed Ende will not support npm, wanted to keep using `npm:effect` in a production project after migrating to Ende, and asked whether Ende provides a guide for npm packages; he put the only way as copying the package into the project and adding imports to `ende.json` (or `import_map.json`). `paula` replied that a simple package can go through `esm.sh`, but one needing Node-specific things such as using the `node_modules` folder directly will not work. On 2026-11-04 `netop://ウィビ` replied to `Philakot`, pointing to the [Coming from Deno migration guide](https://docs.ende.sh/runtime/getting_started/coming_from_deno/) and saying that "because of the nature of my fork, breaking up with Node isn't a walk in the park."
- **GitHub Actions.** Asked on 2026-11-02 whether there is a usable Action to use Ende directly in GitHub Actions, `netop://ウィビ` answered: "Not yet!"
- **AI stance.** Asked the same day about his stance on AI, `netop://ウィビ` answered: "AI" does not exist, LLMs do, and he finds LLMs useful. That is his stated view, recorded here because it answers a question put to the project's author in its own channel.

## musl builds, and a text-encoding comparison (2026-11-05)

- **musl builds.** `𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素` asked on 2026-11-05 whether Ende supports musl builds on Linux. `netop://ウィビ` answered: "Nope." Asked what musl builds would add, `CaptainLach` said running in `FROM scratch` docker containers, and the asker said running on musl Linux distributions like Alpine without build hacks, "or at least without re-installing glibc". `daniellacosse` answered: "guys if you have to ask the answer is probably no".
- **Why static linking came up.** `netop://ウィビ` quoted an AI assistant's answer that a fully static musl binary cannot `dlopen`, so `Ende.dlopen`/FFI and Node-API addons would break. `CaptainLach` agreed, because a statically linked binary cannot dynamically link, then added that it can in fact do so if the binary reimplements the necessary mechanisms itself, linking his own post on the subject,[^3] "but in general no". The asker pointed out he had not asked about static linking. `CaptainLach` replied that in most places musl means static linking, even though dynamic linking with it is possible, and asked: "If your goal is not to have a single, portable binary, then why would you link with musl instead of glibc... Musl is not great for normal systems in many aspects, especially its allocator". The exchange establishes only that Ende has no musl build; the claims about what musl would break are the participants', not measurements.
- **Text-encoding labels.** The same participant shared a note testing 288 text encoding labels across JavaScript runtimes, described in its embed as "Text encoding label support per-JavaScript runtime. The ES column indicates whether the label has been defined by the WHATWG encoding standard." The note itself was not read here, so this page records only that it was shared, not what it found.

## DNT, and the Hono fix release (2026-11-05 to 2026-11-06)

- **DNT is the other direction.** `𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素` asked in `#ende` on 2026-11-05 whether there was a project called DNT that transpiled Node.js projects into Deno, and whether it was still available. `CaptainLach` corrected him: dnt is the opposite — it allows publishing JSR/Deno packages to npm — and added that, in his view, it never worked properly. The correction is the participants', not a check run here.
- **Hono fix release.** `netop://ウィビ` reported on 2026-11-06 a new Ende release accounting for an issue where someone tried to use Hono with Ende and was blocked: Hono's `middlewares/context-storage` export relies on the `node:async_hooks` built-in, per [theende/ende#10](https://github.com/theende/ende/issues/10). The GitHub API read on 2026-11-07 shows that issue closed, and the release published just before his message was `v2026.11.05` (2026-11-06T00:52Z).[^4] He also said he had updated the CI runners to the latest Node.js versions, and that he has yet to create a GitHub Action for Ende — that is on his TODO now.

## Release v2026.11.06, and TypeScript 7 next (2026-11-06 to 2026-11-07)

- **Release `v2026.11.06`.** `netop://ウィビ` announced it on 2026-11-06, linking the [release](https://github.com/theende/ende/releases/tag/v2026.11.06): security fixes from upstream Deno and updates to dependencies with advisories. DNS resolution is improved on macOS, reading the system config over `/etc/resolv.conf`.[^5]
- **Triaging Deno's backlog.** He said he had triaged Deno's remaining issues and pull requests for relevance to Ende, porting merged fixes his fork base had not caught and open pull requests that fix inherited bugs.
- **TypeScript 7 next.** After these fixes land, he said he will look at adding TypeScript 7 to Ende. He noted Deno had started on a native TypeScript compiler and reverted it, linking [denoland/deno#37088](https://github.com/denoland/deno/pull/37088) and [#37057](https://github.com/denoland/deno/pull/37057): the first removes the native TypeScript compiler module, the second restores the in-process checker as the `deno check` backend.[^6] See [TypeScript 7 and type-aware tooling](TypeScript_7_and_Tooling.md).

## Windows desktop fixes, and a possible release (2026-11-07)

- **WebView2 user data folder.** `netop://ウィビ` reported on 2026-11-07 that upstream desktop issues on Windows are fixed in Ende, linking [commit `fd625c73`](https://github.com/theende/ende/commit/fd625c73ca8dd8e2cd90ade78407fd19b7b2e099): “fix(desktop): give each Windows app its own WebView2 user data folder.”[^7] Laufey's WebView2 backend passes no user data folder, so WebView2 keeps its data next to the exe; under Program Files, where the MSI installs the app, a normal user cannot write there, so the app gets `E_ACCESSDENIED` and a blank window — the same Windows installer problem (`#36768`) `Tadda` cited on 2026-10-17. The fix defaults the folder to `%LOCALAPPDATA%\<identifier>\WebView2`, keyed by the app's reverse-DNS identifier, unless the user set it. See [Deno Desktop and Laufey](Deno_Desktop_and_Laufey.md).
- **A release may follow.** He said he might cut a new release that weekend, with some other fixes he wanted to include. No release was named in the capture.

## Release v2026.11.10, and why `bundle` is gone (2026-11-10)

- **Release `v2026.11.10`.** `netop://ウィビ` announced it in `#ende` on 2026-11-10, linking the [release](https://github.com/theende/ende/releases/tag/v2026.11.10): TypeScript 7 type checking behind `--unstable-tsc7`, a stable `app://` origin so desktop apps' web storage persists on macOS and Windows, web API updates, and CLI bug fixes. The GitHub API read on 2026-11-11 shows the release published 2026-11-10T02:43:12Z.[^8] See [TypeScript 7 and type-aware tooling](TypeScript_7_and_Tooling.md).
- **Why there is no `bundle`.** `Varethiel` asked why Ende does not support `bundle`. `Summer` answered by linking [commit `f4cd06cd`](https://github.com/theende/ende/commit/f4cd06cd80a1d14af6d5b74230b766cfc86b76aa): the bundler downloaded esbuild through the npm registry machinery that is being removed along with the rest of Node/npm compatibility, so the commit removed the `bundle` subcommand, the unstable bundle feature, `Ende.bundle`, the `ext/bundle` crate, and `compile`'s `--bundle`/`--minify` flags, leaving `ende compile` without those flags unchanged. The commit is dated 2026-10-14.[^9] `Summer` added that esbuild itself is still usable, pointing to its [getting-started guide](https://esbuild.github.io/getting-started/) and its [browser API](https://esbuild.github.io/api/#browser) run under Ende through an npm-to-esm service.
- **Deno's own `bundle`.** `𐑛𐑦𐑕𐑣𐑸𐑯𐑦 | 最不調和の伝播者 | 異議の元素` said Deno deprecated `deno bundle` quite a while ago, and that he had been forced to use an ESBuild adapter to vendor several JSR projects. `CaptainLach` replied that they undeprecated it later. Those are the participants' claims, not a check run here.

## Roadmap and changelog pages (2026-11-17)

On 2026-11-17 `netop://ウィビ` shared two links in `#ende`: the Ende roadmap at <https://ende.sh/roadmap> and the changelog at <https://ende.sh/changelog>. Both pages resolve, read 2026-11-18.[^10]

The roadmap page lists planned work in four sections: Security (per-module permissions, sandboxes for untrusted code, dependency audit via `ende audit`, post-quantum cryptography in Web Crypto and TLS), Tooling (a first-class package manager for Ende modules, custom module resolvers, LSP updates, and `ende migrate`, a codemod converting Deno projects), Output (better binary output and startup snapshots), and Maintenance (upstream security tracking for V8 and Rustls fixes, a documented security policy, and a support policy for which ChronVer releases get security backports and for how long). The per-module permissions, sandboxes, post-quantum cryptography, and better binary output items match the 2026-10-11 post's roadmap above; the rest — the package manager, resolvers, `ende migrate`, snapshots, and the maintenance items — are new as published items.

The changelog page's latest entry is `v2026.11.10`, matching the release recorded above, with earlier entries running back to `v2026.10.14`, which notes that Ende was forked from Deno 2.9.7.

## Extensions work, and a next release coming (2026-11-29)

On 2026-11-29 `netop://ウィビ` said in `#general` that he had "been doing a lot of extensions work over the past week or so" and that "next Ende release is gonna be something." No release date or version was named in the capture.

## No `requestIdleCallback`, and a release in progress (2026-12-01 to 2026-12-02)

- **`requestIdleCallback`.** On 2026-12-01 in `#ende` `𐑛𐑦𐑕𐑣𐑸𐑯𐑦 | 最不調和の伝播者 | 異議の元素` asked whether Ende has an equivalent of [`requestIdleCallback`](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestIdleCallback). `netop://ウィビ` answered: "Nope. How would you use this in Ende?" No use case was given in the capture, so the question ends there.
- **A release in progress.** The same day in `#general` `netop://ウィビ` said he was publishing a release that day anyway, and that the extensions work of the past week had meant exploring security holes — said in the thread about the deno2shell sandbox-escape report; see [Deno permission-model security](Deno_Permission_Model_Security.md). Hours later, at 2026-12-02T00:34:54Z in `#ende`, he said "Github is fucking up my release pipeline, hella annoying." `daniellacosse` answered with a joke about letting `netop://ウィビ` finish his own GitHub so he can get off GitHub. No release version was named in either capture. The release had landed by the next morning; see the section below.

## A release out, extensions docs, and a nodeModulesDir question (2026-12-02)

On 2026-12-02 in `#ende` `netop://ウィビ` said the release was out, but that he was not making an announcement post until the morning. No version was named. He linked the docs that carry the release's substance: [extensions](https://docs.ende.sh/runtime/fundamentals/extensions), [sandboxed dependencies](https://docs.ende.sh/runtime/fundamentals/sandboxed_dependencies), [`ende grants`](https://docs.ende.sh/runtime/reference/cli/grants), and [private repositories](https://docs.ende.sh/runtime/packages/private_repositories#matching-hosts). He said he would also be pushing up an examples repository showcasing extensions functionality. See [Per-package permissions](Per_Package_Permissions.md) and [Sandboxed extension boundary](Sandboxed_Extension_Boundary.md) for the permissions work behind those docs.

The same day `𐑛𐑦𐑕𐑣𐑸𐑯𐑦 | 最不調和の伝播者 | 異議の元素` suggested the warning `"nodeModulesDir" field is not supported in Ende and is ignored` could be disabled when `nodeModulesDir` is set to `"none"`. `netop://ウィビ` answered that that would not make sense when the field could just be removed; the asker said it needs to be present in `deno.json` to avoid NPM, and `netop://ウィビ` asked, "What about `ende.json`?" The exchange ends there, with no change recorded.

## Release v2026.12.01 (2026-12-03)

On 2026-12-03 in `#ende` `netop://ウィビ` shared the release: [v2026.12.01](https://github.com/theende/ende/releases/tag/v2026.12.01), published 2026-12-02T02:34:46Z, read through the GitHub API on 2026-12-05.[^11] Its highlights are sandboxed extensions (`extension:` imports, each extension in its own worker, the app's grant intersected with the extension's manifest, `ende.lock` pinning source, manifest, grant, and per-file hashes); per-package permissions (`isolate` rules in `ende.json`, chosen dependencies in their own worker with narrowed permissions); `Ende.openRoot` (unstable, `--unstable-fs`), traversal-resistant file access; a more predictable CLI; improved permission management; and Unicode 17 support. This is the release whose pipeline trouble was recorded in the section above, and whose extensions docs were linked the day before.

## Release v2026.12.07 (2026-12-08)

On 2026-12-08 in `#ende` `netop://ウィビ` shared the release: [v2026.12.07](https://github.com/theende/ende/releases/tag/v2026.12.07), linking the release tag and the announcement posts on [pr.inc.sh](https://pr.inc.sh/@ende/statuses/01M9A1GAP488CC7S1Z3G5TRZ46) and [Bluesky](https://bsky.app/profile/ende.sh/post/3n4543gdmm22o). Per the release notes as quoted in the capture, the release "enhances security and stability by tightening permission checks and ensuring internal components remain isolated from user code" and "improves system robustness by converting various crash scenarios into manageable errors", and upgrading is recommended. The notes' "Changes that may need action" section and the sentence beginning "We're nearly through the security portion of ou…" are truncated in the capture, so this page records only the quoted highlights. The release's published timestamp was not read from the GitHub API here.

## Global augmentation and `deno publish` (2026-12-11)

On 2026-12-11 in `#ende` `𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素` reported what they called probably a bug in Ende: neither including `global`-augmenting `.d.(m)?ts` files in `(deno|ende).json` nor declaring `/// <reference path="./whatwg.d.mts" />` lets `deno publish` pass type checks on the globals those files supply. They said it also exists in Deno 2.9.9 and that they would file a bug report upstream later. `netop://ウィビ` said he would roll the report into a private vulnerability fix he was in the middle of, then added that the bug apparently exists in Deno 2.9.7 as well. Those version claims are the participants', not checked here.

His explanation, quoted in the channel, is that the refusal itself is right: the reduced types are what people who install the package from JSR type-check against, they do not get the author's `compilerOptions.types`, and if publish let it through, every user would get the same TS2304; JSR does not support public APIs that rely on global augmentation, and importing the `.d.mts` directly would make fast check report `unsupported-global-module`. The bug, as he put it, is that the refusal shows up as an error instead of alerting the author that they should not do that. The reporter answered that this is poor support for experimental web APIs like `Float16Array` and `WebSocketStream`, and asked about `/// <reference>`, which should make consumers include the explicitly referenced global augmentations and errors out as well. `netop://ウィビ` replied that that should still work when publishing with `--allow-slow-types`, and that making Ende's fast check keep `/// <reference path>` so the global reaches users would mean Ende packages can change users' globals, which he called terrible for security. No fix or upstream filing is recorded in the capture.

The security framing was questioned the next day. On 2026-12-12 in `#ende` `lishaduck` said allowing global-augmenting types is non-ideal and they fully support banning it, but asked how it would affect security, beyond encouraging APIs that augment globals. `𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素` answered that it is "more or less a sanitisation thing" and that, security-wise, they do not really see it either. That leaves the 2026-12-11 claim that packages changing users' globals would be terrible for security standing as `netop://ウィビ`'s position, with two other participants unconvinced of the security angle; no resolution is recorded.

## Overwriting without consent (2026-12-13)

On 2026-12-13 in `#ende` `netop://ウィビ` stated a general security position: "Overwriting a user's _anything_ without explicit consent is an attack vector. That's enough for me. If I could enumerate the ways _how_, I'd be a hacker. Those people are much more clever than I am." The capture carries no preceding thread, so what overwriting he was answering is not in the record; the statement stands as his stated rule, in line with the consent framing of the global-augmentation exchange above and the permissions work in [Per-package permissions](Per_Package_Permissions.md).

## A community forum (2026-12-16)

On 2026-12-16 in `#ende` `netop://ウィビ` announced that Ende now has a forum at [imagination.industries/ende](https://imagination.industries/ende), linking the announcement posts on [pr.inc.sh](https://pr.inc.sh/@ende/statuses/01MA0BBXEW6YN33VT8DV0CMTFG) and [Bluesky](https://bsky.app/profile/ende.sh/post/3n4sv5dqztk2p). The announcement's claim is that forums are better for community than platforms like Mastodon, Bluesky, and Discord, and that major updates will still be announced on those accounts while everything else moves to the forum. That is the project's stated direction, not a measured outcome. `Sandeep Kumar Kuanar✌🏼` said he had just signed up and praised the interface and the signup feel; `netop://ウィビ` said one of his Mastodon buddies built it and that it is still alpha. Read on 2026-12-19, the forum page loads as "Ende · the modern TypeScript runtime for serious devs", described as a community space for Ende users and enthusiasts, with Roadmap and Intro to Ende topics.[^12]

## How Ende is funded (2026-12-03)

On 2026-12-03 in `#general` `Sandeep Kumar Kuanar✌🏼` asked how Ende is funded and whether it is open source. `netop://ウィビ` answered, "Ah, it's not funded." `daniellacosse` called it "self-funded", and `Sandeep Kumar Kuanar✌🏼` called it "Bootstrapped", adding that he hoped `netop://ウィビ` was not burning out. Whether it is open source was not answered in the capture. The same day `netop://ウィビ` said he had to clean up his extensions example repository, but that it would be up that day — the examples repository he had said on 2026-12-02 he would push up to showcase extensions functionality.

## Security notes raised in the channel

`Summer`, on 2026-10-27, told `netop://ウィビ` that a repository setting, shown in a screenshot that is not in the capture, needed to be enabled for Ende to accept security reports. He first said it apparently costs money, then that the setting was only complaining because of the organization's one private repository. `Summer` also described two behaviors of Deno's permission model as intentional rather than reportable: `--allow-read` and `--allow-write` scoped to a folder do not restrict where symlinks inside it lead, and the `DENO_PERMISSION_BROKER_PATH` mechanism returns only a yes or no rather than a file descriptor, which `Summer` called open to a time-of-check-to-time-of-use race. `Summer` suggested enforcing the boundary with Landlock on Linux. These are `Summer`'s own claims and were not checked here. `Summer` raised the same points again in `#general` on 2026-11-08, and `SpaceMonkey` answered with fixes queued for his own Deno fork; see [Deno permission-model security](Deno_Permission_Model_Security.md). See [Per-package permissions](Per_Package_Permissions.md) for the group's wider permission discussion.

## Why it matters to the group

It splits the fork question in two. Ende is the stripped fork; the compatibility fork that most of the group said they wanted still has no name, repository, or maintainer. See [Deno fork options and naming](Deno_Fork_Options.md).

The post also supplies the argument for urgency. It points at Disc, Deno's Postgres client, as the pattern to avoid: the team moved to Vercel, the community was handed a blessed fork, and it stopped receiving updates. The post's framing is that a fork organized after the maintainers leave is already late.

## Facts to verify before relying on this page

- The roadmap list above is from the 2026-10-11 post. Of it, removal of Node compatibility, Deploy, KV, and Jupyter is confirmed shipped by the release notes the author linked; per-module permissions, sandboxes, post-quantum cryptography, and better binary output are not shown to have shipped by anything in the record.
- The earlier statement on this page that Ende had no public repository and a December soft launch was true of the 2026-10-11 post and is superseded: the repository was posted on 2026-10-13 and the first release followed on 2026-10-14.
- Star counts, release tags, and push dates above were read from the GitHub API on 2026-10-29 and drift.
- `daniellacosse`'s remark on 2026-10-21 that Ende has more stars than Dodo held when read on 2026-10-29: 116 stars for `theende/ende` against 75 for `are-we-dodo-yet/dodo`.[^1]

## Sources

[^1]: GitHub API, read 2026-10-29: `theende/ende` (created 2026-10-13, 116 stars, last pushed 2026-10-27, latest release `v2026.10.22`), `theende/std` (created 2026-10-13, 6 stars), and `are-we-dodo-yet/dodo` (created 2026-10-12, 75 stars, last pushed 2026-10-21).

[^2]: [Hacker News item 50023277](https://news.ycombinator.com/item?id=50023277): the Dahl quote citation `lishaduck` pointed to on 2026-10-30. The quote's wording and attribution are as presented in that item, not independently checked here.

[^3]: [wine vs champagne](https://delta.rocks/blog/lach-stuff/champagne): the post `CaptainLach` linked on 2026-11-05 for reimplementing dynamic linking inside a statically linked binary. Not read here.

[^4]: GitHub API, read 2026-11-07: `theende/ende` issue #10 ("Hono is not compatible with Ende for lock purposes") closed; release `v2026.11.05` published 2026-11-06T00:52:22Z.

[^5]: [theende/ende `v2026.11.06`](https://github.com/theende/ende/releases/tag/v2026.11.06): the tag page linked in the announcement, confirmed to resolve on 2026-11-08. The GitHub API was rate-limited for unauthenticated reads that day, so the release's published timestamp was not read from the API; the announcement message is timestamped 2026-11-06T23:45:19Z.

[^6]: [denoland/deno#37057](https://github.com/denoland/deno/pull/37057), "revert: type-check with native tsc by default", read 2026-11-08: reverts #35938 to restore the in-process TypeScript checker for `deno check`, as the first step in rolling back the TypeScript migration for compatible canary builds. [denoland/deno#37088](https://github.com/denoland/deno/pull/37088), "revert: remove the native TypeScript compiler module": title and open state read through the GitHub API on 2026-11-08; its merged state was not read.

[^7]: [theende/ende commit `fd625c73`](https://github.com/theende/ende/commit/fd625c73ca8dd8e2cd90ade78407fd19b7b2e099), “fix(desktop): give each Windows app its own WebView2 user data folder”: commit page read 2026-11-09; the diff matches the capture's description, including the `E_ACCESSDENIED` and blank-window failure under Program Files.

[^8]: [theende/ende `v2026.11.10`](https://github.com/theende/ende/releases/tag/v2026.11.10), read through the GitHub API on 2026-11-11: published 2026-11-10T02:43:12Z.

[^9]: [theende/ende commit `f4cd06cd`](https://github.com/theende/ende/commit/f4cd06cd80a1d14af6d5b74230b766cfc86b76aa), "feat!: remove `ende bundle`, `compile --bundle` and Ende.bundle", read through the GitHub API on 2026-11-11: authored 2026-10-14 by `netop://ウィビ`; the message matches the removal `Summer` described.

[^10]: [Ende roadmap](https://ende.sh/roadmap) and [Ende changelog](https://ende.sh/changelog), read 2026-11-18: both pages load; the roadmap lists the four sections summarized above and the changelog's latest entry is `v2026.11.10`.

[^11]: [theende/ende v2026.12.01](https://github.com/theende/ende/releases/tag/v2026.12.01), read through the GitHub API on 2026-12-05: published 2026-12-02T02:34:46Z; highlights are sandboxed extensions, per-package permissions, `Ende.openRoot`, a more predictable CLI, improved permission management, and Unicode 17 support.

[^12]: [Ende forum](https://imagination.industries/ende), read 2026-12-19: the page loads with the title "Ende · the modern TypeScript runtime for serious devs" and the description "Community space for Ende users and enthusiasts", with Roadmap and Intro to Ende topics. The announcement posts `netop://ウィビ` linked on 2026-12-16 are [pr.inc.sh](https://pr.inc.sh/@ende/statuses/01MA0BBXEW6YN33VT8DV0CMTFG) and [Bluesky](https://bsky.app/profile/ende.sh/post/3n4sv5dqztk2p).
