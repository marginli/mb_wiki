---
title: "Aversive Learning and Appetitive Motivation Toggle Feed-Forward Inhibition in the Drosophila Mushroom Body"
citation: "Neuron 90(5), 1086–1099 (2016). doi: 10.1016/j.neuron.2016.04.034 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC4893166/)"
created: 2026-12-04
updated: 2026-12-04
tags: [source, active, mb-learning, mb-memory-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2016-Aversive%20Learning%20and%20Appetitive%20Motivation%20Toggle%20Feed-Forward%20Inhibition%20in%20the%20Drosophila%20Mushroom%20Body.pdf -->

# Aversive Learning and Appetitive Motivation Toggle Feed-Forward Inhibition in the *Drosophila* Mushroom Body

**嫌惡學習與食慾動機切換蕈狀體裡的前饋抑制**

| 項目 | 內容 |
|---|---|
| **出處** | Neuron 90(5), 1086–1099 (2016). doi: 10.1016/j.neuron.2016.04.034 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC4893166/) |
| 日期 | 收稿 2015-10-16、修訂 2016-03-27、接受 2016-04-19、線上出版 2016-05-19、刊期 2016-06-01（PDF 第 1097 頁）。審查歷時約 6 個月 |
| 通訊作者 | Scott Waddell（scott.waddell@cncb.ox.ac.uk），牛津大學 |
| 作者 | 共 6 人：Emmanuel Perisse^1,2^、David Owald^1,2,3^、Oliver Barnstedt^1^、Clifford B. Talbot^1^、Wolf Huetteroth^1,4^、Scott Waddell^1^*。**Perisse 與 Owald 為共同第一作者**（PDF 作者欄註 2 ＝ Co-first author）。本庫另有同一實驗室的 [[s-owald-2015-mbon-activity-behavior]]（Owald 為第一作者）、[[s-burke-2012-octopamine-dopamine-reward]]、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-jovanoski-2023-reward-seeking-despite-punishment]]（皆 Waddell 實驗室） |
| 機構 | 一個主機構：牛津大學神經迴路與行為中心（Centre for Neural Circuits and Behaviour, Tinsley Building, Mansfield Road, Oxford OX1 3SR, UK）。兩位作者另註現職：Owald 於柏林 Charité 神經生理研究所、Huetteroth 於康士坦茲大學 Zukunftskolleg |
| 資料庫 | 無新建資料庫，也沒有公開程式碼或原始數值檔 |
| 補充資料 | 圖 S1–S6、影片 S1–S3，以及 Supplemental Experimental Procedures（PDF 第 1097 頁「six figures, three movies」）。**本庫已於 2026-12-04 由 Europe PMC 取得補充檔**（`.cache/supp/perisse2016/`，含 `mmc1.pdf` 13 頁）；方法參數與多個關鍵 P 值只在該檔內，本頁用到的地方都註明「補充」 |
| 編輯／審查 | *Neuron*（Cell Press），審查人與編輯皆未具名，PDF 未附審查報告 |

> **與本庫有關的人：** Waddell 列為作者的來源頁，本庫有**七篇**（含本篇；2026-12-04 以各頁「出處」欄 `grep` 清點，其中 [[s-li-2020-mb-connectome]] 他是共同作者而非通訊作者）。**不宣稱「最多」**——同一套清點下 Rubin 掛名的有十篇。本篇與同實驗室的 [[s-owald-2015-mbon-activity-behavior]] 互為正反面：那一篇量 M4/6 這一型 MBON 怎麼被學習改寫，本篇量壓在它上面的那顆抑制性神經元。
>
> **本篇為 CC BY 開放取用**（PDF 第 1086 頁頁尾：「This is an open access article under the CC BY license」），圖片與 PDF 可自由使用與散布，但本頁仍逐圖標明出處與授權。本庫依規定只給全文連結、不散布 PDF。
>
> **關於本頁引用的原文字串。** `pdftotext` 把本篇的希臘字母抽成拉丁字母（γ1pedc→g1pedc、α/β→a/b、V2αV2α′→V2aV2a0、ΔF/F→DF/F）。本頁引用原文圖說時已依 300 dpi 整頁渲染還原為正確字元，其餘一字未改。

---

## 為什麼重要

> 本節說的是這篇論文在本知識庫裡的位置。**完全不熟果蠅嗅覺學習的讀者請先看「科普文」一節。** 本頁的三個標記先交代：像 [[e-kenyon-cell]] 這樣的雙中括號是指向本庫另一頁的內部連結；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據；「？待查」是值得查證但目前沒有來源可以回答的事，標了就先不填。

**先把本頁反覆出現的名字固定下來。** 本篇用的是 2016 年的舊名，本庫其他頁多用新名，所以下表把兩套名字並排；**讀本頁只需要記住左欄**。

| 本篇用的舊名 | 現在通行的新名 | 它是什麼 |
|---|---|---|
| **MVP2** | MBON-γ1pedc>α/β（[[e-mbon-gamma1pedc]]） | 本篇的主角。一顆放 GABA（抑制性傳遞物質）的蕈狀體輸出神經元，每半腦一顆 |
| **MP1** | PPL1-γ1pedc（[[e-ppl1-gamma1pedc]]） | 與 MVP2 同住一格、傳遞懲罰的多巴胺神經元 |
| **M4/6** | 見下兩列 | 蕈狀體水平葉末端一群放麩胺酸、推動「走開」的輸出神經元的統稱 |
| **M4β′** | MBON-β′2mp（[[e-mbon-beta2mp]]） | M4/6 裡本篇真正量到的那一型 |
| **M6** | MBON-γ5β′2a（[[e-mbon-gamma5beta2a]]） | M4/6 的另一型，本篇沒有單獨量過 |
| **V2αV2α′** | V2 群（[[e-mbon-v2-cluster]]） | 垂直葉上另一群輸出神經元，本篇用它當對照 |

還有兩個不是細胞的名字：**CS+** ＝訓練時配了電擊或糖的氣味，**CS−** ＝同時聞過但沒配的對照氣味。

**這篇是本庫 MVP2→M4/6 這一條前饋抑制的一手來源，而在它收錄之前，庫內寫到這條連線的頁面引的都是二手轉述。**（**措辭已於 2026-12-04 收窄**：原寫「本庫『前饋抑制』這個詞的一手來源……過去三頁」，但 [[c-feedforward-inhibition]] 自己就列出直接量到抑制的另有兩篇——Aso 2023 的電生理與 Huang 2024 的受體操作，所以本篇不是這個**詞**的唯一一手來源；而「三頁」也沒有查核依據。以 `git grep -il perisse` 於收錄前的 commit 清點，提到本篇的頁面共 14 個，其中把「MVP2 抑制其他 MBON」當成已知來用的是 [[c-feedforward-inhibition]]、[[e-mbon-gamma1pedc]] 與 [[e-mbon-beta2mp]] 三頁。） [[c-feedforward-inhibition]] 的陷阱 2 寫著「正負號多半是推定……Felsenberg 2018 引用他篇」，那個「他篇」就是本篇；[[e-mbon-gamma1pedc]] 寫「它的軸突接到其他 MBON 身上抑制它們」時也是引 Felsenberg 2017／2018。本篇收錄之後，這條連線第一次有了一手的功能證據：光遺傳活化 MVP2 的同時量 M4/6 的鈣，反應被壓下去又回來（圖 4A）。

**本篇最重要的一層，是它給了「符號反轉」一個機制。** 本庫既有的模型（見 [[t-dopamine-to-plasticity]]）是：多巴胺讓 KC 與 MBON 之間的突觸**變弱**。但 [[s-owald-2015-mbon-activity-behavior]] 與 Bouzaiane 2015 都觀察到，嫌惡學習讓 M4/6 對 CS+ 的反應**變強**。同一個教學訊號怎麼會一邊減、一邊加？本篇的答案是：加的那一邊不是突觸直接變強，而是**壓在它上面的抑制被鬆開了**。MP1 的多巴胺把 KC→MVP2 的突觸壓弱，MVP2 對 CS+ 就安靜下來，它原本對 M4/6 的抑制跟著減少，M4/6 於是看起來「變強」。**用同一條規則（多巴胺讓突觸變弱）作用在兩個位置，就得到方向相反的兩個結果。** 這條推理在本庫是一個新的論證形式：既有的頁面都在問「這一格的突觸往哪個方向動」，本篇問的是「這一格的改變傳到下一格之後變成什麼」。

**第二層是同一條迴路被兩種完全不同的訊號使用。** MP1 不只傳遞電擊，它同時是「吃飽了沒」的訊號通道——既有文獻（Krashes et al. 2009、Plaçais & Preat 2013，本庫未收）指出飽食的果蠅 MP1 持續活躍，而這會壓住糖記憶的表現。本篇把兩件事接起來：**嫌惡學習用的是 MP1 的相位性（phasic）活動，改寫特定氣味的突觸；飽足感用的是 MP1 的持續性（tonic）活動，壓低 MVP2 對所有氣味的反應。** 前者有氣味專一性，後者沒有。**本庫目前沒有第二篇這樣做**（查法：對 `wiki/sources/` 全部 50 頁 `grep` 「相位性\|tonic\|持續性活動\|飽足\|飢餓」，逐一回查命中處的用途；本庫沒有查過庫外文獻，所以這句話說的是「庫內沒有」，不是「沒有人做過」）。

**第三層對本庫是一個方法上的提醒。** 本篇的補充圖 S2 與 S4 的圖說自己列出了三個達到顯著水準的 P 值（S2A 的 MB112C: P < 0.01、S2B 的 R83A12: P = 0.03、S4B 的 R83A12: P < 0.05），而這三張圖的**標題與正文都宣稱「在許可溫度下沒有顯著差異」**。許可溫度對照的用途，正是排除「基因型本身就有缺陷」這個解釋；若那三個 P 值如實，則對應的主圖結果不能全部歸因於升溫後的神經操作。本頁在「問題與限制」第 8 條詳列，並標 ⚠️（單一來源自身不一致，依本庫規則不需人類裁決）。

---

## 論文摘要（原文與中譯）

> In *Drosophila*, negatively reinforcing dopaminergic neurons also provide the inhibitory control of satiety over appetitive memory expression. Here we show that aversive learning causes a persistent depression of the conditioned odor drive to two downstream feed-forward inhibitory GABAergic interneurons of the mushroom body, called MVP2, or mushroom body output neuron (MBON)-γ1pedc>α/β. However, MVP2 neuron output is only essential for expression of short-term aversive memory. Stimulating MVP2 neurons preferentially inhibits the odor-evoked activity of avoidance-directing MBONs and odor-driven avoidance behavior, whereas their inhibition enhances odor avoidance. In contrast, odor-evoked activity of MVP2 neurons is elevated in hungry flies, and their feed-forward inhibition is required for expression of appetitive memory at all times. Moreover, imposing MVP2 activity promotes inappropriate appetitive memory expression in food-satiated flies. Aversive learning and appetitive motivation therefore toggle alternate modes of a common feed-forward inhibitory MVP2 pathway to promote conditioned odor avoidance or approach.

**中譯**（本節為忠實翻譯，非自撰內容）：在果蠅身上，提供負增強的多巴胺神經元同時也負責以飽足感抑制食慾記憶的表現。本文指出，嫌惡學習會使受訓氣味傳向蕈狀體兩顆下游前饋抑制性 GABA 中間神經元的驅動持續受到壓抑；這兩顆神經元稱為 MVP2，或稱蕈狀體輸出神經元（MBON）-γ1pedc>α/β。然而，MVP2 神經元的輸出只有在表現短期嫌惡記憶時才是必要的。刺激 MVP2 神經元會優先抑制那些導向迴避的 MBON 的氣味誘發活動，也抑制氣味驅動的迴避行為；反之，抑制 MVP2 神經元會增強氣味迴避。相對地，飢餓果蠅的 MVP2 神經元氣味誘發活動升高，而且在任何時間點上，牠們的前饋抑制都是表現食慾記憶所必需。此外，強加 MVP2 活動會在吃飽的果蠅身上促成不合時宜的食慾記憶表現。因此，嫌惡學習與食慾動機切換了同一條前饋抑制性 MVP2 路徑的兩種模式，以促成制約後的氣味迴避或趨近。

---

## 科普文

想像一間公司的總機室。外面打進來的電話全部先進總機，總機再決定要接到哪個部門。有一條線特別奇怪：它不是部門，而是一個**掛斷鍵**——只要它亮起來，某幾個部門的電話就被壓住，接不到。這篇論文研究的，就是果蠅腦裡這個掛斷鍵：它什麼時候亮、什麼時候暗，以及它亮暗的變化怎麼決定果蠅聞到一個氣味之後是衝過去還是掉頭走。

先說總機室。果蠅腦中負責「把氣味和好壞經驗連起來」的構造叫**蕈狀體（mushroom body）**，由大約兩千顆叫 **Kenyon 細胞**的神經元組成。每一種氣味會點亮其中一小群，所以「哪一群亮著」就等於「現在聞到的是哪個氣味」。Kenyon 細胞的軸突併成幾條長長的「葉」，葉沿長度切成一格一格的**區室**；每一格有一型**多巴胺神經元**送進獎懲訊號，也有一型**輸出神經元（MBON）**把這一格的結果讀出去。輸出神經元才是真正推動果蠅動作的那一端：有的推「靠近」，有的推「走開」。學習改變的，是 Kenyon 細胞和輸出神經元之間那個接點的強弱。

**本篇的主角 MVP2 是一顆很特別的輸出神經元。** 它每半邊腦只有一顆，收訊號的分枝待在 γ 葉最靠根部的那一格（叫 γ1pedc），但它送訊號的分枝不離開蕈狀體，而是伸到別的區室，壓住**別的**輸出神經元。它放的傳遞物質是 GABA，在果蠅腦裡是抑制性的。換句話說，Kenyon 細胞一邊把氣味訊號送給推動「走開」的輸出神經元，一邊也送給 MVP2，而 MVP2 再回頭壓住那些「走開」的輸出神經元。**同一個上游同時踩油門和踩煞車，這種接法叫前饋抑制（feed-forward inhibition）。** MVP2 就是那個掛斷鍵。

**第一個難題是：電擊學習到底把什麼東西改小了？** 標準說法是多巴胺讓接點**變弱**。可是同一個實驗室先前量到，果蠅被電擊訓練之後，水平葉末端那群推「走開」的輸出神經元（這篇叫牠們 **M4/6**）對受訓氣味的反應反而**變強**。一邊說變弱、一邊量到變強，這是真正的矛盾。

本篇的作法是去量 MVP2 自己。他們用一種「鈣一多就發亮」的蛋白質，在果蠅活著的時候打開頭殼，送進氣味、看 MVP2 亮多少。果蠅先在 T 形迷宮裡受訓：一分鐘聞 A 氣味、同時挨十二次電擊，接著一分鐘聞 B 氣味、不挨電；對照組聞一樣的氣味但不挨電。訓練完三十到六十分鐘把果蠅固定在顯微鏡下。結果很乾淨：**受訓氣味讓 MVP2 亮起來的程度，比對照氣味小**，而沒挨過電的對照組沒有這個差別。這個差別訓練後三到四小時還在。

