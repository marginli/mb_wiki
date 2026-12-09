---
title: "Dopaminergic systems create reward seeking despite adverse consequences"
citation: "*Nature* 623:356–365 (2023；本 PDF 未印期號). doi: 10.1038/s41586-023-06671-8 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC10632144/)"
created: 2026-12-01
updated: 2026-12-01
tags: [source, active, mb-memory-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2023-Dopaminergic%20systems%20create%20reward%20seeking%20despite%20adverse%20consequences.pdf -->

# Dopaminergic systems create reward seeking despite adverse consequences

**多巴胺系統製造出不顧後果的獎賞追求**

| 項目 | 內容 |
|---|---|
| **出處** | *Nature* 623:356–365 (2023；本 PDF 未印期號). doi: 10.1038/s41586-023-06671-8 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC10632144/) |
| 日期 | 投稿 2022-07-04；接受 2023-09-22；線上先行 2023-10-25；刊期 2023-11-09 |
| 通訊作者 | Kristijan D. Jovanoski（kdjovanoski@gmail.com）、Scott Waddell（scott.waddell@cncb.ox.ac.uk） |
| 作者 | 共 12 人：Kristijan D. Jovanoski、Lucille Duquenoy、Jessica Mitchell、Ishaan Kapoor、Christoph D. Treiber、Vincent Croset、Georgia Dempsey、Sai Parepalli、Paola Cognigni、Nils Otto、**Johannes Felsenberg**、Scott Waddell。**PDF 沒有標示共同第一作者**（作者貢獻欄只寫各人做了哪幾項） |
| 機構 | 牛津大學神經迴路與行為中心（全部作者的第一單位）；現職另列四處：瑞士 Friedrich Miescher 生醫研究所、英國杜倫大學、英國 Newcastle upon Tyne 醫院 NHS Trust、德國明斯特大學 |
| 資料庫 | 單細胞轉錄體存於 BioProject：PRJNA1008630。連結體分析用 hemibrain v1.2.1（https://neuprint.janelia.org ）。分析程式：Seurat（https://satijalab.org/seurat/ ）、NAVis；行為與鈣成像的自寫 MATLAB 程式「向 K.D.J. 索取」（未公開） |
| 補充資料 | Supplementary Information（全部統計值與比較）、Supplementary Tables 1–6（1–2：全部上游神經元與其突觸占比；5：圖與延伸資料圖的每一個資料點；6：圖 6 的每一條鈣反應）、Supplementary Video 1、延伸資料圖 1–10。**本機 PDF（28 頁）含正文、方法與延伸資料圖 1–10 的圖與圖說；Supplementary Information、Supplementary Tables 1–6 與影片未取得**，凡只在那裡的數值（各組精確的 n 以外的 F 值、p 值、每一個資料點）本頁一律標 `？待查` |
| 編輯／審查 | *Nature* 具名致謝審查人 Emma Cahill、Karla Kaun 與其他匿名審查人（PDF 的 Peer review information 欄）。Karla Kaun 的實驗室研究果蠅的酒精獎賞記憶，與本篇引用的 Kaun 2011 同一作者 |

> 與本庫有關的作者：Johannes Felsenberg 是本庫 [[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]] 的第一作者；Scott Waddell 是那兩篇的通訊作者，也是 [[s-burke-2012-octopamine-dopamine-reward]] 的通訊作者。Nils Otto 是本篇多次引用的 Otto et al. 2020（PAM 上游連結體）第一作者。
>
> **本篇為 CC BY 4.0 開放取用**（PDF 末頁：*This article is licensed under a Creative Commons Attribution 4.0 International License*）。圖片與 PDF 可自由使用與散布，本頁仍逐圖標明出處與授權；依本庫政策，全文 PDF 不進 repo，只給免費全文連結。

---

## 為什麼重要

> 本節假設讀者已略知果蠅嗅覺學習的輪廓。**完全不熟的讀者可以先看「科普文」一節**；術語另見「專業文」開頭的「本頁用語」表。本節說的是這篇論文在本知識庫裡的位置，論文本身的內容見「科普文」與「專業文」。

（本頁的三個標記先交代：像 [[e-mushroom-body]] 這樣的雙中括號是指向本庫另一頁的內部連結；「？待查」是本庫用來標「值得查證、但目前沒有來源可以回答」的記號，標了就先不填答案；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據。）

**本庫三十三篇來源幾乎都把「學到了」當成終點。** 訓練、測驗、算一個分數，分數高就是學到了。這篇把終點往後推一步：**學到之後，這份記憶要和別的東西競爭**——和「那邊會電我」競爭，和「我很餓、那邊有糖」競爭。本庫此前最接近這件事的兩處都在輸出端：[[s-aso-2023-upwind-neurons]] 發現二選一的分數與迎風移動可以分開，[[s-aso-2014-mbon-valence]] 發現提取長期記憶需要整群 V2 的 MBON——但兩者問的都是「記憶怎麼變成動作」，不是「記憶和別的動機對打時誰贏」。本篇把競爭的勝負放進**寫入端**：用光直接叫醒一大群獎賞多巴胺神經元（DAN）寫下的記憶，強到既擋不住 90 V 電擊、也擋不住飢餓——**這是兩個分開的測驗**：一個把獎賞氣味通上電，一個在另一邊鋪上乾燥蔗糖，本篇從未在同一次測驗裡同時給電擊與糖。

**它接到本庫哪幾條線。**

1. **先天與習得的價值在哪裡整合（[[t-innate-learned-integration]]）。** 那一頁目前有三個候選位置，其中「成蟲的 DAN」在本篇加入之前只有 [[s-huang-2024-dopamine-memory-dynamics]] 一篇，而且只量了 PPL1 群——該頁當時的限制欄寫的是「只量了 PPL1，PAM 群是否也這樣沒有資料」。本篇補上 PAM 這一側的兩件事：PAM 的 β′2 與 γ4 DAN 對**沒有配對過的氣味**本來就有強反應（圖 6b、6d），以及活化這群 DAN 會讓果蠅對電擊的**天生**迴避變弱（圖 3d）。後者這種「獎賞訊號直接壓低先天的嫌惡行為」**不需要經過學習**——沒有氣味、沒有配對，只給 120 秒的光就夠。本庫有一個相關的先例，但方向不同：[[s-vogt-2014-shared-visual-olfactory-circuits]] 的表 1 是把「天生電擊迴避」當成**對照**在量，而不是當成要解釋的現象。那張表也直接撞上本篇的另一項結果，見下。
2. **獎賞與懲罰兩群 DAN 的拮抗（[[t-mbon-dan-feedback]]、[[e-dopaminergic-neuron]]）。** 本庫既有的**跨區室 DAN 與 DAN 之間**的互動全部經過 MBON（Felsenberg 2017／2018 的跨格回饋、Huang 2024 的 MBON-γ1pedc>α/β→PPL1-α3）；唯一不經過 MBON 的是 [[s-yan-2026-pam-dpm-sleep-ltm]] 的 PAM-α1 直接抑制 DPM，但 DPM 的分枝鋪滿整個蕈狀體，那不是一格對一格。本篇主張 PAM 與 PPL1 之間另有一條拮抗：抑制 PAM 會寫下嫌惡記憶，而這份嫌惡記憶**需要 PPL1 有輸出**才寫得成（圖 3b）。**但這條路本篇一次也沒有量過 PPL1 的活動**，整條推論都來自行為。
3. **動機狀態這個軸（本庫幾乎空白）。** 庫內談「餓不餓」的只有 [[s-frances-2026-sugar-sensor-ltm]]（進食與長期記憶鞏固）與 [[s-burke-2012-octopamine-dopamine-reward]]（糖的甜味與營養價值）。本篇量到同一條品系標到的三群 PAM DAN，對水與糖的反應**分別被飢餓與脫水調高**（圖 6f、6g），而且是在同一隻果蠅的三個區室同時量的。
4. **一條新的跨來源矛盾（[[syn-contradictions]] 1.20）。** 本篇以 GtACR1 抑制 MB504B 標到的四型 PPL1，天生電擊迴避變弱（圖 3e）；[[s-vogt-2014-shared-visual-olfactory-circuits]] 以 shibire^ts1^ 阻斷**同一條品系**，天生電擊迴避完全正常（表 1：−0.382 對 −0.385／−0.429），而且整篇的嫌惡結論就靠這個「正常」撐著。兩篇都把自己那個答案當成論證的支點，所以這一條不是細節。
5. **R58E02 標到誰（[[syn-contradictions]] 1.5）。** 本篇寫 R58E02-GAL4 標到約 90 顆 PAM DAN、約占 PAM 群的七成，是本庫第六份「寬泛」描述。顆數本身不是新的（[[s-aso-2016-dan-cell-type-rules]] 的圖 2B 圖說已寫過「約 90 顆 PAM DAN」，兩篇同值），**新的是同時給出比例（約 70% 的 PAM 群）**。

**最核心的限制，本節其餘每一句的份量都由它決定。本篇最關鍵的那個機制主張——獎賞 DAN 壓低 PPL1——完全建立在行為讀數上。** 作者主張的因果鏈是「獎賞 DAN 被活化 → PPL1 的功能被間接抑制 → 電擊處理變差 → 果蠅不躲了」，但本篇從頭到尾沒有記錄過任何一顆 PPL1 DAN 的活動，也沒有做出「活化 PAM 的同時量 PPL1」這個實驗。本篇量到的活動只有一組：R48B04 標到的 β′2、γ4、γ5n 三群 PAM DAN 對氣味、水與糖的鈣反應（圖 6），而那一組實驗裡沒有任何光遺傳操作。延伸資料圖 9 那張模型圖裡「某些調控性上游神經元也可能抑制 PPL1 DAN」的箭頭，在本篇沒有對應的數據。

---

## 論文摘要（原文與中譯）

> Resource-seeking behaviours are ordinarily constrained by physiological needs and threats of danger, and the loss of these controls is associated with pathological reward seeking. Although dysfunction of the dopaminergic valuation system of the brain is known to contribute towards unconstrained reward seeking, the underlying reasons for this behaviour are unclear. Here we describe dopaminergic neural mechanisms that produce reward seeking despite adverse consequences in *Drosophila melanogaster*. Odours paired with optogenetic activation of a defined subset of reward-encoding dopaminergic neurons become cues that starved flies seek while neglecting food and enduring electric shock punishment. Unconstrained seeking of reward is not observed after learning with sugar or synthetic engagement of other dopaminergic neuron populations. Antagonism between reward-encoding and punishment-encoding dopaminergic neurons accounts for the perseverance of reward seeking despite punishment, whereas synthetic engagement of the reward-encoding dopaminergic neurons also impairs the ordinary need-dependent dopaminergic valuation of available food. Connectome analyses reveal that the population of reward-encoding dopaminergic neurons receives highly heterogeneous input, consistent with parallel representation of diverse rewards, and recordings demonstrate state-specific gating and satiety-related signals. We propose that a similar dopaminergic valuation system dysfunction is likely to contribute to maladaptive seeking of rewards by mammals.

（*Nature* 的摘要不分段，照原樣一段。）

**中譯**（本節為忠實翻譯，非自撰內容）：

