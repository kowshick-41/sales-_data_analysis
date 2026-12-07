# Sales Data (Jan–May 2026)

`#SalesData` `#DataAnalysis` `#Python` `#Pandas` `#CSV` `#Electronics` `#TamilNadu` `#DataCleaning` `#Dashboard` `#OpenData`

A small, cleaned sales dataset covering electronics sales across four cities in Tamil Nadu.

**File:** `sales_data_cleaned (1).csv`
**Records:** 15 orders
**Period:** 5 Jan 2026 – 20 May 2026

## Columns

| Column   | Description                                   |
|----------|-----------------------------------------------|
| Date     | Order date (YYYY-MM-DD)                       |
| Product  | Laptop, Mobile, Headphones, Keyboard, Mouse   |
| City     | Chennai, Madurai, Karur, Trichy               |
| Quantity | Units sold in the order                       |
| Price    | Unit price in INR                             |
| Sales    | Quantity x Price (INR)                        |
| Month    | Month name derived from Date                  |

## Key Figures

- **Total sales:** ₹8,99,600
- **Top product:** Laptop, ₹5,50,000 (61%)
- **Top city:** Chennai, ₹5,50,000 (61%), laptops only
- **Monthly sales:** Jan ₹1,85,000 | Feb ₹2,16,400 | Mar ₹1,96,000 | Apr ₹2,14,200 | May ₹88,000

### Sales by Product

| Product    | Sales (₹) |
|------------|-----------|
| Laptop     | 5,50,000  |
| Mobile     | 3,00,000  |
| Headphones | 25,000    |
| Keyboard   | 13,600    |
| Mouse      | 11,000    |

### Sales by City

| City    | Sales (₹) |
|---------|-----------|
| Chennai | 5,50,000  |
| Trichy  | 2,25,000  |
| Madurai | 93,400    |
| Karur   | 31,200    |

## Notes

- May 2026 is a partial month (data ends 20 May), so its lower total is not a true decline.
- `Sales` equals `Quantity x Price` for every row.
- Prices are fixed per product: Laptop ₹50,000, Mobile ₹15,000, Headphones ₹1,000, Keyboard ₹800, Mouse ₹500.

## Quick Start

```python
import pandas as pd

df = pd.read_csv("sales_data_cleaned (1).csv", parse_dates=["Date"])
print(df.groupby("Product")["Sales"].sum().sort_values(ascending=False))
print(df.groupby("City")["Sales"].sum().sort_values(ascending=False))
```

## GitHub Repository

Replace `your-username` and `sales-data-analysis` with your own GitHub username and repository name.

**Repository:** https://github.com/your-username/sales-data-analysis

### Clone

```bash
git clone https://github.com/your-username/sales-data-analysis.git
cd sales-data-analysis
```

### Suggested Structure

```
sales-data-analysis/
├── sales_data_cleaned.csv
├── README.md
└── analysis.py        # optional: your analysis script
```

### Publish a New Repository

```bash
git init
git add .
git commit -m "Add sales dataset and README"
git branch -M main
git remote add origin https://github.com/your-username/sales-data-analysis.git
git push -u origin main
```

### Suggested GitHub Topics

Add these under the repository's About > Topics:

`sales-data` `data-analysis` `python` `pandas` `csv` `dataset` `data-cleaning` `electronics` `tamil-nadu` `dashboard`

## Contributing

Issues and pull requests are welcome. Please open an issue first to discuss any major change.

## License

Add a license of your choice, such as MIT, before publishing.
