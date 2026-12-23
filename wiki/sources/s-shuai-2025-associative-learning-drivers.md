---
title: "Driver lines for studying associative learning in Drosophila"
citation: "eLife 13, RP94168 (2025). doi: 10.7554/eLife.94168 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC11778931/)"
created: 2026-12-24
updated: 2026-12-24
tags: [source, active, mb-learning, mb-odor-coding]
confidence: high
---

<!-- 本機 PDF：papers/2025-Driver%20lines%20for%20studying%20associative%20learning%20in%20Drosophila.pdf -->

# Driver lines for studying associative learning in *Drosophila*
**研究果蠅聯結式學習的驅動品系總資源庫**

| 項目 | 內容 |
|---|---|
| 出處 | eLife 13, RP94168 (2025). doi: 10.7554/eLife.94168 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC11778931/) |
| 日期 | 正式版（Version of Record）：2025-01-29（預印本 2023-11-02・送審 2023-11-23・初版審查預印本 2024-02-08・修訂 2024-11-05 與 2025-01-06；註：PDF 頁尾 running head 仍印 `eLife 2024;13:RP94168`） |
| 通訊作者 | **Yichun Shuai**（shuaiy@janelia.hhmi.org）、**Yoshinori Aso**（asoy@janelia.hhmi.org） |
| 作者 | 共 12 人：Yichun Shuai、Megan Sammons、Gabriella R. Sterne、Karen L. Hibbard、He Yang、Ching-Po Yang、Claire Managan、Igor Siwanowicz、Tzumin Lee、**Gerald M. Rubin**、**Glenn C. Turner**、**Yoshinori Aso** |
| 機構 | 霍華休斯醫學研究所珍妮莉亞研究園區（Janelia Research Campus, HHMI）；現職另含以色列理工學院、羅徹斯特大學、密西根大學 |
| 資料庫 | 全套 28,376 張共軛焦影像（6,374 份組織樣本）公開於 Janelia FlyLight 網站（`https://splitgal4.janelia.org/cgi-bin/splitgal4.cgi`），品系可向 Janelia 或 BDSC 索取；`split-LexA` 資料與品系向 Aso 實驗室索取 |
| 補充資料 | Supplementary files 1–7（含 859 條品系與 hemibrain EM 細胞對照總表）、Figure supplements（Fig. 1–11 共 **30 張**，含 Fig. 2 的 20 張 LM-EM 配對）、Source data（Fig. 8、Fig. 9）與 Videos 1–5；**本機 PDF 未附，本庫未取得** |
| 編輯／審查 | 審查編輯：Albert Cardona（University of Cambridge）；*eLife* 公開審查制（3 位匿名審查人公開評述與作者回覆見 doi 附檔） |

> 本篇屬**工具與資源發表（Tools and Resources）**，通訊作者 **Yoshinori Aso** 與共同作者 **Gerald M. Rubin**、**Glenn C. Turner** 為本庫 [[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-aso-2023-upwind-neurons]] 與 [[s-yamada-2023-second-order-conditioning]] 的核心團隊。**本篇為 CC BY 4.0 開放取用**（© Shuai et al.），圖片與 PDF 可自由使用與散布（本庫依統一規則不將 PDF 納入 git；全篇 12 張主圖中精選 8 張核心代表圖〔Figs. 1, 3, 7, 8, 9, 10, 11, 12〕以 300 dpi 裁切重製並逐張標明出處，其餘純圖譜展示圖〔Figs. 2, 4, 5, 6〕於正文摘要呈現）。

---

## 為什麼重要

在果蠅全腦電子顯微鏡連結體（[[e-hemibrain]]、[[e-flywire]]）相繼完成後，研究聯結式學習的最大瓶頸已從「不知道誰連誰」轉為「缺乏能專一操弄蕈狀體上下游細胞的遺傳工具」。Aso et al. (2014a)（[[s-aso-2014-mb-architecture]]）釋出的 93 條 `split-GAL4` 覆蓋了蕈狀體內部多數細胞，但對於輸入端（味覺、溫濕度、痛覺上行、嗅葉投射神經元）與輸出端（MBON 下游與 DAN 上游中繼神經元）長期缺乏系統化工具。

本篇建置並釋出 **828 條 `split-GAL4`（含 `split-LexA` 共 859 條）**，覆蓋 **331 種細胞類型**（其中 355 條高專一非重複品系覆蓋 319 型），並與 [[e-hemibrain]] v1.2.1 連結體逐一配對。除了資源本身，本篇還交付三項對本庫極具價值的實證成果：(1) 拆解廣泛使用的糖感覺驅動子 [[e-gr64f-gal4]]，證明原品系混雜了誘發趨避與靜止的腹部多樹突傷害感覺神經元，並篩出純淨且耐長時程訓練的獎賞替代品系 `SS87269`；(2) 篩檢 581 條品系鎖定驅動逃避與後退的痛覺上行品系 `SS01159` 與約 100 條上行品系；(3) 善用 6,374 份腦影像進行大規模形態刻板性普查，在 1,241 個半腦測得 MB 細胞樹突／軸突錯位率分別為 3.14% 與 0.97%，並揭露 `MB083C` 標記的 `MBON08`／`MBON09` 呈現高頻且左右不對稱的「形態個體化」（估算約 35% 果蠅至少具一顆 `MBON08`、且未見雙側同時出現）。

在本庫的知識座標中，本篇直接承接 [[e-split-gal4]]、[[e-gr64f-gal4]]、[[e-hemibrain]] 與 [[t-stereotypy-to-individualization]]（為 MBON 層級提供了繼 [[s-hige-2015-individualized-mbon-tuning]] 功能個體化之後的首筆大規模解剖個體化實證），同時為本庫已收錄的 [[s-aso-2023-upwind-neurons]]（`SS33917`）與 [[s-yamada-2023-second-order-conditioning]]（`SMP108`）等 47 條品系提供原始總表。惟本庫稽核亦在圖 11 注意到雄蠅 `MBON08` 數值比例高於雌蠅逾兩倍（14.0% vs 6.4%，雙尾 Fisher *p* = 0.105 未達顯著，正文未討論亦未檢定）、圖 11C–D 圖說與影像標籤對調，以及圖 8 主圖缺統計檢定標記與對照組光強不對等（50 vs 11 µW/mm²）等問題。

---

## 論文摘要（原文與中譯）

