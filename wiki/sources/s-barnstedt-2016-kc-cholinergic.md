---
title: "Memory-Relevant Mushroom Body Output Synapses Are Cholinergic"
citation: "Neuron 89(6), 1237–1247 (2016). doi: 10.1016/j.neuron.2016.02.015 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC4819445/)"
created: 2026-12-06
updated: 2026-12-06
tags: [source, active, mb-learning]
confidence: high
---
<!-- 本機 PDF：papers/2016-Memory-Relevant%20Mushroom%20Body%20Output%20Synapses%20Are%20Cholinergic.pdf -->

# Memory-Relevant Mushroom Body Output Synapses Are Cholinergic

**與記憶有關的蕈狀體輸出突觸是膽鹼性的**

| 項目 | 內容 |
|---|---|
| **出處** | Neuron 89(6), 1237–1247 (2016). doi: 10.1016/j.neuron.2016.02.015 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC4819445/) |
| 日期 | 收稿 2015-07-22、修訂 2016-01-04、接受 2016-01-27、線上 2016-03-03、刊期 2016-03-16（PDF 第 9 頁 Received／Revised／Accepted／Published 四行）。收稿到接受約 6 個月 |
| 通訊作者 | **兩位**：David Owald（david.owald@charite.de）與 Scott Waddell（scott.waddell@cncb.ox.ac.uk）。PDF 只有英文名 |
| 作者 | 共 8 人：Oliver Barnstedt、**David Owald**、**Johannes Felsenberg**、Ruth Brain、John-Paul Moszynski、Clifford B. Talbot、**Paola N. Perrat**、**Scott Waddell**。**沒有共同第一作者標示。** 與本庫有關的人很多：Waddell 是 [[s-owald-2015-mbon-activity-behavior]]、[[s-perisse-2016-feedforward-inhibition-toggle]]、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-burke-2012-octopamine-dopamine-reward]] 的通訊作者；Owald 是 [[s-owald-2015-mbon-activity-behavior]] 的第一作者、也是 [[s-pribbenow-2022-postsynaptic-plasticity]] 的通訊作者；Barnstedt 與 Felsenberg 都出現在 [[s-felsenberg-2017-re-evaluation]] 與 [[s-felsenberg-2018-memory-extinction]]；Perrat 提供本篇引用的微陣列資料 |
| 機構 | 三處：1 牛津大學神經迴路與行為中心（Centre for Neural Circuits and Behaviour, Tinsley Building, Mansfield Road, Oxford）；2 麻州大學醫學院神經生物學系（Worcester, MA）；3 Owald 的現址為柏林夏里特醫學院神經生理學研究所 |
| 資料庫 | **無。** 沒有釋出資料集、沒有公開程式碼。影像分析用的是自寫的 MATLAB 腳本（未釋出） |
| 補充資料 | **五張補充圖（S1–S5）與兩段影片（Movie S1、Movie S2）**（PDF 第 9 頁 Supplemental Information 一節逐字：「five figures and two movies」）。**本庫全部未取得**，凡引到 S1–S5 之處本頁只能轉述正文，並逐處標明 |
| 編輯／審查 | *Neuron* 不採具名審查，PDF 未附編輯姓名或審查報告 |

> 與本庫有關的人：**本篇是庫內 Waddell 實驗室系列的第三篇**（另兩篇是 [[s-owald-2015-mbon-activity-behavior]] 與 [[s-perisse-2016-feedforward-inhibition-toggle]]），而且三篇共用同一套 M4/6 驅動品系與同一套行為程序。引用本篇與那兩篇的數字時，要記得它們不是獨立樣本。
>
> **本篇為 Creative Commons Attribution-NonCommercial-NoDerivatives（CC BY-NC-ND 4.0）開放取用**（PDF 首頁逐字：This is an open access article under the CC BY-NC-ND license）。**禁止改作，所以本頁的六張圖一律整張原樣重製**——不裁分格、不改色、不加標註；要講某一格就在正文指名（例如「圖 5C」）。每張圖下方標明出處與授權。本庫依規定只給全文連結、不放 PDF。

---

## 為什麼重要

**本庫大部分頁面都建立在同一句話上：「學習就是多巴胺調校 Kenyon 細胞（Kenyon cell, KC）送往蕈狀體輸出神經元（mushroom body output neuron, MBON）的突觸。」2016 年以前，這句話裡有一個空格沒有填：那個突觸到底放的是什麼快速傳遞物質。** 當時已經知道多巴胺神經元支配哪些區室（[[s-aso-2014-mb-architecture]]）、知道 MBON 活化會推動靠近或走開（[[s-aso-2014-mbon-valence]]、[[s-owald-2015-mbon-activity-behavior]]）、也剛剛有人直接量到配對氣味與多巴胺之後 KC→MBON 的傳遞變弱（[[s-hige-2015-heterosynaptic-plasticity]]）。可是「變弱」的到底是哪一種化學訊號的傳遞，沒有人測過。

**而且當時的教科書答案是「不是乙醯膽鹼」。** 1986–1995 年的三項免疫組織化學研究（Buchner et al. 1986；Gorczyca & Hall 1987；Yasuyama et al. 1995b）都得到「蕈狀體不表現乙醯膽鹼合成酵素 ChAT」的結論，另有研究在部分 KC 上染到麩胺酸、天門冬胺酸或牛磺酸（Sinakevitch et al. 2001；Strausfeld et al. 2003）。昆蟲腦多半是膽鹼性的，蕈狀體被當成例外。本篇要做的就是推翻這個例外——而推翻的依據之一，是本實驗室自己做的蕈狀體基因微陣列（Perrat et al. 2013）顯示 ChAT 與囊泡乙醯膽鹼轉運蛋白（vesicular ACh transporter, VAChT）的訊號並沒有比腦的其他部分低。

**對本庫而言，這一篇是好幾頁的「出處」而不是「參考」。** [[e-nachr]] 整頁談 nAChR 次單元在蕈狀體迴路裡的角色，而本篇是庫內第一篇把次單元逐一降低、同時量生理與行為的來源；[[c-neurotransmitter-prediction]] 整頁談連結體用神經網路猜傳遞物質，而本篇是那些猜測在 KC 身上的實測對照；[[s-pribbenow-2022-postsynaptic-plasticity]] 把「KC→MBON 是膽鹼性、MBON 需要 nAChR」當成前提，用的就是本篇。**收錄之前，本庫有 7 頁共 35 處提到它，其中多處把它的結論當已知在用，卻沒有一頁查過原文。** [[syn-contradictions]] 1.24 更是明寫「若 Barnstedt 2016 在單獨操弄 M6 上有翻盤的證據，這一條就不是過度簡化，而是本庫漏讀」——本次收錄就是為了把那個待查補掉（答案見下面第五節第 11 條）。

---

## 論文摘要（原文與中譯）

> **SUMMARY.** Memories are stored in the fan-out fan-in neural architectures of the mammalian cerebellum and hippocampus and the insect mushroom bodies. However, whereas key plasticity occurs at glutamatergic synapses in mammals, the neurochemistry of the memory-storing mushroom body Kenyon cell output synapses is unknown. Here we demonstrate a role for acetylcholine (ACh) in *Drosophila*. Kenyon cells express the ACh-processing proteins ChAT and VAChT, and reducing their expression impairs learned olfactory-driven behavior. Local ACh application, or direct Kenyon cell activation, evokes activity in mushroom body output neurons (MBONs). MBON activation depends on VAChT expression in Kenyon cells and is blocked by ACh receptor antagonism. Furthermore, reducing nicotinic ACh receptor subunit expression in MBONs compromises odor-evoked activation and redirects odor-driven behavior. Lastly, peptidergic corelease enhances ACh-evoked responses in MBONs, suggesting an interaction between the fast- and slow-acting transmitters. Therefore, olfactory memories in *Drosophila* are likely stored as plasticity of cholinergic synapses.

**中譯**（本節為忠實翻譯，非自撰內容）：

記憶儲存在哺乳類小腦與海馬、以及昆蟲蕈狀體的「先發散再匯聚」神經架構裡。然而，哺乳類的關鍵可塑性發生在麩胺酸性突觸上，而儲存記憶的蕈狀體 Kenyon 細胞輸出突觸的神經化學性質則仍不清楚。我們在此證明乙醯膽鹼（ACh）在果蠅身上扮演的角色。Kenyon 細胞表現處理乙醯膽鹼的蛋白 ChAT 與 VAChT，降低它們的表現會損及習得的氣味驅動行為。在局部施加乙醯膽鹼、或直接活化 Kenyon 細胞，都會在蕈狀體輸出神經元（MBON）引發活動。MBON 的活化取決於 Kenyon 細胞裡的 VAChT 表現，並且會被乙醯膽鹼受體拮抗所阻斷。此外，降低 MBON 上菸鹼型乙醯膽鹼受體次單元的表現，會損及氣味誘發的活化，並改變氣味驅動行為的方向。最後，胜肽的共同釋放會增強乙醯膽鹼引發的反應，顯示快作用與慢作用傳遞物質之間有交互作用。因此，果蠅的氣味記憶很可能是以膽鹼性突觸的可塑性形式儲存的。

> **Highlights 原文四條：** (1) Mushroom body Kenyon cell function requires ChAT and VAChT expression；(2) Kenyon cell-released acetylcholine drives mushroom body output neurons；(3) Blocking nicotinic receptors impairs mushroom body output neuron activation；(4) Acetylcholine interacts with coreleased neuropeptide。

---

## 科普文

**想像一間工廠，所有的產線最後都接到同一條輸送帶。你知道產線在哪裡、知道輸送帶通到哪裡、甚至知道有人會在某些接點上動手腳讓貨流變多或變少——但你從來沒打開箱子看過裡面裝的是什麼。** 這就是 2016 年以前果蠅記憶研究的處境。果蠅腦裡有一個叫蕈狀體（mushroom body, MB）的構造，每半邊腦約有 2,000 顆 Kenyon 細胞（Kenyon cell, KC）。一個氣味進來，只會點亮其中一小撮；這一小撮就是「這個氣味」的代號。這些細胞的軸突全部匯進少數幾十顆輸出神經元（mushroom body output neuron, MBON），而 MBON 推動的是「靠近」或「走開」。學習發生時，懲罰或獎賞由多巴胺神經元送進來，調整 KC 與 MBON 之間那一個接點的強弱——這個接點就是突觸（synapse），也就是上面說的那個箱子。

**箱子裡該裝的東西叫神經傳遞物質（neurotransmitter），是神經細胞之間互相講話用的化學物質。** 快作用的傳遞物質一放出來，對面的細胞幾毫秒內就有反應。哺乳類的小腦與海馬，同樣是這種「先發散再匯聚」的結構，用的是麩胺酸（glutamate）。果蠅的蕈狀體用什麼？1980 到 1990 年代有三組人用抗體去染果蠅腦，結論是蕈狀體**不**含製造乙醯膽鹼（acetylcholine, ACh）的酵素，而昆蟲腦其他地方大多含。於是蕈狀體被當成一個化學上的例外，另有人在部分 KC 上染到麩胺酸、天門冬胺酸或牛磺酸，但誰也沒證明那些是用來講話的，而不只是細胞裡的代謝產物。

**本篇的第一步，是回頭質疑那個「染不到」。** 作者先引用自己實驗室的基因表現資料：把蕈狀體的細胞挑出來測基因表現量，ChAT（製造乙醯膽鹼的酵素）與 VAChT（把乙醯膽鹼裝進囊泡的搬運蛋白）的量並沒有比腦的其他部分低。於是他們重做抗體染色，而且加了一個前人沒做的控制：另外養一批果蠅，用 RNA 干擾（RNAi，一種把指定基因的產量壓低的遺傳工具）專門把 KC 裡的 ChAT 或 VAChT 壓下去，再看訊號會不會跟著變弱。結果訊號確實變弱了（圖 1A、1B）。**染得到，而且是真的；前人說染不到，是因為蕈狀體的訊號比周圍低，不是因為沒有。** 更重要的是，這批 ChAT 或 VAChT 被壓低的果蠅，電擊氣味學習的成績也跟著變差（圖 1C）。

**第二步是直接問 MBON：你吃哪一道菜？** 作者把果蠅腦取出來放在顯微鏡下（這叫離體腦標本），用一根很細的玻璃吸管靠到 MBON 的樹突旁邊，一次噴一種候選的化學物質上去，同時用一種遇到鈣離子就會發亮的螢光蛋白（GCaMP）看 MBON 有沒有被活化。六種候選物質裡，只有乙醯膽鹼引起反應（圖 2D）。接著他們把乙醯膽鹼換成菸鹼（nicotine）——那是只認得其中一類受體（菸鹼型）的藥；MBON 大反應。再換成蕈毒鹼（muscarine）——那是認得另一類受體（蕈毒鹼型）的藥；完全沒反應（圖 2F、2G）。最後拿三種會堵住菸鹼型受體的拮抗劑去泡腦，乙醯膽鹼就再也引不起反應。**所以 MBON 身上接收 KC 訊息的，是菸鹼型乙醯膽鹼受體（nicotinic acetylcholine receptor, nAChR）。**

