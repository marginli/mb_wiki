---
title: "A memory transcriptome time course reveals essential long-term memory transcription factors"
citation: "*Nature Communications* 16:9320 (2025). doi: 10.1038/s41467-025-64379-x [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12572301/)（CC BY 4.0 開放取用）"
created: 2026-12-03
updated: 2026-12-03
tags: [source, active, mb-memory-dynamics, mb-learning]
confidence: high
---
<!-- 本機 PDF：papers/2025-A%20memory%20transcriptome%20time%20course%20reveals%20essential%20long-term%20memory%20transcription%20factors.pdf -->

# A memory transcriptome time course reveals essential long-term memory transcription factors

**記憶轉錄體的時序分析，找出長期記憶不可或缺的轉錄因子**

| 項目 | 內容 |
|---|---|
| **出處** | *Nature Communications* 16:9320 (2025). doi: 10.1038/s41467-025-64379-x [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12572301/)（CC BY 4.0 開放取用） |
| 日期 | 收稿 2025-01-01、接受 2025-09-12、線上發表 2025-10-29（**PDF 未印修訂日期**） |
| 通訊作者 | Jamie M. Kramer，jkramer@dal.ca；Francisco A. Martin（馬丁），fmarti22@ucm.es（**兩位通訊作者，PDF 只印英文名**） |
| 作者 | 共 11 人：Spencer G. Jones、Beatriz Gil-Martí、Eva Sacristán-Horcajada、Abigail C. Edison、Emily F. Butler、Neda Miandashti、Camilla Roselli、Enrique Turiégano、Tamara Boto、**Jamie M. Kramer\***、**Francisco A. Martin\***。**共同貢獻者有四人**（PDF 逐字：「These authors contributed equally: Spencer G. Jones, Beatriz Gil-Martí, Jamie M. Kramer, Francisco A. Martin」——**注意這四人裡包含兩位通訊作者，不是一般的「共同第一作者」**）。**分工**：S.G.J. 做 INTACT 的 RNA-seq 與 ATAC-seq 並分析；B.G.M. 做 CAMEL 的單細胞 RNA-seq；E.S.H. 分析單細胞資料；E.F.B. 做 qPCR；B.G.M.、S.G.J.、E.B.、N.M.、A.C.E.、T.B.、C.R. 參與功能喪失實驗；E.T.「做了大量編輯並**重新檢查統計**」 |
| 機構 | 八個單位：Dalhousie University（加拿大哈利法克斯）生化與分子生物學系；Cajal Institute（CSIC，馬德里）；Autonomous University of Madrid 生物系；Centro de Biología Molecular Severo Ochoa 生物計算分析核心；Trinity College Dublin 遺傳與微生物學系；Trinity College Institute of Neuroscience；University of Bristol 生理藥理與神經科學院；Complutense University of Madrid 生化與分子生物學系 |
| 資料庫 | **三個公開編號**：RNA-seq 與 ATAC-seq 在 GEO 的 **GSE282414** 與 **GSE274348**；單細胞 RNA-seq 原始資料在 ENA 的 **PRJEB49180**。分析用的 R 套件 BinfTools 公開在 <https://github.com/kevincjnixon/BinfTools>。另附 Source Data 檔 |
| 補充資料 | **Figure S1–S13 ＋ Supplementary Data 1–12 ＋ Reporting Summary ＋ 同儕審查檔**。本庫已取得補充圖的 PDF（16 頁，Springer 的 CC BY 開放檔），**Supplementary Data 1–12 是 xlsx，本頁未逐一下載**：凡只在那些表裡的細目（例如 48 個候選基因的完整清單與每一條 RNAi 品系編號）標 `？待查` |
| 編輯／審查 | *Nature Communications* 不具名編輯；**審查人之一是江安世（Ann-Shyn Chiang）**，另一位是 Simon Sprecher，第三位匿名（PDF 逐字印出前兩位姓名）。附有同儕審查檔 |

> 與本庫有關的人：**審查人江安世（Ann-Shyn Chiang）是本庫母庫 `research_with_AI` 的核心人物**（FlyCircuit 全腦單神經元資料庫的建立者）。作者群與本庫既有來源沒有重疊。
>
> **CC BY 4.0**：PDF 末頁逐字印「This article is licensed under a Creative Commons Attribution 4.0 International License」。所以本篇的圖與全文 PDF 都可依授權重製與散布，本庫仍逐圖標明出處。

---

> **一句話**：這篇在果蠅求偶學習的七小時訓練期間與之後，每隔幾小時取一次蕈狀體細胞核做轉錄體定序，找出一組「只在蕈狀體、只在訓練後期與鞏固期」被打開的基因，再用 RNAi 一個一個關掉去驗證，最後落在兩個轉錄因子 **Hr38** 與 **sr** 上——而它們是哺乳類即時早期基因 *NR4A2* 與 *EGR1* 的果蠅同源基因。

## 為什麼重要

**本庫 43 篇來源裡，沒有一篇是做轉錄體的。** 庫內講到「長期記憶需要新的蛋白質合成」時，幾乎都是引用前人（[[s-aso-2014-mbon-valence]] 引 Tully 1994、[[s-aso-2019-nitric-oxide-cotransmitter]] 引 Pai 2013 與 Wu 2017、[[s-kaldun-2025-dop1r2-memory-phases]] 只用「24 小時」定義 LTM 而沒有自己檢驗）。[[c-memory-consolidation]] 的限制第 9 條就是為此而寫：**「以時間點定義的 LTM 不等於需要蛋白質合成的長期記憶」**。本篇是庫內**第二篇**真的拿抑制劑去測的（第一篇是 [[s-wang-2023-forgotten-memory-retrieval]]），而且它把窗口切開了：**訓練期間擋住轉譯不影響長期記憶，訓練後那段休息期擋住才會壞掉**（圖 2）。

**它也是庫內第一篇用求偶條件化（courtship conditioning）的來源。** 庫內既有的行為測驗幾乎都是 T 迷宮的氣味—電擊或氣味—糖（[[e-t-maze]]、[[c-performance-index]]），求偶條件化完全不同：公蠅被關在已交配、會拒絕牠的母蠅旁邊數小時，之後牠對母蠅的求偶行為會下降。**這意味著本篇的所有數字都不能跟庫內既有的表現指數並排比較**（它的指標是「求偶指數 CI」與由 CI 換算的「記憶指數 MI」，定義見 3.1）。它與庫內的交集在細胞層次：一樣是蕈狀體、一樣是 αβ 與 γ Kenyon 細胞（[[e-kenyon-cell]]）、一樣用 MB247-GAL4（[[e-mb247-gal4]]）與 GAL80^ts^（[[e-gal80ts]]）、一樣用破傷風毒素阻斷輸出（[[e-tnt]]）。

**還有一條直接的連線：本篇的「記憶缺損突變株」就是庫內的 *rutabaga*。** 論文用的是 *Adcy1^2080^*，而它在正文裡自己註明「Adcy1，舊名 *rutabaga*」——也就是 [[e-rutabaga]] 那一頁的同一個基因。本篇把它當成「訓練無效」的對照組，拿來跟野生型受訓、野生型天真三組做單細胞定序。**所以本篇等於替庫內那個 1970 年代篩出來的老突變株，補上了一張單細胞轉錄體的側寫**（見 3.4 與圖 5、圖 6）。
## 論文摘要（原文與中譯）

> **Abstract（原文逐字）：** Long-term memory (LTM) requires transcription and translation of new proteins, yet the transcriptional control of memory remains poorly understood. Here, we performed a transcriptome time-course during LTM formation in *Drosophila melanogaster* exposed to courtship conditioning. We identified a mushroom body-specific transcriptional memory trace that becomes activated during memory consolidation. Using scRNAseq of CREB-activated cells we were able to detect a persistent transcriptional response in MB neurons after LTM consolidation and retrieval. As a proof of causality, we conducted a loss-of-function screen for genes comprising the transcriptional memory trace, finding 16 positive hits whose disruption impaired LTM. Among them, we identified two neuron activity-regulated genes, *Hr38* and *sr*, which encode transcription factors that are activated by courtship LTM training, required for LTM, and bind to many genes comprising the transcriptional memory trace. Overall, we further define the transcriptional response to LTM and identify transcription factors that may help shape it.

**中譯**（本節為忠實翻譯，非自撰內容）：長期記憶（LTM）需要轉錄與新蛋白質的轉譯，但記憶的轉錄調控仍然所知有限。我們在此對接受求偶條件化的黑腹果蠅，做了長期記憶形成期間的轉錄體時序分析。我們指認出一個**蕈狀體專一的轉錄記憶痕跡**，它在記憶鞏固期間被啟動。以 CREB 被活化的細胞做單細胞 RNA 定序，我們得以偵測到蕈狀體神經元在長期記憶鞏固與提取之後持續存在的轉錄反應。作為因果性的驗證，我們對組成這個轉錄記憶痕跡的基因做了功能喪失篩選，找到 **16 個陽性命中**，破壞它們會損害長期記憶。其中我們指認出兩個神經活動調控基因 ***Hr38*** 與 ***sr***，它們編碼的轉錄因子會被求偶長期記憶訓練所活化、為長期記憶所必需，而且會結合到組成該轉錄記憶痕跡的許多基因上。整體而言，本研究進一步界定了長期記憶的轉錄反應，並指認出可能形塑它的轉錄因子。

---

## 科普文

想像你想知道一棟辦公大樓在某個加班的夜裡到底發生了什麼事，但你進不去，只能站在街上看窗戶的燈。燈亮代表那間辦公室「正在做事」。這就是研究人員面對腦細胞的處境：**細胞要做新的事情，得先打開對應的基因**，而打開基因的訊號可以被讀出來，就像數窗戶的燈。

第一個難題是，**整棟樓都在亮**。果蠅的頭裡有幾十種細胞，隨便訓練一下，到處都有基因被打開——有些是因為牠在動、在吃、在被光照，跟記憶無關。所以這組人只數其中一層樓的燈：他們用一種叫 **INTACT** 的手法，讓蕈狀體（mushroom body，果蠅的記憶中樞）的細胞核帶上一個可以被抗體勾住的標籤，用磁珠把這些細胞核從一整顆頭裡撈出來。同一批樣本也留下「整顆頭」的版本當對照。**於是同一個基因在蕈狀體亮、在整顆頭不亮時，才算數。**

第二個難題是時間。記憶不是一瞬間的事，所以他們在七小時的訓練期間取三次、訓練結束後再取五次，一共八個時間點。結果很乾淨：有一群基因在訓練剛開始時全腦一起亮，中途暗下來，**然後在訓練快結束與結束後一小時，只在蕈狀體裡再亮一次**。那個「第二次亮」的時間，正好是記憶鞏固發生的時候。**這組只在蕈狀體、只在後段亮起來的基因，就是他們說的「轉錄記憶痕跡」。**

不過這樣數燈，數的是「整層樓的平均」。真正記住事情的可能只有其中幾間辦公室——這就是「記憶痕跡細胞（engram）」的想法。要把那幾間挑出來，他們用了另一個工具 **CAMEL**：它是一段人工基因，**只有在細胞裡的 CREB 被活化時才會發出綠色螢光**，而 CREB 正是記憶研究裡最老牌的那個開關。訓練過的果蠅，蕈狀體裡發綠光的細胞明顯變多；把這些細胞的輸出用毒素擋掉，長期記憶就不見了。於是他們把腦打散、用流式細胞儀一顆一顆把綠色細胞分選出來定序——**總共只拿到 189 顆細胞，因為這種細胞本來就極少。** 分群之後，受訓果蠅的蕈狀體細胞確實自成一群，而且那一群裡 αβ 與 γ 兩種 Kenyon 細胞都有。**但沒有任何一群是「只有受訓果蠅」的**：天真果蠅與記憶突變株的細胞也散在每一群裡，論文自己也這麼寫。

但「亮燈」不等於「有用」。所以他們做了第三步，也是最花工的一步：從痕跡裡挑出 48 個基因，一個一個用 RNAi 在蕈狀體裡關掉，再測果蠅還記不記得。**最後有 16 個關掉之後長期記憶就不見了**，其中兩個是轉錄因子 **Hr38** 與 **sr**。這兩個名字值得記住，因為牠們的哺乳類親戚（*NR4A2* 與 *EGR1*）正是教科書上講記憶時會提到的那一類基因。更進一步，他們去查這兩個轉錄因子會黏在哪些基因上，發現**痕跡裡約五分之二的基因是牠們（連同 CREB）的目標**（306／756）。

代價也要講清楚。撈出來的是**細胞核**不是整顆細胞，所以只看得到核裡的 RNA；訓練用的是求偶學習，分數跟庫內其他論文的 T 迷宮不能比；而擋住蛋白質合成的藥是**餵進肚子裡的**，全身都擋到，不是只擋蕈狀體。**這些都不是瑕疵，是這套方法天生的邊界。**

