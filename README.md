# Squircle Icons artwork repository

Light and dark icon artwork for the Squircle Icons Windhawk mod.

## Structure

- `manifest.json`: app-to-artwork mapping and executable aliases.
- `icons/light/`: light-theme artwork.
- `icons/dark/`: dark-theme artwork.

## Supported formats

PNG, ICO, JPG and JPEG. PNG is preferred because it supports transparency.
Manifest paths include the file extension.

## Theme modes

- **Follow Windows**: follow the Windows system light/dark theme.
- **Force Light**: always select the light artwork.
- **Force Dark**: always select the dark artwork.

If the requested variant is missing, use the other available variant as fallback. If neither exists, leave the original app icon unchanged (or apply the normal Squircle treatment).

## Matching notes

Executable names are aliases, not globally unique IDs. The mod should prefer AUMID/package identity when available, then shortcut target/path, executable name and shortcut display name. Verify aliases before adding them; do not match an unrelated app just because it shares an executable filename.

## Adding icons

1. Put artwork in `icons/light/` and/or `icons/dark/`.
2. Use the same app key in both theme folders.
3. Add/update the app entry in `manifest.json`.
4. Add verified executable or shortcut aliases if known.
5. Only redistribute artwork when its licence permits redistribution; retain attribution where required.

## Scope

This repository does not include folder icons or shell objects such as Recycle Bin, This PC, Network, User Folder or Desktop. `file_explorer.png` is the File Explorer application icon, not a folder icon.
