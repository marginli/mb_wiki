---
title: 扇形體（fan-shaped body, FB）
created: 2026-12-04
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: medium
---

# 扇形體（fan-shaped body, FB）

**這一頁講的是中央複合體裡體積最大的那一塊，以及它在本庫扮演的五種互不相干的角色（與下面「庫內的用法」表的五列一一對應）：蕈狀體兩個直接出口裡突觸量壓倒性的那一個、鞏固期的一個抑制來源、睡眠迴路的上游、一組鈣成像的陰性對照，以及一個引發迎風行為的活化標的。**

扇形體是**中央複合體（central complex, CX）**的一部分，位在腦的正中央，由一層層水平排列的「層（layer）」與垂直的「柱（column）」交織而成，一般分**九層**（依 [[s-li-2020-mb-connectome]]）。**編號的方向（腹到背或背到腹）與「第幾層以上算 dFB」這條界線，庫內沒有任何來源明寫**（`？待查`）；只能確定 [[s-reyes-2026-vpm3-sleep-arousal]] 把 GRASP 訊號定位在「FB 第 6 層」，並把 `23E10` 標到的那群稱為 dFB。本庫的來源用到的主要是兩類細胞：**切線神經元（tangential neurons）**，橫向鋪在某一層上、把腦其他部位的訊息帶進來；以及 **hΔ、vΔ 這類柱間神經元**，在柱與柱之間連接。**背側幾層（第 6 層以上）合稱扇形體背層（dorsal fan-shaped body, dFB）**，在果蠅的睡眠文獻裡被當成「睡眠開關」所在。

與它相鄰的 [[e-ellipsoid-body]]（橢球體）在本庫的角色完全不同——那一頁記錄的是「視覺位置學習不經過蕈狀體」這條分界，而本頁記錄的是**蕈狀體確實接得到的那個出口**。

## 本庫各篇用到它的方式互不相干

| | [[s-li-2020-mb-connectome]] | [[s-frances-2026-sugar-sensor-ltm]] | [[s-reyes-2026-vpm3-sleep-arousal]] |
|---|---|---|---|
| 把它當成什麼 | 蕈狀體輸出的**下游** | 糖感測器的**上游抑制者** | 章魚胺促醒神經元的**上游抑制者** |
| 用什麼資料 | [[e-hemibrain]] v1.1 | [[e-flywire]]／FAFB ＋ 行為與成像 | hemibrain ＋ FlyWire codex ＋ GRASP ＋ 鈣成像 |
| 指到哪幾層 | 第 4、5 層最密 | 背層（dFB），FlyWire 型別 **vDeltaA** | **第 6 層（FB6）** |
| 傳遞物質 | 未測 | Tk（tachykinin）胜肽，型別預測為麩胺酸 | 未測；引參考文獻 88 說 FB6 釋放 AstC，部分次群共釋放麩胺酸與乙醯膽鹼 |

**各篇指的不是同一群細胞，層號也不同。** 把它們寫成「扇形體參與記憶與睡眠」會把好幾件事混成一件。下面的「庫內的用法」表另有兩列（[[s-dylla-2017-trace-conditioning-dan-plasticity]] 的陰性對照與 [[s-aso-2023-upwind-neurons]] 的扇形體活化），所以實際用到它的是**五篇**。

