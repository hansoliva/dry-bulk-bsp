# Instance File Format

Each instance is stored in a single `.txt` file. The file consists of two main parts:

1. Global information
2. Vessel-specific information

Blocks are separated by blank lines, and values on a line are separated by tabs.

## Units and scaling

- **Time.** All times are integer time units of **10 minutes** (144 time units = 1 day).
- **Quantities.** Cargo quantities are in tons.
- **Costs.** Demurrage rates, dispatch rates and the shifting cost are divided by a common factor of **5,000,000**.
  - This is the scaling of the objective values reported in the paper.
  - The objective value of a schedule computed from a `.txt` file (see [Objective function](#objective-function)) is therefore directly comparable with the `Obj` and `LB` values in `results.csv` and in Table D.2 of the paper.
- **Precision.** Real numbers are written with enough digits to reproduce the paper:
  - 10 decimals for rates, efficiencies and maintenance ratios;
  - 3 decimals for quantities.

## Global section

### INSTANCE

```text
INSTANCE <instance_name>
```

The instance identifier used in the paper (`S1`–`S20`, `M1`–`M20`, `L1`–`L20`, `XL1`–`XL20`). It is the same as the file name.

### SIZE

```text
SIZE
N B K
```

- `N`: number of vessels
- `B`: number of berths
- `K`: number of distinct brands in the instance

### TIME_RANGE

```text
TIME_RANGE
start end
```

The discrete planning horizon `{start, ..., end}`. `start` is always `0`, and the horizon has `T = end + 1` time units.

### MAINTENANCE

```text
MAINTENANCE M
berth start end ratio
...
```

- `M`: number of berth capacity intervals
- `berth`: berth index
- `start`, `end`: the interval covers the time units `start, ..., end - 1`
- `ratio`: share of the unloading capacity of the berth that is available during the interval, `0 <= ratio <= 1`

The ratio equals the number of unloaders in service divided by the number of unloaders of the berth. Planned maintenance takes unloaders out of service.
- A ratio of `1.0` means that all unloaders of the berth are in service.
- A ratio of `0.5` means that one of two unloaders is under maintenance.

For each berth, the intervals cover the whole horizon `0, ..., T - 1` without overlap.

### BRAND_BERTH_EFFICIENCY

```text
BRAND_BERTH_EFFICIENCY R
brand berth efficiency
...
```

- `R`: number of brand-berth records (`K x B`)
- `brand`: brand index
- `berth`: berth index
- `efficiency`: unloading rate of the brand at the berth with all unloaders in service, in tons per time unit

A zero efficiency means that the brand cannot be unloaded at that berth.

During time unit `t`, a brand `k` that is unloaded at berth `b` is unloaded at a rate of `efficiency(k, b) x ratio(b, t)`, where `ratio(b, t)` is the `MAINTENANCE` ratio of the interval that contains `t`.

### MINIMUM_WORKING_TIME_BEFORE_AFTER_SHIFTING

```text
MINIMUM_WORKING_TIME_BEFORE_AFTER_SHIFTING
before after
```

These are the minimum unloading times, in time units, of a shifted vessel:
- `before`: at its first berth, before the shift;
- `after`: at its second berth, after the shift.

`144 144` means 24 hours each.

### SHIFTING_COST

```text
SHIFTING_COST
cost
```

The cost of one vessel shift, in the scaled cost unit. It is the same for all vessels.

## Vessel section

The vessels are numbered `0, ..., N - 1` in nondecreasing order of arrival time. Each vessel is represented by the following blocks.

### VESSEL

```text
VESSEL i
```

Vessel index.

### BASIC

```text
BASIC
arrival_time finish_laytime demurrage dispatch berthing_time shifting_time
```

- `arrival_time`: estimated time of arrival (ETA)
- `finish_laytime`: contractual finish laytime `D`; the vessel pays demurrage if its unloading ends after `D`, and receives dispatch if it ends earlier
- `demurrage`: demurrage rate, cost per time unit (scaled)
- `dispatch`: dispatch rate, reward per time unit (scaled)
- `berthing_time`: duration of the berthing pilotage, in time units
- `shifting_time`: duration of the shifting pilotage, in time units

### BRANDS

```text
BRANDS m
brand quantity
...
```

- `m`: number of brands carried by the vessel
- `brand`: brand index
- `quantity`: quantity of the brand to be unloaded, in tons

### BERTHS

```text
BERTHS c
b1 b2 ... bc
```

The berths at which the vessel can be served.

### BERTHING_TIME_WINDOWS

```text
BERTHING_TIME_WINDOWS w
start end
...
```

Time windows for the start of the berthing pilotage. In this dataset every vessel has one window `[arrival_time, T - 1]`.

## Objective function

Let `tau_i` be the time at which vessel `i` finishes unloading. Its unloading occupies the time units `..., tau_i - 1`. The objective value of a schedule is

```text
sum over vessels i of  max( demurrage_i x (tau_i - D_i),  dispatch_i x (tau_i - D_i) )
  + SHIFTING_COST x (number of shifted vessels)
```

`D_i` is `finish_laytime`.
- If `tau_i > D_i`, the first term is positive (demurrage).
- If `tau_i < D_i`, the second term is negative (dispatch reward).

Because of dispatch, the objective value can be negative.

## Main operational rules

The full model is given in Sections 3 and 4 of the paper. In short:

**Berth occupancy**
- A berth serves at most one vessel at a time.
- A vessel occupies its berth from the start of its berthing pilotage until it finishes unloading there.
- The berthing pilotage starts at or after `arrival_time` and within a `BERTHING_TIME_WINDOWS` window.
- Unloading starts `berthing_time` after the start of the pilotage.

**Brands**
- A vessel unloads its brands one at a time, in an order chosen by the schedule.
- A brand can be unloaded only at a berth with a positive efficiency for that brand.

**Shifting**
- A vessel can be shifted at most once, to another berth in its `BERTHS` list, while it is being unloaded.
- The shifting pilotage takes `shifting_time`.
- The vessel must unload for at least `before` time units at its first berth and at least `after` time units at its second berth.
- A brand can be split between the two berths.

## Files other than the instances

### `instance_metadata.csv`

One row per instance.

| Column | Description |
|---|---|
| `instance` | paper identifier (file name) |
| `size` | size class (S, M, L, XL) |
| `berths`, `vessels`, `brands` | `B`, `N`, `K` |
| `brands_per_vessel` | mean number of brands per vessel |
| `horizon_days`, `horizon_time_units` | planning horizon length (`T` = days x 144) |
| `maintenance_intervals` | number of `MAINTENANCE` records |
| `maintenance_loss_pct` | share of the unloading capacity lost to maintenance over the horizon, averaged over the berths (%) |

### `results.csv`

The results of the paper (Table D.2), in the scaled cost unit.

| Column | Description |
|---|---|
| `best_known_obj` | best objective value found by the four methods |
| `mip_obj`, `mip_lb`, `mip_time_s`, `mip_status` | time-window MIP solved by CPLEX (time limit 3,600 s) |
| `bnp_obj`, `bnp_lb`, `bnp_time_s`, `bnp_status` | branch-and-price (time limit 3,600 s) |
| `event_dp_obj`, `event_dp_time_s`, `event_dp_status` | event-based DP (memory limit 32 GB) |
| `rolling_dp_obj`, `rolling_dp_time_s` | event-based rolling DP |

Status values:
- `optimal`: proven optimal.
- `time_limit`: stopped at the time limit.
- `memory_limit`: stopped at the memory limit and returned the best schedule without shifting.
- `no_schedule`: no feasible schedule found.

An empty cell means no value.
