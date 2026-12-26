---
title: Gaboxadol／THIP（GABA-A 受體促效劑）
created: 2026-12-27
updated: 2026-12-27
tags: [entity, active, sleep-arousal]
confidence: high
---

# Gaboxadol／THIP（GABA-A 受體促效劑）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **GABA-A 受體促效劑**：模擬中樞主要抑制性神經傳導物質 GABA 作用於離子通道型 GABA-A 受體、藉此增強抑制訊號並誘導果蠅入睡的藥物。
- **睡眠量與睡眠品質**：詳見 [[c-sleep-regulation]]；在果蠅實驗中，藥理增眠常被用來檢驗某種記憶缺損是否可透過補回或穩定睡眠而挽救（[[t-sleep-and-memory]]）。

## 是什麼

**Gaboxadol（化學名 4,5,6,7-tetrahydroisoxazolo[5,4-c]pyridin-3-ol，簡稱 THIP）是果蠅睡眠與記憶研究中最常使用的口服藥理促眠工具**，多以 **0.1 mg/mL** 混入飼料或瓊脂餵食果蠅（沿用 Dissel et al. 2015 協定；惟 [[s-yan-2026-pam-dpm-sleep-ltm]] 內部有 0.1 mg/mL vs 0.1 mM 的單位矛盾）。在邏輯上，它常作為「必要性之外的救援驗證」：當某個突變或神經操弄同時造成睡眠異常與記憶受損時，以 THIP 補回睡眠若能同時救回記憶，即支持睡眠是兩者之間的中介環節。

本庫目前共 **三篇** 來源實際以 THIP 執行藥理促眠與記憶救援實驗（給藥時機、對象與基準線截然不同）。

## 庫內誰用了它

| 來源 | 劑量與給藥時機 | 對象與記憶範式 | 得到什麼 |
|---|---|---|---|
| [[s-yan-2026-pam-dpm-sleep-ltm]] | 方法寫 `0.1 mg/ml`（約 0.57 mM），圖 9 圖說誤寫 `0.1 mM`（差近六倍）；**訓練後鞏固期 ZT12 起餵食 20 小時**（ZT7 為 1 h 加熱活化時刻） | 單次蔗糖趨向 24 h LTM（**僅針對 PAM-α1 1 h 活化**，未測 DPM 阻斷） | 補回訓練後睡眠並使實驗組記憶與對照組無顯著差異（Fig. 9F）；⚠️ 但餵食 THIP 後三組（含兩對照組）記憶基準全面偏低（約 5、12、15 vs 無 THIP 約 20–25），存在地板效應且僅屬部分回升；睡眠（單隻雌蠅）與記憶（混合性別）不同批，且同篇另有五組脫鉤操弄 |
| [[s-kumar-2026-amp-sleep-plasticity]] | 0.1 mg/mL 混入食物，**訓練前餵食 2 天** | 抗菌胜肽 Bomanin 缺失突變株（`ΔBom` 已交配雌蠅）之 5–30 min 味覺短期記憶（伸喙反射抑制） | 大幅增加 `ΔBom` 日夜睡眠（Fig. 8A），並顯著改善**訓練期與 5／15／30 min** 味覺記憶（`***`／`**`，n = 12/組，Fig. 8B；對照之下 L14:D10 光週期增眠對訓練期為 `ns`、僅改善 5–30 min 記憶）；惟圖 8 未並列 `iso w1118` 野生型對照，無法判定完全救回或部分改善 |
| [[s-segu-2025-tequila-sleep-memory]] | 0.1 mg/mL 混入食物與 1% 瓊脂，**訓練前給藥**（方法寫 36 h＋12 h 含藥飢餓；結果寫飢餓前 48 h；`confidence: medium`） | `tequila^f01792` 雄蠅之 Y 迷宮 24 h 趨向 LTM（2 M 蔗糖）＋ 48 h 機械睡眠剝奪對照 | 改善突變雄蠅日間睡眠時長（`p < 0.001`）與平均段長（`p < 0.01`，段數 `ns`），並使 LTM 中位數由約 −0.04 升至約 +0.08（`t(20)=2.320, p = 0.03`，與方法寫 6–7 重複矛盾且 4 組僅用兩組 *t* test；野生型基準在圖 4F 僅約 +0.04）；同步施以 48 h 機械剝奪取消救援（n = 3，正文誤植 `unpaired t test followed by Tukey` 且誤寫組名） |

## 已知的問題與使用陷阱

1. **給藥時機決定了它在回答哪一個問題：** [[s-yan-2026-pam-dpm-sleep-ltm]] 於**訓練後鞏固期（ZT12 起 20 h）**給藥，檢驗的是睡眠對記憶鞏固的即時救援；[[s-kumar-2026-amp-sleep-plasticity]] 與 [[s-segu-2025-tequila-sleep-memory]] 則於**訓練前**給藥 48 小時，操弄的是學習前的睡眠狀態（或殘留藥效），跨篇不可混為同一機制。
2. **GABA-A 受體（如 RDL）在蕈狀體直接參與學習抑制：** [[s-segu-2025-tequila-sleep-memory]] 在討論節自承，由於 GABA-A 受體亦直接表現於蕈狀體，單純餵食 THIP 難以排除藥物的非睡眠直接神經效應；必須搭配如該篇的「給藥同時機械剝奪睡眠」對照（或如 [[s-kumar-2026-amp-sleep-plasticity]] 搭配非藥物光週期增眠），才能將功勞歸給睡眠本身。
3. **THIP 可能壓低對照組基準、製造地板效應風險：** [[s-yan-2026-pam-dpm-sleep-ltm]] 圖 9F 顯示餵食 THIP 後連對照組記憶都全面壓低（約 12–15 vs 無 THIP 約 20–25），以「實驗組與對照組不顯著」宣告救援時須提防地板效應。
4. **日夜增眠分布依基因型基線而異：** 在 [[s-segu-2025-tequila-sleep-memory]] 中，夜間睡眠本就偏高的 `teq^f01792` 僅白天增眠（夜間 `ns`），但同篇 `w^1118`（夜間 `p = 0.002`）與 [[s-kumar-2026-amp-sleep-plasticity]] 的 `ΔBom`（Fig. 8A）在日夜皆顯著增眠，不能一概歸因於夜間天花板。

## 相關

- 主題與概念：[[t-sleep-and-memory]]、[[c-sleep-regulation]]
- 來源：[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-kumar-2026-amp-sleep-plasticity]]、[[s-segu-2025-tequila-sleep-memory]]
