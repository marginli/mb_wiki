---
title: "The E-Protein Daughterless Regulates Olfactory Learning of Adult Drosophila melanogaster"
citation: "eNeuro 13(1), ENEURO.0051-25.2025 (2026). doi: 10.1523/ENEURO.0051-25.2025 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12834652/)"
created: 2026-12-26
updated: 2026-12-26
tags: [source, active, mb-learning]
confidence: medium
---
<!-- 本機 PDF：papers/2026-The%20E-Protein%20Daughterless%20Regulates%20Olfactory%20Learning%20of%20Adult%20Drosophila%20melanogaster.pdf -->

# The E-Protein Daughterless Regulates Olfactory Learning of Adult *Drosophila melanogaster*

**E 蛋白 Daughterless 調控成蟲黑腹果蠅的嗅覺學習**

| 欄位 | 內容 |
|---|---|
| 出處 | eNeuro 13(1), ENEURO.0051-25.2025 (2026). doi: 10.1523/ENEURO.0051-25.2025 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12834652/) |
| 日期 | 刊期 2026 年 1 月（收稿 2025-01-28・修訂 2025-12-10・接受 2025-12-11） |
| 通訊作者 | Laura Tamberg（laura.tamberg@taltech.ee）、Tõnis Timmusk（tonis.timmusk@taltech.ee） |
| 作者 | 共 7 人：Laura Tamberg（共同第一）、Carl Sander Kiir（共同第一）、Jürgen Tuvikene、Käthy Rannaste、Mari Palgi、Indrek Koppel、Tõnis Timmusk |
| 機構 | Department of Chemistry and Biotechnology, Tallinn University of Technology（愛沙尼亞塔林理工大學）；Protobios LLC |
| 資料庫 | GEO：`GSE279158`（RNA-seq）、`GSE279107`（ChIP-seq） |
| 補充資料 | Extended Data Figures 1-1、3-1 至 3-4、4-1 至 4-3、5-1（線上延伸資料表與圖，**本庫未下載**） |
| 編輯／審查 | 非具名審查制（*eNeuro* 未公開編輯與審查人姓名） |

> **本庫註記：** **本篇為 CC BY 4.0 開放取用**（Copyright © 2026 Tamberg et al., Creative Commons Attribution 4.0 International license），圖片與 PDF 可自由使用與散布，依本庫政策不將 PDF 納入 git，每張圖下方標明出處與授權。`confidence: medium`，原因為關鍵行為驗證存在三項重大限制（成蟲期專一抑制未達顯著、`nSyb > da^RNAi` 喪失 OCT 嗅覺、全篇行為缺少 `UAS/+` 單親本對照與蕈狀體專一操弄）。

---

## 為什麼重要

人類神經發育障礙「皮特—霍普金斯症候群（Pitt–Hopkins syndrome, PTHS）」由第一類 bHLH 轉錄因子 `TCF4` 突變引起，而 `TCF4` 的常見變異也與思覺失調症高度相關。果蠅體內唯一的哺乳類 E 蛋白（`TCF4`/`TCF3`/`TCF12`）同源基因是 **Daughterless（Da）**。過去學界對 `Da` 的認識幾乎全集中在胚胎與幼蟲的神經系統發育；同一團隊在 2020 年雖曾證明幼蟲蕈狀體敲低 `da` 會損害幼蟲糖獎賞學習，但 `Da` 在成蟲大腦裡結合哪些 DNA 位點、調控哪些基因網路、又如何影響成蟲學習，始終缺乏全基因體層級的實證。

本篇結合四套實驗：首先在 1–3 日齡成蟲頭部進行 `3xFLAG-Da` 染色質免疫沉澱定序（ChIP-seq），找出 **2,553** 個顯著結合峰（對應 **2,126** 個基因），約 **75%** 落在轉錄起始點（TSS）1 kb 以內，且最偏好 `CAGCTG`（勝算比 OR = 4.35）等 E-box 序列（圖 1）。接著以泛神經元驅動子 `elav^C155-Gal4` 過度表現（OE）負向調控蛋白 `Extramacrochaete（Emc）`（`EmcOE`，`>` 符號代表左邊開關驅動右邊基因）抑制 Da 轉錄活性（以自製 `12xE-box-min-luc` 活體冷光報告子驗證活性下降近半，`p = 0.0013`，圖 2），對 0–24 小時成蟲大腦進行 RNA-seq，找出 **772** 個差異表現基因（266 上調、506 下調，圖 3），其中上調基因富含行為、學習記憶與突觸傳導（含 `5-HT1A`、`Tbh`、`brp`、`unc-13`、`Vmat` 等本庫核心基因），下調基因則集中於轉譯與代謝；ChIP-seq 與 RNA-seq 交集鎖定 **124** 個直接標靶（36 上調、88 下調，圖 4），直接指向神經軸突導引、代謝與核糖體轉譯。

然而，進入行為（配對 3-辛醇 OCT 與 4-甲基環己醇 MCH 兩種氣味的 2 M 蔗糖獎賞 T 迷宮學習）與蛋白質合成驗證後，本篇給出了極具啟發性、卻也遠比標題保守的結果：雖然持續性泛神經元過度表現 Emc（`elav^C155 > emc`，中位數表現指數 PI ~0 vs 對照 ~0.3，`p = 0.00323`）與敲低 Da（`nSyb > da^RNAi`，`p = 0.0327`）都顯著損害成蟲獎賞學習（圖 5），但 **(1) `nSyb > da^RNAi` 同時喪失對測試氣味之一 3-辛醇（OCT）的基礎嗅覺迴避（`p = 0.0357`）**；**(2) 用溫控抑制開關 `ts-Gal80` 限制在羽化後 24 小時才誘導 `EmcOE` 並未顯著損害學習（`p = 0.175`，圖 6）**，作者因此自承 Da 對成蟲學習的需求「早在發育期即起作用」；**(3) 離體嘌呤黴素標記（puromycin）顯示 `EmcOE` 不改變全腦整體轉譯速率，反而是過量表現 Da（`DaOE`）使整體轉譯下降約 20%（圖 7）**。對本庫而言，本篇補上轉錄因子 `Da` 連結 `mb-development` 與成蟲獎賞學習（[[c-appetitive-memory]]）的轉錄體資源，但標題「調控成蟲嗅覺學習」實則混雜了發育期效應。

