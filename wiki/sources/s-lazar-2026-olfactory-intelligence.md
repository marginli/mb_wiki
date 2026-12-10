---
title: "Elements of olfactory intelligence in *Drosophila*"
citation: "Biological Cybernetics 120(5–6), 39 (2026). doi: 10.1007/s00422-026-01065-1 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13616012/)"
created: 2026-12-11
updated: 2026-12-11
tags: [source, active, mb-odor-coding]
confidence: medium
---

<!-- 本機 PDF：papers/2026-Elements%20of%20olfactory%20intelligence%20in%20Drosophila.pdf -->

# Elements of olfactory intelligence in *Drosophila*

**果蠅嗅覺智能的要素**

| | |
|---|---|
| **出處** | Biological Cybernetics 120(5–6), 39 (2026). doi: 10.1007/s00422-026-01065-1 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13616012/) |
| 日期 | 收稿 2026-01-05・接受 2026-09-07・線上 2026-09-26（前兩個印在 PDF 第 1 頁，線上日期取自 PMC 的 `citation_publication_date`）。期號 120(5–6)、論文編號 39，**沒有起訖頁碼**（PDF 頁眉只印「(2026) 120:39」） |
| 通訊作者 | Aurel A. Lazar（奧雷爾・拉札，音譯），aurel@ee.columbia.edu |
| 作者 | 2 人：Aurel A. Lazar、Yiyin Zhou（周義尹，音譯；yiyin.zhou@fordham.edu）。**正文沒有共同第一作者標示；但補充資料的首頁用 † 註明「Authors' names are listed in alphabetical order」（作者姓名依字母順序排列）**——這個說明只出現在補充檔裡，正文一個字都沒提。**與本庫有關的人：無。**收錄本篇之前 `git grep -il lazar HEAD -- wiki/` 零命中（2026-12-11 確認；收錄之後當然會命中本頁與引用本頁的各頁，這個查法只對「收錄前」有意義）**，兩位作者都不是庫內任何一篇來源的共同作者 |
| 機構 | 1 美國哥倫比亞大學電機工程系（紐約 W 120th St）；2 美國福坦莫大學（Fordham University）電腦與資訊科學系（紐約 W 60th St）。第一作者列 1、第二作者列 2 |
| 資料庫 | **沒有釋出程式碼，也沒有釋出資料。** PDF 的 Data Availability 欄寫「No datasets were generated or analysed during the current study」（本研究期間沒有產生或分析任何資料集）——而圖 4E、4F 整節建立在 **DoOR 資料庫**的放電率矩陣上（見「問題與限制」第 10 條）。模型模擬用什麼軟體跑的，全篇沒寫：？待查 |
| 補充資料 | **補充圖 S1、S2 兩張**，獨立 PDF 共 5 頁（標題頁 1 頁、S1 兩頁、S2 兩頁），**2026-12-11 已自 Springer 的 `static-content.springer.com` 取得並逐頁看過**（PMC 的同一個檔名回傳導流頁，取不到）。**沒有補充表、沒有補充影片、沒有補充方法。** S1 是每一種氣味在有／無 APL 回饋兩種情況下首次尖峰序列累積統計的對照；S2 是 104 個氣味各一格的距離直方圖 |
| 編輯／審查 | 處理編輯 Paul Tiesinga（PDF 第 1 頁註「Communicated by Paul Tiesinga」）。*Biological Cybernetics* **不公開審查報告**，審查人姓名與意見本庫無從查起：？待查 |

> 與本庫有關的作者：**無。** 致謝欄說本文結果曾在四個場合口頭發表過（2024-02-28 波多黎各聖胡安「Functional Logic of Neural Circuits」工作坊、2024-07-20～24 巴西 Natal 的 CNS\*24、2024-11-10～13 美國鳳凰城 Entomology 2024 的 Informers 研討會、2025-09-04～05 英國雪菲爾大學「Nature of Intelligence」工作坊）。經費來自美國國家科學基金會（NSF）#2024607 與 #2400687。作者聲明無利益衝突。
>
> **本篇為 CC BY-NC-ND 4.0（姓名標示—非商業性—禁止改作）開放取用。** 授權條款印在 PDF 第 16 頁，明文寫「You do not have permission under this licence to share adapted material derived from this article or parts of it」。**所以本頁的八張主圖一律整張原樣重製**——不裁分格、不改色、不加標註；要講某一格時在文字裡指名（例如「圖 8A1」）。

---

## 為什麼重要

**本庫到這一篇為止，Kenyon 細胞（KC）的氣味代碼一直是「哪些細胞亮了」，而這一篇主張真正帶訊息的是「誰先亮」。** 庫內既有的量測全部是集合式的：[[s-honegger-2011-sparse-coding-population]] 數有反應的 KC 佔多少比例，[[s-chen-2026-sleep-sk-pattern-separation]] 量兩個氣味引發的細胞群相關係數，[[s-hige-2015-heterosynaptic-plasticity]] 看學習前後哪些 KC 還在反應。**這些讀法把一次氣味反應壓成一個 0／1 向量，時間被丟掉了。** 本篇提出的代碼叫 **marked first spike sequence code（標記式首次尖峰序列碼）**：只取每顆 KC 的第一個尖峰，依先後排成一列，每個尖峰帶著發出它的 KC 標籤。同一組 KC 亮起來，排列順序不同就是不同的代碼。`grep` 全庫（收錄本篇之前的版本，2026-12-11 以 `git grep HEAD` 確認），英文詞 `divisive normalization`、`primacy`、`Kemeny`、`Lazar` 都是**零命中**。⚠️ **但「零命中」只對英文詞成立，對概念不成立**：中文詞「除法常態化」在收錄前已有 **2 頁**命中——[[s-chan-2026-biased-connectivity-categorization]] 的模型就是用它處理 PN 層（Rmax 165 Hz），所以**除法常態化這條線在庫內有第二篇可以對照**，[[c-divisive-normalization]] 正是靠這兩篇才過開頁門檻。**真正在庫內沒有第二篇的是「以排序為代碼」（primacy / Kemeny 這一路）。**（本頁原把四個詞的零命中一起用來推論「這條線沒有第二篇」，2026-12-11 驗收輪更正；教訓是**搜英文詞不等於搜概念**。）

**第二件事填上庫內一個明確記在案的空缺，但只填了模型那一半。** [[e-apl-neuron]] 整頁的前提是「APL 把 KC 的氣味編碼壓稀疏」，而該頁自己註明**庫內沒有一篇直接證據**——[[s-chen-2026-sleep-sk-pattern-separation]] 之類的來源都沒有在操弄 APL 之後量過稀疏度，本庫轉述時依賴的 Lin et al. 2014 與 Amin et al. 2020 兩篇原始量測都還沒收錄（已登記在 [[syn-contradictions]]）。**本篇把 APL 關掉再量一次**：關掉之後 KC 樹突輸出不再稀疏、也不再隨濃度保持不變（圖 6C2、6C4）。**但它是模擬，不是實驗**——關掉的是模型裡的一條回饋項，不是果蠅腦裡的神經元。所以這條空缺的實驗那一半仍然空著。

> ⚠️ **本頁原寫「本篇是庫內第一篇把 APL 關掉再量一次的來源」，2026-12-11 當日自查推翻。** [[s-minnick-2026-untrained-connectome]] 的第 10 套測試已經做過（沉默有標註的那顆 APL：活化的 KC 由 68% 降到 61%；把兩顆 APL 都改成抑制性：68% → 42%）。**兩篇的差別在 APL 的方向**：Minnick 2026 的模型沿用連結體附帶的傳遞物質自動預測，把兩顆 APL 都判成興奮性（該篇自陳這是已知錯誤），所以沉默它會讓活化**下降**；本篇的 APL 是正確的抑制性除法回饋，靜默它讓活化**上升約 3 到 4 倍**。**兩篇都是模擬。** 已記入 [[syn-changelog]] 丙類。

**第三件是本頁稽核出來的，而它直接影響該怎麼讀本篇唯一的量化結果。** 論文的招牌數字是「把一個氣味錯認成已儲存氣味的錯誤率只有 0.61%」（10,712 次距離計算中有 65 次低於全域門檻）。**這個數字沒有對照值**：論文從頭到尾沒有報告「拿掉 APL 回饋之後錯誤率是多少」，也沒有實際跑過它拿來比較的二元碼（`grep` 全文 `binary` 只命中一次，就是那句比較本身）。更要緊的是，**本庫從圖 8 量到的結果顯示 APL 改善的不是大家以為的那一件事**：同一個氣味在不同濃度之間的最大距離（圖上的藍線），有 APL 時**沒有變小**，丙酮那一格還變大了（0.018 對 0.011）。⚠️ **這個方向在四格裡只有兩格量得出差距，而其中一格的差距小於判讀誤差**：丙酮 0.018 對 0.011（差 0.007，略大於 ±0.005）、丁酸乙酯 0.023 對 0.020（差 0.003，**在誤差之內**）；辛酸兩者都約 0.000；1-丁醇無 APL 那條與紅線重疊量不到。**所以可以穩穩說出口的是「APL 沒有把藍線往左推」——也就是同一個氣味的不同濃度並沒有因為 APL 而更靠攏；「反而更大」只有丙酮一格撐得住。**APL 拉開的是**不同氣味之間**的距離（中位數上升 0.08 到 0.11），不是把同一個氣味的不同濃度拉得更近。

---

## 論文摘要（原文與中譯）

> 本篇為不分段的單段摘要，以下照原文排列。原文把「嗅葉」寫成 *Antenna Lobe*（正規寫法是 *Antennal Lobe*），照錄不改。

> The ability to make the world of odorants intelligible is a key capability of the *Drosophila* olfactory system that we shall call olfactory intelligence. Characterizing the functional logic of the *Drosophila* early olfactory system that makes the natural world of odorants intelligible is a major challenge in neuroscience. Starting by modeling the space of odorants using constructs of both semantic and syntactic information, we establish that the Antenna Lobe and Mushroom Body Calyx first decompose the confounding representation of the Antenna into a concentration independent odorant semantics information and the ON-OFF timing of the syntactic information. Subsequently the two streams of information are integrated and produce a novel time and rank-based representation of Kenyon Cell outputs, called the marked first spike sequence code. In conjunction with a novel distance measure for the spike sequence code, we demonstrate that the rank-based representation supports accurate classification of ON-OFF odorant semantics. Computationally, these elements of olfactory intelligence are realized by a class of differential divisive normalization processors modeling the feedback circuits in a causal chain of stages including the Antenna, Antennal Lobe and the Mushroom Body Calyx. Consequently, the early olfactory system makes the natural world of odorants intelligible.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 讓氣味的世界變得可理解，是果蠅嗅覺系統的一項關鍵能力，我們稱之為嗅覺智能。刻畫果蠅早期嗅覺系統那套「使自然界的氣味變得可理解」的功能邏輯，是神經科學的一項重大挑戰。我們從以語意與語法兩種資訊構件來建模氣味空間出發，確立嗅葉與蕈狀體萼先把來自觸角的混淆表徵分解成「與濃度無關的氣味語意資訊」和「語法資訊的 ON-OFF 時序」。接著這兩路資訊被整合起來，產生一種新的、以時間與排序為基礎的 Kenyon 細胞輸出表徵，我們稱之為標記式首次尖峰序列碼。配合一種新的、針對尖峰序列碼的距離度量，我們展示這種以排序為基礎的表徵足以支持對 ON-OFF 氣味語意的準確分類。在計算上，這些嗅覺智能的要素由一類「差分除法常態化處理器」實現，用來建模觸角、嗅葉與蕈狀體萼這一串因果階段裡的回饋迴路。據此，早期嗅覺系統使自然界的氣味世界變得可理解。

**關鍵詞**（原文）：Odorant identity (semantics)、Odorant concentration (syntax)、Functional logic of the *Drosophila* early olfactory system、Marked first spike sequence code。

---

## 科普文

一張照片上的某一塊很亮，可能是因為那裡的東西本來就白，也可能是因為陽光剛好打在那裡。單看那一塊的亮度，你分不出是哪一種——亮度是「材質」乘上「光照」的結果。要知道照片裡的東西是什麼顏色，大腦得先把這兩件事拆開。**論文作者說，果蠅聞氣味時面對的是同一個難題，而且他們用的正是這個比喻**（論文引 Horn 1986 的機器視覺教科書）。

### 難題：一顆嗅覺神經元的放電，同時裝著兩件事

果蠅的觸角上有一群嗅覺感覺神經元（olfactory sensory neuron, OSN），每一顆表現一種嗅覺受體（olfactory receptor, OR）。氣味分子飄過來，會黏上受體、再脫落；**黏得多快、掉得多快，決定於氣味分子和那一型受體「合不合」**。作者把這個「合不合」叫做氣味的**語意（semantics）**，也就是「這是什麼氣味」。

