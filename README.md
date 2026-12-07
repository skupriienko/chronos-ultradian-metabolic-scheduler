# chronos-ultradian-metabolic-scheduler

Open-Source (MIT) **Chronobiology & Ultradian Metabolic Scheduler** with `#![forbid(unsafe_code)]` Rust parity core and zero-dependency Python 3.11+ engine:

1. **Chronos**: Chronotype (`lark`, `owl`, `third_bird`) peak/trough task-type matcher.
2. **Metabolic Time Manager (#208)**: Cognitive ATP budget and `90/20` ultradian block packer.
3. **Hormesis (#194)**: Progressive stress-recovery calibrator.
4. **Aequilibrium (#203)**: Burnout homeostasis controller.
5. **Biorhythmic Code (#184)**: Circadian commit defect-risk scorer.

## Quick Start

```bash
cargo test --manifest-path rust/Cargo.toml
PYTHONPATH=src python3 -m chronos_ultradian_metabolic_scheduler.cli match-chronotype --chronotype lark --hour 9 --task deep_work
PYTHONPATH=src pytest -W error
```

## License

MIT License (`LICENSE`).
