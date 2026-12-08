---
title: "Characterizing choice behavior in *Drosophila melanogaster* olfactory classical conditioning"
citation: "*J Exp Biol* 229: jeb253164 (2026). doi: 10.1242/jeb.253164 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13723394/)"
created: 2026-12-06
updated: 2026-12-08
tags: [source, active, choice-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2026-Characterizing%20choice%20behavior%20in%20Drosophila%20melanogaster%20olfactory%20classical%20conditioning.pdf -->

# Characterizing choice behavior in *Drosophila melanogaster* olfactory classical conditioning

**果蠅嗅覺古典制約裡的抉擇行為：連續量它，而不是只在終點數一次**

| 項目 | 內容 |
|---|---|
| **出處** | *J Exp Biol* 229: jeb253164 (2026). doi: 10.1242/jeb.253164 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13723394/) |
| 日期 | 投稿 2026-07-15・接受 2026-09-10・線上先行 2026-10-13（期號日期 2026-10-01、期號 229(19)）。**本機 PDF 的頁眉只印卷號 229 與文章編號 jeb253164，沒有期號**；期號與線上日期取自 `intake.md` 的登記（2026-12-06 每日找文），不是從 PDF 讀到的 |
| 通訊作者 | Karla R. Kaun（karla_kaun@brown.edu），布朗大學神經科學系。PDF 只有英文名 |
| 作者 | 共 6 人：Samuel G. Stea、Tariq M. Brown、Rebecca Oramas、John S. Hernandez、Reza Azanchi、Karla R. Kaun。**PDF 沒有標示共同第一作者**；作者貢獻欄顯示 S.G.S. 一人包辦形式分析，資料整理由 S.G.S. 與 R.O. 分擔。T.M.B. 現址為北卡羅來納大學教堂山分校細胞生物學與生理學系 |
| 機構 | 布朗大學三個單位：**生物與醫學部生物技術研究所學程**（註 1，第一作者 S.G.S.）、**神經科學系**（註 2，第二作者 T.M.B.；該作者另有現職為北卡羅來納大學教堂山分校細胞生物學與生理學系）、**神經科學系**（註 3，其餘四位作者，含通訊作者 K.R.K.）。註 2 與註 3 的系名相同而分列，是論文原本的寫法 |
| 資料庫 | **全部圖的原始資料開放**：布朗大學數位典藏庫 https://doi.org/10.26300/nwk1-jy27 。註解過的程式碼、使用說明與雷射切割裝置用的 PDF 圖紙：https://github.com/kaun-lab |
| 補充資料 | 圖 S1–S13 與表 S1–S4（表 S1 零件清單、表 S2 全部統計檢定與 N、表 S3 統計檢定、表 S4 各組的實驗重複數、追蹤遺失的幀數與排除隻數）。**全部未取得**：Europe PMC 的補充檔服務 2026-12-06 回 HTTP 500 且傳回空的壓縮檔，PMC 的開放取用封包查詢回 404。凡只在那裡的數值本頁一律標 `？待查` |
| 編輯／審查 | *J Exp Biol* 不公開審查人。文章類型標示為 **METHODS & TECHNIQUES**（方法與技術），PDF 末頁註明另有一篇 ECR Spotlight（早期職涯研究者專訪）訪問 Samuel Stea |
| 經費 | 美國國家酒精濫用與酒精中毒研究所 R01AA024434、NRSA F31AA030219、NRSA F32029595；國家藥物濫用研究所 R01DA058947；布朗大學院長博士後多元獎助。開放取用費由布朗大學支付，論文註明立即存入 PMC |

