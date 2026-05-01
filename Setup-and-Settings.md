# Setup and Settings

Settings are split into two main sections: **Main Settings** and **WebDAV Sync**.

Settings are stored in:

```text
settings.json
```

This is separate from the main database so each PC can keep its own local paths and credentials.

## Main Settings

Open **Settings > Main Settings** to configure default folders.

| Setting | Used for |
| --- | --- |
| Default root save folder | Top-level folder used by save auto-detection and refresh tools. |
| Default PWAD path | Default folder for custom `.wad` and `.pk3` files. |
| Default metadata TXT folder | Folder used to find companion idgames-style `.txt` files. |
| Default Titlepics folder | Shared folder where titlepic PNG files are stored. |
| Default Screenshot folder | Top-level screenshot folder used for per-WAD screenshot auto-detection. |
| Default IWAD folder | Folder scanned by **Scan IWADs**. |
| Default IWAD path/name for manual entries | Default IWAD path or name used for manual entries and launching. |
| Global mods folder | Folder used for global mod selections in launcher presets. |
| Additional files folder | Folder used for per-WAD additional files. |

## Launch Settings

The Launch Settings section stores paths and defaults used when launching DOOM from inside Doom Entryway.

Typical use:

1. Set the source port executable path.
2. Set your default IWAD path or IWAD folder.
3. Set optional global mods and additional files folders.
4. Open a WAD card and use **Play**.

For more details, see [Launcher](Launcher).

## Local file management

Doom Entryway can track associated files for WAD entries. Depending on your settings and actions, it can work with:

- WAD/PK3 files.
- Companion TXT metadata files.
- Titlepic PNG files.
- Save folders.
- Screenshot folders.
- Additional files folders.

When deleting a WAD card, read the confirmation carefully. If file deletion options are enabled, deletion may permanently remove associated local files.

## Refresh behaviour

**Refresh All** checks eligible WAD entries and updates saves, screenshots, and related tracked data where configured.

The current app is designed to show meaningful changes instead of listing every unchanged file. Optional missing files, such as companion TXT files that were never present, should not produce noisy error-style output.

## Settings tips

- Use stable folder paths where possible.
- Keep IWADs, PWADs, metadata, titlepics, saves, screenshots, and mods in separate folders if you want cleaner sync and cleanup behaviour.
- Keep backups of `doom_tracker_database.json` before major reorganisations.
- Avoid putting WebDAV credentials in synced folders. Doom Entryway stores them in local `settings.json` instead of the main database.
