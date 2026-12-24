# Supply Chain Optimization: Benchmarks and Testbeds for Classical and Learning-Based Methods

**Author:** Shashi Tiwari (B.Tech, Computer Science and Engineering, 2026) · **Contact:** _add email / LinkedIn_

## Abstract

This repository studies five decision problems along a supply chain: demand forecasting with inventory planning,
vehicle routing, job-shop scheduling, multi-echelon inventory control, and supplier selection. Each module combines a data pipeline or simulator, strong
classical baselines, and learning-based or hybrid methods, and uses public benchmark instances where they exist
(M5, CVRPLIB, Homberger, and the classical job-shop sets). Across the modules the classical solvers (OR-Tools, base-stock
control, MCDM methods) are reliable, and the learning-based components do not yet outperform them. I audited my own
code and results before publishing: each module README states which results hold, which do not, and why, with
scripts that regenerate every quoted number.

## Modules

| Module | Problem | Main result that holds | Main finding of the audit |
|---|---|---|---|
| [01 Demand and inventory](01_Demand_Inventory) | Retail demand forecasting, inventory planning | Pipeline with five model families (ARIMA, Prophet, XGBoost, LightGBM, LSTM) and EOQ / safety-stock policies on M5 | The reported accuracy is invalid: scores were computed against a forecast file, the main model trained on 4 days, and the significance tests used simulated residuals |
| [02 Transportation](02_Transportation_VRP) | CVRP, VRPTW | OR-Tools gives the best complete solutions (mean distance 32,293, 2.7% below greedy + 2-opt on four instances) | The PPO-based solutions use 10 to 24 routes where 25 to 34 are required, so they leave customers unserved |
| [03 Production scheduling](03_Production_Scheduling) | Job-shop scheduling | CP-SAT solves all eight small instances to proven optimality in at most 5.5 s | Other methods search a restricted encoding (gaps above 110%); the energy objective is an exact linear function of makespan |
| [04 Inventory simulation](04_End_to_End_RL_Simulation) | Four-echelon inventory control | Base stock reaches 99.2% service at cost 20,701; a corrected simulator (`src_v2`) with tests, on which a simple learned policy reaches 99.3% service at cost 56,636 | The original RL agents match a never-order policy (about 1.45% service); the original simulator never cleared upstream backlog (inflating (s,S) cost 23-fold) and leaked future demand |
| [05 Supplier selection](05_Supplier_Selection) | Supplier ranking, risk, sourcing | MCDM pipeline runs end to end (AHP consistency ratio 0.032); a leak-free time-split backtest in which past mean on-time delivery ranks future delivery at Spearman 0.985 and ridge regression cuts its error by about a quarter | The original ML ranking was circular (R² = 1.0000); risk AUC fell from 0.998 to 0.86 without label-defining columns; the network is random; future disruptions are unpredictable by construction (AUC 0.553) |

## Status of the corrections

| Module | Audit of original results | Corrected re-run | Still open |
|---|---|---|---|
| 01 Demand and inventory | Done (forecast-file scoring, `dropna` effect, simulated tests, LP costs) | Not yet | Time-based holdout with baselines, valid tests, corrected optimiser |
| 02 Transportation | Done (feasibility bound, fair comparison, figures reviewed) | Not yet | RL environment fix, optimal-solution gaps |
| 03 Scheduling | Done (gap to optimum, energy identity, figures reviewed) | Not yet | Operation-level decoder, standard dispatching rules |
| 04 Inventory simulation | Done (never-order reference, leak and backlog tests) | Done: corrected simulator with tests, classical policies and one learned policy | PPO, A2C and DDPG retraining (needs PyTorch) |
| 05 Supplier selection | Done (circularity, leakage, random network) | Done for ranking and risk (time-split backtest) | Network, portfolio, real data |

## What this repository is, and is not

- It **is** a set of testbeds, reproducible baselines, and a documented list of failure modes with a plan to fix them.
- It **is not** evidence that learning-based methods beat classical solvers; in the current state they do not.
- Modules 03 and 04 use synthetic data only, so their results describe the generators, not real systems.
- Optimality gaps are reported only for job-shop scheduling (proven optima). Module 01 has not yet been compared with
  the published optimal CVRP solutions.

## Reproducibility

Each module has `requirements.txt`, a `README.md`, and an `audit/` script that recomputes the numbers and figures
quoted in that README from the saved result files, writing to `results/audit/`. The source scripts still contain
absolute Windows paths (`G:\RESEARCH\...`) that must be edited before running; moving them to a config file is the
first roadmap item. Large inputs and trained weights are excluded by `.gitignore`. Random seeds are not fixed in most
scripts, so stochastic results vary between runs.

## Roadmap (updates every two to three months)

| Update | Focus |
|---|---|
| 1 | Rebuild phase 1 evaluation (time-based holdout, baselines, real-error tests) and fix the defects found in the audit: RL environment feasibility (module 02), backlog mechanics and forecast leak (04), label leakage and tier binning (05), degenerate energy objective (03); add seeds and config files |
| 2 | A common evaluation protocol: gaps to optimal or best-known values, several seeds, confidence intervals, identical test sets |
| 3 | Stronger learning baselines (attention-based routing, graph-based dispatching, action-normalised inventory agents) and real or validated data for module 04 |
| 4 | A cross-module study on the common protocol, including negative results |

## License and citation

Code is released under the [MIT License](LICENSE). Benchmark instances are not redistributed; each module README names
the source and its terms apply. To cite this repository use the "Cite this repository" button on GitHub (it reads
[`CITATION.cff`](CITATION.cff)) or:

```
Tiwari, S. (2026). Supply chain optimization: benchmarks and testbeds for classical and learning-based methods.
GitHub repository, version 0.1.0.
```
