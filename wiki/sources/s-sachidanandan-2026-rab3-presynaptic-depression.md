---
title: "Memory formation requires Rab3-mediated presynaptic depression"
citation: "Nature Communications 17, 12441 (2026). doi: 10.1038/s41467-026-79886-8 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13870268/)"
created: 2026-12-24
updated: 2026-12-24
tags: [source, active, mb-learning]
confidence: high
---

<!-- 本機 PDF：papers/2026-Memory%20formation%20requires%20Rab3-mediated%20presynaptic%20depression.pdf -->

# Memory formation requires Rab3-mediated presynaptic depression
**果蠅記憶形成需要 Rab3 媒介的突觸前抑制**

| 項目 | 內容 |
|---|---|
| 出處 | Nature Communications 17, 12441 (2026). doi: 10.1038/s41467-026-79886-8 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13870268/) |
| 日期 | 發表：2026-12-15（收稿 2024-01-12・接受 2026-10-27） |
| 通訊作者 | **David Owald**（david.owald@charite.de）、Stefan Hallermann（hallermann@medizin.uni-leipzig.de）、Robert J. Kittel（kittel@uni-leipzig.de） |
| 作者 | 共 17 人：Divya Sachidanandan（共同第一作者）、Aishwarya Aravamudhan（共同第一作者）、Isabella S. Balles（共同第一作者）、Achmed Mrestani、Jana Nerlich、Marius Lamberty、Natalie Hasenauer、Nadine Ehmann、Dennis Pauls、Teresa Seubert、Alice Fallaha、Isabella Maiellaro、Mareike Selcho、Manfred Heckmann、**David Owald**、Stefan Hallermann、Robert J. Kittel |
| 機構 | 德國萊比錫大學（Leipzig University）生命科學院動物生理系、醫學院神經科／生化所／Carl-Ludwig 生理所；柏林夏里特醫學院（Charité – Universitätsmedizin Berlin）神經生理所；符茲堡大學（University of Würzburg）；英國諾丁漢大學（University of Nottingham） |
| 資料庫 | 雙囊泡池模擬程式與範例資料公開於 GitHub（`https://github.com/HallermannLab/rab3`，Zenodo `doi:10.5281/zenodo.23170129`）；Source Data 試算表載於出版社網站（本庫未下載） |
| 補充資料 | Supplementary Figs. 1–13、Supplementary Table 1、Source Data（`https://doi.org/10.1038/s41467-026-79886-8`；**本機 PDF 未附，本庫未取得**） |
| 編輯／審查 | 具名部分審查制：致謝 Dion Dickman 及其他匿名審查人（公開同儕審查檔載於出版社網站） |

> 本篇共同通訊作者 **David Owald** 為本庫 [[s-owald-2015-mbon-activity-behavior]] 與 [[s-lin-2014-water-reward-thirsty-drosophila]] 作者群成員，直接切入 [[t-dopamine-to-plasticity]] 的長期核心難題。**本篇為 CC BY 4.0 開放取用**（© The Author(s) 2026），圖片與 PDF 可自由使用與散布（本庫依統一規則不將 PDF 納入 git，七張主圖以 300 dpi 裁切重製並逐張標明出處與授權）。

---

## 為什麼重要

在果蠅 [[e-mushroom-body]] 的嫌惡嗅覺學習中，有一個困擾領域近二十年的核心悖論：多巴胺與氣味配對會活化 Kenyon 細胞（[[e-kenyon-cell]]）內的腺苷酸環化酶（[[e-rutabaga]]）使突觸前 cAMP 濃度上升（[[s-tomchik-2009-camp-dynamics]]、[[s-handler-2019-dopamine-receptor-timing]]），但在多數中樞與周邊突觸中 cAMP 上升通常造成突觸增強，為何在果蠅 KC→MBON 突觸卻引發突觸前抑制（presynaptic depression，見 [[s-hige-2015-heterosynaptic-plasticity]]、[[s-perisse-2016-feedforward-inhibition-toggle]]）？

本篇以小 GTP 酶 **Rab3** 作為切入點，將成蟲蕈狀體學習與幼蟲神經肌肉接點（NMJ）高解析度突觸機制串聯起來：(1) 在成蟲 γ-KC 以 CRISPR/Cas9 敲除 `rab3` 顯著損害短期嫌惡嗅覺學習，`rab3^rup` 全體無效突變則徹底消除成蟲與幼蟲學習；以活體雙光子鈣成像量測 [[e-mbon-gamma1pedc]]（MVP2），證實 KC 敲降 `rab3` 消除了學習誘發的 CS+ 突觸抑制；(2) 在幼蟲 NMJ，藥理（forskolin）與光遺傳腺苷酸環化酶（`bPAC^wt`）產生高濃度 cAMP 時，均需 GTP 結合態 Rab3 與 PKA 下游受質（RIM、Synapsin、Rabphilin）媒介——高 cAMP 引發 >20 倍的自發迷你釋放（miniature release）飆升與短暫增強後之持久誘發釋放抑制（10 min 60 Hz 串列首個 EPSC 降至 ~25%、20 min 0.2 Hz 降至 ~20%），雙囊泡池模型與三種不同活性 `bPAC` 變體指向「過度自發釋放耗竭慢回復高釋放機率囊泡池（N2）」；(3) STED 與單分子 dSTORM 顯示高 cAMP 在 `rab3` 依賴下不破壞活性區（AZ）基本架構，但引起鈣通道 Cacophony（Cac）與囊泡融合位點蛋白 Unc13A 的奈米重排／緻密化。

在本庫的知識座標中，本篇直接補強 [[t-dopamine-to-plasticity]] 與 [[c-camp-signaling]]，並更新 [[e-mbon-gamma1pedc]]、[[e-r13f02]] 與 [[e-gmr71g10-gal4]]。但引用本篇提出「囊泡耗竭＝蕈狀體學習抑制機制」時必須看清一道核心鴻溝：全部學習行為與鈣成像在**成蟲膽鹼性 KC→MBON 突觸**（圖 1），而全部電生理、bPAC、囊泡耗竭模型與超解析度成像都在**幼蟲麩胺酸能 NMJ**（圖 2–7），且僅在 KC 回補 `rab3`（`MB247-GAL4`）無法救回 `rab3^rup` 學習缺陷；兩套突觸間的機制外推仍屬假說。

---

## 論文摘要（原文與中譯）

> Presynaptic forms of plasticity occur throughout the nervous system and play an important role in memory formation across phyla. In Drosophila, synaptic depression is a main substrate of cyclic AMP (cAMP)-dependent learning in the mushroom bodies. However, the underlying molecular mechanisms are not understood. Here we show that the small GTPase Rab3 is a key mediator of cAMP-induced presynaptic plasticity. Rab3 is required for short-term aversive memory in Drosophila and, consequently, Rab3 knockdown leads to impaired learning-induced synaptic depression. Pharmacological and optogenetic cAMP production at the neuromuscular junction triggered concentration-dependent alterations of synaptic transmission, including lasting depression of evoked neurotransmitter release and strongly facilitated spontaneous release. These changes required Rab3, correlated with nanoscopic rearrangements of voltage-gated calcium channels and Unc13A at the presynaptic active zone, and were supported by protein kinase A signalling. We propose that cAMP- and Rab3-mediated synaptic depression, caused by vesicle depletion, may be mechanistically linked to learning-induced plasticity and the manifestation of memory traces.

