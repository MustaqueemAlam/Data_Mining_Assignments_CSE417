# Data Mining Assignments (IUB)— CSC417 / SEN551 / CSC551 / CEN417

**Student:** Mustaqueem Alam  
**Course:** Data Mining
**Semester:** Autumn 2026

This repository contains three Jupyter/Colab notebooks completed for the Data Mining course, along with the datasets used in each. Each assignment builds on the last — moving from basic NumPy/visualization work, to linear-algebra-based data analysis, to full clustering and association-rule-mining pipelines.

## Repository Structure

```
.
├── Assignment_01/
│   └── Dataset/
│       └── Date_Fruit_Datasets.xlsx
├── Assignment_02/
│   └── Dataset/
│       ├── framingham.csv
│       └── seeds_dataset.txt
├── Assignment_03/
│   └── Dataset/
│       ├── Date_Fruit_Datasets.xlsx
│       ├── mnist (train images/labels)
│       ├── news_categorization/ (train.tsv, dev.tsv, test.tsv)
│       └── restaurant_sales (six-month sales data)
└── README.md
```


---

## Assignment 1 — Python / NumPy Basics & Data Visualization
**File:** `2621752_CSE417_Assignment_1.ipynb`
**Dataset:** Date Fruit Dataset (`Date_Fruit_Datasets.xlsx`) — 898 images across 7 date-fruit varieties (Barhee, Deglet Nour, Sukkary, Rotab Mozafati, Ruthana, Safawi, Sagai), each with 34 extracted morphological, shape, and colour features.

**What we did:**
- Loaded the dataset from Google Drive into a pandas DataFrame, renamed columns to descriptive names, and examined class counts/distribution.
- Reduced the data to its first 3 real-valued dimensions (Area, Perimeter, Major Axis Length) + Class, converted to NumPy arrays, and label-encoded the class column.
- Built interactive 2D and 3D scatter plots (Plotly) with a distinct marker shape/colour per class, and overlaid each class's mean point on both plots.
- Computed per-dimension statistics: histograms (with mean lines), and standard deviation via a fully vectorized mean/covariance computation (no loops).
- Produced box plots for all data and per-class, a 3×3 scatter-plot matrix, a circle-segment visualization, and parallel-coordinate plots (static + interactive) across the first 7 dimensions.

**Core skills:** pandas I/O, NumPy vectorization, Matplotlib/Plotly visualization, descriptive statistics, multivariate data exploration.

---

## Assignment 2 — Linear Algebra for Data Analysis (Centering, Projection, Covariance)
**File:** `2621752_CSE417_Assignment_2.ipynb`
**Datasets:**
- **Part A:** Framingham Heart Study dataset (`framingham.csv`) — predicting 10-year coronary heart disease risk (`TenYearCHD`).
- **Part B:** Wheat Seeds dataset (`seeds_dataset.txt`) — 7 numeric attributes per seed sample.
- **Part C:** Analytical/theory problem (no dataset).

**What we did:**
- **Part A (2D & 3D):** Plotted `sysBP` vs `diaBP` (2D) and `sysBP`, `diaBP`, `BMI` (3D) with distinct marker shapes per class and class-mean overlays; computed the centered data matrix $\bar D = D - \mathbf{1}\hat\mu^T$; projected points onto a chosen line (2D) and onto a plane spanned by two vectors (3D) using the projection-matrix formula $P = A(A^TA)^{-1}A^T$.
- **Part B:** Computed the multivariate mean vector, the sample covariance matrix (via inner products of centered attribute columns), and the correlation between two attributes as the cosine of the angle between their centered vectors.
- **Part C:** Solved an analytical/derivation question about the centered data matrix.

**Core skills:** vectorized mean/covariance/correlation formulas, geometric interpretation of centering, orthogonal projection onto lines and subspaces, 2D/3D visualization of linear-algebra concepts.

---

## Assignment 3 — Clustering & Association Rule Mining
**File:** `2621752_CSE417_Assignment_3.ipynb`
**Datasets:** Date Fruit Dataset, MNIST handwritten digits, Prothom Alo Bangla news categorization dataset (`train.tsv`/`dev.tsv`/`test.tsv`), and a six-month restaurant sales dataset.

This is the most extensive notebook, combining four sub-projects around a custom-built K-Means implementation and Apriori-based market basket analysis.

- **Shared core:** K-Means implemented from scratch in NumPy (`initialize_centroids_simple`, `get_euclidean_distance`, `kmeans`), minimizing the objective $J=\frac1N\sum_i \min_j \|x_i-z_j\|^2$ until convergence, plus standard clustering validation metrics.
- **3A — Date Fruit Clustering:** Ran custom K-Means on 3 features (Area, Perimeter, Major Axis Length) with K = number of true classes; visualized clusters vs. ground-truth labels and centroids in an interactive 3D Plotly plot; tracked objective-function convergence.
- **3B — MNIST Clustering:** Loaded 60,000 MNIST digit images into a (784 × 60,000) matrix, ran K-Means with K = 10 (unsupervised, no labels used), and visually validated clusters by examining learned centroids as digit images.
- **3C — Bangla Text Clustering:** Sampled a balanced 1,200-article subset (200 per category) from the Prothom Alo news dataset; built a Bangla NLP preprocessing pipeline (tokenization, rule-based stemming, Unicode normalization, stopword removal, Zipf's-Law-based frequency filtering); clustered the resulting document vectors and evaluated against the 6 true news categories.
- **3D — Association Rule Mining:** Parsed a restaurant's six-month sales data (dish quantities + unit prices), computed order totals and baseline sales, converted purchases into a binary transaction matrix, and applied Apriori-based association rule mining to analyze promotional/marketing lift on sales.
- **Exports:** Final cluster assignments, metrics, and figures (objective convergence, MNIST centroids, Zipf's Law curve, promotional lift impact) were exported as CSVs/images for reporting.

**Core skills:** unsupervised learning (K-Means from scratch), clustering validation, NLP preprocessing for a low-resource language (Bangla), association rule mining (Apriori), end-to-end multi-dataset pipeline design.

---

## How to Run

1. Open the desired notebook in Google Colab (each notebook mounts Google Drive to access its dataset(s)).
2. Update the dataset path(s) at the top of the notebook to point to wherever you've placed the `Dataset/` folder (locally or in Drive).
3. Run all cells top to bottom — each notebook is self-contained with its own setup/imports cell.

## Dependencies
`pandas`, `numpy`, `matplotlib`, `plotly` (Assignments 1–2); additionally `scikit-learn`/clustering utilities, Bangla NLP tooling, and an Apriori/association-rule library such as `mlxtend` (Assignment 3). Install via `pip install -r requirements.txt` if a requirements file is provided, or install packages as prompted in each notebook's setup cell.
