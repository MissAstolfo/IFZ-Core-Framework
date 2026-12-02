# Changelog

This changelog records the public beta and preceding development builds.

## v0.7.4-beta — First public beta (2 December 2026)

- [Release page](https://github.com/MissAstolfo/IFZ-Core-Framework/releases/tag/v0.7.4-beta).
- Bundles Core Framework 0.7.4, Reclamation Arsenal 0.8.6 and Outbreak Command 1.5.8 under MMCL 1.1.
- Local installation and signed version notice verification tested by the creator; all seven signature rejection and nine synthetic manifest parser tests passed.
- Offline-first distribution. Remote reinstallation and third-party gameplay interoperability remain unverified. General version upgrades and framework self-updating are not available.

## Core Framework 0.7.4 — Final beta preparation

- Corrected diagnostic comparisons to use the actual bundled versions.
- Reuse parsed package versions and normalised standard plugin paths; skip routine helper checksum reads when the manager is hidden during gameplay.
- Fresh integrity checks remain required before installation and recovery.
- Retain both exact gameplay packages, MMCL 1.1 and existing recovery worker.
- Separate creator signing and test plans from the player-facing package. The creator subsequently verified the installed component versions, local installation, signature tests and live signed notices for the public beta; general remote version upgrades and self-update are not available.

## Core Framework 0.7.3 / Arsenal 0.8.6 / Outbreak 1.5.8 — Public beta candidate

- Include MMCL 1.1 and third-party notices in every distribution package.
- Update installer licence acceptance and pinned archive metadata.
- Standalone gameplay installers require an existing BepInEx 5 loader, licence acceptance and a supported game fingerprint.
- Retain known rollback journal pairs for the previous two gameplay versions.
- Keep gameplay code unchanged except version labels; preserve all existing icons.
- Version-specific signed test endpoints preserve previous signed fixtures. Remote reinstallation and Windows regression tests remain outstanding.

## Core Framework 0.7.2 — Remote reinstallation test

- Fixed-version signed downloads, separate approval and independent worker verification; end-to-end remote installation remains untested.

## Core Framework 0.7.1 — Manifest preview

- Signed package manifest validation; 7/7 signature and 9/9 synthetic parser tests passed in game.

## Core Framework 0.7.0 — Signed notice preview

- Pin the creator's RSA public key. Live signed GitHub notice verification passed.

## Core Framework 0.6.0 — Notice preview

- GitHub notice checking and initial graphical licence acceptance.

## Core Framework 0.5.0a — Simplified setup

- One clearly named graphical launcher, short README and Support folder.
- Installed framework version remains 0.5.0.
- Existing installation workers and bundled gameplay packages are unchanged.

## Core Framework 0.5.0 — Independent distribution

- Removed Workshop subscription requirements and private test switches.
- Added registered-plugin and shared Harmony patch diagnostics, configurable manager hotkey and declared dependency safeguards.
- Retained independent installation, repair, uninstall, rollback and full vanilla recovery.
- GitHub release discovery and signed remote updates are not yet implemented.

## Core Framework 0.4.x — Local mod management

- Graphical installation and first-time setup, automatic Steam game location detection and consent-based BepInEx bootstrap.
- Individual repair, uninstall and recovery with backups.
- Single-instance setup and console-free launcher.
- Manual Steam handoff after installer completion to avoid the Steam running-session race.

## Reclamation Arsenal 0.8.5 — Maintenance

- Optimised skill lookups and reviewed documentation.
- Preserved artwork, identifiers, veteran progression and intended gameplay balance.

## Outbreak Command 1.5.7 — Maintenance

- Cached inventory filtering and reviewed documentation.
- Retained independent operation and optional Arsenal integration.
- Retained on-demand diagnostics; no new automatic scans.