**第三步要解決一個會讓前面全部白做的疑問：噴上去的乙醯膽鹼，會不會是先活化了別的細胞，再由別的細胞去活化 MBON？** 作者做了幾件事：加河豚毒素（1 µM TTX，擋住神經細胞放電）、把浴液裡的鎂離子調高（讓突觸傳遞變差）、在吸管裡加紅色染料看藥擴散到哪裡、把吸管移到離 MBON 比較遠的地方噴。結論是反應就是在噴到的地方產生的。接著他們改用光：在 KC 裡裝上一種照紅光就會放電的通道蛋白（CsChrimson），直接點亮 KC，再看 MBON 的鈣訊號——有反應，而且加了菸鹼型拮抗劑之後反應消失（圖 4A–4C），換成只加溶劑則不會（圖 4D–4F）。**最乾淨的一步在最後：把 KC 裡的 VAChT 壓低，再點亮 KC，MBON 的反應少掉一半以上（圖 4G–4J）。** 這是遺傳證據——不靠藥，直接動 KC 裝填乙醯膽鹼的能力。

**第四步把箭頭反過來指向行為。** 果蠅的 nAChR 由好幾種次單元（subunit）組合而成，五個次單元圍成一個通道。作者在 MBON 裡逐一把 Dα1、Dα3、Dα4、Dα5、Dα6 五個次單元壓低，先量活果蠅聞到氣味時 MBON 的反應：對氣味 MCH，除了 Dα3 以外的其他四個都讓反應變小；換成另一個氣味 OCT，只有 Dα4 與 Dα6 還達到顯著（圖 5A、5B）。再測行為：沒受過訓練的果蠅本來會躲開氣味 MCH，但壓低那四個次單元之後，**牠們變成往氣味走**（圖 5C）。方向整個翻過來。這對應了同一實驗室先前的發現——把這群 MBON 的輸出關掉，天真果蠅的躲避也會翻成趨近。

**最後一步是一個加碼。** 一部分 KC 除了乙醯膽鹼，還會放出一種叫 sNPF 的神經胜肽（neuropeptide，作用慢、持續久的訊號分子）。作者把乙醯膽鹼和 sNPF 一起噴，MBON 的反應比只噴乙醯膽鹼加溶劑大（圖 6）。**要注意的是，sNPF 自己單獨噴上去是沒有反應的（圖 2D 那一格）；它不是另一種「講話」的物質，而是把乙醯膽鹼講的話放大。** 作者對這一點用的詞是「a likely facilitating interaction」——一個很可能的促進作用，不是已經證實的機制。

**讀這一篇最容易誤讀的一點，是把「KC 的傳遞物質是乙醯膽鹼」讀成「KC 只放乙醯膽鹼」。** 作者自己在討論裡把這條線留得很開：鈣成像看不到細微的或抑制性的效果，所以不能排除某些 KC 還放別的東西；蕈狀體細胞確實表現一個身分不明的囊泡轉運蛋白；牛磺酸的染色專一地落在 αβ 核心那一群 KC 上。**這一篇證明的是「乙醯膽鹼是 KC 的一個主要傳遞物質」，不是「乙醯膽鹼是 KC 的唯一傳遞物質」。** 兩句話的差別，在後來任何一篇要談 KC 共同釋放的論文裡都會變成關鍵。

---

## 專業文

### 一、概述

**主要問題：果蠅 Kenyon 細胞送往 MBON 的快作用神經傳遞物質是什麼，MBON 用哪一類受體接收它。**

**為什麼重要：** 學習相關的可塑性發生在 KC→MBON 這一個接點上，而「可塑性」的物理意義取決於那裡用的是什麼傳遞物質、什麼受體。哺乳類小腦與海馬的同型架構用麩胺酸，可塑性因此牽涉 NMDA 型受體與突觸後鈣流入；若果蠅用的是乙醯膽鹼與菸鹼型受體，則突觸後鈣流入的來源不同，可塑性規則也可能不同——本篇在討論裡把這一點挑明。

