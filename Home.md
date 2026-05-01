# Doom Entryway Wiki

Doom Entryway is a local-first web app for managing and tracking classic DOOM playthroughs. It can track IWADs, PWADs, PK3s, runs, map stats, medals, screenshots, metadata, titlepics, launcher presets, WebDAV sync, and debug logs from a browser interface.

The app runs from a small local Python server. Your main database and settings are stored locally beside the app unless you configure external folders or WebDAV sync.

## Start here

New users should read these pages first:

- [Getting Started](Getting-Started)
- [Setup and Settings](Setup-and-Settings)
- [Library and WAD Entries](Library-and-WAD-Entries)
- [Runs and Map Stats](Runs-and-Map-Stats)

## Main feature guides

- [Metadata and Titlepics](Metadata-and-Titlepics)
- [Saves and Screenshots](Saves-and-Screenshots)
- [Launcher](Launcher)
- [WebDAV Sync](WebDAV-Sync)
- [Log and Debug](Log-and-Debug)
- [Troubleshooting](Troubleshooting)

## Important files

| File | Purpose |
| --- | --- |
| `local_server.py` | Runs the local server and backend helpers. |
| `index.html` | Main web interface. |
| `app.js` | Main frontend app logic. |
| `styles.css` | User interface styling. |
| `doom_tracker_database.json` | Main Doom Entryway database. |
| `settings.json` | Machine-specific settings and local paths. |
| `doom_entryway_debug.log` | Persistent debug and launcher log history. |
| `start-linux.sh` | Linux launcher script. |
| `start-windows.bat` | Windows launcher script. |

Some internal file names still use the older `doom_tracker` name for compatibility with existing data. The user-facing app name is Doom Entryway.