最後一點最容易被讀錯，而它關係到那個「16」。判定一個基因是「陽性命中」的方式，是把它關掉之後，**受訓組和天真組之間的差異不再達到統計顯著**。但「沒能測出差異」和「真的沒有差異」是兩件事：這 16 個裡面有四個的 p 值落在 0.068 到 0.115 之間，以每組二、三十隻果蠅的樣本量，那更像是「看不出來」而不是「沒有」。**所以這份名單該讀成一張值得接著追的候選清單，不是一張已經結案的必要基因表。**
---

## 專業文

### 一、概述

**主要問題：果蠅長期記憶形成時，蕈狀體裡到底有哪些基因被打開，而其中哪些是真的必要的？** 論文把這個問題拆成三段來答：先用時序轉錄體找出「只在蕈狀體、只在特定時窗」變動的基因（圖 1），再用單細胞定序把範圍縮到 CREB 被活化的那一小群細胞（圖 4–6），最後用 RNAi 一個一個關掉去驗證因果（圖 7），並停在兩個轉錄因子上（圖 8）。

**重要性在於「把相關變成因果」這一步在這個題目上長期缺席。** 轉錄體研究容易產出長長的差異表現清單，但清單本身不說明必要性；而記憶研究的基因操作通常一次只測一兩個候選。本篇把 48 個候選一次做完行為測驗，是庫內目前規模最大的一次行為層級基因篩選（[[s-aso-2014-mbon-valence]] 的 23 條 shibire 品系是細胞層級，不是基因）。

**發表當時（2025）的領域現狀，論文自己標了三條線。** (1) **cAMP／CREB 這條老線**：從海蝸牛與果蠅開始，cAMP 訊號與 CREB 被認為啟動一波神經活動調控基因（ARG），其中的即時早期基因（IEG）再去調控下游的次級反應基因（引 Alberini & Kandel 2014、Yin 1994 等）。(2) **蕈狀體是記憶中樞**：破壞蕈狀體會消除多種學習記憶而不嚴重影響其他行為（引 de Belle & Heisenberg 1994）；在蕈狀體或其輸出神經元裡阻斷轉譯或破壞 CrebB 的轉錄活性會失去長期記憶（引 Widmer 2018、Chen 2012、Hirano 2013、Wu 2017、Plaçais）。(3) **但哺乳類有 Arc、cFos 這類定義明確的記憶 IEG，果蠅一個都還沒有**——論文把這句話寫成本篇的直接動機。同時它指出既有的果蠅記憶轉錄體研究「彼此重疊很少」，而這也成為本篇圖 3 的主題。

### 二、方法

```mermaid
flowchart TD
  A["公蠅羽化後單獨飼養 5 天<br/>96 孔盤，每孔 500 µL 培養基"] --> B["求偶條件化<br/>LTM：與已交配母蠅同處 7 小時<br/>STM：同處 2 小時"]
  B --> C1["行為支線<br/>休息 20–24 h（LTM）或 1 h（STM）<br/>換新的已交配母蠅，記錄 10 分鐘<br/>CI ＝ 求偶時間佔比"]
  B --> C2["轉錄體支線<br/>八個時間點液態氮急凍<br/>每點約 50 顆頭，3 個生物重複"]
  C2 --> D["INTACT 純化細胞核<br/>R14H06-GAL4 > UAS-Unc84::2xGFP<br/>0.3% NP40 研磨、40 µm 過濾<br/>抗 GFP 磁珠免疫沉澱<br/>同批留下「整顆頭（WH）」對照"]
  D --> E["RNA-seq：NovaSeq 6000<br/>100 bp 雙端，38 MB ＋ 38 WH 文庫<br/>平均 4,054 萬讀序／樣本<br/>DESeq2，FDR < 0.1"]
  D --> F["ATAC-seq：Tn5 37 °C 30 分鐘<br/>只做天真果蠅、訓練起始後 1 h<br/>兩個生物重複<br/>MACS2 -q 0.01"]
  B --> G["CAMEL 單細胞支線<br/>6xCRE-splitGal4AD ＋ R21B06-splitGal4DBD<br/>CREB 活化才發 GFP"]
  G --> H["訓練後 20 h 測驗 → 2 h 後解剖<br/>每組 40–50 顆腦，去掉視葉<br/>解離後 FACS 分選 GFP 陽性細胞"]
  H --> I["Smart-seq2 深度單細胞定序<br/>天真 48、Adcy1 37、受訓 104 顆細胞"]
  E --> J["候選基因 48 個"]
  I --> J
  J --> K["RNAi 篩選<br/>MB247-GAL4 或 R14H06-GAL4<br/>搭 UAS-dcr2 或 tub-GAL80ts<br/>18 °C 養、訓練前 24 h 升 29 °C"]
```

**行為。** 野生型是院內自製的 Canton-S／Oregon-R 混合背景「Nijmegen wild type」。飼養條件：玉米粉—蔗糖—瓊脂培養基加黴菌抑制劑（methyl paraben、propanoic acid），25 °C、70% 濕度、12:12 光暗週期。**求偶指數（CI）＝ 10 分鐘內花在求偶上的時間百分比**；**記憶指數 MI ＝ (CI_天真 − CI_受訓) / CI_天真**（引 Keleman 等 2007 的作法；Siegel & Hall 是前言引來說明求偶制約典範的文獻，不是 MI 的出處）。CI 的組間比較用雙尾 Mann-Whitney，**離群值先用 GraphPad Prism 9.5.1 的 ROUT 法以 FDR 1% 剔除**；MI 的比較用 10,000 次拔靴重抽的隨機化檢定。

**時序取樣。** 受訓公蠅在訓練期間取三點（1、3.5、7 小時）、訓練後取五點（1、4、7、13、19 小時）；天真公蠅取五點做「同一時刻」對照。**多數時間點三個生物重複、每個約 50 顆頭，最少兩個重複。**

**RNA-seq 的過濾與門檻。** 比對到 Ensembl release 103（dm6），STAR 2.7.5a，最多四個錯配；featureCounts 計數。濾掉 rRNA、非編碼 RNA、Y 染色體與粒線體基因，以及「在 76 個樣本中有 50 個樣本的正規化計數低於 150」的基因，**剩 6,965 個蕈狀體表現基因**。差異表現用 DESeq2 1.30.1、FDR < 0.1；定義「蕈狀體富集基因」時改用較嚴的 FDR < 0.05 且 log2 倍數 > 0.5。⚠️ **方法同一節後面寫 GO 分析用「6,956 個表現基因」當背景**，與前面的 6,965 差了一個數字的位置（補充圖 S11 的圖說也寫 6,965）——應為筆誤，但本庫照錄。

**ATAC-seq 只做天真果蠅。** 兩個生物重複、各約 50 隻**天真**公蠅，取樣點對應「訓練起始後 1 小時」。這一點很重要：**圖 8E 那張「Hr38 與 sr 的啟動子在蕈狀體裡高度開放」的染色質圖，量的是沒受過訓練的腦**，所以它支持的是「這兩個基因隨時準備好被打開」，不是「訓練打開了染色質」。

**轉譯抑制。** 1% 瓊脂糖 ＋ 5% 蔗糖，加或不加 **35 mM 放線菌酮（cycloheximide, CXM）**，訓練前 1 天開始餵。三套設計：STM 全程餵；LTM 訓練與休息都餵；LTM 只在訓練期間餵、休息期換回正常食物。

**單細胞。** CAMEL 工具來自 Jan Pielage 實驗室，由 `6xCRE-splitGal4AD` 與 `UAS-eGFP;R21B06-splitGal4DBD` 兩個品系組合而成，**CREB 被活化時才產生 GFP**。記憶缺損對照是 *Adcy1^2080^*（即 [[e-rutabaga]]）。測驗後先給一支裝了稀釋酵母與糖的毛細管、靜置 2 小時再解剖。FACS 用 BD Influx（355 nm 與 488 nm 雷射），以 DAPI 排除死細胞，直接分選進含裂解液的 96 孔盤；cDNA 用 Smart-seq2，預擴增 23 個 PCR 循環。

**RNAi 與溫度控制。** 驅動品系是 R14H06-GAL4（一個 *Adcy1* 的蕈狀體專一增強子，BDSC #48677）或 MB247-GAL4（[[e-mb247-gal4]]）；長髮夾載體搭 UAS-dcr2 提高效率，需要避開發育期時改搭 tub-GAL80^ts^（[[e-gal80ts]]）。GAL80^ts^ 組在 18 °C 養大、訓練前 **24 小時**升到 29 °C 啟動剔除（STM 的那一組是 **48 小時**，見補充圖 S8I）。**補充圖 S8 揭露 48 個候選不是在同一套條件下篩的**：A–H 八個子圖各自用不同的驅動品系、不同的著陸位點（AttP2／AttP40）、不同的 RNAi 來源（TRiP Valium20／Valium10、VDRC KK）、不同的發育溫度（25 °C 或 18 °C），對照品系也跟著換（BDSC36303、BDSC36304、VDRC60100）。
### 三、結果

#### 3.1 行為測驗：求偶條件化與它的兩個指標

**本庫第一次收錄這套測驗，所以先把定義寫清楚。** 公蠅羽化後單獨養 5 天（社交隔離是必要前提）；訓練是把牠和一隻**已交配、會拒絕交配的母蠅**關在一起，長期記憶用一次 7 小時、短期記憶用 2 小時。休息 20–24 小時（LTM）或 1 小時（STM）之後，換一隻新的已交配母蠅，記錄 10 分鐘，算出**求偶指數 CI ＝ 求偶時間佔這 10 分鐘的百分比**。學會的果蠅 CI 較低。**記憶指數 MI ＝ (CI_天真 − CI_受訓) / CI_天真**，是組層級的單一數字，不是每隻果蠅各有一個值——這也是為什麼圖 2D 與圖 7D 的長條沒有誤差棒（⚠️ 但兩張圖的圖說都寫「所有誤差棒代表 SEM」）。

**與庫內的可比性：只能比方向，不能比數值。** [[c-performance-index]] 記的那套 PI 來自 T 迷宮的二選一分流；CI 與 MI 量的是單隻公蠅的行為時間佔比。兩者連分母都不同。

#### 3.2 時序轉錄體：一條只在蕈狀體、只在後段出現的痕跡

八個時間點、38 個蕈狀體文庫與 38 個整頭文庫。**差異表現的基因數：整頭 2,066 個、蕈狀體 1,256 個**（FDR < 0.1）。被訓練誘導的基因（TIG）分成三群：**只在整頭 815 個、只在蕈狀體 333 個、兩者都有 423 個**，所以蕈狀體的 TIG 共 **756** 個（333＋423），整頭共 1,238 個。

**三群的時間曲線不一樣，而這是全篇的立論基礎（圖 1D）：**

- 只在整頭的那 815 個，在訓練末期衝高，蕈狀體裡看不到這個上升。
- 只在蕈狀體的那 333 個，**訓練一開始（1hDT）就高、中段（3.5hDT）掉下來、訓練末期（7hDT）與結束後一小時（1hAT）再升一次**。
- 兩邊都有的那 423 個，訓練初期一起高，但**蕈狀體在訓練後期與結束後維持得比整頭高**。

把後兩群合起來（n ＝ 756），GO 分析得到的詞落在三類：肌動蛋白細胞骨架組織、有氧呼吸與 TCA 循環、轉譯與核糖體（圖 1E）。論文把前兩類分別連到「突觸重塑」與「鞏固期的代謝需求」（引 Plaçais 2017 等）。

**⚠️ 本庫計算出一個論文沒有並列的數**：把圖 1B 的四根總計柱讀出來，整頭的 TIG ≈ 1,231、TRG ≈ 913，蕈狀體的 TIG ≈ 750、TRG ≈ 615（※ 以像素量測，TIG 兩根與已知的 1,238／756 相差 0.6–0.8%，可見尺規可靠）。**以 TIG 兩根的已知值回推校正比（1,238/1,231、756/750）之後，TRG 為整頭約 918、蕈狀體約 620，下面與本頁其他各處用的是這組校正值。** **於是整頭 1,238＋約 918 ＝ 約 2,156，比正文的 2,066 多約 90；蕈狀體 756＋約 620 ＝ 約 1,376，比正文的 1,256 多約 120。** 論文沒有解釋這個差。兩個可能：有些基因在某個時間點被誘導、另一個時間點被抑制，於是兩邊都算到；或者正文的「基因數」與 TIG／TRG 的「轉錄本數」不是同一個單位（方法同一段裡兩個詞都用了）。**「整頭比蕈狀體多」這個比較不受影響，但差距的絕對值不能直接引用。**

