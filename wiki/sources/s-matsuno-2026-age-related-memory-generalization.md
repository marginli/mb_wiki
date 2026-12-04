---
title: "Aberrant dopaminergic activity during consolidation causes age-related memory generalization in Drosophila"
citation: "PLoS Biology 24(4):e3003752 (2026). doi: 10.1371/journal.pbio.3003752 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13065333/)"
created: 2026-12-02
updated: 2026-12-04
tags: [source, active, mb-memory-dynamics, mb-learning]
confidence: medium
---
<!-- 本機 PDF：papers/2026-Aberrant%20dopaminergic%20activity%20during%20consolidation%20causes%20age-related%20memory%20generalization%20in%20Drosophila.pdf -->

# Aberrant dopaminergic activity during consolidation causes age-related memory generalization in *Drosophila*

**鞏固期的多巴胺活動失控，造成果蠅因老化而起的記憶類化**

| 項目 | 內容 |
|---|---|
| **出處** | PLoS Biology 24(4):e3003752 (2026). doi: 10.1371/journal.pbio.3003752 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13065333/) |
| 日期 | 收稿 2025-04-22、接受 2026-03-25、發表 2026-04-01（PDF 首頁）；審查歷時約 11 個月 |
| 通訊作者 | Minoru Saitoe（saito-mn@igakuken.or.jp）與 Junjiro Horiuchi（horiuchi-jj@igakuken.or.jp），兩位都在東京都醫學綜合研究所。PDF 只有英文名 |
| 作者 | 共 11 人：Motomi Matsuno、Nozomi Uemura、Tomoyuki Miyashita、Kyogo S. Kobayashi、Agustin Liotta、Mayumi Kimura、Kyoko Ofusa、**David Owald**、Naoki Matsuo、Minoru Saitoe、Junjiro Horiuchi。Matsuno 與 Uemura 標為共同第一作者（‡）。**與本庫有關的人：David Owald 是本庫來源 [[s-pribbenow-2022-postsynaptic-plasticity]] 的通訊作者**，在本篇列於「督導」一欄；另一位共同作者 Tomoyuki Miyashita 是本篇所依據的 engram 標記方法原始論文（Miyashita et al. 2018 *Cell Rep*，本篇 ref 12）的第一作者，該篇不在庫內 |
| 機構 | 六個：1 東京都醫學綜合研究所高次腦機能研究；2 東京大學新領域創成科學研究科；3 國立感染症研究所昆蟲醫科學部；4 九州大學理學部生物學科；5 柏林 Charité 神經生理學研究所；6 柏林 Charité 麻醉與重症醫學部 |
| 資料庫 | 無新建資料庫，也沒有公開的程式碼。資料可得性聲明寫「全部相關資料都在本文與補充資訊檔內」 |
| 補充資料 | S1–S7 圖與 S1 Data（Excel，含全部長條圖的個別資料點與圖 4A、7A–7D、S6 的平均值與 SEM）。**本庫全部未取得**，只有正文裡的圖說文字 |
| 編輯／審查 | *PLoS Biology*，學術編輯 Josh Dubnau（Stony Brook University）。審查人匿名、審查報告未隨 PDF 附上 |

> 與本庫有關的人見上表「作者」列。
>
> **本篇為 Creative Commons Attribution（CC BY）開放取用**（PDF 首頁版權欄：© 2026 Matsuno et al.，distributed under the terms of the Creative Commons Attribution License），圖片可在標明出處的條件下自由使用與散布。本庫仍依規定只給全文連結、不放 PDF；每張圖下方標明出處與授權。

---

## 為什麼重要

> 本節說的是這篇論文在本知識庫裡的位置。**完全不熟果蠅嗅覺學習的讀者請先看「科普文」一節**。本頁的兩個標記先交代：像 [[e-kenyon-cell]] 這樣的雙中括號是指向本庫另一頁的內部連結；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據；「？待查」是值得查證但目前沒有來源可以回答的事，標了就先不填。

**先把本頁反覆出現的五個詞固定下來。** **記憶痕跡細胞**（engram cell）＝訓練之後會打開 *kayak*（果蠅的 c-Fos 同源基因）的那一小群細胞，本篇用 `kayak-GAL4` 把它們標成綠色；**類化**（generalization）＝學了一個氣味之後，對其他氣味也做出同樣的反應；**間隔訓練**（spaced training）＝十輪制約、每輪中間休息 15 分鐘，是果蠅形成長期記憶的標準協定（見 [[c-spaced-training]]）；**鞏固期**（consolidation）＝訓練結束之後、記憶還在定型的那幾個小時（見 [[c-memory-consolidation]]）；**AI（躲避指數）**＝讓果蠅在「一個氣味」與「空氣」之間選邊算出的分數，和本庫常見的 PI（兩個氣味二選一）不是同一個讀數。

**本篇的核心主張只有一句：老果蠅的長期記憶變差，不是因為記不起來，而是因為記得太浮濫。** 老果蠅照樣形成記憶痕跡細胞，數目和年輕果蠅一樣多（圖 1D），訓練後用光直接活化這些細胞，老果蠅一樣會表現出躲避（圖 1G）；差別在於**叫醒它們的鑰匙變多了**——年輕果蠅只有配過電擊的那個氣味叫得醒（CS+ 約 59%、CS− 約 25%），老果蠅則是 CS+ 與 CS− 一樣叫得醒（約 54% 對 54%，圖 1E）；新奇氣味那一組在補充圖 S1D（本庫只有圖說），圖說寫老果蠅對 CS+ 與新奇氣味的 pERK 活化相近。行為上對應的結果是：老果蠅訓練後連新奇氣味都躲（圖 2A）。

**這對本庫有三層意義。**

第一層，**本庫第一次有一篇來源把「老化」當成主軸**。庫內既有的 37 篇來源全部在年輕果蠅身上做，老化只在 [[s-wang-2023-forgotten-memory-retrieval]]（第 20 天痕跡轉陰）這類時間軸上出現過，而那講的是記憶的壽命，不是動物的年齡。本篇把年齡當成自變項，而且**它的結論是「老化改變的是特異性，不是強度」**——這是本庫先前沒有的一種失效模式。

第二層，**它把一條四層的因果鏈接起來，而這條鏈的每一層本庫都已經有頁面**：神經膠細胞的麩胺酸轉運蛋白 EAAT1 清掉突觸間隙的麩胺酸 → 麩胺酸少了，PPL1 這群懲罰型多巴胺神經元（見 [[e-dopaminergic-neuron]]）上的 NMDA 型受體就不會被活化 → PPL1 在鞏固期保持安靜 → 記憶痕跡細胞上的第二類多巴胺受體 Dop2R（見 [[e-dopamine-receptor]]）不被活化。老果蠅做不到第一步，於是後面三步全部失守。**本篇真正新的一段是中間兩段**（麩胺酸經 NMDA 受體驅動 PPL1、PPL1 經 Dop2R 作用在記憶痕跡細胞上）；第一段是同一個實驗室先前的工作（本篇 refs 15–17），最後一段靠的是受體敲低與拮抗劑，沒有量過多巴胺本身。

第三層，**它給本庫「PPL1 在訓練之後是不是有害」這條線補上第三筆**。[[s-wang-2023-forgotten-memory-retrieval]] 發現提取時阻斷 PPL1-α3 會讓分數上升（這一型在提取端踩煞車），[[s-takemura-2017-alpha-lobe-connectome]] 在測驗時活化它會讓記憶表現變弱；本篇再加一筆方向相同的——**鞏固期活化 PPL1 會讓年輕果蠅的記憶變差且開始類化，抑制 PPL1 則讓老果蠅的記憶恢復**（圖 5A、5B）。三筆都指向同一件事：這群多巴胺神經元在訓練結束之後繼續作用，而它的作用是負向的（見 [[t-dopamine-to-plasticity]]、[[t-mbon-dan-feedback]]）。

**接著是最需要警覺的三點，本頁其餘每一句的份量都由它們決定。**

**其一，「記憶痕跡細胞」在本篇沒有被定位到任何一型已知細胞。** 本篇的定義是「蕈狀體蕈傘（calyx）背側、訓練後 24 小時 GFP 陽性的細胞」（圖 1B），論文自己在討論裡說這些細胞是 α/β 型 Kenyon 細胞，但依據是 ref 12（Miyashita 2018），不是本篇的資料；本篇沒有做共標記、沒有給細胞型名稱，也沒有說它們是不是 [[e-kenyon-cell]]。**所以本頁一律寫「記憶痕跡細胞」，不寫「KCαβ」。** 這一點直接影響最後一步的解讀：敲低 Dop2R 是在 `kayak-GAL4` 標到的細胞裡做的，而那條品系在訓練後標到什麼，本篇只給了位置。

**其二，PPL1 這一側全部用同一條品系 MB060B，而這條品系標到四型 PPL1。** 本篇自己寫出這四型（γ2α′1、α′3、α′2α2、α3），而且成像的 ROI 畫在 α2α′2 區室；但凡是「PPL1 怎麼樣」的因果結論，都不能歸給其中任何一型（見 [[e-ppl1-alpha2alpha2]]、[[e-ppl1-alpha3]]、[[e-ppl1-gamma2alpha1]]、[[e-ppl1-alpha3prime]]）。**庫內先前已經為這條品系留過一條提醒**：[[s-aso-2014-mb-architecture]] 的表 1 把 MB060B 列在 PPL1-α3 那一列，而同一篇的圖 11F 圖說明說它在四型 PPL1 表現（見 [[e-split-gal4]]）。本篇的用法與圖 11F 一致。

**其三，類化在本篇是用「對單一氣味的躲避」量的，而這個讀數會把兩件事混在一起。** AI 升高可以是「記憶擴散到別的氣味」，也可以是「果蠅整體變得比較不愛接近任何氣味」。本篇用兩組控制訓練（只給氣味、電擊與氣味不配對）排除後者——老果蠅在這兩組控制下的三根柱都落在 ±13 以內，而且與配對組的 CS+ 和新奇氣味有顯著差距（圖 2A）。**這個對照做得乾淨，但它只在圖 2A 做過**；圖 5、圖 6、圖 7 的各組操作都只比 CS+ 與 CS−，沒有再放控制訓練組。

本篇也給本庫帶來一條新的跨來源矛盾（見 [[syn-contradictions]] 1.23）：**蕈狀體的葉分成幾個區室**，本篇寫 11 個並引 [[s-aso-2014-mb-architecture]]，而被引的那一篇寫 15 個。

---

## 論文摘要（原文與中譯）

> Overactivation of memory networks and pathways can induce post-traumatic stress disorders and memory generalization, where memories are recalled in inappropriate situations. Here, we demonstrate that age-related defects in long-term memories in *Drosophila* are also caused by memory generalization. Aversive memory engram cells are formed in both young and old flies trained in an odor avoidance task. However, while engrams in young flies are activated specifically by odors previously paired with electrical shocks, engrams in old flies are activated by shock-paired, unpaired, and novel odors. This enhancement of engram cell activation occurs because of increased activity of dopaminergic neurons during memory consolidation in old flies. Increased dopamine signaling results from an inability of old flies to inhibit glutamatergic activation and leads to increased activation of dopamine D2 receptors on engram cells. Our data suggest that increased dopaminergic activity after training generalizes the responsiveness of engram cells to disrupt appropriate memory recall.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 記憶網路與路徑的過度活化會導致創傷後壓力症候群與記憶類化，也就是記憶在不恰當的情境下被喚起。本文證明，果蠅與老化有關的長期記憶缺陷同樣是由記憶類化造成的。在氣味躲避作業中受訓的年輕與年老果蠅，都會形成嫌惡記憶的痕跡細胞。然而，年輕果蠅的記憶痕跡只會被先前與電擊配對過的氣味專一地活化，年老果蠅的記憶痕跡卻會被配過電擊的氣味、未配對的氣味以及新奇的氣味一起活化。這種記憶痕跡細胞活化的增強，起因於年老果蠅在記憶鞏固期間多巴胺神經元活動的增加。多巴胺訊號的增加，源自年老果蠅無法抑制麩胺酸性的活化，並導致記憶痕跡細胞上多巴胺 D2 受體的活化增加。我們的資料顯示，訓練後增加的多巴胺活動會使記憶痕跡細胞的反應性變得浮濫，進而破壞恰當的記憶提取。

---

## 科普文

想像一間倉庫，裡面有一排上了鎖的抽屜，每個抽屜存一段回憶。要打開某個抽屜，得用對的鑰匙——對這隻果蠅來說，鑰匙就是當初配過電擊的那個氣味。年輕的倉庫管理員很嚴謹：只有那把對的鑰匙插得進去。這篇論文發現，**老了以後，抽屜還在、東西也還在，但鎖變鬆了：隨便一把鑰匙都打得開。**

