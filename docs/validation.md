# Validation through 0.1.9

## 0.1.9 default change and retest — 2026-12-13

The packaged INI and missing-key fallback now keep the game's central
exclusion. The earlier port checks below used removal enabled.

Two Steam launches with no extra game arguments stalled before the menu
on Proton Experimental, including one with development commands disabled.
A third launch without the UE4SS proxy also stalled before the menu.
The cause remains unknown. The usual Proton DLL override was left in place.

With `-dx11 -norhithread`, the disposable Sandbox save loaded. With the new
default, E showed the saved 3.5 m and 1.5 m limits. Quick copy previewed a
150 cm ring and the archived blueprint previewed 300 cm and 150 cm rings.
All 14 hopper cases passed with zero repaired flights. The host state,
sanitizer, PNG fixture and 10,080-point trajectory suites also passed.
Both regenerated native range reports matched the archived results.
With removal enabled, opening the pause menu during the first run interrupted
a flight. A full uninterrupted rerun passed all 14 cases. All 58 pre-existing
save and blueprint files retained their original hashes.

## 0.1.9 game update — 2026-12-13

Tested Alchemy Factory **1.1.5035** (Steam 27309397, UE 5.7.4), UE4SS
1161 and Proton Experimental. See the [port audit](research/1.1.5035/port-audit.md).
The 5024 executable gate refused the new build. The 5035 port initialized
all 22 hooks. The successful gameplay runs used `-dx11 -norhithread` in
a 1600 × 900 window. No persistent Steam launch options were changed.

- Host Lua state tests, sanitized C++ PNG tests, both archived PNG fixture
  pairs and 10,080 native trajectory comparisons passed, including 250
  repaired paths. Both range reports have zero equation mismatches.
- A separate copy of the old disposable Sandbox slot and its stale
  companion became `FountainControl_5035_Dev`. Live inventory identified
  the current objects. The expected mismatch warning appeared and surviving
  keys recovered 700/300 and 350/150 cm. New keys used defaults.
- E opened the two controls. Mouse input exercised zero, 10 m, Default
  and a 3.2 m horizontal cap. Measured settled radii were 479.724 cm at
  Default and 300 and 150 cm for the two restored caps.
- All 14 hopper delivery cases passed with six repaired flights counted
  in each of the receive, visual and arrival paths.
- Middle-button copy previewed and placed a 320 cm cap. The new one-building
  PNG passed inspection with one valid metadata chunk, 1000/320 cm and
  native footer d5af4250. It previewed and placed correctly after restart.
  The archived 5024 pair of fountains previewed and placed at 300 and
  150 cm despite local key collisions. Cancellation cleared preview state.
- SaveGame1 and its companion had matching SHA256. A fresh process restored
  all nine saved settings. Steam logged successful uploads of both files.
- Without the UE4SS proxy or FountainControl, SaveGame1 loaded and saved
  again. Its native SHA changed and its JSON companion stayed byte-identical.
  After re-enabling with commands disabled, the expected checksum warning
  appeared. E showed the imported 3.5 m and 1.5 m limits. Saving again
  restored the matching fingerprint and all nine original settings.

One initial launch reported a GPU crash with the old mod gated off. Other
Proton runs stalled at startup or during loading. Stalls after loading also
occurred with FountainControl removed and with the loader removed. The
successful vanilla and final production retries added `-NoAsyncLoadingThread` and requested
`-ExecCmds="t.MaxFPS 60"`. The cause and effectiveness of individual flags
were not established. No crash report was submitted.

All 52 pre-existing save and blueprint files retained their SHA256 values.
The disposable world and two test PNGs are additional files. The loader
configuration was restored and development commands turned off.

The live scope excluded autosave rotation, normal belt-fed production,
cut/move, catalog editing, mod-free PNG placement, storage layout restoration,
non-hopper arrivals, Windows, long sessions and a second-machine cloud download.
Workshop was inspected only. Earlier coverage below applies to older versions.

## 0.1.8 game-update port — 2026-10-16

