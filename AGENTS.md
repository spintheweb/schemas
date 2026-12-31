# Schema repository instructions

This repository owns the published machine-readable contracts for Spin the Web
(`Apache-2.0`, per [ADR-0001](https://github.com/spintheweb/project/blob/main/decisions/ADR-0001-wbpl-wbll-connector-schemas.md)):

- `wbol.xsd` (`WBOL 1.1`, XSD 1.0-compatible)
- `wbpl.ebnf` and `wbpl-builtins.json` (`WBPL 1.0`, W3C EBNF + JSON catalog)
- `wbll.ebnf` and `wbll-catalog.json` (`WBLL 1.0`, W3C EBNF + JSON catalog)
- `connectors.schema.json` (`Connectors 1.0`, JSON Schema Draft `2020-12`)

See [README.md](README.md). Each specification family versions independently.
These artifacts define structural, syntactic, and vocabulary contracts; runtime
execution, RBV enforcement, and security boundaries belong to `webspinner`.

- Before modifying any artifact, consult the owning prose chapters in
  [`book`](https://github.com/spintheweb/book) (`wbol.tex`, `wbpl.tex`,
  `wbll.tex`, `wbll-tokens.tex`) and the corresponding `webspinner` runtime
  modules (`stwWBPL.js`, `stwWBLL.js`, `stwConnectors.js`, `stwWBOLApi.js`).
  Flag any discrepancy between `book` and `webspinner` for human resolution
  rather than silently reconciling it.
- Keep `wbol.xsd` XSD 1.0-compatible; do not encode WBPL/WBLL parsing inside
  XSD regexes.
- Assess whether existing WBOL documents, webbaselets, or `connectors.json`
  files become invalid. Explain compatibility and migration impact; do not
  imply compatibility without validation.
- Keep runtime semantics and unapproved designs out of `schemas`.
- Webspinner synchronizes all six artifacts into `webspinner/public/schemas/`
  via `npm run dev:tasks` and validates them in `npm test`. For WBOL XML
  changes, also validate with an XSD 1.0 validator (for example,
  `xmllint --noout --schema wbol.xsd <file.wbol>`) when available, and report
  which checks were actually run.

For cross-repository principles and decision approval, explicitly consult the
central [AGENTS.md](https://github.com/spintheweb/project/blob/main/AGENTS.md)
and its linked decision workflow; those instructions are not automatically
inherited by this repository. Do not implement architectural changes without
an accepted central ADR, or commit/push without separate requester approval.
