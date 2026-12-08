---
title: "In vivo autofluorescence lifetime imaging of spatial metabolic heterogeneities and learning-induced changes in the Drosophila mushroom body"
citation: "*eLife* 14: RP106040 (2026). doi: 10.7554/eLife.106040 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12885480/)（CC BY 開放取用）"
created: 2026-12-04
updated: 2026-12-04
tags: [source, active, mb-memory-dynamics]
confidence: medium
---
<!-- 本機 PDF：papers/2026-In%20vivo%20autofluorescence%20lifetime%20imaging%20of%20spatial%20metabolic%20heterogeneities%20and%20learning-induced%20changes%20in%20the%20Drosophila%20mushroom%20body.pdf -->

# In vivo autofluorescence lifetime imaging of spatial metabolic heterogeneities and learning-induced changes in the *Drosophila* mushroom body

**以活體自發螢光生命期成像看果蠅蕈狀體的代謝空間差異與學習造成的改變**

| 項目 | 內容 |
|---|---|
| **出處** | *eLife* 14: RP106040 (2026). doi: 10.7554/eLife.106040 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12885480/)（CC BY 開放取用） |
| 日期 | 送審 2025-01-28；預印本 2025-01-29；審查後預印本 2025-03-31；審查後預印本修訂 2026-01-13；**正式版（Version of Record）2026-02-09**。PDF 內嵌建立日期 2026-02-09。**PDF 頁尾的 running head 仍印「eLife 2025;14:RP106040」**，與正式版年份不同（eLife 新制下預印本與正式版共用一個編號） |
| 通訊作者 | Pierre-Yves Plaçais（pierre-yves.placais@espci.fr）與 Auguste Genovesio（auguste.genovesio@ens.psl.eu）。PDF 只有英文名 |
| 作者 | 共 6 人：Philémon Roussel、Mingyi Zhou、Chiara Stringari、**Thomas Preat**、**Pierre-Yves Plaçais**、Auguste Genovesio。PDF **沒有標示共同第一作者**。**與本庫有關的作者：Preat 與 Plaçais 是 [[s-frances-2026-sugar-sensor-ltm]] 的兩位共同指導者**，兩篇出自同一個實驗室（ESPCI 的 Energy & Memory 組） |
| 機構 | 三個單位：1 Computational Bioimaging and Bioinformatics, IBENS, 巴黎高等師範學院（ENS）／CNRS／INSERM／PSL；2 Energy & Memory, Brain Plasticity Unit, ESPCI／CNRS／PSL；3 Laboratory for Optics and Biosciences, 巴黎綜合理工學院／CNRS／INSERM／Institut Polytechnique de Paris |
| 資料庫 | 影像資料（FLIM、標記影像與儀器響應函數）存放於 EMBL-EBI 的 **BioStudies，編號 S-BIAD1528**。分析程式碼公開於 **https://github.com/biocompibens/MB-FLIM** |
| 補充資料 | 兩類，**本庫只取得其中一類**。(1) **附錄一（Appendix 1，圖 1–12 與補充方法）與附錄二（Appendix 2，表 1–9 的資料集組成）印在本機 PDF 裡（第 25–38 頁），已逐項使用。** (2) **圖補充（figure supplement）六張與影片五段未取得**：Figure 1—FS1、1—FS2、2—FS1、3—FS1、4—FS1、4—FS2 與 Figure 1—videos 1–5 只在 eLife 線上版。**本機 PDF 印有這六張圖與五段影片的單行標題**（例如「Figure supplement 2. Influence of Ldh knockdown on f_free and τ_bound around the somata of γ neurons.」），**但沒有完整圖說，也沒有任何數值**。**受影響最大的一項：制約對 τbound 的影響（圖 3—FS1c、圖 4—FS1b）與 Ldh 敲低的結果（圖 4—FS2）全部只在那些圖裡，所以本頁登記不到這三組的數值，只能照正文寫「不顯著」** |
| 編輯／審查 | *eLife* 新制（Reviewed Preprint ＋ eLife Assessment）。**審查編輯 Meet Zandawala**（美國內華達大學雷諾分校）。三位審查人的公開評論與作者回覆皆有 DOI（.sa1–.sa4），**姓名未公開**。**eLife Assessment 印在 PDF 首頁**：評為「valuable」、證據「solid」，並直接寫明「the FLIM shifts observed after memory formation in α/β neurons are small and only weakly significant, so the ability of FLIM to detect subtle physiological changes still requires further validation」 |

> **本篇為 CC BY 開放取用**（PDF 首頁 Creative Commons Attribution License），圖片與 PDF 可自由使用與散布，仍逐圖標明出處與授權。

---

## 為什麼重要

**這是庫內第一篇把「腦在燒什麼燃料」當成主要讀數的來源。** 其餘各篇來源的讀數幾乎都是四種：行為分數、鈣訊號、電生理記錄、連結體突觸數。碰過能量代謝的只有 [[s-frances-2026-sugar-sensor-ltm]]（`grep -ril '丙酮酸|糖解|粒線體|代謝速率' wiki/sources/` 只命中本頁、該頁與 [[s-jones-2025-memory-transcriptome-time-course]]，而後者量的是基因表現、不是代謝物），而那篇只把丙酮酸與葡萄糖的代謝速率當成一條支線的佐證；該頁自己寫著「本庫沒有任何一篇量過這個，所以本頁對那一側的評價能力有限」。本篇補的正是這個缺口——**而且補得不完整**，因為它量的不是丙酮酸，是另一個東西（見下）。

**第二，它量的是一個「不用動基因」就能拿到的訊號，這在方法論上是本庫沒有過的類型。** 庫內凡是以「某個分子的濃度或狀態」為讀數的活體量測，都要先把感測蛋白（GCaMP、Pyronic、EPAC 等）送進特定細胞，所以讀數的空間範圍等於驅動品系的範圍（不需要感測蛋白的活體讀數庫內也有，例如 [[s-hige-2015-heterosynaptic-plasticity]] 的全細胞記錄，但那是逐顆細胞的電訊號，不是代謝物）。NAD(P)H 本來就在每一顆細胞裡、本來就會發螢光，**所以這套方法一次就把整顆中央腦都量了**，再用螢光標記去劃分哪一塊是哪一塊。代價是它分不開神經元與纏在神經元外面的膠細胞——這一點本篇自己承認，而且無法用對照排除。

**第三，它把「α/β、α′/β′、γ 三型 Kenyon 細胞分工不同」這個庫內到處當前提用的說法，推到了代謝這一層。** 庫內的分工證據一向是行為（阻斷哪一型會壞掉哪一種記憶）與活動（哪一型對什麼刺激放電），見 [[e-kenyon-cell]]。本篇量到三型的**基礎**代謝指紋就已經不同（α/β 0.730 > α′/β′ 0.715 > γ 0.701，α/β 與 γ 之間顯著），而這是在沒有任何訓練的果蠅身上量到的。

**第四，也是決定本頁每一句份量的一點：本篇的核心主張是「這個方法測得到」，不是「學習讓 α/β 改用氧化磷酸化」。** 學習相關的位移只有一格顯著，**而且 p ＝ 4.99×10⁻²**——eLife 的公開評估直接寫「small and only weakly significant」。作者自己在討論裡也說這個結果「underscores the need for further investigations to confirm the existence of this shift」。**把本篇讀成「已經證明記憶形成伴隨代謝轉向」會比論文自己的說法強一大截。**

## 論文摘要（原文與中譯）

> **Abstract（原文逐字）：** Neuronal energy regulation is increasingly recognized as a critical factor underlying brain functions and their pathological alterations, yet the metabolic dynamics that accompany cognitive processes remain poorly understood. As a label-free and minimally invasive technique, fluorescence lifetime imaging (FLIM) of coenzymes NADH and NADPH (collectively referred to as NAD(P)H) offers the possibility to resolve cellular metabolic profiles with high spatial precision. However, NAD(P)H FLIM's capacity to detect subtle variations in neuronal metabolism has not been demonstrated. In this study, we applied NAD(P)H FLIM to map the metabolic profiles of *Drosophila* neurons in vivo across multiple scales, focusing on the primary centers for associative memory: the mushroom bodies (MBs). At a broad scale, we obtained an overview of the metabolic signatures of the main brain tissue and identified a marked difference between neuropil and cortex areas. At a finer scale, our findings revealed notable heterogeneity in the basal metabolic profiles of distinct MB neuron subtypes. Measurements performed after associative olfactory learning also uncovered a low-magnitude subtype-specific metabolic shift associated with memory formation, suggesting the utility of NAD(P)H FLIM in detecting physiology-driven changes linked to brain function. These results establish a promising framework for studying the spatial heterogeneities and the dynamics of cerebral energy metabolism in vivo.

**中譯**（本節為忠實翻譯，非自撰內容）：神經元的能量調節，愈來愈被認為是支撐腦功能、以及腦功能病理性改變的關鍵因素，然而伴隨認知歷程的代謝動態仍然所知甚少。螢光生命期成像（FLIM）是一種**無須標記、侵入性極低**的技術，用它來看輔酶 NADH 與 NADPH（合稱 NAD(P)H），有可能以很高的空間精度解析細胞的代謝輪廓。然而，**NAD(P)H FLIM 能不能偵測到神經元代謝的細微變化，至今沒有被證明過。** 在本研究中，我們用 NAD(P)H FLIM 在活體果蠅身上跨多個尺度繪製神經元的代謝輪廓，重點放在聯結式記憶的主要中樞：蕈狀體（MB）。在大尺度上，我們得到了主要腦組織代謝特徵的概觀，並指出**神經氈與皮質區之間有明顯差異**。在細尺度上，我們的發現揭示了不同蕈狀體神經元亞型在**基礎代謝輪廓上有可觀的異質性**。在聯結式嗅覺學習之後所做的量測，也揭露了一個**幅度很低、具亞型專一性、與記憶形成相關的代謝位移**，這顯示 NAD(P)H FLIM 在偵測與腦功能相關的、由生理驅動的改變上有其用處。這些結果為在活體中研究腦能量代謝的空間異質性與動態，建立了一個有希望的框架。

> **eLife Assessment（原文逐字，印在 PDF 首頁）：** This valuable study uses NAD(P)H fluorescence lifetime imaging (FLIM) to map metabolic states in the *Drosophila* brain. The authors reveal subtype-specific metabolic profiles in Kenyon cells and report learning-related changes, supported by solid evidence and careful methodology. However, the FLIM shifts observed after memory formation in α/β neurons are small and only weakly significant, so the ability of FLIM to detect subtle physiological changes still requires further validation. Nevertheless, this work provides a strong starting point and demonstrates the promising potential of FLIM for probing neural metabolism in vivo.

**中譯**（本節為忠實翻譯，非自撰內容）：這是一份**有價值的**研究，用 NAD(P)H 螢光生命期成像（FLIM）繪製果蠅腦中的代謝狀態。作者揭示了 Kenyon 細胞具有亞型專一的代謝輪廓，並報告了與學習相關的改變，由**紮實的**證據與審慎的方法學支持。然而，**在 α/β 神經元上於記憶形成後觀察到的 FLIM 位移很小、而且只是勉強顯著**，所以 FLIM 偵測細微生理變化的能力仍需進一步驗證。儘管如此，這份工作提供了一個有力的起點，並展示了 FLIM 在活體探測神經代謝上的潛力。

---

## 科普文

