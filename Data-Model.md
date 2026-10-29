> Mirrored from [`docs/architecture/DATA_MODEL.md`](https://github.com/dboles99/bachelorpadplus_rust/blob/feat/phase-01-foundation-ui/docs/architecture/DATA_MODEL.md) (content sha256 `4a627d25faab`) by `scripts/Sync-Wiki.ps1`. **Edit the source, not this page** -- the next sync overwrites it.

# Data Model

SQLite is the default local metadata store.

Proposed tables:

- documents
- document_versions
- projects
- tasks
- steps
- prompts
- rosettas
- artifacts
- artifact_metadata
- notes
- topics
- entities
- tags
- relationships
- semantic_metadata
- embeddings
- filename_candidates
- file_events
- recovery_sessions
- clipboard_items
- notebook_cells
- notebook_outputs
- security_events
- signatures
- integrity_checks
- settings
- schema_migrations

Sensitive rows must inherit the owning document/project security policy.
