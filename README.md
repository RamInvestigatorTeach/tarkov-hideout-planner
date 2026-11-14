<div align="center">

<a href="https://github.com/RamInvestigatorTeach/tarkov-hideout-planner/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Tarkov Hideout Planner: free Escape from Tarkov hideout planner with a grid of stations where Lavatory becomes ready to build">
</a>

<h1>Tarkov Hideout Planner: free hideout upgrade, crafts and keep-or-sell planner for Escape from Tarkov</h1>

<p>
Tarkov Hideout Planner is a free, open-source desktop app for Windows, macOS and Linux that shows which <b>hideout upgrades</b> you can build now, merges everything the next levels need into one <b>shopping list</b>, ranks <b>crafts by profit per hour</b> and answers <b>keep or sell</b> for any item.<br>
Set your station levels once, mark upgrades as you build them, and stop selling the bolts you needed.
</p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-31353a?style=flat-square&labelColor=17191b" alt="MIT license"></a>
<img src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-31353a?style=flat-square&labelColor=17191b" alt="Windows, macOS and Linux">
</p>

<p>
</p>

<p>
<a href="#what-can-i-build-now">Build now</a> ·
<a href="#what-do-i-still-need">Shopping list</a> ·
<a href="#what-should-i-craft">Crafts</a> ·
<a href="#can-i-sell-this">Keep or sell</a> ·
<a href="#download">Download</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/tarkov-hideout-upgrade-ready.gif" width="92%" alt="Tarkov hideout planner demo: the last wire is found and Lavatory level 2 turns ready to build">

</div>

## At a glance

| | |
|---|---|
| **What it is** | A desktop planner for the Escape from Tarkov hideout: upgrades you can build, a merged shopping list, craft profit per hour and a keep-or-sell answer for any item |
| **Price and license** | Free, open source under MIT. No account, no ads, no telemetry |
| **Platforms** | Windows 10 / 11, macOS 12+ (Apple Silicon and Intel), Linux (AppImage, .deb). Doesn't need the game on the same computer |
| **Main features** | Station grid with ready / short / building / locked · station pages with requirements and cost to finish · shopping list sorted by cheapest finish · crafts by profit per hour, per craft or overnight · keep-or-sell lookup · craft timers · PvP and PvE |
| **Where data comes from** | Station requirements, crafts, barters and prices from the community API at tarkov.dev; your station levels and items are entered by you |
| **Game interaction** | None. It never touches the game process or its files |
| **Works with** | Tarkov Quest Guide (optional): counts quest items in keep-or-sell |
| **Alternative to** | A spreadsheet of hideout items, the wiki's hideout page, checking flea prices one by one |

Hideout requirements and prices change between seasons and game versions. All numbers in the screenshots are **examples**.

<a name="what-can-i-build-now"></a>
## 1. What can I build now?

The main screen shows every station as a tile: its level, and whether the next level is **ready**, **short** (with how many things are missing), **building** (with time left) or **locked** behind another station. The headline answers the question directly: how many upgrades are ready, and which one is one item short.

<div align="center">
<img src="assets/screenshots/tarkov-hideout-planner-upgrades-ready.png" width="92%" alt="Tarkov hideout planner: 24 stations with four upgrades ready, Lavatory one item short and Heating building">
</div>

Click a station for its page: every requirement (items, other stations, trader loyalty) with what you have, what is missing, what the missing items cost, and what the next level unlocks.

<div align="center">
<img src="assets/screenshots/tarkov-hideout-bitcoin-farm-requirements.png" width="92%" alt="Tarkov Bitcoin Farm level 2 requirements: CPU fans, printed circuit boards, Generator level 3 and Mechanic loyalty with cost to finish">
</div>

<a name="what-do-i-still-need"></a>
## 2. What do I still need?

**Shopping list** merges the requirements of every next level into one list: item, which stations need it, have / need, the cheapest price (flea market after fees, a trader, or a barter), and which station it would **finish**. It is sorted so the first rows complete a station for the least money. Switch to *Everything to max* to plan the whole hideout.

<div align="center">
<img src="assets/screenshots/tarkov-hideout-items-shopping-list.png" width="92%" alt="Tarkov hideout items shopping list: wires, corrugated hose, printed circuit boards, CPU fans and bolts sorted by cheapest finish">
</div>

<a name="what-should-i-craft"></a>
## 3. What should I craft?

**Crafts** lists what your current station levels allow, with the cost of the inputs at today's prices, the value of the result after fees, the craft time and the profit. Sort by **profit per hour** (for when you play), **profit per craft** or **overnight** (long crafts that fit a night). A desktop notification tells you when a craft is done.

