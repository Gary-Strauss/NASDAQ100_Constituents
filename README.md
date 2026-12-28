
# NASDAQ-100 Scraper

A Python tool for retrieving and storing current NASDAQ-100 constituents from Wikipedia.

## Description

This project scrapes the list of NASDAQ-100 companies from the Wikipedia page and saves the data in CSV and JSON formats. The tool uses multiple fallback strategies to ensure reliable data extraction.

## Motivation

This tool was created because I needed the NASDAQ-100 index composition for another project and thought it would be valuable to share this data source with the community. Rather than keeping it private, I decided to make it publicly available so others can benefit from automated access to current NASDAQ-100 constituent data.

The goal is to provide a reliable, automated way to access this financial data that updates regularly and can be easily integrated into other projects, research, or analysis workflows.

## Features

- **Multiple extraction methods**: Uses both `pandas.read_html()` and `BeautifulSoup` as fallback
- **Robust error handling**: Automatic retry attempts on failures
- **Data validation**: Checks completeness and correctness of extracted data
- **Multiple output formats**: Saves data as both CSV and JSON
- **Logging**: Detailed logging of all operations
- **Data cleaning**: Automatic cleaning of whitespace and formatting

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Gary-Strauss/NASDAQ100_Constituents
cd NASDAQ100_Constituents
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Local Usage

Run the script directly:

```bash
python nasdaq100_scraper.py
```

The tool will automatically:
1. Retrieve NASDAQ-100 data from Wikipedia
2. Validate and clean the data
3. Save results to `data/nasdaq100_constituents.csv` and `data/nasdaq100_constituents.json`
4. Display a summary of the first 5 entries

### Automated Updates via GitHub Actions

This repository automatically updates the NASDAQ-100 data weekly using GitHub Actions:

- **Schedule**: Every Sunday at 06:00 UTC
- **Manual trigger**: Available via GitHub Actions tab
- **Check date**: Each successful run writes its UTC timestamp to `data/last_checked.txt`, so you can see how current the data is even when the constituents did not change

#### Access Current Data

You can directly access the latest data from GitHub:

**CSV Format:**
```
https://raw.githubusercontent.com/Gary-Strauss/NASDAQ100_Constituents/master/data/nasdaq100_constituents.csv
```

**JSON Format:**
```
https://raw.githubusercontent.com/Gary-Strauss/NASDAQ100_Constituents/master/data/nasdaq100_constituents.json
```

#### Programmatic Usage

```python
import pandas as pd
import requests

# Load latest CSV data directly from GitHub
csv_url = "https://raw.githubusercontent.com/Gary-Strauss/NASDAQ100_Constituents/master/data/nasdaq100_constituents.csv"
df = pd.read_csv(csv_url)

# Or load JSON data
json_url = "https://raw.githubusercontent.com/Gary-Strauss/NASDAQ100_Constituents/master/data/nasdaq100_constituents.json"
response = requests.get(json_url)
data = response.json()
```

## Output Files

- **CSV format** (`data/nasdaq100_constituents.csv`): Tabular representation for Excel/spreadsheet programs
- **JSON format** (`data/nasdaq100_constituents.json`): Structured data for programmatic use
- **Check date** (`data/last_checked.txt`): UTC timestamp of the last successful data check

## Data Structure

The extracted data contains the following columns:
- **Ticker**: Company stock symbol
- **Company**: Full company name
- **GICS_Sector**: Industry, from Wikipedia's "ICB Industry" column
- **GICS_Sub_Industry**: Subsector, from Wikipedia's "ICB Subsector" column

> **Note:** Despite the column names, the values are currently **not GICS**. Wikipedia's list now uses the Industry Classification Benchmark (ICB), and the tool copies its labels unchanged. The column names are kept so existing integrations continue to work. Do not join these columns with GICS data: for example, Meta Platforms is "Technology" here but "Communication Services" under GICS.

## Sample Data

The tool currently extracts 101 companies, including:
- Apple Inc. (AAPL) - Technology
- Microsoft (MSFT) - Technology
- Amazon (AMZN) - Consumer Discretionary
- Nvidia (NVDA) - Technology
- Meta Platforms (META) - Technology