## 庫內的用法

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-li-2020-mb-connectome]] | 在 hemibrain 裡查 34 型 MBON 的下游（門檻 10 個突觸），問蕈狀體的輸出打到中央複合體的哪些部位 | **扇形體是蕈狀體兩個直接出口之一**（另一個是結節 noduli），而且是突觸量壓倒性的那一個：21 型 MBON、合計 3,705 個突觸。**第 4 層 2,385 個、第 5 層 1,045 個，兩層合計約佔 93%；但第 6 層也有 5 型 MBON、94 個突觸**（還有第 8 層 54 個、第 2 層 77 個、第 1 層 50 個）；**橢球體與原腦橋完全沒有 MBON 的直接標的**。反方向幾乎不存在：沒有找到任何中央複合體神經元直接輸入 KC、[[e-apl-neuron]] 或 [[e-dpm-neuron]]，只找到 3 例在 DAN 上游。⚠️ 該頁記錄了論文在這一段有三組數字對不上（正文 22 型對圖 20A 的 21 型等） |
| [[s-frances-2026-sugar-sensor-ltm]] | 在 FlyWire 裡把 dFB 神經元認定為 **vDeltaA 型別、共 21 顆**；以 `SS01491` 操作上游的 FB.5/6 一對 | dFB 在果蠅吃飽時持續活動，放出 Tk 壓住偵測果糖的 Gr43a 神經元；間隔訓練把這組感測器從「吃飽」切回「飢餓」。**這是本庫第一個把鞏固的必要條件放在蕈狀體以外的機制** |
| [[s-reyes-2026-vpm3-sleep-arousal]] | 連結體顯示 VPM3 最強的輸入來自扇形體神經元；以 GRASP（`23E10-LexA` × `24E06-GAL4`）確認接觸位在 **FB 第 6 層**；再以 `23E10-LexA>CsChrimson` 刺激 dFB、量 VPM3 的 GCaMP6s | **dFB 抑制促醒的章魚胺神經元**：紅光刺激使 VPM3 的 ΔF/Fo 最低點約 −15.8%（對照 +3.8%，Mann–Whitney U，p ＝ 0.014，n ＝ 8 個腦）。⚠️ 互惠夥伴的名單在該篇結果節寫 FB6A ＋ FB6C（hemibrain）、討論節寫 FB6A ＋ FB6D（FAFB），論文沒有說明差異。該篇討論節另引文獻 18、83–85 說 **FB6 層的切線神經元與橢球體的 ER5 構成一個互連的網路控制睡眠—清醒狀態**（純引用，無本篇量測；橢球體那一側見 [[e-ellipsoid-body]]） |
| [[s-dylla-2017-trace-conditioning-dan-plasticity]] | **陰性對照**：在痕跡制約的鈣成像裡把扇形體 FB1、FB2 的多巴胺神經元與橢球體一起當成對照區 | 三格的配對—不配對差值都在 ±0.05 內且不顯著，而蕈狀體九區中有八區顯著（圖 6A）。**這組對照在同一隻果蠅身上，排除的是「全腦 DAN 一起變」這個解釋** |
| [[s-aso-2023-upwind-neurons]] | **庫內唯一一筆「活化扇形體神經元並量行為」**：光遺傳篩選中以 `SS49899`（hDeltaB/D/E，扇形體**柱狀**神經元）共同活化；另以 hemibrain 查 UpWiN 的下游 | 活化引發迎風行為，**經多重比較校正後仍顯著**。連結體那一側，UpWiN 的主要下游含 **FB6D、FB6I、FB6T**——**FB6D 正是 [[s-reyes-2026-vpm3-sleep-arousal]] 討論節（依 FAFB）點名的 VPM3 互惠夥伴之一**，而該篇結果節（依 hemibrain）寫的是 FB6C。兩篇在 FB6 這一層上碰頭，但一邊量迎風、一邊量睡眠 |
| [[s-wang-2026-hunger-aggression-mbon11]] | 只在連結體層次出現：MBON11 → 扇形體（hemibrain **208**、FlyWire **12** 個突觸） | **這是本庫目前兩份連結體差距最大的一條連線（比值 17.3）**，由本庫逐條並列圖 3b 與補充圖 3b 算出；論文從未並列這兩張圖。引用「MBON11 投射到扇形體」時必須註明資料集 |
| [[s-wang-2026-sp-convergence-divergence]] | 當成上原腦匯聚神經元的主要輸出目標：扇形體切向神經元（FBt）在圖 4B、圖 5R 裡是 SMP353 的下游 | SMP353 輸出到 **FB7I（FBl7 層）、FB6A／6D／6Q／6T／6U／6V（FBl6）、FB5AA（FBl5）**。作者據此主張「價值在上原腦被整合好，再送進中央複合體換成導航指令」。本篇也指出中央複合體的柱狀細胞型在 SPIN 裡佔 **113** 型。**全部是連結體推論，沒有功能驗證** |

