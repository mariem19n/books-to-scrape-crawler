# 📚 Books to Scrape Crawler

An intelligent Python web crawler that extracts structured book data (title, price, rating, category, description, etc.) from the [**Books to Scrape**](http://books.toscrape.com/) demo website.

Built with **Requests**, **BeautifulSoup**, and **pandas**, this project demonstrates clean, efficient, and polite web scraping practices — including retry logic, progress tracking, and structured CSV/JSON exports.

---

## 🚀 Overview

This notebook automates the crawling of all pages of the “Books to Scrape” website, visiting every book detail page to collect:
- 📖 Title  
- 💰 Price (numeric + raw)  
- ⭐ Rating  
- 🏷️ Category  
- 🧾 Description  
- 🔢 UPC  
- 🔗 Product URL  
- 🟢 Availability  

The results are stored in:
- `books.csv` – for easy analysis or visualization  
- `books.json` – for structured data or API testing  

---

## 🧠 Features

✅ Full-site crawling
✅ Progress bars for pages and books (`tqdm`)  
✅ Automatic retries & polite throttling  
✅ Clean data structure with Python `dataclass`  
✅ Exports to CSV and JSON  

---

## 🧩 Technologies Used

| Library | Purpose |
|----------|----------|
| `requests` | HTTP requests with retry policy |
| `beautifulsoup4` | HTML parsing and data extraction |
| `pandas` | Data handling and export |
| `tqdm` | Progress bars |
| `dataclasses` | Structured book model |
| `re` | Regex for price extraction |

---
📊 Example Output
| title                | category           | price | rating | availability |
| -------------------- | ------------------ | ----- | ------ | ------------ |
| A Light in the Attic | Poetry             | 51.77 | Three  | In stock     |
| Tipping the Velvet   | Historical Fiction | 53.74 | One    | In stock     |
| Soumission           | Fiction            | 50.10 | Four   | In stock     |

💾 Output Files

books.csv – human-readable file for Excel or data analysis.

books.json – machine-readable file for APIs or other apps.
