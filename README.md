# Shopify Buyers & Merchants — NLP Analysis

This project explores what **Shopify merchants** and **buyers** talk about online, and how they feel about key issues, using Reddit discussions as a dataset.

## What’s Inside
- **Data (`/data`)**
  - `shopify_merchants.csv` — scraped Reddit posts about merchants
  - `shopify_buyers.csv` — scraped Reddit posts about buyers
- **Analysis Notebooks**
  - `Reddit_ShopifyMerchants_NLP.ipynb` → full analysis of merchant discussions
  - `Reddit_ShopifyBuyers_NLP.ipynb` → full analysis of buyer discussions
- **Scrapers**
  - `scrape_reddit_ShopifyMerchants.py` — script used to scrape merchant posts
  - `scrape_reddit_ShopifyBuyer.py` — script used to scrape buyer posts

## Methods
- Scraping Reddit posts (PRAW API)  
- Text preprocessing (cleaning, emoji handling, abbreviation expansion)  
- Sentiment analysis:
  - VADER (rule-based, fast)  
  - Optional LLM (GPT-4o-mini) for nuanced classification  
- Theme classification:
  - **Merchants:** shipping, ads, payments, apps, store setup, support, competition  
  - **Buyers:** shipping, product quality, service, checkout, price/value  

## Key Findings
- Merchants are **optimistic** about *apps/integrations* and *store setup*, but **frustrated** with *payments* and *ads*.  
- Buyers are **positive** on *shipping* and *price/value*, but **negative** on *customer service* and *product quality*.  

## How to View
- Open the notebooks directly on GitHub:
  - [Merchant Analysis Notebook](Reddit_ShopifyMerchants_NLP.ipynb)  
  - [Buyer Analysis Notebook](Reddit_ShopifyBuyers_NLP.ipynb)  
- Or view with nbviewer for better rendering:
  - Merchants → https://nbviewer.org/github/linhle2809/Buyers-and-Merchants-NLP-Analysis/blob/main/Reddit_ShopifyMerchants_NLP.ipynb  
  - Buyers → https://nbviewer.org/github/linhle2809/Buyers-and-Merchants-NLP-Analysis/blob/main/Reddit_ShopifyBuyers_NLP.ipynb  

## 🛠️ Requirements
Install dependencies:
```bash
pip install -r requirements.txt

