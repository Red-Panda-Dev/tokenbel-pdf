---
type: Architecture
title: System architecture
description: "Current module dependencies and the distinct native CLI and wasm data flows."
resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/lib.rs
tags: [architecture, data-flow]
generated: { by: "okf-knowledge/mistral-vibe", at: "2026-12-27T23:20:50Z" }
sources:
  - id: lib-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/lib.rs
    title: "Public modules and target gates"
  - id: processing-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/processing.rs
    title: "ProcessingFacade extraction flow and result type"
  - id: ocr-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/ocr.rs
    title: "OCR acquisition boundary"
  - id: commands-pipeline-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/commands/pipeline.rs
    title: "Native CLI orchestration, cleaning, and output"
  - id: bin-tbel-pdf-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/bin/tbel-pdf.rs
    title: "Native process entrypoint and runtime error handling"
  - id: wasm-bridge-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/wasm_bridge.rs
    title: "Wasm requests, raw-table responses, and XLSX export"
  - id: report-cleaning-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/report_cleaning.rs
    title: "Downstream business cleaning of ProcessingResult"
  - id: architecture
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/ARCHITECTURE.md
    title: "Architecture document aligned with executable module direction"
---

# System architecture

The repository contains one `tbel-pdf` crate with public library modules, a
feature-gated native binary, and a wasm32 bridge. The current code separates
shared extraction from downstream native cleaning.[^lib-rs][^processing-rs][^commands-pipeline-rs][^wasm-bridge-rs]

## Current module direction

```text
Native CLI                         wasm bridge
src/bin/, src/commands/            src/wasm_bridge.rs
        \                                   /
         v                                 v
              ProcessingFacade
              src/processing.rs
                     |
                     v
          markdown + table_extraction
                     |
                     v
         ProcessingResult (ReportTable)
              |                 |
              | native CLI      | wasm bridge
              v                 v
 report_cleaning + dates   JsReportTable + optional
              |              raw-table XLSX
              v
 CleanedTable -> XLSX + SuccessContract
```

`ProcessingFacade` depends on markdown preprocessing, table extraction, models,
and the OCR trait.[^ocr-rs] It does not import `report_cleaning.rs`; instead,
`report_cleaning.rs` imports `ProcessingResult` from the facade module.[^processing-rs][^report-cleaning-rs]

## Native CLI flow

The binary parses `App`, executes the `pipeline` command, and exits with the
returned success code or maps a runtime error to stderr and exit code 1.[^bin-tbel-pdf-rs]
The command acquires OCR through `MistralOcrProvider`, calls
`ProcessingFacade`, runs `clean_report_tables_with_normalizer`, writes XLSX, and
prints `SuccessContract` JSON; `--emit-contract` additionally writes that JSON
to a file.[^commands-pipeline-rs]

See [ProcessingFacade](../pipeline/processing-facade.md),
[OCR provider boundary](../pipeline/ocr-provider-boundary.md),
[report cleaning](../pipeline/report-cleaning.md), and
[CLI JSON contract](../contracts/cli-json-contract.md) for the stage contracts.

## Wasm flow

The wasm bridge requires an explicit report type, calls the same facade, and
converts raw `ReportTable` values into `JsReportTable`. Its optional XLSX export
uses those raw tables; it does not invoke `report_cleaning` or date
normalization.[^wasm-bridge-rs]

## Documentation alignment

`ARCHITECTURE.md` now describes report cleaning as downstream of the shared
extraction facade and documents raw-table wasm output, matching the current
imports and entrypoints.[^architecture][^processing-rs][^report-cleaning-rs][^commands-pipeline-rs][^wasm-bridge-rs]

## Relationships

- [Dependency direction and invariants](./dependency-invariants.md) records the
  boundaries that preserve this module direction.

[^lib-rs]: Public modules and target gates
[^processing-rs]: ProcessingFacade extraction flow and result type
[^ocr-rs]: OCR acquisition boundary
[^commands-pipeline-rs]: Native CLI orchestration, cleaning, and output
[^bin-tbel-pdf-rs]: Native process entrypoint and runtime error handling
[^wasm-bridge-rs]: Wasm requests, raw-table responses, and XLSX export
[^report-cleaning-rs]: Downstream business cleaning of ProcessingResult
[^architecture]: Architecture document aligned with executable module direction