**中譯**（本節為忠實翻譯，非自撰內容）：

突觸前形式的可塑性遍布神經系統，並在跨門類動物的記憶形成中扮演重要角色。在果蠅中，突觸抑制是蕈狀體中環磷酸腺苷（cAMP）依賴性學習的主要基質。然而，其背後的分子機制仍未被理解。在此，我們證明小 GTP 酶 Rab3 是 cAMP 誘發突觸前可塑性的關鍵媒介。果蠅短期嫌惡記憶需要 Rab3，因此敲降 Rab3 會導致學習誘發的突觸抑制受損。在神經肌肉接點透過藥理與光遺傳方式產生 cAMP 會觸發濃度依賴的突觸傳遞改變，包括誘發性神經傳導物質釋放的持久抑制，以及自發釋放的強烈促進。這些變化需要 Rab3，與突觸前活性區中電壓門控鈣通道與 Unc13A 的奈米級重排相關，並受到蛋白激酶 A（PKA）訊號支持。我們提出，由囊泡耗竭引起的 cAMP 與 Rab3 媒介突觸抑制，可能在機制上與學習誘發的可塑性及記憶痕跡的表現相連。

---

## 科普文

想像一座水塔（神經元突觸前末端的囊泡庫存），平常接到按鈕指令（動作電位）才會開大閘門放水（誘發性神經傳導物質釋放）。在神經科學裡，有一道困擾果蠅記憶研究近二十年的謎題：當果蠅把氣味和電擊配對時，大腦記憶中樞「蕈狀體（mushroom body, MB）」裡細胞內訊號分子 cAMP 會上升；在多數神經元裡，cAMP 升高通常是把突觸訊號變強，但在果蠅蕈狀體裡，cAMP 升高反而是把輸出突觸變弱（突觸前抑制）。**為什麼同一個上游訊號，卻讓突觸輸出越來越小？**

德國萊比錫大學與柏林夏里特團隊（含 David Owald 與 Robert Kittel）把焦點鎖定在一個黏在突觸囊泡上的小開關蛋白 Rab3。他們先在成蟲果蠅的蕈狀體 γ 型 Kenyon 細胞裡用基因編輯（CRISPR/Cas9）敲掉 `rab3`，果蠅的 2 分鐘短期嫌惡記憶明顯變差；若是全身缺失 `rab3` 的突變果蠅，成蟲和幼蟲的嫌惡學習幾乎完全歸零，但牠們對氣味和電擊的先天躲避都正常。接著，作者用活體雙光子顯微鏡觀察接收 γ1 區室訊號的關鍵輸出神經元（MVP2）：正常果蠅學完「氣味配電擊」後 20–30 分鐘，對電擊氣味的反應明顯低於未配對氣味（突觸抑制），但只要在 Kenyon 細胞裡敲降 `rab3`，這道學習誘發的突觸抑制就消失了。**這說明 Rab3 是果蠅短期記憶與學習誘發突觸抑制的必要零件。**

由於成蟲蕈狀體單一突觸太小、無法直接插電極記錄單顆囊泡釋放，作者轉往操作精密的幼蟲神經肌肉接點拆解機制。先用藥物 forskolin 緩慢提高 cAMP，正常運動神經元釋放變強，`rab3` 突變株沒有反應（儘管螢光感測器確認兩者產生的 cAMP 一樣多）。接著改用藍光啟動的光遺傳酵素 `bPAC` 在突觸前大量製造高濃度 cAMP，正常神經元在照光初期先短暫變強，接著便一路大幅衰減到只剩約兩成（而且關燈後至少持續 10 分鐘）；與此同時，神經元在沒收到電指令時的自發「迷你釋放」飆升超過 20 倍（高達每秒約 145 次），而 `rab3` 突變株在同樣照光下幾乎沒有變化。結合 60 Hz 高頻電刺激與雙囊泡池數學模型（區分為補貨快的低效率池與補貨慢的高效率池），作者提出一個反直覺的解釋：高濃度 cAMP 透過 Rab3 與蛋白激酶 A（PKA）路徑讓囊泡變得過度容易融合，導致補貨緩慢的高效率囊泡在自發釋放中被耗盡，結果真正來指令時反而無泡可放。換用三種產量由低到高的 `bPAC` 變體，也驗證了自發釋放越快、誘發輸出掉得越深；單分子超解析度顯微鏡更顯示，高 cAMP 並未拆毀活性區骨架，而是讓鈣通道與囊泡融合位點蛋白往內收緊重排，且需結合 GTP 的活化態 Rab3 才能發生。**在模式突觸中，高濃度 cAMP 並非直接踩煞車，而是靠過度自發釋放耗竭囊泡池來表現出持久抑制。**

不過，在把這套機制當成蕈狀體學習的最終解答之前，有三個落差必須看清。第一，行為與記憶痕跡是在成蟲膽鹼性蕈狀體突觸測的，而囊泡耗竭、高頻自發釋放與奈米重排全是在幼蟲麩胺酸能運動神經元測的；成蟲學習當下局部 cAMP 濃度究竟有多高、Kenyon 細胞是否真的靠高頻自發釋放來耗竭囊泡，本篇尚未在原位驗證。第二，把 `rab3` 單獨補回突變果蠅的 Kenyon 細胞裡未能救回學習，連全神經元補回也只部分救回，顯示 `rab3` 的角色不只限於 Kenyon 細胞（或與發育期活性區結構改變有關）。第三，本篇在成蟲活體鈣成像使用持續性 RNAi 敲降（未加時間開關隔離發育期），且行為與鈣成像用了兩套不同的氣味、電壓與時間流程。**本篇確立了 Rab3 為學習誘發突觸前抑制的必要媒介，並在模式突觸提出可定量檢驗的囊泡耗竭假說，但跨突觸外推仍待蕈狀體原位實測。**

---

## 專業文

### 一、概述

- **主要問題**：果蠅蕈狀體（[[e-mushroom-body]]）嫌惡嗅覺學習依賴突觸前 cAMP 升高並引發 KC→MBON 突觸前抑制（[[c-kc-mbon-plasticity]]），小 GTP 酶 **Rab3** 是否為此學習誘發突觸抑制所必需？高濃度 cAMP 又如何經由 Rab3、PKA 與活性區奈米重組，將突觸傳遞由增強推向持久抑制？
- **重要性**：補齊 [[t-dopamine-to-plasticity]] 中「cAMP 上升為何導致突觸前抑制」的關鍵分子環節，首度結合果蠅成蟲學習／活體雙光子成像與幼蟲 NMJ 電生理、雙囊泡池計算模型及 STED／dSTORM 單分子奈米顯微術，提出以「過度自發釋放耗竭慢回復高 `p_r` 囊泡池」解釋 cAMP 誘發突觸前抑制的統一假說。
- **發表當時的領域現狀（2026）**：果蠅嫌惡學習已知在 KC 觸發 *rutabaga* 依賴之 cAMP 升高（[[s-tomchik-2009-camp-dynamics]]、[[s-handler-2019-dopamine-receptor-timing]]）並引發 KC→MBON 突觸抑制（[[s-hige-2015-heterosynaptic-plasticity]]、[[s-perisse-2016-feedforward-inhibition-toggle]]；Yamada et al. 2024 亦證實環核苷酸可於 MB 誘發雙向長時程可塑性）。另一方面，Rab3 在果蠅 NMJ 已知控制活性區蛋白組成（Graf et al. 2009；Ehmann et al. 2014），而海馬迴苔狀纖維與果蠅 NMJ 的 cAMP／PKA 路徑多報導突觸增強（Castillo et al. 1997；Cheung et al. 2006），高濃度 cAMP 如何轉為抑制缺乏分子解釋。

