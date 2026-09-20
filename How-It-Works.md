# How It Works

## Overview

The dashboard is a single-page **Dash** app (`src/app.py`). It loads data, builds Plotly figures, and updates them through callbacks when you change the filters.

## Data flow

1. **Load** - `connect_to_database()` reads three files from the `data/` folder:
   - `customers.csv` - `CustomerID`, `CustomerName`, `Location`
   - `products.csv` - `ProductID`, `ProductName`, `Category`, `Price`
   - `sales_data.xlsx` - `Date`, `CustomerID`, `ProductID`, `QuantitySold`
2. **Validate** - sales rows that reference unknown customers or products are dropped.
3. **Merge** - sales are joined to customers and products into one table.
4. **Visualise** - revenue, KPIs, and charts (sales trend, sales by location, sales by category, customer purchase patterns) are computed and rendered.

## Why file-based data?

The project was originally written to read customers and products from a local **SQL Server** database and sales from Excel. A local database cannot be reached from a cloud host, so the reference data was moved into small CSV files committed to the repo. The app now runs the same way locally and in production, with no database to configure.

## Hosting

- Hosted on **Render** as a free web service.
- Served in production by **gunicorn** (`gunicorn src.app:server`), using the Flask server exposed by Dash.
- **Auto-deploys** on every push to `main` (configuration in `render.yaml`).

## Local development

```bash
pip install -r requirements.txt
python src/app.py
# open http://localhost:8050
```
