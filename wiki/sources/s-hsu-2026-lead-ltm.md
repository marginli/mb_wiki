---
title: "Lead impairs long-term memory by disrupting mitochondrial redox homeostasis in Drosophila"
citation: "PNAS 123(45), e2612578123 (2026). doi: 10.1073/pnas.2612578123 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13752334/)"
created: 2026-12-07
updated: 2026-12-07
tags: [source, active, mb-memory-dynamics]
confidence: medium
---
<!-- 本機 PDF：papers/2026-Lead%20impairs%20long-term%20memory%20by%20disrupting%20mitochondrial%20redox%20homeostasis%20in%20Drosophila.pdf -->

# Lead impairs long-term memory by disrupting mitochondrial redox homeostasis in *Drosophila*

**鉛藉由破壞粒線體的氧化還原平衡損害果蠅的長期記憶**

| 項目 | 內容 |
|---|---|
| **出處** | PNAS 123(45), e2612578123 (2026). doi: 10.1073/pnas.2612578123 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13752334/) |
| 日期 | 投稿（received）2026-04-09；接受 2026-09-18；**PDF 首頁印「Published November 4, 2026」**；刊期 2026 年 Vol. 123 No. 45。（本庫 `intake.md` 原登記「線上 2026-11-10」，與 PDF 不符，2026-12-07 依 PDF 改正） |
| 通訊作者 | Ann-Shyn Chiang（江安世），aschiang@life.nthu.edu.tw。PDF 寫「To whom correspondence may be addressed」，只列這一位 |
| 作者 | 共 15 人：Cheng-Tzu Hsu、Te-Wei Lu、Ya-Ting Yang、Chun-Chao Chen、Yen-Hua Chiu、Jung-Hsuan Yang、Zheng-Wen Wu、Wei-Kai Cheng、Jheng-Wei Wu、Chen-Hao Shiu、Sih-Kai Chuang、Kuan-Lin Feng、Hsuan-Wen Lin、Jia-Ling Yang、**Ann-Shyn Chiang（江安世）**。**共同第一作者四人**：Cheng-Tzu Hsu、Te-Wei Lu、Ya-Ting Yang、Chun-Chao Chen。第十四作者 Jia-Ling Yang 標註「Deceased September 10, 2024」 |
| 機構 | 國立清華大學生命科學暨醫學院生物科技研究所、腦科學研究中心、系統神經科學研究所；國立中山大學醫學院精準醫學研究所、生物科學系、醫學院生物醫學科學暨科技學系；中國醫藥大學生物醫學研究所；國家衛生研究院分子與基因醫學研究所；高雄醫學大學生物醫學暨環境生物學系 |
| 資料庫 | 原始資料存於 Zenodo：doi:10.5281/zenodo.22241197（2026-09-02 存入）。**本庫未下載、未驗證** |
| 補充資料 | SI Appendix（13 頁）：Supporting text（Materials and Methods）、圖 S1–S6、影片 S1–S3、表 S1、SI 參考文獻 1–11。**2026-12-07 已由 Europe PMC 的 supplementaryFiles 端點取得全部補充檔**（`.cache/hsu2026lead/si/`，不在 repo）：SI Appendix PDF、影片 S1 與 S3（S2 不在該封包內）。本頁的方法參數、品系編號與六張補充圖的圖說都出自 SI Appendix |
| 編輯／審查 | PNAS Direct Submission。編輯：Hugo Bellen（Baylor College of Medicine, Houston, TX）。審查人未具名 |

> 與本庫有關的作者：通訊作者 **Ann-Shyn Chiang（江安世）**。本庫已收錄的 [[s-wang-2023-forgotten-memory-retrieval]] 在致謝欄寫明 DAL-Gal4 等品系由他的實驗室提供；本庫的母庫 `research_with_AI` 收錄的果蠅全腦影像資料庫 FlyCircuit 亦出自同一實驗室。**這一篇是本庫第一篇由該實驗室自己發表的來源。**
>
> **本篇為 Creative Commons Attribution-NonCommercial-NoDerivatives 4.0（CC BY-NC-ND 4.0）開放取用**（PDF 第 1 頁版權欄：「This open access article is distributed under Creative Commons Attribution-NonCommercial-NoDerivatives License 4.0」）。這個授權允許**非商業的**散布與重製，但**不允許散布改作過的版本**。所以本頁的五張主圖一律整張重製、不裁分格、不改色、不加標註，並逐圖標明出處與授權；本庫仍依規定只給全文連結、不放 PDF。要談某一格就在正文指名「圖 3B」。

---

## 為什麼重要

> 本節假設讀者已略知果蠅嗅覺學習的輪廓。**完全不熟的讀者可以先看「科普文」一節**；術語另見「專業文」開頭的「本頁用語」表。本節說的是這篇論文在本知識庫裡的位置，論文本身的內容見「科普文」與「專業文」。

（本頁的三個標記先交代：像 [[e-mushroom-body]] 這樣的雙中括號是指向本庫另一頁的內部連結；「？待查」是本庫用來標「值得查證、但目前沒有來源可以回答」的記號，標了就先不填答案；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據。）

**本庫第一篇以環境毒物為自變項的來源。** 庫內先前五十九篇操作的都是果蠅自己身上的東西——某一型神經元、某一個基因、某一條突觸。本篇換了方向：把果蠅養在含醋酸鉛的食物裡，然後問牠記不記得住。**自變項是環境，不是迴路。** 這讓本篇與庫內其他頁的關係變得特別：它不增加任何一條迴路的解析度，卻在既有迴路圖上指出一個「可以從外面被推歪」的環節。

**它接到本庫哪幾條線。**

1. **記憶鞏固（[[c-memory-consolidation]]）。** 本篇的核心解離是「需要新蛋白質合成的長期記憶壞掉、不需要的那一種沒壞」。庫內對這個解離的既有記載多半是引用式的；本篇是**第一篇把這個解離當成主要讀數、並在同一張圖裡並列兩種訓練協定的來源**（圖 1C）。
2. **DAL 神經元。** 本篇是本庫第一篇**在 DAL 神經元裡實際量到東西**的來源。庫內先前有兩篇操作過 DAL，兩篇都得到陰性結果：[[s-wang-2023-forgotten-memory-retrieval]] 以 Ricin^CS^ 在 DAL 阻斷蛋白質合成，「忘掉的記憶」不受影響；[[s-matsuno-2026-age-related-memory-generalization]] 以同一條驅動品系 **G0431-Gal4** 在 DAL 敲低 *klg*，24 小時記憶不受影響。本篇用的是成像而不是操作，得到的是正向結果（鉛讓 DAL 的粒線體氧化上升、訓練誘導的蛋白質合成下降）。**三篇合起來剛好湊足開頁門檻**，故本次新開 [[e-dal-neuron]] 與 [[e-g0431-gal4]]。
3. **能量代謝與氧化還原（[[c-energy-metabolism-memory]]）。** 本篇是庫內**第三種**與「腦在燒什麼、燒得怎麼樣」有關的讀數，而且第三次與前兩種不可並比：[[s-frances-2026-sugar-sensor-ltm]] 量丙酮酸通量、[[s-roussel-2026-nadph-flim-metabolism]] 量 NAD(P)H 自由比例、本篇量**粒線體基質裡的過氧化氫**。三者都指向粒線體，但一個是通量、一個是氧化還原比值、一個是特定氧化物種的濃度，**沒有任何一篇在同一隻果蠅身上同時取得其中兩者**。
4. **蛋白質合成抑制劑的用法（[[e-cycloheximide]]，本次新開）。** 庫內有四篇餵過環己醯亞胺（cycloheximide），**四篇用的濃度都是 35 mM**，而餵食窗與溶媒各不相同。本篇是其中唯一一篇在同一張圖裡放了「只餵藥、不給鉛」那一組的（圖 3B 第二根柱），因此也是唯一一篇讓讀者看得到這個劑量本身把長期記憶壓到多低的。

**最核心的限制，本節其餘每一句的份量都由它決定。** 本篇從頭到尾**沒有在 DAL 神經元內部做過任何遺傳操作**——沒有只在 DAL 裡清除活性氧、也沒有只在 DAL 裡製造氧化壓力。所有抗氧化劑都是整隻果蠅餵食的，所有「救回來」的實驗都是全身給藥。因此「DAL 是鉛作用的關鍵位置」這句話，是由三件分開的事拼起來的：**(a)** 鉛讓全腦的乙醯膽鹼神經元氧化上升（圖 4）、**(b)** 鉛讓 DAL 裡訓練誘導的蛋白質合成下降（圖 5）、**(c)** 前人（Chen 等 2012，本庫未收錄）指出 DAL 是長期記憶鞏固的必要位置。**沒有任何一組實驗同時證明「在 DAL 裡改變氧化還原狀態」就足以改變記憶。** 這一點在本頁的「問題與限制」列為第 12 條。

---

## 論文摘要（原文與中譯）

> Lead (Pb) exposure remains a major environmental risk factor for cognitive dysfunction, yet the cellular mechanisms underlying Pb-induced memory impairment are poorly understood. Here, we show that both developmental and adult-onset Pb exposure selectively disrupts protein-synthesis-dependent long-term memory (LTM) in *Drosophila melanogaster* while sparing other memory forms. Using a mitochondria-targeted redox biosensor (mito-roGFP2-Orp1), we found that Pb elevates mitochondrial oxidative stress and disrupts redox homeostasis in cholinergic neurons and in dorsal-anterior-lateral (DAL) neurons, a critical locus for LTM consolidation. Pb-induced redox imbalance suppresses training-induced de novo protein synthesis in DAL neurons, thereby impairing memory consolidation. Antioxidant treatment with epigallocatechin gallate restores mitochondrial redox balance and rescues LTM by reinstating activity-dependent protein synthesis in DAL neurons. These findings identify mitochondrial redox dysregulation as a key mechanism linking environmental Pb exposure to impaired memory consolidation. Our results further establish a genetically tractable platform for dissecting neurotoxic mechanisms and for evaluating antioxidant-based strategies to mitigate Pb-induced cognitive dysfunction.

（PNAS 的摘要不分段，照原樣一段。）

**中譯**（本節為忠實翻譯，非自撰內容）：鉛（Pb）暴露仍是認知功能失常的主要環境風險因子，但鉛造成記憶損害的細胞層次機制所知甚少。本文指出，發育期與成蟲期開始的鉛暴露都會選擇性地破壞黑腹果蠅依賴蛋白質合成的長期記憶（LTM），而其他形式的記憶不受影響。利用一種靶向粒線體的氧化還原生物感測器（mito-roGFP2-Orp1），我們發現鉛提高粒線體的氧化壓力，並破壞乙醯膽鹼神經元與 DAL（dorsal-anterior-lateral）神經元——長期記憶鞏固的關鍵位置——內的氧化還原平衡。鉛引起的氧化還原失衡抑制了 DAL 神經元中由訓練誘導的新生蛋白質合成，因而損害記憶鞏固。以表沒食子兒茶素沒食子酸酯（epigallocatechin gallate）進行的抗氧化處理可恢復粒線體的氧化還原平衡，並藉由重建 DAL 神經元中依活動而生的蛋白質合成來救回長期記憶。這些發現指認粒線體氧化還原失調是連接環境鉛暴露與記憶鞏固受損的關鍵機制。我們的結果進一步建立了一個在遺傳上可操作的平台，用以剖析神經毒性機制並評估以抗氧化為基礎、減輕鉛所致認知功能障礙的策略。

---

## 科普文

想像一間接單生產的小工廠。白天接到一張急單，廠裡的人必須在當晚趕出一批**新零件**，明天早上客戶才拿得到貨。如果今晚沒做出新零件，單子就等於沒接到——不管白天談得多順利。腦裡「把今天的經驗變成明天還記得的記憶」，大致就是這樣一件事：學習發生在當下，但要撐到隔天，細胞得在學習之後的幾小時內**合成一批新的蛋白質**。這一篇論文問的是：環境裡的鉛，會不會就卡在這道工序上？

**鉛為什麼值得問這個問題。** 鉛是人類用了幾千年的金屬，也是至今仍在的神經毒物。論文引述美國疾病管制中心的立場：**兒童沒有任何一個鉛暴露量是安全的**；世界衛生組織估計鉛中毒每年造成約一百萬人死亡。流行病學研究一再把早年鉛暴露和智商下降、注意力與記憶缺損連在一起。麻煩的是，臨床上能做的事很有限——螯合治療（用藥把金屬抓住排掉）可以降低血液裡的鉛，卻救不回已經造成的認知缺損。**所以問題不只是「鉛有沒有毒」，而是「鉛到底卡住了哪一道工序，以及那道工序還救不救得回來」。**