### 二、方法

```mermaid
flowchart TD
    A["成蟲與幼蟲嫌惡學習（Fig. 1, S1）<br/>γ-KC CRISPR（GMR71G10>Cas9;Rab3-gRNA, 29°C 2d）<br/>rab3^rup null；EA/IAA 1:100, 12×60 V, 2 min 測驗"] --> B["活體雙光子鈣成像（Fig. 1f–h, S2）<br/>2–7 d 雌蠅（30°C 2–7d）；MCH/OCT 1:1000, 10×120 V<br/>訓後 20–30 min 錄 MVP2（GMR12G04>GCaMP6m）± R13F02>rab3-RNAi"]
    C["幼蟲 NMJ TEVC 電生理（Figs. 2–4, 7）<br/>三齡雄幼蟲肌 6（A2/A3），HL-3（1 mM Ca²⁺；HFMR 0.5 mM）<br/>100 µM FSK 或 ok6>bPAC（470 nm, ~92 µW/mm², 20 min）"] --> D["60 Hz（100 脈衝）與雙囊泡池模型（Fig. 3–4）<br/>C++ simplex 擬合 N0/N1/N2、k1/k2、p1/p2<br/>三種活性 bPAC 變體（wt/medium/low）"]
    C --> E["超解析度奈米顯微術（Figs. 5–6）<br/>STED（775 nm, 30 nm 像素）：Brp 與 Cac^sfGFP<br/>雙色 dSTORM（HILO, 15,000 幀, HDBSCAN+CGAL）：Cac 與 Unc13A"]
    C --> F["PKA 受質與 Rab3 調控因子（Fig. 7）<br/>H89、syn^KO、rph^RNAi、rim^KO；rab3-GAP/GEF 突變<br/>4×100 Hz HFMR 與 Epac1-camps FRET（Fig. 2f–h）"]
```

- **成蟲與幼蟲行為制約（Fig. 1a–b, e；Methods p. 14）**：成蟲每組約 150 隻（5–8 日齡；CRISPR 實驗前 2 天置 29 °C），25 °C、80% 濕度全暗環境，四通道同步裝置（氣流 ~15 L/min）。氣味為乙酸乙酯（EA）與乙酸異戊酯（IAA）（石蠟油 1:100），1 min CS+ 配 12 × 60 V 電擊 → 30 s 間隔 → 1 min CS− → T 迷宮選擇 2 min。`PI = (#CS+ − #CS−)/#total`（**嫌惡學習為負值**，兩組互補平均得 LI，見 [[c-performance-index]]）。幼蟲測試採 1.5% 洋菜 ± 1.5 M NaCl、乙酸戊酯（amyl acetate，1:100）／未稀釋 3-辛醇三輪 5 min（每回 30 隻）。
- **活體雙光子鈣成像（Fig. 1f–h；Methods p. 13）**：2–7 日齡雌蠅（25 °C 飼養，測前 2–7 天移至 30 °C 提高 GCaMP 表現），頭腳固定後於全暗中給予 50 s 氣味（MCH 與 OCT，礦物油 1:1000）配 10 × 1.5 s、120 V 電擊（間隔 3.5 s）→ 45 s 間隔 → 50 s CS−。訓後開頭殼（無糖 HL3 含 1.75 mM Ca²⁺、木瓜蛋白酶 12 min），於**訓後 20–30 分鐘**在 Nikon A1R+（25× 水鏡、900 nm、2 fps）錄取 [[e-mbon-gamma1pedc]]（`GMR12G04-LexA > LexAop-GCaMP6m`，對比 [[e-r13f02]] `> UAS-rab3-RNAi` VDRC KK 100787）兩輪 5 s 氣味刺激（**第一輪氣味刺激因調焦而捨棄不計**）。
- **幼蟲 NMJ 電生理與 FRET（Figs. 2–4, 7；Methods p. 12）**：三齡雄幼蟲 A2/A3 節肌 6 雙電極電壓鉗（TEVC，誘發 EPSC 於 −60 mV、mini 於 −80 mV，HL-3 含 1.0 mM Ca²⁺，HFMR 改 0.5 mM Ca²⁺），10 kHz 取樣／1 kHz 濾波。`bPAC` 以 470 nm 藍光 LED（~92 µW/mm²）連續照射 20 min（三變體催化速率：`bPAC^low` R278A 1.6、`bPAC^medium` F198Y 17、`bPAC^wt` 93 分子 cAMP/min）。`Epac1-camps`（[[e-epac-camp-sensor]]）於 `dVGlut-GAL4` 運動神經元以 435 nm 激發量測 YFP/CFP 比值並以 100 µM IBMX 標準化。
- **超解析度顯微術與模擬（Figs. 4–6；Methods p. 12–14）**：2D STED（Abberior Infinity Line，60×/1.42 NA、775 nm 損耗雷射、30 × 30 nm 像素）；dSTORM（Zeiss Elyra，100×/1.46 NA、HILO 照明、15,000 幀 × 12 ms、LOCAN + HDBSCAN + CGAL 2D alpha shapes；Brp 定義面朝上 AZ `circularity ≥ 0.6`，Unc13A 去噪距離 ≤ 20 nm）。雙囊泡池模型以 C++ simplex 擬合 7 個自由參數（`N0, N1, N2, k1, k2, p1, p2`；`k0 = 0.031 s⁻¹`、`τf = 0.1 s`），程式碼公開於 GitHub。統計以 Shapiro-Wilk 驗常態後擇 t 檢定／Mann-Whitney／Wilcoxon／ANOVA／Kruskal-Wallis，模型參數與 STED/dSTORM 分採 Bonferroni ×7 與 ×2 校正。

### 三、結果

#### 3.1 蕈狀體 Rab3 為短期嫌惡學習與學習誘發 KC→MBON 突觸抑制所必需（圖 1）

以 [[e-gmr71g10-gal4]] 在 γ-KC 驅動 CRISPR/Cas9 敲除 `rab3`（`γKC > rab3^CRISPR`），使 γ 葉抗 Rab3 螢光比值顯著下降（`γ/smp` *p* < 0.0001、`γ/α′β′` *p* = 0.0004，n = 10，圖 1c–d），並顯著損害短期嫌惡學習（LI 由兩對照組約 −0.40 與 −0.38 減弱至約 −0.24，*p* = 0.021 與 0.008，n = 12，圖 1b）。全體突變株 `rab3^rup` 則徹底消除成蟲（LI 約 −0.05 vs `wt` 約 −0.41，*p* < 0.0001，n = 9，圖 1e）與幼蟲學習（補充圖 S1c），但先天電擊與氣味迴避正常（S1a–b）。然而，僅在 KC 回補 `UAS-rab3`（[[e-mb247-gal4]]）**未能救回** `rab3^rup` 學習（S1d），全神經元 `elav-GAL4` 則提供部分救援（S1e）。活體雙光子成像顯示，對照組在嫌惡訓練後 20–30 分鐘於 MVP2（[[e-mbon-gamma1pedc]]）呈現顯著的 CS+ 氣味鈣反應抑制（MCH CS+ *p* = 0.003，n = 10；OCT CS+ *p* = 0.04，n = 9），而在 KC 敲降 `rab3`（`GMR13F02 > UAS-rab3-RNAi`）後此突觸抑制完全消失（MCH CS+ n.s.，n = 9；OCT CS+ n.s.，n = 14，圖 1f–h）。