---

## 論文摘要（原文與中譯）

> Daughterless (Da), the *Drosophila melanogaster* homolog of mammalian E-protein transcription factor 4 (TCF4), is well studied in fruit fly embryonic development but its functions in adult nervous system are poorly understood. Mutations in human TCF4 gene lead to intellectual disabilities such as Pitt–Hopkins syndrome and TCF4 has also been linked to schizophrenia. Here, to explore the roles of Da in the *Drosophila* mature brain, we map Da DNA binding sites and study the transcriptomics of the brains where Da function is inhibited by pan-neuronal Extramacrohaete (Emc) overexpression, in both male and female *Drosophila*. Our transcriptome analyses reveal that in the adult brain Da regulates the expression of genes involved in behavior, memory, synaptic signaling, protein translation, and metabolic processes. Moreover, combining the RNA sequencing data with Da ChIP sequencing results indicates that genes associated with neuronal projection guidance, metabolism, and translation are direct targets of Da. In addition, we validate the involvement of Da in memory formation. Overall, our results provide valuable information about the functions of Da in the adult brain and aid in better understanding the mechanisms of TCF4-related disorders.

**中譯**（本節為忠實翻譯，非自撰內容）：

Daughterless（Da）是哺乳類 E 蛋白轉錄因子 4（TCF4）在黑腹果蠅中的同源蛋白，其在果蠅胚胎發育中的研究相當充分，但在成蟲神經系統中的功能卻鮮為人知。人類 TCF4 基因突變會導致如皮特—霍普金斯症候群等智能障礙，且 TCF4 也與思覺失調症有關。在此，為了探索 Da 在果蠅成熟大腦中的角色，我們定位了 Da 的 DNA 結合位點，並研究在雌雄果蠅中以泛神經元過度表現 Extramacrochaete（Emc，原文摘要拼作 Extramacrohaete）抑制 Da 功能後的大腦轉錄體。我們的轉錄體分析揭示，在成蟲大腦中 Da 調控參與行為、記憶、突觸訊號傳遞、蛋白質轉譯與代謝過程的基因表現。此外，將 RNA 定序資料與 Da ChIP 定序結果結合，指出與神經元投射導引、代謝與轉譯相關的基因是 Da 的直接標靶。我們也驗證了 Da 參與記憶形成。整體而言，我們的結果提供了關於 Da 在成蟲大腦中功能的寶貴資訊，有助於更深入了解 TCF4 相關疾病的機制。

---

## 科普文

如果把大腦比喻成一座運作中的大型工廠，負責下達「該生產哪些零件」指令的總管就是「轉錄因子（transcription factor）」——它們會直接貼到 DNA 上，打開或關掉成百上千個基因。在人類身上，有一位名為 `TCF4` 的轉錄因子總管一旦突變，就會導致嚴重的智能障礙「皮特—霍普金斯症候群」，也與思覺失調症有關；果蠅體內對應的同源總管叫做 **Daughterless（Da）**。過去科學家早就知道 Da 在果蠅胚胎與幼蟲階段負責「蓋工廠（神經系統發育）」，但等果蠅長大成蟲後，這位總管在大腦裡還在管哪些基因、又是不是直接參與成蟲的學習記憶，一直沒有系統性的答案。

愛沙尼亞塔林理工大學團隊在 2026 年這篇研究裡，先用兩張「全基因體地圖」掃描了成蟲果蠅大腦。第一張地圖（ChIP-seq）找出 Da 蛋白在成蟲頭部直接貼在 DNA 哪裡：結果鎖定 **2,553** 個結合位點、涵蓋 **2,126** 個基因，其中高達七成五都落在距離基因起點不到一千個鹼基對（< 1 kb）的啟動子區，且最愛抓住名為 `CAGCTG` 的六字母 DNA 密碼。第二張地圖（RNA-seq）則是在全腦神經元裡大量製造（過度表現，簡稱 OE）Da 的天然抑制蛋白 **Emc**（把 Da 綁住、讓它無法貼上 DNA；作者先用發冷光的螢火蟲酵素報告子確認這招確實把 Da 活性壓低了將近一半），看看哪些基因的產量跟著變動：結果有 **266** 個基因上升（不少與學習、行為和突觸傳導有關，包括血清素受體 `5-HT1A`、昆蟲獎賞／喚醒類調節物質章魚胺的合成酵素 `Tbh` 與突觸支架蛋白 `brp`）、**506** 個基因下降（集中在蛋白質合成工廠「核糖體」與醣類代謝）。把兩張地圖疊在一起，共有 **124** 個基因既被 Da 直接抓住、又在抑制 Da 後改變產量，顯示 Da 直接管轄神經軸突導引、細胞代謝與蛋白質轉譯。

