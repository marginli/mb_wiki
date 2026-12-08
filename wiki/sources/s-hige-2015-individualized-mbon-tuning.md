---
title: "Plasticity-driven individualization of olfactory coding in mushroom body output neurons"
citation: "Nature 526(7572):258–262 (2015). doi: 10.1038/nature15396 [全文（PMC 作者稿，免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC4860018/)"
created: 2026-12-02
updated: 2026-12-09
tags: [source, active, mb-odor-coding, mb-learning]
confidence: high
---
<!-- 本機 PDF：papers/2015-Plasticity-driven%20individualization%20of%20olfactory%20coding%20in%20mushroom%20body%20output%20neurons.pdf -->

# Plasticity-driven individualization of olfactory coding in mushroom body output neurons

**由可塑性驅動的嗅覺編碼個體化，發生在蕈狀體輸出神經元**

| 項目 | 內容 |
|---|---|
| **出處** | Nature 526(7572):258–262 (2015). doi: 10.1038/nature15396 [全文（PMC 作者稿，免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC4860018/) |
| 日期 | 刊期 2015-10-08（PDF 印「Nature. 2015 October 8; 526(7572): 258–262」）；**投稿／修訂／接受日期未印在 PDF 上**（已 grep `Received`、`Accepted`、`Revised`，零命中）。PMC 自 2016-05-07 起開放 |
| 通訊作者 | Glenn C. Turner，turner@cshl.edu（PDF 只印這一位，只有英文名） |
| 作者 | 共 4 人：Toshihide Hige¹、Yoshinori Aso²、Gerald M. Rubin²、Glenn C. Turner¹˒\*。無共同第一作者標示。**分工（PDF 逐字）**：Hige 與 Turner 設計實驗，Aso 與 Rubin 協助；**Hige 一個人做完全部成像與電生理實驗以及全部資料分析**；Aso 與 Rubin 建立果蠅品系、收集 MBON 的解剖資料；Hige 與 Turner 撰稿 |
| 機構 | ¹Cold Spring Harbor Laboratory, Cold Spring Harbor, NY 11724, USA；²Janelia Research Campus, Howard Hughes Medical Institute, 19700 Helix Drive, Ashburn, VA 20147, USA |
| 資料庫 | **本篇自己沒有公開資料庫或程式碼連結**（分析以 MATLAB R2008b 自寫程式完成）；Extended Data Fig 5a 引用了別人的資料庫（Chiang 2011 的 FlyCircuit）。split-GAL4 品系的表現圖樣指向 http://www.janelia.org/split-gal4 |
| 補充資料 | **本 PDF 就是完整版**：Extended Data Figure 1–9 與 Extended Data Table 1 全部含在這 29 頁裡，本庫已逐一讀過。**唯一例外**：以 Euclidean distance 重做的統計、以及 Extended Data Fig 8e 的那一個例外，都標 data not shown，無從檢查 |
| 經費 | NIH R01 DC010403-01A1（Turner）；日本學術振興會海外特別研究員、上原記念生命科學財團（Hige 部分支持）。**未印利益衝突聲明**（已 grep `competing`，零命中） |

> 與本庫有關的作者：**四位全部是庫內熟面孔。** Toshihide Hige 與 Glenn C. Turner 另有同年的 [[s-hige-2015-heterosynaptic-plasticity]]（*Neuron*，本頁以下稱「同年的 Neuron 篇」）；Yoshinori Aso 與 Gerald M. Rubin 是 [[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-aso-2023-upwind-neurons]] 的作者。**本篇用的 split-GAL4 品系就是 Aso 2014a 建立的那一套**，而本篇量的是那套品系所定義的 MBON 在氣味反應上長什麼樣。
>
> 付費期刊（版權屬 Springer Nature）。本機 PDF 是 **NIH 作者稿**（PMC4860018，29 頁），**不是出版社排版版**。PDF 首頁印的使用條款原文：「Users may view, print, copy, and download text and data-mine the content in such documents, for the purposes of academic research, subject always to the full Conditions of use: http://www.nature.com/authors/editorial_policies/license.html#terms」。**本庫不散布全文 PDF**；本頁的圖擷取自原文，以教學與評論目的整張引用，逐圖標明出處與版權。

---

## 為什麼重要

**這一篇把「稀疏編碼」這條路走到了盡頭，然後告訴我們盡頭的另一邊長什麼樣。**

嗅覺迴路一路往上，每一層都把氣味表徵變得更稀疏、更專一：觸角上的受器神經元反應很寬，投射神經元窄一點，到了 2,000 餘顆 Kenyon 細胞（KC）這一層，一個氣味只點亮其中百分之幾，而且不同氣味點亮的幾乎不重疊（見 [[c-sparse-coding]]）。庫內有多篇量過這一層。**但 KC 之後呢？** 2,000 顆 KC 全部收斂到只有約 35 顆輸出神經元（MBON，22 型）身上——**收斂比約 57:1**。本篇是第一次把這一層的氣味反應整個量出來，而答案是：**稀疏化在這裡結束了**。MBON 反應寬、彼此高度相關，而且相關的方式與它們收哪一種 KC、放什麼神經傳導物質、投射到哪裡都沒有關係。

**第二件事更出人意料：同一顆可以逐一指認的 MBON，在不同果蠅身上的氣味反應不一樣。** 這在前面幾層是不成立的——投射神經元的氣味反應在個體之間相當刻板。而且本篇用一個漂亮的對照排除了「這只是上游抽籤的結果」：**同一隻果蠅左右兩側的同一顆 MBON，反應幾乎相同；不同果蠅的同一顆，反應可以完全不同。** 隨機接線解釋不了這種「左右一致、個體之間不一致」的模式，因為左右腦的接線是各自獨立抽的。

**第三件事把前兩件連起來：這個個體差異需要 `rutabaga`。** 在 `rutabaga` 突變果蠅裡，個體之間的差異大幅消失——不是變得更亂，而是**變得更像**。`rutabaga` 是果蠅學習記憶研究裡最老的一個基因（見 [[e-rutabaga]]、[[c-camp-signaling]]），而它在這裡的角色不是「形成某一段記憶」，而是**讓每一隻果蠅的輸出迴路長成自己的樣子**。

**對本庫而言，這一篇補上了 [[t-stereotypy-to-individualization]] 整條線的終點。** 該頁從 Aso 2014a 的「入口層刻板、萼部把秩序丟掉、下游必須重建秩序」出發，一路追到「重建出來的秩序在每一隻果蠅身上不一樣」——而那一端在此之前**庫內沒有第一手證據**，全靠 [[s-aso-2014-mb-architecture]] 與 [[s-hige-2015-heterosynaptic-plasticity]] 的轉述。本篇就是被轉述的那一篇。

---

## 論文摘要（原文與中譯）

> **原文：** Although all sensory circuits ascend to higher brain areas where stimuli are represented in sparse, stimulus-specific activity patterns, relatively little is known about sensory coding on the descending side of neural circuits, as a network converges. In insects, mushroom bodies (MBs) have been an important model system for studying sparse coding in the olfactory system, where this format is important for accurate memory formation. In *Drosophila*, it has recently been shown that the 2000 Kenyon cells (KCs) of the MB converge onto a population of only 35 MB output neurons (MBONs), that fall into 22 anatomically distinct cell types. Here we provide the first comprehensive view of olfactory representations at the fourth layer of the circuit, where we find a clear transition in the principles of sensory coding. We show that MBON tuning curves are highly correlated with one another. This is in sharp contrast to the process of progressive decorrelation of tuning in the earlier layers of the circuit. Instead, at the population level, odor representations are reformatted so that positive and negative correlations arise between representations of different odors. At the single-cell level, we show that uniquely identifiable MBONs display profoundly different tuning across different animals, but tuning of the same neuron across the two hemispheres of an individual fly was nearly identical. Thus, individualized coordination of tuning arises at this level of the olfactory circuit. Furthermore, we find that this individualization is an active process that requires a learning-related gene, *rutabaga*. Ultimately, neural circuits have to flexibly map highly stimulus-specific information in sparse layers onto a limited number of different motor outputs. The reformatting of sensory representations we observe here may mark the beginning of this sensory-motor transition in the olfactory system.

**中譯：** 所有感覺迴路都往更高階的腦區上行，刺激在那裡以稀疏、刺激專一的活動模式被表徵；但對於迴路的下行側——也就是網路開始收斂的那一側——的感覺編碼，我們所知相對很少。在昆蟲中，蕈狀體一直是研究嗅覺系統稀疏編碼的重要模型系統，而這種編碼格式對於準確形成記憶很重要。在果蠅中，最近有研究指出蕈狀體的 2000 顆 Kenyon 細胞（KC）收斂到只有 35 顆蕈狀體輸出神經元（MBON）所構成的族群上，後者分為 22 個解剖上可區分的細胞型別。在此我們提供迴路第四層嗅覺表徵的第一份完整圖像，並在該處發現感覺編碼原則出現明顯的轉換。我們顯示 MBON 的反應曲線彼此高度相關，這與迴路較早幾層中反應逐步去相關的過程形成鮮明對比。取而代之的是，在族群層次上，氣味表徵被重新格式化，使得不同氣味的表徵之間出現了正相關與負相關。在單細胞層次上，我們顯示可被唯一指認的 MBON 在不同個體之間展現出極為不同的反應特性，但同一隻果蠅左右兩個腦半球中同一顆神經元的反應幾乎完全相同。因此，反應特性的個體化協調，是在嗅覺迴路的這一層出現的。此外，我們發現這個個體化是一個主動的過程，需要一個與學習有關的基因 *rutabaga*。歸根究柢，神經迴路必須能彈性地把稀疏層中高度刺激專一的訊息，映射到數量有限的不同運動輸出上。我們在此觀察到的感覺表徵重新格式化，可能標誌著嗅覺系統中這個感覺—運動轉換的起點。

---

## 科普文

**一隻果蠅的腦裡，有一顆神經元叫 α2sc。** 左邊一顆、右邊一顆，就這樣，不多不少。它的位置、形狀、樹突伸進蕈狀體的哪一格、軸突送到哪裡，每一隻果蠅都一樣——在解剖學上，它是一顆可以被唯一指認的細胞。

**那麼，給同一個氣味，不同果蠅的 α2sc 應該有一樣的反應嗎？** 直覺會說應該。畢竟它是同一顆細胞，收的是同一個腦區的輸入，而且嗅覺系統前面幾層確實如此：負責把氣味從觸角送進腦裡的投射神經元，哪一條對哪些氣味有反應，每隻果蠅都相當一致。

**本篇的答案是：不一樣，而且差得很多。** 五隻果蠅的 α2sc，對同一組氣味給出五條幾乎不相干的反應曲線——在本篇量過的 17 型 MBON 裡，α2sc 是個體差異最大的那一個。