但是放電快慢不只看合不合，也看空氣裡有多少分子。空氣中濃度隨時間怎麼變化，作者叫做氣味的**語法（syntax）**。**麻煩在於這兩件事在受體上是相乘的**：一個很合的氣味在低濃度，和一個不太合的氣味在高濃度，可以讓同一顆 OSN 放出一模一樣的電訊號。只看一顆神經元，永遠分不出來。

**所以「這是什麼氣味」這個問題，在觸角那一層原則上無解；它必須靠後面的迴路、靠一整群神經元一起回答。**

### 解法第一步：嗅葉把兩件事分成兩條線

氣味訊號從觸角送到**嗅葉（antennal lobe）**。嗅葉大約有 50 個球狀的小隔間叫嗅小球（glomerulus），表現同一型受體的 OSN 全部送進同一個嗅小球，而每個嗅小球有一條**投射神經元（projection neuron, PN）**把訊號送往下游。嗅小球之間還有一群**局部神經元（local neuron, LN）**互相拉扯。

作者把局部神經元分成三型，各給一個工作：

- **Pre-LN**（突觸前的、跨所有嗅小球的抑制神經元）：它收集全場的活動，再回頭壓住每一條通道的輸入。這是一種「除法」——每一條通道的輸出被全場的總活動除掉一次。**濃度上升時分子與分母一起變大，相除之後抵消，剩下的就是「這是什麼氣味」。**
- **Post-eLN 與 Post-iLN**（單一嗅小球內的興奮與抑制神經元）：它們不管穩定狀態，只對**變化**有反應。氣味濃度往上跳的那一瞬間，興奮那一條送出一個尖銳的脈衝（作者叫 **ON 事件**）；往下掉的那一瞬間，抑制那一條送出一個凹陷（**OFF 事件**）。

**所以嗅葉的輸出同時帶著「是什麼」與「什麼時候開始、什麼時候結束」兩路訊息。**

本庫從論文的圖 5 讀出一件作者沒有寫出來的事，不過只讀出一半。作者餵進去的是一段階梯狀的丙酮濃度，由低爬到約 215 ppm 再降回來；本庫逐欄量過，每一階大約升降 40 到 65 ppm，**在絕對量上差不多大**。而「開始」那四個訊號**一階比一階小**：第一階是從幾乎沒有升到 45 ppm，相對變化很大；最後一階是從 163 升到 215，相對變化只有三分之一。**所以這套迴路報的是比例，不是差額**——而這正是「除法」這個動作該有的指紋。

**但「結束」那四個訊號對不上。** 它們的深度是第三個最深、第四個反而變淺，而相對變化和絕對變化都預測不出這個形狀。所以「比例而非差額」這句話，本庫只能說它在「開始」那一路成立，「結束」那一路為什麼長這樣，本庫答不出來。

### 解法第二步：蕈狀體萼把排序當成代碼

投射神經元把訊號送進**蕈狀體（mushroom body）的萼（calyx）**，那裡有大約 2,000 顆 **Kenyon 細胞（KC）**。每顆 KC 伸出六到七個叫「爪」的小抓手，每個爪抓住一條投射神經元的末梢。**50 條通道散開成 2,000 顆細胞，這叫展開（expansion）。**

萼裡還有一顆叫 **APL** 的大型抑制神經元，它幾乎接收所有 KC 的訊號，又回頭抑制所有 KC。作者把這一條回饋也寫成同一種「除法」。

**關鍵的一步在這裡：作者不去看哪些 KC 亮了，而是看它們第一個尖峰的先後次序。** 把每顆 KC 的第一個尖峰取出來、排成一列、每個尖峰標上是哪顆 KC 發的，就得到**標記式首次尖峰序列碼**。要比較兩個氣味，就比較兩張排名表差多遠——作者借用了社會選擇理論裡比較排名用的 Kemeny–Snell 距離，並加權讓排在前面的 KC 更有份量。

這套作法在模擬裡的結果是：**同一個氣味在 50、100、150、200 ppm 四個濃度下的排名幾乎相同，不同氣味的排名則差很多。** 作者算了 104 種氣味之間所有的距離，低於「同一氣味自己跨濃度最大差距」這條門檻的，只有 65 次，佔 10,712 次計算的 0.61%。論文點名的例子是丙酮與 2-丁酮：圖 8 的 A1 格存的是丙酮，而 2-丁酮的距離落在門檻左邊（圖上用箭頭標出），作者說那是因為這兩種氣味在他們用的那套受體上，親和力輪廓幾乎一樣，並推測受體數由 23 補到 50 之後這個例外可能會消失。**論文只點名了這一對，但那是「丙酮的例外」，不是「全部 104 種氣味裡唯一的例外」——落在門檻左邊的一共有 65 次，論文沒有列出其餘 64 次是哪些氣味。**

### 代價：這一切都發生在電腦裡

**整篇論文沒有做任何新實驗，也沒有分析任何新資料。** 氣味對受體的反應取自既有的 DoOR 資料庫，OSN 模型的驗證只有一條曲線（圖 4D，拿模型輸出疊上十幾年前別人記錄的一段放電率），而且論文說它「準確預測」卻沒有給任何一個誤差數字。接下來的每一層——嗅葉、萼、APL——都只跟自己比，沒有對照任何量測。

更要緊的是，**投射神經元到 KC 的接線在真果蠅裡每一隻都不一樣**，論文自己也這樣寫，並說這套代碼「即使如此也能通用」。**但全篇只跑了一套接線**（`grep` 全文，「重複」「隨機實例」「亂數種子」這些詞一次都沒出現），所以「能通用」是一個主張，不是一個結果。

### 最後一段，留給最容易被誤讀的一點

**那個 0.61%，不是果蠅分辨氣味的能力。** 它是「同一個模型產生的兩段輸出，用同一個模型作者設計的距離去比，有多常比錯」。**分母是模型自己，分子也是模型自己。** 它告訴你的是這套排序碼在這個模型裡**夠不夠用**，不是果蠅在真實世界裡**做不做得到**。本篇的價值在於提出一個可以被實驗推翻的具體預測——去量 KC 第一個尖峰的先後次序，看它在濃度改變時穩不穩定——而不在於那個小數點後兩位。

---

## 專業文

### 本頁用語

- **AN／AL／MB Calyx**：觸角（antenna）／嗅葉（antennal lobe）／蕈狀體萼（mushroom body calyx）。論文把這三段合稱**早期嗅覺系統（early olfactory system, EOS）**。
- **語意（semantics）／語法（syntax）**：論文自創的一組對照。語意＝氣味身分，形式上是結合率與解離率這一對張量，**不含時間**；語法＝濃度波形 *u*(*t*)，**只有時間**。論文把語法等同於 Shannon 資訊。
- **OTP／BSG**：嗅覺轉導過程（olfactory transduction process）模型／生物物理尖峰產生器（biophysical spike generator，本篇用 Connor–Stevens 神經元模型）。
- **DNP（divisive normalization processor，除法常態化處理器）**：一類把輸入除以「輸入或輸出的某種加工版本」的動態系統。論文用的是加了前饋與回饋兩路的「differential DNP（差分版）」。見 [[c-divisive-normalization]]。
- **IOP（intelligent olfactory processor，智慧嗅覺處理器）**：論文對「平行處理語意與語法兩路的 DNP」的統稱。
- **OEM（odorant encoding machine，氣味編碼機）**：論文對整條 AN→AL→MB Calyx 模型管線的統稱。
- **marked first spike sequence code（標記式首次尖峰序列碼）**：本篇的主角。只取每顆 KC 的第一個尖峰，依時間排成序列，每個尖峰標上發出它的 KC 身分。
- **NWKD（normalized weighted Kemeny distance，正規化加權 Kemeny 距離）**：本篇用來比較兩個排序碼的度量，值域 [0, 1]，0.5 表示兩個排序沒有相關。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。**凡標「本庫判讀」的數值，都是從 300 dpi 整頁渲染上量像素得到的，誤差見各處註記。**

### 一、概述

**主要問題：氣味的身分與濃度在觸角上是相乘地糾纏在一起的，下游要用什麼樣的迴路、把它們變成什麼樣的表徵，蕈狀體的聯結記憶才有東西可記？** 論文把這個問題拆成兩半：先問「氣味空間該怎麼寫下來」（第 2.1 節），再問「AN→AL→MB Calyx 這條因果鏈每一段做了什麼運算」（第 2.2–2.5 節），最後問「做出來的表徵夠不夠分辨氣味」（第 3 節）。

**重要性：蕈狀體的學習模型幾乎都從「KC 的活化向量」開始，而那個向量怎麼來的、濃度換了還是不是同一個向量，模型通常不處理。** 庫內兩篇以 KC 活化向量為起點的模型就是例子——[[s-bennett-2021-rpe-model]] 與 [[s-gkanias-2022-incentive-circuit]] 都把 KC 當成二元的輸入層，**而本篇正是點名這兩篇做對照**（第 3.2 節末：「Compared to a binary code with activated KCs labeled as 1 and 0 otherwise (Bennett et al. 2021; Gkanias et al. 2022)」）。本篇要補的就是那一層：把氣味從空氣裡的分子一路推到 KC 的尖峰時刻。

**發表當時的領域現狀（2026 年，依論文自陳的座標）。** 論文把自己接在三條線上：

1. **尖峰時刻帶訊息。** 論文的討論節從 Mainen & Sejnowski（1995）開場——皮質神經元被波動電流驅動時，尖峰時刻的重現性優於一毫秒；但那個實驗一次只問一顆神經元，**它證明的是「單一神經元是忠實的通道」，不是「精確的尖峰時刻在說什麼」**。論文說三十年後問題已經換成「迴路要算什麼，尖峰時刻才能讓世界變得可理解」。
2. **以排序為代碼（primacy / rank code）。** 論文列出一整排先例，**分成三組（照原文的分法）**：(i) 觸角神經與嗅葉的輸出（Haddad 等 2013、Wilson 等 2017、Zwicker 2019、Chong 等 2020、Egea-Weiss 等 2018）；(ii) 脊椎動物的梨狀皮質（Bolding & Franks 2018）；(iii) 視覺系統的迴路模型（Rullen & Thorpe 2001、Gollisch & Meister 2008）。**論文只給了這三個去處，沒有逐篇說各篇做的是什麼**——本頁不替它補（本頁原本按各篇的內容重新分成五組，2026-12-11 驗收輪撤回，因為那是憑本庫對那幾篇的印象分的，不是論文說的）。**本篇的新意不在「用排序」，而在「排序發生在 KC 這一層、而且是靠 APL 回饋才成立的」。**
3. **除法常態化是腦的典範運算。** 論文引 Carandini & Heeger（2012），並把自己的 differential DNP 說成式 (2) 那個典範形式的一般化。

**體裁：純理論與模型論文，沒有任何新實驗、沒有任何新資料。** 論文用到的唯一一份量測是既有的 **DoOR 資料庫**（Hallem & Carlson 2006；Münch & Galizia 2016），見 [[e-hallem-carlson-2006]]。 **本篇不是庫內第一篇這樣的來源**——[[s-jiang-2021-heterogeneous-dopamine-model]] 的頁首就寫明「本篇不產生任何實驗資料，也不使用任何實驗資料」，[[s-bennett-2021-rpe-model]] 亦為純計算。**本篇與庫內既有模型來源的差別在建模的對象**：那些模的是「學習如何改變突觸」（KC→MBON、DAN），本篇模的是「氣味如何被編碼」（轉導 → 嗅葉 → 萼），兩者在庫內沒有重疊。

### 二、模型的假設與參數

```mermaid
flowchart TD
  A["自然氣味空間<br/>語意＝(b, d) 兩個 3D 張量<br/>語法＝濃度波形 u(t)"] --> B
  B["觸角 AN：OTP 模型（式 6–8）<br/>周邊受體程序 → 活性受體 → 共受體通道<br/>再接 Connor–Stevens 尖峰產生器"] --> C
  C["嗅葉 AL：23 條平行通道<br/>Pre-LN（跨嗅小球，突觸前抑制）→ 濃度不變的語意<br/>Post-eLN／Post-iLN（單嗅小球）→ ON／OFF 時序"] --> D
  D["蕈狀體萼：PN→KC 展開<br/>KC 樹突輸入線性加總（引 Gruntman & Turner 2013）<br/>APL 時空回饋 DNP"] --> E
  E["標記式首次尖峰序列碼<br/>每顆 KC 取第一個尖峰，依序排列並標記"] --> F
  F["NWKD 距離（式 11、12、A5、A6）<br/>權重 w_i ∝ 0.95^(i−1)"]
```