> 與本庫有關的人：**通訊作者 Karla R. Kaun 是本庫 [[s-aso-2014-mbon-valence]] 的 21 位作者之一**（她在那篇負責酒精記憶那一段），也是 [[s-jovanoski-2023-reward-seeking-despite-punishment]] 的具名審查人之一。本篇的蔗糖訓練程序引用 Kaun et al. 2011 與 **Vogt et al. 2014**——後者就是本庫的 [[s-vogt-2014-shared-visual-olfactory-circuits]]。
>
> **本篇為 CC BY 4.0 開放取用**（PDF 第 1 頁：「This is an Open Access article distributed under the terms of the Creative Commons Attribution License (https://creativecommons.org/licenses/by/4.0)」，© 2026 The Company of Biologists）。圖片與 PDF 可自由使用與散布，本頁仍逐圖標明出處與授權；依本庫政策，全文 PDF 不進 repo，只給免費全文連結。

---

## 為什麼重要

**本庫三十餘篇行為論文的分數，幾乎全部來自同一個動作：訓練完，把果蠅放進一個二選一的裝置，等兩分鐘，數兩邊各有幾隻。** 那個數字就是表現指數（performance index, PI）或學習指數（LI，見 [[c-performance-index]]，該頁的用法表連本篇共 34 列）。這個作法從 [[s-tully-1985-classical-conditioning]] 的 T 迷宮（[[e-t-maze]]）確立以來沒有大改過，本篇開頭就這樣說：果蠅嗅覺制約的方法學「三十多年來大致未變」。它便宜、穩定、好複製，代價是**整段過程只留下一個數字**——果蠅是立刻就決定了還是猶豫了一分鐘、是衝向糖還是只是不再離開、牠在兩個氣味之間來回了幾次，全部被壓縮掉。

**本篇要補的就是這一段被壓掉的過程。** 作者把訓練後的果蠅放進一個開放的圓形場地，兩側同時送進配對過的氣味與沒配對的氣味，用攝影機以每秒 30 幀連續拍 135 秒，再逐隻追蹤。於是同一批果蠅可以同時產生兩種讀數：一條隨時間變動的群體偏好曲線，和每一隻果蠅各自的偏好值。**它量到的不只是「有沒有記得」，而是「記得這件事長什麼樣子」**——走多遠、在哪一側待得久、停在氣味出口附近幾次、在中線前掉頭幾次。

**但要先說清楚它完全沒有碰的東西：腦。** 全文正文沒有出現蕈狀體、Kenyon 細胞、MBON 或多巴胺（本庫 2026-12-06 以 `grep` 逐一確認，只有參考文獻裡出現）。它唯一的遺傳操作是一個古典學習突變株 *dunce*（[[e-dunce]]），而且只當成陰性對照——用來證明這套作業測得出「學不會」。所以本篇與本庫其餘各頁的接點**全部在讀數這一層**，不在迴路那一層：它提供的是一套可以接在任何迴路操作後面的量測方法，以及一份「這些行為指標彼此怎麼相關」的基準資料。

**第三件值得記住的事：它把 `？待查` 變成了可下載的檔案。** 本庫多數行為來源的逐格樣本數、每一格用了什麼檢定、排除了幾隻果蠅，都只在拿不到的補充檔裡；本篇把**全部圖的原始資料**存進布朗大學的數位典藏庫並給了 DOI（見上表「資料庫」列）。本庫這次沒有取得它的補充圖表（見「補充資料」列），但那份原始資料是公開的，**本頁標成 `？待查` 的多數項目可以靠它填掉**。

> **2026-12-06 更正：這一段原本結尾寫「這是本庫目前唯一一篇處於這種狀態的來源」，是錯的。** 查核範圍是庫內 54 篇有「資料庫」列的來源頁（`grep '| 資料庫 |' wiki/sources/*.md`）：**至少八篇給了可下載的原始資料存放處**（[[s-basnak-2025-head-direction-cue-learning]] 的 DANDI 000289、[[s-huang-2024-dopamine-memory-dynamics]] 與 [[s-kaldun-2025-dop1r2-memory-phases]] 的 Zenodo、[[s-tumkaya-2025-synthetic-memory-inception]] 的 Zenodo、[[s-yan-2026-pam-dpm-sleep-ltm]] 的 Dryad、[[s-jones-2025-memory-transcriptome-time-course]] 的 GEO／ENA、[[s-toshima-2026-individual-dan-multifunction]] 的 Source data 1、[[s-manna-2026-learning-individuality]] 的 GitHub）。**其中 [[s-manna-2026-learning-individuality]] 與本篇完全同型**：補充圖表同樣沒取得、原始資料同樣公開，所以「可以靠公開資料填掉 `？待查`」的來源本庫至少有兩篇。正確的說法是：**本篇是本庫少數把全部主圖的原始資料連同 DOI 一併給出的來源**，而「用它回填」這件事本庫一篇都還沒做過。見 [[syn-changelog]] 丙類。

---

## 論文摘要（原文與中譯）

> *Drosophila melanogaster* is a powerful model organism to understand the neural and molecular mechanisms underlying learning and memory. However, memory is usually studied by assessing choice behavior at only one point in time in *D. melanogaster*, which limits our understanding of how flies respond to a learned cue. We developed a simple open-field-style assay that records the continuous behavioral dynamics of flies as they form preferences between two competing olfactory stimuli. We trained flies to associate odors with either a reward (sucrose) or a punishment (electric shock) and then placed them in a circular arena where they encountered a choice between a paired or unpaired odor. Within 30 s, flies approached the sugar-associated odor or avoided the shock-associated odor. Their collective behavior dynamics suggest the flies became more decisive over time; they traveled more on the preferred side, stayed closer to the source of the preferred cue, made more stops there, and consistently turned away from the alternative cue. We confirmed these results by showing that a learning-deficient mutant strain displayed no choice behavior. This assay provides enhanced resolution for understanding decision making as a continuous, dynamic process in *D. melanogaster*.

**中譯**（本節為忠實翻譯，非自撰內容）：*Drosophila melanogaster* 是理解學習與記憶背後神經與分子機制的有力模式生物。然而在果蠅身上，記憶通常是靠評估**單一時間點**的抉擇行為來研究的，這限制了我們對「果蠅如何回應一個學過的線索」的理解。我們發展了一套簡單的開放場式作業，記錄果蠅在兩個互相競爭的嗅覺刺激之間形成偏好時的連續行為動態。我們訓練果蠅把氣味與獎賞（蔗糖）或懲罰（電擊）聯結起來，然後把牠們放進一個圓形競技場，在那裡牠們面對「配對過的氣味」與「沒有配對的氣味」之間的選擇。在 30 秒之內，果蠅就會趨近與糖聯結的氣味、或迴避與電擊聯結的氣味。牠們的集體行為動態顯示果蠅隨時間變得更果斷：牠們在偏好的那一側移動得更多、停留在偏好線索的來源附近更近、在那裡停下來的次數更多，而且一貫地從另一個線索轉身離開。我們以一個學習缺陷的突變品系表現不出抉擇行為，來確認上述結果。這套作業為「把決策理解為一個連續的、動態的過程」提供了更高的解析度。

> ⚠️ **摘要的最後一句比正文強。** 摘要寫 *dunce* 突變株「displayed no choice behavior」（表現不出抉擇行為），而正文與圖 5 的結果是：*dunce* **仍然有顯著的電擊記憶**（圖 S13C，P ＝ 0.004），只是比 Canton-S 弱很多（圖 5A、5C，P < 0.0001）；只有蔗糖記憶那一半是真的測不到（圖 S13D，P ＝ 0.20）。這是同一篇之內摘要與結果的不一致，本庫只記錄、不需裁決（見本頁第五節第 1 條）。

---

## 科普文

**想像你要知道一個人喜不喜歡某家餐廳，而你只被允許問一個問題：「晚上八點整，你人在哪裡？」** 如果他在餐廳裡，你記一分；不在，記零分。問一百個人，你會得到一個還算有用的數字——這家餐廳的受歡迎程度。但你永遠不會知道：他是七點就到了，還是七點五十九才勉強走進去？他在門口徘徊過嗎？他中途出來過幾次？**果蠅的記憶研究用了三十多年的測驗，大致就是這個「八點整你在哪裡」的問題。**

那個測驗叫 **T 迷宮**（T-maze，見 [[e-t-maze]]）。果蠅先受訓練：聞到氣味 A 的時候腳下通電，聞到氣味 B 的時候什麼事都沒有。訓練完把牠們倒進一個 T 字形的管子，左臂吹氣味 A、右臂吹氣味 B，等兩分鐘，然後把兩邊的果蠅倒出來數。兩邊的隻數差除以總數，就是這群果蠅的分數。**這個分數撐起了本庫幾乎所有的行為結論**，它的好處是極度穩定、任何實驗室都做得出來；它的壞處是，兩分鐘之內發生的一切都被壓成了一個數字。

**本篇的作者把 T 迷宮換成了一個圓形的開放場地。** 場地像一個扁平的圓盤，上面蓋一塊透明壓克力板（**圓盤的直徑正文沒有寫**，只在本庫未取得的補充圖裡有工程圖；從圖 4 的縱軸可以看出果蠅離氣味出口最遠約 3 公分）。圓盤相對的兩側各開一個小孔，一邊持續吹進氣味 A、另一邊吹進氣味 B，中間沿著一條直線開了兩排小洞把空氣抽走，免得兩種氣味愈積愈濃、最後混在一起。一次放十隻果蠅進去，上方一台裝了紅外線濾鏡的攝影機每秒拍三十張（用紅外線是為了讓場地維持全黑，光線本身也會影響果蠅的行為）。**整套裝置一次可以跑四個這樣的圓盤。**

**關鍵在於拍完之後的事。** 影片交給一套叫 TRex 的追蹤軟體，它把每一隻果蠅分開來、逐幀記下牠的位置。於是同一段影片可以算出兩種完全不同的分數：一種是**群體分數**——每一幀數一次兩邊各有幾隻，畫成一條隨時間起伏的曲線；另一種是**個體分數**——每一隻果蠅各自待在哪一邊的時間比例。前者告訴你「這群果蠅什麼時候做了決定」，後者告訴你「這個決定是多數人做的，還是少數幾隻特別堅決的果蠅撐起來的」。**這兩件事在 T 迷宮裡是分不開的，因為 T 迷宮只數最後的人頭。**

**第一個發現是關於時間的。** 作者先放進一批沒有受過任何訓練的果蠅，數牠們多久跨越一次中線。剛放氣味進去的時候，果蠅跨來跨去很頻繁；大約三十秒之後，跨越的次數明顯降下來，之後就不再有明顯變化。作者據此把 135 秒的測驗切成三段：前 15 秒還沒有氣味（「無氣味期」），氣味開始之後的 25 秒叫「探索期」，最後 90 秒叫「抉擇期」。**這個切法本身就是本篇的一項產出**：它告訴後續使用者，如果你只想量「決定好了之後的行為」，該看哪一段。

**第二個發現是，受過訓練的果蠅在抉擇期做的事，遠不只是「待在某一邊」。** 作者一共量了五種行為，而每一種都指向同一個方向：

- **走動的距離。** 被電擊訓練過的果蠅，在「曾經配過電擊的那個氣味」那一側走得少；吃過糖的果蠅，在「曾經配過糖的那個氣味」那一側走得多。
- **待多久才離開。** 作者把「從進入某一側到離開」的平均時間叫做**停留時長**。訓練過的果蠅在喜歡的那一側停留時長愈來愈長，在討厭的那一側愈來愈短。
- **在中線前掉頭。** 果蠅走向場地中央、快到中線時又轉身回到原來那一側——作者叫它 **U 形迴轉**。訓練過的果蠅在自己偏好的那一側做比較多次 U 形迴轉，等於主動把另一邊推開。
- **離氣味出口多遠。** 吃過糖的果蠅會貼近送出糖氣味的那個小孔；被電擊過的果蠅會離送出電擊氣味的小孔遠遠的。
- **在出口附近停下來幾次。** 同樣的方向：喜歡的那一邊停得多，討厭的那一邊幾乎不停。

**把這五種行為放在一起看，可以看出兩種訓練留下的「樣子」並不相同。** 被電擊訓練過的果蠅主要表現為**遠離**——牠離那個氣味的來源特別遠；吃過糖的果蠅主要表現為**靠近並停留**——牠往氣味來源湊，而且停下來。作者用一種叫主成分分析的統計方法把七個指標壓成兩個軸，第一個軸抓到的就是「偏好」，兩種訓練的果蠅在這個軸上往相反的方向分開。

**第三件事是陰性對照。** 一套新的測驗工具，光是能測出「正常果蠅會做什麼」還不夠，它還必須在「應該測不到東西的時候」真的測不到。作者用的是 *dunce*——果蠅身上最早被找出來的學習突變之一（見 [[e-dunce]]），它壞掉的酵素負責分解細胞內的訊號分子 cAMP。結果是：*dunce* 突變株的偏好大幅降低，而且上面五種行為裡**被拿來測的那三種**（U 形迴轉、離氣味出口的距離、在出口附近停下來的次數）全部變弱——移動距離與停留時長這兩種，論文沒有在 *dunce* 身上量過。**但要注意，是「大幅降低」而不是「完全沒有」**——牠對電擊配對的氣味仍然留著一點可測得到的迴避，只有糖那一半是真的測不到。摘要寫成「表現不出抉擇行為」，比論文自己的結果強了一截。

**最後一段留給最容易被誤讀的一點。** 本篇**不是**在說果蠅的記憶比大家以為的更複雜，也不是發現了新的腦區或新的分子。它做的事情比這個樸素得多：**它把一個早就在發生、但先前沒有被記錄下來的過程錄了下來，並且指出那段過程裡有五個可以量的量。** 這五個量彼此高度相關，本身並不互相獨立；它們的價值在於，當你把某群神經元關掉、而傳統分數掉下來的時候，你現在可以問下一個問題——掉下來的是「靠近」的那一半，還是「遠離」的那一半？

---

## 專業文

### 一、概述

**主要問題：果蠅在表現嗅覺記憶的那兩分鐘裡，到底在做什麼？** 既有的群體二選一測驗只在一個時間點上讀出整群果蠅的分布，因此無法分辨「決定得快」與「決定得慢」、「主動趨近」與「只是不再離開」，也看不到個體之間的差異。本篇造了一套開放場式的二選一裝置，連續記錄每一隻果蠅的位置，並從中定義出五種可量的抉擇相關行為。

**重要性：它處理的是讀數本身，不是機制。** 本庫的行為來源幾乎都把 PI 當成既有的、不必討論的東西（[[c-performance-index]] 的用法表共 34 列，**其餘各列都是拿它去量某個操作的效果**——基因、迴路、年齡、睡眠、營養）。本篇反過來把 PI 當成研究對象，問它漏掉了什麼。**這件事在該表上另有兩列做過一半**：[[s-tully-1985-classical-conditioning]] 建立了這個讀數，並檢查它量到的是不是聯結學習（它同時也是在測 *dunce* 等突變株）；[[s-matsuno-2026-age-related-memory-generalization]] 指出 PI 分不開「學得少」與「學得浮濫」因而換了一個指數（但它的主問題是老化如何改變記憶的泛化）；[[s-aso-2023-upwind-neurons]] 示範了 PI 看不到「怎麼走過去」（但它在做迴路實驗）。**三篇都是在別的主問題底下順帶檢討讀數，本篇是把讀數當成主問題的那一篇。**

**發表當時的領域現狀（2026）。** 論文自己的定位是：嗅覺制約的方法學自 Tully and Quinn（1985，即本庫 [[s-tully-1985-classical-conditioning]]）引入 T 迷宮以來「三十多年來大致未變」（引 Dwijesha et al. 2024），而決策在其他領域早已被當成一個隨時間展開的過程來研究（引 Wang 2012；van Breugel 2021；Harris and Hutcherson 2022）。果蠅這邊已有兩個先例：Chabaud et al.（2010）用「跨越中線的次數」當成抉擇的指標並描述過個別果蠅的記憶提取行為，Ichinose and Tanimoto（2016）報告過電擊訓練果蠅做出集體選擇的速度。本篇把這兩條線合併，並加上逐隻追蹤。至於「果蠅的行為有穩定的個體差異」這件事，論文引的是 Werkhoven et al. 2021、De Bivort et al. 2022、Smith et al. 2022、Godesberg et al. 2024——**其中 De Bivort et al. 2022 也是本庫 [[s-manna-2026-learning-individuality]] 的主要參照**，兩篇在這一點上接得起來。

### 二、方法

```mermaid
flowchart TD
  A["雄性 Canton-S／w1118／dunce<br/>1–2 日齡收集，CO2 下 <5 分鐘<br/>24 h 恢復 → 24 h 濕飢餓（1% 洋菜）<br/>受測時 3–5 日齡"] --> B{訓練}
  B -->|嫌惡| C["電擊場地（銅柵 36 條，0.5 mm 寬、間隔 0.5 mm）<br/>氣味 1：2 min，不給電<br/>氣味 2：2 min，80 V，1.5 s／每 5 s<br/>共 3 循環"]
  B -->|欲求| D["訓練瓶（濾紙）<br/>氣味 1 ＋ 純水 2 min<br/>氣味 2 ＋ 2 mol/l 蔗糖 2 min<br/>共 3 循環，紅光下操作"]
  B -->|對照| E["天真組：完全沒有接觸過氣味、電擊或糖"]
  C --> F["2 分鐘後，以吸蟲管移入<br/>二選一場地（10 隻／場；<br/>裝置一次可跑 4 座，<br/>同一基因型／條件每次用 2 座）"]
  D --> F
  E --> F
  F --> G["135 s 錄影<br/>0–15 s 只有空氣（無氣味期）<br/>15 s 起兩側同時送 EA 1:512 與 IAAc 1:1024<br/>各 port 50 ml/min，中線真空 150 ml/min"]
  G --> H["FlyGrAM 擷取（30 fps、8-bit 灰階 AVI）<br/>TRex 逐隻追蹤（暗度閾值 15，質心定位）<br/>追丟的幀以前後值的平均補上"]
  H --> I["七個指標／隻：個體 PI、跨側次數、停留時長、<br/>移動距離、U 形迴轉、離 port 距離、近 port 停止次數"]
```

**裝置。** 鐵氟龍與白色壓克力板疊成的四場地行為盤，上蓋兩片可拆的透明壓克力。每個圓形場地在相對的兩側各有一個進氣口，口上嵌 6×2 mm 的尼龍網；沿中線兩側各開一排穿孔，持續抽氣，使氣味不會隨時間在場內累積。**場地的直徑正文沒有給**（雷射切割圖紙在 GitHub 與圖 S1、S2A），本庫只能從圖 4I–N 的縱軸推得果蠅離氣味出口的距離最大約 3 cm（※ 推論）。整套裝置放在 68×53×43 cm 的黑色瓦楞塑膠箱內，箱內實測 22.9 ± 0.6 °C、64 ± 12% 相對濕度，頂部有排氣臂防止氣味在箱內累積。

**氣味。** 乙酸乙酯（ethyl acetate, EA）與乙酸異戊酯（isoamyl acetate, IAAc），礦物油稀釋，各取 3 ml 放進 40 ml 玻璃瓶。濃度不是隨便挑的：作者先拿天真果蠅測三組濃度配對（EA 1:512 對 IAAc 1:512、兩者皆 1:1024、EA 1:512 對 IAAc 1:1024），挑出**不會引起天生偏好**的那一組——EA 1:512 搭 IAAc 1:1024（圖 S5F–I），後續全部實驗都用這一組。

**訓練。** 電擊組在與測驗場地尺寸相同的電擊場地裡進行（依 Scaplen et al. 2019 的設計，加上自製銅柵），氣流也維持 50 ml/min；先給一個氣味 2 分鐘不電，再給另一個氣味 2 分鐘並同時施加 **80 V**、每次 1.5 秒、每 5 秒一次的方波電擊，整組重複三次。蔗糖組在 1280 cm³ 的壓克力箱裡進行，訓練瓶內壁貼前一晚就鋪好並陰乾的濾紙（純水或 2 mol/l 蔗糖），箱內氣味流量 1.2 l/min；先在「水」瓶裡聞一個氣味 2 分鐘，再倒進「糖」瓶聞另一個氣味 2 分鐘，重複三次，全程在紅光下操作。**兩組都先濕飢餓 24 小時**——電擊組不需要飢餓，作者仍讓牠們挨餓，為的是讓兩組的動機狀態一致。

**測驗。** 訓練後 2 分鐘移入場地，每場 10 隻，一個基因型／條件一次測兩場。每次測驗 135 秒：前 15 秒只有空氣，之後兩個氣味同時送入。同一個基因型／條件的所有測驗在同一天完成，**而且每測一次就把「哪個氣味配 US」對調一次**；場地每次測驗後以純水擦拭並陰乾，氣味瓶每隔一次測驗更換。

**相位的定義是量出來的，不是訂出來的。** 作者先用天真 Canton-S（n ＝ 300）數每 5 秒的跨側次數：氣味開始後 5 秒那一格與 30 秒那一格相比顯著下降（P ＝ 0.0007），30 秒那一格與 90 秒那一格相比沒有顯著差異（P ＝ 0.06）。據此把測驗切成**無氣味期 0–15 s、探索期 20–45 s、抉擇期 45–135 s** 三段（統計節的定義；氣味開啟後的頭 5 秒刻意不算進探索期，以確保氣味已經充分擴散）。

**兩種 PI，一定要分開。**

| | 群體 PI（PI~group~） | 個體 PI（PI~indiv~） |
|---|---|---|
| 單位 | 一個場地（10 隻）、一幀一個值 | 一隻果蠅、一段時間一個值 |
| 算法 | （配對氣味側隻數 − 未配對側隻數）÷ 總隻數（式 1） | 把該隻果蠅每一幀的 ±1（在 CS+ 側為 +1、在 CS− 側為 −1）在時間區間 *T* 上平均（式 2、3），再對果蠅取平均（式 4） |
| 用在哪 | 圖 1F、1G、5A、5B 的時間曲線 | 圖 1L–Q、圖 4、圖 5C–J 的長條與散點 |
| 正負號 | **正值 ＝ 偏好配對氣味**（所以電擊組是負的） | 同左 |

> ⚠️ **方法節有一句話與上面這張表相反。** 統計小節在導入式 1 之前先寫「Memory was quantified with a preference index (PI); the proportion of flies that avoided shock-paired odor (or approached the sucrose-paired odor) minus the proportion that did not」——照字面，電擊組「避開」要算正值。但緊接著的式 1 把分子寫成 N₊ − N₋（配對側減未配對側），圖 1F 的電擊曲線也確實是負的。**本頁一律依式 1 與圖判讀**，那句文字敘述視為論文自身的筆誤（見第五節第 2 條）。

**五個行為指標的操作定義。** U 形迴轉與「近 port 停止」沿用 Ctrax（Branson et al. 2009）對急轉與停止的參數，另加兩個條件：U 形迴轉必須**起始於距中線 0.5 cm 以內、且頭部與中線的夾角小於 |90|°**，結束時頭部與中線的夾角比開始時大；近 port 停止必須發生在**距 port 0.9 cm 以內、且離 port 比離中線近**。停留時長（bout duration）＝從進入一側到離開該側的平均時間。離散型行為（U 形迴轉、近 port 停止、跨側次數）每 5 秒一格計數，停留時長每 15 秒一格——後者的理由寫在圖 3 的圖說，但原文只說到一半："Bout duration on each arena side was binned every 15 s, reflecting an average transition rate of less than one every 10 s in all groups"。**「所以 5 秒的格子會裝不下一次完整的停留」這一步是本庫補的**（※ 本庫推論），原文沒有寫出這個推論。

**排除規則與樣本數。** **整場測驗中一次都沒有跨過中線的果蠅，所有指標一律剔除**（因此被納入的果蠅在全程尺度上的個體 PI 必然嚴格介於 −1 與 +1 之間；但在某一個子區間裡仍可能是 ±1）。每個條件至少跑 8 個場地（即至少 8 次獨立測驗、80 隻果蠅）。統計在 GraphPad Prism 10.5.0 執行：常態性以 Shapiro–Wilk（t 檢定）或 D'Agostino–Pearson（ANOVA）檢查，變異數同質性以 Levene 檢定；兩因子 ANOVA 比較（場地側 × 相位），單因子 ANOVA 比較訓練條件，事後以 Tukey 多重比較；同一條件內的兩側或兩相位用成對 t 檢定，基因型之間用獨立樣本 t 檢定。主成分分析以七個每隻果蠅平均後的指標（標準化）執行，成分數由平行分析決定。**逐格實際採用的檢定、每格的 N 與排除隻數都在未取得的表 S2–S4：`？待查`。**

### 三、結果

#### 3.1 把 135 秒切成三段：這個切法建立在一個不顯著的檢定上

作者用天真 Canton-S（**n ＝ 300**，是全篇最大的一組）數每 5 秒跨越中線的次數。氣味開啟後第 5 秒那一格（圖 1B、1C 標為 a）與第 30 秒那一格（標為 b）相比，跨側次數顯著下降（圖 1C，**P ＝ 0.0007**）；第 30 秒那一格與第 90 秒那一格（標為 c）相比，**沒有顯著差異（圖 1D，P ＝ 0.06）**。改用 1 秒一格重算，結論相同（圖 S4）。作者據此宣告「探索結束、抉擇開始」，並把 45–135 s 當成一個同質的「抉擇期」，後續全部指標都在這三段上做比較。

**這一段的證據強度是本篇最弱的一環，而它撐著後面所有的分析。** 三個問題：(1) 0.06 不是「沒有變化」，而是「沒有測到變化」；(2) 圖 1B 的曲線在 bin b 之後仍在下降——從約 0.37 降到約 0.25（※ 從圖判讀），約是三分之一的降幅，與 a→b 的降幅（約 0.62→0.37）同一個量級；(3) 圖 1C、1D 的散點明顯是零膨脹的離散值（每 5 秒的跨側次數，多數果蠅是 0，少數到 8），這種分布用成對 *t* 檢定的檢定力本來就低——**不過這兩格實際用的是哪一種檢定，論文沒有在正文或圖說裡指明**，逐格的檢定清單在未取得的表 S2：`？待查`；此處依方法節「同一條件內的兩個時間格用成對 *t* 檢定」推定。**論文沒有報告效應量或信賴區間，也沒有說明這一格的檢定力。** 把 45–135 s 當成一個穩定的平台期可能低估了後段的行為變化（見第五節第 7 條）。

#### 3.2 兩種讀數下的記憶：群體曲線與個體分布說的不是同一件事

![圖 1：兩種果蠅品系的嗅覺記憶，以群體偏好曲線與個體偏好值兩種讀數呈現](../../assets/stea2026-fig1.jpg)

<small>圖片出處：Stea, Brown, Oramas et al. *J Exp Biol* 229: jeb253164 (2026)，Figure 1。© 2026 The Company of Biologists，**CC BY 4.0**，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13723394/)。</small>

