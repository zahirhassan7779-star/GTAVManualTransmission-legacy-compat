# GTAV Manual Transmission (Legacy Compatibility Fork)

This unofficial compatibility fork updates the archived Manual Transmission 5.6.1 source for GTA V Legacy on Windows. The original author maintains the current official version through Patreon.

**GTA V Legacy 1.0.3889.0 prerelease**

- [Download the 3889 install ZIP](https://github.com/mbn-code/GTAVManualTransmission-legacy-compat/releases/download/legacy-preview-3889/GTAV-Legacy-3889-Preview.zip)
- [Report Story Mode results in the pinned test issue](https://github.com/mbn-code/GTAVManualTransmission-legacy-compat/issues/1)

## Important Attribution

- Original project: `Manual Transmission` for GTA V
- Original creator/publisher: `ikt` (GitHub: `ikt32` / historically `E66666666`)
- Original archived repository: <https://github.com/ikt32/GTAVManualTransmission>
- Original mod page: <https://www.gta5-mods.com/scripts/manual-transmission-ikt>
- Official Patreon (current development/support): <https://www.patreon.com/ikt>

I am **not** the original creator of this mod.

## Purpose of This Fork

- Preserve a small compatibility patch set for the archived version.
- Improve startup stability on newer game builds.
- Keep keyboard/wheel input paths usable where possible on GTA V Legacy updates.

This is **not** a full replacement for the creator's current maintained builds.

## Current Scope

- This update targets GTA V Legacy PC build **1.0.3889.0** in Story Mode. Install the matching [Script Hook V and ASI loader](https://www.dev-c.com/gtav/scripthookv/).
- Recent Legacy builds use the game's native steering controls for wheels. Custom steering corrections and steering-wheel animation may differ from older builds.
- Best-effort compatibility fixes only.
- No guarantee of full feature parity with official/patreon releases.
- Some wheels/devices may still require additional tuning or driver setup.

## Respect for Original Author

If the original creator (`ikt`) wants this repository removed or adjusted, please contact me and I will take it down or update it promptly.

## Build and install

Use Visual Studio 2022 or its Build Tools with the Desktop development with C++ workload. From a Visual Studio Developer Command Prompt, run:

```bat
git clone --recurse-submodules https://github.com/mbn-code/GTAVManualTransmission-legacy-compat.git
cd GTAVManualTransmission-legacy-compat
msbuild Gears.sln /m /p:Configuration=Release /p:Platform=x64
```

Copy `Gears/bin/Gears.asi` and `stage/ManualTransmission` into the GTA V Legacy folder beside `GTA5.exe`. Keep your existing `.ini` files when upgrading. `WheelSetup/bin/WheelSetup.exe` is an optional wheel diagnostics tool.

The Release build uses the SDK files bundled with the repository. At runtime, install the [DirectX End-User Runtimes (June 2010)](https://www.microsoft.com/en-us/download/details.aspx?id=8109) if Windows reports that `XINPUT1_3.dll` is missing.

## Notes

- Single-player modding only. Do not use in GTA Online.
- Always keep a backup of your GTA V folder and settings before testing.

## Known Issues / Troubleshooting

**"Wheel NOT CONNECTED" or Steering Not Working**
- If your wheel (e.g., Logitech G920) is reporting as disconnected in the `Gears.log` despite the pedals working, try the following:
  1. Open Windows Game Controllers (`joy.cpl`) and ensure your wheel is recognized.
  2. If G HUB is problematic, install the older **Logitech Gaming Software (LGS 9.02)**.
  3. Rebind your wheel in the in-game Manual Transmission menu to refresh its GUID in `settings_wheel.ini`.
  4. Temporarily disconnect any other DirectInput gamepads/macro pads (like keyboard USB passthroughs) while configuring the wheel.
  5. Use a direct motherboard USB port, not a hub.
- The latest fallback logic for newer game builds will try to aggressively re-bind steering axes dynamically when an outdated GUID is found, but the wheel must still be properly exposed to Windows DirectInput.
