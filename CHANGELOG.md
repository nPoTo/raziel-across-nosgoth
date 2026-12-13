# Changes by version

## R139

- Removed repeated parameter lookups when drawing the Reaver and its effects.
- Keeps the R138 144 FPS limit and the physical-weapon and door fixes.

This is a small rendering cleanup. A fix for the reported large FPS drop after activation has not yet been confirmed.

## R137–R138

- Added a 144 FPS limit, including menus and F10 Off. It works as part of the installed mod without a driver profile.
- Added a fix for reported unwanted flight after picking up or fighting with two-handed weapons.
- Improved door interaction from both sides.

## R135–R136

- Added precise telekinesis with middle mouse or R3. Click once to aim, move the mouse or right stick, then click again to fire.
- Fixed the map opening from the aiming click. Use M or L3 for the map.

## R134

- Fixed a startup issue that could leave F10 stuck at “Loading Resources / Activation Queued” after choosing Soul Reaver 1 from the game menu.

## R133

- See tunnels and short walls in the new 3D Cutaway, with amber grate markers and pink dashed drop edges.
- See all floors in both 2D and 3D. The floor in focus is bright and the others stay dimmed.
- Both views open on Raziel’s floor in his region. Switch floors with D-pad Up/Down or Page Up/Page Down. The selection carries over when switching views.

## R128

- Switch between clearer 2D and rotatable 3D regional maps.
- Zoom with the controller triggers. Opening a region plays the original map sound. Esc is available to the game.
- The minimap works with the mod on or off when Compass is enabled.
- The minimap reaches farther, draws smoother edges and keeps ramps visible as they change elevation. It refreshes more often as you move.

## R121

- A opens the selected region’s detailed Atlas map. Enter also works.
- Use the left stick to move the detailed map and D-pad Up/Down to change height.

## R119

- Added Nosgoth Atlas with detailed region maps and a minimap that previews connected rooms.
- F10 switches the minimap with the mod. Turning the mod off restores the original compass.

## R117–R118

- Improved returning to an unfinished Kain fight and hiding the Ronin used underneath his model.
- Kain waits for the opening scene to finish or be skipped before fighting.
- Scene transitions clear his pending attacks and keep his remaining health for the fight.

## R79 → R116

- Added the new first Kain boss fight, using original Defiance AI decisions with SR1 movement and hits.
- Kain has a health bar, fast combos, telekinesis, charged sword attacks and a charged beam.
- The fight starts after the original opening scene. Kain is visible in the ending scene, and the story continues.
- You can fight Kain with fists or any unlocked Reaver. He keeps his remaining HP when you return after death.
- Balanced Kain's damage rules and gave Raziel the same internal HP capacity for this fight.
- Fixed the full Spectral transition after death and improved recovery after aerial hits.
- Fixed F9 restoring the saved powers, HP and mana, and the pre-fight status returning at the end.
- Improved the coloured Reaver glow and charged coil along Raziel's arm. Reaver sounds are 20% quieter.

## R79

- Added built-in update checks, download progress and optional installation from GitHub.
- F9 fills maximum HP and mana; a second press restores the saved values.
- F7 is preloaded and opens above the game without a separate taskbar entry.
- Shortened the README and added Glyph unlocks, damage and enemy HP examples.

## R78 — local experiment, reverted

- Tried a different wrist and finger pose. It was not published; R79 keeps the R77 hand.

## R77

- Added a larger final step to help the last thrust reach a retreating enemy.
- Restored the transferred hand pose.
- Added bright electrical cores, a small coil inside the meter and glowing skull eyes at full charge.

## R76

- Improved thrust aiming and short follow steps.
- Full charge colours the complete eye surface.
- Hits on stunned enemies give half the normal sword charge.

## R75

- Sword trails and switching flashes now match the blade colour.
- Added a Combo controls panel to F7, side openers and directional Stasis Field.
- Fixed mixed-button jump release and flashes while the sword is hidden.

## R74

- Adjusted the trail and form-switch flash to avoid washing the sword colour out to white.

## R73

- Added a coloured trail when swinging the Reaver and a flash when changing sword forms.
- Added coloured light on Raziel and nearby surfaces. Full charge smoothly doubles the new lighting brightness.
- Lighting appearance still needs wider gameplay confirmation.

## R72

- Improved releasing target lock, including after interactions and aerial attacks.
- Added the new English F7 Field Guide layout with current controls and damage values.

## R71

- Corrected how Reaver contacts are sent to the first Kain encounter. Original vulnerability rules still apply. Full fight progress remains unverified.
- Rotated every sword symbol90 degrees anticlockwise.

## R70

- F6 now switches the base Reaver On and Off.
- Fixed opening the original Debug menu with B+X or E+left click while the mod is Off.
- Added contact support for Kain in the throne room and checked the Zephon contact rules.

## R69

- Doors, levers, valves and covers get the original game controls before attack controls.
- Fixed a check that could stop a normal ground strike from reaching the Cathedral bell.
- After an interaction finishes, the mod can return to movement and combat.
- The arena and enemy-summoning shortcuts remain removed.
- The latest mechanism and bell changes still need full gameplay confirmation.

## R68

- Added a first fix for doors blocked by attack controls.
- Removed the optional arena and enemy-summoning shortcuts.
- Test logs showed the mod returning to movement after five interactions. Lever and cover support needed more work.

## R67

- Changed Y/right click with a carried physical weapon to use the original aim, throw and finisher controls.
- Included the experimental arena from R66. It was later removed in R68.

## R66 — local test build

- Added an experimental battle arena with two enemies from each of nine non-boss groups.
- Fixed shared animation loading during enemy creation. The arena was not fully verified and was later removed.

## R65

- Updated F6 to grant the base Soul Reaver correctly.
- Updated F9 to switch the all-powers preset safely and show the result.
- Corrected the instructions for opening the original Debug menu.

## R64

- Updated the exhausted-enemy presentation after aerial attacks.
- Removed the HP/damage test popup.
- Added a standalone newcomer guide and an English-only installer.
