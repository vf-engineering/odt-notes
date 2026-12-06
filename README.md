# odt-notes — MCP server for editing ODT/DOCX reports via LibreOffice

A local [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants
**edit engineering reports in ODT and DOCX**: formulas (LibreOffice Math objects), plain text, table
cells and images — through LibreOffice's UNO API, offline.

It is made for documents that are regenerated from calculations: when the input data changes, the
assistant updates every formula, number, table and figure in one batch from a `data.json`, checks that
nothing from the old version is left, and exports a PDF — instead of hand-editing dozens of formulas.

> The source code is private. This repository is a public showcase of the project.

## Highlights

- **Formulas are first-class.** Edit StarMath formulas by object name, replace values inside them, or
  rewrite them entirely — something ordinary DOCX/ODT libraries can't do.
- **Numbers come from your calculation.** Placeholders like `$[pr1.T2:.2f]` are filled from
  `data.json`, with a decimal comma for Russian-style documents.
- **Safe by default.** A batch is applied in one pass; if any edit misses its target, the document is
  not saved, and the response lists every miss. A dry run checks everything first.
- **Checks leftovers.** Old values are searched across paragraphs, formulas and tables of several
  documents; unfilled placeholders are flagged automatically.
- **The AI sees the pages.** PDF export and page previews let the assistant check how formulas and
  figures actually look.

## What it can change

| Operation | Example |
|---|---|
| text | replace a fragment, optionally fixing its font size and typeface to match the paragraph |
| formula | `F_t = $[Ft] kN` — set a formula entirely, or replace values inside it |
| all formulas | replace a value in every formula of the document |
| table cells | `B2 = $[pr1.n_nom]` |
| image | replace a figure found by its caption, keeping proportions |
| insert | add paragraphs after an anchor: text, new formulas, images, mixed paragraphs — formatted like the surrounding text |

## Tools for the assistant

| Tool | What it does |
|---|---|
| `odt_dump` | the document's structure: formulas, numbered paragraphs, table cells, images with captions |
| `odt_apply` | a batch of edits in one pass (with dry run) |
| `odt_build` | several documents in one call from a recipe: base document → edits → save → leftover check → PDF |
| `odt_find` | search across paragraphs, formulas and tables of several documents |
| `odt_pdf` / `odt_preview` | PDF export / a page as an image |

## Typical workflow

1. A calculation script writes `data.json`.
2. The assistant reads the existing document with `odt_dump` and writes a list of edits with placeholders.
3. `odt_apply` — first as a dry run, then for real; `odt_find` for old values.
4. Figures come from CAD, for example from [kompas-local](https://github.com/vf-engineering/kompas-local).
5. `odt_pdf` + `odt_preview` to look at the pages.

## Requirements

- Windows with LibreOffice installed
- Python 3.11+
- any MCP client: Claude Code, Claude Desktop, Cursor, Cline, …

## Related projects

- [kompas-local](https://github.com/vf-engineering/kompas-local) — AI builds 3D parts and drawings in KOMPAS-3D
- [bbb-lectures](https://github.com/vf-engineering/bbb-lectures) — turns BigBlueButton lecture recordings into frames, OCR text and a transcript

## Contact

Interested in using it or in a demo — open an issue in this repository or write on X:
[@Vasiliypvm3b](https://x.com/Vasiliypvm3b).

## Disclaimer

This is a non-commercial educational project.
LibreOffice is a trademark of The Document Foundation. This project is not affiliated with, endorsed by or sponsored by The Document Foundation;
the name is mentioned only to describe compatibility.

© 2026 vf-engineering. All rights reserved.
