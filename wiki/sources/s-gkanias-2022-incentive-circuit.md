---
title: "An incentive circuit for memory dynamics in the mushroom body of Drosophila melanogaster"
citation: "eLife 11:e75611 (2022). doi: 10.7554/eLife.75611 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC8975552/)"
created: 2026-12-02
updated: 2026-12-02
tags: [source, active, mb-learning, mb-memory-dynamics]
confidence: medium
---
<!-- 本機 PDF：papers/2022-An%20incentive%20circuit%20for%20memory%20dynamics%20in%20the%20mushroom%20body%20of%20Drosophila%20melanogaster.pdf -->

# An incentive circuit for memory dynamics in the mushroom body of *Drosophila melanogaster*

**果蠅蕈狀體裡一個管記憶動態的「動機迴路」**

| 項目 | 內容 |
|---|---|
| **出處** | eLife 11:e75611 (2022). doi: 10.7554/eLife.75611 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC8975552/) |
| 日期 | 預印本 2021-06-11（PDF 首頁只印「Preprinted: 11 June 2021」，沒有寫平台）；收稿 2021-11-16；接受 2022-03-07；出版 2022-04-01（PDF 首頁） |
| 通訊作者 | Evripidis Gkanias（ev.gkanias@ed.ac.uk）與 Barbara Webb（B.Webb@ed.ac.uk），兩人並列通訊 |
| 作者 | 共 4 人：Evripidis Gkanias、Li Yan McCurdy、Michael N Nitabach、Barbara Webb。PDF 沒有標共同第一作者。與本庫有關的人：無 |
| 機構 | 兩校四單位：1 愛丁堡大學資訊學院知覺行動與行為研究所（英國）；2 耶魯大學細胞與分子生理學系；3 耶魯大學遺傳學系；4 耶魯大學神經科學系（美國） |
| 資料庫 | 程式碼在 GitHub：https://github.com/InsectRobotics/IncentiveCircuit （Software Heritage 存檔 swh:1:rev:98a8f85745a1426e8e5b787ceedd3f680a2b66c6）。鈣成像原始數值在 Figure 4—source data 1，92 個干預實驗的彙整在 Figure 3—source data 1，**本庫兩者都未下載** |
| 補充資料 | 圖補充（figure supplement）共 26 張，分屬圖 3、4、5、6、7、8、9、11、14、16；另有兩份 source data 與一份 Transparent reporting form。**本庫全部未取得**，只有正文與圖說裡提到的內容 |
| 編輯／審查 | eLife 具名審查：Reviewing Editor 為 Upinder Singh Bhalla（印度塔塔基礎研究院）。PDF 首頁有 Editor's evaluation；Decision letter（doi:10.7554/eLife.75611.sa1）與 Author response（.sa2）需另行取得，**本庫未取得** |

> 與本庫有關的作者：無。致謝欄感謝 Bertram Gerber 評論草稿、James Bennett 討論其資料與實驗、Vanessa Ruta 提供資料以驗證多巴胺可塑性規則。
>
> **本篇為 Creative Commons Attribution（CC BY）開放取用**（PDF 首頁版權欄：This article is distributed under the terms of the Creative Commons Attribution License），圖片可在標明出處的條件下自由使用與散布。本庫仍依規定只給全文連結、不放 PDF；每張圖下方標明出處與授權。

---

## 為什麼重要

> 本節說的是這篇論文在本知識庫裡的位置。**完全不熟果蠅嗅覺學習的讀者請先看「科普文」一節**。本頁的兩個標記先交代：像 [[e-kenyon-cell]] 這樣的雙中括號是指向本庫另一頁的內部連結；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據；「？待查」是值得查證但目前沒有來源可以回答的事，標了就先不填。

**先把本頁反覆出現的幾個詞固定下來。** **多巴胺可塑性規則**（dopaminergic plasticity rule, DPR）是本篇提出的突觸更新公式，本頁一律簡稱 DPR。**動機迴路**（incentive circuit, IC）是本篇提出的 12 顆神經元迴路，本頁一律簡稱 IC。**獎賞預測誤差**（reward prediction error, RPE）是學界主流的另一套更新規則，本篇把它當成對照組（見 [[c-prediction-error]]）。**模擬果蠅**（simulated fly）指跑在電腦裡的 agent，不是真果蠅；本頁凡講到真果蠅都會寫「真果蠅」或「鈣成像資料」。

**本篇是一篇模型論文，不是實驗論文，但它附帶了一批真果蠅的鈣成像資料**（43 型神經元、357 隻果蠅，與 McCurdy et al. 2021 同一批），用來跟模型的輸出並排比較。本庫先前收的 [[s-huang-2024-dopamine-memory-dynamics]] 也含一個模型，但那是用來擬合自己的量測；本篇是本庫**第一篇以模型本身為主張的來源**，所以評價的標準不同：要問的不是「量得準不準」，而是「哪些假設一旦鬆開，結論就垮」。

**本篇對本庫最重要的貢獻只有一句：它主張果蠅的突觸在 Kenyon 細胞（KC）不放電的時候也會改變，而這一點把 RPE 排除掉。** Hebbian 規則與 RPE 都要求 KC 活躍（代表氣味的那群細胞必須正在放電）才會更新突觸；本篇的 DPR 讓多巴胺在 KC 安靜時也能把突觸往回拉（恢復效果）或往外推（飽和效果）。作者引 [[s-hige-2015-heterosynaptic-plasticity]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]] 與 Berry et al. 2018 作為「KC 不活躍時突觸也動」的依據。**本庫因此第一次有了一條把 RPE 當成替代假說、跑一遍、再比較兩者輸出的來源。** [[c-prediction-error]] 原本收的五篇裡，只有 [[s-dylla-2017-trace-conditioning-dan-plasticity]] 直接檢驗過 RPE 要求的特徵（結論是否定的），其餘四篇都只是「作者用它來解釋結果」。

**第二個貢獻是把六顆 MBON 與六顆 DAN 分成三種角色，而且每一顆都點名。** 本篇主張每個價性（吸引或迴避）各有三型輸出神經元（MBON）——**易變型**（susceptible）、**受抑型**（restrained）、**長期型**（LTM）——與三型多巴胺神經元（DAN）——**放電型**（discharging）、**充電型**（charging）、**遺忘型**（forgetting）。這些角色全部對應到具名細胞（表 1 的 20 條連結），其中 [[e-mbon-gamma1pedc]]、[[e-mbon-gamma5beta2a]]、[[e-mbon-gamma2alpha1]]、[[e-mbon-gamma4]]、[[e-ppl1-gamma1pedc]]、[[e-ppl1-gamma2alpha1]] 本庫都已有實體頁。**所以本篇不是一個抽象模型，而是一份可以逐條反駁的名單。**

**第三件事是本庫先前缺的一塊：這條線上的來源各自量了一格，沒有人把它們接起來。** [[s-aso-2014-mb-architecture]] 給了解剖與命名、[[s-li-2020-mb-connectome]] 給了突觸層級的連結、[[s-cohn-2015-coordinated-neuromodulation]] 給了同一顆 MBON 在不同情境下反應不同的證據、[[s-ichinose-2015-reward-recurrent-circuit]] 給了 MBON→DAN 正回饋的一個實例。本篇把這四件事放進同一個迴路，並宣稱光是連結還不夠，**還需要那條新的可塑性規則**（它把 DPR 換成 RPE 跑同一個迴路，結果崩掉）。這個「規則與結構缺一不可」的論證是本篇最值得引用的部分，見 [[t-dopamine-to-plasticity]] 與 [[t-mbon-dan-feedback]]。

**接著是最需要警覺的三點，本頁其餘每一句的份量都由它們決定。**

其一，**權重的大小是手調的，論文自己說的**：方法節寫「符號是固定的，但權重的大小是手工調整以得到想要的結果」（The sign of the weights was fixed but the magnitude of the weights was hand-tuned in order to get the desired result）。所以「模型重現了觀察到的反應」這句話，成立的範圍只到「存在一組參數使它重現」，不到「這組參數是被資料決定的」。本篇沒有做參數的定量敏感度分析（圖 14 有三張圖補充做定性掃描，本庫未取得）。

其二，**模型與資料對不上的地方不少，而論文只在其中一處承認。** 最清楚的一處是 [[e-ppl1-gamma1pedc]]：鈣成像裡它對電擊的反應在訓練期間一路下降，模型卻一路上升（本頁圖 5 的解讀逐點給了讀數）。作者把它歸因於「對電擊的感覺適應，我們沒有納入模型」。但同樣的方向落差也出現在充電型 DAN（圖 6C）與長期記憶 MBON（圖 7D）上，而論文對這兩處的處理並不一樣：**圖 7D 用「這些神經元的反應取決於果蠅的全部經驗，單次實驗難以預測」解釋**（同樣的說法也用在圖 6E 的兩氣味差異上），**圖 6C 則一個解釋都沒有**——正文只寫「電擊活化了懲罰型充電 DAN」，沒有提資料與模型反向這件事。**所以同一類落差只被解釋了一次，而兩種說法都沒有被檢驗。**

其三，**行為模擬的樣本是被篩選過的，而篩選的方向正好偏向結論。** 100 隻模擬果蠅中，只有「造訪過兩種氣味」的才進統計；電擊三組只剩 41、49、23 隻，糖三組剩 82、76、90 隻（圖 11B）。**※ 推論：被排除的多半正是躲得最徹底的那些**——依據是電擊三組的納入率（平均約 38%）遠低於糖三組（約 83%），而躲避行為的直接後果就是不去造訪被電的那團氣味。論文對低造訪率給的解釋不同：它說前幾個回合多數模擬果蠅根本沒進入任何氣味區，因為每次都從場地中央重新開始。**兩種原因可以並存，論文沒有把兩者分開。** 另外 PI 這個讀數又以兩種氣味的停留時間之和為分母。論文據此寫「糖組的 PI 比電擊組小，與實驗資料相符」，但 PI 的分母也同時被糖推大了，本頁在圖 11 的解讀與限制第 9 條說明這一層。

本篇也讓本庫新增一條未解問題（見 [[syn-contradictions]] 3.36）：**同一顆 PPL1-γ2α′1 的兩個軸突終端是不是兩個獨立的功能單位。** 本篇主張是（並據此讓它同時擔任充電型與遺忘型兩個角色），依據是 Figure 4—figure supplement 1 的兩列反應，而那張圖本庫沒有。庫內 [[e-ppl1-gamma2alpha1]] 的「庫內誰用了它」表在本篇之前有九列來源，全部把它當成一顆細胞處理。

---

## 論文摘要（原文與中譯）

> Insects adapt their response to stimuli, such as odours, according to their pairing with positive or negative reinforcements, such as sugar or shock. Recent electrophysiological and imaging findings in *Drosophila melanogaster* allow detailed examination of the neural mechanisms supporting the acquisition, forgetting, and assimilation of memories. We propose that this data can be explained by the combination of a dopaminergic plasticity rule that supports a variety of synaptic strength change phenomena, and a circuit structure (derived from neuroanatomy) between dopaminergic and output neurons that creates different roles for specific neurons. Computational modelling shows that this circuit allows for rapid memory acquisition, transfer from short term to long term, and exploration/exploitation trade-off. The model can reproduce the observed changes in the activity of each of the identified neurons in conditioning paradigms and can be used for flexible behavioural control.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 昆蟲會依照刺激（例如氣味）與正向或負向增強（例如糖或電擊）的配對情形，調整自己對該刺激的反應。近期在黑腹果蠅上的電生理與影像發現，讓我們得以詳細檢視支持記憶之獲得、遺忘與同化的神經機制。我們提出，這些資料可以用兩件事的組合來解釋：一條支持多種突觸強度變化現象的多巴胺可塑性規則，以及一個（由神經解剖推導出來的）多巴胺神經元與輸出神經元之間的迴路結構，該結構為特定神經元創造出不同的角色。計算模擬顯示，這個迴路容許快速的記憶獲得、從短期到長期的轉移，以及探索／利用的權衡。該模型能重現在制約範式中每一顆已鑑定神經元的活動變化，並可用於彈性的行為控制。

> **eLife 的 Editor's evaluation（原文照錄，非審查報告全文）：** This ambitious study goes from signalling mechanisms to fly behavior through a model of a memory circuit in the fly brain. The authors call this the incentive circuit. The model draws extensively from anatomical and physiological measurements. The study makes a wide range of predictions about how this circuit mediates behaviour and learning through attractive and repulsive cues.

---

## 科普文

想像一間公司要決定下一季做什麼產品。一個人記不住所有事，所以要分工：一個對新消息反應極快、但隔天就忘的秘書，一個把反覆出現的趨勢慢慢寫進檔案的檔案管理員，還要有人在檔案塞爆之前把舊資料整理掉。**三種職位、三種遺忘速度，缺一個這間公司就不能同時「對新事情反應快」和「記得住老經驗」。**

果蠅的腦小得多，負責這件事的蕈狀體裡只有約 34 顆輸出神經元與約 130 顆多巴胺神經元（本篇討論節給的數字），但它面對同一個難題。這篇論文主張：**果蠅解決的辦法是把不同的記憶角色分給不同的神經元，再用一條特別的規則把它們串起來。**

### 難題：一顆神經元不能同時又快又久

