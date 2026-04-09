---
"@cloudflare/containers-shared": patch
---

fix: use host-native Docker platform for local container development on ARM64

The `@cloudflare/vite-plugin` and `wrangler` hardcoded `--platform linux/amd64` when building and pulling container images for local development. On ARM64 hosts (e.g. Apple Silicon Macs with Colima or OrbStack), this caused two failures:

1. The `cloudflare/proxy-everything` egress sidecar crashed with `setsockoptint: protocol not available` because QEMU cannot emulate the `IP_TRANSPARENT` socket option it requires.
2. Bun's `--compile` standalone binaries failed to extract their embedded code under full QEMU container emulation, causing the container entrypoint to print Bun help instead of starting the server.

This change detects the host architecture via `os.arch()` and uses `linux/arm64` on ARM64 hosts for local dev. Production deployments (`wrangler containers build/push`) continue to target `linux/amd64` via their explicit `--platform` flag.
