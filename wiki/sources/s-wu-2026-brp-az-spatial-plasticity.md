---
title: "Profiling presynaptic scaffolds using split-GFP reconstitution reveals cell-type-specific spatial configurations in the fly brain"
citation: "eLife 14, RP107663 (2026). doi: 10.7554/eLife.107663 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999173/)"
created: 2027-01-01
updated: 2027-01-01
tags: [source, active, mb-learning]
confidence: high
---

<!-- 本機 PDF：papers/2026-Profiling%20presynaptic%20scaffolds%20using%20split-GFP%20reconstitution%20reveals%20cell-type-specific%20spatial%20configurations%20in%20the%20fly%20brain.pdf -->

# Profiling presynaptic scaffolds using split-GFP reconstitution reveals cell-type-specific spatial configurations in the fly brain

**以 split-GFP 螢光重組剖析突觸前支架蛋白揭示果蠅大腦細胞型專一之空間構型**

| 欄位 | 內容 |
|---|---|
| **出處** | eLife 14, RP107663 (2026). doi: 10.7554/eLife.107663 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999173/) |
| **日期** | 預印本 2025-05-13・送審 2025-05-25・Reviewed Preprint 2025-07-14・修訂 2026-02-18・Version of Record 2026-03-18（PDF 頁尾印 `Wu et al. eLife 2025;14:RP107663`） |
| **通訊作者** | **Hiromu Tanimoto**（谷本拓，hiromut@m.tohoku.ac.jp） |
| **作者** | 6 人：Hongyang Wu、Yoh Maekawa、Sayaka Eno、Shu Kondo、**Nobuhiro Yamagata**、**Hiromu Tanimoto** |
| **機構** | Graduate School of Life Sciences & Department of Biology, Tohoku University（日本東北大學）；Department of Biological Science and Technology, Tokyo University of Science（東京理科大學）；Department of Life Science, Akita University（秋田大學） |
| **資料庫** | 線上提供 `Supplementary file 1`（DPM 分割範例資料）、`Source data 1`（數值資料）與 `Source code 1`（Python 分析腳本） |
| **補充資料** | 7 張 figure supplement（Figure 1—FS1–5、Figure 7—FS1–2）、MDAR checklist、Supplementary file 1、Source data 1、Source code 1（**本機 19 頁 PDF 未含補充圖表與程式碼**） |
| **編輯／審查** | Reviewing Editor: P. Robin Hiesinger（Freie Universität Berlin）；3 位公開審查人紀錄與作者回覆見 DOI 頁面；⚠️ **利益衝突揭露**：Hiromu Tanimoto 同時擔任 *eLife* Reviewing Editor |

> **本篇為 CC BY 開放取用**（© Wu et al.），圖片可自由重製並逐張標明出處與授權。本庫不散布全文 PDF，請由「出處」連結至 PMC 免費閱讀。通訊作者 **Hiromu Tanimoto** 與共同作者 **Nobuhiro Yamagata**、**Hongyang Wu** 為本庫多篇相關來源（[[s-wu-2025-octopamine-brp-heterogeneity]]、[[s-hiramatsu-2025-dopamine-receptor-localization]]、[[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]]、[[s-yamagata-2015-distinct-reward-dans]]、[[s-yamagata-2026-nachr-dan-odor-choice]]）之作者群。

---

## 為什麼重要

近年果蠅全腦電子顯微鏡（EM）連結體（如 hemibrain 與 FlyWire）繪出了完整接線圖，但 EM 取樣與重建極耗時，難以跨多隻個體或跨學習時間點比較單一突觸的結構變異；相對地，常規免疫染色（如抗 Bruchpilot 抗體 `nc82`）在突觸極度密集的 [[e-mushroom-body]] 中會把所有細胞型的訊號糊成一片。谷本拓團隊以 CRISPR/Cas9 內源 split-GFP 標記工具（`brp::GFP11`）與高通量 3D 去卷積分割管線，在常規共軛焦顯微鏡下實現了單一活性區（active zone, AZ）解析度的細胞型專一剖析，其對 [[e-dpm-neuron]] 與 [[e-apl-neuron]] 整顆細胞的活性區計數逼近 hemibrain 電鏡標註。

在本庫的知識網中，本篇是同團隊前作 [[s-wu-2025-octopamine-brp-heterogeneity]]（*PLoS Biol* 2025，聚焦 γ 葉肯揚細胞〔Kenyon cell, KC〕跨區室 Brp 梯度與章魚胺／禁食／失眠調控）的方法學與全迴路姊妹篇，也與 [[s-hiramatsu-2025-dopamine-receptor-localization]]（同一 split-GFP 策略用於 Dop1R1/Dop2R）、[[s-lutzkendorf-2025-blobby-az-memory]]（活性區組裝蛋白 Blobby）與 [[s-sachidanandan-2026-rab3-presynaptic-depression]]（Rab3 調節 Brp 分配與學習）直接銜接。本篇最具突破性的兩層發現是：(1) 單一細胞內的活性區組織存在多尺度細胞型專一性——DPM 與 PPL1-α3 的空間分布跨個體高度定型，APL 跨個體差異懸殊，且三型 KC 軸突內普遍存在高局部強度與高密度共聚的次區室「熱點」；(2) 單氣味嫌惡聯結學習會在訓練後 **90 分鐘** 於四個特定區室引起暫時性（1 天內恢復）的次區室熱點關聯重組。

但本庫逐圖稽核也抓出關鍵瑕疵：**論文 Fig. 7C–D 顯示 90 分鐘時 γ2 區室的熱點相關係數其實顯著上升（Pair > Unpair，熱圖呈淺綠色正值），僅 β2、α1、α′3 三個區室顯著下降，然而 Fig. 7E 圖說卻一概總結為「暫時瓦解熱點」**。此外，全篇僅測成年雄蠅、使用異型合子 `brp::GFP11/+`（因 C 端標記純合致死且整體 Brp 蛋白量微降）、Fig. 7B 行為曲線與 Fig. 7C–D 影像訓練範式不完全一致，且正文與圖說存在多處標號與品系對調。

---

## 論文摘要（原文與中譯）

Characterization of intracellular synapse heterogeneity aids in understanding the intricate computational logic of neuronal circuits. Despite recent advances in connectomics, the spatial patterns of synapses and their inter-individual variability remain largely unknown. Using directed split-GFP reconstitution, we achieved visualization of endogenous Bruchpilot (Brp), a presynaptic active zone (AZ) scaffold protein, in a cell-type-specific manner. By developing a high-throughput quantification pipeline, we profiled AZ structures in identified neurons of the mushroom body circuit, where intracellular synaptic patterns are crucial due to compartmentalized connectivity. Quantitative characterization of the pattern of Brp clusters across multiple individuals revealed cell-type-dependent synaptic heterogeneity and stereotypy. Furthermore, we discovered previously unidentified sub-compartmental synapse configuration and its transient structural plasticity triggered by associative learning. These profiles reveal multilayered spatial configurations of AZs, from stereotyped overall AZ distribution patterns to local arrangements of neighboring synapses.

**中譯**（本節為忠實翻譯，非自撰內容）：

