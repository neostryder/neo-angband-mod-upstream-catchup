# Angband upstream review, 2026-12

The review covers the 68 commits after `a5a9fc968` through the fetched `upstream/master` at `57ec343debeb743092e1b58de48eaeb1255268b0` (2026-12-01). It checks the published SDK 1.23.0-beta.5 (mod API 2.7.0), Core `6f0a418b4`, and the installed mod. The [previous ledger](UPSTREAM.md) already covers the first 21 commits in this range.

## Classification

| Classification | Count |
| --- | ---: |
| Carry (existing) | 2 |
| Needs a Core seam | 2 |
| Bug Fixes | 29 |
| Skip | 35 |

Both carry rows already run behind default-off settings and have mod tests. The Core equivalence findings come from source inspection. The Bug Fixes rows include Borg-specific defects and native frontend defects so the handoff records their disposition. The Borg draft ledger already records that the port avoids the slot-index encoding in `54880cec7` and the latched reaction gate in `9d062a64d`. It records money scumming as inactive for `19f6df0d7`. Those are prior review findings.

| Upstream | Subject | Classification | Mod commit | Finding |
| --- | --- | --- | --- | --- |
| `54880cec7` | borg: check further for changed limits in config | Bug Fixes | - | Borg best-equipment search uses wider slot indices and rejects layouts that collide with its home-item index encoding. |
| `19f6df0d7` | borg: bound direction selection when money scumming | Bug Fixes | - | Borg money scumming picks from eligible adjacent floor grids and keeps its rest command when none are available. |
| `92d63c22e` | Update dependencies for changes since February 3rd, 2026 | Skip | - | Build. The change regenerates C Makefile dependencies. |
| `caff97e09` | Move code from start_game() to within savefile_load() | Bug Fixes | - | Save loading restores living characters' object knowledge and the saved dungeon noise source independently of the frontend. The optional API 2.4 loadRehydration policy supplies Core's counterpart. |
| `43ae88cd9` | Mention lock door in the Enter menu | Carry (existing) | `5ba8e56` | The default-off catchup.text section adds door locking to the Enter menu's disarm label. Core retains the original label. |
| `a154829b9` | Avoid set but unused warning seen with the MSYS2 build using sanitizers | Skip | - | Build. The change removes a set-but-unused C variable reported by sanitizer builds. |
| `165a111e3` | msys2: document how to use UCRT64 and use it for workflows | Skip | - | Build and docs. The change updates MSYS2 CI and instructions for UCRT64. |
| `0ba9e0b7d` | game/status unit test: use ptreq() when comparing pointers | Skip | - | Test. The change uses the pointer comparison helper in C status tests. |
| `e473720ed` | Term_clear() and loop over height calling Term_erase() are not synonyms | Bug Fixes | - | Native monster recall clears its subwindow rows without forcing the full terminal erase associated with flicker. This is a C terminal backend change. |
| `9d062a64d` | Borg: resume handling combat messages after knockout | Bug Fixes | - | Borg combat messages resume after knockout because the parser, reaction reader, and pump share the same gate. |
| `bc67c099e` | Borg: choose the safer item when checking emergency swaps | Bug Fixes | - | Borg emergency swaps compare available candidates and pick the lower-danger option, keeping the weapon on ties. |
| `d0f43cec1` | win(enhancement): show character level and status in open dialog | Skip | - | Already in Core. charLabel() and charHint() in packages/web/src/charselect.ts show character level, dungeon depth, and deceased status in Core's character picker. |
| `5fc6cf976` | Separate use of TERM_XTRA_CLEAR from total_erase | Bug Fixes | - | Native redraw separates physical terminal clears from internal repaint state and redraws the appropriate subwindows, including after color changes and suspend. This is a C terminal backend change. |
| `619ff658b` | Tidy the ordering of the object files | Skip | - | Build. The change reorders C object files in the Makefile. |
| `f987eef82` | Clear state from interrupted rest in textui_cmd_rest() | Skip | - | Already in Core. disturb() in packages/core/src/game/player-path.ts clears rest state and queued continuations immediately, so the next rest prompt inherits no interrupted continuation. |
| `727138d71` | Mark commands used to continue a rest as background commands | Skip | - | Already in Core. restAction() queues continuations internally and processPlayer() drains them before calling the web provider that records the user's repeatable command. |
| `d26e723bf` | Flush command queue when deep descent triggers | Skip | - | Already in Core. processWorld() calls disturb() before deep descent and that clears the same internal command queue used by recall. |
| `41319eef9` | Have player_timed.txt configure which effects a complete rest checks for | Carry (existing) | `0c8c33d` | The default-off catchup.completeRest rule uses API 2.2 completeRestEffects so a complete rest also waits out amnesia and scrambled stats. |
| `8c75bdccb` | Borg: clear the reaction gate after a message batch | Bug Fixes | - | The intermediate Borg knockout repair clears the global reaction gate after flushing messages, and the final upstream tree uses the shared struct field from 9d062a64d. |
| `d90bdfcc7` | Remove the internal tracking comment | Skip | - | Docs. The change removes a tracking comment from the intermediate Borg knockout repair. |
| `42cd156ac` | Borg: use the borg's dont_react field for the knockout gate | Skip | - | No-op in this range. The diff changes indentation only, and 9d062a64d contains the effective shared-field change. |
| `eaaad706a` | ci: migrate Windows release to UCRT64 and preserve 32-bit legacy | Skip | - | Build. The workflow moves Windows release CI to UCRT64 and keeps a legacy 32-bit target. |
| `007bea95c` | Borg: keep the largest slay multiplier across equipment slots | Bug Fixes | - | Borg equipment traits keep the largest slay multiplier across slots and populate the missing kill traits from the slay data. |
| `b5747369b` | Borg: give the healing-chance adjustments the direction their comments state | Bug Fixes | - | Borg healing rolls favor healing near uniques and when damage threatens current HP, and reduce the chance in risky mode. |
| `95387b06f` | Borg: check teleport landing zones with either kind of teleport | Bug Fixes | - | Borg checks teleport landing safety when either kind of teleport is available, including when it carries only a staff or only scrolls. |
| `3c8ed38f9` | SDL2: add mechanism to retrieve or set values for controls | Skip | - | Refactor. The change adds internal SDL2 control accessors for existing values. |
| `fb3c9eada` | Resolve discarded const warnings on Ubuntu 26.04.1 | Skip | - | Build. The change corrects C const qualifiers that trigger compiler warnings. |
| `ef363a0ac` | Workflows: remove MSYS2/MINGW32 linking with external PNG library | Skip | - | Build. The workflow drops the unavailable external PNG package from MINGW32 CI. |
| `7e8bad3d4` | Windows: do not show "Read Only" checkbox in the old-style open dialog | Skip | - | Already in Core's frontend. The character picker resumes managed save slots and imports external files into separate slots, with no Read Only toggle or source-file write. |
| `0f6c993ef` | workflows: have the DOS smoke test use xvfb | Skip | - | Build. The workflow runs the DOS smoke test under Xvfb. |
| `574b618c3` | Be more consistent about trap display | Bug Fixes | - | Map, status, and targeting use the same eligible remembered traps regardless of terrain knowledge, and detection, destruction, and earthquakes remove stale trap memory. UC-15 records the missing host behavior. |
| `f29918835` | ci: Verify Windows release DLL dependencies before packaging | Skip | - | Build. The workflow checks Windows release DLL dependencies before packaging. |
| `fd411b295` | borg: when the swap armour is a ring you have to pick a slot | Bug Fixes | - | Borg emergency ring swaps answer the equipment slot prompt. |
| `d593461b5` | ci: Use xvfb-run for DOSBox-X smoke test to fix X11 race condition | Skip | - | Build. The workflow uses xvfb-run to avoid the DOS smoke test's X11 startup race. |
| `e4650fe0b` | win: clean up main-win.c and fix minor Win32 frontend bugs | Bug Fixes | - | The mixed Win32 cleanup fixes native frontend behavior including tile-size persistence, file validation, and screensaver input. Its Win32 handlers have no Core counterpart. |
| `894e9741d` | borg: reincarnate issue using wrong keyset | Bug Fixes | - | Borg reincarnation uses the game birth flow and avoids the retired keystroke sequence that could use the wrong keyset. |
| `186b37d5d` | borg: it was possible to do stairs without returning true | Bug Fixes | - | Borg stair escape reports success when it queues a stair command so callers stop trying other actions. |
| `a5a1efe75` | SDL2: in dialog cleanup, zero out key structure components | Skip | - | Refactor. The cleanup clears native SDL2 control and dialog fields during cleanup to make stale use easier to diagnose. |
| `2c988f687` | Skip an entry for "`<player>`" in lore.txt | Bug Fixes | - | Lore imports skip the player placeholder when a player entry was copied from monster data. UC-16 covers Core's legacy import. |
| `a411ac89c` | Refactor most of the monster lore functions | Bug Fixes | - | Monster lore updates recall and completeness as facts are learned, validates imported counts, uses the field widths for saturation, and marks random-movement flags as checked after a visible non-confused move. UC-17 records the missing host behavior. |
| `61fd3f5b3` | Update lore.txt and window.prf with death save | Bug Fixes | - | Death saves persist monster lore and window preferences through save_game_checked(), preserving the recorded cause of death. UC-18 records the missing host behavior. |
| `13af5d62f` | Correct comment about name directives in lib/tiles/list.txt | Skip | - | Docs. The change corrects the tile list's name-directive comment. |
| `79c8a42f6` | Avoid discarded const warning for text_wcschr(). | Skip | - | Build. The change corrects the discarded-const warning in the C text helper. |
| `7f6991c35` | Honor user interface boundary in debugging commands that use wiz_hack_map() | Skip | - | Already in Core. packages/core/src/game/wizard.ts returns grid data for feature, square-flag, and flow queries, and packages/web/src/wizard.ts presents the results. |
| `66ef01bc1` | doxygen:  use more structure field markup in wizard.h and utility headers | Skip | - | Docs. The change adds Doxygen field markup in wizard and utility headers. |
| `97422c5e6` | workflows: tweak key timing for more reliable DOS smoke test | Skip | - | Build. The change adjusts DOS smoke-test input timing. |
| `086097664` | ui-term: clarify behavior of xtra_clear | Bug Fixes | - | Native Term_fresh() clears the real terminal only on xtra_clear and resets that flag immediately, independently of a full repaint. This follows 5fc6cf976 in the C terminal backend. |
| `c14fa18b0` | doxygen: restructure comments in s*.h and t*.h to be more useful | Skip | - | Docs. The change reworks Doxygen comments in store, target, and other C headers. |
| `380ab3038` | Borg: judge each monster on its own in borg_flow_kill() | Bug Fixes | - | Borg combat pathing resets each candidate's skip and wall counts and checks hallway safety after tallying all neighboring grids. |
| `4c0e832a8` | win: Fix crash in Windows WM_PAINT handler caused by unsigned arithmetic | Bug Fixes | - | Native Windows WM_PAINT calculates the clipped cell bounds with signed coordinates to avoid a crash when an offset exceeds the paint coordinate. |
| `9e4fdff22` | borg: handle repeated commands | Bug Fixes | - | Borg waits for repeated commands and cancels a failed repetition before issuing another action. |
| `53a2faa39` | borg: estimate monster health from the health bar | Bug Fixes | - | Borg monster-health estimates use the health bar's coarse bands to approximate HP, with the C implementation deriving the bands from internal HP. |
| `f51461807` | borg: don't rest for Recall while poisoned or cut | Bug Fixes | - | Borg avoids resting for recall while bleeding or poisoned and tries to heal while fleeing. |
| `d6649b9fc` | Borg brand | Bug Fixes | - | Borg identifies and values equipment brands through their actual brand multipliers and applies the corresponding resistance checks in combat estimates. |
| `559d1c5d1` | Borg: light one grid less than the light's strength in the light map | Bug Fixes | - | Borg maps light out to the engine's radius, accounts for necromancer unlight, and counts each equipped light modifier once. |
| `25122558f` | borg: better handling of haste | Bug Fixes | - | Borg reconciles temporary speed effects and adjusts danger and haste decisions using the resulting speed. |
| `53118a7fd` | doxygen: restructure comments in p*.h and r*.h to be more useful | Skip | - | Docs. The change fills in C header field descriptions. |
| `89821fbe5` | doxygen:  fix .c files missing brief descriptions in the file list | Skip | - | Docs. The change adds missing C file descriptions to the Doxygen listing. |
| `d6382ad71` | Refactor option page indexing slightly | Skip | - | Refactor. The change uses the option-page count to compute birth-page offsets. |
| `91ad097a6` | randarts: compute tv_freq's elements more efficiently | Skip | - | Refactor. The change computes the same randart type frequencies without scanning all types for each artifact. |
| `ddc8c94ac` | Remove "code:" lines from chest-trap.txt and the related parsing code | Skip | - | Refactor. The change removes unused chest-trap code directives from the C parser and data while preserving trap order, effects, and probabilities. |
| `4a1314533` | tests: correct unused macro warning | Skip | - | Test. The change removes a macro warning from the C constants parser test. |
| `e6756a20a` | doxygen: use more markup in UI headers | Skip | - | Docs. The change revises Doxygen markup in C UI headers. |
| `c426b4cad` | Allow learning RF_REGENERATE by observation | Needs a Core seam | - | Visible healing can teach the presence or absence of rapid regeneration when the deficit exceeds normal healing. UC-13 records the missing host behavior. |
| `8524d0f03` | Add text for frightened flag to monster recall | Needs a Core seam | - | Observing a non-confused move can teach the frightened flag, and recall shows that a known frightened monster always attempts to flee. UC-14 records the missing host behavior. |
| `ab377c8ec` | SDL2: for dialogs and their controls, set position before calling resize | Skip | - | Refactor. The change revises the internal SDL2 dialog layout contract so a caller assigns position and a resize callback owns size. |
| `6a03d8387` | SDL2: correct some comments | Skip | - | Docs. The change corrects SDL2 control comments. |
| `57ec343de` | Use artifact's activation message when the activation itself has no message | Bug Fixes | - | Artifact-specific activation messages display even when the shared activation has no generic text. UC-19 records the missing host behavior. |

