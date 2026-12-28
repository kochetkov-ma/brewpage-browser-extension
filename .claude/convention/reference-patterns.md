---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-26"
code_read: "2026-12-26"
update_every: 7d
---
# Reference patterns

## Publishing

| Work | Copy from | Keep / trap |
|---|---|---|
| New publish flow | `src/capture.js::publishSelection` | return through `finish`: it alone keeps the first owner token and the last link that the popup shows again |
| New action | `src/background.js::run` | three places: `MENUS` id must be `brewpage-<action>` (the prefix is stripped), a branch in `run`, a `data-action` button in `src/popup.html`, which `src/popup.js` wires by itself |
| Code that reads the tab | `src/capture.js::pageSnapshot` | the function is serialized into the page: no imports, no outer names, input only as `args`; `runInTab` turns a null result into "cannot be read", so return an object |
| Binary data from the tab | `src/capture.js::pageImage` | a Blob does not survive the injection result: return a data URL, rebuild the Blob in the extension |
| New API call | `src/api.js::publishFile` | send through `headers` and `readResult`, take `fetchImpl` for tests; with FormData set no `Content-Type`, the browser adds the boundary |

## Settings and pages

| Work | Copy from | Keep / trap |
|---|---|---|
| Owner token | `src/settings.js::rememberOwnerToken` | saves only when none is stored: a pasted token must survive every publish |
| New data tied to the owner | `src/options.js` | "Forget token" removes keys by name, `ownerToken` and `lastResult`: add the new key there |
| Show progress, link or error | `src/result-view.js::renderResult` | shared by popup, upload and result page, progress is `renderBusy` beside it; server and page text goes in as `textContent` only |
| Link taken from a URL parameter | `src/result.js::safeLink` | only https links on brewpage.app or its subdomains become an anchor |
| New colour | `src/ui.css` | a variable in `:root`, plus its value in the dark block unless it suits both themes |

## Do not copy

| Seen in | Why | Instead |
|---|---|---|
| `src/markdown.js` | IIFE with a global, needed only because it is injected as a classic script | ES module with named exports, as `src/settings.js` |
| `src/upload.js` | calls the publish flow directly: its own tab stays open and holds the File | from the popup, send a message as `src/popup.js` does: the popup can close in mid-publish |
