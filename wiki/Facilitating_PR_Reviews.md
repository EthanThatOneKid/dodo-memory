---
"@type": schema:TechArticle
schema:name: Facilitating pull request reviews
schema:description: "daniellacosse's 2026-12-11 #propose thread on facilitating pull request reviews: an action that estimates human review time and marks each change on push, a weekly Discord digest of what needs reviewing with the shortest reviews first, and the two goals behind it — smaller pull requests and more reviewers."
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

## Where it stands

A proposal only. Nothing was decided or built in the capture, and no owner is recorded.

## Related

- [CI and release cadence](CI_and_Release_Cadence.md): the CI state and release process the review queue sits behind.
