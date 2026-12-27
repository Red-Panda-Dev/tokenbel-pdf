---
type: Contract
title: CLI JSON contract
description: "CLI contract types and the actual native command behavior for inputs, outputs, errors, and exit codes."
resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/contract/mod.rs
tags: [cli, contract, native]
generated: { by: "okf-knowledge/mistral-vibe", at: "2026-12-27T23:20:50Z" }
sources:
  - id: contract-mod
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/contract/mod.rs
    title: "ExitCode, ErrorCode, SuccessContract, and FailureContract definitions"
  - id: commands-pipeline-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/commands/pipeline.rs
    title: "Pipeline arguments, report-type resolution, outputs, and success emission"
  - id: bin-tbel-pdf-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/bin/tbel-pdf.rs
    title: "Runtime error stderr and exit-code behavior"
  - id: lib-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/lib.rs
    title: "Native target gate and contract re-exports"
  - id: report-type-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/report_type.rs
    title: "Report-type aliases and filename matching"
  - id: ocr-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/ocr.rs
    title: "Local path and byte input handling in the OCR provider"
  - id: cli-contract-doc
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/docs/cli-contract.md
    title: "CLI arguments, schemas, and process exit behavior documentation"
  - id: pipeline-readme
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/README.md
    title: "Workspace CLI and exit-code documentation"
  - id: agents-md
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/AGENTS.md
    title: "Requirement to keep CLI contract documentation and tests synchronized"
---

# CLI JSON contract

`src/contract/mod.rs` defines native contract types, but the current binary does
not emit every defined type. Success constructs and prints `SuccessContract`;
runtime errors are printed to stderr and mapped to exit code 1 without
constructing `FailureContract`.[^contract-mod][^commands-pipeline-rs][^bin-tbel-pdf-rs]
The module and its re-exports are excluded from wasm32.[^lib-rs]

## Declared contract types

`ExitCode` declares Success = 0, UsageError = 1, PipelineError = 2, and
ProviderError = 3. These are enum values, not a complete description of current
process behavior.[^contract-mod]
Clap usage errors are handled before command execution and currently exit with
code 2; this process behavior is distinct from the declared `PipelineError = 2`
variant.[^cli-contract-doc][^bin-tbel-pdf-rs]

`ErrorCode` serializes six variants in `snake_case`:
`no_financial_tables_found`, `unsupported_layout`, `invalid_header`,
`dimension_validation_failed`, `provider_error`, and `parse_error`.[^contract-mod]

### Success shape

```json
{
  "output_json": "output.json",
  "output_xlsx": "/tmp/output.xlsx",
  "document_id": "doc-123",
  "report_type": "balance_sheet",
  "row_count": 42,
  "column_count": 4
}
```

`output_xlsx` is optional; the other fields are required by the struct.[^contract-mod]
On success the command prints this JSON to stdout, returns exit code 0, and
writes the same JSON to `--emit-contract <PATH>` when that option is present.[^commands-pipeline-rs]

### Failure type shape

`FailureContract` contains `error_code`, `error_message`, and optional
`document_id`.[^contract-mod]

```json
{
  "error_code": "no_financial_tables_found",
  "error_message": "No tables detected",
  "document_id": "doc-456"
}
```

This is the serde shape only. The current binary's `Err` branch logs and prints
the error to stderr, returns 1, and does not construct or print this JSON.[^bin-tbel-pdf-rs]
The command path constructs `ExitCode::Success`; it does not construct the
UsageError, PipelineError, or ProviderError exit variants.[^commands-pipeline-rs][^bin-tbel-pdf-rs]

## Current `pipeline` behavior

- `--input-url <URL_OR_PATH>` is required. Existing non-HTTP(S) local files
  become `PdfInput::Path`; other values remain URL inputs. The OCR provider
  reads path/byte content locally and uploads it as a base64 data URL unless an
  override is configured.[^commands-pipeline-rs][^ocr-rs]
- Report type resolution tries `--report-type` as a case-insensitive exact
  alias, then case-insensitive substring matching of any alias in the input
  string, and finally returns `PipelineError::ParseError`. The CLI does not use
  the facade's `BalanceSheet` fallback.[^commands-pipeline-rs][^report-type-rs]
- `--output-xlsx <PATH>` overrides the default `<sanitized_stem>_output.xlsx`.
  `--output-json` defaults to `output.json` and is represented in
  `SuccessContract.output_json`; the command does not write row data to that
  path.[^commands-pipeline-rs]
- `--emit-contract <PATH>` writes the success JSON to a file.
  `--emit-stage-artifacts` is a boolean flag and writes stage files under the
  derived `<output_stem>_artifacts/` directory.[^commands-pipeline-rs]

See [report types](../domain/report-types.md) for aliases and the facade-only
fallback, [ProcessingFacade](../pipeline/processing-facade.md) for extraction,
and [report cleaning](../pipeline/report-cleaning.md) for the native cleaning
stage.

## Documentation alignment

`pdf_pipeline/docs/cli-contract.md` and `pdf_pipeline/README.md` now document
the same argument forms, JSON shapes, report-type aliases, and process exit
behavior as the executable code. Repository rules require future contract or
runtime changes to update the documentation and relevant tests together.[^cli-contract-doc][^pipeline-readme][^contract-mod][^commands-pipeline-rs][^bin-tbel-pdf-rs][^agents-md]

## Relationships

- [Domain models](./domain-models.md) defines `PipelineError`, which is distinct
  from the CLI `ErrorCode` enum; no automatic mapping between them is implied.
- [Dependency invariants](../architecture/dependency-invariants.md) records the
  native target boundary and the requirement to keep contract changes
  synchronized.

[^contract-mod]: ExitCode, ErrorCode, SuccessContract, and FailureContract definitions
[^commands-pipeline-rs]: Pipeline arguments, report-type resolution, outputs, and success emission
[^bin-tbel-pdf-rs]: Runtime error stderr and exit-code behavior
[^lib-rs]: Native target gate and contract re-exports
[^report-type-rs]: Report-type aliases and filename matching
[^ocr-rs]: Local path and byte input handling in the OCR provider
[^cli-contract-doc]: CLI arguments, schemas, and process exit behavior documentation
[^pipeline-readme]: Workspace CLI and exit-code documentation
[^agents-md]: Requirement to keep CLI contract documentation and tests synchronized
