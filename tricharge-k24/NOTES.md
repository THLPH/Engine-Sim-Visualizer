# Tri-Charged K24 — Design Notes & Decision Log

> **Single-file app:** [`index.html`](./index.html) (originally named `k24_tri_charge_sim.html` during prototyping).

## Milestone 1: Audit, Bugfixes & Physics Rebalance

- **6 UI/logic fixes:** race flame CSS override, frozen exhaust dashes, speed-teleporting downshifts/reverse (`gearIsSafe()`), sticky `Shift+W` throttle, valve label CSS specificity, and SVG tach/label/IC-fin alignment.
- **Physics model:**
  - Fixed timestep: `STEP = 1 / 480` s.
  - Naturally aspirated base torque curve (`ENGINE.naTorque`) with the **VTEC high-cam step at 5,800 rpm**.
  - Stage handover hysteresis around `3,500 rpm` and `5,500 rpm`.
  - Compressor parasitic drag (`compressorDragNm`) and charge-density recovery: peak dropped from **~1,700 hp → ~970 hp (Race)** and **~705 hp (Street)**.
  - Tire traction limit (`tireMu = 1.4`): 0–60 mph went from **1.4 s → ~3.2 s** with wheelspin in 1st gear.
  - Turbo pre-spool + lag while exhaust passes through the turbine.
- **Telemetry:** Live dyno chart, 0–60 / 1/4-mile timers, peak HP, VTEC indicator, mobile layout.

## Design Decisions After Brainstorming

After reviewing "go wild" feature proposals (synthesized audio, drag strip ghost racing, engine blow-up teardown, nitrous/anti-lag, living heat-glowing schematic, `IC-3`), three core decisions locked the direction:

1. **Sim first, game later:** Skip arcade/gamey features until real airflow physics, tuning, and ECU maps are solid.
2. **2 intercoolers, placed properly (no `IC-3`):** Rather than adding a 3rd cooler, fix the plumbing — previously *both* intercoolers sat upstream of the turbo, cooling unheated air. Moving `IC-2` directly before the intake plenum cools every boost stage.
3. **K24/K20 Frankenbuild baseline:** "No-budget block with everything top of the line," supporting NA as well as pick-and-choose across all 3 forced-induction slots.