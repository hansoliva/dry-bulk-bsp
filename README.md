# Dry Bulk Berth Scheduling Benchmark Dataset

## Introduction

This repository provides benchmark instances for a dry bulk berth scheduling problem with maintenance and vessel shifting considerations.

The dataset contains **108 instances** used in the computational experiments of the associated paper, *A Matheuristic Approach for Dry Bulk Berth Scheduling with Maintenance and Vessel Shifting Considerations*.

In this version, the instances are organized by computational outcome category.

## Repository Structure and Guide

```text
README.md
benchmark_dataset/
├── C1_full_mip_optimal/
├── C2_full_mip_better/
├── C3_same_solution_nonoptimal/
├── C4_rolling_better_than_full_mip_incumbent/
├── C5_full_mip_no_feasible_solution/
```

### Category folders

| Category | Folder | Number of instances | Description |
|---|---|---:|---|
| C1 | `C1_full_mip_optimal/` | 12 | Full MIP found an optimal solution. |
| C2 | `C2_full_mip_better/` | 7 | Full MIP incumbent was better than the Rolling MIP solution. |
| C3 | `C3_same_solution_nonoptimal/` | 5 | Full MIP did not prove optimality, but found the same objective value as Rolling MIP. |
| C4 | `C4_rolling_better_than_full_mip_incumbent/` | 44 | Rolling MIP improved upon the one-hour Full MIP incumbent solution. |
| C5 | `C5_full_mip_no_feasible_solution/` | 40 | Full MIP did not find a feasible solution within the time limit, while Rolling MIP did. |

## Dataset Summary

| Item | Value |
|---|---:|
| Number of instances | 108 |
| Number of vessels | 6–101 |
| Number of berths | 2–5 |
| Number of brands | 9–69 |
| Planning horizon length | 12384–21888 |
| Maintenance-efficiency windows | 2–1072 |

## Quick Navigation

- [`C1_full_mip_optimal/`](benchmark_dataset/C1_full_mip_optimal/)
- [`C2_full_mip_better/`](benchmark_dataset/C2_full_mip_better/)
- [`C3_same_solution_nonoptimal/`](benchmark_dataset/C3_same_solution_nonoptimal/)
- [`C4_rolling_better_than_full_mip_incumbent/`](benchmark_dataset/C4_rolling_better_than_full_mip_incumbent/)
- [`C5_full_mip_no_feasible_solution/`](benchmark_dataset/C5_full_mip_no_feasible_solution/)

## Problem Description

The benchmark instances represent a dry bulk berth scheduling problem in which vessels carrying raw materials must be assigned to compatible berths over a discrete planning horizon.

The problem includes the following operational features:

- vessel-specific estimated arrival times and finish laytimes,
- demurrage and dispatch cost structures,
- berth eligibility constraints,
- multiple brands per vessel,
- berth-brand-specific unloading rates,
- time-dependent maintenance effects represented by unloading efficiency ratios,
- feasible berthing time windows,
- vessel shifting with minimum processing requirements before and after shifting.

The objective in the associated optimization model is to minimize the total operating cost, including demurrage costs, dispatch rewards, and vessel shifting costs.

## Instance File Format

Each instance is stored in a single `.txt` file. The file is divided into a global section and a vessel-specific section.

### Global section

#### `INSTANCE`

```text
INSTANCE <instance_name>
```

The instance identifier. The distributed file name follows the paper-style ID, such as `bsp_ds1.txt`.

#### `SIZE`

```text
SIZE
N B K
```

- `N`: number of vessels
- `B`: number of berths
- `K`: number of brands

#### `TIME_RANGE`

```text
TIME_RANGE
start end
```

Defines the discrete planning horizon.

#### `MAINTENANCE`

```text
MAINTENANCE M
berth start end ratio
...
```

- `M`: number of berth maintenance-efficiency intervals
- `berth`: berth index
- `start`, `end`: start and end time indices of the interval
- `ratio`: effective unloading efficiency ratio during the interval, where `0 <= ratio <= 1`

A ratio of `1.00` indicates normal capacity, while a lower value represents reduced effective unloading capacity during planned maintenance.

#### `BRAND_BERTH_EFFICIENCY`

```text
BRAND_BERTH_EFFICIENCY R
brand berth efficiency
...
```

- `R`: number of brand-berth efficiency records
- `brand`: brand index
- `berth`: berth index
- `efficiency`: nominal unloading rate for the brand at the berth

A zero efficiency value indicates that the corresponding brand cannot be processed at that berth.

#### `MINIMUM_WORKING_TIME_BEFORE_AFTER_SHIFTING`

```text
MINIMUM_WORKING_TIME_BEFORE_AFTER_SHIFTING
before after
```

Minimum processing-time requirements before and after vessel shifting.

### Vessel section

Each vessel is represented by the following blocks.

#### `VESSEL`

```text
VESSEL i
```

Vessel index.

#### `BASIC`

```text
BASIC
arrival_time finish_laytime demurrage dispatch berthing_time shifting_time
```

- `arrival_time`: estimated time of arrival in discrete time units
- `finish_laytime`: contractual finish laytime used to calculate demurrage or dispatch
- `demurrage`: demurrage rate
- `dispatch`: dispatch reward rate
- `berthing_time`: pilotage/berthing operation time
- `shifting_time`: pilotage/shifting operation time

#### `BRANDS`

```text
BRANDS m
brand quantity
...
```

- `m`: number of brands carried by the vessel
- `brand`: brand index
- `quantity`: unloading quantity of the brand

#### `BERTHS`

```text
BERTHS c
b1 b2 ... bc
```

List of compatible berths for the vessel.

#### `BERTHING_TIME_WINDOWS`

```text
BERTHING_TIME_WINDOWS w
start end
...
```

Feasible time windows for starting berthing pilotage. These windows reflect tide-related and terminal operational restrictions.

## Notes

- All time values are represented in discrete time units.
- Vessel, berth, and brand indices follow the original data indexing.
- A zero brand-berth efficiency means that the corresponding brand cannot be processed at that berth.
- Demurrage and dispatch rates are included in each vessel's `BASIC` block.
- The first line inside each instance file may retain the original generated instance identifier; the public file name follows the paper-style `bsp_ds*.txt` identifier.

## Citation

If you use this benchmark dataset, please cite the associated paper:

```text
(To be added after publication)
```

## Contact

For questions, please contact:

```text
Hansol Kim
Department of Industrial and Management Engineering
Pohang University of Science and Technology (POSTECH)
hansol@postech.ac.kr
```
