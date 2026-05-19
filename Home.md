# 1. Home

Elaina Theme is a Pengu Loader theme for the League Client. It changes the client visuals, adds custom assets, provides wallpaper/audio controls, and includes optional quality-of-life plugins.

## Wiki sections

- [2. Installation instructions](Installation-instructions)
- [3. Theme customization](Theme-customization)
- [4. Backup/Restore](Backup-Restore)
- [5. FAQ & Troubleshooting](FAQ-Troubleshooting)

## What Elaina Theme changes

- Custom homepage wallpaper with image/video support.
- Custom background audio with volume, loop, mute, and in-game pause controls.
- Custom font, profile banner, avatar, border, currency icons, rank icons, rune backgrounds, and other client UI assets.
- Interface toggles for transparency, hidden client sections, game tab visibility, profile layout, and nickname styling.
- Optional plugins for queue automation, auto accept, loot helper, invite all friends, profile spoofing, custom status, custom BE/RP, and developer tools.
- Manual JSON backup/restore and optional cloud backup/restore.

## Current configuration model

- On Pengu Loader 1.2.0 and newer, ElainaData stores settings in `./data/ElainaData.json` through PluginFS when `context.fs` is available.
- On older Pengu Loader builds, ElainaData falls back to Pengu DataStore under the `ElainaTheme` key.
- The in-client settings are available from League Client Settings -> Elaina Theme.
- Most visual toggles need a client reload or restart before every affected screen is fully refreshed.

## Generated reference

- Settings loaded from `datastoreDefault.js`: 142
- Visible documented settings: 142
- Main settings tabs in client: Theme Settings, Plugins Settings, Backup & Restore, About Us

---

> This page is generated from `docs/wiki-content.json`, `docs/settings-meta.json`, and `src/src/config/datastoreDefault.js`.
> Edit those files to update the wiki content.