> **原圖說（Figure 1）：** Olfactory memory in Canton-S and *w^1118^ Drosophila melanogaster*. Line graphs depict means±s.e.m. Bar graphs depict means with each dot representing values for a single fly. (A) Graphic of arena side transitions. (B) Comparing mean transitions per 5 s bin at different times of the test suggests distinct phases of exploration and choice. (C,D) Compared with the bin that began 5 s after odor exposure (labeled as bin a), mean transitions decreased 30 s after odor exposure (bin b) (C); compared with bin b, mean transitions did not decrease in the final bin of the test that began 90 s after odor exposure (bin c) (D). (E) Graphic of the training conditions and preference index (PI) used to assess memory: (i) control; (ii) odor–shock; (iii) odor–sucrose. The per-group PI visualizes average preference continuously over time (iv). A positive PI in trained groups indicates a preference for the conditioned stimulus (sucrose or shock). The PI index for naive flies is plotted relative to arena side A. Canton-S (F) and *w^1118^* (G) flies show increased mean group preference for the sucrose-paired odor and decreased preference for the shock-paired odor following the first 30 s of odor exposure. (H–K) PI per fly, averaged across frames for Canton-S (H,I) and *w^1118^* (J,K), depicts trends in preference over time across individual flies following shock or sucrose training. (L–Q) Memory was quantified by comparing the mean individual PI between the odor-off and choice phases. (L) Naive Canton-S flies did not develop a side preference by the post-choice period, regardless of which odor was presented on each side. (M) Shock-trained Canton-S flies avoided the shock-paired odor. (N) Sucrose-trained Canton-S flies preferred the odor paired with sucrose. (O) Naive *w^1118^* flies did not develop a side preference. (P) Shock-trained *w^1118^* flies avoided the shock-paired odor. (Q) Sucrose-trained *w^1118^* flies preferred the sucrose-paired odor. Asterisks denote significant differences (\*\*\*P<0.001, \*\*\*\*P<0.0001). Samples, statistical tests and detailed results are given in Table S2. Experimental replicate and fly exclusion details are given in Table S4.

