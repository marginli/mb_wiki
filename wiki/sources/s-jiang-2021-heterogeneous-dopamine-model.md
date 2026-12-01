---
title: "Models of heterogeneous dopamine signaling in an insect learning and memory center"
citation: "PLoS Computational Biology 17(8), e1009205 (2021). doi: 10.1371/journal.pcbi.1009205 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/)"
created: 2026-12-02
updated: 2026-12-02
tags: [source, active, mb-learning, mb-memory-dynamics]
confidence: high
---

<!-- 本機 PDF：papers/2021-Models%20of%20heterogeneous%20dopamine%20signaling%20in%20an%20insect%20learning%20and%20memory%20center.pdf -->

# Models of heterogeneous dopamine signaling in an insect learning and memory center

**一個昆蟲學習與記憶中樞裡異質多巴胺訊號的模型**

| | |
|---|---|
| **出處** | PLoS Computational Biology 17(8), e1009205 (2021). doi: 10.1371/journal.pcbi.1009205 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/) |
| 日期 | 收稿 2020-06-09・接受 2021-06-22・出版 2021-08-10（三個日期都印在 PDF 第 1 頁側欄） |
| 通訊作者 | Ashok Litwin-Kumar（阿修克・利特溫－庫馬），a.litwin-kumar@columbia.edu |
| 作者 | 2 人：Linnie Jiang（江琳霓，音譯）、Ashok Litwin-Kumar。無共同第一作者標示。**與本庫有關的人：通訊作者 Ashok Litwin-Kumar 是本庫四篇來源的共同作者**——[[s-aso-2019-nitric-oxide-cotransmitter]]（負責模型的形式分析）、[[s-li-2020-mb-connectome]]、[[s-yamada-2023-second-order-conditioning]]（負責迴歸分析與督導）、[[s-ganguly-2024-visual-inputs-to-kc]]（作者第 3 位） |
| 機構 | 1 美國哥倫比亞大學 Mortimer B. Zuckerman 心智腦行為研究所神經科學系（紐約）；2 美國史丹佛大學神經科學學程（加州）。第一作者同時列在 1 與 2，通訊作者只列 1 |
| 資料庫 | 模型程式碼在 GitHub [alitwinkumar/jiang_litwin-kumar_mb_rnn](https://github.com/alitwinkumar/jiang_litwin-kumar_mb_rnn)。**本篇不產生任何實驗資料**，也不使用任何既有的實驗資料集做擬合——它是純粹的模型論文，全部結果都是模擬輸出 |
| 補充資料 | Supporting information 共 **7 張補充圖（S1–S7 Fig）**，全部為 EPS 檔、各自獨立下載，**沒有補充表、沒有補充影片、沒有補充文字**。七張已於 2026-12-02 自出版社下載到 `.cache/supp/jiang2021/` 並轉成點陣圖逐張看過（CC BY，合法）。**本機 PDF 的 29 頁含正文、S1–S7 的完整圖說（第 23–25 頁）、致謝、作者貢獻與參考文獻，但不含補充圖本身** |
| 編輯／審查 | 期刊編輯 Abigail Morrison（德國于利希研究中心）。**本篇沒有公開的同儕審查紀錄可查**（與 [[s-bennett-2021-rpe-model]] 不同——那一篇的 29 頁審查報告是本庫稽核時最有用的材料之一）。2026-12-02 更正：本列原寫「*PLoS Computational Biology* 不釋出審查報告」，那是過度斷言；PLOS 的公開審查歷程是作者選擇制，只能說**本篇沒有公開** |

> 與本庫有關的作者：**通訊作者 Litwin-Kumar 本人**（見上表作者列的四篇）。致謝欄感謝 **L. F. Abbott、Y. Aso、R. Axel、V. Ruta、M. Zlatic、A. Cardona** 的討論，並特別感謝 Abbott 在本研究發展期間的討論。其中 **Aso**（[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-aso-2023-upwind-neurons]]）與 **Ruta**（[[s-cohn-2015-coordinated-neuromodulation]]、[[s-handler-2019-dopamine-receptor-timing]]）都是本庫多篇來源的作者，而本篇所用的可塑性規則正是取自 Ruta 實驗室的 [[s-handler-2019-dopamine-receptor-timing]]。**通訊作者本人也是本庫多篇來源的共同作者**（上表列的四篇，另有 Eichler et al. 2017 的幼蟲連結體與 [[s-eschbach-2021-learned-innate-valence-integration]] 的 2020 年前作，兩者不在庫內），但本篇沒有用到那些連結體資料。經費來自哥倫比亞大學 1939 級暑期研究獎學金、哥倫比亞科學研究學者計畫、Burroughs-Wellcome 基金會、NIH BRAIN Initiative（R01EB029858）、Simons 全腦協作計畫、Gatsby 慈善基金會與 NSF NeuroNex（DBI-1707398）。
>
> **本篇為 CC BY 開放取用**（版權聲明印在 PDF 第 1 頁：© 2021 Jiang, Litwin-Kumar），圖片與 PDF 可自由使用與散布。本頁仍逐圖標明出處與授權。

---

## 為什麼重要

**本庫到這一篇為止，「果蠅的多巴胺神經元（DAN）在報告什麼」已經有三種答案，而本篇是第三種。** 第一種是「報告發生了什麼」——被電就放電、吃到糖就放電，本庫大部分實驗來源的讀法。第二種是「報告比預期多了多少」，也就是預測誤差（本篇一律寫 reward prediction error，獎賞預測誤差；[[s-bennett-2021-rpe-model]] 寫的是 reinforcement prediction error，兩者在本庫同收於 [[c-prediction-error]]），[[s-bennett-2021-rpe-model]] 主張它可以在蕈狀體裡實作出來、[[s-gkanias-2022-incentive-circuit]] 主張它會垮。**本篇走的是第三條路：不預先規定 DAN 報告什麼，只規定整個網路最後要會做哪些事，讓最佳化自己決定每顆 DAN 什麼時候該放電。** 然後回頭去看那些 DAN 在做什麼——結論是每一顆的調諧都不一樣，但把二十顆一起看時，第一個主成分長得像 RPE。

**這個方法上的差別決定了它能回答什麼問題。** 前兩篇都是先寫下一條規則、再問「這條規則能不能重現實驗」；本篇先寫下一組作業、再問「要解決這些作業，DAN 必須長什麼樣」。**所以它是庫內第一篇正面處理「DAN 為什麼會對新奇度、移動、內在狀態有反應」的來源**——這些反應在前兩篇的框架裡是雜訊，在本篇裡是作業要求的直接後果：你要網路同時報告新奇度，DAN 就會長出對新奇的反應。庫內**兩筆**相關觀察（[[s-cohn-2015-coordinated-neuromodulation]] 的掙扎／靜止樣式與走路時 DAN 相關性的改變、[[s-jovanoski-2023-reward-seeking-despite-punishment]] 的飢餓與脫水各自調高特定 PAM 次群）第一次有了一個共同的解釋框架；**第三類（新奇度）庫內一筆都沒有**——本篇引的 Hattori et al. 2017 不是本庫的來源。

**第三件事是本頁稽核出來的，而它直接削弱本篇最核心的宣稱。** 「RPE 是族群活動的**主要**模式」這句話，全篇沒有一個數字支持——論文從未報告任何主成分的變異解釋量（本頁已 grep 全文的 `varian`、`variance`、`explain`、`fraction`：`variance` 只命中權重初始化那兩處，`explain` 只命中討論節一句與變異量無關的話，`fraction` 零命中）。更要緊的是，同一篇的下一張圖就反證了它：**加上「報告新奇度」這個作業之後，第一主成分變成新奇度，而會換號的那個誤差樣成分退到第二主成分**（圖 6B 對照圖 5C；**※ 從圖判讀＋推論——論文只說 PC1 對新奇度有選擇性，沒有說誤差樣成分退到 PC2**），而論文的討論節仍然把「RPE 應該浮現為主要模式」列為預測。**所以這一篇留給實驗者的那個預測，連它自己都只在一種作業組合下成立。**

---

## 論文摘要（原文與中譯）

> 本篇為不分段的單段摘要，以下照原文排列。（論文另有一段 PLOS 要求的白話版「Author summary」，印在 PDF 第 1 頁下半；本節依規格只收正式摘要，不收它。）

> The *Drosophila* mushroom body exhibits dopamine dependent synaptic plasticity that underlies the acquisition of associative memories. Recordings of dopamine neurons in this system have identified signals related to external reinforcement such as reward and punishment. However, other factors including locomotion, novelty, reward expectation, and internal state have also recently been shown to modulate dopamine neurons. This heterogeneity is at odds with typical modeling approaches in which these neurons are assumed to encode a global, scalar error signal. How is dopamine dependent plasticity coordinated in the presence of such heterogeneity? We develop a modeling approach that infers a pattern of dopamine activity sufficient to solve defined behavioral tasks, given architectural constraints informed by knowledge of mushroom body circuitry. Model dopamine neurons exhibit diverse tuning to task parameters while nonetheless producing coherent learned behaviors. Notably, reward prediction error emerges as a mode of population activity distributed across these neurons. Our results provide a mechanistic framework that accounts for the heterogeneity of dopamine activity during learning and behavior.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 果蠅的蕈狀體展現出依賴多巴胺的突觸可塑性，而這種可塑性是聯結式記憶獲得的基礎。在這個系統中記錄多巴胺神經元，已經辨識出與外在增強（例如獎賞與懲罰）相關的訊號。然而近來也顯示，包括移動、新奇性、獎賞預期與內在狀態在內的其他因素同樣會調控多巴胺神經元。這種異質性與典型的建模取徑相牴觸——那些取徑假設這些神經元編碼的是一個全域的純量誤差訊號。在這樣的異質性之下，依賴多巴胺的可塑性是怎麼被協調的？我們發展出一套建模取徑：在以蕈狀體迴路知識為依據的架構限制之下，推斷出一組足以解決既定行為作業的多巴胺活動樣式。模型中的多巴胺神經元對作業參數展現出多樣的調諧，卻仍然產生一致的習得行為。值得注意的是，獎賞預測誤差浮現為一個分散在這些神經元之間的族群活動模式。我們的結果提供了一個機制性的框架，用以解釋學習與行為期間多巴胺活動的異質性。

---

## 科普文

想像一個二十人的樂團正在演奏一段旋律。你把麥克風一支一支湊到每位樂手面前聽，會發現沒有任何一支麥克風裡有那段旋律：有人在打拍子，有人只負責某幾個和弦，有人大部分時間在休息。**旋律不存在於任何一位樂手身上，它只在二十個聲部同時響起時才存在。** 這篇論文主張，果蠅腦中的教學訊號可能就是這樣一個東西。

### 難題：教科書要求一個數字，實驗量到一團雜訊

果蠅把氣味和好壞連起來的地方叫**蕈狀體**（mushroom body）。氣味由約兩千顆**Kenyon 細胞**（Kenyon cell, KC）代表，每種氣味只點亮其中一小撮；這些細胞把訊號送給少數幾十顆**蕈狀體輸出神經元**（mushroom body output neuron, MBON）。哪幾顆 MBON 比較活躍，決定果蠅要靠近還是走開。負責「教」的是**多巴胺神經元**（dopaminergic neuron, DAN）：KC 與 DAN 在短時間內同時活躍時，兩者之間的那條連線就會變強或變弱，方向取決於誰先誰後。蕈狀體被切成十幾個**區室**（compartment），每一格有自己的 MBON 與自己的 DAN。（這一段的三個數字——約兩千顆 KC、幾十顆 MBON、十幾個區室——講的是真果蠅，來自本庫其他來源，不是本篇量的。本篇的模型是一個縮小但不等比的版本，下一節會看到。）

教科書版本的學習理論對 DAN 有一個很強的要求：它應該報告一個數字——**增強預測誤差**（reinforcement prediction error，以下簡稱「誤差」），也就是「實際拿到的好處」減去「事先預期的好處」。這個數字被廣播到整個系統，哪條連線該改、改多少，全看它。

**但近十幾年的紀錄把這個圖像拆了。** 果蠅的 DAN 不只對獎賞和懲罰有反應：牠走路時會放電，聞到沒聞過的氣味時會放電，飢餓與吃飽時的基線不一樣。如果 DAN 報告的是一個純量誤差，這些反應就都是雜訊；而它們太大、太有規律，不像雜訊。

### 解法：不要規定它報什麼，規定它要會做什麼

作者的作法是把問題倒過來問。他們搭了一個小網路：200 顆 KC、20 顆 MBON、20 顆 DAN，再加 60 顆「回饋神經元」代表任何繞回蕈狀體的路徑；MBON、DAN 與回饋神經元之間可以任意相連，唯一的硬性限制是 DAN 不直接改變 MBON 的放電，只改變 KC→MBON 那些連線的強度——而且改變的方式必須照一條**實驗量到的規則**（取自 [[s-handler-2019-dopamine-receptor-timing]]：KC 先、DAN 後則連線變弱；DAN 先、KC 後則變強）。

