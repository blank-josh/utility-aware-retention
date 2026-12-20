<div align="center">

# Utility-Aware Retention for Time-Series Telemetry

### Requirements

> A simulation framework for comparing eviction policies under a bounded telemetry-buffer capacity.

[![Python](https://img.shields.io/badge/Python-Research-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![IoT](https://img.shields.io/badge/Domain-IoT%20Telemetry-0F9D58)](#overview) [![Research](https://img.shields.io/badge/Focus-Data%20Retention-6A5ACD)](#evaluation-metrics)

[Overview](#overview) • [Policies](#retention-policies) • [Results](#pilot-results) • [Setup](#getting-started)

</div>
lity-Aware Retention for Time-Series Telemetry

> A simulation framework for comparing eviction policies under a bounded telemetry-buffer capacity.

This project explores a utility-aware retention policy for resource-constrained time-series systems. Rather than retaining records only by arrival order or recent access, the proposed policy combines signals such as recency, access frequency, and record importance when choosing which record to evict.

## Why this problem matters

Telemetry streams can exceed the memory available on an edge device or bounded buffer. A retention policy must decide which records are most valuable to preserve for later inspection or analysis.

## Policies compared

The repository includes implementations of:

- Least Recently Used (LRU)
- First In, First Out (FIFO)
- Least Frequently Used (LFU)
- CLOCK
- GreedyDual
- Simplified Adaptive Replacement Cache (ARC)
- UtilityAware (proposed)

## Simulation flow

The project defines a shared `Record` structure and an `EvictionPolicy` interface, allowing different policies to run through the same simulator.

```text
Incoming telemetry stream
          |
          v
  Record / importance loader
          |
          v
   Bounded-buffer simulator
          |
          +---- policy decision
          |       ├── retain
          |       └── evict
          v
 Retention and timing metrics
```

## Repository structure

```text
src/
├── schema.py              # Record and EvictionPolicy contract
├── data_loader.py         # Data loading and importance derivation
├── policies/
│   ├── arc.py
│   ├── clock.py
│   ├── fifo.py
│   ├── greedy_dual.py
│   ├── lfu.py
│   ├── lru.py
│   └── utility_aware.py
└── simulation/
    ├── metrics.py
    └── simulator.py
requirements.txt
results/
```

## Getting started

### Requirements

- Python 3.10+
- pandas
- NumPy
- Matplotlib

```bash
git clone https://github.com/blank-josh/utility-aware-retention.git
cd utility-aware-retention
python -m venv .venv

# Windows
.venv\\Scripts\\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

The tracked repository contains the policy and simulation modules, but no top-level experiment runner. Use the simulator through a Python entry point or notebook in your working copy.

## Evaluation

The project includes retention-oriented metrics such as retained importance and high-utility retention, alongside eviction decision-time measurements. For every comparison, report the stream length, buffer capacity, workload, seed, and importance configuration.

## Methodological considerations

- Run every policy against the same input stream and capacity.
- Keep importance derivation consistent across policies.
- Model accesses as explicit events rather than assuming insertion means a record was read.
- Report decision-time overhead as well as retention quality.

## License

No license file is currently listed. Add an explicit license before granting reuse or redistribution rights.