果蠅學習氣味的地方叫**蕈狀體**（mushroom body, MB），見 [[e-mushroom-body]]。它的運作可以用三層來講。第一層是**Kenyon 細胞**（Kenyon cell, KC，見 [[e-kenyon-cell]]）：每種氣味會點亮其中一小撮，等於氣味的身分證。第二層是**蕈狀體輸出神經元**（mushroom body output neuron, MBON，見 [[e-mbon]]）：它們接收 KC 的訊號，決定果蠅要靠近還是走開。第三層是**多巴胺神經元**（dopaminergic neuron, DAN，見 [[e-dopaminergic-neuron]]）：電擊或糖會讓它們放電，而它們放出的多巴胺會改變 KC 與 MBON 之間連結的強弱。學習，就是這些連結被改寫。

問題在於，一條連結不可能同時具備兩種相反的性質。要對新消息反應快，就得容易被改寫；要記得住老經驗，就得難以被改寫。**作者的答案是：不要求一條連結身兼兩職，改成讓不同的 MBON 各專一職，再讓它們互相制衡。**

本篇把每個方向（吸引或迴避）的 MBON 分成三型。**易變型**改得最快、也忘得最快，就是那個秘書。**長期型**改得慢、但一旦寫進去就很難動，是檔案管理員。**受抑型**夾在中間，平常被**相反方向**的易變型壓著不出聲，等壓制一解除就立刻有反應。DAN 也分三型：**放電型**負責在懲罰或獎賞來臨時把易變型的連結打掉，**充電型**負責慢慢把長期型充滿，**遺忘型**負責在新記憶寫進來時把舊的清掉。**六顆 MBON 加六顆 DAN，共十二顆，這就是本篇說的「動機迴路」。**

這裡有一個容易看漏的交叉：**放電型 DAN 打掉的不是同方向的易變型，而是相反方向的那一顆。** 懲罰來臨時，被削弱的是「驅動靠近」的那顆易變型 MBON；它一弱，原本被它壓著的「驅動走開」的受抑型就被放出來。**果蠅因此變得躲避，靠的不是有誰被加強，而是有誰被鬆綁。**

### 解法：一條在「什麼都沒發生」時也會改變突觸的規則

要讓上面那套分工跑起來，光有連線還不夠。作者提出一條新的更新規則，核心只有一個乘法：**突觸的改變量 ＝ 多巴胺的正負 × （KC 現在的活動 ＋ 這條突觸目前偏離預設強度多少）。**

這條公式裡最關鍵的是括號裡的第二項。學界主流的兩套規則——Hebbian 與**獎賞預測誤差**（RPE）——都要求 KC 正在放電，突觸才會改變；不放電就什麼都不會發生。本篇的規則不是這樣：即使 KC 完全安靜，只要有多巴胺，突觸仍會依照「它目前偏離預設值多少」而移動。這帶來兩個新效果。多巴胺為負時，安靜的突觸會慢慢**回到預設強度**（作者叫恢復效果），這就是「忘記」。多巴胺為正時，安靜的突觸會**往它原本偏的方向繼續走**（作者叫飽和效果）——已經強的更強、已經弱的更弱，這就是「越記越牢」。

加上 KC 放電時的兩種常見情形（多巴胺為負則連結變弱、為正則變強），一共四種效果。**作者主張，正是「KC 安靜時突觸也會動」這一點，讓果蠅的資料和 RPE 對不上。**

多巴胺為什麼可以有正有負？本篇引用 [[s-handler-2019-dopamine-receptor-timing]]：果蠅的 KC 軸突上有兩種多巴胺受體（DopR1 與 DopR2，見 [[e-dopamine-receptor]]），它們反應的快慢不同，一個偏向壓低突觸、一個偏向抬高突觸。兩者相減，就可以是正也可以是負。

### 代價：這套解釋有哪些地方是調出來的

本篇把模型跑了三種測試。第一種是把模型的神經元反應跟真果蠅的鈣成像並排看（圖 5–8）。第二種是拿別人彙整的 92 個干預實驗（某顆神經元被關掉或打開之後，果蠅的學習變怎樣），比對模型的行為預測，得到相關係數 0.76。第三種是放 100 隻模擬果蠅進一個有兩團氣味的虛擬場地，看牠們學完之後往哪邊走。

但有三個代價必須講清楚。

**第一，連結的強弱是手調的。** 論文自己寫明：連線是興奮還是抑制由解剖決定，但每一條連線「要多強」是人工調到結果好看為止。所以「模型重現了觀察」只證明「存在一組參數可以重現」，沒有證明「資料逼出了這組參數」。

**第二，模型和真果蠅對不上的地方不只一處，而論文只為其中一處給了解釋。** 最明顯的是那顆懲罰型放電 DAN：真果蠅的鈣訊號顯示它對電擊的反應在訓練過程中逐次下降，模型卻逐次上升。作者說那可能是感覺適應，沒有納入模型。可是充電型 DAN 和長期型 MBON 也有同樣的方向落差，那兩處作者改成說「這些神經元反映果蠅的全部過往經驗，單次實驗預測不了」。同一種問題，兩套說法。

**第三，虛擬場地那組實驗的統計只算「兩團氣味都去過」的果蠅。** 被電擊的那幾組，100 隻裡只剩 23 到 49 隻符合資格；餵糖的幾組剩 76 到 90 隻。躲得最徹底的果蠅，正是最不會去造訪另一團氣味的那些——牠們被排除在統計之外。

### 最後一段，留給最容易被誤讀的一點

**逆向制約**（backward conditioning）指電擊先來、氣味後到；這種順序下果蠅學到的是「這個氣味是安全的」，而不是「危險的」。本篇最容易被簡化成一句話：「我們的規則能解釋逆向制約，RPE 不能」。**這句話不是論文的原話**——論文拿來跟 RPE 比的主要是另外兩件事（某些學習現象在果蠅身上不會發生，以及輸出神經元回饋給多巴胺神經元的正負號不一致）。但它確實在圖 16 示範了這條規則能重現逆向制約的時序依賴，而且圖上標著相關係數 0.98。

但那個 0.98 是用**六個時間點**算出來的，而且在落差最大的那個時間點（電擊比氣味早 1.2 秒）上，真果蠅的資料約是 +0.57，模型只給出約 +0.17——**模型抓到了方向，沒有抓到幅度，差了約三分之二。** 相關係數不管幅度，只管次序，所以 0.98 完全可以和「低估三分之二」並存。

**這是一個關於「形狀對不對」的論證，不是關於「數值準不準」的宣稱。** 把它讀成後者，就會以為本篇已經定量驗證了這條規則。

---

## 專業文

### 本頁用語

| 詞 | 在本頁的意思 |
|---|---|
| **DPR**（dopaminergic plasticity rule） | 本篇提出的可塑性規則，式 (1)：ΔW ＝ δ·[k ＋ W − w_rest] |
| **IC**（incentive circuit） | 本篇提出的 12 顆神經元迴路（6 MBON ＋ 6 DAN） |
| **多巴胺因子**（dopaminergic factor, δ） | 每顆 MBON 對應一個純量，由投射到它的 DAN 的反應算出；可正可負 |
| **四效應** | 抑制（depression）、增強（potentiation）、恢復（recovery）、飽和（saturation）。前兩者發生在 KC 活躍時，後兩者在 KC 安靜時 |
| **三型 MBON** | 易變型 s（susceptible）、受抑型 r（restrained）、長期型 m（LTM）。下標 at＝驅動吸引、av＝驅動迴避 |
| **三型 DAN** | 放電型 d（discharging）、充電型 c（charging）、遺忘型 f（forgetting） |
| **微迴路** | 共六個標籤：SM（susceptible memory）、RM（restrained memory）、RSM（reciprocal short-term memories）、LTM、RLM（reciprocal long-term memories）、MAM（memory assimilation mechanism）。**論文正文把 SM 與 RM 合在同一節講（所以「微迴路」那一段只有五節），表 1 則分成六個標籤**；本頁談連結歸屬時用表 1 的六個，談章節時用正文的五節 |
| **時間步**（time-step） | 模型的時間單位。神經反應模擬用 73 個時間步、每步含 4 次前向傳遞；行為模擬用 1 Hz、共 100 步 |
| **回合**（trial）與**階段**（phase） | 一個 trial ＝ 3 個時間步；pre-training、acquisition、resting、forgetting 四個階段 |
| **三種遺忘條件** | 消退（extinction，只給氣味）、非配對（unpaired，電擊給在氣味之前的空檔）、反轉（reversal，電擊改配另一個氣味） |
| 標記 | ※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值；「text.txt 第 N 行」＝本庫保存的論文全文文字檔的行號 |

### 一、概述

**主要問題：** 果蠅能快速獲得記憶、把短期記憶轉成長期、在增強消失後遺忘，而且這些過程彼此有先後與競爭關係。單一顆神經元不可能同時具備「易改寫」與「難改寫」兩種性質，所以這些性質必須由一個迴路分攤。本篇問的是：**哪一條可塑性規則加上哪一種迴路結構，可以同時重現已鑑定神經元的活動變化與果蠅的行為？**

**重要性：** 本篇把兩件通常分開處理的事綁在一起論證。一是可塑性規則（突觸怎麼更新），二是迴路結構（誰連到誰）。作者的核心主張不是「規則對」或「結構對」，而是**兩者缺一不可**——它把 DPR 換成 RPE 跑同一個 IC，前三個回合受抑型與長期型 MBON 的突觸就被壓死（Figure 11—figure supplement 7，本庫未取得圖，依正文敘述）。

**發表當時的領域現狀（2022 年初）：** 蕈狀體的計算模型當時已有三類取向。第一類把它當成氣味辨識器（Huerta et al. 2004）；第二類當成嗅覺制約的學習器，數量最多，作者列了十一篇（Balkenius et al. 2006 到 Bennett et al. 2021）；第三類當成「場景熟悉度」的偵測器，用於視覺導航，作者列了五篇（Wu & Guo 2011、Baddeley et al. 2012、Arena et al. 2013、Bazhenov et al. 2013、Ardin et al. 2016）。可塑性規則方面，多數模型用 Hebbian 或反 Hebbian 規則，由增強訊號當閘門；較新的幾篇（Zhao et al. 2021、Springer & Nawrot 2021、Bennett et al. 2021、Eschbach et al. 2020）改用 RPE，即把 MBON 的輸出當成對增強的預測、兩者相減驅動可塑性。**本篇指出 Hebbian 與 RPE 共有一個弱點：兩者都要求 KC 活躍才更新突觸**，而 [[s-hige-2015-heterosynaptic-plasticity]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]] 與 Berry et al. 2018 的量測顯示果蠅不是這樣。本庫既有的 [[s-aso-2014-mb-architecture]]（解剖與命名）、[[s-li-2020-mb-connectome]]（突觸層級連結）是本篇結構的兩個主要來源。

### 二、模型的假設與參數

> 本節依規格對模型論文的要求，把「方法」改寫成「模型的假設與參數」。**所有參數都照抄原文，沒有任何一個是本頁估的。**

```mermaid
flowchart TD
    A["氣味 (CS)<br/>2 顆 PN，p_A=[1,0]、p_B=[0,1]"] --> B["KC 層<br/>10 顆，W_p2k 固定<br/>WTA 保留活性最強的前 50%<br/>高斯雜訊 η ~ N(0, 0.001)"]
    B --> C["KC→MBON 權重 W_k2m<br/>10×6 全一矩陣起始<br/>w_rest = 1"]
    D["增強 (US)<br/>u_sugar=[1,0]、u_shock=[0,1]<br/>W_u2d 把它送進 d 與 c 兩型"] --> E["6 顆 DAN<br/>d(t)，bias = [−0.5, −0.5, −0.15×4]"]
    C --> F["6 顆 MBON<br/>m(t)，bias = [−2, −2, −0.5×4]"]
    E --> G["多巴胺因子 δ(t) = dᵀ(t)·W_d2km"]
    G --> C
    F --> E
    F --> F2["MBON→MBON 抑制<br/>W_m2m 僅兩項，皆 −1"]
    F2 --> F
    E --> H["活化函數 ϱ(x)<br/>ReLU 上限 2"]
    F --> H
```

**神經元規模。** 2 顆投射神經元（projection neuron, PN）、10 顆 KC、6 顆 DAN、6 顆 MBON。KC 的 10 顆中**4 顆只對氣味 A、3 顆只對氣味 B、3 顆對兩者都反應**，重疊率 30%（式 3 的 W_p2k 矩陣，權重一律 0.8）。作者說這個重疊「也給出了與資料最好的擬合」（text.txt 第 1174 行），並據此解釋自我增強與二階制約。**氣味編碼的真實性不在本篇的範圍內**（原文明說 It is not in the scope of this work to create a realistic encoding of the odour in the PNs）。

**KC 的活化。** 式 (2)：k(t) ＝ WTA₀.₅[**k**ᵀ(t)·W_p2k ＋ η]，其中 WTA₀.₅ 保留活性最強的前 50% KC。⚠️ **這條式子照抄原文，而原文的括號內應為 p(t) 而非 k(t)**：k 是 10 維、W_p2k 是 2×10 矩陣，維度對不起來，而且 k 出現在等號兩邊。原文連「WTA」都印成「WAT」。屬排版錯誤，不影響模型本身（從 W_p2k 的定義可以還原正確的式子）。作者說 KC 的數目不重要，但族群越大、活躍比例就應該越低（[[c-sparse-coding]]）。