想知道一家工廠現在是不是在趕工，最直接的辦法是走進去看。但如果這家工廠不准進去呢？還有一招：**看它的電表**。

腦就是那家不准進去的工廠。果蠅學會「這個味道之後會被電」的那一瞬間，牠腦裡某幾群細胞開始做一件耗能的事——把一段暫時的經驗寫成比較持久的紀錄。**我們很想知道那幾群細胞當時在燒什麼燃料、燒得多凶，但不能把腦切開來看，因為切開了就不是「正在學習」的腦了。** 這篇論文試的就是一支「不用進工廠就能讀電表」的方法。

### 這支電表是什麼

細胞把糖變成能量的時候，中間會用到一個叫 **NADH** 的分子當搬運工。NADH 有一個很方便的性質：**它自己會發光**——用特定波長的雷射照它，它會回發出微弱的螢光。這種「細胞本來就有、不用另外加東西」的光，叫做**自發螢光（autofluorescence）**。

直接量「發出多少光」不行，因為光在腦組織裡會被散射，看起來暗可能只是埋得比較深。所以作者量的不是亮度，是**光熄滅得多快**——這叫**螢光生命期（fluorescence lifetime）**。這個量很有用，因為 NADH 在細胞裡有兩種狀態：**自由漂著的**，和**被酵素抓住的**。自由的那一種光熄得快（約 0.4 奈秒），被抓住的熄得慢（1 到 5 奈秒）。把量到的熄滅曲線拆成「快的一份加慢的一份」，就能算出**自由的那一份佔多少比例**。這個比例在本文裡一路寫作 **f_free**，是全篇最重要的數字。

f_free 為什麼有意義？因為細胞產能有兩條路：**糖解（glycolysis）**，在細胞質裡快速但效率低；**氧化磷酸化（OXPHOS）**，在粒線體裡慢但效率高。既有研究（在培養細胞與組織切片上做的）顯示，**f_free 愈高，表示細胞愈偏向糖解；f_free 愈低，表示愈偏向粒線體**。另一個數字 **τ_bound**（被抓住那一份的生命期）意思比較模糊，大致反映「抓住 NADH 的是哪些蛋白質」，本文對它的解讀一直很保留。

**所以這支電表讀的不是「用了多少電」，而是「走的是哪一條電路」。** 這一點要先記住，後面每一個結果都是這個意思。

### 從整顆腦看到一型細胞

作者把尺度一層一層縮小，像用望遠鏡慢慢對焦。

**第一層，整顆中央腦。** 果蠅的腦大致分成兩種區域：細胞本體聚集的**皮質**，和神經纖維交織、突觸都在那裡的**神經氈（neuropil）**。兩者的代謝指紋明顯不同，而**分得最開的是 τ_bound，不是 f_free**。另外在神經氈裡還看得到一層一層的紋路，作者判斷那大概是包著神經束的膠細胞與氣管——但這一句他們自己標明是「依目視的定性判斷」。

**第二層，蕈狀體的四塊。** 蕈狀體（mushroom body）是果蠅學習記憶的主要中樞，形狀像一束香菇：後面是細胞本體與接收氣味輸入的**萼（calyx）**，往前拉出一條**柄（peduncle）**，再分岔成**垂直葉**與**水平葉**。四塊比下來，f_free 沒有差別（五隻果蠅，p ＝ 0.21），**τ_bound 則是後面那一塊明顯比其他三塊高**。

**第三層，細胞本體對萼。** 第二層的「後面那一塊」其實混了兩種東西——細胞本體和萼——因為在那個解析度下分不開。於是作者做了一件比較費工的事：拿 **165 張蕈狀體影像（來自 102 隻果蠅）**疊出一個「平均形狀」的模板，再在模板上畫出「這裡是細胞本體、那裡是萼」兩塊遮罩；之後每拍到一隻新果蠅，就把模板變形套到牠身上，用遮罩去切。這樣一來，**萼的 f_free 明顯比細胞本體高（0.746 對 0.682）**——照前面的解讀，萼那一帶比較偏糖解。

**第四層，三型 Kenyon 細胞。** 蕈狀體的主力細胞叫 **Kenyon 細胞（KC）**，一側約兩千顆，分成 α/β、α′/β′、γ 三型，公認擔任記憶的不同角色。作者原本想用「哪一型的細胞本體通常長在哪裡」來分區，結果發現**三型的位置分布雖然可以重現，但重疊太多，沒辦法在單一隻果蠅身上畫線切開**。於是改走遺傳路線：用只在某一型細胞核發亮的螢光標記，把 FLIM 訊號限制在那一型周圍。量出來的結果是 **α/β 0.730、α′/β′ 0.715、γ 0.701**，頭尾兩型之間有顯著差異。

### 學習之後

接下來才是真正要問的問題。作者用的是果蠅學界的標準訓練：把約 30 隻果蠅關進管子，吹進第一種氣味的同時給 12 下 60 伏特的電擊，45 秒後吹進第二種氣味、不電。對照組是「不配對」——電擊和兩種氣味都給，但錯開時間，所以學不到關聯。**訓練完 30 分鐘到 1.5 小時之間把果蠅拿去成像。**

結果分兩種。

**第一種：把細胞本體整區、或萼整區當成一塊來看，看不出差別。** 配對組與不配對組的 f_free 幾乎重疊（細胞本體 0.658 對 0.662；萼 0.706 對 0.709）。

**第二種：分型來看，只有 α/β 這一型有差。** 配對組的 f_free 比不配對組低（0.718 對 0.735），γ 型則沒有（0.700 對 0.693，方向還相反一點）。**照 f_free 的解讀，α/β 在訓練之後變得比較依賴粒線體。** 這與已知的分工對得上：單次訓練主要在 γ 型寫下很短暫的記憶，而**中期記憶**（幾小時尺度）靠 α/β，而中期記憶正是被前人證實很耗能量的那一種。

作者還做了一步追問。前人（同一個實驗室，2023 年）指出中期記憶形成時，KC 的粒線體活性上升，燃料來自膠細胞送過來的**丙胺酸（alanine）**；把丙胺酸轉成丙酮酸的酵素叫 **ALAT**。作者在 α/β 細胞裡把 ALAT 敲低，再做同樣的訓練——**學習造成的位移不見了**。作者說這「與該位移倚賴丙胺酸的可能性相符」。

**但這一組有一件事作者自己也點出來了：ALAT 被敲低的果蠅，兩組的 f_free 都整體偏低——不配對 0.684、配對 0.690，而正常果蠅的對應兩組是 0.735 與 0.718。** 也就是說，敲低 ALAT 本身就把這些細胞的代謝基調改掉了，所以「位移消失」有兩種可能：一是丙胺酸這條路真的是位移的來源，二是基調已經被壓到別的地方、位移沒有空間再表現出來。這兩種可能本篇分不開。

### 最容易被誤讀的一點

這篇論文的標題寫的是「learning-induced changes」，讀起來像是「學習造成的代謝改變被看到了」。**但論文自己的主張要弱得多：它示範的是「這支電表靈敏到勉強能讀出這種等級的變化」。**

理由在數字裡。那個唯一顯著的結果，p 值是 **0.0499**——0.05 這條線的內側，再往外一點點就不顯著了。期刊自己的公開評估也直接寫「幅度小、只是勉強顯著」。作者在討論裡的用詞是「位移的幅度相對於 f_free 的量測變異顯得不大」，並說本研究的貢獻之一是**給後人一個樣本數的下限參考**。

換句話說，這篇論文的價值在於它**把一支新的量尺架起來，並老實地標出這支尺的刻度有多粗**。至於「記憶形成時 α/β 細胞到底改燒什麼」，它給的是一個方向，不是一個結論。

---

## 專業文

### 一、概述

**主要問題：** NAD(P)H 螢光生命期成像（FLIM）能不能在**活體**腦中偵測到與認知歷程相伴的、幅度細微的代謝變化？具體地說，用這套無標記的方法，能不能在果蠅蕈狀體裡看出(1)不同組織與不同神經元亞型的基礎代謝差異，以及(2)單次嗅覺嫌惡制約之後的代謝位移？

**重要性：** 本庫的生理讀數全部依賴基因編碼的感測器，因而只能量「事先決定要量的那一種代謝物」、而且只能在做得了基因操作的物種上做。NAD(P)H 自發螢光是細胞內既有的訊號，**它提供的是代謝的整體讀數而非單一代謝物**，而且原則上可以用在非模式物種上。作者對本篇的定位用詞是「this novel application」與「Our pioneer investigation」，並寫 NAD(P)H FLIM「its application to the brain has been so far limited」——**原文沒有宣稱這是昆蟲腦的第一次**，本篇自己也引用了 Wetzker & Reinhardt 2019（果蠅組織的 NAD(P)H FLIM）。本庫不替它加上「第一次」。

**發表當時的領域現狀（2026 年）：** NAD(P)H FLIM 的理論基礎（自由／結合態生命期的分離）由 Lakowicz 等 1992 建立；f_free 與糖解／氧化磷酸化平衡的關聯在體外與離體的多種情境下被驗證（代謝擾動：Zheng 2010、Stringari 2012b 等；細胞分化：Guo 2008、Stringari 2012a；癌化：Bird 2005、Skala 2007、Rück 2014）。在**活體腦**中，先前只用它量過強度大、範圍廣的擾動：缺氧（Yaseen 2013）與藥理介入（Yaseen 2017、Gómez 2018）。另一邊，果蠅蕈狀體與能量代謝的關聯由同一實驗室的三篇建立：KC 粒線體能量通量上升對中期與長期記憶的必要性（Plaçais 2017）、其時空動態（Comyn 2024）、以及燃料來自皮質膠細胞或星狀膠細胞送來的丙胺酸（Rabah 2023）。**那三篇都用基因編碼的代謝感測器，而且本庫都沒有收。** 本篇要問的是：換成無標記的讀數，同一件事看不看得見。

### 二、方法