**於是矛盾解開了。** 電擊的多巴胺把 Kenyon 細胞到 MVP2 的接點壓弱 → MVP2 對受訓氣味安靜下來 → 它原本壓在 M4/6 身上的手鬆開 → M4/6 看起來「變強」。**從頭到尾只用了一條規則（多巴胺讓接點變弱），卻在兩個相鄰的位置做出方向相反的兩個結果。** 這就是這篇論文最核心的想法：**把煞車踩鬆，和把油門踩深，從下游看起來是同一件事。**

作者接著驗證這條煞車線真的存在。他們讓 MVP2 帶上一種「照紅光就放電」的蛋白質，同時量 M4/6 的鈣。送氣味的時候照一秒紅光，M4/6 的反應馬上被壓下去，光一停就恢復。對照實驗做了三組：不餵合成那種蛋白質必需的原料、不帶那個基因、不給氣味，三組都沒有反應，所以壓下去的確是 MVP2 造成的。**但同一個實驗對垂直葉上的另一群輸出神經元（V2αV2α′）做下去，卻幾乎沒有效果**——即使解剖上 MVP2 的末梢明明就長在那群細胞的樹突堆裡。作者的結論是：**解剖上挨在一起，不代表功能上有連線。**

**第二個難題完全換了一個方向：果蠅吃飽的時候，為什麼想不起來糖的記憶？** 這是領域裡既有的觀察——同一隻果蠅餓著肚子時記得那個氣味有糖、餵飽之後就不往那邊去了。既有文獻指出，壓住這份記憶的正是 **MP1**，也就是和 MVP2 同住一格、負責傳遞電擊的那顆多巴胺神經元；果蠅吃飽的時候它持續活躍。

本篇把這條線接完。他們比較餓了二十二到二十六小時的果蠅和吃到飽的果蠅，量 MVP2 的氣味反應：**餓果蠅的反應明顯比較大**，四種氣味都一樣。既然 MP1 吃飽時活躍、而 MP1 的多巴胺會壓低 Kenyon 細胞到 MVP2 的接點，那麼吃飽 → MP1 活躍 → MVP2 全面變弱 → 掛斷鍵暗掉 → 推「走開」的輸出神經元放開了 → 果蠅不往糖味那邊去。餓了則相反。

**關鍵的一點是：這一次的改變沒有氣味專一性。** 電擊學習只壓低**那一個**受訓氣味傳給 MVP2 的訊號，別的氣味不受影響；飢餓則是把 MVP2 對**所有**氣味的反應整體抬高。**同一顆多巴胺神經元，短促地放電時寫下一筆專屬某個氣味的記憶，持續放電時則調整整體的音量。**

行為實驗三面都對上了。**先說怎麼打分數**：一群果蠅在 T 形迷宮的兩個岔路之間選，分數＝（選對的隻數 − 選錯的隻數）÷ 總隻數，落在 −1 到 +1 之間，0 代表隨機、完全沒學到。糖記憶的分數是正的（往配過糖的氣味走），電擊記憶的分數是負的（躲開挨過電的氣味），**兩者都是離 0 越遠代表記得越清楚**。關掉 MVP2，糖記憶在三十分鐘、三小時、二十四小時三個時間點全部變差；而嫌惡記憶只有三十分鐘那一個時間點變差，三小時就不需要它了。反過來，在**吃飽**的果蠅身上人工打開 MVP2，被飽足感壓住的糖記憶就回來了——分數從接近零回到約 0.16（同一篇裡餓著的果蠅在同一個時間點約 0.40，所以是救回一部分、不是救回全部）。最後一項對照很重要：在**已經餓著**的果蠅身上再打開 MVP2，分數沒有進一步變好，說明這個鍵本來就已經亮著，再按也沒有用。

**最後說代價。** 這篇論文把一條迴路講得很完整，但有三個地方值得讀者自己留意。

第一，**「沒有效果」這句話在本篇出現了好幾次，而它們的證據強度不一樣。** V2α 那一組有三種對照撐著，相對可信；但同一張圖的圖說自己寫著其中一個時間點有顯著差異（而且方向是反應變**大**），正文與標題卻一律寫成「沒有效果」。（那張圖在氣味期間取了三個時刻來比較：紅光剛亮的瞬間、紅光結束時、結束後一秒；出問題的是第一個時刻。）

第二，**許可溫度的對照沒有全部過關。** 這類實驗用的是一種升溫才關掉神經元的工具：養在室溫（23 °C）時它不作用，升到 33 °C 才把神經元的輸出關掉。不會啟動它的那一檔溫度就叫**許可溫度**，而整組實驗必須先證明「停在許可溫度、不升溫時，這些果蠅的表現和對照沒有差別」，升溫後的差別才能歸因於關掉神經元。補充圖的圖說裡有三個 P 值其實達到了顯著，而圖的標題與正文都說沒有差異。

第三，**支撐「飢餓壓低 M4/6」這一步的關鍵數據放在補充圖裡，而且餵飽那一組是把前面實驗的資料拿來重用的**，不是跟飢餓組同時收的。這三點都不推翻本篇的主要結論，但決定了它能被引用到多細的程度。

**這篇論文真正該被記住的一句話是：一個抑制性神經元的活動變化，在下游看起來和興奮性突觸變強完全一樣。** 所以當有人說「學習讓某顆神經元對某個氣味的反應變強了」，下一個該問的問題不是「它的突觸怎麼變強的」，而是「有沒有可能，是壓著它的那隻手鬆開了」。

---

## 專業文

### 一、概述

**主要問題：** 嫌惡學習與飢餓狀態這兩件性質完全不同的事，為什麼都由同一型多巴胺神經元（MP1／PPL1-γ1pedc）負責？本篇的答案是：牠們作用在同一個突觸（KC→MVP2），但以不同的時間尺度作用，而下游的前饋抑制把這兩種作用翻譯成兩種行為後果。

**為什麼重要：** 蕈狀體的標準模型把每個區室當成獨立的讀出單元——一型 DAN 改寫一格裡的 KC→MBON 突觸，一型 MBON 把結果送出去。這個模型預測區室之間彼此不相干。本篇指出至少有一格不是這樣：**γ1pedc 格的可塑性會經由 MVP2 的軸突傳到別的區室，並在那裡表現成方向相反的改變。** 若這是普遍現象，那麼「某一格的 MBON 對 CS+ 反應變強」這個觀察，就有兩種互斥的解釋（本格突觸增強、或上游抑制鬆開），而光靠該格的讀數分不出來。

**發表當時的領域現狀（2016）：** 三件事剛剛被確立。第一，蕈狀體的區室與細胞型在 Aso et al. 2014a（[[s-aso-2014-mb-architecture]]）被完整命名，15 個區室各有專屬的 DAN 與 MBON，MVP2 正是在那裡被指認為三型「軸突送回葉內」的 MBON 之一，並以免疫染色推定為 GABA 性。第二，MBON 的價性讀出在 Aso et al. 2014b（[[s-aso-2014-mbon-valence]]）以光遺傳逐型測過，活化 MVP2（品系 MB112C）推動趨近。第三，學習如何改寫 MBON 的氣味反應，在 Owald et al. 2015（[[s-owald-2015-mbon-activity-behavior]]）與 Bouzaiane et al. 2015（本庫未收）被量到：獎賞學習壓低 M4/6 對 CS+ 的反應，嫌惡學習則把它**抬高**。同時 Hige et al. 2015（[[s-hige-2015-heterosynaptic-plasticity]]）以全細胞記錄證明，光活化單一顆 MP1 配上氣味，會讓該氣味傳向 MVP2 的驅動大幅下降（CS+ 的放電降 80% ± 5.7%）。**不能寫成「只有 CS+ 下降」**：該篇的 CS− 也顯著下降約四分之一，正確的說法是兩者的差異顯著（見 [[s-hige-2015-heterosynaptic-plasticity]] 的 ⚠️ 記錄）。**本篇要回答的，正是 Hige 2015 那個「壓低」與 Owald 2015 那個「抬高」之間的關係。** 動機這一側則來自 Krashes et al. 2009 與 Plaçais & Preat 2013（兩篇本庫均未收）：MP1 的持續活動壓住飽食果蠅的糖記憶，而 MP1 本身受飢餓訊號 dNPF 的抑制。

### 二、方法

```mermaid
flowchart TD
  A["驅動品系<br/>MVP2：R83A12-GAL4（另標 6 顆 SOG 大細胞）<br/>MB112C split-GAL4（只有 MVP2）<br/>R12G04-LexA（光遺傳用）"] --> B["四類實驗"]
  B --> C["解剖<br/>UAS-DenMark（樹突）＋ UAS-GFP-Syd-1（突觸前）<br/>抗 GABA（rabbit, Sigma A2052, 1:2,000）<br/>Leica TCS SP5 X，1,024×1,024，步距 1 µm，frame average 4"]
  B --> D["活體鈣成像<br/>MB112C>GCaMP6f，3–8 日齡雌蠅<br/>910 nm Ti-Sapphire，40× NA 0.8 水鏡<br/>氣味 5 s，峰值窗＝遞送後 4.5 ± 1.5 s<br/>每蠅隨機取一側半腦"]
  B --> E["光遺傳＋鈣成像<br/>MVP2>CsChrimson（R12G04-LexA）<br/>M4/6>GCaMP6f（R21D02-GAL4）或 V2αV2α′（R71D08-GAL4）<br/>630 nm LED，0.85 mW/mm²，40 Hz、10 ms、共 1 s<br/>氣味起始後 1 s 開燈；500/10 濾鏡擋 LED 假影"]
  B --> F["行為（T 迷宮）<br/>shi^ts1：4–8 日齡，25 °C 飼養，測前升溫 30 min<br/>dTrpA1：8–11 日齡，20 °C 飼養，測前升溫 15 min<br/>每組約 100 隻，暗中 2 min 二選一"]
  F --> G["嫌惡制約<br/>訓練前 18–24 h 置於含標準食物的 25 ml 瓶<br/>1 min 氣味 A ＋ 12 次 120 V 電擊（間隔 5 s）<br/>45 s 空氣 → 1 min 氣味 B 無增強"]
  F --> H["食慾制約<br/>訓練前禁食 19–23 h（1% agar ＋ 濾紙）<br/>2 min 氣味 A 無增強 → 30 s 空氣<br/>→ 2 min 氣味 B ＋ 飽和 5.8 M 蔗糖（乾於濾紙）"]
```

**品系與遺傳背景。** 野生型為 Canton-S（見 [[e-canton-s]]）。MVP2 用三條驅動品系：`R83A12-GAL4`（FlyLight 收藏）、`MB112C` split-GAL4（見下面新開的 [[e-mb112c]]）與 `R12G04-LexA`。**R83A12 不是專一品系**：UAS-CD8::GFP 顯示它除了 MVP2 還標到六顆分枝侷限在食道下神經節的大細胞（圖 1A）；MB112C 的神經表現只限 MVP2（圖 1B，引 Aso 2014a）。M4/6 用 `R21D02-GAL4`（成像）與 `R21D02-LexA`（解剖共標），V2α 與 V2α′ 用 `R71D08-GAL4`，MP1 用 `c061-GAL4;MBGAL80`（取自 Krashes 2009）。阻斷用 [[e-shibire-ts]]（`UAS-shi^ts1^`，第三對染色體），活化用 [[e-dtrpa1]]（`UAS-dTrpA1`）與 [[e-cschrimson]]（`lexAop-CsChrimson-tdtomato`）。**所有比較都以「只帶 GAL4」與「只帶 UAS」兩個對照為基準，野生型不納入統計**（補充方法）。

**行為參數（多數只在補充資料）。** 氣味為 3-octanol（OCT）與 4-methylcyclohexanol（MCH），各 7 μl 溶於 8 ml 礦物油；天真趨避測驗改用礦物油 1:10⁻⁶ 稀釋對純礦物油。表現指數（PI）＝趨避（嫌惡）或趨近（食慾）CS+ 的果蠅數減去往另一方向的果蠅數，除以總數；**每一個 PI 值都是把 CS+ 與 CS− 互換的兩組平均而得**（見 [[c-performance-index]]）。**shi^ts1^ 與 dTrpA1 兩套實驗的果蠅年齡與飼養溫度不同**（4–8 日齡／25 °C 對 8–11 日齡／20 °C），升溫前置時間也不同（30 min 對 15 min），所以圖 5A–B 與圖 5C–D 的絕對值不可並排比較（見限制第 5 條）。

**成像與量化（公式只在補充資料）。** 基線 F 取掃描開始後 9 秒起算的 8 秒窗，至第一次送氣或送味前 3 秒為止；ΔF(t)/F ＝ (F(t) − F)/F。反應起算延遲約 2.25 秒（補償電腦、電子、機械與氣流的延遲），12.5 秒內結束。訓練後的實驗把兩輪氣味呈現平均，並以「CS+ 與 CS− 總反應的平均」為正規化因子（補充方法式 i，作者說明這樣選是為了避免偏向任一邊）；接著對每隻果蠅算出差值曲線 Dₙ(t) ＝ CSₙ+ − CSₙ−，取峰下面積（遞送後 4.5 ± 1.5 秒）比較訓練組與 mock 組，用 Mann-Whitney U 檢定。**圖 6A 的天真氣味反應每隻只做一輪、沒有正規化**，所以它的 ΔF/F 與圖 2 的縱軸不是同一個量（見限制第 3 條）。

**統計。** 行為資料先以 D'Agostino–Pearson 檢定常態性：常態者用 one-way ANOVA 加 Tukey HSD 事後檢定，非常態者用 Kruskal-Wallis 加 Dunn 多重比較。成像資料用 Mann-Whitney U 或 two-way repeated-measures ANOVA 加 Sidak 多重比較。顯著水準 p < 0.05。

### 三、結果

#### 3.1 MVP2 是蕈狀體的局部 GABA 中間神經元

R83A12 與 MB112C 驅動的 UAS-mCD8::GFP 都只標到每半腦一顆 MVP2（圖 1A、1B），最顯眼的分枝落在 γ 葉的 heel（γ1）。以 DenMark 標樹突、GFP-Syd-1 標突觸前活化區，顯示**樹突在 γ1 與柄基部的 αβ 表層（αβs）**，突觸前點則散布在 α 葉與 β 葉，以及蕈狀體外的 crepine（CRE）與 superior intermediate protocerebrum（SIP）（圖 1C；補充圖 S1 進一步把突觸前分區標成 α1、α2、α3、β1、β2）。樹突場內另有一圈 Syd-1 訊號，作者據此推測 MVP2 也在 αβs 回饋（圖 1C inset）。MVP2 的樹突與 MP1 DAN 的末梢在同一區交錯（圖 1D1–D3），抗 GABA 染色與 MVP2 的細胞體重疊（圖 1E1–E3）。