**難題：老果蠅的記憶變差，到底差在哪一步。** 果蠅和人一樣，年紀大了記性會變差，而這件事在果蠅身上已經被研究了二十幾年。先前的解釋多半是「記得比較少」——記憶寫不進去，或者寫進去留不住。但「記得少」和「記得不準」在標準的測驗裡長得一模一樣。果蠅的記憶測驗是讓牠在兩個氣味之間選邊：一個是訓練時配過電擊的氣味（簡稱 CS+），另一個是沒配過的（CS−）。如果果蠅只躲 CS+，分數就高；如果兩個都躲，牠在岔路口無所適從，分數就低。**分數低可以是因為牠什麼都沒學到，也可以是因為牠學到的東西太浮濫。**

**第一步：直接去看記憶被存在哪些細胞裡。** 作者用了一個現成的技巧：學習會讓某些神經元打開一個叫 *kayak* 的基因（它是哺乳類 c-Fos 的果蠅版本，在小鼠研究裡常被用來標記「剛剛活躍過」的細胞）。把螢光蛋白接在這個基因的開關後面，訓練過的果蠅腦裡就會有一小群細胞發綠光——這就是**記憶痕跡細胞**（engram cell）。結果出乎意料地乾淨：**老果蠅照樣長出這些細胞，數目和年輕果蠅差不多**（平均約 14–15 顆）。更進一步，作者在這些細胞裡裝上光敏感的開關，訓練後用藍光直接把它們打開，不給任何氣味——年輕和年老的果蠅都會開始躲藍光。這表示那些細胞確實裝著「不好的事情發生了」這個內容，而且老果蠅的也裝了。

**第二步：差別出現在「誰能叫醒它們」。** 作者讓果蠅聞不同的氣味，再用另一種染色（pERK，一個細胞剛被活化過的分子痕跡）去看哪些記憶痕跡細胞被叫醒了。**年輕果蠅：CS+ 叫醒約 59%，CS− 只叫醒約 25%。老果蠅：兩者都是約 54%。** 行為上完全對應——換一種測驗方式，不讓果蠅在兩個氣味間選邊，而是讓牠在「一個氣味」和「乾淨空氣」之間選，年輕果蠅訓練後只躲 CS+、對 CS− 反而有點喜歡（因為 CS− 代表「電擊結束了」，這是果蠅學習研究裡已知的現象），對從沒聞過的新奇氣味則無感；**老果蠅則是 CS+ 躲、CS− 也躲、新奇氣味也躲。** 這就是標題裡的「類化」。

**第三步：往上游找，找到了神經膠細胞。** 腦子裡除了神經元還有膠細胞，其中一種叫星形膠細胞，工作之一是把神經元之間用剩的麩胺酸（一種興奮性的傳訊分子）吸回去。這個實驗室先前就發現：果蠅做完間隔訓練之後，星形膠細胞會增加一個叫 EAAT1 的「吸塵器」蛋白，把麩胺酸清掉；而老果蠅做不到這件事。本篇把這條線接了下去——**如果在年輕果蠅身上用藥把吸塵器關掉，年輕果蠅也會開始類化**，看起來就像老果蠅。反過來，在老果蠅訓練後餵兩種擋住麩胺酸受體的藥（美金剛與 MK801），**類化就消失了**，而且記憶痕跡細胞對 CS− 的反應也降了回去。

**第四步：中間那一棒是多巴胺神經元。** 麩胺酸多了之後，是誰被它活化？作者做了一輪篩選，把連接神經元與膠細胞的一個分子（Klg）在十三種不同細胞裡分別敲掉，看哪一種會讓長期記憶變差。中選的有星形膠細胞、麩胺酸神經元，以及**多巴胺神經元**——而且縮小到 PPL1 這一群（主要負責傳遞「壞事發生了」的那群），另一群主管獎賞的 PAM 沒有影響。接著作者用兩種辦法量 PPL1 在訓練後的活動：一種是讓細胞發光（螢光素酶），一種是鈣成像。兩種都顯示同一件事：**年輕果蠅訓練後 PPL1 安安靜靜，老果蠅訓練後 PPL1 活動明顯升高**，而餵擋麩胺酸的藥就壓得下去。

**第五步：雙向驗證。** 如果這條鏈是真的，那麼在年輕果蠅身上人為打開 PPL1 應該會製造出「人工老化」，在老果蠅身上關掉 PPL1 應該會治好。兩邊都成立：訓練後用化學遺傳開關（DREADD，一種只對特定藥物有反應的人造受體）活化年輕果蠅的 PPL1，記憶分數掉下來、也開始對新奇氣味發難；抑制老果蠅的 PPL1，記憶分數由約 10 升到約 23，類化也不見了。**而且兩邊都有一個漂亮的「天花板」現象**——在老果蠅身上再活化 PPL1 沒有任何效果，因為它本來就已經過度活化了。

**最後一步：多巴胺作用在哪個受體上。** 果蠅有四種多巴胺受體。作者把它們一個一個在記憶痕跡細胞裡敲低，結果只有 **Dop2R**（第二類受體，相當於哺乳類的 D2 型受體；論文討論節引了五篇人與齧齒類的文獻說這一型在那邊也與類化有關）有效：敲低它，老果蠅的類化消失、記憶分數回升；用一種 D2 拮抗劑（舒必利）在訓練後餵，效果一樣。

**代價與沒回答的事。** 這條鏈上的每一環都是用「擋住它會怎樣」證明的，而不是用「量到它發生了」。多巴胺本身在這篇論文裡從頭到尾沒有被量過一次——PPL1 的活動量過了，受體敲低做過了，**中間那一段「訓練後多巴胺釋放變多」是推論出來的**。記憶痕跡細胞的身分也還是開放的：我們知道它們在哪裡（蕈狀體蕈傘背側），但不知道它們是哪一型細胞。還有一件事論文沒有解釋：如果老化讓所有通往記憶痕跡細胞的輸入都變強，為什麼老果蠅還是分得出氣味（牠們的短期記憶正常）？作者自己提出的答案是——**氣味的辨識和記憶的存放發生在不同細胞上**，辨識那一層沒壞，壞的是「哪些輸入可以連到記憶細胞」這一層。

**最後一段留給最容易被誤讀的一點。** 本篇的「類化」和本庫既有的「氣味類化」不是同一回事（見 [[c-odor-generalization]]）。庫內 [[s-hige-2015-heterosynaptic-plasticity]] 講的類化是**依相似度遞減**的——氣味越像 CS+、被連累得越多，而相似度可以用兩個氣味活化的 Kenyon 細胞重疊比例量出來。本篇的類化**不看相似度**：老果蠅連化學結構完全不同、從沒聞過的氣味都一起躲。這兩種現象可能有共同的機制，也可能沒有，**本篇沒有量過任何一對氣味的 Kenyon 細胞重疊**，所以不要把兩者當成同一件事引用。

---

## 專業文

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體、KC、葉、區室**：蕈狀體（mushroom body, MB）是果蠅腦中把氣味與好壞經驗連起來的構造；代表氣味的 Kenyon 細胞（KC）把軸突排成幾條「葉」，每條葉沿長度切成一格一格的「區室」，細胞以所在區室命名（見 [[e-mushroom-body]]、[[c-mb-compartment]]）。
- **PPL1／PAM**：兩群多巴胺神經元（DAN），前者多傳遞懲罰、後者多傳遞獎賞（見 [[e-dopaminergic-neuron]]）。
- **記憶痕跡細胞（engram cell）**：本篇的操作型定義是「間隔訓練後 24 小時，蕈狀體蕈傘背側 `kayak-GAL4` 驅動的 GFP 陽性細胞」。本篇沒有做細胞型別鑑定。
- **PI（表現指數）**：CS+ 與 CS− 二選一，(選 CS− 的百分比) − (選 CS+ 的百分比)，見 [[c-performance-index]]。
- **AI（躲避指數）**：**單一氣味**與空氣二選一，(選空氣的百分比) − (選氣味的百分比)。正值＝躲，負值＝趨近。**本篇的類化一律用 AI 量。**
- **間隔訓練／集中訓練**：10 輪制約，輪間休息 15 分鐘／不休息（見 [[c-spaced-training]]）。
- **hs−／hs＋**：GAL80^ts^ 的允許溫度（不敲低）／限制溫度（敲低），見 [[e-gal80ts]]。
- **ARM**：麻醉抗性記憶（anesthesia-resistant memory），與需要蛋白質合成的 LTM 平行的另一種鞏固型記憶。
- **UCPH-101、美金剛（memantine）、MK801、利魯唑（riluzole）、舒必利（sulpiride）、3IY**：EAAT1 抑制劑、NMDA 受體拮抗劑（兩種）、麩胺酸受體抑制劑、Dop2R 拮抗劑、酪胺酸羥化酶抑制劑（擋住多巴胺合成）。
- **CNO、RU486、ATR**：分別是 DREADD 的配體、GeneSwitch 的誘導劑、通道視紫質需要的輔因子全反式視黃醛。
- **OCT、MCH、IAA、BEN**：3-辛醇、4-甲基環己醇、乙酸異戊酯、苯甲醛。

### 一、概述

**主要問題：** 果蠅的老化相關記憶缺陷（age-related memory impairment, AMI），是因為記憶形成不足，還是因為記憶失去特異性？本篇主張是後者，並追出一條從神經膠細胞到記憶痕跡細胞的四段路徑。

**重要性：** 「分數低」在標準的二選一測驗裡無法分辨「學得少」與「學得浮濫」——兩個氣味都躲的果蠅，分數會和什麼都沒學的果蠅一樣接近零。**本篇換了一個讀數（單一氣味對空氣的 AI）把這兩種可能分開**，這是全篇方法上最關鍵的一步，也是它能得到與前人不同結論的原因。類化在哺乳類是創傷後壓力症候群、焦慮與老化的共同主題（本篇引 refs 3–6、52–54），所以這條線有跨物種的對照價值。

**發表當時的領域現狀（2026 年）：** 果蠅 AMI 自 Tamura et al. 2003（ref 2）起就被定位在中期與長期記憶，而不是學習本身。本實驗室先前的三篇（refs 15–17）建立了「間隔訓練 → 膠細胞轉錄因子 Repo → 麩胺酸轉運蛋白 EAAT1 上升 → 突觸麩胺酸下降」這條線，並發現老果蠅的 *klg*、*repo*、*Eaat1* 表現都下降、補回去可以救回 LTM。記憶痕跡細胞的標記方法來自同實驗室的 Miyashita et al. 2018（ref 12，c-Fos/CREB 轉錄循環）。PPL1 在訓練後的負面作用也已有兩筆前人工作：Plaçais et al. 2012（ref 22，兩對 DAN 的慢振盪把關 LTM 形成）與 Berry et al. 2012（ref 21，多巴胺驅動遺忘）。**本篇自陳的新意是中間兩段**：麩胺酸經 NMDA 受體驅動 PPL1，以及 PPL1 經記憶痕跡細胞上的 Dop2R 造成類化。

### 二、方法

```mermaid
flowchart TD
  A["養蠅<br/>25 °C／60% RH，12:12 光暗<br/>全部品系回交 w(CS10) 至少六代<br/>每管約 100 隻、雌雄混合"] --> B["分齡<br/>年輕＝羽化後 3–5 天<br/>老年＝25 °C 養 23–25 天<br/>**帶 Tub-GAL80ts 的品系改為 18 °C 養 40 天**<br/>（痕跡細胞標記與四種受體 RNAi 的行為實驗都屬此類）"]
  B --> C["間隔訓練<br/>10 輪 × (CS+ 60 s ＋ 12 次 60 V 電擊 → 空氣 45 s → CS− 60 s)<br/>輪間休息 15 分鐘；訓練後存 18 °C"]
  C --> D1["PI：T 迷宮，CS+ vs CS−<br/>訓練後 24 小時"]
  C --> D2["AI：T 迷宮，單一氣味 vs 空氣<br/>訓練後 24 小時"]
  C --> D3["engram 成像<br/>kayak-GAL4 > mCD8-GFP ＋ GAL80ts<br/>pERK 免疫染色看再活化"]
  C --> D4["PPL1 活動<br/>螢光素酶（Lola 啟動子，先餓 5 h、餵 40 mM D-luciferin 過夜<br/>每 16 分鐘讀一次，共 20 小時）<br/>鈣成像（GCaMP，4 Hz × 4 分 16 秒，傅立葉轉換）"]
  C --> D5["MBON-α2sc 鈣成像<br/>MB080c split-GAL4；訓練後 20–24 小時<br/>每個氣味 30 s、氣流 200 ml/min，間隔 2 分鐘"]
```

