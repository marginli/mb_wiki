---
title: "A connectome of a learning and memory center in the adult Drosophila brain"
citation: "eLife 6, e26975 (2017). doi: 10.7554/eLife.26975 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)"
created: 2026-11-30
updated: 2026-12-06
tags: [source, active, mb-learning, mb-memory-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2017-A%20connectome%20of%20a%20learning%20and%20memory%20center%20in%20the%20adult%20Drosophila%20brain.pdf -->

# A connectome of a learning and memory center in the adult *Drosophila* brain

**成年果蠅腦中一個學習與記憶中樞的連結體**

| 項目 | 內容 |
|---|---|
| **出處** | eLife 6, e26975 (2017). doi: 10.7554/eLife.26975 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/) |
| 日期 | 投稿 2017-03-19；接受 2017-07-17；線上發表 2017-07-18（PDF 第 1 頁）。PMID 28718765、PMCID PMC5550281 |
| 通訊作者 | Shin-ya Takemura（竹村伸也；takemuras@janelia.hhmi.org）、Louis K Scheffer（schefferl@janelia.hhmi.org）。PDF 只有英文名，中文名為本庫依日文漢字慣例轉寫，僅供辨識 |
| 作者 | 共 28 人，沒有標示共同第一作者。依序：Shin-ya Takemura、**Yoshinori Aso**、**Toshihide Hige**、Allan Wong、Zhiyuan Lu、C Shan Xu、Patricia K Rivlin、Harald Hess、Ting Zhao、Toufiq Parag、Stuart Berg、Gary Huang、William Katz、Donald J Olbris、Stephen Plaza、Lowell Umayam、Roxanne Aniceto、Lei-Ann Chang、Shirley Lauchie、Omotara Ogundeyi、Christopher Ordish、Aya Shinomiya、Christopher Sigmund、Satoko Takemura、Julie Tran、**Glenn C Turner**、**Gerald M Rubin**、Louis K Scheffer。粗體＝本庫其他來源頁的作者 |
| 機構 | 全員同一單位：Janelia Research Campus, Howard Hughes Medical Institute, Ashburn, United States |
| 資料庫 | Supplementary file 1：解壓後是整份連結體與突觸位置（JSON 格式，`synapse.json`、`annotations-body.json`、`bool-lobe-N.json`）與分析程式 `s.cpp`（PDF 第 36–37 頁）。本庫未下載查核。另有 Figure 6—source data 1（α 葉各細胞型的連結矩陣），本庫未取得 |
| 補充資料 | 圖補充 3 份：Figure 4—figure supplement 1（KC 輸出連結的卜瓦松分布）、Figure 4—figure supplement 2（多巴胺擴散範圍與突觸專一性）、Figure 7—figure supplement 1（阻斷劑確實擋住 KC→MBON 傳遞）。**這 3 份不在本機 PDF 內，本庫另從 PMC 取得圖檔，圖說取自 Europe PMC 全文 XML**；影片 11 支（Video 1–11）未取得，只有 PDF 上的影片說明 |
| 編輯／審查 | 審查編輯 Ronald L Calabrese（Emory University）。審查人姓名未印在 PDF 上 |

> 與本庫有關的作者：Yoshinori Aso（[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-aso-2023-upwind-neurons]] 的作者）、Toshihide Hige（[[s-hige-2015-heterosynaptic-plasticity]] 的第一作者）、Glenn C Turner 與 Gerald M Rubin。本篇的細胞型名稱全部沿用 Aso 2014a（[[s-aso-2014-mb-architecture]]），行為實驗沿用 Aso 2016（[[s-aso-2016-dan-cell-type-rules]]）的光遺傳協定，電生理沿用 Hige 2015a（[[s-hige-2015-heterosynaptic-plasticity]]）的活體全細胞記錄。
>
> **本篇為 Creative Commons Attribution（CC BY）開放取用**（PDF 第 1 頁版權欄：distributed under the terms of the Creative Commons Attribution License, which permits unrestricted use and redistribution provided that the original author and source are credited），圖片可在標明出處的條件下自由使用與散布。本庫仍依規定只給全文連結、不放 PDF；每張圖下方標明出處與授權。
>
> **單位提醒：** `pdftotext` 把本篇的 µ 一律抽成 m（例如「1 mM tetrodotoxin」「40 × 50 × 120 mm」）。本頁依 PDF 原圖與 Europe PMC 的 XML 全文改回 µM、µm；引用時不要照抽出的文字層抄。

---

## 為什麼重要

> 本節假設讀者已略知果蠅嗅覺學習的輪廓。**完全不熟的讀者可以先看「科普文」一節**；術語另見「專業文」開頭的「本頁用語」表。

（本頁的三個標記先交代：像 [[e-kenyon-cell]] 這樣的雙中括號是指向本庫另一頁的內部連結；「？待查」是本庫用來標「值得查證、但目前沒有來源可以回答」的記號，標了就先不填答案；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據。）

**這是本庫第一篇以電子顯微鏡逐顆重建成蟲蕈狀體局部、數到每一個突觸的來源，也是 [[s-li-2020-mb-connectome]] 的前身。** 先交代三個角色：Kenyon 細胞（KC）是蕈狀體裡負責編碼氣味的主要神經元；蕈狀體輸出神經元（MBON）讀出 KC 的訊號、推動果蠅靠近或走開；多巴胺神經元（DAN）送來「好事或壞事」的訊號，在學習時改寫 KC 與 MBON 之間的接點。 在它之前，蕈狀體的迴路圖來自光學顯微鏡：[[s-aso-2014-mb-architecture]] 用遺傳標記看出每一型細胞的分枝落在哪一格（區室，見 [[c-mb-compartment]]），但光學顯微鏡看不到突觸，只能說「兩群細胞的分枝重疊」，不能說「誰接到誰、接了幾個」。本篇把伸進 α 葉三個區室（α1、α2、α3）的 983 顆神經元，在 α 葉裡的部分全部重建，標出 89,406 個突觸前位點與 224,697 個突觸後位點。Li 2020 三年後把同樣的事做到整個蕈狀體，並在正文中說它確認了本篇三個區室的組織在另一隻、不同性別的果蠅上保守。

**它給本庫幾條主題線各補了一塊硬資料，也拆掉了一個習以為常的假設。** 對 [[t-dopamine-to-plasticity]]：多巴胺神經元（DAN）的突觸只有 KC→MBON 突觸數的約十分之一，只有 6% 的 KC→MBON 突觸在 300 nm 內有 DAN 末梢，所以作者推論多巴胺必須以「體積傳遞」（擴散一段距離）作用，而不是一對一的點對點傳遞。對 [[t-mbon-dan-feedback]]：KC 的軸突不只輸出給 MBON，也直接輸出給 DAN（KC→DAN 突觸比 DAN→KC 還多），為作者在討論中提出的推測「DAN 的反應本身可能因學習而改變（形成負回饋）」提供一條解剖路徑；KC→DAN 突觸有功能的證據，作者引的是同年的 Cervantes-Sandoval 2017（本庫未收錄）。最出人意料的是 **DAN 直接接到 MBON**：在三個區室都看到，作者並用光遺傳（讓特定神經元帶上感光蛋白、用光把它打開）加全細胞記錄（用玻璃微電極直接量一顆神經元的膜電位）證明，在 α1 這是一條單突觸（中間沒有經過第三顆細胞）、慢速、興奮性的連結，強到能讓 MBON 放電。α1 的 DAN 叫 PAM-α1、MBON 叫 MBON-α1。在此之前，模型普遍把 DAN 當成只負責「改寫 KC→MBON 突觸」的老師；本篇說它同時也能直接推動學生（MBON）。

**它的限制同樣決定了它能被怎麼引用。** 全部連結數來自**一隻 5 日齡雄蠅的一側 α 葉**，沒有重複個體；突觸是靠形態判讀，不能偵測電突觸（間隙連接）；電生理只在 α1 做過；行為的記憶實驗只在 α1 與 α3 做過（另有一組未訓練果蠅的偏好實驗，活化的 DAN 包括 α2 與其他區室的）。所以它對「某一型細胞有幾個突觸」是精確的計數，對「其他個體也一樣」與「這些突觸有沒有功能」則只是單一樣本與少數驗證。本庫引用它時，凡是突觸數都應帶上「一隻雄蠅、α 葉」這個前提；凡是功能主張，都只限 α1 的 PAM-α1→MBON-α1。

---

## 論文摘要（原文與中譯）

> Understanding memory formation, storage and retrieval requires knowledge of the underlying neuronal circuits. In *Drosophila*, the mushroom body (MB) is the major site of associative learning. We reconstructed the morphologies and synaptic connections of all 983 neurons within the three functional units, or compartments, that compose the adult MB's α lobe, using a dataset of isotropic 8 nm voxels collected by focused ion-beam milling scanning electron microscopy. We found that Kenyon cells (KCs), whose sparse activity encodes sensory information, each make multiple en passant synapses to MB output neurons (MBONs) in each compartment. Some MBONs have inputs from all KCs, while others differentially sample sensory modalities. Only 6% of KC>MBON synapses receive a direct synapse from a dopaminergic neuron (DAN). We identified two unanticipated classes of synapses, KC>DAN and DAN>MBON. DAN activation produces a slow depolarization of the MBON in these DAN>MBON synapses and can weaken memory recall.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 要理解記憶的形成、儲存與提取，需要知道底層的神經迴路。在果蠅中，蕈狀體（MB）是聯結式學習的主要部位。我們以聚焦離子束研磨掃描電子顯微鏡取得各向同性 8 nm 體素的資料，重建了構成成蟲蕈狀體 α 葉的三個功能單位（區室）內全部 983 顆神經元的形態與突觸連結。我們發現，以稀疏活動編碼感覺資訊的 Kenyon 細胞（KC），每一顆都在每個區室對 MB 輸出神經元（MBON）形成多個途經式突觸。有些 MBON 接收全部 KC 的輸入，另一些則對不同的感覺模態有差別地取樣。只有 6% 的 KC>MBON 突觸接受來自多巴胺神經元（DAN）的直接突觸。我們辨識出兩類事先沒預料到的突觸：KC>DAN 與 DAN>MBON。在這些 DAN>MBON 突觸中，DAN 的活化使 MBON 產生慢速去極化，並能削弱記憶的提取。

---

## 科普文

想像一條很長的走廊，天花板上並排拉著一千條電線，每條電線從走廊的一頭一路通到另一頭。走廊被隔成三個房間。每個房間裡有幾個「收聽員」，他們把手搭在經過的電線上，聽電線傳來的訊號；每個房間也有一兩位（或十幾位）「督察」，督察的工作是在某件事發生時，把該房間裡收聽員和電線之間的接頭調鬆或調緊。果蠅腦裡負責嗅覺學習的蕈狀體，在本篇研究的這一段，大致就是這個樣子：電線是 Kenyon 細胞（KC）的軸突，收聽員是蕈狀體輸出神經元（MBON），督察是多巴胺神經元（DAN），三個房間是 α 葉的三個區室 α1、α2、α3。這個比喻只用來說明位置關係；它不代表 KC 的訊號在電線上是連續不斷的——事實上每次聞到一個氣味，一千條電線裡只有一小部分會亮起來。

**難題：以前的地圖只畫到「誰和誰在同一個房間」，畫不到「誰的手搭在誰身上」。** 光學顯微鏡看得出某型 MBON 的分枝和某型 DAN 的末梢落在同一個區室，但突觸只有幾十奈米大，光學顯微鏡看不見。所以「每條電線是不是在每個房間都接到收聽員」「督察是不是真的貼著每個接頭」這些問題，過去都是假設，不是觀察。**要回答它們，只能把那一段組織切成極薄的片，一片一片拍電子顯微鏡照片，再把每一顆細胞在三維裡描出來。**

**解法：把一隻雄蠅的 α 葉整塊拍下來，再逐顆描出來。** 作者用一種會邊削邊拍的電子顯微鏡（聚焦離子束掃描電子顯微鏡，FIBSEM），連續拍了五週，得到一塊約 40 × 50 × 120 µm 的影像，解析度在三個方向上都是 8 nm。電腦先自動把影像切成一塊塊細胞、標出疑似突觸的地方，再由人逐一校對，校對總共花了約 8 人年。最後重建出 983 顆細胞在 α 葉裡的部分：949 顆 KC、3 型共 20 顆 DAN（以全腦計）、5 型共 8 顆 MBON、2 型從別的區室送訊號過來的 MBON（共 3 顆），以及 APL（遍布整個蕈狀體、全面抑制 KC 的神經元）、DPM（遍布各葉、與記憶鞏固有關的神經元）、一顆分泌 SIFamide 胜肽的神經元。

**第一個發現：每條電線在每個房間都接到收聽員。** 在 α1 與 α3，每個區室各有兩顆 MBON，它們的分枝鋪滿整個房間；全部 949 顆 KC 都對這兩顆 MBON 形成突觸（α3 有一顆 KC 的軸突沒伸到頂，是唯一的例外）。在 α2，三型 MBON 各佔房間的不同角落，例如 MBON-α2p3p 有超過 75% 的輸入來自只佔 8% 的「後層」KC，而後層 KC 對氣味沒有反應，所以它聽到的主要不是氣味訊號；但即使如此，在它分枝鋪到的範圍裡，每條經過的電線都接上了。**換句話說，蕈狀體每一格都拿到差不多同一份感覺資訊，這正是「每格各自學習、平行儲存」這個說法需要的前提。**

**第二個發現：督察的手並沒有貼著每個接頭。** DAN 送到 KC 的突觸，只有 KC 送到 MBON 突觸數的約十分之一；在三個區室合計，只有 6% 的 KC→MBON 突觸在 300 nm（約一顆小細胞器的大小）範圍內有 DAN 的末梢。可是先前的電生理實驗顯示，DAN 一活化，幾乎所有 KC→MBON 突觸都會被削弱。作者因此主張，多巴胺是先釋放出來、再擴散一小段距離作用到附近的接頭上，這叫「體積傳遞」。作者還算了一筆：如果多巴胺有效作用範圍是 2.5 µm，同一房間的接頭有 99% 碰得到，隔壁房間只有 1%。這是作者舉的整體例子；本頁依補充圖逐一看各個收聽員，隔壁房間的比例從約 1% 到約 9% 不等。**所以不需要牆壁，光靠距離就能讓每個房間的督察只管自己的房間。**