**這一節沒有任何功能量測，全部是光學層級的共定位。** 傳遞物質是免疫染色的推定，不是電生理或受體操作；「樹突／軸突」的分界來自兩個極性標記的分布，也不是電顯。

#### 3.2 嫌惡學習持續壓低受訓氣味傳向 MVP2 的驅動

訓練後 30–60 分鐘，MVP2 樹突對 CS+ 的鈣反應低於對 CS−，而 mock 組沒有這個差別（圖 2C、2D）。兩種氣味配置分別檢定：OCT 為 CS+ 時 n(mock) ＝ 7、n(trained) ＝ 11，p < 0.05；MCH 為 CS+ 時 n(mock) ＝ 8、n(trained) ＝ 11，p < 0.05。訓練後 3–4 小時再測，差別仍在（圖 2E、2F；OCT 為 CS+：n ＝ 5 與 5，p < 0.05；MCH 為 CS+：n ＝ 11 與 8，p < 0.05）。

**行為上的需求卻只有短期。** 以 shi^ts1^ 在測驗期間阻斷 MVP2 輸出，30 分鐘嫌惡記憶受損（圖 2G；R83A12：Kruskal-Wallis，n ＝ 18–22，p < 0.001；MB112C：ANOVA，n ＝ 10–13，p < 0.01），3 小時記憶則與對照無異（圖 2H；R83A12：Kruskal-Wallis，n ＝ 25，p > 0.9；MB112C：ANOVA，n ＝ 9–10，p > 0.2）。**所以可塑性的痕跡（3–4 小時仍在）與行為上的必要性（只到 30 分鐘）在時間上不吻合**——這是本篇自己點出的落差，作者在討論中提出「MVP2 的可塑性可能是一道許可性的閘，而不是記憶本身」。

以 dTrpA1 在測驗前 15 分鐘起活化 MVP2，30 分鐘嫌惡記憶同樣受損（圖 2I；R83A12：ANOVA，n ＝ 9–10，p < 0.001；MB112C：ANOVA，n ＝ 13–14，p < 0.01）。**阻斷與活化造成同向的缺損**，作者的解釋是兩者都破壞了「相對的氣味專一性」：阻斷讓學到的差異傳不下去，持續活化則讓差異被淹沒。

#### 3.3 解剖上的鄰接與功能上的連線不一致

共標實驗顯示，MVP2 的突觸前末梢**大多落在 M4/6 樹突場之外**，集中在 M4/6 的神經突離開蕈狀體葉的那一段（圖 3A–3C，β′2 層面箭頭所指；γ5 層面幾乎沒有 MVP2 訊號）。相對地，**MVP2 的末梢大量落在 V2α 與 V2α′ 的樹突堆內**（圖 3D–3F，α2 層面）。若只看解剖，預測會是「MVP2 抑制 V2α 多於抑制 M4/6」。

功能實驗給出相反的結果。以 CsChrimson 活化 MVP2 一秒，M4β′ 軸突的氣味反應被明顯壓低並在光停後恢復（圖 4A；two-way RM ANOVA，OCT 與 MCH 的交互作用皆 p < 0.001，n ＝ 9），星號標在 b 點（LED 結束時）。V2αV2α′ 則幾乎不受影響（圖 4B；OCT：無交互作用，p > 0.6，n ＝ 13）。三組對照都乾淨：未餵 retinal（補充圖 S3A，P > 0.2，n ＝ 5）、不帶 CsChrimson（S3B，P > 0.05，n ＝ 5）、不送氣味（S3C，P > 0.4，n ＝ 5）。**所以「MVP2 不抑制 V2α」這個陰性結論有陽性對照撐著**（同一套系統在 M4/6 上測得出效果），這是本篇在方法上做得紮實的一處。

⚠️ **但「不受影響」這句話在 MCH 這一組不成立。** 同一張圖的圖說寫著：MCH 的 two-way RM ANOVA **交互作用 p < 0.05**，且 "a" 點（LED 開啟的時刻）LED OFF 對 LED ON **p ＝ 0.001**，n ＝ 13；圖上該點也標了星號，方向是 LED ON 的反應**較大**（約 2.6 對 2.15 ΔF/F，※ 從圖 4B 判讀）。正文與圖標題一律寫成「no effect was evident in V2αV2α′ responses」。這是單一來源自身不一致，依本庫規則標 ⚠️ 記錄，不需裁決。**※ 推論：** 這個差異出現在 LED 剛點亮的時刻、而且方向與抑制相反，比較像光學假影或單一時間點的偶然，而不是真的興奮作用；補充圖 S6B 以整段曲線下面積（Σa–c）重測同一組，LED ON 與 OFF 無差異（P > 0.7，n ＝ 5–13），支持這個讀法。**但論文沒有明說，而且兩種量化方式的結論不同這件事本身應該被寫出來，本篇沒有寫。**

**行為上的不對稱與功能連線一致。** 阻斷 MVP2 讓天真果蠅對氣味的趨避**增強**（圖 5A、5B；MCH：R83A12 ANOVA n ＝ 10–12 p < 0.01、MB112C ANOVA n ＝ 8–12 p < 0.01；OCT：R83A12 ANOVA n ≥ 16–20 p < 0.01、MB112C ANOVA n ＝ 15–16 p < 0.01），活化 MVP2 則讓趨避**減弱**（圖 5C、5D；MCH：R83A12 Kruskal-Wallis n ＝ 10–12 p ＝ 0.01、MB112C ANOVA n ＝ 8–12 p < 0.01；OCT：R83A12 ANOVA n ＝ 14–16 p < 0.01、MB112C Kruskal-Wallis n ＝ 16–20 p < 0.01）。這與「MVP2 優先壓住推動迴避的 MBON」相符。

#### 3.4 飢餓整體抬高 MVP2 的氣味反應，而且沒有氣味專一性

比較禁食 22–26 小時與自由取食的果蠅，MVP2 對 MCH、OCT、乙酸乙酯（EA）與乙酸戊酯（PA）四種氣味的峰值反應，飢餓組都顯著較高（圖 6A；Mann-Whitney U，n(starved) ＝ 20、n(fed) ＝ 21，四組皆 p < 0.05；從散佈圖判讀的平均約為 MCH 0.52→0.78、OCT 0.32→0.58、EA 0.53→0.88、PA 0.40→0.62 ΔF/F，※ 從圖 6A 判讀）。作者說反應曲線的**形狀**（氣味專屬的特徵）在兩種狀態下「看起來維持不變」（原文 "appeared to be preserved"，是觀察性的弱陳述，沒有量化），改變的是整體幅度。

**這一節有一處選擇性呈現。** 正文寫「6-methyl-5-heptan-2-one 與 geranylacetate 在飢餓果蠅身上有上升的趨勢但未達統計顯著（data not shown）」。所以**實際測了六種氣味，圖上只放了四種顯著的**；兩種未達顯著的既沒有圖也沒有數值。這不影響「飢餓抬高反應」的方向，但使「所有氣味都一樣」這個印象失去部分根據。

**食慾制約本身也可能改變 MVP2，但證據較弱。** 補充圖 S5A、S5B 顯示糖訓練後 CS+ 相對 CS− 的峰值**上升**，但只有 OCT 為 CS+ 那一組顯著（n(mock) ＝ 9、n(trained) ＝ 11，P < 0.05），MCH 為 CS+ 那一組不顯著（n ＝ 7 與 7，P > 0.05）。作者在正文用的措辭是「appetitive conditioning **may** potentiate」，本頁照此保留為可能而非結論。

#### 3.5 MVP2 的輸出是食慾記憶表現的全時段必要條件

以 shi^ts1^ 在測驗前 30 分鐘起阻斷 MVP2，30 分鐘、3 小時與 24 小時的糖記憶**全部**受損（圖 6B–6D）：30 分鐘（R83A12：Kruskal-Wallis，n ＝ 9，p < 0.01；MB112C：Kruskal-Wallis，n ＝ 8–9，p < 0.01）、3 小時（R83A12：ANOVA，n ≥ 11，p < 0.01）、24 小時（R83A12：ANOVA，n ＝ 10–12，p < 0.01；MB112C：ANOVA，n ＝ 10–12，p < 0.01）。全程留在 23 °C 的對照無顯著差異（補充圖 S5C–S5E）。

⚠️ **3 小時那一格只有一條驅動品系。** 圖 6C 只畫了四根柱（wild-type、shi^ts1^、R83A12、R83A12/shi^ts1^），圖說也只列 R83A12 的統計，**沒有 MB112C 組**；而 30 分鐘與 24 小時兩格都有兩條品系。正文卻概括為「Performance of flies with blocked MVP2 neurons was statistically different to that of their respective controls at every time point (Figures 6B–6D)」。由於 R83A12 另外標到六顆食道下神經節細胞，3 小時這一格缺少排除那六顆的獨立證據（單一來源自身不一致，標 ⚠️ 記錄）。

**嫌惡與食慾的時間輪廓因此是分開的：** 同一顆神經元的輸出，對嫌惡記憶只在 30 分鐘必要，對食慾記憶在三個時間點都必要。作者把這個不對稱當成「MVP2 在兩種作業裡扮演的角色不同」的證據——在嫌惡作業裡它是被學習改寫的對象，在食慾作業裡它是表現記憶所需的常設通道。

#### 3.6 人工活化 MVP2 讓飽食果蠅表現出食慾記憶

飢餓果蠅受訓後移回食物瓶，3 小時記憶被壓抑（圖 6E，全程 23 °C，所有組別都低，wild-type 約 0.09，※ 從圖判讀；R83A12：ANOVA，n ＝ 10，p > 0.2；MB112C：ANOVA，n ＝ 9–10，p > 0.3）。同樣的餵食處理，但測驗前 15 分鐘起升到 33 °C 活化 MVP2，表達 dTrpA1 的兩組記憶回來了（圖 6F；R83A12：ANOVA，n ＝ 11–19，p < 0.01；MB112C：ANOVA，n ＝ 14–17，p < 0.01；兩組約 0.16，**五根對照介於約 −0.02 與 0.05 之間**，※ 從圖 6F 判讀）。

**在已經飢餓的果蠅身上再活化 MVP2，沒有進一步改善**（圖 6G；R83A12：ANOVA，n ＝ 9–10，p > 0.5；MB112C：Kruskal-Wallis，n ＝ 8–10，p > 0.1）。這與「飢餓時這條通道已經打開」相符，但**這是陰性結果，而本篇沒有做效力分析**：圖 6G 的 dTrpA1/MB112C 組約 0.36，兩個對照組約 0.22 與 0.25（※ 從圖判讀），差距不算小，n 僅 8–10。所以正確的說法是「未達顯著」，不是「沒有差別」。

**MP1 那一側是鏡像。** 作者以 `c061-GAL4;MBGAL80` 驅動 shi^ts1^ 重做 Krashes 2009：只有在測驗前 30 分鐘起升溫阻斷 MP1 的飽食果蠅，才表現得出 3 小時糖記憶（補充圖 S5F、S5G；23 °C 對照 ANOVA，n ＝ 10，P > 0.2；33 °C 阻斷 ANOVA，n ＝ 10–12，P < 0.001）；在飢餓果蠅身上阻斷 MP1 同樣沒有加成（S5H；ANOVA，n ＝ 8，P > 0.1）。**所以「阻斷 MP1」與「活化 MVP2」在行為上做出同一件事。** `※ 推論`：若把「飽食時 MP1 持續活躍」當成等同於人工活化 MP1，則「活化 MP1 的下游效果」與「阻斷 MVP2」也對得上——**但本篇沒有做過活化 MP1 的實驗**，這一半是由飽食組的行為推得的。這個雙向的對應，是本篇把 MP1→KC-MVP2 串成一條通路的主要依據。

**飢餓對下游的效果在補充資料裡。** 補充圖 S6A 顯示 M4β′ 軸突的氣味反應在飢餓果蠅身上明顯小於餵食果蠅（原圖說寫「for both OCT and MCH **and** between LED OFF and LED ON. (All Mann-Whitney, P < 0.05, n = 5–12)」；**※ 推論**：照字面是 2×2 四種情形，但圖說沒有逐格列出）；補充圖 S6B 顯示 V2αV2α′ 在飢餓與餵食之間、LED ON 與 OFF 之間都沒有差別（全部 P > 0.7，n ＝ 5–13）。**這一步是整條因果鏈的關鍵環節，卻只放在補充圖，而且餵食那一組是「data from Figure 4」——拿先前實驗的資料重用，不是與飢餓組同批收的**（補充圖 S6 圖說明言）。正文另外提到，M4/6 **樹突**區的氣味反應在飢餓與餵食之間看不出差別，這一項是 `data not shown`，無從檢驗。

### 四、討論

**作者的主張一：MP1 對 KC-MVP2 突觸的調控，同時是嫌惡學習的教學訊號與食慾動機的門控。** 支持這個主張的是一組鏡像關係——阻斷 MP1 與活化 MVP2 都讓飽食果蠅表現出糖記憶，兩者在飢餓果蠅身上都沒有加成。**這是強的行為學證據，但它是相關而非因果鏈的直接量測**：本篇沒有在操作 MP1 的同時量 MVP2 的活性。「飽食 → MP1 活躍 → MVP2 變弱」這三步裡，第一步引自 Plaçais & Preat 2013、第三步由本篇量到（圖 6A），**中間那一步沒有人在同一個實驗裡連起來**。

**作者的主張二：MVP2 的前饋抑制把 KC-MVP2 突觸的壓低「符號反轉」成 KC-M4/6 的表觀增強。** 這條推論把 Hige 2015 的壓低與 Owald 2015／Bouzaiane 2015 的抬高接在一起，是本篇最有解釋力的一層。**它的證據是間接的**：本篇證明了 MVP2 活化會壓低 M4/6（圖 4A），也證明了嫌惡學習會壓低 MVP2（圖 2C–2F），但**沒有在同一批果蠅身上同時量 MVP2 與 M4/6 在訓練前後的變化**。作者自己用的措辭是「we propose that the observed increase in odor-drive to M4/6 after aversive learning **results from** reduced feed-forward inhibition from MVP2」——是提案，不是示範。

**作者的主張三：這種「一個神經元上的可塑性經前饋抑制改變它處輸出效能」的設計，可能是果蠅與其他動物腦中的通則。** 作者引小鼠杏仁核的例子（Bissière et al. 2003：多巴胺抑制局部中間神經元的前饋抑制以利 LTP 誘發）作類比。**這一段是類比，不是本篇的資料。**

**作者的主張四：MVP2 主要由 αβ 表層（αβs）的 KC 驅動。** 依據是 MVP2 的樹突在 αβs 比 αβ 核心（αβc）密集（引 Krashes 2009），而 αβs 同時促成趨近與迴避、αβc 特別重要於趨近（引 Perisse et al. 2013）。**這一步完全建立在他人的解剖與行為結果上，本篇沒有做 KC 次群的操作。**

