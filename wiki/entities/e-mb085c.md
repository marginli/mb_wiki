---
title: MB085C 驅動品系（MBON-γ1pedc>α/β，即 MVP2）
created: 2026-12-10
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: medium
---

# MB085C 驅動品系（MBON-γ1pedc>α/β，即 MVP2）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body, MB）**：果蠅腦中把氣味與好壞經驗連起來的構造。**Kenyon 細胞（KC）** 的軸突成束排成幾條「葉」（α、α′、β、β′、γ），每條葉再沿長度切成一格一格的「區室」。見 [[e-mushroom-body]]、[[c-mb-compartment]]。
- **MBON（蕈狀體輸出神經元）**：接收 KC 訊號、推動果蠅靠近或走開的細胞，依樹突所在的區室命名。見 [[e-mbon]]。
- **MVP2 ／ MBON-γ1pedc>α/β ／ MBON11**：本品系標到的那一型，每半腦一顆，放 GABA（抑制性傳遞物質）。三個名字指同一顆細胞；「MVP2」是 Aso 2014a 以前的舊名，「MBON11」是 [[s-wang-2026-hunger-aggression-mbon11]] 與 [[s-charonitakis-2026-dishabituation-circuit]] 用的編號。見 [[e-mbon-gamma1pedc]]。
- **split-GAL4**：把開啟基因的 GAL4 拆成兩半（AD 與 DBD），兩半都在的細胞才有作用，所以標記範圍比單一 GAL4 窄。見 [[e-split-gal4]]。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**MB085C 是 Janelia 為 MBON-γ1pedc>α/β 建立的三條 split-GAL4 之一**（另兩條是 [[e-mb112c]] 與 [[e-mb262b]]；見 [[s-aso-2014-mb-architecture]] 表 1）。建構為 **AD `R52H01` ／ DBD `R52B07`**（依 [[e-split-gal4]] 的對照表，源自 Aso 2014b 表 2）。[[s-wang-2026-hunger-aggression-mbon11]] 的補充表 S1 逐格印出完整基因型，是本庫第一份含插入位點的紀錄：**`R52H01-AD @VK00027, R52B07-DBD @attP2`**。

**本庫為什麼需要這一頁：四篇來源實際用它做實驗，而四篇用的效應子完全不同——阻斷、活化、鈣成像、現在又加上雙向光遺傳與電生理。** 換句話說，**MB085C 是本庫中這一型細胞「功能最多樣」的那一條品系**，而 [[e-mb112c]] 是「阻斷實驗做得最多」的那一條。兩條品系在本庫裡的角色不同，不可互換引用。

**一個值得記下的建構巧合：MB085C 與 [[e-mb262b]] 用的是同一對增強子，只是 AD 與 DBD 對調，連插入位點也不同。** 依 [[s-wang-2026-hunger-aggression-mbon11]] 補充表 S1：MB085C ＝ `R52H01-AD @VK00027, R52B07-DBD @attP2`；MB262B ＝ `R52B07-AD @attP40, R52H01-DBD @attP2`。※ 推論：兩條品系的標記範圍因此高度相關，所以「用 MB085C 與 MB262B 兩條都看到效果」在排除脫靶上的力道，**弱於「用 MB085C 與 MB112C 兩條」**（後者是 `R93D10-AD @VK00027, R13F04-DBD @attP2`，兩個增強子都不同）。本庫未見任何來源討論這一點。

## 庫內誰用了它

