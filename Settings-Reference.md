# Settings Reference

Complete list of all Elaina Theme settings. Change these in the League Client under **Settings** → **Elaina Theme**.

## Core Theme

Basic theme behavior and version management.

| Setting | Default | Type | Description |
|---------|---------|------|-------------|
| `Elaina-Plugins` | `true` | boolean | Master toggle to enable or disable all Elaina Theme plugins. |
| `Theme-version` | _empty_ | string | Current installed theme version (managed automatically). |
| `changelog-shown-version` | _empty_ | string | Version of the last displayed changelog (prevents re-showing). |
| `Cdn-version` | _empty_ | string | Current CDN data version (managed automatically). |
| `seconds1` | `0` | number | Theme usage time tracker — seconds component. |
| `minutes1` | `0` | number | Theme usage time tracker — minutes component. |
| `hours1` | `0` | number | Theme usage time tracker — hours component. |
| `Merry-Christmas` | `true` | boolean | Enable Christmas holiday special effects. |
| `prevent-manual-update` | `false` | boolean | Prevent manual theme update prompts. |
| `holiday-message` | `true` | boolean | Show special messages on holidays. |
| `NSFW-Content` | `false` | boolean | Enable NSFW content in the theme (disabled by default). |

## Backup & Restore

Cloud backup and restore configuration.

| Setting | Default | Type | Description |
|---------|---------|------|-------------|
| `backup-datastore` | `false` | boolean | Enable automatic cloud backup of your settings when closing the client. |
| `System-Info` | _empty_ | string | System information string for backup metadata. |
| `last-backup-time` | _empty_ | string | Timestamp of the last successful backup. |

## Wallpaper & Audio

Background wallpapers, slideshows, and audio playback settings.

| Setting | Default | Type | Description |
|---------|---------|------|-------------|
| `pause-audio` | `1` | number | Pause state for background audio (1 = paused). |
| `pause-wallpaper` | `1` | number | Pause state for wallpaper video playback (1 = paused). |
| `mute-audio` | `false` | boolean | Mute the background audio. |
| `NextBg_Count` | `0` | number | Counter for next wallpaper in slideshow rotation. |
| `wallpaper-volume` | `0` | number | Volume level for wallpaper video audio (0.0 to 1.0). |
| `audio-volume` | `0.15` | number | Volume level for background audio (0.0 to 1.0). |
| `audio-loop` | `false` | boolean | Loop background audio when it finishes playing. |
| `manual-wallpaper-name` | `"Ex: Wallpaper.webm"` | string | Manually specify a wallpaper filename to add. |
| `manual-audio-name` | `"Ex: Audio.mp3"` | string | Manually specify an audio filename to add. |
| `wallpaper-slideshow` | `false` | boolean | Automatically cycle through wallpapers at a set interval. |
| `wallpaper-change-slide-time` | `10000` | number | Time between wallpaper changes in slideshow mode (milliseconds). |
| `turnoff-audio-ingame` | `true` | boolean | Automatically mute theme audio when in a game. |
| `disable-theme-audio` | `false` | boolean | Completely disable background audio. |

## Visual Customization

Fonts, colors, UI transparency, and visual toggles.

| Setting | Default | Type | Description |
|---------|---------|------|-------------|
| `new-gamesearch-queue` | `true` | boolean | Use the new game search queue UI style. |
| `custom-navbar-css` | `true` | boolean | Apply custom CSS to the navigation bar. |
| `navbar-content` | _[0 items]_ | array | Custom content items for the navigation bar. |
| `manual-font-name` | `"Ex: Font.ttf"` | string | Manually specify a font filename to add. |
| `hide-homepage-navbar` | `true` | boolean | Hide the navigation bar on the home page. |
| `old-prev/next-button` | `false` | boolean | Use the old-style previous/next wallpaper buttons. |
| `enable-hide-top-navbar-friendlist-button` | `true` | boolean | Show the button that hides/shows the top navbar friend list. |
| `sidebar-transparent` | `false` | boolean | Make the sidebar transparent. |
| `lobby-transparent-filter` | `true` | boolean | Apply a transparency filter to the lobby area. |
| `settings-dialogs-transparent` | `false` | boolean | Make settings dialog backgrounds transparent. |
| `hide-profile-background` | `true` | boolean | Hide the default profile background image. |
| `hide-champions-splash-art` | `false` | boolean | Hide champion splash art in the client. |
| `hide-vertical-lines` | `true` | boolean | Hide vertical decorative lines in the UI. |
| `Custom-Font` | `true` | boolean | Enable custom font for the client UI. |
| `CurrentFont` | `"elaina-herculanum_roman.ttf"` | string | The currently selected font filename. |
| `Font-list` | _[4 items]_ | array | List of available font filenames. |
| `change-nickname-color` | `true` | boolean | Enable custom nickname color in the client. |
| `nickname-color` | `"#f2c1d0"` | string | Hex color code for your nickname. |
| `nickname-opacity` | `"ff"` | string | Opacity (alpha) hex for the nickname color (00-ff). |
| `nickname-color-with-opacity` | `"#f2c1d0ff"` | string | Full hex color with opacity for the nickname (auto-computed). |
| `animate-loading` | `false` | boolean | Enable animated loading screen. |
| `hide-theme-usage-time` | `false` | boolean | Hide the theme usage time counter in settings. |