**一個被作者誠實指出、但沒有解決的落差。** MVP2 的可塑性持續至少 3–4 小時（圖 2E、2F），但它的輸出對 3 小時嫌惡記憶已非必要（圖 2H）。作者提出「更持久的 MVP2 可塑性或許是嫌惡記憶在網路他處形成與表現的許可閘」，並引 Bouzaiane 2015 的「不同記憶階段用不同 MBON 組合」。**這是推測，本篇沒有檢驗。**

**與既有模型的一處張力：解剖預測與功能結果相反。** MVP2 的末梢密集落在 V2α／V2α′ 的樹突堆內卻不抑制它們，稀疏落在 M4/6 的出葉段卻強烈抑制它們。作者的解釋有兩層：一是 M4/6 的接點位在主軸突段，類似哺乳類的胞體周邊抑制（perisomatic inhibition），可在 KC 輸入整合完成後控制輸出增益；二是落在 α2 區的 MVP2 末梢可能接的是該區的 DAN 或其他神經元，而不是 V2α 本身。**兩層都是推論，本篇沒有做電顯確認接點，也沒有測 α2 區 DAN 的反應。**

### 五、問題與限制

1. **抑制的正負號由鈣成像推定，不是直接量到的。** 圖 4A 顯示活化 MVP2 時 M4β′ 的鈣訊號下降，這與抑制相符，但鈣訊號下降也可以來自別的原因（例如突觸前抑制改變了 KC 的輸入）。本篇沒有做電生理，也沒有操作 GABA 受體。相對地，[[s-aso-2023-upwind-neurons]] 以膜片鉗直接量到 MBON-α1 對下游的抑制性電位，[[s-huang-2024-dopamine-memory-dynamics]] 以受體敲低驗證，兩者的強度高於本篇。
2. **因果鏈的三處接點都沒有在同一個實驗裡連起來。** (a) 操作 MP1 時沒有量 MVP2 的活性；(b) 訓練前後沒有在同一批果蠅身上同時量 MVP2 與 M4/6；(c) 飢餓實驗（圖 6A）與下游效果（補充圖 S6A）用的是不同批果蠅，而且 S6A 的餵食組是重用圖 4 的資料。所以「MP1 → KC-MVP2 → M4/6 → 行為」這條鏈是由四段各自獨立的證據拼起來的。
3. **三種量化方式混用，縱軸不可互相比較。** 圖 2 用正規化後的差值曲線峰下面積（補充方法式 i：以同一次實驗中 CS+ 與 CS− 平均曲線在 0–12.5 秒的積分為分母）；圖 6A 的天真氣味反應**每隻只做一輪、完全沒有正規化**，縱軸是原始 ΔF/F；補充圖 S6 又改用整段曲線下面積（Σa–c）。三者的刻度不同，不能跨圖比大小。
4. **圖 2D／2F 的縱軸單位無法驗算。** 圖說寫「percent difference to the mean mock integrated peak response」，而這個百分比的算式在正文、方法節與補充方法中都沒有出現（本庫已 `grep` 全文與補充全文，該字串只出現在圖 2D、2F 與補充圖 S5B 的圖說）。柱值達到約 −350；若按字面理解為「相對 mock 平均的百分差」，mock 組自身應為 0，而圖上 mock 組並非 0（約 −10 至 −80，※ 從圖 2D、2F 判讀）。**所以這個量只能讀出正負號與組間差距，絕對值不可引用。**
5. **兩套行為實驗的動物條件不同，不可並排比較。** shi^ts1^ 實驗用 4–8 日齡、25 °C 與 60% 相對濕度飼養的果蠅，測前升溫 30 分鐘；dTrpA1 實驗用 8–11 日齡、20 °C 與 50% 相對濕度飼養的果蠅，測前升溫 15 分鐘（補充方法）。圖 5A–B 與圖 5C–D 並排呈現，但基線趨避強度差很多（圖 5A 的 wild-type 約 −0.28，圖 5C 的 wild-type 約 −0.61，※ 從圖判讀）。**另外，同一張圖裡「只帶 UAS-shi^ts1^」這個對照出現兩次（左右兩組各一），數值可相差約 0.2（圖 5B：約 −0.27 與約 −0.47，※ 從圖判讀），與作者宣稱的效果量同一個量級。** 作者的統計設計（每個驅動品系各自與自己的兩個對照比）已經避開了這個問題，但柱狀圖並排會誘使讀者做跨組比較。
6. **幾個陰性結果缺少效力分析。** 圖 6G（飢餓果蠅再活化 MVP2）的 dTrpA1/MB112C 約 0.36、兩個對照約 0.22 與 0.25（※ 從圖判讀），n 僅 8–10，p > 0.1；圖 2H（3 小時嫌惡記憶）n ＝ 9–25，p > 0.2 與 p > 0.9。這些應讀為「未達顯著」，不是「沒有差別」。**正面的是，圖 4B 那組陰性結果有三種陽性對照撐著（補充圖 S3A–S3C），作者也明確劃出適用範圍（只測了這兩種氣味、這一段軸突、這一種活化強度）。**
7. **選擇性呈現與未展示資料。** 圖 6A 實際測了六種氣味，只放了四種顯著的，另兩種「有上升趨勢但未達顯著」是 `data not shown`；M4/6 **樹突**區飢餓與餵食無差別也是 `data not shown`，而這一項正是作者用來主張「抑制作用在軸突段而非樹突」的根據之一。
8. ⚠️ **本庫稽核：許可溫度對照的三個 P 值與該圖的結論相反。** 補充圖 S2 的標題寫「Expressing UAS-*shi*^ts1^ or UAS-*dTrpA1* in MVP2 neurons **does not disrupt** 30 min aversive memory performance at the permissive temperature」，正文也寫「experiments performed at permissive 23 °C throughout did not reveal significant differences between the relevant groups (Figure S2A)」。但同一張圖的圖說自己列出：**S2A 的 MB112C 組 ANOVA，n ＝ 10–12，P < 0.01；S2B 的 R83A12 組 ANOVA，n ＝ 8–10，P ＝ 0.03**。補充圖 S4 同型：標題寫「does not alter odor avoidance behavior at permissive temperature」，而 **S4B 的 R83A12 組 ANOVA，n ≥ 16–20，P < 0.05**（同一句的 MB112C 寫成「P > 0.01」，閾值也與全篇其餘處使用的 0.05 不一致）。本庫以 150 dpi 渲染檢視過補充圖 S2 與 S4 的圖面，**三格柱狀圖上都沒有標星號**，而柱高方向與主圖相同（例如 S2A 的 MB112C/shi^ts1^ 約 −0.43，兩個對照約 −0.49 與 −0.52，※ 從圖判讀，也就是在**許可溫度**下就已經比對照不趨避）。**兩種可能：這些 P 值如實，則對應主圖（圖 2G、圖 5B）的結果不能全部歸因於升溫後的神經阻斷；或是不等號方向印錯。無論哪一種，許可溫度對照在這三格沒有發揮它該有的排除作用。** 依本庫規則，這屬於單一來源自身不一致，標 ⚠️ 記錄、不需人類裁決。
9. ⚠️ **其餘三處自身不一致（都輕微）。** (a) 圖 6C（3 小時食慾記憶）只有 R83A12 一條驅動品系，正文卻寫「at every time point」（見 3.5）。(b) 圖 4B 的 MCH 組有顯著交互作用與 p ＝ 0.001 的事後比較，正文與圖標題寫成「no effect」（見 3.3）。(c) 圖 5 的圖例把 `dTrpA1;R83A12` 印成 **`dTrpA1;R83A21`**，補充圖 S4 的圖例沿用同一個誤植；全篇其餘處皆為 R83A12。
10. **模型圖的一半不是本篇的資料。** 圖 7A 把 V1 DAN、PAM DAN、dNPF 神經元都畫進迴路，但本篇沒有對這三者做任何操作或量測——V1 引 Séjourné et al. 2011、PAM 對 M4/6 的可塑性引 Owald et al. 2015、dNPF 對 MP1 的抑制引 Krashes et al. 2009 與 Wu et al. 2003。**圖 7 的四格裡，由本篇資料支撐的只有 MVP2 與 M4/6 兩個節點，以及它們之間那一條線。** 另外，同一張圖的圖說在 (A) 寫「MP1 and V1 DANs」、在 (B) 寫「phasic MP1 and MV1-released dopamine」，同一顆細胞在同一張圖的圖說裡用了 V1 與 MV1 兩種寫法。

### 六、未來

**作者自陳的方向。** 第一，KC-MVP2 突觸本身是否也有雙向可塑性，而且方向與 KC-M4/6 相反（討論節明言「It is possible that…」，未測）。第二，落在 α2 區的 MVP2 末梢究竟接到誰——作者推測是該區的 DAN 或其他神經元（引 Aso 2014a），這需要電顯或配對記錄來回答。第三，這種「一處可塑性經前饋抑制改寫他處輸出」的設計在腦中有多普遍。

**本庫關注的後續。** 本篇留下的三個開口，庫內已有部分被後續論文接手：

- **MVP2→M4/6 的接點在哪裡、有幾個。** 本篇只有光學共定位與功能抑制；[[s-felsenberg-2018-memory-extinction]]（2018）以 FAFB 電顯數出 MVP2→M4β′ 47 個、→M6 右 17／左 16 個突觸，並指出接 M6 的點集中在樹突根部，與本篇「接在主軸突段、作用類似胞體周邊抑制」的推論**位置不同**（本篇說在出葉段的軸突，Felsenberg 2018 說在樹突根部）。兩者都以解剖為據，本庫尚未有來源做直接的對照，記為可查的空缺。
- **MVP2 的可塑性持續而行為需求不持續。** [[s-wang-2023-forgotten-memory-retrieval]]（2023）在這個方向上走得最遠：阻斷 MVP2 於訓練後 3 小時，會毀掉八天後才被叫回來的記憶，而該篇把「學到的相對氣味專一性要由 MBON-γ1pedc>αβ 建立」這個說法歸給 Perisse 等人。**2026-12-04 查核：Wang 2023 那一句的參考文獻第 42 條列的是 Perisse et al., "Different Kenyon Cell Populations Drive Learned Approach and Avoidance in Drosophila", *Neuron* 79, 945–956——那是 Perisse 2013 的 KC 論文，而該篇把年份印成 2016。** 所以嚴格說，Wang 2023 引的不是本篇（內容上指的應是本篇，但引文對不上）。本頁原寫「該篇引用的正是本篇」，已更正。無論如何，本篇那道「許可閘」的推測，在庫內已經有一個具體的候選功能。
- **飢餓作為記憶表現的門控。** [[s-yan-2026-pam-dpm-sleep-ltm]] 與 [[s-frances-2026-sugar-sensor-ltm]]（皆 2026）都把飢餓從「動機前提」變成「機制變數」，但兩者處理的是**鞏固期**（訓練後幾小時），本篇處理的是**提取期**（測驗前 15–30 分鐘）。這兩段時間窗在庫內還沒有被放在一起比較過。

**尚未被任何一篇回答的。** 本篇示範了下游的表觀增強可以來自上游抑制鬆開，但**沒有人在同一批動物身上同時量過這兩層**。要分辨「KC-M4/6 突觸自己變強」與「MVP2 的抑制鬆開」，需要在阻斷 MVP2 輸出的條件下重做嫌惡訓練，再看 M4/6 的增強還在不在——這個實驗本篇沒有做，本庫其他來源也沒有做。它是一個設計明確、代價不高的判別實驗（登記於 [[syn-contradictions]] 的空缺清單）。

---

## 圖

> 七張主圖全部收錄（本篇主圖恰為七張）。補充圖 S1–S6 本庫已取得，但依規格只重製主圖，補充圖的內容寫在上文相應段落。原圖說照抄自 PDF，希臘字母已依 300 dpi 渲染還原（`pdftotext` 會把 γ 抽成 g、α/β 抽成 a/b）。

### 圖 1：MVP2 是蕈狀體的局部 GABA 中間神經元

![Figure 1：MVP2 的形態、極性、與 MP1 的交錯、以及 GABA 染色](../../assets/perisse2016-fig1.jpg)

<small>圖片出處：Perisse E, Owald D, Barnstedt O et al. *Neuron* 90(5):1086–1099 (2016)，Figure 1。© 2016 作者，CC BY 4.0 授權（可自由使用與散布）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4893166/)。</small>

> **原圖說（Figure 1. MVP2 MBONs Are Local GABAergic Interneurons of the MB）：** (A and B) (A) R83A12-GAL4- and (B) MB112C-GAL4-driven UAS-mCD8::GFP labels a single MVP2 neuron per hemisphere. The most prominent MVP2 neuron process innervates the heel (γ1) regions of the MB. MB co-labeled (magenta) with 247-LexA::VP16-driven lexAop-rCD2::mRFP. (C) DenMark labels MVP2 dendrites in γ1 and αβ surface at the base of the MB peduncle. The presynaptic active zone marker Syd-1 labels large puncta throughout the α and β lobes and around and outside the MB in the crepine and superior intermediate protocerebrum (see also Figure S1; Movie S1). Inset shows single confocal section through MVP2 dendrites detailing innervation of the γ and αβs, but not αβc or α′β′ regions. A ring of Syd-1 labeling within the dendritic field suggests MVP2 also feed back within the αβs. Scale bars 20 μm. (D1–D3) (D1) MVP2 dendrites labeled by R12G04-LexA;lexAop-rCD2::mRFP are interspersed with (D2) processes of MP1 DANs labeled by R22B12-GAL4;UAS-mCD8::GFP. (D3) merge of (D1) and (D2); scale bar 10 μm. (E1–E3) (E1) GABA immunostaining overlaps with (E2) MVP2 labeled with MB112C;UAS-mCD8::GFP. (E3) Merge of (E1) and (E2); scale bar 10 μm.

**圖說中譯：** (A 與 B) (A) 由 R83A12-GAL4 與 (B) 由 MB112C-GAL4 驅動的 UAS-mCD8::GFP，各標到每半腦一顆 MVP2 神經元。MVP2 最顯著的分枝支配蕈狀體的 heel（γ1）區。蕈狀體以 247-LexA::VP16 驅動的 lexAop-rCD2::mRFP 共標為洋紅色。(C) DenMark 標出 MVP2 位於 γ1 與蕈狀體柄基部 αβ 表層的樹突。突觸前活化區標記 Syd-1 在 α 葉與 β 葉全段、以及蕈狀體周圍與外部的 crepine 與 superior intermediate protocerebrum 標出大顆粒（另見圖 S1、影片 S1）。插圖為通過 MVP2 樹突的單一共軛焦切片，顯示其支配 γ 與 αβs，但不支配 αβc 或 α′β′ 區。樹突場內的一圈 Syd-1 標記顯示 MVP2 也在 αβs 內回饋。比例尺 20 μm。(D1–D3) (D1) 由 R12G04-LexA;lexAop-rCD2::mRFP 標記的 MVP2 樹突，與 (D2) 由 R22B12-GAL4;UAS-mCD8::GFP 標記的 MP1 多巴胺神經元分枝交錯。(D3) 為 (D1) 與 (D2) 的合併；比例尺 10 μm。(E1–E3) (E1) GABA 免疫染色與 (E2) 以 MB112C;UAS-mCD8::GFP 標記的 MVP2 重疊。(E3) 為 (E1) 與 (E2) 的合併；比例尺 10 μm。

