# Retail Sales & Supply Chain Analysis

A PostgreSQL and Python analysis workspace for exploring retail sales, profitability, discounts, and fulfillment timing. The repository establishes a reporting foundation for future demand forecasting and replenishment analysis.

## Business questions

- Which regions and product categories contribute sales and profit?
- How do discounts relate to margins?
- How long do orders take to ship?
- Which measures should feed a BI overview and detailed operational report?

## Implemented components

| File | Responsibility |
| --- | --- |
| [db/connect.py](db/connect.py) | Build a SQLAlchemy PostgreSQL connection from local settings |
| [load_data.py](load_data.py) | Read an existing `superstore` table into pandas and print a preview |
| [eda.ipynb](eda.ipynb) | Explore the database-backed dataset |
| [SQL views](sql/views%20for%20bi.sql) | Overview totals and order-level reporting fields |
| [validate/](validate/) | Validation workspace |

The overview SQL summarizes sales, profit, average discount, and calculated cost. The detailed query exposes product, customer, geography, shipping, and order measures.

## Setup

```bash
git clone https://github.com/AntBap23/Retail-Demand-Forecasting-and-Supply-Chain-insights.git
cd Retail-Demand-Forecasting-and-Supply-Chain-insights
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Prepare a PostgreSQL database with the `superstore` table. The current connection module uses `localhost:5432` and these local `.env` values:

```env
DB_USER=your_user
DB_PASS=your_password
DB_NAME=your_database
```

`DB_PASS` is the variable read by the code. Host and port are currently hardcoded in the connection module.

```bash
python load_data.py
```

Review the SQL file before executing its statements; it is working analysis SQL and may need statement separators or adjustments for your database. Open `eda.ipynb` in a Jupyter-capable editor for exploration.

## Current scope

The committed implementation reads and analyzes an existing database table. It does not currently provide a raw-data ingestion pipeline, a trained forecasting model, a Power BI report file, or validated EOQ/reorder recommendations.

Forecasting, replenishment scenarios, and a published dashboard are extension opportunities. No realized inventory savings or live-data capability is claimed.

## License

[MIT](LICENSE).
