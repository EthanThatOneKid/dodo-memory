---
"@type": schema:TechArticle
schema:name: Deno Desktop and Laufey
schema:description: The 2026-10-16 to 2026-12-16 discussion of Deno Desktop's webview layer Laufey, a contributor's open fixes, whether to switch to wry, the licensing and CLA question, a competing fork, webview permissions, Denext's work against the triage board, CaptainLach's SpaceIDE desktop app with the CEF-versus-native-webview debate, his unreviewed Laufey fixes including tray icons, and the trusted-origins bindings fix waiting on Laufey API 36, with its origin API direction settled and implemented in laufey#4 on 2026-12-16 and the sandboxed-document gap split into laufey#7.
wazoo:source: dodo
wiki:priority: low
---

# Deno Desktop and Laufey

Deno Desktop packages a web app as a native application. `Tadda` explained on 2026-10-16 that Laufey is "the webview engine that powers Deno Desktop." Deno Desktop and Mobile are listed as a far goal in the [Dodo project roadmap](Project_Roadmap.md). This page records what the group said about Laufey, with state read from GitHub on 2026-10-29.

## What exists

- **Laufey.** The repository `littledivy/laufey` is described as a "modern web native application framework," was created 2026-01-26, and had 51 stars and a last push on 2026-08-21.[^1]
- **`Tadda`'s contributions.** He linked three items on 2026-10-16: a Laufey pull request (`#126`) making page-triggered downloads use the operating system's native save dialog, a Deno issue (`#37021`) saying the same for `deno desktop`, and a `deno desktop 2.9.7` regression (`#37008`) in which `node:net` from an npm package fails to resolve. On 2026-10-29 the pull request and both issues were open, and `#36768`, a Windows installer problem he cited on 2026-10-17, was also open. He said he created everything he had linked.
- **Windows.** He said Windows support for his own desktop application is coming in its 0.3.0 release, helped by a script that fixes the MSI file because Deno Desktop has bugs generating valid MSI files.

## The questions raised

- **Where do fixes go.** `Tadda` asked whether to send fixes to Deno, which might still accept pull requests, or to Dodo. `CaptainLach` said the group would like to apply many existing pull requests, but that it should first study Deno's contributor license agreement, because the work might not be MIT-licensed. When `Tadda` said he authored the code himself, `CaptainLach` said it should be clean. `daniellacosse` added `Tadda`'s issues to the triage board.
- **What if Laufey is not maintained.** `CaptainLach` said that if its author, `littledivy`, is unwilling to maintain Laufey, the group would fork it and switch Dodo to the fork, but for now Dodo uses his version.
- **Switching to `wry`.** `daniellacosse` asked about the feasibility of switching to `wry`, the webview library from the Tauri project. `CaptainLach` said he had not yet touched Deno Desktop, and had assumed it used Tauri's implementation before he heard of Laufey. He described `wry` as intending the same thing, except it does not embed Chromium and delegates to the platform's webview. He also gave one piece of feedback on the existing code: on Linux, where XDG portals are present, they should be used instead of GTK. `Tadda` said Laufey is wonderful because it is minimalist, lightweight, and fast.
- **A competing fork.** `SpaceMonkey` said he maintains a Laufey fork as the center of his own framework project and offered to maintain Laufey for Dodo if needed. He claimed 331 commits on a branch and hardware to test on macOS, Windows, Linux, and Windows on ARM under emulation. On GitHub the fork is `Brainwires/laufey`, created 2026-09-30, last pushed 2026-10-28, with 0 stars. The commit count was not checked. `Tadda` said he admired the fork and thought it might be better for integrating into Dodo.
- **CLA.** `SpaceMonkey` said Deno runs a CLA in its CI and suggested Dodo might want one. `CaptainLach` replied that a CLA isn't needed unless the project wants to commercialize Dodo. The group did not decide.
- **Seriousness.** `Tadda` asked on 2026-10-17 how serious the project's intentions are and whether his time would be wasted. `daniellacosse` answered that anyone would be concerned after what happened to Deno, that he himself was committed, and advised not to go all in right away: "give it time and see how things develop."

