# G1R VR Unplugged

Standalone VR launcher testing for Meta Quest and Steam Frame. This repository hosts launcher builds and setup instructions.

| Platform | Package | Requirements |
| --- | --- | --- |
| Meta Quest | Signed Android APK | A compatible headset and your own supported game files |
| Steam Frame **(Experimental)** | Launcher update ZIP | The complete original Steam Frame 3330 tester kit |

## Before you install

Back up your saves. Check the package name, build number and SHA-256 against the release notes. Never uninstall an existing app to work around an update error.

### Meta Quest

Install the APK over the matching FRLG Lab app. Open FRLG Lab, point at the launcher with either controller and select your game. For a new profile, use **Import ROM** and select your own supported game file.

### Steam Frame (Experimental)

Close the game. Extract the update next to PLAY.sh. In that folder, verify and apply the update.

```sh
python3 LauncherRC2/update.py --check
python3 LauncherRC2/update.py
```

Stop if the check reports a mismatch. Launch through your existing Steam entry. If the dashboard stays open, choose **Resume**. To undo this update, close the game and run `python3 LauncherRC2/update.py --restore`.

## Reporting issues

Include the build, headset model, steps to reproduce and last visible screen. For Steam Frame, mention whether Resume worked. Review any log excerpts for personal data. Do not attach game files or saves.

## Credits

Based on [Gen1Recomp](https://github.com/bryanthaboi/gen1recomp). See the included notices for upstream and third-party credits. This is an unofficial project.