**訓練與測驗。** 單輪制約為：CS+ 呈現 60 秒，其間給 12 次 1.5 秒、60 V 直流電擊；吹空氣 45 秒；CS− 呈現 60 秒。CS+／CS− 用 OCT（1:2,000 礦物油）與 MCH（1:1,000）交替。間隔訓練為 10 輪、輪間 15 分鐘；集中訓練為 10 輪不休息。新奇氣味在配對訓練的實驗用 IAA（1:1,000）與 BEN（1:4,000），在「只給 CS+」的訓練用 OCT 或 MCH。**兩組控制訓練**：只給氣味（不給電擊）、不配對（電擊在第一個氣味前 2 分鐘給完）。

**記憶痕跡細胞的標記。** `UAS-mCD8-GFP; kayak-GAL4/Tub-GAL80ts`。果蠅養在 18 °C 讓 GAL80^ts^ 壓住背景表現，訓練時升到 32 °C 解除壓制，使訓練依賴的 *kayak* 表現帶出 GFP。**⚠️ 受體 RNAi 那一套的升溫溫度論文自己寫了兩個值**：結果節（第 388–389 行）寫「shifted them to **30 ℃** to knock down dopamine receptors during spaced training」，而圖 6 的圖說寫「Temperature shifts for +hs flies are described in Fig 1A」，圖 1A 的圖說寫的是 **32 °C**。再活化以抗 phospho-p44/42 MAPK（pERK，1:400）免疫染色判讀，計數方式是「GFP 陽性細胞中 pERK 陽性的百分比」。光遺傳驗證用同一套策略換成 `UAS-ChR2-YFP`，餵 0.15 µM ATR 24 小時，在 T 迷宮兩臂纏藍光與綠光燈條，18 °C 暗房中讓果蠅選 90 秒。

**藥物。** RU486（0.5 mM，訓練前兩天餵到測驗）；**圖 4E 的 MK801 是以蠕動幫浦直接加進浸腦的 HL3 液（灌流），不是餵食**（第 597–599 行）；其餘藥物一律**訓練後**餵到測驗或成像：利魯唑 1 mM、美金剛 20 µg/ml、MK801 0.1 mg/ml、UCPH-101 100 µM、3IY 5 mg/ml、舒必利 5 µM。餵法是濾紙條浸藥液加 5% 蔗糖。化學遺傳：DREADD 果蠅訓練前餓 3 小時，訓練後餵 3 mM CNO 加 5% 蔗糖，對照只餵蔗糖。

**活體成像。** 冰上麻醉、固定後開頭殼，腦浸 HL3 液（成分見方法節；含 20 mM MgCl~2~、1.5 mM CaCl~2~）。PPL1 的 GCaMP 與 iGluSnFR 訊號取蕈狀體垂直葉為 ROI；MBON-α2sc 的鈣成像在內源血淋巴中進行、不換液。氣味差的讀數是 **log~10~(CS+ 峰值 ΔF/F ÷ 另一氣味峰值 ΔF/F)**，論文明寫選這個指標的理由是「以倍率表示選擇性、分布對稱於零、避免基線反應小時百分比不穩」。功率頻譜為 1,024 幀的傅立葉轉換（Excel 計算）。**螢光素酶的正規化有兩套，論文沒有說明兩者的關係**：方法節（第 620–621 行）寫「相對發光值＝實驗組 ÷ 基因對照組，逐時點計算」，而圖 4B 的圖說寫「對年輕未訓練組正規化」。

**統計。** 兩組比較用 Student t 檢定，多組用單因子與雙因子 ANOVA 加事後檢定，P ≤ 0.05 為顯著，Prism 10。**論文沒有報告任何檢定力分析，也沒有提到實驗者盲化**（已 grep 全文 `power analysis`、`sample size`、`blind`，零命中）。

### 三、結果

#### 3.1 記憶痕跡細胞在老果蠅身上照常形成，而且照常能驅動行為

間隔訓練後 24 小時，GFP 陽性細胞由未訓練的約 2.5（年輕）、約 6（老年）升到約 15 與約 14.5（圖 1D，N ＝ 7–18）。**訓練後的絕對數目兩個年齡相當**，老年組的未訓練底線較高。功能驗證用 ChR2：未餵 ATR 或未受訓的六組都偏好藍光（年輕四組約 ＋36、＋33、＋31，老年四組由 ＋36 遞減到 ＋22、＋10），只有「受訓＋餵 ATR」轉為偏好綠光（年輕約 −6、老年約 −22，兩組皆 `****`，圖 1G）。**老年「受訓 −ATR」只有約 ＋10，明顯低於年輕的對應組**，論文沒有解釋這個偏移。**這一組是本篇最強的一筆**：它證明老果蠅腦中那群細胞確實攜帶嫌惡內容，而不只是染色上的陽性。

#### 3.2 差別在再活化的特異性

以 pERK 判讀再活化：年輕果蠅聞 CS+ 時約 59% 的 GFP 細胞為 pERK 陽性、聞 CS− 時約 25%（`***`）；老果蠅兩者都是約 54%，未標顯著（圖 1E，N ＝ 6–10）。補充實驗（S1C、S1D 圖，本庫只有圖說）顯示：只給 CS+ 的訓練也得到同樣的年齡差；只給氣味的控制訓練雖然也產生 GFP 陽性細胞（作者歸因於訓練情境改變，引 ref 20），但這些細胞被氣味再活化的比例在兩個年齡都明顯較低。

#### 3.3 行為上的類化，以及它與「分不出氣味」的區別

改用 AI 之後，年輕果蠅訓練後 CS+ 約 ＋24、CS− 約 −12（趨近，這是 CS− 代表「電擊解除」的已知現象，本篇引 refs 18、19）、新奇氣味約 ＋1；老果蠅 CS+ 約 ＋20、CS− 約 ＋8.5、新奇約 ＋22，而且 **CS+ vs CS− 與 CS+ vs 新奇都標 NS**（圖 2A）。兩組控制訓練在老果蠅身上都接近零，所以「老果蠅天生比較怕氣味」被排除。

**這裡有一個論文沒有點出的細節。** 圖 2A 老年panel 的四條長括號（本庫以 300% 放大逐一對出左右端）是：CS+ vs 只給氣味組的 odor1 `*`、CS+ vs 不配對組的 odor1 `****`、配對組新奇 vs 只給氣味組新奇 `****`、配對組新奇 vs 不配對組新奇 `****`。**四條裡有三條是 `****`，唯一的 `*` 落在 CS+ 與「只給氣味」組的比較上**——也就是 CS+ 這一側的兩個對照之中，較弱的那一個。論文的敘述是「對 CS+ 有顯著躲避，但對新奇氣味也有」，讀起來像 CS+ 是主效應；圖上四條括號的強弱並不支持這個主次之分。（年輕 panel 另有第五條括號：CS− vs 只給氣味組 odor2 `***`。）

作者另外排除了三種替代解釋：老果蠅在間隔訓練後仍能形成正常的短期記憶（S2A 圖），表示牠分得出氣味；ARM 不產生類化（S2B 圖）；ARM 缺陷的 *radish* 突變株照樣出現老化相關類化（S2C 圖）。**這三組都在補充圖裡，本庫只有圖說。**

#### 3.4 麩胺酸：膠細胞的吸塵器關掉，年輕果蠅就會類化

在年輕成蟲身上用膠細胞 GeneSwitch 驅動 `Eaat1-RNAi`，三組對照的 CS+／CS− 分別是約 29／−18、32／−3、47／−28（皆 `****`），加了 RU486 的實驗組變成約 17.5／16（未標顯著，圖 2B，各組 N ＝ 6）。反方向：老果蠅訓練後餵美金剛或 MK801，CS− 由約 18／25.5 回到約 −5／−1.5（圖 2C、2D）。同樣兩種藥也讓記憶痕跡細胞對 CS− 的再活化下降（圖 2E、2F）。

**注意救援的方向。** 美金剛組的 CS+ 再活化由約 57% 變 65%、CS− 由約 49% 變 37.5%；MK801 組 CS+ 37.5% → 31%、CS− 38.5% → 18%。**兩組都是把 CS− 壓下去，不是把 CS+ 拉高**；MK801 甚至把 CS+ 也壓低了一些。論文的措辭「restoring the preferential activation of engram cells by the CS+ odor」在方向上成立，但「restore」容易讓人以為 CS+ 被拉回年輕的水準。

#### 3.5 篩選：*klg* 要在哪些細胞裡才撐得住長期記憶

13 條驅動品系各自敲低 *klg*（圖 3A，N ＝ 5–19），**5 條顯著降低 24 小時記憶**：Eaat1-GAL4（星形膠）`*`、Alrm（星形膠）`*`、TH（多巴胺）`**`、MB060B（PPL1）`**`、vGlut1（麩胺酸）`***`。不顯著的 8 條包括三條蕈狀體品系（OK107、c309、MB247）、投射神經元（GH146）、皮質膠（NP2222）、PAM（R58E02）與 DAL（G0431）。

三點要記下來。**其一，正文寫「在橢球體（ellipsoid bodies）與蕈狀體敲低沒有影響」，而圖 3A 的對照表把 Feb170 標為「Central Complex（中央複合體）」**——橢球體是中央複合體的一部分，兩者不等值（見 [[e-ellipsoid-body]]）。**其二，PAM 不中、PPL1 中**，這與本庫既有的「PPL1 管懲罰與記憶的負向調控」一致。**其三，圖 3A 的圖說沒有寫用哪一種統計檢定**（只寫星號的意義與 N），而這是一張 13 組兩兩比較的篩選圖。

**麩胺酸的直接量測**（iGluSnFR 表現在 MB060B 標到的 PPL1，ROI 在 α2α′2）：年輕果蠅訓練後 3 小時螢光由約 740 降到約 490（`****`），餵 UCPH-101 則回到約 735（`****`）；老果蠅三組都在約 1,000–1,110，兩個比較都是 NS（圖 3C）。**兩個年齡畫在不同的縱軸尺度上（1,500 與 2,000），所以不能直接比較兩者的絕對高度**，只能比各自的三組關係。年輕果蠅餵 UCPH-101 之後，24 小時 PI 由約 31.5 降到約 21.5（`**`），AI 的 CS− 由約 −11 升到約 ＋10（圖 3D）。

#### 3.6 PPL1 的活動：兩種讀數，一致的方向

**螢光素酶（圖 4A、4B）。** Lola 啟動子驅動的 luciferase 在自由活動的果蠅身上每 16 分鐘讀一次，共 20 小時。老年間隔訓練組明顯高於其他三組；圖說寫「星號表示老年受訓與年輕受訓之間的差異」。**本庫逐點對出的顯著時點是訓練後 4、5、6、8、12 小時（`*`、`*`、`**`、`**`、`*`），而正文寫的是「3 到 6 小時之間」**（見「問題與限制」第 3 條）。3–6 小時的平均值：年輕未訓練／配對／不配對約 1.02／1.04／1.00，老年約 1.05／1.15／1.10（圖 4B）。**老年不配對組的 1.10 沒有與任何一組做比較**——它落在老年受訓（1.15）與老年未訓練（1.05）之間，如果它與老年受訓沒有差異，「這個升高是聯結學習造成的」就會被削弱。

餵利魯唑或美金剛都把老年組壓回年輕的水準（圖 4C）。

**鈣成像（圖 4D、4E）。** 訓練後 3 小時，老年受訓組在 < 0.05 Hz 的功率約 3.2，是全圖最高；年輕受訓約 0.2，年輕未訓練約 0.55，老年未訓練約 0.75。MK801 把老年組壓到約 0.25；UCPH-101 在年輕果蠅身上把功率推到約 1.45（`**`）。**在老果蠅身上 UCPH-101 反而把功率降到約 1.4**，作者推測是麩胺酸過量造成毒性（引 ref 29），這是一個事後的解釋，沒有獨立驗證。

磷酸化 S6 的免疫染色（S3B–S3E 圖，本庫只有圖說）支持同一方向：間隔訓練增加老年果蠅 TH 陽性細胞中 phospho-S6 的數目，集中訓練不會，膠細胞過表現 *eaat1* 可以壓下去。

#### 3.7 雙向操作與 NMDA 受體

