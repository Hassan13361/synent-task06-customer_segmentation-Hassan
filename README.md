**Problem Statement**

Perform customer segmentation using the Mall Customers dataset to identify groups of customers based on their annual income and spending behavior.

**Dataset Details**

The Mall Customers Dataset contains information about customers visiting a shopping mall, including demographic details and spending habits.

**Features Used**

Annual Income (k$)

Spending Score (1-100)

**Target**

No predefined target variable is used because this is an unsupervised learning problem.

**Approach**

Load the dataset using Pandas

Check for missing values

Select relevant features: Annual Income and Spending Score

Apply K-Means clustering with 5 clusters

Fit the model and assign cluster labels to customers

Visualize customer clusters using a scatter plot

**Results**

The dataset contains no missing values.

Customers are segmented into five distinct clusters based on income and spending patterns.

The scatter plot clearly shows different customer groups, helping identify high-income/high-spending, low-income/low-spending, and other customer segments.

These insights can support targeted marketing strategies and personalized customer engagement.

**Conclusion**

K-Means clustering successfully grouped customers into meaningful segments based on their financial and spending behavior. This analysis can help businesses better understand customer patterns and improve marketing and sales strategies.
