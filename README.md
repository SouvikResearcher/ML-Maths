# ML Math Lab

Interactive, step-by-step simulators for the math behind three core machine learning topics: **backpropagation**, **principal component analysis (PCA)** and **clustering evaluation**.

Each simulator starts from a worked example. You can change any value, and every step is recalculated with the numbers substituted into the formulas. A diagram, matrix or plot next to each step highlights the part being computed. It is meant for students who want to check their hand calculations or see how an algorithm works one step at a time.

**Live demo:** `https://<your-username>.github.io/<repo-name>/`

---

## Contents

- [Simulators](#simulators)
  - [Backpropagation](#1-backpropagation)
  - [Principal component analysis](#2-principal-component-analysis-pca)
  - [Clustering measures](#3-clustering-measures)
- [Features](#features)
- [How to use](#how-to-use)
- [Run locally](#run-locally)
- [Deploy on GitHub Pages](#deploy-on-github-pages)
- [Direct links](#direct-links)
- [Formulas covered](#formulas-covered)
- [Limits and notes](#limits-and-notes)
- [Tech](#tech)

---

## Simulators

### 1. Backpropagation

Runs one full forward pass and one backward pass through a sigmoid neural network of any shape.

- **Configurable network:** 1–8 inputs, 0–4 hidden layers of 1–8 units each, and 1–8 outputs.
- **Editable values:** inputs, targets, every weight, the layer biases and the learning rate η.
- **Steps shown:**
  1. Weighted sum and sigmoid activation at every unit
  2. Error per output and total error, E = ½(target − output)²
  3. Error signal δ at each output unit
  4. Error passed back to hidden units, summed over every outgoing path
  5. Gradient and new value for every weight (chain rule)
  6. New total error after the update
- **Network diagram:** connections being computed flow blue on the forward pass and coral on the backward pass. New weights appear next to the old ones.
- **Next cycle:** runs another cycle starting from the updated weights.
- **Training:** runs N cycles and plots the error curve.
- **Option:** update the biases as well (off by default, as in the worked example).

**Default example:** the 2-2-2 network with i = (0.1, 0.5), targets (0.05, 0.95) and η = 0.6.

### 2. Principal component analysis (PCA)

Follows PCA from the raw data matrix to the projected principal components.

- **Data size:** 2–12 samples and 2–6 features. You can keep any number of components k.
- **Steps shown:**
  1. Mean and sample standard deviation of each feature
  2. Standardization to z-scores (can be switched to centring only)
  3. Covariance matrix, one entry at a time
  4. Characteristic equation det(C − λI) = 0. When the diagonal is all 1s it uses the substitution a = 1 − λ, and shows the full cofactor expansion for 3 × 3 matrices.
  5. Eigenvalues, sorted from largest to smallest
  6. Eigenvectors: solve (C − λI)v = 0 with one component fixed at 1, normalize, then check that C·E = λ·E
  7. Feature vector matrix W
  8. Explained variance ratio
  9. Projection Y = Z·W
- **Visuals:** highlighted tables, a covariance heatmap, eigenvalue and explained-variance bars, and a scatter plot of the samples on PC1 and PC2.

**Default example:** 4 samples × 3 features, X = [[1,5,3],[4,2,6],[1,4,3],[4,4,1]].

### 3. Clustering measures

Four methods, chosen from the tabs at the top of the page:

| Method | What it computes |
|---|---|
| **WCSS** | Centroid of each cluster, squared distance from each point to its centroid, WCSS per cluster and in total |
| **Silhouette score** | Distance table, then a(i), b(i) and s(i) for every point, then the average silhouette score with a short interpretation |
| **Similarity matrix** | sim = 1 / (1 + d) for every pair, the most similar pair, and the full matrix. Distances can be typed in or calculated from coordinates. |
| **Distance measures** | Euclidean distance, Manhattan distance and cosine similarity (with the angle θ and the cosine distance) between any two points |

- **Data:** 2–12 points (8 for the similarity matrix), 1–4 features and 1–5 clusters. Point and feature names can be edited.
- **Distance:** Euclidean or Manhattan for the silhouette score and the similarity matrix.
- **Scatter plot:** points are coloured by cluster. It draws centroids, lines from points to their centroid, the intra-cluster and inter-cluster distances used for silhouette, the Manhattan path, and cosine vectors drawn from the origin.

**Default examples:**

- WCSS: A–F in two clusters (WCSS = 2.668)
- Silhouette: study hours vs quiz score for S1–S6 (score = 0.841)
- Similarity: d(A,B) = 2, d(A,C) = 4, d(B,C) = 1

---

## Features

- **Step by step:** each step comes with an explanation, the general formula and the formula with your numbers filled in, rendered with KaTeX.
- **Fully dynamic:** change any value and every step recalculates immediately.
- **Hand-calculation mode:** each intermediate result is rounded to the chosen number of decimals before it is used again, as you would on paper, so the answers match handwritten work. Turn it off for full precision.
- **Step navigation:** Previous / Next / Play / Restart buttons, the ← → keys, clickable phase chips and a clickable progress bar.
- **Day and night mode:** the choice is saved in the browser.
- **Responsive:** works on desktop, tablet and phone.
- **One file:** no build step and no backend.

---

## How to use

1. Choose a simulator from the sidebar (on phones, the menu at the top).
2. Step through the worked example with **Next** or the arrow keys.
3. Change values in the toolbar or in the data section further down the page. The steps update straight away.
4. Click a phase chip to jump to that part of the calculation.
5. Use **Load the … example** to go back to the default values.

---

## Run locally

No installation is needed. Download `index.html` and open it in a modern browser (Chrome, Edge, Firefox or Safari).

An internet connection is required the first time the page loads, because KaTeX and the fonts come from a CDN.

---

## Deploy on GitHub Pages

1. Create a new **public** repository on GitHub.
2. Upload `index.html` (and this `README.md`) to the root of the repository.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then click **Save**.
5. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

To update the site, upload a new `index.html` with the same name and commit. The site redeploys automatically.

---

## Direct links

Every simulator has its own URL hash, so you can share a link straight to one page:

| Page | Link |
|---|---|
| Backpropagation | `…/#backprop` |
| PCA | `…/#pca` |
| WCSS | `…/#wcss` |
| Silhouette score | `…/#silhouette` |
| Similarity matrix | `…/#similarity` |
| Distance measures | `…/#distance` |

---

## Formulas covered

**Backpropagation**

```
sum_j     = Σ w·x + b
out_j     = σ(sum_j) = 1 / (1 + e^(−sum_j))
E_total   = Σ ½ (target − out)²
δ_o       = (out_o − target) · out_o (1 − out_o)
δ_h       = (Σ_k δ_k · w_hk) · out_h (1 − out_h)
∂E/∂w     = δ · input
w_new     = w − η · ∂E/∂w
```

**PCA**

```
x̄ = Σx / n            s = √( Σ(x − x̄)² / (n − 1) )
z = (x − x̄) / s       C = Zᵀ Z / (n − 1)
det(C − λI) = 0        (C − λI) v = 0,  E = v / ‖v‖
EVR_i = λ_i / Σλ       Y = Z · W,  W = [E1 … Ek]
```

**Clustering**

```
μ_k      = mean of the points in cluster k
WCSS     = Σ_k Σ_{x∈C_k} ‖x − μ_k‖²
a(i)     = mean distance from i to the other points in its own cluster
b(i)     = min over other clusters C of the mean distance from i to C
s(i)     = (b − a) / max(a, b)          overall score = mean of s(i)
sim      = 1 / (1 + d)
Euclidean = √Σ(a − b)²    Manhattan = Σ|a − b|    cos θ = A·B / (‖A‖‖B‖)
```

---

## Limits and notes

| Simulator | Limits |
|---|---|
| Backpropagation | up to 8 units per layer and 4 hidden layers; sigmoid activation; one shared bias per layer |
| PCA | 2–12 samples, 2–6 features |
| Clustering | up to 12 points (8 for the similarity matrix), 4 features and 5 clusters; the plot uses the first two features |

- **Weight numbering in backpropagation** follows the sample problem, so w1–w8 match the textbook example.
- **Eigenvector signs** are arbitrary. The component fixed at 1 is kept positive, as in the hand-worked example.
- **Hand-calculation mode** can make the last digit differ slightly from a full-precision result. This is expected.
- **Silhouette with a single-point cluster:** s(i) is set to 0 by convention.

---

## Tech

- Plain HTML, CSS and JavaScript in one file, with no framework and no build tools
- [KaTeX](https://katex.org/) for rendering the math
- Hand-written SVG for the network diagram, scatter plots and charts
- Jacobi eigenvalue algorithm and the Faddeev–LeVerrier characteristic polynomial for PCA
- Google Fonts: Manrope and Public Sans

---

## Author

**Souvik Sen**

If you find a bug or have an idea for another algorithm, feel free to open an issue.
