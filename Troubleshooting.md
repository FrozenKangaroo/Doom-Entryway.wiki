# Troubleshooting

This page covers common problems and where to look first.

## The app does not open

Try:

1. Confirm Python 3 is installed.
2. Start the app from a terminal once so you can see errors.
3. Open `http://localhost:8000` manually.
4. Check whether another app is already using the same port.
5. Check **Log / Debug** if the server starts but the browser page does not behave correctly.

## New WAD metadata does not auto-fill

Check:

- The WAD or PK3 file exists.
- The file is not corrupted.
- The WAD contains supported metadata such as `UMAPINFO`, `MAPINFO`, `ZMAPINFO`, `DEHACKED`, or `BEX`.
- The companion TXT file is in the configured metadata folder.
- The companion TXT filename matches the WAD filename.

Some WADs do not include enough machine-readable metadata, so manual editing may still be needed.

## Companion TXT does not show

Check:

1. **Settings > Main Settings > Default metadata TXT folder** is set.
2. The `.txt` file exists in that folder.
3. The filename matches the WAD or expected companion name.
4. The WAD entry has the correct associated WAD/PK3 path.

## Titlepic does not show

Check:

- **Default Titlepics folder** is configured.
- The titlepic PNG file exists.
- The WAD entry points to the correct titlepic file.
- If extracting from a WAD, confirm the WAD actually contains a titlepic lump.

## Saves are not detected

Check:

- **Default root save folder** is configured.
- The WAD entry has the correct save folder.
- The source port is actually writing `.zds` saves there.
- Auto-detect found the right subfolder.
- The save is newer than the previously imported save.

Use **Log / Debug** after refreshing to see what path was checked.

## Refresh Latest works differently from Refresh All

**Refresh Latest .zds** targets the selected WAD and its configured save folder.

**Refresh All** scans all eligible WADs and shows a results report of meaningful changes.

If one works but the other does not, compare the WAD's configured save folder, refresh exclusion state, and current run selection.

## Launching DOOM fails

Check:

1. Source port executable path.
2. IWAD path.
3. PWAD/PK3 path.
4. Global mods folder and selected files.
5. Additional files folder and selected files.
6. File names with spaces or unusual characters.
7. **Log / Debug** for the exact command and source port output.

## WebDAV keeps redownloading files I deleted

Use the app's own delete/cleanup tools where possible so Doom Entryway can record delete tombstones.

If files were deleted manually outside the app, you may need to use Force Upload or remote cleanup carefully so the remote side matches local state.

## WebDAV shows too many unchanged files

Try enabling hash checking before overwrite in WebDAV Sync settings.

This is slower but helps when a WebDAV server reports timestamps in a way that makes unchanged files look different.

## Database looks wrong after testing

Restore from a backup if needed.

Good files to keep backed up:

```text
doom_tracker_database.json
settings.json
```

The database is the important one. `settings.json` mostly contains local paths and credentials.
