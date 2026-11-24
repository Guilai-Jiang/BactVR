# BactVR

[![build](https://github.com/Guilai-Jiang/BactVR/actions/workflows/build-conda.yml/badge.svg)](https://github.com/Guilai-Jiang/BactVR/actions/workflows/build-conda.yml)
[![license](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](LICENSE)

Virulence and resistance gene profiling for bacteria. One command runs both
modules and produces a single summary row.

## Requirements

Python ≥ 3.9 and, on `PATH`:

| Tool | Version |
|---|---|
| `diamond` | ≥ 2.2 |
| `amrfinder` | ≥ 3.11 |

## Install

```bash
conda create -n bactvr -c conda-forge -c bioconda \
  python=3.10 diamond ncbi-amrfinderplus click
conda activate bactvr
pip install .
```

## Database

The database is distributed as a release asset:

```bash
curl -LO https://github.com/Guilai-Jiang/BactVR/releases/download/db-v1.0/bactvr-db-1.0.tar.gz
mkdir -p ~/bactvr-db && tar xzf bactvr-db-1.0.tar.gz -C ~/bactvr-db
export BACTVR_DB=~/bactvr-db
```

It is located in this order: `--db` → `$BACTVR_DB` →
`$CONDA_PREFIX/share/bactvr/db` → `./db`.

| File | Content |
|---|---|
| `VFDB_setB_pro.fas` | VFDB set B proteins |

AMRFinderPlus downloads its own resistance database (`amrfinder -u`, or set
`AMRFINDER_DB`).

## Usage

```bash
bactvr -q genome.fna.gz -p sample -o results -n 8
```

| Option | Meaning |
|---|---|
| `-q, --query` | input genome: fasta/fastq, optionally gzipped |
| `-v, --vf` | run virulence gene comparison |
| `-a, --amr` | run resistance gene comparison |
| `-p, --prefix` | output file prefix |
| `-o, --outdir` | output directory |
| `-n, --n_thread` | threads (default 8) |
| `--db` | database directory |

With no module flag, both modules run.

## Output

| File | Content |
|---|---|
| `*.summary.txt` | virulence scores, resistance class and counts |
| `*.vf.txt` | virulence gene hits |
| `*.amr.txt` | resistance gene hits |

## License

GPL-3.0-or-later. See [LICENSE](LICENSE) and [COPYING](COPYING). Database terms
are described in [docs/DATABASE-LICENSES.md](docs/DATABASE-LICENSES.md).

## Contact

Questions, bug reports and suggestions are very welcome. Please open an
[issue](https://github.com/Guilai-Jiang/BactVR/issues) or write to
[gljiang@alu.suda.edu.cn](mailto:gljiang@alu.suda.edu.cn).