**接著是全篇最關鍵的那個對照。** 如果這種差異只是「上游接線本來就是隨機抽的、每隻果蠅抽到不一樣」，那麼**同一隻果蠅的左右兩顆 α2sc 也應該不一樣**，因為左右腦的接線應該是各自獨立長出來的（這是論文反證法的前提；左右接線到底一不一樣，至今沒有人量過）。作者於是把同一隻果蠅的左右兩側分別測一遍——**結果左右兩側幾乎一模一樣**。

這就把「隨機接線」這個解釋排除了。個體差異不是抽籤抽出來的，**它是一個在兩側之間協調過的東西，而協調的依據只能是這隻果蠅自己的經歷**：左右兩顆細胞唯一共享的，就是它們長在同一隻果蠅身上、聞過同樣的氣味、經歷過同樣的事。

**那麼差異是在哪一步產生的？** 作者往上游追了一層。既然 MBON 的樹突佈滿整個蕈狀體葉、看起來是在收「全部 KC 的總和」，那會不會是 KC 這一層的總輸出本來就因蠅而異？**量下來不是**：同一塊區域的 KC 軸突束，總體反應在不同果蠅之間相當一致。**上游一致、下游不一致**，問題就出在中間那一步。

**於是作者做了這篇最辛苦的實驗：同時插兩根電極。** 一根插進一顆 α/β KC、一根插進 α2sc，看前者放電時後者有沒有反應。24 對裡只有 7 對有興奮性連結，其中只有 5 對看得出是直接的——**連結機率不到三成**。而從解剖上看，每一顆 KC 的軸突都從 α2sc 的樹突叢中穿過去。**「看起來連在一起」與「功能上連在一起」差了一個數量級**，而 α2sc 就是從這些被選過的少數 KC 身上，讀出屬於自己這隻果蠅的那一份資訊。

**最後一步是問：是什麼在選？** 作者試了 `rutabaga`——一個合成 cAMP 的酵素，果蠅學習記憶研究裡最老的基因之一，1980 年代就因為「學不會」的突變體被找出來。**在 `rutabaga` 突變果蠅裡，果蠅之間的差異大幅消失了。** 注意消失的方向：不是變得更亂，而是**變得更像**——突變果蠅的 α2sc 彼此之間的反應相關性，從對照組的約 0.15 升到約 0.6，幾乎和同一隻果蠅左右兩側的 0.62 一樣高。

**換句話說，「每一隻果蠅不一樣」不是接線時的誤差，而是一個需要花力氣維持的狀態。** 把負責可塑性的那個酵素拿掉，果蠅就退回「大家都差不多」。

**還有一件事值得單獨記住，因為它改變了我們對這一層的看法。** 把 17 型 MBON 的反應放在一起看，它們彼此高度相關——**稀疏、互不重疊的編碼在 KC 那一層就結束了**。但這不代表資訊被丟掉：在 MBON 這一層，不同氣味之間開始出現**負相關**，而這在 KC 那一層幾乎看不到。而且兩群在編碼空間裡離得最遠、從來不會被混淆的氣味，恰好是**蘋果醋與酵母**（果蠅喜歡的食物氣味）和 **CO₂ 與香茅**（已知的驅避劑）。**MBON 不再告訴你「這是哪一個氣味」，而開始告訴你「這一類氣味和那一類氣味是相反的」。**

**這份「完整圖像」有多完整，值得說清楚。** 作者用 Aso 2014a 建立的那一套 split-GAL4 品系，一型一型地把鈣指示劑 GCaMP5 裝進去，用雙光子顯微鏡在活果蠅身上拍 10 個氣味的反應，**一共量到 17 型（或型別組合），涵蓋 22 型中的 19 型**。每一型 5 隻果蠅。沒有量到的三型是因為找不到夠專一的品系。

**但有一個限制要先知道，因為它影響整篇的第一個結論。** 要比較「KC 這一層稀疏、MBON 這一層不稀疏」，最好是在同一隻果蠅身上同時量兩層——**本篇做不到**。MBON 這一邊，一隻果蠅通常只能量一型，所以作者把 17 隻果蠅的資料拼成一隻「虛擬果蠅」再做族群分析；KC 那一邊則是一隻果蠅就能一次拍到一兩百顆細胞的真實族群。**兩邊用的鈣指示劑也不同**（KC 的細胞體用 GCaMP6f，MBON 與 KC 軸突用 GCaMP5），氣味濃度與氣流在不同批實驗裡也不完全一樣。作者自己檢查過「拼虛擬果蠅」這一步會不會出問題——他們把兩個 split-GAL4 品系合起來、在同一隻果蠅裡同時量兩型 MBON，發現同一隻裡的兩型並沒有比不同隻之間更相關，所以拼接是合理的。**本庫把這一條記在這裡，是因為它是「稀疏化在 MBON 結束」這個結論唯一的弱點，而論文把檢查寫在補充圖裡。**

**最後留一句給最容易被誤讀的地方。** 本篇說的是「同一顆 MBON 在不同果蠅身上反應不同」，**不是**「蕈狀體輸出是隨機的」。整個族群的分工（哪一格對應趨近、哪一格對應迴避）在不同果蠅身上是一致的——那一層的刻板性由 [[s-aso-2014-mbon-valence]] 量過——**不過要精確一點：那一篇量的是「每一型被活化時推動趨近還是迴避」，而且是一群果蠅的平均，並沒有量過跨個體的一致性。** 總之：**刻板的是地圖，個體化的是地圖上的細節。**

---

## 專業文

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **MBON（蕈狀體輸出神經元）**：樹突伸進蕈狀體的葉、軸突送到葉外的細胞。本篇沿用 [[s-aso-2014-mb-architecture]] 的定義：**21 型來自葉、1 型來自萼，共 22 型、約 35 顆**（見 [[e-mbon]]）。本篇依樹突所在的區室命名（α1、γ5β′2a 等）。
- **反應曲線（tuning curve）**：一顆細胞對一組氣味各自反應多強，排成一條曲線。
- **去相關（decorrelation）**：不同細胞的反應曲線彼此愈不相似，族群能攜帶的訊息愈不冗餘。本篇所說的「編碼原則轉換」就是指**這個過程在 MBON 這一層停住了**。
- **生命期稀疏度（lifetime sparseness）**：一顆細胞只對少數氣味反應的程度，0 到 1，愈大愈專一。
- **虛擬果蠅（virtual fly）**：把不同果蠅身上量到的不同型 MBON 湊成一組，當成「一隻果蠅的 MBON 族群」來做族群分析。本篇的 MBON 族群分析全部建立在這個構造上。
- **輪廓值（silhouette value）**：分群品質的指標，−1 到 1。同群內距離小、與鄰群距離大時接近 1。
- **k-means 分群**：把資料點分成 k 群、使各點到自己群心的總距離最小的演算法。本篇用它來問「MBON 空間裡實際上有幾團氣味」。
- **`rutabaga`（rut）**：合成 cAMP 的腺苷酸環化酶，果蠅學習記憶最早的突變體之一（見 [[e-rutabaga]]、[[c-camp-signaling]]）。本篇用的是 `rut2080`，而且利用 `rutabaga` 在 X 染色體上這一點，只取半合子雄蠅。
- **mecamylamine**：膽鹼性傳導的阻斷劑。本篇在雙電極實驗中加它，用意是把與這一對細胞無關的網路活動壓下去，讓弱連結比較容易被看見。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值。

### 一、概述

**主要問題：** 嗅覺訊息一路被稀疏化到 KC 這一層之後，在網路開始**收斂**的下一層（KC → MBON）會變成什麼樣子？以及，同一型 MBON 在不同個體之間是不是同一個東西？

**重要性：** 2,000 餘顆 KC 收斂到約 35 顆 MBON 上（**約 57:1**），而行為選擇最終要由這 35 顆的活動決定。**稀疏、互不重疊的 KC 編碼很適合「分辨」，卻不適合「決定要做什麼」**——後者需要的是把成千上萬種氣味歸併成少數幾類。本篇量的就是這個歸併發生在哪裡、長什麼樣。對本庫而言，它同時是 [[t-stereotypy-to-individualization]] 的終點、[[c-sparse-coding]] 的邊界，以及 [[c-kc-mbon-plasticity]] 的另一個切面——**同年的 Neuron 篇問「學習怎麼改這個突觸」，本篇問「這個突觸本來就長得因蠅而異」**。

**發表當時的領域現狀（2015 年）：** 稀疏編碼在 KC 這一層已被反覆量過（Perez-Orive 2002、Turner 2008、Honegger 2011（＝ [[s-honegger-2011-sparse-coding-population]]，2026-12-09 收錄）、Campbell 2013，其中 Honegger 2011 與 Campbell 2013 來自本篇通訊作者 Turner 的實驗室，Turner 2008 則是他在 Laurent 實驗室時的第一作者論文），而稀疏性對學習的重要性由 Lin 2014 建立。MBON 這一層的解剖學則剛由 [[s-aso-2014-mb-architecture]]（2014）定義出 22 型與配套的 split-GAL4 工具。**本篇就是把那套剛出爐的工具拿去做生理學。**

### 二、方法

```mermaid
flowchart TD
  A["果蠅：室溫、玉米粉培養基<br/>羽化後 2–5 天<br/>**除特別註明外全部用雌蠅**"] --> B{"三套實驗"}
  B --> C["鈣成像（主力）"]
  B --> D["單電極全細胞記錄"]
  B --> E["雙電極全細胞記錄"]
  C --> C1["MBON：Aso 2014a 的 split-GAL4 一系列<br/>驅動 **UAS-GCaMP5**<br/>→ 17 型／型別組合，涵蓋 22 型中的 19 型，每型 5 隻"]
  C --> C2["KC 細胞體：**OK107-GAL4 ＋ UAS-GCaMP6f**<br/>KC 軸突（α2 區）：OK107 ＋ **GCaMP5**"]
  C --> C3["rut 實驗：rut2080 雌 × UAS-GCaMP5; MB080C 雄<br/>→ 取 **rut2080 半合子雄蠅**（rutabaga 在 X 染色體上）"]
  C1 --> F["雙光子 920 nm、6–10 mW<br/>40× 0.8 NA 水鏡<br/>300 × 300 像素、約 4 Hz<br/>每次試驗 20 秒、刺激在第 8 秒"]
  C2 --> F
  C3 --> F
  F --> G["10 個氣味（＋空氣）<br/>偽隨機順序、同一氣味不連續出現<br/>每氣味 4–7 次試驗、試驗間隔 25 秒"]
  G --> H["反應量＝ΔF/F 曲線下面積<br/>（刺激開始到結束後 5 秒）"]
  D --> D1["MZ160-GAL4 ＋ UAS-2eGFP 標 α2sc<br/>電極 4–5 MΩ、保持在約 −60 mV（⚠️ 原文印的是「held at around 60 mV」，漏了負號；下一句寫的是注入超極化電流，所以實際是 −60 mV）"]
  E --> E1["α/β KC（c739）＋ α2sc（MZ160）同時記錄<br/>KC 電極 6–7 MΩ<br/>**浴液加 100 μM mecamylamine**<br/>對 KC 注電流 25.2 ± 5.5 pA、175 ± 9.0 ms<br/>誘發 10.6 ± 0.8 個動作電位"]
  E1 --> E2["每一對記 51 ± 4 次試驗<br/>以 t 檢定（p < 0.05）判定有無連結<br/>**事後以 biocytin 免疫染色確認細胞身分，標錯的一律丟棄**"]
```

