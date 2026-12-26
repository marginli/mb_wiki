---
title: "Random Convergence of Olfactory Inputs in the *Drosophila* Mushroom Body"
citation: "Nature 497(7447):113–117 (2013). doi: 10.1038/nature12063 [全文（PMC 作者稿，免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC4148081/)"
created: 2026-12-02
updated: 2026-12-09
tags: [source, active, mb-odor-coding, mb-learning]
confidence: medium
---

<!-- 本機 PDF：papers/2013-Random%20Convergence%20of%20Olfactory%20Inputs%20in%20the%20Drosophila%20Mushroom%20Body.pdf -->

# Random Convergence of Olfactory Inputs in the *Drosophila* Mushroom Body

**果蠅蕈狀體中嗅覺輸入的隨機收斂**

| 項目 | 內容 |
|---|---|
| 出處 | Nature 497(7447):113–117 (2013). doi: 10.1038/nature12063 [全文（PMC 作者稿，免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC4148081/) |
| 日期 | 刊期 2013-05-02。**投稿、修訂、接受三個日期在本機這份 PDF 上沒有印出**（NIH 作者稿版，`？待查`）；PMC 版本自 2014-08-28 起開放 |
| 通訊作者 | Richard Axel（哥倫比亞大學）。**PDF 只寫 "Correspondence to: Richard Axel"，沒有印出電子郵件**（`？待查`） |
| 作者 | 共 4 人：**Sophie J.C. Caron**、**Vanessa Ruta**、**L. F. Abbott**、**Richard Axel**。無共同第一作者標示。分工欄寫明：四人共同規劃研究與撰寫論文；**Caron 與 Ruta 做實驗，Abbott 做全部統計分析**。四人中有三人與本庫其他來源重疊（見下方引言塊） |
| 機構 | 哥倫比亞大學內科與外科醫學院神經科學系、生理與細胞生物物理系、生物化學與分子生物物理系；洛克菲勒大學神經生理與行為實驗室；霍華休斯醫學研究所 |
| 資料庫 | **無。** 全部資料在 Supplementary Table 1（200 顆 KC × 嗅小球的對照表），論文沒有釋出可下載的資料庫或程式碼 |
| 補充資料 | Supplementary Figure 1–11 與 Supplementary Table 1。**全部未取得**——本機這份是 NIH 作者稿，補充檔另存於 PMC，而 PMC 擋自動下載（2026-12-02 嘗試失敗）。受影響最大的三處：S1（各嗅小球的鈕扣數，是「分布不均勻」的唯一依據）、S2／S3（α/β 與 γ 輸入分布的顯著差異）、S10／S11（奇異值分解的結果與方法靈敏度示範） |
| 編輯／審查 | *Nature* 不具名審查，未列出審查人 |

> **與本庫有關的人（四位作者中有三位）**：**Vanessa Ruta** 是本庫 [[s-cohn-2015-coordinated-neuromodulation]] 與 [[s-handler-2019-dopamine-receptor-timing]] 兩篇的通訊作者；**L. F. Abbott** 與 **Richard Axel** 都是本庫 [[s-aso-2014-mb-architecture]] 的共同作者。**本篇是本庫這條線的「上游」**：Aso 2014a 引言那句「每顆 KC 收到約 6.4 個近乎隨機的輸入」引的就是本篇（與 Murthy 2008、Butcher 2012、Gruntman & Turner 2013 並列）。
>
> 付費期刊（版權屬出版社，*Nature*／Springer Nature）。全文請由資料表「出處」列的連結到 PMC 的**作者稿**免費閱讀。**本庫不散布全文 PDF。** 本頁的圖擷取自原文，版權屬原出版社，以教學與評論目的引用，每張圖下方標明出處。PDF 首頁的使用條款原文是「Users may view, print, copy, download and text and data-mine the content in such documents, for the purposes of academic research」——**允許閱讀與文本探勘，沒有授予再散布的權利**。

---

## 為什麼重要

**本篇是本庫一句被反覆引用的話的原始出處：「Kenyon 細胞的輸入是隨機的」。** 庫內至少五頁用到這句——[[s-aso-2014-mb-architecture]] 的引言、[[c-sparse-coding]]、[[t-stereotypy-to-individualization]]、[[s-li-2020-mb-connectome]] 與 [[s-jiang-2021-heterogeneous-dopamine-model]] 的模型前提——而在本篇收錄之前，**這句話在庫內全部是二手轉述**。[[t-stereotypy-to-individualization]] 自己把這件事寫成一條缺口（「所依賴的 Murthy et al. 2008、Caron et al. 2013、Gruntman & Turner 2013 全部未收錄」）。本頁補上其中一篇。

**它的方法在今天看來仍然特別。** 2013 年沒有連結體可用。作者做的是一種手工到近乎苛刻的追蹤：在活的腦上用雙光子雷射把**單一顆** KC 點亮（光活化螢光蛋白 PA-GFP），再用玻璃電極把紅色染料一爪一爪電穿進去，讓染料逆向回傳、標出那隻爪連到哪一個嗅小球。一隻果蠅只能做一顆 KC。**200 顆 KC ＝ 200 隻果蠅、683 條追到的輸入**（實際電穿孔次數比這多，失敗與被丟棄的不計入，論文沒有給）。 今天用連結體十分鐘就能數完的事，當年是兩個人做出來的。

**而它的結論是一整串陰性結果，這正是讀它時要小心的地方。** 本篇的主張不是「找到了某種結構」，而是「找不到任何結構」：不論按感覺毛型別、氣味反應輪廓、PN 在萼部或側角的投射範圍、PN 的發育譜系、Fru 表現與否來分組，KC 收到的輸入都與洗牌後的隨機模型分不出來。**陰性結果的份量取決於檢定力，而本篇沒有報告任何檢定力分析**（`power analysis`、`sample size` 等詞全文零命中；`power` 本身只出現在雷射功率那兩處）。更關鍵的是三個會把結構洗掉的因素：每顆 KC 平均只追到 3.4 個輸入（而它平均有 7 隻爪）、嗅小球的辨識容許約 5% 的誤判率、而 200 顆 KC 來自 200 隻果蠅。**量測誤差與取樣不足都讓結果偏向「看不出結構」**——這不是說結論錯，而是說它的強度有上限，而論文自己只承認了其中一項（「不能排除存在少數接線被決定的 KC 子集」）。

**本頁另外指出一件論文自己擦身而過的事。** 作者確實偵測到一處結構：**α/β 與 γ 兩類 KC 的輸入分布有「小但顯著」的差異（p < 0.001）**。論文把它當成需要分開分析的干擾項處理掉，正文只報合併資料。而七年後 [[s-li-2020-mb-connectome]] 在連結體上找到的「不是隨機」，來源正是**KC 型別 × 嗅小球的交互作用**——與本篇設到一旁的那一項是同一件事（見「四、討論」）。

---

## 論文摘要（原文與中譯）

> The mushroom body (MB) in the fruit fly *Drosophila melanogaster* is an associative brain centre that translates odour representations into learned behavioural responses. Kenyon cells (KCs), the intrinsic neurons of the MB, integrate input from olfactory glomeruli to encode odours as sparse distributed patterns of neural activity. We have developed anatomic tracing techniques to identify the glomerular origin of the inputs that converge onto 200 individual KCs.
>
> Here we show that each KC integrates input from a different and apparently random combination of glomeruli. The glomerular inputs to individual KCs exhibit no discernible organization with respect to their odour tuning, anatomic features, or developmental origins. Moreover, different classes of KCs do not appear to preferentially integrate inputs from specific combinations of glomeruli. This organization of glomerular connections to the MB could allow the fly to contextualize novel sensory experiences, a feature consistent with the role of this brain centre in mediating learned olfactory associations and behaviours.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 果蠅 *Drosophila melanogaster* 的蕈狀體（MB）是一個聯結式的腦中樞，把氣味表徵轉換成習得的行為反應。蕈狀體的內在神經元 Kenyon 細胞（KC）整合來自嗅小球的輸入，把氣味編碼成稀疏的分散式神經活動樣式。我們發展出解剖追蹤技術，用以辨識收斂到 200 顆個別 KC 上的輸入來自哪些嗅小球。
>
> 我們在此顯示，每顆 KC 整合的輸入來自一組不同的、看起來隨機的嗅小球組合。個別 KC 收到的嗅小球輸入，就其氣味調諧、解剖特徵或發育來源而言，都看不出任何可辨識的組織。此外，不同類別的 KC 也不像是優先整合來自特定嗅小球組合的輸入。這種「嗅小球連到蕈狀體」的組織方式，可以讓果蠅把新奇的感覺經驗脈絡化，這一點與這個腦中樞在中介習得的嗅覺聯結與行為上所扮演的角色一致。

---

## 科普文

**先說果蠅聞到氣味時，訊號走的那條路。** 氣味分子黏上觸角裡的嗅覺受器神經元，訊號被送進腦中一塊叫「觸角葉」的區域。觸角葉裡有 51 個小球（嗅小球），每一種受器的神經元只送進其中一個小球。**所以到這一層為止，腦裡的接線是固定的**：同一個小球在每一隻果蠅身上都在同一個位置，而且對應同一類氣味分子。一個氣味會點亮其中幾個小球，點亮哪幾個，就是這個氣味在腦裡的「身分證」。

**再往上一層，訊號分兩路。** 一路去側角，那邊的接線也是固定的，負責天生的反應——果蠅生來就怕的味道、生來就想靠近的味道。另一路去蕈狀體，那是學習發生的地方：果蠅能學會「這個味道後面會有電擊」或「那個味道後面有糖」，靠的就是這裡。

