# 2. Installation Instructions

Use the instructions that match your Pengu Loader version. The theme supports both older DataStore-only Pengu builds and Pengu Loader 1.2.0+ builds with PluginFS.

## Requirements

- League Client installed and able to launch normally.
- Pengu Loader installed.
- An Elaina Theme release zip or a local build output from this repository.
- A writable Pengu Loader plugins folder.

## Main Installation Guide

**Do exactly the guide if you don't know what you gonna do**

***

1. Active Pengu Loader

<img alt="Active Pengu Loader" src="https://user-images.githubusercontent.com/94338907/232275600-d2917ec3-62a8-4f16-8411-6750ccf2c43b.png" />

2. Download theme [here](https://github.com/Elaina69/Elaina-theme/releases)

<img alt="Download theme release" src="https://github.com/user-attachments/assets/4a642bb8-28e7-49fb-bbdb-c3d848ed2c80" />

3. Extract theme (Choose "Extract to...")

<img alt="Extract theme" src="https://github.com/user-attachments/assets/fffaff79-0a7e-481a-8874-54845ff8fcec" />

4. Open Plugin folder

<img alt="Open Plugin folder from Pengu Loader" src="https://github.com/Elaina69/Elaina-V4/assets/94338907/b357078e-f868-4c23-a5fa-2c85d25d51a2" />

<img alt="Pengu Loader plugins folder" src="https://github.com/Elaina69/Elaina-V4/assets/94338907/19214594-91de-4f10-a33f-d88fc0175731" />

5. Copy extracted folder to Pengu Loader `plugins` folder

<img alt="Copy Elaina Theme folder to plugins folder" src="https://github.com/Elaina69/Elaina-V2/assets/94338907/08caceba-e092-4808-a2af-3a05b3b36e71" />

6. Done

### Expected folder structure

So...It must be like this

```text
.
├── plugins/                                # Pengu plugins folder
│   └── Elaina-theme/                       # Ur theme here
│       ├── assets/
│       ├── config/
│       ├── locales/
│       └── index.js
├── ...

└──
```


## Folder layout

- The theme folder should be placed inside the Pengu Loader plugins directory.
- The folder must contain the built `index.js`, `assets`, `config`, `locales`, and related theme files.
- Do not move files out of the theme folder after installation; relative asset paths depend on that layout.

## After installation

1. Open League Client Settings.
2. Scroll to Elaina Theme.
3. Review Theme Settings, Plugins Settings, and Backup & Restore.
4. Reload or restart the client when the UI asks for it.

---