<div align="center">
<img src="assets/gifs/tarkov-best-hideout-crafts-profit.gif" width="88%" alt="Tarkov best hideout crafts demo: sorting crafts by profit per hour and by profit per craft">
</div>

<a name="can-i-sell-this"></a>
## 4. Can I sell this?

Type any item. **Keep or sell** gives one answer that counts your hideout's next levels, your open quests (if you use Tarkov Quest Guide or import your progress) and what you already have: *Keep 4. Sell 5.* With the reason for each number and what the rest is worth.

<div align="center">
<img src="assets/gifs/tarkov-keep-or-sell-lookup.gif" width="88%" alt="Tarkov keep or sell demo: typing Bolts gives Keep 4, sell 5; typing Gas analyzer gives Keep 3, find 2">
</div>

## Screens

<table>
<tr>
<td width="33%"><img src="assets/screenshots/tarkov-hideout-planner-upgrades-ready.png" alt="Tarkov hideout upgrades ready"><br><sub><b>Hideout.</b> Ready, short, building.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-hideout-bitcoin-farm-requirements.png" alt="Tarkov hideout station requirements"><br><sub><b>Station.</b> Requirements and cost.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-hideout-items-shopping-list.png" alt="Tarkov hideout shopping list"><br><sub><b>Shopping list.</b> Cheapest finish first.</sub></td>
</tr>
<tr>
<td width="33%"><img src="assets/screenshots/tarkov-hideout-crafts-profit-per-hour.png" alt="Tarkov hideout crafts profit per hour"><br><sub><b>Crafts.</b> Profit per hour.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-keep-or-sell-items.png" alt="Tarkov keep or sell items"><br><sub><b>Keep or sell.</b> One answer.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-hideout-planner-settings-pve.png" alt="Tarkov hideout planner settings with PvP and PvE"><br><sub><b>Settings.</b> PvE, prices, timers.</sub></td>
</tr>
</table>

<a name="download"></a>
## Download