**可塑性規則（式 1）。** ΔW^ij_k2m(t) ＝ δ^j(t)·[k^i(t) ＋ W^ij_k2m(t) − w_rest]，其中 w_rest ＝ 1 固定、W ≥ 0、k ≥ 0。四效應由 δ 的正負與 k 是否為零組合而成（見圖 2）。**記憶強度的定義**：v_mem(t) ＝ ‖W_k2m(t) − w_rest‖，即權重偏離預設值的幅度，所以起始狀態（全部等於 w_rest）等於「沒有記憶」。

**連線權重（式 8、9、12）。** MBON→DAN 矩陣 W_m2d 有八個非零項：兩個 −0.3（易變型 MBON 抑制與它配成一組的放電型 DAN，注意兩者的價性相反——s_at ⊣ d_av、s_av ⊣ d_at）、四個 0.5（受抑型與長期型 MBON 各自興奮同價性的充電型 DAN）與兩個 0.3（長期型 MBON 興奮遺忘型 DAN）。MBON→MBON 矩陣 W_m2m 只有兩個非零項，皆為 −1（易變型抑制相反價性的受抑型）。DAN→突觸矩陣 W_d2km 的非零項為 ±1 與 ±0.3。**符號由解剖固定，大小由手調**（原文：The sign of the weights was fixed but the magnitude of the weights was hand-tuned in order to get the desired result），約束條件只有一條：同型的連結要同權重（例如互惠微迴路的兩側）。

**偏壓與活化函數。** DAN 的偏壓 b_d ＝ [−0.5, −0.5, −0.15, −0.15, −0.15, −0.15]，MBON 的偏壓 b_m ＝ [−2, −2, −0.5, −0.5, −0.5, −0.5]（式 10、11），作者說可解釋為靜息值或模型外的輸入。活化函數 ϱ(x) 是上限為 2 的 ReLU（式 13），**設上限的理由原文寫明是為了避免長期記憶充電時數值爆炸**。

**時間常數。** 式 (14)、(15) 的 τ ＝ 3（等於每個 trial 的時間步數）。多巴胺因子的時間分解（式 35、36）另有 τ_short 與 τ_long，約束為 0 < 1/τ_short ＋ 1/τ_long ≤ 2。**兩組實驗用不同的值**：圖 16（逆向制約，取樣 100 Hz）用 τ_short ＝ 60、τ_long ＝ 10⁴，由 Figure 16—figure supplement 2 的參數掃描選出（本庫未取得）；圖 4 與圖 11（取樣 ≤ 0.5 Hz 與 1 Hz）用 τ_short ＝ 1、τ_long ＝ +∞，這會讓式 (18) 退化為簡單的矩陣乘法。

**神經反應模擬的時程。** 共 73 個時間步，每步含 4 次前向傳遞以消除更新順序造成的偏差。第 0 步為初始化，之後 24 個 trial、每個 trial 3 個時間步（第 1 步無氣味、第 2 與第 3 步給氣味，奇偶 trial 交替給 A 與 B）。階段切分：pre-training 2 個 trial → acquisition 10 個 trial（氣味 B 配電擊 5 次）→ resting 2 個 trial → forgetting 10 個 trial（三種條件擇一，見圖 15）。

**行為模擬的時程與空間。** 100 隻模擬果蠅，每次實驗 100 秒（1 Hz），分 pre-training 20 秒、training 30 秒、post-training 50 秒，整套重複 10 回合。氣味源置於複數平面 μ_A ＝ −0.6、μ_B ＝ +0.6，標準差 σ_A ＝ σ_B ＝ 0.3，偵測閾值 θ_CS ＝ 0.2（對應可偵測半徑約 0.58），增強半徑 ρ_US ＝ 0.3。步長固定 0.05 m/s，速度上加高斯雜訊（σ ＝ 0.1）。**PN 的反應只看「有沒有聞到」，不隨濃度變化**（原文明說）。

**鈣成像資料（本篇附帶的實驗部分）。** 357 隻 5–8 日齡雌蠅、43 型神經元，每型 2–14 隻、**平均 8 隻**。同時表現綠色的 GCaMP6f 與紅色、對鈣不敏感的 tdTomato 做比值成像（見 [[e-gcamp]]）。果蠅頭部固定、口器黏住，軀幹與腳可動；黏好後休息 15 分鐘再上顯微鏡。氣味為 0.1% 3-octanol（OCT，氣味 A）與 0.1% 4-methylcyclohexanol（MCH，氣味 B），流速每種各 500 mL/min，實驗前先適應氣流至少 1 分鐘。電擊在氣味開始後 4 秒給，**100 ms、120 V**。範式：2 個 pre-training trial（每種氣味一次）→ 每種氣味 5 個 acquisition trial → **2 個 reversal trial**。取樣 5 Hz，每 trial 100 個時間步（20 秒）；氣味在第 25–50 步（5–10 秒），電擊在第 45 步（9 秒）。off-shock 值取第 28–42 步（5.6–8.4 秒）的平均，on-shock 值取第 44–48 步（8.6–9.6 秒）的平均。

> ⚠️ **這裡有一個會影響所有圖的落差。** 真果蠅的範式（圖 4B）只有 **reversal 一種遺忘條件、只做 2 個回合**；模型的範式（圖 4D）有消退、非配對、反轉**三種條件、各 5 個回合**。但圖 5 到圖 8 的圖說一律寫「實驗資料（左）與模型（右）在圖 4D 的嗅覺制約範式下」，並且把「最淺色＝消退、中間色＝非配對、深色＝反轉」這套色階同時套在左右兩側。**實驗資料那一側不存在消退與非配對**，而且 x 軸在 R 底下仍保留 5 格刻度（只有前 2 格有資料）。這屬於單篇自身不一致（圖說 vs 圖 4B 與方法節），本頁就地標記，不需裁決。

### 三、推導與模擬

#### 3.1 多巴胺可塑性規則的四種效果（圖 2、式 1）

式 (1) 的四種效果直接由兩個二元條件組合而成：δ 的正負 × KC 是否活躍。

| 條件 | 效果 | 突觸怎麼動 | 本篇給的功能 |
|---|---|---|---|
| δ < 0、KC 活躍 | 抑制（depression） | 權重下降；已經很低時不再降 | 快速學會「這個氣味不好」 |
| δ > 0、KC 活躍 | 增強（potentiation） | 權重上升；**越強則上升越快** | 把連結推向飽和 |
| δ < 0、KC 安靜 | 恢復（recovery） | 權重回到 w_rest | 遺忘 |
| δ > 0、KC 安靜 | 飽和（saturation） | 高於 w_rest 則繼續升、低於則繼續降 | 鞏固與長期記憶 |

**後兩列是本篇與 Hebbian／RPE 的分界線。** 式 (1) 的括號內是 k(t) ＋ W − w_rest；k ＝ 0 時括號不為零（除非權重恰在預設值），所以 KC 安靜時突觸仍會動。RPE 的對應式是式 (30)：τ·dW/dt ＝ k(t) ∗ [δ(t) − m(t) ＋ w_rest]，整個右式乘上 k(t)，**k ＝ 0 時更新一定為零**。

**δ 的生物學來源（式 31–33）。** 本篇把 Handler et al. 2019 對 ER-Ca²⁺ 與 cAMP 的量測寫成兩條式子，再相減得到 δ ＝ D_△ − D_▽，其中 D_▽ 與 D_△ 分別對應壓低與抬高突觸的成分（作者說它們「假定對應 DopR1 與 DopR2 受體」，或可能涉及 [[s-aso-2019-nitric-oxide-cotransmitter]] 所說的一氧化氮等共同傳遞物）。**兩者的時程不同才是關鍵**：在壓低型的 DAN 末梢，D_▽ 的峰值較高、擴散較快（0.5 秒完成更新），D_△ 較慢較低（1 秒），這個時間差就是逆向制約的來源。

#### 3.2 動機迴路的結構與它對應的細胞（圖 3、表 1、附錄 2 表 1）

IC 共 12 顆神經元、20 條連結，全部對應到具名細胞。**作者把每條連結的證據強度分成兩級：A ＝ 解剖上已知（光學或電子顯微鏡），F ＝ 功能上已知（活化前突觸的效果，或已知傳遞物質）。** 本頁數過表 1 的 20 列：**7 列標 A, F，13 列只標 A。**

#### 3.3 易變與受抑記憶：正回饋，不是預測誤差（圖 5）

本篇把 Pavlowsky et al. 2018 的微迴路（PPL1-γ1pedc 壓低 MBON-γ1pedc>α/β 的 KC 突觸、該 MBON 反過來抑制該 DAN）接上 [[s-felsenberg-2018-memory-extinction]] 的 MBON⊣MBON 抑制（MBON-γ1pedc>α/β 抑制 MBON-γ5β′2a），得到一對「易變＋受抑」。

**學習的表現是 MBON-γ1pedc>α/β 對氣味 B 的反應在 acquisition 第二個回合就急降**（圖 5D，實驗與模型皆然），而 MBON-γ5β′2a 同時開始對 B 有反應（圖 5E），因為壓制被解除。

**這個微迴路產生的是正回饋，不是預測誤差：** DAN 壓低 MBON → MBON 對 DAN 的抑制變弱 → DAN 反應更強 → 壓得更低。原文明說「Note that this is opposite to the expected effects of reward prediction error」。**在真果蠅的鈣成像裡看不到這個正回饋**——PPL1-γ1pedc 對電擊的反應整場反而逐次下降（見本頁圖 5 的解讀），作者歸因於感覺適應並未納入模型。

**對側價性的那一半是推測的。** 作者假定存在一組價性相反的對應微迴路，並指認 PAM-γ4<γ1γ2 為獎賞型放電 DAN、MBON-γ4>γ1γ2 為驅動迴避的易變型、MBON-γ2α′1 為驅動吸引的受抑型。最後一項的依據是 Aso et al. 2019 與 [[s-cohn-2015-coordinated-neuromodulation]] 提出的「γ4 的 MBON 可能抑制 γ2 的 MBON」。**問題在於 MBON-γ4>γ1γ2 是麩胺酸型**，作者的解套是它可能經由麩胺酸門控氯離子通道達成抑制（引 Cleland 1996、Liu & Wilson 2013、McCarthy et al. 2011）。**這個解套在本庫裡有先例**：[[s-eschbach-2021-learned-innate-valence-integration]] 處理幼蟲 MBON 的傳遞物質時用的是同一篇 Liu & Wilson 2013。兩篇都把「麩胺酸在果蠅中樞可能是抑制性」當成前提，而本庫沒有任何一篇直接量過這件事。

#### 3.4 互惠短期記憶：兩個價性互相擦掉對方（圖 6）

依 McCurdy et al. 2021，驅動吸引的受抑型 MBON-γ2α′1 經由 PAM-β′2a 間接壓低 MBON-γ5β′2a 的 KC 突觸；依 [[s-cohn-2015-coordinated-neuromodulation]] 與 [[s-li-2020-mb-connectome]]，MBON-γ5β′2a 反過來興奮 PPL1-γ2α′1，閉成一個環。這兩顆 DAN 被命名為「充電型」是因為它們在長期記憶微迴路裡的增強作用。

**作者由「這對受抑型 MBON 的記憶很脆弱」預測它們儲存短期記憶**（Box 1 預測 1）。這是一個從模型行為推出的預測，不是量測。

**這一節的效果在圖上幾乎看不見**，論文自己寫「相對細微」（relatively subtle）：acquisition 期間充電型 DAN 確實被電擊活化（圖 6C），KC→MBON-γ2α′1 的權重確實下降（Figure 6—figure supplement 2C，本庫未取得），但 MBON-γ2α′1 的反應（圖 6D）看不出變化，因為它早已被相反價性的易變型 MBON 強力抑制。

#### 3.5 長期記憶：MBON 興奮 DAN 形成的正回饋（圖 7）

本篇把 [[s-ichinose-2015-reward-recurrent-circuit]] 的 PAM-α1 ⇄ MBON-α1 迴路當成模板，再用 [[s-li-2020-mb-connectome]] 的連結體找出同構的微迴路，指認 PAM-β′2a ⊸ MBON-β2β′2a（吸引側）與 PPL1-γ2α′1 ⊸ MBON-α′1（迴避側）。**正回饋的邏輯是：DAN 增強 MBON 對氣味的反應 → MBON 對 DAN 的興奮變強 → 即使增強停止，學習動量仍繼續**，這就是式 (1) 的飽和效果。

**這一節的模型與資料落差最大。** 模型顯示迴避側的長期型 MBON 在 acquisition 期間對氣味 B 逐步充電、在遺忘階段繼續上升（圖 7D 右）；鈣成像看不到這個趨勢（圖 7D 左）。作者的解釋是「長期記憶神經元的反應取決於動物的全部經驗，單次實驗難以預測」，並舉例說那隻果蠅可能早就對氣味 A 建了某種長期迴避記憶。**這個解釋不可證偽**：任何方向的資料都可以用「牠以前的經驗」解釋掉。

論文同時誠實記下一件事：如果只接到這一層為止，兩側長期型 MBON 會**瞬間飽和**（Figure 7—figure supplement 1，本庫未取得），所以必須再加一層調節機制——下一節。

#### 3.6 互惠長期記憶與記憶同化：遺忘型 DAN 的兩個工作（圖 8、圖 9）

