# Item Spawner Search Box development log

## 2026-11-21 — 1.0.4.0

- Finalized the user-tested checkbox and persistence implementation; version increased from 1.0.3.1 to 1.0.4.0 for the new player-facing mode selection/settings. Synchronized project README, root catalogue and meta.ini. Earlier entries below describe intermediate versions, not current behavior.
- Restored the working 1.0.3.1 native Enter/focus handling and removed all triple-Enter timing/counters. Checkbox is initialized with InitCheck, registered for BUTTON_CLICKED, and supplies the mode via GetCheck. Enter only confirms searches; clearing still restores the selected category immediately in either mode. Retained both immediate and one-shot deferred capture plus the synthetic-commit guard.
- Preserved the user-adjusted 300 ms delay. Mode changes cancel pending debounce/focus restoration. Automatic search resumes after unchecking. No MCM dependency was added.
- Persisted [crispy_item_spawner_search] confirm_with_enter in Anomaly's existing axr_options.ltx via axr_main.config:r_value(section,key,1,false), w_value and save. Save runs only on checkbox toggles, not per frame or initial opening. Missing preference defaults to automatic mode. Both checked and unchecked values survive restarts; unchecking or removing the preference resets the selection. Disabling the addon does not delete this shared settings entry.
- Verified persistence API directly in the workbench vanilla _g.script (ini_file_ex r_value/w_value/save), axr_main.script (shared advanced-mode config), and ui_options.script (write then save pattern). No new file is bundled for runtime settings and no shared game configuration was overwritten during development.
- Removed inert crispy_text tracking, repeated checkbox/label updates, the unused per-row name storage, duplicate results-array construction, and a redundant focus flag assignment. Query words are split once per refresh; empty category views skip translation/matching; list width/color are obtained once per refresh. Results remain sorted section strings with literal all-word, ASCII-insensitive matching and duplicate suppression.
- Preserved the final user-tested XML unchanged during release finalization: search label x=40, input x=200, counter x=426, checkbox x=40/y=8/24x24, mode label x=60/y=6. The attempted shared-panel rearrangement was reverted at the user's request. No unrelated layout adjustments were included.
- User confirmed the checkbox/focus behavior, cleanup and persistent preference work well in-game before requesting this release. Installed Modded Exes version and other aspect ratios remain unverified; do not infer wider compatibility from this confirmation.
- Documentation backups retained in the Codex task workspace before-1.0.4.0-documentation. Intermediate script and layout snapshots remain outside the repository. Existing preview URL and all historical user-facing changelog versions retained.

### Final validation

- LuaJIT 2.1 (Lua 5.1-compatible) compilation and mocked behavior checks passed: checkbox defaults/toggles, 300 ms debounce, pending cancellation, Enter confirmation and focus restoration, clearing, no triple-Enter switching, sorted/deduplicated results, multiple words/case/whitespace, literal punctuation and no-match results. Persistence checks cover saving only on toggle, checked/unchecked settings reloads, and the missing-preference default. All 15 compiled prototypes have at most 27 stack/register slots, below the 200-local ceiling. Stock luac is unavailable; no dependency was installed.
- README title/footer/relative-link/placeholder checks and XML parsing passed. Existing UI bounds were preserved, not redesigned. No live-game behavior beyond the user's reported tests is claimed.
- Release packaging: all 9 test_package_mods.py tests passed; package_mods.py built and verified all 16 archives in the task workspace validated-packages folder. The target ZIP contains exactly meta.ini and the two gamedata source files, with no README or containing folder. Archive payload bytes match the finalized repository files; metadata version is 1.0.4.0. git diff --check passed.

## 2026-11-21 — 1.0.3.1

- User reported that 1.0.3.0 loses search input focus on every Enter. Previous mocked checks missed native commit dispatch and mouse consumption; they did not establish in-game success.
- Root cause in the implementation: search ownership depended on mouse presses reaching OnKeyboard, but UIDialogHolder.cpp:286-298 returns early for consumed OnMouseAction. If ownership stayed false, Enter reached the edit, whose EDIT_TEXT_COMMIT callback incorrectly cleared ownership and restoration.
- Enter now delegates to the original keyboard handler with a scoped key context. Only the search edit's own native commit callback confirms results/toggles mode and requests deferred CaptureFocus(true). Other edit fields retain their own Enter behavior. Outside-click/Tab/capture-loss commits and Escape cancellation still cancel restoration. Hold/release suppression remains scoped to handled search commits.
- Update also samples the existing engine key_state API for mouse clicks consumed before OnKeyboard. This supports debounce ownership and cancels queued restoration for outside clicks. No engine API or dependencies were added.
- Preserved current source and documentation snapshots in the task workspace under before-enter-commit-fix. Bumped this correction to 1.0.3.1 and synchronized metadata/catalogue/README.
- Immediate capture is restored inside the native Enter commit after press_commit has released it, plus a one-shot restoration after Update. This preserves fast typing/Enter between frames. UIWindow.cpp:529-546 sends capture-lost even when recapturing the same child; a scoped crispy_capturing guard ignores that synthetic commit to avoid resetting modes or cancelling restoration.
- Expanded the standalone mock to model native edit commits, consumed mouse clicks, and same-edit capture-lost notifications. The saved 1.0.3.0 script fails the first consumed-click/Enter regression assertion; 1.0.3.1 passes it and the full existing checks, including three Enter presses before an Update and mouse polling cancellation. Compiled all 16 LuaJIT prototypes; maximum stack/register slots remain 26. XML/README checks pass.
- Packaging validation: all 9 repository tests passed; all 16 final archives rebuilt and checked for integrity and exact contents. git diff --check passed. The updated target ZIP is in the task workspace validated-packages folder.
- Actual installed-engine input dispatch and visual focus still require an in-game retest; these checks do not claim a live-game success.

