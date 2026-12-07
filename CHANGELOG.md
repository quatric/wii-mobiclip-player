# Changelog

## Unreleased

- Control Pad Left/Right jump back/forward 10 seconds during playback (also while paused), with a position bar. Mobiclip files land on the nearest key frame. Not available for files with PCM audio.

## v1.3 — 2026-11-19

- Input now uses libwiiinput (renamed from libinput-wii).
- Added a single-serving preview build (`wii-mobiclip-player-preview.dol`) for trying a video in Dolphin.
- Releases include the preview .dol alongside the Homebrew Channel zip.

## v1.2 — 2026-10-18

- Checks GitHub for a newer release once at boot and says whether one is out (B skips the check). A installs it over this copy and returns to the loader; failures are quiet.
- Releases include a Homebrew Channel zip, which the updater installs from.
- Added USB keyboard support; all controller and keyboard input goes through libinput-wii, updated to the latest version.
- `boot.dol` is a compressed self-extracting .dol and no longer hangs on boot in Dolphin.

## v1.1 — 2026-08-28

- Added THP video playback with DSP/THP ADPCM audio.
- Added PPM and KWZ Flipnote animation playback.
- Added optional Wii U GamePad, Wii U Pro Controller, and wired DualShock 3 support.
- Streamed Mobiclip audio and THP video with bounded memory use instead of retaining duration-sized media data in RAM.
- Added a bounded PCM video pipeline to prevent playback stalls and audio underruns.
- Fixed Mobiclip reference-frame selection for files produced by current Mobipeg builds.
- Fixed THP playback falling permanently behind when full-resolution JPEG decoding misses a presentation deadline.
- Fixed audio initialization and replay behavior across supported codecs.

## v1.0 — 2026-06-28

- Initial Wii Mobiclip playback release.