```mermaid
flowchart TD
  A["果蠅：1–4 日齡<br/>**只用雌蠅**（體型較大）<br/>18 °C、60% 濕度、12/12 光週期"] --> B{要不要訓練}
  B -->|天真| D
  B -->|制約| C["單循環嗅覺嫌惡制約<br/>約 30 隻一組，氣流 2 l/min<br/>配對：氣味 A 1 min ＋ 12 × 60 V／1.25 s 方波（每 5 s 一下）<br/>→ 45 s → 氣味 B 1 min 不電<br/>不配對：電擊結束後 2 min 才放第一個氣味<br/>A ＝ 3-辛醇、B ＝ 4-甲基環己醇，石蠟油稀釋至 2.79×10⁻¹ g/l"]
  C --> D["活體製備<br/>牙科膠黏在載片上、**不麻醉**<br/>開頭殼、移除上方氣管<br/>人工血淋巴 90 µl"]
  D --> E["雙光子 FLIM 取像<br/>Leica SP8 DIVE-FALCON<br/>HC-IRAPO 25× NA 1.0 水鏡<br/>NAD(P)H：激發 740 nm、收光 420–500 nm、TCSPC<br/>DsRed／mCherry：740 nm／600–640 nm；GFP：910 nm／500–550 nm<br/>雷射 14%（物鏡出口約 9 mW）<br/>每 x-y 面平均 30 次掃描 → 每像素 150–300 光子<br/>**訓練後 30 min–1.5 h 之間取像**"]
  E --> F["FLIM 前處理<br/>剔除光子數 > Q3＋3×IQR 的體素（氣管與邊界假影）<br/>空間合併：5×5×1 去四角 ＝ 21 體素的圓盤<br/>合併後光子數 ≤ 500 的體素剔除"]
  F --> G["雙指數擬合（最大概似，2I* 為目標函數）<br/>d(t) ＝ f_free·exp(−t/τ_free) ＋ (1−f_free)·exp(−t/τ_bound)<br/>**τ_free 固定 0.4 ns**；T ＝ 12.5 ns（80 MHz）；129 個時間格<br/>Nelder-Mead，每條曲線重跑 5 次取 2I* 最小者<br/>2I* > 200 或 f_free < 0.2 的體素剔除<br/>加速：先在 X-Y 降採樣 3 倍估 Δt，取中位數後固定"]
  G --> H["區域劃分：三條路"]
  H --> H1["全腦（資料集 1）<br/>手畫分隔面 ＋ Li／Otsu 門檻<br/>切成 柄／垂直葉／水平葉／後部（細胞本體＋萼）"]
  H --> H2["模板路線（資料集 2、5）<br/>165 張 MB-DsRed（102 隻）建模板<br/>SyGN：剛體→仿射→微分同胚（SyN）<br/>梯度步長 0.2、更新場平滑 3、位移場平滑 1、8 輪<br/>遮罩由資料集 4（32 張／19 隻）以三類 multi-Otsu 取得"]
  H --> H3["亞型路線（原文只列資料集 6–9）<br/>亞型專一核標記直接當遮罩<br/>σ ＝ 0.5 µm 平滑 ＋ Li 門檻，去除 < 1 µm³ 的團塊，再 Li 一次<br/>※ 資料集 10 的分割方式全篇未交代"]
  H1 --> I["每隻果蠅取區域內平均（within-subject average）<br/>→ ANOVA 與 t 檢定（多重比較用 Bonferroni）"]
  H2 --> I
  H3 --> I
```

**驅動品系與報導子（方法節 Key resources table）：** 全部 KC 用 `MB010B`（BDSC #68293）；α/β 用 `MB008B`（#68291，見 [[e-mb008b]]）；α′/β′ 用 `MB005B`（#68306）；γ 用 `MB009B`（#68292）——四條都是 Aso 等 2014 的 split-GAL4（[[e-split-gal4]]）。報導子為 `UAS-Stinger`（#84277，核定位 GFP）、`UAS-mCherry-NLS`（#38424）、`UAS-Ldh^RNAi^`（HMS00039，#33640）、`UAS-ALAT^RNAi^`（GD9174，VDRC 32681，第三染色體插入），以及 `MB-DsRed`（Riemensperger 等 2005，KC 專一的細胞質紅色標記）。

**十個資料集的組成（附錄二表 1–9，本機 PDF 內）：**

| 資料集 | 內容 | 隻數 | 影像數 | X-Y／Z 平均解析度 |
|---|---|---:|---:|---|
| 1 | 全腦，MB-DsRed，天真 | 5 | 5 | 0.74／2.00 µm |
| 2 | 單側後部（細胞本體＋萼），MB-DsRed，天真 | 17 | 31 | 0.40／2.00 µm |
| 3 | 建模板用：MB-DsRed ＋ 亞型核標記 | 102 | 165 | 0.35／0.60 µm |
| 4 | 建遮罩用：`MB010B>Stinger` ＋ MB-DsRed | 19 | 32 | 0.38／0.60 µm |
| 5 | 單側後部，MB-DsRed，**制約**（不配對 15／配對 16） | 31 | 31 | 0.39／2.00 µm |
| 6 | 亞型核標記，天真（α/β 13、α′/β′ 15、γ 15） | 43 | 79 | 0.38／4.00 µm |
| 7 | γ 核標記，`Ldh` 敲低 12 對照 12 | 24 | 24 | 0.37／2.00 µm |
| 8 | **α/β 核標記，制約**（不配對 18／配對 19） | **37** | **39** | 0.38／2.00 µm |
| 9 | γ 核標記，制約（不配對 11／配對 12） | 23 | 23 | 0.39／2.00 µm |
| 10 | **α/β 核標記 ＋ ALAT 敲低，制約**（不配對 18／配對 17） | **35** | **35** | 0.39／2.00 µm |

> 隻數與影像數照**附錄二**的表填。**方法節正文對資料集 8 與 10 的描述與附錄二的表對不上**（8：正文「40 images from 38 flies」vs 表 7「37 隻／39 張」；10：正文「23 images from 23 flies」vs 表 9「35 隻／35 張」），見「問題與限制」第 7 條的不一致總表。本表以附錄二為準，因為圖 4c 與圖 5 的 n 值與附錄二相符而與方法節正文不符。

**統計（方法節）：** 全部為生物重複。方法節寫「箱線圖的箱子是第一與第三四分位數、橫線是**中位數**、鬚線是最小與最大值」，**但圖 3b、3c、4b、4c、5 的箱子一條鬚線都沒有**（不一致第 14 項）；而**所有圖說報告的數值是平均值 ± 標準差**。Student's t 檢定一律為雙尾、獨立樣本（另有註明者例外，例如圖 1e 與圖 3b 用的是配對樣本）。多重比較報告 Bonferroni 校正後的 p 值。

### 三、結果

#### 3.1 全腦：神經氈與皮質的代謝指紋不同，而分得最開的是 τ_bound

在表現 KC 專一細胞質標記 MB-DsRed 的五隻果蠅身上取全腦 FLIM（資料集 1），逐體素擬合後得到 f_free、τ_bound 與加權平均生命期 τ_mean 的三維分布（圖 1b）。**神經氈的 f_free 較高、τ_bound 較低；皮質（含神經元細胞本體與皮質膠細胞）相反。** 神經氈內另有 f_free 較低、τ_bound 較高的層狀結構；作者判斷那對應於神經氈與神經束外鞘膠細胞的突起以及氣管，**並明寫這是「依目視的定性評估（based on qualitative visual evaluation）」**，沒有以膠細胞標記驗證。

#### 3.2 蕈狀體四區：f_free 看不出差別，τ_bound 看得出

把 MB-DsRed 影像以門檻法加手畫分隔面切成柄、垂直葉、水平葉與後部（細胞本體＋萼）四塊。**f_free 四區之間無顯著差異**（重複量數 ANOVA，F₃,₁₂ ＝ 1.7，p ＝ 0.21）；**τ_bound 有**（F₃,₁₂ ＝ 14.8，p ＝ 2.4×10⁻⁴）。事後三組配對比較：後部 3.67 ± 0.23 ns 高於柄 3.21 ± 0.07 ns（t₄ ＝ 4.7，校正後 p ＝ 2.7×10⁻²）、垂直葉 3.32 ± 0.10 ns（t₄ ＝ 4.0，p ＝ 4.8×10⁻²）與水平葉 3.18 ± 0.09 ns（t₄ ＝ 4.3，p ＝ 3.8×10⁻²），n 皆為 5。

**注意這裡的「後部」是細胞本體與萼的混合**：作者寫明在這個解析度下，細胞質標記分不開皮質區與緊鄰的萼。3.4 節會看到這兩者的 f_free 差距是全篇最大的一個，所以**本節的 f_free 零結果不能讀成「蕈狀體各處代謝相同」**。

#### 3.3 蕈狀體模板：165 張影像、102 隻果蠅

以資料集 3 的 165 張 MB-DsRed 影像建出後部蕈狀體的平均形狀模板（圖 2）。流程為：重取樣為 0.5 µm 等向體素 → 平滑後 Li 門檻、只留最亮的連通物件 → 裁切與置中 → 強度直方圖對齊資料集平均 → 以 SyGN 疊代（取八輪後平均位移最小的那一版）。細胞本體遮罩由資料集 4 的核標記通道經對位、平均、三類 multi-Otsu 二值化取得（σ ＝ 3 µm）；萼遮罩由模板本身二值化（σ ＝ 5 µm）後扣掉細胞本體遮罩。

左右半腦共用一個模板，依據是附錄一圖 2 的檢驗：在 30 張的子集大小下，**混合左右所建的兩個模板之間的差異（11.7 ± 2.0%）顯著小於左右分開所建的（14.4 ± 1.6%；t₁₄ ＝ 2.8，p ＝ 1.4×10⁻²）**，但作者目視判斷這個差異太細微，不值得分開建模板。**注意這一項比的是模板的「形狀」。**

至於**代謝讀數本身能不能跨左右合併**，依據是另一張圖——附錄一圖 8（資料集 2 的細胞本體區 f_free 空間分布圖兩兩比距離）。正文的句子是「after confirming that there was no hemisphere-specific spatial distribution of f_free (Appendix 1)」，而該圖報了兩個檢定：

- **跨個體比較時，同側與異側沒有差別**（異側 n ＝ 224，µ ＝ 0.056 ± 0.009；同側 n ＝ 227，µ ＝ 0.056 ± 0.009；t₄₄₉ ＝ 0.13，Bonferroni 校正後 p ＝ 1.0）。這一項支持合併。
- **同一隻果蠅的左右兩側，並不比不同果蠅的左右兩側更像**（t₂₃₆ ＝ 1.51，p ＝ 0.27）。作者自己的結論是「subject-specific spatial distribution of f_free are not shared between both hemispheres」。

**第二項的 intra-subject 組只有 n ＝ 14**，所以「沒有個體專屬的左右共享」這個零結果同樣受樣本數限制，不能當成強證據。**本頁原先只引了附錄一圖 2，漏掉圖 8 這一半——而圖 8 才是合併左右的真正依據。**附錄一另以模擬 5,000 條衰減曲線確認 f_free 與 τ_bound 的反相關不是擬合本身造成的假象：**獨立取樣時估計值之間的相關只有 0.06；刻意以 ρ ＝ −0.86 取樣時估得 −0.64**。

#### 3.4 細胞本體與萼：全篇最大的 f_free 差距

把遮罩對位到每一張資料集 2 的影像之後，**萼的 f_free（n ＝ 17，0.746 ± 0.023）顯著高於細胞本體區（n ＝ 17，0.682 ± 0.021；配對 t₁₆ ＝ 16.3，p ＝ 2.1×10⁻¹¹）**。τ_bound 則相反，萼顯著短於細胞本體（數值在圖 3—FS1a、b，**本庫未取得**）。依既有解讀，萼比細胞本體更倚賴糖解。

> **⚠️ 單篇自身不一致：** 正文寫「with means of 0.76 and 0.69, respectively」（萼、細胞本體），而圖 3b 圖說是 0.746 與 0.682。四捨五入到兩位應為 0.75 與 0.68。本頁一律用圖說的三位數值。

#### 3.5 制約之後，細胞本體整區與萼整區都看不出位移

資料集 5 的 31 隻制約果蠅（不配對 15、配對 16）。**細胞本體區：不配對 0.662 ± 0.016、配對 0.658 ± 0.013（t₂₉ ＝ 0.8，p ＝ 0.43）。萼：不配對 0.709 ± 0.020、配對 0.706 ± 0.017（t₂₉ ＝ 0.4，p ＝ 0.67）。** τ_bound 同樣不顯著（圖 3—FS1c，本庫未取得）。作者給了三種可能：真的沒有整體位移；位移幅度低於 FLIM 的靈敏度；或效果被區內多種細胞平均掉。

#### 3.6 三型 KC 的基礎代謝不同，差在 f_free 而不在 τ_bound

