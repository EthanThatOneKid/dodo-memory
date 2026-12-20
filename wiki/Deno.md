---
"@type": schema:SoftwareApplication
schema:name: Deno
schema:description: A JavaScript, TypeScript, and WebAssembly runtime built on V8 and Rust, created by Ryan Dahl and Bert Belder, whose own development ends about a year after Cloudflare acquired Deno Land Inc. on 2026-10-09.
schema:applicationCategory: DeveloperApplication
schema:license: https://opensource.org/license/mit
schema:sameAs:
  - https://github.com/denoland/deno
  - https://deno.com
  - https://deno.land
wazoo:source: dodo
wiki:priority: high
---

# Deno

A JavaScript, TypeScript, and WebAssembly runtime built on V8 and Rust, created by Ryan Dahl and Bert Belder. Deno 1.0 shipped in May 2020. It is MIT licensed, and the runtime is a single executable that also acts as its own package manager.

## What happened

On 2026-10-09 Cloudflare announced it is acquiring Deno, and the whole Deno team is joining Cloudflare. The announcement post is signed by Kenton Varda and Ryan Dahl and frames the move around self-hosting Workers and Durable Objects. Cloudflare did not disclose terms at the announcement; its Form 10-Q filed 2026-11-05 later disclosed that it acquired Deno Land Inc. on 2026-10-08 for approximately $26.5 million in cash.[^1] Deno had raised $26M in total, including a $21M Series A led by Sequoia in 2022; `netop://ウィビ` read the price as the minimal one investors would agree to, which is his reading, not a fact in the filing.

The part that matters to anyone building on Deno was not in the Cloudflare post. Deno stated separately that it will ship monthly bug-fix and security releases for one more year, then end its own development of the runtime, and that it welcomes others to continue it. The runtime stays open source.

## The clock, by product

| Product            | Plan                                                                                         | Horizon                                                 |
| ------------------ | -------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| Deno CLI / runtime | Maintenance only: monthly bug-fix and security releases, then Deno ends its own development  | about one year from 2026-10-09, so roughly October 2027 |
| Deno Deploy        | keeps running, then shuts down; paying customers get migration support to Cloudflare Workers | about six months, so roughly April 2027                 |
| JSR                | continues; infrastructure moves to Cloudflare                                                | no end date announced                                   |
| `rusty_v8`         | continues, with work toward integrating it into `workerd`                                    | no end date announced                                   |

Deno Deploy Classic is a separate, earlier sunset and was already listed for 2026-07-20, before this announcement. Discussions around the inner workings of [Deno Deploy Architecture](Deno_Deploy_Architecture.md) have provided insight into its historical and current operating mechanisms.

The technical centerpiece of the acquisition is `celld`, Deno's August 2026 self-hostable implementation of Workers and Durable Objects, which Cloudflare wants for self-hosting. Cloudflare is buying the team and that project more than the runtime.

## State of the estate

Checked live on 2026-10-11:

- `denoland/deno`: 108,758 stars, MIT, last push 2026-10-07, two days before the announcement. Not archived.
- `denoland` organization: 235 public repositories, still the home of `deno` and `rusty_v8` (4,007 stars, "Rust bindings for the V8 JavaScript engine").
- `deno_core` on crates.io: last published 2026-09-16.

Nothing has moved yet. The repositories, the crates, the JSR scopes, and the `deno.com` domain are all still Deno's, and no handoff has been agreed or announced.

## Why it matters to the working group

An MIT runtime that nobody will develop is not dead code, it is an unowned one. The pieces that need an owner are the ones that cannot be re-derived from the source: the trademark, the registry scopes, the crate ownership, and the signing keys behind binary distribution. [Deno runtime handoff](Deno_Runtime_Handoff.md) works through which of those can move. [Fresh framework migration](Fresh_Framework_Migration.md) is the one precedent the group has for a project that did move out of `denoland` cleanly.

## Related Technical Discussions

Discussions have explored various technical aspects relevant to Deno and its future, including the potential of [WebGPU and LLM Performance](WebGPU_and_LLM_Performance.md), the characteristics of the [Porffor JavaScript Engine](Porffor_JavaScript_Engine.md), different [File System APIs for Deno](File_System_APIs_for_Deno.md), and the [deno2shell report](Deno_Permission_Model_Security.md) of an unpatched sandbox escape in Deno 2.8.3 to 2.9.8, published 2026-12-01. On 2026-12-17 in `#general` `𐑛𐑦𐑕𐑣𐑸𐑥𐑩𐑯𐑦 | 最不調和の伝播者 | 異議の元素` asked whether Deno is supposed to redirect all stderr writes to stdout when running tests. In the 2026-12-18 follow-up in `#general`, the asker said they had expected stdout and stderr to pass through as-is and that this turned out not to be the case. `Sandeep Kumar Kuanar✌🏼` said he had no idea and asked where the output should be redirected in the big picture. `CaptainLach` offered an expected rationale, not a confirmed one: Deno shows test log outputs, and because stdout and stderr are not synchronized with each other, it is better to bring them together. The capture does not establish whether the behavior is intended.

## Sources

[^1]: Cloudflare, Inc., Form 10-Q for the quarterly period ended 2026-09-30, filed 2026-11-05, Note 16 (Subsequent Events): "On October 8, 2026, the Company acquired Deno Land Inc. which has developed an open-source JavaScript and TypeScript runtime and related developer infrastructure, for approximately $26.5 million in cash." Read 2026-11-12: [Form 10-Q (PDF)](https://d18rn0p25nwr6d.cloudfront.net/CIK-0001477333/a505e6ba-1e41-4435-91ab-3ba8082bc05e.pdf).

- [Deno is joining Cloudflare](https://deno.com/blog/cloudflare), Deno, 2026-10-09. The source of the release schedule and the runtime, Deploy, JSR, and `rusty_v8` commitments quoted above.
- [Deno is joining Cloudflare](https://blog.cloudflare.com/deno-joins-cloudflare), by Kenton Varda and Ryan Dahl, Cloudflare, 2026-10-09.
- [Deno team joins Cloudflare as runtime development and Deploy hosting face an end](https://www.moneymakers.com/articles/news/deno-team-joins-cloudflare-runtime-deploy-transition)
- [Deno joins Cloudflare: runtime sunset and developer reactions](https://aiidelist.com/blog/deno-joins-cloudflare-runtime-sunset-astro-vite-developer-reactions)
