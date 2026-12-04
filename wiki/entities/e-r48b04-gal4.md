---
title: R48B04 驅動品系（R48B04 driver lines）
created: 2026-12-01
updated: 2026-12-04
tags: [entity, active, cross-domain]
confidence: medium
---

# R48B04 驅動品系（R48B04 driver lines）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體與區室：** 蕈狀體（mushroom body）是果蠅腦中把氣味與好壞經驗連起來的構造；Kenyon 細胞（KC）的軸突成束排成幾條葉（α、α′、β、β′、γ），每條葉沿長度切成一格一格的「區室」，每格由一型多巴胺神經元（DAN）支配、一型輸出神經元（MBON）讀取（見 [[e-mushroom-body]]、[[c-mb-compartment]]）。
- **PAM：** 前腦前內側群的多巴胺神經元，約 130 顆，多半傳遞獎賞，支配水平葉（β′2、γ4、γ5、β1、β2、α1 等格）。見 [[e-dopaminergic-neuron]]。
- **γ5n：** γ5 格裡一個形態較窄的次群，Huetteroth et al. 2015 稱為 'γ5 narrow'。
- **驅動品系與 GAL80：** GAL4 驅動品系決定外加基因在哪些細胞表現；用某個片段驅動 GAL80，等於從 GAL4 的樣式裡扣掉那個片段標到的細胞（見 [[e-split-gal4]]）。
- **標記：** ※ 推論＝本庫推得、原文沒明說；？待查＝要靠本庫沒有的資料才能確認。

## 是什麼

**R48B04 是一段調控序列（啟動子片段）的編號，用它做成的驅動品系讓外加基因在一部分 PAM 群多巴胺神經元裡表現，主要是支配 β′2 與 γ4 兩格的 DAN，另外加上 γ5 格的一個次群（γ5n）。** 它與同樣標 PAM 的 [[e-r58e02]] 不同：R58E02 涵蓋得更廣（約 90 顆、約占 PAM 群七成），R48B04 窄得多（約 55 顆）。本庫三篇來源用到它，用途完全不同——一篇拿它成像、一篇拿它當「短期記憶 PAM」的代表、一篇拿它當主角逐步縮小範圍。

**它最常見的用法是與 R15A04-GAL80 合用。** R15A04-GAL80 會把 R48B04-GAL4 裡的 γ5n 扣掉而不動 β′2 與 γ4，於是「R15A04-GAL80; R48B04-GAL4」這個組合被 [[s-jovanoski-2023-reward-seeking-despite-punishment]] 稱為 **β′2&γ4 DAN**。這個組合最早見於 Lin et al. 2014（水獎賞記憶），本篇引用它。

## 版本與規模（各來源怎麼描述它標到誰）

| 版本 | 來源 | 來源的描述 |
|---|---|---|
| R48B04-GAL4 | Jovanoski 2023 | 正文：「約 55 顆 PAM DAN（另有約 12 顆 TH 陰性神經元），涵蓋支配 β′2 與 γ4 的多數 DAN，以及先前被稱為 γ5 narrow 的一個 γ5 次群」；延伸資料圖 3a 另有一張列出各驅動品系 PAM 與非 PAM 表現的表 |
| R15A04-GAL80; R48B04-GAL4 | Jovanoski 2023 | 延伸資料圖 3b–3e：GFP 在 β′2 與 γ4 有、γ5 沒有（影像取自 Lin et al. 2014 的原始共軛焦資料）。**這個組合實際標到幾顆，全篇沒有計數：？待查** |
| R48B04-GAL4 | Felsenberg 2018 | 正文只寫「PAM DAN」，成像時分區為 γ4、γ5、β′2p、β′2m；**該篇沒有說明它與 R58E02 涵蓋的範圍是否相同** |
| R48B04-GAL4 | Yan 2026 | 沿用 Yamagata 2015 的切法，稱它標到的是「STM-PAM」（短期記憶 PAM），末梢在 β′2、β1、γ1–5，與 R15A04-GAL4 標到的「LTM-PAM」只在 γ5 重疊 |

**三份描述之間有出入。** Jovanoski 2023 說 R48B04 主要是 β′2、γ4 與 γ5n，Yan 2026 轉述的範圍寬得多（β′2、β1、γ1–5），Felsenberg 2018 的成像只分了四格。本庫不把它開成跨來源矛盾，理由是三者都沒有自己做過完整清點：Yan 2026 是轉述 Yamagata 2015 的分類，Felsenberg 2018 只列了自己量的那幾格。**需要的是一份 R48B04-GAL4 的完整表現清點，本庫沒有。**

## 庫內誰用了它