![Figure 1：γ-KC 敲除或全體缺失 rab3 損害短期嫌惡學習，KC 敲降 rab3 消除 MVP2 學習誘發突觸抑制](../../assets/sachidanandan2026-fig1.jpg)

<small>圖片出處：Sachidanandan, Aravamudhan, Balles et al. *Nature Communications* 17: 12441 (2026)，Figure 1。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13870268/)。</small>

> **原圖說（Figure 1）：** Synaptic depression underlying short-term aversive learning is Rab3-dependent. a Scheme of the protocol and the apparatus for olfactory classical conditioning using electroshock-conditioned (CS+) and unconditioned (CS−) odours. b CRISPR/Cas9-mediated knockout of rab3 specifically in γKCs (red; rab3CRISPR) significantly reduces learning compared to genetic controls (grey; n = 12 experiments per genotype). c Illustration of mushroom body (MB) γKCs (red) and antibody staining against Rab3 with γ-lobe (1), α’β’-lobes (2), and superior medial protocerebrum (smp; 3) indicated. Scale bars 10 µm. d γKCs>rab3CRISPR decreases the antibody signal in the γ-lobe (n = 10 brains per genotype). e Short-term aversive learning is disrupted in rab3rup flies (n = 9 experiments per genotype). f Training protocol before imaging odour-evoked responses using GCaMP6m expressed in MVP2 neurons (MBON- γ1pedc). g, h rab3 knockdown in KCs (red; KC>rab3KD) significantly impairs synaptic depression to the conditioned odour compared to genetic controls (grey). g MCH (green) is CS+: trained genetic control (grey, n = 10), trained rab3 knockdown (red, n = 9). h OCT (purple) is CS+: trained genetic control (grey, n = 9), trained rab3 knockdown (red, n = 14). All data are presented as mean ± SEM, P values (b, d, e): two-sided Mann–Whitney or t test; g, h two-sided paired t test or Wilcoxon matched pairs. Source data are provided as a Source Data file.

**圖說中譯：** 短期嫌惡學習背後的突觸抑制具 Rab3 依賴性。（a）古典嗅覺制約裝置示意圖。（b）γ-KC 專一 CRISPR 敲除 `rab3` 顯著降低學習（n = 12／組）。（c–d）γ 葉抗 Rab3 免疫染色與比值定量（n = 10／組）。（e）`rab3^rup` 短期學習喪失（n = 9／組）。（f–h）MVP2（`MBON-γ1pedc`）活體雙光子鈣成像：對照組在 MCH CS+（n = 10）或 OCT CS+（n = 9）均出現 CS+ 抑制，KC 敲降 `rab3` 組（n = 9、14）則消失。

**解讀：** 本圖是全篇唯一在成蟲蕈狀體取得的實驗數據，同時具備行為（圖 1b, e）與生理（圖 1g–h）證據，但存在四項關鍵限制：(1) **行為與成像流程不同**：行為測的是 EA/IAA、60 V、2 分鐘，成像測的是 MCH/OCT、120 V、20–30 分鐘；(2) **圖 1g–h 缺乏 `UAS-rab3-RNAi/+` 單親本對照與成蟲期時間限制**（`GMR13F02 > rab3-RNAi` 無 `Gal80^ts`，無法完全排除發育期影響）；(3) 圖 1h 中 `KC > rab3^KD` 的鈣反應峰值整體散度極大（單蠅峰值飆升至 ~75 A.U.），統計檢定僅做各組內 CS+ vs CS− 配對比較，未做組間交互作用檢定；(4) 圖 1b 兩對照皆為單親本，而圖 1d 抗 Rab3 染色顯示 γ-KC CRISPR 僅屬部分降低（比值由 ~1.1 降至 ~0.7），與行為部分受損相符。

#### 3.2 幼蟲 NMJ 的 forskolin cAMP 增強依賴 Rab3，但 cAMP 生成本身不受影響（圖 2）

在幼蟲 NMJ 施加 100 µM forskolin（FSK）20 分鐘使野生型誘發 EPSC 振幅與量子含量顯著上升（量子含量 0 min: 108 ± 9.4 → 20 min: 170 ± 9.8，n = 13，*p* < 0.0001），`rab3^rup` 則完全喪失增強（量子含量 0 min: 108 ± 13.3 → 20 min: 111 ± 9.6，n = 8，*p* = 0.62，圖 2b–c），且兩組迷你振幅在 FSK 後皆略降（`wt` *p* = 0.008、`rab3^rup` *p* = 0.014，作者歸因於可能之突觸後變化），`rab3^rup` 迷你頻率亦見輕微下降（*p* = 0.003，圖 2e）；另在運動神經元驅動 `rab3^CRISPR` 呈現形態與 cAMP 缺陷之次效表型（補充圖 S3）。以 `Epac1-camps` FRET 直接量測運動神經元 FSK 劑量反應曲線（100 nM–20 µM），`wt` 與 `rab3^rup` 無顯著差異（n = 10／組，*p* > 0.05，圖 2f–h），排除 Rab3 影響 cAMP 產生本身。

![Figure 2：FSK 誘發 NMJ 突觸增強依賴 Rab3，但 Epac1-camps FRET 顯示 cAMP 產量不受影響](../../assets/sachidanandan2026-fig2.jpg)

<small>圖片出處：Sachidanandan, Aravamudhan, Balles et al. *Nature Communications* 17: 12441 (2026)，Figure 2。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13870268/)。</small>

> **原圖說（Figure 2，節錄）：** Rab3 is required for cAMP-induced presynaptic potentiation. a Two-electrode voltage-clamp configuration at the NMJ. b Example EPSCs of wt (black) and rab3rup (red) before and 20 min after 100 µM FSK application. c Quantification of EPSC amplitudes. Data (wt n = 13, rab3rup n = 8 NMJs) are normalized to the initial amplitude and plotted as mean ± SEM. d Example miniature traces of wt (black) and rab3rup (red) before and 20 min after 100 µM FSK application. e Quantification of miniature (mini) amplitudes and frequency (wt n = 8, rab3rup n = 7 NMJs). P values: two-sided Wilcoxon matched-pairs (wt amplitude) or two-sided paired t test (all others). f Epac1-camps scheme and pseudocolour FRET images (YFP/CFP ratios) of motoneuron terminals (dvglut-GAL4 > UAS-Epac1-camps) with low and high cAMP levels. Scale bar 2 µm. g Absolute FRET values (YFP/CFP ratios) recorded at an example wt NMJ upon addition of FSK and subsequently 100 µM IBMX... h The individual points of the concentration-response curves obtained from traces as in g do not differ significantly between wt and rab3rup NMJs (n = 10 NMJs per genotype; P > 0.05, two-sided Mann–Whitney or t test). Data are presented as mean ± SEM. Source data are provided as a Source Data file.

