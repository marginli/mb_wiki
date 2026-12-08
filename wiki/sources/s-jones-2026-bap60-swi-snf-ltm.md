---
title: "The Drosophila SWI/SNF complex subunit Bap60 is required for training-induced gene transcription during long-term memory formation"
citation: "*GENETICS* 234(2): iyag207 (2026). doi: 10.1093/genetics/iyag207 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13643799/)（CC BY-NC-ND 開放取用，**禁止改作**）"
created: 2026-12-04
updated: 2026-12-08
tags: [source, active, mb-memory-dynamics]
confidence: medium
---
<!-- 本機 PDF：papers/2026-The%20Drosophila%20SWI-SNF%20complex%20subunit%20Bap60%20is%20required%20for%20training-induced%20gene%20transcription%20during%20long-term%20memory%20formation.pdf -->

# The *Drosophila* SWI/SNF complex subunit Bap60 is required for training-induced gene transcription during long-term memory formation

**果蠅 SWI/SNF 染色質重塑複合體的次單元 Bap60，是長期記憶形成期間訓練誘導轉錄所必需的**

| 項目 | 內容 |
|---|---|
| **出處** | *GENETICS* 234(2): iyag207 (2026). doi: 10.1093/genetics/iyag207 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13643799/)（CC BY-NC-ND 開放取用，**禁止改作**） |
| 日期 | 收稿 2026-06-15；接受 2026-07-24；**Advance Access 線上先行 2026-08-06**。卷期 234(2)、文章編號 iyag207。PMC13643799 |
| 通訊作者 | Jamie M. Kramer，jkramer@dal.ca；Dalhousie University 生化與分子生物學系，5850 College St, Halifax, Nova Scotia, Canada, B3H 4R2 |
| 作者 | 共 7 人：Spencer G. Jones、Nicholas Raun<sup>†</sup>、Calum Blackwood<sup>†</sup>、Neda Miandashti、Shanyn C. Bleeker、Abigail L. Henn、**Jamie M. Kramer\***。<sup>†</sup>「Equal contribution」標在**第二與第三作者**身上，不是第一與第二——所以第一作者 Jones 是單獨的第一作者。**與本庫有關的人：Jones、Miandashti、Kramer 三位同時是 [[s-jones-2025-memory-transcriptome-time-course]] 的作者**（Kramer 是該篇的兩位通訊作者之一） |
| 機構 | **只有一個**：Dalhousie University（加拿大哈利法克斯）生化與分子生物學系 |
| 資料庫 | 本篇產生的 RNA-seq 與 CUT&RUN 原始與處理後資料在 GEO 的 **GSE305647**。分析用的 R 套件 BinfTools 公開在 <https://github.com/kevincjnixon/BinfTools>。本篇**使用**（非產生）的外部資料：ENCODE／ModERN 的 Hr38（ENCFF144OZH）、Sr（ENCFF186BCY、ENCFF247KLE）、Pros（ENCFF363ZZQ）ChIP-seq，以及自家前作的蕈狀體 ATAC-seq（GEO **GSE273839**，Raun 2025） |
| 補充資料 | **補充圖 S1–S4 ＋ 補充表 S1–S7**。**本庫全部未取得**：本機 PDF 為 12 頁正文，補充檔是出版社網站上的一個 zip，自動下載被 PMC 與 Europe PMC 兩邊擋下（2026-12-04 試過）。受影響的七項列在「五、問題與限制」第 10 條 |
| 編輯／審查 | *GENETICS*（美國遺傳學會）。**編輯具名：J. Simpson**（PDF 末行 "Editor: J. Simpson"）。審查人姓名未列，本刊不公開審查歷程 |

> 與本庫有關的人：**本篇是 [[s-jones-2025-memory-transcriptome-time-course]] 的直接續作**，第一作者與通訊作者都相同（Spencer G. Jones、Jamie M. Kramer），Neda Miandashti 也同時出現在兩篇。**所以兩篇不是互相獨立的證實**：同一個實驗室、同一套求偶制約協定、同一套 INTACT 細胞核純化、同一條 `R14H06-GAL4` 驅動品系。兩篇的關係寫在「為什麼重要」。
>
> **本篇為 Creative Commons Attribution-NonCommercial-NoDerivs（CC BY-NC-ND）開放取用**（PDF 第 1 頁頁腳逐字："This is an Open Access article distributed under the terms of the Creative Commons Attribution-NonCommercial-NoDerivs licence"）。**這個授權禁止改作**，所以依本庫 2026-12-01 的規定，本頁的四張圖**一律整張原樣重製**，不裁分格、不改色、不加標註；要講某一格就在正文指名（例如「圖 3b」）。依本庫政策，全文 PDF 不進 repo，資料表「出處」列連到 PMC 免費全文。

---

## 為什麼重要

> 本節說的是這篇論文在本知識庫裡的位置。**完全不熟果蠅腦迴路的讀者請先看「科普文」一節。** 本頁的三個標記先交代：像 [[e-mushroom-body]] 這樣的雙中括號是指向本庫另一頁的內部連結；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據；「？待查」是值得查證但目前沒有來源可以回答的事，標了就先不填。

**收錄本篇之前，本庫的 53 篇來源裡問「長期記憶要打開哪些基因」的只有一篇（[[s-jones-2025-memory-transcriptome-time-course]]），而問「那些基因是怎麼被打開的」的一篇也沒有。** 那一篇把訓練後蕈狀體裡被打開的基因列成一張清單（它稱為「轉錄記憶痕跡」），並指認出兩個轉錄因子 *Hr38* 與 *sr*。但轉錄因子要作用在 DNA 上，前提是那段 DNA 包得不要太緊——真核細胞的 DNA 纏在核小體上，纏緊的區段連轉錄因子都靠不過去。**把核小體推開的那套機器叫染色質重塑複合體，而本篇問的就是：記憶形成時，那套機器有沒有在動？** **這是本庫第一篇去操作染色質重塑機器的來源**（前作做過 ATAC-seq，量的是染色質開不開，但沒有動過把它推開的那組零件）。相關概念見 [[c-transcriptional-memory-trace]]。

**它給出的答案比預期的乾淨：把 SWI/SNF 的一個核心次單元 *Bap60* 只在成蟲蕈狀體裡敲低一天，長期記憶整個歸零（記憶指數由約 21.8 掉到約 −4.8），而訓練誘導的轉錄也幾乎整個消失（對照組 128 個基因被訓練誘導，敲低組只剩 17 個）。** 但同一篇也給出一個不太合拍的結果：**那 17 個漏網的基因裡，正好就有 *Hr38* 與 *sr***——也就是前作指認出的那兩個轉錄因子。所以作者的結論是 Bap60 作用在即時早期基因**下游**，而不是把它們打開的那一步。本庫要補的是：**這個「下游」的結論在本篇裡沒有被直接檢驗過**（見限制第 4 條），它是由「IEG 還在、其他都沒了」這個模式推出來的。

**與庫內既有頁面的三條連線：**

1. **求偶制約。** 本篇是庫內**第三篇**用這套行為測驗的來源（前兩篇是 [[s-jones-2025-memory-transcriptome-time-course]] 與 [[s-kurata-2026-clock-neuron-octopamine-ltm]]），而它替 [[c-courtship-conditioning]] 補上了那一頁早就寫下的隱憂的第二與第三個實例：**記憶指數 MI 的分母是天真組的平均求偶指數，而天真組的分數貼著天花板**。本篇的 *Bap60* 與 *pros* 兩組都出現「長期記憶歸零、短期記憶指數卻顯著上升」的組合，而作者把後者讀成「短期記憶被增強」。本頁對此開了一條空缺（見限制第 8 條與 [[syn-contradictions]] 空缺 3.60）。
2. **「鞏固期要做什麼」的操作定義。** [[c-memory-consolidation]] 的「庫內的用法」表上，多數來源的作法是**在鞏固期施加一個干擾，再看記憶還在不在**（冷休克、蛋白質合成抑制、阻斷某群神經元、改變多巴胺活動、拿掉飢餓訊號、拿掉時鐘神經元的章魚胺）。**本篇是該表上目前唯一一筆把「基因型擾動」與「同一個基因型在蕈狀體細胞核裡的轉錄讀數」放在一起的來源**——前作 [[s-jones-2025-memory-transcriptome-time-course]] 兩件事都做了，但轉錄體量的是沒有受過藥物處理的果蠅，與行為那一半不是同一個處理。**要講精確：本篇的行為與 RNA-seq 也不是同一批果蠅**（做 RNA-seq 的果蠅訓練後 1 小時直接急凍，從未受測），**同一的是基因型與協定，不是個體。** ⚠️ 另外，本篇的擾動窗從訓練前 1 天就開始、涵蓋訓練本身，**所以它不是「鞏固期專一」的擾動**（見 [[c-memory-consolidation]] 陷阱 14 與本頁限制第 2 條）。
3. **成蟲期專一操作。** 本篇用 [[e-gal80ts]] 把敲低限制在訓練前 24 小時，與 [[s-jones-2025-memory-transcriptome-time-course]] 的長期記憶組完全相同。**這讓兩篇的行為資料真的可以並排看**，是庫內少見的情形（[[c-courtship-conditioning]] 的陷阱 2–4 列出了跨篇不可並比的四個理由，而本篇與前作在這四項上全部對齊）。

**最後一條，也是最容易被略過的一條：本篇的核心名詞「SWI/SNF」在本庫完全是新的。** **庫內沒有任何一篇自己做過蛋白質—DNA 結合的定位**（染色質免疫沉澱 ChIP 或它的替代方法 CUT&RUN）——[[s-jones-2025-memory-transcriptome-time-course]] 做過 ATAC-seq，也**使用**過他人的 ChIP-seq 資料，但沒有自己量過哪個蛋白黏在哪一段 DNA 上。所以本頁對 CUT&RUN（見「二、方法」）寫得比一般的方法段落細——**不是因為本篇的方法特別複雜，而是因為本庫沒有第二篇可以當參照。**

## 論文摘要（原文與中譯）

> **Abstract（原文逐字）：** Long-term memory (LTM) formation requires activated gene expression in response to neuronal activity. Chromatin remodeling is thought to play a role in this transcriptional response, but the mechanisms remain unclear. In *Drosophila melanogaster*, a transcriptional trace of courtship LTM training can be observed in the mushroom body (MB) during the memory consolidation phase after the end of training. We investigated the role of Bap60, a core subunit of the SWI/SNF chromatin remodeling complex, in the transcriptional trace of memory consolidation. Knockdown of Bap60 in the adult MB impaired LTM. Transcriptome analysis of MB neurons following training revealed disruption of training-induced transcription in Bap60 knockdown MBs. MB-specific CUT&RUN for Brm was used to map SWI/SNF binding sites and identify 142 Bap60-regulated Brm-bound genes. Bap60 was not required for training-induced activation of immediate early genes (IEGs), *Hr38* and *sr*, which encode critical LTM transcription factors. This suggests that Bap60 regulates LTM gene induction downstream of, or in cooperation with IEGs. In support of this, we identified Sr binding sites at 43/142 of Bap60-regulated Brm-bound genes. Among the Bap60 and Sr target genes, we identified *prospero*, encoding a transcription factor with known roles in MB development. Knockdown of Prospero in the adult MB impaired LTM, and Prospero DNA-binding sites were identified at 46/142 of Bap60-regulated Brm-bound genes. This suggests that Prospero is an important transcription factor for LTM within the Bap60-regulated gene network. This work implicates Bap60 as a central player in the activation of the transcriptional trace of memory consolidation.

**中譯**（本節為忠實翻譯，非自撰內容）：長期記憶（LTM）的形成，需要基因表現對神經元活動作出被活化的反應。染色質重塑被認為在這個轉錄反應裡扮演某種角色，但機制仍不清楚。在黑腹果蠅中，求偶長期記憶訓練的**轉錄痕跡**可以在訓練結束之後的記憶鞏固期，於蕈狀體（MB）中被觀察到。我們研究了 SWI/SNF 染色質重塑複合體的核心次單元 Bap60 在記憶鞏固轉錄痕跡中的角色。在成蟲蕈狀體中敲低 Bap60 會損害長期記憶。訓練後對蕈狀體神經元做的轉錄體分析顯示，Bap60 敲低的蕈狀體中訓練誘導的轉錄被破壞。我們以蕈狀體專一的 Brm CUT&RUN 來繪製 SWI/SNF 的結合位點，並指認出 **142 個受 Bap60 調控且被 Brm 結合的基因**。Bap60 **不是**即時早期基因（IEG）*Hr38* 與 *sr* 的訓練誘導活化所必需的，而這兩個基因編碼長期記憶的關鍵轉錄因子。這顯示 Bap60 調控長期記憶基因誘導的位置，在 IEG 的下游、或與 IEG 合作。支持這一點的是，我們在 142 個受 Bap60 調控、被 Brm 結合的基因中的 **43 個**上指認出 Sr 的結合位點。在 Bap60 與 Sr 的目標基因當中，我們指認出 *prospero*，它編碼一個在蕈狀體發育上已知有角色的轉錄因子。在成蟲蕈狀體中敲低 Prospero 會損害長期記憶，而 Prospero 的 DNA 結合位點出現在 142 個中的 **46 個**上。這顯示 Prospero 是 Bap60 調控的基因網絡中一個對長期記憶重要的轉錄因子。本研究指出 Bap60 是記憶鞏固轉錄痕跡被活化時的一個核心角色。

---

## 科普文

想像一間很大的圖書館，書架上每一本書都是一個基因。要「讀」某一本書（也就是打開某個基因、讓它製造蛋白質），得先有人把它從架上抽出來。問題是，這間圖書館的書不是整齊排著的——**大部分的書被一圈一圈的繩子綁在柱子上，綁緊的那幾本，誰都抽不出來。**

真實的細胞裡，那些「柱子」叫**核小體（nucleosome）**：DNA 像線一樣纏在一團蛋白質上。纏得緊的段落，負責讀取基因的機器根本靠不過去。所以細胞另外養了一組工人，專門把核小體推開、鬆開繩子——**這組工人就叫染色質重塑複合體（chromatin remodeling complex），本篇研究的 SWI/SNF 是其中最有名的一套。** 它由十幾個零件組成，本篇盯的是其中一個核心零件 **Bap60**，以及負責出力的那個馬達 **Brm**。

**為什麼要在記憶上問這件事？** 因為記憶有長短之分，而長短的差別正好卡在「要不要打開新的書」。短期記憶靠的是現成的蛋白質被修改一下，幾十分鐘內就能完成；**長期記憶不一樣，它需要細胞真的去打開一批基因、做出一批新的蛋白質。** 這一點已經有幾十年的證據：在訓練後給動物吃阻止蛋白質合成的藥，短期記憶照常，長期記憶就不見了。（本篇引言為這一段引的最早幾篇是 1976 年的兩篇與 1986 年的一篇；庫內自己做過這個實驗的來源見 [[c-memory-consolidation]]。）