> 資源追求行為通常受到生理需求與危險威脅的約束，而失去這些約束與病態的獎賞追求有關。雖然已知腦中多巴胺評價系統的功能失調會促成不受約束的獎賞追求，這種行為背後的原因仍不清楚。在此我們描述在黑腹果蠅（*Drosophila melanogaster*）身上製造出「不顧不良後果的獎賞追求」的多巴胺神經機制。與光遺傳活化一群特定的獎賞編碼多巴胺神經元配對過的氣味，會成為飢餓果蠅願意忽略食物、忍受電擊懲罰也要追求的線索。以糖學習、或以人工方式驅動其他多巴胺神經元族群，都不會出現這種不受約束的獎賞追求。獎賞編碼與懲罰編碼多巴胺神經元之間的拮抗，可以解釋為何獎賞追求在懲罰之下仍然持續；而人工驅動獎賞編碼多巴胺神經元，也會損害平常依需求而定的、對現成食物的多巴胺評價。連結體分析顯示，獎賞編碼多巴胺神經元族群接收高度異質的輸入，與多種獎賞的平行表徵相符；電生理紀錄則顯示有狀態專一的閘控與飽足相關的訊號。我們認為，類似的多巴胺評價系統失調很可能也促成哺乳類對獎賞的不適應性追求。

---

## 科普文

想像一台自動販賣機，投幣口上方有一排按鈕，每個按鈕對應一種飲料。平常你按「水」，是因為你渴；按「咖啡」，是因為你睏。**哪個按鈕被按下去，取決於你現在缺什麼。** 現在假設有人把後台的線剪掉重接，讓所有按鈕同時被按住：機器會吐出全部飲料，而且它不再管你渴不渴。這篇論文做的就是這件事，只是機器換成果蠅腦中的獎賞系統。

果蠅腦裡有一塊叫**蕈狀體（mushroom body）**的構造，負責把氣味和「好事」或「壞事」連起來。送來「好事」訊號的，是一群叫 **PAM** 的多巴胺神經元；送來「壞事」訊號的，是另一群叫 **PPL1** 的多巴胺神經元。這兩群細胞並不是各自一個整體：PAM 群裡有的細胞代表糖的甜味，有的代表糖的熱量，有的代表水，有的代表求偶，有的代表「該來的懲罰沒有來」。平常一次只有其中一小撮被真正的獎賞叫醒，**而且還要看果蠅現在的狀態**——牠得先餓了，糖那一撮才會大聲地叫。

作者用的手法，是在這群細胞裡裝上一種照到紅光就會放電的蛋白（CsChrimson），然後在讓果蠅聞某個氣味的同時打開紅燈。對果蠅來說，這個氣味從此預告一件「好事」——但這件好事不對應任何真實的東西，它是一大撮代表不同獎賞的細胞被同時點亮的總和。論文把它稱為「複合獎賞」。**這就是把所有按鈕同時按住。**

結果是三件事。

**第一，電擊擋不住牠。** 一般果蠅學會「這個氣味有糖」之後，如果你在測驗時讓那個氣味的通道同時通上 90 伏特的電，牠會躲開，而且測驗時間愈長躲得愈徹底。用紅光訓練出來的果蠅不躲：不管測 15 秒、30 秒還是 60 秒，牠們在「有電的獎賞氣味」和「沒電的對照氣味」之間大約各半——而同一個品系、但沒受過訓練的另一組果蠅，是壓倒性地往沒電的那邊跑。更極端的是，就算在訓練當下一邊給光、一邊給 90 伏特甚至 120 伏特的電，果蠅照樣學成喜歡那個氣味。

**第二，飢餓也擋不住牠。** 把餓了一天的果蠅放進一個選擇：一邊是鋪著乾燥蔗糖的管子（但配的是對照氣味），另一邊是只有濾紙、沒有食物的管子（配的是紅光訓練過的氣味）。未受訓的果蠅往糖那邊跑；用糖訓練過的果蠅兩邊各半；用紅光訓練過的果蠅明顯往**沒有食物**的那一邊跑。

**第三，這種「壓不住」有一部分不是因為獎賞太香，而是因為果蠅對壞事變遲鈍了。** 作者做了一個拿掉學習的版本：把果蠅放進沒有任何氣味的管子，只給 120 秒的紅光，然後立刻測牠躲不躲電。結果是躲得比較少。沒有氣味、沒有配對、沒有記憶——光是讓這群獎賞細胞放一陣電，果蠅對電擊的天生反感就暫時變鈍了，十分鐘後還看得到，一小時後恢復。反過來，直接把 PPL1（代表壞事的那群）關掉，也會讓果蠅變得比較不躲電。**兩件事的方向一致，作者因此主張：活化獎賞細胞的效果，有一部分是間接壓住了懲罰細胞。**

到這裡為止的證據都是行為。論文的最後兩塊是在問「為什麼這群細胞被同時點亮會這麼不尋常」。

一塊是接線圖。作者在一份用電子顯微鏡重建的半邊果蠅腦（hemibrain）裡，把會送訊號給 β′2、γ4、γ5 這三格 DAN 的上游神經元全部找出來：**86 顆 DAN 的上游有 1,996 顆神經元**。平均下來，每顆 DAN 背後站著二十幾顆上游細胞，而且這些上游細胞來自腦中各處、彼此很少重疊——送給 β′2 的那一批有 40 群完全不碰 γ4 和 γ5，送給 γ5 的有 33 群只走 γ5。**用光一次把這些 DAN 全部點亮，等於把這幾十條互不相干的線路同時接通。**

另一塊是活體紀錄。作者在同一隻果蠅腦中同時看 β′2、γ4、γ5n 三處的活動：β′2 和 γ4 對氣味的反應大，γ5n 對糖的反應大；而且同樣是喝糖，餓過的果蠅反應比吃飽的大；同樣是喝水，脫水過的果蠅反應比較大。**平常，是「缺什麼」在決定哪一群 DAN 大聲說話。** 用光直接驅動它們，就繞過了這一層。

最後一段留給最容易被誤讀的一點。**這篇論文沒有做出一隻「成癮」的果蠅。** 牠只訓練一次，而且全部的測驗都在訓練後**立即**進行——這份記憶能撐多久，本篇沒有資料。唯一量過時間歷程的是「電擊變得不痛不癢」那一項（10 分鐘後仍在、1 小時後恢復）。另外，「不顧後果」是用一群果蠅在兩根管子之間的分布算出來的分數，不是跟拍每一隻。作者自己在討論裡也寫得很保守：這是在數分鐘的時間尺度上、沒有重複多次經驗的情況下，重現了小鼠訓練數天才出現的幾個表型之一部分。更要緊的是，「獎賞細胞壓住懲罰細胞」這條機制的中間那一步——懲罰細胞的活動真的被壓低了嗎——**論文沒有量，它是從行為推出來的。**

![Figure 1：Fer2 基因表現的 0273 神經元驅動「不顧電擊的獎賞追求」](../../assets/jovanoski2023-fig1.jpg)

<small>圖片出處：Jovanoski, Duquenoy, Mitchell et al. *Nature* 623:356–365 (2023)，Figure 1。© 2023 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10632144/)。</small>

