---
title: DAL 神經元（dorsal-anterior-lateral neuron）
created: 2026-12-07
updated: 2026-12-28
tags: [entity, active, mb-memory-dynamics]
confidence: medium
---

# DAL 神經元（dorsal-anterior-lateral neuron）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body, MB）**：果蠅腦中把氣味與好壞經驗連起來的構造（見 [[e-mushroom-body]]）。**DAL 不在蕈狀體裡面。**
- **LTM**：長期記憶。本頁一律指**需要新生蛋白質合成**的那一種，以間隔訓練產生（見 [[c-spaced-training]]、[[c-memory-consolidation]]）。
- **CREB**：一類轉錄因子，在多個物種的長期記憶裡被反覆指認。
- **Ricin^CS^、CHX**：在指定細胞中阻斷蛋白質合成的核糖體毒素（[[e-ricin-cs]]）、全身餵食的轉譯抑制劑（[[e-cycloheximide]]）。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**DAL 是每半腦一顆、左右共一對的神經元，名字來自它在腦中的位置（背—前—側）。它不屬於蕈狀體，但被認為是果蠅嫌惡長期記憶鞏固的關鍵位置。**

本庫對它的**一手正面操弄與成像證據現已有三篇**：[[s-lin-2021-creba-crebb-dal-gating]]（DAL 中 `CREBA` 雙向調控與 `NaChBac` 興奮性門控 LTM）、[[s-hsu-2025-rrp1-redox-ltm]]（DAL 中 `Rrp1`／人類 `APE1` 氧化還原開關）與 [[s-hsu-2026-lead-ltm]]（鉛暴露改變 DAL 粒線體氧化狀態與新蛋白合成）。最早確立 DAL 必要性的 Chen 等 2012（*Science* 335:678–685）本庫尚未收錄，故本頁可信度於 2026-12-17 升至 `medium`。

## 庫內的用法