本篇用的學習作業叫**求偶制約（courtship conditioning）**。作法是把一隻沒交配過的公蠅和一隻已經交配過、不想再交配的母蠅關在一起七個小時。母蠅一直拒絕，公蠅一直被打回票。隔一天再給牠一隻新的母蠅，**受過挫折的公蠅求偶的時間明顯變少**——那就是牠記得的證據。量的方式是算牠在十分鐘裡有幾成的時間在求偶（求偶指數），再把受訓組和沒受訓組的差距換算成一個分數（記憶指數）。詳細定義見 [[c-courtship-conditioning]]。

**第一步：把工人調走，看記憶還在不在。** 研究者用 RNA 干擾把 *Bap60* 在蕈狀體裡敲低——蕈狀體是果蠅腦中負責記憶的構造。重點是**時機**：他們用一個溫度開關，讓敲低只在訓練前一天才啟動，所以果蠅的腦是正常發育長大的，缺的只有成年以後這一天份的 Bap60。結果很清楚：**長期記憶完全不見了**（記憶指數從約 21.8 變成約 −4.8，也就是受訓組和沒受訓組已經分不出來）。**短期記憶不但還在，分數反而比對照組高。**

**第二步：打開果蠅的腦，看基因有沒有被打開。** 這一步最花工。他們用一種叫 **INTACT** 的手法，在蕈狀體的細胞核上掛一個可以被抗體勾住的標籤，再用磁珠把這些細胞核從一整顆頭裡撈出來——這樣量到的就只有記憶中樞的基因活動，不會被腦裡其他幾十種細胞稀釋。訓練結束一小時後取樣，正是記憶鞏固正在進行的時候。

結果是全篇最有力的一格：**正常果蠅有 128 個基因因為訓練而被打開；敲低 Bap60 的果蠅只剩 17 個。** 換句話說，**工人被調走之後，書還在架上，但幾乎沒有一本被抽出來。** 而且被壓下去的不是隨機一批基因——把「學習與記憶」「行為」「軸突」「突觸」這幾類基因整批拿來看，正常果蠅每一類都整體升高，敲低組每一類都沒有動靜；拿一批隨機挑的基因當對照，兩種果蠅都沒有動靜。**所以這不是整個細胞癱瘓，是「對訓練作出反應」這件事被切斷了。**

**第三步：工人到底站在哪些書前面？** 知道工人重要，還得知道它在哪裡動手。他們給馬達 Brm 接上一個標籤，用 **CUT&RUN** 這個方法把 Brm 在基因體上的落腳點一個一個找出來——這個方法的原理是讓一把剪刀跟著抗體走，剪刀只剪抗體附近的 DNA，剪下來的碎片拿去定序，就知道蛋白質黏在哪裡。全蕈狀體共找到 6,504 個落腳點，對應 4,388 個基因。把這份名單和前面那批「需要 Bap60 才打得開」的 468 個基因取交集，剩下 **142 個**——這 142 個就是最有可能被 SWI/SNF 直接管的基因。

**第四步，也是最出人意料的一步。** 前面提過敲低之後還有 17 個基因照樣被打開。研究者一看名單，發現其中兩個正是自家前一篇論文指認出的記憶關鍵轉錄因子 ***Hr38* 與 *sr***。這兩個基因屬於一類叫**即時早期基因**的東西：細胞一被刺激，它們幾分鐘內就被打開，然後去打開別的基因（見 [[c-activity-regulated-gene]]）。**它們的啟動子上明明就坐著 Brm，可是把 Bap60 拿掉，它們照樣被打開。**

**這給了一個相當具體的分工圖像：即時早期基因自己不需要這組工人就能被讀出來，但它們接著要打開的那一大批基因需要。** 作者於是去查 Sr 這個轉錄因子黏在哪些基因上，發現 142 個裡有 43 個有它的結合位——Bap60 和 Sr 看起來在同一批基因上工作。

**第五步：從名單裡挑一個出來驗證。** 那 43 個基因裡有 7 個自己也是轉錄因子，其中一個叫 ***prospero***（Pros）。這個名字在果蠅發育研究裡很有名：腦子發育時缺了它，蕈狀體的某一部分長不出來。但**從來沒有人問過成年果蠅的蕈狀體還需不需要它**。研究者照著同一套流程把 *pros* 在成蟲蕈狀體裡敲低，結果和敲低 *Bap60* 幾乎一模一樣：**長期記憶歸零、短期記憶分數上升。**

**本篇留下的最大保留，在於時間。** 全部的轉錄資料都只有一個時間點：七小時訓練結束後的一小時。**所以「Bap60 不是 IEG 所必需的」這句話，嚴格說只在這一刻成立**——一小時之前或之後的事，這篇一個字也不能說。作者自己也承認另一個限制：Brm 的落腳點是在一般飼養、沒有特別訓練過的果蠅身上量的，所以分不出哪些落腳點是記憶造成的、哪些本來就在。

**最後一點，是最容易被誤讀的一點。** 「敲低 Bap60 之後短期記憶的分數上升」聽起來像是「短期記憶被增強了」，本篇也是這樣寫的。但這個分數的算法是「沒受訓的果蠅求偶多少，減去受訓的求偶多少，再除以沒受訓的」，而**沒受訓的果蠅本來就幾乎一直在求偶，分數貼著上限，再高也高不上去。** 任何讓果蠅整體變得不那麼愛求偶的操作，都會讓受訓組掉得比沒受訓組多，於是分數看起來變高。**本篇沒有做能夠區分這兩種解釋的對照，所以「短期記憶被增強」這句話，本庫建議讀成「這個分數上升了」。**

---

## 專業文

### 一、概述

**主要問題：長期記憶形成時，蕈狀體神經元裡的訓練誘導轉錄需不需要 SWI/SNF 染色質重塑複合體？若需要，它作用在哪一層——即時早期基因本身，還是它們的下游？**

**重要性：這是一個「中間環節」的問題，而中間環節正是這條研究線上最薄的一段。** 兩端都已經相當清楚：一端是行為與訊號（長期記憶需要新的轉錄與轉譯，CREB 是起點），另一端是結果（訓練後蕈狀體裡有一批基因被打開）。中間那一步——**DNA 要先被鬆開，轉錄因子才靠得過去**——在果蠅的整隻動物層次上，本篇之前只有同實驗室的 Chubak et al. 2019（*Dis Model Mech*）做過 SWI/SNF 各次單元的記憶篩選，以及 Nixon et al. 2019（*Am J Hum Genet*）在剛羽化成蟲身上做的 *Bap60* 敲低。**兩篇都不在本庫內**（本頁所有關於它們的敘述都轉引自本篇正文）。

**發表當時的領域現狀（2026）。** 本篇把自己放在三組文獻之間：

1. **哺乳類的 nBAF。** Lessard et al. 2007、Wu et al. 2007、Vogel-Ciernia et al. 2013 指出哺乳類有一套神經元專屬的 SWI/SNF（稱 nBAF，以 Baf53B 次單元為特徵），Baf53B 是培養細胞樹突生長、以及成年小鼠突觸可塑性與記憶所必需的。但 **Baf53B 調不調控 IEG 表現，文獻互相矛盾**（Rowland et al. 2022）。
2. **培養神經元裡的「活動依賴組裝」。** Kim et al. 2021、Cornejo et al. 2024、Gourisankar et al. 2025 三篇指出：用氯化鉀讓培養的鼠神經元去極化，SWI/SNF 的次單元會被磷酸化並組裝成複合體；干擾這個過程會改變 IEG 誘導的幅度與時序，**但不會讓 IEG 誘導完全消失**——例如 SMARCC2 缺失的細胞裡 cFos 的誘導與野生型無法區分（Gourisankar et al. 2025）。**本篇的 IEG 結果與這一組文獻方向一致**，而且是第一次在完整動物身上看到。
3. **人類疾病。** SWI/SNF 次單元的突變是智能障礙的主要成因之一（Cenik & Shilatifard 2021、Valencia et al. 2023）；*Bap60* 的人類同源基因 *SMARCD1* 的自體顯性突變造成一種罕見的 Coffin–Siris 症候群（Nixon et al. 2019）。本篇特別指出：**自己的實驗只敲低一天、很可能只是部分喪失，而「部分喪失」反而比完全缺失更接近疾病的情形。**

**體裁：原著研究論文。** `confidence` 標 `medium` 而非 `high`，理由有三：**轉錄體的生物重複只有 N = 2**（驗證資料集 n = 4）；**補充資料本庫全部未取得**；以及下文限制第 1 條與第 2 條的兩項與圖面不符的敘述。

### 二、方法

```mermaid
flowchart TD
  A["果蠅：R14H06-GAL4 × UAS-RNAi<br/>搭 tub-GAL80ts，18 °C 養育"] --> B["羽化後單獨飼養<br/>（方法節：18 °C 共 4 天；圖 1a 示意圖畫 3 天）"]
  B --> C["訓練前 24 h 移到 29 °C<br/>→ GAL80ts 失效，RNAi 開始"]
  C --> D1["行為：求偶制約<br/>LTM 訓練 7 h → 隔離 20–24 h → 測 10 min<br/>STM 訓練（方法節 2 h／圖 1a 畫 1 h）→ 隔離 1 h → 測 10 min"]
  C --> D2["分子：訓練結束後 1 h 液氮急凍<br/>每組約 50 隻公蠅的頭"]
  D2 --> E["INTACT：Unc84::GFP 標記核膜<br/>抗 GFP 磁珠純化蕈狀體細胞核"]
  E --> F1["RNA-seq（N = 2／條件）<br/>DESeq2 Wald 檢定＋BH-FDR"]
  E --> F2["CUT&RUN：Brm-GFP、Brm-TY1、<br/>H3K4me3、IgG；SEACR 叫峰"]
  F1 --> G["468 個 Bap60 調控基因"]
  F2 --> H["6,504 個 Brm 結合區 → 4,388 個基因"]
  G --> I["取交集：142 個<br/>Bap60 調控且 Brm 結合的基因"]
  H --> I
  I --> J["與 ENCODE／ModERN 的 Sr、Hr38、Pros<br/>ChIP-seq ∩ 蕈狀體 ATAC 開放區 取交集"]
  J --> K["挑出 pros → 回到行為驗證"]
```

**行為（求偶制約）。** 公蠅羽化後單獨養在 96 孔盤裡（每孔 500 µL 食物）**5 天**，分成天真與受訓兩組。**長期記憶**：單次 **7 小時**訓練，再隔離 **20–24 小時**。**短期記憶**：方法節寫與已交配母蠅配對 **2 小時**，再隔離 1 小時——**但圖 1a 的時程示意圖畫的是「Training (1h)」**（⚠️ 見限制第 2 條）。測驗時換一隻新的已交配母蠅，錄 10 分鐘。求偶指數 **CI ＝ 10 分鐘內花在求偶行為的時間百分比**；記憶指數 **MI ＝(平均 CI<sub>天真</sub> − 平均 CI<sub>受訓</sub>)／平均 CI<sub>天真</sub>**（引 Keleman et al. 2007）。**⚠️ 本篇與前作把 MI 乘以 100 呈現**：圖 1a 與圖 4c 的 MI 軸到 40，所以對照組寫的是 21.8 而不是 0.218。本頁一律沿用論文的 0–100 刻度（見 [[c-courtship-conditioning]] 性質 3）。統計：天真 vs 受訓的 CI 用**雙尾 Mann–Whitney 檢定**，離群值以 ROUT 法剔除（GraphPad Prism v10.4.1，FDR ＝ 1%）；基因型之間的 MI 用**雙尾隨機化檢定，10,000 次拔靴重抽**（引 Koemans et al. 2017）。定義與跨篇不可並比的理由見 [[c-courtship-conditioning]]。

**基因操作。** 驅動品系 `R14H06-GAL4`（BDSC #48677，表現於 MBγ 與一部分 MBα/β，見 [[e-r14h06-gal4]]）。**時間控制靠 `αTub84B` 啟動子驅動的 [[e-gal80ts]]**：18 °C 養育以阻止發育期表現，訓練前 1 天移到 29 °C。RNAi 來自哈佛 TRiP 收藏：`UAS-Bap60RNAi` 為 BDSC #32503（前人已驗證過，引 Chubak 2019、Nixon 2019）、`UAS-pros RNAi` 為 BDSC #42538。**對照組有兩種，用途不同**：`UAS-mCherryRNAi`（BDSC #35785，同時控制遺傳背景與 RNAi 本身可能的脫靶效應）用於 *Bap60* 組；`BDSC #36304`（*pros* RNAi 的背景）與 `attP40` 空著陸位點用於 *pros* 組。另有第三個背景對照品系 **BL36303**，只用在驗證用的 RNA-seq。**分區標記**：`R71G10-GAL4`（BDSC #39604）標 MBα/β、`MB008B` split-GAL4（BDSC #68291，[[e-mb008b]]）標 MBγ——⚠️ **結果節把這兩條品系的指派寫反了，見限制第 2 條第四項**。

**INTACT 細胞核純化**（見 [[e-intact]]）。約 50 顆頭在含 0.3% NP-40 的緩衝液中以 Dounce 研磨器勻漿，過 40 µm 濾網。**RNA-seq 用抗 GFP 抗體（Invitrogen G10362）接磁珠免疫沉澱；CUT&RUN 改用 Pan Mouse IgG Dynabeads 預接小鼠抗 GFP（Sigma 11814460001）。** 作者自陳一個限制：**細胞核內的 RNA 無法用來評估 RNAi 的敲低效率**，因為 RNAi 只作用在已經輸出到細胞質的成熟 mRNA——**所以本篇全篇沒有任何一個敲低效率的數字**（⚠️ 見限制第 5 條）。

**RNA-seq。** 主資料集用 Nugen Ovation *Drosophila* RNA-seq System 1–16 套組建庫；驗證資料集（BL36303）用 NEBNext Ultra II Directional ＋ QIAseq FastSelect-rRNA Fly 去核糖體 RNA。皆在 Illumina NovaSeq 6000（S4 v1.5 200-cycle）跑 100 bp 雙端。**主資料集 N = 2／條件、平均每樣本 239,898,050 條讀序**（HTSeq-count 對應到註釋基因者平均 145,540,296 條）；**驗證資料集 n = 4／條件、平均 45,503,633 條**（featureCounts 平均 34,985,350 條）。比對用 STAR v2.7.5a 對 Ensembl release 103（dm6），只保留唯一比對且錯配 ≤ 4 者。**過濾掉 rRNA、其他非編碼 RNA、Y 染色體基因、粒線體基因，以及正規化表現量最低的三分之一，留下 8,626 個穩定表現的基因**（⚠️ 圖 1e 寫 n = 8,338，見限制第 3 條）。差異表現用 DESeq2 v1.30.1，雙尾 Wald 檢定、BH-FDR；**判準寫成「FDR < 0.05 或 FDR < 0.1」**（原文如此，兩個門檻並列、沒有說哪個結果用哪個）。GO 富集用 PANTHER Molecular Function GO-Slim，單尾 Fisher 精確檢定＋BH-FDR < 0.05。