> **原圖說（Figure 1）：** *Fer2*-expressing *0273* neurons drive reward seeking despite shock. **a**, Left, experimental protocol. Starved wild-type flies were trained to associate an odour (the CS+) with sucrose. t, test period. Right, learned CS+ approach can be competed with in a time-dependent manner by presenting the CS+ with 90 V shock (*n* = 16). Groups on the far left and far right show 60 s tests of sucrose-trained flies without electrified CS+ and 60 s shock avoidance of mock-trained flies, respectively. **b**, Top left, schematic of DANs labelled by *0273-GAL4* (other labelled neurons are not shown) that project from the PAM cluster to horizontal lobe mushroom body compartments. Bottom left, experimental protocol. Right, starved transgenic flies trained with CsChr activation of *0273* neurons do not show a time-dependent increase in CS+/90 V avoidance (*n* = 12). **c**, Left, experimental protocol. US, unconditioned stimulus. Right, starved flies trained with *0273*-neuron activation approach reward-predicting CS+ despite 90 V shock. Mock-trained and sucrose-trained flies exhibit shock avoidance (*n* = 10). Different letters above bars in **a**–**c** indicate groups that are significantly different from each other (*P* < 0.05; one-way ANOVA then Tukey's honestly significant difference (HSD)). Data are mean ± s.e.m.; dots are individual data points that correspond to independent behavioural experiments. Exact statistical values and comparisons are presented in Supplementary Information. **d**, UMAP projections of scRNA-seq data show that neuron-driven *CsChr* expression (left) overlaps with *Fer2* expression (right). **e**, Top left, *CsChr*-positive cells express *Fer2* in both biological replicates (Rep 1 and Rep 2) whereas *Fer2* expression is almost absent in the rest of the brain. Right, *CsChr*-expressing cells co-express marker genes for cholinergic (63.1% of all cells), GABAergic (18.4%), dopaminergic (16.7%) or glutamatergic (1.8%) neurons.

**圖說中譯：** 表現 *Fer2* 的 *0273* 神經元驅動不顧電擊的獎賞追求。(a) 左：實驗協定。飢餓的野生型果蠅受訓把一個氣味（CS+）與蔗糖連起來。t：測驗時段。右：把 CS+ 與 90 V 電擊一起呈現，可以隨時間逐步壓過學到的 CS+ 趨近（n ＝ 16）。最左與最右兩組分別是：受糖訓練但測驗時 CS+ 不通電的 60 秒測驗，以及假訓練果蠅的 60 秒電擊迴避。(b) 左上：*0273-GAL4* 標到的 DAN 示意圖（其他被標到的神經元未畫出），它們從 PAM 群投射到蕈狀體水平葉的各區室。左下：實驗協定。右：以 CsChr 活化 *0273* 神經元受訓的飢餓轉基因果蠅，CS+／90 V 的迴避不隨時間增加（n ＝ 12）。(c) 左：實驗協定。US：非條件刺激。右：以 *0273* 神經元活化受訓的飢餓果蠅，即使有 90 V 電擊仍趨近預告獎賞的 CS+。假訓練與糖訓練的果蠅則表現電擊迴避（n ＝ 10）。(a)–(c) 柱上不同字母表示彼此有顯著差異的組（P < 0.05；單因子 ANOVA 後 Tukey HSD）。資料為平均 ± SEM；點是個別資料點，對應獨立的行為實驗。精確的統計值與比較見 Supplementary Information。(d) 單細胞 RNA 定序資料的 UMAP 投影顯示，由神經元驅動的 *CsChr* 表現（左）與 *Fer2* 表現（右）重疊。(e) 左上：兩個生物重複（Rep 1、Rep 2）中 *CsChr* 陽性細胞都表現 *Fer2*，而腦中其餘部分幾乎沒有 *Fer2* 表現。右：表現 *CsChr* 的細胞共同表現膽鹼性（占全部細胞 63.1%）、GABA 性（18.4%）、多巴胺性（16.7%）或麩胺酸性（1.8%）神經元的標記基因。

**解讀：**

- **a 與 b 要並排看，而且要看的是「斜率」不是「高度」。** a 的野生型隨測驗時間拉長愈躲愈徹底（15 秒約 −0.06、30 秒約 −0.21、60 秒約 −0.40，※ 從圖判讀），b 的光訓練果蠅三個時間點全部壓在 0 附近（a、ab、ab、b 四組字母只分出微弱差異）。**論文的論證不是「光訓練的果蠅更喜歡那個氣味」，而是「時間拉長也換不到迴避」**——電擊累積的證據對牠不起作用。
- **b 最右邊那根 −0.55 的柱子是整張圖的錨**（圖 1b 的假訓練對照；圖 1c 同為假訓練、但測驗協定不同，值是 −0.61）**。** 它是同一個基因型、同樣通電、只差沒受過光訓練的果蠅。沒有它，「PI ≈ 0」可以被讀成「這個基因型本來就不怕電」。有了它，PI ≈ 0 才能被讀成「一半的果蠅往有電那邊走」。
- **「around 50% of flies」是從 PI 推出來的，不是數出來的。** PI ＝（CS+ 管的隻數 − CS− 管的隻數）／總數，PI ＝ 0 等於兩管各半。論文在正文用了「約 50% 的果蠅趨近」這個說法，它是這個分數的改寫，不是個別追蹤的結果——最接近個別層級的是延伸資料圖 4d（把第一次測驗後進了哪一管的果蠅分開再測一次），**但那張圖的圖說自己註明「重測 CS− 組裡不是每隻果蠅都一定在第一次測驗中經歷過 CS+，反之亦然」**，所以分組並不純，讀數仍是群體 PI。
- **d、e 回答的是一個品系的乾淨程度，而答案不太好看。** *0273-GAL4* 標到的細胞裡只有 **16.7%** 是多巴胺神經元，63.1% 是膽鹼性的。論文用 GAL80 一一把其他傳遞物質的細胞扣掉（延伸資料圖 2a），發現扣掉膽鹼性或麩胺酸性細胞反而讓記憶**變強**，扣掉多巴胺性細胞才讓記憶變弱。**所以這張圖的作用是劃定責任範圍，不是展示專一性。**
- **a 的最左邊一組（受糖訓練、不通電）PI 約 +0.21，而 c 的光訓練組約 +0.18。** 兩者看起來差不多，但 a 那一組測的是沒有電擊的乾淨偏好，c 那一組是**在通電情況下**的偏好。※ 推論：光訓練記憶的「未通電偏好」比糖訓練高（圖 2e 的 0273 組在沒有電擊時約 +0.37），但這兩組來自不同圖、不同批次，本頁不把它當成量化比較。

---

## 專業文

### 本頁用語

- **PAM、PPL1：** 兩群多巴胺神經元。PAM（protocerebral anterior medial，前腦前內側）群約 130 顆，多半傳遞獎賞，支配蕈狀體的水平葉；PPL1（protocerebral posterior lateral 1）群只有幾顆，多半傳遞懲罰，支配垂直葉與 γ1、γ2（見 [[e-dopaminergic-neuron]]）。
- **區室（compartment）：** 蕈狀體沿葉的長度切成一格一格，每格由一型 DAN 支配、一型 MBON 讀取（[[c-mb-compartment]]）。本篇的主角是 β′2、γ4、γ5 三格；γ5n 是 γ5 格裡一個形態較窄的次群（論文寫作 'γ5 narrow'）。
- **CS+／CS−、US：** 訓練時配了糖或光的氣味（CS+）、沒有配的對照氣味（CS−），以及非條件刺激（US，本篇是糖、電擊或紅光）。
- **PI：本篇同一個代號用在三種不同的二選一上**（[[c-performance-index]]），範圍都是 −1 到 +1，看圖時一定要先問「哪兩管在比」：
  - **記憶版**（圖 1、2、4a、4b）＝（進 CS+ 管 − 進 CS− 管）÷ 總隻數。正值＝偏向配過糖或光的那個氣味。一個資料點是兩種氣味互當 CS+ 的兩組平均。
  - **電擊偏好版**（圖 3d、3e）＝（進**通電**管 − 進不通電管）÷ 總隻數。**負值＝躲開通電的那一管**，愈負躲得愈徹底。一次實驗就是一個資料點，只在組間交替哪一管通電。
  - **蔗糖偏好版**（圖 4c）＝（進**糖**管 − 進空白管）÷ 總隻數。正值＝往糖那邊。同樣一次實驗一個資料點。
- **驅動品系與 GAL80：** GAL4 驅動品系決定外加基因在哪些細胞表現；GAL80 是 GAL4 的抑制蛋白，用某個片段驅動 GAL80，就等於從 GAL4 的樣式裡**扣掉**那個片段標到的細胞（[[e-split-gal4]]）。本篇的 β′2&γ4 就是這樣減出來的：R48B04-GAL4 減去 R15A04-GAL80。
- **CsChrimson（CsChr）與 GtACR1：** 前者照紅光讓神經元放電（[[e-cschrimson]]），後者照綠光讓神經元被抑制（氯離子通道）。
- **GCaMP6f 與 tdTomato：** 遇鈣變亮的螢光蛋白（[[e-gcamp]]）與不隨活動改變的紅色參考蛋白；兩者相除可以扣掉樣本移動造成的假訊號，本篇的讀數因此寫成 ΔR/R₀ 而不是 ΔF/F₀。
- **hemibrain 與 PAM01–PAM15：** hemibrain 是以電子顯微鏡重建的成蟲半腦連結體（[[e-hemibrain]]），本篇用 v1.2.1。它把 PAM 群的 DAN 依形態編成 PAM01–PAM15 等型別號，每一型支配特定區室：本篇用到的是 PAM02／PAM05／PAM06（β′2）、PAM08（γ4）、PAM07（γ4<γ1γ2）、PAM01（γ5）、PAM15（γ5β′2a）。`γ4<γ1γ2` 這種寫法表示同一型細胞跨兩格——樹突在 γ4、軸突伸到 γ1 與 γ2。
- **USN（upstream neuron）：** 本篇對「送訊號給某顆 DAN 的上游神經元」的稱呼。
- **標記：** ※ 推論＝本庫推得、原文沒明說；？待查＝要靠本庫沒有的資料才能確認；「從圖判讀」＝本頁從圖上估讀的值（誤差約 ±0.05 PI 單位或 ±0.2 ΔR/R₀）。

### 一、概述

**主要問題。** 不顧後果的獎賞追求，是從哪裡來的？具體地說：是因為預期的獎賞價值太高（所以壓過了懲罰與需求），還是因為獎賞訊號本身把處理懲罰與需求的機制弄壞了？

**重要性。** 這個問題在哺乳類身上很難拆。齧齒類的腹側被蓋區（VTA）DAN 自我刺激實驗早就顯示動物會在被懲罰的情況下繼續自我刺激，但 VTA 的 DAN 異質性高、難以分群記錄與操作，所以「哪一群細胞、透過哪一條路」一直沒有答案。果蠅的多巴胺系統數量小、可以逐型操作，而且已知 PAM 群裡不同的次群分別代表甜味、營養、水、求偶、安全等不同獎賞。

**發表當時的領域現狀（2023）。** 三條線剛好交會。第一，PAM 群的異質性已被連結體與功能研究拆開（Li et al. 2020，即本庫 [[s-li-2020-mb-connectome]]；Otto et al. 2020，本篇作者之一）。第二，獎賞與懲罰 DAN 的拮抗已有多個例子（Felsenberg et al. 2017／2018，即本庫 [[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]；Jacob & Waddell 2020）。第三，需求狀態對記憶表現的閘控也已建立（Krashes et al. 2009；Senapati et al. 2019；Lin et al. 2014 的水記憶）。本篇把三條線放在同一個行為競爭的框架裡。另有一個直接的前例：Kaun et al. 2011 顯示以酒精當獎賞的果蠅會忍受電擊去追那個氣味——本篇在結果節的第一段就引了它（Kaun et al., *Nat Neurosci* 14:612–619, 2011），所以**「果蠅會為了獎賞忍受電擊」不是本篇首次報告的現象**；本篇的新意在於用光遺傳把造成這件事的細胞群縮到 β′2 與 γ4。

### 二、方法

```mermaid
flowchart TD
    A["果蠅：混合性別 F1，4–12 日齡<br/>每組約 100 隻；黑暗中餵 1 mM all-trans-retinal 3 天"] --> B["狀態處理<br/>飢餓 20–26 h（1% 洋菜 agar 濾紙）<br/>脫水 4–6 h（乾燥劑 Drierite ＋ 乾糖紙）<br/>飽足：自由取食與水"]
    B --> C["訓練（T 迷宮管內）<br/>CS− 2 min → 清淨空氣 30 s → CS+ 2 min ＋ US"]
    C --> D["US 三選一<br/>糖：飽和蔗糖液 ~400 g/l 烘乾於濾紙<br/>紅光：630 nm、500 Hz、1 ms 脈衝、1.25 V<br/>綠光（抑制用）：530 nm 連續"]
    D --> E["測驗（T 迷宮，黑暗）<br/>CS+ 管通 90 V、1.5 s、0.2 Hz<br/>對 CS− 管；時長 15／30／60 s"]
    D --> F["測驗（白光）<br/>CS− 管鋪乾糖紙 vs CS+ 管鋪空白濾紙<br/>120 s"]
    D --> G["無氣味版：只給 120 s 紅光<br/>→ 立即測天真電擊迴避（60 s）或蔗糖趨近（120 s）"]
    E --> H["PI ＝（CS+ 隻數 − CS− 隻數）／總數<br/>兩種氣味互換再平均（圖 3d、3e、4c 除外）"]
    F --> H
    G --> H
    A --> I["單細胞轉錄體：32 顆中央腦<br/>10x Chromium v3，HiSeq4000<br/>11,502 顆細胞、平均 5,673 UMI"]
    A --> J["雙光子鈣成像：R48B04-GAL4<br/>GCaMP6f ＋ myr::tdTomato<br/>40× 0.8 NA 水鏡、910 nm、256×256 @ 5.74 Hz"]
    K["hemibrain v1.2.1（另一隻雌蠅的半腦）<br/>NAVis 1.3.0、natverse、Cytoscape 3.9.1"] --> L["β′2／γ4／γ5 共 86 顆 DAN 的上游<br/>排除 KC、其他 PAM、PPL、APL、DPM 與 3 型 MBON"]
```

**行為。** 訓練一律是單一回合：先給 CS− 2 分鐘，30 秒清淨空氣，再給 CS+ 2 分鐘並配上 US。氣味是 4-甲基環己醇（MCH，10 µl）與 3-辛醇（OCT，7 µl）稀釋於 8 ml 礦物油（約 1:1000）；圖 3c 第一輪訓練改用乙酸異戊酯（10 µl）與丁酸乙酯（7.5 µl），這樣第二輪的嫌惡訓練才能用全新的一對氣味。電擊一律 90 V（延伸資料圖 1d 另有 120 V）、每下 1.5 秒、0.2 Hz；圖 3c 的嫌惡訓練是 1 分鐘內 12 下。紅光由三顆 630 nm LED（700 mA、最大 3 W）提供，以脈衝產生器控制成 500 Hz、1 ms 脈衝。所有實驗在 23 °C、相對濕度 55–65% 下進行。

**狀態處理的參數（在方法節，正文沒有）。** 飢餓：20–26 小時，25 ml 管底放 2 cm × 3 cm 的 1% 洋菜（agar）濾紙（有水無食物），22 °C。脫水：4–6 小時，管底是乾燥劑 Drierite 加棉花，果蠅身邊放一張乾糖紙（有食物無水），整管再放進同樣放了乾燥劑的密封盒。飽足：管底放 1% 玉米粉洋菜食物，22 °C。**三種狀態的處理時間長度不同（20–26 h 對 4–6 h），本篇沒有討論這一點。**

**鈣成像。** 果蠅在冰上麻醉 10 秒內，以蠟固定胸、腳、眼，口器、下顎鬚與觸角不封。後頭殼在無糖 HL3 樣鹽液中打開，腦上覆蓋 15 µl 含 1% 洋菜膠（agarose）的鹽液。影像以 ScanImage 3.8 取得。餵食台送出 15–20 µl 的液滴，糖為 1 M 蔗糖，液滴加 0.4% 亮藍或紅色胭脂紅染料；**成像後以照片確認染料進了消化道，沒有進食的果蠅被剔除**。ΔR/R₀ 的 R₀ 取刺激前 5 秒（圖 6d 取 10 秒）的平均；峰值定義為刺激開始後 0–20 秒內 ΔR/R₀ 的最大值。

**連結體。** 上游神經元定義為對 β′2（PAM02、PAM05、PAM06）、γ4（PAM08）、γ4<γ1γ2（PAM07）、γ5（PAM01）、γ5β′2a（PAM15）有樹突輸入的神經元，**排除** Kenyon 細胞、其他 PAM、PPL、APL、DPM 以及三型在蕈狀體內提供軸突對軸突輸入的 MBON（MBON05 γ4>γ1γ2、MBON11 γ1pedc>α/β、MBON09 γ3β′1）。上游神經元依 neuPrint 的型別分群，SEZ 相關的神經元另外依形態分群（曼哈頓距離、平均連結法）。網路圖的 0.4% 門檻是在 0.1–5%、每 0.1% 一格掃過之後，以輪廓法（NbClust 3.0.1）選出能重現已知 DAN 次型分群的值。

**統計。** 行為與共軛焦資料用雙尾未配對 t 檢定、單因子 ANOVA 後 Tukey HSD，或雙因子 ANOVA 後 Šidák 校正。圖 6d 的峰值用重複量數 ANOVA。**圖 6g 的平均差異曲線是逐格（frame）做未配對 t 檢定、不校正多重比較**，95% 信賴區間不含 0 的格子標上加號。

### 三、結果

#### 3.1 用光寫下的獎賞記憶，電擊壓不下去（圖 1）

野生型果蠅以糖訓練後，若測驗時 CS+ 管通 90 V，迴避隨測驗時間遞增（15 → 30 → 60 秒，n ＝ 16），60 秒時 PI 約 −0.40（※ 從圖判讀）。換成以 CsChrimson 活化 *0273-GAL4* 神經元訓練，三個時間點的 PI 全部落在 0 附近（n ＝ 12），而同基因型的假訓練對照在 60 秒時 PI 約 −0.55。直接比較三種 US（n ＝ 10）：假訓練 ≈ −0.61、糖訓練 ≈ −0.47、紅光訓練 ≈ +0.18。**「用真糖訓練不會造成這件事」是本篇最重要的對照**，它把現象定位在「人工同時驅動一大群 DAN」，而不是「欲求記憶本身很強」。

延伸資料圖 1 補了三個邊界條件：訓練當下同時給 90 V（n ＝ 10, 10, 11）或 120 V（n ＝ 8）電擊，仍然學成趨近；把 CS+ 與 CS− 的先後順序對調（n ＝ 10, 10, 12），結果相同。

#### 3.2 *0273-GAL4* 標到什麼（圖 1d、1e 與延伸資料圖 2）

*0273-GAL4* 是插在 *Fer2* 基因裡的 PBac{IT.GAL4} 元件；*Fer2* 編碼一個 bHLH 轉錄因子，是 PAM 與 PAL 群 DAN 發育所需。單細胞定序（32 顆中央腦、兩個生物重複、11,502 顆細胞、平均每顆 5,673 個 UMI、至少出現在 10 顆細胞的基因共 9,935 個）顯示 CsChr 的表現與 *Fer2* 高度重合，但表現 CsChr 的細胞裡只有約 **16.7%** 是 DAN（以 *Vmat* 與 *DAT* 判定），**63.1%** 是膽鹼性、**18.4%** 是 GABA 性、**1.8%** 是麩胺酸性。

以 GAL80 逐類扣除（延伸資料圖 2a）：扣掉膽鹼性（Cha-GAL80，n ＝ 16）或麩胺酸性（VGlut-GAL80，n ＝ 16）細胞，**記憶反而變強**；扣掉 GABA 性（GAD1-GAL80，n ＝ 8）沒有影響；扣掉一部分 DAN（TH-GAL80）則記憶變弱，不顧電擊的追求也變弱（延伸資料圖 2c）。作者因此主張責任在 DAN，而同時被標到的膽鹼性與麩胺酸性神經元其實在**限制**這份記憶。

#### 3.3 把範圍縮到 β′2 與 γ4（圖 2）

逐一比較三種 GAL80 對 *0273-GAL4* 的扣除效果（每半腦的 PAM 細胞體計數，n ＝ 6, 8, 8, 8）：

| 基因型 | 每半腦 PAM 細胞體 | 相對 *0273-GAL4* 扣掉 |
|---|---|---|
| *0273-GAL4* | 約 135（正文寫「around 130」） | — |
| ＋ R15A04-GAL80 | 約 84 | 約 51 |
| ＋ R48B04-GAL80 | 約 45 | 約 90 |
| ＋ R58E02-GAL80 | 約 30 | 約 105 |

> 細胞數依圖 2b 判讀，扣除量為本庫相減。正文只給了 130、84、45、30 四個值。

行為上（圖 2c，n ＝ 16）：**扣得最多的 R58E02-GAL80 並不是效果最大的**，把獎賞追求扳回最多的是 R48B04-GAL80（PI 約 −0.17），R58E02-GAL80 次之（約 −0.07），R15A04-GAL80 沒有顯著效果。

R48B04-GAL4 標到約 55 顆 PAM DAN（另有約 12 顆 TH 陰性的神經元），涵蓋支配 β′2 與 γ4 的多數 DAN，以及 γ5 的一個次群 γ5n；R15A04-GAL80 可以把 R48B04-GAL4 裡的 γ5n 扣掉而不動 β′2 與 γ4。兩者合用得到的組合，本篇稱為 **β′2&γ4 DAN**。以它訓練（圖 2d，n ＝ 12）得到與 *0273* 相同的結果：15／30／60 秒都不躲電；只帶 R15A04-GAL80 的對照則逐步躲開。飽足的果蠅也一樣，而且撐滿 120 秒（延伸資料圖 2g，n ＝ 8）。直接比較 *0273* 與 β′2&γ4（圖 2e，n ＝ 11, 10, 10, 10, 10, 11；雙因子 ANOVA 處理主效應 F(2,56) ＝ 262.1，P < 0.0001）：未通電的 CS+ 趨近（約 +0.37 對 +0.35）、通電下的趨近（約 +0.17 對 +0.13）、假訓練的電擊迴避（約 −0.65 對 −0.60）三項都相當。

**更窄的品系都不行。** MB056B（β′2m、β′2p）、MB109B（β′2、γ5）、MB312C（γ4，標到已知 31 顆 γ4 DAN 中的 13 顆）、VT006202（全部 γ5）各自訓練都做不出可偵測的獎賞記憶（延伸資料圖 4a）；MB042B 與 MB316B 只造出微弱、而且擋不住電擊的記憶（延伸資料圖 4b、4c）。作者因此提出：β′2 與 γ4 必須**一起、而且數量足夠**才行。

**記憶很難抹掉。** 第一次測驗後把進了通電 CS+ 管與沒進的果蠅分開再測一次，兩邊都有約一半繼續趨近通電的 CS+（延伸資料圖 4d，n ＝ 10）；先用光寫下記憶、再把同一個氣味配電擊訓練一次，果蠅仍然趨近（延伸資料圖 4e，n ＝ 12）。

#### 3.4 獎賞 DAN 與懲罰 DAN 的拮抗（圖 3）

**抑制獎賞 DAN 會寫下嫌惡記憶。** 以 GtACR1 在 CS+ 期間連續綠光抑制 *0273* 神經元，果蠅學會躲開 CS+（PI 約 −0.55；n ＝ 16, 11, 14, 11, 12）；抑制 β′2&γ4 也會，但較弱（約 −0.20）。

**這份嫌惡記憶需要 PPL1 有輸出。** 同時抑制 *0273* 神經元與 TH-GAL4 標到的 PPL1 DAN，前者單獨造成的嫌惡記憶大致被消除（原文用字是 largely abrogates；圖 3b 的四根柱約為 +0.06／−0.44／−0.07／−0.17，字母 a／b／ac／c，**雙重抑制組與對照組字母不同，也就是仍殘留顯著的嫌惡**）；只抑制 TH 神經元則什麼也沒學到（圖 3b，n ＝ 18, 21, 21, 16）。作者由此主張拮抗是單向的：少了獎賞訊號會被讀成壞事，而這個「壞事」要由 PPL1 送出去。

**活化獎賞 DAN 會妨礙隨後的嫌惡學習。** 先用光訓練（*0273*、R48B04 或 β′2&γ4），緊接著用另一對氣味做標準的氣味—電擊訓練，嫌惡記憶明顯變差（圖 3c，n ＝ 12；對照 PI 約 −0.47，三組約 −0.10 到 −0.20）。

**連學習都不需要。** 把果蠅放進無氣味的管子只給 120 秒紅光，立刻測天真的電擊迴避（圖 3d，n ＝ 12；雙因子 ANOVA 後 Šidák）：

| 基因型 | 不給光 | 給光 | 差 | 顯著性 |
|---|---|---|---|---|
| R15A04-GAL80（對照） | 約 −0.38 | 約 −0.48 | −0.10 | NS |
| *0273-GAL4* | 約 −0.36 | 約 −0.15 | ＋0.21 | * |
| R48B04-GAL4 | 約 −0.43 | 約 −0.10 | ＋0.33 | * |
| β′2&γ4 | 約 −0.38 | 約 −0.19 | ＋0.19 | * |

> 數值依圖 3d 判讀（誤差約 ±0.03）。**負值＝躲開通電的那一管**，所以「差」為正表示躲得比較不徹底。顯著性欄照圖上的星號。精確值在未取得的 Supplementary Information。

這個效果是暫時的：10 分鐘後仍在，1 小時後恢復（延伸資料圖 5b，n ＝ 20）；30 秒的光就足夠（延伸資料圖 5c，n ＝ 10）；活化 TH 神經元沒有這個效果，與 *0273* 同時活化也救不回來（延伸資料圖 5a，n ＝ 12）；給飢餓果蠅 120 秒蔗糖則不會（延伸資料圖 5d，n ＝ 8）。

**直接抑制 PPL1 的效果方向相同。** 以 MB504B 驅動 GtACR1 抑制 PPL1，天真電擊迴避變差（圖 3e，n ＝ 16；約 −0.41 → −0.26，對照 −0.52 → −0.44 不顯著）。作者的結論是雙重機制：人工獎賞的預期價值很高，**同時**對嫌惡的神經處理被削弱。

#### 3.5 獎賞追求壓過飢餓（圖 4）

飢餓果蠅在「鋪糖的 CS− 管」與「只有濾紙的 CS+ 管」之間選 120 秒（圖 4a，n ＝ 11, 10, 10）：假訓練偏向糖（PI 約 −0.20）、糖訓練兩邊各半（約 +0.04）、光訓練明顯偏向**沒有食物**的 CS+（約 +0.35）。β′2&γ4 也一樣（圖 4b，n ＝ 10），R48B04 亦然（延伸資料圖 6c）。對照實驗排除了兩種替代解釋：光訓練沒有造成 CS− 的迴避記憶（延伸資料圖 6d），也沒有放大同時給的糖學習（延伸資料圖 6e）。把光與糖分別配上兩個氣味訓練同一批果蠅，牠們在測驗時偏好配過光的那一個，與訓練順序無關（延伸資料圖 6f、6g）。

**為什麼糖變得不吸引人。** 同樣是無氣味、只給光的版本，之後測對乾糖紙的趨近（圖 4c，n ＝ 26, 26, 26, 26, 28, 28, 24, 24, 20, 20）：凡是涵蓋 β′2&γ4 的基因型（*0273*、R48B04、β′2&γ4），給光之後往糖那一管跑的果蠅就變少（0273 約 0.33 → 0.12、R48B04 約 0.29 → 0.05、β′2&γ4 約 0.31 → 0.12，※ 從圖判讀；**三組的落差不同，R48B04 掉得最多**）；只涵蓋 γ5 的 VT006202 沒有效果，R15A04-GAL80 對照也沒有。作者把這解讀為 β′2&γ4 同時送出「教學訊號」與一個「類似飽足的去動機訊號」。

**γ5n 是煞車。** 以 R48B04（含 γ5n）或 β′2&γ4（不含 γ5n）訓練飢餓、脫水或飽足的果蠅（延伸資料圖 6h，n ＝ 12）：β′2&γ4 在三種狀態下都寫下穩定的短期記憶，加上 γ5n 之後各狀態的趨近都變低。由於單獨活化 γ5 不產生任何記憶（延伸資料圖 4a），作者主張 γ5n 送的是輔助性的教學與飽足訊號，只有在 β′2 或 γ4 也有訊號時才看得出作用。

#### 3.6 上游的異質性（圖 5）

β′2、γ4、γ5 三格的 DAN 依 hemibrain 分型共 **86 顆**：β′2a 8、β′2m 15、β′2p 10（合 33）、γ4 26、γ4<γ1γ2 5（合 31）、γ5 19、γ5β′2a 3（合 22）。33 ＋ 31 ＋ 22 ＝ 86（本庫驗算）。送樹突輸入給它們的上游神經元共 **1,996 顆**（已排除 KC、其他 PAM、PPL、APL、DPM 與三型 MBON），其中 **1,718 顆**送給 β′2 或 γ4。上游神經元依形態分成 1–34 顆一群的集群。**接下來的數字都掛在「前 200 群」這個單位上，所以先說明它是什麼**：作者把每個集群提供給目標 DAN 的樹突輸入百分比加總，依強度排序，只取最強的前 200 群做後續分析與畫圖——換句話說，這是一份「輸入最重的兩百群」名單，不是全部。名單做了兩套，因為目標不同：一套只看 β′2 與 γ4 這四個 DAN 型別（402 顆神經元），另一套看 β′2、γ4、γ5 全部七個型別（450 顆）。兩套名單共用 163 群（339 顆），各自獨有 37 群（分別是 111 顆與 63 顆）。

連線的分工高度平行（圖 5c，門檻 0.4%）：**40 群只連 β′2、8 群只連 γ4、33 群只連 γ5；24 群同時連 β′2 與 γ4，其中 14 群也連 γ5。** 這 24 群共享的輸入裡**只有 2 群是下食道區（SEZ）的輸出神經元**，也就是送味覺訊息上來的那一類。另外，會抑制持續追氣味行為、也促進吃糖的章魚胺神經元 VPM4 連到 γ4 與 γ4<γ1γ2。

#### 3.7 狀態決定哪一群 DAN 大聲說話（圖 6）

以 R48B04-GAL4 同時表現 GCaMP6f 與 tdTomato，在同一個成像平面上分別圈出 β′2、γ4、γ5n 三個區域（n ＝ 14 隻）。飽足果蠅交替聞 MCH 與 OCT 各 4 次（每次 10 秒、間隔 20 秒）；飢餓果蠅餵 1 M 蔗糖 4 次（每次 20 秒、間隔 160 秒）。第一次反應的峰值（圖 6d）：

| 刺激 | β′2 | γ4 | γ5n |
|---|---|---|---|
| MCH | 約 3.0 | 約 2.5 | 約 0.8 |
| OCT | 約 2.1 | 約 2.0 | 約 0.45 |
| 蔗糖 | 約 1.2 | 約 1.15 | 約 3.5 |

> ΔR/R₀，※ 從圖 6d 判讀（誤差約 ±0.2），與圖 6e 每一欄的第一個點相符（同一批資料的兩種畫法）。同一列裡字母不同者顯著有別（P < 0.05）：三種刺激都是兩個 a 一個 b，**但方向相反**——兩種氣味的 b 是最低的 γ5n，蔗糖的 b 是最高的 γ5n。

β′2 與 γ4 對氣味反應大、γ5n 對糖反應大；β′2 與 γ4 在糖撤走的那一刻有明顯的第二個小峰（off-response，指刺激**結束**時出現的反應），γ5n 的糖反應則延續到糖撤走之後，而且隨重複呈現逐次變小（圖 6e：γ5n 由約 3.5 降到約 1.0，β′2 與 γ4 由約 1.2 降到約 0.9）。

狀態實驗把水與糖拆開（每個「狀態 × 刺激」組 24 隻；延伸資料圖 10 寫每狀態 48 隻、三狀態合計 144 隻，三個數字相符）：飢餓、脫水或飽足的果蠅先得到 5 秒的水或 5 秒的 1 M 蔗糖（「初次水」或「初次糖」），10 分鐘後，拿到水的那一組再得到 5 秒蔗糖（「水後糖」）。三種狀態下，水與糖都在三群 DAN 引起高於基線的反應。以飽足組為基準做平均差異曲線（圖 6g）：

- **飢餓**提高三群對「初次糖」與「水後糖」的反應，對「初次水」沒有。
- **脫水**提高 γ5n 對「初次水」的反應，提高 γ4 與 γ5n 對「初次糖」的反應，對「水後糖」在任何一群都沒有。

延伸資料圖 10 確認狀態不影響基線螢光（狀態主效應 F(2,141) ＝ 0.2188，p ＝ 0.8038），但三個區域彼此的基線本來就不同（F(2,282) ＝ 29.23，p < 0.0001）。

### 四、討論

**作者的主張一：這是「複合獎賞」造成的。** 由於 β′2、γ4、γ5 的上游高度平行、彼此少有重疊，同時活化它們等於把多種獎賞的價值疊在一起送出去。**評價：** 連結體那一塊支持「輸入是異質的」，但「同時活化＝多種獎賞相加」是從解剖推到功能的一步，本篇沒有測。真正接近檢驗的是另一組對照：更窄的 split-GAL4 都做不出這個表型（延伸資料圖 4a）。不過那組實驗同時相容於另一個解釋——**需要的細胞根本不在那幾條品系裡**，而不是「數量不夠」。

**作者的主張二：獎賞 DAN 的活化間接抑制了 PPL1。** 證據有三：抑制獎賞 DAN 造成的嫌惡記憶需要 PPL1 輸出（圖 3b）；活化獎賞 DAN 削弱天真電擊迴避（圖 3d）；直接抑制 PPL1 也削弱天真電擊迴避（圖 3e）。**評價：這是本篇最弱的一環，因為中間那一步沒有被量。** 三項證據都是行為，方向一致但不排除平行路徑（例如獎賞 DAN 的活化改變了果蠅的整體運動或對刺激的反應性）。延伸資料圖 5d 的對照（給糖不會削弱電擊迴避）排除了「吃到好東西就會變遲鈍」這個最素樸的替代解釋，但沒有排除光遺傳活化本身的非專一後果——雖然 R15A04-GAL80 對照組同樣照了光而沒有效果，這一點相當有力。

**作者的主張三：平常由狀態閘控，被人工活化時繞過。** 圖 6 顯示飢餓與脫水各自調高特定次群對相應資源的反應。**評價：** 這一組是本篇量測最紮實的部分（同一隻果蠅、三個區域同時、有基線對照）。但「繞過」是推論：本篇沒有在光遺傳活化期間量過這些 DAN 的活動，也沒有比較「光驅動的放電量」與「真糖驅動的放電量」。

**與哺乳類的類比。** 作者明確寫出尺度差異：小鼠要訓練數天、累積大量經驗，果蠅是數分鐘、單一回合。本篇的措辭是「重現了部分類似強迫性行為的表型」，不是「果蠅成癮了」。

### 五、問題與限制

**1. 核心機制的中間步驟沒有被量。** 「獎賞 DAN 活化 → PPL1 功能下降」這一步全部來自行為推論；本篇沒有任何一次記錄 PPL1 的活動。延伸資料圖 9 的模型圖畫了「調控性上游神經元也可能抑制 PPL1」的箭頭，那是假說，不是資料。

**2. 驅動品系都不乾淨，而且不乾淨的方式不同。** *0273-GAL4* 只有 16.7% 的細胞是 DAN；R48B04-GAL4 另標約 12 顆 TH 陰性神經元，而且在腦以外也有表現。作者用 tsh-GAL80（*teashirt* 的調控片段驅動的 GAL80，作用是把腹神經索——果蠅相當於脊髓的那條神經索——裡的表現扣掉）排除了腹神經索的貢獻，但自己寫「無法完全排除腦中其他神經元的可能貢獻」。

**3. 「β′2&γ4」這個組合從來沒有被數過。** 圖 2b 數的是三種 GAL80 對 *0273-GAL4* 的扣除，不是對 R48B04-GAL4 的；延伸資料圖 3d、3e 只給影像（β′2 與 γ4 有、γ5 沒有），沒有計數。所以本篇最關鍵的那個基因型究竟活化了幾顆 DAN：`？待查`。

**4. 行為讀數是群體分布，不是個體。** 延伸資料圖 4d 把第一次選擇後的果蠅分開再測，是全篇最接近個體的一組，但圖說自己註明兩個重測組並不保證都經歷過對應的第一次選擇，所以它仍不是個別追蹤；「約 50% 的果蠅趨近通電的 CS+」是 PI ≈ 0 的改寫。本篇也沒有量移動速度或活動量，所以「光活化之後果蠅只是變鈍／變慢」這個可能性沒有被直接排除。

**5. 「飽足訊號」是解讀，不是量測。** 圖 4c 顯示活化之後往糖那一管的果蠅變少，論文把它命名為「類似飽足的去動機訊號」。**行為實驗（圖 4c）裡**沒有量任何進食指標（沒有 PER、沒有取食量、沒有體重），所以「飽足」這個詞是從行為選擇反推的。鈣成像那一組有確認「有沒有吃到」（液滴加染料，成像後拍照確認染料進入消化道，沒吃到的果蠅被剔除）與進食的起訖時刻（CCD 15 Hz 錄影），但同樣沒有量食量。

**6. 連結體與行為不是同一隻果蠅，也不是同一性別。** hemibrain 是一隻雌蠅的半腦，行為用的是混合性別的群體。連結體那一塊沒有任何功能驗證：1,996 顆上游神經元中沒有一顆被活化或抑制過。

**7. 圖 6g 的顯著性判準沒有定義最短長度。** 逐格做未配對 t 檢定、不校正多重比較，一格就是約 0.17 秒。**所以「某個狀態調高了某一群的反應」這個結論，取決於要幾個連續的格子才算數，而論文沒有訂這個規則。** 看圖可知差別很大：γ5n 對「初次糖」的飢餓列是一長條連續的加號，而 β′2 的脫水列只有兩三個散落的加號——後者若要算「有效果」，與正文「脫水只提高 γ4 與 γ5n」的敘述就不一致。

**8. 三種狀態的處理長度差到五倍（飢餓 20–26 小時 vs 脫水 4–6 小時）。** 兩者造成的全身生理差異不只在「缺水」與「缺食」這一個維度上，本篇沒有討論。

**9.（本頁稽核）細胞數對不上：GAL80 扣掉的遠多於同一片段的 GAL4 標到的。** R48B04-GAL4 標到約 55 顆 PAM DAN，但 R48B04-GAL80 從 *0273-GAL4* 的約 135 顆裡扣掉了約 90 顆（圖 2b，本庫相減）。R58E02 那一組則接近：GAL4 標到約 90 顆，GAL80 扣掉約 105 顆。**本篇自己在別處寫過「GAL80 不一定忠實重現同一片段 GAL4 的表現樣式」（引 Chen et al. 2019），但沒有把這句話與圖 2b 的數字並列。** ※ 推論：R48B04-GAL80 的作用範圍比 R48B04-GAL4 寬，所以圖 2c 裡「扣掉 R48B04 的細胞使獎賞追求消失」這一項，不能直接等同於「R48B04-GAL4 標到的那 55 顆是必要的」——後者要靠圖 2d 的正向實驗（用 R48B04-GAL4 訓練確實做出同樣的表型）才站得住。兩個實驗合起來仍然支持作者的結論，但這條推論鏈比論文呈現的鬆。

**10.（本頁稽核）兩個比較本篇沒有做，而它們會改變解讀的方向。** 其一：圖 3d 的 R48B04 組，光活化把電擊迴避從約 −0.43 拉到約 −0.10（削弱約 0.33 個偏好指數單位），而圖 3e 直接抑制 PPL1 只從約 −0.41 拉到約 −0.26（約 0.15）。**最強的那一組是直接抑制 PPL1 的兩倍**，另外兩組（0273 約 0.21、β′2&γ4 約 0.19）則與 0.15 接近（※ 本庫計算，四組來自兩張圖、基因型與對照都不同，只能當觀察）。若 R48B04 那一組的差距是真的，「效果由 PPL1 中介」就需要補充說明（例如 MB504B 的抑制不完全，或還有別的路）。其二：本篇量了 β′2、γ4、γ5n 對氣味與糖的反應，也量了光訓練的行為，但**沒有量光活化在這些 DAN 上造成多大的鈣反應**，所以「人工訊號比真糖大」這個直覺始終沒有數字。

**11.（本頁稽核）論文自身有四處不一致，不影響結論，但會絆住讀者。** 都已登記在 [[syn-contradictions]] 的「單篇自身不一致」一節（這一類不需要裁決，因為沒有兩個來源要選）：

- **方法節有一整段標題寫「For Fig. 4d」，但圖 4 只有 a–c 三格。** 那一段描述的實驗（無氣味給光後測蔗糖趨近）在正文與圖說裡都是圖 4c。本頁一律寫 4c。
- **正文寫「(Figs. 1b and 2f)」，但圖 2 只有 a–e 五格。** 依內容應為圖 2d。
- **延伸資料圖 5d 的圖說印出「p > 0.05; two-way ANOVA; main effect of treatment: F(1,28) = 104.9, p = 0.66」。** F 值這麼大不可能對應 p ＝ 0.66；而**同一個 104.9 也印在延伸資料圖 6h 的「F(2,99) = 104.9, p < 0.0001」**，自由度不同卻同值，看起來是複製貼上留下的。延伸資料圖 5d 的結論（給糖不會削弱電擊迴避）本身不受影響，因為那是陰性結果。
- **狀態調控的總結句與它前一段對不上。** 前一段寫「飢餓提高**三型** DAN 對初次糖與水後糖的反應」，總結句卻寫成「β′2 專由飢餓調控、γ4 由脫水調控、γ5n 兩者皆是」，把 γ4 的飢餓效果漏掉了。

### 六、未來

**論文自陳的方向。** 研究 DAN 功能失調如何導致對特定獎賞（酒精、糖）的長期不受約束追求；個體之間的易感性差異。

**本庫關注的後續。** 這篇留下的開口，庫內有三處可以接手。第一，PPL1 那一側的量測：[[s-huang-2024-dopamine-memory-dynamics]] 已經有在活果蠅上逐型量 PPL1 放電的方法（電壓成像），把它套在本篇的光活化協定上，就能把第 1 條限制補掉。第二，γ4 那一格的 KC→MBON 可塑性：[[s-cohn-2015-coordinated-neuromodulation]] 與 [[s-handler-2019-dopamine-receptor-timing]] 都量過 γ4，本篇只有行為，兩邊接起來才知道「複合獎賞」寫下的突觸改變和真糖寫下的有沒有不同。第三，[[s-frances-2026-sugar-sensor-ltm]] 的腦內糖感測器是「吃了東西之後」的訊號，本篇的 γ5n 是「正在吃」的訊號，兩者的關係本庫沒有來源可以回答。

**尚未被回答的。** 「同時活化多群獎賞 DAN」與「某一群獎賞 DAN 被活化得很強」這兩件事在行為上分不分得開？本篇沒有做劑量實驗（例如把窄品系的光強度調高），所以「複合」與「過強」這兩個解釋在本篇裡是綁在一起的。

---

![Figure 2：特定的 PAM 多巴胺神經元就足以重現 0273 神經元造成的獎賞追求](../../assets/jovanoski2023-fig2.jpg)

<small>圖片出處：Jovanoski, Duquenoy, Mitchell et al. *Nature* 623:356–365 (2023)，Figure 2。© 2023 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10632144/)。</small>

> **原圖說（Figure 2）：** Specific PAM DANs recapitulate *0273*-neuron-mediated reward seeking. **a**, Representative GFP expression in DANs driven by *0273-GAL4* combined with different *GAL80* transgenes: *R15A04-GAL80*, *R48B04-GAL80* or *R58E02-GAL80*. Mushroom body is co-labelled with RFP for reference. Three brains were examined for *0273-GAL4*, four brains were examined for the other genotypes. **b**, *R58E02-GAL80* produces the greatest reduction in number of PAM somata per hemisphere labelled by *0273-GAL4*, followed by *R48B04-GAL80* then *R15A04-GAL80* (left to right: *n* = 6, 8, 8 and 8). **c**, Left, schematic and experimental protocol. Right, *R48B04-GAL80* produces the greatest shock-induced reversal of reward seeking driven by *0273* neurons, followed by *R58E02-GAL80*. *R15A04-GAL80* has no significant effect (*n* = 16). **d**, Left, schematics and experimental protocol. Bottom, starved flies trained with *R48B04-GAL4* (with or without *R15A04-GAL80*) neuron activation do not show the time-dependent increase in CS+/90 V avoidance observed in *R15A04-GAL80* controls (*n* = 12). Different letters above bars in **b**–**d** indicate groups that are significantly different from each other (*P* < 0.05; one-way ANOVA then Tukey's HSD; comparisons in **d** only within genotypes). **e**, Preference for CS+/90 V is similar for flies harbouring memory implanted by activation of *0273* neurons or β′2&γ4 DANs (left to right: *n* = 11, 10, 10, 10, 10 and 11; protocol as in **c**). Different letters above bars indicate treatments that are significantly different (*P* < 0.05; two-way ANOVA then Tukey's HSD; main effect of treatment: *F*(2,56) = 262.1, *P* < 0.0001). Data are mean ± s.e.m.; dots are individual data points that correspond to individual hemispheres (**b**) or independent behavioural experiments (**c**–**e**).

**圖說中譯：** 特定的 PAM DAN 重現 *0273* 神經元造成的獎賞追求。(a) *0273-GAL4* 搭配不同 GAL80 轉基因（R15A04-GAL80、R48B04-GAL80、R58E02-GAL80）時 DAN 的代表性 GFP 表現。蕈狀體以 RFP 共標作為參照。*0273-GAL4* 檢查了三顆腦，其餘基因型各四顆。(b) R58E02-GAL80 對 *0273-GAL4* 所標 PAM 細胞體（每半腦）的減少最大，其次為 R48B04-GAL80，再其次 R15A04-GAL80（由左至右 n ＝ 6、8、8、8）。(c) 左：示意圖與實驗協定。右：R48B04-GAL80 使 *0273* 神經元驅動的獎賞追求在電擊下反轉得最多，其次是 R58E02-GAL80；R15A04-GAL80 沒有顯著效果（n ＝ 16）。(d) 左：示意圖與實驗協定。下：以 R48B04-GAL4（有或沒有 R15A04-GAL80）神經元活化受訓的飢餓果蠅，不出現 R15A04-GAL80 對照所顯示的 CS+／90 V 迴避隨時間增加（n ＝ 12）。(b)–(d) 柱上不同字母表示彼此顯著不同（P < 0.05；單因子 ANOVA 後 Tukey HSD；(d) 的比較只在同一基因型內進行）。(e) 由 *0273* 神經元或 β′2&γ4 DAN 活化植入記憶的果蠅，對 CS+／90 V 的偏好相近（由左至右 n ＝ 11、10、10、10、10、11；協定同 (c)）。柱上不同字母表示顯著不同的處理（P < 0.05；雙因子 ANOVA 後 Tukey HSD；處理主效應 F(2,56) ＝ 262.1，P < 0.0001）。資料為平均 ± SEM；點為個別資料點，對應個別半腦 (b) 或獨立的行為實驗 (c)–(e)。

**解讀：**

- **b 與 c 並排看會看到一個論文沒有點破的分離：扣掉最多細胞的 GAL80，效果不是最大的。** R58E02-GAL80 讓每半腦只剩約 30 顆 PAM（扣掉約 105 顆），R48B04-GAL80 剩約 45 顆（扣掉約 90 顆），但在行為上扳回最多的是後者。這正是作者把注意力轉向 R48B04 的理由，也是本頁第 9 條限制的起點。
- **d 的三個基因型不能跨欄比高度，只能各看各的斜率。** 圖說寫明「(d) 的比較只在同一基因型內進行」。左欄（只有 GAL80 的對照）從 0 一路掉到 −0.73；中欄與右欄的三個時間點都停在 +0.05 附近。**對照組自己的起點是 0 而不是正值**，因為它沒有被活化、沒有獎賞記憶可言。
- **e 是全圖最該看的一格，卻最容易被當成重複。** 它把「*0273* 的一百多顆」與「β′2&γ4 的幾十顆」放進同一個雙因子設計，三種處理都沒差。**這張圖的作用是把前面所有 *0273* 的結果轉移到一個窄得多的細胞群上**，之後的機制實驗（圖 3、圖 4）才有資格用 β′2&γ4 當主角。
- **視覺陷阱：a 的四張共軛焦影像不能用來判斷「剩幾顆」。** 它們是最大強度投影，亮度與雷射功率固定但細胞重疊，計數靠的是 b 的人工逐顆計數（Fiji，每半腦分開數）。拿影像目測去質疑 b 的數字會得到錯誤的結論。

---

![Figure 3：獎賞多巴胺神經元拮抗嫌惡多巴胺神經元的功能](../../assets/jovanoski2023-fig3.jpg)

<small>圖片出處：Jovanoski, Duquenoy, Mitchell et al. *Nature* 623:356–365 (2023)，Figure 3。© 2023 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10632144/)。</small>

