---
type: Schema
title: Domain models
description: "Pure data types and pipeline errors shared across native, wasm, and test targets."
resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/mod.rs
tags: [models, schema, errors]
generated: { by: "okf-knowledge/mistral-vibe", at: "2026-12-27T23:04:54Z" }
sources:
  - id: models-mod
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/mod.rs
    title: "Domain-model module surface and re-exports"
  - id: report-type-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/report_type.rs
    title: "ReportType variants, descriptors, and parsing"
  - id: report-table-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/report_table.rs
    title: "ReportTable and TableCell shapes"
  - id: pdf-input-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/pdf_input.rs
    title: "PdfInput variants and document identifiers"
  - id: ocr-output-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/ocr_output.rs
    title: "OcrOutput fields"
  - id: cleaned-report-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/cleaned_report.rs
    title: "CleanedReport and DataColumn fields"
  - id: code-value-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/code_value.rs
    title: "CodeValue fields"
  - id: error-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/error.rs
    title: "PipelineError variants"
  - id: contract-mod
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/contract/mod.rs
    title: "Distinct CLI ErrorCode and exit-code enums"
  - id: bin-tbel-pdf-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/bin/tbel-pdf.rs
    title: "Direct runtime error-to-exit-code behavior"
  - id: agents-md
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/AGENTS.md
    title: "Domain-model purity boundary"
---

# Domain models

`src/models/` is the pure data vocabulary shared by native, wasm, and tests.
Repository rules prohibit I/O and adapter responsibilities there; the current
module re-exports eight data types.[^agents-md][^models-mod]
See [dependency invariants](../architecture/dependency-invariants.md) for the
boundary and its enforcement.

## Re-exported types

`CleanedReport`, `DataColumn`, `CodeValue`, `OcrOutput`, `PdfInput`,
`ReportTable`, `TableCell`, and `ReportType` are re-exported from
`models/mod.rs`.[^models-mod]

| Type | Current shape or role |
| --- | --- |
| `ReportType` | Four report variants with Russian labels, snake-case stems, and aliases. |
| `PdfInput` | `Path`, `Bytes`, or `Url` input variants with optional identifiers and filenames. |
| `OcrOutput` | `markdown`, `page_count`, and `document_id`. |
| `ReportTable` | `headers`, `rows: Vec<Vec<TableCell>>`, and `table_index`. |
| `TableCell` | `content`, `row_index`, and `col_index`. |
| `CleanedReport` | `report_type`, `columns`, and `source_path: Option<PathBuf>`. |
| `DataColumn` | `header` and `values: Vec<String>`. |
| `CodeValue` | `code`, `name: Option<String>`, and `row_index`. |

These shapes come from the individual model modules.[^report-type-rs][^pdf-input-rs][^ocr-output-rs][^report-table-rs][^cleaned-report-rs][^code-value-rs]
`ReportType` behavior is detailed in [report types](../domain/report-types.md).

## Pipeline errors

`PipelineError` lives in `src/error.rs`, not in `src/models/`, and defines:
`IoError { operation, path, message }`, `NoFinancialTablesFound`,
`UnsupportedLayout(String)`, `InvalidHeader(String)`,
`DimensionValidationFailed(String)`, `ProviderError(String)`, `ParseError(String)`,
and `ExportError(String)`.[^error-rs]

It is distinct from the CLI `ErrorCode` enum. No conversion between those enums
is defined in their modules, and the current binary maps runtime errors directly
to stderr and exit code 1; the old claim of a general PipelineError-to-CLI
mapping is therefore not asserted.[^error-rs][^contract-mod][^bin-tbel-pdf-rs]
See [CLI JSON contract](./cli-json-contract.md) for declared types and actual
runtime behavior.

## Relationships

- [ProcessingFacade](../pipeline/processing-facade.md) consumes `PdfInput` and
  returns `ProcessingResult` containing `ReportTable` values.
- [Table extraction](../pipeline/table-extraction.md) produces the table and
  cell models used by downstream cleaning.

[^models-mod]: Domain-model module surface and re-exports
[^report-type-rs]: ReportType variants, descriptors, and parsing
[^report-table-rs]: ReportTable and TableCell shapes
[^pdf-input-rs]: PdfInput variants and document identifiers
[^ocr-output-rs]: OcrOutput fields
[^cleaned-report-rs]: CleanedReport and DataColumn fields
[^code-value-rs]: CodeValue fields
[^error-rs]: PipelineError variants
[^contract-mod]: Distinct CLI ErrorCode and exit-code enums
[^bin-tbel-pdf-rs]: Direct runtime error-to-exit-code behavior
[^agents-md]: Domain-model purity boundary
