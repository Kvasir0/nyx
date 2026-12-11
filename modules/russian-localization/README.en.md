# Nyx Russian Localization

**0.2.7 RC** · [Русский](README.md)

An independent Russian language module for **Mad Island**. It does not require Nyx Core, legacy Nyx 3.x, Island UI, Nyx Inspector, or other Nyx modules. It adds no gameplay mechanics, items or recipes.

## Downloads

- [**Install ZIP**](downloads/0.2.7-rc/Nyx_Russian_Localization_0.2.7_RC.zip?raw=true)
- [Standalone DLL](downloads/0.2.7-rc/NyxRussianBootstrap.dll?raw=true)
- [C# source snapshot](downloads/0.2.7-rc/Nyx_Russian_Localization_0.2.7_RC_source.zip?raw=true)
- [SHA-256 checksums](downloads/0.2.7-rc/SHA256.txt)

## Installation

1. Close the game and back up your saves.
2. Install [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) if necessary; launch the game once and close it.
3. In Steam, open Mad Island's local files.
4. Extract the install ZIP directly into the game directory containing `Mad Island.exe`. The plugin should be located at `BepInEx/plugins/NyxRussianBootstrap.dll`.
5. Launch the game and select **Русский** in Options → Language.

Alternatively, copy the DLL into `BepInEx/plugins/` manually. No additional language files are needed. To update, replace the previous DLL while the game is closed. Keep only one copy. To uninstall, delete the plugin DLL; optionally delete its own `BepInEx/config/nyx.localization.russian.bootstrap.cfg` file. Do not remove unrelated mods.

## Compatibility and status

Target: **Mad Island 0.6.0.16 beta**, build 2026/12/09–17:09:35; BepInEx 5.4.23.5 (Windows x64 used during development). Other builds, platforms and mod combinations are not separately verified.

The translation uses Japanese as its primary source. Coverage includes menus, item names and descriptions, NPC names, skills, messages, contextual labels and story resources. 4,206 of 4,207 entries in the Japanese story export are covered, including 80 skill descriptions handled separately; the remaining entry is empty in the original. This is data coverage, not comprehensive in-game validation.

This is a release candidate. Full in-game acceptance and independent line-by-line editorial review are pending. Some UI labels may still be cramped or untranslated. The `Text_01/Talk/ Language not found` warning is a known unresolved issue. The module uses English as its safe underlying native locale.

Report issues at [GitHub Issues](https://github.com/Kvasir0/nyx/issues) with the prefix `[Localization]`, game/plugin versions, steps, screenshots and `BepInEx/LogOutput.log` (redact personal data).

The source ZIP contains C# and generated localization tables required for compilation, not game assemblies or BepInEx. Building requires your own game assemblies, BepInEx core and .NET SDK 8.0.408.

[Changelog](CHANGELOG.md) · [Main repository](../../README.md)
