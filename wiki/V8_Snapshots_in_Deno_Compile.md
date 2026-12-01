---
"@type": schema:TechArticle
schema:name: V8 snapshots in deno compile
schema:description: "CaptainLach's 2026-11-29 pull request 54, 'feat: compile to snapshot', extending deno compile to embed executed code in a V8 snapshot, and the 2026-11-30 #general discussion of what can and cannot be snapshotted, why it stays an advanced feature, and the 200ms versus 4s startup it gave his desktop app."
wazoo:source: dodo
wiki:priority: medium
---

# V8 snapshots in `deno compile`

On 2026-11-29 `CaptainLach` released snapshotting support from his own private fork of Deno as [`are-we-dodo-yet/dodo` pull request 54, "feat: compile to snapshot"](https://github.com/are-we-dodo-yet/dodo/pull/54). The pull request, read through the GitHub API on 2026-12-01, is a draft, open, created 2026-11-29T23:04:28Z by `CertainLach`, 6 commits, 96 files, +3,233/−212.[^1] All times are UTC.

## What it does

The pull request extends `deno compile` so it can execute the program's code and, instead of emitting code plus a V8 bytecode cache, embed everything executed directly into a V8 snapshot — working similarly to Node.js's `--build-snapshot`. The body says it is a rebase of an internal thing `CaptainLach` had for a long time, and warns that it requires explicit support from codebases, that not everything is checked at build time, and that "it might eat your cat."

Snapshotting is only supported for native builds, because it requires executing code in the target environment. The body says it could also be extended to `deno run`, but that is not something to expose directly to the user, since a malicious snapshot could be abused to crash the process, cause memory safety issues, or bypass the permission system.

The entry point has to export a `main` function, because resources cannot be held in a snapshot — calling e.g. `Deno.serve` at the top level of the file will not work. For compatibility with non-snapshot mode, `import.meta.main` is unset in snapshot mode, so the body suggests this construct:

```ts
export function main() {}
if (import.meta.main) await main();
```

A `strictNpm` part of the pull request might be split out for normal compile: it replaces compile `--bundle` mode with per-file/per-package pruning, though the body says its pattern logic still needs refactoring to reuse the `minDependencyAge` parsing that now exists in Deno.

## Why it exists

In `#general` on 2026-11-29 `CaptainLach` said the patch may be opinionated, that "the only gains is the startup time in deno compile binaries, which seem to be not very useful to most of the people, but it does work, covers multiple of upstream issues, and most importantly extends capabilities of snapshotting system, making it possible to embed extension specific stuff to those snapshots." He added that it barely works on the current version of Deno, because the patch was too big to maintain in a fork. The upstream issues it covers are not named in the capture.

## What cannot be snapshotted (2026-11-30)

On 2026-11-30 in `#general` `daniellacosse` asked whether it would improve startup times on Deno Desktop, assuming Desktop uses compile. `CaptainLach` answered that it can, but the application needs to be prepared for it, because not all code can be snapshotted. Snapshot mode throws when code does something it cannot hold — `daniellacosse` asked whether compile errors could be thrown in snapshot mode for e.g. `Deno.serve`, and `CaptainLach` said "It throws, yes." He said he would push an update adding explicit hooks to overcome some of the limitations, and that he had already added a couple of validators.

The limits named in the thread:

- `crypto.subtle` cannot be snapshotted, because `CryptoSubtle` is not serializable. `CaptainLach` said he plans to add stubs and helpers for some of these, but it still will not be as easy as enable and go.
- WASM imports cannot be snapshotted.
- Timers cannot be snapshotted, because they are resources. Pending promises cannot be snapshotted either.
- If an extension has any async function, it can be used in an incorrect way so the snapshot fails — in `CaptainLach`'s words, "you can't forget await when snapshotting." The hooks to work around some limitations are similar to the hooks in `node:v8`, in his comparison.

Snapshots would be available only for compiled binaries: `CaptainLach` said implementing them in `deno run` would be too hard and unsafe.

## The measured gain

On 2026-11-30 `CaptainLach` reported that his Dodo desktop app — a port of his own IDE, [SpaceIDE](https://github.com/CertainLach/SpaceIDE) — now launches in 200ms instead of 4s with snapshots. That is his own measurement on his own machine, with a screenshot attached, not a benchmark recorded here. See [Deno Desktop and Laufey](Deno_Desktop_and_Laufey.md) for the app and the webview discussion around it.

## Should it be the default?

`daniellacosse` said the 200ms-versus-4s difference is so significant it almost feels like it should be the default, and asked whether each `ext` could be labelled by whether it supports being snapshotted. `CaptainLach` answered that the split should be per-feature, not per-ext: most of `ext/web` can be snapshotted, except timers, because they are resources. `daniellacosse` conceded that per-feature is harder to proceduralize, and imagined a system that defaults to snapshot and falls back to a regular build.

`CaptainLach` said he does not think snapshots by default are a good idea, because they require restructuring the code and, more importantly, execute code during the compilation. `daniellacosse` floated grouping the async stuff separately so the static core loads in 200ms and the rest loads async; `CaptainLach` answered that the problem is literal — a forgotten `await` fails the snapshot — so "the only solution is just to tell user about why his code doesn't work with snapshots." `daniellacosse` agreed it goes back to being an "advanced feature" unless a better developer experience is found, "and even then it shouldn't be default ofc." `CaptainLach` added that if the feature is well-documented — what can and cannot be used — he does not see why not to present it as an advanced feature.

## Where it stands

A draft pull request, not merged, with discussion but no decision on making it a default or on how the per-feature support is labelled. It is not the same thing as the snapshot release action: that proposal is about dated binary releases, while this is about V8 snapshots inside a compiled binary. See [Snapshot release action](Snapshot_Release_Action.md).

## Related

- [Deno Desktop and Laufey](Deno_Desktop_and_Laufey.md): the desktop app whose startup the snapshot work improves, and the webview debate in the same capture.
- [Snapshot release action](Snapshot_Release_Action.md): the separate proposal for dated snapshot releases.

## Sources

[^1]: [`are-we-dodo-yet/dodo` pull request 54](https://github.com/are-we-dodo-yet/dodo/pull/54), "feat: compile to snapshot", read through the GitHub API on 2026-12-01: draft, open, created 2026-11-29T23:04:28Z by `CertainLach`, 6 commits, 96 files, +3,233/−212.