**第一個工作（RLM）：** 兩側長期型 MBON 各自驅動一顆「遺忘型」DAN，去壓低**相反價性**長期型 MBON 的突觸。**遺忘型 DAN 不接受任何直接的增強訊號**（原文明說），只要**同價性**的長期型 MBON 活躍，它就活躍（本頁一律用「同價性／相反價性」描述 at 與 av 的關係，不用「同側」——因為圖 3 版面上的左右兩半與價性並不一一對應）。效果是兩側長期記憶長期競爭：持續的單一價性增強可以逐步壓過相反價性那一側的正回饋。

**第二個工作（MAM）：** 遺忘型 DAN 同時壓低**同價性**受抑型 MBON 的突觸，把短期記憶的內容「同化」進長期記憶，並空出受抑型的容量給新記憶。解剖依據是 [[s-aso-2014-mb-architecture]]：PAM-β2β′2a 調節 KC→MBON-γ5β′2a，PPL1-γ2α′1 調節 KC→MBON-γ2α′1。

> ⚠️ **本節的細胞指認帶著一個本篇自己點出的問題，而論文對它的敘述與自己的圖、表相反。** 每半腦只有一顆 PPL1-γ2α′1，但本篇要它同時當懲罰型充電 DAN 與吸引側遺忘 DAN。作者的解套是這顆細胞在蕈狀體裡有多個軸突終端（MB296B1 與 MB296B2），各自傳遞不同的反應，所以可當成獨立的處理單元。**但哪個終端對應哪個角色，論文有兩套說法：**
>
> | 出處 | MB296B1（＝PPL1-γ2α′1₁） | MB296B2（＝PPL1-γ2α′1₂） |
> |---|---|---|
> | 表 1 | 遺忘型 f_at | 充電型 c_av |
> | 圖 6C 的標籤 | — | 充電型 c_av |
> | 圖 8D 的標籤 | 遺忘型 f_at | — |
> | 附錄 2 表 1 | 名稱對照（不指派角色） | 名稱對照（不指派角色） |
> | **結果節「互惠長期記憶」的正文**（第 11 頁） | **「接近懲罰型充電 DAN（見圖 6C）」** | **「接近吸引側遺忘 DAN（見圖 8D）」** |
>
> 表 1、圖 6C、圖 8D 三處一致，結果節正文的兩個下標與它們相反。（這段話在結果節的「Reciprocal long-term memories」一節，不在討論節；論文的 Discussion 從更後面才開始。）本頁依三比一採信表 1 與兩張圖。這屬於單篇自身不一致，不需裁決。**但要注意判別它的那張圖（Figure 4—figure supplement 1 第 5 列第 6、7 欄）本庫沒有**，所以本頁無法獨立驗證「兩個終端的反應確實不同」這個前提本身。

#### 3.7 行為讀出與兩組行為測試（圖 10、圖 11）

**讀出方式（圖 10、式 22–24）：** 三型吸引側 MBON 的反應相加除以 3 得到吸引力 v_at，三型迴避側同樣得到 v_av，兩者相減並以「離哪個氣味源較近」的貝氏機率加權，得到驅動力 v。

**第一組測試：92 個干預實驗。** 依 Bennett et al. 2021 的彙整，涵蓋 14 篇研究（Felsenberg 2017、Perisse 2016、Aso & Rubin 2016、Yamagata 2016、Ichinose 2015、Huetteroth 2015、Owald 2015、Aso 2014b、Lin 2014、Plaçais 2013、Burke 2012、Liu 2012、Aso 2010、Claridge-Chang 2009），其中 [[s-ichinose-2015-reward-recurrent-circuit]]、[[s-felsenberg-2017-re-evaluation]]、[[s-burke-2012-octopamine-dopamine-reward]]、[[s-aso-2014-mbon-valence]]、[[s-aso-2016-dan-cell-type-rules]] 本庫已收（**2026-12-02 更正：原本只列四篇，漏掉 Aso & Rubin 2016 ＝ [[s-aso-2016-dan-cell-type-rules]]，是收錄 [[s-bennett-2021-rpe-model]] 時逐一比對參考文獻編號才發現的**）。模型預測的 Δf 與實驗報告值相關 **r ＝ 0.76、p ＝ 2.2 × 10⁻¹⁸**（Figure 3—figure supplement 1，本庫未取得圖）。

**第二組測試：100 隻模擬果蠅的自由行走。** 六種訓練條件（電擊或糖 × 配 A、配 B、或兩者都配），10 回合。主要結果：後幾回合模擬果蠅偏好沒被電的氣味或被加糖的氣味；兩種氣味都被電或都加糖時，偏好各自為零或兩者皆高。

#### 3.8 把 DPR 換成 RPE：同一個迴路就垮了

這是本篇對「規則與結構缺一不可」的直接檢驗。把式 (19) 換成式 (30) 的 RPE 之後：

- **易變型 MBON 失去易變性**：每次只給氣味、不給電擊時，權重就恢復回去，所以學不到東西（Figure 9—figure supplement 2、3）。
- **長期型 MBON 失去充電動量**：沒有飽和效果，記憶變得脆弱。
- **消退與非配對兩種條件下所有神經元的反應完全相同**，因為更新由 KC 而非多巴胺把關；反轉條件只在對氣味 A 的反應上有差別。
- **行為反而受影響較小**：模擬果蠅仍偏好沒被電的氣味。但突觸權重顯示，受抑型與長期型 MBON 的突觸在**前三個回合**就被壓到底且無法恢復，此後行為完全由易變型 MBON 單獨控制（Figure 11—figure supplement 7）。作者推測易變型最終也會走上同一條路，只是比較慢。

**本頁的評價：** 這一節是本篇最強的論證，因為它是一個對照實驗而不是一次擬合。但它比較的是「DPR ＋ 手調權重」與「RPE ＋ 同一組手調權重」。**那組權重是為了 DPR 調出來的**，所以這個比較不能排除「RPE 配上為 RPE 調的權重也能跑」這個可能。論文沒有為 RPE 重調參數，也沒有討論這一點。

#### 3.9 本篇宣稱能解釋的幾種制約現象

| 現象 | 本篇的機制 | 證據在哪 |
|---|---|---|
| 逆向（解脫）制約 | D_▽ 與 D_△ 的時程差，**另需目標 MBON 抑制其 DAN** | 圖 16，與 Handler 2019 對照 |
| 非配對制約 | 增強單獨出現時所有 KC 的權重都被動到（恢復或略增強），之後單獨給氣味時 MBON 驅動 DAN，造成該氣味專一的改變 | 圖 12 |
| 二階制約 | 長期記憶微迴路的正回饋：已學會的氣味活化充電型 DAN，同時出現的新線索也跟著被增強 | 僅文字論證，無圖 |
| 阻斷（blocking）**不會**發生 | DPR 的更新只看單一突觸，不跨氣味身分算誤差 | 僅文字論證；作者說與 Young et al. 2011、Brembs & Heisenberg 2001 的觀察一致 |

**逆向制約那一列有一個本篇自己加的限制條件，值得單獨記住：** 在本篇的模型裡，逆向制約還需要「目標 MBON 抑制它自己的 DAN」這個結構（即易變記憶微迴路）。作者因此預測**逆向制約不會發生在所有蕈狀體區室**（Box 1 預測 6），並說這個機制比 Adel & Griffith 2021 提出的「對側價性 DAN 的抑制後反彈」更有依據。這是一個可直接檢驗的預測。

#### 3.10 Box 1 的七項預測

本頁數過原文的 Box 1：**共 7 項**。涵蓋（1）哪顆 MBON 應表現哪種記憶，以及長期型的個體間變異應較大；（2）活化特定 MBON 應興奮特定 DAN；（3）持續活化長期型 MBON 加上氣味，應在沒有增強的情況下提高該 MBON 對該氣味的反應——**若觀察到相反（反應下降），則表示 MBON→DAN 回饋是抑制性的、迴路實作的是 RPE**；（4）阻斷充電型 DAN 應降低長期記憶的獲得速率，阻斷遺忘型 DAN 應造成長期記憶過度飽和與行為僵化；（5）活化遺忘型 DAN 應壓低同價性受抑型與相反價性長期型 MBON 的突觸，且在 KC 被靜默時應**提高**這些 MBON 的活動；（6）非配對制約與二階制約應涉及長期記憶迴路，逆向制約可能不發生在所有區室；（7）支配一個以上區室的 DAN 在不同區室可能有不同的功能角色。

**第 3 項是全篇最乾淨的可否證預測**，因為它把兩種對立的結果各自對應到一個明確結論。

### 四、討論

**作者的主張一：DPR 只用突觸局部可得的資訊。** 式 (1) 只需要 KC 的活動、多巴胺濃度、以及權重偏離預設值的幅度，全部可在 KC 軸突的前突觸區取得。**本頁的評價：這個論證對前兩項成立，對第三項不成立。** 作者自己寫「若沒有第三項就得不到好結果，雖然背後的生物物理機制未知」，並猜測可能與 synapsin 有關（引 Michels et al. 2011，理由是它調節儲備與釋放小泡池的平衡，且蕈狀體的聯結學習需要它）。**這是本篇幾個沒有量測支撐的假設裡最核心的一個**（另外兩個是 3.3 的「麩胺酸門控氯離子通道讓 MBON-γ4>γ1γ2 抑制 MBON-γ2α′1」與 3.6 的「同一顆 PPL1-γ2α′1 的兩個終端是獨立單元」），而它正是四效應裡「恢復」與「飽和」的來源。

**作者的主張二：RPE 的字面版本與「獲得期靜默 MBON 不影響學習」牴觸。** 作者引 [[s-hige-2015-heterosynaptic-plasticity]]、Krashes et al. 2007、Dubnau et al. 2001、McGuire et al. 2001。**本頁的評價：這一步引用本庫無法完全查核。** 本庫的 Hige 2015 來源頁沒有記錄「獲得期靜默 MBON」的實驗，另三篇不在庫內。※ 推論：作者指的可能是這幾篇中「阻斷 MBON 輸出只影響記憶的表現、不影響形成」那一類結果；但這與「MBON 的膜電位是否參與突觸前的誤差計算」不是同一件事——阻斷輸出不等於消除膜電位變化。**本頁把這一步標為論證上的跳躍，而不是錯誤。**

**作者的主張三：MBON→DAN 回饋不是一致地相反。** 作者指出 Pavlowsky et al. 2018 的壓低型 DAN 收到**抑制性**回饋，而 [[s-ichinose-2015-reward-recurrent-circuit]] 的增強型 DAN 收到**興奮性**回饋，所以「MBON 一律以相反方向回饋 DAN」這個 RPE 實作所需的假設不普遍成立。**本頁的評價：這是本篇對 RPE 最有力的一擊，而且證據不是模型而是既有量測。** 作者並誠實補充：只要把正向的 MBON→DAN 回饋接到壓低型 DAN，DPR 自己也能產生 RPE 的效果（本篇的 IC 不含這種連結，但它可能存在）。

**作者的主張四：模型省略的連結不影響結論。** 本篇明說只有 KC→MBON、MBON⊣DAN、MBON→DAN、DAN⊸MBON 四類連結是必要的，並逐一討論被省略的 KC→APL、APL⊣KC（見 [[e-apl-neuron]]）、DAN→MBON、KC→KC 與 KC→DAN。幾個值得記的點：

- **APL 的增益控制在本篇裡用不上**，因為 KC 的活躍數目被 WTA 函數固定了。
- **KC→KC 連結**：作者轉引 Eichler et al. 2017，說幼蟲 KC 的輸入有 **60%** 來自其他 KC，並推測這些連結加上 APL 形成局部的「贏者全拿」網路，使同一條 KC 軸突可能在某一格活躍、在另一格不活躍（引 Bilz et al. 2020）。**這個 60% 是轉引，不是本篇的量測**；Eichler 2017 不在本庫（2026-12-01 使用者決定暫不開頁）。
- **DAN→MBON 直接突觸**：作者引 [[s-takemura-2017-alpha-lobe-connectome]]，承認那是真實且有功能的連結，並提出它可能讓習得反應與「增強此刻在不在」協調起來。本篇沒有納入。
- **突觸後的改變**：作者引 [[s-pribbenow-2022-postsynaptic-plasticity]]（原文寫 Pribbenow et al. 2021，指同一篇的預印本版），承認學習可能同時發生在突觸後。**本篇的規則完全是突觸前的**。

**作者的主張五（最具爭議）：IC 是一個可重複的模組，而且對應到哺乳類邊緣系統。** 作者指出成蟲蕈狀體有約 34 顆 MBON 與約 130 顆 DAN，IC 的 12 顆只是其中一個母題，可能重複出現以代表更多對立動機（附錄 1 的「動機之輪」，對應 Plutchik 2001 的情緒之輪、約八種動機）。圖 13 進一步把 α′/β′-KC 對到視丘、α/β-KC 對到感覺皮質、γ-KC 對到未處理的刺激、易變型 MBON 對到杏仁核、受抑型與長期型對到下視丘、α/β 的 MBON 對到扣帶皮質。**本頁的評價：這一節是類比，不是結果，論文自己也用「it might seem startling」起頭。** 它唯一可檢驗的部分是「同一顆細胞在不同情境下扮演不同角色」，而那一點有 [[s-cohn-2015-coordinated-neuromodulation]] 的量測支持，並以 PAM-β2β′2a 為例（引 May et al. 2020 的 MB301B）：在食慾制約裡是糖編碼的放電型 DAN，在嫌惡制約裡是迴避側的遺忘型 DAN。**引用本篇時應把這一句與圖 13 的腦區對應切開。**

