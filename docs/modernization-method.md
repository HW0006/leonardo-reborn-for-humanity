# Modernization Method — From Sketch to Usable Product

The repeatable method used to turn a Leonardo da Vinci sketch into something usable today. Leonardo's mechanism logic is usually sound; what he lacked was motors, modern materials, standardized dimensions, and simulation.

## Step 1 — Digitize first, don't start building

- Trace the sketch into CAD (Fusion 360 / SolidWorks or equivalent).
- Add the dimensions, scale, and tolerances Leonardo never marked — his drawings communicate assembly, not measurements.
- Rebuild his exploded view in CAD to confirm assembly order and part relationships.
- Catch interference, impossible joints, and obvious weak points before spending anything on materials.

## Step 2 — Simulate, then print a small model

- **FEA (finite element analysis):** which member bends or breaks first, and at what load?
- **CFD (computational fluid dynamics):** does the screw, pump, or canopy actually move enough water or air?
- Fail cheaply in the computer first — many iterations — then 3D-print a small-scale model to prove the mechanism actually moves as drawn.

## Step 3 — Swap only three key parts

| Bottleneck in Leonardo's time | Modern swap | Why it matters |
|---|---|---|
| Power: human muscle, animals, waterwheels | Brushless electric motor + battery / solar | The single biggest unlock; most "impossible" designs were power-limited, not idea-limited |
| Joints: wooden shafts, rope, direct friction | Standard bearings, modular gears, standard fasteners | Cuts friction losses, adds repeatability and repairability |
| Control: hand adjustment, operator experience | Sensors + microcontroller (flow, level, load, tilt) | Automatic shut-off, load warnings, stable operation by non-experts |

Materials change alongside these: wood and cloth → carbon fiber, aluminum, engineering plastics (HDPE/PVC, 3D-printed polymers) where they cut weight or raise strength — but only where local manufacturability (a core screening criterion) still holds.

## Step 4 — Change the outdated purpose

Keep the mechanism; replace the use history has made obsolete.

- Armored-vehicle transmission → teaching model for load distribution (the vehicle itself is excluded as a weapon)
- Pyramidal parachute → unmanned medical-supply airdrop box (not a human parachute)
- Aerial screw → rotor-lift teaching model (its working descendant, the propeller, already exists)

A revived design earns its place by the work it does today, not by fidelity to the original sketch.

## Validation rule

No performance number is published as fact until a prototype measures it. Estimates from simulation or page calculations are always labeled **rough estimate**. Safety-critical uses (bridges people walk on, anything health-related) require load/drop testing and review against applicable safety standards before any field use.
