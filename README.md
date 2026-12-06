# PricePulse – Web Scraper & Product Price Intelligence Platform

## 1. Project Overview
**PricePulse** is a modular Python/Flask web application that tracks e-commerce product prices from supported websites, stores timestamped historical price records, visualizes price trends with interactive charts, runs automated background price checks, and triggers target-price or price-drop alerts.

## 2. Problem Statement
Online product prices fluctuate frequently, making manual tracking tedious and error-prone. PricePulse automates price extraction, normalizes multi-currency data, preserves historical snapshots, and alerts users when prices drop below configured thresholds.

## 3. Project Objectives
- Scrape and normalize product data from multiple supported websites using a modular adapter pattern.
- Retain every historical price check without overwriting past records.
- Calculate accurate `Decimal`-based price changes, percentage deltas, and min/max/average statistics.
- Provide a modern, responsive SaaS dashboard with Chart.js visualizations and CSV export.
- Operate exclusively using open-source libraries and free-tier-compatible infrastructure.

## 4. Features
- **Modular Scraping Engine**: `BaseScraper` + `ScraperFactory` with adapters for `books.toscrape.com` and `webscraper.io/test-sites/e-commerce/*`.
- **Data Cleaning & Validation**: `Decimal` price parsing (`GBP`, `USD`, `EUR`, `INR`, `JPY`), HTML entity unescaping, availability normalization, canonical URL deduplication, and SSRF protection.
- **Historical Price Tracking**: Appends timestamped `PriceHistory` records and computes current, previous, lowest, highest, and average prices.
- **Automated Price Monitoring**: `APScheduler` background job runs configurable interval checks across active products with `max_instances=1` overlap protection.
- **Price Alerts**: Supports `target_price` and `price_drop` alerts with duplicate-trigger prevention and one-click reset.
- **CSV Export**: Export all tracked products or individual product price history via `/api/products/export.csv` and `/api/products/<id>/export.csv`.

## 5. Technology Stack
- **Backend**: Python 3.13, Flask 3.1, Flask-SQLAlchemy 3.1, Requests, BeautifulSoup4, Pandas, APScheduler
- **Frontend**: HTML5, CSS3, Bootstrap 5.3, JavaScript (ES6+), Chart.js 4.4
- **Database**: SQLite (local development) / PostgreSQL (production via `DATABASE_URL`)
- **Testing**: Pytest + Flask test client

## 6. Architecture
- `app/scraper/`: HTTP fetcher with retry/backoff, `BaseScraper`, `ScraperFactory`, and site-specific adapters.
- `app/utils/`: Price/currency parser, SSRF-safe URL validator, normalization helpers.
- `app/database/`: SQLAlchemy models (`Product`, `PriceHistory`, `PriceAlert`, `ScrapeLog`) and repository layer.
- `app/services/`: `ProductService`, `PriceService`, `AlertService`, and `comparison_service`.
- `app/routes/`: `main_routes`, `dashboard_routes`, `product_routes`, `alert_routes`.
- `app/scheduler/`: APScheduler background job (`run_scheduled_price_check`).

## 7. Folder Structure
```text
PricePulse/
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── database/
│   ├── routes/
│   ├── scheduler/
│   ├── scraper/sites/
│   ├── services/
│   ├── static/
│   ├── templates/
│   └── utils/
├── scripts/
│   ├── initialize_db.py
│   ├── scrape_books_sample.py
│   └── seed_demo_data.py
├── tests/
├── .env.example
├── .gitignore
├── LICENSE
├── Procfile
├── PROJECT_STATUS.md
├── README.md
├── render.yaml
└── requirements.txt
```

## 8. Installation & Environment Setup
```powershell
git clone <your-repo-url>
cd PricePulse
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

## 9. Database Setup
```powershell
python -m scripts.initialize_db
# Optional: seed demonstration history
python -m scripts.seed_demo_data
```

## 10. How to Run
```powershell
python run.py
```
Open `http://127.0.0.1:5000` in your browser.

## 11. How to Use the Scraper
- **Web UI**: Go to `/products` or `/dashboard`, paste a supported product URL (e.g., `https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html` or `https://webscraper.io/test-sites/e-commerce/static/product/37`), optionally set a target price, and click **Add Product**.
- **Standalone CLI**:
```powershell
python -m scripts.scrape_books_sample --max-pages 2 --output instance/books_sample.csv
```

## 12. API Documentation
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Health check |
| `GET` | `/api/dashboard` | Dashboard stats, products, logs, and triggered alerts |
| `POST` | `/api/scrape-all` | Trigger manual scrape for all active products |
| `GET` | `/api/products` | List tracked products with metrics |
| `POST` | `/api/products` | Add & scrape product (`{"url": "...", "target_price": "45.00"}`) |
| `GET` | `/api/products/<id>` | Product metrics, price history, and alerts |
| `POST` | `/api/products/<id>/scrape` | Scrape a single product immediately |
| `PATCH` | `/api/products/<id>/toggle` | Activate or pause product tracking |
| `DELETE` | `/api/products/<id>` | Remove product and cascade history/alerts |
| `GET` | `/api/products/export.csv` | Export all products to CSV |
| `GET` | `/api/products/<id>/export.csv` | Export product price history to CSV |
| `GET` | `/api/alerts` | List all alerts |
| `POST` | `/api/alerts` | Create price alert |
| `POST` | `/api/alerts/<id>/reset` | Reset a triggered alert |
| `DELETE` | `/api/alerts/<id>` | Delete alert |

## 13. Testing Instructions
```powershell
.\venv\Scripts\python.exe -m pytest -v
```

## 14. Deployment Instructions (Free-Tier)
1. Push repository to GitHub.
2. Provision a free PostgreSQL database (e.g., Neon or Supabase free tier) and copy its `DATABASE_URL` (`postgresql://...`). Never rely on an ephemeral PaaS filesystem for SQLite persistence.
3. Deploy to a free-tier Python web host (e.g., Render Free Web Service using `render.yaml` / `Procfile` with `--workers 1` to avoid duplicate APScheduler instances).
4. Set environment variables: `FLASK_ENV=production`, `SECRET_KEY=<random-string>`, `DATABASE_URL=<postgres-url>`.

## 15. Limitations & Future Enhancements
- **Free-Tier Sleep**: Free PaaS web services sleep after inactivity, pausing in-process APScheduler jobs. Use an external free cron service (e.g., cron-job.org) calling `POST /api/scrape-all` or run locally for continuous scheduling.
- **Supported Sites**: Only explicitly implemented adapters are supported; arbitrary e-commerce sites are rejected by design.
- **Future Enhancements**: Optional free SMTP email notifications, user authentication, and Playwright adapter for permitted JS-rendered sites.
