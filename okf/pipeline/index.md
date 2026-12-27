# Pipeline

Processing stages and adapters that turn PDF input or OCR markdown into report tables and cleaned output.

- [Date normalization](date-normalization.md) — Mistral-backed date adaptation and the distinct synchronous and asynchronous cleaning fallbacks.
- [OCR provider boundary](ocr-provider-boundary.md) — The trait and provider implementations that isolate external OCR access and offline tests.
- [ProcessingFacade orchestration](processing-facade.md) — Shared target-neutral orchestration from OCR input or markdown to validated report tables.
- [Report cleaning](report-cleaning.md) — Business-level conversion of validated report tables into cleaned headers and string rows.
- [Table extraction and validation](table-extraction.md) — Markdown table candidate extraction, page-continuation merging, and financial-table validation.
