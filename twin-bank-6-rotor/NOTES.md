# Twin-Bank 6-Rotor Wankel — Design Notes & Decision Log

> **Single-file app:** [`index.html`](./index.html) (originally evolved through `twin-bank-6-rotor-engine.html` → `engine2.html`). Requires internet for Three.js and web font CDNs.

## Milestone 1: Engineering Workbench & Geometry/Gear Fixes
- Fixed baseline 60° phase error and ~37 mm housing clash using true epitrochoid geometry: $x = R\cos t + e\cos 3t$, $y = R\sin t + e\sin 3t$ with exact inner-envelope flanks.
- Defaults (`4.20 L`): `R = 105 mm`, `e = 15 mm`, `b = 85.5 mm`, `D = 320 mm`, `CR = 10:1`, `zb = 44T`, `zo = 48T`, `zi = 24T`.
- Fixed left-bank spin direction mismatch and offset the output gear **`8.4 mm` right** so gears clear and mesh cleanly.
- **`60°` bank stagger** cuts peak-to-peak torque ripple from **78% → 5%** (one firing every `60°` = V12 pulse rate, `750 Hz @ 7,500 rpm`).

## Milestone 2: Real-Time 18-Chamber Physics & Plumbing Slots
- **Decision — `Sim first, game later`:** Live physics, damage, and future-proofed boost plumbing come before challenges or vehicle drivetrains.
- **Physics core:** All **18 chambers** (6 rotors × 3) plus per-bank air paths (`throttle`, `plenum`, `manifold`, `downpipe`, `silencer`) step at **24,000 Hz**; test pull hit **496 kW (665 hp)** matching M1.
- **Audio & visuals:** Procedural WebAudio from exhaust pulses + gear whine + starter + knock *(verified by waveform only)*; **1/500×** slow-mo; calibrated orange exhaust glow (`1,109 °C` headers).
- **Apex seal wear & realism presets:** `Relaxed` / `Real` / `Brutal` + toggles (damage, heat speed, rev limiter, knock control, overheat shutdown, flooding). Broken seal costs **~25% torque**, appears on compression test, supports rebuild (`Brutal` repro @ ~44° spark / 89 oct / 3,500 rpm WOT breaks seal in ~4 s, stalls ~12 s).
- **Persistence:** Reload resets damage/state; tunes and dyno runs stay in browser storage.

## Deferred Concept Note: `2040 EGGi Fukurou – 1 of 1` (`RF45H-PTT` H2 Draft)
*Kept strictly separate from the current Mazda-independent simulator as a future hydrogen revision:*
- **Powertrain:** 4.5 L flat twin-bank 6-rotor (avoid `"horizontally-opposed"` — piston term), compressed **H2**, `'Talon'` twin **e-VGT**, `1,680 bhp @ 10,000 rpm`, 10-speed automated sequential, City (~500 bhp turbo-off) / Track modes.
- **Chassis:** `EGGi MotorSport`, MR graphene monocoque, `1,250 kg` dry, `48:52` bias *(critique: `~42:58` better for 1,680 bhp MR)*, `"Kire"` aero (~1,000 kg downforce — needs reference speed), polycarbonate engine cover *(critique: softens ~150 °C — use heat-resistant glass or venting)*.
- **Engineering notes:** Rotary geometry separates intake from hot exhaust surfaces (helps avoid H2 pre-ignition), but ~1.8 kg/min H2 consumption flat-out drains a 5–6 kg tank in ~3 min. Name note: Japanese *fukurou* = earless owl, *mimizuku* = great horned owl, *menfukurou* = barn owl (matches cream/brown palette).