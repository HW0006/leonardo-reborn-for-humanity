# Leonardo Reborn for Humanity

*達文西重生專案*

Reviving Leonardo da Vinci's engineering designs into usable modern products — chosen for maximum benefit to humanity, not for novelty.

> **Principle: Don't replicate antiques — revive the purpose.**
> Keep Leonardo's mechanism logic, and replace the three things the 15th century lacked: power, materials, and precision/control. If a design's original purpose has been made obsolete by history, we don't force it into a product.

This is a public showcase: public explanations and results only. Runnable code, detailed build files, and scoring internals stay private until each project is explicitly approved for release.

---

## ⭐ MOST IMPORTANT — Materials, Communication & AI Help

**Start here: [⭐ MOST IMPORTANT — Materials, Communication & AI Help](docs/materials-communication-ai.md)**

For each flagship project, that document covers the three things that decide whether a revived design actually helps people:

1. **Materials** — exactly what is needed, with specific examples, and whether it can be obtained locally
2. **Communication** — who must be in conversation (local makers, water NGOs, disaster relief groups, clinics, test sites, suppliers) for field requirements, safety standards, test feedback, and deployment logistics. *No organization has been contacted yet — it is a coordination plan, not a partner list.*
3. **AI help** — CAD/exploded views, FEA/CFD simulation, BOM cost optimization, sensor-based predictive maintenance, translation and pictorial assembly instructions, field feedback analysis, and safety validation support

### Contents

- ⭐ [MOST IMPORTANT — Materials, Communication & AI Help](docs/materials-communication-ai.md)
- [Priority Products — candidate pool and priority list](docs/priority-products.md)
- [Modernization Method — from sketch to usable product](docs/modernization-method.md)
- [90-Day Roadmap — to the first working prototype](docs/roadmap-90-days.md)

---

## How products are chosen

Every candidate design from the Codex Atlanticus, the Madrid Codices, and Leonardo's other notebooks is scored on four criteria:

| Criterion | What it asks |
|---|---|
| Reach | If we build one, how many people does it help — dozens, or hundreds of thousands? |
| Life-saving urgency | Does it solve an inconvenience, or an emergency: no drinking water, a cut-off bridge, medicine that can't get through? |
| Local manufacturability | Can it be built and repaired on site, in a remote or disaster-hit area, with locally available materials and tools? |
| Cost | Cheaper is better. A design only wealthy regions can afford scores lower on benefit. |

### Exclusion list

- **No weapons.** Giant crossbows, siege engines, and artillery designs are excluded. Only transmission-mechanism knowledge that can be transferred to civilian use is retained.
- **No manned ornithopter.** Human muscle power is a hard physical limit. The modern version is limited to small biomimetic drone research and teaching models — we do not claim it can carry a person.
- No pure display replicas with no practical use.

---

## The flagship three

### 1. Solar Archimedes-Screw Water Pump — Benefit score 94

- **Original design:** The Archimedes screw water-lifting device Leonardo drew repeatedly in his hydraulic notebooks (waterwheel + screw lifting mechanism).
- **Original bottleneck:** Powered by human muscle or a waterwheel, so output was small; wooden screws leaked badly against the tube wall, so efficiency was low.
- **The modern three swaps:**
  - Power: human / waterwheel → solar panel + small brushless motor (runs off-grid)
  - Materials: wood → plastic tube + 3D-printed or injection-molded screw, with tight clearances and low weight
  - Control: watching the water level by eye → simple level/flow sensing, with dry-run auto shut-off protection
- **Benefit estimate (rough estimate):** Under the project page's default conditions, roughly **13,380 L/day**, enough basic daily water for about **668 people** — *this is a rough estimate only; actual output depends on lift height, sunlight, and tube diameter, and must be confirmed by prototype measurement.*
- **Who benefits most:** Off-grid and water-scarce communities, rural irrigation, and temporary water supply after disasters.

### 2. Tool-Free Self-Supporting Rescue Bridge — Benefit score 91

- **Original design:** Leonardo's self-supporting bridge, held up by interlocking poles and friction — no nails, no ropes.
- **Original bottleneck:** Pole dimensions relied on craftsman experience, with no load standard; assemble it in the wrong order and it collapses.
- **The modern three swaps:**
  - Power: no power needed — what changes is the crew: standardized members let 4–6 people assemble it
  - Materials: raw logs → aluminum tubes or standard-dimension timber, with color/number markings
  - Control: experience → a printed assembly-sequence card and a marked load limit, with load paths verified in CAD first
- **Who benefits most:** Communities cut off by floods or earthquakes; temporary pedestrian crossings, exhibition and worksite access.

### 3. Pyramid-Parachute Medical Airdrop Box — Benefit score 84

- **Original design:** Leonardo's pyramidal parachute sketch (a cone of cloth over a wooden frame).
- **Original bottleneck:** The wooden frame was heavy, cloth strength and airflow were uncertain, and there was no test data showing the descent rate was safe.
- **The modern three swaps:**
  - Power: no power needed, gravity does the work — what changes is descent control
  - Materials: wooden frame + coarse cloth → lightweight nylon canopy + a foldable cushioned cargo box
  - Control: none → small-scale drop tests measuring descent speed and landing impact, scaling the load up step by step
- **Purpose change:** It does not carry people. It airdrops medicine, vaccines, and small medical supplies to places roads can't reach.
- **Who benefits most:** Remote mountain and island communities and disaster zones that vehicles can't reach and time can't wait for.

See [docs/priority-products.md](docs/priority-products.md) for the full candidate pool and priority list.

---

## The 4-step rebirth method

1. **Digitize first — don't start building.** Trace the sketch into Fusion 360 / SolidWorks, add the dimensions and tolerances Leonardo never marked, and use his exploded views to confirm assembly order. Catch interference and weak points first.
2. **Simulate, then print a small model.** FEA shows which member breaks first; CFD shows whether a screw or canopy actually moves enough fluid. Fail 20 times in the computer, then 3D-print a small-scale model to prove the mechanism moves.
3. **Swap only three key parts.** Power (human crank → motor), joints (wooden shaft friction → standard bearings), and control (hand speed adjustment → sensors + a microcontroller).
4. **Change the purpose, not just the parts.** Keep the mechanism, replace the outdated use — that's what makes it a product.

Details: [docs/modernization-method.md](docs/modernization-method.md)

---

## 90-day roadmap

The first prototype is the **Solar Archimedes-Screw Water Pump**: highest benefit score, most mature mechanism, lowest cost, and the easiest to verify by measurement.

- **Days 1–30:** Digitization + simulation + small printed model; check the output estimate
- **Days 31–60:** Full-size Prototype 1, solar + motor version; measure L/day and lift height
- **Days 61–90:** Fix clearances and power draw based on measurements; finish the assembly card and cost sheet; publish measured results

Details: [docs/roadmap-90-days.md](docs/roadmap-90-days.md)

---

## In one sentence

Leonardo lacked motors, modern materials, and computer simulation — not ideas. Add those three, filter by maximum benefit to humanity, and a set of his sketches becomes products that can help people today.
