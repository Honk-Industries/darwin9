# Darwin/9

Technical report for Darwin/µ and Darwin/9: baseline measurements, architecture,
and verified progress through Phase 1.5.

- [Darwin9-Technical-Report.pdf](report/Darwin9-Technical-Report.pdf)
- Report source: [`report/report.qmd`](report/report.qmd) (Quarto + Typst)

## Scope

Darwin/9 is a research project, not a finished operating system. The report
covers measured results and design decisions through Phase 1.5: a minimal ARM64
Darwin/µ guest under Apple Virtualization.framework, and a host-first C11 core
built around explicit records, content-addressed artifacts, a single-writer
event log, and a deterministic authorization gate.

This repository publishes the report and its source only. Implementation
source, tests, raw evidence, and internal research documentation are not public.

## Report source

| Path | Contents |
|---|---|
| `report/report.qmd` | Report source |
| `report/assets/` | Figure sources (HTML/SVG) |
| `report/figures/` | Rendered figures (PNG) |
| `report/Darwin9-Technical-Report.pdf` | Rendered report (22 pages) |
| `report/_quarto.yml`, `report/_brand.yml` | Build configuration |

Render the report from `report/`:

```sh
cd report
SOURCE_DATE_EPOCH=1797408000 quarto render report.qmd --to typst
```

Requires Quarto with the Typst format and the Typst Font Awesome package.

## Copyright and attribution

© 2026 Honk Industries. All rights reserved; no license is granted for reuse of
the report text, figures, or source.

Report rendering uses Quarto and Typst. Icons in the rendered PDF come from
Font Awesome Free 6 by Fonticons, Inc. (https://fontawesome.com), licensed
under the SIL Open Font License 1.1.