**第三個發現：有兩種事先沒人預料的接線。** 一是電線反過來接到督察身上（KC→DAN），而且數量比督察接到電線的還多；這表示督察在下指令的同時，也一直在聽電線上的訊號。二是督察直接把手搭在收聽員身上（DAN→MBON），三個房間都有。作者在 α1 做了實驗：用光打開 α1 的 DAN（PAM-α1），同時記錄 α1 的 MBON（MBON-α1）的電位。先加藥把神經放電和 KC 送訊號用的乙醯膽鹼通道都擋住，排除「DAN 先叫醒 KC、KC 再叫醒 MBON」這條間接路線；結果 MBON 仍然出現一個慢慢升起、幾十秒才退的興奮反應，再加入多巴胺受體的阻斷劑，反應就大幅縮小。**這是「DAN 不只是老師，也會直接推學生一把」的第一個生理證據。**

**代價：這張地圖只描了一隻果蠅、一段葉、一種突觸。** 它只來自一隻 5 日齡雄蠅的一側 α 葉，沒有第二隻可以比較；突觸是從照片上的形狀判斷的，電突觸（細胞之間直接通電的小孔）在這種照片上看不到，所以完全沒有計入。DAN→MBON 的生理實驗只在 α1 做過。行為實驗則顯示：在測試記憶的當下把該區室的 DAN 打開，果蠅對學過的氣味的反應會變弱（α1 的獎賞記憶與 α3 的懲罰記憶都是如此）；但作者自己寫明，這個實驗分不出效果是來自 DAN→MBON 這條新接線，還是來自 DAN 對 KC 或其他細胞的作用。

**最容易被誤讀的一點：「每顆 KC 都接到 MBON」是解剖上的接，不等於電生理上的通。** 先前用電生理量 α2 的 MBON-α2sc 時，只有約 30% 的 KC 看得出有連結；本篇的電子顯微鏡則說幾乎每顆經過的 KC 都有突觸。作者提出兩種解釋——多數突觸平常是「沉默」的，或者電生理實驗用的藥物壓低了偵測率——但沒有實驗決定是哪一種。**所以本篇的突觸數是「有幾個接頭」，不是「有幾個接頭在傳訊號」。**

---

## 專業文

### 本頁用語

| 詞 | 本頁的意思 |
|---|---|
| α 葉、區室 | KC 軸突成束形成的垂直葉。由近（根部）而遠分成 α1、α2、α3 三個區室，以 DAN 末梢與 MBON 樹突的範圍界定（見 [[c-mb-compartment]]） |
| KC 亞型 | α 葉的 KC 依軸突在葉內的位置分成後層 α/βp（posterior）、表層 α/βs（surface）、核心層 α/βc；核心再分外核心 α/βc(o) 與內核心 α/βc(i)。α/βsc＝非後層的合稱。本篇：949 ＝ 480 s ＋ 132 c(o) ＋ 259 c(i) ＋ 78 p |
| 途經式突觸（en passant） | 軸突沿途、不在末端形成的突觸 |
| 匯聚（convergence）、玫瑰花結（rosette） | 本篇自訂：兩顆 KC 在 300 nm 內一起接到同一個突觸後目標＝匯聚；匯聚處兩顆 KC 的接觸面上另有一處電子緻密區（作者僅依形態解讀為 KC 之間可能互為突觸）＝玫瑰花結 |
| 多聯突觸（polyadic） | 一個突觸前位點對應多個突觸後成分。果蠅的化學突觸多半如此 |
| DCV | 緻密核心小泡（dense-core vesicle），一般用來裝神經胜肽等；清亮小泡則裝典型的小分子傳遞物 |
| 體積傳遞 | 傳遞物離開釋放點後擴散一段距離，作用到非緊貼的目標上 |
| 前饋 MBON | 樹突在別的區室、軸突伸進 α 葉的兩型 MBON：麩胺酸性的 MBON-β1>α 與 GABA 性的 MBON-γ1pedc>α/β |
| PI | 表現指數（performance index），見 [[c-performance-index]]。本篇圖 8：［（在 A 氣味象限的果蠅數）−（在 B 氣味象限的果蠅數）］÷ 總數 |
| TTX、MEC、SCH 23390 | 河豚毒素（擋動作電位）、mecamylamine（擋尼古丁型乙醯膽鹼受體）、D1 型多巴胺受體拮抗劑 |

### 一、概述

**主要問題。** 論文在引言列出五個問題：(1) 每顆 KC 是否在每個區室都有突觸，同一區室的不同 MBON 是否讀同一批 KC；(2) DAN 的突觸在哪裡、作用目標是誰、是體積傳遞還是局部傳遞，區室之間有沒有像膠質細胞層那樣的實體邊界；(3) 兩型前饋 MBON 在 α 葉裡接到誰；(4) 遍布整個蕈狀體的 APL 與 DPM 在局部怎麼連；(5) 三個區室在記憶的價性、時間歷程與 DAN／MBON 數目上不同，微迴路是否也不同。

**重要性。** 在此之前，蕈狀體的「標準模型」——KC 的稀疏活動代表氣味、DAN 在配對時削弱活化中的 KC→MBON 突觸、每個區室是平行的學習單位——幾乎全部建立在光學解剖、遺傳操作與生理上，沒有突觸層級的驗證。昆蟲蕈狀體過去的電顯研究（蟑螂 Mancini & Frontali 1967/1970、蝗蟲 Leitch & Laurent 1996、果蠅 Technau 1984）體積太小，多數神經突無法歸到細胞型。

**發表當時的領域現狀（2017）。** 細胞型名單已由 Aso et al. 2014a（[[s-aso-2014-mb-architecture]]）定出：每側約 2000 顆 KC、21 型 MBON、20 型 DAN、16 個區室（本篇引言的寫法）。DAN 作用於 KC 突觸前的看法來自受體突變的細胞型專一回補（Kim et al. 2007 等），但突觸後機制也有人提出（Cassenaer & Laurent 2012、Pai et al. 2013），Crocker et al. 2016 在 MBON 測到多巴胺受體的轉錄本。同年，幼蟲蕈狀體的完整連結體（Eichler et al. 2017）平行發表，看到相同的新連結。全腦電顯資料集（FAFB，2018；hemibrain，2020）都還沒有出現。

### 二、方法

```mermaid
flowchart TD
  A["5 日齡雄蠅（CantonS ♀ × w1118 ♂ 子代）<br/>振動切片 200 µm、戊二醛＋多聚甲醛固定 10–15 分"] --> B["高壓冷凍、冷凍置換 3 天<br/>（1% 四氧化鋨、0.2% 醋酸鈾）<br/>Durcupan 環氧樹脂包埋"]
  B --> C["X 光顯微鏡定位、修成 ~200 µm 立方塊"]
  C --> D["FIBSEM（Zeiss NVision40）<br/>每次削 2 nm、像素 8 nm、約 60,000 個循環、5 週<br/>四層平均成 8×8×8 nm 體素"]
  D --> E["自動偵測突觸前位點（DAWMR 網路）<br/>約 90% 召回率下 75% 準確率"]
  E --> F["自動分割：分水嶺＋超體素聚合<br/>刻意偏向「切太碎」"]
  F --> G["人工校對 ~8 人年<br/>突觸前→另一人標突觸後→聚焦校對→指派孤兒碎片"]
  G --> H["比對 Aso 2014a 光學影像指認細胞型"]
  H --> I["連結統計：卜瓦松 χ²、Fisher 精確檢定、Pearson 相關"]
  D -.-> J["第二隻果蠅：4×4×4 nm 高解析小體積<br/>只用來看突觸形態"]
  I --> K["功能驗證（α1）：離體鈣成像 n＝7；活體全細胞記錄 n＝4–6"]
  I --> L["行為（α1、α3）：四象限光遺傳競技場 N＝8–20"]
```

**樣本與影像。** 一隻 5 日齡雄蠅（CantonS 雌 × w1118 雄的子代）。影像體積約 40 × 50 × 120 µm（圖 1B），涵蓋垂直葉；Video 1 顯示的部分約 35 × 35 × 77 µm、約 9,600 張連續影像。FIBSEM 參數：30 kV 鎵離子束每次在 180 × 180 µm 範圍削去 2 nm，掃描電子顯微鏡在約 40 × 40 µm 的範圍以 8 nm 像素、3 nA、1.5 keV 著陸能量、每像素 1.25 MHz 收背向散射電子；樣品加偏壓 400 V。高解析的第二組資料來自另一隻果蠅、同樣製備，以 0.2 nA、700 V、200 kHz 取像，速度慢約 100 倍，所以只拍局部。

**重建與校對。** 先以 α 葉周圍的膠質細胞與形態框出 α 葉；突觸前位點由 DAWMR 網路（Huang & Jain 2013）預測，參數刻意偏向「寧多勿漏」（約 90% 召回率、約 75% 準確率），再由校對者逐一確認；另一位校對者再標出每個突觸前位點的突觸後夥伴，並以特殊標籤標記匯聚突觸。分割採 Parag et al. 2015 的方法，體素分類器以「保守」策略訓練、偏向不把兩顆細胞誤合；之後以 Raveler 做聚焦校對（Plaza 2016，一連串是／否的合併決定），以 NeuTu-EM 與 DVID 管理。未能歸屬的小碎片（「突觸孤兒」）在有把握時人工併入大細胞。

**細胞型指認。** 因為體積只涵蓋 α 葉，每顆細胞只重建了在 α 葉裡的部分，靠和 Aso 2014a 光學影像比對形態指認；分枝難分時，用軸突進入葉的位置（例如 PPL1-α3 從後方進、MBON-α3 從內側進；DPM 從後內側以粗軸突進入、APL 從後方以極細軸突進入）。早期觀察到的連結規律也被用來交叉核對：MBON 的樹突沒有突觸前位點、APL 只接 KC 不接 DAN、DPM 兩者都接。

**統計。** 卜瓦松檢定：以同樣的平均與總連結數建立分布，只用期望值 ≥ 0.5 的格子算 χ² 與 p；兩組連結是否獨立用 Fisher 精確檢定；分布是否同源用 Kolmogorov–Smirnov 檢定；突觸強度向量之間用 Pearson 相關。

**鈣成像（圖 7B）。** 雌蠅、羽化後 2–4 天，飼料加 0.2 mM 視黃醛、避光飼養。PAM-α1 以 split-GAL4（R58E02-p65ADZp；R32D11-ZpGAL4DBD）表現 Chrimson-tdTomato，MBON-α1 以 52G04-LexA 表現 GCaMP6s。腦離體置於 20 °C 生理液，雙光子 920 nm、25× 物鏡、512 × 512 像素、約 9 Hz（五張平均）、12 mW。光刺激 660 nm LED 經數位微鏡、0.24 mW/mm²，三個 100 ms 脈衝、間隔 60 s；作圖用第二個脈衝，**未做標準化**。TTX 1 µM、MEC 250 µM，以 15 倍儲備液加入、浸潤 4 分鐘。

**電生理（圖 7C–F、圖 7—圖補充 1）。** 依 Hige et al. 2015a 的活體全細胞記錄；627 nm 紅光 LED 經 60× 水浸物鏡、1.1 mW/mm²，**每次 2 ms**、每 75 s 一次，記三到五次後灌流 TTX（1 µM）與 MEC（250 µM）。受體拮抗實驗另用 ChrimsonR（MB043C 驅動 PAM-α1；R71C03-LexA 驅動 GFP 標 MBON-α1），在 TTX＋MEC 下再灌入 SCH 23390（100 µM）。KC→MBON 對照：以 MB008D 讓全部 α/β KC 表現 ChrimsonR、光刺激 100 ms。作者另說用 ChrimsonR 與 GFP 的另一組基因型得到「定性相似」的結果（data not shown）。

**行為（圖 8）。** 依 Aso & Rubin 2016 的四象限光遺傳嗅覺競技場（[[e-olfactory-arena]]），627 nm 紅光、34.9 µW/mm²，每次 1 s 開、1 s 關共 30 次（60 s）。雌蠅 4–10 日齡、每組約 20 隻、25 °C、50% 相對濕度、黑暗。氣味 3-octanol 與 4-methylcyclohexanol 都以 1:1000 稀釋於石蠟油。獎賞實驗（MB043C）先在 1% 瓊脂上飢餓 48 小時。測試時若要同時活化 DAN，在 60 s 測試期間同樣給 30 次 1 s 紅光。錄影 30 幀／秒、Fiji 分析。

### 三、結果

#### 3.1 資料規模與細胞清單（圖 2、圖 3）

| 類別 | 細胞 | 數目（本篇） |
|---|---|---|
| KC | α/βsc（表層＋核心） | 871（480 s ＋ 132 c(o) ＋ 259 c(i)） |
| KC | α/βp（後層） | 78 |
| α3 | PPL1-α3（DAN）／MBON-α3 | 2／2 |
| α2 | PPL1-α′2α2（DAN）／MBON-α2sc、MBON-α2p3p、MBON-α2sp | 2／1、2、1 |
| α1 | PAM-α1（DAN）／MBON-α1 | 16／2 |
| 跨三區室 | APL、DPM、SIFamide 神經元、MBON-β1>α、MBON-γ1pedc>α/β（同側與對側） | 各 1，γ1pedc>α/β 共 2 |
| **合計** | | **983** |

> 驗算：949 KC ＋ 2＋2 ＋ 2＋1＋2＋1 ＋ 16＋2 ＋ 6 ＝ 983。**MBON 的數目是每半腦，DAN 是每腦**（作者說明：每顆 DAN 同時支配兩側蕈狀體，所以 α 葉裡同時看得到同側與對側的 DAN）。949 與先前光學計數的約 1000 顆 α/β KC（Aso et al. 2009）相符；後層 78 顆對 Aso 2014a 估的約 90 顆。

**一型新細胞：MBON-α2sp。** 全部重建的分枝中，只有這一型在光學資料裡沒有對應，作者以它命名（※ 推論：字尾 sp 應指表層＋後層，論文沒有解釋命名，依據是討論中說它「more to the surface and posterior」）；它的傳遞物不明（圖 10 圖說以灰字標示）。α1 裡有少數分枝太小、在離開影像範圍前無法接到已辨識的細胞，作者依光學解剖推測是 APL、DPM 與 MBON-γ1pedc>α/β 的片段。**這是 MBON-γ1pedc>α/β 在 α1 的突觸數全部缺漏的原因**（表 5 的星號）。

**一處光學與電顯不符：MBON-α2p3p。** Aso 2014a 的光學資料顯示它有少數樹突伸進 α3（這也是名字裡「p3」的來由），本篇的電顯重建卻看到它的樹突只在 α2。作者只陳述差異，沒有解釋。⚠️ 跨來源，見 [[syn-contradictions]] 1.17。

