# Standalone release checks

The workflow has read-only repository access and cannot publish. A blank tag runs the policy tests. A public tag checks the downloaded release. GitHub limits [draft listings](https://docs.github.com/en/rest/releases/releases#list-releases) to users with push access.

1. Build from the latest reviewed upstream version. Record permission for launcher redistribution, retain notices and attribution, and review the platform sources. Test with isolated profiles and state any hardware limitations.
2. Inspect both packages recursively. Reject bundled mods, alternate runtime roots, private builds, game files, saves and credentials. Verify Quest identity, signer and build number, plus the standalone Frame runtime and Steam setup.
3. Pin the reviewed filenames and SHA-256 values for the APK, standalone ZIP and SHA256SUMS.txt in the workflow. Review the engine version and license hash. Never derive approvals from uploaded assets.
4. Create a new draft targeting main. Mark Steam Frame (Experimental) in the title and body. Never reuse the withdrawn release. From an authorized local session, download and verify all three draft assets against their approved bytes. Recheck the draft immediately before publishing.
5. After publishing, run [Launcher safety checks](https://github.com/HimioneGranger/G1R-VR-Unplugged/actions/workflows/release.yml) on main with the exact public tag. Verify public download access and the published checksum list.