Tested game **1.1.5024**, Steam build **25991404**, UE 5.7.4, stock UE4SS
1161 and Proton Experimental. See the [native port audit](research/1.1.5024/port-audit.md)
for the executable identity, ABI changes and evidence. All live mutations used
a newly created `FountainControl_5024_Dev` Sandbox world (the game appended a
timestamp). Historical player saves were not used. All 40 pre-existing save/blueprint files
matched their pre-test hashes afterward. The original installed INI was restored
(`RemoveCenterExclusion=false`), development commands disabled, and the temporary
reflection-only helper removed. Final startup with that configuration passed.
The disposable test world and exported test PNGs remain additional local files.

| Check | Result |
|---|---|
| Host suites | Lua state, C++ metadata sanitizer and both real PNG fixture pairs passed. |
| Native oracle | New and archived executables each passed 10,080 solver comparisons; fresh upright and hanging reports each cover 10,000 native samples without mismatches. |
| Live hooks and UI | Strict hash gate and every hook initialized. Normal E opened the styled controls; mouse input covered 700/300, zero, maximum and Default, with independent adjacent settings and restored native ring. |
| Live delivery | All 14 isolated native receiver/arrival cases passed. An ordinary portal → belts → fountain → Smart Hopper chain passed five corrected/capped/native cases; native launch, selection, visual repair and arrival ran. The hopper was drained between measurement phases to release backpressure. |
| Cloud observation | Steam logs selected and persisted the new nested companion files; no second-machine download was tested. |
| Save lifecycle | Normal SaveGame0, restart/reload and natural AutoSave0/1/2 companions had independently matching native SHA256 values. |
| Mod-free recovery | With FountainControl removed, the exported PNG placed two real fountains and the world saved normally. Its changed native hash then produced the expected warning; surviving keys recovered their limits after re-enabling. |
| Copy and move | Normal middle-button quick copy and UI cut/move preserved 700/300; the cut source was destroyed before placement. |
| Blueprint transport | Fresh UI export, same-world import with real source-key collisions, metadata-free import defaults, archived PNG import, ghost caps and native catalog metadata editing passed. A fresh edited native/settings PNG pair is committed. |

A development attempt to call `PackToBlueprint` with a nil texture crashed in
UE4SS Lua argument conversion (read at 0x70). It was discarded and replaced
with normal UI export/edit tests, which passed. This is a failed probe, not a
claim that arbitrary native calls are safe. No crash report was sent.

Windows was not rerun for this port. Non-hopper receiver implementations and
Workshop transport were inspected in native code; equivalent live arrivals for
those receivers and an online Workshop round trip remain untested. No long
session or second-machine cloud download is claimed. Older results below retain
their original versions and do not imply those checks were repeated on 5024.

## Historical validation through 0.1.7

Checks through 0.1.4 were validated on 2026-10-07 with Steam build 25321648, Alchemy Factory 1.0.4963,
UE 5.7.4, UE4SS v3.0.1-946-g265115c0 and Proton Experimental. Integration
work used disposable `FountainControl_Dev`, `FountainControl_Blueprint_Dev`
and `FountainControl_Recovery_Dev`
copies of the world. The original
world's save files were not edited.

The clean installation and interface check in 0.1.5 used the supplied UE4SS
1161 archive with its stock settings, as described below.

## Completed checks

| Check | Result |
|---|---|
| Native geometry oracle | 10,080 sampled points agreed with the game's actual reach predicate when exclusion removal was disabled. |
| Repaired trajectories | Outer envelope, velocity, acceleration, endpoint and limit checks passed, including 250 repaired trajectories. |
| Lua companion handling | Valid, missing, malformed, stale fingerprint, incorrect schema/data, numeric bounds, step size, building IDs and native clone adoption passed host tests. |
| Native save completion | Matching companions were written after successful saves; Python independently verified their SHA256 against the `.sav`. AutoSave0/1/2 rotation and wrap were exercised. |
| Restart and reload | Per-fountain limits and the smaller ring survived restart and loading the matching companion. |
| Stale save recovery in 0.1.4 | A real save with FountainControl disabled changed the checksum. After restarting with the mod enabled, all 29 fountain SettleKeys were unchanged; key 73598 recovered 350 cm drop, 150 cm horizontal and a 150 cm ring. The warning appeared in FountainControl.log. |
| Ordinary clone | The native clone/build path copied 350 cm drop and 150 cm horizontal limits to a new building ID. |
| Cut/move | Actual selection, cut and placement through the game UI preserved those limits after the source was destroyed and a new building ID created. |
| Range indicator | Zero, 50 and 250 cm caps produced the corresponding radius; 500 cm and Default restored the original ring when it was already smaller than the cap. |
| Interface in 0.1.1 | A fountain advertised View and the normal Inspect key (`E`) opened its controls. Escape closed it. Mouse input selected Default; 3.5 m / 1.5 m restored correctly. The bank portal’s complete slider textures/style and native frame were reused in the left, vertically centered interaction area. Ordinary storage layout restoration was checked. |
| Mod-free load | A save made with the mod loaded into normal gameplay after disabling FountainControl and restarting. UE4SS itself remained installed. Repeated after adding runtime Inspect components in 0.1.1. |

