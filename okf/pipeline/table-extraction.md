---
type: Process
title: Table extraction and validation
description: "Markdown table candidate extraction, page-continuation merging, and financial-table validation."
resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/table_extraction.rs
tags: [pipeline, tables, ocr]
generated: { by: "okf-knowledge/mistral-vibe", at: "2026-12-27T23:04:54Z" }
sources:
  - id: table-extraction-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/table_extraction.rs
    title: "Candidate parsing, continuation merging, and validity predicates"
  - id: processing-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/processing.rs
    title: "Candidate filtering and NoFinancialTablesFound behavior"
  - id: ocr-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/ocr.rs
    title: "OCR table-block selection and page joining"
  - id: report-cleaning-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/report_cleaning.rs
    title: "Downstream cleaning and its distinct strict code predicate"
  - id: lib-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/lib.rs
    title: "Public extraction function re-exports"
  - id: pipeline-readme
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/README.md
    title: "Workspace pipeline-stage overview"
  - id: balance-fixture
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tests/fixtures/ocr/buh_balans_2kv_2026.md
    title: "Committed OCR fixture with a page-boundary totals block"
  - id: pipeline-tests-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/tests/pipeline.rs
    title: "Page-boundary and fixture regression tests"
---

# Table extraction and validation

Candidate extraction and validity filtering turn preprocessed OCR markdown into
`ReportTable` values. Business cleaning is a separate downstream stage documented
in [report cleaning](./report-cleaning.md).[^table-extraction-rs][^processing-rs][^report-cleaning-rs][^pipeline-readme]

## Candidate extraction

`extract_table_candidates_from_markdown` parses markdown blocks into candidates.
The HTML `extract_table_candidates` variant uses `scraper` natively and has an
empty wasm stub; both extraction functions and `is_valid_financial_table` are
re-exported from `lib.rs`.[^table-extraction-rs][^lib-rs]
Mistral response parsing keeps only `type == "table"` blocks and joins page and
block content with blank lines, which determines the blocks seen by this stage.[^ocr-rs]

## Validation

`is_valid_financial_table` rejects tables with fewer than three columns or
fewer than three data rows. It then accepts a recognized financial header or at
least three code-like rows. Its extraction-level `is_code_like` counts ASCII
digits anywhere in a cell and accepts counts of two or three; this is distinct
from the stricter all-digits predicate used during business cleaning.[^table-extraction-rs][^report-cleaning-rs]

Filtering occurs in `ProcessingFacade`, not inside the predicate. Empty
candidates or zero valid tables produce `PipelineError::NoFinancialTablesFound`,
so an unmerged block is not invariably dropped silently.[^processing-rs]

## Page-boundary continuation merging

`flush_table_rows` appends a block to the previous candidate when all of these
hold: a previous candidate exists, the block has no financial header row, and
its first row contains an extraction-level code-like cell. A repeated financial
header starts a new table; an orphan block without a predecessor can still be
built as a standalone candidate.[^table-extraction-rs]

The committed balance-sheet fixture contains header-less totals rows 290/300
after a blank line, followed by a new liabilities header. The integration test
verifies that the totals merge into assets while the liabilities section remains
intact.[^balance-fixture][^pipeline-tests-rs]

## Relationships

- [ProcessingFacade](./processing-facade.md) invokes extraction and performs
  validity filtering.
- [OCR provider boundary](./ocr-provider-boundary.md) determines the markdown
  blocks supplied to extraction.
- [Report cleaning](./report-cleaning.md) consumes the validated tables and
  applies the separate business-code and normalization rules.

[^table-extraction-rs]: Candidate parsing, continuation merging, and validity predicates
[^processing-rs]: Candidate filtering and NoFinancialTablesFound behavior
[^ocr-rs]: OCR table-block selection and page joining
[^report-cleaning-rs]: Downstream cleaning and its distinct strict code predicate
[^lib-rs]: Public extraction function re-exports
[^pipeline-readme]: Workspace pipeline-stage overview
[^balance-fixture]: Committed OCR fixture with a page-boundary totals block
[^pipeline-tests-rs]: Page-boundary and fixture regression tests
