<img src="nyx-emblem.png" width="112" align="right" alt="Nyx">

# Nyx — Mad Island Expansion

**English** · [Русский](README.ru.md)

**[Download Nyx 3.1 RC 1 for Windows and Linux](https://github.com/Kvasir0/nyx/releases/tag/v3.1.0-rc.1)** · [All releases](https://github.com/Kvasir0/nyx/releases)

## Standalone Russian Localization — 0.2.7 RC

Russian translation of menus, items, creatures and story dialogue for Mad Island 0.6.0.16 beta. Requires BepInEx 5 (tested development environment: 5.4.23.5, Windows x64); no Nyx Core or other Nyx modules required. Story export coverage: 99.98%; full in-game acceptance remains pending.

**[Download ZIP](modules/russian-localization/downloads/0.2.7-rc/Nyx_Russian_Localization_0.2.7_RC.zip?raw=true)** · [DLL](modules/russian-localization/downloads/0.2.7-rc/NyxRussianBootstrap.dll?raw=true) · [Source](modules/russian-localization/downloads/0.2.7-rc/Nyx_Russian_Localization_0.2.7_RC_source.zip?raw=true) · [Checksums](modules/russian-localization/downloads/0.2.7-rc/SHA256.txt)

With BepInEx installed, extract the ZIP into the game directory, then select Русский in the game settings. To update, replace the previous plugin DLL; to uninstall, remove `BepInEx/plugins/NyxRussianBootstrap.dll`. The legacy expansion described below is separate.

## English

Nyx expands crafting, metallurgy and settlement progression in **Mad Island**. It adds houses, interiors, the Item Atlas, a Catalogue and worker management. Install the full package or choose individual modules. Setup resolves their required dependencies. Nyx supports Russian, English, Chinese and Japanese.

## Install

1. In Steam, select **`beta_open`** in Mad Island's properties. Nyx targets the current build on that branch.
2. Download `Nyx_3.1_RC1_Windows-Linux.zip` from the release **Assets**. Extract the entire ZIP to a folder outside the game directory and close the game.
3. **Windows** — run `Nyx_Setup_Windows.exe`. Select the folder containing `Mad Island.exe` or use **Find installed game**.
4. **Linux / Steam Deck** — open a terminal in the extracted folder and run `bash Nyx_Setup_Linux.sh` (requires Python 3). Use Desktop Mode on Steam Deck. Enable Proton for Mad Island and add `WINEDLLOVERRIDES="winhttp.dll=n,b" %command%` to the Steam launch options. Keep your existing options and a single `%command%` token.

Back up your save before upgrading. Keep the existing module selection when continuing a world. Removing a content module may remove its items or buildings from that world. Run the same setup to update or uninstall Nyx.

## Island UI compatibility

[Island UI 0.9.9 by Maliekee](https://github.com/Maliekee/Island-UI/releases/tag/v0.9.9) is optional. When it is present, placed Nyx workbenches and containers integrate with Island UI. The Storage and Crafting tabs in the Nyx window remain available when their modules are enabled. Standalone Nyx also provides its own tool slots. Setup can fetch the original Island UI release on request and verify its SHA-256.

## Settings and updates

Select the **Nyx emblem in the top-right corner of the main menu** before loading a world. Select **Check for updates** to search for a new release. Then select **Prepare update** for a compatible package and restart the game when it is ready. **Manual installation** opens GitHub Releases in the browser. Use the full installer for first-time setup or to change installed modules.

## Known limitations

Tool-tier selection through the Island UI belt is still being checked. RC 6 fixes harvested corn stacking through Nyx's storage interface.

## Support

Report problems in [Issues](https://github.com/Kvasir0/nyx/issues). Include your Nyx version, game branch, OS, Island UI version if installed, and steps to reproduce the issue. The log is at `BepInEx/LogOutput.log`. Third-party licenses are included with the installer.

## Русский

[Описание и инструкция по установке на русском](README.ru.md).
