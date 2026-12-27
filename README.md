# TokenBel PDF Pipeline

Rust pipeline for turning Belarusian statutory financial PDF reports into normalized tabular data for TokenBel products.

The project handles OCR output from financial statements, finds report tables, normalizes report codes and values, and writes business-ready XLSX output and JSON success contracts.

## Business Purpose

The pipeline is built for Belarusian individual accounting reports submitted as PDFs. It extracts the accounting line-code table from each report and converts it to a stable format:

| Column | Meaning |
| ------ | ------- |
| `code` | statutory report line code, for example `010`, `300`, `700` |
| `MM.YYYY` | normalized reporting period, for example `01.2025` or `12.2025` |
| value cells | integer values in thousand BYN |

Normalization rules:

- Spaces and non-breaking spaces are removed from numbers: `5 622` -> `5622`.
- Parentheses become negative values: `(4 218)` -> `-4218`.
- Dash values become zero: `-` -> `0`; empty and unparseable numeric cells also become `0`.
- Decimal comma values are truncated to integer thousands: `1 986,99` -> `1986`.
- OCR-only numbering rows such as `1 | 2 | 3 | 4` are skipped.

Date headers produce `MM.YYYY` only when normalization succeeds; native cleaning
uses `date_N` placeholders on failure. `CleanedTable` and XLSX cells store values
as strings. The wasm bridge returns raw `ReportTable` values and does not apply
business cleaning or date normalization.

## Supported Reports

| Report type | CLI value | Business rows currently covered by real fixtures |
| ----------- | --------- | ------------------------------------------------ |
| Balance sheet | `balance_sheet` or `balance` | assets `110-300`, equity/liabilities `410-700` |
| Income statement | `income_statement` or `income` | rows `010-260` |
| Cash flow statement | `statement_cash_flow`, `cash_flow`, or `cashflow` | rows `020-140` |
| Equity changes statement | `statement_equity_changes`, `equity`, or `capital` | supported by model/tests |

## Repository Layout

```text
tokenbel-pdf/
├── ARCHITECTURE.md
├── README.md
├── okf/                         # OKF v0.3 knowledge bundle
└── pdf_pipeline/
    ├── README.md
    ├── tests/fixtures/ocr/       # committed real OCR markdown fixtures
    ├── tests/golden/             # golden regression files
    └── tbel-pdf/                 # single Rust crate: library + CLI + wasm bridge
```

## Typical Commands

```bash
cd pdf_pipeline
cargo fmt --all --check
cargo clippy --workspace --all-targets --features cli -- -D warnings
cargo test --workspace --features cli
```

Live OCR requires `MISTRAL_API_KEY`:

```bash
export MISTRAL_API_KEY="your-key"
cargo run --features cli -- pipeline \
  --input-url https://cetco-resurs.by/file111.pdf \
  --report-type income_statement \
  --emit-stage-artifacts
```

## Real Regression Fixtures

The test suite includes committed OCR markdown from real reports:

- `pdf_pipeline/tests/fixtures/ocr/file111_income_statement.md`
- `pdf_pipeline/tests/fixtures/ocr/file122_balance_sheet.md`
- `pdf_pipeline/tests/fixtures/ocr/file133_cashflow.md`
- `pdf_pipeline/tests/fixtures/ocr/buh_balans_2kv_2026.md`
- `pdf_pipeline/tests/fixtures/ocr/file_bold_totals_balance_sheet.md`

These tests run offline and protect business-critical OCR edge cases: metadata merged into a financial table, blank OCR columns, split continuation labels, and multi-page report sections.

## Knowledge Documentation (OKF)

`okf/` holds an Open Knowledge Format (OKF v0.3) bundle: markdown concept documents with YAML frontmatter, cross-links, `sources[]` provenance, and footnote-attributed claims grounded in source. It is intended for both humans and AI agents navigating the pipeline. Start at `okf/index.md` and append to `okf/log.md` when concepts are added or refreshed.

## Related TokenBel Projects

- `tokenbel.info`
- `dashboard.tokenbel.info`
