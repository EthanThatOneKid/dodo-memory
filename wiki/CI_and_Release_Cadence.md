---
"@type": schema:TechArticle
schema:name: CI and release cadence
schema:description: The 2026-10-14 to 2026-10-17 #ende discussion of how long the forks' CI runs, what Ende did to cut it from 34 to 13 minutes, the options for Dodo, and whether nightlies are worth keeping; plus a 2026-11-08 #general note on Dependabot and CodeQL being turned off for noise, a 2026-11-11 #general note on Dodo pull request 17's failing checks and the Node 20 CI, 2026-11-19 #brainstorm notes on self-hosted runners, 2026-11-24 #brainstorm notes on pulling in Deno 2.9.8, a 2026-11-29 #brainstorm note on pull request 50 redoing the op-context fix, a 2026-11-30 #brainstorm reaction to it, a 2026-12-06 #general note that nixpkgs packaging waits for the first release,, daniellacosse's 2026-12-11 #propose thread on facilitating pull request reviews with estimated review times and a weekly digest, the 2026-12-15 merge of pull request 66 fixing the linux-x86_64 release OOM and the macOS lint timeout, and the 2026-12-27 #general note on upstream Deno 2.9.10.
wazoo:source: dodo
wiki:priority: medium
---

# CI and release cadence

This page records what the `#ende` channel said about continuous integration for the forks, between 2026-10-14 and 2026-10-17 (UTC). It is a record of participants' measurements and opinions. The only numbers in it are `netop://ウィビ`'s own, from the two workflow runs he linked.

## What Ende measured

On 2026-10-14 `netop://ウィビ` reported that his CI for [Ende](Ende_Runtime.md) had finally turned green. What surprised him was how long it ran: more than thirty minutes. `daniellacosse` noted that Dodo's CI also always runs: a tweak to the Dodo README had set it going in full.

`netop://ウィビ` pasted an AI assistant's list of suggested optimizations and applied all four:

1. Restore the build cache on pushes to the primary branch too, and save `target/` only from the build jobs, one cache per operating system, so that the 10 GB cache limit stops evicting them.
2. Lint on Linux only. The macOS build still compiles macOS-only code.
3. Run the macOS build and test jobs weekly and on demand rather than on every push.
4. Skip CI for pushes that only change Markdown or documentation.

He reported 34 minutes before and 13 minutes after, linking a run for each, and said macOS jobs now run on Mondays at 06:00 UTC and Linux jobs on every push. He also said that Ende has had a lot of code removed, so his CI would be quicker than Dodo's regardless.

## Options raised for Dodo

- `daniellacosse` said a collaborator had ideas about running things only when the relevant parts change, and that he did not think that existed yet in Dodo's CI. He added that getting CI under control and shipping regular releases is one of the important first steps, "both from a cost cutting and legitimacy perspective."
- `davey` suggested the idea behind Nx's "affected" feature, asking whether it can be applied to a Rust monorepo, and, more simply, a workflow `on: push: paths` filter so documentation changes do not run the test suites.
- `Sandeep Kumar Kuanar✌🏼` suggested a script that runs the relevant tests on save, and asked how the CI could be optimized.
- `daniellacosse` said `Max P.` wanted to do CI work and had marked himself as interested in the next day's meeting.

## The macOS cost question

`daniellacosse` thought macOS runners are more expensive. `w` said they are, as far as he knew, free for open-source repositories on GitHub. `daniellacosse` checked the GitHub billing documentation and concluded he had been thinking of private repositories. That settles the cost point for a public repository, per `w` and the documentation `daniellacosse` read; it was not independently checked here.

## Nightlies and canaries

`daniellacosse` observed that Dodo probably cannot make Ende's weekly-macOS trade if it wants nightlies. `netop://ウィビ` said he sees no point in nightlies or canaries and was ending them, and `daniellacosse` answered that some people like them.

The question comes back through extensions. `daniellacosse` asked on 2026-10-15 whether dynamic extensions would require nightlies to keep up with V8's changes, "unless we do some napi-esque thing." `w` said that is still undecided and that the extension crates and `op2` macros are not "not napi-like." On 2026-10-17, after `netop://ウィビ` reported that Ende's release workflow ran for almost an hour even with about half the code removed, and predicted Dodo's would take longer, `daniellacosse` concluded that Dodo probably has to compile extensions dynamically and rebuild only the ones that changed. That is his inference from the reported build time, not a decision. See [Standard libraries and extensions](Std_Libraries_and_Extensions.md) and [Runtime architecture proposals](Runtime_Architecture_Proposals.md).

