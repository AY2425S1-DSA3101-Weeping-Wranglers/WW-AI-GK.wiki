# Automation of retrieving SEC 10‐K filings
We automated the process of retrieving SEC 10-K filings from the U.S. Securities and Exchange Commission’s (SEC) EDGAR database. By utilizing company stock tickers, we mapped each ticker to its corresponding Central Index Key (CIK) and subsequently constructed URLs that allow the user to access the latest filings from a particular company.
### Purpose
This automation tool is useful for analysts, investors, or researchers who need to gather financial or regulatory information from public companies. The system reduces the manual effort needed to look up and download filings, enabling streamlined access to critical data, including annual reports, quarterly reports, and other official filings from companies registered with the SEC.
### Key Features
* Stock Ticker to CIK Mapping: Uses a CSV file to map stock ticker symbols (e.g., AAPL for Apple) to the company’s CIK.
* Automated Retrieval: Sends HTTP requests to the SEC’s database to fetch recent filings, parsing data based on form type (e.g., 10-K, 8-K).
* Data Parsing: Extracts relevant data from the filings and constructs a downloadable URL for direct access.
### Example Workflow
* The script reads a list of stock tickers from a file.
* Each ticker is mapped to its CIK.
* The script makes requests to retrieve the latest filings for each company.
* It identifies filings based on the specified form type (e.g., 10-K) and provides URLs for downloading the documents.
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