---
title: "Discord #general — 2027-01-02"
source: "Discord REST API, channel 1558888938842624093, UTC timestamps"
channel_type: text
author:
  - "CaptainLach"
  - "Tadda"
created: 2027-01-02
description: "Append-only capture of #general from 2027-01-02T09:13:13Z to 2027-01-02T17:13:31Z, pulled from the Discord REST API. 9 messages, 2 participants."
tags:
  - "deno"
  - "dodo"
  - "discord"
---

Append-only capture of `#general` in the Deno Core Working Group Discord, 2027-01-02T09:13:13Z to 2027-01-02T17:13:31Z. Pulled from the Discord REST API, not pasted from a client, so every timestamp below is the server's own UTC timestamp and every message carries its snowflake id. Message text is reproduced verbatim, including typos. Bot and webhook messages are omitted. Attachment and embed URLs are recorded as sent; they may expire.

---
**CaptainLach** — 2027-01-02T09:13:13Z (`1588847624616812595`)

Oh, it is morning

_(2027-01-02T09:14:11Z `1588847871778881546`)_

Good night, but I have managed to get SpaceIDE to work on android, both in standalone and remote workspace mode
[attachment] Screenshot_20270102-092213.png (https://cdn.discordapp.com/attachments/1558888938842624093/1588847870063419563/Screenshot_20270102-092213.png?ex=6b3a1163&is=6b38bfe3&hm=761214d3191b1ec10d14958d33b01ebeeab384e27a08ba2ec08b71ee4b04e705&)
[attachment] Screenshot_20270102-092022.png (https://cdn.discordapp.com/attachments/1558888938842624093/1588847870440898611/Screenshot_20270102-092022.png?ex=6b3a1163&is=6b38bfe3&hm=818e0f826d2b6364fb528fc3fe6b3117a40c38dc8aa97412f76bbba8d1fe9041&)
[attachment] Screenshot_20270102-091525.png (https://cdn.discordapp.com/attachments/1558888938842624093/1588847870902014004/Screenshot_20270102-091525.png?ex=6b3a1163&is=6b38bfe3&hm=2d44585d6bde15656a58fb31ff3a8187651e6634e1501640b680c7c6525d1820&)
[attachment] Screenshot_20270102-091447.png (https://cdn.discordapp.com/attachments/1558888938842624093/1588847871241756745/Screenshot_20270102-091447.png?ex=6b3a1163&is=6b38bfe3&hm=8d56188bb9b9dd7edc149b4e08ffa2992d474d37e6e670e215e4074099f71224&)
[attachment] Screenshot_20270102-084711.png (https://cdn.discordapp.com/attachments/1558888938842624093/1588847871564976128/Screenshot_20270102-084711.png?ex=6b3a1163&is=6b38bfe3&hm=e25c3ed2f51262d4914b43ce313d67a016d4324e52ee9a0f466d4c9fba324b24&)

_(2027-01-02T09:15:22Z `1588848166072090766`)_

If anyone wants to try, FDroid link is at the bottom of https://cache.delta.rocks
[embed] cache.delta.rocks Prebuilt Nix packages of deltarocks


**Tadda** — 2027-01-02T13:29:52Z (`1588912212573945868`)

spaceide for desktop use dodo desktop?

_(2027-01-02T13:36:55Z `1588913988723281952`)_

Also, I’m very curious to see the code to understand how you used Deno to create an APK.


**CaptainLach** — 2027-01-02T17:07:16Z (`1588966925562683542`)

> ↳ replying to Tadda: spaceide for desktop use dodo desktop?

Yes

_(2027-01-02T17:08:31Z `1588967238806020199`)_

> ↳ replying to Tadda: Also, I’m very curious to see the code to understand how you used Deno to create an APK.

The changes are not split properly yet, but they are all public

https://github.com/deltarocks/dodo
[embed] GitHub - deltarocks/dodo: Deno fork, untangling mess Deno fork, untangling mess. Contribute to deltarocks/dodo development by creating an account on GitHub.


**Tadda** — 2027-01-02T17:12:30Z (`1588968242754621613`)

This is very interesting: https://github.com/deltarocks/dodo/commit/1d0cdefa665dcbbbf4d58c34fafe6ab9c65a5ffd. For the time being, I had to fix it this way (I was thinking of opening a PR): https://gitlab.com/kenble/dirdap/dirdap-app/-/commit/4efde88e9c601feb9e9e5add5583ac446e4f3c9f
[embed] fix(desktop): use the app identifier for linux windows and icons ·... Signed-off-by: Yaroslav Bolyukin <iam@lach.pw>

_(2027-01-02T17:13:31Z `1588968499039051902`)_

Did you also fix the permissions logic for the MSI package?
