# Tri-Charged K24 — Design Notes & Decision Log

> **Single-file app:** [`index.html`](./index.html) (consolidated from `ogk24_ish_renameb4comit.html` → `k24_tri_charge_sim.html` → `k24_tri_charge_sim2.html` → `k24_tri_charge_sim3.html`).

---

## 1. Current State — Engine-on-Dyno-Stand (`~851 hp @ 8,950 rpm`)

The vehicle chassis and drivetrain (`1,400 kg ND RF`, `8HP70`, `Ford 8.8`, `OS Giken Super Lock 1.5-way 3.08`, tires, launch/traction control) were stripped out so the app focuses strictly on the engine running on a dyno stand:
- **Controls:** Start/kill, free-rev, hold RPM against dyno brake, and `Run Pull` full sweep (plus `NA`, `supers-only`, and `compound` presets).
- **Verified output:** **`851 hp @ 8,950 rpm` on E85, no knock**.

### Canon Subsystems Modeled
- **Sequential Tri-Charge (with clutched bypasses on both superchargers):** Twin-screw → Centrifugal → **BorgWarner EFR 9280** turbo.
  - EFR 9280 published limits: `91 mm` wheel, `110 lb/min` flow capacity, `117k rpm` shaft speed ceiling.
- **Haltech Nexus R5 Flex Fuel (`E0`–`E85`):** Pulls ignition timing automatically whenever tank ethanol drops below the tuned map.
- **WMI (Water-Methanol Injection):** Cools intake charge and suppresses knock; running dry enters safe mode (e.g., at `7,000 rpm` hold: **`~660 hp → ~475 hp`**).
- **CO2 System (`2×15 lb + 1×10 lb = 40 lb total`):**
  - Live draining tanks.
  - **Mist** cools `IC-2` upstream of the plenum.
  - **Purge** vents visually for show.
  - **Panic pull cord** floods the engine bay, choking the engine in **`~0.3 s`** and blocking restart until cleared.

### Unspecified Details *(Explicitly Marked as Guesses / Placeholders)*
Because the original character write-up didn't specify these values, they are placeholders rather than locked canon:
1. **Peak boost target:** `~25 psi` *(guess — chosen to hit ~851 hp)*
2. **Sequential handoff RPMs:** Twin-screw → centrifugal @ **`3,500 rpm`**, centrifugal → turbo @ **`5,500 rpm`** *(guess)*
3. **Blower sizes & cooler types** *(guess)*
4. **CO2 plumbing:** All 3 tanks modeled on one shared supply line *(guess)*

---

## 2. Evolution & Engineering Decisions

### Baseline → Milestone 1: Audit, Bugfixes & Rebalance
- Fixed 6 UI/logic bugs: race flame CSS override, frozen exhaust dashes, speed-teleporting downshifts/reverse (`gearIsSafe()`), sticky `Shift+W` throttle, valve label CSS specificity, and SVG tach/label/IC-fin alignment.
- Replaced flat torque math with `STEP = 1 / 480` fixed timestep, `ENGINE.naTorque` (VTEC step at `5,800 rpm`), handover hysteresis (`3,500` / `5,500 rpm`), `compressorDragNm`, and `tireMu = 1.4` (`~1,700 hp → ~970 hp Race / ~705 hp Street`, `0–60: 1.4 s → ~3.2 s`).

### Milestone 2: Airflow Model, `IC-2` Relocation & ECU Maps
- **Decision — Sim first, game later:** Deferred audio/drag-strip/catastrophic teardown ideas until real airflow physics and tuning were in place.
- **Decision — 2 intercoolers, relocated (no `IC-3`):**
  ```text
  slot 1 -> IC-1 -> slot 2 -> slot 3 -> IC-2 -> throttle -> plenum
  ```
  Moving `IC-2` immediately upstream of the plenum cools every boost stage (Race @ `24 psi`: turbo outlet **`~300 °F → <100 °F`**).
- Unified NA and 3 independently swappable FI slots (`twin-screw`, `Roots`, `centrifugal`, `turbo`, `e-turbo`, `empty`) with editable 2D **ignition, fuel, and VTC** tables, knock highlights, auto-tune, and dyno A/B hold curve (clearing slot 2 reveals the **`3,500`–`~7,000 rpm`** midrange power hole).

| M2 Preset Benchmark | Peak Power | 1/4-Mile (LC + Auto) |
|---|---:|---:|
| Race tri-charge (E85) | ~1,107 hp | 10.03 s @ 167 mph |
| Compound screw + turbo (E85) | ~1,000 hp | 10.05 s @ 165 mph |
| Street dual super (93 pump) | ~550 hp | 11.74 s @ 139 mph |
| All motor / NA (race gas) | ~285 hp | 12.67 s @ 117 mph |

### Milestone 3: Engine-Only Dyno Stand Pivot
- **Decision — Remove car completely:** Stripped chassis/drivetrain to match the character write-up as a pure engine dyno simulator with real EFR 9280 specs, flex fuel, WMI failsafe, and 40 lb CO2 system.

## 3. Deferred / Planned Next
- Coolant & oil temperatures + part wear/fatigue
- **NOS** (Haltech Nexus R5 supports up to 6 nitrous stages)
- Revisit audio / living heat-glowing schematic after thermal & wear model