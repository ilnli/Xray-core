# Proxynode Xray dependency fork

This repository preserves wyx2685/Xray-core extensions on top of XTLS/Xray-core. It is the Xray kernel, not V2Ray/V2Fly or sing-box.

Initial synchronization merges official `v26.10.21` (`1b1647cd9ddf0abc34b981d4611fc03bcac1ca74`) into wyx2685 `e087e74a1bf25b46f2776d1a3b53a68f6018d654`, retaining both histories. AnyTLS, TUIC inbound, Shadowsocks changes and other fork patches are preserved. TUIC outbound remains incomplete; this synchronization does not implement it.

The official Vision compatibility fix for Go 1.27.3+ is included. Builds and CI use Go 1.27.3. Keep the original module path `github.com/xtls/xray-core`; proxynode pins this repository with a Go module replacement.

Current synchronization (2026-10-29) merges official `v26.10.29` (`0afec66085a85191e9dd2a4a6646c7c9a94688d1`). Fork protocol extensions remain unchanged. The only merge conflict was the test workflow: retain the fork's pinned Go/geodata compatibility checks rather than reintroducing upstream asset-cache jobs and repository-wide generated-code normalization. Runtime changes and the upstream protobuf tooling are included.

### 2026-12-22 selective synchronization

Selectively merges `wyx2685/Xray-core` `8b958a12d3cbd4c7560c6e4bf1b352a9a82ecc7d` (based on `XTLS/Xray-core` `61fc41d27e`, immediately before the unreleased `#7612` `features/` removal and `#7582` `ctx` refactor) and cherry-picks self-contained post-Dec-8 upstream bugfixes:

- `#7600` (`900fb489636b89cb83a7f95c2793b08757f2b0bb`): Shadowsocks proxy panic fix on oversized UDP packet
- `#7609` (`6298aebdd3c6941573dbb26d6e43572ed07e23c8`): HTTP sniffer stops at CRLF line ending headers
- `#7692` (`d19d06ffaeff5fba72efdbbae80f9f4f0311453b`): VLESS Encryption 0-RTT ticket expiry checks wall clock

Preserves AnyTLS/TUIC UDP cleanup fixes, the context-scoped egress audit hook (adapted to Freedom `firewall` and early-return unconditional block reporting), and manual-only upstream release/asset workflows. `test.yml` drops the removed `./common/mux/...` package (moved to `proxy/vless/multiplex`, covered by `./proxy/vless/...`) and adds `./proxy/freedom/...`, `./common/session/...`, and `./common/protocol/http/...`. Post-Dec-10 breaking refactors (`#7612`/`#7582`) are intentionally deferred until an official XTLS release.

## Future synchronization

Fetch official release tags from `https://github.com/XTLS/Xray-core`, merge a reviewed release into this fork, and resolve actual conflicts without discarding fork-only protocols. Do not automatically merge moving upstream main. Run the fork compatibility checks and the real Mihomo/proxynode suite in `ilnli/v2node` before advancing its dependency pin or publishing proxynode binaries. Pin immutable commit IDs and record the tested Mihomo version and checksum.

This fork is consumed as a library. Automatic upstream multi-platform releases, Docker publishing and daily asset jobs are manual-only here; proxynode's own CI packages and publishes distributable binaries. Original licenses and upstream attribution remain in place.
