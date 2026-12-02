# UCI-Online-Retail_EDA
# Online Retail Data Analysis Using Python
Link;https://roadmap.sh/projects/ecommerce-data-analysis
## Project Overview

The original dataset contains 541,909 transaction records with information about invoices, products, quantities, prices, invoice dates, customers, and countries.

The objective of this project was to clean the raw transaction data, handle missing and invalid records, calculate revenue, and identify the top 10 countries contributing to total sales.

I also performed additional business analysis to understand transaction patterns, average order value, and top revenue-generating products.

## Dataset

**Source:** UCI Machine Learning Repository – Online Retail Dataset

Dataset link: https://archive.ics.uci.edu/dataset/352/online+retail

### Dataset Information

- Original records: 541,909
- Original columns: 8
- Sample size: 10%
- Sample records: 54,191
- Records after cleaning: 39,635

### Dataset Columns

| Column | Description |
|---|---|
| InvoiceNo | Invoice number of the transaction |
| StockCode | Product code |
| Description | Product description |
| Quantity | Quantity of products purchased |
| InvoiceDate | Date and time of the transaction |
| UnitPrice | Price per unit |
| CustomerID | Unique customer identifier |
| Country | Customer's country |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

### 1. Importing Libraries

Imported the required Python libraries for data cleaning, manipulation, and visualisation.

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import numpy as np
```

### 2. Loading the Dataset

Loaded the Excel dataset using Pandas.

```python
df = pd.read_excel("Online Retail.xlsx")
```

Explored the dataset using:

```python
df.shape
df.info()
df.isnull().sum()
df.describe()
```

The original dataset contained 541,909 rows and 8 columns.

### 3. Sampling 10% of the Dataset

Selected a random 10% sample to make the analysis more manageable.

```python
df = df.sample(frac=0.10, random_state=42)
```

The sampled dataset contained 54,191 records.

Used `random_state=42` to ensure reproducibility.

### 4. Handling Missing Values

Checked missing values in the sampled dataset.

```python
df.isnull().sum()
```

Removed rows containing missing values.

```python
df = df.dropna()
```

After removing missing values and applying the subsequent filters, the dataset contained 39,635 records.

### 5. Data Type Conversion

Converted the `InvoiceDate` column into a proper datetime format.

```python
df['InvoiceDate'] = pd.to_datetime(df['InvoiceDate'])
```

Converted `CustomerID` into an integer.

```python
df['CustomerID'] = df['CustomerID'].astype(int)
```

### 6. Removing Return Transactions

Negative quantities generally represent returned or cancelled transactions.

For this sales revenue analysis, filtered out records with negative or zero quantities.

```python
df = df[df['Quantity'] > 0]
```

### 7. Removing Free or Invalid-Price Items

Filtered out records where the unit price was zero or negative.

```python
df = df[df['UnitPrice'] > 0]
```

These records were excluded from this sales revenue analysis.

### 8. Creating the Revenue Column

Created a new column called `Revenue` by multiplying Quantity and UnitPrice.

**Formula:**

Revenue = Quantity × UnitPrice

```python
df['Revenue'] = df['Quantity'] * df['UnitPrice']
```

Checked the calculated values:

```python
df[['Quantity', 'UnitPrice', 'Revenue']].head()
```

### 9. Finding the Top 10 Countries by Revenue

Grouped the cleaned data by country and calculated total revenue.

```python
country_revenue = df.groupby('Country')['Revenue'].sum().sort_values(ascending=False)

country_revenue.head(10)
```

Created a DataFrame containing the top 10 countries.

```python
top_10_countries = country_revenue.head(10).reset_index()
```

### 10. Revenue Visualisation

Used Seaborn and Matplotlib to create a horizontal bar chart showing the top 10 countries by total revenue.

```python
plt.figure(figsize=(12, 6))

sns.barplot(
    data=top_10_countries,
    x='Revenue',
    y='Country'
)

plt.title('Top 10 Countries by Total Revenue')
plt.xlabel('Revenue')
plt.ylabel('Country')

plt.show()
```

## Additional Business Analysis

Apart from the main requirements, I explored a few additional business questions.

### 1. Which country has the highest revenue?

```python
country_revenue.idxmax()
```

**Result:** United Kingdom

### 2. What is the total revenue?

```python
df['Revenue'].sum()
```

**Result:** 917,990.20

### 3. Which countries have the highest number of transactions?

```python
df.groupby('Country')['InvoiceNo'].nunique().sort_values(ascending=False).head(3)
```

Top results:

| Country | Number of Transactions |
|---|---:|
| United Kingdom | 11,507 |
| Germany | 319 |
| France | 287 |

### 4. What is the average order value?

```python
df.groupby('InvoiceNo')['Revenue'].sum().mean()
```

**Result:** 71.28

Calculated by grouping revenue by invoice and finding the average invoice value.

### 5. Which products generate the highest revenue?

```python
df.groupby('Description')['Revenue'].sum().sort_values(ascending=False).head(4)
```

Top revenue-generating products:

| Product | Revenue |
|---|---:|
| MEDIUM CERAMIC TOP STORAGE JAR | 77,768.52 |
| REGENCY CAKESTAND 3 TIER | 12,639.33 |
| GIN + TONIC DIET METAL SIGN | 9,427.53 |
| JUMBO BAG RED RETROSPOT | 8,471.65 |

## Key Findings

Based on the cleaned 10% sample:

- United Kingdom generated the highest revenue of 768,682.56.
- Total revenue across the cleaned sample was 917,990.20.
- The United Kingdom had the highest number of unique invoice transactions.
- Germany and France followed the United Kingdom in transaction count.
- The average order value was approximately 71.28.
- MEDIUM CERAMIC TOP STORAGE JAR was the highest revenue-generating product in the sample.

**Note:** All findings are based on the cleaned 10% random sample, not the complete original dataset. Revenue values are expressed in the dataset's currency (GBP).

## How to Run the Project

1. Clone the repository:

```bash
git clone <your-repository-link>
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

3. Download the Online Retail dataset from the UCI repository.

4. Place the Excel file in the project folder.

5. Open Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `UCI Online Retail.ipynb` and execute the cells.

## What I Learned

Through this project, I gained practical experience in:

- Working with large real-world transactional datasets.
- Sampling data using Pandas.
- Identifying and handling missing values.
- Converting columns into appropriate data types.
- Understanding return transactions and invalid-price records.
- Creating calculated columns and business metrics.
- Using `groupby()` and `sort_values()` for business analysis.
- Visualising country-wise revenue using Seaborn and Matplotlib.
- Extracting business insights from transaction data.