**解讀：** **這張圖真正該看的是 A 格的下半部，而圖說一個字也沒提。** A 格裡佔掉整個下半視野的那片綠色分枝網路不是 MVP2，而是 R83A12 另外標到的六顆食道下神經節細胞——**正文在前一頁（期刊第 1087 頁）寫了這件事，而圖 1 所在的第 1088 頁，圖說一個字也沒提。**這決定了後面所有行為實驗的讀法：**凡是只用 R83A12 的結果，都沒有排除那六顆細胞的貢獻**，而本篇有一格（圖 6C，3 小時食慾記憶）正是只有 R83A12。把 A 與 B 並排，就能一眼看出 MB112C 乾淨多少，這也是本篇把兩條品系都跑一遍的理由。

**第二個該看的是 D2 格的品系編號。** 圖說寫 MP1 由 `R22B12-GAL4` 標記，而這個品系在正文與補充方法的品系清單裡都沒有出現（本庫已 `grep` 全文與補充全文，`R22B12` 只出現在這一行圖說）。它只用於這張解剖圖，不影響任何功能結論，但引用這張圖時要寫明。

**C 格的插圖是全圖資訊密度最高的一格。** 它把 MVP2 樹突的支配範圍切到次區室的精度：支配 γ 與 αβ 的**表層**（αβs），不支配 αβ **核心**（αβc）與 α′β′。這一點後來被作者用來主張 MVP2 主要由 αβs 的 KC 驅動，進而論證「進入 MVP2 的訊號在趨近與迴避之間本來就不平衡」。**但那一步靠的是他人的資料**（αβs 與 αβc 的行為分工引 Perisse et al. 2013），本篇只提供了解剖的前半。

**E 格的證據強度要說清楚。** GABA 免疫染色與 MVP2 的**細胞體**重疊，這支持它是 GABA 性，但不等於量到了抑制性傳遞。本庫 [[e-mbon-gamma1pedc]] 已記錄另外兩份連結體的傳遞物質預測（BANC 標「已驗證」、MaleCNS v1.0 自動預測信心約 0.69）都是 GABA，三者方向一致。

### 圖 2：嫌惡學習持續壓低 MVP2 的受訓氣味驅動，但輸出只在短期記憶必要

![Figure 2：MVP2 的鈣成像與嫌惡記憶的行為實驗](../../assets/perisse2016-fig2.jpg)

<small>圖片出處：Perisse E, Owald D, Barnstedt O et al. *Neuron* 90(5):1086–1099 (2016)，Figure 2。© 2016 作者，CC BY 4.0 授權（可自由使用與散布）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4893166/)。</small>

> **原圖說（Figure 2. Aversive Learning Drives Persistent Depression of Conditioned Odor Drive to MVP2 Neurons yet Output Is Only Required to Express Short-Term Aversive Memory）：** (A) Schematic of MVP2 neuron showing imaging plane (dotted line). (B) Example pseudocolor images of baseline and MCH-evoked GCaMP fluorescence recorded from MVP2 dendrites in a living fly. ROI indicated by white ellipse. (C) Aversive conditioning depresses the relative CS+ to CS− odor-drive to MVP2 neurons. CS+ and CS− odor-evoked calcium transients were imaged 30–60 min after mock or regular shock conditioning (red curves: OCT, blue curves: MCH). Data are mean [solid line] ± SEM [shaded area] normalized curves (see Experimental Procedures). (D) Bar graphs represent percent difference to the mean mock integrated peak response (4.5 ± 1.5 s after odor delivery, see methods) (Mann-Whitney U-test; OCT is CS+ (top): n(mock) = 7, n(trained) = 11, p < 0.05. MCH is CS+ (bottom): n(mock) = 8, n(trained) = 11, p < 0.05). Difference of responses evoked by CS+ and CS− after aversive conditioning relative to the mean responses after mock training (red curve: OCT is CS+, blue curve: MCH is CS+). Data are mean [solid line] ± SEM [shaded area] normalized curves (see Experimental Procedures). (E and F) Same as in (C) and (D), but odor-responses were imaged 3 to 4 hr after training. Bar graphs represent percent difference to the mean mock integrated peak response (4.5 ± 1.5 s after odor delivery) (Mann-Whitney U-test; OCT is CS+ (top): n(mock) = 5, n(trained) = 5, p < 0.05. MCH is CS+ (bottom): n(mock) = 11, n(trained) = 8, p < 0.05). (G) Blocking output from R83A12 or MB112C neurons during testing impaired 30 min aversive memory performance compared to the relevant controls (Kruskal-Wallis, n = 18–22, p < 0.001 and ANOVA, n = 10–13, p < 0.01, respectively). (H) Blocking output from R83A12 or MB112C neurons during testing did not impair 3 hr aversive memory (Kruskal-Wallis, n = 25, p > 0.9 and ANOVA, n = 9 to 10, p > 0.2, respectively). (I) Activating R83A12 or MB112C neurons during testing impaired 30 min aversive memory (ANOVA, n = 9 to 10, p < 0.001 and ANOVA, n = 13 to 14, p < 0.01, respectively). (G–I) Schematics depict temperature protocols. All flies were trained at 23 °C and tested at 33 °C. Data are mean ± SEM. See Figure S2 for permissive control. Asterisks indicate statistical significance.

**圖說中譯：** (A) MVP2 神經元示意圖，虛線為成像平面。(B) 活體果蠅 MVP2 樹突的基線與 MCH 誘發 GCaMP 螢光的偽彩範例影像，白色橢圓為感興趣區。(C) 嫌惡制約壓低 MVP2 神經元對 CS+ 相對於 CS− 的氣味驅動。CS+ 與 CS− 誘發的鈣瞬變在 mock 或正式電擊制約後 30–60 分鐘成像（紅色曲線：OCT；藍色曲線：MCH）。資料為正規化曲線的平均值（實線）± 標準誤（陰影區）（見實驗方法）。(D) 長條圖代表相對於 mock 組平均整合峰值反應的百分差（氣味遞送後 4.5 ± 1.5 秒，見方法）（Mann-Whitney U 檢定；OCT 為 CS+（上）：n(mock) ＝ 7、n(trained) ＝ 11，p < 0.05。MCH 為 CS+（下）：n(mock) ＝ 8、n(trained) ＝ 11，p < 0.05）。嫌惡制約後 CS+ 與 CS− 誘發反應之差，相對於 mock 訓練後的平均反應（紅色曲線：OCT 為 CS+；藍色曲線：MCH 為 CS+）。資料為正規化曲線的平均值（實線）± 標準誤（陰影區）（見實驗方法）。(E 與 F) 同 (C) 與 (D)，但氣味反應於訓練後 3 至 4 小時成像。長條圖代表相對於 mock 組平均整合峰值反應的百分差（氣味遞送後 4.5 ± 1.5 秒）（Mann-Whitney U 檢定；OCT 為 CS+（上）：n(mock) ＝ 5、n(trained) ＝ 5，p < 0.05。MCH 為 CS+（下）：n(mock) ＝ 11、n(trained) ＝ 8，p < 0.05）。(G) 測驗期間阻斷 R83A12 或 MB112C 神經元的輸出，30 分鐘嫌惡記憶表現相較於相關對照受損（分別為 Kruskal-Wallis，n ＝ 18–22，p < 0.001；與 ANOVA，n ＝ 10–13，p < 0.01）。(H) 測驗期間阻斷 R83A12 或 MB112C 神經元的輸出，不損害 3 小時嫌惡記憶（分別為 Kruskal-Wallis，n ＝ 25，p > 0.9；與 ANOVA，n ＝ 9 至 10，p > 0.2）。(I) 測驗期間活化 R83A12 或 MB112C 神經元，損害 30 分鐘嫌惡記憶（分別為 ANOVA，n ＝ 9 至 10，p < 0.001；與 ANOVA，n ＝ 13 至 14，p < 0.01）。(G–I) 示意圖描繪溫度流程。所有果蠅皆於 23 °C 訓練、33 °C 測驗。資料為平均值 ± 標準誤。許可溫度對照見圖 S2。星號表示統計顯著。

**解讀：** **第一個視覺陷阱在 G、H、I 三格的縱軸：表現指數全部是負值，而且越負代表記憶越好。** 嫌惡記憶讓果蠅躲開 CS+，PI 因此為負；受損的組別**比較靠近零**。所以圖 G 裡那兩根標了星號的柱子（R83A12/shi^ts1^ 約 −0.145、MB112C/shi^ts1^ 約 −0.195，※ 從圖判讀）是**最短**的兩根，而不是最長的。習慣看正值 PI 的讀者（例如本篇圖 6 的食慾記憶）很容易把方向讀反。

**第二個該注意的是 D 與 F 的縱軸刻度沒有可驗算的定義。** 柱值落在約 −160 到 −350，單位寫作「相對 mock 組平均整合峰值反應的百分差」，但這個百分比怎麼算，正文、方法節與補充方法都沒有寫（補充方法的式 i 定義的是**曲線**的正規化，不是柱狀圖的百分比）。**2026-12-04 驗收輪更正**：本頁原寫「圖上 mock 組並非 0」，據以主張這個量連定義都對不上。放大重看，**mock 的柱高確實是 0，向下延伸的那一段是標準誤誤差棒**（D 的兩格約到 −35 與 −80、F 的兩格約到 −85 與 −105），與「相對 mock 平均的百分差」這個定義自洽。真正的問題不在柱高，而在**分母**：mock 組的 CS+ 與 CS− 峰值差本來就接近零，拿它當分母，百分比會被放大到數百。**所以這兩格可以讀出「訓練組的 CS+ 相對 CS− 明顯較低、mock 組不明顯」與組間的相對大小，但 −160 或 −350 這種絕對值不可移植到別篇或別的讀數上。**

**第三，E/F 與 C/D 之間有一個常被忽略的不對稱。** 30–60 分鐘那一組的 n 是 7／11 與 8／11，3–4 小時那一組是 **5／5** 與 11／8。**「持續 3 到 4 小時」這個時間跨度的主要論據之一，建立在每組 5 隻果蠅上。** 這不使結論失效（p < 0.05），但它是本圖最小的樣本，而且正好落在本篇標題宣稱的「persistent」那一項上。

**第四，G 與 I 的結果方向相同，而這件事本身需要解釋。** 阻斷 MVP2 與活化 MVP2 都讓 30 分鐘嫌惡記憶變差。作者給的理由是兩者都破壞了「相對的氣味專一性」——阻斷讓學到的差異傳不出去，持續活化則讓差異被淹沒。**這個解釋是合理的，但它同時意味著這兩個實驗都不能用來推斷 MVP2 活動的方向與記憶強度的關係**；它們只說明 MVP2 的**氣味專一的動態**是必要的。

**第五，圖 2H 是陰性結果，而本篇沒有為它做效力分析。** 正確的讀法是「3 小時嫌惡記憶未偵測到 MVP2 的必要性」，不是「3 小時嫌惡記憶不需要 MVP2」。**而這一格與圖 2F（3–4 小時痕跡仍在）的對比，正是本篇最有意思的一個落差**——可塑性還在，行為需求卻不在了。

**最後補上論文沒並列的參照值。** 圖 G 的野生型約 −0.41，而同組的 UAS-shi^ts1^ 單獨對照約 −0.30（※ 從圖判讀）；作者明言野生型不納入統計（補充方法）。**所以這張圖裡最像「正常果蠅」的那根柱子，在統計上完全沒有被使用**，它只提供視覺上的尺規。讀者若把受損組直接拿去跟野生型比，會高估效果量。

### 圖 3：MVP2 的末梢與兩群下游 MBON 的解剖關係

![Figure 3：MVP2 與 M4/6、V2αV2α′ 的共標解剖](../../assets/perisse2016-fig3.jpg)

<small>圖片出處：Perisse E, Owald D, Barnstedt O et al. *Neuron* 90(5):1086–1099 (2016)，Figure 3。© 2016 作者，CC BY 4.0 授權（可自由使用與散布）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4893166/)。</small>

> **原圖說（Figure 3. Anatomy of MVP2 Processes in Relation to M4/6 and V2αV2α′ MBONs）：** (A) Confocal projection of single MVP2 neuron with the M4/6 neurons labeled with R83A12-GAL4; UAS-GCaMP6f (orange) and R21D02-LexA; lexAop-rCD2::mRFP (cyan), respectively. Scale bar 20 μm. (B1–B3) Separate and merged channels of single confocal section at the level of the M4/6 dendrites in the β′2 zone showing MVP2 processes intermingled with the M4/6 axonal segment (white arrows). Scale bar 10 μm. (C1–C3) Separate and merged channels of single confocal section at the level of the M6 dendrites in the γ5 zone show no overlap with MVP2 processes except for a large diameter neurite passing through. Scale bar 10 μm. Also see Movie S2. (D) Confocal projection of single MVP2 neuron with the V2αV2α′ neurons labeled with R12G04-LexA; lexAop-rCD2::mRFP (orange) and R71D08-GAL4; UAS-mCD8::GFP (cyan), respectively. Scale bar 20 μm. (E1–E3) Separate and merged channels of single confocal section at the level of the V2αV2α′ dendrites in the α2α′2 zone of the vertical MB lobe showing a single MVP2 process close to the axonal segment of V2αV2α′ (white arrow). (F1–F3) Separate and merged channels of another single confocal section showing several MVP2 processes (white arrows) within the mass of the V2αV2α′ dendrites. Scale bar 10 μm. Also see Movie S3.

**圖說中譯：** (A) 單一 MVP2 神經元與 M4/6 神經元的共軛焦投影，分別以 R83A12-GAL4;UAS-GCaMP6f（橘色）與 R21D02-LexA;lexAop-rCD2::mRFP（青色）標記。比例尺 20 μm。(B1–B3) 位於 β′2 區 M4/6 樹突層面的單一共軛焦切片的分離與合併通道，顯示 MVP2 分枝與 M4/6 的軸突段交錯（白色箭頭）。比例尺 10 μm。(C1–C3) 位於 γ5 區 M6 樹突層面的單一共軛焦切片的分離與合併通道，顯示除了一條穿過的大直徑神經突之外，與 MVP2 分枝沒有重疊。比例尺 10 μm。另見影片 S2。(D) 單一 MVP2 神經元與 V2αV2α′ 神經元的共軛焦投影，分別以 R12G04-LexA;lexAop-rCD2::mRFP（橘色）與 R71D08-GAL4;UAS-mCD8::GFP（青色）標記。比例尺 20 μm。(E1–E3) 位於垂直葉 α2α′2 區 V2αV2α′ 樹突層面的單一共軛焦切片的分離與合併通道，顯示一條 MVP2 分枝貼近 V2αV2α′ 的軸突段（白色箭頭）。(F1–F3) 另一張單一共軛焦切片的分離與合併通道，顯示數條 MVP2 分枝（白色箭頭）位於 V2αV2α′ 樹突的叢集之內。比例尺 10 μm。另見影片 S3。