## Technical Details

### Extraction Methods

1. **Pandas method**: First attempts `pandas.read_html()` for fast table extraction
2. **BeautifulSoup fallback**: Uses BeautifulSoup when pandas method fails
3. **Intelligent column detection**: Automatic identification of relevant table columns
4. **Retry mechanism**: Up to 3 retry attempts on network errors

### Data Validation

- Checks for at least 90 companies (typically ~100-101)
- Validates all required columns
- Cleans whitespace and formatting errors
- Ticker validation (1-5 uppercase letters)

## Dependencies

- `pandas>=1.3.0`: Data manipulation and CSV export
- `requests>=2.25.0`: HTTP requests
- `beautifulsoup4>=4.9.0`: HTML parsing as fallback
- `lxml>=4.6.0`: XML/HTML parser for pandas
- `html5lib>=1.1`: Additional HTML parser

## License and Data Sources

### Data Sources
The data is retrieved from the Wikipedia "NASDAQ-100" page:
- **Primary Source**: [Wikipedia - List of NASDAQ-100 companies](https://en.wikipedia.org/wiki/List_of_NASDAQ-100_companies) (with fallbacks to the [Nasdaq-100 article](https://en.wikipedia.org/wiki/Nasdaq-100) and a Wikipedia search)
- **Original Data Source**: Wikipedia references the official NASDAQ composition from [NASDAQ NDX Index](https://www.nasdaq.com/market-activity/quotes/nasdaq-ndx-index) (as of 2025-06-22)
- **License**: Wikipedia content is available under the [Creative Commons Attribution-ShareAlike License 3.0 (CC BY-SA 3.0)](https://creativecommons.org/licenses/by-sa/3.0/)

### Usage Notes for Wikipedia Data
- Data originates from Wikipedia and is subject to CC BY-SA 3.0 license
- When redistributing, Wikipedia must be credited as the source
- Derivative works must be published under the same license
- Data is provided "as is" without warranty for completeness or accuracy
- For financial decisions, please consult official sources

### Data Chain
The data flow is: **NASDAQ Official** → **Wikipedia** → **This Tool**
- NASDAQ maintains the official index composition at nasdaq.com
- Wikipedia editors update their page based on official NASDAQ data
- This tool extracts the data from Wikipedia for programmatic use

## Troubleshooting

### Common Issues

1. **Network errors**: The tool automatically retries on temporary connection problems
2. **Table structure changed**: If Wikipedia page changes, column detection logic may need adjustment
3. **Missing dependencies**: Ensure all packages from `requirements.txt` are installed

### Debug Information

The tool logs all steps in detail. For issues, check console output for specific error messages.

### Typical Output
```text
2025-06-22 08:27:58,468 - INFO - Attempt 1 of 3
2025-06-22 08:27:58,468 - INFO - Trying to retrieve data with pandas.read_html()...
2025-06-22 08:27:58,750 - WARNING - No suitable Components table found with pandas
2025-06-22 08:27:58,750 - INFO - Falling back to BeautifulSoup...
2025-06-22 08:27:59,078 - INFO - DataFrame validation successful
2025-06-22 08:27:59,078 - INFO - Successfully retrieved 101 components with BeautifulSoup
```

## Project Structure

```text
nasdaq100-scraper/
├── .github/
│   └── workflows/
│       └── update-nasdaq100.yml  # GitHub Actions workflow
├── nasdaq100_scraper.py          # Main script
├── requirements.txt               # Python dependencies
├── README.md                     # This file
└── data/                         # Output directory
    ├── nasdaq100_constituents.csv
    ├── nasdaq100_constituents.json
    └── last_checked.txt
```

## Contributing

Improvements and bug fixes are welcome! Please create a pull request or open an issue.

## Disclaimer

This tool is for informational purposes only. The data comes from Wikipedia and may be incomplete or outdated. For investment decisions, please consult official financial sources such as NASDAQ or Bloomberg.
