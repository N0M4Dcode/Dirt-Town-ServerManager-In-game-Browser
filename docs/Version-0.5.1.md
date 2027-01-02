# v0.5.1 — corrected testing version

[Overview](../README.md) · [Installation](Installation.md) · [Hosting](Hosting-and-Playit.md) · [Troubleshooting](Features-and-troubleshooting.md)

**Status:** corrected source exists; Windows packaging and live multiplayer validation remain pending. Latest published matching Windows downloads remain v0.5.0-test.6. No new release assets are implied by this documentation.

## Changes

- Offline instance dropdown and remembered selection.
- Workshop collection import dialog repaired so all controls are accessible; collection URL provided in F7.
- Native dedicated-host-only nameplate filter for the exact supported game build when the dedicated server signals hidden-host status. Real server name remains in F7; other player labels and Mobile Respawn Point are intended to remain visible.
- Dynamite capacity changed from initializer-only to correcting all eight verified capacity field instructions on both client and server. Bounded 3–12, default 3. Corrected raised-limit servers require the newer compatibility capability from the client.
- Both Manager and standalone setup detect likely older dedicated browser DLLs that are not known by exact hash. Explicit confirmation and verified permanent backup before migration; unrelated loaders left intact. Matching bundled builds take precedence over stale cached versions with the same label.
- Same-version runtime update and one-shot F7 next-launch preparation; clearer query errors and shutdown reconnect protection.
- Existing roles, XP, chat, content and backups remain in the matching codebase.

## Automated validation

126 of 128 Python tests passed (2 platform-dependent/fixture skips). Six portable C++ tests passed. The exact supported game executable and all eight relevant capacity instruction sites were checked, as were the host marker loop and skip target. No Windows game run was available for these source checks.

## Acceptance required before publication

1. Build both Windows packages from corrected source, check package hashes/exports, and pass packaged GUI smoke tests.
2. Back up and update an offline existing instance. Verify its original world, settings and endpoint remain intact.
3. Verify DXGI migration using a real older dedicated browser alongside an unrelated version.dll loader. Check exact backup bytes, ensure only one dedicated browser loads.
4. Join with two matching updated clients. Confirm F7 displays the real server name; in-world dedicated host name/distance are absent, Mobile Respawn Point and other player names visible. Disconnect and verify normal peer-hosted names.
5. On a disposable world set capacity 8. Use F7 one-shot preparation and relaunch, verify 8/8, place charges 1–8, verify ninth is refused, check replication and save/load. Restore default 3; verify an older client refuses to join a raised-capacity server.
6. Check collection dialog, instance switching, query/player count, role-gated F8, chat, saved roles/XP and Playit external joining. Do not claim experimental features are stable until tested.
7. Publish the matching regular 0.5.1 releases only when both products have passed; attach checksum files and keep required native source/licensing material inside each package.

No change to commercial game files is intended. Users should not copy old DLLs or install unverified test assets.
