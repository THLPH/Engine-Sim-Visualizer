# Tri-Charged K24 — Design Notes & Decision Log

> **Single-file app:** [`index.html`](./index.html) (originally named `k24_tri_charge_sim.html` during prototyping).

## Baseline Prototype Audit (May 2026)

The original prototype visualized a sequential tri-charge K24 schematic (twin-screw + centrifugal + turbo) with Street/Race maps, a tachometer, and SVG plumbing animations.

### Issues Identified for First Fix Pass
1. **Race exhaust flame never turned off** — CSS flicker animation overrode JS opacity, leaving the flame burning at idle and in Street mode.
2. **Frozen exhaust flow** — intake dashes animated, exhaust dashes did not.
3. **Speed-teleporting shifts** — shifting 8th -> 1st at 177 mph snapped speed to 39 mph; shifting to reverse at speed stopped instantly.
4. **Sticky throttle input** — releasing `W` while holding `Shift` left throttle stuck on; tapping `E` interrupted throttle ramp due to keyboard repeat handling.
5. **Valve labels wouldn't recolor** — CSS specificity beat JS updates.
6. **SVG alignment glitches** — off-center tach arc, overlapping RPM/boost labels, intercooler fins floating outside their box.

### Physics & Plumbing Flaws Spotted
- Raw torque scaling implied ~1,700 hp at redline — well beyond what a 2.4L engine realistically swallows at 40 psi.
- Turbo was labeled "stationary" even while Race exhaust flowed straight through the turbine.
- No post-turbo intercooler: hottest 40 psi discharge air flowed straight into the plenum.