接著分兩階段。**第一階段**用機器學習的標準手法（**梯度下降**，gradient descent：反覆微調參數，讓「做錯的程度」變小）去調**輸出迴路的權重**——也就是 MBON、DAN 與回饋神經元三者之間那一百顆神經元的相互連線，以及外界訊號送進來的那一組連線；**KC→MBON 那一層不在被調之列**，它從頭到尾只照實驗規則走。調到網路學得會指定的作業為止。作者明說這一階段代表的是**演化與發育**——是「出廠設定」怎麼被決定，不是果蠅一生中的學習。**第二階段**把這些權重凍結，只留下那條實驗規則還能動，然後丟全新的氣味與全新的作業給它。這種「先學會怎麼學，再去學」的作法叫**後設學習**（meta-learning）。

**關鍵在於：這套流程從頭到尾沒有任何一行規定 DAN 要報告什麼。** 每顆 DAN 什麼時候放電，完全是為了讓網路把作業做對而被調出來的。

這裡也看得出模型與真果蠅的對應不是等比例縮放：KC 由約兩千顆縮成 200 顆（十分之一），區室卻由真果蠅的十幾個變成 **20 個**（反而變多）。作者沒有解釋這個選擇；後面會看到區室數在論文裡被單獨當成一個變數掃過。

要學的作業分成四類。第一類是制約：氣味配獎賞（一階制約）、學會之後只給氣味不給獎賞（消退）、再用舊氣味去教新氣味（二階制約）。第二類是一次又一次不斷形成新聯結（持續學習）。第三類是把氣味和「切換到某個內在狀態」這件事接起來（論文的三個狀態是抽象的，沒有指定對應到飢餓或口渴之類的任何東西）。第四類是在一個二維空間裡循著氣味羽流走到獎賞氣味的來源。

### 結果：旋律在族群裡

結果有四件事值得記。

**一、回饋迴路是消退與二階制約的必要條件，但不是一階制約的。** 把輸出迴路裡那些繞回來的連線拿掉之後，網路照樣學得會「氣味 A 配糖」（錯誤率與完整網路沒有差別）；但消退的錯誤率從約 0.05 跳到約 0.54，二階制約更是從約 0.03 跳到 1.00，也就是完全做不到。**這給了一個乾淨的分界：最簡單的制約不需要回饋迴路，用舊記憶去改寫或建立新記憶才需要。**

**二、沒有可塑性的網路會「認錯氣味」。** 作者做了一組對照：把那條可塑性規則整個拿掉，改成用梯度下降把 KC→MBON 的連線一次調好、之後固定不動，讓記憶只能靠神經活動本身維持。環境裡只有兩種氣味時這樣行得通；氣味變多之後，網路開始把學到的好惡**套到沒受過訓練的氣味頭上**。衡量的方式是「網路對受訓氣味報出的價值，比對中性氣味報出的多多少」——完全分得開時這個差約為 1，完全分不開時為 0。兩種氣味時是 0.93，二十種氣味時只剩約 0.11；而有可塑性的網路不論幾種氣味都維持在約 0.88。**可塑性買到的不是「能不能學」，而是「學完之後認不認得是哪一個」。**

**三、每顆 DAN 對什麼有反應都不一樣，而誤差出現在族群層次。** 二十顆模型 DAN 的反應各不相同：有的只對獎賞放電，有的也對預告獎賞的氣味放電，有的在「該來的獎賞沒來」時放電率下降。作者對這二十條曲線做**主成分分析**（principal components analysis：把一群訊號拆成幾個最主要的共同變化樣式），**第一個樣式的走向就像誤差**——拿到獎賞時這個量往正的方向偏、拿到懲罰時往負的方向偏，而預期的好處沒出現時立刻翻號。這就是樂團的比喻：誤差不在任何一顆 DAN 身上，它在二十顆一起看的時候才出現。

**四、不斷學新東西，需要一股「不挑對象」把連線往上推的力量。**（注意這裡的「推上去」指的是突觸連線變強，與前面的「獎賞或懲罰」是兩件事。）不斷形成新聯結時，連線強度會一路被壓到最低而失去可用範圍。作者借用一個實驗事實（[[s-cohn-2015-coordinated-neuromodulation]]：KC 安靜時單獨活化 DAN，連線反而變強）加進規則裡，讓 DAN 一放電就把該格所有連線往上推一點。加了之後錯誤率從約 0.49 降到約 0.30——**所謂錯誤率，是「網路報出的價值與正確答案差太多」的試驗所占的比例**（這一組作業的判定門檻比前面幾組寬）。

### 最後一段，留給最容易被誤讀的一點

**「誤差浮現了」不是「果蠅在算誤差」的證據。** 它的意思只是：如果你要求一個照著果蠅的可塑性規則運作的網路學會消退與二階制約，那麼誤差這個量就會出現在它的族群活動裡，不必有人把它寫進去。這是一個關於模型的結論，對真果蠅只是一個**待檢驗的預測**。

而要檢驗這個預測，必須知道那個主成分到底占了多少份量——占八成和占兩成是完全不同的兩回事。**論文從未報告這個數字。** 更麻煩的是，同一篇的下一張圖就顯示它不穩定：作者只是多要求網路報告「這個氣味有沒有聞過」，第一主成分就變成了新奇度，像誤差的那個成分退到第二位（**這個對照是本庫看圖得到的，論文沒有說**）。**所以本篇真正站得住的結論是比較弱、但也比較重要的那一句：DAN 的異質性不是雜訊，而是作業要求的直接後果。**

---

## 專業文

### 本頁用語

| 詞 | 本頁的意思 |
|---|---|
| 最佳化階段／測驗階段 | 本篇的兩個階段。最佳化階段用梯度下降調 **W**~recur~、**W**~ext~、**W**~readout~ 與偏壓 **b**；測驗階段把這些凍結，只留 KC→MBON 的可塑性。作者把前者對應到演化與發育，不是果蠅的學習 |
| 後設學習（meta-learning） | 「學習如何學習」。本篇指用梯度下降去調出一個「之後只靠實驗規則就能學新東西」的網路 |
| 適任痕跡（eligibility trace） | 本篇寫作 r̄，是把 KC 或 DAN 的放電率做低通濾波得到的、會衰減的量，用來記住「我最近活躍過」。**兩個濾波器的時間常數決定可塑性的時間窗，而論文從未給出它們的值**（見五、第 1 條） |
| 順向配對／逆向配對 | 順向＝KC 先、DAN 後（本篇規則給削弱）；逆向＝DAN 先、KC 後（給增強）。與 [[s-handler-2019-dopamine-receptor-timing]] 的定義一致 |
| 非專一增強（non-specific potentiation） | 式 (5) 多出來的 β·r̄^DAN^ 項：DAN 一放電就把該格所有 KC→MBON 連線往上推，**不管 KC 有沒有活動**。β 逐格由梯度下降決定、限定非負 |
| 誤差率（error rate） | 本篇的主要效能指標：測驗期間「報告出來的價值」與「目標價值」差超過一個門檻的試驗比例。**門檻不是固定的**——圖 3 用 0.2、圖 7 用 0.5（作者說持續學習較難，所以放寬）；**圖 8D 的圖說沒有給門檻**，本頁假定它與圖 3 相同（※ 推論） |
| 位置誤差（position error） | 導航作業的指標。圖 9C 縱軸標「Position error (m)」，圖說寫 mean-squared distance（見五、第 6 條的單位問題） |
| 價值（valence） | 本篇的 MBON 讀出量，正值＝趨近、負值＝迴避。與 [[c-valence-coding]] 同義 |
| 網路實現（network realization） | 同一套設定、不同亂數種子各自最佳化出來的一個網路。本篇的統計單位是它，不是試驗 |

### 一、概述

**主要問題：** 如果 DAN 的活動被獎賞與懲罰以外的變數（新奇度、移動、預期、內在狀態）調控，而且調控方式在不同 DAN 之間各不相同，那麼依賴多巴胺的突觸可塑性要怎麼被協調，才能讓整體行為仍然正確？

**重要性：** 這個問題把「異質性」從一個要被解釋掉的麻煩，變成一個可以被利用的設計。本篇的答案是：異質性是作業要求的後果，而把作業寫清楚之後，異質性與一致的行為並不衝突。

**發表當時的領域現狀（2021 年 8 月）：** 「DAN 傳遞純量誤差訊號」來自哺乳類中腦的紀錄（Schultz, Dayan & Montague 1997，本篇 ref 3），並配合強化學習的標準算法（Sutton & Barto 1998，ref 4）。果蠅這一側，獎賞與懲罰的 DAN 分工已經很清楚（Schwaerzel et al. 2003、Aso et al. 2010／2012、[[s-burke-2012-octopamine-dopamine-reward]]、Liu et al. 2012，refs 16、20–22、76），可塑性的位置與時序規則也已經量出來（[[s-hige-2015-heterosynaptic-plasticity]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-handler-2019-dopamine-receptor-timing]]，refs 26–28）。**但同一批年份裡也累積了一批「不是增強」的 DAN 訊號**：新奇度（Hattori et al. 2017，ref 29）、獎賞預測（Riemensperger et al. 2005、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]，refs 30–32）、移動（[[s-cohn-2015-coordinated-neuromodulation]]，ref 33）。同時，輸出迴路的突觸級連線圖也剛好開始可用（Eichler et al. 2017、[[s-takemura-2017-alpha-lobe-connectome]]、Zheng et al. 2018、Eschbach et al. 2020、[[s-li-2020-mb-connectome]]，refs 49–53）。**本篇沒有用這些連線圖**——引言只說它們「將使以本方法建的模型可被資料進一步約束」，討論節把「納入這些連線圖」列為後續工作；論文沒有一句明說「我們不用」（2026-12-02 更正：本頁原寫「明說它沒有用」，是過度轉述）。另外**本篇的 ref 53 把 [[s-li-2020-mb-connectome]] 寫成 *eLife* 10:e67510 (2021)，而本庫該頁的出處是 *eLife* 9:e62576 (2020)**；標題與作者一致，本庫不裁定哪一個是正式書目，但回查卷期時要知道有兩組號碼。

### 二、模型的假設與參數

```mermaid
flowchart TD
  A["感覺輸入<br/>200 顆 KC，每種氣味點亮 10%"] --> B["W_KC→MBON<br/>動態變數，初值＝上限 0.05"]
  B --> C["20 顆 MBON<br/>r0 = 0"]
  C --> D["W_readout<br/>線性讀出價值（必要時加第二維：新奇度）"]
  E["外在輸入 r_ext<br/>獎賞 (1,0)、懲罰 (0,1)、其餘 (0,0)"] --> F["W_ext"]
  F --> G["60 顆回饋神經元 FBN<br/>r0 = 0.1"]
  G --> H["20 顆 DAN<br/>r0 = 0.1，I_i(t) = 0"]
  C -.W_recur.-> G
  G -.W_recur.-> C
  H -.W_recur.-> G
  H ==>|"只閘控可塑性<br/>不改變 MBON 放電"| B
  I["損失函數<br/>式 3／6／7"] --> J["梯度下降<br/>PyTorch + RMSprop，學習率 0.001，批次 30"]
  J --> K["最佳化 θ = {W_recur, W_ext, W_readout, b}"]
```

**網路規模：** 20 顆 MBON ＋ 20 顆 DAN ＋ 60 顆回饋神經元 ＝ **100 顆**，全連接（本頁驗算與正文的「these 100 neurons」相符）。**唯一被歸零的是 DAN→MBON 的連線**，理由是假設這些連線調控可塑性而不直接驅動放電（作者自己在同一句標註「but see [50] and Discussion」——[50] 就是 [[s-takemura-2017-alpha-lobe-connectome]]，該篇在 α1 格量到 DAN→MBON 的慢速興奮）。KC 有 200 顆，每種氣味把其中 10% 設為 1、其餘為 0。**區室數 ＝ 20**，即每顆 MBON 配一顆 DAN。

**動力學（式 1）：** τ·dr~i~/dt = −r~i~ ＋ [Σ~j~ W^recur^~ij~r~j~ ＋ b~i~ ＋ I~i~(t)]~+~，正向整流。τ ＝ 1 s，模擬步長 Δt ＝ 0.5 s（作者說結果對這兩個值不敏感）。MBON 的 I~i~ 來自 KC；回饋神經元的 I~i~ 來自 **W**~ext~；**DAN 的 I~i~(t) ＝ 0**。論文對這一點的說法是「所有送進 DAN 的訊號都由回饋神經元轉送，反映我們把回饋神經元族群解讀成任何通往 DAN 的路徑」。**但那是作者的解讀，不是模型裡的限制**：**W**^recur^ 只有 DAN→MBON 被歸零，**MBON→DAN 的遞迴連線並沒有被禁止**，所以「所有輸入都經回饋神經元」嚴格說不成立——成立的只有「DAN 收不到來自 **W**~ext~ 的直接外在輸入」（※ 本頁推論，論文未討論）。

