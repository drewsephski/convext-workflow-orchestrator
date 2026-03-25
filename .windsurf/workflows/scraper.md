---
description: Expert web scraping workflow with Python libraries and advanced tools
---

## Web Scraping Workflow

1. **Setup Scraping Environment**
   Install required dependencies:
   ```bash
   # Core scraping libraries
   bun add beautifulsoup4 selenium playwright scrapy requests
   
   # Data processing
   bun add pandas numpy lxml html5lib
   
   # Storage
   bun add sqlalchemy psycopg2-binary
   ```

2. **Choose Scraping Strategy**

### Static Scraping (BeautifulSoup)
   ```python
   # scraper/static_scraper.py
   from bs4 import BeautifulSoup
   import requests
   from urllib.parse import urljoin
   import time
   import json

   class StaticScraper:
       def __init__(self, base_url: str):
           self.base_url = base_url
           self.session = requests.Session()
           self.session.headers.update({
               'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
           })

       def scrape_page(self, url: str) -> dict:
           response = self.session.get(url, timeout=10)
           response.raise_for_status()
           
           soup = BeautifulSoup(response.content, 'html.parser')
           
           data = {
               'url': url,
               'title': soup.find('title').get_text() if soup.find('title') else '',
               'content': soup.find('main').get_text() if soup.find('main') else '',
               'timestamp': time.time()
           }
           
           time.sleep(1)  # Rate limiting
           return data

       def scrape_site(self, max_pages: int = 10):
           results = []
           for page_num in range(1, max_pages + 1):
               url = f"{self.base_url}/page/{page_num}"
               try:
                   data = self.scrape_page(url)
                   results.append(data)
                   print(f"Scraped page {page_num}")
               except Exception as e:
                   print(f"Error scraping page {page_num}: {e}")
                   continue
           
           return results
   ```

### Dynamic Scraping (Selenium)
   ```python
   # scraper/dynamic_scraper.py
   from selenium import webdriver
   from selenium.webdriver.common.by import By
   from selenium.webdriver.support.ui import WebDriverWait
   from selenium.webdriver.support import expected_conditions as EC
   import time
   import json

   class DynamicScraper:
       def __init__(self, headless: bool = True):
           options = webdriver.ChromeOptions()
           if headless:
               options.add_argument('--headless')
           options.add_argument('--no-sandbox')
           options.add_argument('--disable-dev-shm-usage')
           
           self.driver = webdriver.Chrome(options=options)
           self.wait = WebDriverWait(self.driver, 10)

       def scrape_dynamic_content(self, url: str):
           self.driver.get(url)
           
           # Wait for dynamic content to load
           self.wait.until(
               EC.presence_of_element_located((By.CSS_SELECTOR, ".dynamic-content"))
           )
           
           # Scroll to load more content
           last_height = self.driver.execute_script("return document.body.scrollHeight")
           while True:
               self.driver.execute_script("window.scrollTo(0, document.body.scrollHeight);")
               time.sleep(2)
               new_height = self.driver.execute_script("return document.body.scrollHeight")
               if new_height == last_height:
                   break
               last_height = new_height
           
           # Extract data
           elements = self.driver.find_elements(By.CSS_SELECTOR, ".item-card")
           data = []
           for element in elements:
               data.append({
                   'title': element.find_element(By.CSS_SELECTOR, ".title").text,
                   'price': element.find_element(By.CSS_SELECTOR, ".price").text,
                   'description': element.find_element(By.CSS_SELECTOR, ".description").text
               })
           
           return data

       def close(self):
           self.driver.quit()
   ```