**圖說中譯：** Canton-S 與 *w^1118^* 果蠅的嗅覺記憶。折線為平均值 ± 標準誤。長條為平均值，每個點是一隻果蠅的值。(A) 跨越場地中線的示意。(B) 比較測驗不同時間點每 5 秒的平均跨側次數，顯示探索與抉擇兩個不同的相位。(C,D) 與氣味開始後 5 秒的那一格（標為 a）相比，30 秒後（b 格）平均跨側次數下降 (C)；與 b 格相比，測驗最後那一格（氣味開始後 90 秒起，c 格）的平均跨側次數沒有下降 (D)。(E) 訓練條件與用來評估記憶的偏好指數（PI）示意：(i) 對照；(ii) 氣味—電擊；(iii) 氣味—蔗糖。每一組的 PI 連續呈現平均偏好隨時間的變化 (iv)。**訓練組的正 PI 表示偏好條件刺激（蔗糖或電擊）**。天真果蠅的 PI 以場地 A 側為基準繪製。Canton-S (F) 與 *w^1118^* (G) 果蠅在氣味暴露的前 30 秒之後，對蔗糖配對氣味的平均群體偏好上升、對電擊配對氣味的偏好下降。(H–K) 每隻果蠅的 PI（跨幀平均），Canton-S (H,I) 與 *w^1118^* (J,K)，顯示電擊或蔗糖訓練後個體之間偏好隨時間的趨勢。(L–Q) 記憶以「無氣味期與抉擇期的平均個體 PI 之差」量化。(L) 天真 Canton-S 沒有發展出側別偏好，不論哪個氣味放在哪一側。(M) 電擊訓練的 Canton-S 迴避電擊配對氣味。(N) 蔗糖訓練的 Canton-S 偏好與蔗糖配對的氣味。(O) 天真 *w^1118^* 沒有發展出側別偏好。(P) 電擊訓練的 *w^1118^* 迴避電擊配對氣味。(Q) 蔗糖訓練的 *w^1118^* 偏好蔗糖配對氣味。星號表示顯著差異（\*\*\*P<0.001、\*\*\*\*P<0.0001）。樣本、統計檢定與詳細結果見表 S2；實驗重複與果蠅排除細節見表 S4。

**解讀：**

1. **圖說裡的「正 PI 表示偏好條件刺激（蔗糖或電擊）」這一句，與同一張圖的 F、G 兩格直接牴觸。** 括號裡把電擊也列為「條件刺激」，照字面讀，電擊組的曲線應該是正的；而 F、G 兩格的紅色曲線全程在零以下，同一段圖說後面也寫「對電擊配對氣味的偏好下降」。真正成立的定義只有一個：**正值 ＝ 待在配對氣味那一側**，所以電擊組必然為負。本頁一律依此讀。
2. **F 格的電擊曲線不是一條平台。** Canton-S 的紅線在約 70 秒觸底（約 −0.65），之後**回升到測驗結束時的約 −0.35**（※ 從圖判讀），等於把最深的迴避還掉了將近一半；而 G 格的 *w^1118^* 紅線一路下降到約 −0.55，到結束都沒有轉向。**兩個基因型在抉擇期的時間走向是相反的**，而把 45–135 s 平均成一個數字之後，這個差別完全看不到——這正是本篇自己要反對的那種壓縮（見第五節第 7 條）。
3. **天真組的基線不是零。** F 格的灰線在抉擇期多落在約 −0.10 到 −0.25 之間（※ 從圖判讀，已用 300 dpi 放大核對；**但 60–75 s 一段一度回到接近 0**，所以它不是一條平穩的水平線），也就是說場地兩側並不等價。論文處理這件事的方式是每次測驗對調 US 配對的氣味；但圖 1L、1O 檢定的是「無氣味期 vs 抉擇期」，**正文與圖上都沒有報告任何一格「抉擇期的 PI 是否異於 0」的檢定**（逐格的檢定清單在未取得的表 S2，所以本頁只能說「沒有報告」，不能說「沒有做」）。以本篇的資料可以算而沒有算的量就是這一個：天真組的側別偏差有多大、方向是否固定。
4. **H–K 四張熱圖是本篇最有價值、也最少被正文用到的一格。** 以 H 格（電擊訓練的 Canton-S，94 隻）為例：下方約三分之二的列在抉擇期大片轉黑（PI ＝ −1，整段時間都待在無電擊側），**但上方約三分之一的列是大片鮮紅（PI ＝ +1，整段待在電擊配對氣味側）**（※ 從圖判讀，已用 300 dpi 放大核對；列的順序未標明依據）。正文對這四格的全部敘述只有一句 "Most Canton-S flies trained to associate an odor with shock demonstrated an increasing amount of time spent avoiding the paired odor"，**沒有報告這個雙峰分布的任何統計**。（**2026-12-06 驗收更正**：本條原本把正文那句「多數果蠅都學會了，不是少數強學習者撐起來的」算成對 H–K 的解讀。回查原文後不成立：那句話是針對**圖 S7**（每座場地內逐隻果蠅的平均 PI）與圖 1F,G 寫的，不是針對 H–K。更值得注意的是，正文說的「most flies」與熱圖上約三分之一整段貼在相反端之間本來就有張力，而論文沒有討論。）

   **一個算不攏的地方，本頁不裁。** 若 H 格真是約三分之一整段 +1、三分之二整段 −1，群體 PI 應落在 −0.33 上下，而圖 1F 的電擊曲線在抉擇期是約 −0.45 到 −0.65（※ 皆從圖判讀）。兩者對不攏至少有三個可能：**(a) 兩個量的定義本來就不同**——圖 1F 是逐幀計算的「場地內人數差／總數」（式 1），圖 1H 是每隻果蠅的累積時間；**(b) 本頁對紅色列比例的判讀偏高**（熱圖前段紅黑交雜，紅色要到抉擇期後段才連成片）；**(c) 熱圖的列並非只有 ±1 兩種值**，中間色階的列也佔了一部分。本篇公開的原始資料可以直接算出正確比例：`？待查`。本庫另一篇以個體行為分布為主題的來源 [[s-manna-2026-learning-individuality]] 正是在量這種形狀；兩篇在此處可以接上（見第六節）。
5. **I 格（蔗糖訓練）的藍色比 H 格的紅色均勻得多**——多數列整段都是深藍。合起來看：**電擊記憶在個體層次上是分裂的，蔗糖記憶是一致的**，而兩者的群體 PI 絕對值相近（抉擇期的多數時間約 0.45–0.65 對約 0.35–0.50，※ 從圖 1F 判讀）。這是「同樣的平均分數可以來自兩種完全不同的個體分布」的一個乾淨實例，可直接接到 [[c-performance-index]] 的陷阱清單。
6. **L–Q 六格的「無氣味期」基線有一個結構性的問題。** 無氣味期只有 15 秒，而個體 PI 是那段時間內 ±1 的平均；方法節自己說明，在子區間內「沒有跨過側」的果蠅會得到 ±1。所以 L–Q 的左欄散點大量堆在 +1 與 −1 兩端（圖上可見），**它量到的有一部分是「15 秒內有沒有機會跨側」，不是氣味前的偏好**。這使得「抉擇期 vs 無氣味期」的成對比較有一個不對稱的基線：右欄的時間窗是左欄的六倍長。

**兩個基因型的記憶都成立，但強度不同。** 個體 PI 的無氣味期 → 抉擇期變化：Canton-S 電擊組由約 −0.05 降到約 −0.50（圖 1M，P < 0.0001）、蔗糖組由約 −0.05 升到約 +0.37（圖 1N，P < 0.0001）；*w^1118^* 電擊組由約 −0.05 降到約 −0.38（圖 1P，P < 0.0001）、蔗糖組由約 0 升到約 +0.22（圖 1Q，**P ＝ 0.007**，是六格中唯一只有三顆星的一格——**而圖 1 的圖說只定義了 `***P<0.001` 與 `****P<0.0001`，P ＝ 0.007 兩者都不符**，見第五節第 3 條）。天真組兩個基因型都不顯著（圖 1L，P ＝ 0.19；圖 1O，P ＝ 0.11）。**各格的柱高皆 ※ 從圖判讀；論文正文只給 P 值，沒有給任何一格的平均值。**

**氣味專一性的那一段，結果比正文的語氣更不整齊。** 作者把兩個互換的配對拆開來各自檢定（圖 S8，本庫未取得圖，但正文給了 P 值）：電擊訓練的兩個基因型對兩個氣味都成立（Canton-S：EA P < 0.0001、IAAc P ＝ 0.02；*w^1118^*：EA P ＝ 0.02、IAAc P ＝ 0.0004）。**蔗糖那一半則各只成立一半，而且兩個基因型的方向相反**：Canton-S 只有在糖配 EA 時顯著（P < 0.0001），配 IAAc 時不顯著（P ＝ 0.22）；*w^1118^* 剛好相反，只有在糖配 IAAc 時顯著（P ＝ 0.004），配 EA 時不顯著（P ＝ 0.18）。作者的結論寫得很保留——記憶的行為表現「可能取決於所用的氣味、以及氣味如何與非條件刺激和遺傳背景交互作用」。**本庫要補一句論文沒有說的：圖 1N 與 1Q 的整體顯著，是兩個互換組平均之後才出現的；拆開來看，欲求記憶在每一個基因型裡都只有一個氣味方向成立。** 本篇後續的全部蔗糖結果（圖 2–5）都建立在合併之後的資料上。

#### 3.3 區域移動距離：訓練改變了整體活動量，而兩側的差異另外存在

![圖 2：各側移動距離，分天真、電擊與蔗糖三種訓練、兩個基因型](../../assets/stea2026-fig2.jpg)

<small>圖片出處：Stea, Brown, Oramas et al. *J Exp Biol* 229: jeb253164 (2026)，Figure 2。© 2026 The Company of Biologists，**CC BY 4.0**，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13723394/)。</small>