> **原圖說（Figure 3）：** Reward DANs antagonize aversive DAN function. **a**, Left, schematics and protocol. Right, optogenetic silencing of *0273* neurons implants aversive memory for CS+ odour. Silencing β′2&γ4 DANs (*R15A04-GAL80; R48B04-GAL4*) forms aversive memory with less strength (left to right: *n* = 16, 11, 14, 11 and 12). **b**, Left, protocol and schematic of DANs labelled by *TH-GAL4* (other labelled neurons not shown) that project from PPL1 to vertical lobe mushroom body compartments. Right, optogenetic silencing of *TH-GAL4* DANs alone has no effect, whereas silencing both *0273* neurons and *TH-GAL4* neurons largely abrogates aversive memory implanted with *0273*-neuron silencing (left to right: *n* = 18, 21, 21, 16). **c**, Left, experimental protocol. Right, flies trained with artificial DAN activation do not learn a subsequent shock-paired CS+ as effectively as *R15A04-GAL80* controls (*n* = 12). Different letters above bars in **a**–**c** indicate groups that are significantly different from each other (*P* < 0.05; one-way ANOVA then Tukey's HSD). **d**, Left, schematics and experimental protocol. Right, flies that experience optogenetic activation in an odourless tube show less subsequent shock avoidance than no-light controls of the same genotype (*n* = 12). **e**, Left, schematic and protocol. Right, flies with silenced PPL1 DANs exhibit less shock avoidance than controls (*n* = 16). **d**,**e**, **P* < 0.05; two-way ANOVA then multiple comparisons with Šidák's correction. NS, not significant.

**圖說中譯：** 獎賞 DAN 拮抗嫌惡 DAN 的功能。(a) 左：示意圖與協定。右：以光遺傳靜默 *0273* 神經元，會為 CS+ 氣味植入嫌惡記憶；靜默 β′2&γ4 DAN（R15A04-GAL80; R48B04-GAL4）形成的嫌惡記憶較弱（由左至右 n ＝ 16、11、14、11、12）。(b) 左：協定與 TH-GAL4 標到、由 PPL1 投射到蕈狀體垂直葉各區室的 DAN 示意圖（其他被標到的神經元未畫出）。右：單獨靜默 TH-GAL4 的 DAN 沒有效果，而同時靜默 *0273* 神經元與 TH-GAL4 神經元，則大致消除了單獨靜默 *0273* 神經元所植入的嫌惡記憶（由左至右 n ＝ 18、21、21、16）。(c) 左：實驗協定。右：先以人工 DAN 活化受訓的果蠅，對隨後配電擊的 CS+ 學得不如 R15A04-GAL80 對照好（n ＝ 12）。(a)–(c) 柱上不同字母表示彼此顯著不同（P < 0.05；單因子 ANOVA 後 Tukey HSD）。(d) 左：示意圖與實驗協定。右：在無氣味管中經歷光遺傳活化的果蠅，隨後的電擊迴避比同基因型的不給光對照少（n ＝ 12）。(e) 左：示意圖與協定。右：PPL1 DAN 被靜默的果蠅，電擊迴避比對照少（n ＝ 16）。(d)、(e)：*P < 0.05；雙因子 ANOVA 後以 Šidák 校正做多重比較。NS：不顯著。

**解讀：**

- **a 與 b 之間藏著一個不對稱，而這個不對稱正是作者結論的形狀。** 抑制獎賞 DAN 會寫下嫌惡記憶，而且需要 PPL1 有輸出；反過來，抑制 PPL1 不會寫下獎賞記憶（b 的第三根柱子約 −0.05，與 0 沒有差別）。**所以作者說拮抗是單向的：獎賞那一側管得到懲罰那一側，反之不成立。** 論文的解釋是獎賞 DAN 的族群大得多（成蟲裡約十倍）。
- **d 是全篇最乾淨的一張圖，因為它把學習整個拿掉了。** 沒有氣味、沒有配對、沒有記憶，只有 120 秒的光，之後電擊迴避就變差。**這使「不顧電擊」不能被完全歸因於『那個氣味太誘人』。** 同時要注意它的限度：效果是部分的（0273 組從約 −0.36 到約 −0.15，不是到 0），而且 1 小時後消失。
- **⚠️ e 這一格與本庫既有的一篇牴觸（[[syn-contradictions]] 1.20｜未裁決）。** [[s-vogt-2014-shared-visual-olfactory-circuits]] 用 shibire^ts1^ 阻斷**同一條 MB504B**，量到的天生電擊迴避是 −0.382，與自己的兩個對照（−0.385、−0.429）相同，也就是正常；該篇整個「電擊訊號走多巴胺」的結論就建立在這個「正常」上。兩篇的工具（氯離子通道對突觸阻斷）、作業（T 迷宮對二選一場地）、電擊（直流 90 V 脈衝對交流 60 V）都不同，本庫不裁決。
- **e 的效果比 d 小，論文沒有並列這兩個數字。** 直接抑制 PPL1 只讓迴避從約 −0.41 降到約 −0.26（削弱約 0.15），而活化 R48B04 讓迴避從約 −0.43 降到約 −0.10（約 0.33）；另外兩個基因型（0273 約 0.21、β′2&γ4 約 0.19）則與直接抑制相近（※ 本庫計算，兩圖的基因型與對照不同，只能當觀察）。**如果「活化獎賞 DAN 削弱電擊迴避」真的是透過抑制 PPL1，那麼 R48B04 那一組的間接效果比直接操作強一倍，需要解釋。** 可能的解釋包括 MB504B 只涵蓋部分 PPL1、GtACR1 的抑制不完全，或還有 PPL1 以外的路徑——論文都沒有討論。
- **c 的設計值得單獨記下來。** 它用了兩對完全不同的氣味（第一輪乙酸異戊酯與丁酸乙酯，第二輪 MCH 與 OCT），所以第二輪的學習缺陷不能用「氣味被佔用了」來解釋。這是把「獎賞訊號損害後續嫌惡學習」與「兩次訓練互相干擾」分開的關鍵設計。

---

![Figure 4：獎賞多巴胺神經元的活動降低隨後依需求而定的追求](../../assets/jovanoski2023-fig4.jpg)

<small>圖片出處：Jovanoski, Duquenoy, Mitchell et al. *Nature* 623:356–365 (2023)，Figure 4。© 2023 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10632144/)。</small>

