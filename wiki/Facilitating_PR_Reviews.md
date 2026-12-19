---
"@type": schema:TechArticle
schema:name: Facilitating pull request reviews
schema:description: "daniellacosse's 2026-12-11 #propose thread on facilitating pull request reviews, with estimated review times and a weekly digest, and the manual review push that followed in #general on 2026-12-14 to 2026-12-16, when Sandeep Kumar Kuanar took on the in-review column, merged pull request 66, and agreed to review Laufey pull request 4, which was ready for review again that evening after origin-storage fixes and a follow-up issue."
wazoo:source: dodo
wazoo:thread: "1580954880640815104"
wiki:priority: medium
---

# Facilitating pull request reviews

On 2026-12-11 `daniellacosse` opened a `#propose` thread, "Facilitating PR Reviews". All times are UTC.

## The proposal

He proposed a pull request action that roughly estimates the human review time a change needs and marks the change with that value on push, plus a weekly GitHub Actions cron posting to a Discord webhook a summary of what needs reviewing, with the most impactful and shortest reviews sorted towards the top. He asked whether a participant named only by Discord user id in the capture could do it; no answer from that participant is in the capture. The rest of the thread is a brief exchange with `CaptainLach` about replying to the wrong message, which records nothing about the proposal.

## The two goals

`daniellacosse` spelled out two goals. First, get people thinking about the size of their pull requests: a genuine 8,000-line change tagged "review time: 4+ hours" signals that review probably will not happen, though he also noted not every pull request can be split, so the reminder can be a soft one. Second, get people actually reviewing: the digest is a first step, with tagging people who know parts of the codebase or are codeowners, based on their current number of assigned reviews, as a later step.

"Impactful" was, by his own account, a low-resolution note to himself to define later. The impact of a merge matters somewhat less, he said: impact can be assumed to be "1" for now, making time needed the core metric, though with two approvals required per pull request the second review is slightly more impactful than the first. Front-loading the quick wins serves people who only have time to look at one thing and still know they helped.

## A manual review push (2026-12-14 to 2026-12-16)

Three days later the review queue was worked by hand in `#general`. On 2026-12-14 `Sandeep Kumar Kuanar✌🏼` said he was free and willing to contribute, and asked whether any open tabs needed managing. `daniellacosse` answered that the project could really use pull request reviews, pointing at the "in review" column of the [Dodo project board](https://github.com/orgs/are-we-dodo-yet/projects/2?pane=info), and added that a few were small, had only one approval, and needed a second. Asked about deadlines on 2026-12-15, he said "just, as soon as possible!"

`Sandeep Kumar Kuanar✌🏼` said he would focus first on two items from that column, giving himself a day to review them together: issue [#38, "Decouple TSC fork; replace with tsrs"](https://github.com/are-we-dodo-yet/dodo/issues/38), and pull request [#63, "fix(desktop): only trusted origins can call bindings"](https://github.com/are-we-dodo-yet/dodo/pull/63).[^1] `daniellacosse` then added two short ones, [#48](https://github.com/are-we-dodo-yet/dodo/pull/48) and [#66](https://github.com/are-we-dodo-yet/dodo/pull/66), noting that another small one had just been merged. `Sandeep Kumar Kuanar✌🏼` took those on as well.

Pull request 66 is the one that landed. After reviewing it, `Sandeep Kumar Kuanar✌🏼` reported that the fix matched what the discussion had recommended, that the generated CI workflow had no unintended drift, and that GitHub Actions were all green; his one process note was that the `tests/util/server/Cargo.toml` feature-unification change needed its context recorded in the commit history or a merge note, because separate Cargo invocations can alter feature unification. `daniellacosse` asked him to leave those comments on the pull request and confirmed he should have write permissions. `Sandeep Kumar Kuanar✌🏼` then reported "merged #66" and said #48 would be easier now. The merge is verified: pull request 66, "ci: fix linux-x86_64 release OOM and macOS lint timeout", merged 2026-12-15T18:40:19Z.[^2] See [CI and release cadence](CI_and_Release_Cadence.md).

The other items stayed open. Later on 2026-12-15 `Sandeep Kumar Kuanar✌🏼` reported that pull request 63 needs an upstream Laufey API 36 release, with `laufey#4` unreviewed, plus unresolved API questions (`url::Origin` versus `&[String]`) and Dodo-side tests and docs; see [Deno Desktop and Laufey](Deno_Desktop_and_Laufey.md). That evening `Tadda` said he was not clear, from the various comments, whether he needed to include fixes in his pull request, that he was available to make fixes if needed, and that he could see comments on Dodo's pull request side but was asking about the Laufey side, "which is, after all, where the real development is happening". No answer is in that capture. The answer came on 2026-12-16: `Sandeep Kumar Kuanar✌🏼` said the real work is on the Laufey side and `laufey#4` comes first, with Dodo pull request 63 needing no fixes until `laufey#4` merges and an API-36 release is cut. Asked by `daniellacosse` whether he intended to move his reviewing eyes to `laufey#4`, he said okay and that he would need more time, and `daniellacosse` told him to take as much as he needs.

Later that evening the review produced changes rather than only a direction. `Tadda` pushed `f316867` to `laufey#4`, storing and comparing trusted origins as `url::Origin` while keeping the C ABI and public API string-based, and fixing `app://` host normalization with a test. On the sandboxed-document gap he and `Sandeep Kumar Kuanar✌🏼` settled on documenting it and tracking it separately: `Tadda` opened `laufey#7`, listed it under Known limitations in `laufey#4`, linked it from Dodo #63, and said `laufey#4` was ready for review as scoped. The details are in [Deno Desktop and Laufey](Deno_Desktop_and_Laufey.md).

## Where it stands

The action and digest remain a proposal only: nothing was decided or built in the capture, and no owner is recorded. What the record does show, as of 2026-12-16, is the manual version of the same idea working once: a volunteer was pointed at the in-review column, picked the small items needing a second approval, and merged one of them the same day, while the desktop bindings item stayed blocked on its Laufey counterpart, with its direction settled, implemented in `laufey#4` the same evening, its known gap split into `laufey#7`, and `laufey#4` ready for review as scoped.

## Related

- [CI and release cadence](CI_and_Release_Cadence.md): the CI state and release process the review queue sits behind, including pull request 66.
- [Deno Desktop and Laufey](Deno_Desktop_and_Laufey.md): the trusted-origins bindings work behind pull request 63.
- [TypeScript 7 and type-aware tooling](TypeScript_7_and_Tooling.md): the tsrs decoupling behind issue 38.

## Sources

[^1]: GitHub API, read 2026-12-16: `are-we-dodo-yet/dodo` issue #38, "Decouple TSC fork; replace with tsrs", open, assigned to `CertainLach`, with pull request #52, "feat: replace tsc/tsgo with tsrs", open against it; pull request #63, "fix(desktop): only trusted origins can call bindings", open; pull request #48, "chore: hoist roadmap into readme link", open.

[^2]: [`are-we-dodo-yet/dodo` pull request 66](https://github.com/are-we-dodo-yet/dodo/pull/66), "ci: fix linux-x86_64 release OOM and macOS lint timeout", read through the GitHub API on 2026-12-16: merged 2026-12-15T18:40:19Z, 3 files, +88/−24.