**本篇問的就是第二路的接線長什麼樣。** 蕈狀體裡約有兩千顆 Kenyon 細胞，每顆伸出幾隻像手一樣的「爪」，每隻爪剛好握住一個來自觸角葉的軸突末梢（一個小球派來的一根線）。**所以每顆 Kenyon 細胞等於是幾個小球的組合**：有的是「第 3 號加第 17 號加第 40 號」，有的是別的組合。問題是，這些組合是誰決定的？

**兩個答案聽起來都很合理。** 一種可能是「有道理的組合」：把常常一起出現的氣味配在同一顆細胞上，例如水果的幾種味道歸一組、腐敗的味道歸另一組，這樣細胞就能代表「有意義的一類東西」。另一種可能是「抽籤」：每顆細胞隨便抓幾個小球，組合毫無道理可言。**第二種聽起來很浪費，但它有一個好處**——兩千顆細胞各抓各的，任何一個從沒遇過的新氣味，都一定會點亮一組獨特的細胞。有了這組獨特的細胞，果蠅就能把「這個味道後面有電擊」記在它們身上。**有道理的組合只能處理設計時想得到的氣味；抽籤能處理任何氣味。**

**作者用一個很笨但很直接的辦法去看。** 他們讓果蠅的神經元帶上一種平常不發光、被特定顏色的雷射照過才發光的蛋白。在顯微鏡下挑一顆 Kenyon 細胞，用雷射把它照亮——整顆細胞連同它的每一隻爪都浮現出來。接著把一根細到比頭髮還細的玻璃針插進其中一隻爪，通一下電，把紅色染料擠進去。染料會被那隻爪握著的那根線吸收，沿著線倒流回觸角葉，於是那個小球就被染紅了。**看紅的是哪一個小球，就知道這隻爪連到誰。** 一隻爪做一次，一顆細胞做幾次；一隻果蠅只能做一顆細胞。他們做了 200 隻果蠅。

**結果是：看不出任何道理。** 兩百顆細胞，683 次追蹤。作者先問「有沒有哪顆細胞偏愛重複抓同一個小球」——兩百顆裡只有 11 顆抓到重複的，而把資料整副洗牌一千次之後，洗出來的平均也差不多是這個數。再問「有沒有哪兩個小球特別愛一起出現」——1,378 種可能的配對裡出現了 508 種，其中 310 種只出現在一顆細胞上，最常見的一對（DA1 與 DC3）出現在 9 顆細胞上，而這個數字同樣在洗牌能給出的範圍內。接著按五、六種方式把小球分組再問一次：按感覺毛的型別分、按氣味反應的相似度分、按軸突在蕈狀體或側角的落點分、按發育來源分、按會不會表現 Fruitless 這個基因分——**每一種分法的答案都一樣：看不出偏好。**

**最後他們用一個不預設任何分組的辦法再查一次**（奇異值分解，一種從矩陣裡自動找出重複樣式的數學工具），依然只找到一件事：**有些小球本來就比較常出現**。DA1 和 DC3 各占全部連結的 5.1%，而有兩個小球（DA3 與 VL1）在 200 顆細胞裡一次都沒出現。這個不均勻不是「哪顆細胞偏愛誰」，而是「哪些小球在蕈狀體裡的末梢比較多、比較大」——抽籤的籤筒裡，有些籤本來就放得多。

**這件事為什麼重要，用一句話講：果蠅的腦在氣味這一層刻意把地圖丟掉。** 觸角葉那層是整整齊齊的地圖，到了蕈狀體被打散成亂數。打散之後，「這個氣味是什麼」就不再寫在位置上，而是寫在「哪一小群細胞亮了」上面——而那一小群在每一隻果蠅身上都不一樣。代價是果蠅對氣味的記憶無法遺傳給下一代，好處是牠一輩子遇到的任何氣味都有地方記。

**途中還掉出一個意外。** 683 次追蹤裡有 29 次，染料回傳到的不是觸角葉的小球，而是腦中別的地方；其中 11 次來自一塊專門處理**溫度**的區域（前觸角原腦的「假小球」，分別由感熱與感冷的神經元送入），另外 18 次來自幾塊作者沒有辨識出來的區域。**也就是說，同一顆 Kenyon 細胞可以一手抓著食物的氣味、一手抓著費洛蒙、再一手抓著「熱」。** 作者在討論裡把這件事當成隨機抽籤的旁證：如果接線是為了把「有意義的一類東西」湊在一起，溫度不該和氣味湊在同一顆細胞上。反過來看，它也意味著果蠅學到的「那個味道」，有時候可能夾帶了當時的溫度——本篇沒有測這件事，庫內也沒有別的來源測過。

**最後留一句給最容易被誤讀的地方。** 本篇說的是「找不到結構」，不是「證明了沒有結構」。它只追到每顆細胞平均 7 隻爪中的 3 隻多一點，小球的辨識容許約 5% 的誤判，而每一種「看不出偏好」的結論都沒有附上檢定力。**找不到與不存在之間，隔著的正是這些數字。** 七年後有人用整副連結體重做這件事，答案是「不是隨機，但偏離得很小」（見 [[s-li-2020-mb-connectome]]）——而偏離的來源，恰好是本篇自己量到、卻當成干擾項處理掉的那一項。

---

## 專業文

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **OSN、觸角葉、嗅小球**：嗅覺受器神經元（olfactory sensory neuron）在觸角上；同一種受器的 OSN 全部投射到觸角葉（antennal lobe, AL）的同一個嗅小球（glomerulus）。成蟲 AL 約有 51 個嗅小球，位置與身分在個體之間固定。
- **PN（投射神經元）**：樹突只伸進**一個**嗅小球，軸突分岔送到側角（lateral horn）與蕈狀體萼部（calyx）兩處。
- **KC（Kenyon 細胞）**：蕈狀體的內在神經元，約 2,000 餘顆（見 [[e-kenyon-cell]]），分 α/β、α′/β′、γ 三大類。
- **爪（claw）與微小球（microglomerulus）**：KC 的樹突末端形成像爪的結構，每隻爪包住**一個** PN 的軸突鈕扣（bouton）；一個鈕扣被多隻 KC 的爪包住，合稱一個微小球。
- **PA-GFP**：光活化綠螢光蛋白，平常幾乎不發光，被 710 nm 雷射照過後才亮，用來點亮單一顆細胞（見 [[e-pa-gfp]]）。
- **電穿孔（electroporation）**：以短電脈衝在細胞膜上開暫時的孔，把染料擠進去。本篇把 Texas red 葡聚醣擠進 KC 的爪，染料被該爪接觸的 PN 鈕扣吸收後逆向回傳到該 PN 的細胞體與嗅小球。
- **洗牌（shuffling）**：本篇的虛無模型。把觀察到的 665 條連結拆成一串嗅小球清單、隨機重排，再依每顆 KC 實際的連結數依序發回去——**保留每個嗅小球出現的總次數與每顆 KC 的連結數，只打散「誰和誰在同一顆細胞上」**。做 1,000 次。
- **SVD（奇異值分解）／PCA（主成分分析）**：⚠️ **同一個分析，論文正文叫 PCA（第 295–296 行）、方法節叫 SVD（第 606 行）。** 把矩陣拆成「正交矩陣 × 對角矩陣 × 正交矩陣」的數學操作；對角線上大的元素代表矩陣裡有結構。本篇報告的「百分比變異」是奇異值的平方。
- **Fru（Fruitless）**：與雄性求偶行為有關的基因；多數 γ KC 表現它，三個嗅小球的 OSN 與 PN 也表現它。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值。

### 一、概述

**主要問題：** 單一顆 Kenyon 細胞收到的嗅小球輸入，是依某種規則決定的，還是隨機的？

**重要性：** 這個問題決定蕈狀體能表徵什麼。若 KC 的輸入組合依「氣味的生態意義」安排，蕈狀體能高效處理演化預期得到的氣味類別，但對全新的氣味沒有準備；若是隨機組合，任何氣味都會點亮一組獨特的 KC，代價是編碼不可遺傳、而且每隻果蠅不同。**這也是本庫多條線的共同前提**：稀疏編碼（[[c-sparse-coding]]）、KC→MBON 可塑性要寫在哪些突觸上（[[c-kc-mbon-plasticity]]）、以及所有把 KC 層當成隨機投影的模型（[[s-jiang-2021-heterogeneous-dopamine-model]]、[[s-bennett-2021-rpe-model]]、[[s-gkanias-2022-incentive-circuit]]）。

**發表當時的領域現狀（2013 年）：** 引言列的座標是——AL 的嗅小球地圖固定且有拓樸（Wang 2003、Ng 2002）；PN 軸突在側角的投射是刻板的、被認為中介先天行為（Jefferis 2007）；蕈狀體中介習得行為（Heisenberg 2003、de Belle & Heisenberg 1994）；KC 的爪與 PN 鈕扣形成微小球（Butcher 2012、Leiss 2009、Yasuyama 2002）；氣味只活化稀疏的一小群 KC、而且沒有空間偏好（Turner 2008、Honegger 2011 ＝ [[s-honegger-2011-sparse-coding-population]]）。**最直接的前人結果是 Murthy et al. 2008**：在只標 23 顆 α/β KC 的品系裡做電生理，找不到在不同果蠅間重複出現、氣味反應輪廓相同的 KC。**本篇改從接線本身下手，而不是從反應回推接線**（※ 推論：論文自己沒有宣稱首創——已 grep `first time`、`for the first`、`unprecedented`，零命中，`novel` 三處講的都是新奇氣味；本庫也沒有讀遍 2013 年以前的文獻，所以只能說**它是庫內第一筆直接量測 PN→KC 接線的來源**）。

