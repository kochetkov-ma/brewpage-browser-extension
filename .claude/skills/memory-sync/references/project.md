---
claude_line: "CLAUDE.md"
doc_type: llm
generated_by: "brewdoc:memory-sync-setup"
last_updated: "2026-12-26"
files_cksum: "writer.md:2068134966 checker.md:3712371119 docs-guide.md:2333789094 memory-guide.md:140935594 agent-audit.md:2171476681 prompting-guide.md:1497128404 hard-sync.md:1296415813 verify.sh:2827807113 SKILL.md:2379782963"
---
# What /memory-sync knows about this project

Documentation: context only
Language: English; other languages only as trigger words in descriptions
Emphasis: none

## Files

The first row that matches a file counts; a file without a row is edited by `general-purpose`.

| Files | Treatment | Owner | Why |
|---|---|---|---|

## Facts

| Claim | How to verify |
|---|---|
| Node version for work here | `cat .nvmrc` |
| npm commands `test`, `lint`, `package` and what each runs | `jq -r '.scripts' package.json` |
| version is the same in the three files that hold it | `jq -r '.version' manifest.json package.json package-lock.json` |
| `dist/` is generated and ignored | `git check-ignore -v dist` |
| files and folders the package ships | `grep -n 'const FILES' scripts/package.mjs` |
| Firefox-only manifest keys stand in the packager, not in the root manifest | `grep -n 'browser_specific_settings' manifest.json scripts/package.mjs` |
| extension permissions and hosts | `jq -c '.permissions, .host_permissions' manifest.json` |
| default namespace is unlisted | `grep -n 'DEFAULT_NAMESPACE =' src/settings.js` |
| who reads and writes the browser storage, and which keys "Forget token" removes | `grep -rn 'chrome.storage' src` |
| base URL of BrewPage and its endpoints stand in one file | `grep -rn 'API_BASE' src` |
| actions of the right-click menu, file upload is not one | `grep -n "id: 'brewpage-" src/background.js` |
| exported functions that the convention documents name | `grep -rnE '^export (async )?function' src` |
| the converter is loaded by a path string | `grep -n 'src/markdown.js' src/capture.js test/markdown.test.mjs` |
| `safeFilename` cleans names made from a title or URL, not the name of an uploaded file | `grep -n 'safeFilename' src/api.js src/capture.js src/upload.js` |
| no runtime dependency, one pinned dev dependency | `jq -c '.dependencies, .devDependencies' package.json` |
| README headings that `AGENTS.md` links to | `grep -nE '^## (Privacy and network use\|Install from source)' README.md` |

## House rules

| What | Rule |
|---|---|
| `AGENTS.md` and `CLAUDE.md` | shared project rules stand in `AGENTS.md` only; `CLAUDE.md` points there and holds nothing else but the line of this command |
| `.claude/convention/*.md` | keep the frontmatter keys `doc_type`, `version`, `content_version`, `generated_by`, `last_updated`; a code reference has the form `path::symbol` and must exist |
| public repository | no path of a machine, no secret, no private data in any file |
| after an edit | run `npm test`, as `AGENTS.md` asks; it takes under a second |