**可塑性規則（式 4）：** dw~ij~/dt ＝ r̄^DAN^~i~(t)·r^KC^~j~(t) − r̄^KC^~j~(t)·r^DAN^~i~(t)。兩項的差給出雙相的時序曲線（圖 1B、1C）：逆向配對（DAN 先）增強、順向配對（KC 先）削弱。**本頁驗算**：順向配對時 DAN 放電那一刻 r̄^KC^ 已經不為零而 r̄^DAN^ 還小，第二項占優 → dw < 0；逆向配對反之 → dw > 0，與圖 1C 相符。實際的連線強度另走一層低通：τ~W~·dW/dt ＝ −W ＋ w，τ~W~ ＝ 5 s。**每個權重的初值就是它的上限 0.05**（※ 推論：所以學習只能先往下走，除非有增強項；論文沒有這樣說）。

**損失函數有三種：**

- **式 3（制約）：** 價值誤差平方和 ＋ 正則項 λ·Σ[r^DAN^~i~ − 0.1]²~+~，λ ＝ 0.1，罰的是超過基線 0.1 的 DAN 活動。作者說已用模擬確認正則化不顯著影響效能（未出示）。
- **式 6（狀態）：** 價值誤差 ＋ 狀態解碼誤差（s ＝ Softmax(**W**^state^r^DAN^)，三維）。**這一版刻意不加 DAN 活動的正則項**，因為作者要的就是持續波動。
- **式 7（導航）：** 導航期結束時與獎賞氣源的歐氏距離平方。

**最佳化：** PyTorch ＋ RMSprop，學習率 0.001，每個 epoch 一批 B ＝ 30 個試驗。Epoch 數隨作業不同：**5000**（消退＋二階、持續學習）、**2000**（只做一階）、**500**（狀態、導航）。權重初始化為零均值高斯，**W**^recur^ 中來自型別 X 神經元的權重變異數 ＝ **1/√(2N~X~)**（**W**~readout~ 為 1/N~MBON~、**W**~ext~ 為 1），偏壓初值 0.1。（2026-12-02 更正：本頁原寫 2/√N~X~，那是把 pdftotext 打壞的 `pffi21N` 讀錯；以 400 dpi 重繪方法節原文確認。）

**制約作業的時間安排：** CS 與 US 各 2 s；作業切成 30 s 的區間，刺激在區間內的第 5–15 秒隨機出現；**每個區間開頭把放電率重設為 r~0~**，明文目的是不讓網路靠持續活動撐住聯結。最佳化時有 1/2 的機率隨機省略 CS 或 US（並相應更新目標價值），以免網路把價值過度類化到沒配增強的氣味。

**兩件只在補充圖裡的設定：** KC→DAN 直接連線的版本（S3 Fig）初始權重均勻取 0–0.05 並限定為正；區室數掃描（S5 Fig）把 DAN→MBON 矩陣設成 N~c~ 個區塊的塊對角矩陣、區塊內權重一律 1/N~c~。**另有一件寫在方法節、但容易漏掉的：** 導航的收斂判準是**平均位置誤差大於 0.4 m 就丟棄該網路**（丟了幾個未報告，見五、第 4 條）。

### 三、推導與模擬

#### 3.1 兩個階段，以及它們各自代表什麼（圖 1、圖 2）

本篇方法上的主張只有一句：**把「演化與發育決定的連線」和「經驗決定的連線」分開最佳化**。標準遞迴網路把全部參數一起用梯度下降調完就凍結，等於把兩者混在一起；本篇只用梯度下降調輸出迴路（**W**~recur~、**W**~ext~、**W**~readout~、**b**），而 KC→MBON 從頭到尾都只照式 4 變動。作者引 Zador 2019（ref 55）支持「先天結構由演化決定」這個對應。

**這一步的代價要先講清楚：梯度下降本身不是生物機制，而它決定了輸出迴路的全部連線。** 本篇沒有宣稱梯度下降對應到任何生理過程，只宣稱它產生的**結果**（一組固定的輸出迴路）可以對應到發育完成的腦。所以本篇的預測全部是關於「測驗階段」的，關於最佳化階段的一概不是預測。

#### 3.2 一階制約不需要回饋，消退與二階需要（圖 3、S2 Fig、S3 Fig）

一階制約只需要一條從 US 通往對應 DAN 的路徑，**不需要輸出迴路裡的任何回饋**（圖 3E 上格：對照與「無回饋」的誤差率都約 0.00，標示 n.s.）。消退與二階制約則不同——兩者都要用一份既有的聯結去指導另一份聯結的改變，而這需要 MBON 的狀態能回到 DAN。圖 3E 的下兩格給出數字（※ 從圖判讀，縱軸只標 0 與 1，誤差約 ±0.03；20 個網路、每個 50 次測驗）：

| 作業 | 對照 | 無回饋 | 未最佳化 |
|---|---|---|---|
| 一階制約 | 約 0.00 | 約 0.00（n.s.） | 約 1.00（p < 10⁻⁹） |
| 消退 | 約 0.05 | 約 0.54（p < 10⁻³） | 約 1.00（p < 10⁻⁹） |
| 二階制約 | 約 0.03 | 約 1.00（p < 10⁻⁹） | 約 1.00（p < 10⁻⁹） |

**這裡有一個容易讀錯的地方，而它的解釋只在方法節。** 正文另外報告「為多個作業最佳化的無回饋網路，連一階制約都會出錯（對照 0.0、無回饋 0.42，p < 10⁻⁸，Mann-Whitney U 檢定）」，這個 **0.42 與圖 3E 上格的 n.s. 不是同一組網路**：方法節寫明「只為一階制約最佳化的網路（圖 3E 上格、圖 4）只抽一階制約的試驗」。所以圖 3E 上格是**單作業**網路，正文那個 0.42 是**多作業**網路，而後者**沒有被畫在任何一張圖上**。兩個數字並列在同一頁而不交代差別，是本篇最容易誤讀的一處。

**泛化與補充對照：** 最佳化過的網路能做它沒被訓練過的逆轉學習（S2 Fig：CS2 − CS1 的價值在正價 US 為約 +0.39、負價 US 為約 −0.38，誤差棒為跨網路**標準差**而非 s.e.m.，網路數未報告）。加上 KC→DAN 的直接連線（S3 Fig）不改變有回饋那三組的結果，而且最佳化反而把這些權重壓小（0.025 → 0.021，p < 10⁻⁴）；無回饋條件下則沒變（0.025 → 0.026，n.s.）。

#### 3.3 沒有可塑性的網路：容量與過度類化（圖 4）

把式 4 整個拿掉、改用梯度下降把 KC→MBON 調死之後，聯結只能存在神經活動的吸引子裡。這種網路**仍然學得會一階制約**（圖 4A），而且 MBON 的持續活動比可塑網路更強。問題出在氣味變多的時候：它會把學到的價值**套到沒配過增強的氣味上**（圖 4B）。圖 4C 的十個點（※ 從圖判讀，以 300 dpi 重繪後定標；8 個網路、誤差棒為 s.e.m.）：

| 氣味數 | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
|---|---|---|---|---|---|---|---|---|---|---|
| CS+／中性 CS 反應差 | 0.93 | 0.67 | 0.32 | 0.32 | 0.23 | 0.23 | 0.27 | 0.13 | 0.12 | 0.11 |

可塑網路的對應值畫成一條約 0.88 的水平虛線。**作者的敘述是「降到零」，而圖上最後一點是約 0.11**（誤差棒下緣確實接近 0.01）；而且**下降幾乎全部發生在 2 → 6 之間**（0.93 → 0.32），6 到 14 之間基本持平。引用這組資料時應寫「隨氣味數下降到約 0.1」，不要寫「降到零」。

#### 3.4 DAN 的異質性，與 RPE 這個族群模式（圖 5、S4 Fig、S5 Fig）

圖 5B 把一個網路的 20 顆 DAN 依反應相似度做階層式分群（歐氏距離）。結果分成兩大群——一群對正價 US 反應、一群對負價 US 反應——群內還有更細的結構。**S4 Fig 給出這件事的定量版本**：每格一點，橫軸是該格 MBON 的讀出權重、縱軸是該格 DAN 對正價與負價 US 的反應差，20 點呈現清楚的負向關係，也就是「DAN 報正價增強的格，它的 MBON 推動迴避」——與「學習以削弱 KC→MBON 為主」的邏輯一致。**但 20 格裡有 5 格的反應差幾乎為 0（約 0.00–0.04），而這 5 格的讀出權重從 −0.22 到 +0.40 都有**；論文沒有給相關係數，也沒有任何統計。

主成分分析（50 次隨機抽取的消退與二階制約試驗）給出圖 5C 的五個成分。**第一主成分的行為符合誤差**：US 時依價性分開、增強被省略時迅速換號。第二主成分對兩種價性的 CS 與 US 都有反應，第四主成分只對單一刺激（正價 CS+）調諧。**論文沒有報告任何成分的變異解釋量**（本頁已 grep 全文，`varian`、`explain`、`fraction` 只在初始化權重的變異數那幾處命中），所以「主要模式」這個形容在本篇裡無法被檢驗。

**區室數的掃描（S5 Fig）是本篇兩個有劑量關係的結果之一**（另一個是圖 4C 的氣味數掃描）（10 個網路，p 值皆為對 N~c~ ＝ 20 的比較；※ 從圖判讀）：

| 區室數 N~c~ | 1 | 2 | 4 | 10 | 20 |
|---|---|---|---|---|---|
| 消退誤差率 | 0.80（p < 10⁻⁴） | 0.38（p < 0.01） | 0.37（未標 p） | 0.18（p < 0.02） | 0.00 |
| 二階制約誤差率 | 0.91（p < 10⁻⁴） | 0.39（p < 0.01） | 0.34（未標 p） | 0.14（p < 0.02） | 0.00 |

兩件事值得記：**N~c~ ＝ 4 沒有標 p 值，而它的誤差率與標了 p < 0.01 的 N~c~ ＝ 2 幾乎相同**；以及作者自己的保留——這個趨勢分不出「作業變難」與「最佳化變難」。

#### 3.5 加進新奇度之後，RPE 退到第二主成分（圖 6）

作者再加一個讀出維度：某個 CS 第一次出現時為 1、之後為 0（受 Hattori et al. 2017 的新奇度研究啟發）。網路照樣能同時做制約作業，但 DAN 的族群結構變了：**圖 6B 的第一主成分對新奇的 CS 有大幅反應，對熟悉的 CS 則小得多**（熟悉欄仍有一個先下後上的偏轉，幅度約新奇欄的四分之一；※ 從圖判讀），而在 US 與已制約 CS+ 兩欄只有小幅的價性分化；**那個會換號的誤差樣成分出現在第二主成分**（US 欄兩色分開，已制約 CS+ 欄兩色對調）。

**這一點論文沒有說，而它直接限制了本篇最核心的預測。** 圖 6 的圖說只寫「PC1 對 CS 新奇度有選擇性。與圖 5C 比較」，正文只寫「出現一個大的新奇度選擇性成分」；而討論節仍把「RPE 應該浮現為 DAN 族群活動的主要模式」列為第一項預測。**兩者併在一起讀，這項預測的正確說法是：RPE 是否為主要模式，取決於你假設蕈狀體同時在做哪些作業。**（需要一個提醒：主成分的正負號是任意的，所以圖 5C 與圖 6B 之間「藍色往上或往下」的差別沒有意義，有意義的只有「同一欄內兩色是否分開」與「跨欄是否換號」。）

#### 3.6 持續學習與非專一增強：把飽和從下界搬到上界（圖 7）

持續學習的設定是 200 秒一個試驗、兩個 CS+ 與兩個 CS− 隨機出現（每個 CS 的出現次數取自平均為 2 的卜瓦松分布），而且**下一個試驗的權重直接接續上一個試驗的結尾**（最佳化初期用式 11 的 x 從 0 線性增到 1 來過渡，2500 個 epoch 後完全接續）。

問題是權重會被壓到下界。作者的解法是式 (5) 多出來的 β·r̄^DAN^ 項，依據是 [[s-cohn-2015-coordinated-neuromodulation]]：KC 安靜時單獨活化 DAN 會使 KC→MBON 增強。效果見圖 7C 的權重直方圖（※ 從圖判讀，縱軸有斷軸；18 個網路，兩組平均數差異 p < 2×10⁻⁷）：

| | 權重約 0 處 | 中段 | 權重約 1 處 |
|---|---|---|---|
| 有非專一增強（黑） | 約 0.23×10⁵ | 約 0.10×10⁵ | **約 1.47×10⁵** |
| 無非專一增強（紅） | **約 1.55×10⁵** | 約 0.05–0.4×10⁵ 遞減 | 約 0.31×10⁵ |

