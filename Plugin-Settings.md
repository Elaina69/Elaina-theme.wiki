# Settings

Manages the Elaina Theme settings panel inside the League Client. Adds custom tabs (Theme Settings, Plugin Settings, Backup & Restore, About Us) to the client settings page and handles configuration persistence through the DataStore.

## How to Use

1. Open the League Client settings
2. Navigate to **Elaina Theme** → **Plugin Settings**
3. Enable or configure **Settings**

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `Active-dev-button` | `0` | Click counter for developer mode activation (internal). |
| `Dev-button` | `false` | Whether the developer mode button is visible. |
| `backup-datastore` | `false` | Enable automatic cloud backup of your settings when closing the client. |
| `last-backup-time` | `""` | Timestamp of the last successful backup. |

## Credits

- **Author**: Elaina Da Catto

---

> Source: [`settings.ts`](../blob/main/src/src/plugins/settings.ts)
