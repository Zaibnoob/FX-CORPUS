# Public-Safe Bundle Exclusions

This bundle intentionally contains framework code and technical documentation
only. The following repository content was not copied:

| Excluded content | Reason |
| --- | --- |
| `data/raw/forex.sqlite3` | Original market observations have unverified redistribution rights. |
| All of `data/exports/` outside this bundle | Includes CSV/JSONL/Parquet exports, M05/M10 releases, pipeline artifacts, analytics, labels, annotations, and reports that may derive from the original observations. |
| `models/` | Model and metadata artifacts may encode or derive from unverified market data. |
| `logs/` | Runtime logs are unnecessary and may disclose local or operational information. |
| `.env` and `.env.example` | Credentials and environment configuration are not needed in this bundle. |
| `tests/` and test fixtures | Tests may reference local datasets or contain fixtures; they are retained only in the source workspace. |
| Python bytecode and cache directories | Generated machine-local artifacts are unnecessary. |
| Root project README | Replaced here with a bundle-specific dataset card that describes the limited contents accurately. |
| `docs/DATA_PROVENANCE.md` | Contains source-workspace-specific provenance discussion; this bundle includes a release-focused policy instead. |
| `docs/M13_M17_RESEARCH_FINALIZATION.md` | Contains acceptance-run details and data-dependent results, which are excluded from this publication bundle. |
| `docs/CURRENCY_STRENGTH.md` | Contains a source-workspace-specific statement about observed pair coverage; this data-derived coverage detail is not needed to describe the framework. |
| `docs/PROJECT_RENAME_REFERENCE_AUDIT.md` | Lists workspace-specific historical artifact counts and paths; the framework compatibility note is included instead. |

No real-market data, data-derived feature/annotation/label, benchmark result,
or synthetic demonstration fixture is included. See
`docs/DATA_PROVENANCE_AND_REDISTRIBUTION.md` for the release policy.

