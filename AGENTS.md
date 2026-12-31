# AGENTS.md — FEZ macOS Controller Fix

Reference notes for maintaining, updating, or extending controller support in `fez-mac-controller-fix`.

---

## 1. Repository & Target Layout

Tracked files map directly inside Steam's `FEZ.app` (`~/Library/Application Support/Steam/steamapps/common/FEZ/FEZ.app/`):

- `Contents/MacOS/gamecontrollerdb.txt` — mapping database from [`mdqinc/SDL_GameControllerDB`](https://github.com/mdqinc/SDL_GameControllerDB)
- `Contents/MacOS/osx/libSDL2-2.0.0.dylib` — universal (`x86_64` + `arm64`) **patched `sdl2-compat`**
- `Contents/MacOS/osx/libSDL3.dylib` — universal (`x86_64` + `arm64`) official **SDL3**
- `README.md` — end-user installation and revert instructions
- `AGENTS.md` — this file

Never commit `.DS_Store` files.

### Current Pinned Versions & Checksums
- **SDL3:** `3.4.22`
  - Source DMG: `https://github.com/libsdl-org/SDL/releases/download/release-3.4.22/SDL3-3.4.22.dmg`
  - DMG SHA-256: `9f5e89a9280b25ed82fc74f647d56fc75e5aac10da3e79851db43c9725365231`
  - Binary path inside DMG: `SDL3.xcframework/macos-arm64_x86_64/SDL3.framework/Versions/A/SDL3`
- **sdl2-compat:** `2.32.76` (patched; see Section 3)
  - Source tarball: `https://github.com/libsdl-org/sdl2-compat/archive/refs/tags/release-2.32.76.tar.gz`
- **gamecontrollerdb.txt:** `https://raw.githubusercontent.com/mdqinc/SDL_GameControllerDB/master/gamecontrollerdb.txt`

### Critical Target Constraints
- `FEZ.bin.osx` is an **`x86_64`** Mach-O executable (runs via Rosetta 2 on Apple Silicon). **Both dylibs MUST include an `x86_64` slice.** Never copy `arm64`-only Homebrew libraries (`/opt/homebrew/lib/libSDL*`) directly into `osx/`.
- `FEZ.bin.osx` and the original `FEZ.app` bundle are **completely unsigned** (MonoKickstart JIT). **Do NOT sign `FEZ.app` or `FEZ.bin.osx` with Hardened Runtime** or Mono's JIT will crash.
- The `FEZ` shell wrapper sets `export DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:./osx/`.
- `sdl2-compat` probes `@loader_path/libSDL3.dylib` first via `dlopen`. Keep the exact filename `libSDL3.dylib` (not `libSDL3.0.dylib`).

---

## 2. Reverse-Engineered FEZ / FNA 16.11 Behavior

FEZ ships with **`FNA.dll` v16.11.0.0** (Nov 2016) and **SDL 2.0.4** (2016), which had no `GameController.framework`, no `CoreHaptics`, and no `HIDAPI` backend. `FNA.dll.config` maps `SDL2.dll` → `libSDL2-2.0.0.dylib`.

Key invariants from inspecting `FNA.dll`, `FezEngine.dll`, and `FEZ.exe`:

1. **Initialization order (`SDL2_FNAPlatform.ProgramInit`):**
   - Calls `SDL_GameControllerAddMappingsFromFile("gamecontrollerdb.txt")` **before** `SDL_Init`.
   - Calls `SDL_Init(0x00003220)` (`VIDEO | JOYSTICK | HAPTIC | GAMECONTROLLER`).
2. **Platform string:**
   - Both `FNA.dll` and `FEZ.exe` compare `SDL_GetPlatform()` against `"Mac OS X"`.
3. **Rumble (`INTERNAL_AddInstance` / `SetGamePadVibration`):**
   - FNA 16.11 does **not** import `SDL_GameControllerRumble`. It only vibrates via legacy `SDL_Haptic*` APIs.
   - Calls `SDL_JoystickIsHaptic(joy)` → `SDL_HapticOpenFromJoystick(joy)`.
   - On `"Mac OS X"`, checks `SDL_HapticEffectSupported(h, &INTERNAL_leftRightMacHackEffect)`:
     - `type = SDL_HAPTIC_CUSTOM` (`0x0800`)
     - `length = 0xffe17b7f`
     - `channels = 2`, `period = 1`, `samples = 2`
     - `data = uint16_t[2]{ (uint16)(left * 65535), (uint16)(right * 65535) }`
   - Calls `SDL_HapticNewEffect(h, &effect)` and **hardcodes effect ID `0`** in `SDL_HapticUpdateEffect(h, 0, &effect)` and `SDL_HapticRunEffect(h, 0, 1)`.
   - Calls `SDL_HapticStopAll(h)` when both motors are `0`.
   - Standard SDL2/SDL3 returns `false` from `SDL_JoystickIsHaptic` for modern `GCController`/HIDAPI pads on macOS, breaking FEZ's left/right vibration puzzles unless bridged.
4. **Button prompts (`FezEngine.dll::GamepadState.UpdateLayout`):**
   - Calls `GamePad.GetGUIDEXT()`, sourced from `FNA.dll`'s **only** call to `SDL_JoystickGetGUID()` → `SDL_JoystickGetGUIDString()`.
   - On `"Mac OS X"`, FNA slices **chars `[0..3] + [16..19]`** of the 32-char GUID hex string, expecting 2015 SDL 2.0.4 Darwin GUID layout (`VVVV0000 00000000 PPPP0000 00000000`).
   - Modern SDL3 GUIDs place bus type in bytes `0..1`, CRC in `2..3`, VID in `4..5`, PID in `8..9`, breaking PlayStation detection unless shimmed.
   - Layout matches in `FezEngine.dll::GamepadState.UpdateLayout()`:
     - `"4c05c405"` → `GamepadLayout.PlayStation4` (`✕/○/□/△`, `L1/R1/L2/R2`, `_SONY` How-To-Play & Sewer QR Cube)
     - `"4c056802"`, `"88880803"`, `"25090500"` → `GamepadLayout.PlayStation3`
     - Any other non-empty string → `GamepadLayout.Xbox360`
   - FEZ has **no** Nintendo Switch glyph assets in `Content/`.
5. **Light bar (`SetLightBarEXT` / `SetGamePadLightBar`):**
   - Implemented in `FNA.dll` strictly for Linux (`/sys/class/leds/`). It never calls SDL on macOS; leave `FNA.dll` untouched.

---

## 3. Exact `sdl2-compat` Patches

When upgrading `sdl2-compat`, re-apply both patches below.

### `src/sdl3_syms.h`
1. Add `SDL3_GetRealGamepadTypeForID` right after `GetGamepadTypeForID`:
   ```c
   SDL3_SYM(SDL_GamepadType,GetRealGamepadTypeForID,(SDL_JoystickID a),(a),return)
   ```
2. Change these entries from `SDL3_SYM_RENAMED` / `SDL3_SYM_RENAMED_BOOL` / `SDL3_SYM_RENAMED_RETCODE` to plain `SDL3_SYM` so `sdl2_compat.c` can define custom wrappers while still calling `SDL3_*`:
   - `CloseHaptic`, `DestroyHapticEffect`, `GetNumHapticAxes`, `GetMaxHapticEffects`, `GetMaxHapticEffectsPlaying`, `OpenHapticFromJoystick`, `PauseHaptic`, `InitHapticRumble`, `PlayHapticRumble`, `StopHapticRumble`, `RunHapticEffect`, `SetHapticAutocenter`, `SetHapticGain`, `StopHapticEffects`, `StopHapticEffect`, `ResumeHaptic`
   - `IsJoystickHaptic`
   - `GetJoystickGUID`
   - *(Keep `OpenHapticFromMouse` as `SDL3_SYM_RENAMED`.)*

### `src/sdl2_compat.c`
Before editing, confirm nothing inside `sdl2_compat.c` calls `SDL_JoystickGetGUID` internally (in `2.32.76`, internal code uses `SDL3_GetJoystickGUIDForID` only). If a newer release adds an internal caller of `SDL_JoystickGetGUID`, change that internal caller to `SDL3_GetJoystickGUID`.

1. **Patch 1 — Virtual Haptic-to-`SDL3_RumbleJoystick` Bridge:**
   - Static 32-slot pool `g_virtual_haptics[32]` (`struct VirtualRumbleHaptic { SDL2_bool in_use; SDL_Joystick *joystick; Uint16 large_mag; Uint16 small_mag; Uint32 length; }`).
   - Pointer validator `GetVirtualHaptic(SDL_Haptic *h)` checks range `[&g_virtual_haptics[0], &g_virtual_haptics[32])`, exact struct alignment, and `in_use` (never dereferences arbitrary pointers).
   - `SDL_JoystickIsHaptic(joy)`: returns `SDL2_TRUE` if `SDL3_IsJoystickHaptic(joy)` **or** `SDL3_GetBooleanProperty(SDL3_GetJoystickProperties(joy), SDL_PROP_JOYSTICK_CAP_RUMBLE_BOOLEAN, false)`.
   - `SDL_HapticOpenFromJoystick(joy)`: tries `SDL3_OpenHapticFromJoystick(joy)` first (preserves real ForceFeedback devices), otherwise allocates a slot if `SDL_PROP_JOYSTICK_CAP_RUMBLE_BOOLEAN` is true.
   - `SDL_HapticQuery`: returns `SDL2_HAPTIC_LEFTRIGHT | SDL2_HAPTIC_CUSTOM`.
   - `SDL_HapticNumEffects` / `SDL_HapticNumEffectsPlaying`: return `1`; `SDL_HapticNumAxes`: return `2`.
   - `SDL_HapticEffectSupported`: accepts `SDL2_HAPTIC_LEFTRIGHT` or 2-channel `SDL2_HAPTIC_CUSTOM` with `samples >= 2 && data != NULL`.
   - `SDL_HapticNewEffect` / `SDL_HapticUpdateEffect`: extract `(large_mag, small_mag, length)` and **return `0`** (required by FNA's hardcoded effect ID `0`).
   - `SDL_HapticRunEffect`: clamps duration `length == 0 || length > 60000` → `60000` and calls `SDL3_RumbleJoystick(v->joystick, v->large_mag, v->small_mag, dur) ? 0 : -1`.
   - `SDL_HapticStopEffect` / `SDL_HapticStopAll` / `SDL_HapticRumbleStop`: call `SDL3_RumbleJoystick(v->joystick, 0, 0, 0) ? 0 : -1`.
   - `SDL_HapticClose`: sends `(0, 0, 0)` rumble stop and frees the slot.
   - `SDL_HapticRumbleSupported`: `SDL2_TRUE`; `SDL_HapticRumbleInit`: `0`; `SDL_HapticRumblePlay`: clamps strength `[0, 1]` and duration to `60000` ms, calls `SDL3_RumbleJoystick(v->joystick, mag, mag, dur) ? 0 : -1`.
   - `SDL_HapticDestroyEffect` / `Pause` / `Unpause` / `SetGain` / `SetAutocenter` / `GetEffectStatus`: safe no-op returning `0` (or `void`).
   - `SDL_HapticIndex`: sets invalid-identifier error and returns `-1` for virtual slots.

2. **Patch 2 — PlayStation Legacy GUID Shim (`SDL_JoystickGetGUID`):**
   - Calls `SDL3_GetJoystickGUID(joystick)` first.
   - Queries `jid = SDL3_GetJoystickID(joystick)`, `rtype = SDL3_GetRealGamepadTypeForID(jid)`, `gtype = SDL3_GetGamepadTypeForID(jid)`, `vid = SDL3_GetJoystickVendorForID(jid)`, `pid = SDL3_GetJoystickProductForID(jid)`.
   - If `rtype`/`gtype` is `SDL_GAMEPAD_TYPE_PS4` or `SDL_GAMEPAD_TYPE_PS5`, **or** `vid == 0x054c` and `pid` in `{0x05c4, 0x09cc, 0x0ba0, 0x0ce6, 0x0df2}`:
     - Returns legacy DS4 GUID `{0x4c,0x05,0,0, 0,0,0,0, 0xc4,0x05,0,0, 0,0,0,0}` → FNA slices `"4c05c405"`.
   - Else if `rtype`/`gtype` is `SDL_GAMEPAD_TYPE_PS3`, **or** `vid == 0x054c && pid == 0x0268`:
     - Returns legacy DS3 GUID `{0x4c,0x05,0,0, 0,0,0,0, 0x68,0x02,0,0, 0,0,0,0}` → FNA slices `"4c056802"`.
   - All other controllers (Xbox, generic, etc.) return the real SDL3 GUID unchanged.

---

## 4. Recipes for Common Updates

- **Update controller mappings only:** Replace `Contents/MacOS/gamecontrollerdb.txt` from `mdqinc/SDL_GameControllerDB`, run `xattr -c`.
- **Update SDL3:** Download the latest official `SDL3-*.dmg` from `libsdl-org/SDL` releases, mount read-only (`hdiutil attach -nobrowse -readonly`), copy `SDL3.xcframework/macos-arm64_x86_64/SDL3.framework/Versions/A/SDL3` to `Contents/MacOS/osx/libSDL3.dylib`, run `chmod 755`, `install_name_tool -id @loader_path/libSDL3.dylib`, `xattr -c`, and `codesign --force --sign -`.
  - *Headers:* Match headers to the exact SDL3 version (either from the DMG's `Headers/` directory or `/opt/homebrew/include/SDL3` if the exact same version is installed).
- **Add a new PlayStation / third-party PS4/PS5 controller:**
  - If SDL3 classifies it as `SDL_GAMEPAD_TYPE_PS4` / `SDL_GAMEPAD_TYPE_PS5`, it already works automatically.
  - If not, add its `(vid, pid)` to `is_ps4_or_ps5` in `SDL_JoystickGetGUID()` (and add its mapping to `gamecontrollerdb.txt` if missing), then rebuild `libSDL2-2.0.0.dylib`.
- **Bluetooth PS4/PS5 rumble note:** SDL3 enables `SDL_JOYSTICK_ENHANCED_REPORTS` (`"1"`) by default, so Bluetooth PS4/PS5 rumble works without extra hints.

---

## 5. Build & Signing Commands

Direct `clang` build (does not require `cmake`):

```bash
SDK=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk
SRC=/tmp/fez_sdl_build/sdl2-compat/src
SDL3_INC=/tmp/fez_sdl_build/SDL3_headers   # or /opt/homebrew/include if versions match
COMMON="-fPIC -fvisibility=hidden -O2 -DNDEBUG -D_THREAD_SAFE -DSDL_INCLUDE_STDBOOL_H -I$SDL3_INC -I/tmp/fez_sdl_build/sdl2-compat/include -I/tmp/fez_sdl_build/sdl2-compat/include/SDL2 -I$SRC -mmacosx-version-min=11.0 -isysroot $SDK"

for ARCH in x86_64 arm64; do
  OUT=/tmp/fez_sdl_build/obj_$ARCH
  mkdir -p "$OUT"
  clang -arch $ARCH $COMMON -c "$SRC/sdl2_compat.c" -o "$OUT/sdl2_compat.o"
  clang -arch $ARCH $COMMON -c "$SRC/dynapi/SDL_dynapi.c" -o "$OUT/SDL_dynapi.o"
  clang -arch $ARCH $COMMON -c "$SRC/sdl2_compat_objc.m" -o "$OUT/sdl2_compat_objc.o"
  clang -arch $ARCH -mmacosx-version-min=11.0 -isysroot "$SDK" -dynamiclib \
    -Wl,-undefined,error \
    -Wl,-install_name,@loader_path/libSDL2-2.0.0.dylib \
    -Wl,-compatibility_version,3201.0.0 \
    -Wl,-current_version,3201.76.0 \
    -framework AppKit -framework ApplicationServices -framework CoreFoundation -framework Foundation \
    "$OUT/sdl2_compat.o" "$OUT/SDL_dynapi.o" "$OUT/sdl2_compat_objc.o" \
    -o "$OUT/libSDL2-2.0.0.dylib"
done

lipo -create \
  /tmp/fez_sdl_build/obj_x86_64/libSDL2-2.0.0.dylib \
  /tmp/fez_sdl_build/obj_arm64/libSDL2-2.0.0.dylib \
  -output Contents/MacOS/osx/libSDL2-2.0.0.dylib
chmod 755 Contents/MacOS/osx/libSDL2-2.0.0.dylib
xattr -c Contents/MacOS/osx/libSDL2-2.0.0.dylib
codesign --force --sign - Contents/MacOS/osx/libSDL2-2.0.0.dylib
```

- *Sharing note:* Ad-hoc signed dylibs work out-of-the-box with `git clone`/`curl`, and require `xattr -d com.apple.quarantine` if downloaded via browser/AirDrop. For zero-friction distribution without `xattr`, sign with a Developer ID cert (`codesign --force --options runtime --timestamp --sign "Developer ID Application: ..."`) and notarize a `.zip`/`.dmg` with `xcrun notarytool`. (If you skip `install_name_tool` on `libSDL3.dylib`, it retains SDL's official notarized Developer ID signature.)
- *Note on `xcrun`:* If `xcrun --show-sdk-path` points to a missing `/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk`, pass Xcode's explicit `-isysroot` path above.

---

## 6. Mandatory Verification Checklist

After any rebuild or update:

1. **Architectures & install names:**
   - `file Contents/MacOS/osx/libSDL2-2.0.0.dylib Contents/MacOS/osx/libSDL3.dylib` → both show `x86_64` and `arm64`.
   - `otool -L` → only `@loader_path/...`, `/System/Library/...`, and `/usr/lib/...` (no `/opt/homebrew` or `/Users/...`).
   - `codesign -dvvv` → valid ad-hoc (or Developer ID) signature.
   - `xattr -l` → no `com.apple.quarantine`.
2. **ABI / exported symbols:**
   - Diff `nm -gU -arch x86_64` of the original SDL 2.0.4 backup (`557` exports) against the rebuilt `libSDL2-2.0.0.dylib` (`837` exports in `2.32.76`) → **0 missing symbols**.
3. **`x86_64` Rosetta 2 runtime test:**
   - Compile a small C test harness with `clang -arch x86_64 -isysroot $SDK -I.../include/SDL2 test.c Contents/MacOS/osx/libSDL2-2.0.0.dylib -o test` and run with `DYLD_LIBRARY_PATH=./Contents/MacOS/osx` from `Contents/MacOS/`.
   - Assert:
     - `strcmp(SDL_GetPlatform(), "Mac OS X") == 0`
     - `SDL_GetVersion()` matches expected `sdl2-compat` version
     - `SDL_GameControllerAddMappingsFromFile("gamecontrollerdb.txt") > 0` (called **before** `SDL_Init`)
     - `SDL_Init(0x00003220) == 0`
     - Hidden OpenGL window + `SDL_GL_CreateContext` succeed
     - Virtual controllers via `SDL_JoystickAttachVirtualEx` return expected FNA GUID slices (`chars[0..3] + chars[16..19]`):
       - Xbox One (`045e:02ea`): **not** `"4c05c405"` and **not** `"4c056802"`, rumble OK
       - PS4 DS4 v1 (`054c:05c4`), v2 (`054c:09cc`), Wireless Adapter (`054c:0ba0`): `"4c05c405"`, rumble OK
       - PS5 DualSense (`054c:0ce6`), DualSense Edge (`054c:0df2`): `"4c05c405"`, rumble OK
       - PS3 DualShock 3 (`054c:0268`): `"4c056802"`
     - `MacHack` 2-channel `SDL_HAPTIC_CUSTOM`, `SDL_HAPTIC_LEFTRIGHT`, `SDL_HapticStopAll`, and `SDL_HapticRumble*` trigger the expected `(low, high)` rumble callbacks.
   - **Known upstream quirk (`sdl2-compat 2.32.76`):** `VirtualJoystick_Rumble()` returns `desc->Rumble(...)` directly as `bool` without `== 0`. In your virtual test callback only, return `1` for success (real SDL3 hardware drivers already return `bool` `true` on success).
4. **In-game check:** Disable Steam Input (**FEZ → Properties → Controller → Disable Steam Input**) and test physical controller input, glyphs, and vibration.
5. **Cleanup:** Remove `/tmp/fez_sdl_build` after verification.
