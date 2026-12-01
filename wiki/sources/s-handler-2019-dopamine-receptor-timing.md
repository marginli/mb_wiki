---
title: "Distinct dopamine receptor pathways underlie the temporal sensitivity of associative learning"
citation: "Cell 178(1), 60–75.e19 (2019). doi: 10.1016/j.cell.2019.05.040 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC9012144/)"
created: 2026-10-25
updated: 2026-12-02
tags: [source, active, mb-learning]
confidence: medium
---
<!-- 本機 PDF：papers/2019-Distinct%20dopamine%20receptor%20pathways%20underlie%20the%20temporal%20sensitivity%20of%20associative%20learning.pdf -->

# Distinct dopamine receptor pathways underlie the temporal sensitivity of associative learning

**不同的多巴胺受體路徑造就聯結學習對時序的敏感度**

| 項目 | 內容 |
|---|---|
| **出處** | Cell 178(1), 60–75.e19 (2019). doi: 10.1016/j.cell.2019.05.040 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC9012144/) |
| 日期 | 刊期 2019-06-27；PMC 作者稿公開 2022-04-15。線上先行、投稿、修訂、接受日期：？待查（本 PDF 未載） |
| 通訊作者 | Vanessa Ruta，ruta@rockefeller.edu（亦為 Lead Contact） |
| 作者 | 共 8 人：Annie Handler、Thomas G.W. Graham、Raphael Cohn、Ianessa Morantte、Andrew F. Siliciano、Jianzhi Zeng、Yulong Li、Vanessa Ruta。本 PDF 未標示共同第一作者 |
| 機構 | 洛克斐勒大學神經生理與行為實驗室（紐約）；北京大學生命科學學院膜生物學國家重點實驗室、PKU-IDG/McGovern 腦科學研究所、北大—清華生命科學聯合中心（北京） |
| 資料庫 | 無公開資料庫。程式（MATLAB、Python、C）、CAD 檔與資料「向 Lead Contact 索取」 |
| 補充資料 | 圖 S1–S8、影片 1–3（本 PDF **不含**；正文引用到的補充內容本頁一律標 ？待查）。PDF 內含 STAR Methods 與 Key Resources Table |
| 編輯／審查 | 非具名審查制，PDF 未列 |

> 與本庫有關的作者：無。
>
> 付費期刊（版權屬出版社）。本 PDF 為 PMC 公開的 HHS 作者稿（Author Manuscript），PDF 內無 Creative Commons 授權聲明。全文請由資料表「出處」列的連結到 PMC 免費閱讀（HHS PMC 公開的作者稿）。**本庫不散布全文 PDF。** 本頁的圖擷取自原文，版權屬原出版社，以教學與評論目的引用，每張圖下方標明出處。

---

## 為什麼重要

古典制約（classical conditioning）的教科書版本是「氣味要先出現，獎賞或懲罰後到，動物才會學到氣味預告了什麼」。這裡的獎賞或懲罰統稱為「增強訊號」（reinforcement），在果蠅腦中由多巴胺（dopamine）神經元傳達。但果蠅的行為實驗早就發現反過來也會學：在懲罰**之後**才出現的氣味，果蠅反而會喜歡（論文引 Tanimoto et al. 2004、Aso & Rubin 2016〔本庫 [[s-aso-2016-dan-cell-type-rules]]〕、König et al. 2018）。同一對刺激，只差先後，學到的方向相反。這表示蕈狀體（mushroom body，果蠅腦中把「氣味」與「好壞」連起來的構造）裡有某種東西能分辨「氣味在前」還是「增強訊號在前」。本篇要回答的是：**這個分辨先後的機制落在迴路的哪一層、是哪個分子。**

先約定幾個全篇都會用到的詞。**順向配對**＝氣味先、增強訊號後（教科書版本）；**逆向配對**＝增強訊號先、氣味後。**製備**（preparation）＝「實驗做在什麼樣的材料上」：本篇有做在會自己走路的活果蠅身上的，也有把腦整個取出來泡在培養液裡做的（後者稱**離體**製備，相對地，在活果蠅身上做的稱**活體**製備）。不同製備量到的數字單位不同、不能互相換算，這是讀本篇最需要記住的一件事（見「科普文」開頭）。

接著交代三個角色；這一段的內容全部出自論文的引言。Kenyon 細胞（Kenyon cell, KC）是蕈狀體的主要神經元，一個氣味只活化其中稀疏的一小群（論文引 Turner et al. 2008、Campbell et al. 2013）。KC 的軸突（axon，神經元送出訊號用的長纖維）併成一束，形成蕈狀體的「葉」；葉被切成一格一格的區室（compartment），每一格由一群多巴胺神經元（dopaminergic neuron, DAN）的軸突，與一到兩個蕈狀體輸出神經元（mushroom body output neuron, MBON）的**樹突**（dendrite，神經元接收訊號的那一端，與送出訊號的軸突相對）共同占據（論文引 Aso et al. 2014a〔本庫 [[s-aso-2014-mb-architecture]]〕、Tanaka et al. 2008）。MBON 告訴身體「靠近」或「走開」。學習改變的，是 KC 與 MBON 之間的接點（突觸，synapse）的強弱，而且每一格可以各自調整。

本篇的答案落在 KC 的軸突上，由兩種多巴胺受體（receptor，細胞表面接收多巴胺的蛋白質）分工，**而且論文明確指出這兩種受體長在同一批 KC 上**（論文引 Croset et al. 2018，text.txt 第 472 行）。這是全篇的前提：分工不是「兩種 KC 各做一半」，而是同一顆 KC 裡兩條路徑在競爭。依論文引用的**體外**（in vitro）研究——體外指的是在培養的細胞裡做、連完整的腦都沒有，和上面說的「離體」（整顆果蠅腦）又不一樣——這兩種受體「偏好耦合」不同的 G 蛋白。先解釋這兩個詞：受體被多巴胺啟動之後，要先把訊號交給細胞膜內側的一種接力蛋白，那就是 **G 蛋白**；「偏好耦合」就是「主要接到哪一種 G 蛋白」的意思。**DopR1 偏好接 Gαs 這一種 G 蛋白，而 Gαs 會去啟動製造 cAMP 的酵素**（cAMP＝環腺苷酸，把細胞外訊號帶進細胞內部的小分子，這類分子統稱「第二傳訊者」）（論文引 Sugamori et al. 1995）；**DopR2 偏好接 Gαq 這一種**，而論文引 Feng et al. 1996、Han et al. 1996、Himmelreich et al. 2017 支持的是「DopR2 接 Gαq 會**提高胞質鈣**」（原文 `DopR2 coupling to Gαq to drive increased cytosolic calcium`，都是體外的結果）。**「Gαq 製造 IP3、IP3 打開內質網放鈣閘門」這一段，論文另引 Berridge 1993**（2026-11-26 更正：本頁先前把內質網那一步也掛在前三篇名下，而專業文「一、概述」寫的是「增加胞內鈣」，兩節不一致）。內質網是細胞內儲存鈣離子的小倉庫。

本篇量到的是：cAMP 在測過的六個時間差上**全部**出現，而且**在「多巴胺到達」與「KC 活動」這兩件事同時發生時最多**；內質網放鈣則只在「多巴胺先到、KC 後活動」時出現。再把兩種受體分別剔除（剔除＝用遺傳手段讓某個基因完全不作用），cAMP 隨 DopR1 **大幅下降**（論文用的字是 diminished「減少」，不是消失；實測還剩野生型的約四分之一）、內質網放鈣隨 DopR2 **消失**（論文用的字是 lost「失去」），而 **γ4 區室**（γ 葉上的第 4 格；住在這一格的輸出神經元就叫 γ4 MBON，本篇量的就是通往它的突觸）的突觸也各自只剩下一個方向可走：少了 DopR1 只能變強，少了 DopR2 只能變弱。

**但「兩條路都開的時候，增強勝過減弱」這句話要小心：它是論文模型的說法，不是直接量到的。** 論文的算法是：先把 cAMP 與內質網放鈣這兩條曲線**各自「標準化」——也就是各自拉伸到 0 到 1 之間，讓六個時間差裡最小的那個變成 0、最大的那個變成 1**；內質網放鈣量到的原始讀數是負值（螢光變暗代表放鈣），**先把它翻成正號**，再算「放鈣減 cAMP」（`※ 推論`：方法節原文只寫 `cAMP and ER calcium responses from Figure 5E were normalized by the minimal and maximal responses… We then subtracted the normalized cAMP signal from the normalized ER calcium signal`，**沒有翻正號這一步**；本頁是依圖 5F 反推的，與專業文 3.5 第 3 點一致。2026-11-26 更正：先前寫成論文的算法）。這樣一來，正值＝模型預測突觸增強、負值＝預測減弱。算出來的曲線形狀與實測的突觸變化曲線相似（圖 5F），示意圖畫在圖 5G 與圖 7E——圖 7E 畫出「逆向配對時 cAMP 與內質網放鈣兩條都開，結果是增強」（`※ 從圖判讀`：圖 7E 兩側都畫 cAMP 峰，只有逆向那側多一個內質網鈣的向下凹陷，右邊分別標 γ4 下降／上升與 Increased／Decreased Attraction；圖 5G 更直接寫 FP→cAMP→depression、BP→cAMP＋ER Ca²⁺→potentiation）——作者稱之為「簡單的線性加總」（simple linear summation，text.txt 第 575 行）；在多巴胺先到的時間差上，放鈣大而 cAMP 不是最大，相減得正值，所以模型預測淨增強。論文沒有在同一次實驗裡同時量 cAMP、內質網鈣與突觸強度，也沒有報告任何吻合度指標（本頁 3.5）。

在本篇之前，這個題目的狀態是（依論文引言與討論）：突觸「**變弱**」那一半已有多篇證據（論文引 Séjourné et al. 2011、Cohn et al. 2015〔本庫 [[s-cohn-2015-coordinated-neuromodulation]]〕、Hige et al. 2015〔本庫 [[s-hige-2015-heterosynaptic-plasticity]]〕、Owald et al. 2015）；「**變強**」其實也已經被看到過，但那是在「沒有氣味時較強或較長的多巴胺釋放」下看到的（論文引 Berry et al. 2018、Cohn et al. 2015，text.txt 第 307–309 行；2026-11-26 更正：先前寫第 378–380 行，那裡是圖 S3E 之後另一段的結尾），不是逆向配對造成的；**兩種受體在突觸層各自做什麼，作者自陳在本篇之前「仍不清楚」**（討論，text.txt 第 777–778 行）。

對這個知識庫（以下稱本庫），本篇同時回答兩個問題：「氣味與增強訊號的先後如何決定學到什麼」（時序規則），以及「多巴胺送到 KC 之後，是由哪些受體、哪些細胞內訊號解讀的」。要注意它的證據是**三類製備**拼起來的（自由行走的活果蠅、取出來的腦、頭固定在顯微鏡下的活果蠅），而且各自掃的時間差不是同一組：自由行走的行為掃了 −6、−2、0、+1、+6 秒五個；離體腦量單一突觸與第二傳訊者，掃的是 −6、−1.2、−0.6、0、+0.5、+6 秒六個（這兩組只有 −6、0、+6 秒重疊）；頭固定的兩套則各只用一組固定的時間差。所以「行為曲線與突觸曲線吻合」是兩張圖並排對照，不是同一組刺激條件下的對應（本頁 3.2）。各套的條件整理在「科普文」的十套實驗表。

本庫另外收錄的三篇與本篇正面相關，三條都尚未裁決：

- ⚠️ 矛盾｜cAMP 是否帶「先後」的資訊｜未裁決：[[s-tomchik-2009-camp-dynamics]]（*Neuron*）也量 KC 軸突裡的 cAMP，但量的是「協同」——配對時的上升量是否超過兩種刺激分開給的總和——它發現協同只在順向出現。本篇量的是 cAMP 的上升量，主張 cAMP 只偵測「同時」。兩者的量法與時間尺度都不同，見 [[syn-contradictions]] 1.2。
- ⚠️ 矛盾｜不與 KC 同時的多巴胺，要相隔多久才讓 γ4 突觸變強｜未裁決：[[s-cohn-2015-coordinated-neuromodulation]]（同一實驗室、同一顆 γ4 MBON、同類離體製備）在 DAN 與 KC 刺激相隔 **45 秒以上**時看到 γ4 突觸大幅增強；本篇在只相隔 **6 秒**時幾乎看不到任何可塑性。6 到 45 秒之間，兩篇都沒有測。見 [[syn-contradictions]] 1.3。
- ⚠️ 矛盾｜逆向配對是否讓 KC→MBON 突觸變強｜未裁決：[[s-hige-2015-heterosynaptic-plasticity]]（*Neuron*）研究的是同一類 KC→MBON 突觸如何被多巴胺減弱，但做的是 γ1pedc 這一格（γ 葉最靠近根部的 γ1，加上 KC 軸突成束處「柄」的遠端核心；見 [[e-mbon-gamma1pedc]]）、而且是活體製備（活果蠅，不是取出來的腦），它的逆向配對完全無效；本篇在 γ4 格看到逆向配對讓突觸變強。見 [[syn-contradictions]] 1.1。

---

## 論文摘要（原文與中譯）

> Animals rely on the relative timing of events in their environment to form and update predictive associations, but the molecular and circuit mechanisms for this temporal sensitivity remain incompletely understood. Here we show that olfactory associations in Drosophila can be written and reversed on a trial-by-trial basis depending on the temporal relationship between an odor cue and dopaminergic reinforcement. Through the synchronous recording of neural activity and behavior, we show that reversals in learned odor attraction correlate with bidirectional neural plasticity in the mushroom body, the associative olfactory center of the fly. Two dopamine receptors, DopR1 and DopR2, contribute to this temporal sensitivity by coupling to distinct second-messengers and directing either synaptic depression or potentiation. Our results reveal how dopamine receptor signaling pathways can detect the order of events to instruct opposing forms of synaptic and behavioral plasticity, allowing animals to flexibly update their associations in a dynamic environment.

（*Cell* 的摘要不分 Background／Results／Conclusion 小節，照原樣保留為一段。）

**中譯**（本節為忠實翻譯，非自撰內容）：

> 動物依賴環境中事件的相對時序來形成並更新預測性的聯結，但這種時間敏感度背後的分子與迴路機制仍未被完整理解。我們在此顯示，果蠅的嗅覺聯結可以依照氣味線索與多巴胺增強訊號之間的時間關係，逐次（trial-by-trial）寫入與反轉。透過同步記錄神經活動與行為，我們顯示習得的氣味吸引力的反轉，與蕈狀體（果蠅的聯結式嗅覺中樞）中的雙向神經可塑性相關。兩種多巴胺受體 DopR1 與 DopR2 藉由耦合到不同的第二傳訊者、分別指揮突觸的減弱或增強，促成這種時間敏感度。我們的結果揭示多巴胺受體訊號路徑如何偵測事件的次序，以指揮方向相反的突觸與行為可塑性，使動物能在動態環境中彈性地更新其聯結。

（譯文用語說明，非原文：「可塑性」＝突觸強度可以被經驗改變；「雙向」＝可以變強也可以變弱；「聯結式嗅覺中樞」＝負責把氣味和好壞連在一起的腦區；「耦合到第二傳訊者」＝受體被多巴胺啟動後，接著啟動細胞內某一種小分子訊號；「寫入」一個聯結＝形成一個新的「這個氣味代表好或壞」的記憶；「一次（trial）」＝給一次氣味與多巴胺的組合。）

---

## 科普文

想像你小時候去看牙醫。鑽牙的聲音很可怕，而每次鑽完、終於結束時，診間牆上的一盞綠燈會亮起。幾次之後，你一看到綠燈亮就鬆一口氣，甚至有點喜歡它——因為它代表「壞事結束了」。但如果綠燈總是在鑽牙**之前**亮，你看到它只會緊張，因為它預告「壞事要來了」。**同樣一盞燈、同樣的鑽牙聲，只差誰先誰後，意義完全相反。** 果蠅學氣味也是這樣，而本篇要找出牠腦中負責分辨先後的那個分子。

### 讀這一篇最關鍵的一個限制

