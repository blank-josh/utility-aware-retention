<div align="center">

# Utility-Aware Retention for Time-Series Telemetry

### A bounded-buffer eviction policy that prioritizes useful telemetry.

A Python research prototype comparing a utility-aware retention strategy with conventional cache and buffer-eviction policies for resource-constrained time-series systems.

[Source Code](src/) · [Results](results/)

</div>

---

## Overview

Telemetry systems can produce more measurements than a resource-constrained device can retain. A retention policy decides which records remain in a limited buffer and which records are evicted.

Common strategies such as LRU, FIFO, LFU, CLOCK, GreedyDual, and ARC rely on recency, arrival order, or access frequency. This project explores a utility-aware alternative that considers the importance of telemetry records when making retention decisions.

## Policies Implemented

- **LRU** — evicts the least recently used record.
- **FIFO** — evicts the earliest inserted record.
- **LFU** — uses access frequency.
- **CLOCK** — approximates recency with a reference-bit mechanism.
- **GreedyDual** — uses a cost-aware priority.
- **ARC (simplified)** — combines recency and frequency signals.
- **UtilityAware** — ranks records using a utility score.

## Pilot Results

The repository's current README records the following pilot comparison at N = 2,000 and 10% buffer capacity:

| Policy | Retention accuracy | High-utility hit ratio |
|---|---:|---:|
| LRU | 0.1035 | 0.00 |
| FIFO | 0.1035 | 0.00 |
| LFU | 0.1035 | 0.00 |
| CLOCK | 0.1062 | 0.00 |
| GreedyDual | 0.1035 | 0.00 |
| ARC (simplified) | 0.1035 | 0.00 |
| **UtilityAware** | **0.2214** | **1.00** |

These are pilot results from the documented run, not a general performance guarantee. Consult the notebook and result files for the experimental context and limitations.

## Evaluation Metrics

- **Retention accuracy** — how much of the stream's total importance is represented in the retained buffer.
- **High-utility hit ratio** — the fraction of high-importance records retained.
- **Policy comparison** — evaluates the proposed policy against conventional eviction baselines.

## Project Structure

```text
.
├── src/
│   ├── schema.py
│   ├── data_loader.py
│   ├── policies/
│   │   ├── arc.py
│   │   ├── clock.py
│   │   ├── fifo.py
│   │   ├── greedy_dual.py
│   │   ├── lfu.py
│   │   ├── lru.py
│   │   └── utility_aware.py
│   └── simulation/
│       ├── metrics.py
│       └── simulator.py
├── results/
│   └── results.csv
├── requirements.txt
└── README.md
```

## Getting Started

### Requirements

- Python 3.9+
- pip

### Installation

```bash
git clone https://github.com/blank-josh/utility-aware-retention.git
cd utility-aware-retention

python -m venv .venv
```

Activate the environment:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

The repository contains policy modules and simulation components. Use the notebook-based workflow and source modules to inspect and reproduce the documented experiment; a standalone command-line benchmark runner is not included in this repository snapshot.

## Research Context

This project investigates a practical question: when a telemetry buffer cannot store every incoming record, can a policy preserve more analytically important information than conventional eviction strategies?

The work provides an experimental foundation for studying retention quality in resource-constrained monitoring systems.

## Limitations and Next Steps

- Expand evaluation across additional datasets and workload patterns.
- Report results across multiple random seeds.
- Add ablation studies for the utility score.
- Measure eviction-decision overhead as buffer capacity increases.
- Validate behaviour against real access traces where available.
- Optimize the policy before making edge-deployment scalability claims.

## Authors

G Joshika and Sneh Dongle.

## License

No license is currently specified in this repository. Unless a license is added, standard copyright restrictions apply.
