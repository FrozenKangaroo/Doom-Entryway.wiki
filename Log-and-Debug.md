# Log and Debug

The **Log / Debug** sidebar page shows recent terminal-style history inside the app.

This is useful when Doom Entryway is started without a visible terminal window.

## What it shows

The Log / Debug page can show:

- Local server startup and backend activity.
- HTTP requests.
- Refresh activity.
- Sync activity.
- Launcher activity.
- Captured DOOM/source port output where possible.
- Errors and warnings.

## Open the page

Click:

```text
Sidebar > Log / Debug
```

## Refresh logs

Click **Refresh** to load the latest log lines.

## Clear logs

Click **Clear** to clear the current log history.

Use this before testing a specific action if you want a cleaner log view.

## Persistent log file

The persistent log file is:

```text
doom_entryway_debug.log
```

It is stored beside:

```text
local_server.py
```

## When to check logs

Check logs when:

- The app does not launch DOOM correctly.
- A refresh does not detect new saves.
- WebDAV sync behaves unexpectedly.
- Metadata extraction fails.
- A file path appears wrong.
- You are running with no visible terminal window.

## Good debugging flow

1. Open **Log / Debug**.
2. Click **Clear**.
3. Perform the action you want to test.
4. Return to **Log / Debug**.
5. Click **Refresh**.
6. Read the newest lines from the bottom.

This gives you a mini terminal history without needing the real terminal window open.