> The mushroom body (MB) is the center for associative learning in insects. In Drosophila, intersectional split-GAL4 drivers and electron microscopy (EM) connectomes have laid the foundation for precise interrogation of the MB neural circuits. However, investigation of many cell types upstream and downstream of the MB has been hindered due to lack of specific driver lines. Here we describe a new collection of over 800 split-GAL4 and split-LexA drivers that cover approximately 300 cell types, including sugar sensory neurons, putative nociceptive ascending neurons, olfactory and thermo-/hygro-sensory projection neurons, interneurons connected with the MB-extrinsic neurons, and various other cell types. We characterized activation phenotypes for a subset of these lines and identified a sugar sensory neuron line most suitable for reward substitution. Leveraging the thousands of confocal microscopy images associated with the collection, we analyzed neuronal morphological stereotypy and discovered that one set of mushroom body output neurons, MBON08/MBON09, exhibits striking individuality and asymmetry across animals. In conjunction with the EM connectome maps, the driver lines reported here offer a powerful resource for functional dissection of neural circuits for associative learning in adult Drosophila.

**中譯**（本節為忠實翻譯，非自撰內容）：

蕈狀體（MB）是昆蟲聯結式學習的中樞。在果蠅中，交集型 split-GAL4 驅動品系與電子顯微鏡（EM）連結體已為精確解析蕈狀體神經迴路奠定基礎。然而，由於缺乏專一驅動品系，許多位於蕈狀體上游與下游的細胞類型研究一直受阻。在此，我們描述一套包含超過 800 條 split-GAL4 與 split-LexA 驅動品系的新收藏，覆蓋約 300 種細胞類型，包括糖感覺神經元、推定痛覺上行神經元、嗅覺與溫／濕度感覺投射神經元、與蕈狀體外在神經元相連的中間神經元及其他多類細胞。我們表徵了其中一部分品系的活化行為表型，並鑑定出最適合用於獎賞替代的糖感覺神經元品系。利用本收藏所附數千張共軛焦顯微影像，我們分析了神經元形態刻板性，發現一組蕈狀體輸出神經元——MBON08/MBON09——在個體間呈現顯著的個體化與不對稱性。結合 EM 連結體圖譜，本篇報導的驅動品系為成蟲果蠅聯結式學習神經迴路的功能解析提供強大資源。

---

## 科普文

想像你手上拿到了一張畫出城市每一條巷弄與紅綠燈的衛星地圖（果蠅全腦電子顯微鏡連結體），但當你想測試關掉某一個路口對交通的影響時，卻發現手上只有幾把能同時控制整座城區的大總開關。過去十年，果蠅學習記憶研究雖然已經靠 2014 年發表的 93 條「分裂型驅動品系（split-GAL4）」精準打開蕈狀體內部的多數細胞，但對於把糖味、痛覺或氣味送進蕈狀體的上游路線，以及把記憶翻譯成動作的下游中繼站，科學家手邊依然嚴重缺工具。**這篇資源論文就是為了補齊這整套「單一神經元開關箱」而建的。**

美國珍妮莉亞研究園區的 Shuai 與 Aso 團隊（含 Rubin 與 Turner）篩檢了超過 4,000 組基因交集，拍攝 6,374 份果蠅腦與腹神經索樣本、產出 28,376 張共軛焦顯微影像，最終釋出 828 條實用的 `split-GAL4` 品系（含新轉製的 `split-LexA` 共 859 條），涵蓋超過 330 種細胞類型，並逐一對照到半腦電顯連結體的真實細胞編號。其中包含 191 條嗅葉投射與局部神經元品系、189 條蕈狀體內部品系（使非投射神經元的蕈狀體內部覆蓋率突破七成）、120 條位於上原腦（CRE/SMP/SIP/SLP，含多個連向輸出神經元下游或多巴胺上游的中繼神經元，如單顆即接收逾 2,000 個輸出突觸的 `CRE011`）的品系，以及 101 條上行／下行神經元品系。作者也把 34 條常用 `split-GAL4` 換上另一套獨立開關 `LexADBD`，成功轉出 22 條可雙色並用的 `split-LexA`。**這套資源讓研究者能從電顯接線圖直接查表挑出對應果蠅品系做功能實驗。**

拿到這批新工具後，作者立刻示範了兩項重要應用。第一項是拆解過去常被用來「假裝給糖獎賞」的傳統品系 `Gr64f-GAL4`：他們用交集法把原本混雜的表現拆成 16 條細分品系，這才發現舊品系其實額外標到了果蠅腹部的多樹突痛覺神經元——單獨活化這群腹部細胞（`SS87278`/`SS87279`）會讓果蠅加速逃開，延長訓練後配對記憶甚至轉為負面的嫌惡記憶。相對地，剔除腹部與嗅覺雜訊的新品系 `SS87269` 只標記口器與腳部的甜味感覺神經元，用紅光活化它不只會讓果蠅伸出口器、放慢腳步、在光熄滅後反覆折返原地搜尋食物（無氣味重複活化達 180 輪仍維持穩定折返），亦能在延長氣味訓練中穩定寫入獎賞記憶。第二項則是從數千張影像中整理出的解剖發現：在 1,241 個半腦裡，一般蕈狀體神經元的樹突或軸突跑錯位置的機率分別只有約 3.1% 與 1.0%，但 `MB083C` 標記的兩顆輸出神經元（`MBON08` 與 `MBON09`）卻存在高頻且左右不對稱的「個體化」——大約 65% 的果蠅兩側全都是 `MBON09`，其餘約 35% 則在單側長出一顆專收雙側 γ3 區室的 `MBON08`，作者推測這種天生的左右不對稱可能是果蠅轉彎慣用邊與個別學習差異的結構來源之一。**這顯示大規模標準化解剖圖譜本身就能揭露少數電顯樣本看不見的個體變異。**