| Platform | File | Notes |
|---|---|---|
| Windows | [`TarkovHideoutPlanner-Setup-1.0.0-x64.exe`](https://github.com/RamInvestigatorTeach/tarkov-hideout-planner/releases/latest/download/tarkov-hideout-planner.zip) | Installer; portable zip on the release page |
| macOS | [`TarkovHideoutPlanner-1.0.0-universal.dmg`](https://github.com/RamInvestigatorTeach/tarkov-hideout-planner/releases/latest/download/tarkov-hideout-planner.zip) | Apple Silicon and Intel |
| Linux | [`TarkovHideoutPlanner-1.0.0-x86_64.AppImage`](https://github.com/RamInvestigatorTeach/tarkov-hideout-planner/releases/latest/download/tarkov-hideout-planner.zip) | `.deb` on the release page |
| winget | `winget install TarkovHideoutPlanner.TarkovHideoutPlanner` | After the package is accepted |

About 25 MB. Downloads come only from [GitHub Releases](https://github.com/RamInvestigatorTeach/tarkov-hideout-planner/releases), with SHA-256 checksums, built by GitHub Actions from the tagged source.

### Quick start

1. Open the app, pick **PvP or PvE** and your **edition**.
2. **Set your station levels** once (Settings → Edit levels). It takes about a minute.
3. Open **Shopping list**, then mark upgrades as built when you build them in the game.

## Tarkov Hideout Planner vs the other ways

At the time of writing; check each option yourself, they change.

| | Tarkov Hideout Planner | Wiki hideout page | Spreadsheet | Price websites |
|---|:---:|:---:|:---:|:---:|
| Price | Free, MIT | Free | Free | Free |
| Knows your station levels | ✅ | ❌ | By hand | ❌ |
| Merged shopping list with prices | ✅ | ❌ | By hand | Partly |
| Crafts by profit per hour for your levels | ✅ | ❌ | ❌ | Partly |
| Keep-or-sell with quests counted | ✅ | ❌ | ❌ | ❌ |
| Works offline | ✅ (cached prices) | ❌ | ✅ | ❌ |
| Open source | ✅ | n/a | n/a | Varies |

## Use cases

**Tarkov hideout guide for a new season.** Set the starting levels, follow the shopping list from the top: cheapest finishes first.

**Tarkov hideout items list.** One list of everything the next levels need, with counts.

**Best Tarkov hideout crafts.** Sort crafts by profit per hour before a session, or by overnight before bed.

**What not to sell in Tarkov.** Type the item in Keep or sell before you list it on the flea market.

**Tarkov Bitcoin Farm.** See the cost to the next level and how many graphics cards you can put in.

<a name="faq"></a>
## FAQ

<details><summary><b>What should I upgrade first in the Tarkov hideout?</b></summary>

Usually the stations that unlock others and save money over time. Tarkov Hideout Planner sorts the shopping list so the first rows finish a station for the least money, and the main screen shows which upgrades are ready now.
</details>

<details><summary><b>Which items should I keep for the hideout?</b></summary>

Everything the next levels of your stations need. The Shopping list shows them with counts, and Keep or sell gives a direct answer for any item, including quest needs if you track quests.
</details>

<details><summary><b>What is the most profitable craft in Tarkov?</b></summary>

It changes with flea prices and with your station levels. The Crafts screen calculates profit per hour, per craft and overnight at current prices for the crafts you can start.
</details>

<details><summary><b>Does it read my hideout from the game?</b></summary>

No. It never touches the game. You set your station levels once and mark upgrades as built. Items you have are entered by you or counted from the shopping list as you tick them off.
</details>

<details><summary><b>Does it work for PvE?</b></summary>

Yes. Pick PvE in Settings; requirements and prices follow that mode.
</details>

<details><summary><b>Where do the prices come from?</b></summary>

From the community API at tarkov.dev (flea market after fees, trader prices and barters), refreshed every 10 minutes while the app is open and cached for offline use.
</details>

<details><summary><b>Can I get banned for using it?</b></summary>

It doesn't touch the game in any way: no memory, no files, no overlay, no input. It is a planner in a separate window.
</details>

<details><summary><b>Is it free? Does it collect data?</b></summary>

Yes, free and open source under MIT. No account, no ads, no telemetry; your data stays on your computer. It goes online only for game data, prices and the update check.
</details>

## Roadmap

- [x] Station grid, station pages, shopping list, crafts, keep or sell
- [x] PvP and PvE, craft timers, JSON and CSV export
- [x] Quest items from Tarkov Quest Guide
- [ ] Barter chains in the shopping list (the cheapest path to an item)
- [ ] Bitcoin Farm calculator with graphics card count and payback time
- [ ] Share your hideout as a code
- [ ] More interface languages

## Built with

<p>
<img src="https://img.shields.io/badge/Tauri-2-31353a?style=flat-square&labelColor=17191b&logo=tauri&logoColor=eceff1" alt="Tauri">
<img src="https://img.shields.io/badge/Rust-core-31353a?style=flat-square&labelColor=17191b&logo=rust&logoColor=eceff1" alt="Rust">
<img src="https://img.shields.io/badge/TypeScript-UI-31353a?style=flat-square&labelColor=17191b&logo=typescript&logoColor=eceff1" alt="TypeScript">
<img src="https://img.shields.io/badge/data-tarkov.dev-31353a?style=flat-square&labelColor=17191b" alt="tarkov.dev API">
</p>

## Contributing

Bug reports, craft and price logic fixes, and translations are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Security issues go through [SECURITY.md](SECURITY.md).

<a href="https://star-history.com/#RamInvestigatorTeach/tarkov-hideout-planner&Date"><img src="https://api.star-history.com/svg?repos=RamInvestigatorTeach/tarkov-hideout-planner&type=Date&theme=dark" width="600" alt="Tarkov Hideout Planner star history"></a>

<a href="https://github.com/RamInvestigatorTeach/tarkov-hideout-planner/graphs/contributors"><img src="https://contrib.rocks/image?repo=RamInvestigatorTeach/tarkov-hideout-planner" alt="Tarkov Hideout Planner contributors"></a>

## License and disclaimer

MIT, see [LICENSE](LICENSE).

Tarkov Hideout Planner is an independent fan project. It is **not affiliated with, endorsed or sponsored by Battlestate Games**. Escape from Tarkov and Battlestate Games are trademarks of Battlestate Games Limited; station, item and trader names belong to them and are used to identify the content of the game. The game screenshot in this repository is a promotional image from the Escape from Tarkov Steam page, used for illustration only. Data comes from the community project tarkov.dev, which is not affiliated with this project. Prices and profits are estimates.

<div align="center">
<br>
<p>If Tarkov Hideout Planner kept you from selling the wrong bolts, <b>⭐ star the repo</b> so other players can find it.</p>
<sub>Keywords: tarkov hideout, tarkov hideout planner, tarkov hideout items, tarkov hideout guide, tarkov hideout upgrades, tarkov crafts profit, best tarkov crafts, tarkov keep or sell, tarkov bitcoin farm, tarkov pve hideout</sub>
</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