**圖說中譯：** cAMP 誘發之突觸前增強需要 Rab3。（a–c）NMJ 雙電極電壓鉗與 100 µM FSK 處理 20 分鐘於 `wt`（n = 13）提升 EPSC，`rab3^rup`（n = 8）無效。（d–e）迷你振幅與頻率定量（`wt` n = 8、`rab3^rup` n = 7）。（f–h）`Epac1-camps` FRET（比例尺 2 µm）量測 FSK 劑量反應（n = 10／組，n.s.）。

**解讀：** 本圖清楚展示「中等幅度」cAMP 升高（FSK）在 NMJ 產生的是增強而非抑制，且 `rab3^rup` 雖保有完整 cAMP 訊號生成卻完全無法轉化為突觸增強。

#### 3.3 光遺傳高 cAMP 透過 Rab3 引發 >20 倍迷你釋放飆升與持久誘發抑制（圖 3）

以 `ok6-GAL4 > bPAC^wt`（`pre > bPAC^wt`）連續 20 分鐘藍光產製突觸前高濃度 cAMP，使對照組迷你頻率急劇飆升 >20 倍（4–5 min 達 ~145 Hz、20 min 仍 ~100 Hz，n = 7–16，圖 3b–c）；誘發 EPSC 則先短暫增強（~1.4 倍）隨後大幅抑制至基線 ~20%（n = 10，圖 3d），且關燈後至少持續 10 分鐘（補充圖 S4）。此雙相反應在 `rab3^rup, pre > bPAC^wt`（n = 10）與突觸後表現 `g7-GAL4 > bPAC^wt`（n = 8）中完全消失（圖 3b–d）。以 60 Hz（100 脈衝）串列刺激評估 10 分鐘照光前後，首個 EPSC 降至約 25%（同步與非同步釋放同等受影響，補充圖 S6）、以累積振幅反推的立即可釋放囊泡池（RRP）顯著下降（*p* = 0.027，暗組與照光組 n = 10 對，圖 3e–g），而其餘 6 個未完全耗竭至 0 的 NMJ 之成對脈衝比 `EPSC2/EPSC1` 與 `EPSC1/RRP`（表觀釋放機率 `p_r`）無顯著變化（暗組 n = 10、照光組 n = 6，圖 3h–i）。

![Figure 3：突觸前 bPAC 光產 cAMP 經由 Rab3 引發迷你釋放飆升、RRP 下降與持久誘發抑制](../../assets/sachidanandan2026-fig3.jpg)

<small>圖片出處：Sachidanandan, Aravamudhan, Balles et al. *Nature Communications* 17: 12441 (2026)，Figure 3。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13870268/)。</small>

> **原圖說（Figure 3，節錄）：** Rab3 mediates a cAMP-dependent enhancement of miniature release and depression of evoked release. a Photo-induced cAMP production by bPAC. b Example traces and c quantification of miniature frequency upon light-tiggered cAMP elevation in wt (blue) and rab3rup (red) motoneurons (n = 7–16 NMJs, Supplementary Table 1). d EPSCs (0.2 Hz) normalized to the initial amplitude during 20 min light stimulation of bPACwt expressed in motoneurons of controls (blue, n = 10), rab3rup (red, n = 10), and the postsynapse (black, n = 8). e Train (100 pulses at 60 Hz) and recovery protocol applied twice, separated by 10 min light stimulation. ... f EPSC amplitudes in train (n = 10) and g cumulative plot with back-extrapolation to y axis for RRP estimates before (grey) and after 10 min illumination (blue). h The ratio of the first two EPSCs and i of the first EPSC to the RRP indicate an unaltered pr after 10 min light-induced cAMP production (dark n = 10, light n = 6 NMJs). Data are presented as mean ± SEM. P values (g) two-sided Wilcoxon matched-pairs; h, i two-sided t test. Source data are provided as a Source Data file.

**圖說中譯：** Rab3 媒介 cAMP 依賴的迷你釋放增強與誘發釋放抑制。（a）bPAC 光產 cAMP 示意。（b–c）照光 20 min 迷你頻率定量（n = 7–16）。（d）0.2 Hz 標準化 EPSC（`pre>bPAC^wt` n = 10、`rab3^rup` n = 10、`post>bPAC^wt` n = 8）。（e–i）60 Hz 串列刺激、RRP 估算（*p* = 0.027，n = 10 對）與 `EPSC2/EPSC1`、`EPSC1/RRP`（n.s.；暗組 n = 10、照光組 n = 6）。

**解讀：** 圖 3g 右側 RRP 散點圖實際上包含完整 10 對數據（照光組有 4 個藍點壓在 y = 0 軸線上，代表 RRP 完全耗竭），故以配對 Wilcoxon 檢定成立；而圖 3h–i 照光組變為 n = 6（改用非配對 t 檢定），係因那 4 個耗竭為 0 的 NMJ 無法作為分母計算比值。此外，圖 3c 圖說誤拼 `light-tiggered`。

#### 3.4 雙囊泡池模型與三階 `bPAC` 變體支持「自發釋放耗竭慢回復高 `p_r` 囊泡池」（圖 4）

雙囊泡池模型（`N1` 低 `p_1` 快補充 `k_1`；`N2` 高 `p_2` 慢補充 `k_2`）顯示，若固定照光前參數僅加入 150 Hz 迷你釋放，無法重現實驗曲線（補充圖 S9a–c）；當允許自由擬合其他參數並讓兩池均發生迷你釋放時，除提高 `k_1`（5.13 → 24.32 s⁻¹）與 `p_1`（0.035 → 0.108）外，模型亦大幅下調了 `N1`（798.3 → 164.5，縮減約 79%）、`N0`（7948 → 6434）與 `k_0`（0.031 → 0.014 s⁻¹），才重現 60 Hz 抑制與回復曲線，並使慢回復 `N2` 池被高頻自發釋放徹底耗盡（圖 4a–d）。實驗上改用低、中、高活性三種 `bPAC` 變體（`bPAC^low` 1.6、`bPAC^medium` 17、`bPAC^wt` 93 分子 cAMP/min），結果 20 分鐘後的誘發 EPSC 抑制深度與迷你頻率呈明顯負相關（圖 4e–g）；另提高電刺激頻率加速抑制（S10a）、降細胞外鈣至 0.4 mM 則轉為持續增強並壓低迷你頻率（S10b–c）。

![Figure 4：雙囊泡池模型與低中高三階 bPAC 變體證實誘發抑制與迷你頻率負相關](../../assets/sachidanandan2026-fig4.jpg)

<small>圖片出處：Sachidanandan, Aravamudhan, Balles et al. *Nature Communications* 17: 12441 (2026)，Figure 4。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13870268/)。</small>