先試了以空間位置分型，失敗：附錄一顯示三型細胞本體的平均空間分布**確實有亞型專一性**（以 20 張影像平均時，跨型距離 19.3 ± 1.6%，顯著大於型內的 8.6 ± 1.2%〔α/β〕、14.9 ± 0.7%〔α′/β′〕、14.6 ± 0.7%〔γ〕），**但個體間變異太大，重疊到無法在單一隻果蠅身上畫出只含某一型的區域**（附錄一圖 7）。

同一組距離量測還給出一個正向發現，而且只出現在一型身上：**α/β 細胞本體的空間分布，同一隻果蠅的左右半腦之間比不同果蠅之間更像**（附錄一圖 6；Bonferroni 校正後 p ＝ 1.4×10⁻³，t₈₃₈ ＝ −3.4；其餘兩型與其他比較全部不顯著）。**也就是說「每隻果蠅的 α/β 排列方式有自己的樣子，而且左右兩邊共用這個樣子」**——這與上一段「代謝讀數 f_free 的空間分布沒有個體專屬的左右共享」（附錄一圖 8）恰好是一正一反的兩個結果，見 [[t-stereotypy-to-individualization]]。

改用亞型核標記遮罩（資料集 6）之後：**α/β（n ＝ 13）0.730 ± 0.019、α′/β′（n ＝ 15）0.715 ± 0.018、γ（n ＝ 15）0.701 ± 0.022**；單因子 ANOVA F₂,₄₀ ＝ 7.1，p ＝ 2.3×10⁻³。事後只有 **α/β 對 γ 顯著**（t₂₆ ＝ 3.6，校正後 p ＝ 3.6×10⁻³）；α′/β′ 對 α/β（t₂₆ ＝ 2.0，p ＝ 0.16）與對 γ（t₂₈ ＝ 1.9，p ＝ 0.21）都不顯著。τ_bound 三型之間無顯著差異（圖 4—FS1a，本庫未取得）。

作者據此認為 α/β 的基礎代謝比 γ 更倚賴糖解。**另註：這裡的「某一型 KC 的細胞本體周圍」依作者自陳可能部分包含周圍的膠細胞突起。**

#### 3.7 Ldh 敲低：預期中的解釋沒有得到支持

既然 Raun 等 2023 報告乳酸脫氫酶（Ldh）在 γ 型 KC 表現較高，作者推測 γ 的 f_free 偏低可能是因為它更靠「乳酸→丙酮酸」而非糖解來供應丙酮酸。在 γ 型敲低 Ldh（資料集 7，12 對 12）之後，**f_free 與對照無顯著差異**（圖 4—FS2，數值本庫未取得）。作者稱這是「初步探查（preliminary investigation）」。

#### 3.8 制約之後，α/β 的 f_free 下降，γ 不變

資料集 8（α/β）與資料集 9（γ）。**α/β：配對組 n ＝ 19，0.718 ± 0.020；對照（不配對）n ＝ 18，0.735 ± 0.025；t₃₅ ＝ 2.0，p ＝ 4.99×10⁻²。γ：配對 n ＝ 12，0.700 ± 0.017；對照 n ＝ 11，0.693 ± 0.011；t₂₁ ＝ 1.1，p ＝ 0.30。** α/β 的 τ_bound 不顯著（圖 4—FS1b，本庫未取得）。

附錄一另以**單半腦**為單位（而非每隻果蠅）重算分布的前三個動差（資料集 8，不配對 19 張、配對 20 張）。**這不是一次獨立的重複驗證，幾乎是同一組數字**：附錄二表 7 顯示資料集 8 共 37 隻果蠅、39 張影像（不配對 18 隻／19 張，配對 19 隻／20 張），也就是**只有兩隻果蠅各貢獻了兩側半腦**。兩個 p 值（4.99×10⁻² 與 4.85×10⁻²）因此不能當成兩筆佐證看。數值如下：平均值 0.737 ± 0.025 對 0.722 ± 0.019（t₃₇ ＝ 2.04，p ＝ 4.85×10⁻²）；**變異數無差異**（0.050 ± 0.008 對 0.054 ± 0.011，p ＝ 0.28）；**偏態無顯著差異**（−0.84 ± 0.35 對 −1.12 ± 0.51，p ＝ 5.54×10⁻²）。作者以此排除「位移只發生在 α/β 的一個次族群」這個替代解釋——**但偏態那一項的 p 是 0.055，離門檻很近，把它當成「沒有次族群效應」的證據是弱的。**

#### 3.9 ALAT 敲低：位移消失，但基線也移動了

在 α/β 表現 ALAT RNAi（資料集 10，不配對 18／配對 17）。**f_free：0.684 ± 0.025 對 0.690 ± 0.027（t₃₃ ＝ 0.71，p ＝ 0.48）。τ_bound：3.90 ± 0.19 ns 對 3.90 ± 0.15 ns（t₃₃ ＝ 0.05，p ＝ 0.96）。** 附錄一圖 11 的三個動差也都不顯著。作者的措辭是「coherent with the possibility that」——與「位移來自丙胺酸支持的粒線體活性上升」這個可能性相符，**不是證明**。

作者自己接著指出：ALAT 敲低果蠅的 f_free 基線（0.684／0.690）比未受擾動的果蠅（0.718／0.735）明顯低，**「這個差異顯示在 α/β 神經元敲低 ALAT 可能改變了牠們的基礎代謝輪廓」**。

> **⚠️ 單篇自身不一致（兩處在同一句話裡）：** 正文這一句把未受擾動組寫成「(Dataset 9; 0.718±0.020 and µ=0.735±0.025, respectively)」——(a) 0.718／0.735 出自**資料集 8**（α/β），資料集 9 是 γ；(b) 句子的順序是「unpaired and paired … respectively」，於是 0.718 被標成不配對、0.735 被標成配對，而圖 4c 圖說與附錄二表 7 都指出 **0.718 是配對、0.735 是不配對**。

### 四、討論

**作者的主張一：τ_bound 區辨組織層級的差異，f_free 區辨 KC 亞型之間的差異。** 這個對比在本篇的資料裡成立得相當整齊（3.1、3.2 對 3.6、3.8），而作者的解釋是兩個參數的生物意義不同：f_free 被廣泛接受為糖解／氧化磷酸化平衡的指標，τ_bound 則混合了「結合 NAD(P)H 的蛋白質組成」與「NADPH/NADH 比值」兩個來源。**這是一個誠實的分工敘述，但要注意它同時意味著本篇最大的那幾個效果（組織層級）解釋得最不確定。**

**作者的主張二：α/β 在單次制約之後轉向氧化磷酸化，而 γ 不變。** 證據強度是本篇最弱的一環：單一比較、p ＝ 0.0499、幅度 0.017（約為對照組平均的 2.3%）。作者自己把這一段寫得很克制，並列出三個可能讓真實幅度被低估的因素：(1) 果蠅個體的記憶形成本身是機率性的，效果會被平均稀釋；(2) 晝夜節律等較大尺度的代謝波動雖然被對照組吸收，仍會抬高量測變異；(3) 周圍皮質膠細胞的訊號混進來，稀釋掉神經元自身的變化。**但這三個因素都只會讓效果變小，不會製造假陽性——作者沒有討論反方向的可能（例如跨場次的基線漂移，見限制 4）。**

**作者的主張三：ALAT 敲低使位移消失，是「位移倚賴丙胺酸消耗」的第一步驗證。** 用詞是「a first step towards the validation」。本庫同意這個分寸：如 3.9 所述，基線本身已被改變，而且這是跨資料集的比較。

**與前人結果的關係。** 作者把 α/β 的位移接到 Rabah 等 2023（膠細胞送丙胺酸給 KC 支持中期記憶）與 Plaçais 等 2017（KC 粒線體能量通量上升）。方向一致：兩者都預期記憶形成時粒線體用得更多，而 f_free 下降正是這個方向。**但本篇與那兩篇的讀數、部位與訓練協定都不同**（見限制 8 與 [[syn-contradictions]] 3.52）。

### 五、問題與限制

1. **主結果就在顯著性門檻上，而且只有一個結果。** p ＝ 4.99×10⁻²（每隻果蠅為單位）與 4.85×10⁻²（每半腦為單位）。eLife 的公開評估直接寫「small and only weakly significant」。**這兩個 p 值不是兩筆獨立佐證**：資料集 8 共 37 隻果蠅、39 張影像，只有兩隻各貢獻兩側半腦，所以半腦層級的分析幾乎是同一組數字重跑（見 3.8）。**本庫引用這個結果時一律連同 p 值一起寫。**

2. **神經元與膠細胞的訊號分不開。** 作者自陳：皮質膠細胞的突起很細、緊貼神經元細胞本體；加上製備殘餘的位移與 FLIM 需要大量激發才收得到足夠光子，目前無法可靠地分離兩者。因此 3.6 與 3.8 的「α/β 的代謝」嚴格說是「α/β 細胞本體及其周圍組織的代謝」。

3. **τ_bound 的生物意義未定。** 作者列了**兩種**可能來源：與 NAD(P)H 結合的蛋白質組成，以及 NADPH/NADH 比值（討論節「τbound is thought to reflect a broader range of factors, including the composition of proteins binding to NAD(P)H and the NADPH/NADH ratio」）。本篇沒有以任何獨立手段區分兩者。（討論節另有一句「might result from a combination of these factors」，那是在講 f_free 與 τ_bound **同時**出現差異的情形，不是 τ_bound 的第三種來源。）

4. **無法在同一隻果蠅上取得行為記憶分數。** 作者只寫了結果、沒有給理由：「As we could not technically evaluate the memory performance of flies during or after metabolic imaging, we unfortunately could not assess the correlation…」（全文 `grep -i maze` 零命中，論文從未提到 T 迷宮）。**成像製備（開頭殼、黏在載片上）使果蠅不能再做行為測驗，是本庫依方法節的製備描述所做的 `※ 推論`，不是作者自陳。** 無論理由為何，「f_free 位移的大小」與「這隻果蠅記得多少」之間的個體層次相關本篇無法評估。**本庫補充一句作者沒說的：這也表示本篇的任何一組果蠅都沒有被驗證真的學會了**——「配對組形成了記憶」是依賴協定與前人結果的假定，不是本篇量到的事實。

5. **四組 f_free 陰性結果沒有效果量下界或檢定力分析，而它們的檢定力都很低。** 以論文自報的 t 值與 n 回推（Cohen's *d* ＝ *t*·√(1/n₁＋1/n₂)）：α/β 那個顯著結果的 *d* ≈ 0.66。在同一個 *d* 之下——

   | 陰性的那一組 | n（兩組） | 對 *d* ＝ 0.66 的檢定力 | 80% 檢定力所需的 *d* |
   |---|---:|---:|---:|
   | γ 型，制約（3.8） | 11／12 | **32%** | 1.23 |
   | ALAT 敲低，制約（3.9） | 18／17 | **47%** | 0.98 |
   | 細胞本體／萼整區，制約（3.5） | 15／16 | **42%** | 1.04 |
   | **Ldh 敲低 vs 對照（3.7）** | **12／12**（附錄二表 6） | **34%** | 1.20 |

   **本表原本只列前三列。** 第四列是驗收輪補上的：Ldh 敲低那一組（資料集 7）同樣是陰性、同樣沒有效果量下界，而 3.7 節在正文裡寫了這個結果——**是「共 N 項」的敘述沒有跟著表走**（庚類）。另外，τ_bound 的陰性結果還有數組，本表未逐一列出。

   也就是說，**即使 γ 型真的發生了與 α/β 一樣大的位移，本篇也有約三分之二的機會測不到它。** 「α/β 有而 γ 沒有」這個對比因此遠比論文的敘述薄弱。（計算假設：雙尾獨立樣本 t、α ＝ 0.05、兩組變異數相等。Ldh 那一組的數值未公開在本機 PDF 內〔Figure 4—FS2 未取得〕，本列只用附錄二表 6 的 n 計算檢定力。）

