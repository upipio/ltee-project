# LTEE variant calling

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25650812.svg)](https://doi.org/10.5281/zenodo.25650812)

Variant calling on three *E. coli* clones from population Ara-3 of Richard
Lenski's Long-Term Evolution Experiment (LTEE), frozen at 5,000, 15,000 and
50,000 generations. Question: how many mutations accumulated, and is the
answer robust to the minimum read depth used to filter variant calls?

Built as the example project of the Reproducible and Open Science lessons.
The analysis steps follow the Data Carpentry lesson *Wrangling Genomics*
(CC BY 4.0).

Author: Luthfi Paundra (`upipio`)

## Publication

None yet. The data and biology are from Tenaillon et al. (2016), *Nature*
536:165–170, <https://doi.org/10.1038/nature18959>.

## Reproduce the results

Requirements: [Pixi](https://pixi.prefix.dev/latest/) and an internet
connection. Linux or macOS (on Windows use WSL2: `bwa`, `samtools` and
`bcftools` have no Windows builds). No other installation is needed.

```bash
git clone https://github.com/upipio/ltee-project.git
cd ltee-project
pixi run reproduce
```

`pixi run reproduce` installs the exact software versions in `pixi.lock`,
downloads the raw data and checks its checksums, runs the Snakemake workflow
and renders the report. A GitHub Action runs the same command on every push.

Other entry points:

- `pixi run run-nextflow` (the same pipeline in Nextflow)
- `pixi run compare-workflows` (checks that Snakemake and Nextflow give identical variant calls)
- `pixi run compare-to-shell` (checks that the shell script and Snakemake give identical variant calls)
- `pixi task list` (all tasks)

## Container

Docker image of the `pipeline` environment built from `pixi.lock` (see
comments in `containers/Dockerfile`):

```bash
docker build --platform linux/amd64 -f containers/Dockerfile --build-arg ENV_NAME=pipeline -t ltee-project:0.1.0 .
```

- Local image ID: `sha256:1cedc4e136833d8d6bbae62c42ed1b3128a1ca5bc861b12b84b875044f5a12eb`
- Registry digest: `ghcr.io/upipio/ltee-project@sha256:1cedc4e136833d8d6bbae62c42ed1b3128a1ca5bc861b12b84b875044f5a12eb`

## Hardware

Measured on 2026-12-26 (WSL2 Ubuntu on AMD Ryzen 7 5800X, 4 cores allocated to
the workflows): about 4.5G of disk for the software environments,
333M for the raw data and 100M for the Snakemake results. The
workflow takes under a minute (~40–48 seconds on 4 cores).

## Outputs

| Path | Content |
|------|---------|
| `reports/ltee-report.html` | The report: data, read quality, variants, the depth sensitivity analysis, software versions |
| `results/qc/multiqc/multiqc_report.html` | Read quality summary |
| `results/vcf/` | Filtered variant calls per sample (minimum depth from `config/config.yaml`) |
| `results/sensitivity/` | Variant calls at each depth in `sensitivity_depths` |
| `results/stats/` | Alignment (`flagstat`) and variant (`bcftools stats`) statistics |

Expected filtered variants at minimum depth 2: SRR2589044 10, SRR2584863 25,
SRR2584866 775.

## Data

Raw reads: a subset of three runs prepared by Data Carpentry, figshare,
<https://doi.org/10.6084/m9.figshare.7726454> (file `sub.tar.gz`, CC0).
Original runs in NCBI BioProject PRJNA295606. Reference: *E. coli* B str.
REL606, GenBank CP000819.1. Sources, provider checksums and our checksums are
in `metadata/`; the data is not stored in this repository.

## Repository contents

See the table in `docs/structure.md` (each folder also has its own README).

## Cite

See `CITATION.cff` (GitHub: "Cite this repository").

## License

Code: MIT (`LICENSE`). Report text and figures: CC BY 4.0. The raw data is
CC0 (see Data).

## Contact

Questions and problems: open an issue on GitHub (<https://github.com/upipio/ltee-project/issues>).
Contributions: see `CONTRIBUTING.md`. Everyone taking part follows `CODE_OF_CONDUCT.md`.