**發表當時的領域現狀（2015–2016）：** MBON 的全套解剖與行為價值剛被 Aso 等人畫完（Aso et al. 2014a、2014b；本庫 [[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]：2,000 顆 KC 匯聚到 21 型 MBON，MBON 把葉切成 15 個區室）。同一實驗室剛報告嫌惡與食慾學習把 KC→MBON 的驅動往相反方向推（Owald et al. 2015；本庫 [[s-owald-2015-mbon-activity-behavior]]）。Hige 等人剛用全細胞記錄直接量到配對之後 KC→MBON 的突觸壓抑，而且不需要 MBON 去極化（Hige et al. 2015；本庫 [[s-hige-2015-heterosynaptic-plasticity]]）。**在這個座標上，本篇補的不是一個新現象，而是一個一直被跳過的化學身分。** 當時的反方證據有三項：三篇 1986–1995 年的免疫組織化學說蕈狀體不表現 ChAT；囊泡麩胺酸轉運蛋白在果蠅腦廣泛表現卻明顯不在蕈狀體（Daniels et al. 2008）；部分 KC 可被麩胺酸、天門冬胺酸或牛磺酸抗體標到（Schäfer et al. 1988；Sinakevitch et al. 2001；Strausfeld et al. 2003）。本篇對後兩項的回應是「免疫染色分不出那是傳遞物質還是代謝物」，對第一項的回應是重做染色並加上 RNAi 對照。

### 二、方法

```mermaid
flowchart TD
  A["果蠅<br/>方法節宣告野生型對照為 Canton-S，<br/>但六張主圖的對照全是雜合遺傳對照<br/>GAL4／LexA 驅動；光遺傳前餵 1 mM 視黃醛 1–3 天"] --> B
  B["四套互相獨立的量測"] --> C1
  B --> C2
  B --> C3
  B --> C4
  C1["① 免疫組織化學<br/>anti-ChAT 1:100、anti-VAChT 1:1000<br/>初級抗體孵 2 天＋次級抗體 2 天<br/>Leica SP5；比較組用同一組雷射與增益"]
  C2["② 離體腦寬場鈣成像<br/>1–7 日齡；玻璃吸管口徑約 3 µm<br/>picospritzer III 壓力噴藥<br/>40×／NA 0.8 水鏡、Andor Zyla sCMOS<br/>33.3 Hz、512×512、16 bit"]
  C3["③ 離體腦雙光子＋光遺傳<br/>910 nm、140 fs、80 MHz 激發<br/>630 nm LED 0.85 mW/mm²<br/>40 Hz×10 ms×200 ms<br/>256×256、5.92 Hz"]
  C4["④ 活果蠅行為與活體雙光子<br/>T 迷宮 3 分鐘嫌惡記憶<br/>天真氣味二選一<br/>3–8 日齡頭固定、5 s 氣味脈衝"]
```

**溶液與藥。** 候選傳遞物質、致效劑與拮抗劑（sNPF 除外）都配在成蟲血淋巴樣鹽液（AHLS：2 mM CaCl₂、5 mM KCl、8.2 mM MgCl₂、108 mM NaCl、4 mM NaHCO₃、1 mM NaH₂PO₄、10 mM 蔗糖、5 mM 海藻糖），**方法節寫的濃度是 100 mM**；sNPF 由 PolyPeptide 合成（純度 > 95%）、溶於 DMSO。每一管噴出的溶液都另外加 5 µM 德州紅葡聚醣（Texas red dextran）以監看擴散。離體腦寬場成像的鹽液 pH 7.5、滲透壓 265 mOsm；雙光子那一套用的是另一種通碳合氣（95% O₂、5% CO₂）的緩衝液（103 mM NaCl、3 mM KCl、5 mM N-Tris、10 mM 海藻糖、10 mM 葡萄糖、7 mM 蔗糖、26 mM NaHCO₃、1 mM NaH₂PO₄、1.5 mM CaCl₂、4 mM MgCl₂，275 mOsm、pH 7.3），解剖在無鈣緩衝液中進行。

**讀數定義。** ΔF/F₀ 的 F₀ 為刺激前 1 秒到刺激當下的平均螢光；峰值取觸發訊號之後 3 秒內的最大值。活體氣味實驗的 F₀ 改為氣味前 2 秒的平均，峰值取氣味開始後 1–2 秒之間的最大值。**每次實驗結束都施加 500 mM KCl 以確認細胞還有反應能力**——**正文與方法節裡寫出來的陽性對照程序只有這一個**；補充圖 S1–S5 本庫未取得，不能排除其中另有對照。活體成像「可能的話，左右兩半腦分開評估並各算一個 n」。

**沖洗實驗。** 離體腦以約 2 ml/min 持續灌流；拮抗劑加入後 5 分鐘量效果，沖洗後 30 分鐘再量一次。

**行為程序。** 嫌惡訓練依 Perisse et al. 2013b：CS+ 給 1 分鐘並施加 12 次 90 V 電擊（每 5 秒一次），接 45 秒空氣，再給 CS− 1 分鐘；測驗時在 T 迷宮給 2 分鐘二選一。表現指數（performance index, PI）＝（進入受訓氣味的隻數 − 進入另一邊的隻數）÷ 總隻數，**一個 PI 值是互換 CS+／CS− 兩組的平均**（見 [[c-performance-index]]）。氣味濃度隨批次微調（MCH 5–8 µl／8 ml 礦物油；OCT 7–8 µl／8 ml）。記憶實驗一律用混合性別、4–9 日齡的族群。天真氣味趨避依 Owald et al. 2015：**5 日齡、飢餓 21–24 小時**的果蠅，2 分鐘在 MCH（1:1000 礦物油稀釋）與礦物油氣流之間二選一；一個 n 是一次測驗。

**遺傳工具清單。** 驅動品系：OK107（泛 KC，[[e-ok107-gal4]]）、R13F02（KC，[[e-r13f02]]）、247-LexA::VP16（KC）、R21D02（M4β＋M4β′＋M6，[[e-r21d02-gal4]]）、VT1211（M4β′＋M6，[[e-vt1211]]）、R15B01-LexA（M4）、R39A05、R56F01、R66C08、R24H08、R93F01，以及 split-GAL4 MB002B、MB011B（[[e-mb011b]]）、MB027B、MB112C（[[e-mb112c]]）、MB210B、MB549C。感測器：UAS-GCaMP5、UAS-GCaMP6f、LexAop-GCaMP6f（[[e-gcamp]]）。致動器：UAS-CsChrimson、lexAop-CsChrimson（[[e-cschrimson]]）。RNAi：UAS-ChAT^RNAi^（Bloomington 25856）、UAS-VAChT^RNAi^（VDRC 27684）、UAS-GAD^RNAi^（VDRC 32344）、UAS-VGAT^RNAi^（VDRC 103586）、UAS-VGlut^RNAi^（VDRC 104324）、UAS-nAChR^RNAi^（Bloomington 28688、27671、31985、25943、25835 共五條）。**五條 nAChR RNAi 的編號與 Dα1／Dα3／Dα4／Dα5／Dα6 的對應，論文沒有列**（見 [[numbers]]）。

**統計。** 抗體定量與行為用單因子 ANOVA 加 Tukey 多重比較；nAChR RNAi 的氣味誘發鈣反應用單因子 ANOVA 加 Dunnett；藥理前後比較用配對 t 檢定；VAChT^RNAi^ 對鈣反應峰值的影響用 Mann-Whitney U 檢定；圖 6 用 Welch 校正的非配對 t 檢定。

### 三、結果

#### 3.1 Kenyon 細胞表現 ChAT 與 VAChT，而降低它們會損及記憶（圖 1）

**起點是一筆基因表現資料。** 本實驗室先前的蕈狀體微陣列（Perrat et al. 2013）給出四個分區的 ChAT 與 VAChT 訊號：

| 基因 | γ | α′β′ | αβ | 腦的其他部分（rest） |
|---|---:|---:|---:|---:|
| ChAT | 8.83 | 8.43 | **6.74** | 8.86 |
| VAChT | 7.27 | 5.94 | **5.89** | 7.00 |

原文對這組數字的結論是「levels of ChAT and VAChT that are **not lower** than elsewhere in the brain」，依據是「all p [neurons to rest of brain] > 0.05；t test」。**這是一個以不顯著當成相等的論證，而兩個 αβ 的值明顯低於 rest**（ChAT 差 2.12、VAChT 差 1.11），詳見第五節第 1 條。

**免疫染色加上 RNAi 對照。** 在 γ 葉切面上，anti-ChAT 的訊號在蕈狀體確實低於周圍（與前人一致），但高於腦的其他區域；在 KC 裡表現 ChAT^RNAi^ 之後，蕈狀體的 anti-ChAT 訊號顯著下降。anti-VAChT 的訊號原本就與其他腦區相當，表現 VAChT^RNAi^ 之後顯著下降。定量以 γ 葉的約 40 × 25 µm 矩形 ROI 除以同一腦的上內側原腦（superior medial protocerebrum, SMP）強度，逐通道各自正規化。n = 3–9，p < 0.05。**另有一個順向的觀察：VAChT^RNAi^ 同時也把 anti-ChAT 訊號壓低了**，作者解讀為 VAChT 功能與 ChAT 量之間有交互作用。α、α′、β、β′ 葉「有類似結果（data not shown）」。

**功能測試。** ChAT^RNAi^;OK107 與 VAChT^RNAi^;OK107 兩種基因型的 3 分鐘嫌惡記憶，都與雜合對照有顯著差異（n = 6，p < 0.01）。VAChT^RNAi^;OK107 的食慾記憶也有缺陷（圖 S2A，本庫未取得）。**兩個缺陷都是部分的，不是歸零**（見下面「圖 1」一節的量化）。作者對此的解釋是「殘餘的 ChAT 與 VAChT 活性」，並引 Greenspan 1980：條件式 ChAT^ts^ 突變株只需要野生型 ChAT 活性的 8% 就能維持正常行為。

**對照組排除另外三種傳遞物質。** 以 OK107 在 KC 裡表現 GAD（麩胺酸脫羧酶）、vGAT（囊泡 GABA 轉運蛋白）或 vGlut（囊泡麩胺酸轉運蛋白）的 RNAi，嫌惡記憶與對照在統計上無法區分（圖 S2B，本庫未取得）。

#### 3.2 六種候選物質裡只有乙醯膽鹼活化 M4/6（圖 2A–2E）

以 R21D02-GAL4 驅動 GCaMP5，在離體腦上把吸管靠到 M4/6 的樹突（水平葉末端），逐一噴 **1 mM** 的天門冬胺酸、麩胺酸、牛磺酸、sNPF、乙醯膽鹼或 GABA。**只有乙醯膽鹼引起可重複的明顯鈣上升**（n = 5 腦，每腦十次試驗）。劑量反應曲線（n = 5 腦／濃度）以 S 形函數擬合，原文的結論句是「**10 mM** ACh application was sufficient to generate maximal signal」。**論文沒有報告 EC50 或 Hill 係數**（全文 grep `EC50`／`half-max` 無結果），也沒有對劑量反應做統計。

#### 3.3 反應是局部且直接的，而且走菸鹼型受體（圖 2F、2G 與補充圖 S3、S5）

KC 本身受膽鹼性嗅覺投射神經元驅動，所以必須排除「噴上去的乙醯膽鹼先活化 KC，再由 KC 活化 MBON」。作者做了四件事，**全部在補充圖 S3，本庫未取得原圖**：(1) 浴液加 1 µM 河豚毒素（TTX）擋住動作電位，並以吸管內的德州紅確認藥的擴散範圍與活性區域一致（S3A）；(2) 把吸管移到離 M4/6 樹突不同距離處噴 100 µM 乙醯膽鹼，只有噴在樹突附近才有最大反應（S3B–S3D）；(3) 浴液加高鎂（+10 mM）降低突觸傳遞效率，乙醯膽鹼引起的反應與低鎂時沒有差別，而同一條件下「在蕈狀體萼部噴乙醯膽鹼刺激 KC」所產生的多突觸輸入則被損及（S3E）；(4) 在蕈狀體葉局部噴乙醯膽鹼**不會**在 KC 身上引起鈣變化（S3F）。

**受體類型。** 把吸管裡的乙醯膽鹼換成 1、10、100 µM 菸鹼：10 µM 與 100 µM 都引起強反應，而且**大於 100 µM 乙醯膽鹼所引起的反應**。蕈毒鹼在所有測試濃度都引不起鈣訊號。三種非選擇性菸鹼型拮抗劑——mecamylamine（S5A–S5D）、hexamethonium（S5G、S5H）、methyllycaconitine（MLA；S5I、S5J）——加入浴液後都廢除乙醯膽鹼引起的反應，溶劑對照無效（S5E、S5F）。

#### 3.4 六條品系涵蓋的 MBON 全部對乙醯膽鹼有反應（圖 3）

以專一 GAL4 驅動 GCaMP6f，在離體腦上對六組 MBON 的樹突噴 1 mM 乙醯膽鹼，每組三個腦、每腦十次試驗。六組依序是 MBON-β′2mp（M4β′，R39A05）、MBON-β2β′2a（M4β，R56F01）、MBON-γ5β′2a（M6，R66C08）、MBON-α′3ap＋MBON-α2sc（V2α′＋V2α，MB549C）、MBON-α′3ap＋MBON-α′3m（R24H08）、MBON-γ1pedc>αβ（MVP2，MB112C）。**六組全部有反應。** 這一組涵蓋五條主要葉（α、α′、β、β′、γ），也涵蓋麩胺酸性、膽鹼性、GABA 性三類 MBON。作者註明各型的動力學看起來不同，但無法排除那是吸管擺放位置造成的。**這一張圖沒有任何定量或統計。**

#### 3.5 直接點亮 KC 的反應被菸鹼型拮抗劑阻斷，也被 KC 的 VAChT 敲低削弱（圖 4）

**第一套（圖 4A–4F）：藥理。** 以 247-LexA::VP16 在 KC 裡表現 lexAop-CsChrimson，R21D02-GAL4 在 M4/6 表現 GCaMP6f，用雙光子取像（以降低成像光對通道蛋白的非專一活化），630 nm LED 每次 200 ms。KC 活化在 M4/6 的突觸前末梢引起與照光嚴格同步的鈣上升。加入 250 µM mecamylamine 五分鐘後反應被廢除（n = 5 腦，配對 t 檢定 p < 0.05），只加溶劑則維持穩定（n = 5 腦，p > 0.05）。效果在沖洗後恢復（S5K–S5N）。**與先前研究一致（Mauss et al. 2014），100 µM mecamylamine 在這套標本上並不廢除反應，而是造成強烈且可逆的下降**（S5K、S5L）——這一句對本庫很重要，見 [[e-mecamylamine]]。

**第二套（圖 4G–4J）：遺傳。** 改用 R13F02-GAL4 在 KC 同時表現 UAS-VAChT^RNAi^ 與 UAS-CsChrimson，R15B01-LexA 在 M4 表現 lexAop-GCaMP6f。200 ms 紅光引起的 M4 突觸前鈣反應峰值，在 KC 表現 VAChT^RNAi^ 時「下降超過 50%」（n = 4–6 腦，Mann-Whitney U 檢定 p < 0.05，資料對對照正規化）。**注意兩套用的是不同的驅動品系組合**（247-LexA＋R21D02-GAL4 對 R13F02-GAL4＋R15B01-LexA），所以兩套的 ΔF/F₀ 不能並排比較。

#### 3.6 降低 MBON 的 nAChR 次單元同時壓低氣味反應並翻轉天真氣味趨避（圖 5）

**第一套（圖 5A、5B）：活體生理，用 R21D02-GAL4。** 以 R21D02-GAL4 共表現 GCaMP6f 與針對 Dα1、Dα3、Dα4、Dα5 或 Dα6 的 RNAi，頭固定的活果蠅給 5 秒 MCH 與 5 秒 OCT，從 M4/6 的突觸前小球取像。對 MCH：Dα1、Dα4、Dα5、Dα6 的峰值顯著下降；對 OCT：只有 Dα4 與 Dα6 顯著下降。Dα3 在兩種氣味上都與對照無法區分。n = 9–16（來自 5–10 隻動物），單因子 ANOVA 加 Dunnett，p < 0.05。

**第二套（圖 5C）：行為，改用 VT1211-GAL4。** 果蠅在 T 迷宮一臂通 1:1000 MCH、另一臂通乾淨氣流之間選擇 2 分鐘。對照（VT1211-GAL4/+ 或 UAS-RNAi/+）表現躲避或中性；表現 Dα1、Dα4、Dα5 或 Dα6 RNAi 的果蠅出現**顯著的方向反轉**，即偏好 MCH。Dα3 RNAi 與對照無統計差異。n = 18–38，單因子 ANOVA 加 Tukey，p < 0.001。作者把這個結果對比 Owald et al. 2015 以 VT1211-GAL4 驅動 shibire^ts1^ 阻斷 M4/6 輸出時同樣把天真躲避轉成趨近，因此結論「M4/6 主要由 KC 經乙醯膽鹼作用於 nAChR 所驅動」。

**⚠️（單篇自身不一致）生理與行為用的不是同一條驅動品系。** 第一套是 R21D02（M4β＋M4β′＋M6 三型），第二套是 VT1211（M4β′＋M6 兩型）。正文與圖說都以「M4/6 MBONs」一語帶過，沒有提到更換。兩條品系的嵌套關係見 [[e-r21d02-gal4]] 與 [[e-vt1211]]。

#### 3.7 共同釋放的 sNPF 放大乙醯膽鹼引起的反應（圖 6）

αβ 與 γ 型 KC 表現 sNPF 神經胜肽（Johard et al. 2008），而在 KC 裡降低 sNPF 會損及食慾記憶（Knapek et al. 2013）。作者以吸管對離體腦的 M4/6 樹突同時噴 100 µM 乙醯膽鹼與 100 µM sNPF（或等量溶劑），以 R21D02-GAL4 驅動的 GCaMP6f 寬場取像，每條件 24 個腦、每腦十次試驗。**加 sNPF 組的平均峰值顯著高於加溶劑組**（t[39.09] = 2.12，p < 0.05，Welch 校正的非配對 t 檢定）。原文對這個結果的措辭是「supporting a **likely** facilitating interaction between the slow- and fast-acting transmitters」。**sNPF 單獨施加（1 mM，圖 2D）不引起反應**，所以這是調節而非傳遞。

### 四、討論

作者把主張整理成五條證據鏈，逐條評價如下。

1. **「KC 表現 ChAT 與 VAChT，而這些基因是蕈狀體依賴的習得行為所需。」** 表現這一半是強的：抗體訊號有 RNAi 對照、兩種 RNAi 的效果不對稱（ChAT^RNAi^ 只壓低 ChAT 訊號、VAChT^RNAi^ 兩者都壓低），這個不對稱排除了「兩個訊號其實是同一個交叉反應抗原」這種最簡單的情形。但它只排掉一個方向：ChAT^RNAi^ 不動 anti-VAChT，說明 anti-VAChT 不認得 ChAT；而 VAChT^RNAi^ 把兩個訊號一起壓低，既相容於作者說的「VAChT 功能與 ChAT 量有交互作用」，也相容於「anti-ChAT 部分認得 VAChT」，本篇的資料分不開這兩種。行為那一半較弱：缺陷是部分的，而且沒有測過敲低效率（見第五節第 3 條）。
2. **「刺激 KC 在 MBON 引發的反應，與直接施加乙醯膽鹼引發的相似。」** 「相似」沒有被量化——兩者的指示劑、取像部位（樹突 vs 突觸前末梢）與時間解析度都不同。這是本篇五條裡最軟的一條。
3. **「降低 KC 的乙醯膽鹼處理能力會損及 KC 引發的 MBON 反應。」** 強。這是唯一一條不依賴藥理的因果證據，而且方向與幅度合理（圖 4J 約 −54%）。
4. **「乙醯膽鹼引發與 KC 引發的 MBON 反應都對菸鹼型拮抗作用敏感。」** 強，而且用了三種化學結構不同的拮抗劑，並做了沖洗回復。
5. **「降低數個 nAChR 次單元會減弱 MBON 的氣味誘發反應。」** 中等：生理效果是部分的（見「表 1」一節的換算），而行為卻是整個翻轉，兩者之間的對應不是線性的。

**作者自己劃的三道界線值得照抄。** 其一，「鈣成像可能漏掉細微或抑制性的效果，所以仍有可能某些 KC 亞群也釋放或共同釋放其他小分子傳遞物質」，並點名蕈狀體表現一個身分不明的囊泡轉運蛋白（Brooks et al. 2011），以及牛磺酸染色專一標到 αβ 核心 KC。其二，不同 MBON 可能表現不同的受體組合，因而有各自的生理反應、**也可能有不同的學習規則與可塑性幅度**（引 Hige et al. 2015；本庫 [[s-hige-2015-individualized-mbon-tuning]] 正是量這件事的那一篇）。其三，不同葉的 MBON 收到的傳遞物質組合不同，因此對 sNPF 的反應可能不同——αβ 與 γ 型 KC 共釋 sNPF，α′β′ 型不共釋。

**對可塑性機制的推論。** 作者指出，蝗蟲的研究提出以脈衝時序依賴可塑性（spike-timing-dependent plasticity, STDP）標記待修改的 KC→MBON 突觸（Cassenaer & Laurent 2012），而 STDP 依賴突觸後經 NMDA 型麩胺酸受體流入的鈣；果蠅這邊，Hige et al. 2015 量到的突觸壓抑不需要 MBON 去極化。**因此本篇留下一個明確的二選一：某些區室的學習可塑性，是否可能靠乙醯膽鹼打開 nAChR 所帶進來的鈣，而不是傳統的 NMDA 受體。** 這是整篇討論裡最具體、也最可檢驗的一個提案。

### 五、問題與限制

1. **「不比其他腦區低」是以不顯著推得的，而兩個 αβ 的值明顯偏低。** ChAT 在 αβ 是 6.74、rest 是 8.86；VAChT 在 αβ 是 5.89、rest 是 7.00。論文沒有說明這組數值的尺度，也沒有報告樣本數或效應量——底數不同，倍數就差很遠（以 2 為底是 4.3 倍與 2.2 倍，以 10 為底是 132 倍與 13 倍），所以倍數無法確定，見表 2 的 ？待查。**「p > 0.05」只說明沒有偵測到差異，不等於沒有差異**；本篇用它來支持「不低於」，是把陰性結果讀成等價。αβ 恰好是後文牛磺酸染色所標到的那一群，所以這個偏低不是無關緊要的細節。
2. **劑量反應只給曲線，沒給參數。** 圖 2E 擬合了 S 形曲線，但論文沒有報告 EC50、Hill 係數或擬合優度，也沒有對各點做統計（全文 grep `EC50`、`half-max` 無結果）。
3. **正文與主圖裡沒有任何一個 RNAi 品系驗證過敲低效率。** ChAT 與 VAChT 的 RNAi 有抗體訊號當間接驗證（圖 1A、1B），但那是免疫反應性而非酵素活性或蛋白量；五條 nAChR RNAi 則連間接驗證都沒有，而且**編號與次單元的對應論文沒有列**。（全文 grep `efficien`／`qPCR`／`validat`／`knockdown` 零命中；但 S1–S5 與兩段影片本庫未取得，其中 **S2C 在正文完全沒有被描述**——只在圖 1C 圖說寫 "See Figures S2A–S2C"——所以不能排除補充圖另有資料。）因此 Dα3 的陰性結果不能讀成「Dα3 不參與」——它同樣相容於「這條 RNAi 不有效」。
4. **候選傳遞物質的陰性結果只有一個濃度。** 圖 2D 的六種物質全部用 1 mM。正文與方法節裡寫出來的陽性對照只有實驗結束時施加 500 mM KCl 確認細胞仍有反應能力（補充圖 S1–S5 未取得）——**那驗證的是細胞與感測器還活著，不是驗證這套標本測得出麩胺酸或 GABA 的作用。** 所以「只有乙醯膽鹼有反應」的正確讀法是「在這個濃度、這個施加方式、這個讀數下，只有乙醯膽鹼有反應」。
5. **圖 3 沒有定量。** 六組 MBON、每組三個腦，只有疊圖沒有柱狀圖、沒有峰值、沒有檢定。**而圖上每組三條線的幅度差異極大**（見「圖 3」一節），所以「全部有反應」是以組為單位的敘述，不是以腦為單位的。
6. **圖 3D 與圖 3E 的驅動品系各標到兩型 MBON。** MB549C 標 MBON-α′3ap 與 MBON-α2sc，R24H08 標 MBON-α′3ap 與 MBON-α′3m。這兩格量到的反應無法歸給單一型。正文「starting with lines that label single M4/6 neurons」指的是 A–C 三格。
7. **菸鹼與乙醯膽鹼的強弱比較跨越了兩種鈣指示劑。** 圖 2E（乙醯膽鹼劑量反應）用 GCaMP5，圖 2F、2G（菸鹼與蕈毒鹼）用 GCaMP6f，這一點寫在圖說裡。正文「10 與 100 µM 菸鹼引起的反應大於 100 µM 乙醯膽鹼」把兩者並排，**而兩種指示劑的 ΔF/F 動態範圍本來就不同**。這個比較因此不能當成藥效強度的比較。
8. **圖 6 是非配對設計。** 兩組是不同的腦（各 24 個），而本篇多處顯示腦與腦之間的反應幅度差異可達五到七倍（圖 3、圖 4C）。同一套吸管方法原本可以做同腦前後配對，論文沒有說明為何不做，也沒有討論這個選擇對檢定力的影響。
9. **行為實驗的若干條件只寫在方法節。** 天真氣味趨避用的是 **5 日齡、飢餓 21–24 小時**的果蠅，圖 5C 的圖說與正文都沒有提到飢餓；而記憶實驗用的是混合性別 4–9 日齡、未飢餓的族群。成像實驗的性別未交代。
10. **⚠️（單篇自身不一致）同一個行為的氣味對照，圖說與方法節寫法不同。** 圖 5C 的圖說與正文都寫「another with **clean air**」（乾淨氣流），方法節寫的是「MCH（1:1000 礦物油稀釋）與**礦物油氣流**」。兩者對「對照臂裡有沒有礦物油蒸氣」的意涵不同。另有三處小的不一致：圖 2D 圖說「ten trials per brain)」多一個右括號；圖 4 的比例尺寫成「5 µM」（濃度單位）而非 5 µm（長度單位）；**方法節的 Pharmacology 一節寫「所有候選傳遞物質、致效劑與拮抗劑（sNPF 除外）都配到 100 mM」，而各圖實際施加的是 1 mM（圖 2D、圖 3）、100 µM（圖 6、S3B–S3D）、10 µM（圖 2F）等，中間的稀釋步驟論文沒有描述**。這四項都是單一來源自身的不一致，不需裁決。
11. **本篇的正文與主圖裡沒有任何只操弄 M6 的行為實驗。** R66C08-GAL4（只標 M6）在本篇只出現在圖 3C 的離體乙醯膽鹼施加成像與方法節的品系清單；**全部行為結果都用 VT1211-GAL4（M4β′＋M6 兩型）**（全文 grep `R66C08`、`VT1211` 逐處核對）。這一條直接回答 [[syn-contradictions]] 1.24 的待查項：**本篇不提供「單獨降低 M6 的氣味驅動足以把躲避轉成趨近」的證據**。**但這是一個否定句，而本庫只查了正文與六張主圖**：S1–S5 未取得，其中 S2C 正文從頭到尾沒有描述。裁決 1.24 時要把這個限制一起看。詳見下面「相關」一節。
12. **部分缺陷的解釋與它引用的文獻互相拉扯（本頁稽核出來、論文沒有處理的一條）。** 論文說記憶缺陷是部分的，原因是「殘餘的 ChAT 與 VAChT 活性」，並引 Greenspan 1980「正常行為只需要野生型 ChAT 活性的 8%」。**但圖 1B 顯示 ChAT^RNAi^ 之後蕈狀體的 anti-ChAT 訊號仍有對照的約 54%**（0.26 ÷ 0.475，※ 從圖判讀；0.475 是它自己那兩根對照 0.47／0.48 的均值）。若 8% 就夠，留下 54% 本不該產生任何缺陷；而本篇確實量到缺陷。兩件事要同時成立，至少要有一個前提不對：或者免疫反應性與酵素活性不成比例，或者 8% 這個閾值不適用於蕈狀體這個局部需求。**論文沒有測 ChAT 酵素活性，所以這個張力在本篇的資料內無法解開**，而它正好是「缺陷為什麼只有一半」這個問題的核心。