**突觸總數。** 89,406 個突觸前位點、224,697 個突觸後位點（後者人工標註，主要依與突觸前位點的相鄰關係）。93% 的突觸後位點可追回已辨識細胞的主幹；其餘 7% 在無法追蹤的細枝上，作者依其小而不連續判斷是已知細胞的碎片而非另一型細胞。86% 的突觸兩端細胞型都已確定。

#### 3.2 突觸形態與小泡（圖 4、圖 5、表 1）

**匯聚與玫瑰花結非常普遍。** 在連到 MBON 的 54,234 個 KC 突觸前位點中，80–93%（依 MBON 而異）屬於匯聚、62% 屬於玫瑰花結。其他目標比例較低：KC→DAN 60% 匯聚、37% 玫瑰（9,615 個突觸前位點）；KC→APL 69%／32%（9,063）；KC→SIF 44%／35%（68）；KC→DPM 56% 匯聚但只有 12% 玫瑰（7,168）。KC→KC 突觸有 55% 出現在玫瑰花結中。兩顆 KC 在一個玫瑰花結相遇，並不提高它們在別處再相遇的機率。

**KC 之間的突觸。** KC→KC 的突觸前位點通常還有另一個突觸後夥伴，最常是 MBON；依區室不同，70–85% 的情況是兩顆 KC 都接到同一根 MBON 樹突，構成 KC<>KC>MBON 三角形（圖 5A–B）。表 8：每顆 KC 平均從 9.5–34 顆同亞型的 KC 收到輸入，每對只有約 1.1–1.3 個突觸。討論中作者寫：若把形態判定的 KC>KC 都算成有功能的突觸，**表層 KC 最常見的輸出對象是其他表層 KC**；與幼蟲比較時則寫「成蟲 α 葉的 KC 有 48% 的突觸接到其他 KC，幼蟲上垂直葉為 45%」。

**小泡（表 1）。** 除了 SIFamide 神經元只有大型 DCV（約 125 nm）、MBON-γ1pedc>α/β 幾乎沒有 DCV（見下）之外，其餘各型同時有清亮小泡（40–50 nm）與 DCV，作者因此說蕈狀體多數細胞可能使用多種傳遞物。DCV 直徑（每型量 100 顆，平均 ± 標準差）：KC 74.6 ± 10.1、PPL1-α3 **107.8 ± 19.6**、PPL1-α′2α2 84.4 ± 14.9、PAM-α1 80.3 ± 10.8、MBON-β1>α 83.2 ± 16.9、APL 82.8 ± 12.8、DPM 80.8 ± 12.2；MBON-γ1pedc>α/β 幾乎沒有 DCV。樹突在 α 葉的 MBON 在影像範圍內沒有突觸前位點，所以不知道它們的小泡。

**作者自陳的判讀限制。** 多數 KC 突觸的突觸前緻密區是長條形而非典型的 T 型，作者不排除貼近細胞膜的大型 DCV 偶爾被誤認為突觸前緻密區；8 nm 資料中突觸後緻密區難認，多數突觸後目標只依「貼著突觸前位點」判定；間隙連接完全偵測不到。

#### 3.3 感覺資訊的遞送：每顆 KC 都接到每格的 MBON（表 2、表 3、圖 4—圖補充 1）

| MBON | 突觸前 KC 數 | KC→MBON 突觸數 | 每顆 KC 平均 | 來自 α/βp 的比例 |
|---|---:|---:|---:|---:|
| MBON-α3-A | 948 | 12,770 | 13.47 | 3.9% |
| MBON-α3-B | 948 | 13,129 | 13.85 | 5.4% |
| MBON-α2p3p-A | 236 | 1,311 | 5.56 | 75.2% |
| MBON-α2p3p-B | 168 | 692 | 4.12 | 83.7% |
| MBON-α2sc | 909 | 11,281 | 12.41 | 0.6% |
| MBON-α2sp | 823 | 3,529 | 4.29 | 19.7% |
| MBON-α1-A | 949 | 9,303 | 9.80 | 11.4% |
| MBON-α1-B | 949 | 9,286 | 9.79 | 11.9% |
| **合計** | | **61,301** | | |

> 依表 2 重製；合計為本頁加總。**正文另一處寫「3825 out of 61486」，與此合計差 185**（⚠️ 單篇自身不一致，見 3.4）。

**α1 與 α3：全部 KC 都接上。** 每顆 KC 對這兩格的 MBON 都有突觸，正文寫平均 α3 28 ± 8、α1 20 ± 6 個。※ 推論：這兩個數應是「對該格兩顆 MBON 合計」——表 2 的每顆 MBON 平均是 13.5／13.9（α3）與 9.8／9.8（α1），兩兩相加為 27.3 與 19.6；正文的句子卻寫成「onto each of these MBONs」（⚠️ 措辭與表不一致）。唯一的例外是一顆軸突沒伸到 α3 的 KC，作者判斷為發育異常。

**α2：三型 MBON 偏取不同的 KC。** MBON-α2p3p 75–84% 的 KC 輸入來自只佔 8% 的 α/βp；MBON-α2sc 幾乎只收 α/βsc（99.4%）。α/βp 不對氣味起反應（引 Perisse 2013），樹突也與對氣味有反應的 KC 在空間上分開（引 Lin 2007、Tanaka 2008；[[s-aso-2014-mb-architecture]] 寫明在背側副萼），所以這兩型 MBON 讀的感覺模態有強烈偏向。但表 3 顯示，**在主要分枝區之內，MBON 對每顆 KC 都有連結**：MBON-α2sc 收全部 480 顆表層、132 顆外核心、259 顆內核心；MBON-α2p3p 兩顆都收全部 78 顆後層。主區以外則弱而不完整（例如 MBON-α2p3p-A 只收到 138／480 顆表層 KC、每顆平均 2.17 個突觸），MBON-α2sp 只收外側一半的核心 KC（內核心 145／259）。

**連結看不出結構：卜瓦松分布。** 每顆 KC 對某顆 MBON 的突觸數，分布接近以「總突觸數 ÷ KC 數」為平均的卜瓦松分布——也就是每個突觸獨立、隨機地落到某顆 KC 上，沒有自由參數。作者以此支持「發育時每個突觸的形成不考慮其他突觸的位置」。另外兩個證據：(1) 同一格的兩顆 MBON 各自從某顆 KC 收到幾個突觸，彼此幾乎不相關（Pearson r：α3 的表層／核心／後層 0.01、0.21、0.27；α1 為 0.00、0.21、0.41）；(2) 兩顆 PPL1-α′2α2 各自接到約一半的 KC（52.3% 與 49.6%），兩顆都不接的 23.5%、兩顆都接的 25.4%，與獨立無異（Fisher 精確檢定 p＝0.7）。正文另舉一例：一顆 PPL1-α′2α2（正文寫成「PPL1-05-A」，由表 4 的 151 個突觸可對到 PPL1-α′2α2-A）對 78 顆後層 KC 共 151 個突觸，卜瓦松預測 0／1／2／3 個突觸的 KC 數平均為 11.1／21.8／21.1／13.6，實測依序 10、23、24、12、3、4、2，χ²＝5.3（自由度 7）。

> 驗算：10＋23＋24＋12＋3＋4＋2＝78 ✓。151 ÷ 78 ＝ 1.936；78 × e^−1.936 ＝ 11.3，論文寫 11.1（差 0.2，可能是四捨五入或用了略不同的平均）。兩顆 PPL1-α′2α2 的「52.3% 與 49.6%」**與表 4 對不上**：表 4 的突觸後 KC 數是 455 與 484，除以 949 為 47.9% 與 51.0%；找不到一個共同分母能同時得出 52.3% 與 49.6%（⚠️ 單篇自身不一致）。獨立性的判斷不受影響：52.3% × 49.6% ＝ 25.9%，與實測兩者都接的 25.4% 相近；且 52.3 ＋ 49.6 − 25.4 ＝ 76.5 ＝ 100 − 23.5，四個百分比彼此一致。

#### 3.4 多巴胺的輸入：少、分散、須靠擴散（表 4、表 6、圖 4—圖補充 2）

**DAN→KC 突觸遠少於 KC→MBON。** 正文寫約為後者的 10%；以表 4 與表 2 加總，三格 DAN→KC 共 6,459 個（α3 2,982、α2 1,466、α1 2,011），對 KC→MBON 61,301 個，為 10.5%。**只有 6% 的 KC→MBON 突觸（3,825／61,486）在 300 nm 半徑內有 DAN 末梢**；平均而言，離某個 KC→MBON 突觸最近的 DAN→KC 突觸在 800 nm 以外，中間還隔著 10 個以上的其他突觸（多為 KC>KC、KC>MBON、KC>DAN）。並非每顆 KC 都收到 DAN 輸入：α2 有 23.5% 的 KC 沒有任何 DAN 突觸。

**作者的推論：體積傳遞。** 因為電生理顯示 DAN 幾乎削弱所有 KC→MBON 突觸（結果節引 Hige 2015a；討論節引 Cohn 2015、Hige 2015b），而 DAN 末梢只貼近其中 6%，多巴胺必須擴散。圖 4—圖補充 2 計算：若有效作用範圍為 2.5 µm，同格 99% 的 KC→MBON 突觸在範圍內、鄰格只有 1%；討論中寫「只需擴散約 2 µm 就能碰到同格每一個 KC→MBON 突觸」。電顯影像中**看不到任何像膠質細胞層的區室邊界**，Kremer et al. 2017 的光學研究也沒有。

**α2 與 α1 的差別。** α3、α2 各由一對 PPL1（一顆同側、一顆對側）支配，每顆都鋪滿整格；所以 α2 的三型 MBON 雖然讀不同的 KC，DAN 卻是同一對——作者推論這些突觸受到「協同」調控。α1 則由 16 顆 PAM-α1 支配，每顆的範圍較小（圖 2N、表 4），作者保留了「α/βsc→MBON 與 α/βp→MBON 被不同 PAM 分別調控」的可能。表 4 顯示 PAM-α1-N 與 -P 對 KC 的突觸有約 76% 打在後層 KC（95／125、63／82 個突觸），其餘多數 PAM-α1 低於 30%。

#### 3.5 APL 與 DPM：全葉一致、各自模組化（表 5、圖 6）

兩者都從 KC 收大量輸入（KC→APL 9,128、KC→DPM 7,224 個突觸），也從三格的 DAN 收少量輸入。輸出方面，**APL 不接任何 DAN，也不接 MBON-α1 以外的 MBON**（α1 兩顆 MBON 各 29、34 個）；DPM 則對三格的 MBON 與 DAN 都有輸出，而且對 MBON-α1 特別多（134 與 111 個），作者把這與 DPM 參與獎賞長期記憶鞏固、而鞏固發生在 α1（引 Krashes & Waddell 2008、Ichinose 2015）並列，但說角色不明。兩者的輸入與輸出側寫在三格之間都很相似（圖 6），與 DAN、MBON 每格迥異形成對比。

**模組化的形態。** DPM 的軸突在葉外就分成三大支，一支管 α1、兩支管 α2 與 α3（圖 2E 以顏色區分）；作者以此解釋先前「嫌惡學習後 DPM 的鈣訊號變化只出現在垂直葉分支」（Yu 2005b）。APL 則以一系列在 α 葉內彼此不相連的獨立分支穿過 α 葉，作者推測每支可能是一個局部回饋抑制單位。

#### 3.6 兩類新連結：KC→DAN 與 DAN→MBON（表 6、表 7、圖 7）

**KC→DAN 比 DAN→KC 多。** 正文：α3 5,037 對 2,982、α2 1,699 對 1,466、α1 3,054 對 2,011。**本頁以表 7 加總，α2 的 KC→DAN 是 1,600（809＋791），不是 1,699**；α3 與 α1 與表 7 一致（⚠️ 單篇自身不一致）。討論中「KC→DAN 是 DAN→KC 的 1.5 倍」用表 7 加總為 9,691／6,459 ＝ 1.50，用正文數字為 1.52，結論不受影響。

**DAN→MBON：三格都有。** 表 6：

| DAN | MBON | DAN→MBON 突觸 | 佔該 MBON 的 KC 輸入 |
|---|---|---:|---:|
| PPL1-α3（2 顆合計） | MBON-α3-A／-B | 456／451 | 3.57%／3.43% |
| PPL1-α′2α2（2 顆合計） | MBON-α2p3p-A／-B | 26／12 | 1.95%／1.66% |
| | MBON-α2sc | 246 | 2.18% |
| | MBON-α2sp | 91 | 2.57% |
| PAM-α1（16 顆合計） | MBON-α1-A／-B | 727／736 | 7.77%／7.90% |
| **合計** | | **2,745** | |

> 合計 2,745 ÷ KC→MBON 61,301 ＝ 4.48%，與討論中的「4.5%」一致（幼蟲為 3.4%）。

**作者為什麼認為值得做生理：稀疏編碼的換算。** DAN→MBON 只有 KC→MBON 的 2–8%，但任一時刻活化的 KC 只有約 6%（引 Campbell 2013、Turner 2008），所以作者寫「若單一 DAN 的突觸全部活化，MBON 從 DAN 與 KC 收到的活化輸入總量**可能相當**」。本頁用表 2 與表 6 檢驗見第五節第 6 條。

**功能驗證（圖 7，只在 α1）。** 選 α1 是技術原因：有現成的 split-GAL4 與 LexA 品系，MBON-α1 的細胞體也容易貼片。(1) 離體鈣成像：100 ms 光刺激 PAM-α1，MBON-α1 樹突的 GCaMP6s 訊號緩慢上升，數秒後達峰值，約 20 s 內慢慢回落（n＝7）；加入 TTX＋MEC 後反應仍在，「整體幅度反而變大」。(2) 活體全細胞記錄：2 ms 光刺激就引起慢速去極化，足以讓 MBON 放電；TTX＋MEC 下反應仍在，同樣傾向變大、衰減更慢（n＝4）。作者以圖 7—圖補充 1 證明同樣的藥物條件下 KC→MBON 傳遞確實被擋住（n＝6）。(3) 加入 D1 拮抗劑 SCH 23390 後反應「強烈但不完全」縮小（n＝5）。作者的結論：DAN→MBON 是單突觸、興奮性、慢速的傳遞，主要經由多巴胺受體；但不排除 DCV 中的共同傳遞物參與，也不排除別處釋放的多巴胺擴散過來（雖然反應動力學看不出多相）。反應變大的原因，作者推測是 PAM-α1 的自發活動平常讓訊號路徑處於部分去敏感狀態，阻斷劑解除了它（引 Ichinose 2015）。

#### 3.7 DAN 活化對記憶表現的影響（圖 8）