> **原圖說（Figure 4）：** Modelling cAMP-induced synaptic depression. a Schematic illustration of a model containing two fusion-competent vesicle pools with normally primed vesicles (N1) exhibiting a low release probability (p1) and superprimed vesicles (N2) with a high release probability (p2), a supply pool (N0) and an infinite reserve pool (NR). ... b Model fit to the mean EPSC train (100 pulses at 60 Hz) and recovery-EPSCs before (grey) and after 10 min illumination (blue). c Illustration of light-induced miniature release from both fusion-competent pools depleting N2 vesicles (light blue). d Model fit to the mean train of EPSCs (100 pulses at 60 Hz) and recovery-EPSCs after 10 min illumination including increased miniature release. e Normalized EPSCs (0.2 Hz) during 20 min light stimulation of motoneuron-expressed bPAC variants (n = 9–10 NMJs). f Miniature frequency upon light-tiggered cAMP elevation by bPAC variants (n = 7–17 NMJs, Supplementary Table 1). g Normalized EPSC amplitudes (pre>bPACwt: n = 10, pre>bPAClow, pre>bPACmedium: n = 9 NMJs) are inversely correlated to mini frequencies (n = 8 NMJs per genotype) after 20 min light stimulation (line, linear regression). ... Source data are provided as a Source Data file.

**圖說中譯：** cAMP 誘發突觸抑制之模擬。（a–d）雙囊泡池模型（`N1`/`N2`/`N0`/`NR`）於照光前後之擬合，含高迷你釋放耗竭 `N2` 池機制。（e–g）低、中、高活性 `bPAC` 變體之 EPSC（n = 9–10）、迷你頻率（n = 7–17）與 20 分鐘線性回歸負相關（圖 g 未附 R² 或 *p* 值）。

**解讀：** 圖 4g 的線性回歸僅有 **3 個點**（三種 `bPAC` 變體均值，無報告 *R²* 或 *p* 值），且基線 `t = 0` 因重疊被排除；其趨勢清楚但屬小樣本條件對照。另圖 4d 模型擬合的回復尾段（50–100 s）略平緩於實測均值（雖仍在 SEM 陰影內），且方法節第 14 頁誤將 `N0, N1, N2` 的索引寫成 `x = 1–3`（應為 `0–2`）並誤拼 `px,intial`。

#### 3.5 STED 顯示活性區基本架構完好，dSTORM 揭露 Rab3 依賴的 Cac 與 Unc13A 奈米緻密化（圖 5–6）

2D STED 顯示照光 20 分鐘後，對照組與 `rab3^rup` 的 AZ 面積（Brp 定義）、Brp/Cac 斑點大小與數量經 Bonferroni ×2 校正後皆無顯著變化（圖 5；對照 Cac 斑點大小未校正 *p* = 0.035），排除活性區瓦解造成抑制。進一步以單分子 dSTORM 解析，雖然每個 AZ 的 Cac 定位數不變（n = 12，圖 6c），但高 cAMP 使對照組 **Cac 面積顯著收縮**（*p* = 0.006，圖 6d）；同時 Unc13A 次叢集數與總定位數不變（圖 6j–k），但**平均次叢集面積顯著縮小**（*p* = 0.02，圖 6l），主因是含大型 Unc13A 次叢集（>10,000 nm²）的 AZ 比例大幅下降（*p* = 0.018，圖 6m，對照 dark n = 5、light n = 7）。上述奈米重排在 `rab3^rup` 中完全消失（dark n = 8、light n = 7，其基底 Cac 面積更大而 Unc13A 次叢集原本即極小）。

![Figure 5：STED 顯示 20 分鐘高 cAMP 後活性區 Brp 與 Cac 基本架構完整](../../assets/sachidanandan2026-fig5.jpg)

<small>圖片出處：Sachidanandan, Aravamudhan, Balles et al. *Nature Communications* 17: 12441 (2026)，Figure 5。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13870268/)。</small>

> **原圖說（Figure 5）：** Intact basic AZ architecture. a Example STED images of Brp (magenta) and Cac [green; staining against GFP-tag of endogenously expressed Cac37] at control AZs viewed en face ... following 20 min light exposure (blue, right) or left in the dark (grey, left). Quantification of control (cacGFP, pre>bPACwt) and rab3rup (rab3rup, cacGFP, pre>bPACwt) b AZ area, c mean spot size of Brp and d Cac (dark n = 6, light n = 7 NMJs), and e spot number per AZ for Brp and f Cac (control: dark n = 76, light n = 116 AZs, rab3rup: dark n = 98, light n = 121 AZs). Data are presented as mean ± SEM. Scale bar: 250 nm. P values: two-sided Mann–Whitney U test with a Bonferroni correction (factor 2). Source data are provided as a Source Data file.

**圖說中譯：** 活性區基本架構完好。（a）STED 雙色代表圖（Brp 洋紅、Cac 綠，比例尺 250 nm）。（b–f）AZ 面積、Brp 與 Cac 斑點大小（dark n = 6、light n = 7 NMJs）及每 AZ 斑點數（76–121 AZs），經 Bonferroni ×2 校正均 n.s.。

**解讀：** STED 陰性結果（圖 5）與 dSTORM 陽性重排（圖 6）並置說明了技術解析度差異：分子數不變下的密度提高，在 STED 下反而易呈斑點略膨大趨勢（未校正 *p* = 0.035），需靠單分子定位才能看出緻密化。

![Figure 6：dSTORM 揭露高 cAMP 引發 Rab3 依賴的 Cac 面積收縮與 Unc13A 大型次叢集減少](../../assets/sachidanandan2026-fig6.jpg)

<small>圖片出處：Sachidanandan, Aravamudhan, Balles et al. *Nature Communications* 17: 12441 (2026)，Figure 6。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13870268/)。</small>

> **原圖說（Figure 6）：** cAMP reorganizes Cac and Unc13 within the AZ. a dSTORM images of motoneuron boutons stained against GFP-tagged Cac with and without 20 min light stimulation ... b Enlarged single AZs ... c Quantification of average Cac localizations per AZ and d Cac area per AZ (n = 12 NMJs each). e Two-channel dSTORM of Brp (green) and the Unc13A isoform (magenta). ... f Unc13A localizations with subclusters (SCs) extracted by HDBSCAN ... g Averaged H function (grey, mean ± SD) from n = 503 Unc13A first-level clusters (maximum of the curve indicates a mean SC radius of 13 nm...) and histogram (black) of the radius of n = 5805 Unc13A SCs [median (25th–75th percentile): 12.3 (8.1–18.3) nm]. ... h, i Individual AZ examples ... j Quantification of average SC number per AZ, k Unc13A localization counts per AZ, l mean SC size per AZ, and m percentage of AZs with large Unc13 clusters (mean size >10,000 nm2; control: dark n = 5, light n = 7, rab3rup: dark n = 8, light n = 7 NMJs). ... Scale bars (a, e, f): 1 µm; b, h, i, m 100 nm. P values (c): two-sided t test; d two-sided Mann–Whitney U test; j–m two-sided Mann–Whitney U test with a Bonferroni correction (factor 2). Source data are provided as a Source Data file.

**圖說中譯：** cAMP 在活性區內重組 Cac 與 Unc13。（a–d）Cac 單分子 dSTORM 定位數（n.s.）與面積（*p* = 0.006，n = 12／組）。（e–m）Brp/Unc13A 雙色 dSTORM、HDBSCAN 次叢集（中位半徑 12.3 nm）與平均面積（*p* = 0.02）、大型次叢集比例（*p* = 0.018；對照 dark n = 5、light n = 7；`rab3^rup` dark n = 8、light n = 7）。

