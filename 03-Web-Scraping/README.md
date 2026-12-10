# Web Scraping with Python

This section demonstrates practical web scraping techniques using Python to extract structured information from webpages.

## Technologies Used

- Python
- Requests
- BeautifulSoup
- Pandas
- Jupyter Notebook

## Topics Covered

- Sending HTTP Requests
- Parsing HTML with BeautifulSoup
- Locating HTML Tables
- Using `find()` and `find_all()`
- Extracting Table Headers and Rows
- Creating Pandas DataFrames
- Exporting Extracted Data to CSV

## Project: Indian Companies Web Scraping

**Notebook:** `Indian_Companies_Web_Scraping.ipynb`

**Source:** [List of largest companies in India – Wikipedia](https://en.wikipedia.org/wiki/List_of_largest_companies_in_India)

### Project Overview

A web scraping implementation that extracts company information from a table on Wikipedia and converts it into a structured Pandas DataFrame.

### Information Extracted

- Company Rank
- Company Name
- Industry
- Revenue
- Revenue Growth
- Profits
- Headquarters
- State-controlled Status

### Output

The extracted information is exported into a CSV file for further analysis.

**Output file:** `data/Companies.csv`

## Learning Outcomes

- Understanding webpage structure and HTML tables.
- Extracting structured information using BeautifulSoup.
- Working with HTTP requests.
- Transforming scraped information into tabular data using Pandas.
- Exporting data into CSV format.