**DREADD（圖 5A、5B）。** 訓練後活化抑制型 hM4Di：年輕無變化（PI 約 27 → 25.5，未標顯著），老年由約 10.5 升到約 23（`*`），且 AI 恢復專一（CS+ 約 29、CS− 約 −11、IAA 約 −1）。訓練後活化刺激型 hM1Dq：年輕 PI 由約 24 降到約 13.5（`**`）、AI 轉為 CS+ 約 24／CS− 約 34／IAA 約 42（三者之間未標顯著），老年無變化。**兩個方向的「無變化」都落在預期的飽和端**，作者稱之為 occlusion。

**圖 5A 右邊有一個論文沒有討論的數字：老年未投藥組對新奇氣味 IAA 的躲避約 36，高於對 CS+ 的約 14。** 若類化只是「CS+ 的記憶擴散出去」，新奇氣味的分數不應該超過 CS+。**而這一次論文自己標了顯著**（CS+ ↔ IAA `*`）：圖上明寫新奇氣味的躲避高於 CS+，正文沒有提。

**NMDA 受體（圖 5C–5F）。** 在 MB060B 敲低 NR1：年輕 PI 約 32.5 → 39（NS），老年約 17 → 36（`****`），類化消失。過表現野生型 NR1 在年輕果蠅身上沒有作用，而過表現去除 Mg^2+^ 阻斷的 **NR1^N631Q^** 則讓年輕果蠅 PI 由約 32 降到約 17.5（`*`）、CS+ 與 CS− 的差異消失。作者由此主張老化要同時滿足兩個條件（麩胺酸變多、Mg^2+^ 阻斷被解除），並且實測了血淋巴陽離子濃度，**沒有看到 Mg^2+^ 隨老化下降**（S4B 圖），所以解除阻斷的機制改推給「PPL1 本身去極化增加」——**這一步是推論，本篇沒有測過 PPL1 的膜電位**。

#### 3.8 記憶痕跡細胞上的 Dop2R，與 MBON-α2sc 的讀出

四種多巴胺受體各自在 `kayak-GAL4` 細胞裡敲低（圖 6A、6B、S5A、S5B）。**年輕果蠅**：敲低 Dop1R1、Dop1R2、Dop2R 都讓 PI 下降（例如 Dop2R 由約 38 降到約 14，`****`），DopEcR 無影響。**老年果蠅**：只有 Dop2R 讓 PI 回升（約 4 → 14，`*`）並讓類化消失（CS− 由約 ＋10 回到約 −7，`****`）。藥理驗證：訓練後餵 5 µM 舒必利，老果蠅的 CS− 由約 ＋11 變成約 −14（`***`，圖 6C）。

**兩點是本頁的補充。** 其一，**Dop2R 敲低把老年 PI 救到約 14，而同一張圖上被敲低的年輕果蠅也是約 14**；年輕對照是約 38。所以這不是「回到年輕」，而是「兩個年齡都落到同一個被削弱的水準」（見「問題與限制」第 5 條）。其二，圖 6B 的年輕 hs＋ 組（敲低 Dop1R1）CS− 躲避由約 3.5 升到約 21、顯著等級由 `****` 降到 `**`，而正文寫「敲低其他受體對年輕與老年的類化都沒有影響」——**圖上年輕這一側其實有相當幅度的移動**，只是 CS+ 與 CS− 仍可區分。

**MBON-α2sc（圖 7）。** 這一型 MBON 是長期記憶提取所需（本篇引 refs 33、34；庫內見 [[e-mbon-alpha2sc]]）。未訓練時兩個氣味的鈣反應相當（兩個年齡都是，log~10~ 比值約 −0.02 與 −0.09）。訓練後 24 小時，年輕果蠅對 CS+ 的反應明顯大於 CS−（log~10~ 約 ＋0.26），老果蠅的差距較小（約 ＋0.14），兩者相差顯著（`*`）。餵美金剛、3IY 或 CNO（抑制型 DREADD）都讓老果蠅的比值回升。

**本庫把 log 值換算回倍率**：年輕訓練後 CS+ 約是 CS− 的 **1.8 倍**，老年約 **1.38 倍**（10^0.26^、10^0.14^）。**老果蠅的差別是被壓縮，不是被抹平**——牠的 MBON 仍然分得出兩個氣味，而牠的行為分數已經分不出。論文沒有討論這個落差。另外，圖 7A 上排的原始曲線顯示：未訓練果蠅對兩個氣味的峰值都約 20% ΔF/F，年輕訓練後 CS+ 約 92%、CS− 約 48%；**訓練讓絕對反應幅度上升約四倍，論文只分析比值、完全沒有討論這件事**（※ 推論：未訓練與受訓是不同批果蠅、不同製備，絕對幅度的跨組比較不可靠，這可能正是作者選用比值的原因——方法節寫的理由是避免基線小時百分比不穩，沒有提到跨組可比性）。

### 四、討論

**作者的主張，逐條評價。**

1. **「AMI 的一個主要成分是類化」** — 證據最強的一條。它同時有細胞層面（圖 1E）、行為層面（圖 2A）與下游讀出（圖 7A）三個獨立讀數，方向一致，而且有控制訓練排除「老果蠅整體變怕」。**但「主要成分」是一個份量判斷，本篇沒有做分解**：老果蠅的 PI 低了多少、其中多少可歸給類化，論文沒有估計。
2. **「記憶痕跡細胞位在氣味反應 KC 的下游」** — 這是作者用來解釋「老果蠅分得出氣味卻類化」的框架，依據有三項：痕跡細胞數目沒有隨類化增加、老果蠅能形成短期記憶與正常 ARM、以及 ref 12 說痕跡細胞是 α/β 型 KC 而氣味反應 KC 不限於這一型。**三項都是間接的**，本篇沒有任何一筆資料直接顯示痕跡細胞接在氣味 KC 下游。
3. **「老化造成的是連結的非專一性增加」** — 作者引 ref 41（Gupta et al. 2016，老化使突觸活性區變大）當旁證。**本篇沒有量過任何突觸。**
4. **「D2 型而非 D1 型受體負責」** — 行為上成立（只有 Dop2R 的敲低與拮抗劑有效）。但**年輕果蠅敲低 Dop1R1、Dop1R2、Dop2R 三者都會損害 LTM**，所以「D2 專一」只在「救援老年類化」這個方向上成立，不能寫成「只有 D2 參與記憶」。
5. **「這條路徑可能在哺乳類保守」** — 討論節最後一段引了十餘筆人與齧齒類文獻（refs 3–6、52–57，另加回顧 1）。這是展望，不是本篇的資料。

**與本庫既有來源的關係。**

- **PPL1 在訓練後的負向作用**：本篇是庫內第三筆（前兩筆見「為什麼重要」）。三筆用的手段不同（阻斷輸出、活化、化學遺傳抑制），時間窗不同（提取、測驗、鞏固），但方向一致。
- **多巴胺受體的分類**：[[s-kaldun-2025-dop1r2-memory-phases]] 整理過四種受體的分類（Dop1R1、Dop1R2、DopEcR 為第 1 類，Dop2R 為第 2 類）。本篇是庫內第一篇把 **Dop2R** 放在因果鏈上的來源。
- **麩胺酸與膠細胞**：庫內沒有第二篇處理膠細胞的來源，所以這一段目前是孤證（不開新主題，依規則留在本頁）。
- **氣味類化**：見 [[c-odor-generalization]]。本篇與庫內既有四筆的差別在於「不看相似度」，已寫進該頁的陷阱。

### 五、問題與限制

1. **記憶痕跡細胞沒有被鑑定到細胞型。** 本篇只給位置（蕈狀體蕈傘背側）與標記（`kayak-GAL4` ＋ GAL80^ts^）。「它們是 α/β 型 KC」來自 ref 12，不是本篇的資料；本篇沒有做共標記。所有「Dop2R 在記憶痕跡細胞上」的結論，涵蓋的是這條品系在升溫期間標到的全部細胞。？待查：`kayak-GAL4` 在訓練後標到的細胞與 KC 標記的共定位比例。
2. **PPL1 這一側全部用 MB060B，而它標到四型 PPL1。** 本篇自己寫出這四型，但所有因果結論都停在「PPL1 這一群」，不能歸給任何一型。成像的 ROI 畫在 α2α′2，所以活動資料偏向其中一型；**而方法節寫「垂直葉的 ROI 對應 MB1 與 MP1 多巴胺神經元」的訊號，MP1 是 PPL1-γ1pedc 的舊名**（見 [[e-mb504b]] 的舊名對照），不在本篇列出的四型之內 —— ⚠️ 論文自身不一致（方法節與圖說、討論節三處對不上）。
3. ⚠️ **正文的時間窗比圖窄。** 正文與摘要寫 PPL1 活動「在訓練後 3 到 6 小時之間」升高，而圖 4A 的顯著時點是 4、5、6、8、12 小時。3–6 小時是圖 4B 的平均窗，不是圖 4A 的結果。引用時不要寫成「只在 3–6 小時」。
4. **老年不配對控制組在圖 4B 沒有被比較。** 它的值（約 1.10）介於老年受訓（1.15）與老年未訓練（1.05）之間，而「PPL1 的升高是聯結學習造成的」這個說法需要它顯著低於受訓組。論文沒有報告這個比較。
5. **「救回來」不等於「回到年輕」。** Dop2R 敲低把老年 PI 救到約 14，同一張圖上被敲低的年輕果蠅也是約 14，而年輕對照是約 38（圖 6A）。抑制型 DREADD 那一組（圖 5A）老年由約 10.5 升到約 23，年輕對照約 27，比較接近。**兩組救援的終點不一致，論文沒有討論**；而兩組的老果蠅連養法與基因型都不同（見第 10 條），所以這個落差不必然是機制上的差別。
6. **三張 MBON 圖的年輕基線相差 2.4 倍。** log~10~(CS+/CS−) 的「年輕未投藥」在圖 7B、7C、7D 分別是 0.45、0.24、0.19，而這三組理應是同一種動物、同一個讀數。跨圖比較無效，每張圖只能在自己的四根柱之間比。論文沒有說明這個差異。
7. **陰性結論多，而沒有檢定力分析。** 類化的判準是「CS+ 與 CS− 沒有顯著差異」，行為實驗每組 N 多為 5–7。沒有檢定力分析，也沒有效應量下界，所以「沒有差別」與「差別小到驗不出來」分不開（已 grep 全文，零命中）。
8. **多巴胺本身從頭到尾沒有被量過。** 鏈條上「PPL1 活動升高 → 多巴胺釋放增加 → Dop2R 活化增加」的中間一段只有受體操作，沒有多巴胺感測器（例如 GRAB-DA）的資料。
9. **性別沒有分開報告。** 方法節只寫養蠅時「每管約 100 隻、雌雄混合」，行為與成像都沒有說明用的是哪一性別或比例。本庫既有的 [[s-yan-2026-pam-dpm-sleep-ltm]] 正是因為行為與睡眠分別用混合性別與單一雌蠅而被本庫記下一條限制，本篇連這個資訊都沒有。
10. **兩套老化協定，而分界不是「行為對成像」。** 方法節（`.cache/matsuno2026/plain.txt` 第 515–517 行）寫的是：**帶 `Tub-GAL80ts` 的品系一律 18 °C 養 40 天**（為了壓住背景 `kayak` 表現），不帶的養 25 °C 23–25 天。所以圖 6 的四種受體 RNAi 行為實驗用的也是 18 °C／40 天的老果蠅，和圖 2、圖 5 的 25 °C／23–25 天不是同一批。作者以 S1B 圖驗證兩種協定都出現類化，**但那張圖本庫未取得**，而且「都出現類化」不等於「生理狀態相同」。**這一條直接牽動第 5 條**：圖 5A 與圖 6A 的兩組救援終點不一致（約 23 對約 14），而兩組的老化方式與基因型都不同，這是最直接的候選解釋，論文沒有討論。
11. **（本頁稽核）正文寫敲低 Dop1R1 對年輕的類化沒有影響，而圖 6B 上年輕 hs＋ 組的 CS− 躲避由約 3.5 升到約 21。** CS+ 與 CS− 仍可區分（`**`），所以「沒有產生類化」的結論站得住，但「沒有影響」過強。這一條與第 3 條同型：**正文的敘述比圖上的內容窄或鬆，兩次都發生在支持主結論的方向上。**
12. **（本頁稽核）老果蠅對新奇氣味的躲避高於對 CS+ 的躲避，而論文自己標了顯著卻沒有討論。** 最清楚的一處是圖 5A 的老年 −CNO 組：CS+ 約 14、IAA 約 36，圖上以 `*` 連起這兩根柱。這與「CS+ 的記憶擴散到別的氣味」這個說法不完全相容——擴散出去的量不該超過源頭。可能的解讀（※ 推論，本篇無資料可判）：CS+ 的分數同時受到「學到的躲避」與「熟悉度降低躲避」兩個相反成分影響，而新奇氣味只有前者。

