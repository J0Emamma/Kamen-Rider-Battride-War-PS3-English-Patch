# Kamen-Rider-Battride-War-PS3-English-Patch
<img width="2560" height="1440" alt="Screenshot 2026-12-10 003543" src="https://github.com/user-attachments/assets/8372c0ac-004d-4393-a316-adeff84d5327" />
<img width="2560" height="1440" alt="Screenshot 2026-12-10 003430" src="https://github.com/user-attachments/assets/8ec64832-9588-4bc6-bfd4-55e91c23d2cc" />
<img width="2560" height="1440" alt="Screenshot 2026-12-10 003409" src="https://github.com/user-attachments/assets/e9bb63b3-9b25-4e04-90fd-f7e81bcad701" />
<img width="2560" height="1440" alt="Screenshot 2026-12-10 003242" src="https://github.com/user-attachments/assets/87a4a6fd-1740-43e8-a35d-72a66d949347" />

Kamen Rider Battride War Sousei Memorial TV Sound Edition, BLJS10324, update 1.04.
This is a patch: it contains only the changes, so it needs your own copy of the game.

WHAT'S TRANSLATED
- All menu, mission, story and dialogue text
- Menu and in-battle graphics: mission titles, "Defeated!", item pop-ups, buttons, results
- Text built into the game program (result screen, prompts, HUD) via an RPCS3 game patch
- English subtitles for 42 cutscenes

YOU NEED
- Windows PC with RPCS3
- The game as a FOLDER (one that contains PS3_GAME). If you have an .iso, extract it
  to a folder with 7-Zip first.
- REQUIRED: update 1.04 installed in RPCS3 (File > Install Packages/Raps/Edats with the
  update .pkg). The installer stops if 1.04 is not found.
- DLC is optional and supported. Install any DLC BEFORE running install.bat. If you add
  DLC later, run uninstall.bat, install the DLC, then run install.bat again.

INSTALL
1. Extract this zip anywhere.
2. Double-click install.bat.
3. Pick your game folder (the one containing PS3_GAME), then RPCS3's
   dev_hdd0\game\BLJS10324 folder (picking the RPCS3 folder also works).
4. Close RPCS3. Copy imported_patch.yml into RPCS3's "patches" folder (next to
   patch.yml). If an imported_patch.yml is already there, don't replace it - instead
   paste this file's lines from line 3 down onto the end of the existing one.
   Then right-click the game > Manage Game Patches, tick "English Translation", Save.
   Never put it in patch.yml - RPCS3 overwrites that file.

The installer checks every file before changing it, backs up originals to
<game folder>\KRBWG_English_backup, and is safe to run again.
uninstall.bat puts everything back to Japanese.

Without DLC, a few DLC-only files are listed as "not needed" - that is normal.
If files are reported as "skipped", they don't match any known original (often because
an older version of this patch was copied over them). Reinstall update 1.04 and your
DLC, then run install.bat again. If it still skips files, please report the list in
skipped.txt.

HANDHELDS / ANDROID (TESTED ONLY ON ARMSX3)
Install on a PC first, then copy both patched folders to the device: the game folder
and dev_hdd0\game\BLJS10324. Add the .yml patch in the emulator's patch settings or import it.
Use the game as a folder, not an .iso.

CREDITS
- English translation: vrieza - Kamen Rider Battride War Genesis English Patch (PS4),
  https://github.com/vrieza/kamen-rider-battride-war-genesis-english-patch
  Translation text and redrawn labels licensed CC BY-NC-SA 4.0. This port adapts that
  work to the PS3. Redrawn labels use the Roboto font (SIL Open Font License 1.1).
- Cutscene subtitles: irxd - Battride War Genesis PS Vita English patch,
  https://github.com/irxd/battride-vita-en
  Remaining lines translated for this port.
- PS3 port, textures, item pop-ups and cutscene subtitling: this project.
- xdelta3 (tools\xdelta3.exe) by Joshua MacDonald, GPL; source at
  https://github.com/jmacd/xdelta-gpl

LICENSE
CC BY-NC-SA 4.0: free to share and adapt with credit, non-commercial only, and
adaptations must use the same license. Never distribute game files or patched games.
