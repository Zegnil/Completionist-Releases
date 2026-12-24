# Completionist 1.0

A free, independent Windows desktop achievement tracker by **Zegnil**. Organize your Steam library and find your next step toward 100%.

## Download

[Download Completionist 1.0.0 (Windows EXE)](https://raw.githubusercontent.com/Zegnil/Completionist-Releases/main/updates/1.0.0.0/Completionist.exe)

Windows 10/11 with .NET Framework 4.x. Save the EXE in a folder you can write to, then run it. The executable is unsigned; verify its SHA-256 against [update.json](https://github.com/Zegnil/Completionist-Releases/blob/main/update.json) before running it. Do not ignore a security warning if the file source or hash is unexpected.

## Features

- Steam library and achievement synchronization, game covers and achievement icons.
- Recently played, in-progress, completed, favorite and near-completion games; search, filters and sorting.
- Steam global achievement rarity, with color categories and rarest-first sorting.
- Per-game 100% roadmap, spoiler protection, custom checklists, notes, guide links and selected sourced walkthroughs.
- Player statistics, daily goals, unlock history, and automatic local backups.
- Dark theme by default; English, Slovak and Czech interface options.
- In-app update checks, optional Windows startup and background synchronization.

Roadmaps and guides are not complete verified walkthroughs for every title. General suggestions are marked as such. Steam percentages measure how many players unlocked an achievement, not its difficulty. Some images or localized descriptions may be unavailable from Steam. Missing art uses a neutral icon; untranslated objectives use English.

## First setup

1. Open Completionist and choose **Steam settings**.
2. Enter your SteamID64 (17 digits) and your own [Steam Web API key](https://steamcommunity.com/dev/apikey). Keep the key private. Completionist does not need your Steam password.
3. Ensure your Steam profile and game details are publicly visible for the integration.
4. Save, then select **Synchronize Steam**. Use **Check all games** to verify remaining titles.
5. Open any game for its achievements and roadmap.

Existing installations from version 0.5.0 onward can update in the application using **Check for updates**. If updating manually, close the previous version before replacing its executable. Your local library and preferences are retained.

## Data and privacy

Library data, configuration, cached images and backups are stored under `%LOCALAPPDATA%\Completionist`. The Steam API key is protected using Windows DPAPI for the current Windows user. Exported backups exclude Steam credentials. Backup files still contain personal game library and notes, so share them only if you intend to.

Completionist connects to Steam to fetch library and achievement information and images, and GitHub to check and download updates. Opening guide links sends you to the relevant external site in your browser. The app does not upload your local notes or backup files to GitHub.

## Feedback

For a bug report, note your app version, Windows version, affected game, expected result and actual result. Remove API keys and private data from screenshots or logs.

Completionist is free to use and the source code is not public. It is not affiliated with Valve or the publishers and developers of tracked games. Steam, game artwork, trademarks and third-party material belong to their respective owners.
