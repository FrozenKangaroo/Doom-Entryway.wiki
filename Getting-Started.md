# Getting Started

This page explains how to start Doom Entryway and do the first basic setup.

## Requirements

Doom Entryway is designed to run locally. You need:

- Python 3 installed.
- A modern web browser.
- Your DOOM IWADs, PWADs, PK3s, saves, screenshots, and metadata files stored somewhere on your PC or NAS.

The app is local-first. It is not a hosted web service and does not require an online account.

## Start on Linux

Make the launcher executable once:

```bash
chmod +x start-linux.sh
```

Then start the app:

```bash
./start-linux.sh
```

On KDE and many other Linux desktops, you can also double-click the `.sh` file from the file manager after it has been marked as executable.

## Start on Windows

Double-click:

```bat
start-windows.bat
```

Or run it from Command Prompt:

```bat
start-windows.bat
```

## Open the app

After the server starts, open the local address shown by the app. Usually this is:

```text
http://localhost:8000
```

If you run the app without a visible terminal window, use the **Log / Debug** sidebar page to view recent server and launcher output.

## First setup checklist

1. Open **Settings** from the sidebar.
2. Fill in the folders you want Doom Entryway to use.
3. Save settings.
4. Optionally use **Scan IWADs** if you have an IWAD folder configured.
5. Click **New WAD** to add custom WADs or PK3s.
6. Open a WAD entry and create or edit a run.
7. Import or refresh `.zds` saves to populate map stats.

## Main sidebar pages

| Page | What it is for |
| --- | --- |
| Home | Dashboard, recent activity, medals, and quick actions. |
| Library | Main WAD/PK3 library with folders, filters, progress, and cards. |
| Overall Stats | Cross-library progress and stats summary. |
| Settings | Local paths, launch paths, WebDAV, sync categories, and cleanup options. |
| Log / Debug | Recent server, sync, refresh, launch, and DOOM output logs. |
| About | Version and built-in feature summary. |