這篇論文的結論是「行為的翻轉、單一突觸的翻轉、細胞內兩條訊號路徑的切換，三件事在時間上對得起來」。但**這三件事不是在同一隻果蠅、同一種條件下量出來的**，這是讀全篇時最容易誤會的一點：

- **製備不同，共三類。** 第一類：會自己走路的活果蠅（放在小室裡，下面的第一、二、四、十套）。第二類：**把腦整個取出來泡在培養液裡**（離體製備，第三、七、八、九套）——單一突觸與細胞內訊號全是在這裡量的。第三類：活果蠅、頭固定在顯微鏡下（第五、六套，以及電擊版的 γ2 MBON 實驗）；這一類又分兩種裝置，第五套只成像、不量行為，第六套腳下多了一顆氣浮球，可以一邊成像一邊量行為（本篇唯一同時量兩者的實驗）。
- **刺激方式不同。** 活果蠅用真氣味與紅光（光遺傳學，見下面的名詞表）；離體腦用玻璃針把兩種化學物質（乙醯膽鹼與 ATP，兩者都列在下面的名詞表）推進腦裡的兩個位置，分別假裝「聞到氣味」與「來了獎賞」。
- **時間差不同。** 行為只測了五個時間差（−6、−2、0、+1、+6 秒）；離體腦測了六個，而且是另外一組（−6、−1.2、−0.6、0、+0.5、+6 秒）。兩組只有 −6、0、+6 秒重疊。
- **讀數不同、單位不同，不能互相換算。** 行為讀的是一盒果蠅的重心往氣味源移動幾毫米（mm）；突觸與鈣讀的是螢光亮度的相對變化（ΔF/F）；cAMP 讀的是兩色螢光的比值變化（ΔR/R）。
- **就算同樣叫 ΔF/F，也不是同一把尺。** ΔF/F 只是「螢光比刺激前亮或暗了幾成」，用的是哪一顆感測器、量的是哪一種刺激引起的反應，數值範圍就差很多：第三、九套量的是**離體腦裡 γ4 MBON 對「人工 KC 刺激」的反應**，數值大約 0.4 到 3；第六套量的是**活果蠅 γ4 MBON 對「真氣味」的反應**，變化量大約 0.05 到 0.2；第八套量 cAMP（那一項的單位是 ΔR/R）之外，還量**內質網腔裡的鈣**，數值大約 0.1 以下。所以第三套的 +1.55 與第六套的 −0.15 雖然都叫 ΔF/F，卻不能放在一起比大小。

所以論文裡「兩條曲線形狀吻合」的圖，都是**把不同製備的結果並排對照**，不是同一次實驗裡的對應關係。本篇最站得住的對應，是「行為的方向在哪個時間差翻號」與「突觸的方向在哪個時間差翻號」落在同一個區間（本頁 3.2）。記住這一點，下面每一套實驗的強弱就容易判斷了。

### 白話名詞表

| 名詞 | 白話說明 |
|---|---|
| 蕈狀體（mushroom body） | 果蠅腦中把「聞到什麼」和「好事或壞事」連起來的構造 |
| Kenyon 細胞（KC） | 蕈狀體的主要神經元。一個氣味只活化其中一小群 |
| 軸突（axon） | 神經元送出訊號用的長纖維。KC 的軸突併成一束，就是蕈狀體的「葉」 |
| 萼部（calyx） | 所有 KC 的樹突（接收訊號的那一端）聚在一起的地方，嗅覺輸入從這裡進來 |
| 區室（compartment）／「格」 | 葉被切成一格一格，每格由一群多巴胺神經元與一到兩個輸出神經元共用。名字如 γ2、γ4、γ5 |
| 蕈狀體輸出神經元（MBON） | 接收 KC 訊號、告訴身體「靠近」或「走開」的神經元。住在第 4 格的那一個叫 γ4 MBON |
| 突觸（synapse） | 兩個神經元之間的接點。學習改變的就是 KC→MBON 突觸的強弱 |
| 多巴胺神經元（DAN） | 廣播「好事或壞事」的神經元 |
| PAM | 一群多巴胺神經元（protocerebral anterior medial），多報告獎賞 |
| PPL | 另一群多巴胺神經元（protocerebral posterior lateral），多報告懲罰 |
| 增強訊號（reinforcement） | 獎賞或懲罰的統稱。**注意：本頁說「增強訊號」「一次增強」時指的是這個；單講「突觸增強」或模型裡的「增強」，指的是突觸變強（potentiation），兩者不是同一件事** |
| 可塑性（plasticity） | 突觸的強弱可以被經驗改變這件事。「雙向可塑性」＝同一個突觸既能變強也能變弱 |
| 乙醯膽鹼（acetylcholine） | 嗅覺訊號送到 KC 時所用的化學物質。把它送到萼部，等於「假裝聞到氣味」 |
| ISI | 論文對「時間差」的簡稱（inter-stimulus interval，刺激間隔），定義見下一節 |
| 順向配對／逆向配對 | 順向＝氣味先、多巴胺後；逆向＝多巴胺先、氣味後 |
| 光遺傳學／CsChrimson、ChrimsonR | 讓特定神經元帶上一種照光就被活化的蛋白質，燈一亮就放出多巴胺，不必真的電擊或餵糖。本篇用兩種：行為小室用 **CsChrimson ＋ 627 nm 紅光**，第六套的氣浮球閉迴路用 **ChrimsonR ＋ 565 nm 黃綠光**（2026-11-26 補：本表先前只列 CsChrimson，科普文把兩者都講成紅光） |
| P2X2 ＋ ATP | 另一種人工開關。ATP 是細胞裡到處都有的小分子（細胞的「能量貨幣」），平常不會活化神經元；讓某群神經元帶上一種「碰到 ATP 才打開」的通道（P2X2，本來不是果蠅的基因），再把 ATP 送到那裡，就只有這群神經元被打開 |
| 驅動株（driver line） | 一種基因工具果蠅，作用是「只讓某一群指定的細胞表現某個外加基因」。本篇的 MB042B 只開 PAM、MB504B 只開 PPL。**對照組「只帶 CsChrimson、沒有驅動株」的意思是：外加基因在身上，但沒有任何東西叫它表現出來，所以紅光照下去不會有神經元被活化** |
| 離子導入（iontophoresis） | **用電流**把藥從玻璃針尖推進腦組織，不是靠重力滴下去 |
| GCaMP | 會隨神經元活動（細胞內鈣上升）變亮的螢光蛋白，用來看神經元有沒有在活動 |
| cAMP | 多巴胺作用在 KC 上之後，KC 細胞內產生的一種訊號小分子（第二傳訊者）。本篇用 EPAC 感測器量它 |
| 內質網（ER） | 細胞內儲存鈣離子的小倉庫。本篇用放在倉庫裡的 ER-GCaMP 量它，**變暗代表倉庫把鈣放出來** |
| DopR1 | KC 上的一種多巴胺受體，接 Gαs，推動製造 cAMP |
| DopR2 | KC 上的另一種多巴胺受體，接 Gαq，產生 IP3、讓內質網放鈣 |
| Gαs、Gαq | 受體被活化後，在細胞膜內側接手的兩種 G 蛋白。Gαs 這一條去製造 cAMP，Gαq 這一條去製造 IP3 |
| IP3 | Gαq 這條路產生的小分子，它是打開內質網上「放鈣閘門」的鑰匙 |
| 剔除（突變果蠅） | 用遺傳手段讓某個基因完全不作用，看少了它會怎樣。本篇做的是**全身**剔除，不是只在 KC |
| 野生型（WT） | 沒有被剔除、當作對照的果蠅 |
| ΔF/F、ΔR/R | 螢光讀數：螢光亮度（或兩色亮度的比值）相對於刺激前基線的變化比例，是沒有單位的相對值 |
| n、p | n＝樣本數（行為實驗一盒算一個）；p＝統計上「這個差異純屬巧合」的機率，越小越不像巧合，習慣上小於 0.05 才叫顯著 |
| 相關係數（Spearman rho） | 兩個量一起變動的程度，範圍 −1 到 +1。0 代表毫無關係，**負值代表一個變大時另一個變小**，絕對值越接近 1 越整齊。本篇算的是「每次配對後行為變了多少」與「同一次 γ4 反應變了多少」之間的相關 |
| 逆風位移 | 行為的讀數：一盒果蠅的重心在氣味期間往上風（氣味源）走了幾毫米。**正值＝往氣味源走＝被吸引** |

### 時間差的正負號怎麼算（全篇一致）

論文的時間差叫 ISI，定義是「**多巴胺神經元開始的時刻，減去氣味或 KC 刺激開始的時刻**」（方法明文如此，text.txt 第 1116–1124 行）。所以：

- **負值＝多巴胺先到**（逆向配對）。
- **正值＝氣味／KC 先到**（順向配對）。
- 它只看兩件事的**起點**，不看各自持續多久。這一點很重要：行為實驗的氣味持續 2 秒而紅光只有 1 秒，離體實驗的 KC 刺激只有 0.5 秒，第六套「閉迴路」實驗（頭固定、腳踩氣浮球，送氣管隨果蠅想轉的方向轉動，詳見下文）的氣味長達 10 秒——同一個時間差數字，在不同製備裡代表的「重疊或空檔」並不一樣（本頁表 1）。

### 本頁把全篇拆成十套實驗

**下面的「第一套」到「第十套」是本頁為了敘述方便加的編號，論文本身沒有這樣編。** 表格第二欄是論文自己的圖號，可以用它回去對原文。製備不同的兩套，結果不能直接比大小。

| 本頁編號 | 圖 | 製備 | 怎麼給刺激 | 讀數 | 時間差 | 對照組 |
|---|---|---|---|---|---|---|
| 第一套 | 圖 1 | 自由行走的活果蠅，每盒 4–7 隻雌蠅 | 真蘋果醋氣味 2 秒 ＋ 光 1 秒活化 PPL 或 PAM（行為小室用 CsChrimson ＋ 627 nm 紅光；第六套的閉迴路用 ChrimsonR ＋ **565 nm** 黃綠光，不是紅光——2026-11-26 更正，科普文先前把兩者都講成紅光） | 逆風位移（mm） | 順向 +1 秒、逆向 −2 秒，交替 50 次 | 只帶 CsChrimson、沒有驅動株的果蠅（補充圖 S1D–E，？待查） |
| 第二套 | 圖 2A–B | 同第一套 | 同第一套 | 逆風位移（mm） | −6、−2、0、+1、+6 秒，各 10 次隨機交錯 | 只帶 CsChrimson 的果蠅（主圖裡就有） |
| 第三套 | 圖 2C–E | **離體腦**（取出來泡培養液） | 乙醯膽鹼離子導入萼部（KC 的樹突區）0.5 秒；ATP 離子導入 DAN 樹突區活化帶 P2X2 的 PAM | γ4 MBON 的 GCaMP 峰值（ΔF/F） | −6、−1.2、−0.6、0、+0.5、+6 秒 | 配對前的自己（同一顆腦配對前量兩次取平均） |
| 第四套 | 圖 3A–D | 同第一套 | 兩種單分子氣味（成分單一的化學藥品，不像蘋果醋那樣是上百種成分的混合物）各 2 秒，中間夾 1 秒紅光活化 PAM | 兩種氣味各自的逆風位移（mm） | 對前一個氣味 +1 秒、對後一個氣味 −2 秒 | 同一盒果蠅對另一個氣味的反應；下一輪把兩氣味順序對調 |
| 第五套 | 圖 3E–F | **活果蠅、頭固定在顯微鏡下**（不量行為） | 真氣味 ＋ ATP 活化帶 P2X2 的 PAM | γ4 MBON 的氣味反應（ΔF/F） | 對前一個氣味 +1.5 秒、對後一個氣味 −1.7 秒 | 同一隻對另一個氣味的反應。**沒有統計檢定，n＝5** |
| 第六套 | 圖 4 | **閉迴路**：活果蠅頭固定在顯微鏡下、腳踩氣浮球，送氣管隨牠想轉的方向轉動 | 真蘋果醋氣味 10 秒 ＋ 紅光 1 秒活化 PAM | 同一隻身上**同時**量逆風位移（mm）與 γ4 MBON 反應（ΔF/F） | 順向 +9 秒（氣味還在）、逆向 −2 秒 | 前一次測試的自己；另有「乾淨空氣中的位移」作為對照 |
| 第七套 | 圖 5A–C | 離體腦 | 同第三套，只用順向與逆向兩種條件 | 三種感測器：DAN 的鈣、DAN 釋放多巴胺、KC 軸突收到的多巴胺 | 順向 +0.5 秒、逆向 −1.2 秒各一（圖 5A 面板上的標示） | 只活化 DAN、不給 KC 刺激 |
| 第八套 | 圖 5D–F | 離體腦 | 同第三套 | KC 軸突裡的 cAMP（ΔR/R）與內質網鈣（ΔF/F） | 與第三套同一組六個時間差 | 沒有另一組果蠅當**檢定**的對照，比的是「刺激前的自己」（另有一個「只直接活化 DAN」的 cAMP 條件在圖 S6G，`？待查`，本庫未取得；方法節原文 `in all conditions and when directly activating DANs alone (Figure S6G)`，只是沒有拿去做順向對逆向的檢定）：把配對後的讀數拿去跟 0（＝完全沒有變化）做檢定 |
| 第九套 | 圖 6 | 離體腦 | 同第三套 | cAMP、內質網鈣、γ4 突觸三者，在野生型與兩種突變果蠅上比 | 順向 +0.5 秒、逆向 −1.2 秒（方法明說這兩個是挑過的，為了引出最明顯的可塑性；text.txt 第 1217–1219 行） | 野生型果蠅，與突變果蠅交錯進行 |
| 第十套 | 圖 7 | 同第一套 | 同第一套（只用 PAM） | 逆風位移（mm） | 順向 +1 秒、逆向 −2 秒，交替 | 帶同一套 PAM 驅動株與 CsChrimson、但不帶受體突變的果蠅，圖上標為「野生型」。方法列出的基因型顯示兩者其餘的遺傳背景相同（都是 `w1118` 這個常用的實驗室品系） |

### 難題

氣味在前、多巴胺在後，突觸要變弱；多巴胺在前、氣味在後，突觸要變強。同一個突觸、同一種多巴胺，怎麼知道誰先誰後？

在往下看之前，先記住蕈狀體這一邊的方向規則，全篇都用得到：**γ4 MBON 推動「走開」**（論文引 Aso et al. 2014b）。所以 γ4 的突觸**變弱 → 果蠅更愛追氣味；變強 → 更不愛追**。報告獎賞的 PAM 管的是 γ4 這一格；報告懲罰的 PPL 那一邊，論文的說法是懲罰會讓推動「靠近」的輸出神經元（例如 γ2 MBON）**對該氣味的反應變弱**（也就是 KC 送進去的訊號變小），結果同樣是不想追——但**主圖**沒有量 PPL 驅動株（MB504B）支配的 MBON（論文只說這個驅動株涵蓋六格，沒有列出是哪六格），所以主圖那一段仍是論文的一般性說法。

> **2026-11-26 更正（驗收輪）。** 本頁先前寫「本篇**完全沒有**量 PPL 那些多巴胺神經元所進駐的那幾格裡的 MBON」，這是錯的，而且與本頁別處打架。方法節明寫 `KC-evoked responses in the **γ2, γ4, and γ5 MBON** were measured`，基因型表列出 `73F07-LexA (γ2 DANs)/LexAOP-P2X2; **25D01-Gal4 (γ2 MBON)**`，而 γ2 正是 PPL1 支配的區室。結果節也寫 `γ2 and γ5 DANs could also instruct reversible plasticity within their cognate compartments with similar temporal sensitivity (Figures S3C–D)`，另有一組用**真電擊**驅動、量 γ2 MBON 的頭固定活果蠅實驗（圖 S3E）。這些資料都在本庫未取得的補充圖（`？待查`）。本頁「代價」其五與專業文「五、2」本來就寫對了（「只看了 γ 葉的 γ2、γ4、γ5 三個區室」），是這一句沒跟著改。

本篇量單一突觸時，**主圖**量的是 γ4 這一格；量細胞內訊號（cAMP 與內質網鈣）時，量的範圍是 γ4 與相鄰的 γ5 這兩格合起來。

