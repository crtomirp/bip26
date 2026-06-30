# Practical Molecular Data Cleaning with RDKit

This repository is ready for **Binder** and contains a practical Jupyter activity for the microMOOC unit on molecular data cleaning.

## Launch with Binder

After uploading this folder to a GitHub repository, create a Binder link using:

```text
https://mybinder.org/v2/gh/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME/HEAD?urlpath=lab/tree/practical_molecular_data_cleaning_rdkit.ipynb
```

Replace `YOUR_GITHUB_USERNAME` and `YOUR_REPOSITORY_NAME` with your GitHub details.

## Files

- `practical_molecular_data_cleaning_rdkit.ipynb` — main student notebook
- `messy_molecular_dataset.csv` — intentionally messy molecular dataset
- `environment.yml` — Binder/conda environment with RDKit
- `postBuild` — small Binder setup script

## Activity topics

The notebook demonstrates:

- loading molecular data,
- validating SMILES,
- displaying molecules with RDKit,
- canonical SMILES generation,
- duplicate detection,
- salts and mixtures,
- largest-fragment standardization,
- activity-unit conversion,
- descriptor calculation,
- data-quality flags,
- cleaned CSV export.

Suggested duration: **45–75 minutes**.

## Local use

To run locally with conda:

```bash
conda env create -f environment.yml
conda activate chemoinformatics-data-cleaning
jupyter lab
```