**CUT&RUN。** 每個重複約 50 顆成年公蠅頭。果蠅同時帶 `5×UAS-Unc84::2×GFP`（R14H06-GAL4 驅動）與一個 **FlyFos 基因體構築**（TransgenOme 專案 clone 1686682740821248 G09，源自 FlyFos026944），表現 C 端接 `2×TY1-sGFP-V5-preTEV-BLRP-3×FLAG` 標籤的 Brm，插在第 2 染色體的 attP40 著陸位點。用 EpiCypher CUTANA CUT&RUN Kit v3，依 Jauregui-Lozano et al. 2021 的修改從「Antibody Binding」那一節開始。**抗體各 0.5 µg：抗 GFP（Sigma 11814460001）與抗 TY1（ThermoFisher A01004-40），4 °C 隔夜旋轉。** 品管用 SNAP-CUTANA K-MetStat Panel 加入 H3K4me3 與 IgG 樣本：**結果為 H3K4me3 的標的專一性 100%、IgG 無富集**。平均每樣本 20,529,279 條讀序。Bowtie2 v2.4.1（`-x 2000 --very-sensitive`）比對 dm6，SEACR（`norm` ＋ `stringent`）叫峰。**SEACR 得到 Brm-TY 11,498 個峰、Brm-GFP 11,061 個峰、H3K4me3 10,340 個峰，FRiP 分別為 0.284、0.275、0.175。** **「Brm 結合區」定義為在 GFP 與 TY1 兩套資料裡都高於 IgG 的區域，共 6,504 個**，以 ChIPseeker v1.26.2 註釋到 **4,388 個基因**。

**外部 ChIP-seq。** Hr38、Sr、Pros 的位點取自 ENCODE（ENCFF144OZH、ENCFF186BCY、ENCFF247KLE、ENCFF363ZZQ；Luo et al. 2020），以 ENCODE 的 optimal IDR 門檻叫峰。**這些資料來自全胚胎或蛹，不是蕈狀體**，所以作者把它們與自家前作的蕈狀體 ATAC-seq 開放區（GSE273839，Raun et al. 2025）取交集，以「在成蟲蕈狀體裡有可能被結合」為篩選條件。作者自陳：**這會減少偽陽性，但也會漏掉蕈狀體專屬或記憶誘導專屬的結合位**；且 **Hr38 的峰數只有 523，遠少於 Sr 的 2,131**。

**免疫染色與顯微鏡。** 腦在冰冷 4% 多聚甲醛中室溫固定 45 分鐘，5% 正常山羊血清阻斷 1 小時，一抗 4 °C 隔夜（抗 GFP 1:100 Invitrogen G10362；**抗 Prospero 1:20 DSHB MR1A**；抗 Dac 1:50 DSHB mAbdac1-1），二抗 Alexa Fluor 488／568／594 各 1:300，SlowFade 封片。Zeiss LSM 710 或 Leica SP8 取像。**Pros 強度的量法要注意：以 ImageJ 在 UNC84::GFP 陽性細胞核界定的 ROI 內量最大 z 投影的平均強度，再用周圍腦組織（扣掉 ROI）的平均與標準差做 z 分數正規化。每個條件至少 3 顆腦，雙尾 t 檢定。**

### 三、結果

#### 3.1 成蟲期專一敲低 *Bap60* 讓長期記憶歸零，短期記憶的分數反而上升（圖 1a）

訓練前 24 小時才啟動的 *Bap60* 敲低，產生兩個方向相反的行為結果：

| 測驗 | 基因型 | 天真 CI | 受訓 CI | 天真 vs 受訓 | 記憶指數 MI | 對照 vs 敲低（MI） |
|---|---|---|---|---|---|---|
| 短期 | 對照 | 約 0.93（N ＝ 41） | 約 0.75（N ＝ 44） | *P* < 0.0001 | 約 **19.5** | *P* < 0.0001 |
| 短期 | *Bap60* 敲低 | 約 0.875（N ＝ 44） | 約 0.56（N ＝ 48） | *P* < 0.0001 | 約 **36** | （同上） |
| 長期 | 對照 | 約 0.90（N ＝ 53） | 約 0.705（N ＝ 50） | *P* < 0.0001 | 約 **21.8** | *P* < 0.0001 |
| 長期 | *Bap60* 敲低 | 約 0.755（N ＝ 45） | 約 0.79（N ＝ 61） | **n.s.** | 約 **−4.8** | （同上） |

> CI 與 MI 的數值為 ※ 從圖 1a 判讀（誤差約 ±0.015 與 ±1）；*N* 與 *P* 為圖上印出的值。四列的 MI 都能由同列的兩個 CI 驗算（**比值再乘以 100，因為論文用 0–100 的刻度**）：(0.93 − 0.75)/0.93 × 100 ＝ 19.4；(0.875 − 0.56)/0.875 × 100 ＝ 36.0；(0.90 − 0.705)/0.90 × 100 ＝ 21.7；(0.755 − 0.79)/0.755 × 100 ＝ −4.6。

**長期記憶那一格是乾淨的陰性結果**：敲低組的受訓 CI 甚至略高於天真組，MI 為負，天真 vs 受訓不顯著。**短期記憶那一格則需要小心**：MI 由約 19.5 升到約 36，作者寫成 "overall STM was significantly enhanced relative to genetic controls"。作者也注意到**兩種測驗裡敲低組的天真 CI 都低於對照**，但把它處理成一個排除性的論證（「果蠅仍然積極求偶，所以沒有感覺或運動缺陷」），**沒有討論它對 MI 的影響**——而 MI 的分母正是天真 CI（見限制第 8 條）。

作者自陳的保留：**只敲低一天，可能只是部分喪失 Bap60，所以不能排除 Bap60 在短期記憶上也有角色**；並引自家 Chubak et al. 2019 說干擾 SWI/SNF 確實會影響短期記憶。

#### 3.2 Bap60 是訓練誘導轉錄所必需的（圖 1b、1c）

訓練結束 1 小時後取蕈狀體細胞核做 RNA-seq，四個條件（對照／敲低 × 天真／受訓）。**兩個方向的差異分析：**

- **訓練效應。** 對照組有 **128 個基因**被訓練顯著誘導；*Bap60* 敲低組只有 **17 個**，其中 **8 個**與對照重疊。
- **基因型效應。** 天真狀態下兩個基因型只差 **202 個基因**（129 個下降／73 個上升）；受訓狀態下差 **971 個**（387 個下降／584 個上升）。

**「Bap60 調控基因」的定義由兩群合併而成：**（a）在對照組被訓練誘導、但在敲低組沒有的 **120 個**（＝ 128 − 8，可驗算）；（b）受訓之後敲低組顯著低於對照組的 **387 個**。合併後共 **468 個**。

> **※ 本庫推算：兩群的重疊是 39 個**（120 ＋ 387 − 468 ＝ 39）。**論文只說「這兩群顯著重疊」，沒有給這個數字**，也沒有給重疊的檢定值。
>
> ⚠️ **注意同一段裡有兩個 39，彼此無關。** 上面推算出的重疊數是 39；而圖 1d 的 GO 分析中「transcription regulator activity」（GO:0140110）這一項對應的是 **39 個** Bap60 調控基因。**兩個 39 只是恰好相同**，本庫在此點名，以免日後被誤當成同一組基因。

圖 1c 把這 468 個基因的 z 分數正規化表現量畫成四欄點圖：對照組受訓顯著高於對照組天真（`****`），敲低組的兩欄都更低，而且**敲低組的天真基線本身就顯著低於對照組的天真**。**所以 Bap60 不只是「讓訓練誘導發生」，它在沒有訓練時也維持著這批基因的基礎表現量。**

#### 3.3 被壓下去的是「對訓練作出反應」這件事，不是全部轉錄（圖 1d、1e）

GO 分子功能富集（圖 1d）列出 *P* 值最小的十項（圖標題為 "Top 10 significant GO:MF terms"，**所以顯著項可能不只十個，論文沒有給總數**），**其中六項與離子通道或跨膜運輸有關、三項是各種「binding」、一項是「transcription regulator activity」**（39 個基因）。

> **視覺陷阱：圖 1d 的兩組長條用兩套刻度，而清單的排序只跟其中一套走。** 藍條（Enrichment）讀上方 0–10 的軸，黃條（−Log<sub>10</sub> *P*）讀下方 0–3 多的軸。**十項是依 *P* 值排的**（黃條由約 3.70 遞減到約 3.40，※ 從圖判讀：以下方軸的 0／1／2／3 四個標籤定標，每單位約 46.5 px，十根黃條的右端依序落在 3.70、3.61、3.55、3.53、3.53、3.46、3.46、3.40、3.40、3.40），**而富集倍數完全不是這個順序**：排第一的 "binding" 富集約 1.5 倍（全圖最低），排第六的 "voltage-gated potassium channel activity" 富集約 9.3 倍（全圖最高）。**而且十項的 −Log<sub>10</sub> *P* 全擠在 3.40 到 3.70 之間（*P* 約 2.0 × 10⁻⁴ 到 4.0 × 10⁻⁴），連兩倍都不到，更談不上數量級的差別**——換句話說，這個排序幾乎不帶資訊。

圖 1e 才是本節最有說服力的一格。作者把**所有蕈狀體表現基因**按七個 GO 關鍵字各取一群（learning or memory、behaviour、axon、synaptic、signal、calcium、stimulus），各群取平均 z 分數。**七群互相重疊、不是一個分割**（七群的 *n* 相加為 5,415，而全部表現基因是 8,338；原文用語是 "GO-term clusters containing key words"）：

| 基因組 | *n* | 對照天真 | 對照受訓 | 敲低天真 | 敲低受訓 |
|---|---:|---:|---:|---:|---:|
| Learning or memory | 140 | −0.244 | **0.444** | −0.151 | −0.048 |
| Behaviour | 449 | −0.100 | **0.258** | −0.093 | −0.066 |
| Axon | 338 | −0.149 | **0.256** | −0.038 | −0.068 |
| Synaptic | 520 | −0.190 | **0.239** | −0.003 | −0.006 |
| Signal | 1,554 | −0.114 | 0.119 | 0.008 | −0.012 |
| Calcium | 52 | −0.119 | 0.082 | 0.005 | 0.032 |
| Stimulus | 2,362 | −0.059 | 0.074 | −0.021 | −0.006 |
| **All expressed genes** | **8,338** | 0.012 | 0.039 | −0.045 | −0.006 |
| **Random sampling** | **661** | 0.031 | 0.029 | −0.079 | 0.015 |

> 數值逐格抄自圖 1e（圖上印出數字，非判讀）。**兩列對照（all expressed、random sampling）的對照受訓與對照天真之差只有 0.027 與 −0.002，而 learning or memory 一列是 0.688**——這個對比是本節論證的全部重量所在。

⚠️ **「All expressed genes」的 *n* ＝ 8,338，而方法節寫過濾後留下 8,626 個穩定表現的基因。** 兩個數字相差 288，論文沒有說明。**本庫無法判斷是哪一個版本的基因集**（補充表 S2、S3 未取得）：`？待查`。

#### 3.4 Brm 的落腳點：6,504 個區域、4,388 個基因（圖 2）

帶標籤的 Brm 蛋白在蕈狀體（以及所有觀察到的腦細胞核）都有核內定位（圖 2a）。CUT&RUN 得到 **6,504 個 Brm 結合區，對應 4,388 個基因**；其中 **3,075 個**同時有 H3K4me3 富集。**67.6% 的結合區落在註釋轉錄起始位點 3 kb 以內**（圖 2c：啟動子 67.6%、遠端調控元件 32.4%）。

> **※ 本庫推算：3,075／6,504 ＝ 47.3%。** 正文寫 "Brm binding patterns showed strong concordance with H3K4me3-marked active promoters"，**而不到一半的 Brm 結合區帶有 H3K4me3**。論文只給了 3,075 這個絕對數，沒有給比例。**這不等於說作者寫錯**——H3K4me3 自己也只叫出 10,340 個峰，偵測不完全會壓低重疊率——**但「strong concordance」這個形容詞背後的數字是 47%，引用時應該一起寫出來。**

把 4,388 個 Brm 結合基因與 468 個 Bap60 調控基因取交集，得到 **142 個**（圖 2d 的范氏圖：326 ＋ 142 ＝ 468 ✓、4,246 ＋ 142 ＝ 4,388 ✓）。**142／468 ＝ 30.3%**，圖 2e 顯示這 142 個在對照組受訓時強烈誘導、在敲低組完全沒有誘導。

> **※ 本庫推算，而且方向與論文的語氣相反：這個 30% 很可能不是富集。** 論文為 Sr 的重疊做了超幾何檢定（*P* ＝ 6.09 × 10⁻⁷，見 3.6），**卻沒有為 Brm 與 Bap60 調控基因這個重疊做任何檢定**（已 `grep` 全文 `hypergeometric`、`Fisher`、`P =`：全文只有 Sr 的重疊做了超幾何檢定；`Fisher` 另出現在方法節的 GO 富集與三處廠商名 ThermoFisher，`P =` 另出現在補充圖 S3b 的 *P* ＝ 0.034——**都不是重疊檢定**）。用論文自己的數字估一個基線：差異分析的基因宇宙是 8,626 個穩定表現基因；若那 4,388 個 Brm 結合基因大部分落在這 8,626 個之內，隨機期望的重疊比例就是 4,388／8,626 ＝ **50.9%**，遠高於觀察到的 30.3%。**要讓 30.3% 構成富集，得有超過四成的 Brm 結合基因落在「蕈狀體不表現」的那一側**（精確地說：8,626 個裡的 Brm 結合基因要少於 2,617 個，＝ 142／468 × 8,626）——**而 Brm 的結合位有三分之二在啟動子、而且與 H3K4me3 這個活躍啟動子標記共定位，這與「它們大多不表現」是相衝突的。**
>
> **不確定範圍：** 4,388 是對全基因體註釋的，本庫不知道其中有幾個在那 8,626 個裡（補充表 S5 未取得），所以**上面是一個方向性的論證，不是一個算出來的 *P* 值**。本庫的結論只到這裡：**「142 個共同目標」是一份候選名單，不是一個富集的統計結果，而論文的敘述（"candidate genes that might be directly regulated"）其實也只說到候選**——但摘要把 142 寫成一項成果，讀者容易讀成富集。

