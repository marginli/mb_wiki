---
title: 環狀神經元（ring neuron, ER neuron）
created: 2026-12-01
updated: 2026-12-01
tags: [entity, active, visual-learning]
confidence: low
---

# 環狀神經元（ring neuron, ER neuron）

**把外界線索送進橢球體（[[e-ellipsoid-body]]）的一群神經元，依投射到橢球體的哪一圈分成 R1、R2、R3、R4。本庫兩篇用到它們，但兩篇都沒有記錄它們的活動：一篇關掉它們看行為，一篇把它們寫進模型。** 所以本庫對環狀神經元的知識全是「少了它們會怎樣」與「模型假設它們怎樣」，沒有一筆量測。

## 是什麼

環狀神經元的突觸在橢球體裡排成同心環。[[s-ofstad-2011-visual-place-learning]] 依投射的那一圈稱它們 R1–R4（R1 最內）。[[s-basnak-2025-head-direction-cue-learning]] 稱它們 ER 神經元，說它們是**抑制性**的、把視覺線索的位置或風向送給頭向細胞（EPG 神經元），最活躍的 ER 神經元把 EPG 的活動峰推到它抑制最少的位置；ER→EPG 在解剖上是全對全（引 Hulse et al. 2021 的連結體，本庫未收錄）。

## 版本與規模

本庫沒有環狀神經元的顆數或型別總數的登記值：？待查。兩篇的分型互相對不上：

| 來源 | 分型 | 依據 |
|---|---|---|
| Ofstad 2011 | R1、R4（三條 GAL4：R15B07 標 R1 與 R4、R28D01 只標 R1、R38H02 只標 R4） | 只在圖 4 的圖說與示意圖，正文與方法未提 |
| Basnak 2025 | 「視覺 ER 神經元」與「風 ER 神經元」兩群，**未寫是哪一型** | 模型的設定與引文；已 grep `R1`、`R2`、`R4`、`ring neuron`，全文無 |

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-ofstad-2011-visual-place-learning]] | 以 [[e-kir2-1]] 配 [[e-gal80ts]] 在成蟲期靜音 | 標到 R1 的兩條品系靜音後視覺位置學習幾乎歸零，只標 R4 的不受影響；氣味學習三組都不受影響 |
| [[s-basnak-2025-head-direction-cue-learning]] | **只在模型裡**：32 顆 ER（每種線索一群）以抑制性突觸接 32 顆 EPG，突觸按突觸後門控的赫布式規則改變（相關聯 LTD ＋ 非相關聯 LTP） | 改變 ER 的反應振幅，模型重現了個體間的寬度—準確度相關、衝突時的權重偏好，以及「振幅較低者較易重新對應」 |

## 已知的問題

- **兩篇的「環狀神經元」可能不是同一群。** Ofstad 2011 的必要細胞是 R1；Basnak 2025 的視覺 ER 沒有指明型別。在確認之前，不能把 Basnak 2025 的可塑性模型當成 Ofstad 2011 位置學習的機制：？待查。
- **本庫沒有任何環狀神經元的活動或突觸量測。** Basnak 2025 記錄的是下游的 EPG，ER→EPG 的可塑性是模型假設（作者引 Fisher et al. 2019、Kim et al. 2019，本庫未收錄）。見 [[syn-contradictions]] 3.28。
- **驅動品系的特異性。** Ofstad 2011 的三條 GAL4 在橢球體以外也有表現（見 [[e-ellipsoid-body]]）。

## 相關

- 主題：[[t-visual-learning-circuits]]
- 腦區：[[e-ellipsoid-body]]
- 來源：[[s-ofstad-2011-visual-place-learning]]、[[s-basnak-2025-head-direction-cue-learning]]
- 工具：[[e-kir2-1]]、[[e-gal80ts]]
- 待開頁面：`e-epg-neuron`、`e-r15b07`、`e-r28d01`、`e-r38h02`