不過，使用這套龐大資源庫前必須留意幾個實務陷阱。第一，這批品系雖然強調高專一性，但 828 條裡真正高專一、適合直接做行為實驗的只有 355 條，其餘多帶脫靶表現（較適合解剖或造影），且標記多顆細胞的品系在光顯對電顯配對時信心較低。第二，本篇把全數 859 條品系名單、EM 對照表、性別中繼資料與行為統計表全放在 7 份補充檔案裡，PDF 正文並未附帶；同時圖 8 主圖的行為曲線未標任何統計顯著記號，伸喙實驗中對照組使用的紅光強度（50 µW/mm²）還是實驗組（11 µW/mm²）的近五倍。第三，細查圖 11 的數據表可見雄蠅長出 `MBON08` 的數值比例（14.0%）高於雌蠅（6.4%）逾兩倍（雙尾 Fisher 檢定 *p* = 0.105 未達顯著，原文未討論或檢定），而且圖 11C 與 11D 的圖片標籤與圖說剛好寫反。**這份資源庫是果蠅學習迴路研究的重要基礎設施，但挑選品系做行為推論前仍應先回查 FlyLight 原始影像與補充表確認專一性與性別表現。**

---

## 專業文

### 一、概述

- **主要問題**：在 [[e-hemibrain]] 與 [[e-flywire]] 等果蠅連結體釋出後，如何系統化建置覆蓋蕈狀體（[[e-mushroom-body]]）上游感覺輸入（糖味、溫濕度、痛覺上行、嗅葉投射神經元）、內部細胞與下游輸出／多巴胺回饋中繼神經元的細胞專一驅動品系，並將其與電顯細胞類型建立可檢索對照？此外，跨數千顆果蠅腦的大規模共軛焦影像能揭示哪些連結體（僅 1–2 顆腦）無法偵測的形態個體化與錯位率？
- **重要性**：把 Aso et al. (2014a) 93 條 `split-GAL4` 擴張近九倍（新增 828 條 `split-GAL4` ＋ `split-LexA` 共 859 條，331 種細胞型），使蕈狀體非 PN 內部細胞覆蓋率達 >70%（62/87 型）、MBON 下游／DAN 上游中繼細胞達 ~10%，解決 `Gr64f-GAL4` 混雜腹部痛覺細胞的長期干擾，並以 169 顆腦揭露 `MBON08`/`MBON09` 的結構個體化。
- **發表當時的領域現狀（2025）**：果蠅成蟲與幼蟲連結體（Scheffer et al. 2020；Li et al. 2020；Dorkenwald et al. 2023；Winding et al. 2023）已繪出數千種連向 MBON 與 DAN 的中繼神經元；新一代 `ZpGAL4DBD`／`p65ADZp` 半驅動子庫（Dionne et al. 2018；Tirian & Dickson 2017）、MCFO 單細胞標記（Nern et al. 2015）、JRC2018 標準腦註冊與色深 MIP 搜尋（Otsuna et al. 2018；Bogovic et al. 2020）使高通量設計 `split-GAL4` 成為可能。

### 二、方法

```mermaid
flowchart TD
    A["GAL4 影像註解與重疊體素搜尋<br/>（早期體素重疊 + 後期 hemibrain v1.2.1）"] --> B["篩檢 >4,000 組 AD ∩ DBD 交集<br/>22 °C、60% 濕度、12:12 光暗"]
    B --> C["選出 1,183 條做高解析度共軛焦＋MCFO 單細胞標記<br/>（Zeiss LSM710/780/880；3–10 日齡，多為雌蠅＋至少 1 雄）"]
    C --> D["釋出 828 條實用 split-GAL4（355 條高專一）<br/>6,374 份樣本、28,376 張影像登錄 FlyLight"]
    D --> E["註冊至 JRC2018_unisex 標準腦<br/>Color depth MIP + VVD viewer 人工 3D 核對 hemibrain v1.2.1"]
    D --> F["行為篩檢（2–6 d 雌蠅，飢餓 40–48 h，0.2/0.4 mM ATR）<br/>四象限 627 nm 光遺傳氣味場（PA/EL 1:10000）＋氣浮球伸喙（624 nm）"]
    D --> G["34 條 split-GAL4 換 LexADBD 轉製 split-LexA<br/>（22/34 成功）＋ 1,241 半腦形態錯位與 MB083C 普查"]
```

- **篩檢與免疫染色**：果蠅飼養於 22 °C、60% 濕度。於 3–10 日齡取腦與腹神經索（多為雌蠅，每品系通常另檢至少 1 隻雄蠅），依 Janelia FlyLight 流程染色（抗 Brp `nc82` 標神經氈）並以 Zeiss LSM710/780/880 成像。全身洋菜切片（0.3 mm，Leica VT1000s）以 2% PFA 固定、Texas Red-X Phalloidin（1:50）染肌肉、抗 GFP（1:1,000）染表現，用於檢查腹部多樹突神經元。
- **LM-EM 配對與連結性分析**：共軛焦影像註冊至 `JRC2018_unisex` 標準腦，於 Janelia Workstation 以 color depth MIP 搜尋 `hemibrain v1.2.1` 骨架，再於 `VVD viewer` 3D 旋轉人工確認。作者明言「每半腦只標一顆細胞的品系配對信心高，標記多顆相似形態細胞的品系信心較低」。連結矩陣取自 [[e-neuprint]]（僅用右半腦，因左半腦連結不完整），門檻定為 MBON 下游 ≥ 10 突觸、DAN 上游 ≥ 5 突觸；神經傳導物質預測引自 Eckstein et al. (2023)（[[c-neurotransmitter-prediction]]）。
- **光遺傳行為與統計**：表現 `UAS-CsChrimson-mVenus@attP18` 之 2–6 日齡雌蠅餵食視黃醛（羽化前 0.2 mM、羽化後 0.4 mM ATR）並於 1% 洋菜飢餓 40–48 h。四象限光遺傳嗅覺場（[[e-olfactory-arena]]，627 nm LED；PA 與 EL 1:10,000 石蠟油稀釋，30 fps 錄影、Caltech FlyTracker 追蹤）執行聯結學習（3×20 s 4.3 µW/mm² → Test1 → 1×1 min 34.9 µW/mm² → Test2 → 2×1 min 34.9 µW/mm² → Test3）與無氣味活化（6 輪 10 s 紅光，量測 15 s 折返機率 `P return`、速度與曲率）。氣浮球伸喙（PE）以 624 nm LED 照光 1 s × 6 輪（`SS87269`/`SS88801` 用 11 µW/mm²、`empty-GAL4`〔`pBDPGal4`〕用 50 µW/mm²）並以 Animal Part Tracker 追蹤 5 個特徵點。統計於 GraphPad Prism 7.0（註：Appendix 1 寫 Prism 9）採 one-way ANOVA＋Dunnett 多重比較，**樣本數未經前導功效分析預先決定**。

