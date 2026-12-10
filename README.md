# Grimdark Wargaming System

**Early Alpha | Foundry VTT**

An independently developed tabletop wargaming system for Foundry VTT, designed for grimdark science-fiction warfare and compatibility with Warhammer 40,000 gameplay mechanics.

Originally developed as a personal project for me and my friends, this system aims to make tabletop warfare more accessible, immersive and enjoyable.

The project provides a digital environment for miniature warfare, narrative campaigns, cinematic battle reports and multiplayer battles.

## Features

- **Army Importing:** Import resolved New Recruit / BattleScribe `.ros`, `.rosz` and compatible JSON roster files. Experimental support for compatible IRONBUILT JSON exports.
- **Model Datasheets:** Individual model profiles, ranged and melee weapons, abilities, keywords and stratagems from imported roster data.
- **Custom Miniature Artwork:** Assign separate images to different models within a squad. Reuse saved artwork and footprint dimensions across future army imports.
- **Battlefield Measurements:** Round, oval and rectangular hull footprints with horizontal edge-to-edge measurements on gridless, inch-calibrated scenes.
- **Squad Manager:** Colour-coded squad markers, group selection, starting strength, surviving model counts and manual squad Battle-shock.
- **Health and Status Tracking:** Individual miniature HP, visible health bars and manual battlefield reminders.
- **Objective Control:** Create objective zones, assign teams and view estimated objective control.
- **Mission Cards:** Original casual-play mission decks and randomised battle setups for 2–8 teams.
- **Faction Compendiums:** Build your own faction catalogues from imported roster data.
- **Beginner Handbook:** 20 introductory chapters with examples, diagrams and references to official rules.
- **Faction Guide:** 36 faction and chapter journals with lore, tactical overviews and custom image support.
- **Stratagem Browser:** Filter imported stratagems by phase and share them in chat.
- **Automatic Organisation:** Imported armies are sorted into category folders such as Character, Battleline, Infantry and Vehicle.
- **Optional Battle Tracker:** A companion multiplayer module for tracking victory points, command points, battle rounds, phases and active armies.

## Requirements