**解讀：** **這張圖最重要的一點是它與下一張圖（功能連線）方向相反，而論文把這個反差當成發現、不是當成矛盾。** 單看這張圖會得到的預測是：MVP2 抑制 V2α 應該比抑制 M4/6 更強——F 格裡 MVP2 的末梢（五個箭頭所指）就落在 V2α 樹突的正中央，而 C 格裡 γ5 區的 M6 樹突幾乎看不到 MVP2 的訊號。圖 4 的結果正好相反。**所以這一組圖的真正用途，是示範「光學層級的鄰接不能預測功能連線」**，而這正是作者在正文寫下「the detail of light microscope level anatomy is limited」的原因。

**第二個該看的是 B 格與 C 格的差別，它決定了作者後來的機制推論。** B 格（β′2 區）的箭頭標的是 MVP2 分枝與 M4/6 的**軸突段**交錯，不是與樹突；C 格（γ5 區）則是 M6 的樹突，而那裡沒有 MVP2。**所以 MVP2 接的是 M4/6 離開蕈狀體葉的那一段主軸突，不是它的樹突場。** 作者據此類比哺乳類的胞體周邊抑制（perisomatic inhibition），主張 MVP2 控制的是 M4/6「整合完 KC 輸入之後」的輸出增益。**這個位置主張與本庫既有的 [[s-felsenberg-2018-memory-extinction]] 不同**：該篇以 FAFB 電顯追蹤，說 MVP2 接 M6 的突觸集中在**樹突根部**，並據此推論「分流」整棵樹突。兩篇講的位置不同（出葉的軸突段 vs 樹突根部），而兩篇用的是不同的方法（光學 vs 電顯）與不同的目標細胞（M4β′ 為主 vs M6）。本庫記為可查的空缺，不列為跨篇矛盾——因為兩者說的不是同一個接點。

**第三，圖說的「respectively」容易讀反，但沒有錯。** (A) 的句子是「single MVP2 neuron with the M4/6 neurons labeled with R83A12-GAL4;UAS-GCaMP6f (orange) and R21D02-LexA;lexAop-rCD2::mRFP (cyan), respectively」——配對是 MVP2 ↔ R83A12（橘）、M4/6 ↔ R21D02（青），與格內的文字標籤（B1 的 M4/6 為青、B2 的 MVP2 為橘）一致。**本庫查核過這一點，確認沒有錯標**；記下來是因為它的語序會讓人讀成相反的配對。

**第四，這張圖用的是 R83A12 標 MVP2，而不是乾淨的 MB112C。** 由於 R83A12 另標六顆食道下神經節細胞（圖 1A），嚴格說來 A 格與 B 格裡的橘色訊號不能百分之百歸給 MVP2；不過那六顆的分枝侷限在食道下神經節，而這張圖拍的是蕈狀體葉，**所以此處的誤判風險很低**（※ 推論，依據是圖 1A 顯示那六顆的分枝不進入蕈狀體；論文沒有明說）。D 格之後改用 R12G04-LexA 標 MVP2，沒有這個問題。

### 圖 4：MVP2 活化抑制 M4/6，但不抑制 V2αV2α′

![Figure 4：光遺傳活化 MVP2 時下游兩群 MBON 的鈣反應](../../assets/perisse2016-fig4.jpg)

<small>圖片出處：Perisse E, Owald D, Barnstedt O et al. *Neuron* 90(5):1086–1099 (2016)，Figure 4。© 2016 作者，CC BY 4.0 授權（可自由使用與散布）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4893166/)。</small>

> **原圖說（Figure 4. MVP2 Neurons Inhibit Odor-Evoked Responses in M4/6, but Not V2αV2α′ MBONs）：** Odor-evoked GCaMP6f responses measured in (A) M4/6 or (B) V2αV2α′ MBON axons (green) while CsChrimson-expressing MVP2 MBONs (orange) were light-triggered. (A) Schematic of experiment (top left). Data acquired from the most ventral part of M4β′ axons (dashed square). Lower left panels; representative images taken at time points a, b, and c, after MCH presentation without and with stimulation of MVP2 neurons. Calcium traces during OCT (middle top panels, red) or MCH (middle bottom panels, blue) presentation show robust odor-evoked responses in M4β′ axons in absence of LED stimulation. Triggering MVP2 neurons for 1 s with LED ON produced a clear and reversible depression of the odor-evoked calcium transient. Data are mean curves [solid line] ± SEM [shaded area]. Quantification of the ΔF/F at the a–c time points reveals a significant difference in the odor-evoked responses with LED ON (orange) compared to the same time point with LED OFF (gray), for both OCT (top right) and MCH (bottom right) (two-way repeated-measures ANOVA, both interaction effect p < 0.001, n = 9). (B) Schematic of experiment (top left). Data were acquired from the V2αV2α′ proximal axon segment (dashed square). Bottom left panels; representative images taken at time points a, b, and c, after MCH presentation without and with stimulation of MVP2 neurons. Calcium traces during OCT (middle top panels, red) or MCH (middle bottom panels, blue) presentation show robust odor-evoked responses in V2αV2α′ axons without and with LED-triggered stimulation of MVP2 neurons. Data are mean curves [solid line] ± SEM [shaded area]. Quantification of the ΔF/F at the a–c time points reveals no significant difference in the odor-evoked responses with LED ON (orange) compared to the same time point with LED OFF (gray), for both OCT (top right) and MCH (bottom right) (OCT: two-way repeated-measures ANOVA, no interaction effect p > 0.6, n = 13; MCH: Two-way repeated-measures ANOVA, interaction effect p < 0.05, "a" LED OFF versus LED ON, p = 0.001, n = 13).

**圖說中譯：** 在以紅光觸發表現 CsChrimson 的 MVP2 神經元（橘色）的同時，量測 (A) M4/6 或 (B) V2αV2α′ 蕈狀體輸出神經元軸突（綠色）的氣味誘發 GCaMP6f 反應。(A) 左上為實驗示意圖。資料取自 M4β′ 軸突最腹側的部分（虛線方框）。左下方面板為時間點 a、b、c 的代表性影像，分別為不刺激與刺激 MVP2 神經元時遞送 MCH 之後所攝。OCT（中上，紅色）或 MCH（中下，藍色）遞送期間的鈣曲線顯示，在沒有 LED 刺激時 M4β′ 軸突有明顯的氣味誘發反應。以 LED ON 觸發 MVP2 神經元 1 秒，使氣味誘發的鈣瞬變出現清楚且可逆的壓低。資料為平均曲線（實線）± 標準誤（陰影區）。將 a 至 c 時間點的 ΔF/F 量化後顯示，LED ON（橘色）相較於同一時間點的 LED OFF（灰色），氣味誘發反應有顯著差異，OCT（右上）與 MCH（右下）皆然（二因子重複量數變異數分析，兩者交互作用皆 p < 0.001，n ＝ 9）。(B) 左上為實驗示意圖。資料取自 V2αV2α′ 的近端軸突段（虛線方框）。左下方面板為時間點 a、b、c 的代表性影像，分別為不刺激與刺激 MVP2 神經元時遞送 MCH 之後所攝。OCT（中上，紅色）或 MCH（中下，藍色）遞送期間的鈣曲線顯示，在有無 LED 觸發 MVP2 神經元的情況下，V2αV2α′ 軸突都有明顯的氣味誘發反應。資料為平均曲線（實線）± 標準誤（陰影區）。將 a 至 c 時間點的 ΔF/F 量化後顯示，LED ON（橘色）相較於同一時間點的 LED OFF（灰色），氣味誘發反應沒有顯著差異，OCT（右上）與 MCH（右下）皆然（OCT：二因子重複量數變異數分析，無交互作用，p > 0.6，n ＝ 13；MCH：二因子重複量數變異數分析，交互作用 p < 0.05，「a」點 LED OFF 對 LED ON，p ＝ 0.001，n ＝ 13）。

**解讀：** ⚠️ **這張圖的標題與它自己的圖說互相牴觸，而且方向相反。** 標題寫「but Not V2αV2α′ MBONs」，圖說中譯的最後一句卻寫「沒有顯著差異……MCH：交互作用 p < 0.05，『a』點 LED OFF 對 LED ON，p ＝ 0.001」。同一句話前半說沒有差異、後半給出一個 p ＝ 0.001。看圖面更清楚：B 格右下的 a 點標著星號，而且橘色（LED ON）**高於**灰色（LED OFF）（約 2.6 對 2.15 ΔF/F，※ 從圖判讀）。**所以在 MCH 這一組，MVP2 活化對 V2αV2α′ 不是「沒有效果」，而是有一個方向相反的效果。** 本庫依規則標 ⚠️ 記錄（單一來源自身不一致，不需裁決），並提醒：引用「MVP2 不抑制 V2α」時要同時寫出這一格。

**但不要把這一格讀得太重。** 三個理由：a 點是 LED 剛點亮的時刻，光學假影最可能出現在這裡（作者用了 500/10 濾鏡減少 LED 假影，但 a 點正是切換瞬間）；OCT 那一組完全沒有交互作用（p > 0.6）；補充圖 S6B 以整段曲線下面積（Σa–c）重測同一組，LED ON 與 OFF 無差異（P > 0.7，n ＝ 5–13）。**※ 推論：這一格比較可能是單一時間點的假影或偶然，而不是真的興奮作用；但論文沒有討論它，也沒有說明兩種量化方式為什麼給出不同結論。**

**第二個該看的是 A 格 c 點的恢復有過頭的跡象。** MCH 那一組在 c 點（LED 結束後 1 秒）LED ON 約 1.1、LED OFF 約 0.65（※ 從圖判讀），也就是 **LED ON 的曲線在恢復後反而高於沒照光的對照**；曲線圖上也看得到一個小的二次峰。該點沒有標星號，表示事後比較未達顯著。**圖說用「reversible depression」概括，但「可逆」與「回到原樣」不是同一件事**，而本篇沒有量恢復的時間常數。

**第三，這張圖的對照做得紮實，值得單獨記一筆——但要分清楚是哪一種對照。** 補充圖 S3 的三組是**排除假影的陰性對照**，而且全部測在 M4/6 上（也就是 A 格那一組）：未餵 retinal（P > 0.2）、不帶 CsChrimson 轉殖基因（P > 0.05）、不送氣味只照光（P > 0.4），每組 n ＝ 5。**支撐 B 格那個陰性結果的陽性對照不是 S3，而是 A 格本身**——同一套光學與刺激參數在 M4/6 上測得出壓低，所以 V2α 測不到不能歸因於系統不靈敏。**S3 的第三組尤其關鍵**——它排除了「照光本身讓 M4/6 的鈣訊號變動」，所以 A 格的下降確實需要氣味與 MVP2 活化同時存在。本庫 [[c-feedforward-inhibition]] 的陷阱 3 寫著「鈣成像常看不到抑制」；本篇是庫內少數用鈣成像**看得到**抑制的例子，條件是量在軸突而不是樹突、而且活化夠強（0.85 mW/mm²、40 Hz、持續 1 秒）。

**第四，量測範圍比標題窄。** 圖說寫資料取自「M4β′ 軸突最腹側的部分」，也就是 M4/6 這一群裡的一型、一段軸突。標題與正文一律寫成 M4/6。**所以「MVP2 抑制 M4/6」這句話，直接證據只涵蓋 M4β′ 的腹側軸突**；M6（MBON-γ5β′2a）在本篇沒有被單獨量過。

### 圖 5：MVP2 雙向調節天真果蠅的氣味趨避

![Figure 5：阻斷或活化 MVP2 對天真氣味趨避的影響](../../assets/perisse2016-fig5.jpg)

<small>圖片出處：Perisse E, Owald D, Barnstedt O et al. *Neuron* 90(5):1086–1099 (2016)，Figure 5。© 2016 作者，CC BY 4.0 授權（可自由使用與散布）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4893166/)。</small>

> **原圖說（Figure 5. MVP2 Neurons Inhibit Naive Odor Avoidance Behavior）：** (A and B) Blocking MVP2 neuron output in naive flies increases odor avoidance for (A) MCH (R83A12: ANOVA, n = 10–12, p < 0.01; MB112C: ANOVA, n = 8–12, p < 0.01) and for (B) OCT (R83A12: ANOVA, n ≥ 16–20, p < 0.01; MB112C: ANOVA, n = 15 to 16, p < 0.01). (C and D) Stimulating MVP2 neurons in naive flies inhibits odor avoidance for (C) MCH (R83A12: Kruskal-Wallis, n = 10–12, p = 0.01; MB112C: ANOVA, n = 8–12, p < 0.01) and for (D) OCT (R83A12: ANOVA, n = 14–16, p < 0.01; MB112C: Kruskal-Wallis, n = 16–20, p < 0.01). Flies chose between T-maze arms containing MCH or OCT or a clean air stream at 33 °C. See Figure S4 for permissive controls.

**圖說中譯：** (A 與 B) 在天真果蠅身上阻斷 MVP2 神經元的輸出，會增加對 (A) MCH（R83A12：ANOVA，n ＝ 10–12，p < 0.01；MB112C：ANOVA，n ＝ 8–12，p < 0.01）與 (B) OCT（R83A12：ANOVA，n ≥ 16–20，p < 0.01；MB112C：ANOVA，n ＝ 15 至 16，p < 0.01）的氣味迴避。(C 與 D) 在天真果蠅身上刺激 MVP2 神經元，會抑制對 (C) MCH（R83A12：Kruskal-Wallis，n ＝ 10–12，p ＝ 0.01；MB112C：ANOVA，n ＝ 8–12，p < 0.01）與 (D) OCT（R83A12：ANOVA，n ＝ 14–16，p < 0.01；MB112C：Kruskal-Wallis，n ＝ 16–20，p < 0.01）的氣味迴避。果蠅在 33 °C 下於含 MCH 或 OCT 的 T 迷宮臂與清潔氣流之間選擇。許可溫度對照見圖 S4。

**解讀：** **這張圖最有價值的是它論證的形式，不是數值。** 阻斷與活化給出方向相反的結果（阻斷 → 更躲；活化 → 較不躲），這比單一方向的操作強得多——它排除了「任何對這顆神經元的擾動都讓果蠅行為變差」這個平庸解釋。對照圖 2G 與 2I（阻斷與活化都讓嫌惡記憶變差、方向相同），差別很明顯：**在天真趨避這個作業上 MVP2 的效果是有方向的，在記憶作業上則不是。**

