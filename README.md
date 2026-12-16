# Quantum many-body systems

[简体中文](README.zh.md) · [Planning and receipts](https://github.com/quantum-atlas-ai/QatlibQuantumManyBody/issues) · [Apache-2.0](LICENSE) · [NOTICE](NOTICE)

Tensor networks, locality, entanglement dynamics, topology and thermalization. The [scope](workflow/scope.json) assigns 1,129 [candidate papers](workflow/candidates.csv) to this repository. None have been admitted or registered. The Lean root has no domain declarations. Batch 144 is the final audit.

We formalize original research papers. Reviews, surveys, tutorials, lecture notes and textbooks help locate primary sources. They remain available for citation and do not count as new formalization targets.

| Group | Topic | Candidates | Batches |
|---|---|---:|---:|
| C21 | Matrix product states and transfer operators | 103 | 1–13 |
| C24 | Area laws and propagation bounds | 104 | 14–26 |
| C23 | DMRG and time evolution truncation | 104 | 27–39 |
| C22 | PEPS, MERA and tensor network contraction | 103 | 40–52 |
| C25 | Quenches and relaxation | 103 | 53–65 |
| C26 | Localization and disorder | 97 | 66–78 |
| C27 | Scrambling and out-of-time-order correlators | 103 | 79–91 |
| C28 | Floquet systems and time crystals | 103 | 92–104 |
| C29 | Topological phases and geometric invariants | 103 | 105–117 |
| C30 | Eigenstate thermalization and quantum chaos | 103 | 118–130 |
| D11 | Non-Hermitian dynamics and exceptional points | 103 | 131–143 |

## Paper review

From the repository root, use Python 3.11 or later. Batches preserve the source order within each group and contain at most eight works. Only pinned editions with verified digests can be downloaded. The [admission list](workflow/admitted.json) is empty, so the download command makes no requests and writes no files.

```sh
python3 -B scripts/fetch_papers.py --check
python3 -B scripts/fetch_papers.py --list --batch 1
python3 -m venv .paper-tools
. .paper-tools/bin/activate
python -m pip install 'qatlas-cli==0.34.0'
python -B scripts/fetch_papers.py --download .papers --batch 1
```

## Independent build

Use Lean 4.35.0. The only direct dependency is [Qatlib v2026.12.10](https://github.com/quantum-atlas-ai/qatlib/releases/tag/v2026.12.10). The [baseline](workflow/baseline.json) records Metadata v2026.12.10 and the template revision. Other domain repositories are not required.

```sh
python3 -B scripts/check.py lint
python3 -B scripts/check_work_identities.py
python3 -B scripts/export_metadata.py
```

Automatic checks cover the roster, package lock and source binding. The empty root imports no Qatlib modules and needs no Qatlib artifacts. Run the optional Lean check in the [workflow](.github/workflows/verify.yml) to verify the root and its import. Before admitting papers, enable source retrieval for fixed editions, a full build, lint, consumer tests, axiom checks, compiled declaration export and paper review.
