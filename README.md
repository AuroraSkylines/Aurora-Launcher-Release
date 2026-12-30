# Aurora Launcher

One launcher for the games by AuroraSkylines: Elmiral, Elmiral Wilds, Dustwake, DAMN IT!, Wildborn, Scrapline,
Pew Pew Duel and Modellbahn-Werkstatt.
Library, install, update, uninstall, patch notes and play time per game.

## Download

- **[AuroraLauncher-Setup.zip](https://github.com/AuroraSkylines/Aurora-Launcher-Release/raw/main/AuroraLauncher-Setup.zip)**:
  unzip it and start `AuroraLauncher-Setup.exe`. The launcher installs itself to
  `%LOCALAPPDATA%\Programs\AuroraLauncher` (no admin rights) and adds a desktop and Start menu shortcut.
- Already playing Elmiral or DAMN IT! with their own launcher? Just start it: it updates itself into the Aurora Launcher
  and keeps your installed game where it is.

Save games stay where each game keeps them and are never touched by the launcher.
Uninstall: Windows Settings > Apps > Aurora Launcher (your games and saves stay).

## Files

- `catalog.json`: the list of games and the current launcher version
- `launcher/<version>/AuroraLauncher.exe.gz`: launcher self-update (gzip, sha256 in catalog.json)