### 二、方法

```mermaid
flowchart TD
  A["果蠅<br/>羽化後 1–3 天的雄蠅，與雌蠅分開養<br/>腦取出、膠原蛋白酶處理約 1 分鐘、釘在 Sylgard 上"] --> B{"兩套實驗"}
  B --> C["主資料集（200 顆 KC，200 隻果蠅）"]
  B --> D["功能驗證（n ＝ 10）"]
  C --> C1["第一批 100 顆：泛神經元 synaptobrevin-GAL4<br/>驅動 UAS-SPA ×1 ＋ UAS-C3PA ×2<br/>隨機挑 KC 細胞體光活化<br/>→ 84 α/β、14 α′/β′、**只有 2 γ**"]
  C --> C2["第二批 100 顆：Fruitless-GAL4 驅動 UAS-C3PA ×2<br/>專門補 γ KC；同時以 GH146-GAL4 標大部分 PN<br/>以便辨識染到的嗅小球"]
  C1 --> E["光活化：925 nm 定位、710 nm 轉換<br/>功率 9–30 mW、曝光 < 1 s、靜待 10 分鐘讓螢光擴散到遠端"]
  C2 --> E
  E --> F["逐爪電穿孔<br/>電極 9–11 MΩ、火焰拋光、內填 100 mg/mL<br/>3,000 Da Texas red 葡聚醣<br/>每次 30–50 V、0.5 ms"]
  F --> G["拍整個觸角葉的 z 堆疊<br/>依位置、形狀、PN 細胞體位置與 GH146 陽性與否判定嗅小球"]
  G --> H["同一人重複判讀約 15 輪<br/>直到前後兩次的不一致率 < 5%"]
  D --> D1["OK107-GAL4 驅動 UAS-GCaMP3 ×2<br/>電極 7–8 MΩ 填 2 mM 乙醯膽鹼 ＋ Alexa-488<br/>刺激單一嗅小球（0.5–2 V、500 ms）"]
  D1 --> D2["以 2 Hz 拍萼部<br/>把亮起來的微小球拿去電穿孔<br/>→ 染到的 PN 是否支配被刺激的嗅小球"]
```

**追蹤策略。** 這是本篇唯一的新技術，三步：(1) 在活體腦上用雙光子雷射把單一顆 KC 的細胞體區域照亮，PA-GFP 被 710 nm 光轉換後擴散到整顆細胞，於是看得見它在萼部的每一隻爪；(2) 把玻璃電極對準其中一隻爪的中心，短脈衝把 Texas red 葡聚醣電穿進去，染料進入被那隻爪包住的 PN 鈕扣；(3) 染料逆向回傳，標出那條 PN 的細胞體與它支配的嗅小球。**同一顆 KC 的不同爪依序做，直到做不下去為止**——論文明寫越做光標記越弱，所以「把一顆 KC 的爪全部填滿」在技術上很困難。

**兩個品質控制。** 其一，超過預期數目的 PN 被標到的樣本（< 5%）一律丟棄；標到比預期少的樣本保留，視為有爪沒填成功。作者據此主張「爪的大小不是取樣偏差的來源」（小爪與大爪一樣容易填）。其二，嗅小球的身分由**同一個人**判讀，重複判讀約 15 輪，直到前後兩輪的不一致率低於 5%。

**虛無模型。** 全部統計都對 1,000 份洗牌資料做。洗牌保留兩件事：每個嗅小球在資料集中出現的總次數、每顆 KC 的連結數。**它打散的只有「同一顆 KC 上的輸入彼此的搭配」。** 這是本篇能回答什麼、不能回答什麼的關鍵——它能測「給定輸入分布之後還有沒有搭配上的偏好」，不能測「輸入分布本身為什麼不均勻」。

**分組依據（七種）。** 感覺毛型別（三組）、氣味反應輪廓的相似度（三組，依 Hallem & Carlson 2006）、PN 在萼部的重疊（四組，依 Jefferis 2007）、PN 在側角的重疊（五組，同）、區帶重疊（五組，依 Lin 2007）、PN 發育譜系（三組，依 Yu 2010）、Fru 表現（兩組）。每一組的檢定方式都是比較 P(A) 與 P(A|B)：收到 B 類輸入的 KC，再收到 A 類輸入的機率，與全資料集相比是否不同。

**統計。** 分布均勻性用卡方量；配對分析對 1,378 種可能的配對逐一計數；SVD 同時對實測與洗牌矩陣做。**全篇沒有報告檢定力分析、沒有效應量、沒有多重比較校正**（已 grep `power analysis`、`statistical power`、`effect size`、`Bonferroni`、`multiple comparison`、`false discovery`，全部零命中）。**整篇論文只出現一個 p 值**（p < 0.001，即 3.6 的 α/β 對 γ）。

### 三、結果

#### 3.1 技術的驗證：電穿孔標到的是「功能上連著」的那條 PN

以 OK107-GAL4 驅動 GCaMP3，對單一嗅小球（圖 2 用 DL3）局部離子電泳乙醯膽鹼，萼部有數個微小球亮起來；把其中一個亮起來的微小球拿去電穿孔，染到的 PN 確實支配被刺激的那個嗅小球（n ＝ 10，圖 2c–f）。**這一步只驗證了「解剖上的接觸 → 功能上的連結」這個方向**，而且 n ＝ 10；它沒有驗證反方向（功能上連著的爪會不會被漏掉），也沒有量漏掉的比例。

#### 3.2 資料規模，以及它和「一顆 KC 有幾隻爪」的落差

光標記出的 KC 有 **2 到 11 隻爪、平均 7 隻**（n ＝ 200，全部限於主嗅覺萼部；只伸進副萼的 KC 被排除在本研究之外）。而實際追到的輸入**平均每顆 3 個**，全部 200 顆合計 **683 個輸入**。

**本頁的計算（論文沒有做）：683 ÷ 200 ＝ 3.4，而每顆 KC 平均有 7 隻爪——也就是只有約 49% 的爪被追到。** 用進入統計的 665 條算是 **47.5%**。**全篇每一個「看不出結構」的結論，都是在每顆細胞一半的輸入未知的情況下得到的。** 論文把這件事寫成技術困難（「把所有爪填滿在技術上很困難」），但沒有把它接到結論的強度上。

683 個輸入的組成（可以驗算）：**654 個**連到支配 51 個 AL 嗅小球中 **49 個**的 PN（DA3 與 VL1 一次都沒出現，但作者在萼部看得到它們的鈕扣，Supplementary Fig 1）；**29 個**來自觸角葉以外，其中 **11 個**來自前觸角原腦的感溫假小球（感熱與感冷各有一個），**18 個**來自作者沒有辨識出來的腦區。654 ＋ 29 ＝ 683 ✓；進入相關統計的是 654 ＋ 11 ＝ **665**（51 個嗅小球加 2 個假小球，共 53 欄）✓。

#### 3.3 分布不均勻，而這一點被保留進虛無模型

DA1 與 DC3 各占全部連結的 **5.1%**，是最常見的兩個；分布明顯不均勻（圖 3 上排）。作者把原因歸給解剖：這些嗅小球的 PN 在萼部形成的鈕扣**又多又大**（Supplementary Fig 1，**本庫未取得**）。**這個不均勻不是本篇要檢定的對象**——洗牌模型把它原樣保留了。所以本篇的結論要讀成：「**在既有的不均勻分布之上**，看不出額外的結構」。

#### 3.4 四種「有沒有偏好」的檢定，全部陰性

- **同一個嗅小球重複輸入到同一顆 KC**：200 顆中只有 11 顆，沒有任何一顆收到三個以上。與洗牌結果無顯著差異（圖 4b）。
- **特定的配對**：1,378 種可能配對中出現 508 種，其中 310 種只出現在一顆 KC 上；最常見的 DA1–DC3 出現在 9 顆 KC 上。觀察到的頻率分布與洗牌一致（圖 4c）。
- **三個一組、四個一組**：有若干三元組出現在兩顆 KC 上，有一例是兩顆 KC 收到同一組四元組；都在洗牌的預期內——但**圖上只畫了配對那一層，三元組與四元組都只寫 data not shown**（第 234–241 行：「pairs, trios and quartets … is consistent with expectations from the shuffled data set (Fig. 4c, data not shown)」）。
- **七種分組**：七個「相關因子」（實測百分比 ÷ 全資料集百分比）全部落在 1 附近（0.88–1.02），論文據此判為沒有偏好。**但其中三條的灰柱其實落在洗牌誤差棒之外**，最明顯的是 Fru 表現那一條（見圖 4 的解讀）。

#### 3.5 不預設分組的檢查：SVD／PCA（論文兩處名稱不同）

對 53 × 200 的連結矩陣做奇異值分解，與洗牌矩陣比較（Supplementary Fig 10、11，**本庫未取得**）。⚠️ **正文把這一步叫「principal component analysis」（第 295–296 行），方法節叫「Singular value decomposition」（第 606 行）**，而方法節又寫「報告的百分比變異是奇異值的平方」——同一個分析的兩個名字，論文沒有說明。結論是「除了嗅小球分布不均勻本身帶來的結構之外，沒有別的結構」。**本庫無法檢查這一步**：奇異值的大小、解釋的變異比例、以及 Supplementary Fig 11 示範的「這個方法對什麼樣的結構有靈敏度」，全部在未取得的補充圖裡。**這是全篇最強的一個陰性宣稱，而它的證據本庫看不到。**

