# Output tables

This folder holds the tables produced by the spectral clustering pipeline on the
SNAP **email-Eu-core** dataset. Each section below explains one CSV file.

Source data: <https://snap.stanford.edu/data/email-Eu-core.html>

- `email-Eu-core.txt.gz`: directed edge list. Each line `u v` means person `u` sent at least one email to person `v`.
- `email-Eu-core-department-labels.txt.gz`: one line per person, `node department`. This is the ground truth.

---

# Step 1: data validation

## Table: `01_data_validation.csv`

**Purpose:** check that the edge list and the label file are clean and consistent
with each other, and describe the graph before any clustering is done.

### Edge list

| Output                            | Value | Meaning                                                                                                   |
| --------------------------------- | ----- | --------------------------------------------------------------------------------------------------------- |
| Nodes in edge list                | 1005  | Number of people (email accounts), numbered 0–1004. Each person is one node.                              |
| Directed edges (incl. self-loops) | 25571 | Lines in the edge file. Each is a one-way link `u → v`. No line is repeated.                              |
| Self-loops                        | 642   | Edges where `u = v` (a person emailing themselves). They carry no information about links between people. |
| Directed edges (excl. self-loops) | 24929 | Real person-to-person links that remain after self-loops are removed (25571 − 642).                       |

### Label file

| Output                               | Value | Meaning                                                                                                           |
| ------------------------------------ | ----- | ----------------------------------------------------------------------------------------------------------------- |
| Label rows                           | 1005  | Lines in the label file, one per person.                                                                          |
| Unique labelled nodes                | 1005  | Every label row refers to a different person.                                                                     |
| Duplicate label rows                 | 0     | No person is listed twice, so nobody belongs to two departments.                                                  |
| Missing values in labels             | 0     | Every row has both a node ID and a department ID.                                                                 |
| Number of departments                | 42    | Number of ground-truth groups.                                                                                    |
| Department ID range                  | 0-41  | Department IDs run in sequence with no gaps.                                                                      |
| Labelled nodes absent from edge list | 0     | Every labelled person appears in the graph.                                                                       |
| Graph nodes without a label          | 0     | Every node in the graph has a department. Together with the row above, this means the two files match one-to-one. |

### Connectivity (direction ignored)

| Output                              | Value        | Meaning                                                                              |
| ----------------------------------- | ------------ | ------------------------------------------------------------------------------------ |
| Isolated nodes after removing loops | 19           | People whose only edges were self-loops. After those are removed they have degree 0. |
| Weakly connected components         | 20           | Number of separate pieces in the graph when edge direction is ignored.               |
| Largest WCC size                    | 986          | Size of the main connected piece. All 42 departments are present in it.              |
| Other WCC sizes                     | [1, 1, …, 1] | The other 19 pieces each contain one node: these are the 19 isolated nodes.          |

### Direction structure

| Output                        | Value   | Meaning                                                                                                                                        |
| ----------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Strongly connected components | 203     | Number of groups in which every person can reach every other person by following edges in their direction.                                     |
| Largest SCC size              | 803     | Size of the largest such group. The other groups are mostly single people who only send or only receive email.                                 |
| Reciprocity                   | 0.7112  | Share of directed edges that have a matching reverse edge. In 71.1% of cases, if A emailed B then B also emailed A (8,865 two-way pairs).      |
| Directed density              | 0.02471 | Existing edges divided by all possible directed edges: 24929 / (1005 × 1004). Only about 2.5% of possible links exist, so the graph is sparse. |

### What these results mean for the next steps

1. **Remove self-loops.** They raise a node's degree in the degree matrix D without
   linking it to anyone, which skews the normalized Laplacian
   `L_norm = I − D^(-1/2) W D^(-1/2)`.
2. **Make the graph undirected.** Spectral clustering needs a symmetric affinity
   matrix W. Since reciprocity is high (0.71), little information is lost. The
   undirected graph has 16,064 edges (24,929 − 8,865 two-way pairs counted once).
3. **Cluster the largest connected component (986 nodes).** Isolated nodes have
   degree 0, so `D^(-1/2)` cannot be computed for them. Also, each connected
   component adds one zero eigenvalue to the Laplacian: with 20 components, the
   eigengap heuristic would wrongly suggest k = 20. The 19 isolated nodes are
   reported separately.
