---
title: "Axonal RNA localization is essential for long-term memory"
citation: "Nat Commun 16, 2560 (2025). doi: 10.1038/s41467-025-57651-7 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC11910521/)"
created: 2026-12-26
updated: 2026-12-26
tags: [source, active, mb-memory-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2025-Axonal%20RNA%20localization%20is%20essential%20for%20long-term%20memory.pdf -->

# Axonal RNA localization is essential for long-term memory

**軸突 RNA 定位為長期記憶所必需**

| 欄位 | 內容 |
|---|---|
| 出處 | Nat Commun 16, 2560 (2025). doi: 10.1038/s41467-025-57651-7 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC11910521/) |
| 日期 | 刊期 2025 年（收稿 2024-02-11・接受 2025-02-25；本 PDF 未印線上發表日，PMC 紀錄 2025-03-15） |
| 通訊作者 | Florence Besse（Florence.Besse@univ-cotedazur.fr） |
| 作者 | 共 15 人：Bruna R. de Queiroz、Hiba Laghrissi（共同第二）、Seetha Rajeev（共同第二）、Lauren Blot（共同第二）、Fabienne De Graeve、Marine Dehecq、Martina Hallegger、Ugur Dag、Marion Dunoyer de Segonzac、Mirana Ramialison、Chantal Cazevieille、Krystyna Keleman、Jernej Ule、Arnaud Hubstenberger、Florence Besse |
| 機構 | Institut de Biologie Valrose（Université Côte d'Azur, CNRS, Inserm）；The Francis Crick Institute；UK Dementia Research Institute at King's College London；HHMI Janelia Research Campus；Murdoch Children's Research Institute / University of Melbourne；INM（Université de Montpellier） |
| 資料庫 | NCBI GEO：`PRJNA1064379`（synaptosome RNA-seq）、`PRJNA1063549`（Imp iCLIP）；程式碼：GitHub `HibaLaghrissi/Synaptosome-and-IMP_iCLIP-analysis` / Zenodo `10.5281/zenodo.14921462` |
| 補充資料 | Supplementary Figs. S1–S10、Supplementary Data 1–7、Source Data、Peer Review File（**本庫未下載**） |
| 編輯／審查 | 具名審查（部分）：Gary Bassell、**Stephan Sigrist** 及另一位匿名審查人（*Nature Communications* 公開同儕審查） |

> **本庫註記：** **本篇為 CC BY 4.0 開放取用**（© The Author(s) 2025，Creative Commons Attribution 4.0 International License），圖片與 PDF 可自由使用與散布，依本庫政策不將 PDF 納入 git，每張圖下方標明出處與授權。審查人之一 **Stephan Sigrist** 為本庫 [[s-toppe-2026-mb-autophagy-prescale]] 之通訊作者。

---

## 為什麼重要

長期記憶（long-term memory, LTM）的鞏固需要合成新蛋白質，但在形態極為細長的神經元裡，究竟是細胞體做好蛋白質再運到遠端突觸，還是把信使 RNA（mRNA）預先運送到突觸前軸突末梢、在現場「局部轉譯」？過去哺乳類與無脊椎動物研究大多在培養皿神經元或樹突端探索局部 RNA 定位（本庫既有 [[s-pai-2013-orb-mb-v3-ltm]] 與 [[s-wu-2017-sequential-mbon-protein-synthesis]] 則聚焦於蕈狀體輸出神經元 MBON 樹突端的 ORB 局部轉譯），但在完整活體動物的記憶迴路裡，**突觸前軸突 mRNA 運輸**究竟受什麼調控、對真實行為長期記憶是不是必需，一直缺乏直接的活體遺傳證據。

法國蔚藍海岸大學 Florence Besse 團隊結合突觸小體（synaptosome）RNA 定序、單分子螢光原位雜交（smFISH）、全轉錄體 RNA 結合蛋白定位（iCLIP 與 RIP-chip）與行為遺傳，系統性拆解了果蠅蕈狀體 γ 神經元（Kenyon 細胞的一型）軸突的 mRNA 運輸機制：(1) 從成蟲頭部純化出突觸小體並檢出 **879** 種顯著富集的 mRNA（圖 1），以全腦 smFISH 證實多種 mRNA 主動定位至 γ 葉軸突且與胞體豐度無關（圖 2）；(2) 整合 `Imp`（哺乳類 ZBP1/IGF2BP1 同源 RNA 結合蛋白）的 iCLIP（1,577 種 RNA）與 γ 葉 RIP-chip（242 種 RNA），找出 10 種 Imp 結合的軸突 mRNA（含 *arc1*、*eIF4A*、*profilin*、*actin5C*、*pabp*、*lk6* 等，圖 3），且其 3′UTR 足以驅動 `gfp` mRNA 進入 γ 軸突（圖 4）；(3) 揭露 6 種 Imp 標靶 mRNA 特別富集在最遠端的 **γ5 區室**，且以 `MB315C > Kir2.1` 沉默上游多巴胺神經元 `PAM-γ5` 會消除 *arc1* 在 γ5 的局部富集（`p < 0.0001`，圖 5）；(4) 利用只刪去 Imp 類普利昂結構域（`imp-ΔPLD`）的突變株——該突變幾乎不影響 Imp 結合 RNA（`R² > 0.95`），卻選擇性顯著減少 5 種標靶 mRNA（*arc1*、*eIF4A*、*cg15098*、*prof*、*act5C*，其中 *arc1* 近乎消失）運往 γ 軸突（圖 6）——在雄蠅求偶制約（[[c-courtship-conditioning]]）中顯示 **24 小時 LTM 顯著受損（`p = 0.0024`）而 30 分鐘 STM 完好（`p = 0.4713`）**，且於 γ 葉（`201Y-Gal4`）回補野生型 `Imp` 可拉回 LTM（圖 7）。

