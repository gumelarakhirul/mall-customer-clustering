# Mall Customer Segmentation

Customer segmentation notebooks comparing clustering methods with elbow and silhouette analysis.

## Start here

[Open `Clustering_Individu.ipynb`](Clustering_Individu.ipynb)

Start with [Mall_Customers.csv](Mall_Customers.csv). Compare the cluster count suggested by the elbow plot with the silhouette scores, then check the [second notebook](Clustering_Percobaan.ipynb).

## Run locally

Use a fresh Python environment. Run these commands in a terminal, then select the same Python environment as the notebook kernel.

```sh
git clone https://github.com/gumelarakhirul/mall-customer-clustering.git
cd mall-customer-clustering
python -m pip install jupyterlab numpy pandas matplotlib scikit-learn scipy
python -m jupyterlab Clustering_Individu.ipynb
```

Both notebooks read `Mall_Customers.csv` from the working directory. The file has 200 customers. Its original column name is `Genre`. Keep the header intact when replacing the file. Open `Clustering_Percobaan.ipynb` in the same JupyterLab session to compare methods.

<details>
<summary>Original project documentation</summary>

# Mall Customer Clustering

## 📖 Deskripsi

Project ini merupakan implementasi algoritma **Machine Learning Clustering** untuk melakukan segmentasi pelanggan pada dataset **Mall Customers**.

Pada project ini dilakukan proses clustering menggunakan beberapa algoritma, yaitu:

- K-Means Clustering
- Hierarchical Clustering
- DBSCAN

Selain itu dilakukan juga proses evaluasi model menggunakan **Silhouette Score** dan **Davies-Bouldin Index** untuk membandingkan performa setiap algoritma.

---

## 🎯 Tujuan Project

- Memahami konsep Clustering (Unsupervised Learning)
- Melakukan segmentasi pelanggan berdasarkan karakteristiknya
- Menentukan jumlah cluster terbaik menggunakan Elbow Method dan Silhouette Score
- Membandingkan performa beberapa algoritma clustering
- Menginterpretasikan hasil segmentasi pelanggan

---

## 📂 Dataset

Dataset yang digunakan:

**Mall_Customers.csv**

Dataset berisi informasi pelanggan, yaitu:

- CustomerID
- Genre
- Age
- Annual Income (k$)
- Spending Score (1–100)

---

## ⚙️ Algoritma yang Digunakan

- K-Means Clustering
- Hierarchical Clustering
- DBSCAN
- Principal Component Analysis (PCA)

---

## 📊 Tahapan Project

1. Data Understanding
2. Feature Selection
3. Exploratory Data Analysis (EDA)
4. Data Scaling
5. Elbow Method
6. Silhouette Score
7. K-Means Clustering
8. Cluster Profiling
9. Hierarchical Clustering
10. DBSCAN
11. Evaluasi Model

---

## 📈 Hasil Evaluasi

| Model | Silhouette Score | Davies-Bouldin Index |
|--------|-----------------:|---------------------:|
| K-Means | **0.554657** | **0.572236** |
| Hierarchical | 0.553809 | 0.577862 |
| DBSCAN | 0.350446 | 0.828510 |

### Kesimpulan

Berdasarkan hasil evaluasi:

- K-Means memiliki **Silhouette Score** tertinggi.
- K-Means memiliki **Davies-Bouldin Index** terendah.
- K-Means menghasilkan segmentasi pelanggan yang paling baik untuk dataset Mall Customers.

---

## 🛠️ Library

- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy

---

## 🚀 Cara Menjalankan Project

1. Clone repository

```bash
git clone https://github.com/gumelarakhirul/mall-customer-clustering.git
```

2. Masuk ke folder project

```bash
cd mall-customer-clustering
```

3. Install dependency

```bash
python -m pip install numpy pandas matplotlib scikit-learn scipy
```

4. Jalankan notebook

```text
Clustering_Individu.ipynb
```

---

## 📌 Hasil Project

Project menghasilkan segmentasi pelanggan menjadi **5 cluster utama** menggunakan algoritma **K-Means**, kemudian dibandingkan dengan **Hierarchical Clustering** dan **DBSCAN** menggunakan metrik evaluasi clustering.

---

## 👨‍💻 Author

Gumelar Akhirul Ramadhan

</details>
