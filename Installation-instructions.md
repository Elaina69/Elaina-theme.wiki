# 2. Installation Instructions

Use the instructions that match your Pengu Loader version. The theme supports both older DataStore-only Pengu builds and Pengu Loader 1.2.0+ builds with PluginFS.

## Requirements

- League Client installed and able to launch normally.
- Pengu Loader installed.
- An Elaina Theme release zip or a local build output from this repository.
- A writable Pengu Loader plugins folder.

## Folder layout

- The theme folder should be placed inside the Pengu Loader plugins directory.
- The folder must contain the built `index.js`, `assets`, `config`, `locales`, and related theme files.
- Do not move files out of the theme folder after installation; relative asset paths depend on that layout.

## Pengu Loader before 1.2.0

Pengu Loader before 1.2.0 does not expose PluginFS to the plugin context. Elaina Theme still works, but settings are saved in Pengu DataStore and asset lists must be updated manually from the settings UI.

1. Install Pengu Loader and open its plugins folder.
2. Copy the built Elaina Theme folder into the plugins folder.
3. Start or restart the League Client.
4. Open League Client Settings -> Elaina Theme.
5. For custom wallpaper, audio, banner, or font files, place the files in the matching asset folder and add each filename in Theme Settings -> Asset library.
6. Reload or restart the client after changing settings that require reload.

### Important notes for older Pengu builds

- Settings are stored in Pengu DataStore, not in `./data/ElainaData.json`.
- The Asset library section is visible because the theme cannot scan the local asset folders automatically.
- When adding files manually, type the filename exactly, including extension.
- Manual backup exports a JSON file and is the safest way to move settings between installs.

## Pengu Loader 1.2.0 and newer (PluginFS)

Pengu Loader 1.2.0 and newer provides PluginFS through `context.fs`. Elaina Theme uses it to persist settings in a JSON file and to scan asset folders automatically.

1. Install or update to Pengu Loader 1.2.0 or newer.
2. Copy the built Elaina Theme folder into the Pengu Loader plugins folder.
3. Start or restart the League Client.
4. Open League Client Settings -> Elaina Theme and verify that the theme tabs are visible.
5. Place wallpapers, audio, banners, and fonts into the matching asset folders.
6. Wait for the theme to refresh lists automatically, or reload the client after adding many files.

### What PluginFS changes

- Settings are stored at `./data/ElainaData.json` inside the theme PluginFS scope.
- Existing Pengu DataStore values are migrated into the file-backed ElainaData cache when possible.
- Asset folder scanning updates `Wallpaper-list`, `Audio-list`, `Banner-list`, and `Font-list`.
- The manual Asset library input is hidden when PluginFS is available.

## After installation

1. Open League Client Settings.
2. Scroll to Elaina Theme.
3. Review Theme Settings, Plugins Settings, and Backup & Restore.
4. Reload or restart the client when the UI asks for it.

---

> This page is generated from `docs/wiki-content.json`, `docs/settings-meta.json`, and `src/src/config/datastoreDefault.js`.
> Edit those files to update the wiki content.