對本庫而言，本篇是庫內**首篇直接針對蕈狀體 KC 軸突端（突觸前）mRNA 運輸與區室化（γ5）建立活體行為因果鏈**的來源，與樹突端 MBON 局部轉譯（[[s-pai-2013-orb-mb-v3-ltm]]、[[s-wu-2017-sequential-mbon-protein-synthesis]]）形成突觸前／突觸後對照，也為 [[c-courtship-conditioning]] 與 [[c-mb-compartment]] 增添分子層次的區室標記機制。不過本庫稽核抓出一處極嚴重的圖面與統計矛盾：**圖 7C 在突變背景中只帶效應基因、未啟動表現的對照組 `imp-ΔPLD; UAS-gfp-imp/+` 上方畫了顯著星號 `*`，但圖說所列確切 P 值實為 `p = 0.1547`（不顯著）**；此外全篇從未直接量測軸突局部轉譯，且 `MB315C > Kir2.1` 缺乏成蟲期溫控與 `Gal4/+` 單親本對照。

---

## 論文摘要（原文與中譯）

> Localization of mRNAs to neuronal terminals, coupled to local translation, has emerged as a prevalent mechanism controlling the synaptic proteome. However, the physiological regulation and function of this process in the context of mature in vivo memory circuits has remained unclear. Here, we combined synaptosome RNA profiling with whole brain high-resolution imaging to uncover mRNAs with different localization patterns in the axons of *Drosophila* Mushroom Body memory neurons, some exhibiting regionalized, input-dependent, recruitment along axons. By integrating transcriptome-wide binding approaches and functional assays, we show that the conserved Imp RNA binding protein controls the transport of mRNAs to Mushroom Body axons and characterize a mutant in which this transport is selectively impaired. Using this unique mutant, we demonstrate that axonal mRNA localization is required for long-term, but not short-term, behavioral memory. This work uncovers circuit-dependent mRNA targeting in vivo and demonstrates the importance of local RNA regulation in memory consolidation.

**中譯**（本節為忠實翻譯，非自撰內容）：

將 mRNA 定位至神經元末梢並結合局部轉譯，已成為調控突觸蛋白質體的普遍機制。然而，此過程在成熟活體記憶迴路中的生理調控與功能仍不清楚。在此，我們結合突觸小體 RNA 分析與全腦高解析度影像，揭示在果蠅蕈狀體記憶神經元軸突中呈現不同定位模式的 mRNA，其中部分沿軸突表現出區域化、輸入依賴性的募集。透過整合全轉錄體結合分析與功能測驗，我們顯示演化保守的 Imp RNA 結合蛋白控制 mRNA 運輸至蕈狀體軸突，並鑑定出一個此運輸過程選擇性受損的突變株。利用這個獨特的突變株，我們證明軸突 mRNA 定位為長期（而非短期）行為記憶所必需。本研究揭示了活體內迴路依賴的 mRNA 標的定位，並證明局部 RNA 調控在記憶鞏固中的重要性。

---

## 科普文

想像一間位在郊區的麵包連鎖總店，每天要供應數十個離總店很遠的偏鄉分店。如果每天都要在總店烤好麵包再長途運過去，不但耗時，遇上某間分店突然客人暴增也來不及補貨；比較聰明的做法，是先把「食譜（信使 RNA，mRNA）」和「烤箱（核糖體）」送到各分店待命，等哪間分店接到訂單，就在現場立刻現烤新麵包（局部蛋白質合成）。神經元也面對一模一樣的物流難題——它的輸出端「軸突（axon）」可能長達數百微米，而鞏固長期記憶偏偏需要突觸現場合成新蛋白質。**過去科學家多半只能在培養皿裡看神經元怎麼運送 mRNA，這篇 2025 年的研究則直接在活體果蠅的記憶中樞「蕈狀體（mushroom body）」裡，追蹤 mRNA 怎麼被打包送進軸突最遠端、又怎麼決定果蠅能不能記住隔天的長期記憶。**

作者首先從成蟲果蠅頭部純化出裝滿突觸末梢的「突觸小體（synaptosome）」，透過 RNA 定序找出 **879** 種在突觸顯著富集的 mRNA，富含粒線體與核糖體蛋白基因。接著，他們用能在完整果蠅大腦裡點亮單一顆 RNA 分子的高解析度成像技術（smFISH），檢查負責記憶的蕈狀體 γ 神經元軸突，發現不同 mRNA 送進軸突的量差異極大，而且與細胞本體裡的總量無關（有些在細胞本體很多卻一顆也不進軸突），證明這不是被動擴散，而是有專人挑貨的「主動配送」。

誰是負責打包配送的物流人員？作者鎖定了一種演化上高度保守的 RNA 結合蛋白 **Imp**（人類的同源蛋白叫 ZBP1/IGF2BP1）。他們結合兩種全轉錄體抓取技術（iCLIP 與 RIP），找出直接被 Imp 抓在手上的 10 種軸突 mRNA（包括細胞骨架與可塑性基因 *arc1*、*profilin*、*actin5C* 與轉譯調控因子 *eIF4A*、*pabp* 等），並確認 Imp 幾乎都緊抓在這些 mRNA 尾巴的「3′ 非轉譯區（3′UTR）」上——只要把這段尾巴接到不相干的綠色螢光基因後面，就能當成「郵遞區號」把基因送進 γ 葉軸突。更驚奇的是，其中 6 種 Imp 標靶 mRNA 並不是均勻散在軸突上，而是特別集中在最遠端的 **γ5 區室**；一旦用會讓神經元無法放電的鉀離子通道 `Kir2.1` 把專門輸入訊號到 γ5 的多巴胺神經元（`PAM-γ5`）靜音，*arc1* mRNA 在 γ5 的局部聚集就徹底消失（`p < 0.0001`），顯示神經迴路的活性會直接指揮 mRNA 停靠在特定突觸區室。