| 來源 | 怎麼碰到 DAL | 得到什麼 |
|---|---|---|
| [[s-lin-2021-creba-crebb-dal-gating]] | **操作＋成像。** 以 `G0431-Gal4 (+Gal80ts)`（30 °C 誘導 3 d）在成蟲期 DAL 雙向操弄 `crebA` 與表現 `UAS-NaChBac`；另以 `crebA`/`CaMKII`/`per-Gal4 > UAS-kaede` 追蹤 24 h 新蛋白合成 | **庫內確立 DAL 中 CREBA 雙向門控與興奮性加速 LTM 的一手來源。** 敲低 `crebA` 破壞 10xS LTM（PI 約 12 vs 約 27–30，`***`，與 CXM 重疊）；過量表現 `crebA` 或 `NaChBac` 使 3xS 與 1x 均形成維持至少 4 天的 LTM（訓後 1 d 回 18 °C 仍持續），並開啟 *crebA*／*CaMKII*／*per* 轉錄；過量表現 `crebB` 則壓抑 10xS 誘導的 `crebA` KAEDE |
| [[s-hsu-2025-rrp1-redox-ltm]] | **操作＋成像。** 以 `G0431-Gal4`（見 [[e-g0431-gal4]]，多數行為搭配 `tub-Gal80ts`）在成蟲期 DAL 專一敲低或過量表現 `Rrp1`/`Rrp1C430A`/人類 `APE1`/`APE1C65A` 與 `crebA`，並結合 `mito-roGFP2-Grx1`（S2D）與 `per`/`CaMKII>KAEDE` 新蛋白追蹤 | **庫內首筆在 DAL 內部直接操弄氧化還原開關並測試長期記憶的一手來源。** DAL 敲低 Rrp1 破壞 30 °C 10xS 1 天記憶（PI 約 21–25 → 約 10，`****`）且不影響 18 °C 或 10xM，可被野生型人類 `APE1`（約 21，`***`）而非 `APE1C65A`（約 10）拯救；過量表現 `Rrp1` 或 `APE1` 降低門檻使 3xS（1 d、4 d）與 1x（1 d）均形成 LTM 且與 `crebA` 不對稱互賴（圖 2–5） |
| [[s-hsu-2026-lead-ltm]] | **成像，不是操作。** 以 `G0431-Gal4`（見 [[e-g0431-gal4]]）在 DAL 表現粒線體氧化還原感測器 mito-roGFP2-Orp1；另以 *per-Gal4* 與 *CaMKII-Gal4* 驅動可光轉換的 KAEDE，量訓練誘導的新生蛋白質合成 | **庫內在 DAL 裡量到環境毒物氧化壓力的正向結果。** 成蟲餵 100 µM 鉛 3 天，DAL 的粒線體氧化程度由約 38% 升到約 68%（補充圖 S4B，n ＝ 70、48，\*\*\*）；10xS 訓練誘導的新生 KAEDE 在鉛暴露下由 ＋230%（*per*）／＋178%（*CaMKII*）掉到 −45%／−15%，共同給 EGCG 分別回到 ＋180%／＋68%（圖 5A、5B）。**但該篇從未在 DAL 內部做過任何遺傳操作**，所有鉛與抗氧化劑都是全身投藥 |
| [[s-wang-2023-forgotten-memory-retrieval]] | **操作。** 在 23 條驅動品系的 Ricin^CS^ 篩檢中包含 `DAL-Gal4`（該篇致謝欄寫明這條品系由 Ann-Shyn Chiang 實驗室提供），於 90 V 單次訓練前 12 小時至訓練後 24 小時在 DAL 中阻斷蛋白質合成 | **陰性**：DAL 的蛋白質合成對「忘掉的記憶」不必要（補充圖 3b）。該篇自己把這一點寫成與長期記憶文獻（Chen 2012）的分道：**那筆記憶需要蛋白質合成，卻不走 DAL** |
| [[s-matsuno-2026-age-related-memory-generalization]] | **操作。** 13 條驅動品系各自敲低 *klg*，其中 DAL 用的是 `G0431`（圖 3A，全圖 N ＝ 5–19） | **陰性**：DAL 敲低 *klg* 不顯著影響 24 小時記憶。該篇的五條顯著品系是 Eaat1、Alrm、TH、MB060B、vGlut1，DAL 不在其中 |
| [[s-wu-2017-sequential-mbon-protein-synthesis]] | **解剖（GRASP）。** 以 `VT49239-LexA`（圖 5a）或未交代編號之 `DAL-Gal4`（圖 5e、5i）與三型 MBON 做跨突觸 GFP 重組 | 報告 [[e-mbon-alpha3]]（SMP/SIP）與 [[e-mbon-beta2mp]]（CRE）出現 GRASP 訊號、`MBON-γ3,γ3β′1` 無訊號，提出 `MB → MBON → DAL` 雙路匯聚（⚠️ 未測功能性突觸傳遞，且圖 5e–l 紅灰配色與圖說矛盾、5k 圈外亮點強於圈內） |
| [[s-yin-2025-circadian-genes-dal-ltm]] | **發光記錄＋訓後急性操作。** 以 `G0338`/`G0431-Gal4` 驅動 LABL 報告系統（*per* 啟動子）連續 9 天記錄 DAL 振盪；並以 `G0431; tub-GAL80^ts`（20 °C → 29 °C）於 10× 間隔訓練後 6–24 h 誘導 `CYC^Δ`/`CLK^Δ` 或 `cyc`/`clk` RNAi | **庫內首篇非江安世團隊於 DAL 獨立驗證多日 LTM 鞏固需求之來源。** LABL 呈 ~24 h 振盪（n = 4）；四種訓後干擾均使 3 天記憶由 PI 約 21–28 驟降至約 4–6（N = 8，`**`/`***`），測前 3 h 誘導 `CYC^Δ` 無效（約 21 vs 21）；DAM 節律（23.3–24.0 h，*p* = 0.16）與睡眠均近似兩親本算術平均，支持「腦內周邊時鐘」假說（⚠️ 未實測干擾工具是否停擺 LABL、圖 2 缺雜交單親本對照） |

> **只提到、未使用的來源**：[[s-ullah-2025-contradictory-memory]] 在限制節引 Chen 等 2012 指出「嫌惡長期記憶的蛋白質合成已知發生在蕈狀體外的 DAL 神經元」，並自陳**本篇沒有檢查 DAL**。[[c-memory-consolidation]] 與 [[e-ricin-cs]] 的 DAL 字樣都是轉述上表的 Wang 2023 那一列。