> **原圖說（Figure 2）：** Regional distance traveled reflects memory. (A–L) Distance traveled per region was normalized to the number of flies occupying each region across each video frame. Line graphs depict mean±s.e.m distance traveled per 5 s time bin. Bar graphs depict mean distance traveled across each experimental phase and dots represent total distance traveled within a phase by each fly. Neither naive Canton-S (A,B) nor *w^1118^* (C,D) flies traveled more on either side over time. Shock-trained Canton-S (E,F) and *w^1118^* (G,H) flies traveled less on the side containing the shock-paired odor over time. Sucrose-trained Canton-S (I,J) and *w^1118^* (K,L) flies traveled more on the side containing the sucrose-paired odor. Asterisks denote significant differences (\*P<0.05, \*\*P<0.01, \*\*\*P<0.001, \*\*\*\*P<0.0001). Samples, statistical tests and detailed results are given in Table S2. Experimental replicate and fly exclusion details are given in Table S4. EA, ethyl acetate; IAAc, isoamyl acetate.

**圖說中譯：** 區域移動距離反映記憶。(A–L) 每個區域的移動距離已除以該幀佔據該區域的果蠅數做標準化。折線為每 5 秒一格的平均移動距離 ± 標準誤。長條為各實驗相位的平均移動距離，點代表每一隻果蠅在一個相位內的**總**移動距離。天真的 Canton-S (A,B) 與 *w^1118^* (C,D) 都沒有在某一側移動得較多。電擊訓練的 Canton-S (E,F) 與 *w^1118^* (G,H) 隨時間在電擊配對氣味那一側移動得較少。蔗糖訓練的 Canton-S (I,J) 與 *w^1118^* (K,L) 在蔗糖配對氣味那一側移動得較多。星號表示顯著差異（\*P<0.05、\*\*P<0.01、\*\*\*P<0.001、\*\*\*\*P<0.0001）。樣本、統計檢定與詳細結果見表 S2；實驗重複與果蠅排除細節見表 S4。EA，乙酸乙酯；IAAc，乙酸異戊酯。

**解讀：**

1. **⚠️ 圖說說散點是「一個相位內的**總**移動距離」，而圖自己的縱軸標題寫的是「**平均**移動距離」。** 六格長條圖（B、D、F、H、J、L）的縱軸都標 "Average distance moved (cm)"、上限 8 cm，而圖說寫 "Bar graphs depict mean distance traveled across each experimental phase and dots represent **total** distance traveled within a phase by each fly"。**兩者直接互斥，而且不必靠推算就看得出來。** 量級也站在縱軸這一邊：折線圖每 5 秒一格約 1–2 cm，抉擇期有 90 秒、即 18 格，真正的總距離應在 20 cm 上下，而長條只有 1 cm 上下（F 格三個相位約 1.9／1.5／1.1 cm，※ 從圖判讀，已用 300 dpi 放大核對）。**本頁一律依縱軸判讀：長條與散點都是每 5 秒一格的平均。** 散點究竟是「該相位內各格的平均」還是別的算法，論文沒有寫，正確答案在未取得的補充表或公開原始資料裡：`？待查`。若照圖說字面讀，無氣味期（3 格）與抉擇期（18 格）的長條根本不可並比。
2. **這張圖同時量到兩件不同的事，而論文只強調其中一件。** 兩側的差異是本圖的主角；但 S11 那一段（正文第 7 頁）另外報告：電擊訓練讓整體活動**下降**（Canton-S 與 *w^1118^* 都是 P < 0.0001），蔗糖訓練讓整體活動**上升**（Canton-S P < 0.0001、*w^1118^* P ＝ 0.002）。作者自己點出這個對比很關鍵——**兩種訓練對整體活動的作用相反，兩側的差異卻方向一致**，所以兩側差異不能被解釋成單純的活動量改變。
3. **無氣味期就已經有差了，而論文給的兩個解釋有一個站不住。** 電擊組在還沒放氣味的 0–15 秒就在「將來會放電擊氣味」的那一側走得少（Canton-S P ＝ 0.03、*w^1118^* P ＝ 0.003）。原文提的兩個可能是「殘留的微量氣味」或「電擊訓練果蠅整體活動下降」。**第二個解釋在邏輯上不成立**：這裡比較的是同一批果蠅的兩側，整體活動下降會同時壓低兩側，不會造成左右不對稱（※ 本庫推論，論文未討論）。**殘留氣味這個解釋本頁也沒有把握**（※ 本庫推論，以下兩個方向論文都沒有討論）：一方面，同一條管路固定送同一個氣味，殘留會固定偏向**某個氣味**；另一方面，圖 2 的長條是按「配對側／未配對側」而不是按氣味分組的，而配對關係每次測驗對調，**所以固定在某個氣味上的殘留，在這種分組下反而應該被平均掉**。要分辨這兩者，需要把資料改按氣味分組重畫一次，而這正是公開原始資料做得到的事。
4. **差距隨相位放大，可以算出論文沒報的比值。** 以圖 2F（電擊 Canton-S）為例，電擊側／無電擊側的比值在三個相位分別約為 0.84、0.63、0.55（1.6/1.9、0.95/1.5、0.6/1.1，※ 從圖判讀）。論文只寫「差異在抉擇期最大」，沒有給任何一個數字。
5. **蔗糖組在無氣味期的方向與後面相反。** Canton-S 蔗糖組在無氣味期是「**無**糖側走得多」（P ＝ 0.02），到探索期與抉擇期翻轉為「糖側走得多」（P ＝ 0.02、P < 0.0001）。*w^1118^* 的無氣味期則無差異（P ＝ 0.22）。**同一個指標在同一組果蠅身上換了方向**，而正文只平鋪直敘地報告，沒有討論它對第 3 點的解釋有什麼影響。

#### 3.4 停留時長：本篇差異最大的指標，但它被格子的長度截頂

![圖 3：各側的平均停留時長，三種訓練、兩個基因型](../../assets/stea2026-fig3.jpg)

<small>圖片出處：Stea, Brown, Oramas et al. *J Exp Biol* 229: jeb253164 (2026)，Figure 3。© 2026 The Company of Biologists，**CC BY 4.0**，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13723394/)。</small>

> **原圖說（Figure 3）：** Bout duration reflects memory. Bout duration on each arena side was binned every 15 s, reflecting an average transition rate of less than one every 10 s in all groups (Fig. S12). Line graphs depict mean±s.e.m. bout duration per 15 s bin and bar graphs depict mean bout duration per bin in the choice phase, where each dot represents the mean bout duration per bin of a single fly. Neither naive Canton-S (A,B) or *w^1118^* (C,D) flies waited longer to transition from either side over time. Shock-trained Canton-S (E,F) and *w^1118^* (G,H) flies waited longer to transition out of the odor without shock pairing over time. Sucrose-trained Canton-S (I,J) and *w^1118^* (K,L) flies waited longer to transition out of the sucrose-paired odor over time. Asterisks denote significant differences (\*P<0.05, \*\*P<0.01, \*\*\*\*P<0.0001). Samples, statistical tests and detailed results are given in Table S2. Experimental replicate and fly exclusion details are given in Table S4.

**圖說中譯：** 停留時長反映記憶。各側的停留時長每 15 秒一格，這個格子長度反映了所有組別的平均跨側率都低於每 10 秒一次（圖 S12）。折線為每 15 秒一格的平均停留時長 ± 標準誤；長條為**抉擇期**內每格的平均停留時長，每個點是一隻果蠅的每格平均。天真的 Canton-S (A,B) 與 *w^1118^* (C,D) 都沒有在某一側等得比較久才跨側。電擊訓練的 Canton-S (E,F) 與 *w^1118^* (G,H) 隨時間在**沒有**配電擊的氣味側等得比較久。蔗糖訓練的 Canton-S (I,J) 與 *w^1118^* (K,L) 隨時間在蔗糖配對氣味側等得比較久。星號表示顯著差異（\*P<0.05、\*\*P<0.01、\*\*\*\*P<0.0001）。樣本、統計檢定與詳細結果見表 S2；實驗重複與果蠅排除細節見表 S4。

**解讀：**

1. **⚠️ 圖說說長條只畫抉擇期，而圖上每一格都有三組長條**（無氣味期、探索期、抉擇期），正文也逐一報告了三個相位的 P 值。圖說的「in the choice phase」與圖不符。
2. **全篇最重要的視覺陷阱在這張圖上：停留時長被 15 秒的格子截頂。** 停留時長是在 15 秒的格子內計算的，所以單一個值不可能超過 15 秒。B、D、F、H、J、L 六格的散點**大量堆積在縱軸頂端的 15**（圖上一眼可見），意思是那些果蠅在該格內一次也沒有跨側——牠們真正的停留時長是「至少 15 秒」，而不是「15 秒」。**因此這張圖的所有平均值都是被低估的下界，而且偏好側被壓縮得比非偏好側更嚴重**（因為偏好側的停留本來就長）。論文沒有提到這個上限截尾，也沒有改用存活分析之類處理截尾資料的方法。
3. **E 格與 G 格顯示的是「分離」而不是「一側變化」。** Canton-S 電擊組的兩條線從約 6 秒起分開，無電擊側升到約 11 秒、電擊側降到約 3 秒（※ 從圖判讀）；也就是說兩側**都在變**，方向相反。論文的敘述（「在沒有配電擊的氣味側等得比較久」）只講了其中一半。
4. **顯著性的樣態在兩個基因型之間不同。** 電擊組：Canton-S 的探索期與抉擇期都是 P < 0.0001；*w^1118^* 探索期 P ＝ 0.008、抉擇期 P < 0.0001。蔗糖組：Canton-S 三個相位分別為 P ＝ 0.04（**無氣味期就已顯著，而且方向與後面相反**——糖側的停留反而較短）、0.006、< 0.0001；*w^1118^* 為 P ＝ 0.67、< 0.0001、< 0.0001。**Canton-S 蔗糖組在無氣味期的反向顯著，與圖 2 的第 5 點是同一個現象在另一個指標上的重現**，兩處合起來說明氣味開啟之前兩側就不等價。
5. **跨側次數本身不是一個好指標，而這是論文自己做出來的結論。** 作者原本假設訓練過的果蠅會減少跨側；結果電擊組確實減少（圖 S12G–J，四項皆 P < 0.0001），**蔗糖組卻幾乎沒有減少**（S12G P ＝ 0.99、S12H P ＝ 0.99、S12I P ＝ 0.99，只有 S12J 的總次數 P ＝ 0.03）。作者的解釋是蔗糖訓練同時提高了整體活動量，兩個效果互相抵銷。**這等於說「跨側次數」這個 Chabaud et al. 2010 用過的指標混入了運動量**，而停留時長因為是「每次停留多久」而不是「停留幾次」，受運動量的影響可能較小（**※ 本庫推論**；原文只寫 "To further assess transitions as a metric of choice"，沒有說過停留時長比較不受運動量影響，也沒有把它寫成建議）。

#### 3.5 決定之後的三個行為，以及把七個指標壓成兩個軸

![圖 4：U 形迴轉、離氣味出口的距離、近出口停止次數，以及七個指標的主成分分析](../../assets/stea2026-fig4.jpg)