**本頁要指出兩件論文沒有說的事。** 第一，論文開場把問題定義為「權重傾向飽和在**最小或最大**值」（引 Fusi & Abbott 2007），而加了非專一增強之後，**分布的尖峰只是從下界搬到了上界**，兩個尖峰的高度還相當（1.47 對 1.55，差約 5%）。論文的敘述是「許多權重即使在數千次呈現後仍維持增強」，沒有把它稱為飽和。第二，**直方圖的 N 沒有交代**：單一網路的 KC→MBON 只有 20 × 200 ＝ 4,000 個權重，18 個網路也只有 72,000 個，而圖上單一長條就到 1.55×10⁵——所以計數必然還包含時間點或試驗的重複，論文沒有說明。

效能方面（圖 7E，18 個網路、每個 20 次測驗）：對照約 **0.30**、無增強約 **0.49**，p < 10⁻⁸。**要注意門檻**：圖 7 的誤差門檻是 0.5，比圖 3 的 0.2 寬，而即使如此對照組仍有約三成的 CS 呈現被判為錯誤。**所以這個機制移除的誤差不到一半（0.49 → 0.30），而不是把持續學習解決掉。** 作者自己補了一個相反方向的代價：非專一增強也可能縮短記憶壽命（例如配對之後接一串未配對的 US）。

#### 3.7 把氣味接到內在狀態（圖 8）

網路在三個離散狀態之間切換，切換由 2 秒的脈衝輸入觸發，間隔 ΔT~state~ ~ 10 s × (1 + Exp(1))；損失（式 6）同時要求價值正確與「能從 DAN 的活動線性解碼出當下狀態」。最佳化之後 DAN 出現與 CS／US 反應並存的狀態相依波動（圖 8B）。

接著的檢驗是：如果某個狀態的切換總是伴隨同一組 DAN 活動樣式，那麼任何出現在該切換之前的氣味，它的 KC→MBON 都會受到類似的修改。作者在 50 個 CS 上算 MBON 族群反應的皮爾森相關（每個 CS 在第二次狀態切換前 8 秒呈現 2 秒，之後再呈現 5 秒時取反應），得到圖 8C 的熱圖：**預告同一個狀態的氣味彼此相關較高（對角三個方塊偏藍）**。

**圖 8C 沒有任何數值或統計，而且三個狀態的區辨程度並不對等**（※ 從圖判讀，以各區塊的平均色度量過）：**最弱的一對是狀態 2 與狀態 3，那個區塊明顯最淡、接近 0**；狀態 1 對另外兩者都是清楚的負相關；三個對角區塊裡**狀態 3 自己的也最淡**。論文只寫「藍色方塊表示…」，沒有提這個不對稱。（2026-12-02 更正：本頁原寫「狀態 1 與狀態 2 之間最深、狀態 3 與另外兩者接近 0」，方向讀錯了。）

圖 8D 顯示這些網路仍能做原本的制約作業（40 個網路、每個 50 次測驗；※ 從圖判讀，縱軸只標 0 與 1）：一階約 0.00、消退約 0.10、二階約 0.14。**與圖 3E 的對照組（約 0.00／0.05／0.03）相比，二階制約的誤差率上升了約 0.1，而論文沒有做這個比較、圖 8D 也沒有重述誤差的門檻。** 作者的結論「這些網路在先前的作業上仍有高效能」在一階上成立，在二階上是本篇最弱的一處支持。

#### 3.8 導航，以及一個被自己的補充圖收回的宣稱（圖 9、S6 Fig、S7 Fig）

導航作業：先給一次 CS+／US 配對（US 強度 0.1，在 20 秒訓練區間的第 2 秒），接著 200 秒在二維環境中移動。環境裡兩個氣源（一個 CS+、一個中性），位置在 x~1~ ＝ ±1 m、x~2~ 於 0–2 m 間均勻取樣、最小間距 0.5 m；羽流高 0.5 m，濃度 c ＝ exp(−Δx~2~²/(0.1Δx~1~))/(1 ＋ 0.5Δx~1~)（式 12）。網路另收四維的相對風向輸入。**前進速度與角速度不是從 MBON 讀出，而是從回饋神經元讀出**（代表移動相關的下游），這一點與全篇其他部分不同。

**主結果：** 網路走得到獎賞氣源（圖 9B）；在最佳化完成後才把導航期的可塑性關掉，表現變差（圖 9C：對照約 0.150 m、關掉約 0.213 m，p < 5×10⁻⁵，Wilcoxon 符號等級檢定，30 個網路、每個 50 次測驗；※ 從圖判讀，以 300 dpi 重繪後定標）。作者據此提出預測：遇到獎賞氣味羽流時 DAN 活動與多巴胺閘控的可塑性會上升。

**但 S6 Fig 把這個宣稱限縮得很緊，而那組數字只在補充圖裡。** 如果從最佳化一開始就讓導航期沒有可塑性，表現與對照**分不出來**（約 0.146 對約 0.158，n.s.）；只有完全沒有可塑性（含制約期）才真的壞掉（約 0.911，p < 10⁻⁵）。**也就是說，導航期的可塑性不是這個作業的必要條件，圖 9C 的落差只出現在「用它最佳化、再把它拿掉」這個特定操作下。** 作者在正文誠實寫出了這個保留（「我們的結果不能用來斷定這種可塑性總是解決本作業所必需的」），但圖 9C 單獨被引用時極易被讀成前者。

**移動相關的活動（圖 9E、S7 Fig）：** 導航期間多顆 DAN 的活動與前進速度、角速度相關，而且其中不少同時有獎賞相關的反應——與 [[s-cohn-2015-coordinated-neuromodulation]] 的觀察一致。**S7 Fig 有一個標籤陷阱**：縱軸寫「Cross-correlation」，但圖說定義的是 E[d(t)·u(t＋τ)]，是未置中的乘積期望值，不是相關係數——這就是為什麼左圖整片為正、峰值還超過 1（最高約 2.27）。右圖（角速度）則多數為負，全域最低點約 −0.94、落在 τ 約 +2；**各條曲線的谷底位置其實散得很開**（量到的範圍約 τ ＝ −30 到 +140），只有兩條為正。**當成相關係數讀，會得出「每顆 DAN 都與前進速度強烈正相關」這個錯誤印象。**

圖 9D 的單一試驗例子：前進速度基線約 0.013，遇到中性氣味時峰值約 0.035，遇到獎賞氣味時約 0.068（※ 從圖判讀）。**縱軸沒有單位。**

### 四、討論

**主張一：DAN 的異質性是作業要求的後果，不是雜訊。** 證據強度中等偏強，但只在模型內部成立。支持它的是兩組對照：只要求價值時 DAN 的族群結構是圖 5B，加上新奇度之後就變成圖 6A；以及區室數掃描（S5 Fig）顯示把多樣性壓縮會讓誤差上升。**弱點是沒有任何一顆模型神經元對應到具名的果蠅細胞**，所以這個主張無法被任何單一實驗直接檢驗。作者自己承認這一點，並說「在模型神經元與其生物對應物之間沒有明確對應的情況下，直接分析最佳化後網路的連線不太可能足以辨識那些路徑」。

**主張二：RPE 浮現為族群活動的主要模式。** 這是本篇摘要與討論都放在顯著位置的一句，也是本頁認為最站不住的一句。**三個理由：** (1) 沒有變異解釋量，「主要」無從檢驗；(2) 圖 6B 顯示它在另一種作業組合下退到第二主成分，而論文沒有處理；(3) 圖 5C 右欄（已制約的 CS+）中，與 US 同號的那段只是一個很短的起始偏轉，占優勢的是反號的長時程偏轉——所以「反映預期的 CS+ 價值」這半句在圖上比「US 省略時換號」那半句弱得多。**要公允地說：本篇確實顯示了「不預設 RPE 也會得到一個像 RPE 的族群模式」，這是一個有意義的存在性結果；但它沒有顯示這個模式在族群活動中占主導地位。**

**主張三：可塑性比持續活動更適合儲存聯結。** 證據清楚（圖 4C），而且論證的形式很好——它不是說非可塑網路「不能學」，而是指出它會在氣味多的時候無法辨識身分。**但這個對照有一個不對等之處論文沒有討論：非可塑網路的 KC→MBON 權重是由梯度下降調的，沒有正負號限制（正文明寫 no constraints on excitatory or inhibitory sign），而可塑網路的權重被限制在 0 到 0.05 之間。** 兩邊的權重空間不同，所以嚴格說這個比較裡同時變了兩件事。

**主張四：非專一增強是持續學習所需的恆定機制。** 效果方向明確（圖 7C、7E），但如 3.6 所述，它把飽和搬到上界而非消除飽和，而且在放寬的門檻下仍留下約三成誤差。**另外，這個機制讓本篇的規則在 KC 安靜時也會改變權重**——這一點對本庫特別重要，見下一段。

**與本庫另外兩篇模型的關係：這是本篇最值得記的一條對照。** [[s-gkanias-2022-incentive-circuit]] 用來排除 RPE 的那條判準是：「RPE 的更新量要乘上 KC 當下的活動，所以 KC 安靜時突觸一定不動」，而果蠅的突觸在 KC 安靜時會動（見 [[syn-contradictions]] 3.37）。**本篇的式 (4) 完全符合那個判準**（兩項都帶 r^KC^ 或 r̄^KC^，KC 全程安靜時 dw ＝ 0），**但式 (5) 的 β·r̄^DAN^ 項不符合**——它就是「KC 安靜、DAN 放電 → 權重上升」，而且引的正是 Gkanias 2022 那一側會用到的同一筆實驗（[[s-cohn-2015-coordinated-neuromodulation]]）。**所以本篇是庫內第一個同時具備「RPE 樣的族群訊號」與「KC 無關的增強」的模型**，這使得 [[c-prediction-error]] 陷阱 6、7 的那條分界線在本篇身上切不開。本篇與 [[s-bennett-2021-rpe-model]] 相差約三個月（Bennett 2021-04-30、本篇 2021-08-10），兩篇互不引用。

### 五、問題與限制

前七條與第 13、14 條是本頁從原文與補充圖稽核出來的，第 8 至 12 條是論文自陳的。

1. **可塑性規則最關鍵的參數從未給值。** 正文明寫「用來產生適任痕跡的低通濾波器時間常數決定了配對能造成可觀權重改變的時間窗」，但**全篇沒有這兩個時間常數的數值**（本頁 grep 過 `eligib`、`filter`、`time constant`、`tau`、`τ`，只找到 τ~W~ ＝ 5 s 與式 1 的 τ ＝ 1 s）。圖 1B 的 ±10 秒時間窗完全由它們決定，而讀者只能到 GitHub 讀程式碼才拿得到。
2. **「主要模式」沒有任何數字。** 見四、主張二。這是摘要的招牌句（原文 `reward prediction error emerges as a mode of population activity`、正文 `emerges as the dominant mode`），卻是支持最薄的一句。
3. **討論節的預測沒有把它自己的適用範圍寫進去。** 那句預測後面標著「(Fig 5)」，也就是只對「只讀價值」的網路成立；而圖 6B 顯示換一組作業之後它就不成立，論文沒有把這個限定寫進預測句本身，也沒有在任何地方討論。見 3.5。
4. **導航作業丟棄了收斂失敗的網路，丟了幾個未報告。** 方法節寫「平均位置誤差大於 0.4 m 即判定未收斂、予以丟棄」。對照組的位置誤差約 0.145 m，門檻是它的近三倍，所以被丟掉的是明顯失敗的網路；但不報告比例，讀者無從判斷這個作業有多難最佳化。**本篇其他作業沒有類似的丟棄規則**（至少沒有寫出來）。
5. **五處只畫 10 條，而模型有 20 顆。** 圖 3A–D（MBON）、圖 4A–B（MBON）、圖 7D（DAN）、圖 8B 下半（DAN）、圖 9E（DAN）。**其中只有圖 9E 的圖說沒有任何「範例」字樣**（圖 3 寫 Example responses、S2 Fig 寫 Example MBON and DAN activity、圖 4 承接圖 3 的寫法、圖 9D 寫 one example navigation trial 而 9E 寫 same trial as in D）。圖 5B 與圖 6A 則確實畫滿 20 條。（2026-12-02 更正：本頁原寫「三張圖」且誤稱 S2 Fig 沒寫 Example。）
6. **兩張誤差率圖的縱軸只標 0 與 1。** 圖 3E 與圖 8D 如此；**圖 7E 不是**，它有 0.0/0.2/0.4/0.6 的刻度（2026-12-02 更正：本頁原寫「全都如此」）。本頁從圖 3E 與圖 8D 判讀的誤差率誤差約 ±0.03；而圖 8D 與圖 3E 之間那個約 0.1 的差距（二階制約）正好落在這個精度的三倍處——可以讀出，但無法精確。
7. **五處自身不一致（⚠️，不需裁決）：**
   - **圖 5C 的圖說寫「positive (green) or negative (red) valence US」，但面板上畫的是藍色與紅色**；綠色出現在圖 5A 的正價 US 色帶上。
   - **圖 9C 的縱軸寫「Position error (m)」，圖說卻寫 mean-squared distance**；平方距離的單位應為 m²。式 7 確實是平方（‖x(T) − x\*‖²），所以對不上的是縱軸的單位或圖說的措辭，二者必居其一。
   - **正文寫兩類刺激的反應差「降到零」，而圖 4C 最後一點是約 0.11。**
   - **S3 Fig 的圖說以「不會*定性*地改變結果」（does not qualitatively change the results）帶過一個量上不小的差異**：無回饋條件的消退誤差從 0.572（無 KC→DAN）降到 0.453（固定）再降到 0.344（可塑），誤差棒 0.50–0.64 對 0.25–0.43、**完全不重疊**，而論文沒有為這三組之間的比較報告任何 p 值。嚴格說圖說沒有被推翻（三組仍都遠高於對照、顯著性結論不變），所以這一項是「hedge 掩蓋了一個未經檢定的差異」，而不是硬性的前後矛盾。二階制約那一格則確實三組都是 1.00。
   - **方法節寫「To order dopamine neurons based on their response similarity (Fig 5A)」，而依反應相似度排序的 DAN 反應畫在 Fig 5B**（圖 5A 畫的是制約試驗的示意）；正文第 499 行與圖說都寫 5B。
