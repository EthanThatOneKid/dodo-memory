---
"@type": schema:TechArticle
schema:name: Snapshot release action
schema:description: "daniellacosse's 2026-11-22 #propose thread on a manually-run snapshot release action for Dodo: separate the TypeScript that builds and signs the binary, build signed dated snapshots as GitHub releases named 'Dodo Snapshot <date> <ref>', and a possible install script; plus a 2026-11-29 #general note that binary publishing is waiting on his laptop's return, and a 2026-12-03 note that the laptop is back but he is busy until the weekend."
wazoo:source: dodo
wazoo:thread: "1573872541154418782"
wiki:priority: medium
---

# Snapshot release action

On 2026-11-22 `daniellacosse` opened a `#propose` thread, "Snapshot release action", saying he was tackling the release CI. In `#brainstorm` the same day he linked the thread and said there are a lot of moving parts to the existing CI and he is hesitant to modify it too heavily. All times are UTC.

## The proposal

`daniellacosse` said he had gone through the existing release process machinery and thought the easiest path forward, minimizing changes, was:

- All the GitHub Actions are written in TypeScript and then run to generate the action config yml. First, identify the core TypeScript that generates the steps that build and sign the binary and separate it out.
- Then author a new, separate "snapshot release" action that is run manually, taking the ref to build as input.
- The action creates a release build signed and dated with the group's certs and creates a GitHub release named "Dodo Snapshot <date> <ref>" with the results attached.

This approach, in his view, allows the group to build new binaries as they go without having to manage a whole new set of crates. The characterization of the existing actions as TypeScript-generated is his, not a verified fact about the release machinery.

He added that he could also hack together a rudimentary "install" script that pulls the appropriate binary from the appropriate snapshot release to add to the path.

## If no foundation materializes

`daniellacosse` said that if a foundation does not materialize, the group should delete the action and revert to Deno's standard release process, which would need to be updated at that time.

## Build targets: macOS Intel?

On 2026-11-22 `SpaceMonkey` asked whether to discontinue macOS Intel builds early, saying GitHub ends them in the fall of 2027 and Rosetta will be effectively dead by then. He said he will do this soon for the Deno fork for Denext, that Intel builds are the slowest even with self-hosted runners, and that he has an Intel Mac, although half of it is a UTM Windows x64 runner. `daniellacosse` answered on 2026-11-23 that in the name of continuity the group should keep the same targets for now. The GitHub and Rosetta dates are `SpaceMonkey`'s claims, not verified here.

## Binary publishing, still waiting on his laptop (2026-11-29)

On 2026-11-29 in `#general` `daniellacosse` said he had "been pleased to see steam picking up on Dodo as well" and that he hoped to get his laptop back "in the next couple of days so I can get the binary publishing finally." No date was given for the laptop's return, and the capture does not say what else is blocking the publishing beyond that.

## Laptop back, still busy until the weekend (2026-12-03)

On 2026-12-03 in `#general` `Sandeep Kumar Kuanar✌🏼` greeted `daniellacosse` with "Finally you can do it. Right? Be more productive?" — the laptop is back. `daniellacosse` answered, "in theory!! ive got a lot going on until the weekend". No date for the binary publishing is named in the capture, and nothing else is recorded as blocking it beyond that.

## Where it stands

A proposal only. The thread continued to 2026-11-23T15:24:48Z with the macOS Intel exchange above: no decision to drop Intel builds, continuity chosen for now. The snapshot action itself remains a proposal with no decision recorded. The binary publishing it would feed is still waiting: the laptop is back as of 2026-12-03, but `daniellacosse` said he has a lot going on until the weekend.

## Related

- [CI and release cadence](CI_and_Release_Cadence.md): the release process this proposal avoids modifying, and the self-hosted runner discussion it follows from.