#### 3.6 唯一被偵測到的結構：α/β 與 γ 的輸入分布不同

正文原句：「We also observe that there is a small but significant difference between the inputs to the α/β and γ KCs (**p < 0.001**) (Supplementary Fig. 2, 3). All subsequent statistical analyses were therefore performed separately on both the α/β and γ data sets, but failed to reveal any significant difference between the two data sets. Therefore, only the results obtained from the full data set are shown.」

**而討論節把這件事講成了反面。** 第 314 行：「Interestingly, **similar glomerular inputs are observed for the KCs that innervate the different lobes of the MB.**」——投射到不同葉的 KC 就是 α/β、α′/β′、γ 三類，而結果節剛說過它們的輸入分布有 p < 0.001 的差異。第 303–304 行同樣寫「nor do members of a KC class receive specific and distinguishing PN inputs」。**同一篇論文的結果節與討論節對同一件事給出相反的描述，而只有結果節那一句附了 p 值。**

**另外，這段話裡有兩個「difference between the two data sets」，指的不是同一件事**：前一個指嗅小球**輸入分布**的差異（顯著），後一個指後續那些**結構檢定的結果**在兩個子集上沒有差別（都是陰性）。論文沒有把這兩層分開寫，讀起來像自相矛盾（⚠️ 行文不清，見「問題與限制」第 6 條）。

**而第一層的那個差異，正是七年後 [[s-li-2020-mb-connectome]] 在連結體上找到的「不是隨機」的來源**（KC 型別 × 嗅小球的交互作用，α/β 偏重 DP1m、DM1 等少數嗅小球）。**本篇量到了它、報告了它、然後把它當成需要分開分析的干擾項處理掉，正文只呈現合併資料。** 兩篇的資料其實一致，衝突只在標題那句話上。

#### 3.7 γ 這一半的樣本是怎麼來的（會影響 3.6 的讀法）

第一批 100 顆隨機挑選的 KC 裡只有 **2 顆** γ，而按 Aso 2009 的細胞數（α/β 約 1,000、α′/β′ 約 370、γ 約 670）預期應有約 33 顆。作者的解釋是 γ 的細胞體埋在蕈狀體核心、不易被光活化。**補救方式是改用 Fruitless-GAL4 另外做 100 顆 γ KC。**

**本頁要指出三件論文沒有並列的事。** 其一，**最終 200 顆的類別組成是 84 α/β、14 α′/β′、102 γ**（2 ＋ 100），γ 占 51%，而真實蕈狀體裡 γ 約占 33%——**合併資料集的組成並不代表蕈狀體**。其二，既然 3.6 已經確立 α/β 與 γ 的輸入分布有顯著差異，**那麼「只呈現合併資料」就是把兩個分布不同的群體混在一起報告**。其三，第二批的 γ 是用 **Fru-GAL4** 標的，所以嚴格說是「Fru 陽性的 γ KC」——論文自己寫「多數 γ KC 表現 Fru」，但「多數」不是「全部」（`？待查`：Fru-GAL4 在 γ KC 的涵蓋率）。

#### 3.8 作者自己劃的界線

討論節列了三條：(1) 這個方法一隻果蠅只能做一顆 KC，所以**無法直接比較個體之間**——「不同個體的 KC 輸入組合不同」這個推論靠的是 Murthy et al. 2008 的電生理，不是本篇的資料；(2) 不能排除存在**少數接線被決定的 KC 子集**；(3) 也不能排除「每顆 KC 的輸入其實都被發育程式決定，只是結果看起來隨機」——作者對此的回應是訴諸可能性（「很難想像有什麼發育機制能指定 2,000 顆 KC 各七隻爪的身分」），**那是論證，不是資料**。

### 四、討論

**作者的主張，逐條評價。**

1. **「每顆 KC 整合的是一組看起來隨機的嗅小球」** — 本篇最強的一條，但強在「找不到」的廣度（四種檢定 × 七種分組 × 一次無預設的 SVD），不在任何單一檢定的深度。**而論文自己的措辭強度前後不一致**（本庫逐一列出全文 15 處 `random` 的上下文）：摘要寫 "apparently random"、結論段寫 "most consistent with a model in which the **majority** of individual KCs receive input from a random collection"、也明寫「不能排除少數 KC 的輸入是被決定的」——這些都帶限定。但討論節中段寫的是 "**This random input to individual KCs provides a mechanism to contextualize…**"（肯定句，沒有限定），而**標題就叫 Random Convergence**。**本庫在引用時用帶限定的那一組**；庫內既有頁面轉述成「KC 的輸入是隨機的」時，引的其實是標題那一層。
2. **「不同類別的 KC 不會優先整合特定的嗅小球組合」** — 這一條與 3.6 的 p < 0.001 之間有張力（見上）。準確的說法是：**三類 KC 的輸入分布不完全相同，但在「哪些輸入會湊在同一顆細胞上」這一層看不出類別差異。**
3. **「隨機輸入讓果蠅能把新奇的感覺經驗脈絡化」** — 這是功能詮釋，本篇沒有任何行為或生理實驗支持它。它在庫內被後來的模型接手（[[s-jiang-2021-heterogeneous-dopamine-model]] 把隨機 KC 層當成前提去問輸出迴路要怎麼配；[[s-bennett-2021-rpe-model]] 同）。
4. **溫度輸入進入蕈狀體** — 11 條連結來自前觸角原腦的感溫假小球（感熱、感冷各一）。本篇只用它來支持「連結不按意義分組」，但**它在庫內有獨立的後續，而且對得上**：[[s-li-2020-mb-connectome]] 在 hemibrain 的**主萼**裡數到 35 ＋ 19 ＝ **54 條溫濕覺 PN**，並標出 102 顆同時收嗅覺與溫濕覺的 KC；[[e-accessory-calyx]] 另記了側副萼 lACA 是專收溫覺的那一個（VP3+ vPN 516 ＋ VP2 adPN 412 ＝ 928 個突觸）。**本篇追到的 11 條進的是主萼，對應的是 Li 2020 的那 54 條，不是 lACA。** 這是本篇與七年後連結體的第二個相容點（第一個是 KC 型別 × 嗅小球，見 3.6）：**2013 年用手工追蹤看到的「同一顆 KC 會同時收到氣味與溫度」，在連結體上被原樣證實。**

**與本庫既有來源的關係。**

- **[[s-aso-2014-mb-architecture]]（2014）** 引言的「每顆 KC 約 6.4 個隨機輸入」把本篇與 Butcher 2012、Murthy 2008、Gruntman & Turner 2013 並列。**注意兩個數字不是同一個量**：Aso 2014a 的 6.4 是爪數（解剖），本篇的平均 7 也是爪數，而本篇真正追到的輸入平均是 3.4。
- **[[s-li-2020-mb-connectome]]（2020）** 用整副 hemibrain 重做這個問題，結論是「不是隨機，但幅度小」，而偏離的來源是 KC 型別 × 嗅小球的交互作用。**兩篇的資料相容，標題句相反**（見 3.6 與 [[c-sparse-coding]] 陷阱 7）。兩篇的虛無模型也相近（都保留每顆 KC 的連結數與每個輸入來源的總頻率）。
- **[[s-ganguly-2024-visual-inputs-to-kc]]（2024）** 問的是**視覺** PN → 副萼 KC，結論是「與隨機取樣相符，但可取樣的母體極窄」。**本篇明確把只伸進副萼的 KC 排除在外**，所以兩篇處理的是互補的兩群細胞，不是同一個問題的兩個答案。
- **[[t-stereotypy-to-individualization]]** 整條線的上游。該頁「這條線卡在哪」把本篇列為未收錄的關鍵一篇，現已補上；但「每隻果蠅不一樣」那一半仍然沒有第一手證據（本篇一隻果蠅只做一顆 KC）。

### 五、問題與限制