## A browser-engine benchmark

On 2026-10-26 `paula` said she wanted to fix problems in Deno Desktop, then reported that on her Linux AMD machine Firefox ran her game far better than Chromium, and tested Servo. She wrote that Servo's shell lacked features to run the game at all, but ran her rendering benchmark, beating Firefox on some benchmarks and doing "really bad" on others, nowhere near 60 frames per second. This is one person's measurement on one machine, `daniellacosse` said he would love to hear how stable Servo ends up being, and `netop://ウィビ` said he looks forward to Servo-based browsers.

## Webview permissions (2026-10-29 to 2026-10-31)

In `#general`, `Summer` described a separate desktop experiment: displaying a webpage takes about 14 lines of code in GJS, but she wants her project to be more secure than Deno's desktop feature, so much more code goes into setting up the webview. She added that, with GtkWebKit already present in Fedora Linux, the overhead is less than half a kilobyte for Fedora Linux at least. Those are her claims about her own project, not measurements checked here.

Asked by `daniellacosse` what she is having to harden, `Summer` pointed to a write-up of a Microsoft Edge full chain built for Pwn2Own Berlin 2026[^2] as an example of how mundane features can quickly become problems, and framed the work as principle of least privilege and defense in depth rather than just disabling unused features. She said two items from Electron's security checklist[^3] — items 13 and 17 — are impossible in Deno Desktop, at least in her reading, and that Deno network permissions do not apply to the webview of Deno Desktop, as far as she recalls. None of those three claims was checked here.

`daniellacosse` asked to what extent it makes sense for the extension system the group has been discussing to apply to the webview as well, giving `dodo --ext=fetch` as an example of the shape. `Summer` replied that it is principle of least privilege but probably more a defense-in-depth matter, and that implementing WebKit content blockers[^4] is more likely to catch the many ways a resource can be reached — image, script, stylesheet, XHR, DNS preloads, and others — while loading a web extension into the webview could also help enforce such things.

## Desktop security issues, and Ende's WebView2 fix (2026-11-07 to 2026-11-08)