這 142 個基因的功能註釋（論文逐一點名）：神經傳遞物質分泌調控（*Ih*、*cpx*、*Rim*、*Syt4*、*CASK*）、突觸可塑性（*brp*、*Sap47*）、鉀離子跨膜運輸（*shab*、*Atpα*、*Irk3*、*Task6*），以及 **24 個註釋到 DNA 模板轉錄**，其中包括 *crp*、*dati*、*FoxK*、*mirr*、*chinmo*、*jim*、***pros***、*scrt*。

#### 3.5 *Hr38* 與 *sr* 的誘導不需要 Bap60（圖 3）

敲低之後仍被顯著誘導的 17 個基因裡，有兩個是前作指認的記憶 IEG：*Hr38* 與 *sr*（見 [[c-activity-regulated-gene]]）。CUT&RUN 顯示 **Brm 結合在兩者的啟動子上，而且位置落在前作量到的蕈狀體開放染色質區內**（圖 3c、3d）。

**圖 3a、3b 印出的 FDR 值（圖上原印）：**

| 基因 | 對照（天真 vs 受訓） | *Bap60* 敲低（天真 vs 受訓） |
|---|---|---|
| *Hr38* | **FDR < 0.0001** | **FDR < 0.0001** |
| *sr* | **FDR ＝ 0.11** | **FDR ＝ 0.002** |

⚠️ **本節有兩處要特別記下來，而且都與論文正文的敘述不一致。**

**第一處：正文引用的兩個倍數，與圖上對照組的柱高對不上，卻與敲低組對得上。** 正文寫 "*Hr38* transcript levels increased ∼5.7-fold and *sr* ∼2.4-fold after training **in controls**"。從圖 3a、3b 的柱高判讀（※ 從圖判讀，誤差約 ±5%）：

| 基因 | 對照天真 | 對照受訓 | 對照倍數 | 敲低天真 | 敲低受訓 | 敲低倍數 |
|---|---:|---:|---:|---:|---:|---:|
| *Hr38* | 約 15,700 | 約 52,200 | **約 3.3** | 約 9,000 | 約 52,100 | **約 5.8** |
| *sr* | 約 17,100 | 約 29,200 | **約 1.7** | 約 10,900 | 約 26,900 | **約 2.5** |

**正文的 5.7 與 2.4，兩個都落在「敲低組」那一欄（5.8、2.5）上，而不在「對照組」那一欄（3.3、1.7）上。** 本庫無法確定原因——DESeq2 報告的 log<sub>2</sub> 倍數變化與柱高比值不必然相同，所以這**不是**一個可以直接斷定的筆誤——**但兩個基因同時、同方向地對上另一個基因型，巧合的機率很低。** 本庫因此建議：**引用「5.7 倍」「2.4 倍」時不要附上「in controls」**，並在能取得補充表 S3 之前標 `？待查`。

**第二處：*sr* 在對照組的誘導沒有達到本篇自己的門檻。** 方法節寫差異表現的判準是「FDR < 0.05 或 FDR < 0.1」，而對照組的 *sr* 是 **FDR ＝ 0.11**，兩個門檻都沒過；相反地，**敲低組的 *sr* 是 FDR ＝ 0.002，顯著**。正文卻寫 "with indistinguishable induction magnitudes in *Bap60*-KD flies"，把兩個基因型講成對等。**更根本的問題是：本篇全文沒有做過任何「基因型 × 訓練」的交互作用檢定**（已 `grep` `interaction`、`ANOVA`、`two-way`、`2-way`，全無）。**「在兩個基因型裡無法區分」這句話，在本篇是一個目視判斷，不是一個檢定結果。** 比較兩個分開做的檢定（一個顯著、一個不顯著）並不能支持「兩者相同」，這一點對本篇的核心否定結論（「Bap60 不是 IEG 誘導所必需的」）特別要緊。

**要公平地說：這個否定結論仍有三項支持。**（a）*Hr38* 在兩個基因型都是 FDR < 0.0001，單看 *Hr38* 結論成立；（b）兩個基因型的受訓絕對值幾乎相同（*Hr38* 約 52,200 vs 52,100）；（c）這個方向與哺乳類培養神經元的文獻一致（見一、概述）。**本庫質疑的不是結論的方向，是論文給它的確定性。**

作者自己也寫下一個時間上的保留：**「在我們測的這個時間點（7 小時訓練結束後 1 小時）不依賴 Bap60」**，並明說 SWI/SNF 仍可能參與**製造**這兩個基因啟動子處的開放染色質。

#### 3.6 Sr 與 Bap60 調控的 Brm 結合基因顯著重疊（圖 4a）

把 ModERN 的 Sr 與 Hr38 ChIP-seq 位點 ∩ 蕈狀體 ATAC 開放區之後，與 142 個基因取交集（圖 4a 的圓餅圖，四格相加 94 ＋ 37 ＋ 6 ＋ 5 ＝ 142 ✓）：

| 分類 | 個數 | 佔 142 的比例 |
|---|---:|---:|
| 只被 Brm 結合 | 94 | 66.2% |
| 只被 Sr 結合（＋Brm） | 37 | 26.1% |
| Hr38 與 Sr 都結合（＋Brm） | 6 | 4.2% |
| 只被 Hr38 結合（＋Brm） | 5 | 3.5% |
| **Sr 結合合計** | **43** | **30.3%（本庫相加）** |
| **Hr38 結合合計** | **11** | **7.7%（本庫相加）** |

**前四列的百分比是圖 4a 的圓餅圖上印出的（66.2／26.1／4.2／3.5），後兩列的合計是本庫相加。** Sr 的重疊顯著（*P* ＝ 6.09 × 10⁻⁷，超幾何檢定）。

> **※ 本庫推算一：Hr38 與 Sr 的差距，幾乎完全可以用兩份外部資料的深度差解釋。** 論文把 Hr38 的峰數少（523）列為警語，但沒有把它與結果並排算。**Sr／Hr38 的峰數比是 2,131／523 ＝ 4.07；而 Sr／Hr38 在 142 個基因上的結合數比是 43／11 ＝ 3.91。** 兩個比值幾乎相同。**所以圖 4a 裡「Sr 比 Hr38 重要得多」這個視覺印象，在本篇的資料裡與「Sr 的 ChIP-seq 測得比較深」是分不開的**；論文的措辭（只對 Sr 做檢定、只追 Sr 的目標）等於已經做了選擇，但沒有說明這個選擇可能是資料深度造成的。
>
> ⚠️ **本庫推算二：本頁已出現兩個 30.3%，彼此無關。** 3.4 的 142／468 ＝ 30.3%（Bap60 調控基因中被 Brm 結合的比例），本節的 43／142 ＝ 30.3%（Brm 結合的 Bap60 調控基因中被 Sr 結合的比例）。**兩者的分子分母完全不同，只是恰好相同。**

#### 3.7 *prospero*：從名單裡挑一個出來，做出與 *Bap60* 幾乎相同的表型（圖 4b–4e）

43 個被 Sr 與 Brm 同時結合的基因裡有 **7 個**編碼 DNA 結合轉錄因子，其中之一是同源框轉錄因子 **Pros**。*pros* 基因上有一個明顯的 Sr 結合位，與 Brm 佔據、蕈狀體開放染色質、H3K4me3 富集四者重疊，**位置在一個控制三個異構物（*pros-RK*、*pros-RJ*、*pros-RL*）的內部啟動子上**（圖 4b）。

**行為**（圖 4c，同一套成蟲期專一 RNAi 流程）：

| 測驗 | 基因型 | 天真 CI | 受訓 CI | 天真 vs 受訓 | MI |
|---|---|---|---|---|---|
| 短期 | 對照 | 約 0.865（N ＝ 42） | 約 0.695（N ＝ 46） | *P* < 0.0001 | 約 **19.7** |
| 短期 | *pros* 敲低 | 約 0.845（N ＝ 38） | 約 0.535（N ＝ 40） | *P* < 0.0001 | 約 **35.8** |
| 長期 | 對照 | 約 0.905（N ＝ 38） | 約 0.705（N ＝ 44） | *P* < 0.0001 | 約 **21.6** |
| 長期 | *pros* 敲低 | 約 0.78（N ＝ 45） | 約 0.76（N ＝ 47） | **n.s.** | 約 **2.6** |

> CI 與 MI 為 ※ 從圖 4c 判讀；*N* 與 *P* 為圖上印出的值。兩組 MI 的基因型間比較都是 *P* < 0.0001。

**這四列與 3.1 的四列幾乎重合**（短期 19.5／36 對 19.7／35.8；長期 21.8／−4.8 對 21.6／2.6）。**兩個不同的基因、兩套不同的對照，做出幾乎一樣的四個數字**——這是支持「兩者在同一條路上」的證據，但也正是限制第 8 條要問的：**如果這個分數對「果蠅整體求偶意願下降」很敏感，那麼任何造成同樣幅度意願下降的操作都會給出同樣的四個數字。**

**結合位。** Pros 在蕈狀體開放染色質上結合 **93／468（20%）**的 Bap60 調控基因，以及 **46／142（32%）**的 Bap60 調控且 Brm 結合基因。**論文沒有為這兩個比例做檢定。**

> **※ 本庫推算：這兩個數字並排起來就是論文想要的那個證據，而論文沒有把它算出來。** 468 個裡有 142 個被 Brm 結合、326 個沒有。Pros 結合 93 個，其中 46 個在 Brm 結合那一側 → 另外 **47 個**在非 Brm 結合那一側。於是：**Brm 結合者的 Pros 結合率 46／142 ＝ 32.4%，非 Brm 結合者只有 47／326 ＝ 14.4%，相差 2.25 倍。** 這是「Pros 與 SWI/SNF 在同一批基因上」最直接的一筆數字，論文報了兩個分數卻沒有做這個對照。**不確定範圍：本庫沒有做檢定（需要原始名單），也沒有排除「Brm 偏好結合啟動子、而 Pros 的 ChIP-seq 峰也偏好啟動子」這個共同偏差。**

**蛋白層次（圖 4e、補充圖 S3）。** 以 `MB008B` 標 MBα/β、[[e-gmr71g10-gal4]]（`R71G10-GAL4`）標 MBγ（⚠️ **這個指派在論文的方法節與結果節裡是相反的，見限制第 2 條第四項**；**2026-12-08 改採結果節版本**，原本採方法節版本——更正的依據見下），抗 Pros 染色顯示**兩型細胞的多數都有 Pros，各有一小群染得更強**。訓練**沒有**讓任一型的 Pros 蛋白顯著上升（補充圖 S3a，只在 MBγ 看到一個趨勢）；但在 `R14H06-GAL4` 標到的細胞（同時含 α/β 與 γ）裡，**對照組訓練後 Pros 蛋白顯著上升、敲低組沒有**（補充圖 S3b）——**作者自己寫明「幅度很小、顯著性是勉強的（*P* ＝ 0.034）」**，而且訓練前後的染色樣式看起來高度相似（補充圖 S3c）。作者據此認為 Bap60 是**維持**記憶形成期間的 Pros 蛋白量，而不是當一個開關。

**mRNA 層次的跨資料集驗證（補充圖 S4）。** 作者另外比對了五份 INTACT 蕈狀體 RNA-seq 資料集（三份已發表：Jones 2018、Jones 2025、Raun 2025；一份本篇新做的 BL36303 驗證集；加上主資料集）。**五份之間的建庫套組、定序機器與遺傳背景都不同**（補充圖 S4a）。結果：**61 個基因（含 *pros*）在五份裡至少三份達顯著誘導**（FDR < 0.1）。*pros* 本身在 **5 份中的 3 份**顯著；第 4 份（Raun 2025）有一個 Grubbs 檢定（α ＝ 0.01）判出的離群值，**剔除後 *pros* 的誘導才達顯著**（其餘四份無顯著離群值）；第 5 份（Jones 2025）沒有顯著誘導，但訓練後 1 小時與 7 小時都有上升趨勢。作者自己把結論寫成「**穩健但幅度低**」。

### 四、討論

**主張一：「Bap60 是長期記憶鞏固期轉錄痕跡被活化的核心角色」——這是全篇最強的結論，而它的強度來自圖 1e 而不是圖 1b。** 圖 1b 的「128 對 17」只是差異分析的門檻效應，*N* ＝ 2 時門檻兩側的差別很容易被放大；**圖 1e 不設門檻，把所有表現基因按功能分組取平均，而兩列陰性對照（all expressed、random sampling）幾乎完全平坦**。這是一個不依賴門檻的論證，本庫認為它比摘要強調的那兩個數字可靠得多。

**主張二：「Bap60 作用在 IEG 的下游或與 IEG 合作」——方向可信，但本篇沒有直接檢驗。** 本篇的證據是一個排除式的模式：IEG 還在、其他都沒了，而且 43／142 的基因上有 Sr 的結合位。**「下游」要成立，至少需要（a）Sr 的功能喪失能複製 Bap60 的轉錄表型，或（b）在 Sr 功能喪失的背景下 Bap60 不再有額外效果。本篇兩者都沒有做。** 論文自己的措辭是 "This suggests"，而且討論節進一步把它弱化成一個假說（"we hypothesize that Bap60 might help target SWI/SNF to appropriate genes"）——**但摘要的語氣比討論節強，引用時應以討論節為準。**

**主張三：「Pros 是 Bap60 調控網絡中對長期記憶重要的轉錄因子」——行為證據紮實，分子證據是相關性。** 行為那一半很乾淨（圖 4c，四格、各組 38–47 隻）。分子那一半則是三層間接：Pros 的結合位來自**胚胎或蛹的** ChIP-seq，只是與成蟲蕈狀體的開放染色質取交集；**開放是結合的必要條件，不是充分條件**（本庫在 [[s-jones-2025-memory-transcriptome-time-course]] 已對同一個作法登記過同樣的保留）。蛋白層次的誘導則是作者自陳「幅度小、勉強顯著」。**所以「Pros 在這個網絡裡」目前站在行為表型的相似性上，而不是站在 Pros 真的調控了那 46 個基因的證據上。**

**主張四（論文沒有明說，但是它最值得被引用的一點）：IEG 的誘導與它下游基因的誘導，在染色質需求上是可以分離的。** 哺乳類培養細胞的三篇文獻只能說「干擾 SWI/SNF 會改變 IEG 誘導的幅度與時序，但不會讓它消失」；**本篇在完整動物身上把這個分離做到了極端——下游幾乎全滅，IEG 卻完全不受影響。** 本庫認為這是本篇對領域最清楚的貢獻，而摘要把它寫成一句轉折（"Bap60 was not required for..."），不是一項發現。