最後也是最關鍵的一步：拿掉這個物流系統，長期記憶真的會壞嗎？過去若直接把 Imp 整個基因刪掉，果蠅發育就會出大事，沒辦法單獨測試「運輸」的功能。作者巧妙運用了一種只切掉 Imp 尾巴上「類普利昂結構域（PLD）」的精準突變株（`imp-ΔPLD`）——這個突變株的 Imp 抓 RNA 的本事與正常版相似度極高（決定係數 R² > 0.95，滿分為 1）、突觸密度也正常，卻顯著削弱了把 *arc1*、*eIF4A* 等 5 種 mRNA 送往 γ 軸突的能力（其中 *arc1* 幾乎消失）。作者把這批突變雄蠅送去考「求偶制約」記憶（被已交配雌蠅拒絕後學會壓抑求偶）：結果牠們訓練後 30 分鐘的**短期記憶完好無缺**（`p = 0.4713`），但隔天（24 小時）的**長期記憶大幅崩盤**（`p = 0.0024`）；只要在蕈狀體 γ 神經元裡補回正常 Imp，長期記憶分數就能拉回接近正常（補充實驗也顯示只在成蟲期降解 Imp 同樣專一損壞長期記憶）。**這替「突觸前軸突 mRNA 運送為活體長期記憶所必需」提供了罕見的直接遺傳證據。**

**然而，這篇高影響力論文仍有三個不容忽視的漏洞。** 第一，在最關鍵的救援實驗圖 7C 中，圖上在「只帶有備用正常基因、但沒有啟動開關的突變對照組（`UAS-gfp-imp/+`）」上方畫了代表統計顯著的星號 `*`，但翻到下方圖說看確切 P 值，那一組其實是 **`p = 0.1547`（根本不顯著）**！這代表救援組只在統計上顯著贏過兩組對照中的一組。第二，全篇雖然一路談「軸突 RNA 定位與局部轉譯」，但實際上從頭到尾只量了 RNA 分子的位置，**從未直接量測任何一種蛋白質在 γ 軸突裡的新合成速率**。第三，沉默 `PAM-γ5` 多巴胺神經元的實驗（圖 5D）沒有加只在成蟲期才打開的溫控開關，也缺少「只帶啟動開關、未裝上靜音通道」的單邊對照組，無法完全排除發育期改變的影響。**讀這篇研究時最該記住的是：它漂亮地證明了 Imp 依賴的軸突 mRNA 運送與迴路依賴的 γ5 區室聚集在活體長期記憶中扮演關鍵角色，但救援統計標記瑕疵與尚未實測局部轉譯仍是後續待補的關鍵一環。**

---

## 專業文

### 一、概述

- **主要問題：** 在成熟活體果蠅記憶迴路（蕈狀體 γ 神經元）中，哪些 mRNA 主動定位於突觸前軸突末梢？這些 mRNA 是否沿軸突區室（γ1–γ5）呈現迴路活性依賴的局部募集？RNA 結合蛋白 `Imp` 媒介的軸突 mRNA 運輸是否專一為長期記憶（LTM）而非短期記憶（STM）所必需？
- **重要性：** 首次在完整活體果蠅記憶迴路中以 `imp-ΔPLD` 運輸專一突變株分離「RNA 結合」與「軸突運輸」，建立突觸前軸突 mRNA 定位與求偶 24 h LTM 之因果連結，並展示多巴胺輸入（`PAM-γ5`）控制局部區室（γ5）mRNA 富集。
- **發表當時的領域現狀（2025 年）：** 哺乳類神經突起轉錄體已廣有研究（Cajigas et al. 2012；Hafner et al. 2019；von Kugelgen & Chekulaeva 2020），果蠅端則有 Mitchell et al. (2021) 報告 MBON 樹突 mRNA 定位，以及 [[s-pai-2013-orb-mb-v3-ltm]]、[[s-wu-2017-sequential-mbon-protein-synthesis]] 確立 MBON 局部 ORB 轉譯與 LTM；Besse 團隊前作（Medioni et al. 2014；Vijayakumar et al. 2019）已發現 Imp 選擇性分布於 MB γ 軸突且其 PLD 結構域驅動 RNP 顆粒運輸，但 Imp 軸突標靶全貌與其對活體行為記憶的功能仍未知。

### 二、方法

```mermaid
flowchart TD
    A["成蟲頭突觸小體分離（400 mg, n=3）<br/>0.8/1.2 M 不連續蔗糖梯度 54,000 g 1.5 h<br/>WB（Brp/Syt-1/CSP vs Lamin/Elav）＋ EM ＋ RNA-seq"] --> D["三路交集鎖定 10 種 Imp 標靶<br/>（Fig. 3A）"]
    B["全腦頭部 Imp iCLIP（n=2）<br/>G080-GFP-Imp vs GFP-Imp-ΔPLD<br/>UV 4×150 mJ/cm² → iCount / PEKA"] --> D
    C["MB γ 葉 RIP-chip（n=2）<br/>201Y > Flag-Imp vs 201Y/+<br/>Affymetrix Drosophila 2.0 晶片"] --> D
    D --> E["全腦 smFISH / smiFISH（5–7 d 齡）<br/>Airyscan 63× NA1.4（0.07 µm xy, 0.25 µm z）<br/>Imaris 量化 γ2–5 軸突點數與 γ5/γ2–4 密度比"]
    E --> F["PAM-γ5 沉默（MB315C > Kir2.1）<br/>＋ imp-ΔPLD 運輸分析（Figs. 5–6）"]
    F --> G["雄蠅求偶制約（5 d 齡，23–25 °C）<br/>3×2 h 間隔訓練（休 30 min）<br/>STM 30 min / LTM 24 h；25 mm 小室 12.5 min<br/>SI = 1 − CI_trained / CI_naive"]
```

