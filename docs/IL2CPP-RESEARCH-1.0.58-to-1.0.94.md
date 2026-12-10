# Colony Flow IL2CPP Differential Research

**Date:** 2026-12-10  
**Scope:** Original 1.0.58 vs modded 1.0.58, then map the relevant game-economy code in original 1.0.94.  
**Parent handoff:** [APK-INVESTIGATION.md](./APK-INVESTIGATION.md)

## Executive result

The matched 1.0.58 comparison is now valid at the APK-content level. The original and mod have the same package ID and internal version (1.0.58 / versionCode 158). Their Unity IL2CPP engine library, global metadata, and every native library common to both packages are byte-identical. The mod adds one native library, `libplatinmods.so`, plus a very small PlatinMods Java injection layer.

The game-economy model is still recognisable in original 1.0.94: `CoreData.ResourceData`, `CoreData.ResourceType`, `PlayerResourceManager`, `RewardManager`, `BoosterManager`, and `LevelManager` still exist. In particular, `ResourceData` exposes Add/Sub/Set resource operations and keeps cumulative coin/booster earned/spent fields. This is a strong map of where the economy is managed, but method tokens are **not** native code addresses and do not by themselves constitute a patch.

**No safe 1.0.94 mod APK has been built.** The PlatinMods native hook has not been fully reverse-engineered, current 1.0.94 uploaded XAPK is malformed/truncated and does not match the release asset's hash, and this workspace lacks the Android APK rebuild/signing tools needed to create and verify an installable split package. No result should be described as installed, tested, cleaned or malware-free.

## 1. Inputs and identity

### Verified matching 1.0.58 pair

- Original 1.0.58 XAPK SHA-256: `8d83afc7423eeb00ab6a55bff37b96560e52bc9f7f0e72664c56657f43135e3d`
- Mod 1.0.58 APK SHA-256: `077e65ff43df3b221d96e79a552176a245cb79cbf3d41daa22e1ca021bb1e235`
- Both internal manifests identify package `com.abi.colony.flow`, versionName `1.0.58`, versionCode `158`, min SDK 32, target SDK 36.
- The mod APK's permission set matches the original 1.0.58 base APK; no additional app component or permission attributable to PlatinMods was identified in the manifest comparison.
- Original XAPK contains base APK + arm64 split. The mod is a single APK carrying arm64 native libraries.

### Latest original target

The previously extracted 1.0.94 package inventory reports:
- Package `com.abi.colony.flow`
- VersionName `1.0.94`, versionCode `194`
- min SDK 25, target SDK 36
- splits `base_assets` and `config.arm64_v8a`
- Unity Addressables bundles in `base_assets.apk`
- PairIP-related application/licence-check components and `libpairipcore.so`.

**Fresh-upload integrity discrepancy:** The current uploaded path `/mnt/data/Colony+Flow!_1.0.94_APKPure.xapk` was observed as 234,602,496 bytes with SHA-256 `029fad111968aeb20244196cba96aa9f31901c6827f01a4d0c7e66ecbad6bd63`. It does not match the GitHub release asset's recorded size (359,486,762 bytes) or SHA-256 (`94eae3acd607ed72f9e26a797c2486d8ba6a8c0cda3967d0b67d13b3de8adf57`). Python ZIP validation fails with “File is not a zip file” / missing valid central directory. The existing `orig_1094` extracted work directory came from a separate earlier complete extraction; do not assert that it came from this malformed current upload. Re-acquire the exact release asset and re-hash before any build step.

## 2. Native library differential (1.0.58)

A hash comparison of every `lib/arm64-v8a/*.so` found:

- Original native libraries: 23
- Mod native libraries: 24
- Shared libraries: 23
- Shared libraries with byte differences: **0**
- Mod-only native library: `libplatinmods.so`
  - Size: 922,120 bytes
  - SHA-256: `4d8a7be9600a2779349cf0e0c1991f738b5d5c424983f9b6fd12842b50e4279e`

Additionally:
- `libil2cpp.so` is identical between original and mod: SHA-256 `0b20dc3fd8e8bae8321d45c1a241fac4c6d6c72ae85910ae21e2d4a92a934340` (142,437,088 bytes).
- `global-metadata.dat` is identical: SHA-256 `8aa3931f57cce8a9910c708e3bf3e894cdffc307c80fb922cc9db2a43a42e970` (20,248,264 bytes).
- `ScriptingAssemblies.json` is identical.