**作者自陳的三項保留，本庫認為都成立：**（a）Brm 的佔據是在一般飼養、群居的果蠅身上量的，**分不出哪些結合位是記憶誘導的、哪些是組成性的**；（b）細胞核 RNA 無法評估敲低效率；（c）外部 ChIP-seq 來自其他組織，會漏掉蕈狀體專屬或記憶誘導專屬的結合位。

### 五、問題與限制

1. **轉錄體的生物重複是 *N* ＝ 2。** 全篇最核心的兩個數字（128 與 17）、圖 1c 的四欄、圖 1e 的整張熱圖、圖 2e 與圖 4d，全部來自每條件兩個重複的 DESeq2 分析。**驗證資料集（BL36303）有 *n* ＝ 4，但它只用來驗證 *pros* 一個基因的誘導，沒有重做 128／17 那組比較。** 圖 3a、3b 的誤差棒是由兩個重複算出的 SEM。
2. ⚠️ **短期記憶的訓練時長，方法節與圖 1a 的時程示意圖不一致。** 方法節寫 "pairing males with unreceptive, recently mated females **for 2 h**"，圖 1a 的示意圖寫 "Training **(1h)**"。※ 推論：方法節的 2 小時較可能是對的，因為同實驗室的 [[s-jones-2025-memory-transcriptome-time-course]] 短期記憶組也是 2 小時（見 [[c-courtship-conditioning]] 的用法表）——**但這只是推論，論文沒有訂正任何一邊。** 同一張示意圖還有第二處對不上：**圖上畫「羽化 → 3 d（18 °C）→ 1 d（29 °C）→ 訓練」共 4 天，而行為方法節寫單獨飼養 5 天、RNA-seq 方法節寫 18 °C 養 4 天再升溫 1 天（共 5 天）。** **第三處在圖 1 的圖說本身：圖說寫 "Knockdown of *Bap60* was limited to 1 d prior to memory **testing**"，而方法節兩處都寫升溫在「求偶長期記憶**訓練**前 1 天」（"shifted to 29 °C 1 d prior to courtship LTM training"、"One day prior to LTM training, flies were shifted to 29 °C"）。** 長期記憶的測驗在訓練後 20–24 小時，所以兩種說法差了整整一天，**而且方向相反——若依圖說，敲低要到訓練結束才開始，整個訓練期都還沒有敲低。** ※ 推論：方法節的「訓練前 1 天」較可能是對的（圖 1a 的時程圖也畫成升溫在訓練之前），圖說的 "testing" 應是筆誤；**但論文沒有訂正任何一邊，而這一處比前兩處嚴重，因為它決定了擾動窗與訓練窗有沒有重疊。

   **第四處，而且是會改變解讀的一處：`MB008B` 與 `R71G10-GAL4` 的分型指派在方法節與結果節裡相反。** 方法節寫 "To label MBα/β and MBγ neurons separately, we used **R71G10-Gal4** (BDSC #39604) and the **MB008B** Split-Gal4 (BDSC #68291), **respectively**"（＝ α/β 用 R71G10、γ 用 MB008B）；結果節寫 "MBαβ and MBγ nuclei were labeled by expressing UAS-Unc84::GFP with the **MB008B** Split-Gal4 and **R71G10-Gal4** drivers, **respectively**"（＝ 恰好相反）。**圖 4e 的結論是「Pros 在成蟲 MBγ 裡有表現」，而 MBγ 是由哪一條品系標的，兩節說法相反。** **（2026-12-08 更正：本頁原寫「※ 推論：方法節版本較可能是對的（[[e-mb008b]] 在庫內一律被當成 MBγ 的 split-GAL4）」——這句話的括號內容是錯的，[[e-mb008b]] 從建頁起就寫明它標 α/β，而且附了原始發表的構築式。本頁當時沒有去查那一頁就下了推論，屬 [[syn-changelog]] 的「憑記憶補充事實」一類。）**

**本頁現在改採結果節版本，依據有兩條，方向一致（※ 推論）：**

- **#68291 ＝ α/β。** [[e-mb008b]] 底下三篇（Vogt 2014＝原始發表、Ichinose 2015、Roussel 2026）一致說 MB008B 標 α/β。
- **#39604 ＝ γ。** [[s-chan-2026-biased-connectivity-categorization]]（2026-12-08 收錄）與 [[s-poppinga-2026-no-memory-through-metamorphosis]] 都說 `GMR71G10-Gal4`（#39604）標 γ KC，兩篇互不引用、用途也不同。詳見 [[e-gmr71g10-gal4]] 的問題 1。

**所以兩條品系的指派是 MB008B ＝ α/β、R71G10 ＝ γ，也就是本篇結果節寫的那一種；但論文沒有訂正任何一邊，而本庫的判定全靠其他論文的文字陳述，沒有看到本篇自己的表現圖譜。** 對本篇結論的影響很小：圖 4e 的結果是「兩型 KC 的多數細胞都有 Pros」，兩種指派下都成立；受影響的是「只在 MBγ 看到趨勢」那一句指的是哪一型。

   **另外補一條支持方法節的旁證（前兩處用得到）**：結果節寫 "we initiated knockdown **4 d after eclosion, 1 d prior to training**"，與行為方法節的「單獨飼養 5 天」一致，也與圖 1a 時程圖的 4 天不一致。
3. ⚠️ **圖 1e 的「All expressed genes」*n* ＝ 8,338，方法節寫過濾後留下 8,626 個。** 相差 288，論文沒有說明。補充表 S2（GO 分組定義）與 S3（差異表現結果）未取得，本庫無法判斷：`？待查`。
4. **「下游」這個結論沒有被直接檢驗**（見討論主張二）。
5. **全篇沒有任何敲低效率的數字。** 作者說明了技術上的原因（細胞核 RNA 測不到 RNAi 的效果），並引 Chubak 2019 與 Nixon 2019 說這兩條 RNAi 品系前人已驗證過。**但那是在別的組織或別的時程下驗證的；本篇「訓練前 24 小時」這個特定條件下剩多少 Bap60，無人知道。** 這一點與第 1 條相乘：**既不知道擾動有多強，重複又只有兩個。**
6. **Brm 的 CUT&RUN 沒有「受訓 vs 天真」的對照**（作者自陳）。**所以本篇沒有任何資料能說 SWI/SNF 的結合是被訓練改變的**——這是摘要「染色質重塑在記憶中的角色」這個框架與實際資料之間最大的落差。
7. **外部 ChIP-seq 的三層間接**（組織不對、發育期不對、開放 ≠ 結合），見討論主張三。另外 Hr38 與 Sr 的資料深度差四倍，而結論只追 Sr（見 3.6 的本庫推算一）。
8. ⚠️ **本庫稽核出來、論文沒有處理的問題：「短期記憶被增強」很可能是記憶指數本身的天花板效應，而本篇有兩組獨立的資料指向這一點。**

   MI ＝(CI<sub>天真</sub> − CI<sub>受訓</sub>)／CI<sub>天真</sub>。圖 1a 與圖 4c 的四組天真 CI 都在 0.755 到 0.93 之間，**點圖上的個別果蠅密集堆在 0.85–1.0，也就是貼著 1.0 的上限**；受訓組則散佈在 0.1 到 1.0 的整個範圍。**在這種分布下，一個讓果蠅整體求偶意願下降的操作，在天真組只能擠出很小的下降（受天花板壓縮），在受訓組卻可以掉很多——分子因此變大、分母變小，MI 兩頭都往上推。**

   本篇的兩組操作都符合這個模式：*Bap60* 敲低的天真 CI 比對照低約 0.055（短期）與約 0.145（長期），受訓 CI 低約 0.19（短期）；*pros* 敲低的天真 CI 低約 0.02（短期）、約 0.125（長期）。**而論文對天真 CI 下降的唯一處理，是用它來排除感覺與運動缺陷（"flies still courted females vigorously"）——那回答的是另一個問題。**

   **區分兩種解釋需要的對照，本篇沒有做**：（a）在同一批果蠅上測一個與求偶無關的動機讀數；（b）把天真 CI 當共變數做分析；（c）用一個已知不影響記憶、但同樣壓低求偶的操作當陽性對照。**本庫因此建議：引用本篇時把「STM was significantly enhanced」改寫成「短期記憶指數顯著上升」，不要寫成「短期記憶被增強」。** 這個模式在庫內已經出現至少四次（Jones 2025 的放線菌酮組與 *Hr38* 敲低組、本篇的兩組），已登記為 [[syn-contradictions]] 空缺 3.60。
9. ⚠️ **正文引用的兩個倍數與圖上的對照組柱高對不上**（見 3.5 第一處）。**這是本頁判讀出來的，不是論文承認的**，本庫標 `？待查` 等補充表 S3。
10. **補充資料本庫全部未取得**（補充圖 S1–S4、補充表 S1–S7）。受影響的七項：(a) 補充圖 S1 的四張火山圖或 MA 圖，所以本頁無法檢查 128／17／202／971 這四個數字的分布；(b) 補充表 S1 的完整基因型清單；(c) 補充表 S2 的 GO 分組定義，所以 8,338 vs 8,626 無法查；(d) 補充表 S3 的差異表現結果，所以 3.5 的倍數問題無法查；(e) 補充表 S5 的 Brm 結合基因名單，所以 3.4 的富集推算只能停在方向性論證；(f) 補充圖 S2a／S2b 的 43 個與 93 個基因的范氏圖；(g) 補充圖 S3 的 Pros 蛋白量化與 S4 的五資料集比對，兩者的數值都只能照正文轉述。**2026-12-04 曾嘗試自 PMC 與 Europe PMC 下載該 zip，兩邊都被自動下載防護擋下。**
11. **本篇與前作不是互相獨立的證實。** 同一實驗室、同一套求偶制約協定、同一條驅動品系、同一套 INTACT 流程、部分重疊的作者。**所以「*Hr38* 與 *sr* 是記憶 IEG」這件事在庫內仍然只有一個實驗室的證據**，本篇也不構成對它的獨立驗證。

### 六、未來

**論文自陳的方向。** 作者把下一步放在兩件事上：（a）釐清 Bap60 本身在轉錄可塑期間是怎麼被調控的——他們引培養神經元的三篇說 SWI/SNF 的組裝與磷酸化狀態會隨神經活動改變，推測果蠅可能也是如此；（b）檢驗 Pros、Sr 與 Brm 在那批共同目標基因上的結合，是不是真的造成局部染色質結構或 SWI/SNF 定位的改變——作者明說 "more studies would be needed"。他們也提出一個具體的分子假說：**Bap60 可能是透過與 Sr 或 Pros 這類轉錄因子的交互作用，把 SWI/SNF 導向正確的基因，而不是廣泛地維持染色質狀態**；依據是 SMARCD 家族帶有一個新近指認的 SWIFT 結構域（Jain et al. 2026），那是轉錄因子結合的樞紐，而帶錯義突變或缺失結構域的 SMARCD 蛋白仍能併進複合體、卻失去專一的交互作用。

**本庫關注的後續。** 本篇留下三個開口，庫內各有一篇可以接手：

- **開口一：這條轉錄痕跡的時間曲線在染色質層次完全空白。** 本篇只有訓練後 1 小時一個時間點，而 [[s-jones-2025-memory-transcriptome-time-course]] 已經做過八個時間點的轉錄體。**兩篇合起來正好缺中間那一層：染色質的可及性在那八個時間點怎麼變。** 前作已經做過蕈狀體 ATAC-seq，但**只做天真果蠅**（該頁已註明），所以這個開口到現在仍然是全空的。
- **開口二：Pros 在成蟲 MBγ 的角色。** 本篇自己指出一個落差：**求偶記憶主要依賴 MBγ，而 Pros 的已知功能都在 MBα/β**（Croset 2018 與前作的單細胞資料都顯示 *pros* 在 MBαβ 的表現顯著高於 MBγ）。本篇的 `R14H06-GAL4` 同時涵蓋兩型，所以沒有把它們分開。**庫內有現成的工具可以做這件事**：[[e-mb008b]]（MBγ）與 [[e-c739-gal4]]、[[e-vt49246-gal4]]（MBαβ）都在庫內有頁面。
- **開口三：天花板效應的對照實驗。** 見限制第 8 條與空缺 3.60。**這是一個只差一個實驗的空缺**，而且它影響的不只本篇——[[c-courtship-conditioning]] 的三篇來源全部用同一個指標。

**尚未被回答的。**（1）SWI/SNF 的結合有沒有被訓練改變？本篇的設計無法回答（限制第 6 條），而這正是「染色質重塑參與記憶」這個命題的核心。（2）那 326 個「需要 Bap60 但沒有 Brm 結合」的基因由什麼機制管？本篇完全沒有討論——**而它們佔 468 個的七成。**（3）*Bap60* 敲低讓天真狀態下的基線表現也下降（圖 1c），**那是記憶之外的另一個表型，本篇沒有追**：它可能正是天真 CI 下降的分子原因，若是如此，限制第 8 條的疑慮會更強。

---

## 圖

> **四張主圖全部收錄**（本篇主圖恰為四張，沒有圖 5）。**本篇為 CC BY-NC-ND，授權禁止改作，所以每張圖一律整張原樣重製**：不裁分格、不改色、不加標註；要講某一格就在文字裡指名（例如「圖 3b」）。原圖說照抄自 PDF。補充圖 S1–S4 本庫未取得，內容只能依正文轉述，相應處已標 `？待查`。
>
> **行為圖的共同讀法（圖 1a 圖說定義，圖 4c 沿用）**：上半是點圖，一點一隻果蠅，N ＝ 天真、T ＝ 受訓，橫線為平均、誤差棒為 SEM，各欄下方的數字是隻數；上方的 *P* 值是**同一基因型內**天真 vs 受訓的雙尾 Mann–Whitney 檢定。下半是記憶指數 MI 的長條圖，**沒有誤差棒**，因為 MI 是用整組平均 CI 算出的單一數字（見 [[c-courtship-conditioning]]）；它上方的 *P* 值是**兩個基因型之間** MI 的 10,000 次拔靴隨機化檢定。

### 圖 1：成蟲蕈狀體敲低 *Bap60* 讓長期記憶歸零，訓練誘導的轉錄也一併消失

![Figure 1：Bap60 敲低的行為表型與訓練誘導轉錄的消失](../../assets/jones2026-fig1.jpg)

<small>圖片出處：Jones SG, Raun N, Blackwood C, et al. *GENETICS* 234(2):iyag207 (2026)，Figure 1。© 2026 The Author(s)，**CC BY-NC-ND 授權（禁止改作，本頁整張原樣重製）**；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13643799/)。</small>

