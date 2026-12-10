# Web Scraping with Python

Practical web scraping notebooks demonstrating how to fetch live webpages, parse HTML structures, and convert unstructured table markup into analysis-ready CSV datasets.

## Folder Contents

| File | Description |
| :--- | :--- |
| [`01_BeautifulSoup_and_Requests.ipynb`](./01_BeautifulSoup_and_Requests.ipynb) | Sending HTTP GET requests and inspecting parsed HTML trees |
| [`02_Find_and_Find_All.ipynb`](./02_Find_and_Find_All.ipynb) | Targeting specific HTML tags, classes, and attributes with `find()` and `find_all()` |
| [`03_Indian_Companies_Web_Scraping.ipynb`](./03_Indian_Companies_Web_Scraping.ipynb) | End-to-end scraping pipeline extracting Wikipedia's largest Indian companies table |
| [`data/Companies.csv`](./data/Companies.csv) | Clean tabular dataset exported from the scraping pipeline |

---

## Featured Project: Indian Companies Web Scraping

- **Notebook:** [`03_Indian_Companies_Web_Scraping.ipynb`](./03_Indian_Companies_Web_Scraping.ipynb)
- **Source:** *List of largest companies in India* — Wikipedia
- **Output:** [`data/Companies.csv`](./data/Companies.csv)

### Pipeline Overview
1. Sends an HTTP request to Wikipedia using `requests` and parses the HTML response with `BeautifulSoup`.
2. Locates the target corporate rankings table and extracts column headers (`<th>`) and row records (`<tr>` / `<td>`).
3. Cleans whitespace and structures the extracted records into a `pandas` DataFrame.
4. Exports the final dataset to CSV for downstream exploratory data analysis and BI visualization.

### Fields Extracted
- Company Rank
- Company Name
- Industry
- Revenue
- Revenue Growth
- Profits
- Headquarters
- State-controlled Status

## Technologies Used
- **Python** · **Requests** · **BeautifulSoup** · **Pandas** · **Jupyter Notebook**
