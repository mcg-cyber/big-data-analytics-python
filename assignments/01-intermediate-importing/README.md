Python Data Importing & Web Scraping
A Google Colab notebook exploring practical ways to retrieve, parse, analyze, and visualize data with Python. Created as a learning project while studying data importing and analysis.
What this project covers
1. CSV data analysis — wine quality
- Load white- and red-wine data from the UCI Wine Quality dataset.
- Inspect tables and summary statistics using pandas.
- Filter wines by residual sugar content.
- Visualize and compare distributions using Matplotlib histograms, including density-normalized comparisons.
2. HTML parsing — BeautifulSoup
- Send HTTP requests with Requests.
- Parse a public Wikipedia article using BeautifulSoup.
- Extract page titles, text, hyperlinks, section headings, and paragraphs.
3. JSON and APIs — IMDb TV series
- Retrieve TV-series information from a RapidAPI-hosted IMDb endpoint.
- Convert JSON responses into a pandas DataFrame.
- Explore fields and display ten highly rated TV shows from the API response.
API requirement: The IMDb portion requires your own RapidAPI subscription and API key. Results can change, and access may be rate-limited or plan-dependent.

Run in Google Colab
1. Open Google Colab.
2. Upload the notebook from the notebooks/ directory.
3. Run cells sequentially. Internet access is needed to retrieve the datasets and public web pages.
4. For the RapidAPI section, create a Colab Secret called RAPIDAPI_KEY, enter your key as its value, and enable notebook access.
5. Confirm that the endpoint URL and host match the provider's current Python Requests example.
Example for loading a key without exposing it in source code:
from google.colab import userdata
rapidapi_key = userdata.get('RAPIDAPI_KEY')
Never commit API keys, tokens, downloaded private data, or credential-bearing notebook output. Clear sensitive outputs before publishing. Other users must supply their own key.
Python libraries
- Python 3
- pandas
- NumPy
- Matplotlib
- requests
- beautifulsoup4
These libraries are generally available in Colab; the notebook can also be adapted for a local Python environment.
Data and attribution
- Wine Quality dataset: P. Cortez et al., Modeling wine preferences by data mining from physicochemical properties, Decision Support Systems (2009); distributed through the UCI Machine Learning Repository. Consult UCI for the dataset's current license and citation details.
- HTML example: Wikipedia; page content belongs to its respective contributors and is subject to applicable licenses.
- TV-series information: supplied by an external RapidAPI provider; subject to its terms and availability.
Notes
This project demonstrates data retrieval and transformation techniques for learning purposes. It is not a production scraper or an official IMDb integration. Respect website terms, API limits, and privacy when adapting the examples.
