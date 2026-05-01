# Launcher

Doom Entryway can launch DOOM directly from WAD entries.

## Basic launcher setup

1. Open **Settings**.
2. Configure your source port executable path.
3. Configure your default IWAD folder or IWAD path.
4. Configure optional global mods and additional files folders.
5. Save settings.
6. Open a WAD card and click **Play**.

## Launch dialog

The launch dialog is used to review and start a configured launch.

Depending on your WAD entry and settings, the launch command may include:

- Source port executable.
- IWAD.
- PWAD or PK3.
- Global mods.
- Additional files.
- Per-WAD launch settings.

## Global mods

Global mods are files you commonly use across many WADs.

Examples could include:

- Visual mods.
- Sound mods.
- Ambience packs.
- Quality-of-life mods.

Set the global mods folder in Settings, then select the files you want to include for launching.

## Additional files

Additional files are usually WAD-specific extras.

Examples:

- Compatibility patches.
- Music packs.
- Resource packs.
- Optional add-ons.

The additional files folder can be configured globally, while WAD entries can use their own associated files.

## Captured launcher output

When possible, Doom Entryway captures launcher and DOOM output into the **Log / Debug** page.

This is especially useful if you run the app without a visible terminal window.

For details, see [Log and Debug](Log-and-Debug).

## Troubleshooting launches

If a launch fails:

1. Open **Log / Debug**.
2. Click **Refresh**.
3. Check the launch command and any source port output.
4. Confirm that paths in Settings are correct.
5. Confirm that IWAD, PWAD, PK3, mod, and additional file paths still exist.
6. Try launching the same command manually from a terminal if needed.