### 解法

**第一套實驗：一次配對就夠，而且可以反覆翻轉。** 四到七隻雌果蠅放進一個有穩定單向氣流的小盒子，給一口蘋果醋的氣味，量牠們的重心往上風走了多遠（果蠅喜歡蘋果醋，會逆風去找）。多巴胺神經元用光遺傳學直接打開。結果：氣味先、PPL（懲罰）後，只要一次，果蠅就明顯少追蘋果醋（「單次配對就夠」的原始證據是圖 1B–C 與補充圖 S1B；**圖 1F 畫的是交替流程中相對前一次的變化量**，約 −3.7 mm，※ 從圖判讀。2026-11-26 更正：先前把圖號與論點配錯）；緊接著來一次 PPL 在前、氣味在後，果蠅立刻又熱烈追起來（約 +3.5 mm）。這樣交替五十次，論文說每一次都翻得過來（原文用「鋸齒狀」形容，text.txt 第 228–229 行）。換成 PAM（獎賞），方向剛好倒過來（約 +4.2／−4.2 mm）。第十套的野生型用同一套交替流程，量到約 ±5 mm，與這裡同一量級。這裡有一個措辭要分清楚：**論文說「稍微」（modestly）增強，講的是「給未訓練的果蠅第一次順向配對」那一刻**（圖 1E 的前兩列）——未訓練的果蠅本來就很愛追蘋果醋，能再往上加的空間不多。**而圖 1G 的 +4.2 mm 是另一回事**，它是交替訓練當中、相對於「前一次逆向配對已經把牠壓低」的狀態算的變化量，所以數字和 PPL 的 −3.7 mm 同量級並不奇怪：這個數字裡大部分是「把上一次的壓抑翻回來」，不是在天生偏好上再加分（本頁 3.1）。

**第二套實驗：行為的時間窗。** 同一套盒子，改成隨機交錯五個時間差（論文說隨機交錯是為了避免結果受訓練順序影響，text.txt 第 280–282 行）。**先說明為什麼這一套的數字比第一套小一半**：兩套都是「相對於前一次測試」算變化量，但第一套是順向、逆向嚴格交替，所以每一次的變化量裡都包含「把上一次的效果整個翻回來」；第二套的前一次是五個時間差隨機抽到的任一個，不一定是相反方向，所以同樣是 +1 秒，第一套讀到約 +4.2 mm 而第二套只有約 +2.0 mm。※ 推論（論文沒有比較這兩個數字）。PAM 組在 −2 秒（多巴胺先）最厭惡（約 −2.8 mm），在 +1 秒（氣味先）最吸引（約 +2.0 mm）；PPL 組方向相反。本頁要指出兩件論文沒有討論的事：一是**PPL 與 PAM 的翻轉點不在同一處**（本頁用「線性內插」估計翻轉點：取正負號相反的那相鄰兩點，假設中間是一條直線，算出這條直線穿過零的位置。PPL 約在 +0.49 秒、PAM 約在 −0.44 秒，差約 0.9 秒；※ 推論，依據是圖 2A 相鄰兩點的讀值）；二是 **ISI ＝ +6 秒時 PPL 仍造成強烈厭惡（約 −3.4 mm），而 PAM 已經沒有作用**。論文只聲稱 PAM 的行為曲線與 γ4 突觸曲線相符，沒有處理 PPL 的不同。

**第三套實驗：把規則搬到單一突觸上。** 腦取出來泡在培養液裡，用玻璃針和電流把乙醯膽鹼推進萼部（calyx，KC 接收訊號的那一端）——真實氣味訊號送到 KC 時用的正是這種化學物質，所以推它就等於「假裝聞到氣味」。另一根針同樣用電流把 ATP 推到多巴胺神經元的樹突區，活化事先裝了 ATP 開關（P2X2 通道）的 PAM，假裝來了獎賞。γ4 MBON 裡裝了 GCaMP。做法是：先單獨刺激 KC 兩次，看 γ4 MBON 亮多少；配對一次；再單獨刺激 KC 兩次，看亮多少。亮得比之前多就是變強。結果（※ 從圖判讀）：多巴胺早 1.2 秒，變強（約 +1.55 ΔF/F，p≤0.001）；兩者同時，變弱（約 −1.1）；多巴胺晚 0.5 秒，變弱（約 −0.8）；相隔 6 秒，兩個方向都幾乎沒有變化。**方向在一秒之內翻號。**

這一套有一個弱點要說清楚：**「多巴胺先到就變強」實際上只有一個時間差顯著**。−0.6 秒只有約 +0.25、不顯著——這個時間差之所以特別，是因為離體實驗的多巴胺刺激本身長約 0.6 秒（五個 100 毫秒的脈衝，中間隔 20 毫秒），所以 −0.6 秒剛好是「多巴胺一結束，KC 才開始」；−6 秒也不顯著。所以增強的時間窗是靠 −1.2 秒這單一個取樣點撐起來的。

另外，「相隔 6 秒就幾乎沒有變化」這個結果，與本庫另一篇論文對不上——**⚠️ 矛盾｜不與 KC 同時的多巴胺要相隔多久才讓 γ4 突觸變強｜未裁決**：[[s-cohn-2015-coordinated-neuromodulation]]（同一個實驗室、同一顆 γ4 MBON、同一類離體製備）在 DAN 與 KC 刺激相隔 45 秒以上時，看到 γ4 突觸大幅增強；本篇在相隔 6 秒時什麼都沒看到。6 到 45 秒之間兩篇都沒有測，所以本庫不替它裁決（見 [[syn-contradictions]] 1.3）。

**第四套與第五套實驗：一次獎賞訊號可以同時寫入兩個相反的聯結。** 用兩種氣味、中間夾一次 PAM 活化，於是同一次訓練裡，前一個氣味是順向配對、後一個是逆向配對。行為上（第四套）兩個方向都出現，幅度與第一套的單一氣味交替訓練相當（第四套約 +3.9／−4.7 mm，第一套約 +4.2／−4.2 mm；※ 從圖判讀），**夾在中間的同一道光沒有讓兩邊互相稀釋**。下一輪把兩種氣味的順序對調，效果也跟著對調。第五套在頭固定的活果蠅身上看 γ4 MBON：**被順向配對的那個氣味，牠的 γ4 反應變小；被逆向配對的那個氣味，反應變大**（圖 3F 三欄由左到右：先前訓練的結果、氣味 1 順向／氣味 2 逆向之後、兩者對調之後）。這與第四套的行為方向一致（γ4 變弱＝更愛追）。兩點必須講明：第四套與第五套**是不同製備**（會走路的果蠅 vs 顯微鏡下頭固定的果蠅），刺激方式也不同（紅光 vs ATP），所以只能說方向一致，不能比幅度；而且第五套**沒有統計檢定、n＝5**，而且被畫出來的那些果蠅先前已經受過一輪相反順序的訓練，所以它的「基線」那一欄是上一輪的結果，不是起點（本頁 3.3）。另外，這兩套用的都是挑過的時間差，不能推論成「任意時序的兩個氣味都能同時寫入」。順帶把全篇**六組**時間差的來歷講清楚（2026-11-26 更正：先前寫五組，漏了電擊版）：第一、四、十套的 +1／−2 秒是行為小室的標準設定（氣味 2 秒、紅光 1 秒壓在氣味的最後一秒，就是 +1 秒；逆向則讓紅光比氣味早 2 秒），**第二套是五點掃描（−6、−2、0、+1、+6），+1／−2 只是其中兩點**；第三、八套掃描用的 −6 到 +6 秒六個點是離體的掃描範圍；第七、九套都取其中效果最明顯的 +0.5／−1.2 秒（圖 5A 的面板上就印著這兩個值）；電擊版另用 +0.5／−3 秒（專業文表 1）；第五套在體成像用 +1.5／−1.7 秒；第六套閉迴路因為氣味長 10 秒，順向變成 +9 秒。**為什麼順向與逆向的秒數不對稱（例如 +1 配 −2），看得出來是各自裝置的時長安排造成的，但論文沒有說明挑選的理由**——除了第九套那一句「挑過、為了引出最明顯的可塑性」之外，全篇我 grep 過 `we chose`、`was/were chosen`、`we selected`（三者皆零命中）與 `asymmetr`（**只命中一處**，講 GRAB_DA1m 沿 KC 軸突分布不對稱，與時序選擇無關），都沒有其他說明。

**（先解開一個看起來矛盾的地方。）** 第二套說順向 +6 秒時 PAM 已經沒有作用，可是下面第六套用的順向是 **+9 秒**，卻造成全篇最大的行為改變。這不是前後打架，而是**時間差只看起點**的後果：第二套的氣味只有 2 秒，+6 秒時氣味已經結束四秒；第六套的氣味長達 10 秒，+9 秒時**氣味還在、果蠅還在聞**。※ 推論：真正決定方向的可能不是「起點差幾秒」，而是「多巴胺來的時候 KC 是不是還在活動」；這一點論文沒有討論（本頁表 1）。

**第六套實驗：在同一隻果蠅身上同時看行為與突觸。** 這是本篇的方法貢獻：果蠅頭固定在顯微鏡下（雙光子顯微鏡，一種能隔著組織看到活體腦內部螢光的顯微鏡），腳踩氣浮球，軟體把球的轉動換算成「牠想轉向的角度」，馬達再把送氣管轉到對應位置，果蠅因此能在虛擬氣流中「轉身逆風」，同時讓人看到牠腦中的 γ4 MBON。結果順向配對後行為更追（約 +11 mm）、γ4 反應下降（約 −0.15 ΔF/F），逆向配對後相反；而乾淨空氣中的位移不變，排除了「配對只是讓果蠅整體變得愛走或不愛走」。但本頁要指出一個保留意見。論文說行為與突觸「逐次顯著相關」，依據是圖 4F 上印的相關係數 **rho＝−0.552**（「逐次」＝一次配對算一個點；rho 是相關係數，範圍 −1 到 +1，負值在這裡代表「γ4 反應降得越多、果蠅追得越多」，絕對值 0.552 算中等）。問題是：圖上順向配對的點全擠在左上角、逆向配對的點全擠在右下角，**這個相關主要是「兩群分得開」造成的**，而兩群分得開這件事在前面已經說過了（順向一個方向、逆向另一個方向）；要證明「這一次突觸變得越多、行為就變得越多」，應該分別在順向那一群、逆向那一群內部各算一次相關，論文沒有報告（本頁 3.4）。※ 推論。

**第七套實驗：排除最直覺的解釋。** 會不會只是兩種順序放出的多巴胺量不同？作者用三種感測器，分別從三個位置看：第一種裝在多巴胺神經元裡，看它**有沒有在活動**（GCaMP，細胞內鈣上升就變亮）；第二種也裝在多巴胺神經元上，看它**把多巴胺倒出去**這個動作（VMAT-pHluorin，裝多巴胺的囊泡與細胞膜融合時變亮）；第三種裝在 KC 的軸突上，看**KC 這一側實際碰到多少多巴胺**（GRAB_DA1m）。也就是一個看「有沒有在發訊號」、一個看送出那一端、一個看接收那一端。論文的結論是兩種順序「相當」（comparable）、甚至與「只活化 DAN」無法區分（text.txt 第 483–490 行）；支持這個結論的統計在未取得的補充圖 S6A–C（？待查）。所以論文主張差別不在「送來多少」，而在「怎麼被讀」。

**第八套實驗：讀法。** 在 KC 軸突裡分別裝上 cAMP 感測器，和放在內質網腔內的鈣感測器，照第三套那六個時間差量。結果（※ 從圖判讀）：**cAMP 在六個時間差上全部顯著出現，而且在「多巴胺到達」與「KC 活動」同時發生時最多**（0 秒那一格，ΔR/R 約 0.15；順向的 +0.5 秒那一格約 0.122）；**內質網放鈣則只在多巴胺先到時出現**（−1.2 秒約 −0.08 ΔF/F、−0.6 秒約 −0.06；負值代表倉庫把鈣放出來）。作者據此把方向分派給兩條路徑，理由是**兩條曲線的峰值位置分別對上突觸兩個方向的峰值位置**：cAMP 最多的時間差（0 秒）剛好就是第三套裡突觸減弱最強的時間差；內質網放鈣最多的時間差（−1.2 秒）剛好就是突觸增強最強的那一個（text.txt 第 532–534、563–565 行）。於是論文提出一個模型：cAMP 推動突觸變弱，內質網放鈣推動突觸變強。（**這一步只是「峰值位置對得上」，不是證明因果；真正支持這個方向的是下面第九套的受體剔除。**）把兩條曲線各自拉伸到 0 到 1 之間，再算「放鈣減 cAMP」，畫出來的形狀與第三套的突觸變化曲線相似（圖 5F）。

這一套還有一件論文沒有提的事：**在順向配對的 +0.5 秒那一格，內質網鈣其實顯著往「正」的方向動了一點（約 +0.01，圖上標 \*\*），意思是倉庫反而在收鈣。** 它可能代表順向配對時內質網把鈣收回去，也可能只是感測器的假象；論文只說順向配對「看不到外流」，沒有處理這個反方向的訊號（本頁 3.5，※ 推論）。

**第九套實驗：分別剔除兩種受體，看細胞內訊號與突觸。** 少了 DopR1，cAMP 掉到野生型的約四分之一（順向配對，約 0.04 對 0.15 ΔR/R，※ 從圖判讀），而內質網放鈣沒有顯著改變；少了 DopR2，內質網放鈣消失，cAMP 不變。這是全篇分子證據最乾淨的一張圖。（**一個容易混淆的地方：同樣是「野生型、順向配對（+0.5 秒）」，第八套的圖 5E 讀到約 0.122、第九套的圖 6B 讀到約 0.15。這是兩批獨立收的資料，不是同一組數字，論文沒有把兩者並排比較。**）突觸的結果則是（**注意這裡報的是「配對前的絕對值 → 配對後的絕對值」，和第三套報的「變化量」不是同一種寫法**）：少了 DopR1，原本該變弱的順向配對不但沒變弱，反而微微變強（配對前 1.35 → 配對後 1.65 ΔF/F，p<0.05）；少了 DopR2，原本該變強的逆向配對反而變弱（1.2 → 0.42，p≤0.01）。同一張圖的野生型是順向 1.22 → 0.42、逆向 1.22 → 2.8（皆 p≤0.001），可以拿來對照。也就是說，**每一種突變都讓這個突觸只剩一個方向可走。** 其中「順向配對後反而微微變強」論文沒有解釋：依模型，變強要靠內質網放鈣，而圖 6D 顯示這時並沒有放鈣（我在原文全篇 grep 過 `weak potentiation`，只出現一次，就是陳述結果那一句，沒有任何說明）。

**第十套實驗：突變果蠅的行為。** 兩種突變果蠅都失去了「一次配對就翻轉」的能力：每一次配對後的變化量都只剩野生型的一到兩成（DopR1 約 +0.6／−0.6 mm、DopR2 約 +1.0／−0.8 mm，野生型約 ±5 mm，※ 從圖判讀）。作者進一步主張兩種突變缺的方向不同；本頁要指出，**這個主張靠的是「絕對位移」而不是「每次的變化量」**——圖上少了 DopR1 的果蠅整場停在約 2–4 mm（一直不太追），少了 DopR2 的停在約 8–12 mm（一直很追）。這與第九套的突觸結果對得起來：少了 DopR1，γ4（推動走開）只能變強，所以一直不太追；少了 DopR2，γ4 只能變弱，所以一直很追。**「γ4 往哪邊改 → 追或不追」這一段是論文自己的模型**（畫在圖 7E：順向配對 → 只有 cAMP → γ4 下降 → 更被吸引；逆向配對 → cAMP 加上內質網放鈣 → γ4 上升 → 較不被吸引）。**但「因為只能單向改變，所以突觸很快飽和，於是每一次的變化量都趨近零」這一句是本頁補的（※ 推論，依據是第九套的單向結果加上第十套交替五十次仍平坦的圖形），論文沒有這樣說。** 另外，論文用來支持「兩種突變缺的方向不同」的「突變與野生型的絕對位移比較」在未取得的補充圖 S8C–D（？待查）。