**要先講清楚的三個設計選擇，因為它們決定了結論能撐多重。**

**其一，MBON 的族群分析建立在「虛擬果蠅」上。** 一隻果蠅通常只能量一型 MBON，所以 17 型的資料來自 17 隻果蠅，拼成一組當作族群；而 KC 那一邊是同一隻果蠅裡同時拍到的 141–237 顆真實細胞。**這個不對稱是全篇第一個結論（「MBON 彼此高度相關」）唯一的結構性弱點，而作者自己做了檢查**：把 MB319C ＋ MB080C（α1 ＋ α2sc）、MB319C ＋ MB434B（α1 ＋ β1 ＋ γ4）等組合起來（⚠️ **α1 的品系在論文裡有兩個名字**：Extended Data Table 1 寫 MB310C、Extended Data Fig 6 寫 MB319C，論文沒有說明；庫內另有 [[e-mb310c]] 一頁），在同一隻果蠅裡同時量兩到三型，比較「同一隻之內的跨型相關」與「不同隻之間的跨型相關」——**四種組合沒有一種達到顯著差異**（Mann-Whitney U 檢定，Extended Data Fig 6）。所以拼虛擬果蠅不會憑空製造相關。**本庫接受這個辯護，但要指出它的方向——而且這個方向論文自己就寫明了**：Extended Data Fig 6 的圖說是「Although within-fly correlations **tended to be slightly higher** than across-fly correlations, none of the four cases was significant」。**所以「同一隻之內本來就有微弱的跨型結構、只是檢定力不足以看出來」這個可能性是論文承認的，不是本庫發現的**；而四種組合的 p 值論文一個都沒有給（只寫 none was significant），各組的樣本數也沒有寫在圖說裡（`？待查`）。

**其二，比較的兩層用了不同的指示劑與不同的部位。** KC 細胞體用 **GCaMP6f**，MBON 與 KC 軸突用 **GCaMP5**；MBON 量的是樹突或軸突（視哪裡能把訊號分離出來而定，逐型列在 Extended Data Table 1），KC 量的是細胞體。**作者對「樹突對軸突」這一層做了檢查**（五型、10 顆細胞，軸突與樹突的相關 **r ＝ 0.92 ± 0.013**，峰度無差異 p ＝ 0.16，Extended Data Fig 1），**但沒有檢查 GCaMP5 對 GCaMP6f**。兩代指示劑的動力學與飽和度不同，而本篇的核心比較正是「KC 稀疏、MBON 不稀疏」（見「問題與限制」第 2 條）。

**其三，氣味濃度與氣流在不同批實驗之間不同。** 圖 1–3a 用 10% 稀釋、0.4 L/min；其餘實驗用 5% 稀釋、1 L/min。CO₂ 一律 1%。電生理另用一套只做一次空氣稀釋的系統，以光離子偵測器（PID）校到與 5% 等效。**所以圖 3a（各型的跨蠅相關）與圖 3g（α2sc 的左右對跨蠅）不是在同一個刺激條件下量的**，而兩者都在報 α2sc 的跨蠅相關。

**統計與品質控制。** 相關一律用 Pearson's r；改用歐氏距離重做時「全部案例的檢定結果都一樣，只有 Extended Data Fig 8e 那一個例外偵測不到顯著差異」（**data not shown**）。左右腦是**依序**而非同時成像，作者明寫這是為了排除「同時記錄造成的雜訊相關」（例如果蠅當下的警醒程度同時影響兩側）。方法節逐字寫明 **「No randomization or blinding methods were used」**，以及 **「All sample sizes were enough for robust statistical tests」**（**沒有檢定力分析**：`power analysis`、`statistical power`、`effect size` 全文零命中；`power` 本身只命中一處，就是 3.6 那個 powerful feed-forward inhibitory connection）。

### 三、結果

#### 3.1 涵蓋範圍：17 型／19 型，每型 5 隻

以 Aso 2014a 的 split-GAL4 量到 **17 個型別或型別組合**，涵蓋 **22 型中的 19 型**（Extended Data Table 1 共 22 列，其中 β′2mp_bilateral、γ1γ2、γ4γ5 三列標 N.A.，即沒有合用的品系）。**訊號的分離程度分三級**（本庫逐列數過 Extended Data Table 1）：**a ＝ 單一顆神經元，9 型**（α2sc、β1、β2β′2a、α′2、β′2mp、γ1pedc、γ4、γ5β′2a、萼部）；**b ＝ 同一型的多顆細胞，6 型**（α1、α2p3p、α3、α′1、β′1、γ2α′1）；**c ＝ 多個型別混在一起，2 組共 4 型**（α′3ap ＋ α′3m、γ3 ＋ γ3β′1）。**9 ＋ 6 ＋ 2 ＝ 17 個訊號，涵蓋 9 ＋ 6 ＋ 4 ＝ 19 型** ✓。**所以「17 型」裡有兩組其實是兩型混讀，而 α2sc、α′2、β1 等則是真正的單細胞記錄**（每側只有一顆）。

#### 3.2 MBON 反應很寬，而且彼此高度相關

MBON 普遍對多數氣味都有反應，只有四個例外（α2p3p、β′1、MB-CP1 萼部神經元、γ5β′2a）。**作者檢查過「看起來比較專一」會不會只是訊號弱**：生命期稀疏度與最大反應強度之間沒有相關（Spearman ρ ＝ 0.16，p ＝ 0.54，Extended Data Fig 3）。而那三個比較專一的細胞各有解剖上的理由——β′1 是唯一一型樹突大幅伸到蕈狀體之外的 MBON；MB-CP1 是唯一一型從萼部取樣的；**α2p3p 的樹突「似乎只接觸 α/βp 這一群 KC，而它們的樹突長在萼部的副萼，那裡沒有已知的嗅覺輸入」**（見 [[e-accessory-calyx]]、[[s-ganguly-2024-visual-inputs-to-kc]]）。

**另有兩個反應時間歷程上的發現（Extended Data Fig 4）。** 其一，**軸突終端留在蕈狀體葉內的三型（β1、γ1pedc、γ4）反應上升得明顯比其他型慢**。其二，**γ5β′2a 有一段其他 MBON 都沒有的短暫抑制期**——而這正是 Extended Data Fig 3 給「第四型看起來比較專一的細胞」的解釋（前三型的理由是解剖，第四型的理由是這段抑制）。

17 型兩兩之間的反應相關矩陣（圖 1d）幾乎整片是紅的。**而分群的結果與三件事都無關**：收哪一型 KC 的輸入、釋放什麼神經傳導物質（乙醯膽鹼／麩胺酸／GABA）、軸突投射到哪一個神經氈。後者另有獨立檢查（Extended Data Fig 5a、5b）：MBON 的軸突終端集中在四個相鄰的神經氈（CRE、SMP、SIP、SLP，另有少量進側角），而**四個投射區沒有一個取樣自特別去相關的一組 MBON**。

#### 3.3 與 KC 的對照：族群編碼在這一層被重新格式化

- **分類正確率**（圖 2d，10 個氣味、隨機水準 0.1）：KC **約 1.00**（箱體整個貼在天花板上，Extended Data Fig 7a 的原文也寫 nearly perfect），MBON **約 0.64**（※ 從圖判讀中位數）。
- **這個下降不是因為細胞變少或反應變寬。** 作者把 MBON 的細胞數與反應寬度保持不變，只把每顆細胞的氣味標籤重新洗過（「人工去相關」），正確率就升到約 **0.87**。
- **分群數**（圖 2f，k-means ＋ 輪廓值）：KC 的最佳分群數約等於氣味數（10），MBON 明顯少於 10；人工去相關後 MBON 的最佳分群數回到 10。輪廓值範圍：KC 0.37–0.84、MBON 0.35–0.74、去相關後的 MBON 0.27–0.65。
- **氣味對之間的相關分布**（圖 2g，10 個氣味 ＝ 45 對）：KC 是一個靠近 0 的尖峰（人工去相關幾乎沒有進一步效果——**KC 本來就幾乎完全去相關了**）；MBON 則從 −1 到 1 鋪得很開、沒有明顯的 0 峰。
- **負相關在 MBON 這一層變常見**，在 KC 幾乎看不到；而且在投射到特定下游區的 MBON 子族群裡最明顯（圖 2h：CRE 與 SIP 兩個子族群的分布形狀差很多）。
- **一部分關係是從上游繼承的**：同一對氣味在 KC 與在 MBON 的相關係數彼此正相關（圖 2i，**R² ＝ 0.42、p < 10⁻⁵**）。

**本庫要補一句論文沒有並列的對照**：人工去相關後的 MBON 正確率約 0.88 仍然低於 KC 的約 1.00（※ 從圖判讀）。**也就是說，「細胞數少 ＋ 反應寬」本身確實造成一部分損失，相關性造成的是另外那一部分。** 論文**有**做這個分解，只是做在別的量上：Extended Data Fig 5e 用相關係數的**變異數**顯示「人工去相關讓變異數大幅下降（活動樣式的貢獻），但仍高於 KC，表示 MBON 的反應寬度也有貢獻，而且兩者的比重在不同子族群之間看起來不一樣」；正文也寫 dense format 與 pattern of activity 兩者都有貢獻。**論文沒有做的，是用分類正確率把比例算出來。**

#### 3.4 價性相反的兩組氣味，在 MBON 空間裡離得最遠

在 MBON 的編碼空間裡，距離最遠、而且在混淆矩陣中**從來不曾互相誤判**的兩群是：**蘋果醋 ＋ 酵母**（果蠅的誘引性食物氣味，引 Semmelhack & Wang 2009、Knaden 2012）對 **CO₂ ＋ 香茅**（已知的天然驅避劑，引 Suh 2004、Kwon 2010）。這個結構在不同虛擬果蠅、以及在四個投射區的子族群裡都看得到（Extended Data Fig 5c、7）。

