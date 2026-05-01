# Saves and Screenshots

Doom Entryway can read save data and manage screenshot galleries for each WAD.

## Saves

The app works with `.zds` save files and reads `globals.json` from save archives where available.

Save data can update:

- Current map.
- Kills.
- Items.
- Secrets.
- Level time.
- Difficulty.
- Death tracking, where available.

## Configure save folders

In **Settings > Main Settings**, set:

```text
Default root save folder
```

Each WAD can also have its own save folder.

## Auto-detect save folder

Doom Entryway can search the configured root save folder and fuzzy-match a subfolder based on the WAD name.

This helps when source ports create separate save folders per WAD or mod.

## Refresh latest save

Use **Refresh Latest .zds** on a WAD entry to import the newest save from that WAD's configured save folder.

## Refresh All saves

Use **Refresh All** from the top bar to scan eligible WADs in bulk.

The results should focus on real changes and avoid noisy listings of unchanged files.

## Screenshots

Doom Entryway supports screenshot galleries per WAD.

Configure the top-level folder in:

```text
Settings > Main Settings > Default Screenshot folder
```

Then each WAD can use a manually configured or auto-detected screenshot folder.

## Screenshot gallery features

The WAD detail page can show:

- Screenshot thumbnails.
- Full-size preview when clicking a thumbnail.
- Permanent screenshot deletion.
- Screenshot refresh per WAD.
- Screenshot refresh through **Refresh All**.

## Suggested folder layout

A clean layout is easier to maintain:

```text
Doom/
  IWADs/
  PWADs/
  Saves/
  Screenshots/
  Titlepics/
  Metadata/
  Mods/
```

This also makes WebDAV sync categories easier to reason about.
