# Customer Segmentation Analysis

**Author:** Jessica A. Abreu  
**Affiliation:** Cambridge University, Career Accelerator – Data Science  

---

## Project Overview

This project applies **customer segmentation techniques** to an e-commerce dataset in order to identify distinct customer groups based on purchasing behavior and demographic attributes. The resulting segments enable more targeted marketing strategies, improved customer retention, and increased profitability.

Key skills demonstrated include feature engineering, unsupervised learning, and data visualization.

---

## Problem Statement

Understanding customer behavior is critical for designing effective marketing strategies. This project aims to:

- Identify meaningful customer segments  
- Analyze differences in purchasing frequency, recency, and spending behavior  
- Support data-driven decision-making through customer-focused strategies  

---

## Data Overview

- Transactional data from an e-commerce organization  
- Aggregated at the customer level after feature engineering  
- Includes purchase behavior, monetary value, and customer age  

---

## Feature Engineering

The following features were created to capture customer behavior:

- **Frequency:** Number of purchases per customer  
- **Recency:** Time since last purchase  
- **Customer Lifetime Value (CLV):** Total revenue per customer  
- **Average Unit Cost:** Average spend per item  
- **Customer Age**

---

## Methods

### Clustering Techniques

| Method | Description |
|------|-------------|
| **K-Means** | Unsupervised algorithm that assigns customers to clusters based on similarity. |
| **Elbow Method** | Helps estimate the optimal number of clusters by identifying a bend in the variance plot. |
| **Silhouette Score** | Measures how well data points fit within their assigned cluster. |
| **Hierarchical Clustering** | Builds a hierarchy of clusters using similarity-based merging. |

### Supporting Techniques

- **Outlier detection:** IQR and Isolation Forest  
- **Scaling:** RobustScaler to reduce outlier influence  
- **Dimensionality reduction:** PCA and t-SNE for visualization  

---

## Approach

1. Removed duplicates and checked for missing values  
2. Engineered behavioral features and aggregated by customer ID  
3. Identified outliers but retained them to capture high-value behavior  
4. Scaled features using RobustScaler  
5. Evaluated cluster counts using the Elbow Method and Silhouette Scores  
6. Selected **three clusters** as the optimal segmentation  
7. Validated clustering with hierarchical clustering and dendrograms  
8. Visualized clusters using PCA and t-SNE  

---

## Key Findings

Three distinct customer segments were identified:

- **Cluster 1:** High-frequency, high-spend, loyal customers  
- **Cluster 2:** Infrequent purchasers with higher average item prices  
- **Cluster 3:** Casual shoppers with lower average spend but growth potential  

Each segment represents a unique opportunity for tailored marketing and engagement strategies.

---

## Recommendations

- Develop loyalty and retention programs for high-value customers  
- Target premium products to customers who purchase less frequently but spend more per item  
- Use promotions and reminders to increase engagement among casual shoppers  
- Monitor segment behavior over time to adapt strategies dynamically  

---

## Visualizations (Placeholders)

- Elbow Method plot  
- Silhouette analysis  
- PCA and t-SNE cluster projections  
- Feature distributions by cluster  

---

## References

- SAS, 2024. *CUSTOMERS_CLEAN* [Data set]. SAS. Last revised on 15 December 2021.