## Custom Assets

Toggle custom icons, banners, avatars, and other visual replacements.

| Setting | Default | Type | Description |
|---------|---------|------|-------------|
| `manual-banner-name` | `"Ex: Banner.png"` | string | Manually specify a banner filename to add. |
| `sync-user-icons` | `true` | boolean | Sync custom user icons across sessions. |
| `Custom-Icon` | `true` | boolean | Use custom summoner icon. |
| `Custom-Loading-Icon` | `true` | boolean | Use custom loading screen icon. |
| `Custom-Border` | `true` | boolean | Use custom profile border. |
| `Custom-Regalia-Banner` | `true` | boolean | Use custom regalia banner on your profile. |
| `CurrentBanner` | `"faker_2.png"` | string | The currently selected banner filename. |
| `Banner-list` | _[11 items]_ | array | List of available banner filenames. |
| `Custom-Hover-card-backdrop` | `true` | boolean | Use a custom backdrop for player hover cards. |
| `Custom-Avatar` | `true` | boolean | Use a custom avatar image. |
| `Custom-RP-Icon` | `true` | boolean | Use a custom RP currency icon. |
| `Custom-BE-Icon` | `true` | boolean | Use a custom BE currency icon. |
| `Custom-Rank-Icon` | `true` | boolean | Use a custom ranked icon. |
| `Custom-Emblem` | `true` | boolean | Use a custom rank emblem. |
| `Custom-Clash-banner` | `true` | boolean | Use a custom Clash banner. |
| `Custom-Gamemode-Icon` | `true` | boolean | Use custom game mode icons. |
| `Custom-Trophy` | `true` | boolean | Use a custom trophy icon. |
| `Custom-Ticker` | `true` | boolean | Use a custom ticker/notification icon. |
| `Custom-Cursor` | `false` | boolean | Use a custom mouse cursor in the client. |
| `Runes-BG` | `true` | boolean | Use custom rune page backgrounds. |
| `custom-champs-image` | `false` | boolean | Use custom champion images. |

## Plugin Settings

Configuration for each Elaina Theme plugin.

