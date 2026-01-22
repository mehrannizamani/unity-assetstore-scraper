# Unity Asset Store Link Scraper

## Overview
This project is a web scraping pipeline that extracts asset detail page URLs from the Unity Asset Store.  
It was developed based on real Upwork job requirements and demonstrates large-scale scraping with pagination and JavaScript-rendered content.

## What It Does
- Loads Unity Asset Store pages using Selenium
- Parses HTML using BeautifulSoup
- Extracts all asset links from each page
- Saves the links into a CSV file

## Features
- Handles deep pagination (hundreds of pages)
- Extracts large number of links in bulk
- Outputs data in CSV format for downstream processing

## Tools Used
- Python
- Selenium
- BeautifulSoup
- CSV

## How to Run
1. Install required packages
2. Run the script:
   ```bash
   python unity_scraper.py