**解讀：** 留意圖 6l–m 的**基底天花板／地板效應**：`rab3^rup` 在黑暗狀態下 Unc13A 次叢集面積原本就極小（~0.9 × 10³ nm²，大型次叢集比例近 0%），幾乎已貼近下限，故照光無進一步下降（n.s.）不能排除「突變株基底已處於長期代償性遮蔽狀態」（作者於討論節亦自承此可能，並以圖 7 的 PKA 受質與 `rab3-GEF^EY14421` 作為反證）。另圖 6d 僅做 Mann-Whitney 未說明是否套用 Bonferroni ×2（Methods p. 14 說 Figs. 6c, d, j–m 均用 Bonferroni ×2，圖說僅寫 j–m 用 ×2，屬小幅不一致）。

#### 3.6 PKA 受質、GTP 結合態 Rab3（Rab3-GEF）與生理高頻自發釋放（HFMR）（圖 7）

PKA 抑制劑 H89 與三個 PKA 受質操弄（`syn^KO`、`rph^RNAi`、`rim^KO`）皆顯著壓低 `bPAC^wt` 誘發的早期迷你頻率飆升（圖 7a，n = 7–10）與 EPSC 抑制（補充圖 S11），且**三者均不改變 AZ 大小或數量**（圖 7b–d，對比 `rab3^rup` 之增大減少，*p* < 0.001–0.002），同時 `bPAC` 照光亦動態改變運動神經元末端內源 Rab3 定位（補充圖 S12），支持 cAMP 可塑性缺陷非單純源自 AZ 結構變異。進一步測 GTPase 循環調控因子：`rab3-GAP^c04953` 保留 FSK 增強，而無效等位 `rab3-GEF^SC225`（AZ 結構似 `rab3^rup`）與弱等位 `rab3-GEF^EY14421`（**AZ 大小與數量皆正常**，僅 Rab3 表現與 Brp 螢光強度略降，圖 7f–g、補充圖 S13）**雙雙喪失 FSK 增強**（*p* = 0.003 與 0.008，圖 7e），將 Rab3 的「GTP 依賴可塑性」與「發育期 AZ 結構組織」解離。最後，在生理性高頻刺激誘發迷你釋放（HFMR，4 × 100 Hz, 1 s，已知依賴 cAMP-PKA）中，`rab3^rup` 的迷你頻率倍率（*p* = 0.029）與振幅倍率（*p* = 0.002）均顯著低於野生型（`wt` n = 9、`rab3^rup` n = 10，圖 7h–j）。

![Figure 7：PKA 受質、Rab3-GEF 媒介 cAMP 塑性且與 AZ 結構解離，rab3^rup 亦損及生理 HFMR](../../assets/sachidanandan2026-fig7.jpg)

<small>圖片出處：Sachidanandan, Aravamudhan, Balles et al. *Nature Communications* 17: 12441 (2026)，Figure 7。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13870268/)。</small>

> **原圖說（Figure 7，節錄）：** PKA effectors mediate high miniature release. a Optogenetic cAMP production leads to a lower change in miniature frequency upon PKA inhibition by H89 or disrupted expression of the PKA targets RIM, Rph, and Syn (n = 7–10 NMJs, Supplementary Table 1). b Example confocal images and c quantification of Brp-positive AZ size and d number per NMJ (n = 8–10 NMJs, Supplementary Table 1). e EPSC amplitudes at rab3-GAPc04953, rab3-GEFEY14421, and rab3-GEFSC225 NMJs upon 100 µM FSK application. Data (n = 7, 8 NMJs) are normalized to the initial amplitude and plotted as mean ± SEM. f Quantification of average Brp puncta size and g number at rab3-GAPc04953, rab3-GEFEY14421, and rab3-GEFSC225 NMJs normalized to wt (n = 8 NMJs). h HFMR protocol and example miniature recordings in wt and rab3rup. i Change in miniature frequency and j amplitude following high-frequency stimulation (wt n = 9, rab3rup n = 10 NMJs). Data are presented as mean ± SEM. Scale bar 1 µm. ... Source data are provided as a Source Data file.

**圖說中譯：** PKA 效應子媒介高迷你釋放。（a）H89 與 `syn^KO`、`rph^RNAi`、`rim^KO` 降低 `bPAC^wt` 迷你頻率倍增（n = 7–10）。（b–d）三者之 AZ 大小與數量均與 `rab3^rup` 顯著不同（n = 8–10）。（e–g）`rab3-GAP` 與兩株 `rab3-GEF` 之 FSK 增強（n = 7–8）與 AZ 大小／數量（n = 8）。（h–j）HFMR 迷你頻率（*p* = 0.029）與振幅（*p* = 0.002）倍數變化（`wt` n = 9、`rab3^rup` n = 10）。

**解讀：** `rab3-GEF^EY14421`（圖 7e–g）是本篇關鍵的解離實驗——它保有正常的 AZ 大小與數量（僅 Brp 螢光強度與 Rab3 表現略降）卻仍失去 FSK cAMP 增強，大幅削弱了「`rab3^rup` 只是因為 AZ 結構異常才失去可塑性」的疑慮。另需留意兩項細節：(1) 圖 7a 中四組操弄並非在所有時間點皆顯著——1 min 時四組皆顯著，但 2 min 時 `rph^RNAi` 已為 `n.s.`，4.5 min 時 `syn^KO` 與 `rph^RNAi` 皆為 `n.s.`（僅 H89 `0.006` 與 `rim^KO` `0.005` 維持顯著）；(2) 圖 7e 僅測了 FSK 增強而非 `bPAC` 抑制，且全圖未在蕈狀體檢驗 `rab3-GEF` 或 `rim`/`syn`/`rph`。

### 四、討論

1. **「囊泡耗竭」作為 cAMP 誘發突觸前抑制的統一模型**：作者指出，中等 cAMP（FSK、`bPAC^low`）僅提高囊泡融合性而呈現突觸增強；高 cAMP（`bPAC^wt`）經 Rab3 與 PKA 受質引發過度自發釋放，耗竭慢回復高 `p_r` 囊泡池（N2），從而在 10–20 分鐘時間尺度上表現為持久的誘發性突觸抑制。這為 [[t-dopamine-to-plasticity]] 提供了一個純突觸前、不需另設「抑制性磷酸酶開關」的物理機制。**評價**：在幼蟲 NMJ 證據鏈完整度高，但能否直接搬運至成蟲 KC→MBON 突觸（其學習發生於 1 分鐘內、且為膽鹼性突觸，且囊泡池大小與 cAMP 局部濃度均未實測）仍高度待證。
2. **Unc13A 大型次叢集減少的雙重詮釋**：作者提出兩種與「撐環假說（buttressed-ring hypothesis）」相容的讀法——一是類似突觸前恆定增強（PHP）的活性區緻密化，二是高融合率下融合孔擴張使環狀 Unc13A 分子四散，導致代表低 `p_r` 位點的大型次叢集轉化為高 `p_r` 位點。
3. **自發池與誘發池交融假設**：作者坦承本模型要求自發釋放與誘發釋放至少部分共享同一囊泡池，但在其他生理情境下兩者常呈分離（Melom et al. 2013；Peled et al. 2014），亦未知強直型（tonic）與時相型（phasic）運動神經元是否表現不同。

### 五、問題與限制

