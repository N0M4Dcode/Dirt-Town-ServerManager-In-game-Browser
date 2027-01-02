# Installation and upgrades — v0.5.1

[Project overview](../README.md) · [Hosting and Playit](Hosting-and-Playit.md) · [Troubleshooting](Features-and-troubleshooting.md)

**Status:** corrected v0.5.1 is in testing; its final Windows packages are not yet published. The public Releases page currently offers the matching v0.5.0-test.6 prereleases. The newer recovery and automatic F7 dynamite preparation steps below describe the corrected v0.5.1 build only.

## Requirements

Windows x64, compatible Steam game build 27535554, a legitimate Dirt Town install and enough storage for a second isolated runtime and backups. Wire/runtime version 0.6.0. End-user ZIP releases include necessary runtime components; no development tools or general-purpose mod loader are needed to use F7.

## Host and Manager

1. Download the matching Manager ZIP from [Releases](https://github.com/N0M4Dcode/Dirt-Town-ServerManager-In-game-Browser/releases) once available. Verify the published SHA-256 checksum if supplied.
2. Extract the entire ZIP into a dedicated folder (not into Steam). Run DirtTownServerManager.exe. Select your Steam game if detection fails.
3. Stop the server before changing the selected instance, content or runtime. The offline instance dropdown remembers the selected instance.
4. Set up the new instance or select an existing one. Configure server name, site/map and slots in Settings. The manager prepares a private copy of your licensed game for hosting; it does not replace the normal Steam game.
5. Start the server. Confirm Idle or Active and verified telemetry. You can close your normal player game while the dedicated server continues running.

## Upgrade without losing your existing world

1. Back up the world from the existing Manager; stop the instance and close the previous Manager. Do not delete the instance's directory or re-import its save solely to update.
2. Extract the new Manager ZIP to a fresh folder and launch it. Select the original instance. In v0.5.1, use **Roles & Ranks → Update existing instance runtime**. Confirm the offline update; it backs up the old verified shim and manifest.
3. Keep saved settings, server identity and Playit endpoint unchanged unless you intend to migrate them. The runtime updater is not a save migration.
4. Close the normal Steam game. Use **Server Browser → Install client** to update the normal game browser.
5. Restart the selected instance, then launch Dirt Town through Steam and press F7.

Managed instance data uses %LOCALAPPDATA%\DirtTownServerManager\instances. Earlier generations use %LOCALAPPDATA%\N0M4Dcode\DirtTownDedicated\instances; let the Manager handle its migration rather than manually merging two populated roots. Keep an independent backup.

## Standalone F7/F8 browser

1. Close Dirt Town completely.
2. Download and extract the matching browser ZIP. Run DirtTownBrowserSetup.exe.
3. Choose the Steam game directory with Browse when necessary; select Install / upgrade. The included verified DXGI and version proxy variants are alternative loading methods. The installer prefers DXGI, so other version.dll mod loaders are untouched.
4. If corrected v0.5.1 detects a likely older dedicated browser whose hash is unknown, it prompts with the path and fingerprint. Confirm only if it is your old dedicated browser. It keeps a separate verified backup and installs one compatible variant. Unrelated DLLs are never automatically removed. If both slots are occupied by other loaders, installation refuses safely.
5. Start the game through Steam. At the main menu press F7. Add the host's public hostname:port or server ID, select the server and JOIN. F8 opens admin only when a role is granted. The manager's networking/role functions do not require a separate mod loader on a vanilla map.

Do not manually copy both DLLs or delete an unknown proxy. Remove browser via the setup app or Manager only after closing the game. To recover a stale DLL in an earlier release, use that browser's verified uninstaller or wait for the corrected recovery installer; do not rename unknown mod loaders just to force installation.

## Workshop content

With the server stopped, import standard locally downloaded Workshop items using Maps or Vehicle Mods. In v0.5.1, the collection dialog previews imported members, missing downloads, maps and unsupported nested items. Steam handles subscriptions/downloads. F7 can open the advertised collection. Each client must have the required matching map/mod versions. Loader-backed maps are separate experimental integrations and require the trusted author's exact package and compatible external loader. Do not run unknown native code.

## Release verification

The corrected package is not interchangeable with earlier DLLs even if its native wire version is identical. For v0.5.1, check the actual installer/package version and release hashes. Reinstall the matching client on every player PC. A raised-capacity server requires the corrected browser, not an earlier client that merely reports the configured number. Test a disposable world first.