- **突觸小體純化與 RNA-seq：** 取 400 mg 冷凍 `GFP-Imp#G080` 成蟲頭均質，兩次 1,000 × *g* 去核（P1）、16,000 × *g* 收 P2，經 0.8 M / 1.2 M 不連續蔗糖梯度 54,000 × *g* 離心 1.5 h 取介面（n = 3 生物重複）。rRNA 去除後 2×50 bp 配對定序，STAR 對齊 dm6（BDGP6.32.107），DESeq2 配對輸入與突觸小體（富集門檻 `log2FC ≥ 0.85`, `Padj < 0.05`）。
- **Imp iCLIP 與 MB γ RIP-chip：** iCLIP 自 `GFP-Imp#G080` 與 `GFP-Imp-ΔPLD` 冷凍成蟲頭粉末進行 4×150 mJ/cm² 254 nm UV 交聯（n = 2），iCount 標峰（門檻 ≥1 峰且 ≥5 條唯一 cDNA），PEKA 找 6-mer 模體。RIP-chip 自 `201Y-Gal4/+; UAS-Flag-Imp/+` 對 `201Y-Gal4/+`（3–5 d 齡，n = 2）以抗 Flag M2 沉澱並上 Affymetrix 晶片（`log2FC > 1`）。
- **smFISH 與 3′UTR 報告品系：** 5–7 日齡腦（Figs. 3, 5, 6 僅雄蠅）行 Stellaris smFISH 或 smiFISH，Airyscan 63× NA 1.4 拍 25 層 z-stack（~6 µm），Imaris 量化 γ2–5 軸突遠端 2/3 點數，並將 γ5 體積密度除以 γ2–4 體積密度（排除總點數 <10 之樣本）。PAM-γ5 沉默用 `MB315C-Gal4`（BDSC #68316）驅動 `UAS-Kir2.1-GFP`（BDSC #6596），搭配 `MB247-dsRed`。
- **求偶制約行為：** 回交 Canton-S 5 代之 `imp-ΔPLD` 雄蠅（羽化 0–4 h 單獨隔離 5 天，23–25 °C、60–80% RH），連續與 3 隻不同已交配雌蠅各訓練 **2 h**、間隔 30 min；訓練後 **30 min** 測 STM、**24 h** 測 LTM（25 mm 圓室錄影 12.5 min，Fiji 自動計算 t = 2.5 min 起之 CI），抑制指數 `SI = 1 − (CI_trained / CI_naive)`（見 [[c-courtship-conditioning]]）。補充實驗 `deGradFP`（成蟲 30 °C 降解 GFP-Imp）改用單輪訓練（STM 訓練 1 h、LTM 訓練 6 h，10 mm 小室）。

### 三、結果

#### 3.1 成蟲突觸小體富集 879 種跨物種保守 mRNA（圖 1）

![Figure 1：成蟲果蠅頭部突觸小體富集數百種 mRNA](../../assets/dequeiroz2025-fig1.jpg)

<small>圖片出處：de Queiroz, Laghrissi, Rajeev et al. *Nat Commun* 16:2560 (2025)，Figure 1。CC BY 4.0（© 2025 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11910521/)。</small>

> **原圖說（Figure 1，節錄）：** Hundreds of mRNAs are enriched in synaptosome fractions recovered from adult *Drosophila* heads. (A) Fractionation protocol. (B) Western blots (Brp, Syt-1, CSP enriched; nuclear Lamin, Elav depleted; n = 2). (C) EM showing synaptic vesicles (SV), mitochondria (M), T-bars (n = 1). (D) MA-plot (879 synaptically enriched RNAs, `log2FC ≥ 0.85, Padj < 0.05`). (E) Main GO component categories (Sm-like proteins `1.3E-3`, ribosome subunit `6.9E-6`, mitochondrial part `2.4E-9`, extracellular part `6.9E-7`).

**圖說中譯：** 果蠅成蟲頭部突觸小體富集數百種 mRNA。(A) 分離流程。(B) 西方墨點確認突觸前蛋白（Brp、Syt-1、CSP）富集、核蛋白（Lamin、Elav）去除（n = 2）。(C) 電顯可見突觸囊泡、粒線體與 T-bar（n = 1）。(D) MA 圖顯示 879 種突觸富集 mRNA。(E) 富集 GO 細胞組分類別。

**解讀：** 突觸小體純化品質經 WB 與電顯確認，惟取自「整顆成蟲頭部」（非蕈狀體專一），涵蓋視覺系統與全腦各類突觸；GO 中突觸蛋白整體並未顯著富集（正文 p. 2 自承），但個別突觸可塑性基因（如 *arc1*、*lk6*、*rph*、*csas*、*act42A*）確在清單內。

#### 3.2 全腦 smFISH 證實 mRNA 主動定位至蕈狀體 γ 軸突（圖 2）

![Figure 2：特定 mRNA 定位於蕈狀體 γ 軸突](../../assets/dequeiroz2025-fig2.jpg)

<small>圖片出處：de Queiroz, Laghrissi, Rajeev et al. *Nat Commun* 16:2560 (2025)，Figure 2。CC BY 4.0（© 2025 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11910521/)。</small>