既然基因清單裡滿滿都是學習與突觸基因，壓低 Da 真的會讓成蟲果蠅變笨嗎？作者用「氣味配糖」的 T 迷宮測驗驗證：把 1 日齡果蠅餓 16 小時後，讓牠們輪流聞兩種不同氣味（3-辛醇 OCT 與 4-甲基環己醇 MCH），其中一種配沾過高濃度蔗糖（2 M）並晾乾的濾紙、另一種配沾過純水晾乾的濾紙，立刻測驗牠們往哪邊走，並計算範圍從 −1 到 +1 的表現指數（PI，0 代表像隨機亂猜、完全沒學會）。結果，從小到大在神經元裡過度表現 Emc 抑制 Da（`EmcOE`）的果蠅，學習分數從對照組約 0.3 掉到幾乎歸零（統計顯著，*p* = 0.00323），而且牠們對兩種氣味與蔗糖的基礎感覺都沒有顯著受損。作者又換另一種工具直接用 RNA 干擾技術（`da^RNAi`）把 Da 壓低，分數也跟著下降。**到這裡為止，看起來就像完美的「轉錄因子調控成蟲學習」故事——但接下來兩個實驗踩了關鍵的煞車。**

第一個煞車是嗅覺對照：用 `da^RNAi` 壓低 Da 的那組果蠅，其實連其中一種測試氣味（3-辛醇 OCT）都聞不出來（*p* = 0.0357），所以牠們學不會可能只是「鼻子失靈」而不是「腦袋記不住」。第二個煞車更致命：作者加上溫控抑制開關（`ts-Gal80`），讓果蠅在幼蟲與蛹期都正常發育，直到羽化成蟲後才升溫 24 小時打開 Emc 抑制 Da——結果成蟲的學習能力在統計上**沒有顯著變差**（*p* = 0.175；惟該組誘導時間僅 24 小時且 *emc* mRNA 只升高 1.5 倍，尚無法完全排除較長成蟲誘導的作用）。這代表前面看到的嚴重失憶，很可能是「發育期間大腦就沒蓋好」留下的後遺症，而非成蟲當下少了 Da 造成的。此外，作者用會嵌入新合成蛋白質當計數標籤的嘌呤黴素（puromycin）直接量測成蟲大腦的新蛋白質合成速率，發現抑制 Da（`EmcOE`）根本沒改變整體轉譯速度，反而是過量製造 Da（`DaOE`）讓整體轉譯掉了兩成——這與前面基因清單的預測方向正好相反。**讀這篇論文最要留心的，是別被標題誤導以為 Da 是成蟲當下學習的即時開關——它確實提供了珍貴的成蟲全腦基因調控地圖，但目前證據更支持「Da 早在發育期就替成蟲學習奠基」，而非只在成蟲期運作。**

---

## 專業文

### 一、概述

- **主要問題：** E 蛋白轉錄因子 Daughterless（Da，人類 `TCF4` 同源物）在果蠅成蟲成熟大腦中直接結合哪些基因座、調控哪些下游轉錄網路？抑制成蟲神經元 Da 活性是否影響成蟲嗅覺獎賞學習與全腦整體蛋白質轉譯速率？
- **重要性：** 釋出成蟲頭部 `3xFLAG-Da` ChIP-seq（`GSE279107`）與泛神經元 `EmcOE` 成蟲腦 RNA-seq（`GSE279158`）兩份公開資料集，建立自製 `12xCAGCTG E-box` 活體冷光報告品系，並以成蟲期 `ts-Gal80` 條件誘導與離體 puromycin 標記檢驗發育 vs 成蟲學習需求及轉譯速率。
- **發表當時的領域現狀（2026 年）：** `Da` 在胚胎神經發生、眼盤發育與剛毛發育已有數十年研究（Caudy et al. 1988；Bhattacharya & Baker 2011），且 Emc 透過異質二聚化抑制 Da（Ellis et al. 1990；Waddell et al. 2019）。在行為層面，D'Rozario et al. (2016) 顯示 Da/TCF4 透過抑制 Neurexin 限制幼蟲 NMJ 突觸分枝，Tamberg et al. (2020) 指出幼蟲蕈狀體敲低 `da` 損害幼蟲獎賞學習，而成蟲腦敲低 `da` 影響成蟲負趨地性，但成蟲腦內 Da 的全基因體直接標靶與成蟲學習測試尚屬空白。

### 二、方法

```mermaid
flowchart TD
    A["1–3 日齡 3xFLAG-Da vs white* 頭部<br/>（雌雄各半，n=2）anti-FLAG ChIP-seq<br/>75 bp SE → Bowtie2 → MACS2 → DiffBind"] --> D["整合分析（Fig. 4）<br/>ChIP log2FC≥1, FDR≤0.05<br/>∩ RNA-seq padj≤0.05, |log2FC|≥0.2"]
    B["0–24 h elavC155>emc vs elavC155/+ 腦<br/>（每重複 175 雄＋175 雌，n=4）RNA-seq<br/>2×150 bp PE → STAR → FeatureCounts → DESeq2"] --> D
    C["活體 12xCAGCTG-min-luc 冷光驗證<br/>0–24 h 腦（7 雄＋7 雌，n=4，paired t）"] --> B
    E["成蟲獎賞 T 迷宮學習（Malik & Hodge 2014）<br/>0–24 h 蠅（15–30 隻，雌雄各半）飢餓 16 h<br/>水＋氣味 2 min → 2 M 蔗糖＋氣味 2 min → 測 2 min<br/>elavC155>emc / nSyb>daRNAi / ts-Gal80 29 °C 24 h<br/>（n=12 學習，n=8 感官；Wilcoxon rank-sum）"] --> F["離體 5 µM Puromycin 標記 1 h<br/>3–4 h 齡腦（7 雄＋7 雌，n=4）<br/>Anti-Puromycin / Coomassie WB"]
```