> **原圖說（Figure 4）：** Reward DAN activity reduces subsequent need seeking. **a**, Left, schematics and experimental protocol. Right, starved flies trained with *0273*-neuron activation (orange) disregard sucrose to seek the CS+ odour predicting artificial reward, whereas flies trained with sucrose exhibit no preference, and mock-trained flies prefer sucrose (left to right: *n* = 11, 10 and 10). **b**, Starved flies trained with activation of β′2&γ4 DANs also disregard sucrose to seek artificial reward (*n* = 10, unconditioned stimulus is the red light protocol from **a** and genotype corresponds to the schematic with blue regions in **a**). Different letters above bars in **a**,**b** indicate groups that are significantly different from each other (*P* < 0.05; one-way ANOVA then Tukey's HSD). **c**, Left, schematics and protocol. Right, activation of *0273* neurons, *R48B04* DANs, or β′2&γ4 DANs in an odourless tube decreases subsequent sucrose approach in starved flies (left to right: *n* = 26, 26, 26, 26, 28, 28, 24, 24, 20 and 20). Two-way ANOVA then multiple comparisons with Šidák's correction.

**圖說中譯：** 獎賞 DAN 的活動減少隨後依需求而定的追求。(a) 左：示意圖與實驗協定。右：以 *0273* 神經元活化受訓的飢餓果蠅（橘色）無視蔗糖，去追預告人工獎賞的 CS+ 氣味；以蔗糖受訓的果蠅沒有偏好；假訓練的果蠅偏好蔗糖（由左至右 n ＝ 11、10、10）。(b) 以 β′2&γ4 DAN 活化受訓的飢餓果蠅同樣無視蔗糖、去追人工獎賞（n ＝ 10；非條件刺激是 (a) 的紅光協定，基因型對應 (a) 中以藍色標出區室的示意圖）。(a)、(b) 柱上不同字母表示彼此顯著不同（P < 0.05；單因子 ANOVA 後 Tukey HSD）。(c) 左：示意圖與協定。右：在無氣味管中活化 *0273* 神經元、R48B04 DAN 或 β′2&γ4 DAN，會降低飢餓果蠅隨後對蔗糖的趨近（由左至右 n ＝ 26、26、26、26、28、28、24、24、20、20）。雙因子 ANOVA 後以 Šidák 校正做多重比較。

**解讀：**

- **a 的三根柱子是一條連續的光譜，不是三個類別。** 假訓練 −0.20（往糖）、糖訓練 +0.04（兩邊各半）、光訓練 +0.35（往沒有食物的那邊）。**中間那一根最值得看：用真糖訓練出來的記憶，恰好能和眼前的真糖打平。** 這給了「光訓練的記憶比真糖強」一個具體的刻度，而不是只說「強」。
- **c 的 y 軸是「對糖的偏好」，不是記憶分數，而且這一欄的對照設計和別處不同。** 每個基因型自己比「給光」與「不給光」，所以基線高低不影響結論。五個基因型裡只有 VT006202（純 γ5）與 R15A04-GAL80（無活化）沒有效果，這是「γ5 單獨不夠」的第二個證據（第一個是延伸資料圖 4a 的記憶實驗）。
- **c 的效果量其實不大，散點很散。** 三個有效組分別從 0.33、0.29、0.31 掉到 0.12、0.05、0.12（※ 從圖判讀），而每一組的點從 −0.4 分布到 +0.9。n 很大（20–28），所以顯著，但**單隻果蠅層級的行為改變是溫和的**。把這一格讀成「果蠅完全不吃了」會過度解讀——本篇沒有量牠們吃不吃。
- **b 的左右兩根是兩個不同的對照，容易被看成重複。** 左邊是光訓練但測驗時兩管都鋪空白濾紙（測純粹的氣味偏好，+0.42），中間是光訓練、測驗時 CS− 管鋪糖（+0.43），右邊是假訓練、CS− 管鋪糖（−0.17）。**左與中幾乎一樣高，意思是「把糖放進來，分數一點都沒有被拉走」。**

---

![Figure 5：獎賞多巴胺神經元接收多樣而異質的輸入](../../assets/jovanoski2023-fig5.jpg)

<small>圖片出處：Jovanoski, Duquenoy, Mitchell et al. *Nature* 623:356–365 (2023)，Figure 5。© 2023 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10632144/)。</small>

