# USDA Cold Storage Dashboard

An interactive web dashboard for visualizing USDA NASS Cold Storage report data — monthly end-of-month inventory levels across 107 commodity series (frozen fruit, vegetables, poultry, red meat, dairy, eggs, nuts, and more).

Built with Plotly Dash, designed to be self-hosted and embedded in a Google Sites page.

> This is an independent project built on publicly available data. It is not
> affiliated with or endorsed by the U.S. Department of Agriculture.

**[Live dashboard →](https://sites.google.com/view/ezrabutcher/tools/usda-cold-storage-stocks-dashboard)**

![Dashboard screenshot](docs/screenshot.png)

## Features

- **Line charts and histograms** of cold storage stocks by commodity and sub-series
- **Unit toggle**: Actual / MoM Δ / MoM % / YoY Δ / YoY % / Capacity / Utilization %
- **Date range filter** by month and year
- **Outlier removal** (>3σ from mean)
- **SARIMA forecasting** with 1–12 month horizon, auto-selected order via `pmdarima`
- **Historical fitted values** with 95% confidence intervals
- **CSV download** of currently visible data
- Full coverage of all series in the USDA NASS Cold Storage monthly report

## Data Source

[USDA NASS Quick Stats API](https://quickstats.nass.usda.gov/api) — free API key required (instant signup).

The dashboard pulls data for:
- **Dairy**: Butter, Natural Cheese
- **Frozen Poultry**: Chicken, Turkey, Duck
- **Frozen Red Meat**: Beef, Pork, Veal, Lamb & Mutton
- **Frozen Eggs**
- **Frozen Fruit**: Apples, Apricots, Blackberries, Blueberries, Boysenberries, Cherries, Grapes, Peaches, Raspberries, Strawberries, and more
- **Frozen Juice Concentrate**: Orange
- **Frozen Vegetables**: Asparagus, Beans, Broccoli, Brussels Sprouts, Carrots, Cauliflower, Sweet Corn, Okra, Onions, Peas, Spinach, Squash, Southern Greens, and more
- **Frozen Potatoes**: French Fries, Other
- **Nuts**: Pecans (shelled and in-shell)

Data credit: U.S. Department of Agriculture, National Agricultural Statistics
Service, *Cold Storage* data product.

## Setup

### Prerequisites

- Python 3.9–3.12 (the pinned `numpy<2` rules out both ends: no 3.8 wheel for numpy 1.26, no numpy 1.x wheel at all for 3.13)
- A free NASS Quick Stats API key from [quickstats.nass.usda.gov/api](https://quickstats.nass.usda.gov/api)

### Install

```bash
git clone https://github.com/ezra-butcher/cold-storage-viz.git
cd cold-storage-viz
pip install -r requirements.txt
```

### Configure

Create a `.env` file in the project root:

```
NASS_API_KEY=your_api_key_here
```

### Run

```bash
# Fetch data, fit forecasts, and start the app
bash run.sh
```

Or run each step individually:

```bash
python fetch_data.py       # ~2 min — pulls all series from the NASS API
python fit_forecasts.py    # ~50 min — fits SARIMA models for all 107 series
python app.py              # starts the Dash app on http://localhost:8050
```

> **Note:** `fit_forecasts.py` uses `pmdarima.auto_arima` with a bounded stepwise search (p,q ∈ {0,1,2,3}, d ∈ {0,1}, P,Q,D ∈ {0,1}, m=12). Runtime is roughly 50 minutes for all 107 series on a modern laptop. Run it once; re-run monthly when new data is released.

## Deployment (Docker + systemd + Tailscale)

The included `Dockerfile` and `cold-storage-viz.service` are set up for self-hosting on a home server with public access via [Tailscale Funnel](https://tailscale.com/kb/1223/funnel).

### Build and run with Docker

```bash
docker build -t cold-storage-viz .

# One-time (and after each monthly release): fetch data and fit forecasts into ./data
docker run --rm --env-file .env -v "$(pwd)/data:/app/data" cold-storage-viz python fetch_data.py
docker run --rm -v "$(pwd)/data:/app/data" cold-storage-viz python fit_forecasts.py

# Run the app — no API key needed, it only reads ./data
docker run -d \
  --name cold-storage-viz \
  -p 127.0.0.1:8050:8050 \
  -v "$(pwd)/data:/app/data" \
  cold-storage-viz
```

> **Podman users:** local images are fully qualified — reference the image as
> `localhost/cold-storage-viz:latest` and pass `--pull=never`.

### systemd service

The unit file hardcodes the repo path (`/home/user/cold-storage-viz`)
and `User=user` — edit both to match your machine, then:

```bash
sudo cp cold-storage-viz.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now cold-storage-viz
```

### Data refresh

NASS publishes the Cold Storage report around the 23rd–25th of each month, but the
exact day moves, and Quick Stats is updated some hours after the PDF. Rather than
guess a date, a cron job polls daily:

```bash
# Example crontab entry — 5am every day
0 5 * * * /path/to/cold-storage-viz/refresh_data.sh
```

Each run re-fetches the data (about 2 minutes). Only when the data has changed
does it re-fit the forecasts (about 50 minutes) and restart the service, so a late
release, or a run missed during an outage, is picked up the next morning. A fit
that fails is retried on the next run. Output is logged to `~/logs/`.

The final `systemctl restart` step needs passwordless sudo scoped to that one
command (a one-line file in `/etc/sudoers.d/`) to run unattended.

### Embedding in Google Sites

1. Expose the app publicly via Tailscale Funnel
2. In Google Sites: **Insert → Embed → By URL** → paste the Funnel URL
3. All filter state is managed in Dash callbacks (not URL query params), which is required for Google Sites embedding

## Project Structure

```
cold-storage-viz/
├── app.py              # Dash application
├── fetch_data.py       # NASS API data pull
├── fit_forecasts.py    # SARIMA model fitting
├── run.sh              # Sequential runner: fetch → fit → serve
├── refresh_data.sh     # Monthly cron refresh script
├── Dockerfile
├── cold-storage-viz.service  # systemd unit file
├── requirements.txt
├── docs/
│   └── screenshot.png
└── data/               # Generated — not committed
    ├── cold_storage.parquet
    ├── forecasts.parquet
    └── fitted.parquet
```

## Credits

Claude Sonnet 4.6, Claude Fable 5, and Claude Sonnet 5.5 were used in the development of this tool.

## License

MIT