**難題在於，人腦裡看不到那道工序。** 要指認「鉛讓哪一種細胞的哪一個化學狀態變了，因而記不住」，需要能夠逐個細胞量測、而且能隨意改變那個細胞的動物。果蠅在這件事上有兩個現成的條件。第一，牠的記憶可以用一個三十多年前就定下來的程序拆成兩半：讓果蠅聞一個氣味的同時給牠電擊，重複十次；**十次之間各隔十五分鐘（間隔訓練）**，形成的隔天記憶需要新蛋白質；**十次連著做（集中訓練）**，形成的隔天記憶則不需要。於是同一群果蠅、同一個測驗，只要改訓練的節奏，就能分別檢查「需要新零件的那種記憶」和「不需要的那種」。第二，果蠅腦裡有一對叫 **DAL** 的神經元（名字來自牠在腦中的位置：背—前—側），前人證明它是長期記憶鞏固的必要位置，而且可以用遺傳工具單獨點亮、單獨監看。**兩個條件合起來，就能把「記不住」這個行為結果，一路追到特定一對細胞裡的化學狀態。**

**作者做的第一件事是確認鉛真的打中了那一半。** 他們把果蠅從卵開始就養在加了醋酸鉛的食物上，濃度從 0 到 250 微莫耳（µM，一種濃度單位）。結果：**間隔訓練形成的隔天記憶明顯下降，而學習本身（訓練完馬上測）完全沒變，集中訓練形成的隔天記憶也沒變。** 換句話說，牠當場學得一樣好，只是隔天那一半記憶沒有留下來。**不過有一件事要先說清楚**：論文並沒有另外測「果蠅還分不分得出這兩種氣味」或「還躲不躲電擊」。「感覺沒壞」是從「當場學得一樣好」推出來的，不是直接量到的。

**第二件事是確認「這是氧化壓力造成的」。** 細胞在燒燃料的時候會產生一些化學性質很活潑的含氧分子，統稱**活性氧**（ROS）。適量的活性氧是正常的訊號，過量則會破壞細胞裡的蛋白質。作者餵鉛的同時餵四種不同的抗氧化劑——乙醯半胱胺酸、蝦紅素、白藜蘆醇、綠茶裡的兒茶素 EGCG——**四種都把隔天的記憶救了回來**。更重要的是另一組：先讓果蠅吃三天鉛、把記憶缺損造成之後，再換成只含抗氧化劑的食物吃一天，然後才訓練。**這樣也救得回來。** 這一組告訴我們，鉛留下的不是「壞掉的硬體」，而是一個可以被推回去的化學狀態。

**第三件事是直接看到那個化學狀態。** 作者在果蠅的神經元裡裝了一個基因編碼的感測器，叫 **mito-roGFP2-Orp1**。它被送進粒線體（細胞裡負責產能的小器官）裡，專門回報那裡的**過氧化氫**濃度；用兩種波長的光分別照它，兩個讀數的比值就是氧化程度。在製造乙醯膽鹼的那一大類神經元裡，吃了三天鉛的果蠅**粒線體氧化程度從約 12% 升到約 67%**；餵 EGCG，不論是同時餵還是事後補餵，都把這個數字壓回接近原狀。

**第四件事把三條線綁在一起。** 作者用另一個工具去量「新零件做了沒有」：一種叫 **KAEDE** 的螢光蛋白，原本發綠光，用紫外光一照就永久變成紅光。所以先照一次光把舊的全部變紅，之後**新冒出來的綠色就一定是訓練之後才做的**。在 DAL 神經元裡量這個綠色訊號：正常果蠅訓練後綠色大幅上升，吃過鉛的果蠅不但沒上升，**還掉到比沒受訓的果蠅更低**；同時餵 EGCG 則把上升救了回來。再把氧化還原感測器裝進 DAL 本身，也量到鉛讓那裡的氧化程度顯著升高。**於是「鉛 → 粒線體氧化上升 → DAL 裡新蛋白質做不出來 → 隔天記不住」這條鏈，每一環都有了自己的量測。**

**代價在哪裡。** 這條鏈上有一個接點是用推論補的，而不是用實驗焊住的。所有抗氧化劑都是整隻果蠅吃下去的，所有鉛也是整隻果蠅吃下去的——**論文從頭到尾沒有單獨在 DAL 神經元裡製造或清除氧化壓力**。所以嚴格說，本篇證明的是「鉛會同時造成這幾件事，而抗氧化劑會同時把這幾件事推回去」，不是「DAL 裡的氧化狀態本身就足以決定記憶」。另外，鉛累積在腦裡的直接證據其實只在最高濃度（250 µM）那一組達到統計顯著，而絕大多數行為實驗用的是 100 µM 以下。

**最後一段留給最容易被誤讀的一點。** 看到「抗氧化劑救回了記憶」，很容易讀成「多吃抗氧化劑可以對抗鉛中毒」。這一篇論文不支持那個推論，而且它自己的補充資料就給了反證：作者測過 EGCG 的劑量反應，**30 µM 與 100 µM 不影響正常果蠅的長期記憶，500 µM 則把長期記憶弄壞了**。作者在討論裡也推測（原文用的詞是 likely，不是斷言）：有益的抗氧化劑**可能**是把氧化還原狀態推回正常範圍，而不是把活性氧清光——因為腦本來就需要一定量的過氧化氫當訊號，間隔訓練誘發長期記憶時正是靠它。**這篇論文講的是「範圍」，不是「越少越好」。**

---

## 專業文

**本頁用語**（每頁可單獨查閱，故重複列出）：

| 詞 | 意思 |
|---|---|
| **10xS／10xM** | 本篇的兩種訓練協定。10xS ＝ 十個循環的**間隔訓練**（spaced，循環間隔 15 分鐘）；10xM ＝ 十個循環的**集中訓練**（massed，連續做完）。見 [[c-spaced-training]] |
| **LTM** | 長期記憶（long-term memory）。本篇專指 10xS 後 24 小時的記憶，而且是**需要新蛋白質合成**的那一種 |
| **ARM** | 抗麻醉記憶（anesthesia-resistant memory）。**本篇以訓練協定定義它**（10xM 後 24 小時的記憶），不施冷休克。這與本庫其他四篇的定義不同，見 [[c-arm-asm]] |
| **LRN** | 圖 1B 縱軸上方的標籤，指訓練後立即測得的學習成績。論文正文寫 "immediate learning"，圖上縮寫未在圖說中展開 |
| **PI** | 表現指數（performance index），本篇的唯一行為讀數。見 [[c-performance-index]] 與下方限制第 9 條 |
| **DAL 神經元** | dorsal-anterior-lateral neuron，每半腦一顆、左右共一對，位於蕈狀體之外。見 [[e-dal-neuron]] |
| **ROS** | 活性氧（reactive oxygen species），包含超氧陰離子（O₂•⁻）與過氧化氫（H₂O₂）等 |
| **氧化還原恆定（redox homeostasis）** | 細胞內氧化態與還原態分子的平衡。本篇量的是粒線體基質裡的 H₂O₂ |
| **roGFP2-Orp1** | 基因編碼的氧化還原感測器：把對氧化還原敏感的 GFP 變體（roGFP2）接上對 H₂O₂ 反應的酵素 Orp1。本篇用的是加了粒線體靶向序列的版本（mito-roGFP2-Orp1） |
| **405/488 比值** | roGFP2 的讀數方式。405 nm 激發的是**氧化態**、488 nm 激發的是**還原態**，兩者相比即氧化程度 |
| **KAEDE** | 一種可光轉換的螢光蛋白：原本發綠光（488 nm 激發），被紫外光照過之後永久變成紅光（543 nm 激發）。用來區分「照光之前就有的舊蛋白」與「照光之後新做的蛋白」 |
| **DA／DTT／NEM** | 二醯胺（diamide，硫醇氧化劑）／二硫蘇糖醇（dithiothreitol，還原劑）／N-乙基馬來醯亞胺（N-ethylmaleimide，硫醇封閉劑，用來在解剖後凍住當下的氧化還原狀態） |
| **CXM** | 環己醯亞胺（cycloheximide），阻斷核糖體轉譯的藥。本庫另有兩個中文譯名在用，見 [[e-cycloheximide]] |
| **EGCG／NAC／Ast／Res／MT** | 表沒食子兒茶素沒食子酸酯／乙醯半胱胺酸／蝦紅素（astaxanthin）／白藜蘆醇（resveratrol）／MitoTEMPO（一種以三苯基膦基團靶向粒線體的抗氧化劑） |
| **ICP-MS** | 感應耦合電漿質譜儀，本篇用來量腦組織消化液裡的鉛濃度 |

### 一、概述

**主要問題。** 環境鉛暴露與認知缺損的流行病學關聯極強，但「鉛打壞了記憶形成的哪一道分子工序」沒有被指認過。本篇把問題縮成一個可以用遺傳工具回答的版本：**鉛是否選擇性地破壞依賴新生蛋白質合成的長期記憶？若是，被打斷的是哪一個細胞裡的哪一個狀態？**

**重要性。** 本篇的設計價值在於它用了一個**內建的陰性對照**：同一套訓練、同一個測驗，只改節奏（10xS 對 10xM），就能把「需要蛋白質合成的記憶」和「不需要的記憶」分開。若鉛是泛泛的毒性（讓果蠅行動遲緩、感覺遲鈍、腦萎縮），兩種記憶應該一起壞；若只有前者壞，泛泛毒性就被排除掉一大半。**這個設計把一個毒理學問題翻譯成一個記憶機制問題**，而這正是摘要末句「建立一個在遺傳上可操作的平台」的意思。

**發表當時的領域現狀（2026 年）。** 本篇坐落在三條既有線路的交會處。**第一條是果蠅記憶的行為解離**：T 迷宮氣味—電擊制約由 Tully & Quinn 1985 建立（本庫 [[s-tully-1985-classical-conditioning]]）；「間隔訓練產生需要蛋白質合成的 LTM、集中訓練產生不需要的 ARM」由 Tully 等 1994（*Cell*）定下。**第二條是 DAL 神經元**：Chen 等 2012（*Science*）指出一對 DAL 神經元裡由 CREB 介導的轉譯活化，對 LTM 鞏固既必要又充分；同一實驗室的 Lin 等 2021、2022（皆 *PNAS*）接著把 CREBA／CREBB 的分工與蕈狀體裡的轉譯抑制補上。**第三條是記憶形成中的氧化還原訊號**：2025 年有兩篇把 H₂O₂ 放到「指令訊號」的位置——Rabah 等 2025（*Nat Metab*）發現間隔訓練啟動一條由星狀膠細胞送 H₂O₂ 給蕈狀體神經元的級聯，活化 Prx–Trx 氧化還原級聯，**專一地為 LTM 所需、ARM 不需要**；本篇第一作者自己的 Hsu 等 2025（*PNAS*）則證明 Rrp1（哺乳類 APE1 的果蠅同源物）的氧化還原活性在 DAL 神經元裡為 LTM 所必需，抑制它會壓低訓練誘導的 *per* 與 *CaMKII* 新生合成。**本篇要做的，是把第三條線上的「生理性 H₂O₂ 訊號」換成「環境毒物造成的過量氧化」，看同一個節點會不會被從外面推歪。** 工具面，mito-roGFP2-Orp1 由 Albrecht 等 2011（*Cell Metab*）引入果蠅，氧化程度的換算依 Morgan 等 2011。

### 二、方法

