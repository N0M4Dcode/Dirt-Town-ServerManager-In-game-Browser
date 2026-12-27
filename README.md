# Dirt Town ServerManager & In-game Browser

**Unofficial experimental Windows dedicated server manager and F7 server browser for Dirt Town, developed by N0M4Dcode.**

Host an independent server instance without leaving your normal Steam player game open. Manage worlds, players, console messages, restarts, backups and content requirements in one desktop app; join servers through the desktop browser or the matching in-game F7 client.

> **Early access — v0.4.7-test.** The manager code has automated regression coverage. Local hosting, joining, server chat and scheduled restarts were verified in earlier builds. Internet multiplayer, larger player counts, custom-map client gameplay and Windows packaging of this revision still require live testing. This is not the game's official dedicated server software.

## Features

| Hosting | Joining and discovery |
| --- | --- |
| Separate server worlds and settings | Desktop server browser |
| Offscreen simulation; idle throttling | F7 in-game browser with matching client DLL |
| Player counts, uptime and status LED | Local/private directory and trusted direct internet invitations |
| Player moderation and live console | Map/mod requirement list and source links |
| Announcements and scheduled restarts | Workshop map preparation and version matching |
| Backup/restore and mini mode | Manual manager/browser release checks |

The manager checks GitHub releases at startup and has a separate **Check browser updates** button in its Server Browser page and the F7 in-game overlay. These checks notify and open the official release page; they do not install updates automatically.

## Requirements

- Windows x64 and a legitimate Steam installation of Dirt Town.
- Compatible Steam game build **27535554** (Dirt Town 0.2.0). A game update may require a new compatible runtime.
- Matching upstream dtserver/dtclient **0.6.0**, with this project's F7 overlay distribution **0.4.7-test**.
- Enough storage for the isolated server copy, maps and backups.
- No Python, Visual Studio, CMake, GitHub Actions, or other build tools are needed by users of the packaged release.

## Downloads and installation