**Finding:** the visible executable change in the mod is not a patched `libil2cpp.so` or altered global metadata. The only mod-only native payload is `libplatinmods.so`. Its strings/symbol clues include `A64_HOOK`, `getSavedRegister`, and `getSavedFloatRegister`, and the library imports memory-protection/thread/file/string routines. It is an ARM64 shared object. The ELF reports an unusual `e_phentsize=16` (below the normal ELF64 program-header structure size); `readelf` complains, while `llvm-objdump -d` can still disassemble its code. This is evidence of an altered/obfuscated binary format, **not proof by itself of malware**.

## 3. DEX differential and PlatinMods Java layer

The mod has additional DEX files, but the extra app-specific classes identified are:

- `Lcom/platinmods/Injection;`
- `Lcom/loknzrvh/LCOKrVnke;`
- `Lcom/loknzrvh/LCOKrVnke$1;`

The injection class loads `platinmods` through `System.loadLibrary("platinmods")`. The obfuscated helper constructs a Toast message that decodes to:

> Dont download mod on other site except Platinmods.com

No direct coin/booster mutation was found in those Java classes; the feature hook appears to be implemented in the native library. The decoded warning is a provenance message, not evidence of credential theft or network exfiltration.

## 4. IL2CPP metadata and resource-economy map

The game uses IL2CPP metadata format version 39 in both 1.0.58 and 1.0.94. The stock Perfare Il2CppDumper release inspected did not support v39. The public `zboralski/disunity` source contains a v32+/v39 metadata parser with count-dependent variable-width indices; it was used as a format reference to build a local read-only parser for class and method metadata. The parser recovered internally consistent table strides/counts for both versions. No native method pointer offsets were recovered.

### Resource model

Both versions contain `CoreData.ResourceType` and `CoreData.ResourceData`.

The enum contains:
- `Money` (coin currency)
- `Life`
- `AddSlot`
- `VacuumCleaner`
- `Propeller`
- `Shuffle`
- `InfiniteLife`
- `BonusLife`
- `FastSpeed`
- `InfinityFastSpeed`
- Card pack / badge / frame / avatar types.

Version 1.0.94 additionally contains `BattlePassPremium` and `NameEffect` enum entries compared with 1.0.58. This is a structural version change; do not reuse old enum ordinals or hard-coded addresses without verifying them.

Both versions' `CoreData.ResourceData` have a `Resources` backing field and cumulative counters:
- `totalCoinsEarned`
- `totalCoinsSpent`
- `totalBoostersEarned`
- `totalBoostersSpent`

The class also contains `ToJson`, `FromJson`, `GetResource`, `IsEnoughResourceValue`, `SubResourceValue`, `AddResourceValue`, `SetResourceValue`, and claim-group persistence methods. This shows the game has an explicit resource model and JSON serialization path; it does not yet prove where the serialized data is physically stored or whether every state transition is local-only.

### Key method-token comparison

These are metadata method tokens / indexes, **not machine-code addresses**.

| Class / method | 1.0.58 | 1.0.94 |
|---|---:|---:|
| `CoreData.ResourceData` type index | 2473 | 3068 |
| `ResourceData.SubResourceValue` | index 15786, token `0x06003dab` | index 19947, token `0x06004dec` |
| `ResourceData.AddResourceValue` | index 15787, token `0x06003dac` | index 19948, token `0x06004ded` |
| `ResourceData.SetResourceValue` | index 15788, token `0x06003dad` | index 19949, token `0x06004dee` |
| `PlayerResourceManager` type index | 361 | 459 |
| `RewardManager` type index | 365 | 463 |
| `BoosterManager` type index | 2274 | 2838 |
| `LevelManager` type index | 2286 | 2850 |
| `BoosterManager.UseBooster` token | `0x06003622` | `0x06004584` |
| `BoosterManager.CanUseBooster` token | `0x0600362c` | `0x0600458e` |

Additional latest-build methods:
- `PlayerResourceManager`: `GetResource`, `IsEnoughResourceValue`, `SetResourceValue`, multiple `AddResourceValue` overloads, `SubResourceValue`, `ConsumeResource`, `TrackLevelResourceSpend`.
- `RewardManager`: `AddReward`, `ShowReward`, `ClaimReward`, `AddResource`, `ClaimResource`, `TryClaimRewardGamePlay`.
- `BoosterManager`: `UseBooster`, `UseBoosterShuffle`, `UseBoosterAddSlot`, `UseBoosterBalloon`, `UseBoosterMagnet`, `CancelBooster`, `CanUseBooster`.
- `LevelManager`: tracks `CurrentLevelBoosterSpend` and `CurrentLevelCoinSpend`, and has methods `AddLevelBoosterSpend`, `AddLevelCoinSpend`, and `GetReviveCoin`.

