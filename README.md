# Nigeria Macro Tracker: Automated Economic Stress Index

Nigeria Macro Tracker pulls Nigerian macroeconomic indicators from the Central Bank of Nigeria, the World Bank and market data every week, standardises them, and combines them into a single 0-100 Economic Stress Index that feeds a Power BI dashboard published through Microsoft Fabric. The pipeline runs unattended on GitHub Actions and commits fresh data back to this repository.

**Role focus:** Data Engineering, BI | **Stack:** Python, pandas, requests, yfinance, GitHub Actions, Power BI, Microsoft Fabric

![Economic Stress Index history](docs/assets/stress-index-history.png)

## Key results

| What | Result |
|---|---|
| Automation | 40 unattended weekly refreshes since March 2026 (GitHub Actions, every Monday 06:00 UTC) |
| Coverage | 7 indicators from 3 sources, about 3,000 observations, some series back to 1996 |
| Index | 6 weighted indicators combined into one 0-100 score with GREEN, AMBER and RED bands |
| Latest reading | **49.47, AMBER** (December 2026), down from a peak of 79.40 (RED) in November 2024; low of 29.55 in October 2018 |
| Delivery | Power BI dashboard published through Microsoft Fabric ([live link](https://app.powerbi.com/links/6r1cIiVavp?ctid=72ca12ad-1c5b-400e-a56e-de2f46920121&pbi_source=linkShare)) |

The latest score is always the last row of [`data/processed/stress_index.csv`](data/processed/stress_index.csv), refreshed every Monday; the chart above is a December 2026 snapshot. The index is a monitoring tool built with fixed, documented rules, not an official or forecasting measure.

## The problem

Nigeria's economic conditions are reported across separate sources, release calendars and units: a daily exchange rate, monthly inflation, a policy rate that moves a few times a year, annual GDP and remittances. Reading them side by side does not tell you whether conditions overall are getting better or worse. This project answers one question in one number: how stressed is the Nigerian macro environment right now, and what is driving it?

## Architecture

```text
CBN APIs (FX, reserves, inflation, MPR)   World Bank API (GDP, remittances)   Yahoo Finance (Brent)
                 \                                   |                                  /
                  +---------------- scripts/fetch_data.py (weekly) -------------------+
                                                     |
                                   data/raw/  (dated backup per run)
                                   data/processed/macro_indicators.csv
                                                     |
                                       scripts/stress_index.py
                                                     |
                     data/processed/normalised_scores.csv, stress_index.csv
                                                     |
                         Power BI model (dashboard/*.pbix) -> Microsoft Fabric
```

GitHub Actions (`.github/workflows/update_data.yml`) runs both scripts on a schedule or on demand, then commits the new files back to `main`.

## Data pipeline

| Indicator | Source | Frequency |
|---|---|---|
| NGN/USD exchange rate | CBN | Daily |
| External reserves | CBN | Daily |
| Inflation rate (YoY) | CBN | Monthly |
| Monetary Policy Rate | CBN | Per MPC meeting |
| Brent crude price | Yahoo Finance | Weekly |
| GDP growth rate | World Bank | Annual |
| Remittance inflows | World Bank | Annual |

- Every run writes a dated raw snapshot to `data/raw/` so any past state can be rebuilt.
- Processed data is stored in long format (`date`, `value`, `indicator`) so new indicators can be added without schema changes.
- Requests use timeouts and per-source handling so one failing source does not stop the rest of the refresh.

## Methodology

Each indicator is resampled to month-end and normalised to 0-1 with **fixed historical bounds** (for example, NGN/USD between 85 and 1,650), so the score is comparable over time and does not shift when new data arrives. Indicators where a higher value means less stress (oil price, reserves, remittances) are inverted. Values outside the bounds are capped.

| Indicator | Weight | Direction |
|---|---:|---|
| NGN/USD exchange rate | 25% | Higher = more stress |
| Inflation rate (YoY) | 25% | Higher = more stress |
| Brent crude price | 20% | Higher = less stress |
| External reserves | 15% | Higher = less stress |
| Monetary Policy Rate | 10% | Higher = more stress |
| Remittance inflows | 5% | Higher = less stress |

The weighted sum is scaled to 0-100 and banded as **GREEN** (0-33, low stress), **AMBER** (34-66, elevated) and **RED** (67-100, high stress). Each month also stores every indicator's contribution in points, so the dashboard can show what moved the score. GDP growth is tracked for context but is not weighted, because annual data is too slow for a weekly index.

## Dashboard

The Power BI report (`dashboard/nigeria-macro-tracker.pbix`) shows the current score and band, the index history, indicator trends and a contribution breakdown. It is published to Microsoft Fabric so it can be viewed without Power BI Desktop: [open the live dashboard](https://app.powerbi.com/links/6r1cIiVavp?ctid=72ca12ad-1c5b-400e-a56e-de2f46920121&pbi_source=linkShare).

## How to run

```powershell
git clone https://github.com/Elijjjaaaahhhhh/nigeria-macro-tracker.git
cd nigeria-macro-tracker
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python scripts/fetch_data.py
python scripts/stress_index.py
```

Open `dashboard/nigeria-macro-tracker.pbix` in Power BI Desktop and refresh to load the new CSVs. To trigger the automated run manually, use **Actions > Weekly Data Update > Run workflow**.

## Project structure

```text
nigeria-macro-tracker/
|-- .github/workflows/update_data.yml   # weekly schedule and auto-commit
|-- scripts/
|   |-- fetch_data.py                   # source extraction and cleaning
|   `-- stress_index.py                 # normalisation, weighting, banding
|-- data/
|   |-- raw/                            # dated snapshot per run
|   `-- processed/                      # model-ready CSVs for Power BI
|-- dashboard/nigeria-macro-tracker.pbix
`-- docs/assets/                        # README images
```

## Limitations

- Weights and bounds are judgement-based and documented in `scripts/stress_index.py`; they are not statistically fitted.
- World Bank series are annual, so remittances change the score only once a year.
- CBN endpoints are public but not documented for programmatic use; a format change can break a source until the parser is updated.
- The index describes current conditions. It does not forecast them.

## About the author

Built by **Chidera Elijah Ibeh**, a Business Intelligence Analyst in Lagos working across SQL, Python, Power BI and Microsoft Fabric.

| Certification | Earned | Credential |
|---|---|---|
| Microsoft Certified: Fabric Data Engineer Associate (DP-700) | December 2026 | [Verify](https://learn.microsoft.com/en-us/users/elijahibeh-1354/credentials/certification/fabric-data-engineer-associate?tab=credentials-tab) |
| Microsoft Certified: Fabric Analytics Engineer Associate (DP-600) | November 2026 | [Verify](https://learn.microsoft.com/en-us/users/elijahibeh-1354/credentials/certification/fabric-analytics-engineer-associate?tab=credentials-tab) |
| Microsoft Certified: Machine Learning Operations Engineer Associate (AI-300) | October 2026 | [Verify](https://learn.microsoft.com/en-us/users/elijahibeh-1354/credentials/certification/operationalizing-machine-learning-and-generative-ai-solutions?tab=credentials-tab) |

[Portfolio](https://chidera-portfolio-rose.vercel.app/) | [LinkedIn](https://www.linkedin.com/in/elijah-ibeh) | [GitHub](https://github.com/Elijjjaaaahhhhh)