<small>圖片出處：Stea, Brown, Oramas et al. *J Exp Biol* 229: jeb253164 (2026)，Figure 4。© 2026 The Company of Biologists，**CC BY 4.0**，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13723394/)。</small>

> **原圖說（Figure 4）：** Behaviors reflect memory-based decisions. Bar graphs depict means across flies and dots depict values of individual flies. (A) Graphic depiction of a U-turn. (B–G) Naive flies did not make more U-turns on either side, while trained flies made more U-turns when occupying the arena side containing the preferred odor stimulus (sucrose paired or no-shock paired), except for shock-trained *w^1118^* flies. (H) Graphic depiction of the distance to an odor port on a given arena side. (I–N) Naive flies did not stay closer to either port, but trained flies stayed closer to the port emitting the preferred odor. (O) Graphic depiction of a stop close to an odor port. (P–U) Naive flies did not make more stops close to either odor port, but trained flies made more stops close to the preferred odor stimulus. (V,X) Principal component scores of individual Canton-S (V) and *w^1118^* (X) flies depict behavioral variability between sucrose- and shock-trained groups. (W,Y) Loadings depict how individual behaviors of Canton-S (W) and *w^1118^* (Y) flies group to form the principal components of odor preference (PC1) and exploration (PC2). Each behavior included in the principal component analysis (PCA) showed a memory-dependent difference between arena sides (B–U). When occupying the side containing the conditioned odor stimulus (CS+), behaviors that correlated with a learned preference included the average distance from the source of the odor (odor port distance), the number of stops made close to the CS+ odor port, and the number of U-turns away from the alternative odor. Distance traveled on the CS+ side correlated more with preference in *w^1118^* flies than in Canton-S flies. Behaviors that correlated least with preference were the total number of arena side transitions made and average bout duration on the CS+ odor side, with greater transitions and lower average bout durations reflecting a less clear odor preference. Asterisks denote significant differences (\*P<0.05, \*\*\*P<0.001, \*\*\*\*P<0.0001). Samples, statistical tests and detailed results are given in Table S2. Experimental replicate and fly exclusion details are given in Table S4.

**圖說中譯：** 這些行為反映以記憶為基礎的決定。長條為跨果蠅的平均值，點為個別果蠅的值。(A) U 形迴轉示意。(B–G) 天真果蠅沒有在某一側做較多 U 形迴轉；訓練過的果蠅在「含有偏好氣味刺激（蔗糖配對或無電擊配對）的那一側」做較多 U 形迴轉，**電擊訓練的 *w^1118^* 除外**。(H) 某一側上「離氣味出口的距離」示意。(I–N) 天真果蠅沒有靠任一出口較近，訓練過的果蠅待得離送出偏好氣味的出口較近。(O) 近出口停止示意。(P–U) 天真果蠅沒有在任一出口附近停得較多，訓練過的果蠅在偏好氣味那一側停得較多。(V,X) Canton-S (V) 與 *w^1118^* (X) 個別果蠅的主成分分數，顯示蔗糖組與電擊組之間的行為變異。(W,Y) 載荷圖顯示 Canton-S (W) 與 *w^1118^* (Y) 的個別行為如何組成「氣味偏好」（PC1）與「探索」（PC2）兩個主成分。納入主成分分析（PCA）的每一個行為在兩側之間都有依賴記憶的差異 (B–U)。當果蠅待在含條件刺激氣味（CS+）的那一側時，與習得偏好相關的行為包括：離氣味來源的平均距離（出口距離）、在 CS+ 出口附近停止的次數，以及**離開另一個氣味**的 U 形迴轉次數。在 CS+ 側的移動距離，在 *w^1118^* 比在 Canton-S 更與偏好相關。與偏好相關性最低的行為是跨側總次數與 CS+ 側的平均停留時長，兩者中「跨側較多、平均停留較短」反映偏好較不明確。星號表示顯著差異（\*P<0.05、\*\*\*P<0.001、\*\*\*\*P<0.0001）。樣本、統計檢定與詳細結果見表 S2；實驗重複與果蠅排除細節見表 S4。

**解讀：**

1. **三個指標的效應量在兩個基因型之間差了好幾倍，而論文用「similarly」一詞帶過。** 離出口距離（圖 4I–N，※ 全部從圖判讀）：Canton-S 電擊組無電擊側約 0.95 cm、電擊側約 1.85 cm，**差約 0.9 cm**；*w^1118^* 電擊組約 0.85 對 1.1 cm，**差約 0.25 cm**。Canton-S 蔗糖組約 1.4 對 0.78 cm（差約 0.6 cm），*w^1118^* 蔗糖組約 0.95 對 0.85 cm（**差約 0.1 cm**，P ＝ 0.04）。**圖 4N 的差距只有圖 4K 的六分之一左右**，兩者卻都被寫成「待得離偏好氣味的出口較近」。這是本篇可以算、而沒有算的第一個量。
2. **U 形迴轉有一格方向不成立，而圖說比正文誠實。** 電擊訓練的 *w^1118^* 在兩側的 U 形迴轉沒有差異（圖 4F，P ＝ 0.16）。圖說明寫「except for shock-trained *w^1118^* flies」，正文也寫了（並猜測是因為該組整體運動量下降更多，引圖 S11C、S11E）。**所以「訓練過的果蠅會在偏好側多做 U 形迴轉」這句話，在四個訓練組裡只有三組成立。**
3. **PC1 的正負號在 V 與 X 兩格代表相反的意思，圖上沒有任何提示。** Canton-S（V 格）的電擊組（紅）集中在 PC1 > 0 一側；*w^1118^*（X 格）的電擊組（紅）集中在 PC1 < 0 一側。對應的載荷圖也整個翻過來：W 格的「出口距離」載荷在 PC1 正方向，Y 格的同一個載荷在 PC1 負方向。**這是主成分符號不定性的直接後果**，不是生物學差異；跨兩格比較 PC1 分數的大小或正負，會得到相反的結論。論文沒有提醒這一點。
4. **PCA 的輸入包含個體 PI 本身，所以「PC1 代表偏好」有一部分是定義使然。** 方法節列出的七個輸入是：個體 PI、跨側次數、停留時長、移動距離、U 形迴轉、出口距離、近出口停止次數。PI 既是輸入、又是用來詮釋 PC1 的參照，**PC1 與 PI 高度相關幾乎是必然的**。真正有資訊量的是另一件事：出口距離與 PI 的載荷幾乎共線（W 格），表示它可以當成 PI 的替代讀數。
5. **PC1 ＋ PC2 的解釋量可以驗算，而論文的「約 71%」是對的。** Canton-S：49.01 ＋ 22.02 ＝ **71.03%**；*w^1118^*：49.51 ＋ 22.13 ＝ **71.64%**。兩者的對應成分解釋量差距都在 0.5 個百分點以內。
6. **論文沒有報告 PCA 的任何統計檢定。** V、X 兩格呈現的是兩群點，正文的描述是「電擊組看起來比蔗糖組更一致（behave more uniformly）」——**這是一個關於離散程度的宣稱，而論文既沒有給兩組在 PC1 上的平均差，也沒有給變異數或分類正確率**。以本篇公開的原始資料可以算，但論文沒算（這是本庫判準第六條的典型情形：拿論文自己的數字算出它沒報告的量）。
7. **近出口停止次數是零膨脹最嚴重的一個指標。** P–U 六格的縱軸是 0–10 的整數計數，長條高度多在 0.2–1.8 之間（※ 從圖判讀），意思是多數果蠅在整個抉擇期一次都沒有在出口附近停下來。**以成對 *t* 檢定處理這種分布，P 值會相當依賴少數幾隻停很多次的果蠅**；實際用了什麼檢定寫在未取得的表 S2：`？待查`。

#### 3.6 *dunce*：陰性對照成立，但「完全沒有抉擇行為」不成立

![圖 5：dunce 突變株與 Canton-S 在抉擇期的偏好與三個抉擇行為比較](../../assets/stea2026-fig5.jpg)

<small>圖片出處：Stea, Brown, Oramas et al. *J Exp Biol* 229: jeb253164 (2026)，Figure 5。© 2026 The Company of Biologists，**CC BY 4.0**，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13723394/)。</small>

> **原圖說（Figure 5）：** *dunce* mutants exhibit blunted learning and post-choice behaviors. PI and behaviors in the choice phase were compared between wild-type Canton-S flies and *dunce* mutants. Line graphs depict mean±s.e.m group PI. Bar graphs depict means with dots representing values of individual flies. (A,B) Average group PI over time for the shock-paired (A) and sucrose-paired (B) odors by each genotype. (C–F) Shock-trained Canton-S flies exhibited greater individual preference for the odor without shock pairing (C) and more robust choice behavior by making fewer U-turns on the shock-paired odor side (D), staying farther away from the shock-paired odor (E) and making fewer stops close to the shock-paired odor port (F) than shock-trained *dunce* flies. (G–J) Sucrose-trained Canton-S flies exhibited greater individual preference for the sucrose-paired odor (G) and more robust choice behavior by making more U-turns on the sucrose-paired odor side (H), staying closer to the source of the sucrose-paired odor (I) and more frequently stopping close to the sucrose-paired odor port (J) than sucrose-trained *dunce* flies. Asterisks denote significant differences (\*P<0.05, \*\*P<0.01, \*\*\*P<0.001, \*\*\*\*P<0.0001). Samples, statistical tests and detailed results are given in Table S2. Experimental replicate and fly exclusion details are given in Table S4.

**圖說中譯：** *dunce* 突變株的學習與抉擇後行為都變鈍。抉擇期的 PI 與各項行為在野生型 Canton-S 與 *dunce* 突變株之間比較。折線為群體 PI 的平均值 ± 標準誤。長條為平均值，點為個別果蠅的值。(A,B) 兩個基因型對電擊配對氣味 (A) 與蔗糖配對氣味 (B) 的群體 PI 隨時間變化。(C–F) 電擊訓練的 Canton-S 比電擊訓練的 *dunce* 表現出更強的「偏好無電擊配對氣味」(C)，以及更明確的抉擇行為——在**電擊配對氣味側**做較少 U 形迴轉 (D)、離電擊配對氣味較遠 (E)、在電擊配對氣味出口附近停得較少 (F)。(G–J) 蔗糖訓練的 Canton-S 比蔗糖訓練的 *dunce* 表現出更強的「偏好蔗糖配對氣味」(G)，以及更明確的抉擇行為——在蔗糖配對氣味側做較多 U 形迴轉 (H)、待得離蔗糖配對氣味來源較近 (I)、更常在蔗糖配對氣味出口附近停下 (J)。星號表示顯著差異（\*P<0.05、\*\*P<0.01、\*\*\*P<0.001、\*\*\*\*P<0.0001）。樣本、統計檢定與詳細結果見表 S2；實驗重複與果蠅排除細節見表 S4。

**解讀：**

