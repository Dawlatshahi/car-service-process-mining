# Car Service Workshop: Process Mining & Bottleneck Analysis

How does a car service workshop really work, and where does time get lost?
This project turns the workshop's event log into process maps with Python, then measures steps, rework, deviations and bottlenecks.

![Process map of the car service workshop](outputs/figures/portfolio-overview.png)

## Key findings

- **9.83 steps per case** on average (59 events across 6 cases).
- **Rework** (Recheck, Change Part) appears in 3 of 6 cases and adds about **52 minutes**.
- **Bottleneck:** the mechanic phase takes about **135 min per case, ~45% of case time**, and the workload is uneven across mechanics.
- **Variability:** cases take **302.5 min** on average but range from **255 to 390 min**, so customers can't rely on a pick-up time.
- **Deviations:** one case skipped the quality Check, another has no Deliver Car.

## What I did

1. **Cleaned the event log** (6 cases, 59 events, 12 activities, 7 resources) in pandas: fixed timestamps stored as text, sorted events per case, and checked start/end steps, duplicates and missing mandatory steps.
2. **Built process maps**: frequency and performance maps with PM4Py, plus a custom Graphviz map coloured by role, with slow (60+ min) and single-case paths highlighted.
3. **Analysed the process**: steps per case, case duration, rework, deviations and the bottleneck, then proposed improvements and better data collection.

## Recommendations

- Balance work across mechanics.
- Record the repair, parts and estimated time at Examination and order parts early.
- Keep the quality Check mandatory before Invoice.
- Record start and end times for each activity, so work can be separated from waiting.

## Project structure

```
├── notebooks/
│   └── process_mining_analysis.ipynb   # full analysis
├── outputs/figures/                    # process maps created by the notebook
├── data/raw/                           # event log (not included, see below)
├── portfolio.json                      # project summary for my portfolio website
└── requirements.txt
```

## How to run

1. Install Python 3.10+ and [Graphviz](https://graphviz.org/download/) (the system program, e.g. `brew install graphviz`).
2. Install the packages: `pip install -r requirements.txt`
3. Put the event log at `data/raw/EventLog.xlsx`. It is course material and is not included in this repository.
4. Open `notebooks/process_mining_analysis.ipynb` and run all cells.

## Tools

Python · pandas · PM4Py · Graphviz · matplotlib · Jupyter

---

Built for the MSc Data Science course *Business Intelligence* at the University of Nicosia.