**要小心這一條的強度。** 十個氣味裡只有這四個有明確的先天價性，而「離得最遠」是在一個由 10 個氣味定義的空間裡講的。**論文沒有宣稱 MBON 編碼價性**，只寫「interesting to note」。庫內處理價性編碼的主力是 [[s-aso-2014-mbon-valence]]（以行為界定每一格的趨避極性），**兩者不是同一個量**（見 [[c-valence-coding]]）。

#### 3.5 個體化：同一顆細胞，不同果蠅不一樣

- **各型的跨蠅相關**（圖 3a，每型 n ＝ 5；圖的橫軸本身就是依中位數遞減排的）由高到低：萼部神經元約 0.97、β′1 約 0.96、γ2α′1 約 0.89、γ4 約 0.86、α′1 約 0.78……**α2sc 最低，約 0.37**（※ 全為從圖判讀）。「全部細胞」合計的中位數約 0.54。
- **α2sc 的變異不是細胞辨認錯誤造成的**——每側只有一顆（Aso 2014a）。而且**全細胞記錄看到同樣的變異**（圖 3b–d，五隻果蠅的放電率調頻曲線完全不同），所以也不是鈣指示劑的假象。
- **左右對照（本篇的關鍵實驗）**：同一隻果蠅左右兩顆 α2sc 的反應曲線高度相似，跨蠅則否（圖 3e、3g；n ＝ 8，**p < 10⁻⁴**，兩因子變異數分析後的 Tukey 事後檢定；細胞型別 × 比較類型的交互作用顯著，p < 0.05）。另外三型（γ1pedc、α′2、α1）得到同樣結果（Extended Data Fig 8；其中 α1 比的是**同側的兩顆**，因為 α1 每側有兩顆）。
- **左右兩側是依序而非同時記錄的**，所以「同一隻之內比較像」不能用雜訊相關解釋。

#### 3.6 上游一致、下游不一致，中間是一個高度選擇性的突觸

- **KC 的整體輸出是一致的**（圖 3f、3g）：在 α2 區拍 α/β KC 的軸突束，跨蠅與跨側的相關都很高、彼此無法區分（n ＝ 7，**p > 0.95**）。
- **雙電極記錄**（圖 4）：**24 對裡只有 7 對有興奮性連結，其中 5 對判為單突觸**（圖 4d 的四類：直接興奮 5/24、直接或間接興奮 2/24、無連結 16/24、直接或間接抑制 1/24，合計 24 ✓）。**連結機率 < 30%**（7/24 ＝ 29.2%，本庫計算）。
- 判準寫得很細：每一對記 51 ± 4 次試驗，以 t 檢定（p < 0.05）比較 KC 放電期間與基線期間的 α2sc 膜電位；**24 對中有 8 對達顯著**，其中 5 對在觸發平均波形上看得到階梯狀的單位突觸事件、而且延遲 < 2 ms，判為單突觸；2 對反應較小、看不到單位階梯，可能是弱的直接連結或前饋連結；**剩下 1 對是抑制性的**，延遲長到不像離子型單突觸，作者判為強力的前饋抑制。
- **作者自己把這一條的反面講清楚了**：「我們不能排除漏掉了某些極弱的連結……但即使有漏，結果仍然指出 KC–α2sc 的突觸權重高度異質，因為有些連結強到足以看見清楚的單位突觸事件。」

#### 3.7 `rutabaga`：個體差異是一個主動維持的狀態

在 `rut2080` 半合子雄蠅中，α2sc 的跨蠅變異**大幅減少**，而且「同一隻之內」與「不同隻之間」不再有顯著差異（圖 5；對照 n ＝ 9、突變 n ＝ 8；對照的組內對組間 p < 10⁻⁴，突變的 p > 0.995；基因型 × 比較類型的交互作用 p < 0.005）。

**方向很重要，而圖 5c 把它畫得很清楚**（※ 從圖判讀中位數）：對照組「同一隻之內」約 **0.73**、「不同隻之間」約 **0.15**；突變體「同一隻之內」約 **0.62**、「不同隻之間」約 **0.60**。**差異消失是因為跨蠅相關從 0.15 升到 0.60，而不是因為組內相關掉下來**（兩個基因型的組內相關沒有顯著差異，p > 0.65）。**也就是說，`rutabaga` 突變果蠅彼此變得更像，而不是變得更亂。**

**作者自己劃了兩條界線。** 其一，`rutabaga` 依賴的可塑性**不是 MBON 反應的唯一決定因素**：突變體那種比較刻板的 MBON 反應，仍然與 KC 的整體反應不同（對照圖 3f）。其二，`rutabaga` 可能也參與**左右兩側之間的協調**，因為突變體的組內相關有下降的趨勢——但**這個差異沒有統計顯著性**，所以只能當成可能性。

### 四、討論

**作者的主張，逐條評價。**

1. **「感覺反應的逐步去相關，在 KC 的正下游、網路開始收斂時結束。」** — 本篇最強的一條，而且是**背靠背**量的（同一個實驗室、同一套氣味、同一套分析，兩層都自己量）。**要打折的地方是兩層用了不同的指示劑與不同的部位**（見限制 2）；要加分的地方是「人工去相關」這個對照把「細胞少、反應寬」與「彼此相關」兩個原因分開了。
2. **「MBON 這一層出現正負相關，把一些氣味聚在一起、把另一些推開。」** — 成立，而且負相關這一點是真正的新東西（KC 那一層幾乎沒有）。**但「正負相關」與「價性」是兩件事**，論文的措辭（「interesting to note」）比本庫某些頁面的轉述更謹慎。
3. **「可唯一指認的 MBON 在個體之間反應不同，而同一隻的左右兩側幾乎相同。」** — 本篇的核心，**左右對照是本庫目前看過最乾淨的「排除隨機接線」設計**：左右腦的 PN→KC 接線各自獨立（**※ 推論**：這是論文反證法的前提，不是量過的事實——原文的邏輯是「若個體差異繼承自機率性接線，跨半球就應該和跨個體一樣變異大」。**庫內也沒有左右接線的第一手證據**：[[s-caron-2013-random-convergence]] 一隻果蠅只做一顆 KC，[[s-li-2020-mb-connectome]] 的 hemibrain 只有單側，而「同一顆腦的左右半腦 vs 不同個體」正是 [[t-stereotypy-to-individualization]] 列為還沒有人做的對照），所以任何「左右一致」的東西都不可能來自抽籤。
4. **「這個個體化是主動過程，需要 `rutabaga`。」** — 資料支持「需要」，但**不支持「`rutabaga` 的作用就是寫入經驗」**。本篇沒有做任何學習或氣味暴露的操弄，所以「個體差異來自個體經歷」在本篇裡是推論，不是結果（※ 論文的討論節也只寫「reflecting each fly's individually unique olfactory experience」這種推測語氣）。
5. **「MBON 的表徵適合控制運動輸出，類似皮質→基底核的收斂。」** — 純詮釋，本篇沒有行為實驗。
6. **「與側角輸出神經元的高度刻板反應形成對照。」** — 引 Fişek & Wilson 2014、Heimbeck 2001；**庫內沒有任何一篇量過「成蟲側角輸出神經元的氣味反應在個體之間有多刻板」**——也就是本篇拿來當對照的那個量。**但側角本身庫內有大量內容**（grep `側角` 命中 23 個檔）：[[s-eschbach-2021-learned-innate-valence-integration]] 在**幼蟲**上重建了一條天生吸引通路經側角的全部下游（22 對側角神經元），並以鈣成像驗證 MBON-m1 與 CN-33 收到側角的興奮性輸入；[[t-innate-learned-integration]] 整條線都在處理側角與蕈狀體的分工。**那些不能替代本篇的對照**：幼蟲、而且量的是連結體與兩型下游，沒有量側角自己的跨個體一致性。

**與本庫既有來源的關係。**

- **[[s-hige-2015-heterosynaptic-plasticity]]（同年、同一組人、*Neuron*）** — 兩篇是同一個系統的兩面。Neuron 篇問「配對訓練之後 KC→MBON 的突觸怎麼變」，**而它的主角是 MBON-γ1pedc**（答案：γ1pedc 收到的突觸輸入降約九成，而 KC 的族群代碼沒動）；**α2sc 在那一篇裡只出現在圖 6，標準協定（1 秒氣味配 4 下光）對它完全無效（n ＝ 7、p > 0.1），要 60 秒氣味配 120 下光才看到抑制**。本篇問的則是「這個突觸在訓練之前就已經因蠅而異了」。**兩篇都對 α2sc 做過全細胞記錄**，而且本篇的 24 對雙電極記錄是 Neuron 篇「可塑性寫在 KC→MBON 突觸上」這個主張的解剖學前提：**要有選擇性的連結，才有東西可以被選擇性地削弱。**
- **[[s-aso-2014-mb-architecture]] / [[s-aso-2014-mbon-valence]]（2014）** — 工具與地圖的來源。**分工要分清楚**：Aso 2014b 量的是「每一格對應趨近還是迴避」（族群層級的刻板分工），本篇量的是「同一顆細胞對哪些氣味反應」（細胞層級的個體差異）。**兩者可以同時成立**，而本庫的 [[t-stereotypy-to-individualization]] 正是用這個區分組織整條線。
- **[[s-takemura-2017-alpha-lobe-connectome]]（2017）** — 解剖上的對照。該篇在電顯下數出 α 葉裡每顆 KC 給每顆 MBON 幾個突觸，發現接近卜瓦松分布（像是獨立隨機落點）。**本篇的「24 對只有 7 對有功能連結」與那個解剖結果並不矛盾**：解剖上的突觸數分布與功能上的連結強度是兩個量，而本篇自己指出權重「高度異質」。**而且 Takemura 2017 自己就把兩者並列過**——它報告 MBON-α2sc 在主分枝區收**全部 871 顆 KC** 的突觸、每顆平均約 10–14 個，然後引本篇的「約 30%」，並提出兩種解釋：多數 KC→MBON 突觸平時**沉默**（類比小腦平行纖維），或膽鹼拮抗劑壓低了可偵測性。**本庫已把這一條登記為 [[syn-contradictions]] 3.30，而該條的「算填上」正是「收錄 Hige 2015b 並核對它的測法與藥物條件」——本頁即為此而寫。**
- **[[c-sparse-coding]]** — 本篇是該頁「稀疏化到哪一層為止」這個問題的唯一第一手來源。
- **[[e-mbon-alpha2sc]]** — 本篇是該頁的主力來源之一：α2sc 是 17 型裡個體差異最大的，也是唯一被做過雙電極連結機率的。

### 五、問題與限制