**第二個該看的是，這張圖不能跨上下半比較，而版面誘使讀者去比。** A/B 用 shi^ts1^（果蠅 4–8 日齡、25 °C 與 60% 相對濕度飼養、測前升溫 30 分鐘），C/D 用 dTrpA1（8–11 日齡、20 °C 與 50% 相對濕度飼養、測前升溫 15 分鐘）。基線差得很明顯：A 格的野生型約 −0.28，C 格的野生型約 −0.61（※ 從圖判讀），**差距超過本篇任何一個操作的效果量**。四張圖用同一個縱軸範圍並排，會讓人以為可以互相比較。

**第三，拿論文自己的數字算一個它沒報告的量：同一張圖裡重複出現的對照組相差多少。** 圖例只有一種「UAS-shi^ts1^ 單獨」基因型，但它在 A、B 兩格裡各出現兩次（左邊配 R83A12、右邊配 MB112C）。圖 5B 的這兩根黑柱約 −0.27 與 −0.47（※ 從圖判讀），**相差約 0.20**；而同一格 MB112C/shi^ts1^（約 −0.70）相對它那一側的對照，差距約 0.23。**換句話說，批次之間的變異與作者宣稱的效果量是同一個量級。** 作者的統計設計（每個驅動品系只與自己那一側的兩個對照比）已經正確地處理了這件事，所以結論不受影響；但這個數字值得記下來，因為它限定了跨實驗引用絕對值的可信度。

**第四，圖例有一個誤植：`dTrpA1;R83A21`。** 全篇其餘處皆為 R83A12，補充圖 S4 的圖例沿用了同一個錯字。這不影響結果，但用這張圖做教材時要先更正。

**第五，許可溫度對照不是全部過關。** 補充圖 S4B 的圖說寫「R83A12：ANOVA，n ≥ 16–20，**P < 0.05**」，而圖 S4 的標題與正文都說許可溫度下沒有差異（見限制第 8 條）。**圖 5B 的 R83A12 那一組因此失去了它的排除對照。**

### 圖 6：飢餓抬高 MVP2 的反應；活化 MVP2 讓飽食果蠅表現出食慾記憶

![Figure 6：飢餓對 MVP2 的影響與食慾記憶的行為實驗](../../assets/perisse2016-fig6.jpg)

<small>圖片出處：Perisse E, Owald D, Barnstedt O et al. *Neuron* 90(5):1086–1099 (2016)，Figure 6。© 2016 作者，CC BY 4.0 授權（可自由使用與散布）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4893166/)。</small>

> **原圖說（Figure 6. Elevated MVP2 Activity Promotes Appetitive Memory Expression in Hungry Flies）：** (A) Hunger increases odor-evoked responses in MVP2 neurons. Peak responses in starved flies (light curves; mean [solid line] ± SEM [shaded area]) are statistically different to those in fed flies (dark curves; mean [solid line] ± SEM [shaded area]). Flies were exposed to 4-methylcyclohexanol (MCH), 3-octanol (OCT), ethylacetate (EA), or pentylacetate (PA) for 5 s. Top: difference curves (gray) between the mean responses from fed and starved flies. Insets show quantification of peak responses (4.5 ± 1.5 s after odor delivery, see Experimental Procedures; asterisks denote statistical significance; Mann-Whitney U-tests; all n(starved) = 20, n(fed) = 21, p < 0.05). (B–D) Blocking MVP2 output during memory testing impairs appetitive memory performance at all times. Flies were trained at 23 °C and raised to 33 °C before and during testing (B) 30 min, (C) 3 hr, or (D) 24 hr memory. Performance of MVP2;UAS-shi^ts1^ flies was statistically different from controls for (B) (R83A12: Kruskal-Wallis, n = 9, p < 0.01. MB112C: Kruskal-Wallis, n = 8 to 9, p < 0.01), (C) (R83A12: ANOVA, n ≥ 11, p < 0.01), and (D) (R83A12: ANOVA, n = 10–12, p < 0.01. MB112C: ANOVA, n = 10–12, p < 0.01). (E) Feeding flies after training suppresses appetitive memory performance. Hungry flies were trained at 23 °C, then stored in food vials before testing 3 hr memory at 23 °C. No statistical differences were apparent between flies expressing UAS-dTrpA1 in MVP2 neurons and relevant controls (R83A12: ANOVA, n = 10, p > 0.2; MB112C: ANOVA, n = 9 to 10, p > 0.3). (F) Appetitive memory expression is promoted in fed flies by activation of MVP2 neurons 15 min prior to and during testing 3 hr memory (R83A12: ANOVA, n = 11–19, p < 0.01; MB112C: ANOVA, n = 14–17, p < 0.01). Hungry flies were trained, then stored in food vials before testing 3 hr memory at 33 °C. (G) Activating MVP2 neurons does not further enhance appetitive memory performance in hungry flies (R83A12: ANOVA, n = 9 to 10, p > 0.5; MB112C: Kruskal-Wallis, n = 8–10, p > 0.1). Hungry flies were trained, stored in empty vials and tested for 3 hr memory at 33 °C. All data are mean ± SEM. Schematics illustrate the temperature protocols. See Figure S5 for permissive temperature controls.

**圖說中譯：** (A) 飢餓增加 MVP2 神經元的氣味誘發反應。飢餓果蠅的峰值反應（淺色曲線；平均值［實線］± 標準誤［陰影區］）與餵食果蠅（深色曲線；平均值［實線］± 標準誤［陰影區］）有統計差異。果蠅接受 4-甲基環己醇（MCH）、3-辛醇（OCT）、乙酸乙酯（EA）或乙酸戊酯（PA）各 5 秒。上方為餵食與飢餓果蠅平均反應之間的差值曲線（灰色）。插圖為峰值反應的量化（氣味遞送後 4.5 ± 1.5 秒，見實驗方法；星號表示統計顯著；Mann-Whitney U 檢定；全部 n(starved) ＝ 20、n(fed) ＝ 21，p < 0.05）。(B–D) 在記憶測驗期間阻斷 MVP2 的輸出，各個時間點的食慾記憶表現都受損。果蠅在 23 °C 訓練，於測驗 (B) 30 分鐘、(C) 3 小時或 (D) 24 小時記憶之前與期間升溫至 33 °C。MVP2;UAS-shi^ts1^ 果蠅的表現與對照有統計差異：(B)（R83A12：Kruskal-Wallis，n ＝ 9，p < 0.01。MB112C：Kruskal-Wallis，n ＝ 8 至 9，p < 0.01）、(C)（R83A12：ANOVA，n ≥ 11，p < 0.01）、(D)（R83A12：ANOVA，n ＝ 10–12，p < 0.01。MB112C：ANOVA，n ＝ 10–12，p < 0.01）。(E) 訓練後餵食會壓抑食慾記憶表現。飢餓果蠅於 23 °C 訓練，之後存放於食物瓶中，於 23 °C 測驗 3 小時記憶。在 MVP2 表現 UAS-dTrpA1 的果蠅與相關對照之間沒有統計差異（R83A12：ANOVA，n ＝ 10，p > 0.2；MB112C：ANOVA，n ＝ 9 至 10，p > 0.3）。(F) 於測驗 3 小時記憶之前 15 分鐘與測驗期間活化 MVP2 神經元，可促進餵食果蠅的食慾記憶表現（R83A12：ANOVA，n ＝ 11–19，p < 0.01；MB112C：ANOVA，n ＝ 14–17，p < 0.01）。飢餓果蠅受訓後存放於食物瓶中，於 33 °C 測驗 3 小時記憶。(G) 在飢餓果蠅身上活化 MVP2 神經元，不會進一步提升食慾記憶表現（R83A12：ANOVA，n ＝ 9 至 10，p > 0.5；MB112C：Kruskal-Wallis，n ＝ 8–10，p > 0.1）。飢餓果蠅受訓後存放於空瓶中，於 33 °C 測驗 3 小時記憶。全部資料為平均值 ± 標準誤。示意圖說明溫度流程。許可溫度對照見圖 S5。

**解讀：** **第一個該看的是 C 格少了一條驅動品系，而正文概括成「at every time point」。** B 格與 D 格各有**七**根柱（wild-type 一根，再加兩條品系各帶自己的兩個對照），C 格只有四根（wild-type、shi^ts1^、R83A12、R83A12/shi^ts1^），圖說也只列 R83A12 的統計。由於 R83A12 另標六顆食道下神經節細胞，**3 小時這一格缺少以 MB112C 排除那六顆的獨立證據**。⚠️ 標記為單一來源自身不一致。

**第二，B 到 G 六格的縱軸上限不同（0.5、0.5、0.6、0.3、0.3、0.5），所以柱子的視覺高度不能跨格比較。** 這件事在 E 與 F 之間特別重要：F 格那兩根標星號的柱（約 0.165 與 0.16，※ 從圖判讀）在 0.3 的刻度上看起來很高，但換算成絕對值，它們**低於**同一篇 C 格裡飢餓果蠅的 3 小時記憶（野生型約 0.40，※ 從圖判讀）。**※ 推論：活化 MVP2 只把飽食果蠅的記憶表現救回一部分，不是全部。** 兩格的條件不完全相同（C 格全程飢餓、F 格訓練後餵食），所以這個比較只能當成量級的參考；**論文沒有做這個跨格比較，也沒有在同一張圖裡並列這兩個數字。**

**第三，A 格的散佈圖顯示效果顯著但個體重疊很大。** 四種氣味的平均峰值從餵食到飢餓分別約為 MCH 0.52→0.78、OCT 0.32→0.58、EA 0.53→0.88、PA 0.40→0.62 ΔF/F（※ 從圖 6A 的插圖判讀），相對增幅約 50–80%；但兩組的點雲在每一格都大幅重疊，有些飢餓果蠅的值低於多數餵食果蠅。n 相當大（20 與 21），所以顯著性不是靠樣本小僥倖得來，但**這是群體平均的位移，不是個體層級的開關**。

**第四，A 格的四種氣味是從六種裡挑出來的。** 正文寫另外兩種（6-methyl-5-heptan-2-one 與 geranylacetate）「有上升趨勢但未達統計顯著（data not shown）」。**所以「飢餓整體抬高氣味反應」這個說法，在六種氣味裡有四種成立、兩種未達顯著，而圖上只看得到成立的那四種。**

**第五，G 格是陰性結果，圖上的差距卻不小。** dTrpA1/MB112C 約 0.36，MB112C 約 0.22、dTrpA1 約 0.25（※ 從圖判讀），p > 0.1，n ＝ 8–10。**正確的讀法是「未偵測到進一步的提升」，不是「沒有提升」**；本篇沒有做效力分析。這一格承擔的論證份量不輕——它是「飢餓時這條通道已經打開」這個主張的主要依據。

**第六，E 格與 F 格的差別只有一個變數，這是本圖設計最漂亮的地方。** 兩格的果蠅都是飢餓受訓、訓練後餵食、測 3 小時記憶；唯一的差別是 F 格在測驗前 15 分鐘升到 33 °C。**所以 F 格相對 E 格的提升，可以乾淨地歸因於 dTrpA1 的活化**（前提是許可溫度對照成立——補充圖 S5C–S5E 的食慾記憶對照全部 P > 0.05，這一組沒有限制第 8 條的問題）。

### 圖 7：作者提出的四態模型

![Figure 7：MVP2 在嫌惡學習與食慾動機中的四種網路狀態](../../assets/perisse2016-fig7.jpg)

<small>圖片出處：Perisse E, Owald D, Barnstedt O et al. *Neuron* 90(5):1086–1099 (2016)，Figure 7。© 2016 作者，CC BY 4.0 授權（可自由使用與散布）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4893166/)。</small>

> **原圖說（Figure 7. Model Accommodating Role for MVP2 in Aversive Learning and Appetitive Motivation，節錄 A 與 B；C、D 兩格的原文見下方中譯所據的 PDF 第 1095 頁）：** (A) Wiring diagram of the relevant neurons in the MB network. The MP1/PPL1-γ1pedc DANs (green) have a dual role in aversive reinforcement and appetitive motivation and are modulated by the hunger-sensitive dNPF-releasing neurons (black). MP1 and V1 DANs convey negative reinforcing properties of aversive stimuli (minus symbol) to specific zones in the MB ensemble where they modulate the connection between odor-activated KCs (gray, inactive) and the GABAergic MVP2/MBON-γ1pedc>α/β interneuron (magenta) or the V2α (orange) MBONs, respectively. Active MVP2 neurons feed-forward inhibit other parts of the MB network where they modulate the odor-drive to some MBONs including the glutamatergic (Glut) M4/6 MBONs (brown) that promote avoidance behavior. It is currently unclear what other MVP2 projections in the horizontal and vertical lobes connect to (dashed lines). Rewarding stimuli activate positively reinforcing DANs of the PAM cluster (green with plus symbol), which modulate connections between KCs and the M4/6 MBONs. We propose that MVP2 neurons exert their function by bridging between MBON compartments that each have their own DAN input. (B) Mode of the network evoked by aversive training. Red symbolizes high and blue low neural activity. Size of arrowhead indicates relative drive. Sites of plasticity denoted by a change in the size of synaptic connections (circles), with smaller representing depression and larger representing potentiation. For simplicity, only an effect on the neurons carrying the conditioned odor is illustrated. During aversive conditioning, coincidence between odor-driven activity in KCs (now orange) with phasic MP1 and MV1-released dopamine leads to odor-specific synaptic depression (smaller blue circles) between odor-activated KC and the MVP2 and V2α MBONs. After training, the reduced conditioned-odor drive to MVP2 (now blue) selectively weakens feed-forward inhibition onto the conditioned-odor drive to M4/6 MBONs (red) that favor avoidance behavior. Via this feed-forward inhibitory mechanism, MP1-induced synaptic depression at the KC-MVP2 junction is sign-inverted to an apparent potentiation of the KC-M4/6 junction (larger red circle)—importantly, while odor-specificity is maintained.

