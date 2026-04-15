# Elaina Theme Wiki

Welcome to the **Elaina Theme** wiki — your guide to customizing and using the theme for [Pengu Loader](https://pengu.lol).

## Quick Links

- [**Plugins**](Plugins) — All available plugins and how to use them (15 plugins)
- [**Settings Reference**](Settings-Reference) — Complete list of all settings (129+ options)
- [**Theme Customization**](Theme-Customization) — Wallpapers, fonts, banners, icons
- [**FAQ & Troubleshooting**](FAQ) — Common questions and solutions

## How Settings Work

Elaina Theme stores all its configuration in the Pengu Loader DataStore. You can change settings through the in-client settings panel:

1. Open the League Client
2. Go to **Settings** (gear icon)
3. Scroll down to the **Elaina Theme** section
4. You'll find tabs for: **Theme Settings**, **Plugins Settings**, **Backup & Restore**, and **About Us**

## Available Plugins

| Plugin | Description |
|--------|-------------|
| [Auto Accept](Plugin-AutoAccept) | Automatically accepts the matchmaking ready check when a game is found, so you don't have to click Accept manually. |
| [Auto Queue](Plugin-AutoQueue) | Automatically re-queues for a new game after the end-of-game screen. Supports configurable delay, ARAM-only mode, and a selectable game mode. Shows a countdown toast notification before starting the queue. |
| [Custom Be Rp](Plugin-CustomBeRp) | Displays custom Blue Essence (BE) and Riot Points (RP) values in the client, replacing the real currency amounts with user-defined numbers. |
| [Custom Status](Plugin-CustomStatus) | Sets a custom chat status message that rotates through multiple messages defined in a text file. Supports both server-side status updates (visible to friends) and local-only display. Messages are separated by `(end status)` in the config file. |
| [Custom Summoner Lv](Plugin-CustomSummonerLv) | Replaces the displayed summoner level on the sidebar and profile page with a custom number. This is a visual-only change and does not affect actual account level. |
| [Dodge Button](Plugin-DodgeButton) | Adds a "Dodge" button to the champion select screen that lets you leave the lobby without closing the entire client. Uses the internal teambuilder-draft API to cleanly exit champion select. |
| [Force Jung Lane](Plugin-ForceJungLane) | Forces summoner spell selection during champion select using keyboard shortcuts. Press Alt+J to set Smite+Flash (jungle) or Alt+L to set Heal+Flash (lane). Note: this plugin may no longer work with current client versions. |
| [Invite All Friends](Plugin-InviteAllFriends) | Adds an "Invite All" button to the lobby that sends invitations to all online friends in a selected friend group. Includes a dropdown to pick which friend group to invite from. |
| [Loot Helper](Plugin-LootHelper) | Enhances the Hextech Loot inventory with quick-action buttons for opening all chests, disenchanting champion shards into Blue Essence, and a refresh button. Also displays shard counts and total disenchant values next to loot categories. |
| [Name Spoofer](Plugin-NameSpoofer) | Replaces your displayed summoner name throughout the client with a custom name. Affects the sidebar, profile, chat, lobby, hover cards, scoreboards, and more. This is a local visual change only — other players still see your real name. |
| [Offline Mode](Plugin-OfflineMode) | Lets you cycle through all chat availability statuses (Online, Mobile, Do Not Disturb, Away, Offline) by clicking the status icon. Persists the selected status even during champion select to prevent the client from auto-changing it. |
| [Practice5vs5](Plugin-Practice5vs5) | Adds a "5v5 Practice" button to the lobby screen that instantly creates a 5v5 Practice Tool custom game on Summoner's Rift with spectators allowed. |
| [Settings](Plugin-Settings) | Manages the Elaina Theme settings panel inside the League Client. Adds custom tabs (Theme Settings, Plugin Settings, Backup & Restore, About Us) to the client settings page and handles configuration persistence through the DataStore. |
| [Skip Honor](Plugin-skipHonor) | Automatically skips the post-game honor voting screen when Auto Queue is enabled. Instantly submits the honor ballot so you go straight back to the lobby without having to manually honor a player. |
| [Theme Preset Settings](Plugin-ThemePresetSettings) | Adds a quick-access theme menu to the League Client navigation bar (based on League Loader settings). Provides shortcuts to reload the client, open asset and config folders, access theme releases on GitHub, and open the full settings panel. |

---

> This wiki is auto-generated from source code documentation. To improve it, add JSDoc comments to the source files and push to the main branch.