**2.1 氣味空間的形式（式 6–8，圖 2）。** 論文刻意不用化學結構定義氣味空間（明說「largely intractable」，並引 del Mármol 等 2021 的受體結構與 Tran 等 2019 的 DeepNose 當作另一條路），改用**氣味與受體的交互作用**：一對三維張量 **(b, d)**，每個元素 [b]*ron* 是氣味 *o* 與受體 *r*（由第 *n* 顆表現該受體的 OSN 表現）之間的結合率，[d]*ron* 是解離率。濃度波形 *u*(*t*) 另外寫，論文明說自然氣味羽流的濃度沒有頻寬上限，是**感桿（sensillum）本身把它低通濾掉**（引 Kim 等 2011b）。

**2.2 differential DNP 的四個形式。** 式 (1) 是最簡單的動力系統 d*x*/d*t* ＝ *T*₁[*v*](1 − *x*) − β*x* − *T*₂[*v*]*x*，其中 *T*₁、*T*₂ 是因果的 Volterra 運算子；穩態為式 (2) *x*(∞) ＝ *T*₁[*v*] ∕ (β ＋ *T*₁[*v*] ＋ *T*₂[*v*])，**也就是一個除法**。把 *T*₂[*v*] 換成 *T*₃[*x*] 得到回饋版（式 3、4）。再把輸出加上上標 *i* 並讓 *T*₄ 收下全部輸出 **x**，得到時空版（式 5）——**APL 與 Pre-LN 就是用這個形式寫的**。

**2.3 觸角：三段 OTP（圖 4A、4B）。**

| 段 | 做什麼 | 式／參數 |
|---|---|---|
| 周邊受體程序 | 把氣味濃度波形低通濾波，並對濃度**梯度**加權 | 式 (6)：*v*(*t*) ＝ Re(∫*h*(*t*−*s*)*u*(*s*)d*s* ＋ γ∫*h*(*t*−*s*)d*u*(*s*))。**脈衝響應 *h*、增益 γ 的數值論文沒給：？待查** |
| 活性受體 | 結合與解離 | 式 (7)：d[x₁]*ron*/d*t* ＝ [b]*ron*·*v*(*t*)·(1 − [x₁]*ron*) − [d]*ron*·[x₁]*ron* |
| 共受體通道 | 轉導離子通道的開啟，受鈣濃度回饋閘控 | 圖 4B 的方塊圖；**沒有給方程式，也沒有給參數：？待查** |

三段之後接 **Connor–Stevens 神經元模型**當尖峰產生器（只在圖 4B 標出，正文未提名字）。整段的輸出寫成式 (8)：**([b]*ron*·*v*(*t*), [d]*ron*)**——結合率被濃度乘過，解離率沒有。**這一行就是「語意與語法相乘耦合」的全部內容。**

**2.4 嗅葉：三型局部神經元各一個 DNP。** 論文把局部神經元的連結體說成「太複雜，不能直接拿來推個別功能」（第 2.4 節原文：「The LN connectivity in the AL appears to be too complex to be used directly in revealing their individual functions」），所以改成**先假設功能、再建模**：

- **Pre-LN**：突觸前、跨全部嗅小球的抑制神經元。負責除法常態化，做出**濃度不變的 PN 反應**，論文把它詮釋成「抽出氣味語意的第一步」。
- **Post-eLN**：突觸後、單一嗅小球的興奮神經元。放大 PN 在刺激**開始（ON）**時的暫態。
- **Post-iLN**：突觸後、單一嗅小球的抑制神經元。放大 PN 在刺激**結束（OFF）**時的暫態。

**單通道版是三個平行的時間 DNP，多通道版是時空 DNP**（式 5）。論文說多通道版才做得出「跨全部通道的濃度不變 PN 族群反應」，並假設這組不變的活動對應到**親和力向量**（結合率與解離率的逐項比值）的重建。**「假設」是論文自己的用字**（「We hypothesized that this invariant PN activity corresponds to a reconstruction of the odorant semantics」），本頁照這個分寸寫。

**2.5 蕈狀體萼。** 論文給的解剖前提：PN 軸突末梢在萼裡形成大的鈕扣（bouton），鈕扣周圍的突觸合稱**微嗅小球（microglomerulus，引 Yasuyama 等 2002）**；每顆 KC 伸出數個離散的樹突爪，**每個爪通常對應一個 PN 鈕扣，平均每顆 KC 有 6 到 7 個爪**；全腦約 2,000 顆 KC 對約 50 型單嗅小球 PN，所以 PN→KC 是一個展開式轉換。APL 接收幾乎所有 PN 鈕扣與全部 KC 的輸入，並回饋給兩者。

**模型化時論文做了兩個簡化，而且都明說了**：(i) KC 的 PN 輸入**線性加總**（引 Gruntman & Turner 2013）；(ii) PN 鈕扣與 APL 之間的交互作用「可以同樣寫出來，為求簡化此處略去」。**PN→KC 的接線是怎麼產生的（隨機抽？用連結體？每顆幾個爪？）論文從頭到尾沒寫：？待查。**

**2.6 本庫整理的模型規模。** 論文沒有任何一處把模型規模寫成一張表，以下是本庫從圖上讀出來的，**與正文引述的解剖數字並列**：

| 項目 | 正文寫的（解剖） | 模型實際跑的（本庫從圖判讀） | 依據 |
|---|---|---|---|
| 嗅覺受體型別 | **24**（第 2.3 節、圖 4E 圖說，指 DoOR 資料庫） | **23** | 第 3.2 節原文「the 23 odorant receptors model we used here」；圖 5C2–C4 的 Channel Index 軸是 1–23；圖 5C6 逐一列出 23 個受體名（Or98a、Or88a、Or85f、Or85b、Or85a、Or82a、Or67c、Or67a、Or65a、Or59b、Or49b、Or47b、Or47a、Or43b、Or43a、Or35a、Or23a、Or22a、Or19a、Or10a、Or9a、Or7a、Or2a） |
| 氣味種類 | **110**（第 2.3 節、圖 4E 圖說） | **104** | 第 3.2 節「the other 103 odorants」；圖 8B 圖說「all 5,356 pairs of the 104 odorants」。**104 × 103 ∕ 2 ＝ 5,356，可驗算** |
| 嗅小球／通道 | 約 **50** | 23（同上） | 第 2.4 節 |
| KC 顆數 | 約 **2,000** | **約 1,000** | 圖 6 第一、二欄的「Rank of KC」軸刻度到 1000 為止。**論文從未說模型用了幾顆 KC** |
| 每顆 KC 的爪數 | **6 到 7** | ？待查 | 第 2.5 節，**該句沒有附任何引用** |
| 濃度 | — | **50、100、150、200 ppm** 四個定值 | 圖 6 圖說 |
| 隨機接線的實例數 | — | **？待查**（全篇沒有提） | `grep` 全文 `instantiat`、`realizat`、`repeat`、`seed`、`trial` 全部零命中 |

⚠️ **24 對 23、110 對 104 這兩組落差論文從未解釋**，被拿掉的那 1 個受體與 6 種氣味是哪些、為什麼拿掉，全篇沒有一個字（見「問題與限制」）。

**※ 推論（2026-12-11 驗收輪）：被拿掉的那個受體是 Or33b。** 依據：論文第 2.3 節把那 24 個受體明白歸給 Hallem & Carlson 2006 與 DoOR 2.0（原文 "Existing OSN recordings in the DoOR database (Hallem and Carlson 2006; Münch and Galizia 2016) contain responses of 24 odorant receptors to 110 odorants"），而 [[e-hallem-carlson-2006]] 的 24 個受體是 Or2a、Or7a、Or9a、Or10a、Or19a、Or22a、Or23a、**Or33b**、Or35a、Or43a、Or43b、Or47a、Or47b、Or49b、Or59b、Or65a、Or67a、Or67c、Or82a、Or85a、Or85b、Or85f、Or88a、Or98a；把它與圖 5C6 的 23 個名字逐一比對，**唯一缺的就是 Or33b**，其餘 23 個完全相同。**不確定範圍**：論文沒有說它用的 24 個受體就是 Hallem & Carlson 的那 24 個（DoOR 2.0 整合了多篇紀錄，理論上可以是另一組 24 個），也沒有說為什麼少一個——所以這是比對出來的，不是論文說的。

### 三、推導與模擬

#### 3.1 觸角把身分與濃度相乘（圖 2、圖 4A–B）

結論就是式 (8)。論文據此指出：**兩個不同氣味配上不同的濃度波形，可以讓同一顆 OSN 放出相同的反應**（引 Kim 等 2011a），所以「不把這兩路訊息在 OSN 族群這個層級解開，氣味就無法被辨識」。⚠️ **這句話的原文是 "without the *entangling* of the two types of information streams across the population of OSNs, odorants cannot be identified"，照字面是「不把兩路訊息纏在一起就無法辨識」，與全篇相反**（全篇其餘各處說的是 *disentangle*，例如第 2.4 節的 "the multi-channel AL circuits **disentangle** the confounded information"）。**本頁照「解開」翻譯，因為那才與上下文一致，但這是本頁的判讀，不是原文的字面**（列入單篇自身不一致第 (k) 項）。論文並明說**本模型不含 OSN 之間的側向交互作用**——近年發現同一個感桿裡的 OSN 之間有電場耦合（ephaptic coupling，引 Su 等 2012），「我們的模型目前不處理」。

#### 3.2 OSN 模型對白噪音刺激的重現（圖 4C–D）

論文拿 Kim 等（2011b）記錄過的一段白噪音濃度刺激（圖 4C，基線約 50 ppm，2–10 秒間劇烈波動，峰值約 160 ppm）餵進 OTP/BSG，把模型輸出（藍）疊在實測的 PSTH（綠）上（圖 4D），寫「accurately predicts」。

**本庫稽核：這是全篇唯一一次把模型對上量測，而論文沒有給任何擬合優度。** `grep` 全文（2026-12-11 驗收輪重跑並逐筆看過命中）：`rmse` 0 次、`goodness` 0 次、`fit` 0 次；`correlat` 13 次，全部是排序相關係數；`error` 4 次，三次是第 3.2 節的分類錯誤率（0.61%），第四次在參考文獻裡（Bennett 等 2021 的篇名 "reinforcement prediction errors"）。**一個誤差指標都沒有。**（本頁原寫「`error` 四次命中全部是分類錯誤率或『in order』」，驗收輪更正：第四次是篇名，而且沒有一次是「in order」。）本庫從圖上看到的差異：**刺激開始時模型的峰值約 118 spikes/s、實測 PSTH 約 100**，而且波動段裡模型的波峰普遍略高於實測。**圖 4C 的標題把 Stimulus 印成「Stmiulus」。**

#### 3.3 DoOR 的放電率矩陣與親和力矩陣（圖 4E–F）

圖 4E 是 DoOR 的放電率矩陣（**24 個受體 × 110 種氣味，單一濃度**），圖 4F 是由它反推的親和力矩陣——用的是 OTP/BSG 穩態轉換的逆運算（引 Lazar & Yeh 2018、2020），色階為**對數**，跨 10⁻⁴ 到 10⁻¹ 三個數量級。

**論文自己點出這一步的要害：「只有有限的紀錄可以用來分別抽出結合率與解離率。需要新的實驗來辨識氣味—受體的解離率。」** 也就是說，**親和力（比值）可以估，結合率與解離率各自是多少不行**——而式 (7)、(8) 要的是兩者各自的值。這一步怎麼補上，論文沒有交代。

本庫對 [[e-hallem-carlson-2006]] 的補充：該頁目前登記的規模（24 個受體欄 × 24 種氣味列）是 [[s-chan-2026-biased-connectivity-categorization]] 隨論文釋出的**子集**；本篇獨立給出 **24 × 110** 這個數，並歸給 DoOR 而非單篇論文。**「110 種氣味是 Hallem & Carlson 2006 自己測的，還是 DoOR 彙整後的總數」本篇沒有區分：？待查。**

#### 3.4 嗅葉：Pre-LN 做語意、Post-eLN／iLN 做時序（圖 5）

圖 5A 是兩個嗅小球的形態（DL3，OSN 青色、uPN 洋紅；VA3，OSN 淺綠、uPN 黃；跨全場的 Pre-LN 透明綠）；圖 5B 是對應的多通道電路；圖 5C1–C6 是對一段丙酮階梯濃度波形的反應。

論文的結論：**Pre-LN 那條通路負責濃度不變性，Post-eLN／Post-iLN 那兩條負責 ON／OFF 時序**，合起來「把觸角輸出端糾纏的語意與語法兩路拆開」，而 PN 的尖峰序列同時帶著「what」與「when」。論文把嗅葉的功能邏輯總結成「一台 ON-OFF 氣味物件身分還原處理器」。

**本庫從圖 5 量出論文沒有寫的一件事，而它只成立一半。**