13. ⚠️ **正文宣稱的一個顯著性在圖上找不到。** 第 402–403 行寫年輕果蠅訓練後 α2sc-MBON 對 CS+ 的反應「significantly higher」於 CS− 與新奇氣味，引的是「Figs 7A and S6」；圖 7A 下排只有一條 `*`，連的是年輕訓練與老年訓練。那個比較可能在 S6 圖裡（**本庫未取得**），但本頁不能用圖 7A 支持它。
14. ⚠️ **受體 RNAi 的升溫溫度有兩個值**（結果節 30 ℃、圖說指向圖 1A 的 32 °C），見方法節的註。差 2 °C 會改變 GAL80^ts^ 的解除程度，也就是敲低效率；而本篇沒有驗證任何一條 RNAi 的敲低效率。

### 六、未來

**論文自陳的方向。** 作者提出但沒有做的三件事：記憶痕跡細胞與氣味反應 KC 之間的連結如何因老化而非專一化增加（需要突觸層級的量測）；Dop2R 活化如何改變痕跡細胞的可塑性（作者只說「我們不確定」）；以及這條路徑在哺乳類是否保守。

**本庫關注的後續。** 本篇留下的開口有三個落在庫內既有的線上。**第一，PPL1 在鞏固期的活動形狀。** 本篇量到的是 < 0.05 Hz 的鈣振盪功率，而 [[s-gkanias-2022-incentive-circuit]] 與 [[s-bennett-2021-rpe-model]] 兩個模型都把 DAN 的活動當成純量，沒有頻率維度；[[syn-contradictions]] 的空缺 3.40（DAN 族群活動的主成分結構沒有人在果蠅身上報告過）正是這一類問題。**第二，MBON-α2sc 的比值被壓縮多少才足以毀掉行為。** 本篇給了 1.8 倍 → 1.38 倍這一組對照，而 [[e-mbon-alpha2sc]] 目前沒有任何「反應差多少對應行為差多少」的刻度。**第三，Dop2R。** 庫內談多巴胺受體的頁面（[[e-dopamine-receptor]]、[[s-kaldun-2025-dop1r2-memory-phases]]、[[s-handler-2019-dopamine-receptor-timing]]）全部集中在第 1 類受體的時間規則上，第 2 類受體只被列進分類表。本篇是第一筆讓它承擔功能的來源。

**尚未被回答的。** 老化讓「哪些輸入可以連到記憶痕跡細胞」變寬，這個說法需要的關鍵實驗——在同一隻老果蠅身上同時量氣味反應 KC 與記憶痕跡細胞的連結——本篇沒有做，庫內也沒有任何來源做過（見 [[syn-contradictions]] 新增的空缺 3.43）。

---

## 圖

> 本篇為 CC BY 開放取用，七張主圖全部整張重製（論文的主圖各自是一張完整的點陣圖，沒有分格被裁掉）。**圖上的數值一律是本庫從圖判讀的，誤差約 ±2 個單位（AI、PI）或 ±0.02（log~10~ 比值）**；原始資料在 S1 Data 試算表裡，本庫未取得。補充圖 S1–S7 本庫未取得，本節只在必要處引用它們的圖說文字。

### 圖 1：記憶痕跡細胞在老果蠅身上照常形成，卻被不對的氣味叫醒

![Figure 1：記憶痕跡細胞的標記、再活化與光遺傳驗證](../../assets/matsuno2026-fig1.jpg)

<small>圖片出處：Matsuno M, Uemura N, Miyashita T, et al. *PLoS Biology* 24(4):e3003752 (2026)，Figure 1。© 2026 Matsuno et al.，CC BY 授權，整張重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13065333/)。</small>

> **原圖說（Figure 1）：** Functional memory engrams are formed in aged flies but are activated by inappropriate odors. A) mCD8-GFP was expressed under control of the *Drosophila* c-Fos (*kayak*) promoter to visualize putative engram cells. GFP signals from background *kayak* expression were inhibited using GAL80ts and raising flies at permissive temperature (18 °C). 10× spaced training was performed at 32 °C to release GAL80ts repression and allow training-dependent *kayak* to induce GFP expression. B) Putative engram cells were identified as GFP (cFos) signals in the indicated mushroom body cell body region dorsal to the calyx 24 hours after spaced training of UAS-mCD8-GFP; kayak-Gal4/Tubp-Gal80ts flies. pERK signals observed after odor exposure 24 hours after training were used to identify cells activated during memory recall tests. C) Putative engram cells (mCD8-GFP signals) were observed after spaced training in young and aged flies (compare panels a and j to panels d, m, g, and p). pERK signals were observed after exposing flies to odors during memory recall tests 24 hours after training. In young flies, pERK signals after CS+ exposure overlapped significantly with GFP signals when compared to signals after CS− exposure. In aged flies, the overlap between pERK and GFP signals was similar after CS+ and CS− exposure. D) Quantification of putative engram cells in naïve and trained, young and aged flies. N = 7–18, \*\*\* indicates P < 0.001. E) Quantification of engram cell reactivation data. N = 6–10, \*\*\* indicates P < 0.001. F) Schematic for optogenetic reactivation of engram cells. Channelrhodopsin-YFP (ChR2-YFP) was expressed in putative engram cells using the same strategy of expressing GFP shown in (A). Twenty-four hours after spaced training, flies were tested for their preference of blue light (which activates channelrhodopsin) vs. green light. G) Color preferences of indicated flies. Positive color preference scores indicate that flies preferentially chose blue light over green light, while negative scores indicate that flies preferentially chose green light. N = 11–14, \*\*\*\* indicates P < 0.0001. Data in all bar graphs in this manuscript represent means ± SEMs. The data underlying this figure are available in S1 Data.

**圖說中譯：** 有功能的記憶痕跡在老果蠅身上照常形成，卻被不恰當的氣味活化。(A) 以果蠅 c-Fos（*kayak*）啟動子驅動 mCD8-GFP，顯示可能的記憶痕跡細胞。以 GAL80^ts^ 並把果蠅養在允許溫度（18 °C）壓住背景 *kayak* 表現造成的 GFP 訊號。在 32 °C 做 10 輪間隔訓練，解除 GAL80^ts^ 的壓制，讓訓練依賴的 *kayak* 誘導 GFP 表現。(B) 可能的記憶痕跡細胞定義為：間隔訓練後 24 小時，`UAS-mCD8-GFP; kayak-Gal4/Tubp-Gal80ts` 果蠅腦中、蕈傘背側所指區域的 GFP（cFos）訊號。訓練後 24 小時暴露氣味所產生的 pERK 訊號，用來辨識在記憶提取測驗中被活化的細胞。(C) 年輕與年老果蠅在間隔訓練後都觀察到可能的記憶痕跡細胞（比較 a、j 與 d、m、g、p）。訓練後 24 小時的記憶提取測驗中暴露氣味後可見 pERK 訊號。年輕果蠅暴露 CS+ 後的 pERK 訊號與 GFP 訊號的重疊顯著高於暴露 CS− 後。老果蠅暴露 CS+ 與 CS− 後，pERK 與 GFP 的重疊相近。(D) 年輕與年老、未訓練與受訓果蠅中可能的記憶痕跡細胞數定量。N ＝ 7–18，\*\*\* 表示 P < 0.001。(E) 記憶痕跡細胞再活化的定量。N ＝ 6–10，\*\*\* 表示 P < 0.001。(F) 記憶痕跡細胞光遺傳再活化的示意圖。以與 (A) 相同的策略在可能的記憶痕跡細胞中表現 ChR2-YFP。間隔訓練後 24 小時，測驗果蠅對藍光（活化通道視紫質）與綠光的偏好。(G) 各基因型的顏色偏好。正值表示果蠅偏好藍光，負值表示偏好綠光。N ＝ 11–14，\*\*\*\* 表示 P < 0.0001。本文所有長條圖的資料皆為平均值 ± SEM。本圖的底層資料見 S1 Data。

**解讀：**

**這張圖真正該看的是 D 與 E 的對比，而不是 C 的影像。** D 說「數目一樣多」，E 說「叫醒的鑰匙不一樣」——**全篇的論證建立在這兩格同時成立**。若只有 E，可以解釋成老果蠅的痕跡細胞本來就比較多、所以隨便一個氣味都碰得到幾顆；D 排除了這一點（訓練後約 15 對約 14.5）。

**D 格有一個論文沒有並列的數字：老果蠅的未訓練底線是年輕的兩倍多**（約 6 對約 2.5）。也就是說，`kayak`（c-Fos）在老果蠅腦中本來就比較活躍。這件事與本篇的主結論方向一致（老腦的活動比較浮濫），但論文一次都沒有提到它；而它同時是一個方法上的隱憂——訓練後的 15 顆裡有多少是訓練造成的、有多少是背景，兩個年齡的分母不同。**※ 推論：若以「訓練後減未訓練」計算訓練誘發的增量，年輕約 12.5 顆、老年約 8.5 顆，老果蠅反而少三分之一**；論文用的是訓練後的絕對數，兩種算法會給出不同的故事。這是本頁依 D 格數值做的計算，論文沒有做。

**G 格是全篇最強的一筆，而它的強度來自對照的擺法。** 三組對照（未訓練 −ATR、未訓練 ＋ATR、受訓 −ATR）分別排除了「光本身」「ATR 本身」「訓練本身」，只有「受訓 ＋ATR」轉為負值。**兩個年齡都做了同一套四組**，所以「老果蠅的痕跡細胞也裝著嫌惡內容」這個結論不依賴年齡間的比較。可注意的是老果蠅受訓 −ATR 組已經掉到約 ＋10（年輕是約 ＋31），論文沒有解釋這個偏移。

**⚠️ 圖說與圖不一致（小）：** D 格的圖說只寫「\*\*\* 表示 P < 0.001」，而圖上年輕那一對標的是 \*\*\*\*。

**視覺陷阱：** C 格的 a–i 是年輕、j–r 是老年，兩組各自有自己的影像增益，**不能用綠色或洋紅的亮度比較兩個年齡**；能比的是同一組內 CS+ 列與 CS− 列的重疊（白箭頭）。

### 圖 2：行為上的類化，以及麩胺酸這一側的雙向操作

![Figure 2：類化的行為量測、膠細胞 Eaat1 敲低、NMDA 拮抗劑救援](../../assets/matsuno2026-fig2.jpg)

<small>圖片出處：Matsuno M, Uemura N, Miyashita T, et al. *PLoS Biology* 24(4):e3003752 (2026)，Figure 2。© 2026 Matsuno et al.，CC BY 授權，整張重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13065333/)。</small>

> **原圖說（Figure 2）：** Long-term memory impairments in aged flies are associated with memory generalization and non-specific activation of engram cells. A) Avoidance of the CS+, CS−, and a novel odor, IAA, 24 hours after spaced training in young and aged flies. Positive avoidance scores indicate that more flies chose air over the odor while negative avoidance scores indicate that flies chose the odor over air. Spaced training (paired training) induced significant avoidance of the CS+ odor, approach toward the CS− odor, and no change in the response to a novel odor in young flies (N = 6–15). Control training included training in the absence of shocks (odor only, N = 6–8) and training where shocks were unpaired with either odor (unpaired training, N = 8–10). In aged animals, paired training resulted in a significant avoidance of the CS+, but also a significant avoidance of the novel odor compared to odor only and unpaired controls. Aged animals also had a tendency to avoid rather than approach the CS−. \*, \*\*, \*\*\*, and \*\*\*\* indicate P < 0.05, 0.01, 0.001, and 0.0001. B) Acute inhibition of Eaat1 induces memory generalization behaviors in young flies. Twenty-four hours after spaced training, control flies (−RU UAS-eaat1 RNAi/+, +RU UAS-eaat1 RNAi/+, and −RU UAS-eaat1 RNAi/+; glialGS/+) avoided the CS+ odor, but not the CS− odor. Inhibition of Eaat1 expression (+RU UAS-eaat1 RNAi/+; glialGS/+) caused flies to avoid both the CS+ and CS− odors. N = 6 for each condition. C, D) Memantine (C) or MK801 (D) feeding after spaced training reduces avoidance of the CS− odor and memory generalization in aged flies. N = 6–7. E, F) Feeding aged flies memantine (E) or MK801 (F) after spaced training reduces reactivation of engram cells by the CS− odor, resulting in significant differences between CS+ and CS− dependent engram reactivation. N = 5–6. The data underlying this figure are available in S1 Data.