| 實驗 | 品系 | 訓練 | 測試 | 結果（統計） |
|---|---|---|---|---|
| A | MB043C（PAM-α1） | 飢餓 48 h；氣味 A 配 30 次 1 s 紅光（60 s），氣味 B 不配光；1 次；正反兩組交換氣味 | 訓練後立即（示意圖與正文：1 分鐘後）；黑暗 vs 同時給活化光 | 給光組最後 30 s 的平均 PI 顯著較低（p < 0.05，N＝8，Mann–Whitney U）。※ 從圖判讀：黑暗組約 0.3、給光組約 0.17 |
| B | MB043C | 單一氣味（3-octanol 對空氣），訓練 3 次 | 同上 | 給光組較低（p < 0.05，N＝8） |
| C | MB630B（PPL1-α3） | 10 次、間隔 15 分 | 1 天後；黑暗 vs 給光 | 給光組較低（p < 0.05，N＝12）。※ 從圖判讀，最後 30 s 平均：黑暗組約 −0.18、給光組約 −0.07（60 s 終點則約 −0.25 對 −0.08） |
| D | MB630B、MB065B、MB504B、MB058B、對照（empty split） | 未訓練 | 兩個象限亮紅光 30 s、再換另兩個象限 30 s，看最後 5 s 的分布 | MB630B（只有 PPL1-α3）、MB065B 與 MB504B（含 PPL1-α3 與其他 PPL1）**偏好亮光的象限**（** p < 0.01、* p < 0.05，Kruskal–Wallis ＋ Dunn）；MB058B（只有 PPL1-α′2α2）不顯著；N＝13–20 |

**作者自己踩的煞車。** (1) 這些光遺傳實驗**分不出** DAN 在活體中是經由 MBON、KC 還是其他細胞起作用。(2) C 實驗之所以能解讀成「抑制記憶的表現」而非「為對照氣味寫下新記憶」，是因為 α3 學得慢：同樣的 60 s 配對加 30 次光不足以產生顯著的即時記憶（引 Aso & Rubin 2016）。(3) DAN 在沒有氣味時活化會促進遺忘（Berry 2012），但 α1 與 α3 的記憶對此有抵抗力（Aso & Rubin 2016），所以作者不把 A、C 的效果歸給遺忘。

#### 3.8 前饋 MBON：主要打在 MBON 上（表 5、圖 9）

MBON-β1>α（麩胺酸；來自獎賞記憶的 β1）與 MBON-γ1pedc>α/β（GABA；來自懲罰記憶的 γ1pedc）在 α 葉最主要的標的是各格 MBON 的樹突，每顆 MBON 約收到 100 個突觸，多為多聯突觸。對 KC 則很少：MBON-β1>α 對 KC 平均每顆 0.37 個突觸。**分布位置：** 在 α3 與 α2，MBON-β1>α 的突觸均勻散在 MBON 樹突上；在 α1，則集中在 MBON-α1 樹突靠近軸突的根部（圖 9C、9G），作者說這個位置可能對放電輸出影響較大。**兩型前饋 MBON 彼此也接，但不對稱：** 在 α2 與 α3，MBON-β1>α 接到 MBON-γ1pedc>α/β 的機率是反方向的近四倍（表 5 的 a 葉列：22 對 6）；α1 因 MBON-γ1pedc>α/β 未能指認而缺。作者論證：KC 稀疏活動使 KC 的實際輸入小於突觸數所示，而 MBON 對幾乎所有氣味都有反應（引 Hige 2015b），所以 α 葉的 MBON 可能有相當比例的輸入來自前饋 MBON。

### 四、討論

**主張一：每顆 KC 在每個區室都有突觸，支持平行的分格學習。** 證據強：這是對全部 949 顆 KC 的直接計數，在 α1 與 α3 沒有例外（除一顆發育異常的 KC）。但「有突觸」不等於「有功能」：作者自己引 Hige 2015b 的電生理，在 α2 只有約 30% 的 KC 測得到與 MBON-α2sc 的連結，並提出兩種解釋（多數突觸沉默，如小腦平行纖維—浦金氏細胞突觸約 98% 被認為沉默；或該實驗的膽鹼拮抗劑壓低了偵測）。本篇沒有資料能分辨兩者。

**主張二：KC→MBON 的連結是隨機、無結構的（卜瓦松）。** 證據中等。α1 與 α3 的 MBON 大致符合；但圖 4—圖補充 1B 的 208 個檢定中有 26 個 p < 0.05，集中在 α2 的 MBON、PPL1-α′2α2、多顆 PAM-α1 與 DPM 的內核心 KC。作者對偏離提出了解釋（α2 的 MBON 只覆蓋子區、DPM 不深入核心、少數細胞突觸特別多），但正文「α1 與 α3 的每顆 KC 都符合」的說法與該表 MBON-α1-B 的兩格 p 值（0.019、0.046）不完全一致（見第五節第 7 條）。

**主張三：多巴胺以體積傳遞作用，區室不需要實體邊界。** 解剖證據強（6%、800 nm、無膠質層），但體積傳遞本身是推論，沒有直接量多巴胺的擴散；2.5 µm 是模型假設，不是量測值。

**主張四：DAN→MBON 是有功能的單突觸興奮連結。** 在 α1 證據中等偏強：阻斷放電與膽鹼傳遞後反應仍在、D1 拮抗劑大幅縮小反應、且有 KC→MBON 被擋住的正對照。弱點是樣本小（n＝4–7）、只有一個區室、「單突觸」是由藥理排除推得而非配對記錄，且拮抗劑沒有完全消除反應。三格中 DAN→MBON 佔 KC 輸入的比例以 α1 最高（7.8–7.9%，α2 只有 1.7–2.6%），所以**在 α1 成立的強度不能直接外推到 α2**（※ 推論，依表 6）。

**主張五：DAN→MBON 可能讓「當下的獎懲狀態」與「舊記憶」比較。** 這是假說。作者引幼蟲的工作（Schleyer 2011、2015：只有預期的獎賞高於當下的獎賞，幼蟲才表現記憶），並說 KC→MBON 的削弱（驅動學習）與 DAN→MBON 的興奮（抵銷）是對立的；圖 8 的記憶表現下降與此相容，但作者自己說行為實驗分不出作用途徑。另一個假說是 DAN 把動物的內在狀態直接傳給 MBON，慢速的動力學讓 DAN 放電的小變化就能持續改變 MBON 的膜電位。

**主張六：KC→DAN 可能讓 DAN 的反應隨學習而變。** 這是假說，本篇沒有量 DAN 活動。作者推論：若 KC→MBON 的削弱也發生在 KC→DAN，同一氣味重複訓練時 DAN 的反應會下降，形成負回饋，可以解釋學習曲線趨於平台（引 Rescorla & Wagner 1972、Tully & Quinn 1985）。同期的 Cervantes-Sandoval et al. 2017 提供了 KC→DAN 有功能的證據（本庫未收錄）。

**主張七：區室間記憶持久度的差異無法從微迴路解釋。** 作者坦承三格的基本接線樣式非常相似，所以 α1（一次 1 分鐘配對、記 1 天）與 α3（需多次間隔配對、記 4 天）的差異另有來源；提出 MBON 的生化差異與 DAN 共同傳遞物（DCV 大小不同，PPL1-α3 最大）兩個可能。後者後來由 [[s-aso-2019-nitric-oxide-cotransmitter]] 在部分 DAN 上找到一氧化氮，但那是另一篇的結果，本篇沒有提到一氧化氮。

**主張八：前饋 MBON 改變的是輸出，不是感覺輸入。** 解剖證據清楚（主要打在 MBON、很少打在 KC），與 Perisse 2016「MBON-γ1pedc>α/β 調控 β′2mp 的輸出而非樹突反應」相容。「短期記憶（β1、γ1pedc）透過前饋連線暫時遮蓋 α 葉長期記憶的表現」是作者引述的既有假說（原文 are thought to），本篇的連結體提供了與它相容的解剖標的，功能部分本篇沒有實驗。

### 五、問題與限制

1. **（論文自陳）單一個體、單一性別、單一葉。** 全部連結數來自一隻 5 日齡雄蠅，沒有個體間變異的估計。功能實驗則全用雌蠅。
2. **（論文自陳）突觸只靠形態判讀；電突觸完全看不到。** KC 之間的間隙連接（Liu 2016）與 APL–DPM 的間隙連接（Wu 2011）都不在連結表裡。長條形的 KC 突觸前緻密區也可能偶爾與貼膜的 DCV 混淆。
3. **（論文自陳）MBON-γ1pedc>α/β 在 α1 的突觸全部缺漏**，所以兩型前饋 MBON 在 α1 的互連與它對 MBON-α1 的輸入都不知道。
4. **（論文自陳）DAN→MBON 的功能只在 α1 驗證；行為實驗分不出 DAN 經由哪一類細胞起作用。** 也不能排除共同傳遞物或擴散而來的多巴胺。
5. **（論文自陳）KC>KC 與玫瑰花結的功能完全未知。** 作者沒有直接證據顯示它們是有功能的突觸；「訊號放大」的說法是推測，且作者自己問到「這樣學習的專一性怎麼維持」而無答案。
6. **（本頁稽核）「DAN 與 KC 的活化輸入可能相當」只對 α3 大致成立，對 α1 的單顆 DAN 不成立。** 以表 2 與表 6 換算：若 6% 的 KC 活化，MBON-α3-A 的活化 KC 突觸約 0.06 × 12,770 ≈ 766 個；兩顆 PPL1-α3 對它共 456 個，平均每顆約 228 個，約為 KC 側的三成。MBON-α1-A 的活化 KC 突觸約 0.06 × 9,303 ≈ 558 個；16 顆 PAM-α1 對它共 727 個，平均每顆約 45 個，只有 KC 側的一成不到。※ 推論：論文沒有逐顆報告 DAN→MBON 的突觸數，「平均每顆」是本頁假設均分；而且「6% 的 KC 活化」與「單一 DAN 全部突觸活化」是兩個不同的假設。原文的句子是「if all the synapses from a single DAN are active」，在 α1 要達到「相當」，需要的是多顆 PAM-α1 同時活化。
7. **（本頁稽核）卜瓦松的陳述比補充表寬鬆。** 正文寫「這在 α1 與 α3 的每顆 KC 都成立」，但圖 4—圖補充 1B 中 MBON-α1-B 對內核心 KC 的 p＝0.019、對表層 KC 的 p＝0.046，PPL1-α3-B 對表層 KC 的 p＝0.041。另外圖說說顏色分三級（p > 0.05 綠、p < 0.003 洋紅、中間黃），**實際表格是連續漸層**：0.004、0.005 被塗成洋紅，0.028–0.046 幾格偏綠。全部 208 格（左表 30 列 × 4、右表 22 列 × 4）中 p < 0.05 的有 26 格（KC 為突觸前 24 格、為突觸後 2 格），在 α＝0.05 下單憑機率約預期 10 格，所以偏離不全是雜訊；論文沒有做多重比較校正（⚠️ 單篇自身不一致；格數為本頁逐格數出）。
8. **（本頁稽核）數字在正文與表之間有三處對不上。** (a) 「3825 out of 61486」的分母與表 2 加總 61,301 差 185；(b) α2 的 KC→DAN 正文寫 1,699，表 7 加總為 1,600；(c) 兩顆 PPL1-α′2α2 的「52.3% 與 49.6%」無法由表 4 的 455、484 顆 KC 以同一個分母得出。三處都不改變結論方向，但引用具體數字時應以表為準並註明。另有一處名稱筆誤：正文「PPL1-05-A」應為 PPL1-α′2α2-A（由 151 個突觸對到表 4）；圖 1C 把 PPL1-α′2α2 寫成「PPL1-α2′α2」。
9. **（本頁稽核）圖 7B 的「幅度反而變大」是在未標準化的原始螢光上判斷的。** 方法寫明作圖「without normalization」，而加入 TTX＋MEC 後的基線約從 90 降到約 35（※ 從圖判讀），峰值則約 150 對約 180。基線下降本身會讓同樣的鈣變化看起來更大；電生理（圖 7D，以膜電位表示、不受基線螢光影響）同樣看到變大的傾向，所以結論大致可信，但鈣成像單獨不足以支持「變大」。
10. **（本頁稽核）2.5 µm 時「鄰格只有 1%」只對部分 MBON 成立。** 圖 4—圖補充 2 的紅線（鄰格 DAN）在 2.5 µm 處，※ 從圖判讀：MBON-α3 約 1–2%、MBON-α1 約 4%、MBON-α2sc 與 α2sp 約 3%、**MBON-α2p3p 約 9%**。正文的「1%」沒有說明是哪一顆 MBON 或怎麼平均。同格那一側也一樣：α2 三型 MBON 的藍線在 2.5 µm 約 0.96–0.98，不到正文的 99%（※ 從圖判讀）。該圖橫軸單位印成「µM」（濃度），應為 µm。
11. **（本頁稽核）PPL1-α3 活化引起「趨近」，與 MBON-α3 活化本身的效果對不上，論文沒有處理。** 圖 8D 顯示只活化 PPL1-α3（MB630B）的未訓練果蠅偏好亮光象限，作者在討論中說這與「淨興奮性的 DAN→MBON 連結」相容。但本庫的 [[s-aso-2014-mbon-valence]] 用 MB082C、MB093C 直接活化 MBON-α3，兩條品系都沒有顯著的趨避效果（見 [[e-mbon-alpha3]]）。※ 推論：若 PPL1-α3 引起的趨近是經由興奮 MBON-α3，直接活化 MBON-α3 理應也有趨近；兩者不一致，表示趨近可能走別的路徑（例如 PPL1-α3 的其他標的），或兩篇的活化強度不可比。這不是跨來源矛盾（兩篇量的是不同細胞），但削弱了「圖 8D 支持 DAN→MBON 興奮」這個說法。

### 六、未來

**論文自陳的方向。** 用這份資料做以前做不到的模型；以生理與行為檢驗新發現的 KC→DAN、DAN→MBON、KC>KC 與玫瑰花結；回答「玫瑰花結裡一顆 KC 能不能活化鄰居」「同一個玫瑰花結的 KC 反應性質多相似」；查明 α1 與 α3 記憶持久度不同的來源（MBON 的生化或 DAN 的共同傳遞物）。作者並主張，稀疏追蹤或許也會找到這些新連結，但「所有細胞型都已找到」與「某些連結不存在」這類需要否定句的結論，只有密集重建才能下。