**先把刺激量清楚。** 圖 5C1／C5 的階梯波形**不是理想階梯**——圖說明寫它是「recorded in Kim et al. (2015)」，是一段實測紀錄。本庫以縱軸 0 與 200 兩個刻度校正後逐欄量到九個平台：**3.9 → 45.5 → 111.4 → 162.9 → 214.6 → 150.8 → 95.6 → 42.2 → 8.8 ppm**（誤差約 ±2 ppm）。所以八個台階的絕對變化是 **＋42、＋66、＋52、＋52、−64、−55、−53、−33 ppm**，**不是每一階都 50 ppm**。

| | 第 1 階 | 第 2 階 | 第 3 階 | 第 4 階 |
|---|---:|---:|---:|---:|
| 升階的絕對變化（ppm） | ＋42 | ＋66 | ＋52 | ＋52 |
| 升階的相對變化（Δ*u* ∕ *u*） | **10.7** | **1.45** | **0.46** | **0.32** |
| **C2 的 ON 脈衝高度** | **最高** | 次高 | 小 | **幾乎看不見** |
| 降階的絕對變化（ppm） | −64 | −55 | −53 | −33 |
| 降階的相對變化 | **0.30** | **0.37** | **0.56** | **0.79** |
| **C3 的 OFF 凹陷深度（px）** | **21** | **29** | **57** | **46** |

- **ON 那一路成立。** C2 的四個向上脈衝單調遞減（本庫從 300 dpi 判讀，亦可目視確認），而**升階的相對變化單調遞減、絕對變化不單調**。※ 推論：ON 事件報的是相對濃度變化，不是絕對變化——這正是除法常態化該留下的指紋。論文沒有做這個換算，也沒有在任何地方這樣說。
- ⚠️ **OFF 那一路不成立，而本頁原先寫成成立。** C3 的四個向下凹陷是 21／29／**57**／46 px（本庫以深藍 59b 軌跡相對基線逐欄量測，誤差約 ±3 px；放大目視確認第三個最深）。**最深的是第三個，不是最後一個。** 降階的相對變化單調遞增（0.30→0.79）、絕對變化單調遞減（64→33），**兩者都無法解釋「第三深、第四淺」這個形狀**。所以 OFF 暫態跟什麼走，本頁無法從圖 5 判定：`？待查`。
- **本頁原先寫「八個台階每一階都是 50 ppm，兩條曲線的大小順序與相對變化完全一致」，2026-12-11 驗收輪推翻，已改寫**（記入 [[syn-changelog]] 乙類）。

另外兩件從圖上看到的事：**圖 5C1 與 C5 是同一張圖畫兩次**（兩欄各放一份當欄首）；⚠️ **圖 5A 舉的例子 VA3 嗅小球對應的受體是 Or67b，而 Or67b 不在圖 5C6 列出的 23 個通道裡**（有 Or67a、Or67c，沒有 Or67b）——用來說明解剖的那一對嗅小球，有一半不在模擬的通道集合內。

#### 3.5 蕈狀體萼：APL 回饋同時管稀疏度與濃度不變性（圖 6）

論文的四組模擬是兩個氣味（呋喃甲醛 furfural、1-丁醇 1-butanol）各跑「有 APL 回饋」與「把 APL 靜默」兩種情況（C1／C3 有、C2／C4 無），每組四個定值濃度。四個欄位依序是 KC 樹突**輸入**的排序曲線、KC 樹突**輸出**的排序曲線、首次尖峰序列、首次尖峰事件的累積曲線。

論文的讀法：第一欄（輸入）在兩種情況下都隨濃度分開——**APL 不影響輸入**；第二欄（輸出）在有 APL 時四條曲線疊在一起、在沒有 APL 時分開——**APL 把濃度依賴壓掉**；沒有 APL 時「KC 樹突輸出不再呈現稀疏，也不再能區分不同氣味」。

**本庫從第四欄量出論文沒有給的數字。** 第四欄的縱軸是首次尖峰事件的累積計數，**平台高度等於有發出第一個尖峰的 KC 數**（※ 推論：論文沒有這樣說，但每顆 KC 在這個代碼裡只貢獻一個事件）：

> ⚠️ **下表的數值是 2026-12-11 驗收輪之後重量的，與本頁初稿不同。** 初稿把 C1 的 100 ppm 記為「被蓋住量不到」、把 C3 的 150 ppm 記為「量到 140，與相鄰濃度不相容，不採用」、把 C4 的 150 ppm 記為 615、把 C2 的四條曲線記為「差距在判讀誤差內」——**四項都錯**。重量的作法是在 x ＝ 2180（平台區）逐列讀像素的 RGB，依 matplotlib 預設配色（藍 200／橘 150／綠 100／紅 50 ppm）分辨四條曲線，縱軸以各格自己的兩個刻度校正。

| 氣味 | 條件 | 50 ppm | 100 ppm | 150 ppm | 200 ppm |
|---|---|---:|---:|---:|---:|
| 呋喃甲醛 | 有 APL（C1） | 約 **145** | 約 **148** | 約 **159** | 約 **168** |
| 呋喃甲醛 | APL 靜默（C2） | \<——　四條曲線落在約 **614** 到約 **693** 之間，由低到高依序是 50／100／150／200 ppm　——> | | | |
| 1-丁醇 | 有 APL（C3） | 約 **171** | 約 **182** | 約 **187** | 約 **193** |
| 1-丁醇 | APL 靜默（C4） | 約 **488** | 約 **582** | 約 **673** | 約 **733** |

**（誤差約 ±5；C2 的四條在平台區彼此只差幾個像素，所以只給範圍與順序。）**

**三件事因此可以講清楚，而論文只給了定性的「不再稀疏」。**

1. **APL 回饋把參與排序的 KC 數壓掉約 3 到 4 倍**：呋喃甲醛由約 145–168 變成約 614–693（約 **4.2** 倍），1-丁醇由約 171–193 變成約 488–733（約 **3.4** 倍）。若模型確實是約 1,000 顆 KC（見 2.6），有 APL 時的活化比例約 **15–19%**、沒有 APL 時約 **49–73%**。**這個比例不能直接拿去和 [[s-honegger-2011-sparse-coding-population]] 的「約 5%–10%」比**：那邊量的是對氣味有顯著反應的 KC 比例，這邊是「在 15 毫秒內發出第一個尖峰」的 KC 比例，**定義不同，不開矛盾**（已登記 [[numbers]]）。
2. ⚠️ **「APL 讓輸出與濃度無關」在第四欄上只有一個氣味支持。** 1-丁醇有 APL 時四個濃度的平台從 171 到 193（相差 **13%**），沒有 APL 時從 488 到 733（相差 **50%**）——符合論文的說法。**但呋喃甲醛相反**：有 APL 時 145 到 168（相差 **16%**），沒有 APL 時 614 到 693（相差 **13%**）。**兩種條件下的濃度分散程度幾乎一樣，APL 沒有把它壓下去。** 本頁初稿只算了 1-丁醇那一組，得到「縮到約四成」這個結論，**而它在另一個氣味上不成立**。
3. **第四欄量的是「發出首次尖峰的 KC 數」，第二欄量的是「KC 樹突輸出的大小排序」，兩者是不同的量。** 論文那句「APL 讓輸出與濃度無關」講的是第二欄；上面第 2 點用的是第四欄。**本頁初稿把兩者混為一談，已分開寫**（另見限制第 13 條）。

**補充圖 S1 把同樣的比較畫滿 104 個氣味，而它顯示上面那個「約 3 到 4 倍」不是通則。** S1 每一格把同一個氣味的「有 APL」（左）與「APL 靜默」（右）並排，縱軸同樣是 Event Count。**本庫逐格看過兩頁共 104 格之後的觀察（論文沒有做這個比較，S1 的圖說只有一句話）：**

- **多數格子的縱軸上限是「有 APL」200、「APL 靜默」500**，曲線都接近各自的上限，所以倍率落在 2 到 3 倍之間——**比圖 6 那兩個氣味（呋喃甲醛約 4.2 倍、1-丁醇約 3.4 倍）小。**
- **有一批格子兩邊的上限相同，也就是 APL 幾乎沒有差別。** 例如 γ-癸內酯（g-decalactone）兩邊都是 50、δ-癸內酯（d-decalactone）兩邊都是 250、辛酸（octanoic acid）兩邊都是 250。**γ-癸內酯那一格兩邊都只有約 50 個事件**，意思是這個氣味在模型裡幾乎點不亮 KC。
- **還有一批格子裡，四條濃度曲線有一兩條平貼在很低的位置**（腐胺 putrescine、屍胺 cadaverine、庚酸 heptanoic acid 等），表示某些濃度下幾乎沒有 KC 發出第一個尖峰。

**所以「APL 把活化的 KC 數壓掉約 3 到 4 倍」這句話只對圖 6 那兩個氣味成立；跨 104 個氣味，倍率從「幾乎 1」到「3 倍以上」都有，而論文從頭到尾沒有把這個分布算出來。** ※ 本庫判讀的依據是各格的縱軸上限與曲線平台的相對高度，不是逐格像素量測（104 格 × 2 條件，誤差無法逐格控制），所以上面只寫方向與範圍，不給單一數值。

**第三與第四欄的時間軸不是同一個原點。** 第三欄是 10.0–25.0 ms，第四欄是 0–15 ms；※ 推論：第四欄的 0 對應第三欄的 10 ms，因為第四欄的曲線在 0–7.5 ms 之間上升，而第三欄的尖峰落在 10–20 ms 之間。**兩欄不能直接對讀。**

#### 3.6 排序碼與它的距離（圖 7、附錄 A）

第 *i* 個尖峰被寫成 (*t*ⁱ, *r*⁻¹(*i*))，其中 *r* 是把 KC 映到排名的函數（**論文明說假設沒有平手，所以 *r* 可逆**）。兩個排序之間的 Kemeny–Snell 距離是式 (11)，排序相關係數 τ 是式 (12)。因為「先放電的 KC 收到的是更活躍、推定更重要的 PN 輸入」，論文改用加權版（引 Plaia 等 2021），權重取 **w*ᵢ* ∝ 0.95^(*i*−1)**（式 A5 下方，經正規化），得到 **NWKD**。式 (A6) 把它換算成值域 [0, 1] 的距離：0 表示兩個排序完全相同，1 表示完全相反，**0.5 表示兩者不相關**。

⚠️ **本庫稽核：式 (10) 與式 (A2) 對「平手」的處理不同，而論文說後者只是前者「更易於最佳化的算法」。** 式 (10) 在 *t*ᵢ ＝ *t*ⱼ 時給 0；式 (A2) 只在 *i* ＝ *j* 時給 0，*t*ᵢ ≤ *t*ⱼ 一律給 1。兩者在有平手時不等價。論文在附錄裡確實說明了 *a*⁺ 與 *a*⁻ 的差別就在平手怎麼算，但沒有說式 (10) 與式 (A2) 不一致。**在「沒有平手」這個假設下兩者等價，所以這不影響本篇的結果；但引用這組公式的人要注意。**

#### 3.7 分類：104 種氣味兩兩比對（圖 8、補充圖 S2）

作法：對每一對氣味，跨全部濃度組合算 NWKD，**取最小值**當作這一對的距離。每一個氣味畫一張直方圖（圖 8A1–A4 畫了四個，補充圖 S2 畫滿 104 個），圖上有三條線：

- **藍線**＝同一個氣味自己在不同濃度之間的**最大** NWKD。比它更近的氣味就分不開。
- **紅線**＝全部氣味的藍線取最大值，當成**全域門檻**。
- **紫線**＝該氣味對其他全部氣味的 NWKD **中位數**。

論文報告的結果：丙酮只有 **2-丁酮**落在藍線左邊分不開（圖 8A1 的黑箭頭），論文說那是因為兩者在這 23 個受體上的親和力輪廓幾乎相同，並推測「等 50 個受體的完整譜系拿得到時，這個例外可能會消失」。全部 104 個氣味合計，**10,712 次距離計算中有 65 次落在全域門檻左邊，錯誤率 0.61%**（本庫驗算：65 ∕ 10712 ＝ 0.6068%，四捨五入相符；10,712 ＝ 104 × 103）。圖 8B 把 5,356 對的距離畫成一張直方圖，有 APL 的分布明顯右移。

**本庫從圖 8 量到的四個量，論文一個都沒印出來：**

| 氣味（面板） | 中位數（有 APL） | 中位數（無 APL） | 藍線（有 APL） | 藍線（無 APL） |
|---|---|---|---|---|
| 丙酮（A1） | 0.39 | 0.29 | 0.018 | 0.011 |
| 辛酸（A2） | 0.44 | 0.34 | ≈0.000 | ≈0.000 |
| 丁酸乙酯（A3） | 0.31 | 0.21 | 0.023 | 0.020 |
| 1-丁醇（A4） | 0.39 | 0.31 | 0.033 | 與紅線重疊，量不到 |