### 代價

**其一，最乾淨的時間曲線來自取出來的腦**（第三、八、九套）。刺激是用電流推進去的藥，長度與真氣味不同（KC 刺激 0.5 秒），增強訊號不是真的糖或電擊。論文有一組用真電擊的版本，但做在 γ2 格、而且是**頭固定的活果蠅**（不是離體），資料在未取得的補充圖 S3E（？待查）。

**其二，「只差幾百毫秒就能翻轉」這句話在行為上沒有被直接量到。** 論文正文寫「把氣味與 PPL 或 PAM 活化的相對時序只移動幾百毫秒，就足以讓制約從迴避轉成吸引」，引的是行為圖（第二套）；但第二套只測了五個時間差，相鄰兩點最近也差一整秒。次秒級的翻轉只有離體曲線（第三套）支持。論文的討論改寫成「<1 秒」，與離體資料相符，但正文引用的是行為圖（本頁 3.2）。

**其三，突變是全身性的**，不是只拿掉 KC 上的受體，所以行為缺陷不一定全部來自蕈狀體——作者在討論中自己承認這一點（text.txt 第 781–791 行）。

**其四，「放鈣減 cAMP」只是定性的形狀對照，不算模型被證實。** 它只比了六個時間差；cAMP 與鈣的量測單位不同、不能直接相減，所以作者把兩條曲線各自拉伸到 0 到 1 之間再相減；而要拿相減的結果去和突觸變化比，又得再選一次縱軸比例。比例是研究者選的，選得好就容易看起來像。而且標準化這一步會把「±6 秒時 cAMP 其實仍顯著存在」這個事實壓成 0：**標準化的作法是讓六個時間差裡最小的那個值變成 0，而 cAMP 最小的那一格剛好就是 −6 秒（約 0.067，但它仍顯著大於零），所以它在模型裡被當成「沒有 cAMP」**——等於模型裡藏了一個「cAMP 要超過某個門檻才造成減弱」的假設，論文沒有寫出來（本頁 3.5，※ 推論）。

**其五，分子機制只做在 γ 葉的 γ4、γ5 這兩格上。** 受體剔除與第二傳訊者的實驗全在這裡（第八、九套量的範圍是 γ4 加 γ5，第三套量的單一突觸是 γ4）。論文另外聲稱「突觸的雙向改變」不只發生在 γ4，γ2 與 γ5 這兩格也有類似的時間相依性，但那些資料在未取得的補充圖 S3C–D（？待查）。至於**受體的分工**在其他格是不是一樣，本篇完全沒有測。

### 最容易被誤讀的一點

**cAMP 確實參與決定突觸往哪邊改（它推動變弱），但它分不出誰先誰後。** cAMP 在六個時間差上全部出現，它只對「兩件事是否幾乎同時」敏感；在本篇的模型裡，真正讀出「誰先誰後」的是只在多巴胺先到時才啟動的放鈣路徑。若把本篇讀成「cAMP 本身偵測先後」，就正好讀反了。

不過論文這一句也有一點比資料強：本篇自己的兩批資料裡，順向配對的 cAMP 都比逆向高約 28–36%（圖 5E 約 0.122 vs 0.095，圖 6B 野生型約 0.15 vs 0.11，※ 從圖判讀），而論文沒有對這個差距做檢定，只用「相當」（comparable）描述（本頁 3.5）。這不推翻結論——逆向配對時 cAMP 確實存在、量也不小——但「cAMP 完全不帶次序資訊」說得比資料強一點。

---

## 專業文

> **讀本節之前：標記、縮寫與正負號。**
>
> - **標記**：`※ 推論`＝論文沒有明說、由本頁推得；`※ 從圖判讀`＝本頁從圖上目測讀出的數值，誤差約為最小刻度的一半；`？待查`＝內容只在本 PDF 沒有收錄的補充圖（S1–S8）裡，本頁沒看到、不猜；`⚠️`＝論文自身前後不一致。「text.txt 第 N 行」指本庫抽取的論文純文字檔（`.cache/` 目錄下，由 PDF 轉出），方便回查原句。STAR Methods 是 *Cell* 期刊的方法章節格式，Key Resources Table 是其中列出全部品系、試劑的表。
> - **縮寫**：KC＝Kenyon 細胞；DAN＝多巴胺神經元；MBON＝蕈狀體輸出神經元；PAM、PPL＝兩群多巴胺神經元（PAM 多報告獎賞，PPL 多報告懲罰）；區室（compartment）＝蕈狀體葉上的一格，由特定 DAN 的軸突與特定 MBON 的樹突共同占據；γ1–γ5＝γ 葉上的五個區室，γ4 MBON 即樹突在 γ4 區室的輸出神經元；ACV＝蘋果醋（apple cider vinegar）；FP／BP＝順向／逆向配對（forward／backward pairing）；ISI＝刺激間隔。MB042B、MB504B、R58E02、VT026001、OK107 等是果蠅的基因驅動品系代號（split-GAL4、LexA、GAL4 系統），作用是「只讓某一群細胞表現某個外加基因」。
> - **「增強」兩義**：本頁的「增強訊號／增強刺激」指制約中的獎賞或懲罰（reinforcement）；單獨說「突觸增強」或「增強」指突觸變強（potentiation）。
> - **正負號（全篇最容易卡住的地方）**：論文引 Aso et al. 2014b 說明，γ4、γ5 MBON 推動「走開」，γ2 MBON 推動「靠近」（text.txt 第 372–377 行）。其中 γ5 的部分，[[s-aso-2014-mbon-valence]] 圖 2C 只有同時標記三型（MBON-γ5β′2a、-β′2mp、-β′2mp_bilateral）的 MB011B 顯著，只標其中子集的 MB210B、MB002B 不顯著，所以「γ5 MBON 單獨推動走開」在 Aso 2014b 沒有直接證據；γ4（MB298B，只標 MBON-γ4>γ1γ2）則有單型證據（2026-11-13 依 Aso 2014b 更正）。因此 **γ4 突觸變弱 → 果蠅更愛追氣味；γ4 突觸變強 → 更不愛追**。PAM 順向配對減弱 γ4 → 吸引；PAM 逆向配對增強 γ4 → 厭惡。PPL 順向配對則減弱推動「靠近」的 MBON → 厭惡（這一句是論文的一般性說法，本篇沒有量 PPL 驅動株支配的 MBON）。行為的「逆風位移」**正值＝往氣味源（上風）走＝吸引**。

### 一、概述

**主要問題。** 果蠅能依氣味與增強訊號的先後學到相反的價性（valence，「好」或「壞」）。這種對時間次序的敏感，是在迴路的哪一層、由哪些分子實現的？作者提出兩個候選：(i) 不同區室分別記錄「順向」與「逆向」記憶（類似 Felsenberg et al. 2018（本庫 [[s-felsenberg-2018-memory-extinction]]）對記憶消退提出的平行對立記憶）；(ii) 同一個區室裡的同一組 KC→MBON 突觸可以雙向改變。本篇支持 (ii)，並把次序偵測歸到 KC 軸突中兩種多巴胺受體的下游訊號。

**重要性。** 蕈狀體的葉（lobe）被切成一格一格的區室（compartment）：每一格由一小群多巴胺神經元的軸突和一到兩個 MBON 的樹突共同定義（論文引 Aso et al. 2014a〔本庫 [[s-aso-2014-mb-architecture]]〕、Tanaka et al. 2008），每一格可以獨立調整 KC→MBON 突觸。本篇把行為、突觸可塑性、第二傳訊者三條時間曲線放在**同一個區室**上對照，並在同一隻果蠅身上同步記錄神經與行為。**兩點更正**（2026-11-26）：(1) 原寫「本篇第一次」——論文自己沒有這樣宣稱，全文搜 `for the first time`、`we first show`、`first demonstrat` 皆無命中，這個首創宣稱是本庫加上去的，已刪除；(2) 原寫「同一套 ISI（inter-stimulus interval，刺激間隔）」，與本節表 2 自己的註牴觸——行為掃的是 −6、−2、0、+1、+6 秒五個（正文「a set of five different inter-stimulus intervals」），離體掃的是 −6、−1.2、−0.6、0、+0.5、+6 秒六個，只有 −6、0、+6 三點重疊。真正共用同一套 ISI 的是「離體突觸」與「離體第二傳訊者」兩條曲線。

**發表當時的領域現狀（2019）。**
- 行為層：時序相依的價性反轉已在果蠅（Tanimoto et al. 2004；Aso & Rubin 2016；König et al. 2018）與多物種（Gerber et al. 2014）被描述，但機制不明。
- 突觸層：順向配對造成 KC→MBON 突觸減弱已有多篇（Séjourné et al. 2011；Cohn et al. 2015；Hige et al. 2015；Owald et al. 2015）；**沒有氣味時的強烈多巴胺釋放**造成增強，見於 Cohn et al. 2015、Berry et al. 2018。（2026-10-25 加註：「強烈」是本篇對 Cohn 2015 的描述；[[s-cohn-2015-coordinated-neuromodulation]] 主文沒有給 DAN 刺激的強度或時長，它的「不配對」是指 DAN 與 KC 刺激相隔 > 45 s。也就是說，Cohn 2015 在兩者相隔 45 秒以上時看到突觸變強，本篇卻在只相隔 ±6 s 時就幾乎看不到可塑性：間隔更長的反而有變化。兩者因此並列為 ⚠️ 矛盾，見 [[syn-contradictions]] 1.3。）
- 分子層：DopR1 被認為是寫入記憶所必需（Kim et al. 2007；Qin et al. 2012），DopR2（論文引用的 Han et al. 1996、Himmelreich et al. 2017 與所用抗體稱之為 DAMB）被認為參與遺忘（Berry et al. 2012；Himmelreich et al. 2017）；體外實驗顯示 DopR1 偏好接 Gαs（刺激 cAMP 生成，Sugamori et al. 1995），DopR2 偏好接 Gαq（增加胞內鈣，Feng et al. 1996；Han et al. 1996；Himmelreich et al. 2017）。鈣敏感的腺苷酸環化酶（adenylate cyclase，製造 cAMP 的酵素）被視為分子層的「同時性偵測器」（Livingstone et al. 1984；Tomchik & Davis 2009；Gervasi et al. 2010〔本庫 [[s-gervasi-2010-pka-dynamics]]〕）。兩種受體在突觸層各扮演什麼角色，在本篇之前不清楚。
- 同類的時序規則在突觸生理學裡叫「放電時序相依可塑性」（spike-timing dependent plasticity, STDP，前後兩個神經元誰先放電決定突觸變強或變弱），但它的時間窗是毫秒級，比聯結學習所需的秒級短得多（論文 Discussion，text.txt 第 733–744 行）。

**體裁：** 原著論文（行為 ＋ 離體與在體雙光子鈣影像 ＋ 遺傳突變）。

### 二、方法

```mermaid
flowchart TD
    A["自由行走行為（層流小室：氣流平穩單向的小盒）<br/>每室 4–7 隻雌蠅，室內 20×50×3 mm<br/>抽氣 0.75–1.25 L/min，30 fps 攝影"] --> A1["光遺傳給增強訊號（reinforcement）：CsChrimson<br/>627 nm，約 18–40 μW/mm²，照 1 s<br/>PAM＝MB042B；PPL＝MB504B"]
    A1 --> A2["順向 FP：ACV 2 s，最後 1 s 打光（ISI +1 s）<br/>逆向 BP：打光 1 s，2 s 後才給 ACV（ISI −2 s）<br/>FP、BP 各 25 次交替，共 50 次"]
    A1 --> A3["ISI 掃描：−6、−2、0、+1、+6 s<br/>各 10 次，隨機交錯"]
    B["離體腦（explant）<br/>1–4 日齡雌雄皆有"] --> B1["KC：10 mM 乙醯膽鹼以離子導入（iontophoresis，用電流把藥從玻璃針推出）<br/>送到 calyx（KC 樹突區；嗅覺輸入本來就以乙醯膽鹼傳給 KC），脈衝 500 ms<br/>DAN：表現 ATP 門控通道 P2X2，滴 2 mM ATP 活化<br/>5×100 ms（間隔 20 ms）"]
    B1 --> B2["γ4 MBON GCaMP6s：配對前後各 2 次 KC 刺激取平均<br/>ISI −6、−1.2、−0.6、0、+0.5、+6 s"]
    B1 --> B3["KC 軸突（OK107 驅動）感測器：<br/>EPAC（cAMP，FRET，雙光子激發 850 nm）<br/>ER-GCaMP6-210（內質網鈣）<br/>GRAB_DA1m（多巴胺）；DAN 端 GCaMP6s、VMAT-pHluorin"]
    B3 --> B4["Gαq 抑制劑 YM-254890 10 μM（檢驗 DopR2 下游）<br/>DopR1 null（CRISPR 新做）／DopR2 突變"]
    C["在體頭固定（tethered）"] --> C1["雙氣味配對：一次 DAN 夾在兩氣味中間<br/>對前一氣味是順向、對後一氣味是逆向<br/>→ γ4 MBON 成像（n=5）"]
    C --> C2["閉迴路：氣流管隨果蠅在球上的轉向旋轉<br/>ACV 10 s；ChrimsonR 565 nm 約 150 μW/mm²<br/>行為與 γ4 MBON 同步記錄（n=8 隻，27 次訓練）"]
    A2 --> D["行為突變體：DopR1−/−、DopR2−/−（PAM>CsChrimson）"]
```

**幾個決定解讀的設計，先記下：**

- **兩個受體、兩條路徑**：DopR1（基因名 Dop1R）偏好接 Gαs 蛋白，刺激 cAMP 生成；DopR2 偏好接 Gαq 蛋白，提高胞質鈣；IP3 與內質網放鈣那一步論文另引 Berridge 1993（text.txt 第 476–478、548–550 行）。所以本篇量 cAMP 是在看 DopR1 那條路、量內質網鈣是在看 DopR2 那條路；Gαq 抑制劑 YM-254890 用來確認內質網鈣確實走 Gαq。DopR2 突變株記作 DopR2attP（attP 是基因工程留下的插入位點標記，這裡等同剔除），來自 Keleman et al. 2012。
- **CsChrimson 與 ChrimsonR** 都是紅光活化的光敏通道，前者用在行為小室（627 nm LED），後者用在顯微鏡下的閉迴路（565 nm，經物鏡照射）。

- **ISI 的定義是「DAN 開始時間減去 KC／氣味開始時間」**（text.txt 第 1116–1124 行）。負值＝多巴胺在前（逆向），正值＝多巴胺在後（順向）。**它只看起點，不看持續時間**，而三種製備的持續時間差很多：行為的氣味 2 s、DAN 1 s；離體的 KC 刺激 0.5 s、DAN 約 0.6 s；閉迴路的氣味 10 s、DAN 1 s。同一個 ISI 數字在不同製備裡代表的「重疊或間隔」不同，見下表。
- **行為的讀出是「群體重心的逆風位移」**：一盒果蠅的重心在 2 s 氣味期間往上風（氣味源）方向移動多少 mm，正值＝往氣味源走（text.txt 第 1574–1577 行）。盒子是長條形，氣流可以從上端或下端吹入；每次測試讓氣味分別從兩端各來一次、取平均，以抵銷兩端氣流的差異。**「變化量」是相對於前一次測試算的**——**交替設計的順序是：基線測試 → FP → 測試（post-FP）→ BP → 測試（post-BP）→ FP → ……，所以 post-BP 的變化是「post-BP 減 post-FP」，下一次 post-FP 的變化是「post-FP 減前一次 post-BP」。**
- **三種感測器先簡述**（詳見 3.5 節的表）：VMAT-pHluorin 量 DAN 釋放多巴胺；GRAB_DA1m 量 KC 收到的多巴胺；ER-GCaMP6-210 放在內質網裡，**變暗代表內質網放出鈣**。
- **離體實驗的突觸強度讀法**：KC 刺激後 2 s 內 γ4 MBON 的鈣反應峰值（ΔF/F，螢光相對於基線的變化比例），配對前兩次、配對後兩次各取平均，相減得到變化量。
- **統計**：Prism 與 MATLAB；先以 Shapiro-Wilk 檢定常態性，常態用 t 檢定、不常態用 Wilcoxon 或 Mann-Whitney；多重比較一律 Bonferroni 校正；全部雙尾。**實驗者未對基因型盲化；未事先計算樣本數**（text.txt 第 1929–1937 行）。
- **DopR1 突變是本篇新做的**：既有突變不是用大段染色體倒位做的、帶有會干擾雙光子成像的轉位子，就是只減弱不剔除（hypomorph）。作者用兩條 gRNA 把 Dop1R 基因從 5′ UTR 到 3′ UTR 切掉，以免疫染色與 qRT-PCR 確認蛋白與 mRNA 消失（驗證圖在 S7A–B，？待查）。

