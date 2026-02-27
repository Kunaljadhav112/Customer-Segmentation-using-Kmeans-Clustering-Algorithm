# 🛍️ Customer Segmentation using K-Means Clustering

## 📌 Project Overview

This project applies **K-Means Clustering**, an Unsupervised Machine Learning algorithm, to segment mall customers based on their **Annual Income** and **Spending Score**.

The objective is to identify distinct customer groups that can help businesses:
- Understand customer behavior
- Improve marketing strategies
- Target the right audience
- Increase business revenue

---

## 📊 Dataset Information

The dataset contains **200 customer records** with the following features:

### 🔎 Features:
- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

For clustering, we used:
- **Annual Income (k$)**
- **Spending Score (1-100)**

There are:
- 200 Rows
- 5 Columns
- No Missing Values

---

## ⚙️ Technologies & Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn (KMeans)
- Jupyter Notebook

---

## 🔄 Project Workflow

### 1️⃣ Data Collection & Exploration
- Loaded dataset using Pandas
- Checked dataset shape
- Verified data types
- Checked for missing values

### 2️⃣ Feature Selection
Selected:
- Annual Income
- Spending Score

These two features are used to form customer clusters.

### 3️⃣ Finding Optimal Number of Clusters (Elbow Method)

- Calculated WCSS (Within Cluster Sum of Squares)
- Plotted Elbow Graph
- Determined optimal number of clusters = **5**

### 4️⃣ Model Training

- Applied `KMeans` with:
  - n_clusters = 5
  - init = k-means++
  - random_state = 42
- Assigned cluster labels to each customer

### 5️⃣ Cluster Visualization

- Plotted all 5 clusters with different colors
- Highlighted cluster centroids
- Clearly visualized customer segments

---

## 📈 Model Insights

The algorithm identified 5 customer segments such as:

- High Income – High Spending (Premium Customers)
- High Income – Low Spending
- Low Income – High Spending
- Low Income – Low Spending
- Average Income – Average Spending

These insights can help businesses design targeted marketing campaigns.

---

## 📊 Visualization Output

- Elbow Graph (WCSS vs Number of Clusters)
- 2D Scatter Plot of Customer Segments
- Cluster Centroids Visualization

---

## 📌 Key Learnings

- Understanding Unsupervised Learning
- Applying K-Means Clustering
- Using Elbow Method for optimal cluster selection
- Data Visualization of clusters
- Business interpretation of clusters

---

## 🚀 Future Improvements

- Include Age & Gender for multi-dimensional clustering
- Apply Hierarchical Clustering
- Perform PCA for dimensionality reduction
- Deploy interactive dashboard using Streamlit
- Automate cluster labeling with business logic

---

## 💼 Portfolio Value

This project demonstrates:

- Strong understanding of Unsupervised Learning
- Business-oriented Data Analysis
- Data Visualization skills
- Practical implementation of clustering algorithms
- Ability to convert data into actionable insights

---

⭐ If you found this project useful, feel free to star the repository!