表徵細胞內突觸異質性有助於理解神經迴路精密的運算邏輯。儘管連結體學近年有所進展，突觸的空間模式及其個體間變異仍大多未知。我們利用導向式 split-GFP 重組技術，在細胞型專一層級實現了突觸前活性區（AZ）支架蛋白 Bruchpilot（Brp）的內源視覺化。透過開發高通量定量管線，我們剖析了蕈狀體迴路中已辨識神經元的活性區結構——由於該迴路具有區室化連結，細胞內突觸模式至關重要。跨多個體對 Brp 團塊模式進行定量表徵後，揭示了依賴細胞類型的突觸異質性與定型性。此外，我們發現了先前未被辨識的次區室突觸構型，以及由聯結式學習所觸發的暫時性結構可塑性。這些圖譜揭示了活性區的多層次空間構型，從定型的整體活性區分布模式延伸至相鄰突觸的局部排列。

---

## 科普文

想像你要為一座人口密集的大都市繪製「電力變壓箱地圖」，不只想知道哪棟大樓接了哪條電纜，還想比較一百位不同市民家裡的配電盤，看看經過一次停電演習後，配電箱的排列會不會在一個半小時後暫時重整。如果直接用電子顯微鏡（EM）把整座城市切薄片重建，雖然能看清每一顆螺絲，但拍完一顆果蠅大腦就耗掉數月甚至數年，根本無法拿來比較幾十隻受訓與未受訓的個體。反過來，如果用傳統螢光抗體染色，整座學習中樞「蕈狀體（mushroom body）」裡成千上萬條神經纖維的突觸會同時亮成一團光霧，分不清哪個亮點屬於哪一類神經元。

神經元之間傳遞訊號的接點稱為突觸，負責送出訊號的那一側有個稱為「活性區（active zone）」的發射台，果蠅體內由關鍵支架蛋白 **Bruchpilot（簡稱 Brp）** 像鷹架一樣把鈣通道與囊泡聚集在發射台上，Brp 越豐富通常代表該突觸越容易成功釋放訊號。這篇研究用一把「分子拼圖鎖」解開了光學取像的難題：作者把綠色螢光蛋白拆成兩塊（split-GFP），用 CRISPR/Cas9 基因編輯把極小的一塊（`GFP11`）精準接在果蠅原本的 Brp 蛋白尾巴上，再用果蠅遺傳開關只在指定的一類神經元裡表現另一大半（`GFP1–10`）。兩半相遇才會發光，於是全腦裡只有目標細胞自產的 Brp 亮起來。

為了把數萬顆微米級亮點（比頭髮細數十倍）變成可靠數據，團隊建立了一套全自動 3D 影像管線：先用顯微鏡實測微小螢光珠的模糊特性做影像去卷積（把糊掉的光斑還原銳利），再自動切出每一顆 Brp 團塊的 3D 體積、總亮度與空間座標。驗證結果相當亮眼——在全腦僅每側各一顆、分支卻遍布整個蕈狀體的兩種巨型中間神經元 **DPM**（調控記憶鞏固）與 **APL**（回饋抑制肯揚細胞）中，這套光學管線數出來的活性區總數（約 19,300 與 11,800 個）竟與電子顯微鏡連結體資料庫（hemibrain）人工與機器標註的數目（17,530 與 10,789 個）相當接近。**這讓科學家能用神經科學實驗室常見的共軛焦雷射掃描螢光顯微鏡，在多隻個體間高通量清點特定神經元的每一個發射台。**

攤開這份跨個體地圖後，作者在三個尺度看到了出乎意料的規律（解剖上，蕈狀體依分支分成幾片「葉」，每片葉沿軸突再細分成一節節的功能「區室」，以希臘字母加數字編號如 γ2、α′3，區室內部更細的範圍則稱「次區室」）。第一，在「單一發射台」尺度，負責編碼氣味的肯揚細胞（尤其是 α/β 型）裡，Brp 總亮度與團塊體積高度成正比，代表每個發射台的 Brp 密度相當均勻；但在 DPM 與 APL 裡，體積一樣大的兩個發射台亮度可以相差懸殊，作者推測這可能反映它們需要釋放多種不同神經傳導物質或採取不同釋放模式。第二，在「整顆細胞」尺度，不同神經元的跨個體穩定度天差地遠：傳遞懲罰訊號的 PPL1-α3 多巴胺神經元（高度集中在 α3 核心）與 DPM（高度集中在 α′/β′ 葉）在每隻果蠅體內幾乎長得一模一樣；但 APL 在不同個體間的區域密度比例卻差異極大。第三，在「區室內部」的次區室尺度，三型肯揚細胞都呈現相鄰亮點彼此亮度相近，而且高亮度亮點傾向聚在高密度區域，形成一塊塊「活性區熱點」；DPM 與 APL 則沒有這種熱點聚集。**同一座蕈狀體裡，各類神經元各自遵守截然不同的突觸空間建築法則。**

最受矚目的是學習實驗：作者在全部肯揚細胞標記 Brp，把果蠅分成兩組——「配對組」同時聞氣味與挨電擊，「非配對組」先挨電擊、隔一分鐘再聞氣味（承受的刺激總量完全相同，只差有沒有形成聯結），並在訓練後 3 分鐘、20 分鐘、90 分鐘、270 分鐘與 1 天分別解剖取像。結果在 3 分鐘、20 分鐘、270 分鐘與 1 天都看不出顯著差異，唯獨在 **90 分鐘** 時，有四個特定區室的「活性區密度與局部亮度相關性」出現顯著組間變化——β2、α1、α′3 三個區室的配對組顯著下降（熱點關聯變弱），而 γ2 區室反而是配對組顯著上升，所有變化都在 1 天內回復原狀。

讀這篇研究最容易誤讀的地方有兩個：**第一，別照著論文圖 7E 示意圖以為四個區室全部都是「熱點瓦解」**——從實際數據圖（圖 7C 與 7D）來看，γ2 區室在 90 分鐘其實是相關性顯著上升，與另外三個區室方向相反；**第二，這套系統看到的是固定大腦在不同時間點的結構快照，還沒有直接證明這四個區室在 90 分鐘的結構重排就是維持該時段記憶的必要原因。** 此外，全篇實驗都只測了成年雄蠅，且因為 Brp 尾巴加標籤若兩份基因都改會致死，所有果蠅都只標記了一半基因。儘管如此，這套工具已替神經科學界打開一扇高通量觀察「單一突觸結構記憶痕跡」的新窗口。

---

## 專業文

### 一、概述

- **主要問題**：在突觸極度密集的中樞神經系統（特別是依區室化連線運作的果蠅蕈狀體）中，單一神經元內各活性區（AZ）的 Bruchpilot（Brp）支架蛋白在多尺度上（單一 AZ、次區室、區室、跨個體）呈現何種空間構型？聯結式嫌惡學習是否會誘發可量測的次區室 AZ 結構可塑性？
- **重要性**：EM 連結體（Scheffer et al. 2020；Dorkenwald et al. 2024）缺乏跨個體與跨條件通量，而常規抗 Brp 染色缺乏細胞型專一性。本篇將內源 `brp::GFP11` split-GFP 標記與 3D Richardson–Lucy 去卷積＋自動分割管線整合，使單一 AZ 解析度之跨個體與跨時間點分析成為常規光學實驗。
- **發表當時的領域現狀（2025–2026）**：在運動神經元 NMJ，超解析顯微術已確立單一 AZ 的 Brp 密度與釋放機率及穩態可塑性高度相關（Ehmann et al. 2014；Akbergenova et al. 2018；Mrestani et al. 2021；Ghelani et al. 2023）。在成蟲蕈狀體，同團隊已先發表以 `7×GFP11` 標記多巴胺受體（[[s-hiramatsu-2025-dopamine-receptor-localization]]）及以 `brp::GFP11` 揭示 γ KC 區室間 Brp 梯度與章魚胺調控（[[s-wu-2025-octopamine-brp-heterogeneity]]）；但多細胞型（KC、PPL1、DPM、APL）的跨尺度空間定型度、次區室熱點結構以及聯結式學習誘發之 AZ 重排尚待系統表徵。