**另一個論文沒點出來的對比：蕈狀體與整頭的誘導高峰在時間上是相反的。** 蕈狀體的誘導基因數在**訓練第 1 小時**最多（約 457 個），到 7hDT 掉到約 208；整頭正好相反，1hDT 約 391、**7hDT 衝到約 840**（※ 從圖判讀）。論文用 z 分數曲線描述了「蕈狀體在後段再誘導一次」，但那是**相對強度**；就**基因個數**而言，蕈狀體最熱鬧的時刻其實是訓練剛開始。

#### 3.3 轉譯：需要的是訓練「之後」那一段

三套放線菌酮（CXM）實驗（圖 2B–D），全身餵食：

| 設計 | 蔗糖組 MI | ＋CXM 組 MI | p | 結論 |
|---|---:|---:|---|---|
| 短期記憶，全程餵 | 25.2 | **33.7** | 0.3226 | 短期記憶不受影響 |
| 長期記憶，訓練與休息都餵 | 23.4 | **4.6** | 0.0014 | 長期記憶消失 |
| 長期記憶，只在訓練期間餵 | 21.2 | 19.0 | 0.7108 | 長期記憶正常 |

> 依圖 2D 逐根以像素量測；三組的 CI 與 p 值見圖 2C。

**所以必要的時窗是訓練結束後的休息期，不是訓練當下。** 這是本篇最乾淨的一個結果：同一個藥、同一個劑量，只差「休息期有沒有繼續餵」，結果一個壞掉一個正常。

**⚠️ 但有一個方向相反的細節，論文沒有提：短期記憶那一組的 MI 不是「沒變」，而是從 25.2 升到 33.7（＋34%）。** p ＝ 0.3226 不顯著，所以不能當成效果；但它和 3.7 節 Hr38 剔除的那一格（23.7 → 30.3，**p ＝ 0.0186，顯著**）方向相同。**兩個都會破壞長期記憶的操作，都讓短期記憶的分數往上走，這個共同模式值得記下來。**

#### 3.4 與前人資料集的交集：68 個核心 TIG

把本篇在 7hDT 與 1hAT 的蕈狀體 TIG（292 個）與同一實驗室兩份舊資料（Jones 2018 的 296 個、Raun 2024 的 154 個）兩兩比對（圖 3A）：本篇∩Raun ＝ 45（29.2%，p ＝ 5e-44）、本篇∩Jones ＝ 27（9.2%，p ＝ 5e-13）、Jones∩Raun ＝ 22（14.3%，p ＝ 1e-14）。**三個百分比的分母各自取兩者中較小的那一份**，讀的時候要留意。

**本庫計算：三份資料共有的基因是 13 個。** 論文只說「68 個核心 TIG 出現在三份裡的至少兩份」。把兩兩重疊加起來是 45＋27＋22 ＝ 94，而三份都有的基因會被重複計三次，所以 94 − 2t ＝ 68 ⇒ **t ＝ 13**。**也就是說，68 個「核心」裡只有 13 個是真正三份都抓到的，其餘 55 個只在兩份裡出現。**

這 68 個基因的 GO 詞集中在 cAMP 反應元件結合、cAMP 依賴性蛋白激酶、GPCR 訊號、學習或記憶、突觸訊號（圖 3C）。

#### 3.5 CAMEL：把 CREB 被活化的細胞挑出來

CAMEL 是一段只在 CREB 活化時發出 GFP 的轉殖構築，主要表現在 αβ 與 γ 神經元。結果（圖 4）：

- **受訓果蠅的 CAMEL 陽性細胞變多**：野生型天真（n ＝ 11）對受訓（n ＝ 16），p ＝ 0.015。
- **記憶缺損的 *Adcy1* 突變株沒有這個增加**：p ＝ 0.7572（n ＝ 11 對 17）。
- **功能驗證**：在 CAMEL 陽性細胞表現破傷風毒素（TNT^G^，[[e-tnt]]）後，受訓與天真之間的求偶差異消失（p ＝ 0.214；對照組 p ＝ 0.004）。
- FACS 測到的 GFP 陽性細胞比例，受訓組（0.24%）約為天真組（0.12%）的兩倍。

**⚠️ 這張圖最該看的地方不是作者強調的那一格。** *Adcy1* 突變株「訓練前後沒有變化」是真的，但**它天真時的細胞數就已經接近野生型受訓後的水準**（※ 從圖判讀：野生型天真中位數約 **7**、受訓約 **9**；*Adcy1* 天真約 **11**、受訓約 **7**——**天真組反而高於野生型受訓組**）。**所以這不是「低基線、叫不動」，而是「基線本來就高、沒有再往上」**——兩者對「CREB 活化代表什麼」的意涵完全不同，論文沒有討論。

#### 3.6 單細胞分群：找得到蕈狀體細胞，找不到「只有受訓組」的群

品質管制後共 **189 顆細胞**（天真 48、*Adcy1* 37、野生型受訓 104；此總數為本庫相加）。先對受訓組單獨做 PCA，分成 WTT-1 與 WTT-2 兩群：**WTT-1 表現 *ey*、*Dop1R2*、*Oamb*、*mub*、*dac*、*prt* 等蕈狀體標記，WTT-2 不表現**，所以 WTT-2 是 CREB 被活化的非蕈狀體細胞。三組一起做 PCA 得到五群（圖 5D）：群 1–2 為非蕈狀體、群 3–4 像 αβ、群 5 像 γ（以 *sNPF*、*trio*、*mamo*、*pros*、*ab* 判定）。群 4 有 77% 是 WTT-1、群 3 有 53% 是 *Adcy1*。

再把 699 個蕈狀體富集基因**從分群裡拿掉**重做，得到 A、B、C 三群（圖 6）：A 群 91% 是天真＋WTT-2、B 群 51% 是 *Adcy1*、**C 群 63% 是 WTT-1**。C 群的 GO 詞是能量代謝、轉譯、神經突發育與化學突觸傳遞——與圖 1 那條痕跡的詞重疊。

**論文自己把最重要的限制寫在這裡，值得逐字記下來**：「we did not identify a specific cluster containing only cells from trained animals. All three experimental conditions were present in each cluster, although at different proportions.」**所以「記憶痕跡細胞」在本篇是一個富集，不是一個可分離的細胞群。**

#### 3.7 功能篩選：48 個候選，16 個命中

候選挑選的三個條件：在該群多數細胞裡高表現、有明確的哺乳類同源基因（DIOPT v9.1 ≥ 4 分）、Bloomington 有 UAS-RNAi 品系；已知的記憶基因（*pkc53E*、*Pde4*）與 RNAi 機制基因（*AGO1*）排除。來源分配：A 群 7 個、B 群 6 個、C 群 18 個、C 群中「> 80% WTT-1」10 個、跨研究一致的 INTACT 基因 7 個，共 **48** 個。

結果：**19 個剔除後受訓與天真不再有顯著差異**；其中 *LpR1*、*Smox*、*Ten-a* 三個因蕈狀體形態異常被排除，剩 **16 個**。各來源的命中率：C 群 50%、C>80% WTT-1 30%、INTACT 43%、A 群 14%、B 群 17%（圖 7G）——**命中率隨「離蕈狀體記憶細胞的距離」遞減，這是本篇最有說服力的內部一致性證據。**

**⚠️ 三處圖文不一致，集中在這一節：**

1. **正文把 *CG7378*（MAPK）列為訊號類的陽性命中，但圖 7F 的 16 個裡沒有它**；圖 7F 的「Signaling」切片是 *sdt* 與 *pyd*，而圖 7E 的受測格裡也沒有 *CG7378*（它只出現在圖 7A 的候選熱圖，屬 C 群）。
2. **正文把 *pan* 歸在訊號（WNT-pan），圖 7F 把它歸在轉錄。**
3. **正文把 *CG2915* 與 *CG17691* 歸在泛素化，圖 7F 把它們放進「Others」**；圖 7F 的泛素切片是 *mei-P26*、*msl-2*、*CG11700*。

圖 7F 的五類加起來正好 16 個（泛素 3、轉錄 6、突觸 2、訊號 2、其他 3），所以**以圖為準時 *CG7378* 不在名單內**。

4. **補充圖 S9 的統計與正文對不上。** 正文說「*LpR1*、*Smox*、*Ten-a* 三個有明顯形態缺陷，因此排除」，但 Fig S9 的圖說逐字寫：Trio 染色**只有 Ten-A 顯著**（p ＝ 0.0134）、FasII 染色**只有 Ten-A（0.0307）與 smox（0.0058）顯著**。**也就是說 *LpR1* 的排除沒有統計支持**，而它在圖 7E 的 p 值是 0.0768。若把它放回去，命中數會是 17。

#### 3.8 Hr38 與 sr：誘導、必要性、結合

**誘導。** 兩者都在訓練第 1 小時於蕈狀體大幅升高（*Hr38* 的正規化計數峰值約 **30,000**，正好落在刻度上；***sr* 約 6,800**——※ 本庫以 2 倍放大量測，6,000 只是 B 格唯一那個刻度標籤，資料點明顯在它上方），之後下降但維持高於天真到 1hAT（圖 8A、8B）。獨立的 RT-qPCR 驗證：**長期記憶訓練後 1hAT 顯著誘導**（*Hr38* p ＝ 0.0029、約 2.1 倍；*sr* p ＝ 0.011、約 **1.7** 倍），**短期記憶訓練後不誘導**（p ＝ 0.43、0.88；N ＝ 3）。

**必要性。** 成蟲期專一剔除（GAL80^ts^，訓練前 24 小時升溫）之後：長期記憶的受訓對天真差異消失（*Hr38* p ＝ 0.554、*sr* p ＝ 0.747，對照 p ＝ 2.86e-18）；短期記憶三組都還在（對照 5.6e-20、*Hr38* 7.82e-10、*sr* 8.3e-10）。**若把剔除提前到訓練前 2 天，*Hr38* 連短期記憶也壞、天真求偶也下降，*sr* 則否**——作者據此說 *sr* 的角色較專一於長期記憶。

**結合。** 以公開的胚胎／前蛹 ChIP-seq 位點與本篇的蕈狀體 ATAC 開放區取交集，定義「蕈狀體內可能的結合位」。756 個蕈狀體 TIG 裡有 **306 個**被 CrebB、Hr38 或 Sr 其中之一結合，其中 163 個（53%）被兩個以上結合（圖 8F）。

**⚠️ 本庫計算：三個轉錄因子的份量差很多，而標題給了 Hr38 與 sr 對等的位置。** 把圖 8F 的范氏圖拆開（74＋63＋6＋6＋2＋33＋122 ＝ 306 ✓）：**CrebB 結合 235 個（佔 756 個 TIG 的 31%）、Sr 結合 220 個（29%）、Hr38 只結合 47 個（6.2%）**。圖 8G 也只畫得出「CrebB 專屬（n ＝ 74）」與「Sr 專屬（n ＝ 63）」兩格的時間曲線——**「Hr38 專屬」只有 6 個基因，畫不出來，而論文沒有說明這一點。**

**⚠️ 還有一處討論與補充圖對不上。** 討論寫「in our study using courtship conditioning we **only detected Hr38 and sr**」（指 18 個候選 ARG 裡只有這兩個被誘導）。但補充圖 S10A 上，**至少 *CG14186*、*Cdc7*、*CrebA* 三個也帶著代表「蕈狀體誘導、FDR < 0.1」的橘色星號**（本庫把該頁以 320 dpi 重繪放大逐格確認）。而且論文自己在「與其他資料集的交集」一節就寫過「This included the ARGs *Hr38*, *sr*, and *CrebA*」。**所以「只有兩個」這句話與同一篇的圖與正文都衝突。** 另記一個有意思的陰性結果：***CrebB* 自己的轉錄量全程平坦、沒有任何星號**——CREB 的作用在活化而不在轉錄量，這一點圖上看得很清楚，論文沒有著墨。
### 四、討論

**主張一：「蕈狀體有一條只在鞏固期打開的轉錄記憶痕跡」——成立，但它是相關性的證據，強度在於對照的設計而不在於統計。** 這條痕跡的全部依據是「蕈狀體與整顆頭在同一時刻、同一批果蠅上的差異」。這個內部對照設計得很好（同一次研磨出來的樣本，一份做免疫沉澱、一份直接當整頭），所以「差異來自細胞類型」這一點可信。但圖 1D 的檢定是**對一整群基因的 z 分數平均做雙尾 t 檢定**，不是對單一基因；這類檢定的自由度來自基因數（n ＝ 333、423、815），而同一條通路裡的基因彼此高度相關，**p 值會被高估**。論文沒有處理這件事。