**圖說中譯：** 老果蠅的長期記憶缺陷伴隨記憶類化與記憶痕跡細胞的非專一活化。(A) 年輕與年老果蠅在間隔訓練後 24 小時，對 CS+、CS− 與新奇氣味 IAA 的躲避。正值表示較多果蠅選擇空氣而非氣味，負值表示果蠅選擇氣味而非空氣。年輕果蠅經間隔訓練（配對訓練）後顯著躲避 CS+、趨近 CS−、對新奇氣味的反應不變（N ＝ 6–15）。對照訓練包括不給電擊的訓練（只給氣味，N ＝ 6–8）與電擊和兩個氣味都不配對的訓練（不配對訓練，N ＝ 8–10）。年老動物經配對訓練後顯著躲避 CS+，但與只給氣味和不配對兩組對照相比，也顯著躲避新奇氣味。年老動物對 CS− 也有躲避而非趨近的傾向。\* 至 \*\*\*\* 表示 P < 0.05、0.01、0.001、0.0001。(B) 急性抑制 Eaat1 在年輕果蠅身上誘發記憶類化行為。間隔訓練後 24 小時，三組對照果蠅躲避 CS+ 但不躲避 CS−。抑制 Eaat1 表現使果蠅同時躲避 CS+ 與 CS−。各組 N ＝ 6。(C、D) 間隔訓練後餵食美金剛 (C) 或 MK801 (D)，降低老果蠅對 CS− 的躲避與記憶類化。N ＝ 6–7。(E、F) 間隔訓練後餵老果蠅美金剛 (E) 或 MK801 (F)，降低 CS− 對記憶痕跡細胞的再活化，使 CS+ 與 CS− 造成的再活化出現顯著差異。N ＝ 5–6。本圖的底層資料見 S1 Data。

**解讀：**

**A 格是全篇的方法核心：換一個讀數，就把兩種「分數低」分開了。** 要看懂它得先注意縱軸不是 PI 而是 AI——每一根柱子只牽涉一個氣味。年輕組的三根柱（約 ＋24、−12、＋1）剛好示範了三種狀態：躲、趨近、無感。**CS− 變成趨近這件事本身不是本篇的發現**（作者引 refs 18、19），但它在這裡很有用：它讓「老果蠅的 CS− 由負轉正」成為一個有方向的變化，而不只是「差異消失」。

**本庫逐一對出的四條長括號（老年 panel）顯示一件論文沒有寫的事。** 括號的左右端分別是：CS+ vs 只給氣味組 odor1（`*`）、CS+ vs 不配對組 odor1（`****`）、配對組新奇 vs 只給氣味組新奇（`****`）、配對組新奇 vs 不配對組新奇（`****`）。**四條裡三條是 `****`，唯一的 `*` 是 CS+ 與「只給氣味」組的比較。** 圖說寫「對 CS+ 有顯著躲避，但對新奇氣味也有顯著躲避」，讀起來像 CS+ 是主效應、新奇是附帶；但 CS+ 這一側兩個對照一強一弱，新奇那一側兩個都是最強級，圖上分不出主次。要注意 CS+ 這一側仍有一個 `****`（對不配對組），所以**不能反過來說新奇氣味的效應比 CS+ 強**。

**B 格的四組要看清楚是哪四組。** 三組對照分別是「不加 RU 的 UAS 單獨」「加 RU 的 UAS 單獨」「不加 RU 的 UAS × 驅動品系」，第四組才是實驗組。**這是 GeneSwitch 系統的完整對照（藥物本身、轉基因本身、驅動品系本身都排除了）**，比本篇其他圖的對照嚴謹；可惜只有這一組做到這個規格。注意第三組（−RU、有驅動品系）的 CS+ 約 47、CS− 約 −28，兩端都比另外兩組對照更極端，論文沒有討論。

**C 到 F 的「救援」方向要寫清楚。** 四格的共同模式是 **CS− 被壓下去**，不是 CS+ 被拉上來（E 格美金剛：CS+ 57% → 65%、CS− 49% → 37.5%；F 格 MK801：CS+ 37.5% → 31%、CS− 38.5% → 18%）。**F 格的 CS+ 其實也降了**。圖說的用語「resulting in significant differences between CS+ and CS− dependent engram reactivation」準確，正文裡「restoring the preferential activation by the CS+」則容易被讀成 CS+ 回升。

**視覺陷阱：** E 格與 F 格的縱軸上限不同（80% 與 60%），而且兩組的絕對再活化比例差很多（約 50% 對約 38%），**不能把美金剛組與 MK801 組並排比大小**。

### 圖 3：篩選 *klg* 的作用細胞，以及麩胺酸的直接量測

![Figure 3：klg 敲低篩選、iGluSnFR 麩胺酸成像、UCPH-101 的行為效果](../../assets/matsuno2026-fig3.jpg)

<small>圖片出處：Matsuno M, Uemura N, Miyashita T, et al. *PLoS Biology* 24(4):e3003752 (2026)，Figure 3。© 2026 Matsuno et al.，CC BY 授權，整張重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13065333/)。</small>

> **原圖說（Figure 3）：** Suppression of Klg in astrocytes, dopaminergic neurons, and glutamatergic neurons inhibits long-term memory. A) *klg* was knocked down (klgRNAi) in indicated cell types using indicated drivers. Drivers/cell types where *klg* knockdown significantly inhibited LTM are shown in blue. N = 5–19. \*, \*\*, \*\*\*, and \*\*\*\* indicate P < 0.05, 0.01, 0.001, and 0.0001. B) Representative images of glutamate sensor (iGlusnFR) fluorescence in young and old flies under different conditions. The glutamate sensor, iGlusnFR, was expressed in PPL1 neurons from the MB060B driver and ROIs (green and red circles) were chosen at the α2α′2 compartments of the mushroom bodies. In young flies, glutamate signals were reduced 3 hours after spaced training compared to naïve animals. This reduction was not observed when young flies were fed the EAAT1 blocker, UCPH-101. Reductions in glutamate concentrations 3 hours after spaced training were not observed in aged flies. C) Quantification of the data shown in B). N = 20–42 for young flies, and N = 15 for old flies. D) Pharmacological inhibition of EAAT1 activity impairs LTM and induces memory generalization in young flies. Young flies were fed UCPH-101 after spaced training and tested for LTM (right panel) or tested for avoidance of the CS+ and CS− odors at 24 hours (left panel). In the left panel, no significant differences in avoidance of the CS+ and CS− odors were found in flies fed UCPH-101. Right panel, N = 8, Left panel, N = 5–6. The data underlying this figure are available in S1 Data.

**圖說中譯：** 在星形膠細胞、多巴胺神經元與麩胺酸神經元抑制 Klg 會損害長期記憶。(A) 以所示驅動品系在所示細胞型敲低 *klg*。敲低 *klg* 顯著抑制長期記憶的驅動品系／細胞型以藍色標示。N ＝ 5–19。\* 至 \*\*\*\* 表示 P < 0.05、0.01、0.001、0.0001。(B) 不同條件下年輕與年老果蠅麩胺酸感測器（iGluSnFR）螢光的代表性影像。以 MB060B 驅動品系在 PPL1 神經元表現 iGluSnFR，ROI（綠色與紅色圓圈）取在蕈狀體的 α2α′2 區室。年輕果蠅在間隔訓練後 3 小時的麩胺酸訊號比未訓練動物降低。年輕果蠅餵食 EAAT1 阻斷劑 UCPH-101 時則看不到這個降低。年老果蠅在間隔訓練後 3 小時沒有觀察到麩胺酸濃度的降低。(C) (B) 的資料定量。年輕 N ＝ 20–42，年老 N ＝ 15。(D) 藥理抑制 EAAT1 活性損害年輕果蠅的長期記憶並誘發記憶類化。年輕果蠅在間隔訓練後餵食 UCPH-101，測長期記憶（右）或在 24 小時測對 CS+ 與 CS− 的躲避（左）。左圖中，餵 UCPH-101 的果蠅對 CS+ 與 CS− 的躲避沒有顯著差異。右圖 N ＝ 8，左圖 N ＝ 5–6。本圖的底層資料見 S1 Data。

**解讀：**

**A 格這張篩選圖要連對照表一起讀，而且要自己數。** 表格列了 13 種細胞型，圖上有 5 組標了星號（Eaat1、Alrm、TH、MB060B、vGlut1），藍色字的也正好是這 5 列——**計數一致**。真正的資訊在不中的那 8 列：三條蕈狀體品系（OK107、c309、MB247）全部不中，皮質膠（NP2222）不中，PAM（R58E02）不中，DAL（G0431）不中。**「蕈狀體不中」這一點值得停下來**：本篇後面主張記憶痕跡細胞在蕈狀體蕈傘背側，而三條蕈狀體驅動品系敲低 *klg* 都沒影響——這與作者的模型相容（Klg 是負責神經元與膠細胞溝通的分子，作用在上游），但它也表示這張篩選圖完全沒有碰到本篇最後一段（痕跡細胞上的 Dop2R）。

**這張圖的統計沒有交代。** 圖說只寫星號的意義與 N，**沒有寫用哪一種檢定**，而這是 13 組各自與自己對照比較的篩選。本庫無法判斷是否做了多重比較校正（方法節的統計段只給一般原則）。

**正文與圖的用語對不上一處：** 正文寫「在橢球體與蕈狀體敲低 *klg* 沒有顯著影響」，而 A 格的對照表把 Feb170 標為「Central Complex（中央複合體）」。橢球體只是中央複合體的一部分（見 [[e-ellipsoid-body]]），Feb170 實際標到什麼，本篇沒有給影像。

**C 格的視覺陷阱很直接：兩個年齡的縱軸上限不同（1,500 與 2,000）。** 老果蠅三組都在 1,000 附近、年輕未訓練約 740，看起來老果蠅的基礎麩胺酸比較高，但 **iGluSnFR 的絕對螢光值跨組不可比**（表現量、光路、增益都會影響），而且兩圖尺度不同會放大這個錯覺。能讀的只有各自組內的三組關係：年輕「降下去、被藥擋住」，老年「三組都一樣」。

**D 格補上了因果方向，但它的 AI 那一半沒有星號。** 右圖的 PI 由約 31.5 降到約 21.5（`**`），左圖投藥組的 CS+ 約 25、CS− 約 10 之間沒有標顯著。**「沒有顯著差異」在這裡被當成「類化」的證據**（圖說明寫 no significant differences），而每組 N ＝ 5–6——這是本篇反覆出現的推論型態，見「問題與限制」第 7 條。

### 圖 4：PPL1 的活動在老果蠅訓練後升高

![Figure 4：螢光素酶時間曲線、3–6 小時定量、藥物效果、鈣振盪功率譜](../../assets/matsuno2026-fig4.jpg)

<small>圖片出處：Matsuno M, Uemura N, Miyashita T, et al. *PLoS Biology* 24(4):e3003752 (2026)，Figure 4。© 2026 Matsuno et al.，CC BY 授權，整張重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13065333/)。</small>

> **原圖說（Figure 4）：** Activity of PPL1 dopaminergic neurons increases after spaced training in aged flies. A) Activity of PPL1 DANs was measured in young and aged, naïve and trained MB060B>FLP, Lola(FRT)stop(FRT)Luc flies (N = 18 for each condition). No significant differences were observed in luciferase activity between young and aged naïve flies or between young naïve and young trained flies. Asterisks indicate significant differences between aged trained vs. young trained flies. \*, \*\*, \*\*\*, and \*\*\*\* indicate P < 0.05, 0.01, 0.001, and 0.0001. B) Luminescent activity in indicated flies 3–6 hours after spaced training. Activity was normalized to that of young naïve flies. N = 9–18. C) Effects of riluzole and memantine feeding on PPL1-DAN activity. N = 17–22 for riluzole experiments and N = 11–14 for memantine experiments. D) Power spectrum in PPL1 neurons of young and aged, naïve and spaced trained flies detected using GCaMP. E) Effects of the NMDAR inhibitor, MK801, and the EAAT1 inhibitor, UCPH-101 on power at frequencies <0.05 Hz. N = 9–14. The inset is a representative image of the α2α′2 compartment region of the mushroom bodies and ROIs where GCaMP fluorescence was measured in PPL1 neurons. The data underlying this figure are available in S1 Data.

