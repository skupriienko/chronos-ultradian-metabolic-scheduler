# chronos-ultradian-metabolic-scheduler

[![CI](https://github.com/skupriienko/chronos-ultradian-metabolic-scheduler/actions/workflows/ci.yml/badge.svg)](https://github.com/skupriienko/chronos-ultradian-metabolic-scheduler/actions/workflows/ci.yml)
![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)
![Safe Rust](https://img.shields.io/badge/rust-forbid(unsafe__code)-orange.svg)
![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)
![MCP 2026-07-28](https://img.shields.io/badge/MCP-2026--07--28-purple.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
[![Try Live](https://img.shields.io/badge/Try%20Live-skupriienko.github.io%2F%23ai--lab-teal.svg)](https://skupriienko.github.io/#ai-lab)

> Zero-dependency Chronobiology & Ultradian Metabolic Scheduler: Chronos chronotype matcher, 90/20 ATP block packer, Hormesis stress calibrator, Aequilibrium burnout controller, and Biorhythmic commit risk scorer with Pure Safe Rust core.

## Why It Exists

Scheduling deep analytical work against biological troughs or packing back-to-back sessions without ultradian recovery degrades output and spikes defect rates. `chronos-ultradian-metabolic-scheduler` models chronotype energy curves, 90/20-minute cognitive ATP blocks, hormetic stress zones, burnout homeostasis, and circadian commit risk.

## First-Principles Architecture

- **`engine.py` & `models.py`**:
  - `match_chronotype_slot` & `chronotype_energy_score` — Chronotype (`lark`, `owl`, `third_bird`) peak/trough task-type matcher.
  - `pack_ultradian_schedule` — Cognitive ATP budget and `90/20` ultradian work/recovery block packer.
  - `calibrate_hormesis` — Progressive stress-recovery zone calibrator.
  - `aequilibrium_burnout_risk` — Burnout homeostasis controller.
  - `biorhythmic_commit_risk` — Circadian commit defect-risk scorer.
- **`rust/`**: `#![forbid(unsafe_code)]` Pure Safe Rust parity core.
- **`cli.py` & `mcp_server.py`**: 6 CLI subcommands (`match-chronotype`, `pack-ultradian`, `hormesis`, `aequilibrium`, `biorhythm-risk`, `license`) and 6 MCP tools.

## Installation

```bash
pip install "git+https://github.com/skupriienko/chronos-ultradian-metabolic-scheduler.git"

# Optional: build the Pure Safe Rust worker core
cargo build --release --manifest-path rust/Cargo.toml
```

## CLI Quickstart

```bash
chronos-ultradian-metabolic-scheduler match-chronotype --chronotype lark --hour 9 --task deep_work
chronos-ultradian-metabolic-scheduler biorhythm-risk --hour 2 --fatigue 0.8
```

## Python API Quickstart

```python
from chronos_ultradian_metabolic_scheduler import (
    aequilibrium_burnout_risk,
    match_chronotype_slot,
)

slot = match_chronotype_slot(chronotype="lark", hour=9, task_type="deep_work")
burnout = aequilibrium_burnout_risk(weekly_hours=52, recovery_hours=10)
```

## MCP Server Configuration

Add `chronos-ultradian-metabolic-scheduler-mcp` (`protocolVersion: 2026-07-28`) to any stdio-compatible MCP client:

```json
{
  "mcpServers": {
    "chronos-ultradian-metabolic-scheduler": {
      "command": "chronos-ultradian-metabolic-scheduler-mcp",
      "args": []
    }
  }
}
```

## License

Released under the **MIT** License. See [`LICENSE`](LICENSE) for full terms.
