---
title: "Reciprocal synapses between mushroom body and dopamine neurons form a positive feedback loop required for learning"
citation: "eLife 6, e23789 (2017). doi: 10.7554/eLife.23789 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC5425253/)"
created: 2026-12-07
updated: 2026-12-09
tags: [source, active, mb-learning, mb-memory-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2017-Reciprocal%20synapses%20between%20mushroom%20body%20and%20dopamine%20neurons%20form%20a%20positive%20feedback%20loop%20required%20for%20learning.pdf -->

# Reciprocal synapses between mushroom body and dopamine neurons form a positive feedback loop required for learning

**蕈狀體與多巴胺神經元之間的互相突觸構成學習所需的正回饋迴路**

| 項目 | 內容 |
|---|---|
| **出處** | eLife 6, e23789 (2017). doi: 10.7554/eLife.23789 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC5425253/) |
| 日期 | 收稿 2016-11-30、接受 2017-04-30、出版 2017-05-10（PDF 首頁左欄 Received／Accepted／Published 三行）。**eLife 2017 年的格式不列「修訂」日期**，收稿到接受約 5 個月 |
| 通訊作者 | **兩位**：Isaac Cervantes-Sandoval（isandova@scripps.edu）與 Ronald L Davis（rdavis@scripps.edu）。PDF 只有英文名 |
| 作者 | 共 4 人：Isaac Cervantes-Sandoval、Anna Phan、Molee Chakraborty、**Ronald L Davis**。**沒有共同第一作者標示。** 與本庫有關的人：Davis 是 [[s-tomchik-2009-camp-dynamics]]、[[s-gervasi-2010-pka-dynamics]]、[[s-mao-2009-dopaminergic-neuron-types]] 的通訊作者，也是 [[s-dylla-2017-trace-conditioning-dan-plasticity]] 引用的 PPL1 解剖資料來源；本篇用的 TH-GAL4 涵蓋範圍（見下）正是 Mao & Davis 2009 自己盤點的 |
| 機構 | 一處：斯克里普斯研究所佛羅里達分部神經科學系（Department of Neuroscience, The Scripps Research Institute Florida, Jupiter, United States） |
| 資料庫 | **無。** 沒有釋出資料集，沒有公開程式碼。峰值偵測用 MATLAB 的 `peakfinder`（Yoder 2011，第三方腳本），活動量演算法引 Berry et al. 2012，兩者都未隨本篇釋出 |
| 補充資料 | **五張 figure supplement ＋ 一段影片**：圖 1—圖補充 1、圖 2—圖補充 1／2／3、圖 3—圖補充 1、Video 1。**本庫全部未取得**（本機 PDF 16 頁只含正文、五張主圖、方法與參考文獻；eLife 的 figure supplement 與影片是獨立檔案，見 https://elifesciences.org/articles/23789 ）。凡引到補充圖之處本頁只能轉述正文，並逐處標明 |
| 編輯／審查 | 審查編輯（Reviewing editor）：K VijayRaghavan，印度國家生物科學中心（NCBS, Tata Institute of Fundamental Research）。**eLife 的決定信與作者回應不在本機 PDF 裡**，本庫未取得 |

> 與本庫有關的人：**本篇是庫內 Davis 實驗室系列的第三篇。** 另兩篇是 [[s-mao-2009-dopaminergic-neuron-types]] 與 [[s-tomchik-2009-camp-dynamics]]（兩篇的通訊作者都是 Ronald L. Davis）。本篇用的 TH-GAL4、離體成像與「活果蠅頭固定＋膠黏眼睛」的製備，與那兩篇是同一套；引用這幾篇的數字時要記得它們不是獨立樣本。**（2026-12-07 驗收輪更正：本行原寫「第四篇」並把 [[s-gervasi-2010-pka-dynamics]] 算進來，而那一篇的通訊作者是 Thomas Preat，Preat 實驗室。）**
>
> [[s-dylla-2017-trace-conditioning-dan-plasticity]] 與本篇同年發表，**但不是互相引用：Dylla 2017 引本篇，本篇沒有引 Dylla 2017。本篇的參考文獻裡一篇 2017 年的都沒有**（`grep '\. 201[67]\.'` 只命中 2016 的六筆）。**（2026-12-07 驗收輪更正：本行原寫「互相引用」，與本頁表 2 的註「三篇同年發表、互不引用」自相矛盾。）**
>
> **本篇為 Creative Commons Attribution（CC BY）開放取用**（PDF 首頁逐字：This article is distributed under the terms of the Creative Commons Attribution License, which permits unrestricted use and redistribution provided that the original author and source are credited）。圖片與全文可自由使用與散布，本頁仍逐圖標明出處與授權。本庫依規定只給全文連結、不放 PDF。
>
> **本篇的標題與摘要在正式版裡有一個錯字：** 摘要第二句印的是 "Kenyon cells and dopamine neurons **from** axoaxonic reciprocal synapses"，應為 form（標題本身是對的）。逐字引用摘要時會把這個錯字一併帶走。

---

## 為什麼重要

**本庫有一句話散落在十七個頁面上、卻一直只有解剖證據：「Kenyon 細胞（Kenyon cell, KC）的軸突會回頭接到多巴胺神經元（dopaminergic neuron, DAN）的軸突上。」本篇是那句話的功能出處。**（十七頁是收錄前以 `git grep -lF 'KC→DAN' HEAD -- wiki/` 清點的，含兩篇主題頁與兩篇綜述。） [[s-takemura-2017-alpha-lobe-connectome]] 在 α 葉三格的電子顯微鏡重建裡數出 KC→DAN 的突觸比反方向還多（α3 是 5,037 對 2,982），但該篇沒有量過任何 DAN 的活動，只能把「這條路做什麼」寫成假說；[[s-dylla-2017-trace-conditioning-dan-plasticity]] 看到痕跡制約後 DAN 對受訓氣味的反應改變，把來源指向 KC→DAN，但那是排除法推論，該篇既沒有阻斷 MBON 也沒有阻斷 KC→DAN。**兩篇都在同一年發表，兩篇都把「有功能」留給別人證。證的就是本篇。**

**它要推翻的，是教科書上那張單行道的圖。** 2017 年的主流模型是四條規則疊起來的：KC 以稀疏編碼代表氣味（Honegger 2011 ＝ [[s-honegger-2011-sparse-coding-population]]）；KC 內的 cAMP 串級當作氣味與獎懲的巧合偵測器（[[s-tomchik-2009-camp-dynamics]]）；MBON 讀取 KC 的輸出並推動靠近或走開（[[s-aso-2014-mbon-valence]]、[[s-owald-2015-mbon-activity-behavior]]）；DAN 被獎賞或懲罰活化，把非制約刺激（US）的訊號送進 KC 的軸突（Schwaerzel 2003、Kim 2007、[[s-burke-2012-octopamine-dopamine-reward]]）。**四條規則裡，DAN 一律是「輸入端」。** 本篇主張 DAN 同時也是 KC 的輸出端，而且這條回頭的路是正回饋：KC 用乙醯膽鹼把 DAN 推得更活躍，DAN 才放出足量的多巴胺。

**對本庫而言，這一篇同時填掉兩個已登記的空缺，也改寫兩頁的前提。** [[syn-contradictions]] 3.16（「DAN 對受訓氣味的習得反應從哪裡來」）那一列把 Dylla 2017 的排除法論證掛在「Cervantes-Sandoval 2017 剛報告這種接點，本庫未收錄」上；[[t-mbon-dan-feedback]] 的「另一條回頭的路」一節寫著「兩篇合起來仍只是『解剖上有路、功能上有可能』」。**收錄之前，本庫有 6 頁共 13 行點名提到本篇，其中多處把它的結論當已知在用，卻沒有一頁查過原文**（收錄前以 `git grep -in 'Cervantes-Sandoval' HEAD -- wiki/` 清點後逐行判別：[[s-dylla-2017-trace-conditioning-dan-plasticity]] 4 行、[[s-bennett-2021-rpe-model]] 3 行、[[s-takemura-2017-alpha-lobe-connectome]] 與 [[s-pribbenow-2022-postsynaptic-plasticity]] 各 2 行、[[syn-contradictions]] 與 [[syn-changelog]] 各 1 行。**同一個姓氏另有三篇不同的論文被引用**——Cervantes-Sandoval 2013（葉的分工）、2016（*scribble* 與主動遺忘），分別出現在 Kaldun 2025、Owald 2015、Aso 2019 與 [[c-active-forgetting]]，不算在內）——包括 [[s-bennett-2021-rpe-model]] 轉引的「阻斷 KC→DAN 造成 25% 的學習下降」這個數字（本頁第五節第 10 條查了它的下落）。本篇也是 [[e-nachr]] 的第四篇來源，而且是唯一一篇做 **KC→PPL1** 這一側的（[[s-yamagata-2026-nachr-dan-odor-choice]] 做的是 KC→PAM）。

---

## 論文摘要（原文與中譯）

> **Abstract.** Current thought envisions dopamine neurons conveying the reinforcing effect of the unconditioned stimulus during associative learning to the axons of *Drosophila* mushroom body Kenyon cells for normal olfactory learning. Here, we show using functional GFP reconstitution experiments that Kenyon cells and dopamine neurons from [sic] axoaxonic reciprocal synapses. The dopamine neurons receive cholinergic input via nicotinic acetylcholine receptors from the Kenyon cells; knocking down these receptors impairs olfactory learning revealing the importance of these receptors at the synapse. Blocking the synaptic output of Kenyon cells during olfactory conditioning reduces presynaptic calcium transients in dopamine neurons, a finding consistent with reciprocal communication. Moreover, silencing Kenyon cells decreases the normal chronic activity of the dopamine neurons. Our results reveal a new and critical role for positive feedback onto dopamine neurons through reciprocal connections with Kenyon cells for normal olfactory learning.

**中譯**（本節為忠實翻譯，非自撰內容）：目前的想法認為，在聯結式學習期間，多巴胺神經元把非制約刺激的增強效果傳達到果蠅蕈狀體 Kenyon 細胞的軸突，正常的嗅覺學習才得以發生。在此我們以功能性 GFP 重建實驗顯示，Kenyon 細胞與多巴胺神經元構成軸突對軸突的互相突觸。多巴胺神經元經由菸鹼型乙醯膽鹼受體接收來自 Kenyon 細胞的膽鹼性輸入；敲低這些受體會損及嗅覺學習，顯示這些受體在該突觸上的重要性。在嗅覺制約期間阻斷 Kenyon 細胞的突觸輸出，會減少多巴胺神經元的突觸前鈣瞬變，這個發現與互相溝通一致。此外，沉默 Kenyon 細胞會降低多巴胺神經元正常的慢性活動。我們的結果揭示了一個新的關鍵角色：經由與 Kenyon 細胞的互相連結而落在多巴胺神經元上的正回饋，是正常嗅覺學習所必需。

---

## 科普文

想像一間教室裡有兩個角色。學生負責報告「我現在聞到什麼」，助教負責在學生報告完之後蓋章：「這次很好」或「這次很糟」。蓋下去的章會改變學生下一次講話的音量——被蓋「很糟」的那句話，以後就講得小聲一點。這就是果蠅學習的標準圖像：學生是 Kenyon 細胞，助教是多巴胺神經元，蓋章就是多巴胺改變了 Kenyon 細胞送往下游的突觸強度。

**在這張圖裡，資訊是單行道。** 助教只盯著窗外——有沒有被電、有沒有吃到糖——決定要蓋哪個章。學生只管講，從不跟助教說話。幾十年來的實驗都支持這張圖：訓練時關掉助教，果蠅學不會；讓助教的受體壞掉，果蠅學不會；不給電擊、直接用光把助教叫醒並同時放氣味，果蠅就會開始討厭那個氣味。助教的角色很清楚，就是送「痛」這個訊號進來。

**可是這間教室有一個現象，單行道解釋不了。** 本篇作者的前一篇論文（Cervantes-Sandoval et al. 2016，標題是《Scribble 為主動遺忘搭建訊號平台》）在 Kenyon 細胞裡動了一個支架蛋白基因（*scribble*），結果**連助教的自發活動都跟著變了**——而那個基因動的是學生這一邊。學生那邊的改變怎麼會傳到助教身上？要嘛中間有一條逆向的訊息，要嘛——學生的軸突本來就直接接在助教的軸突上。

### 第一步：兩端的膜貼在一起