- **品系與飼養：** 麥芽—粗粒小麥粉飼料、25 °C、60% RH、12:12 LD。核心品系：`UAS-emc`（FlyORF F001792）、`UAS-da^G`（BDSC 37291）、`elav^C155-Gal4`（BDSC 458）、`nSyb-Gal4`（BDSC 51941）、`UAS-da^RNAi`（VDRC KK105258）、`UAS-Dcr2`（BDSC 24644）、`ts-Gal80`（BDSC 7016）、`UAS-nlsGFP`（BDSC 4776）、`white*`（對照背景）、`3xFLAG-Da`（Tamberg 2020）、自製 `min-Luc` 與 `12xE-box-Luc`。**全篇無任何蕈狀體專一驅動品系**（如 `OK107`、`MB247`、`R13F02`）。
- **ChIP-seq 與 RNA-seq：** ChIP-seq 取 1–3 日齡成蟲整頭（雌雄各半，n = 2 重複），BDGP6.32 基因組，DiffBind 門檻 `log2FC ≥ 1`、`FDR ≤ 0.05`；E-box 富集以峰頂 ±50 bp 對比上下游位移 250 bp 對照區，logistic regression＋BH 校正。RNA-seq 取 0–24 h 齡手剖成蟲腦（每重複 175 雄＋175 雌，n = 4），DESeq2 門檻 `counts ≥ 20`、`padj ≤ 0.05`、`|log2FC| ≥ 0.2`；GO（clusterProfiler）與 ReactomePA 採客製背景、基因集大小 50–500。
- **成蟲獎賞嗅覺學習與對照：** 改編自 Malik & Hodge (2014)。0–24 h 齡成蠅（每批 15–30 隻，雌雄各半）於含濕海綿管飢餓 16 h（`ts-Gal80` 組羽化後移至 29 °C 或留 18 °C 飢餓 **24 h**）；T 迷宮依序給去離子水浸泡晾乾濾紙＋氣味 1（2 min）→ 休息 30 s → 2 M 蔗糖浸泡晾乾濾紙＋氣味 2（2 min）→ 休息 90 s → 雙臂測試 2 min（互惠訓練計 PI，見 [[c-performance-index]]）。氣味為 3-辛醇（OCT）與 4-甲基環己醇（MCH）（**方法節未列出氣味稀釋濃度**）。行為採雙尾 Wilcoxon rank-sum 檢定（學習 n = 12、感官對照 n = 8）。
- **離體轉譯速率量測：** 3–4 h 齡成蟲腦（7 雄＋7 雌）於含 5 µM puromycin 血淋巴樣培養液 25 °C 標記 1 h，以 anti-puromycin 西方墨點對 Coomassie 總蛋白正規化（n = 4，雙尾配對 t 檢定）。

### 三、結果

#### 3.1 成蟲頭部 `3xFLAG-Da` ChIP-seq 鎖定啟動子區與 `CAGCTG` E-box（圖 1）

![Figure 1：以 ChIP-seq 進行全基因體 Da 結合位點分析](../../assets/tamberg2026-fig1.jpg)

<small>圖片出處：Tamberg, Kiir, Tuvikene et al. *eNeuro* 13(1): ENEURO.0051-25.2025 (2026)，Figure 1。CC BY 4.0（© 2026 Tamberg et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12834652/)。</small>

> **原圖說（Figure 1，節錄）：** Genome-wide analysis of Da binding sites by ChIP-seq. (a) Visualization of anti-FLAG ChIP-seq from adult heads of `3xFLAG-Da` and `white*` (n = 2 merged), showing *stripe* (*sr*) locus. (b) Peak enrichment relative to TSS and TES. (c) Genomic distribution (~75% Promoter ≤ 1 kb). (d) MEME-ChIP motif (`CAGCTG` and `CAGGTG`). (e) Proportions and logistic regression odds ratios of all CANNTG E-box variants within ±50 bp of summits vs ±250 bp shifted controls (BH-adjusted *p*).

**圖說中譯：** 以 ChIP-seq 分析全基因體 Da 結合位點。(a) `3xFLAG-Da` 與 `white*` 成蟲頭部 ChIP-seq 軌跡範例（*stripe* 基因座，合併兩重複）。(b) 峰富集相對於 TSS/TES 之分布。(c) 結合位點之基因組區段分布（約 75% 落於啟動子 ≤1 kb）。(d) MEME-ChIP 序列模體。(e) 全部 10 種回文等價 CANNTG E-box 變體在峰頂 ±50 bp 與位移對照區之比例與勝算比（OR）。

**解讀：**
1. **組織來源錯位（整頭 vs 手剖腦）：** ChIP-seq 使用的是 1–3 日齡「整顆頭部（含複眼、角質層、脂肪體、肌肉）」，而後續 RNA-seq 使用的是 0–24 h 齡「手剖大腦」，兩者不僅組織組成不同、日齡也略有差異，交集（圖 4）勢必遺漏腦專一弱峰或混入非神經組織結合峰。
2. **E-box 偏好明確：** `CAGCTG` 出現於 20% 峰區（對照 5%，OR = 4.35, `***`），其次為 `CAGGTG`（11% vs 4%，OR = 3, `***`）與 `CAGATG`（8% vs 3%，OR = 2.45, `***`）；`CAATTG` 反而顯著低於對照（OR = 0.75, `*`）。ChIP-seq 僅 `n = 2` 生物重複。

#### 3.2 `Emc` 過度表現於活體神經元抑制 `Da` 轉錄活性（圖 2）