> **原圖說（Fig. 1）：** Bap60 is required in the adult *Drosophila* mushroom body for LTM and for the LTM associated gene activation. **a, top)** Schematic of approach for achieving adult-specific knockdown in the MB of Bap60 (Bap60-KD: UAS-Unc84::GFP/Gal80ts; R14H06-Gal4/{UAS-Bap60-RNAi}attP2). Adult-specific RNAi knockdown was facilitated by using temperature-sensitive GAL80ts, which prevents Gal4-mediated transcription at 18 °C but becomes inactivated at 29 °C. Knockdown of Bap60 was limited to 1 d prior to memory testing. Bap60-KD and genetic control flies (Control: UAS-Unc84::GFP/Gal80ts; R14H06-Gal4/{UAS-mCherry-RNAi}attP2) also had expression of Unc84::GFP to enable purification of MB nuclei. **a, middle)** Dot plot showing courtship indices (CIs) for naive (N) and trained (T) flies of Bap60-KD (blue), and its genetic control (gray), for short-term (STM, left) and long-term memory (LTM, right) assays. Statistical significance between naive and trained flies was determined using a 2-tailed Mann–Whitney test. Mean is displayed with error bars indicating +/− SEM. Number of flies tested for each condition is shown under corresponding dot plot. **a, lower)** Bar graph showing corresponding memory index (MI) derived from the CIs (see Materials and methods). Statistical significance between MIs was determined using a randomization test with 10,000 bootstrap replicates. **b)** Schematic diagram illustrating DE analyses used to define Bap60-regulated genes in the MB in naïve and trained flies. Bap60-regulated genes include those induced by training in controls but not in Bap60-KD (N = 120), and those with significantly higher expression in controls compared to Bap60-KD after training (N = 387). The Venn diagram shows the overlap between these 2 groups, resulting in a total of 468 Bap60-regulated genes. **c)** Dot plot of z-score normalized expression values for Bap60-regulated genes. Genes are plotted for 4 different conditions: control or Bap60-KD, trained and naive. Significant differences between conditions were determined using a 2-tailed pairwise t-test with Benjamini–Hochberg FDR-corrected P-values indicated. **d)** Bar graph of top 10 significant terms identified by gene ontology (GO) slim molecular function (MF) analysis for Bap60-regulated genes. Significant GO terms (FDR < 0.05) were identified by contrasting Bap60-regulated genes to a background of all *Drosophila* genes. Enrichment (blue) and −Log10 P-values (yellow) are displayed. **e)** Heatmap of average z-score normalized expression for groups of genes belonging to several GO categories, including learning or memory, behavior, axon, synaptic, signal, calcium, and stimulus, are shown, all expressed genes, as well as for a random set of expressed genes representing approximately 5% of coding genes in *Drosophila*.

**圖說中譯：** Bap60 是成蟲果蠅蕈狀體的長期記憶與長期記憶相關基因活化所必需的。**(a 上)** 在蕈狀體達成 Bap60 成蟲期專一敲低的作法示意（Bap60-KD 基因型如原文）。成蟲期專一 RNAi 敲低以溫度敏感的 GAL80<sup>ts</sup> 達成，它在 18 °C 阻止 Gal4 介導的轉錄，在 29 °C 失效。Bap60 的敲低限制在記憶測驗前 1 天。Bap60-KD 與遺傳對照果蠅（對照基因型如原文）也表現 Unc84::GFP，以利純化蕈狀體細胞核。**(a 中)** 點圖顯示 Bap60-KD（藍）與其遺傳對照（灰）在短期（STM，左）與長期記憶（LTM，右）測驗中，天真（N）與受訓（T）果蠅的求偶指數（CI）。天真與受訓之間的顯著性以雙尾 Mann–Whitney 檢定判定。顯示平均值，誤差棒為 ± SEM。各條件的受測果蠅隻數標在對應點圖下方。**(a 下)** 長條圖顯示由 CI 導出的對應記憶指數（MI）。MI 之間的顯著性以 10,000 次拔靴重抽的隨機化檢定判定。**(b)** 示意圖說明用來定義蕈狀體中 Bap60 調控基因的差異表現分析（天真與受訓果蠅）。Bap60 調控基因包含「在對照中被訓練誘導但在 Bap60-KD 中沒有」者（N ＝ 120），以及「受訓後對照顯著高於 Bap60-KD」者（N ＝ 387）。范氏圖顯示這兩群的重疊，合計 468 個 Bap60 調控基因。**(c)** Bap60 調控基因的 z 分數正規化表現值點圖，分四個條件：對照或 Bap60-KD、受訓與天真。條件之間的顯著差異以雙尾成對 t 檢定判定，標出 Benjamini–Hochberg FDR 校正後的 P 值。**(d)** 長條圖顯示 Bap60 調控基因的 GO-slim 分子功能分析前十個顯著項。顯著 GO 項（FDR < 0.05）以 Bap60 調控基因對全部果蠅基因的背景比對而得。顯示富集倍數（藍）與 −Log10 P 值（黃）。**(e)** 熱圖顯示屬於數個 GO 類別（學習或記憶、行為、軸突、突觸、訊號、鈣、刺激）的基因群的平均 z 分數正規化表現，另顯示全部表現基因，以及一組隨機取樣的表現基因（約佔果蠅編碼基因的 5%）。

**解讀：** **這張圖真正該看的是 e 格，而摘要與正文的重量都放在 b 格。** b 格的「128 對 17」是一個門檻兩側的計數，而本篇每條件只有兩個生物重複——**在 *N* ＝ 2 的情況下，一個基因是落在 FDR 0.04 還是 0.06 很大程度上是雜訊決定的**，所以「對照 128、敲低 17」這組對比本身帶著相當大的不確定性。**e 格完全不設門檻**：它把所有表現基因按 GO 關鍵字分組取平均 z 分數，而**兩列陰性對照（all expressed genes、random sampling）的「對照受訓 − 對照天真」只有 0.027 與 −0.002，learning or memory 那一列卻是 0.688**。一個不依賴門檻、而且自帶兩列陰性對照的論證，比兩個計數可靠得多。

**b 格的四個數字可以逐一驗算，而且驗算會帶出一個論文沒給的數。** 圖上標：對照天真→受訓 ↑128、敲低天真→受訓 ↑17、天真的基因型差 129 個下降、受訓的基因型差 387 個下降。正文另寫 17 個裡有 8 個與對照重疊。**於是 (a) 群 ＝ 128 − 8 ＝ 120，與范氏圖的「120 genes in controls」一致；而 120 ＋ 387 − 468 ＝ 39，就是兩群的重疊數——論文只寫「顯著重疊」，沒有給 39，也沒有給檢定值。** ⚠️ 要小心同一段裡的另一個 39：d 格的 "transcription regulator activity" 對應 39 個基因。**兩個 39 完全無關。**

**c 格有一個比「訓練誘導消失」更值得注意的結果，而正文只用半句話帶過。** 四欄裡最左邊兩欄是對照的天真與受訓，右邊兩欄是敲低的天真與受訓。**敲低組的「天真」那一欄已經顯著低於對照組的「天真」**（圖上該對比有 `****`）。也就是說，*Bap60* 不只負責讓訓練誘導發生，**它在完全沒有訓練的狀態下就在維持這 468 個基因的基礎表現量**。正文的說法是 "with average baseline expression also being significantly lower"，之後整篇不再提。**圖上一共四條 `****`，而第四條同樣值得記：敲低組的「受訓」顯著低於敲低組的「天真」**（※ 從圖判讀的平均線：對照天真 0.00、對照受訓 ＋1.00、敲低天真 約 −0.35、敲低受訓 約 −0.62）。**也就是說在敲低的腦裡，訓練不只是「沒有誘導」這 468 個基因，而是讓它們顯著下降。****這一點與限制第 8 條直接相關**：若敲低果蠅的蕈狀體在訓練前就已經處在一個不同的轉錄狀態，那麼牠的天真求偶行為下降（a 格）就不是一個可以忽略的旁枝。

**d 格的視覺陷阱有兩層。** 第一層是**兩套刻度**：藍條讀上方的 0–10（富集倍數），黃條讀下方的 0–3 多（−Log<sub>10</sub> *P*），兩條長度不可互比。第二層是**排序**：十項是依 *P* 值排的，不是依富集倍數排的，而兩種排序差很多——排第一的 "binding" 富集約 1.5 倍（※ 從圖判讀，全圖最低），排第六的 "voltage-gated potassium channel activity" 富集約 9.3 倍（全圖最高）。**更重要的是黃條幾乎一樣長**：十項的 −Log<sub>10</sub> *P* 全落在 3.40 到 3.70 之間（*P* 約 2.0 × 10⁻⁴ 到 4.0 × 10⁻⁴；※ 本頁以軸標籤定標後逐根量測），**最強與最弱之間連兩倍都不到**。所以「Top 10」這個排序幾乎不帶資訊，而正文從中挑出來討論的 "transcription regulator activity"（排第二、富集約 2.2 倍）是依 *P* 值被挑中的，不是因為它最富集。

**e 格的 *n* 欄有一個對不上的數。** "All expressed genes" 寫 *n* ＝ 8,338，而方法節寫過濾後留下 **8,626** 個穩定表現基因。⚠️ 相差 288，論文未說明；補充表 S2 與 S3 未取得，本庫標 `？待查`。另外 "Random sampling" 的 *n* ＝ 661，圖說說它代表「約果蠅編碼基因的 5%」——661 ÷ 0.05 ＝ 13,220，**所以這個 5% 的分母是全部編碼基因，不是本篇的表現基因**（661 只佔 8,338 個表現基因的 7.9%）。兩個分母差近四成，引用時要寫清楚是哪一個。**本庫沒有登記過果蠅的編碼基因總數，所以不在這裡與外部數字比對**：`？待查`。

**最後一條是本篇的誤差棒該怎麼讀。** a 格中段的誤差棒是行為資料的 SEM（每組 41–61 隻），可以照一般方式讀；**但 a 格下段的 MI 長條沒有誤差棒，那不是漏畫**，MI 本來就沒有個體層次的離散度。**兩種圖在同一格上下相疊，很容易被讀成同一種資料。**

### 圖 2：Brm 在蕈狀體的落腳點，以及它與 Bap60 調控基因的交集

![Figure 2：Brm CUT&RUN 的結合區分布與 142 個共同目標](../../assets/jones2026-fig2.jpg)

<small>圖片出處：Jones SG, Raun N, Blackwood C, et al. *GENETICS* 234(2):iyag207 (2026)，Figure 2。© 2026 The Author(s)，**CC BY-NC-ND 授權（禁止改作，本頁整張原樣重製）**；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13643799/)。</small>

> **原圖說（Fig. 2）：** Identification of Bap60-regulated Brm-bound genes. **a)** Confocal microscopy confirming nuclear localization of tagged Brm (Genotype: UAS-Unc84::GFP/Brm-2×TY1-SGFP-V5-preTEV-BLRP-3×FLAG; R14H06-Gal4/+), with antibodies against the GFP tag. Antibodies against Dac were used to label MB nuclei, and DAPI staining was used to visualize all nuclei. **b)** Heatmap of CUT&RUN signal for Brm-bound regions (n = 6,504), showing concordance with H3K4me3-marked promoters and sparse IgG signal. **c)** Distribution of Brm-bound regions relative to TSS: promoter (≤3 kb) vs distal regulatory element (>3 kb). **d)** Venn diagram displaying the overlap of Brm-bound genes with Bap60-regulated genes, revealing 142 shared targets (30.3%). **e)** Heatmap displaying z-score-normalized expression of Brm-bound Bap60-regulated genes (n = 142).

**圖說中譯：** 指認受 Bap60 調控且被 Brm 結合的基因。**(a)** 共軛焦顯微鏡確認帶標籤 Brm 的核內定位（基因型如原文），以抗 GFP 標籤抗體偵測。抗 Dac 抗體用來標記蕈狀體細胞核，DAPI 染色用來顯示全部細胞核。**(b)** Brm 結合區（n ＝ 6,504）的 CUT&RUN 訊號熱圖，顯示與 H3K4me3 標記的啟動子一致，以及稀疏的 IgG 訊號。**(c)** Brm 結合區相對於轉錄起始位點的分布：啟動子（≤ 3 kb）與遠端調控元件（> 3 kb）。**(d)** 范氏圖顯示 Brm 結合基因與 Bap60 調控基因的重疊，得到 142 個共同目標（30.3%）。**(e)** 熱圖顯示被 Brm 結合的 Bap60 調控基因（n ＝ 142）的 z 分數正規化表現。

**解讀：** **這張圖最該被追問的是 d 格，而圖的畫法讓人不會去追問。** BioVenn 畫的是**面積正比**的范氏圖，於是 4,388 個基因的圓圈巨大、468 個的圓圈很小，142 個重疊看起來像一個小月牙——視覺上給人「兩群幾乎不相干」的印象。但真正的問題相反：**142／468 ＝ 30.3% 這個比例，到底高不高？**

**本庫以論文自己的數字做一個方向性的估算（※ 推論）。** 差異分析的基因宇宙是方法節寫的 8,626 個穩定表現基因。若那 4,388 個 Brm 結合基因大多落在這 8,626 個之內（b 格與 c 格正好支持這一點——三分之二的結合區在啟動子，而且與活躍啟動子標記 H3K4me3 共定位），**隨機期望的重疊比例就是 4,388／8,626 ＝ 50.9%，比觀察到的 30.3% 高**。要讓 30.3% 變成富集，得有超過四成的 Brm 結合基因在蕈狀體裡不表現。**不確定範圍：4,388 是對全基因體註釋的，本庫不知道其中有幾個在 8,626 之內（補充表 S5 未取得），所以這是方向性論證，不是算出來的 *P* 值。** 但有一件事是確定的：**論文為 Sr 的重疊做了超幾何檢定（圖 4a，*P* ＝ 6.09 × 10⁻⁷），卻沒有為這一個重疊做任何檢定**（已 `grep` 全文的 `hypergeometric`、`Fisher`、`P =`）。**同一篇裡兩個同型的重疊，一個檢定了、一個沒有。**

**b 格的四張熱圖，第三張的強度與圖說的形容詞落差最大。** 圖說寫 "showing concordance with H3K4me3-marked promoters"，而 H3K4me3 那一張的訊號明顯比上面兩張 Brm 的稀疏得多。正文給了絕對數：6,504 個 Brm 結合區裡有 3,075 個同時有 H3K4me3 富集。**本庫換算：47.3%，不到一半。** 這不代表作者寫錯——H3K4me3 自己只叫出 10,340 個峰，偵測不完全會壓低重疊率——**但 "strong concordance" 背後的數字是 47%，引用時應該一起寫出來。**