**主張二：「CAMEL 標到的是記憶痕跡細胞」——行為證據有力，轉錄證據沒有到位。** 有力的部分是破傷風毒素那一格：關掉這群細胞的輸出，長期記憶就不見了（p ＝ 0.214 對 0.004）。沒有到位的部分是論文自己寫出來的——**沒有任何一群只含受訓果蠅的細胞**。作者給了兩個解釋（取樣太少、或已建立的痕跡細胞與其他 CREB 活化細胞轉錄上相似），兩個都合理，而本篇無法分辨。**所以「engram」這個詞在本篇是操作型定義（CREB 活化 ＋ 輸出必要），不是「只有牠們帶著記憶」的證據。**

**主張三：「16 個基因為長期記憶所必需」——這是全篇最弱的一環，理由見限制 12。** 補強它的是命中率的梯度（C 群 50% 對 A 群 14%），那個梯度不容易用偶然解釋。

**主張四：「Hr38 與 sr 是果蠅的記憶 ARG」——這是全篇最紮實的結論。** 它同時具備三種獨立的證據：轉錄體上的誘導（DESeq2）、**獨立方法的驗證（RT-qPCR，而且區分出長期訓練誘導、短期訓練不誘導）**、以及成蟲期專一剔除後的行為缺損。三者彼此不依賴，這在本篇其他結論上都沒有做到。

**主張五：「CrebB、Hr38、Sr 可能合作驅動這條痕跡」——論文用的是 may，而本庫認為連這個 may 都要再弱化。** 結合位點不是在蕈狀體量的，而是把**胚胎／前蛹全生物體的 ChIP-seq 位點**與蕈狀體的 ATAC 開放區取交集。論文說這個作法「may include false negatives, but ... is not likely to produce false positives」——**後半句並不成立**：一個在胚胎會被結合、在蕈狀體裡剛好位於開放染色質的位點，完全可能在蕈狀體裡沒有被結合（開放是結合的必要條件，不是充分條件）。**這是「可及性」而非「結合」的證據**，而論文的措辭把它當成後者。

### 五、問題與限制

1. **（論文自陳）單細胞數量太少。** 189 顆細胞分成三組、五群，最小的群只有十餘顆。作者明說「低取樣可能漏掉罕見的痕跡細胞亞型」，並引哺乳類「提取後再活化的神經元約佔 10%」推測果蠅也稀少。
2. **（論文自陳）沒有任何一群只含受訓果蠅。** 見討論主張二。
3. **（論文自陳）ChIP 資料來自胚胎與前蛹的全生物體**，不是蕈狀體，因此可能漏掉蕈狀體特有的結合位。
4. **（論文自陳）RNAi 可能有剔除不足的偽陰性與脫靶的偽陽性。** 作者的辯護是所用品系與其他基因無同源、且在多個組織專一驅動下沒有表型——**但那是對「這些品系在別處沒有表型」的引用，不是本篇自己的脫靶檢驗。**
5. **（論文自陳）各研究之間重疊低**，歸因於遺傳背景不同、統計檢定力不同、以及記憶基因誘導本身可能帶有隨機性與個體差異。
6. **INTACT 取的是細胞核，不是整顆細胞。** 所以測到的是核內 RNA，細胞質中的轉錄本、局部轉譯與蛋白質層次一律看不到。本篇對「轉譯」的唯一直接證據是藥理學的（CXM），沒有任何蛋白質測量。
7. **CXM 是全身餵食，不是蕈狀體專一，而且長期記憶那一組要餵約 20 小時。** **⚠️ 天真組的 CI 並非完全沒有下降**：本庫量測圖 2C 的三對天真組為蔗糖 0.905／0.897／0.858 對 ＋CXM 0.844／0.871／0.752，三對都略低（−0.06／−0.03／−0.11），而論文沒有對天真組做檢定。降幅小於受訓組，所以「果蠅被藥弄病了所以不求偶」這個最簡單的解釋被削弱，**但不能說已排除**；而且**沒有進食量或活動量的對照**。
8. **ATAC-seq 只做了天真果蠅、兩個生物重複。** 因此本篇沒有任何「訓練改變了染色質」的資料；圖 8E 能支持的是「這兩個基因的啟動子在蕈狀體裡本來就開著」。
9. **48 個候選不是在同一套條件下篩的。** 補充圖 S8 的 A–H 八格各用不同的驅動品系、著陸位點、RNAi 來源與發育溫度（25 °C 或 18 °C），對照品系也隨之更換。**跨基因比較命中與否，等於在比較八組不同的實驗。**
10. **分群數取決於一個沒有說明的參數。** 圖 5A 用 K ＝ 25 得到 2 群、圖 5D 用 K ＝ 15 得到 5 群、圖 6A 又用 K ＝ 25 得到 3 群。方法節有說 K 是什麼——Seurat 的 `FindNeighbors`／`FindClusters`，K 是 KNN 的近鄰數，「k ＝ 15 或 K ＝ 25，視分析而定」。**但論文沒有說為什麼在同一份資料上換值，也沒有做分群穩健性的檢查**（grep 全文與補充資料，無輪廓係數、無不同 K 的一致性比較）。
11. **⚠️ 單篇自身不一致，至少九處**（整理於 [[numbers]]；**寫「至少」是因為本庫沒有把握已經窮舉——見本條末的 `？待查`**）：(a) 方法寫過濾後剩 **6,965** 個表現基因，同一節的 GO 背景寫 **6,956**；(b) *Adcy1* 在全篇有三種拼法——*Adcy1*（37 次）、圖 4B／4E 的 ***Adcyp1***（2 次）、正文的 ***Adyc1***（3 次）；(c) **圖 5 的圖說把 E 與 G 寫反了**（圖說說「E 是條件組成、G 是熱圖」，圖上 E 是熱圖、G 是圓餅圖；正文的指涉與圖上的字母一致，所以錯的是圖說）；(d) 正文的功能分類與圖 7F 的圓餅圖在 *pan*、*CG2915*、*CG17691* 三個基因上互相矛盾，且正文多出一個圖上沒有的 *CG7378*；(e) **正文說 *LpR1* 因形態缺陷被排除，但補充圖 S9 的圖說自己寫只有 Ten-A 與 smox 達顯著**；(f) 討論說「只偵測到 Hr38 與 sr」，補充圖 S10 上至少另有 *CG14186*、*Cdc7*、*CrebA* 帶蕈狀體誘導的星號。**2026-12-03 驗收輪另外查到三處**：(g) 正文寫每個條件解剖 **40–60** 顆腦，方法節寫 **40–50** 隻（本頁的方法流程圖採方法節的版本）；(h) 圖 4B 的圖說寫 CAMEL 計數的 p ＝ **0.015** 與 **0.7572**，方法節同一個檢定寫 p ＝ **0.017** 與 **0.75**；(i) 正文寫活性誘導基因「These **18** genes were examined」，同一節稍後又寫「the **16** candidate ARGs」。**？待查：圖 7A 的候選熱圖，正文寫「A 群 7＋B 群 6＋C 群 18＋C>80% 10＋INTACT 7 ＝ 48」，而驗收輪逐列讀圖上的列名時在 B 群數到 7 列、全圖 49 列。本庫無法從抽出的文字核對列名（熱圖的列標籤不在文字層），因此不寫成第十處。**
12. **本庫稽核出來、論文自己沒有處理的問題：這份篩選的「陽性命中」判準是接受虛無假設。** 一個基因被判為命中的條件是「剔除之後，受訓組與天真組的 CI 差異**不再顯著**」。但不顯著只代表沒能測出差異，不代表沒有差異——**而圖 7E 攤開來看，最終的 16 個命中裡有四個的 p 值落在 0.0679 到 0.115 之間**（*pyd* 0.0679、*pan* 0.0768、*mei-P26* 0.078、*CG31301* 0.115）；若把因形態被排除的 *LpR1*（0.0768）與 *Ten-a*（0.103）也算回原本的 19 個，則是六個。這些組的樣本數是每組 20–50 隻，**而對照組的 p 值是 3.95e-09**——兩者相差十幾個數量級，說明這個設計有能力偵測到完整的記憶，卻沒有能力分辨「記憶減半」與「沒有記憶」。**正確的作法是比較「受訓—天真」的效果量（也就是 MI），論文在 Hr38 與 sr 身上正是這樣做的（圖 7D 有 MI 與 p 值），卻沒有對其他 14 個做。** 本庫因此建議：引用這 16 個基因時一律寫成「篩選命中的候選」，不要寫成「長期記憶所必需」。

### 六、未來

**論文自陳的方向。** 作者把下一步放在「增加定序的細胞數以找出真正的痕跡細胞」，並提出一個可以被檢驗的替代假說：**已建立的痕跡神經元也許與「在早期學習或鞏固期活化過 CREB」的神經元共用一套轉錄輪廓**——若為真，那麼用轉錄體永遠分不開兩者，必須靠活動標記加上時間控制。他們也把 *Hr38* 與 *sr* 的下游目標（306 個被結合的 TIG）留成下一輪的候選池。

**本庫關注的後續：這篇留下的開口，庫內現在有兩處可以接。** 第一處是 [[c-memory-consolidation]] 的限制第 9 條——「以時間點定義的 LTM 不等於需要蛋白質合成的 LTM」。本篇替求偶記憶補上了這個檢驗，而且把必要時窗定在訓練後；[[s-wang-2023-forgotten-memory-retrieval]] 則在氣味—電擊記憶上用 CHX 與 Ricin 得到「一次訓練也觸發蛋白質合成」。**兩篇的藥相同、典範不同、結論相容，但沒有任何一篇測過對方的時窗**，這是一個可以直接寫成實驗的缺口。第二處是 [[e-rutabaga]]：本篇給了 *Adcy1^2080^* 一張單細胞轉錄體側寫（B 群 51%），而庫內對這個突變株的既有描述全部停在行為與 cAMP 影像層次。

**尚未被回答的。** (1) 這條痕跡是不是求偶學習專有？本篇與氣味—電擊的轉錄體研究重疊很低，而作者把原因歸給典範、組織與方法的差異——**但沒有任何一篇在同一間實驗室、同一套流程下同時做兩種典範**，所以這個解釋目前無法檢驗。(2) 被誘導的 756 個基因裡，只有 306 個找得到三個轉錄因子的結合位；**其餘 450 個由誰打開，完全未知。** (3) *Hr38* 的結合位只有 47 個（佔 TIG 的 6.2%），卻是剔除後表型最重的基因之一——**「必要性」與「結合廣度」在本篇是脫鉤的**，而論文沒有討論這個落差。
---

## 圖

### 圖 1：求偶長期記憶的時序，顯示一條蕈狀體專一的轉錄痕跡

![Jones 2025 圖 1](../../assets/jones2025-fig1.jpg)