### 二、方法

```mermaid
flowchart TD
    A["1. CRISPR 內源標記<br/>brp 終止密碼子前插 GFP11（純合致死 → 全篇用異型合子 brp::GFP11/+）<br/>GAL4 驅動 UAS-GFP1-10（僅測 3–7 d 成年雄蠅）"] --> B["2. 系統驗證<br/>DPM 膜共染 / 萼抗 Brp / PAM-γ5 Cac::tdTomato (97%)<br/>qRT-PCR / KC rab3-RNAi / R8 LL vs DD (n=30) / hemibrain EM 比對"]
    B --> C["3. 共軛焦取像與 3D 自動管線<br/>60× NA 1.42 油鏡，體素 0.079×0.079×0.370 µm，SeeDB2S 透明化<br/>0.1 µm 微球實測 PSF → 20 次 Richardson-Lucy 去卷積 → Fiji 3D Suite 分割"]
    C --> D["4. 多尺度空間指標計算（Python）<br/>團塊總強度 vs 體積 (R)、最近鄰距離 NND、半徑 r=3×mean NND<br/>AZ density（球內團塊數）與 local intensity（球內平均強度）"]
    D --> E["5. 單氣味嫌惡聯結學習追蹤（R13F02-GAL4）<br/>Paired (2% 4-MCH + 12×90V 1 min) vs Unpaired (休 1 min)<br/>3, 20, 90, 270 min, 1 d 解剖 (n=9–12) → Mann-Whitney + BH FDR"]
```

- **動物與工具建置（p. 11–12）**：標準玉米粉飼料 25 °C、12:12 LD；全篇使用成年雄蠅（總述寫 3–7 天大，但光暴露實驗實為羽化 1 天內移入 LL/DD 2–3 天後解剖，即 2–4 天大）。CRISPR/Cas9 同源重組於 *brp* 終止密碼子前插入 `GFP11`（左右同源臂 747/741 bp，gRNA `TCGCAAAGCCACAGATACAC`，`CyO-Cre` 移除 `3xP3-RFP`）。因 Brp C 端對蛋白交互作用關鍵且 C 端標記純合致死，全篇一律使用 `brp::GFP11/+` 異型合子。
- **驅動品系**：γ KC（`MB009B-GAL4`，BDSC 68292）、α′/β′ KC（`MB370B-GAL4`，BDSC 68319）、α/β KC（[[e-mb008b]]，BDSC 68291）、全 KC（[[e-r13f02]]，BDSC 48571）、PPL1（[[e-mb504b]]，BDSC 68329）、DPM（`VT64246-GAL4`，VDRC 204311）、APL（[[e-gh146-gal4]]，BDSC 30026）、R8（`Rh6-GAL4`，BDSC 7464）。⚠️ Methods 品系列表漏列 Fig. 1D–E 使用的 `R57C10-GAL4`、`R15A04-GAL4`、`UAS-Cac::tdTomato`，反列出主文未提及的 `R58E02`、`R86E01`、`Amon-GAL4`。
- **取像與 3D 分割管線（p. 12–14）**：冰上麻醉解剖去腹神經索，2% PFA 固定 1 h，0.1% PBT 清洗後以 SeeDB2S 封片。Olympus FV1200、60×/1.42 NA 油鏡、2× Kalman 平均、體素 `0.079×0.079×0.370 µm`。以 0.1 µm Tetraspeck 微球實測平均 PSF（32×32×21），以 DeconvolutionLab2 或 CLIJ2 執行 20 次 Richardson–Lucy 去卷積。XY 像素倍增後以 Fiji 3D Suite（`3D maxima finder`＋`3D spot segmentation`，Gaussian fit SD = 2，threshold 與 noise tolerance 200–400）產生 3D ROI，並回套於**原始未去卷積影像**量測體積（體素數）與總強度（ROI 內總像素值）；大型影像切為 25 塊重疊子堆疊分開處理後拼接去重。人工標註基準 F-score 最佳化達 DPM/APL 近 1.0、KC > 0.90。
- **空間指標定義（p. 13）**：對每個樣本分別計算平均最近鄰距離（mean NND），設半徑 `r = 3 × mean NND`；單一團塊之 `AZ density`＝球體半徑 *r* 內（含自身）之團塊數；`local intensity`＝該球體內（含自身）所有團塊之平均 Brp::rGFP 強度。
- **嫌惡學習與行為曲線（p. 12）**：24 °C、70% RH，約 50 隻果蠅。影像組（Fig. 7C–D）：Paired 為 2% 4-MCH（溶於石蠟油，5 mm 徑杯）同步配 12 次 90 V 電擊（1 min）；Unpaired 先給 1 min 電擊、休 1 min、再給 1 min 2% 4-MCH。行為衰減曲線（Fig. 7B 右圖，Canton-S，各點 *n* = 8）：改採 2% 4-MCH 與純石蠟油互反訓練，測驗於 4-MCH 與石蠟油間二選一，`PI = (#CS− − #CS+) / (#CS− + #CS+)`。雙氣味 STM 對照（Fig. 7—FS2）則用 10% 4-MCH 與 10% 3-OCT。
- **統計分析（p. 14）**：GraphPad Prism 8/9/10 與 Python；多組比較預設 Kruskal–Wallis 搭 Benjamini–Hochberg FDR（Q = 0.05）；雙組比較採 Welch *t* 檢定（Fig. 1F）或 Mann–Whitney 檢定搭 Benjamini–Hochberg FDR（Fig. 7C–D）。

### 三、結果

#### 3.1 `brp::GFP11` 系統與 3D 自動管線驗證

`Brp::rGFP` 在 DPM（`VT64246-GAL4`）精準呈現為膜膨大內的離散團塊（Fig. 1C），於蕈狀體萼與抗 Brp（`nc82`）共定位（Fig. 1D），於 PAM-γ5 末梢與鈣通道 `Cac::tdTomato` 共定位率達 **97%**（Fig. 1E）。qRT-PCR 顯示 `brp` mRNA 不變，但蛋白量微降而不改全腦分布（Fig. 1—FS1–2）。該工具重現 R8 光受器持續照光（LL）下活性區數目顯著減少（Welch *t* 檢定，`**`，*n* = 30 末梢／3 腦；Fig. 1F）及 KC 敲降 *rab3* 提高 Brp 強度（Fig. 1—FS3）。3D 管線偵測之 DPM（均值約 **19,300**，*n* = 5）與 APL（均值約 **11,800**，*n* = 5）團塊總數與 hemibrain EM 連結體電子緻密投射數（DPM **17,530**、APL **10,789**）相當接近（Fig. 1H）。

![Figure 1：Brp::rGFP 系統建置、共定位、光可塑性、3D 分割管線與 hemibrain EM 計數比對](../../assets/wu2026-fig1.jpg)

<small>圖片出處：Wu et al. *eLife* 14: RP107663 (2026)，Figure 1。CC BY（© Wu et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999173/)。</small>