1. **MBON 的族群分析是「虛擬果蠅」，不是真的族群。** 作者做了對照（Extended Data Fig 6，四種型別組合，同一隻之內的跨型相關沒有顯著高於跨隻），**但四個 p 值一個都沒有給**，只寫 none was significant；而每一組的樣本數也沒有寫在圖說裡（`？待查`）。
2. **被比較的兩層用了不同的鈣指示劑。** KC 細胞體用 GCaMP6f、MBON 用 GCaMP5。**作者檢查了「樹突對軸突」（r ＝ 0.92）卻沒有檢查「GCaMP5 對 GCaMP6f」。** GCaMP6f 的訊號雜訊比與動力學都優於 GCaMP5，而本篇的核心對照正是「KC 稀疏、MBON 不稀疏」——**較差的指示劑會讓弱反應被漏掉、使細胞看起來更專一，所以這個偏差的方向其實不利於本篇的結論**（若 MBON 用的是較差的指示劑卻仍顯得反應很寬，那寬是真的）。※ 本段的方向判斷是本庫的推論，論文沒有討論。
3. **氣味濃度與氣流在圖 1–3a 與其餘實驗之間不同**（10% 對 5%、0.4 對 1 L/min），而圖 3a 與圖 3g 都在報 α2sc 的跨蠅相關，兩者分屬不同條件。**兩個數字也確實不同**：圖 3a 約 0.37、圖 3g 的「across flies」約 0.21（※ 從圖判讀；n 也不同，5 對 8）。論文沒有並列這兩個數。
4. **圖 3e 與圖 3f 用的氣味組不同。** α2sc 那一側印的是 Hep、Iaa、Oct、Vin、Mch、Yst、Hxa、BtOH（8 個），KC 那一側印的是 Vin、Yst、Hep、Iaa、Oct、Mch（6 個）。**圖 3g 把兩者的相關係數並排比較，而它們是在不同長度的向量上算出來的**（相關係數的抽樣變異隨點數減少而變大）。⚠️ 論文沒有說明。
5. **圖 5a 與圖 5b 的氣味組也不同**（對照：Hep、Mch、Yst、Hya、Iaa、Vin、Oct、BtOH、EtOH ＝ 9 個；`rut`：Hep、Iaa、BtOH、Oct、Vin、Mch、Yst、EtOH ＝ 8 個），而圖 5c 要比較兩個基因型的相關係數。⚠️ 同上。
6. **沒有檢定力分析，也沒有盲化或隨機化**——這兩點都是方法節自己寫明的（「No randomization or blinding methods were used」「All sample sizes were enough for robust statistical tests」）。**本庫把它記在這裡不是指責**：對一篇以「發現差異」為主的論文，缺盲化的風險主要落在**陰性結果**上，而本篇的關鍵陰性結果有兩個——KC 整體輸出沒有個體差異（圖 3g）、`rut` 突變體的組內與組間沒有差異（圖 5c）。**這兩條正是最需要盲化的地方。**
7. **`rutabaga` 實驗只做雄蠅，其餘全部做雌蠅。** 這是基因位置決定的（`rutabaga` 在 X 染色體上，取半合子雄蠅最乾淨），而作者也明寫「比較跨蠅變異時一律用同性別、同一批飼養條件，有時甚至是同一天、同一個食物管裡同一次雜交的後代」。**但這也意味著「野生型雌蠅的個體化」與「`rut` 雄蠅的個體化」沒有在同一個性別上被比較過**；圖 5 的對照組是 `+/y` 雄蠅，所以圖 5 內部是對齊的，跨圖（圖 3 對圖 5）則不是。
8. **17 型裡有兩組是多型混讀**（α′3ap ＋ α′3m、γ3 ＋ γ3β′1），另有 6 型是同型多顆細胞的混合訊號。**圖 1d 的相關矩陣把這 17 個訊號當成 17 個「細胞型」並排**，而其中只有 9 個是真正的單細胞。
9. **「22 型中的 19 型」沒有涵蓋的三型是 β′2mp_bilateral、γ1γ2、γ4γ5**（Extended Data Table 1 標 N.A.）。論文沒有討論這三型缺席對族群分析的影響。
10. **以歐氏距離重做的結果是 data not shown**，包括唯一一個結論會改變的案例（Extended Data Fig 8e 用歐氏距離就偵測不到顯著差異）。**本庫無法檢查那一個案例是哪一型。**
11. **雙電極實驗的 24 對全部來自 α/β KC 對 α2sc。** 連結機率 < 30% 這個數字**不能外推到其他 MBON 型別**，而本篇的個體化結論涵蓋四型。
12. **沒有任何學習、氣味暴露或經驗操弄。** 「個體差異反映各自的嗅覺經歷」是討論節的推測；**本篇沒有量過任何果蠅的經歷**，飼養條件反而是被刻意統一的。⚠️ **這一條與第 7 條合起來意味著：本篇觀察到的個體差異，是在「經歷盡量相同」的果蠅之間觀察到的。** 論文沒有把這個張力寫出來——如果差異來自經驗，那麼在同一管培養基裡長大、同一天羽化的同胞果蠅之間，差異來自什麼經驗？
13. **（本頁稽核）「人工去相關後仍低於 KC」這個對照論文沒有算。** 圖 2d 的三個中位數（KC 0.95、MBON 0.62、去相關的 MBON 0.87）說明相關性只解釋了 0.95 → 0.62 這段落差中的約**七成**（(0.87−0.62)/(0.95−0.62) ≈ 0.76，本庫計算、※ 從圖判讀），**其餘約兩到三成來自細胞數與反應寬度本身**。論文只寫「正確率 markedly 上升」（明顯，不是統計顯著）。

### 六、未來

**論文自陳的方向。** 討論節只留下兩個明確的開口：(1) **精細的放電時序**或**同一隻果蠅內多顆 MBON 之間的細微相關**可能攜帶本篇偵測不到的氣味專一訊息（作者同時指出 Extended Data Fig 6 已經部分檢查過後者）；(2) MBON 的表徵「可能很適合控制運動輸出」，而這需要行為層面的檢驗。

**本庫關注的後續。** 第一，**個體化的時間軸沒有人做**。本篇量的是羽化後 2–5 天的果蠅，而「個體化需要 `rutabaga`」意味著它是長出來的——**那麼它是什麼時候長出來的？剛羽化時左右兩側就已經協調了嗎？** 庫內唯一量過不同年齡 MBON 反應的是 [[s-matsuno-2026-age-related-memory-generalization]]，**但它量的是年輕對老年、訓練後 α2sc 對 CS+／CS− 的反應比值，不是反應曲線隨日齡的變化，也沒有做左右對照**；`s-poppinga-2026-metamorphosis`（變態前後的記憶）仍待收錄。**所以「個體化在羽化後幾天內怎麼長出來」這個空缺是真的。**第二，**分辨「沉默突觸」與「被藥物壓低」的實驗**。解剖那一側已經有答案：[[s-takemura-2017-alpha-lobe-connectome]] 顯示 MBON-α2sc 在主分枝區收**全部 871 顆 KC** 的突觸，所以那 16 對測不到的**解剖上有突觸**——問題不是「有沒有連」，而是「為什麼測不到」。Takemura 2017 提了兩種解釋（突觸平時沉默／膽鹼拮抗劑壓低偵測），而**沒有人做能分辨這兩者的實驗**（[[syn-contradictions]] 3.30）。最直接的一個：**在不加 mecamylamine 的條件下重做同一批成對記錄**，看連結機率會不會上升。第三，**左右協調的機制完全空白**。本篇證明了協調存在（左右一致）、證明了它需要 `rutabaga`，但**兩側之間並沒有直接的連結可言**（KC 不跨半球）。協調只能來自「兩側收到同樣的經驗輸入」或「某個跨半球的神經元」——而庫內確實有跨半球的 MBON（[[s-aso-2014-mb-architecture]] 的 PA-GFP 實驗就是靠四型 MBON 的樹突伸進對側的葉才被照亮的）。**這個問題庫內沒有人碰過。**

**尚未被回答的。** 本篇最大的空白是**功能上的後果**：如果每一隻果蠅的 α2sc 讀出的東西都不一樣，那麼牠們學到的東西、或行為上的表現，會不會也不一樣？**庫內沒有任何一篇把「個體的神經差異」接到「個體的行為差異」上**（已 grep `個體差異`、`individual`：命中的頁面講的全是神經反應或接線，沒有一頁講行為）。而這正是 [[t-stereotypy-to-individualization]] 下一步該追的東西。

---

## 圖

> 本篇是付費期刊論文（版權屬 Springer Nature），五張主圖以教學與評論目的整張引用，逐圖標明出處。**圖上的數值一律是本庫從圖判讀的。** 氣味縮寫：Hep ＝ 2-庚酮、Hex ＝ 1-己醇、Oct ＝ 3-辛醇、MCH ＝ 4-甲基環己醇、EtOH ＝ 乙醇、Iaa ＝ 乙酸異戊酯、Hxa ＝ 己醛、BtOH ＝ 1-丁醇、Hya ＝ 乙酸己酯、Pep ＝ 薄荷油、Cit ＝ 香茅油、Vin ＝ 蘋果醋、Yst ＝ 酵母、CO2 ＝ 二氧化碳（1%）。

### 圖 1：17 型 MBON 的氣味反應總覽

![Figure 1：蕈狀體與 MBON 示意圖、α′2 的鈣成像範例、其餘 16 型的反應曲線、17 型之間的相關矩陣](../../assets/hige2015b-fig1.png)

<small>圖片出處：Hige T, Aso Y, Rubin GM, Turner GC. *Nature* 526(7572):258–262 (2015)，Figure 1。© 2015 Springer Nature，版權屬原出版社，以教學與評論目的整張引用；全文（NIH 作者稿）見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4860018/)。</small>