1. **每顆 KC 只有約一半的輸入被追到**（3.4 個對平均 7 隻爪，本頁計算）。**這個缺口的方向是單一的：它只會讓結構變得更難偵測，不會製造出結構。** 全篇的結論都是陰性，所以這一條直接限制了結論的強度。論文把它寫成技術困難，沒有接到結論上。
2. **嗅小球的身分判讀容許約 5% 的不一致率，而且是同一個人的前後一致率，不是兩個人之間的一致率。** 654 個嗅小球中，約 33 個可能被標錯（本頁計算）。作者的辯護是「錯誤在整個資料集中應該是一致的，因此不會改變結論」——**這個辯護沒有被檢驗，而且方向可疑**：一致的誤判（例如總是把 A 認成 B）會讓 A 與 B 的連結互相轉移，這在配對分析上既可能抹掉真實的共現、也可能製造假的共現。
3. **全篇沒有檢定力分析，而且只有一個 p 值。** 逐字搜過全文：`power analysis`、`statistical power`、`effect size`、`Bonferroni`、`multiple comparison`、`false discovery` 全部零命中（`power` 只出現在雷射功率）；形如 `p < 0.0x` 的數值**整篇只有一處**，就是 3.6 那個 α/β 對 γ 的 p < 0.001。**也就是說，四種檢定、七種分組、一次 SVD，所有「與洗牌無顯著差異」的結論都沒有附上任何數值**，只有圖 4b–4d 的誤差棒。沒有一處報告「多大的效應會被這個設計偵測到」。以 200 顆 KC、平均 3.3 個輸入、1,378 種可能配對來說，多數配對的期望計數遠小於 1——**這個設計能偵測到的只有相當強的偏好。**
4. **最強的那個陰性宣稱（SVD）本庫無法檢查。** 奇異值、變異解釋比例、以及方法靈敏度的示範全部在 Supplementary Fig 10、11，而補充資料未取得（PMC 擋自動下載）。
5. **合併資料集的 KC 類別組成不代表蕈狀體**（γ 占 51%，真實約 33%），而論文已經知道 α/β 與 γ 的輸入分布有顯著差異（3.6、3.7）。
6. ⚠️ **3.6 那一段的行文會讓人讀成自相矛盾**：同一句話裡先說兩個資料集有「small but significant difference」，再說「failed to reveal any significant difference between the two data sets」。兩個「difference」指的是不同層次的東西（輸入分布 vs 結構檢定的結果），論文沒有分開。
7. ⚠️ **圖 3 的圖說與圖不符。** 圖說寫「In the upper panel, the connections to all glomeruli and other brain regions are **sorted according to their observed frequency**」，而圖 3 上排的橫軸明顯是**按名稱排序**（1、D、DA1、DA2…VM7、cold、heat、other），不是按頻率。
8. ⚠️ **圖 4c 的縱軸標籤寫錯。** 圖說把 b 定義為「同一個嗅小球的重複輸入（identical pair）」、c 定義為「同一組**非**相同配對」，而圖 4c 的縱軸印的是「Number of **identical** pairs」。依圖說與分格內的示意圖（b 是兩隻黃爪、c 是一黃一紅），c 的標籤應為非相同配對。
9. ⚠️ **同一個量有兩個數字。** 正文寫「A total of **683** inputs that synapse on 200 KCs were identified」，而圖 1e 的圖說寫「Electroporated dye labels a single PN (**n=684**)」。差 1，論文沒有說明。
10. **三元組與四元組與洗牌的比較都是 data not shown。** 正文把配對、三元組、四元組三層一起宣告「與洗牌相符」，而括號裡只給了 Fig. 4c（配對）加 data not shown（第 234–241 行）。**圖上能檢查的只有三層中的一層。**
11. ⚠️ **「< 5%」在正文與方法節的定義不同。** 正文第 158–160 行寫「In fewer than 5% of the samples, the number of labelled PNs **differed from** the number of claws filled」（兩個方向合計），方法節第 457–458 行寫「In less than 5% of experiments, the number of labelled PNs was **larger than** the number of claws filled」（只算多標的那一種）。本頁與 [[numbers]] 採方法節的版本。
12. ⚠️ **正文引用了不存在的圖格**：第 125 行寫「(n=10, **Fig. 2c-f**)」，而圖 2 只有 a–e 五格。
13. ⚠️ **Fru 那一句在作者稿裡是壞的**：第 152 行印成「Most α/βKCs, but not the α/β and α′β′ KCs, express Fruitless」——自相矛盾；正確的版本在第 280 行（「most γ KCs express Fru」）。本頁用語欄採用後者。
14. **七種分組分析把兩個感溫假小球丟進「other」**（方法節第 549–550 行），與配對分析（1,378 種、含 2 個假小球）的處理不同。論文沒有說明為什麼。
15. **一隻果蠅一顆 KC，所以個體差異無法檢驗。** 「連結在不同果蠅身上不一樣」這個被本庫多頁引用的說法，**在本篇裡是引用他人（Murthy 2008）而不是本篇的結果**。
16. **只做雄蠅、只做 1–3 日齡、只做主嗅覺萼部。** 論文沒有討論性別或年齡；只伸進副萼的 KC 被明確排除（方法節），而副萼正是 [[s-ganguly-2024-visual-inputs-to-kc]] 處理的視覺 KC 所在。
17. **（本頁稽核）圖 4b 與圖 4d 各有一個肉眼可見的偏離，論文一個數字都沒給。** 圖 4b：觀察到帶重複輸入的 KC 約 11 顆，洗牌期望約 24–25 顆，第 2、3 格的誤差棒完全不涵蓋觀察值；圖 4d：Fru 表現那一條的灰柱 0.90 落在洗牌 1.00 ± 0.04 之外。兩處論文都寫成「與洗牌相符」。**本庫不主張這兩個偏離顯著**（±1 標準差不是檢定，而且覆蓋率只有一半），**但「相符」這個結論在圖上是看不出來的，而論文沒有提供能檢查它的數值。**
18. **（本頁稽核）本篇量到了結構，卻把它放在結論之外。** α/β 與 γ 的輸入分布差異（p < 0.001）是全篇唯一一個顯著的正面結果，而它既沒有進摘要，也沒有進標題，正文只用一句話帶過並轉為「因此以下只報合併資料」。**七年後這一項被 [[s-li-2020-mb-connectome]] 認定為 PN→KC 連結偏離隨機的主要來源。** 本頁把這件事記下來，是因為它示範了一種特定的失真：**一個與主論點不同向的顯著結果，被當成分析上的麻煩處理掉之後，就從論文的結論裡消失了。**

### 六、未來

**論文自陳的方向。** 作者只留下一個明確的開口：若連結確實隨機，則同一個氣味在不同果蠅身上活化的 KC 集合不同、在同一隻果蠅身上則穩定，而這個表徵必須「透過經驗或非監督的活動依賴可塑性取得價性」。**本篇沒有做任何學習實驗。**

**本庫關注的後續。** 第一，**個體差異這一半仍然空著**。[[t-stereotypy-to-individualization]] 已經寫明：現成的成蟲連結體至少有四份、涵蓋兩種性別與多個個體，「同一顆腦的左右半腦 vs 不同個體」是現成可做的三層對照；本篇的限制（一隻果蠅一顆 KC）正是那個設計要解決的。第二，**本篇的統計能不能在連結體上重跑**。本篇的洗牌模型、七種分組與矩陣分解都定義得很清楚，而且**它與 [[s-li-2020-mb-connectome]] 的第一套其實是同一種方法**（對連結矩陣做主成分／奇異值分解再與洗牌比；Li 2020 另加了一套空間洗牌）；**把本篇的七種分組原樣套到 hemibrain 的 uPN→KC 矩陣上，就能直接回答「Caron 的陰性結果是真的沒有結構，還是樣本不足」**——這個檢驗庫內沒有人做過，也不需要新實驗。第三，**溫度輸入的功能面沒有人做**。解剖面已經兩篇對上（本篇的 11 條主萼連結 ↔ [[s-li-2020-mb-connectome]] 的 54 條溫濕覺 PN 與 102 顆混合 KC；另見 [[e-accessory-calyx]] 的 lACA），**但庫內沒有任何一篇問過「這些溫度輸入在學習裡做什麼」**——氣味制約的 KC 代碼裡夾著溫度成分，對「同一個氣味在不同溫度下是不是同一個代碼」有直接後果。庫內處理非嗅覺輸入的功能研究（[[s-ganguly-2024-visual-inputs-to-kc]]、[[s-vogt-2014-shared-visual-olfactory-circuits]]）講的都是視覺。

**尚未被回答的。** 本篇的核心問題「KC 的輸入是不是隨機的」在庫內目前有三個互不相同的答案（本篇：找不到結構；[[s-li-2020-mb-connectome]]：不是隨機但幅度小；[[s-ganguly-2024-visual-inputs-to-kc]]：視覺那一側與隨機相符），而三篇用的是**不同的細胞群、不同的連結體或樣本、不同的虛無模型**。**把三者放在同一套檢定下比較，庫內沒有人做過**（見 [[syn-contradictions]] 新增的空缺 3.44）。

---

## 圖

> 本篇是付費期刊論文（版權屬 Springer Nature），四張主圖以教學與評論目的整張引用，逐圖標明出處。**圖上的數值一律是本庫從圖判讀的**；原始資料在 Supplementary Table 1，**本庫未取得**。補充圖 S1–S11 同樣未取得，本節在需要它們的地方只標明未取得。

### 圖 1：單顆 KC 的光標記與逐爪染料電穿孔

![Figure 1：追蹤策略示意圖與單顆 KC 的光標記、電穿孔、逆向標記](../../assets/caron2013-fig1.jpg)

<small>圖片出處：Caron SJC, Ruta V, Abbott LF, Axel R. *Nature* 497(7447):113–117 (2013)，Figure 1。© 2013 Springer Nature，版權屬原出版社，以教學與評論目的整張引用；全文（NIH 作者稿）見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4148081/)。</small>

> **原圖說（Figure 1）：** Dye-electroporation labels the PN connected to a KC claw. **a** Schematic illustration of the tracing strategy used to identify the PN connected to a single KC claw. PNs (one shown in red) transmit olfactory information from a single glomerulus in the AL to the MB by forming multiple axonal boutons in the calyx. KCs extend dendrites into the MB calyx (white) and project axons into either the α/β (light gray), α'/β' (medium gray), or γ (dark gray) lobe. The microglomerulus highlighted by a single photolabelled KC (green) is targeted for electroporation of red dye, resulting in the uptake of dye by a single PN and its associated AL glomerulus (red). Insert shows the targeted microglomerulus formed from a singe red PN bouton connected to the photolabelled KC claw (green) as well as other unlabeled KC claws (different shades of gray). **b**, Photolabelling of a single KC expressing PA-GFP under the control of the panneuronal promoter synaptobrevinGAL4 reveals 6 dendritic claws within the MB calyx. **c**, An electrode filled with Texas Red dextran is centered into the microglomerulus outlined by one of the photolabelled KC claws shown in b (arrow). **d**, Dye is electroporated into the targeted microglomerulus (arrow). **e**, Electroporated dye labels a single PN (n=684), which has a bouton that innervates the targeted microglomerulus (arrow). Note that the other KCs that synapse on this PN bouton were not labeled in this example. **f**, The photolabelled claw ensheathes the red dye-labeled PN bouton. Scale bar, 5 microns. **g**, The photolabelled KC projects to the α/β lobes of the MB whereas the dye-labeled PN it innervates the DM6 glomerulus **h**, A photolabelled KC with 3 claws. **i**, Three PNs innervating the DA1, VC4, and DL3 glomeruli are labeled upon loading all the claws of the KC depicted in h. Soma of the DA1 PN and VC4 PN are outlined while the DL3 soma is out of the plane. All scale bars are 10 microns except where noted.