> **原圖說（Figure 1）：** Spatial characterization of Brp::rGFP clusters at single active zone (AZ) level. (A) Schematic of the split-GFP tagging strategy. The GFP11 fragment is inserted by CRISPR/Cas9 just prior to the stop codon of brp, while GFP1–10 is expressed in specific cell types via GAL4-UAS system. (B) Brp::rGFP signals in dorsal paired medial (DPM) neurons. The entire mushroom body (MB) lobe structure is shown. The black box in the left panel indicates the zoom-in area (right panel). GFP1–10 and CD4::tdTomato (magenta) were co-expressed using VT64246-GAL4. Scale bar, 20 μm (left); 5 μm (right). (C) Schematic showing brain regions and cell types analyzed in C–F and H. (D) Brp::rGFP (green) and anti-Brp immunostaining signals (blue) in the MB calyx. GFP1–10 was expressed using pan-neuronal driver R57C10-GAL4. Scale bar, 1 μm. (E) Brp::rGFP (green) and Cac::tdTomato (orange) in PAM-γ5 dopamine neuron terminals. GFP1–10 and Cac::tdTomato were co-expressed using R15A04-GAL4. Scale bar, 1 μm. (F) Brp::rGFP (green) in R8 photoreceptors upon constant dark or light conditions. GFP1–10 and CD4::TdTomato (magenta) were co-expressed using Rh6-GAL4. Brp::rGFP cluster number of each R8 photoreceptor terminal in the medulla was quantified. n=30 (3 brain samples, 10 terminals from each brain). Welch’s t-test. Scale bar, 5 μm. (G) Image processing pipeline. Raw images were processed with image deconvolution to improve the signal quality. 3D maxima (green pixels) are detected for each Brp::rGFP cluster. 3D regions of interest (ROIs) are indicated by yellow circles. Nearest neighbor distance (NND), r is defined as 3× mean NND. Scale bar, 1 μm. (H) Number of Brp::rGFP clusters detected in DPM and anterior paired lateral (APL) neurons. The dashed lines indicate the number of electron-dense projections identified in the hemibrain connectome for DPM (17530) and APL (10789) on the MB lobes and peduncle (Scheffer et al., 2020). Schematics illustrate the innervation patterns of DPM and APL neurons. For both DPM and APL, n=5. Lower panels show the representative 3D reconstructions of Brp::rGFP clusters in DPM and APL. Scale bars, 20 μm. Data were presented as mean ± SEM.

**圖說中譯：** 單一活性區（AZ）層級之 Brp::rGFP 團塊空間表徵。(A) split-GFP 標記策略示意圖（CRISPR/Cas9 於 *brp* 終止密碼子前插 GFP11，GAL4-UAS 表現 GFP1–10）。(B) 原圖說寫 DPM 神經元 Brp::rGFP 影像（實際為圖面面板 C）；左方黑框為右方放大區，以 `VT64246-GAL4` 共表現 GFP1–10 與 CD4::tdTomato（洋紅），比例尺 20/5 µm。(C) 原圖說寫分析腦區與細胞型示意圖（實際為圖面面板 B）。(D) 泛神經元 `R57C10-GAL4` 於蕈狀體萼之 Brp::rGFP（綠）與抗 Brp 免疫染色（藍），比例尺 1 µm。(E) `R15A04-GAL4` 於 PAM-γ5 末梢之 Brp::rGFP（綠）與 Cac::tdTomato（橘），比例尺 1 µm。(F) `Rh6-GAL4` 於 R8 光受器在持續黑暗（DD）或持續照光（LL）下之 Brp::rGFP 團塊數（*n* = 30，3 腦各 10 末梢，Welch *t* 檢定，比例尺 5 µm）。(G) 影像處理管線：原始影像 → 去卷積 → 3D 局部極大值（綠）與 3D ROI（黃圈），`r = 3× mean NND`，比例尺 1 µm。(H) DPM 與 APL 偵測之 Brp::rGFP 團塊數（皆 *n* = 5，mean ± SEM），虛線示 hemibrain 連結體電子緻密投射數（DPM 17,530；APL 10,789），下排為 3D 重建代表圖（比例尺 20 µm）。

**解讀：** Fig. 1 存在三處明顯編輯與標號錯置：(1) **圖說 (B) 與 (C) 內容完全對調**（圖上 B 是全腦區域示意圖、C 才是 DPM 影像）；(2) 圖面 B 內將萼部標成 `(D, E)`（E 實為 PAM-γ5）、將單一中間神經元標成 `(B, H)`（實為 C, H）；(3) 正文第 4 頁結尾引用 hemibrain 計數比對時誤寫 `(Figure 1C)`，實際應為 `Figure 1H`。另就數據本身看，DPM（~19,300）與 APL（~11,800）的 5 顆腦均值均略高於單一雌性 hemibrain EM 數值約 9–10%，可能反映性別差異（本篇用雄蠅、hemibrain 為雌蠅）、自然個體變異或光學輕度過度分割。

#### 3.2 三型 KC 跨區室 Brp 強度梯度與單一活性區 Brp 濃度變異

三型 KC（γ `MB009B` *n* = 6、α′/β′ `MB370B` *n* = 5、α/β `MB008B` *n* = 5）的 Brp::rGFP 強度分布高度異質，且相鄰區室（如 γ1 vs. γ2、β′1 vs. β′2、α2 vs. α3）的中位強度存在跨個體高度一致的明顯落差（Fig. 2A–C；圖 2C 為描述性折線，未做統計檢定）。在單一 AZ 層級，DPM 中體積相近的兩個 AZ 可出現懸殊亮度（Fig. 3A）；全細胞「團塊總強度 vs. 體積」的皮爾森相關係數 *R* 呈細胞型專一性（Fig. 3B–E）：DPM（代表樣本 *R* = 0.304，*n* = 6）與 APL（代表樣本 *R* = 0.322，*n* = 5）最低，α/β KC 最高（代表樣本 *R* = 0.709，*n* = 5），組間顯著差異為 DPM vs. α′/β′ KC（`p = 0.0253`）、DPM vs. α/β KC（`p = 0.0009`）、APL vs. α/β KC（`p = 0.0035`）與 γ KC vs. α/β KC（`p = 0.0418`）。

| 細胞型（驅動品系） | 樣本數 *n* | 強度 vs. 體積 *R*（Fig. 3E 中位數約值） | 最近鄰強度 *R*（Fig. 6C 中位數約值） | 局部強度 vs. AZ 密度 *R*（Fig. 6H 中位數約值） |
|---|---:|---:|---:|---:|
| DPM（`VT64246-GAL4`） | 6（Fig. 1H 為 5） | ~0.29（代表樣本 0.304） | ~0.03–0.04 | ~0.04 |
| APL（`GH146-GAL4`） | 5 | ~0.31（代表樣本 0.322） | ~0.37 | ~−0.15 |
| γ KC（`MB009B-GAL4`） | 6 | ~0.46 | ~0.45–0.46 | ~0.53（代表樣本 0.5612） |
| α′/β′ KC（`MB370B-GAL4`） | 5 | ~0.58 | ~0.45 | ~0.50 |
| α/β KC（`MB008B-GAL4`） | 5 | ~0.68（代表樣本 0.709） | ~0.50 | ~0.41 |

> 依 Fig. 3B–E 與 Fig. 6B–C、6G–H 箱型圖中位數線目視讀出並對照代表樣本標註值；全表組間比較採 Kruskal–Wallis 搭 Benjamini–Hochberg FDR（Q = 0.05）。