## Core gaps

UC-13 and UC-14 block the two Catch-up features. UC-15 through UC-19 document seams or host changes for rows that Bug Fixes owns.

| ID | What fails | Smallest addition | Priority | Status |
| --- | --- | --- | --- | --- |
| UC-13 | `c426b4cad` adds observation of REGENERATE in `regen_monster()`. Core's `regenMonster()` in `packages/core/src/game/scheduler.ts` heals and clamps HP. The known view and healing events do not establish whether the initial deficit exceeds base healing, and mods cannot write lore. | A host-owned regeneration-lore policy that calls the visible-flag helper for REGENERATE when the pre-heal deficit exceeds the base amount for the healing interval. Core only records lore for observed healing. | degrade | Open |
| UC-14 | `8524d0f03` learns FRIGHTENED in `monster_turn_should_stagger()` and prints it in `lore_append_movement()`. Core's `monsterTurnShouldStagger()` and `loreAppendMovement()` have neither addition. `monsterBecameVisible` covers sightings, and `screenText` receives rendered text without this learned flag. | A host-owned frightened-lore policy that marks the flag checked after a visible move passes the confused-stagger test and adds the flee sentence when FRIGHTENED is known present. | degrade | Open |
| UC-15 | `574b618c3` changes `map_info()`, `prt_terrain()`, and `target_set_interactive_aux()` plus trap-memory updates. Core's `terrainRuns()` with `statusTerrainFromMemory` returns early on unknown terrain and reads the first trap entry. `squareForget()` clears only feature memory. API 2 cannot change the shared selection or forget stale remembered traps inside effects. | A host policy that shares an eligible-trap selector across map, status, and targeting (zero timeout, TRAP/GLYPH/WEB, independent of terrain) and clears the appropriate remembered traps in destruction, earthquake, and detection handlers. | degrade | Open (Bug Fixes) |
| UC-16 | `2c988f687` filters the player placeholder in `parse_lore_name()`. Core's `applyLoreFile()` indexes every named race, including the shipped `<player>` record, when overlaying lore. Mods cannot intercept the host's lore import. | The host lore overlay filters the race-zero placeholder from both legacy text and migrated JSON. | nice | Open (Bug Fixes) |
| UC-17 | `a411ac89c` changes the `lore_learn_*()` and `lore_record_*()` paths and lore imports. Core's `monsterLoreCompleteness` policy covers the earlier mask and first-sighting change; the new learning update, movement checks, count bounds, and cast-frequency threshold sit outside its contract. | A host-owned lore update policy for the changed learning checkpoints and counter rules, plus a cast-frequency threshold in constants. Core applies the existing known-lore boundary to recall refreshes. | degrade | Open (Bug Fixes) |
| UC-18 | `61fd3f5b3` routes `close_game()` death saves through `save_game_checked(true)`. Core updates the roster in the death path of `packages/web/src/main.ts`, and `saveLoreFile()` is called by deliberate ordinary saves. Core already persists subwindow changes when they occur. Public run-end hooks cannot write host lore. | The death record path invokes the host lore writer and preserves the existing death outcome and cause. | degrade | Open (Bug Fixes) |
| UC-19 | `57ec343de` makes `activation_message()` prefer the artifact override even when generic text is absent. Core's `activationMessage()` in `packages/core/src/game/obj-cmd.ts` returns before considering the override, and `messageText` can only rewrite an emitted message. | A host policy for activation message precedence that tries the artifact override before testing the generic message, with existing substitutions and the activation command's timing. | degrade | Open (Bug Fixes) |