### 三、結果（資料的組成與已知缺陷）

#### 3.1 總資源規模、涵蓋分布與 LM-EM 配對流程（圖 1、圖 3；摘要圖 2、4–6）

從逾 4,000 組交集篩出 1,183 條做 MCFO，最終釋出 **828 條 `split-GAL4`**（含 `split-LexA` 於補充檔 1 共列 **859 條**），涵蓋 **331 種細胞類型**（高專一非重複子集為 **355 條／319 型**）。各大類涵蓋如下表（依 Fig. 1E 重製）：

| 類別 | 釋出品系數 | 涵蓋細胞類型數 | 備註 |
|---|---:|---:|---|
| 感覺神經元（Sensory neurons） | 22 | 9 | 含糖味、風、溫濕度、痛覺 |
| 投射與局部神經元（Projection and local neurons） | 191 | 77 | 含 26/80 型 uPN 與 >22/110 型 mPN／非嗅覺 PN（Figs. 4–6） |
| 蕈狀體（Mushroom body） | 189 | 46 | 併入前作後覆蓋 62/87 非 PN 細胞型（>70%），含 `LHMB1`、`OA-VUMa2` |
| 側角（Lateral horn） | 14 | 15 | — |
| 上原腦（CRE, SMP, SIP, SLP） | 120 | 92 | 含 30/400 種「主要 MB 中繼神經元」（>100 突觸），如 `CRE011`、`SMP108` |
| 中央複合體／側副葉（CX/LAL） | 43 | 22 | — |
| 上行／下行神經元（Ascending/Descending） | 101 | — | 多數因 hemibrain 截斷未完成全細胞型配對 |
| 其他（Others） | 148 | 70 | 含意外發現具高專一性之品系（如雌蠅攻擊品系 `SS32237`） |
| **合計（高專一非重複子集）** | **828（355）** | **331（319）** | 補充檔 1 併計 `split-LexA` 共 859 條 |

> 依 Figure 1E 逐列重製並驗算：`22 + 191 + 189 + 14 + 120 + 43 + 101 + 148 = 828`、`9 + 77 + 46 + 15 + 92 + 22 + 70 = 331`，與原文總計完全相符。

在 MBON 下游（≥10 突觸）與 DAN 上游（≥5 突觸）中繼神經元方面（圖 3B–C），本集合覆蓋了單純 DAN 上游 98/887 型、雙向回饋 64/381 型、單純 MBON 下游 76/657 型（整體約 10%）；圖 2 另以 `SS45245` 配對至 `CRE011`（單顆／半腦，接收 9 型 MBON 逾 2,000 個輸入並輸出膽鹼訊號至多個 PAM 與 LAL）示範 LM-EM 流程，圖 4–6 則展示單嗅小球 PN（覆蓋 26 型）、多嗅小球 PN（>22 型）與溫濕度感覺／投射神經元（8 條感覺＋18 條 PN）。

![Figure 1：828 條 split-GAL4 篩檢流程、涵蓋分類表與各類代表表現圖譜](../../assets/shuai2025-fig1.jpg)

<small>圖片出處：Shuai, Sammons, Sterne et al. *eLife* 13: RP94168 (2025)，Figure 1。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11778931/)。</small>

> **原圖說（Figure 1，節錄）：** Generation and annotation of split-GAL4 lines. (A) In associative learning, flies adjust their behavioral responses to conditioned stimuli (CS)... (B) An image of a standard fly brain with a rendering of the mushroom bodies (MB) and the antennal lobes (AL). ... (C) A simplified diagram of the mushroom body circuit. ... (D) A summary of the workflow to generate split-GAL4 lines. (E) Coverage of the collection. ... (F) Examples of cell types covered by the collection. Expression patterns of CsChrimson-mVenus (green) are shown with neuropil counterstaining of Bruchpilot (Brp) with nc82 antibody (magenta). ...

**圖說中譯：** `split-GAL4` 品系之建置與註解。（A–C）聯結式學習與蕈狀體迴路示意。（D）篩檢流程（>4,000 組合 → ~800 穩定品系 → 6,374 樣本／28,376 影像 → >300 細胞型）。（E）涵蓋統計表。（F）各類代表影像（`CsChrimson-mVenus` 綠、Brp 洋紅）。

**解讀：** 比較圖 1E 的兩個總數立刻看出資源品質分層：釋出的 828 條裡有 **473 條（57.1%）屬於具脫靶或冗餘的輔助品系**，高專一非重複子集為 355 條（42.9%），而上行／下行 101 條因 hemibrain 未包含腹神經索而無細胞類型計數（標 `—`）。

![Figure 3：MBON 下游與 DAN 上游中繼神經元驅動品系及連結體涵蓋率](../../assets/shuai2025-fig3.jpg)

<small>圖片出處：Shuai, Sammons, Sterne et al. *eLife* 13: RP94168 (2025)，Figure 3。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11778931/)。</small>

> **原圖說（Figure 3）：** Drivers for MBON downstream and DAN upstream neurons. (A) Examples of confocal microscopy images of split-GAL4 lines (bottom) and their matching cell types in the hemibrain connectome (top). CsChrimson-mVenus (green); Brp (magenta). (B) The number of cell types that receive synaptic output from MBONs and supply synaptic input to DANs. Only cell types with connection (conn) over the indicated thresholds (i.e. more than 4 synapses for DAN upstream and more than 9 synapses for MBON downstream) were considered. The number of covered cell types are indicated in the brackets. (C) A scatter plot of MB interneuron cell types connected with DANs and MBONs. Cell types covered by Split-GAL4 lines are highlighted in red.

**圖說中譯：** MBON 下游與 DAN 上游中繼神經元驅動品系。（A）代表共軛焦影像與 hemibrain 對應骨架（比例尺 50 µm）。（B）達突觸門檻（DAN 上游 ≥5、MBON 下游 ≥10）之細胞型總數與覆蓋數（括號）。（C）各中繼細胞輸入／輸出突觸數散點圖（紅點為有品系覆蓋者）。

**解讀：** 圖 3C 顯示本集合已覆蓋數個極端高連結度樞紐（如 `CRE011`、`CRE042`、`SMP108`、`SMP026`），但若干高連結樞紐（如 `SMP114`、`LHCENT3`、`SIP087`）仍屬灰點（無驅動品系），提醒研究者目前對 MB 中繼網的遺傳涵蓋仍僅約一成（16.8% 雙向回饋型、11% 單向型）。