![Figure 2：三型肯揚細胞區室化活性區 Brp 強度分布](../../assets/wu2026-fig2.jpg)

<small>圖片出處：Wu et al. *eLife* 14: RP107663 (2026)，Figure 2。CC BY（© Wu et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999173/)。</small>

> **原圖說（Figure 2）：** Compartmentalized active zone (AZ) structures of Kenyon cells (KCs). (A) Histograms of the signal intensity of individual Brp::rGFP clusters from three KC subtypes. Values are normalized by the mean intensity in each dataset (each sample). Each line represents the histogram of one independent sample. γ KCs (MB009B-GAL4), n=6; α/β KCs (MB370B-GAL4), n=5; α'/β' KCs (MB008B-GAL4), n=5. (B) 3D reconstructions of Brp::rGFP clusters in three KC subtypes, colored by the Brp::rGFP intensity. The approximate locations of compartments are as indicated. Schematics illustrate the innervation patterns of different KC subtypes. Min. and Max. were set to represent the lowest and highest 5% of Brp::rGFP intensity value in the dataset, respectively. Scale bars, 20 μm. (C) Signal intensity of Brp::rGFP clusters in each compartment. Brp::rGFP clusters were quantified compartmentally. Medians in different compartments are shown as the ratio against the average of five compartments in the corresponding KC subtype. Each line represents one independent sample.

**圖說中譯：** 肯揚細胞（KC）區室化活性區結構。(A) 三型 KC 單一 Brp::rGFP 團塊強度直方圖（以各自樣本均值正規化，每線代表一獨立樣本；原圖說寫 γ KC `MB009B` *n* = 6、α/β KC `MB370B` *n* = 5、α′/β′ KC `MB008B` *n* = 5）。(B) 三型 KC Brp::rGFP 強度 3D 偽色重建（Min./Max. 為最低與最高 5%，比例尺 20 µm）。(C) 各區室 Brp::rGFP 團塊中位強度相對於該型 KC 五區室均值之比值，每線為一獨立樣本。

**解讀：** ⚠️ **Fig. 2A 圖說把兩條品系寫反了**——圖說將 `MB370B-GAL4` 寫成 `α/β KCs`、`MB008B-GAL4` 寫成 `α'/β' KCs`，與同篇正文第 4 頁、Fig. 3E、Fig. 6H 以及 [[e-mb008b]]（α/β）完全相反。此外，Fig. 2C 顯示 γ1 明顯低於 γ2–γ5（與 [[s-wu-2025-octopamine-brp-heterogeneity]] 一致）、β′1 明顯高於 β′2 與 α′1–α′3，但本圖未做任何統計檢定。

![Figure 3：單一活性區 Brp 強度與體積相關性具細胞型專一性](../../assets/wu2026-fig3.jpg)

<small>圖片出處：Wu et al. *eLife* 14: RP107663 (2026)，Figure 3。CC BY（© Wu et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999173/)。</small>

> **原圖說（Figure 3）：** The variability of Brp::rGFP concentrations depends on cell type. (A) Brp::rGFP clusters with distinct intensities but similar size in dorsal paired medial (DPM) neuron. The left panel shows a cropped image of Brp::rGFP in DPM. White boxes indicate areas zoomed in for panels 1 and 2. Transparent white lines in panels 1 and 2 show the lines on which the intensity profiles were plotted. Intensity profiles were plotted for AZ1 (magenta) and AZ2 (blue), respectively. (B–D) Scatter plots showing the correlation between the Brp::rGFP intensity and cluster volume in DPM neuron, anterior paired lateral (APL) neuron, and α/β Kenyon cells (KCs). Data from three representative samples were shown. Pearson’s correlation coefficient R was calculated for each sample. (E) Correlations between the intensity and volume of Brp::rGFP clusters in different cell types. DPM (n=6), APL (n=5), γ KCs (n=6, MB009B-GAL4), α'/β' KCs (n=5, MB370B-GAL4), α/β KCs (n=5, MB008B-GAL4). DPM vs. α'/β' KCs: p=0.0253; DPM vs. α/β KCs: p=0.0009; APL vs. α/β KCs: p=0.0035; γ KCs vs. α/β KCs: p=0.0418. Values marked with different lowercase letters represent significant difference (p<0.05). Data were presented as box plots showing center (median) and whiskers (Min. to Max.).

**圖說中譯：** Brp::rGFP 濃度變異取決於細胞類型。(A) DPM 神經元中大小相近但亮度懸殊之兩團塊（AZ1 紫、AZ2 藍）剖面圖。(B–D) DPM、APL 與 α/β KC 代表樣本之團塊強度與體積散布圖及皮爾森相關係數 *R*。(E) 五類神經元強度－體積相關係數箱型圖（中位數與最小至最大值；DPM *n* = 6、APL *n* = 5、γ KC *n* = 6、α′/β′ KC *n* = 5、α/β KC *n* = 5；不同小寫字母代表 *p* < 0.05）。

**解讀：** Fig. 3E 清楚展現從多傳導物質中間神經元（DPM、APL，*R* ~0.3）到膽鹼性肯揚細胞（α/β KC，*R* ~0.7）的梯度，但須注意：共軛焦光學解析度受繞射極限限制（XY 體素 79 nm、Z 軸 370 nm），無法像 STED 真正量出單一 T-bar 奈米體積，此處「體積」實為點擴散包絡後的 3D ROI 體素數。

#### 3.3 跨個體活性區空間分布定型度：PPL1-α3 與 DPM 高度定型、APL 變異懸殊

以 [[e-mb504b]] 檢視 PPL1 DAN（Fig. 4）發現 PPL1-α3 的高 AZ 密度穩定集中在 α3 區室中央核心，跨 5 顆腦高度一致；DPM 的高 AZ 密度亦跨個體穩定集中於 α′/β′ 葉（Fig. 5A）；反之 APL 的空間分布跨個體變異極大，α3 與 α′3 之間的密度比值隨個體劇烈變動（Fig. 5B）。

![Figure 4：PPL1-α3 多巴胺神經元跨個體定型之活性區核心分布](../../assets/wu2026-fig4.jpg)

<small>圖片出處：Wu et al. *eLife* 14: RP107663 (2026)，Figure 4。CC BY（© Wu et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999173/)。</small>

> **原圖說（Figure 4）：** Stereotyped active zone (AZ) distribution of PPL1-α3 dopaminergic neuron (DAN). (A) Brp::rGFP in PPL1 DANs. UAS-GFP1–10 was expressed using MB504B-GAL4. Dashed line marks the rough boundary between α3 and α2α'2 compartments. Schematic illustrates the innervation patterns of PPL1 DANs within the mushroom body (MB). Scale bar, 20 μm. (B) Brp::rGFP intensity profiles of α3 and α2α'2 compartments. Left panels show the max-projection images of α3 and α2α'2 optical coronal sections. Transparent gray stripes indicate areas where intensity profiles are plotted in the right panels. Scale bars, 10 μm. (C) 3D reconstruction colored by the AZ density in PPL-1 DANs. Color scale: Min.=0, Max.=40. Dashed line indicates the rough boundary between α3 and α2α'2 compartments. Scale bar, 20 μm. (D) Stereotyped AZ distribution pattern in PPL1-α3 across individuals. 3D reconstructions show the AZ density across different brain samples. Scale bar, 20 μm.