See the [GitHub Releases page](https://github.com/N0M4Dcode/Dirt-Town-ServerManager-In-game-Browser/releases). If no assets are listed yet, the first public test release has not been uploaded.

### Server manager (hosts and players)

1. Download the **manager** Windows ZIP from Releases. Extract the entire archive into its own folder.
2. Open `DirtTownServerManager.exe`. It detects the game's Steam installation; use **Locate game** if needed.
3. A host opens **Settings**, selects a server instance, name, world and player slots, and clicks **Start Server**. The first start builds an isolated local copy of your legitimate installed game without modifying personal saves.
4. Wait for **Idle** or **Active** and confirmed isolated runtime telemetry. The normal Steam player game can remain closed.
5. Players who only want to join can use this same manager without starting a server.

### In-game browser (F7)

The manager ZIP already includes the compatible browser runtime. The separate browser ZIP is available for users who need only the client.

**Recommended installation:** close the ordinary player game, open the manager's **Server Browser → Install client** and confirm. It verifies the runtime and refuses to overwrite an unrelated loader DLL. You can use **Remove client** to reverse the matching installation.

**Standalone installation:** with the game closed, locate Dirt Town through Steam (Manage → Browse local files). Copy the browser release's `version.dll` into the directory containing `dirttown.exe` **only if no other version.dll is already installed**. Use the manager to verify, upgrade or remove an existing client, rather than overwriting it blindly. Launch Dirt Town and press **F7** at the main menu.

Keep the manager open for managed directory/content requirements and public invite listings in F7. A normal unmodified client cannot join this runtime. Direct/manual joins can bypass client-side checks, so use the managed listing for Workshop content.

## Hosting a local or private-network server

1. Under **Settings → Network & performance settings**, leave **Public IPv4** blank. The default local bind is `127.0.0.1` for testing on one PC.
2. For a trusted LAN, bind to the IPv4 assigned to the host PC, and use **Directory settings → Host trusted LAN / VPN directory** with the same private IPv4.
3. After the server is verified, copy a **private directory invite** and give it to your trusted tester. In the other manager, paste it using **Connect using private invite**.
4. Select the listing, install/prepare the required content, and join.

The directory is a private HTTP service with an access key, not public Steam matchmaking. Do not expose or forward it to the Internet.

## Trusted public Internet test (no VPN)

**Experimental, not suitable for unrestricted public access.** The current runtime reports player Steam IDs but does not cryptographically authenticate them. Invitations describe endpoints/content, not authentication credentials. Anyone who can reach the game port may attempt to join. Use a separate instance and restrict access to a known tester's IP before forwarding any ports.

### Host

1. Check your router's WAN IPv4 against your public IPv4. If the router is behind ISP CGNAT or another NAT, inbound connection may not work without ISP/router changes. A detected public IP is not proof of reachability.
2. Create a separate instance (for example, `InternetTest`) and choose Valley for the first network test. **Do not change an existing world blindly:** the runtime uses the advertised IP in its server identity/profile path, so a different public IP can select separate save storage.
3. Under **Settings → Network & performance settings**, enter the computer's assigned private IPv4 in **Local bind IPv4** (run `ipconfig` to see the address). Enter your router's public IPv4 in **Public IPv4**, or explicitly click **Detect public IP** (queries ipify). Never enter the WAN address as the local bind unless it is actually assigned to the PC; the manager expects a private bind address.
4. Configure your router to forward the selected **UDP game and info ports only** to your host's local IPv4. Defaults: UDP 27015 (game), UDP 27016 (info). Restrict inbound access to the specific trusted tester's source IPv4 using router and Windows Defender Firewall rules; make sure other broad allow rules are not exposing these ports. Keep the firewall on. **Do not forward TCP 27017 (admin), TCP 8756 (directory), or other ports.** See [Microsoft firewall guidance](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/create-an-inbound-port-rule).
5. Start the server and confirm the public-test warning. Wait for verified Idle/Active.
6. Open **Server Browser → Copy public invite**. Share this only with the trusted tester. It includes the public endpoint and map/mod requirements, never the admin password or private directory key.

### Joining from another Internet connection

1. Run the same compatible manager with the normal game closed; install the matching client if necessary.
2. Open **Server Browser → Paste public invite**. Confirm the public query.
3. If the native UDP info query succeeds, the tester sees the server with **Internet test** as its host type. This is an external info-port test, not proof that gameplay packets can traverse your router.
4. Choose **Join server** or, after preparing content, use the managed F7 listing while the manager remains open. Verify the host sees the player count change and that gameplay synchronises.
5. After testing, stop the server, remove temporary forwarding/firewall rules, and revoke any shared private directory invite separately if one was used. Public invitations are session-local; they do not provide global online matchmaking or access control.

Direct queries use the info port, not the game port. Public join listings report ping but do not have remote uptime telemetry; the host's own uptime and private directory uptime remain available. The host may be unable to join via their own public address if the router does not support NAT loopback; test from a genuinely different connection.

## Workshop maps and mods

- Subscribe to trusted maps in Steam and let the download finish. On the **host**, stop the server and open **Workshop → Import by link / ID**. Select the imported map before starting.
- On **every joining PC**, select the managed server, close the ordinary player game and click **Prepare map**. The manager verifies the downloaded item and copies a matching version to the game-relative path sent by the dedicated server. Existing files are never replaced. When verified, join.
- Standard format-2 content mods may be imported through **Mods**. Other players need matching versions. Native executable/custom loader modpacks are deliberately rejected.
- Map preparation and server import consume additional storage. No automatic Workshop subscription, native map hot reload, unrestricted loader support or server-enforced content validation is implemented.
- The Stonefall Canyon missing-path crash was addressed in v0.4.6 with explicit client preparation; full actual custom-map gameplay still needs testing.

## Administration

- **Overview:** player count, uptime, idle/active status and runtime information.
- **Settings:** server name, map, welcome message, slots, networking and simulation FPS.
- **Players:** reported SteamID64, ping, kick/ban/whitelist functions. Reported IDs are not proof of identity.
- **Console:** native admin commands and messages (e.g. `say Welcome!`). Announcements display in clients with the matching dtclient.
- **Scheduled tasks:** enable Daily automatic restart, choose local HH:MM, add warning minutes and reason, then **Save schedule**. Keep the manager running.
- **Backups:** stop the server before creating or restoring backups. A separate safety copy is retained during restore.
- **Storage:** managed instances are under `%LOCALAPPDATA%\N0M4Dcode\DirtTownDedicated\instances`. Do not delete them unless you intend to delete server worlds. A prepared client Workshop version is under the Steam game folder's `serverdata/manager-workshop/<item>/<version>`; close the game before removing an unneeded version.

## Updates and reports

- At startup, the manager checks the public GitHub release feed. **Check manager updates** is in the navigation; **Check browser updates** is on the desktop Server Browser page and in F7. The F7 button requests a check from the running desktop manager; switch to the manager for the result.
- A browser update check is separate from the manager version and the upstream network protocol version. A notification does not replace DLLs or change running processes.
- Before replacing a manager or client, stop the server or ordinary game as appropriate. Extract a fresh complete manager ZIP and preserve instance data.
- Report reproducible bugs through GitHub Issues: manager version, Steam build, upstream runtime version, map, expected/actual behavior, and sanitised relevant log lines. Do not include IP addresses, access keys, passwords or personal save data.

## Releases for testers

The release tooling produces separate Windows ZIPs. Maintainers should publish as GitHub **pre-releases** only after the Windows build and test pass:

| Tag | ZIP asset |
| --- | --- |
| `manager-v0.4.7-test` | `DirtTown-DedicatedManager-Windows-v0.4.7-test.zip` |
| `browser-v0.4.7-test` | `DirtTown-InGameBrowser-Windows-v0.4.7-test.zip` |

Use precisely these component tag and asset conventions for update notifications. The F7 overlay is rebuilt for explicit public invitation support and its in-game update request button. Future browser releases can increment its independent distribution version. Include the generated SHA-256 checksums and corresponding open-source runtime code/license notices. The developer-only local builder update is **not** an end-user release.

Never commit or distribute retail Dirt Town binaries, Steam credentials, personal saves, downloaded Workshop assets, server passwords, private directory keys, or your local build caches.

## Credits

- **N0M4Dcode** — Windows manager, UX, content preparation and integration.
- **[EvanTrow/dirt-town-server](https://github.com/EvanTrow/dirt-town-server)** — upstream dedicated runtime and client browser. The upstream native code is GPL-3.0; the distributed modified client and runtime must include the corresponding source and license notices.
- Dirt Town and Steam belong to their respective owners. This is an unofficial community project, not endorsed by the game's developers or Valve.

This project does not include the commercial game. A legitimate compatible Steam installation is required.
