# Linear Algebra in Python

Python notebooks from the **Linear Algebra** course (Sharif University of Technology, Fall 2024).
They put core linear-algebra ideas — vectors, matrices, distances, broadcasting, correlation (a symmetric matrix), clustering — into practice with NumPy / pandas.

> The datasets and task descriptions come from the course materials. The code and written explanations in the notebooks are my own work.

## Projects

| # | Folder | Topics | Libraries |
|---|--------|--------|-----------|
| 1 | [`01_knn_and_kmeans`](01_knn_and_kmeans/knn_and_kmeans.ipynb) | KNN classifier and K-Means clustering written from scratch; image segmentation | NumPy, OpenCV, Matplotlib, SciPy |
| 2 | [`02_data_visualization`](02_data_visualization/data_visualization.ipynb) | Bar / box plots, correlation matrix and masked heatmaps | pandas, Matplotlib, seaborn |

### 1. KNN and K-Means from scratch
- **KNN on the Iris dataset** – 120 labelled flowers are used to classify 30 new ones.
  - Pairwise squared Euclidean distances computed three ways: two loops, one loop, and a fully vectorised version using broadcasting (all three are checked to give identical results).
  - `k = 10` nearest neighbours with `np.argpartition`, majority vote with `scipy.stats.mode`.
  - Result: **accuracy = 1.0** on the 30 test flowers.
- **K-Means** implemented step by step (initialise centroids → assign clusters → update centroids → convergence check), then used for **image segmentation / colour quantisation** of a photo for `k = 2 … 5`:

![K-Means segmentation for k = 2..5](assets/kmeans_segmentation.png)

### 2. Data visualisation
- **Diamonds dataset** (53,940 rows) – average price per cut split by clarity (bar plot with confidence intervals) and box plots of price per cut and per clarity.
- **Unidro geochemical dataset** (1,226 samples × 31 elements, concentrations in ppm) – correlation matrix, `coolwarm` and `jet` heatmaps, and a triangular mask that hides the redundant half of the symmetric correlation matrix (the written answer explains why `M[i][j] = M[j][i]`).

![Lower-triangular correlation heatmap](assets/correlation_heatmap_lower.png)

## Repository structure

```
linear-algebra-in-python/
├── 01_knn_and_kmeans/
│   ├── knn_and_kmeans.ipynb
│   ├── data/           # Iris .npy files (train / test features and labels)
│   └── images/         # figures used in the notebook, road.jpg for segmentation
├── 02_data_visualization/
│   ├── data_visualization.ipynb
│   ├── data/           # diamonds.csv, unidro_data.csv
│   └── images/
├── assets/             # result figures shown in this README
├── requirements.txt
└── README.md
```

## Running the notebooks

```bash
pip install -r requirements.txt
jupyter notebook
```

Open a notebook and run it from its own folder (paths such as `data/...` are relative to the notebook).
Both notebooks are saved with their outputs, so GitHub shows the results without running anything.