**圖說中譯：** PPL1-α3 多巴胺神經元定型的活性區分布。(A) `MB504B-GAL4` 驅動 PPL1 DAN 之 Brp::rGFP（虛線示 α3 與 α2α′2 約略邊界，比例尺 20 µm）。(B) α3 與 α2α′2 冠狀切面最大投影與灰帶強度剖面（比例尺 10 µm）。(C) PPL1 DAN 之 AZ 密度 3D 偽色重建（Min.=0, Max.=40）。(D) 5 顆獨立腦樣本之 PPL1-α3 活性區密度 3D 重建。

**解讀：** 正文第 6 頁定義 AZ density 時誤引 `(see Figure 1A)`（應為 `Figure 1G`）；此外，Fig. 4D 僅並排展示 5 顆腦的偽色圖，未計算跨個體空間相關或核心/邊緣密度比之統計檢定。

![Figure 5：DPM 與 APL 神經元活性區空間分布之跨個體定型度對比](../../assets/wu2026-fig5.jpg)

<small>圖片出處：Wu et al. *eLife* 14: RP107663 (2026)，Figure 5。CC BY（© Wu et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999173/)。</small>

> **原圖說（Figure 5）：** Cell-type-specific stereotypy of active zone (AZ) spatial distributions. (A) 3D reconstructions of Brp::rGFP clusters in dorsal paired medial (DPM) neurons, colored by AZ density. Color scale: Min.=0, Max.=35. Black arrows indicate consistently high AZ density regions across brain samples. Scale bars, 20 μm. (B) 3D reconstructions of Brp::rGFP clusters in anterior paired lateral (APL) neurons, colored by AZ density. Color scale: Min.=0, Max.=30. Black dashed square indicates the area zoomed in. APL reconstructions are arranged from left to right according to the overall AZ density in α3.

**圖說中譯：** 細胞型專一之活性區空間分布定型性。(A) 5 顆腦 DPM 之 AZ 密度 3D 重建（Min.=0, Max.=35；原圖說稱黑箭頭指穩定高密度區，比例尺 20 µm）。(B) 5 顆腦 APL 之 AZ 密度 3D 重建（Min.=0, Max.=30；黑虛線方框為放大區，由左至右依 α3 整體密度排序）。

**解讀：** ⚠️ **Fig. 5A 圖說寫了不存在的圖標**——圖說稱 `Black arrows indicate consistently high AZ density regions across brain samples`，但圖 5A 五顆腦上**完全沒有任何黑色箭頭**。與 Fig. 4D 相同，本圖對 DPM 高定型與 APL 高變異均僅做目視定性對照，無定量統計。

#### 3.4 肯揚細胞軸突內的次區室「熱點」結構

最近鄰（NN）Brp::rGFP 強度（經對數轉換）相關分析（Fig. 6A–C）顯示，三型 KC（中位數約 0.45–0.50：α/β 約 0.50、γ 約 0.45–0.46、α′/β′ 約 0.45）與 APL（約 0.37）均呈明顯正相關，而 DPM 幾乎無相關（中位數僅約 **0.03–0.04**；DPM vs. γ/α′β′/αβ KC 分別為 `p = 0.0066, 0.0027, 0.0066`）。進一步以半徑 *r* 平均濾波計算「局部強度」並與「AZ 密度」作相關分析（Fig. 6D–H）：三型 KC 皆呈現強烈正相關（中位數約 **0.41–0.53**：α/β 約 0.41、α′/β′ 約 0.50、γ 約 0.53），在 3D 圖上對應高亮度且高密度的次區室「熱點」；反之 DPM（約 0.04）與 APL（約 −0.15）均無此正相關（DPM vs. γ/α′β′ KC 皆 `p = 0.0171`；APL vs. γ/α′β′ KC 皆 `p = 0.0014`、vs. α/β KC `p = 0.0171`）。

![Figure 6：最近鄰強度相關與局部強度－活性區密度分析揭示 KC 次區室熱點](../../assets/wu2026-fig6.jpg)

<small>圖片出處：Wu et al. *eLife* 14: RP107663 (2026)，Figure 6。CC BY（© Wu et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999173/)。</small>

> **原圖說（Figure 6）：** Local intensity analysis revealed sub-compartmental active zone (AZ) structures. (A) Brp::rGFP correlation analysis between nearest neighbors (NN). The intensity of a cluster is plotted on the x-axis, and the intensity of its nearest neighbor is plotted on the y-axis. High correlation indicates nearest neighbors have similar Brp::rGFP intensity. (B) Scatter plots showing the Brp::rGFP intensity correlation between nearest neighbors in a representative sample of γ Kenyon cells (KCs). Values were normalized to the mean. Pearson’s correlation coefficient R is shown. (C) Correlation of Brp::rGFP intensities between nearest neighbor AZs in different cell types. Brp::rGFP intensities were log transformed. Dorsal paired medial (DPM) neurons vs. γ KCs: p=0.0066; DPM vs. α'/β' KCs: p=0.0027; DPM vs. α/β KCs: p=0.0066; Scale bar: 1 μm. Data were presented as box plots showing center (median) and whiskers (Min. to Max.). (D) 3D reconstructions of Brp::rGFP clusters in a γ KC sample, colored by local intensity and AZ density. Black arrows indicate areas with both high local intensities and high AZ densities. Min. and Max. were set to represent the lowest and highest 5% in local intensity value, respectively. Color scale of AZ density: Min.=0 and Max = 35. (E) 3D reconstructions of Brp::rGFP clusters in a DPM neuron, colored by local intensity and AZ density. Black triangle arrows indicate areas with high AZ densities but low local intensities. Min. and Max. are set to represent the lowest and highest 5% in local intensity value, respectively. Color scale of AZ density: Min.=0, Max.=35. (F) Correlation analysis between local intensity and AZ density. The local intensity of a cluster is plotted on the x-axis and its AZ density is plotted on the y-axis. (G) Scatter plots showing the correlation between Brp::rGFP local intensity and AZ density in a representative sample of γ KCs. Values were normalized to the mean. Pearson’s correlation coefficient R is shown. (H) Correlations between AZ density and local intensity in different cell types. DPM (n=6), anterior paired lateral (APL) (n=5), γ KCs (n=6, MB009B-GAL4), α'/β' KCs (n=5, MB370B-GAL4), α/β KCs (n=5, MB008B-GAL4). DPM vs. γ KCs: p=0.0171; DPM vs. α'/β' KCs: p=0.0171; APL vs. γ KCs: p=0.0014; APL vs. α'/β' KCs: p=0.0014; APL vs. α/β KCs: p=0.0171. Data were presented as box plots showing center (median) and whiskers (Min. to Max.)

**圖說中譯：** 局部強度分析揭示次區室活性區結構。(A–C) 最近鄰團塊 Brp::rGFP 強度相關示意圖、γ KC 代表樣本（*R* = 0.41）及五類細胞箱型圖（對數轉換強度；DPM 顯著低於三型 KC）。(D–E) γ KC 與 DPM 之局部強度與 AZ 密度 3D 偽色圖（黑箭頭指兩者皆高之熱點；黑三角箭頭指高密度低亮度區）。(F–H) 局部強度與 AZ 密度相關示意圖、γ KC 代表樣本（*R* = 0.5612）及五類細胞箱型圖（三型 KC 顯著高於 DPM 與 APL）。