| 來源 | 效應子與操作 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mbon-valence]] | `shibire^ts1^` 阻斷（與 MB112C、MB262B 並列為這一型的三條品系） | 2 小時嫌惡氣味記憶受損：`MB085C/Shi` 約 **−0.32**，對照約 −0.45 到 −0.57（※ 從該篇圖 6C 判讀）。嫌惡顏色記憶也受損，但該格標為「資料未示」 |
| [[s-hige-2015-individualized-mbon-tuning]] | 驅動 `GCaMP5`，在樹突幹做鈣成像 | 這一型的氣味調諧**寬**，跨蠅相關約 **0.67**；左右兩側的反應比跨蠅更相關（該篇 Extended Data Fig 8a、8d）——是該篇四型個體化證據之一 |
| [[s-huang-2024-dopamine-memory-dynamics]] | (1) 驅動 `TnT` 阻斷輸出（圖 4i–j）；(2) 驅動 `CsChrimson-tdT` 活化（圖 4k–m，**625 nm、25 µW/mm²、30 下、每下 0.5 s、0.5 Hz**，訓練時 CS+ 與 CS− 期間都照） | 阻斷它的回饋之後，PPL1-α3 對兩種吸引氣味都只有輕微上升、訓練前後不變、bias 不顯著；對照組重現了「對 CS+ 由降轉升」。**這是本庫唯一一筆以 MBON11 的輸出為自變數、以 DAN 的放電為因變數的實驗** |
| [[s-wang-2026-hunger-aggression-mbon11]] | **全篇主力品系**：`CsChrimson` 活化、`GtACR1` 抑制、`Kir2.1` 沉默、`dTrpA1` ＋ `tub-GAL80^ts^` 熱活化、`jGCaMP7f`／`jRGECO1a` 鈣成像、`G-Flamp1` cAMP 成像、活體全細胞記錄、Dop1R1／Dop1R2 的 RNAi | 活化 → 食物圓室裡撲擊放大約十倍（1.18 ± 0.09 對 0.10 ± 0.03 s/min，*P* ＝ 1.64 × 10⁻⁹）；抑制 → 撲擊下降。飢餓時這一型的膜興奮性升高（放電率對電流的斜率 0.47 對 0.35，*P* ＝ 5.00 × 10⁻³）。敲低 Dop1R1 提高撲擊、敲低 Dop1R2 降低撲擊（*P* ＝ 3.58 × 10⁻¹¹ 與 4.29 × 10⁻¹⁷） |

## 引用時的陷阱

1. **它操作的是兩顆細胞。** MVP2 每半腦一顆，驅動品系不分左右。本庫沒有任何來源在這一型身上做過單側操作。
2. **「用了 MB085C 與 MB262B 兩條」在排除脫靶上比較弱**，因為兩條共用同一對增強子（見「是什麼」）。[[s-aso-2014-mbon-valence]] 的顏色記憶那一格正是用這兩條加 MB112C 確認的。
3. **四篇量的部位與讀數都不同，不可互相換算。** [[s-hige-2015-individualized-mbon-tuning]] 量樹突幹的鈣，[[s-huang-2024-dopamine-memory-dynamics]] 量的是**下游 DAN** 的放電（不是這一型自己），[[s-wang-2026-hunger-aggression-mbon11]] 量 γ1 與 pedc 的樹突鈣與細胞本體的膜電位。
4. **[[s-wang-2026-hunger-aggression-mbon11]] 的光遺傳與 RNAi 實驗沒有做成蟲期的時間限定。** 該篇只有 `tub-GAL80^ts^`; Kir2.1 那一組是成蟲期誘導（30 °C 兩天），其餘各組不能排除發育期的影響（論文未討論）。
5. **BDSC 編號本庫尚未查得：`？待查`。** 四篇來源都沒有印出它；[[s-wang-2026-hunger-aggression-mbon11]] 印的是完整基因型而不是編號。
6. **在 [[s-wang-2026-hunger-aggression-mbon11]] 裡，品系名只在主文的圖 2a 與圖 4b 圖說出現，其餘各格一律寫成「MBON11 > CsChr」這類簡稱**；哪一格用了哪一條品系要查該篇的補充表 S1（本庫已逐格核對）。

## 相關

- 細胞：[[e-mbon-gamma1pedc]]、[[e-ppl1-gamma1pedc]]（同格的 DAN）、[[e-mbon]]
- 同一型的其他品系：[[e-mb112c]]、[[e-mb262b]]
- 工具：[[e-split-gal4]]、[[e-cschrimson]]、[[e-gtacr1]]、[[e-kir2-1]]、[[e-dtrpa1]]、[[e-gal80ts]]、[[e-shibire-ts]]、[[e-tnt]]、[[e-gcamp]]
- 概念：[[c-mb-compartment]]、[[c-valence-coding]]、[[c-whole-cell-patch-clamp]]
- 主題：[[t-mbon-to-action]]、[[t-mbon-dan-feedback]]
- 來源：見上表
- 待開頁面：`e-jgcamp7`、`e-jrgeco1a`、`e-g-flamp1`