**圖說中譯：** 染料電穿孔標出連到某一隻 KC 爪的那條 PN。(a) 追蹤策略的示意圖。PN（圖中一條標紅）把單一嗅小球的嗅覺訊息從觸角葉送到蕈狀體，在萼部形成多個軸突鈕扣。KC 把樹突伸進蕈狀體萼部（白色），軸突投射到 α/β（淺灰）、α′/β′（中灰）或 γ（深灰）葉。由單一顆光標記 KC（綠）標示出來的微小球被選為電穿孔目標，使紅色染料被單一條 PN 與它所屬的觸角葉嗅小球吸收（紅）。插圖顯示目標微小球由一個紅色 PN 鈕扣構成，與光標記的 KC 爪（綠）以及其他未標記的 KC 爪（不同深淺的灰）相連。(b) 以泛神經元啟動子 synaptobrevin-GAL4 驅動 PA-GFP、光標記出的單一顆 KC，在蕈狀體萼部顯示 6 隻樹突爪。(c) 填有 Texas Red 葡聚醣的電極對準 b 中其中一隻光標記 KC 爪所圈出的微小球（箭頭）。(d) 染料被電穿進目標微小球（箭頭）。(e) 電穿的染料標出單一條 PN（n＝684），它有一個鈕扣支配目標微小球（箭頭）。注意在這個例子中，與這個 PN 鈕扣形成突觸的其他 KC 並未被標記。(f) 光標記的爪包覆著紅色染料標記的 PN 鈕扣。比例尺 5 微米。(g) 光標記的 KC 投射到蕈狀體的 α/β 葉，而它連到的染料標記 PN 支配 DM6 嗅小球。(h) 一顆有 3 隻爪的光標記 KC。(i) 把 h 中那顆 KC 的所有爪都填過之後，標出三條分別支配 DA1、VC4、DL3 嗅小球的 PN。DA1 PN 與 VC4 PN 的細胞體以虛線框出，DL3 的細胞體不在這個平面上。除另行標示者外，所有比例尺為 10 微米。

**解讀：**

**這張圖要看的是方法的可信度，而可信度的關鍵在 f 格。** b–e 證明「染料進得去、回得來」，而 f 格放大顯示那隻綠色的爪**包覆著**那顆紅色鈕扣——這是「染到的 PN 確實是這隻爪接觸的那一個」唯一的形態學證據。**但它是一個例子，不是一個比例**：論文沒有報告「在幾個樣本裡確認過包覆關係」（圖說只給 n＝684 的總電穿孔次數）。

**⚠️ 同一個量在論文裡有三個數字。** 圖 1e 的圖說寫 **n＝684**；正文寫「A total of **683** inputs that synapse on 200 KCs were identified」（第 169 行）；而正文更早一句描述**同一件事**——「Retrograde transfer of the dye labels a single PN and its associated AL glomerulus（**n ＝ 665**，Fig. 1g, Supplemental Table 1）」（第 117–119 行）。665 在別處的意思是「進入統計的連結數」（扣掉 18 條未辨識腦區），但這一句講的是「染料標到單一條 PN」的次數，與圖 1e 的 684 是同一個陳述。**684、683、665 三者論文都沒有對帳。**

**h 與 i 兩格是全篇唯一一次展示「一顆 KC 的爪全部填完」**，而它只有 3 隻爪——**正好是論文說的平均追到的輸入數（3）**。這不是巧合：3.2 節的平均 7 隻爪說明多數 KC 不可能像 h 那樣被填完。**要示範「把一顆 KC 填滿」，挑一顆爪最少的最容易**，而論文沒有說明 h 是不是為此挑選的。

**b 格的圖說寫「6 隻爪」，而這是本篇對爪數的唯一一次逐例點名。** 2–11 隻、平均 7 的分布本身在 Supplementary Table 1 裡（**未取得**），正文沒有給直方圖，所以**本庫無法檢查「平均 7」的分布形狀**——而分布形狀會影響「只追到 3.4 個」的意義（若多數 KC 只有 3–4 隻爪、少數有 11 隻，則覆蓋率的分布會很不均）。

**a 格的示意圖埋著本篇的一個前提**：插圖畫出同一個鈕扣被多隻 KC 爪包住（不同深淺的灰）。**也就是說，一個 PN 鈕扣同時供給多顆 KC**；本篇追蹤的是「這顆 KC 收到誰」，不是「這個 PN 送給誰」。**兩個方向的取樣偏差不同**——從 KC 這一側看，鈕扣多的嗅小球自然被追到的次數多（3.3 節的不均勻），而這正是洗牌模型保留下來的那一項。

### 圖 2：電穿孔標到的是功能上連著的那條 PN

![Figure 2：刺激單一嗅小球、在萼部找出被活化的微小球、再電穿孔驗證](../../assets/caron2013-fig2.jpg)

<small>圖片出處：Caron SJC, Ruta V, Abbott LF, Axel R. *Nature* 497(7447):113–117 (2013)，Figure 2。© 2013 Springer Nature，版權屬原出版社，以教學與評論目的整張引用；全文（NIH 作者稿）見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4148081/)。</small>

> **原圖說（Figure 2）：** Dye-labeling identifies functional connections between PNs and KCs. **a** Schematic illustration of the strategy used to identify functional connections between PNs and KCs. An AL glomerulus (here DL3) is stimulated by local iontophoresis of acetylcholine (stimulating electrode). Optical recordings of calcium-mediated changes in fluorescence (ΔF/F) are measured in the MB calyx of a fly expressing GCaMP3 driven by the KC specific promoter OK107GAL4. A microglomerulus activated by the stimulation of DL3 is targeted for dye electroporation, identifying the pre-synaptic PN (red). **b**, Stimulation of the DL3 glomerulus activates several microglomeruli dispersed through the calyx. **c**, An electrode filled with Texas Red dextran is positioned into the center of an activated microglomerulus (arrow) highlighted by the recorded ΔF/F. **d**, Electroporation of dye into the targeted microglomerulus labels a single PN bouton (arrow). **e**, The labeled bouton extends from a single dye-filled PN that innervates the stimulated DL3 glomerulus (n=10). Note that the stimulating electrode is visualized by addition of Alexa-488 dextran dye to the acetylcholine. Scale bars are 10 microns.

**圖說中譯：** 染料標記辨識出 PN 與 KC 之間功能上的連結。(a) 用來辨識 PN 與 KC 功能連結的策略示意圖。以局部離子電泳乙醯膽鹼刺激一個觸角葉嗅小球（此處為 DL3；刺激電極）。在以 KC 專一啟動子 OK107-GAL4 驅動 GCaMP3 的果蠅上，於蕈狀體萼部做鈣訊號螢光變化（ΔF/F）的光學記錄。被 DL3 刺激活化的一個微小球被選為染料電穿孔的目標，藉此辨識突觸前的 PN（紅）。(b) 刺激 DL3 嗅小球活化了散布在萼部各處的數個微小球。(c) 填有 Texas Red 葡聚醣的電極被放進一個被活化的微小球中心（箭頭），該微小球由記錄到的 ΔF/F 標示出來。(d) 染料被電穿進目標微小球，標出單一個 PN 鈕扣（箭頭）。(e) 被標記的鈕扣來自一條被染料填滿、支配被刺激的 DL3 嗅小球的 PN（n＝10）。注意刺激電極是藉由在乙醯膽鹼中加入 Alexa-488 葡聚醣而顯影的。比例尺 10 微米。

**解讀：**

**這張圖驗證的方向只有一個，而論文需要的是兩個。** 它證明「被電穿的微小球所屬的 PN，確實是剛才被刺激的那個嗅小球的 PN」——也就是**解剖上的接觸對應功能上的連結**。但主資料集真正需要的是反方向的保證：**一顆 KC 的某隻爪，有沒有可能連到一條本實驗標不到的 PN？** 例如多支配、或染料沒擴散到的鈕扣。本圖沒有測這個方向，論文也沒有在別處測。

**n ＝ 10，而主資料集是 683 條追到的輸入。** 驗證的樣本約是其 1.5%（實際電穿孔次數更多，失敗與丟棄的不計入，論文沒有給）。這不是說驗證無效，而是說**「每一次電穿孔都標到正確的 PN」這個前提，是由 10 個例子外推到 683 次的**。

**b 格的措辭值得停一下。** 圖說寫刺激 DL3「活化了散布在萼部各處（dispersed through the calyx）的數個微小球」。**圖上看得清楚的高強度區只有兩處，彼此相鄰**（另有幾個藍色的低強度點）。「散布在各處」這個描述若成立，是支持「同一個嗅小球的輸入在萼部沒有空間聚集」的獨立證據——**而這正是本篇主結論的一個鄰近命題**。本庫的判讀是：**這張單一平面的影像撐不起「dispersed」這個形容詞**（※ 本庫從圖判讀；論文沒有量化微小球之間的距離，也沒有給 n）。要注意這與「論文沒做」不同——Supplementary Fig 1 處理的是鈕扣數目，**本庫未取得**，無法確認那裡有沒有空間分布的量化。