### 六、未來

**論文自陳的方向。** 第一，弄清楚不同 KC 群（αβ 核心、αβ 表面、α′β′、γ）送出的乙醯膽鹼訊號如何被 MBON 整合——解剖上 αβ 核心與表面的輸出被 α 葉末端與整條 β 葉的 MBON 匯聚，而 α 葉柄部的 MBON 優先接 αβ 表面（引 Perisse et al. 2013b）。第二，確認不同 MBON 的 nAChR 次單元組合是否不同，以及這是否造成不同的學習規則與可塑性幅度。第三，檢驗是否有某些區室的學習可塑性靠 nAChR 帶進來的突觸後鈣，而非 NMDA 型受體。第四，蕈毒鹼型受體（突觸前或突觸後）是否提供額外的記憶相關調節。第五，蕈狀體與多巴胺神經元對特定 MBON 通路的調節還牽涉飢餓、口渴、溫度與睡眠／清醒狀態，膽鹼性傳導的可塑性如何服務這些功能仍未知。

**本庫關注的後續。** 本篇留下的開口，庫內已有幾篇接上：

- **nAChR 次單元的功能分工** → [[s-pribbenow-2022-postsynaptic-plasticity]] 在 MBON 側把 α5 與 α2 分別接到獎賞記憶誘導與記憶表現上，而且用的 RNAi 品系編號與本篇有五條重疊；[[s-yamagata-2026-nachr-dan-odor-choice]] 把同一個問題搬到 KC→PAM 這條突觸的多巴胺神經元側，收斂到 Dα1。三篇合起來正好構成 [[e-nachr]] 的「庫內的用法」表。
- **「膽鹼性」身分在連結體裡怎麼被使用** → [[c-neurotransmitter-prediction]] 整頁談以神經網路從電顯影像預測傳遞物質。**本篇是 KC 這一格的實測值，可以當成那套預測在蕈狀體上的對照。**
- **不同 MBON 的學習規則是否不同** → [[s-hige-2015-individualized-mbon-tuning]] 與 [[s-hige-2015-heterosynaptic-plasticity]] 兩篇，而本篇討論正是引它們提出這個問題。
- **M4/6 整群操弄與單型操弄的差別** → [[s-owald-2015-mbon-activity-behavior]]、[[e-vt1211]]、[[e-r21d02-gal4]]。

**尚未被回答的。** (a) **KC 的乙醯膽鹼釋放在學習之後有沒有改變，沒有人直接量過。** 本篇量的全是天真狀態下的傳遞，而全篇的結論句（「記憶很可能以膽鹼性突觸的可塑性形式儲存」）需要的正是學習前後的比較。(b) **KC 是否共同釋放其他小分子傳遞物質，本篇只排除了 GABA 與麩胺酸的「行為必要性」，沒有排除它們被釋放。** (c) **sNPF 的促進作用發生在突觸前還是突觸後，本篇的施加方式分不開**——吸管噴在樹突區，sNPF 同時能作用於 KC 末梢與 MBON 樹突。(d) 五條 nAChR RNAi 的編號對應與敲低效率，本篇沒給，而庫內三篇都在用同一批品系。

---

## 圖

> 本篇為 CC BY-NC-ND 4.0，**以下六張圖一律整張原樣重製**，不裁分格、不改色、不加標註。要指某一格時在內文寫格號。

### 圖 1：Kenyon 細胞表現 ChAT 與 VAChT，降低其表現損及蕈狀體功能

![Figure 1：抗體染色、定量與嫌惡記憶](../../assets/barnstedt2016-fig1.jpg)

<small>圖片出處：Barnstedt O, Owald D, Felsenberg J, et al. *Neuron* 89(6):1237–1247 (2016)，Figure 1。© 2016 The Authors，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4819445/)。</small>

> **原圖說（Figure 1）：** Kenyon Cells Express ChAT and VAChT, and Compromised *ChAT* or *VAChT* Expression Impairs MB Function. (A) MBs label with an antibody to ChAT (upper row) and an antibody to VAChT (bottom row). Pseudocolored images of single confocal sections at the level of the MB γ lobe. OK107-GAL4-driven UAS-*ChAT*^RNAi^ in KCs reduces anti-ChAT label in the MB. UAS-*VAChT*^RNAi^ reduces anti-ChAT and anti-VAChT immunoreactivity in MB. See Figure S1 for additional data. Scale bar, 20 µm. (B) Quantification of (A). Anti-ChAT label is significantly lower in MBs in UAS-*ChAT*^RNAi^;OK107-GAL4 and UAS-*VAChT*^RNAi^;OK107-GAL4 flies as compared to all genetic controls. Anti-VAChT signal is significantly lower in MBs in UAS-*VAChT*^RNAi^;OK107-GAL4 flies (n = 3–9, asterisks denote p < 0.05; one-way ANOVA, Tukey's HSD post hoc test). Similar results are evident in the α, α′, β, and β′ lobes (data not shown). (C) Aversive olfactory memory expression requires ACh function in KCs. Performance of UAS-*ChAT*^RNAi^;OK107-GAL4 and UAS-*VAChT*^RNAi^;OK107-GAL4 flies is significantly different from that of heterozygous controls (n = 6, asterisks denote p < 0.01; one-way ANOVA, Tukey's HSD post hoc test). See Figures S2A–S2C for additional experiments. Error bars in (B) and (C) represent the standard error of the mean (SEM).

