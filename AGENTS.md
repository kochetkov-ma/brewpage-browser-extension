---
last_updated: "2026-12-24"
update_every: 10d
---

# BrewPage Publisher · browser extension

- Edit `src/` and the root [MV3 manifest](manifest.json), never `dist/`. Chromium uses the root manifest unchanged. Keep Firefox-only overrides in the [packager](scripts/package.mjs), which writes separate manifests and archives.
- Preserve user-triggered capture, unlisted-by-default sharing and local token storage. See [permissions and network use](README.md#privacy-and-network-use). Test with synthetic content, not personal tabs or credentials.
- Use the Node version in `.nvmrc` and system `zip`. Run `npm test`; for full validation run `npm ci`, `npm run lint` and `npm run package`. See [unpacked installation](README.md#install-from-source) for manual checks.
