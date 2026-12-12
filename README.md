# SNAP Spectral Clustering

## Goal

Test whether spectral clustering can recover the 42 departments of a European research
institution using only the email network between its members
([SNAP email-Eu-core](https://snap.stanford.edu/data/email-Eu-core.html)).

## Method (summary)

1. Make the email graph undirected, remove self-loops, keep the largest connected component (986 people).
2. Build the symmetric normalized Laplacian and compute its eigenvalues; use the eigengap to suggest *k*.
3. Cluster with the Ng–Jordan–Weiss algorithm (k smallest eigenvectors → row normalization → k-means),
   for the eigengap *k* and for *k* = 42.
4. Compare clusters with the departments (ARI, NMI) and measure modularity.

All steps, explanations and results are in
[notebooks/Spectral_Clustering.ipynb](notebooks/Spectral_Clustering.ipynb).

## Setup

```bash
pip install -r requirements.txt
```

Download `email-Eu-core.txt.gz` and `email-Eu-core-department-labels.txt.gz` from
[SNAP](https://snap.stanford.edu/data/email-Eu-core.html) into `data/raw/`.

## How to Reproduce

Open `notebooks/Spectral_Clustering.ipynb` and run all cells from top to bottom.
Tables are written to `outputs/tables/` and figures to `outputs/figures/`
(see [outputs/tables/README.md](outputs/tables/README.md)).

## Team
