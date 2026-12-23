# Customer Segmentation Using K-Means Clustering

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Unsupervised-orange)
![Algorithm](https://img.shields.io/badge/Algorithm-K--Means-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

## Project Overview

This project uses unsupervised machine learning to group mall customers by annual income and spending behaviour. The segments help a business find high-value customers and plan targeted marketing.

## Dashboard

A one-page summary of the customer base and the five segments, built with Matplotlib and Seaborn.

![Customer Segmentation Dashboard](outputs/dashboard.png)

## Objectives

- Analyze customer demographics and spending patterns
- Clean and explore the data
- Apply K-Means and choose the number of clusters
- Evaluate with the Silhouette Score
- Turn segments into business actions

## Dataset

**Mall Customer Segmentation Dataset** from [Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python): 200 records, 5 columns, no missing values or duplicates.

| Column | Description |
|---|---|
| CustomerID | Unique customer identification |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual customer income |
| Spending Score (1-100) | Customer spending behaviour |

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn, Jupyter Notebook, Google Colab

## Methodology

Load and inspect → check missing values and duplicates → EDA → select features → scale with StandardScaler → Elbow Method → train K-Means → Silhouette Score → visualize and interpret.

## Exploratory Data Analysis

### Gender Distribution

There are 112 female (56%) and 88 male (44%) customers.

![Gender Distribution](outputs/gender_distribution.png)

### Age Distribution

Ages range from 18 to 70, with an average of 38.9 and a median of 36.

![Age Distribution](outputs/age_distribution.png)

### Annual Income Distribution

Income ranges from 15k to 137k dollars. Half of the customers earn between 41.5k and 78k.

![Annual Income Distribution](outputs/annual_income_distribution.png)

### Spending Score Distribution

Scores range from 1 to 99 and average 50.2, with many customers near the middle.

![Spending Score Distribution](outputs/spending_score_distribution.png)

### Correlation Heatmap

Age has a mild negative correlation with spending score (-0.33). Income and spending score show almost no linear correlation (0.01), yet the scatter plot shows clear groups. CustomerID is only an identifier, so ignore its correlations.

![Correlation Heatmap](outputs/correlation_heatmap.png)

## K-Means Clustering

Features used: **Annual Income (k$)** and **Spending Score (1-100)**, both scaled with StandardScaler.

### Elbow Method

The fall in WCSS slows after k = 5. The Silhouette Score is also highest at k = 5 among k = 2 to 10, so five clusters are used.

![Elbow Method](outputs/elbow_method.png)

### Customer Segments

Five groups are visible. The red X marks show the cluster centres.

![Customer Segments](outputs/customer_segments.png)

## Cluster Analysis

| Cluster | Avg Age | Avg Income (k$) | Avg Spending Score | Customers | Segment | Suggested action |
|---|---:|---:|---:|---:|---|---|
| 0 | 42.72 | 55.30 | 49.52 | 81 | Average | Loyalty offers |
| 1 | 32.69 | 86.54 | 82.13 | 39 | High income, high spending | Premium rewards |
| 2 | 25.27 | 25.73 | 79.36 | 22 | Low income, high spending | Value deals |
| 3 | 41.11 | 88.20 | 17.11 | 35 | High income, low spending | Personalised campaigns |
| 4 | 45.22 | 26.30 | 20.91 | 23 | Low income, low spending | Budget discounts |

## Model Evaluation

**Silhouette Score: 0.5547** with 5 clusters. The score runs from -1 to +1, and higher means better-separated clusters.

## Business Insights

- Cluster 1 (39 customers) is the most valuable group to retain.
- Cluster 3 (35 customers) earns the most but spends the least, so it has room to grow.
- Cluster 2 is the youngest group and spends heavily despite lower income.
- Cluster 0 is the largest group (40%) and suits broad promotions.

## Repository Structure

```text
customer-segmentation-kmeans/
├── Mall_Customers.csv
├── customer_segmentation.ipynb
├── Customer_Segmentation_Results.csv
├── outputs/
└── README.md
```

## How to Run

```bash
git clone https://github.com/sagaryadav9869-hash/customer-segmentation-kmeans.git
cd customer-segmentation-kmeans
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open `customer_segmentation.ipynb` and run all cells.

## Conclusion

K-Means found five understandable customer segments that can support targeting and marketing decisions.

## Author

**Sagar Yadav**

GitHub: [sagaryadav9869-hash](https://github.com/sagaryadav9869-hash)

LinkedIn: [Connect with me](YOUR-LINKEDIN-URL)

⭐ If you find this project useful, consider giving the repository a star!