#### 3.2 拆解 `Gr64f-GAL4` 鎖定純淨糖獎賞替代品系 `SS87269`（圖 7、圖 8）

作者建構 `Gr64f-GAL4DBD` 與 55 條 GMR/VT AD 交集，得到 **16 條** `Gr64f-split-GAL4` 品系（圖 7A–D），將原本混雜口器、跗節、咽部（LSO）、嗅覺與腹部神經節的 [[e-gr64f-gal4]] 拆解清楚。行為測試（圖 8）顯示：
- **`SS87269`**（標記唇瓣＋跗節上行 `atGRN` 與節段型 `stGRN`，**不含咽部、嗅覺或腹部神經節**）：在 3×20 s、1×1 min 與 2×1 min 延長訓練均維持高且穩定的獎賞記憶（PI 穩居約 **0.72–0.75**，n = 15，圖 8E），且強烈誘發減速、伸喙（n = 4，圖 8I）與光熄後折返搜尋（`P return` 均值峰值約 **0.28**，n = 20，圖 8F），連 180 輪無氣味重複光活化仍維持穩定折返（補充圖 8-FS3）。
- **`SS88801`**（僅標 `stGRN`，n = 8）與 **`SS88776`**（唇瓣＋`stGRN`，n = 4）：皆可建立獎賞記憶與伸喙減速，但 `SS88801` 不誘發顯著折返搜尋（圖 8F）。
- **`SS87278`**（n = 9）與 **`SS87279`**（n = 11，標記投射至腹部神經節與體壁之多樹突痛覺神經元，圖 7J, O–P）：活化反而加速、壓低折返機率、使試間期越走越慢（圖 8G，與原 `Gr64f-GAL4` 類似），延長訓練後配對記憶甚至轉負（嫌惡，圖 8E）。

![Figure 7：Gr64f-split-GAL4 與新味覺半驅動子建置及七條代表品系解剖拆解](../../assets/shuai2025-fig7.jpg)

<small>圖片出處：Shuai, Sammons, Sterne et al. *eLife* 13: RP94168 (2025)，Figure 7。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11778931/)。</small>

> **原圖說（Figure 7，節錄）：** Driver lines for gustatory sensory neurons. (A) A summary of new transgenic lines generated by this study. ... (B) Schematic of the screening strategy used here to subdivide the Gr64f-DBD pattern by intersecting it with GMR and VT AD lines. (C–D) Sensory neuron projection types and summary of 6 Gr64f split-GAL4 lines. (E–G) SS87269 in brain/VNC, labellum, tarsi. (H) SS87272 in LSO. (I) SS88801 in tarsi. (J) SS87278 in abdominal body wall. (K–Q) Expression patterns in GNG and VNC. All scale bars are 50 µm.

**圖說中譯：** 味覺感覺神經元驅動品系。（A–D）新轉殖品系總表、`Gr64f-DBD` 與 55 條 AD 篩選策略及代表品系解剖分布（註：原圖說寫「6 條」，實圖 D 與 E, K–P 共列 **7 條**，含 `SS88803`）。（E–Q）`SS87269`、`SS87272`、`SS88801`、`SS87278` 等於腦、口器、跗節、腹部體壁與腹神經索之表現（比例尺 50 µm）。

**解讀：** 圖 7J 與 7O–Q 提供了極強的解剖解釋，說明為何傳統 `Gr64f-GAL4`（圖 8G）在重複光活化時會出現移動力逐漸下降——它同時活化了與苦味 `Gr66a-GAL4` 投射相似的腹部體壁傷害感覺神經元。

![Figure 8：六條 Gr64f-split-GAL4 品系之光遺傳學習、折返搜尋、速度與伸喙行為表徵](../../assets/shuai2025-fig8.jpg)

<small>圖片出處：Shuai, Sammons, Sterne et al. *eLife* 13: RP94168 (2025)，Figure 8。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11778931/)。</small>

> **原圖說（Figure 8，節錄）：** Behaviors with Gr64f-split-GAL4 lines. (A) Optogenetic olfactory arena (627 nm red LEDs). (B) Training and testing protocol (3x20s at 4.3 µW/mm2, 1x1 min and 2x1 min at 34.9 µW/mm2; PA and EL). (C) Activation protocol without odor (10 s LED × 6). (D) Summary diagram of Gr64f-GAL4 and 6 Gr64f-split-GAL4s. (E) Associative memory scores (mean ± SEM, n = 4–15 groups). (F) Kinematic parameters (P return, ΔSpeed, ΔCurvature; n = 12–25 groups; gray = Empty-split-GAL4 n = 22). (G) Average walking speed across 6 trials. (H–I) Tethered fly proboscis extension (624 nm LED 1 s × 6; 11 µW/mm2 for SS87269 n = 4 and SS88801 n = 3; 50 µW/mm2 for empty Gal4 n = 4).

**圖說中譯：** `Gr64f-split-GAL4` 品系之行為表徵。（A–C）光遺傳氣味場與實驗流程。（D–E）六條細分品系表現示意與聯結記憶分數（n = 4–15 組）。（F–G）折返機率、速度變化、曲率變化與 6 輪試間速度（n = 12–25 組，灰線為 `empty-split-GAL4` n = 22）。（H–I）氣浮球伸喙量測（`SS87269` n = 4、`SS88801` n = 3、`empty-GAL4` n = 4）。

**解讀：** 兩項細節須留意：(1) 圖 8E/F/G/I **全部主圖均無任何統計顯著標記或 *p* 值**（統計檢定推至未附之補充圖 8-FS2），且圖 8E 中 `SS88776` 僅 `n = 4` 組、圖 8I 伸喙僅 `n = 3–4` 隻；(2) 圖 8I 對照組 `empty-GAL4`（`pBDPGal4`，與圖 8F 的 `empty-split-GAL4` 不同）使用的紅光強度（50 µW/mm²）約為實驗組（11 µW/mm²）的 4.5 倍，雖有利於排除高光強假陽性，但兩組條件並非對等。

#### 3.3 痛覺上行神經元行為篩檢（圖 9）

