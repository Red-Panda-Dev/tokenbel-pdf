# TBel PDF Pipeline

Cargo workspace for extracting Belarusian financial reports from PDF/OCR output and exporting normalized business tables.

The workspace contains one Rust crate, `tbel-pdf`, compiled as both a native CLI and a wasm-compatible library.

## What The Pipeline Produces

For each financial PDF, the pipeline produces rows shaped like:

```text
code | 01.2025 | 01.2024
010  | 5622    | 6042
020  | -4218   | -4213
```

Business conventions:

- `code` is the statutory report line code.
- Date columns are normalized from Russian/Belarusian headers to `MM.YYYY` when normalization succeeds; native cleaning uses `date_N` placeholders on failure.
- Values are integer thousands of BYN and are stored as strings in `CleanedTable` and XLSX cells.
- Parenthesized values are negative.
- Dash, empty, and unparseable numeric values are normalized to `0`.
- Descriptor and OCR-only helper columns are removed.

The native CLI applies business cleaning after `ProcessingFacade` returns validated tables. The wasm bridge returns raw `ReportTable` values and does not apply business cleaning or date normalization.

## Supported Report Types

| CLI value | Business report | Example fixture |
| --------- | --------------- | --------------- |
| `balance_sheet` or `balance` | Бухгалтерский баланс | `file122_balance_sheet.md` |
| `income_statement` or `income` | Отчет о прибылях и убытках | `file111_income_statement.md` |
| `statement_cash_flow`, `cash_flow`, or `cashflow` | Отчет о движении денежных средств | `file133_cashflow.md` |
| `statement_equity_changes`, `equity`, or `capital` | Отчет об изменениях капитала | golden tests |

## Pipeline Stages

1. OCR the PDF with Mistral and receive markdown.
2. Preprocess markdown by cleaning LaTeX fragments and joining continuation lines.
3. Extract markdown tables into `ReportTable` values.
4. Validate financial tables using headers and code-like rows.
5. Clean business rows by aligning the code column, removing blank OCR columns, skipping numbering rows, and normalizing dates/numbers.
6. Export one flattened XLSX sheet and print a JSON success contract; runtime errors go to stderr.
7. Optionally write stage artifacts for debugging.

## OCR Edge Cases Covered

The real fixtures lock down these observed OCR patterns:

- Company metadata merged into the first financial table before the real header.
- Blank OCR columns between label and code columns.
- Numbering rows such as `1 | 2 | 3 | 4`.
- Multi-line labels where continuation text appears outside the markdown row.
- Continuation tables split across pages or separated by signatures.

## Workspace Layout

```text
pdf_pipeline/
├── Cargo.toml
├── README.md
├── ci-check.sh
├── docs/cli-contract.md
├── tests/
│   ├── fixtures/ocr/       # committed real OCR markdown fixtures
│   ├── fixtures/source_of_truth/
│   └── golden/
└── tbel-pdf/
    ├── README.md
    ├── prompts/
    ├── src/
    └── tests/
```

## CLI Usage

```bash
export MISTRAL_API_KEY="your-key"

cargo run --features cli -- pipeline \
  --input-url https://cetco-resurs.by/file111.pdf \
  --report-type income_statement \
  --output-xlsx file111_output.xlsx \
  --emit-stage-artifacts \
  --emit-contract file111_contract.json
```

Arguments:

| Argument | Required | Description |
| -------- | -------- | ----------- |
| `--input-url <URL_OR_PATH>` | yes | PDF URL or path used as OCR input |
| `--report-type <TYPE>` | no | Explicit case-insensitive alias; any alias is inferred by substring match when omitted |
| `--output-json <PATH>` | no | Path recorded in `SuccessContract.output_json`; defaults to `output.json`; no row-data file is written |
| `--output-xlsx <PATH>` | no | XLSX destination; defaults to `<sanitized_stem>_output.xlsx` |
| `--emit-stage-artifacts` | no | Writes OCR markdown, extracted tables, cleaned tables, and metadata |
| `--emit-contract <PATH>` | no | Writes the success JSON contract to a file; the contract is also printed |

## Stage Artifacts

With `--emit-stage-artifacts`, the CLI writes `<output_stem>_artifacts/`:

| File | Purpose |
| ---- | ------- |
| `ocr_output.md` | raw OCR markdown returned by Mistral |
| `tables.json` | extracted `ReportTable` candidates after preprocessing/validation |
| `cleaned_tables.json` | final normalized business rows before XLSX export |
| `meta.json` | document id, report type, table counts, and XLSX path |

## Testing

Offline validation does not require a Mistral key:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --features cli -- -D warnings
cargo test --workspace --features cli
```

## Coverage

Coverage uses `cargo-llvm-cov` and measures library code only. The CLI feature is intentionally excluded so the number tracks reusable pipeline modules rather than command/export plumbing.

Install the tool once:

```bash
cargo install cargo-llvm-cov
```

Run coverage from this workspace:

```bash
bash coverage.sh
```

The script runs `cargo llvm-cov -p tbel-pdf --lib`, prints line/function/region coverage, shows missing lines, writes the HTML report to `target/coverage/index.html`, and fails if line coverage is below `70%`.

Override the threshold locally when needed:

```bash
COVERAGE_FAIL_UNDER_LINES=80 bash coverage.sh
```

`ci-check.sh` also runs the same library coverage gate when `cargo-llvm-cov` is installed. If the tool is missing, CI prints a skip message and continues.

Real OCR smoke runs require `MISTRAL_API_KEY`:

```bash
cargo run --features cli -- pipeline --input-url https://cetco-resurs.by/file111.pdf --report-type income_statement --emit-stage-artifacts
cargo run --features cli -- pipeline --input-url https://cetco-resurs.by/file122.pdf --report-type balance_sheet --emit-stage-artifacts
cargo run --features cli -- pipeline --input-url https://cetco-resurs.by/file133.pdf --report-type cashflow --emit-stage-artifacts
```

## Development Notes

- Rust toolchain is pinned to `1.94.0` in `rust-toolchain.toml`.
- `ProcessingFacade` is the shared extraction entry point for native CLI and wasm bridge; native cleaning is downstream, while wasm returns raw tables.
- Models in `src/models/` are pure and must not own I/O.
- OCR, PDF, scraper, and export boundaries live outside model types.
- Contract-type or runtime-behavior changes must be reflected in `docs/cli-contract.md` and the relevant tests.

## Exit Codes

Current process behavior:

| Code | Meaning |
| ---- | ------- |
| `0` | Success; `SuccessContract` JSON is printed. |
| `1` | Runtime error after argument parsing, including report-type, credential, OCR, provider, or pipeline failures. |
| `2` | Clap rejected command-line usage before command execution. |

`ExitCode` separately declares `Success = 0`, `UsageError = 1`,
`PipelineError = 2`, and `ProviderError = 3`. The current command path constructs
only `Success`; runtime errors are mapped directly to code 1 by the binary.
Runtime failures do not emit `FailureContract` JSON. See
[`docs/cli-contract.md`](docs/cli-contract.md) for the complete contract.
