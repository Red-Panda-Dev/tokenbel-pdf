---
type: Domain Enum
title: Report types
description: "The four supported Belarusian financial report kinds, aliases, and inference behavior."
resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/report_type.rs
tags: [domain, report-types, inference]
generated: { by: "okf-knowledge/mistral-vibe", at: "2026-12-27T23:20:50Z" }
sources:
  - id: report-type-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/models/report_type.rs
    title: "ReportType variants, aliases, display, and filename inference"
  - id: processing-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/processing.rs
    title: "Facade report-type options and BalanceSheet fallback"
  - id: commands-pipeline-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/commands/pipeline.rs
    title: "CLI report-type resolution and failure behavior"
  - id: cli-contract-doc
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/docs/cli-contract.md
    title: "CLI report-type aliases and inference documentation"
  - id: crate-readme
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/README.md
    title: "Crate report-type aliases and fixture documentation"
  - id: pipeline-readme
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/README.md
    title: "Workspace report-type aliases and CLI guidance"
  - id: readme
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/README.md
    title: "Business context for supported Belarusian report types"
---

# Report types

The pipeline targets Belarusian individual accounting reports. `ReportType`
defines four variants, each with a Russian label, a snake-case display stem,
and the exact aliases below.[^report-type-rs][^readme]

## Variants and aliases

| Variant | Russian | Display stem | Code aliases |
| --- | --- | --- | --- |
| `BalanceSheet` | Баланс | `balance_sheet` | `balance_sheet`, `balance` |
| `IncomeStatement` | Отчёт о прибылях и убытках | `income_statement` | `income_statement`, `income` |
| `StatementCashFlow` | Отчёт о движении денежных средств | `statement_cash_flow` | `statement_cash_flow`, `cash_flow`, `cashflow` |
| `StatementEquityChanges` | Отчёт об изменениях капитала | `statement_equity_changes` | `statement_equity_changes`, `equity`, `capital` |

`Display` emits the display stem. `FromStr` accepts a case-insensitive exact
alias; `try_from_filename` lowercases the input and accepts the first variant
whose any alias occurs as a substring, so matching is not limited to the four
display stems.[^report-type-rs]

## Resolution by entrypoint

The native CLI tries `--report-type` first, then `try_from_filename` on the
input string, and returns `PipelineError::ParseError` if both fail. It always
passes an explicit type to the facade and does not use the facade fallback.[^commands-pipeline-rs][^processing-rs]

Library callers of `ProcessingFacade` can instead supply
`ProcessingOptions.report_type`; when absent, the facade calls
`try_from_filename` on `document_id` and finally defaults to `BalanceSheet`.[^processing-rs]
See [ProcessingFacade](../pipeline/processing-facade.md) and
[CLI JSON contract](../contracts/cli-json-contract.md) for those distinct paths.

## Documentation alignment

The crate README, workspace README, and CLI document now use the exact
`VARIANTS` aliases and describe input-substring inference, matching the
executable enum and command resolver.[^crate-readme][^pipeline-readme][^cli-contract-doc][^readme][^report-type-rs][^commands-pipeline-rs]

## Relationships

- [Domain models](../contracts/domain-models.md) includes `ReportType` in the
  shared data vocabulary.
- [Normalization rules](./normalization-rules.md) defines the output conventions
  applied after a report type has been selected.

[^report-type-rs]: ReportType variants, aliases, display, and filename inference
[^processing-rs]: Facade report-type options and BalanceSheet fallback
[^commands-pipeline-rs]: CLI report-type resolution and failure behavior
[^cli-contract-doc]: CLI report-type aliases and inference documentation
[^crate-readme]: Crate report-type aliases and fixture documentation
[^pipeline-readme]: Workspace report-type aliases and CLI guidance
[^readme]: Business context for supported Belarusian report types