在四象限光偏好場篩檢 **581 條** `split-GAL4`（含本篇 342 條）中，鎖定避光最強的 **`SS01159`**（n = 8 組 vs `empty-GAL4` n = 15 組，圖 9A–B），光活化立即引發典型傷害逃避表型：移速飆升（ΔSpeed 約 +12 mm/s，圖 9C）、遇光邊界急轉（圖 9D）、後退與跳躍。作者據 `SS01159` 的 MCFO 單細胞形態進而建置約 **100 條**上行神經元品系（圖 9E，含 `SS32217` 對應 `TPN1`）。

![Figure 9：581 條品系光偏好篩檢鎖定痛覺上行品系 SS01159 與上行神經元品系範例](../../assets/shuai2025-fig9.jpg)

<small>圖片出處：Shuai, Sammons, Sterne et al. *eLife* 13: RP94168 (2025)，Figure 9。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11778931/)。</small>

> **原圖說（Figure 9，節錄）：** Examples of covered ascending neurons. (A) Activation preference screen of 581 split-GAL4 lines (342 lines from this study). SS01159 (blue arrow) showed strong avoidance. (B) Time course of preference to red LED quadrants (SS01159 n = 8, empty Gal4 n = 15 groups). (C) Mean normalized movement speed at LED onset. (D) Mean cumulative turning angles in 5 frames (167 ms) at LED boundary. (E) Examples of split-GAL4 lines for ascending neurons (scale bar 100 µm).

**圖說中譯：** 上行神經元品系範例。（A–D）581 條品系光偏好篩檢與 `SS01159`（n = 8）對 `empty Gal4`（n = 15）之避光時間曲線、速度飆升與邊界轉角。（E）10 條上行神經元代表影像（比例尺 100 µm）。

**解讀：** 本圖僅展示光避開與急性運動表型，並未測試 `SS01159` 能否作為嫌惡 US 在氣味制約中寫入記憶；且圖 9E 多數上行品系因 hemibrain 缺乏腹神經索而無 EM 細胞型名稱（僅列 BodyId 或留白）。

#### 3.4 大規模形態刻板性普查與 `MBON08`/`MBON09` 個體化與左右不對稱（圖 10、圖 11）

在 **1,241 個半腦**（14 類 MBON ＋ [[e-dpm-neuron]]，圖 10E）中，整體樹突與軸突錯位率分別為 **3.14%** 與 **0.97%**，但各型差異懸殊：`MBON07` 樹突伸出 α1 葉外達 **22.9%**（n = 105）、`MBON22`（萼部）達 **17.9%**（n = 56）、`MBON01` 軸突錯位達 **12.5%**（n = 16）、`MB-DPM` 有 **8.3%**（4/48）細胞數異常（第二顆 DPM）與 **4.2%**（2/48）樹突／軸突伸入萼部錯位（圖 10B、E）；而 `MBON03, 05, 06, 12, 18, 19` 均為 0%。

相較於罕見錯位，`MB083C` 標記的 `MBON08`/`MBON09`（169 顆腦＝338 半腦，每半腦固定 2 顆，57 雄＋112 雌）呈現高頻結構個體化（圖 11）：全部 169 顆腦雙側皆有 β′1 樹突（表示每半腦至少 1 顆為 `MBON09-γ3β′1`），另一顆則可能是 `MBON09` 或僅支配雙側 γ3 的 `MBON08-γ3`。MCFO 共檢出 **21 顆 `MBON08`**（左 8、右 13）與 **188 顆 `MBON09`**（總計 209 顆，10.0%）；在 71 個雙色同時顯影半腦中，52 個為兩顆 `MBON09`、19 個為一顆 `MBON08`＋一顆 `MBON09`，**從未見過同半腦兩顆 `MBON08` 或雙側皆有 `MBON08`**。依獨立機率模型估算約 **65%** 果蠅具四顆 `MBON09`、約 **35%** 至少具一顆 `MBON08`（多為單側不對稱，圖 11I–J）。

![Figure 10：1,241 個半腦之蕈狀體神經元形態錯位範例與總表](../../assets/shuai2025-fig10.jpg)

<small>圖片出處：Shuai, Sammons, Sterne et al. *eLife* 13: RP94168 (2025)，Figure 10。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11778931/)。</small>

> **原圖說（Figure 10，節錄）：** Stereotypy and erroneous projections. (A) V_l2PN from both hemispheres send axonal projections to the right hemisphere in an atypical case. (B) Two MB-DPM neurons in one hemisphere extending into the calyx. (C) MBON-α1 with additional arborizations in the ellipsoid body. (D) MBON-α3 soma variability and extra axonal branch. (E) Table summarizing normal and erroneous projections of MBONs and MB-DPM (1241 hemispheres). Scale bar 50 µm.

**圖說中譯：** 刻板性與錯誤投射。（A–D）`V_l2PN` 跨中線、雙 `MB-DPM`、`MBON-α1` 伸入橢球體與 `MBON-α3` 胞體位置變異範例。（E）15 類 MB 細胞共 1,241 半腦之錯位統計表。

**解讀：** 本庫驗算圖 10E 各列 `N hemisphere` 加總確為 **1,241**，並同時抓出兩項細節：(1) **軸突錯位總數與圖 11B 矛盾**：逐列還原全表軸突錯位半腦數，唯有將 `MBON08/09` 計為 **2 個半腦**（`2/338 = 0.59% ≈ 0.6%`），全表總計才等於 `12 / 1,241 = 0.967% ≈ 0.97%`（若僅計 1 半腦則為 `0.89%`）；但正文 p. 15 與圖 11B 僅標示單一腦中單側半腦異常投射且註 `n = 1`，兩處數字並不相容；(2) 表中將希臘字母 `γ` 全印成大寫 `Y`（`Y5`、`Y3` 等），且 `MBON22` 欄誤拼 `dendriets`。

![Figure 11：MB083C 標記之 MBON08 與 MBON09 個體化、左右不對稱與性別統計表](../../assets/shuai2025-fig11.jpg)

<small>圖片出處：Shuai, Sammons, Sterne et al. *eLife* 13: RP94168 (2025)，Figure 11。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11778931/)。</small>

> **原圖說（Figure 11，節錄）：** Individuality and asymmetry of MBON08 and MBON09. (A) Typical image of two MBONs in MB083C (n=168). (B) Abnormal axonal projection observed in one of 169 samples. (C, D) MCFO images of MB083C from different flies show that the two cells can either be both MBON09-γ3β'1 (C) or one MBON09-γ3β'1 and one MBON08-γ3 (D). (E–H) MCFO image and diagrams of one MBON08 and two MBON09 in the same brain. (I) Summary table for observation of MBON08 and MBON09 in male and female brains. (J) All possible variations of 4 MBONs and estimated probability.