作者先用一種叫 **GRASP** 的技術問「兩條纖維有沒有碰在一起」。做法是把綠色螢光蛋白拆成兩半，一半裝在 A 細胞的突觸囊泡上，另一半貼在 B 細胞的膜外側；只有當兩邊貼得夠近，兩個半套才會拼回一個會發光的完整蛋白。把「送訊號那一半」裝在多巴胺神經元上，蕈狀體裡該亮的地方都亮了——這是預期中的結果，本來就知道多巴胺神經元送訊號給 Kenyon 細胞。接著把兩邊對調，「送訊號那一半」改裝在 Kenyon 細胞上：**蕈狀體裡還是亮了，而且亮在幾乎同一批位置。** 這表示 Kenyon 細胞也在往多巴胺神經元送東西。更精細的超解析度顯微鏡在其中一格（叫 α2α′2 的那一格）看到一顆一顆分明的突觸點。

**所以第一個結論是：這不是單行道，是雙向道。** 而且兩個方向都發生在軸突上——不是教科書裡「樹突收、軸突送」那種安排，而是兩條輸出纖維彼此對接，專業術語叫「軸突對軸突的互相突觸」。

### 第二步：這條路真的會傳訊號嗎

膜貼在一起不等於會傳訊號。作者用了一個叫 **P2X2** 的開關：它本來是哺乳類的離子通道，遇到 ATP 這個分子就打開，而果蠅腦裡沒有這種通道，所以把它放進哪群細胞，就等於替那群細胞裝了一個「加 ATP 就放電」的遙控器。把 P2X2 裝進 Kenyon 細胞、把螢光感測器裝進多巴胺神經元，然後往泡著腦的溶液裡加 ATP——**多巴胺神經元的末梢亮了起來，鈣升高、第二訊使 cAMP 也升高，而且加越多 ATP 反應越大。**

接下來要排除一種可能：訊號也許是繞路來的，Kenyon 細胞先叫醒某個中間神經元，那個中間神經元再去叫醒多巴胺神經元。作者加了**河豚毒素（TTX）**——它堵住產生動作電位所需的鈉通道，神經元因此沒辦法把電訊號沿著纖維傳到遠處。先做一次對照確認藥有效：往蕈狀體的樹突區（萼）噴乙醯膽鹼，正常情況下萼和葉都會亮，加了河豚毒素之後只剩萼亮、葉完全不亮，表示長距離傳遞確實被擋住了。**然後在同樣的條件下刺激 Kenyon 細胞，多巴胺神經元的反應沒有變小。** 作者據此主張這是一步到位的直接連結。

### 第三步：講的是哪一種話

神經元之間用化學物質溝通，不同細胞用不同的「語言」。作者把五種常見語言的阻斷劑一個一個丟進去（加上一組什麼都不加的對照，所以圖上有六根柱子），看哪一種會讓多巴胺神經元的反應變小。**只有阻斷「菸鹼型乙醯膽鹼受體」的那一種有效**，反應掉到大約一半。反過來驗證也成立：直接往多巴胺神經元的末梢噴乙醯膽鹼，它們強烈反應；在河豚毒素存在下再噴一次，反應還在。所以這些末梢自己身上就帶著乙醯膽鹼的受體。

這一步能成立，靠的是同一年前後另一篇論文的前提：Kenyon 細胞說的就是乙醯膽鹼這種話（[[s-barnstedt-2016-kc-cholinergic]]）。在那之前，教科書甚至認為蕈狀體不用乙醯膽鹼。

### 第四步：剪斷它，果蠅就學不好

到這裡為止，證明的都是「這條路存在而且能傳訊號」，還沒證明「果蠅需要它」。作者用 **RNA 干擾**把受體的量壓下去——這是一種讓特定基因的訊息被降解、蛋白質因此變少的技術——而且只在多巴胺神經元裡壓。受體有好幾種次單元，作者測了四種：壓低其中三種（α1、α4、α5），果蠅訓練後的表現都變差；壓低第四種（α6）沒有變差。最明顯的是 α4：**本來十隻裡約有九隻會躲開配過電擊的氣味，壓低之後掉到約七隻半。** 再換一個只標到單一型多巴胺神經元的品系重做，同樣變差。

### 第五步：把學生整個關掉，助教也安靜下來

最後一步反過來做。作者在 Kenyon 細胞裡放一個會把細胞「鎖住」的鉀離子通道（Kir2.1），讓它們沒辦法放電；為了不影響發育，這個通道平常被壓住，等果蠅羽化後升溫 16 小時才打開。然後把果蠅頭固定住、開一個小窗，在活體顯微鏡下一邊給氣味和電擊、一邊看多巴胺神經元末梢的鈣訊號。

結果有兩層。第一層：**訓練時多巴胺神經元的反應掉了大約一半**，而且不管只給氣味、只給電擊、還是兩個一起給，都掉。電擊那一項尤其出人意料——電擊的訊號本來就不該經過 Kenyon 細胞。第二層：就算什麼刺激都不給，多巴胺神經元平常也有一陣一陣的自發活動，而關掉 Kenyon 細胞之後，**這些自發活動的「次數」沒變、「每一陣的大小」變小了約三成五**。作者的說法是：Kenyon 細胞不是這些自發活動的來源，但它決定了每一陣能有多大。

### 代價：三個地方要打折

**第一，遙控器會漏電。** 作者自己發現，只帶 P2X2、沒有任何驅動的對照果蠅，加 ATP 時多巴胺神經元也有明顯反應，表示 P2X2 本來就微量出現在這些細胞裡。作者改用光遺傳學重做一遍當作驗證——但那些圖都在補充資料裡，本庫沒有取得。

**第二，河豚毒素擋的是「長距離傳遞」，不是「全部的間接路線」。** 它堵的是動作電位；如果中間神經元的末梢就在同一格裡，不需要動作電位也能釋放傳遞物質，河豚毒素就擋不住。本庫在 [[e-mecamylamine]] 已經為另一篇論文記過同型的問題。所以「直接連結」這個結論比論文寫得保留一些。

**第三，「正回饋放大多巴胺」這句話，沒有人量過多巴胺。** 全篇量的是鈣和 cAMP，不是多巴胺的釋放量。從鈣推到多巴胺，中間隔著一層沒被檢驗的假設。

**最後一段留給最容易被誤讀的一點。** 本篇**不是**說「痛的訊號其實來自 Kenyon 細胞」。電擊訊號仍然從別的地方進入多巴胺神經元；本篇主張的是 Kenyon 細胞扮演**放大器**——氣味來的時候把多巴胺神經元推得更用力，於是同一下電擊能寫下更深的記憶。放大器壞掉，果蠅還是學得會，只是學得比較差：各組的表現指數從約 0.8 掉到 0.5–0.72，沒有任何一組掉到零。**這是一篇關於「學得好不好」的論文，不是關於「學不學得會」的論文。**

---

## 專業文

### 一、概述

**主要問題：** 支配蕈狀體葉的多巴胺神經元（DAN）被當成只向 Kenyon 細胞（KC）的軸突單向輸入非制約刺激（US）訊號。本篇問：KC 的軸突是不是也回頭接到 DAN 的軸突上？若是，這條連結用什麼傳遞物質、對學習是不是必需、對 DAN 的自發活動有沒有影響？

**重要性：** 若 KC→DAN 存在且為正回饋，則「氣味（CS）」與「獎懲（US）」這兩條訊號在 DAN 這一端就不是獨立的——DAN 收到的 US 強度本身依賴於 CS 是否同時存在。這會動到巧合偵測的位置：主流模型把巧合偵測整個放在 KC 的 cAMP 串級上（Rutabaga 腺苷酸環化酶），本篇則讓 DAN 也成為一個 CS 與 US 交會的地點。

**發表當時的領域現狀（2017）：** 本篇引言把當時的共識整理成四條「準則」。第一，KC 突觸活動的調節是聯結式學習與記憶的基礎（Davis 1993、2011；Heisenberg 2003；Busto et al. 2010），KC 的樹突在萼接收約 180 顆嗅覺投射神經元的輸入，氣味表徵在 αβ、α′β′、γ 三大類 KC 上高度稀疏（Honegger et al. 2011），部分由 KC 與 GABA 性 APL 神經元之間的負回饋產生（Liu & Davis 2009；Lin et al. 2014a）。第二，KC 的調節走細胞內 cAMP 訊號，以 Rutabaga 腺苷酸環化酶為巧合偵測器（Davis 1993；[[s-tomchik-2009-camp-dynamics]]）。第三，21 類 MBON 的樹突在 15 個區室裡鋪開 KC 的軸突，學習改變氣味對特定 MBON 的驅動（Séjourné 2011；Pai 2013；Plaçais 2013；Bouzaiane 2015；[[s-hige-2015-heterosynaptic-plasticity]]；[[s-owald-2015-mbon-activity-behavior]]）。第四，DAN 被嫌惡或獎賞刺激活化，提供 US 輸入（Riemensperger 2005；[[s-mao-2009-dopaminergic-neuron-types]]；Liu 2012），支持證據有三：訓練時以 shibire 阻斷 DAN 損及獲得（Schwaerzel 2003）；dDA1 受體突變損及獲得、在 KC 表現可回復（Kim 2007；Qin 2012）；人工活化 DAN 配合氣味即可造出制約行為（Schroll 2006；Claridge-Chang 2009；Aso 2010、2012；[[s-burke-2012-octopamine-dopamine-reward]]；Liu 2012）。

引言接著自陳這個模型「過度簡化」，並舉了兩個 2015–2016 年的反例：[[s-perisse-2016-feedforward-inhibition-toggle]] 顯示 γ1pedc 區室的可塑性會經前饋抑制改變 β′2mp 與 γ5β′2a 的資訊流；[[s-hige-2015-heterosynaptic-plasticity]] 顯示不同 DAN 以不同規則驅動 KC→MBON 的改變（γ1pedc 只要 1 秒氣味，α2α′2 要 1 分鐘）。本篇把自己定位成第三個反例。

### 二、方法

```mermaid
flowchart TD
  A["果蠅飼養<br/>標準培養基、室溫<br/>雜交另置 25 °C、70% RH、12:12 光暗<br/>行為用 2–6 日齡"] --> B
  B["解剖學：功能性 GRASP<br/>syb::spGFP1-10（突觸前）＋ CD4::spGFP11（突觸後）<br/>兩個方向各做一次；免疫染色後共軛焦 10× 取像<br/>SIM：Zeiss ELYRA PS1（α2α′2，Video 1）"] --> C
  C["離體功能成像（浴液給藥）<br/>灌流 2 mL/min；ATP 給 30 s<br/>2 frames/s、10 min；Epac1（%ΔR/Ro）或 GCaMP3（%ΔF/Fo）"] --> D
  D["離體功能成像（局部噴藥）<br/>膠原蛋白酶 2 mg/mL 30 s；玻璃微吸管 ~5 µm 尖端<br/>藥液含 5 mM Texas red dextran 供光學監看<br/>噴 ACh 或 ATP 到 α2α′2 或萼"] --> E
  E["藥理阻斷<br/>預浸 10 min：mecamylamine（nAChR）、atropine（mAChR）<br/>CGP 35348（GABA）、S-MCPG（mGlu）、pimozide（DA/5-HT）<br/>＋ 1 µM TTX 用於排除多突觸"] --> F
  F["行為：標準嫌惡嗅覺制約<br/>每管約 60 隻；30 s 空氣 → 1 min CS+ 配 12 下 90 V 電擊<br/>→ 30 s 空氣 → 1 min CS−（無電擊）→ 30 s 空氣<br/>OCT 與 MCH；T 迷宮 2 min 選擇；讀數為 3 min-PI"] --> G
  G["活體成像（圖 4、圖 5）<br/>無麻醉吸入記錄槽、肉豆蔻酸黏眼、固定口器、開背側小窗<br/>Leica TCS SP5 II、25× 水鏡、488 nm 氬雷射、PMT 510–550 nm<br/>syt::GCaMP6s；3 min 紀錄，第 2 分鐘給刺激"] --> H
  H["Kir2.1 沉默 KC<br/>18 °C 飼養 → 羽化後 1–2 日轉 30 °C 共 16 hr → 回室溫、3 hr 內成像<br/>對照組全程留在 18 °C"] --> I
  I["量化與統計<br/>基線＝前 60 s 內每 10 s 分箱最小值的平均<br/>總活動＝刺激那一分鐘（60–120 s）的曲線下面積<br/>自發活動：10 min、2 frames/s，Berry 2012 演算法＋MATLAB peakfinder<br/>Prism 5、雙尾、α ＝ 0.05"]
```