1. **⚠️ D、E、F 三格的圖說把側別寫反了，正文才是對的。** 正文（PDF 第 10 頁，以 `pdftotext -f 10` 核對）寫的是：Canton-S「在**沒有**配電擊的氣味那一側做較多 U 形迴轉（圖 5D，P ＝ 0.02）、離**無電擊**配對氣味的出口較近（圖 5E，P < 0.0001）、在**無電擊**配對出口附近停得較多（圖 5F，P < 0.0001）」。圖上三格的方向與正文一致：Canton-S 的 U 形迴轉約 0.055、*dunce* 約 0.03（圖 5D）；Canton-S 的出口距離約 1.05 cm、*dunce* 約 1.25 cm（圖 5E）；Canton-S 的停止次數約 2.2、*dunce* 約 0.7（圖 5F）（皆 ※ 從圖判讀）。**若圖說成立（量的是電擊側），學得好的 Canton-S 應該 U 形迴轉較少、距離較遠、停止較少，三格的高低全部要反過來——與圖不符。** 對照組 G–J 四格的圖說則與正文一致。這是論文自身的不一致，本庫只記錄。
2. **效應的大小可以算，而論文只給 P 值。** 電擊記憶：Canton-S 的個體 PI 約 −0.50、*dunce* 約 −0.12（圖 5C，※ 從圖判讀），**也就是說 *dunce* 還保留了約四分之一的迴避強度**。蔗糖記憶：Canton-S 約 +0.17、*dunce* 約 +0.02（圖 5G）。
3. **「沒有抉擇行為」與資料不符，分寸要照正文與圖 S13 寫。** 圖 S13 的組內比較（無氣味期 vs 抉擇期）：Canton-S 電擊 P < 0.0001、蔗糖 P ＝ 0.009；***dunce* 電擊 P ＝ 0.004（仍然顯著）**、蔗糖 P ＝ 0.20（不顯著）。所以正確的描述是「*dunce* 的電擊記憶顯著變弱但沒有消失，蔗糖記憶測不到」。摘要寫成 "displayed no choice behavior"，比結果強。
4. **出口距離的 P 值與效應量嚴重脫鉤。** 圖 5I（蔗糖）的兩組差距只有約 0.1 cm（1.15 對 1.25 cm，※ 從圖判讀），P 卻 < 0.0001——那是因為兩組各有 120 與 108 隻果蠅。**以本篇自己的尺度看，0.1 cm 只有「近出口」判準（0.9 cm）的九分之一**。引用這一格時必須連效應量一起寫，否則會把它讀成與圖 5E（差約 0.2 cm）或圖 4K（差約 0.6 cm）同一個量級的效果。
5. **圖 5B 的 Canton-S 蔗糖曲線比圖 1F 的低一截。** 圖 1F 的 Canton-S 蔗糖組在抉擇期約 +0.25 到 +0.55、多數時間在 +0.35–0.50（※ 從圖判讀，已用 300 dpi 放大核對），圖 5B 的同一基因型同一訓練只到約 +0.15–0.25（※ 從圖判讀）。兩張圖是不同批次（n 分別為 109 與 120），論文沒有並列也沒有討論。**這是本庫在多篇來源上反覆遇到的同一件事：同一實驗室、同一協定的野生型基線在不同批次之間可以差一半**（可比對 [[s-yan-2026-pam-dpm-sleep-ltm]] 與 [[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]] 的同型註記）。**所以本篇的跨圖效果量比較做不到。**
6. ***dunce* 本身的運動能力沒有被量。** 三個抉擇指標中有兩個（U 形迴轉、近出口停止）直接依賴運動；U 形迴轉雖已除以移動距離標準化，但近出口停止次數沒有。**論文沒有報告 *dunce* 的整體移動距離**（圖 S11 只有 Canton-S 與 *w^1118^* 的訓練組對天真組），所以「*dunce* 的抉擇行為較弱」裡有多少來自運動差異，本篇答不出來（※ 本庫稽核，見第五節第 6 條）。

### 四、討論

**主張一：集體的選擇在氣味開始後 30 秒內完成，而且獎賞與懲罰一樣快。** 證據是圖 1B–D 的跨側次數轉折與圖 1F、1G 的曲線走向。作者把這個 30 秒接到 Ichinose and Tanimoto（2016）在電擊訓練果蠅身上報告的決策速度上，並說本篇顯示欲求制約之後的選擇也在同一個時間尺度內發生。**強度：中等。** 兩個限制：30 秒這個數字來自**天真**果蠅的跨側次數（圖 1B 的 n ＝ 300 全部是沒受訓的），不是從訓練組的 PI 曲線上估出來的；而「獎賞與懲罰一樣快」則沒有任何直接比較兩者潛伏期的檢定。

**主張二：這五種行為構成兩種不同的「記憶的樣子」。** 作者的歸納是：電擊訓練在行為上表現為**離開氣味來源更遠**，蔗糖訓練表現為**更多朝向配對氣味的 U 形迴轉與更靠近出口的停留**；並推測蔗糖組可能是在氣味來源附近做覓食／搜尋，電擊組則是盡可能遠離。**強度：這是本篇最紮實的一段，但推論的語氣要照原文保留。** 原文用的是 "may have engaged in foraging or seeking behavior"、"may have attempted to get as far as possible"——**作者據此認為**兩種訓練留下不同的行為策略，而不是證明了這一點。支持它的是圖 4 的十八格兩側比較（**其中十一格顯著**；不顯著的七格是 B ＝ 0.16、E ＝ 0.32、F ＝ 0.16、I ＝ 0.13、L ＝ 0.57、P ＝ 0.052、S ＝ 0.90，**四格天真組不顯著是預期之內的陰性對照，另外三格 E、F、P 則是 *w^1118^* 與 Canton-S 的落差**，作者自己把 F 格歸因於 *w^1118^* 的整體活動下降更多）與 PCA 的載荷方向。

**主張三：即使集體的選擇已經做成，個別果蠅仍持續在兩個氣味之間來回。** 證據是圖 S12 顯示跨側次數在電擊組下降但不歸零，而停留時長在兩側朝相反方向變化。作者把這一點接到 Modi et al.（2023）的結果——果蠅表現嗅覺記憶需要能夠在兩個氣味之間比較，並據此認為來回穿梭本身就是「記憶的提取過程」的一部分。**強度：中等偏弱。** 本篇沒有操作這件事（例如把其中一側的氣味移除），所以「來回是為了比較」仍是對相關資料的一種詮釋。

**主張四：這套作業可以用來篩檢影響記憶的基因。** 證據是 *dunce* 在 PI 與三個抉擇指標上全面變弱。**強度：成立，但只有一個突變株、一個等位基因，而且缺少天真 *dunce* 的對照。**

**與本庫其他來源的關係：本篇沒有提出任何與既有頁面牴觸的主張，所以不開跨來源矛盾。** 它與本庫的接點集中在三處：讀數（[[c-performance-index]]）、裝置（[[e-t-maze]]、[[e-olfactory-arena]]）、以及 *dunce* 這個陰性對照（[[e-dunce]]）。另有一處是作者自己點出的——本篇的蔗糖訓練程序取自 Kaun et al. 2011 與 Vogt et al. 2014（即 [[s-vogt-2014-shared-visual-olfactory-circuits]]），所以本篇的欲求訓練與本庫那一篇的糖訓練是同一個傳承。

### 五、問題與限制

1. **摘要的 *dunce* 結論比結果強。** 摘要寫 "displayed no choice behavior"，而圖 S13C 顯示 *dunce* 的電擊記憶仍然顯著（P ＝ 0.004），只有蔗糖那一半測不到（P ＝ 0.20）。引用本篇當「*dunce* 在新作業上完全失效」的證據是錯的。
2. **方法節關於 PI 方向的那句文字與式 1 相反**（見第二節的警告框）。照文字讀，電擊組的 PI 應為正；照式 1 與圖讀，為負。**互斥的只有這一組。**（**2026-12-06 驗收更正**：本條原本還把圖 1E 的圖說算成第三處敘述、說「三處裡有兩處互斥」。回查原文後不成立：圖說寫 "A positive PI in trained groups indicates a preference for the conditioned stimulus (sucrose or shock)"，意思是「正值＝偏好那個被配對的氣味」，**與式 1 同向**，後面說電擊組的偏好「下降」也與之一致。該圖說真正的問題只是**把 US（糖或電擊）寫進了 "conditioned stimulus" 的括號裡**，是用詞含糊，不是方向矛盾。）
3. **電壓在方法節與結果節差了一千倍。** 方法節寫 "80 V shocks"（第 2 頁），結果節寫 "three successive 2 min sessions of 80 mV shock"（第 6 頁）。80 V 與本庫其他嫌惡制約來源同一個量級，80 mV 不可能造成迴避，所以結果節那一處應為筆誤；但論文沒有勘誤。

   **同類還有一處：圖 1Q 的星號與該圖說自己的定義對不上。** 圖 1 圖說寫 "Asterisks denote significant differences (***P<0.001, ****P<0.0001)"，只定義了三顆與四顆星；而圖 1Q（*w^1118^* 蔗糖組）標的是 `***`，正文給的卻是 **P ＝ 0.007**。按圖說的定義，P ＝ 0.007 既不滿足 `***`（P<0.001）、也沒有對應的符號可用（圖 1 沒有定義 `**`）。**本頁一律以正文的 P 值為準**（本篇其他圖的圖說有定義 `*P<0.05, **P<0.01`，所以這是圖 1 圖說漏列，不是數值錯）。
