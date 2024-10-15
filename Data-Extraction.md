# Automated retrieving SEC 10‐K filings
### Overview
We automated the process of retrieving SEC 10-K filings from the U.S. Securities and Exchange Commission’s (SEC) EDGAR database. By utilizing company stock tickers, we mapped each ticker to its corresponding Central Index Key (CIK) and subsequently constructed URLs that allow the user to access the latest filings from a particular company.
### Purpose
This automation tool is useful for analysts, investors, or researchers who need to gather financial or regulatory information from public companies. The system reduces the manual effort needed to look up and download filings, enabling streamlined access to critical data, including annual reports, quarterly reports, and other official filings from companies registered with the SEC.
### Key Features
* Stock Ticker to CIK Mapping: Uses a CSV file to map stock ticker symbols (e.g., AAPL for Apple) to the company’s CIK.
* Automated Retrieval: Sends HTTP requests to the SEC’s database to fetch recent filings, parsing data based on form type (e.g., 10-K, 8-K).
* Data Parsing: Extracts relevant data from the filings and constructs a downloadable URL for direct access.

### Sample Code
```
def get_filing_url(cik):
    url = f"https://www.sec.gov/path-to-json/{cik}/recent-filings.json"
    headers = {'User-Agent': 'Your Custom User-Agent'}
    response = requests.get(url, headers=headers)
    
    if response.status_code == 200:
        data = response.json()
        filings = data['filings']['recent']
        for i in range(len(filings['form'])):
            if filings['form'][i] == "10-K":
                filing_url = f"https://www.sec.gov/Archives/{cik}/{filings['accessionNumber'][i]}/primaryDoc.html"
                return filing_url
    else:
        return None
```


# Processing SEC 10-K forms
### Overview
We focused on extracting and analyzing sections of 10-K filings, particularly the "Item 1A. Risk Factors" and "Item 7. Management’s Discussion and Analysis of Financial Condition and Results of Operations." We leveraged the sec-api Python package, which simplifies interaction with the SEC's data.
### Steps involved
1. Setting Up the API

Before extracting data, the sec-api package is installed and configured with an API key. The API key is used to access the Extractor API, which provides functionalities for text extraction from filings.
```
# Install the sec-api package
pip install sec-api

# Configure the Extractor API with the provided API key
API_KEY = ''  # Replace with your own API key from https://sec-api.io/
from sec_api import ExtractorApi

# Initialize the Extractor API
extractorApi = ExtractorApi(API_KEY)
```
2. Extracting Specific Sections from Filings

We focused on retrieving specific sections of the filings, such as "Risk Factors" and "Management’s Discussion and Analysis," using the Extractor API. 
```
# Define the SEC filing URL (10-K form)
filing_url = 'https://www.sec.gov/Archives/edgar/data/320193/000032019323000007/aapl-20221231.htm'

# Use the Extractor API to extract the Risk Factors section
risk_factors_section = extractorApi.get_section(filing_url, '1A', 'text')

# Display the extracted Risk Factors section
print(risk_factors_section)
```
3. Store items in MySQL Database

API queries are expensive, so to avoid repeated calls, we wish to store our extracted results in a persistent database. We'll store information on the top 50 companies in the NASDAQ.
Our ```SEC_10K_Filings database``` will contain a single table that stores the name and stock symbol of a company, and its rank on the NASDAQ 100, together with its Item 1 and Item 7 sections from their associated 10K forms. Printing out the length of both items, we see that Tesla's Item 1 and Item 7 sections are tens of thousands of characters long. When storing such large textual data, we will use SQL's MEDIUMTEXT data type, which stores up to 16,777,215 characters, more than enough for our purposes.