**品系與試劑（方法節逐條）。** 驅動品系：`R13F02-gal4`（KC）、`R82C10-lexA`（Jenett et al. 2012）、`TH-gal4`（Friggi-Grelin et al. 2003）、`TH-lexA`（Berry et al. 2015）。**方法節的驅動品系只有這四條；`MB058B` 不在方法節裡**，只出現在結果正文與圖 3J 的圖說（見本頁五、19）。RNAi 取自 TRiP 收藏（Perkins et al. 2015），對照品系 **36303**（只有空的 attP40 著陸位、沒有 RNAi 插入，因此與各 RNAi 品系帶有同一個插入修飾），nAChR 的四條 RNAi 品系編號為 **28688、31985、25943、25835**——**論文沒有列出哪一條對應哪一個次單元**。其他轉殖品系：`uas-dicer2`、`lexAop-GFP::CD8`、`uas-tdTomato`、`uas-syb::spGFP1-10`、`lexAop-CD4::spGFP11`、`lexAop-epac1`、`uas-epac1`、`lexAop-P2X2`、`uas-P2X2`、`lexAop-GCaMP3.0`、`uas-GCaMP3`、`lexAop-syt::GCaMP6s`、`uas-GCaMP6f`、`uas-CsChrimson::TdTomato`、`lexAop-CsChrimson::TdTomato`、`uas-kir2.1`、`tub-gal80ts`。

**免疫染色與超解析度。** 一抗：兔抗 DsRed 1:1000（Clontech 632496）、鼠抗 GFP 1:1000（Sigma G6539，即 anti-GRASP）。二抗：抗兔 IgG-Alexa 488 1:800、抗鼠 IgG-Alexa 633 1:400。共軛焦 Leica TCS SP5 II，10× 物鏡，488 與 633 nm 激發。SIM 另加步驟：1% PFA/PAT3 室溫後固定 2 小時；PAT3 洗 2 小時 ×2；乙醇序列脫水（20、30、50、70、95、100、100%，每階 5 分鐘）；水楊酸甲酯隔夜透明化；18 × 18 mm 高精度蓋玻片、聚離胺酸塗層、前面朝下；Zeiss ELYRA PS1 取像，ImageJ 分析。

**生理鹽水（離體與活體同一配方）：** 103 mM NaCl、3 mM KCl、5 mM HEPES、1.5 mM CaCl₂、MgCl₂、26 mM NaHCO₃、1 mM NaH₂PO₄、10 mM 海藻糖、7 mM 蔗糖、10 mM 葡萄糖，pH 7.2。**MgCl₂ 沒有給濃度**（原文就是這樣排的，`？待查`）。

**光遺傳（只用於補充圖）。** 果蠅在暗中飼養，培養基補 0.2 mM 全反式視黃醛；羽化後改為 0.5 mM、養 2–5 日。617 nm 高功率 LED（Luxeon Rebel）經 0.5 mm 光纖置於眼旁，果蠅頭部處量得 1 mW/mm²；Arduino Uno 控制，40 Hz、每脈衝 10 ms、總長 200 ms（參數引 [[s-barnstedt-2016-kc-cholinergic]]）。雙光子顯微鏡成像以減少非專一光活化。

**睡眠監測。** Trikinetics DAM 系統，65 mm 單管，活動以 1 分鐘分箱，睡眠定義為至少 5 分鐘的靜止（引 Shaw et al. 2000）。

**統計。** Prism 5（Graphpad），全部雙尾，α ＝ 0.05。方法節寫「除非另有說明，**影像資料與 DAM 監測一律用無母數檢定，嗅覺記憶的比較則用母數檢定**，因為表現指數呈常態分布（引 Walkinshaw et al. 2015）」。**⚠️ 但五張記憶圖（3F–3J）的圖說全部寫的是 Kruskal-Wallis 單因子 ANOVA ＋ Dunn 事後比較，那是無母數檢定**（見第五節第 7 條）。

### 三、結果

#### 3.1 兩個方向的 GRASP 都發光，但兩份區室清單不一樣（圖 1）

作者先以 `TH-lexA>lexAop-CD8::GFP` 與 `R13F02-gal4>uas-tdTomato` 共標，確認 TH 品系支配的區室為 α′3、α3、α2α′2、γ1ped、γ1、γ2α′1 與 β2、β′2（八格，引 Berry et al. 2015；圖 1B）。接著做兩個方向的功能性 GRASP：

- **DAn 為突觸前**（`uas-syb::spGFP1-10` 在 TH-gal4、`lexAop-CD4::spGFP11` 在 R13F02-lexA）：上述**全部**區室都重建出螢光（圖 1D）。這是預期結果。
- **KC 為突觸前**（對調兩個構築）：正文寫「重建出**一模一樣**的區室表現樣式」，而括號裡實際列的是 **α′3、α3、α2α′2、γ1ped、γ1、γ2α′1 六格，另加 PAM β2β′2a 的微弱螢光**（圖 1E）。

**⚠️ 「一模一樣」與同一句話裡的兩份清單對不上：前者八格、後者六格加一處微弱訊號。** 這是單篇自身不一致，不需裁決（見第五節第 6 條）。

超解析度結構照明顯微鏡的三維重建在 α2α′2 看到界線分明的突觸點（Video 1，本庫未取得）。只表現 GRASP 其中一半的腦在相同條件下沒有訊號（圖 1—圖補充 1，本庫未取得）。

#### 3.2 刺激 KC 會在 DAN 的軸突末梢引起 cAMP 與鈣反應（圖 2A、2B）

以 ATP/P2X2 在離體腦中人工活化 KC，同時在 DAN 末梢記錄 Epac1（cAMP，%ΔR/Ro）與 GCaMP3（鈣，%ΔF/Fo）。四格都有劑量依賴的反應。2.5 mM ATP 下的峰值（**本頁從圖判讀，誤差約 ±3 個單位**）：

| 區室 | cAMP（%ΔR/Ro，圖 2A） | 鈣（%ΔF/Fo，圖 2B） |
|---|---:|---:|
| PPL1 α3 | 約 39 | 約 103 |
| PPL1 α′3 | 約 39 | 約 110 |
| **PPL1 α2α′2** | **約 67** | **約 138** |
| PPL1 γ2α′1 | 約 28 | 約 136 |

N ＝ 9–14（cAMP）、12–16（鈣）。反向實驗（刺激 DAN、看 KC）在補充圖裡：cAMP 隨 ATP 上升（圖 2—圖補充 2），**鈣反應量不到**（原文 "not shown"），作者說這與 [[s-tomchik-2009-camp-dynamics]] 一致，表示多巴胺受體在 KC 上只調 cAMP、不開離子通道。作者並指出 KC→DAN 引起的 cAMP「大約是反方向的兩倍」，但同一句就自陳「嚴格說來不可比」。

**控制組會漏。** 作者發現只帶 `uas-P2X2`、沒有驅動的對照果蠅，加 ATP 時 PPL1 也有顯著鈣反應（圖 2—圖補充 3A），判為 P2X2 在 PPL1 的漏表現；雖然低於實驗組，作者因此改用光遺傳學驗證（圖 2—圖補充 3B–E，本庫未取得）。

#### 3.3 TTX 不改變反應，作者據此主張單突觸（圖 2C–2F）

先驗證 TTX 有效：往萼局部噴 10 mM 乙醯膽鹼，萼與葉都有強烈鈣反應；加 1 µM TTX 後**葉的反應消失、萼的反應還在**（圖 2C、2D，N ＝ 7–10）。再以玻璃微吸管快速加壓把 5 mM ATP 噴到 α2α′2，量同格 DAN 的鈣反應：有無 TTX 沒有差別（圖 2E、2F：ATP 約 158、ATP＋TTX 約 205，p ＝ 0.4474，N ＝ 9–11，Mann-Whitney U）。光遺傳的平行結果在圖 2—圖補充 3D。

因為「功能成像反應與功能性 GRASP 的重組訊號」在 α2α′2 最大（原文逐字 "the functional imaging responses and functional GRASP reconstitution experiment showed the largest responses in the a2a'2 DAn"），其餘實驗都集中在這一型與這一格。**注意原文說的是「功能成像反應」而不只是 cAMP——而那個詞同時涵蓋 cAMP 與鈣，鈣那一半並不支持這個排序**（見本頁五、16）。

#### 3.4 連結是膽鹼性的，走菸鹼型受體（圖 3A–3E）

六組藥理條件下的 ATP/P2X2 誘發鈣反應（圖 3A，N ＝ 10–16，Kruskal-Wallis ＋ Dunn；**本頁從圖判讀**）：

| 條件 | 阻斷對象 | %ΔF/Fo（約） |
|---|---|---:|
| Control | — | 105 |
| **Mecamylamine 100 µM** | 菸鹼型 ACh 受體 | **55**（唯一顯著，p ＝ 0.0094） |
| Atropine | 蕈毒鹼型 ACh 受體 | 92 |
| CGP 35348 | GABA 受體 | 91 |
| S-MCPG | mGlu 受體 | 141 |
| Pimozide | 多巴胺／血清素受體 | 124 |

劑量抑制曲線以「有藥時的反應」對「洗脫十分鐘後的第二次反應」逐腦配對（圖 3B，N ＝ 10–16）：10 µM p ＝ 0.0916、100 µM p ＝ 0.0295、250 µM p ＝ 0.0005、500 µM p ＝ 0.002；換算成抑制百分比（圖 3B 右側曲線，從圖判讀）依序為約 17%、約 34%、約 65%、約 59%。正文寫「250 與 500 µM 達到最多六成的抑制」，並把達不到完全抑制歸因於 P2X2 的漏表現與洗脫不完全；補充的光遺傳實驗在 500 µM 下有 >85% 的抑制（圖 2—圖補充 3E，本庫未取得）。

反向驗證：往 α2α′2 的 DAN 軸突末梢局部噴乙醯膽鹼，鈣反應隨濃度上升，10 mM 與 100 mM 達最大（圖 3C、3D，N ＝ 6；從圖判讀：10⁻⁵ M 約 3、10⁻⁴ M 約 10、10⁻³ M 約 27、10⁻² M 約 238、10⁻¹ M 約 236）。在 1 µM TTX 存在下噴 10 mM 乙醯膽鹼，反應幅度沒有差別（圖 3E：約 335 對約 272，p ＝ 0.9372，N ＝ 6，Mann-Whitney U），作者據此主張 DAN 的軸突末梢自己帶有乙醯膽鹼的突觸後特化。

#### 3.5 在 DAN 裡敲低 nAChR 次單元會損及學習（圖 3F–3J）

以 `TH-gal4` 驅動四條 nAChRα RNAi，測訓練後三分鐘的嫌惡嗅覺記憶（圖 3F，N ＝ 12，對照為 TH-gal4 × 空著陸位品系 36303；本頁從圖判讀）：

| 基因型 | 3 min-PI（約） | 相對對照 | 顯著性 |
|---|---:|---:|---|
| Control（36303） | 0.825 | — | — |
| nAChRα1^RNAi^ | 0.715 | −13% | \* |
| **nAChRα4^RNAi^** | **0.575** | **−30%** | \* |
| nAChRα5^RNAi^ | 0.725 | −12% | \* |
| nAChRα6^RNAi^ | 0.75 | −9% | 不顯著 |

再逐一對兩組親代對照比較（圖 3G–3I，N ＝ 6，皆 Kruskal-Wallis ＋ Dunn，\*p < 0.05）：α1 為 0.855／0.71／0.855（TH-gal4/+ ／ 實驗 ／ RNAi/+），α4 為 0.77／0.50／0.80，α5 為 0.78／0.645／0.78。最後換成只標 PPL1-α′2α2 的 split-GAL4 `MB058B` 驅動 α4 RNAi（圖 3J，N ＝ 6）：0.745／0.61／0.72。

作者據此主張「這三個次單元表現在 DAN 的軸突上」，並寫「本研究行為實驗用的任何基因型，在氣味趨避與電擊趨避上都沒有顯著差異（**資料未顯示**）」。另以 DAM 系統測睡眠，各 RNAi 組與對照無差異（圖 3—圖補充 1，本庫未取得）。

#### 3.6 沉默 KC 會壓低 DAN 在訓練時的突觸前鈣反應（圖 4）

基因型 `R82C10-LexA/lexAop-sytGCaMP6s; R13F02-gal4/uas-kir2.1, tub-gal80ts`：18 °C 飼養、羽化後 1–2 日轉 30 °C 共 16 小時誘導 Kir2.1，對照組全程 18 °C。⚠️ **誘導的起點正文與圖說對不上**：正文寫 "switched **at eclosion** to 30˚C for 16 hr"（PDF 第 562 行），圖 4A 與圖 5A 的圖說寫 "**1–2 day old adults** were switched"（第 764、944 行）。本頁採圖說。單篇自身不一致，不需裁決。syt::GCaMP6s 把感測器綁在突觸小囊蛋白 synaptotagmin 的 C 端，讀的是突觸前鈣（引 [[s-cohn-2015-coordinated-neuromodulation]]）。量的是刺激那一分鐘（60–120 s）的曲線下面積（**本頁從圖判讀**）：

| 刺激 | 18 °C | 30 °C（Kir2.1） | 降幅 | p | N |
|---|---:|---:|---:|---|---|
| 氣味＋電擊（圖 4B） | 約 101 | 約 48 | 約 52% | 0.0009 | 10–12 |
| 只給氣味（圖 4C） | 約 104 | 約 63 | 約 39% | 0.0045 | 13–14 |
| 只給電擊（圖 4D） | 約 74 | 約 40.5 | 約 45% | 0.001 | 14 |

