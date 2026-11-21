# Item Spawner Search Box

**Version:** `1.0.4.0`

## Description

**Item Spawner Search Box** adds a search field and result counter to the debug item spawner in *S.T.A.L.K.E.R. Anomaly 1.5.3*. Find items by their display name or section ID across all spawner categories, including modded items supported by the installed spawner.

## Preview

<img width="900" alt="crispy_Item_Spawner_Search_Box" src="https://github.com/user-attachments/assets/3a393a7c-b049-47dc-97b1-5ac2e7627f2d" />

## Features

- Search every category without opening each one individually.
- Filter both the section list and icon grid together.
- Match multiple words in any order; every word must be present in the name or section ID.
- Search automatically after a short 300 ms typing delay, or confirm searches with Enter.
- Keep typing after confirming searches or clearing the field.
- Choose the search mode with a checkbox and remember it between game sessions.
- Align the search label, input, and result-count panel with the Item type, By list, and By icon columns, with subtle translucent backgrounds behind the label and count.
- Keep the existing click-to-spawn behavior, destination setting, and exact-section spawn field.
- Block the Home shortcut during searches so it cannot spawn an entire category of hidden items.

## Requirements

- S.T.A.L.K.E.R. Anomaly **1.5.3**, with its debug item spawner available.
- Debug mode enabled to access the spawner.
- Mod Organizer 2 recommended for installation.

## Installation

1. Install `crispy_Item_Spawner_Search_Box.zip` through MO2, or install this folder with `gamedata` at the mod's root.
2. Enable **crispy_Item_Spawner_Search_Box** and restart the game.

Disable the mod in MO2 to uninstall it. No existing game files need editing.

## Usage

1. Load a save with debug mode enabled.
2. Open **F7 → Item spawner (1)**.
3. Type an item name or section ID into the search field at the top. Try `medkit` or a modded item's section ID.
4. Wait 300 ms for results, or press Enter if **Confirm search with Enter** is checked.
5. Click a result to spawn it using the spawner's existing inventory/cursor destination setting.

Use the **Confirm search with Enter** checkbox at the top left to choose the search mode:

- **Unchecked:** results update automatically after a 300 ms typing pause.
- **Checked:** type your query and press Enter to update results.

Your selection is saved immediately and restored when reopening the spawner or restarting the game. Uncheck it to return to automatic search. Enter also confirms searches immediately in automatic mode; it never switches modes.

Clear the search field to return to the selected category. If you have not selected a category yet, choose one. A search with no matches leaves both result views empty.

| Search behavior | Details |
| --- | --- |
| Fields searched | Item display name and section ID |
| Multiple words | All words must match; order does not matter |
| Letter case | ASCII case is ignored; non-ASCII case folding is not provided |
| Special characters | Matched literally, without patterns or regular expressions |
| Search scope | All categories, respecting the installed spawner's existing filters and blacklist |
| Home shortcut | Disabled while any non-whitespace search text is entered |

## Compatibility

The search row sits above the original spawner panels and supports vanilla and Sota/MAS ultrawide layouts. Other layouts may need the search row repositioned.

Mods replacing the same spawner methods after startup may conflict. Existing spawning permissions and server restrictions continue to apply.

## Troubleshooting

- **No search field:** restart the game and check that this mod is enabled with the correct `gamedata` folder structure.
- **An item is missing:** try its section ID. Items excluded by the installed spawner's filters or blacklist remain excluded.
- **Controls overlap:** adjust the search-row controls in the addon XML for your UI layout.
- **Search only updates after Enter:** uncheck **Confirm search with Enter** to enable automatic search.
- **Results stay empty after clearing:** select a category if none was selected before searching.

## Changelog

### 1.0.4.0

- Replaced triple-Enter mode switching with a checkbox at the top left.
- Remembered the selected search mode between game sessions.
- Set the automatic search delay to 300 ms.

### 1.0.3.1

- Fixed Enter releasing the search field instead of confirming the search and retaining focus.

### 1.0.3.0

- Added triple-Enter switching between automatic and Enter-confirmed searches.
- Improved search-field focus after searching, clearing, and changing modes.
- Kept the mode indicator clear of the search field and result count.

### 1.0.2.0

- Aligned the search row with the three spawner columns and removed overlapping control bounds.
- Added subtle translucent backgrounds behind the search label and result counter.

### 1.0.1.0

- Fixed a crash when opening the item spawner.

### 1.0.0.0

- Added search across categories, synchronized list/grid filtering, result counts, and Home shortcut protection.

---

[Back to main page](../README.md)

made with ❤️ by SavageBulldogOG
