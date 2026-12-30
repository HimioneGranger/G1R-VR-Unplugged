<p align="center">
  <img src="assets/G1R-Deluxe-VR-Unplugged.png" alt="G1R Deluxe VR Unplugged" width="540">
</p>

# G1R VR Unplugged

[Download the standalone launchers](https://github.com/HimioneGranger/G1R-VR-Unplugged/releases/latest) · [Report an issue](https://github.com/HimioneGranger/G1R-VR-Unplugged/issues)

Both standalone launchers use [Gen1Recomp 0.4.27](https://github.com/bryanthaboi/gen1recomp/releases/tag/v0.4.27). Bring your own supported game file. These downloads contain no ROMs, saves or bundled mods. Games run on a virtual screen. Back up your saves before installing.

**New in 0.4.27** — SoulSilver, Black and White join HeartGold in the launcher. All four DS games are in beta. See the [upstream notes](https://github.com/bryanthaboi/gen1recomp/releases/tag/v0.4.27) for supported English versions and file sizes.

**Updating from the previous standalone release?** On Quest, install over build 3375 without uninstalling. On Frame, extract RC4 into a fresh folder and rerun Steam setup to point the existing entry to the new location. Both ports keep their previous standalone profile names.

### Meta Quest

Download `FireRed-0.4.27-3376-Quest-Launcher-Clean.apk` and sideload the APK. Open **G1R VR Launcher** under **Unknown Sources** and choose **Import ROM**. This app has a separate identity from FRLG Lab. Keep the old app and its data. Saves and settings do not migrate automatically. Stop if asked to uninstall. The APK uses the project's Android debug signing certificate.

### Steam Frame (Experimental)

Download `G1R-Frame-Standalone-0.4.27-RC4-Experimental.zip`. This is a complete package with the ARM64 LÖVE runtime and OpenXR bridge. No tester kit or previous patch is required.

1. Extract the ZIP into a new writable folder in your home directory. Keep the folder in place.
2. With Steam running and Devkit support enabled, open a terminal in `G1R-Frame` and run `bash INSTALL-TO-STEAM.sh`. Python 3 is required.
3. Start **Devkit Game: G1RVRLauncher**. Allow Steam to install Steam Linux Runtime 4.0 for ARM64 if prompted. Choose **Resume** if the dashboard stays open.
4. Select **Import ROM** with the controller ray and trigger, or use the stick and A. The standalone profile lives under `~/.local/share/G1RVRLauncher`. Older tester profiles remain separate.

### Verification and testing

Verify downloads with `SHA256SUMS.txt`. The automatic GitHub source archives contain repository files. Download the APK or the Frame ZIP for installation. Both packages passed desktop startup tests, including simulated Frame navigation. Physical headset startup, real imports, saves and gameplay remain unverified on this release. Get future VR updates from this repository.

Based on the Pokemon Gen 1 Recompilation Project by BOIS CLUB GAMES, LLC (https://github.com/bryanthaboi/gen1recomp)

This is a community VR port. The modified Lua sources and license are inside `assets/game.love` in the APK and `G1R-Frame/game/launcher.dat` in the ZIP. Both payloads use ZIP format. See [upstream license and launcher terms](https://github.com/bryanthaboi/gen1recomp/blob/v0.4.27/LICENSE.MD).

When reporting a problem, include the headset, build number, last screen and steps to reproduce it. Remove personal details from logs and never attach ROMs or saves.

