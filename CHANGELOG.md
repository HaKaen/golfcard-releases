# Changelog

All notable releases of **Golfcard** are documented in this file.

## [v0.5.1] - 2026-12-30

### Changed
- **Scramble 2v2 net lead `Score`:** Replaced the raw `Pts` column in the live hole recap with `Score`, displaying the net match lead for the leading team (`+1` / `—`, or `0` when tied).
- **Hi-Low 2v2 (2 balles) `Points | Birdies | Score`:** Renamed and clarified the live hole recap columns so `Points` shows net low/high ball points excluding bonuses, `Birdies` shows gross birdie/eagle bonus points, and `Score` shows the net lead between the two teams' totals (`+X` / `—`, or `0` when tied).
- **Cleaner team labels on scorecards & recaps:** Removed the redundant `Team 1` / `Team 2` (`Équipe 1` / `Équipe 2`) prefixes in favor of showing both player names (and handicaps) directly.

## [v0.5.0] - 2026-12-30

### Added
- **Unified live hole recap table:** Replaced the per-player/per-team recap cards below each hole with a single compact `SCORE` table showing cumulative gross (`Brut`) and net (`Net`) scores alongside mode-specific columns:
  - **Vs par:** `Brut`, `Net`, `SF`
  - **Chouette:** `Brut`, `Net`, `SF`, `Chouette` (sorted by standings)
  - **Scramble 2v2:** `Brut`, `Net`, `SF`, `Pts` (when handicaps are enabled; `Brut`, `Pts` in gross mode)
  - **Hi-Low 2v2 (2 balles):** `Brut` (gross low/high ball points), `Birdies` (birdie/eagle bonus points), `Net` (total net points with `+X` lead badge)

### Changed
- **Scramble 2v2 handicap strokes against par:** When Scramble handicaps are enabled, each team now receives its full WHS team handicap strokes against par on the hardest holes (matching Chouette, Vs par, and Hi-Low), keeping stroke badges, Net, Stableford (`SF`), and match-play points aligned.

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
