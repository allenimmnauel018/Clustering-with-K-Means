# 🛍️ Customer Segmentation using K-Means Clustering

This project demonstrates **customer segmentation** on the `Mall_Customers.csv` dataset using **K-Means clustering**. The goal is to identify distinct customer groups based on **Annual Income** and **Spending Score**.

---

## 📌 Workflow

### 1. Load Dataset

* Import the dataset using **Pandas**.
* Select the features **Annual Income** and **Spending Score**.

### 2. Preprocessing

* Standardize the features using **StandardScaler** to normalize income and spending.

### 3. PCA for Visualization (Optional)

* Apply **Principal Component Analysis (PCA)** to project data into 2D space for visualization.

### 4. Apply K-Means Clustering

* Initialize **KMeans** with `n_clusters=5` and assign cluster labels.
* Append cluster labels to the dataframe.

### 5. Visualize Clusters

* Use PCA projection and scatter plots to visualize customer segments.
* Plot clusters in scaled feature space with **centroids marked**.

### 6. Elbow Method

* Plot **inertia vs. K** (2–10) to determine the optimal number of clusters.

### 7. Evaluation

* Compute **Silhouette Score** for different K values.
* Compare scores to validate clustering quality.

### 8. Cluster Profiling

* Generate summary statistics (mean Annual Income & Spending Score) per cluster.
* Identify business insights for each segment.

---

## 📊 Insights

* **Silhouette Score \~0.55** indicates reasonably well-separated clusters.
* Typical customer groups found:

  * **Luxury Spenders 💎** – High Income, High Spending
  * **Savers 🏦** – High Income, Low Spending
  * **Impulsive Buyers 🎉** – Low Income, High Spending
  * **Budget Customers 💸** – Low Income, Low Spending
  * **Average Shoppers 👨‍👩‍👧** – Middle Income, Moderate Spending

---

## 🚀 How to Run

1. Clone the repository and place `Mall_Customers.csv` in the project folder.
2. Install required libraries:

   ```bash
   pip install pandas matplotlib scikit-learn
   ```
3. Run the Python script or Jupyter notebook.

---

## 📂 Files

* **Mall\_Customers.csv** → Dataset
* **customer\_segmentation.py / notebook** → Code implementation
* **README.md** → Documentation

---

## ✅ Conclusion

This project successfully applies **K-Means clustering** to group mall customers into meaningful segments, enabling **targeted marketing strategies** and **personalized customer engagement**.
