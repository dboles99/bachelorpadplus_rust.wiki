# Crates

> Derived from each crate's own `//!` header by `scripts/Sync-Wiki.ps1`. The header is the source; fix it there. For how the crates fit together, see [Architecture](Architecture).

| Crate | What it owns |
| --- | --- |
| [`bp-audit`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-audit) | Security audit history: what happened to a document, never what was in it. |
| [`bp-buffer`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-buffer) | The BachelorPad+ text buffer. |
| [`bp-clipboard`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-clipboard) | Clipboard history. |
| [`bp-config`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-config) | Configuration for BachelorPad+. |
| [`bp-core`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-core) | Core document and workspace model for BachelorPad+. |
| [`bp-crypto`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-crypto) | The `.bpadx` encrypted document format (ADR-0021). |
| [`bp-data`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-data) | Operations on structured data: validate, format, minify, sort, count. |
| [`bp-editor`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-editor) | Editing operations, caret and selection, undo and redo. |
| [`bp-embeddings`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-embeddings) | Embedding providers for Phase 10 semantic search (E1, E2, E3). |
| [`bp-execution`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-execution) | Running one notebook cell, as a fresh subprocess, and nothing more. |
| [`bp-files`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-files) | Safe file loading and saving for BachelorPad+. |
| [`bp-formats`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-formats) | Format detection and profiles. |
| [`bp-history`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-history) | Crash-safe recovery journal. |
| [`bp-integrity`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-integrity) | Hashing, signing and verification as they touch a filesystem (specs.md section 15). |
| [`bp-naming`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-naming) | Semantic filename grammar for BachelorPad+. |
| [`bp-notebook`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-notebook) | Notebooks: the cell model, the operations on it, and Jupyter interchange. |
| [`bp-platform`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-platform) | The platform seam ADR-0001 requires (specs.md section 20). |
| [`bp-redaction`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-redaction) | Redaction that destroys text, and inspection of the metadata a document carries without being asked (specs.md section 15; "metadata leakage" is one of section 24's threat categories). |
| [`bp-research`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-research) | Citations, papers, and what makes a document a research document. |
| [`bp-search`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-search) | Find and replace within a document. |
| [`bp-secrets`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-secrets) | Secret scanning: find credentials in a document, and never hold one. |
| [`bp-security`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-security) | Security profiles and the policy they resolve to (ADR-0020). |
| [`bp-semantic`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-semantic) | Deterministic extraction: titles, keywords, summaries, outlines. |
| [`bp-storage`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-storage) | The local metadata store (specs.md section 21). |
| [`bp-theme`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-theme) | Theme data for BachelorPad+. |
| [`bp-ui`](https://github.com/dboles99/bachelorpadplus_rust/tree/feat/phase-01-foundation-ui/crates/bp-ui) | The BachelorPad+ application shell. |