另有三篇只是提到：[[s-ofstad-2011-visual-place-learning]] 在討論中央複合體時並列扇形體與橢球體；[[s-mao-2009-dopaminergic-neuron-types]] 的圖 3D 顯示 `TH-GAL4` 的突觸標記在扇形體與橢球體有密集點狀結構；[[s-aso-2014-mbon-valence]] 把扇形體列為 MBON 讀取下游的首要候選（純推測，無資料）。**三者都沒有操作扇形體。**

**本頁的清點方式**：`grep -rln '扇形體\|fan-shaped\|dFB' wiki/sources/` 命中 8 篇，逐篇讀過後分成「實際用到」5 篇（上表）與「只是提到」3 篇。

## 引用時的陷阱

1. **`23E10-GAL4` 不等於 dFB。** 這是本庫目前對扇形體最重要的一條警告，而且是 [[s-reyes-2026-vpm3-sleep-arousal]] 自己提出來的：該篇引 Hulse 等 2021 說 `23E10-GAL4` 至少標到九種細胞型，而且在**腹神經索**也有表現，而腹神經索的那些細胞本身就促眠（引 Jones 等 2023）。該篇並引 De 等 2023 與 Jones 等 2025，兩篇都在重新檢視「dFB 追蹤睡眠需求」這個結論。**凡是用 `23E10` 做的操作，都不能讀成「dFB 專一」。**
2. **層號要對齊，但不要把它讀成「互不重疊」。** MBON 的輸入壓倒性集中在第 4、5 層（合計約 93%），睡眠文獻說的 dFB 則在第 6 層以上——然而 [[s-li-2020-mb-connectome]] 的圖 20A 顯示**第 6 層本身就有 5 型 MBON、94 個突觸打進來**。所以「蕈狀體的出口」與「睡眠開關」在解剖上不是兩塊分開的地方，而是重疊的。**「扇形體」這個詞單獨出現時幾乎一定不夠精確，但「第 4、5 層與第 6 層無關」同樣不精確。**
3. **型別命名有兩套。** 解剖文獻與 hemibrain 用 FB6A／FB6C／FB6D 這種「層＋字母」的命名，FlyWire 用 vDeltaA、hΔB 這種「柱間神經元類型」的命名。[[s-frances-2026-sugar-sensor-ltm]] 用後者、[[s-reyes-2026-vpm3-sleep-arousal]] 兩者都用。**同一群細胞在兩套命名下不容易對上。**
4. **本庫沒有任何一篇直接量過 MBON→扇形體這條連結的功能。** [[s-li-2020-mb-connectome]] 的 3,705 個突觸是解剖數字，沒有生理驗證；而該篇自陳 MBON 葉外的重建「常常遠不完整」，MBON→扇形體正是受影響的分析之一。**但不要把這句讀成「庫裡沒有任何扇形體的功能操作」**——[[s-aso-2023-upwind-neurons]] 活化過扇形體柱狀神經元並拿到行為結果，[[s-reyes-2026-vpm3-sleep-arousal]] 活化過 `23E10` 標到的 dFB 並量到下游的鈣，[[s-frances-2026-sugar-sensor-ltm]] 操作過 dFB 的上游。缺的是**把蕈狀體那一端接起來**的那一個實驗。

## 相關

- 腦區：[[e-superior-protocerebrum]]
- 實體：[[e-ellipsoid-body]]、[[e-ring-neuron]]、[[e-hemibrain]]、[[e-flywire]]、[[e-fafb]]、[[e-mbon]]
- 概念：[[c-sleep-regulation]]、[[c-memory-consolidation]]
- 來源：[[s-li-2020-mb-connectome]]、[[s-frances-2026-sugar-sensor-ltm]]、[[s-reyes-2026-vpm3-sleep-arousal]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-aso-2023-upwind-neurons]]；另見 [[s-ofstad-2011-visual-place-learning]]、[[s-mao-2009-dopaminergic-neuron-types]]、[[s-aso-2014-mbon-valence]]（只有提及）
- 待開頁面：`e-23e10-gal4`、`e-dfb-neuron`、`e-protocerebral-bridge`、`e-noduli`、`e-tachykinin`
