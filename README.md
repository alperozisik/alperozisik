# Alper Özışık

At Smartface, I built tools for mobile developers. At Oracle, I worked with partner engineers across EMEA on cloud architecture and taught hands-on workshops on OCI, Docker, and Kubernetes.

[Jump to my Fantasy Grounds extensions](#fantasy-grounds)

## Smartface Cloud IDE and Cloud9

I designed the JavaScript framework that developers used to build native iOS and Android apps at Smartface. I then prototyped a browser-based successor to our Windows IDE and led three developers in building it on Cloud9. I wrote the protocol that sent changed code and assets to a phone in seconds and built the debugger that let developers inspect the JavaScript running on the device from their browser.

**Contributions to Cloud9.** I extended [Cloud9's Tern plugin](https://github.com/c9/c9.ide.language.javascript.tern/pull/1#issuecomment-133353683) so the IDE could load plugins and JavaScript definitions for code completion. A Cloud9 maintainer confirmed the change shipped upstream. I also [fixed Retina icons for custom debugger plugins](https://github.com/c9/core/pull/355) and [fixed build error reporting](https://github.com/c9/core/pull/378) so developers could see why a stylesheet failed to compile.

**Running the IDE on Azure.** I led the move from Cloud9 hosting to Azure in two months, including testing. I co-designed connection routing and wrote the scripts that provisioned a Docker workspace on demand for each developer, checked its heartbeat, and shut it down.

**International customer work.** I led on-site proofs of concept in the US and the Middle East, including a successful technical evaluation with GE Health. I delivered the agreed work for Alshaya on schedule and taught customer teams how to build native mobile apps with JavaScript.

## Workshops and demos

- **Continuous delivery on Kubernetes.** I contributed [eight labs to the Oracle IMC workshop collection](https://github.com/oracleimc/workshops/commit/78f154567d5e08f6c66151c09c83cd7d8fd7d093). Participants build and deploy a backend service and a web app to Oracle Kubernetes Engine, then automate deployment with Visual Builder Studio. I also [set CPU and memory limits in the sample service](https://github.com/oracleimc/people-service/commit/8072dad7b78b0bf8ab3bb9131e99310e5e0a2705). My [two-day Kubernetes workshop](https://github.com/alperozisik/k8s-basic-workshop) covers the fundamentals behind those steps.
- **Serverless applications.** I added the [Oracle Functions workshop](https://github.com/oracleimc/workshops/commit/58deaa7082c5d1b705e40c552c37ede500afe5ec) to the team's collection. Its four labs cover writing a first function, connecting cloud services, troubleshooting a failure, and exposing a function through an API gateway.
- **Docker builds.** I created the [sample application and build scripts](https://github.com/oracleimc/devcs-docker-build/commit/5db10685b822aadd21d5e52b99b75d5553962995) for a partner webcast on building containers with Oracle Developer Cloud Service.

For an example of my architecture work, the [OCI–Azure scenarios](https://github.com/alperozisik/oci-azure-interconnect) pair six workload designs with cost estimates.

## Personal Projects

### Fantasy Grounds

I've been a Dungeon Master since 1997. I build extensions for the things that come up at the table, from keeping a Stealth roll secret to figuring out who's carrying the party's gold. You can also find me on [Fantasy Grounds Forge as morfil](https://forge.fantasygrounds.com/crafter/10234/view-profile).

| Project | At the table | Get it |
| --- | --- | --- |
| [Quick Summon](https://github.com/alperozisik/FG-Quick-Summon) | Summon creatures from the Actions tab in 5E Legacy (2014). The extension handles spell slots and adds the creatures to the Combat Tracker across 36 spell profiles. | [GitHub Releases](https://github.com/alperozisik/FG-Quick-Summon/releases/latest) |
| [Damage Workbench](https://github.com/alperozisik/FG-Damage-Workbench) | Add that forgotten Sneak Attack die, reroll damage dice, and apply a weapon or cantrip hit as one damage roll. | [Forge](https://forge.fantasygrounds.com/shop/items/3793/view) |
| [Hidden Dice](https://github.com/alperozisik/FG-hidden-dice) | Let players roll from their character sheets while the GM decides which checks, such as Stealth, stay hidden. | [Forge](https://forge.fantasygrounds.com/shop/items/3792/view) |
| [Coin Transfer](https://github.com/alperozisik/FG-CoinTransfer) | Pool loot in the party purse, withdraw coins from a character sheet, or turn a balance into physical coins to carry. | [Forge](https://forge.fantasygrounds.com/shop/items/3794/view) |
| [Turkish Font for Fantasy Grounds](https://github.com/alperozisik/fantasygrounds-turkish-font) | Display Turkish characters such as ğ, ı, İ, and ş with this font extension. | [GitHub Releases](https://github.com/alperozisik/fantasygrounds-turkish-font/releases/latest) |
