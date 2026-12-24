# Schema repository instructions

This repository owns the WBOL XML vocabulary and published `wbol.xsd`
(WBOL 1.1, XSD 1.0-compatible). See [README.md](README.md) and
[`wbol.xsd`](wbol.xsd). The XSD defines structural constraints; it does not
validate all WBLL syntax or runtime authorization behavior.

- Before a schema change, read the WBOL chapter in the
  [book](https://github.com/spintheweb/book/blob/main/part2-framework/wbol.tex)
  and identify affected consumers. In particular, Webspinner synchronizes the
  schema to its public schema path, and Migration validates against it.
- Assess whether existing WBOL documents or webbaselets become invalid.
  Explain compatibility and migration impact; do not imply compatibility
  without validation.
- Keep runtime semantics and rendering behavior in their owning
  specifications and implementation. Do not encode an unapproved design as
  an XSD constraint.
- The README documents no repository-specific build or test command. Validate
  WBOL XML files with an XSD 1.0 validator (for example,
  `xmllint --noout --schema wbol.xsd <file.wbol>` or equivalent), report the
  validator used, and coordinate downstream validation rather than claiming an
  undocumented check passed.

For cross-repository principles and decision approval, explicitly consult the
central [AGENTS.md](https://github.com/spintheweb/project/blob/main/AGENTS.md)
and its linked decision workflow; those instructions are not automatically
inherited by this repository. Do not implement architectural changes without
an accepted central ADR, or commit/push without separate requester approval.