**圖說中譯（A、B 兩格，C、D 兩格摘要於後）：** (A) 蕈狀體網路中相關神經元的連線圖。MP1/PPL1-γ1pedc 多巴胺神經元（綠色）在嫌惡增強與食慾動機上有雙重角色，並受飢餓敏感的 dNPF 釋放神經元（黑色）調控。MP1 與 V1 多巴胺神經元分別把嫌惡刺激的負增強性質（減號）送到蕈狀體群集中的特定區域，在那裡調控氣味活化的 Kenyon 細胞（灰色，未活化）與 GABA 性的 MVP2/MBON-γ1pedc>α/β 中間神經元（洋紅色）之間、或與 V2α（橘色）蕈狀體輸出神經元之間的連結。活化的 MVP2 神經元前饋抑制蕈狀體網路的其他部分，在那裡調控傳向部分輸出神經元的氣味驅動，包括促進迴避行為的麩胺酸性（Glut）M4/6 輸出神經元（棕色）。MVP2 在水平葉與垂直葉的其他投射連到哪裡，目前並不清楚（虛線）。獎賞刺激活化 PAM 群中提供正增強的多巴胺神經元（綠色加號），後者調控 Kenyon 細胞與 M4/6 輸出神經元之間的連結。我們提出，MVP2 神經元的功能是在各自擁有多巴胺神經元輸入的蕈狀體輸出神經元區室之間搭起橋樑。(B) 嫌惡訓練誘發的網路狀態。**紅色代表神經活動高、藍色代表低；箭頭的大小代表相對的驅動強度；可塑性發生的位置以突觸連結（圓圈）的大小變化表示，較小代表壓低、較大代表增強；為求簡明，圖上只畫出對帶有受訓氣味的神經元的效果。**（這四句是 (B) 格開頭的色碼與符號定義，C、D 兩格的「此時為紅色／藍色」全部依賴它。）在嫌惡制約期間，Kenyon 細胞的氣味驅動活動（此時為橘色）與相位性 MP1 和 MV1 釋放的多巴胺同時出現，造成氣味活化的 Kenyon 細胞與 MVP2 及 V2α 輸出神經元之間的氣味專一突觸壓低（較小的藍色圓圈）。訓練之後，傳向 MVP2 的受訓氣味驅動減少（此時為藍色），選擇性地減弱了對傳向偏好迴避行為的 M4/6 輸出神經元（紅色）的受訓氣味驅動的前饋抑制。透過這個前饋抑制機制，MP1 誘發的 KC-MVP2 接點突觸壓低被**符號反轉**為 KC-M4/6 接點的表觀增強（較大的紅色圓圈）——重要的是，氣味專一性在過程中得以維持。(C) 食慾訓練後餵食的網路狀態：PAM 釋放的多巴胺壓低 KC 與 M4/6 之間的突觸；飽足使 MP1 進入持續活動（紅色），降低傳向 KC-MVP2 接點的整體氣味驅動，把 MVP2 切換到低活動模式（此時為藍色）；學習造成的突觸壓低被減少的 MVP2 抑制有效抵銷，使傳向迴避輸出神經元的驅動維持不變（此時為藍色虛線箭頭），趨近行為因此無法有效表現。(D) 食慾訓練後禁食的網路狀態：飢餓觸發 dNPF 神經元活動（此時為紅色），壓抑 MP1 活動（此時為藍色），使 MVP2 的氣味誘發活動整體提高（此時為紅色），前饋抑制迴避輸出神經元的路徑；增加的前饋抑制加上 KC-M4/6 接點的氣味專一突觸壓低，進一步降低迴避輸出神經元的驅動，使蕈狀體輸出網路偏向促成制約後的趨近行為。

**解讀：** **這張圖畫了八個元件，而只有兩個節點與它們之間那一條線由本篇的資料支撐。** 下表把圖 7A 的每個元件對應到它的證據來源——這是本頁為讀者補上的參照，論文沒有並列：

| 圖 7A 的元件 | 本篇有無直接資料 | 證據來源 |
|---|---|---|
| MVP2（洋紅）的活性與可塑性 | **有** | 圖 2C–2F（學習壓低）、圖 6A（飢餓抬高） |
| MVP2 → M4/6（棕）的抑制 | **有** | 圖 4A（光遺傳活化＋鈣成像），對照見補充圖 S3 |
| MP1（綠，減號）送出負增強 | 無 | 引 Aso et al. 2010、2012；Das et al. 2014；Galili et al. 2014 |
| MP1 的持續活動隨飽足上升 | 無 | 引 Plaçais & Preat 2013 |
| dNPF 神經元（黑）抑制 MP1 | 無 | 引 Krashes et al. 2009、Wu et al. 2003、Shen & Cai 2001 |
| V1 DAN → KC-V2α 的可塑性 | 無 | 引 Séjourné et al. 2011 |
| PAM（綠，加號）→ KC-M4/6 的可塑性 | 無 | 引 Owald et al. 2015 |
| MVP2 在水平／垂直葉的其他投射 | **明示未知**（虛線） | 本篇未測 |

**所以這張模型圖的閱讀方式是：實線裡有兩條是本篇量的，其餘是把既有文獻接上來的骨架。** 本篇最大的貢獻在 B 格那句「sign-inverted」——同一條規則（多巴胺讓突觸變弱）作用在相鄰兩格，一格表現為壓低、另一格表現為表觀增強。**但這句話本身仍是提案**：本篇沒有在同一批果蠅身上同時量 MVP2 與 M4/6 在訓練前後的變化（見限制第 2 條）。

**第二個該看的是 C 與 D 兩格處理的是同一個變數的兩端，而它們和 B 格處理的不是同一種訊號。** B 格的 MP1 是**相位性**（phasic）放電，造成氣味專一的突觸改變；C 格的 MP1 是**持續性**（tonic）活動，造成不分氣味的整體下調。**同一顆多巴胺神經元以兩種時間尺度編碼兩種訊息，這是本篇在概念上最乾淨的一刀**，而且它有對應的資料：氣味專一性來自圖 2（只有 CS+ 下降），整體性來自圖 6A（四種氣味全部上升）。

**第三，⚠️ 圖說在同一張圖裡用了兩個名字指同一顆細胞。** (A) 寫「MP1 and **V1** DANs」、圖面標籤寫「V1[DA]」，(B) 卻寫「phasic MP1 and **MV1**-released dopamine」。全篇其餘處未再出現 MV1。這是輕微的自身不一致，不影響結論，但引用圖 7 時要知道兩者指的是同一顆。

**第四，虛線的誠實值得記一筆。** 圖說明說「MVP2 在水平葉與垂直葉的其他投射連到哪裡，目前並不清楚」，並以虛線畫出。對照補充圖 S1，MVP2 的突觸前分區橫跨 α1、α2、α3、β1、β2 五個區室，而本篇只測了其中兩個下游（M4/6 與 V2αV2α′）。**所以這張模型圖涵蓋的是 MVP2 投射範圍的一部分，作者沒有掩飾這件事。**

---

## 表

### 表 1：每一格行為結果用了幾條驅動品系（本頁重製並補上末欄）

> 依圖 2G–2I、圖 5A–5D、圖 6B–6G 的圖說與圖面逐格清點。**「獨立品系數」一欄是本頁補上的參照，論文沒有並列。** 它之所以重要：`R83A12` 除 MVP2 外另標六顆食道下神經節細胞（圖 1A），`MB112C` 只標 MVP2；只有兩條品系都做過的格子，才排除了那六顆細胞的貢獻。

| 圖 | 作業與操作 | R83A12 | MB112C | 獨立品系數 | 結果 |
|---|---|:--:|:--:|:--:|---|
| 2G | 30 min 嫌惡記憶，阻斷 | ✓ p < 0.001 | ✓ p < 0.01 | **2** | 受損 |
| 2H | 3 hr 嫌惡記憶，阻斷 | ✓ p > 0.9 | ✓ p > 0.2 | **2** | 未偵測到效果 |
| 2I | 30 min 嫌惡記憶，活化 | ✓ p < 0.001 | ✓ p < 0.01 | **2** | 受損 |
| 5A/5B | 天真趨避（MCH／OCT），阻斷 | ✓ p < 0.01 | ✓ p < 0.01 | **2** | 趨避增強 |
| 5C/5D | 天真趨避（MCH／OCT），活化 | ✓ p = 0.01／p < 0.01 | ✓ p < 0.01 | **2** | 趨避減弱 |
| 6B | 30 min 食慾記憶，阻斷 | ✓ p < 0.01 | ✓ p < 0.01 | **2** | 受損 |
| **6C** | **3 hr 食慾記憶，阻斷** | ✓ p < 0.01 | **✗ 未做** | **1** | 受損（⚠️ 單一品系） |
| 6D | 24 hr 食慾記憶，阻斷 | ✓ p < 0.01 | ✓ p < 0.01 | **2** | 受損 |
| 6E | 3 hr 食慾記憶（餵食、23 °C 對照） | ✓ p > 0.2 | ✓ p > 0.3 | **2** | 全組皆低 |
| 6F | 3 hr 食慾記憶（餵食、活化） | ✓ p < 0.01 | ✓ p < 0.01 | **2** | 記憶回復 |
| 6G | 3 hr 食慾記憶（飢餓、活化） | ✓ p > 0.5 | ✓ p > 0.1 | **2** | 未偵測到提升 |
| **合計** | | **11 列** | **10 列** | — | **十一列中有十列用了兩條品系** |

**一句話的結論：** 本篇在驅動品系的交叉驗證上做得相當完整，**十一列裡只有一列（圖 6C）沒有做**。**數法要寫清楚**：主圖的面板是 13 個（2G–2I、5A–5D、6B–6G），本表把 5A/5B 與 5C/5D 各併成一列，所以是 11 列。而正文那句「at every time point」涵蓋的只有圖 6B–6D 三格食慾記憶——**其中一格（6C）正是只用一條品系的那一格**。

### 表 2：飢餓對這條通路三層的影響，加一個對照（四列；主圖與補充圖並列）

> 本頁把分散在圖 6A 與補充圖 S6 的量測並列成**四列**（三層加一個對照）。**論文沒有把它們放在一起**，而前三列合起來才是「飢餓 → MVP2 上升 → M4/6 下降 → 趨近行為」這條鏈的讀數。

| 層 | 量在哪裡 | 飢餓相對餵食 | 統計 | 出處 |
|---|---|---|---|---|
| MVP2（抑制者） | 樹突（γ1） | **上升**（四種氣味平均峰值約 +50–80%，※ 從圖判讀） | Mann-Whitney，n(starved) ＝ 20、n(fed) ＝ 21，四組皆 p < 0.05 | 圖 6A |
| M4β′（被抑制者） | 軸突 | **下降**（Σa–c 曲線下面積） | Mann-Whitney，P < 0.05，n ＝ 5–12（圖說寫「兩種氣味**與** LED ON／OFF 之間皆然」，未逐格列出，**※ 推論**為 2×2 四格） | 補充圖 S6A |
| M4/6（同一群） | **樹突** | 看不出差別 | 未報告數值 | 正文，`data not shown` |
| V2αV2α′（對照） | 近端軸突 | 無差別 | Mann-Whitney，全部 P > 0.7，n ＝ 5–13 | 補充圖 S6B |

**三點提醒。** 第一，**各列的量化方式不同**（圖 6A 是未正規化的原始峰值 ΔF/F、補充圖 S6 是曲線下面積），數值不能互相換算。第二，**補充圖 S6 的餵食組是「data from Figure 4」**，也就是重用先前光遺傳實驗的資料，不是與飢餓組同批收的（圖 S6 圖說明言）。第三，**M4/6 樹突那一列的陰性結果是 `data not shown`**，而它正是作者主張「抑制作用在軸突段而非樹突」的依據之一——這個主張因此有一半建立在無法檢驗的資料上。

---

## 相關

- [[numbers]] — 本篇貢獻的數字：嫌惡與食慾兩套制約的完整參數（12 次 120 V 電擊、飽和 5.8 M 蔗糖、禁食 19–23 小時）、鈣成像的正規化與峰值窗定義、光遺傳刺激參數，以及十一列行為實驗與各組成像實驗的 n 與 p 值
- 細胞：[[e-mbon-gamma1pedc]]（本篇的主角，本頁是它的一手功能來源）、[[e-ppl1-gamma1pedc]]（同格的 MP1）、[[e-mbon-beta2mp]]（M4β′，本篇實際量到的被抑制者）、[[e-mbon-gamma5beta2a]]（M6）、[[e-mbon-v2-cluster]]（V2αV2α′，本篇的陰性對照）、[[e-mbon]]、[[e-kenyon-cell]]、[[e-mushroom-body]]
- 工具與品系：[[e-mb112c]]（2026-12-04 因本篇開頁）、[[e-r21d02-gal4]]（2026-12-04 開頁；本篇與 Owald 2015 兩篇使用）、[[e-vt1211]]、[[e-shibire-ts]]、[[e-dtrpa1]]、[[e-cschrimson]]、[[e-gcamp]]、[[e-t-maze]]、[[e-split-gal4]]、[[e-canton-s]]
- 概念：[[c-feedforward-inhibition]]（本頁是這個詞在庫內的一手來源）、[[c-kc-mbon-plasticity]]、[[c-appetitive-memory]]、[[c-valence-coding]]、[[c-mb-compartment]]、[[c-performance-index]]、[[c-acquisition-vs-retrieval]]
- 主題：[[t-mbon-to-action]]（天真趨避的雙向操作，與 Owald 2015 方向相反）、[[t-dopamine-to-plasticity]]（符號反轉）、[[t-memory-updating]]（MVP2 痕跡的正負號出處，以及「痕跡還在、行為已不需要」）、[[t-mbon-dan-feedback]]、[[t-innate-learned-integration]]（蕈狀體輸出調節先天氣味反應）
- 來源：[[s-hige-2015-heterosynaptic-plasticity]]（KC→MVP2 壓低的電生理一手證據）、[[s-owald-2015-mbon-activity-behavior]]（M4/6 在學習後抬高的一手證據，本篇要解釋的正是它）、[[s-felsenberg-2018-memory-extinction]]（MVP2→M4β′／M6 的電顯突觸數）、[[s-felsenberg-2017-re-evaluation]]、[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-wang-2023-forgotten-memory-retrieval]]（用「建立氣味相對專一性」這個說法，但它的參考文獻列的是 Perisse 2013、年份誤印為 2016）、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-gkanias-2022-incentive-circuit]]、[[s-ullah-2025-contradictory-memory]]
- 待開頁面：`e-r83a12-gal4`（**2026-12-04 更正：本頁原寫「本篇與 Owald 2015 都用」，但以 `grep` 查核 [[s-owald-2015-mbon-activity-behavior]] 的原文 PDF，全篇沒有出現 `R83A12`**；該篇用的是 R21D02／VT1211／R66C08。所以目前只有本篇用它，未過門檻）、[[e-r21d02-gal4]]（2026-12-04 已開頁）、`e-r71d08-gal4`（Felsenberg 2017 與本篇兩篇已用、已過門檻，但內容與 [[e-mbon-v2-cluster]] 高度重疊，暫不另開）、`e-r12g04-lexa`、`e-r22b12-gal4`、`e-dnpf`、`e-denmark`、`e-syd-1`、`e-247-lexa`、`c-perisomatic-inhibition`、`c-motivational-state-gating`

## 出處

Perisse E, Owald D, Barnstedt O, Talbot CB, Huetteroth W, Waddell S (2016). Aversive Learning and Appetitive Motivation Toggle Feed-Forward Inhibition in the *Drosophila* Mushroom Body. *Neuron* 90(5), 1086–1099. https://doi.org/10.1016/j.neuron.2016.04.034

本篇為 CC BY 4.0 開放取用（PDF 第 1086 頁頁尾：「This is an open access article under the CC BY license (http://creativecommons.org/licenses/by/4.0/)」），圖片與全文可自由使用與散布，惟須標明出處。本頁的七張圖擷取自原文，逐張標明作者、期刊、卷期頁、年份、圖號與授權。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC4893166/ 免費閱讀。補充資料（圖 S1–S6、影片 S1–S3、Supplemental Experimental Procedures）可由同一頁面取得。
