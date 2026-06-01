# Instance File Format

Each instance is stored in a single `.txt` file. The file consists of two main parts:

1. Global information
2. Vessel-specific information

## Global section

### INSTANCE

```text
INSTANCE <instance_name>
```

The instance identifier. The distributed file name follows the paper-style ID, such as `bsp_ds1.txt`.

### SIZE

```text
SIZE
N B K
```

- `N`: number of vessels
- `B`: number of berths
- `K`: number of brands

### TIME_RANGE

```text
TIME_RANGE
start end
```

Defines the discrete planning horizon.

### MAINTENANCE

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

### BRAND_BERTH_EFFICIENCY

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

### MINIMUM_WORKING_TIME_BEFORE_AFTER_SHIFTING

```text
MINIMUM_WORKING_TIME_BEFORE_AFTER_SHIFTING
before after
```

Minimum processing-time requirements before and after vessel shifting.

## Vessel section

Each vessel is represented by the following blocks.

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

- `arrival_time`: estimated time of arrival in discrete time units
- `finish_laytime`: contractual finish laytime used to calculate demurrage or dispatch
- `demurrage`: demurrage rate
- `dispatch`: dispatch reward rate
- `berthing_time`: pilotage/berthing operation time
- `shifting_time`: pilotage/shifting operation time

### BRANDS

```text
BRANDS m
brand quantity
...
```

- `m`: number of brands carried by the vessel
- `brand`: brand index
- `quantity`: unloading quantity of the brand

### BERTHS

```text
BERTHS c
b1 b2 ... bc
```

List of compatible berths for the vessel.

### BERTHING_TIME_WINDOWS

```text
BERTHING_TIME_WINDOWS w
start end
...
```

Feasible time windows for starting berthing pilotage. These windows reflect tide-related and terminal operational restrictions.

