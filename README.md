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