> 本庫以 300 dpi 整頁渲染逐像素量測，橫軸以 0.0 與 0.7 兩個刻度校正（每 0.1 ＝ 173.6 像素），誤差約 ±0.005。全域門檻（紅線）量到**有 APL 約 0.036、無 APL 約 0.028**——兩者位置不同，所以紅線確實是各自條件下算出來的。

**由這張表得到三件事：**

1. **APL 把不同氣味之間的中位距離拉高 0.08 到 0.11**，四個面板方向一致。這支持論文「APL 降低不同氣味排序碼之間的相關性」這個主張。
2. **但四個中位數（0.31–0.44）都還明顯低於 0.5**，所以論文說的「closer to 0.5」在這四個例子裡是「靠近了一點」，不是「達到不相關」。
3. **本篇最沒有被說出口的結果在藍線上：有 APL 時，同一個氣味跨濃度的最大距離沒有變小**（丙酮 0.018 對 0.011、丁酸乙酯 0.023 對 0.020、辛酸兩者都約 0）。**也就是說 APL 並沒有讓同一個氣味的不同濃度更靠攏。** ⚠️ **這個方向在四格裡只有兩格量得出差距，而其中一格的差距小於判讀誤差**：丙酮 0.018 對 0.011（差 0.007，略大於 ±0.005）、丁酸乙酯 0.023 對 0.020（差 0.003，**在誤差之內**）；辛酸兩者都約 0.000；1-丁醇無 APL 那條與紅線重疊量不到。**所以可以穩穩說出口的是「APL 沒有把藍線往左推」；「反而更大」只有丙酮一格撐得住。** 分類之所以變好，靠的是分子（不同氣味拉開）而不是分母（同一氣味收緊）。**這和第 3.5 節「APL 讓 KC 輸出與濃度無關」是兩件事**：樹突輸出的大小變得與濃度無關，不等於排序變得與濃度無關。

### 四、討論

**論文的五個主張，逐條評價。**

1. **「早期嗅覺系統不只是把氣味訊息轉送到記憶中樞的前端；嗅覺智能在前三個階段就已經在運作。」** 這是全篇的收尾句，也是最弱的一個。**它建立在一個定義上**——論文自己把「讓氣味世界變得可理解」定義成智能，再證明模型的前三階段做了這件事。**這是定義的後果，不是模擬的結果。**
2. **「語意與語法是兩種資訊，在 OSN 上相乘耦合、在 AL 與 MB Calyx 被拆開。」** 相乘耦合這一半有堅實的形式依據（式 7、8），而且和庫內的實驗圖像相容。被拆開這一半是**模型的行為**，依賴 Pre-LN 與 Post-LN 的功能假設，而那組假設論文明說是「postulate」（第 2.4 節：「our first step is to postulate the overall functionality of the different classes of LNs」）。
3. **「首次尖峰序列碼是 MB Calyx 輸出端氣味語意表徵的有力候選。」** 論文的用字是 "suggests...is a strong candidate"，分寸拿捏得住。支持它的證據就是 0.61% 這一個數字。
4. **「排序碼比二元碼更能區分氣味，因為同一組活化 KC 可以有不同排序。」** **這一條是論述，不是結果。** 論文沒有跑過二元碼的對照（`grep` 全文 `binary` 僅一次命中，就是這句話本身），所以兩者的錯誤率差多少、在什麼條件下排序才真的帶來額外訊息，全篇沒有答案。被拿來對照的 [[s-bennett-2021-rpe-model]] 與 [[s-gkanias-2022-incentive-circuit]] 做的是學習與記憶動力學，不是氣味分類，**兩者的二元 KC 層是為了別的目的設的**——這個對照本身就不太對等。
5. **「這套代碼可以通用到不同的果蠅，即使 PN 與 KC 之間的連線是隨機的、而且每隻不同。」** **這一句話有兩個問題。** 第一，它需要跑多個隨機接線實例才算驗證，而本篇只跑了一套（見「問題與限制」第 6 條）。第二，「PN→KC 是隨機的」這個前提在本篇沒有任何引用支持——**本篇的參考文獻裡沒有 Caron 等 2013**（`grep` 全文 `caron` 零命中），而那正是這個說法的經典出處。庫內這件事還是未裁決的爭議：[[s-caron-2013-random-convergence]] 主張隨機、[[s-chan-2026-biased-connectivity-categorization]] 主張有系統偏誤（[[syn-contradictions]] 1.28）。**本篇把其中一邊當成既定前提，但沒有提出新證據，所以不改變那條矛盾的狀態。**

**論文自己開出的問題清單（討論節末段）全部關於氣味混合物**：混合物在什麼條件下被當成一個新氣味、什麼條件下可以拆回成分（引 Howard & Gottfried 2014、Bandyopadhyay & Sachse 2023、Durrieu 等 2020）；受體層對混合物的結合比純氣味複雜得多（引 Rospars 等 2008、Singh 等 2019、Reddy 等 2018）；多個氣味物件同時出現時的「雞尾酒會問題」；以及一個氣味什麼時候會被混合物蓋過去。

### 五、問題與限制

**本節共 14 條**（2026-12-11 逐一數過）。**第 1 至 9 條是論文自陳或可由原文直接指出的，第 10 至 14 條是本頁稽核出來、論文自己沒有處理的。**

1. **沒有任何新資料、沒有任何新實驗。** Data Availability 欄明寫沒有產生或分析資料集。全篇唯一的量測是 DoOR（他人的）與圖 4D 那一條 PSTH（他人的，引 Kim 等 2011b）。
2. **唯一一次模型對量測的比較沒有給誤差指標。** 第 3.2 節已詳述。
3. **結合率與解離率無法各自估出來，論文自陳。** 第 2.3 節末：「only a limited number of recordings are currently available for individually extracting both the binding and dissociation rates. New experiments for identifying the odorant-receptor dissociation rates are in order.」**而式 (7) 需要兩者各自的值。**
4. **模型不含 OSN 之間的電場耦合（ephaptic coupling），論文自陳**（第 2.3 節，引 Su 等 2012）；討論節又把它列為重要的未解問題（引 Wu 等 2022、Pannunzi & Nowotny 2021）。
5. **PN 鈕扣與 APL 之間的交互作用被略去，論文自陳**（第 2.5 節「We omit them here for simplicity」）。所以模型裡的 APL 只對 KC 回饋，不對 PN 鈕扣回饋——而同一節的解剖描述說 APL「接收幾乎所有 PN 鈕扣的輸入，也回饋給它們」。
6. **PN→KC 的接線規則完全沒有交代，而論文的通用性主張建立在它上面。** 幾個爪、怎麼抽、抽幾次，全篇都沒有；`grep` 全文 `instantiat`、`realizat`、`repeat`、`seed`、`trial` 零命中。**只跑一套隨機接線，就無法支持「可以套用到不同果蠅」。**
7. **全篇沒有任何統計檢定。** `grep` 全文 `significan`、`p =`、`p <`、`t-test`、`ANOVA` 全部零命中。對確定性的模擬這本來不是問題，**但第 6 條那個隨機因素本來就需要分布而不是單一樣本。**
8. **模型規模與正文引述的解剖數字對不上，而且沒有解釋。** 24 對 23 個受體、110 對 104 種氣味、約 2,000 對約 1,000 顆 KC（見 2.6 的表）。
9. **大量參數沒有給值。** 周邊受體程序的脈衝響應 *h* 與梯度增益 γ、共受體通道的鈣回饋、Connor–Stevens 模型的參數、突觸權重、KC 的閾值——**論文沒有方法節，也沒有參數表，補充資料裡只有兩張圖。**
10. ⚠️ **（本庫稽核，論文沒有處理）Data Availability 的宣告與第 2.3 節互相牴觸。** 「本研究期間沒有產生或分析任何資料集」，而圖 4E 是 DoOR 的放電率矩陣、圖 4F 是由它反推的親和力矩陣、第 3 節全部 104 種氣味的反應都從這份矩陣來。**這不只是措辭問題**：讀者因此無法知道用的是 DoOR 的哪一個版本、哪一次下載、做過什麼前處理，而 24 對 23、110 對 104 這兩組落差正好出在這一層。
11. **（本庫稽核）本篇唯一的量化結果沒有對照組。** 0.61% 這個錯誤率只在「有 APL」這個條件下報告；「沒有 APL」那一組的對應數字論文沒有算，而圖 8 的材料足夠算出來。**少了它，「APL 讓分類變好」只有方向、沒有大小。**
12. **（本庫稽核）「65 次」這個數目和距離度量的對稱性對不起來。** NWKD 的定義（式 A5、A6）對 A、B 兩個氣味是對稱的，而「跨全部濃度取最小值」也不破壞對稱性；10,712 ＝ 104 × 103 是**有序**配對數，所以每一對會被數兩次，低於門檻的次數應該是偶數。**65 是奇數。** ※ 推論：要嘛補充圖 S2 的 104 格不是每格都有 103 個距離，要嘛有一對剛好落在門檻上而被不對稱地處理，要嘛這個數字有誤。**本庫無法從已取得的材料判斷是哪一種：？待查。**
13. **（本庫稽核）第 3.5 節與第 3.7 節在「APL 做了什麼」上指向不同的東西，而論文把它們當成同一件事。** 第 3.5 節證明的是 KC 樹突**輸出的大小**變得與濃度無關；第 3.7 節的藍線顯示**排序**在有 APL 時跨濃度**沒有變穩**（見 3.7 的三；四格裡只有丙酮那一格的差距大於判讀誤差，其餘三格是「一樣」或「量不到」）。**兩者可以同時為真**（大小收斂但次序沒有跟著收斂），但論文從未分開討論，而整套分類是建立在次序而不是大小上。
14. **（本庫稽核）兩種條件下參與排序的 KC 數差了約 3 到 4 倍，而 NWKD 的正規化依賴這個數。** 式 (12) 的分母是 *m*(*m* − 1)，*m* 是參與排序的 KC 數；由 3.5 節的量測，有 APL 時 *m* 約 145–193、沒有 APL 時約 488–733。**圖 8 把兩種條件的距離畫在同一個橫軸上比較，而這兩組距離是在不同大小的排序集合上算出來的。** 論文沒有討論這兩組數值是否可比。**這一條是本頁稽核出來、論文自己沒有處理的問題。**

**單篇自身不一致：共 12 項**（均已就地標 ⚠️，不需裁決——沒有兩個來源要選；索引見 [[syn-contradictions]] 第二節）。

| | 不一致 | 在哪 |
|---|---|---|
| (a) | 嗅覺受體型別 **24 對 23** | 第 2.3 節與圖 4E 圖說寫 24，第 3.2 節原文與圖 5C2–C6 是 23 |
| (b) | 氣味種類 **110 對 104** | 第 2.3 節與圖 4E 圖說寫 110，第 3.2 節與圖 8B 圖說是 104 |
| (c) | KC 顆數 **約 2,000 對約 1,000** | 第 2.5 節寫約 2,000，圖 6 的「Rank of KC」軸刻度到 1000 |
| (d) | **Data Availability 說沒有分析任何資料集**，而圖 4E、4F 與全部 104 種氣味的反應都建立在 DoOR 的放電率矩陣上 | PDF 第 16 頁 vs 第 2.3 節 |
| (e) | **式 (10) 與式 (A2) 對「平手」的處理不等價**，而論文說後者只是前者「更易於最佳化的算法」 | 第 3.6 節與附錄 A。**在論文「假設沒有平手」的前提下兩者等價，所以不影響本篇結果** |
| (f) | **圖 3 與圖 5B 對 Pre-LN 的輸入來源畫得不一樣**：圖 3 的箭頭從 PN 的輸出分支下來，圖 5B 的對應連線標「OSN-to-PreLN Synapse」 | 圖 3 vs 圖 5B。**這一項改變電路的意義**（回饋抑制 vs 前饋抑制） |
| (g) | **圖 6 第四欄的圖說寫「Cumulative inter-spike interval」（一段時間），縱軸印「Event Count」（一個數目）** | 圖 6。本庫依縱軸判讀 |
| (h) | **正文與圖說對圖 8 的 A2、A4 指派相反**（正文寫 A2 是 1-butanol、A4 是辛酸，圖說相反），**而圖面各格自印的標題站在圖說這一邊** | 第 3.2 節 vs 圖 8 圖說與圖面 |
| (i) | **圖 1 把受體索引寫成 *r* ＝ 1,…,*M***，而圖 2 與正文一律寫 *r* ＝ 1,…,*R*；同一個張量畫兩次用了兩個符號 | 圖 1 左下角 |
| (j) | **七處排印錯誤**（2026-12-11 驗收輪逐處數過）：摘要把 *Antennal Lobe* 寫成「Antenna Lobe」、第 1 節把 *domain* 寫成「doamin」、第 2.3 節把 *Maxillary Palps* 寫成「Maxillary Pulps」（同一篇另外兩處拼對）、**圖 3 與圖 6B 各有一個方塊寫「KC Dendrtite」**（兩張圖裡同一張的另一個方塊都拼對）、圖 4C 的標題寫「Stmiulus」、圖 6 圖說把 200 ppm 寫成「200pm」 | 各如左欄 |
| (k) | **第 3.1 節寫 "without the entangling of the two types of information streams across the population of OSNs, odorants cannot be identified"**，而全篇其餘各處（含第 2.4 節「the multi-channel AL circuits **disentangle** the confounded information」）說的是**解開**才能辨識。照字面讀，這句話的意思和全篇相反 | 第 3.1 節。**本頁第 192 行照「解開」翻譯**，因為那才與上下文及全篇論證一致；但這是本頁的判讀，不是原文的字面 |
| (l) | **第 3.2 節同一段內，「有 APL」一下子在上一下子在下**：先寫 "On top of each panel (**with APL**) we can see that…"，四句之後寫 "The rank distances produced by the circuit **with APL feedback present** (shown in the histogram at the **bottom** of each panel A1-A4 in Fig. 8)" | 第 3.2 節。**圖面與圖說都站在「上＝有 APL」這一邊**（圖 8 每一格右上角印 "With APL"、右下角印 "Without APL"），所以錯的是後一句 |

