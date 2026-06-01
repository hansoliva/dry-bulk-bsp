# Dry Bulk Berth Scheduling Benchmark Dataset

## 📌 Introduction

This repository provides benchmark instances for a **dry bulk berth scheduling problem with maintenance and vessel shifting considerations**.

The dataset contains **108 instances** used in the computational experiments of the associated paper, *A Matheuristic Approach for Dry Bulk Berth Scheduling with Maintenance and Vessel Shifting Considerations*.

The benchmark instances are organized by computational outcome category. Detailed descriptions of the problem setting, instance file format, and data notes are provided in the `benchmark_dataset/` directory.

## 🗂️ Repository Structure and Guide

This repository is organized to separate the benchmark instance files from the documentation needed to understand and use them.

### 📁 benchmark_dataset/

This folder contains all benchmark instance files and dataset documentation.

- 📂 [C1](benchmark_dataset/C1/): benchmark instances in Category C1.
- 📂 [C2](benchmark_dataset/C2/): benchmark instances in Category C2.
- 📂 [C3](benchmark_dataset/C3/): benchmark instances in Category C3.
- 📂 [C4](benchmark_dataset/C4/): benchmark instances in Category C4.
- 📂 [C5](benchmark_dataset/C5/): benchmark instances in Category C5.
- 🧾 [DATASET_GUIDE](benchmark_dataset/DATASET_GUIDE.md): detailed explanation of the `.txt` instance format.

### Category folders

| Category | Description | # of instances |
|---|---|---:|
| C1 | Rolling MIP matched or closely approximated the optimal solution. | 12 |
| C2 | Rolling MIP was worse than the Full MIP incumbent solution. | 7 |
| C3 | Rolling MIP matched the Full MIP incumbent solution. | 5 |
| C4 | Rolling MIP improved upon the Full MIP incumbent solution. | 44 |
| C5 | Rolling MIP found a feasible solution when Full MIP found none. | 40 |
| Total |  | 108 |

## 📊 Dataset Summary

| Item | Value |
|---|---:|
| Number of instances | 108 |
| Number of vessels | 6–101 |
| Number of berths | 2–5 |
| Number of brands | 9–69 |
| Planning horizon length | 12384–21888 |
| Maintenance-efficiency windows | 2–1072 |

## 📝 Notes

- All time values are represented in discrete time units.
- Vessel, berth, and brand indices follow the original data indexing.
- A zero brand-berth efficiency means that the corresponding brand cannot be processed at that berth.
- Demurrage and dispatch rates are included in each vessel's `BASIC` block.
- The demurrage and dispatch rates in the instance files are scale-adjusted values used for the computational experiments. The original monetary values are large, so scaled values are used in the paper and the benchmark instances for numerical readability and stable reporting.
- The first line inside each instance file may retain the original generated instance identifier; the public file name follows the paper-style `bsp_ds*.txt` identifier.
- The metadata file provides the mapping between the public file name, the original generated file name, the original instance identifier, and the main instance characteristics.

---

### 🔎 Quick Navigation

- 📂 [C1](benchmark_dataset/C1/)
- 📂 [C2](benchmark_dataset/C2/)
- 📂 [C3](benchmark_dataset/C3/)
- 📂 [C4](benchmark_dataset/C4/)
- 📂 [C5](benchmark_dataset/C5/)
- 🧾 [Dataset Guide](benchmark_dataset/DATASET_GUIDE.md)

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
