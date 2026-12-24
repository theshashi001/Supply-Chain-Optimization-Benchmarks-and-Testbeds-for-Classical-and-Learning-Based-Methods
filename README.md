# Supply Chain Optimization: Benchmarks and Testbeds for Classical and Learning-Based Methods

**Author:** Shashi Tiwari (B.Tech, Computer Science and Engineering, 2026)  
**Contact:** sht2874510@gmail.com  
**GitHub:** [@theshashi001](https://github.com/theshashi001)

---

## Abstract

This repository presents a consolidated research initiative studying five decision problems across supply-chain systems: demand forecasting and inventory planning, vehicle routing, job-shop scheduling, multi-echelon inventory control, and supplier selection.

Each research module is maintained as an **independent GitHub repository**, containing its own implementation, data pipelines or simulation environments, classical optimization baselines, learning-based or hybrid methods, experimental results, and methodological audits.

The projects use publicly available benchmarks where applicable, including M5, CVRPLIB, Homberger, and classical job-shop scheduling instances.

Across the evaluated experiments, classical approaches such as OR-Tools, base-stock inventory control, and MCDM methods provide reliable reference solutions. The current experiments do not establish that learning-based components outperform their classical counterparts.

An important contribution of this initiative is its emphasis on experimental validity and reproducibility. Implementation defects, methodological limitations, unsuccessful experiments, and corrected results are explicitly documented rather than presenting unsupported performance improvements.

**This repository serves as the central research overview, connecting all five independent projects and consolidating their findings, experimental audits, limitations, and future research directions.**

---

## Research Modules and Independent Repositories

The following five projects constitute the core research modules of this initiative. Each project has its own repository and development history.


## Research Modules


| Phase | Research Project | Repository |
|---|---|---|
| Phase 1 | Demand Forecasting and Inventory Planning | [View Repository](https://github.com/theshashi001/Demand-Forecasting-and-Inventory-Planning-on-Retail-Data) |
| Phase 2 | Vehicle Routing and Transportation Optimization | [View Repository](https://github.com/theshashi001/Vehicle-Routing-A-Benchmark-of-Classical-Metaheuristic-and-Learning-Based-Solvers) |
| Phase 3 | Job-Shop Scheduling and Production Optimization | [View Repository](https://github.com/theshashi001/Job-Shop-Scheduling-A-Benchmark-of-Heuristic-Metaheuristic-Constraint-Programming-and-RL-Methods) |
| Phase 4 | Multi-Echelon Inventory Control | [View Repository](https://github.com/theshashi001/Multi-Echelon-Inventory-Control-A-Simulation-Testbed-for-Classical-and-RL-Policies) |
| Phase 5 | Supplier Selection and Supply-Risk Analytics | [View Repository](https://github.com/theshashi001/Supplier-Selection-and-Supply-Risk-Analytics-An-MCDM-ML-Network-and-Portfolio-Pipeline) |


Each repository provides detailed implementation documentation, experimental results, and module-specific audit findings. This central repository provides the consolidated perspective across all five research areas.

---

## Experimental Findings and Research Audit

### 01. Demand Forecasting and Inventory Planning

**Problem:** Retail demand forecasting and inventory planning.

**Methods:** ARIMA, Prophet, XGBoost, LightGBM, LSTM, EOQ, and safety-stock policies.

**Benchmark:** M5 retail forecasting dataset.

**Findings:**
- Developed a forecasting pipeline incorporating five model families and inventory-planning policies.
- Identified invalid original accuracy evaluation because scores were computed against a forecast file rather than an appropriate independent ground-truth holdout.
- The main model was trained on only four days of data.
- Statistical significance tests relied on simulated residuals.

**Audit status:** Original results audited. Corrected time-based holdout evaluation, valid statistical tests, and optimizer corrections remain outstanding.

[Explore Module 01 →](https://github.com/theshashi001/Demand-Forecasting-and-Inventory-Planning-on-Retail-Data)

### 02. Vehicle Routing and Transportation Optimization

**Problem:** Capacitated Vehicle Routing Problem (CVRP) and Vehicle Routing Problem with Time Windows (VRPTW).

**Methods:** OR-Tools, greedy heuristics, 2-opt, and PPO.

**Benchmarks:** CVRPLIB and Homberger instances.

**Findings:**
- OR-Tools produces the best complete solutions among the evaluated approaches.
- Mean distance is 32,293, approximately 2.7% below greedy + 2-opt across four evaluated instances.
- PPO-based solutions use 10–24 routes where 25–34 are required, leaving customers unserved.

**Audit status:** Feasibility bounds, comparison methodology, and figures reviewed. RL environment corrections and optimality-gap analysis remain outstanding.

[Explore Module 02 →](https://github.com/theshashi001/Vehicle-Routing-A-Benchmark-of-Classical-Metaheuristic-and-Learning-Based-Solvers)

### 03. Job-Shop Scheduling and Production Optimization

**Problem:** Job-shop scheduling.

**Methods:** Constraint Programming (CP-SAT), heuristics, metaheuristics, and reinforcement learning.

**Benchmarks:** Taillard and Lawrence instances.

**Findings:**
- CP-SAT solves all eight evaluated small instances to proven optimality in at most 5.5 seconds.
- Other methods operate on restricted solution encodings, producing gaps above 110% in the evaluated comparisons.
- The energy objective is an exact linear function of makespan and therefore does not independently capture energy consumption.

**Audit status:** Optimality gaps, objective relationships, and figures reviewed. Operation-level decoding and standard dispatching-rule comparisons remain outstanding.

[Explore Module 03 →](https://github.com/theshashi001/Job-Shop-Scheduling-A-Benchmark-of-Heuristic-Metaheuristic-Constraint-Programming-and-RL-Methods)

### 04. Multi-Echelon Inventory Control

**Problem:** Four-echelon inventory control.

**Methods:** Base-stock policies, (s,S) policies, and reinforcement learning.

**Findings:**
- Base-stock control achieves 99.2% service at a reported cost of 20,701.
- A corrected simulator (`src_v2`), supported by tests, achieves 99.3% service at a reported cost of 56,636 with a simple learned policy.
- Original RL agents perform similarly to a never-order policy, achieving approximately 1.45% service.
- The original simulator did not clear upstream backlog correctly, inflating (s,S) costs by approximately 23 times, and contained future-demand leakage.

**Audit status:** Corrected simulator, tests, classical policies, and one learned-policy experiment completed. PPO, A2C, and DDPG retraining remain outstanding.

[Explore Module 04 →](https://github.com/theshashi001/Multi-Echelon-Inventory-Control-A-Simulation-Testbed-for-Classical-and-RL-Policies)

### 05. Supplier Selection and Supply-Risk Analytics

**Problem:** Supplier ranking, risk assessment, and sourcing decisions.

**Methods:** AHP, MCDM, machine learning, network analysis, and portfolio-based approaches.

**Findings:**
- MCDM pipeline executes end to end, with an AHP consistency ratio of 0.032.
- A leak-free time-split backtest using historical mean on-time delivery achieves Spearman correlation of 0.985 with future delivery performance.
- Ridge regression reduces prediction error by approximately one-quarter.
- Original ML ranking suffered from circularity (R² = 1.0000).
- Risk-classification AUC decreased from 0.998 to 0.86 after removing label-defining columns.
- The current supplier network is randomly generated.
- Future disruption prediction achieves an AUC of 0.553 in the evaluated experiment.

**Audit status:** Ranking and risk corrections completed using time-split evaluation. Network validation, portfolio analysis, and real-world data remain outstanding.

[Explore Module 05 →](https://github.com/theshashi001/Supplier-Selection-and-Supply-Risk-Analytics-An-MCDM-ML-Network-and-Portfolio-Pipeline)

---

## Status of the Corrections

| Module | Original Audit | Corrected Re-run | Still Open |
|---|---|---|---|
| 01 Demand and inventory | Completed: forecast-file scoring, `dropna` effect, simulated tests, LP costs | Not yet | Time-based holdout, baselines, valid tests, corrected optimizer |
| 02 Transportation | Completed: feasibility bound, fair comparison, figures reviewed | Not yet | RL environment fix, optimality gaps |
| 03 Scheduling | Completed: gap to optimum, energy identity, figures reviewed | Not yet | Operation-level decoder, standard dispatching rules |
| 04 Inventory simulation | Completed: never-order reference, leakage and backlog tests | Completed: corrected simulator, tests, classical policies, one learned policy | PPO, A2C, DDPG retraining |
| 05 Supplier selection | Completed: circularity, leakage, random network | Completed: ranking and risk time-split backtest | Network, portfolio, real data |

---

## What This Research Initiative Is, and Is Not

- It **is** a collection of independently maintained optimization testbeds, reproducible baselines, and documented experimental findings.
- It **is** an ongoing investigation into the reliability, limitations, and applicability of classical and learning-based optimization methods.
- It **is not** evidence that learning-based methods outperform classical solvers; the current experiments do not establish such superiority.
- Modules 03 and 04 use synthetic data, so their results characterize the implemented generators and environments rather than real-world systems.
- Proven optimality is reported only for the evaluated small job-shop scheduling instances.
- The demand forecasting module has not yet completed its corrected evaluation.

Negative results and methodological limitations are retained as part of the research record.

---

## Reproducibility

Each independent project maintains its own `requirements.txt`, `README.md`, source code, and experimental audit scripts where applicable.

The intended workflow is to install dependencies, obtain the required benchmark datasets, configure the execution paths, run the relevant experiments, and execute the audit scripts to reproduce documented numerical results and figures.

**Current limitations:**

- Some source scripts contain absolute Windows paths (`G:\RESEARCH\...`) that must be replaced with configurable paths.
- Random seeds are not fixed in most scripts, so stochastic results can vary between runs.
- Large datasets and trained model weights are excluded from Git version control.
- Reproducing certain experiments may require additional computational resources and dependencies.

The first reproducibility improvement is to introduce configuration files, standardized paths, and controlled random seeds across the modules.

For detailed setup instructions and execution commands, refer to the README of each independent repository linked above.

---

## Research Roadmap

| Phase | Focus |
|---|---|
| **Phase 1 — Experimental Correctness** | Rebuild demand-forecasting evaluation using time-based holdouts, correct RL environment feasibility, fix inventory backlog mechanics and forecast leakage, address supplier-ranking leakage and tier binning, and redesign the scheduling energy objective. Introduce random seeds and configuration files. |
| **Phase 2 — Standardized Evaluation** | Establish a common evaluation protocol using gaps to optimal or best-known solutions, multiple random seeds, confidence intervals, and identical test sets. |
| **Phase 3 — Advanced Learning Methods** | Investigate attention-based routing, graph-based dispatching, action-normalized inventory agents, and real or validated data for inventory simulation. |
| **Phase 4 — Cross-Module Research** | Conduct a comparative study across all five problem domains under a common evaluation protocol, including negative and inconclusive results. |

*The roadmap is updated periodically as implementation and experimental progress develops.*

---

## Repository Architecture

This repository serves as the central overview of five independent research projects.

```text
Supply-Chain-Optimization/
│
├── Central README.md
│
├── Module 01 → Demand Forecasting Repository
├── Module 02 → Vehicle Routing Repository
├── Module 03 → Job-Shop Scheduling Repository
├── Module 04 → Multi-Echelon Inventory Repository
└── Module 05 → Supplier Selection Repository
```

Each module is independently version-controlled and maintained in its respective GitHub repository. This structure avoids code duplication while preserving independent development, documentation, and experimental histories.

---

## License and Citation

The source code in this repository is released under the [MIT License](LICENSE).

Benchmark instances and third-party datasets are not redistributed here. Their original sources and licensing terms apply.

To cite this research initiative, use the GitHub **Cite this repository** feature, which reads the repository's `CITATION.cff`, or use the following citation:

```bibtex
@misc{tiwari2026supplychain,
  author       = {Tiwari, Shashi},
  title        = {Supply Chain Optimization: Benchmarks and
                  Testbeds for Classical and Learning-Based Methods},
  year         = {2026},
  version      = {0.1.0},
  howpublished = {GitHub repository},
  url          = {https://github.com/theshashi001/Supply-Chain-Optimization}
}
```

---

**Researcher:** Shashi Tiwari  
**GitHub:** [github.com/theshashi001](https://github.com/theshashi001)

*Building reproducible foundations for evaluating optimization, machine learning, and intelligent decision-making across supply chains.*
