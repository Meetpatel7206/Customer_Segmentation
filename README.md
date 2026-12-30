# Customer Segmentation using K-Means & PCA

## Project Overview
This project uses unsupervised machine learning to group mall customers based on their age, annual income, and spending score.

The objective is to understand customer behavior and help businesses develop targeted marketing strategies.

## Dataset
- Dataset: Mall Customers
- Total Customers: 200
- Total Columns: 5
- Missing Values: 0
- Duplicate Rows: 0

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Data loading and exploration
2. Data quality and duplicate checks
3. Exploratory Data Analysis (EDA)
4. Feature selection
5. Feature scaling using StandardScaler
6. Elbow Method
7. Silhouette Score evaluation
8. K-Means Clustering
9. Customer segment analysis
10. PCA visualization

## Features Used
- Age
- Annual Income (k$)
- Spending Score (1-100)

CustomerID was excluded because it is a unique identifier.

## Model Evaluation

| Metric | Result |
|---|---:|
| Number of Clusters | 6 |
| Inertia | 133.87 |
| Silhouette Score | 0.4284 |
| PCA Explained Variance | 77.57% |

The Elbow Method suggested approximately 4 clusters, while 6 clusters achieved the highest Silhouette Score among the tested values of K (2–10).

## Customer Segments

| Cluster | Customer Profile | Customers |
|---|---|---:|
| 0 | Older, Average Spending | 45 |
| 1 | Young, Average Spending | 39 |
| 2 | High Income, Low Spending | 33 |
| 3 | High Income, High Spending | 39 |
| 4 | Low Income, High Spending | 23 |
| 5 | Low Income, Low Spending | 21 |

## Business Insights
- Target high-income, high-spending customers with loyalty programs.
- Encourage high-income, low-spending customers through personalized offers.
- Provide budget-friendly promotions to low-income customers.
- Develop different marketing campaigns for each customer segment.

## PCA Visualization
PCA reduced the three selected features to two principal components for visualization, retaining 77.57% of the total variance.

## Project Files
- `Customer_Segmentation.ipynb`
- `Mall_Customers.csv`
- `Customer_Segmentation_Results.csv`
- `README.md`

## Conclusion
K-Means Clustering grouped 200 customers into six segments based on their characteristics. These segments can help businesses understand customer behavior and plan targeted marketing campaigns.
