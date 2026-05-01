# Runs and Map Stats

Doom Entryway tracks playthrough progress through WAD entries, runs, and per-map stats.

## Runs

A WAD can have multiple runs. This is useful when you want to track different playthroughs separately, such as:

- UV run.
- HMP run.
- Modded run.
- Pistol-start run.
- Continuous run.
- Replay run.

The app keeps the current selected run separate from the WAD entry itself.

## Map stats

Each map can track:

- Map code.
- Map display name.
- Author.
- Kills found.
- Total kills.
- Items found.
- Total items.
- Secrets found.
- Total secrets.
- Completion percentages.
- Level time.
- Difficulty.
- Notes.
- Medal status.

## Medal statuses

Map medals can be used as a simple progress quality marker:

- Gold
- Silver
- Bronze
- No medal
- Unplayed

The exact meaning is up to your own tracking style.

## Manual map entry

When editing a map manually, you can enter either raw counts or percentages.

For example, if a map has 100 monsters and you enter `95%` kills, Doom Entryway can calculate the raw value as 95 kills found.

This is useful when a source port or screenshot only shows percentages.

## Importing save data

Doom Entryway can import `.zds` saves and read `globals.json` where available.

Typical flow:

1. Open a WAD entry.
2. Select or create the run you want to update.
3. Import a `.zds` save manually, or use refresh if a save folder is configured.
4. Review the updated map stats.

## Refresh latest save

For WADs with a configured save folder, **Refresh Latest .zds** attempts to find and import the newest relevant save.

This is useful after finishing a map or saving at the end of a session.

## Refresh All

**Refresh All** checks every eligible WAD and updates data from configured folders.

The output is designed to focus on actual changes rather than flooding the results with every skipped or unchanged file.