> **原圖說（Figure 1）：** Summary of olfactory tuning patterns in MBONs. **a**, Schematic of the KCs and MBONs. **b**, GCaMP5 imaging in the α′2 neuron. (b1) Example images of the odor responses from axonal arbor. See Methods for abbreviation of odors. Grayscale image, baseline fluorescence. Scale bar, 10 μm. (b2) ΔF/F time courses in the same cell. Gray, individual trials (n = 4). Red, mean. Shaded areas, 2-s odor stimulations. (b3) Odor tuning profiles. Bars, mean (± SEM) normalized tuning (n = 5 flies; see Methods). Heat map, tuning in each fly. **c**, Odor tuning in the remaining 16 MBON cell types. **d**, Correlation matrix of tuning patterns of MBONs (Pearson's r; middle). Cell types are arranged according to the dendrogram (left) based on the correlation distances (1 – r). Neurotransmitters (ACh: acetylcholine, Glu: glutamate, GABA: γ-aminobutyric acid, N.D.: not determined) and the input lobes are indicated by dots.

**圖說中譯：** MBON 嗅覺反應型態總覽。(a) KC 與 MBON 的示意圖。(b) α′2 神經元的 GCaMP5 成像。(b1) 軸突分枝對各氣味反應的影像範例。氣味縮寫見方法節。灰階影像為基線螢光。比例尺 10 微米。(b2) 同一顆細胞的 ΔF/F 時間歷程。灰：個別試驗（n ＝ 4）。紅：平均。陰影區為 2 秒的氣味刺激。(b3) 氣味反應曲線。長條為正規化後反應的平均（± 標準誤，n ＝ 5 隻果蠅，見方法節）。熱圖為每一隻果蠅的反應。(c) 其餘 16 型 MBON 的氣味反應。(d) MBON 反應型態的相關矩陣（Pearson's r，中間）。細胞型別依左側的樹狀圖排列，該圖以相關距離（1 − r）建構。神經傳導物質（ACh：乙醯膽鹼，Glu：麩胺酸，GABA：γ-胺基丁酸，N.D.：未確定）與輸入葉以圓點標示。

**解讀：**

**c 格那 16 張小圖是本篇的原始資料，而要看的是每張圖下方的那條熱圖。** 上面的綠色長條是五隻果蠅的平均，下面的熱圖是**五隻果蠅各自一列**。長條看起來都差不多（都是從左往右遞減的寬反應），**但熱圖的五列彼此像不像，才是圖 3 要量的東西**。對照著看：萼部神經元（calyx）與 β′1 的五列幾乎一樣亮暗；而 **α2sc 的五列明顯各走各的**——這就是圖 3a 裡它排在最後的原因。**論文把個體差異的證據藏在 16 張小圖的下緣，而把它量化在兩張圖之後。**

**長條是「正規化後」的反應，所以 c 格不能用來比較型別之間的反應強度。** 每一型都被自己的最大值除過（圖說寫 normalized tuning），絕對強度要看 Extended Data Fig 2 與 Fig 3。**這也是為什麼「看起來比較專一的四型是不是只是訊號弱」需要另外檢查**（Extended Data Fig 3 的答案是：沒有相關，ρ ＝ 0.16、p ＝ 0.54）。

**d 格的三欄要一起讀，而結論是三欄之間沒有關係。** 左邊的樹狀圖（依反應相關分群）、中間的色塊（神經傳導物質）、右邊的圓點（輸入自哪一條葉）——**若反應相關取決於迴路身分，樹狀圖的分枝應該與後兩欄對齊，而它沒有**。本庫逐列核對：最先分出去的一支是 β′2mp 與 γ4（兩者都是麩胺酸），但緊接著的 α2p3p 與 α2sc 是乙醯膽鹼、γ5β′2a 與 β2β′2a 又是麩胺酸、β′1 是 GABA——**同一個分枝裡三種傳導物質都有**。輸入葉也一樣散。

**矩陣幾乎整片紅，而這就是本篇第一個結論的樣子。** 本庫以像素取樣逐格判讀（以對角線 ＝ 1.0 校正）：**非對角格的中位數約 0.70，只有約 5% 的格子落在 0 以下，而最負的也只有約 −0.15**。所以**不是「有一片負相關」，而是「有三列掉到 0 上下」**：β′2mp、γ4、**α2sc** 這三列對 γ5β′2a、β2β′2a、β′1、萼部幾型的 r 落在 −0.15 到 +0.10 之間（※ 全為從圖判讀）。值得記的是 β′2mp 與 γ4 恰好就是樹狀圖最早分出去的那一支，而論文沒有點名這三列（它只寫 notable for its lack of diversity）。

**a 格埋著一個容易被忽略的前提**：圖上畫的三顆 MBON（α3、α′2、γ4）各自只收**一條葉**的 KC。三類 KC（α/β、α′/β′、γ）分別走三條葉，而多數 MBON 的樹突只落在一條葉的一到兩格裡。**所以「MBON 收斂了全部 2,000 顆 KC」是整個族群層次的說法；單一顆 MBON 收的是其中一類 KC 的一段。** 這一點在讀「57:1 的收斂比」時要記得打折。

### 圖 2：從 KC 到 MBON，族群編碼被重新格式化

![Figure 2：KC 與 MBON 的族群反應、主成分投影、分類正確率、相關矩陣、分群分析、氣味對之間的相關分布](../../assets/hige2015b-fig2.jpg)

<small>圖片出處：Hige T, Aso Y, Rubin GM, Turner GC. *Nature* 526(7572):258–262 (2015)，Figure 2。© 2015 Springer Nature，版權屬原出版社，以教學與評論目的整張引用；全文（NIH 作者稿）見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4860018/)。</small>

> **原圖說（Figure 2）：** Transformation of population representations from KCs to MBONs. **a**, Representative odor responses of KC somata in a single fly with pseudo-colored ΔF/F images overlaid on grayscale basal fluorescence. Scale bar, 20 μm. **b**, Summary of responses from the fly in a. Columns, KCs. Rows, trials sorted by odors. **c**, Odor representations in single representative fly (KCs, same fly as a) or virtual fly (MBONs) projected onto the first three principal component axes (100 data points per odor; see Methods). Colors indicate odors as in b. **d**, Accuracy of odor classification (100 classification scores for both KCs and MBONs; see Methods). Red lines indicate medians, boxes interquartile ranges, notches 95% confidence intervals, whiskers data ranges, and crosses outliers. Gray line, chance level. **e**, Correlation matrices of tuning curves. Data are from a single representative fly (KCs) or virtual fly (MBONs). **f**, Clustering analysis of population activity patterns in KCs and MBONs (KCs: n = 10 flies, MBONs: n = 20 virtual flies; see Methods). Highest silhouette values indicate optimal clustering. Silhouette value ranges are, KCs: 0.37–0.84, MBONs: 0.35–0.74, decorrelated MBONs: 0.27–0.65 **g**, Correlation coefficients (Pearson's r) of neural representations of ten odors (45 odor pairs), calculated using the response patterns averaged across trials in KCs (n = 10 flies, orange) and MBONs (n = 1000 virtual flies, blue). Mean distributions are shown. Distributions of artificially decorrelated data are in lighter colors. **h**, Same as g, but for MBON subpopulations with axonal projections to different areas. See also Extended Data Fig. 5. **i**, Correlation coefficients in KCs and MBONs are positively correlated. Each dot corresponds to correlation coefficient of a specific odor pair (mean ± SD). Gray line, linear regression (R2 = 0.42, p < 10−5).

**圖說中譯：** 族群表徵從 KC 到 MBON 的轉換。(a) 單一隻果蠅中 KC 細胞體對氣味反應的代表性影像，假色 ΔF/F 疊在灰階基線螢光上。比例尺 20 微米。(b) a 中那隻果蠅的反應總覽。直欄為 KC，橫列為依氣味排序的試驗。(c) 單一隻代表性果蠅（KC，與 a 同一隻）或虛擬果蠅（MBON）的氣味表徵，投影到前三個主成分軸上（每個氣味 100 個資料點，見方法節）。顏色代表氣味，與 b 相同。(d) 氣味分類的正確率（KC 與 MBON 各 100 個分類分數，見方法節）。紅線為中位數，箱為四分位距，凹口為 95% 信賴區間，鬚為資料全距，十字為離群值。灰線為隨機水準。(e) 反應曲線的相關矩陣。資料來自單一隻代表性果蠅（KC）或虛擬果蠅（MBON）。(f) KC 與 MBON 族群活動型態的分群分析（KC：n ＝ 10 隻果蠅；MBON：n ＝ 20 隻虛擬果蠅，見方法節）。輪廓值最高者代表最佳分群。輪廓值範圍為 KC：0.37–0.84，MBON：0.35–0.74，去相關的 MBON：0.27–0.65。(g) 十個氣味（45 個氣味對）神經表徵的相關係數（Pearson's r），以跨試驗平均後的反應型態計算，KC（n ＝ 10 隻果蠅，橘）與 MBON（n ＝ 1000 隻虛擬果蠅，藍）。圖為平均分布。人工去相關資料的分布以較淺的顏色表示。(h) 同 g，但為軸突投射到不同腦區的 MBON 子族群。另見 Extended Data Fig. 5。(i) KC 與 MBON 的相關係數彼此正相關。每一點對應一個特定氣味對的相關係數（平均 ± 標準差）。灰線為線性迴歸（R² ＝ 0.42，p < 10⁻⁵）。

**解讀：**

**b 格與 e 格的兩個數字說明了這張圖在比較什麼。** b 格那隻果蠅有 **237 顆 KC**，e 格那隻有 **141 顆**；而 MBON 那一側永遠是 **17**。**兩層的細胞數差了約十倍，而這正是「人工去相關」這個對照存在的理由**——作者要證明 MBON 分類變差不是因為只有 17 顆。

**d 格是全篇最該逐根讀的一張。** 本庫從圖判讀六根箱的中位數：

| 條件 | 中位數 | 說明 |
|---|---|---|
| KC | **約 1.00** | 箱體整個貼在天花板上（紅色中位線在 1.0、箱底約 0.985）；下方約 0.90–0.95 的那叢橘色十字是**離群值**，不是中位數 |
| KC ＋ 細胞洗牌 | 約 **0.15** | 洗掉「哪一顆細胞對哪個氣味」之後仍高於隨機，因為不同氣味的總活動量本來就不同 |
| MBON | 約 **0.64** | — |
| MBON ＋ 細胞洗牌 | 約 **0.25** | — |
| MBON ＋ 人工去相關 | 約 **0.88** | 細胞數與反應寬度不變，只把每顆細胞的氣味標籤重排 |
| MBON ＋ 兩者皆做 | 約 **0.11** | 接近隨機 |

**第六條判準（拿論文自己的數字算出它沒報告的量）：人工去相關把 0.64 救回 0.88，而 KC 是 1.00——也就是說，MBON 的分類損失中約 (0.88−0.64)/(1.00−0.64) ≈ 63%（約三分之二）來自「彼此相關」，其餘約三分之一來自細胞數與反應寬度本身。** ⚠️ **而且 63% 是上界**：KC 已經貼到正確率的天花板，真正的落差只可能更大、這個比例只可能更小。**論文沒有用分類正確率做這個分解**——它在 Extended Data Fig 5e 用相關係數的變異數做了同一個分解的定性版（見 3.3 末）。

**c 格左右兩張的座標軸尺度不同，很容易看錯。** KC 那張的 PC1 約 −4 到 4、PC3 約 −2 到 1；MBON 那張是兩軸 −4 到 4、底軸 −5 到 5。**不能用「點團看起來多開」直接比**——要看的是「同色點團之間有沒有重疊」。KC 那張十團彼此完全分開；MBON 那張明顯有數團相鄰或部分重疊，但**兩端仍然分得很開**：最左是深紅與紅（CO₂ 與香茅）、右下是紫與藍（酵母與蘋果醋），而那兩端就是 3.4 節說的價性相反的兩群。

**g 格最該注意的是淺橘色那條線（人工去相關後的 KC）。** 它與深橘色（真實 KC）幾乎重合——**KC 這一層本來就幾乎完全去相關了，人工去相關沒有東西可以再去**。**對照之下淺藍色（人工去相關後的 MBON）變化很大**：原文寫它「比 KC 的分布更寬，但現在有一個清楚的 0 峰」——也就是 MBON 的相關有一部分來自活動樣式（去相關就消失），另一部分來自反應寬度（去相關後仍在，所以分布比 KC 寬）。這是「稀疏化到 KC 為止」這個主張最直接的一根支撐，而它是以「對照組做了也沒差」的形式呈現的，很容易被跳過。

**h 格顯示子族群之間差很多，而論文只說「特別明顯」。** 本庫從圖判讀：**CRE 子族群的分布在 r ≈ 0.85–0.9 處有一個高峰（約 11%）**，而 SIP 子族群是一個約 **0.25–0.6** 的寬平台（峰值約 9.5%），到 r ＝ 0.9 已經降到約 2%。**兩者的形狀差異不只是「負相關多寡」的差異**，而論文只寫 especially in MBON subpopulations with axonal projections to particular downstream areas，沒有描述形狀。

**i 格的 R² ＝ 0.42 要正確地讀。** 它的意思是「**不到一半**的氣味對關係是從 KC 那一層繼承來的」——論文寫的是「a significant positive correlation」，但 R² 本身同時說明了**超過一半是新的**。圖上也看得見：**x 軸（KC）的範圍只有 −0.2 到 0.6，y 軸（MBON）卻是 −0.5 到 1**，而且在 KC 相關接近 0 的那一段，MBON 的相關散布在 −0.5 到 0.9 之間。

### 圖 3：個體化，以及把「隨機接線」排除掉的那個對照

![Figure 3：各型 MBON 的跨蠅相關、α2sc 的全細胞記錄、左右兩側的反應對照、KC 軸突束的對照](../../assets/hige2015b-fig3.jpg)

<small>圖片出處：Hige T, Aso Y, Rubin GM, Turner GC. *Nature* 526(7572):258–262 (2015)，Figure 3。© 2015 Springer Nature，版權屬原出版社，以教學與評論目的整張引用；全文（NIH 作者稿）見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4860018/)。</small>