The indicator uses each actor's actual mesh bounds and original scale. Two
observed rendered baselines were approximately 480.204 and 479.724 cm; the
getter returned approximately 510.204 cm. The mod does not equate those values.

## Controlled live delivery matrix

All 14 cases completed successfully through the actual hopper receive worker,
product visual system and delayed inventory arrival. Accepted cases added one
SilverCoin to the hopper and emptied the corresponding pending throw entry;
rejected cases added none.

| Case | Expected |
|---|---|
| Directly below, z = -100 cm | Accept |
| Same XY and height | Accept |
| Directly above, z = +100 cm | Accept |
| Inside the former exclusion, r = 50 cm, z = 0 | Accept |
| Drop cap 100 cm, z = -100 cm | Accept |
| Drop cap 100 cm, z = -100.01 cm | Reject |
| Drop cap zero, z = -1 cm | Reject |
| Horizontal cap 250 cm, r = 250 cm | Accept |
| Horizontal cap 250 cm, r = 250.01 cm | Reject |
| Horizontal cap 500 cm, r = 500 cm | Accept |
| Default horizontal, r = 800 cm, z = -500 cm | Accept |
| Horizontal cap zero, directly below | Accept |
| Original drop boundary, z = -1000 cm | Accept |
| Beyond original drop, z = -1000.01 cm | Reject |

`tools/game_tests/delivery.lua` temporarily positions a real receiver at the
specified catch point and injects a single item into its native receive path.
It restores the receiver and source settings afterward. This exercises flight
and arrival behavior, including the repaired vertical case, but bypasses the
upstream belt, fountain launch and receiver selection. It is not a complete
automated production-chain test.

## Remaining coverage limits

The native range oracle and controlled live deliveries provide detailed
geometry coverage. Live arrival testing covered hoppers; cauldron, goods,
raw-material and trash receive hooks still need equivalent in-game scenarios.
Multiplayer was not validated. Hanging fountains and other launchers are outside the intended
scope.

Save checksum mismatches now permit recovery in 0.1.4. The host suite checks
repeated changed checksums and an unavailable checksum, warning logging,
unchanged validation of malformed records and defaults for unrecorded keys.
Saving a disposable slot with FountainControl disabled and then restarting
with it enabled was exercised in game. This does not establish SettleKey
stability across future game updates that migrate building identity.

This is an experimental, executable-pinned build rather than a claim of broad
compatibility across game updates or long play sessions. The earlier UE4SS
async callback abort was addressed by moving all polling onto the game thread;
subsequent restarts and integration sessions used that corrected scheduling.

## Interface correction in 0.1.1

The 0.1.0 interface check opened a widget through a development command. It
missed the lack of an ordinary fountain interaction, and used GameLayer instead
of the game’s GameMenu furniture layer. Version 0.1.1 adds a runtime Inspect
component, opens the proper layer through actual keyboard input, and replaces
the generic sliders and plain background with the bank portal’s native style.
The geometry and persistence results above remain applicable; their logic did
not change.

## Blueprint support in 0.1.2

- Host tests passed with AddressSanitizer and UndefinedBehaviorSanitizer:
  metadata round trips, schema/hash/count/index/bounds checks, PNG insertion,
  replacement, CRC corruption, duplicate chunks and truncated/malformed input.
- A two-fountain selection was saved through the real blueprint interface.
  Independent Python parsing verified one `fcRs` chunk, its CRC32 and the
  SHA256 of the unchanged PNG/native payload excluding that chunk.
- Import into a second disposable world restored 700/300 and 350/150 cm limits
  despite deliberately conflicting source IDs set to 100/50 cm. Actual native
  cost-free construction assigned new IDs and adopted both settings. A separate
  restart and ordinary mouse placement through the game UI repeated the same
  collision test and restored both limits.
