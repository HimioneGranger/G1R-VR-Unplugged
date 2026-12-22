# Launcher release checklist

Open [Launcher releases](https://github.com/HimioneGranger/G1R-VR-Unplugged/actions/workflows/release.yml) and select **Run workflow** on `main`. Use **verify** with a blank tag to check the newest public release. Changes to the workflow on main also run this check.

## Prepare a new pair

1. Test the signed Quest build and the Frame update. Record hardware results and outstanding tests separately. Back up saves and test upgrades on disposable profiles.
2. [Create a draft](https://github.com/HimioneGranger/G1R-VR-Unplugged/releases/new) targeting main with a unique new version tag. Include **Steam Frame (Experimental)** in both the title and notes. Document the original 3330 kit requirement and restore instructions.
3. Attach only the tested APK and update ZIP. Use the naming patterns below, adjusting the version and build numbers. An unchanged package can be reused with its original filename. Keep keys, ROMs, saves and diagnostic builds out of releases.

   - `FireRed-0.9.1-3368-Quest-Launcher-RC2.apk`
   - `FRLG-Frame-3330-Launcher-RC2.1-Experimental.zip`

4. Save the draft. Run **prepare** with the exact tag. Compare both SHA-256 values in the job summary with the original local files. If you replace either attachment, remove the stale SHA256SUMS.txt from the draft and prepare again.
5. Review the draft and test results. Run **publish** with that tag to recheck and publish as a prerelease. Keep the draft unchanged while the run is active. Check the public downloads and update the README for the new versions.

The workflow checks prebuilt files. It does not compile, sign, install or execute either launcher. Keep the original release available for recovery. For Frame use the installed update's restore command before switching versions. Never uninstall Quest to force a downgrade.
