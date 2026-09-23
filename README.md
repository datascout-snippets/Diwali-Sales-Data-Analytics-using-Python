# Diwali Sales Data Analytics (Python)

Exploratory data analysis of Diwali sales data to identify which customer segments drive purchases, aimed at improving inventory planning and targeted marketing.

## Objective
Retailers plan inventory and campaigns around festival sales but often don't have a clear read on *who* is actually buying. This project profiles the customer base by demographics, location, and occupation to answer that.

## Dataset & Tools
- **Dataset:** `Diwali Sales Data.csv`
- **Libraries:** NumPy, Pandas, Matplotlib, Seaborn

## Process
**1. Data cleaning**
- Dropped irrelevant/blank columns (`Status`, `unnamed1`)
- Removed null rows
- Cast `Amount` to integer type for correct aggregation
- Used `.describe()` on Age, Orders, and Amount to sanity-check the cleaned data before analysis

**2. Exploratory Data Analysis**
Analyzed purchase behavior across six dimensions, using grouped bar charts (count and total `Amount`) for each:
- **Gender** — count and spending by gender
- **Age Group** — count and spending by age group, split by gender
- **State** — top 10 states by order volume and by total sales
- **Marital Status** — spending by marital status, split by gender
- **Occupation** — count and spending by occupation
- **Product Category** — most-ordered and highest-revenue categories, plus top 10 individual products by order volume

## Key findings
- Female buyers outnumber male buyers and also have higher total purchasing power
- The 26–35 age group is the single largest segment, and skews female
- Uttar Pradesh, Maharashtra, and Karnataka lead both in order count and total sales
- Married women have the highest purchasing power of any marital-status/gender combination
- Buyers are concentrated in IT, Healthcare, and Aviation occupations
- Food, Clothing, and Electronics are the top-selling product categories

**Conclusion:** the core customer profile is a married woman, aged 26–35, based in UP/Maharashtra/Karnataka, working in IT/Healthcare/Aviation, most likely to buy Food, Clothing, or Electronics — a profile that can directly inform which regions and categories to stock up on ahead of the next Diwali season.

## Files
- `Diwali_Sales_Analytics.ipynb`
- `Diwali Sales Data.csv`