![Figure 2：Emc 過度表現在活體抑制 Da 轉錄活性](../../assets/tamberg2026-fig2.jpg)

<small>圖片出處：Tamberg, Kiir, Tuvikene et al. *eNeuro* 13(1): ENEURO.0051-25.2025 (2026)，Figure 2。CC BY 4.0（© 2026 Tamberg et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12834652/)。</small>

> **原圖說（Figure 2，節錄）：** Emc overexpression impairs Da transcriptional activity in vivo. (a) Light micrographs of adult flies: control (`elavC155-Gal4/white*`), `DaOE`, `EmcOE`, `DaOE, EmcOE`. (b) Schematic of `min-luc` and `12xE-box-min-luc` in vivo luciferase reporter assay. (c) Relative luciferase intensity (mean ± SEM, n = 4, two-tailed paired t test; `12xE-box-min-luc` `**p = 0.0013`, `min-luc` `p = 0.8534`).

**圖說中譯：** 過度表現 Emc 於活體抑制 Da 轉錄活性。(a) 成蠅外觀與複眼顯微照片：對照組、`DaOE`（嚴重翅眼畸形且近乎致死）、`EmcOE`（外觀無異）與 `DaOE, EmcOE`（緩解畸形）。(b) `12xCAGCTG E-box` 活體冷光報告系統示意圖。(c) 相對冷光強度（`12xE-box-min-luc` 由 1.0 降至約 0.53，`**p = 0.0013`；無 E-box 之 `min-luc` 對照約 0.96，`p = 0.8534`；n = 4）。

**解讀：**
1. **驗證工具具專一性但抑制不完全：** `EmcOE` 將 `12xE-box` 冷光壓低約 47%（剩約 0.53，圖 2c），代表泛神經元 `elav^C155 > emc` 屬「部分抑制（hypomorphic）」而非完全敲除；這對解讀後續圖 7 的整體轉譯無變化至關重要。
2. **缺少 `UAS-emc/+` 單親本對照，且 `Emc` 亦會結合第二類 bHLH 蛋白：** 作者於正文（p. 7、13）自承 `EmcOE` 也會與成蟲腦內表現的 9 種 Class 2 bHLH 蛋白（*Fer1*、*Fer2*、*oli*、*net*、*tx*、*sage*、*dimm*、*HLH3B*、*HLH4C*）形成無 DNA 結合力之二聚體，故 `EmcOE` 效應涵蓋 Da 同源與異源二聚體。

#### 3.3 泛神經元抑制 Da 導致 772 個大腦差異表現基因（圖 3）

![Figure 3：以 Emc 泛神經元抑制 Da 引發廣泛轉錄體變化](../../assets/tamberg2026-fig3.jpg)

<small>圖片出處：Tamberg, Kiir, Tuvikene et al. *eNeuro* 13(1): ENEURO.0051-25.2025 (2026)，Figure 3。CC BY 4.0（© 2026 Tamberg et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12834652/)。</small>

> **原圖說（Figure 3，節錄）：** Widespread transcriptional changes after pan-neuronal Da inhibition by Emc. (a) Volcano plot of DEGs in `EmcOE` vs control (`elavC155-Gal4xwhite*`), cutoffs `±0.2 log2FC` and `padj ≤ 0.05`. (b) Summary: 266 upregulated, 506 downregulated. (c) Top GO Biological Process terms and (d) Top Reactome Pathway terms (red = upregulated, blue = downregulated).

**圖說中譯：** 泛神經元以 Emc 抑制 Da 後的廣泛轉錄變化。(a) 差異表現基因火山圖（門檻 `|log2FC| ≥ 0.2`, `padj ≤ 0.05`）。(b) 266 個上調、506 個下調。(c) GO 生物過程與 (d) Reactome 通路富集。

**解讀：**
1. **差異倍數門檻極寬鬆（`|log2FC| ≥ 0.2` ≈ 僅 1.15 倍變化）：** 多數實驗以 `|log2FC| ≥ 0.5` 或 `1.0` 為門檻；本篇採 0.2（約 15% 變化），固然提高靈敏度，但也納入了大量微弱變動，且 `elav^C155 > emc` 為全程持續表現，無法區分發育期累積變化與成蟲急性轉錄調控。
2. **與本庫核心記憶基因的意外方向：** 抑制 Da 後，多數突觸與記憶基因（`5-HT1A`、`Tbh`、`SLC22A`、`brp`、`Syx1A`、`unc-13`、`VGAT`、`Syt7`、`Vmat`）反而是**上調**（佔上調基因中行為類 15%），而轉譯與代謝基因則普遍**下調**。

#### 3.4 ChIP-seq 與 RNA-seq 交集鎖定 124 個直接標靶基因（圖 4）

![Figure 4：Da 直接調控之生物通路](../../assets/tamberg2026-fig4.jpg)

<small>圖片出處：Tamberg, Kiir, Tuvikene et al. *eNeuro* 13(1): ENEURO.0051-25.2025 (2026)，Figure 4。CC BY 4.0（© 2026 Tamberg et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12834652/)。</small>

> **原圖說（Figure 4，節錄）：** Pathways directly regulated by Da. (a) IGV tracks of ChIP-seq (`n = 2`) and RNA-seq (`n = 4`) at *stripe* (*sr*) locus. (b) Venn diagram: 36 upregulated (13.5%, Fisher Holm *p* = 0.0372) and 88 downregulated (17.4%, *p* = 2.04 × 10⁻⁸) genes overlap with 2,126 ChIP-seq genes. (c) GO Biological Process and (d) Reactome Pathway terms for common genes.