**表 1：各製備的刺激時序（由 STAR Methods 逐項整理；最後兩欄是本頁補上的）**

| 製備 | 氣味／KC 長度 | DAN 長度 | FP 的 ISI | BP 的 ISI | FP 時 DAN 是否與氣味／KC 重疊 | BP 時 DAN 結束到氣味／KC 開始的空檔 |
|---|---|---|---|---|---|---|
| 行為小室（圖 1、7） | 2 s | 1 s | +1 s | −2 s | 是（氣味最後 1 s） | 1 s |
| 離體腦（圖 2D–E、5、6） | 0.5 s | 約 0.6 s | +0.5 s | −1.2 s | 否（KC 結束時 DAN 才開始） | 約 0.6 s |
| 在體雙氣味（圖 3F） | 各 2 s | 4×100 ms | 氣味 1：+1.5 s | 氣味 2：−1.7 s | 是 | 約 1.24 s |
| 閉迴路（圖 4） | 10 s | 1 s | **+9 s** | −2 s | 是（氣味最後 1 s） | 1 s |
| 電擊（圖 S3E；增強刺激是真電擊，不直接活化 DAN） | ACV 長度？待查 | 電擊 2×1 s | +0.5 s | −3 s | ？待查 | ？待查 |

> 依 STAR Methods（text.txt 第 1441–1452、1166–1199、1705–1708、1846–1856、1750–1755 行）整理。離體 DAN 長度＝5 個 100 ms 脈衝＋4 個 20 ms 間隔＝580 ms，圖 2D 標為「0.6 s」。雙氣味在體實驗：氣味 1 開始後 1.5 s 給 DAN，氣味 2 在 DAN 開始後 1.7 s 出現，兩氣味間隔 1.2 s。驗算：氣味 2 的開始時間＝1.5＋1.7＝3.2 s，也等於氣味 1 的長度 2 s 加上間隔 1.2 s ✓。逆向空檔＝1.7 s 減去 DAN 自身長度（4×100 ms＋3×20 ms＝0.46 s）≈ 1.24 s。
>
> **本頁補的一點：** 閉迴路的 FP 是 ISI +9 s，比離體實驗中「幾乎沒有可塑性」的 +6 s 還長，但它照樣造成強烈的突觸減弱（圖 4E）。這不矛盾——因為閉迴路的氣味持續 10 s，DAN 來時氣味仍在。**這提示真正決定方向的可能不是「起點差」，而是 DAN 來時 KC 的活動（或它留下的、會持續數秒的細胞內訊號）是否還在**：離體 +0.5 s 時 KC 刺激剛結束、殘留訊號應還在，仍造成減弱；+6 s 時已過了 5.5 s，不再有作用；閉迴路 +9 s 時氣味本身還在。這個「殘留」的時間長度本篇沒有量；論文以起點差作為唯一的橫軸，把不同持續時間的製備畫在同一條軸上（圖 2E），這個前提論文沒有討論。※ 推論。

### 三、結果

#### 3.1 一次配對就能寫入、反轉，連續 50 次

![Figure 1：順向與逆向制約造成相反的嗅覺聯結](../../assets/handler2019-fig1.jpg)

<small>圖片出處：Handler A, Graham TGW, Cohn R, Morantte I, Siliciano AF, Zeng J, Li Y, Ruta V. *Cell* 178(1):60–75.e19 (2019)，Figure 1。© 2019 Elsevier Inc. 教學引用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9012144/)。</small>

> **原圖說（Figure 1）：** Forward and Backward Conditioning Drives the Formation of Opposing Olfactory Associations. (A) Anatomy of PPL (teal) and PAM (magenta) dopamine neuron (DAN) drivers that selectively innervate the mushroom body. (B) Top: Behavioral protocol to compare tracking of apple cider vinegar (ACV) odor after forward pairing (FP) and backward pairing (BP) with optogenetic activation of PPL>CsChrimson flies. Bottom: Trajectories of individual flies from a representative experiment, aligned to common origin and wind direction. Flies that did not move in response to the odor were positioned at origin. The odor-evoked upwind displacement of all flies in odor is measured as a change in their center of mass (teal bar). (C) Upwind velocity of PPL>CsChrimson flies in baseline, post-FP, and post-BP trials (odor indicated by gray box) measured as a change in the center of mass in the upwind direction of flies over the course of a trial. Gray lines: individual experiments; teal line: representative example from (B); black line: mean upwind velocity (n=8 experiments). (D) Left: Raster plot of mean upwind velocity of PPL>CsChrimson flies across trials. The first row corresponds to the baseline response of naïve flies. Subsequent rows show behavioral response to odor after alternating FP and BP trials. Right: Mean odor-evoked upwind displacement for the corresponding row in the raster plot. (E) Same as (D) using PAM>CsChrimson flies. (F-G) Change in upwind displacement in odor after FP and BP for PPL conditioned (F) and PAM conditioned (G) animals measured relative to the preceding odor trial. n=8 experiments. One-sample t-test against zero with Bonferroni correction: \*\*\*p≤0.001. For (D-G) data presented as mean±SEM.

**圖說中譯：** 順向與逆向制約造成相反的嗅覺聯結。(A) 選擇性支配蕈狀體的 PPL（藍綠）與 PAM（洋紅）多巴胺神經元驅動株的解剖。(B) 上：比較 PPL>CsChrimson 果蠅在順向配對（FP）與逆向配對（BP）光遺傳活化後追蹤蘋果醋（ACV）氣味的行為流程。下：一次代表性實驗中各果蠅的軌跡，對齊到共同起點與風向；對氣味沒有移動的果蠅放在原點。所有果蠅在氣味中的逆風位移以其重心的變化量測（藍綠色條）。(C) PPL>CsChrimson 果蠅在基線、FP 後、BP 後測試中的逆風速度（灰框為氣味期間），以果蠅重心在逆風方向上的變化量測。灰線：各次實驗；藍綠線：(B) 的代表例；黑線：平均逆風速度（n＝8 次實驗）。(D) 左：PPL>CsChrimson 果蠅各次測試平均逆風速度的點陣圖，第一列是未訓練果蠅的基線，之後各列為 FP、BP 交替後的反應。右：對應列的平均氣味誘發逆風位移。(E) 同 (D)，但為 PAM>CsChrimson 果蠅。(F–G) PPL (F) 與 PAM (G) 制約後，氣味中逆風位移相對於前一次測試的變化。n＝8 次實驗；對零的單樣本 t 檢定並做 Bonferroni 校正：\*\*\*p≤0.001。(D)–(G) 為平均 ± 標準誤。

**解讀：**

- **F、G 的變化量約 ±4 mm，而且 PPL 與 PAM 幾乎鏡像**（※ 從圖判讀）：PPL 的 FP 後約 −3.7 mm、BP 後約 +3.5 mm；PAM 的 FP 後約 +4.2 mm、BP 後約 −4.2 mm。每組 n＝8 盒、每盒 6 隻（共 48 隻，見 STAR Methods 表）。**單位是「盒」不是「隻」**——統計檢定的 n 是 8。
- **正文說 PAM 順向配對只「稍微」（modestly）增強追蹤，圖 G 卻是 +4.2 mm，與 BP 的幅度相當。** 兩者不矛盾：「稍微」指的是未經訓練的果蠅第一次 FP（圖 E 第一、二列），而 G 的 +4.2 mm 是相對於「前一次 BP 後已被壓低」的狀態算的。**G 裡 FP 的效果，大部分是把前一次 BP 造成的壓抑翻回來，不是在天生偏好上再加分。** 讀 F、G 的鏡像時要記得：在交替設計裡，「寫入」與「反轉」被混在同一個數字裡。
- **D 圖右欄值得看的是整體趨勢**（※ 從圖判讀）：PPL 組的位移在前十次左右在 5–12 mm 間擺盪，後段大致落在 2–5 mm，整體往下漂；PAM 組（E）則維持在 5–15 mm。也就是說，**PPL 的「懲罰」雖然每次都被 BP 翻回，但淨效果累積成較低的整體追蹤**。論文沒有討論這個漂移；可能是累積的厭惡記憶，也可能是 50 次紅光與氣味造成的疲勞（光照單獨的對照在 S1D–E，？待查）。※ 推論。
- **A 圖只給了兩個驅動株的解剖圖，正文說 PPL 驅動株支配六個區室，卻沒有列出是哪六個，PAM 驅動株涵蓋哪些區室也沒列出**（我 grep 過 `MB042B`、`six compartments`）。後面所有「γ4 的突觸變化代表行為」的論證，都依賴這兩個驅動株在 γ4 以外還打開了哪些區室（作者在 3.4 節自己承認行為很可能是多區室合成的）。

#### 3.2 時間窗：行為與單一突觸

![Figure 2：行為與神經調節的對應](../../assets/handler2019-fig2.jpg)

<small>圖片出處：Handler A, Graham TGW, Cohn R, Morantte I, Siliciano AF, Zeng J, Li Y, Ruta V. *Cell* 178(1):60–75.e19 (2019)，Figure 2。© 2019 Elsevier Inc. 教學引用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9012144/)。</small>

> **原圖說（Figure 2）：** Relating Behavioral and Neural Modulation. (A) Top: Protocol varying inter-stimulus interval (ISI) between ACV odor and optogenetic activation of DANs during behavioral conditioning. Bottom: Change in upwind displacement after conditioning, measured relative to the preceding odor trial. PPL>CsChrimson (teal), PAM>CsChrimson (magenta), and CsChrimson only controls (black). n=6–7 experiments. Mann-Whitney test with Bonferroni correction: \*\*p≤0.01, \*<0.05, NS≥0.05. (B) Overlay of data from (A) to compare temporal dependence of conditioning using PPL and PAM DANs. (C) Schematic of mushroom body preparation used to measure KC-MBON plasticity. (D) Top: Protocol varying inter-stimulus interval (ISI) between KC stimulation and chemogenetic activation of DANs during conditioning. Bottom: Average KC-evoked responses in the γ4 MBON pre and post conditioning with different ISIs. Arrowhead denotes time of KC stimulation. (E) Black: Change in mean peak γ4 MBON response plotted as a function of ISI. n=5–6 flies for each ISI tested. Magenta: Behavioral data for PAM>CsChrimson animals re-plotted from (B). Significant change in γ4 MBON response after pairing was detected for the following ISI: −1.2 s p≤0.001, 0 s p<0.05, and 0.5 s p≤0.01; one-sample t-test against zero with Bonferroni correction. All data shown are presented as mean±SEM.

**圖說中譯：** 行為與神經調節的對應。(A) 上：行為制約中改變 ACV 氣味與光遺傳活化 DAN 之間刺激間隔（ISI）的流程。下：制約後逆風位移相對於前一次測試的變化。PPL>CsChrimson（藍綠）、PAM>CsChrimson（洋紅）、只帶 CsChrimson 的對照（黑）。n＝6–7 次實驗；Mann-Whitney 檢定並做 Bonferroni 校正：\*\*p≤0.01、\*<0.05、NS≥0.05。(B) 將 (A) 的資料疊圖，比較 PPL 與 PAM 制約的時間相依性。(C) 用來量測 KC→MBON 可塑性的蕈狀體製備示意。(D) 上：制約時改變 KC 刺激與化學遺傳活化 DAN 之間 ISI 的流程。下：不同 ISI 制約前後 γ4 MBON 對 KC 刺激的平均反應；箭頭為 KC 刺激時間。(E) 黑：γ4 MBON 平均峰值反應的變化對 ISI 作圖，每個 ISI n＝5–6 隻。洋紅：由 (B) 重繪的 PAM>CsChrimson 行為資料。配對後 γ4 MBON 反應有顯著變化的 ISI：−1.2 s p≤0.001、0 s p<0.05、0.5 s p≤0.01；對零的單樣本 t 檢定並做 Bonferroni 校正。全部為平均 ± 標準誤。

**表 2：圖 2 逐點讀值（※ 從圖判讀，單位見欄名）**

| ISI | PPL 行為 Δ位移 (mm) | PAM 行為 Δ位移 (mm) | 只帶 CsChrimson 對照 (mm) | ISI（離體） | γ4 MBON Δ峰值 (ΔF/F) |
|---|---:|---:|---:|---|---:|
| −6 s | +0.8 (\*\*) | −0.2 (NS) | −0.5 | −6 s | +0.2 (NS) |
| −2 s | **+3.0** (\*\*) | **−2.8** (\*) | −0.6 | −1.2 s | **+1.55** (p≤0.001) |
| — | — | — | — | −0.6 s | +0.25 (NS) |
| 0 s | **+2.1** (\*\*) | +0.8 (NS) | −0.1 | 0 s | **−1.1** (p<0.05) |
| +1 s | **−2.2** (\*\*) | **+2.0** (\*) | +0.7 | +0.5 s | **−0.8** (p≤0.01) |
| +6 s | **−3.4** (\*\*) | +0.2 (NS) | +0.2 | +6 s | −0.08 (NS) |
| **變號的位置** | **0 與 +1 s 之間（內插約 +0.49 s）** | **−2 與 0 s 之間（內插約 −0.44 s）** | — | — | **−0.6 與 0 s 之間** |

> 左右兩組的 ISI 不同（行為測 −6、−2、0、+1、+6 s；離體測 −6、−1.2、−0.6、0、+0.5、+6 s），表中按「大致對應的順序」並排：行為的 −2 s 與離體的 −1.2 s 都是「逆向、效果最大」的點，+1 s 與 +0.5 s 都是「順向」；離體多測的 −0.6 s 行為沒有對應，以「—」表示。
>
> 讀正負號：PAM 的行為 −2.8（厭惡）對應離體 γ4 的 +1.55（增強）——γ4 推動「走開」，增強即厭惡，兩者方向一致；PPL 的符號與 PAM 相反，因為 PPL 是懲罰訊號；論文的一般性說法是懲罰減弱推動「靠近」的 MBON（例如 γ2，text.txt 第 372–374 行），但沒有說明本篇的 PPL 驅動株 MB504B 具體支配哪些區室，所以 PPL 這一側的機制是論文的概括、不是本篇量到的。
>
> 行為的星號是「與只帶 CsChrimson 的對照比」（Mann-Whitney），離體的顯著性是「對零」（單樣本 t）。兩者檢定的東西不同。最後一列「變號的位置」是本頁加的：**PPL 與 PAM 在行為上的翻轉點不在同一處**。

**解讀：**

