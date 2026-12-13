# Sales Data Analysis with Python

> Exploratory analysis of 12 months of electronics store orders (about 186,000 order lines, 2019) with pandas and Plotly. December was the best month with 4,613,443.34 USD in sales, and San Francisco was the top city.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

![Sales by month in 2019](images/monthly-sales.png)

## Business Question

A retailer selling electronics in ten US cities wants to know when, where and what it sells best, in order to plan stock, promotions and advertising. The notebook answers five questions, plus one extra:

1. What was the best month for sales, and how much was earned that month?
2. Which city sold the most products?
3. At what time should advertisements be displayed to maximise the likelihood of a purchase?
4. Which products are most often sold together?
5. Which product sold the most, and why?
6. Extra: do purchasing habits change with the day of the week?

## Data

- **Source:** 12 monthly CSV files of store orders, one per month of 2019, in `Sales_Data/` (included in this repo).
- **Size:** 186,850 raw rows x 6 columns once the files are combined. After cleaning: 185,916 order lines.
- **Key fields:** `Order ID`, `Product`, `Quantity Ordered`, `Price Each`, `Order Date`, `Purchase Address`.
- **Issues found in the raw data:** 545 empty rows, header rows repeated inside the data, every column stored as text, and 34 order lines dated 1 January 2020 (a single day of 2020, removed).

## Approach

1. **Combine** the 12 monthly files into one CSV with `os.listdir` and `pd.concat`.
2. **Clean** (pandas): drop empty rows, remove repeated header rows, convert quantity, price and date to proper types, remove the single day of 2020.
3. **Build features:** `Sales` (price x quantity), `City` (city and state taken from the address), `Hour`, `day_of_week`.
4. **Aggregate** with `groupby` by month, city, hour, product and weekday.
5. **Find products bought together** with `itertools.combinations` and `collections.Counter` on orders that contain several products.
6. **Visualise** with interactive Plotly charts.

## Key Results

- **Best month:** December, with 4,613,443.34 USD in sales. October is second with 3,736,726.88 USD. January is the weakest month (1,813,586.44 USD).
- **Top city:** San Francisco (CA), with 50,226 units and 8,259,719.03 USD in sales. Portland (ME) is last with 2,750 units.
- **Best time for advertising:** orders peak around 11 AM to 12 PM and again around 7 PM (14,470 units ordered during the 7 PM hour, the highest of the day).
- **Products sold together:** phones with their accessories. The most frequent pairs are iPhone + Lightning Charging Cable (1,004 orders) and Google Phone + USB-C Charging Cable (987 orders). The most frequent trio is Google Phone + USB-C Charging Cable + Wired Headphones (87 orders).
- **Best-selling product:** AAA Batteries (4-pack), 31,012 units, followed by AA Batteries (4-pack), 27,635 units. They are the cheapest items in the catalogue (2.99 and 3.84 USD); batteries are also a household necessity used in many devices.
- **Highest revenue product:** Macbook Pro Laptop, 8,035,900 USD from 4,727 units.
- **Day of the week:** little difference. Quantities range from 29,448 units (Friday) to 30,724 units (Tuesday).

**Takeaway:** schedule advertising just before the late-morning and early-evening peaks, plan stock for the October to December period, and offer phone + cable + headphones bundles.

![Quantity ordered by hour of the day](images/quantity-by-hour.png)

![Quantity ordered by city](images/quantity-by-city.png)

![Quantity ordered by product](images/quantity-by-product.png)

The charts in the notebook are interactive Plotly figures, which GitHub does not display. The images above are static charts drawn from the result tables printed in the notebook.

## Repository Structure

```
sales-data-analysis-python/
├── Eda.ipynb                      full analysis: combining the files, cleaning, six questions
├── Sales_Data/
│   ├── Sales_January_2019.csv
│   ├── Sales_February_2019.csv
│   ├── Sales_March_2019.csv
│   ├── Sales_April_2019.csv
│   ├── Sales_May_2019.csv
│   ├── Sales_June_2019.csv
│   ├── Sales_July_2019.csv
│   ├── Sales_August_2019.csv
│   ├── Sales_September_2019.csv
│   ├── Sales_October_2019.csv
│   ├── Sales_November_2019.csv
│   └── Sales_December_2019.csv
├── images/                        figures used in this README
└── README.md
```

## How to Run

1. Install Python 3 and the libraries: `pip install pandas numpy matplotlib seaborn plotly jupyter`.
2. Clone the repository and open `Eda.ipynb` in Jupyter, started from the repository folder.
3. In the cell under "Read all files and concat them in 1 file", replace the value of `path` (an absolute path from the author's computer) with `'Sales_Data'`.
4. Run that cell. It reads the 12 files in `Sales_Data/` and writes the combined file `all_data_copy.csv` in the working directory. This file is not stored in the repo because the notebook rebuilds it.
5. Run the remaining cells. The next cell reads `all_data_copy.csv`; everything else works from it.

## Author

**Mehdi Chaibat** — Data Analyst

[Portfolio](https://c-mehdi.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/chaibat-mehdi-data-analyst/) · [GitHub](https://github.com/chbt-mehdi)
