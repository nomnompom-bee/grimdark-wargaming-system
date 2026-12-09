# Warhammer 40K for Foundry VTT

**Unofficial 11th-edition tabletop system · v0.1.26 · Early Alpha**

A community fan project designed to make miniature wargaming more accessible through Foundry Virtual Tabletop. The aim is to preserve the traditional tabletop experience while reducing repetitive preparation and bookkeeping, helping newcomers learn the game and allowing existing players to enjoy remote battles with friends.

This system is built around manual play. Players make tactical decisions, roll dice and resolve rules themselves; the system provides tools to organise armies and manage the battlefield.

## Features

- **Army importing:** Import resolved New Recruit / BattleScribe `.ros`, `.rosz` and compatible JSON roster files. Experimental support for compatible IRONBUILT JSON exports.
- **Model datasheets:** Individual model profiles, ranged and melee weapons, abilities, keywords and stratagems.
- **Custom miniature artwork:** Assign separate images to different models within a squad. Reuse saved artwork and footprint dimensions across future army imports.
- **Battlefield measurements:** Round, oval and rectangular hull footprints with horizontal edge-to-edge measurements on gridless, inch-calibrated scenes.
- **Squad Manager:** Colour-only squad markers, group selection, starting strength, surviving model counts and manual squad Battle-shock.
- **Health and status tracking:** Individual miniature HP, visible health bars and manual battlefield reminders.
- **Objective Control:** Create objective zones, assign teams and view estimated objective control.
- **Mission cards:** Original casual-play mission decks and randomised battle setup for 2–8 teams.
- **Faction Compendiums:** Build your own faction catalogues from imported roster data.
- **Beginner Handbook:** 20 introductory chapters with examples, diagrams and references to official rules.
- **Faction Guide:** 36 faction and chapter journals with lore, tactical overviews and custom image support.
- **Stratagem browser:** Filter imported stratagems by phase and share them in chat.
- **Automatic organisation:** Imported armies are sorted into category folders such as Character, Battleline, Infantry and Vehicle.

## Requirements

- A licensed installation of [Foundry Virtual Tabletop](https://foundryvtt.com/).
- Foundry VTT **V14, Build 371** is the current development target. Compatibility with other builds is not guaranteed.
- Your own roster exports and any artwork you have permission to use.

## Installation

### Manifest URL (once the GitHub release is published)

1. Open Foundry's Setup screen and select **Game Systems**.
2. Click **Install System**.
3. Paste the manifest URL below into the Manifest URL field and click **Install**.

```text
https://github.com/nomnompom-bee/wh40k-foundry/releases/latest/download/system.json
```

The manifest installation method requires a published release containing a configured `system.json` and matching ZIP. Until those assets are available, use manual installation.

### Manual installation

1. Download the system ZIP from [Releases](https://github.com/nomnompom-bee/wh40k-foundry/releases) when available.
2. Close Foundry and extract the `wh40k-11e` folder into your Foundry user data directory under `Data/systems/`.
3. Ensure `system.json` is directly inside that folder.
4. Launch Foundry and create a world using **40K 11e – Manual Tabletop**.

**Updating:** Back up your world before replacing an older system folder. Keep the system ID `wh40k-11e` unchanged and never delete your `Data/worlds/` folder.

## Getting started

The full starter-content edition includes an optional **40K Install Starter Armies** button in the Actors sidebar to import four example armies and their artwork library entries. Existing content is not overwritten. The examples are not balanced to identical points totals.

1. In the Actors sidebar, open **40K Import Roster** and import an army. Specify its faction or chapter where necessary.
2. Open the Journal sidebar and select **40K Create / Update Beginner Handbook** and **40K Create / Update Faction Journals**.
3. Create a gridless battlefield with measurement units set to inches, then place one token per miniature. Use unlinked tokens for independent HP.
4. Assign teams through **40K Objective Control**, then group miniatures using **40K Squad Manager**.
5. In Cards, select **40K Create Mission Decks**, then open **40K Randomised Battle Setup** if you want a custom randomised mission.
6. Configure individual portraits and model profiles on your datasheets. The persistent library is located under **Settings → Configure Settings → Warhammer 40K → Unit Artwork Library**.

Use the Battle Reference toolbar tool whenever you need a quick reminder of the turn or attack sequence.

## Development roadmap

Planned features include dedicated terrain and wall tools, deployment zones, coherency and tactical range indicators, assisted combat, and an optional AI opponent for solo play. These are not available in the current release. Priorities may change based on testing and community feedback.

## Feedback and bug reports

This project is in early alpha. Bugs, incomplete functionality and interface issues are possible. Community feedback is welcome.

- [Submit feedback or suggest a feature](https://docs.google.com/forms/d/e/1FAIpQLSchi4a3KI-scq3ddN9sCv0qJTkAdRKt6i6LPO9IZixZSNbFEQ/viewform?usp=header)
- [GitHub Issues](https://github.com/nomnompom-bee/wh40k-foundry/issues)

When reporting a bug, include your Foundry build, system version, steps to reproduce, screenshots and relevant console errors. Remove private information before sharing logs or roster files.

## Development transparency

AI-assisted development has been used to make the project workload more manageable, including coding, documentation and testing assistance. The project is iteratively designed and refined through user feedback.

Automated regression tests are included in the package and can be run with `node --test tests/*.test.mjs` using Node.js 22 or later. Automated tests do not guarantee compatibility with a live Foundry installation or every possible roster export.

## Disclaimer and credits

This is an independent, unofficial fan project. It is not affiliated with, endorsed by, or sponsored by Games Workshop or Foundry Gaming. Warhammer 40,000 and related names, imagery and trademarks belong to their respective rights holders.

This system does not include a complete official faction rules database. The full starter-content build contains imported roster references and miniature artwork; distribute that build only when the relevant permissions have been confirmed. Some reference features may link to external resources. Users can also supply their own roster data and artwork, and should ensure they have appropriate permissions for its use. The handbook and starter missions are unofficial companions, not substitutes for current official rules or tournament mission packs.

- [Official Warhammer 40,000 rules and downloads](https://www.warhammer-community.com/en-gb/downloads/warhammer-40000/)
- [New Recruit](https://www.newrecruit.eu/)
- [Foundry Virtual Tabletop](https://foundryvtt.com/)

No official endorsement or licence is implied. This README does not grant permission to redistribute third-party intellectual property.