- **ISI ＝ 0 s 是 PPL 與 PAM 分道揚鑣的地方，論文沒提。** 先記住：PPL 順向（+1 s）→ 厭惡、逆向（−2 s）→ 吸引；PAM 順向 → 吸引、逆向 → 厭惡。同樣是氣味與 DAN 同時開始（0 s），PPL 給的是吸引（+2.1 mm，\*\*）——也就是 PPL 的「逆向」結果；PAM 給的是微弱、不顯著的吸引（+0.8 mm）——也就是 PAM 的「順向」結果。**同一個時序，在 PPL 被當成逆向、在 PAM 被當成順向。** 如果兩群 DAN 用的是同一套先後規則，0 s 應該落在同一側。※ 推論：PPL 的變號點在 0 與 +1 s 之間，PAM 的在 −2 與 0 s 之間（線性內插約 −0.44 s），兩個區間不重疊；兩者都以線性內插估計：PPL 由 0 s 的 +2.1 與 +1 s 的 −2.2 內插，變號約在 +0.49 s；PAM 約在 −0.44 s；兩者相差約 0.9 s，即 PPL 的翻轉點比 PAM 晚約 1 s；可能的原因包括不同區室的受體組成或動力學不同，論文的分子實驗只做了 PAM→γ4，無法回答。
- **ISI ＝ +6 s 也不對稱：PPL 仍有強烈的厭惡（−3.4 mm，\*\*），PAM 已無作用（+0.2 mm，NS），離體 γ4 也無作用（−0.08）。** 這時氣味已結束 4 s，DAN 才來——等於「痕跡制約」（trace conditioning，刺激之間隔著一段空白）。正文說「突觸可塑性的時間相依性與用同一種 PAM 增強誘發的行為相符」（text.txt 第 347–351 行），**這句話限定在 PAM 是對的；PPL 的行為曲線在 −6 s（+0.8，\*\*，離體 NS）、0 s（見上一點）與 +6 s 三處都與 γ4 離體曲線不符**，而 PPL 驅動株活化的多巴胺神經元支配的是另一組區室（論文只說支配六個區室，未列出是哪六個）。
- **「只差幾百毫秒就能翻轉」在行為上沒有被直接量到。** 正文說「把氣味與 PPL 或 PAM 活化的相對時序只移動幾百毫秒，就足以讓制約從迴避轉成吸引（Figures 2A–B）」（text.txt 第 283–291 行），但行為只測了 −6、−2、0、+1、+6 s 五點，相鄰兩點最近也差 1 s。次秒級的翻轉只有離體曲線支持（−0.6 → 0 s）。Discussion 改寫成「<1 sec」（第 671 行），與離體資料相符，但被引用的是行為圖。⚠️ 正文引用的圖撐不起正文的措辭。
- **E 圖把兩條曲線畫在同一條橫軸上，左右兩條縱軸各自縮放**（左 ±2 ΔF/F、右 ±4 mm）。兩條線「看起來吻合」有一部分是縱軸比例造成的視覺效果；論文沒有計算兩者的相關。真正可比的是變號點：離體在 −0.6 與 0 s 之間，行為（PAM）以線性內插約在 −0.4 s（−2 s 為 −2.8、0 s 為 +0.8 → 約 −0.44 s）。**變號點落在同一區間，是這張圖最站得住的對應。** ※ 內插是本頁算的。
- **離體的增強只在一個 ISI 顯著**（−1.2 s）。−0.6 s（DAN 剛結束 KC 就開始）只有 +0.25、不顯著，−6 s 也不顯著。所以「DAN 在前就增強」實際上是「DAN 在前約 1 s 左右才增強」，增強窗只有一個取樣點撐著。
- **控制組在 +1 s 是 +0.7 mm**——只帶 CsChrimson、沒有 DAN 驅動的果蠅，在這個時序下也有小幅的正變化。PAM 在 +1 s 的 +2.0 mm 是跟這個 +0.7 比出 \* 的。

#### 3.3 同一次增強，可以同時寫入兩個相反的聯結

![Figure 3：單一增強指導多個嗅覺聯結](../../assets/handler2019-fig3.jpg)

<small>圖片出處：Handler A, Graham TGW, Cohn R, Morantte I, Siliciano AF, Zeng J, Li Y, Ruta V. *Cell* 178(1):60–75.e19 (2019)，Figure 3。© 2019 Elsevier Inc. 教學引用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9012144/)。</small>

> **原圖說（Figure 3）：** A Single Reinforcement Instructs Multiple Olfactory Associations. (A) Behavioral paradigm to examine how a single dopaminergic reinforcement modulates behavior to two odors that were simultaneously forward paired (FP) or backward paired (BP) with optogenetic activation of PAM>CsChrimson. Odor1: isobutyl acetate (Iba) and Odor2: 4-methylcyclohexanol (Mch). (B) Raster plot of mean upwind velocity of flies for Odor1 (pink) and Odor2 (green). Right: mean odor-evoked upwind displacement for the corresponding rows in the raster plot. (C) Change in upwind displacement after conditioning, measured relative to the preceding odor trial. (D) Upwind velocity of flies during odor presentation using conditioning paradigm shown in (A), trials 7– 9 in (B)). Time of odor marked by gray box. Gray lines: individual experiments; pink and green lines average (n=8 experiments). Paired t-test with Bonferroni correction: \*\*\*p≤0.001. (E) Schematic of in vivo preparation to examine modulation of γ4 MBON odor responses. (F) Top: Conditioning paradigm with two odors, same odors and conditioning (A). Bottom: γ4 MBON responses after conditioning. n=5 flies. Data shown in (B-C) and (F) are mean±SEM.

**圖說中譯：** 單一增強指導多個嗅覺聯結。(A) 檢驗單次多巴胺增強如何調節對兩種氣味行為的流程：兩種氣味在同一次訓練中分別與 PAM>CsChrimson 光遺傳活化順向配對（FP）或逆向配對（BP）。氣味 1：乙酸異丁酯（Iba）；氣味 2：4-甲基環己醇（Mch）。(B) 果蠅對氣味 1（粉紅）與氣味 2（綠）平均逆風速度的點陣圖；右：對應列的平均氣味誘發逆風位移。(C) 制約後逆風位移相對於前一次測試的變化。(D) 以 (A) 流程制約時，果蠅在氣味期間的逆風速度（(B) 的第 7–9 次測試），灰框為氣味時間；灰線為各次實驗，粉紅與綠線為平均（n＝8 次實驗）；配對 t 檢定並做 Bonferroni 校正：\*\*\*p≤0.001。(E) 檢驗 γ4 MBON 氣味反應調節的在體製備示意。(F) 上：雙氣味制約流程，氣味與制約同 (A)。下：制約後的 γ4 MBON 反應，n＝5 隻。(B)–(C) 與 (F) 為平均 ± 標準誤。

**解讀：**

- **C 的四個值**（※ 從圖判讀）：氣味 1 順向 +3.9 mm、氣味 2 逆向 −4.7 mm；對調後氣味 2 順向 +5.0 mm、氣味 1 逆向 −3.7 mm。與圖 1G 的單氣味（約 ±4.2 mm）同一量級——**夾在兩個氣味中間的同一道光，沒有讓兩邊的效果互相稀釋。**
- **時序對應表 2 的最佳點：** PAM 在氣味 1 開始後 1 s 打光（對氣味 1 是 ISI +1 s），2 s 後才出現氣味 2（對氣味 2 是 ISI −2 s）——正好是圖 2A 中 PAM 兩個方向效果最大的兩個 ISI。這是刻意挑的設計，**結果強，但不能拿來說明「任意時序的兩個氣味都能同時寫入」**。
- **F 圖沒有統計檢定，n＝5。** 圖說沒有 p 值，正文引 S4E–F 作為量化（？待查）。而且 STAR Methods 說：**F 與 S4E 畫出的動物，之前已經歷過一次「氣味 1 逆向、氣味 2 順向」的制約**（text.txt 第 1720–1721 行）。所以 F 的第一欄「基線」並不是未訓練的狀態——這解釋了為什麼基線時氣味 1（先前被增強）反應大、氣味 2（先前被減弱）反應小。**讀 F 時要把第一欄當成「上一輪的結果」，不是起點。**
- ⚠️ **F 的時序與 A 不同，圖說卻寫「同 (A)」。** 圖 3F 圖說寫「same odors and conditioning (A)」，但 STAR Methods 給的在體參數是：DAN 以 P2X2 活化（4 × 100 ms，不是 1 s 光照），在氣味 1 開始後 1.5 s、氣味 2 開始前 1.7 s（text.txt 第 1705–1708 行），即 ISI +1.5 s／−1.7 s（表 1），而行為 (A) 是 +1 s／−2 s。本頁以方法的數字為準；兩者都在圖 2 順向、逆向有效的範圍內，不影響結論。
- 換一對氣味（苯甲醛與 1-己醇）也得到相同結果，在 S4D（？待查）。

#### 3.4 在同一隻果蠅上，同時看行為與突觸

![Figure 4：在個別果蠅上同步記錄神經與行為可塑性](../../assets/handler2019-fig4.jpg)

<small>圖片出處：Handler A, Graham TGW, Cohn R, Morantte I, Siliciano AF, Zeng J, Li Y, Ruta V. *Cell* 178(1):60–75.e19 (2019)，Figure 4。© 2019 Elsevier Inc. 教學引用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9012144/)。</small>

> **原圖說（Figure 4）：** Synchronous Recordings of Neural and Behavioral Plasticity in Individual Flies. (A) Top: Strategy to record odor-evoked activity in γ4 MBON and optogenetically activate PAM DANs. Middle: Schematic of closed-loop system to synchronously measure MBON and odor tracking. Bottom: Representative 2D trajectory of a fly presented with apple cider vinegar (ACV) odor (red). (B) Top: Protocol to compare odor-evoked tracking and γ4 MBON responses after forward pairing (post-FP) and backward pairing (post-BP). Middle: Fictive 2D trajectories of a single representative fly in baseline, post-FP, and post-BP trials, aligned to a common origin. Average upwind displacement for all trials shown to right (red). Bottom: Odor-evoked γ4 MBON responses synchronously recorded in the same animal (odor marked by gray box). Gray lines: odor responses from individual trials; black line mean odor response for that fly. (C,D) Mean change in upwind displacement in post-FP and post-BP trials during odor presentation (C) or in clean air (D). (E) Left: Mean γ4 MBON traces for all animals. Right: Change in odor-evoked response in γ4 MBON post-FP and post-BP. Data in (C-E) represents the mean change in upwind displacement or neural responses measured relative to preceding trial across 3–4 FP and BP conditioning protocols for each animal, n=8 flies. One-sample t-test from zero with Bonferroni correction: \*\*\*p≤0.001, \*\*≤0.01, \*<0.05, NS≥0.05. (F) Change in odor-evoked upwind displacement as a function of change in γ4 MBON responses for individual training trials (gray dots) and animal averages (black dots); n=27 individual training trials across n=8 flies; post-FP trials (open circles) and post-BP trials (closed circles). All data represent mean±SEM.

**圖說中譯：** 在個別果蠅上同步記錄神經與行為可塑性。(A) 上：記錄 γ4 MBON 氣味誘發活動並光遺傳活化 PAM DAN 的策略。中：同步量測 MBON 與氣味追蹤的閉迴路系統示意。下：一隻果蠅面對 ACV 氣味（紅）時的代表性二維軌跡。(B) 上：比較順向配對後（post-FP）與逆向配對後（post-BP）氣味追蹤與 γ4 MBON 反應的流程。中：一隻代表性果蠅在基線、post-FP、post-BP 的虛擬二維軌跡，對齊到共同起點；右側（紅）為所有測試的平均逆風位移。下：在同一隻動物同步記錄的 γ4 MBON 氣味反應（灰框為氣味）；灰線為各次反應，黑線為該果蠅的平均。(C、D) post-FP 與 post-BP 在氣味期間 (C) 或在乾淨空氣中 (D) 逆風位移的平均變化。(E) 左：所有動物的平均 γ4 MBON 波形。右：post-FP 與 post-BP 的 γ4 MBON 氣味反應變化。(C)–(E) 為每隻動物 3–4 輪 FP 與 BP 制約、相對於前一次測試的平均變化，n＝8 隻；對零的單樣本 t 檢定並做 Bonferroni 校正。(F) 氣味誘發逆風位移的變化對 γ4 MBON 反應變化作圖：個別訓練（灰點）與動物平均（黑點）；n＝27 次個別訓練、共 8 隻；空心為 post-FP，實心為 post-BP。全部為平均 ± 標準誤。

**解讀：**

- **閉迴路系統本身是本篇的方法貢獻**：果蠅頭部固定在雙光子顯微鏡下，腳踩在氣浮的泡沫球上；球的轉動由 FicTrac 軟體即時換算成「果蠅想轉向的角度」，馬達再把送氣管轉到對應位置。果蠅因此能在虛擬氣流中「轉身逆風」，同時讓人看到牠腦中的 MBON。D 格（乾淨空氣中的位移不變）排除了「配對只是讓果蠅整體變得愛走或不愛走」。
- **F 的相關係數主要來自「FP 與 BP 兩群」的分開，而不是群內的逐次對應。** 圖上 FP（空心）全在左上、BP（實心）全在右下，論文把兩群合併算 Spearman 相關（逐次 rho＝−0.552，p＝2.06×10⁻⁵；動物平均 rho＝−0.624，p＝0.0116；**這四個值只印在圖 4F 的面板上，正文、圖說與方法都沒有寫出——方法只說用了 Spearman，所以它們屬於 ※ 從圖判讀的圖面文字**）。目視兩群各自內部看不出明顯斜率（※ 從圖判讀）。**合併兩個條件算出來的相關，主要反映「FP 與 BP 造成相反的平均變化」——這在 C 與 E 已經顯示過——而不是「這次突觸變越多、行為就變越多」。** 正文說兩者「逐次顯著相關」（text.txt 第 455–456 行），這個措辭比資料能支持的強。要支持逐次對應，應分別在 FP 群與 BP 群內計算相關，論文沒有報告。※ 推論。
- **驗算 F 的點數：** 相關係數的 p 值取決於點數，所以可以反過來用 p 值檢查點數。圖說寫 n＝27 次個別訓練，但若只有 27 個點，rho＝−0.552 對應的 p 約為 0.003；若為 54 點（27 次 FP ＋ 27 次 BP），p 約為 1.5×10⁻⁵，與報告的 2.06×10⁻⁵ 接近。動物平均 16 點（8 隻 × 2 條件）時 rho＝−0.624 對應 p 約 0.01，與報告的 0.0116 相符。**所以「27」應是「27 輪訓練，每輪各有 FP 與 BP 兩點」，圖上灰點約 54 個。** ※ 推論（非論文所述）。算法：把相關係數 r 換成 t＝r×√((n−2)/(1−r²))，查自由度 n−2 的雙尾 t 分布得 p；代入 n＝27、54、16 即得上列數值。
- **神經的變化不對稱，行為的變化卻對稱。**（提醒：γ4 推動「走開」，所以 γ4 反應下降對應追得更多，正負號相反是預期的。）E 右：FP 後 γ4 反應約 −0.15 ΔF/F，BP 後約 +0.055 ΔF/F（※ 從圖判讀）；C：行為 FP 後約 +11 mm、BP 後約 −13 mm。BP 的變化是相對於 post-FP 算的，所以**BP 後的 γ4 反應淨值大約仍比 FP 之前低 0.1 ΔF/F**（每輪順序是基線 → FP → post-FP → BP → post-BP：FP 讓反應從基線降 0.15，BP 再從 post-FP 回升 0.055，合計 −0.15 ＋ 0.055 ≈ −0.1），E 左的平均波形也顯示 post-BP 低於基線（※ 從圖判讀）。也就是說，在體實驗中「增強」實際上是**部分恢復被壓低的突觸**，而行為卻幾乎完全翻轉（FP 後 +11、BP 後 −13，兩者相加淨約 −2 mm，幾乎回到原點）。※ 推論：這支持作者自己的但書——行為由多個區室合成（text.txt 第 459–461 行），γ4 只是其中一個。

#### 3.5 多巴胺的量一樣，第二傳訊者不一樣

![Figure 5：第二傳訊者路徑對 KC 與 DAN 輸入的次序敏感](../../assets/handler2019-fig5.jpg)

<small>圖片出處：Handler A, Graham TGW, Cohn R, Morantte I, Siliciano AF, Zeng J, Li Y, Ruta V. *Cell* 178(1):60–75.e19 (2019)，Figure 5。© 2019 Elsevier Inc. 教學引用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9012144/)。</small>