```mermaid
flowchart TD
  A["果蠅品系<br/>Canton-S w1118 (iso1CJ) 為野生型<br/>25±1 °C 或 18±1 °C，60% RH，12:12 光暗"] --> B{"兩種鉛暴露"}
  B -->|"發育期"| C["標準玉米粉食物 ＋ 醋酸鉛 0–250 µM<br/>自產卵起至行為訓練"]
  B -->|"成蟲期"| D["1–3 日齡成蟲移入管中<br/>濾紙吸飽 5% 葡萄糖 ＋ 3% 乙醇（溶媒）<br/>＋ 鉛 10–100 µM，餵 1 或 3 天"]
  C --> E["T 迷宮巴夫洛夫式嗅覺制約<br/>每組約 100 隻；CS+ 配 65 V 電擊 60 s<br/>→ 氣流 45 s → CS− 60 s<br/>10xS：十循環，間隔 15 分鐘<br/>10xM：十循環，連續"]
  D --> E
  E --> F["24 小時後測驗<br/>2 分鐘選邊，冷凍計數<br/>PI ＝ (N_CS+ − N_CS−)/(N_CS+ + N_CS−) × 100%<br/>互換氣味—電擊配對後取平均"]
  D --> G["影像組"]
  G --> H["粒線體氧化還原<br/>Cha-Gal4 或 G0431-Gal4 > UAS-mito-roGFP2-Orp1<br/>解剖液含 25 mM NEM 凍住狀態<br/>405 nm（氧化）／488 nm（還原）逐像素比值<br/>氧化程度(%) 依 Morgan 等 2011 換算"]
  G --> I["新生蛋白質合成<br/>per-Gal4 或 CaMKII-Gal4 > UAS-KAEDE<br/>訓練前 24 h 以 UV-LED 把舊的綠色轉成紅色<br/>訓練後 1 天解剖，量 DAL 的 I488/I543<br/>ΔF ＝ %(F − F̄₀)/F̄₀，F̄₀ 取同處理未受訓組的平均"]
  C --> J["腦鉛定量（ICP-MS）<br/>每組 24 顆腦，60% HNO₃ 消化後稀釋到 4%<br/>Agilent 7700X"]
  E --> K["藥物對照<br/>CXM 35 mM（訓練前 1 天起餵到測驗）<br/>抗氧化劑：NAC 2.5–5 mM、Ast 30 µM<br/>Res 400 µM、EGCG 30 µM（行為）／250 µM（影像）<br/>MT 30 µM"]
```

**行為。** T 迷宮巴夫洛夫式嗅覺制約，依 Tully & Quinn 1985。每組約 100 隻果蠅；一個氣味（CS+）配 **65 V** 電擊 60 秒，接 45 秒氣流，再給另一個氣味（CS−）60 秒。立即學習測一個循環之後；LTM 測 10xS（循環間隔 15 分鐘）後 24 小時，ARM 測十個集中循環後 24 小時。測驗時給 2 分鐘選邊，收集的果蠅冷凍計數。**PI 的公式在 SI 寫成 (N_CS+ − N_CS−)/(N_CS+ + N_CS−) × 100%**，最終 PI 為互換氣味—電擊配對兩組的平均。氣味為 3-辛醇（OCT）與 4-甲基環己醇（MCH）。

> ⚠️ **單篇自身不一致（SI 方法節 vs 全部圖）：** SI 沒有定義 N_CS+ 指「選了 CS+ 的隻數」還是「避開 CS+ 的隻數」。若照字面讀成前者，嫌惡制約應得到**負值**，而本篇以 PI 為縱軸的**六張圖**（圖 1、圖 2、圖 3 與補充圖 S2、S5、S6；圖 4 與圖 5 的縱軸不是 PI）柱高全部為正。本頁據此判斷公式的分子正負號與實際計算方向相反，或 N 的下標意義與字面相反：⚠️ 記錄，不需裁決。另外，**電擊的下數與單次脈衝長度 SI 一字未提**（只寫「65 V electric shocks for 60 s」），所以本篇的電擊劑量無法與 [[s-tully-1985-classical-conditioning]] 的「60 V、1.25 s 方波、60 秒內 12 下」逐項對齊。
>
> ⚠️ **光轉換的波長，SI 與正文對不上。** SI 的方法節寫「Photoconversion (**543 nm**, red) 24 h before training」，而正文與圖 5 圖說都寫「irradiated with **UV-LED** light for 24 h to photoconvert」。543 nm 是既有紅色 KAEDE 的**偵測**激發波長，不是把綠色轉成紅色的波長（KAEDE 的光轉換靠紫外光）。SI 那一句也可以讀成「轉換成以 543 nm 偵測的紅色形式」，但字面上兩處不一致：⚠️ 記錄，不需裁決。

**樣本的來源。** SI 寫明：「所有在相同實驗條件下、由不同實驗者與不同場次取得的獨立行為量測一律合併分析；因此重複次數較多的條件累積到較大的樣本數」，並宣告「沒有依結果選擇性納入或排除資料」。圖 3A 的四組樣本數（30、8、21、8）就是這樣來的，其組成列在補充圖 S6，見下方 3.4 節。

**鉛與藥物。** 發育期暴露：標準玉米粉／酵母／洋菜食物加 0–250 µM 醋酸鉛，自產卵至訓練。成蟲期暴露：1–3 日齡成蟲移入含濾紙的管中，濾紙吸飽 5% 葡萄糖 ＋ 3% 乙醇（溶媒）加鉛 10–100 µM。CXM 35 mM 溶於溶媒，訓練前 1 天開始餵，維持到記憶測驗。抗氧化劑劑量先依文獻範圍（SI 參考文獻 1–4）再以先導實驗最佳化（補充圖 S5），選的是**能保住基礎 LTM、且能救回鉛所致缺損的最低濃度**。**SI 明確聲明：各抗氧化劑的條件是各自獨立最佳化的，因此不容許比較它們的效力或鉛結合能力。**

**影像。** mito-roGFP2-Orp1 以 Cha-Gal4（乙醯膽鹼神經元）或 G0431-Gal4（DAL）驅動。解剖在含 25 mM 新鮮配製 NEM 的 PBS 中進行，以封閉還原態半胱胺酸、防止解剖後氧化。離體驗證時則在不含 NEM 的 PBS 中解剖，冰上處理 10 分鐘（25 mM DTT 或 25 mM DA），再泡入 8 µL 25 mM NEM。即時影像用自製的雙 C 環流通腔。共軛焦：Zeiss LSM 710（免疫組織化學，8-bit）或 LSM 880（roGFP2，12-bit），20×（NA 0.75）或 40× C-Apochromat 水鏡（NA 1.2）。ROS 以 10 µM DCF-DA 染 30 分鐘偵測。免疫染色以抗 DLG 抗體（1:10）配生物素化二抗（1:200）與 Streptavidin-Alexa Fluor 635（1:500），FocusClear 封片。

**統計。** GraphPad Prism 9。三組以上用單因子 ANOVA ＋ Tukey–Kramer 事後檢定，兩組用 Student's t 檢定。資料為平均值 ± 標準誤。**全文（含 SI）沒有任何檢定力分析、效應量下界、隨機分派或盲測的敘述**（本頁以 `grep -i 'power|blind|randomi|effect size'` 查過正文與 SI 全文，零命中）。**論文也完全沒有交代實驗果蠅的性別**（同一次搜尋，`sex`／`female` 零命中，`male` 的兩次命中都在 "N-ethyl maleimide" 裡）。

### 三、結果

#### 3.1 終生鉛暴露的劑量反應（圖 1A）

野生型果蠅自胚胎養到成蟲，食物含 0、3、10、30、100、250 µM 醋酸鉛，10xS 後測 24 小時記憶（n ＝ 8）。PI 由約 **24.8** 降到 3 µM 的約 12.3（ns）、10 µM 的約 11.3（\*）、30 µM 的約 7.4（\*\*）、100 µM 的約 6.8（\*\*）、250 µM 的約 7.4（\*\*）（※ 皆從圖判讀）。

**此處有兩件事圖上看得到、正文沒說。** 第一，圖說寫的「劑量依賴」只存在於 0–30 µM 這一段：**10、30、100、250 µM 四組的平均值分別是 11.3、7.4、6.8、7.4，在二十五倍的濃度跨度上幾乎持平**，曲線在 30 µM 已經飽和。第二，3 µM 那一組的平均值已經是對照組的一半（12.3 對 24.8），卻標成 ns——**這是一個 n ＝ 8 的不顯著，不是「3 µM 安全」的證據**；論文沒有報告這一組的檢定力。

#### 3.2 學習與 ARM 不受影響（圖 1B、1C）

**立即學習**（圖 1B）：0 與 100 µM 兩組的 PI 約 68.5 與 71.5，ns（n ＝ 8，雙尾 t 檢定）。**兩種訓練協定的對照**（圖 1C）：10xS 下 0 µM 約 27.9、100 µM 約 10.0（\*\*\*\*，n ＝ 20）；10xM 下 0 µM 約 11.5、100 µM 約 9.4（ns，n ＝ 8）。

> **這一格是全篇的樞紐，而它有一個天花板／地板問題。** 10xM 對照組的 PI（約 11.5）已經和**鉛暴露後 10xS 組的 PI**（約 10.0）一樣低。也就是說，要在 10xM 這一側偵測到鉛的效果，記憶得從 11.5 再往下掉；而 10xS 那一側的效果量是 27.9 → 10.0（掉掉 17.9 個 PI 點）。**本篇可偵測的 ARM 下降空間只有 LTM 那一側的三分之二不到，樣本數還少一半半（8 對 20）。** 「鉛不影響 ARM」因此是一個在低基線、小樣本、無檢定力分析下得到的陰性結論。論文沒有討論這一點。

#### 3.3 腦內鉛累積、全腦 ROS 與腦形態（圖 1D、補充圖 S1）

ICP-MS 量全腦消化液的鉛濃度（每組 24 顆腦，n ＝ 7、7、4）：0 µM 約 0.030 ng/ml、100 µM 約 0.063 ng/ml、250 µM 約 0.185 ng/ml，**只有 250 µM 帶 \*\***（※ 從圖判讀）。

> ⚠️ **圖與正文對不上。** 正文寫「ICP-MS revealed a dose-dependent increase in brain Pb accumulation at exposure levels of 100 to 250 μM (Fig. 1D)」，而圖上 **100 µM 那一組沒有任何顯著性標記**。以圖上的值算，100 µM 相對對照只上升約 2.1 倍、250 µM 上升約 6.2 倍。**這很重要，因為本篇除圖 1A、1D 之外的行為與影像實驗用的全是 ≤100 µM**：在實際使用的劑量上，「鉛確實進到腦裡」這一環沒有達到顯著。
>
> 另外，縱軸單位是 **ng/ml**，也就是消化稀釋液的濃度，不是每顆腦或每單位組織重的鉛量。SI 給了消化流程（24 顆腦、60% HNO₃ 消化後稀釋到 4%）但沒給最終體積，所以**無法換算成腦內的鉛濃度，也無法與哺乳類文獻的血鉛或腦鉛值比較**：？待查。

**補充圖 S1 的三格是本篇「氧化壓力」這個前提的起點，而其中兩格完全沒有量化。** 正文對 S1A 只有一句：「Fluorescent imaging of brains from flies exposed to 10 or 100 μM Pb²⁺ throughout development revealed elevated ROS levels, as indicated by increased DCF-DA fluorescence (SI Appendix, Fig. S1A)」。**S1A 只有代表性影像與熱圖，沒有長條圖、沒有 n、沒有任何統計**（本頁以 200 dpi 渲染補充資料第 4 頁逐格確認）。這是全篇**唯一一個不靠基因編碼感測器、也不限於粒線體的 ROS 量測**——也就是說，「鉛提高腦內 ROS」這個最上游的環節，在本篇是以未量化的影像呈現的。S1C 同樣只有代表性影像（溶媒與 100 µM 鉛各一張，抗 DLG 免疫染色），圖說寫「does not significantly alter gross brain morphology」，而圖上沒有任何可對應的檢定；這也是本篇方法節列出的免疫染色參數在結果裡唯一的落點。

**S1B 與圖 1D 共用同一批 ICP-MS 資料，再加兩組 EGCG。** 五根柱為 0、100、250 µM 鉛，以及 250 µM 鉛 ＋ 30 µM EGCG、250 µM 鉛 ＋ 100 µM EGCG（n ＝ 7、7、4、3、3）。前三根與圖 1D 完全相同（約 0.030、0.063、0.185 ng/ml）。**加 30 µM EGCG 那一組的點估計掉到約 0.09，大約是不加 EGCG 的一半，卻標 ns，而該組 n ＝ 3**；加 100 µM EGCG 又回到約 0.185。論文據此主張 EGCG 的救援不是靠螯合。這個陰性結果要打兩個折：樣本數只有 3，而且 S1B 用的是 **250 µM 鉛 ＋ 30–100 µM EGCG**，與行為實驗（10–30 µM 鉛、30 µM EGCG）、影像實驗（100 µM 鉛、250 µM EGCG）都不是同一組條件。

> ⚠️ **同一個比較，兩張圖標了不同的顯著性等級。** 「0 對 250 µM」這一對在**圖 1D 標 \*\***、在**補充圖 S1B 標 \***，而兩處的平均值、n（7、7、4）完全相同。差別只在納入 ANOVA 的組數（圖 1D 三組、S1B 五組），但圖面上就是同一筆資料出現兩個等級：單篇自身不一致，不需裁決。

#### 3.4 成蟲期暴露三天就夠，一天不夠（圖 3A、補充圖 S2、S6）