不帶 `uas-kir2.1` 的平行對照（圖 4E–4G）：約 113 對 87（p ＝ 0.3213）、約 89 對 76（p ＝ 0.3710）、約 79 對 57（p ＝ 0.5457）。**圖說沒有為 4E–4G 報告 N**（全文 `grep 'N = '` 共 18 處，沒有一處落在這三格；圖 5 的 N ＝ 11–13 屬於圖 5F–5I）。

作者指出訓練時 α2α′2 的反應形狀是「雙成分」的：一個快速適應的氣味反應，上面疊著電擊造成的尖峰；拆開來測後發現**兩個成分都被 Kir2.1 壓低**。

#### 3.7 沉默 KC 不改變自發活動的次數，但壓低每次的幅度（圖 5）

以 syt::GCaMP6s 連續記錄 α2α′2 軸突末梢 10 分鐘。作者先指出，用這個突觸前報告子看得到明顯的鈣瞬變，而先前用 GCaMP3 看不到（引 Berry 2012、2015、Cervantes-Sandoval 2016）。結果（**本頁從圖判讀**）：

| 讀數 | 18 °C | 30 °C（Kir2.1） | 變化 | p |
|---|---:|---:|---:|---|
| 每秒總活動量（圖 5C） | 約 60 | 約 33 | **−45%** | 0.0022 |
| 峰值個數（圖 5D） | 約 49 | 約 48 | −2% | 0.8380 |
| 平均峰值幅度（圖 5E） | 約 65 | 約 42 | **−35%** | 0.003 |

不帶 `uas-kir2.1` 的對照（圖 5F–5I，N ＝ 11–13）：每秒活動量約 47 → 約 55（**升** 17%，p ＝ 0.0822）、峰值個數約 50.5 → 約 49（p ＝ 0.9769）、平均峰值幅度約 61 → 約 71（**升** 16%，p ＝ 0.2237）。

作者的結論是「KC 的輸入塑造這陣慢性活動的幅度，但可能不是它的來源」。

### 四、討論

**主張一：DAN 同時是 KC 的突觸前與突觸後夥伴，構成軸突對軸突的互相突觸。** 證據是兩個方向的功能性 GRASP ＋ SIM 的突觸點 ＋ 離體功能連結。**這是全篇最強的一條**：形態與功能兩條線互相獨立，而且 GRASP 的陰性對照（只表現一半）有做。**弱點在 GRASP 本身只是鄰近標記**（本庫在 [[e-grasp]] 已記此限）；SIM 只看了一格、沒有量化突觸點數目；而電子顯微鏡層級的驗證要到同年的 [[s-takemura-2017-alpha-lobe-connectome]] 才有，本篇沒有引用它。

**主張二：KC→DAN 這一半是膽鹼性的。** 證據是六選一的藥理阻斷 ＋ 劑量抑制曲線 ＋ 直接噴乙醯膽鹼有反應。作者在結語自陳「我們在 DAN 同時看到 cAMP 與鈣反應，表示這條互相連結可能還有其他媒介」——**換句話說作者自己不認為乙醯膽鹼是唯一的傳遞物**。這一點在引用本篇時常被省略。對 DAN→KC 那一半，作者也自陳「不能排除與多巴胺共同釋放的其他傳遞物」。

**主張三：膽鹼性輸入是正常嗅覺學習所必需，作用可能是放大獲得時的多巴胺釋放。** 這是本篇被引用最多的一句，也是**論據最間接的一句**。行為上成立（三個次單元、兩套對照、一個單型品系），但「放大多巴胺釋放」是推論——全篇沒有量過多巴胺。作者用的字是 "possibly due to amplification"，引用時不應寫成「證明」。

**主張四：KC 的輸入塑造 DAN 的慢性活動幅度，但不產生它。** 依據是峰值個數不變、幅度下降。**這個「不產生」是從一個不顯著的結果推來的**（圖 5D，p ＝ 0.8380，沒有做等價性檢定），強度有限；但方向上有圖 5F–5I 的對照支持（見下）。

**主張五：DAN/KC/MBON 可能構成一個遞迴網路，是昆蟲腦整合感覺與決策的中心。** 這一段是推想，引的是 Berry 2015、[[s-cohn-2015-coordinated-neuromodulation]]、Waddell 2016、Lewis 2015、Person & Khodakhah 2016，沒有本篇自己的資料。

**作者自陳的但書。** 結語最後一段逐字寫：本篇與 [[s-barnstedt-2016-kc-cholinergic]] 都不能排除**非 KC 的膽鹼性輸入**對記憶獲得的貢獻；連結體計畫或許能解決，也或許只會揭露更多連結；這類研究凸顯了「必須超越連結體學，發展出能選擇性沉默或活化特定細胞之間特定突觸連結的工具」。

### 五、問題與限制

1. **P2X2 系統在 PPL1 有漏表現，作者自陳，而且與前人報告相反。** 只帶 `uas-P2X2` 的對照果蠅在加 ATP 時就有顯著鈣反應（圖 2—圖補充 3A）。**作者同一句明說這與 Yao et al. 2012 的報告相反**——那一篇報告在其他細胞型沒有漏表現（原文 "despite reports that no leaky expression occurs in other types of neurons"，PDF 第 216–217 行）。所以這不是一個已知的系統限制，而是本篇新發現的。這直接影響圖 2A、2B、2E、2F 與圖 3A、3B 的解讀——這六格都用 P2X2。作者的補救是光遺傳驗證，**而那些圖在補充資料裡，本庫沒有取得**，所以本庫無法自行核對補救是否成立。
2. **「刺激 DAN 時 KC 沒有鈣反應」是 "not shown" 的資料。** 原文逐字 "We failed to observe calcium responses in the KC axons when DAn were stimulated with increasing concentrations of ATP (not shown)"。這是一條陰性結論，沒有圖、沒有 N、沒有統計。
3. **「本研究各基因型的氣味與電擊趨避都沒有差異」同樣是 "data not shown"。** 感覺敏銳度對照是嗅覺制約實驗的標準必備項，本篇沒有把它畫出來。這使圖 3F–3J 的記憶缺陷無法由讀者自行排除感覺層面的解釋。
4. **RNAi 的敲低效率一條都沒有驗證。** 全文 `grep -i 'qPCR|efficien|validat|western'` 只有**兩處**命中，而且都與敲低效率無關：作者貢獻欄的 "Validation"，以及參考文獻 Perkins et al. 2015 的篇名（"...resources and validation"）。**（2026-12-07 驗收輪更正：本句原寫「零命中」，而同一句括號裡就列了一個命中。實質結論不變。）**`uas-dicer2` 列在品系表裡，但正文與圖說都沒說行為實驗的雜交有沒有用它。因此「α6 敲低沒有表型」不能讀成「α6 不參與」。
5. **四條 RNAi 品系與庫內另兩篇完全重疊，不是獨立樣本。** 本篇用的 28688、31985、25943、25835，全部落在 [[s-barnstedt-2016-kc-cholinergic]] 與 [[s-pribbenow-2022-postsynaptic-plasticity]] 共用的那組五條品系（28688、27671、31985、25943、25835）之內。三篇若踩到同一條無效或脫靶的品系，會一起錯。而且**三篇都沒有列出品系編號與次單元的對應**（見 [[numbers]]）。**2026-12-07 回查庫內四篇後發現，連用推論也補不上**：拿本篇與 Barnstedt 2016 的列舉順序去對，#25835 ＝ Dα6；拿 Pribbenow 2022 的去對，#25835 ＝ Dα7。**兩種推法牴觸，本庫無法判定**，已登記為 [[syn-contradictions]] 3.65。所以本篇「α6 敲低不影響記憶」這個陰性結果，連「它談的是哪個分子」都還沒定。
6. **⚠️ 圖 1 的「一模一樣」與同一句的清單對不上，但爭點比表面上窄。** DAn 為突觸前時是八格（含 β2、β′2），KC 為突觸前時列出六格加 PAM β2β′2a 的「微弱螢光」。**不過原文緊接著有一句把兩份清單收攏**：連結分布於「整條垂直葉與水平葉的外側部分」（"essentially across the entire vertical MB lobe and the lateral aspect of the horizontal lobe"，PDF 第 188–191 行）——而 β2／β′2 與 PAM β2β′2a 指的正是水平葉外側那一塊。**所以真正對不上的不是區室清單，而是強度措辭**：同一塊地方，一個方向寫 "all"，另一個方向寫 "minimal fluorescence"。單篇自身不一致，不需裁決。（2026-12-07 驗收輪收窄。）
7. **⚠️ 方法節宣告的統計策略與五張記憶圖實際用的檢定相反。** 方法節寫「嗅覺記憶的比較用母數檢定，因為 PI 呈常態分布」，而圖 3F–3J 的圖說一律是 Kruskal-Wallis ＋ Dunn（無母數）。方法節有「除非另有說明」的但書，圖說確實另有說明，所以不算違規；**但結果是全篇沒有任何一個記憶比較用到方法節特地舉證的那種檢定**。單篇自身不一致，不需裁決。
8. **圖 2D 沒有統計檢定，圖 3B 沒有指名檢定方法。** 圖 2 圖說末尾的「Mann-Whitney U」只能對應到 2F（唯一印了 p 值的那一格）；2D 是 7–10 條配對折線，沒有 p 值。圖 3B 是四組配對比較（同一顆腦，有藥 vs 洗脫），圖說給了四個 p 值卻沒說用什麼檢定；**若用的是 Mann-Whitney U，那是非配對檢定，用在配對資料上並不恰當**（`？待查`，圖說與方法節都沒寫）。
9. **圖 4E–4G 沒有報告 N。** 這三格是整個圖 4 的對照，而對照的樣本數缺漏會讓「不顯著」失去可解釋性（已 grep 全文 18 處 `N = ` 確認）。
10. **「阻斷 KC→DAN 造成 25% 的學習下降」這個數字不在本篇裡。** [[s-bennett-2021-rpe-model]] 以 ref 34 ＝ 本篇為出處，轉引了一個 25% 的學習下降（見 [[numbers]] 該列）。本頁全文搜過所有百分比（`grep -o '[0-9]*%'`），本篇出現的百分比只有乙醇序列（20/30/50/70/95/100%）、1% PFA、0.5% BSA/Triton、70% 相對濕度、>85% 抑制與「sixty percent」抑制——**本篇從未為學習缺陷報告過任何百分比**，只寫 "modestly impaired"。本頁從圖判讀的降幅是：圖 3F 的 α4 約 30%、圖 3G–3I 對兩組親代對照約 17%／約 35%／約 17%、圖 3J 約 18%。**25% 落在這個範圍內，但不對應任何一格**；它應該是 Bennett 等人自己的概括。引用時要寫成「Bennett 2021 轉引的概括值」，不要寫成「Cervantes-Sandoval 2017 報告 25%」。
11. **三處「不顯著」被當成「沒有差別」在用，而三處都沒有等價性檢定或檢定力分析。** 全文 `grep -i 'power analys|equivalen|effect size|a priori|blind|randomi|sample size'` 零命中。三處分別是：圖 2F（ATP 約 158 vs ATP＋TTX 約 205，p ＝ 0.4474，N ＝ 9–11——**加了 TTX 的那一組數值還高出約三成**）、圖 3E（約 335 vs 約 272，p ＝ 0.9372，N ＝ 6）、圖 5D（峰值個數，p ＝ 0.8380）。**前兩處正是「單突觸直接連結」這個主張的唯一支柱**，而它們是以「沒能拒絕虛無假設」立論的，樣本數又小。
12. **TTX 排除的是需要動作電位的多突觸路徑，不是全部的間接路徑。** 本篇用 P2X2 或 CsChrimson 直接打開 KC 末梢上的通道；在這種條件下，末梢不需要動作電位就能釋放傳遞物。若中介神經元的末梢也落在同一格內、以分級電位傳遞，TTX 擋不住它。**本庫在 [[e-mecamylamine]] 的陷阱第 4 條已為 [[s-takemura-2017-alpha-lobe-connectome]] 記過同型的問題**（該篇的補充圖直接顯示：只加 TTX 時 KC→MBON 的光遺傳反應仍然很強）。※ 推論：因此本篇的「單突觸」結論應讀成「不經由需要放電的中介神經元」，而不是「KC 的末梢直接接在 DAN 的末梢上」；論文沒有討論這個區別。不確定範圍：若 α2α′2 格內沒有分級傳遞的膽鹼性中介神經元，則兩種讀法等價，而這一點本庫無從判定（`？待查`）。
13. **圖 3B 的劑量抑制曲線沒有時序對照，而擬合曲線自己的下漸近線約 20%。** 這個設計是「同一顆腦先量有藥的反應，十分鐘後洗脫再量第二次」，所以**藥效與「第二次量總是比較大」這個時序效應完全混在一起**。10 µM 那一格（p ＝ 0.0916，不顯著）的折線整體仍往上，而換算出的抑制率約 17%；擬合曲線的低濃度平台落在約 20%。**論文沒有做「只換溶液、不加藥」的洗脫對照**，所以約 20% 的基準無法歸因。※ 推論：真正可歸因於 mecamylamine 的抑制約為 **40–45 個百分點**（250 µM 那一點從圖判讀為 62–65%，減去約 20% 的低濃度漸近線），而非報告的六成；依據是擬合曲線自己的兩個漸近線，不確定範圍不明，論文未算。**要給作者的公道是：這個方向的保留是作者自己寫下的**——第 364–365 行寫「我們認為沒有達到完全抑制，是因為 P2X₂ 的漏表現，也許還有洗脫不完全」（原文 'due to the leaky expression of P2X2 channel and perhaps incomplete washout'）。所以缺的不是對這個問題的察覺，是那一組對照本身。
14. **圖 4 的讀數不扣除自發活動，而同一篇的圖 5 顯示同一個操作讓自發活動降約 42%。** 圖 4 的量是 60–120 s 的曲線下面積，基線定義為前 60 秒每 10 秒分箱最小值的平均——**最小值的平均不是平均值**，所以自發的起伏整個留在曲線下面積裡。圖 5C 顯示 Kir2.1 讓同一型細胞的自發活動量降約 42%。兩個讀數用的是不同演算法（曲線下面積 vs Berry 2012 的每秒活動量與峰值偵測），論文從未並列。**本頁檢視圖 4B–4D 刺激前那一分鐘的軌跡，兩組大致重疊**（圖 4D 放大後尤其明顯），所以圖 4 的效果不太可能只是自發活動差異；**但論文沒有量化刺激前的窗口，所以誘發成分與自發成分各占多少無法從已發表的面板判定**（`？待查`）。
15. **圖 4 的對照（4E–4G）三格的趨勢方向與實驗組相同，圖 5 的對照（5F–5I）則相反。** 圖 4E–4G 的 30 °C 組分別低了約 23%、約 15%、約 28%（皆不顯著、N 未報告），方向與實驗組的約 52%、約 39%、約 45% 一致；圖 5G 與 5I 的 30 °C 組則分別**高了**約 17%（p ＝ 0.0822）與約 16%（p ＝ 0.2237），方向與實驗組相反。**所以同一套溫度流程的對照，在兩張圖裡給出相反的偏誤方向。** 圖說對兩者都寫「這些對照資料顯示 B–D／B 與 E 觀察到的差異需要 kir2.1 的表現」。※ 推論：圖 5 的對照確實加強了結論（溫度本身的偏誤與效果反向），圖 4 的對照則只能說「沒有達到顯著」，扣掉對照的趨勢後可歸因於 Kir2.1 的部分約為 29、24、17 個百分點；依據是兩組降幅相減，不確定範圍不明（對照的 N 未報告，無法算合併誤差）。
16. **「本篇把實驗集中在 α2α′2，因為它的反應最大」這個理由只在 cAMP 上成立。** 圖 2A 的 cAMP 峰值 α2α′2 約 67，次高的 α3／α′3 約 39（約 1.7 倍）；但圖 2B 的鈣峰值 α2α′2 約 138、γ2α′1 約 136，**兩者相差約 2%，在判讀誤差之內**。正文寫的是「功能成像反應與功能性 GRASP 重建都顯示 α2α′2 的 DAn 反應最大」。※ 推論：這個選擇對 cAMP 有據、對鈣沒有；論文沒有為任何一格做統計比較。
17. **藥理篩選裡兩組阻斷劑讓反應**升高**，正文完全沒提。** 圖 3A 的 S-MCPG（約 141）與 pimozide（約 124）都高於對照（約 105），分別高約 34% 與約 18%，而正文只寫「只有菸鹼型拮抗劑顯著**降低**反應」——這句話字面上沒錯，但讀者會以為另外四組都接近對照。**pimozide 擋的是多巴胺／血清素受體**，若 KC→DAN→KC 真是一個正回饋環，阻斷多巴胺受體理論上該讓環路增益下降；實際方向相反而且沒被討論。Dunn 事後比較只標了 control–mecamylamine 這一對，其餘各對有沒有做、結果如何，圖說沒寫。
18. **本篇從未說明 `R82C10-lexA` 標到哪些細胞。** 它在全文出現 8 次，7 次是基因型字串，1 次是品系表裡的「R82C10-lexA (Jenett et al., 2012)」——**沒有表現樣式圖、沒有細胞型清單、沒有引用任何把它定性為 PPL1-α′2α2 驅動品系的文獻**。而圖 4 與圖 5（兩張活體圖、全篇唯一的活體資料）完全靠它來指認「α2α′2 DAn」。**本庫可以從外部補上這一塊**：[[e-ppl1-alpha2alpha2]] 記載 [[s-huang-2024-dopamine-memory-dynamics]] 延伸圖 13 以 `R82C10-LexA` 驅動 jGCaMP7b 做這一型的鈣成像——也就是七年後有獨立來源用同一條品系標同一型細胞。本篇自己沒有提供這個保證。
19. **`MB058B` 同樣沒有在本篇裡被定性。** 正文只說「用一個 split-gal4 驅動品系 MB058B，把 nAChRα4 的敲低限制在 **α′2 α′2** PPL1 神經元」——**這個區室名是錯字**，全篇其他地方一律寫 α2α′2。本庫的 [[e-ppl1-alpha2alpha2]] 記載 MB058B 在 Aso 2014a 表 1 被列為這一型的品系，[[s-takemura-2017-alpha-lobe-connectome]] 圖 8D 也確認它只標這一型。
20. **圖 3B 右側曲線的縱軸標籤拼錯：印的是 "% of inhiboition"。** 不影響結論，但逐字引用圖例時要注意。
21. **（本頁稽核出來、論文沒處理的一條）正回饋的「正」字，本篇其實只驗證了一個方向的一半。** 要成立一個正回饋環，需要兩件事都為真：(a) KC 活動↑ → DAN 活動↑；(b) DAN 活動↑ → KC 在該格的輸出↑。本篇對 (a) 給了直接證據（圖 2、圖 4、圖 5）。**對 (b)，本篇不但沒有證據，而且它自己的資料指向相反方向**——刺激 DAN 時 KC 的 cAMP 上升但**鈣完全沒有反應**（第五節第 2 條），而本庫多篇的核心結論正是「多巴胺讓該格的 KC→MBON 輸出**變弱**」（[[c-kc-mbon-plasticity]]、[[s-hige-2015-heterosynaptic-plasticity]]）。**若 DAN 的作用是壓低同格 KC 的輸出，那麼 KC→DAN 這條線構成的是負回饋，不是正回饋。** 本篇把「正」字建立在「DAN 放更多多巴胺 → 增強訊號更強 → 記憶更深」這條鏈上，也就是把回饋的下游定義成「記憶的寫入量」而不是「KC 的輸出」；**這兩種定義在同一頁上混用，而論文沒有分辨。** 同一個張力在 [[s-takemura-2017-alpha-lobe-connectome]] 的主張六裡是反過來講的：該篇從同一條解剖連結推出**負回饋**（KC→DAN 若與 KC→MBON 一起變弱，重複訓練時 DAN 的反應會下降，學習曲線因而趨於平台）。**兩篇對同一條解剖連結給出相反符號的功能預測，而兩篇都沒有量過重複訓練下 KC→DAN 的強度變化。** 已登記為 [[syn-contradictions]] 3.64。

