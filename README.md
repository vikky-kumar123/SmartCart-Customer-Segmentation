SmartCart Customer Segmentation

Project Overview

SmartCart Customer Segmentation is an Unsupervised Machine Learning project that analyzes customer demographics and purchasing behavior to identify meaningful customer groups.

The project applies data preprocessing, exploratory data analysis, feature engineering, dimensionality reduction, and clustering techniques to understand customer characteristics and spending patterns.

Objectives

- Analyze customer demographics and purchasing behavior.
- Identify different customer groups based on their characteristics.
- Understand customer spending patterns.
- Apply unsupervised machine learning algorithms for customer segmentation.
- Visualize customer clusters for better interpretation.

Dataset

The dataset contains customer information such as:

- Year of Birth
- Education
- Marital Status
- Income
- Product Spending
- Purchase Activities
- Website Visits
- Customer Complaints and Responses

Initial dataset shape: 2,240 rows and 22 columns.

Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

Machine Learning Techniques

- Data Preprocessing
- Missing Value Handling
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Outlier Removal
- One-Hot Encoding
- Standard Scaling
- Principal Component Analysis (PCA)
- Elbow Method
- Silhouette Score
- K-Means Clustering
- Agglomerative Clustering

Project Workflow

1. Load and explore the customer dataset.
2. Handle missing values.
3. Perform feature engineering.
4. Analyze customer data using visualizations.
5. Remove selected outliers.
6. Encode categorical features and scale numerical features.
7. Apply PCA for dimensionality reduction.
8. Find the optimal number of clusters using the Elbow Method.
9. Apply K-Means and Agglomerative Clustering.
10. Visualize and analyze customer clusters.

project structure 
SmartCart-Customer-Segmentation/
│
├── SmartCart_Customer_Segmentation.ipynb
├── smartcart_customers.csv
└── README.md


How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Make sure the dataset file path and format match the notebook's data-loading code.
5. Run the notebook cells sequentially.

Install Dependencies

pip install pandas numpy matplotlib seaborn scikit-learn kneed jupyter

Results

The project explores customer groups using K-Means and Agglomerative Clustering and visualizes the clusters using PCA-based representations.

The Elbow Method in the notebook identifies 3 as the optimal K value.

Author

Vikky Kumar

B.Tech CSE (AI)

GitHub: https://github.com/vikky-kumar123

LinkedIn: https://www.linkedin.com/in/vikky-kumar-ai

---

This project was developed as part of my learning journey in Data Analysis and Machine Learning.