### 五、問題與限制

> 本節共 13 條。前七條是論文自陳或本頁從原文直接讀出的，**第 8 至 13 條是本頁稽核出來、論文自己沒有處理的**。

1. **權重大小是手調的**（原文自陳）。符號由解剖決定，大小調到結果好看；唯一的約束是同型連結同權重。
2. **氣味編碼是簡化的**：2 顆 PN、10 顆 KC、固定 30% 重疊，PN 只報告「有沒有氣味」而不報告濃度（原文自陳不在本篇範圍內）。
3. **多個已知連結被省略**（KC→APL、APL⊣KC、DAN→MBON、KC→KC、KC→DAN），論文逐一討論但未納入。
4. **「權重偏離預設值」這一項沒有生物物理機制**，作者只猜測可能與 synapsin 有關，未檢驗。
5. **長期型 MBON 的模型與資料對不上**，作者以「取決於動物的全部經驗」解釋（圖 7D）。
6. **逆向制約被預測為不普遍**（只發生在目標 MBON 會抑制其 DAN 的區室），但本篇沒有檢驗哪些區室符合。
7. **PPL1-γ2α′1 的雙重角色依賴「同一顆細胞的兩個終端是獨立單元」這個前提**，而該前提只由一張圖補充支持。
8. **行為模擬的樣本是被條件篩選過的，而篩選方向偏向結論。** 100 隻裡只有造訪過兩種氣味的進統計：電擊三組 41、49、23，糖三組 82、76、90（圖 11B）。**最極端的一組只剩 23%**，而被排除的多半正是躲得最徹底的個體。論文報告了各組的 n，但沒有把它當成一個需要處理的偏差。
9. **「糖組 PI 較小」的論證少了分母那一層。** 論文給的是迴路解釋（易變型 MBON 擋住靠近被電的氣味、卻允許靠近加糖的氣味，而兩側易變型 MBON 之間缺少互惠連結），並引 Krashes & Waddell 2011 說與實驗相符。但 PI 的分母是兩種氣味停留時間之和（式 29），而糖讓模擬果蠅對**兩種**氣味的停留時間都增加（論文自己在同一節寫了這句）——**分母變大本身就足以讓 PI 變小**。論文沒有處理這一層，所以這個 PI 差異不能單獨當成機制的證據。
10. **圖 16A 的 r ＝ 0.98 只印在圖上，正文一字未提，而且它掩蓋了一個三分之二的幅度落差。** 相關係數不懲罰系統性的尺度偏差；在 ΔS ＝ −1.2 秒（逆向制約效果最大處）資料約 +0.57、模型約 +0.17（※ 從圖判讀）。**逆向制約正是本篇主張 DPR 勝過 RPE 的關鍵現象**，所以這個落差不是細節。此外那條相關只用 6 個資料點，x 軸還有兩處斷軸。
11. **RPE 的對照組沒有為它自己重調參數。** 式 (30) 換上去時沿用為 DPR 調出的權重，所以「RPE 在這個迴路裡會崩掉」嚴格說只成立於「這一組權重下」。
12. **用來驗證模型的鈣成像資料出自本篇作者自己。** 資料與 McCurdy et al. 2021 同一批，而 Li Yan McCurdy 是本篇的第二作者（資料表的作者欄）。所以「模型重現了觀察到的反應」是同一組人的模型對上同一組人的資料，不是對上第三方的量測。相對地，解剖依據（[[s-aso-2014-mb-architecture]]、[[s-li-2020-mb-connectome]]）與 92 個干預實驗的彙整（Bennett et al. 2021）都來自其他團隊，那兩層是獨立的。本頁把這一點記在這裡而不是當成缺陷，是因為作者從未宣稱資料是獨立的——但引用時要把「用自己的資料驗證」寫出來（另見 [[syn-contradictions]] 4.3）。
13. **圖 5 到圖 8 的圖說把模型的範式與色階套到實驗資料上**（見第二節末的方框），而實驗資料只有 reversal 一種遺忘條件、只有 2 個回合。讀者若照圖說去找三條色階的線，在左側找不到。

### 六、未來

**論文自陳的方向。** Box 1 的七項預測都設計成「用既有實驗方案即可檢驗」，其中第 3 項（持續活化長期型 MBON 加氣味，看反應升或降）同時可以判別 MBON→DAN 回饋是興奮還是抑制，等於直接判別 DPR 與 RPE。作者另提出 IC 可作為母題重複以涵蓋更多動機（附錄 1），以及 KC→APL 之間是否有可塑性（引 Zhou et al. 2019）。

**本庫關注的後續。** 本篇留下三個開口，庫內已有來源可以接：

- **「KC 安靜時突觸也會改變」能不能被直接量到。** 這是 DPR 與 RPE 的分界。庫內 [[s-hige-2015-heterosynaptic-plasticity]]（異突觸可塑性）與 [[s-handler-2019-dopamine-receptor-timing]]（兩種受體的時程）是本篇引用的兩個基礎；[[s-pribbenow-2022-postsynaptic-plasticity]] 則指出改變可能發生在突觸後，若成立，「前突觸局部資訊」這個論證需要重寫。
- **遺忘型 DAN 是否真的不接受增強訊號。** 本篇明說它們沒有直接的增強輸入，而庫內 [[s-aso-2019-nitric-oxide-cotransmitter]] 與 [[s-jovanoski-2023-reward-seeking-despite-punishment]] 都顯示 PAM 群對增強有廣泛反應。這兩件事要同時成立，需要 PAM-β2β′2a 在嫌惡情境下確實不被電擊驅動——庫內沒有這筆資料。
- **PPL1-γ2α′1 的兩個終端是不是兩個功能單位。** 見 [[syn-contradictions]] 3.36。[[s-huang-2024-dopamine-memory-dynamics]] 以電壓成像單獨量過這一型，結論是 6 回合訓練前後對 CS+ 與 CS− 的反應都不變；本篇的模型則預測充電型在 acquisition 期間對 CS+ 的反應上升，而本篇自己的鈣成像又顯示它對電擊的反應下降。**三筆資料三個方向**，但讀數（鈣、電壓、模型）與時間尺度都不同，本庫不裁決。

**兩篇本篇反覆引用的對照模型，PDF 已在本庫的待收錄清單裡。** 本篇用來做行為讀出驗證的 92 個干預實驗彙整出自 Bennett et al. 2021（*Nat Commun* 12:2569, doi:10.1038/s41467-021-22592-4），而那篇正是本篇點名的 RPE 陣營代表作之一；另一篇 Springer & Nawrot 2021（*PLoS Comput Biol* 17:e1009205）也在清單裡。**Bennett et al. 2021 已於 2026-12-02 收錄為 [[s-bennett-2021-rpe-model]]**；Springer & Nawrot 2021 仍在待處理清單。

**收錄 Bennett 2021 之後，這個對照的結果如下**（細節見該頁）：

- **本篇對 RPE 的批評（KC 安靜時突觸也會改變，而 RPE 的更新量要乘上 KC 活動）對 Bennett 2021 成立**——該篇的兩條規則都乘上 KC 放電率向量。但兩篇相差一年，Bennett 2021 在先，無法回應；而且該篇從未主張 KC 安靜時突觸會動，所以這不是兩篇對同一件事給出相反說法，判別實驗仍是 [[syn-contradictions]] 3.37 那一個。
- **本頁「把 RPE 換進去就垮了」這個論證的不對等（陷阱：本篇沒有為 RPE 重調參數）現在有了對照組**：Bennett 2021 用自己推導的規則、自己的參數，在同一批 92 個干預實驗上得到 R ＝ 0.68（VSλ）與 0.65（MV），本篇得到 r ＝ 0.76。**但兩邊 Δf 的計算與加權方式是否相同，本庫無法確認**（本篇該圖為 Figure 3—figure supplement 1，未取得），所以不能寫成「本篇擬合得比較好」。
- **一個本篇沒有處理、Bennett 2021 處理了的問題**：昆蟲缺乏阻斷效應能不能當成 RPE 的反證。本篇只用一句文字論證帶過（表列「阻斷不會發生」），Bennett 2021 跑了完整的模擬，結論是「缺乏阻斷」不足以反駁 RPE（見 [[c-blocking]]）。

**尚未被回答的。** 本篇沒有碰 KC 的氣味編碼本身（PN 只有 2 顆），所以「稀疏編碼怎麼影響記憶容量」這件事在本篇裡被假設掉了；庫內 [[c-sparse-coding]] 的來源也沒有人把編碼與可塑性規則接起來測過。另外，本篇的六型角色是對**一對**對立動機（吸引／迴避）定義的，而「動機之輪」把它推廣到約八種動機——這個推廣完全沒有資料。

---

## 圖

> 本篇主圖 16 張（圖 1–13 在正文與討論，圖 14–16 在方法），另有附錄圖 1 張、附錄表 1 張與 26 張圖補充。**本頁收 6 張主圖與 2 張重製表**，選的標準是「承擔主張的那幾張」：規則（圖 2）、結構（圖 3）、與真果蠅資料的對照（圖 5）、行為讀出（圖 10、圖 11）、與 Handler 2019 的定量對照（圖 16）。未收的 10 張是：圖 1（迴路示意）、圖 4（範式示意）、圖 6–9（與圖 5 同型，同樣的六宮格排版、換不同的神經元）、圖 12（非配對制約的 PI）、圖 13（哺乳類邊緣系統的類比，見討論主張五）、圖 14（權重矩陣圖解）、圖 15（模擬流程圖解）；內容都寫進正文但不放圖。所有圖以 300 dpi 整頁渲染後裁切，裁完逐張檢查過四個角與各分格字母完整。**凡標「約」的數值為本頁從圖判讀，誤差約 ±0.05 個 ΔF/F₀ 單位（圖 5、圖 16）或 ±0.05 個 PI 點（圖 11）。**

![Figure 2：多巴胺可塑性規則的四種效果](../../assets/gkanias2022-fig2.jpg)

<small>圖片出處：Gkanias E, McCurdy LY, Nitabach MN, Webb B. *eLife* 11:e75611 (2022)，Figure 2。CC BY；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8975552/)。</small>

> **原圖說（Figure 2）：** The different effects of the dopaminergic plasticity rule, depending on the activity of the Kenyon cell (KC) (orange indicates active) and the sign of the dopaminergic factor (white arrowheads in dots). The dopaminergic plasticity rule (DPR) can cause four different effects that work in harmony or discord to maximise the information captured in each experience and allow different types of memories to be formed for each KC→MBON synapse. In each box, time-step *t* = *t*~pre~ shows the initial KC→MBON synaptic weights (thickness of the arrows); electric shock activates the DAN in time-step *t* = *t*~learn~ causing modulation of the synaptic weights (red: increase; blue: decrease), while time-step *t* = *t*~post~ shows the synaptic weights after the shock delivery. (**A**) Example of the *depression effect* – the synaptic weight decreases when δ^j^(*t*) < 0 and the KC is active. (**B**) Example of the *potentiation effect* – the synaptic weight increases when δ^j^(*t*) > 0 and the KC is active. (**C**) Example of the *recovery effect* – the synaptic weight increases when δ^j^(*t*) < 0 and the KC is inactive. (**D**) Example of the *saturation effect* – the synaptic weight increases further (when W^ij^~k2m~(*t*) > w~rest~) or decreases further (when W^ij^~k2m~(*t*) < w~rest~) when δ^j^(*t*) > 0 and the KC is inactive. MBON: mushroom body output neuron.

**圖說中譯：** 多巴胺可塑性規則的不同效果，取決於 Kenyon 細胞（KC）的活動（橘色表示活躍）與多巴胺因子的正負號（圓點內的白色箭頭）。多巴胺可塑性規則（DPR）可造成四種不同效果，它們協同或相斥地運作，以最大化每次經驗所捕捉的資訊，並讓每個 KC→MBON 突觸能形成不同類型的記憶。每個方框中，時間步 t ＝ t_pre 顯示初始的 KC→MBON 突觸權重（箭頭粗細）；電擊在時間步 t ＝ t_learn 活化 DAN，造成突觸權重的調節（紅：增加；藍：減少），而時間步 t ＝ t_post 顯示電擊結束後的權重。(A) 抑制效果的例子——δ < 0 且 KC 活躍時權重下降。(B) 增強效果的例子——δ > 0 且 KC 活躍時權重上升。(C) 恢復效果的例子——δ < 0 且 KC 不活躍時權重上升。(D) 飽和效果的例子——δ > 0 且 KC 不活躍時，權重高於靜息值則繼續上升、低於靜息值則繼續下降。

