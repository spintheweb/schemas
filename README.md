# WBOL XML Schema (`wbol.xsd`)

Specification repository for the **Webbase Ontology Language (WBOL)**, an XML vocabulary for describing portals, reusable webbaselets, access control, metadata, and connector bindings.

## Schema Metadata

- **Version:** `WBOL 1.1` (XSD 1.0 compatible)
- **Target namespace:** `https://spintheweb.org/schemas/wbol.xsd`
- **Schema file:** [wbol.xsd](./wbol.xsd)
- **License:** [Apache-2.0](./LICENSE)

## Scope

`wbol.xsd` defines and validates:

- Element hierarchy: `<webbase>`, `<area>`, `<webbaselet>`, `<page>`, and `<content>`.
- Identifiers and routing: prefixed UUID patterns (`[wapc][0-9A-Za-z]+`) and slug format constraints.
- Referential integrity: XSD `key`/`keyref` constraints for unique UUIDs, `mainpage` references, and visibility role IDs.
- Content metadata: content kind enumerations, layout sections, localized text (`xml:lang`), and opaque `<metadata>` / `<layout>` containers.

Localized `<text>` entries may omit `xml:lang`; Webspinner interprets them
using the including webbase's default language. Explicit tags identify the
language (and optionally region) of the authored value.