**c 格的圓餅圖要與 b 格一起讀才不會誤解。** 67.6% 的 Brm 結合區在轉錄起始位點 3 kb 以內，**剩下的 32.4% 在 3 kb 之外**。論文把前者當成「SWI/SNF 佔據活躍啟動子」的證據，**但三分之一的落腳點在啟動子之外，而本篇對它們一字未提**——那些可能是增強子，也可能是雜訊，本篇沒有任何資料可以分辨。

**e 格的兩欄熱圖是本篇最乾淨的一格，但它不是獨立證據。** 142 個基因在對照受訓那一欄整片紅、在敲低兩欄整片藍，看起來非常有說服力；**然而這 142 個基因正是「在敲低組沒有被誘導」這個條件篩出來的**（它們是 468 個的子集）。**所以 e 格展示的是篩選條件本身，不是一個新的發現。** 它的真正用途是讓讀者看出這批基因的誘導有多整齊，而不是確認 Bap60 的必要性。

**a 格有一個論文寫了、但容易被略過的細節。** 正文寫帶標籤的 Brm 在蕈狀體「**以及所有觀察到的腦細胞核**」都有核內定位。**換句話說，Brm 不是蕈狀體專一的；本篇的蕈狀體專一性來自 INTACT 的細胞核純化，不來自 Brm 本身。**

### 圖 3：*Hr38* 與 *sr* 的啟動子坐著 Brm，但它們的誘導不需要 Bap60

![Figure 3：記憶即時早期基因 Hr38 與 sr 的轉錄量與 Brm 佔據](../../assets/jones2026-fig3.jpg)

<small>圖片出處：Jones SG, Raun N, Blackwood C, et al. *GENETICS* 234(2):iyag207 (2026)，Figure 3。© 2026 The Author(s)，**CC BY-NC-ND 授權（禁止改作，本頁整張原樣重製）**；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13643799/)。</small>

> **原圖說（Fig. 3）：** Memory IEGs *Hr38* and *sr* are bound by Brm but do not require Bap60 for transcription. **a and b)** Bar graphs of normalized transcript levels of courtship memory IEGs (a) *Hr38* and (b) *sr* for Bap60-KD (UAS-Unc84::GFP/Gal80ts; R14H06-Gal4/{UAS-Bap60-RNAi}attP2) and genetic background Controls (UAS-Unc84::GFP/Gal80ts; R14H06-Gal4/{UAS-mCherry-RNAi}attP2) after LTM training compared to naive flies. Error bars display standard error of the mean. FDR values, derived from DESeq2 (Wald's test), are shown between trained and naive conditions. **c and d)** Genome browser tracks showing transcriptional start sites (TSS) of (c) *Hr38* and (d) *sr*. Tracks display Brm CUT&RUN signal (Brm-GFP, Brm-TY), H3K4me3 CUT&RUN signal, and MB-accessible chromatin (INTACT ATAC-seq). CUT&RUN signals for Brm and H3K4me3 were adjusted by IgG subtraction. Gray boxes indicate regions of Brm binding, H3K4me3 signal, and MB-accessible chromatin.

**圖說中譯：** 記憶即時早期基因 *Hr38* 與 *sr* 被 Brm 結合，但它們的轉錄不需要 Bap60。**(a 與 b)** 長條圖顯示求偶記憶即時早期基因 (a) *Hr38* 與 (b) *sr* 在 Bap60-KD 與遺傳背景對照（基因型如原文）中，長期記憶訓練後相對於天真果蠅的正規化轉錄本量。誤差棒為平均值的標準誤。圖上標出的 FDR 值取自 DESeq2（Wald 檢定），比較的是受訓與天真兩個條件。**(c 與 d)** 基因體瀏覽器軌跡，顯示 (c) *Hr38* 與 (d) *sr* 的轉錄起始位點（TSS）。軌跡包含 Brm CUT&RUN 訊號（Brm-GFP、Brm-TY）、H3K4me3 CUT&RUN 訊號，以及蕈狀體可及染色質（INTACT ATAC-seq）。Brm 與 H3K4me3 的 CUT&RUN 訊號已扣除 IgG。灰框標示 Brm 結合、H3K4me3 訊號與蕈狀體可及染色質的區域。

**解讀：** **這張圖是全篇最重要的一張，因為摘要的轉折句建立在它上面；而它有兩處與正文對不上。**

**第一處：正文寫「in controls」的那兩個倍數，對上的是圖上的敲低組。** 正文逐字："*Hr38* transcript levels increased ∼5.7-fold and *sr* ∼2.4-fold after training in controls, with indistinguishable induction magnitudes in Bap60-KD flies"。本頁以 300 dpi 重繪該頁，量柱頂到零線的像素高度再換算（※ 從圖判讀，誤差約 ±5%）：

| 基因 | 對照天真 | 對照受訓 | **對照倍數** | 敲低天真 | 敲低受訓 | **敲低倍數** |
|---|---:|---:|---:|---:|---:|---:|
| *Hr38* | 約 15,700 | 約 52,200 | **約 3.3** | 約 9,000 | 約 52,100 | **約 5.8** |
| *sr* | 約 17,100 | 約 29,200 | **約 1.7** | 約 10,900 | 約 26,900 | **約 2.5** |

**5.7 對上 5.8、2.4 對上 2.5，兩個基因同時落在敲低那一欄上。** 本庫不能直接斷定這是筆誤——DESeq2 的 log<sub>2</sub> 倍數變化與柱高比值不必然相同——**但兩個基因同向、同時對上另一個基因型，用巧合解釋相當勉強。** `？待查`（需要補充表 S3）。**引用時的建議：不要照抄「對照組 5.7 倍」，改寫成「本篇報告的誘導倍數為 5.7（*Hr38*）與 2.4（*sr*），而圖 3 上對照組的柱高比約為 3.3 與 1.7」。**

**第二處：*sr* 在對照組的 FDR ＝ 0.11，沒有過本篇自己的門檻。** 方法節寫判準是「FDR < 0.05 或 FDR < 0.1」，0.11 兩個都沒過；而**敲低組的 *sr* 是 FDR ＝ 0.002，顯著**。所以就 *sr* 而言，本篇資料裡達到顯著誘導的是**敲低組**，不是對照組。正文卻寫 "indistinguishable induction magnitudes"，把兩個基因型講成對等。

**這兩處合起來指向同一個方法上的空缺：本篇沒有做過任何「基因型 × 訓練」的交互作用檢定。** 已 `grep` 全文的 `interaction`、`ANOVA`、`two-way`、`2-way`，一次都沒有。**把兩個分開做的檢定（一個顯著、一個不顯著，或兩個都顯著）並排，不能支持「兩者相同」這個結論**——而「相同」正是本篇轉折句的全部內容。

**要公平地說，這個否定結論並沒有垮。** *Hr38* 在兩個基因型都是 FDR < 0.0001，單看 *Hr38* 結論成立；兩個基因型的受訓絕對值也幾乎相同（約 52,200 對 52,100）。**本庫質疑的是論文給這個結論的確定性，不是它的方向。**

**c 與 d 兩格有一個引用上的小錯，以及一個圖說沒交代的安排。** 正文寫 "CUT&RUN mapping revealed that Brm binds to the promoters of *Hr38* and *sr* ... (Fig. 3c)"——**兩個基因都引 3c，而 *sr* 在 3d。** 另外 **d 格其實是兩個並排的瀏覽器視窗**（左邊對應 *sr-RA*／*sr-RD*，右邊對應 *sr-RB*／*sr-RC*／*sr-RE*），**圖說只寫「(d) *sr*」，沒有說明為什麼有兩個視窗**；讀者要自己從圖上的異構物標籤看出 *sr* 有兩個啟動子。

**最後是這兩格能支持什麼、不能支持什麼。** 它們顯示 Brm 在兩個基因的啟動子上有訊號，而且該處染色質是開放的。**但 Brm 的 CUT&RUN 只做了一般飼養的果蠅，沒有受訓與天真的對照**（限制第 6 條），**所以這兩格不能說明訓練有沒有改變 Brm 在這兩個啟動子上的佔據**。作者的措辭很小心——"while SWI/SNF might be involved in creating accessible chromatin at *Hr38* or *sr*, their induction at the time point that we tested ... is not dependent on Bap60"——**兩個保留（might、at the time point that we tested）都在原文裡，引用時不要掉。**

### 圖 4：*prospero* 是被 Sr 與 Brm 共同標記的候選目標，敲低它複製了 *Bap60* 的表型

![Figure 4：Hr38/Sr 結合比例、pros 基因座、Pros 敲低的行為與 Pros 蛋白分布](../../assets/jones2026-fig4.jpg)

<small>圖片出處：Jones SG, Raun N, Blackwood C, et al. *GENETICS* 234(2):iyag207 (2026)，Figure 4。© 2026 The Author(s)，**CC BY-NC-ND 授權（禁止改作，本頁整張原樣重製）**；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13643799/)。</small>

> **原圖說（Fig. 4）：** *Prospero* is a candidate SWI/SNF target required for courtship LTM. **a)** Pie chart displaying the percentage of Brm-bound Bap60-regulated genes that are bound by Hr38 and/or Sr. **b)** Genome browser tracks centered on an internal transcriptional start site for *prospero*. Tracks display Brm CUT&RUN signal (Brm-GFP, Brm-TY1), H3K4me3 CUT&RUN signal, MB-accessible chromatin (INTACT ATAC-seq), and Sr Chip-seq signal (whole embryo, MODERN; Kudron et al. 2018). CUT&RUN signals for Brm and H3K4me3 were adjusted by subtracting IgG. The gray square indicates a region of Brm-binding, H3K4me3 enrichment, MB-accessible chromatin and Sr-binding. **c)** Dot plot showing courtship indices (CIs) for naive (N) and trained (T) flies with adult specific Prospero RNAi knockdown in the MB (blue, Pros-KD: Gal80ts/{UAS-pros-RNAi}attP40; R14H06-Gal4/+), and its control (gray, Control, Gal80ts/attP40; R14H06-Gal4/+), for short-term (STM, left) and long-term memory (LTM, right) assays. Statistical significance between naive and trained flies was determined using a 2-tailed Mann–Whitney test. Mean is displayed with error bars indicating +/− SEM. Number of flies tested for each condition is shown under corresponding dot plot. Bar graph showing memory index (MI) derived from corresponding CI above (see Materials and methods). Statistical significance between MIs was determined using a randomization test with 10,000 bootstrap replicates. **d)** Heatmap displaying z-score normalized expression of Pros-bound Brm-bound Bap60-regulated genes (n = 46) in Control and Bap60-KD MBs of naïve and trained male flies. **e)** Representative confocal z-stack projections of brain regions showing MB-α/β (left) and MB-γ (right) nuclei labeled with UNC84::GFP (green). Pros expression (anti-Pros, magenta) is shown for the corresponding regions, with white outlines indicating the boundaries of α/β and γ nuclei. Merged channels highlight Pros expression within these nuclei. Scale bars indicate 50 µm.

**圖說中譯：** *Prospero* 是求偶長期記憶所需的候選 SWI/SNF 目標。**(a)** 圓餅圖顯示被 Brm 結合的 Bap60 調控基因中，被 Hr38 與／或 Sr 結合者的百分比。**(b)** 以 *prospero* 一個內部轉錄起始位點為中心的基因體瀏覽器軌跡。軌跡包含 Brm CUT&RUN 訊號（Brm-GFP、Brm-TY1）、H3K4me3 CUT&RUN 訊號、蕈狀體可及染色質（INTACT ATAC-seq），以及 Sr ChIP-seq 訊號（全胚胎，MODERN；Kudron et al. 2018）。Brm 與 H3K4me3 的 CUT&RUN 訊號已扣除 IgG。灰框標示同時有 Brm 結合、H3K4me3 富集、蕈狀體可及染色質與 Sr 結合的區域。**(c)** 點圖顯示在蕈狀體做成蟲期專一 Prospero RNAi 敲低的果蠅（藍，Pros-KD，基因型如原文）與其對照（灰，基因型如原文）在短期（左）與長期記憶（右）測驗中，天真（N）與受訓（T）的求偶指數（CI）。天真與受訓之間的顯著性以雙尾 Mann–Whitney 檢定判定。顯示平均值，誤差棒為 ± SEM。各條件的受測隻數標在對應點圖下方。長條圖顯示由上方對應 CI 導出的記憶指數（MI）。MI 之間的顯著性以 10,000 次拔靴重抽的隨機化檢定判定。**(d)** 熱圖顯示被 Pros 結合、被 Brm 結合的 Bap60 調控基因（n ＝ 46）在對照與 Bap60-KD 蕈狀體中，天真與受訓公蠅的 z 分數正規化表現。**(e)** 代表性共軛焦 z 堆疊投影，顯示以 UNC84::GFP（綠）標記的蕈狀體 α/β（左）與 γ（右）細胞核區域。對應區域的 Pros 表現（抗 Pros，洋紅）亦顯示，白色輪廓標出 α/β 與 γ 細胞核的邊界。合併通道凸顯這些細胞核內的 Pros 表現。比例尺為 50 µm。

**解讀：** **a 格的四個數字可以驗算（94 ＋ 37 ＋ 6 ＋ 5 ＝ 142 ✓），而它們真正說的事情與圖面給人的印象不同。** 圖面給人的印象是「Sr 重要、Hr38 不重要」：Sr 結合 43 個（30.3%），Hr38 只結合 11 個（7.7%）。**但本庫把它與方法節的峰數並排之後，這個差距幾乎可以完全用資料深度解釋：Sr 的 ChIP-seq ∩ 蕈狀體 ATAC 有 2,131 個峰，Hr38 只有 523 個，比值 4.07；而兩者在 142 個基因上的結合數比是 43／11 ＝ 3.91。** 兩個比值幾乎相同。論文把 Hr38 峰數少列為警語（"Particularly for Hr38 we observed a low number of peaks"），**但沒有把警語與結果並排算一次**——而算完之後，「只追 Sr」這個選擇就不再只是生物學的判斷。

⚠️ **另外提醒：本頁到此已經出現兩個 30.3%，彼此無關。** 圖 2d 的 142／468 ＝ 30.3%（Bap60 調控基因裡被 Brm 結合的比例），a 格的 43／142 ＝ 30.3%（被 Brm 結合的 Bap60 調控基因裡被 Sr 結合的比例）。**分子分母完全不同，只是恰好相同。**

