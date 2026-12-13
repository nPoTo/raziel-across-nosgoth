# Raziel Across Nosgoth R139

Nosgoth Atlas adds 2D and 3D regional maps and a live minimap. The minimap follows Raziel and shows connected passages. It works with F10 on or off while the in-game Compass setting is enabled.

FRAME RATE
The installed mod limits rendering to 144 FPS, including menus and F10 Off. Slower frames and V-Sync are left intact.

REQUIRES
Windows 10/11 x64, Soul Reaver 1 & 2 Remastered, and Defiance Remastered.
Keep both games installed. Defiance does not need to run.

INSTALL OR UPDATE
1. Close both games.
2. Extract Raziel-R139-Installer.zip and run Raziel R139 Setup.exe.
3. Choose your Soul Reaver and Defiance installation folders. Click Next, Install, Finish.
4. Start SR1 through Steam, SRX.exe or your shortcut, load a save and press F10.
   Allow the first resource loading to finish. F7 opens the guide and Combo controls.

MAIN BUTTONS
F10 — mod On/Off. F7 — guide. F6 — Reaver On/Off.
F9 — save your current powers, HP and mana, then grant everything. Press again to restore.
Attack — X / left click. Lift or air slam — Y / right click.
Lock — hold LB / Shift. Dodge — direction + LB + A / direction + Shift + Space.
Precise telekinesis (mod On): click middle mouse / R3 to aim, move mouse / right stick, click again to shoot.
Telekinesis — B / F. Feed or finish a stunned enemy — RB / E.
Change sword — D-pad Left/Right / Z and X. Glyph menu — View / Tab.
Quick realm shift — D-pad Down, release, then A. Use a portal to return to Material.
Original Debug — F10 Off, release buttons, then B + X / E + left click.

STORY AND SWORDS
You can fight the first Kain unarmed. F6 gives or removes the Reaver.
Glyphs unlock swords: Force = Dark, Stone = Earth, Water = Water,
Sound = Wind, Fire = Fire, Sunlight = Light. All seven Glyphs unlock Spirit.
Standard swords deal 500 + 300 per unlocked elemental form, up to 2,300.
Spirit deals 5,000. One measured SR1 Sluagh has 6,144 HP; one Ronin variant has 15,360.
Variants, regeneration and special vulnerability rules affect the number of hits.
During the new first Kain fight, damage uses its own rules. Normal sword hits take
1–2% of his total HP, fists 5–7%, and Spirit 10%. Damaging Glyphs take up to 10%
and cannot finish him; Force pushes him away. Raziel gets 500,000 internal HP for
this encounter while keeping the usual spiral size. His pre-door status returns
before the ending scene. Load a save before the door to test the complete sequence.

AUTOMATIC UPDATES
Starting SR1 checks GitHub in the background. No new version means no popup.
Choose Yes to download, watch the progress bar, then Yes to install.
Save first. Install Yes closes the games. Success shows DONE, the version and Finish.
Existing installations can update from the offer shown when SR1 starts online.

UNINSTALL
Close both games. In the SR1 folder open RazielR60 and run Uninstall R60.exe.
It restores the files backed up during installation. Saves are preserved.

Public test release. Full campaign coverage is still being tested. Mod source is GPL-3.0-or-later and is included as SOURCE.zip.
Downloads and updates: https://github.com/nPoTo/raziel-across-nosgoth/releases

NOSGOTH ATLAS
Nosgoth Atlas adds 2D and 3D regional maps and a live minimap. The minimap follows Raziel and shows connected passages. It works with F10 on or off while the in-game Compass setting is enabled.
Open or close the world map with M or by clicking the left stick (L3). Highlight a region and press A or Enter to open its detailed map.
Press Y or V to switch between 2D and 3D. Move the view with the left stick or arrow keys. Rotate and tilt in 3D with the right stick or IJKL.
Zoom with RT/LT or +/−. Both views start on Raziel’s floor in his region. Select a different floor with D-pad Up/Down or Page Up/Page Down. The selected floor is bright, and the other floors are dimmed. Your selection carries over when you switch between 2D and 3D.
In 3D Cutaway, short walls define the tunnels. Amber marks show grates and pink dashes mark steep drop edges. The gold marker is Raziel and the blue diamonds mark passages.





## R135–R136

- Added precise telekinesis with middle mouse or R3. Click once to aim, move the mouse or right stick, then click again to fire.
- Fixed the map opening from the aiming click. Use M or L3 for the map.


## R137–R138

- Added a 144 FPS limit, including menus and F10 Off. It works as part of the installed mod without a driver profile.
- Added a fix for reported unwanted flight after picking up or fighting with two-handed weapons.
- Improved door interaction from both sides.

The creator confirmed the frame cap. The physical-weapon and door fixes passed focused regression checks; their original in-game scenarios still need confirmation. Full campaign coverage is still being tested.


## R139

- Removed repeated parameter lookups when drawing the Reaver and its effects.
- Keeps the R138 144 FPS limit and the physical-weapon and door fixes.

This is a small rendering cleanup. A fix for the reported large FPS drop after activation has not yet been confirmed.
