# Compatibility and interoperability

The public release baseline (Core Framework 0.7.6, Reclamation Arsenal 0.8.19, Outbreak Command 1.6.9) uses the reference environment tested by the creator on Windows x64, Steam game build 0.26.11.21 10 BETA, with BepInEx 5.4.23.2. This is not a guarantee for newer builds, other operating systems or unspecified third-party mods.

Both gameplay mods can run together or independently; Core Framework can run without either. Neither gameplay mod declares a hard dependency on the other or on Core Framework.

Remote package downloads are disabled in Core Framework 0.7.6. Historical signed notices do not authorize newer remote packages; use the bundled local packages.

## Stable plugin IDs

| Component | BepInEx ID |
| --- | --- |
| Core Framework | `local.ifz.coreframework` |
| Reclamation Arsenal | `local.ifz.reclamation` |
| Outbreak Command | `local.ifz.cheatmenu` |

Use distinct identifiers for new plugins. Both gameplay plugins own their own Harmony patches; they do not globally unpatch other owners. Outbreak detects Arsenal integrations optionally.

## Third-party diagnostics and protection

In Advanced diagnostics, use the scan for loaded mods and shared Harmony patches. It reports registered external plugins and overlapping patched methods. The report is local and is not automatically uploaded.

The manager guards in-game removal and rollback against known declared hard dependencies and checks minimum required versions before installation. Unknown/shared DLL locations are protected. These checks do not detect every incompatibility, undeclared dependency, unregistered plugin or other loader; offline recovery helpers cannot inspect live registration. An overlap is a diagnostic signal, not proof of conflict.

Normal install, repair and individual removal are limited to this collection's known files. **Full vanilla recovery is different:** it backs up the entire recognised BepInEx installation, including third-party mods.

## Potential gameplay conflicts

Arsenal affects equipment, resource IDs, ammunition, armour, damage, loot, skills, crafting, infected spawning and squad slots. Outbreak affects inventory, population, construction, research and other native gameplay systems. Other mods that change those systems may conflict.

Some Arsenal features can be configured individually, including weapon falloff, magazines, variants and infected evolution. Consult its configuration descriptions; restart when required. Do not disable save-dependent custom content or progression on a live modded save without backups.

The manager hotkey is configurable (default F8); Outbreak defaults to Insert.

## Guidance for other mod authors

- Use unique BepInEx IDs, Harmony owner IDs, resource and skill IDs, and dedicated config and asset paths.
- Preserve existing registry entries and prefer targeted patches.
- Declare genuine hard dependencies and minimum versions. Keep optional integrations optional.
- Preserve stable save identifiers; do not assume an unspecified patch order.
- Test fresh zones with individual plugins and combinations before using important saves.
- Report confirmed conflicts with versions and reproducible steps.

No actual external gameplay mod combination has yet been certified compatible. Independent plugins and lawful interoperability are encouraged under the [project licence](../LICENSE.md).
