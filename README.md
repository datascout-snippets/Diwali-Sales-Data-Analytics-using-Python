# Diwali Sales Exploratory Data Analysis

**Who buys during Diwali, and what do they buy?**

An exploratory analysis in Python of festival-season sales, to help a retailer target customers and plan inventory.

## Business question

Which customer groups, states, occupations and product categories drive Diwali sales?

## Dataset

- **Source:** Diwali sales dataset (`Resources/Diwali Sales Data.csv`)
- **Size:** 11,239 customer records after cleaning

## Approach

1. **Cleaning:** removed empty columns and null values, converted `Amount` to integer.
2. **Exploration:** count plots and bar charts by gender, age group, state, marital status, occupation and product category.
3. **Conclusions:** combined the strongest segments into a customer profile.

## Key findings

| Question | Finding |
|---|---|
| Gender | Women are about 70% of customers and spend more than twice as much as men (74.3M vs 31.9M). |
| Age | The 26–35 group spends the most (42.6M, about 40% of the total). |
| State | Uttar Pradesh (19.4M), Maharashtra (14.4M) and Karnataka (13.5M) lead. |
| Occupation | IT (14.8M), Healthcare (13.0M) and Aviation (12.6M). |
| Category | Food (33.9M), Clothing and Apparel (16.5M) and Electronics (15.6M). |

**Customer profile:** women aged 26–35 from UP, Maharashtra and Karnataka, working in IT, healthcare or aviation, buying mostly food, clothing and electronics.

**Recommendation:** focus targeting and inventory on food, clothing and electronics for this group in these three states.

## Tools

Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook.

## Repository structure

```
Analytics/Diwali-Sales-Analytics.ipynb
Resources/Diwali Sales Data.csv
```

## How to run

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Analytics/Diwali-Sales-Analytics.ipynb
```

## Author

Gyan Prakash Patra · [LinkedIn](https://www.linkedin.com/in/gyan-prakash-patra-037671141/) · patra.gyanprakash@gmail.com

<!--
BEFORE PUBLISHING, resolve this: the Marital_Status column is stored as 0 and 1 with no data dictionary. The highest-spending group is code 0.
Your notebook calls this "married", but the usual convention is 1 = married, 0 = single. Check the source dataset page.
If 0 = single, the correct finding is "unmarried women", and your notebook text and CV need the same change.
Until you confirm, the table above deliberately says "women aged 26-35" without a marital status.
-->