**圖說中譯：** 老果蠅在間隔訓練後 PPL1 多巴胺神經元的活動增加。(A) 在年輕與年老、未訓練與受訓的 `MB060B>FLP, Lola(FRT)stop(FRT)Luc` 果蠅中量測 PPL1 DAN 的活動（各組 N ＝ 18）。年輕與年老未訓練果蠅之間、以及年輕未訓練與年輕受訓之間，螢光素酶活性沒有顯著差異。星號表示年老受訓與年輕受訓之間的顯著差異。\* 至 \*\*\*\* 表示 P < 0.05、0.01、0.001、0.0001。(B) 間隔訓練後 3–6 小時各基因型的發光活性，對年輕未訓練組正規化。N ＝ 9–18。(C) 餵食利魯唑與美金剛對 PPL1-DAN 活動的影響。利魯唑實驗 N ＝ 17–22，美金剛實驗 N ＝ 11–14。(D) 以 GCaMP 偵測的年輕與年老、未訓練與間隔訓練果蠅 PPL1 神經元功率頻譜。(E) NMDA 受體抑制劑 MK801 與 EAAT1 抑制劑 UCPH-101 對 < 0.05 Hz 功率的影響。N ＝ 9–14。插圖為蕈狀體 α2α′2 區室區域與量測 PPL1 神經元 GCaMP 螢光之 ROI 的代表性影像。本圖的底層資料見 S1 Data。

**解讀：**

**⚠️ A 格與正文的時間窗對不上。** 本庫以 160% 放大逐點對出星號，落在訓練後 **4、5、6、8、12 小時**（`*`、`*`、`**`、`**`、`*`）。正文與摘要寫的是「3 到 6 小時之間」，那是 B 格的平均窗。**引用時要寫「4 到 12 小時間有五個時點顯著」，不要寫「只在 3–6 小時」。**

**A 格還有一個反方向的細節：時間 0 的老年受訓組是整條曲線最高的一點（約 1.24），卻沒有星號**（誤差棒也最大）。同樣地，11 小時的 1.21 也沒有星號。**所以這條曲線不是「一段平穩的升高」，而是幾個散落的顯著點**，這限制了「升高的時間窗對應鞏固期」這個論證的精度。

**B 格缺的比較比看起來多。** 六根柱（年輕與老年各三組）上只有兩條顯著線，本庫放大逐一對出左右端：都從年輕那一側連到老年受訓（**老年受訓 vs 年輕未訓練** `*`、**老年受訓 vs 年輕受訓** `*`）。**也就是說，老年組內部一個比較都沒有做**——老年不配對（約 1.10）與老年未訓練（約 1.05）都沒有與老年受訓（約 1.15）比過。這對論證的傷害有兩層：「這個升高需要氣味與電擊配對」缺的是與不配對組的比較，「這個升高是訓練造成的」缺的是與同齡未訓練組的比較，而兩者都只隔著一根柱。

**E 格有一個作者自己承認無法解釋的結果：UCPH-101 在老果蠅身上把功率降下來（3.2 → 1.4），方向與年輕果蠅相反**（0.2 → 1.45）。作者的解釋是麩胺酸過量造成毒性（引 ref 29），這是事後的推測，本篇沒有做任何毒性的獨立檢驗。**這一格同時削弱了「麩胺酸越多、PPL1 越活躍」的單調關係**——若關係是倒 U 形，那麼「老果蠅因為麩胺酸多所以 PPL1 活躍」就需要知道老果蠅落在曲線的哪一段。

**E 格另一個值得停下來的點：年輕受訓組（約 0.2）低於年輕未訓練組（約 0.55）。** 圖上沒有標這兩組的比較。若訓練在年輕果蠅身上其實是**壓低** PPL1 的低頻活動，那會是一個與本篇模型相容但更強的結論（年輕果蠅主動關掉它），論文沒有討論。

**視覺陷阱：** D 格是四條重疊的折線，洋紅（老年受訓）在 < 0.05 Hz 有三個尖峰（約 5.1、6.3、3.4），其餘頻段四條纏在一起。**這張圖看起來像「老果蠅整體比較吵」，但 E 格只取 < 0.05 Hz 的功率**；0.05 Hz 以上四組的差別，論文沒有量化。

### 圖 5：雙向操作 PPL1，以及 NMDA 受體

![Figure 5：抑制型與刺激型 DREADD、NR1 敲低與 Mg 阻斷缺失突變型](../../assets/matsuno2026-fig5.jpg)

<small>圖片出處：Matsuno M, Uemura N, Miyashita T, et al. *PLoS Biology* 24(4):e3003752 (2026)，Figure 5。© 2026 Matsuno et al.，CC BY 授權，整張重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13065333/)。</small>

> **原圖說（Figure 5）：** PPL1 activity regulates memory generalization. A) Effects of inhibition of PPL1 neurons on LTM scores (left panel) and generalization (right panel) in young and aged flies. Inhibitory DREADDs were activated after spaced training by feeding flies CNO. N = 5–7. \*, \*\*, \*\*\*, and \*\*\*\* indicate P < 0.05, 0.01, 0.001, and 0.0001. B) Effects of stimulation of PPL1 neurons on LTM scores (left panel) and generalization (right panel) in young and aged flies. Stimulatory DREADDs were activated as described in A). N = 5–10. C, D) Knocking down NR1 in PPL1 neurons rescues LTM defects (C) and suppresses memory generalization (D) in aged flies. N = 8–14 for LTM experiments, and N = 5–7 for generalization experiments. E, F) Overexpression of Mg2+ block-deficient NR1 in PPL1 neurons inhibits LTM (E) and induces memory generalization (F) in young flies. N = 5–10 for each condition. The data underlying this figure are available in S1 Data.

**圖說中譯：** PPL1 的活動調控記憶類化。(A) 抑制 PPL1 神經元對年輕與年老果蠅長期記憶分數（左）與類化（右）的影響。間隔訓練後餵食 CNO 活化抑制型 DREADD。N ＝ 5–7。\* 至 \*\*\*\* 表示 P < 0.05、0.01、0.001、0.0001。(B) 刺激 PPL1 神經元對年輕與年老果蠅長期記憶分數（左）與類化（右）的影響。刺激型 DREADD 的活化方式同 (A)。N ＝ 5–10。(C、D) 在 PPL1 神經元敲低 NR1，救回老果蠅的長期記憶缺陷 (C) 並抑制記憶類化 (D)。長期記憶實驗 N ＝ 8–14，類化實驗 N ＝ 5–7。(E、F) 在 PPL1 神經元過表現缺乏 Mg^2+^ 阻斷的 NR1，抑制年輕果蠅的長期記憶 (E) 並誘發記憶類化 (F)。各組 N ＝ 5–10。本圖的底層資料見 S1 Data。

**解讀：**

**A 與 B 合起來是本篇最漂亮的一組設計：兩個方向、兩個年齡、四個格子，而四個格子的結果剛好填滿一張 2×2。** 抑制 PPL1：年輕沒事、老年救回；刺激 PPL1：年輕變壞、老年沒事。**兩個「沒事」都落在預期的飽和端**（年輕本來就安靜、老年本來就過度活躍），作者稱之為 occlusion。這種「交互作用的對角線」比任何單一方向的操作都強，因為隨便一種非專一的副作用（CNO 本身、DREADD 表現本身）都會在四格裡留下一致的偏移，而不是對角線。

**但 A 格右邊有一個論文沒有討論的數字。** 老年 −CNO 組對新奇氣味 IAA 的躲避約 36，**高於它對 CS+ 的躲避（約 14）**，而且**論文自己把這個差距標了顯著**：兩條括號分別是 CS+ ↔ IAA（`*`）與 CS− ↔ IAA（`**`）。若類化是「CS+ 的記憶擴散出去」，擴散的量不該超過源頭。這是圖 2A 那個現象（新奇這一側的星號比 CS+ 多）第二次出現，**兩次都在老果蠅；圖上有顯著性，正文一次都沒有提**。※ 推論（本篇無資料可判）：CS+ 的 AI 同時被「學到的躲避」與「反覆暴露造成的熟悉」兩個相反成分拉扯，新奇氣味只有前者。

**B 格右邊的年輕 ＋CNO 三根柱（CS+ 約 24、CS− 約 34、IAA 約 42）之間一個星號都沒有。** 「刺激 PPL1 在年輕果蠅身上誘發類化」這個結論，靠的是**與 −CNO 組的落差**（CS− 由 −8 變 34、IAA 由 −21 變 42），而不是 ＋CNO 組內部的任何顯著性。寫法上要說「三個氣味的躲避變得無法區分、且 CS− 與新奇由趨近轉為躲避」，不要寫成「對新奇氣味的躲避顯著高於 CS+」。

**E 格是本篇邏輯最講究的一步，值得單獨講。** 過表現野生型 NR1 在年輕果蠅身上**沒有**作用，過表現去除 Mg^2+^ 阻斷的 NR1^N631Q^ 才有。作者由此論證老化需要兩個條件同時成立（麩胺酸變多、Mg^2+^ 阻斷被解除），而不是單靠受體變多。**這個「陰性對照恰好支持機制」的安排很有說服力**，但它也留下一個問題：本篇實測血淋巴 Mg^2+^ 沒有隨老化下降（S4B 圖），於是解除阻斷的來源被改推給「PPL1 的去極化增加」——**而本篇從未量過 PPL1 的膜電位**。這條鏈到這裡斷了一節。

**E 格的老年那一側全部沒有標顯著**（MB060B/+ 約 17、NR1-WT 約 4.5、N631Q 約 11.5）。NR1-WT 的 4.5 比對照低了約 12 分，比年輕組 N631Q 造成的降幅還大，卻沒有星號——**※ 推論：老年組的變異較大、N ＝ 5–10，檢定力不足**；論文沒有討論這一格。

**視覺陷阱：** A、B 兩格左右兩張圖的縱軸不同（記憶分數 −10 至 40、躲避 −40 至 60），而且左圖是 PI、右圖是 AI。**左右兩張不是同一個讀數**，不能把「PI 約 23」和「AI 約 29」當成同一個量級的改善。

### 圖 6：記憶痕跡細胞上的 Dop2R

![Figure 6：Dop2R 與 Dop1R1 的敲低、舒必利](../../assets/matsuno2026-fig6.jpg)

<small>圖片出處：Matsuno M, Uemura N, Miyashita T, et al. *PLoS Biology* 24(4):e3003752 (2026)，Figure 6。© 2026 Matsuno et al.，CC BY 授權，整張重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13065333/)。</small>

> **原圖說（Figure 6）：** Inhibition of Dop2R reduces memory generalization. A) Left panel, LTM scores of young and old tub-GAL80ts/+; kayak-GAL4/UAS-Dop2RRNAi flies trained at GAL80ts permissive (-hs) or restrictive (+hs) temperatures. Temperature shifts for +hs flies are described in Fig 1A. Knocking down Dop2R improves LTM, specifically in old flies. N = 6–13. Right panel, avoidance of the CS+ and CS− odors in these flies. Knocking down Dop2R inhibits memory generalization in old flies. N = 5. \*, \*\*, \*\*\*, and \*\*\*\* indicate P < 0.05, 0.01, 0.001, and 0.0001. B) Left panel, LTM scores of young and old tub-GAL80ts/UAS-Dop1R1RNAi;kayak-GAL4/+ flies trained at GAL80ts permissive (−hs) or restrictive (+hs) temperatures. Knocking down Dop1R1 does not affect LTM in old flies. N = 6–14. Right panel, avoidance of the CS+ and CS− odors in these flies. Knocking down Dop1R1 does not affect memory generalization in old flies. N = 5. C) Sulpiride feeding restores memory specificity in old flies. 5 μM sulpiride or vehicle was fed to flies from the end of training until testing, and avoidance of the CS+ and CS− odors was measured. N = 5. The data underlying this figure are available in S1 Data.

**圖說中譯：** 抑制 Dop2R 減少記憶類化。(A) 左圖，年輕與年老 `tub-GAL80ts/+; kayak-GAL4/UAS-Dop2R RNAi` 果蠅在 GAL80^ts^ 允許溫度（−hs）或限制溫度（＋hs）下受訓的長期記憶分數。＋hs 的升溫方式見圖 1A。敲低 Dop2R 專一地改善老果蠅的長期記憶。N ＝ 6–13。右圖，同一批果蠅對 CS+ 與 CS− 的躲避。敲低 Dop2R 抑制老果蠅的記憶類化。N ＝ 5。\* 至 \*\*\*\* 表示 P < 0.05、0.01、0.001、0.0001。(B) 左圖，年輕與年老 `tub-GAL80ts/UAS-Dop1R1 RNAi; kayak-GAL4/+` 果蠅在允許或限制溫度下受訓的長期記憶分數。敲低 Dop1R1 不影響老果蠅的長期記憶。N ＝ 6–14。右圖，同一批果蠅對 CS+ 與 CS− 的躲避。敲低 Dop1R1 不影響老果蠅的記憶類化。N ＝ 5。(C) 餵食舒必利回復老果蠅的記憶專一性。5 µM 舒必利或溶劑自訓練結束餵到測驗，量測對 CS+ 與 CS− 的躲避。N ＝ 5。本圖的底層資料見 S1 Data。

