---
title: "repo-GAL4"
created: 2027-01-03
updated: 2027-01-03
tags: [entity, active, mb-development, mb-memory-dynamics, sleep-arousal]
confidence: high
---

# repo-GAL4

果蠅（*Drosophila melanogaster*）最常使用的**泛膠細胞（pan-glial）GAL4 驅動品系**（由同源域轉錄因子 *reversed polarity*〔*repo*〕啟動子驅動，BDSC 常用編號如 **BDSC #7415**，見 [[s-warnecke-2026-us-re-exposure-devaluation]]），在除中線膠細胞外之幾乎全部中樞與周邊膠細胞（含星狀膠細胞、皮質膠細胞、包被膠細胞與表層血腦障壁膠細胞）中表現。本庫多篇來源以它作為膠細胞功能篩選、遺傳滴定、睡眠調控或記憶貶值排除實驗的廣譜工具。

## 庫內的用法

| 來源 | 搭配工具與條件 | 操作與讀數 | 該篇關鍵結果／註記 |
|---|---|---|---|
| [[s-keret-2025-scz-screen-mmp-mb-remodeling]] | `Repo-Gal4` 搭配 `R71G10-QF2 > QUAS-mtdT:3xHA`（標記成蟲 γ-KC） | 膠細胞側思覺失調症 GWAS 同源基因 RNAi 主篩選（8 基因中 7 個命中）與 `Mmp1`/`Mmp2` 單雙敲降及顯性負效應，盲評 γ 葉軸突修剪缺陷 | 確立膠細胞來源 `Mmp2`（為主）與 `Mmp1` 參與變態期 γ 軸突修剪；⚠️ 候選清單取自「星狀膠細胞」轉錄體，但主篩選用全膠細胞 `Repo-Gal4`，改用星狀膠專一 `alrm-Gal4` 時僅 `Mmp2` 呈輕微缺陷、`Mmp1` 無反應 |
| [[s-perron-2026-orion-draper-mb-remodeling]] | `repo-GAL4` 驅動 `UAS-orionB-CD2-mIFP`（配中性 `UAS-HO1` 平衡）與 `UAS-drpr` | 24 h APF 蛹腦抗 Dlp 染色量化背側 γ 葉未修剪面積（Fig. 4），檢驗膠細胞端 Orion 滴定 Draper 受體假說 | 膠細胞表現膜錨定 `Orion-CD2` 阻斷修剪，共表現 `UAS-drpr` 可救回；⚠️ 雖用全膠細胞 `repo-GAL4`，圖說標題與示意圖卻直接推論為「星狀膠細胞（astrocytes）」 |
| [[s-kumar-2026-amp-sleep-plasticity]] | `repo-GAL4` 驅動 `UAS-Drs-RNAi; UAS-Mtk-RNAi, UAS-Dcr2`（雌蠅，*n* = 30–32）及 `drs^R1/drs^R1` 背景之 `UAS-Drs` 救援（*n* = 27–32） | DAM2 睡眠監測與 12 h 夜間睡眠剝奪（Figs 6, 7G–K） | 膠細胞雙敲降 *Drs*/*Mtk* 重現 `GrpC` 突變株之總睡眠與夜間睡眠下降；於 `drs^R1` 膠細胞回補 `UAS-Drs` 顯著救回總睡眠（`*`）、夜眠（`**`）與入睡延遲（`***`） |
| [[s-du-2026-5ht2ar-fxs-learning]] | `repo-GAL4`（無 `Gal80^ts`）驅動 `Trhn` 過量表現、`SERT` RNAi 及 `5-HT2AR` RNAi／過量表現（對照 `UH1` 全身、`elav` 全神經元） | `dfmr1^Δ50M` 模型 T 迷宮即時學習／24 h 記憶與蕈狀體 5-HT／5-HT2AR 免疫染色（Figs 2–6） | `repo > Trhn OE` 與 `SERT RNAi` 大幅救回 `dfmr1` 學習記憶並拉升 MB 5-HT（與 `elav` 相當）；`5-HT2AR` 敲降於 `repo` 未如全身 `UH1` 加劇學習缺陷（24 h 記憶亦無惡化），過量表現則可救援但學習幅度顯著弱於 `UH1`（`p = 8.799×10⁻³`）；⚠️ 缺蕈狀體專一與成蟲溫控，無法區分發育或膠細胞次群效應 |
| [[s-warnecke-2026-us-re-exposure-devaluation]] | `repo-GAL4`（BDSC #7415）驅動 `UAS-shi^ts` | 蔗糖再暴露期間阻斷膠細胞囊泡循環，檢驗記憶貶值是否受阻（補充圖 S2S） | 陰性結果：阻斷膠細胞不阻止蔗糖再暴露誘發之獎賞記憶貶值 |

## 已知的問題與使用陷阱

1. **不能將全膠細胞表型直接歸因於單一膠細胞亞型（特別是星狀膠細胞）：** `repo-GAL4` 同時涵蓋星狀膠細胞、皮質膠細胞、包被膠細胞與血腦障壁膠細胞；[[s-keret-2025-scz-screen-mmp-mb-remodeling]] 與 [[s-perron-2026-orion-draper-mb-remodeling]] 皆以 `repo-GAL4` 執行主要功能操弄，卻在論述或圖說直接指向星狀膠細胞，實際換用星狀膠專一品系 `alrm-Gal4` 時常出現顯著減弱或陰性（見 [[s-keret-2025-scz-screen-mmp-mb-remodeling]]）。
2. **涵蓋發育期全程表現：** 上述五篇來源使用 `repo-GAL4` 時（除 [[s-warnecke-2026-us-re-exposure-devaluation]] 採溫控 `shi^ts` 急性阻斷外）多未搭配 [[e-gal80ts]]，在成蟲睡眠或學習測驗中難以排除發育期膠細胞異常的遺留效應。
3. **與皮質膠細胞專一品系的分工：** 若目標為成蟲蕈狀體細胞體層周圍之皮質膠細胞代謝（如 [[s-pavlowsky-2025-fatty-acid-oxidation-memory]] 使用 `R54H02-Gal4`），應以亞型專一品系複驗而非僅憑 `repo-GAL4` 推論。

## 相關

- 腦區與細胞：[[e-mushroom-body]]、[[e-kenyon-cell]]
- 相關工具與品系：[[e-gal80ts]]、[[e-shibire-ts]]、[[e-ok107-gal4]]、[[e-201y-gal4]]
- 來源：[[s-keret-2025-scz-screen-mmp-mb-remodeling]]、[[s-perron-2026-orion-draper-mb-remodeling]]、[[s-kumar-2026-amp-sleep-plasticity]]、[[s-du-2026-5ht2ar-fxs-learning]]、[[s-warnecke-2026-us-re-exposure-devaluation]]
- 待開頁面：`e-alrm-gal4`、`e-r54h02-gal4`
