# CLI Contract

This document describes the declared contract types and the observable behavior
of the current `tbel-pdf` command-line interface. The executable sources are
authoritative: `tbel-pdf/src/contract/mod.rs`,
`tbel-pdf/src/commands/pipeline.rs`, and `tbel-pdf/src/bin/tbel-pdf.rs`.

## `pipeline` subcommand

```bash
tbel-pdf pipeline [OPTIONS] --input-url <INPUT_URL>
```

| Option | Required | Current behavior |
| ------ | -------- | ---------------- |
| `-i, --input-url <INPUT_URL>` | yes | PDF URL or local path used as OCR input. |
| `-r, --report-type <REPORT_TYPE>` | no | Explicit report-type alias; inferred from the input string when omitted. |
| `--output-json <OUTPUT_JSON>` | no | Path recorded in `SuccessContract.output_json`; defaults to `output.json`. No row-data file is written to this path. |
| `--output-xlsx <OUTPUT_XLSX>` | no | XLSX destination; defaults to `<sanitized_stem>_output.xlsx` in the current directory. |
| `--emit-stage-artifacts` | no | Boolean flag; writes intermediate files under `<output_stem>_artifacts/`. |
| `--emit-contract <EMIT_CONTRACT>` | no | Writes the success contract JSON to this file in addition to stdout. |
| `-h, --help` | no | Prints command help. |

Existing non-HTTP(S) local files become `PdfInput::Path`; other inputs remain
URLs. The OCR provider reads path/byte content locally and uploads it as a
base64 data URL unless a document-URL override is configured.

### Report-type resolution

Resolution occurs in this order:

1. `--report-type` is matched case-insensitively against a complete alias.
2. The input string is matched case-insensitively for any alias occurring as a
   substring.
3. If neither succeeds, the command returns `PipelineError::ParseError` and the
   process exits with code 1.

| Business report | Accepted aliases |
| --------------- | ---------------- |
| Balance sheet | `balance_sheet`, `balance` |
| Income statement | `income_statement`, `income` |
| Cash flow | `statement_cash_flow`, `cash_flow`, `cashflow` |
| Equity changes | `statement_equity_changes`, `equity`, `capital` |

The CLI always passes a resolved type to `ProcessingFacade`; it does not use the
facade library's fallback to `BalanceSheet`.

## Process exit behavior

| Code | Current meaning |
| ---- | --------------- |
| `0` | The command completed successfully and printed `SuccessContract` JSON. |
| `1` | A runtime error occurred after argument parsing, including report-type resolution, missing credentials, OCR, provider, or pipeline failures. |
| `2` | Clap rejected command-line usage before command execution, such as an unknown option or a missing required subcommand/argument. |

`src/contract/mod.rs` also declares `ExitCode::Success = 0`,
`UsageError = 1`, `PipelineError = 2`, and `ProviderError = 3`. These enum
values do not describe the complete process mapping above. The current command
path constructs only `ExitCode::Success`; it does not construct the other three
variants, and the binary maps runtime errors directly to code 1.

## Success contract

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

`output_xlsx` is optional and can be `null`; the other fields are required by
`SuccessContract`. On success, the command prints this JSON to stdout, returns
code 0, and duplicates it to `--emit-contract <PATH>` when provided.

## Failure behavior and declared failure types

Runtime errors are logged and printed to stderr. The current binary does not
construct or print `FailureContract` JSON and returns code 1. Clap usage errors
are also printed to stderr, before command execution, and return code 2.

`FailureContract` remains a declared serde type with this shape:

```json
{
  "error_code": "no_financial_tables_found",
  "error_message": "No tables detected",
  "document_id": "doc-456"
}
```

Its fields are `error_code`, `error_message`, and optional `document_id`.
`ErrorCode` serializes these variants in `snake_case`:

- `no_financial_tables_found`
- `unsupported_layout`
- `invalid_header`
- `dimension_validation_failed`
- `provider_error`
- `parse_error`

`PipelineError` and the CLI `ErrorCode` are distinct enums; no automatic
conversion between them is defined.

## Example

```bash
export MISTRAL_API_KEY="your-key"

tbel-pdf pipeline   --input-url https://example.com/reports/2025.09_balance_sheet_company.pdf   --report-type balance_sheet   --output-xlsx /tmp/balance.xlsx   --emit-contract /tmp/contract.json
```

On success, `/tmp/contract.json` contains the success shape above. On failure,
inspect stderr and the process exit code; do not expect a failure JSON file.

## Integration notes

- Logs and errors are written to stderr.
- Success JSON is written to stdout and optionally duplicated to
  `--emit-contract`; runtime failures currently produce no contract JSON.
- `--output-json` is metadata in `SuccessContract`, not a destination for
  extracted rows.
- Changes to `src/contract/mod.rs`, the binary error path, or command behavior
  must update this document and the relevant contract tests together.
