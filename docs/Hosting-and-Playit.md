# Hosting, Playit and networking — v0.5.1

[Overview](../README.md) · [Installation](Installation.md) · [Troubleshooting](Features-and-troubleshooting.md)

Use the same compatible version on every player PC. Dedicated hosting is experimental.

## First local test

Create a disposable instance on Valley. Bind to loopback for a one-PC local test. Choose separate free game/query/control ports. Start the server and wait for verified Idle/Active. Install the browser into the ordinary Steam game, launch via Steam and join using F7. Verify player count and movement before trying external networking.

For trusted LAN/VPN testing, use the host PC's assigned private IPv4 and configure the directory on that interface as appropriate. The private HTTP directory and admin/control TCP are not Internet-facing services.

## Playit internet hosting

The host needs the [official Playit agent](https://playit.gg/download/windows). Guests only need the matching F7 browser; they do not need Playit or the Manager.

1. Set up and authenticate the Playit agent on the host; keep it running in the background.
2. In the Manager use Settings → Play online with friends → Set up tunnel. The setup displays the actual local gateway endpoint to use. Create a **custom UDP** tunnel to that exact host/port. The game and query gateway may have distinct local ports: do not guess or use an example port.
3. Copy the assigned public hostname:port and paste it into the Manager's public endpoint field. Keep the existing game's identity/advertised endpoint if updating an existing populated world. Save/Start.
4. Give the public endpoint to a trusted guest. They add it directly in F7 and JOIN.
5. Test from a different internet connection. Confirm both the F7 name, query response/player count, and actual connection. Query success alone does not prove in-game traffic passes.

Do not expose or tunnel the TCP administration/control port, private directory or access keys. Leave the firewall enabled. Verify the assigned local target is listening before troubleshooting the public route. If the tunnel says its target is refused, check that the selected instance and gateway are actually running, the target protocol is UDP and the host/port exactly matches the Manager's setup panel.

## Direct/forwarded ports

If choosing manual port forwarding instead, use only the intended UDP game and query ports and restrict access to trusted testers wherever possible. Your configured ports may differ from defaults. Never forward TCP administration or private directory ports. A router behind CGNAT may not support inbound forwarding without ISP changes. Public aliases, Steam server IDs and browser listings are discovery, not authentication. Use whitelists, bans and trusted testers; avoid unrestricted public deployment while authentication and multiplayer testing are incomplete.

## Backups and safety

Stop a server before restoring a backup or changing map/instance. In the Manager choose the existing offline instance, create a world backup, then perform the required task. Retain the original endpoint and server identity unless intentionally migrating a world, as the runtime may select different save storage. Never share access keys, passwords, player data or the game's commercial files.