**解讀：**
- **這張圖真正該看的是左右兩欄的縱向對照，不是四個方框各自的內容。** 左欄（A、C）都是 δ < 0、右欄（B、D）都是 δ > 0；上排（A、B）KC 活躍、下排（C、D）KC 安靜。**下排兩格就是本篇與 Hebbian／RPE 的全部分歧**：那兩套規則在下排都不會發生任何事。圖說把四格並列成「四種效果」，反而讓這個分界不明顯。
- **D 格是唯一同時畫了兩個方向的一格**（t_learn 有一支紅色粗箭頭與一支細藍箭頭），因為飽和效果會把已經偏高的推更高、已經偏低的壓更低。其餘三格只有單一方向。**這是全圖資訊密度最高的一格，而它的視覺呈現與其他三格一樣。**
- **m₁ 與 m₂ 這兩個標籤圖說沒有解釋。** 左欄用綠色的 m₁、右欄用紅色的 m₂，看起來是兩顆不同的 MBON，但四種效果其實可以發生在同一個 KC→MBON 突觸上（正文明說「can work together in single KC→MBON synapses」）。※ 推論：配色應只是為了區分 δ 的正負兩欄，不代表效果與細胞型綁定；論文沒有說明。
- ⚠️ **δ 的上標在本篇有三種寫法。** 式 (1) 與圖說內文寫 δ^j（j ＝ MBON 的編號）；**圖 2 的四個小標都寫 δ^ji**；推導節末重寫式 (1) 時寫成 δ^i(t)[k^j(t) ＋ …]，而同一行後半又寫 δ^j(t) ＝ D_△(t) − D_▽(t)。依式 (18)（δ(t) ＝ dᵀ(t)·W_d2km）δ 是 6 維向量、每顆 MBON 一個值，所以 δ^j 才正確。**這不只是排版問題**：δ^ji 會讓讀者以為每個 KC→MBON 突觸各有一個多巴胺因子，那樣四效應的「同一顆 MBON 的所有突觸共用一個 δ」就不成立了。屬單篇自身不一致。
- **四格都畫閃電是對的，但理由不在圖上。** B、D 兩格要求 δ > 0，乍看與「電擊」不相容。實際上式 (5) 的 W_u2d 讓電擊**同時**驅動懲罰型放電 DAN（d_av）與懲罰型充電 DAN（c_av），而式 (12) 的 W_d2km 中 c_av 對長期型 MBON（m_av）那一項是 **+0.3**——所以同一次電擊在某些突觸上造成負的 δ、在另一些突觸上造成正的 δ。論文也明說有「壓低型」與「增強型」兩種 DAN 末梢。**圖說沒有解釋這一點，讀者會以為 B、D 兩格的閃電畫錯了。**

![Figure 3：動機迴路的全貌](../../assets/gkanias2022-fig3.jpg)

<small>圖片出處：Gkanias E, McCurdy LY, Nitabach MN, Webb B. *eLife* 11:e75611 (2022)，Figure 3。CC BY；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8975552/)。</small>

> **原圖說（Figure 3）：** The incentive circuit (IC) integrates the different microcircuits of the mushroom body into a unified model allowing the expression of more complicated behaviours and memory dynamics. It combines the susceptible, restrained, reciprocal short- and long-term memories and the memory assimilation mechanism microcircuits in one circuit that is able to form, consolidate, and forget different types of memories that motivate the animal to take actions. *d*~av~ and *d*~at~: avoidance- and attraction-driving discharging dopaminergic neurons (DANs); *c*~av~ and *c*~at~: avoidance- and attraction-driving charging DANs; *f*~av~ and *f*~at~: avoidance- and attraction-driving forgetting DANs; *s*~av~ and *s*~at~: avoidance- and attraction-driving susceptible mushroom body output neurons (MBONs); *r*~av~ and *r*~at~: avoidance- and attraction-driving restrained MBONs; *m*~av~ and *m*~at~: avoidance- and attraction-driving long-term memory MBONs.

**圖說中譯：** 動機迴路（IC）把蕈狀體的不同微迴路整合成一個統一的模型，使更複雜的行為與記憶動態得以表現。它把易變記憶、受抑記憶、互惠短期與長期記憶，以及記憶同化機制等微迴路合在一個迴路裡，該迴路能形成、鞏固並遺忘不同類型的記憶，以驅動動物採取行動。d_av 與 d_at：驅動迴避與驅動吸引的放電型多巴胺神經元（DAN）；c_av 與 c_at：驅動迴避與驅動吸引的充電型 DAN；f_av 與 f_at：驅動迴避與驅動吸引的遺忘型 DAN；s_av 與 s_at：驅動迴避與驅動吸引的易變型蕈狀體輸出神經元（MBON）；r_av 與 r_at：驅動迴避與驅動吸引的受抑型 MBON；m_av 與 m_at：驅動迴避與驅動吸引的長期記憶型 MBON。

**解讀：**
- **這張圖是左右鏡像的，而左右兩半的證據強度差很多。** 左半（懲罰側）的 d_av ⊸ s_at ⊣ d_av 來自 Pavlowsky et al. 2018 的功能量測，s_at ⊣ r_av 來自 [[s-felsenberg-2018-memory-extinction]]。右半（獎賞側）的對應連結中，PAM-γ4<γ1γ2 ⊸ MBON-γ4>γ1γ2 只有解剖證據，反向的 MBON-γ4>γ1γ2 ⊣ PAM-γ4<γ1γ2 有功能證據（表 1 第 4 列，引 Cohn 2015），而 MBON-γ4>γ1γ2 ⊣ MBON-γ2α′1 則是**推測的**（麩胺酸門控氯離子通道，見正文 3.3）。**圖上兩側畫得一樣對稱，證據不對稱。**
- **圖中顏色編碼的是「它驅動哪個方向」，不是「它屬於哪一群細胞」，而這兩者在本篇會分家。** f_av 畫成洋紅（＝懲罰色系）但它是 PAM-β2β′2a，屬於一般認為傳遞獎賞的 PAM 群；f_at 畫成綠色（＝獎賞色系）但它是 PPL1-γ2α′1₁，屬於傳遞懲罰的 PPL1 群。**這不是畫錯，而是本篇的主張之一**（同一顆 DAN 在不同情境扮演不同角色，見討論主張五）。但不知道這件事的讀者會把顏色讀成細胞群。
- **圖例的四種形狀要先看清楚才讀得懂圖**：易變型 MBON ＝ 圓形、受抑型 MBON ＝ **六邊形**、長期型 MBON ＝ 圓角方形、DAN ＝ 三角形。前兩者在縮圖裡很容易看成同一個形狀。
- **12 顆神經元裡，有鈣成像對照的是 10 顆；沒有資料的恰好是獎賞側最外緣的兩顆。** 圖 5–8 共有 **10 格**「資料（左）vs 模型（右）」：d_av（5C）、s_at（5D）、r_av（5E）、c_av（6C）、r_at（6D）、c_at（6E）、m_av（7D）、m_at（7E）、f_av（8C）、f_at（8D）。**沒有被測過的只有 d_at（PAM-γ4<γ1γ2）與 s_av（MBON-γ4>γ1γ2）**——也就是圖上最右邊那條「reward → d_at ⊸ s_av」的入口。本篇的鈣成像只做嫌惡制約，所以獎賞這個**輸入端**完全沒有資料；但右半邊其他四顆（r_at、c_av、m_av、f_at）都在兩側共用的範式下被測過了。**「獎賞側沒有資料」這句話只對入口那兩顆成立，不對整個右半邊成立。**
- **圖上沒有畫 KC。** 圖 1 與圖 5B 等示意圖有畫，本圖把 KC 省略，所以「⊸」這個符號（調節 KC→MBON 的權重）在本圖裡沒有可見的對象。讀本圖時要自行補上「每顆 MBON 都收到全部 10 顆 KC 的輸入」。

### 表 1 重製：IC 的 20 條連結與它們對應的細胞

> 依原文 Table 1 逐列重製（共 20 列），並補上論文沒有並列的一欄：**本庫是否已有該細胞的實體頁**。連結符號：「⊸」＝調節終止於該 MBON 的 KC→MBON 突觸權重；「→」＝興奮性；「⊣」＝抑制性。證據欄 A ＝ 解剖上已知（光學或電顯），F ＝ 功能上已知（活化前突觸的效果或傳遞物質已知）。微迴路縮寫見本頁用語。

| 蕈狀體中的連結 | IC 中的連結 | 微迴路 | 證據 | 文獻 | 本庫實體頁 |
|---|---|---|---|---|---|
| PPL1-γ1ped ⊸ MBON-γ1ped | d_av ⊸ s_at | SM | A, F | Aso 2014a; Pavlowsky 2018 | [[e-ppl1-gamma1pedc]]、[[e-mbon-gamma1pedc]] |
| MBON-γ1ped ⊣ PPL1-γ1ped | s_at ⊣ d_av | SM | A, F | Aso 2014a; Pavlowsky 2018 | 同上 |
| PAM-γ4<γ1γ2 ⊸ MBON-γ4>γ1γ2 | d_at ⊸ s_av | SM | A | Aso 2014a | 無／[[e-mbon-gamma4]] |
| MBON-γ4>γ1γ2 ⊣ PAM-γ4<γ1γ2 | s_av ⊣ d_at | SM | A, F | Aso 2014a; Cohn 2015 | 同上 |
| MBON-γ1ped ⊣ MBON-γ5β′2a | s_at ⊣ r_av | RM | A, F | Aso 2014a; Felsenberg 2018 | [[e-mbon-gamma1pedc]]、[[e-mbon-gamma5beta2a]] |
| MBON-γ4>γ1γ2 ⊣ MBON-γ2α′1 | s_av ⊣ r_at | RM | A | Aso 2014a | [[e-mbon-gamma4]]、[[e-mbon-gamma2alpha1]] |
| PPL1-γ2α′1₂ ⊸ MBON-γ2α′1 | c_av ⊸ r_at | RSM | A, F | Aso 2014a; McCurdy 2021 | [[e-ppl1-gamma2alpha1]]、[[e-mbon-gamma2alpha1]] |
| MBON-γ2α′1 → PAM-β′2a | r_at → c_at | RSM | A, F | Aso 2014a; McCurdy 2021 | [[e-mbon-gamma2alpha1]]／無 |
| PAM-β′2a ⊸ MBON-γ5β′2a | c_at ⊸ r_av | RSM | A, F | Aso 2014a; McCurdy 2021 | 無／[[e-mbon-gamma5beta2a]] |
| MBON-γ5β′2a → PPL1-γ2α′1₂ | r_av → c_av | RSM | A | Li 2020 | [[e-mbon-gamma5beta2a]]、[[e-ppl1-gamma2alpha1]] |
| PPL1-γ2α′1₂ ⊸ MBON-α′1 | c_av ⊸ m_av | LTM | A | Aso 2014a | [[e-ppl1-gamma2alpha1]]／無 |
| MBON-α′1 → PPL1-γ2α′1₂ | m_av → c_av | LTM | A | Aso 2014a; Li 2020 | 無／[[e-ppl1-gamma2alpha1]] |
| PAM-β′2a ⊸ MBON-β2β′2a | c_at ⊸ m_at | LTM | A | Aso 2014a | 無 |
| MBON-β2β′2a → PAM-β′2a | m_at → c_at | LTM | A | Aso 2014a; Li 2020 | 無 |
| PPL1-γ2α′1₁ ⊸ MBON-α′1 | f_at ⊸ m_av | RLM | A | Aso 2014a | [[e-ppl1-gamma2alpha1]]／無 |
| MBON-α′1 → PAM-β2β′2a | m_av → f_av | RLM | A | Li 2020 | 無 |
| PAM-β2β′2a ⊸ MBON-β2β′2a | f_av ⊸ m_at | RLM | A | Aso 2014a | 無 |
| MBON-β2β′2a → PPL1-γ2α′1₁ | m_at → f_at | RLM | A | Li 2020 | 無／[[e-ppl1-gamma2alpha1]] |
| PPL1-γ2α′1₁ ⊸ MBON-γ2α′1 | f_at ⊸ r_at | MAM | A | Aso 2014a | [[e-ppl1-gamma2alpha1]]、[[e-mbon-gamma2alpha1]] |
| PAM-β2β′2a ⊸ MBON-γ5β′2a | f_av ⊸ r_av | MAM | A | Aso 2014a | 無／[[e-mbon-gamma5beta2a]] |

> **並列之後可以看到三件論文沒有並排講的事。**
> 其一，**20 條連結裡只有 7 條有功能證據（標 A, F），其餘 13 條只有解剖證據。** 而這 7 條全部集中在 SM、RM、RSM 三個微迴路（分別為 3、1、3 條），**LTM、RLM、MAM 三個微迴路（共 10 條連結，分別為 4、4、2 條）沒有任何一條標 F**——那三個正好是本篇用來解釋長期記憶與遺忘的部分。
> 其二，**文獻欄只出現六個出處**（Aso 2014a 17 次、Li 2020 5 次、McCurdy 2021 3 次、Pavlowsky 2018 2 次、Cohn 2015 1 次、Felsenberg 2018 1 次），其中 Aso 2014a 一篇就撐起 17 條。
> 其三，**PPL1-γ2α′1 出現 7 次（兩個下標合計），是全表最忙的一顆細胞**，而每半腦只有一顆。

### 附錄 2 表 1 重製：細胞數與驅動品系

> 依原文 Appendix 2—table 1 逐列重製（共 12 列），**並補上論文從未與細胞數並列的一欄：該細胞在 IC 裡的角色**（取自表 1）。原文註明資料來自 McCurdy et al. 2021 與 Aso et al. 2014a。