8. **（論文自陳）回饋路徑沒有解剖依據。** 60 顆回饋神經元代表「任何參與蕈狀體迴圈的神經元，可能繞經其他腦區」，作者明說 MBON 與 DAN 已被解剖學定位、回饋路徑則未被定位。
9. **（論文自陳）四項刻意的簡化。** 忽略 DAN 對 MBON 的直接去極化／過極化（引 [[s-takemura-2017-alpha-lobe-connectome]]）；多數分析忽略 KC→DAN 直接連線（只在 S3 Fig 檢查）；不含 KC 之間的遞迴（引 Eichler et al. 2017）；不明確建模投射神經元到 KC 的整合（引 Kennedy 2019 的預印本），作者說那樣會給出更真實的感覺表徵。
10. **（論文自陳）可塑性規則在各區室之間其實不同。** 本篇全部區室共用同一條規則，而 [[s-hige-2015-heterosynaptic-plasticity]] 與 [[s-aso-2016-dan-cell-type-rules]] 顯示規則隨區室而異；作者說之所以沒做，是因為各區室專屬規則的細部參數尚未被描述，並預期這種異質性在長期記憶的模型裡會特別重要。
11. **（論文自陳）導航期的可塑性不是必要條件。** 見 3.8。
12. **（論文自陳）光靠解剖資訊不足以推斷功能。** 作者引 Bargmann & Marder 2013（ref 86）支持，並主張「能挑戰模型的複雜作業」與連線圖測繪同等重要。
13. **「沒有遞迴」這個對照組沒有操作型定義，而且不可能是字面上的那個意思。** 論文只寫 networks without recurrence／non-recurrent，從未說明哪些權重被歸零；討論節另有一句「a minimal model … requires only two compartments of opposing valence and **no recurrence among output neurons or dopamine neurons**」。**本頁可以推出它不可能是「把 **W**^recur^ 整個歸零」**：DAN 的 I~i~(t) ＝ 0，放電率只能由 Σ~j~ W^recur^~ij~r~j~ ＋ b~i~ 決定；若 **W**^recur^ 全為零，DAN 的放電就是一個常數 [b~i~]~+~，教學訊號失去所有時間結構，連一階制約都不可能成立——而圖 3E 上格顯示無回饋網路的一階制約誤差率約 0.01。**所以「無回饋」必定只拿掉了某些回路，而是哪些，論文沒有說。** 這直接影響本頁 3.2 那張表能被引用到多嚴格的程度（※ 本頁推論）。
14. **論文自己有一個唯一性宣稱，本頁無法檢驗。** 討論節開頭寫「They also provide **the first** unified modeling framework that can account for valence and reward prediction (Fig 5), novelty (Fig 6), and movement-related (Fig 9) dopamine neuron responses」。本庫沒有收錄足以檢驗「first」的模型文獻（庫內四篇模型中，三篇都晚於或與本篇同期），所以本頁只記錄這個宣稱、不背書。

### 六、未來

**論文自陳的方向：** 四項可檢驗的預測——(a) RPE 應浮現為 DAN 族群活動的主要模式，即使單顆 DAN 調諧各異；(b) 非專一增強程度高的區室，在背景氣味多的複雜環境裡對形成短期聯結特別重要；(c) 可以把氣味與內在狀態的改變配對起來，並在之後呈現該氣味時從 MBON 的活動樣式讀出這個配對；(d) 導航期間的可塑性可能促進尋找氣味。作者強調四項預測都要求 DAN 收到「純粹的外在增強」以外的輸入，並把「辨識傳遞這些訊號的路徑」列為重點方向；同時指出下一步應該把成蟲與幼蟲的連線圖納入模型。

**本庫關注的後續：** 本篇留下三個開口，庫內各有不同程度的接手。(a) **族群層次的 DAN 量測**——庫內最接近的是 [[s-cohn-2015-coordinated-neuromodulation]]（同時量四到五格 DAN、並報告走路與給氣味會改變 DAN 之間的相關），但它報告的是兩兩相關而不是族群模式，也沒有變異解釋量；新空缺 [[syn-contradictions]] 3.40。(b) **導航中的可塑性**——庫內最接近的是 [[s-handler-2019-dopamine-receptor-timing]] 的閉迴路實驗（同一隻果蠅身上同時量逆風位移與 γ4 MBON），但它量的是制約回合而不是自由導航；新空缺 3.41。(c) **內在狀態與氣味的配對**——[[s-jovanoski-2023-reward-seeking-despite-punishment]] 顯示飢餓與脫水各自調高特定 PAM 次群對糖或水的反應，方向與本篇的設定相容，但沒有測「狀態切換會不會把印記留在氣味的 MBON 表徵上」。

**尚未被回答的：** 本篇把「演化與發育決定的連線」與「經驗決定的連線」切開，是一個乾淨的方法主張；但切開之後，**前者在果蠅身上該用什麼約束，本篇與庫內都還是空白**——本篇用梯度下降，而梯度下降不是生物過程；連結體給的是一隻特定果蠅的連線，不是「演化調出來的參數」。[[c-connectome-model]] 底下的幾篇各自選了不同的折衷，本庫還沒有把這些選擇並排比較過。

---

## 圖

> 本節九張主圖與兩張補充圖皆為 CC BY 授權，可自由重製；每張仍標明出處。補充圖由出版社的 EPS 原檔以 400 dpi 重繪。

![Figure 1：蕈狀體模型的架構與可塑性規則](../../assets/jiang2021-fig1.jpg)

<small>圖片出處：Jiang L & Litwin-Kumar A. *PLoS Computational Biology* 17(8):e1009205 (2021)，Figure 1。© 2021 Jiang, Litwin-Kumar，CC BY 4.0，可自由使用與散布；全文見 [PMC8354444](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/)。</small>

> **原圖說（Fig 1）：** Diagram of the mushroom body model. (A) Kenyon cells (KCs) respond to stimuli and project to mushroom body output neurons (MBONs) via weights W^KC→MBON^. These connections are dynamic variables that are modified according to a synaptic plasticity rule gated by dopamine neurons (DANs). Output neurons and dopamine neurons are organized into compartments (dotted rectangles). External signals convey, e.g., reward, punishment, or context to the mushroom body output circuitry according to weights W^ext^. A linear readout with weights W^readout^ determines the behavioral output of the system. Connections among output neurons, dopamine neurons, and feedback neurons (gray) are determined by weights W^recur^. Inset: expanded diagram of connections in a single compartment. (B) The form of the dopamine neuron-gated synaptic plasticity rule operative at KC-to-MBON synapses. ΔT is the time difference between Kenyon cell activation and dopamine neuron activation. (C) Illustration of the change in KC-to-MBON synaptic weight ΔW following forward and backward pairings of Kenyon cell and dopamine neuron activity.

**圖說中譯：** 蕈狀體模型示意圖。(A) Kenyon 細胞（KC）對刺激反應，經權重 W^KC→MBON^ 投射到蕈狀體輸出神經元（MBON）。這些連線是動態變數，依一條由多巴胺神經元（DAN）閘控的突觸可塑性規則被修改。輸出神經元與多巴胺神經元被組織成區室（虛線方框）。外在訊號（例如獎賞、懲罰或情境）依權重 W^ext^ 傳入蕈狀體輸出迴路。以權重 W^readout^ 做的線性讀出決定本系統的行為輸出。輸出神經元、多巴胺神經元與回饋神經元（灰色）之間的連線由權重 W^recur^ 決定。插圖：單一區室內連線的放大示意。(B) 作用於 KC→MBON 突觸、由多巴胺神經元閘控的突觸可塑性規則的形式。ΔT 是 Kenyon 細胞活化與多巴胺神經元活化之間的時間差。(C) Kenyon 細胞與多巴胺神經元活動順向與逆向配對後，KC→MBON 突觸權重變化 ΔW 的示意。

**解讀：**

- **A 格畫的是 4 個區室與 5 顆回饋神經元，模型實際上是 20／20／60。** 示意圖與規模的落差本身無妨，但它會讓讀者低估一件事：本篇的回饋迴路有 60 顆自由連接的神經元，是全模型中最不受約束、也最無法對應到果蠅細胞的部分（見五、第 8 條）。
- **B 格的圖說沒有寫 ΔT 是誰減誰。** 「the time difference between Kenyon cell activation and dopamine neuron activation」照字面可以讀成 t~KC~ − t~DAN~ 或 t~DAN~ − t~KC~，而兩者在 B 格上對應相反的方向。**要靠 C 格才能定向**：C 格的順向配對（KC 先）明確給削弱，而 B 格在 ΔT > 0 那側是負值，所以 ΔT 必須是 t~DAN~ − t~KC~。**這與 [[s-handler-2019-dopamine-receptor-timing]] 的慣例一致**（該篇：正值＝氣味／KC 先到），所以本篇的圖沒有錯，只是圖說單獨看定不了向。
- **B 格在 ΔT ＝ 0 處是不連續的**，兩個方向的最大幅度都緊貼著 0。**這一點與它所依據的實測曲線不同**：[[s-handler-2019-dopamine-receptor-timing]] 量到的削弱峰值在 0 秒、增強峰值在 −1.2 秒，而 −0.6 秒只有約 +0.25 且不顯著。**所以本篇的曲線是那條實測曲線的理想化版本，不是它的重繪**，而理想化的方向恰好讓「同時」這個條件變得比實測更嚴格。
- **B 格橫軸的繪圖範圍是 ±10 秒**（曲線在整個範圍內都不為零，所以這是繪圖範圍，不是論文宣告的時間窗），而決定窗寬的兩個適任痕跡時間常數論文從未給值（五、第 1 條）。也就是說，**這張圖上唯一帶數字的刻度，在正文與方法節都找不到對應的參數。**

![Figure 2：後設學習流程的兩個階段](../../assets/jiang2021-fig2.jpg)

<small>圖片出處：Jiang L & Litwin-Kumar A. *PLoS Computational Biology* 17(8):e1009205 (2021)，Figure 2。© 2021 Jiang, Litwin-Kumar，CC BY 4.0，可自由使用與散布；全文見 [PMC8354444](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/)。</small>

> **原圖說（Fig 2）：** Schematic of meta-learning procedure. (A) Two phases of meta-learning and testing. Left: During the optimization phase, connections that form the mushroom body output circuitry are updated with gradient descent (orange). Kenyon cell to output neuron weights evolve "online" (within each trial) according to dopamine-dependent synaptic plasticity. Right: After optimization is complete, the network is tested on a new set of trials. In this phase, connections that form the output circuitry are fixed. (B) Illustration of trials involving CS/US associations presented during training (left) and testing (right). Each trial involves new CS/US identities and timing.

**圖說中譯：** 後設學習流程示意圖。(A) 後設學習與測驗的兩個階段。左：最佳化階段期間，構成蕈狀體輸出迴路的連線以梯度下降更新（橙色）。Kenyon 細胞到輸出神經元的權重則在每個試驗之內「線上」依多巴胺依賴的突觸可塑性演變。右：最佳化完成後，網路在一組新的試驗上被測驗。在這個階段，構成輸出迴路的連線是固定的。(B) 訓練期間（左）與測驗期間（右）呈現的 CS／US 聯結試驗示意。每個試驗使用新的 CS／US 身分與時序。

**解讀：**