**解讀：**

**A 格左圖的四根柱要一起讀，才看得出「救回來」救到哪裡。** 年輕 hs− 約 38、年輕 hs＋ 約 14、老年 hs− 約 4、老年 hs＋ 約 14。**被敲低的年輕果蠅與被救回的老果蠅落在同一個值（約 14）**，而年輕對照是約 38。論文的措辭是「專一地改善老果蠅的長期記憶」，就四根柱的關係而言成立（只有老年那一對是往上的）；但**「改善」的終點只到年輕果蠅被敲低後的水準，不是年輕對照的水準**。本庫把這一點記為「救回來 ≠ 回到年輕」（見「問題與限制」第 5 條）。

**A 格右圖的對照擺法比左圖弱。** 老年 hs− 的 CS+ 約 29、CS− 約 10 沒有標顯著，hs＋ 的 CS+ 約 35、CS− 約 −7 標 `****`。這裡沒有「只給氣味」或「不配對」的控制訓練組，所以嚴格說，右圖證明的是「hs＋ 之後 CS+ 與 CS− 可以區分」，而不是「類化消失」。兩者在本篇的脈絡下相通（圖 2A 已做過控制訓練），但引用時要知道這張圖本身沒有做。

**⚠️ B 格與正文對不上。** 圖說與正文都寫「敲低 Dop1R1 不影響記憶類化」，而 B 格右圖**年輕**那一側：hs− 的 CS− 約 ＋3.5、hs＋ 的 CS− 約 ＋21，顯著等級由 `****` 降到 `**`。CS+ 幾乎沒變（約 50 → 55）。也就是說，**年輕果蠅敲低 Dop1R1 之後，CS− 由「幾乎中性」變成「明確躲避」**——這是往類化方向移動了一段，只是還沒到「無法區分」。「不影響」這個說法太鬆。老果蠅那一側（28.5／14.5 → 29／27.5）則確實兩組都沒有區分，符合圖說。

**C 格是全篇唯一一次用藥理學驗證最後一棒，而它比 RNAi 乾淨。** 舒必利是訓練後才餵的，所以它排除了「敲低 Dop2R 影響了發育或訓練本身」這個可能（RNAi 雖然有 GAL80^ts^ 控制，但升溫是在訓練期間開始的）。**兩組的 CS+ 幾乎相同（約 19.5 與 20），差別全在 CS−（約 ＋11 變約 −14）**——這個模式與圖 2 的美金剛／MK801 一致：**救援一律是把 CS− 推回去，CS+ 不動。**

**第六條判準（拿論文自己的數字算出它沒報告的量）：** 把 A 格左圖的四個值做成 2×2，年齡效應在 hs− 時是 38 − 4 ＝ 34 分，在 hs＋ 時是 14 − 14 ＝ 0 分。**敲低 Dop2R 把年齡的影響完全抹平了**，代價是年輕果蠅掉了 24 分。論文只分別描述兩個年齡，沒有把它寫成交互作用；這個算法讓「Dop2R 是年齡效應的必要環節」這個主張更清楚，也讓代價更清楚。

### 圖 7：下游讀出 —— MBON-α2sc 的氣味差被壓縮

![Figure 7：MBON-α2sc 的鈣反應曲線與 log 比值，以及三種救援](../../assets/matsuno2026-fig7.jpg)

<small>圖片出處：Matsuno M, Uemura N, Miyashita T, et al. *PLoS Biology* 24(4):e3003752 (2026)，Figure 7。© 2026 Matsuno et al.，CC BY 授權，整張重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13065333/)。</small>

> **原圖說（Figure 7）：** Training-dependent odor responses in α2sc-MBON are altered in aged flies. A) Upper panels, Ca2+ responses in α2sc-MBONs after exposure to indicated odors measured in naïve and spaced-trained, young and aged flies. The gray bar above each graph indicates the duration of odor exposure. Lower panel, quantification of the log10 of the CS+/CS− ratio of the data in the upper panels. In naïve animals, the CS+/CS− ratio refers to the odor 1/odor 2 ratio (the odors that would have been the CS+ and CS− odors if the animals had been trained). N = 6–8. \*, \*\*, and \*\*\* indicate P < 0.05, 0.01, and 0.001. Photo insert: a representative image of the α2sc-MBON fluorescence ROI at the mushroom body α2α′2 compartment region. B) Memantine feeding after training increases response differences to the CS+ and CS− odors in aged flies. N = 11–14. C) 3-iodo-tyrosine feeding after training increases response differences to the CS+ and CS− odors in aged flies. N = 11–15. D) DREADD-dependent suppression of PPL1 activity after training also increases response differences to the CS+ and CS− odors in aged flies. N = 14–16. The data underlying this figure are available in S1 Data.

**圖說中譯：** 老果蠅 α2sc-MBON 的訓練依賴氣味反應發生改變。(A) 上排，在未訓練與間隔訓練、年輕與年老果蠅中量測 α2sc-MBON 對所示氣味的鈣反應。每張圖上方的灰色長條表示氣味呈現的時間。下排，上排資料的 CS+/CS− 比值取 log~10~ 的定量。未訓練動物的 CS+/CS− 比值指的是氣味 1／氣味 2 的比值（即若動物受過訓練時會成為 CS+ 與 CS− 的那兩個氣味）。N ＝ 6–8。\*、\*\*、\*\*\* 表示 P < 0.05、0.01、0.001。插圖：蕈狀體 α2α′2 區室區域 α2sc-MBON 螢光 ROI 的代表性影像。(B) 訓練後餵食美金剛增加老果蠅對 CS+ 與 CS− 反應的差異。N ＝ 11–14。(C) 訓練後餵食 3-碘酪胺酸增加老果蠅對 CS+ 與 CS− 反應的差異。N ＝ 11–15。(D) 訓練後以 DREADD 抑制 PPL1 的活動，同樣增加老果蠅對 CS+ 與 CS− 反應的差異。N ＝ 14–16。本圖的底層資料見 S1 Data。

**解讀：**

**A 格上排有一件論文完全沒有討論的事：訓練把絕對反應幅度放大了約三到四倍。** 上排其實是三排六格（未訓練、OCT ＝ CS+、MCH ＝ CS+ 的互換排）。未訓練果蠅（兩個年齡）對兩個氣味的峰值都約 20% ΔF/F；OCT ＝ CS+ 那一排，年輕受訓後 CS+ 約 92%、CS− 約 48%，老年約 68%、約 42%；MCH ＝ CS+ 的互換排，年輕約 88%／42%，老年約 60%／43%。**論文只分析比值。** 比值確實是比較穩健的指標（方法節寫明理由是避免基線小時百分比不穩），但「訓練後 CS− 的反應也從 20% 升到 42–48%」這件事，如果屬實，本身就是一個關於類化的強訊號——**連沒配電擊的氣味，在 MBON 上的反應都變大了一倍以上。** ※ 推論：未訓練與受訓是不同批果蠅、不同次製備，絕對幅度的跨組比較不可靠，所以這只能當成一個值得追的觀察，不能當結論。

**A 格下排的四根柱換算成倍率才看得出份量。** log~10~ ＝ 0.26 → CS+ 約是 CS− 的 **1.8 倍**；0.14 → **1.38 倍**。**老果蠅的 MBON 仍然分得出兩個氣味，只是差距縮小**；而牠的行為（圖 2A）已經完全分不出。**這個落差是本篇最值得追的開口**：1.8 倍降到 1.38 倍，為什麼足以讓行為從「明確區分」掉到「完全不分」？論文沒有討論，庫內也沒有任何「MBON 反應差多少對應行為差多少」的刻度（見 [[e-mbon-alpha2sc]]）。

**A 格下排只有一個星號，而且是跨年齡的那一條。** 年輕訓練（0.26）vs 老年訓練（0.14）標 `*`；**「年輕訓練 vs 年輕未訓練」沒有標**（−0.02 → 0.26 看起來差很多）。圖說寫 N ＝ 6–8。**⚠️ 而正文寫的是另一回事**：第 402–403 行明寫「Twenty-four hours after spaced training of young flies, we observed **significantly higher** Ca^2+^ responses to the CS+ odor compared to the CS− and to novel odors (Figs 7A and S6)」。**正文宣稱年輕果蠅訓練後 CS+ 顯著高於 CS−，圖 7A 下排沒有這條顯著線**（可能在未取得的 S6 圖裡）。引用時要知道這個差異，不要只憑圖 7A 說「訓練效應顯著」。

**⚠️ B、C、D 三格的年輕未投藥基線相差 2.4 倍（0.45、0.24、0.19）。** 這三組理應是同一種動物、同一個讀數、同一個 ROI。**跨圖比較因此無效**——例如不能說「美金剛把老果蠅救到 0.30，比 3IY 的 0.31 差」，因為兩張圖的尺規不同。可能的原因（※ 推論，論文未說明）：不同批次、不同時期做的實驗，或不同的溶劑對照處理。**每一張圖只能在自己的四根柱之間比。**

**三種救援手段指向同一個環節，這是本圖的主要價值。** 美金剛（擋 NMDA 受體）、3IY（擋多巴胺合成）與 CNO＋抑制型 DREADD（直接關掉 PPL1）作用在這條鏈的三個不同位置，三者都讓老果蠅的 log 比值回升到 0.25–0.31。**三個不同位置給出同一個結果，比任何單一操作都有說服力**；代價是三者都沒有「年輕＋同一處理」以外的陰性對照（例如在年輕果蠅身上這三種處理都沒有作用，這一點三張圖都做到了）。

---

## 相關

- 概念：[[c-activity-regulated-gene]]（**2026-12-04 開頁**；本篇的 *kayak* 是庫內三筆活動調控基因用法中唯一「拿它當標記、不當機制」的一筆）、[[c-odor-generalization]]（本篇是第五筆，也是唯一不依相似度的一筆）、[[c-memory-consolidation]]、[[c-spaced-training]]、[[c-performance-index]]、[[c-mb-compartment]]
- 實體：[[e-dopaminergic-neuron]]、[[e-dopamine-receptor]]、[[e-3iy]]（**2026-12-04 開頁**，與 [[s-toshima-2026-individual-dan-multifunction]] 湊到兩篇，而且餵食濃度相同）、[[e-mbon-alpha2sc]]、[[e-ppl1-alpha2alpha2]]、[[e-ppl1-alpha3]]、[[e-ppl1-alpha3prime]]、[[e-ppl1-gamma2alpha1]]、[[e-mb060b]]、[[e-gal80ts]]、[[e-gcamp]]、[[e-split-gal4]]、[[e-t-maze]]、[[e-ellipsoid-body]]、[[e-th-gal4]]、[[e-r58e02]]、[[e-ok107-gal4]]、[[e-mb247-gal4]]
- 主題：[[t-dopamine-to-plasticity]]、[[t-memory-updating]]、[[t-mbon-dan-feedback]]
- 綜述：[[syn-contradictions]]（新增矛盾 1.23 與空缺 3.43）、[[syn-changelog]]
- [[numbers]] — 本篇貢獻了老化相關類化的全套行為與成像數值，以及「本篇沒有做檢定力分析」這一條
- 待開頁面：[[c-memory-engram]]（記憶痕跡細胞；**2026-12-03 開頁**，與 [[s-jones-2025-memory-transcriptome-time-course]] 湊到兩篇，但兩篇的操作型定義不同）、`e-kayak-gal4`、`e-eaat1`、`e-dreadd`、`e-iglusnfr`、`c-glia-neuron-signaling`、`e-nmda-receptor`、`e-mb080c`、`e-luciferase-reporter`

## 出處

Matsuno M, Uemura N, Miyashita T, Kobayashi KS, Liotta A, Kimura M, Ofusa K, Owald D, Matsuo N, Saitoe M, Horiuchi J (2026). Aberrant dopaminergic activity during consolidation causes age-related memory generalization in *Drosophila*. *PLoS Biology* 24(4):e3003752. https://doi.org/10.1371/journal.pbio.3003752

本篇為 **CC BY（Creative Commons Attribution License）** 開放取用，© 2026 Matsuno et al.。圖片依該授權整張重製，並於每張圖下方標明出處與授權。全文可至 https://pmc.ncbi.nlm.nih.gov/articles/PMC13065333/ 免費閱讀。
