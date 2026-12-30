# 90 天路線圖——做出第一個能運作的原型 | 90-Day Roadmap — To the First Working Prototype

**第一個原型：太陽能阿基米德螺旋抽水機（Solar Archimedes-Screw Water Pump）**（效益分數 94——受益人數與急迫性最高、機構最成熟、成本最低、最容易用實測驗證）。
**First prototype: the Solar Archimedes-Screw Water Pump** (benefit score 94 — highest reach and urgency, most mature mechanism, lowest cost, easiest to verify by measurement).

## 第 1–30 天——數位化與模擬 | Days 1–30 — Digitize and simulate

- 把達文西的阿基米德螺旋幾何描進 CAD；設定管徑、螺旋螺距與目標揚程。
  Trace Leonardo's Archimedes screw geometry into CAD; set tube diameter, screw pitch, and target lift height.
- CFD 檢驗流量；FEA 檢驗軸與螺旋在載重下的受力。
  CFD check on flow rate; FEA check on shaft and screw under load.
- 3D 列印小比例模型；驗證機構轉動順暢、真的能提水。
  3D-print a small-scale model; verify the mechanism turns freely and actually lifts water.
- 檢驗標題估算：在專案頁面預設條件下，粗估約為 13,380 公升/日（~13,380 L/day，約 668 人的基本每日用水）。**這只是粗估**——這個階段的工作就是找出模擬能接近它到什麼程度。
  Check the headline estimate: under the project page's default conditions the rough estimate is ~13,380 L/day (about 668 people's basic daily water). **This is a rough estimate only** — this phase's job is to find out how close simulation gets to it.
- 起草第一份材料清單（BOM）與成本表。見 ⭐ [材料、溝通與 AI 協助 | Materials, Communication & AI Help](materials-communication-ai.md)。
  Draft the first bill of materials (BOM) and cost sheet. See ⭐ [Materials, Communication & AI Help](materials-communication-ai.md).

**退出標準：** CAD 模型 + 模擬結果 + 會動的小模型；決定是否進行全尺寸。
**Exit criteria:** CAD model + simulation results + moving small model; go/no-go on full size.

## 第 31–60 天——全尺寸原型 1 號 | Days 31–60 — Full-size Prototype 1

- 建造全尺寸抽水機：PVC/HDPE 管、全長螺旋、無刷馬達、太陽能板 + 電池、標準軸承、食品級密封件。
  Build the full-size pump: PVC/HDPE tube, full-length screw, brushless motor, solar panel + battery, standard bearings, food-grade seals.
- 台架測試：實測流量（換算每日公升數）、揚程、耗電、無水空轉行為。
  Bench test: measured flow (L/day equivalent), lift height, power draw, dry-run behavior.
- 加上簡單的水位 / 流量感測與無水空轉自動停機。
  Add simple level/flow sensing and dry-run auto shut-off.
- 記錄每一次失敗與修正；讓 CAD 模型與 BOM 跟實際做出的東西一致。
  Record every failure and fix; update the CAD model and BOM to match what was actually built.

**退出標準：** 原型 1 號靠太陽能運作一整天；實測出水量已記錄（不管數字是多少——實測勝於估算）。
**Exit criteria:** Prototype 1 runs a full day on solar power; measured output recorded (whatever it is — measured beats estimated).

## 第 61–90 天——修正、記錄、發布成果 | Days 61–90 — Fix, document, publish results

- 修正實測發現的最大問題（通常是：螺旋與管壁的間隙 / 漏水、耗電、密封件磨損）。
  Fix the top measured problems (typically: screw–tube clearance/leakage, power draw, seal wear).
- 只有在實測證明有必要時，才做原型 2 號的變更。
  Build Prototype 2 changes only if measurements justify them.
- 製作圖解組裝卡（分解圖、一步一步、文字最少），讓當地製造者能建造與維修。
  Produce the pictorial assembly card (exploded view, step-by-step, minimal text) so a local maker can build and repair one.
- 在這個 repo 發布實測成果——出水量、成本、故障模式。只放公開說明與成果；詳細製作檔案保持私有，直到被明確批准發布。
  Publish measured results — output, cost, failure modes — in this repository. Public explanations and results only; detailed build files stay private until explicitly approved for release.
- 根據實測成果與現場回饋，決定下一個原型：無釘緊急橋的載重測試，或抽水機的第二輪迭代。
  Decide the next prototype: No-Nail Emergency Bridge load testing, or a second water-pump iteration, based on measured results and field feedback.

## 第 90 天的成功長什麼樣 | What success looks like at Day 90

一台能運作的太陽能抽水機，附 **實測**（不是估算）的出水量、已知的成本、一張陌生人能照著做的組裝卡，以及一份誠實的「還有什麼不行」清單。是這個——不是一個完美產品——證明了重生方法行得通，也是之後每個設計的範本。
One working solar water pump, with **measured** (not estimated) output, a known cost, an assembly card a stranger can follow, and an honest list of what still doesn't work. That — not a perfect product — is the proof that the rebirth method works, and the template for every design after it.
