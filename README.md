# Perverts Paradise

A Dalamud plugin for FFXIV that uses [Glamourer](https://github.com/Ottermandias/Glamourer)'s IPC to apply "The Emperor's New Robe" and "The Emperor's New Breeches" to nearby female player characters.

This is a **local visual override only** — it changes what appears on your own screen and does not affect what other players see or their actual game state. Requires [Penumbra](https://github.com/xivdev/Penumbra) and [Glamourer](https://github.com/Ottermandias/Glamourer) to both be installed and running.

## Installation

1. In-game, open Dalamud settings with `/xlsettings`
2. Go to the **Experimental** tab
3. Scroll down to **Custom Plugin Repositories**
4. Paste this URL into the input box and click the **+** button to add it:
   ```
   https://raw.githubusercontent.com/Jayrotto/Perverts-Paradise/refs/heads/main/repo.json
   ```
5. Click **Save**
6. Open the plugin installer with `/xlplugins`, search for **Perverts Paradise**, and install it

## Usage

- `/encon` — toggles the plugin on/off. A confirmation message prints to chat when toggled.
- While enabled, the plugin rescans nearby player characters roughly every 6 seconds and applies the outfit to any female character it finds (excluding Lalafell).
- The outfit keeps reasserting itself on every scan, so it will override any Glamourer changes the target makes in the meantime.

## Requirements

- [Penumbra](https://github.com/xivdev/Penumbra)
- [Glamourer](https://github.com/Ottermandias/Glamourer)

## Notes

- This only affects your own client's rendering of other players — it is not visible to anyone else and does not modify their actual data.
- Item lookups are done by name at runtime rather than hardcoded IDs, so this should keep working across patches as long as the item names don't change.
