---
last_updated: "2026-12-24"
update_every: 10d
---

# BrewPage Publisher · browser extension

- Before creating or editing an agent, skill, rule, other instruction file or file with `update_every`, read `.claude/freshness.md` once per session and follow it.
- Before the first edit, read [testing conventions](.claude/convention/testing-conventions.md) when adding or changing tests and [project architecture](.claude/convention/project-architecture.md) when adding a file, setting or migration. Project rules override conflicting conventions. Report conflicts.
- Edit `src/` and the root [MV3 manifest](manifest.json), never `dist/`. Chromium uses the root manifest unchanged. Keep Firefox-only overrides in the [packager](scripts/package.mjs), which writes separate manifests and archives.
- Preserve user-triggered capture, unlisted-by-default sharing and local token storage. See [permissions and network use](README.md#privacy-and-network-use). Test with synthetic content, not personal tabs or credentials.
- Use the Node version in `.nvmrc` and system `zip`. Run `npm test`. For full validation, also run `npm ci`, `npm run lint` and `npm run package`.
- Automated tests do not cover capture, tab, menu or page flows. When changing them, [load an unpacked build](README.md#install-from-source) and check the affected flow manually.