6. **陽性的那一組自己也沒有足夠的檢定力，所以效果量很可能被高估。** 同一套回推：n ＝ 18／19 對 *d* ＝ 0.66 的檢定力只有 **49%**；要有 80% 檢定力偵測這個大小的效果，每組需要約 **38 隻**。**在檢定力約五成的條件下剛好擦過 0.05 的顯著結果，其效果量的期望值高於真值**（勝者詛咒）。作者說本篇提供「a lower boundary for the sample size」——本庫把它換算成數字：38。

7. **⚠️ 論文自身不一致共十四處。** 這一類**不需人類裁決**（沒有兩個來源要選），但引用時必須知道該採哪一邊：

   | # | 位置 | 兩個說法 | 本庫採用 |
   |---|---|---|---|
   | 1 | 方法「Dataset 8」vs 附錄二表 7 | 40 張／38 隻 vs 39 張／37 隻 | **表 7**（與圖 4c 的 n ＝ 18＋19 相符） |
   | 2 | 方法「Dataset 10」vs 附錄二表 9 | 23 張／23 隻 vs 35 張／35 隻 | **表 9**（與圖 5 的 n ＝ 18＋17 相符） |
   | 3 | 結果 3.4 正文 vs 圖 3b 圖說 | 0.76／0.69 vs 0.746／0.682 | **圖說** |
   | 4 | 結果 3.9 正文的「Dataset 9」 | 0.718／0.735 標為資料集 9 | 應為**資料集 8** |
   | 5 | 結果 3.9 正文的配對順序 | 「unpaired and paired … 0.718 and 0.735」 | 圖 4c：**0.718 是配對、0.735 是不配對** |
   | 6 | 附錄一正文 vs 附錄一圖 2 圖說 | 「11.7% 與 14.4% 分別為跨半腦與混合半腦」 vs 圖說「混合 11.7%、跨半腦 14.4%」 | **圖說**（與同段前一句「左右分開建的差異較大」一致） |
   | 7 | 附錄一正文 vs 附錄一圖 5 圖說 | 8.1／13.5／13.1／19.4% vs 8.6／14.9／14.6／19.3% | **圖說**（圖說附 n 與檢定統計量） |
   | 8 | 附錄一正文 vs 附錄一圖 4 圖說 | 模擬時 f_free 取樣範圍 0.6–0.8 vs 0.65–0.75 | 無法判定：`？待查` |
   | 9 | 附錄一圖 11 圖說 | 「significantly higher in the unpaired condition (0.685) compared to the paired one (0.692; p=0.45)」 | **既不顯著（p ＝ 0.45）、方向也相反（0.685 < 0.692）**；`※ 推論`：可能是附錄一圖 10 圖說的複製貼上殘留（圖 10 圖說是同一句型、而且那一組確實顯著） |
   | 10 | 附錄一圖 12 圖說 (c) | 標題是 τ_free，panel c 卻寫「Average **τ_bound** values」，且 α′/β′ 寫成 **0.0402 ns**（鄰值為 0.386、0.398） | 應為 **τ_free**、**0.402 ns** |
   | 11 | 補充方法 vs 附錄一圖 2 圖說 | 「five random splits」 vs 「eight different random splits」（且檢定用 n ＝ 8） | **圖說** |
   | 12 | 附錄一圖 2 的圖說標題 vs 該圖內容 | 標題寫「…similarities in the spatial distribution of mushroom body (MB) **neuronal subtypes**」，但該圖從頭到尾比的是左／右／混合半腦所建**模板的形狀**，沒有任何亞型空間分布，也沒有 intra-subject 比較；該標題幾乎逐字等於附錄一圖 6 的標題（圖 6 才是講亞型空間分布） | **以圖的內容為準**；`※ 推論`：又一處複製貼上殘留 |
   | 13 | 補充方法的交叉引用 | 「Testing the hemisphere-specificity…」一節寫 "following the same steps as for the establishment of the subtype proportion map (**Appendix 1—figure 10a**)"，而附錄一圖 10 是 f_free 分布的三個動差；同一份補充方法的下一節引的是 "Appendix 1—figure 5a" | 應為**附錄一圖 5a** |
   | 14 | 方法節統計段 vs 全部箱線圖 | 統計段寫「For **all boxplots**, **whiskers show the minimum and maximum values**…」，但圖 3b、3c、4b、4c、5 的箱子**一條鬚線都沒有** | **以圖為準：本篇的箱線圖沒有鬚線**；因此方法節對這些圖的描述只有「箱＝四分位距、橫線＝中位數」兩項可用 |

   **上表之外另有兩處用字層面的錯誤，不列入十四處之內**：附錄一「f_free 的空間分布沒有半腦專一性」一節的結論句寫成「This result indicated that the **subtype distributions** are not hemisphere-specific」，但該節分析的是 f_free 分布，不是亞型分布；另一處是方法節統計段的「µ=men ± standard deviation」（應為 mean）。

8. **跨資料集的基線位移，比本篇要偵測的學習效果還大，而論文沒有討論。** 本庫把圖 3b 右下與圖 3c 下兩格並排（**兩者是各自獨立的座標軸，但刻度範圍相同，都是 0.65–0.80、都在底部截軸**）：

   | 區域 | 天真（資料集 2） | 制約實驗的不配對對照（資料集 5） | 差 |
   |---|---:|---:|---:|
   | 細胞本體 | 0.682 | 0.662 | **0.020** |
   | 萼 | 0.746 | 0.709 | **0.037** |

   作為比較，α/β 的學習效果是 **0.017**。

   **這個落差有兩個競爭解釋，本頁不主張是哪一個。** (i) 批次：方法節只保證「構成**同一個**資料集的各實驗組在同一批實驗場次中成像」，**沒有保證不同資料集之間場次可比**。(ii) 處理本身：資料集 5 的「不配對」果蠅受過 12 次 60 V 電擊、聞過兩種氣味，並在訓練後 30–90 分鐘成像，資料集 2 則是完全未處理的天真果蠅——**「沒有學到關聯」不等於「生理狀態與天真果蠅相同」**。本篇沒有能分開兩者的組別，`？待查`。

   **無論是哪一個解釋，結論都一樣：跨資料集的任何比較（包括 3.9 把 ALAT 敲低組拿去和資料集 8 比）都缺少對照。** **這不推翻 3.8 的結果**（3.8 的配對與不配對在同一個資料集內），**但它直接削弱 3.9 的推論**，而 3.9 正是本篇唯一把位移連到分子機制的一步。

9. **ALAT 敲低組沒有遺傳對照。** 資料集 10 只有「ALAT 敲低的配對 vs ALAT 敲低的不配對」，沒有只帶驅動品系或只帶 RNAi 轉基因的果蠅做同一組比較。因此「敲低 ALAT 使基線下降」這一句（3.9）混入了遺傳背景的效應，無法歸因於 ALAT 本身。

10. **氣味沒有互換。** 氣味 A 固定是 3-辛醇（配電擊）、B 固定是 4-甲基環己醇。配對與不配對兩組用的是同一組氣味，所以組間比較仍然受控；但「α/β 在制約後 f_free 下降」這件事只在「3-辛醇為 CS+」這一種配置下被測過。庫內的行為研究普遍採互換設計（見 [[c-performance-index]]），本篇因為沒有行為讀數而省去。

11. **只用雌蠅。** 方法節寫明理由是體型較大、好成像。本庫沒有任何一篇量過果蠅腦代謝的性別差異：`？待查`。

12. **本頁無法評價的部分。** 六張圖補充與五段影片未取得（見資料表），所以(a)制約對 τ_bound 的影響、(b)三型 KC 的 τ_bound、(c)Ldh 敲低的完整數值，本頁只能轉述正文的「不顯著」，無法檢驗。

### 六、未來

**作者自陳的方向：** 用共標記（co-labeling）把 KC 細胞本體與皮質膠細胞的訊號分開；刻畫晝夜等自發代謝波動的幅度，當成評估學習效果大小的參照尺；把這套方法推到不同條件、不同解析度與不同時間尺度；以及應用到老化相關認知衰退與神經退化疾病。

**本庫關注的後續。** 本篇留下的開口有三個，庫內目前只有一個接得上。(1) **「α/β 轉向氧化磷酸化」要被確認，需要的是樣本數而不是新方法**——限制 6 已經把數字算出來（每組約 38 隻）。(2) **代謝讀數與行為記憶分數在個體層次的相關**，本篇做不到；庫內也沒有任何一篇在同一隻果蠅身上同時取得生理讀數與記憶分數（[[s-hige-2015-individualized-mbon-tuning]] 做到了「同一隻果蠅的神經個體差異」，但沒有配上該隻果蠅的記憶表現，見 [[syn-contradictions]] 3.46）。(3) **與 [[s-frances-2026-sugar-sensor-ltm]] 的接點**：那篇量的是間隔訓練後 KC 軸突的丙酮酸消耗速率，本篇量的是單次訓練後 KC 細胞本體的 NAD(P)H 狀態——**同一個實驗室、同一個方向的主張，但沒有一個實驗同時量過兩種讀數**，登記為 [[syn-contradictions]] 3.52。

**尚未被回答的：** f_free 的下降到底是粒線體用得更多（分母變大），還是糖解用得更少（分子變小）？NAD(P)H 的自由比例是一個比值，**兩種變化在這個讀數上長得一模一樣**，而本篇沒有任何獨立的絕對量測可以把它們分開。這一點論文沒有提。

---

## 圖

### 圖 1：全腦的 NAD(P)H 地圖與蕈狀體四區的比較

![Figure 1：全腦 NAD(P)H 狀態與蕈狀體各區的量測](../../assets/roussel2026-fig1.jpg)