**圖說中譯：** Kenyon 細胞表現 ChAT 與 VAChT，而 *ChAT* 或 *VAChT* 表現受損會損及蕈狀體功能。(A) 蕈狀體能被 ChAT 抗體（上排）與 VAChT 抗體（下排）標記。影像為 γ 葉層面的單張共軛焦切面、以偽彩呈現。在 KC 裡以 OK107-GAL4 驅動 UAS-*ChAT*^RNAi^ 會降低蕈狀體的 anti-ChAT 標記；UAS-*VAChT*^RNAi^ 則同時降低蕈狀體的 anti-ChAT 與 anti-VAChT 免疫反應性。其他資料見圖 S1。比例尺 20 µm。(B) (A) 的定量。UAS-*ChAT*^RNAi^;OK107-GAL4 與 UAS-*VAChT*^RNAi^;OK107-GAL4 的蕈狀體 anti-ChAT 標記顯著低於所有遺傳對照。anti-VAChT 訊號則在 UAS-*VAChT*^RNAi^;OK107-GAL4 顯著較低（n = 3–9，星號代表 p < 0.05；單因子 ANOVA 加 Tukey HSD 事後檢定）。α、α′、β、β′ 葉有類似結果（資料未顯示）。(C) 嫌惡氣味記憶的表現需要 KC 裡的乙醯膽鹼功能。UAS-*ChAT*^RNAi^;OK107-GAL4 與 UAS-*VAChT*^RNAi^;OK107-GAL4 的表現與雜合對照有顯著差異（n = 6，星號代表 p < 0.01；單因子 ANOVA 加 Tukey HSD 事後檢定）。其他實驗見圖 S2A–S2C。(B) 與 (C) 的誤差棒為平均值的標準誤（SEM）。

**解讀：**

- **兩條 RNAi 的效果不對稱，而那個不對稱正是本圖最有價值的部分。** VAChT^RNAi^ 同時壓低兩個訊號（anti-ChAT 從它自己那一對對照的 0.47／0.53 降到 0.29；anti-VAChT 從 0.69／0.77 降到 0.28，※ 全部從圖判讀、像素量測），ChAT^RNAi^ 只壓低 anti-ChAT（從 0.47／0.48 降到 0.26），**而它的 anti-VAChT 柱反而比兩根對照高（約 0.90 對 0.69／0.77）**。這個不對稱排除了「兩種抗體互相交叉反應」這個最簡單的情形——若是雙向交叉反應，兩條 RNAi 應該都把兩個訊號一起拉低。**但只排掉了一個方向**：ChAT^RNAi^ 不動 anti-VAChT，說明 anti-VAChT 不認得 ChAT；VAChT^RNAi^ 同時壓低 anti-ChAT，則既相容於作者說的交互作用，也相容於「anti-ChAT 部分認得 VAChT」。論文只討論了前一種。
- **而反方向那一格沒有被討論，也沒有被標星號。** ChAT^RNAi^ 讓 anti-VAChT 升高約 兩到三成，圖上沒有星號，所以未達顯著。論文既沒有提它，也沒有說它不顯著。※ 推論：若這個升高是真的，一個簡單的讀法是「乙醯膽鹼合成變少時，囊泡轉運蛋白代償性上調」，但本圖的 n = 3–9 與這個效應量不足以支持；論文未明說，本庫只記錄現象。
- **兩格柱狀圖的縱軸不同，這是視覺陷阱。** 左格（αChAT）滿刻度 0.6，右格（αVAChT）滿刻度 1.0。目視上 VAChT^RNAi^ 在兩格看起來掉得差不多，實際的相對下降是 **−42%**（ChAT 通道：0.29 vs 它自己那一對對照的均值 0.50，即第一根 0.47 與第四根 0.53）與 **−61%**（VAChT 通道：0.28 vs 0.73）。**對照要配對取**：0.48 那一根是 UAS-*ChAT*^RNAi^/+，它是橘柱的對照，不是青柱的。
- **⚠️（單篇自身不一致）圖 1B 的基因型點陣把第四根柱子標成 OK107-GAL4/+。** 兩格的點陣相同：第四根（淺灰）唯一的那個點落在 **OK107-GAL4** 那一列，而 UAS-*VAChT*^RNAi^ 那一列只有第五根（青色）有點。照這個標法，第四根與第一根是同一個基因型，圖說說的「所有遺傳對照」就少掉了 VAChT^RNAi^ 的雜合對照。**同一張圖的 C 格可以判出正確的對應**：C 格的 UAS-*VAChT*^RNAi^/+ 柱也是淺灰，而它的點就在 UAS-*VAChT*^RNAi^ 那一列。所以 B 格第四根應為 UAS-*VAChT*^RNAi^/+，那個點放錯了列；本頁的換算以此為準。
- **圖 1C 的缺陷是部分的，而且兩組深淺不同（論文沒有換算）。** 以各自的兩根對照平均為基準：ChAT^RNAi^;OK107 的 −0.385 相當於保留約 **58%** 的表現（對照均值 −0.66），VAChT^RNAi^;OK107 的 −0.42 相當於保留約 **68%**（對照均值 −0.6175）。**兩組的生化缺陷深淺相反**——VAChT^RNAi^ 把 VAChT 壓得比較兇（−61%），記憶缺陷卻比較淺。論文沒有並排這兩個換算。
- **第四根柱（圖 1C）是另一組的 OK107-GAL4/+ 對照，不是新的基因型。** 由圖下的遺傳型點陣可以看出來：第一與第四根都只有 OK107-GAL4 一個點。所以圖 1C 是兩組三柱的實驗並排，不是六個不同基因型。
- **「對所有遺傳對照都顯著較低」這句話在 anti-VAChT 那一格只對一個基因型成立。** 圖說自己已經分開寫了（anti-ChAT 兩個基因型、anti-VAChT 一個基因型），引用時不要合併成「兩條 RNAi 都降低兩個蛋白」。

### 圖 2：乙醯膽鹼在 M4/6 樹突引起鈣瞬變

![Figure 2：候選傳遞物質篩選、劑量反應與菸鹼／蕈毒鹼](../../assets/barnstedt2016-fig2.jpg)

<small>圖片出處：Barnstedt O, Owald D, Felsenberg J, et al. *Neuron* 89(6):1237–1247 (2016)，Figure 2。© 2016 The Authors，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4819445/)。</small>

> **原圖說（Figure 2）：** ACh Evokes Calcium Transients in M4/6 Neuron Dendrites. (A) Schematic of experimental setup. A micropipette connected to a pressure ejection system is placed near the dendrites of M4/6 MBONs in the tip of the horizontal MB lobe. M4/6 neural activity is monitored using R21D02-GAL4 (enhancer fragment from the *Dα6* locus)-driven UAS-GCaMP. Brain shown is costained with anti-Bruchpilot, a general neuropil marker (Wagh et al., 2006). (B) Bright-field image of sample explant brain and micropipette. Region of interest (ROI) from which calcium traces were extracted is marked with a red dashed circle. (C) Pseudocolor fluorescence image of the same area as in (B). (D) Direct application of 1 mM of each candidate KC transmitter to M4/6 dendrites reveals activation by ACh only. n = 5 brains for each transmitter with ten trials per brain). Each colored trace represents an individual brain with the solid line representing the mean, and the shade representing the SEM. (E) Dose-response curve of ACh responses (n = 5 brains per concentration). The line is a sigmoidal fit to the data. Data in (A)–(E) were acquired from R21D02-GAL4; UAS-GCaMP5 brains. (F) Application of 10 µM nicotine elicits strong calcium responses in M4/6 dendrites. n = 3 brains; each colored line represents an individual brain. Solid line is the mean of five trials and shade the SEM. (G) Calcium responses to increasing nicotine concentrations. No change is registered after applying muscarine. n = 3 brains each condition, mean of three trials. Data in (F) and (G) were acquired from R21D02-GAL4;UAS-GCaMP6f brains. Scale bar in (A)–(C), 20 µm. See Figure S3 for additional experiments. Error bars in (E) and (G) represent SEM.

**圖說中譯：** 乙醯膽鹼在 M4/6 神經元的樹突引起鈣瞬變。(A) 實驗配置示意。一根接到壓力噴射系統的微吸管，放在水平葉末端 M4/6 MBON 的樹突附近。M4/6 的神經活動以 R21D02-GAL4（取自 *Dα6* 基因座的增強子片段）驅動 UAS-GCaMP 來監看。所示腦另以 anti-Bruchpilot 共染，那是一般的神經氈標記（Wagh et al., 2006）。(B) 離體腦樣本與微吸管的明視野影像。取出鈣訊號的感興趣區（ROI）以紅色虛線圓圈標出。(C) 與 (B) 同一區域的偽彩螢光影像。(D) 對 M4/6 樹突直接施加 1 mM 的各候選 KC 傳遞物質，顯示只有乙醯膽鹼造成活化。每種傳遞物質 n = 5 個腦，每腦十次試驗）。每一條彩色軌跡代表一個腦，實線為平均、陰影為 SEM。(E) 乙醯膽鹼反應的劑量反應曲線（每個濃度 n = 5 個腦）。曲線為對資料的 S 形擬合。(A)–(E) 的資料取自 R21D02-GAL4; UAS-GCaMP5 的腦。(F) 施加 10 µM 菸鹼在 M4/6 樹突引起強烈的鈣反應。n = 3 個腦；每條彩色線代表一個腦。實線為五次試驗的平均、陰影為 SEM。(G) 對逐步升高的菸鹼濃度的鈣反應。施加蕈毒鹼後沒有登記到任何變化。每條件 n = 3 個腦，三次試驗的平均。(F) 與 (G) 的資料取自 R21D02-GAL4;UAS-GCaMP6f 的腦。(A)–(C) 的比例尺 20 µm。其他實驗見圖 S3。(E) 與 (G) 的誤差棒為 SEM。

**解讀：**

- **這張圖真正該看的地方是 E 格的橫軸，而不是 D 格的那一排平線。** D 格的篩選在 **1 mM**（即 10⁻³ M）做，而 E 格顯示 10⁻³ M 的平均峰值約 0.27、擬合曲線的平台約 0.36 ——**也就是說，篩選時乙醯膽鹼自己只用到約四分之三的力氣**（※ 從圖判讀，約 75%）。這不影響乙醯膽鹼的陽性結果，但它決定了另外五種物質的陰性結果能講到多強：它們只在同一個莫耳濃度被試過一次。
- **E 格的最高點不在最高濃度。** 10⁻² M 的平均約 0.44、10⁻¹ M 約 0.29，誤差棒大且互相重疊。**10⁻² M 就是 10 mM，也就是實測的最高點**，而且它高於擬合曲線的平台（約 0.36）；所以正文那句「10 mM 足以產生最大訊號」在「實測最高點」與「擬合平台」兩種讀法下都說得通。沒有被討論的是更高的 10⁻¹ M 反而回落，論文對此沒有說明，也沒有對各點做任何檢定。
- **E 格與 F／G 格用的是不同的鈣指示劑，而正文把兩者並排比較。** E 格是 GCaMP5，F、G 格是 GCaMP6f（圖說明寫）。正文據此寫「10 與 100 µM 菸鹼引起的反應**大於** 100 µM 乙醯膽鹼」——以 G 格的 10⁻⁵ M 菸鹼約 0.33 對比 E 格的 10⁻⁴ M 乙醯膽鹼約 0.05，比值約 6.6 倍。**GCaMP6f 的 ΔF/F 動態範圍本來就大於 GCaMP5**（見 [[e-gcamp]]），所以這 6.6 倍裡有多少來自藥、多少來自指示劑，這張圖分不開。要比強弱，需要同一指示劑下的乙醯膽鹼與菸鹼劑量反應，本篇沒有做。
- **D 格只有乙醯膽鹼那一小格標了比例尺。** 20% ΔF/F₀ 與 0.5 秒的比例尺畫在乙醯膽鹼那一格旁邊，上面五格沒有各自的比例尺（以 300 dpi 整頁渲染確認過）。圖說也沒有說明五格是否共用同一縱軸。因此「平線」不能換算成一個定量上限——只能說在同一張圖的呈現方式下看不到反應。
- **幾乎每一條軌跡在箭頭處都有一個向下的小凹。** D 格的天門冬胺酸、麩胺酸、牛磺酸與 F 格都看得到。※ 推論：這很可能是噴射壓力造成的機械或光學假影，不是鈣下降；論文沒有提到它，也沒有說明有沒有扣除。這一點對 D 格的陰性結果有實質影響——**那個凹的幅度就是這套量測在噴射當下的雜訊下限**。
- **B 格的紅色虛線圈與 C 格的黑色虛線圈標的是同一個 ROI，但 C 格的亮區明顯大於那個圈。** 方法節說 ROI 是「手繪的橢圓」。這意味著取訊號的範圍是人為選的，而選得比亮區小。論文沒有說明選取準則，也沒有做 ROI 大小的敏感度分析。

