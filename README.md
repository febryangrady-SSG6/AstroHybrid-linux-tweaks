# AstroHybrid Linux Scripts, Patches & Tuned Preset

Linux build/run tooling, upstream patch series, matched v5 PGO profile, and tuned `u59-preset.json` for running AstroHybrid on Linux with our modified KytyPS5 fork ([febryangrady-SSG6/KytyPS5 `int22-linux-hybrid`](https://github.com/febryangrady-SSG6/KytyPS5/tree/int22-linux-hybrid)).

No game files or binaries are included.

## Contents
- `Tools/linux/` — Linux build & launch scripts (`astrohybrid.py` with `APS5_PAD_TRIGGER_STATE=1` default for Twin-Frog Gloves on Xbox/generic pads, `build-kyty.sh`, `build-kyty-gpu.py`, `pgo/linux-int22-skygarden-v5.proftext`)
- `preset/u59-preset.json` — Tuned KytyPS5 preset for Sky Garden @ 1440p with Ray Tracing ON
- `Source/` — Upstream AstroHybrid / AnyPS5 / Kyty hybrid patch sets
- `Docs/LINUX.md` — Linux build & usage documentation
