# AllTheBacteria metadata

Cleaned and curated essential metadata for the [AllTheBacteria](https://allthebacteria.org/docs/) (ATB)
genome collection: species, collection year, country, MLST and quality flag for every genome.

One folder per ATB version:

| folder | ATB version | genomes (all) | genomes (HQ only) |
|---|---|---|---|
| [`202408/`](202408/) | release 0.2 + incremental 2024-08 | 2,440,377 | 2,346,079 |

## Usage

```bash
cd 202408
mamba env create -f environment.yml     # first time only
mamba activate atb-metadata
jupyter lab atb_metadata.ipynb
```

**Just want the table?** Download
[`202408/output/atb202408_metadata.tsv.gz`](202408/output/atb202408_metadata.tsv.gz) (all genomes) or
[`202408/output/atb202408_metadata.hq.tsv.gz`](202408/output/atb202408_metadata.hq.tsv.gz) (high-quality genomes only).
Columns: `genome`, `species`, `year`, `country`, `mlst`, `hq`.

The notebook shows how it was made: downloading ATB's files, cleaning them, manual curation and
joining. The manual curation is included (`output/*.curated.csv`), so you can rebuild the same table.

## Adding a version

Each folder is self-contained, so older results stay reproducible.

1. Copy the notebook, `environment.yml` and `README.md` into a new folder (e.g. `202505/`).
2. In the notebook, update the download list and checksums, the output file name and the latest
   plausible collection year.
3. Run it, curate the new review files, and add a row to the table above.

## Citation

Please cite [AllTheBacteria](https://allthebacteria.org/docs/faq/) if you use this data.