**Implementation implication:** The 1.0.58 mod could plausibly alter the resource manager path or the native implementation behind these methods. The method names alone do not reveal which methods PlatinMods hooks, whether it multiplies reward amounts, blocks deductions, rewrites stored resources, or does something else. A behavioral test or full native reverse engineering is still needed.

## 5. Security observations

Existing VirusTotal hash reports:
- Mod 1.0.58: 1 malicious classification / 70 engines, label `Android.Riskware.Repack.rHDPM`; 60 undetected and 9 unsupported. Report: https://www.virustotal.com/gui/file/077e65ff43df3b221d96e79a552176a245cb79cbf3d41daa22e1ca021bb1e235
- Original 1.0.58 XAPK: 0 detections / 71 engines, but 11 timeouts, 1 failure and 10 unsupported. Report: https://www.virustotal.com/gui/file/8d83afc7423eeb00ab6a55bff37b96560e52bc9f7f0e72664c56657f43135e3d
- Original 1.0.94 release hash: no existing VirusTotal report.

The repack-riskware detection is a caution flag and not a definitive explanation of behavior. The original scan is incomplete and is not a guarantee of safety. The PlatinMods library is not transplanted into a clean build.

The latest 1.0.94 package has PairIP/licence-check components and `libpairipcore.so`. Do not remove or bypass licensing, purchase, attestation or integrity controls. A re-signed build may fail the package's integrity/licence checks; this has not been tested.

## 6. Why no installable mod was produced

1. The current uploaded 1.0.94 XAPK fails ZIP validation and its current hash/size differs from the published release asset; re-acquire the exact original target package before modifying it.
2. The v39 parser recovered class/method metadata only. Native method-pointer registration / code address resolution has not been completed. Method tokens must not be treated as offsets.
3. The PlatinMods hook library has not been fully decompiled, and its actual hook targets/logic have not been confirmed.
4. The workspace has no `apktool`, `jadx`, `apksigner`, or `zipalign`; Go is 1.23.2, while the disunity source inspected declares Go 1.25.4. GitHub clone/toolchain download failed from this runtime. Therefore there is no validated split-APK rebuild/sign pipeline in this environment.
5. Rebuilding all splits requires a consistent new signing identity; install/launch and PairIP behavior must be tested on an isolated device/emulator before an APK is considered usable.

**No APK output has been generated. No APK has been installed or runtime-tested.**

## 7. Safe next technical sequence

1. Re-upload or re-download the exact 1.0.94 release asset until its SHA-256 matches the release metadata: `94eae3acd607ed72f9e26a797c2486d8ba6a8c0cda3967d0b67d13b3de8adf57`.
2. Extract all splits and verify package/version/signing certificates. Keep the original files immutable.
3. Resolve the native method pointers for the latest `libil2cpp.so` using a v39-capable static analysis pipeline; map the metadata tokens listed above to verified code addresses. Never port 1.0.58 machine offsets to 1.0.94.
4. Determine the 1.0.58 mod's exact behavior using a controlled offline runtime comparison. Do not assume the method names prove what was changed.
5. Implement only a narrowly scoped offline single-player resource behavior from the original 1.0.94 build. Keep IAP purchases, licensing, account checks, attestation and remote validation untouched.
6. Rebuild and sign all required splits with a controlled test key; then test install, launch, coin earn/spend, booster use, save persistence, relaunch, and no-network behavior.
7. Re-scan final hashes and document every changed file, unresolved alert and test result. Never treat “0 detections” as a safety guarantee.

## 8. Resume point

Start here:
- The matching 1.0.58 diff identified `libplatinmods.so` as the only added native library; the shared Unity/IL2CPP binaries are identical.
- The 1.0.94 metadata confirms the same resource-economy API surface and provides the token mapping above.
- The actual hook behavior and native method addresses remain unknown.
- Re-acquire a valid 1.0.94 XAPK (the current attached copy is malformed/mismatched) and establish a complete signing/rebuild toolchain before any implementation claim.
