# Retail Web Scraper (Khaadi, Sapphire & Bareeze)

A Python web scraping and data serialization project built using `requests`, `BeautifulSoup4`, and `pandas`. This pipeline extracts product catalogs across **Unstitched** and **Stitched** categories from three major Pakistani retail websites, filters items priced under **Rs. 5,000**, and exports both full and filtered datasets into **CSV** and **JSON** formats.

## Websites Scraped
1. **Khaadi** ([pk.khaadi.com](https://pk.khaadi.com/)) — Fabrics (Unstitched) & Ready-to-Wear (Stitched)
2. **Sapphire** ([pk.sapphireonline.pk](https://pk.sapphireonline.pk/)) — New-In Unstitched & Ready-to-Wear (Stitched)
3. **Bareeze** ([bareeze.com](https://www.bareeze.com/sale)) — Unstitched Sale Collection

## Repository Contents
- [retail_price_scraper.ipynb](retail_price_scraper.ipynb) — Complete, documented 3-cell Jupyter Notebook
- [all_scraped_products.csv](all_scraped_products.csv) & [all_scraped_products.json](all_scraped_products.json) — Complete dataset of all scraped products (88 items)
- [products_under_5000.csv](products_under_5000.csv) & [products_under_5000.json](products_under_5000.json) — Filtered dataset of products priced under Rs. 5,000
- [requirements.txt](requirements.txt) — Python library dependencies

## Tech Stack
- **Python 3**
- **Requests** & **BeautifulSoup4** (HTML retrieval and DOM tag/class extraction)
- **Pandas** (Data filtering, grouping, and CSV/JSON serialization)
