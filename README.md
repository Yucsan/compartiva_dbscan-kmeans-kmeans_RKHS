# 🔬 Clustering con DBSCAN, KMeans y KMeans-RKHS

[English version](README.en.md)

Comparativa de tres algoritmos de agrupamiento no supervisado sobre un dataset 2D con **cuatro formas geométricas** (estructuras convexas y no convexas), combinando exploración de hiperparámetros, validación interna y validación externa.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Viz-11557c)
![Colab](https://img.shields.io/badge/Google_Colab-Notebook-F9AB00?logo=googlecolab&logoColor=white)

---

## 📌 Descripción

El objetivo es comprobar **qué algoritmo es capaz de recuperar la estructura real** de un conjunto de puntos formado por anillos, círculos y nubes compactas, y analizar hasta qué punto los índices de validación habituales (Silhouette, Calinski-Harabasz) reflejan la calidad visual del resultado.

Algoritmos comparados:

| Algoritmo | Idea clave | Hiperparámetros explorados |
|---|---|---|
| **DBSCAN** | Agrupamiento por densidad local; detecta ruido | `eps` ∈ {0.3, 0.5, 0.8, 1.2, 1.8, 2.5} × `min_samples` ∈ {3, 5, 10} |
| **KMeans** | Particiona minimizando la distancia al centroide (grupos convexos) | `n_clusters = 4` |
| **KMeans-RKHS** | KMeans sobre la matriz kernel RBF (espacio de características) | 16 valores de `gamma` entre 0.001 y 500 |

### El dataset

Puntos 2D con cuatro estructuras: dos nubes compactas (convexas) y dos anillos concéntricos (no convexos). Esta mezcla hace que ningún algoritmo clásico domine por sí solo.

<p align="center">
  <img src="img/01_dataset_original.png" alt="Dataset original sin agrupar" width="480">
</p>

---

## 🧪 Metodología

1. **Análisis inicial**: carga del dataset, estadística descriptiva y visualización sin agrupar.
2. **DBSCAN**: cuadrícula 6×3 de hiperparámetros, mostrando nº de grupos, ruido y los índices internos (calculados solo sobre puntos no ruido).
3. **KMeans**: agrupamiento con 4 clústeres y centroides.
4. **KMeans-RKHS**: cuadrícula 4×4 variando `gamma`, con kernel RBF (`rbf_kernel`) como nueva representación de los datos.
5. **Entrenamiento final** con los hiperparámetros elegidos visualmente y construcción de un DataFrame `agrupamientos`.
6. **Validación externa** entre pares de algoritmos: ARI, Homogeneidad, Exhaustividad, V-Score, NMI y AMI.

---

## 📊 Resultados

### Hiperparámetros óptimos (selección visual)

- **DBSCAN**: `eps = 1.8`, `min_samples = 3` → 4 grupos, 0 puntos de ruido
- **KMeans-RKHS**: `gamma = 0.03` (rango válido aproximado: 0.03 – 0.1)

#### Exploración de hiperparámetros

**DBSCAN** (cuadrícula 6×3: `eps` × `min_samples`)

![Exploración DBSCAN](img/02_dbscan_grid.png)

**KMeans-RKHS** (cuadrícula 4×4: `gamma`)

![Exploración KMeans-RKHS](img/04_kmeans_rkhs_grid.png)

**KMeans** (4 grupos, con centroides)

<p align="center">
  <img src="img/03_kmeans.png" alt="KMeans con 4 grupos" width="480">
</p>

### Comparación final de los tres agrupamientos

![Comparación de agrupamientos finales](img/05_comparacion_final.png)

| Algoritmo | Silhouette | Calinski-Harabasz | ¿Recupera las 4 formas? |
|---|:--:|:--:|:--:|
| DBSCAN | 0.544 | 7411.4 | ✅ |
| KMeans | **0.602** | **10784.4** | ❌ |
| KMeans-RKHS | 0.544 | 7411.4 | ✅ |

> KMeans obtiene los índices internos más altos y, sin embargo, parte los anillos en trozos. Es el mejor ejemplo de por qué Silhouette y Calinski-Harabasz no sirven como único criterio con formas no convexas.

### Validación externa

| Comparación | ARI | Homogeneidad | Exhaustividad | V-Score | NMI | AMI |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| DBSCAN vs KMeans | 0.6668 | 0.7504 | 0.7504 | 0.7504 | 0.7504 | 0.7499 |
| DBSCAN vs KMeans-RKHS | **1.0** | **1.0** | **1.0** | **1.0** | **1.0** | **1.0** |
| KMeans vs KMeans-RKHS | 0.6668 | 0.7504 | 0.7504 | 0.7504 | 0.7504 | 0.7499 |

> Los puntos de ruido de DBSCAN se excluyen en las comparaciones que lo involucran.

![Validación externa entre algoritmos](img/06_validacion_externa.png)

---

## 💡 Conclusiones

- **DBSCAN y KMeans-RKHS recuperan exactamente la misma partición** (coincidencia perfecta), por caminos distintos: densidad local frente a transformación mediante kernel.
- **KMeans estándar falla** en las formas no convexas porque asume grupos convexos y de densidad similar; divide anillos y mezcla puntos de formas distintas.
- **Los índices internos engañan**: Silhouette y Calinski-Harabasz favorecen grupos compactos y esféricos, por lo que KMeans puntúa mejor que DBSCAN pese a ser visualmente peor. Con datos de forma arbitraria, la inspección visual y la validación externa son imprescindibles.
- **Sensibilidad a hiperparámetros**: con `eps` demasiado pequeño DBSCAN fragmenta las formas y genera ruido; demasiado grande, las fusiona. En KMeans-RKHS, un `gamma` pequeño se comporta como KMeans estándar y uno grande fragmenta los grupos.

---

## 🚀 Cómo ejecutarlo

El proyecto está pensado para **Google Colab** (descarga el dataset con `gdown`).

```bash
pip install numpy pandas matplotlib scikit-learn gdown
```

1. Abre el notebook en Colab: [Práctica 6](https://colab.research.google.com/drive/1S5QVEQhMRbLLhGSgFTo8GTAzSvAfYxzJ)
2. Ejecuta las celdas en orden. El dataset (`dataset_p6.csv`) se descarga automáticamente.

Si lo ejecutas en local, sustituye las líneas `!pip` y `!gdown` por tus propios comandos de terminal y coloca `dataset_p6.csv` junto al script.

---

## 📁 Estructura

```
├── Practica6_fernandoyucsan_chang_cam.ipynb   # Notebook principal
├── dataset_p6.csv                             # Dataset 2D (se descarga con gdown)
├── img/                                       # Gráficos de resultados usados en este README
└── README.md
```

---

## 🛠️ Tecnologías

`Python` · `NumPy` · `Pandas` · `Matplotlib` · `scikit-learn` (DBSCAN, KMeans, métricas, `rbf_kernel`)

---

## 👤 Autor

**Fernando Yucsan Chang Cam**
[GitHub](https://github.com/tu-usuario) · [LinkedIn](https://linkedin.com/in/tu-perfil)