**圖說中譯：** `MBON08` 與 `MBON09` 的個體化與不對稱性。（A–B）168 例典型與 1 例異常。（C–D）MCFO 顯示兩顆皆為 `MBON09` 或一顆 `MBON09` 加一顆 `MBON08`。（E–H）同腦 1 顆 `MBON08` 與 2 顆 `MBON09` 切面與示意。（I）雌雄計數表。（J）4 顆細胞 9 種組合之估算機率。

**解讀：** 本庫逐格檢視圖 11 抓出**三項原文未揭露的關鍵發現**：
1. **數值上逾兩倍的性別比例差異未經檢定或討論**：圖 11I 明列雌蠅 `MBON08` 為 7/109（**6.4%**，`P(≥1 MBON08) = 23%`），雄蠅為 14/100（**14.0%**，`P(≥1 MBON08) = 45%`），數值上為 2.19 倍；本庫以雙尾 Fisher 精確檢定補算（列聯表 `[[7, 102], [14, 86]]`）得 ***p* = 0.1052**（未達統計顯著，※ 推論），正文僅合併報導「10.0%／35%」，未討論亦未檢定性別差異。
2. **圖 11C 與 11D 的影像標籤與圖說互相對調**：圖說寫 `(C)` 為兩顆 `MBON09`、`(D)` 為一顆 `MBON09`＋一顆 `MBON08`，但原圖上 **`C` 格明確標著 `MBON08-γ3` 與 `MBON09-γ3β′1`，`D` 格標著兩顆 `MBON09-γ3β′1`**，兩者完全顛倒。
3. **圖 11J 獨立二項模型與生物限制存在張力**：圖 11J 以每顆細胞獨立 `p = 21/209` 計算 9 種組合機率（單側 `08/08` 四列合計 **2.00%**、含雙側 `08/08` 合計 **2.01%**，雙側 `08/09 + 08/09` 佔 3.27%），但實際 169 顆腦與 MCFO 均未見 `08/08` 或雙側皆有 `08`，顯示四顆細胞命運可能存在側間抑制或非獨立發育限制（而非單純獨立擲幣）。

#### 3.5 `split-GAL4` 轉換為 `split-LexA`（圖 12）

作者建構逾 20 條 `LexADBD` 並測試 **34 組**常用 `split-GAL4 → split-LexA` 轉換，其中 **22 組（64.7%）**表現圖譜與原品系高度相似（圖 12 展示 `MB112C→SL86058`、`MB077B→SL86045`、`MB011B→SL86063`、`MB210B→SL86046`、`MB310C→SL86055`、`MB043C→SL86059`）；其餘 12 組失敗主因為表現過弱／隨機或出現非預期交集。

![Figure 12：六組常用蕈狀體 split-GAL4 轉換為 split-LexA 之對照影像](../../assets/shuai2025-fig12.jpg)

<small>圖片出處：Shuai, Sammons, Sterne et al. *eLife* 13: RP94168 (2025)，Figure 12。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11778931/)。</small>

> **原圖說（Figure 12，節錄）：** Examples of split-LexA conversion. Split-LexA shares the same enhancers with split-GAL4 but with the Gal4DBD replaced by LexADBD. Among 34 conversions tested, 22 were successful... The remaining 12 had weak/no expression or showed unintended intersectional patterns.

**圖說中譯：** `split-LexA` 轉換範例。34 組轉換測試中 22 組成功、12 組因表現過弱／無表現或非預期交集而失敗（比例尺 50 µm）。

**解讀：** 22/34（64.7%）的成功率與「弱表現／隨機漏標」失敗模式，為本庫使用者提供具體預警：將既有 `split-GAL4` 換成 `split-LexA` 後不可假設表現強度與涵蓋細胞完全等同（例如圖 12 中 `MB210B` 標 MBON01/03/04，其轉換版 `SL86046` 僅穩標 MBON01 並括註弱標 `(MBON04)`、`MB043C` 的 `(PAM10)` 在 `SL86059` 亦消失）。

### 四、討論

1. **從「直接刺激 DAN」推進至「刺激感覺輸入」的實驗邏輯**：作者指出過去常直接光活化 DAN 作為 US（如 [[s-aso-2016-dan-cell-type-rules]]），但那會繞過自然 US 前處理與 MBON→DAN 回饋調控；`SS87269`（純甜味）與 `SS01159`（推定痛覺上行）讓研究者能在感覺入口啟動自然化的獎賞／懲罰迴路，更適合研究記憶更新與消退（[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]）。
2. **`MBON08`/`MBON09` 不對稱與行為個體化的連結**：由於 hemibrain 與 FAFB 兩份電顯腦皆剛好沒有 `MBON08`，若無本篇 169 顆腦的光顯普查，此高頻左右不對稱會完全被忽略；作者推測 `MBON08`/`MBON09` 的不對稱組成可能驅動轉彎慣用邊與個別學習差異（呼應 [[s-manna-2026-learning-individuality]] 與 [[t-stereotypy-to-individualization]]）。

### 五、問題與限制（用這份資料做什麼分析會出錯）

