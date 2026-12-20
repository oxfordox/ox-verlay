# Ox-verlay

Windows appclication for Star Citizen.

**[Download the latest release](https://github.com/oxfordox/ox-verlay/releases/latest)** · Windows x64 · portable ZIP, no installation

## Features
- **On-screen player lookup:** recognizes player names from the game screen and shows verified player information in an overlay.
- **Player Search:** search public RSI profiles and your local player library. View public organisation details, Squadron Battle statistics, encounter history, notes, and saved clips.
- **Review Players:** manage encountered players, categories, linked accounts, and player records in your local library.
- **Organisation categories:** mark pilots Neutral, Friendly, Hostile, or assign one of two custom categories.
- **Arena Commander Elo:** track local ratings from Free Flight kills, deaths, and ties. Statistics include a leaderboard, matchups, rating development, and recent fights.
- **Replay recording:** save replay-buffer footage manually or automatically for Arena Commander clips. Continuous saving can split long sessions into consecutive parts.
- **Fight logs:** optionally save a `.oxfight` timeline alongside each automatic Arena Commander clip.
- **MEDIA:** browse, search, sort, and play saved clips.
- **HUD menu:** access Player Search, Review Players, and team information in game.
- **Stream Deck plugin:** control overlay and recording features, use the Ranked switch, and access supported ship controls.

## Getting started
1. Download the ZIP above and extract it to a folder of your choice.
2. Run `Ox-verlay.exe`. Windows may warn that the app is unsigned; choose **More info → Run anyway** if you trust the download.
3. Start Star Citizen and configure capture areas and keybinds in Ox-verlay. The illustrated Help page covers the settings.
4. Optional: double-click `Stream Deck/Ox-verlay.streamDeckPlugin` to install the included plugin.
To update, use **Check GitHub now → UPDATE** in the app, or extract the complete new ZIP over your existing installation. Back up `Ox-verlay-data` first; it contains your settings and player data. Local Elo starts fresh with your first Arena Commander fight on v0.9.8.

## Privacy
Player data, Elo ratings, and recordings are stored locally on your PC. Player lookup and Player Search use public RSI information. Update checks and downloads use GitHub. Optional Star Citizen telemetry is read-only and processed locally. Fight logs are off by default; when enabled, inputs are recorded only while Star Citizen is in the foreground.

## Disclaimer
Ox-verlay is a fan-made tool and is not affiliated with Cloud Imperium Games or Roberts Space Industries. Star Citizen® is a registered trademark of Cloud Imperium Rights LLC.
