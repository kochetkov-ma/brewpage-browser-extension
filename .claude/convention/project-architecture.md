---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-26"
code_read: "2026-12-26"
update_every: 7d
---
# Project architecture

## Where things live

| Surface | Path | Note |
|---|---|---|
| Publish flows | `src/capture.js` | shared by the background and the upload page; mixes extension code with `page*` functions that run in the tab |
| Menus and popup requests | `src/background.js` | service worker in Chromium, background script in Firefox: no DOM here or in the extension side of its imports |
| BrewPage HTTP | `src/api.js` | only owner of the base URL, the headers and the text of HTTP errors |
| Namespace and owner token | `src/settings.js` | reads go through `loadSettings`, which validates; the last link is stored apart, by `src/capture.js::finish` |
| Injected converter | `src/markdown.js` | loaded into the tab by a path string in `publishSelection`, no import shows it; the tests read the file by their own path, so nothing checks that string |
| Result of a menu action | `src/result.html` | opened in a new tab with `link` or `error` in the query |

## Build, generated code, migrations

| What | Path | Trap |
|---|---|---|
| Package content | `scripts/package.mjs::FILES` | allow-list: a new top-level file or folder is not shipped until it is added |
| Version | `manifest.json` | bump with `package.json` and `package-lock.json`; the zip name and the client label read the manifest, nothing checks that they agree |
| Lint | `package.json` | `npm run lint` covers the Firefox build only, Chromium has no lint |

## Deliberate deviations

| Path | Why it stays |
|---|---|
| `src/markdown.js` | IIFE: it is injected again on every selection publish, and top-level `const` would throw on the second run |
| `src/upload.js` | sends the raw `file.name`: `/api/files` keeps the name of the file and repairs it itself; `safeFilename` is for names made from a title or URL and would turn `a.png` into `brewpage-snapshot.png` |