1. **論文自陳的資源限制**：(a) 828 條中僅 355 條（42.9%）為高專一非重複品系，其餘含脫靶表現、不宜直接用於行為因果推論；(b) 標記多顆細胞的品系 LM-EM 配對信心較低；(c) 約 100 條上行品系因 hemibrain 截斷而無法完成完整 EM 細胞型配對，且連結分析僅用右半腦；(d) 篩檢以雌蠅為主，已知部分品系（如 `SS48900`）具性別二態性但未系統篩查；(e) 罕見錯位無法排除高量膜表現報告蛋白誘發的發育偽影；(f) `split-LexA` 轉換僅 22/34 成功，其餘過弱或變異。
2. **本庫稽核——全部 7 份補充檔與 30 張補充圖未附於本機 PDF**：品系基因型總表（Supplementary file 1）、EM 連結矩陣（file 3）、性別與報告蛋白中繼資料（file 7）及圖 8 統計檢定（Fig. 8-FS2）均無法在本機直接查核。
3. **本庫稽核——行為實驗統計標示與光強對照缺口**：圖 8 主圖（E–G, I）與圖 9（B–D）全無統計星號或 *p* 值；圖 8E 的 `SS88776` 僅 `n = 4` 組、圖 8I 伸喙僅 `n = 3–4` 隻；圖 8I `empty-GAL4` 光強（50 µW/mm²）為實驗組（11 µW/mm²）之 4.5 倍；`SS01159` 未測嫌惡學習 US 替代能力。
4. **本庫稽核——圖 11 性別比例未檢定且機率模型未納入側間排除**：圖 11I 雄蠅 `MBON08` 數值比例高於雌蠅逾兩倍（14.0% vs 6.4%，雙尾 Fisher *p* = 0.1052 未達顯著），正文完全未討論或檢定；圖 11J 以獨立二項模型估算機率（含 `08/08` 合計 2.01% 與雙側 `08/09` 3.27%），與實際 0 例存在張力。
5. **本庫稽核——單篇自身不一致與細部瑕疵（共 12 項）**：
   - (a) **圖 11C 與 11D 影像標籤與圖說完全對調**（圖說稱 C 為雙 MBON09、D 為 MBON08+09，實圖相反）；
   - (b) **圖 10E `MBON08/09` 軸突錯位 `0.6%` 與圖 11B 單側 `n = 1` 矛盾**（唯有計為 2 半腦＝2/338 才吻合全表總軸突錯位率 12/1,241＝0.97%，但圖 11B 僅單側異常）；
   - (c) **圖 7D 圖說與實圖品系數不符**：圖說稱列出 6 條 `Gr64f-split-GAL4`，實圖 D 與 E, K–P 共列 **7 條**（多出 `SS88803`）；
   - (d) **`SMP108` 品系編號前後不一**：圖 3A 標為 `SS67221`，Methods p. 21 印為 `SS67721`；
   - (e) **Methods p. 20 資料庫釋出名稱誤植**：寫 `under ‘Scaplen et al., 2021’ release`（疑複製殘留）；
   - (f) **GraphPad Prism 版本前後不一**：Methods p. 21 寫 `Prism 7.0`，Appendix 1（p. 33）寫 `Prism 9`；
   - (g) **嗅覺場紅光波長微差**：Methods p. 20 與 Fig. 8A 寫 `627 nm`，Videos 1/2/5 寫 `625 nm`；
   - (h) **Methods p. 21–22 基因型表兩處圖號誤植**：將 `Figure 8E–G` 印成 `Figures 2`、將 `Figure 11A–B / FS1` 印成 `Figures 1`；
   - (i) 正文 p. 11 交叉引用亂碼：`Figure 8, Figure 8—figure supplement 2Figure 8F, Figure 8—figure supplement 2A`；
   - (j) 正文 p. 14 缺年份引用：`(Linneweber)`；
   - (k) 多處拼字瑕疵：p. 9 `largley`、p. 21 `hemishere`、圖 10E `dendriets` 且將 `γ` 印為 `Y`；
   - (l) 頁尾 running head 仍印 `eLife 2024;13:RP94168`（正式版發表於 2025-01-29）。

### 六、未來

**論文自陳的方向**：利用本集合搭配 [[e-hemibrain]]／[[e-flywire]] 系統解析 MBON 下游運動轉換、DAN 上游強化訊號與感覺入口（`SS87269`、`SS01159`）在複雜記憶更新中的功能；比較唇瓣與跗節甜味輸入（`SS87269` vs `SS88801`）為何在局部搜尋行為上分道揚鑣。

**本庫關注的後續**：本篇直接充實 [[t-stereotypy-to-individualization]]（把 MBON 個體化從 [[s-hige-2015-individualized-mbon-tuning]] 的經驗驅動功能個體化，延伸到 `MBON08`/`MBON09` 的發育期結構左右不對稱）與 [[e-gr64f-gal4]]（解釋舊品系腹部痛覺混雜的來源，為先前用 `Gr64f-GAL4` 做光遺傳糖替代的研究提供回頭檢驗的尺規）。

**尚未被回答的**：(1) 單側具 `MBON08`（約 35% 個體）的果蠅在轉彎慣用邊或嫌惡／獎賞學習表現上，是否真的系統性異於四顆全 `MBON09` 的個體？(2) 雄蠅 `MBON08` 出現率高於雌蠅逾兩倍（14.0% vs 6.4%）是否具生殖行為或生理意義？(3) 痛覺上行品系 `SS01159` 能否在嗅覺制約中取代電擊 US 寫入記憶？

---

## 相關

- [[numbers]] — 登記 828 條品系分類涵蓋、1,241 半腦錯位率、`MBON08`/`MBON09` 雌雄計數與 22/34 `split-LexA` 轉換率
- 主題：[[t-stereotypy-to-individualization]]、[[t-mbon-to-action]]、[[t-mbon-dan-feedback]]
- 概念：[[c-us-substitution]]、[[c-neurotransmitter-prediction]]、[[c-performance-index]]
- 實體：[[e-split-gal4]]、[[e-gr64f-gal4]]、[[e-hemibrain]]、[[e-neuprint]]、[[e-flywire]]、[[e-olfactory-arena]]、[[e-cschrimson]]、[[e-dpm-neuron]]、[[e-mb112c]]、[[e-mb011b]]、[[e-mb310c]]、[[e-mb043c]]
- 相關來源：[[s-aso-2014-mb-architecture]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-aso-2023-upwind-neurons]]、[[s-yamada-2023-second-order-conditioning]]、[[s-hige-2015-individualized-mbon-tuning]]、[[s-manna-2026-learning-individuality]]
- 待開頁面：`e-ss87269`、`e-ss01159`、`e-cre011`、`e-mbon08-mbon09`

## 出處

Shuai, Y., Sammons, M., Sterne, G. R., Hibbard, K. L., Yang, H., Yang, C.-P., Managan, C., Siwanowicz, I., Lee, T., Rubin, G. M., Turner, G. C., & Aso, Y. (2025). Driver lines for studying associative learning in *Drosophila*. *eLife*, 13, RP94168. https://doi.org/10.7554/eLife.94168

> 圖片版權：本頁八張圖（Figures 1, 3, 7, 8, 9, 10, 11, 12）均依 CC BY 4.0 開放取用授權重製自原文（© Shuai et al.），全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC11778931/ 免費閱讀。