## 2026-11-21 — 1.0.3.0

- Continued the existing uncommitted triple-Enter Lua/XML version in place; no reset to HEAD. Bumped this mod from 1.0.2.0 for the search mode and focus changes; synchronized README, catalogue, and meta.ini.
- One-shot CaptureFocus(true) runs after the original Update and result rebuilds. Ownership follows mouse selection of the edit box; outside clicks, edit commit/cancel, category selection and Close cancel restoration. Enter is handled only while search owns input; press/hold/release are consumed and repeated presses without release cannot toggle modes. Text edits, other keys and category changes reset incomplete triple-Enter sequences.
- Kept 250 ms automatic debounce, 750 ms empty-query triple-Enter, immediate confirmation, immediate clearing to the selected category, literal all-word matching, duplicate filtering, synchronized list/grid, and Home protection.
- Removed the uninitialized checkbox node; moved the existing mode indicator into the right side of the count panel and reserved count text width. Search/label/panel bounds remain unchanged.
- Primary local evidence: anomaly-codex/ai_workspace/src/xrGame/ui/UIEditBox_script.cpp exports CaptureFocus on CUICustomEdit; UICustomEdit.cpp implements capture, Enter commit and outside-click commit. UIScriptWnd supports registered edit callbacks. UIWindow_script.cpp exports IsCursorOverWindow. Cached expert vault was unhealthy (fresh=false, publication_integrity=false), so direct source was used. Installed Modded Exes version has not been established; bundled source is reference evidence, not proof of the installed engine build.
- README backups and pre-edit Lua/XML snapshots are retained in the Codex task workspace under before-focus-fix.

### Technical details retained from the previous README

The addon wraps the existing item-spawner methods at startup and supplies a small XML layout. It does not replace `ui_debug_launcher.script`, `ui_debug_launcher.xml`, or `ui_debug_launcher_16.xml`.

The controls occupy the top margin above the original panels. The layout targets vanilla and Sota/MAS ultrawide layouts whose panels begin at `y=40`. The label spans the Item type column (`x=40`, width `150`), the input spans By list (`x=200`, width `200`), and the count background spans By icon (`x=420`, width `564`). All occupy `y=6`, height `28`, with padding inside the count panel. The label and count use translucent black backgrounds matching the panel style. Other UIs using different column positions or that top margin may need the controls repositioned in `gamedata/configs/ui/crispy_debug_item_search.xml`.


The counter remains CUITextWnd created with InitTextWnd; its separate static supplies the background. This fixed the original 1.0.0.0 menu-opening crash.

### Validation and outstanding checks

- Loaded and compiled the complete script with the already-installed OBS LuaJIT 2.1 Lua 5.1-compatible runtime (no dependencies installed). Recursively inspected all 13 compiled prototypes: maximum register/stack slots 26, bounding local counts below 200. Stock luac was unavailable.
- Standalone mocked UI regression harness passed debounce timing, first confirmation, clearing, mixed main/numpad triple-Enter, hold/release suppression, expiry, interruptions, outside clicks before/during pending restore, category changes, edit cancellation, close and hook idempotence. This verifies Lua state transitions, not native engine dispatch or actual UI capture.
- XML parsing and count/indicator non-overlap passed; mode is initialized after its background to preserve drawing order. README title/footer/placeholder and local-link checks passed. Previous preview URL retained.
- Repository package suite: all 9 tests passed. Built and verified integrity and exact allowed contents for all 16 archives; the target archive contains only meta.ini and the two gamedata files. Outputs are in the Codex task workspace under validated-packages.
- Quality scan: no high-severity issues; expected five method-wrapper notices and two package-root documentation/metadata notices. Original methods remain chained except the existing intentional InitItems replacement; load-order conflict guidance retained. git diff --check passed.

 In-game first Enter, main/numpad Enter, held Enter, rapid mode toggles, typing/debounce, clearing, outside clicks during pending refresh, category selection, exact-section field, Home protection, close/reopen, and layout on supported aspect ratios still need live verification. No game installation or save was modified.