- A rotated placement restored the expected setting on its successful building;
  the other building was blocked by the available floor/geometry. This is
  partial rotation coverage, not a successful two-building rotated placement.
- Editing the saved blueprint's title and description preserved both entries,
  refreshed the fingerprint and retained exactly one metadata chunk.
- With FountainControl's DLL and scripts disabled, the same PNG entered native
  placement mode and an ordinary mouse click constructed both fountains.
  UE4SS and a temporary Lua-only inspection mailbox remained installed.
- Workshop's native upload path was inspected and passes the existing PNG as
  content without re-encoding. An online publish/download was not tested.

`tools/game_tests/blueprint.lua` exercises actual cost-free construction only
in disposable development worlds. Its input PNG contains the two expected
settings. The per-save persistence and UI code are unchanged by this release.

## Ghost previews in 0.1.3

- Native menu state safely returned an empty preview before world loading.
- Ordinary bulk copy and the actual middle-mouse quick-copy action previewed
  a fountain's 150 cm horizontal cap. Scale and visibility remained correct
  over 100 samples at 10 ms intervals across native preview updates.
- Actual `T` cut/move removed the source actor while its ghost retained the
  150 cm cap through the remembered source settings.
- Importing the two-fountain PNG displayed separate 150 and 300 cm rings.
  Native rotation retained both radii and visibility. A further 100 samples
  at 10 ms intervals found both rings stable across native preview updates.
- The same native PNG without mod metadata displayed both original rings
  (about 480.204 cm), despite conflicting destination source IDs.
- A zero cap collapsed the ghost ring. 500 cm and Default restored its native
  radius. Cancellation cleared preview context and the separate baseline cache.
- No zero-ID fountain entered the Lua settings or native facility/save maps.
- Host Lua tests cover independent zero-ID ghosts, repeated updates without
  cumulative shrinkage, zero/Default transitions, cancellation and reuse.

`tools/game_tests/preview.lua` reads active ghosts in disposable development
worlds and checks their actual mesh radii, visibility and absent save settings.
An initial prototype called the game's state-name getter before a state
existed and crashed at the menu. The final bridge uses serial-checked weak
resolution and was restarted and validated at the menu and in gameplay.

## Clean installation with UE4SS 1161 in 0.1.5

Followed the README's installation steps on 2026-10-07, starting with a Win64
directory containing no UE4SS installation:

- Extracted the supplied standard `UE4SS_v3.0.1-1161-g6eb3d9bc.zip` beside the
  game executable, then extracted the FountainControl ZIP and copied its
  folder into `ue4ss/Mods/`.
- Left `UE4SS-settings.ini`, `mods.txt` and `mods.json` byte-for-byte identical
  to the archive originals. No custom signatures were installed; the engine
  version overrides stayed empty. The existing Proton `dwmapi` DLL override
  was used.
- UE4SS logged engine version 5.7 and Shipping configuration autodetection.
  Both the DLL and Lua mod started through the included `enabled.txt`.
  FountainControl verified the game executable and enabled its native hooks.
- Loaded `FountainControl_Recovery_Dev/SaveGame0` through the normal game menus.
  A fountain advertised View, and pressing E opened the styled controls.
  Mouse input set 3.5 m drop and 1.5 m horizontal; the ring shrank, and both
  values remained after Escape and reopening with E. No development commands
  or helper mods were used.
- Closed the game and verified all 13 original-world save hashes were unchanged.

The supplied archive's SHA256 is
`938dc9901e6452cad3120280681c93a00ae12df2b259668815a150e221a35563`.
Its DLL startup banner reports `v3.0.1 Beta #0 - Git SHA #5418fa4e`; the
installed DLL was verified byte-for-byte against the archive. The archive
filename is retained above to identify the tested download precisely.

This check covers clean installation and normal fountain interaction on the
new loader. The full geometry, delivery and blueprint matrices above were
performed on the earlier UE4SS build.


## 0.1 m slider increments in 0.1.6

Validated on 2026-10-07 with the same stock UE4SS 1161 installation, using
a fresh disposable `FountainControl_Steps_Dev` copy of the development world.
Temporary development commands were enabled for inspection and then disabled.