> **原圖說（Figure 5）：** Second Messenger Pathways are Sensitive to the Order of KC and DAN Input. (A) GCaMP6s responses in the γ4/γ5 DANs during forward (FP) and backward pairing (BP), n=5 flies. (B) VMAT-pHluorin signals from γ4/γ5 DANs during FP and BP, n=5 flies. (C) Dopamine sensor (GRABDA1m) expressed in KC axons and measured in the γ4/γ5 compartments during FP and BP, n=7 flies. (D) cAMP and ER calcium signals in KC axons measured in the γ4/γ5 compartments during conditioning with different inter-stimulus intervals (ISIs) of DAN and KC activation. Top: cAMP production measured as change in FRET ratio. Bottom: ER calcium flux. Black arrowheads mark time of KC stimulation. Magenta arrowheads mark time of DAN stimulation. (E) Average cAMP (gray) and ER calcium (black) in γ4/γ5 compartments of KC axons as a function of ISIs tested in (D). n=6 flies for EPAC; n=7 flies for ER-GCaMP. One-sample t-test against zero with Bonferroni correction: \*\*\*p≤0.001, \*\*≤0.01, \*<0.05, NS≥0.05. (F) Left axis (purple): Linear difference of normalized cAMP and ER calcium responses from data shown in (E) compared to the time scale of KC-MBON plasticity (right axis, black) (data re-plotted from Figure 2E). (G) Schematic showing second messenger production during forward and backward pairing and the resulting plasticity in KC-MBON signaling. All data represent mean±SEM.

**圖說中譯：** 第二傳訊者路徑對 KC 與 DAN 輸入的次序敏感。(A) 順向（FP）與逆向配對（BP）時 γ4/γ5 DAN 的 GCaMP6s 反應，n＝5 隻。(B) FP 與 BP 時 γ4/γ5 DAN 的 VMAT-pHluorin 訊號，n＝5 隻。(C) 表現在 KC 軸突、在 γ4/γ5 區室量測的多巴胺感測器（GRAB_DA1m）在 FP 與 BP 時的訊號，n＝7 隻。(D) 以不同 DAN 與 KC 活化間隔（ISI）制約時，在 γ4/γ5 區室量到的 KC 軸突 cAMP 與內質網鈣訊號。上：cAMP 生成，以 FRET 比值變化量測；下：內質網鈣通量。黑色箭頭為 KC 刺激時間，洋紅箭頭為 DAN 刺激時間。(E) KC 軸突 γ4/γ5 區室的平均 cAMP（灰）與內質網鈣（黑）對 (D) 中各 ISI 作圖；EPAC n＝6 隻、ER-GCaMP n＝7 隻；對零的單樣本 t 檢定並做 Bonferroni 校正。(F) 左軸（紫）：(E) 中標準化 cAMP 與內質網鈣反應的線性差，與 KC→MBON 可塑性的時間尺度（右軸，黑；由圖 2E 重繪）比較。(G) 示意 FP 與 BP 時第二傳訊者的生成與其造成的 KC→MBON 訊號可塑性。全部為平均 ± 標準誤。

**為什麼量這兩種訊號：** cAMP 是 DopR1 路徑的產物，內質網放鈣是 DopR2 路徑的產物（見二、方法）；作者要看的是，兩條路徑在哪些時間差下被啟動，是否分別對應突觸的減弱與增強。

**先說明五種感測器在量什麼**（理解這張圖的前提）。FRET 感測器帶兩種螢光蛋白（CFP 與 YFP），cAMP 結合時兩者距離改變、兩色亮度比值跟著變；ΔR/R 即此比值相對於基線的變化比例：

| 感測器 | 放在哪 | 量什麼 | 訊號方向 |
|---|---|---|---|
| GCaMP6s | DAN | DAN 的鈣（≈ 放電活動） | 變亮＝活動增加 |
| VMAT-pHluorin | DAN | 多巴胺囊泡與細胞膜融合（≈ 釋放） | 變亮＝釋放 |
| GRAB_DA1m | KC 軸突 | KC 收到的多巴胺 | 變亮＝多巴胺增加 |
| EPAC（FRET） | KC 軸突 | cAMP | CFP/YFP 比值上升＝cAMP 增加 |
| ER-GCaMP6-210 | KC 軸突的內質網腔內 | 內質網內的鈣 | **變暗＝內質網放出鈣**（低親和力版本，適合內質網內的高鈣濃度） |

> 感測器的定位與方向依 STAR Methods（text.txt 第 1242–1276 行）。

**解讀：**

- **E 圖逐點**（※ 從圖判讀）：cAMP（ΔR/R）在 −6、−1.2、−0.6、0、+0.5、+6 s 約為 0.067、0.095、0.118、0.15、0.122、0.08，**六個 ISI 全部顯著大於零（\*\*）**；內質網鈣（ΔF/F）約為 0.00、−0.08、−0.06、0.00、+0.01、0.00，只有 −1.2 s（\*\*）與 −0.6 s（\*）是釋放。
- **+0.5 s（順向）的內質網鈣是「顯著上升」（約 +0.01，標 \*\*），不是零。** 正文只說順向配對時「看不到外流」（text.txt 第 552–554 行），沒有提這個顯著的反方向訊號（我 grep 過 `uptake`、`refill`、`increase in ER`）。它可能代表內質網在順向配對時回收鈣，也可能是感測器的假象。※ 推論，論文未處理。
- **「cAMP 在順向與逆向配對時相當」沒有直接檢定，而且兩次量測都是順向較高。** 圖 5E：FP（+0.5 s）約 0.122、BP（−1.2 s）約 0.095；圖 6B 的野生型：FP 約 0.15、BP 約 0.11（※ 從圖判讀）。兩組獨立資料都是 FP 比 BP 高約 28–36%。STAR Methods 的統計段只為 S6A–C（DAN 活動、VMAT、GRAB）列了 FP、BP、單獨 DAN 三者的重複量數 ANOVA，**沒有列出 cAMP 的 FP 對 BP 檢定**（text.txt 第 1963–1970 行）。正文用 "comparable"（相當）描述，對這個一致的差距是輕描淡寫。這不推翻結論（BP 時 cAMP 確實存在、量也不小），但「cAMP 完全不帶次序資訊」說得比資料強。
- **F 圖的「線性相加就重現雙相曲線」有三個本頁要補的但書**。先說清楚算法：論文稱之為「線性加總」（linear summation）。實際計算是：把內質網鈣的「釋放」記為正值，兩者各自縮放到 0–1，然後算 **「內質網鈣釋放 − cAMP」**。這等於把「推動增強的量」記為正、「推動減弱的量」記為負，再加起來，所以叫加總。**紫線往上＝預測突觸增強，往下＝預測減弱**，與右軸的實測突觸變化同向：
  1. **兩條曲線各自用最小值與最大值標準化到 0–1 再相減**（text.txt 第 1299–1311 行）。標準化本身就把 cAMP 在 −6 s（約 0.067，顯著大於零）設成 0。**所以模型在 ±6 s「預測沒有可塑性」，是標準化吃掉了一個顯著的 cAMP 基礎量**——在原始尺度上，±6 s 的 cAMP（0.067、0.08）與 −1.2 s（0.095）相去不遠；−1.2 s 處的 cAMP 被同時出現的內質網放鈣蓋過，可以解釋為何不減弱，但 ±6 s 處沒有放鈣，cAMP 也不少，突觸卻同樣不變。這等於模型裡藏了一個「cAMP 要超過某個門檻才造成減弱」的假設，論文沒寫出來。※ 推論。
  2. **比對的是 6 個點，用了兩個獨立的縮放（左右軸），沒有報告吻合度。** 本頁用 E 的讀值重算（按上述算法）：cAMP 標準化後 −6～+6 s 為 0、0.34、0.61、1、0.66、0.16；內質網鈣（釋放取正值）標準化後為 0.11、1、0.78、0.11、0、0.11；相減得 0.11、0.66、0.17、−0.89、−0.66、−0.05，與 F 圖紫線的形狀一致（※ 由判讀值重算）。**重算吻合說明 F 圖忠實反映了 E，但「吻合可塑性曲線」只是一個定性的形狀對照，不是模型檢驗。**
  3. 方法原文只寫「把標準化的 cAMP 從標準化的內質網鈣中減去」，沒有寫「先把釋放記為正值」這一步；但量到的釋放是 ΔF/F 的**負值**，不先翻號，算出來的曲線方向會與 F 圖相反。上面的算法是本頁依 F 圖反推的。※ 推論（不影響結論，只是方法描述不完整）。
- **A–C 的「三種感測器都說多巴胺量一樣」是本節最強的證據。** 統計（重複量數 ANOVA）在 S6A–C，p 值？待查。C 的 n＝7、A 與 B 的 n＝5。
- **空間分布：** cAMP 與內質網鈣在 DAN 被活化的區室較強（S6D–F，？待查）。⚠️ 方法對區室位置的描述自相矛盾：同一段先說「近端的 γ2/γ3 區室與 PAM 支配的 γ4/γ5 區室」，三行後又說「遠端（γ2/γ3）與近端（γ4/γ5）」（text.txt 第 1279 與 1289 行）。兩句不可能同時成立；哪一組在近端，本頁不依記憶補。

#### 3.6 剔除受體：第二傳訊者與突觸

![Figure 6：DopR1 與 DopR2 在第二傳訊者生成與可塑性中的不同角色](../../assets/handler2019-fig6.jpg)

<small>圖片出處：Handler A, Graham TGW, Cohn R, Morantte I, Siliciano AF, Zeng J, Li Y, Ruta V. *Cell* 178(1):60–75.e19 (2019)，Figure 6。© 2019 Elsevier Inc. 教學引用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9012144/)。</small>

> **原圖說（Figure 6）：** Distinct Roles of DopR1 and DopR2 in Second Messenger Production and Plasticity. (A-D) cAMP responses (A) and ER calcium responses (C) in KC axons measured in the γ4/γ5 compartments in wild type (WT), DopR1−/−, and DopR2−/− animals during forward (FP) and backward (BP) pairing. Mean cAMP (B) and ER calcium (D) produced in FP and BP. n=5–6 flies for all genotypes. Unpaired t-test with Bonferroni correction (cAMP) or Mann-Whitney test with Bonferroni correction (ER calcium): \*\*\*p≤0.001, \*\*≤0.01, NS≥0.05. (E) Left: Mean γ4 MBON responses to KC stimulation (black arrowhead) pre and post FP or BP in wild type (WT) animals. Right: Mean peak response of γ4 MBON to KC stimulation pre and post pairing. (F,G) Same as (E) except in DopR1−/− (F), and DopR2−/− (G) animals. WT data in (E) are re-plotted from ISI = −1.2 s and +0.5s from Figure 2D. n=5 flies for all genotypes. Paired t-test: \*\*\*p≤0.001, \*\*≤0.01, \*<0.05. All data represent mean±SEM.

**圖說中譯：** DopR1 與 DopR2 在第二傳訊者生成與可塑性中的不同角色。(A–D) 野生型（WT）、DopR1−/−、DopR2−/− 動物在順向（FP）與逆向（BP）配對時，KC 軸突 γ4/γ5 區室的 cAMP 反應 (A) 與內質網鈣反應 (C)；FP 與 BP 時的平均 cAMP (B) 與內質網鈣 (D)。各基因型 n＝5–6 隻；cAMP 用非配對 t 檢定、內質網鈣用 Mann-Whitney 檢定，皆做 Bonferroni 校正。(E) 左：野生型在 FP 或 BP 前後 γ4 MBON 對 KC 刺激（黑箭頭）的平均反應。右：配對前後 γ4 MBON 對 KC 刺激的平均峰值反應。(F、G) 同 (E)，但為 DopR1−/− (F) 與 DopR2−/− (G)。(E) 的野生型資料由圖 2D 的 ISI＝−1.2 s 與 +0.5 s 重繪。各基因型 n＝5 隻；配對 t 檢定。全部為平均 ± 標準誤。

**表 3：受體突變的整體結果（※ 從圖判讀；粗體為論文文字強調的缺陷）**

| 基因型 | cAMP FP／BP (ΔR/R) | 內質網鈣 FP／BP (ΔF/F) | γ4 突觸 FP 前→後 (ΔF/F) | γ4 突觸 BP 前→後 (ΔF/F) | 行為 Δ位移 FP／BP (mm，圖 7) |
|---|---|---|---|---|---|
| 野生型 | 0.15／0.11 | 約 +0.01／−0.092 | 1.22 → 0.42（\*\*\*，減弱） | 1.22 → 2.8（\*\*\*，增強） | +4.8／−4.8（DopR1 對照）；+4.9／−5.1（DopR2 對照） |
| DopR1−/− | **0.04／0.03**（\*\*\* vs WT） | 約 +0.01（NS）／−0.065（NS vs WT） | 1.35 → 1.65（\*，**反成增強**） | 1.25 → 2.1（\*\*\*，增強） | +0.6／−0.6 |
| DopR2−/− | 0.175／0.145（NS vs WT） | 約 +0.01（NS）／**+0.004**（\*\* vs WT） | 1.05 → 0.47（\*，減弱） | 1.2 → 0.42（\*\*，**反成減弱**） | +1.0／−0.8 |
| **參照：突變後殘留比例** | DopR1−/− 約為 WT 的 27%（0.04 ÷ 0.15） | BP：DopR1−/− 約為 WT 的 70%（0.065 ÷ 0.092） | — | DopR1−/− 增強幅度約 +0.85，WT 約 +1.6，約一半 | 兩種突變都只剩 WT 的 12–21% |

> 本頁補的最後一列是「殘留比例」——論文只做了「突變 vs 野生型」或「配對前 vs 後」的二元檢定，沒有報告效果剩下多少。

**解讀：**

- **第二傳訊者的分工乾淨**：DopR1 剔除讓 cAMP 掉到約四分之一，內質網鈣不顯著改變；DopR2 剔除讓內質網鈣完全消失，cAMP 不變。這是全篇分子證據最強的一張圖。**但 DopR1 剔除後仍有約 27% 的 cAMP**，論文沒有討論它從哪來（可能是其他受體，也可能是 KC 自身鈣活化的腺苷酸環化酶）。※ 推論。
- **突觸的結果正如模型：每種突變只剩一個方向。** DopR1−/− 的 FP 從減弱變成弱增強，BP 仍增強；DopR2−/− 的 BP 從增強變成減弱，FP 仍減弱。Gαq 抑制劑 YM-254890 也阻斷增強（S7D，？待查），與 DopR2 剔除一致。
- **DopR1−/− 在順向配對後「反成增強」，模型解釋不了。** 依模型，增強要靠內質網放鈣；但圖 6D 顯示 DopR1−/− 在 FP 時內質網鈣約 +0.01、與野生型無差異（NS），沒有放鈣。cAMP 雖然降到四分之一，模型只能預測「減弱消失」，不能預測「變成增強」（1.35 → 1.65，\*）。論文正文只寫「instead leading to weak potentiation」（text.txt 第 608–609 行），沒有說明來源。※ 推論：可能有第三條不經內質網的增強路徑，或 cAMP 平時就在抵銷某種基礎增強。
- **沒有交互作用檢定。** 每格都是「配對前 vs 後」的配對 t 檢定，沒有檢驗「基因型 × 配對方向」的交互作用，也沒有直接比較突變與野生型的可塑性幅度。例如 DopR1−/− 的 BP 增強（+0.85）約是野生型（+1.6）的一半，這個減半在突變的內質網鈣只少三成的情況下要怎麼解釋，論文沒有處理。
- ⚠️ **圖說說野生型資料「由圖 2D 重繪」，方法說「野生型與受體突變的製備交錯進行」**（text.txt 第 1236–1237 行）。「重繪」表示野生型資料取自圖 2 那批實驗，「交錯進行」卻表示野生型與突變是同期穿插做的；兩者要同時成立，只能是圖 2D 那批資料本來就與突變實驗同期收集，論文沒有明說。但圖 2E 說每個 ISI n＝5–6，圖 6 說 n＝5，兩者是否完全同一批？論文未說明。
- 方法另記一個實驗上的但書：**DopR2 突變的 γ4 MBON GCaMP 訊號波動比野生型大**，作者說平均後不影響基線（text.txt 第 1237–1240 行）。

#### 3.7 剔除受體：行為

![Figure 7：DopR1 與 DopR2 是行為彈性所必需](../../assets/handler2019-fig7.jpg)

<small>圖片出處：Handler A, Graham TGW, Cohn R, Morantte I, Siliciano AF, Zeng J, Li Y, Ruta V. *Cell* 178(1):60–75.e19 (2019)，Figure 7。© 2019 Elsevier Inc. 教學引用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9012144/)。</small>