| 驅動品系 | 群集 | 神經元名稱 | 細胞數 | 短名 | 別名 | 在 IC 裡的角色 |
|---|---|---|---|---|---|---|
| MB011B | M4/M6 | MBON-γ5β′2a | 1 | MBON-01 | MB-M6 | 受抑型 r_av |
| MB399B | M4/M6 | MBON-β2β′2a | 1 | MBON-02 | — | 長期型 m_at |
| MB298B | MV2 | MBON-γ4>γ1γ2 | 1 | MBON-05 | — | 易變型 s_av |
| MB112C | — | MBON-γ1pedc>α/β | 1 | MBON-11 | MB-MVP2 | 易變型 s_at |
| MB077B | V3/V4 | MBON-γ2α′1 | 2 | MBON-12 | — | 受抑型 r_at |
| MB050B | V2 | MBON-α′1 | 3 | MBON-15 | — | 長期型 m_av |
| MB109B | PAM | PAM-β′2a | **6–9** | PAM-02 | — | 充電型 c_at |
| MB301B | PAM | PAM-β2β′2a | **>3** | PAM-04 | MB-M8 的子集 | 遺忘型 f_av |
| MB312B | PAM | PAM-γ4<γ1γ2 | **13–17** | PAM-07 | MB-AIM 的子集？ | 放電型 d_at |
| MB320C | PPL1 | PPL1-γ1ped | 1 | PPL1-01 | MB-MP1, MP | 放電型 d_av |
| MB296B1 | PPL1 | PPL1-γ2α′1₁ | 1 | PPL1-03 | MB-MV1 | 遺忘型 f_at |
| MB296B2 | PPL1 | PPL1-γ2α′1₂ | 1 | PPL1-03 | MB-MV1 | 充電型 c_av |

> **並列之後最重要的一件事：模型把每一型都當成一顆神經元，但三型 PAM 實際上各有 6–9、>3、13–17 顆。** 其中 PAM-γ4<γ1γ2（放電型 d_at）最多可達 17 顆，而模型用 1 顆代表它。**這一點論文完全沒有討論**；它的後果至少有兩層：一是同型內部可能有異質性（本庫 [[s-aso-2019-nitric-oxide-cotransmitter]] 與 [[s-jovanoski-2023-reward-seeking-despite-punishment]] 都顯示 PAM 次群會對不同的狀態分別反應），二是「一顆 MBON 收到幾顆同型 DAN 的輸入」會改變多巴胺因子的尺度，而權重是手調的，所以尺度被吸收進了手調的參數裡。
> 另外兩點：**MBON-γ2α′1 有 2 顆、MBON-α′1 有 3 顆**，模型同樣各用 1 顆；而**最後兩列是同一顆細胞的兩個終端**（同為 PPL1-03、同為 MB-MV1），所以表面上 12 列、實際上是 11 顆具名細胞型。

![Figure 5：易變與受抑記憶微迴路，鈣成像資料與模型並排](../../assets/gkanias2022-fig5.jpg)

<small>圖片出處：Gkanias E, McCurdy LY, Nitabach MN, Webb B. *eLife* 11:e75611 (2022)，Figure 5。CC BY；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8975552/)。</small>

> **原圖說（Figure 5）：** The susceptible and restrained microcircuits of the mushroom body. (**A**) Image of the attraction-driving susceptible and avoidance-driving restrained memory microcircuits made of the PPL1-γ1pedc, MBON-γ1pedc, and MBON-γ5β′2a neurons – created using the Virtual Fly Brain software (Milyaev et al., 2012). (**B**) Schematic representation of the susceptible and restrained memories microcircuits connected via the susceptible mushroom body output neuron (MBON). The responses of (**C**) the punishment-encoding discharging dopaminergic neuron (DAN), *d*~av~, (**D**) the attraction-driving susceptible MBON, *s*~at~, and (**E**) the avoidance-driving restrained MBON, *r*~av~, generated by experimental data (left) and the model (right) during the olfactory conditioning paradigms of *Figure 4D*. Lightest shades denote the extinction, mid shades the unpaired, and dark shades the reversal phase. For each trial, we report two consecutive time-steps: the off-shock (i.e., odour only) followed by the on-shock (i.e., paired odour and shock) when available (i.e., odour B in acquisition and odour A in reversal phase); otherwise, a second off-shock time-step (i.e., all the other phases).

**圖說中譯：** 蕈狀體的易變與受抑微迴路。(A) 由 PPL1-γ1pedc、MBON-γ1pedc 與 MBON-γ5β′2a 構成的「驅動吸引的易變記憶」與「驅動迴避的受抑記憶」微迴路影像，以 Virtual Fly Brain 軟體（Milyaev et al. 2012）繪製。(B) 經由易變型 MBON 相連的易變與受抑記憶微迴路示意圖。(C) 懲罰編碼的放電型 DAN（d_av）、(D) 驅動吸引的易變型 MBON（s_at）、(E) 驅動迴避的受抑型 MBON（r_av）在圖 4D 的嗅覺制約範式下的反應，由實驗資料（左）與模型（右）產生。最淺色代表消退階段、中間色代表非配對階段、深色代表反轉階段。每個回合報告兩個連續的時間步：先是 off-shock（只有氣味），接著在有電擊時是 on-shock（氣味與電擊配對，即 acquisition 的氣味 B 與反轉階段的氣味 A）；其餘情況則是第二個 off-shock 時間步。

**解讀：**
- **全圖最該看的是 C 格左右兩側的方向相反，而圖說與正文都沒有把它當成一個問題。** 鈣成像（左）中 PPL1-γ1pedc 對電擊的反應（紅點）在 acquisition 五個回合裡約為 0.75、0.62、0.62、0.45、0.30，**一路下降約 0.45**；模型（右）同一組紅點約為 0.52、0.68、0.80、0.85、0.90，**一路上升約 0.40**（皆 ※ 從圖判讀）。正文把資料側的下降歸為「對電擊的感覺適應，我們沒有納入模型」，但模型側的上升不是「沒有納入適應」的結果，而是**本篇主張的正回饋（DAN 壓低 MBON → 抑制解除 → DAN 更強）的直接預測**。換句話說：**本篇把這條正回饋拿去對真果蠅的量測，只有這一格與圖 7D 兩次，而這一格的結果與預測反向。**
- **D 格的氣味 B 列才是「學習發生了」的證據，而且資料與模型方向一致。** 鈣成像在 acquisition 五個回合的 **off-shock 點**（每個回合的第一個時間步，即只有氣味的那一刻）約為 0.99、0.52、0.29、0.11、0.06；模型同樣急降。**這一格是全圖最有說服力的一格。**（本頁各圖的判讀一律取 off-shock 點，除非另有標明；圖說寫明每個回合畫兩個連續時間步——off-shock 與 on-shock，兩者在 D 格可差 0.2 以上，所以不說明讀的是哪一點就無法複核。）
- **視覺陷阱：左側（實驗資料）在「R」底下保留了 5 格刻度，但只有前 2 格有資料。** 真果蠅的範式只做 2 個反轉回合（圖 4B 與方法節），模型做 5 個。不先看方法節的讀者，會以為實驗與模型的回合數相同。
- ⚠️ **圖說的色階說明在左側不成立。** 「最淺色＝消退、中間色＝非配對、深色＝反轉」描述的是模型那一側的三條線；實驗資料只做過反轉，左側本來就只有一種色階。圖說與圖 4D 的指涉把兩側當成同一個範式，屬單篇自身不一致。
- **E 格的模型（右）在反轉階段的峰值約 1.18，而同一格另兩條線分別約 0.32（非配對）與約 0.03（消退）。** 與非配對相比是約 3.7 倍的差距，這是模型對「受抑型 MBON 在相反價性被增強時會被放出來」的預測，**實驗資料無從對照**（沒做這兩種條件）。引用本篇說「模型重現了受抑型 MBON 的反應」時，只能指反轉那一條。
- **A 格的解剖影像出自 Virtual Fly Brain，不是本篇自己的成像。** 三顆細胞的形態來自公開資料庫；本篇的原創資料只有 C–E 左側的鈣訊號。

![Figure 10：六顆 MBON 的活動怎麼變成行為](../../assets/gkanias2022-fig10.jpg)

<small>圖片出處：Gkanias E, McCurdy LY, Nitabach MN, Webb B. *eLife* 11:e75611 (2022)，Figure 10。CC BY；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8975552/)。</small>

> **原圖說（Figure 10）：** The activity of the six mushroom body output neurons (MBONs) is translated into forces that drive a simulated fly towards or away from odour sources. For naive flies, the forces are balanced. When electric shock is paired with an odour, the balance changes towards the avoidance-driving MBONs, which drives the fly directly away from that odour. When sugar is paired with an odour, the balance changes to attraction, driving the fly towards that odour. Combining all attractive and repulsive forces for each odour source currently experienced by the fly produces an overall driving force, **v**, which determines the fly's behaviour.

**圖說中譯：** 六顆蕈狀體輸出神經元（MBON）的活動被轉換成驅動模擬果蠅靠近或遠離氣味源的力。對未受訓的果蠅而言，這些力是平衡的。當電擊與某個氣味配對時，平衡偏向驅動迴避的 MBON，使果蠅直接遠離該氣味。當糖與某個氣味配對時，平衡偏向吸引，驅使果蠅靠近該氣味。把果蠅當下經驗到的每個氣味源的所有吸引力與排斥力合起來，產生總驅動力 v，由它決定果蠅的行為。

**解讀：**
- **這張圖畫的是三對彈簧，而三對的時間常數完全不同——圖上看不出這件事。** 三根柱子由左到右是易變型、受抑型、長期型，它們在模型裡的學習速率相差很大，不過兩個尺度要分開講：在神經反應模擬裡，易變型在 acquisition 的**第二個 trial** 就改完（圖 5D）；在行為模擬裡，受抑型在前五個 **repeat** 影響最大、之後把控制權交給長期型（Figure 11—figure supplement 1 的敘述，本庫未取得圖）。**trial 與 repeat 不是同一個單位**（一個 repeat 是一整場 100 秒的實驗）。**圖把它們畫成三根等寬的柱子，等於把本篇最核心的「三種遺忘速度」這件事從圖上抹掉了。**
- **「naive fly 三對力平衡」是參數設定的結果，不是推導出來的。** 權重初始值 W_k2m ＝ 全 1 且 w_rest ＝ 1，所以起始必然平衡（記憶強度的定義就是偏離 w_rest 的幅度）。這一格示範的是定義，不是發現。
- **六個力相加除以 3 這個讀出方式（式 22、23）等於假設三型 MBON 對行為的貢獻相等。** 論文沒有為這個等權重提出依據。Figure 11—figure supplement 3（本庫未取得）顯示三型各自單獨也能控制行為，但「三者等權」與「三者都能單獨運作」是兩件事。
- **圖右半的向量圖只畫了吸引力與迴避力各兩條（對兩個氣味源），沒有畫雜訊項。** 實際的速度更新（式 26）還加了 σ ＝ 0.1 的高斯雜訊。**要注意兩個量不同量綱**：雜訊加在**正規化之前**的速度向量上，而 0.05 m/s 是正規化**之後**的步長（式 27 把方向保留、把長度換成固定值），所以不能直接說「每步偏移兩倍」；能說的是雜訊項在正規化前的尺度與吸引力同量級甚至更大。正文明說「當吸引力為零時，是雜訊加上前一刻的速度在驅動果蠅」——這是一個**條件句**。※ 推論：由圖 11B 下排個別果蠅的 PI 在回合之間大幅穿越整個縱軸來看，雜訊在許多時間步裡確實主導了方向；但論文沒有report雜訊與記憶驅動力的相對大小，所以「多數時候由雜訊驅動」不能當成論文的結論。

![Figure 11：100 隻模擬果蠅在兩團氣味中的行為](../../assets/gkanias2022-fig11.jpg)

<small>圖片出處：Gkanias E, McCurdy LY, Nitabach MN, Webb B. *eLife* 11:e75611 (2022)，Figure 11。CC BY；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8975552/)。</small>

> **原圖說（Figure 11，節錄 A 與 B 兩項）：** The behaviour of the animal controlled by its neurons during the freely moving flies simulation. The *n* = 100 simulated flies are exposed to a mixture of two odours, whose relative intensity depends on the position of the simulated flies in space. (**A**) Each experiment lasts for 100 s where: the flies are placed at the centre of the arena in time-step *t* = −20 s. During the first 20 s (pre-training phase, *t* ∈ [−20, 0]), the flies explore the arena without any reinforcement (blue tracks). In the next 30 s (training phase, *t* ∈ [0, 30]), they conditionally receive reinforcement under one of the six training cases shown on the right: using sugar (green) or shock (red); and reinforcing around odour A (shock + odour A), odour B (shock + odour B), or both odours (shock + odour A/B). During the last 50 s (post-training phase *t* ∈ [30, 80]), they continue being exposed to the odours without receiving a reinforcement (black tracks). We repeat this experiment (including all its phases) 10 times in order to show the effects of the long-term memory in the behaviour. (**B**) Behavioural summary of a subset of simulated flies that visited both odours at any time during the 10 repeats. Columns show the different conditions and the population that was recorded visiting both odours. Top row: the normalised cumulative time spent exposed in odour A (pink lines) or odour B (yellow lines; note that this line is reversed). For each repeat, we present three values (average over all the pre-training, training, and post-training time-steps, respectively) where the values associated with the training phase are marked with red or green dots when punishment or reward has been delivered to that odour, respectively. Thin lines show three representative samples of individual flies. Thick lines show the median over the simulated flies that visited both odours. Bottom row: the preference index (PI) to each odour extracted by the above cumulative times.