**解讀：** Fig. 6C 與 6H 清楚拆開了兩種鄰近效應：APL 具有相近鄰居亮度（6C 高），但高亮度點不傾向聚在高密度區（6H 甚至略偏負值），而三型 KC 兩者皆高。小瑕疵：6C 圖說在箱型圖說明裡誤留 `Scale bar: 1 μm.`；Discussion 第 9 頁引用 APL 最近鄰強度相關時誤寫 `(Figure 6D)`，實為 `Figure 6C`。

#### 3.5 單氣味嫌惡聯結學習於 90 分鐘引發四個區室之雙向暫時性重組

於全部 KC（[[e-r13f02]]）標記 `Brp::rGFP`（Fig. 7A，形態與雙氣味 STM 無異於野生型，Fig. 7—FS1–2）。單氣味嫌惡訓練於野生型 Canton-S 誘發由 3 min（PI 約 0.45）逐步衰減至 1 d（約 0.06）的記憶（*n* = 8；Fig. 7B）。影像追蹤 5 個時間點（3 min、20 min、90 min、270 min、1 d；每組 *n* = 9–12）於 15 個區室的「AZ 密度 vs. 局部強度」相關係數：僅 **90 min** 出現 4 個區室達 Mann–Whitney＋BH FDR 顯著差異（Fig. 7C–D）——**β2（`p = 0.0060`）、α1（`p = 0.0026`）、α′3（`p = 0.0026`）** 三區室為 Paired 顯著**低於** Unpaired（熱圖 `ΔR` 約 −0.15 至 −0.20，紫色），而 **γ2（`p = 0.0261`）** 為 Paired（中位數約 0.22）顯著**高於** Unpaired（約 0.14，熱圖 `ΔR` 約 +0.08 至 +0.10，淺綠色）；270 min 與 1 d 均無顯著區室。

![Figure 7：單氣味嫌惡聯結學習於訓練後 90 分鐘引發四個 KC 區室之暫時性活性區重組](../../assets/wu2026-fig7.jpg)

<small>圖片出處：Wu et al. *eLife* 14: RP107663 (2026)，Figure 7。CC BY（© Wu et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999173/)。</small>

> **原圖說（Figure 7）：** Associative conditioning re-organizes sub-compartmental active zone (AZ) clusters. (A) Brp::rGFP (green) and CD4::tdTomato plasma membrane marker (magenta) in Kenyon cells (KCs), visualized using R13F02-GAL4. (B) Single-odor conditioning induces long-lasting memory. Left panel, the experimental design of the aversive single-odor conditioning. The paired group received a concurrent presentation of 2% 4-MCH and 90 V electric shock. The unpaired group first receives the electric shock and then 4-MCH 1 min later. Right panel, preference of Canton S between 2% 4-MCH and paraffin oil at 3, 10, 30, 90, 270 min, and 1 day after single-odor conditioning. n=8 for all groups. Error bars show SEM. (C) Correlation coefficient (AZ density vs. local intensity of individual Brp::rGFP clusters) of each compartment at 90 min after conditioning. Pair (n=11) vs. Unpair (n=12), γ2 (p=0.0261), β2 (p=0.0060), α1 (p=0.0026), α'3 (p=0.0026). (D) Heatmap showing the difference of correlation coefficient (AZ density vs. local intensity of Brp::rGFP clusters) between the pair and unpair group at different time points after conditioning. The color indicates the difference, and the asterisks in the compartments indicate the significant difference. For 3 min, Pair (n=12), Unpair (n=11); For 20 min, Pair (n=12), Unpair (n=11); For 90 min, Pair (n=11) vs. Unpair (n=12), p=0.0247; For 270 min, Pair (n=11), Unpair (n=11); For 1 D, Pair (n=12), Unpair (n=9); For all results involved statistical comparison, only significant results are shown. Scale bars, 20 μm. Mann-Whitney test with original false discovery rate method of Benjamini and Hochberg correction. *p<0.05. Data were presented as box plots showing center (median) and whiskers (Min. to Max.). (E) Schematics showing learning-induced local AZ remodeling. Single-odor aversive training transiently dismisses high Brp level – high AZ density hot spots in specific compartments of KC terminals.

**圖說中譯：** 聯結式制約重組次區室活性區團塊。(A) `R13F02-GAL4` 標記 KC 之 Brp::rGFP（綠）與 CD4::tdTomato（洋紅）。(B) 單氣味嫌惡制約設計（Paired 同步給 2% 4-MCH＋90 V 電擊 1 min；Unpaired 先電擊、休 1 min 再給 4-MCH）與 Canton-S 行為記憶衰減曲線（3、10、30、90、270 min、1 d，*n* = 8，SEM）。(C) 訓後 90 min 15 區室之 AZ 密度－局部強度相關係數箱型圖（Pair *n* = 11 vs. Unpair *n* = 12；γ2 `p = 0.0261`、β2 `p = 0.0060`、α1 `p = 0.0026`、α′3 `p = 0.0026`）。(D) 五時間點 Pair − Unpair 相關係數差值熱圖（Mann–Whitney＋BH FDR，*p* < 0.05；原圖說於 90 min 僅列單一 `p = 0.0247`）。(E) 示意圖：單氣味嫌惡訓練於特定 KC 區室暫時打散高 Brp－高密度熱點。

**解讀：** Fig. 7 是全篇稽核最重的一張圖：(1) **7C/D 與 7E 結論方向矛盾**：7C 箱型圖與 7D 熱圖明確顯示 **γ2 為正值（Pair > Unpair，淺綠色）**，僅 β2、α1、α′3 為負值（紫色），但 7E 圖說一概總結為「dismisses hot spots」；(2) **7D 圖說 `p = 0.0247` 與 7C 四個 P 值皆對不上**（且 4 個星號不能用單一 P 值代表）；(3) **7B 左圖與右圖方法不符**：左圖畫 Paired/Unpaired，但 Methods p. 12 寫明行為衰減曲線（右圖）實採 4-MCH 與石蠟油互反訓練，且未測 `R13F02 > Brp::rGFP` 自身的 90 min–1 d 行為曲線；(4) 經典嫌惡短期記憶核心區室 γ1pedc 在 5 個時間點均無顯著變化，且 90 min 的變化是否為記憶表現之必要條件未經功能干預驗證。

### 四、討論

1. **細胞型專一之空間尺度對應迴路功能**：作者指出 DPM 高 AZ 密度定型於 α′/β′ 葉呼應其於 α′/β′ 葉鞏固記憶的重要性（Keene et al. 2006），PPL1-α3 核心集中分布可能對應 α/β 葉分層投射，而 APL 跨個體低定型、高鄰近相關則反映其局部微迴路抑制特性（Amin et al. 2020）。**評價**：合理推論，但屬結構－功能相關詮釋，本篇未做功能干預驗證。
2. **Brp 濃度變異與多神經傳導物質釋放**：作者援引電鏡預測傳導物質研究（Eckstein et al. 2024），推測 DPM 與 APL 較低之「強度－體積」相關性可能對應其同時釋放多種傳導物質（GABA、5-HT、ACh/OA 等）與不同釋放模式。**評價**：具啟發性假說，但待共標記特定囊泡轉運體驗證。
3. **次區室熱點與多巴胺／cAMP 調控**：作者將 KC 次區室熱點與同團隊 [[s-hiramatsu-2025-dopamine-receptor-localization]]（Dop1R1/Dop2R 定位於 AZ）及 [[s-wu-2025-octopamine-brp-heterogeneity]]（cAMP 調控 Brp 異質性）連結。**評價**：在時間軸上，90 min 單一時間點的暫時重組為何未出現在 3 或 20 min、且為何於 γ2 上升而於 β2/α1/α′3 下降，討論節未深入解釋。