In `#general` on 2026-11-08, `Summer` linked three upstream Deno items, saying “its more these issues”:[^5] a discussion proposing traversal-resistant file APIs modeled on Go's `openRoot` ([denoland/deno #36651](https://github.com/denoland/deno/discussions/36651)), and two desktop issues, one for verifying the sender of messages over desktop bindings ([denoland/deno #36861](https://github.com/denoland/deno/issues/36861)) and one for a `will-navigate` event with `preventDefault` support ([denoland/deno #36860](https://github.com/denoland/deno/issues/36860)). The two desktop issues quote Electron's security checklist items 17 and 13 — the same two items `Summer` said on 2026-10-30 were impossible in Deno Desktop. `SpaceMonkey` replied that he would do all three in his fork, estimating “a couple weeks (AI's guess).” See [Deno permission-model security](Deno_Permission_Model_Security.md) for the thread.

Separately, in `#ende` on 2026-11-07, `netop://ウィビ` reported that Ende fixed the Windows desktop issues upstream: each app now gets its own WebView2 user data folder, so an MSI-installed app under Program Files no longer fails with `E_ACCESSDENIED` and a blank window — the `#36768` problem `Tadda` cited on 2026-10-17. See [Ende](Ende_Runtime.md).

## Denext work against the triage board (2026-11-24)

On 2026-11-24 in `#brainstorm` `SpaceMonkey` said he had assigned the last four issues to himself and was working on the pull requests, and that the first two require a fork of [Laufey](https://github.com/littledivy/laufey). `daniellacosse` said the participant at handle `1559636246362333259` is working on the fork, and that those two could be assigned to them.

The same day `daniellacosse` asked whether anything in Denext lines up with the unowned issues in the "Current Work" tab or the leftovers in the "needs review" tab of the triage board. `SpaceMonkey` answered that the "ready" issues with no owner are a short list: support Bun packages, OPFS support, Gamepad API support, and automating pulling upstream Deno changes. Of those, three have nothing in Denext — OPFS (#24), Gamepad (#25), and the upstream sync (#2) — but two partly overlap:

- **#32, webview network restrictions.** Denext has a top-level navigation guard: navigations stay on the app's origin, other `http(s)` links open in the system browser, with an origin allowlist. It does not filter subresource or fetch requests, so `SpaceMonkey` called it a starting point, not the whole thing.
- **#13, Bun packages.** Denext has `Deno.SQL`, which implements Bun's `Bun.sql` API, and `deno test` supports the Vitest/Jest API, which he said is most of what `bun:test` is. There are no `bun:` specifiers or `Bun.*` globals, so it is only relevant if that card ever gets picked up.

Those are `SpaceMonkey`'s accounts of his own fork, not checked here. See [Dodo project roadmap](Project_Roadmap.md) for the board discussion the same day.

## SpaceIDE, and the CEF-versus-native-webview debate (2026-11-30)

On 2026-11-30 in `#general` `CaptainLach` posted a screenshot of his Dodo desktop app launching in 200ms instead of 4s — the snapshot work in [V8 snapshots in deno compile](V8_Snapshots_in_Deno_Compile.md) — and, asked what IDE was in the screenshot, answered that it is his own: [SpaceIDE](https://github.com/CertainLach/SpaceIDE), an IDE with realtime collaboration that he said took him 9 years. It was originally intended for the browser — he said he liked having his code in a browser tab and loved Cloud9 for that until it was bought by AWS — but now it also builds with CEF, and the desktop app in the screenshot is its desktop port, which he said is not complete yet.

`Tadda` answered that he is not a fan of CEF or the V8 engine, and that in his own projects using Deno Desktop he only uses native webviews and QuickJS, adding that he hopes to be able to use Dodo soon. `CaptainLach` replied that on Linux the "native webview" is WebkitGTK, which he said is not competing with others in standard compliance and is not really native on KDE, citing its widgets, accent color and dark-light detection, and lack of a global menu — so he personally prefers CEF until Gecko arrives. `Tadda` answered that he finds the amount of RAM and disk space used just to run and keep even a simple, basic application installed to be absurd.

The thread then turned to which engines Laufey can use. `𐑛𐑦𐑕𐑣𐑸𐑯𐑦 | 最不調和の伝播者 | 異議の元素` asked whether the WebkitGTK situation is a GNOME thing, noting KDE apps seem to use QtWebEngine (a Chromium wrapper) instead. `CaptainLach` said he does not think Laufey supports QtWebEngine, and `Tadda` said Laufey does not integrate with QtWebEngine because it is not a dependency that is always present in Linux distributions. `CaptainLach` answered that neither is WebkitGTK; `Tadda` replied that, given the nature of Linux distributions, WebkitGTK is much more common and straightforward for it to be there, though it is not present in a basic Linux installation. `CaptainLach` said his own installation is far from basic but has no WebkitGTK, despite GTK being present for Firefox and a couple of other programs, and that he uses NixOS, so there is no impure GTK dependency anyway and CEF is not any worse. He uses KDE, which `Tadda` had asked about.

A small correction closed the thread: `Tadda` said it had triggered him that `CaptainLach` said Firefox uses WebKitGTK, which he did not think is true — he believes Firefox uses Gecko, and on macOS uses WebKit because Apple mandates it. `CaptainLach` clarified he had said Firefox uses GTK, but not WebkitGTK, and that on macOS Firefox still uses Gecko, with only iOS using WebKit. `Tadda` apologized for being imprecise. Those are the participants' claims about the engines, not checked here.

## Unreviewed Laufey fixes, and tray icons (2026-12-01)

On 2026-12-01 in `#general` `CaptainLach` said he was pushing changes to Laufey without review to make it faster: most were workarounds for Laufey bugs on the Deno side, and some were low-hanging fruit, such as tray icons not being configurable on Linux — on Windows too, he said, but he had no Windows machine to test those changes on. He linked [littledivy/laufey issue #104](https://github.com/littledivy/laufey/issues/104).[^6]

The issue, read 2026-12-02, is Windows-specific: filed by `bakasmarius` on 2026-10-03 and still open, it reports that on Windows 11 with Laufey 0.7.0 a menu item's `icon` (and `checked`/`tooltip`) renders in application and context menus but not in the tray menu, because `tray_win.cc`'s `BuildWinMenuFromValue()` never reads those fields. The Linux half of `CaptainLach`'s claim — tray icons not configurable there — is his own, and the capture does not say whether a fix for either platform landed.

## Trusted origins for bindings, blocked on Laufey (2026-12-15 to 2026-12-16)

The sender-verification issue `Summer` linked on 2026-11-08 has a fix in flight on both sides. On 2026-12-15 in `#general`, reviewing the in-review column, `Sandeep Kumar Kuanar✌🏼` picked up [`are-we-dodo-yet/dodo` pull request 63, "fix(desktop): only trusted origins can call bindings"](https://github.com/are-we-dodo-yet/dodo/pull/63) and later reported what it still needs: an upstream Laufey API 36 release, with `laufey#4` unreviewed, unresolved API questions (`url::Origin` versus `&[String]`), and Dodo-side tests and docs.[^7] Read through the GitHub API on 2026-12-16, pull request 63 is open, and its body says the check itself lives in Laufey ([`are-we-dodo-yet/laufey` pull request 4, "feat: only dispatch JS calls from trusted origins"](https://github.com/are-we-dodo-yet/laufey/pull/4), also open), so Dodo only configures which origins are trusted and the binding dispatcher only ever receives calls that passed. That is the Electron checklist item 17 fix, validating the sender of IPC calls, done in the webview layer rather than in each runtime.

The same evening `Tadda` said he was not clear from the various comments whether he needed to include fixes in his pull request, that he was available to make them if needed, and that he could see comments on Dodo's pull request side but was asking about the Laufey side, "which is, after all, where the real development is happening". No answer is in that capture, so which side the remaining fixes belong on was still open at the end of 2026-12-15. See [Facilitating pull request reviews](Facilitating_PR_Reviews.md) for the review push this was part of.

On 2026-12-16 in `#general`, `Sandeep Kumar Kuanar✌🏼` answered, addressing the participant at handle `1559636246362333259`: the real work is on the Laufey side, and `laufey#4` comes first. The direction he gave settles the API question as a split rather than a choice. The bindgen/C ABI boundary stays string-based (`&[String]` / C strings), because, he said, `url::Origin` is not FFI-safe; inside the Rust implementation those strings are parsed once into `url::Origin`, and canonical Origin values are stored and compared rather than raw strings. Opaque origins (`data:`, `file:`, sandboxed) are to be handled explicitly so they do not accidentally match named origins, with `trustAnyOrigin` staying the explicit opt-out. He also closed another participant's question: `--allow-net` does not replace this check, because it governs network requests, not which webview origins can call native bindings. On the Dodo side, pull request 63 needs no fixes yet; once `laufey#4` merges and an API-36 release is cut, the plan he stated is to repoint pull request 63 off the fork commit, regenerate the checksums and lockfile, and add the Dodo-side wiring, test, and docs. Asked by `daniellacosse` whether he intended to move his reviewing eyes to `laufey#4`, `Sandeep Kumar Kuanar✌🏼` said okay and that he would need more time; `daniellacosse` told him to take as much as he needs, so the review moved to the Laufey pull request with no deadline stated.

Later on 2026-12-16 `Tadda` reported the direction implemented. The vtable already took `const char* const*`, so `url::Origin` never crossed it; what changed is storage. He pushed `f316867` to `laufey#4` so trusted origins are stored and compared as `url::Origin` itself, rather than as its canonical ASCII serialization, and are only serialized when handed to the backends. The C ABI and the public API stay string-based. While doing that he found `app://` hosts were not normalized, so `app://LocalHost` never matched the engine's `app://localhost`; they are now parsed like a standard scheme's host, with a test. `Sandeep Kumar Kuanar✌🏼` called that an easy source of silent mismatches for desktop apps.

The opaque-origin rule was also settled that evening. `Tadda` said origins that are opaque from the URL (`data:`, `file:`, `about:`) are never stored or matched and are rejected even with `trust_any_origin()`, and he later confirmed in `laufey#4` that the rejection is intentional. Sandboxed documents are the remaining gap: the injected script skips them, `Tadda` said, but on WebView2 and WebKitGTK the receipt check only sees the URL, which looks normal. He said he was re-reading the official WebView2 and WebKitGTK documentation, and that the problem exists today with, in his words, many more security holes. `Sandeep Kumar Kuanar✌🏼`, speaking from the Dodo #63 integration side and leaving the final scope call on `laufey#4` to `Tadda` and the participant at handle `400711308141658112`, preferred sandboxed documents handled before this becomes the default unless the two backends make it non-trivial; failing a quick fix, he asked for the limitation documented as a known gap in `laufey#4`, referenced from Dodo #63, and tracked in a dedicated follow-up so API 36 and #63 are not held up.

That is what happened. `Tadda` opened [`are-we-dodo-yet/laufey` issue 7](https://github.com/are-we-dodo-yet/laufey/issues/7) for the WebView2/WebKitGTK gap, covering sandboxed documents and WebKitGTK subframes, listed it under Known limitations in `laufey#4`, and linked it from Dodo #63, leaving `laufey#4` ready for review as scoped. Read through the GitHub API on 2026-12-19, issue 7 is open, `laufey#4` is open at head `f316867`, and Dodo #63 is still open.[^8] The issue body, also read that day, says the gaps predate `laufey#4`, that CEF is not affected because only the bridge can send a call and it is not installed in a sandboxed document, that what macOS/iOS report for a sandboxed frame is not verified, and that a per-window secret embedded in the init script is a possible direction, not a verified one.[^8]

On the Dodo side the remaining work narrowed the same evening. `Tadda` said #63 already has the Dodo-side wiring and docs, so after the Laufey release it needs the repoint, checksums, lockfile, and `flake.nix`, plus tests if wanted; that supersedes the earlier plan above to add the wiring and docs after the release. `Sandeep Kumar Kuanar✌🏼` agreed and asked for at least a basic test for the trusted-versus-untrusted origin wiring once API 36 is released. See [Facilitating pull request reviews](Facilitating_PR_Reviews.md) for the review exchange this closed out.

## Open questions

- Whether Dodo keeps Laufey, forks it, or moves to `wry`.
- Whether Dodo desktop apps use CEF or native webviews, and whether Laufey gains QtWebEngine support.
- Whether a CLA is adopted, and whether Deno's pull requests can be applied given its CLA.
- Whether `Tadda`'s fixes land in Laufey, Deno, or Dodo.
- Whether `laufey#4`, ready for review as scoped on 2026-12-16, passes review and an API-36 release is cut, so Dodo pull request 63 can be repointed off the fork commit with its checksums, lockfile, and `flake.nix` updated and a trusted-versus-untrusted origin test added.
- Whether the WebView2/WebKitGTK sandboxed-document and subframe gap in `laufey#7` is closed, and what macOS/iOS report for a sandboxed frame, which the issue says is not verified.

## Related

- [Dodo project roadmap](Project_Roadmap.md): Deno Desktop and Mobile as a far goal.
- [V8 snapshots in deno compile](V8_Snapshots_in_Deno_Compile.md): the snapshot work that cut the desktop app's launch from 4s to 200ms.
- [Killer App Framework](Killer_App_Framework.md): the other place `SpaceMonkey`'s framework project appears.
- [Dodo's identity and the economic reality](Dodo_Identity_and_Economics.md): the earlier discussion of replacing Laufey's backends with `wry`.
- [Deno permission-model security](Deno_Permission_Model_Security.md): the #general thread behind the three linked upstream issues.
- [Ende](Ende_Runtime.md): the WebView2 user-data-folder fix for Windows desktop apps.

## Sources

[^1]: GitHub API, read 2026-10-29: `littledivy/laufey` (created 2026-01-26, 51 stars, last pushed 2026-08-21); `Brainwires/laufey` (a fork, created 2026-09-30, last pushed 2026-10-28, 0 stars); `denoland/deno` issues `#37021`, `#37008`, and `#36768` (all open); Laufey pull request `#126` (open, not merged).

[^2]: [The Last Proof of Human Craft: Forging a Microsoft Edge Full Chain](https://blog.orange.tw/posts/2026-10-the-last-proof-of-human-craft-browser-full-chain/): the write-up `Summer` pointed to on 2026-10-30. It is cited as the example she gave, not as a verified claim about Deno Desktop.

[^3]: [Security, Electron](https://www.electronjs.org/docs/latest/tutorial/security#checklist-security-recommendations): the checklist `Summer` pointed to on 2026-10-30. Which of its items are impossible in Deno Desktop is her claim, not checked here.

[^4]: [Content Blockers: First Look, WebKit](https://webkit.org/blog/3476/content-blockers-first-look/): the WebKit content-blocker approach `Summer` pointed to on 2026-10-31.

[^5]: The three upstream items `Summer` linked on 2026-11-08: [denoland/deno discussions #36651](https://github.com/denoland/deno/discussions/36651), [issues #36861](https://github.com/denoland/deno/issues/36861), [issues #36860](https://github.com/denoland/deno/issues/36860). Titles read 2026-11-09; their open/closed state was not checked.

[^6]: [littledivy/laufey issues #104](https://github.com/littledivy/laufey/issues/104), "MenuItem.icon / checked / tooltip are ignored by the Windows tray menu (tray_win.cc)": title, body, and open state read 2026-12-02; filed 2026-10-03 by `bakasmarius`.

[^7]: GitHub API, read 2026-12-16: [`are-we-dodo-yet/dodo` pull request 63](https://github.com/are-we-dodo-yet/dodo/pull/63), "fix(desktop): only trusted origins can call bindings", open, 6 files, +99/−13, its body placing the check in Laufey; [`are-we-dodo-yet/laufey` pull request 4](https://github.com/are-we-dodo-yet/laufey/pull/4), "feat: only dispatch JS calls from trusted origins", open, adding the sender URL as API 36.

[^8]: GitHub API, read 2026-12-19: [`are-we-dodo-yet/laufey` issue 7](https://github.com/are-we-dodo-yet/laufey/issues/7), "Receipt check relies on the sender URL on WebView2 and WebKitGTK (sandboxed documents, subframes)", open, created 2026-12-16T22:52:54Z, its body stating the gaps predate `laufey#4`, CEF is not affected, macOS/iOS sandboxed-frame reporting is not verified, and a per-window init-script secret is a possible, unverified direction; [`are-we-dodo-yet/laufey` pull request 4](https://github.com/are-we-dodo-yet/laufey/pull/4), open, head `f316867`, its Known limitations naming the WebView2/WebKitGTK sender-URL gap as tracked in #7; [`are-we-dodo-yet/dodo` pull request 63](https://github.com/are-we-dodo-yet/dodo/pull/63), open.
