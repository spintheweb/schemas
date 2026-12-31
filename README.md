# Spin the Web Schemas

Machine-readable specification repository for **Spin the Web** (`Apache-2.0`), published under `https://spintheweb.org/schemas/` per [ADR-0001](https://github.com/spintheweb/project/blob/main/decisions/ADR-0001-wbpl-wbll-connector-schemas.md).

## Published Artifacts

Each specification family versions independently:

| File | Specification | Format | Canonical URI | Purpose |
| --- | --- | --- | --- | --- |
| [`wbol.xsd`](./wbol.xsd) | `WBOL 1.1` | XSD 1.0 | `https://spintheweb.org/schemas/wbol.xsd` | XML structure, 23-char prefixed UUIDs, `key`/`keyref` integrity, roles, and content kinds |
| [`wbpl.ebnf`](./wbpl.ebnf) | `WBPL 1.0` | W3C EBNF | `https://spintheweb.org/schemas/wbpl.ebnf` | Formal syntax for WBPL placeholders, value lists (`...`), optional `[...]`/`{...}` clauses, and escaping |
| [`wbll.ebnf`](./wbll.ebnf) | `WBLL 1.0` | W3C EBNF | `https://spintheweb.org/schemas/wbll.ebnf` | Formal syntax for WBLL tokens, modifiers (`\a`, `\A`, `\s`, `\n`, `\t`, `\r`), scripts (`j`), comments, and masks |
| [`wbpl-builtins.json`](./wbpl-builtins.json) | `WBPL 1.0` | JSON | `https://spintheweb.org/schemas/wbpl-builtins.json` | Machine-readable registry of built-in `@@stw*` / `@stw*` placeholders, precedence, and escape modes |
| [`wbll-catalog.json`](./wbll-catalog.json) | `WBLL 1.0` | JSON | `https://spintheweb.org/schemas/wbll-catalog.json` | Machine-readable registry of WBLL symbols, modifiers, built-in actions, and `\s(...)` settings per `<content type="...">` |
| [`connectors.schema.json`](./connectors.schema.json) | `Connectors 1.0` | JSON Schema Draft `2020-12` | `https://spintheweb.org/schemas/connectors.schema.json` | JSON Schema for Webspinner `connectors.json` files (URI schemes, options, credential rules, OAuth `client_credentials`) |

## Scope

- **`wbol.xsd`** validates `<webbase>`, `<area>`, `<webbaselet>`, `<page>`, and `<content>` hierarchy, prefixed 23-character UUIDs (`[wapc][0-9A-Za-z]{22}`), slug format, referential `key`/`keyref` constraints, content kinds, sections, and localized `<text>` elements. Localized `<text>` entries may omit `xml:lang`; Webspinner interprets them using the including webbase's default language.
- **`wbpl.ebnf` and `wbpl-builtins.json`** formalize the placeholder substitution language embedded in `<query>`, `<layout>`, and WBLL arguments.
- **`wbll.ebnf` and `wbll-catalog.json`** formalize the layout DSL embedded inside `<layout>` bodies without overloading `wbol.xsd` with regexes.
- **`connectors.schema.json`** validates host-side `connectors.json` configuration without embedding live secrets in WBOL.

## Validation

- **WBOL XML:** Validate `.wbol` files against `wbol.xsd` with an XSD 1.0 validator (for example, `xmllint --noout --schema wbol.xsd <file.wbol>`).
- **WBPL / WBLL / Connectors:** Webspinner mirrors all six artifacts into `webspinner/public/schemas/` (via `npm run dev:tasks`) and validates `stwCommon.wbol`, `stwStudio.wbol`, `.sample/webbase.wbol`, and connector fixtures in `npm test`.

## License

[Apache-2.0](./LICENSE)
