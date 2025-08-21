# Customer_Segmentation
Customer Segmentation using Clustering
Project Overview
This project applies unsupervised machine learning techniques to segment customers based on their Annual Income and Spending Score using the popular Mall Customers dataset from Kaggle. By clustering customers, businesses can better understand different customer groups and design targeted marketing strategies.
We implement both K-Means Clustering and DBSCAN to compare performance and visualize results.
Dataset
Source: Mall Customers Dataset (Kaggle)
Features Used:
Annual Income (k$)
Spending Score (1-100)
Tools & Libraries
Python
Pandas
Matplotlib
Seaborn
Scikit-learn

Project Workflow
Step 0: Import Libraries
We import all necessary Python libraries for data handling, visualization, and clustering.
Step 1: Handle Warnings
To keep the notebook output clean, we suppress future warnings.
Step 2: Load Dataset
We load the dataset (Mall_Customers.csv) into a pandas DataFrame and display its shape and first few rows.
Step 3: Data Cleaning & Exploration
Handle infinite and missing values.
Display dataset info, summary statistics, and missing values.
Plot distributions of Annual Income and Spending Score for better understanding.
Step 4: Feature Selection & Scaling
Select Annual Income and Spending Score as the key features.
Standardize them using StandardScaler to ensure fair clustering.
Step 5: Determine Optimal Clusters (Elbow Method)
Apply KMeans with k = 1 to 10.
Plot the Elbow Curve to find the optimal number of clusters.
Step 6: Apply K-Means Clustering
Choose k=5 (from elbow curve).
Fit KMeans and assign cluster labels to each customer.
Step 7: Visualize K-Means Clusters
Create a scatter plot with income and spending score, colored by cluster.
Clearly shows segmentation of customers into different groups.
Step 8: Cluster Summary
Compute average income and spending score per cluster.
Helps analyze behavior of different customer groups (e.g., high-income high-spending vs low-income low-spending).
Step 9: Apply DBSCAN Clustering (Bonus)
Use DBSCAN (Density-Based Clustering).
Compare results with K-Means.
Visualize DBSCAN clusters to see differences in segmentation.
Results & Insights
K-Means successfully divided customers into 5 distinct segments.
Clusters represent different spending and income groups:
Low income, low spending
High income, high spending
Average income, average spending
High income, low spending
Low income, high spending
DBSCAN produced different cluster structures based on density but also marked some points as noise.
Key Takeaways
Customer segmentation helps businesses personalize marketing strategies.
K-Means is effective for structured segmentation, while DBSCAN is useful for detecting arbitrary-shaped clusters.
The dataset shows clear customer groups that could be targeted differently for promotions.