1–3 日齡成蟲餵鉛 3 天後 10xS，24 小時記憶呈劑量依賴下降：0 µM 約 23.5、10 µM 約 14.3（\*\*）、30 µM 約 5.9（\*\*\*\*）、100 µM 約 4.5（\*\*\*\*）；n ＝ 30、8、21、8。**只餵 1 天（100 µM）測不到缺損**（補充圖 S2，n ＝ 8，雙尾 t 檢定，ns）。

**圖 3A 的樣本數可以逐項驗算，而驗算的結果暴露了一個設計細節。** 補充圖 S6 列出三個獨立系列：S6A 是 0 與 100 µM（n ＝ 9、8，t 檢定）、S6B 是 0 與 30 µM（n ＝ 13，t 檢定）、S6C 是 0、10、30 µM（各 n ＝ 8，ANOVA）。合併後：對照 9 ＋ 13 ＋ 8 ＝ **30** ✓；10 µM 只有 S6C 的 **8** ✓；30 µM 13 ＋ 8 ＝ **21** ✓；100 µM 只有 S6A 的 **8** ✓。**所以圖 3A 那一次單因子 ANOVA 裡，10 µM 組與 100 µM 組各自只來自一個系列，而且是不同的系列**——這兩組之間的任何比較都是跨系列比較。論文沒有報告系列間的批次效應，也沒有把系列當成共變項。

#### 3.5 抗氧化劑的共同給藥與事後給藥（圖 2A–D、圖 3B–D、補充圖 S5）

**第一套：發育期共同給藥**（圖 2）。NAC 對上 100 µM 鉛：25.7 → 9.2（\*\*\*\*），2.5 mM NAC 回到 19.5（\*）、5 mM 回到 22.5（\*\*\*）；n ＝ 16、12、8、12、8。另外三種對上 10 µM 鉛：蝦紅素 30 µM（24.0 → 10.7 → 21.8，\*／\*，n ＝ 12）、白藜蘆醇 400 µM（23.0 → 9.4 → 19.5，\*\*\*／\*，n ＝ 18、14、16、16）、EGCG 30 µM（22.9 → 4.5 → 19.3，\*\*\*\*／\*\*\*\*，n ＝ 8）（※ 皆從圖判讀）。以對照組為分母算，四種的回復程度是 NAC 2.5 mM 約 76%、NAC 5 mM 約 88%、蝦紅素約 91%、白藜蘆醇約 85%、EGCG 約 84%——**論文沒有並列這組百分比，而且依 SI 的聲明也不該並列**（各劑量獨立最佳化、對上的鉛濃度還不同）。

**第二套：成蟲期共同給藥 ＋ CXM**（圖 3B，n ＝ 13、9、13、13、9）。五根柱：無處理約 24.3、**只餵 CXM 35 mM 約 2.6**、鉛 30 µM 約 5.1、鉛 ＋ EGCG 30 µM 約 21.5、鉛 ＋ EGCG ＋ CXM 約 2.3。顯著性標在第 1–2、1–3、3–4、4–5 四對，皆 \*\*\*\*。

> **這一格的第二根柱決定了它能推論出什麼。** 只餵 CXM（完全沒有鉛）就把 PI 壓到約 2.6，與「鉛＋EGCG＋CXM」的約 2.3 實質相同。**換句話說，35 mM CXM 在本篇的手上是一個把 10xS 長期記憶整個抹平的劑量。** 因此「CXM 廢掉了 EGCG 的救援」這個觀察，與「CXM 會廢掉任何 10xS 長期記憶」在資料上分不開；它證明的是 EGCG 的救援同樣需要新蛋白質合成（這本來就是 LTM 的定義），而不是指認出 EGCG 作用的位置。**要讓這一格有鑑別力，需要的是一個只部分壓低 LTM 的 CXM 劑量**，本篇沒有做。論文的討論節其實承認了相關的張力（「In contrast to CXM, which directly inhibits ribosomal translation, Pb likely disrupts redox-sensitive pathways among several mechanisms supporting LTM... CXM produces a stronger effect by broadly inhibiting translation」），但沒有把它連到圖 3B 的推論強度上。

**第三套：事後給藥**（圖 3C、3D，n ＝ 9）。成蟲先餵 30 µM 鉛 3 天，**換成只含抗氧化劑的食物再餵 1 天**，然後才訓練。EGCG：23.8 → 4.2 → 20.4（\*\*／\*\*）；MitoTEMPO：24.7 → 8.0 → 19.9（\*\*／\*）。**MT 這一組是本篇在因果鏈上最有力的一步**——MT 是以三苯基膦基團帶進粒線體的抗氧化劑（Wang 等 2020，ref 30），不是典型的鉛螯合劑，所以它的救援難以用「把鉛抓走」解釋。

**補充圖 S5 給出劑量天花板。** EGCG 單獨餵：30 與 100 µM 不影響 10xS 後的 24 小時記憶，**500 µM 則損害 LTM**（n ＝ 33、8、8、9）。蝦紅素 30 與 100 µM 單獨餵皆無影響（n ＝ 27、12、15）。白藜蘆醇 100 與 400 µM 單獨餵皆無影響，但**只有 400 µM 救得回 10 µM 鉛的缺損**（n ＝ 26、14、7、16、8、16）。**補充圖 S5 與 S6 在正文中一次都沒有被引用**（本頁以 `grep -o 'Fig\. S[0-9]'` 查過正文全文，只命中 S1–S4）。

#### 3.6 粒線體氧化還原感測器與乙醯膽鹼神經元（圖 4、補充圖 S3）

**感測器驗證**（圖 4A，n ＝ 17、8、8）。Cha-Gal4 驅動 mito-roGFP2-Orp1，離體腦分別泡 PBS、25 mM DTT、25 mM DA 各 10 分鐘，再以 25 mM NEM 封閉。405/488 比值：PBS 約 1.02、DTT 約 0.78、**DA 約 4.65（\*\*\*\*）**。圖上標的動態範圍 DR ＝ 6.0，圖說定義為 DA(405/488)/DTT(405/488)——以圖上的值驗算 4.65 ÷ 0.78 ≈ 6.0 ✓。

> **兩點值得停下來。** 第一，**圖 4A 上只有 DA 帶顯著性標記**，DTT 與 PBS 之間沒有任何標記，而正文寫的是「DTT markedly reduced it」。**要講清楚的是柱高本身確實降了**（PBS 約 1.02、DTT 約 0.78，低約 24%），所以論文的方向沒有寫反，缺的是這一格的檢定結果。**而且 DTT 的作用在本篇另有一組證據**：正文寫「Time-lapse imaging revealed a rapid increase ... after DA ... and a corresponding decrease after DTT (Movies S1–S3)」，補充圖 S3C 另設計了 PBS、DA→DTT、DTT→DA 三組時間序列（三段影片本頁未取得）。所以這一條的份量是「圖 4A 這一格沒有畫出檢定」，不是「DTT 沒有作用」。第二，DR 的分母是 DTT 而不是 PBS；**若以未處理的 PBS 為分母，動態範圍只有 4.65 ÷ 1.02 ≈ 4.6**。論文報的 6.0 是「完全還原到完全氧化」的理論跨幅，不是「基礎狀態到完全氧化」的跨幅——引用時要分清楚。**這個分母是作者自己在圖說裡定義的**（DA(405/488)/DTT(405/488)），不是本頁改算出來的；本頁只是指出換成 PBS 當分母會得到另一個數字。
>
> 另外，圖 4 三格的欄位標題寫成「488 nm (red)」與「405 nm (ox)」，其中 `red` 是 **reduced（還原態）**的縮寫，而 405 nm 那一欄的影像**正好以紅色顯示**。這是一個現成的視覺陷阱：讀者很容易把 `(red)` 讀成顏色而把兩欄對調。圖內的品系標籤又把感測器的兩個組件寫反：**圖 4 的 A、B、C 三格與補充圖 S4 的 A、B 兩格，共五處都寫成 `mito-Orp1-roGFP2`**（前綴分別是 `Cha>` 與 `G0431>`），而圖說與正文一律是 `mito-roGFP2-Orp1`（本頁逐格放大確認）：⚠️ 單篇自身不一致，不需裁決。

**鉛的效果與 EGCG 的救援**（圖 4B、4C）。成蟲餵 100 µM 鉛 3 天，**粒線體氧化程度由約 12% 升到約 67%**（正文直接給出這兩個數字），共同給 250 µM EGCG 壓回約 14%，EGCG 單獨約 14%（n ＝ 9、9、7、7，兩對皆 \*\*\*\*）。事後給藥（圖 4C，n ＝ 8）：約 14.5% → 約 63% → 約 16.5%，EGCG 單獨約 17.5%（\*\*\*／\*\*；※ 除正文明給的 12% 與 67% 外皆從圖判讀）。**圖 4C 與行為的圖 3C 是同一個時間安排**（鉛 3 天 → 只給抗氧化劑 1 天），所以這兩格構成本篇唯一一對協定對齊的行為—生理比較。

> **注意影像用的 EGCG 是 250 µM，行為用的是 30 µM**，相差約八倍；而補充圖 S5A 顯示 500 µM EGCG 單獨餵就會損害 LTM。**所以「EGCG 回復了氧化還原平衡」與「EGCG 救回了記憶」兩件事，是在相差近一個數量級的劑量下分別觀察到的**，論文沒有在同一個劑量下同時取得兩者。這是本頁稽核出的一條，論文未討論。

#### 3.7 DAL 神經元：訓練誘導的蛋白質合成與粒線體氧化（圖 5、補充圖 S4）

**蛋白質合成**（圖 5A、5B）。成蟲餵 30 µM 鉛、30 µM EGCG、兩者、或溶媒 3 天，再以 UV-LED 照 24 小時把既有的綠色 KAEDE 轉成紅色，然後 10xS，訓練後 1 天解剖成像。DAL 的新生 KAEDE 以 488 nm 激發（綠），既有的以 543 nm 激發（紅）；讀數為 ΔF ＝ %(F − F̄₀)/F̄₀，其中 F 是受訓個體的 I488/I543，F̄₀ 是**同處理未受訓組**的平均 I488/I543。

- *per>KAEDE*（圖 5A，n ＝ 8）：溶媒約 **＋230%**、鉛約 **−45%**、鉛＋EGCG 約 ＋180%、EGCG 單獨約 ＋160%；\*\*\*\*／\*\*\*\*（※ 從圖判讀）。
- *CaMKII>KAEDE*（圖 5B，n ＝ 15、12、18、13）：溶媒約 **＋178%**、鉛約 **−15%**、鉛＋EGCG 約 **＋68%**、EGCG 單獨約 ＋125%；\*\*／\*\*（※ 從圖判讀）。

> **正文說「Cotreatment with EGCG (30 μM) restored green KAEDE levels to near control values」，這句話對兩條品系的適用程度差很多。** *per* 這一組是 180 對 230（約 78%），*CaMKII* 這一組是 68 對 178（**約 38%**）。而且圖 5B 上畫出來的顯著性只有「溶媒 vs 鉛」與「鉛 vs 鉛＋EGCG」兩對，**沒有檢定「鉛＋EGCG vs 溶媒」**——也就是說，「回到接近對照值」這個宣稱在圖上沒有對應的統計結果。正文用 "In both reporter lines" 把兩條品系併在一起描述。
>
> **還有兩件事論文沒有處理。** 第一，鉛組的 ΔF 是**負值**（*per* 約 −45%）。依公式，這表示受訓的鉛果蠅 I488/I543 比**未受訓的鉛果蠅**更低；「訓練誘導的合成被壓抑」只解釋到零，解釋不了負值。第二，讀數是 488/543 的**比值**，所以 543 通道（既有紅色 KAEDE）在受訓組的變化同樣會改變這個數字；**論文沒有分別報告兩個通道的絕對強度**，因此「新合成變少」與「既有蛋白質的留存／轉換變了」在這個讀數上分不開。

**DAL 的粒線體氧化**（補充圖 S4，見下方「圖」一節的第六張）。G0431-Gal4 驅動 mito-roGFP2-Orp1。S4A 是離體的 DTT／DA 驗證（n ＝ 70、30、36，單因子 ANOVA）：405/488 比值 PBS 約 1.28、DTT 約 1.00（\*）、DA 約 1.78（\*\*\*\*），**圖上標的動態範圍 DR ＝ 1.7**。S4B 顯示 100 µM 鉛餵 3 天的果蠅，DAL 的氧化程度由約 38% 升到約 68%（\*\*\*，n ＝ 70、48，雙尾 t 檢定；※ 皆從圖判讀）。

