---
type: Process
title: Report cleaning
description: "Business-level conversion of validated report tables into cleaned headers and string rows."
resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/report_cleaning.rs
tags: [pipeline, cleaning, normalization]
generated: { by: "okf-knowledge/mistral-vibe", at: "2026-12-27T23:04:54Z" }
sources:
  - id: report-cleaning-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/report_cleaning.rs
    title: "CleanedTable, preparation, code/value cleaning, and date paths"
  - id: processing-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/processing.rs
    title: "ProcessingResult consumed by cleaning"
  - id: date-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/date.rs
    title: "DateNormalizer used by asynchronous cleaning"
  - id: markdown-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/markdown.rs
    title: "Cell formatting and whitespace cleanup"
  - id: commands-pipeline-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/commands/pipeline.rs
    title: "Native asynchronous cleaning and XLSX export"
  - id: wasm-bridge-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/wasm_bridge.rs
    title: "Wasm path that bypasses cleaning"
  - id: lib-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/lib.rs
    title: "Public cleaning API re-exports"
  - id: pipeline-readme
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/README.md
    title: "Workspace cleaning-stage and artifact overview"
  - id: pipeline-tests-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/tests/pipeline.rs
    title: "Offline cleaned-output and bold-total regressions"
---

# Report cleaning

Report cleaning consumes a facade `ProcessingResult` and produces `CleanedTable`
values with `headers: Vec<String>` and `rows: Vec<Vec<String>>`. It is downstream
of extraction: `report_cleaning.rs` imports `ProcessingResult`, while
`processing.rs` does not import the cleaner.[^report-cleaning-rs][^processing-rs]

## Preparation and public API

Preparation locates a header row, removes blank columns, aligns the statutory
code column, and builds accepted and rejected rows. The alignment and
blank-column helpers are private; `lib.rs` re-exports the two cleaning entry
points, `normalize_date_header`, `parse_belarusian_integer`,
`prepare_tables_debug`, `CleanedTable`, and `PreparedTableDebug`.[^report-cleaning-rs][^lib-rs]

Code cleaning first applies markdown cell cleanup, then requires an all-ASCII-
digit value of length two or three. Numeric cleaning handles empty/dash and
unparseable values as zero, parentheses as negative, spaces and NBSP as
formatting, and decimal-comma truncation. Offline tests cover these rules and
the preservation of bold total rows.[^report-cleaning-rs][^markdown-rs][^pipeline-tests-rs]
See [normalization rules](../domain/normalization-rules.md) for the business
contract and its scope.

## Two date-normalization paths

- `clean_report_tables` is synchronous and uses the local `normalize_date_header`
  month/year mapper, with `date_<fallback_index>` when mapping fails.[^report-cleaning-rs]
- `clean_report_tables_with_normalizer` is asynchronous and accepts only valid
  `MM.YYYY` from a `DateNormalizer`; invalid output or errors become
  `date_<index>`. The native CLI uses this path with the Mistral-backed
  adapter.[^report-cleaning-rs][^date-rs][^commands-pipeline-rs]

The wasm bridge returns raw tables and does not call either cleaner.[^wasm-bridge-rs]
See [date normalization](./date-normalization.md) for adapter retries and
no-key behavior.

## Debug and relationships

`prepare_tables_debug` exposes aligned headers, prepared rows, accepted codes,
and rejected rows for artifact diagnosis.[^report-cleaning-rs][^pipeline-readme]

- [Table extraction and validation](./table-extraction.md) supplies the validated
  tables consumed here.
- [ProcessingFacade](./processing-facade.md) owns the upstream result type.
- [CLI JSON contract](../contracts/cli-json-contract.md) reports native output
  paths and row/column counts after cleaning and export.

[^report-cleaning-rs]: CleanedTable, preparation, code/value cleaning, and date paths
[^processing-rs]: ProcessingResult consumed by cleaning
[^date-rs]: DateNormalizer used by asynchronous cleaning
[^markdown-rs]: Cell formatting and whitespace cleanup
[^commands-pipeline-rs]: Native asynchronous cleaning and XLSX export
[^wasm-bridge-rs]: Wasm path that bypasses cleaning
[^lib-rs]: Public cleaning API re-exports
[^pipeline-readme]: Workspace cleaning-stage and artifact overview
[^pipeline-tests-rs]: Offline cleaned-output and bold-total regressions