**圖說中譯：** 自由行走模擬中由神經元控制的動物行為。n ＝ 100 隻模擬果蠅暴露在兩種氣味的混合中，相對強度取決於果蠅在空間中的位置。(A) 每次實驗持續 100 秒：果蠅在 t ＝ −20 秒被放在場地中央。前 20 秒（訓練前階段）牠們在沒有任何增強的情況下探索場地（藍色軌跡）。接下來 30 秒（訓練階段）牠們依右側所示六種訓練情況之一有條件地接受增強：用糖（綠）或電擊（紅）；增強施於氣味 A 周圍、氣味 B 周圍，或兩種氣味周圍。最後 50 秒（訓練後階段）牠們繼續暴露於氣味但不再接受增強（黑色軌跡）。整套實驗（含所有階段）重複 10 次，以顯示長期記憶對行為的影響。(B) 在 10 個回合中任一時刻造訪過兩種氣味的那一部分模擬果蠅的行為摘要。各欄為不同條件，並標出被記錄到造訪兩種氣味的族群數。上排：在氣味 A（粉紅線）或氣味 B（黃線，注意此線是反向的）中累積暴露時間的正規化值。每個回合呈現三個值（分別為訓練前、訓練中、訓練後所有時間步的平均），訓練階段的值在該氣味被施以懲罰或獎賞時分別以紅點或綠點標示。細線為三隻個別果蠅的代表性樣本。粗線為造訪過兩種氣味的模擬果蠅之中位數。下排：由上述累積時間導出的各氣味偏好指數（PI）。

**解讀：**
- **全圖最重要的數字是六個 n，而它們在圖上只是六個小字。** 100 隻模擬果蠅中被納入統計的：電擊＋A 為 41、電擊＋B 為 49、**電擊＋A/B 僅 23**、糖＋A 為 82、糖＋B 為 76、糖＋A/B 為 90。納入條件是「在 10 個回合中造訪過兩種氣味至少 1 秒」。**電擊組平均只剩約 38%，糖組剩約 83%。** ※ 推論：**這個篩選的方向正好與結論同向**——學會躲避的果蠅就不會去造訪被電的那團氣味，於是被剔除；依據就是兩種增強之間那個兩倍的納入率差距。論文對低造訪率給的是另一個解釋（前幾個回合多數模擬果蠅還沒走進任何氣味區，因為每次都從中央重新開始），**兩種原因可以並存，論文沒有分開討論，也沒有報告被排除者的行為。**
- **「糖組的 PI 比電擊組小」這個現象還有一個分母上的原因，而它就寫在同一節的正文裡。** PI 的分母是兩種氣味累積停留時間之和（式 29）。看上排：糖的三組中 C_A 與 C_B 兩條線**都往外張開**（粉紅往上、黃往下，兩者皆增加），電擊的三組則主要是一條往下掉。正文自己寫了「模擬果蠅在氣味與糖配對時，似乎增加了待在**兩種**氣味中的時間」。**兩種都增加 → 分母變大 → PI 變小。** 論文對這個現象給的是迴路層面的解釋——易變型 MBON 立刻擋住果蠅靠近被電的氣味、卻允許牠靠近加糖的氣味，而兩側易變型 MBON 之間缺少互惠連結——並引 Krashes & Waddell 2011 說與實驗資料相符。**它沒有處理分母這一層**，所以這個 PI 差異不能單獨當成任何機制的證據。
- **下排的細灰線（個別果蠅）在每個回合之間劇烈上下穿越整個縱軸。** 這與圖 10 解讀裡算出的「雜訊標準差是步長兩倍」一致：**單隻模擬果蠅的 PI 幾乎沒有訊息，全部的訊息在中位數（粗線）上。** 論文說細線是「三隻代表性樣本」，但它們代表的其實是雜訊的幅度。
- **第 3 欄（電擊＋兩種氣味都配）的下排在第 3 個回合有一個孤立的深谷（約 −0.33），其餘回合貼在 0 附近。** 這一欄 n 只有 23，一個離群個體就足以把中位數拉動。論文對這一欄的敘述是「兩種都被罰時，牠們同樣不偏好任何一種」，沒有提那個深谷。
- **A 格右側的「6 different training cases」用虛線圓圈標出施加增強的區域，半徑 ρ_US ＝ 0.3，而氣味可偵測的半徑約 0.58。** 兩者差了將近一倍——也就是說，模擬果蠅可以在聞得到氣味、但不會被電的範圍內活動。**這個「安全距離」是所有迴避行為得以表現的前提，圖上只用虛線圈表示，正文寫在方法節。**

![Figure 16：DPR 重現 Handler 2019 的時序依賴](../../assets/gkanias2022-fig16.jpg)

<small>圖片出處：Gkanias E, McCurdy LY, Nitabach MN, Webb B. *eLife* 11:e75611 (2022)，Figure 16。CC BY；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8975552/)。</small>

> **原圖說（Figure 16）：** The effect of the ER-Ca^2+^ and cAMP based on the order of the conditional stimuli (CS) and unconditional stimuli (US). (**A**) Normalised mean change of the synaptic weight plotted as a function of the Δ*s* (US start – CS start), similar to Handler et al., 2019, Figure 5F (blue line). For ease of comparison, the predicted mean values are drawn on the top of the data (mean ± SEM) from the original paper (Handler et al., 2019); grey lines and error bars. (**B**) Detailed ER-Ca^2+^ and cAMP responses reproduced for the different Δ*s*, and their result synaptic weight change. Black arrowhead marks the time of the CS (duration 0.5 s); red arrowhead marks the time of the US (duration 0.6 s), similar to Handler et al., 2019, Figure 5D. For ease of comparison, the predicted responses are drawn on the top of the data from the original paper (Handler et al., 2019); grey lines.

**圖說中譯：** ER-Ca²⁺ 與 cAMP 的效果，依條件刺激（CS）與非條件刺激（US）的先後順序而定。(A) 突觸權重的正規化平均變化，繪為 Δs（US 開始時間 − CS 開始時間）的函數，與 Handler et al. 2019 圖 5F（藍線）類似。為便於比較，預測的平均值畫在原論文（Handler et al. 2019）資料（平均 ± SEM）之上；灰線與誤差棒為原論文資料。(B) 針對不同 Δs 重現的 ER-Ca²⁺ 與 cAMP 詳細反應，以及由此得到的突觸權重變化。黑色箭頭標示 CS 的時間（持續 0.5 秒）；紅色箭頭標示 US 的時間（持續 0.6 秒），與 Handler et al. 2019 圖 5D 類似。為便於比較，預測的反應畫在原論文資料之上；灰線為原論文資料。

**解讀：**
- **r ＝ 0.98、p < 3.9 × 10⁻⁴ 只印在 A 格裡，正文一個字都沒提。** 本頁已 `grep` 過全文文字檔，`0.98` 與 `3.9` 都只出現在圖上。**本篇有兩個定量的擬合指標，另一個（r ＝ 0.76）在正文裡寫了兩次，這一個卻只在圖上。**
- **這個 0.98 掩蓋了一個約三分之二的幅度落差，而落差正好發生在本篇最在意的那個時間點。** 在 Δs ＝ −1.2 秒（電擊比氣味早 1.2 秒，即逆向制約效果最強處），資料（灰線）約 +0.57，模型（黑方塊）約 +0.17（※ 從圖判讀，誤差約 ±0.05）。**模型抓到了符號與轉折位置，沒有抓到幅度。** 相關係數只看排序關係、不懲罰系統性的尺度偏差，所以 0.98 與「低估三分之二」完全可以並存。**逆向制約正是本篇主張 DPR 勝過 RPE 的關鍵現象，所以這個落差不是細節。**
- **那條相關只用 6 個資料點，而且 x 軸有兩處斷軸。** A 格的 x 軸在 −6 與 −2 之間、2 與 6 之間各有斷口，6 個點中有 2 個（±6 秒）落在斷軸外。**兩個端點同時是「效果接近零」的點**，它們在相關係數裡的槓桿很大。
- **B 格六欄裡，模型（彩色線）與資料（灰線）在 Δs ＝ 0.0 與 +0.5 兩欄的 cAMP 幅度差距最大**：資料的 cAMP 峰值明顯高於模型。Δs ＝ +0.5 秒是標準的順向制約（氣味先、電擊後）；Δs ＝ 0.0 嚴格說是兩者同時開始，不算「氣味先」。所以模型在順向與逆向兩端都低估幅度，只是逆向那端影響到的是本篇的主張。
- **A 格的圖例容易誤讀。** 圖例寫「model」後面跟著橘色線、藍色線與黑色方塊三個記號，「data」後面是灰色誤差棒。但 A 格裡只有黑方塊（模型）與灰線（資料）；橘色與藍色是 B 格的 ER-Ca²⁺ 與 cAMP。**同一個圖例同時服務兩格，而兩格的內容不同。**
- **B 格最底下一列（ΔW）的灰色資料曲線在 Δs ＝ 0.0 與 +0.5 兩欄有明顯的向下大擺動，模型（黑線）幾乎是平的。** 圖說沒有說明 ΔW 那一列的灰線是怎麼從 Handler 2019 的資料得到的（原文只說「similar to Handler et al. 2019, Figure 5D」）。※ 推論：那應是由該篇的 ER-Ca²⁺ 與 cAMP 量測代入式 (31) 算出的，但論文沒有寫明，本頁無法確認：**？待查。**

---

## 相關

- [[numbers]] — 本篇貢獻了 IC 的全部模型參數（PN／KC／DAN／MBON 數目、權重矩陣、偏壓、時間常數、活化函數上限）、鈣成像的取樣與刺激參數（357 隻果蠅、43 型神經元、120 V／100 ms）、兩個擬合指標（r ＝ 0.76 與只印在圖上的 r ＝ 0.98），以及圖 11 六組被納入統計的樣本數
- 主題：[[t-dopamine-to-plasticity]]（本篇提出的 DPR 是這條線上第一個「KC 安靜時也更新」的規則）、[[t-mbon-dan-feedback]]（本篇把回饋連結當成角色分化的來源）、[[t-memory-updating]]（遺忘型 DAN 與記憶同化機制）、[[t-timing-rules]]（逆向制約的時序依賴）
- 概念：[[c-prediction-error]]（本篇是庫內唯一把 RPE 當成對照組跑過一遍的來源）、[[c-kc-mbon-plasticity]]、[[c-memory-consolidation]]、[[c-active-forgetting]]、[[c-connectome-model]]、[[c-second-order-conditioning]]、[[c-cs-us-timing]]、[[c-sparse-coding]]、[[c-valence-coding]]、[[c-performance-index]]、[[c-mb-compartment]]、[[c-appetitive-memory]]
- 實體：[[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-mbon]]、[[e-dopaminergic-neuron]]、[[e-mbon-gamma1pedc]]、[[e-mbon-gamma5beta2a]]、[[e-mbon-gamma2alpha1]]、[[e-mbon-gamma4]]、[[e-ppl1-gamma1pedc]]、[[e-ppl1-gamma2alpha1]]、[[e-pam-alpha1]]、[[e-mbon-alpha1]]、[[e-dopamine-receptor]]、[[e-apl-neuron]]、[[e-gcamp]]、[[e-split-gal4]]
- 來源（對照模型，2026-12-02 新增）：[[s-jiang-2021-heterogeneous-dopamine-model]]（2021，本篇之前一年）。**本篇用來排除 RPE 的那條判準在該篇身上切不開**：該篇的主規則（式 4）兩項都帶 KC 的活動，KC 安靜時突觸完全不動（符合本篇的判準）；但它為持續學習加的式 (5) 多了一項 β·r̄^DAN^，**那就是「KC 安靜、DAN 放電 → 權重上升」**，而且引的正是本篇也會用到的 [[s-cohn-2015-coordinated-neuromodulation]]。見 [[c-prediction-error]] 陷阱 14
- 矛盾與未解問題：[[syn-contradictions]] 3.36（同一顆 PPL1-γ2α′1 的兩個軸突終端是不是兩個獨立的功能單位）、3.37（「KC 安靜時突觸也會改變」在果蠅身上沒有被直接量過，而 DPR 與 RPE 的分界完全靠它）
- 待開頁面：`c-dopaminergic-plasticity-rule`（本篇的 DPR 本身）、`c-winner-take-all`、`c-exploration-exploitation`、`e-mbon-alpha-prime-1`、`e-mbon-beta2beta2a`、`e-pam-beta-prime-2a`、`e-pam-beta2beta2a`、`e-pam-gamma4`、`e-mb296b`、[[e-mb011b]]（2026-12-04 已開頁）、`e-mb399b`、`e-mb298b`、`e-mb077b`、`e-mb050b`、`e-mb109b`、`e-mb301b`、`e-mb312b`、[[e-mb320c]]、`e-virtual-fly-brain`、`e-incentive-circuit-code`

## 出處

Gkanias, E., McCurdy, L. Y., Nitabach, M. N., and Webb, B. (2022). An incentive circuit for memory dynamics in the mushroom body of *Drosophila melanogaster*. *eLife* 11, e75611. https://doi.org/10.7554/eLife.75611

本篇為 Creative Commons Attribution（CC BY）開放取用，版權屬作者（© Gkanias et al.）。圖片擷取自原文，依該授權在標明出處的條件下重製，本庫以教學與評論目的引用。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC8975552/ 免費閱讀。程式碼見 https://github.com/InsectRobotics/IncentiveCircuit 。