> **原圖說（Figure 2，節錄）：** mRNAs localize to Mushroom Body γ axons. Confocal smFISH images (magenta) of `rpl15` (A), `lk6-gfp` (B), `rols-gfp` (C), `gfp` negative control (D), and `His3.3B` (E) in `201Y-Gal4` labeled MB γ axons (green); scale bar 10 µm. (F) Plot of smFISH spot counts in MB γ cell bodies (x) vs axons (y), mean ± SEM, 2–3 biological replicates.

**圖說中譯：** mRNA 定位於蕈狀體 γ 軸突。(A–E) 全腦 smFISH 共軛焦影像（品紅）與 `201Y-Gal4` 標記之 γ 軸突（綠）。(F) 胞體 vs 軸突 smFISH 點數散布圖（mean ± SEM，2–3 重複）。

**解讀：** 圖 2F 清楚拆開被動擴散假說：*His3.3B*、*Serca*、*camk2* 在胞體達 100–150 點卻在 γ 軸突幾乎為 0，而 *rpl23*、*rpl15* 在軸突達 ~130–200 點，*lk6* 軸突量約為 *csas* 的 4–5 倍。唯部分基因（*lk6*、*rols*、*csas*）係測 GFP protein-trap 融合轉錄本而非純內源無標籤 mRNA。

#### 3.3 整合 iCLIP、RIP 與突觸小體定序鎖定 10 種 Imp 軸突標靶（圖 3）

![Figure 3：鑑定定位於蕈狀體 γ 軸突之 Imp 結合 mRNA 標靶](../../assets/dequeiroz2025-fig3.jpg)

<small>圖片出處：de Queiroz, Laghrissi, Rajeev et al. *Nat Commun* 16:2560 (2025)，Figure 3。CC BY 4.0（© 2025 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11910521/)。</small>

> **原圖說（Figure 3，節錄）：** Identification of Imp mRNA targets localizing to MB γ axons. (A) Venn overlap of Imp iCLIP (bulk, 1,577 RNAs), Imp RIP (MB γ, 242 RNAs, `log2FC > 1`), and synaptosome RNA-seq (`log2FC > 0`). (B) Axonal smFISH spots for 9 candidates (n = 18–24 brains, 3–4 replicates; 4 outliers omitted from plot but kept in mean). (C, D) `eIF4A` (`201Y`) and `profilin` (`VT44966`) smFISH; scale bar 10 µm.

**圖說中譯：** 鑑定定位於 γ 軸突的 Imp mRNA 標靶。(A) iCLIP、MB γ RIP 與突觸小體交集文氏圖（交集 24 個基因，含 *bnb*、*cg15098*、*crc*、*lk6*、*pabp*、*prof* 等）。(B) 9 種候選 mRNA 於 γ 軸突之 smFISH 點數（n = 18–24 腦，另 `lk6` 已測於圖 2）。(C–D) *eIF4A* 與 *profilin* 軸突影像。

**解讀：** 注意圖 3A 突觸小體圈放寬為 `log2FC > 0`（不同於圖 1 的 `≥ 0.85`），使三路核心交集為 24 個基因（圖 3A 另納入 **`iCLIP ∩ synaptosome`（紫色 264）** 的 *act5C*、*eIF4A*、*eIF4E-1* 及 `RIP ∩ synaptosome`（23）的 *arc1*）；圖 3B 省略了 4 個極端高值點（*arc1* 2 個、*eIF4A* 2 個），雖註明納入平均計算，但圖面視覺略壓低分布尾端。

#### 3.4 Imp 專一結合 3′UTR 且 3′UTR 足以驅動 mRNA 進入 γ 軸突（圖 4）

![Figure 4：Imp 標靶之 3'UTR 媒介結合並驅動軸突定位](../../assets/dequeiroz2025-fig4.jpg)

<small>圖片出處：de Queiroz, Laghrissi, Rajeev et al. *Nat Commun* 16:2560 (2025)，Figure 4。CC BY 4.0（© 2025 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11910521/)。</small>

> **原圖說（Figure 4，節錄）：** The 3′UTR of Imp mRNA targets mediate binding and promote axonal localization. (A) Imp iCLIP and RNA-seq tracks along *profilin*. (B) Metatranscript density showing strong 3′UTR enrichment. (C) Axonal `gfp` smFISH spots for `gfp-3′UTR` reporters driven by `201Y-Gal4` vs `SV40 3′UTR` control (Kruskal–Wallis + Dunn's: `lk6` `p = 0.0097` n=11, `pabp` `p < 0.0001` n=14, `prof` `p = 0.0377` n=14, `act5C` `p = 0.0113` n=12, `SV40` n=8). (D) `gfp-pabp 3′UTR` smFISH & GFP protein.

**圖說中譯：** Imp 標靶 mRNA 的 3′UTR 媒介結合並促進軸突定位。(A–B) Imp iCLIP 高度集中於 3′UTR。(C) 四種 3′UTR 接於 `gfp` 後均顯著提高 γ 軸突 `gfp` mRNA 點數（相對於 `SV40 3′UTR` 對照，n = 8–14）。(D) `gfp-pabp 3′UTR` 之 RNA 與蛋白分布。

**解讀：** 證實四條 3′UTR 具備「充分性」（足以送 `gfp` mRNA 進軸突），惟補充圖 S5B 亦指出其遠端 γ5 富集幅度弱於內源 mRNA，提示 5′UTR 或剪接加工亦有貢獻。

#### 3.5 Imp 標靶 mRNA 富集於遠端 γ5 區室，且依賴 `PAM-γ5` 多巴胺神經元活性（圖 5）

![Figure 5：Imp 標靶 mRNA 在 γ5 軸突區室呈現迴路活性依賴之局部富集](../../assets/dequeiroz2025-fig5.jpg)

<small>圖片出處：de Queiroz, Laghrissi, Rajeev et al. *Nat Commun* 16:2560 (2025)，Figure 5。CC BY 4.0（© 2025 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11910521/)。</small>