| Setting | Default | Type | Description |
|---------|---------|------|-------------|
| `custom-rp` | `false` | boolean | Display a custom RP (Riot Points) amount. |
| `RP-data` | `"-69"` | string | The custom RP number to display. |
| `custom-be` | `false` | boolean | Display a custom BE (Blue Essence) amount. |
| `BE` | `"-69"` | string | The custom BE number to display. |
| `custom-summoner-lv` | `true` | boolean | Display a custom summoner level. |
| `custom-summoner-lv-number` | `"∞"` | string | The custom summoner level to display. |
| `custom-rank-name` | `true` | boolean | Display a custom rank name on your profile. |
| `Rank-line1` | `"Apprentice"` | string | First line of the custom rank name. |
| `Rank-line2` | `"Witch"` | string | Second line of the custom rank name. |
| `Old-League-Loader-Settings` | `true` | boolean | Show old-style League Loader settings layout. |
| `loot-helper` | `true` | boolean | Enable the loot disenchant helper buttons. |
| `auto_accept` | `false` | boolean | Automatically accept matchmaking queue when a game is found. |
| `auto_accept_button` | `true` | boolean | Show the auto-accept toggle button in the lobby. |
| `dodge-button` | `true` | boolean | Show a dodge button in champion select to leave the queue. |
| `Enable-Invite-Fr` | `true` | boolean | Show the 'Invite All Friends' button in lobby. |
| `Auto-Find-Queue` | `false` | boolean | Automatically search for a new game queue. |
| `Gamemode` | `450` | number | Game mode queue ID for auto-queue (e.g., 450 = ARAM). |
| `Create-Delay` | `15000` | number | Delay before creating a new lobby in auto-queue (milliseconds). |
| `Find-Delay` | `10000` | number | Delay before searching for a match in auto-queue (milliseconds). |
| `Custom-profile-hover` | `false` | boolean | Customize the profile hover card information. |
| `Custom-mastery-score` | `true` | boolean | Display a custom mastery score. |
| `Mastery-Score` | `6969` | number | The custom mastery score number to display. |
| `Custom-rank` | `true` | boolean | Display a custom rank on your profile. |
| `Ranked Queue ID` | `2` | number | Queue ID for custom rank display. |
| `Ranked Tier ID` | `9` | number | Tier ID for custom rank (e.g., 9 = Challenger). |
| `Ranked Division ID` | `0` | number | Division ID for custom rank display. |
| `Custom-challenge-crystal` | `true` | boolean | Display a custom challenge crystal level. |
| `Challenge-Points` | `6969` | number | Custom challenge point total to display. |
| `challengeCrystalLevel` | `9` | number | Custom challenge crystal level (0-9). |
| `Custom-Status` | `false` | boolean | Set a custom status message. |
| `Custom-Status-Local` | `false` | boolean | Display custom status locally only (others won't see it). |
| `status-delay` | `10000` | number | Delay before applying custom status (milliseconds). |
| `Name-Spoofer` | `false` | boolean | Display a custom summoner name (local only). |
| `Spoof-name` | `"Elaina Da Catto"` | string | The custom summoner name to display. |
| `Debug-mode` | `false` | boolean | Enable debug logging in the console. |
| `Dev-mode` | `false` | boolean | Enable developer mode features. |
| `Active-dev-button` | `0` | number | Click counter for developer mode activation (internal). |
| `Dev-button` | `false` | boolean | Whether the developer mode button is visible. |
| `aram-only` | `false` | boolean | Restrict auto-queue to ARAM mode only. |

## TFT Settings

Teamfight Tactics specific UI toggles.

| Setting | Default | Type | Description |
|---------|---------|------|-------------|
| `hide-tft-match-history` | `false` | boolean | Hide TFT match history section. |
| `hide-tft-news` | `false` | boolean | Hide TFT news section. |
| `hide-tft-rotational-shop` | `false` | boolean | Hide TFT rotational shop. |
| `hide-tft-troves` | `false` | boolean | Hide TFT Troves section. |
| `hide-tft-battle-pass` | `false` | boolean | Hide TFT battle pass section. |
| `hide-tft-home` | `false` | boolean | Hide TFT home tab entirely. |

## Deprecated

Settings no longer in active use.

| Setting | Default | Type | Description |
|---------|---------|------|-------------|
| `Force-Update` | `false` | boolean | (Deprecated) Force theme update. |
| `Elaina-First run` | `false` | boolean | (Deprecated) First run flag. |
| `buy-all-champs` | `true` | boolean | (Deprecated) Buy all champions toggle. |
| `ChampsPrice` | `450` | number | (Deprecated) Champion price filter. |
| `Auto-Honor` | `true` | boolean | (Deprecated) Auto-honor a player after game. |
| `Change-CDN-version` | `false` | boolean | (Deprecated) Manual CDN version override. |
| `Hide-linking-settings` | `true` | boolean | (Deprecated) Hide account linking settings. |
| `Hide-verify-acc` | `true` | boolean | (Deprecated) Hide account verification. |
| `hide-overview` | `true` | boolean | (Deprecated) Hide overview tab. |
| `hide-merch` | `true` | boolean | (Deprecated) Hide merchandise section. |
| `hide-patch-note` | `true` | boolean | (Deprecated) Hide patch notes. |
| `hide-esport` | `true` | boolean | (Deprecated) Hide esports section. |
| `Receive-Update` | `true` | boolean | (Deprecated) Receive update notifications. |
| `April fool` joke` | `false` | boolean | (Deprecated) April Fools joke feature. |

## Other Settings

| Setting | Default | Type | Description |
|---------|---------|------|-------------|
| `disable-theme-wallpaper` | `false` | boolean | Disable theme's wallpaper |
| `window-effect-name` | `"transparent"` | string | Effect |
| `window-effect-color-base` | `"#ffffff"` | string | _TODO_ |
| `window-effect-alpha` | `"00"` | string | _TODO_ |
| `window-effect-color` | `"#ffffff00"` | string | Effect color |
| `window-effect-material` | `"none"` | string | Material |
| `hide-summoner-rift-5v5` | `false` | boolean | Hide Summoner Rift 5v5 |
| `hide-aram` | `false` | boolean | Hide ARAM |
| `hide-arena` | `false` | boolean | Hide Arena |
| `hide-custom-game-section` | `false` | boolean | Hide custom game section |
| `hide-tft` | `false` | boolean | Hide TFT |

---

> This page is auto-generated. Descriptions are sourced from `docs/settings-meta.json`.
> To improve descriptions, edit that file and push to the main branch.
