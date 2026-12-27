# Knowledge Bundle Update Log

Newest first. Logs only what the okf-knowledge skill creates, updates, or
discovers during a run. Entries older than 2026-06-25 are pruned to keep this
file under 1000 lines; the full history remains in git
(`git log --follow -- okf/log.md`, add `-p` to see removed content).

## 2026-12-27

- **Migration**: [Knowledge bundle](/index.md) — migrated the existing bundle from OKF v0.1 to v0.3 with repository-URL resources, `sources[]` provenance, footnotes, generated actors, relative links, and a newest-first log.
- **Update**: [Knowledge bundle](/index.md) — updated the OKF v0.3 labels in `AGENTS.md`, `README.md`, and `ARCHITECTURE.md` and synchronized external documents and source comments with executable behavior after owner-approved expanded write scope.
- **Update**: [CLI JSON contract](/contracts/cli-json-contract.md) and [Date normalization](/pipeline/date-normalization.md) — corrected the `ErrorCode` re-export documentation and aligned the exhausted-retry log message with `Ok(original_header)`.
- **Creation**: [Report cleaning](/pipeline/report-cleaning.md) — split business cleaning from table extraction because it is a distinct downstream stage with its own canonical source and public API.
- **Update**: [CLI JSON contract](/contracts/cli-json-contract.md) — aligned arguments, local inputs, report-type resolution, output paths, contract shapes, and actual runtime error behavior with the binary and command code.
- **Update**: [Date normalization](/pipeline/date-normalization.md) and [Normalization rules](/domain/normalization-rules.md) — distinguished the Mistral-backed adapter, synchronous month mapping, asynchronous `date_N` fallback, and native-versus-wasm scope.
- **Update**: [System architecture](/architecture/system-architecture.md), [Dependency direction and invariants](/architecture/dependency-invariants.md), and [ProcessingFacade orchestration](/pipeline/processing-facade.md) — corrected the cleaning dependency direction and limited the shared boundary to extraction.
- **Update**: [Table extraction and validation](/pipeline/table-extraction.md) — added facade, OCR, committed-fixture, and regression-test provenance and clarified validation and continuation behavior.
- **Update**: [Report types](/domain/report-types.md), [OCR provider boundary](/pipeline/ocr-provider-boundary.md), [Domain models](/contracts/domain-models.md), and [Target and feature boundaries](/build/target-feature-boundaries.md) — refreshed aliases, runtime exit behavior, error relationships, and current target provenance.
- **Conflict**: [CLI JSON contract](/contracts/cli-json-contract.md) — `pdf_pipeline/docs/cli-contract.md` disagreed with executable arguments, JSON shapes, and exit/failure behavior; the conflict was initially left unresolved, then resolved by rewriting the document to match the code.
- **Conflict**: [CLI JSON contract](/contracts/cli-json-contract.md) — the `pdf_pipeline/README.md` exit table assigned usage, pipeline, and provider errors to codes 1, 2, and 3, while the current binary maps runtime errors to code 1; the conflict was initially left unresolved, then resolved by updating the exit table and runtime notes.
- **Conflict**: [System architecture](/architecture/system-architecture.md) and [Date normalization](/pipeline/date-normalization.md) — `ARCHITECTURE.md` and a config comment disagreed with executable cleaning direction and no-key date behavior; the conflict was initially left unresolved, then resolved by updating `ARCHITECTURE.md` and the `date.rs` comments.
- **Conflict**: [Report types](/domain/report-types.md) — the crate README listed aliases absent from `VARIANTS`; the executable alias table was retained and the crate, workspace, and CLI documents were then aligned with it.
- **Update**: [Table extraction and validation](/pipeline/table-extraction.md) and [Report cleaning](/pipeline/report-cleaning.md) — added the committed page-boundary and bold-total fixture references to the READMEs; the missing historical PDF remains unavailable and is not used as evidence.
- **Conflict**: [Table extraction and validation](/pipeline/table-extraction.md) — the historical log referenced `examples/Buh-balans-za-2-kv.-2026-g.pdf`, which is not committed; only the committed OCR fixture and regression test are used as evidence.

## 2026-08-25

- **Update**: [Table extraction and validation](/pipeline/table-extraction.md) — documented page-boundary continuation merging for header-less totals rows using the committed balance-sheet OCR fixture and regression test.
- **Update**: [CLI JSON contract](/contracts/cli-json-contract.md) — recorded the local-file to `PdfInput::Path` change and stderr failure behavior in the native command.

## 2026-06-25

- **Creation**: [Knowledge bundle](/index.md) — initialized the repository-root knowledge bundle.
- **Creation**: [System architecture](/architecture/system-architecture.md) and [Dependency direction and invariants](/architecture/dependency-invariants.md) — added the initial architecture concepts.
- **Creation**: [ProcessingFacade orchestration](/pipeline/processing-facade.md), [OCR provider boundary](/pipeline/ocr-provider-boundary.md), [Table extraction and validation](/pipeline/table-extraction.md), and [Date normalization](/pipeline/date-normalization.md) — added the initial pipeline concepts.
- **Creation**: [CLI JSON contract](/contracts/cli-json-contract.md) and [Domain models](/contracts/domain-models.md) — added the initial contract concepts.
- **Creation**: [Report types](/domain/report-types.md) and [Normalization rules](/domain/normalization-rules.md) — added the initial domain concepts.
- **Creation**: [Target and feature boundaries](/build/target-feature-boundaries.md) — added the initial build concept.
- **Update**: [Knowledge bundle](/index.md) — recorded the evidence-priority rule for conflicts between executable code and documentation.
