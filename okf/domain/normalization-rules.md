---
type: Business Rule
title: Normalization rules
description: "Business output conventions and their conditional enforcement in native cleaning paths."
resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/README.md
tags: [domain, normalization, cleaning]
generated: { by: "okf-knowledge/mistral-vibe", at: "2026-12-27T23:20:50Z" }
sources:
  - id: readme
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/README.md
    title: "Business output and normalization conventions"
  - id: pipeline-readme
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/README.md
    title: "Workspace output shape and pipeline-stage conventions"
  - id: crate-readme
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/README.md
    title: "Crate-level normalized table conventions"
  - id: report-cleaning-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/report_cleaning.rs
    title: "Executable code, date, and numeric cleaning behavior"
  - id: markdown-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/markdown.rs
    title: "Cell formatting and whitespace normalization"
  - id: date-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/date.rs
    title: "Mistral-backed date adapter and no-key behavior"
  - id: architecture
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/ARCHITECTURE.md
    title: "Architecture guidance aligned with executable date behavior"
  - id: commands-pipeline-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/commands/pipeline.rs
    title: "Native async cleaning and string XLSX export"
  - id: wasm-bridge-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/wasm_bridge.rs
    title: "Wasm raw-table path without business cleaning"
  - id: pipeline-tests-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/tests/pipeline.rs
    title: "Offline normalized-output regression evidence"
---

# Normalization rules

The business contract is a statutory line `code` followed by reporting-period
columns, with values interpreted as integer thousands of BYN. The documents
also specify space/NBSP removal, parentheses for negatives, dash as zero, and
decimal-comma truncation such as `1 986,99` → `1986`.[^readme][^pipeline-readme][^crate-readme]
The sections below distinguish that business contract from what the current
code guarantees on each path.

## Codes and values in native cleaning

- `CleanedTable` stores headers and rows as strings. Numeric parsing returns an
  integer and is converted back to a string; native XLSX export uses
  `write_string`. The code does not perform a unit conversion—the thousand-BYN
  meaning comes from the source-document business contract.[^report-cleaning-rs][^commands-pipeline-rs][^readme]
- Code cleaning strips markdown cell formatting, requires every remaining
  character to be an ASCII digit, and accepts lengths two or three. Rows without
  a valid code are rejected during cleaned-row construction.[^report-cleaning-rs][^markdown-rs]
- Empty cells, dashes, and unparseable numeric cells become `0`; parentheses
  produce negative values, spaces are removed, and only the part before a
  decimal comma is parsed. Cell cleaning also normalizes NBSP and collapses
  whitespace.[^report-cleaning-rs][^markdown-rs]
- Offline integration fixtures verify representative codes, normalized values,
  bold totals, and page-boundary rows.[^pipeline-tests-rs]

## Conditional date headers

`MM.YYYY` is the successful normalization result, not an unconditional output
guarantee:[^report-cleaning-rs][^date-rs]

- Synchronous `clean_report_tables` calls `normalize_date_header`, which maps a
  recognized Russian month and four-digit year to `MM.YYYY` and otherwise emits
  `date_<fallback_index>`.[^report-cleaning-rs]
- Asynchronous `clean_report_tables_with_normalizer` accepts only valid
  `MM.YYYY` from its `DateNormalizer`; invalid output or an error becomes
  `date_<index>`. The production CLI uses this asynchronous path.[^report-cleaning-rs][^commands-pipeline-rs]
- The Mistral-backed `RuleBasedDateNormalizer` returns the original header when
  no API key is configured, so the asynchronous cleaner subsequently emits its
  `date_<index>` fallback rather than invoking the synchronous month mapper.[^date-rs][^report-cleaning-rs]

See [date normalization](../pipeline/date-normalization.md) and
[report cleaning](../pipeline/report-cleaning.md) for the complete stage
behavior.

## Scope and documentation alignment

These cleaning rules apply to the native CLI and library callers that explicitly
invoke report cleaning. The wasm bridge returns raw `ReportTable` values and
optionally exports those raw tables; it does not invoke business cleaning or
date normalization.[^wasm-bridge-rs][^commands-pipeline-rs]

Architecture guidance, config comments, and the README output conventions now
state that `MM.YYYY` is produced on successful normalization and that native
cleaning uses `date_<index>` on failure, matching the executable paths.[^architecture][^date-rs][^report-cleaning-rs][^readme][^pipeline-readme][^crate-readme]

## Relationships

- [Report cleaning](../pipeline/report-cleaning.md) implements code and value
  cleaning and both date-header paths.
- [CLI JSON contract](../contracts/cli-json-contract.md) carries counts and
  output paths for the native result rather than the cleaned row data itself.

[^readme]: Business output and normalization conventions
[^pipeline-readme]: Workspace output shape and pipeline-stage conventions
[^crate-readme]: Crate-level normalized table conventions
[^report-cleaning-rs]: Executable code, date, and numeric cleaning behavior
[^markdown-rs]: Cell formatting and whitespace normalization
[^date-rs]: Mistral-backed date adapter and no-key behavior
[^architecture]: Architecture guidance aligned with executable date behavior
[^commands-pipeline-rs]: Native async cleaning and string XLSX export
[^wasm-bridge-rs]: Wasm raw-table path without business cleaning
[^pipeline-tests-rs]: Offline normalized-output regression evidence