<small>圖片出處：Roussel P, Zhou M, Stringari C, et al. *eLife* 14: RP106040 (2026)，Figure 1。© 2026 Roussel et al.，**CC BY 授權**，可自由使用與散布，須標明作者與來源；全文見 [PMC12885480](https://pmc.ncbi.nlm.nih.gov/articles/PMC12885480/)。</small>

> **原圖說（Figure 1）：** In vivo measurements of NAD(P)H state over the central brain and across mushroom body (MB) regions. Scale bars: 50 µm. Axes indicate anterior (A), dorsal (D), and right (R) anatomical orientations. The circled dot and cross indicate the directions pointing toward and away from the viewer, respectively. (a) Illustration of the main steps of the mapping of NAD(P)H decay parameters over the central brain. Fluorescence lifetime imaging (FLIM) images were spatially binned using a disk-shaped kernel (see Methods) and the resulting curves were fitted to extract decay parameters. The parameter histograms are derived from the whole 3D image. Each step is illustrated by a single horizontal section of the example 3D image. (b) Heatmaps of f_free, τ_bound, and τ_mean over three horizontal slices of a single image. Contours of the MB, extracted from the MB-DsRed image, are superimposed in white. Voxels with photon counts under 500 are shown in gray. The cortex and neuropil are marked on the first slice of the τ_bound heatmap with red letters 'c' and 'n,' respectively. (c) Average of all transverse sections of the MB-DsRed image corresponding to panel b (gray), with colored segmentation regions superimposed on the left MB. White dashed lines denote the depth of the horizontal sections shown in panel b. (d) Horizontal view of a left MB showing the maximum intensity projection of the Kenyon cell (KC)-specific marker with superimposed segmentation regions. The circled dot indicates the direction pointing towards the viewer. (e) Within-subject averages of f_free and τ_bound in the segmented MB regions, for five flies. Gray horizontal lines indicate the cross-subject mean values. No significant variations of f_free were observed between the considered regions (repeated measures ANOVA, F3,12 = 1.7, p=0.21). Significant variations of τ_bound were observed between areas (repeated measures ANOVA, F3,12 = 14.8, p=2.4×10⁻⁴). Three post-hoc comparisons were performed to compare the somata and calyx region with the other areas. It showed that τ_bound was significantly higher in the somata and calyx (n=5, µ=3.67±0.23 ns) compared to the peduncle (n=5, µ=3.21±0.07 ns; paired samples Student's t-test, t4=4.7, Bonferroni-adjusted p=2.7×10⁻²), the vertical lobe (n=5, µ=3.32±0.10 ns; paired samples Student's t-test, t4=4.0, Bonferroni-adjusted p=4.8×10⁻²) and the medial lobes (n=5, µ=3.18±0.09 ns; paired samples Student's t-test, t4=4.3, Bonferroni-adjusted p=3.8×10⁻²).

**圖說中譯：** 活體中央腦與蕈狀體各區的 NAD(P)H 狀態量測。比例尺 50 µm。座標軸標示前（A）、背（D）、右（R）。圈中的點與叉分別表示指向觀看者與背離觀看者的方向。(a) 把 NAD(P)H 衰減參數繪製到整顆中央腦上的主要步驟示意。FLIM 影像以圓盤形核做空間合併（見方法），所得曲線再擬合以取出衰減參數。參數直方圖取自整個三維影像。每一步都以該三維影像的單一水平切面示意。(b) 單一影像三個水平切面上的 f_free、τ_bound 與 τ_mean 熱圖。由 MB-DsRed 影像擷取的蕈狀體輪廓以白線疊上。光子數低於 500 的體素以灰色顯示。皮質與神經氈在 τ_bound 熱圖的第一個切面上以紅色字母 c 與 n 標出。(c) 對應於 (b) 的 MB-DsRed 影像所有橫切面的平均（灰），左側蕈狀體上疊有彩色的分區。白色虛線標出 (b) 各水平切面的深度。(d) 左側蕈狀體的水平視圖，顯示 Kenyon 細胞（KC）專一標記的最大強度投影與疊上的分區。圈中的點表示指向觀看者的方向。(e) 五隻果蠅在各分區中 f_free 與 τ_bound 的**每隻果蠅平均值**。灰色水平線為跨個體的平均值。各區之間 f_free 無顯著變化（重複量數 ANOVA，F₃,₁₂ ＝ 1.7，p ＝ 0.21）。τ_bound 則有顯著變化（F₃,₁₂ ＝ 14.8，p ＝ 2.4×10⁻⁴）。另做三組事後比較，把細胞本體與萼的區域和其他區域相比，顯示細胞本體與萼（n ＝ 5，µ ＝ 3.67 ± 0.23 ns）顯著高於柄（n ＝ 5，µ ＝ 3.21 ± 0.07 ns；配對樣本 t 檢定，t₄ ＝ 4.7，Bonferroni 校正後 p ＝ 2.7×10⁻²）、垂直葉（n ＝ 5，µ ＝ 3.32 ± 0.10 ns；t₄ ＝ 4.0，校正後 p ＝ 4.8×10⁻²）與內側葉（medial lobes，n ＝ 5，µ ＝ 3.18 ± 0.09 ns；t₄ ＝ 4.3，校正後 p ＝ 3.8×10⁻²）。**（原圖說與方法節用 medial lobes，正文與本頁其餘各處用 horizontal lobes／水平葉，在果蠅解剖上同指；本節為逐字中譯，故依原文用詞。）**

**解讀：**

- **這張圖真正該看的是 (b) 的中間那一行，而它分出來的是神經氈與皮質，不是蕈狀體。** τ_bound 熱圖上占據中央的兩大團深色（低值）是**神經氈**——作者用紅字 `n` 直接標在上面，`c` 標在外圈較亮的**皮質**；正文的說法也只到這裡：「the neuropil could be well distinguished from the cortex region」。白線圈出的蕈狀體後部（細胞本體＋萼，下方兩個大輪廓）在這張圖上**偏亮**，與 (e) 量到的後部 3.67 ns 為四區最高一致。**所以這套方法不靠標記畫得出來的是「神經氈 vs 皮質」這個尺度的解剖，不是蕈狀體**——作者正是因為在 NAD(P)H 影像上認不出蕈狀體，才需要 MB-DsRed 標記來圈範圍（見圖 3a）。
- **(e) 左右兩格的「橫線」不是同一種統計量，而是同一篇論文裡兩種慣例的分界。** (e) 的灰線是**跨個體平均**（圖說明寫），而圖 3b、3c、4b、4c、5 的黑線依方法節是**中位數**。從圖上目測比較不同圖之間的「橫線高度」會混到兩種量。
- **(e) 左格的零結果有兩層稀釋，而論文只承認了一層。** 第一層作者說了：細胞本體與萼分不開。第二層是 n ＝ 5。以重複量數 ANOVA、四個水準、n ＝ 5 要偵測中等效果，檢定力很低。**所以 p ＝ 0.21 幾乎不帶資訊**，而本篇後面用模板法在同一塊組織裡量到的 f_free 差距（0.682 對 0.746）是全篇最大的一個。
- **(e) 右格三個事後 p 值分別是 0.027、0.048、0.038。** 三個都在 0.05 內側，而且是 Bonferroni 校正後的值，n ＝ 5。這是一個成立但不寬裕的結果；若其中一隻果蠅被排除，結論可能改變。
- **數字檢核：** 四區 τ_bound 的平均分別是 3.67／3.21／3.32／3.18 ns。後部比其餘三區高約 0.4 ns，而其餘三區彼此相差不到 0.15 ns——**這張圖的訊息是「後部 vs 其他」的二分，不是四區各有各的代謝特徵**。

### 圖 2：蕈狀體後部模板的建立

![Figure 2：可重現的蕈狀體模板之建立](../../assets/roussel2026-fig2.jpg)

<small>圖片出處：Roussel P, Zhou M, Stringari C, et al. *eLife* 14: RP106040 (2026)，Figure 2。© 2026 Roussel et al.，**CC BY 授權**，可自由使用與散布，須標明作者與來源；全文見 [PMC12885480](https://pmc.ncbi.nlm.nih.gov/articles/PMC12885480/)。</small>

> **原圖說（Figure 2）：** Establishment of a reproducible mushroom body (MB) template. (a) Illustration of the main steps of the preprocessing pipeline. This process was applied to the 165 MB images obtained from flies expressing fluorophore DsRed in the cytoplasm of all Kenyon cells (KCs) (Dataset 3). (b) Illustration of the template building process. An initial template is obtained by averaging all preprocessed images. The images are then registered to this intermediate template. The resulting registered images and transformations are averaged. A transformation proportional to the inverse of the mean transformation is applied to the average registered image to get an updated template image. The cycle was repeated several times to obtain the final template. (c) Examples of preprocessed MB images and final template. The left and right columns show dorsal and lateral maximum intensity projections of each image. (d) Views of the MB template image generated through volume rendering with ParaView software (Ahrens et al., 2005). Axes indicate anterior (A), dorsal (D), ventral (V), and right (R) anatomical orientations. View-aligned axes orientations depicted with dot (towards viewer) and cross (away from viewer). Scale bar: 25 µm.

**圖說中譯：** 建立一個可重現的蕈狀體（MB）模板。(a) 前處理管線主要步驟示意。此流程套用在 165 張蕈狀體影像上，這些影像來自在全部 Kenyon 細胞（KC）的細胞質中表現 DsRed 的果蠅（資料集 3）。(b) 模板建立流程示意。先把所有前處理後的影像平均，得到初始模板；再把各影像對位到這個中間模板；把對位後的影像與對位所用的變形各自平均；把「與平均變形之反向成比例」的變形套到平均影像上，得到更新後的模板。此循環重複數次以取得最終模板。(c) 前處理後蕈狀體影像的例子與最終模板。左右兩欄分別為各影像的背側與側面最大強度投影。(d) 以 ParaView 軟體（Ahrens 等 2005）做體積渲染所產生的模板影像視圖。座標軸標示前（A）、背（D）、腹（V）、右（R）。對齊視角的軸向以點（朝向觀看者）與叉（背離觀看者）表示。比例尺 25 µm。

**解讀：**

- **(c) 是全圖最有說服力的一格，而它說的是一件和模板無關的事。** 上面三列是三隻不同果蠅的原始影像：顆粒狀的細胞本體一團團黏在一起，**形狀差異大到用肉眼就看得出來**。最下面一列的模板則平滑、對稱。兩相對照說明的是**個體間的形狀變異有多大**——而這正是 3.6 節「無法以空間位置分出 KC 亞型」的原因。
- **這一套模板不是為了做解剖，是為了省掉逐隻手畫遮罩。** 庫內已有的標準腦工作（例如 [[e-hemibrain]]、[[e-flywire]] 所依據的對位流程）目的是把不同資料放進同一個座標系比較；本篇的模板只有一個用途：把「細胞本體」與「萼」兩塊遮罩自動搬到每一張新影像上。**所以模板品質的唯一判準是「對位後位移小不小」**，附錄一圖 1 量的就是這個。
- **「左右共用一個模板」的根據其實是一個顯著的差異。** 附錄一量到左右分開建的模板差異（14.4%）顯著大於混合建的（11.7%，p ＝ 0.014），作者的處理是「目視判斷這個差異太細微」而共用。**這是一個以目視覆蓋統計檢定的決定**，論文寫得很坦白，但引用「左右蕈狀體形狀相同」時要知道它不是檢定支持的結論。對照 [[s-zimmerman-2026-larval-mb-laterality]]：那篇在幼蟲身上發現 MBON 的左右差異是真實的功能變數，**所以「左右可不可以合併」在本庫不是一個已經解決的問題**。
- **(b) 的流程圖沒有畫出一件關鍵的事：輪數怎麼決定。** 方法節寫「取八輪後平均位移最小的那一版」，而圖上只有「repeated several times」。**這類停止準則若由資料決定，模板就帶有對該批資料的過度擬合**；本篇的 165 張影像與後續用它的資料集 2、5 來自不同果蠅，所以風險有限，但論文沒有做留一法之類的檢驗。

### 圖 3：細胞本體與萼的代謝差異，以及制約對整區的（無）影響

![Figure 3：天真與制約果蠅的蕈狀體細胞本體區與萼的 NAD(P)H 狀態](../../assets/roussel2026-fig3.jpg)

<small>圖片出處：Roussel P, Zhou M, Stringari C, et al. *eLife* 14: RP106040 (2026)，Figure 3。© 2026 Roussel et al.，**CC BY 授權**，可自由使用與散布，須標明作者與來源；全文見 [PMC12885480](https://pmc.ncbi.nlm.nih.gov/articles/PMC12885480/)。</small>

> **原圖說（Figure 3）：** NAD(P)H states in the somata and calyx regions of the mushroom body (MB), for naive and conditioned flies. Scale bars: 25 µm. (a) Illustration of the main steps of the computation of the metabolic profile in the Kenyon cell (KC) somata region. The fluorescence intensity of the KC-specific cytosolic marker MB-DsRed was simultaneously recorded with the NAD(P)H fluorescence lifetime imaging (FLIM) image. The marker image was segmented using thresholding to isolate the MB. Next, we used a MB template with previously defined masks delineating the KC somata region (purple) and the calyx (turquoise). This template was registered to the segmented marker image. The registered masks could be used to isolate the target area (the somata region in this illustration) in the FLIM image. The masked FLIM image was spatially binned using a disk-shaped kernel (see Methods), and the resulting decays were fitted to obtain f_free and τ_bound values in the target area. Each step is illustrated by a single horizontal section of the example 3D image. (b) Left: Horizontal sections of the average spatial distribution of f_free in the somata area and calyx in naive flies. The average distribution was obtained by computing maps of f_free in the posterior MB region, registering them to the MB template based on the corresponding MB-DsRed images and averaging the results. Axes indicate anterior (A), dorsal (D) and right (R) anatomical orientations. Top right: Average of f_free across all transverse sections of the average spatial distribution, with white dashed lines indicating the depth of the horizontal sections. The circled cross indicates the direction pointing away from the viewer. Bottom right: Within-subject averages of f_free in the somata and calyx regions. f_free values in the somata region (n=17, µ=0.682±0.021) were significantly lower than in the calyx (n=17, µ=0.746±0.023; paired samples Student's t-test, t16=16.3, p=2.1×10⁻¹¹). (c) Top: Schematic representation of the aversive conditioning protocol. Control flies underwent unpaired training, receiving electric shocks, followed by sequential exposure to odors A and B after a 2 min break. Conditioned flies underwent paired conditioning, receiving electric shocks while exposed to odor A, followed by exposure to odor B. Bottom: Within-subject averages of f_free in the somata and calyx regions for conditioned flies. In the somata region, f_free values for the flies subjected to unpaired stimuli (n=15, µ=0.662±0.016) were not significantly different than for the ones subjected to paired conditioning (n=16, µ=0.658±0.013; Student's t-test, t29=0.8, p=0.43). In the calyx, f_free values for the flies subjected to unpaired stimuli (n=15, µ=0.709±0.020) were not significantly different than for the ones subjected to paired conditioning (n=16, µ=0.706±0.017; Student's t-test, t29=0.4, p=0.67).

**圖說中譯：** 天真與制約果蠅的蕈狀體（MB）細胞本體區與萼的 NAD(P)H 狀態。比例尺 25 µm。(a) 計算 Kenyon 細胞（KC）細胞本體區代謝輪廓的主要步驟示意。KC 專一的細胞質標記 MB-DsRed 的螢光強度與 NAD(P)H 的 FLIM 影像同時記錄。標記影像以門檻法分割出蕈狀體。接著使用預先定義了細胞本體區（紫）與萼（藍綠）遮罩的蕈狀體模板，把模板對位到分割後的標記影像。對位後的遮罩即可用來在 FLIM 影像中圈出目標區域（本示意圖為細胞本體區）。遮罩後的 FLIM 影像以圓盤形核做空間合併（見方法），所得衰減曲線再擬合，取得目標區域的 f_free 與 τ_bound。每一步都以該三維影像的單一水平切面示意。(b) 左：天真果蠅細胞本體區與萼中 f_free 平均空間分布的水平切面。該平均分布的作法是先計算後部蕈狀體的 f_free 圖，依對應的 MB-DsRed 影像對位到蕈狀體模板，再平均。右上：平均空間分布所有橫切面的 f_free 平均，白色虛線標出各水平切面的深度。圈中的叉表示背離觀看者的方向。右下：細胞本體區與萼中 f_free 的每隻果蠅平均值。**細胞本體區（n ＝ 17，µ ＝ 0.682 ± 0.021）顯著低於萼（n ＝ 17，µ ＝ 0.746 ± 0.023；配對樣本 t 檢定，t₁₆ ＝ 16.3，p ＝ 2.1×10⁻¹¹）。** (c) 上：嫌惡制約協定示意。對照組接受不配對訓練：先給電擊，休息 2 分鐘後依序接觸氣味 A 與氣味 B。制約組接受配對訓練：接觸氣味 A 的同時給電擊，之後再接觸氣味 B。下：制約果蠅細胞本體區與萼中 f_free 的每隻果蠅平均值。細胞本體區：不配對（n ＝ 15，µ ＝ 0.662 ± 0.016）與配對（n ＝ 16，µ ＝ 0.658 ± 0.013）無顯著差異（t₂₉ ＝ 0.8，p ＝ 0.43）。萼：不配對（n ＝ 15，µ ＝ 0.709 ± 0.020）與配對（n ＝ 16，µ ＝ 0.706 ± 0.017）無顯著差異（t₂₉ ＝ 0.4，p ＝ 0.67）。

**解讀：**

- **(b) 右下與 (c) 下是兩個各自獨立的座標軸，但刻度範圍相同（都是 0.65–0.80、都在底部斷軸），所以可以對著刻度讀——而兩格之間的落差比本篇要找的學習效果還大。** (b) 的天真果蠅：細胞本體 0.682、萼 0.746。(c) 的不配對對照：細胞本體 0.662、萼 0.709。**f_free 差了 0.020（細胞本體）與 0.037（萼）**，而本篇在 α/β 上找到的學習效果是 0.017。**論文完全沒有提到這個落差。** 它不影響 (c) 自己的組間比較（同資料集內），但它是「跨資料集的 f_free 不可直接並比」的直接證據，而 3.9 節的 ALAT 比較正是跨資料集的。
- **但這個落差有兩個競爭解釋，本頁不主張它一定是批次假影。** 兩批果蠅來自不同的資料集（2 與 5），方法節只保證同一資料集內的組在同一批場次成像——這是第一個解釋。第二個解釋是生理的：資料集 5 的「不配對」果蠅受過 12 次 60 V 電擊、聞過兩種氣味，並在訓練後 30–90 分鐘成像，而資料集 2 是完全未處理的天真果蠅。**「沒有學到關聯」不等於「生理狀態與天真果蠅相同」。** 本篇沒有任何一組能把兩者分開（沒有「受過不配對訓練、但不成像於訓練後時窗」的組），所以 0.020／0.037 這個落差有多少是批次、多少是處理本身，`？待查`。**無論是哪一個，跨資料集比較都一樣站不住。**
- **(b) 左側那疊切面才是本篇對「空間異質性」最實在的一筆資料。** 由淺到深，萼的位置從一條細長的帶子變成一片，而 f_free 由暗（低）轉亮（高）。右上那張平均投影上甚至看得到一個連續的梯度，**不是細胞本體與萼兩塊各自均勻**。論文把它化約成兩個區域平均值，等於丟掉了梯度這個訊息；而 3.6 節真正需要的正是「同一塊細胞本體區內部不同位置是否不同」。
- **t₁₆ ＝ 16.3 這個數字要正確理解。** 這是**配對**檢定（同一隻果蠅的兩塊區域相比），所以 *d_z* ＝ 16.3/√17 ≈ 3.95。效果之大，不是因為生物差異大，而是因為配對設計消掉了個體間變異——(b) 右下的散點可以看到，兩群各自的跨個體散布（0.65–0.73 與 0.70–0.80）其實有一小段重疊。**跨篇引用「萼比細胞本體高 0.064」時要記得這是配對差值，不能和本篇其他組間比較的效果量並比。**
- **(c) 上方的協定圖補上了一件正文沒寫清楚的事：不配對組的兩個氣味也是依序給的（A 然後 B），順序與配對組相同。** 所以兩組的差別只在「電擊與氣味 A 重不重疊」，不在氣味的呈現順序。這是一個乾淨的對照設計。
- **這兩格的陰性結果，檢定力是 42%（對 *d* ＝ 0.66）。** 見限制 5。論文把它解釋為「要麼真的沒有整體位移、要麼幅度低於靈敏度、要麼被區內多種細胞平均掉」——**三種解釋都沒有提到樣本數。**

### 圖 4：三型 Kenyon 細胞的基礎代謝與制約後的位移

![Figure 4：天真與制約果蠅中各型 Kenyon 細胞細胞本體周圍的 NAD(P)H 狀態](../../assets/roussel2026-fig4.jpg)

<small>圖片出處：Roussel P, Zhou M, Stringari C, et al. *eLife* 14: RP106040 (2026)，Figure 4。© 2026 Roussel et al.，**CC BY 授權**，可自由使用與散布，須標明作者與來源；全文見 [PMC12885480](https://pmc.ncbi.nlm.nih.gov/articles/PMC12885480/)。</small>

> **原圖說（Figure 4）：** NAD(P)H states around somata of Kenyon cell (KC) subtypes in naive and conditioned flies. (a) Illustration of the main steps of the computation of the metabolic profile around the somata of a given KC subtype. Standard fluorescence intensity image of the subtype-specific nuclear marker was simultaneously recorded with the NAD(P)H fluorescence lifetime imaging (FLIM). The marker image was thresholded to remove background noise, and the resulting segmentation was used to mask the FLIM image. The masked FLIM image was spatially binned using a disk-shaped kernel (see Methods) and fitted to obtain f_free values in the target area. Each step is illustrated by a single horizontal section of the example 3D image. Scale bar: 25 µm. (b) Within-subject averages of f_free near the somata of α/β, α'/β', and γ KCs show significant variations (one-way ANOVA, F2,40 = 7.1, p=2.3×10⁻³). f_free is significantly higher near α/β neurons (n=13, µ=0.730±0.019) than near γ neurons (n=15, µ=0.701±0.022; Student's t-test, t26=3.6, Bonferroni-adjusted P=3.6×10⁻³). The values of f_free for α'/β' neurons (n=15, µ=0.715±0.018) were not significantly different from those near α/β (Student's t-test, t26=2.0, Bonferroni-adjusted p=0.16) or γ neurons (Student's t-test, t28=1.9, Bonferroni-adjusted p=0.21). (c) Within-subject averages of f_free near the somata of α/β and γ KCs after odor conditioning. Near α/β somata, f_free is significantly lower after paired conditioning (n=19, µ=0.718±0.020) compared to the control condition (n=18, µ=0.735±0.025; Student's t-test, t35=2.0, p=4.99×10⁻²). No statistically significant difference was observed near γ somata between conditioned (n=12, µ=0.700±0.017) and control flies (n=11, µ=0.693±0.011; Student's t-test, t21=1.1, p=0.30).

**圖說中譯：** 天真與制約果蠅中，各型 Kenyon 細胞（KC）細胞本體周圍的 NAD(P)H 狀態。(a) 計算某一型 KC 細胞本體周圍代謝輪廓的主要步驟示意。亞型專一核標記的一般螢光強度影像與 NAD(P)H FLIM 同時記錄。標記影像經門檻法去背景雜訊，所得分割用來遮罩 FLIM 影像。遮罩後的 FLIM 影像以圓盤形核做空間合併（見方法）並擬合，取得目標區域的 f_free。每一步都以該三維影像的單一水平切面示意。比例尺 25 µm。(b) α/β、α′/β′ 與 γ 型 KC 細胞本體附近 f_free 的每隻果蠅平均值有顯著差異（單因子 ANOVA，F₂,₄₀ ＝ 7.1，p ＝ 2.3×10⁻³）。**α/β 附近（n ＝ 13，µ ＝ 0.730 ± 0.019）顯著高於 γ 附近（n ＝ 15，µ ＝ 0.701 ± 0.022；t₂₆ ＝ 3.6，Bonferroni 校正後 P ＝ 3.6×10⁻³）。** α′/β′（n ＝ 15，µ ＝ 0.715 ± 0.018）與 α/β（t₂₆ ＝ 2.0，校正後 p ＝ 0.16）或 γ（t₂₈ ＝ 1.9，校正後 p ＝ 0.21）相比都不顯著。(c) 氣味制約之後，α/β 與 γ 型 KC 細胞本體附近 f_free 的每隻果蠅平均值。**α/β 細胞本體附近，配對制約後 f_free 顯著較低（n ＝ 19，µ ＝ 0.718 ± 0.020），相對於對照條件（n ＝ 18，µ ＝ 0.735 ± 0.025；t₃₅ ＝ 2.0，p ＝ 4.99×10⁻²）。** γ 細胞本體附近，制約組（n ＝ 12，µ ＝ 0.700 ± 0.017）與對照組（n ＝ 11，µ ＝ 0.693 ± 0.011；t₂₁ ＝ 1.1，p ＝ 0.30）之間沒有統計上顯著的差異。

**解讀：**

- **這是全篇唯一承載核心主張的一格，而它的 p 是 0.0499。** 把圖說的數字攤開：配對 0.718、不配對 0.735，差 0.017，相當於對照組的 2.3%。由 t₃₅ ＝ 2.0 回推 Cohen's *d* ≈ 0.66。**在 n ＝ 18/19 之下，偵測這個大小的效果的檢定力只有 49%**（限制 6）。一個在五成檢定力下剛好擦過門檻的顯著結果，最可能的情況是真實效果比 0.017 更小。
- **(c) 的 γ 那一對，方向其實是反的。** 配對 0.700 > 對照 0.693。論文寫「appeared unaffected」是正確的（p ＝ 0.30），**但不要把它讀成「γ 沒有變化」**：以這組的 n（11/12），要偵測與 α/β 同樣大的效果，檢定力只有 32%。「α/β 有而 γ 沒有」這個亞型專一性的對比，在本篇的資料裡沒有被直接檢定過（沒有做亞型 × 條件的交互作用檢定）。
- **(b) 的三型排序是 α/β > α′/β′ > γ，單調，而中間那一型兩邊都不顯著。** 三個事後比較裡只有頭尾那一對過關。**這個排序本身（而非任一對比較）才是值得記住的結果**，因為它和三型在記憶中的時間角色（γ 管即時、α/β 管中期）排在同一個方向；但本篇只有一個資料集，排序的重現性沒有被檢驗。
- **(b) 與 (c) 的 α/β 數值不能直接相減。** (b) 是天真果蠅（資料集 6，0.730），(c) 的對照是接受不配對訓練的果蠅（資料集 8，0.735）。兩者接近，但來自不同資料集、不同場次——參考圖 3 的解讀，跨資料集的基線位移可以達到 0.02–0.04，所以這裡的「接近」是巧合還是一致，本篇的設計回答不了。
- **圖上的彩色方框依方法節是四分位距、黑線是中位數，而圖說報告的全是平均值 ± 標準差。** 更麻煩的是方法節寫「For all boxplots, whiskers show the minimum and maximum values」，**而本篇的箱線圖一條鬚線都沒有**（圖 3b、3c、4b、4c、5 全部如此，見不一致第 14 項）——所以方法節對這些圖的描述只有一半可用。**結論：不能從這張圖上目測效果量去核對圖說的數字**，兩者是不同的統計量。
- **(a) 示範的遮罩是「核標記所在的體素」，不是細胞。** 核標記（mCherry-NLS）只亮在細胞核，門檻後的遮罩沿著核的輪廓；FLIM 訊號則來自那些體素裡的一切。論文自陳這可能把緊貼的皮質膠細胞突起算進來。**從 (a) 的第二格可以直接看出遮罩有多零碎**——那是一片顆粒狀的區域，不是一個完整的細胞本體團。

### 圖 5：ALAT 敲低果蠅在制約後沒有位移

![Figure 5：ALAT 敲低果蠅中，記憶制約對 α/β Kenyon 細胞周圍 f_free 與 τ_bound 的影響](../../assets/roussel2026-fig5.jpg)

<small>圖片出處：Roussel P, Zhou M, Stringari C, et al. *eLife* 14: RP106040 (2026)，Figure 5。© 2026 Roussel et al.，**CC BY 授權**，可自由使用與散布，須標明作者與來源；全文見 [PMC12885480](https://pmc.ncbi.nlm.nih.gov/articles/PMC12885480/)。</small>

> **原圖說（Figure 5）：** Influence of memory conditioning on average f_free and τ_bound values around α/β Kenyon cells (KCs) in ALAT-KD flies. Average decay parameter values near α/β somata in ALAT-KD mutant flies following unpaired versus paired memory conditioning. Left: Within-subject averages of f_free. No significant difference was observed between unpaired (n=18, µ=0.684±0.025) and paired conditions (n=17, µ=0.690±0.027; t33=0.71, p=0.48). Right: Within-subject averages of τ_bound. No significant difference was observed between unpaired (n=18, µ=3.90±0.19 ns) and paired conditions (n=17, µ=3.90±0.15 ns; t33=0.05, p=0.96).

**圖說中譯：** 在 ALAT 敲低（ALAT-KD）果蠅中，記憶制約對 α/β Kenyon 細胞（KC）周圍 f_free 與 τ_bound 平均值的影響。圖示為 ALAT 敲低突變果蠅在接受不配對相對於配對記憶制約之後，α/β 細胞本體附近的衰減參數平均值。左：f_free 的每隻果蠅平均值。不配對（n ＝ 18，µ ＝ 0.684 ± 0.025）與配對（n ＝ 17，µ ＝ 0.690 ± 0.027；t₃₃ ＝ 0.71，p ＝ 0.48）之間無顯著差異。右：τ_bound 的每隻果蠅平均值。不配對（n ＝ 18，µ ＝ 3.90 ± 0.19 ns）與配對（n ＝ 17，µ ＝ 3.90 ± 0.15 ns；t₃₃ ＝ 0.05，p ＝ 0.96）之間無顯著差異。

**解讀：**

- **這張圖與圖 4c 的縱軸刻度並不相同（本圖左格 0.60–0.80，圖 4b/c 是 0.65–0.80），所以不能把兩張圖疊著看；但用兩邊圖說自己報的數字比，本節的推論仍然出問題。** 圖 4c 的 α/β 兩群平均在 0.718–0.735 之間；本圖的兩群平均是 0.684 與 0.690。**也就是說，ALAT 敲低把整群往下搬了約 0.04，是本篇所報學習效果（0.017）的兩倍有餘。** 論文自己指出了這個基線差異，但仍然把「位移消失」解讀成支持丙胺酸假說。**兩個競爭解釋沒有被分開：丙胺酸這條路真的是位移的來源；或者基線已經被壓到某個位置，位移沒有空間再表現。**
- **這一組沒有遺傳對照。** 本圖只比較「ALAT 敲低 × 配對」對「ALAT 敲低 × 不配對」。要支持「ALAT 敲低使基線下降」，需要的是「驅動品系單獨」與「RNAi 轉基因單獨」兩組做同樣的量測——本篇沒有，所以 0.04 的下移無法歸因到 ALAT 而非遺傳背景。
- **(左) 的陰性結果檢定力是 47%（對 *d* ＝ 0.66）。** 雖然 n（18/17）是本篇陰性組裡最大的一組，仍然不到一半。
- **(右) 的 τ_bound 兩組平均都是 3.90 ns，t₃₃ ＝ 0.05。** 這是本篇最乾淨的一個零——兩群幾乎完全重合。**但請注意這個 3.90 ns 比圖 1e 後部的 3.67 ns 高**，而兩者量的都是細胞本體那一帶。跨資料集、跨解析度的 τ_bound 不可直接並比，本篇也沒有嘗試。
- **視覺陷阱：左右兩格的縱軸都是截軸。** 左格最低刻度 0.60、右格 3.5，斷軸符號畫在座標軸**最下端**（作者有明確標示，不是藏起來的）。即使如此，截掉 0 到 0.60 這一段仍然把兩群之間的視覺距離放大了好幾倍。看圖時要回到刻度上讀。

---

## 相關

- [[s-frances-2026-sugar-sensor-ltm]] — 同一實驗室的另一條線：訓練後 KC 軸突的丙酮酸消耗速率上升。**兩篇的讀數、部位與訓練協定都不同，沒有一個實驗同時量過兩種**（[[syn-contradictions]] 3.52）
- [[c-energy-metabolism-memory]] — 本篇與 Francés 2026 共同支撐的概念頁（2026-12-04 開頁）
- [[e-kenyon-cell]] — 三型 KC 的分工，本篇加上代謝這一層
- [[e-mb008b]]、[[e-split-gal4]] — 本篇用的四條 split-GAL4 之一與該系統
- [[e-mushroom-body]] — 本篇把蕈狀體切成柄／垂直葉／水平葉／後部四塊
- [[c-memory-consolidation]] — 本篇量的時窗（訓練後 30 min–1.5 h）落在中期記憶形成期
- [[c-performance-index]] — 本篇**沒有**行為讀數，所有「果蠅學會了」都是依協定假定的
- [[t-stereotypy-to-individualization]] — 附錄一的 KC 細胞本體空間分布：族群平均可重現，單一個體無法切分
- [[s-zimmerman-2026-larval-mb-laterality]] — 左右半腦能不能合併，在本庫不是已解決的問題
- [[numbers]] — 本篇貢獻了 f_free／τ_bound 的全套數值、十個資料集的組成與成像參數
- 待開頁面：`c-flim`（螢光生命期成像）、`c-nadph-free-fraction`（f_free 這個指標本身）、`e-mb009b`（γ-KC split-GAL4，**本篇與 [[s-vogt-2014-shared-visual-olfactory-circuits]] 兩篇使用，已達開頁門檻**）、[[e-mb010b]]（全 KC split-GAL4，**2026-12-08 已開頁**）、`e-mb005b`（α′/β′ split-GAL4，目前只有本篇）、`e-mb-dsred`（MB-DsRed 標記）、`e-ants`（對位工具組）、`e-biostudies`、`c-image-registration`、`e-alat`（丙胺酸轉胺酶）、`e-ldh`（乳酸脫氫酶）、`c-glia-neuron-metabolic-coupling`

## 出處

Roussel P, Zhou M, Stringari C, Preat T, Plaçais P-Y, Genovesio A. In vivo autofluorescence lifetime imaging of spatial metabolic heterogeneities and learning-induced changes in the *Drosophila* mushroom body. *eLife* 2026;14:RP106040. DOI: https://doi.org/10.7554/eLife.106040 ．PMID 41661667．PMC12885480．

**本篇為 CC BY 開放取用**（Creative Commons Attribution License）：圖片與全文可自由使用、改作與再散布，條件是標明原作者與來源。本頁的五張圖依此授權重製，每張圖下方標有出處行。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC12885480/ 免費閱讀。
