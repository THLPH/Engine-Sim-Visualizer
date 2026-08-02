# Tri-Charged K24 — Design Notes & Decision Log

> **Single-file app:** [`index.html`](./index.html) (originally evolved through `k24_tri_charge_sim.html` → `k24_tri_charge_sim2.html`).

## Milestone 1: Audit, Bugfixes & Physics Rebalance
- Fixed 6 UI/logic issues: race flame CSS override, frozen exhaust dashes, speed-teleporting shifts (`gearIsSafe()`), sticky `Shift+W` throttle, valve label CSS specificity, and SVG tach/label/IC alignment.
- Replaced flat torque math with `STEP = 1 / 480` fixed timestep, `ENGINE.naTorque` (VTEC step at `5,800 rpm`), handover hysteresis (`3,500` / `5,500 rpm`), `compressorDragNm`, and `tireMu = 1.4` (`~1,700 hp → ~970 hp Race / ~705 hp Street`, `0–60: 1.4 s → ~3.2 s`).

## Milestone 2: Airflow Model, IC-2 Relocation & ECU Maps
- **Decision — Sim first, game later:** Deferred audio/drag-strip/catastrophic teardown ideas to prioritize realistic tuning and ECU tables.
- **Decision — 2 intercoolers, relocated (no `IC-3`):**
  ```text
  slot 1 -> IC-1 -> slot 2 -> slot 3 -> IC-2 -> throttle -> plenum
  ```
  Placing `IC-2` immediately upstream of the plenum cools every boost stage (Race @ `24 psi`: turbo outlet `~300 °F` → `<100 °F`).
- **Core physics:** Switched to airflow and fuel-burn simulation (`stepEngine`, `volumetricEff`, `idealVtc`, `wheelMap`) supporting NA and 3 independently swappable FI slots (`twin-screw`, `Roots`, `centrifugal`, `turbo`, `e-turbo`, `empty`).
- **ECU tables:** Cell-by-cell editable 2D **ignition, fuel, and VTC** maps with live cell tracking, red knock-cell highlighting, and auto-tune.
- **Why the centrifugal stage matters:** Holding the Race curve on the dyno and emptying slot 2 opens a clear midrange power hole from **`3,500` to `~7,000 rpm`**.

### Milestone 2 Reference Benchmarks
| Preset | Peak Power | 1/4-Mile (LC + Auto) |
|---|---:|---:|
| Race tri-charge (E85) | ~1,107 hp | 10.03 s @ 167 mph |
| Compound screw + turbo (E85) | ~1,000 hp | 10.05 s @ 165 mph |
| Street dual super (93 pump) | ~550 hp | 11.74 s @ 139 mph |
| All motor / NA (race gas) | ~285 hp | 12.67 s @ 117 mph |

*Known limitations at M2:* Generic calibrated compressor/knock curves (not real compressor maps yet); warns on knock/maxed injectors/piston speed without part breakage.