> **這張補充圖是本篇最該被搬到正文的一張，而它同時暴露了兩件事。** 第一，**同一個感測器在 DAL 裡的動態範圍是 1.7，在乙醯膽鹼神經元族群裡是 6.0**（圖 4A），相差約 3.5 倍。本篇最核心的細胞型，量到的訊號跨幅卻是最小的，而論文從頭到尾沒有提這件事。第二，**兩個細胞群的基礎氧化程度差了三倍**：Cha 族群的溶媒組約 12%（圖 4B，正文明給），DAL 的溶媒組約 38%（S4B）；鉛暴露後兩者卻都落在約 67–68%。所以「鉛把氧化程度推高」在兩個細胞群是同一個終點、不同的起點，倍率分別是約 5.6 倍與約 1.8 倍。
>
> **還有一個讀數本身的問題。** S4B 的縱軸是「Oxidation degree (%)」，而**散點明顯跨出 0–100% 的範圍**（最低約 −140%、最高約 190%）。氧化程度依定義應落在 0–100% 之間，超出範圍表示在 DR 只有 1.7 的條件下，由 405/488 比值換算回百分比的雜訊已經大過量程本身。**而 SI 的方法節在這裡斷了一句**：原文是「The oxidation degree (%) was calculated **with the following methods** as described by Morgan et al (8).」，其後直接接下一個小標「Confocal imaging」，**承諾的那段方法完全沒有出現**。所以換算時用的完全氧化／完全還原端點取自哪一組無從得知，論文也沒有討論出界值：？待查。另外，正文描述這一格時寫的是「a significant increase in the 405/488 ratio」，而圖上畫的是換算後的氧化程度（%），不是原始比值：⚠️ 單篇自身不一致，不需裁決。

### 四、討論

**主張一：鉛選擇性地破壞依賴蛋白質合成的長期記憶。** 這是全篇最強的一條，因為它同時有正向與陰性證據（10xS 壞、10xM 與立即學習不壞），而且在兩種暴露方式（終生、成蟲三天）下重複。**但「選擇性」的份量完全由兩個陰性結果承擔，而那兩個陰性結果的基線與樣本數都不利於偵測效果**（見 3.2 節與限制第 2 條）。本頁對這條主張的評價：**正向那一半是強的，選擇性那一半是中等偏弱的。**

**主張二：缺損來自氧化壓力，而且可逆。** 四種化學性質不同的抗氧化劑都救得回來，這一點降低了「某一種藥的特異副作用」的可能性。真正把這條主張撐起來的是**事後給藥**（圖 3C、3D）與**粒線體靶向的 MitoTEMPO**：前者證明缺損在暴露結束後仍可逆轉，後者證明有效的介入可以不是螯合劑。論文自己也點名這個邏輯（「MT reversed the established deficit despite being a mitochondria-targeted antioxidant rather than a classical Pb chelator」）。本頁的評價：**這是本篇最紮實的一組實驗。**

**主張三：作用位置在 DAL 神經元。** 這一條最弱，而且弱的方式不明顯。本篇在 DAL 裡量到了兩件事（氧化上升、訓練誘導的合成下降），但**沒有在 DAL 裡改變過任何東西**。論文的句子多半寫得謹慎（「we focused on this cell type to examine how Pb disrupts memory-relevant cellular processes」），但摘要的「disrupts redox homeostasis in cholinergic neurons and in DAL neurons, a critical locus for LTM consolidation」會讓讀者把「本篇量到的位置」與「本篇證明的必要位置」混在一起——後者來自 Chen 等 2012，不是本篇。

**主張四：鉛把一個「指令性的 H₂O₂ 訊號」變成「持續的氧化雜訊」。** 這是討論節的核心模型，作者引 Rabah 等 2025 的星狀膠細胞→神經元 H₂O₂ 級聯與自己的 Hsu 等 2025（Rrp1／APE1）把路線補完，提出 Pb 可能干擾一條類似 Prx–Trx–Rrp1 的氧化還原級聯。**論文用的字是 "may"、"likely"、"could"，本頁照抄這個分寸：這是一個有明確實驗設計意涵的假說，不是本篇的結果。** 本篇沒有操作過 Prx、Trx 或 Rrp1 中的任何一個。

**主張五：所用劑量是亞致死的。** 作者引 Akins 等 1992（ref 35）的果蠅幼蟲醋酸鉛 LC50 ＝ 6.60 ± 0.64 mM，指出本篇用的 3–250 µM 遠低於它——以上限 250 µM 計算是 LC50 的約 **3.8%**，行為實驗常用的 10 µM 則約 **0.15%**。配合「沒有明顯致死或腦形態異常」（補充圖 S1C）與「學習與 ARM 不受影響」，這一條用來擋掉「泛泛毒性」的解釋是合理的。**但 LC50 是幼蟲的急性致死劑量，與成蟲慢性暴露不是同一個座標**，論文沒有說明這個換算的限制。

**作者自陳的限制**（Limitations of the Study 一節）：(1) 抗氧化劑的救援應謹慎解讀，因為某些抗氧化劑也會結合金屬；(2) 硝酸消化後的 ICP-MS 量的是**總鉛**，分不出游離、蛋白質結合或螯合劑結合的形態；(3) 以上兩點的反駁是「救援效力與預期的鉛結合能力不相關」，且 MT 不是典型螯合劑。另在討論中：(4) Pb²⁺ 直接干擾 roGFP2 的可能性不高，因為 Pb²⁺ 不像某些過渡金屬會讓 roGFP2 產生可偵測的比值反應——**依據是 Rosenbaum & Carlson 2022，一篇 bioRxiv 預印本（ref 40），未經同儕審查**。

### 五、問題與限制

1. **「ARM 不受影響」是在低基線上得到的陰性結果。** 圖 1C 的 10xM 對照組 PI 約 11.5，已經與鉛暴露後 10xS 組的約 10.0 相當；10xM 兩組的 n ＝ 8，而 10xS 兩組的 n ＝ 20。論文沒有報告這一格的檢定力或效應量下界。
2. **全篇沒有任何檢定力分析或效應量下界。** 本頁對正文與 SI 全文跑 `grep -iE 'power|blind|randomi|effect size'`：`blind`、`randomi`、`effect size` 零命中；`power` 命中兩次，**但兩次都是 "a powerful model" / "a powerful framework" 這種修辭用法**，沒有一處指統計檢定力。而本篇至少有三個關鍵結論建立在陰性結果上：立即學習不變、ARM 不變、EGCG 不改變腦鉛累積（補充圖 S1B）。**第三項還要再打一個折**：S1B 裡加 30 µM EGCG 的點估計由約 0.185 掉到約 0.09（約一半）才被判為 ns，而該組 n ＝ 3。
3. **⚠️ 圖 1D 與正文對不上。** 正文寫 100–250 µM 的腦鉛累積呈劑量依賴上升，圖上只有 250 µM 帶 \*\*。而行為與影像實驗用的鉛濃度全在 100 µM 以下。
4. **「劑量依賴」只成立於曲線的前段。** 圖 1A 在 10–250 µM 之間幾乎持平；圖 3A 在 30–100 µM 之間亦然。論文兩處都寫 "in a dose-dependent manner"。
5. **圖 3B 的 CXM 組缺少鑑別力。** 只餵 CXM（無鉛）就把 PI 壓到約 2.6，與「鉛＋EGCG＋CXM」的約 2.3 相同，所以這一格分不出「EGCG 的救援需要新蛋白質合成」與「35 mM CXM 會廢掉任何 10xS 長期記憶」。需要的對照是一個只部分抑制的 CXM 劑量，本篇沒有。
6. **「EGCG 把蛋白質合成救回接近對照值」在兩條報告品系上的程度差兩倍**（*per* 約 78%、*CaMKII* 約 38%；78 ÷ 38 ≈ 2.05），而圖 5 沒有對「鉛＋EGCG vs 溶媒」做過檢定。正文以 "In both reporter lines" 併述。
7. **KAEDE 讀數是 I488/I543 的比值，兩個通道的絕對值沒有分別報告**，所以「新合成變少」與「既有蛋白質的量或留存變了」分不開。鉛組的 ΔF 為負值（*per* 約 −45%）這件事論文未處理。
8. **影像與行為的 EGCG 劑量相差約八倍**（250 µM vs 30 µM），而補充圖 S5A 顯示 500 µM 會損害長期記憶。兩個讀數因此不是在同一個藥理條件下取得的。
9. **PI 公式的符號方向與全部圖上的正值對不上**，且 SI 未定義 N_CS+ 的意義；**電擊的下數與脈衝長度完全沒有交代**（只有「65 V ... for 60 s」）。
10. **圖 3A 是三個獨立系列的合併**（補充圖 S6），10 µM 與 100 µM 兩組各自只來自一個系列、而且是不同的系列，卻被放進同一次單因子 ANOVA。論文宣告合併規則與「未依結果取捨」，但沒有報告批次效應。
11. **論文完全沒有交代實驗果蠅的性別**（正文與 SI 的 `sex`／`female` 皆零命中），也沒有盲測或隨機分派的敘述。
12. **（本頁稽核出來、論文自己沒處理的一條，也是本頁認為最核心的一條）全篇沒有在 DAL 神經元內部做過任何操作。** 鉛是整隻果蠅餵的，四種抗氧化劑也是整隻果蠅餵的；**論文沒有只在 DAL 裡製造氧化壓力，也沒有只在 DAL 裡清除活性氧**。因此「DAL 是鉛作用的關鍵位置」這句話是由三件分開的事拼起來的：全腦乙醯膽鹼神經元的氧化上升（圖 4）、DAL 內訓練誘導的蛋白質合成下降（圖 5），以及前人（Chen 等 2012，本庫未收錄）指出的「DAL 是 LTM 鞏固的必要位置」。**沒有任何一組實驗同時證明「在 DAL 裡改變氧化還原狀態」足以改變記憶**，所以這一段在本庫只有相關性證據。已登記為 [[syn-contradictions]] 空缺 3.68。
13. **（本頁稽核）沒有氣味辨識度與電擊反應性的對照。** 本頁對正文與 SI 全文跑 `grep -iE 'acuity|reactivit|naive|naïve|locomot'`，只在 SI 參考文獻 1 的標題命中一次 `locomotor`。這兩項是 T 迷宮典範排除「聞不到」與「感覺不到電擊」的標準對照。本篇以圖 1B 的立即學習不變代替它們——那是一個合理的替代，但不等價：立即學習用的是同一套氣味與電擊，**若氣味辨識度與電擊感受度同比例下降，PI 不必然改變**。
14. **（本頁稽核）補充圖 S1 的三格裡有兩格完全沒有量化。** S1A（DCF-DA 的全腦 ROS）與 S1C（腦形態）都只有代表性影像，沒有 n、沒有統計。而 S1A 是本篇**唯一一個不靠基因編碼感測器的 ROS 量測**，也是「鉛提高腦內 ROS」這個最上游環節的唯一證據；S1C 則是「鉛沒有造成結構損傷」這個宣稱的唯一依據。兩格的結論都只寫在圖說裡（"revealed elevated ROS levels"、"does not significantly alter gross brain morphology"），圖上沒有可對應的數字。
15. **（本頁稽核出來、論文自己沒處理的一條）本篇最核心的細胞型，量到的訊號動態範圍最小，而且這一點只出現在補充圖裡。** mito-roGFP2-Orp1 在 Cha-Gal4 族群的動態範圍是 6.0（圖 4A，正文引述為「approximately sixfold」），在 G0431-Gal4 標記的 DAL 神經元是 **1.7**（補充圖 S4A）。兩個數字都印在圖上，但正文只引用前者，**從未提及後者，也沒有討論它對 S4B 那個 38% → 68% 的影響**；而 S4B 的個別細胞散點跨出 0–100% 的量程（約 −140% 到 190%），正是動態範圍不足時換算會出現的徵象。**這一條之所以重要，是因為本篇的標題與摘要都把 DAL 放在因果鏈的終點，而支撐那一段的唯一氧化還原量測就在這張補充圖裡。**
16. **（本頁稽核，較輕）補充圖 S5 與 S6 在正文中一次都沒有被引用。** 兩張圖分別承載抗氧化劑的劑量天花板（包括 500 µM EGCG 會損害 LTM 這個對解讀很重要的事實）與圖 3A 的樣本組成。讀者若只讀正文，會錯過這兩件事。

### 六、未來

**論文自陳的方向。** (1) 釐清鉛的作用在不同神經元族群與不同次細胞區間的專一性；(2) 拆解轉錄層次與轉譯層次的氧化還原調控如何互動；(3) 評估靶向抗氧化介入的長期效力與安全性。