### 五、問題與限制

1. **異型合子標記與 Brp 蛋白量微降**（作者部分自陳）：C 端標記純合致死且可能干擾蛋白交互作用，全篇使用 `brp::GFP11/+` 異型合子（僅標記部分內源 Brp 分子，且 Fig. 1—FS1–2 顯示蛋白量略降）。
2. **僅測成年雄蠅、固定腦橫斷面快照、缺因果驗證與空間尺度差異（本庫稽核）**：全篇未測雌蠅；學習實驗缺乏活體縱向追蹤與功能干預驗證（無法證明 90 min 結構變化為記憶表現之必要條件）；Fig. 4 與 Fig. 5 之跨個體定型度與變異全為定性目視，缺乏定量指標與統計檢定；Fig. 2C 區室梯度亦未做統計檢定；Fig. 1F 將 3 顆腦各取 10 末梢合併為 `n = 30` 做 Welch *t* 檢定（具偽重複風險，獨立腦數僅 3）且未報確切 P 值；空間半徑 `r = 3 × mean NND` 依各樣本各自計算且未公布微米值，跨細胞型比較對應不同物理尺度；Fig. 7B 行為時間點（3, 10, 30, 90, 270 min, 1 d）與 Fig. 7D 影像時間點（3, 20, 90, 270 min, 1 d）未完全對齊；另通訊作者 Hiromu Tanimoto 兼任 *eLife* Reviewing Editor。
3. **單篇自身不一致共 14 項（本庫稽核）**：(a) **Fig. 7C/D（γ2 為 Pair > Unpair 上升）與 Fig. 7E 圖說（一概總結為「瓦解熱點」）方向矛盾**；(b) Fig. 7D 圖說於 90 min 僅列與 Fig. 7C 四值皆不符之單一 `p = 0.0247`；(c) Fig. 1 圖說 (B) 與 (C) 內容對調，且 Fig. 1B 圖內標註 `(D, E)` 與 `(B, H)` 錯置；(d) Fig. 2A 圖說將 `MB370B-GAL4`（α′/β′）與 `MB008B-GAL4`（α/β）寫反；(e) Fig. 5A 圖說提及不存在之黑色箭頭；(f) 正文三處圖號錯引（p. 4 誤引 `Figure 1C` 應為 1H；p. 6 誤引 `Figure 1A` 應為 1G；p. 9 誤引 `Figure 6D` 應為 6C）；(g) 多處比例尺錯置或漏標（Fig. 6C 箱型圖圖說混入 `Scale bar: 1 μm.`、Fig. 5A 稱 `Scale bars, 20 μm.` 卻無比例尺條、Fig. 7A 比例尺標註錯置於 7D 熱圖圖說、Fig. 3A 漏寫比例尺長度）；(h) Fig. 6C X 軸順序（`α/β` 在 `α′/β′` 左側）與 Fig. 3E/6H 相反，且 6C 漏報 *n*、6C/6H 圖面未標顯著記號；(i) Fig. 4B 下方切面標題拼為 `α'2α2`，與同圖其餘處 `α2α'2` 不一致；(j) Methods 品系列表漏列 `R57C10`、`R15A04`、`UAS-Cac::tdTomato`，反列未出現之 `R58E02`、`R86E01`、`Amon-GAL4`；(k) Fig. 7B 左圖（Paired/Unpaired）與方法節行為曲線步驟（4-MCH vs 石蠟油互反訓練）不符；(l) 頁首 VoR 為 2026-03-18 但頁腳全印 `eLife 2025`；(m) Animals 總述全用 3–7 d 雄蠅但光暴露實驗實為 2–4 d；(n) 正文 p. 1 稱 Brp 團塊計數吻合 EM，實測 DPM/APL 均值均略高於雌性 hemibrain EM 約 9–10%。

### 六、未來

- **作者自陳的方向**：將細胞型專一內源 split-GFP 標記延伸至其他突觸囊泡或活性區蛋白，進行多蛋白分子重建，並進一步釐清局部多巴胺／cAMP 訊號如何塑形次區室熱點。
- **本庫關注的後續**：本篇與 [[s-wu-2025-octopamine-brp-heterogeneity]]、[[s-hiramatsu-2025-dopamine-receptor-localization]]、[[s-lutzkendorf-2025-blobby-az-memory]] 及 [[s-sachidanandan-2026-rab3-presynaptic-depression]] 共同構成蕈狀體突觸前活性區可塑性聚落（`e-bruchpilot`／`e-brp` 與 `c-split-gfp-tagging` 已在多篇來源反覆使用，留待週日門檻回查開頁）；後續亦可與 [[s-huang-2024-dopamine-memory-dynamics]] 或 [[s-pribbenow-2022-postsynaptic-plasticity]] 對照突觸前結構重組與突觸後可塑性的時間窗關係。
- **尚未被回答的問題**：(1) 單氣味嫌惡訓練後 90 min 在 γ2（上升）與 β2/α1/α′3（下降）方向相反的次區室重組，是否反映抑制性 vs. 興奮性多巴胺／MBON 回饋差異？(2) 在食慾糖獎賞訓練或 5× 間隔長期記憶訓練下，KC 活性區熱點是否會於其他區室或更晚時間點（如 24 h）重組？(3) 以活體雙光子長期追蹤同一群 Brp::rGFP 團塊，能否在單隻果蠅內直接觀測熱點拆解與重聚？

---

## 相關

- 概念：[[c-mb-compartment]]、[[c-kc-mbon-plasticity]]、[[c-camp-signaling]]
- 實體：[[e-r13f02]]、[[e-mb008b]]、[[e-mb504b]]、[[e-gh146-gal4]]、[[e-kenyon-cell]]、[[e-dpm-neuron]]、[[e-apl-neuron]]、[[e-dopamine-receptor]]
- 來源：[[s-wu-2025-octopamine-brp-heterogeneity]]、[[s-hiramatsu-2025-dopamine-receptor-localization]]、[[s-lutzkendorf-2025-blobby-az-memory]]、[[s-sachidanandan-2026-rab3-presynaptic-depression]]、[[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]]
- [[numbers]] — 登記 DPM/APL 活性區計數（~19,300 / ~11,800 vs. hemibrain 17,530 / 10,789）、五類細胞三種相關係數 *R*、以及 90 min 四區室 Mann–Whitney＋FDR P 值
- 待開頁面：`e-bruchpilot`（多篇使用，留待週日門檻回查開頁）、`c-split-gfp-tagging`、`e-mb009b`、`e-mb370b`、[[e-vt64246-gal4]]、`e-cacophony`

## 出處

Wu, H., Maekawa, Y., Eno, S., Kondo, S., Yamagata, N., & Tanimoto, H. (2026). Profiling presynaptic scaffolds using split-GFP reconstitution reveals cell-type-specific spatial configurations in the fly brain. *eLife*, 14, RP107663. https://doi.org/10.7554/eLife.107663

本篇依 Creative Commons Attribution License（CC BY）開放取用發布（© Wu et al.），圖片可自由重製並標明出處。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC12999173/ 免費閱讀。
