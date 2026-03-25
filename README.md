# Customer Segmentation using K-Means

# Week 3 — SyntecxHub Machine Learning Internship

# 📌 Project Overview

This project focuses on **Customer Segmentation** using **K-Means Clustering**, an unsupervised machine learning algorithm. The goal is to segment customers into distinct groups based on their **Age**, **Annual Income**, and **Spending Score** to help businesses make better marketing decisions.


# 🎯 Objectives

* Clean and preprocess customer dataset
* Apply feature scaling
* Use **Elbow Method** to determine optimal clusters
* Apply **K-Means Clustering**
* Visualize customer segments
* Profile each cluster
* Derive business insights

# 📂 Dataset

Dataset used: **Mall Customers Dataset**

# Features

* CustomerID
* Gender
* Age
* Annual Income (k$)
* Spending Score (1-100)

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

# 📊 Project Workflow

# 1. Data Loading

* Load dataset using pandas
* Check missing values
* Explore dataset structure

# 2. Data Preprocessing

* Select relevant features
* Apply StandardScaler for normalization

# 3. Elbow Method

* Determine optimal number of clusters
* Plot WCSS vs Number of clusters

# 4. K-Means Clustering

* Apply K-Means algorithm
* Assign cluster labels

# 5. Visualization

* Scatter plot of clusters
* Income vs Spending Score

# 6. Cluster Profiling

* Analyze cluster characteristics
* Derive business insights

# 📈 Results
# Elbow Method

Optimal number of clusters identified using elbow method.
# Customer Segments

Customers grouped into 5 clusters:

* High Income — High Spending
* High Income — Low Spending
* Low Income — High Spending
* Low Income — Low Spending
* Average Customers

# 💡 Business Insights

# Cluster 0

* High Income & High Spending
* Target: Premium products

# Cluster 1

* Young customers with medium income
* Target: Promotions & offers

# Cluster 2

* Low income but high spending
* Target: Discount campaigns

# Cluster 3

* Low spending customers
* Target: Engagement campaigns

# Cluster 4

* High income but low spending
* Target: Upselling strategies

# 📸 Visualizations

* Elbow Method Graph
* Customer Segmentation Scatter Plot
* Cluster Profiling Table

# ▶️ How to Run

# Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

# Run Project

```bash
python customer_segmentation.py
```
# 📁 Project Structure

```
Customer-Segmentation
│
├── Mall_Customers.csv
├── customer_segmentation.py
├── README.md
└── output.csv
```

🚀 Learning Outcomes

* Unsupervised Learning
* K-Means Clustering
* Feature Scaling
* Data Visualization
* Business Insights from Data


 🤝 Connect With Me

Feel free to connect and share feedback!

#MachineLearning #DataScience #CustomerSegmentation #KMeans #Python #SyntecxHub #Internship #DataAnalytics