**圖說中譯：** Da 直接調控的通路。(a) *stripe* 基因座之 ChIP-seq 與 RNA-seq 軌跡。(b) 文氏圖：266 上調基因中 36 個（13.5%，Holm 校正 Fisher *p* = 0.0372）、506 下調基因中 88 個（17.4%，*p* = 2.04 × 10⁻⁸）與 2,126 個 ChIP-seq 基因重疊（總計 124 個直接標靶）。(c) 交集基因 GO 與 (d) Reactome 通路富集。

**解讀：**
1. **「行為與記憶」GO 項目在直接標靶中消失：** 觀察圖 4c–d，直接上調標靶集中於轉錄負調控（`negative regulation of transcription / RNA biosynthetic process`）、神經軸突導引（*SoxN*、*LRP1*、*sbb*、*Dab*、*side*、*RhoGAP100F*，佔上調直接標靶 20%）與 R7 光受器分化，直接下調標靶集中於細胞質轉譯、NMD 與醣類代謝——**圖 3c 中的「memory」與突觸傳導項目在交集後並未出現在直接標靶前段**，暗示學習與突觸基因變化多屬間接效應（或發育期軸突導引異常的下游後果）。
2. **圖面瑕疵：** 圖 4b 右側漂浮一個多餘的孤立數字 `0.05`（疑似繪圖殘留標記）。

#### 3.5 持續性泛神經元 `EmcOE` 與 `da^RNAi` 損害獎賞學習，但後者伴隨 OCT 嗅覺缺失（圖 5）

![Figure 5：持續性泛神經元 EmcOE 與 daRNAi 損害成蟲獎賞嗅覺學習與感官對照](../../assets/tamberg2026-fig5.jpg)

<small>圖片出處：Tamberg, Kiir, Tuvikene et al. *eNeuro* 13(1): ENEURO.0051-25.2025 (2026)，Figure 5。CC BY 4.0（© 2026 Tamberg et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12834652/)。</small>

> **原圖說（Figure 5，節錄）：** Appetitive associative learning is impaired in adult *Drosophila* with pan-neuronal Da inhibition by Emc. (a) PI of 1-d-old `EmcOE` (`elavC155-Gal4 > emc`) vs control (`elavC155-Gal4xwhite*`), `p = 0.00323`. (e) PI of `daRNAi` (`nSyb-Gal4 > daRNAi`) vs control (`nSyb-Gal4xwhite*`), `p = 0.0327`. Preference toward MCH (b, f), OCT (c, g), and sucrose (d, h). Box-whisker plots (median, IQR, 1.5×IQR); n = 12 for a, e; n = 8 for b–d, f–h; two-sided Wilcoxon rank-sum test.

**圖說中譯：** 泛神經元抑制 Da 損害成蟲獎賞聯結學習。(a) `elavC155 > emc` 學習 PI（`p = 0.00323`, n = 12）與感官對照 (b) MCH（`p = 0.372`）、(c) OCT（`p = 0.495`）、(d) 蔗糖（`p = 0.189`；均 n = 8）。(e) `nSyb > da^RNAi` 學習 PI（`p = 0.0327`, n = 12）與感官對照 (f) MCH（`p = 0.4`）、(g) OCT（**`p = 0.0357`**）、(h) 蔗糖（`p = 0.294`；均 n = 8）。雙尾 Wilcoxon rank-sum 檢定。

**解讀：**
1. **`nSyb > da^RNAi` 的學習缺陷受基礎嗅覺異常混雜，且對照基準偏弱：** 圖 5g 顯示 `nSyb > da^RNAi` 對 3-辛醇（OCT）的趨避指數中位數接近 0（對照組約 −0.29 至 −0.30，*p* = 0.0357），即無法正常嗅聞 OCT；既然訓練與測驗直接配對 OCT 與 MCH，圖 5e 的 PI 下降（中位數由約 **0.14** 降至約 **−0.13**，*p* = 0.0327）無法歸因為純粹記憶缺陷。同時 `nSyb` 對照組本身基準明顯弱於 `elav` 對照組（MCH 趨避僅約 −0.07、學習 PI 中位數僅約 0.14，vs `elav` 對照約 0.32）。
2. **全篇缺乏 `UAS/+` 單親本對照與蕈狀體專一測試：** `elav^C155 > emc` 僅與 `elav^C155 × white*` 比較（缺 `UAS-emc/+`），且未測 `OK107`/`MB247` 等蕈狀體專一品系；圖 5d 中 `EmcOE` 蔗糖偏好中位數雖為 `ns`（`p = 0.189`, n = 8），但由約 0.35 降至約 0.25，在低樣本數下統計檢定力有限。另外 `elav^C155 > da^RNAi` 因蛹期致死無法測成蟲（正文 p. 9）。

#### 3.6 成蟲期專一誘導 `EmcOE`（24 h）不顯著損害學習（圖 6）

![Figure 6：羽化後成蟲期抑制 Da 不顯著影響果蠅學習](../../assets/tamberg2026-fig6.jpg)

<small>圖片出處：Tamberg, Kiir, Tuvikene et al. *eNeuro* 13(1): ENEURO.0051-25.2025 (2026)，Figure 6。CC BY 4.0（© 2026 Tamberg et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12834652/)。</small>

> **原圖說（Figure 6，節錄）：** Inhibiting Da in the adult brains after pupariation does not significantly effect [原文拼誤] memory of the flies. (a) PI of `ts-Gal80;elavC155-Gal4 > emc` flies starved at 29 °C for 24 h vs 18 °C (`p = 0.175`, n = 12, two-sided Wilcoxon rank-sum test). (b) qPCR relative *emc* mRNA levels at 29 °C vs 18 °C (mean ± SEM, n = 3, two-tailed paired t test, `*p = 0.0467`).

