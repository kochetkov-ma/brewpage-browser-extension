---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-26"
code_read: "2026-12-26"
update_every: 7d
---
# Testing conventions

## Bases and helpers

| Need | Copy from | Trap |
|---|---|---|
| Form of every test | `test/api.test.mjs` | flat `test()`, the whole `GIVEN ... WHEN ... THEN ...` sentence is its title, no comments in the body (5 of 5 `test()` calls); strict assert with a short label as last argument |
| Request to BrewPage | `test/api.test.mjs::fakeFetch` | pass `impl` as `fetchImpl`, compare the whole `calls` array; a FormData body is recorded as field names only |
| Client label header | `test/api.test.mjs` | the `globalThis.chrome` stub supplies the version; without it the label ends in `/0` |
| Markdown conversion case | `test/markdown.test.mjs::cases` | add a row, not a test |
| Code from the injected script | `test/markdown.test.mjs::context` | it has no exports: load the source with `node:vm` and read `brewpageMarkdown` |
| DOM input | `test/markdown.test.mjs::el` | no DOM library: the fake has only `nodeType`, `tagName`, `childNodes`, `getAttribute`, `textContent`; any other DOM member reads as `undefined`, so add a new one to the fake |
| New test file | `package.json` | the script globs `test/*.test.mjs`: a file in a subfolder or with another suffix never runs |

## Do not copy

| Seen in | Why | Instead |
|---|---|---|
| `src/capture.js` | tab, menu and page code has no automated test, so a green run says nothing about it | check that flow by hand in an unpacked build |
