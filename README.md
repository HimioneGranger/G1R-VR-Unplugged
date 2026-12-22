<p align="center">
  <img src="assets/G1R-Deluxe-VR-Unplugged.png" alt="G1R Deluxe VR Unplugged" width="540">
</p>

# G1R VR Unplugged

Play FireRed and LeafGreen in standalone VR. Import your own game file, choose a save and launch from inside the headset. Once installed, the Quest app runs without a gaming PC.

[Releases and downloads](https://github.com/HimioneGranger/G1R-VR-Unplugged/releases) · [Report an issue](https://github.com/HimioneGranger/G1R-VR-Unplugged/issues)

## Choose your download

| Headset | Download | Test status |
| --- | --- | --- |
| Meta Quest | `FireRed-0.9.1-3368-Quest-Launcher-RC2.apk` | Launcher test passed on Quest 3 |
| Steam Frame **(Experimental)** | `FRLG-Frame-3330-Launcher-RC2.1-Experimental.zip` | Requires the original Steam Frame 3330 tester kit. Headset testing pending |

Use your own supported ROM. Back up your saves before updating. Download `SHA256SUMS.txt` from the same release to verify the package. GitHub’s automatic source archives contain repository files and cannot be installed on a headset.

## Meta Quest

1. Sideload the signed APK using your usual Quest installation tool. If you already have **FRLG Lab**, choose an in-place update. Stop if the installer asks to uninstall the app.
2. Open **FRLG Lab** from the headset’s app library. Check **Unknown Sources** if you don’t see it.
3. Point either controller at **Import ROM** and select your game file. Let the first import finish. If your game is already listed, select it directly.
4. Choose a save or start a new game. When you return to the launcher, the controller pointers should appear without a second mouse arrow.

**Upgrading from 3367?** Build 3368 keeps the same app identity, `com.theboisclub.pokemonred.gen3lab`. The launcher footer still says RC2. Check Android’s version code to confirm build 3368.

## Steam Frame (Experimental)

This is a launcher update for the original **3330** kit. It keeps the existing game payload, Steam entry and save profile. You need Python 3 and a writable copy of the kit.

### Install or update

1. Close the game. If you installed RC1 or RC2, run that version’s `update.py --restore` first. Keep the old update folder until restoration succeeds.
2. Extract the new ZIP so `LauncherRC21` sits beside `PLAY.sh`.
3. Open a terminal in the folder containing `PLAY.sh` and verify the kit.

```sh
python3 LauncherRC21/update.py --check
```

If verification fails, stop. Check that you have the complete, unmodified 3330 kit. Leave your profile and saves in place.

4. After verification succeeds, apply the update.

```sh
python3 LauncherRC21/update.py
```

5. Launch from the existing Steam entry. If the dashboard stays open, select **Resume**. Look for **Launcher RC2.1**. Aim at the panel to see the controller ray and dot. When navigating with the stick alone, a small dot marks the selection point.

### Restore the original launcher

Close the game and run this command from the folder containing `PLAY.sh`.

```sh
python3 LauncherRC21/update.py --restore
```

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Quest reports an installation conflict | Confirm the installed app and signing identity before changing anything. Keep the existing app and data. |
| Steam Frame opens to the dashboard | Try **Resume** once. Note whether the launcher appears and whether input returns. |
| Steam Frame stops during startup | Find the matching `game-*.log` in `~/.local/share/FireRedVoxelFrameLab/logs/`. Look for `[launcher] XR ready` and `[launcher] XR focused`. |
| A save is missing | Check the selected game and profile. Avoid starting a new game in that slot or clearing app data. |

When reporting a problem, include your headset, build, last visible screen and steps to reproduce it. Remove personal information from logs. Never attach ROMs or personal saves.

## Credits

Built on [Gen1Recomp](https://github.com/bryanthaboi/gen1recomp) with launcher changes from [G1R main at be8cad3](https://github.com/bryanthaboi/gen1recomp/commit/be8cad3636df7e897daac3a1272b989f97c76e59). Retain the original kit’s licenses and third-party notices. This is an unofficial community project.