**本庫關注的後續：這篇留下的開口，庫內現在有三處可以接。** 第一處是 [[e-dal-neuron]]——本篇與 [[s-wang-2023-forgotten-memory-retrieval]]、[[s-matsuno-2026-age-related-memory-generalization]] 三篇都碰到 DAL，**三篇的結論方向互不衝突但互不銜接**：兩篇陰性（DAL 對「忘掉的記憶」不必要、DAL 的 *klg* 對 24 小時記憶不必要），一篇正向（鉛在 DAL 造成氧化上升與合成下降）。**最直接可寫成實驗的缺口是：在 DAL 裡單獨操作氧化還原狀態（而不是全身餵藥），看 10xS 長期記憶會不會跟著變。** 第二處是 [[c-energy-metabolism-memory]]——庫內現在有三種與粒線體有關的讀數（丙酮酸通量、NAD(P)H 自由比例、粒線體 H₂O₂），三者兩兩不可換算，而本篇是其中唯一一篇有**藥理雙向操作**（DA／DTT 離體驗證）的。第三處是 [[c-arm-asm]]——本篇用訓練協定而不是冷休克來定義 ARM，是庫內第五種用法，也是第一種不涉及冷休克的用法。

**尚未被回答的。** (1) 鉛在 DAL 神經元裡是否足夠——也就是只在 DAL 製造氧化壓力會不會重現記憶缺損；(2) 鉛是否真的干擾了 Rabah 等 2025 那條星狀膠細胞→神經元的 H₂O₂ 級聯（本篇沒有碰過膠細胞）；(3) 鉛在細胞內的落點——ICP-MS 量的是總鉛，本篇沒有任何次細胞層次的鉛定位；(4) 為什麼圖 5 的鉛組 ΔF 掉到負值，也就是訓練在鉛暴露的果蠅身上是否主動壓低了 DAL 的 488/543 比值；(5) ARM 在更大的樣本與更高的基線下是否真的不受影響。

---

## 圖

> 本篇為 CC BY-NC-ND 4.0（禁止改作），**以下六張圖一律整張原樣重製**：不裁分格、不改色、不加標註。要談某一格就在正文指名（例如「圖 3B 第二根柱」）。前五張是正文主圖，第六張是補充圖 S4——**它是全篇唯一一張在 DAL 神經元裡量氧化還原的圖，卻只出現在補充資料裡**（見「問題與限制」第 12 條）。

### 圖 1

![Figure 1：終生鉛暴露選擇性損害長期記憶，學習與抗麻醉記憶不受影響](../../assets/hsu2026-fig1.jpg)

<small>圖片出處：Hsu, C.-T., Lu, T.-W., Yang, Y.-T. et al. *PNAS* 123(45):e2612578123 (2026)，Figure 1。© 2026 作者，依 CC BY-NC-ND 4.0 授權非商業重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13752334/)。</small>

> **原圖說（Fig. 1）：** Lifetime Pb²⁺ exposure selectively impairs LTM while sparing learning and ARM. (*A*) Continuous Pb²⁺ exposure (0 to 250 μM) from embryo to adult reduces 1-d memory after spaced training (10xS) in a dose-dependent manner in wild-type flies. (*n* = 8). (*B*) Learning performance is unchanged following exposure to 100 μM Pb²⁺. (*n* = 8). (*C*) Exposure to 100 μM Pb²⁺ selectively impairs 1-d memory after 10xS (*n* = 20) but not massed training (10xM; *n* = 8). (*D*) Whole-brain Pb levels in adults exposed to 0 to 250 μM Pb²⁺, quantified by ICP-MS. (*n* = 7,7,4). Data are presented as mean ± SEM. One-way ANOVA was used for multiple-group comparisons (*A* and *D*); two-tailed *t* tests were used in (*B* and *C*). \**P* < 0.05, \*\**P* < 0.01, \*\*\**P* < 0.001, \*\*\*\**P* < 0.0001; ns, not significant.

**圖說中譯：** 終生鉛暴露選擇性損害長期記憶，而學習與抗麻醉記憶不受影響。(A) 自胚胎至成蟲持續暴露於 0–250 µM 鉛，使野生型果蠅間隔訓練（10xS）後的 1 日記憶呈劑量依賴下降（n ＝ 8）。(B) 暴露於 100 µM 鉛後學習表現不變（n ＝ 8）。(C) 暴露於 100 µM 鉛選擇性損害 10xS 後的 1 日記憶（n ＝ 20），但不影響集中訓練（10xM；n ＝ 8）後的 1 日記憶。(D) 以 ICP-MS 定量暴露於 0–250 µM 鉛的成蟲全腦鉛含量（n ＝ 7,7,4）。資料為平均值 ± 標準誤。多組比較用單因子 ANOVA（A、D），B 與 C 用雙尾 t 檢定。

**解讀：**

- **A 格的劑量反應在 30 µM 就到底了。** 四個最高濃度（10、30、100、250 µM）的平均值分別是約 11.3、7.4、6.8、7.4——**在二十五倍的濃度跨度上幾乎沒有再下降**。圖說寫的 "in a dose-dependent manner" 只描述得了 0–30 µM 這一段。這一點對解讀其他圖很重要：圖 2 的抗氧化劑實驗用 10 µM 與 100 µM 兩種鉛濃度，而**這兩個濃度在 A 格上造成的缺損差別不大**（11.3 對 6.8）。
- **3 µM 那一根不是安全證據。** 它的平均值已經降到對照組的一半（約 12.3 對 24.8），卻標 ns。以 n ＝ 8 與圖上可見的散布（該組有一個點落在 −12 附近）來看，**這是一個偵測不到、而不是不存在的效果**。
- **C 格是全篇的樞紐，而它的兩個對照組不在同一個高度。** 10xS 的對照約 27.9，10xM 的對照只有約 11.5。**鉛把 10xS 壓到約 10.0，已經和 10xM 的對照一樣低**；若鉛對 ARM 也有同等比例的效果，10xM 組會掉到約 4，而該格 n ＝ 8。這張圖無法回答「ARM 真的完全不受影響」還是「這個設計看不到 ARM 的下降」。
- **D 格與正文不符，而且與其他所有實驗的劑量脫節。** 圖上只有 250 µM 帶 \*\*，正文卻寫 100–250 µM 呈劑量依賴上升。**全篇除 A、D 兩格之外的行為與影像實驗用的鉛濃度都 ≤100 µM**，而在 100 µM 這一格，腦鉛的上升（約 0.030 → 0.063 ng/ml，約 2.1 倍）沒有達到顯著。也就是說，「鉛確實進到腦裡」這一環在實際使用的劑量上是缺的。
- **縱軸單位 ng/ml 指的是消化稀釋液的濃度。** SI 給了「每組 24 顆腦、60% HNO₃ 消化後稀釋到 4%」，但沒給最終體積，**所以這三個數字無法換算成每顆腦的鉛量，也無法與哺乳類文獻的血鉛／腦鉛值對照**。
- **B 格的縱軸最高到 100，其餘三格最高到 50 或 0.4。** 學習成績（約 70）與 1 日記憶（約 25）本來就不在同一個量級，但四格並排時容易讓人誤以為「學習沒受影響」是一個比「記憶受影響」更大的效果。

### 圖 2

![Figure 2：四種抗氧化劑共同給藥都能防止鉛造成的長期記憶缺損](../../assets/hsu2026-fig2.jpg)

<small>圖片出處：Hsu, C.-T., Lu, T.-W., Yang, Y.-T. et al. *PNAS* 123(45):e2612578123 (2026)，Figure 2。© 2026 作者，依 CC BY-NC-ND 4.0 授權非商業重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13752334/)。</small>

> **原圖說（Fig. 2）：** Antioxidants prevent Pb²⁺-induced LTM deficits. Lifetime exposure to Pb²⁺ impairs 1-d memory after 10xS training in wild-type flies, and this deficit is prevented by antioxidant cotreatment. (*A*) 2.5 to 5 mM NAC restores 1-d memory in flies exposed to 100 μM Pb²⁺. (*n* = 16,12,8,12,8). (*B*–*D*) 30 μM astaxanthin (Ast) (*B*) (*n* = 12), 400 μM resveratrol (Res) (*C*) (*n* = 18,14,16,16), and 30 μM EGCG (*D*) (*n* = 8) each significantly restore 1-d memory deficits in flies exposed to 10 μM Pb²⁺. Data are presented as mean ± SEM. One-way ANOVA was used for all comparisons. \**P* < 0.05, \*\**P* < 0.01, \*\*\**P* < 0.001, \*\*\*\**P* < 0.0001; ns, not significant.

**圖說中譯：** 抗氧化劑防止鉛造成的長期記憶缺損。野生型果蠅終生暴露於鉛會損害 10xS 訓練後的 1 日記憶，共同給予抗氧化劑可以防止這個缺損。(A) 2.5 至 5 mM 乙醯半胱胺酸（NAC）使暴露於 100 µM 鉛的果蠅 1 日記憶恢復（n ＝ 16,12,8,12,8）。(B–D) 30 µM 蝦紅素（B；n ＝ 12）、400 µM 白藜蘆醇（C；n ＝ 18,14,16,16）與 30 µM EGCG（D；n ＝ 8），各自都顯著恢復暴露於 10 µM 鉛的果蠅的 1 日記憶缺損。資料為平均值 ± 標準誤，所有比較皆用單因子 ANOVA。

**解讀：**

- **A 格對的是 100 µM 鉛，B–D 格對的是 10 µM 鉛。** 圖說有寫，但四格並排很容易被當成四種藥的平行比較。**SI 的方法節明確禁止這種讀法**：「These conditions were optimized independently and therefore do not permit direct comparison of antioxidant potency or Pb²⁺-binding capacity.」理由是 NAC 即使在毫莫耳濃度也不影響長期記憶，所以被拿去對付較高的鉛濃度，其餘三種則依各自的耐受性與救援表現定劑量。**這一句只在補充資料裡，正文沒有。**
- **四格的縱軸都不一樣**（A 到 50、B 到 60、C 到 50 且下探 −30、D 到 40）。同一根約 20 的柱子在四格裡的視覺高度不同；比較各格的救援幅度時必須讀刻度，不能看柱高。
- **把救援幅度換算成對照組的百分比**（論文沒有並列這組數字）：NAC 2.5 mM 約 76%、NAC 5 mM 約 88%、蝦紅素約 91%、白藜蘆醇約 85%、EGCG 約 84%。**五個數字落在 76–91% 的窄帶內**——但依上一條，這個並列只能當成「各自都回到接近對照」的描述，不能當成效力排序。
- **C 格的白藜蘆醇單獨組（約 15）明顯低於對照組（約 23），而圖上沒有標記這一對。** 補充圖 S5C 另外測過：100 與 400 µM 白藜蘆醇單獨餵都不顯著影響 10xS 後的 1 日記憶。**所以這一格的低值在統計上沒有被判為下降，但讀者看圖時會注意到它；論文正文沒有提。**
- **C 格的散布明顯大於其他三格**（鉛組有兩個點落在 −10 與 −21 附近，縱軸因此下探到 −30）。同一格的鉛組 n ＝ 14，而 D 格的鉛組 n ＝ 8 卻給出 \*\*\*\* ——**顯著性的強弱在這裡主要由散布決定，不是由樣本數決定。**

### 圖 3

![Figure 3：成蟲期鉛暴露損害依賴蛋白質合成的長期記憶，抗氧化劑可救回](../../assets/hsu2026-fig3.jpg)

<small>圖片出處：Hsu, C.-T., Lu, T.-W., Yang, Y.-T. et al. *PNAS* 123(45):e2612578123 (2026)，Figure 3。© 2026 作者，依 CC BY-NC-ND 4.0 授權非商業重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13752334/)。</small>

> **原圖說（Fig. 3）：** Adult-specific Pb²⁺ exposure impairs protein synthesis-dependent LTM and is rescued by antioxidants. (*A*) Three-day Pb²⁺ (10 to 100 μM) exposure impairs 1-d memory after 10xS training in a dose-dependent manner in wild-type flies. (*n* = 30,8,21,8). (*B*) Cotreatment with EGCG prevents Pb²⁺-induced LTM deficits, and this rescue is abolished by CXM, indicating a requirement for de novo protein synthesis. Adult flies were fed 30 μM Pb²⁺ and/or 30 μM EGCG for 3 d; on the final day, flies were treated with or without 35 mM CXM, trained with 10xS and tested for 1-d memory. (*n* = 13,9,13,13,9). (*C*) Posttreated EGCG rescues Pb²⁺-induced LTM deficits. Adult flies were fed 30 μM Pb²⁺ for 3 d; then, flies were treated with or without 30 μM EGCG (E.) alone for 1 d, trained with 10xS, and tested for 1-d memory. (*n* = 9). (*D*) Posttreated MT rescues Pb²⁺-induced LTM deficits. Adult flies were fed 30 μM Pb²⁺ for 3 d; then, flies were treated with or without 30 μM MT (M.) alone for 1 d, trained with 10xS, and tested for 1-d memory. (*n* = 9). Data are presented as mean ± SEM. One-way ANOVA was used for all comparisons. \**P* < 0.05, \*\**P* < 0.01, \*\*\**P* < 0.001, \*\*\*\**P* < 0.0001; ns, not significant.