> **原圖說（Figure 5）：** Reward DANs receive diverse and heterogeneous input. **a**, Volumetric reconstructions of β′2 DANs (PAM02, PAM05 and PAM06 (blue)) and γ4 DANs (PAM08 (red)) within the FlyEM hemibrain (dark grey) overlaid on a complete standard fly brain (light grey). **b**, Frontal view of volumetric reconstructions of the 402 USNs constituting the top 200 most strongly connected clusters to β′2 and γ4 DANs. USNs are rendered in hues of colours according to neurite location and are shown within the hemibrain neuropil (grey). Additional orientations and reconstructions of all 1,718 USNs connected to β′2 and γ4 DANs are presented in Extended Data Fig. 7 and Supplementary Video 1. **c**, Network diagram of USNs (inner cream circle) to β′2, γ4 and γ5 DANs (outer wedges) reveals a highly parallel input structure (thresholded at 0.4% of dendritic inputs for visibility). Individual DANs in outer wedges (grey circles) are grouped according to their compartments and types (different coloured wedges) and by subtype. USN clusters are grouped by connectivity pattern (dotted outlines) and connectivity to either one DAN type (circles) or multiple DAN types (squares) is denoted. Outlined USN clusters are labelled with corresponding DAN type targets; triangles mark USN groups that also innervate γ4<γ1γ2 DANs. USN node colours match those in **b**. Connector weight and transparency represents the percentage of dendritic input to these DANs provided by that USN (range 0.4% to 12.17%).

