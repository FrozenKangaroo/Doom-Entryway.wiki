# Metadata and Titlepics

Doom Entryway can extract or import WAD metadata and artwork to make the library easier to browse.

## Supported metadata sources

The app can detect metadata from several common Doom formats:

- `UMAPINFO`
- `MAPINFO`
- `ZMAPINFO`
- `DEHACKED`
- `BEX`
- Companion idgames-style `.txt` files

Metadata detection can help fill:

- WAD title.
- Author.
- IWAD.
- Total maps.
- WAD type.
- Map codes.
- Map names.
- Per-map authors, where available.

## Auto-fill metadata when adding a WAD

1. Click **New WAD**.
2. Click **Choose PWAD/PK3 + Auto-Fill Metadata**.
3. Select the WAD or PK3 file.
4. Review the detected fields.
5. Save the entry.

Auto-filled metadata should be treated as a starting point. Review it before saving, especially for unusual WADs or custom MAPINFO formats.

## Companion TXT files

If you configure a **Default metadata TXT folder**, Doom Entryway can look for companion TXT files.

Example:

```text
D2IRO.wad -> D2IRO.txt
```

When a TXT file is found, the library can show a quick preview button.

## IWAD scanning

If you configure a **Default IWAD folder**, click **Scan IWADs** from the top bar.

Doom Entryway can detect supported IWADs and fill known map names, authors, and titlepics where possible.

For DOOM, it can distinguish original DOOM from Ultimate DOOM by checking whether Episode 4 maps exist.

## Titlepics

Titlepics are stored as external PNG files instead of being embedded inside the JSON database.

Default location is controlled by:

```text
Settings > Main Settings > Default Titlepics folder
```

The app can:

- Extract DOOM titlepic lumps.
- Convert titlepics to PNG.
- Store titlepics as external PNG files.
- Display titlepics on library cards and detail pages.
- Open larger titlepic previews when clicked.

## Why external titlepic files are used

External PNG files keep `doom_tracker_database.json` smaller and easier to sync or back up.

Older embedded base64 titlepics can be migrated into PNG files when a Titlepics folder is configured.
