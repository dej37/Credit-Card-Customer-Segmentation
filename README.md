# Credit-Card-Customer-Segmentation
# 💳 Credit Card Customer Segmentation using K-Means Clustering

Unsupervised machine learning project that discovers hidden customer profiles from real credit card behavioral data — no labels, no predefined categories.

---

## 📊 Dataset

- *Source:* [Kaggle — Credit Card Dataset](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata)
- *Size:* 8,950 customers × 17 behavioral features
- *Features include:* Balance, Purchases, Cash Advance, Credit Limit, Payment History...

---

## 🔧 Pipeline

| Step | What was done |
|---|---|
| Data Cleaning | Median imputation for missing values in CREDIT_LIMIT and MINIMUM_PAYMENTS |
| Feature Scaling | StandardScaler — normalizes to mean=0, std=1 (critical for distance-based algorithms) |
| Elbow Method | Plotted inertia for K=1 to 14 to find optimal number of clusters |
| K-Means | Trained with K=4, iteratively minimizing within-cluster sum of squares |
| PCA Visualization | Compressed 17 dimensions to 2D to visualize cluster separation |
| Validation | Silhouette Score = 0.1665 (meaningful for real financial data) |

---

## 👥 The 4 Customer Profiles

| Cluster | Nickname | Size | Profile |
|---|---|---|---|
| 🔴 0 | The Borrower | 977 | High balance, massive cash advances, barely shops. Uses card like an ATM. |
| 🔵 1 | The Ghost | 1,487 | Almost zero activity. Opened the card and disappeared. |
| 🟢 2 | The Shopper | 3,118 | Highest purchases, frequent installments, responsible usage. Best customer. |
| 🟠 3 | The Sleeper | 3,368 | Moderate balance, passive usage, revolves debt month to month. |

---

## 📈 Results



![PCA Cluster Visualization](pca_clusters.png)



---

## 🛠️ Built With

- Python
- Pandas & NumPy
- Scikit-learn
- Matplotlib

---

## 🚀 How to Run

git clone https://github.com/yourusername/credit-card-customer-segmentation
cd credit-card-customer-segmentation
pip install pandas numpy scikit-learn matplotlib
jupyter notebook Credit_Card_Customer_Segmentation.ipynb
