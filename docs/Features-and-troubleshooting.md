# Features, controls and troubleshooting — v0.5.1

[Overview](../README.md) · [Installation](Installation.md) · [Hosting and Playit](Hosting-and-Playit.md) · [v0.5.1 changes](Version-0.5.1.md)

## Manager

- **Overview:** verified running state, uptime, connected players and performance.
- **Settings:** name, welcome, map, player slots, network and FPS. Advanced for Nerds contains experimental capacity and network controls.
- **Server Browser:** discovery, join, matching client install/remove, content requirements and update checks.
- **Players / moderation:** kick, warn, ban, whitelist; roles control remote staff privileges. Reported Steam IDs are not proof of identity.
- **Roles & Ranks:** persistent staff credentials, custom roles, XP and ranks, offline native runtime update. Rank eligibility for vehicles is advisory, not enforced by the native shop.
- **Maps, Vehicle Mods and Collections:** import trusted Workshop content that is locally downloaded; matching content required on each client.
- **Console, schedules, backups:** manage the native server, scheduled restarts, world backups and restore.

## In-game controls (matching v0.5.1 browser)

| Control | Behaviour |
| --- | --- |
| F7 | Server discovery and join; collection link when configured |
| F8 | Role-gated staff menu; only granted staff can use authorised actions |
| Enter | Open/send chat |
| Page Up/Down or wheel | Scroll chat history |
| / | Command suggestions (commands depend on server and role) |
| Up/Down, Tab | Navigate and complete command suggestions |

Chat supports compatible-server staff/private messages, rank displays and permission-controlled commands. Roles and player XP persist via the server's stored data and a local protected player credential; do not share credentials. Role changes and enforcement depend on the matching client and server.

## Dynamite capacity

Default is 3. In the corrected v0.5.1 Manager, Advanced for Nerds → Dynamite placement limit accepts 3–12 on the exact supported game build. Stop/update the runtime and install the corrected browser first. F7 shows the advertised server limit and active browser limit. When they differ, JOIN offers one-shot next-launch preparation. Approve, quit the normal game, relaunch through Steam within ten minutes, then press F7 and JOIN again. This does not require a manual TOML edit. Restart normally or prepare for a default server to return to 3.

The prior initializer-only implementation could report 8 while placement still stopped at 3. Corrected source changes all eight verified capacity instruction sites and enforces a new capability for raised-limit clients. Placement, multiplayer replication and save/load are awaiting live acceptance. Do not use an earlier release to test these fixes, and keep cap 3 on production worlds until acceptance.

## Dedicated host nameplate

Corrected v0.5.1 filters the dedicated hidden host's player slot after a dedicated Welcome. It does not globally disable HUD/player names, rename the server, or intentionally remove Mobile Respawn Point labels. Use matching updated browsers on all clients. Verify the real server name remains in F7, the dedicated host marker and distance are absent in-world, and the Mobile Respawn Point and other players remain visible. Live visual testing is pending.

## Common problems

- **F7 missing or old browser behaviour:** close the game, use the matching setup instead of copying DLLs, and reopen through Steam. Check the version and game build. Approve verified old-browser recovery only for the recognised previous dedicated browser. Do not overwrite unrelated version.dll/dxgi.dll.
- **Dynamite still caps at 3:** verify the corrected server shim was installed into the existing instance, the corrected browser was reinstalled, and F7 preparation shows matching limits after restart. An earlier binary cannot demonstrate the corrected behaviour.
- **Server name still visible:** make sure the matching corrected browser is installed and the server is actually dedicated with hide_server enabled. Test the three label categories separately. Do not switch off the entire HUD.
- **F7 listing has no query response:** check actual UDP query/gateway target and running state. For Playit, check agent status, assigned endpoint and protocol. Never expose admin TCP to solve query failures.
- **Content missing or map fails:** verify the exact map/mod versions on host and client, Steam downloads finished, and supported map type. Loader-backed maps may require a compatible trusted external loader and explicit join preparation.
- **Server doesn't resume old world:** verify selected instance and unchanged advertised identity; do not overwrite or merge existing save directories. Stop the instance and make a backup before recovery.
- **Instance selector locked:** switching instances is offline-only; stop the hosted instance first.
- **Old Manager after update:** extract the complete new ZIP in a new folder and launch that executable. Keep both components on the same release generation.

## Reporting bugs

Report Manager and Browser distribution versions, game build, map, whether dedicated/normal hosting, exact reproduction steps and sanitised relevant lines from the Manager, dtserver or dtclient logs. Do not post public IP/endpoint details, credentials, private directory keys, save data or player private information. For current release availability, use [Releases](https://github.com/N0M4Dcode/Dirt-Town-ServerManager-In-game-Browser/releases).