- **這張圖是全篇的方法主張，而它的重點在「兩個階段裡哪些箭頭是橙色的」。** 左右兩張腦圖唯一的差別就是 W~ext~、W~readout~、W~recur~ 的顏色：左邊三者都是橙色（梯度下降在動），右邊 W~ext~ 與 W~readout~ 轉為黑色、**W~recur~ 轉為灰色**（圖例也照這個配色寫），三者都已凍結。KC→MBON 在兩邊都是綠色（都在依式 4 變動）。**讀這張圖最該問的是「橙色對應到生物界的什麼」，而論文的答案是演化與發育——不是任何可以被實驗操作的東西。**
- **B 格透露了一件正文沒有強調的事：測驗試驗與訓練試驗的結構相同，只換身分與時序。** 也就是說，本篇所謂「泛化到新作業」指的是「新的氣味與新的時間點」，而不是「新的作業類型」。唯一真正的新作業類型測試是 S2 Fig 的逆轉學習。
- **B 格的四個訓練試驗示意裡沒有畫出「隨機省略 CS 或 US」這個設定**，而方法節說最佳化時有 1/2 的機率會省略其中之一。試驗 2（只有 CS−）其實就是省略 US 的情形，但圖上沒有標示，讀者看不出這是一個刻意加入的反類化措施。

![Figure 3：四種制約流程中網路的行為](../../assets/jiang2021-fig3.jpg)

<small>圖片出處：Jiang L & Litwin-Kumar A. *PLoS Computational Biology* 17(8):e1009205 (2021)，Figure 3。© 2021 Jiang, Litwin-Kumar，CC BY 4.0，可自由使用與散布；全文見 [PMC8354444](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/)。</small>

> **原圖說（Fig 3）：** Behavior of network during reward conditioning paradigms. (A) Behavior of output neurons (MBONs) during first-order conditioning. During training, a CS+ (blue) is presented, followed by a US (green). Top: The network is optimized so that a readout of the output neuron activity during the second CS+ presentation encodes valence (gray curve). Black curve represents the target valence and overlaps with the readout. Bottom: Example responses of output neurons. (B) Same as A, but for CS- presentation without US. (C) Same as A, but for extinction, in which a second presentation of the CS+ without the US partially extinguishes the association. (D) Same as A, but for second-order conditioning, in which a second stimulus (CS2) is paired with a conditioned stimulus (CS1). (E) Error rate averaged across networks in different paradigms. An error is defined as a difference between reported and target valence with magnitude greater than 0.2 during the test period. Networks optimized with recurrent output circuitry (control, black) are compared to networks without recurrence (no recur., red), and networks prior to optimization (initialization, gray). Error rates for each network realization are evaluated over 50 test trials and used to generate p-values with a Mann-Whitney U-test over 20 network realizations.

**圖說中譯：** 獎賞制約流程中網路的行為。(A) 一階制約期間輸出神經元（MBON）的行為。訓練時先呈現 CS+（藍），接著呈現 US（綠）。上：網路經最佳化，使第二次 CS+ 呈現期間輸出神經元活動的讀出編碼價值（灰線）。黑線代表目標價值，與讀出重疊。下：輸出神經元反應的範例。(B) 同 A，但為不給 US 的 CS− 呈現。(C) 同 A，但為消退——第二次呈現不帶 US 的 CS+ 會部分消除該聯結。(D) 同 A，但為二階制約——第二個刺激（CS2）與一個已制約刺激（CS1）配對。(E) 不同流程中跨網路平均的誤差率。誤差定義為測驗期間報告價值與目標價值的差的絕對值大於 0.2。以帶遞迴輸出迴路最佳化的網路（對照，黑）對照無遞迴的網路（no recur.，紅）與最佳化之前的網路（initialization，灰）。每個網路實現的誤差率以 50 次測驗試驗評估，並用 Mann-Whitney U 檢定在 20 個網路實現上產生 p 值。

**解讀：**

- **E 格上格的 n.s. 與正文的 p < 10⁻⁸ 不是同一個比較，而這張圖沒有說。** 見 3.2。這是本頁認為全篇最容易誤讀的一處：同一頁上出現「無回饋網路做一階制約與對照沒有差別」（圖）與「無回饋網路連一階制約都會出錯，0.42」（正文），兩者都對，差別在網路是為一個作業還是多個作業最佳化的，而這個差別只寫在方法節。**正文那個 0.42 沒有被畫在任何一張圖上。**
- **標題寫「reward conditioning paradigms」，而本圖畫的 US 色帶確實全部是綠色（正價）**——同時畫出兩種價性的是圖 5A。但**全篇不是只做趨向學習**：外在輸入 r^ext^ 明確定義了兩種價性（正價 (1,0)^T^、負價 (0,1)^T^），圖 5、圖 7 都同時跑。**這個措辭後來造成了一個實際的後果**：本庫收錄的 [[s-huang-2024-dopamine-memory-dynamics]] 把本篇歸類為「只處理趨向（appetitive）學習」且不列入「計算預測誤差」的那一組（見 [[syn-contradictions]] 1.22）。（2026-12-02 更正：本頁原寫「本圖與全篇都同時用兩種價性」，對本圖不成立。）
- **A 格下方十條 MBON 曲線裡，測驗欄有約三條完全沒有反應，其餘的峰值與制約欄相當**（※ 從圖判讀）。正文寫「部分模型輸出神經元的活動在制約後被壓抑」，圖上就是這幾條；**它同時說明本篇的學習是稀疏的——二十顆 MBON 裡只有少數幾顆承載某一次聯結**，而這正是圖 4C 那個「認得出是哪一個氣味」的能力的來源。
- **C 格與 D 格的灰線（讀出）與黑線（目標）在圖上幾乎完全重合，這會掩蓋一件事：對照組的誤差率不是零。** 消退約 0.05、二階約 0.03，表示每 20 到 30 次測驗就有一次失敗。單看 A–D 的範例曲線會以為網路永遠正確。
- **縱軸只標 0 與 1（E 格），所以本頁所有誤差率都是判讀值。** 圖 7E 有中間刻度，圖 3E 與圖 8D 沒有——同一篇裡三張誤差率圖的刻度密度不一致。

![Figure 4：與沒有多巴胺閘控可塑性的網路比較](../../assets/jiang2021-fig4.jpg)

<small>圖片出處：Jiang L & Litwin-Kumar A. *PLoS Computational Biology* 17(8):e1009205 (2021)，Figure 4。© 2021 Jiang, Litwin-Kumar，CC BY 4.0，可自由使用與散布；全文見 [PMC8354444](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/)。</small>

> **原圖說（Fig 4）：** Comparison to networks without dopamine-gated plasticity. (A) Behavior during first-order conditioning, similar to Fig 3A, but for a non-plastic network. Because of the need for non-plastic networks to maintain information using persistent activity, performance degrades with longer delays between training and test phases. We therefore chose this delay to be shorter than in Fig 3A. Results are shown for a network optimized with 10 odors. (B) Same as A, but for a trial in which a CS-US pairing is followed by the presentation of a neutral CS. (C) Difference in response (reported valence) for CS+ and neutral CS as a function of the number of odors. Each CS+ is associated with either a positive or negative US. For comparison, the corresponding response difference for networks with dopamine-gated plasticity is shown in blue. Error bars represent s.e.m. over 8 network realizations.

**圖說中譯：** 與沒有多巴胺閘控可塑性的網路比較。(A) 一階制約期間的行為，類似圖 3A，但為非可塑網路。由於非可塑網路必須以持續活動維持資訊，訓練與測驗階段之間的延遲越長效能越差，因此我們把這個延遲選得比圖 3A 短。結果取自以 10 種氣味最佳化的網路。(B) 同 A，但為「CS−US 配對之後接著呈現一個中性 CS」的試驗。(C) CS+ 與中性 CS 的反應（報告價值）差，隨氣味數的變化。每個 CS+ 各自配一個正價或負價的 US。為便於比較，帶多巴胺閘控可塑性的網路的對應反應差以藍色顯示。誤差棒為 8 個網路實現的 s.e.m.。

**解讀：**

- **這是全篇論證最乾淨的一張圖，因為它比的不是「能不能學」而是「學完之後認不認得」。** 非可塑網路在 A 格確實學會了，而且 MBON 的持續活動比可塑網路更強；它垮掉的地方是 B 格——沒受訓的氣味也被報成有價值。**這個區分值得被單獨記住：可塑性在本篇裡買到的是辨識力，不是學習力。**
- **「降到零」與圖上的 0.11 不符，而且下降的形狀不是作者描述的那樣。** 十個點裡 2 → 6 就掉掉了三分之二（0.93 → 0.32），6 到 14 之間幾乎持平（0.32、0.32、0.23、0.23、0.27），16 之後再降一階到約 0.11–0.13。**比較準確的說法是「兩段式下降，第一段極陡」**，而這個形狀本身是有訊息的：它暗示非可塑網路大約只能撐住四到六個可區辨的吸引子。※ 推論（論文沒有這樣說，也沒有報告容量的估計）。
- **藍色虛線是一條沒有誤差棒、也沒有逐點標記的水平線。** 圖說只寫「對應的反應差以藍色顯示」。※ 推論：可塑網路沒有「環境裡有幾種氣味」這個參數（氣味是每次隨機抽的），所以只能畫一個值；但圖上看起來像是「在每個氣味數下都量過」，讀者會高估這條線的證據強度。
- **這個比較裡同時變了兩件事（見四、主張三）：非可塑網路的 KC→MBON 由梯度下降自由調整、正負不拘，可塑網路的權重被限制在 0 到 0.05。** 所以嚴格說，圖 4C 比的是「可塑 ＋ 受限正權重」對「不可塑 ＋ 自由正負權重」。論文沒有做只換一個變項的對照。

![Figure 5：多巴胺神經元活動的族群分析](../../assets/jiang2021-fig5.jpg)

<small>圖片出處：Jiang L & Litwin-Kumar A. *PLoS Computational Biology* 17(8):e1009205 (2021)，Figure 5。© 2021 Jiang, Litwin-Kumar，CC BY 4.0，可自由使用與散布；全文見 [PMC8354444](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/)。</small>

> **原圖說（Fig 5）：** Population analysis of dopamine neuron (DAN) activity. (A) First-order conditioning trials with positive or negative valence US. (B) Responses of model dopamine neurons from a single network. Neurons are sorted according to hierarchical clustering (illustrated with gray dendrogram) of their responses. (C) Principal components analysis of dopamine neuron population activity. Left: Response to CS before conditioning. Middle: Response to a positive (green) or negative (red) valence US. Right: Response to a previously conditioned CS.

**圖說中譯：** 多巴胺神經元（DAN）活動的族群分析。(A) 使用正價或負價 US 的一階制約試驗。(B) 單一網路中模型多巴胺神經元的反應。神經元依其反應的階層式分群（以灰色樹狀圖表示）排序。(C) 多巴胺神經元族群活動的主成分分析。左：制約前對 CS 的反應。中：對正價（綠）或負價（紅）US 的反應。右：對先前已制約的 CS 的反應。

**解讀：**

- **⚠️（自身不一致）C 格的圖說寫正價是綠色，面板上畫的是藍色。** 綠色在本篇是 A 格正價 US 色帶的顏色，不是 C 格曲線的顏色。這會讓對照 A 格與 C 格的讀者找不到對應。
- **B 格確實畫滿 20 條（與模型的 20 顆 DAN 相符），而兩大群的分法在圖上可以自己驗證**：正價 US 那一欄中，上半約九到十一條在 US 色帶處有明顯峰值、下半幾乎平坦；負價 US 那一欄正好相反（※ 從圖判讀）。**這個「兩群」不是作者外加的分類，是分群演算法在反應空間裡找出來的。**
- **C 格最該看的是右欄而不是中欄，而右欄的形狀比正文的描述弱。** 正文說第一主成分「反映 US 價性與預測的 CS+ 價性，並在 US 被省略時迅速換號」。右欄（已制約的 CS+，也就是 US 被省略的情形）上，**與 US 同號的部分只是一個很短的起始偏轉，占優勢的是反號的長時程偏轉**。所以「反映預測的 CS+ 價性」這半句在圖上只有一個小幅的瞬時成分支持，「換號」那半句則很清楚。
- **這張圖沒有任何變異解釋量，而「主要模式」這個宣稱完全依賴它。** 本頁 grep 過全文，沒有任何一處報告主成分解釋的變異比例。**只畫出前五個成分、不報告份量，讀者無法分辨「第一主成分占八成」與「占兩成」——而這兩者對本篇的結論意義完全不同。**
- **右欄的「CS+ 呈現（制約後）」就是「US 被省略」，但圖說沒有這樣寫。** 圖說只寫「對先前已制約的 CS 的反應」，而正文的解讀是「upon US omission」。兩者指的是同一欄，不過要讀到正文才接得起來。

![Figure 6：同時編碼價值與新奇度的網路](../../assets/jiang2021-fig6.jpg)