## 已知的問題

1. **四篇的結果各自回答不同問題，且 2026-12-17 收錄 [[s-hsu-2025-rrp1-redox-ltm]] 後已補上「在 DAL 內部直接操弄氧化還原狀態並測記憶」的缺口。** 兩篇陰性（Wang 2023：DAL 對「忘掉的記憶」不必要；Matsuno 2026：DAL 的 *klg* 對 24 小時記憶不必要）、兩篇正向（Hsu 2026：全身鉛暴露改變 DAL 粒線體氧化狀態；Hsu 2025：在 DAL 內部直接敲低／過量表現 Rrp1 或人類 APE1 雙向改變 10xS／3xS／1x 長期記憶）。
2. **最早的 Chen 2012 仍為未收錄缺篇，但 Lin 2021、Lin 2022 與 Hsu 2025 已於 2026-12-17 補齊一手實證。** 仍須注意上述三篇皆出自同一個實驗室（江安世團隊），且增強記憶的行為組普遍缺乏 `G0431/+` 與 `+/UAS` 單親本對照。
3. **三篇用的驅動品系不確定是不是同一條。** Hsu 2026 與 Matsuno 2026 都用 `G0431`（Hsu 2026 的表 S1 寫明是 `P{GT1}BG02822` on Chr 2，BDSC 12837，出處指向 Chen 等 2012）；Wang 2023 的來源頁寫的是 `DAL-Gal4`，來自同一個實驗室。※ 推論：三者很可能是同一條品系的不同稱呼，依據是三篇的 DAL 品系都可追到 Ann-Shyn Chiang 實驗室。**但 Wang 2023 的頁面沒有記錄該品系的基因型編號，所以本庫無法確認**：？待查。
4. **沒有任何一篇在本庫裡記錄過 DAL 的形態或連結體位置。** 它與蕈狀體、MBON、DAN 的突觸關係在庫內完全是空白；庫內的三個連結體來源（[[s-takemura-2017-alpha-lobe-connectome]]、[[s-li-2020-mb-connectome]]、[[e-hemibrain]]）都沒有被查過有沒有 DAL：？待查。
5. **Hsu 2026 在 DAL 裡的氧化還原量測，感測器動態範圍只有 1.7**（補充圖 S4A），而同一篇在乙醯膽鹼神經元族群是 6.0（圖 4A）。該篇正文只引用後者。**所以本頁上表那筆「38% → 68%」是在全篇解析度最低的條件下取得的**，見該來源頁限制第 12 條。
6. **Hsu 2026 的 *per-Gal4* 與 *CaMKII-Gal4* 不是 DAL 專一的驅動品系**（*per* 是生理時鐘基因的啟動子、*CaMKII* 是激酶的啟動子，兩者在腦中表現範圍都遠大於一對細胞）。該篇是靠**在影像上圈出 DAL 細胞本體**來取得細胞專一性的，而圈選方法、每隻取左右哪一顆、n 的單位（細胞數或果蠅數）論文都沒有交代：？待查。

## 相關

- 工具：[[e-g0431-gal4]]、[[e-ricin-cs]]、[[e-cycloheximide]]
- 概念：[[c-memory-consolidation]]、[[c-spaced-training]]、[[c-arm-asm]]、[[c-transcriptional-memory-trace]]
- 對照的腦區：[[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-mbon-alpha3]]
- 來源：[[s-yin-2025-circadian-genes-dal-ltm]]、[[s-lin-2021-creba-crebb-dal-gating]]、[[s-lin-2022-crebb-5ht1a-mb-gating]]、[[s-hsu-2025-rrp1-redox-ltm]]、[[s-hsu-2026-lead-ltm]]、[[s-wu-2017-sequential-mbon-protein-synthesis]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-matsuno-2026-age-related-memory-generalization]]、[[s-ullah-2025-contradictory-memory]]
- [[numbers]]
- 待開頁面：[[e-creb]]（2026-12-10 已開頁）、`e-kaede`、`e-rogfp2-orp1`、`e-per-gal4`、`e-camkii-gal4`
