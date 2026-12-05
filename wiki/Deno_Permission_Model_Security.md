---
"@type": schema:TechArticle
schema:name: Deno permission-model security
schema:description: The 2026-11-08 #general thread in which Summer argued Deno's permission flags carry undocumented footguns, SpaceMonkey answered with a kernel-enforcement plan for his Denext fork of Deno, and Summer pointed to three upstream Deno issues; plus a 2026-11-24 #brainstorm note assigning the openRoot and permission-broker work to SpaceMonkey, the 2026-12-01 deno2shell report of an unpatched sandbox escape in Deno 2.8.3 to 2.9.8 with the group's first reading of whether it reaches Ende, the 2026-12-02 follow-up in which CaptainLach said he had validated two of the three claims and would push fixes to Dodo, and netop://ウィビ reported a Claude-assisted reading of whether each reaches Ende, and the 2026-12-04 note in which CaptainLach said upstream had fixed one part of deno2shell, maybe two.
wazoo:source: dodo
wiki:priority: medium
---

# Deno permission-model security

On 2026-11-08 (UTC), `Summer` and `SpaceMonkey` argued in `#general` about whether Deno's permission flags are a sandbox at all. `Summer` opened by sharing a 2024 blog post criticizing Deno's security model,[^1] and `SpaceMonkey` answered with a long AI-generated summary and a plan to fix the problems in his own fork of Deno, built for his Denext application framework. The thread is the group's sharpest statement of the permission model's limits, and it connects to `Summer`'s earlier security notes in `#ende` and to the per-package permissions discussion.

## Summer's critique

