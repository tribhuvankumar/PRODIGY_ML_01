# Customer Segmentation using K-Means Clustering

This repository contains the solution for **Task 02**, which focuses on implementing an unsupervised machine learning algorithm using **K-Means Clustering** to segment retail store customers based on their purchase history.

## 📌 Project Overview
Customer segmentation is the practice of dividing a company's customer base into groups of individuals who are similar in specific ways relevant to marketing, such as age, gender, interests, and spending habits. 

For this task, we use the standard **Mall Customer Dataset** to group customers based on two key financial metrics:
1. **Annual Income (k$)**
2. **Spending Score (1-100)**

## 📊 Methodology

The project follows a standard data science workflow:
1. **Data Preprocessing**: Extracting relevant features and applying `StandardScaler` to normalize the data, ensuring that the distance metrics in K-Means are computed accurately.
2. **The Elbow Method**: Iterating through cluster sizes (from 1 to 10) and plotting the Within-Cluster Sum of Squares (WCSS) to mathematically determine the optimal number of clusters ($k=5$).
3. **Model Training**: Initializing and fitting the `KMeans` algorithm with `k-means++` initialization to avoid local optima traps.
4. **Visualization**: Creating a 2D scatter plot to map out the 5 distinct customer personas.

## 🚀 Getting Started

### Prerequisites
Make sure you have Python installed along with the required libraries. You can install all dependencies using `pip`:

```bash
pip install pandas numpy scikit-learn matplotlib