**圖說中譯：** 羽化後在成蟲腦中抑制 Da 不顯著影響果蠅記憶。(a) `ts-Gal80; elavC155 > emc` 於 29 °C 飢餓誘導 24 h 相較於 18 °C 對照之學習 PI（`p = 0.175`, n = 12）。(b) 29 °C 下 *emc* mRNA 相對 18 °C 上升約 1.5 倍（`*p = 0.0467`, n = 3）。

**解讀：**
1. **陰性結果的雙重解釋空間：** 圖 6a 的中位數其實從 18 °C 約 0.18 降至 29 °C 約 **0.01**，只是離散度大而 `p = 0.175`（n = 12）；同時圖 6b 顯示 24 h 升溫僅將 *emc* mRNA 拉高約 **1.5 倍**（且未測 `12xE-box-luc` 確認這 24 h 誘導是否真的有效抑制了 Da 蛋白活性，亦未測 3–7 天較長誘導時間，且圖 6b 未明寫是否與圖 6a 同樣飢餓 24 h）。因此本圖雖不支持「24 h 急性成蟲抑制足以摧毀學習」，但也無法完全排除「較長成蟲期誘導」仍會起作用。
2. **29 °C 與 18 °C 飢餓 24 h 本身不同溫：** 兩組在 24 h 飢餓期間處於不同溫度（29 °C 代謝較快、飢餓程度更深），卻缺少不含 `UAS-emc` 的基因型溫度對照。

#### 3.7 過量表現 Da 降低成蟲腦整體轉譯速率 20%，`EmcOE` 則無影響（圖 7）

![Figure 7：神經元 EmcOE 與 DaOE 對成蟲果蠅大腦轉譯速率的影響](../../assets/tamberg2026-fig7.jpg)

<small>圖片出處：Tamberg, Kiir, Tuvikene et al. *eNeuro* 13(1): ENEURO.0051-25.2025 (2026)，Figure 7。CC BY 4.0（© 2026 Tamberg et al.）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12834652/)。</small>

> **原圖說（Figure 7，節錄）：** Effects of neuronal `EmcOE` and `DaOE` on translation rates in adult *Drosophila* brain. (a) Representative anti-puromycin Western blot of 3–4-h-old brains treated with 5 µM puromycin for 1 h; Coomassie normalization. (b) Densitometric analysis normalized to Coomassie (relative fold change vs control, mean ± SEM, n = 4, two-tailed paired t test; `DaOE` `*p < 0.05`, `EmcOE` `ns`).

**圖說中譯：** 神經元過度表現 Emc 與 Da 對成蟲大腦轉譯速率之影響。(a) 3–4 小時齡成蟲腦 5 µM puromycin 離體標記 1 h 之西方墨點與 Coomassie 染色。(b) 相對對照組之定量結果：`DaOE` 下降約 20%（約 0.80，`*p < 0.05`），`EmcOE` 無顯著差異（約 1.01，`ns`；n = 4）。

**解讀：**
1. **與轉錄體預測方向相反的矛盾：** 圖 3–4 顯示抑制 Da（`EmcOE`）會顯著**下調**大量核糖體蛋白與轉譯基因，理應預期 `EmcOE` 降低轉譯、`DaOE` 提高或維持轉譯；實際測得卻恰好相反——`EmcOE` 無變化，反而是致死性畸形的 `DaOE`（圖 2a 幾乎羽化不出雄蠅、僅少數畸形雌蠅存活）使整體轉譯降 20%（且未註明 `DaOE` 3–4 h 齡腦是否仍能做到「7 雄＋7 雌」，見方法節 p. 5 與結果 p. 5「no males emerging」直接衝突！）。

### 四、討論

- **從發育期到成蟲期的定位張力：** 論文標題與摘要強調 Da 調控成蟲嗅覺學習，但結果節（p. 11）依圖 6 坦承「`Da` is required for memory of adult *Drosophila* acting already during development」。結合圖 4c 軸突導引基因（*SoxN*、*LRP1*、*Dab*、*side*）直接受 Da 調控，持續性 `EmcOE` 的學習缺失很可能源於發育期迴路接線異常而非成蟲即時可塑性。
- **與人類 PTHS / TCF4 的連結屬跨物種推論：** 作者由核糖體基因下調與 `DaOE` 轉譯下降推論調控轉譯或可作為 PTHS 治療方向，但成蟲 `EmcOE` 實際上並未改變整體轉譯速率（圖 7b）。

### 五、問題與限制

