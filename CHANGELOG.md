# Changelog

All notable releases of **Golfcard** are documented in this file.

## [v0.4.0] - 2026-12-30

### Added
- **Optional Scramble 2v2 handicaps & Slope/SSS:** Added a *"Use handicaps for Scramble"* option in round setup using the official WHS 2-player Scramble formula (`35%` lower + `15%` higher playing handicap, after optional Slope/SSS tee adjustment), with a live team handicap & stroke-difference preview, net hole scoring, `-1` stroke badges, and round draft persistence.

### Fixed
- **Hi-Low 2v2 handicap display:** Player raw indexes and Slope/SSS-adjusted course handicaps now display in parentheses next to each player's name on the Hi-Low scoring screen, matching Chouette and Vs par.

## [v0.3.0] - 2026-12-18

### Changed
- **New app icon:** Replaced the default launcher icon with a custom tactile 3D Golfcard scorecard & golf ball icon, complete with Android adaptive layers (transparent foreground + fairway green `#176b4d` background) and an Android 13+ Material You monochrome themed icon.

## [v0.2.0] - 2026-12-18

### Added
- **JSON backup & restore:** Export all courses, players (handicap indexes, tees, favorites, play counts), game history, active round drafts, and language preferences to `Downloads/Golfcard/golfcard-backup-YYYY-MM-DD_HHmmss.json`, with an option to share the file.
- **Automatic backup discovery:** The Import screen automatically lists local `golfcard-backup-*.json` files newest-first (highlighting the latest backup), previews item counts before restoring, and includes a file browser pre-focused on `Downloads/Golfcard` for migrating from older installs or another device.

## [v0.1.0] - 2026-12-15

Initial official release (`com.kaze.golfcard`).

### Highlights
- **Game modes:** Chouette (3–4 players), Scramble 2v2, Play Against Par (1–4 players), and Hi-Low 2v2.
- **Handicap & course support:** Custom courses, Slope/SSS tee ratings with course handicap adjustment, Stableford scoring, starting hole selection, and looping rounds back to hole 1.
- **Scorecard & sharing:** Traditional paper-style scorecard with Gross / Vs par toggle, PNG image export, and WhatsApp text sharing.
- **Offline-first & bilingual:** Works fully offline with saved courses, favorite players, resumable drafts, and French / English UI.
- **In-app updates:** Automatic update notifications and one-tap APK download & install from GitHub Releases.