**圖說中譯：** 成蟲期專一的鉛暴露損害依賴蛋白質合成的長期記憶，抗氧化劑可救回。(A) 三天的鉛暴露（10–100 µM）使野生型果蠅 10xS 後的 1 日記憶呈劑量依賴下降（n ＝ 30,8,21,8）。(B) 共同給予 EGCG 可防止鉛造成的長期記憶缺損，而這個救援被 CXM 廢除，顯示需要新生蛋白質合成。成蟲餵 30 µM 鉛與／或 30 µM EGCG 三天；最後一天再給或不給 35 mM CXM，然後 10xS 訓練並測 1 日記憶（n ＝ 13,9,13,13,9）。(C) 事後給 EGCG 救回鉛造成的長期記憶缺損。成蟲先餵 30 µM 鉛三天，再給或不給 30 µM EGCG（E.）單獨一天，然後 10xS 訓練並測 1 日記憶（n ＝ 9）。(D) 事後給 MitoTEMPO（MT）同樣救回缺損；流程同 C，MT 30 µM（n ＝ 9）。資料為平均值 ± 標準誤，所有比較皆用單因子 ANOVA。

**解讀：**

- **B 格的第二根柱（只餵 CXM、沒有鉛）是這一格能不能推論的關鍵，而圖說沒有提它。** 它的 PI 約 2.6，與第五根（鉛＋EGCG＋CXM）的約 2.3 實質相同。**所以「這個救援被 CXM 廢除」與「35 mM CXM 把任何 10xS 長期記憶都廢除」在這一格的資料上分不開。** 圖說接的那句 "indicating a requirement for de novo protein synthesis" 成立，但它陳述的是長期記憶本來就成立的性質，不是關於 EGCG 作用機制的新資訊。要讓這一格有鑑別力，需要一個只部分抑制的 CXM 劑量。
- **第二根柱同時也是本庫目前唯一一筆「35 mM CXM 對正常 10xS 長期記憶的效果」的直接數據**：24.3 → 2.6。庫內另外三篇用同濃度 CXM 的來源（[[s-wang-2023-forgotten-memory-retrieval]]、[[s-ullah-2025-contradictory-memory]]、[[s-jones-2025-memory-transcriptome-time-course]]）各自的設計都沒有這一組，見 [[e-cycloheximide]]。
- **A 格的 n 是合併出來的，而合併的方式讓兩個劑量組落在不同系列。** 補充圖 S6 列出三個獨立系列：S6A（0 與 100 µM，n ＝ 9、8）、S6B（0 與 30 µM，n ＝ 13）、S6C（0、10、30 µM，各 8）。驗算：對照 9＋13＋8 ＝ 30 ✓、10 µM ＝ 8（只在 S6C）✓、30 µM 13＋8 ＝ 21 ✓、100 µM ＝ 8（只在 S6A）✓。**所以 A 格那一次 ANOVA 裡，10 µM 組與 100 µM 組來自兩個不同的系列，彼此之間沒有共同的場次對照。**
- **C 與 D 兩格的縱軸到 60，A 與 B 到 40。** C、D 兩格的四根柱實際高度與 B 格的第一、四根相近（約 20–25），但視覺上矮了一截。
- **D 格是全篇因果論證裡最有力的一步，而它的顯著性最弱。** MitoTEMPO 是以三苯基膦基團靶向粒線體的抗氧化劑，不是典型的鉛螯合劑，所以它的事後救援難以用「把鉛抓走」解釋——這正是作者在限制節用來反駁螯合解釋的依據。但 D 格的救援只標 \*（C 格的 EGCG 是 \*\*），而且 D 格鉛組的 PI（約 8.0）比 C 格鉛組（約 4.2）高了近一倍，**兩格的起點不同**。
- **四格左上角的時間軸都從「18」開始，而「18」的意義正文與 SI 都沒有交代。** SI 只寫果蠅養在 25 ± 1 °C 或 18 ± 1 °C；※ 推論：這個 18 指的是暴露前的飼養溫度 18 °C，依據是 SI 唯一出現 18 的地方就是飼養溫度。**但論文沒有明說，也沒有在任何一處說明哪些實驗用 25 °C、哪些用 18 °C**：？待查。

### 圖 4

![Figure 4：EGCG 降低鉛造成的腦內粒線體氧化](../../assets/hsu2026-fig4.jpg)

<small>圖片出處：Hsu, C.-T., Lu, T.-W., Yang, Y.-T. et al. *PNAS* 123(45):e2612578123 (2026)，Figure 4。© 2026 作者，依 CC BY-NC-ND 4.0 授權非商業重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13752334/)。</small>

> **原圖說（Fig. 4）：** EGCG reduces Pb²⁺-induced mitochondrial oxidation in the brain. (*A*) Validation of the mitochondrial redox sensor in *Cha>mito-roGFP2-Orp1* flies. Dissected brains were treated with 25 mM DA or 25 mM DTT, followed by 25 mM NEM, and imaged by confocal microscopy with 405 nm (oxidized) and 488 nm (reduced) excitation. A dynamic range of 6.0, calculated as DA(405/488)/DTT(405/488), was observed 10 min after treatment. (Scale bar, 100 μm.) (*n* = 17,8,8). (*B*) Cotreatment with EGCG suppresses Pb²⁺-induced mitochondrial oxidation. Adult *Cha>mito-roGFP2-Orp1* flies were fed 100 μM Pb²⁺ with or without 250 μM EGCG for 3 d. Brains were dissected and immediately imaged to assess mitochondrial redox state by the 405/488 fluorescence ratio. (*n* = 9,9,7,7). (*C*) Posttreatment with EGCG reverses Pb²⁺-induced mitochondrial oxidation. Adult *Cha>mito-roGFP2-Orp1* flies were first exposed to 100 μM Pb²⁺ for 3 d and then treated with or without 250 μM EGCG alone for 1 d, before brain dissection and imaging. (*n* = 8). (Scale bar, 100 μm.) Data are presented as mean ± SEM. One-way ANOVA was used for all comparisons. \**P* < 0.05, \*\**P* < 0.01, \*\*\**P* < 0.001, \*\*\*\**P* < 0.0001; ns, not significant.

**圖說中譯：** EGCG 降低鉛造成的腦內粒線體氧化。(A) 在 *Cha>mito-roGFP2-Orp1* 果蠅中驗證粒線體氧化還原感測器。解剖後的腦以 25 mM 二醯胺（DA）或 25 mM 二硫蘇糖醇（DTT）處理，再以 25 mM NEM 處理，用共軛焦顯微鏡以 405 nm（氧化態）與 488 nm（還原態）激發成像。處理後 10 分鐘測得動態範圍 6.0，算法為 DA(405/488) ÷ DTT(405/488)。比例尺 100 µm（n ＝ 17,8,8）。(B) 共同給予 EGCG 抑制鉛造成的粒線體氧化。成蟲餵 100 µM 鉛，加或不加 250 µM EGCG，共三天；解剖後立即成像，以 405/488 螢光比值評估粒線體氧化還原狀態（n ＝ 9,9,7,7）。(C) 事後給予 EGCG 逆轉鉛造成的粒線體氧化。成蟲先暴露於 100 µM 鉛三天，再給或不給 250 µM EGCG 單獨一天，然後解剖成像（n ＝ 8）。比例尺 100 µm。資料為平均值 ± 標準誤，所有比較皆用單因子 ANOVA。

**解讀：**

- **欄位標題是一個現成的讀反陷阱。** 「488 nm (red)」的 `red` 是 **reduced（還原態）**的縮寫，而旁邊「405 nm (ox)」那一欄的影像**正好用紅色顯示**。三格（A、B、C）都這樣標。要讀對，必須記住：**綠色那一欄是還原態、紅色那一欄是氧化態，而括號裡的 red 跟顏色無關。**
- **A 格的圖說漏掉了 PBS 組。** 圖說只寫腦被「25 mM DA 或 25 mM DTT」處理，但影像有三列（PBS、DTT、DA）、長條圖也有三根。PBS 組是 A 格裡 n 最大的一組（17）。
- **⚠️ 正文說 DTT「明顯降低」比值，而圖上 DTT 沒有任何顯著性標記。** 正文的句子是「DA significantly elevated the 405/488 ratio relative to PBS controls, whereas DTT markedly reduced it」。A 格上只有 DA 帶 \*\*\*\*；**DTT（約 0.78）確實低於 PBS（約 1.02），降幅約 24%，但兩者之間沒有畫任何標記**。所以這一條指的是「缺一個檢定結果」，不是「DTT 沒有降低」——方向上論文沒有寫反。**與 DAL 的補充圖 S4A 對照更清楚**：那裡的降幅相近（1.28 → 1.00，約 22%）卻標了 \*，差別在樣本數（S4A 是 70／30，圖 4A 是 17／8）。本篇另以時間序列影片（Movies S1–S3，本頁未取得）與補充圖 S3C 記錄了 DA／DTT 的雙向反應。
- **DR 的分母是 DTT，不是 PBS。** 驗算：4.65 ÷ 0.78 ≈ 6.0 ✓，與圖上標的一致。**但若以未處理的 PBS 為分母，動態範圍只有 4.65 ÷ 1.02 ≈ 4.6。** 6.0 描述的是「完全還原到完全氧化」的理論跨幅，不是「基礎狀態到完全氧化」的可用跨幅——引用「六倍動態範圍」時要說清楚是哪一種。
- **B 與 C 兩格的 EGCG 劑量是 250 µM，而圖 2D、圖 3 的行為實驗用的是 30 µM。** 兩者相差約八倍，**而補充圖 S5A 測出 500 µM EGCG 單獨餵就會損害 10xS 後的長期記憶**。所以「EGCG 回復氧化還原平衡」與「EGCG 救回記憶」這兩個觀察，分別落在相差近一個數量級的劑量上；論文沒有在同一劑量下同時取得兩者，也沒有提這件事。
- **C 格是與行為圖 3C 協定對齊的唯一一格**（鉛三天 → 只給抗氧化劑一天 → 讀出）。這一對是本篇最乾淨的行為—生理對照。B 格則對應圖 3B 的共同給藥。
- **A 格的比例尺是 100 µm、影像是整顆腦**，所以這一格量的是**全腦範圍內 Cha-Gal4 標記的訊號**，不是單一細胞。B、C 兩格同樣是整顆腦。**本篇唯一的單細胞層次氧化還原量測在補充圖 S4（比例尺 10 µm）。**

### 圖 5

![Figure 5：鉛抑制 DAL 神經元中與長期記憶有關的新生蛋白質合成，EGCG 可救回](../../assets/hsu2026-fig5.jpg)

<small>圖片出處：Hsu, C.-T., Lu, T.-W., Yang, Y.-T. et al. *PNAS* 123(45):e2612578123 (2026)，Figure 5。© 2026 作者，依 CC BY-NC-ND 4.0 授權非商業重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13752334/)。</small>

> **原圖說（Fig. 5）：** Pb²⁺ suppresses LTM-associated de novo protein synthesis in DAL neurons, rescued by EGCG. (*A*) EGCG prevents Pb²⁺-induced suppression of *per*-driven de novo protein synthesis after 10xS. (*n* = 8). (*B*) EGCG prevents Pb²⁺-induced suppression of *CaMKII*-driven de novo protein synthesis after 10xS. (*n* = 15,12,18,13). Adult *per>KAEDE* (*A*) or *CaMKII>KAEDE* (*B*) flies were fed 30 μM Pb²⁺ and/or 30 μM EGCG, or left untreated. Flies were irradiated with UV-LED light for 24 h to photoconvert preexisting green KAEDE to red, then subjected to 10xS training; brains were dissected 1 d later for confocal imaging. Newly synthesized KAEDE (green), driven by the *per* or *CaMKII* promoter, was visualized with 488 nm excitation, and preexisting red KAEDE with 543 nm excitation. Data are presented as mean ± SEM. One-way ANOVA was used for all comparisons. \**P* < 0.05, \*\**P* < 0.01, \*\*\**P* < 0.001, \*\*\*\**P* < 0.0001; ns, not significant.

