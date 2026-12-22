# HeatSink Lab

**Interactive microchannel heat-sink design explorer** — compare smooth, cylindrical pin-fin and tapered pin-fin geometries by thermal resistance, pressure drop and performance evaluation criterion (PEC), live in the browser.

Built by **Aiman Naveed** (BS Physics, University of Gujrat) for the Computational Science Challenge 2026 (Engineering Simulations track).

## Run it

No build step, no dependencies. Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## What it does

- Sliders for inlet velocity, taper angle, heat flux, channel width and height
- Live metrics: thermal resistance (K/W), pressure drop (kPa), PEC vs smooth channel, Reynolds and Nusselt numbers, wall temperature-rise estimate
- Velocity-sweep chart (thermal resistance + pressure drop) drawn on canvas
- Side-by-side geometry comparison table with best-PEC verdict
- CSV export of the velocity sweep for further analysis

## Model

Analytical, educational model — water at ~20 °C:

- Hydraulic diameter from channel width/height
- Laminar developing-flow Nusselt correlation (Hausen type)
- Friction-factor pressure drop (`f = 64/Re`) with geometry form-drag multipliers
- Fin area-enhancement factors; taper reduces drag faster than it reduces area, which is the trade-off the PEC captures
- Conduction + caloric resistance terms added to convective resistance

These are design-exploration estimates, **not** CFD results and not a substitute for COMSOL/CFD validation. The project is new code written for this hackathon, inspired by the author's earlier microchannel research; no earlier code or data is reused.

## Tech

Single self-contained HTML file: vanilla JavaScript, canvas charts, zero external assets or libraries. Core physics functions are pure and unit-testable in Node.

## License

MIT — see `LICENSE` if included in the repository, otherwise all code is original work by the author.
