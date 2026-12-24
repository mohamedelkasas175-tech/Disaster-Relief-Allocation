<div align="center">

# Intelligent Disaster Relief Resource Allocation

**AI-driven search for feasible aid distribution under limited supply, demand surges and disrupted roads.**

[![Python](https://img.shields.io/badge/Python-3.x-306998?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](AI401_Interactive_Final.ipynb)
![Algorithms](https://img.shields.io/badge/Algorithms-GA%20%7C%20PSO%20%7C%20ACO-126252?style=flat-square)
![Scenario checks](https://img.shields.io/badge/Seed%2042-12%2F12%20feasible-18864b?style=flat-square)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mohamedelkasas175-tech/Disaster-Relief-Allocation/blob/main/AI401_Interactive_Final.ipynb)

[Overview](#overview) · [Interactive panel](#interactive-allocation-panel) · [Methodology](#methodology) · [Results](#verified-results) · [Run locally](#run-the-project)

</div>

> **AI401 Intelligent Algorithms | Egyptian Russian University**
> An academic simulation of a single-depot disaster relief problem. The project compares three nature-inspired optimization algorithms under identical constraints and an identical objective function. It is not an operational disaster response or emergency dispatch system.

## Overview

When a disaster affects several regions, supplies may be insufficient, routes may be overloaded, and access may be disrupted. This project models the distribution of water, food and medical kits across affected regions, then searches for feasible allocation plans using Genetic Algorithm (GA), Particle Swarm Optimization (PSO) and Ant Colony Optimization (ACO).

| 10 | 3 | 4 | 1 | 12/12 |
|:--:|:--:|:--:|:--:|:--:|
| Regions per scenario | Relief resource types | Stress scenarios | Supply depot | Feasible seed-42 runs |

**Decision:** how much of each resource should each region receive, given finite inventory, region-level priorities and transport constraints? Each algorithm searches different allocation orderings, but every candidate is decoded and scored using the same model.

## Interactive allocation panel

The final cell of the [notebook](AI401_Interactive_Final.ipynb) presents an English browser-based panel using the actual Python solver. Select a scenario, GA/PSO/ACO, a random seed and one algorithm-specific parameter. Inspect available stock and regional demands, then click **Run allocation**. Results include weighted loss, regions served, summed delivery minutes, trip cost, resource coverage and shortages, and a full region-by-resource allocation table.

<img src="docs/screenshots/01-scenario-inputs.webp" alt="Baseline scenario input panel with available inventory and regional demand" width="100%">

<details open>
<summary><strong>GA · baseline — stock, resource coverage and regional allocation</strong></summary>

<img src="docs/screenshots/02-ga-baseline.webp" alt="GA baseline, seed 42, weighted loss 0.41920 and all constraints satisfied" width="100%">

</details>

<details>
<summary><strong>PSO · demand surge — prioritization when needs increase</strong></summary>

<img src="docs/screenshots/03-pso-demand-surge.webp" alt="PSO demand surge, seed 42, weighted loss 0.51455 and all constraints satisfied" width="100%">

</details>

<details>
<summary><strong>ACO · road closure — eight accessible regions, zero delivery to blocked routes</strong></summary>

<img src="docs/screenshots/04-aco-road-closure.webp" alt="ACO road closure, seed 42, weighted loss 0.60089 and no allocations to inaccessible regions" width="100%">

</details>

*Visual evidence: the panel images are static rendered snapshots of the original notebook HTML/CSS populated with the actual input and result responses from the running notebook server. The browser could not connect to the local server during documentation capture, so these are not live browser screenshots; the controls are presentational and the numerical values are real execution output.*

## Dataset and stress scenarios

The included scenario data is a modeled academic dataset, not records of an actual emergency.

| Dataset | Rows | Contents |
| --- | ---: | --- |
| [regions.csv](regions.csv) | 40 | 10 regions × 4 scenarios; population, affected people, priority, accessibility, distance, delivery time, cost and route capacity |
| [demand.csv](demand.csv) | 120 | Demand for 3 resource types per region and scenario |
| [supply.csv](supply.csv) | 12 | One depot's available quantities and unit weights for each resource and scenario |

| Scenario | Condition | Accessible regions |
| --- | --- | ---: |
| `baseline` | Reference demand and depot supply | 10 |
| `demand_surge` | Higher modeled demand | 10 |
| `supply_shortage` | Reduced depot stock | 10 |
| `road_closure` | Two regions rendered inaccessible | 8 |

Resources are measured in liters of water, meal packs, and first-aid kits. The solver converts unit mass and route capacity to integer grams before allocating quantities to avoid fractional shipment quantities.

## Methodology

```mermaid
flowchart LR
    A[Scenario CSV data] --> B[Load regions, demand and supply]
    B --> G[Genetic Algorithm]
    B --> P[Particle Swarm Optimization]
    B --> C[Ant Colony Optimization]
    G --> D[Shared order decoder]
    P --> D
    C --> D
    D --> E[Shared weighted loss]
    E --> F[Best candidate plan]
    F --> V[Constraint validation]
    V --> R[Resource coverage and regional allocation]
```

### One fair objective function

Every algorithm produces **three region orderings**, one for each resource. The shared greedy decoder visits the regions in rank order, allocating no more than the minimum of outstanding demand, remaining stock and what fits into the remaining route capacity.

Each returned allocation is independently checked by `check_constraints()`:

- **Demand:** no negative allocations and no region receives more than requested.
- **Depot stock:** shipment quantity for each resource never exceeds available inventory.
- **Route capacity:** total shipped mass to a region cannot exceed its route limit.
- **Accessibility:** inaccessible regions receive zero resources.

The objective minimizes the weighted sum of four normalized penalties:

| Objective term | Weight | Definition |
| --- | ---: | --- |
| Priority-weighted shortage | 0.75 | Average per-resource ratio of weighted unmet demand to weighted requested demand |
| Delivery time | 0.10 | Sum of delivery minutes for served regions divided by the sum for accessible routes |
| Transport cost | 0.10 | Sum of trip costs for served regions divided by total cost for accessible routes |
| Unused stock | 0.05 | Average per-resource fraction of stock left unused |

```text
Loss = 0.75 × shortage + 0.10 × time + 0.10 × cost + 0.05 × unused_stock
GA fitness = 1 / (1 + Loss)
```

The displayed delivery minutes are **summed modeled route times, not total elapsed time for a parallel fleet**. Lower loss is better under these specified weights; it is not a percentage accuracy score.

### Algorithms

| Algorithm | Candidate representation | Search strategy | Default settings |
| --- | --- | --- | --- |
| **GA** | A permutation of regions for each resource | Tournament selection, order crossover, swap mutation, elitism and immigrants | Population 40, generations 80, mutation 0.20, immigrants 0.10 |
| **PSO** | Continuous resource-by-region position matrix, stable `argsort` converts scores to orders | Velocity update with personal/swarm best and decaying inertia | Particles 40, iterations 80, inertia 0.90→0.40, personal/swarm coefficients 2 |
| **ACO** | Pheromone transition tables with a start row per resource | Probability-weighted sampling using pheromone and regional priorities; top-ant reinforcement | Ants 40, rounds 81, top ants 4, scheduled alpha/beta/evaporation |

### Algorithms in motion

These original looping illustrations explain the search mechanics. They use simplified region-order examples and a 2D swarm metaphor; they are **conceptual visualizations, not measured traces** of the benchmark.

| Algorithm & mechanism | Animated explanation |
| --- | --- |
| **Genetic Algorithm (GA)** — fitter candidate orders are selected, crossed over, mutated and evaluated. The preserved segment and swapped region positions illustrate the actual permutation-based representation. | <img src="docs/animations/genetic-algorithm.gif" alt="Animated genetic algorithm: parent selection, order crossover, swap mutation, and loss evaluation" width="440"> |
| **Particle Swarm Optimization (PSO)** — particles update their velocities using personal and swarm bests. The flocking animation represents convergence in a continuous search space; position scores are then sorted into region orders. | <img src="docs/animations/particle-swarm-optimization.gif" alt="Animated swarm particles flying toward personal and swarm best positions and decoding scores into region orders" width="440"> |
| **Ant Colony Optimization (ACO)** — ants sample candidate sequences, evaluate them, reinforce promising transitions and evaporate pheromone. The trails represent sampling weights, not real vehicle routes. | <img src="docs/animations/ant-colony-optimization.gif" alt="Animated ants exploring region sequences and reinforcing pheromone trails" width="440"> |

Using the same decoder and objective isolates differences in the algorithms' searches within this model. Search budgets and implementations are similar in scale but not identical in computation cost; this is not a runtime-normalized benchmark.

## Verified results

The current notebook was executed with seed **42** and the default settings above. The actual panel server's input and plan endpoints were exercised for all four scenarios and all three algorithms. Each returned plan also passed the independent constraint checker: **12/12 feasible**.

<img src="docs/screenshots/05-loss-comparison.png" alt="Bar chart comparing actual seed-42 weighted loss values for three algorithms in all four scenarios" width="100%">

| Scenario | GA loss ↓ | PSO loss ↓ | ACO loss ↓ | Regions served | Lowest loss (5 decimal places) |
| --- | ---: | ---: | ---: | ---: | --- |
| Baseline | 0.41920 | **0.41427** | 0.43150 | 10/10 | PSO |
| Demand surge | 0.51736 | **0.51455** | **0.51455** | 10/10 | PSO / ACO (tie) |
| Supply shortage | 0.53646 | **0.53283** | 0.53564 | 10/10 | PSO |
| Road closure | **0.60089** | **0.60089** | **0.60089** | 8/10 | All three (tie) |

**What the results show:**

- PSO obtained the lowest reported loss in the baseline and supply-shortage cases, and tied in the remaining scenarios at the displayed precision.
- Road closure increases the loss to around 0.60089 regardless of the algorithm for this seed. The two blocked regions receive zero shipments; all eight accessible regions received at least one resource.
- Constraints being satisfied does **not** imply demand is fully met. The trade-off is visible in the per-resource coverage table.

For example, in the baseline PSO run, 44.0% of water demand, 85.0% of food demand and 85.0% of medical demand were delivered. Water also competes with food and medical supplies for route capacity. The data supports the comparison within this modeled objective; it does not establish that one metaheuristic will always outperform the others.

[Download the 12-run results CSV](docs/seed42-results.csv).

**Experimental scope:** this documentation benchmark uses one fixed seed (42), not a statistical comparison. The notebook includes an optional repeated experiment (30 seeds, 42–71, baseline scenario by default), which is disabled by default. Set `RUN_REPEATED_EXPERIMENT = True` in that cell to explore variation and print mean and standard deviation.

## Run the project

### Google Colab

1. [Open the notebook in Colab](https://colab.research.google.com/github/mohamedelkasas175-tech/Disaster-Relief-Allocation/blob/main/AI401_Interactive_Final.ipynb).
2. Upload the three CSV files ([regions](regions.csv), [demand](demand.csv), [supply](supply.csv)) into the notebook working directory.
3. Run all cells. Wait for the interactive panel in the last cell.
4. Select the scenario, algorithm, seed and parameter, and click **Run allocation**.

### Local Jupyter

```bash
git clone https://github.com/mohamedelkasas175-tech/Disaster-Relief-Allocation.git
cd Disaster-Relief-Allocation
python -m pip install -r requirements.txt
jupyter notebook AI401_Interactive_Final.ipynb
```

Open Jupyter from the directory containing the three CSV files, select **Run All**, and use the final panel. It starts a loopback HTTP server inside the notebook kernel and displays it in an iframe; keep the kernel running. A remote Jupyter host may require a configured notebook-port proxy or Colab, because your browser must reach the server's loopback port. Changing scenario, algorithm, seed or parameter clears stale results until a new run.

## Repository guide

```text
Disaster-Relief-Allocation/
├── AI401_Interactive_Final.ipynb                  # Model, GA, PSO, ACO, validation and HTML panel
├── regions.csv                                   # Regions and route attributes
├── demand.csv                                    # Scenario-conditioned demand
├── supply.csv                                    # Depot inventory and weights
├── requirements.txt                              # Python dependencies
├── AI401_Disaster_Relief_Professional_Presentation.pptx
└── docs/
    ├── animations/                               # Original algorithm explainer GIFs
    ├── screenshots/                              # Actual-result panel snapshots and comparison chart
    └── seed42-results.csv                         # Reproduced results for 12 combinations
```

**Project presentation:** [AI401 final presentation (PowerPoint)](AI401_Disaster_Relief_Professional_Presentation.pptx)

**Technologies:** Python, NumPy, Pandas, Jupyter / Google Colab, HTML/CSS/JavaScript and Python's built-in HTTP server.

## Limitations and future work

- One supply depot, three resource types and static, modeled scenarios.
- No explicit vehicle fleet scheduling, dynamic route optimization or stochastic travel times.
- The priority policy is represented by supplied priority scores and weighted unmet demand; real humanitarian allocation would require domain validation, uncertainty analysis, and appropriate decision oversight.
- A one-seed comparison illustrates reproducibility but not statistical significance. Multiple seeds, wider scenarios and runtime-normalized benchmarking are appropriate next steps.

---

<div align="center">

**Egyptian Russian University · Faculty of Artificial Intelligence · AI401 Intelligent Algorithms**

Academic project repository maintained by [Mohamed Elkasas](https://github.com/mohamedelkasas175-tech).

</div>