**圖說中譯：** 鉛抑制 DAL 神經元中與長期記憶有關的新生蛋白質合成，EGCG 可救回。(A) EGCG 防止鉛對 10xS 後 *per* 驅動之新生蛋白質合成的抑制（n ＝ 8）。(B) EGCG 防止鉛對 10xS 後 *CaMKII* 驅動之新生蛋白質合成的抑制（n ＝ 15,12,18,13）。成蟲 *per>KAEDE*（A）或 *CaMKII>KAEDE*（B）果蠅餵 30 µM 鉛與／或 30 µM EGCG，或不給藥。以 UV-LED 照射 24 小時把既有的綠色 KAEDE 光轉換成紅色，接著進行 10xS 訓練；一天後解剖成像。新合成的 KAEDE（綠，由 *per* 或 *CaMKII* 啟動子驅動）以 488 nm 激發觀察，既有的紅色 KAEDE 以 543 nm 激發觀察。資料為平均值 ± 標準誤，所有比較皆用單因子 ANOVA。

**解讀：**

- **「救回接近對照值」在兩條品系上差了兩倍。** *per* 組是約 180 對約 230（**約 78%**），*CaMKII* 組是約 68 對約 178（**約 38%**）。正文寫的是 "In both *per>kaede* and *CaMKII>kaede* reporter lines... Cotreatment with EGCG (30 μM) restored green KAEDE levels to near control values"。**以 B 格而言，「接近對照值」是一個過強的描述。**
- **而且圖上沒有檢定「鉛＋EGCG vs 溶媒」。** 兩格畫出來的顯著性括號都只有「溶媒 vs 鉛」與「鉛 vs 鉛＋EGCG」兩對。**「回到接近對照」這個宣稱在圖上沒有對應的統計結果**——它需要的是一個不顯著的對照比較，而那個比較沒有做（或沒有畫出來）。
- **鉛組的 %ΔF/F₀ 是負的**（*per* 約 −45%，*CaMKII* 約 −15%）。依 SI 的公式 ΔF ＝ %(F − F̄₀)/F̄₀，F̄₀ 取的是**同處理未受訓組**的平均，所以負值表示**受訓的鉛果蠅，其 488/543 比值低於未受訓的鉛果蠅**。「訓練誘導的合成被抑制」只能解釋到零；論文沒有處理為什麼會掉到零以下。
- **讀數是比值，而兩個通道的絕對值沒有分別報告。** 影像那一側看得出線索：A 格「Pb」那一列的未受訓 543 nm（紅）影像，**白色虛線圈出的細胞本體面積明顯大於「Vehicle」列**（※ 推論，依據是圈線形狀與所佔像素；**亮度在本頁可得的印刷解析度下無法可靠判讀，故不據此立論**）。由於 F ＝ I488/I543，**543 通道的變化會直接改變這個指標**，而「新合成變少」與「既有 KAEDE 的留存或轉換變了」在比值上長得一樣。論文只報了比值。
- **兩格的縱軸不同（A 到 600、B 到 800），而 B 格的樣本數大得多卻顯著性較弱。** A 格 n ＝ 8 給出 \*\*\*\*／\*\*\*\*，B 格 n ＝ 15,12,18,13 只給出 \*\*／\*\*。**這是散布差異，不是效果大小差異**：B 格溶媒組的個別點從約 −50 散到約 610。引用時不要把「*CaMKII* 的證據比較弱」誤讀成「*CaMKII* 的效果比較小」。
- **⚠️ 同一組對照在三個地方有三種叫法。** 圖上那一列標 `Vehicle`，圖說寫 "or left untreated"（或不給藥），正文寫 "or vehicle"（或溶媒）。「完全不給藥」與「給了不含藥的溶媒」是兩種不同的對照，而本篇沒有說明實際做的是哪一種：單篇自身不一致，不需裁決。
- **影像列的圈選是白色虛線畫出來的 DAL 細胞本體**，每格只有一顆。**本篇沒有說明每隻果蠅取左右哪一顆、或兩顆都取**，n 的單位（細胞數還是果蠅數）在圖說與 SI 都沒有定義：？待查。

### 補充圖 S4

![Supplementary Figure S4：鉛暴露改變 DAL 神經元的粒線體過氧化氫濃度](../../assets/hsu2026-figS4.jpg)

<small>圖片出處：Hsu, C.-T., Lu, T.-W., Yang, Y.-T. et al. *PNAS* 123(45):e2612578123 (2026)，SI Appendix, Fig. S4。© 2026 作者，依 CC BY-NC-ND 4.0 授權非商業重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13752334/)。</small>

> **原圖說（Fig. S4）：** Pb²⁺ exposure alters mitochondrial H₂O₂ levels in DAL neurons. (*A*) Brains from *G0431>mito-roGFP2-Orp1* flies were dissected and treated with 25 mM DTT or 25 mM DA for 10 min to assess redox sensitivity. Brains were then incubated in 25 mM NEM, mounted between coverslips, and imaged under confocal microscopy using 405 nm and 488 nm excitation for oxidized and reduced signals, respectively. Scale bars, 10 μm. (*n* = 70,30,36). (*B*) *G0431>mito-roGFP2-Orp1* flies were unexposed or treated with 100 μM Pb²⁺. Brains were dissected and imaged immediately by confocal microscopy using 405 nm and 488 nm excitation to detect oxidized and reduced mitochondrial *roGFP2-Orp1* states in DAL neurons. Scale bars, 10 μm. (*n* = 70,48). Bars represent mean ± SEM; one-way ANOVA was used for (*A*), and a two-tailed *t*-test was used for (*B*): \**P* < 0.05, \*\**P* < 0.01, \*\*\**P* < 0.001, \*\*\*\**P* < 0.0001, ns = not significant.

**圖說中譯：** 鉛暴露改變 DAL 神經元的粒線體過氧化氫濃度。(A) *G0431>mito-roGFP2-Orp1* 果蠅的腦解剖後以 25 mM DTT 或 25 mM DA 處理 10 分鐘，以評估氧化還原敏感度；接著泡入 25 mM NEM，夾在蓋玻片之間，以共軛焦顯微鏡分別用 405 nm 與 488 nm 激發偵測氧化態與還原態訊號。比例尺 10 µm（n ＝ 70,30,36）。(B) *G0431>mito-roGFP2-Orp1* 果蠅未暴露或以 100 µM 鉛處理；腦解剖後立即以共軛焦顯微鏡用 405 nm 與 488 nm 激發成像，偵測 DAL 神經元中粒線體 roGFP2-Orp1 的氧化態與還原態。比例尺 10 µm（n ＝ 70,48）。長條為平均值 ± 標準誤；A 用單因子 ANOVA，B 用雙尾 t 檢定。

**解讀：**

- **這張圖是全篇唯一在 DAL 神經元裡量氧化還原的圖，卻在補充資料裡。** 本篇的標題、摘要與 Significance 欄都把 DAL 放在因果鏈的終點（「disrupts redox homeostasis in... DAL neurons」），而支撐那一句的量測就是這張圖的 B 格。
- **感測器在 DAL 裡的動態範圍是 1.7，在乙醯膽鹼神經元族群裡是 6.0。** 兩個數字都印在各自的圖上（A 格「DR = 1.7」、圖 4A「DR = 6.0」），**而正文只引用了 6.0 那個，從未提到 1.7**。差距約 3.5 倍。這直接決定 B 格那個「38% → 68%」有多少解析度可用。
- **兩個細胞群的基礎氧化程度差三倍。** Cha 族群的溶媒組約 12%（正文明給），DAL 的溶媒組約 38%（B 格）；而鉛暴露後兩者都落在約 67–68%。**同一個終點、不同的起點**，所以倍率分別是約 5.6 倍與約 1.8 倍。論文把兩者併述為「elevates mitochondrial oxidative stress in cholinergic neurons and DAL neurons」，沒有區分幅度。
- **B 格的散點跨出了縱軸標示的量程。** 縱軸是「Oxidation degree (%)」，依定義應在 0–100% 之間，而個別細胞的點從約 −140% 散到約 190%。**這是動態範圍不足時，由 405/488 比值換算回百分比會出現的徵象。** 論文沒有說明換算時完全氧化／完全還原的端點取自哪一組（A 格的 DA 與 DTT？另一批？），也沒有討論出界值；**SI 的方法節在這裡還斷了一句**——「The oxidation degree (%) was calculated **with the following methods** as described by Morgan et al (8).」之後直接換下一個小標，承諾的方法一字未出現：？待查。
- **⚠️ 正文描述這一格時寫的是「a significant increase in the 405/488 ratio」，而圖上畫的是換算後的氧化程度（%）。** 兩者不是同一個量（後者是前者經過端點校正後的轉換），⚠️ 單篇自身不一致，不需裁決。
- **A 格的 DTT 相對 PBS 帶 \***，這與圖 4A 的 Cha 族群（DTT 無標記）方向一致但顯著性相反。**所以「DTT 把比值壓下去」這件事，在 DAL 有統計支持，在 Cha 族群沒有**——而正文對兩者用的是同一句描述。
- **A 格影像列的 DA 那一列，488 nm（還原態、綠）訊號明顯較暗、圈選面積也較小**，與 PBS、DTT 兩列不同。圈選是人工畫的虛線，面積差異會影響平均強度；論文沒有說明圈選的方法或是否固定面積：？待查。

---

## 相關

- [[numbers]] — 本篇貢獻的數字：終生與成蟲期鉛暴露的劑量反應（PI）、腦鉛的 ICP-MS 值、四種抗氧化劑的回復幅度、粒線體氧化程度（Cha 與 DAL 兩套）、DAL 的新生 KAEDE ΔF，以及感測器在兩個細胞群的動態範圍（6.0 與 1.7）
- [[e-dal-neuron]] — 本次新開。本篇是庫內第一篇在 DAL 裡實際量到東西的來源
- [[e-g0431-gal4]] — 本次新開。本篇與 [[s-matsuno-2026-age-related-memory-generalization]] 共用的 DAL 驅動品系
- [[e-cycloheximide]] — 本次新開。庫內四篇都用 35 mM，而餵食窗與溶媒各不相同；本篇是唯一給出「只餵藥」那一組的
- [[c-memory-consolidation]] — 本篇以訓練協定把「需要蛋白質合成的記憶」與「不需要的」分開，並把干擾點放在鞏固期
- [[c-arm-asm]] — 本篇以 10xM 定義 ARM、不施冷休克，是庫內第五種用法、第一種不涉及冷休克的
- [[c-spaced-training]] — 10xS（循環間隔 15 分鐘）對 10xM
- [[c-performance-index]] — 本篇的 PI 公式符號方向與圖上正值對不上
- [[c-energy-metabolism-memory]] — 本篇是庫內第三種與粒線體有關的讀數
- [[e-t-maze]]、[[e-canton-s]] — 行為裝置與野生型品系
- [[s-tully-1985-classical-conditioning]] — 本篇的行為程序引它（ref 20）
- [[s-barnstedt-2016-kc-cholinergic]] — 本篇引它（ref 17）支持「乙醯膽鹼神經元在學習記憶中的中心角色」
- 待開頁面：`c-oxidative-stress-memory`、`e-rogfp2-orp1`、`e-kaede`、`e-cha-gal4`、`e-per-gal4`、`e-camkii-gal4`、`e-egcg`、`e-mitotempo`、`e-icp-ms`、[[e-creb]]（2026-12-10 已開頁）、`e-dlg`

## 出處

Cheng-Tzu Hsu, Te-Wei Lu, Ya-Ting Yang, Chun-Chao Chen, Yen-Hua Chiu, Jung-Hsuan Yang, Zheng-Wen Wu, Wei-Kai Cheng, Jheng-Wei Wu, Chen-Hao Shiu, Sih-Kai Chuang, Kuan-Lin Feng, Hsuan-Wen Lin, Jia-Ling Yang, Ann-Shyn Chiang. "Lead impairs long-term memory by disrupting mitochondrial redox homeostasis in *Drosophila*." *Proceedings of the National Academy of Sciences of the United States of America* 123(45): e2612578123 (2026). https://doi.org/10.1073/pnas.2612578123

**本篇為 CC BY-NC-ND 4.0 開放取用**（Copyright © 2026 the Author(s). Published by PNAS）。本頁的六張圖整張原樣重製、未經任何改作，依該授權作非商業的教學與評論使用，並逐圖標明出處與授權。本庫依規定只給全文連結、不散布 PDF。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC13752334/ 免費閱讀。原始資料另存於 Zenodo：https://doi.org/10.5281/zenodo.22241197