> **原圖說（Figure 3）：** Individualization of tuning in MBONs. **a**, Correlations of MBON tuning patterns across different flies (n = 5 flies for each cell type). **b**, Sample traces from whole-cell recordings from α2sc neurons. Red dots, spikes. Shaded areas, 1-s odor presentations. **c**, Raster plots of α2sc odor responses. **d**, Tuning curves (mean ± SEM) from c. **e**, Odor tuning of pairs of α2sc neurons on the left and right hemispheres of five representative flies, from GCaMP5 imaging (normalized to the strongest response, mean ± SEM). **f**, α/β KC population tuning across different hemispheres of the same fly, recorded at the α2 region of the MB lobes. **g**, Tuning patterns of α2sc neurons from different hemispheres of the same fly are more correlated than those from different flies (n = 8 flies, p < 10−4, Tukey's post hoc test following two-way ANOVA). Correlations of KC population tuning were indistinguishable within versus across flies (n = 7 flies, p > 0.95, Tukey's post hoc test). Interactions between cell types (α2sc versus KCs) and comparison types (within versus across flies) were significant (p < 0.05, two-way ANOVA).

**圖說中譯：** MBON 反應的個體化。(a) MBON 反應型態在不同果蠅之間的相關（每一型 n ＝ 5 隻果蠅）。(b) α2sc 神經元全細胞記錄的樣本波形。紅點為動作電位。陰影區為 1 秒的氣味呈現。(c) α2sc 對氣味反應的點陣圖。(d) 由 c 得到的反應曲線（平均 ± 標準誤）。(e) 五隻代表性果蠅左右腦半球成對 α2sc 神經元的氣味反應，來自 GCaMP5 成像（以最強反應正規化，平均 ± 標準誤）。(f) 同一隻果蠅不同腦半球的 α/β KC 族群反應，記錄於蕈狀體葉的 α2 區。(g) 同一隻果蠅不同半球的 α2sc 神經元，其反應型態比來自不同果蠅者更相關（n ＝ 8 隻果蠅，p < 10⁻⁴，兩因子變異數分析後的 Tukey 事後檢定）。KC 族群反應的相關在同一隻之內與不同隻之間無法區分（n ＝ 7 隻果蠅，p > 0.95，Tukey 事後檢定）。細胞型別（α2sc 對 KC）與比較類型（同一隻之內對不同隻之間）之間的交互作用顯著（p < 0.05，兩因子變異數分析）。

**解讀：**

**a 格是一張排序圖，而排序本身就是結果**（橫軸依中位數遞減排列）。本庫逐根從圖判讀中位數：萼部神經元 0.97、β′1 0.96、γ2α′1 0.89、γ4 0.86、α′1 0.78、γ5β′2a 0.74、γ3 及 γ3β′1 0.73、α3 0.68、α2p3p 0.67、γ1pedc 0.67、β′2mp 0.66、β1 0.65、α′2 0.60、α′3ap 及 m 0.53、α1 0.44、β2β′2a 0.43、**α2sc 0.37（最低）**；最右邊橘色的「All Cell」0.54。**跨度從 0.97 到 0.37，是一個連續的梯度，不是「有些刻板、有些個體化」的二分。** 論文只點名最低的 α2sc。

**而最刻板的兩型恰好是解剖上最特別的兩型**：萼部神經元（MB-CP1，唯一從萼部取樣的 MBON）與 β′1（唯一樹突大幅伸出蕈狀體之外的）。**兩者也正是圖 1 裡反應最專一的四型中的兩型。** ※ 推論：若「個體化來自 KC→MBON 突觸的可塑性」，那麼**取樣自蕈狀體之外的輸入就不會被個體化**——這個預測與排序一致，但論文沒有提出來，本庫也沒有其他證據。

**b–d 格的作用是排除「鈣指示劑假象」，而它做到了。** 五隻果蠅的 α2sc 放電率調頻曲線彼此差異很大（Fly 1 對 Yst 最強約 40 spikes/s、Fly 3 也是 Yst 最強但只約 21、Fly 5 則是 Iaa 最強約 19 而 Yst 幾乎沒反應——※ 從圖判讀。**論文只寫「全細胞記錄也看到相近程度的個體差異」，沒有說五隻完全不同**）。**而且注意五格的橫軸（Spikes/s）上限每一格都不一樣**（40、10、20、15、20），所以個體差異不只在「對哪個氣味反應」，也在「反應多強」。

**e 格與 f 格是全篇的關鍵對照，而本庫要指出一個論文沒有說明的差異：兩格的氣味不是同一組。** e 格（α2sc）印的是 Hep、Iaa、Oct、Vin、Mch、Yst、Hxa、BtOH ＝ **8 個**；f 格（KC）印的是 Vin、Yst、Hep、Iaa、Oct、Mch ＝ **6 個**。⚠️ **g 格把這兩格的相關係數並排比較，而相關係數的抽樣變異會隨點數減少而變大**——6 個點算出來的 r 比 8 個點的更容易飄。這個方向對本篇**不利**（它會讓 KC 那一側看起來更不穩定，而本篇需要 KC 那一側穩定），所以不影響結論的方向，但圖說應該說明。

**g 格的四根箱要兩兩看，而第二組常被忽略。** α2sc：同一隻之內約 0.80、不同隻之間約 0.21（※ 從圖判讀中位數）——**注意「不同隻之間 0.21」與 a 格的 α2sc「約 0.37」是兩個數字**（n 也不同，8 對 5，刺激條件與氣味數也不同，見限制 3）。KC：同一隻之內約 0.83、不同隻之間約 0.79，**兩者幾乎一樣高**（p > 0.95）。**第二組才是「上游沒有個體差異」的證據，而它是一個陰性結果**——方法節明寫沒有盲化（見限制 6）。

### 圖 4：KC 與 α2sc 之間的連結機率

![Figure 4：雙電極記錄示意圖、biocytin 染色、一對直接連結的例子、四類連結的歸類](../../assets/hige2015b-fig4.jpg)

<small>圖片出處：Hige T, Aso Y, Rubin GM, Turner GC. *Nature* 526(7572):258–262 (2015)，Figure 4。© 2015 Springer Nature，版權屬原出版社，以教學與評論目的整張引用；全文（NIH 作者稿）見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4860018/)。</small>

> **原圖說（Figure 4）：** Connection probability between KCs and a MBON. **a**, Schematic of paired whole-cell recording. **b**, Post hoc immunohistochemistry of biocytin infused via whole-cell electrodes (green, maximum intensity projection). Axon of α/βKC, extending within α/βlobes (dotted line), and dendritic arbor of α2sc neuron (arrow) are visible. Magenta, anti-nc82 antibody. Scale bar, 20 μm. **c**, A directly connected KC-α2sc neuron pair. (c1) A train of KC spikes (Pre) and the evoked response in a α2sc neuron (Post) recorded simultaneously. (c2) Discrete EPSP steps visualized by spike-trigger-averaging MBON membrane potential on the first KC spike of each trial. (c3) Enlarged spike-trigger-averaged EPSPs for the first, second and third spikes in the train reveal a short synaptic delay (< 2 ms). **d**, The four categories of synaptic connectivity (see Methods). The first-spike-trigger-averaged responses for all pairs in each category are overlaid. Timing of the KC spikes is indicated by grayscale bar, whose intensity shows the mean relative spike rate.

**圖說中譯：** KC 與一顆 MBON 之間的連結機率。(a) 成對全細胞記錄的示意圖。(b) 經全細胞電極灌注的 biocytin 之事後免疫組織化學染色（綠，最大強度投影）。可見在 α/β 葉內延伸的 α/β KC 軸突（虛線）與 α2sc 神經元的樹突分枝（箭頭）。洋紅為抗 nc82 抗體。比例尺 20 微米。(c) 一對直接連結的 KC–α2sc 神經元。(c1) 同時記錄到的一串 KC 動作電位（Pre）與 α2sc 神經元中被誘發的反應（Post）。(c2) 以每次試驗中第一個 KC 動作電位對 MBON 膜電位做觸發平均，顯示出離散的興奮性突觸後電位階梯。(c3) 放大顯示串列中第一、第二、第三個動作電位的觸發平均 EPSP，顯示突觸延遲很短（< 2 毫秒）。(d) 四類突觸連結（見方法節）。每一類中所有配對的「第一個動作電位觸發平均」反應疊在一起。KC 動作電位的時間以灰階長條標示，其濃淡表示平均相對放電率。

