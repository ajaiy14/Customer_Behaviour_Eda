# E-Commerce Customer Behavior Analysis

Cleaning a messy e-commerce dataset with Pandas, then exploring how spending varies with loyalty and age, and which product categories customers buy most often.

**Tools:** Python, Pandas, SciPy, Matplotlib, Jupyter Notebook

## Findings

These figures come from 1,000 customers.

- **Loyalty program members spend less per purchase:** $261 on average, compared with $288 for non-members. A gap this large is unlikely to be chance (p = 0.001). Members don't buy more often either.
- **Furniture is bought most often**, with an average purchase frequency of 8.9. Beauty & Personal Care (8.0) and Baby Products (7.6) follow. The differences between categories are only just statistically significant (p = 0.048), so the order isn't firm.
- **Age makes little difference to spending.** Averages run from $264 to $282 across the age groups, a gap that could easily be chance (p = 0.63).
- **There is no clear seasonal pattern** in which category is bought most.

![Bar charts of average purchase amount by loyalty program membership and by brand loyalty score](images/loyalty.png)

![Bar charts of the five most frequently bought categories, with their purchase frequency and return values](images/top-categories.png)

![Bar chart of average purchase amount by age group](images/purchase-amount-by-age.png)

The lines on the bars are 95% confidence intervals.

## The data

The raw file has 1,015 rows and 28 columns covering demographics, purchases, loyalty, satisfaction and marketing engagement. Purchases are dated 2024.

It needed a lot of cleaning:

| Problem in the raw data | What I did |
|---|---|
| Numbers stored as text, such as `$46.0` and `22.0,00` | Removed the stray symbols and converted them to numbers |
| The same label written many ways, such as `Female`, `FEMALE` and ` Female ` | Trimmed spaces and standardized the capitalization |
| 84 different spellings of product categories | Reduced them to 24 categories |
| 15 customers entered twice | Kept one row for each |
| "None" as a real answer, which Pandas reads as missing | Kept it as an answer |
| Missing values in eight columns | Left them missing and used only real answers in the averages |

## Limitations

- **The loyalty result shows a link, not a cause.** Members might spend less because of member discounts, for example, but the data can't confirm that.
- **Category groups are small**, with 30 to 54 customers each.
- **Between 12% and 16% of values are missing** in eight columns, including age and purchase frequency.

## Run it yourself

The notebook has been run with Pandas 1.5 and 2.2 on Python 3.10.

```bash
git clone https://github.com/ajaiy14/Customer_Behaviour_Eda.git
cd Customer_Behaviour_Eda
pip install "pandas<3" matplotlib scipy notebook
jupyter notebook main_corrected.ipynb
```

## Files

- `main_corrected.ipynb`: the cleaning steps, analysis and charts behind the findings above
- `main.ipynb`: my first version, kept for reference. It had cleaning mistakes, which are listed at the top of the corrected notebook, so its results differ
- `Ecommerce_Consumer_Behavior_Analysis_Unclean.csv`: the raw dataset
- `images/`: the charts shown here

## Author

Ajai Mohanan: [GitHub](https://github.com/ajaiy14) · [LinkedIn](https://www.linkedin.com/in/ajai-mohanan-05875139b)
