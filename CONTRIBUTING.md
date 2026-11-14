# Contributing to Tarkov Hideout Planner

Thanks for helping make Tarkov Hideout Planner, the free hideout planner for Escape from Tarkov, better. Bug reports, craft and price logic fixes, translations, docs and code are all welcome.

## Before you start
- Search [issues](https://github.com/RamInvestigatorTeach/tarkov-hideout-planner/issues) and [Discussions](https://github.com/RamInvestigatorTeach/tarkov-hideout-planner/discussions) first.
- For anything bigger than a small fix, open an issue so we can agree on the approach before you write code.

## What Tarkov Hideout Planner will not become
These are not up for discussion, so please do not spend time on them:
- No reading of the game's memory, files or network traffic; station levels and items are entered by the player.
- No buying or selling on the flea market for the player, no automation, no bots.
- No real-money trading, boosting or item-selling services, no links to them.
- No account, no cloud sync, no telemetry, no ads.
- No claim that Tarkov Hideout Planner is "undetected", "ban-proof" or approved by Battlestate Games.

## Reporting a bug
Use the **Bug report** template. The most useful things to include: the Tarkov Hideout Planner version, operating system, PvP or PvE, the station and level, and the item or craft involved, what you saw and what you expected. *Settings → Copy diagnostics* fills most of it and contains no account names.

## Development setup
```bash
git clone https://github.com/RamInvestigatorTeach/tarkov-hideout-planner
cd tarkov-hideout-planner
# app source lives in /app (Tauri 2 + Rust + TypeScript)
npm install
npm run tauri dev
```

## What a good pull request looks like
- One topic per PR, with a short description and a linked issue.
- **Profit and price logic**: say how fees, barters and trader prices are counted, with one worked example in the PR description.
- **Requirements**: station and craft data come from tarkov.dev; fix them there and add a local override here only while the fix is pending, with the game version.
- **Keep or sell**: every number in the answer must have a visible reason (station, quest, count).
- **UI** changes follow `design/DESIGN.md`: Saira and Saira Condensed, Martian Mono for numbers, graphite surfaces with one amber accent `#ffb21e`, 8–10 px radii, 1 px borders, no gradients, no emoji in the UI. Re-render the screenshots with `python design/render.py .`
- No new network requests without discussion. Automatic requests are only game data and prices from tarkov.dev and the update check.
- Update `CHANGELOG.md` under **Unreleased**.

## Game data
Station requirements, crafts, barters and prices come from the community API at tarkov.dev; please report data errors there. Prices are estimates and change all the time.

## Code of conduct
Be kind, assume good intent, keep discussions about the work. No cheat requests, no links to cheats, no harassment of other players or of the game's developers.

By contributing you agree that your contribution is licensed under the MIT License.
