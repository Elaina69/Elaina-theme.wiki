# Auto Queue

Automatically re-queues for a new game after the end-of-game screen. Supports configurable delay, ARAM-only mode, and a selectable game mode. Shows a countdown toast notification before starting the queue.

## How to Use

1. Open League Client settings
2. Navigate to **Elaina Theme** → **Plugin Settings**
3. Enable **Auto Find Queue** to activate automatic re-queuing
4. Set the **Create Delay** (in ms) to control how long to wait before re-queuing
5. Optionally enable **ARAM Only** mode to always queue for ARAM

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `Auto-Find-Queue` | `false` | Automatically search for a new game queue. |
| `Create-Delay` | `15000` | Delay before creating a new lobby in auto-queue (milliseconds). |
| `Find-Delay` | `10000` | Delay before searching for a match in auto-queue (milliseconds). |
| `Gamemode` | `450` | Game mode queue ID for auto-queue (e.g., 450 = ARAM). |
| `aram-only` | `false` | Restrict auto-queue to ARAM mode only. |

## Credits

- **Author**: Elaina Da Catto

---

> Source: [`autoQueue.ts`](../blob/main/src/src/plugins/autoQueue.ts)
