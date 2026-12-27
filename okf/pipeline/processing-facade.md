---
type: Service
title: ProcessingFacade orchestration
description: "Shared target-neutral orchestration from OCR input or markdown to validated report tables."
resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/processing.rs
tags: [pipeline, orchestration, extraction]
generated: { by: "okf-knowledge/mistral-vibe", at: "2026-12-27T23:12:56Z" }
sources:
  - id: processing-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/processing.rs
    title: "ProcessingFacade, options, flow, and ProcessingResult"
  - id: lib-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/lib.rs
    title: "Public facade and model re-exports"
  - id: error-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/error.rs
    title: "PipelineError variants used by the facade"
  - id: ocr-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/ocr.rs
    title: "OcrProvider input to the full processing path"
  - id: report-type-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/report_type.rs
    title: "Filename-based report-type inference"
  - id: commands-pipeline-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/commands/pipeline.rs
    title: "Native explicit report type and downstream cleaning"
  - id: wasm-bridge-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/wasm_bridge.rs
    title: "Wasm explicit report type and raw-table result"
---

# ProcessingFacade orchestration

`ProcessingFacade` is the shared extraction boundary for native and wasm
callers. It turns PDF input through an OCR provider, or pre-extracted markdown,
into validated `ReportTable` values; business cleaning is downstream rather
than part of this service.[^processing-rs][^commands-pipeline-rs][^wasm-bridge-rs]

## Processing flow

1. `process(input, ocr)` acquires `OcrOutput` through `&dyn OcrProvider` and
   wraps provider failures as `PipelineError::ProviderError`.[^processing-rs][^ocr-rs][^error-rs]
2. `process_markdown(markdown, page_count, document_id)` is synchronous and
   constructs `OcrOutput` directly for callers that already have OCR markdown.[^processing-rs]
3. Both paths clean LaTeX, preprocess markdown, and extract table candidates.[^processing-rs]
4. Empty candidates and candidates with no valid financial tables each produce
   `PipelineError::NoFinancialTablesFound`.[^processing-rs][^error-rs]
5. `max_tables` is applied after validation. Report type comes from explicit
   options, then filename inference on `document_id`, then `BalanceSheet`.[^processing-rs][^report-type-rs]

The resulting `ProcessingResult` contains `document_id`, `report_type`,
`tables`, `page_count`, and `preprocessed_markdown`.[^processing-rs]
`ProcessingFacade`, `ProcessingFacadeBuilder`, `ProcessingOptions`, and
`ProcessingResult` are re-exported from `lib.rs`.[^lib-rs]

## Entrypoint scope

The native CLI resolves or rejects report type before calling the facade and
then invokes [report cleaning](./report-cleaning.md). The wasm bridge also
requires an explicit report type and returns raw tables. Consequently, the
facade's `BalanceSheet` fallback is library behavior, not a fallback used by
those two entrypoints.[^commands-pipeline-rs][^wasm-bridge-rs][^processing-rs]

## Relationships

- [OCR provider boundary](./ocr-provider-boundary.md) supplies the full path's
  external input.
- [Table extraction and validation](./table-extraction.md) defines candidate
  parsing and validity filtering used here.
- [Report types](../domain/report-types.md) documents aliases and the distinct
  CLI and facade resolution rules.
- [Domain models](../contracts/domain-models.md) includes the input/table data
  types and the separate `PipelineError` enum.

[^processing-rs]: ProcessingFacade, options, flow, and ProcessingResult
[^lib-rs]: Public facade and model re-exports
[^error-rs]: PipelineError variants used by the facade
[^ocr-rs]: OcrProvider input to the full processing path
[^report-type-rs]: Filename-based report-type inference
[^commands-pipeline-rs]: Native explicit report type and downstream cleaning
[^wasm-bridge-rs]: Wasm explicit report type and raw-table result
