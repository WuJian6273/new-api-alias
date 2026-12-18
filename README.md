# new-api-alias

Cloud build for new-api v1.0.0-rc.53 with the system-level task model alias feature.

- `.patchparts/part1..part7` reconstruct `model-alias-rc53.patch` (relative to official v1.0.0-rc.53).
- GitHub Actions applies the patch, builds the frontend (Bun) and backend (Go linux/amd64), and publishes the `new-api` binary to the `rc53-alias` release.
- Download: https://github.com/WuJian6273/new-api-alias/releases/download/rc53-alias/new-api