<small>圖片出處：Jones SG, Gil-Martí B, Sacristán-Horcajada E, et al. *Nature Communications* 16:9320 (2025)，Figure 1。CC BY 4.0，原文授權可重製；doi: [10.1038/s41467-025-64379-x](https://doi.org/10.1038/s41467-025-64379-x)。</small>

> **原圖說（Figure 1，逐字）：** Time course of courtship LTM shows a MB-specific transcriptional trace. **A** Schematic of courtship training and sample collection approach for both trained and naïve flies. Arrows represent trained-naïve comparisons used in downstream differential expression analysis. **B** Differential expression analysis results, separated by upregulation or downregulation and by mushroom body (MB) or whole head (WH), for each trained-naïve comparison (FDR < 0.1). **C** Venn diagram of training induced genes (TIGs) identified in WH and MB. **D** Relative z-score induction during LTM formation in MB (orange) or WH (black) above naïve (N) baseline (dashed line) for TIGs identified only in the WH, only in the MB, or in both the WH and MB (MBWH). Statistical comparison between MB and WH was performed with a two-tailed t-test (*p < 0.05). The black bar indicates nighttime. **E** Gene ontology analysis was performed for TIGs identified as part of the MB specific courtship memory trace (MB and MBWH, n = 756), as well as TIGs identified only in the WH (n = 815). A selection of significant (FDR < 0.05) curated metabolism, signaling, translation and cytoskeleton-associated terms are displayed. −Log10 (p value) is represented in a heatmap. Relative z-score induction during LTM formation in MB or WH above naïve baseline for TIGs annotated to the selected significantly enriched GO terms **F** "actin cytoskeleton organization" and **G** "aerobic respiration". Statistical comparison between MB and WH was performed with a two-tailed t-test (*p < 0.05). The black bar indicates nighttime. Error bars indicate the standard error of the mean (SEM).

**圖說中譯：** 求偶長期記憶的時序顯示一條蕈狀體專一的轉錄痕跡。(A) 受訓與天真果蠅的求偶訓練與取樣流程示意圖；箭頭代表後續差異表現分析所用的「受訓對天真」比較。(B) 差異表現分析結果，依上調或下調、依蕈狀體（MB）或整顆頭（WH）分開，每一組受訓對天真的比較各一欄（FDR < 0.1）。(C) 在整頭與蕈狀體所指認之訓練誘導基因（TIG）的范氏圖。(D) 長期記憶形成期間，蕈狀體（橘）或整頭（黑）相對於天真（N）基線（虛線）的 z 分數相對誘導，分別取只在整頭、只在蕈狀體、或兩者都有（MBWH）的 TIG。蕈狀體與整頭的比較用雙尾 t 檢定（\*p < 0.05）。黑色長條代表夜間。(E) 對構成蕈狀體專一求偶記憶痕跡的 TIG（MB 與 MBWH，n ＝ 756）以及只在整頭的 TIG（n ＝ 815）分別做基因本體分析，顯示其中經篩選的顯著（FDR < 0.05）代謝、訊號、轉譯與細胞骨架相關詞條，以熱圖表示 −Log10(p 值)。(F)「肌動蛋白細胞骨架組織」與 (G)「有氧呼吸」兩個顯著富集詞條所註解之 TIG，在蕈狀體或整頭相對天真基線的 z 分數誘導。誤差棒為平均值的標準誤（SEM）。

**解讀：**

- **A 格藏著一個容易被跳過的設計細節：訓練橫跨了燈暗到燈亮的轉換。** 下方的燈號條顯示訓練起始時燈是暗的，約一小時後轉亮，一直亮到訓練後第 7 小時左右才再轉暗。**所以「訓練期間」同時也是「光照轉換期間」**，而論文自己在圖 2A 與圖 3D 證明了核糖體與 cAMP 相關基因在天真果蠅身上就隨日夜節律起伏。時間點對照（time-of-day matched naïve）正是為此而設，設計上沒有問題——**但這也意味著所有結論都建立在「同時刻的天真組」這一個對照上，沒有第二道防線。**
- **B 格該看的是形狀，不是高度，而形狀說的事情和內文不完全一樣。** 蕈狀體的誘導基因數在**訓練第 1 小時**最多（約 457 個），7hDT 掉到約 208；整顆頭則是 1hDT 約 391、**7hDT 衝到約 840**（※ 以像素量測，尺規以 0／500／1000/1500 四個刻度標定，已知的兩根總計柱誤差 0.6–0.8%）。內文用 z 分數說「蕈狀體在訓練後段再誘導一次」，那是**相對強度**；**就基因個數而言，蕈狀體最熱鬧的時刻其實是訓練一開始。**
- **第六條判準（拿論文自己的數字算它沒算的量）之一：被抑制的基因數論文一個都沒寫。** 從 B 格量出整頭 TRG ≈ 918、蕈狀體 TRG ≈ 620。**加上 TIG 之後，整頭 ≈ 2,156、蕈狀體 ≈ 1,376，各比正文的 2,066 與 1,256 多出約 90 與 120。** 可能是同一個基因在不同時間點一次被誘導、一次被抑制而兩邊都算到，也可能是「基因」與「轉錄本」兩個單位混用（方法同一段裡兩個詞都出現）。**論文沒有解釋，引用絕對值時要避開。**
- **D 格中間那一張（MB-only）是全圖最關鍵的一格，而它的 y 軸是「相對 z 分數」，不是表現量。** 這條曲線的「雙峰」形狀是整篇的立論基礎，但它畫的是 333 個基因的平均，**而這 333 個基因正是「因為在蕈狀體顯著、在整頭不顯著」才被選進來的**。以選擇標準定義出來的群組，再去畫它在兩個組織的差異，**必然會看到差異**——這不是循環論證（統計檢定做的是時間點之間的比較），但讀者很容易把這張圖當成「蕈狀體與整頭確實不同」的獨立證據，它不是。
- **E 格的熱圖只有兩欄（MB + MBWH 對 WH），而「只在前者顯著」是作者挑詞的條件。** 所以這張表不是「蕈狀體富集了這些功能」的中立比較，是**依設計篩出來的差集**。圖上灰色格（Not significant）出現在 WH 欄的位置正是這個篩選的痕跡。
- **F 與 G 兩格的 n 小得值得標出來：肌動蛋白那一格只有 42 個基因、有氧呼吸只有 22 個。** 論文用它們支持「突觸重塑」與「鞏固期代謝需求」兩個解釋，而這兩個解釋在文獻上都有份量；**但在本篇，它們各自只站在幾十個基因的群平均上。**

### 圖 2：求偶長期記憶需要訓練後的轉譯

![Jones 2025 圖 2](../../assets/jones2025-fig2.jpg)

<small>圖片出處：Jones SG, Gil-Martí B, Sacristán-Horcajada E, et al. *Nature Communications* 16:9320 (2025)，Figure 2。CC BY 4.0，原文授權可重製；doi: [10.1038/s41467-025-64379-x](https://doi.org/10.1038/s41467-025-64379-x)。</small>

> **原圖說（Figure 2，逐字）：** Post training translation is required for courtship LTM. **A** Mean z-score normalized expression in the MB or WH in naïve and trained flies of all expressed genes annotated to the GO:CC term ribosome (n = 155) or the WikiPathways term translation factors (n = 35). Black bars indicate nighttime. **B** Schematic diagrams of cycloheximide (CXM) feeding protocol. **C** Dot plot showing courtship indices (Cis) for naïve (N) and trained (T) flies. Statistical significance between naïve and trained flies was determined using a two-tailed Mann-Whitney test, p values are indicated. Number of flies tested for each condition is shown under corresponding dot plot. **D** Bar graph showing corresponding memory index (MI) derived from the CI (see "Methods"). P values were determined using a two-tailed randomization test with 10,000 bootstrap replicates. All error bars indicate the SEM. Source data are provided as a Source Data file.

**圖說中譯：** 求偶長期記憶需要訓練後的轉譯。(A) 天真與受訓果蠅的蕈狀體或整頭中，所有註解到 GO:CC「核糖體」詞條（n ＝ 155）或 WikiPathways「轉譯因子」詞條（n ＝ 35）之基因的 z 分數正規化表現平均值。黑色長條代表夜間。(B) 放線菌酮（CXM）餵食流程示意圖。(C) 點圖顯示天真（N）與受訓（T）果蠅的求偶指數（CI）。天真與受訓之間的顯著性以雙尾 Mann-Whitney 檢定判定，圖上標出 p 值。每個條件測試的果蠅數標於對應點圖下方。(D) 長條圖顯示由 CI 導出的對應記憶指數（MI，見「方法」）。p 值以 10,000 次拔靴重抽的雙尾隨機化檢定判定。所有誤差棒代表 SEM。原始資料見 Source Data 檔。

**解讀：**

- **B 格那三張小流程圖才是本圖的主角，而它們的差別只有一條黑棒的長度。** 第一組（短期）與第二組（長期）的 CXM 從訓練前一天一路餵到測驗；第三組（長期）在訓練結束時換回正常食物。**整個結論就靠第二組與第三組的對比**：同一個藥、同一個劑量、同一個訓練，差別只在「休息期有沒有繼續擋住轉譯」，結果一個 MI 掉到 4.6、一個維持 19.0。**這是全篇設計最漂亮的一組對照。**
- **C 格有一個常被略過的對照，而它正好擋掉最簡單的反駁。** 「果蠅被藥弄病了所以不求偶」這個解釋，要看的是**天真組**的 CI。**⚠️ 本庫原先寫「天真組沒有被 CXM 壓低」，逐像素量測十二組的平均線之後不成立**：蔗糖天真 **0.905／0.897／0.858**，對應的 ＋CXM 天真 **0.844／0.871／0.752**——**三組配對比較，CXM 的天真組每一組都比自己的蔗糖對照低**（−0.06／−0.03／−0.11）。降幅不大，而論文**沒有對天真組之間做任何檢定**，所以「藥物致病」這個解釋被削弱而不是被排除。（※ 第三組的基線本來就低於另兩組，論文未討論。）
- **D 格沒有誤差棒，而圖說寫「所有誤差棒代表 SEM」。** 這不是漏畫：MI 是由兩組的 CI 平均算出來的**單一數字**，本來就沒有離散度可畫。**但圖說那句話會讓讀者以為是漏了。**
- **⚠️ 最該被指出來的一格，論文一字未提：短期記憶那一組的 MI 不是「不變」，是從 25.2 升到 33.7。** p ＝ 0.3226 不顯著，所以不能當成效果；**但方向與幅度（＋34%）都不小，而且與圖 7D 的 Hr38 剔除組（23.7 → 30.3，p ＝ 0.0186，顯著）方向一致。** 內文寫成「flies fed CXM were able to form STM」——這句話成立，但它把一個往上走的數字描述成「沒有影響」。
- **A 格的兩張曲線要分開讀，而論文把它們寫成同一件事。** 上圖（核糖體，n ＝ 155）裡，整頭的兩條線（受訓與天真）幾乎完全疊合；下圖（轉譯因子，n ＝ 35）同樣如此。**真正有分離的只有蕈狀體那兩條橘線，而且分離的位置在訓練後 10 小時與 25 小時附近。** 內文說「In trained flies, this pattern is completely disrupted」——**但 A 格沒有任何統計標記，圖說也沒有提到檢定**（對照之下，圖 1D、1F、1G 都明確寫了 t 檢定與星號）。所以「完全被打亂」是目視描述，不是檢定結果。

### 圖 3：鞏固期間記憶訊號基因的誘導

![Jones 2025 圖 3](../../assets/jones2025-fig3.jpg)

<small>圖片出處：Jones SG, Gil-Martí B, Sacristán-Horcajada E, et al. *Nature Communications* 16:9320 (2025)，Figure 3。CC BY 4.0，原文授權可重製；doi: [10.1038/s41467-025-64379-x](https://doi.org/10.1038/s41467-025-64379-x)。</small>

> **原圖說（Figure 3，逐字）：** Induction of memory signaling genes during LTM consolidation. **A** Heatmap indicating pairwise overlap between genes significantly induced in the MB at 7hDT or 1hAT in this time course with MB training-induced genes identified in other previously published datasets. Overlap statistics on each tile connecting two datasets indicate hypergeometric p value for the enrichment, the number of overlapping genes, fold enrichment, and percentage of overlap. **B** Boxplot displaying z-score normalized expression of 68 core TIGs found in two of three datasets. P values were calculated using a two-sided pairwise t-test. Boxes: 25–75th percentile; center line median; whiskers Tukey (±1.5 × Interquartile Range). **C** Significant GO terms (FDR < 0.05) for the 68 core TIGs. **D** Mean z-score normalized expression of core TIGs annotated to GO terms related to G protein-coupled receptor signaling and/or cAMP signaling. Error bars indicate the SEM.

**圖說中譯：** 長期記憶鞏固期間記憶訊號基因的誘導。(A) 熱圖顯示本時序中蕈狀體在 7hDT 或 1hAT 顯著被誘導的基因，與其他已發表資料集所指認之蕈狀體訓練誘導基因之間的兩兩重疊。每一格連接兩份資料集，標出富集的超幾何 p 值、重疊基因數、倍數富集與重疊百分比。(B) 箱型圖顯示在三份資料集中有兩份出現的 68 個核心 TIG 的 z 分數正規化表現。p 值以雙側成對 t 檢定計算。箱：第 25–75 百分位；中線：中位數；鬚：Tukey（±1.5 倍四分位距）。(C) 68 個核心 TIG 的顯著 GO 詞條（FDR < 0.05）。(D) 註解到 GPCR 訊號與／或 cAMP 訊號相關 GO 詞條之核心 TIG 的 z 分數正規化表現平均值。誤差棒為 SEM。

**解讀：**

- **第六條判準：三份資料集共有的基因是 13 個，論文沒算。** A 格給的是兩兩重疊 45、27、22，合計 94；三份都有的基因會在三個兩兩重疊裡各被算一次。設三份共有為 t，則「至少出現在兩份」＝ 94 − 2t ＝ 68 ⇒ **t ＝ 13**。**所以 68 個「核心」裡，真正三份都抓到的只有 13 個（19%），其餘 55 個只出現在兩份。**「核心」這個詞的份量要照這個比例來讀。
- **A 格的百分比各用不同的分母，而圖說只寫「percentage of overlap」。** 45/154 ＝ 29.2% 用的是 Raun 的 154；27/292 ＝ 9.2% 用的是本篇的 292；22/154 ＝ 14.3% 又回到 Raun。**規則是「取兩者中較小的那一份當分母」**，推得出來但圖上沒寫。**換一個分母數字會變很多**（例如 27/296 ＝ 9.1%、45/292 ＝ 15.4%）。
- **B 格的箱型圖是這張圖最強的一格，因為它把「重疊」換成了「強度」。** 三份資料各自的天真對受訓都有極小的 p 值（4.01e-26、2.05e-39、2.71e-44、1.75e-35），而且本篇的兩個時間點（7h-DT 與 1h-AT）都成立。**不過這 68 個基因是「因為在至少兩份資料裡顯著」才被選出來的，所以它們在那些資料裡顯著是必然的**；**而本庫逐格量測四個受訓箱的中位數之後，連「幅度相近」也不成立**：Jones 2018 約 0.72、Raun 2024 約 0.81、本篇 7h-DT 約 0.45、本篇 1h-AT 約 **0.06**（中線幾乎貼在 0 線上，箱體 −0.45 至 1.27）。四者橫跨 0.06–0.81。**所以這一格能支持的只是「同一批基因在三份資料裡都往上動」，不能支持「動的幅度相當」**（※ 從圖判讀）。
- **C 格有一個視覺陷阱：兩組長條共用一張圖但用兩個不同的座標軸。** 藍色是「Enrichment」（上方軸，0–150），橘色是「−Log10 FDR」（下方軸，0–3）。cAMP 那兩條的藍色長條明顯越過 150 刻度、約到 **170–175**（※ 本庫量測；上方軸的標籤只到 150，不是資料的上限），看起來壓倒性；**但高倍數富集通常伴隨極少的基因數**（68 個基因裡落在「cAMP 反應元件結合」的能有幾個？論文沒給）。相對地「learning or memory」與「cognition」的藍條很短、橘條卻清楚顯著。**該看的是兩個軸的組合，不是哪一條長。**
- **D 格的 n ＝ 7。** 內文花了一整段描述這條曲線在天真果蠅身上如何隨日夜節律起伏、受訓後如何維持——**而它是七個基因的平均**。同一格也沒有任何統計標記。**這是本圖最該踩煞車的地方。**

### 圖 4：CAMEL-GFP 神經元指認出記憶痕跡細胞

![Jones 2025 圖 4](../../assets/jones2025-fig4.jpg)

<small>圖片出處：Jones SG, Gil-Martí B, Sacristán-Horcajada E, et al. *Nature Communications* 16:9320 (2025)，Figure 4。CC BY 4.0，原文授權可重製；doi: [10.1038/s41467-025-64379-x](https://doi.org/10.1038/s41467-025-64379-x)。</small>

> **原圖說（Figure 4，逐字）：** CAMEL-GFP neurons identify the memory engram cells. **A** Example of CAMEL-GFP (yellow) mushroom body co-stained with anti-Fasciclin II (magenta). Scale bar represents 50 μm. **B** Box plot showing CAMEL-GFP positive cells for naïve and trained flies of *wt* and *Adcy1* mutant backgrounds. Statistical significance was determined using a two-tailed t-test, p = 0.015 for *WT* Naïve (WT-N; n = 11) vs *WT* Trained (WT-T; n = 16), and p = 0.7572 for *Adcy1* Naïve (Adyc1-N; n = 11) vs *Adcy1* Trained (Adcy1-T; n = 17). Box: 25th-75th percentile, whiskers: full data range, line: median Source data are provided as a Source Data file. **C** Box plot showing courtship indices (CIs) for *CAMEL>eGFP* (WT CAMEL) and *CAMEL>TNT^G^* for LTM assays 24 h after training. Statistical significance was determined using a two-tailed Mann-Whitney test p = 0.004 for WT CAMEL Naïve (WT-CAMEL N) vs WT CAMEL Trained (WT-CAMEL T), p = 0.214 for *TNT^G^* CAMEL naïve (TNT-CAMEL N) vs *TNT^G^* CAMEL Trained (TNT-CAMEL T). Number of flies tested for each condition is shown under corresponding dot plot. **D** Experimental scheme to isolate CAMEL positive MB neurons. Three experimental groups of flies were used: WT naïve (green), WT trained (blue) and *Adcy1* mutant trained (red). WT and *Adcy1* mutant trained animals were tested for 10 min, and 2 h later brains were dissected, dissociated, selected by FACs and sequenced (scRNAseq). **E** Box plot showing courtship indices (CIs) for the three experimental groups for LTM assays. Statistical significance was determined using a two-tailed Mann-Whitney test p = 0.0214 for WT Naïve vs WT Trained, p = 0.0459 for WT Trained vs *Adcy1* Trained, and p = 0.3395 for WT Naïve vs *Adcy1* Trained. Box: 25th-75th percentile, whiskers: full data range, line: median. Number of flies tested for each condition is shown under corresponding dot plot. Selected flies used for dissection and subsequent scRNAseq were shown as blue dots, with a Courtship Index below 0.72 or at least 3 unsuccessful courtship trials (threshold marked by a dotted line in the trained condition). Source data are provided as a Source Data file.

**圖說中譯：** CAMEL-GFP 神經元指認出記憶痕跡細胞。(A) CAMEL-GFP（黃）蕈狀體與抗 Fasciclin II（洋紅）共染的範例。比例尺 50 µm。(B) 箱型圖顯示野生型與 *Adcy1* 突變背景下，天真與受訓果蠅的 CAMEL-GFP 陽性細胞數。以雙尾 t 檢定判定顯著性：野生型天真（n ＝ 11）對野生型受訓（n ＝ 16）p ＝ 0.015；*Adcy1* 天真（n ＝ 11）對 *Adcy1* 受訓（n ＝ 17）p ＝ 0.7572。箱：第 25–75 百分位；鬚：全距；線：中位數。(C) 箱型圖顯示訓練後 24 小時長期記憶測驗中 *CAMEL>eGFP* 與 *CAMEL>TNT^G^* 的求偶指數。雙尾 Mann-Whitney：野生型 CAMEL 天真對受訓 p ＝ 0.004；TNT^G^ CAMEL 天真對受訓 p ＝ 0.214。箱：第 25–75 百分位；鬚：全距；線：中位數。受測果蠅數標於各組下方。(D) 分離 CAMEL 陽性蕈狀體神經元的實驗流程。三組：野生型天真（綠）、野生型受訓（藍）、*Adcy1* 突變受訓（紅）。受訓的野生型與 *Adcy1* 測驗 10 分鐘，2 小時後解剖、解離、FACS 分選並定序。(E) 箱型圖顯示三組在長期記憶測驗中的求偶指數。雙尾 Mann-Whitney：野生型天真對野生型受訓 p ＝ 0.0214；野生型受訓對 *Adcy1* 受訓 p ＝ 0.0459；野生型天真對 *Adcy1* 受訓 p ＝ 0.3395。用於解剖與後續單細胞定序的入選果蠅以藍點標示，條件為求偶指數低於 0.72 或至少三次求偶未成（受訓組中以虛線標出門檻）。

**解讀：**

- **B 格該看的不是作者指的那兩顆星號，而是四根箱子的相對高度。** 論文的敘述是「野生型訓練後增加、*Adcy1* 沒有增加」，兩個 p 值（0.015、0.7572）都支持。**但 *Adcy1* 天真組的中位數（約 **11**）不只高於野生型天真組（約 7），還**超過**野生型受訓組（約 9）**（※ 本庫以 3 倍放大對照 y 軸刻度判讀；*Adcy1* 天真那一格的中線靠近箱頂，箱體約 5–11.5）。**所以這不是「訓練叫不動一個低基線」，而是「基線已經偏高、再也上不去」。** 這兩種情形對「CAMEL 陽性代表什麼」的意涵完全相反，而論文沒有討論，也沒有對兩個天真組做統計比較。
- **E 格的三組樣本數差距極端：16 對 232 對 44。** 野生型受訓那一組之所以有 232 隻，是因為它是**挑選前的母體**——藍點是入選者、黑點是落選者。**拿一個 n ＝ 16 的天真組去和一個 n ＝ 232 的未篩選受訓母體做 Mann-Whitney（p ＝ 0.0214），再從後者挑出低分者去定序**，這個流程本身沒有錯（挑選的目的就是確保被定序的果蠅真的記得），**但它意味著後續單細胞資料來自分布的一端，不是受訓組的代表性樣本。** 論文在正文寫明了挑選，圖說也標了門檻（CI < 0.72 或至少三次求偶未成），**但沒有說明「兩個門檻二選一」會納入哪些 CI 高卻屢試不成的個體。**
- **C 格的陰性對照方向正確，但缺一組。** TNT^G^ 組天真與受訓沒有差異（p ＝ 0.214），支持「這群細胞的輸出是記憶表現所必需」。**缺的是 TNT^G^ 的基因型對照**——圖上只有 WT-CAMEL 與 TNT-CAMEL 兩個基因型，沒有「UAS-TNT 不交配 GAL4」或「無活性 TNT」的組。所以無法排除 TNT^G^ 的表現本身影響求偶能力。**⚠️ 本庫原先寫「TNT 組天真與受訓的 CI 都維持在 0.85 上下、沒有整體下降」，逐格量測後不成立**：TNT-CAMEL 天真中位數約 **0.90**、受訓約 **0.72**（箱體下緣到 0.44），兩者相差 0.18。p ＝ 0.214 不顯著仍是事實，**但不能再用「完全沒有下降」來緩解「TNT 本身影響求偶」的疑慮**——這一格的 n.s. 同樣可能來自分散度。
- **A 格只有一張代表性影像、沒有定量的空間分布。** 黃色（CAMEL-GFP）訊號散布在整個蕈狀體葉與其周邊，洋紅（FasII）標出 αβ 與 γ 葉。正文說「約 70% 的 CAMEL 陽性細胞是蕈狀體細胞」，依據是補充圖 S3——**也就是說，這張主圖沒有展示那個 70% 從何而來，而它是後面所有單細胞分析的前提。**
- **圖 4 的拼字是本篇三種 *Adcy1* 寫法的集中地**：圖上的 x 軸標籤寫「Adcyp1」，圖說裡寫「Adyc1-N」，正文寫「Adcy1」。同一個基因在同一張圖的三個位置有三種拼法（見限制 11b）。
### 圖 5：單細胞定序資料的分析，分出兩個與記憶有關的細胞群

![Jones 2025 圖 5](../../assets/jones2025-fig5.jpg)

<small>圖片出處：Jones SG, Gil-Martí B, Sacristán-Horcajada E, et al. *Nature Communications* 16:9320 (2025)，Figure 5。CC BY 4.0，原文授權可重製；doi: [10.1038/s41467-025-64379-x](https://doi.org/10.1038/s41467-025-64379-x)。</small>

> **原圖說（Figure 5，逐字）：** Analysis of scRNAseq data differentiates two memory related clusters. **A** Principal Component Analysis (PCA) of WT trained flies with successful retrieval (K = 25). WTT-1 and WTT-2 are shown in light blue and purple, respectively. Each dot represents a neuron. **B** *ey* expression (white to red scale) in the PCA of WT trained flies. **C** PCA revealing the experimental condition for each cell: trained (WTT-1 and WTT-2), naïve (green) and trained *Adcy1* (red). **D** The five clusters as defined by PCA (K = 15). **E** Composition of the five clusters by experimental conditions (naïve, *Adcy1*, WTT-1 and 2) by percentage. **F** Violin plots for general mushroom body and lobe marker genes for the five clusters. **G** Heatmap of the 10 most DEGs among the five clusters. The lower bar in the graph indicates the experimental condition for each sequenced neuron. **H** Most representative GO terms (FDR < 0.05) for the 4 and 5 clusters, indicating cell component (CC), biological processes (BP) and molecular function (MF).

**圖說中譯：** 單細胞定序資料的分析分出兩個與記憶有關的細胞群。(A) 成功提取的野生型受訓果蠅之主成分分析（K ＝ 25）；WTT-1 與 WTT-2 分別以淺藍與紫色表示，每一點代表一顆神經元。(B) 野生型受訓果蠅 PCA 上的 *ey* 表現（白到紅）。(C) PCA 上標示每顆細胞的實驗條件：受訓（WTT-1 與 WTT-2）、天真（綠）、受訓的 *Adcy1*（紅）。(D) 由 PCA 定義的五個細胞群（K ＝ 15）。(E) 五個細胞群依實驗條件（天真、*Adcy1*、WTT-1 與 WTT-2）的百分比組成。(F) 五個細胞群的一般蕈狀體與葉別標記基因小提琴圖。(G) 五個細胞群之間前十個差異表現基因的熱圖；圖下方的色條標示每顆被定序神經元的實驗條件。(H) 第 4 與第 5 群最具代表性的 GO 詞條（FDR < 0.05），標明細胞組成（CC）、生物過程（BP）與分子功能（MF）。

**解讀：**

- **⚠️ 圖說把 E 與 G 寫反了。** 圖上標為 **E** 的是**熱圖**（右上，五個細胞群的前十個差異基因，下緣有 Condition 色條），標為 **G** 的是**圓餅圖**（五個群的條件組成百分比）。圖說卻寫「E 是條件組成、G 是熱圖」，而且把「下方色條標示實驗條件」這句話掛在 G 上——那句話描述的正是圖上的 E。**正文的指涉與圖上的字母一致**（內文寫「Fig. 5E shows the top 10 DEGs」、「cluster 4 (77%) ... (Fig. 5G)」），**所以錯的是圖說，不是圖或正文。** 這一條不需要裁決，屬於論文自身不一致。
- **F 格是全圖訊息量最大的一格，而它也暴露了一個限制。** 五群的身分是用小提琴圖的標記基因判的：群 1–2 不表現 *ey*、*Dop1R2*、*Oamb*、*mub*、*prt*（非蕈狀體）；*pros* 在群 3–4 高（αβ）；*ab* 只在群 5 高（γ）。**但 *trio* 與 *mamo* 在群 1–2 也很高**，**正文**註明這兩個基因不是蕈狀體專一的（「which was expected, since these genes are not exclusively expressed in the MB」）——**圖 5F 的圖說只有一句「Violin plots for general mushroom body and lobe marker genes for the five clusters.」，沒有任何這類說明**——**也就是說，葉別的判定實際上只靠 *pros* 與 *ab* 兩個基因**，其餘標記要嘛不分葉、要嘛不專一。
- **第六條判準：三個條件的細胞數差兩倍以上，而圓餅圖用百分比把這件事藏起來了。** 受訓 104、天真 48、*Adcy1* 37（總計 189，此總數為本庫相加）。**群 4 的「77% 是 WTT-1」在絕對數上大約是二十幾顆細胞**；群 2 的那個 100% 則要小心讀：**圖 5G 上群 2 是 WTT-2 71% ＋ 天真 29%**，正文的「cluster 1–2 contained primarily neurons from naïve flies **and** cluster WTT-2 (81% and 100%, respectively)」指的是**兩者合計**（群 1 ＝ 38%＋43% ＝ 81%，群 2 ＝ 29%＋71% ＝ 100%），不是「群 2 全是 WTT-2」。**百分比在這個樣本量下非常不穩定——一顆細胞就能讓百分比跳動好幾個點**，而圖上沒有任何一格標出細胞數。
- **D 格與 A 格用了不同的 K 值（15 對 25），而論文沒有說明為什麼換。** K 本身方法節有定義（Seurat KNN 的近鄰數）。同一份資料用 K ＝ 25 分成兩群、用 K ＝ 15 分成五群，圖 6A 又用 K ＝ 25 分成三群。**分群的數目是分析者選出來的，而整節的論證建立在「群的身分」上。** 論文沒有做分群穩健性檢查（例如不同 K 值下的一致性或輪廓係數）。
- **這張圖真正支持的結論比標題小一號。** 標題說「分出兩個與記憶有關的細胞群」，而圖能支持的是「CREB 被活化的細胞裡，有一部分帶蕈狀體身分、一部分不帶；帶蕈狀體身分的那些在受訓組裡比例較高」。**「與記憶有關」這一步要靠圖 4C 的 TNT 實驗才成立，圖 5 本身沒有任何行為資料。**

### 圖 6：拿掉蕈狀體與葉別專一基因之後，仍然找得到那群可能形成記憶的神經元

![Jones 2025 圖 6](../../assets/jones2025-fig6.jpg)

<small>圖片出處：Jones SG, Gil-Martí B, Sacristán-Horcajada E, et al. *Nature Communications* 16:9320 (2025)，Figure 6。CC BY 4.0，原文授權可重製；doi: [10.1038/s41467-025-64379-x](https://doi.org/10.1038/s41467-025-64379-x)。</small>

> **原圖說（Figure 6，逐字）：** Removal of MB- and lobe-specific genes still identifies the putative memory-forming neuronal population. **A** The three clusters as defined by PCA (K = 25). Cluster A, B and C are marked in blue, yellow and green, respectively. **B** PCA revealing the experimental condition for each cell: WTT-1 (light blue), WTT-2 (purple), naïve (green) and *Adcy1* trained (red) conditions. **C** Percentage of cells belonging to each of the three clusters by experimental conditions. **D** Transition plot representing the equivalence between clusters 1–5 and clusters ABC. **E** Heatmap of the 68 core up-regulated TIGs after learning obtained by bulk RNAseq following courtship conditioning. Genes are ordered by their expression levels in cluster C.

**圖說中譯：** 拿掉蕈狀體與葉別專一的基因之後，仍然指認得出那群可能形成記憶的神經元。(A) 由 PCA 定義的三個細胞群（K ＝ 25）；A、B、C 群分別以藍、黃、綠標示。(B) PCA 上標示每顆細胞的實驗條件：WTT-1（淺藍）、WTT-2（紫）、天真（綠）、*Adcy1* 受訓（紅）。(C) 三個細胞群中各實驗條件所佔的細胞百分比。(D) 轉換圖，表示群 1–5 與群 A、B、C 之間的對應關係。(E) 求偶條件化後以整體 RNA 定序取得的 68 個學習上調核心 TIG 的熱圖；基因依其在 C 群的表現量排序。

**解讀：**

- **這一節標題寫「cell-type-independent」，但三個新群仍然是用細胞類型描述的。** 作者拿掉 699 個蕈狀體富集基因重做分群，結果 A 群＝非蕈狀體、B 群＝*Adcy1* 的 αβ 神經元、C 群＝WTT-1 的 αβ 與 γ。**也就是說，拿掉標記基因之後，分群仍然沿著細胞身分切開。** 這不是失敗——它反而說明「記憶相關的轉錄特徵」本身與細胞類型糾纏在一起；**但它也表示「獨立於細胞身分的記憶基因」這個目標只達成了一半**，而論文的結語寫成已經達成。
- **C 格要和圖 5G 一起讀，才看得出「純度」其實沒有提高。** 新的 C 群是 63% WTT-1、20% *Adcy1*、13% 天真、4% WTT-2；舊的群 4 是 77% WTT-1。**也就是說，合併群 4 與群 5 之後，受訓細胞的比例從 77% 降到 63%。** 論文把 C 群當成「候選記憶基因的來源」，而它比合併前的群 4 更不純。**這個代價論文沒有並列。**
- **D 格的轉換圖是本圖最有用的一格，因為它讓讀者自己檢查合併是否合理。** 線的粗細顯示群 1 與群 2 幾乎整批進了 A 群，群 3 主要進 B 群，群 4 與群 5 主要進 C 群——**對應關係乾淨，表示拿掉 699 個基因並沒有把結構打散。** 這一點支持作者的作法。
- **E 格的排序方式會製造視覺印象。** 68 個基因「依其在 C 群的表現量排序」，所以熱圖上方必然是 C 群最紅的那些。**正文的結論「clusters A and C 高表現、B 不高」在這個排序下會被放大。** 要公平地看，應該比較三群各自的分布而不是看圖案。
- **E 格的基因名單裡有 *Hr38*、*sr*、*CrebA*、*svr*、*sNPF*、*dac*、*Oct-beta3R*、*Pka-R1***——其中 *sNPF* 與 *dac* 正是圖 5F 用來判定細胞身分的標記之一。**這不構成矛盾**（699 個被移除的基因用於分群，E 格只是展示 68 個核心 TIG 的表現），**但讀者容易誤以為標記基因已經被排除在外。**

### 圖 7：功能篩選找出主宰求偶長期記憶的新基因

![Jones 2025 圖 7](../../assets/jones2025-fig7.jpg)

<small>圖片出處：Jones SG, Gil-Martí B, Sacristán-Horcajada E, et al. *Nature Communications* 16:9320 (2025)，Figure 7。CC BY 4.0，原文授權可重製；doi: [10.1038/s41467-025-64379-x](https://doi.org/10.1038/s41467-025-64379-x)。</small>

> **原圖說（Figure 7，逐字）：** A functional screen identifies new genes governing courtship LTM. **A** Heatmap of the 48 candidate genes to be tested by courtship conditioning, from cluster A, B, C, C>80% WTT1 and INTACT RNAseq. **B** Schematic of approach for achieving adult-specific knockdown in the MB of *Hr38* and *sr*. AttP2 insertions from the TRiP collection and the genetic background control strain BDSC36303, were crossed to *tub-gal80ts; R14H06-gal4* and the progeny were raised at 18 °C and transferred to 29 °C 24 h before STM and LTM training. **C** Box plot showing courtship indices (CIs) for naïve (N) and trained (T) flies with MB-specific Hr38-RNAi, sr-RNAi, and the respective genetic background controls. Statistical significance between naïve and trained flies was determined using a two-tailed Mann-Whitney test. Box: 25th-75th percentile, whiskers: full data range, line: median. Number of flies tested for each condition is shown under corresponding box plot. **D** Bar graph showing corresponding memory index (MI) derived from the CI (see "Methods") Statistical significance between MIs was determined using a two-tailed randomization test with 10,000 replicates. **E** Box plots showing courtship indices (CIs) for naïve (N) and trained (T) flies for candidate genes whose downregulation in the MB abolishes LTM. A control example is shown. Statistical significance between naïve and trained flies was determined using a two-tailed Mann-Whitney test. Box: 25th-75th percentile, whiskers: full data range, line: median. Number of flies tested for each condition is shown under corresponding box plot. Source data are provided as a Source Data file. **F** Classification of positive hits according to function. **G** Percentage of positive hits versus tested candidate genes from each category of cluster (A, B, C and C>80% WTT1) as well as from INTACT RNAseq data.

**圖說中譯：** 功能篩選找出主宰求偶長期記憶的新基因。(A) 將以求偶條件化測試的 48 個候選基因熱圖，來源為 A 群、B 群、C 群、C 群中 > 80% WTT1，以及 INTACT RNA 定序。(B) 在蕈狀體達成成蟲期專一剔除 *Hr38* 與 *sr* 的作法示意：TRiP 收藏的 AttP2 插入品系與遺傳背景對照品系 BDSC36303，與 *tub-gal80ts; R14H06-gal4* 雜交，子代在 18 °C 養大，於短期與長期記憶訓練前 24 小時移到 29 °C。(C) 箱型圖顯示蕈狀體專一 Hr38-RNAi、sr-RNAi 及其各自遺傳背景對照的天真（N）與受訓（T）求偶指數，以雙尾 Mann-Whitney 檢定。(D) 長條圖顯示由 CI 導出的對應記憶指數（MI）；MI 之間的顯著性以 10,000 次重抽的雙尾隨機化檢定判定。(E) 箱型圖顯示在蕈狀體剔除後會消除長期記憶之候選基因的天真與受訓求偶指數，並附一個對照範例。(F) 陽性命中依功能的分類。(G) 各來源類別（A、B、C、C>80% WTT1 群以及 INTACT RNA 定序）中陽性命中佔受測候選基因的百分比。

**解讀：**

- **⚠️ D 格左半有一個論文完全沒有提的結果：剔除 *Hr38* 讓短期記憶指數從 23.7 升到 30.3，p ＝ 0.0186。** 這個 p 值是圖上自己標的，而且是三組裡唯一達到顯著的一條線（*sr* 是 0.0782）。正文的寫法是「we observed defects **only in LTM and not in STM** compared to genetic background controls」——**「沒有缺損」成立，「沒有差異」不成立。** 而且方向是**增強**。本頁把它與圖 2D 的 CXM 短期組（25.2 → 33.7，p ＝ 0.3226）並列：**兩個會破壞長期記憶的操作，都讓短期記憶分數往上走。** 這是一個可被檢驗的觀察，論文兩處都只寫「不受影響」。
- **⚠️ F 格的分類與正文對不上三個地方，而且圖上少了一個基因。** 圓餅圖的五類剛好是 16 個：泛素 3（*mei-P26*、*msl-2*、*CG11700*）、轉錄 6（*sr*、*Hr38*、*CG31301*、*cpo*、*pan*、*fs(1)h*）、突觸 2（*svr*、*cora*）、訊號 2（*sdt*、*pyd*）、其他 3（*LysRS*、*CG2915*、*CG17691*）。**正文卻寫「signaling (MAPK-*CG7378*, WNT-*pan*), transcription (Hr38, sr, cpo, fs(1)h), ubiquitination (CG2915, CG17691, CG11700), and synapses (svr and coracle)」**：(a) *CG7378* 不在圓餅圖裡，也不在 E 格的受測格裡（它只出現在 A 格的候選熱圖，屬 C 群）；(b) *pan* 正文歸訊號、圖歸轉錄；(c) *CG2915* 與 *CG17691* 正文歸泛素化、圖歸「其他」。**以圖 7F 為準時，16 個裡沒有 *CG7378*——但「以圖為準」在這裡並不乾淨，因為圖與圖之間也對不上。** 圖 7G 的 C 群命中率剛好是 **0.50**（紅藍交界壓在格線上，正文亦寫 50%），而 C 群有 18 個候選，50% ＝ **9 個命中**；圖 7F 的 16 個裡屬於 C 群的只有 8 個（*cora*、*pyd*、*sdt*、*cpo*、*mei-P26*、*LysRS*、*pan*、*fs(1)h*）。**要湊到 9 個，只能把正文點名、而圖 7E／7F 都缺席的 *CG7378* 算進去。** ※ 推論：圖 7G 的比率只在「排除 *LpR1*／*Smox*／*Ten-a*、且納入 *CG7378*」這一種算法下自洽，而那會得到 17 個命中，與摘要和圖 7F 的 16 都衝突。
- **E 格是全篇最該被仔細看的一格，因為它把「命中」的判準攤開了。** 對照組的 p 值是 **3.95e-09**，而被判為命中的 17 個基因的 p 值分布在 0.0679 到 0.982 之間。**換句話說，判準是「不顯著」，而不是「效果變小」。** 其中 *pyd*（0.0679）、*pan*（0.0768）、*mei-P26*（0.078）、*CG31301*（0.115）四個落在邊界，樣本數每組由 15 到 52 隻不等（這四格是 29–52）。**這些格子更像是檢定力不足，而不是記憶消失**（詳見限制 12）。
- **G 格是本圖最有說服力的一格，而它的說服力來自梯度不是來自單一數字。** C 群 50%、INTACT 43%、C>80% WTT-1 30%、B 群 17%、A 群 14%。**命中率隨「離蕈狀體受訓細胞的距離」單調下降**，這個排序不容易用偶然或用上述的判準問題解釋（判準問題會對五個來源一視同仁地放寬）。**不過「C>80% WTT-1」反而比 C 群低（30% 對 50%），與直覺相反**——那一組是刻意挑「只在受訓細胞高表現」的基因，命中率卻掉了二十個百分點，論文只在正文寫「did not increase the number of positive hits under this approach」，沒有解釋。
- **B 格的流程圖要與補充圖 S8 對照才看得出問題。** B 格畫的是 *Hr38* 與 *sr* 那一組的條件（18 °C 養、訓練前 24 小時升 29 °C）；**但其餘 46 個候選不是在這套條件下篩的**：S8 的 A–H 八格各用不同的驅動品系、著陸位點、RNAi 來源與發育溫度，對照也跟著換（見限制 9）。**主圖只畫了最乾淨的那一組流程。**

### 圖 8：Hr38 與 sr 結合蕈狀體專一的 TIG，並可能是 CrebB 的目標

![Jones 2025 圖 8](../../assets/jones2025-fig8.jpg)

<small>圖片出處：Jones SG, Gil-Martí B, Sacristán-Horcajada E, et al. *Nature Communications* 16:9320 (2025)，Figure 8。CC BY 4.0，原文授權可重製；doi: [10.1038/s41467-025-64379-x](https://doi.org/10.1038/s41467-025-64379-x)。</small>

> **原圖說（Figure 8，逐字）：** *Hr38* and *sr* bind MB-specific TIGs and are potential CrebB targets. Normalized transcript levels of **A** *Hr38* and **B** *sr*. Significance differences identified from differential expression analysis between trained and time-of-day matched naïve flies are indicated (N = 3, Wald's test, *FDR < 0.1). Black bars indicate nighttime. Real-time quantitative PCR analysis of **C** *Hr38* and **D** *sr* induction after STM and LTM training. Statistical significance was determined using a two-tailed t-test, N = 3, p values are indicated. **E** *Hr38* and *sr* genomic tracks displaying MB chromatin accessibility (ATAC-seq—top panel), CrebB binding signal (ChIP-seq—middle panel), and transcript isoforms of *Hr38* and *sr* (bottom panel). Regions that overlap between CrebB binding signal and accessible MB chromatin are highlighted in light green. **F** Overlap of binding sites in regions of accessible MB chromatin for the transcription factors (TFs) Hr38, CrebB and Sr with training induced genes (TIGs) identified in the MB during LTM formation. **G** Relative z-score induction during LTM formation for all TF-bound MB TIGs, MB TIGs bound by two or more TFs, CrebB-bound only, or Sr-bound only. P values were determined using a two tailed t-test (n values are indicated, *p < 0.05). Black bars indicate nighttime. **H** Percentage of the top 20 genes from the clusters A, B and C that were bound by Hr38, CrebB, and/or Sr. All error bars indicate the standard error of the mean.

**圖說中譯：** Hr38 與 sr 結合蕈狀體專一的 TIG，並且可能是 CrebB 的目標。(A) *Hr38* 與 (B) *sr* 的正規化轉錄本量；受訓與同一時刻天真果蠅之間的差異顯著性標於圖上（N ＝ 3，Wald 檢定，\*FDR < 0.1）。黑色長條代表夜間。(C) *Hr38* 與 (D) *sr* 在短期與長期記憶訓練後誘導的即時定量 PCR 分析；雙尾 t 檢定，N ＝ 3，圖上標出 p 值。(E) *Hr38* 與 *sr* 的基因體軌跡，顯示蕈狀體染色質可及性（ATAC-seq，上）、CrebB 結合訊號（ChIP-seq，中）與兩者的轉錄本異構物（下）。CrebB 結合訊號與蕈狀體開放染色質重疊的區域以淺綠標示。(F) 轉錄因子 Hr38、CrebB、Sr 在蕈狀體開放染色質區域的結合位，與長期記憶形成期間在蕈狀體指認出的訓練誘導基因（TIG）之重疊。(G) 所有被轉錄因子結合的蕈狀體 TIG、被兩個以上轉錄因子結合者、只被 CrebB 結合者、只被 Sr 結合者，在長期記憶形成期間的 z 分數相對誘導；雙尾 t 檢定（n 標於圖上，\*p < 0.05）。(H) A、B、C 三群的前 20 個基因中被 Hr38、CrebB 與／或 Sr 結合的百分比。

**解讀：**

- **C 與 D 兩格是全篇最有份量的兩格，理由是「方法獨立」。** 定序與 qPCR 是兩套完全不同的量測；而且它們同時做了一個更強的對照——**短期記憶訓練後不誘導**（p ＝ 0.43、0.88），長期記憶訓練後誘導（p ＝ 0.0029、0.011）。**「訓練了但沒形成長期記憶就不誘導」比「訓練後誘導」強得多**，因為它排除了單純的操作壓力與社交接觸。
- **第六條判準：三個轉錄因子的結合廣度差了五倍，而標題給 Hr38 與 sr 對等的位置。** 把 F 格的范氏圖拆開（74＋63＋6＋6＋2＋33＋122 ＝ 306 ✓）可得：**CrebB 結合 235 個（佔 756 個蕈狀體 TIG 的 31%）、Sr 結合 220 個（29%）、Hr38 只結合 47 個（6.2%）。** 論文只報「306 個被三者之一結合、其中半數以上被兩個以上結合」，沒有拆開單一轉錄因子的份量。
- **G 格少了一格，而少的那一格正好說明上一點。** 四張小圖分別是全部 306、兩個以上 163、只被 CrebB 74、只被 Sr 63——**沒有「只被 Hr38」那一格，因為它只有 6 個基因。** 論文沒有說明為什麼缺這一格。
- **E 格量的是天真果蠅的染色質，不是受訓果蠅的。** 方法寫明 ATAC-seq 的兩個重複都取自**天真**公蠅（對應訓練起始後 1 小時）。**所以這張軌跡圖支持的是「這兩個基因的啟動子在蕈狀體裡本來就開著、隨時可被打開」，不是「訓練打開了它們的染色質」。** 這其實是個合理且有趣的論點（解釋為什麼它們能在一小時內大幅誘導），**但圖與圖說都沒有標明樣本是天真的**，讀者很容易讀反。
- **對過度解讀踩煞車：F 與 G 兩格畫的是「可及性 ∩ 他處的結合」，不是蕈狀體裡的結合。** ChIP-seq 來自胚胎或前蛹的**全生物體**，與蕈狀體 ATAC 的開放區取交集。論文說這個作法「不太可能產生偽陽性」——**但開放染色質是結合的必要條件，不是充分條件**：一個在胚胎被結合、在蕈狀體剛好開放的位點，完全可能在蕈狀體裡沒有被結合。**這是本篇唯一一處措辭明顯超出資料的地方。**
- **A 與 B 兩格的縱軸量級差了四倍以上，放在一起看會高估 *sr*。** *Hr38* 在 1hDT 的蕈狀體峰值約 **30,000** 個正規化計數（點正好落在刻度上），*sr* 的對應點約 **6,800**（※ 本庫量測；B 格只標了 6,000 這一個刻度，資料點在其上方），**倍率約 4.3 倍**；兩張圖的曲線形狀相似，但絕對量不在同一個量級。論文把兩者並稱，沒有提這個差距。
- **⚠️ 補充圖 S10 推翻了討論裡的一句話。** 討論寫「in our study using courtship conditioning we **only detected *Hr38* and *sr***」。但 S10A 上，***CG14186*、*Cdc7*、*CrebA* 三個也帶著代表「蕈狀體誘導、FDR < 0.1」的橘色星號**（本庫以 320 dpi 重繪該頁逐格放大確認）；而且論文自己在「與其他資料集的交集」一節就寫過「This included the ARGs *Hr38*, *sr*, and *CrebA*」。**另記一個論文沒有著墨的陰性結果：*CrebB* 自己的轉錄量全程平坦、一個星號都沒有**——CREB 的調控在活化而不在轉錄量，這一點 S10A 看得很清楚。
## 相關

- 細胞與構造：[[e-kenyon-cell]]、[[e-mushroom-body]]
- 基因與受體：[[e-rutabaga]]（本篇的 *Adcy1^2080^* 即此基因）、[[e-dopamine-receptor]]（*Dop1R2* 在本篇是蕈狀體身分標記之一）
- 品系與工具：[[e-mb247-gal4]]、[[e-r14h06-gal4]]、[[e-gal80ts]]、[[e-tnt]]
- 概念：[[c-memory-consolidation]]、[[c-camp-signaling]]、[[c-memory-engram]]、[[c-performance-index]]（本篇的 CI／MI 與庫內的 PI 不可並比）
- **直接的續作：[[s-jones-2026-bap60-swi-snf-ltm]]**（同實驗室、同一套求偶制約與 INTACT 流程。本篇問「訓練誘導了哪些基因」，續作問「誰讓它們被誘導」，答案是 SWI/SNF 的次單元 Bap60；續作也沿用本篇定出的 *Hr38* 與 *sr*。⚠️ 兩篇不是互相獨立的證實，見續作的限制 11）
- 概念：[[c-transcriptional-memory-trace]]（本頁與續作是這一頁的兩篇來源）
- 直接相關的來源：[[s-wang-2023-forgotten-memory-retrieval]]（庫內另一篇做蛋白質合成抑制的）、[[s-zimmerman-2026-larval-mb-laterality]]（同樣用 R14H06-GAL4，但在幼蟲）、[[s-kaldun-2025-dop1r2-memory-phases]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-matsuno-2026-age-related-memory-generalization]]
- [[e-canton-s]]（本篇是 Canton-S／Oregon-R 混合背景，不是純 Canton-S）
- [[numbers]] — 本篇貢獻了轉錄體的基因計數、CXM 與 RNAi 的記憶指數、以及三個轉錄因子的結合廣度
- 待開頁面：[[c-courtship-conditioning]]（求偶制約；[[s-kurata-2026-clock-neuron-octopamine-ltm]] 於 2026-12-04 成為第二篇使用者，已開頁）、[[e-intact]]（標記細胞核分離法；[[s-jones-2026-bap60-swi-snf-ltm]] 於 2026-12-04 成為第二篇使用者，已開頁）、`e-camel`（CREB 活化報告子）、[[e-creb]]（2026-12-10 已開頁）、`e-hr38`、`e-sr`、[[c-activity-regulated-gene]]（神經活動調控基因；2026-12-04 開頁）、`e-atac-seq`、`e-smart-seq2`、`e-diopt`

## 出處

Jones, S. G., Gil-Martí, B., Sacristán-Horcajada, E., Edison, A. C., Butler, E. F., Miandashti, N., Roselli, C., Turiégano, E., Boto, T., Kramer, J. M., and Martin, F. A. (2025). A memory transcriptome time course reveals essential long-term memory transcription factors. *Nature Communications* 16, 9320. doi: [10.1038/s41467-025-64379-x](https://doi.org/10.1038/s41467-025-64379-x)（CC BY 4.0）

本機 PDF：`papers/2025-A memory transcriptome time course reveals essential long-term memory transcription factors.pdf`（18 頁，正文）。補充圖 S1–S13 的 PDF（16 頁）本庫已取得並用於本頁的限制 9、11e、11f 與圖 8 解讀；Supplementary Data 1–12（xlsx）未下載。

本篇為 **CC BY 4.0 開放取用**，圖片與全文 PDF 依授權可自由使用與散布；本庫仍逐圖標明出處。全文免費閱讀：<https://pmc.ncbi.nlm.nih.gov/articles/PMC12572301/>
