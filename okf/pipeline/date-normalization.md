---
type: Adapter
title: Date normalization
description: "Mistral-backed date adaptation and the distinct synchronous and asynchronous cleaning fallbacks."
resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/date.rs
tags: [dates, mistral, fallback]
generated: { by: "okf-knowledge/mistral-vibe", at: "2026-12-27T23:20:50Z" }
sources:
  - id: date-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/date.rs
    title: "DateNormalizer, Mistral-backed adapter, retries, cache, and stub"
  - id: report-cleaning-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/report_cleaning.rs
    title: "Synchronous month mapping and asynchronous date fallback"
  - id: commands-pipeline-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/commands/pipeline.rs
    title: "Production CLI date-normalizer construction and async cleaning"
  - id: date-prompt
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/prompts/financial_date_extraction.txt
    title: "Mistral date-extraction prompt and output rules"
  - id: wasm-bridge-rs
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/pdf_pipeline/tbel-pdf/src/wasm_bridge.rs
    title: "Wasm path without date normalization"
  - id: readme
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/README.md
    title: "Business MM.YYYY output convention"
  - id: architecture
    resource: https://github.com/Red-Panda-Dev/tokenbel-pdf/blob/main/ARCHITECTURE.md
    title: "Architecture guidance aligned with executable date behavior"
---

# Date normalization

Date normalization is intended to turn Russian/Belarusian financial headers
into `MM.YYYY`. The current implementation has two distinct cleaning paths and
a Mistral-backed adapter whose historical name can be misleading.[^readme][^date-rs][^report-cleaning-rs]

## Trait and implementations

`DateNormalizer` defines async `normalize_header`, using `async_trait(?Send)`
on wasm32 and the default attribute natively.[^date-rs]

- `RuleBasedDateNormalizer` is Mistral-backed despite its historical name. It
  uses `prompts/financial_date_extraction.txt`, an in-memory cache, and at most
  three request attempts.[^date-rs][^date-prompt]
- Native `new()` reads `MISTRAL_API_KEY` and `MISTRAL_DATE_MODEL`;
  `with_config` and `with_model` accept explicit configuration. The production
  CLI uses `with_model(api_key, "mistral-large-latest")` and then calls the
  asynchronous cleaner.[^date-rs][^commands-pipeline-rs]
- `StubDateNormalizer` returns configured mappings and otherwise passes the
  original header through for deterministic tests.[^date-rs]

## Adapter behavior

Empty headers return empty. Without an API key, the adapter caches and returns
the original header unchanged. With a key, invalid model output or request
errors are retried up to `MAX_RETRIES = 3`; after exhaustion, the public
`normalize_header` method returns `Ok(original_header)` rather than propagating
the request error. `DateError::Parse` is used by the request layer and by test
doubles.[^date-rs]

## Cleaning fallbacks are different

- Synchronous `clean_report_tables` calls `normalize_date_header` in
  `report_cleaning.rs`: a recognized month plus four-digit year becomes
  `MM.YYYY`; anything else becomes `date_<fallback_index>`.[^report-cleaning-rs]
- Asynchronous `clean_report_tables_with_normalizer` accepts only valid
  `MM.YYYY` from the adapter. Invalid output or `Err` becomes `date_<index>`;
  it does not call the synchronous month mapper. Thus a no-key adapter returns
  the raw header and the async cleaner emits `date_<index>`.[^report-cleaning-rs][^date-rs]
- The wasm bridge does not invoke either cleaning path or date normalization.[^wasm-bridge-rs]

See [report cleaning](./report-cleaning.md) and
[normalization rules](../domain/normalization-rules.md) for output scope.

## Documentation alignment

`ARCHITECTURE.md` and the `DateNormalizerConfig` comments now describe the
original-header no-key behavior and asynchronous `date_<index>` fallback,
matching the executable adapter and cleaner.[^architecture][^date-rs][^report-cleaning-rs]

[^date-rs]: DateNormalizer, Mistral-backed adapter, retries, cache, and stub
[^report-cleaning-rs]: Synchronous month mapping and asynchronous date fallback
[^commands-pipeline-rs]: Production CLI date-normalizer construction and async cleaning
[^date-prompt]: Mistral date-extraction prompt and output rules
[^wasm-bridge-rs]: Wasm path without date normalization
[^readme]: Business MM.YYYY output convention
[^architecture]: Architecture guidance aligned with executable date behavior
