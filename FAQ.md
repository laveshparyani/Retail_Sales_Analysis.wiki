# FAQ

**What is this project?**
An interactive retail sales analytics dashboard built with Python and Dash. It was made as a learning-focused assignment for a startup.

**What technologies does it use?**
Python, Dash, Plotly, pandas, Dash Bootstrap Components, and gunicorn for production.

**Where does the data come from?**
A bundled sample dataset in the `data/` folder (`customers.csv`, `products.csv`, `sales_data.xlsx`). No database is required. See [How It Works](How-It-Works).

**Is the data real?**
No. The sales figures are a small sample, and the customers/products are illustrative sample records used so the dashboard has something to show.

**Why not CodeQL... oh wait, it has CodeQL?**
Yes. Python is supported by GitHub CodeQL, so the repository runs CodeQL code scanning on every push (0 open alerts).

**How is it hosted?**
On Render's free tier as a web service, auto-deploying from GitHub on every push to `main`. The first request after inactivity may take up to ~50 seconds to wake the instance.

**Can I run it locally?**
Yes: `pip install -r requirements.txt` then `python src/app.py`, and open `http://localhost:8050`.

**What is the license?**
[MIT](https://github.com/laveshparyani/Retail_Sales_Analysis/blob/main/LICENSE).
