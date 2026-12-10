# San Francisco Grid Stress Test

A resilience model of San Francisco's electricity grid under disaster conditions. The model stresses a representative distribution network — real city geography, published hazard maps, real critical-facility locations — with a major earthquake scenario, then tests which interventions (batteries, resilience-hub microgrids, targeted undergrounding) keep the most people and critical services powered, and which neighborhoods lose power first and for longest.

**Headline findings** *(filled in as results are produced — no placeholder numbers are published)*
- Earthquake scenario, baseline: [customers without power / neighborhoods affected / critical facilities on backup]
- Best single intervention: [intervention] reduced [metric] by [value]
- Equity result: [neighborhoods with longest restoration times vs. vulnerability index]

## Why this project

San Francisco's grid faces compounding risks — seismic, extreme heat, flooding — and resilience planning depends on models that connect hazard intensity to electrical failure to human impact. This project builds that chain end to end, in the open, with reproducible code: hazard layer → component failure probabilities → load-flow and cascading-outage simulation → intervention testing → restoration sequencing.

## What the model does

1. **Network** — a representative SF distribution network built in [pandapower](https://www.pandapower.org/): neighborhood load nodes, feeders, substations, and critical facilities (hospitals, fire stations, designated resilience hubs), with time-series load profiles per neighborhood.
2. **Hazard** — earthquake shaking intensity by neighborhood from published USGS scenario data, mapped to component failure probabilities.
3. **Stress test** — Monte Carlo simulation of component failures; cascading outages computed by re-running load flow after each failure stage; N-1 contingency checks on the intact network for reference.
4. **Interventions** — battery storage at selected substations, solar-plus-storage microgrids at resilience hubs (generation profiles via [pvlib](https://pvlib-python.readthedocs.io/)), and undergrounding of the most failure-prone corridor. Each intervention is scored on customers restored, critical-load coverage, and outage-hours avoided.
5. **Equity overlay** — outage duration crossed with census vulnerability indicators to identify where outages last longest relative to need.
6. **Restoration sequencing** — repair order optimized to maximize critical-load coverage per crew-hour.

## Scenarios

| Scenario | Status |
|---|---|
| Major earthquake (flagship) | In progress |
| Heat dome + wildfire smoke (load spike, solar derate, line derating) | Planned |
| Atmospheric river flooding + sea-level rise (substation inundation) | Planned |
| Transmission cut — city islanded on local generation | Planned |

## Data sources (all public)

- USGS earthquake scenario shaking data
- San Francisco open data (critical facilities, resilience hubs, building energy benchmarking)
- U.S. Census ACS (vulnerability indicators)
- CAISO historical load (load-profile shapes)
- Standard IEEE test-feeder parameters (network structure)

## Honest scope

This is a **demonstration model on a representative network**, not a model of PG&E's actual distribution system — real feeder data is confidential and is not used or claimed here. Geography, hazards, facilities, and load shapes are real; the electrical topology is a standard test structure scaled to San Francisco conditions. Conclusions are about *relative* performance of interventions, not predictions about specific real equipment.

## Repository structure

```
sf-grid-stress-test/
├── README.md                  # this file
├── requirements.txt           # pinned Python environment
├── data/
│   ├── raw/                   # downloaded public data, unmodified (with source notes)
│   └── processed/             # cleaned, model-ready datasets
├── src/
│   ├── network.py             # builds the representative SF network in pandapower
│   ├── hazards.py             # hazard layers -> component failure probabilities
│   ├── simulate.py            # Monte Carlo failure + cascading outage simulation
│   ├── interventions.py       # batteries, microgrids, undergrounding scenarios
│   ├── restoration.py         # restoration sequencing optimization
│   └── equity.py              # vulnerability overlay and outage-duration analysis
├── notebooks/
│   ├── 01_build_network.ipynb         # network construction + base-case load flow
│   ├── 02_earthquake_scenario.ipynb   # flagship stress test
│   ├── 03_interventions.ipynb         # intervention comparison
│   └── 04_restoration_equity.ipynb    # restoration order + equity results
├── app/
│   └── dashboard.py           # interactive map: scenario + intensity slider
├── results/
│   ├── figures/               # maps and charts used in the memo
│   └── memo.md                # one-page findings memo for a non-technical reader
└── tests/
    └── test_network.py        # base-case load flow converges; node/edge counts sane
```

## How to run

```bash
pip install -r requirements.txt
python -m src.network          # build and validate the base network
jupyter lab notebooks/         # run the scenario notebooks in order
streamlit run app/dashboard.py # interactive map
```

## Skills demonstrated

Power systems modeling (load flow, contingency analysis) · probabilistic risk and resilience analysis · time-series load analysis · renewable generation modeling · storage and microgrid sizing · constrained optimization · geospatial analysis · scientific Python (NumPy, pandas, SciPy, pandapower, pvlib) · technical communication for non-engineering audiences.

## Author

Leela Solomon — M.Sc. Civil & Environmental Engineering (Atmosphere/Energy), Stanford; energy and utility modeling at Black & Veatch; founder, SafeHome (geospatial resilience).
