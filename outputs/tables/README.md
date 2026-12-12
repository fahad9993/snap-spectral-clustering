# Output files

All files are produced by [notebooks/Spectral_Clustering.ipynb](../../notebooks/Spectral_Clustering.ipynb).
The explanations of each step are in the notebook itself.

## Tables (`outputs/tables/`)

| File | Notebook step | Content |
|---|---|---|
| `01_data_summary.csv` | 1. Load and check | Size of the graph, self-loops, departments, reciprocity, connected components |
| `02_department_sizes.csv` | 2. Preprocess | People per department: `size_all` (all 1,005 people) and `size_lcc` (986 people in the largest connected component) |
| `04_cluster_assignments.csv` | 4. Spectral clustering | One row per person: node ID, true department, cluster for the eigengap *k* and for *k* = 42 |
| `05_clustering_results.csv` | 5. Evaluation | ARI, NMI and modularity (mean ± std over 10 k-means seeds), plus the true departments as a reference |

## Figures (`outputs/figures/`)

| File | Notebook step | Content |
|---|---|---|
| `02_department_sizes.png` | 2. Preprocess | Number of people per department |
| `03_eigenvalues_eigengap.png` | 3. Laplacian | Smallest 50 eigenvalues and the eigengaps |
| `05_department_cluster_heatmap.png` | 5. Evaluation | Share of each department in each cluster (*k* = 42) |
| `05_network_k2_vs_k42.png` | 5. Evaluation | Force-directed network drawing, coloured by the eigengap clustering (*k* = 2) and by the *k* = 42 clustering |