1. **論文自陳的限制**：(a) 學習當下 KC 突觸前末端的真實 cAMP 絕對濃度、單一 KC 活性區 RRP 大小與再裝載動力學均未知，無法直接確認 KC 是否達到 NMJ `bPAC^wt` 的耗竭門檻；(b) 模型仰賴自發與誘發囊泡池部分交融；(c) 未區分 NMJ 強直型（1b）與時相型（1s）運動神經元差異；(d) 無法完全排除 `rab3^rup` 發育期 AZ 結構改變對 cAMP 表型的部分貢獻（雖以 `rab3-GEF^EY14421` 與 PKA 受質大幅弱化此疑慮）。
2. **本庫稽核——成蟲蕈狀體與幼蟲 NMJ 之間的跨突觸鴻溝**：全部學習與記憶痕跡在成蟲膽鹼性 KC→MBON（圖 1），而全部 cAMP 誘發抑制、迷你釋放飆升、雙囊泡池模型、dSTORM 與 Rab3-GEF 解離全在幼蟲麩胺酸能 NMJ（圖 2–7）。此外，在 `rab3^rup` 單獨於 KC 回補 `UAS-rab3`（`MB247-GAL4`）未能救回學習（S1d），全神經元 `elav-GAL4` 亦僅部分救回（S1e），顯示學習尚需 KC 以外的 Rab3 或更精確的表現劑量／時序。
3. **本庫稽核——活體鈣成像缺單親本對照、無成蟲期時間控制且與行為條件不同**：圖 1g–h 的 `GMR13F02 > UAS-rab3-RNAi` 缺乏 `UAS-rab3-RNAi/+` 單親本對照與 `Gal80^ts`（作者於討論節僅援引文獻 68 綜述主張延遲敲降亦損記憶，本篇自身並未做成蟲時間控制實驗），僅測單一 RNAi 品系，且訓後 20–30 分鐘才量測、氣味（MCH/OCT）與電壓（120 V）皆與行為實驗（EA/IAA、60 V、2 分鐘）不同，又捨棄首輪氣味刺激。
4. **本庫稽核——補充資料全缺（Figs. S1–S13、Table S1、Source Data）**：關鍵對照如 `MB247`/`elav` 救援（S1d–e）、假訓練成像（S2）、關燈後抑制持續 10 分鐘（S4）、PKA 受質 EPSC 抑制（S11）與內源 Rab3 動態重定位（S12）均無法目視查核。
5. **本庫稽核——單篇自身不一致與細部瑕疵（共 9 項）**：
   - (a) **模型參數 `p2` 與自由擬合清單矛盾**：正文 p. 4 稱需提高 `k1` 與 `p1 and p2`，但圖 4c 僅標 `Increased k1 and p1`，Methods p. 14 自由擬合結果未列 `p2` 變化，反列出 `N1`（798.3 → 164.5）、`N0`、`k0` 大幅下調；
   - (b) **Methods 統計節誤引圖號**：Methods p. 14 稱七參數比較見 `Fig. 4c`（實為 `Supplementary Fig. 8`，Fig. 4c 僅為示意圖）；
   - (c) **圖 1d 染色對照與 ROI 標記不對稱**：橫軸標 `wt`，Methods p. 12 實為 `w^1118` 並以 HRP 辨識 γ 葉，而非圖 1b 之單親本對照（CRISPR 組改用 `mCD8::GFP` 辨識 γ 葉）；
   - (d) **成蟲 RNAi 溫度不一致**：Methods p. 13 寫成蟲 CRISPR/RNAi 測前 2 天移至 `29 °C`，但同頁雙光子成像（使用 `UAS-rab3-RNAi`）寫測前 2–7 天移至 `30 °C`；
   - (e) **Bonferroni 校正說明不一致**：Methods p. 14 稱 Figs. 6c, d, j–m 均套用 Bonferroni ×2，圖 6 圖說僅註明 `j–m` 套用 ×2、`d` 寫單純 Mann–Whitney；
   - (f) 正文 p. 2 誤拼 `rabrup`（漏 `3`）；
   - (g) 圖 3c 與圖 4f 圖說兩度誤拼 `light-tiggered`（應為 `light-triggered`）；
   - (h) Methods p. 14 誤拼 `px,intial`（應為 `initial`）且將三個池 `N0, N1, N2` 的索引誤寫為 `x = 1–3`；
   - (i) 圖 4g 線性回歸僅 3 個均值點且未報告 *R²* 與 *p* 值。

### 六、未來

**論文自陳的方向**：在單一 KC 活性區原位測定 RRP 大小、囊泡再裝載動力學、局部 cAMP 奈米域濃度與 Rab3 精確定位，以驗證「自發釋放耗竭」是否直接驅動成蟲蕈狀體學習誘發突觸抑制。

**本庫關注的後續**：本篇直接為 [[t-dopamine-to-plasticity]] 補上「cAMP 升高 → Rab3/PKA 突觸前抑制」這塊長期缺口，並與 [[s-wu-2025-octopamine-brp-heterogeneity]]（γ 葉內源 Brp 活性區區室梯度）、[[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]]（選擇性突觸前囊泡池與逆行性遺忘）形成「突觸前活性區與囊泡池動態」三角對話。

**尚未被回答的**：(1) 在成蟲 KC 專一以 `Gal80^ts` 急性敲降 `rab3` 或表現 `rab3-GEF` 突變，是否同樣阻斷學習誘發的 MVP2 突觸抑制？(2) 在成蟲 KC 軸突表現 `bPAC` 或電擊配對時，是否真的觀察到自發乙醯膽鹼釋放飆升與 RRP 耗竭？(3) 20–30 分鐘的突觸抑制是否可進一步延伸至 24 小時長期記憶？

---

## 相關

- [[numbers]] — 登記 γ-KC CRISPR／`rab3^rup` 學習指數、MVP2 鈣抑制、FSK／bPAC 電生理、雙囊泡池擬合參數與 dSTORM 統計值
- 主題：[[t-dopamine-to-plasticity]]
- 概念：[[c-camp-signaling]]、[[c-kc-mbon-plasticity]]、[[c-performance-index]]
- 實體：[[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-mbon-gamma1pedc]]、[[e-gmr71g10-gal4]]、[[e-r13f02]]、[[e-mb247-gal4]]、[[e-epac-camp-sensor]]、[[e-gcamp]]
- 相關來源：[[s-tomchik-2009-camp-dynamics]]、[[s-hige-2015-heterosynaptic-plasticity]]、[[s-perisse-2016-feedforward-inhibition-toggle]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-wu-2025-octopamine-brp-heterogeneity]]、[[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]]
- 待開頁面：`e-rab3`（果蠅小 GTP 酶 Rab3，待第二篇實際操弄來源）、`e-bpac`、`e-unc13a`、`e-cacophony`

## 出處

Sachidanandan, D., Aravamudhan, A., Balles, I. S., Mrestani, A., Nerlich, J., Lamberty, M., Hasenauer, N., Ehmann, N., Pauls, D., Seubert, T., Fallaha, A., Maiellaro, I., Selcho, M., Heckmann, M., Owald, D., Hallermann, S., & Kittel, R. J. (2026). Memory formation requires Rab3-mediated presynaptic depression. *Nature Communications*, 17, 12441. https://doi.org/10.1038/s41467-026-79886-8

> 圖片版權：本頁七張圖均依 CC BY 4.0 開放取用授權重製自原文（© The Author(s) 2026），全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC13870268/ 免費閱讀。
