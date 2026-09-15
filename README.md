                                🎯🛍️ Customer Segmentation for Targeted Marketing 🛍️🎯

An unsupervised machine learning project that segments customers by behavior so marketing can target each group differently, instead of treating every customer the same.

📌 Project Overview

This project analyzes customer behavioral data using Python and Scikit-Learn to uncover distinct spending segments through K-Means clustering.

The project contains **8,950 customer records across 17 behavioral features**, including balance, purchases, cash advances, and credit limit.

The analysis focuses on preprocessing, choosing the right number of clusters rigorously (not arbitrarily), fixing a reproducibility issue, and making the resulting segments interpretable through dimensionality reduction.

🎯 Project Objectives

- Preprocess and standardize behavioral features for clustering
- Determine the optimal number of customer segments using validated methods
- Fix a reproducibility bug so results are stable across runs
- Apply dimensionality reduction to visualize and interpret segments
- Profile each segment's spending behavior for marketing use

🛠️ Technologies Used

🐍 Python
- Data preprocessing and clustering

📊 Pandas & NumPy
- Data cleaning and feature standardization

🤖 Scikit-Learn
- K-Means clustering, StandardScaler

📉 PCA
- Dimensionality reduction for visualization

📈 Matplotlib & Seaborn
- Cluster visualization

📓 Jupyter Notebook
- Exploratory analysis and model development

📁 Dataset

- 📊 8,950 customer records
- 🧩 17 behavioral features
- 🔑 Key fields: Balance, Purchases, Cash Advances, Credit Limit

⚙️ Preprocessing

- Imputed missing values across all 17 behavioral features
- Standardized features so no single feature dominated distance calculations in clustering

🔢 Choosing the Right Number of Clusters

- Evaluated cluster counts from k=2 through k=10
- Used the **Elbow Method** to identify a candidate cluster count
- Validated the choice using **silhouette score**
- Selected **k=6** as the optimal number of segments

🐛 Reproducibility Fix

Fixed a `random_state=42` seeding issue so cluster assignments are now identical and stable across repeated runs — a real, easy-to-overlook bug in unsupervised workflows.

📉 Dimensionality Reduction

Applied **PCA with 2 components** to reduce the 17 features down to a visualizable 2D space, making cluster separation interpretable at a glance.

💡 Key Business Insights

- Customers split into 6 behaviorally distinct segments, ranging from 24 to 5,765 members
- Each segment has a distinct spending profile (balance, purchase frequency, cash advance usage)
- Reproducible segment assignments mean marketing can rely on consistent targeting across campaigns, not shifting results each time the model reruns

⭐ Project Highlights

📊 Customers Analyzed: 8,950

🧩 Behavioral Features: 17

🔢 Segments Identified: 6

📏 Segment Size Range: 24 – 5,765 members

📉 Visualization: 2-component PCA

✅ Reproducibility: Fixed via random_state=42