**c 格是全篇最乾淨的一格，而它的四個數字與圖 1a 幾乎重合。** 短期 19.7／35.8（圖 1a 是 19.5／36）、長期 21.6／2.6（圖 1a 是 21.8／−4.8）。**兩個不同的基因、兩套不同的對照（這裡的對照是 `Gal80ts/attP40; R14H06-Gal4/+`，圖 1a 是 `UAS-mCherryRNAi`），做出幾乎一樣的四個數字。** 這是支持「兩者在同一條路上」的證據——**但同時也是限制第 8 條的核心憂慮**：如果這個指標對「果蠅整體求偶意願下降」很敏感，那麼任何造成相近幅度意願下降的操作，都會給出相近的四個數字。**要分辨這兩種解讀，需要一個「壓低求偶但不影響記憶」的陽性對照，本篇沒有。**

⚠️ **c 格的圖說與圖面在顏色上對不上：圖說寫 Pros-KD 是 "blue"，圖上畫的是橘色。** ※ 推論：這句話是從圖 1a 的圖說（Bap60-KD 確實是藍色）沿用過來、沒有改。這不影響結論，但它說明圖 4 的圖說至少有一句沒有重新校對。

**d 格與圖 2e 犯同一個問題，而且更明顯。** d 格展示 46 個「被 Pros 結合、被 Brm 結合、受 Bap60 調控」的基因在四個條件下的表現。**但這 46 個基因是 142 個的子集，而 142 個又是 468 個的子集——「在敲低組沒有被誘導」本來就是它們入選的條件之一。** 所以 d 格的紅藍對比不是一個獨立的驗證，**它是篩選條件的視覺化**。**真正該放在這一格而沒有放的，是「被 Pros 結合但不被 Brm 結合」的那 47 個基因**——若它們的表現樣式與這 46 個不同，就支持 Pros 與 SWI/SNF 協同；若相同，就說明 Brm 結合與否不影響 Bap60 依賴性。**本庫從論文自己的兩個分數推得這 47 個的存在（93 − 46 ＝ 47），而論文沒有把它們畫出來，也沒有算 32.4% 對 14.4% 這個對照。**

**e 格回答的問題比它看起來的小。** 它顯示 Pros 蛋白在 MBα/β 與 MBγ 兩型細胞核裡都有，而且各有一小群染得更強——**這回答了「Pros 在不在成蟲 MBγ 裡」（在），但沒有回答「Pros 在 MBγ 裡做什麼」**。本篇的行為實驗用的 `R14H06-GAL4` 同時涵蓋兩型，**所以「求偶記憶靠 MBγ，而 Pros 主要在 MBα/β」這個落差（論文自己點出）在本篇裡沒有被解開**；作者寫 "we cannot rule out a role for Pros in MBαβ neurons"。**庫內有現成的工具可以分開做**：[[e-mb008b]] 標 MBγ、[[e-c739-gal4]] 與 [[e-vt49246-gal4]] 標 MBαβ。

**b 格有一個容易被略過、但對解讀很關鍵的細節：灰框標的是 *pros* 的一個內部啟動子，不是基因起點。** 該位點控制三個異構物（*pros-RK*、*pros-RJ*、*pros-RL*），**也就是說本篇指認的調控位點只影響 *pros* 的一部分轉錄本**。**而 c 格用的 RNAi 針對的是哪些異構物，論文沒有寫**：`？待查`（需要補充表 S1）。**若 RNAi 打掉的是全部異構物，那麼 b 格的位點與 c 格的表型之間就少了一段對應。**

---

## 表

### 表 1：本篇全部行為實驗（8 格，本頁重製圖 1a 與圖 4c，並補上論文沒並列的三欄）

| # | 圖 | 基因型 | 測驗 | 天真 CI | 受訓 CI | *N*（天真／受訓） | 天真 vs 受訓 | MI | **CI 下降量**（本庫算） | **天真 CI 與同格對照之差**（本庫算） |
|---:|---|---|---|---:|---:|---|---|---:|---:|---:|
| 1 | 1a | 對照（mCherry RNAi） | 短期 | 約 0.93 | 約 0.75 | 41／44 | *P* < 0.0001 | 約 19.5 | 0.18 | — |
| 2 | 1a | *Bap60* 敲低 | 短期 | 約 0.875 | 約 0.56 | 44／48 | *P* < 0.0001 | 約 36 | **0.315** | **−0.055** |
| 3 | 1a | 對照（mCherry RNAi） | 長期 | 約 0.90 | 約 0.705 | 53／50 | *P* < 0.0001 | 約 21.8 | 0.195 | — |
| 4 | 1a | *Bap60* 敲低 | 長期 | 約 0.755 | 約 0.79 | 45／61 | **n.s.** | 約 **−4.8** | −0.035 | **−0.145** |
| 5 | 4c | 對照（attP40 空位） | 短期 | 約 0.865 | 約 0.695 | 42／46 | *P* < 0.0001 | 約 19.7 | 0.17 | — |
| 6 | 4c | *pros* 敲低 | 短期 | 約 0.845 | 約 0.535 | 38／40 | *P* < 0.0001 | 約 35.8 | **0.31** | **−0.02** |
| 7 | 4c | 對照（attP40 空位） | 長期 | 約 0.905 | 約 0.705 | 38／44 | *P* < 0.0001 | 約 21.6 | 0.20 | — |
| 8 | 4c | *pros* 敲低 | 長期 | 約 0.78 | 約 0.76 | 45／47 | **n.s.** | 約 **2.6** | 0.02 | **−0.125** |

> CI 與 MI 為 ※ 從圖 1a 與圖 4c 判讀（誤差約 ±0.015 與 ±1）；*N* 與 *P* 為圖上印出的值。四組 MI 的基因型間比較都是 *P* < 0.0001（圖 1a 與圖 4c 下段）。**最後兩欄是本庫補的**：論文只報 CI 與 MI，沒有報任何效應量，也沒有把兩個基因型的天真 CI 並排。
>
> **這兩欄合起來就是限制第 8 條的全部依據。** 兩組敲低的「CI 下降量」都是同格對照的約 1.8 倍（0.315／0.18、0.31／0.17），而**兩組敲低的天真 CI 都低於對照**（短期差 0.055 與 0.02，長期差 0.145 與 0.125）。**天真組的分數擠在 0.75–0.93、貼著 1.0 的上限，受訓組散在 0.1–1.0**——在這種分布下，一個普遍壓低求偶意願的操作會讓受訓組掉得比天真組多，MI 的分子與分母因此同時往同一個方向推。

### 表 2：本篇四個主要基因清單的來歷與互相的包含關係（本頁整理，論文沒有並列）

| 名稱 | 個數 | 怎麼定義的 | 它是誰的子集 | 本頁用它支持什麼 |
|---|---:|---|---|---|
| 訓練誘導基因（對照組） | **128** | 對照組受訓 vs 天真的 DESeq2 顯著上升 | — | 「訓練確實誘導了一批基因」 |
| 訓練誘導基因（敲低組） | **17** | 同上，在 *Bap60* 敲低組 | — | 「敲低之後幾乎全滅」；*Hr38* 與 *sr* 在這 17 個裡 |
| 兩組重疊 | **8** | 正文給 | 128 與 17 的交集 | 推出下一列的 120 |
| (a) 誘導喪失者 | **120** | ＝ 128 − 8 | 128 的子集 | Bap60 調控基因的第一半 |
| (b) 受訓後表現下降者 | **387** | 受訓條件下對照 > 敲低，DESeq2 顯著 | — | Bap60 調控基因的第二半 |
| **Bap60 調控基因** | **468** | (a) ∪ (b) | — | 圖 1c、1d、1e 的對象 |
| **（本庫推算）(a) ∩ (b)** | **39** | ＝ 120 ＋ 387 − 468 | — | 論文只說「顯著重疊」，沒給數也沒給檢定 |
| Brm 結合基因 | **4,388** | 6,504 個 CUT&RUN 結合區的註釋基因 | — | SWI/SNF 的落腳點 |
| **Bap60 調控 ∩ Brm 結合** | **142** | 468 ∩ 4,388（30.3%） | 468 的子集 | 圖 2d、2e；候選直接目標 |
| 其中被 Sr 結合 | **43** | 142 ∩ Sr ChIP ∩ 蕈狀體 ATAC（30.3%） | 142 的子集 | *P* ＝ 6.09 × 10⁻⁷（唯一做了檢定的重疊） |
| 其中被 Hr38 結合 | **11** | 同上（7.7%；5 個只有 Hr38 ＋ 6 個兩者都有） | 142 的子集 | 本庫：差距與峰數比 4.07 成正比 |
| 被 Sr 與 Brm 結合、且自身是轉錄因子 | **7** | 43 個中編碼 DNA 結合 TF 者 | 43 的子集 | *pros* 由此被挑出 |
| 被 Pros 結合的 Bap60 調控基因 | **93**（20%） | 468 ∩ Pros ChIP ∩ 蕈狀體 ATAC | 468 的子集 | 圖 4d 之外的數字，正文給 |
| 被 Pros 結合且被 Brm 結合 | **46**（32%） | 142 ∩ Pros | 142 與 93 的交集 | 圖 4d |
| **（本庫推算）被 Pros 結合但不被 Brm 結合** | **47** | ＝ 93 − 46；佔非 Brm 結合的 326 個的 **14.4%** | 326 的子集 | **32.4% 對 14.4%，論文沒有算這個對照** |

> 逐列可驗算：128 − 8 ＝ 120；120 ＋ 387 − 39 ＝ 468；326 ＋ 142 ＝ 468；4,246 ＋ 142 ＝ 4,388；94 ＋ 37 ＋ 6 ＋ 5 ＝ 142；43 ＝ 37 ＋ 6；11 ＝ 5 ＋ 6；93 − 46 ＝ 47；468 − 142 ＝ 326。數字來源見 [[numbers]]。

---

## 相關

- 概念：[[c-transcriptional-memory-trace]]（2026-12-04 因本篇與 [[s-jones-2025-memory-transcriptome-time-course]] 兩篇實際使用而開頁）、[[c-activity-regulated-gene]]（2026-12-04 開頁，三篇使用）、[[c-courtship-conditioning]]（本篇是第三篇使用者；本篇替該頁的「MI 分母」隱憂補上第二與第三個實例）、[[c-memory-consolidation]]（**本篇是該頁列出的第七種「鞏固期」操作定義**——前六種是冷休克、蛋白質合成抑制、阻斷某群神經元、改變多巴胺活動量、拿掉進食時的糖感測、拿掉時鐘神經元的章魚胺；⚠️ 但本篇的擾動窗涵蓋訓練，不是鞏固期專一，見該頁陷阱 14）、[[c-memory-engram]]（本篇不標記痕跡細胞，量的是整群蕈狀體細胞核的平均）、[[c-performance-index]]（CI／MI 為什麼不能與 PI 並排）
- 實體：[[e-intact]]（2026-12-04 因本篇與前作兩篇實際使用而開頁）、[[e-r14h06-gal4]]、[[e-gal80ts]]、[[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-mb008b]]（本篇用它標 MBγ）、[[e-split-gal4]]、[[e-canton-s]]（本篇的野生型母蠅是 Canton-S／Oregon-R 混合的 Nijmegen 品系，與前作相同）
- 主題：本篇目前**不掛在任何 `t-` 主題頁底下**。它落在 index 的「記憶寫入之後」這一群，但該群四條主題線都在迴路與行為層次，而本篇的層次是染色質與轉錄。依開頁門檻，兩篇（本篇與前作）還撐不起一條主題線——**但這是庫內第一次有兩篇在同一層次上對話，所以這條線已經可以預期**（見 [[c-transcriptional-memory-trace]]）。
- 來源：[[s-jones-2025-memory-transcriptome-time-course]]（**直接前作，同實驗室、同協定、部分重疊的作者；兩篇不是互相獨立的證實**）、[[s-kurata-2026-clock-neuron-octopamine-ltm]]（庫內第三篇求偶制約）、[[s-wang-2023-forgotten-memory-retrieval]]（庫內另一篇做蛋白質合成抑制的）、[[s-matsuno-2026-age-related-memory-generalization]]（用 *kayak*／c-Fos 這個 IEG 當痕跡標記）、[[s-frances-2026-sugar-sensor-ltm]]、[[s-yan-2026-pam-dpm-sleep-ltm]]（同屬「鞏固期的必要條件」這一型，但層次不同）
- [[numbers]] — 本篇貢獻了 8 格行為實驗的 CI／MI 與隻數、四個基因清單的計數與交集、定序深度與叫峰參數，以及本庫推算的九個數（39、47、47.3%、50.9%、30.3%、32.4%、14.4%、1.8 倍、3.91 vs 4.07）
- [[syn-contradictions]] — 本篇的 **9 項**單篇自身不一致（2026-12-04 驗收輪由 5 項重數：加上圖 4c 圖說的顏色、*sr* 軌跡的圖號、*sr* 對照 FDR 0.11 卻寫 "indistinguishable"，以及 `MB008B`／`R71G10` 的指派顛倒）、新增空缺 3.60
- 待開頁面（本庫尚未建立的頁面名稱）：`e-bap60`（SMARCD1 的果蠅同源基因，目前只有本篇）、`e-brm`（SWI/SNF 的 ATPase 次單元）、`e-swi-snf`（複合體本身）、`e-pros`（prospero）、`e-cut-and-run`、`e-atac-seq`、`e-deseq2`、`e-encode-modern`、`e-flyfos`、`e-unc84-gfp`、`c-chromatin-accessibility`、`c-rnai-knockdown-efficiency`。**另有兩頁已達門檻但本批未開**：`e-hr38` 與 `e-sr`（本篇與前作兩篇都實際操作過），理由寫在本次收錄的回報檔，建議下一批補上。

## 出處

Jones, S. G., Raun, N., Blackwood, C., Miandashti, N., Bleeker, S. C., Henn, A. L., and Kramer, J. M. (2026). The *Drosophila* SWI/SNF complex subunit Bap60 is required for training-induced gene transcription during long-term memory formation. *GENETICS* 234(2), iyag207. doi: [10.1093/genetics/iyag207](https://doi.org/10.1093/genetics/iyag207)

本機 PDF：`papers/2026-The Drosophila SWI-SNF complex subunit Bap60 is required for training-induced gene transcription during long-term memory formation.pdf`（12 頁，正文；原標題的 `SWI/SNF` 斜線在檔名中改寫為 `SWI-SNF`）。**補充圖 S1–S4 與補充表 S1–S7 本庫未取得。**

本篇為 **Creative Commons Attribution-NonCommercial-NoDerivs（CC BY-NC-ND）開放取用**：© 2026 The Author(s)，由牛津大學出版社代表美國遺傳學會出版。**該授權允許非商業的重製與散布，但禁止改作**——所以本頁的四張圖一律整張原樣重製，不裁分格、不改色、不加標註，並逐圖標明出處與授權。依本庫政策，全文 PDF 不進 repo；全文請至 <https://pmc.ncbi.nlm.nih.gov/articles/PMC13643799/> 免費閱讀。
