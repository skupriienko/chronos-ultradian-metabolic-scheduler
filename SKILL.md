---
name: chronos-ultradian-metabolic-scheduler
description: OSS MIT Chronobiology & Ultradian Metabolic Scheduler combining Chronos chronotype matching, 90/20 ATP block packing, Hormesis stress calibration, Aequilibrium burnout homeostasis, and Biorhythmic Code defect-risk scoring.
---

# chronos-ultradian-metabolic-scheduler

Optimize cognitive scheduling, ATP energy budgets, and circadian code quality with a pure-std `#![forbid(unsafe_code)]` Rust core and zero-dependency Python fallback.

## CLI Usage

```bash
# Match chronotype peak/trough to task type at hour 0..23
chronos-ultradian-metabolic-scheduler match-chronotype --chronotype lark --hour 9 --task deep_work

# Pack tasks into 90/20 ultradian blocks with cognitive ATP budget
chronos-ultradian-metabolic-scheduler pack-ultradian tasks.json --atp-budget 100

# Calibrate Hormesis stress-recovery zone
chronos-ultradian-metabolic-scheduler hormesis --stress 65 --recovery 70

# Evaluate Aequilibrium burnout homeostasis
chronos-ultradian-metabolic-scheduler aequilibrium --load 80 --sleep-hours 7.5 --debt 20

# Score circadian commit defect risk
chronos-ultradian-metabolic-scheduler biorhythm-risk --chronotype lark --hour 2 --loc 350

# Start MCP stdio JSON-RPC 2.0 server (protocol 2026-07-28)
chronos-ultradian-metabolic-scheduler-mcp
```

## MCP Tools (`2026-07-28`)

- `match_chronotype_slot`: Compute energy alignment score for chronotype, hour, and task type.
- `pack_ultradian_schedule`: Pack tasks into 90/20 ultradian blocks within cognitive ATP budget.
- `calibrate_hormesis_zone`: Classify stress/recovery into underload, hormetic, or overstrain.
- `evaluate_burnout_homeostasis`: Compute Aequilibrium burnout risk and mandatory rest advice.
- `score_biorhythmic_commit_risk`: Score circadian commit defect risk from hour and LOC delta.
- `check_license_status`: Inspect OSS MIT license status.