## Bug Fixes handoff

The Borg port needs its own parity check for these rows. The `53a2faa39` estimate can use the player's known health observation. The C Win32 and terminal rows refer to native code paths outside Neo Angband.

- `54880cec7` borg: check further for changed limits in config. Borg best-equipment search uses wider slot indices and rejects layouts that collide with its home-item index encoding.
- `19f6df0d7` borg: bound direction selection when money scumming. Borg money scumming picks from eligible adjacent floor grids and keeps its rest command when none are available.
- `caff97e09` Move code from start_game() to within savefile_load(). Save loading restores living characters' object knowledge and the saved dungeon noise source independently of the frontend. The optional API 2.4 loadRehydration policy supplies Core's counterpart.
- `e473720ed` Term_clear() and loop over height calling Term_erase() are not synonyms. Native monster recall clears its subwindow rows without forcing the full terminal erase associated with flicker. This is a C terminal backend change.
- `9d062a64d` Borg: resume handling combat messages after knockout. Borg combat messages resume after knockout because the parser, reaction reader, and pump share the same gate.
- `bc67c099e` Borg: choose the safer item when checking emergency swaps. Borg emergency swaps compare available candidates and pick the lower-danger option, keeping the weapon on ties.
- `5fc6cf976` Separate use of TERM_XTRA_CLEAR from total_erase. Native redraw separates physical terminal clears from internal repaint state and redraws the appropriate subwindows, including after color changes and suspend. This is a C terminal backend change.
- `8c75bdccb` Borg: clear the reaction gate after a message batch. The intermediate Borg knockout repair clears the global reaction gate after flushing messages, and the final upstream tree uses the shared struct field from 9d062a64d.
- `007bea95c` Borg: keep the largest slay multiplier across equipment slots. Borg equipment traits keep the largest slay multiplier across slots and populate the missing kill traits from the slay data.
- `b5747369b` Borg: give the healing-chance adjustments the direction their comments state. Borg healing rolls favor healing near uniques and when damage threatens current HP, and reduce the chance in risky mode.
- `95387b06f` Borg: check teleport landing zones with either kind of teleport. Borg checks teleport landing safety when either kind of teleport is available, including when it carries only a staff or only scrolls.
- `574b618c3` Be more consistent about trap display. Map, status, and targeting use the same eligible remembered traps regardless of terrain knowledge, and detection, destruction, and earthquakes remove stale trap memory. UC-15 records the missing host behavior.
- `fd411b295` borg: when the swap armour is a ring you have to pick a slot. Borg emergency ring swaps answer the equipment slot prompt.
- `e4650fe0b` win: clean up main-win.c and fix minor Win32 frontend bugs. The mixed Win32 cleanup fixes native frontend behavior including tile-size persistence, file validation, and screensaver input. Its Win32 handlers have no Core counterpart.
- `894e9741d` borg: reincarnate issue using wrong keyset. Borg reincarnation uses the game birth flow and avoids the retired keystroke sequence that could use the wrong keyset.
- `186b37d5d` borg: it was possible to do stairs without returning true. Borg stair escape reports success when it queues a stair command so callers stop trying other actions.
- `2c988f687` Skip an entry for "`<player>`" in lore.txt. Lore imports skip the player placeholder when a player entry was copied from monster data. UC-16 covers Core's legacy import.
- `a411ac89c` Refactor most of the monster lore functions. Monster lore updates recall and completeness as facts are learned, validates imported counts, uses the field widths for saturation, and marks random-movement flags as checked after a visible non-confused move. UC-17 records the missing host behavior.
- `61fd3f5b3` Update lore.txt and window.prf with death save. Death saves persist monster lore and window preferences through save_game_checked(), preserving the recorded cause of death. UC-18 records the missing host behavior.
- `086097664` ui-term: clarify behavior of xtra_clear. Native Term_fresh() clears the real terminal only on xtra_clear and resets that flag immediately, independently of a full repaint. This follows 5fc6cf976 in the C terminal backend.
- `380ab3038` Borg: judge each monster on its own in borg_flow_kill(). Borg combat pathing resets each candidate's skip and wall counts and checks hallway safety after tallying all neighboring grids.
- `4c0e832a8` win: Fix crash in Windows WM_PAINT handler caused by unsigned arithmetic. Native Windows WM_PAINT calculates the clipped cell bounds with signed coordinates to avoid a crash when an offset exceeds the paint coordinate.
- `9e4fdff22` borg: handle repeated commands. Borg waits for repeated commands and cancels a failed repetition before issuing another action.
- `53a2faa39` borg: estimate monster health from the health bar. Borg monster-health estimates use the health bar's coarse bands to approximate HP, with the C implementation deriving the bands from internal HP.
- `f51461807` borg: don't rest for Recall while poisoned or cut. Borg avoids resting for recall while bleeding or poisoned and tries to heal while fleeing.
- `d6649b9fc` Borg brand. Borg identifies and values equipment brands through their actual brand multipliers and applies the corresponding resistance checks in combat estimates.
- `559d1c5d1` Borg: light one grid less than the light's strength in the light map. Borg maps light out to the engine's radius, accounts for necromancer unlight, and counts each equipped light modifier once.
- `25122558f` borg: better handling of haste. Borg reconciles temporary speed effects and adjusts danger and haste decisions using the resulting speed.
- `57ec343de` Use artifact's activation message when the activation itself has no message. Artifact-specific activation messages display even when the shared activation has no generic text. UC-19 records the missing host behavior.
