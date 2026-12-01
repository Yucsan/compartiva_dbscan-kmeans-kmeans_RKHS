# 🔬 Clustering with DBSCAN, KMeans and KMeans-RKHS

[Versión en español](README.md)

Comparison of three unsupervised clustering algorithms on a 2D dataset with **four geometric shapes** (convex and non-convex), combining hyperparameter exploration, internal validation and external validation.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Viz-11557c)
![Colab](https://img.shields.io/badge/Google_Colab-Notebook-F9AB00?logo=googlecolab&logoColor=white)

---

## 📌 Description

The aim is to check **which algorithm can recover the real structure** of a set of points made up of rings, circles and compact clouds, and to analyse how far the usual validation indices (Silhouette, Calinski-Harabasz) reflect the visual quality of the result.

| Algorithm | Key idea | Hyperparameters explored |
|---|---|---|
| **DBSCAN** | Clustering by local density; detects noise | `eps` ∈ {0.3, 0.5, 0.8, 1.2, 1.8, 2.5} × `min_samples` ∈ {3, 5, 10} |
| **KMeans** | Partitions by minimising the distance to the centroid (convex groups) | `n_clusters = 4` |
| **KMeans-RKHS** | KMeans on the RBF kernel matrix (feature space) | 16 values of `gamma` between 0.001 and 500 |

### The dataset

2D points with four structures: two compact clouds (convex) and two concentric rings (non-convex).

<p align="center">
  <img src="img/01_dataset_original.png" alt="Original dataset without clustering" width="480">
</p>

---

## 🧪 Methodology

1. **Initial analysis**: dataset loading, descriptive statistics and plot without clustering.
2. **DBSCAN**: 6×3 hyperparameter grid, showing the number of groups, noise and internal indices (calculated only on non-noise points).
3. **KMeans**: clustering with 4 clusters and centroids.
4. **KMeans-RKHS**: 4×4 grid varying `gamma`, with the RBF kernel (`rbf_kernel`) as the new data representation.
5. **Final training** with the visually chosen hyperparameters, and construction of an `agrupamientos` DataFrame.
6. **External validation** between pairs of algorithms: ARI, Homogeneity, Completeness, V-Score, NMI and AMI.

---

## 📊 Results

### Optimal hyperparameters (visual selection)

- **DBSCAN**: `eps = 1.8`, `min_samples = 3` → 4 groups, 0 noise points
- **KMeans-RKHS**: `gamma = 0.03` (approximate valid range: 0.03 – 0.1)

#### Hyperparameter exploration

**DBSCAN** (6×3 grid: `eps` × `min_samples`)

![DBSCAN exploration](img/02_dbscan_grid.png)

**KMeans-RKHS** (4×4 grid: `gamma`)

![KMeans-RKHS exploration](img/04_kmeans_rkhs_grid.png)

**KMeans** (4 groups, with centroids)

<p align="center">
  <img src="img/03_kmeans.png" alt="KMeans with 4 groups" width="480">
</p>

### Final comparison of the three clusterings

![Comparison of the final clusterings](img/05_comparacion_final.png)

| Algorithm | Silhouette | Calinski-Harabasz | Recovers the 4 shapes? |
|---|:--:|:--:|:--:|
| DBSCAN | 0.544 | 7411.4 | ✅ |
| KMeans | **0.602** | **10784.4** | ❌ |
| KMeans-RKHS | 0.544 | 7411.4 | ✅ |

> KMeans gets the highest internal indices and yet breaks the rings into pieces: a clear example of why Silhouette and Calinski-Harabasz should not be the only criterion with non-convex shapes.

### External validation

| Comparison | ARI | Homogeneity | Completeness | V-Score | NMI | AMI |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| DBSCAN vs KMeans | 0.6668 | 0.7504 | 0.7504 | 0.7504 | 0.7504 | 0.7499 |
| DBSCAN vs KMeans-RKHS | **1.0** | **1.0** | **1.0** | **1.0** | **1.0** | **1.0** |
| KMeans vs KMeans-RKHS | 0.6668 | 0.7504 | 0.7504 | 0.7504 | 0.7504 | 0.7499 |

> DBSCAN noise points are excluded from the comparisons that involve it.

![External validation between algorithms](img/06_validacion_externa.png)

---

## 💡 Conclusions

- **DBSCAN and KMeans-RKHS recover exactly the same partition** by different routes: local density versus kernel transformation.
- **Standard KMeans fails** with the non-convex shapes because it assumes convex groups of similar density; it divides rings and mixes points from different shapes.
- **Internal indices can mislead**: Silhouette and Calinski-Harabasz favour compact, spherical groups, so KMeans scores higher than DBSCAN despite being visually worse. With arbitrary shapes, visual inspection and external validation are essential.
- **Hyperparameter sensitivity**: if `eps` is too small, DBSCAN fragments the shapes and generates noise; too large, and it merges them. In KMeans-RKHS, a small `gamma` behaves like standard KMeans and a large one fragments the groups.

---

## 🚀 How to run it

The project is designed for **Google Colab** (it downloads the dataset with `gdown`).

```bash
pip install numpy pandas matplotlib scikit-learn gdown
```

1. Open the notebook in Colab: [Practice 6](https://colab.research.google.com/drive/1S5QVEQhMRbLLhGSgFTo8GTAzSvAfYxzJ)
2. Run the cells in order. The dataset (`dataset_p6.csv`) is downloaded automatically.

To run it locally, replace the `!pip` and `!gdown` lines with your own terminal commands and place `dataset_p6.csv` next to the notebook.

---

## 📁 Structure

```
├── Práctica6_fernandoyucsan_chang_cam.ipynb   # Main notebook
├── img/                                       # Result charts used in this README
└── README.md
```

---

## 🛠️ Technologies

`Python` · `NumPy` · `Pandas` · `Matplotlib` · `scikit-learn` (DBSCAN, KMeans, metrics, `rbf_kernel`)

---

## 👤 Author

**Fernando Yucsan Chang Cam** · [GitHub](https://github.com/Yucsan) · [LinkedIn](https://www.linkedin.com/in/yucsan)
