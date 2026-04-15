# Plugins

Elaina Theme comes with several plugins that extend the League Client functionality.

## How to Enable Plugins

1. Open the League Client settings
2. Navigate to **Elaina Theme** → **Plugin Settings**
3. Toggle the plugins you want to enable

## Plugin List

### [Auto Accept](Plugin-AutoAccept)

Automatically accepts the matchmaking ready check when a game is found, so you don't have to click Accept manually.

- **Author**: Lyfhael
- **Settings**: `auto_accept`, `auto_accept_button`

---

### [Auto Queue](Plugin-AutoQueue)

Automatically re-queues for a new game after the end-of-game screen. Supports configurable delay, ARAM-only mode, and a selectable game mode. Shows a countdown toast notification before starting the queue.

- **Author**: Elaina Da Catto
- **Settings**: `Auto-Find-Queue`, `Create-Delay`, `Find-Delay`, `Gamemode`, `aram-only`

---

### [Custom Be Rp](Plugin-CustomBeRp)

Displays custom Blue Essence (BE) and Riot Points (RP) values in the client, replacing the real currency amounts with user-defined numbers.

- **Author**: Elaina Da Catto
- **Settings**: `BE`, `RP-data`

---

### [Custom Status](Plugin-CustomStatus)

Sets a custom chat status message that rotates through multiple messages defined in a text file. Supports both server-side status updates (visible to friends) and local-only display. Messages are separated by `(end status)` in the config file.

- **Author**: Elaina Da Catto
- **Settings**: `Custom-Status-Local`, `status-delay`

---

### [Custom Summoner Lv](Plugin-CustomSummonerLv)

Replaces the displayed summoner level on the sidebar and profile page with a custom number. This is a visual-only change and does not affect actual account level.

- **Author**: Elaina Da Catto
- **Settings**: `custom-summoner-lv-number`

---

### [Dodge Button](Plugin-DodgeButton)

Adds a "Dodge" button to the champion select screen that lets you leave the lobby without closing the entire client. Uses the internal teambuilder-draft API to cleanly exit champion select.

- **Author**: Elaina Da Catto
- **Settings**: `dodge-button`

---

### [Force Jung Lane](Plugin-ForceJungLane)

Forces summoner spell selection during champion select using keyboard shortcuts. Press Alt+J to set Smite+Flash (jungle) or Alt+L to set Heal+Flash (lane). Note: this plugin may no longer work with current client versions.

- **Author**: Elaina Da Catto

---

### [Invite All Friends](Plugin-InviteAllFriends)

Adds an "Invite All" button to the lobby that sends invitations to all online friends in a selected friend group. Includes a dropdown to pick which friend group to invite from.

- **Author**: Elaina Da Catto

---

### [Loot Helper](Plugin-LootHelper)

Enhances the Hextech Loot inventory with quick-action buttons for opening all chests, disenchanting champion shards into Blue Essence, and a refresh button. Also displays shard counts and total disenchant values next to loot categories.

- **Author**: Elaina Da Catto

---

### [Name Spoofer](Plugin-NameSpoofer)

Replaces your displayed summoner name throughout the client with a custom name. Affects the sidebar, profile, chat, lobby, hover cards, scoreboards, and more. This is a local visual change only — other players still see your real name.

- **Author**: Elaina Da Catto
- **Settings**: `Name-Spoofer`, `Spoof-name`

---

### [Offline Mode](Plugin-OfflineMode)

Lets you cycle through all chat availability statuses (Online, Mobile, Do Not Disturb, Away, Offline) by clicking the status icon. Persists the selected status even during champion select to prevent the client from auto-changing it.

- **Author**: Elaina Da Catto

---

### [Practice5vs5](Plugin-Practice5vs5)

Adds a "5v5 Practice" button to the lobby screen that instantly creates a 5v5 Practice Tool custom game on Summoner's Rift with spectators allowed.

- **Author**: Elaina Da Catto

---

### [Settings](Plugin-Settings)

Manages the Elaina Theme settings panel inside the League Client. Adds custom tabs (Theme Settings, Plugin Settings, Backup & Restore, About Us) to the client settings page and handles configuration persistence through the DataStore.

- **Author**: Elaina Da Catto
- **Settings**: `Active-dev-button`, `Dev-button`, `backup-datastore`, `last-backup-time`

---

### [Skip Honor](Plugin-skipHonor)

Automatically skips the post-game honor voting screen when Auto Queue is enabled. Instantly submits the honor ballot so you go straight back to the lobby without having to manually honor a player.

- **Author**: Elaina Da Catto
- **Settings**: `Auto-Find-Queue`

---

### [Theme Preset Settings](Plugin-ThemePresetSettings)

Adds a quick-access theme menu to the League Client navigation bar (based on League Loader settings). Provides shortcuts to reload the client, open asset and config folders, access theme releases on GitHub, and open the full settings panel.

- **Author**: Nomi
- **Settings**: `Old-League-Loader-Settings`

---