> **原圖說（Figure 5，節錄）：** Imp mRNA targets exhibit compartment-specific localization in MB γ axons. (A) Schematic of γ1–γ5 compartments, PAM-γ5 DANs, MBON-γ5β′2a. (B) `arc1` smFISH enriched in γ5. (C) γ5:γ2–4 density ratio vs `rpl24-like` (Kruskal–Wallis + Dunn's: `act5C` `0.0001`, `arc1` `<0.0001`, `pabp-gfp` `<0.0001`, `eIF4A` `<0.0001`, `prof` `0.0163`, `cg15018` [筆誤，實為 `cg15098`] `0.0454`; others `ns`, n = 9–24). (D) Silencing PAM-γ5 (`MB315C > Kir2.1`, n=15) vs `UAS-Kir2.1-GFP/+; MB247-dsRed/+` (ctrl, n=16) abolishes `arc1` γ5 enrichment (`p < 0.0001`, two-tailed Mann–Whitney).

**圖說中譯：** Imp 標靶 mRNA 於蕈狀體 γ 軸突呈現區室專一分布。(A) γ1–γ5 區室與 `PAM-γ5`／`MBON-γ5β′2a` 示意圖。(B) *arc1* 於 γ5 顯著富集。(C) 6 種 Imp 標靶（*act5C*、*arc1*、*pabp*、*eIF4A*、*prof*、*cg15098*）之 γ5/γ2–4 密度比顯著高於非標靶 *rpl24-like*（其餘 4 種與 *rpl23* 不顯著）。(D) 以 `MB315C > Kir2.1` 沉默 `PAM-γ5` 消除 *arc1* 於 γ5 之相對富集（正規化均值由 100 降至約 **60**，`p < 0.0001`；軸突總點數未變，Fig. S5C）。

**解讀：**
1. **極具創見的區室化發現，但圖 5D 有兩項設計限制：** `MB315C > Kir2.1` 全程表現（無 `Gal80^ts` 排除發育影響），且缺少 `MB315C-Gal4/+` 單親本對照；此外僅測了未受訓果蠅的基礎 *arc1* 分布，並未測「求偶訓練後」或「人為活化 PAM-γ5 後」mRNA 是否動態增加。圖 5C 亦省略 4 個離群點（*arc1* 1 個、*act5C* 3 個，仍納入平均計算）。
2. **圖面與圖說四處筆誤：** `cg15098` 在圖 5C 橫軸與圖說均誤印為 `cg15018`；圖說誤印 `*, P < 0.5`（應為 `0.05`）；圖 5D 圖面橫軸與圖說均誤印 `MB315>Kir2.1`（漏 `C`）且圖說誤印 `MB315C-Gal5`。

#### 3.6 `imp-ΔPLD` 保留 RNA 結合力但選擇性破壞 5 種標靶的軸突定位（圖 6）

![Figure 6：imp-ΔPLD 突變不影響 RNA 結合但選擇性破壞部分標靶之 γ 軸突定位](../../assets/dequeiroz2025-fig6.jpg)

<small>圖片出處：de Queiroz, Laghrissi, Rajeev et al. *Nat Commun* 16:2560 (2025)，Figure 6。CC BY 4.0（© 2025 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11910521/)。</small>

> **原圖說（Figure 6，節錄）：** mRNA localization to MB γ axons, but not RNA binding, is altered in `imp-ΔPLD` mutants. (A) 3′UTR iCLIP counts correlation (`R² > 0.95`). (B) `profilin` iCLIP & input RNA-seq tracks. (C, D) `arc1` smFISH in control vs `imp-ΔPLD`. (E) Normalized axonal smFISH spots (two-tailed Mann–Whitney): significant decrease in `arc1` (`<0.0001`), `eIF4A` (`0.0058`), `cg15098` (`0.0008`), `prof` (`<0.0001`), `act5C` (`0.0035`); `ns` for `lk6` (`0.0719`), `crc` (`0.0902`), `bnb` (`0.9330`), `eIF4-E1` (`0.4527`), `pabp` (`0.1925`); n = 17–25 brains/group.

**圖說中譯：** `imp-ΔPLD` 突變株之 γ 軸突 mRNA 定位受損但 RNA 結合未變。(A–B) WT 與 Imp-ΔPLD 的 3′UTR 結合高度相關（`R² > 0.95`）。(C–D) *arc1* 於 `imp-ΔPLD` 軸突幾乎消失。(E) 10 種 Imp 標靶中，5 種顯著下降（*arc1*、*eIF4A*、*cg15098*、*prof*、*act5C*），另 5 種（*lk6*、*crc*、*bnb*、*eIF4-E1*、*pabp*）不顯著（n = 17–25 腦／組）。

