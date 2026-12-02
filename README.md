# IFZ Core Framework

**MissAstolfo Mod Collection — Infection Free Zone**

One installer. Two optional gameplay mods. Independent management and recovery.

> **Public beta — 2 December 2026:** Version 0.7.4-beta is the first public release. Use the bundled local packages; experimental remote reinstallation, general automatic upgrades and framework self-updating are not ready for production.

## Download

**[Download the Public Beta (v0.7.4-beta)](https://github.com/MissAstolfo/IFZ-Core-Framework/releases/tag/v0.7.4-beta)**

In the release's Assets section, choose `IFZ_Core_Framework_0.7.4_Public_Beta_Candidate.zip`. The separate SHA-256 TXT file is for optional integrity verification. Do not download GitHub's automatically generated source-code archives for installation.

**[Read the Steam Community Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3849514659)** — beginner-friendly setup instructions, mod features, troubleshooting and recovery.

## The collection

| Component | Beta version | Purpose |
| --- | --- | --- |
| IFZ Core Framework | 0.7.4 | Installation, dependency management and recovery |
| Reclamation Arsenal | 0.8.6 | Expanded equipment, combat and squad progression |
| Outbreak Command | 1.5.8 | Cheat menu and administrative controls |

Install either gameplay mod, both, or neither. No Steam Workshop subscription is required.

## IFZ Core Framework

A graphical mod manager designed for players with no previous modding experience.

- Automatically locates supported Steam game installations, with a manual folder picker.
- Offers to install the verified BepInEx 5.4.23.2 loader if missing.
- Independently installs, repairs and removes the bundled gameplay mods.
- Verifies package integrity and retains recovery backups.
- Supports rollback and a separate full vanilla recovery option.
- Reports registered third-party plugins and overlapping Harmony patches on request.

Open the manager with **F8** by default.

## Reclamation Arsenal

Expand the equipment and progression systems of Infection Free Zone.

- New firearms and melee equipment, including rusty, standard and modified variants where supported.
- Light, standard and heavy armour, specialised camouflage and tactical defence changes.
- Magazine and belt handling, reload timers, ammunition displays and range-based damage.
- Custom artwork, scavenging and crafting changes.
- Optional experimental infected evolution, including Runner, Bruiser, Stalker, Armoured Infected, Juggernaut and Apex Alpha variants.
- Individual soldier levels 1–10 and a catalogue of 40 veteran boons: 25 Small, 10 Medium and 5 Max.
- A fifth squad slot unlocks when four members reach level 10; normal replenishment is required.

Arsenal integrates into ordinary gameplay and does not require Outbreak Command.

## Outbreak Command

An optional cheat menu for players who want more control over their settlement.

- Add resources, items and population.
- Grant squad skills and control individual veteran progression when Arsenal is installed.
- Accelerate construction, research, crafting and other supported operations.
- Manage storage and squad automation.
- Export on-demand diagnostic reports.

Open the cheat menu with **Insert** by default in a loaded settlement. Arsenal-exclusive features require Arsenal; the rest of Outbreak works independently.

## Getting started

1. Download the installer ZIP from [GitHub Releases](https://github.com/MissAstolfo/IFZ-Core-Framework/releases).
2. Back up saves, close the game and extract the entire ZIP.
3. Double-click **START HERE - Install.vbs** and follow the graphical wizard.
4. Launch Infection Free Zone through Steam and open Core Framework with **F8**.
5. Select the gameplay mods you want and approve installation.
6. After installation completes and the helper closes, press **Play** in Steam.

See the [installation and recovery guide](docs/INSTALLATION.md) for requirements and troubleshooting.

## Compatibility and safety

The tested reference environment is Infection Free Zone 0.26.11.21 10 BETA on Windows x64 with BepInEx 5.4.23.2. Other game versions and operating systems are not certified. Both gameplay mods have been tested together and separately; compatibility with unspecified external mods is not guaranteed.

Normal management is restricted to this collection's known files. **Restore vanilla game / remove all mods** is a separate action that backs up and removes the recognised BepInEx installation, including other BepInEx plugins. Steam verification is a separate manual step.

Modded saves may not work after removing or downgrading a mod. Keep a compatible pre-mod backup and use a fresh zone for testing.

See the [compatibility guide](docs/COMPATIBILITY.md) for third-party mod authors and diagnostic limitations.

## Frequently asked questions

**Do I need both gameplay mods?** No. Each is optional.

**Do I need Steam Workshop?** No. The bundled packages install locally; internet is required for the BepInEx download if the loader is missing.

**Does the manager automatically update from GitHub?** Signed GitHub notices and manifest checks are implemented. Fixed-version authenticated remote reinstallation is in testing. General version upgrades and framework self-updating are not available yet.

**Can I use other mods?** The collection is designed to coexist with independent BepInEx plugins, but shared gameplay changes require testing.

**Is this an official game modification?** No. This project is independent and is not affiliated with or endorsed by the developers or publisher of Infection Free Zone.

## Documentation and support

- [Installation and recovery](docs/INSTALLATION.md)
- [Compatibility and interoperability](docs/COMPATIBILITY.md)
- [Development changelog](CHANGELOG.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)
- [Report a bug or request a feature](https://github.com/MissAstolfo/IFZ-Core-Framework/issues/new/choose)

## Licence and credits

Licensed under the [MissAstolfo Mod Collection Licence (MMCL 1.1)](LICENSE.md). Free personal gameplay and independent compatibility extensions are permitted under its terms. Redistribution and commercial use of protected project material require permission, subject to applicable law and third-party terms. Monetised gameplay footage is permitted. MissAstolfo is the creator's public publishing pseudonym; all applicable rights not expressly granted are reserved, including separate commercial licensing, sale and official game integration.

**Build creator and builder: MissAstolfo.**  
AI-assisted art generation, clean-up and optimisation.

Third-party software and trademarks remain subject to their respective owners' rights and licences.
