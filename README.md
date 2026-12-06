# FX-CORPUS

FX-CORPUS is a Python engineering framework for reproducible Forex data
ingestion, validation, storage, research workflows, and release preparation.
This repository contains the M01-M18 implementation and documentation; it does
not contain a historical Forex dataset.

## Architecture

- `fx_jits/` contains the backward-compatible Python package and CLI.
- `docs/` documents schemas, ontology, data engineering, methodology,
  multi-timeframe processing, orchestration, provenance, and release practices.
- `pyproject.toml` names the installable distribution `fx-corpus`.
- `requirements.txt` includes runtime and test dependencies.

The M01-M18 milestone history and interfaces are preserved. The legacy package
name, dataset identifiers, database schemas, and serialized formats remain
unchanged; see
[`docs/PROJECT_RENAME_COMPATIBILITY.md`](docs/PROJECT_RENAME_COMPATIBILITY.md).

## Installation

Use Python 3.11 or newer:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install -e . --no-deps
python -m fx_jits.cli --help
```

On macOS or Linux, activate the environment with
`source .venv/bin/activate`.

## Methodology and reproducibility

The `docs/` directory contains the feature dictionary, schema reference,
ontology, benchmark methodology, ingestion guidance, and pipeline
reproducibility details. Begin with
[`docs/M12_PIPELINE_ORCHESTRATION.md`](docs/M12_PIPELINE_ORCHESTRATION.md) and
[`docs/BENCHMARK_METHODOLOGY.md`](docs/BENCHMARK_METHODOLOGY.md).

No market data, derived artifacts, test fixtures, model artifacts, credentials,
or environment files are included. Research runs require separately sourced
inputs with verified usage and redistribution rights; preserve their
provenance and verify outputs using the included manifests and checksums.

## Licensing

No software or dataset license is selected or asserted. Confirm ownership and
redistribution permission before making this repository public.