**本庫關注的後續。** [[s-li-2020-mb-connectome]] 把同樣的分析擴到全部 15 個區室（不含柄遠端核心 pedc；本篇引言寫「16 個區室」，※ 推論：應是 15 ＋ pedc，論文沒有列出是哪 16 個），並在本庫的頁面上記下：DAN→MBON 的功能資料到 2020 年仍只有本篇這一例（PAM11→MBON07，即 PAM-α1→MBON-α1）。KC→DAN 的功能意義由 [[t-mbon-dan-feedback]] 底下的 [[s-dylla-2017-trace-conditioning-dan-plasticity]] 等篇處理 DAN 反應的可塑性；DAN 的共同傳遞物由 [[s-aso-2019-nitric-oxide-cotransmitter]] 接手；「多巴胺直接作用於突觸後」由 [[s-pribbenow-2022-postsynaptic-plasticity]] 從另一個角度（MBON 側的膽鹼受體可塑性）接續。「解剖上 100%、電生理上約 30%」的落差，取決於 Hige 2015b（`papers/` 中待收錄的 *Plasticity-driven individualization of olfactory coding in mushroom body output neurons*）——收錄後可直接對照，已記為 [[syn-contradictions]] 3.30。MBON-α2p3p 樹突是否伸進 α3，可用 [[e-hemibrain]] 在另一個個體上查（[[syn-contradictions]] 1.17）。

**尚未被回答的。** 突觸數與突觸強度的關係（尤其 DAN→MBON 只佔 2–8% 卻能讓 MBON 放電）；其他個體、其他性別的變異範圍；α2 的 DAN→MBON（只佔 1.7–2.6%）有沒有功能；KC 之間的化學突觸與玫瑰花結是否真的傳遞訊號。

---

## 圖

> 本篇主圖 10 張全部收錄，另收 3 份圖補充。主圖是把論文 PDF 整頁以 300 dpi 渲染後，依圖說位置裁切並自動去白邊；圖補充 3 份不在本機 PDF 內，圖檔取自 PMC（`pmc.ncbi.nlm.nih.gov/articles/instance/5550281/bin/`），圖說取自 Europe PMC 的 XML 全文。裁完逐張檢查過四角與分格字母。

