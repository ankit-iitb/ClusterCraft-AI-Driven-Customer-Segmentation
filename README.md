
# ClusterCraft: AI-Driven Customer Segmentation

**Type:** Self Project  
**Duration:** Oct 2024 – Nov 2024  

## Overview
ClusterCraft is a machine learning project focused on segmenting customers based on their credit card usage patterns. By leveraging unsupervised learning techniques, the project delivers actionable customer clusters that can be used for targeted marketing strategies, product personalization, and customer retention planning.

## Dataset
- **Source:** Real-world credit card dataset  
- **Size:** 8,950+ records, 18 features  

## Data Preprocessing
- Handled missing values to ensure data completeness.
- Reduced skewness in features using **log** and **power transformations**.
- Removed highly correlated variables to avoid redundancy and improve clustering quality.

## Methods & Techniques
### Clustering
- **K-Means**  
  - Optimal `k = 4` determined via **Elbow Method**  
  - **WCSS ≈ 5.2 × 10⁷**
- **DBSCAN**  
  - Parameters: `ε = 1.0`, `MinPts = 5`  
  - Enabled detection of outlier and non-linear shaped clusters.

### Dimensionality Reduction
- **PCA (Principal Component Analysis)**  
  - Found **6 principal components** explaining ~95% of total variance.
  - Reconstructed data at varying component counts to measure MSE.
- **t-SNE**  
  - Used for 2D visualization of cluster separations and data distribution.

## Key Results
- Successfully segmented customers into **4 labeled groups** with distinct behavioral patterns.
- Provided visual insights through **t-SNE 2D embeddings** and PCA projections.
- Delivered a framework for further **customer analytics** and **targeted marketing**.

## Tech Stack
- **Python** (NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn)
- **Jupyter Notebook**

## Author
**Ankit Kumar Singh**  
M.Tech in Electrical Engineering  – IIT Bombay
