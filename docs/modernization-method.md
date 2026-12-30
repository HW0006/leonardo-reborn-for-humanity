# 現代化方法——從草圖到能用的產品 | Modernization Method — From Sketch to Usable Product

把一張達文西草圖變成今天能用的東西的可重複方法。達文西的機構邏輯通常是對的；他缺的是馬達、現代材料、標準化尺寸與模擬。
The repeatable method used to turn a Leonardo da Vinci sketch into something usable today. Leonardo's mechanism logic is usually sound; what he lacked was motors, modern materials, standardized dimensions, and simulation.

## 第 1 步——先數位化，不要直接動手做 | Step 1 — Digitize first, don't start building

- 把草圖描進 CAD（Fusion 360 / SolidWorks 或同等工具）。
  Trace the sketch into CAD (Fusion 360 / SolidWorks or equivalent).
- 補上達文西沒標的尺寸、比例與公差——他的圖傳達的是組裝方式，不是量測值。
  Add the dimensions, scale, and tolerances Leonardo never marked — his drawings communicate assembly, not measurements.
- 在 CAD 裡重建他的分解圖，確認組裝順序與零件關係。
  Rebuild his exploded view in CAD to confirm assembly order and part relationships.
- 在花任何材料錢之前，先抓出干涉、不可能的接頭與明顯弱點。
  Catch interference, impossible joints, and obvious weak points before spending anything on materials.

## 第 2 步——先模擬，再列印小模型 | Step 2 — Simulate, then print a small model

- **FEA（有限元素分析）：** 哪根桿件先彎或先斷，在多大載重下？
  **FEA (finite element analysis):** which member bends or breaks first, and at what load?
- **CFD（計算流體力學）：** 螺旋、幫浦或傘面，是否真的能帶動足夠的水或空氣？
  **CFD (computational fluid dynamics):** does the screw, pump, or canopy actually move enough water or air?
- 先在電腦裡便宜地失敗——很多次——再用 3D 列印做小比例模型，證明機構真的照圖動得起來。
  Fail cheaply in the computer first — many iterations — then 3D-print a small-scale model to prove the mechanism actually moves as drawn.

## 第 3 步——只換三個關鍵零件 | Step 3 — Swap only three key parts

| 達文西時代的瓶頸 Bottleneck in Leonardo's time | 現代換法 Modern swap | 為什麼重要 Why it matters |
|---|---|---|
| 動力：人力、獸力、水輪 Power: human muscle, animals, waterwheels | 無刷電動馬達 + 電池 / 太陽能 Brushless electric motor + battery / solar | 最大的一個解鎖；多數「不可能」的設計是受限於動力，不是受限於想法 The single biggest unlock; most "impossible" designs were power-limited, not idea-limited |
| 關節：木軸、繩索、直接摩擦 Joints: wooden shafts, rope, direct friction | 標準軸承、模組齒輪、標準扣件 Standard bearings, modular gears, standard fasteners | 減少摩擦損失，增加可重複性與可維修性 Cuts friction losses, adds repeatability and repairability |
| 控制：手動調整、操作者經驗 Control: hand adjustment, operator experience | 感測器 + 微控制器（流量、水位、載重、傾斜）Sensors + microcontroller (flow, level, load, tilt) | 自動停機、載重警告、非專家也能穩定操作 Automatic shut-off, load warnings, stable operation by non-experts |

材料也隨之改變：木頭與布 → 碳纖維、鋁、工程塑膠（HDPE/PVC、3D 列印聚合物），用在能減重或提高強度的地方——但前提是本地可製造性（核心篩選標準之一）仍然成立。
Materials change alongside these: wood and cloth → carbon fiber, aluminum, engineering plastics (HDPE/PVC, 3D-printed polymers) where they cut weight or raise strength — but only where local manufacturability (a core screening criterion) still holds.

## 第 4 步——換掉過時的用途 | Step 4 — Change the outdated purpose

保留機構；換掉被歷史淘汰的用途。
Keep the mechanism; replace the use history has made obsolete.

- 裝甲車輛傳動 → 載重分配的教學模型（車輛本身作為武器被排除）
  Armored-vehicle transmission → teaching model for load distribution (the vehicle itself is excluded as a weapon)
- 金字塔降落傘 → 無人醫療物資空投箱（不是載人降落傘）
  Pyramidal parachute → unmanned medical-supply airdrop box (not a human parachute)
- 空氣螺旋 → 旋翼升力的教學模型（它能運作的後代——螺旋槳——已經存在）
  Aerial screw → rotor-lift teaching model (its working descendant, the propeller, already exists)

一個重生設計的地位，來自它今天做的工作，而不是它對原始草圖的忠實程度。
A revived design earns its place by the work it does today, not by fidelity to the original sketch.

## 驗證規則 | Validation rule

任何性能數字，在原型實測之前都不以事實發布。來自模擬或頁面計算的估算，永遠標示為 **粗估（rough estimate）**。安全關鍵用途（人走的橋、任何健康相關用途）在任何現場使用之前，都需要載重 / 投放測試，並對照適用的安全標準審查。
No performance number is published as fact until a prototype measures it. Estimates from simulation or page calculations are always labeled **rough estimate**. Safety-critical uses (bridges people walk on, anything health-related) require load/drop testing and review against applicable safety standards before any field use.
