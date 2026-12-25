# Engine-Sim-Visualizer

Interactive single-file browser engine simulators and engineering study notes, organized as a monorepo.

Originally started as `TriChargeK24-Visualizer` (a simple rotating K24 schematic). Both simulators evolved around the same rule: **"sim first, game later"** — real geometry, airflow, fuel burn, and failure modes first; arcade extras later.

## Simulators

| Folder | Engine | Highlights | Notes |
|---|---|---|---|
| [`tricharge-k24/`](./tricharge-k24/) | Sequential Tri-Charged K24/K20 | Engine-on-dyno stand (`~851 hp @ 8,950 rpm` E85), BorgWarner EFR 9280, Haltech Nexus R5 flex fuel, WMI failsafe, 40 lb CO2 mist/purge/panic cord, editable 2D ECU maps | [NOTES.md](./tricharge-k24/NOTES.md) |
| [`twin-bank-6-rotor/`](./twin-bank-6-rotor/) | Twin-Bank 6-Rotor Wankel (`4.20 L`) | Real-time 18-chamber `24 kHz` sim, true epitrochoid geometry, `8.4 mm` offset gear train, `60°` bank stagger (`78% → 5%` ripple), WebAudio pulses, twin turbos, Pump/E85/E100, launch control & anti-lag | [NOTES.md](./twin-bank-6-rotor/NOTES.md) |

## Structure

Each subfolder contains:
- **`index.html`** — one self-contained HTML simulator (open directly in a browser; the 6-rotor 3D view loads Three.js & fonts from CDN).
- **`NOTES.md`** — mechanical logic, equations, benchmarks, decision log, and explicit placeholders/deferred concepts.

## Reading the History as a Study Guide

Every commit corresponds to a real milestone snapshot of the HTML simulator or its design notes, with detailed commit bodies explaining *what* changed and *why* (kinematics, boost staging, epitrochoid clearance, torque ripple, thermal/knock limits, and modular plumbing).

```bash
git log --reverse --stat
```

## Future Roadmap
- **K24:** Coolant/oil temperatures, part wear/fatigue, and Haltech-managed nitrous stages.
- **6-Rotor:** Bridge & peripheral ports (`brap` idle), full vehicle integration, and optional gaseous H2 fuel module (`RF45H-PTT` concept archived in `twin-bank-6-rotor/NOTES.md`).