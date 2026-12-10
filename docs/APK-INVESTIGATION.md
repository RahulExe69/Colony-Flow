# Colony Flow APK Investigation — Session Handoff

**Updated:** 2026-12-10  
**Repository:** https://github.com/RahulExe69/Colony-Flow  
**Release assets:** https://github.com/RahulExe69/Colony-Flow/releases/tag/Apks

## Project goal

Compare the original and modded 1.0.58 packages to understand the offline coin/booster change, then investigate a clean implementation on the newer original 1.0.94 build. Use the original package as the base. Do not import the third-party mod's complete native injection payload or bypass licensing, IAP, attestation or integrity checks.

## Detailed research

**Read [IL2CPP-RESEARCH-1.0.58-to-1.0.94.md](./IL2CPP-RESEARCH-1.0.58-to-1.0.94.md) first.** It contains the full matched comparison, relevant class and method tokens, DEX/native-library differences, security observations, current blockers and next-step checklist.

## Verified assets

### Original 1.0.58 reference XAPK
- Asset ID: `859529999`
- SHA-256: `8d83afc7423eeb00ab6a55bff37b96560e52bc9f7f0e72664c56657f43135e3d`
- File: `Colony-Flow-1-0-58_Uptodown.xapk`
- Internal manifest: package `com.abi.colony.flow`, versionName `1.0.58`, versionCode `158`.

### Modded 1.0.58 APK
- Asset ID: `859473709`
- SHA-256: `077e65ff43df3b221d96e79a552176a245cb79cbf3d41daa22e1ca021bb1e235`
- File: `Colony.Flow.MOD.APK.V1.0.58.Increase.boosters.Increase.Coins.apk`
- Internal manifest matches the original 1.0.58 package/version.

### Original 1.0.94 target XAPK
- Release asset ID: `859452862`
- Expected release SHA-256: `94eae3acd607ed72f9e26a797c2486d8ba6a8c0cda3967d0b67d13b3de8adf57`
- Expected release size: 359,486,762 bytes.
- Release filename: `Colony+Flow._1.0.94_APKPure.xapk`.

**Important latest-upload issue:** The fresh user-uploaded file at `/mnt/data/Colony+Flow!_1.0.94_APKPure.xapk` was observed as 234,602,496 bytes with SHA-256 `029fad111968aeb20244196cba96aa9f31901c6827f01a4d0c7e66ecbad6bd63`; it fails ZIP validation and does not match the release asset identity. A separate earlier complete extraction directory `/mnt/data/colonyflow_work/orig_1094` remains in the current working runtime and its manifest reports package `com.abi.colony.flow`, versionName `1.0.94`, versionCode `194`, but do not claim that folder is extracted from the malformed current upload. Re-acquire the exact release XAPK and verify its expected hash before any build.

## Actual findings completed

- Original 1.0.58 and mod 1.0.58 use identical `libil2cpp.so`, identical `global-metadata.dat`, and identical `ScriptingAssemblies.json`.
- The 23 native libraries common to original and mod are byte-identical. The mod adds only one native library: `libplatinmods.so` (922,120 bytes, SHA-256 `4d8a7be9600a2779349cf0e0c1991f738b5d5c424983f9b6fd12842b50e4279e`).
- The mod adds PlatinMods DEX classes, including `com.platinmods.Injection`, which loads `platinmods`. The obfuscated helper displays the text “Dont download mod on other site except Platinmods.com”. The actual coin/booster hook logic appears to be in the native payload, but its exact targets and behavior have not been established.
- IL2CPP metadata v39 was parsed locally in read-only mode. Original 1.0.94 retains `CoreData.ResourceData`, `CoreData.ResourceType`, `PlayerResourceManager`, `RewardManager`, `BoosterManager`, and `LevelManager`; the detailed document lists relevant method metadata tokens for both versions. Those tokens are **not native code offsets**.
- 1.0.94's `ResourceData` has `AddResourceValue`, `SubResourceValue`, `SetResourceValue`, `ToJson`, `FromJson`, and cumulative coins/boosters earned/spent fields. This maps the economy API, not the physical save location or exact mod algorithm.
- The 1.0.94 package inventory includes PairIP/licensing components and `libpairipcore.so`; these are not to be removed or bypassed.

## Security status

- Mod APK VirusTotal report: 1 malicious classification out of 70; label `Android.Riskware.Repack.rHDPM`. This is a warning, not conclusive proof of a specific malicious action.
- Original 1.0.58 XAPK report: 0 detections out of 71, but 11 timeouts, 1 failure and 10 unsupported. Not a safety guarantee.
- Original 1.0.94 release hash: no existing VirusTotal report found.
- No file was newly submitted to VirusTotal; standard submissions are shared with its community/partners.

## Current completion state

**Research and matched static comparison: partially complete. Mod implementation: NOT completed. No output APK has been created, installed, or runtime-tested.**

Remaining blockers:
1. Re-acquire a valid 1.0.94 XAPK and verify exact expected SHA-256.
2. Resolve native CodeRegistration/MetadataRegistration and method-pointer addresses for the current 1.0.94 binary. Never port 1.0.58 offsets.
3. Fully reverse-engineer and behavior-test the PlatinMods library to identify the actual coin/booster behavior. Do not reuse it blindly.
4. Establish a validated Android rebuild/sign pipeline. This runtime lacks `apktool`, `jadx`, `apksigner` and `zipalign`; Go is 1.23.2, while the v39-capable `disunity` source inspected requires Go 1.25.4. A re-signed package also needs isolated installation/startup testing because PairIP may enforce integrity/licence checks.
5. Implement only the intended offline single-player resource behavior on the original 1.0.94 build; leave real-money purchases, licensing and server-side checks intact.

## Resume instructions

Do not ask the user to re-identify the original/mod 1.0.58 pair: their hashes and findings are recorded above. Begin with recovering a valid exact 1.0.94 original package, then continue from the technical checklist in [IL2CPP-RESEARCH-1.0.58-to-1.0.94.md](./IL2CPP-RESEARCH-1.0.58-to-1.0.94.md). Do not describe any APK as cleaned, safe, implemented or install-ready until a rebuilt binary has been verified and runtime-tested.
