# PremiumGuard (backup-only)

Server-side Fabric project scaffold for periodic backups of player-related world data.
It does **not** change Minecraft authentication, UUIDs, or online-mode.

## Important
- This is source code, not a prebuilt or tested JAR.
- The Minecraft/Fabric versions in `gradle.properties` are placeholders based on the versions supplied in the conversation. Confirm that these coordinates exist and are compatible before relying on the build.
- Backups copy files from the server world directory. Stop the server before restoring. Keep independent full-world backups too.
- Player data files are copied as-is; this does not migrate UUIDs or merge player profiles.

## Build with GitHub
1. Create a GitHub repository and upload all files in this folder.
2. Open **Actions** and enable workflows if prompted.
3. Run **Build PremiumGuard** (or push a commit).
4. Download the `premiumguard-jar` artifact from the completed workflow.

## Install
Put the built JAR in the server's `mods` folder. Put `premiumguard.json` in `config/premiumguard.json`.
Restart the server and inspect `logs/latest.log`.

## Config
`protectedPlayers` is informational for this backup scaffold. Verify UUIDs against the server's authoritative online-mode profile data before relying on them.
