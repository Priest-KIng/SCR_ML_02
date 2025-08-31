# Customer Segmentation Analysis

## Project Overview
This project implements customer segmentation using K-means clustering to identify distinct customer groups based on their annual income and spending patterns. The analysis helps businesses understand different customer segments and tailor marketing strategies accordingly.

## Dataset
The analysis uses the Mall_Customers.csv dataset, which contains information about mall customers:

| Column | Description |
|--------|-------------|
| CustomerID | Unique identifier for each customer |
| Gender | Gender of the customer (Male/Female) |
| Age | Age of the customer |
| Annual Income (k$) | Annual income of the customer in thousands of dollars |
| Spending Score (1-100) | Score assigned by the mall based on customer spending behavior |

Here's a preview of the dataset:

| CustomerID | Gender | Age | Annual Income (k$) | Spending Score (1-100) |
|------------|--------|-----|--------------------|-----------------------|
| 1          | Male   | 19  | 15                 | 39                    |
| 2          | Male   | 21  | 15                 | 81                    |
| 3          | Female | 20  | 16                 | 6                     |
| 4          | Female | 23  | 16                 | 77                    |
| 5          | Female | 31  | 17                 | 40                    |

## Implementation Steps

### 1. Data Loading and Exploration
- Imported necessary libraries including pandas, numpy, matplotlib, seaborn, and scikit-learn
- Loaded the dataset and performed initial exploration
- Verified data types and checked for missing values

### 2. Feature Selection and Preprocessing
- Selected "Annual Income (k$)" and "Spending Score (1-100)" as the features for clustering
- Applied StandardScaler to normalize the features

### 3. Determining Optimal Number of Clusters
Two methods were used to determine the optimal number of clusters:

**Elbow Method**
The Elbow Method plots the inertia (sum of squared distances from each point to its assigned center) against the number of clusters. The "elbow" point indicates where adding more clusters doesn't significantly reduce inertia.

![Elbow Method Plot](images/elbow_method.png)

**Silhouette Score Analysis**
The Silhouette Score measures how similar an object is to its own cluster compared to other clusters. Higher values indicate better-defined clusters.

```
Silhouette Score for k=2: 0.397
Silhouette Score for k=3: 0.467
Silhouette Score for k=4: 0.494
Silhouette Score for k=5: 0.555
Silhouette Score for k=6: 0.514
```

Based on the highest silhouette score, 5 clusters were chosen as optimal.

### 4. K-means Clustering
- Applied K-means clustering with 5 clusters (k=5)
- Assigned cluster labels to each customer in the dataset

### 5. Visualization and Analysis
The clustering results were visualized using a scatter plot:

![Customer Segments](images/customer_segments.png)

The scatter plot shows five distinct customer segments:
- **Cluster 0 (Red):** Medium income, medium spending
- **Cluster 1 (Blue):** High income, high spending
- **Cluster 2 (Green):** Low income, high spending
- **Cluster 3 (Purple):** High income, low spending
- **Cluster 4 (Orange):** Low income, low spending

### 6. Cluster Profiling
Mean values for each cluster:

| Cluster | Average Age | Annual Income (k$) | Spending Score (1-100) |
|---------|-------------|--------------------|-----------------------|
| 0       | 42.7        | 55.3               | 49.5                  |
| 1       | 32.7        | 86.5               | 82.1                  |
| 2       | 25.3        | 25.7               | 79.4                  |
| 3       | 41.1        | 88.2               | 17.1                  |
| 4       | 45.2        | 26.3               | 20.9                  |

## Business Insights

1. **Cluster 1 (Target): High Income, High Spending**
   - Young professionals (avg. age 32.7) with high income and high spending
   - Premium products, exclusive offers, loyalty programs
   - High potential for upselling and premium services

2. **Cluster 2 (Potential): Low Income, High Spending**
   - Youngest group (avg. age 25.3) spending beyond their income level
   - Credit offers, installment plans, value-based promotions
   - Risk of unsustainable spending patterns

3. **Cluster 3 (Opportunity): High Income, Low Spending**
   - Older professionals (avg. age 41.1) with high income but reluctant to spend
   - Special incentives, product education, exclusive experiences
   - Potential to convert to high spenders

4. **Cluster 0 (Standard): Medium Income, Medium Spending**
   - Average in both income and spending
   - Standard promotions, mid-tier products
   - Balance between value and quality messaging

5. **Cluster 4 (Budget): Low Income, Low Spending**
   - Oldest group (avg. age 45.2) with lowest income and spending
   - Budget options, essential products, discount promotions
   - Focus on necessity and value messaging

## Requirements
- Python 3
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
