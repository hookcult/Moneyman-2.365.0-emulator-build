# Moneyman 2.365.0 emulator build (protection removed)

`es.moneyman` 2.365.0 is a Spain-only Flutter lending app. Normally it installs fine, then kills its own process about a second after `MainActivity` shows up, on any emulator.

This build has that self-kill removed, so it runs on an emulator.

- Package: `es.moneyman`
- Version: 2.365.0 (versionCode 2221414)
- APK: `moneyman_emulator_unlocked.apk`
- SHA-256: `88f8775eb1cf541e7d00a7b41d4b080fd20a0f8d474822f16080353906ea4fe1`

## What the protection was

There is no crash to debug. The app ships a Kotlin anti-tamper SDK in the obfuscated package `rkkkkk.ys` (in `classes4.dex`), loaded from the native library `liblourrowlneju.so`.

`rkkkkk.ys.qp` runs a bunch of checks, and their names are right there in the Kotlin metadata:

```
emulation  rooting  debugging  hooking  virtualization
protectionIntegrity  instrumentation  checksumCheck  signatureCheck
```

When one of them trips, it looks up `android.os.Process.killProcess` through reflection and calls it. That gives you a silent SIGKILL:

```
Process: Sending signal. PID: 12345 SIG: 9
Zygote:  Process 12345 exited due to signal 9 (Killed)
```

No Java stack, no tombstone, no ANR. That is why it looks like some mystery crash. On an emulator the `emulation` check trips, so the app dies on every launch.

## Two blockers before that

The APK you get from a Play split dump is a base APK only. It declares `requiredSplitTypes=base__abi,base__density` and `com.android.vending.splits.required=true`, and has zero `lib/` entries. Install it on its own and you get:

- `INSTALL_FAILED_MISSING_SPLIT`, or if you force past that
- `UnsatisfiedLinkError: dlopen failed: library "liblourrowlneju.so" not found`

So both of those had to go before the kill was even reachable.

## What was changed

Four things. Nothing else. The rest of the APK is original bytes.

### 1. Self-kill removed (`classes4.dex`)

Both reflective `killProcess` call sites in `rkkkkk/ys/qp.smali` are gone. Each patch is two lines:

```diff
     move-result p0
-    invoke-static {p0}, Landroid/os/Process;->killProcess(I)V
-
     return-void
```

There are two of those, in the branches that handle the `emulation` and `signatureCheck` violations. The `return-void` stays put, so the method still returns normally and the caller keeps going.

After a decode and rebuild, 111 smali files differ. Exactly one of them has a real instruction change, and that is `qp.smali`. The other 110 differ only because a static field got written slightly differently (`= 0x0` dropped), with no code change. `classes.dex`, `classes2.dex` and `classes3.dex` are byte identical to the original.

### 2. Split requirement removed (`AndroidManifest.xml`)

- deleted the `android:requiredSplitTypes` attribute
- set `com.android.vending.splits.required` to `false`

### 3. ARM64 libraries merged into the base APK

All 32 `lib/arm64-v8a/*.so` files were copied out of `split_config.arm64_v8a.apk` into `lib/arm64-v8a/` of the base APK, byte for byte. That includes `liblourrowlneju.so`, the protection library itself, and `libflutter.so`, which the app will not start without.

### 4. Re-signed

The app no longer verifies against its Play signing certificate, so it was signed with a local debug key:

```
CN=MM Debug
SHA-256 07fcb50febb1439a51643fc19cc2d3b70638b3a911388d84ac8261b8662201d1
```

`extractNativeLibs` is `false`, so the `.so` files and `resources.arsc` are stored uncompressed and page aligned. Android requires that for target SDK 30 and up.

## What was not changed

- Pin PEMs. `moneyman_es.pem` and `goprestamo_es.pem` hash match the originals exactly, so no Burp or proxy CA is bundled in.
- Native code. Every `.so` is byte identical to the Play split.
- App logic. No Dart, no `libapp.so`, no resource changes.
- No root, no Frida, no gadget, no Xposed. Only the APK was edited.

## Requirements

| | |
|---|---|
| Android | 8.0+ (`minSdkVersion 26`) |
| CPU | `arm64-v8a` native, or an x86_64 emulator with the ARM translation bridge |

The CPU row matters. The APK is `arm64-v8a` only. On an x86_64 emulator it runs through `libndk_translation.so`. Google's `google_apis_playstore` images ship that bridge and have it on by default:

```
ro.dalvik.vm.native.bridge=libndk_translation.so
ro.product.cpu.abilist=x86_64,arm64-v8a
```

On a vanilla AOSP image with no bridge you get `UnsatisfiedLinkError: libflutter.so`.

## Install

```bash
# 1. remove any Play Store copy first, the signatures differ
adb uninstall es.moneyman

# 2. install
adb install moneyman_emulator_unlocked.apk

# 3. launch
adb shell monkey -p es.moneyman -c android.intent.category.LAUNCHER 1
```

Or push the APK to the device and tap it, with "install unknown apps" allowed for whatever file manager you use.

Step 1 is not optional. This APK is signed with a different key than the Play build, so installing over an existing copy fails with `INSTALL_FAILED_UPDATE_INCOMPATIBLE`. Uninstalling also clears app data, so you will be logged out.

## Expected result

The splash draws, the onboarding carousel comes up, and the app stays alive across cold restarts. Before the patch it died about a second in.

## Caveats

- Server side attestation is untouched. The client kill is gone, but anything the backend gates on a Play Integrity verdict still sees an emulator and a non Play signature.
- Not a Play Store install. No Play updates, no Play billing, no licence checks.
- Updates have to be re-patched. A new version means a new `classes4.dex` and the same four steps again, and the obfuscated class names change between releases.
- Unofficial. Repackaged for emulator use, not distributed by Moneyman.

## Download

https://www.mediafire.com/file/t27k1bfr25kvq8o/moneyman_emulator_unlocked.apk/file
