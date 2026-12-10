# Changelog

All notable changes to Fitclip are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.3.0] - 2026-12-02

### Added
- Queue keeps finished files for one click re-compress when a Discord limit changes
- Optional hardware encoder (NVENC, QuickSync) with an automatic fallback

### Changed
- Bitrate planner accounts for container overhead, so big clips land closer to the limit without going over

## [1.2.0] - 2026-11-29

### Added
- Queue keeps finished files for one click re-compress when a Discord limit changes
- Optional hardware encoder (NVENC, QuickSync) with an automatic fallback

### Changed
- Bitrate planner accounts for container overhead, so big clips land closer to the limit without going over

## 1.1.5 — 10 December 2026

A maintenance release.

### Fixes

- Trim export keeps audio in sync on 144 fps clips
- Clipboard paste works from capture tools

## 1.1.4 — 09 December 2026

A maintenance release.

### Fixes

- Trim export keeps frame accuracy on 144 fps clips
- Clipboard paste works after a fullscreen session

## 1.1.3 — 07 December 2026

A maintenance release.

### Fixes

- Trim export keeps audio sync on 60 fps clips
- Clipboard paste works from fullscreen capture tools

## 1.1.2 — 06 December 2026

A maintenance release.

### Fixes

- Trim handles clips with variable frame rate
- Export keeps audio sync on 4 GB files

## 1.1.1 — 05 December 2026

A maintenance release.

### Fixes

- Trim preview loads before the full file is buffered
- Export keeps source timestamps on long clips

## [1.1.0] - 2026-11-29

### Changed
- Two-pass encoder now resolves target bitrate before opening the file, which fixes a crash on 10-bit HEVC clips
- Trim thumbnails load in the background, so 4 GB files open without a freeze

### Fixed
- Clipboard copy on Windows 11 24H2
- Rare keyframe drift when trimming the first two seconds of a Medal clip

## [1.0.0] - 2026-11-27

### Added
- Compress screen: source size, predicted result size and a meter against the upload limit.
- Discord presets: 20 MB Free, 50 MB Nitro Basic, 500 MB Nitro, plus Custom (any size, e.g. 10 MB, or 100 MB for Boost Level 3 servers).
- Two-pass bitrate planning from target size and clip length, with a 3% safety margin (1–8% configurable).
- Automatic resolution and frame rate: the largest of 1080p / 900p / 720p that keeps at least 0.07 bits per pixel, a 30 fps fallback, then 540p / 480p / 360p.
- Trim strip with real thumbnails and teal handles; Precise cut screen with frame stepping, exact or keyframe cut, audio fades and waveform.
- Link import through bundled yt-dlp: Twitch clips, highlights and VODs, Medal, YouTube and Shorts, and other public sites yt-dlp supports.
- Copy the finished file to the clipboard for pasting into Discord.
- Batch queue with drag and drop of files and folders, two jobs at a time, skips clips that already fit.
- Output settings: H.264 / H.265 / AV1; Auto / CPU x264 / NVENC / Quick Sync / AMF (VideoToolbox on macOS); resolution cap, frame rate, AAC bitrate, container, loudness normalization, fast start.
- Settings and history: output folder, file name pattern, "Fit for Discord" Explorer menu entry, update checks, English and Spanish UI.
- Windows installer and portable zip, macOS universal DMG, Linux AppImage and .deb.

[Unreleased]: https://github.com/DirectorEliminate/fitclip/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/DirectorEliminate/fitclip/releases/tag/v1.0.0