### 圖 3：乙醯膽鹼在多類 MBON 上都引起反應

![Figure 3：六組 MBON 的解剖與乙醯膽鹼反應](../../assets/barnstedt2016-fig3.jpg)

<small>圖片出處：Barnstedt O, Owald D, Felsenberg J, et al. *Neuron* 89(6):1237–1247 (2016)，Figure 3。© 2016 The Authors，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4819445/)。</small>

> **原圖說（Figure 3）：** ACh Evokes Responses in Multiple Classes of MBONs. (A–F) Release of ACh onto the dendrites of other MBONs evokes calcium responses. Each panel shows the anatomy of the relevant MBON and below the corresponding GCaMP6f measured physiological responses evoked by 1 mM ACh. (A–C) Glutamatergic MBONs on the horizontal MB lobe. (A) MBON-β′2mp (M4β′)/R39A05-GAL4, (B) MBON-β2β′2a (M4β)/R56F01-GAL4, and (C) MBON-γ5β′2a (M6)/R66C08-GAL4. (D and E) Cholinergic MBONs on the vertical MB lobe. (D) MBON-α′3ap (V2α′), MBON-α2sc (V2α)/MB549C, (E) MBON-α′3ap (V2α′), MBON-α′3m (V2α′)/R24H08-GAL4. (F) GABAergic MBON in the heel region, MBON-γ1pedc>αβ (MVP2)/MB112C. Each colored line represents the mean of ten trials per individual brain, and the shade represents the respective SEM (three brains per genotype). Scale bar, 20 µm. See Figure S4 for additional examples.

**圖說中譯：** 乙醯膽鹼在多類 MBON 上引起反應。(A–F) 把乙醯膽鹼釋放到其他 MBON 的樹突上會引起鈣反應。每一格上方是該 MBON 的解剖、下方是對應的以 GCaMP6f 量得的、由 1 mM 乙醯膽鹼引起的生理反應。(A–C) 水平葉上的麩胺酸性 MBON。(A) MBON-β′2mp（M4β′）／R39A05-GAL4，(B) MBON-β2β′2a（M4β）／R56F01-GAL4，(C) MBON-γ5β′2a（M6）／R66C08-GAL4。(D 與 E) 垂直葉上的膽鹼性 MBON。(D) MBON-α′3ap（V2α′）、MBON-α2sc（V2α）／MB549C，(E) MBON-α′3ap（V2α′）、MBON-α′3m（V2α′）／R24H08-GAL4。(F) 腳區（heel）的 GABA 性 MBON，MBON-γ1pedc>αβ（MVP2）／MB112C。每條彩色線代表一個腦的十次試驗平均，陰影為各自的 SEM（每個基因型三個腦）。比例尺 20 µm。更多例子見圖 S4。

**解讀：**

- **「全部有反應」是以基因型為單位的敘述；逐腦來看並不整齊。** 六格共十八個腦。依 A 格那一支 20% ΔF/F₀ 比例尺換算，十八條軌跡的峰值是（※ 全部從圖判讀、像素量測，誤差約 ±3 個百分點，單位為 % ΔF/F₀）：A 格 **82／12／3**；B 格 16／12／5；C 格 27／23／20；D 格 **94／21／18**；E 格 71／51／27；F 格 **82／70／14**。**同一格內最大與最小可以差到二十幾倍（A 格 82 比 3）。** 但「每一格都有一個腦接近平線」並不成立：接近平線的只有 A 格的 3% 與 B 格的 5%，C、D、E、F 四格最低的一條也有 14% 到 20%。論文沒有定義「有反應」的判準，也沒有給任何定量。
- **※ 推論：六格共用 A 格那一支比例尺。** 圖說只給了解剖圖的 20 µm 比例尺，對軌跡的縱軸一個字都沒寫；六格並排、只有 A 格印了一支 20% ΔF/F₀ 的尺，依版面慣例應為六格共用。**上面那一組跨格數值全部掛在這個假設上**——若各格其實各有自己的縱軸，跨格比較就不成立（格內三條線的大小順序仍然成立）。在這個假設下，跨格差異比論文承認的更大：作者只寫「MBON 的反應動力學看起來不同，但不能排除是吸管位置造成的」，幅度那一面完全沒有提，而幅度的跨格差異（D 的最大 94%、B 的最大 16%）比動力學差異醒目得多。
- **D 與 E 兩格各標到兩型 MBON，所以那兩格的訊號不能歸給單一型。** 而且兩格有一型重疊（MBON-α′3ap 同時在 D 與 E 裡）。如果要從這兩格推論「MBON-α2sc 會反應」，必須先排除 D 格的訊號全部來自 α′3ap——本篇做不到，圖 S4 有沒有相關對照本庫未取得。
- **這張圖為「五條葉全部涵蓋」提供的覆蓋度是拼起來的，不是每一格都獨立成立。** 逐格核對：β′（A）、β 與 β′（B）、γ 與 β′（C）、α′ 與 α（D）、α′（E）、γ 與 α、β（F）。**以樹突計，α 這一條只由 D 格的 MBON-α2sc 覆蓋**，而它在一條同時標到兩型的品系（MB549C）裡。F 格的 MBON-γ1pedc>αβ 樹突在 γ1 與柄部，名字裡的 `>αβ` 是它的**輸出**目標；本實驗噴的是樹突，所以它不能算成 α 葉的樹突覆蓋（原文的句子 "innervates all five of the major MB lobes" 是把軸突一起算進去的說法）。**三類傳遞物質的覆蓋（麩胺酸 A–C、膽鹼 D–E、GABA F）則是乾淨的。**
- **F 格是這一組裡唯一的抑制性 MBON，而它的意義最常被誤讀。** MVP2（MBON-γ1pedc>αβ）自己放 GABA、去抑制其他 MBON（見 [[e-mbon-gamma1pedc]]、[[s-perisse-2016-feedforward-inhibition-toggle]]）。本圖顯示它**也**由 KC 經乙醯膽鹼驅動——所以 KC 的膽鹼訊號同時推動興奮性與抑制性的輸出。這張圖不說明兩者的相對權重。

### 圖 4：光遺傳活化 KC 引起依賴乙醯膽鹼的 M4/6 鈣反應

![Figure 4：mecamylamine 阻斷與 VAChT 敲低](../../assets/barnstedt2016-fig4.jpg)

<small>圖片出處：Barnstedt O, Owald D, Felsenberg J, et al. *Neuron* 89(6):1237–1247 (2016)，Figure 4。© 2016 The Authors，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4819445/)。</small>

> **原圖說（Figure 4）：** Optogenetic Activation of KCs Evokes ACh-Dependent Calcium Responses in M4/6 Neurons. (A–F) Optogenetic stimulation of KCs triggers M4/6 calcium responses that are blocked by mecamylamine. 247-LexA-driven lexAop-CsChrimson was used to activate KCs, and M4/6 neuron calcium transients were monitored with R21D02-GAL4 driven UAS-GCaMP6f. (A) Samples of two-photon images of M4/6 presynaptic arbors collected on the first frame after LED stimulation, before and after mecamylamine application. Dotted white circle represents ROI from which ΔF/F₀ is calculated. (B and C) A total of 200 ms of red LED light (indicated by red vertical lines) triggers strong calcium responses in M4/6 neuron axons that are abolished 5 min after applying 250 µM mecamylamine. (B) Sample trace and (C) quantification, n = 5 brains, asterisk denotes p < 0.05, paired samples t test. (D) KC-evoked M4/6 neuron responses remain stable after application of vehicle. (E and F) (E) Sample trace and (F) quantification, n = 5 brains, p > 0.05, paired samples t test. See Figure S5 for washout experiments and others using 100 µM mecamylamine or additional nicotinic antagonists. (G–J) KC-expressed UAS-*VAChT*^RNAi^ reduces KC-triggered M4 calcium responses. (G) Illustration of experimental setup. R13F02-GAL4-driven UAS-CsChrimson was used to optogenetically activate KCs while M4 calcium transients were monitored with R15B01-LexA driven lexAop-GCaMP6f. (H) Samples of two-photon images of M4 presynaptic arbors collected before and after LED stimulation in control brains (upper panel) or those coexpressing UAS-*VAChT*^RNAi^ in KCs (lower panel). Dotted white circles represent ROI from which ΔF/F₀ is calculated. (I and J) A total of 200 ms of red light evokes calcium responses in presynaptic arbors of M4 neurons that have a significantly reduced peak when *VAChT*^RNAi^ is coexpressed in KCs. (I) Sample trace and (J) quantification, n = 4–6 brains, asterisk denotes p < 0.05, Mann-Whitney U-test. Data are normalized to controls. Scale bars, 5 µM. Error bars represent SEM.

**圖說中譯：** 光遺傳活化 KC 引起 M4/6 神經元中依賴乙醯膽鹼的鈣反應。(A–F) 光遺傳刺激 KC 引發的 M4/6 鈣反應會被 mecamylamine 阻斷。以 247-LexA 驅動的 lexAop-CsChrimson 活化 KC，M4/6 的鈣瞬變以 R21D02-GAL4 驅動的 UAS-GCaMP6f 監看。(A) M4/6 突觸前分枝的雙光子影像樣本，取自 LED 刺激後的第一張畫面，分別為施加 mecamylamine 之前與之後。白色點線圓圈代表計算 ΔF/F₀ 的 ROI。(B 與 C) 共 200 ms 的紅色 LED 光（以紅色直線標示）在 M4/6 神經元軸突引發強烈的鈣反應，而在施加 250 µM mecamylamine 五分鐘後被廢除。(B) 樣本軌跡、(C) 定量，n = 5 個腦，星號代表 p < 0.05，配對樣本 t 檢定。(D) 施加溶劑後，KC 引發的 M4/6 反應維持穩定。(E 與 F) (E) 樣本軌跡、(F) 定量，n = 5 個腦，p > 0.05，配對樣本 t 檢定。沖洗實驗以及使用 100 µM mecamylamine 或其他菸鹼型拮抗劑的實驗見圖 S5。(G–J) 在 KC 表現 UAS-*VAChT*^RNAi^ 會降低 KC 觸發的 M4 鈣反應。(G) 實驗配置圖示。以 R13F02-GAL4 驅動的 UAS-CsChrimson 光遺傳活化 KC，同時以 R15B01-LexA 驅動的 lexAop-GCaMP6f 監看 M4 的鈣瞬變。(H) M4 突觸前分枝的雙光子影像樣本，取自 LED 刺激前後，上排為對照腦、下排為在 KC 共表現 UAS-*VAChT*^RNAi^ 者。白色點線圓圈代表計算 ΔF/F₀ 的 ROI。(I 與 J) 共 200 ms 的紅光在 M4 神經元的突觸前分枝引發鈣反應，而在 KC 共表現 *VAChT*^RNAi^ 時峰值顯著降低。(I) 樣本軌跡、(J) 定量，n = 4–6 個腦，星號代表 p < 0.05，Mann-Whitney U 檢定。資料對對照正規化。比例尺 5 µM。誤差棒為 SEM。

**解讀：**