**解讀：** `imp-ΔPLD` 只顯著減損一半（5/10）Imp 標靶的軸突定位（其中 *arc1* 近乎歸零，其餘 4 種仍保留約對照組 40%–70%），且不影響非標靶 *rpl23*/*rpl24-like* 與總 RNA 量（Fig. S8），展現出高度選擇性的運輸缺陷（圖 6E 亦省略 2 個離群點：*arc1* 與 *pabp* 各 1 個，仍納入統計）；這也暗示其餘 5 種 mRNA 可能另有互補 RBP 負責運輸。

#### 3.7 `imp-ΔPLD` 雄蠅喪失 24 小時求偶 LTM 而保留 30 分鐘 STM（圖 7）

![Figure 7：imp-ΔPLD 雄蠅呈現長期求偶抑制記憶缺陷而短期記憶正常](../../assets/dequeiroz2025-fig7.jpg)

<small>圖片出處：de Queiroz, Laghrissi, Rajeev et al. *Nat Commun* 16:2560 (2025)，Figure 7。CC BY 4.0（© 2025 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11910521/)。</small>

> **原圖說（Figure 7，節錄）：** `imp-ΔPLD` males exhibit defective long-term courtship suppression. (A) LTM (`p = 0.0024`, CS n=32 vs `imp-ΔPLD` n=36, two-tailed unpaired t-test). (B) STM (`p = 0.4713`, CS n=22 vs `imp-ΔPLD` n=24). (C) LTM rescue in MB γ (`201Y-Gal4`): CS n=132 (`p = 0.7706` vs rescue), `imp-ΔPLD; 201Y-Gal4/+` n=52 (`p = 0.0389`), `imp-ΔPLD; UAS-gfp-imp/+` n=108 (`p = 0.1547`), rescue `imp-ΔPLD; 201Y-Gal4/UAS-gfp-imp` n=67; one-way ANOVA + Dunnett's vs rescue (`*P < 0.05`).

**圖說中譯：** `imp-ΔPLD` 雄蠅呈現長期求偶抑制缺陷。(A) 24 h LTM 顯著下降（CS 約 **0.18** vs `imp-ΔPLD` 約 **0.00**，`**p = 0.0024`，n = 32、36）。(B) 30 min STM 無顯著差異（約 0.42 vs 約 0.38，`ns, p = 0.4713`，n = 22、24）。(C) 以 `201Y-Gal4` 在 γ 葉回補 `UAS-gfp-imp`（約 **0.17**，n = 67）：與 CS（約 **0.14**，n = 132）無顯著差異（`p = 0.7706`），顯著高於 `imp-ΔPLD; 201Y-Gal4/+`（約 **0.04**，n = 52，`p = 0.0389`），但相對於 `imp-ΔPLD; UAS-gfp-imp/+`（約 **0.08**，n = 108）實為 **`p = 0.1547`**。

**解讀：**
1. **⚠️ 重大單篇不一致（圖面星號 `*` 與圖說 P 值 `0.1547` 直接打架）：** 圖 7C 在 `imp-ΔPLD; UAS-gfp-imp/+` 上方清楚畫了一顆顯著星號 `*`（代表 `p < 0.05`），但同一頁圖說白紙黑字寫該組確切 P 值為 **`0.1547`**（遠未達 0.05 顯著門檻）！亦即 `201Y` 救援組僅在統計上顯著高於 `201Y-Gal4/+` 一組對照，並未顯著勝過 `UAS-gfp-imp/+` 效應子對照（`UAS-gfp-imp` 可能本身具微弱洩漏表現，且 CS LTM 基礎均值僅約 0.14–0.18、離散度大，壓縮動態範圍）。
2. **縱軸單位標示錯誤與統計假設未報：** 圖 7A–C 縱軸標為 `Suppression index (%)`，但刻度為小數 `−0.4` 至 `0.8`（非百分比 −40 至 80）；且圖 4–6 全面採無母數檢定，圖 7 偏態明顯之行為抑制指數卻改用參數檢定（t 檢定／ANOVA）而未報告常態性檢定。
3. **救援未限成蟲期且補充圖未取得：** 圖 7C 之 `201Y-Gal4` 救援全程表現（無 `Gal80^ts`，且 `201Y` 亦標記部分 α/β core 與非蕈狀體神經元）；成蟲期專一驗證仰賴正文（p. 9）所引之 `deGradFP` 失功能實驗 Fig. S9C–D（方法節 p. 14 卻誤寫成 `Fig. S7`），本庫未取得補充圖，無法核對其樣本數與統計值（`？待查`）。

### 四、討論

- **突觸前軸突 mRNA 定位 vs 突觸後 MBON 樹突局部轉譯：** 本篇把果蠅長期記憶的局部 RNA 調控拼圖補上突觸前（KC γ 軸突、特別是 γ5 區室）的一塊，與 [[s-pai-2013-orb-mb-v3-ltm]] 及 [[s-wu-2017-sequential-mbon-protein-synthesis]]（MBON 樹突端 ORB 局部轉譯）形成互補；作者引用 [[s-aso-2014-mb-architecture]] 與 Keleman 團隊（Dag 2019、Lei 2022，Keleman 與 Dag 亦為本篇共同作者）之睡眠期 `PAM-γ5 ↔ MBON-γ5β′2a` 迴路再活化模型，合理推測 γ5 局部 RNA 庫為睡眠依賴型長期記憶鞏固提供現場轉譯儲備。
- **尚未直接證明「現場局部轉譯」：** 作者在標題與結論嚴謹地寫成「axonal RNA localization」，但討論多次延伸至局部轉譯與突觸標籤；由於全篇未做任何軸突局部蛋白質合成量測（如 FUNCAT／puromycin-PLA）或單一標靶（如 *arc1* 3′UTR）的行為救援，哪一個（或哪幾個）Imp 標靶 mRNA 的局部轉譯真正驅動 LTM 仍待證實。

### 五、問題與限制

1. **未直接量測軸突局部轉譯，也未驗證哪個特定 mRNA 為 LTM 必需：** `imp-ΔPLD` 同時降低 5 種 mRNA 的軸突定位，未透過只破壞單一 mRNA（例如 *arc1*）之 3′UTR 來區分單一基因貢獻。
2. **只測求偶制約、未測嗅覺 T 迷宮 LTM，且未測訓練後 mRNA 的動態變化：** 所有 smFISH 均在未受訓靜止果蠅進行，未比較求偶訓練前後 γ5 區室 mRNA 富集是否上升。
3. **本庫稽核之單篇自身不一致與方法缺漏（共 12 項）：**
   - **⚠️ 圖 7C 顯著星號與圖說確切 P 值直接矛盾：** 圖面於 `imp-ΔPLD; UAS-gfp-imp/+` 上方標 `*`，圖說確切 P 值卻為 **`0.1547`（不顯著）**；且 CS LTM 基礎均值偏低（約 0.14–0.18）、離散度大。
   - **⚠️ 圖 7A–C 縱軸單位錯誤：** 標示 `Suppression index (%)` 卻繪製小數 `−0.4` 至 `0.8`；且圖 7 改用參數檢定未報常態檢定。
   - **⚠️ 方法節性別敘述與圖 7 矛盾：** Methods（p. 11）稱 Fig. 7 使用「males and females」，實則求偶制約僅測雄蠅。
   - **⚠️ 補充圖編號前後矛盾：** Results（p. 9）稱 `deGradFP` 成蟲期降解實驗在 `Fig. S9C, D`，Methods（p. 14）卻寫 `Fig. S7`。
   - **解剖日齡前後不一：** Methods p. 11 寫 4–8 日齡，p. 12 smFISH 寫 5–7 日齡。
   - **γ5 密度比方向寫反：** Methods p. 13 寫 `proximal:distal ratio`，圖 5C–D 實際繪製 `distal (γ5): proximal ratio`。
   - **圖 4C 圖說漏定義 `**`：** 圖面標 `**`（`p = 0.0097`），圖說只列 `*` 與 `***`。
   - **圖 5 四處筆誤：** `cg15098` 在圖 5C 橫軸與圖說均誤印為 `cg15018`；圖 5C 圖說誤印 `*, P < 0.5`；圖 5D 圖面橫軸與圖說均誤印 `MB315>Kir2.1` 且圖說誤印 `MB315C-Gal5`。
   - **圖 3B、5C、6E 皆省略部分離群點未繪於圖面**（分別省略 4、4、2 點，雖仍納入統計）。
   - **圖 5D `MB315C > Kir2.1` 與圖 7C `201Y > gfp-imp` 均缺乏 `Gal80^ts` 成蟲期溫控**（圖 5D 亦缺 `MB315C-Gal4/+` 單親本對照；`201Y` 非嚴格純 γ 葉專一）。
   - **Data availability 資料庫名稱微誤：** 將 `PRJNA1064379`、`PRJNA1063549` 稱為 NCBI GEO（實為 BioProject／SRA 代碼）。
   - **行為測試未公布各基因型 `CI_naive` 原始求偶指數**，且補充圖（Figs. S1–S10）未附於本機 PDF（`？待查`）。

### 六、未來

- **論文自陳方向：** 釐清突觸活化如何透過細胞骨架錨定掃描中的 mRNA 顆粒，以及迴路活性如何進一步調控局部 mRNA 的轉譯活化以鞏固長期記憶。
- **本庫關注的後續：** 本篇直接串連 [[c-courtship-conditioning]]、[[c-mb-compartment]]、[[e-kir2-1]] 與 [[s-pai-2013-orb-mb-v3-ltm]]／[[s-wu-2017-sequential-mbon-protein-synthesis]]（樹突端 ORB 局部轉譯），亦與 `mb-development` 的 [[s-chen-2026-kruppel-mb-neuroblast]]（MBNB 發育期 `Imp → Syp` 轉換）呈現同一蛋白 `Imp` 在發育期與成蟲期記憶中的不同角色。
- **尚未被回答的問題：** (1) 求偶間隔訓練與後續睡眠再活化期間，γ5 區室的 *arc1*、*eIF4A* 等 mRNA 是否即時增加並啟動局部轉譯？(2) 在 `imp-ΔPLD` 背景下只於 γ 葉補回具軸突定位訊號的 *arc1*（或 *eIF4A*）是否足以救回 LTM？(3) 嗅覺 T 迷宮 10× 間隔訓練 LTM 是否同樣依賴 `Imp` 的軸突 RNA 運輸？

---

## 相關

- [[numbers]] — 登記突觸小體 879 富集 RNA、Imp iCLIP/RIP 交集、γ5 區室密度比、`imp-ΔPLD` 10 種標靶軸突定位與求偶 STM/LTM 抑制指數
- 概念：[[c-courtship-conditioning]]、[[c-mb-compartment]]、[[c-memory-consolidation]]
- 實體：[[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-kir2-1]]、[[e-gal80ts]]、[[e-pam-cluster]]
- 來源：[[s-pai-2013-orb-mb-v3-ltm]]、[[s-wu-2017-sequential-mbon-protein-synthesis]]、[[s-aso-2014-mb-architecture]]、[[s-chen-2026-kruppel-mb-neuroblast]]、[[s-toppe-2026-mb-autophagy-prescale]]
- 待開頁面：`e-imp-rbp`、[[e-201y-gal4]]、`e-mb315c-gal4`

## 出處

de Queiroz, B. R., Laghrissi, H., Rajeev, S., Blot, L., De Graeve, F., Dehecq, M., Hallegger, M., Dag, U., Dunoyer de Segonzac, M., Ramialison, M., Cazevieille, C., Keleman, K., Ule, J., Hubstenberger, A., & Besse, F. (2025). Axonal RNA localization is essential for long-term memory. *Nature Communications*, 16, 2560. https://doi.org/10.1038/s41467-025-57651-7

本篇以 Creative Commons Attribution 4.0 International License（CC BY 4.0）授權公開，圖片可自由使用與散布並標明出處。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC11910521/ 免費閱讀。
