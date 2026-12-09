---
title: MB438B 驅動品系（PPL1-γ1pedc，另弱標 PPL1-α2α′2）
created: 2026-12-10
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: medium
---

# MB438B 驅動品系（PPL1-γ1pedc，另弱標 PPL1-α2α′2）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **DAN（多巴胺神經元）**：把多巴胺送進某一格蕈狀體區室的細胞。見 [[e-dopaminergic-neuron]]、[[e-mushroom-body]]、[[c-mb-compartment]]。
- **PPL1-γ1pedc ／ PPL101 ／ MB-MP1**：本品系主要標到的那一型 DAN，支配 γ1 與 pedc 兩格。見 [[e-ppl1-gamma1pedc]]。
- **split-GAL4**：把 GAL4 拆成 AD 與 DBD 兩半。見 [[e-split-gal4]]。
- **「弱標」**：Aso 2014b 表 2 以括號表示的那一類，意思是**弱、隨機，或只在某些報導基因下才看得見**的表現。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**MB438B 是 [[s-aso-2014-mb-architecture]] 表 1 為 PPL1-γ1pedc 列出的品系，但它不是單型工具——依 Aso 2014b 表 2，它另外弱標 PPL1-α2α′2。** 建構為 **AD `R30E11` ／ DBD `R22B12`**；完整基因型（含插入位點）為 **`R30E11-AD @attP40, R22B12-DBD @attP2`**，依 [[s-wang-2026-hunger-aggression-mbon11]] 補充表 S1。

**本庫為什麼需要這一頁：三篇來源用到它，而其中一篇的用法是「刻意不用它」——這一筆比任何正面的用法都更能說明它的限制。** [[s-hige-2015-heterosynaptic-plasticity]] 寫明它**不**用 MB438B，因為 MB438B 的插入位點 `attP40` 與該篇要併用的 LexA 品系相同（兩者會互相干擾），所以該篇改用 [[e-mb320c]]。

**它與 [[e-mb320c]] 共用同一個 DBD（`R22B12-DBD @attP2`），只有 AD 不同。** ※ 推論：所以「用 MB320C 與 MB438B 兩條都看到效果」在排除脫靶上的力道有限——兩條品系的交集是由同一段 DBD 定義的。[[s-wang-2026-hunger-aggression-mbon11]] 把這兩條（加 [[e-mb502b]]）並列為三條確認品系，**沒有討論這一點**。

## 庫內誰用了它

| 來源 | 效應子與操作 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mbon-valence]] | `shibire^ts1^` 阻斷；`dTrpA1` 熱活化代替電擊；MCFO 單細胞形態。**它是該篇表 2 的 31 條裡唯一的 DAN 品系** | 阻斷 → 2 小時嫌惡氣味記憶受損（`MB438B/Shi` 約 **−0.36**，對照 `+/Shi` 約 −0.42、`MB112C/Shi` 約 −0.53；※ 從該篇圖 6 判讀）與嫌惡顏色記憶受損（圖 8）。熱活化代替電擊 → 3 分鐘記憶約 −0.53（對照約 0） |
| [[s-hige-2015-heterosynaptic-plasticity]] | **刻意不用**：該篇指出 MB438B 的插入位點 `attP40` 與要併用的 LexA 品系相同，改用 [[e-mb320c]] | 這是本庫唯一一筆「因為插入位點衝突而換品系」的紀錄，對任何要做雙表現系統實驗的人都適用 |
| [[s-wang-2026-hunger-aggression-mbon11]] | 驅動 `GtACR1` 抑制 PPL101（圖 3d，與 [[e-mb502b]]、[[e-mb320c]] 並列的三驅動品系矩陣） | 抑制它 → 食物圓室裡撲擊頻率比值**上升**（三條品系的 *P* 介於 1.40 × 10⁻⁴ 與 2.77 × 10⁻⁶）。**這是本庫第一筆以這條品系操作「攻擊」這個讀數的紀錄** |

## 引用時的陷阱

1. **它不是單型工具。** 依 Aso 2014b 表 2 它另外弱標 PPL1-α2α′2，所以任何用 MB438B 得到的結果都不能單獨支持「PPL1-γ1pedc 做了 X」。要單型，用 [[e-mb320c]]。
2. **它與 [[e-mb320c]] 共用 DBD**，所以兩條品系不是互相獨立的確認（見「是什麼」）。
3. **插入位點 `attP40` 會與某些 LexA 品系衝突**（[[s-hige-2015-heterosynaptic-plasticity]] 的實例）。要做雙表現系統實驗時要先查這一點。
4. **[[s-aso-2014-mbon-valence]] 的阻斷效果很小。** `MB438B/Shi` 約 −0.36 與對照 `+/Shi` 約 −0.42 只差 0.06（※ 從圖判讀），而該頁的解讀已記下「這張圖的效果量很小，要看縱軸」。引用它時不要寫成「阻斷廢掉記憶」。

## 相關

- 細胞：[[e-ppl1-gamma1pedc]]、[[e-mbon-gamma1pedc]]、[[e-dopaminergic-neuron]]
- 同一型的其他品系：[[e-mb320c]]（單型，較專一）、[[e-mb502b]]、[[e-th-gal4]]
- 其他 PPL1 品系：[[e-mb504b]]、[[e-mb058b]]、[[e-mb099c]]
- 工具：[[e-split-gal4]]、[[e-shibire-ts]]、[[e-dtrpa1]]、[[e-gtacr1]]、[[e-mcfo]]
- 概念：[[c-mb-compartment]]、[[c-us-substitution]]（熱活化代替電擊）
- 主題：[[t-dopamine-to-plasticity]]
- 來源：[[s-aso-2014-mbon-valence]]、[[s-hige-2015-heterosynaptic-plasticity]]、[[s-wang-2026-hunger-aggression-mbon11]]