**圖說中譯：** 獎賞 DAN 接收多樣而異質的輸入。(a) β′2 DAN（PAM02、PAM05、PAM06，藍）與 γ4 DAN（PAM08，紅）在 FlyEM hemibrain（深灰）中的體積重建，疊在一顆完整的標準果蠅腦（淺灰）上。(b) 構成對 β′2 與 γ4 DAN 連結最強前 200 群的 402 顆上游神經元（USN）的正面體積重建。USN 依神經突所在位置以色系著色，顯示於 hemibrain 神經氈（灰）之內。其他視角與全部 1,718 顆 USN 的重建見延伸資料圖 7 與補充影片 1。(c) USN（內圈米色）到 β′2、γ4、γ5 DAN（外圈扇形）的網路圖，顯示高度平行的輸入結構（為了可讀性，以樹突輸入 0.4% 為門檻）。外圈扇形中的個別 DAN（灰圈）依區室與型別（不同顏色扇形）以及次型分組。USN 集群依連結樣式分組（虛線框），並以圓形（只連一個 DAN 型別）或方形（連多個型別）標示。框起來的 USN 集群標上對應的 DAN 型別標的；三角形標示同時支配 γ4<γ1γ2 DAN 的 USN 群。USN 節點顏色與 (b) 一致。連線的粗細與透明度代表該 USN 提供給這些 DAN 的樹突輸入百分比（範圍 0.4% 至 12.17%）。

