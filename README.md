# Amazon Web Scraper & Product Viewer

A Python web scraping pipeline built with **Playwright** and **Bright Data Scraping Browser (CDP)** that collects Amazon product listings across search result pages, stores structured output in JSON, and pairs with a lightweight HTML/CSS/JavaScript viewer.

## Features

- Connects to a remote Chromium instance via Bright Data's Chrome DevTools Protocol (`connect_over_cdp`).
- Iterates through Amazon search result pages (`pages 1–5` for `keyboard` queries by default).
- Resolves redirected Amazon tracking URLs (`extract_url`) into clean canonical product links.
- Extracts for each product:
  - `title` — Product name (`#productTitle`)
  - `url` — Clean Amazon product link
  - `img_source` — Main product image URL (`#imgTagWrapperId > img`)
  - `fee` — Displayed price (`.priceToPay > .a-offscreen`)
  - `rating` — Customer rating (`#acrPopover`)
- Exports results to `scraped_data.json` for display in the web frontend.

## Project Structure

```text
amazon-web-scrap-ng/
├── main.py             # Playwright + Bright Data CDP scraper script
├── index.html          # Frontend gallery page
├── script.js           # Fetches scraped_data.json and renders product cards
├── style.css           # Card layout styling
└── scraped_data.json   # Output JSON populated by main.py
```

## Setup & Usage

### Prerequisites
- Python 3.8+
- A [Bright Data](https://brightdata.com/) Scraping Browser WebSocket endpoint (`SBR_WS_CDP`)

### 1. Clone and Install

```bash
git clone https://github.com/wvwt9I0J/amazon-web-scrap-ng.git
cd amazon-web-scrap-ng
pip install playwright
```

### 2. Add Your Bright Data Endpoint

Open `main.py` and replace the placeholder with your Scraping Browser CDP WebSocket URL:

```python
SBR_WS_CDP = "wss://brd-customer-XXXX-zone-scraping_browser:PASSWORD@brd.superproxy.io:9222"
```

### 3. Run the Scraper

```bash
python main.py
```

### 4. View Scraped Results

Because `script.js` loads `scraped_data.json` via `fetch()`, serve the folder with a local HTTP server instead of opening `index.html` directly over `file://`:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

> **Note:** Check `index.html` script tag (`script.js`) and DOM selectors if Amazon updates its page markup. Always respect target website terms of service and reasonable request limits.