## Automated tooling turned off for noise

On 2026-11-08 `netop://ウィビ` said in `#general`, replying to `Summer`, that he had turned off Dependabot and CodeQL because they added too much noise. The capture does not name the repository, so this records the decision and the reason, not which project it applied to.

## Dodo's CI on pull request 17 (2026-11-11)

On 2026-11-11 `daniellacosse` reported in `#general` that the failing checks on `are-we-dodo-yet/dodo` pull request 17 were down to 23, linking [the run](https://github.com/are-we-dodo-yet/dodo/actions/runs/42963363171?pr=17), and invited anyone to push to the branch as long as the work stays coordinated. He noted that a lot of the CI checks are still using Node v20 and should be fixed. `davey` answered that Node 20 did not get patched for the emudhra certificate leak, though probably not a big deal for tests, and offered to look at bumping from Node 20 over the next few days. `CaptainLach` added that it is not just Node.js but the version that matters: many GitHub Actions, including checkout, are written using Node.js.

## Pulling in Deno 2.9.8, and issue 37008 (2026-11-16)

On 2026-11-16 in `#brainstorm` `CaptainLach` said `denoland/deno#37008` can be closed, because it will be covered by the v8x update he still needs to finish. `daniellacosse` removed it from the project. The issue, read 2026-11-18, is a Deno Desktop 2.9.7 regression: `node:net` from an npm package fails to resolve `ext:core/mod.js` at runtime, leaving a packaged desktop app with a blank window. Whether the v8x update does cover it is `CaptainLach`'s claim, not checked here.

`daniellacosse` also said he wished it were possible to say why draft issues are being closed, and that two board cards are redundant with "Publish CD artifacts to GitHub Releases instead of dl.deno.land": "Get CI green on trunk" and "Release a runnable Dodo build". Reading a conversation `CaptainLach` had with another participant, he said the group probably just needs a ticket for pulling in the latest Deno (2.9.8), and that new tickets can be added as new versions are released for the group to pull in.

`CaptainLach` answered that the latest Deno is just Deno including a partial fix for eMudhra, and that he had an issue with a couple of things the group might want to cherry-pick that were also released in 2.9.8, but he had looked into them and was not confident those fixes are correct and acceptable to be merged as-is. `daniellacosse` answered: "Alright. We'll just do it case by case then."

## Pulling in Deno 2.9.8: pull request 39 (2026-11-24)

On 2026-11-24 in `#brainstorm` `SpaceMonkey` pointed out that the fork is on Deno 2.9.7 while 2.9.8 is released, and offered to open a pull request to catch up with the upstream Deno branch, or at least to the 2.9.8 commit. `daniellacosse` answered that it is just a partial eMudhra fix, "but we should do that anyway," and thanked him.

`SpaceMonkey` then opened [`are-we-dodo-yet/dodo` pull request 39, "chore: sync upstream Deno v2.9.8"](https://github.com/are-we-dodo-yet/dodo/pull/39), a draft, created 2026-11-24T15:39:17Z and still open when read through the GitHub API on 2026-11-25.[^1] It cherry-picks the three of 2.9.8's thirteen fixes that Dodo lacked — the other ten had already landed upstream before the fork point:

- **Runtime / core:** keep op contexts alive until the isolate is disposed ([denoland/deno#37026](https://github.com/denoland/deno/pull/37026)), fixing a use-after-free at shutdown seen with lint plugins.
- **Security, npm:** validate package link names in the `node_modules` installers ([denoland/deno#37047](https://github.com/denoland/deno/pull/37047)), so a crafted package name cannot write links outside `node_modules`.
- **Security, TLS:** distrust the compromised eMudhra certificate authorities ([denoland/deno#37046](https://github.com/denoland/deno/pull/37046)).

In Discord `SpaceMonkey` said the pull request "includes the complete eMudhra fix: rustls-webpki 0.103.16 plus webpki-roots/root-certs 1.0.10, with no 0.26 shim left in Cargo.lock, so cargo audit is clean on those advisories." The pull request body makes the same version claim and explains why the fix is complete in Dodo where upstream's is partial: upstream's 2.9.8 lockfile still carries `webpki-roots` 0.26.11, pulled in by its pinned `reqwest` 0.12.5 and `hyper-rustls` 0.27.2, while Dodo already uses `reqwest` 0.13.5 and `hyper-rustls` 0.27.10, which depend only on the fixed 1.x roots. The body also says he checked the lockfile versions but did not run `cargo audit` on the branch, so the clean-audit claim is his, not a run recorded here. The version string stays `2.9.7`: Dodo has not bumped versions or cut releases of its own. The pull request overlaps pull request 20 (dependency updates) in three files; its body says the two source files merge cleanly and the one real conflict is in `Cargo.toml`.

`CaptainLach` answered that Dodo already had no references to eMudhra, and that its implementation is "even more complete that upstream deno implementation." On the `aws-lc` side he doubted the update would pass tests in its current implementation, and said the group should merge the updates first: pull request 20. He also said he will look into [denoland/deno#37026](https://github.com/denoland/deno/pull/37026) — the op-context fix the pull request cherry-picks — adding, "it seems very wrong that there is an UAF in safe code?.."

## Pull request 50: the op-context fix redone (2026-11-29)

On 2026-11-29 in `#brainstorm` `CaptainLach` said he had redone the fix properly: [`are-we-dodo-yet/dodo` pull request 50, "fix(core): keep op contexts alive until the isolate is disposed"](https://github.com/are-we-dodo-yet/dodo/pull/50). The pull request body says its effect is the same as [denoland/deno#37026](https://github.com/denoland/deno/pull/37026), "but the implementation is much better WRT correctness, with this implementation safe code can't cause memory safety issues unlike what was done upstream." In Discord he added that with the redo there is no risk of deno core misuse and no need for the 10-second waiting hack. The pull request, read through the GitHub API on 2026-11-30, is open, not a draft, one commit, 8 files, +95/−3, created 2026-11-29T06:43:41Z by `CertainLach`.[^2] Whether it replaces the cherry-pick of the same fix in pull request 39 is not recorded here.

On 2026-11-30 in `#brainstorm` `SpaceMonkey` replied to the redo: "Nice work! Even though Claude fixed this in Denext-Deno, after I asked it to check if Denext had this fixed already... It said yes, but yours is a better solution." That is his comparison of the two fixes, not checked here.

## Self-hosted runners and a dispatch system (2026-11-19)

On 2026-11-19 `SpaceMonkey` said in `#brainstorm`, replying to `daniellacosse`, that an addition could not really be considered until it passes the respective tests, and that he was closing the gap on tests, expecting something stable the next day. He was also writing a self-hosted runner dispatching system to keep jobs moving on the most powerful runner available first: GitHub's Mac runner limitations had almost required the use of self-hosted runners, which he called the first bottleneck. See [Sandboxed extension boundary](Sandboxed_Extension_Boundary.md) for the permissions work he mentioned in the same message.

Later the same day (23:48-23:54 UTC) `daniellacosse` said the CI is rough, that there are a few ways to improve it, and that it will probably be a natural next step for him to tackle after he figures out the release process. The easiest option, in his view, is probably for the group to collectively chip in for some self-hosted runners once it has a fundraising mechanism like OSC. He was looking at Open Collective's features the same evening in `#propose`; see [Formalizing the community](Formalizing_the_Community.md) and [Sustaining the fork](Fork_Sustainability.md).

## nixpkgs waits for the first release (2026-12-06)

On 2026-12-06 `killioiden` asked in `#general` when Dodo will come to nixpkgs. `daniellacosse` answered, "After we have our first release," adding that he had a lot of life thrown at him recently but was doing some work on the CI/CD that day. That is consistent with the repository having no releases when read on 2026-10-31; see [Dodo project roadmap](Project_Roadmap.md). Nothing was said about who would package it or how.

The thread continued that evening and the next day. `CaptainLach` said that, for now, Dodo "has a proper nix flake in the repo" — a flake exists even though there is no nixpkgs package yet. `SpaceMonkey` warned it might take longer than just after the first release: nixpkgs wants adoption first, which is what he was told when he tried to add Denext. `daniellacosse` clarified that he had not specified how long, only that it would be after the first release.

## Facilitating pull request reviews (2026-12-11)

On 2026-12-11 in `#propose` `daniellacosse` proposed estimating each pull request's human review time on push and posting a weekly Discord digest of what needs reviewing, shortest first: [Facilitating pull request reviews](Facilitating_PR_Reviews.md).

## Pull request 66: release OOM and macOS lint timeout (2026-12-15)

On 2026-12-15 in `#general` `daniellacosse` handed `Sandeep Kumar Kuanar✌🏼` two short pull requests from the in-review column, [#48](https://github.com/are-we-dodo-yet/dodo/pull/48) and [#66](https://github.com/are-we-dodo-yet/dodo/pull/66), calling #66 short and kind of important. `Sandeep Kumar Kuanar✌🏼` reviewed it the same day: the exact fix recommended in the discussion was implemented, `cargoBuildReleaseDenoCommand` and target ordering were correct, `ci.ts` matched the plan, the generated `ci.generated.yml` had no unintended drift, and GitHub Actions were all green. His one process note was that separate Cargo invocations can alter feature unification, so the `tests/util/server/Cargo.toml` feature-unification change needed its context in the commit history or a brief merge note. `daniellacosse` asked him to leave those comments on the pull request, and `Sandeep Kumar Kuanar✌🏼` then merged it, saying #48 would be easier now that #66 was in.

The merge is verified: [`are-we-dodo-yet/dodo` pull request 66, "ci: fix linux-x86_64 release OOM and macOS lint timeout"](https://github.com/are-we-dodo-yet/dodo/pull/66) merged 2026-12-15T18:40:19Z, 3 files, +88/−24.[^3] Its body describes two deterministic CI failures on the standard GitHub-hosted runners, seen on `main` and on pull requests: the `build release linux-x86_64` job being OOM-killed, and a macOS lint timeout. Pull request 48, "chore: hoist roadmap into readme link", was still open when read on 2026-12-16.[^3] See [Facilitating pull request reviews](Facilitating_PR_Reviews.md) for the review push this was part of.

## Upstream Deno 2.9.10 (2026-12-27)

On 2026-12-27 in `#general` `daniellacosse` asked whether the group knew about [Deno 2.9.10](https://github.com/denoland/deno/releases/tag/v2.9.10), linking the release. The embed in the capture dates the release 2026-12-22 and lists, among its changes, running the JSR CLI for `deno publish` and `deno pack` ([denoland/deno#37096](https://github.com/denoland/deno/pull/37096)) and keeping tick, immediate, and timer info backing stores in core ([denoland/deno#37405](https://github.com/denoland/deno/pull/37405)); the embed text is truncated in the capture, so this is not the full changelog, and the release page itself was not read for this fold.

`lishaduck` replied that they had seen the move to the JSR CLI and asked whether anything else was notable; see [JSR and package registry](JSR_and_Package_Registry.md) for the registry side. `CaptainLach` answered that he had looked into it and that all of the security changes are ones "we already have due to dependency updates exposing flaws in the tests." That is his claim about the fork's state as of 2026-12-27, not checked here, and the capture does not name which security changes he meant or record a decision to pull 2.9.10 in.

## Where it stands

Nothing was decided for Dodo. Ende's numbers are a single before-and-after on a different codebase. The record does not show Dodo's own CI duration, or whether any of these changes were applied to it. On 2026-11-11 the record does show Dodo's CI state on pull request 17: 23 checks failing, with the Node 20 bump offered but not done. On 2026-11-22 `daniellacosse` proposed a separate snapshot release action instead of modifying the existing CI: [Snapshot release action](Snapshot_Release_Action.md).

## Related

- [Ende](Ende_Runtime.md): the project whose CI was measured.
- [Benchmarking dodo](Dodo_Benchmarks.md): the other thread about measuring Dodo's cost.
- [Rust core rewrite proposal](Rust_Core_Proposal.md): the prototype whose build time `netop://ウィビ` predicted would be longer.

## Sources

[^1]: [`are-we-dodo-yet/dodo` pull request 39](https://github.com/are-we-dodo-yet/dodo/pull/39), "chore: sync upstream Deno v2.9.8", read through the GitHub API on 2026-11-25: draft, open, created 2026-11-24T15:39:17Z by `nightness`, 3 commits, 14 files, +309/−42.

[^2]: [`are-we-dodo-yet/dodo` pull request 50](https://github.com/are-we-dodo-yet/dodo/pull/50), "fix(core): keep op contexts alive until the isolate is disposed", read through the GitHub API on 2026-11-30: open, not a draft, created 2026-11-29T06:43:41Z by `CertainLach`, 1 commit, 8 files, +95/−3.

[^3]: GitHub API, read 2026-12-16: [`are-we-dodo-yet/dodo` pull request 66](https://github.com/are-we-dodo-yet/dodo/pull/66), "ci: fix linux-x86_64 release OOM and macOS lint timeout", merged 2026-12-15T18:40:19Z, 3 files, +88/−24; pull request 48, "chore: hoist roadmap into readme link", open.