<small>圖片出處：Jiang L & Litwin-Kumar A. *PLoS Computational Biology* 17(8):e1009205 (2021)，Figure 6。© 2021 Jiang, Litwin-Kumar，CC BY 4.0，可自由使用與散布；全文見 [PMC8354444](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/)。</small>

> **原圖說（Fig 6）：** Behavior of a network that encodes both valence and novelty. The network is similar to Fig 5 but a second readout that computes novelty is added. The novelty readout is active for the first presentation of a given CS and zero otherwise. (A) The addition of novelty as a readout dimension introduces dopamine neuron responses that are selective for novel CS. Compare with Fig 5B. (B) The first principal component (PC1) for the network in A is selective for CS novelty. Compare with Fig 5C.

**圖說中譯：** 同時編碼價值與新奇度的網路的行為。此網路與圖 5 類似，但多加了一個計算新奇度的讀出。新奇度讀出在某個 CS 第一次呈現時為活躍、其餘為零。(A) 把新奇度加入作為一個讀出維度，引入了對新奇 CS 具選擇性的多巴胺神經元反應。與圖 5B 比較。(B) A 中網路的第一主成分（PC1）對 CS 新奇度具選擇性。與圖 5C 比較。

**解讀：**

- **這是本篇最重要的一張圖，而它削弱的是本篇自己的主要宣稱。** 圖說只說「PC1 對新奇度有選擇性」，沒有說出直接的後果：**既然 PC1 是新奇度，那麼 RPE 樣的成分就不是 PC1 了。** 在 B 格裡它出現在 **PC2**——US 欄兩色分開、已制約 CS+ 欄兩色對調，正是圖 5C 中 PC1 的那個特徵。
- **這件事與討論節的第一項預測直接衝突。** 討論節寫「本模型預測 RPE 應浮現為 DAN 族群活動的**主要**模式」，而本圖顯示只要多要求一個讀出維度，它就退一位。**正確的讀法是：哪一個量成為第一主成分，取決於你假設蕈狀體同時在做哪些作業；而這恰好是本篇最有價值的一般性結論（異質性是作業的後果），只是作者沒有把它套用到自己的預測上。**
- **主成分的正負號是任意的，所以不要比較圖 5C 與圖 6B 之間的方向。** 圖 5C 的 PC1 中欄是藍上紅下，圖 6B 的 PC2 中欄是紅上藍下；這個差別沒有意義。有意義的只有兩件事：同一欄內兩色是否分開，以及跨欄是否換號。
- **A 格裡新奇度選擇性最強的那幾條，同時也對 US 有反應**（與 B 格 PC1 在 US 欄仍有小幅價性分化一致）。**也就是說本篇沒有長出「專職新奇度的 DAN」，而是長出「兼差的 DAN」。** 這與 Hattori et al. 2017 報告的 α′3 區室新奇度訊號是否相符，本篇沒有比對，庫內也沒有該篇（`e-mbon-alpha3prime` 與該篇都還不在庫裡）。

![Figure 7：長序列聯結下的模型行為](../../assets/jiang2021-fig7.jpg)

<small>圖片出處：Jiang L & Litwin-Kumar A. *PLoS Computational Biology* 17(8):e1009205 (2021)，Figure 7。© 2021 Jiang, Litwin-Kumar，CC BY 4.0，可自由使用與散布；全文見 [PMC8354444](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/)。</small>

> **原圖說（Fig 7）：** Model behavior for long sequences of associations. (A) Illustration of non-specific potentiation following dopamine neuron activity (compare with Fig 1C). (B) Example sequence of positive and negative associations between two odors CS+ and CS2+ and US. Neutral gray odors (CS-) are also presented randomly. (C) Histogram of synaptic weights after a long sequence of CS and US presentations for networks with (black) and without (red) non-specific potentiation. Weights are normalized to their maximum value. The means of the distributions across 18 network realizations for each condition were significantly different (p < 2 · 10⁻⁷, Mann-Whitney U-test). (D) Left: dopamine neuron responses for the sequence of CS and US presentations. Right: same as left, but for a network without non-specific potentiation. (E) Error rate (defined as a difference between reported and target valence with magnitude greater than 0.5 during a CS presentation; we used a higher threshold than Fig 3 due to the increased difficulty of the continual learning task) for networks with (black) and without (red) non-specific potentiation. Error rates for each network realization are evaluated over 20 test trials and used to generate p-values with a Mann-Whitney U-test over 18 network realizations.

**圖說中譯：** 長序列聯結下的模型行為。(A) 多巴胺神經元活動之後的非專一增強示意（與圖 1C 比較）。(B) 兩種氣味 CS+ 與 CS2+ 和 US 之間，正向與負向聯結的範例序列。中性的灰色氣味（CS−）也隨機呈現。(C) 經過長序列的 CS 與 US 呈現之後，帶（黑）與不帶（紅）非專一增強的網路的突觸權重直方圖。權重以其最大值標準化。各條件下 18 個網路實現的分布平均數有顯著差異（p < 2 × 10⁻⁷，Mann-Whitney U 檢定）。(D) 左：該 CS 與 US 呈現序列下的多巴胺神經元反應。右：同左，但為不帶非專一增強的網路。(E) 誤差率（定義為某次 CS 呈現期間報告價值與目標價值的差的絕對值大於 0.5；由於持續學習作業較難，我們用了比圖 3 更高的門檻），帶（黑）與不帶（紅）非專一增強的網路。每個網路實現的誤差率以 20 次測驗試驗評估，並用 Mann-Whitney U 檢定在 18 個網路實現上產生 p 值。

**解讀：**

- **C 格真正顯示的是「飽和換了一邊」，而不是「飽和被解決了」。** 論文開場引 Fusi & Abbott 2007 把問題定義為權重飽和在**最小或最大**值；加了非專一增強之後，紅色在 0 處的尖峰（約 1.55×10⁵）換成了黑色在 1.0 處的尖峰（約 1.47×10⁵），兩者高度只差約 5%。**差別在於「飽和在上界」仍留得住辨識力**——因為學習是靠削弱，從上界往下走還有空間可用；飽和在下界則無路可走。這個讀法論文沒有寫出來，但它才是這個機制為什麼有效的原因。※ 推論。
- **C 格的計數沒有分母。** 20 顆 MBON × 200 顆 KC ＝ 4,000 個權重／網路，18 個網路共 72,000 個，而單一長條就到 1.55×10⁵。**所以直方圖必然把時間點或試驗也算進去了，而論文沒有說明。** 引用「多數權重聚在 0 附近」這類敘述時，無法知道它統計的是哪個時刻的權重。
- **C 格的縱軸有斷軸（兩條虛線），這是一個標準的視覺陷阱**：斷軸之上的兩個尖峰實際高度是中段的十幾倍，照視覺比例看會嚴重低估。
- **E 格最該注意的是對照組本身的高度。** 約 0.30——**在放寬到 0.5 的門檻下**，對照組仍有近三成的 CS 呈現被判為錯誤。相較之下圖 3 在 0.2 的門檻下對照組是 0.00–0.05。**所以持續學習在本模型裡並沒有被解決，只是從約 0.49 改善到約 0.30（移除不到一半的誤差）。** 論文的敘述（「報告價值較不準確地追蹤目標價值」）是定性的，沒有把這個落差講出來。
- **B 格的左右兩欄可以自己檢查 E 格的結論**：右欄（無增強）的灰線在多處與黑線分離，左欄（有增強）分離的次數少但仍存在——與約 0.30 的誤差率相符。

![Figure 8：在離散狀態之間切換、同時支援聯結式制約的網路](../../assets/jiang2021-fig8.jpg)

<small>圖片出處：Jiang L & Litwin-Kumar A. *PLoS Computational Biology* 17(8):e1009205 (2021)，Figure 8。© 2021 Jiang, Litwin-Kumar，CC BY 4.0，可自由使用與散布；全文見 [PMC8354444](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/)。</small>

> **原圖說（Fig 8）：** Behavior of a network whose activity transitions between a sequence of discrete states in addition to supporting associative conditioning. (A) Brief pulse inputs to the network signal that a switch to a new state should occur. (B) Top: A linear readout of dopamine neuron activity can be used to decode the network state. Bottom: dopamine neuron (DAN) activity exhibits state-dependent fluctuations in addition to responding to CS and US. (C) Decoding of stimuli that predict state transitions. Heatmap illustrates the correlation between output neuron population responses to the presentation of different stimuli that had previously been presented prior to a state transition. Stimuli are ordered based on the state transitions that follow their first presentation. Blue blocks indicate that stimuli that predict the same state transition evoke similar output neuron activity. (D) Performance of networks on conditioning tasks. For each network realization, error rates are computed over 50 test trials and bars represent s.e.m. over 40 network realizations.

**圖說中譯：** 一個除了支援聯結式制約之外、活動還在一串離散狀態之間切換的網路的行為。(A) 送進網路的短脈衝輸入，表示應該切換到一個新狀態。(B) 上：多巴胺神經元活動的線性讀出可用來解碼網路狀態。下：多巴胺神經元（DAN）活動除了對 CS 與 US 反應之外，還展現狀態相依的波動。(C) 預告狀態切換的刺激的解碼。熱圖呈現輸出神經元族群反應之間的相關——這些反應來自呈現不同的刺激，而這些刺激先前都出現在某次狀態切換之前。刺激依其第一次呈現後接著發生的狀態切換排序。藍色方塊表示預告相同狀態切換的刺激引發相似的輸出神經元活動。(D) 網路在制約作業上的效能。每個網路實現的誤差率以 50 次測驗試驗計算，長條為 40 個網路實現的 s.e.m.。

**解讀：**

- **C 格是全篇唯一一個「氣味表徵被狀態蓋了印」的證據，而它沒有任何數字。** 沒有相關係數的分布、沒有統計檢定、沒有對照（例如把狀態標籤打亂之後重算）。熱圖的色標從 −1 到 +1，但沒有任何一個方塊被量化。
- **三個狀態的區辨程度並不對等，論文沒有提。** 以各區塊的平均色度量過之後（※ 從圖判讀）：**狀態 2 與狀態 3 之間的區塊明顯最淡、接近 0**，而狀態 1 對另外兩者都是清楚的負相關；三個對角區塊裡**狀態 3 自己的也最淡**。**如果「印記」機制是一致的，三個狀態應該對稱；圖上不對稱，表示至少有一個狀態的印記弱得多。**（2026-12-02 更正：本頁原先把最淡的一對讀成「狀態 3 對另外兩者」，實際是「狀態 2 對狀態 3」。）
- **D 格與圖 3E 的對照組可以並排，而並排之後二階制約多了約 0.1 的誤差。** 圖 8D 約 0.00／0.10／0.14 對圖 3E 約 0.00／0.05／0.03（※ 從圖判讀，兩圖縱軸都只標 0 與 1）。**論文沒有做這個比較，而它是「多工是否有代價」的直接證據。** 作者的結論「這些網路在先前的作業上仍有高效能」在一階上成立，在二階上勉強。**另外 D 格沒有重述誤差的門檻**，讀者必須假設它與圖 3 相同（0.2）。
- **B 格上方的狀態解碼曲線幾乎是方波，這是因為損失函數（式 6）就是在要求它。** 這一格不是發現，是設定；真正的發現在 B 格下方——**狀態相依的波動與 CS／US 反應出現在同一批 DAN 身上，而不是分給不同的 DAN**。這一點與圖 6A 的「兼差」現象一致。

![Figure 9：導航作業中的模型行為](../../assets/jiang2021-fig9.jpg)

<small>圖片出處：Jiang L & Litwin-Kumar A. *PLoS Computational Biology* 17(8):e1009205 (2021)，Figure 9。© 2021 Jiang, Litwin-Kumar，CC BY 4.0，可自由使用與散布；全文見 [PMC8354444](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/)。</small>

> **原圖說（Fig 9）：** Model behavior for a navigation task. (A) Top: Schematic of navigation task. After conditioning, the simulated organism uses odor concentration input (blue) and information about wind direction w relative to its heading h. Bottom: Diagram of a network that uses these signals to compute forward and angular velocity signals for navigation. Velocity signals are read out from other neurons in the mushroom body output circuitry (gray), rather than output neurons. (B) Position of the simulated organism as a function of time during navigation. Black: Simulation with intact dopamine-gated plasticity during navigation; Red: Simulation with plasticity blocked. Arrowheads indicate direction of movement. In the top left plot, the starting location (gray circle) is indicated. (C) Position error (mean-squared distance from rewarded odor source at the end of navigation) for control networks and the same networks in which dopamine-gated plasticity is blocked during the navigation phase. For each network realization, error rates are computed over 50 test trials and bars represent s.e.m. over 30 network realizations. Significance is computed with a Wilcoxon signed-rank test. (D) Forward (top) and angular (bottom) velocity as a function of time during one example navigation trial. (E) Left: Dopamine neuron activity during CS and US presentation in the conditioning phase of a trial. Right: Dopamine neuron activity during the navigation phase of the trial (same trial as in D).