- A licensed installation of [Foundry Virtual Tabletop](https://foundryvtt.com/).
- Foundry VTT **V14, Build 371** is the current development target. Compatibility with other builds is not guaranteed.
- Your own compatible roster exports and any artwork you have permission to use.

## Installation

### Game System — Manifest Installation

1. Open the Foundry VTT Setup screen.
2. Select **Game Systems**.
3. Click **Install System**.
4. Paste the following manifest URL into the Manifest URL field.
5. Click **Install**.

```
https://github.com/nomnompom-bee/grimdark-wargaming-system/releases/latest/download/system.json
```

Once installed, create a new world using **Grimdark Wargaming – Manual Tabletop**.

### Battle Tracker — Optional Module

The Battle Tracker is a separate companion module designed for manual multiplayer battle management.

1. Open the Foundry VTT Setup screen.
2. Select **Add-on Modules**.
3. Click **Install Module**.
4. Paste the following manifest URL.

```
https://github.com/nomnompom-bee/grimdark-wargaming-system/releases/download/v0.1.26/module.json
```

5. Click **Install**.
6. Launch your world and enable the module through **Settings → Manage Modules**.

### Manual Installation

1. Download the game system ZIP from the [GitHub Releases](https://github.com/nomnompom-bee/grimdark-wargaming-system/releases) page.
2. Close Foundry VTT.
3. Extract the `wh40k-11e` folder into your Foundry user data directory under `Data/systems/`.
4. Ensure `system.json` is directly inside that folder.
5. Launch Foundry and create a world using the installed system.

### Updating and Existing Worlds

Always back up your world before installing a new version or replacing an existing system folder.

The internal system ID `wh40k-11e` and module ID `wh40k-battle-tracker` have been retained to maintain compatibility with existing installations following the project's rebrand.

Do not rename the internal package folders or delete your `Data/worlds/` directory.

## Getting Started

1. In the Actors sidebar, open **40K Import Roster** and import your army. Specify its faction or chapter where necessary.
2. Open the Journal sidebar and select **40K Create / Update Beginner Handbook** and **40K Create / Update Faction Journals**.
3. Create a gridless battlefield with measurement units set to inches.
4. Place one token per miniature. Use unlinked tokens for independent HP.
5. Assign teams through **40K Objective Control**.
6. Group miniatures using **40K Squad Manager**.
7. In the Cards sidebar, select **40K Create Mission Decks**, then open **40K Randomised Battle Setup** for a custom randomised mission.
8. Configure individual portraits and model profiles on your datasheets.

The persistent artwork library is currently located under **Settings → Configure Settings → Warhammer 40K → Unit Artwork Library**.

Use the Battle Reference toolbar tool whenever you need a quick reminder of the turn or attack sequence.

Some interface elements retain their previous naming during the transition to Grimdark Wargaming System.

## Starter Content

The starter-content edition includes an optional starter army installation feature containing four example armies and associated artwork library entries.

Existing world content is not overwritten. Example armies are not necessarily balanced to identical points totals.

Availability of starter content is subject to appropriate third-party permissions. Players may independently import their own compatible roster files and assign their own permitted artwork.

## Project Vision

Grimdark Wargaming System aims to provide an accessible digital environment for tabletop miniature warfare while encouraging creativity, community interaction and interest in the physical tabletop hobby.

Whether you are learning the fundamentals, playing with friends remotely, creating narrative campaigns or producing cinematic battle reports, the system is designed to provide a flexible foundation for your battles.

The project is intended to complement the physical miniature wargaming hobby rather than replace it.

## Development Roadmap

Planned features include:

- Dedicated terrain and wall tools
- Deployment zone management
- Unit coherency indicators
- Tactical range indicators
- Assisted combat resolution
- Expanded battlefield management
- Optional AI opponent for solo play

These features are not available in the current release. Development priorities may change based on testing, technical limitations and community feedback.

## Development Transparency

This project is independently developed and remains in early alpha.

AI-assisted development has been used to help manage the project's workload, including assistance with programming, documentation and feature development.

Bugs, incomplete functionality and interface issues are to be expected as development continues.

## Feedback and Bug Reports

Community feedback, suggestions and bug reports are welcome.

- [Submit feedback or suggest a feature](https://docs.google.com/forms/d/e/1FAIpQLSchi4a3KI-scq3ddN9sCv0qJTkAdRKt6i6LPO9IZixZSNbFEQ/viewform?usp=header)
- [GitHub Issues](https://github.com/nomnompom-bee/grimdark-wargaming-system/issues)
- [Latest Releases](https://github.com/nomnompom-bee/grimdark-wargaming-system/releases)

When reporting a bug, please include:

- Foundry VTT build
- System version
- Steps to reproduce the issue
- Relevant screenshots
- Relevant console errors

Remove private information before sharing logs or roster files.

## Disclaimer and Intellectual Property

Grimdark Wargaming System is an independent, unofficial tabletop wargaming software project. It is not affiliated with, endorsed by or sponsored by Games Workshop or Foundry Gaming.

References to Warhammer 40,000 are provided to identify intended gameplay compatibility.

Warhammer 40,000 and related names, imagery and trademarks belong to their respective rights holders.

The system does not provide a complete official faction rules database. Users may supply their own compatible roster data and artwork, subject to the applicable permissions and licences.

Any starter-content packages containing third-party roster references, artwork or other protected materials should only be distributed where the appropriate permissions have been obtained.

The handbook, reference tools and original starter missions are unofficial companion resources and are not substitutes for current official rules, publications or tournament mission packs.

No official endorsement or licence is implied. Nothing in this project or its documentation grants permission to redistribute third-party intellectual property.

## Useful Resources

- [Official Warhammer 40,000 Rules and Downloads](https://www.warhammer-community.com/en-gb/downloads/warhammer-40000/)
- [New Recruit](https://www.newrecruit.eu/)
- [Foundry Virtual Tabletop](https://foundryvtt.com/)

Players are encouraged to support the original tabletop hobby, including its official publications, miniatures and local gaming communities.

---

**Grimdark Wargaming System | Independent Development | Early Alpha**

Built for accessibility, creativity and the enjoyment of tabletop warfare.