**色階 15–80 ΔF/F 的下限不是零。** 低於 15% 的反應不會被畫出來，所以「有幾個微小球被活化」這個計數取決於這個門檻，而論文沒有說明門檻怎麼定。

### 圖 3：53 欄 × 200 列的連結矩陣

![Figure 3：嗅小球與 KC 的連結矩陣，上排為各嗅小球的連結頻率](../../assets/caron2013-fig3.jpg)

<small>圖片出處：Caron SJC, Ruta V, Abbott LF, Axel R. *Nature* 497(7447):113–117 (2013)，Figure 3。© 2013 Springer Nature，版權屬原出版社，以教學與評論目的整張引用；全文（NIH 作者稿）見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4148081/)。</small>

> **原圖說（Figure 3）：** The connectivity matrix between AL glomeruli and KCs. The 665 connections between the AL glomeruli and KCs are represented in a matrix in the lower panel. Each row corresponds to one of the 200 photolabelled KCs while each column refers to the 51 AL glomeruli, the 2 thermo-sensing pseudoglomeruli and the other uncharacterized brain regions. Glomeruli connected once to a given KC are depicted as red bars. Glomeruli connected twice to the same KC are labeled as yellow bars. In the upper panel, the connections to all glomeruli and other brain regions are sorted according to their observed frequency.

**圖說中譯：** 觸角葉嗅小球與 KC 之間的連結矩陣。下排的矩陣表示嗅小球與 KC 之間的 665 條連結。每一列對應 200 顆光標記 KC 中的一顆，每一行對應 51 個觸角葉嗅小球、2 個感溫假小球，以及其他未辨識的腦區。與某顆 KC 連結一次的嗅小球畫成紅色短棒，與同一顆 KC 連結兩次的畫成黃色短棒。上排把所有嗅小球與其他腦區的連結依觀察到的頻率排序。

**解讀：**

**⚠️ 圖說與圖不符：上排不是依頻率排序的。** 橫軸由左到右是 1、D、DA1、DA2、DA3、DA4l、DA4m、DC1…VM7、cold、heat、other——**按名稱排序**。若真依頻率排序，DA1 與 DC3（各 5.1%）會在最左邊。這個錯誤會讓讀者誤以為上排那條逐漸下降的包絡線是頻率分布的形狀（它不是）。

**這張圖是全篇的原始資料，而它也是全篇最誠實的一張。** 200 × 54 格裡只有 665 個紅點（約 6%），**整張圖看起來就是一片隨機散點**——這正是論文的主張。但**看起來隨機與統計上隨機是兩件事**，而人眼對「看起來隨機」的判斷極不可靠（這也是作者要做洗牌與 SVD 的理由）。**不要把這張圖本身當成證據。**

**黃色短棒（同一顆 KC 收到同一嗅小球兩次）可以直接數。** 本庫在 300% 放大下逐列點出約 11 處黃棒，與正文的「11 顆 KC」一致（從圖判讀）。

**本庫從圖判讀的幾個高峰**（上排，單位為占全部連結的百分比）：DA1 約 5.0、DC3 約 5.0、DC1 約 4.8、DL1 約 4.2、VC3 約 4.2、VA6 約 3.9、VA1d 約 3.9、VM5d 約 3.9、VM5v 約 3.6、DL5 約 3.5。**正文只點名 DA1 與 DC3（各 5.1%），而 DC1 幾乎一樣高**——論文沒有提到它。「other」那一欄約 2.6%。**分母是 683 不是 665**：18 ÷ 683 ＝ 2.64%（本庫從圖判讀 2.6%），而上排 54 根柱相加約 100%，所以百分比的分母是全部 683 條。**同理 DA1／DC3 的 5.1% ＝ 683 的 5.1% ≈ 34.8 條。**

**第六條判準（拿論文自己的數字算出它沒報告的量）：**

- **覆蓋率**：665 條連結 ÷（200 顆 KC × 平均 7 隻爪 ＝ 1,400 隻爪）＝ **47.5%**。論文分別給了「平均 7 隻爪」與「平均 3 個輸入」，但從未把兩者相除。
- **每個嗅小球的平均連結數**：654 ÷ 49 ＝ **13.3**。DA1 與 DC3 的 5.1% ＝ 約 34 條，是平均的 **2.5 倍**；而最低的幾個嗅小球只有 1–2 條。**非均勻的幅度約 30 倍**，這個比值論文沒有給。
- **兩個缺席的嗅小球**：若某個嗅小球在萼部的真實連結比例為 *p*，則在 654 次抽樣中一次都沒抽到的機率是 (1−*p*)^654^。要讓這個機率超過 5%，*p* 必須小於約 **0.46%**（即每 654 條中少於 3 條）。**所以 DA3 與 VL1 的缺席，與「它們的鈕扣很少」是定量相容的**（※ 推論：假設抽樣獨立，而論文的洗牌模型正是這個假設）。論文只定性地說「我們在萼部看得到它們的鈕扣」。

### 圖 4：四種「找不到結構」的檢定

![Figure 4：配對矩陣、同一嗅小球重複輸入、非相同配對、七種分組的相關因子、感覺毛型別分析](../../assets/caron2013-fig4.jpg)

<small>圖片出處：Caron SJC, Ruta V, Abbott LF, Axel R. *Nature* 497(7447):113–117 (2013)，Figure 4。© 2013 Springer Nature，版權屬原出版社，以教學與評論目的整張引用；全文（NIH 作者稿）見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4148081/)。</small>

> **原圖說（Figure 4）：** KCs do not receive structured input. **a** Two glomeruli projecting to the same KC are considered a connected pair. All possible pairs of glomeruli are depicted as squares in a 53 x 53 matrix (51 AL glomeruli and 2 pseudoglomeruli), colored according to their observed frequency in the data (white outlined squares along the diagonal depict the frequency of identical pairs where a glomerulus is paired with itself). **b**, The frequency of KCs receiving two connections from the same glomerulus (an identical pair, gray bars) is compared to the frequency of such cells in 1,000 shuffled data sets (black circles: average, error bars: ± s.d.). **c**, The frequency of KCs receiving input from the same non-identical pair (gray bars) is compared to the frequency of such cells in 1,000 shuffled data sets (black circles: average, error bars: ± s.d.). **d**, Glomeruli are grouped based upon different anatomic or functional parameters. For each listed parameter, the percentage of connections across KCs receiving at least one input from a given group (as shown in f, g, and h for type of sensilla) is divided by the corresponding percentage observed in the full data set (as shown in e). A value of 1 for this quotient would indicate that the distributions across the selected KC groups and the full data set are identical. All analyses were also performed on 1,000 shuffled data sets (black circles, ± s.d.). **e**, The glomerular connections in the data set are grouped according to whether they receive input from an OSN that innervates a basiconic (blue), coeloconic (green), trichoid (red) or uncharacterized sensillum (gray). **f-h**, The distribution of the remaining glomerular connections to the 168 KCs receiving at least one input from a basiconic glomerulus, the 104 KCs receiving at least one input from a coeloconic glomerulus, and the 125 KCs receiving at least one input from a trichoid glomerulus are shown.

**圖說中譯：** KC 收到的輸入沒有結構。(a) 投射到同一顆 KC 的兩個嗅小球視為一組相連的配對。所有可能的嗅小球配對以 53 × 53 矩陣中的方格表示（51 個觸角葉嗅小球與 2 個假小球），依其在資料中觀察到的頻率著色（對角線上白框的方格表示「同一嗅小球與自己配對」的相同配對頻率）。(b) 收到同一嗅小球兩條連結的 KC 頻率（相同配對，灰柱），與 1,000 份洗牌資料中這類細胞的頻率比較（黑圓點：平均；誤差棒：± 標準差）。(c) 收到同一組**非**相同配對輸入的 KC 頻率（灰柱），與 1,000 份洗牌資料比較（同上）。(d) 嗅小球依不同的解剖或功能參數分組。對每一個所列的參數，計算「至少收到該組一條輸入的那些 KC 的連結百分比」（如 f、g、h 所示，以感覺毛型別為例）除以「全資料集中對應的百分比」（如 e 所示）。這個商數等於 1 表示所選 KC 群與全資料集的分布相同。所有分析同樣在 1,000 份洗牌資料上做過（黑圓點，± 標準差）。(e) 資料集中的嗅小球連結，依其 OSN 所支配的感覺毛為基錐毛（藍）、腔錐毛（綠）、毛形毛（紅）或未辨識（灰）分組。(f–h) 分別顯示至少收到一條基錐毛嗅小球輸入的 168 顆 KC、至少收到一條腔錐毛輸入的 104 顆 KC、至少收到一條毛形毛輸入的 125 顆 KC，其餘連結的分布。

**解讀：**

**⚠️ c 格的縱軸標籤與圖說相反。** 圖說把 b 定義為相同配對、c 定義為**非**相同配對（兩格的分格內示意圖也是這樣畫的：b 是兩隻黃爪，c 是一黃一紅），而 **c 格的縱軸印的是 "Number of identical pairs"**。依圖說應為非相同配對。

