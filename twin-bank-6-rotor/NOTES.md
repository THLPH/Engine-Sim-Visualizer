# Twin-Bank 6-Rotor Wankel — Design Notes & Decision Log

> **Single-file app:** [`index.html`](./index.html) (originally `twin-bank-6-rotor-engine.html`). Requires internet for Three.js and web font CDNs.

## Milestone 1: Engineering Workbench & Geometry/Gear Fixes

### Real Wankel Geometry (fixing the original prototype)
The baseline prototype had rotors 60° out of phase poking ~37 mm through the housings at real scale, opposite left-bank spin relative to its gear, and an overlapping centered output gear.

Rebuilt using exact **epitrochoid geometry** in real millimeters:
- Bore equation:
  $$x = R\cos t + e\cos 3t, \quad y = R\sin t + e\sin 3t$$
- Rotor flank: exact inner envelope of the epitrochoid curve so apex seals track the wall cleanly.
- Default dimensions (`4.20 L` total displacement across 6 rotors / 18 chambers):
  - `R = 105 mm`, `e = 15 mm`, rotor width `b = 85.5 mm`, bank spacing `D = 320 mm`, `CR = 10:1`, `rpm = 7500`.

### Gear Train & 8.4 mm Offset
- Involute gears (`20°` pressure angle, Lewis bending stress check): bank pinions `zb = 44T`, output `zo = 48T`, idler `zi = 24T`.
- **8.4 mm output gear offset:** dead center, the output gear clashes directly with the left bank pinion and locks up; shifting it `8.4 mm` right closes the train cleanly.

### Why 60° Bank Stagger Matters
With two 3-rotor banks firing in lockstep (`0°` stagger), torque pulses stack hard. Adding a **`60°` bank stagger** produces one even power pulse every `60°` of shaft rotation:
- Peak-to-peak torque ripple drops from **78% → 5%**.
- **6 firings per revolution = V12 firing frequency** (`750 Hz` at `7,500 rpm`).

## Scope Decision: `Sim first, game later`
Before adding game mechanics (fault-finding scenarios, challenges, full vehicles), lock down the real-time physics simulator, `sim vs real` presets, apex seal damage/rebuilds, and modular forced-induction plumbing slots.