# Online Retail Customer Segmentation

## Project Overview

This project analyzes customer purchasing behavior using the Online Retail dataset. The main objective is to understand customer value and segment customers based on their purchasing behavior using **RFM Analysis** and **K-Means Clustering**.

The project covers data cleaning, feature engineering, RFM analysis, customer segmentation, and visualization of customer segments.

## Objectives

* Clean and preprocess the Online Retail dataset
* Handle missing and duplicate values
* Perform feature engineering
* Calculate customer-level RFM metrics
* Standardize RFM features
* Apply K-Means clustering
* Identify meaningful customer segments
* Visualize customer purchasing behavior
* Generate insights that can support customer-focused business strategies

## Dataset

The project uses the **Online Retail dataset**, which contains transaction-level information from an online retail store.

Key columns include:

* `InvoiceNo` - Invoice number
* `StockCode` - Product code
* `Description` - Product description
* `Quantity` - Quantity purchased
* `InvoiceDate` - Date and time of transaction
* `UnitPrice` - Price per unit
* `CustomerID` - Unique customer identifier
* `Country` - Customer's country

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Project Workflow

### 1. Data Loading

Loaded the Online Retail dataset using Pandas.

### 2. Data Cleaning

* Checked missing values
* Removed records with missing `CustomerID`
* Filled missing product descriptions
* Identified and removed duplicate records
* Converted columns to appropriate data types
* Removed transactions with invalid quantity or price values

### 3. Feature Engineering

Created a new feature:

`TotalAmount = Quantity × UnitPrice`

This represents the total monetary value of each transaction.

### 4. RFM Analysis

Customer behavior was analyzed using three important metrics:

* **Recency** - How recently a customer made a purchase
* **Frequency** - How frequently a customer made purchases
* **Monetary** - How much a customer spent

### 5. Feature Standardization

The RFM variables were standardized using `StandardScaler` before applying clustering.

### 6. K-Means Clustering

K-Means clustering was applied to segment customers based on their RFM characteristics.

The Elbow Method was used to determine an appropriate number of clusters.

### 7. Customer Segmentation

Customers were grouped into clusters based on their purchasing behavior.

The clusters can be analyzed using:

* Recency
* Frequency
* Monetary value

## Visualizations

The project includes visualizations for:

* Elbow Method
* Customer Segments: Recency vs Monetary
* Distribution of Customer Recency
* Distribution of Customer Frequency
* Distribution of Customer Spending
* Recency vs Frequency
* Frequency vs Monetary Value

## Key Business Applications

Customer segmentation can help businesses:

* Identify high-value customers
* Identify customers who may need re-engagement
* Develop targeted marketing campaigns
* Improve customer retention strategies
* Personalize offers and promotions
* Understand different customer purchasing patterns

## Project Structure

```text
online-retail-customer-segmentation/
│
├── Online_Retail_Customer_Segmentation.ipynb
├── README.md
└── OnlineRetail.csv
```

## How to Run the Project

1. Clone this repository.
2. Open the Jupyter Notebook.
3. Place the dataset in the appropriate directory.
4. Update the dataset path in the notebook if required.
5. Run the notebook cells sequentially.

## Author

**Mubashir Hussain**

Data Science & Analytics Enthusiast

Skills: Python, SQL, Machine Learning, Pandas, NumPy, Matplotlib, Seaborn



