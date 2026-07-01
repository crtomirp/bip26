# Binder activity: Molecular fingerprints with RDKit

This folder contains a Jupyter notebook activity for teaching molecular fingerprints.

Notebook:

- `molecular_fingerprints_rdkit_activity.ipynb`

The notebook covers:

1. MACCS keys
2. Morgan fingerprints
3. Active fingerprint bits
4. Tanimoto similarity
5. Atom-environment highlighting
6. Interactive molecule comparison

Recommended Binder link after pushing to GitHub:

```text
https://mybinder.org/v2/gh/crtomirp/bip26/HEAD?urlpath=lab/tree/binder_files/fingerprints/molecular_fingerprints_rdkit_activity.ipynb
```

## Required Binder dependencies

The repository `environment.yml` should contain at least:

```yaml
channels:
  - conda-forge
dependencies:
  - python=3.11
  - rdkit
  - notebook
  - jupyterlab
  - ipywidgets
  - pandas
  - numpy
  - matplotlib
```

If the repository already has an `environment.yml`, do not overwrite it. Add only missing packages.
