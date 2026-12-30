# 90-Day Roadmap — To the First Working Prototype

**First prototype: the Solar Archimedes-Screw Water Pump** (benefit score 94 — highest reach and urgency, most mature mechanism, lowest cost, easiest to verify by measurement).

## Days 1–30 — Digitize and simulate

- Trace Leonardo's Archimedes screw geometry into CAD; set tube diameter, screw pitch, and target lift height.
- CFD check on flow rate; FEA check on shaft and screw under load.
- 3D-print a small-scale model; verify the mechanism turns freely and actually lifts water.
- Check the headline estimate: under the project page's default conditions the rough estimate is ~13,380 L/day (about 668 people's basic daily water). **This is a rough estimate only** — this phase's job is to find out how close simulation gets to it.
- Draft the first bill of materials (BOM) and cost sheet. See ⭐ [Materials, Communication & AI Help](materials-communication-ai.md).

**Exit criteria:** CAD model + simulation results + moving small model; go/no-go on full size.

## Days 31–60 — Full-size Prototype 1

- Build the full-size pump: PVC/HDPE tube, full-length screw, brushless motor, solar panel + battery, standard bearings, food-grade seals.
- Bench test: measured flow (L/day equivalent), lift height, power draw, dry-run behavior.
- Add simple level/flow sensing and dry-run auto shut-off.
- Record every failure and fix; update the CAD model and BOM to match what was actually built.

**Exit criteria:** Prototype 1 runs a full day on solar power; measured output recorded (whatever it is — measured beats estimated).

## Days 61–90 — Fix, document, publish results

- Fix the top measured problems (typically: screw–tube clearance/leakage, power draw, seal wear).
- Build Prototype 2 changes only if measurements justify them.
- Produce the pictorial assembly card (exploded view, step-by-step, minimal text) so a local maker can build and repair one.
- Publish measured results — output, cost, failure modes — in this repository. Public explanations and results only; detailed build files stay private until explicitly approved for release.
- Decide the next prototype: No-Nail Emergency Bridge load testing, or a second water-pump iteration, based on measured results and field feedback.

## What success looks like at Day 90

One working solar water pump, with **measured** (not estimated) output, a known cost, an assembly card a stranger can follow, and an honest list of what still doesn't work. That — not a perfect product — is the proof that the rebirth method works, and the template for every design after it.
