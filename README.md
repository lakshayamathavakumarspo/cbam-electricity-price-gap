# Did CBAM open a price gap for Western Balkan electricity?

Advanced Python final project (Sciences Po, individual). Evidence from Serbia and Montenegro in 2026, with Bosnia and Herzegovina in the export analysis.

https://github.com/lakshayamathavakumarspo/cbam-electricity-price-gap/blob/main/MATHAVAKUMARLakshaya_PythonFinal/README.txt

## Research question

From 1 January 2026 the EU's Carbon Border Adjustment Mechanism (CBAM, Regulation (EU) 2023/956) charges electricity imports for embedded emissions. For Serbia, Bosnia and Herzegovina and Montenegro, the default emission factors of Implementing Regulation (EU) 2025/2621 imply EUR 76 to 89 per MWh at the 2026 reference price.

- **Q1.** After 1 January 2026, did day-ahead prices in Serbia and Montenegro fall relative to EU zones, compared with EU-only zone pairs?
- **Q2.** Did scheduled exports on EU borders fall relative to the same country's exports on non-EU Balkan borders?

Hypotheses (fixed before estimation, see `docs/design_note.md`): H1 the price gap falls by no more than the default-value cost; H1b EU-border exports fall; H2 (null) no difference from other EU zones.

## Key findings

- Prices rose in every zone in 2026. Serbia (+25%) and Montenegro (+22%) rose less than Hungary, Croatia, Slovenia and Italy South (+43% to +48%).
- Relative to seven EU zones, the price gap fell by EUR 15.2/MWh in Serbia (95% CI -20.4 to -10.0) and EUR 18.2/MWh in Montenegro (-24.6 to -11.7).
- A placebo test does not separate this from regional shocks: Greece falls by EUR 21.5/MWh (permutation p = 0.25 for both treated zones).
- Montenegro shows a pre-trend in 2025 (placebo date +7.7 EUR/MWh); Serbia does not (-1.0).
- Scheduled exports on EU borders fall relative to non-EU borders only for Bosnia and Herzegovina (-33%), and the physical series contradicts this.
- The design is descriptive and correlational. It does not show that CBAM caused the gaps.

## Project structure

The whole project is one self-contained notebook, `project.ipynb`. It defines every function itself (ENTSO-E download, cleaning, analysis and the five figure functions in section 0) and then runs the analysis. All input files sit in the same folder as the notebook and are read by plain name, for example `pd.read_csv("zone_day.csv")`. Figures and result tables are written to `figures/` and `outputs/`, which the notebook creates if they are missing.

```
project.ipynb            the full project with saved outputs (reproduces every number in the report)
zone_day.csv             zone x day prices and controls (notebook input)
border_day.csv           border x day scheduled and physical exports (notebook input)
cleaning_log.csv         row counts after every cleaning step
cbam_scenarios_long.csv  CBAM scenario grid from the earlier pipeline (notebook input)
E_prices_hourly.csv.gz   hourly day-ahead prices (input of the optional cleaning step)
B_flows_hourly.csv.gz    hourly scheduled and physical flows (input of the optional cleaning step)
download_log.csv         URL, time and SHA-256 of every raw ENTSO-E request (no token)
raw_entsoe_controls/     raw XML from the optional download step (not in the repository)
figures/, outputs/       figures (PNG) and result tables (CSV) written by the notebook
report/report.tex        ACM (acmart sigconf) report source; report.pdf is the compiled copy
docs/design_note.md      research design, fixed before estimation
requirements.txt         pinned package versions
```

## Data

| Data | Source | How it was obtained |
|---|---|---|
| Day-ahead prices, 11 zones, hourly, 2019 to 30 Nov 2026 | ENTSO-E Transparency Platform, document A44 | REST API; parsed in the earlier pipeline into `E_prices_hourly.csv.gz` |
| Scheduled exchanges (A09) and physical flows (A11), 17 Balkan borders, hourly | ENTSO-E | same, `B_flows_hourly.csv.gz` |
| Actual load (A65), generation per type (A75), 9 zones, 2023 to Nov 2026 | ENTSO-E | optional download step in the notebook, section 0.1 (72 XML files, about 690 MB, not included) |
| CBAM default factors, certificate price, scenario costs | Implementing Regulations (EU) 2025/2621 and 2026/2498 | extracted from the official PDFs; scenario grid in `cbam_scenarios_long.csv` |

ENTSO-E data were retrieved on 9 and 17 December 2026. `zone_day.csv` and `border_day.csv` are included, so the notebook runs without downloading anything. The earlier collection scripts (Eurostat, ENTSO-E prices and flows, legal parameters, scenario model) belong to a separate dataset project; the hourly files and the scenario grid here are copies of its outputs.

## Installation

Python 3.13 was used. Create a fresh environment and install the pinned packages:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## How to run

Open `project.ipynb` from the project folder and choose Run All, or run:

```bash
jupyter nbconvert --to notebook --execute --inplace project.ipynb
```

Each figure is saved to `figures/` and displayed under the cell that creates it. Tables go to `outputs/`.

**Optional: rebuild the control data from raw ENTSO-E files.** Register for a free ENTSO-E API token, set it with `export ENTSOE_TOKEN=<your token>` (or save it in `~/.entsoe_token`; never commit it), then set `RUN_DOWNLOAD = True` in section 0.1 and `RUN_CLEANING = True` in section 0.2 and run those cells. Downloading takes about 10 minutes and resumes if interrupted. Cleaning rebuilds `zone_day.csv`, `border_day.csv` and `cleaning_log.csv`.

**Report:** compile `report/report.tex` (class `acmart`) with `pdflatex` twice. The figures are read from `figures/`.

## Methods

Baseline before-after comparison; difference-in-differences on the daily price gap to the mean of seven EU zones, with and without load, wind and hydro covariates (Newey-West standard errors); monthly event study; placebo and permutation inference across zones; log ratio of EU to non-EU export borders; robustness checks (control group, covariates, log prices, pre-period, excluded months, leave-one-control-out, placebo date). Estimation is deterministic. The notebook sets a fixed seed anyway.

## Limitations

One treatment date and two treated zones; no interconnector capacity or congestion data; Greece and Bulgaria are possibly contaminated controls; eleven post-treatment months; BiH has no day-ahead price; the scenario costs rest on default values, not on observed emissions. See the limitations section of the report and the last section of the notebook.

## Reproducibility notes

- No credentials are stored. The ENTSO-E token is read from an environment variable or a file outside the repository.
- Raw XML responses are saved unchanged when the collection script runs; `download_log.csv` records each request without the token.
- `cleaning_log.csv` lists the number of rows after each cleaning step.