4. **Use sparse matrices.** At about 2.5% density, `scipy.sparse` and `eigsh`
   are much more efficient than dense matrices.
5. **Ground truth is complete.** Every node has exactly one department, so
   clustering results can be compared with the 42 departments using external
   metrics (ARI, NMI, purity).

**Note:** department sizes are very uneven (from 1 person to 109 people).
Spectral clustering followed by k-means tends to produce clusters of similar
size, so very small departments are unlikely to be recovered as separate clusters.

# Step 2 – Department Label Distribution

## Table: `02_department_summary.csv`

| Metric                                 | Value  | Meaning                                                         |
| -------------------------------------- | ------ | --------------------------------------------------------------- |
| Departments                            | 42     | Number of distinct department labels (IDs 0–41)                 |
| Smallest department size               | 1      | Smallest number of people in a department                       |
| Largest department size                | 109    | Largest number of people in a department (department 4)         |
| Median department size                 | 14.5   | Half of the departments have fewer than 14.5 members            |
| Mean department size                   | 23.93  | Average department size (1,005 / 42)                            |
| Departments with < 5 members           | 7      | Very small departments                                          |
| Departments with < 10 members          | 14     | Small departments (includes the 7 above)                        |
| Largest department share of all people | 0.1085 | Department 4 contains 10.85% of all people                      |
| Departments losing members in LCC      | 11     | Departments that contain at least one of the 19 excluded people |
| Departments lost entirely in LCC       | 0      | Departments with no members left in the LCC                     |

**Key observations**

- **Highly unequal sizes.** Department sizes range from 1 to 109. The mean (23.93) is well above the median (14.5), so the distribution is right-skewed: a few large departments and a long tail of small ones.
- **Many small departments.** One third of the departments (14 of 42) have fewer than 10 members, and departments 18 and 33 have only one member each.
- **No single department dominates.** The largest department holds only 10.85% of people.
- **The LCC filter does not remove any department.** All 42 departments remain, so k = 42 is still a valid choice for the domain-knowledge clustering run.

---

## Table 2: `02_department_sizes.csv`

One row per department, sorted by size from largest to smallest.

| Column       | Meaning                                                               |
| ------------ | --------------------------------------------------------------------- |
| `department` | Department ID (0–41)                                                  |
| `size_all`   | Number of people in the department in the full dataset (1,005 people) |
| `size_lcc`   | Number of people in the department within the LCC (986 people)        |
| `dropped`    | People excluded by the LCC filter (`size_all − size_lcc`)             |

**Departments affected by the LCC filter**

| Department | size_all | size_lcc | dropped |
| ---------- | -------- | -------- | ------- |
| 21         | 61       | 56       | 5       |
| 1          | 65       | 62       | 3       |
| 4          | 109      | 107      | 2       |
| 7          | 51       | 49       | 2       |
| 14         | 92       | 91       | 1       |
| 15         | 55       | 54       | 1       |
| 17         | 35       | 34       | 1       |
| 9          | 32       | 31       | 1       |
| 16         | 25       | 24       | 1       |
| 20         | 14       | 13       | 1       |
| 34         | 13       | 12       | 1       |
| **Total**  |          |          | **19**  |

**Key observations**

- The 19 excluded people are spread over 11 departments, mostly one or two per department.
- Department 21 is affected most (5 people, 61 → 56). Its loss is still small relative to its size.
- The relative order of department sizes is almost unchanged, so the LCC filter does not distort the ground truth.

---

## Implications for the clustering analysis

1. **Recovering all 42 departments exactly is unrealistic.**
   - Spectral clustering approximately minimizes a normalized cut, which favors groups with many internal edges relative to their total degree.
   - A department with one or two members has at most one internal edge.
   - Small departments are therefore expected to merge into larger clusters.
2. **Chance-corrected evaluation is needed.** Department sizes are unequal, so cluster–department agreement will be measured with the Adjusted Rand Index (ARI), which corrects for agreement expected by chance, alongside Normalized Mutual Information (NMI).
3. **k = 42 is kept for the domain-knowledge run (Run B).** All 42 departments are still present among the 986 LCC nodes.