- **C 格與 F 格是全篇最乾淨的一對圖，因為它們是同腦前後比較。** 兩格的縱軸刻度相同（0 到約 1.9，格線在 0.5、1.0、1.5），所以可以直接並排。**每個腦在「前」與「後」各有四個試驗點，圖上每條線是四個點連起來的，不是一個值**（正文逐字："Comparison of the average peak calcium response from **four trials** before and after application"）。所以正確的讀法是範圍而不是單一讀數（※ 全部從圖判讀、像素量測）：C 格五個腦的「前」區四點分別落在 1.55–1.95、1.45–1.70、0.85–1.00、0.85–0.95、0.20–0.25，「後」區全部落到 0–0.2；F 格五個腦的「前」區落在 0.60–1.00、0.85–0.95、0.85–0.95、0.75–0.80、0.35–0.50，「後」區落在 0.55–0.85、0.85–1.05、1.25–1.30、0.60–0.70、0.35–0.50。**以四點的中間水準比較，F 格五條線裡兩條上升、兩條下降、一條持平**，所以 F 格的「維持穩定」準確說是「沒有系統性下降」。另外值得記一筆：**同一個腦四次試驗之間本身就會差兩成以上**（C 格的橄欖色由 1.55 到 1.95），這個試驗間變異論文沒有報告。
- **兩組的基線不在同一個範圍，論文沒有提。** mecamylamine 組的「前」值跨 0.25–1.85（最大與最小差 7.4 倍），溶劑組的「前」值跨 0.47–0.95（差 2 倍）。配對檢定不受此影響，但**這意味著兩組不是隨機分派後基線相當的設計**，而 C、F 兩格並排呈現時容易被讀成一次雙組比較。
- **「加了藥就歸零」與「100 µM 不歸零」要一起引。** 本圖用 250 µM；正文另外寫明 100 µM mecamylamine 在這套標本上不廢除反應，只造成強烈且可逆的下降（圖 S5K、S5L，本庫未取得）。**庫內另有三篇用 mecamylamine，濃度分別是 100 µM、250 µM 與 0.1 mM（＝100 µM）**，所以這一句決定了那些實驗的阻斷是否完全。見 [[e-mecamylamine]]。
- **G–J 那一套換了一整組品系，所以它不是 A–F 的延伸而是獨立的一套。** A–F 用 247-LexA（KC）＋R21D02-GAL4（M4/6 三型）；G–J 用 R13F02-GAL4（KC）＋R15B01-LexA（M4）。兩套的 KC 驅動、MBON 驅動、以及 GAL4/LexA 的角色全部互換。**所以 J 格的 −54% 不能與 C 格的「歸零」放在同一條量尺上。**
- **J 格的對照柱被定為 1.0，它的誤差棒因此是正規化之後的離散度。** 實驗柱約 0.46，換算為下降約 54%，與正文「greater than 50%」一致。**但 n = 4–6 個腦、非參數檢定，所以這個百分比的精確度不應被過度引用**；可引用的是方向與量級。
- **對照一下圖 1B 會得到論文沒有並排的一筆換算。** 圖 1B 顯示 OK107 驅動的 VAChT^RNAi^ 把 anti-VAChT 免疫反應性壓到對照的約 39%（即下降約 61%）；本格顯示 R13F02 驅動的同一條 RNAi 讓功能反應降到約 46%。**兩個數字量級相近，但用的是不同驅動品系、不同讀數**，所以這只是量級上的一致，不是定量的對應。
- **圖說把比例尺寫成「5 µM」（濃度單位），應為 5 µm（長度單位）。** 單一來源自身的筆誤，記錄即可。

### 圖 5：降低 M4/6 的 nAChR 次單元同時損及氣味反應與氣味行為

![Figure 5：五個次單元的氣味誘發鈣反應與天真氣味趨避](../../assets/barnstedt2016-fig5.jpg)

<small>圖片出處：Barnstedt O, Owald D, Felsenberg J, et al. *Neuron* 89(6):1237–1247 (2016)，Figure 5。© 2016 The Authors，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4819445/)。</small>

> **原圖說（Figure 5）：** Reducing nAChR Subunit Expression in M4/6 MBONs Impairs Physiological and Behavioral Odor-Evoked Responses. (A) nAChR subunit expression is required for MCH- and OCT-evoked calcium transients in M4/6 neuron axons. Mean traces of activity evoked by 5 s of odor presentation, with SEM as shade (n = 9–16 from 5–10 animals). Head-fixed live flies carrying R21D02-GAL4-driven UAS-GCaMP6f show robust calcium responses to MCH and OCT odors that are impaired by expressing nAChR-directed RNAi. (B) Quantification of peak calcium responses in (A). MCH-evoked responses are significantly reduced in flies expressing UAS-*Dα1*^RNAi^, UAS-*Dα4*^RNAi^, UAS-*Dα5*^RNAi^, and UAS-*Dα6*^RNAi^ (n = 9–16, asterisk denotes p < 0.05, one-way ANOVA with Dunnett's multiple comparisons test). OCT-evoked responses are significantly reduced in flies expressing UAS-*Dα4*^RNAi^ and UAS-*Dα6*^RNAi^ (n = 9–16, asterisk denotes p < 0.05, one-way ANOVA with Dunnett's multiple comparisons test). (C) nAChR RNAi in M4/6 neurons phenocopies the behavioral consequence of neural blockade. Flies were given 2 min in a T maze to choose between a tube perfused with 1:1,000 MCH and another with clean air. VT1211-GAL4;UAS-*Dα1*^RNAi^, VT1211-GAL4;UAS-*Dα4*^RNAi^, VT1211-GAL4;UAS-*Dα5*^RNAi^, and VT1211-GAL4;UAS-*Dα6*^RNAi^ exhibit a significant preference toward MCH when compared to their two respective genetic control groups (n = 18–38, asterisk denotes p < 0.001, one-way ANOVA with Tukey's multiple comparisons test). Error bars in (B) and (C) represent SEM.

**圖說中譯：** 降低 M4/6 MBON 的 nAChR 次單元表現會損及生理與行為上的氣味誘發反應。(A) M4/6 神經元軸突中由 MCH 與 OCT 引起的鈣瞬變需要 nAChR 次單元的表現。圖為 5 秒氣味呈現所引起的活動平均軌跡，陰影為 SEM（n = 9–16，來自 5–10 隻動物）。帶有 R21D02-GAL4 驅動 UAS-GCaMP6f 的頭固定活果蠅，對 MCH 與 OCT 氣味有明顯的鈣反應，而表現針對 nAChR 的 RNAi 會損及這些反應。(B) (A) 中峰值鈣反應的定量。表現 UAS-*Dα1*^RNAi^、UAS-*Dα4*^RNAi^、UAS-*Dα5*^RNAi^ 與 UAS-*Dα6*^RNAi^ 的果蠅，MCH 引起的反應顯著降低（n = 9–16，星號代表 p < 0.05，單因子 ANOVA 加 Dunnett 多重比較檢定）。表現 UAS-*Dα4*^RNAi^ 與 UAS-*Dα6*^RNAi^ 的果蠅，OCT 引起的反應顯著降低（n = 9–16，星號代表 p < 0.05，單因子 ANOVA 加 Dunnett 多重比較檢定）。(C) 在 M4/6 神經元中做 nAChR RNAi，可以重現神經阻斷的行為後果。果蠅在 T 迷宮中有 2 分鐘可在一支通入 1:1000 MCH 的管與另一支通入乾淨空氣的管之間選擇。VT1211-GAL4;UAS-*Dα1*^RNAi^、VT1211-GAL4;UAS-*Dα4*^RNAi^、VT1211-GAL4;UAS-*Dα5*^RNAi^ 與 VT1211-GAL4;UAS-*Dα6*^RNAi^ 與各自的兩組遺傳對照相比，表現出顯著的 MCH 偏好（n = 18–38，星號代表 p < 0.001，單因子 ANOVA 加 Tukey 多重比較檢定）。(B) 與 (C) 的誤差棒為 SEM。

**解讀：**

- **A、B 兩格與 C 格用的不是同一條驅動品系，而圖說與正文都沒有提。** A、B 是 R21D02-GAL4（M4β＋M4β′＋M6，三型），C 是 VT1211-GAL4（M4β′＋M6，兩型）。兩條品系在庫內已經被仔細比對過（[[e-r21d02-gal4]]、[[e-vt1211]]：R21D02 ⊃ VT1211 ⊃ R66C08）。**所以「生理變差所以行為翻轉」這條因果鏈，中間換過一次細胞集合。**
- **生理的下降是部分的，行為卻是整個翻轉，而且四個有效次單元的行為效果幾乎一樣大。** 以 B 格的對照柱為基準換算（※ 全部從圖判讀）：MCH 的下降幅度是 Dα1 −27%、Dα4 −47%、Dα5 −37%、Dα6 −29%；而 C 格裡這四組相對於各自 UAS 對照的偏好指數位移是 +0.30、+0.31、+0.33、+0.31——**幾乎相同**。**換句話說，一個 27% 的生理下降與一個 47% 的生理下降，給出同樣大的行為翻轉。** 行為在這個區間內已經飽和，因此不能用行為效果去排序次單元的重要性。論文沒有做這個換算。
- **顯著與否不是單純跟著效應量走。** OCT 那一格：Dα1 −26%（不顯著）、Dα5 −26%（不顯著）、Dα6 −37%（顯著）、Dα4 −40%（顯著）、Dα3 −10%（不顯著）；MCH 那一格：Dα1 −27% 卻顯著。**同樣約 −27% 的下降，在 MCH 顯著、在 OCT 不顯著**，差別來自組內離散度與對照柱的高度（OCT 對照 2.16 高於 MCH 對照 1.78）。引用「Dα1 只影響 MCH」時要帶著這一點。
- **C 格的對照不是一根而是兩類，而灰柱彼此並不一致。** 黑柱是 VT1211-GAL4/+（約 −0.195），五根灰柱是各自的 UAS-RNAi/+（約 −0.175、−0.205、−0.09、−0.09、−0.135）。**Dα4 與 Dα5 的灰柱只有約 −0.09，比黑柱淺一半**，所以這兩組的「翻轉幅度」若以黑柱為基準會比以灰柱為基準大。論文用的是「與兩組對照相比」，這是對的作法；但正文把對照描述為「displayed MCH avoidance or **neutrality**」，而圖上五根灰柱全部為負、沒有一根跨到零以上。
- **Dα3 的實驗柱是 −0.045，不是零，也不是躲避。** 它沒有星號，而它與自己的灰柱（−0.205）之間的距離是 +0.16，約為其他四組的一半。**但這個 +0.16 不是一個「部分有效」的量化結果**——它只是兩根都未達顯著的柱子之差，表 1 那一欄已標 n.s.。**所以 Dα3 的正確敘述是「沒有達到顯著」，不是「完全沒有效果」**；而由於這條 RNAi 的敲低效率沒有驗證，陰性結果也不能回推到 Dα3 這個基因上。
- **A 格的軌跡只有一支比例尺（50% ΔF/F₀，2 秒），放在右下角。** 十二格共用它。對照組（＋）的 MCH 軌跡有一個明顯的雙峰（主峰之後約 1.5 秒出現第二個小峰）。**這個第二隆起不是對照組獨有的**：Dα1 與 Dα4 的 MCH 軌跡在主峰之後也看得到一個隆起，Dα6 是主峰之後接一段平台，只有 Dα3 與 Dα5 是單峰單調衰減。能說的是第二隆起的清晰度在各組之間不同，不是「只有對照組有」。**論文完全沒有提到這個波形差異**，B 格的峰值定量也抓不到它（峰值取氣味開始後 1–2 秒之內的最大值，第二個峰在窗外）。※ 推論：這有可能是 M4/6 收到的某個遲到成分，也可能只是呼吸或運動假影；本圖每格只畫一條平均軌跡、沒有個別樣本，分不開，本庫只記錄現象。

### 圖 6：sNPF 放大乙醯膽鹼引起的鈣瞬變

![Figure 6：ACh＋sNPF 與 ACh＋溶劑的比較](../../assets/barnstedt2016-fig6.jpg)

<small>圖片出處：Barnstedt O, Owald D, Felsenberg J, et al. *Neuron* 89(6):1237–1247 (2016)，Figure 6。© 2016 The Authors，CC BY-NC-ND 4.0 授權，整張原樣重製、未改作；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4819445/)。</small>