### Scalable Scraping (Scrapy)
   ```python
   # scraper/scrapy_spider.py
   import scrapy
   from scrapy.spiders import CrawlSpider, Rule
   from scrapy.linkextractors import LinkExtractor

   class ProductSpider(CrawlSpider):
       name = 'products'
       allowed_domains = ['example.com']
       start_urls = ['https://example.com/products']
       
       rules = (
           Rule(LinkExtractor(allow=(), restrict_xpaths=('//div[@class="product"]')),
           Rule(LinkExtractor(allow=(), restrict_xpaths=('//a[@class="next-page"]')),
       )
       
       def parse(self, response):
           self.logger.info(f'Parsed {response.url}')
           
           for product in response.css('.product'):
               yield {
                   'name': product.css('.name::text').get(),
                   'price': product.css('.price::text').get(),
                   'description': product.css('.description::text').get(),
                   'url': response.urljoin(product.css('a::attr(href)').get())
               }
   ```

3. **Data Storage Strategy**
   ```python
   # storage/database.py
   from sqlalchemy import create_engine, Column, Integer, String, Text, DateTime
   from sqlalchemy.ext.declarative import declarative_base
   from sqlalchemy.orm import sessionmaker

   Base = declarative_base()

   class ScrapedData(Base):
       __tablename__ = 'scraped_data'
       
       id = Column(Integer, primary_key=True)
       url = Column(String, unique=True)
       title = Column(String)
       content = Column(Text)
       price = Column(String)
       description = Column(Text)
       scraped_at = Column(DateTime)
       source = Column(String)

   # Database setup
   engine = create_engine('postgresql://user:password@localhost/dbname')
   Session = sessionmaker(bind=engine)

   def store_data(data: dict):
       session = Session()
       try:
           item = ScrapedData(**data)
           session.add(item)
           session.commit()
       except Exception as e:
           session.rollback()
           print(f"Error storing data: {e}")
       finally:
           session.close()
   ```

4. **Advanced Techniques**

### Proxy Rotation
   ```python
   # proxy/rotation.py
   import random
   import requests

   class ProxyRotator:
       def __init__(self, proxy_list: list):
           self.proxy_list = proxy_list
           self.current_index = 0

       def get_proxy(self) -> dict:
           proxy = self.proxy_list[self.current_index]
           self.current_index = (self.current_index + 1) % len(self.proxy_list)
           return {
               'http': f"http://{proxy['user']}:{proxy['pass']}@{proxy['host']}:{proxy['port']}",
               'https': f"https://{proxy['user']}:{proxy['pass']}@{proxy['host']}:{proxy['port']}"
           }

       def make_request(self, url: str):
           proxy = self.get_proxy()
           proxies = {
               'http': proxy['http'],
               'https': proxy['https']
           }
           
           return requests.get(url, proxies=proxies, timeout=10)
   ```

### Anti-Detection Measures
   ```python
   # stealth/scraper.py
   import random
   import time

   class StealthScraper:
       def __init__(self):
           self.user_agents = [
               'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
               'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36',
               'Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36'
           ]

       def get_random_headers(self) -> dict:
           return {
               'User-Agent': random.choice(self.user_agents),
               'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8',
               'Accept-Language': 'en-US,en;q=0.5',
               'Accept-Encoding': 'gzip, deflate',
               'DNT': '1',
               'Connection': 'keep-alive',
               'Upgrade-Insecure-Requests': '1'
           }

       def human_like_delay(self):
           # Random delay 2-8 seconds
           delay = random.uniform(2, 8)
           time.sleep(delay)

       def rotate_session(self):
           # Create new session with different headers
           return requests.Session()
   ```

### Data Cleaning Pipeline
   ```python
   # processor/data_cleaner.py
   import re
   import html

   class DataCleaner:
       @staticmethod
       def clean_text(text: str) -> str:
           # Remove HTML tags
           text = re.sub(r'<[^>]+>', '', text)
           # Normalize whitespace
           text = re.sub(r'\s+', ' ', text)
           # Remove special characters
           text = re.sub(r'[^\w\s\-\.]', '', text)
           return text.strip()

       @staticmethod
       def extract_price(text: str) -> float:
           # Extract price from text like "$29.99"
           price_match = re.search(r'\$(\d+\.?\d*)', text)
           if price_match:
               return float(price_match.group(1))
           return None

       @staticmethod
       def standardize_date(date_str: str) -> str:
           # Standardize various date formats
           formats = [
               '%Y-%m-%d',
               '%m/%d/%Y',
               '%d-%m-%Y'
           ]
           
           for fmt in formats:
               try:
                   return datetime.strptime(date_str, fmt).strftime('%Y-%m-%d')
               except ValueError:
                   continue
           return date_str
   ```