**另有一項不列入上表，因為它是「同一批資料的兩種數法」而不是矛盾**：錯誤率用 **10,712 ＝ 104 × 103**（有序配對），圖 8B 的直方圖用 **5,356 ＝ 104 × 103 ∕ 2**（無序配對）。論文沒有說明為何兩處用不同的分母。

### 六、未來

**論文自陳的方向。** 全部集中在氣味混合物：混合物何時被當成單一物件、何時可拆解；多個氣味物件同時出現時怎麼分離（論文稱之為嗅覺的雞尾酒會問題，引 Lazar 等 2024）；以及這些問題如何回到「更深入地建模混合物的語意與語法空間，以及更高階神經氈裡操作 ON-OFF 語意資訊的回饋迴路」。論文另外點名一個方向：**首次尖峰序列碼在形成聯結記憶時扮演什麼角色，需要進一步刻畫**（引 [[s-handler-2019-dopamine-receptor-timing]]，理由是時間是濃度波形的內在變數、而時間在聯結學習中是關鍵）。

**本庫關注的後續。** 本篇留下的開口，庫內最可能接手的有三處。第一，**稀疏度那一條**：本篇在模型裡把 APL 關掉會讓活化的 KC 數變成約 3 到 4 倍，而 [[s-chen-2026-sleep-sk-pattern-separation]] 量到睡眠剝奪會讓 APL 的後超極化加深、KC 的族群稀疏度從 0.938 掉到 0.902——**一個是模型裡的開關，一個是實驗裡的旋鈕，兩者還沒有人放在一起看**。第二，**排序這一條在庫內完全沒有第二筆**：要檢驗本篇的核心主張，需要同時記錄多顆 KC 的尖峰時刻並比較跨濃度的排名，而庫內量過 KC 族群反應的 [[s-honegger-2011-sparse-coding-population]]（鈣造影，時間解析度不足以定序）與 [[s-hige-2015-heterosynaptic-plasticity]]（單顆膜片鉗）都做不到這件事。第三，**接線那一條**：本篇把「PN→KC 隨機」當成前提，而 [[s-chan-2026-biased-connectivity-categorization]] 主張有系統偏誤——**把偏誤接線換進本篇的模型再跑一次，就是一個現成的實驗**，而且它會直接回答「排序碼的穩定性有多依賴接線的統計」。

**尚未被回答的。** 第一，**模型到底用了幾顆 KC、怎麼接的**——這是本頁標為 ？待查 的最大一項，沒有它，3.5 節的比例全部只能寫成相對值。第二，**沒有 APL 的那一組錯誤率是多少**；材料齊全，論文沒算。第三，**DoOR 的 110 種氣味裡，哪 6 種被拿掉、為什麼**。第四，**「65」這個奇數怎麼來的**（限制第 12 條）。

---

## 圖

> **本篇為 CC BY-NC-ND 4.0（禁止改作），所以八張主圖一律整張原樣重製**——不裁分格、不改色、不加標註。要講某一格時在文字裡指名（例如「圖 8A1」）。**圖上的數值一律是本庫從 300 dpi 整頁渲染判讀的**，各處標明誤差。補充圖 S1、S2 本庫已取得並看過，但依同一條授權**不另行重製**，只在文字裡引述。

![Figure 1：早期嗅覺系統的氣味處理路徑（上）與結構路徑（下）](../../assets/lazar2026-fig1.jpg)