> **原圖說（Figure 6）：** sNPF Increases ACh-Evoked Calcium Transients in M4/6 Neurons. A total of 100 µM of ACh was applied through a micropipette onto the M4/6 dendrites, with either 100 µM sNPF or vehicle. Calcium transients were measured from M4/6 dendrites of R21D02-GAL4; UAS-GCaMP6f explant brains. (A and B) Mean calcium traces of ten trials from 24 brains per condition. (C) Overlaid mean traces from (A) ACh plus sNPF and (B) ACh plus vehicle. Shade represents SEM. (D) Mean peak calcium responses are significantly higher when ACh is coapplied with 100 µM sNPF than with vehicle (t[39.09] = 2.12, p < 0.05, unpaired t test with Welch's correction). Error bars represent SEM.

**圖說中譯：** sNPF 增強 M4/6 神經元中由乙醯膽鹼引起的鈣瞬變。以微吸管對 M4/6 樹突施加共 100 µM 的乙醯膽鹼，並搭配 100 µM sNPF 或溶劑。鈣瞬變量自 R21D02-GAL4; UAS-GCaMP6f 離體腦的 M4/6 樹突。(A 與 B) 每一條件 24 個腦、每腦十次試驗的平均鈣軌跡。(C) 將 (A) 乙醯膽鹼加 sNPF 與 (B) 乙醯膽鹼加溶劑的平均軌跡疊在一起。陰影為 SEM。(D) 乙醯膽鹼與 100 µM sNPF 共同施加時的平均峰值鈣反應，顯著高於與溶劑共同施加時（t[39.09] = 2.12，p < 0.05，Welch 校正的非配對 t 檢定）。誤差棒為 SEM。

**解讀：**

- **D 格的兩群點幾乎完全重疊，效果落在群的平均上而不是群的分離上。** 加 sNPF 組平均約 1.06、加溶劑組約 0.79（※ 從圖判讀、像素量測），差約 0.27，相當於 **約三成**——以這兩個值直接相除是 +34%，但兩個平均各有約 ±0.03 的判讀誤差，百分比因此落在 +26% 到 +43% 之間，**不要當成定值引用**；但兩群的個別點都從約 0.3 延伸到 1.7–2.4。**所以這是一個「平均提高」的結果，不是「每個腦都變大」的結果**，也不能用來預測單一突觸上的效果大小。
- **自由度洩漏了組間變異的不等。** Welch 校正後 t 的自由度是 39.09，而兩組各 24 個腦時未校正的自由度是 46。自由度被扣掉近 7，表示兩組的變異數明顯不等——從 A、B 兩格也看得出來：A 格（加 sNPF）的軌跡散開得比 B 格大。這是圖說裡沒有解釋、但資料本身交代了的一點。
- **這是非配對設計，而本篇其他地方證明了腦與腦的差異很大。** 兩組是兩批不同的腦。圖 3、圖 4C 顯示同一條件下不同腦的反應可差五到七倍，而本實驗的效應量只有約三成。**同一套吸管方法本來可以在同一個腦上先後噴兩種溶液（圖 4 就是這樣做前後比較的），論文沒有說明為何改成非配對。**
- **作者自己的措辭是「likely facilitating」，引用時不要升級。** 原文逐字 "supporting a likely facilitating interaction between the slow- and fast-acting transmitters"。討論裡進一步寫 "Our data **raise the possibility** that coreleased sNPF **may** facilitate ACh-evoked responses"。**本篇沒有證明 sNPF 真的在生理狀況下被共同釋放並作用於 M4/6**——它證明的是外加的 sNPF 會放大外加的乙醯膽鹼的效果。
- **作用部位分不開。** 吸管噴在 M4/6 樹突區，而那個區域同時有 KC 的末梢與 MBON 的樹突。sNPF 在果蠅嗅覺感覺神經元上做的是自分泌式的**突觸前**促進（引 Root et al. 2011）；本實驗無法區分放大發生在 KC 末梢還是 MBON 樹突。作者在討論裡提到 sNPF 在幼蟲運動神經元上反而降低靜止膜電位（引 Vecsey et al. 2014），所以方向也不是普遍的。
- **A、B 兩格各畫了 24 條線，但看起來不到 24 條。** 部分軌跡重疊在基線附近。C 格的疊圖才是這一組資料的正確讀法：兩條平均曲線的形狀幾乎一樣，只有高度差。**也就是說 sNPF 改變的是幅度，不是動力學**——論文沒有明說這一點，而它對機制有意義（若 sNPF 改的是受體去敏感或通道開放時間，動力學通常會跟著變）。

---

## 表

### 表 1：五個 nAChR 次單元的三欄對照（本頁重製圖 5B、5C 並補上換算）

| 次單元 | MCH 峰值 ΔF/F₀ | 相對對照 | OCT 峰值 ΔF/F₀ | 相對對照 | 行為偏好指數 | 與自身 UAS 對照的位移 |
|---|---:|---:|---:|---:|---:|---:|
| 對照（＋） | 1.78 | — | 2.16 | — | −0.195（VT1211/+） | — |
| Dα1 | **1.30** * | −27% | 1.59 | −26%（n.s.） | **+0.125** * | +0.30 |
| Dα3 | 1.74 | −2%（n.s.） | 1.95 | −10%（n.s.） | −0.045（n.s.） | +0.16（n.s.） |
| Dα4 | **0.95** * | −47% | **1.29** * | −40% | **+0.22** * | +0.31 |
| Dα5 | **1.12** * | −37% | 1.60 | −26%（n.s.） | **+0.235** * | +0.33 |
| Dα6 | **1.27** * | −29% | **1.36** * | −37% | **+0.17** * | +0.31 |

> 峰值與偏好指數為 ※ 從圖判讀（圖 5B、5C，300 dpi 整頁渲染），誤差約 ±0.03 ΔF/F₀ 與 ±0.015 PI；星號與 n.s. 照論文的標示。**生理與行為用的不是同一條驅動品系**：生理為 R21D02-GAL4（三型），行為為 VT1211-GAL4（兩型）。「與自身 UAS 對照的位移」＝實驗柱 − 同一組的灰色 UAS-RNAi/+ 柱（灰柱依序約 −0.175、−0.205、−0.09、−0.09、−0.135）。**最後一欄是本頁補的，論文沒有並列**——它顯示四個有效次單元的行為效果幾乎相同（+0.30 到 +0.33），而它們的生理效果相差近兩倍（−27% 到 −47%）。

### 表 2：微陣列的 ChAT 與 VAChT 訊號（本頁重製正文括號內的數值並補上差值）

| 基因 | γ | α′β′ | αβ | 腦的其他部分 | αβ 與 rest 的差 | 論文的結論 |
|---|---:|---:|---:|---:|---:|---|
| ChAT | 8.83 | 8.43 | 6.74 | 8.86 | **−2.12** | 「not lower than elsewhere」，依據 all p > 0.05 |
| VAChT | 7.27 | 5.94 | 5.89 | 7.00 | **−1.11** | 同上 |

> 數值照抄自正文（PDF 第 3 頁）。**「αβ 與 rest 的差」一欄是本頁補的。** 論文沒有說明這組值的尺度（微陣列訊號慣用對數尺度，但本篇未標），沒有給樣本數，也沒有給檢定統計量；所以 −2.12 究竟代表幾倍，本庫無法換算：？待查。**重點不在倍數而在論證形式**——以 p > 0.05 支持「不低於」，等於把沒有偵測到差異讀成沒有差異，而兩個 αβ 的值都是四欄中最低的。

### 表 3：各實驗用的驅動品系、鈣指示劑與關鍵參數（本頁依方法節與六張圖說重製）

| 實驗 | KC 側 | MBON 側 | 鈣指示劑 | 關鍵參數（濃度、刺激強度） | 樣本數 |
|---|---|---|---|---|---:|
| 抗體染色與定量（圖 1A、1B） | OK107-GAL4＋ChAT/VAChT RNAi | — | — | anti-ChAT 1:100、anti-VAChT 1:1000 | n = 3–9 |
| 3 分鐘嫌惡記憶（圖 1C） | OK107-GAL4＋RNAi | — | — | 12 × 90 V 電擊、間隔 5 s | n = 6 |
| 候選傳遞物質篩選（圖 2D） | — | R21D02-GAL4 | **GCaMP5** | 各 1 mM | 5 腦 × 10 試驗 |
| 乙醯膽鹼劑量反應（圖 2E） | — | R21D02-GAL4 | **GCaMP5** | 10⁻⁵ 至 10⁻¹ M | 5 腦／濃度 |
| 菸鹼與蕈毒鹼（圖 2F、2G） | — | R21D02-GAL4 | **GCaMP6f** | 1、10、100 µM | 3 腦／條件 |
| 多型 MBON 的乙醯膽鹼反應（圖 3） | — | R39A05、R56F01、R66C08、MB549C、R24H08、MB112C | GCaMP6f | 1 mM | 3 腦／基因型 |
| 光遺傳＋拮抗劑（圖 4A–4F） | 247-LexA::VP16＋lexAop-CsChrimson | R21D02-GAL4 | GCaMP6f | mecamylamine 250 µM（另有 100 µM 見 S5） | 5 腦／條件 |
| 光遺傳＋VAChT 敲低（圖 4G–4J） | **R13F02-GAL4**＋UAS-CsChrimson＋UAS-VAChT^RNAi^ | **R15B01-LexA** | lexAop-GCaMP6f | 200 ms 紅光、0.85 mW/mm² | 4–6 腦 |
| 活體氣味反應（圖 5A、5B） | — | **R21D02-GAL4**＋nAChR RNAi | GCaMP6f | 5 s 氣味 | n = 9–16（5–10 隻） |
| 天真氣味趨避（圖 5C） | — | **VT1211-GAL4**＋nAChR RNAi | — | MCH 1:1000，2 分鐘 | n = 18–38 |
| sNPF 共施加（圖 6） | — | R21D02-GAL4 | GCaMP6f | ACh 100 µM＋sNPF 100 µM | 24 腦／條件 |

> 由方法節與各圖圖說逐項讀出。**粗體標出三處最容易被略過的切換**：圖 2 內部換過鈣指示劑；圖 4 的兩套實驗把 GAL4／LexA 的角色對調；圖 5 的生理與行為換過 MBON 驅動品系。本表所有數字已登記於 [[numbers]]。

---

## 相關

- [[numbers]] — 本篇貢獻的數字：微陣列的 ChAT／VAChT 四欄值、五個 nAChR 次單元的氣味反應與行為偏好、mecamylamine 的兩個濃度、嫌惡訓練參數（12 × 90 V）、六張圖的 n。
- **直接接續的庫內頁面**：[[e-nachr]]（本篇是庫內第一篇把 nAChR 次單元逐一降低並同時量生理與行為的來源）、[[e-kenyon-cell]]（膽鹼性身分的出處）、[[c-kc-mbon-plasticity]]、[[c-neurotransmitter-prediction]]（本篇是 KC 這一格的實測對照）、[[e-mecamylamine]]（2026-12-06 因本篇開頁）。
- **同一實驗室、同一套工具**：[[s-owald-2015-mbon-activity-behavior]]（本篇的行為對照基準）、[[s-perisse-2016-feedforward-inhibition-toggle]]、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-pribbenow-2022-postsynaptic-plasticity]]（用同一批 nAChR RNAi 品系）。
- **品系與工具頁**：[[e-ok107-gal4]]、[[e-r13f02]]、[[e-r21d02-gal4]]、[[e-vt1211]]、[[e-mb112c]]、[[e-mb011b]]、[[e-gcamp]]、[[e-cschrimson]]、[[e-t-maze]]、[[e-canton-s]]、[[c-ex-vivo-explant]]、[[c-performance-index]]。
- **MBON 型別頁**：[[e-mbon]]、[[e-mbon-beta2mp]]、[[e-mbon-gamma5beta2a]]、[[e-mbon-alpha2sc]]、[[e-mbon-gamma1pedc]]、[[e-mbon-v2-cluster]]。
- **與 [[syn-contradictions]] 1.24 的關係**：該條的「本庫無法排除的那一半」明寫待補的是本篇。**本次收錄的核對結果是：本篇不提供單獨操弄 M6 的行為證據**——R66C08-GAL4（只標 M6）在本篇只用於圖 3C 的離體成像，全部行為實驗都用 VT1211-GAL4（M4β′＋M6 兩型）。因此 Felsenberg 2018 所引的兩篇文獻（Owald 2015 與本篇）都不支持「只降低 M6 就足以翻盤」。該條的待補項已填，但**是否改判為「轉述時的過度簡化」仍待使用者裁決**。
- 待開頁面：`e-chat`（乙醯膽鹼合成酵素）、`e-vacht`（囊泡乙醯膽鹼轉運蛋白）、`e-snpf`、`e-247-lexa`、`e-r15b01-lexa`、`e-r39a05-gal4`、`e-r56f01-gal4`、`e-r66c08-gal4`、`e-r24h08-gal4`、`e-mb549c`、[[e-ttx]]、`e-hexamethonium`、`e-methyllycaconitine`、`e-nicotine`、`e-muscarine`、`c-cholinergic-transmission`、`c-neuropeptide-corelease`、`c-pressure-ejection-pharmacology`

## 出處

Barnstedt, O., Owald, D., Felsenberg, J., Brain, R., Moszynski, J.-P., Talbot, C. B., Perrat, P. N., & Waddell, S. (2016). Memory-Relevant Mushroom Body Output Synapses Are Cholinergic. *Neuron*, 89(6), 1237–1247. https://doi.org/10.1016/j.neuron.2016.02.015

本篇為 CC BY-NC-ND 4.0 開放取用（© 2016 The Authors）。**該授權禁止改作**，所以本頁的六張圖一律整張原樣重製、未裁分格、未改色、未加標註，每張圖下方標明出處與授權。本庫依規定只給全文連結、不散布 PDF。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC4819445/ 免費閱讀。