**圖說中譯：** 導航作業中的模型行為。(A) 上：導航作業示意。制約之後，模擬個體使用氣味濃度輸入（藍）與風向 w 相對於自身朝向 h 的資訊。下：使用這些訊號計算導航用的前進速度與角速度訊號的網路示意。速度訊號是從蕈狀體輸出迴路中的其他神經元（灰）讀出，而不是從輸出神經元讀出。(B) 導航期間模擬個體的位置隨時間的變化。黑：導航期間多巴胺閘控可塑性完好的模擬；紅：可塑性被阻斷的模擬。箭頭表示移動方向。左上格標出起始位置（灰圈）。(C) 位置誤差（導航結束時與獎賞氣源的均方距離），對照網路與同一批網路在導航階段阻斷多巴胺閘控可塑性後的結果。每個網路實現的誤差率以 50 次測驗試驗計算，長條為 30 個網路實現的 s.e.m.。顯著性以 Wilcoxon 符號等級檢定計算。(D) 一次導航試驗範例中，前進速度（上）與角速度（下）隨時間的變化。(E) 左：試驗的制約階段中，CS 與 US 呈現期間的多巴胺神經元活動。右：同一試驗的導航階段中的多巴胺神經元活動（與 D 為同一試驗）。

**解讀：**

- **B 格有一個嚴重的視覺陷阱：紅線畫在黑線之上。** 九格中每一格的主要路徑看起來都是紅色（無可塑性），黑色只在路徑末端露出一小段。※ 推論（依據是九格一致的畫法與「紅線自己也有箭頭、停在獎賞氣源之前」）：兩條軌跡在前段大致重合、紅線覆蓋了黑線，到接近氣源時才分道——紅線轉開、黑線轉向獎賞氣源。**不看圖例的讀者會以為對照組幾乎沒有移動。**
- **C 格的落差只在一種操作下成立，而推翻它的數字在 S6 Fig 裡。** 見 3.8。**單獨引用圖 9C 會得到「導航期間的可塑性是必要的」這個結論，而論文自己（以及 S6 Fig）明說不是。** 本頁判讀的兩根柱子為約 0.150 m 與約 0.213 m（※ 從圖判讀，300 dpi 定標）。
- **C 格的縱軸與圖說對不上（⚠️ 自身不一致）：** 縱軸寫 Position error (m)，圖說寫 mean-squared distance。式 7 的損失確實是平方距離（單位 m²），所以若縱軸的 m 正確，圖說的 mean-squared 就是誤植；反之亦然。約 0.15 這個數值在 m 的解釋下是合理的（環境尺度為數公尺），在 m² 的解釋下也可以。補充一點：S6 Fig 的縱軸寫「Position error」**不帶單位**，而方法節的丟棄判準寫「0.4 **m**」，所以對不上的比較可能是圖說的措辭而不是縱軸。本頁引用時一律寫「約 0.150 m（依縱軸標示）」。
- **E 格只畫 10 條 DAN，而且它是全篇唯一一處圖說完全沒有「範例」字樣的。** 模型有 20 顆。圖 3 寫了「Example responses」、S2 Fig 寫了「Example MBON and DAN activity」、圖 9D 寫了「one example navigation trial」，而 9E 只寫「same trial as in D」。
- **D 格沒有單位。** 前進速度基線約 0.013、中性氣味約 0.035、獎賞氣味約 0.068（※ 從圖判讀）；若單位是 m/s，則個體在 200 秒內的位移尺度與 B 格的 ±2.5 m 相容（※ 推論，論文未給）。**「遇到獎賞氣味時的速度增幅約為中性氣味的兩倍多」這個比較是本圖最可檢驗的一句，而它來自單一試驗的範例，沒有跨試驗統計。**

![S5 Fig：區室數不同時的效能](../../assets/jiang2021-figS5.jpg)

<small>圖片出處：Jiang L & Litwin-Kumar A. *PLoS Computational Biology* 17(8):e1009205 (2021)，S5 Fig。© 2021 Jiang, Litwin-Kumar，CC BY 4.0，可自由使用與散布；全文見 [PMC8354444](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/)。</small>

> **原圖說（S5 Fig）：** Performance of networks with fixed numbers of output neurons and dopamine neurons, but different numbers of compartments. For a network with N~c~ compartments, the dopamine neuron to output neuron connection matrix is block-diagonal with N~c~ blocks of nonzero weights. Weights within blocks are equal to 1/N~c~. N~c~ = 20 corresponds to the networks used elsewhere in this manuscript. Error bars represent s.e.m. across 10 network realizations. Error rates for each network realization are evaluated over 50 test trials and used to generate p-values with a Mann-Whitney U-test over 10 network realizations. Comparisons are made to networks with N~c~ = 20.

**圖說中譯：** 輸出神經元與多巴胺神經元數目固定、但區室數不同的網路的效能。對於有 N~c~ 個區室的網路，多巴胺神經元到輸出神經元的連線矩陣是帶有 N~c~ 個非零權重區塊的塊對角矩陣，區塊內的權重皆等於 1/N~c~。N~c~ ＝ 20 對應本文其他地方使用的網路。誤差棒為 10 個網路實現的 s.e.m.。每個網路實現的誤差率以 50 次測驗試驗評估，並用 Mann-Whitney U 檢定在 10 個網路實現上產生 p 值。比較的對象是 N~c~ ＝ 20 的網路。

**解讀：**

- **這是全篇兩張有劑量關係的圖之一**（另一張是圖 4C 的氣味數掃描）**，也是「區室化本身有功能」這個命題在本庫內的第一筆模型證據。** 消退與二階制約的誤差率隨區室數單調下降（0.80／0.38／0.37／0.18／0.00 與 0.91／0.39／0.34／0.14／0.00，※ 從圖判讀），而且兩條曲線的形狀幾乎相同。
- **N~c~ ＝ 4 沒有標 p 值，而它的誤差率與標了 p < 0.01 的 N~c~ ＝ 2 幾乎相同**（消退 0.37 對 0.38、二階 0.34 對 0.39）。四個非零點裡只有三個標了 p，圖說沒有解釋為什麼。
- **要注意這張圖沒有改變神經元總數，只改變了「幾顆共用一顆 DAN」。** MBON 與 DAN 都固定 20 顆，N~c~ ＝ 1 代表一顆 DAN 的訊號被廣播給全部 20 顆 MBON（權重 1/1）。**所以這張圖檢驗的是「教學訊號能不能被分開定址」，不是「神經元多寡」。** 這一點讓它與 [[c-mb-compartment]] 的實驗來源可以對照：那些來源顯示不同區室的規則與時程不同，本圖顯示光是「能分開定址」就已經有效能上的價值。
- **作者自己的保留要一起引：這個趨勢分不出「作業變難」與「最佳化變難」。** 區室少的網路也可能只是更難用梯度下降調出來，而不是原則上做不到。N~c~ ＝ 1 的消退誤差是 0.80 而不是 1.00，正好支持這個保留——單一區室並非完全無能。

![S6 Fig：導航效能對突觸可塑性的依賴](../../assets/jiang2021-figS6.jpg)

<small>圖片出處：Jiang L & Litwin-Kumar A. *PLoS Computational Biology* 17(8):e1009205 (2021)，S6 Fig。© 2021 Jiang, Litwin-Kumar，CC BY 4.0，可自由使用與散布；全文見 [PMC8354444](https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/)。</small>

> **原圖說（S6 Fig）：** Dependence of navigation performance on synaptic plasticity. (A) Performance of control networks from Fig 9 (black), networks that were optimized with KC-to-MBON plasticity only active during training and not navigation (gray), and networks lacking plasticity altogether (blue). The gray condition corresponds to networks for which plasticity was blocked during optimization and testing, rather than only during testing (red bar in Fig 9C). Error rates for each network realization are evaluated over 50 test trials and used to generate p-values with a Mann-Whitney U-test over 30 network realizations. (B) Similar to Fig 9B, but for a network lacking KC-to-MBON synaptic plasticity altogether. The model organism is unable to identify the rewarded odor and navigate toward it. Trajectories tend toward points located between the two odor sources.

**圖說中譯：** 導航效能對突觸可塑性的依賴。(A) 圖 9 的對照網路（黑）、只在訓練期間而非導航期間保留 KC→MBON 可塑性來最佳化的網路（灰），以及完全沒有可塑性的網路（藍）的效能。灰色條件對應的是在最佳化與測驗期間都阻斷可塑性的網路，而不是只在測驗期間阻斷（圖 9C 的紅色長條）。每個網路實現的誤差率以 50 次測驗試驗評估，並用 Mann-Whitney U 檢定在 30 個網路實現上產生 p 值。(B) 類似圖 9B，但為完全沒有 KC→MBON 突觸可塑性的網路。模型個體無法辨識獎賞氣味並朝它移動，軌跡傾向走到兩個氣源之間的某些點。

**解讀：**

- **這張補充圖收回了正文圖 9C 給人的印象，而且是本篇最該被一起引用的一張補充圖。** 灰色條件（從最佳化一開始就沒有導航期可塑性）約 0.146，與對照的約 0.158 **分不出來（n.s.）**；只有完全沒有可塑性才壞掉（約 0.911，p < 10⁻⁵）。**所以「導航期間的可塑性有用」只在「用它最佳化、事後再拿掉」這個操作下成立**——換句話說，是網路在最佳化時把它算進去了，不是這個作業非它不可。
- **B 格給出一個具體的失效樣式：完全無可塑性的個體走到兩個氣源之間。** 這與圖 4B 的過度類化是同一回事的空間版本——分不出哪個氣味是獎賞的，就對兩者一視同仁。**兩張圖一起看，本篇對「可塑性買到辨識力」這個主張的支持是跨作業的。**
- **A 格的對照約 0.158，圖 9C 的對照約 0.150。** 兩圖的對照組應為同一批網路（S6 圖說寫「圖 9 的對照網路」），差值約 0.008 落在兩張圖的判讀精度之內（圖 9C 縱軸刻度 0.1，S6A 刻度 0.2），**本頁不把它當成不一致**。
- **三個條件的名稱極易混淆，引用時要連定義一起引。** 圖 9C 的紅色＝「最佳化時有、測驗時關掉」；S6A 的灰色＝「最佳化與測驗時都沒有（但制約期仍有）」；S6A 的藍色＝「從頭到尾都沒有」。三者的結論完全不同（變差、無差別、崩潰），而圖例只用「No nav. plasticity」與「No plasticity」區分。

---

## 相關

- 主題：[[t-dopamine-to-plasticity]]、[[t-mbon-dan-feedback]]、[[t-memory-updating]]、[[t-timing-rules]]
- 概念：[[c-prediction-error]]、[[c-eligibility-trace]]、[[c-connectome-model]]、[[c-kc-mbon-plasticity]]、[[c-mb-compartment]]、[[c-memory-extinction]]、[[c-second-order-conditioning]]、[[c-active-forgetting]]、[[c-sparse-coding]]、[[c-odor-generalization]]、[[c-valence-coding]]、[[c-cs-us-timing]]
- 實體：[[e-kenyon-cell]]、[[e-mbon]]、[[e-dopaminergic-neuron]]、[[e-mushroom-body]]
- 來源：[[s-handler-2019-dopamine-receptor-timing]]（本篇可塑性規則的來源）、[[s-cohn-2015-coordinated-neuromodulation]]（非專一增強與移動相關活動的依據）、[[s-bennett-2021-rpe-model]]、[[s-gkanias-2022-incentive-circuit]]（庫內另外兩篇 RPE 相關的模型）、[[s-huang-2024-dopamine-memory-dynamics]]（引用本篇，分類有爭議，見矛盾 1.22）、[[s-minnick-2026-untrained-connectome]]（庫內另一篇使用適任痕跡的模型）
- 綜述：[[syn-contradictions]]、[[syn-changelog]]
- 數字：[[numbers]] — 本篇貢獻了模型規模、五種作業的全部參數，以及九張主圖與七張補充圖的判讀值
- 待開頁面：`c-meta-learning`（後設學習／學習如何學習）、`c-attractor-memory`（以持續活動儲存記憶）、`c-novelty-coding`（新奇度與熟悉度的編碼）、`c-odor-navigation`（氣味羽流導航）、`e-pytorch`、`e-rmsprop`

## 出處

Jiang L, Litwin-Kumar A. Models of heterogeneous dopamine signaling in an insect learning and memory center. *PLoS Computational Biology* 17(8): e1009205 (2021). https://doi.org/10.1371/journal.pcbi.1009205 ；PMID 34375329；PMC8354444。

本篇為 CC BY 4.0 開放取用（© 2021 Jiang, Litwin-Kumar），圖片與 PDF 可自由使用與散布，本頁逐圖標明出處與授權。全文可至 https://pmc.ncbi.nlm.nih.gov/articles/PMC8354444/ 免費閱讀。
