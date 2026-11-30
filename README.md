# Dry Bulk Berth Scheduling with Maintenance and Vessel Shifting: Benchmark Dataset

## 📌 Introduction

This repository provides the benchmark instances for a **dry bulk berth scheduling problem with maintenance and vessel shifting**. In this problem:
- unloading rates depend on the berth and the cargo brand;
- planned maintenance takes unloaders out of service and reduces the unloading rate of a berth;
- a vessel may be shifted to another berth during its service.

The dataset contains the **80 instances** used in the computational experiments of the associated paper, *Branch-and-Price and Event-based Rolling Dynamic Programming Algorithms for Dry Bulk Berth Scheduling with Maintenance and Vessel Shifting*.

The instances are organized by size class. The instance file format, the objective function and the result tables are described in the `benchmark_dataset/` directory.

## 🗂️ Repository Structure and Guide

### 📁 benchmark_dataset/

This folder contains all benchmark instance files and the dataset documentation.

- 📂 [S](benchmark_dataset/S/): small instances `S1`–`S20`.
- 📂 [M](benchmark_dataset/M/): medium instances `M1`–`M20`.
- 📂 [L](benchmark_dataset/L/): large instances `L1`–`L20`.
- 📂 [XL](benchmark_dataset/XL/): extra-large instances `XL1`–`XL20`.
- 🧾 [DATASET_GUIDE](benchmark_dataset/DATASET_GUIDE.md): explanation of the `.txt` instance format, units, scaling and objective function.
- 📊 [instance_metadata.csv](benchmark_dataset/instance_metadata.csv): main characteristics of each instance.
- 📊 [results.csv](benchmark_dataset/results.csv): objective values, lower bounds and run times of the four methods in the paper (Table D.2).

### 📊 Size classes

| Size | Instances | Berths | Vessels | Brands | Horizon (days) | Maintenance intervals | # of instances |
|---|---|---:|---:|---:|---:|---:|---:|
| S | S1–S10 | 2 | 7–11 | 11–19 | 22–39 | 18–34 | 10 |
| S | S11–S20 | 3 | 7–11 | 8–14 | 25–34 | 33–45 | 10 |
| M | M1–M10 | 2 | 21–25 | 21–30 | 55–73 | 46–62 | 10 |
| M | M11–M20 | 3 | 21–25 | 14–20 | 53–68 | 69–87 | 10 |
| L | L1–L10 | 2 | 34–38 | 24–36 | 82–97 | 70–82 | 10 |
| L | L11–L20 | 3 | 34–38 | 14–21 | 77–93 | 99–117 | 10 |
| XL | XL1–XL10 | 2 | 48–52 | 32–39 | 119–132 | 102–114 | 10 |
| XL | XL11–XL20 | 3 | 48–52 | 17–21 | 109–118 | 141–153 | 10 |
| Total |  |  |  |  |  |  | 80 |

## 📝 Notes

- **Time.** All time values are integer time units of 10 minutes.
- **Costs.** Demurrage rates, dispatch rates and the shifting cost are divided by a common factor of 5,000,000, the scaling of the objective values in the paper.
  - The objective value of a schedule computed from a `.txt` file is therefore directly comparable with the values in `results.csv` and in the paper.
- **Maintenance.** Its effect is given as the share of the unloading capacity of each berth that is available in each time interval (`MAINTENANCE` block).
- **Efficiency.** A zero brand-berth efficiency means that the brand cannot be unloaded at that berth.
- **Indexing.** Brand and berth indices follow the original data indexing, so they are not consecutive within an instance.
- **File names.** File names and the `INSTANCE` line use the instance identifiers of the paper.

---

## 📚 Citation

If you use this benchmark dataset, please cite the associated paper:

```text
(To be added after publication)
```

---

## ✉️ Contact

For questions about the dataset, file formats, or computational experiments, please contact:

- **Hansol Kim** — hansol@postech.ac.kr
- **Seonggyun Hong** — sskk628@postech.ac.kr
- **Byung-In Kim** — bkim@postech.ac.kr