4. **只有雄性、只有一個時間點。** 作者明說全部實驗都用雄蠅，理由是先前已報告過氣味探索的性別差異（引 Hernandez et al. 2025），並計畫另外研究。測驗一律在訓練後 2 分鐘開始，所以本篇量到的全部是短期記憶；**作業對較長時間的記憶（3 小時、24 小時）是否同樣敏感，本篇沒有測。**
5. **欲求記憶只在一個氣味方向上成立**（見 3.2 末段）。兩個基因型各自只有一個配對方向顯著，而且方向相反；圖 2–5 的蔗糖結果全部建立在合併之後的資料上。
6. **缺少天真 *dunce* 對照，也沒有 *dunce* 的運動量資料。** 圖 5 比較的是兩個基因型的**訓練組**；若 *dunce* 本身的側別偏好、運動量或停留模式與 Canton-S 不同，本篇無法分離。本庫已 `grep` 確認正文與圖說都沒有報告 *dunce* 的整體移動距離（**正文引用到的 S11A–F 全部只涉及 Canton-S 與 *w^1118^*；該圖本庫未取得，所以不能斷言整張圖「只涵蓋」這兩個基因型**，※ 推論）。
7. **（本庫稽核之一）相位的切分建立在一個 P ＝ 0.06 的檢定上，而曲線仍在下降。** 見 3.1。這不只是統計潔癖的問題：整篇後續分析都把 45–135 s 當成一個同質的區段來取平均。
8. **（本庫稽核之二）停留時長被 15 秒的格子截頂，而論文沒有處理。** 見 3.4 第 2 點。偏好側被壓縮得比非偏好側嚴重，所以圖 3 報告的兩側差距是真實差距的下界。
9. **（本庫稽核之三）排除規則會系統性地移除一種果蠅。** 「整場一次也沒跨過中線」的果蠅全部被剔除。這類果蠅恰好是「偏好最極端」或「完全不動」的兩類；前者是最強的學習者，後者可能是電擊訓練後最不活動的個體。**被剔除的比例寫在未取得的表 S4（`？待查`），而電擊訓練已知會降低整體活動——所以這個規則剔除掉的果蠅在三個訓練組之間可能不等量。**
10. **（本庫稽核之四，本頁最重的一條）本篇用來反對「單一時間點」的那個論證，在它自己的統計裡又被套用了一次。** 全篇的統計工具只有 *t* 檢定與 ANOVA（兩因子：場地側 × 相位；單因子：訓練條件之間，事後以 Tukey 多重比較），本庫已 `grep` 確認正文與方法節沒有出現任何回歸、斜率、趨勢檢定、重複量數或混合模型。**三者都是「把一段時間壓成一個平均值再比大小」的工具**，沒有一個以時間為自變數。**也就是說：抉擇期佔整段測驗的三分之二（90 秒），而這 90 秒內部沒有任何時間解析的統計**——圖 1F、1G、5A、5B 的曲線只以視覺呈現，摘要的核心主張「果蠅隨時間變得更果斷」沒有對應的檢定。本篇真正證明的是「抉擇期的平均值與無氣味期的平均值不同」，這在結構上仍是兩個時間點的比較，只是點數由一個變成三個。**要兌現本篇自己的主張，需要的是對曲線本身做統計（例如變化點偵測或隨時間的混合效應模型），而本篇公開的原始資料足以做到這件事。**

### 六、未來

**論文自陳的方向。** 作者列了三項：在訓練場地內也錄影，以觀察個體與群體在接觸非條件刺激時的互動（他們稱這是「重要的下一步」）；研究性別差異；以及釐清個別刺激（單獨的氣味、糖或電擊）對跨側次數的影響為何在兩個遺傳背景之間不同——後者是他們在圖 S10 看到的意外結果。**這裡的範圍要寫準**：原文說單獨暴露於氣味、糖或電擊，會讓**所有組**的跨側次數隨時間普遍下降（"resulted in a general reduction in arena side transitions over time"）；只在 *w^1118^* 出現、Canton-S 沒有的，是**探索期首尾兩個 5 秒格之間**的那一段下降（圖 S10A–F）。作者也指出，本作業讓「在群體中觀察個體」成為可能，因此適合用來問社交互動如何影響不同類型的記憶（引 Chabaud et al. 2009 的社交促進麻醉抗性記憶）。

**本庫關注的後續。** 本篇留下三個可以由庫內既有頁面接手的開口：

- **它提供了一套可以掛在迴路操作後面的讀數，而庫內只有一篇做過同型的事。**（**2026-12-06 更正**：本條原寫「本庫沒有任何一篇用過它」，而 [[s-aso-2023-upwind-neurons]] 已經在同一批果蠅身上同時量過二選一 PI 與軌跡型讀數，並且發現兩者可以不一致——PI 相近的四組區室裡只有兩組明顯迎風移動。差別在於它的過程讀數是**迎風移動**、依賴風當方向線索，而本篇的五個指標是在無定向風的二選一場地裡測的。詳見 [[syn-contradictions]] 3.63 的更正方框。） 本庫涉及 MBON 的來源（[[s-aso-2014-mbon-valence]]、[[s-owald-2015-mbon-activity-behavior]]、[[s-perisse-2016-feedforward-inhibition-toggle]]）反覆遇到同一個難題：阻斷某一型 MBON 之後 PI 掉了，但掉的是「趨近」還是「迴避」分不出來。本篇的五個指標正好把 PI 拆成可分辨的兩半（遠離型 vs 靠近並停留型）。**這是一個只差一個實驗的空缺**，已登記於 [[syn-contradictions]] 3.63（該條的範圍在同日依 [[s-aso-2023-upwind-neurons]] 收窄）。
- **個體層次的行為分布。** 圖 1H–K 的四張熱圖顯示電擊記憶在個體之間是雙峰的、蔗糖記憶是單峰的，而本篇沒有量化它。[[s-manna-2026-learning-individuality]] 的整套方法（把分布縮放後算熵）正是為這種問題設計的，而且兩篇引用同一批個體性文獻（De Bivort et al. 2022）。**兩篇都沒有引用對方。**（查核範圍：`grep -l '個體差異\|個體間\|個體性' wiki/sources/*.md` 在 2026-12-06 命中 20 篇，逐篇看過之後，多數講的是**神經或解剖層次**的個體差異——[[s-hige-2015-individualized-mbon-tuning]] 的 MBON 氣味調諧、[[s-caron-2013-random-convergence]] 的 KC 連線、[[s-basnak-2025-head-direction-cue-learning]] 的頭向編碼準確度（它確實量了個體間差異並做了相關檢定，但量的是神經編碼而不是行為選擇）。**在行為選擇這一層把個體當成分析單位的，本頁查到的是本篇與 Manna 2026**；若有第三篇，這一句要改。）
- **本頁的 `？待查` 有公開原始資料可以填。** 本頁標了四處 `？待查`、共五項（逐格 N、逐格實際採用的檢定、各組排除隻數、追蹤遺失幀數，以及圖 2 的長條是「每 5 秒的平均」還是「相位內的總和」），而這些在布朗大學數位典藏庫的公開檔案裡應該都能算出來。**這不是本庫唯一處於這種狀態的來源**（見「為什麼重要」第三段的更正方框：至少八篇給了可下載的原始資料，其中 [[s-manna-2026-learning-individuality]] 與本篇完全同型），**但本庫一篇都還沒真的去回填**，所以這件事該排成一次專門的工作，而不是記在某一頁的末尾。

**尚未被回答的。** 這套作業對較長時間的記憶（3 小時、24 小時）、對其他學習典範（顏色制約、操作型制約）、以及對非 *dunce* 的記憶突變株是否同樣敏感，本篇都沒有測。另外，五個指標彼此的相關性很高：PCA 的前兩個主成分合計解釋約 71%（電擊 49.01% ＋ 22.02%、蔗糖 49.51% ＋ 22.13%），**其中第一個軸就吃掉約一半變異**。換句話說，五個指標張開的其實是一個以第一主成分為主、第二主成分為輔的二維空間，剩下三個軸合計只有約 29%（※ 本庫依論文給的解釋量換算，論文沒有做這個換算，也沒有報告各指標彼此的相關係數）；要主張它們各自獨立地反映記憶的不同成分，需要一個能把它們解離的操作，而本篇沒有。

---

## 相關

- 概念：[[c-performance-index]]（本篇貢獻了庫內第一組「同一批果蠅同時產生群體與個體兩種 PI」的定義與公式，以及一條排除規則）、[[c-appetitive-memory]]、[[c-acquisition-vs-retrieval]]
- 實體：[[e-t-maze]]（本篇明確以它為對照，說方法學三十年未變）、[[e-olfactory-arena]]（另一種圓形場地，與本篇的裝置不同）、[[e-canton-s]]、[[e-dunce]]
- 主題：本篇不屬於庫內任何一條既有主題線。它在 `index.md` 底下自成一個問題群（「行為讀數與抉擇的動態」，tag `choice-dynamics`），目前只有這一篇，**依開頁門檻不開 `t-` 主題頁**
- 綜述：[[syn-contradictions]]（新增空缺 3.63：庫內只有 [[s-aso-2023-upwind-neurons]] 在迴路操作之後量過「怎麼走過去」，而它量的是迎風移動，嗅覺二選一的接近／遠離分解仍是空缺）、[[syn-changelog]]
- 來源：[[s-aso-2023-upwind-neurons]]（**庫內唯一同時報告二選一 PI 與軌跡型讀數的來源**，查核範圍見 [[syn-contradictions]] 3.63；它示範了兩類讀數可以不一致，與本篇的主張同向）、[[s-tully-1985-classical-conditioning]]、[[s-vogt-2014-shared-visual-olfactory-circuits]]（本篇蔗糖訓練程序的來源之一）、[[s-gervasi-2010-pka-dynamics]]（本篇引用它說明 *dunce* 的 cAMP 作用）、[[s-manna-2026-learning-individuality]]（另一篇量個體行為分布的來源）、[[s-matsuno-2026-age-related-memory-generalization]]（另一篇以「PI 漏掉了什麼」為題的來源）
- [[numbers]] — 本篇貢獻了兩種 PI 的定義、三個相位的時間界線、五個行為指標的操作定義與參數（U 形迴轉的 0.5 cm／|90|°、近出口停止的 0.9 cm），以及訓練參數（80 V、1.5 s／5 s、三循環、2 mol/l 蔗糖、EA 1:512 與 IAAc 1:1024）
- 實體補充：[[e-w1118]]（**2026-12-08 開頁**，本篇把它與 [[e-canton-s]] 做完全對稱的比較）
- 待開頁面（本庫尚未建立的頁面名稱；`e-` 開頭為實體頁，`c-` 開頭為概念頁）：`e-trex`（逐隻果蠅追蹤軟體，Walter and Couzin 2021；庫內第一篇使用）、`e-flygram`（Scaplen et al. 2019 的群體行為錄影與分析平台，本篇的錄影端）、`e-two-choice-open-arena`（本篇的裝置，與本篇一對一，依開頁門檻的但書不另開頁，參數記在本頁與 [[numbers]]）、`c-bout-duration`（停留時長，目前只有本篇使用）、`c-behavioural-individuality`（行為個體性，本篇與 [[s-manna-2026-learning-individuality]] 從不同角度碰到，但本篇沒有量化個體差異本身，依「要用它算出東西」的門檻仍未過）

## 出處

Stea, S. G., Brown, T. M., Oramas, R., Hernandez, J. S., Azanchi, R. and Kaun, K. R. (2026). Characterizing choice behavior in *Drosophila melanogaster* olfactory classical conditioning. *Journal of Experimental Biology* 229, jeb253164. https://doi.org/10.1242/jeb.253164

原始資料：Brown Digital Repository, https://doi.org/10.26300/nwk1-jy27 ；程式碼與裝置圖紙：https://github.com/kaun-lab

本篇為 **CC BY 4.0** 開放取用（© 2026 The Company of Biologists）。圖片與全文可自由使用、散布與改作，惟須標明原始出處；本頁逐圖標明出處與授權。依本庫政策，全文 PDF 不進 repo，請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC13723394/ 免費閱讀。
