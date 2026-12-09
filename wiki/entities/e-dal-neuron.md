---
title: DAL 神經元（dorsal-anterior-lateral neuron）
created: 2026-12-07
updated: 2026-12-07
tags: [entity, active, mb-memory-dynamics]
confidence: low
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

本庫對它的**正面描述全部來自 [[s-hsu-2026-lead-ltm]]**，該篇寫：「A single, well-defined pair of DAL neurons is cholinergic and both anatomically and functionally required for long-term aversive olfactory memory」，以及「Learning-induced activity and translational activation mediated by cAMP response element-binding protein (CREB) in DAL neurons are both necessary and sufficient for the consolidation of protein-synthesis-dependent LTM」。**這兩句的原始依據是 Chen 等 2012（*Science* 335:678–685）與 Lin 等 2021、2022（皆 *PNAS*），三篇本庫都沒有收錄**，所以本頁對 DAL 的「必要且充分」只有二手轉述，沒有可以回查的一手資料：這是本頁 `confidence: low` 的原因。

## 庫內的用法

| 來源 | 怎麼碰到 DAL | 得到什麼 |
|---|---|---|
| [[s-hsu-2026-lead-ltm]] | **成像，不是操作。** 以 `G0431-Gal4`（見 [[e-g0431-gal4]]）在 DAL 表現粒線體氧化還原感測器 mito-roGFP2-Orp1；另以 *per-Gal4* 與 *CaMKII-Gal4* 驅動可光轉換的 KAEDE，量訓練誘導的新生蛋白質合成 | **庫內唯一一筆在 DAL 裡量到東西的正向結果。** 成蟲餵 100 µM 鉛 3 天，DAL 的粒線體氧化程度由約 38% 升到約 68%（補充圖 S4B，n ＝ 70、48，\*\*\*）；10xS 訓練誘導的新生 KAEDE 在鉛暴露下由 ＋230%（*per*）／＋178%（*CaMKII*）掉到 −45%／−15%，共同給 EGCG 分別回到 ＋180%／＋68%（圖 5A、5B）。**但該篇從未在 DAL 內部做過任何遺傳操作**，所有鉛與抗氧化劑都是全身投藥 |
| [[s-wang-2023-forgotten-memory-retrieval]] | **操作。** 在 23 條驅動品系的 Ricin^CS^ 篩檢中包含 `DAL-Gal4`（該篇致謝欄寫明這條品系由 Ann-Shyn Chiang 實驗室提供），於 90 V 單次訓練前 12 小時至訓練後 24 小時在 DAL 中阻斷蛋白質合成 | **陰性**：DAL 的蛋白質合成對「忘掉的記憶」不必要（補充圖 3b）。該篇自己把這一點寫成與長期記憶文獻（Chen 2012）的分道：**那筆記憶需要蛋白質合成，卻不走 DAL** |
| [[s-matsuno-2026-age-related-memory-generalization]] | **操作。** 13 條驅動品系各自敲低 *klg*，其中 DAL 用的是 `G0431`（圖 3A，全圖 N ＝ 5–19） | **陰性**：DAL 敲低 *klg* 不顯著影響 24 小時記憶。該篇的五條顯著品系是 Eaat1、Alrm、TH、MB060B、vGlut1，DAL 不在其中 |

> **只提到、未使用的來源**：[[s-ullah-2025-contradictory-memory]] 在限制節引 Chen 等 2012 指出「嫌惡長期記憶的蛋白質合成已知發生在蕈狀體外的 DAL 神經元」，並自陳**本篇沒有檢查 DAL**。[[c-memory-consolidation]] 與 [[e-ricin-cs]] 的 DAL 字樣都是轉述上表的 Wang 2023 那一列。

## 已知的問題

1. **三篇的結果不衝突，但也互不銜接。** 兩篇陰性（Wang 2023：DAL 對「忘掉的記憶」不必要；Matsuno 2026：DAL 的 *klg* 對 24 小時記憶不必要）、一篇正向（Hsu 2026：鉛在 DAL 造成氧化上升與合成下降）。**三篇問的不是同一件事**：前兩篇問「拿掉 DAL 的某個功能，記憶會不會壞」，後一篇問「環境毒物會不會改變 DAL 裡的狀態」。**庫內沒有任何一篇做過「只改變 DAL 的氧化還原狀態，看記憶會不會變」**——這是最直接可以寫成實驗的缺口。
2. **「必要且充分」在本庫是二手的。** 支撐它的 Chen 2012 與 Lin 2021、2022 都不在庫內。本庫目前無法回查那三篇的樣本數、驅動品系表現範圍或對照設計。**引用「DAL 是長期記憶鞏固的關鍵位置」時，要記得本庫的依據只是 Hsu 2026 的一句引述。**
3. **三篇用的驅動品系不確定是不是同一條。** Hsu 2026 與 Matsuno 2026 都用 `G0431`（Hsu 2026 的表 S1 寫明是 `P{GT1}BG02822` on Chr 2，BDSC 12837，出處指向 Chen 等 2012）；Wang 2023 的來源頁寫的是 `DAL-Gal4`，來自同一個實驗室。※ 推論：三者很可能是同一條品系的不同稱呼，依據是三篇的 DAL 品系都可追到 Ann-Shyn Chiang 實驗室。**但 Wang 2023 的頁面沒有記錄該品系的基因型編號，所以本庫無法確認**：？待查。
4. **沒有任何一篇在本庫裡記錄過 DAL 的形態或連結體位置。** 它與蕈狀體、MBON、DAN 的突觸關係在庫內完全是空白；庫內的三個連結體來源（[[s-takemura-2017-alpha-lobe-connectome]]、[[s-li-2020-mb-connectome]]、[[e-hemibrain]]）都沒有被查過有沒有 DAL：？待查。
5. **Hsu 2026 在 DAL 裡的氧化還原量測，感測器動態範圍只有 1.7**（補充圖 S4A），而同一篇在乙醯膽鹼神經元族群是 6.0（圖 4A）。該篇正文只引用後者。**所以本頁上表那筆「38% → 68%」是在全篇解析度最低的條件下取得的**，見該來源頁限制第 12 條。
6. **Hsu 2026 的 *per-Gal4* 與 *CaMKII-Gal4* 不是 DAL 專一的驅動品系**（*per* 是生理時鐘基因的啟動子、*CaMKII* 是激酶的啟動子，兩者在腦中表現範圍都遠大於一對細胞）。該篇是靠**在影像上圈出 DAL 細胞本體**來取得細胞專一性的，而圈選方法、每隻取左右哪一顆、n 的單位（細胞數或果蠅數）論文都沒有交代：？待查。

## 相關

- 工具：[[e-g0431-gal4]]、[[e-ricin-cs]]、[[e-cycloheximide]]
- 概念：[[c-memory-consolidation]]、[[c-spaced-training]]、[[c-arm-asm]]、[[c-transcriptional-memory-trace]]
- 對照的腦區：[[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-mbon-alpha3]]
- 來源：[[s-hsu-2026-lead-ltm]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-matsuno-2026-age-related-memory-generalization]]、[[s-ullah-2025-contradictory-memory]]
- [[numbers]]
- 待開頁面：[[e-creb]]（2026-12-10 已開頁）、`e-kaede`、`e-rogfp2-orp1`、`e-per-gal4`、`e-camkii-gal4`