| 來源 | 用哪個版本與工具 | 用來做什麼 |
|---|---|---|
| [[s-jovanoski-2023-reward-seeking-despite-punishment]] | R48B04-GAL4 與 R15A04-GAL80; R48B04-GAL4，驅動 CsChrimson（活化）、GtACR1（抑制）或 GCaMP6f ＋ tdTomato（成像） | 全篇的主角。以光代替糖訓練，造出「不顧 90 V 電擊、也不顧現成食物」的獎賞追求；抑制它寫下嫌惡記憶；無氣味只給 120 秒光，隨後的天真電擊迴避與蔗糖趨近都變差；鈣成像顯示 β′2 與 γ4 對氣味反應大、γ5n 對糖反應大，且分別被飢餓與脫水調高 |
| [[s-felsenberg-2018-memory-extinction]] | R48B04-GAL4 驅動 GCaMP6f（離體腦成像） | 活化 M4β′／M6 時量 PAM 末梢的反應：γ5 的 ΔF/F₀ 約 +1.75（5 顆腦，從圖判讀），γ4 無反應，β′2p／β′2m 輕微抑制 |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | R48B04-GAL4 驅動 dTrpA1（熱活化 1 小時） | 當成「短期記憶 PAM」的對照組：訓練後活化它**不**損害 24 小時記憶，而活化 R15A04-GAL4（長期記憶 PAM）會。兩條品系的對比是該篇把責任縮到 α1 的第一步 |
| [[s-owald-2015-mbon-activity-behavior]] | **R48B04-LexA**（不是 GAL4），當 GRASP 的一半，配 VT1211-GAL4 | 在葉末端與 SMP 兩處看到 GRASP 訊號。**本篇用它代表「獎賞型多巴胺神經元」**，引 Lin et al. 2014；表現圖樣見圖 S1A（本機 PDF 缺） |
| [[s-reyes-2026-vpm3-sleep-arousal]] | `R48B04-GAL4` 驅動 `UAS-Shi^ts1^`（上位實驗，n ＝ 99） | 在 31 °C 關掉輸出、同時活化章魚胺神經元 VPM3：阻斷部分壓抑了夜間失眠（圖 6F，`***`）。**該篇另外指出一件本頁先前沒有記錄的事**：這條品系含 **OAMB（章魚胺受體）的順式調控模組**，出自 Watanabe 等 2017 為四個章魚胺受體基因建立的 34 條 GAL4 收集。**所以它的表現樣式是由受體基因的調控區決定的**，用它代表「PAM」時要記得這一點（見 [[e-octopamine-receptor]]） |

數值見各來源頁與 [[numbers]]。

## 已知的問題

- **「扣掉 R48B04」與「標到 R48B04」不是同一個範圍。** Jovanoski 2023 的圖 2b 顯示，R48B04-**GAL80** 從 *0273-GAL4* 的約 135 顆 PAM 裡扣掉了約 90 顆，而 R48B04-**GAL4** 本身只標約 55 顆（本庫相減）。該篇自己在另一處寫過「GAL80 不一定忠實重現同一片段 GAL4 的表現樣式」（引 Chen et al. 2019），但沒有把這句話與圖 2b 的數字並列。**引用「扣掉 R48B04 的細胞之後效果消失」時，不能直接換成「R48B04-GAL4 標到的那 55 顆是必要的」。**
- **β′2&γ4 這個組合沒有被計數過。** 本庫最倚重它的那一篇（Jovanoski 2023）用它做了大半的機制實驗，卻從未報告它標到幾顆 DAN。
- **非 DAN 的表現沒有被完全排除。** Jovanoski 2023 用 tsh-GAL80 排除了腹神經索的貢獻，但作者自陳無法完全排除腦中其他非 PAM 神經元。
- **三篇對它涵蓋哪些區室的描述不一致（見上一節）**，而三篇都沒有自己清點。

## 相關

- 品系：[[e-r58e02]]（涵蓋更廣的 PAM 品系）、[[e-split-gal4]]、[[e-th-gal4]]、[[e-mb504b]]
- 細胞：[[e-dopaminergic-neuron]]、[[e-mbon-gamma4]]、[[e-mbon-gamma5beta2a]]
- 工具：[[e-cschrimson]]、[[e-gcamp]]
- 概念：[[c-mb-compartment]]、[[c-us-substitution]]
- 主題：[[t-innate-learned-integration]]、[[t-memory-updating]]、[[t-mbon-dan-feedback]]
- 來源：[[s-jovanoski-2023-reward-seeking-despite-punishment]]、[[s-felsenberg-2018-memory-extinction]]、[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-owald-2015-mbon-activity-behavior]]
- 待開頁面：`e-r15a04-gal80`、[[e-pam-cluster]]