**解讀：**

**d 格四個括號裡的數字就是本篇的結論，而它們可以驗算**：直接興奮 5/24 ＋ 直接或間接興奮 2/24 ＋ 無連結 16/24 ＋ 直接或間接抑制 1/24 ＝ **24 ✓**。正文的「7 對有興奮性連結」＝ 5 ＋ 2 ✓；方法節的「24 對中 8 對達統計顯著」＝ 7 ＋ 1（抑制那一對）✓。**連結機率 < 30% 即 7/24 ＝ 29.2%（本庫計算）。**

**要注意 c2 與 c3 的縱軸尺度：單一個 EPSP 只有約 0.2 mV。** c3 的比例尺是 0.2 mV / 5 ms，而 c2 的平均 PSP 全幅約 1 mV（比例尺 0.5 mV）。**也就是說，本篇判定「有連結」靠的是零點幾毫伏的訊號，而這是在每一對記 51 ± 4 次試驗、並以 mecamylamine 把網路活動壓下去之後才看得見的。** **（2026-12-06 補：本篇用的是 100 µM，而 [[s-barnstedt-2016-kc-cholinergic]] 在成蟲離體腦上測到 100 µM mecamylamine 並不廢除 KC→MBON 的傳遞、只造成強烈且可逆的下降。※ 推論：既然 KC→MBON 本身就是膽鹼性的，本篇量到的 EPSP 振幅應該被讀成未受藥時的下界而非真值；兩篇的製備不同（活體全細胞 vs 離體鈣成像），所以下降的比例不能直接搬過來。兩篇原文都沒有討論這一點。見 [[e-mecamylamine]]。）** 「無連結」那一類（16/24）的疊圖在 1 mV 尺度下是一片平坦的噪音——**本篇對弱連結的偵測極限因此就在這個量級，論文自己也承認可能漏掉極弱的連結。**

**d 格最後一類（抑制，1/24）是一個獨立的發現，而論文把它放在方法節。** 那一對的反應幅度明顯大於任何興奮性反應（**本庫以 1 mV 比例尺量得約 −2.3 至 −2.4 mV**，而直接興奮類的峰值約 0.7–1.9 mV，所以是其平均的兩倍以上），**但延遲太長，不像離子型單突觸**，所以作者判為「強力的前饋抑制」。**庫內處理 KC 與 MBON 之間前饋抑制的來源是 [[c-feedforward-inhibition]] 與 [[e-apl-neuron]]**，而 α2sc 收到的這一條抑制走的是誰，本篇沒有查（`？待查`）。

**b 格證明的是「記錄到的確實是這兩顆細胞」，不是「它們在解剖上相接」。** 這張圖顯示 KC 軸突穿過 α2sc 的樹突叢，**但沒有顯示任何突觸結構**（光學顯微鏡下也看不到）。**所以本篇的「解剖上看起來全連、功能上只有三成」這個對比，解剖那一側靠的是別人的工作**（[[s-aso-2014-mb-architecture]] 的樹突形態、[[s-takemura-2017-alpha-lobe-connectome]] 的電顯突觸數），不是這張圖。

### 圖 5：`rutabaga` 突變體裡，個體差異消失了

![Figure 5：對照與 rut2080 突變體中，同一隻果蠅左右兩顆 α2sc 的反應，以及組內對組間的相關](../../assets/hige2015b-fig5.jpg)

<small>圖片出處：Hige T, Aso Y, Rubin GM, Turner GC. *Nature* 526(7572):258–262 (2015)，Figure 5。© 2015 Springer Nature，版權屬原出版社，以教學與評論目的整張引用；全文（NIH 作者稿）見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4860018/)。</small>

> **原圖說（Figure 5）：** Cross-individual variability is lost in *rutabaga* mutants. **a**, Odor tuning of a pair of α2sc neurons on the left and right hemispheres in the same fly, recorded with GCaMP5 imaging (mean ± SEM). Data from five wild-type males. **b**, Same as a but *rut2080* males. **c**, Control males show higher variability across flies than within flies (n = 9 flies, p < 10−4, Tukey's post hoc test following two-way ANOVA). This difference is lost in *rut2080* hemizygous males, which show similar levels of variability both within and across flies (n = 8 flies, p > 0.995, Tukey's post hoc test). Interactions between the genotypes and comparison types (within versus across flies) were significant (p < 0.005, two-way ANOVA). Within-fly tuning correlations were not statistically different between the two genotypes (p > 0.65, Tukey's post hoc test).

**圖說中譯：** 跨個體的變異在 *rutabaga* 突變體中消失。(a) 同一隻果蠅左右腦半球一對 α2sc 神經元的氣味反應，以 GCaMP5 成像記錄（平均 ± 標準誤）。資料來自五隻野生型雄蠅。(b) 同 a，但為 *rut2080* 雄蠅。(c) 對照組雄蠅在不同果蠅之間的變異高於同一隻果蠅之內（n ＝ 9 隻果蠅，p < 10⁻⁴，兩因子變異數分析後的 Tukey 事後檢定）。這個差異在 *rut2080* 半合子雄蠅中消失，牠們在同一隻之內與不同隻之間顯示相近程度的變異（n ＝ 8 隻果蠅，p > 0.995，Tukey 事後檢定）。基因型與比較類型（同一隻之內對不同隻之間）之間的交互作用顯著（p < 0.005，兩因子變異數分析）。

**解讀：**

**c 格四根箱的方向，比「差異消失」這句話重要得多。** 本庫從圖判讀中位數：對照「同一隻之內」約 **0.73**、「不同隻之間」約 **0.15**；`rut2080`「同一隻之內」約 **0.62**、「不同隻之間」約 **0.60**。**差異之所以消失，是因為跨蠅相關從 0.15 爬到 0.60——也就是突變果蠅彼此變得更像**，而不是因為同一隻之內的一致性崩掉（兩個基因型的組內相關沒有顯著差異，p > 0.65）。

**這個方向排除了一個很自然的替代解釋。** 如果 `rutabaga` 突變只是讓反應變吵、量測變差，**組內與組間的相關會一起下降**；實際上組間上升、組內只微幅下降。**「變吵」解釋不了「變得更像」。**

**但也要看到論文自己指出的那條界線**：突變體的組內相關（0.62）確實比對照（0.73）低一些，趨勢的方向是「連左右協調也變差」，**只是沒有達到顯著**（p > 0.65）。**本庫不把它當成證據，但記下它的方向**，因為它關係到「`rutabaga` 是只負責製造差異，還是也負責維持兩側一致」。

**⚠️ a 格與 b 格的氣味組不同。** a（對照）印的是 Hep、Mch、Yst、Hya、Iaa、Vin、Oct、BtOH、EtOH ＝ **9 個**；b（`rut`）印的是 Hep、Iaa、BtOH、Oct、Vin、Mch、Yst、EtOH ＝ **8 個**。**c 格要比較兩個基因型的相關係數，而它們算在不同長度的向量上。** 論文沒有說明（※ 推論：兩圖的橫軸看起來都依該基因型的平均反應強度排序，所以差別可能出在排序而非氣味組——但 a 有 Hya 而 b 沒有、b 有 EtOH 而 a 的 EtOH 在最右端，**兩組確實不完全相同**）。

**a、b 兩格各只畫五隻果蠅，而 c 格的 n 是 9 與 8。** 圖說寫 "Data from five wild-type males"，所以展示的是子集。**這沒有問題，但要記得 a、b 的視覺印象（左右幾乎一樣高）是從 9 隻裡挑 5 隻畫出來的**，而論文沒有說明挑選的依據（`？待查`）。

---

## 相關

- 概念：[[c-sparse-coding]]（本篇定出這條路的終點）、[[c-kc-mbon-plasticity]]、[[c-valence-coding]]、[[c-camp-signaling]]、[[c-feedforward-inhibition]]、[[c-whole-cell-patch-clamp]]
- 實體：[[e-mbon]]、[[e-mbon-alpha2sc]]（本篇的主角）、[[e-mbon-alpha1]]、[[e-mbon-gamma1pedc]]、[[e-mbon-gamma4]]、[[e-mbon-gamma5beta2a]]、[[e-kenyon-cell]]、[[e-rutabaga]]、[[e-gcamp]]、[[e-split-gal4]]、[[e-ok107-gal4]]、[[e-c739-gal4]]、[[e-accessory-calyx]]
- 主題：[[t-stereotypy-to-individualization]]（本篇是這條線的終點，也是該頁長期點名欠缺的一篇）、[[t-mbon-to-action]]、[[t-dopamine-to-plasticity]]
- 綜述：[[syn-contradictions]]、[[syn-changelog]]
- [[numbers]] — 本篇貢獻了 17 型／19 型的涵蓋率、分類正確率三個數、各型的跨蠅相關排序、24 對的連結機率，以及 `rut` 實驗的四個中位數
- 來源：[[s-manna-2026-learning-individuality]]（**本篇在行為層次的對照實驗**：本篇量到個體化卻從未訓練過果蠅，該篇證明學習會持續擴大行為的個體差異卻從未量過神經元；兩篇合起來的那個實驗沒有人做過，見 [[syn-contradictions]]）、[[s-hige-2015-heterosynaptic-plasticity]]（同年同組人的另一面）、[[s-aso-2014-mb-architecture]]（工具與命名）、[[s-aso-2014-mbon-valence]]（族群分工的刻板性）、[[s-takemura-2017-alpha-lobe-connectome]]（同一個突觸的解剖）、[[s-caron-2013-random-convergence]]（上游抽籤）、[[s-li-2020-mb-connectome]]
- 待開頁面：`e-mz160-gal4`、[[e-mecamylamine]]（2026-12-06 已開頁）、`c-lifetime-sparseness`、[[e-lateral-horn]]（2026-12-03 已開頁；該頁開頭即記下「開頁門檻早已達到」這件事）、`c-population-coding`

## 出處

Hige T, Aso Y, Rubin GM, Turner GC (2015). Plasticity-driven individualization of olfactory coding in mushroom body output neurons. *Nature* 526(7572):258–262. https://doi.org/10.1038/nature15396

本篇為付費期刊論文，版權屬 **Springer Nature**。NIH 作者稿可於 https://pmc.ncbi.nlm.nih.gov/articles/PMC4860018/ 免費閱讀（PMC4860018，2016-05-07 起開放）。**本庫不散布全文 PDF**；本頁五張圖以教學與評論目的整張引用，逐圖標明出處與版權。PDF 首頁的使用條款原文：「Users may view, print, copy, and download text and data-mine the content in such documents, for the purposes of academic research, subject always to the full Conditions of use: http://www.nature.com/authors/editorial_policies/license.html#terms」。
