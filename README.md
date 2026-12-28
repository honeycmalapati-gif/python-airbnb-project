# NYC Airbnb Data Analysis

Exploratory analysis of New York City Airbnb listings using Python.

## Dataset
20,770 listings and 22 columns, including price, neighbourhood, room type, reviews and availability.

## What I did
- Loaded and inspected the data
- Removed missing values and duplicate rows
- Changed ID columns from numbers to objects
- Filtered price outliers (kept listings under $1,500)
- Added a price-per-bed column
- Plotted price and availability distributions, price by borough and room type, reviews vs. price, listing locations and a correlation heatmap

## Key results
| Borough | Avg. price | Avg. price per bed |
|---|---|---|
| Manhattan | $204 | $139 |
| Brooklyn | $155 | $100 |
| Queens | $122 | $76 |
| Staten Island | $119 | $68 |
| Bronx | $108 | $75 |

Averages exclude listings priced at $1,500 or more.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## How to run
Put the CSV in the same folder as `airbnb.ipynb`, check the filename in `read_csv`, and run all cells.
