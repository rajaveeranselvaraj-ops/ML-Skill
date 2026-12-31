# Customer Segmentation Using K-Means Clustering

## Project Overview
Customer Segmentation is a Machine Learning project that groups customers based on their annual income and spending score. It uses the K-Means Clustering algorithm to identify different customer groups and understand their purchasing behaviour.

## Problem Statement
Businesses need to understand their customers to improve marketing strategies and customer satisfaction. This project uses customer data to identify different customer segments based on income and spending habits.

## Objectives
- Analyze customer income and spending patterns.
- Identify different customer groups.
- Apply K-Means Clustering.
- Visualize customer segments.
- Understand customer purchasing behaviour.

## Dataset
**Dataset Name:** Mall Customers Dataset

The dataset contains customer information such as:
- Customer ID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

## Technologies Used
- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Import required libraries.
2. Load the Mall Customers dataset.
3. Perform data exploration.
4. Check missing and duplicate values.
5. Analyze annual income and spending score.
6. Perform data visualization using histograms and box plots.
7. Select important features.
8. Apply StandardScaler for feature scaling.
9. Find the optimal clusters using the Elbow Method.
10. Apply K-Means Clustering.
11. Visualize customer segments using a scatter plot.
12. Evaluate the model using Silhouette Score.
13. Analyze and interpret customer groups.

## Machine Learning Algorithm

**K-Means Clustering**

K-Means is an unsupervised machine learning algorithm that groups similar data points into clusters.

In this project, the number of clusters is set to 5.

## Visualizations
- Annual Income Distribution
- Spending Score Distribution
- Box Plots
- Elbow Method Graph
- Customer Segmentation Scatter Plot

## Expected Results
The project divides customers into five clusters based on annual income and spending score.

The customer groups help identify:
- High Income - High Spending
- High Income - Low Spending
- Low Income - High Spending
- Low Income - Low Spending
- Average Income / Spending Customers

## How to Run the Project

1. Clone or download this repository.
2. Open `Customer_Segmentation.ipynb` in Jupyter Notebook or Google Colab.
3. Upload the `Mall_Customers.csv` dataset.
4. Install the required libraries if necessary.
5. Run all notebook cells.

## Conclusion
This project successfully applies K-Means Clustering to segment mall customers based on their annual income and spending score. The results help businesses understand customer behaviour and develop better marketing strategies.

## Author
**S. Rajaveeran**