- Opened the fountain with E. Mouse input selected adjacent 0.1 m positions:
  3.5 to 3.4 m drop and 1.5 to 1.6 m horizontal. Both labels and stored
  limits reflected the finer values.
- Setting the actual sliders to their upper positions produced 10.0 m drop,
  5.0 m horizontal and then Default at the final horizontal position.
- Saved through the normal game interface. Independent Python checks found
  340/160 cm in the companion and a matching native-save SHA256.
- Closed and restarted the game, loaded the same slot, and opened the fountain
  again with E. The interface restored 3.4/1.6 m and the measured ring radius
  was 160.000 cm. All 13 original-world save hashes stayed unchanged.
- Host Lua tests cover fine values, old 0.5 m values, checksum recovery,
  rounding, bounds, Default and native clone adoption. Existing ghost-preview
  lifecycle checks also pass.
- Native blueprint codec tests pass with address/undefined-behavior sanitizers.
  The round-trip fixture includes both 350/150 and 340/160 cm settings;
  malformed values, CRC validation and unchanged native PNG payload checks
  still pass. The blueprint import/Workshop matrices above were not repeated.

The save companion and PNG metadata schemas remain at version 1. Existing
0.5 m settings remain valid; trajectory and range geometry are unchanged.


## Cloud-synced save companions in 0.1.7

Before this change, draradech reported that the native Windows smoke test and
the final 0.1.6 integration pass succeeded. They also confirmed that Steam
syncs `.sav` files in a SaveGames subfolder and that the game ignores them.
These are user-reported checks; the earlier automated results remain above.

The new location was validated on 2026-10-07 under Proton with the same stock
UE4SS 1161 installation, using a fresh `FountainControl_Cloud_Dev` world:

- Loaded a native save without a settings directory and verified defaults.
  Set fountain 73598 to 340/160 cm and saved through the normal game interface.
  The mod created `FountainControl/SaveGame0.sav` in the world folder.
- Independently parsed its schema 1 JSON and verified that its fingerprint
  matched the native `SaveGame0.sav` in the parent folder. No legacy-path
  companion was created, and the atomic-write temporary file was gone.
- Changed the limits to 330/170 cm and saved the same slot again. The existing
  companion was replaced with the updated values and matching fingerprint.
- After exiting, Steam's cloud log explicitly reported successful uploads of
  both the native save and `FountainControl/SaveGame0.sav`, followed by an
  overall successful upload result.
- Closed and restarted the game, then loaded the same slot. The nested
  companion restored 330/170 cm, and the measured ring radius was 170.000 cm.
- Host Lua tests pass for the new path, native-save fingerprinting, Windows
  and mixed separators, record validation and recovery. Existing setter and
  ghost-preview tests also pass.
- All files present in the user's save directory before this check retained
  their original contents. Temporary development commands were disabled again.

This check verifies the new writer, replacement, reader and Steam upload.
A second-machine download of this newly generated companion was not repeated;
draradech's subfolder synchronization check is recorded above.

## Standalone maintainer handoff on 2026-10-10

This change adds documentation/evidence/research tools, and removes historical
world-ID assumptions from the live test drivers. Mod runtime code, version,
geometry and persistence format are unchanged. No game launch, player save or
installed mod/configuration change was needed for this handoff.

- Host state/ghost suites passed; the native PNG codec passed with address and
  undefined-behavior sanitizers. The two included real PNG exports passed CRC,
  canonical fingerprint, embedded settings and unchanged-native-tail checks.
- The repo's own Python environment reproduced both historical 10,000-point
  upright/hanging range JSON reports exactly and recreated reference disassembly
  from the fingerprint-matched executable. The 10,080-point native/mod solver
  comparison again passed, including 250 repaired trajectories.
- Python tools compiled and all ten shipped/support Lua scripts passed syntax
  compilation. Relative Markdown links resolved.
- A temporary copy containing only this repo's tracked/new files, without parent
  research/dumps or the original ignored runtime fixtures, passed the host Lua,
  real PNG fixture and reference-disassembly tools. Dependencies were supplied
  by this repo's own environment, not the parent research environment.

The generalized live delivery/blueprint drivers and the new read-only inventory/
template probes were syntax-checked, not rerun in a running game in this change.
Their fresh-world setup and coverage limits are documented in testing.md. The
previous recorded integration results remain historical results on their listed
mod/loader versions, rather than claims of a new full integration pass.
