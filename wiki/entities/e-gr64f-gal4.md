---
title: Gr64f 驅動品系（Gr64f-GAL4 / Gr64f split-GAL4）
created: 2026-12-09
updated: 2026-12-24
tags: [entity, active, cross-domain]
confidence: medium
---

# Gr64f 驅動品系（Gr64f-GAL4 / Gr64f split-GAL4）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **味覺受體神經元（gustatory receptor neuron, GRN）**：嚐到味道的感覺神經元，分布在口器、腳與翅緣。偵測甜味的那一群是果蠅「吃到糖」的第一站。
- **Gr64f**：一個甜味受體基因。用它的調控序列做驅動品系，等於標到「會嚐甜的那群細胞」。
- **驅動品系、split-GAL4**：讓外加基因只在選定細胞裡表現的工具；split-GAL4 把開關切成兩半、兩半都在的細胞才表現，所以範圍更窄（見 [[e-split-gal4]]）。
- **US 取代（US substitution）**：訓練時不給真的糖或電擊，改以人工活化某一群神經元當增強訊號（見 [[c-us-substitution]]）。
- **CS＋／CS−**：訓練時配上結果的氣味與沒配的氣味。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠本庫沒有的資料才能確認。

## 是什麼

**`Gr64f` 驅動品系標到偵測甜味的味覺受體神經元。** 在本庫它只有兩種用途，而兩種恰好相反：

- **當成糖的替身**：以光活化這群細胞代替真的糖，把「甜」這個訊號人工送進腦裡（[[s-aso-2023-upwind-neurons]]、[[s-yamada-2023-second-order-conditioning]]）。
- **當成糖的入口而加以關閉**：阻斷這群細胞的輸出，問糖訊號進不來會怎樣（[[s-warnecke-2026-us-re-exposure-devaluation]]）。

**它在迴路上的位置是「DAN 的上游」。** 庫內大多數的 US 取代直接活化多巴胺神經元（DAN），而活化 Gr64f 神經元多了一層自然的轉換——訊號得先從味覺神經元傳到 DAN 才會寫進蕈狀體。[[c-us-substitution]] 把這一點列為該概念的第 9 條陷阱：**取代的效力本身可以被檢驗，而多一層轉換的版本就是檢驗工具之一。**

**Bloomington 編號 BDSC_57669**（由 [[s-warnecke-2026-us-re-exposure-devaluation]] 的關鍵資源表提供；庫內另外兩篇都沒有列編號：`？待查`）。

## 庫內誰用了它

| 來源 | 用哪個版本與工具 | 用來做什麼 |
|---|---|---|
| [[s-aso-2023-upwind-neurons]] | **`Gr64f` split-GAL4** 驅動 CsChrimson（見 [[e-cschrimson]]） | 以光活化糖受器神經元代替糖，在氣味競技場（[[e-olfactory-arena]]）裡訓練九次。**本庫唯一一筆同時量「選哪一邊」與「往上風走多少」的糖取代資料**：PI 第 1 次訓練後就到約 0.55、第 9 次約 0.9，而迎風距離逐次緩慢升到約 0.2；兩種讀數的學習速率差 `****`（圖 1D–F，※ 從圖判讀）。該頁指出這組資料「會同時在多個區室寫入記憶」，所以不能當成單一區室的結果 |
| [[s-yamada-2023-second-order-conditioning]] | **`Gr64f-GAL4`** 驅動 CsChrimson | 同樣以光代糖，但目的是做**二階制約**的一階段：S1 配光 10 秒、共 9 次（**這組參數正文與方法都沒寫，只印在圖 1H 的協定示意圖上**）。一階記憶在 9 次訓練中持續上升到約 0.68，而**二階記憶在第 3 次達到高點（約 0.46）後下降到約 0.29**——訓練越多反而越差，而且只在「省略獎賞」時發生（圖 1H、1I） |
| [[s-warnecke-2026-us-re-exposure-devaluation]] | `Gr64f-GAL4`（BDSC_57669）驅動 `UAS-shi^ts^`（見 [[e-shibire-ts]]） | **方向相反的一筆**：在糖再暴露的 30 分鐘內阻斷甜味神經元，問這樣能不能擋住記憶貶值。阻斷組由約 0.17 掉到約 0.005（補充圖 S2Q，*n* ≥ 7），**而圖上標的是 *p* ＝ 0.091——沒有達到該篇自己的 α ＝ 0.05**。該篇把它算進「九群都阻斷不住」，但嚴格說這一格不成立 |
| [[s-shuai-2025-associative-learning-drivers]] | 系統拆解 `Gr64f-GAL4` 並以 `Gr64f-GAL4DBD` × 55 AD 建置 **16 條 `Gr64f-split-GAL4`**（驅動 `CsChrimson-mVenus`，Figs. 7–8） | **關閉本頁陷阱 1–2 長期 `？待查`**：直接比對原 `Gr64f-GAL4` 與 6 條代表 `split-GAL4`，證明原品系混雜唇瓣、跗節（`atGRN`/`stGRN`）、咽部 LSO、嗅覺受體神經元與**腹部體壁多樹突痛覺神經元**（`SS87278`/`SS87279` 活化反而加速、壓低折返並使延長訓練記憶轉負）；鎖定純淨獎賞品系 **`SS87269`**（唇瓣＋`atGRN`/`stGRN`，無腹部與嗅覺雜訊，PI 穩居 ~0.72–0.75 且無氣味重複活化 180 輪折返搜尋不衰） |

