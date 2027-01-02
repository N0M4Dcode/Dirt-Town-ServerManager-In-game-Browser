# Dirt Town ServerManager & In-Game Browser — v0.5.1

**Unofficial dedicated-server manager and F7/F8 browser for Dirt Town, by N0M4Dcode.**

Run a separate Windows dedicated server without keeping your normal Steam game open. Manage your world, players, roles, content, backups and network settings in one desktop application, and let players find and join through the in-game F7 browser.

## Current version

**v0.5.1 is the current corrected development/testing version.** Its Windows packaging and multiplayer acceptance are pending. The newest publicly downloadable matching pair is v0.5.0-test.6; use the same Manager/browser generation on the host and players. Do not use earlier binaries as a substitute for the v0.5.1 fixes.

- [Manager downloads](https://github.com/N0M4Dcode/Dirt-Town-ServerManager-In-game-Browser/releases)
- [Browser downloads](https://github.com/N0M4Dcode/Dirt-Town-ServerManager-In-game-Browser/releases)
- [Wiki](https://github.com/N0M4Dcode/Dirt-Town-ServerManager-In-game-Browser/wiki)
- [Installation and upgrades](docs/Installation.md)
- [Hosting, Playit and networking](docs/Hosting-and-Playit.md)
- [Features, controls and troubleshooting](docs/Features-and-troubleshooting.md)
- [v0.5.1 changes and acceptance checklist](docs/Version-0.5.1.md)

## Requirements

- Windows x64 and a legitimate Steam installation of Dirt Town.
- Game build **27535554** (Dirt Town 0.2.0); later game updates may require a new runtime.
- Matching native upstream dtserver/dtclient **0.6.0**. Manager and browser distribution version for this guide: **0.5.1**.
- Space for the isolated server copy and backups. Packaged builds do not require Python, Visual Studio, or a separate general-purpose mod loader for the F7 browser.

## Quick start

### Hosts

1. Extract the complete Manager ZIP into its own folder and open `DirtTownServerManager.exe`.
2. Select or locate your Steam Dirt Town installation.
3. Select an instance in the instance dropdown, or create a new one. Choose a map and configure the server name, slots, network and FPS.
4. For an existing v0.5.1 testing instance, stop it and choose **Roles & Ranks → Update existing instance runtime** before starting with the corrected build. The runtime updater makes a backup; your world does not need to be recreated.
5. If you want internet players via Playit, configure **Settings → Play online with friends → Set up tunnel**. Copy the actual local gateway address shown by the Manager and paste the assigned public endpoint. Do not tunnel the admin port.
6. Start Server. Wait for verified Idle/Active status.

### Players

1. Close Dirt Town.
2. Extract the matching standalone browser ZIP; run `DirtTownBrowserSetup.exe`. If using the Manager, choose **Server Browser → Install client** instead.
3. Choose **Install / upgrade** and select the Steam game folder. The installer prefers `dxgi.dll` to leave unrelated `version.dll` mod loaders intact. With the corrected v0.5.1 installer, confirm the older-browser recovery prompt only if it identifies your previous dedicated browser. Never copy both DLLs into the game.
4. Launch Dirt Town through Steam, press **F7**, add/select the host's server ID or endpoint and choose JOIN. Playit guests do not need to install Playit or the hosting Manager.
5. Staff with an assigned role can use **F8**; player chat is opened with **Enter** in v0.5.1.

## What is new in v0.5.1

- Offline instance selector and last-instance restoration.
- Workshop collection preview/import controls and clickable F7 collection link.
- One-shot F7 preparation for the server's dynamite capacity, without editing config files.
- Corrected native capacity instruction sites on the exact supported game executable, rather than only the original initializer. Default cap stays 3; 4–12 is experimental. Live placement and replication must be verified.
- Dedicated host-only world nameplate filter. It targets the hidden host slot, not every player label or the Mobile Respawn Point. The real server name remains in F7. Live visual acceptance is pending.
- Verified older-browser recovery with permanent backup; matching current browser preferred over an older cached copy with the same release label. Existing unrelated loaders are preserved.
- IP/port query error handling and reconnect protection during shutdown.

Earlier functionality includes direct joining, dedicated isolated worlds, Playit gateway, player moderation, role-gated F8 tools, private staff chat, persistent staff credentials and XP progression.

## Experimental limits

This is community-developed dedicated-server software, not official matchmaking. The native server still occupies an internal game seat; the total game capacity currently supports at most 8 experimentally, including that seat. Reported player Steam IDs are not cryptographic proof of identity. Use trusted testers and protect admin/control endpoints. A raised dynamite limit, loader-backed maps, and expanded player counts need real multiplayer testing. Vehicle rank eligibility is advisory; native purchase/use blocking is not implemented. Do not assume the game has native day/night, arbitrary teleport/fly, or reconnect-position persistence merely because they are planned.

## Releases

The planned regular release assets are:

| Component tag | Asset |
|---|---|
| `manager-v0.5.1` | `DirtTown-DedicatedManager-Windows-v0.5.1.zip` |
| `browser-v0.5.1` | `DirtTown-InGameBrowser-Windows-v0.5.1.zip` |

These names are **not download availability claims**. Both packages and their SHA-256 checksums will be published only after building and accepting the matching Windows outputs. Until then, the [Releases page](https://github.com/N0M4Dcode/Dirt-Town-ServerManager-In-game-Browser/releases) remains authoritative for downloads.

## Discord invite
https://discord.gg/m4Y8YWtXzs
for general chat and issue reports. 
**Remember** to have screenshots and logs of any issue you have with any of my apps

## Credits

- **N0M4Dcode** — Windows Manager, UX, content preparation and integration.
- **[EvanTrow/dirt-town-server](https://github.com/EvanTrow/dirt-town-server)** — upstream native dedicated runtime and client browser (GPL-3.0). Modified native binaries are distributed with their corresponding source and notices.
- Dirt Town and Steam belong to their respective owners. This unofficial project does not include the commercial game.