1. **發育期 vs 成蟲期未能在學習上拆解成功：** 羽化後 24 h 誘導 `EmcOE` 未達顯著（`p = 0.175`，僅升 1.5 倍 *emc* mRNA），無法排除較長成蟲誘導時間的作用，也無法證實持續性 `EmcOE` 的記憶缺陷屬於成蟲期功能。
2. **缺乏蕈狀體專一操弄與 `UAS/+` 單親本對照：** 全篇只用泛神經元 `elav^C155` 與 `nSyb`，從未在蕈狀體專一驅動品系測試行為或轉錄體；且全篇缺少 `UAS-emc/+` 與 `UAS-da^RNAi/+` 單親本對照。
3. **本庫稽核之單篇自身不一致與方法缺漏（共 11 項）：**
   - **⚠️ `DaOE` 無雄蠅羽化 vs Puromycin 實驗用「7 雄＋7 雌」直接衝突：** 結果節（p. 5）明寫 `elavC155 > da` 幾乎致死、「resulting in **no males** and only a few females emerging from the pupae」，但方法節（p. 5）稱 puromycin 實驗皆取「seven males and seven females」成蟲腦，卻未說明 `DaOE` 組如何取得 7 隻雄蠅。
   - **⚠️ 方法節複製貼上錯誤（成蟲染色誤寫為幼蟲腦）與「孤兒方法／品系」：** p. 5「Immunohistochemical staining of **adult** *Drosophila* brains」段落竟寫成「The labeled **larval** brains were dissected and mounted」，且全篇主圖毫無任何 anti-FLAG 共軛焦染色圖；品系表列出的 `UAS-Dcr2`（BDSC 24644）全文亦從未交代用在哪組實驗。
   - **⚠️ 誤用發育術語 `pupariation`（化蛹）指稱 `eclosion`（羽化）：** p. 9 與圖 6 標題寫 `after pupariation`，p. 11 實作卻是 `after eclosion from the pupae`（差數天）。
   - **⚠️ 方法節與結果節飢餓時間溫度矛盾：** 方法節 p. 4 寫飢餓 `16 h at 25 or 18°C`（未提 29 °C 或 24 h），結果節 p. 11 與圖 6 則改為 29/18 °C 飢餓 24 h（圖 6b qPCR 亦未明寫是否飢餓）。
   - **⚠️ 轉錄體下調核糖體基因 vs 圖 7 整體轉譯方向相反：** `EmcOE` 下調轉譯基因但整體轉譯無變；`DaOE` 反而使轉譯降 20%。
   - **`nSyb > da^RNAi` 喪失 OCT 嗅覺（圖 5g，`p = 0.0357`）且 `nSyb` 對照組基準偏弱（PI ~0.14、MCH ~−0.07）**，混雜圖 5e 獎賞學習缺陷。
   - **ChIP-seq（1–3 d 整頭，n = 2）與 RNA-seq（0–24 h 手剖腦，n = 4）樣本組織與日齡不一致**，且 RNA-seq 門檻寬鬆（`|log2FC| ≥ 0.2`）。
   - **標榜雌雄皆測卻全為混合樣本（pooled），無性別分層分析**（在 `DaOE` 雄性致死偏差下尤需留意）。
   - **多處細節缺漏與筆誤：** 方法節未列 OCT/MCH 稀釋濃度；摘要與前言拼寫 `Extramacrohaete`（缺 `c`，結果與圖 2 拼 `Extramacrochaete`，標準拼法為 `extramacrochaetae`）；圖 6 標題誤拼 `effect`（應為 `affect`）；圖 4b 右側殘留孤立 `0.05`；Extended Data 全部未附於主 PDF。
   - **只測立即學習（90 s 休息後測 2 min），未測任何長期記憶（LTM）或蛋白質合成依賴型記憶**，卻在討論將「Da 調控轉譯」直接連結到需蛋白合成的長期記憶可塑性。
   - **缺 `UAS/+` 單親本對照與蕈狀體專一操弄**（僅 `elav^C155` 與 `nSyb` 泛神經元）。

### 六、未來

- **論文自陳方向：** 進一步研究 `Da`（及人類 `TCF4`）在蛋白質轉譯調控中的機制，探索調整轉譯速率是否有助於緩解 PTHS 症狀。
- **本庫關注的後續：** 本篇 RNA-seq 檢出多個本庫既有核心基因（如 `5-HT1A`、`Tbh`、`brp`、`unc-13`、`Vmat`）受 `Da` 軸線調控，可與 [[s-lee-2011-serotonin-dpm-arm]]、[[s-lin-2022-crebb-5ht1a-mb-gating]]、[[s-sachidanandan-2026-rab3-presynaptic-depression]] 與 `mb-development` 脈絡（[[s-chung-2026-e93-kc-identity]]、[[s-chen-2026-kruppel-mb-neuroblast]]）對照檢視。
- **尚未被回答的問題：** (1) 在成蟲期延長 `ts-Gal80; elav > emc` 誘導至 5–7 天並測試 24 h 蛋白合成依賴型 LTM，是否會出現成蟲專一的記憶缺陷？(2) 在蕈狀體專一驅動子（如 `OK107` 或 `R13F02`）操弄 `Da`/`Emc`，是否足以重現學習障礙且不影響 OCT 嗅覺？

---

## 相關

- [[numbers]] — 登記 `3xFLAG-Da` ChIP-seq 峰數／基因數、`EmcOE` RNA-seq DEG 數、124 直接標靶、獎賞學習 PI 與 puromycin 轉譯定量
- 概念：[[c-appetitive-memory]]、[[c-performance-index]]
- 實體：[[e-mushroom-body]]、[[e-t-maze]]、[[e-gal80ts]]、[[e-tbh]]
- 來源：[[s-lee-2011-serotonin-dpm-arm]]、[[s-lin-2022-crebb-5ht1a-mb-gating]]、[[s-sachidanandan-2026-rab3-presynaptic-depression]]、[[s-chung-2026-e93-kc-identity]]
- 待開頁面：`e-daughterless`、`e-emc`、`e-elav-c155-gal4`、`e-nsyb-gal4`

## 出處

Tamberg, L., Kiir, C. S., Tuvikene, J., Rannaste, K., Palgi, M., Koppel, I., & Timmusk, T. (2026). The E-Protein Daughterless Regulates Olfactory Learning of Adult *Drosophila melanogaster*. *eNeuro*, 13(1), ENEURO.0051-25.2025. https://doi.org/10.1523/ENEURO.0051-25.2025

本篇以 Creative Commons Attribution 4.0 International License（CC BY 4.0）授權公開，圖片可自由使用與散布並標明出處。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC12834652/ 免費閱讀。