5. **Legal and Ethical Considerations**

### Robots.txt Compliance
   ```python
   # robots_checker.py
   import requests
   from urllib.robotparser import RobotFileParser

   def check_robots_txt(url: str, user_agent: str) -> bool:
       robots_url = f"{url}/robots.txt"
       try:
           response = requests.get(robots_url, headers={'User-Agent': user_agent})
           rp = RobotFileParser(response.text)
           
           # Check if scraping is allowed
           return rp.can_fetch(user_agent, url)
       except:
           return True  # Default to allowed if no robots.txt
   ```

### Rate Limiting
   ```python
   # rate_limiter.py
   import time
   from collections import deque

   class RateLimiter:
       def __init__(self, max_requests: int, time_window: int):
           self.max_requests = max_requests
           self.time_window = time_window
           self.requests = deque()

       def can_make_request(self) -> bool:
           current_time = time.time()
           
           # Remove old requests outside time window
           while self.requests and self.requests[0] < current_time - self.time_window:
               self.requests.popleft()
           
           return len(self.requests) < self.max_requests

       def record_request(self):
           self.requests.append(time.time())
   ```

## Deployment and Scaling

### Distributed Scraping
```bash
# docker-compose.yml for scraping cluster
version: '3.8'
services:
  scraper-1:
    build: .
    environment:
      - SCRAPING_TARGET=https://example.com
      - WORKER_ID=1
    volumes:
      - ./data:/app/data
      
  scraper-2:
    build: .
    environment:
      - SCRAPING_TARGET=https://example.com
      - WORKER_ID=2
    volumes:
      - ./data:/app/data
      
  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
```

### Monitoring and Logging
```python
# monitoring/scraper_monitor.py
import logging
import json
from datetime import datetime

class ScraperMonitor:
    def __init__(self, log_file: str):
        self.log_file = log_file
        self.setup_logging()

    def setup_logging(self):
        logging.basicConfig(
            level=logging.INFO,
            format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
            handlers=[
                logging.FileHandler(self.log_file),
                logging.StreamHandler()
            ]
        )

    def log_scraping_session(self, session_id: str, stats: dict):
        log_entry = {
            'timestamp': datetime.now().isoformat(),
            'session_id': session_id,
            'pages_scraped': stats['pages_scraped'],
            'items_found': stats['items_found'],
            'errors': stats['errors'],
            'success_rate': stats['success_rate']
        }
        
        with open(self.log_file, 'a') as f:
            f.write(json.dumps(log_entry) + '\n')

    def generate_report(self, start_date: datetime, end_date: datetime):
        # Generate scraping performance report
        pass
```

## Best Practices

### Technical Best Practices
- **Respect robots.txt** and rate limits
- **Use appropriate delays** between requests
- **Rotate user agents** and IP addresses
- **Handle errors gracefully** and implement retry logic
- **Store data efficiently** with proper indexing
- **Monitor performance** and adjust accordingly

### Legal Best Practices
- **Check terms of service** before scraping
- **Only scrape public data** 
- **Identify yourself** in User-Agent
- **Provide opt-out mechanisms**
- **Consider data privacy** regulations

### Performance Optimization
- **Use asynchronous requests** for concurrent scraping
- **Implement caching** to avoid duplicate requests
- **Choose right tools** for the job complexity
- **Monitor resource usage** and optimize accordingly
