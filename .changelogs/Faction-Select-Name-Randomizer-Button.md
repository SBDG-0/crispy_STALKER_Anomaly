# Faction Select Name Randomizer Button — development notes

## 2026-11-28 — 1.1.0.0

- Minor bump for the combined three-layout FOMOD package; synchronized live version labels and all option metadata. Earlier work retained 1.0.0.0; historical entries/backups are preserved rather than inventing retroactive releases.
- Future changes require a minor or patch bump under the repository instructions.

## 2026-11-28 — unified FOMOD documentation (1.0.0.0)

- Consolidated the Anomaly, Enhanced GUI and SVUI player READMEs and changelogs into the package-root README.
- Consolidated folder-local technical histories here, as explicitly requested for this package’s top folder; no repository-root development log or catalogue was changed.
- The three option script files, installer XML, images and metadata are unchanged.
- All FOMOD source folders and image paths resolve. Each option supplies the same script destination, so only one option must be installed.
- The installer currently uses SelectAtMostOne, allowing no choice; the README instructs players to choose one. Installer behavior was not changed in this documentation task.
- Historical packaging limitation: the first documentation consolidation preceded FOMOD packager support. This limitation is resolved by the release-packaging update below. FOMOD metadata remains owned by the installer.
- Latest Enhanced GUI and SVUI placement adjustments await final in-game confirmation. Anomaly/ordinary SOTA were previously confirmed working.

## Preserved crispy_Faction_Select_Name_Randomizer_Button_Enhanced_GUI history

# Enhanced GUI name randomizer development notes

## 2026-11-28 — horizontal alignment revision (1.0.0.0)

Shifted the button right beneath the name field, with a small inset from the field’s right edge to match the supplied mockup; size and vertical position are unchanged. No existing UI controls are modified; in-game verification remains pending.

## 2026-11-28 — placement revision (1.0.0.0)

Moved the button below input_name, aligned to its left edge, with a 2-unit gap. Height is capped at field height + 7 (24 units in the installed layouts) to remain above the divider at y=217. Native texture, text size, and color states are retained. No Enhanced GUI elements are changed.

User screenshots showed the first placement needing refinement. In-game verification of this revised placement is pending. Earlier sections below describe the superseded attempt.

Reference checks for this revision:
- ui_mm_faction_select.xml: button x=657, y=191, width=80, height=24
- ui_mm_faction_select_16.xml: button x=657, y=191, width=80, height=24

Button XML parses; original name-generation/click-hook suffix unchanged. Lua compilation remains unavailable; visual testing is required.

## 2026-11-28 — 1.0.0.0

- Standalone replacement of the copied base script; random-name generation and control/click hooks remain unchanged.
- Only this compatibility folder is edited. Root catalogue and `.changelogs/` are outside the user-authorized scope, so development notes are kept here for this task.
- No UI XML or texture files are shipped; button resources are supplied by the required UI mod.
- In-game verification remains pending; reference geometry checks are recorded below after validation.
- Source layouts: installed MO2 Enhanced Graphical User Interface files.
- Reference: `Enhanced Graphical User Interface/gamedata/configs/ui/ui_mm_faction_select.xml` and `_16.xml`.
- Anchor: left of `cap_money`, with a gap of 10% of the main Randomize width. Texture `ui_button_ordinary` and color states match that button; `_d/_e/_h/_t` resources verified in `textures_descr/ui_common.xml`. No existing XML attributes are changed.

## Layout validation

- `ui_mm_faction_select.xml`: button (432, 165.5), 80 × 30; no overlap with neighboring labels, inputs, buttons, dropdowns or item containers.
- `ui_mm_faction_select_16.xml`: button (432, 165.5), 80 × 30; no overlap with neighboring labels, inputs, buttons, dropdowns or item containers.

- Name-generation and callback-hook suffix is byte-for-byte unchanged after newline normalization.
- Inserted button XML parses successfully; no existing controls are resized or moved.
- Lua 5.1 compiler unavailable; syntax compilation and prototype local-count checks could not run. In-game testing remains required.
- Enhanced GUI description viewport retains its original broad bounds, including the pre-existing money/name row; long description behavior remains owned by that UI.



## Preserved crispy_Faction_Select_Name_Randomizer_Button_SVUI history

# SOTA / SVUI name randomizer development notes

## 2026-11-28 — horizontal alignment revision (1.0.0.0)

Shifted the full-width button left to start just after the spawn dropdown, approximately at the user’s red mark; size and vertical position are unchanged. No existing UI controls are modified; in-game verification remains pending.

## 2026-11-28 — placement revision (1.0.0.0)

Moved the button into the empty strip below the relation bullets and widened it to the main Randomize button width. Its right edge stops before the description column; vertical alignment follows the spawn dropdown. Existing controls remain untouched.

User screenshots showed the first placement needing refinement. In-game verification of this revised placement is pending. Earlier sections below describe the superseded attempt.

Reference checks for this revision:
- ui_mm_faction_select.xml: button x=351.24, y=219, width=144, height=24
- ui_mm_faction_select_16.xml: button x=263.43, y=219, width=108, height=24
- ui_mm_faction_select_21.xml: button x=197.572, y=219, width=81, height=24

Button XML parses; original name-generation/click-hook suffix unchanged. Lua compilation remains unavailable; visual testing is required.

## 2026-11-28 — 1.0.0.0