### 六、未來

**論文自陳的方向。** 作者只留了一個明確的方向，而且是方法學的：現有工具只能沉默或活化整顆細胞，無法選擇性地關掉**兩顆特定神經元之間的特定突觸**而不影響同一顆細胞的其他功能；作者認為這類工具是分辨「KC 的膽鹼性輸入」與「其他膽鹼性輸入」的必要條件。作者也點名連結體計畫（引 Bargmann & Marder 2013）可能有幫助，但同時說它「也可能只是繼續揭露更多難以理解的連結與複雜性」。

**本庫關注的後續。** 本篇留下的開口，庫內已有三篇接手，但沒有一篇把它補完：

- **解剖那一側由 [[s-takemura-2017-alpha-lobe-connectome]] 接手**（同年，雙方互不引用）：α 葉三格的逐突觸計數顯示 KC→DAN 比 DAN→KC 多（α3 是 5,037 對 2,982、α1 是 3,054 對 2,011），正好是本篇功能結果的解剖基礎。**但兩篇對這條連結的功能預測符號相反**（見第五節第 21 條）。
- **「DAN 的氣味反應會不會隨訓練改變」由 [[s-dylla-2017-trace-conditioning-dan-plasticity]] 接手**（同年）：該篇在 γ、β′ 葉看到 DAN 對受訓氣味的相對增強，並以排除法把來源指向 KC→DAN 突觸。本篇讓那條排除法的前提（這種突觸存在而且有功能）從假說變成實驗事實，**但本篇做的是 α2α′2、量的是絕對反應、操作的是整群 KC 的輸出**，不能直接驗證 Dylla 的推論。[[syn-contradictions]] 3.16 的「算解決」條件（阻斷 KC→DAN 的傳遞、看相對增強會不會消失）仍未被滿足。
- **受體次單元那一側由 [[s-yamagata-2026-nachr-dan-odor-choice]] 接手**（九年後）：該篇在 **PAM** 群收斂到 Dα1，顯示敲低後氣味誘發的末梢鈣訊號變弱、糖誘發的大致保留，行為上只在兩氣味二選一時變差。**本篇做的是 TH-GAL4 涵蓋的 DAN（以 PPL1 為主）與 MB058B 的 PPL1-α′2α2，兩篇的下游細胞群不同**，所以不是互相驗證，是兩個獨立的發現（見 [[e-nachr]] 的陷阱第 2 條）。

**尚未被回答的。** (1) 多巴胺的釋放量從未被量過：本篇全部讀數是鈣與 cAMP，「放大多巴胺釋放」是推論；庫內有 [[s-handler-2019-dopamine-receptor-timing]] 用過 VMAT-pHluorin 這類釋放感測器，但沒有人把它用在 KC→DAN 的操作上。(2) KC→DAN 的突觸本身會不會隨學習改變強度——這正是 Takemura 2017 主張六與 Dylla 2017 共同指向的問題，而且是第五節第 21 條那組相反預測的裁決點。(3) 本篇只測訓練後三分鐘的記憶；**較長時程（2 小時、24 小時）的記憶需不需要這條回饋，全篇沒有測**。(4) 獎賞學習那一側完全沒做：本篇的行為全部是嫌惡制約。

---

## 圖

### 圖 1：KC 與 PPL1 多巴胺神經元構成軸突對軸突的互相突觸

![Figure 1：蕈狀體十五個區室的示意圖，以及兩個方向的功能性 GRASP](../../assets/cervantes-sandoval2017-fig1.jpg)

