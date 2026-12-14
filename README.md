# Intelligent Disaster Relief Resource Allocation

An AI401 final project comparing three metaheuristics — **Genetic Algorithm (GA)**, **Particle Swarm Optimization (PSO)** and **Ant Colony Optimization (ACO)** — on the same disaster-relief allocation problem, with one shared decoder and one shared objective so the comparison is fair.

Given a single supply depot, a set of regions with populations and priority scores, and three resources (water, food, medical), each algorithm has to decide **which region gets which resource, and in what order**, under real constraints.

## Problem

For each scenario the model must satisfy:

- **Stock limits** — total shipped per resource cannot exceed what the depot holds.
- **Route capacity** — each region's shipment is limited by `route_capacity_kg`; resources have different unit weights.
- **Accessibility** — regions flagged inaccessible receive nothing.
- **Demand** — shipping more than a region asked for is not allowed.

Allocation quality is a single weighted loss (lower is better):

| Term | Weight | Meaning |
| --- | --- | --- |
| Shortage | 0.75 | Unmet demand, weighted by region priority |
| Time | 0.10 | Total delivery time in minutes |
| Cost | 0.10 | Total transport cost |
| Unused stock | 0.05 | Leftover depot stock |

Fitness is `1 / (1 + loss)`.

## Algorithms

| | Representation | Notes |
| --- | --- | --- |
| **GA** | Three region orderings, one per resource | Tournament selection, order crossover, swap mutation, immigrant fraction to keep diversity |
| **PSO** | Continuous position per resource × region, decoded to an ordering with `argsort` | Linearly decaying inertia, personal and swarm bests |
| **ACO** | Pheromone tables over region sequences | `alpha` / `beta` scheduled per round, evaporation decay, top-ant reinforcement |

Every algorithm shares the same `decode()` and `metrics()`, and every returned plan is validated by `check_constraints()`.

## Scenarios

Four datasets are included:

- `baseline` — normal demand and full road access
- `demand_surge` — demand rises sharply
- `supply_shortage` — depot stock drops
- `road_closure` — some regions become inaccessible

## Repository layout

```
AI401_Interactive_Final.ipynb   main notebook: data loading, algorithms, evaluation, panel
regions.csv                     regions, priorities, distances, times, costs, capacities
demand.csv                      demand per region and resource
supply.csv                      depot stock and unit weights
docs/                           final presentation (AI401)
requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook AI401_Interactive_Final.ipynb
```

Place the three CSV files beside the notebook (they are already at the repository root) and run all cells. The final cell opens an interactive allocation panel where you pick the scenario, the algorithm and its parameter, then run it.

The notebook runs locally or in Google Colab.

## Reproducibility

All hyperparameters live at the top of the notebook, and the random seed is fixed (`SEED = 42`). The same seed reproduces the same plan for every algorithm.

## Repeated experiments

The last cell runs a controlled comparison — one parameter changed per algorithm, every other value fixed — across all four scenarios, and saves raw and summary CSVs. It is disabled by default:

```python
RUN_REPEATED_EXPERIMENT = False
N_RUNS = 30   # recommended for the full evaluation
```

## Results

The saved pilot results (two seeds per setting) show **PSO reaching the lowest mean loss in each scenario** for the best tested setting per algorithm. These numbers are descriptive only, given the small pilot sample; `N_RUNS = 30` is the setting intended for the full evaluation.

## Limitations

- Single depot, three resource types, static scenarios.
- No stochastic travel times or partial road failures beyond the `road_closure` scenario.
- Pilot evaluation only (n = 2 seeds per setting) in the included results.
