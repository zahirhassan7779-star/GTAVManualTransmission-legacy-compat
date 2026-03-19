# GTAV Manual Transmission (Legacy Compatibility Fork)

This repository is an unofficial compatibility fork of the archived `GTAVManualTransmission` project, updated only to help the older open-source version run in a basic state on newer GTA V Legacy PC builds.

## Important Attribution

- Original project: `Manual Transmission` for GTA V
- Original creator/publisher: `ikt` (GitHub: `ikt32` / historically `E66666666`)
- Original archived repository: <https://github.com/ikt32/GTAVManualTransmission>
- Original mod page: <https://www.gta5-mods.com/scripts/manual-transmission-ikt>
- Official Patreon (current development/support): <https://www.patreon.com/ikt>

I am **not** the original creator of this mod.

## Purpose of This Fork

- Preserve and share a minimal "gets it working" patch set for the archived OSS version.
- Improve startup stability on newer game builds.
- Keep keyboard/wheel input paths usable where possible on GTA V Legacy updates.

This is **not** a full replacement for the creator's current maintained builds.

## Current Scope

- Best-effort compatibility fixes only.
- No guarantee of full feature parity with official/patreon releases.
- Some wheels/devices may still require additional tuning or driver setup.

## Respect for Original Author

If the original creator (`ikt`) wants this repository removed or adjusted, please contact me and I will take it down or update it promptly.

## Download / Use

- Clone this private fork and build from source (Visual Studio 2022).
- Required dependency: DirectX SDK (June 2010) for XInput 1.3.

Build outputs:

- `Gears.asi` (main script, place in GTA V root)
- `WheelSetup.exe` (wheel input/debug companion)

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
