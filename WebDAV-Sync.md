# WebDAV Sync

Doom Entryway supports WebDAV sync for keeping your database and selected folders available across machines.

## Before using sync

Make a backup of your main database first:

```text
doom_tracker_database.json
```

WebDAV sync can move, upload, download, and delete files depending on your settings and actions.

## Configure WebDAV

Open **Settings > WebDAV Sync** and fill in:

| Setting | Meaning |
| --- | --- |
| WebDAV URL | Base WebDAV server or folder URL. |
| Remote sync folder/path | Optional subfolder under the server URL. |
| Username | WebDAV username. |
| Password / app password | WebDAV password or app password. |
| Verify HTTPS certificates | Keep enabled unless testing a self-signed local server. |

For NAS services, a dedicated WebDAV user or app password is safer than using your main account password.

## Test connection

Use the WebDAV test button in Settings before running a full sync.

If the test fails, check:

- URL.
- Username.
- Password.
- Remote folder path.
- HTTPS certificate setting.
- NAS firewall or reverse proxy rules.

## What can sync

You can choose sync categories:

- Saves.
- PWADs / PK3s.
- IWADs.
- Metadata TXT.
- Titlepics.
- Screenshots.
- Mods folder.
- Additional files.
- Database.

Only enable categories you actually want copied between machines.

## Normal sync

Use **Sync** from the top bar or Settings.

Normal sync compares local and remote files using size/time checks and database hash checks. It is designed to avoid unnecessary uploads and downloads.

## Force Upload

Use Force Upload when the local machine should overwrite the remote version.

This is useful after cleaning up or reorganising the local library and wanting the WebDAV side to match.

## Purge remote data

Use remote purge only when you intentionally want to reset the configured WebDAV remote folder.

Read confirmations carefully. This is destructive for the configured remote sync area.

## Delete tracking

Doom Entryway tracks some deletions made through the web interface so WebDAV sync can delete those files remotely instead of downloading them again.

This helps prevent removed local files from coming back during sync.

## Hash checking

The optional hash check before overwrite is slower but more accurate.

Use it when WebDAV timestamps make unchanged files look newer or when you see repeated false-positive sync changes.

## Sync safety tips

- Start with database sync only if you are testing.
- Add saves, screenshots, titlepics, and metadata after basic sync is working.
- Be careful syncing IWADs if you do not need them copied.
- Keep regular backups of the database.
- Avoid editing the same database on two machines at the exact same time.
