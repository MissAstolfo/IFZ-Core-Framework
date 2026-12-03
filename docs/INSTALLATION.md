# Installation and recovery

> These instructions apply to the [0.7.6 public release](https://github.com/MissAstolfo/IFZ-Core-Framework/releases/tag/v0.7.6). Use bundled local gameplay packages (Arsenal 0.8.19 and Outbreak 1.6.9); remote package downloads are disabled. The [Steam Community Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3849514659) may still describe the previous beta.

## Requirements

- Infection Free Zone installed through Steam on Windows x64.
- Reference tested game build: 0.26.11.21 10 BETA. Later game versions require separate testing.
- BepInEx 5; the tested bootstrap version is 5.4.23.2.
- A writable game installation and the local Windows .NET Framework C# compiler.
- Internet access if BepInEx needs to be downloaded. Bundled gameplay installation works locally.
- Linux, macOS and Steam Deck are not supported by this installer.

## First-time setup

1. Back up settlement saves outside the game and save directories. Close the game and map editor.
2. Download `IFZ_Core_Framework_0.7.6_Release.zip` from the official [public release](https://github.com/MissAstolfo/IFZ-Core-Framework/releases/tag/v0.7.6) Assets section. Do not use GitHub's automatically generated source-code archives.
3. Extract the entire ZIP to a normal folder. Keep the Support folder beside the launcher.
4. Read the licence bundled with your version and the [third-party notices](../THIRD_PARTY_NOTICES.md). The current repository licence is [MMCL 1.1](../LICENSE.md); older development packages may still include MMCL 1.0. The 0.7.6 public release includes MMCL 1.1 in all three components. Double-click **START HERE - Install.vbs**.
5. Check the automatically detected game directory, or select the correct folder with Browse. Click Install Core Framework.
6. If BepInEx is missing, approve the official download. Setup verifies the pinned SHA-256 before installation. A complete existing loader is preserved; conflicting or partial installations require attention.
7. After setup completes, close it and launch through Steam.

## Install gameplay mods

Press **F8** (default manager hotkey) at the main menu. Choose Reclamation Arsenal, Outbreak Command, both or neither. Approve only the desired packages and confirm installation. The game closes, the graphical installer runs, and the helper closes after success. Wait until Steam displays **Play**, then launch manually.

Outbreak Command opens with **Insert** (default) inside a loaded settlement. Arsenal integrates into normal gameplay. No Workshop subscription is required.

## Upgrading from a previous release

Back up saves and close the game. Install Core Framework 0.7.6 using the new archive, then use the manager to install or reinstall the bundled gameplay mods. Do not use older framework bundles to repair newer gameplay versions. Existing configuration files are retained; optional diagnostics enabled in older test builds may need to be disabled manually. Console acceptance prompts in the new packages accept any capitalisation of ACCEPT.

## Repair, uninstall and rollback

Use the individual mod's Repair / reinstall or Uninstall control. Ordinary removal backs up known plugin files and assets, retains configurations and saves, and leaves unrelated plugins alone. Rollback is available under Advanced diagnostics when its journal and dependency checks permit it. Do not load a save while recovery is incomplete.

Arsenal introduces persistent content and veteran data. Outbreak can make persistent save changes. Removing or downgrading a mod does not undo all gameplay changes. Use a compatible pre-mod backup or a new zone.

## Restore vanilla game

This is a separate, deliberately broad recovery option. It moves the entire BepInEx directory and recognised loader files to an IFZ-Mod-Recovery-* sibling backup, including unrelated BepInEx plugins and Core Framework itself. It does not intentionally modify saves or Workshop maps.

After the helper closes, open Steam > game Properties > Installed Files > Verify integrity of game files. Launch manually. Other loaders, altered launch options or unknown extra files may require separate cleanup; Steam verification alone does not remove every extra file. Do not assume modded saves will load safely in vanilla.

## Troubleshooting

- If setup does not open, use Support/SETUP_DIAGNOSTICS.bat and keep its console open until the wizard finishes.
- If a compiler or compatibility check fails, retain the exact error. Do not disable security software or change system-wide security policies.
- For manager diagnostics, export BepInEx/IFZ_Core_Framework_Report.txt.
- BepInEx/LogOutput.log and installation result files may help identify a failure. Review and redact personal information before sharing.
- See the [compatibility guide](COMPATIBILITY.md) or [report a problem](https://github.com/MissAstolfo/IFZ-Core-Framework/issues/new/choose).