- Standalone replacement of the copied base script; random-name generation and control/click hooks remain unchanged.
- Only this compatibility folder is edited. Root catalogue and `.changelogs/` are outside the user-authorized scope, so development notes are kept here for this task.
- No UI XML or texture files are shipped; button resources are supplied by the required UI mod.
- In-game verification remains pending; reference geometry checks are recorded below after validation.
- Source layouts: installed MO2 SOTA UI with the SVUI faction-selection layout files.
- Reference: `UI Rework G.A.M.M.A. Style v1.6.3_beta1 - ultrawide - SVUI/gamedata/configs/ui/ui_mm_faction_select*.xml`. This is a UI addon name, not a dependency on the GAMMA modpack.
- Anchor: `list_map` right edge; compact faction-button dimensions; width capped before `text_relations`. No existing XML attributes are changed.

## Layout validation

- `ui_mm_faction_select.xml`: button (303.6, 219), 89.8 × 24; no overlap with neighboring labels, inputs, buttons, dropdowns or item containers.
- `ui_mm_faction_select_16.xml`: button (227.7, 219), 67.35 × 24; no overlap with neighboring labels, inputs, buttons, dropdowns or item containers.
- `ui_mm_faction_select_21.xml`: button (170.775, 219), 50.5125 × 24; no overlap with neighboring labels, inputs, buttons, dropdowns or item containers.

- Name-generation and callback-hook suffix is unchanged after newline normalization.
- Inserted button XML parses successfully; no existing controls are resized or moved.
- Lua 5.1 compiler unavailable; syntax compilation and prototype local-count checks could not run. In-game testing remains required.



## Preserved base documentation and technical details

The following is historical reference, not the current installer guide; its standalone installation instructions and placement formulas may be superseded.


# Faction Select Name Randomizer Button

**Version:** `1.0.0.0`

## Description

Adds a separate random-name button on the money row below the character name field on the new-game faction selection screen. It changes only the name, keeping the selected faction and other starting choices.

## Preview

<img width="900" alt="_crispy_randomize_names_van" src="https://github.com/user-attachments/assets/ac5bf503-09d0-4eb6-8cc3-5e67045e5673" />

## Features

- Uses the current faction and Anomaly's translated first/last-name pools.
- Army, Duty and UNISG use military rank name pools; other factions use stalker, bandit and science pools.
- Keeps the name field at its original width and leaves the description area unchanged.
- Aligns the money label and amount with the name row, reserving space on the right for the button.
- Uses the vanilla compact button height, `letterica16` font, texture and translated Randomize label.
- Reads the active layout dynamically for the standard, `_16` and `_21` faction-selection XML filenames.
- Requires no MCM menu or settings.

## Requirements and compatibility

- [Modded Exes](https://github.com/themrdemonized/xray-monolith)

Targets **Anomaly 1.5.3** with Modded Exes. No original XML file is replaced: the script inserts the button and adjusts the money row at runtime. UI mods can supply their own layouts, but must retain the controls used by this script. The two supplied vanilla reference sets contain standard and `_16` layouts, with no separate `_21` file.

### Layout and scaling

The button sits to the right of the money amount, below the name. Its right edge aligns with the name field's right edge. The money label moves left to align with the name label; the amount starts immediately after the label's box and uses the remaining space before the button.

- Width: **85%** of the active layout's main Randomize button width.
- Height: the active layout's Faction button height, vertically centered on the money amount.
- Gap before the button: **2%** of the main Randomize button width.
- Text: `letterica16`, centered horizontally and vertically, using Anomaly's existing translated Randomize label.
- Texture: vanilla `ui_inGame2_button`, stretched to the button dimensions.

The name field and description viewport keep their original dimensions. The script skips insertion if required controls or numeric attributes are missing, the button already exists, or the calculated money/button dimensions are not positive.

<img width="900" alt="_crispy_randomize_names" src="https://github.com/user-attachments/assets/9ff5df37-1107-4332-96dd-8fc8e7f4f8e3" />

### Compatibility and validation

- Vanilla Anomaly 1.5.3 
- SOTA UI 

Very long names can still exceed the original name field. Larger money amounts, longer translations, custom fonts and other UI layouts can also need additional space; compatibility with every UI mod or language is not established.

## Credits

- Anomaly developers: original faction-selection menu, random-name logic, translations and name pools. <br>The script explicitly follows the name step of `UINewGame:OnRandomize`.
- Modded Exes contributors: runtime XML editing and callbacks.

## Installation

Install this folder as a separate mod in Mod Organizer 2, with `gamedata` at the mod root, then enable it alongside its requirements. Disable the mod in MO2 to remove its files.

After updating, restart the game and reopen the new-game faction-selection screen. Use the small Randomize button on the money row to change only the character name; the original main Randomize button keeps its normal behavior.

## Layout change notes

- Replaced the original inline button, which reduced the name field width, with a button on the money row.
- Aligned the money label with the name label and kept the amount on one line.
- Preserved the name field, description area, faction-specific name generation and callback behavior.
- Widened the compact button and tightened the money-row spacing to address SOTA 16:9 label overflow.
- Kept positioning automatic; no MCM settings were added.
- Confirmed the current layout and sizing working in-game with vanilla and SOTA UI.

---

[Back to main page](../README.md)

made with ❤️ by SavageBulldogOG

## 2026-11-28 — FOMOD release packaging

- A `fomod/` directory now selects full-tree packaging: every file and subfolder is archived directly beneath the ZIP root, including documentation and the existing installer backups.
- `ModuleConfig.xml` must parse as XML; FOMOD packages do not need a root `meta.ini` or `gamedata/`. Standard packages retain their previous validation and exclusions.
- Archive member names, empty directory entries and CRC integrity are verified after building. Automated tests cover both package formats.