<small>圖片出處：Lazar AA & Zhou Y. *Biological Cybernetics* 120(5–6):39 (2026)，Figure 1。© 2026 the Author(s)，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC13616012](https://pmc.ncbi.nlm.nih.gov/articles/PMC13616012/)。</small>

> **原圖說（Fig. 1）：** (top) Odorant processing pathways of the Early Olfactory System of the fruit fly. (bottom) Structural pathways of the Early Olfactory System of the fruit fly. Only the right hand side of the EOS is shown

**圖說中譯：**（上）果蠅早期嗅覺系統的氣味處理路徑。（下）果蠅早期嗅覺系統的結構路徑。圖中只畫出早期嗅覺系統的右半邊。

**解讀：**

- **上排四格把「氣味空間」當成一個和腦區並列的處理階段畫出來，這是本篇的論證起點。** 第一格是一叢番茄與薄荷（標著「成熟番茄」「未熟番茄」「薄荷」），不是裝飾——論文主張氣味世界由可辨識的「氣味物件」組成，而那三個標籤就是三個物件。**沒有這一格，第 2.1 節把氣味空間寫成一對張量這件事會顯得是純數學選擇。**
- **下排的方塊圖洩漏了模型的實際規模，而正文沒說。** 觸角那一段畫出 4 個受體型、嗅葉畫出 4 條通道（Channel 1–4），蕈狀體那一段畫出 α′β′、αβ、γ 三組葉與一顆紅色 APL。**4 是示意，實際是 23（見專業文 2.6）**；但圖上明確畫出「一個受體型 → 一條通道」這個一對一關係，而這正是模型把嗅葉當成平行通道的依據。
- ⚠️ **左下角的張量圖把受體索引寫成 *r* ＝ 1, …, *M*，而圖 2 與正文寫 *r* ＝ 1, …, *R*。** 同一個張量畫了兩次，用了兩個不同的符號指同一個範圍。本頁其餘各處一律用正文的 *R*。
- **這張圖畫的是「只有右半邊」，而全篇沒有任何一處處理兩側。** 本庫註記：庫內 [[s-zimmerman-2026-larval-mb-laterality]] 的主題正是兩側蕈狀體之間的整合，而本篇模型連第二側都沒有。這不是錯，是範圍。

![Figure 2：純氣味空間的建模](../../assets/lazar2026-fig2.jpg)

<small>圖片出處：Lazar AA & Zhou Y. *Biological Cybernetics* 120(5–6):39 (2026)，Figure 2。© 2026 the Author(s)，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC13616012](https://pmc.ncbi.nlm.nih.gov/articles/PMC13616012/)。</small>

> **原圖說（Fig. 2）：** Modeling the space of pure odorants

**圖說中譯：** 純氣味空間的建模。

**解讀：**

- **這是全篇最短的圖說（五個字），而圖本身是全篇最核心的定義。** 圖上畫的是一個三元組 (**b**, **d**, **u**(*t*))：兩個三維張量（軸為受體 *r*、氣味 *o*、該受體型底下的第 *n* 顆 OSN）加上一組濃度波形。**要讀懂式 (7)、(8) 的下標 *ron*，只能靠這張圖**——正文沒有把三個軸列成清單。
- **右邊那欄四條濃度波形示範了「語法」可以長什麼樣**：方波、白噪音、平直、以及一個上升後緩降的斜坡。**白噪音那一條就是圖 4C 的刺激**，所以這張圖同時是後面兩張圖的圖例。
- **圖上沒有畫出任何數值刻度**，所以 *b* 與 *d* 的量級、以及兩者的比值（親和力）跨幾個數量級，要到圖 4F 的對數色階才看得到。**兩張圖沒有放在一起，是本篇版面上最可惜的一處。**

![Figure 3：氣味編碼機（OEM）的架構示意](../../assets/lazar2026-fig3.jpg)

<small>圖片出處：Lazar AA & Zhou Y. *Biological Cybernetics* 120(5–6):39 (2026)，Figure 3。© 2026 the Author(s)，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC13616012](https://pmc.ncbi.nlm.nih.gov/articles/PMC13616012/)。</small>

> **原圖說（Fig. 3）：** Schematic of the Odorant Encoding Machine (OEM) modeling the early olfactory system of the fruit fly

**圖說中譯：** 建模果蠅早期嗅覺系統的氣味編碼機（OEM）架構示意。

**解讀：**

- ⚠️ **本頁最重要的一條圖面稽核：這張圖與圖 5B 對 Pre-LN 的輸入來源畫得不一樣。** 在這張圖裡，兩條箭頭從 **PN 的輸出**分支下來進入 Pre-LN，Pre-LN 再以 T 形抑制符號壓住兩個嗅小球的 OSN 軸突末梢；在圖 5B 裡，Pre-LN 的輸入明確標成 **OSN-to-PreLN Synapse**（訊號 *I*₁^OL、*I_R*^OL，源頭是 OSN 軸突末梢的輸出 [NT]^OP），完全不經過 PN。**兩張圖對同一條迴路給了相反的拓樸**：一個是「PN 回饋」，另一個是「OSN 前饋」。這不是細節——它決定除法的分母是由 PN 的活動還是 OSN 的活動構成，而第 2.4 節的正文兩種都提到過（「Some LNs receive feedforward inputs from OSNs and feedback inputs from PNs」），沒有說模型選了哪一種。式 (5) 的 *T*₄ 只寫「收下全部輸出」，也定不了向。
- **兩個嗅小球的內部畫法是鏡像的，容易讀成兩種不同的電路。** Glomerulus 1 的 Post-eLN 與 Post-iLN 畫在 OSN 軸突末梢**上方**、箭頭往下進 PN；Glomerulus N 的畫在**下方**、箭頭往上進 PN。拓樸相同，只是為了版面對稱而翻轉。
- ⚠️ **圖上有一個排印錯誤：右下方的方塊寫成「KC Dendrtite」**（正確是 KC Dendrite），同一張圖右上方的對應方塊拼寫正確。**同一個錯在圖 6B 原樣重現一次**（圖 6B 上方的方塊是 KC Dendrite、下方的是 KC Dendrtite），兩張圖的這一塊顯然是同一份草稿。
- **萼那一段只畫出兩顆 KC 與一顆 APL，而 APL 對兩顆 KC 都是 T 形抑制、兩顆 KC 都回饋給 APL。** 這是式 (5) 那個「*T*₄ 收下全部輸出」在圖上的樣子，也是全篇唯一一處把 APL 的雙向連結畫清楚的地方。**PN 鈕扣與 APL 之間的連結沒有畫**，與第 2.5 節自陳的簡化一致。

![Figure 4：嗅覺轉導的分子機制、OSN 模型的驗證，與 DoOR 的放電率與親和力矩陣](../../assets/lazar2026-fig4.jpg)

<small>圖片出處：Lazar AA & Zhou Y. *Biological Cybernetics* 120(5–6):39 (2026)，Figure 4。© 2026 the Author(s)，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC13616012](https://pmc.ncbi.nlm.nih.gov/articles/PMC13616012/)。</small>

> **原圖說（Fig. 4）：** **A** The molecular machinery of odorant transduction. A cartoon of a sensillum that houses OSN cilia. Odorant molecules enter through the sensillum pores into sensillum lymph, to be transported to the membrane of OSN dendrites by odorant binding proteins (OBPs) (Larter et al. 2016). The binding of odorant molecules to ORs starts a transduction cascade that opens ion channels located on the OSN cilia. The transduction current then induces the OSNs to generate action potentials. Adapted from Brito et al. (2016). **B** Schematic diagram of the Olfactory Transduction Process for a set 𝒪 of odorant mixture components, *o* ∈ 𝒪 pure odorant. **C** White noise stimulus waveform (Kim et al. 2011b). **D** OSN model (blue, Lazar and Yeh (2018, 2020)) and recorded output (green, Kim et al. (2011b)). **E** Spike rate matrix from the DoOR database containing 24 odorant receptors and 110 odorants. Each column represents an odorant, and each row represents an OSN receptor type. **F** Each entry of the affinity matrix is estimated from each entry of the spike rate matrix using the inverse of the empirically determined OTP/BSG transformation in steady-state (Lazar and Yeh 2018, 2020). Note the log-scale color map for the affinity

**圖說中譯：** **A** 氣味轉導的分子機制。一個容納 OSN 纖毛的感桿示意圖。氣味分子由感桿孔進入感桿淋巴液，再由氣味結合蛋白（OBP）運送到 OSN 樹突的細胞膜（引 Larter 等 2016）。氣味分子與嗅覺受體結合後啟動轉導級聯，打開位於 OSN 纖毛上的離子通道。轉導電流接著誘發 OSN 產生動作電位。改編自 Brito 等（2016）。**B** 對一組氣味混合物成分 𝒪 的嗅覺轉導過程示意圖，*o* ∈ 𝒪 為純氣味。**C** 白噪音刺激波形（引 Kim 等 2011b）。**D** OSN 模型（藍，引 Lazar & Yeh 2018、2020）與記錄到的輸出（綠，引 Kim 等 2011b）。**E** 來自 DoOR 資料庫的放電率矩陣，含 24 個嗅覺受體與 110 種氣味。每一欄代表一種氣味，每一列代表一種 OSN 受體型。**F** 親和力矩陣的每一個元素，由放電率矩陣的對應元素經「以實測決定的 OTP/BSG 穩態轉換」的逆運算估得（引 Lazar & Yeh 2018、2020）。注意親和力使用對數色階。

**解讀：**

- **D 格是全篇唯一一次把模型對上量測，而正文的評語是「accurately predicts」、圖上與正文都沒有任何誤差數字。** 本庫從圖上看到的差異：刺激開始的那個峰，模型（藍）約 **118 spikes/s**、實測（綠）約 **100**；在 2–10 秒的白噪音段裡，模型的波峰系統性地略高於實測，波谷則大致重合。**所以模型偏向高估暫態。** 誤差約 ±3 spikes/s。
- **E 格的縱軸是 24 列、橫軸是 110 欄，而全篇後面用的是 23 × 104。** 縱軸刻度印到 20、矩陣延伸到約 23（即索引 0–23 共 24 列），橫軸刻度印到 100、矩陣延伸到約 109。**被拿掉的 1 個受體與 6 種氣味是哪些，論文沒有說。**
- **E 與 F 的色階一個是線性（0–300 spikes/sec）、一個是對數（10⁻⁴ 到 10⁻¹），而兩張圖並排。** 視覺上 F 看起來比 E「更空」，但那是對數尺度的效果：F 的藍色底代表親和力在 10⁻⁴ 附近，和 10⁻¹ 的紅點差**三個數量級**。**把兩張圖當成同一種「稀疏度」來比較會讀錯。**
- ⚠️ **C 格的標題把 Stimulus 印成「Stmiulus」。**
- **B 格裡的尖峰產生器標成「Connor-Stevens Neuron Model」，而正文從頭到尾只寫 "biophysical spike generator (BSG)"，一次都沒有提這個名字。** 要知道本篇的 OSN 輸出端用的是哪一個神經元模型，只能看這張圖。

![Figure 5：嗅葉的多通道電路模型與它對丙酮階梯濃度的反應](../../assets/lazar2026-fig5.jpg)

<small>圖片出處：Lazar AA & Zhou Y. *Biological Cybernetics* 120(5–6):39 (2026)，Figure 5。© 2026 the Author(s)，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC13616012](https://pmc.ncbi.nlm.nih.gov/articles/PMC13616012/)。</small>

> **原圖說（Fig. 5）：** **A** Morphology of a small number of neurons in the AL of the fruit fly brain and **B** a multi-channel AL circuit model. Two glomeruli are shown: DL3 glomerulus with OSNs in cyan and uPN in magenta, VA3 glomerulus with OSNs in light green and uPN in yellow. Synapses are shown in light pink. A Pre-LN is shown in transparent green across the AL. The multi-channel AL circuit model has the same color code for each block. (bottom) an evaluation of the input/output relationship of the AL circuit model. **C1, C5** Acetone staircase odorant concentration waveform recorded in Kim et al. (2015). **C2** Post-eLN to PN synaptic currents. Different hues of red indicate strengths of synaptic current, with strongest due to the Post-eLN receiving input from the Or59b OSN indicated in dark red. **C3** Post-iLN to PN synaptic currents. Different hues of blue indicate strengths of synaptic current, with strongest due to the Post-iLN receiving input from the Or59b OSN indicated in dark blue. **C4** OSN Axon-Terminal to PN synaptic current shown as a heatmap. Different hues of grey indicate strengths of synaptic current. Refer to the colorbar for scale. **C6** Multi-channel PN PSTH, with synaptic current of ON/OFF pathways along Or59b/DM4 channel shown as red and blue arrows, respectively. Figure adapted from Lazar et al. (2023)

**圖說中譯：** **A** 果蠅腦嗅葉中少數幾顆神經元的形態；**B** 多通道嗅葉電路模型。圖中畫出兩個嗅小球：DL3 嗅小球的 OSN 為青色、單嗅小球投射神經元（uPN）為洋紅色；VA3 嗅小球的 OSN 為淺綠色、uPN 為黃色。突觸以淺粉紅色表示。一條跨越整個嗅葉的 Pre-LN 以半透明綠色表示。多通道嗅葉電路模型中每個方塊使用同一套配色。（下）嗅葉電路模型輸入／輸出關係的評估。**C1、C5** 丙酮的階梯狀氣味濃度波形，記錄自 Kim 等（2015）。**C2** Post-eLN 到 PN 的突觸電流。不同深淺的紅色代表突觸電流的強弱，最強的那一條（深紅）來自接收 Or59b OSN 輸入的 Post-eLN。**C3** Post-iLN 到 PN 的突觸電流。不同深淺的藍色代表突觸電流的強弱，最強的那一條（深藍）來自接收 Or59b OSN 輸入的 Post-iLN。**C4** OSN 軸突末梢到 PN 的突觸電流，以熱圖表示。不同深淺的灰色代表突觸電流的強弱，尺度見色條。**C6** 多通道 PN 的尖峰時間直方圖（PSTH），Or59b/DM4 通道上 ON／OFF 路徑的突觸電流分別以紅色與藍色箭頭標出。本圖改編自 Lazar 等（2023）。

**解讀：**

- **C2 說了一件論文沒有寫的事：ON 那一路報的是相對變化，不是絕對變化。** C1／C5 的階梯**不是理想階梯**（圖說明寫它是 Kim et al. 2015 的實測紀錄），本庫量到的九個平台是 3.9／45.5／111.4／162.9／214.6／150.8／95.6／42.2／8.8 ppm，八個台階的絕對變化是 ＋42／＋66／＋52／＋52／−64／−55／−53／−33 ppm。**C2 的四個 ON 脈衝單調遞減，而升階的相對變化（10.7／1.45／0.46／0.32）也單調遞減、絕對變化不單調。** ※ 推論：論文沒有做這個換算。**這是除法常態化該留下的指紋。**
- ⚠️ **C3 的 OFF 那一路對不上，而本頁原先寫成對得上。** 四個向下凹陷是 **21／29／57／46 px**（本庫逐欄量測，±3 px；放大目視確認）——**第三個最深，不是最後一個**。降階的相對變化單調遞增（0.30→0.79）、絕對變化單調遞減（64→33），**兩者都解釋不了這個形狀**：`？待查`。（原寫「C1／C5 每一階都是 50 ppm、C3 一階比一階深」，2026-12-11 驗收輪推翻，記入 [[syn-changelog]] 乙類。）
- **C6 的縱軸逐一列出 23 個受體名，這是全篇唯一能查出模型通道集合的地方。** 由上而下是 Or98a、Or88a、Or85f、Or85b、Or85a、Or82a、Or67c、Or67a、Or65a、Or59b、Or49b、Or47b、Or47a、Or43b、Or43a、Or35a、Or23a、Or22a、Or19a、Or10a、Or9a、Or7a、Or2a。**A 格用來說明解剖的 VA3 嗅小球，其受體是 Or67b（見正文第 2.4 節），而 Or67b 不在這 23 條通道裡**——示意用的那一對嗅小球有一半沒有進模擬。
- **C6 顯示丙酮只明顯驅動四條通道**：Or59b 最強（深到接近色條上限 140 Hz），另外 Or85f／Or85b 一帶、Or22a 與 Or9a 有微弱反應，其餘近乎全白。**稀疏不是從蕈狀體才開始的**，在 PN 這一層已經很稀疏了——而論文沒有把這件事講出來。
- **C1 與 C5 是同一張圖重複兩次**（各放在左右兩欄的欄首當對照基準），不是兩次不同的量測。
- **C2–C4 的縱軸寫「Channel Index」、刻度 1 到 23，而 C6 的縱軸直接寫受體名。** 同一張圖的四個格子用兩套座標指同一件事，對讀時要自己換算（59b 在 C2–C4 被單獨標出，位置約在中間）。

![Figure 6：蕈狀體萼電路對兩種純氣味的反應，比較有無 APL 回饋](../../assets/lazar2026-fig6.jpg)

<small>圖片出處：Lazar AA & Zhou Y. *Biological Cybernetics* 120(5–6):39 (2026)，Figure 6。© 2026 the Author(s)，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC13616012](https://pmc.ncbi.nlm.nih.gov/articles/PMC13616012/)。</small>

> **原圖說（Fig. 6）：** **A** Schematic morphology of a small subset of neurons in the MB Calyx. (red) APL, (turquoise) KCs, (other colors) PNs. **B** Schematic diagram of the MB Calyx circuit with spatio-temporal APL feedback. **C1–C4** Response in the MB Calyx circuit to different pure odorants. (C1) Furfural, (C2) Furfural with APL feedback silenced, (C3) 1-Butanol, (C4) 1-Butanol with APL feedback silenced. For each pure odorant, 4 different constant concentrations are included: 200ppm, 150ppm, 100ppm and 50 ppm. **(1st column)** Ranking of KC dendritic inputs. **(2nd column)** Ranking of KC dendritic outputs. **(3rd column)** Odorant semantics encoded in the time domain across the population of KCs. The first spikes of each of the active KCs in response to each odorant are collected onto a single row for each of the odorant concentration amplitude values. **(4th column)** Cumulative inter-spike interval of the first spike sequence

**圖說中譯：** **A** 蕈狀體萼中一小群神經元的形態示意。（紅）APL，（青綠）KC，（其他顏色）PN。**B** 帶時空 APL 回饋的蕈狀體萼電路示意圖。**C1–C4** 蕈狀體萼電路對不同純氣味的反應。(C1) 呋喃甲醛；(C2) 呋喃甲醛、APL 回饋被靜默；(C3) 1-丁醇；(C4) 1-丁醇、APL 回饋被靜默。每一種純氣味都包含四個不同的定值濃度：200 ppm、150 ppm、100 ppm 與 50 ppm。**（第一欄）** KC 樹突輸入的排序。**（第二欄）** KC 樹突輸出的排序。**（第三欄）** 跨 KC 族群、在時域中編碼的氣味語意。每一個濃度各自把全部活躍 KC 的第一個尖峰收集到一列上。**（第四欄）** 首次尖峰序列的累積尖峰間隔。

**解讀：**

- ⚠️ **第四欄的圖說與縱軸標籤互相牴觸。** 圖說寫「Cumulative inter-spike interval（累積的尖峰間隔）」，那是一段時間；縱軸印的是「Event Count（事件計數）」，那是一個數目，橫軸才是時間。**依圖面，這是一條累積計數曲線**，※ 推論：平台高度等於有發出第一個尖峰的 KC 數。
- **本庫從第四欄量到的平台值（誤差約 ±5，2026-12-11 驗收輪後重量）：呋喃甲醛有 APL 約 145／148／159／168（50／100／150／200 ppm）、APL 靜默約 614–693；1-丁醇有 APL 約 171／182／187／193、APL 靜默約 488／582／673／733（皆為 50／100／150／200 ppm，單調遞增）。** **所以 APL 把參與排序的 KC 數壓掉約 3 到 4 倍**，而論文只寫「no longer exhibits sparseness」。
- **第一欄在 C1 與 C2 幾乎完全相同，在 C3 與 C4 也是——這本身就是一個對照。** APL 回饋只作用在輸出端（第二欄），輸入端不受影響，所以兩種條件的差別確實來自 APL 而不是別的地方。**論文沒有把這一點當成對照講出來，但它是全圖最有說服力的地方。**
- **第一欄的曲線有兩個明顯的台階，把 KC 分成三群，而台階的位置隨氣味而不同**：呋喃甲醛（C1、C2）約在第 **150** 名與第 **620** 名處，1-丁醇（C3、C4）約在第 **75** 名與第 **490** 名處。**同一個氣味在有／無 APL 兩種條件下台階位置相同**（第一欄本來就不受 APL 影響）。※ 推論：這對應到一顆 KC 的 6–7 個爪裡有幾個落在被該氣味活化的通道上，所以氣味活化的通道數不同、台階就落在不同的位置；論文沒有解釋這些台階。
- **「Rank of KC」橫軸只到 1000，而正文寫萼裡約有 2,000 顆 KC。** 模型用了幾顆 KC，論文從頭到尾沒說（見專業文 2.6）。
- **第三欄與第四欄的時間軸原點不同**（10.0–25.0 ms 對 0–15 ms），不能直接對讀。※ 推論：第四欄的 0 對應第三欄的 10 ms。

![Figure 7：以標記式首次尖峰序列碼判定記憶命中或未命中](../../assets/lazar2026-fig7.jpg)

<small>圖片出處：Lazar AA & Zhou Y. *Biological Cybernetics* 120(5–6):39 (2026)，Figure 7。© 2026 the Author(s)，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC13616012](https://pmc.ncbi.nlm.nih.gov/articles/PMC13616012/)。</small>

> **原圖說（Fig. 7）：** **A** top: The marked first spike sequence code of the odorant that has already been previously stored (associated) at 100ppm concentration. bottom: The marked first spike sequence code of the same odorant at 200pm should, in spite of the concentration difference, result in a low distance measure between the two spike sequence codes, leading to a memory hit. **B** top: Same as top of (A). bottom: A different odorant will result in a greater distance measure to the stored odorant semantics, signaling that the odorant presented has not been stored

**圖說中譯：** **A** 上：已經先前被儲存（被聯結）的那個氣味在 100 ppm 濃度下的標記式首次尖峰序列碼。下：同一個氣味在 200 ppm 下的標記式首次尖峰序列碼；儘管濃度不同，兩個尖峰序列碼之間的距離度量應該很小，因而造成一次記憶命中。**B** 上：與 (A) 的上半相同。下：一個不同的氣味與已儲存的氣味語意之間會得到較大的距離度量，表示所呈現的氣味並未被儲存過。

**解讀：**

- **這張圖是概念示意，不是模擬結果**——圖上沒有任何座標軸刻度、沒有數值，尖峰的位置是畫出來的。**它的功能是定義「記憶命中」這個判準：NWKD < δ 就算命中。** 而 **δ 在這張圖上只是一個符號，全篇沒有給它一個數值**；第 3.7 節用的是「同一氣味跨濃度的最大距離」（圖 8 的藍線）與「全部氣味的藍線取最大」（紅線）兩個經驗量當門檻。
- ⚠️ **圖說把 200ppm 印成「200pm」。**
- **A 與 B 的上半是同一張圖（圖說明說「Same as top of (A)」），唯一的差別在下半。** 所以這張圖真正要讀的只有兩件事：同一氣味換濃度（A 下）與換成另一個氣味（B 下），**而 A 下與 A 上的尖峰位置看起來幾乎相同、B 下與 B 上明顯不同**——這就是全篇主張的視覺版本。
- **圖上的 KC 標籤是 KC 1 到 KC N，每一條橫線一顆 KC。** 注意**這是把序列碼攤回「每顆 KC 一列」的畫法**，而第 3 節實際比較的是把這些尖峰壓到一列上之後的**排名**。兩種畫法在圖 6 第三欄已經出現過一次（那裡是壓到一列），**這張圖換回了每顆一列，論文沒有說明為什麼換**。

![Figure 8：APL 回饋如何改變標記式首次尖峰序列碼之間的距離](../../assets/lazar2026-fig8.jpg)

<small>圖片出處：Lazar AA & Zhou Y. *Biological Cybernetics* 120(5–6):39 (2026)，Figure 8。© 2026 the Author(s)，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC13616012](https://pmc.ncbi.nlm.nih.gov/articles/PMC13616012/)。</small>

> **原圖說（Fig. 8）：** Role of APL feedback in shaping distances between the marked first spike sequence codes. **(A1)** Histograms of distances between the marked first spike sequence code of acetone and the other 103 odorants. The y-axis is in the unit of counts of the number of odorants. Blue vertical line indicates the maximum distance between marked first spike sequence codes responding to acetone at different concentration levels. (Top) KC responses of a MB Calyx model with APL feedback. (Bottom) KC responses of a MB Calyx model without APL feedback. Red vertical line indicates the maximum value of all blue lines across all odorants, including those in A2-A4 and in the Supplementary Figure S2. Purple lines indicate the median value of the NWKD between the odorant and all other odorants. **(A2-A4)** Same as A1 but for octanoic acid, ethyl butyrate and 1-butanol, respectively. **(B)** Histogram of distance measures between the marked first spike sequence codes of all pairs of odorants. Distances calculated from KC responses (blue) of a MB Calyx model with APL feedback and (orange) without APL feedback

**圖說中譯：** APL 回饋在塑造標記式首次尖峰序列碼之間距離上的角色。**(A1)** 丙酮的標記式首次尖峰序列碼與其他 103 種氣味之間距離的直方圖。縱軸的單位是氣味的個數。藍色垂直線表示丙酮在不同濃度下的標記式首次尖峰序列碼之間的最大距離。（上）帶 APL 回饋的蕈狀體萼模型的 KC 反應。（下）不帶 APL 回饋的蕈狀體萼模型的 KC 反應。紅色垂直線表示跨全部氣味（包含 A2–A4 與補充圖 S2 中的那些）所有藍線的最大值。紫色線表示該氣味與其他全部氣味之間 NWKD 的中位數。**(A2–A4)** 與 A1 相同，但分別為辛酸、丁酸乙酯與 1-丁醇。**(B)** 全部氣味配對之間、標記式首次尖峰序列碼距離度量的直方圖。距離分別由帶 APL 回饋（藍）與不帶 APL 回饋（橘）的蕈狀體萼模型 KC 反應算出。

**解讀：**

- ⚠️ **正文與圖說對 A2 與 A4 的指派相反，而圖面站在圖說這一邊。** 正文第 3.2 節寫「A histogram is also shown for 1-butanol (Fig. 8(A2)), ethyl butyrate (Fig. 8(A3)) and octanoic acid (Fig. 8(A4))」；圖說寫 A2–A4 依序是 octanoic acid、ethyl butyrate、1-butanol；**而圖上每一格的標題分別印著 acetone、octanoic acid、ethyl butyrate、1-butanol**。所以是**正文把 A2 與 A4 寫反了**。本頁一律照圖面。
- **本庫量到的四個中位數（紫線）與八條藍線**（像素量測，以橫軸 0.0 與 0.7 校正，誤差約 ±0.005）：丙酮 0.39／0.29（有／無 APL），藍線 0.018／0.011；辛酸 0.44／0.34，藍線兩者都約 0.000；丁酸乙酯 0.31／0.21，藍線 0.023／0.020；1-丁醇 0.39／0.31，藍線 0.033／與紅線重疊量不到。**紅線（全域門檻）有 APL 約 0.036、無 APL 約 0.028。**
- **這組數字顯示 APL 改善分類的機制，和第 3.5 節證明的那一件事不是同一件。** 中位數一致上升 0.08–0.11（不同氣味被拉開，**四格方向一致、幅度遠大於判讀誤差**），**而藍線沒有跟著往左移**（同一氣味跨濃度的排序沒有變穩）。**論文只講了前者。** ⚠️ **這個方向在四格裡只有兩格量得出差距，而其中一格的差距小於判讀誤差**：丙酮 0.018 對 0.011（差 0.007，略大於 ±0.005）、丁酸乙酯 0.023 對 0.020（差 0.003，**在誤差之內**）；辛酸兩者都約 0.000；1-丁醇無 APL 那條與紅線重疊量不到。**所以可以穩穩說出口的是「APL 沒有把藍線往左推」；「反而更大」只有丙酮一格撐得住。**
- **四個中位數都在 0.31–0.44 之間，離 0.5 還有距離。** 論文寫「closer to 0.5, a value that indicates no rank correlation」——方向對，但**沒有一個氣味達到不相關**。
- ⚠️ **正文在同一段裡把「有 APL」一下子放在上、一下子放在下。** 第 3.2 節先寫 "On top of each panel (**with APL**) we can see that…"，四句之後寫 "The rank distances produced by the circuit **with APL feedback present** (shown in the histogram at the **bottom** of each panel A1-A4 in Fig. 8) are closer to 0.5"。**圖面站在前一句這一邊**：每一格的右上角印 "With APL"（藍）、右下角印 "Without APL"（橘），圖說也寫「（上）帶 APL 回饋……（下）不帶 APL 回饋」。所以錯的是後一句，本頁一律照圖面。**單篇自身不一致（不需裁決），已列入上表第 (l) 項。**
- **A1 上方的黑箭頭指向藍線左邊唯一的那一根柱子（高度 1）**，就是正文說的 2-丁酮。**這是全篇唯一被點名的分類失敗案例，而它在圖上只有一個像素寬。**
- **B 格的兩條分布不只是平移。** 有 APL（藍）的分布右端在約 0.58 處陡然截斷，沒有 APL（橘）的拖到約 0.67；左端 0.0–0.1 這一段兩條都有質量，但橘色明顯較高：本庫在 0.02、0.04、0.06、0.08 四處像素量測，藍色約 3、15、18、26 計數，橘色約 9、38、55、44（以縱軸 0 與 100 刻度校正）。**所以 APL 是把「太近」那一端壓低、把「太遠」那一端截斷，而不是讓「太近」消失**，而論文只描述了整體右移。
- **A4 上方那一格的縱軸刻度「10」與下方格的「0」在版面上疊在一起**，是排版瑕疵，不影響讀數。

---

## 相關

- 主題：[[t-stereotypy-to-individualization]]（本篇把「PN→KC 隨機、每隻不同」當成前提，卻宣稱代碼可通用）
- 概念：[[c-divisive-normalization]]（本篇全部的處理器都是它的一個變形）、[[c-sparse-coding]]、[[c-population-sparseness]]、[[c-connectome-model]]、[[c-odor-generalization]]
- 實體：[[e-apl-neuron]]（本篇的主角）、[[e-kenyon-cell]]、[[e-projection-neuron]]、[[e-hallem-carlson-2006]]、[[e-mushroom-body]]、[[e-accessory-calyx]]
- 來源：[[s-bennett-2021-rpe-model]] 與 [[s-gkanias-2022-incentive-circuit]]（本篇點名的二元碼對照組）、[[s-chan-2026-biased-connectivity-categorization]]（庫內另一篇在模型裡用除法常態化的來源；接線的統計與本篇的前提相反）、[[s-caron-2013-random-convergence]]（「PN→KC 隨機」的原始出處，本篇未引用）、[[s-chen-2026-sleep-sk-pattern-separation]]（APL 與稀疏度的實驗那一半）、[[s-honegger-2011-sparse-coding-population]]（KC 活化比例的原始量測，定義與本篇不同）、[[s-handler-2019-dopamine-receptor-timing]]（本篇在討論節引用，當作「時間在聯結學習中是關鍵」的依據）
- 綜述：[[syn-contradictions]]、[[syn-changelog]]
- 數字：[[numbers]] — 本篇貢獻了模型規模、分類錯誤率、以及八張主圖的判讀值
- 待開頁面：`c-glomerulus`（嗅小球；本篇以「一個嗅小球一條通道」建模，加上 [[s-caron-2013-random-convergence]] 與 [[s-chan-2026-biased-connectivity-categorization]]，**已達開頁門檻，排入下一次門檻回查**）、`e-door-database`（DoOR 氣味反應資料庫；**本篇是庫內第一篇使用它的來源**，第二篇出現就過門檻）、`c-microglomerulus`（微嗅小球；本篇只是提到，加上 [[s-caron-2013-random-convergence]] 仍然是兩篇「提到」、零篇「使用」，**未過門檻**）、`c-primacy-code`（以排序為代碼）、`c-ephaptic-coupling`（感桿內 OSN 之間的電場耦合）、`e-connor-stevens-model`、`e-volterra-operator`、`c-kemeny-snell-distance`

## 出處

Lazar AA, Zhou Y. Elements of olfactory intelligence in *Drosophila*. *Biological Cybernetics* 120(5–6): 39 (2026). https://doi.org/10.1007/s00422-026-01065-1 ；PMID 42799802；PMC13616012。

本篇為 CC BY-NC-ND 4.0 開放取用（© 2026 the Author(s)），**禁止改作**：圖片可整張原樣重製與散布，但不得裁切、改色或衍生。本頁八張主圖皆為整張原樣重製，逐圖標明出處與授權。全文可至 https://pmc.ncbi.nlm.nih.gov/articles/PMC13616012/ 免費閱讀。
