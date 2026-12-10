# Kamen Rider Battride War Genesis (PS3) - English Patch

<img width="2560" height="1440" alt="Title screen" src="https://github.com/user-attachments/assets/83645096-e5f6-4251-a259-e02bd46c330a" />

**Kamen Rider Battride War Sousei Memorial TV Sound Edition** (BLJS10324), update 1.04.

This is a patch: it contains only the changes, so it needs your own copy of the game.

> **Disclosure:** AI was used in making this patch.

## What's translated
- All menu, mission, story and dialogue text
- Menu and in-battle graphics: mission titles, "Defeated!", item pop-ups, buttons, results
- Text built into the game program (result screen, prompts, HUD) via an RPCS3 game patch
- English subtitles for 42 cutscenes

## You need
- Windows PC with RPCS3
- The game as a **folder** (one that contains `PS3_GAME`). If you have an .iso, extract it to a folder with 7-Zip first.
- **Required:** update 1.04 installed in RPCS3 (File > Install Packages/Raps/Edats with the update .pkg). The installer stops if 1.04 is not found.
- DLC is optional and supported. Install any DLC **before** running `install.bat`. If you add DLC later, run `uninstall.bat`, install the DLC, then run `install.bat` again.

## Install
1. Extract the zip anywhere.
2. Double-click `install.bat`.
3. Pick your game folder (the one containing `PS3_GAME`), then RPCS3's `dev_hdd0\game\BLJS10324` folder (picking the RPCS3 folder also works).
4. Close RPCS3. Copy `imported_patch.yml` into RPCS3's `patches` folder (next to `patch.yml`).
   If an `imported_patch.yml` is already there, don't replace it. Instead, paste this file's lines from line 3 down onto the end of the existing one.
   Then right-click the game > **Manage Game Patches**, tick **English Translation**, and Save.
   Never put it in `patch.yml`, because RPCS3 overwrites that file.

The installer checks every file before changing it, backs up originals to `<game folder>\KRBWG_English_backup`, and is safe to run again.
`uninstall.bat` puts everything back to Japanese.

### Troubleshooting
- Without DLC, a few DLC-only files are listed as "not needed". That is normal.
- If files are reported as "skipped", they don't match any known original (often because an older version of this patch was copied over them). Reinstall update 1.04 and your DLC, then run `install.bat` again. If it still skips files, please report the list in `skipped.txt`.

## Handhelds / Android (tested only on ARMSX3)
Install on a PC first, then copy both patched folders to the device: the game folder and `dev_hdd0\game\BLJS10324`.
Add the .yml patch in the emulator's patch settings or import it.
Use the game as a folder, not an .iso.

## Screenshots
Single frames from the patched game running in RPCS3, not a full playthrough.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/01408bcc-5ed4-430e-8816-7bf20fa7d768" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/6b8d216a-e5e0-469b-9fa9-82a9ce4ec940" width="100%"></td>
  </tr>
  <tr>
    <td align="center">Cutscene</td>
    <td align="center">Pause menu</td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/048412fa-9a2f-4543-ac43-1f1c69d8732b" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/0bc7414a-bb0b-42cd-9eb3-0a46593e55af" width="100%"></td>
  </tr>
  <tr>
    <td align="center">Rider select</td>
    <td align="center">Gameplay</td>
  </tr>
</table>

## Credits
- **English translation:** [vrieza](https://github.com/vrieza/kamen-rider-battride-war-genesis-english-patch) - Kamen Rider Battride War Genesis English Patch (PS4). Translation text and redrawn labels licensed CC BY-NC-SA 4.0. This port adapts that work to the PS3. Redrawn labels use the Roboto font (SIL Open Font License 1.1).
- **Cutscene subtitles:** [irxd](https://github.com/irxd/battride-vita-en) - Battride War Genesis PS Vita English patch. Remaining lines translated for this port.
- **PS3 port, textures, item pop-ups and cutscene subtitling:** this project.
- **xdelta3** (`tools\xdelta3.exe`) by Joshua MacDonald, GPL. Source: https://github.com/jmacd/xdelta-gpl

## License
CC BY-NC-SA 4.0: free to share and adapt with credit, non-commercial only, and adaptations must use the same license.
**Never distribute game files or patched games.**
