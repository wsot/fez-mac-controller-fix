## Fez (Steam Version) Controller Fix

These files restore modern **Xbox**, **PS4**, **PS5**, **PS3**, and **Steam Input** controller support (over Bluetooth or USB, including independent left/right motor rumble for vibration puzzles and native PlayStation button prompts) for FEZ on macOS.

### Supported Controllers
- **Xbox:** Xbox 360, Xbox One, Xbox Series X|S, and Elite controllers (Xbox button prompts)
- **PlayStation:** PS4 (DualShock 4 v1/v2, Wireless Adapter, and licensed PS4 pads), PS5 (DualSense and DualSense Edge), and PS3 (DualShock 3) — automatically enables FEZ's PlayStation button prompts (`✕/○/□/△`, `L1/R1/L2/R2`, and `_SONY` How-To-Play / Sewer QR Cube textures)
  - *Note:* FEZ's light bar API (`SetGamePadLightBar`) is Linux-only inside `FNA.dll` (`/sys/class/leds/`) and is unchanged on macOS.
- **Steam Input:** Works with Steam Input **enabled or disabled** — supports Steam Input controller remapping, Steam Controller, Steam Deck / Remote Play, automatic PlayStation/Xbox button prompts via `SteamVirtualGamepadInfo` and `ISteamInput`, and independent left/right motor vibration puzzles routed through `SteamInput001::TriggerVibration`

### What's Included
The folder structure matches the inside of `FEZ.app`:

- `Contents/MacOS/osx/libSDL3.dylib` — universal (`x86_64` + `arm64`) **SDL 3.4.22**
- `Contents/MacOS/osx/libSDL2-2.0.0.dylib` — universal (`x86_64` + `arm64`) modified **sdl2-compat 2.32.76** with:
  - A haptic-to-`SDL3_RumbleJoystick` bridge for FNA 16.11's legacy `SDL_Haptic*` vibration calls (plus a lazy `dlsym` `SteamInput001` bridge for macOS Steam Input vibration)
  - A legacy macOS GUID shim in `SDL_JoystickGetGUID()` so FNA 16.11 recognizes PS4/PS5 (`"4c05c405"`) and PS3 (`"4c056802"`) controllers for PlayStation button prompts (including dynamic glyph refresh when Steam updates a virtual gamepad handle)
- `Contents/MacOS/gamecontrollerdb.txt` — updated mappings from `SDL_GameControllerDB`
- `src/sdl3_syms.h`, `src/sdl2_compat.c` — patched `sdl2-compat 2.32.76` source files
- `patches/sdl2-compat-2.32.76.patch` — unified diff against upstream `sdl2-compat` `release-2.32.76`

### Installation
1. Locate FEZ's `MacOS` folder:
   - Default Steam path: `~/Library/Application Support/Steam/steamapps/common/FEZ/FEZ.app/Contents/MacOS`
   - Or right-click **FEZ** in Steam → **Manage** → **Browse local files**, then right-click `FEZ.app` → **Show Package Contents** → `Contents/MacOS`.

2. Back up the original files:
   ```bash
   FEZ_MACOS="$HOME/Library/Application Support/Steam/steamapps/common/FEZ/FEZ.app/Contents/MacOS"
   cp -p "$FEZ_MACOS/gamecontrollerdb.txt" "$FEZ_MACOS/gamecontrollerdb.txt.bak"
   cp -p "$FEZ_MACOS/osx/libSDL2-2.0.0.dylib" "$FEZ_MACOS/osx/libSDL2-2.0.0.dylib.bak"
   ```

3. Copy the files from this repository into `FEZ.app/Contents/MacOS/`:
   - Copy `Contents/MacOS/gamecontrollerdb.txt` → `FEZ.app/Contents/MacOS/gamecontrollerdb.txt` (replace)
   - Copy `Contents/MacOS/osx/libSDL2-2.0.0.dylib` → `FEZ.app/Contents/MacOS/osx/libSDL2-2.0.0.dylib` (replace)
   - Copy `Contents/MacOS/osx/libSDL3.dylib` → `FEZ.app/Contents/MacOS/osx/libSDL3.dylib` (new file)

4. Clear macOS Gatekeeper quarantine attributes on the copied dylibs (required if you downloaded them via a browser or AirDrop, since they are ad-hoc signed; `git clone` and `curl` do not set `com.apple.quarantine`):
   ```bash
   xattr -d com.apple.quarantine \
     "$HOME/Library/Application Support/Steam/steamapps/common/FEZ/FEZ.app/Contents/MacOS/osx/libSDL2-2.0.0.dylib" \
     "$HOME/Library/Application Support/Steam/steamapps/common/FEZ/FEZ.app/Contents/MacOS/osx/libSDL3.dylib"
   ```

### Steam Input
The fix works out of the box with Steam Input **enabled** or **disabled**:
- **Steam Input enabled:** Respects `SDL_GAMECONTROLLER_ALLOW_STEAM_VIRTUAL_GAMEPAD`, `SDL_GAMECONTROLLER_IGNORE_DEVICES` (preventing double inputs), and `SteamVirtualGamepadInfo`, resolves the underlying controller's PlayStation/Xbox button prompts (refreshing dynamically if Steam updates the virtual gamepad slot), and routes FEZ's independent left/right motor vibration puzzles through Steamworks `SteamInput001::TriggerVibration`.
- **Steam Input disabled:** Uses direct native SDL3 HIDAPI / MFi / IOKit access.

> **macOS Troubleshooting:** If Steam Input virtual controllers do not respond, check **System Settings → Privacy & Security → Input Monitoring** (and **Bluetooth**, if wireless) for **Steam**, or disable Steam Input for FEZ (**Properties → Controller → Disable Steam Input**) to use direct native SDL3 mode.

### Uninstalling / Reverting
Restore the `.bak` files and remove `osx/libSDL3.dylib`:
```bash
FEZ_MACOS="$HOME/Library/Application Support/Steam/steamapps/common/FEZ/FEZ.app/Contents/MacOS"
mv "$FEZ_MACOS/gamecontrollerdb.txt.bak" "$FEZ_MACOS/gamecontrollerdb.txt"
mv "$FEZ_MACOS/osx/libSDL2-2.0.0.dylib.bak" "$FEZ_MACOS/osx/libSDL2-2.0.0.dylib"
rm -f "$FEZ_MACOS/osx/libSDL3.dylib"
```
Alternatively, delete `osx/libSDL3.dylib` and run **Verify integrity of game files** in Steam.

### Compatibility & Licensing
- Universal binaries (`x86_64` + `arm64`), built targeting macOS 11+ (tested on macOS 27.2.1 `26B131`).
- These changes were generated by Gemini Neon.
- `SDL3`, `sdl2-compat` (modified to bridge legacy `SDL_Haptic*` calls to `SDL3_RumbleJoystick` and provide legacy macOS Sony GUIDs in `SDL_JoystickGetGUID()`), and `SDL_GameControllerDB` (`gamecontrollerdb.txt`) are licensed under the **zlib license**.
