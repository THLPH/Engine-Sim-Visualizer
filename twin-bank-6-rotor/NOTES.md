# Twin-Bank 6-Rotor Wankel — Design Notes & Decision Log

> **Single-file app:** [`index.html`](./index.html) (consolidated from `og6rotor.html` → `twin-bank-6-rotor-engine.html` → `engine2.html` → `engine3.html` → `engine4.html`). Requires internet for Three.js and web font CDNs.

---

## 1. Current State — Real-Time Twin-Turbo 6-Rotor Simulator

Opens straight into the live simulator (default: **street twin-turbo on pump 98**, turbos toggleable off under `Build`), with the 3D engineering workbench 1 click away under **`Design`**.

### Key Engineering Constants & Math
- **Displacement:** `4.20 L` total (two 3-rotor banks, **18 chambers**).
- **Epitrochoid bore:** $x = R\cos t + e\cos 3t$, $y = R\sin t + e\sin 3t$ (`R = 105 mm`, `e = 15 mm`, width `b = 85.5 mm`, bank spacing `D = 320 mm`, `CR = 10:1`).
- **Involute gear train (`20°` pressure angle):** `zb = 44T` pinions, `zo = 48T` output, `zi = 24T` idler; output gear offset **`8.4 mm` right** so teeth mesh without locking.
- **Bank stagger (`60°`):** Drops peak-to-peak torque ripple from **78% → 5%** (one pulse every `60°` = V12 firing frequency, **`750 Hz @ 7,500 rpm`**).
- **Physics loop:** All 18 chambers + per-bank air paths (`throttle`, `plenum`, `manifold`, `downpipe`, `silencer`) stepped at **`24,000 Hz`**.

---

## 2. Evolution & Benchmarks

### Milestone 1: Engineering Workbench & Geometry/Gear Fixes
- Fixed original prototype's 60° phase error, ~37 mm housing clash, reversed left-bank spin direction, and gear overlap (`8.4 mm` offset).
- Added orbit/cutaway/explode 3D view, dimensioned 2D chamber cross-section, and scrubbable `P`, `P-V`, and `Torque` charts.

### Milestone 2: Real-Time 18-Chamber Physics & Apex Seal Wear
- **Decision — `Sim first, game later`:** Live physics, `Relaxed`/`Real`/`Brutal` realism modes, breakage, and future-proofed boost slots ahead of game mechanics.
- Live pull matched M1 estimate (**`496 kW / 665 hp`**).
- Procedural WebAudio exhaust pulses + gear whine + starter + knock *(verified by waveform only)*, **1/500×** slow-mo, orange exhaust glow (`1,109 °C`).
- Broken apex seal costs **~25% torque**, appears on compression test, and supports rebuild (`Brutal` repro @ ~44° spark / 89 oct / 3,500 rpm WOT breaks seal in ~4 s).

### Milestone 3: Modular Fuel/Induction & Twin Turbos
- Swappable `FUELS` data rows: **Pump 91 / 95 / 98**, **E85** (`RON 107`, `AFR 9.8`, `LHV 29.3 MJ/kg`), **E100** (`RON 109`, `AFR 9.0`, `LHV 26.9 MJ/kg`) with flow-limited injectors (~50% higher ethanol demand).
- Plug-in twin turbos (`makeTurbo`, one per bank): shaft inertia, lag, wastegate, toggleable BOV (**compressor surge** on lift), intercooler, 3D rear-view turbos, and an **over-spin grace window** instead of instant death (`62 mm` wheel @ 2 bar E85 fails in ~8 s).

| Setup (`10:1` compression) | Peak Power |
|---|---:|
| No turbos, pump 98 | ~665 hp |
| Street turbo, pump 98, 0.6 bar | ~955 hp |
| Track turbo, E85, 1.2 bar | ~1,300 hp |
| Full send, E85, 2.0 bar | ~1,660 hp |

### Milestone 4: Launch Control & Anti-Lag
- Hold **`L`** (or `Launch`) for spark-cut launch hold.
- **Anti-lag (`Off` / `Mild` / `Hard`):** Real physics — skipped sparks, heavy retard, throttle air bleed → exhaust manifold combustion, glowing pipes, flames, kept spool. Fixed `Hard` rev-hang bug; `5 s` off-throttle cap + overheat guard; **~15% turbo wear** per `Hard` launch test under `Real`.

| Benchmark (`E85 @ 1.2 bar`) | Anti-Lag Off | Anti-Lag Hard |
|---|---:|---:|
| Boost on launch release | None | **`1.19 bar`** |
| Time to full boost (launch) | `0.34 s` | **Immediate** |
| Boost left after 1.5 s lift | Deep vacuum | **`1.01 bar`** |
| Recovery to full boost | `0.73 s` | **`0.22 s`** |

---

## 3. Deferred / Future Revisions
- **Bridge & peripheral ports** (`brap` idle & overlap tuning).
- **Vehicle integration & challenges** (after simulator core).
- **`2040 EGGi Fukurou – 1 of 1` (`RF45H-PTT` H2 draft):** Independent concept (4.5 L flat twin-bank 6-rotor, compressed H2, `'Talon'` twin e-VGT, `1,680 bhp @ 10,000 rpm`, `1,250 kg` graphene MR). Kept separate for a future hydrogen module (volumetric intake displacement + tank sizing critique: ~1.8 kg/min flat-out = ~3 min per 5–6 kg tank; polycarbonate softens ~150 °C; `48:52` bias → `~42:58`; *fukurou* = earless owl vs. *mimizuku* / *menfukurou*).