<small>圖片出處：Cervantes-Sandoval I, Phan A, Chakraborty M, Davis RL. *eLife* 6:e23789 (2017)，Figure 1。© 2017 Cervantes-Sandoval et al.，**CC BY 4.0**（可自由使用與散布，須標明原作者與出處）；全文見 [PMC5425253](https://pmc.ncbi.nlm.nih.gov/articles/PMC5425253/)。</small>

> **原圖說（Figure 1）：** KC and DAn PPL1 neurons form axoaxonic reciprocal synapses. (**A**) Diagram of 15 discrete compartments that divide the MB lobes according to the DAn pre- and MBOn postsynaptic innervation pattern. (**B**) Co-labeling of the MB lobes using *R13F02-gal4* to drive *uas-tdtomato* expression and *TH-lexA* to drive *lexAop-CD8::GFP* expression. Lobe areas that remain primarily green receive less or no innervation from the PPL1 cluster of DAn compared to those that are white. (**C**) Diagram of trans-synaptic fluorescence reconstitution. Synaptic syb::spGFP1-10 is expressed in the presynaptic neuron along with spGFP11 in the putative postsynaptic counterpart. GFP reconstitution occurs only if synaptic connectivity exists. (**D**) GFP reconstitution when syb::spGFP1-10 is expressed in DAn. (**E**) GFP reconstitution when syb::spGFP1-10 is expressed in KC.

**圖說中譯：** KC 與 PPL1 多巴胺神經元構成軸突對軸突的互相突觸。(**A**) 依 DAn 的突觸前支配樣式與 MBOn 的突觸後支配樣式，把蕈狀體葉分成 15 個離散區室的示意圖。(**B**) 以 *R13F02-gal4* 驅動 *uas-tdtomato*、*TH-lexA* 驅動 *lexAop-CD8::GFP* 共標蕈狀體葉。維持主要為綠色的葉區，受到 PPL1 群 DAn 的支配比呈白色者少或沒有。(**C**) 跨突觸螢光重建的示意圖。突觸型 syb::spGFP1-10 表現在突觸前神經元，spGFP11 表現在推定的突觸後對手。只有在突觸連結存在時才會重建出 GFP。(**D**) syb::spGFP1-10 表現在 DAn 時的 GFP 重建。(**E**) syb::spGFP1-10 表現在 KC 時的 GFP 重建。

**解讀：**

- **A 圖的 15 格可以逐格數清楚，而且數得出來**：γ 葉 γ1–γ5 五格、α′/β′ 葉 α′3／α′2／α′1／β′1／β′2 五格、α/β 葉 α3／α2／α1／β1／β2 五格，合計 15。本頁逐格對照過圖上的標籤。這與 [[s-aso-2014-mb-architecture]] 的分格一致，本篇沒有重新定義。
- **B 圖的顏色與螢光蛋白的名字是對調的，這是全圖最容易誤讀的地方。** 圖下的基因型字串以洋紅色印 `TH-LexA/LexAop-CD8::GFP`、以綠色印 `R13F02-gal4/uas-tdTom`——也就是 **GFP 顯示成洋紅、tdTomato 顯示成綠色**。圖說「維持綠色的葉區受 PPL1 支配較少」只有在這個對調之下才講得通（綠 ＝ 只有 KC、白 ＝ 兩者重疊）。論文沒有提醒這件事。
- **D 與 E 的清單不一樣，而正文說「一模一樣」。** 正文為 D 列的是「上述全部區室」（八格：α′3、α3、α2α′2、γ1ped、γ1、γ2α′1、β2、β′2），為 E 列的是六格加 PAM β2β′2a 的「微弱螢光」。**兩份清單在同一句話裡，字面上就對不上**（⚠️ 單篇自身不一致）。
- **E 圖的訊號目視比 D 強、範圍也略大，而全篇沒有量化過任何 GRASP 的強度。** 這很要緊，因為 GRASP 的亮度同時取決於兩個驅動品系的表現量與兩個構築的拷貝數，兩個方向的實驗用的是不同的驅動—構築組合（D 是 TH-gal4 送 syb::spGFP1-10、R13F02-lexA 送 spGFP11；E 反過來）。**「哪個方向的突觸比較多」這個問題，本圖回答不了**；要到 [[s-takemura-2017-alpha-lobe-connectome]] 的電子顯微鏡計數才有數字（α3 的 KC→DAN 5,037 對 DAN→KC 2,982）。
- **這張圖沒有陰性對照在版面上。** 只表現 GRASP 一半的陰性對照在圖 1—圖補充 1，本庫未取得。對 GRASP 這種「鄰近即發光」的方法，陰性對照的強度決定整張圖的可信度，而讀者在主圖上看不到它。

### 圖 2：互相突觸在功能上是通的，而且 TTX 不改變它

![Figure 2：ATP/P2X2 刺激 KC 在四型 PPL1 引起 cAMP 與鈣反應；TTX 對照](../../assets/cervantes-sandoval2017-fig2.jpg)

<small>圖片出處：Cervantes-Sandoval I, Phan A, Chakraborty M, Davis RL. *eLife* 6:e23789 (2017)，Figure 2。© 2017 Cervantes-Sandoval et al.，**CC BY 4.0**；全文見 [PMC5425253](https://pmc.ncbi.nlm.nih.gov/articles/PMC5425253/)。</small>

> **原圖說（Figure 2）：** KC and DAn PPL1 neurons axoaxonic reciprocal synapses are functional. (**A**) Cyclic AMP responses in DAn (α3, α′3, α2α′2 and γ2α′1) to artificial stimulation of KC using ATP/P2X₂ system. The solid line of each trace represents the mean and shaded area represents ± SEM at various concentrations of ATP used in the experiment. Cyclic AMP accumulation was observed in the axons of the DAn that innervate all of the MB lobe compartments that were recorded. *N* = 9–14. (**B**) Calcium responses in DAn (α3, α′3, α2α′2 and γ2α′1) to artificial stimulation of KC using ATP/P2X₂ system. … *N* = 12–16. (**C**) Diagram of the experimental setup. A micropipette was used to focally apply ACh to the calyx of the MB while imaging in both the calyx and MB lobes. (**D**) Calcium responses in both calyx and lobes of the KC to ACh application in the presence (red) or absence (black) of 1 µM TTX. TTX blocked the responses in the lobes but not the calyx, indicating that TTX was functional in blocking action potentials. *N* = 7–10. (**E**) Diagram of the experimental setup. A micropipette was used to focally apply 5 mM ATP to the α2α2′ compartment of MB while recording calcium responses in α2α′2 DAn. (**F**) Calcium responses in α2α′2 DAn in the presence (red) or absence (gray) of 1 µM TTX. TTX was without significant effect, indicating that the artificial activation of KC fibers were capable of evoking responses in DAn axon terminals through local, mono-synaptic transmission. *N* = 9–11. Data were analyzed using Mann-Whitney U non-parametric test. Bars represent the means ± SEM.

**圖說中譯：** KC 與 PPL1 多巴胺神經元的軸突對軸突互相突觸在功能上是通的。(**A**) 以 ATP/P2X₂ 系統人工刺激 KC 時，DAn（α3、α′3、α2α′2 與 γ2α′1）的環腺苷酸反應。每條軌跡的實線為平均、陰影為 ± SEM，對應實驗中使用的各種 ATP 濃度。所記錄的全部蕈狀體葉區室，其 DAn 軸突都觀察到環腺苷酸累積。*N* ＝ 9–14。(**B**) 同樣刺激下的鈣反應，*N* ＝ 12–16。(**C**) 實驗裝置示意圖：以微吸管把乙醯膽鹼局部施加到蕈狀體的萼，同時在萼與葉成像。(**D**) 在有（紅）或無（黑）1 µM TTX 時，萼與葉的 KC 對乙醯膽鹼的鈣反應。TTX 阻斷了葉而非萼的反應，表示 TTX 確實阻斷了動作電位。*N* ＝ 7–10。(**E**) 實驗裝置示意圖：以微吸管把 5 mM ATP 局部施加到蕈狀體的 α2α2′ 區室，同時記錄 α2α′2 DAn 的鈣反應。(**F**) 在有（紅）或無（灰）1 µM TTX 時 α2α′2 DAn 的鈣反應。TTX 沒有顯著效果，表示人工活化 KC 纖維能經由局部的單突觸傳遞在 DAn 軸突末梢引發反應。*N* ＝ 9–11。資料以 Mann-Whitney U 無母數檢定分析。長條為平均 ± SEM。

**解讀：**

- **A 與 B 的時間軸差了六倍，而兩排圖上下並排。** A 排的比例尺是 60 秒，B 排是 10 秒。cAMP 的確比鈣慢，但**視覺上兩排的峰形寬度相近，純粹是因為時間軸被壓縮了**。比較兩排的動力學之前要先看比例尺。
- **「α2α′2 反應最大」在 cAMP 上成立、在鈣上不成立。** 2.5 mM ATP 的峰值（本頁從圖判讀）：cAMP 為 α2α′2 約 67 對次高的 α3／α′3 約 39，差約 1.7 倍；鈣為 α2α′2 約 138 對 γ2α′1 約 136，**差約 2%**。正文把實驗集中在 α2α′2 的理由寫的是「功能成像反應與功能性 GRASP 都最大」，**但鈣這一半不支持這句話**，而且全圖沒有做過任何跨區室的統計比較。
- **D 圖是全篇唯一連 *p* 值都沒有印的量化面板。**（圖 3B 也是配對折線圖，而且印了四個 *p* 值、只是沒指名檢定；圖 3D 是柱狀圖，只有 SEM 誤差棒、同樣沒有檢定。**2026-12-07 驗收輪更正：本行原寫「全篇唯一的配對折線圖，也是唯一沒有統計檢定的量化面板」，兩個「唯一」都不成立。**）7–10 條折線逐腦連接「萼」與「葉」。黑色（只有 ACh）那組葉端最低約 30、最高約 210，分布很散；紅色（ACh＋TTX）那組葉端全部壓到約 25 以下。圖說寫「TTX 阻斷了葉的反應」，從圖上看是壓到接近零而非精確為零。**沒有 p 值**——這一格的說服力完全靠視覺。
- **紅組與黑組的萼端分布也不同**（紅約 120–200、黑約 45–285），這兩組是不同的腦，不是同一顆腦的前後比較。所以這張圖驗證的是「TTX 存在時葉不反應」，不是「TTX 讓葉的反應下降了多少」。
- **F 圖的方向值得注意：加了 TTX 的那一組平均還**高**約三成**（約 158 對約 205），p ＝ 0.4474。圖說把它寫成「TTX 沒有顯著效果」。**以 N ＝ 9–11 與這樣的離散度，這個檢定對中等大小的真實效果幾乎沒有分辨力**；要主張「沒有差別」需要等價性檢定，論文沒有做（第五節第 11 條）。
- **這張圖排除的是「需要動作電位的多突觸」，不是「全部的間接路徑」。** 見第五節第 12 條與 [[e-mecamylamine]] 的陷阱第 4 條。

### 圖 3：連結是膽鹼性的，而且學習需要它

![Figure 3：藥理阻斷、mecamylamine 劑量曲線、ACh 劑量反應與五組 nAChR RNAi 的行為](../../assets/cervantes-sandoval2017-fig3.jpg)

<small>圖片出處：Cervantes-Sandoval I, Phan A, Chakraborty M, Davis RL. *eLife* 6:e23789 (2017)，Figure 3。© 2017 Cervantes-Sandoval et al.，**CC BY 4.0**；全文見 [PMC5425253](https://pmc.ncbi.nlm.nih.gov/articles/PMC5425253/)。</small>

> **原圖說（Figure 3）：** Connections between KC and DAn are cholinergic. (**A**) Calcium responses in α2α′2 DAn to stimulation of KC using the ATP/P2X₂ system in presence of inhibitors to nACh receptors (100 µM mecamylamide), mACh receptors (atropine), GABA receptors (CGP 35348), mGlu receptors (S-MCPG) and dopamine/serotonin receptors (pimozide). *N* = 10–16. Data were analyzed with Kruskal-Wallis one-way ANOVA and Dunn's multiple comparison test. Bars represent the means for calcium response ± SEM. (**B**) Dose-response plots to increasing concentrations of mecamylamide comparing the responses in the presence of the inhibitor to a second response recorded after a ten-minute washout. *N* = 10–16. (**C**) Diagram of the experiment setup. A micropipette was used to focally apply ACh to α2α′2 DAn axonal terminals while recording calcium responses. (**D**) Calcium dose-response curve in α2α′2 DAn terminals to focal application of increasing concentrations of ACh. *N* = 6. Error bars represent SEM. (**E**) Calcium responses to focal application of 10 mM ACh to α2α′2 DAn axons in the presence (red) or absence (black) of 1 µM TTX. *N* = 6. … (**F**) Three-minute aversive olfactory memory of flies expressing RNAi transgenes to different nAChRα subunits in DAn using *TH-gal4*. *N* = 12. … \**p*<0.05. … (**G**–**I**) Three-minute aversive olfactory memory of flies expressing an RNAi transgene to *nAChRα1* / *nAChRα4* / *nAChRα5* compared to the parental controls, *TH-gal4/+* and *nAChRαX^RNAi^/+*. *N* = 6. … (**J**) Three-minute aversive olfactory memory of flies expressing an RNAi transgene to *nAChRα4* in α2α′2 PPL1 neurons compared to the parental controls, *MB058B-split-gal4/+* and *nAChRα4^RNAi^/+*. *N* = 6. …

**圖說中譯：** KC 與 DAn 之間的連結是膽鹼性的。(**A**) 在菸鹼型 ACh 受體（100 µM mecamylamide）、蕈毒鹼型 ACh 受體（atropine）、GABA 受體（CGP 35348）、mGlu 受體（S-MCPG）與多巴胺／血清素受體（pimozide）阻斷劑存在下，以 ATP/P2X₂ 系統刺激 KC 時 α2α′2 DAn 的鈣反應。*N* ＝ 10–16。以 Kruskal-Wallis 單因子 ANOVA 與 Dunn 多重比較檢定分析。長條為鈣反應平均 ± SEM。(**B**) 對遞增濃度 mecamylamide 的劑量反應圖，比較有抑制劑時的反應與洗脫十分鐘後記錄的第二次反應。*N* ＝ 10–16。(**C**) 實驗裝置示意圖：以微吸管把乙醯膽鹼局部施加到 α2α′2 DAn 的軸突末梢，同時記錄鈣反應。(**D**) α2α′2 DAn 末梢對遞增濃度乙醯膽鹼局部施加的鈣劑量反應曲線。*N* ＝ 6。誤差棒為 SEM。(**E**) 在有（紅）或無（黑）1 µM TTX 時，對 α2α′2 DAn 軸突局部施加 10 mM 乙醯膽鹼的鈣反應。*N* ＝ 6。(**F**) 以 *TH-gal4* 在 DAn 表現不同 nAChRα 次單元 RNAi 的果蠅，其三分鐘嫌惡嗅覺記憶。*N* ＝ 12。\**p* < 0.05。(**G**–**I**) 表現 *nAChRα1*／*nAChRα4*／*nAChRα5* RNAi 的果蠅，與兩組親代對照 *TH-gal4/+* 及 *nAChRαX^RNAi^/+* 比較的三分鐘嫌惡嗅覺記憶。*N* ＝ 6。(**J**) 以 *MB058B* 把 *nAChRα4* RNAi 限制在 α2α′2 PPL1 神經元的果蠅，與親代對照 *MB058B-split-gal4/+* 及 *nAChRα4^RNAi^/+* 比較的三分鐘嫌惡嗅覺記憶。*N* ＝ 6。

**解讀：**

- **A 圖有兩根柱子高於對照，而正文一個字都沒提。** S-MCPG 約 141、pimozide 約 124，對照約 105（本頁從圖判讀）。正文的句子「只有菸鹼型拮抗劑**顯著降低**反應」字面上成立，但讀者多半會讀成「其餘四組都和對照差不多」。**pimozide 那一根尤其值得追問**：它擋的是多巴胺／血清素受體，而本篇主張這裡有一個 KC↔DAN 的正回饋環；擋掉多巴胺受體理論上該讓環路增益下降，實測方向相反。
- **A 圖只標了一對顯著性。** Dunn 多重比較是「全部對全部」或「全部對對照」都可以做的，圖上只畫了 control–mecamylamine 那一條線。其餘各對的結果沒有報告。
- **B 圖的設計把藥效與時序混在一起，而擬合曲線自己承認了這一點。** 四個配對面板一律是「左＝有藥、右＝洗脫後」，所以第二次測量永遠在後。10 µM 那一格的折線整體往上（p ＝ 0.0916），換算出的抑制率仍有約 17%；右側擬合曲線的低濃度平台落在約 20%。**沒有「只換溶液」的洗脫對照**，所以這約 20% 無法歸因（第五節第 13 條）。
- **B 圖的四組 p 值沒有標明檢定方法。** 這是配對設計（同一顆腦），圖 3 圖說裡唯一指名的檢定是 (A) 的 Kruskal-Wallis 與 (E) 的 Mann-Whitney U，而後者是非配對檢定。`？待查`
- **D 圖的曲線在一個對數單位內跳了約九倍**（10⁻³ M 約 27 → 10⁻² M 約 238），非常陡。**而 10 mM–100 mM 的乙醯膽鹼是極高的濃度**；局部加壓噴射到達受體時的實際濃度未知，論文沒有估算。要注意這是「點在末梢上的劑量反應」，不能當成生理條件下突觸間隙的濃度。
- **D 與 E 對同一個刺激給出差約四成的平均值。** 兩格都是 N ＝ 6、都是往 α2α′2 DAn 末梢局部噴 10 mM 乙醯膽鹼：D 的平台約 238，E 的對照柱約 335。兩者是不同批實驗，論文沒有並列，也沒有說明（⚠️ 單篇自身不一致，不需裁決）。
- **F 圖是全圖最容易被過度解讀的一格：α5（約 0.725，顯著）與 α6（約 0.75，不顯著）的柱高只差約 0.025。** 「α6 不參與」這個結論，實際上建立在一個比柱子誤差棒還小的差距上，而且沒有敲低效率的驗證（第五節第 4 條）。正文寫的是 "but not nAChRα6"，語氣比資料強。
- **G–J 的灰白配色在 J 這一格對調了。** G–I 的兩組親代對照是「灰（driver/+）、白（RNAi/+）」，J 則是「白（MB058B/+）、灰（RNAi/+）」。逐格比較柱高時要看標籤，不要看顏色。
- **把 F 與 H、J 並排可以算出一個論文沒算的量。** α4 敲低在廣泛驅動下（TH-gal4，對兩組親代對照，圖 3H）降約 35%；限制到單一型（MB058B，圖 3J）降約 18%。※ 推論：α2α′2 這一型大約撐起廣泛驅動效果的一半。依據是兩格降幅相除（0.18/0.35 ≈ 0.51）；**不確定範圍大**——兩格的對照基線不同、是不同批實驗、N 都只有 6、論文沒有做跨圖比較，而且 TH-GAL4 依 [[s-mao-2009-dopaminergic-neuron-types]]（同一實驗室）涵蓋全部 12 顆抗 TH 陽性的 PPL1 但只涵蓋約 13 顆 PAM（抗 TH 陽性者約 100 顆），本篇從未說明這一點。
- **沒有一組掉到零。** 最重的 α4（圖 3H）仍有約 0.50 的表現指數。這是「學得差」而不是「學不會」，本頁科普文最後一段也強調了這一點。

### 圖 4：沉默 KC 壓低訓練時 DAN 的突觸前鈣反應

![Figure 4：Kir2.1 沉默 KC 後，α2α′2 DAn 對氣味＋電擊、只有氣味、只有電擊的反應](../../assets/cervantes-sandoval2017-fig4.jpg)

<small>圖片出處：Cervantes-Sandoval I, Phan A, Chakraborty M, Davis RL. *eLife* 6:e23789 (2017)，Figure 4。© 2017 Cervantes-Sandoval et al.，**CC BY 4.0**；全文見 [PMC5425253](https://pmc.ncbi.nlm.nih.gov/articles/PMC5425253/)。</small>

> **原圖說（Figure 4）：** KC input is required for normal DAn synaptic release during learning. (**A**) Diagram of the experimental setup. Flies of the indicated genotype were reared at 18 °C and then 1–2 day old adults were switched to 30 °C to induce *kir2.1* channel expression in KC for 16 hr. … (**B**) Calcium responses in α2α′2 DAn during aversive olfactory training (odor+shock) in flies with (red) or without (black) *kir2.1* expression in KC. *N* = 10–12. … Bars represent the mean ± SEM of the area under the curve during the one minute of conditioning (the 60–120 s imaging time window). (**C**) … during odor delivery … *N* = 13–14. (**D**) … during 12 shock pulses delivery … *N* = 14. … (**E**–**G**) Parallel data to panels **B**–**D** but using flies without the *kir2.1* transgene. These control data show that the differential responses observed in panels **B**–**D** require the *kir2.1* expression.

**圖說中譯：** 學習期間正常的 DAn 突觸釋放需要 KC 的輸入。(**A**) 實驗裝置示意圖。所示基因型的果蠅在 18 °C 飼養，羽化後 1–2 日的成蟲轉到 30 °C 共 16 小時以誘導 KC 的 *kir2.1* 通道表現。(**B**) 在 KC 有（紅）或沒有（黑）*kir2.1* 表現的果蠅上，嫌惡嗅覺訓練（氣味＋電擊）期間 α2α′2 DAn 的鈣反應。*N* ＝ 10–12。長條為制約那一分鐘（60–120 秒成像時間窗）曲線下面積的平均 ± SEM。(**C**) 同上，給氣味期間，*N* ＝ 13–14。(**D**) 同上，給 12 下電擊脈衝期間，*N* ＝ 14。(**E**–**G**) 與 **B**–**D** 平行的資料，但用的是不帶 *kir2.1* 轉殖基因的果蠅。這些對照資料顯示 **B**–**D** 觀察到的差異需要 *kir2.1* 的表現。

**解讀：**

- **最值得注意的一格是 D，不是 B。** 電擊訊號照理不經過 KC，而沉默 KC 讓電擊誘發的 DAN 突觸前鈣下降了約 45%（約 74 → 約 40.5，p ＝ 0.001）。作者自己用的詞是 "Surprisingly"。**這表示 KC 的輸入不只在氣味出現時起作用，它墊高了 DAN 對任何輸入的反應**——這與圖 5 的「幅度變小但次數不變」一致。
- **對照三格的趨勢方向與實驗組相同。** E–G 的 30 °C 組分別低約 23%、約 15%、約 28%，雖然都不顯著。圖說寫「這些對照資料顯示 B–D 的差異需要 kir2.1 的表現」——**嚴格說，不顯著只代表「沒驗出差異」，不代表「沒有差異」**，而且這三格**沒有報告 N**（全文確認）。※ 推論：扣掉對照的趨勢後，可歸因於 Kir2.1 的部分約為 29、24、17 個百分點。這對結論的方向沒有影響，但幅度應打折。
- **對照這一邊的偏誤方向與圖 5 相反。** 圖 5F–5I 的 30 °C 對照組反而比 18 °C **高**（活動量 +17%、幅度 +16%）。同一套溫度流程在兩張圖裡給出相反方向的偏誤，論文沒有討論。
- **本圖的讀數不扣除自發活動。** 基線定義是「前 60 秒每 10 秒分箱**最小值**的平均」——最小值的平均比平均值低，所以自發起伏整個算進曲線下面積。而圖 5C 顯示同一個操作讓自發活動降約 42%。**本頁放大檢視 B–D 刺激前那一分鐘的軌跡，兩組大致重疊**（D 格尤其清楚：黑紅兩線在前 60 秒都在約 15–30 之間交織），所以效果不太可能只是自發活動的差；但論文從未量化刺激前的窗口，誘發與自發各占多少無從判定（第五節第 14 條）。
- **「突觸前鈣 → 多巴胺釋放」這一步是假設，不是量測。** syt::GCaMP6s 讀的是突觸小囊附近的鈣，確實比胞體鈣更接近釋放，但圖說標題直接寫 "DAn synaptic release"。全篇沒有任何多巴胺的量測。
- **B 與 C 的黑色軌跡峰值不同（約 200 對約 270），而 C 只給氣味、B 是氣味加電擊。** 兩格是不同批果蠅、N 也不同（10–12 對 13–14），不能當成「加電擊反而變小」。這是不同實驗，不是同一組的對照。

### 圖 5：沉默 KC 不改變自發活動的次數，但壓低每次的幅度

![Figure 5：Kir2.1 沉默 KC 後 α2α′2 DAn 的十分鐘自發活動，以及不帶 kir2.1 的對照](../../assets/cervantes-sandoval2017-fig5.jpg)

<small>圖片出處：Cervantes-Sandoval I, Phan A, Chakraborty M, Davis RL. *eLife* 6:e23789 (2017)，Figure 5。© 2017 Cervantes-Sandoval et al.，**CC BY 4.0**；全文見 [PMC5425253](https://pmc.ncbi.nlm.nih.gov/articles/PMC5425253/)。</small>

> **原圖說（Figure 5）：** KC input shapes DAn ongoing activity. (**A**) Diagram of the experimental setup. … (**B**) Representative 10 min recording of calcium ongoing activity in α2α′2 DA axon terminals in flies with (red) or without (black) *kir2.1* expression in the KC. (**C**) Mean of total activity per sec during 10 min of recording … *N* = 10–12. Data were analyzed using Mann-Whitney U non-parametric test. … (**D**) Mean number of peaks of the same 10 min recordings … (**E**) Mean peak magnitude of ongoing activity … (**F**–**I**) Parallel data to panels **B**–**E** but using flies without the *kir2.1* transgene. These control data show that the decrease in total activity and mean peak magnitude observed in panels **B** and **E** require the *kir2.1* expression. *N* = 11–13. …

**圖說中譯：** KC 的輸入塑造 DAn 的持續活動。(**A**) 實驗裝置示意圖。(**B**) KC 有（紅）或沒有（黑）*kir2.1* 表現的果蠅，其 α2α′2 多巴胺軸突末梢持續鈣活動的十分鐘代表性紀錄。(**C**) 十分鐘紀錄期間每秒總活動量的平均，*N* ＝ 10–12，以 Mann-Whitney U 無母數檢定分析。(**D**) 同一批十分鐘紀錄的平均峰值個數。(**E**) 持續活動的平均峰值幅度。(**F**–**I**) 與 **B**–**E** 平行的資料，但用的是不帶 *kir2.1* 轉殖基因的果蠅。這些對照資料顯示 **B** 與 **E** 觀察到的總活動量與平均峰值幅度下降需要 *kir2.1* 的表現。*N* ＝ 11–13。

**解讀：**

- **這張圖的核心是「個數不變、幅度變小」這個分離，而它可以被驗算。** 若總活動量約等於個數 × 平均幅度，則預期的下降應為 (48/49) × (42/65) ≈ 0.63，也就是降約 37%。**實測是降約 42%（約 60 → 約 34.5）**，多掉了約 5 個百分點。※ 推論：峰與峰之間的「底」也被壓低了，而不只是峰頂變矮；依據是上述乘積與實測值的差。不確定範圍：三個值都是從圖判讀（各約 ±2 個單位），而且 Berry 2012 的「每秒活動量」演算法未公開其與峰值偵測的關係，所以這個驗算只能當作量級檢查。論文沒有做這個比較。
- **對照這一邊（G、I）的方向與實驗組相反，這對結論是加分的。** 不帶 kir2.1 的果蠅，30 °C 組的活動量**高**約 17%（p ＝ 0.0822）、平均幅度**高**約 16%（p ＝ 0.2237）。也就是說，單純的溫度流程若有偏誤，偏誤的方向會**掩蓋**而不是製造實驗組的下降。**圖 4 的對照剛好相反**（見上）。論文沒有並列這兩張圖的對照。
- **G 格的 p ＝ 0.0822 已經接近顯著，而這是對照組。** 以 N ＝ 11–13 的樣本，「溫度本身讓自發活動升高」這個效應若是真的，它會讓實驗組的降幅被低估——但也可能是偶然。論文把 G–I 一律歸為「無差異」。
- **「KC 不產生這陣活動、只決定它的幅度」這句話，前半靠的是 D 格的不顯著。** p ＝ 0.8380，沒有等價性檢定；以這個樣本量，峰值個數即使真有一兩成的差異也驗不出來。作者的用詞 "may not generate it" 比結論保守，引用時要跟著保守。
- **B 格與 F 格是「代表性紀錄」，不是平均。** 兩格各只畫兩條軌跡（各一隻果蠅），所有統計都在 C–E 與 G–I。讀者容易把 B 格黑線明顯高於紅線當成效果的大小，而 B 格是作者挑出來的單一例子。
- **這張圖與圖 4 用的是同一套基因型與同一套溫度流程，但量的東西不同**（10 分鐘自發 vs 3 分鐘刺激的曲線下面積），兩者的量化演算法也不同。論文從未把兩個讀數放在一起，所以「圖 4 的下降裡有多少來自圖 5 的自發活動下降」這個問題在本篇裡沒有答案（第五節第 14 條）。

---

## 表

### 表 1：五個實驗區塊各自證明了什麼、以什麼為代價（本頁依正文與五張圖說重製）

| 區塊 | 操作 | 讀數 | 結果 | 最大的保留 |
|---|---|---|---|---|
| 解剖（圖 1） | 兩個方向的功能性 GRASP ＋ SIM | 螢光重建的區室分布 | 兩個方向都發光；SIM 在 α2α′2 看到突觸點 | GRASP 只是鄰近標記；沒有量化；陰性對照在補充圖 |
| 功能連結（圖 2A、2B） | ATP/P2X₂ 活化 KC（離體） | DAn 末梢的 cAMP 與鈣 | 四格都有劑量依賴反應，α2α′2 的 cAMP 最大 | P2X₂ 在 PPL1 有漏表現（作者自陳） |
| 單突觸性（圖 2C–2F、3E） | 加 1 µM TTX | 同上 | TTX 不改變反應 | 以不顯著立論（N ＝ 6–11）；TTX 不擋分級傳遞 |
| 傳遞物質（圖 3A–3D） | 五種受體阻斷劑（圖 3A 的第六根柱是對照）；直接噴 ACh | DAn 末梢的鈣 | 只有菸鹼型拮抗劑有效；DAn 直接對 ACh 有反應 | 劑量曲線無時序對照（下漸近線約 20%）；兩組阻斷劑讓反應升高而未討論 |
| 行為必要性（圖 3F–3J） | 在 DAn 敲低四個 nAChRα 次單元 | 3 分鐘嫌惡記憶 | α1／α4／α5 顯著下降，α6 不顯著 | 敲低效率零驗證；感覺對照「資料未顯示」；只測 3 分鐘記憶 |
| 回饋的生理後果（圖 4、圖 5） | Kir2.1 沉默 KC | α2α′2 的突觸前鈣（活體） | 訓練、氣味、電擊的反應各降約 52／39／45%；自發活動幅度降約 35%、次數不變 | 圖 4 對照的 N 未報告且趨勢同向；讀數不扣自發活動；未量多巴胺 |

> 依正文各節與圖 1–5 的圖說逐項重製。「最大的保留」一欄是本頁的評價，不是論文的自陳；論文自陳的限制集中在結語最後一段（非 KC 的膽鹼性輸入無法排除）與 P2X₂ 漏表現這兩處。

### 表 2：本篇與庫內兩篇同年論文對同一條 KC→DAN 連結說了什麼（本頁重製，補上「做了什麼」一欄）

| 來源 | 證據型態 | 對這條連結的主張 | 有沒有量過 DAN 的活動 | 預測的回饋符號 |
|---|---|---|---|---|
| **本篇**（2017-05） | 功能性 GRASP ＋ 離體藥理 ＋ 活體鈣成像 ＋ 行為 | 存在、膽鹼性、學習所需；作用是**放大**多巴胺釋放 | **有**（圖 2、4、5） | **正**（以「記憶寫入量」為下游） |
| [[s-takemura-2017-alpha-lobe-connectome]]（2017-07） | 電子顯微鏡逐突觸計數 | 存在，且比 DAN→KC 多（α3 為 5,037 對 2,982） | 沒有 | **負**（以「KC 的輸出」為下游；主張六，假說） |
| [[s-dylla-2017-trace-conditioning-dan-plasticity]]（2017） | 活體群體鈣成像 ＋ 排除法推論 | 存在，可能是 DAN 習得反應的來源 | 有（但沒有操作這條連結） | 未明說 |

> 三篇同年發表、互不引用（本篇出版於 2017-05-10）。「預測的回饋符號」一欄是本頁從各篇的論證推出的（※ 推論），三篇都沒有用「正／負回饋」這組詞互相對照。已登記為 [[syn-contradictions]] 3.64。

### 表 3：各實驗用的驅動品系、報告子與關鍵參數（本頁依方法節與五張圖說重製）

| 圖 | 突觸前（操作） | 突觸後（讀數） | 報告子 | 製備 | 關鍵參數 |
|---|---|---|---|---|---|
| 1B | `R13F02-gal4 > uas-tdTomato` | `TH-lexA > lexAop-CD8::GFP` | — | 固定腦、免疫染色 | 共軛焦 10×，488／633 nm |
| 1D | `TH-gal4 > uas-syb::spGFP1-10` | `R13F02-lexA > lexAop-CD4::spGFP11` | GRASP | 同上 ＋ SIM | Zeiss ELYRA PS1 |
| 1E | `R13F02-gal4 > uas-syb::spGFP1-10` | `TH-lexA > lexAop-CD4::spGFP11` | GRASP | 同上 | 同上 |
| 2A | `R13F02-gal4 > uas-P2X2` | `TH-lexA > lexAop-Epac1` | Epac1（%ΔR/Ro） | 離體、浴液 | ATP 0.1／0.5／1.0／2.5 mM，給 30 s；2 frames/s |
| 2B | 同上 | `TH-lexA > lexAop-GCaMP3` | GCaMP3（%ΔF/Fo） | 同上 | 同上 |
| 2C、2D | 局部噴 10 mM ACh 到萼 | `R13F02-gal4 > uas-GCaMP3`（KC 自己） | GCaMP3 | 離體、局部 | ±1 µM TTX；吸管尖端約 5 µm |
| 2E、2F | 局部噴 5 mM ATP 到 α2α′2 | `TH-lexA > lexAop-GCaMP3` | GCaMP3 | 同上 | ±1 µM TTX |
| 3A、3B | `R13F02-gal4 > uas-P2X2` | **圖面與方法節都沒有標示讀數那一側的基因型**（※ 推論：應與圖 2B 相同，即 `TH-lexA>lexAop-GCaMP3`；`R13F02` 已是 GAL4，同一隻果蠅不可能再用 `TH-gal4` 驅動報告子）`？待查` | GCaMP | 離體、浴液 | 阻斷劑預浸 10 min；mecamylamine 10／100／250／500 µM |
| 3C–3E | 局部噴 ACh 到 α2α′2 | `TH-gal4 > uas-GCaMP3.0` | GCaMP3.0 | 離體、局部 | ACh 10⁻⁵–10⁻¹ M；±1 µM TTX |
| 3F–3I | `TH-gal4 > uas-nAChRα RNAi` | 行為 | 3 min-PI | 活果蠅 | 每管約 60 隻；12 下 90 V；OCT／MCH |
| 3J | `MB058B > uas-nAChRα4 RNAi` | 行為 | 3 min-PI | 同上 | 同上 |
| 4、5 | `R13F02-gal4 > uas-kir2.1`（＋`tub-gal80ts`） | `R82C10-lexA > lexAop-syt::GCaMP6s` | syt::GCaMP6s | 活體、頭固定 | 30 °C 16 hr 誘導；25× 水鏡、488 nm；3 min（圖 4）／10 min（圖 5） |

> 依方法節「Drosophila husbandry」「Functional imaging experiments」「In vivo imaging」「Behavior」四節與各圖面板的基因型字串重製。**`R82C10-lexA` 標到哪些細胞，本篇從未說明**（見第五節第 18 條）。

---

## 相關

- 主題：[[t-mbon-dan-feedback]]（「另一條回頭的路：KC 直接接到 DAN」一節的功能出處）、[[t-dopamine-to-plasticity]]
- 概念：[[c-kc-mbon-plasticity]]、[[c-coincidence-detection]]、[[c-presynaptic-calcium]]、[[c-ex-vivo-explant]]、[[c-performance-index]]、[[c-camp-signaling]]
- 實體：[[e-nachr]]、[[e-mecamylamine]]、[[e-ttx]]、[[e-grasp]]、[[e-p2x2]]、[[e-kir2-1]]、[[e-gal80ts]]、[[e-epac-camp-sensor]]、[[e-gcamp]]、[[e-th-gal4]]、[[e-r13f02]]、[[e-ppl1-alpha2alpha2]]、[[e-ppl1-alpha3]]、[[e-ppl1-alpha3prime]]、[[e-ppl1-gamma2alpha1]]、[[e-kenyon-cell]]、[[e-dopaminergic-neuron]]、[[e-split-gal4]]、[[e-t-maze]]、[[e-cschrimson]]
- 同年與後續：[[s-takemura-2017-alpha-lobe-connectome]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-barnstedt-2016-kc-cholinergic]]、[[s-yamagata-2026-nachr-dan-odor-choice]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-bennett-2021-rpe-model]]、[[s-jiang-2021-heterogeneous-dopamine-model]]
- 同實驗室：[[s-mao-2009-dopaminergic-neuron-types]]、[[s-tomchik-2009-camp-dynamics]]、[[s-gervasi-2010-pka-dynamics]]
- 綜述：[[syn-contradictions]]（3.16 的前提已更新；新增 3.64 與 3.65）、[[syn-changelog]]
- [[numbers]] — 本篇貢獻了 KC→DAN 連結的藥理劑量參數（mecamylamine 四個濃度的抑制率）、四型 PPL1 的 ATP 誘發反應幅度、四個 nAChRα 次單元敲低後的 3 分鐘記憶，以及 Kir2.1 沉默 KC 後 α2α′2 的誘發與自發活動變化
- 2026-12-07 收錄時開掉的頁：[[e-mb058b]]（只標 PPL1-α′2α2 的 split-GAL4，四篇來源）、[[e-ttx]]（七篇來源）
- 待開頁面：`e-atropine`、`e-pimozide`、`e-cgp-35348`、`e-s-mcpg`（四種對照阻斷劑，各只有本篇使用）、`e-syt-gcamp`（**已三篇使用**，但 [[e-gcamp]] 的版本表已涵蓋，依「開頁只會複製既有頁」的但書不開）、`e-r82c10-lexa`（**已兩篇使用**，同上理由，內容會與 [[e-ppl1-alpha2alpha2]] 的品系表重複）、`e-th-lexa`（已三篇使用，但 [[e-th-gal4]] 明白涵蓋 LexA 版本，不另開）、`e-trip-36303`、`e-sim-microscopy`、`c-axoaxonic-synapse`（本篇、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-jovanoski-2023-reward-seeking-despite-punishment]] 都碰到，**下次最值得優先開的一個**）、`c-ongoing-activity`

## 出處

Cervantes-Sandoval I, Phan A, Chakraborty M, Davis RL. Reciprocal synapses between mushroom body and dopamine neurons form a positive feedback loop required for learning. *eLife* 2017;6:e23789. https://doi.org/10.7554/eLife.23789

**本篇為 CC BY 4.0 開放取用**（© 2017 Cervantes-Sandoval et al.）：圖片與全文可自由使用與散布，條件是標明原作者與出處，本頁每張圖下方均已標示。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC5425253/ 免費閱讀。依本庫規定，全文 PDF 不進 repo。
