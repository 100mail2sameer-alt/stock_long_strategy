# Portfolio Strategy Analyser

A Streamlit dashboard to analyze merged trade report CSVs, showing equity curve, drawdowns, win rate, risk-reward, and monthly/yearly summaries.

## Requirements

- Python 3.9+

## Setup

```bash
pip install -r requirements.txt
```

## Run

```bash
streamlit run app.py
```

## Input CSV format

Your CSV files must include these columns:

- `Entry Date`
- `P/L`

Optional columns are preserved in the trade log; `Trade #` is hidden if present.