數值見各來源頁與 [[numbers]]。

## 引用時的陷阱

1. **各篇用的不是同一條品系，且原 `Gr64f-GAL4` 混雜腹部痛覺神經元（2026-12-24 依 [[s-shuai-2025-associative-learning-drivers]] 更新）。** Aso 2023 用的是 **split-GAL4**，Yamada 2023 與 Warnecke 2026 用的是**單一 `Gr64f-GAL4`**。Shuai 2025（Figs. 7–8）直接拆解兩者差異，揭露原 `Gr64f-GAL4` 除口器與腳部外，還標記嗅覺神經元與投射至腹部神經節的多樹突痛覺神經元，會造成重複活化時移動力下降並干擾長時程獎賞訓練；後續研究宜優先選用剔除腹部雜訊的 `SS87269`。
2. **表現部位已於 2026-12-24 拆解至器官層級（但細胞總顆數仍未清點）。** Shuai 2025 繪出 6 條 `Gr64f-split-GAL4` 在唇瓣、跗節（`atGRN`/`stGRN`）、咽部 LSO 與腹部體壁的分工，並發現僅標 `stGRN` 的 `SS88801` 可寫入獎賞記憶卻不誘發光熄後局部搜尋，顯示不同器官的甜味輸入驅動不同下游行為。
3. **活化與阻斷不是同一件事的正反面。** 活化證明「這群細胞的活動足以當獎賞」（Aso 2023、Yamada 2023），阻斷證明「這群細胞的輸出是不是某個過程的必要條件」（Warnecke 2026）。兩種結論不能互換，而 Warnecke 2026 那一格連自己的檢定都沒通過。
4. **最該被問到的那一格，剛好是唯一沒通過的。** Warnecke 2026 的主結果是「再吃一次糖會讓既有的糖記憶打折」，而甜味輸入正是糖訊號進腦的第一站——**所以阻斷 Gr64f 神經元本該是最直接的檢驗**。該篇只做了一組（30 分鐘阻斷），*p* ＝ 0.091，並且沒有附阻斷有效的陽性對照。**本庫把這一格列為該篇最值得重做的實驗。**
5. **「以 Gr64f 代替糖」比「直接活化 DAN」更接近自然，但仍然不是糖。** 它沒有熱量那一半。[[s-burke-2012-octopamine-dopamine-reward]] 示範過甜與熱量在果蠅的獎賞記憶裡是兩條可分開的路（見 [[e-arabinose]]），而光活化甜味神經元只送出其中一條。

## 相關

- 概念：[[c-us-substitution]]、[[c-appetitive-memory]]、[[c-second-order-conditioning]]
- 實體：[[e-cschrimson]]、[[e-shibire-ts]]、[[e-split-gal4]]、[[e-r58e02]]、[[e-pam-cluster]]、[[e-olfactory-arena]]、[[e-t-maze]]
- 主題：[[t-memory-updating]]、[[t-dopamine-to-plasticity]]
- 來源：[[s-aso-2023-upwind-neurons]]、[[s-yamada-2023-second-order-conditioning]]、[[s-warnecke-2026-us-re-exposure-devaluation]]、[[s-shuai-2025-associative-learning-drivers]]
- 待開頁面：`e-gr66a-gal4`、[[e-gr43a-neuron]]
