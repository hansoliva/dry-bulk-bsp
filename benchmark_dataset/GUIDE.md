# Benchmark Dataset Guide

This directory contains the benchmark instances for the dry bulk berth scheduling problem with maintenance and vessel shifting considerations.

## 📁 Folder Structure

- 📂 [C1](C1/): benchmark instances in Category C1.
- 📂 [C2](C2/): benchmark instances in Category C2.
- 📂 [C3](C3/): benchmark instances in Category C3.
- 📂 [C4](C4/): benchmark instances in Category C4.
- 📂 [C5](C5/): benchmark instances in Category C5.
- 📘 [PROBLEM_DESCRIPTION.md](PROBLEM_DESCRIPTION.md): problem setting and operational features.
- 🧾 [INSTANCE_FILE_FORMAT.md](INSTANCE_FILE_FORMAT.md): detailed `.txt` file format.
- 📝 [NOTES.md](NOTES.md): notes on indexing, time units, cost scaling, and naming.

## 📊 Category folders

| Category | Description | # of instances |
|---|---|---:|
| C1 | Rolling MIP matched or closely approximated the optimal solution. | 12 |
| C2 | Rolling MIP was worse than the Full MIP incumbent solution. | 7 |
| C3 | Rolling MIP matched the Full MIP incumbent solution. | 5 |
| C4 | Rolling MIP improved upon the Full MIP incumbent solution. | 44 |
| C5 | Rolling MIP found a feasible solution when Full MIP found none. | 40 |
| Total |  | 108 |

## 📌 Dataset Summary

| Item | Value |
|---|---:|
| Number of instances | 108 |
| Number of vessels | 6–101 |
| Number of berths | 2–5 |
| Number of brands | 9–69 |
| Planning horizon length | 12384–21888 |
| Maintenance-efficiency windows | 2–1072 |

All instance files use the paper-style file name `bsp_ds*.txt`. The original generated instance identifier is retained inside the first line of each file for traceability.