![Figure 1：α 葉的位置與迴路示意](../../assets/takemura2017-fig1.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 1。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 1）：** Diagram of the α lobe of the mushroom body. (A) An image of the adult brain showing the antennal lobes (AL), the mushroom bodies (MB) and an example of one of the ~50 types of projection neurons (PN) that carries olfactory information from the AL to the MB calyx and the lateral horn (LH). See Aso et al. (2014a) for more detail. The approximate position of the ~40 × 50 x 120 µm volume imaged by FIBSEM is indicated by the red dashed lines. (B) Magnified view of the α/β lobes showing the imaged volume. The α/β neurons bifurcate in the α1 compartment and project to the α and β lobes. The white box indicates the portion of the α3 compartment shown in Video 2. (C) Simplified diagram of the circuit organization in the α lobe. The projection patterns of the axons of dopaminergic neurons (DANs) and the dendrites of the MB output neurons (MBONs) onto the parallel axonal fibers of Kenyon cells define three compartmental units in the α lobe. The DANs (green) and MBONs with dendrites in the α1, α2 and α3 compartments (purple), known from previous light microscopic studies (see Aso et al., 2014a for more detail), are indicated. Arrows indicate the main presynaptic sites of each of the extrinsic neuron types. The names of neurons (shown in the rectangles with rounded corners) are color-coded to reflect their main neurotransmitter: black, dopamine; orange, acetylcholine; green, glutamate; blue, GABA. In addition to MBONs with dendrites in the α lobe, all three compartments receive projections from the GABAergic MBON-γ1pedc>α/β (dark blue) and the glutamatergic MBON-β1>α feedforward neurons (magenta), whose dendrites lie in other MB lobes.

**圖說中譯：** 蕈狀體 α 葉示意圖。(A) 成蟲腦的影像，顯示嗅葉（AL）、蕈狀體（MB），以及約 50 型投射神經元（PN）之一的例子；PN 把嗅覺資訊從嗅葉送到蕈狀體的萼與側角（LH）。詳見 Aso et al. (2014a)。紅色虛線標出 FIBSEM 拍攝的約 40 × 50 × 120 µm 體積的大致位置。(B) α/β 葉放大，顯示拍攝的體積。α/β 神經元在 α1 區室分岔，投射到 α 與 β 葉。白框為 Video 2 所示的 α3 區室局部。(C) α 葉迴路組織的簡化示意。DAN 的軸突與 MBON 的樹突投射到 KC 平行的軸突纖維上，界定出 α 葉的三個區室單位。圖中標出先前光學研究已知的 DAN（綠）與樹突在 α1、α2、α3 的 MBON（紫）（詳見 Aso et al., 2014a）。箭頭表示各外源神經元型的主要突觸前位置。神經元名稱（圓角方框）依主要傳遞物著色：黑＝多巴胺、橘＝乙醯膽鹼、綠＝麩胺酸、藍＝GABA。除了樹突在 α 葉的 MBON，三個區室都接收 GABA 性的 MBON-γ1pedc>α/β（深藍）與麩胺酸性的 MBON-β1>α（洋紅）這兩型樹突在其他葉的前饋神經元的投射。

**解讀：**
- **C 圖是「光學時代的預期」，不是本篇的結果。** 圖說明寫它畫的是先前光學研究已知的細胞；本篇新找到的 MBON-α2sp、以及 KC→DAN、DAN→MBON 兩類新連結都不在這張圖上。要看本篇的結果，對照圖 10。兩張圖並看，差別就是本篇的貢獻。
- **圖上有一處名稱筆誤**：DAN 寫成「PPL1-α2′α2」，正文與表格一律是 PPL1-α′2α2（α′2 與 α2 兩區室）。
- **C 圖已經暗示了 MBON-α2p3p 的爭議。** 它的樹突線從 α2 往上伸到 α3 的位置（名字裡的「p3」），這是光學資料的樣貌；本篇的電顯重建卻說它的樹突只在 α2（見 3.1 與 [[syn-contradictions]] 1.17）。
- **注意數字的單位不同。** 方框裡的括號數字，MBON 是每半腦、DAN 是每腦（正文說明）。「PAM-α1 (16)」不能讀成每側 16 顆。

![Figure 2：α 葉內各型細胞的電顯重建與光學影像對照](../../assets/takemura2017-fig2.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 2。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 2）：** Reconstructions of cells present in the α lobe. In panels (A-M) and (O), the upper image shows EM reconstructions generated as part of this study and the lower image shows the same cell type, segmented from previously acquired light microscopic images (Aso et al., 2014a). The EM reconstructions are limited to that portion of the neurons found in the α lobe, while the light images show the portion of each neuron found in the entire MB. (A) A total of 949 α/β Kenyon cells (KCs) were traced: 871 surface and core KCs (khaki); 78 posterior KCs (yellow). (B) The glutamatergic feedforward neuron, MBON-β1>α, arborizes in all three compartments of the α lobe. (C) The arborizations of the ipsi- and contralateral MBON-γ1pedc>α/β, GABAergic feedforward neurons, are shown separately in the upper panel. (D) The GABAergic APL neuron arborizes throughout the MB lobes and calyx. (E) The DPM neuron arborizes throughout the MB lobes. (F) The SIFamide neuron arborizes very widely, extending throughout the brain; only the α lobe arborizations are shown. Panels (G-M) and (O) show compartment-specific MB output neurons (MBONs) and dopaminergic neurons (DANs). The α3 compartment has the axonal terminals of two DANs, PPL1-α3 (G), and the dendrites of two MBONs, MBON-α3 (H). The α2 compartment has two DANs, PPL1-α'2α2 (I), and four MBONs: a single MBON-α2sc (J); two MBON-α2p3p (K); and one newly found MBON, MBON-α2sp (L). The α1 compartment has 16 DANs, PAM-α1 (M in aggregate and N as individual cells), and two MBONs, MBON-α1 (O).

**圖說中譯：** α 葉中的細胞重建。(A–M) 與 (O) 中，上圖為本研究的電顯重建，下圖為同一細胞型在先前光學影像中分割出的樣子（Aso et al., 2014a）。電顯重建只限於神經元在 α 葉中的部分，光學影像則顯示各神經元在整個蕈狀體中的部分。(A) 共追蹤 949 顆 α/β KC：871 顆表層與核心 KC（卡其色）、78 顆後層 KC（黃）。(B) 麩胺酸性前饋神經元 MBON-β1>α 在 α 葉三個區室都有分枝。(C) 同側與對側的 MBON-γ1pedc>α/β（GABA 性前饋神經元）在上圖分開顯示。(D) GABA 性的 APL 遍布蕈狀體各葉與萼。(E) DPM 遍布蕈狀體各葉。(F) SIFamide 神經元分枝極廣、遍布全腦，圖中只顯示 α 葉內的分枝。(G–M) 與 (O) 為各區室專屬的 MBON 與 DAN。α3 有兩顆 DAN PPL1-α3 的軸突末梢 (G) 與兩顆 MBON-α3 的樹突 (H)。α2 有兩顆 DAN PPL1-α′2α2 (I)，以及四顆 MBON：一顆 MBON-α2sc (J)、兩顆 MBON-α2p3p (K)、一顆新發現的 MBON-α2sp (L)。α1 有 16 顆 DAN PAM-α1（M 為合併、N 為個別細胞）與兩顆 MBON-α1 (O)。

**解讀：**
- **L 格的下半是空白，這正是「新發現」的證據形式。** 其餘每一格下方都有光學影像可對照，只有 MBON-α2sp 沒有——它是唯一一型在光學資料中找不到對應的細胞。這也表示它目前沒有任何可用來操作它的遺傳品系（※ 推論：論文沒有提品系）。
- **E 格的三種顏色就是 DPM 的「模組化」**：棕、綠、藍分別是軸突在葉外就分開的三支。這個發現只有電顯看得到，下方的光學影像是一整團。
- **N 格值得停一下：16 顆 PAM-α1 的分枝形狀各不相同、範圍都比整格小。** 這與 G、I 兩格「每顆 PPL1 鋪滿整格」對照，是第 3.4 節「α1 可能被分區調控」的形態基礎。
- **D 格 APL 的電顯重建只顯示 α 葉裡的部分**，看起來像一束彼此平行的細枝；作者在 Video 11 中說明這些分支在 α 葉內互不相連（本庫未取得影片）。

![Figure 3：α3 深度的一張電顯橫切面](../../assets/takemura2017-fig3.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 3。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 3）：** Profiles of reconstructed neurons in an EM cross-section at the depth of α3. (A) All the reconstructed neurons that have neurites at this depth are color-labeled using the same color scheme as in Figure 2. (B-E) Subsets of cell types are shown separately: (B) dendrites of the two MBON-α3 cells; (C) axonal projections of the two PPL1-α3 DANs; (D) axonal feedforward projects of MBON-β1>α and MBON-γ1pedc>α/β, of which only a few small profiles can be seen in a single section; and (E) APL, DPM and SIFamide neurons. Scale bars: 5 µm.

**圖說中譯：** α3 深度的一張電顯橫切面上，已重建神經元的剖面。(A) 在此深度有神經突的所有已重建神經元，用與圖 2 相同的配色標示。(B–E) 分別顯示部分細胞型：(B) 兩顆 MBON-α3 的樹突；(C) 兩顆 PPL1-α3 DAN 的軸突投射；(D) MBON-β1>α 與 MBON-γ1pedc>α/β 的前饋軸突投射，單一切面上只看得到少數小剖面；(E) APL、DPM 與 SIFamide 神經元。比例尺：5 µm。

**解讀：**
- **這張圖要看的是「密集重建」四個字長什麼樣子。** A 圖整個截面幾乎每一塊都有顏色，沒有上色的灰色只在葉外。作者之所以敢說「沒有其他細胞型」，依據就是這種覆蓋度（以及 93% 的突觸後位點可追回已知細胞）。
- **後層 KC（黃）集中在截面的一側成新月形**，與表層、核心的 KC（卡其）分得很開。這是 α2 的 MBON-α2p3p 能「只讀後層」的空間基礎。
- **D 圖幾乎是空的，不代表前饋 MBON 不重要。** 圖說自己說單一切面只看得到少數剖面；它們在 MBON 樹突上的突觸數（每顆約 100 個）要看表 5。

![Figure 4：α 葉中的突觸樣式](../../assets/takemura2017-fig4.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 4。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 4）：** Examples of synaptic motifs in the α lobe. (A) Five KCs are shown, converging once in the α lobe to form a rosette synapse (arrow). (B,C) EM cross-section of the rosette synapse formed by these five KCs. Each KC is colored in (B) with the same color as the corresponding reconstructed cell in (A). (C) The same EM image as (B) with a dendrite of an MBON (asterisk). Presynaptic specializations of the KCs are indicated by red arrowheads at which KCs contact with both the MBON and neighboring KC. (D) A PAM-α1 dopaminergic neuron synapses onto MBON-α1 and KCs in the α1 compartment; the red arrowhead marks the presynaptic specialization in PAM-α1. (E) Two KCs synapse onto a PPL1-α3 dopaminergic neuron. An adjacent MBON (asterisk) also appears to receive input from one of these KCs. (F) The MBON-β1>α feedforward neuron makes an axon-axonal synapse onto the MBON-γ1pedc>α/β feedforward neuron, as well as a synapse onto MBON-α3 dendrites, in the α3 compartment; the presynaptic specialization in MBON-β1>α is marked by a red arrowhead. (G) The MBON-γ1pedc>α/β feedforward neuron synapses onto MBON-α3 dendrites; the presynaptic specialization in MBON-γ1pedc>α/β is marked by a red arrowhead. Scale bar: 500 nm, applies to panels (B)-(G).

**圖說中譯：** α 葉中的突觸樣式範例。(A) 五顆 KC 在 α 葉中匯聚一次，形成一個玫瑰花結突觸（箭頭）。(B, C) 這五顆 KC 形成的玫瑰花結的電顯切面；(B) 中每顆 KC 的顏色與 (A) 中對應的重建細胞相同。(C) 與 (B) 同一張電顯影像，標出一根 MBON 樹突（星號）；紅色箭頭標出 KC 的突觸前特化，KC 在這些位置同時接觸 MBON 與相鄰的 KC。(D) 一顆 PAM-α1 多巴胺神經元在 α1 區室接到 MBON-α1 與 KC；紅色箭頭標出 PAM-α1 的突觸前特化。(E) 兩顆 KC 接到一顆 PPL1-α3 多巴胺神經元；相鄰的一顆 MBON（星號）似乎也從其中一顆 KC 接收輸入。(F) 在 α3 區室，前饋神經元 MBON-β1>α 對前饋神經元 MBON-γ1pedc>α/β 形成軸突—軸突突觸，同時也接到 MBON-α3 的樹突；紅色箭頭標出 MBON-β1>α 的突觸前特化。(G) 前饋神經元 MBON-γ1pedc>α/β 接到 MBON-α3 的樹突；紅色箭頭標出其突觸前特化。比例尺：500 nm，適用於 (B)–(G)。

**解讀：**
- **A 圖最值得看的是「只匯聚一次」。** 五顆 KC 的軸突在約 100 µm 長的一段裡互相纏繞，卻只在箭頭處一起形成一個玫瑰花結。這與正文「兩顆 KC 在一個玫瑰花結相遇，並不提高它們在別處再相遇的機率」一致：玫瑰花結的組成看起來是隨機的。
- **D 與 E 是兩類新連結的「單一樣本照片」。** 判定依據只有突觸前緻密區（紅箭頭）的位置與鄰接關係；作者自己承認 8 nm 資料中突觸後緻密區難認。所以這些照片能說明「長什麼樣子」，不能證明「每一個都是功能突觸」。
- **E 圖有一句保留：「似乎也」。** 圖說對 MBON 是否接收該 KC 的輸入用了 appears to，這是判讀不確定的直接例子。
- **F 圖一張照片同時示範了兩件事**：前饋 MBON 之間的軸突—軸突突觸，以及多聯突觸（一個突觸前位點同時對應兩個不同細胞）。

![Figure 4—figure supplement 1：KC 輸出連結的卜瓦松分布](../../assets/takemura2017-fig4s1.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 4—figure supplement 1。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 4—figure supplement 1）：** Poisson distribution of KC output connectivity. (A) The number of synapses made by individual KCs onto each of the two pairs of output neurons from the α3 and α1 compartments (KC-α/βs > MBON-α3 and KC-α/βp > MBON-α1). Points represent experimentally observed synapse numbers, bars represent SD of Poisson fits to the experimental distributions. Both MBONs within each compartment show similar distributions, all of which show Poisson statistics. (B) Poisson statistics of KC connectivity. Each entry is a p-value expressing the likelihood that the observed distribution of synapse numbers is compatible with a Poisson distribution of the same mean. Connections where KCs were pre-synaptic (left) and post-synaptic (right) were evaluated independently. Green entries are statistically indistinguishable from Poisson (p>0.05), magenta entries are more than three sigma different (p<0.003), and yellow entries are intermediate. Most distributions were not significantly different from Poisson. (C) Distributions of synapse numbers for connection types whose distribution showed the strongest deviation from Poisson in (B). Our reconstructions showed that the KC-α/βc(i) > DPM connections deviate from Poisson likely because DPM processes do not strongly innervate the very core of the α-lobe. The other examples deviate because a few cells are connected with high numbers of synapses, which a Poisson distribution predicts is very unlikely.

**圖說中譯：** KC 輸出連結的卜瓦松分布。(A) 個別 KC 對 α3 與 α1 兩對輸出神經元中每一顆形成的突觸數（α/βs KC > MBON-α3、α/βp KC > MBON-α1）。點為實測突觸數，柱為卜瓦松擬合的標準差。同一區室的兩顆 MBON 分布相似，全部呈卜瓦松統計。(B) KC 連結的卜瓦松統計。每格是一個 p 值，表示觀察到的突觸數分布與同平均的卜瓦松分布相容的可能性。KC 為突觸前（左）與突觸後（右）的連結分開評估。綠格與卜瓦松在統計上無法區分（p > 0.05），洋紅格差異超過三個標準差（p < 0.003），黃格介於其間。多數分布與卜瓦松沒有顯著差異。(C) (B) 中偏離卜瓦松最明顯的連結類型的突觸數分布。重建顯示，內核心 KC > DPM 偏離卜瓦松，可能是因為 DPM 的分枝不太深入 α 葉的最核心；其他例子偏離是因為少數細胞連結的突觸數特別多，而卜瓦松分布預測這極不可能。

**解讀：**
- **B 表的顏色不是圖說說的三級，而是連續漸層。** 0.004 與 0.005（PAM-α1-B、-D、-E、-J）被塗成洋紅，超出圖說「p < 0.003」的門檻；0.028–0.046 幾格（PAM-α1-G、-M、MBON-α1-B 等）偏綠而非黃。讀這張表要看數字，不要看顏色。
- **把表逐格數過：左表 120 格中 24 格 p < 0.05，右表 88 格中 2 格。** 在 208 個檢定、α＝0.05 的情況下，單憑機率約預期 10 格；KC 為突觸前的一側明顯多於預期，偏離集中在 α2 的 MBON（只覆蓋子區，可預期）、PPL1-α′2α2、多顆 PAM-α1 對內核心或表層 KC，以及 DPM 對內核心 KC。**這支持「大部分是隨機」，但不支持「全部是隨機」。**
- **α1 不是完全乾淨。** MBON-α1-B 對內核心 KC 的 p＝0.019、對表層 0.046，與正文「α1 與 α3 的每顆 KC 都符合」不完全一致（第五節第 7 條）。
- **A 圖的標題與圖說的配對順序相反但內容一致**：左欄是 α/βp → MBON-α1（峰值約 14 個突觸），右欄是 α/βs → MBON-α3（峰值約 15–16 個），與表 3 的平均 13.64／14.21 與 15.88／16.32 相符。

![Figure 4—figure supplement 2：多巴胺擴散範圍與突觸專一性](../../assets/takemura2017-fig4s2.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 4—figure supplement 2。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 4—figure supplement 2）：** Synapse specificity with volume transmission of dopamine. Plots show the fraction of KC>MBON synapses with a dopaminergic output synapse within the indicated range. Blue lines show cumulative fraction with dopaminergic synapse from the same compartment, red line represents cumulative fraction with a DAN output in an adjacent compartment. These plots indicate that there is a wide tolerance for volume transmission in every compartment; essentially all KC>MBON synapses are within a two micron diffusion range of a DAN synapse from the same compartment, yet much larger diffusion distances would be necessary for DAN outputs in other compartments to reach them.

**圖說中譯：** 多巴胺體積傳遞下的突觸專一性。各圖顯示在指定距離內有多巴胺輸出突觸的 KC>MBON 突觸比例。藍線為同區室 DAN 突觸的累積比例，紅線為相鄰區室 DAN 輸出的累積比例。這些圖顯示每個區室對體積傳遞的容忍範圍都很寬：幾乎所有 KC>MBON 突觸都在同區室某個 DAN 突觸的 2 µm 擴散範圍內，而相鄰區室的 DAN 輸出需要大得多的擴散距離才碰得到它們。

**解讀：**
- **算一下「窗口」有多寬。** ※ 從圖判讀：MBON-α3 的藍線在約 2 µm、MBON-α1 在約 2–2.5 µm 達到 1；α2 的三型 MBON 在 2.5 µm 約 0.96–0.98（α2p3p 最高），α2p3p 約 3 µm、α2sc 與 α2sp 約 3.5–4 µm 才接近 1；紅線在 2 µm 時多在 0.02–0.07 之間；所以只要多巴胺的有效作用範圍落在約 2 到 3 µm，就同時滿足「同格全覆蓋、鄰格幾乎不碰」。這是這張圖最有用的地方：它把一個需要量測的生理參數，轉成一個可以拿去檢驗的範圍。
- **但「鄰格只有 1%」依 MBON 而不同。** 2.5 µm 處紅線，MBON-α2p3p 約 9%，明顯高於 MBON-α3 的約 1–2%（※ 從圖判讀）。原因是 α2p3p 的樹突在後層，靠近 α3 或 α1 的 DAN 末梢（※ 推論）。正文的「1%」未說明是哪一顆 MBON。
- **橫軸單位印錯成「µM」**（濃度），應為 µm（距離）。
- **這是幾何計算，不是擴散實驗。** 2.5 µm 是假設值；圖只說「若擴散範圍是 x，覆蓋率會是多少」，沒有量到多巴胺實際擴散多遠。

![Figure 5：高解析資料中的突觸與一顆 KC 的突觸分布](../../assets/takemura2017-fig5.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 5。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 5）：** Images from the higher resolution dataset and examples of the distribution of synapses on a KC. (A) A triangular motif of KC<>KC>MBON synapses. Presynaptic densities in two adjacent KCs (arrowheads) contact to an MBON (asterisk); the KCs also appear to make reciprocal contacts. (B) A rosette synapse formed by a postsynaptic MBON (asterisk) surrounded by five KCs. (C) The α3 and α2 portion of a core KC that has a total of 63 presynaptic sites in the α lobe (red puncta) is shown. This KC makes 49 synapses onto MBONs; the remaining 14 synapses are onto other cell types such as APL and DPM. (D) Sites where the same KC as in (C) is postsynaptic (black puncta) are also shown: Of the 114 inputs this KC receives in the α lobe, 94 come from 65 other core KCs; 13 from 11 different surface KCs; four from DANs (three times in α3 and once in α1); and three from APL. Note that because multiple synapses can occur in close proximity, the number of distinct puncta visible is smaller than the number of synapses and that red and black puncta are often co-localized, indicating the KC is pre- and postsynaptic at the same site on its axon. (E) We found three kinds of synaptic vesicles in neurons in the α lobe: rounded clear vesicles (white arrowheads), small-rounded dense-core vesicles (yellow arrowheads), and larger dense-core vesicles (double-arrowheads). Scale bars: 500 nm in (A, B, E).

**圖說中譯：** 高解析資料的影像，以及一顆 KC 上突觸分布的例子。(A) KC<>KC>MBON 三角形樣式：兩顆相鄰 KC 的突觸前緻密區（箭頭）接到一顆 MBON（星號）；兩顆 KC 似乎也互相接觸。(B) 一個玫瑰花結突觸：突觸後的 MBON（星號）被五顆 KC 圍繞。(C) 一顆核心 KC 在 α3 與 α2 的部分；它在 α 葉共有 63 個突觸前位點（紅點）。這顆 KC 對 MBON 形成 49 個突觸，其餘 14 個接到 APL、DPM 等其他細胞型。(D) 同一顆 KC 作為突觸後的位置（黑點）：它在 α 葉收到的 114 個輸入中，94 個來自 65 顆其他核心 KC、13 個來自 11 顆不同的表層 KC、4 個來自 DAN（α3 三次、α1 一次）、3 個來自 APL。由於多個突觸可能緊鄰，可見的點數少於突觸數；紅點與黑點常重疊，表示這顆 KC 在軸突的同一位置既是突觸前也是突觸後。(E) α 葉神經元中有三種突觸小泡：圓形清亮小泡（白箭頭）、小而圓的緻密核心小泡（黃箭頭）與較大的緻密核心小泡（雙箭頭）。比例尺：(A, B, E) 500 nm。

**解讀：**
- **D 圖的數字最值得算：這顆 KC 的 114 個輸入中，107 個（94%）來自其他 KC，只有 4 個來自 DAN。** 驗算：94 ＋ 13 ＋ 4 ＋ 3 ＝ 114。若它具代表性，KC 軸突在葉內收到的化學輸入幾乎全是其他 KC；DAN 對單一 KC 的直接突觸只有個位數。這與第 3.4 節「必須靠擴散」的推論方向一致，但這只是一顆 KC 的例子（※ 推論）。
- **輸出也一樣算一下：63 個突觸前位點中 49 個（78%）接 MBON**，其餘 14 個接 APL、DPM 等。圖說沒有提到 KC→KC 輸出，與 D 圖「94 個輸入來自其他核心 KC」並看，※ 推論：這 14 個「其他細胞型」裡應該也包含 KC（否則這顆 KC 的 KC 輸入就全部來自別的 KC 的單向輸出），但圖說沒有逐項列出，無法確認。
- **這是另一隻果蠅、4 nm 解析度的資料**（A、B、E），用途是讓突觸形態更清楚；連結數的統計全部來自 8 nm 的主資料。

![Figure 6：各類神經元在三個區室的輸入與輸出側寫](../../assets/takemura2017-fig6.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 6。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 6）：** Connectivity profiles of the different neuron classes in the lobes. (A) Input profiles of different cell types within each α lobe compartment. All cells within a cell type are combined, so for example DAN inputs in the α1 compartment represent the inputs to all 16 PAM-α1 neurons, while in α2 it is the two PPL1-α'2α2 neurons and in α3 it is the two PPL1-α3 cells. Bar heights indicate the total number of input synapses from the different sources, with KC-c(i) indicating α/β KCs from the inner core, and KC-c(o) the outer core. The feedforward MBONs were omitted from these profiles; see Table 5 for the distribution of their synaptic outputs. The input profiles of the DANs and particularly the MBONs are quite distinct in each compartment. By comparison, APL and DPM input profiles are very similar across compartments, suggesting they uniformly pool input from multiple compartments. (B) Output profiles. Note the overall similarity of output connectivity of APL and DPM across all three compartments – aside from the numerous DPM>MBON connections observed in α1. Again, this contrasts with the output profiles of the DANs, which are quite different in each compartment. Note that we did not find any output sites of MBONs, except for ones providing feedforward input from other compartments, indicating that MBONs are strictly dendritic inside the lobe (C) Primary connectivity motifs observed. Thick arrows indicate connections composed of >200 synapses, thin arrows > 50 synapses in at least two compartments, and connections with fewer than 50 synapses are not represented in this schematic (but see Figure 6—source data 1). Red arrows indicate synaptic connections newly identified in this study; similar connections were also seen in parallel connectomics studies of the larval MB (Eichler et al., 2017).

**圖說中譯：** 各類神經元在葉內的連結側寫。(A) α 葉各區室中不同細胞型的輸入側寫。同型細胞合併計算，例如 α1 的 DAN 輸入是全部 16 顆 PAM-α1 的輸入，α2 是兩顆 PPL1-α′2α2，α3 是兩顆 PPL1-α3。柱高為來自各來源的輸入突觸總數；KC-c(i) 為內核心 α/β KC，KC-c(o) 為外核心。前饋 MBON 不列入這些側寫，其突觸輸出分布見表 5。DAN，尤其是 MBON 的輸入側寫，每個區室都很不同；相較之下，APL 與 DPM 的輸入側寫在各區室非常相似，表示它們均勻地匯集多個區室的輸入。(B) 輸出側寫。APL 與 DPM 的輸出在三個區室整體相似——除了 α1 中大量的 DPM>MBON 連結。這同樣與 DAN 的輸出側寫每區室迥異形成對比。注意除了來自其他區室的前饋輸入外，我們沒有找到任何 MBON 的輸出位點，表示 MBON 在葉內嚴格只有樹突。(C) 觀察到的主要連結樣式。粗箭頭表示 >200 個突觸的連結，細箭頭表示至少兩個區室中 >50 個突觸的連結，少於 50 個突觸的連結不畫（但見 Figure 6—source data 1）。紅箭頭為本研究新辨識的突觸連結；平行進行的幼蟲蕈狀體連結體研究（Eichler et al., 2017）也看到類似的連結。

**解讀：**
- **MBON 那一欄每格的縱軸刻度都不同，不能比柱高**（例如 MBON-α3 的上限是 20,000、MBON-α2p3p 是 1,500）；APL、DPM、DAN 三欄在三個區室之間用同一刻度，可以直接比。要比較絕對數量請用表 2–7。
- **A 圖 α2 的 DAN 輸入柱可以驗算表 7**：※ 從圖判讀，四根 KC 柱約 550＋300＋550＋190 ≈ 1,590，與表 7 加總 1,600 相符、與正文的 1,699 不符——支持「正文 1,699 是筆誤」這個讀法（第五節第 8 條）。
- **B 圖 DAN 輸出最右一根（MBON）在 α1 幾乎和 KC 一樣高**（約 1,450 對表層 KC 約 1,000），在 α2 則只有約 380。這把表 6 的「α1 的 DAN→MBON 比例最高」畫成了圖：在 α1，DAN 給 MBON 的突觸甚至多於給任何一個 KC 亞型的突觸（※ 從圖判讀）。
- **C 圖的紅箭頭是本篇的兩項新發現**（KC→DAN、DAN→MBON）。注意圖說的門檻：粗箭頭 >200、細箭頭「至少兩個區室」>50。也就是 APL→MBON（只在 α1）這類單區室的連結不在圖上。

![Figure 7：α1 區室中 DAN 與 MBON 之間的功能連結](../../assets/takemura2017-fig7.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 7。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 7）：** Functional connectivity between DAN and MBON in the α1 compartment. (A) Experimental schematic. Chrimson-expressing PAM-α1 DANs were photostimulated and MBON-α1 responses measured either with the calcium sensor GCaMP6s or with whole cell recordings targeted via GCaMP fluorescence. (B) Calcium response of MBON to DAN photostimulation. Dark blue trace shows fluorescence values taken from the dendritic region of the MBON, with photostimulation (100 msec) demarcated by the red bar (mean ± SEM of recordings from n = 7 different flies). Light blue trace shows the response persisted in the presence of blockers of spiking and nicotinic transmission (1 µM tetrodotoxin (TTX), 250 µM mecamylamine (MEC)). Overall response magnitude actually grew larger. (C) Whole cell recordings showing MBON responses to DAN photostimulation. Dark blue trace shows a representative single trial in control conditions, where DAN photostimulation (two msec) elicits a strong depolarization, driving the cell across spike threshold. Light blue trace shows a single trial of the response from the same cell following addition of the blockers as in B, again indicating that the evoked response does not require spikes or nicotinic transmission. As with imaging, the depolarization was larger in the presence of the blockers. Insert in upper right shows the initial portion of the trace at an expanded time scale. (D) Average MBON responses to DAN photostimulation before and after blocker addition (mean ± SEM of n = 4 whole cell recordings). The responses prior to blocker addition were low-pass filtered to eliminate spikes before averaging. (E) MBON responses to DAN photostimulation in the presence of TTX and MEC (light blue; mean ± SEM from n = 5 recordings) were strongly diminished by the application of the dopamine receptor antagonist SCH 23390 (100 µM; magenta). (F) MBON response amplitudes during wash-in of SCH 23390. Peak amplitudes were normalized to the mean of the first three trials in each cell. Error bars: SEM.

**圖說中譯：** α1 區室中 DAN 與 MBON 的功能連結。(A) 實驗示意。以光刺激表現 Chrimson 的 PAM-α1 DAN，用鈣感測器 GCaMP6s，或以 GCaMP 螢光定位做全細胞記錄，量 MBON-α1 的反應。(B) MBON 對 DAN 光刺激的鈣反應。深藍線為 MBON 樹突區的螢光值，紅條標出光刺激（100 ms）（n＝7 隻果蠅的平均 ± SEM）。淺藍線顯示在阻斷放電與尼古丁型傳遞的藥物（1 µM 河豚毒素 TTX、250 µM mecamylamine MEC）存在下，反應仍然存在；整體反應幅度反而變大。(C) 全細胞記錄的 MBON 對 DAN 光刺激的反應。深藍線為對照條件下一次代表性記錄，DAN 光刺激（2 ms）引起強去極化，使細胞越過放電閾值。淺藍線為同一細胞加入與 B 相同的阻斷劑後的一次記錄，同樣表示誘發的反應不需要放電或尼古丁型傳遞。與成像相同，阻斷劑存在時去極化較大。右上插圖以放大的時間尺度顯示記錄的起始段。(D) 加入阻斷劑前後 MBON 對 DAN 光刺激的平均反應（n＝4 次全細胞記錄的平均 ± SEM）；加藥前的反應先經低通濾波去除動作電位再平均。(E) 在 TTX 與 MEC 存在下的 MBON 反應（淺藍；n＝5 次記錄的平均 ± SEM），加入多巴胺受體拮抗劑 SCH 23390（100 µM；洋紅）後大幅減弱。(F) SCH 23390 灌入期間的 MBON 反應幅度；每個細胞的峰值以其前三次的平均標準化。誤差槓：SEM。

**解讀：**
- **先注意 B 圖的縱軸是原始螢光，沒有標準化。** 對照組的基線約 90、加藥後約 35（※ 從圖判讀）；峰值約 150 對約 180。「幅度變大」很大一部分可能來自基線下降，不是鈣反應本身變大（第五節第 9 條）。D 圖用膜電位，基線同在約 −59 mV，峰值約 −54.5 對約 −52.5 mV（※ 從圖判讀），才是比較乾淨的「變大」證據。
- **時間尺度是這張圖的重點。** 2 ms 的光刺激，膜電位約 2–3 秒才到峰、十幾到二十幾秒才回落；對照圖 7—圖補充 1，KC→MBON 的反應在約 0.1 秒到峰、0.5 秒內結束。兩者差了一到兩個數量級，所以這不是一般的快速化學突觸。
- **F 圖是單一濃度（100 µM）的時間曲線：** SCH 23390 灌入約 5 分鐘後，反應降到加藥前（前三次平均）的約 0.25–0.3（※ 從圖判讀），沒有歸零。這就是作者寫「強烈但不完全」的依據；剩下的部分可能來自共同傳遞物或其他受體，論文沒有進一步拆。
- **樣本數小，而且三組不完全是同一批細胞**：B 為 n＝7 隻果蠅（鈣成像，Chrimson 版本），D 為 n＝4、E 為 n＝5（電生理，E 改用 ChrimsonR 與 MB043C 品系）。圖上沒有任何統計檢定，結論是定性的。

![Figure 7—figure supplement 1：在測 DAN→MBON 的藥物條件下 KC→MBON 傳遞被擋住](../../assets/takemura2017-fig7s1.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 7—figure supplement 1。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 7—figure supplement 1）：** KC>MBON transmission is blocked under the conditions used to test DAN>MBON connectivity. (A) Experimental schematic. ChrimsonR-expressing α/β KCs were photostimulated for 100 msec, and MBON-α1 responses measured with whole-cell recordings. (B) Representative recordings from a single cell. Black trace shows response in the absence of blockers; note the much shorter response time course compared to DAN stimulation (Figure 7). Blue trace shows the response when spiking is blocked (1 µM tetrodotoxin (TTX)), indicating a strong monosynaptic connection. This response was effectively blocked by the addition of the nicotinic antagonist 250 µM mecamylamine (MEC), red trace. (C) Average responses (mean ± SEM; n = 6). The small upward deflection remaining in the presence of TTX and MEC (red) was also observed in flies that did not express ChrimsonR (green trace; n = 6 with TTX and MEC), indicating that it is brought about by the light itself, not from optogenetic stimulation. Similar photoelectric effects have been observed by others (Cardin et al., 2010).

**圖說中譯：** 在用來測試 DAN>MBON 連結的條件下，KC>MBON 傳遞被阻斷。(A) 實驗示意。以 100 ms 光刺激表現 ChrimsonR 的 α/β KC，用全細胞記錄量 MBON-α1 的反應。(B) 單一細胞的代表性記錄。黑線為無阻斷劑時的反應；注意其時間歷程比 DAN 刺激（圖 7）短得多。藍線為阻斷放電（1 µM TTX）時的反應，顯示有強的單突觸連結。加入尼古丁型拮抗劑 250 µM MEC 後，這個反應被有效阻斷（紅線）。(C) 平均反應（平均 ± SEM；n＝6）。TTX 與 MEC 存在時殘留的小幅上揚（紅），在不表現 ChrimsonR 的果蠅中同樣出現（綠線；在 TTX 與 MEC 下 n＝6），表示它是光本身造成的，而非光遺傳刺激。其他研究者也觀察過類似的光電效應（Cardin et al., 2010）。

**解讀：**
- **這張補充圖是圖 7 結論的關鍵對照，正文只用半句帶過。** 論文用它說明兩件事：MEC 確實把 KC→MBON 的膽鹼傳遞擋掉；TTX 單獨存在時 KC→MBON 反應仍很強（藍線約 −49 mV 峰值，※ 從圖判讀），圖說稱之為強的單突觸連結。※ 推論：這也表示只加 TTX 不足以排除 KC 的貢獻——依據是藍線在 TTX 下仍大，說明光直接打開 KC 的 ChrimsonR 就能讓 KC 釋放傳遞物，不需要動作電位；所以圖 7 必須同時加 MEC。
- **紅線與綠線的小上揚（約 2–3 mV）是光電假訊號。** 圖 7 的 DAN 刺激用的是 2 ms 光、這裡是 100 ms，假訊號的大小不能直接搬過去；但圖 7 的反應有約 7 mV、持續數十秒，遠大於這個假訊號。
- **這個對照用的是表現在全部 α/β KC 的 MB008D**，與圖 7 的果蠅不是同一種基因型。※ 推論：它證明的是「這個藥物組合能擋住 KC→MBON」，而不是「圖 7 那批果蠅裡 KC 一定沒被光活化」；後者靠的是圖 7 的果蠅 KC 不表現 Chrimson。

![Figure 8：DAN 活化對行為的影響](../../assets/takemura2017-fig8.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 8。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 8）：** Behavioral consequences of DAN activation. (A) Female flies expressing CsChrimson in PAM-α1 (MB043C x 20xUAS-IVS-CsChrimson-mVenus in attP18) were starved for 48 hr and then trained to form an appetitive odor memory by exposure to an odor (odor A) while delivering thirty 1 s pulses of red light (1 s ON +1 s OFF), followed by exposure to a second odor (odor B) in the dark. The conditioned odor response was tested immediately after the training with or without the activating red light (see Materials and methods for details). Experiments were done reciprocally: In one group of flies, odor A and B were 3-octanol and 4-methylcyclohexanol, respectively, while in a second group of flies, the odors were reversed. The performance index (PI) is defined as [(number of flies in the odor A quadrants) - (number of flies in odor B quadrants)]/(total number of flies). The average PI of reciprocal experiments during the test period is plotted. The odor delivery started at 2 s and the arena was filled with odor by 5 s. Thick lines and error bars represent mean and SEM, respectively. Mean PI of the final 30 s of each test period was significantly (p<0.05; N = 8; Mann-Whitney U test) lower when activation light was ON (red; 1 s ON +1 s OFF) compared to the PI of flies tested in dark (gray). (B) The conditioned response was also reduced in single odor conditioning (p<0.05; N = 8; Mann-Whitney U test). Flies were trained in the similar protocol as in (A), but odors A and B were 3-octanol and air. Because memory scores tend to be lower in this type of single odor conditniong, training was repeated three times. (C) Female flies expressing CsChrimson-mVenus in PPL1-α3 (MB630B x 20xUAS-IVS-CsChrimson-mVenus in attP18) were trained 10 times with 15 min inter-training intervals to form an aversive odor memory and then tested 1 day later. The conditioned response was significantly reduced by DAN activation during test (p<0.05; N = 12; Mann-Whitney U test). Note that the α3 compartment has a slow memory acquisition rate and the same 60 s paring of odor and thirty times 1 s activation was insufficient to induce significant immediate memory (Aso and Rubin, 2016). Thus, the reduced conditioned odor preference is likely due to the suppression of memory expression rather than formation of a new odor memory for the control odor. (D) Untrained female flies were tested for preference to optogenetic activation of DANs. From 30–60 s, two of the quadrants (Q2 and 3) were continuously illuminated with red LED lights to activate CsChrimson-containing neurons; from 90 to 120 s, the other two quadrants (Q1 and 4) were illuminated instead. The preference index was calculated based on the distribution of flies during the last 5 s of these two test periods (Aso et al., 2014b). Flies expressing CsChrimson in PPL1-α3 (MB630B) or PPL-α3 and additional PPL1 DANs (MB065B and MB504B) preferred the illuminated quadrants, whereas the control genotype (empty split-GAL4 driver, pBDP-p65ADZp in attP40; pBDP-GAL4ZpDBD in attP2/20xUAS-CsChrimson-mVenus in attP18) showed a very slight preference for illuminated quadrants. * and ** denotes p<0.05 or p<0.01 respectively by Kruskal Wallis One way ANOVA followed by Dunn's post-test for comparison between control and experimental genotype. N = 13–20.

**圖說中譯：** DAN 活化的行為後果。(A) 在 PAM-α1 表現 CsChrimson 的雌蠅（MB043C × 20xUAS-IVS-CsChrimson-mVenus in attP18）飢餓 48 小時後，暴露於一種氣味（氣味 A）同時給 30 次 1 s 紅光脈衝（1 s 開＋1 s 關），接著在黑暗中暴露於第二種氣味（氣味 B），以形成獎賞氣味記憶。訓練後立即測試對氣味的制約反應，測試時給或不給活化用的紅光（詳見方法）。實驗正反對做：一組果蠅的 A、B 分別是 3-octanol 與 4-methylcyclohexanol，另一組相反。表現指數 PI 定義為［（在氣味 A 象限的果蠅數）−（在氣味 B 象限的果蠅數）］÷（果蠅總數）。圖中畫的是正反兩組在測試期間的平均 PI。氣味在 2 s 開始送入，5 s 時充滿競技場。粗線與誤差槓為平均與 SEM。測試期最後 30 s 的平均 PI，在活化光開啟時（紅；1 s 開＋1 s 關）顯著低於在黑暗中測試的果蠅（灰）（p < 0.05；N＝8；Mann–Whitney U 檢定）。(B) 單一氣味制約的制約反應同樣降低（p < 0.05；N＝8；Mann–Whitney U 檢定）。訓練協定與 (A) 相似，但氣味 A 與 B 是 3-octanol 與空氣；因為這類單一氣味制約的記憶分數較低，訓練重複三次。(C) 在 PPL1-α3 表現 CsChrimson-mVenus 的雌蠅（MB630B × 20xUAS-IVS-CsChrimson-mVenus in attP18）以 15 分鐘間隔訓練 10 次形成嫌惡氣味記憶，1 天後測試。測試時活化 DAN 使制約反應顯著降低（p < 0.05；N＝12；Mann–Whitney U 檢定）。注意 α3 區室學得慢，同樣 60 s 的氣味配 30 次 1 s 活化不足以產生顯著的即時記憶（Aso and Rubin, 2016）；因此制約氣味偏好的降低，較可能是記憶表現被抑制，而不是對對照氣味形成新記憶。(D) 測試未訓練雌蠅對 DAN 光遺傳活化的偏好。30–60 s 時兩個象限（Q2 與 Q3）持續以紅光 LED 照亮，活化含 CsChrimson 的神經元；90–120 s 改照另兩個象限（Q1 與 Q4）。偏好指數依這兩段測試最後 5 s 的果蠅分布計算（Aso et al., 2014b）。在 PPL1-α3（MB630B）或 PPL1-α3 加其他 PPL1 DAN（MB065B 與 MB504B）表現 CsChrimson 的果蠅偏好照光象限，對照基因型（empty split-GAL4）只有極輕微的照光偏好。* 與 ** 分別表示 p < 0.05 或 p < 0.01（Kruskal–Wallis 單因子變異數分析，接 Dunn 事後檢定，對照與實驗基因型比較）。N＝13–20。

**解讀：**
- **算一下效果量：A 圖約砍掉四成。** ※ 從圖判讀：黑暗組最後 30 s 的 PI 約 0.3，給光組約 0.17；C 圖同樣取最後 30 s 平均（統計用的就是這段），黑暗約 −0.18、給光約 −0.07，約砍掉六成。記憶沒有被消除，只是表現打了折。
- **A 圖的「立即」與示意圖的「1 分鐘」不一致。** 圖說寫 tested immediately，示意圖與正文寫 1 min 後；差別不影響解讀，但引用時以「訓練後約 1 分鐘」較穩。
- **D 圖要看最下面那張品系表。** MB630B 只有 PPL1-α3；MB058B 只有 PPL1-α′2α2，**它是唯一不顯著的一條**。所以「趨近」與 PPL1-α3 有關、與 PPL1-α′2α2 無關。但只活化 MBON-α3 本身，[[s-aso-2014-mbon-valence]] 沒看到趨避（第五節第 11 條），這使「趨近來自 DAN→MBON 的興奮」這個讀法不穩。
- **D 圖的對照也偏好亮光（中位數略高於 0）**，圖說自己寫「very slight」。比較是對照對實驗組，不是對零。
- **B 圖的訓練與測試都只有一種氣味配空氣**，曲線比 A 圖雜，前 15 s 兩組甚至交錯；顯著性只用最後 30 s 的平均，N＝8。

![Figure 9：前饋 MBON 在各區室 MBON 樹突上的突觸分布](../../assets/takemura2017-fig9.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 9。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 9）：** Distributions of synapses between the feedforward glutamatergic MBON-β1>α and GABAergic MBON-γ1pedc>α/β, and the dendrites of an MBON in each compartment. (A–C) Synaptic inputs from MBON-β1>α are shown as black dots and are distributed uniformly over the dendrites of MBON-α3 (A) and MBON-α2sc (B). In contrast, its synaptic inputs to MBON-α1 are located more closely to the root of the dendrites (C). (D) Synapses of MBON-β1>α onto MBON-γ1pedc>α/β in the α3 and α2 compartments are shown; we lack data for these synapses in α1. (E–G) The numbers of synapses are plotted (on a log scale) as a function of distance from the root of MBON's dendrites, the point where the dendrites become a single axonal fiber (indicated by arrows in A-C). Arrows indicate average of all positions.

**圖說中譯：** 麩胺酸性前饋 MBON-β1>α、GABA 性前饋 MBON-γ1pedc>α/β 與各區室一顆 MBON 樹突之間的突觸分布。(A–C) MBON-β1>α 的突觸輸入以黑點表示，均勻分布在 MBON-α3 (A) 與 MBON-α2sc (B) 的樹突上；相反地，它對 MBON-α1 的輸入較靠近樹突根部 (C)。(D) MBON-β1>α 在 α3 與 α2 區室對 MBON-γ1pedc>α/β 的突觸；α1 的這類突觸沒有資料。(E–G) 突觸數（對數尺度）對「距 MBON 樹突根部的距離」作圖；根部是樹突匯成單一軸突纖維之處（A–C 中箭頭所示）。箭頭表示所有位置的平均。

**解讀：**
- **縱軸是對數尺度**：黑線（KC 輸入）約 300–400，彩色點（前饋輸入）多在 1–10。兩者差兩個數量級，視覺上卻只差兩三格。
- **G 圖的「偏向根部」可以量化。** ※ 從圖判讀：MBON-α1-B 上 MBON-β1>α 突觸的平均位置約 18 µm，KC 輸入的平均約 26 µm；在 α3（E）兩者約 23 對 28 µm。差別確實存在，但每格只有一顆 MBON（α3-A、α2sc、α1-B），沒有統計。
- **這是解剖位置，不是功能測量。** 「靠近軸突、對放電影響較大」是作者的推論；本篇沒有量前饋 MBON 對 MBON-α1 的實際影響。

![Figure 10：α 葉連結體總結圖](../../assets/takemura2017-fig10.jpg)

<small>圖片出處：Takemura S-y, Aso Y, Hige T et al. *eLife* 6:e26975 (2017)，Figure 10。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/)。</small>

> **原圖說（Figure 10）：** Summary diagram of the connectome reconstruction of the α lobe. The synaptic connectivity in each compartment are shown as arrows whose width is indicative of the number of synapses connecting the corresponding cell types. The arrows are color-coded as follows: DANs, green; MBONs with dendrites in the α1, α2 and α3 compartments, purple; the feedforward MBON-γ1pedc>α/β, dark blue; the feedforward MBON-β1>α, magenta; DPM, brown; and APL, light blue. Arrowheads indicate the main presynaptic sites of each neuron type. The names of cell types (shown in the rectangles with rounded corners) are color coded to reflect the major neurotransmitter of the cell: black, dopamine; orange, acetylcholine; green, glutamate; blue, GABA. The transmitter for MBON-α2sp is unknown (name is shown in grey), and for DPM (name shown in brown) is 5HT, GABA and the neuropeptide amnesiac. The correspondence of number of connections and line thickness is as follows: no line is shown when there are less than five connections; five connections, 2 pt line; 50 connections, 4 pt line; 15000 connections, 35 pt line; with line widths interpolated between these values using a log scale. Precise numbers can be found in the Tables 2–8 and Supplementary file 1. For some connections, such as the connections to and from KCs of APL, DPM, MBON-γ1pedc>α/β, MBON-β1>α and KCs, we have pooled the data from all three α-lobe compartments and present them in the lower rectangle labeled α lobe. We similarly pooled data on synapses between MBON-γ1pedc>α/β and MBON-β1>α and from MBON-γ1pedc>α/β to APL that was derived from counts in the α2 and α3 compartments. When more than one cell of a given type is present, such as the two MBON-α3 cells, the synapse counts for each cell have been added in determining line widths. The connection from MBON-γ1pedc>α/β to MBON-α1 is shown as a faint arrow because the EM reconstruction failed to identify MBON-γ1pedc>α/β in the α1 compartment (see text), although the presence of its arbors is indicated by light level data (Aso et al., 2014a).

**圖說中譯：** α 葉連結體重建的總結圖。各區室的突觸連結以箭頭表示，寬度代表對應細胞型之間的突觸數。箭頭顏色：DAN 綠；樹突在 α1、α2、α3 的 MBON 紫；前饋 MBON-γ1pedc>α/β 深藍；前饋 MBON-β1>α 洋紅；DPM 棕；APL 淺藍。箭頭尖端表示各神經元型的主要突觸前位置。細胞型名稱（圓角方框）依主要傳遞物著色：黑＝多巴胺、橘＝乙醯膽鹼、綠＝麩胺酸、藍＝GABA。MBON-α2sp 的傳遞物不明（灰字），DPM（棕字）為 5HT、GABA 與神經胜肽 amnesiac。連結數與線寬的對應：少於 5 個連結不畫線；5 個連結 2 pt；50 個 4 pt；15,000 個 35 pt；其間以對數尺度內插。精確數字見表 2–8 與 Supplementary file 1。部分連結，例如 APL、DPM、MBON-γ1pedc>α/β、MBON-β1>α 與 KC 之間的往來，以及 KC 之間的連結，合併三個區室的資料畫在標為「α lobe」的下方方框。MBON-γ1pedc>α/β 與 MBON-β1>α 之間、以及 MBON-γ1pedc>α/β 到 APL 的突觸，同樣合併 α2 與 α3 的計數。同型有多顆細胞時（例如兩顆 MBON-α3），線寬以各細胞突觸數相加決定。MBON-γ1pedc>α/β 到 MBON-α1 的連結以淡色箭頭表示，因為電顯重建未能在 α1 指認出 MBON-γ1pedc>α/β（見正文），雖然光學資料顯示它的分枝存在（Aso et al., 2014a）。

**解讀：**
- **線寬是對數尺度**：5 個突觸 2 pt、50 個 4 pt、15,000 個 35 pt。也就是 5 到 50 只多 2 pt，50 到 15,000 多 31 pt。視覺上粗細相近的兩條線，數量可能差好幾倍。
- **α2 一格的畫法把「同一對 DAN 管三型 MBON」畫得很清楚**：綠線從 PPL1-α′2α2 同時分到三個 MBON 的樹突，而三個 MBON 從 KC 收輸入的位置（左邊 KC-sc／KC-p 欄）各不相同。這張圖本身就是第 3.4 節「協同調控」的論證。
- **「α lobe」方框是三格合併的結果**，不要讀成某一格的連結。例如 DPM 對 MBON-α1 特別多的輸出，在這張圖上是 α1 格裡的粗棕箭頭，而不在下方方框。
- **淡色箭頭（MBON-γ1pedc>α/β → MBON-α1）是光學資料推得的，不是電顯計數。** 這是圖上唯一一條非本篇量測的連結。

---

## 相關

- [[e-mecamylamine]]（2026-12-06 開頁）：本篇用的菸鹼型拮抗劑；庫內四篇的濃度與阻斷程度整理在那一頁

- [[e-canton-s]]（本篇使用的野生型；該頁記錄它在庫內的四種角色）
- [[numbers]] — 本篇貢獻 α 葉的細胞數（983、949、78）、突觸總數（89,406／224,697）、KC→MBON、DAN→KC、KC→DAN、DAN→MBON 各表的加總與比例、DCV 直徑、生理與行為的 n 與參數
- 主題：[[t-dopamine-to-plasticity]]（體積傳遞、DAN 直接接 MBON）、[[t-mbon-dan-feedback]]（KC→DAN、前饋 MBON）、[[t-memory-updating]]（前饋 MBON 協調平行記憶、測試時活化 DAN 壓低記憶表現）、[[t-stereotypy-to-individualization]]（KC→MBON 連結呈卜瓦松、看不出結構）
- 概念：[[c-connectome-model]]、[[c-mb-compartment]]、[[c-kc-mbon-plasticity]]、[[c-sparse-coding]]、[[c-performance-index]]、[[c-whole-cell-patch-clamp]]、[[c-ex-vivo-explant]]、[[c-valence-coding]]、[[c-memory-consolidation]]
- 實體：[[e-kenyon-cell]]、[[e-mbon]]、[[e-mbon-alpha1]]、[[e-mbon-alpha2sc]]、[[e-mbon-alpha3]]、[[e-mbon-gamma1pedc]]、[[e-pam-alpha1]]、[[e-ppl1-alpha3]]、[[e-ppl1-alpha2alpha2]]、[[e-dopaminergic-neuron]]、[[e-apl-neuron]]、[[e-dpm-neuron]]、[[e-mushroom-body]]、[[e-cschrimson]]、[[e-gcamp]]、[[e-olfactory-arena]]、[[e-split-gal4]]、[[e-dopamine-receptor]]、[[e-hemibrain]]
- 來源：[[s-li-2020-mb-connectome]]（同一套分析擴到整個蕈狀體）、[[s-aso-2014-mb-architecture]]（細胞型名稱與光學解剖）、[[s-aso-2014-mbon-valence]]（MBON 活化的價性，與本篇圖 8D 對照）、[[s-aso-2016-dan-cell-type-rules]]（同一組光遺傳品系與協定）、[[s-hige-2015-heterosynaptic-plasticity]]（DAN 削弱 KC→MBON 的電生理）、[[s-cohn-2015-coordinated-neuromodulation]]、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-tully-1985-classical-conditioning]]
- 矛盾與空缺：[[syn-contradictions]] 1.17（MBON-α2p3p 的樹突是否伸進 α3）、3.30（解剖上全部 KC 都接 MBON、電生理只測到約三成）
- 待開頁面：`e-fibsem`（聚焦離子束掃描電子顯微鏡）、`e-mbon-alpha2sp`、`e-mbon-beta1-alpha`（前饋 MBON-β1>α）、`e-sifamide-neuron`、`c-volume-transmission`、`c-kc-kc-synapse`（含玫瑰花結）、`c-poisson-wiring`、[[e-larval-l1-connectome]]（2026-12-03 已開頁）（Eichler 2017）、`e-mb630b`、[[e-mb043c]]、`e-mb065b`、[[e-mb058b]]、`e-mb008d`、`e-sch23390`

## 出處

Takemura, S.-y., Aso, Y., Hige, T., Wong, A., Lu, Z., Xu, C. S., Rivlin, P. K., Hess, H., Zhao, T., Parag, T., Berg, S., Huang, G., Katz, W., Olbris, D. J., Plaza, S., Umayam, L., Aniceto, R., Chang, L.-A., Lauchie, S., Ogundeyi, O., Ordish, C., Shinomiya, A., Sigmund, C., Takemura, S., Tran, J., Turner, G. C., Rubin, G. M., and Scheffer, L. K. (2017). A connectome of a learning and memory center in the adult *Drosophila* brain. *eLife* 6, e26975. https://doi.org/10.7554/eLife.26975

本篇為 Creative Commons Attribution（CC BY）開放取用，版權屬作者。圖片擷取自原文，依該授權在標明出處的條件下重製，本庫以教學與評論目的引用。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC5550281/ 免費閱讀。
