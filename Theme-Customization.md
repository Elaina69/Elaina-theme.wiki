# Theme Customization

## Wallpapers

Elaina Theme supports custom wallpapers on the League Client home screen. Supported formats:
- **Video**: `.mp4`, `.webm`, `.mkv`, `.mov`, `.avi`, `.wmv`, `.3gp`, `.m4v`
- **Image**: `.png`, `.jpg`, `.jpeg`, `.gif`, `.bmp`, `.webp`, `.ico`

### Adding Wallpapers
1. Go to **Settings** → **Elaina Theme** → **Theme Settings**
2. Use the wallpaper management section to add wallpaper filenames
3. Place the actual wallpaper files in the theme's `assets/backgrounds/wallpapers/` folder

### Wallpaper Slideshow
- **Setting**: `wallpaper-slideshow` (default: `false`)
- **Slide interval**: `wallpaper-change-slide-time` (default: `10000` ms)

## Audio

Custom background audio for the client.
- **Supported formats**: `.mp3`, `.flac`, `.ogg`, `.wav`, `.aac`
- **Volume**: `audio-volume` (default: `0.15`)
- **Loop**: `audio-loop` (default: `false`)
- **Mute in-game**: `turnoff-audio-ingame` (default: `true`)
- **Disable entirely**: `Disable-Theme-Audio` (default: `false`)

## Fonts

Custom fonts for the League Client interface.
- **Supported formats**: `.ttf`, `.otf`, `.woff`, `.woff2`
- **Enable**: `Custom-Font` (default: `true`)
- **Current font**: `CurrentFont` (default: `"elaina-herculanum_roman.ttf"`)

### Default Font List
- `aegirseaborn.ttf`
- `elaina-herculanum_roman.ttf`
- `minecraftregular-bmg3.otf`
- `roboto-medium.ttf`

## Banners

Custom regalia banners for your profile.
- **Enable**: `Custom-Regalia-Banner` (default: `true`)
- **Current banner**: `CurrentBanner` (default: `"faker_2.png"`)

### Default Banner List
- `1_winter-noble_2023.png`
- `2_winter-royal_2023.png`
- `3_winter-aurora_2023.png`
- `bee2023.png`
- `challenger.png`
- `lny2023.png`
- `soul-fighters_2023.png`
- `faker_1.png`
- `faker_2.png`
- `arcane_fractured-jinx.png`
- `noxus.png`

## Custom Icons & UI Elements

| Feature | Setting | Default |
|---------|---------|---------|
| Custom Avatar | `Custom-Avatar` | `true` |
| Custom Icon | `Custom-Icon` | `true` |
| Custom Loading Icon | `Custom-Loading-Icon` | `true` |
| Custom Border | `Custom-Border` | `true` |
| Custom RP Icon | `Custom-RP-Icon` | `true` |
| Custom BE Icon | `Custom-BE-Icon` | `true` |
| Custom Rank Icon | `Custom-Rank-Icon` | `true` |
| Custom Emblem | `Custom-Emblem` | `true` |
| Custom Clash Banner | `Custom-Clash-banner` | `true` |
| Custom Gamemode Icon | `Custom-Gamemode-Icon` | `true` |
| Custom Trophy | `Custom-Trophy` | `true` |
| Custom Ticker | `Custom-Ticker` | `true` |
| Custom Cursor | `Custom-Cursor` | `false` |
| Rune Backgrounds | `Runes-BG` | `true` |

## UI Tweaks

| Feature | Setting | Default |
|---------|---------|---------|
| Sidebar Transparent | `sidebar-transparent` | `false` |
| Lobby Transparent Filter | `lobby-transparent-filter` | `true` |
| Settings Dialogs Transparent | `settings-dialogs-transparent` | `false` |
| Hide Profile Background | `hide-profile-background` | `true` |
| Hide Champion Splash Art | `hide-champions-splash-art` | `false` |
| Hide Vertical Lines | `hide-vertical-lines` | `true` |
| Custom Nickname Color | `change-nickname-color` | `true` |
| Nickname Color | `nickname-color` | `"#f2c1d0"` |

---

> Place custom assets in the `assets/` folder within the theme's plugin directory.