> **原圖說（Figure 7）：** DopR1 and DopR2 are Required for Behavioral Flexibility. (A) Left: Raster plot of average upwind velocity in wild type (WT, magenta) or DopR1−/− (orange) animals trained by alternating forward pairing (FP) and backward pairing (BP) of PAM>CsChrimson activation with apple cider vinegar (ACV) odor. Right: Upwind displacement in odor corresponding to trials shown in raster. Behavioral paradigm and data representation same as in Figure 1. (B) Same as (A) except comparing WT (magenta) and DopR2−/− animals (blue). (C) Change in upwind displacement in odor post-FP and post-BP pairing in WT (magenta) and DopR1−/− (orange) animals measured relative to the preceding odor trial. (D) Same as (C) except comparing WT and DopR2−/− (blue) animals. n=7 experiments for all genotypes. Unpaired t-test: \*\*\*\*p≤0.0001. (E) Model of how the selective engagement of DopR1 and DopR2 and their downstream signaling pathways during forward and backward conditioning lead to opposing KC-MBON synaptic plasticity and odor tracking behavior. All data represent mean±SEM.

**圖說中譯：** DopR1 與 DopR2 是行為彈性所必需。(A) 左：以 PAM>CsChrimson 活化與蘋果醋（ACV）交替順向（FP）與逆向（BP）配對訓練的野生型（WT，洋紅）或 DopR1−/−（橘）動物，其平均逆風速度的點陣圖。右：對應各測試的氣味中逆風位移。流程與資料呈現同圖 1。(B) 同 (A)，但比較野生型（洋紅）與 DopR2−/−（藍）。(C) 野生型（洋紅）與 DopR1−/−（橘）在 FP 後與 BP 後氣味中逆風位移相對於前一次測試的變化。(D) 同 (C)，但比較野生型與 DopR2−/−（藍）。各基因型 n＝7 次實驗；非配對 t 檢定：\*\*\*\*p≤0.0001。(E) 模型：FP 與 BP 時 DopR1 與 DopR2 及其下游路徑被選擇性啟動，如何造成相反的 KC→MBON 突觸可塑性與氣味追蹤行為。全部為平均 ± 標準誤。

**解讀：**

- **正文說每種突變只缺一個方向，圖 7C–D 的指標卻顯示兩種突變都兩個方向皆缺。** 正文說：DopR1 突變在 FP 後「無法積極追蹤」，DopR2 突變在 FP 與 BP 後「都強烈追蹤」、能形成正向聯結但無法覆寫（text.txt 第 627–638 行）。但 C、D 顯示**兩種突變在 FP 與 BP 兩個方向的變化量都顯著小於野生型**（\*\*\*\*）：DopR1−/− 約 +0.6／−0.6 mm，DopR2−/− 約 +1.0／−0.8 mm，對照組約 ±5 mm（※ 從圖判讀）。「DopR2 突變能形成正向聯結」在 Δ 指標上看不出來（+1.0 vs +4.9）。
- **作者的讀法靠的是「絕對位移」，不是「變化量」。** A、B 右欄顯示：DopR1−/− 的位移整場平平地停在約 2–4 mm（低），DopR2−/− 停在約 8–12 mm（高）（※ 從圖判讀）。這與 3.6 節表 3 的突觸結果一致（DopR1 突變的 γ4 突觸在兩種配對後都變強，DopR2 突變都變弱）：DopR1−/− 只能增強 γ4（γ4 驅動迴避）→ 追蹤低；DopR2−/− 只能減弱 γ4 → 追蹤高。**在交替訓練下，只能單向改變的突觸很快飽和，於是每一次的變化量都趨近零。** 這個讀法合理，但它需要的「絕對位移的突變 vs 野生型比較」在 S8C–D（？待查），正文主圖只給了變化量。
- **DopR1−/− 的第一列看起來已經比野生型低**（指 A 右側位移圖最上面的第 1 個點，即訓練前的基線測試；A 右欄：野生型第 1 列約 8 mm、DopR1−/− 約 3 mm，※ 從圖判讀）。正文說兩種突變「未訓練時的追蹤與野生型無法區分」，引的是 S8E–S（另一批專做基線比較的實驗：每基因型 4 盒、合計 20 隻，即每盒約 5 隻，9 次氣味測試，見 STAR Methods 表；？待查）。兩者可以並存（S8 的實驗沒有打光、沒有配對），但讀者若只看主圖，會以為 DopR1 突變在訓練前就不愛追蘋果醋。
- **突變是全身性的**：Key Resources Table 中 DopR1 null 與 DopR2 attP 都是基因體突變，不是只在 KC 剔除。作者在討論中承認受體可能在蕈狀體以外的位置也影響時間敏感度（text.txt 第 781–797 行）。行為缺陷因此不能全歸給 KC 軸突上的受體。

### 四、討論

1. **「果蠅能逐次寫入與反轉嗅覺聯結，方向由氣味與多巴胺的先後決定。」** 證據強：PPL 與 PAM 兩群、單氣味與雙氣味、自由行走與閉迴路都重現。限制：行為的時間解析只有 1 s 以上（表 2），且 PPL 與 PAM 的翻轉點不同（本頁 3.2）。
2. **「行為的雙向改變與同一區室 KC→MBON 突觸的雙向改變對應。」** 在 γ4 上證據中等偏強：變號點落在同一區間（3.2），閉迴路中兩者同步改變（3.4）。但逐次相關主要來自兩條件的分群（3.4），在體的增強只是部分恢復，行為由多區室合成（作者自承）。
3. **「多巴胺的量不能解釋方向，次序由受體下游讀出。」** 證據強：三種感測器一致（3.5）。
4. **「DopR1–Gαs–cAMP 是同時性偵測器，DopR2–Gαq–內質網鈣是次序偵測器。」** 分子層的分工證據強（圖 6A–D）；「cAMP 不帶次序資訊」略強於資料（FP 一致高約 28–36%，未檢定，3.5）。
5. **「兩條路徑線性相減即可解釋可塑性的時間曲線。」** 弱：6 點、兩個自由縮放、標準化吸收了 cAMP 的基礎量，無吻合度指標（3.5）。作者自己也寫了「儘管第二傳訊者或螢光感測器可能有非線性」（text.txt 第 582–585 行）。
6. **「DopR1 與 DopR2 對突觸的方向相反。」** 強（圖 6E–G），但缺交互作用檢定。
7. **「兩種受體是行為彈性所必需。」** 「必需」成立；「DopR1 只缺順向、DopR2 只缺逆向」的分工要靠 S8 的絕對位移，主圖的變化量指標顯示兩者兩向皆缺（3.7）。另外，行為實驗用的是全身突變的果蠅，所以無法判定是哪個部位（例如是不是 KC）的受體造成行為缺陷（見五、問題與限制第 3 條）。
8. **討論中的推測：內質網上的 IP3 受體（IP3 receptor，內質網的鈣釋放通道，要先有 IP3 才會被鈣打開、單獨高鈣反而抑制它）可能就是次序偵測的元件。** 推理是：DopR2 經 Gαq 產生 IP3（見二、方法）；多巴胺先到時 IP3 已就位，KC 隨後活動帶進的鈣才能打開這個通道；作者並以「內質網放鈣與 KC 刺激在時間上鎖定」支持「放鈣要靠 IP3 生成之後才進來的鈣」。作者也把它與小腦平行纖維—浦金氏細胞突觸的雙向可塑性類比（text.txt 第 815–833 行）。這是假說，本篇沒有直接操作 IP3 受體。

### 五、問題與限制

**1. 離體製備的刺激是人工的。** KC 由乙醯膽鹼離子導入活化（0.5 s，不是氣味），DAN 由 P2X2＋ATP 活化（不是光、不是真實獎賞）。電擊作為天然增強的版本只在 γ2 做了（S3E，？待查）。

**2. 只看了 γ 葉的 γ2、γ4、γ5 三個區室，分子實驗只在 γ4/γ5。** 作者自陳：不同葉的受體組成或耦合不同，可能決定記憶能保存多久（text.txt 第 875–889 行）；本篇只處理短期聯結。

**3. 受體突變為全身性**，行為缺陷的部位不定（作者自陳）。

**4. 感測器的靈敏度與動態範圍有限**（作者自陳，text.txt 第 801–802 行），線性相減模型因此只是定性的。

**5. 未盲化、未事先計算樣本數**（STAR Methods）。行為的統計單位是盒（每盒 4–7 隻），n＝6–8 盒。

**6. 補充圖 S1–S8 未取得。** 正文有多個關鍵論點只在補充圖：光照單獨的對照（S1D–E）、只給氣味或只給 DAN 不足以反轉（S1G–J）、多巴胺量相同的統計（S6A–C）、DopR1 突變的驗證（S7A–B）、Gαq 抑制劑（S7C–D）、突變的絕對位移與未訓練行為（S8）。本頁對這些一律標 ？待查。

**7. 本頁稽核出來、論文自己沒有處理的問題：**
- **(a) PPL 與 PAM 的時間窗不同**：ISI＝0 s 時 PPL 造成吸引（像逆向配對），PAM 則是不顯著的吸引（像順向配對）——同一個時序，兩群 DAN 落在規則的不同側；ISI＝+6 s 時 PPL 仍強烈厭惡、PAM 與離體 γ4 皆無作用（表 2）。論文只聲稱 PAM 的行為曲線與 γ4 突觸曲線相符，沒有討論 PPL 的不同。
- **(b) 「幾百毫秒」的措辭引用的是取樣間距 ≥ 1 s 的行為圖**（3.2）。
- **(c) ISI 只以起點定義**，不同製備的持續時間不同；閉迴路 FP 的 ISI 是 +9 s 仍然有效（表 1）。
- **(d) 圖 4F 的逐次相關**主要來自 FP 與 BP 的分群，群內相關未報告（3.4）。
- **(e) 「cAMP 相當」未經檢定**，兩批資料都是 FP 高約 28–36%（3.5）；**順向配對時內質網鈣顯著上升**（+0.5 s，\*\*）未被提及（3.5）。
- **(f) 線性相減模型的標準化**吸收了 ±6 s 處顯著的 cAMP 基礎量（3.5）。
- **(g) 正文說每種突變只缺一個方向，主圖 Δ 指標顯示兩個方向都缺**（3.7）。
- **(g2) DopR1−/− 在順向配對後的弱增強**沒有內質網放鈣可依，與線性相減模型不符（3.6）。
- **(h) 文中引用的補充圖編號不一致** ⚠️：正文說電擊實驗在 S3E（text.txt 第 367–369 行），基因型清單也把 γ2 MBON 的電擊實驗列在 S3E（第 996–998 行），但方法小節標題寫「Conditioning with electric shock in tethered flies—(Figure S3D)」（第 1725 行），而 S3D 在基因型清單中是 γ2 DAN 的離體 P2X2 實驗（第 988–994 行）。飼養條件一段又把「離體」與「在體」的 S3D、3F、S4E–F 混在一起（第 904–906 行）。區室的近端／遠端標示也自相矛盾（3.5）。這些是單篇內部不一致，不影響主要結論。

### 六、未來

**論文自陳的方向。** 在不同的葉與 KC 類型上解剖這兩條訊號路徑，以理解記憶形成與遺忘的不同時間尺度；DopR2 路徑中哪個元件對次序敏感（候選：IP3 受體）；行為本身（行走）也會活化 DAN，在氣味羽流中行為可能自己就是增強訊號（text.txt 第 852–868 行）。

**本庫關注的後續。** 本庫另兩篇與本篇的對照如下：
- **cAMP 的角色**：[[s-tomchik-2009-camp-dynamics]] 也量 KC 軸突的 cAMP，但量的是「協同」，即配對時的上升是否超過兩者分開給的總和；它發現協同只在順向出現（乙醯膽鹼先、多巴胺晚 1 或 15 秒），多巴胺先 15 秒則沒有。本篇量的是 cAMP 的上升量，主張 cAMP 只偵測「同時」、不偵測「先後」。兩者的量法與時間尺度都不同，本庫列為待裁決，見 [[syn-contradictions]] 1.2。本篇自己的資料中，順向配對的 cAMP 比逆向高約 28–36%，但沒有檢定（「五、問題與限制」）。
- **突觸變弱與逆向配對**：[[s-hige-2015-heterosynaptic-plasticity]] 在活的果蠅上量 γ1pedc 格，順向配對讓輸出神經元對該氣味的放電少了約八成，逆向配對（光比氣味早 2.0 到 0.5 秒）則完全無效。本篇在 γ4 格看到逆向配對讓突觸變強。兩篇的格、多巴胺神經元群、製備與讀出都不同，本庫列為待裁決，見 [[syn-contradictions]] 1.1。
- **區室**：Hige 2015 顯示效果不外溢到鄰格，而且各格門檻不同（α2 格需要的刺激遠多於 γ1pedc 格）；本篇的受體與第二傳訊者實驗只在 γ4/γ5，其他格是否也有相同的受體分工，見 [[syn-contradictions]] 3.4。
- 兩條主題頁把三篇並排：[[t-timing-rules]]、[[t-dopamine-to-plasticity]]。

**尚未被回答的。**
- 為什麼 PPL 與 PAM 的時間窗不同（本頁 3.2）？是區室的受體組成不同，還是 DAN 的放電動力學不同？
- 真實氣味（持續數秒、濃度起伏）下，「DAN 到達時 KC 是否仍在活動」是不是比「起點差」更好的預測量（本頁表 1）？
- DopR1 剔除後殘留約 27% 的 cAMP 從哪來？順向配對時內質網鈣為何上升？
- 只在 KC 剔除兩種受體，行為表型是否與全身突變相同？

---

## 相關

- [[numbers]] — 本篇的行為與離體 ISI 曲線、閉迴路相關係數、第二傳訊者與受體突變讀值、刺激參數（併入登記簿的草稿在 `.cache/2019-distinct-dopamine-receptor-pathways-underlie-the-tempor/numbers-section.md`）
- 本庫已有的相關頁：[[c-cs-us-timing]]、[[c-kc-mbon-plasticity]]、[[c-coincidence-detection]]、[[c-mb-compartment]]、[[c-camp-signaling]]、[[e-dopaminergic-neuron]]、[[e-kenyon-cell]]、[[e-epac-camp-sensor]]、[[e-gcamp]]、[[e-cschrimson]]、[[e-mbon]]、[[e-mushroom-body]]、[[e-split-gal4]]、[[e-ok107-gal4]]
- 主題：[[t-timing-rules]]、[[t-dopamine-to-plasticity]]；矛盾與空缺：[[syn-contradictions]]
- 本批（2026-10-25 第二批）已開頁、與本篇相關：[[e-dopamine-receptor]]、[[e-mbon-gamma4]]、[[e-p2x2]]、[[e-r58e02]]
- 2026-11-13 第一批整合時補上的連結 — 正文提到、相關節原本漏列的來源：[[s-aso-2014-mb-architecture]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-felsenberg-2018-memory-extinction]]、[[s-gervasi-2010-pka-dynamics]]；新開的主題頁：[[t-mbon-to-action]]（MBON 學到的價值怎麼變成動作）
- 使用本篇可塑性規則的模型（2026-12-02 新增）：[[s-jiang-2021-heterogeneous-dopamine-model]] 把本篇的雙相時序曲線整條寫成一行式子（兩個適任痕跡相減，見 [[c-eligibility-trace]]），當成整個網路裡唯一能動的部分。**要注意那是理想化版本**：該篇圖 1B 在時間差為零處不連續、兩方向峰值都緊貼零，而本篇量到的增強峰值在 −1.2 秒、−0.6 秒只有約 +0.25 且不顯著
- 待開頁面：`e-grab-da`、[[e-trackball-assay]]（原列 `e-closed-loop-olfactory-ball`，2026-12-01 併入浮球裝置頁）

## 出處

Handler A, Graham TGW, Cohn R, Morantte I, Siliciano AF, Zeng J, Li Y, Ruta V (2019).
Distinct dopamine receptor pathways underlie the temporal sensitivity of associative learning.
*Cell* **178**(1), 60–75.e19. DOI: https://doi.org/10.1016/j.cell.2019.05.040
（刊期 2019-06-27；PMC 作者稿 PMC9012144，2022-04-15 公開。）

圖片擷取自原文，版權屬原出版社（© 2019 Elsevier Inc.），本庫以教學與評論目的引用，不代表出版社授權。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC9012144/ 免費閱讀。