**解讀：**

- **「20 倍匯聚」這個說法應該是 23 倍。** 正文寫 1,996 顆上游對 86 顆 DAN 是「a 20-fold fan-in convergence」，實際相除是 **23.2**（本庫計算）。不影響結論，但引用時不要把「20」當成量測值。
- **真正該看的是 c 裡面「只連一格」的那三堆。** 40 群只連 β′2、33 群只連 γ5、8 群只連 γ4，而同時連 β′2 與 γ4 的只有 24 群。**平行程度比「異質」這個詞傳達的更極端：絕大多數上游集群只跟一格說話。** 這也是「用光一次點亮三格」為什麼不自然的最直接證據。
- **γ4 只有 8 群專屬輸入，是三格中最少的，論文沒有特別提。** ※ 推論：這可能表示 γ4 的輸入多半是共享的（24 群 β′2&γ4 共享輸入裡有 γ4 的份），也可能是 hemibrain 在那個區域重建較不完整所致（[[e-hemibrain]] 已記錄葉外重建完整度較低這個普遍問題）。本頁不裁決。
- **味覺輸入少得出乎意料。** 24 群 β′2&γ4 共享輸入裡**只有 2 群**是 SEZ 輸出神經元（味覺上來的那條路）。**所以這些「獎賞」DAN 的輸入大部分不是味覺。** 這一點支持作者的「多種獎賞平行表徵」說法，但也提醒：本庫既有的來源多半把 β′2／γ4 稱為「糖獎賞 DAN」（例如 [[s-burke-2012-octopamine-dopamine-reward]] 的脈絡），那個簡稱在輸入層面並不準確。
- **踩煞車：這張圖沒有任何功能資料，而且那五個集群數目依賴兩個門檻。** 圖說把 0.4% 說成「為了可讀性」（for visibility），方法節則說它是掃過 0.1–5%、每 0.1% 一格之後用輪廓法選出來的——兩種說法並存，論文沒有調和。除此之外還有第二個門檻：**一個集群要連到某型 DAN 的至少 20% 的細胞，才算「連上」那一型**。**集群的數目（40、8、33、24、14）同時受這兩個門檻影響**，引用時必須連門檻一起寫。未設門檻的版本在延伸資料圖 8 的熱圖。

---

![Figure 6：生理狀態對多巴胺神經元反應的控制](../../assets/jovanoski2023-fig6.jpg)

<small>圖片出處：Jovanoski, Duquenoy, Mitchell et al. *Nature* 623:356–365 (2023)，Figure 6。© 2023 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10632144/)。</small>

> **原圖說（Figure 6）：** Physiological state-dependent control of DAN responses. **a**, Schematic (top) and two-photon imaging of regions of interest (ROI) (bottom) for DANs co-expressing GCaMP6f (displayed) and tdTomato. **b**, Top, odour presentation protocol. Bottom, calcium responses in β′2 (top), γ4 (middle) and γ5n DANs (bottom) to each MCH (left) and OCT (right) presentation. Black bars throughout indicate stimulus application. **c**, Top, sucrose presentation protocol. Bottom, DAN responses to each sucrose presentation. **d**, Peak heights of first DAN responses to MCH, OCT or sucrose. β′2 and γ4 DANs exhibit larger odour responses whereas γ5n DANs have larger sucrose responses. The break in the *x* axis demarcates separate experiments. Different letters above bars indicate significantly different regions (*P* < 0.05; two-way repeated measures ANOVA for each odour or one-way repeated measures ANOVA for sucrose then Tukey's HSD). **e**, Only γ5n DAN peak responses diminish with repeated sucrose presentations. **f**, Top, feeding protocol. Bottom, responses of β′2 (top), γ4 (middle) and γ5n DANs (bottom) to initial-trial water (left), initial-trial sucrose (middle) or post-water sucrose (right) in starved, dehydrated or satiated flies. **g**, Mean difference curves for responses in starved or dehydrated flies versus satiated flies. Crosses indicate significantly different recording frames (*P* < 0.05; two-sided unpaired *t*-test, not corrected for multiple comparisons). S, starved − satiated; D, dehydrated − satiated; B, common to S and D. *n* = 14 flies (**b**–**e**) and *n* = 24 flies (**f**,**g**).

**圖說中譯：** 生理狀態對 DAN 反應的控制。(a) 上：示意圖；下：共同表現 GCaMP6f（顯示者）與 tdTomato 的 DAN 的雙光子成像與感興趣區域（ROI）。(b) 上：氣味呈現協定；下：β′2（上）、γ4（中）、γ5n（下）DAN 對每一次 MCH（左）與 OCT（右）呈現的鈣反應。全圖的黑條表示刺激施加期間。(c) 上：蔗糖呈現協定；下：DAN 對每一次蔗糖呈現的反應。(d) DAN 對 MCH、OCT 或蔗糖的第一次反應峰值。β′2 與 γ4 DAN 的氣味反應較大，γ5n DAN 的蔗糖反應較大。x 軸的斷點區隔不同的實驗。柱上不同字母表示顯著不同的區域（P < 0.05；每種氣味用雙因子重複量數 ANOVA，蔗糖用單因子重複量數 ANOVA，之後 Tukey HSD）。(e) 只有 γ5n DAN 的峰值反應隨蔗糖重複呈現而下降。(f) 上：餵食協定；下：飢餓、脫水或飽足果蠅的 β′2（上）、γ4（中）、γ5n（下）DAN 對初次水（左）、初次糖（中）或水後糖（右）的反應。(g) 飢餓或脫水果蠅相對於飽足果蠅的平均差異曲線。加號表示顯著不同的紀錄格（P < 0.05；雙尾未配對 t 檢定，未校正多重比較）。S：飢餓 − 飽足；D：脫水 − 飽足；B：S 與 D 共有。n ＝ 14 隻（b–e）、n ＝ 24 隻（f、g）。

**解讀：**

- **d 要看的不是「哪一格最大」，而是「分工」。** β′2 與 γ4 的氣味反應是糖反應的兩倍以上，γ5n 剛好相反。**這把 R48B04 這條品系內部拆成兩種訊號**：一種跟著 CS（氣味）走，一種跟著 US（糖）走。作者的行為結論（γ5n 是煞車、β′2&γ4 是教學訊號）因此有了生理學上的對應。
- **c 裡面 β′2／γ4 在糖撤走時的那個小峰（off-response）比峰值更有意思。** 糖撤走時出現第二個小峰（圖上約 20 秒處），而 γ5n 沒有。作者的解釋是這種鎖在刺激起訖上的訊號適合當教學訊號。※ 推論：若真如此，教學訊號帶的是「糖出現／消失」這個事件，而不是「吃了多少」——後者比較像 γ5n 那種拖長又逐次變小的曲線。論文沒有把話說到這個程度。
- **e 的縱軸範圍掩蓋了一件事：氣味反應也會衰減。** MCH 的 β′2 從約 3.0、γ4 從約 2.45，四次之內都掉到約 0.7–0.8，幅度不比糖的 γ5n 小。圖說只寫「只有 γ5n 的峰值隨重複蔗糖呈現而下降」——那句話限定在蔗糖那一欄，但三欄並排時容易被讀成「只有 γ5n 會衰減」。
- **g 的加號是逐格檢定、未校正，所以長條與散點的意義不同。** γ5n 在飢餓下對糖的反應是一整條連續的加號（強），而某些列只有兩三個散落的加號（弱）。**論文沒有訂「要連續幾格才算」，所以正文那句三型各由哪種狀態調控的總結，無法從圖上重算出來。** 這也是本頁登記的單篇自身不一致之一（正文前一段寫「飢餓提高三型對糖的反應」，總結卻把飢餓只分給 β′2 與 γ5n）。
- **f 的設計值得記下來：用「水後糖」當對照，把溶劑與溶質拆開。** 先給水再給糖，與一開始就給糖相比，差別只在「此刻渴不渴已經被解掉了」。本庫其他來源沒有把水與糖的 DAN 反應分開過（`grep` 過 `wiki/sources/` 的「水獎賞／渴」，只有 Yamada 2023 與 Li 2020 在引用前人時提到水獎賞，都不是自己量的）。

---

## 相關

- [[numbers]] — 本篇貢獻的數字：PAM 細胞數（135／84／45／30）、上游神經元 1,996／1,718、86 顆 DAN 的組成、集群數（40／8/33／24／14）、單細胞定序規模、各圖的 PI 與 ΔR/R₀
- 主題：[[t-innate-learned-integration]]（獎賞訊號直接壓低先天的電擊迴避）、[[t-mbon-dan-feedback]]（連結體排除的三型 MBON 軸突對軸突輸入）
- 概念：[[c-performance-index]]、[[c-appetitive-memory]]、[[c-us-substitution]]、[[c-valence-coding]]、[[c-mb-compartment]]
- 實體：[[e-dopaminergic-neuron]]、[[e-r58e02]]、[[e-r48b04-gal4]]、[[e-th-gal4]]、[[e-mb504b]]、[[e-cschrimson]]、[[e-gcamp]]、[[e-hemibrain]]、[[e-neuprint]]、[[e-t-maze]]、[[e-split-gal4]]、[[e-mushroom-body]]、[[e-kenyon-cell]]
- 矛盾與空缺：[[syn-contradictions]] 1.20（抑制 MB504B 的四型 PPL1，天生電擊迴避會不會變弱——與 Vogt 2014 牴觸）、1.5（R58E02 標到誰）、3.34（獎賞 DAN 到 PPL1 的那一步沒有人量過）
- 待開頁面（本庫尚未建立的頁面名稱；`e-` 開頭為實體頁，`c-` 開頭為概念頁）：`e-0273-gal4`（Fer2 插入品系）、`e-fer2`、[[e-gtacr1]]、[[e-pam-cluster]]、`c-deprivation-state`（飢餓與脫水狀態的操作型定義）、`c-compulsive-like-behaviour`、`e-vpm4`（章魚胺神經元）、`e-single-cell-rnaseq`、`e-mb056b`、`e-mb316b`、`e-vt006202-gal4`、`e-r15a04-gal80`

## 出處

Jovanoski, K. D., Duquenoy, L., Mitchell, J., Kapoor, I., Treiber, C. D., Croset, V., Dempsey, G., Parepalli, S., Cognigni, P., Otto, N., Felsenberg, J. & Waddell, S. (2023). Dopaminergic systems create reward seeking despite adverse consequences. *Nature* **623**, 356–365. https://doi.org/10.1038/s41586-023-06671-8

本篇為 CC BY 4.0 開放取用，圖片可自由使用與散布，本頁仍逐圖標明出處與授權。全文見 https://pmc.ncbi.nlm.nih.gov/articles/PMC10632144/ 。