`Summer` shared [“I’m not a fan of Deno’s security model”](https://goldstein.lol/posts/deno-security/), published 2024-08-31, and summarized its point in her own words: “I don't think there is a single permission flag for deno that doesn't have a secret undocumented footgun understanding of security.” Her proposal was that `--no-prompt` should “actually lock things down with landlock/pledge/namespaces at least”.

The post she linked makes two arguments. The first is the prompts problem: the permission prompt is printed on a terminal that untrusted code can also write to and read from, so malicious code can hide the prompt with terminal colors, pre-feed approval into stdin, or trick the terminal into feeding approval. The second is the `--allow-run` problem: `--allow-run=uname` resolves `uname` through `PATH`, which the child process's environment can redirect, and environment variables such as `LD_PRELOAD` can make the dynamic loader run arbitrary code on load; the post says Deno patched the `LD_` case by disallowing those variables, but that this fixes one escape while the larger problem — “permission to run a single command” is mostly not a useful concept — remains. Its conclusion is that the Deno process “is not actually sandboxed, it only pretends it is,” and that the permissions give a false sense of security. The post ends by recommending `bwrap` for untrusted code and asking readers not to harass Deno's developers. Those are the post's claims, read here on 2026-11-09; the group did not re-check them.

## SpaceMonkey's answer: kernel enforcement in the Denext fork

`SpaceMonkey` replied with a long block pasted from a Claude Code session, introduced as “Claude agrees with you even more than the post...” The pasted summary said `Summer`'s “every flag has an undocumented footgun” line was overstated but right in direction, and listed the footguns:

- `--allow-run`: full trust, effectively.
- `--allow-ffi`: full trust.
- `--allow-write`: write access to `~/.bashrc`, `deno.json`, or `node_modules` turns into running code.
- `--allow-env`: exposes secrets, and can change how libc behaves.
- `--allow-net`: includes localhost, so code can reach local services and cloud metadata endpoints.

It added that Deno's docs do warn about run and ffi, so not every one is undocumented, but that the implications of write, env, and net “aren't spelled out anywhere a typical user would notice.”

The summary's sharpest point, in its own words, was that prompting is “fundamentally at odds with kernel enforcement”: Landlock, pledge, seccomp, and Seatbelt can only narrow what a process may do, and once applied nothing can widen it, while prompting needs to grant a new permission mid-run — so the permission set must be fixed at startup, “which is exactly when it can be compiled into kernel.”

`SpaceMonkey` said he manages a fork of Deno for his Denext application framework, at `Brainwires/deno`, which he does not distribute outside Denext but which anyone can build themselves. He said the fork would address the critique with kernel enforcement — Landlock/seccomp on Linux, Seatbelt on macOS, AppContainer and job objects on Windows later — switching on automatically whenever the permission set is fixed: `--no-prompt`, no TTY, compiled binaries, packaged desktop apps. Prompting would stay as the interactive guardrail mode. He said the fork already runs npm lifecycle scripts jailed this way. He also listed the footguns as queued work:

- allow scopes checked against the resolved symlink target (deny scopes already are)
- the permission broker handing back an open fd/handle instead of yes/no (TOCTOU)
- `Deno.permissions.names` plus deny-by-default worker permissions, so reduced workers are actually safe
- net allow/deny with proxies audited and documented (proxy env vars are already snapshotted before user code)
- terminal state reset before the prompt (stdin is already flushed)
- opt-in clean environment for `--allow-run`, “which is spelled out as full trust”

He said the docs would be reworded to “least-privilege guardrails” until the kernel mode is on, and that private vulnerability reporting is enabled for the runtime, linking the advisory form.[^2] None of this was checked here: the fork's repository was not read, and the queued items are his plan, not shipped work.

## The core of the disagreement

`SpaceMonkey` then restated the problem in his own words: “Fair. The core problem is that the permission flags are checks inside Deno's own APIs, not a sandbox. Anything that reaches the OS another way (FFI, a subprocess, a native addon) isn't held to them, and the docs never said that plainly.” That restatement is the point on which the two agreed: the flags guard Deno's own APIs, not the process.

`Summer` added three further points of her own:

- net allow/deny “used to act weird when combined with proxies”
- “there is no way to introspect what possible categories of permissions there are in deno, so its impossible to make a worker thread with a reduced subset of permissions safely”
- “every aspect of deno's security shirks best practices, or even just like... practices full stop”

## Three upstream issues

`Summer` then linked three upstream Deno items, saying “its more these issues”:[^3][^4][^5]

- [Traversal-resistant file APIs / Go's `openRoot`](https://github.com/denoland/deno/discussions/36651) — a discussion proposing `Deno.openRoot`, so file access stays inside a chosen root even across symlinks, and noting there is “practically zero way of avoiding TOCTOU issues currently.”
- [Desktop: Allow verifying sender of messages over desktop bindings for security](https://github.com/denoland/deno/issues/36861) — quotes Electron's security checklist item 17, validate the sender of all IPC messages.
- [Desktop: Expose an equivielent of 'will-navigate' event with `preventDefault` support for security](https://github.com/denoland/deno/issues/36860) — quotes Electron's checklist item 13, disable or limit navigation.

The two desktop issues are the same Electron checklist items 13 and 17 that `Summer` said on 2026-10-30 were impossible in Deno Desktop; see [Deno Desktop and Laufey](Deno_Desktop_and_Laufey.md). `SpaceMonkey` replied “We'll do all three, no problem... Action runners are a b1tch (already backlogged), but I should have it done in a couple weeks (AI's guess).” That is his estimate for his fork, not a commitment from Deno or the group.

## The LLM-paste exchange

`Summer` asked him: “and pls no more llm paste to me, sorry.” `SpaceMonkey` apologized, said to talk to him directly instead, and said he has autism, is not the best at typing, and had been working all night. `Summer` joked that she was “born always being right,” and that a robot acknowledging it “doesn't do much for me” since it will forget within seconds. The exchange is recorded because it is the thread's own turn: the AI-generated summary was the medium of the reply, and the recipient asked for it to stop.

## Connection to the earlier record

This thread repeats, with a respondent, the points `Summer` first raised in `#ende` on 2026-10-27: that `--allow-read` and `--allow-write` scoped to a folder do not restrict where symlinks inside it lead, that the permission broker returns only yes or no rather than a file descriptor (open to a time-of-check-to-time-of-use race), and that the boundary should be enforced with Landlock on Linux. See [Ende](Ende_Runtime.md). `SpaceMonkey`'s queued fixes address exactly those three items — symlink-resolved allow scopes, an fd-returning broker, and kernel enforcement — in his fork rather than in Deno or Ende.

## openRoot and the permission broker assigned (2026-11-24)

On 2026-11-24 in `#brainstorm` `daniellacosse` said it sounds like the group can start with `openRoot` and the permission broker, and that he would assign those to `SpaceMonkey`. `SpaceMonkey` agreed: "That works 🙂". `SpaceMonkey` added that `Summer`'s suggestions regarding permissions are still experimental and need testing. That is the first assignment of the two items `Summer` linked on 2026-11-08 — the traversal-resistant file APIs discussion and the fd-returning broker — to a person; see [Deno Desktop and Laufey](Deno_Desktop_and_Laufey.md) for the Denext work `SpaceMonkey` was already doing against the triage board the same day.

## deno2shell: an unpatched sandbox escape (2026-12-01)

On 2026-12-01 in `#general` `CaptainLach` shared [deno2shell](https://opensec.in/blog/deno2shell), a post by OpenSec published the same day. The post's claims, read here on 2026-12-02, are:[^6]

- A JavaScript file holding no permissions can make Deno run a shell command: the post rates it critical, CVSS 9.3, and says it is unpatched in Deno 2.8.3 to 2.9.8, with no fixed release yet.
- There are two escapes with separate root causes, plus a third bug: a double free in Deno's own HTTP/1.1 server path, added in 2.8.3, in which two response objects end up owning the same native state; a use-after-free on a native stream handle, which the post calls a regression of CVE-2024-27934 — fixed in Deno 1.40.3, no longer holding since 2.9.0; and a file read with no `--allow-read` of any file the Deno user can read.
- The root cause in both escapes is where Deno hands a JavaScript object a raw pointer into Rust memory, past what the compiler can check: the post calls those seams "a few hundred lines" and says the sandbox is only as strong as them.
- OpenSec says it reported both escapes, the file read, and three related findings to the Deno team on 2026-11-20 through GitHub Security Advisories, and had no reply since — no acknowledgement, no triage, no questions — and that earlier vulnerabilities it reported on 2026-09-18 are also still unacknowledged. Its advice until a fix ships is to treat the permission flags as a convenience, not a boundary, and to run untrusted Deno code behind its own user, container, or microVM.
- The post also says no human wrote the exploits: its white-box harness Antara "read Deno's source, found both escapes and the file read, and built each exploit by itself." That is the post's own claim about its method, not a check run here.

`CaptainLach` said he had found two of the three problems the post describes, and added: "Node support strikes again, this is in their libuv compat". `daniellacosse` replied that he believed that means Ende is ok. `CaptainLach` answered that Deno itself added the relevant code to the core, that the changes were introduced in Node-compatibility-related commits, and that from a first glance both affect Ende too — he did not say which of the three problems he had not found. `netop://ウィビ` replied "That remains to be seen," and said he was publishing a release that day anyway, and that the extensions work he had done over the past week had meant exploring security holes. Whether Ende is affected was unresolved in that capture; the next day's reading is in the section below, and the release is in [Ende](Ende_Runtime.md).

## The deno2shell follow-up (2026-12-02)

On 2026-12-02 in `#general` the thread continued, with the participants disagreeing about the disclosure itself and starting to check the claims.

`davey` said it was "in a weird way its nice to see Deno getting some attention", and that the disclosure — ten days earlier, through one communication channel that might be easy to miss after a buyout — seemed "a bit rushed to publish". `CaptainLach` answered that the vulnerability was allegedly reported to Deno and had no response from a team that had promised security patches, and that OpenSec had allegedly reported more: on 2026-09-18 it reported earlier Deno vulnerabilities that are still unacknowledged. He added that "given that vulnerabilities ARE here, it is disingenuous to say that deno is the secure runtime right now", and that he had updated CEF from 149 to 158 and "it seems it fixed multiple vulnerabilities too".

`davey` asked whether `CaptainLach` had validated the exploit claims, since the post did not publish the methods. `CaptainLach` said he had found two of the three mentioned, that the third is "too broad", and that he would "push the fixes to dodo soon unless we will hear anything from deno". He added that he did not know who might be susceptible to the problems "except deno classic deploy, but they are still annoying".

`daniellacosse` asked whether he should post something to the Deno Discord, saying he felt that since the problems had been known for a while, "it should be okay?"

`netop://ウィビ` shared a Claude-assisted reading of the three claims against Ende, with the caveat that it was matched against the news write-up's description and that, with no advisory or proof of concept, he could not confirm Ende is exploitable, or that it isn't:[^7]

- **The HTTP/1.1 server double free: the code is in Ende; whether the bug is fixed is unknown.** The new server came in with upstream commit `92a7dae813` ("add Deno-owned HTTP/1.1 serve path"), first released in v2.8.3, and Ende has it. The analysis points at `NativeResponseCell` (`ext/http/service.rs:341`), whose create/take/drop operations are in `ext/http/http_next.rs` around line 3078, with the JavaScript side in `ext/fetch/23_response.js` around lines 275–290. Ende has many later fixes in this area, but nothing in the tree shows whether the reported double free is one of them, and how it could be triggered was not dug into — the analysis says that needs a careful, deliberate audit rather than a side quest.
- **The old CVE-2024-27934 coming back: probably closed in Ende.** The likely cause is the internal loader functions being reachable from user code; upstream fixed that in `dcf76a49f1` (#36013), which is in Ende's history. `runtime/js/99_main.js:735-736` removes both loaders from the copy of core that scripts can see, `__bootstrap` is deleted after startup, and the ops scripts can reach are cut down to an allowlist. Most of the original CVE's code lived in `ext/node`, which Ende removed; `ext/ffi` still uses raw pointers, but only with `--allow-ffi`.
- **The file read without `--allow-read`: not found.** The nearest candidate is v2.8.3's "allow non-recursive reads/writes on ancestors of deny" (`2655d4480b`), which was not checked in depth.

He said he was running a full audit, and suggested finding a collection of Rust best practices and applying it to the Rust side: "Being forks of Deno, we're gonna keep running into inherited CVEs as long as the core code stays the same. Ensuring the Rust parts are as idiomatic as possible changes a lot and hopefully, reduces attack surface." `daniellacosse` pointed him to `#rust-resources` for anything he found; see [Rust upskilling for the fork](Rust_Upskilling.md).

## The deno2shell follow-up, continued (2026-12-04)

On 2026-12-04 in `#brainstorm` `CaptainLach` said upstream had fixed one part of deno2shell: "Actually, maybe two, the fix for the third one was already published, and v8 update seems weird". He did not say which parts were fixed, and the remark about the V8 update is his own aside; the V8 move itself is in [Deno fork options and naming](Deno_Fork_Options.md). This follows his 2026-12-02 statement that he had found two of the three problems the post describes, that the third is "too broad", and that he would push fixes to Dodo unless Deno was heard from.

## Where it stands

Nothing was filed by the group: the three linked items are existing Deno issues and a discussion, pointed to rather than created. Upstream has fixed one part of the deno2shell report, possibly two, per `CaptainLach` on 2026-12-04 — he did not say which parts. `SpaceMonkey`'s kernel-enforcement plan is his own fork's roadmap. The open questions the thread leaves are the ones `Summer` raised: whether a worker can ever get a safely reduced permission set without a way to enumerate the permission categories, and whether the net allow/deny behavior with proxies is documented anywhere.

## Related

- [Per-package permissions](Per_Package_Permissions.md): the group's wider permission discussion, including worker-per-package isolation and the `Deno.permissions` introspection gap.
- [Deno Desktop and Laufey](Deno_Desktop_and_Laufey.md): the desktop surface the linked issues 36860 and 36861 concern, and where `Summer` first raised Electron checklist items 13 and 17.
- [Ende](Ende_Runtime.md): where `Summer` first raised the symlink, broker, and Landlock points on 2026-10-27.
- [Killer App Framework](Killer_App_Framework.md): the other place `SpaceMonkey`'s Denext framework appears.
- [Deno Core Working Group](Deno_Core_Working_Group.md): the group's position on keeping the permission model.

## Sources

[^1]: [“I’m not a fan of Deno’s security model”](https://goldstein.lol/posts/deno-security/), published 2024-08-31, read 2026-11-09: the prompts problem and the `--allow-run` problem, as summarized above. The claims are the post's, not the group's.

[^2]: [Brainwires/deno security advisories](https://github.com/Brainwires/deno/security/advisories/new): the private vulnerability-reporting form `SpaceMonkey` linked on 2026-11-08. Not read beyond the link.

[^3]: [denoland/deno discussions #36651](https://github.com/denoland/deno/discussions/36651), “Traversal-resistant file APIs / Go's openRoot”: title and body read 2026-11-09.

[^4]: [denoland/deno issues #36861](https://github.com/denoland/deno/issues/36861), “Desktop: Allow verifying sender of messages over desktop bindings for security”: title read 2026-11-09; the body quotes Electron checklist item 17.

[^5]: [denoland/deno issues #36860](https://github.com/denoland/deno/issues/36860), “Desktop: Expose an equivielent of 'will-navigate' event with `preventDefault` support for security”: title read 2026-11-09; the body quotes Electron checklist item 13. The “equivielent” spelling is the issue's own.

[^6]: [deno2shell: secure-by-default Deno, one script from a shell](https://opensec.in/blog/deno2shell), OpenSec, published 2026-12-01, read 2026-12-02: CVSS 9.3, unpatched in Deno 2.8.3 to 2.9.8, the two escapes and the file read, the 2026-11-20 disclosure, and the isolation advice, as summarized above. The post publishes impact without exploit code.

[^7]: [Discord #general — 2026-12-02](https://EthanThatOneKid.github.io/dodo-memory/raw/discord/2026-12-02_dcwg-general.md): the follow-up thread — `davey`'s "rushed to publish" view, `CaptainLach`'s validation of two of the three claims and plan to push fixes to Dodo, `daniellacosse`'s question about posting to the Deno Discord, and `netop://ウィビ`'s Claude-assisted reading of the three claims against Ende. The code points and commit ids in that reading are the analysis's, not a check run here.
