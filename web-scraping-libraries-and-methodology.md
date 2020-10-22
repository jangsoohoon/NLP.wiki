### Request and BeautifulSoup 
this is the most commonly used python libraries for web scraping.
Request can be accessed at [requests](https://requests.readthedocs.io/en/master/)
and BeautifulSuoup can be accessed at [BeautifulSuoup](https://www.crummy.com/software/BeautifulSoup/)

```
import requests
from bs4 importBautifulSoup
import pandas as pd

url = 'https://webscraper.io/test-sites/e-commerce/allinone/computers/laptops'
request = requests.get(url)
request.text

```