**⚠️ b 格顯示的不是「與洗牌相符」，而是「比洗牌少一半」，而論文寫 not significantly different。** 先把觀察值驗算一遍：本庫從圖判讀，約 9 組相同配對出現在 1 顆 KC 上、約 1 組出現在 2 顆 KC 上，3 顆以上為零，**9 × 1 ＋ 1 × 2 ＝ 11 ＝ 正文說的「只有 11 顆 KC 收到同一嗅小球的兩條輸入」**（✓）。接著看洗牌（誤差棒；**圖說說黑圓點是洗牌平均，但圖上看不到任何黑點**，所以本庫取誤差棒的中點當平均）：

| 出現在幾顆 KC 上 | 觀察（灰柱） | 洗牌（誤差棒範圍 → 中點 ± s.d.） | 涵蓋嗎 |
|---|---|---|---|
| 1 顆 | 9 | 6.2–12.3 → 9.3 ± 3.1 | 涵蓋 |
| 2 顆 | 約 0.9 | **2.3–5.9 → 4.1 ± 1.8** | **沒有涵蓋**（誤差棒整段懸在灰柱上方） |
| 3 顆 | 0 | **0.3–2.8 → 1.6 ± 1.2** | **沒有涵蓋** |
| 4–5 顆 | 0 | 0 至約 1 | — |

**把各格依「幾顆 KC」加權相加：洗牌期望約 9.3 ＋ 4.1 × 2 ＋ 1.6 × 3 ＋ … ≈ 24–25 顆 KC 帶有重複輸入，而觀察到的是 11 顆，約一半。** 論文正文自己寫檢定的是「significantly above **or below** chance expectations」（第 205–206 行），然後在第 222–223 行把這個結果寫成 not significantly different，**沒有給任何數值**。

**方向要說清楚：這個偏離不是「有結構」的那一種。** 「同一顆 KC 比隨機更少收到同一個嗅小球的兩條輸入」若為真，意思是接線**避開**重複——那仍然是一種非隨機，只是方向與「偏好特定組合」相反。本庫不主張它顯著（±1 標準差不是檢定，而且每顆 KC 只追到約一半的爪，漏掉的爪會系統性地減少被偵測到的重複，見「問題與限制」第 1 條）。**本庫主張的是：論文呈現了一個肉眼可見的偏離，而它一個數字都沒有給。**

**⚠️ d 格裡有三條的灰柱落在自己的誤差棒之外，而論文把七條一視同仁地讀成「與 1 相符」。** 關鍵在於**誤差棒畫的是洗牌分布、不是觀察值的誤差**（七條誤差棒的中點全部貼在 1.00，這本身就證實了這一點）。本庫以 0 與 1.2 的刻度校正後逐條判讀：

| 分組 | 觀察（灰柱） | 洗牌（誤差棒） | 灰柱在棒內？ |
|---|---|---|---|
| Type of sensillum | 1.02 | 0.94–1.05（± 0.05） | 是 |
| Odor response profile | 1.01 | 0.97–1.03（± 0.03） | 是 |
| PN overlap (calyx) | 0.96 | 0.97–1.03 | **否**（差一點） |
| PN overlap (lateral horn) | 0.98 | 0.98–1.02 | 擦邊 |
| Zonal overlap | 0.88 | **0.80–1.16（± 0.18，最長）** | 是 |
| PN lineage | 1.00 | 0.99–1.01（± 0.01，最短） | 是 |
| **Fru expression** | **0.90** | 0.96–1.05（± 0.04） | **否，約 2.3 個標準差之外** |

**所以七條之中最接近「有東西」的是 Fru 表現那一條**——收到一條 Fru 陽性輸入的 KC，其餘輸入落在 Fru 陽性嗅小球的比例比全資料集低約 10%。**而這一條要特別小心**：第二批 100 顆 γ KC 正是用 `Fruitless-GAL4` 挑出來的（見 3.7），所以「Fru 表現」這個分組與取樣方式直接相關，偏離不一定來自接線。論文沒有把這兩件事放在一起。

**誤差棒的長短也值得記一筆，因為它就是檢定力。** 最短的是 PN lineage（± 0.01），最長的是 Zonal overlap（± 0.18）——**同一張圖上差了 18 倍**。Zonal overlap 的灰柱離 1 最遠（0.88）卻仍在棒內，只因為那一條的洗牌分布本來就寬。**把七條並排畫成同一種符號，會讓讀者以為七個檢定一樣有力。**（以上全為本庫從圖判讀；論文沒有給任何一條的數值，也沒有做檢定。）

**e–h 四格示範的是 d 格的算法，而這四格本身就說明了檢定的保守性。** e 是全資料集的分布（基錐毛約 49%、腔錐毛約 20%、毛形毛約 25%、未辨識約 4%），f–h 是三個子群的分布——**四張圖幾乎一模一樣**。要注意這個檢定問的是「收到 B 類一條輸入之後，其餘輸入的**類別組成**會不會改變」，**它偵測不到更細的結構**：例如「某個特定的嗅小球偏好另一個特定的嗅小球」若發生在同一個感覺毛類別之內，類別組成不會變。那一層由 a 格與 c 格的配對分析負責，而配對分析的期望計數極低（見下）。

**第六條判準（拿論文自己的數字算出它沒報告的量）：**

- **f–h 的 KC 數可以回推覆蓋率**：168 顆 KC 至少收到一條基錐毛輸入、104 顆至少一條腔錐毛、125 顆至少一條毛形毛，三者相加 ＝ 397，而 KC 只有 200 顆——**平均每顆 KC 橫跨約 2 個感覺毛類別**（397 ÷ 200 ＝ 1.99）。既然每顆 KC 平均只追到 3.4 個輸入，**這個數字本身就說明輸入在類別上是散開的**（若輸入依類別聚集，多數 KC 應只落在 1 個類別）。論文沒有做這個計算，而它比 d 格的商數更直觀。
- **配對分析的期望計數有多低**：665 條連結分給 200 顆 KC，每顆平均 3.3 條，產生的配對數約為 200 × C(3.3, 2) ≈ **760 組**；而可能的配對有 1,378 種。**平均每種配對的期望計數約 0.55**。在這種稀疏度下，「某一對特別常共現」要高到什麼程度才能被偵測到？**論文沒有回答，而這正是檢定力的問題。** 觀察到的最高值是 DA1–DC3 的 9 顆 KC——注意 DA1 與 DC3 各自都是最常見的嗅小球（各 5.1%），所以在洗牌模型下它們本來就最常相遇（期望約 665 × 0.051 × 0.051 × … ，※ 本庫不逐項重算，只指出方向）。
- **a 格的色階上限是 9**，恰好等於 DA1–DC3 這一對。也就是說，**整張 53 × 53 矩陣裡最紅的那一格就是兩個最常見嗅小球的組合**——這與「結構來自分布不均勻、不是來自搭配偏好」的結論一致。

---

## 相關

- 概念：[[c-sparse-coding]]（本篇是「解剖層的隨機性」這一欄的第四筆，也是最早的一筆）、[[c-kc-mbon-plasticity]]、[[c-valence-coding]]、[[c-connectome-model]]
- 實體：[[e-kenyon-cell]]、[[e-mushroom-body]]、[[e-accessory-calyx]]、[[e-pa-gfp]]、[[e-gcamp]]、[[e-ok107-gal4]]、[[e-hemibrain]]、[[e-projection-neuron]]、[[e-hallem-carlson-2006]]
- 主題：[[t-stereotypy-to-individualization]]（本篇是該頁的上游來源）、[[t-dopamine-to-plasticity]]
- 綜述：[[syn-contradictions]]（空缺 3.44；**2026-12-08 另新增矛盾 1.28 ——本篇摘要的「不同類別的 KC 也不像是優先整合來自特定嗅小球組合的輸入」與 [[s-chan-2026-biased-connectivity-categorization]] 的圖 1D 正面牴觸，兩篇的洗牌模型不同，未裁決**）、[[syn-changelog]]
- 來源：[[s-chan-2026-biased-connectivity-categorization]]（2026，**本篇摘要那一句的反例**：αβ 與 α′β′ 接「食物氣味 PN」比洗牌多，*p* < 0.001；它的洗牌不保留嗅小球的連結豐度，而本篇的保留——裁決只需把其中一篇的分組套進另一篇的洗牌，見矛盾 1.28）
- [[numbers]] — 本篇貢獻了 200 顆 KC 的追蹤規模、爪數與覆蓋率、嗅小球分布與配對統計
- 待開頁面：[[e-gh146-gal4]]（投射神經元驅動品系；本篇與庫內數篇使用，值得回查門檻）、`e-synaptobrevin-gal4`、`e-fruitless-gal4`、`c-glomerulus`（嗅小球）、[[e-projection-neuron]]、`c-microglomerulus`、`e-texas-red-dextran`

## 出處

Caron SJC, Ruta V, Abbott LF, Axel R (2013). Random convergence of olfactory inputs in the *Drosophila* mushroom body. *Nature* 497(7447):113–117. https://doi.org/10.1038/nature12063

本篇為付費期刊論文，版權屬 **Springer Nature**。NIH 作者稿可於 https://pmc.ncbi.nlm.nih.gov/articles/PMC4148081/ 免費閱讀（PMC4148081，2014-08-28 起開放）。**本庫不散布全文 PDF**；本頁四張圖以教學與評論目的整張引用，逐圖標明出處與版權。PDF 首頁的使用條款原文：「Users may view, print, copy, download and text and data-mine the content in such documents, for the purposes of academic research, subject always to the full Conditions of use: http://www.nature.com/authors/editorial_policies/license.html#terms」。
