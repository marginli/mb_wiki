---
title: "The larval Drosophila mushroom body balances lateralized sensing and interhemispheric integration"
citation: "Sci Adv 12, eaeg1229 (2026). doi: 10.1126/sciadv.aeg1229 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13537232/)"
created: 2026-12-03
updated: 2026-12-03
tags: [source, active, mb-memory-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2026-The%20larval%20Drosophila%20mushroom%20body%20balances%20lateralized%20sensing%20and%20interhemispheric%20integration.pdf -->

# The larval *Drosophila* mushroom body balances lateralized sensing and interhemispheric integration

**幼蟲果蠅的蕈狀體在「分邊感覺」與「兩半腦整合」之間取得平衡**

| 項目 | 內容 |
|---|---|
| **出處** | Sci Adv 12, eaeg1229 (2026). doi: 10.1126/sciadv.aeg1229 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13537232/) |
| 日期 | 投稿 2026-02-03、接受 2026-07-24、出版 2026-09-02（PDF 末頁）。PDF 內嵌建立日期 2026-08-28。本刊無「線上先行」與刊期之分（連續出版，文章編號 eaeg1229） |
| 通訊作者 | Aravinthan D. T. Samuel（samuel@physics.harvard.edu），哈佛大學物理系與腦科學中心。PDF 只有英文名 |
| 作者 | 共 3 人：David M. Zimmerman、Benjamin L. de Bivort、Aravinthan D. T. Samuel。**PDF 沒有標共同第一作者**；作者貢獻欄寫軟體、形式分析、資料整理、視覺化全由 D.M.Z. 一人負責。**與本庫有關的人：Samuel 是本庫來源 [[s-eschbach-2021-learned-innate-valence-integration]] 的共同作者（該篇 17 人之一；本庫該頁原寫「共 16 人」而名單列了 17 個名字，2026-12-03 兩頁一併更正）**；de Bivort 是本篇引用文獻 45（Gaudry 等 2013，成蟲嗅覺側別化）的共同作者，該篇不在本庫 |
| 機構 | 四個掛名單位，全部在哈佛大學：1 生物物理研究生學程；2 物理系；3 腦科學中心；4 生物有機體與演化生物學系 |
| 資料庫 | **無新建資料庫、無公開程式碼。** 資料可得性聲明只寫「All data needed to evaluate the conclusions in the paper are present in the paper and/or the Supplementary Materials」，並聲明本研究沒有產生新材料。分析用的現成軟體有具名：itk-elastix、napari、MARGO、MAGATAnalyzer（見方法） |
| 補充資料 | 補充圖 S1–S7（單一檔 `sciadv.aeg1229_sm.pdf`）。**本庫全部未取得**（2026-12-03：出版社 suppl_file 路徑回 HTTP 403，Europe PMC 的 supplementaryFiles 回 503，PMC 的 `articles/instance/.../bin/` 路徑與 OA 封包服務都回 404）。**受影響最大的一項：圖 4 的行為樣本數「完整的樣本數資訊」依圖說只在圖 S5**，所以本頁登記不到光遺傳轉彎實驗的 N |
| 編輯／審查 | *Science Advances*，**沒有具名審查制**；PDF 未列編輯與審查人。本篇另有 bioRxiv 預印本（doi:10.1101/2025.03.02.641007，2025-03，Europe PMC 編號 PPR984466），**本庫未取得該版本，不作版本比對** |

> 與本庫有關的人：通訊作者 Samuel 同時是 [[s-eschbach-2021-learned-innate-valence-integration]] 的作者之一，而本篇用的五條 MBON split-GAL4 品系（含 `SS02163`）正是出自該篇；兩篇在同一套幼蟲細胞命名上可以直接對話。
>
> **本篇為 Creative Commons Attribution（CC BY 4.0）開放取用**（PDF 首頁版權欄：Copyright © 2026 The Authors... Distributed under a Creative Commons Attribution License 4.0 (CC BY)）。圖片與全文可自由使用與散布，本頁仍逐圖標明出處與授權。依本庫政策，全文 PDF 不進 repo，資料表「出處」列連到 PMC 免費全文。

---

## 為什麼重要

> 本節說的是這篇論文在本知識庫裡的位置。**完全不熟果蠅嗅覺迴路的讀者請先看「科普文」一節。** 本頁的三個標記先交代：像 [[e-kenyon-cell]] 這樣的雙中括號是指向本庫另一頁的內部連結；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據；「？待查」是值得查證但目前沒有來源可以回答的事，標了就先不填。

**先把本頁反覆出現的六個詞固定下來。** **同側（ipsilateral）**＝與受刺激的那一邊在同一側；**對側（contralateral）**＝在另一邊。**背器（dorsal organ, DO）**＝幼蟲的鼻子，左右各一個，裡面是嗅覺受體神經元的細胞體所在的背器神經節。**蕈狀體輸入神經元（MB input neuron, MBIN）**＝伸進蕈狀體各區室、負責送進獎懲訊號的調節性神經元，在幼蟲文獻裡它涵蓋多巴胺神經元與其他單胺神經元（本篇用 `Vmat-T2A-GAL4` 一次標記全部單胺神經元）；本庫其他頁談成蟲時習慣直接寫 DAN，兩者不是同義詞，**引用時要分清楚**。**蕈狀體輸出神經元（MBON）**＝讀取 Kenyon 細胞（KC）訊號、把價值送往下游的細胞。**區室（compartment）**＝蕈狀體沿長度切出的一格一格，每格由固定的 MBIN 與 MBON 配對（見 [[c-mb-compartment]]）。

**本篇的核心主張是一句話：幼蟲的蕈狀體既不是完全分邊，也不是完全合併，而是分層處理——輸入層（KC）幾乎完全分邊，調節層（MBIN）幾乎完全合併，輸出層（MBON）則一型一個樣。**

**這對本庫有五層意義。**

第一層，**本庫第三篇整篇做在幼蟲身上的來源**（前兩篇是 [[s-eschbach-2021-learned-innate-valence-integration]] 與 [[s-franke-2026-octopamine-tunes-dan]]，後者於 2026-12-03 同日收錄）。三篇用的是同一套幼蟲命名（MBON-a2、m1 這種單字母加數字的名稱，出自幼蟲連結體），所以本庫的幼蟲角落第一次有三篇可以互相對照。

第二層，**它是本庫第一篇把「左右」當成主變項的來源。** 庫內此前 42 篇來源，**氣味**刺激一律兩側同時給，「同側／對側」這個軸在嗅覺上從來沒有被操作過。（**唯一沾到邊的是 [[s-aso-2023-upwind-neurons]]**：該篇切除成蟲單側的觸角芒來測風覺，迎風位移由約 0.10 掉到約 0.03，但那是風不是氣味，而且它量的是行為、不是分邊的神經反應。）本篇用脈衝雷射把一側的觸角神經燒斷（論文結果節說那是「紫外」雷射，方法節卻寫輸出調到 435 nm，**兩者對不上**，見限制那一節的不一致表 f），造出「只有一邊聞得到」的幼蟲，再逐層量左右。**由此可以看出庫內既有結果的一個共同盲點：所有「某某 MBON 對某氣味的反應」都是雙側輸入下量的，不知道其中有多少是對側來的。**

第三層，**它直接接上 [[t-mbon-to-action]]。** 該頁談的是「MBON 的活動怎麼變成動作」。本篇加進一個新的維度：**只點亮左右一對 MBON 當中的一顆，果蠅的轉彎就有左右偏向**——點亮推動趨近的 MBON-m1，往該顆細胞所在那一側的轉彎減少得比另一側多；點亮推動躲避的 MBON-a2，往該側的轉彎增加得比另一側多（圖 4D）。兩型 MBON 的價值標定（m1 趨近、a2 躲避）來自 [[s-eschbach-2021-learned-innate-valence-integration]]，本篇沒有重做，而是直接引用並在同一批品系上加做側別。

第四層，**它讓 [[e-larval-l1-connectome]] 這個實體頁剛好湊到開頁門檻。** 使用者 2026-12-01 裁示「只拿幼蟲連結體的比例來比、沒有用到資料的，不算引用它；等有來源真正用到那份資料再開」。本篇的圖 3D 與圖 4F 是**作者自己從已發表的一齡幼蟲連結體裡數出來的突觸數目**（不是轉述別人算好的比例），而 [[s-eschbach-2021-learned-innate-valence-integration]] 的圖 2i 也是重新分析同一份資料。兩篇都構成「實際使用」，所以本次依門檻開了 [[e-larval-l1-connectome]]。

第五層，**它給本庫補上一個完全空白的行為層面：果蠅幼蟲怎麼靠兩邊的鼻子找氣味。** 庫內既有的導航資料只有成蟲的迎風移動（[[s-aso-2023-upwind-neurons]]）與幼蟲的轉彎率（Eschbach 2021），沒有一篇談過「兩側比較」。本次依同樣的門檻開了 [[c-larval-chemotaxis]]。

**接著是最需要警覺的五點，本頁其餘每一句的份量都由它們決定。**

**其一，整篇論文沒有任何學習實驗。** 本篇量的是天真幼蟲的氣味反應與人工活化造成的轉彎，**沒有一次訓練、沒有一個記憶測驗**。「學到的東西要能在兩側通用」是討論節的推論（作者用的字是 propose），不是本篇測出來的。本頁凡提到記憶的地方都要讀成「作者據此認為」。

**其二，最關鍵的那個結論是陰性結果。** 「MBIN 把訊號左右對稱化」靠的是圖 2F 十格比較在 Holm 校正後**沒有一格顯著**。陽性對照是有的——同一套燒斷手術在圖 1 的 KC 上做出近乎全有全無的差異，所以手術確實有效；但**本篇沒有做檢定力分析，也沒有做等價性檢定**，每格只有 8 隻幼蟲。「測不出差異」與「真的沒有差異」在本篇裡分不開。

**其三，MBON-m1 的那個「保留側別」，方向和 MBON-c1 是相反的。** 正文只寫「MBON-c1 與 MBON-m1 幾乎完美地保留了刺激側別的資訊」，**沒有寫出方向**。回查圖 3G，c1 的顯著差異是同側大於對側，**m1 是對側大於同側**（圖 3E、3F 更清楚：m1 的同側峰值只有約 2%，對側升到約 6–7% ΔF/F₀；※ 從圖判讀，誤差約 ±1 個百分點）。這與圖 3D 一致——m1 的突觸前位點大多在對側。※ 推論（本頁依圖 3C、3D 的軸突分布推得，論文沒有寫）：**m1 的樹突在完好那一側、軸突越過中線，所以成像看到的是「訊號出現在對側軸突」，那是保留了側別、不是對側的氣味把它叫起來。** 這一點若誤讀，整個結論的方向就反了。

**其四，光遺傳的對照組比的不是同一個比較。** 實驗組（1 顆標記）比的是「同側轉彎 vs 對側轉彎」；對照組（0 顆或 2 顆標記）沒有「同側」可言，比的是「左 vs 右」（圖 4C、4E 的圖例寫的就是 left／right）。正文寫「這些不對稱在對照動物身上不存在」，**但對照組在構造上就量不到同側／對側的不對稱**。它們能排除的是「光本身造成左右偏向」，不是「兩顆都點亮時不對稱消失」。※ 本庫稽核。

**其五，趨化性那一組的效應量很小，而且圖上畫的和正文報的不是同一個統計量。** 正文寫「trans 組的趨化分數顯著高於 cis 組，∆[chemotaxis score] = 0.30 ± 0.11」，而圖 5D 畫的是小提琴圖加中位數（※ 從圖判讀：cis 中位數 0.83、trans 1.44，差 0.61）。圖 5D 的圖說也寫 "significantly higher **mean** chemotaxis scores"。**平均與中位數不同是正常的**（trans 組有一個約 −4.6 的極端值），但本頁引用時一律以正文的平均差 0.30 ± 0.11 為準，不把圖上的中位數差當成效應量。另外，**那個「± 0.11」是什麼，全篇沒有交代**（已 `grep` 過 `±` 與 `s.e.m`：圖 1E/F、2D/E、3E/F 的陰影是自助法 95% 信賴區間，圖 3D 的誤差棒是 s.e.m.，圖 4C–E 的陰影是 ±1 s.e.m.；**只有圖 5D 與這個 ∆ 值沒有定義**）。

---

## 論文摘要（原文與中譯）

> Bilaterian animals must integrate sensory input from both sides of their bodies to make coherent perceptual decisions. In *Drosophila* larvae, olfactory receptor neurons target the ipsilateral brain hemisphere. Using calcium imaging, unilateral sensory perturbations, connectome analysis, and optogenetics, we identified the mushroom body (MB) as a key substrate for interhemispheric integration. Kenyon cell odor responses were almost entirely ipsilateral, indicating minimal coupling between the two MBs at the input level. In contrast, modulatory MB input neurons (MBINs) responded symmetrically to unilateral stimulation, suggesting broad pooling of reinforcement signals across hemispheres. Nevertheless, some MB output neurons (MBONs) preserved stimulus laterality up to 5 synapses from the sensory periphery, and asymmetric activation of these MBONs biased turning behavior. We also demonstrate that larvae can exploit instantaneous spatial comparisons for navigation in certain sensory contexts. These findings suggest that the deeply lateralized architecture of the larval olfactory system balances the need for interhemispheric integration with the advantages of parallel sensory processing.

**中譯**（本節為忠實翻譯，非自撰內容）：兩側對稱的動物必須把身體兩邊的感覺輸入整合起來，才能做出前後一致的知覺決策。在果蠅幼蟲身上，嗅覺受體神經元投射到同側的腦半球。我們結合鈣成像、單側感覺擾動、連結體分析與光遺傳學，指認出蕈狀體（MB）是兩半腦整合的一個關鍵基質。Kenyon 細胞的氣味反應幾乎完全是同側的，顯示在輸入層兩個蕈狀體之間的耦合極小。相對地，調節性的蕈狀體輸入神經元（MBIN）對單側刺激的反應是對稱的，提示增強訊號在兩半腦之間被廣泛地匯聚。儘管如此，有些蕈狀體輸出神經元（MBON）在離感覺周邊**多達 5 個突觸**的位置仍保留了刺激的側別，而且不對稱地活化這些 MBON 會使轉彎行為產生偏向。我們另外證明，在某些感覺情境下幼蟲能利用瞬時的空間比較來導航。這些發現提示，幼蟲嗅覺系統這種深度分邊的架構，是在「需要兩半腦整合」與「平行感覺處理帶來的好處」之間取得平衡。

> **⚠️ 摘要與正文的分寸不同，本頁依討論節的分寸寫。** 摘要寫 "we identified the mushroom body (MB) as a key substrate for interhemispheric integration"；討論節的對應句是 "we identified the MB as the first major site where olfactory signals from the left and right DOs are combined"。**「第一個主要位置」比「關鍵基質」弱得多**，而且後者才對應本篇實際做的事（逐層往下找第一個合併點）。另外摘要說 MBIN 的對稱「提示增強訊號被廣泛匯聚」，而那是一個校正後不顯著的結果（見「其二」）。

---

## 科普文

人有兩個鼻孔，狗有兩個，果蠅的幼蟲——也就是蛆——也有兩個。**為什麼要兩個？** 一個顯而易見的好處是：左右兩邊聞到的濃度不一樣，就知道氣味從哪邊來，可以直接轉過去。這叫「兩側比較」。可是大腦也有相反的需求：如果昨天你用左邊鼻孔聞到某個味道、同時吃到苦頭，今天用右邊鼻孔聞到同一個味道，你當然應該照樣躲開。**這就要求兩邊的資訊在某個地方合併起來。**

「要分開」和「要合併」是兩個互相衝突的要求。腦是怎麼同時滿足它們的？這篇論文就是來回答這個問題的，而它選了一個特別乾淨的材料。

**為什麼選果蠅幼蟲？因為它的嗅覺系統小到可以一條一條數，而且它的接線方式剛好和人類比較像。** 成年果蠅的嗅覺神經是「一條分兩邊」的——每一條嗅覺神經元都同時送訊號到左右兩個腦半球，所以左右的資訊在進腦的第一步就混在一起了。幼蟲不是這樣：**幼蟲左右兩個鼻子（學名叫背器，dorsal organ）的神經幾乎只送到同一側**，跟哺乳動物一樣。而且幼蟲的每一種嗅覺受體，左右各只有**一顆**細胞在用，總共 21 種。整套系統小得可以逐顆追蹤。

研究者要做的第一件事，是造出「只有一邊聞得到」的幼蟲。他們的辦法很直接：把幼蟲固定在一片微流道晶片裡（晶片用水流把氣味送到幼蟲頭前，5 秒給氣味、30 秒沖洗，可以重複很多次），然後用一道一道脈衝雷射**把一側的神經燒斷**——一次發 10 個脈衝、每個約 170 微焦耳，打到那條神經在顯微鏡下看得見地斷掉為止。燒斷之後立刻開始量，免得腦有時間自己調整。這樣一來，一邊的鼻子還通，另一邊斷了；訊號出現在哪一側、沒出現在哪一側，就一目了然。**哪一邊被燒斷是隨機決定的**，所以「同側」「對側」這兩個詞指的是相對於還通的那一邊，不是固定的左或右。

接著他們沿著嗅覺的路徑一層一層往下量，用的是一種會隨鈣濃度變亮的螢光蛋白（GCaMP），神經元活動時鈣會進來，就會看到亮度上升。

**第一層：代表氣味的細胞，幾乎完全分邊。** 蕈狀體（mushroom body，果蠅腦中負責把氣味和好壞結果連起來的構造）裡有一群叫 Kenyon 細胞的神經元，「哪一群在活動」就代表是哪個氣味。研究者給了五種化學結構差很多的氣味，結果同一側的 Kenyon 細胞每一種都有明顯反應，**對側幾乎什麼都沒有**（圖 1E、1F）。只有一種氣味例外——1-戊醇（1-pentanol）——在對側看得到一點反應，而這種氣味剛好是唯一會用到一條「兩邊都收」的上游通道的。**兩個蕈狀體在輸入這一層，等於兩套各自獨立的系統。**

這就逼出一個問題：如果氣味的代碼在這裡就分邊了，那「在左邊學到的教訓怎麼在右邊也算數」？

**第二層：送獎懲訊號的細胞，幾乎完全合併。** 蕈狀體的每一格都有專門的細胞負責送進「好」或「壞」的訊號，統稱蕈狀體輸入神經元（MBIN）。研究者把這些細胞全部標上螢光，**照論文正文的說法是「取了 11 格中的 9 格」的活動，而圖上畫出來是 10 欄**——因為其中兩格（中趾與下趾）在顯微鏡下分不開，圖說寫明把它們合併成一欄（這一點後面「專業文」還會再說一次）。結果和上一層完全相反：**不管刺激的是哪一邊的鼻子，兩側的反應強度都差不多**，做完多重比較校正之後沒有任何一格有顯著差異（圖 2F）。作者因此認為，獎懲訊號是「廣播」出去的——兩個蕈狀體同時收到，所以學習時兩邊會一起改變。

**這裡要說清楚一件事：「沒有顯著差異」不等於「真的一樣」。** 每一格只量了 8 隻幼蟲，十格一起做校正；論文沒有做檢定力分析，也沒有用專門檢驗「兩者相當」的統計方法。這組資料能說的是「看不出左右差別」，不能說「左右確實相同」。這一點很重要，因為它是整篇論文的轉折點。

**第三層：輸出的細胞，一型一個樣。** 蕈狀體的訊號要往下送，靠的是輸出神經元（MBON）。幼蟲有 24 型，研究者挑了五型來量，結果散得很開（圖 3）：

- **MBON-c1**：同側反應明顯，對側幾乎沒有。它的接線完全在同一側，所以這個結果本來就可以預測。
- **MBON-m1**：也保留了側別，**但方向是反的**——訊號出現在對側。原因是它的樹突（收訊號的那端）在一側，軸突（送訊號的那端）跨過中線到另一側，而研究者量的正是軸突那一端。所以「訊號出現在對側」代表的是「側別資訊沒有被抹掉」，不是「它對另一邊的氣味有反應」。
- **MBON-a2**：同側明顯高於對側（峰值約 6.5% 對 2.5%，差約 2.6 倍），差異顯著。
- **MBON-i1 與 MBON-h1/h2**：兩側反應差不多，看不出側別。

**最有意思的是 MBON-m1 為什麼會這樣。** 這顆細胞在文獻裡被稱為「匯聚神經元」——它不只收 Kenyon 細胞的訊號，還收好幾格其他 MBON 的訊號，以及另一個腦區（側角）的訊號，被認為是把整合過的結果交給運動系統的那一棒。照理說這麼「會整合」的細胞應該左右不分才對，實際上它卻把側別保留得很完整。作者的解釋是：**那些跨過中線、兩側都收的 MBON（h1/h2 和 k1）送給 m1 的是抑制性的訊號，而 m1 真正的興奮性輸入幾乎都來自同一側。** 換句話說，混合的那部分是用來「扣分」的，不是用來「加總」的。

**最後一步：這個保留下來的側別有用嗎？** 研究者改做行為實驗。他們用一種遺傳技巧，讓同一型 MBON 的左右兩顆細胞**隨機**裝上光敏開關——有些幼蟲一顆都沒裝、有些裝一顆、有些兩顆都裝；事後再用顯微鏡回頭確認每一隻裝了幾顆。然後把幼蟲一隻一隻放進小競技場，用紅光照它們，看轉彎往哪邊偏。

結果：**只裝一顆的時候，轉彎真的會偏。** 推動趨近的 MBON-m1 被點亮時，幼蟲整體轉彎變少，而且往細胞所在那一側的轉彎減少得比另一側多；燈一關，往那一側的轉彎又反彈得比較多。推動躲避的 MBON-a2 被點亮時方向相反：轉彎整體變多，往細胞那一側增加得比較多。而兩側反應對稱的 MBON-h1/h2，點亮一顆時左右沒有差別——這和它「傳遞的是合併過的資訊」是相符的。

**不過這組對照要小心讀。** 「一顆都沒裝」和「兩顆都裝」的幼蟲，根本沒有「細胞在哪一側」可言，所以它們比的是左轉和右轉有沒有差，不是同側和對側有沒有差。它們排除的是「紅光本身讓幼蟲偏一邊」，不是「兩顆都點亮時不對稱就消失了」。

論文的最後一組實驗換了個問法：**幼蟲真的會用兩邊的鼻子做比較嗎？** 先前有很漂亮的研究證明，只剩一顆嗅覺神經元的幼蟲照樣能沿著氣味濃度爬上去——它靠的是「一邊爬一邊左右擺頭、比較前後時刻的濃度」，這是時間上的比較，不需要兩個鼻子。那還需要兩個鼻子嗎？

研究者做了一個「假的氣味梯度」：不給真氣味，改用光。他們讓幼蟲的 42a、42b 這兩種吸引型嗅覺神經元隨機裝上光敏開關（左右各兩顆，共四顆），然後照一片中間最亮、往外指數遞減的紅光。對幼蟲來說，往中間爬就等於氣味變濃。關鍵在於比較兩組：**兩顆開關都在同一邊（稱為 cis）的幼蟲，和一邊一顆（稱為 trans）的幼蟲。** 兩組的開關數目一樣多，差別只在分佈。

**結果 trans 組比 cis 組爬得好一點，而且統計上顯著**（趨化分數平均高 0.30 ± 0.11）。這裡的**趨化分數**是這樣算的：先量一隻幼蟲在整段測驗裡「自己身上的光強度」淨增加了多少（往中間爬就會增加），再減掉同一類對照幼蟲的平均值（對照組基因完全相同，只是飼料裡少了光敏開關運作所需的那種化合物——全反式視黃醛（all-trans retinal），所以照光也不會被活化），最後除以那群對照的標準差——**所以它是一個以對照組為尺標的相對分數，不是爬了幾公釐**。更能說明問題的是另一個比較：cis 組和「只裝一顆」的幼蟲**沒有顯著差別**。也就是說，在同一邊多加一顆幾乎沒有用，加在另一邊才有用。作者進一步分析軌跡，認為這個好處主要來自「彎著爬的時候微調方向」（weathervaning），不是來自「更常往上坡方向轉」。

**不過這個優勢很小，作者自己也這麼說。** 他們用的梯度很平緩，左右兩個鼻子之間的濃度差本來就很小，所以「兩側比較」在這裡只是補充，主力仍然是時間上的比較。

**最後一點最容易被誤讀，請讀完這一句再走：這篇論文從頭到尾沒有做過一次學習實驗。** 它量的是天真幼蟲的反應，和人工點亮細胞造成的轉彎。「獎懲訊號左右對稱是為了讓記憶能跨邊通用」是作者看了這些資料之後提出的解釋，不是本篇測出來的結論——要驗證它，必須在單側訓練之後測另一側的記憶，而那個實驗本篇沒有做。

---

## 專業文

### 一、概述

**主要問題：** 兩側對稱的神經系統如何同時滿足兩個互相衝突的需求——把左右的感覺輸入合併成單一知覺，以及保留左右差異以供定向行為使用？本篇以果蠅幼蟲的嗅覺系統為材料，不預設只有一個整合位置，而是**沿迴路逐層量左右耦合的程度**，問「在哪一層分開、在哪一層合併、在哪一層被行為讀出」。

**重要性：** 幼蟲嗅覺系統在接線上同時具備三個在別處很難湊齊的條件——(a) 嗅覺受體神經元幾乎只投射到同側（與哺乳類相同，與成蟲果蠅相反）；(b) 21 種受體各只有一對細胞，操作單一感覺神經元即可完全控制一個嗅小球的輸入；(c) 一齡幼蟲有完整的突觸解析度連結體。所以「解剖上可能耦合」與「功能上是否耦合」可以分開檢驗，而這正是本篇的做法。

**發表當時的領域現狀（2026）：** 哺乳類方面，體感（Li 等 2015、2016）、聽覺（Calhoun 等 2023、van der Heijden 等 2019）與嗅覺（Grimaud 等 2024、Imai & Sakano 2008、Kuruppath 等 2021）的半腦間整合機制都在探索中；梨狀皮質同時含有雙側與單側神經元，兩者的比例可能受經驗塑造（Grimaud 等 2024）。昆蟲方面，半腦間整合研究得最徹底的是蜜蜂：單側學到的氣味聯結可以從另一側取出（Sandoz & Menzel 2001、Sandoz 等 2002），而這個轉移在蕈狀體輸出層有神經對應物——原本對對側刺激沒有反應的 MBON，在單側制約之後被徵召來編碼「氣味＋學習時是哪一側」的複合表徵（Strube-Bloss 等 2016）；蜜蜂若被剝奪雙側輸入或接受部分單側蕈狀體損傷，就解不開非基本型的辨別作業（Komischke 等 2003、2005）。**幼蟲蕈狀體是否執行類似的運算，在本篇之前是空白。** 幼蟲這一側的背景則來自連結體：一齡幼蟲嗅葉的完整接線圖（Berck 等 2016）、蕈狀體的完整連結體（Eichler 等 2017）與全腦連結體（Winding 等 2023），都顯示蕈狀體的外在神經元（MBIN 與 MBON）在中線附近形成一叢密集的交叉連結，有時被稱為蕈狀體的「交叉」（MB "chiasm"，Thum & Gerber 2019）。**以上文獻本庫都沒有收錄，本節只照本篇的引用轉述。**

### 二、方法

```mermaid
flowchart TD
  A["果蠅飼養<br/>22 °C、60% RH、12–12 光週期<br/>葡萄汁瓊脂板＋酵母糊產卵"] --> B{"實驗類型"}
  B -->|"成像：晚期一齡幼蟲<br/>（產卵後 2 天）"| C["微流道晶片<br/>8 通道；5 s 氣味／30 s 清水沖洗<br/>幼蟲以 0.1% Triton X-100 推入、背側朝物鏡"]
  B -->|"行為：早期三齡幼蟲<br/>（產卵後 3–4 天）"| G["24 格單隻競技場盤<br/>瓊脂塗層；投影機＋紅外背光＋紅外相機"]
  C --> D["單側雷射燒斷<br/>365 nm 脈衝染料雷射調到 435 nm<br/>10 個脈衝／約 170 µJ／10 Hz<br/>打在背器神經節與嗅葉之間的觸角神經<br/>燒斷側隨機；燒完立刻成像"]
  D --> E["旋轉盤共軛焦（Yokogawa／Nikon）<br/>40×／1.15 水鏡、EMCCD（Andor iXon）<br/>PIFOC 壓電掃描：約 18 ± 4 層、間距 1.5 µm<br/>體積掃描率 0.9 ± 0.2 Hz"]
  E --> F["影像分析<br/>itk-elastix 群組非線性配準 → napari 手工畫 ROI<br/>訊號取 ROI 內原始螢光的第 90 百分位<br/>F0 ＝ 刺激前 5 s 平均；峰值 ＝ 刺激期間最大值"]
  G --> H["光遺傳活化<br/>投影機光經 600 nm 濾片<br/>強度 5 µW mm⁻²<br/>酵母糊加全反式視黃醛 100 mM"]
  H --> I["MARGO 追蹤 → MAGATAnalyzer 分析<br/>事後以倒立共軛焦顯微鏡逐隻數標記的細胞數（0／1／2）"]
```

**基因工具（表 1 與方法節）。** 成像用兩套效應子品系：圖 1 用 `UAS-GCaMP6m; Orco-RFP`；其餘全部實驗用 `UAS-syt::GCaMP6s, MB247-RFP; Orco-RFP`——`syt::GCaMP6s` 是帶突觸小泡蛋白標籤、會被運到突觸前末梢的 GCaMP（見 [[c-presynaptic-calcium]]），`MB247-RFP` 當作辨認蕈狀體區室的解剖標記（見 [[e-mb247-gal4]]），`Orco-RFP` 標記嗅覺受體神經元的軸突以便雷射瞄準。驅動品系如下表。

| 目標細胞 | 驅動品系 |
|---|---|
| Kenyon 細胞 | `R14H06-GAL4`（[[e-r14h06-gal4]]） |
| MBIN（全部單胺神經元） | `Vmat-T2A-GAL4` |
| MBON-a2 | `SS01417` split-GAL4 |
| MBON-c1 | `SS01776` split-GAL4 |
| MBON-h1/h2 | `SS00894` split-GAL4 |
| MBON-i1 | `SS01726` split-GAL4 |
| MBON-m1 | `SS02163` split-GAL4 |
| 嗅覺受體神經元 42a | `Or42a-GAL4`（第三對染色體） |
| 嗅覺受體神經元 42b | `Or42b-GAL4`（第二對染色體） |

> 依方法節的表 1 重製，並補上本庫的參照：`R14H06` 與 `SS02163` 這兩條品系 [[s-eschbach-2021-learned-innate-valence-integration]] 也用過（該頁寫成 `GMR14H06`），所以兩篇的 KC 與 MBON-m1 指的是同一群細胞。其餘四條 MBON split-GAL4 出自該篇的品系集（本篇引文獻 31）。

**兩套隨機標記（這是本篇行為實驗的關鍵技術）。** 圖 4 的 MBON 實驗用熱休克誘導的 FLP 重組酶：基因型為 `hsFLPD5 / w or Y ; MBON split-GAL4 / UAS-FRT-stop-FRT-CsChrimson::mVenus ; +`，幼蟲養在 25 °C 以誘導 FLP 表現，行為側錄之後再逐隻看共軛焦影像、數出標記到 0、1 或 2 顆。圖 5 的嗅覺受體神經元實驗改用 SPARC：`nSyb-ΦC31 / w or Y ; Or42b-GAL4 / UAS-SPARC2-D-CsChrimson::tdTomato ; Or42a-GAL4 / +`，作者說改用 SPARC 是為了更穩定地控制「有多少比例的動物標記到哪些子集」。

**趨化分數的定義（式 1）。** 幼蟲 *i* 的趨化分數 ＝（該幼蟲在全程中虛擬刺激強度的淨變化 − 同一表現類別的 ATR⁻ 對照幼蟲該量的平均）÷ 同一類別 ATR⁻ 對照的標準差。也就是**以同類別的對照組為基準算出的 z 分數**。虛擬梯度為徑向對稱的指數分布，長度尺度 8 mm，中心峰值強度 5 µW mm⁻²；每次測驗 300 秒。

> **這個定義有一個直接的後果，論文沒有指出（※ 本庫稽核）：** 「0 顆」那一組的 ATR⁺ 幼蟲與自己的 ATR⁻ 對照一樣都不帶可活化的開關，依建構該組的分數應以 0 為中心。圖 5D 讀到的中位數約 ＋0.35（※ 從圖判讀，誤差約 ±0.1），表示餵食視黃醛本身、或 ATR⁺／ATR⁻ 兩群之間的其他差異帶來一點偏移；其餘三組的分數都疊著同一個偏移。這不影響組間比較，但影響「分數大於 0 代表會趨化」這種讀法。

### 三、結果

#### 3.1 迴路的起點：解剖上有耦合的本錢

本節的數字全部是本篇**引用他人**的，不是自己量的，引用時要連回原出處（本庫都沒有收錄）。幼蟲的 21 種嗅覺受體各只有一對細胞，幾乎只投射到同側嗅葉；嗅葉裡有 21 顆單嗅小球投射神經元（uPN），與嗅小球一對一，除一對例外（對應 Or35a 通道的那一對）之外都只投射到同側的蕈狀體與側角。另有 14 顆多嗅小球投射神經元（mPN），其中每側有 4 顆收到某種程度的雙側輸入、這 4 顆裡有 3 顆也送出雙側輸出。**總計嗅覺受體神經元與同側投射神經元形成的突觸是與對側的 18 倍**（引 Berck 等 2016）。一齡幼蟲的蕈狀體約有 **100 顆** Kenyon 細胞，每顆隨機收 **1–6 顆** uPN 的輸入（引 Eichler 等 2017）；KC 軸突匯聚到 **24 型 MBON** 組成的多層遞迴網路，MBON 的樹突佔據空間上互不重疊的區室、共同鋪滿 KC 軸突，每格另有 **1–3 顆 MBIN** 支配。

**本篇據此指出的矛盾點：** 雖然前饋連結以同側為主（引 Winding 等 2023），KC 仍從兩個來源收到對側輸入——mPN 通路的軸突—樹突突觸，以及來自 MBIN 的大量軸突—軸突回饋（圖 1D 與補充圖 S1，後者本庫未取得）。**所以「兩個蕈狀體有沒有在功能上耦合」是一個真正懸而未決的問題，不是預設答案。**

> **數字不同但不是矛盾，是定義不同（2026-12-03 查證）：幼蟲蕈狀體有幾顆 Kenyon 細胞。** 本篇引言寫 "contains approximately **100** intrinsic neurons, called Kenyon cells"，引 Eichler 等 2017；本庫 [[s-aso-2023-upwind-neurons]] 轉引同一篇時寫 "an MB that consists of ~**70 mature** KCs, 7 DANs, and 24 MBONs"（該篇原文第 2873–2878 行）。**關鍵在 Aso 2023 的 mature（成熟）這個限定詞，本篇沒有加。** 依本庫硬規則「值不同不等於矛盾——多數是定義不同」，這一組**不開矛盾條目**：兩筆算的很可能不是同一群細胞（全部 KC vs 已成熟的 KC）。？待查：Eichler 等 2017 自己報的是幾顆、成熟與未成熟各幾顆——該篇不在本庫，兩筆都是轉引，本庫無法核對。**引用時務必連同限定詞一起寫**（見 [[e-larval-l1-connectome]] 陷阱 2）。

#### 3.2 Kenyon 細胞：幾乎完全同側

**做法：** `R14H06-GAL4` 驅動 GCaMP6m，量蕈狀體葉裡 KC 軸突的整體（bulk）鈣訊號；單側燒斷觸角神經後，以五種化學結構差異很大的單一分子氣味刺激，濃度一律 10⁻⁴（v/v）：甲基苯基硫醚（MePhS）、乙酸乙酯（EtOAc）、苯甲醛（BzCHO）、乙酸香葉酯（GeOAc）、1-戊醇（1PnOH）。**n ＝ 9 隻幼蟲、每隻 3 次刺激重複。**

**結果：** 同側有穩健的氣味誘發反應，對側幾乎沒有活動（圖 1E–H）。五種氣味的同側 vs 對側峰值配對檢定在 Holm 校正後全部顯著，星號碼分別為 MePhS ****、EtOAc ***、BzCHO ****、GeOAc **、1PnOH ***（**全篇沒有印出精確的 P 值**，已 `grep` 過 `P = / P < / Padj` 確認）。1-戊醇是唯一會專門徵召「兩邊都收」的 uPN 35a 通道的氣味，它引起的對側反應被作者描述為「微弱而不一致」——而在圖上它確實是五種氣味裡對側反應最大的一種（圖 1F 最右欄的總平均升到約 5% ΔF/F₀，其餘四種貼著 0；※ 從圖判讀，誤差約 ±1 個百分點）。

**作者的結論句：** 儘管解剖上有雙側耦合的可能，左右 KC 在功能上是各自獨立的族群。

#### 3.3 MBIN：單側刺激也對稱——而這是一個陰性結果

**做法：** `Vmat-T2A-GAL4` 驅動突觸前定向的 `syt::GCaMP6s`，以 `MB247-RFP` 當解剖標記，做雙色體積成像。正文寫「取出 11 格中的 9 格」的活動。刺激為單側 MePhS 10⁻⁴。**n ＝ 8 隻幼蟲、每隻 4 次重複。**

**結果：** MBIN 對氣味有清楚的、與刺激同步的反應。與 KC 形成強烈對比的是，各格對同側與對側刺激的反應幅度相當；**做完多重比較校正後，沒有任何一格的同側與對側峰值有統計上的顯著差異**（圖 2F，十欄全部標 n.s.）。

**作者對這些反應來源的說明**（用的是推測語氣 "presumably"）：可能混合了來自 MBON 與回饋神經元的軸突—樹突回饋，以及 KC 對 MBIN 末梢的軸突—軸突前饋輸入；同側 mPN 的直接前饋興奮也可能徵召部分 MBIN，但這些連結一般較弱。

> ⚠️ **單篇自身不一致（用語不精確）：正文的「9」與圖上的「10」。** 先看圖怎麼說：**幼蟲蕈狀體有 11 格**（圖 2B 畫出全部 11 格：UVL、IVL、LVL、LA、UT、IT、LT、SHA、LP、IP、CA），而其中**中趾（IT）與下趾（LT）這一對在記錄中無法一致分開**，所以作者把它們合成一欄——這一點圖 2B 用虛線圈起來標示，圖 2G 的圖說也再寫了一次。**於是圖 2D–G 就是 9 個單獨的格 ＋ 1 個合併欄 ＝ 10 欄，涵蓋全部 11 格。**正文寫的是 "extract activity from 9 of 11 larval MB compartments"，**字面上像是只取了 9 格、漏掉兩格**，實際上是省略了「能單獨分開的」這個限定。**所以這一條是用語不精確，不是兩種說法打對臺。**依硬規則，單一來源自身不一致記錄即可，不需裁決。

> **本庫稽核：這一節的結論是陰性的，所以要補問三件事。** (a) **陽性對照只能算間接**：同一套燒斷手術在圖 1 的 KC 上做出近乎全有全無的差異，所以這個手術本身確實造得出單側輸入；**但圖 1 與圖 2 是不同批動物、不同效應子（GCaMP6m 對突觸前定向的 syt::GCaMP6s）、不同驅動品系**，所以它不是圖 2 那批動物的陽性對照。圖 2 那批動物能依據的只有方法節的程序性判準——打到「神經在顯微鏡下看得見地斷掉為止」。(b) **檢定力分析或效應量下界：沒有**。每格 n ＝ 8 隻、十格做 Holm 校正，而圖 2F 的配對圖裡每一格的連線都是上下交錯、看不出一致的方向。**要注意對側的反應在絕對值上並不小**：圖 2E 的對側總平均最高的四格是 IP 9.3%、SHA 8.2%、LA 7.9%、UVL 7.7%（※ 從圖 2E 判讀，以軸上 10 個百分點 ＝ 55.8 px 校準、取線的中心，誤差約 ±0.5 個百分點），所以這一層的「測不出左右差異」不等於「對側沒反應」——這一點與圖 1 的 KC 完全不同，KC 是對側幾乎貼著 0。論文沒有報告能排除多大的差異。(c) **作者自劃的適用範圍：成像全部只做在一齡幼蟲上**，作者在討論節自陳不知道這個左右整合架構在後續齡期如何維持或改組。**摘要把這個結果寫成 "suggesting broad pooling of reinforcement signals across hemispheres"，用的是提示語氣，本頁照此分寸寫。**

#### 3.4 MBON：一型一個樣，而且不是從 KC 層繼承來的

**做法：** 五條 split-GAL4 品系，`syt::GCaMP6s` 量突觸前鈣反應，單側 MePhS 10⁻⁴。**n ＝ 7 ± 1 隻幼蟲、每隻 3 次重複**（圖說只給這一個範圍，沒有逐型報告，所以本庫無法登記每一型各幾隻）。

**一個量測上的限制，作者自己先講：** 同一型的左右兩顆 MBON 的軸突樹在光學上分不開，所以量到的是**這一對細胞的合併輸出**，把一對當成單一功能單位。作者接著指出，這個合併訊號裡「有效的半腦整合程度」同時取決於每顆細胞軸突樹的側別，以及每顆細胞如何整合左右樹突的輸入；**除非樹突與軸突都純粹單側，否則光靠解剖推不出某一型 MBON 的反應側別。**

**結果（圖 3E–H）：**

| MBON 型別 | 同側 vs 對側峰值 | 方向 | 連結體的突觸分布（圖 3D，對數軸） |
|---|---|---|---|
| c1 | **（Padj < 0.01） | 同側 > 對側 | 樹突與軸突**全在同側**，對側欄無柱 |
| m1 | *（Padj < 0.05） | **對側 > 同側** | 樹突以同側為主、軸突以對側為主 |
| i1 | n.s. | — | 樹突與軸突都偏對側，**樹突差到兩倍以上**（同側約 2×10²、對側約 4.5×10²） |
| a2 | **（Padj < 0.01） | 同側 > 對側 | 樹突明顯偏同側，**軸突兩側相當** |
| h1/h2 | n.s. | — | 樹突與軸突**都偏同側** |

**兩個與解剖預期相反的例子，是這一節的重點。** 作者點名的是 a2 與 h1/h2：MBON-a2 兩側的軸突末梢數目相當（圖 3D），反應卻有顯著的同側偏向；MBON-h1/h2 的突觸前與突觸後位點都偏同側，反應卻左右對稱。**所以 MBON 層的側別異質性不是從 KC 層繼承的，而是由各型自己的投射樣式造出來的**（討論節原話只到這裡："imposed by the specific projection patterns of individual MBONs"）。**「樹突怎麼整合左右輸入」是結果節另一段的說法**（"how each cell integrates inputs across its left and right dendrites"），兩句出自不同節，引用時不要併成一句。

**MBON-m1 的那一段，是全篇最細緻的論證。** m1 在文獻裡被稱為「匯聚神經元」而非典型 MBON，因為它除了 KC 之外還收多個 MBON 區室與側角的輸入，被認為負責把整合過的蕈狀體輸出轉交前運動區（引文獻 21、31、32）。作者說，照直覺這麼深度整合的細胞應該表現出半腦間整合，實際上它卻忠實地傳遞刺激側別；**調和的辦法是注意到 h1/h2 與 k1——這兩型自己收雙側 KC 輸入，並分別以 1 跳與 2 跳連到 m1——很可能釋放抑制性的 GABA 與麩胺酸，所以 m1 的主要興奮性輸入仍以單側為主。**

> **※ 推論（本頁依圖 3C、3D 推得，論文沒有寫）：m1 的「對側 > 同側」要讀成「側別被保留」，不是「它對另一邊的氣味有反應」。** 依據：圖 3C 的示意畫出 m1 的樹突在一側、突觸前位點主要在另一側；圖 3D 的 pre 欄也是對側柱高於同側柱。成像量的是突觸前鈣，所以完好那一側的嗅覺輸入 → 同側樹突 → **對側軸突**，訊號自然出現在對側。不確定範圍：圖 3 的「同側／對側」是以哪一個解剖參照定義的，圖說與正文都沒有明寫（正文另有「左右兩顆的軸突樹分不開、當成一對」的說法），所以這個讀法成立與否取決於 ROI 是不是按半腦劃的——**本庫標 `？待查`，不自行補上。**

> ⚠️ **單篇自身不一致：圖 3 的圖說 (H) 寫成 "Scatter plots of ipsilateral and contralateral **MBIN** activity"，但圖 3 整張講的是 MBON**（每一欄的標題是 MBON-c1…MBON-h1/h2，同一句後半自己也寫 "Each column shows responses in a specific MBON type"）。「MBIN」一詞應屬圖 2 的圖說。

> **本庫稽核：圖 3B 畫了一條正文從未提到的連結。** 圖 3B 以鈍頭箭頭（代表抑制）畫出 **i1 ⊣ m1**，而正文討論 m1 的抑制性輸入時只點名 h1/h2（1 跳）與 k1（2 跳），沒有提 i1。k1 不在這張圖裡（本篇只畫了成像過的五型）。`？待查`：正文所謂 k1 的「2 跳」是不是經由 i1，本篇沒有寫，本庫也沒有別的來源可以回答。

#### 3.5 行為一：只點亮一對 MBON 中的一顆，轉彎會偏向

**做法：** 三型 MBON（h1/h2、m1、a2）各以隨機標記造出 0、1、2 顆表現 CsChrimson 的動物，在單隻競技場裡自由爬行時給紅光（5 µW mm⁻²），比較刺激誘發的同向（ipsiversive，朝被活化那顆細胞的細胞體所在側）與反向（contraversive）轉彎率。**檢定寫的是 unpaired Student's t test 加 Holm 校正。**

**結果（圖 4C–E）：**

- **MBON-m1（推動趨近）**：活化造成的同向轉彎下降幅度顯著大於反向（Padj < 0.01）。**另有不對稱的 OFF 反應**：停止刺激時，同向轉彎上升的幅度顯著大於反向（Padj < 0.05）。
- **MBON-a2（推動躲避）**：樣式相反，活化使同向轉彎增加得比反向多（Padj < 0.05）。
- **MBON-h1/h2（反應左右對稱的那一型）**：單側活化**沒有**造成轉彎率不對稱（n.s.）。作者說這與它「傳遞的是雙側整合過而非分邊的資訊」相符。
- 兩型 MBON 的趨近／躲避標定**不是本篇測的**。**要注意本篇寫 "the attraction-promoting MBON-m1"、"the avoidance-promoting MBON-a2" 時並沒有附引文**（文獻 21、31、32 掛在前一段「m1 是匯聚神經元」那一句上）；※ 推論（本頁）：這兩個標定最可能來自同一批文獻。本庫可以核對的是 [[s-eschbach-2021-learned-innate-valence-integration]]（本篇文獻 31）：該篇圖 2f 把 MBON-m1 歸為正價值（活化抑制轉彎、促進趨近），圖 2b 把 MBON-a2 歸為負價值，圖 2d 把 MBON-h1/h2 歸為負價值。**m1 與 a2 的標定一致。**

**連結體這一側（圖 4F）：** 作者數出三型 MBON 各自「主要突觸後夥伴」（在兩個半腦都收到至少 5 個突觸者）的同側／對側突觸前位點數目，說 MBON-m1 特別突出，因為它接到許多軸突樹強烈不對稱的細胞，而這種接線樣式可能支持參與氣味導向的轉向。

> **本庫稽核：圖 4F 沒有給任何量化的不對稱指標，也沒有對應的檢定。** 三格目視都有遠離對角線的點。**以 a2 那一格為例，不對稱的夥伴有兩種**：同側 0、對側約 600 與約 465 的兩顆，以及對側約 700／665、同側約 200–220 的兩顆（※ 從圖判讀；**原本本頁把這兩種併成「對側約 700、同側接近 0」一顆，2026-12-03 驗收更正**）。「m1 特別突出」這個比較在本篇裡沒有可驗算的量。

> **本庫稽核：對照組比的不是同一個比較。** 圖 4C（0 顆）與圖 4E（2 顆）的圖例是 left／right，實驗組圖 4D（1 顆）的圖例是 ipsi／contra。0 顆與 2 顆的動物在構造上沒有「同側」可言，所以它們能排除的是「紅光本身造成左右偏向」，不是「兩顆都點亮時不對稱消失」。正文「These asymmetries were absent in control animals」把兩件事併成一句。另外，**圖 4C 與 4E 完全沒有標註檢定結果（連 n.s. 都沒有）**。

> **本庫稽核：紅光本身就讓幼蟲多轉彎，而論文沒有提這件事。** 圖 4C 的三列（0 顆標記）在光照期間轉彎率都明顯上升：
> h1/h2 那一列由約 0.047 升到約 0.056 Hz、m1 那一列升到約 0.053、a2 那一列升到約 0.052（※ 從圖 4C 判讀，誤差約 ±0.002 Hz）。
> 這些動物身上沒有任何一顆細胞表現 CsChrimson，**所以這個上升只能來自光刺激本身**（論文沒有討論它，也沒有說它從哪裡來）。
> 由此有三個後果：**(a) 圖 4D 的效應是疊在這個光反應之上的**，不是從靜止基線起算；
> **(b) MBON-m1 那一列在 1 顆動物身上是「往下掉」，方向與同基因型的 0 顆對照相反**——這反而讓 m1 的結果更有份量，
> 因為它不只是偏向，而是把光誘發的轉彎上升整個翻成下降；**(c) MBON-a2 與 h1/h2 的「轉彎增加」有一部分本來就會發生**，
> 所以這兩列真正的讀數只有同向與對向的「差」，絕對幅度不能單獨解讀。

> ⚠️ **單篇自身不一致（兩處）：** (a) 圖 4 的縱軸標「turn rate (Hz)」、基線約 0.047 Hz，而圖說寫 "Plots depict the **change** in side-specific turn rates"——畫的是絕對轉彎率，不是變化量。(b) 濾光片波長兩說：方法節寫投影機光通過 **600 nm** 濾片，圖 4A 圖說寫「濾過的光（**cut-on 610 nm**）」。

> **本庫稽核：檢定型別與資料結構對不上。** 同一隻動物同時貢獻同向與反向的轉彎率，是成對資料；圖 4 的圖說寫的是 **unpaired** Student's t test，而圖 1–3 的成像實驗用的是 paired。論文沒有交代為什麼在這裡改用非成對檢定。

#### 3.6 行為二：兩側各一顆嗅覺神經元，比同側兩顆爬得好

**做法：** 以 SPARC 隨機讓 42a／42b 嗅覺受體神經元（左右各 2 顆，共 4 顆）表現 CsChrimson，造出四類動物：0 顆（0/4）、1 顆（1/4）、**cis**（2/4，同一側）、**trans**（2/4，一邊一顆）。在徑向對稱的指數光梯度（長度尺度 8 mm、中心 5 µW mm⁻²）中自由爬行 300 秒，以式 1 算趨化分數（以同類別的 ATR⁻ 幼蟲為基準的 z 分數）。前人已證明這兩型神經元被光活化時驅動的趨近程度相當（引文獻 36）。**n ＝ 96（0 顆）／66（1 顆）／29（cis）／30（trans）——注意這四個數是圖 5D 橫軸標的 ATR＋（實驗）動物隻數。** 趨化分數的定義把每隻 ATR＋ 減去「同類別 ATR⁻ 對照的平均」再除以其標準差，**所以 ATR⁻ 的隻數直接決定分數的雜訊，而本篇沒有在正文或圖說裡報告它**（可能在未取得的補充圖 S7）。`？待查`。

**結果（圖 5D）：**

- cis 與 trans **兩類都能爬向刺激最大處**（圖 5B、5C）。
- **trans 的平均趨化分數顯著高於 cis**（∆[chemotaxis score] ＝ **0.30 ± 0.11**，Padj < 0.05）。
- **cis 與「只有 1 顆」在統計上分不開**（n.s.）——作者說這與「除非多出來的輸入落在另一個背器上，否則把嗅覺神經元數目加倍幾乎沒有好處」的看法一致。
- 圖 5D 一共畫了**五組**比較：0 顆 vs 1 顆（\*）、1 顆 vs cis（n.s.）、0 顆 vs cis（\*\*\*）、cis vs trans（\*）、1 顆 vs trans（\*\*\*）。**「0 顆 vs trans」這一組沒有畫**（以 300 dpi 圖上的括號端點位置確認）。
- 作者進一步分析軌跡，認為 trans 的優勢主要來自**彎道爬行時的平滑方向微調（weathervaning，補充圖 S6 B–D）**，而不是更常往上坡方向轉彎（補充圖 S6E）。**這兩張圖本庫未取得。**
- **左右不對稱：** 作者引述前人曾報告「右側背器有單一功能性嗅覺受體神經元的幼蟲，比左側的爬得好」（引文獻 34、40）；本篇自己在只有左側或只有右側的 1 顆與 2 顆動物上分析 weathervaning，看到**同方向的微弱趨勢，但未達統計顯著**。作者並明寫「全研究過程中，我們沒有看到迴路功能或行為上有其他系統性的左右不對稱」。**注意這是一個未達顯著的陰性觀察，不是測出來的等價。**

> **本庫稽核：圖 5C 的四格縱軸範圍各不相同**（約 0.05–0.25、0.05–0.35、0.1–0.4、0.0–0.4；※ 從圖判讀），所以四類動物的曲線**不能跨格目視比較**。要比較的量在圖 5D，不在圖 5C。

### 四、討論

**主張一：幼蟲嗅覺系統既不完全整合、也不完全分離，蕈狀體實作的是「選擇性匯聚」架構。** 這是本篇最主要的主張，由三層量測直接支撐（KC 分邊、MBIN 對稱、MBON 異質）。**強度評價：前兩層的對比很強**——同一套手術、同一種氣味、相近的樣本數，一層幾乎全有全無、一層一格都不顯著。**弱點在第二層是陰性結果**（見 3.3 的三問）。第三層是本篇最紮實的一層：五型 MBON 有三種結果（同側偏、對側偏、對稱），而且有兩型與解剖預期相反，這種「異質性」的宣稱不依賴任何單一比較成立。

**主張二：蕈狀體是左右嗅覺訊號第一個被合併的主要位置。** 作者的原話是 "the first major site where olfactory signals from the left and right DOs are combined"。**強度評價：這是本篇逐層掃描的直接結論，但「第一個」的強度受限於掃描的層數。** 本篇量了 KC、MBIN、MBON 三層，沒有量嗅葉本身（投射神經元的雙側性是引用連結體的，不是功能量測），所以「嗅葉沒有合併」在本篇裡是解剖推論，不是功能排除。※ 推論（本頁）：若要讓「第一個」站得住，需要在 uPN／mPN 層做同一套單側實驗；本篇沒有做。

**主張三：MBIN 的對稱反映「連貫學習」的功能需求。** 作者用的動詞是 propose：如果氣味—懲罰的聯結是在刺激一側之後形成的，幼蟲應該不管之後哪一側聞到都要躲；把增強訊號雙側廣播，可以讓突觸可塑性在兩個蕈狀體對稱地發生，使學到的聯結跨半腦通用。作者並指出，與 MBIN→KC 連結「推定為調節性」的性質相符，**他們沒有看到雙側 MBIN 活動引起雙側 KC 反應的證據**。**強度評價：這一段完全是解釋，不是結果。** 本篇沒有做任何學習實驗，也沒有測單側訓練後另一側的記憶。它與蜜蜂的既有結果（Sandoz & Menzel 2001 等，不在本庫）方向相符，但那是不同物種、不同作業。

**主張四：保留下來的側別增補了導航決策所用的感覺資訊。** 依據是單側活化 m1 或 a2 會使轉彎偏向，作者據此認為這兩型 MBON 可能參與一個「推—拉」式的轉向迴路，與它們下游接到不對稱投射的前運動神經元相符。**作者自己對兩個弱點的交代很坦白：** 單側活化的行為效果「不是完全的側別專一，只是偏向一側」，可能反映這些迴路節點下游還有殘餘的半腦間整合；另一個可能是左右兩顆細胞之間有化學或電耦合，導致未標記的那一顆被間接活化。作者並明說「橫向不對稱的 MBON 活動如何造出橫向不對稱的行為反應，仍是未解的問題」。

**主張五：兩側空間比較為幼蟲導航的既有模型添上一個成分。** 作者明確表示這不與既有共識衝突：Louis 等（2008）證明單一嗅覺神經元的幼蟲能爬梯度，前進與擺頭期間的濃度時間取樣（klinotaxis）仍是主要策略；本篇的結果是「在有雙側輸入時，它提供了幼蟲能利用的額外資訊」。作者並自估 tropotaxis 的整體貢獻應該很小，因為在他們的實驗條件下左右背器之間的強度差很小，而他們之所以用平緩的梯度，是為了接近前人研究空氣中氣味導航時用的平滑空間梯度；對於直接泡在腐果等半液態基質裡、聞溶解態而非空氣態氣味的幼蟲，嗅覺也許更接近接觸性感覺，梯度可能陡得多。作者另引成蟲已知能偵測空氣中氣味強度的瞬時梯度、甚至能從兩根觸角的差值推出氣味運動的方向，而成蟲兩根觸角的間距只有三齡幼蟲兩個背器間距的兩倍。

**主張六（最推測性的一段）：成蟲與幼蟲的差異可能是演化上的特例。** 成蟲果蠅的嗅覺受體神經元雙側投射，半腦間整合在第一個嗅覺突觸就開始；而雙側投射的嗅覺受體神經元「看來是短角亞目（Brachyceran）蠅類特有的」。作者引述兩個可能的好處（增進快速飛行雙翅目的氣味敏感度與導航精度；雙側支配可補償觸角較小、嗅覺神經元較少，等於把匯聚比加倍），並指出**雖然幼蟲期本身是全變態昆蟲的演化創新，但同側投射的幼蟲嗅覺受體神經元在昆蟲整體裡反而比較典型，也比較接近脊椎動物的情形**。這一段作者沒有自己的資料。

### 五、問題與限制

**作者自陳的（討論節末段，共三條）：**

1. **固定不動的動物與自由行動的動物，神經活動的動態可能不同。** 作者說雖然鈣成像的結論與行為、連結體分析相符，但不能排除被動固定時伴隨的內在狀態訊號影響了神經元的反應性質。
2. **行為作業用的刺激幾何極度簡化**，可能沒有捕捉到自然棲地中真實氣味刺激的重要面向；作者並指出，在與果蠅幼蟲相關的物理尺度上，自然氣味景觀的統計結構所知甚少。
3. **成像實驗全部只做在一齡幼蟲上**，左右整合的功能架構在後續齡期如何維持或重組，仍待確定。（**注意：行為實驗用的是早期三齡幼蟲**，所以本篇的成像與行為根本不在同一個發育階段——見下面第 7 條。）

**本庫稽核出來的（論文自己沒有處理）：**

4. **「五個突觸」這個數字全篇出現三次，沒有一處給出算法。** 摘要寫 "up to 5 synapses from the sensory periphery"，結果節寫 "five synapses downstream from the sensory periphery"，討論節寫 "MBON-m1, positioned five synapses from sensory input"。依本篇圖 1D 的連線，嗅覺受體神經元 → uPN → KC → MBON 只有三個突觸；再加上 MBON-h1/h2 → MBON-m1 是四個。要數到五，必須再算進一層。本庫能想到的兩條算法是：**(i) 走 k1 那條「2 跳」路徑**——ORN→uPN（1）→KC（2）→k1（3）→某個中介細胞（4）→m1（5）；**(ii) 把「氣味分子打到受體、受體神經元發出訊號」這一步也算成一個突觸**——受體（1）→uPN（2）→KC（3）→h1/h2（4）→m1（5）。**兩條都算得出 5，但論文一條都沒有寫。** `？待查`：本庫無法判定作者的算法。
5. **行為實驗的樣本數登記不到。** 圖 4 的圖說把「完整的樣本數資訊」指向補充圖 S5，而補充資料本庫未取得（見資料表）。本頁因此只能登記圖 5 的 n（96／66／29／30），圖 4 的 N 一律留白。**依本庫規則，陰性結論所在的那一組尤其要寫樣本數，而圖 4D 的 MBON-h1/h2 n.s. 正是這樣一組。**
6. **全篇沒有印出任何精確的 P 值。** 五張圖的統計說明都只給星號碼對應的門檻（`Padj < 0.05` 等）。所以本頁無法分辨「勉強顯著」與「極為顯著」，也無法在跨圖之間比較證據強度。**燒斷側別有隨機化**（方法節原話：「The side ablated (left or right) was randomized across animals」；注意該字在 `pdftotext` 的輸出裡被連字號斷成 `ran-domized`，直接 grep `randomized` 會零命中），**但盲化與檢定力分析全篇未提**（已就 `blin`、`pow` 兩個片段 grep 過，只命中無關字詞）。
7. **成像與行為不在同一個發育階段，而主張是連起來講的。** 成像全部在晚期一齡幼蟲（產卵後 2 天），行為全部在早期三齡幼蟲（產卵後 3–4 天），連結體資料也是一齡。論文把「MBON-m1 保留側別」（一齡成像）與「單側活化 MBON-m1 使轉彎偏向」（三齡行為）當成同一條論證的兩半，**而作者自己在限制第 3 條承認不知道這個架構在後續齡期如何改變**。兩件事同時寫在同一篇裡，彼此是有張力的。
8. **MBIN 這一層用的是把全部單胺神經元一起標記的品系。** `Vmat-T2A-GAL4` 標的是全腦的單胺神經元，所以圖 2 的每一格訊號是該格所有 MBIN 的合計，分不出多巴胺、血清素或章魚胺／酪胺神經元各自的側別。本庫同日收錄的 [[s-franke-2026-octopamine-tunes-dan]] 剛好顯示，幼蟲的章魚胺神經元與多巴胺神經元在功能上是上下游關係、作用方向還相反——**所以「MBIN 整體對稱」不能推論出「每一型 MBIN 都對稱」。**
9. **「MBON 一對細胞當成單一功能單位」這個量測限制，會讓「對稱」的解讀多一種可能。** 作者自己交代了左右兩顆分不開，但沒有討論一個後果：如果量到的是兩顆的合併訊號，那麼「某型 MBON 左右對稱」至少有兩種成因——每一顆都真的收雙側輸入，或者兩顆各自單側但訊號在光學上被加在一起。本篇沒有區分這兩者。
10. **本篇對兩套幼蟲區室命名的關係沒有交代。** 圖 2B／3B 用的是解剖縮寫（CA、IP、LP、LA、UVL、IVL、LVL、SHA、IT、LT、UT），本庫 [[s-franke-2026-octopamine-tunes-dan]] 用的是 a–k 十一格的字母命名。兩套都是 11 格，但沒有任何一篇把它們逐格對照（見下面「圖 3」的解讀，本頁只能依圖 3B 讀出五型 MBON 落在哪一格）。

11. **MBON-h1/h2 的「0／1／2 顆」與另兩型不同構，而它正好是那個陰性結果。** 圖 4 圖說特別註明：
「就 MBON-h1/h2 的 2 顆這一組而言，動物是在**每個半腦各 1 顆**裡表現 CsChrimson::mVenus」
（原文 "For the 2-­cell case of MBON-­h1/h2, animals expressed the optogenetic effector CsChrimson::mVenus in 1 cell of each hemisphere"）。
**這句話只有在該品系每個半腦標到兩顆（h1 與 h2 各一）時才需要寫**，所以 h1/h2 的「1 顆」那一組，
有些幼蟲亮的可能是 h1、有些是 h2，混在同一條曲線裡。**本篇沒有分開報告，也沒有討論這件事**，
而「單側活化 h1/h2 沒有造成轉彎不對稱」這個 n.s. 正是靠這一組。`？待查`：該品系每個半腦究竟標到幾顆、分別是哪一型。


**⚠️ 本篇自己跟自己對不上的地方（共 8 項，表格有 8 列；依硬規則只記錄、不需裁決）：**

| 編號 | 不一致 | 兩邊各寫什麼 |
|---|---|---|
| a | 取樣的區室數（**用語不精確，非對臺**） | 正文「11 格中的 9 格」；圖 2D–G 有 10 欄、涵蓋全部 11 格（IT 與 LT 合併為一欄，**圖 2B 與圖 2G 的圖說都明白交代了這次合併**），所以正文漏掉的是「能分開的」這個限定 |
| b | 區室圖的圖號 | 引言寫「MBON 的樹突佔據空間上互不重疊的區室（Fig. 1B）」，而**圖 1B 是微流道氣味遞送裝置的示意圖**。全篇畫區室的圖有兩張：**圖 1A**（示意的平行纖維架構，畫了 5–6 格，而且緊接的下一句就引「Fig. 1A」）與**圖 2B**（解剖版的 11 格）。**本庫不判定作者本來要指哪一張**——指 1A 是純粹的字母誤植，指 2B 則是圖號跨圖誤植，兩者都說得通。（原本本頁逕自寫「區室圖是圖 2B」，2026-12-03 驗收改為中性敘述。） |
| c | 圖 3 圖說的細胞型別 | 圖 3 (H) 寫 "ipsilateral and contralateral **MBIN** activity"；同一句後半與整張圖都是 MBON（「MBIN」屬於圖 2 的圖說） |
| d | 行為裝置的濾光片波長 | 方法節「600 nm 濾片」；圖 4A 圖說「cut-on 610 nm」 |
| e | 圖 4 畫的是什麼量 | 縱軸「turn rate (Hz)」、基線約 0.047 Hz（絕對值）；圖說「the **change** in side-specific turn rates」 |
| f | 雷射的波段 | 結果節與圖 1C 寫 "pulsed **UV** laser ablation"；方法節寫「365 nm 脈衝染料雷射……**調到 435 nm**」。**435 nm 不是紫外光**，所以「UV」與實際用的波長對不上（本頁的「為什麼重要」與方法流程圖原本照抄「紫外脈衝雷射……調到 435 nm」，等於把矛盾一起抄進來，2026-12-03 驗收補標） |
| g | 同一套實驗兩個名字 | 結果節與圖 5 叫 "fictive **chemotaxis** assay"；方法節叫 "For fictive **tropotaxis** experiments (Fig. 5)"。**在一篇以 tropotaxis／klinotaxis 分工為論點的論文裡，這個命名不一致會直接影響讀者判斷那套作業測的是哪一種策略** |
| h | 「五個突觸」的語氣 | 摘要寫 "**up to** 5 synapses"（有上限語氣）；結果節與討論節寫成 "five synapses downstream"、"positioned five synapses from sensory input"（斷言）。**上限語氣在正文被丟掉了** |

### 六、未來

**論文自陳的方向。** 作者明說仍未解的是「橫向不對稱的 MBON 活動如何造出橫向不對稱的行為反應」，並提出保留側別的 MBON 通道是實作 tropotaxis 式修正的「可信基質」，但需要進一步研究才能檢驗。另外，MBIN 的對稱究竟源自 MBIN 上游（輸入以已經跨半腦匯聚過的高階腦區回饋為主）還是源自 MBIN 自身（多數 MBIN 的軸突樹同時伸向左右兩個蕈狀體），本篇只提出兩個可能而未分辨。作者也把左右整合架構在後續齡期的變化列為待確定。

**本庫關注的後續（這篇留下的開口由庫內哪幾篇接手）。** 三個開口，本庫目前都接不上：

- **「單側訓練、另一側測驗」這個實驗，庫內一篇都沒有。** 本篇的主張三完全靠它。最接近的材料是本篇引用的蜜蜂文獻（不在本庫）。這一條已登記為 [[syn-contradictions]] 的空缺 **3.49**。
- **「同側／對側」這個軸能不能回頭套用到成蟲的既有結果。** 庫內 20 餘篇量過 MBON 氣味反應的來源（[[s-hige-2015-individualized-mbon-tuning]]、[[s-owald-2015-mbon-activity-behavior]]、[[s-aso-2014-mbon-valence]] 等）全部是雙側輸入下量的。成蟲嗅覺受體神經元本來就雙側投射，所以本篇的做法不能直接搬過去；但「某型 MBON 的反應有多少來自對側」在成蟲同樣沒有人分離過。
- **兩套幼蟲區室命名的對照表。** 本篇（CA／IP／LP…）與 [[s-franke-2026-octopamine-tunes-dan]]（a–k）各用一套，庫內三篇幼蟲來源因此在「同一格」這個層級還不能完全互指。

**尚未被回答的。** 本篇量的是天真幼蟲在固定狀態下的反應；「學習之後 MBON 的側別調性會不會改變」——也就是蜜蜂文獻報告的那種「原本不反應的 MBON 被徵召來編碼學習時的側別」——在果蠅身上還沒有人測。這正是本篇與蜜蜂文獻之間最直接的接口，而本篇沒有跨過去。

---

## 圖

> 本篇為 CC BY 4.0，圖片可自由使用與散布。以下五張為全部主圖，由 300 dpi 整頁渲染裁切而得；裁切後逐張檢查過四個角落與全部分格字母。補充圖 S1–S7 本庫未取得，凡引到它們的地方都標明了。

### 圖 1：Kenyon 細胞幾乎只對同側的氣味有反應

![Figure 1：幼蟲蕈狀體是嗅覺半腦間整合的第一個主要位置](../../assets/zimmerman2026-fig1.jpg)

<small>圖片出處：Zimmerman DM, de Bivort BL, Samuel ADT. *Sci Adv* 12:eaeg1229 (2026)，Figure 1。© 2026 The Authors，CC BY 4.0（Distributed under a Creative Commons Attribution License 4.0），依授權重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13537232/)。</small>

> **原圖說（Figure 1）：** The larval MB is the first major site of olfactory interhemispheric integration. (A) Parallel-­fiber architecture of the larval MB. (B) Schematic of the setup for microfluidic odor delivery during imaging. (C) Strategy for synthesizing lateralized odor stimuli by laser ablation of the antennal nerve (red). The KCs of the larval MB are shown in green to represent transgenic expression of GCaMP6m for calcium imaging. (D) Summarized wiring diagram of the L1 larval olfactory system (12, 27). Each node agglomerates all cells of the same type in a given hemisphere. Edge width is proportional to the square root of the synapse count between all cells in a given pair of cell types. The gray nodes labeled "other" agglomerate all cells downstream of the MB in the left and right hemispheres. The midline-­crossing connections between the lower gray boxes constitute the "MB chiasm" (18). KCs (green) express GCaMP6m for calcium imaging. Red 'X' represents the effect of unilateral ablation. See also fig. S1. (E to G) KCs exhibit consistent ipsilateral and negligible contralateral odor responses; see also fig. S2. Plots depict ipsilateral (E) and contralateral (F) odor-­evoked calcium transients and peak ipsilateral vs. contralateral response amplitudes (G). In (E) and (F), dark lines represent grand averages over n = 9 animals and 3 stimulus repetitions per animal; gray shaded regions are bootstrapped 95% CIs. Colored vertical bars represent 5 s stimulus periods. (H) Scatter plots of ipsilateral and contralateral KC activity in the 15 s following stimulus onset. Bold points represent peak responses. Each column shows responses to a different odor. All odors were used at 10−4 (v/v) dilution. Odor abbreviations: MePhS, methyl phenyl sulfide (blue); EtOAc, ethyl acetate (orange); BzCHO, benzaldehyde (green); GeOAc, geranyl acetate (red); 1PnOH, 1-­pentanol (violet). Statistics: \*\*Padj < 0.01; \*\*\*Padj < 0.001; \*\*\*\*Padj < 0.0001 (paired Student's t test with Holm's correction).

**圖說中譯：** 幼蟲蕈狀體是嗅覺半腦間整合的第一個主要位置。(A) 幼蟲蕈狀體的平行纖維架構。(B) 成像時微流道送氣味的裝置示意。(C) 以雷射燒斷觸角神經（紅色）來合成分邊氣味刺激的策略。幼蟲蕈狀體的 KC 以綠色表示，代表轉殖表現 GCaMP6m 供鈣成像。(D) 一齡幼蟲嗅覺系統的摘要接線圖（文獻 12、27）。每個節點把某一半腦中同型的全部細胞合併。邊的粗細正比於該對細胞型之間全部細胞的突觸數的平方根。標為「other」的灰色節點合併了左右半腦中蕈狀體下游的全部細胞。下方兩個灰框之間跨越中線的連結構成蕈狀體「交叉」（文獻 18）。KC（綠色）表現 GCaMP6m 供鈣成像。紅色「X」代表單側燒斷的效果。另見補充圖 S1。(E 到 G) KC 表現出一致的同側反應與可忽略的對側氣味反應；另見補充圖 S2。圖中畫的是同側（E）與對側（F）氣味誘發的鈣瞬變，以及同側對對側的峰值反應幅度（G）。(E) 與 (F) 中深色線為 n ＝ 9 隻動物、每隻 3 次刺激重複的總平均；灰色陰影為自助法 95% 信賴區間。彩色直條代表 5 秒的刺激期。(H) 刺激開始後 15 秒內同側與對側 KC 活動的散布圖。粗點代表峰值反應。每一欄是對一種不同氣味的反應。全部氣味都用 10⁻⁴（v/v）稀釋。氣味縮寫：MePhS，甲基苯基硫醚（藍）；EtOAc，乙酸乙酯（橘）；BzCHO，苯甲醛（綠）；GeOAc，乙酸香葉酯（紅）；1PnOH，1-戊醇（紫）。統計：\*\*Padj < 0.01；\*\*\*Padj < 0.001；\*\*\*\*Padj < 0.0001（配對 t 檢定加 Holm 校正）。

**解讀：**

**(1) 這張圖真正該看的不是 E 和 F，是 H 最右邊那一格。** E 與 F 的對比（同側有、對側沒有）是本篇的招牌結果，但它在五種氣味裡並不均勻。H 的前四欄，粗點（峰值）**絕大多數**落在對角線右下方——同側大於對側；但**不是一顆例外都沒有**：EtOAc 有一顆、**GeOAc 有五顆以上**落在線上或線的左上方（對側大於同側），而 GeOAc 正是五種氣味裡星號最少的一種。**最右欄的 1-戊醇，粗點整排貼著對角線**，有好幾個落在線上甚至線的上方。F 最右欄的總平均也明顯離開了 0（升到約 4% ΔF/F₀，其餘四種約 0.5–1%；※ 從圖判讀，誤差約 ±0.5 個百分點）。這與正文的機制說明正好對上：1-戊醇是唯一專門徵召「兩邊都收」的 uPN 35a 通道的氣味。**換句話說，「KC 完全分邊」這個結論是有例外的，而例外的位置剛好落在解剖預測的地方——這比沒有例外更有說服力。**

**(2) 正文沒有並列的一組數字：五種氣味的同側反應強度差了近兩倍。** 由 E 的總平均峰值判讀（※ 從圖判讀，以軸上 10 個百分點 ＝ 52 px 校準、取線的中心，誤差約 ±0.5 個百分點）：**MePhS 約 13.4%、BzCHO 約 11.4%、1PnOH 約 10.5%、EtOAc 約 8.7%、GeOAc 約 7.6%**，最強與最弱相差 **1.8 倍**。**最弱的 GeOAc 也是星號最少的一種（\*\*），但兩個排序並不完全一致**（1PnOH 的峰值高於 EtOAc，星號卻同為 \*\*\*）。所以 G 的星號碼反映的至少有一部分是「這種氣味在同側激起多少反應」，不只是「左右分得多開」。論文沒有把這兩件事分開討論。

**(3) A 圖是示意圖，不是計數圖。** 它畫了 9 顆 KC、6 列區室、3 支氣味輸入箭頭，而一齡幼蟲實際有約 100 顆 KC（引 Eichler 2017；Aso 2023 轉引同一篇寫「約 70 顆**成熟** KC」，是定義不同不是矛盾，見本節上方與 [[e-larval-l1-connectome]]）、11 個區室（圖 2B）、21 型嗅覺受體神經元。引用這張圖時不要從格數或顆數推任何東西。

**(4) D 圖的邊粗細是突觸數的平方根，不是突觸數。** 圖例標 100／500／2000／8000 四級。**平方根尺度會把差距壓扁**：8000 與 100 相差 80 倍，畫出來的線寬只差 9 倍。要比較通路強弱必須回到數字，不能目視。這張圖在圖 2C 與圖 3A 以同一版本重複出現，只換了哪一型節點塗成綠色。

**(5) 這張圖不能回答的事：對側的「幾乎沒有」是多小。** 全篇沒有給精確 P 值，也沒有給對側／同側的比值或它的信賴區間。H 圖提供了可以自己算的素材（每個點的座標），但論文沒有算。

### 圖 2：MBIN 的反應在十格裡都左右對稱

![Figure 2：MBIN 族群把單側嗅覺刺激對稱化](../../assets/zimmerman2026-fig2.jpg)

<small>圖片出處：Zimmerman DM, de Bivort BL, Samuel ADT. *Sci Adv* 12:eaeg1229 (2026)，Figure 2。© 2026 The Authors，CC BY 4.0，依授權重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13537232/)。</small>

> **原圖說（Figure 2）：** Symmetrization of unilateral olfactory stimuli by the MBIN ensemble. (A) Maximum intensity projection of a representative 3D volume (single timepoint) through an L1 larval brain expressing presynaptically trafficked GCaMP in MBINs (via Vmat-­T2A-­GAL4) and RFP in KCs (MB247-­RFP). Scale bar 30 μm. (B) Simplified anatomical representation of the 11 larval MB compartments, colored by lobe (pedunculus, vertical lobe, medial lobe, or calyx). Dashed line indicates the two compartments (IT and LT) which could not be consistently separated in our recordings and which we therefore agglomerate. (C) Summarized wiring diagram of the larval olfactory system as in Fig. 1D. MBINs (green) express GCaMP for calcium imaging. Red 'X' indicates effect of unilateral ablation. (D to F) Plots show ipsilateral (D) and contralateral (E) presynaptic GCaMP6s transients and peak ipsilateral vs. contralateral response amplitudes (F) evoked by one-­sided stimulation with methyl phenyl sulfide (10−4). In (D) and (E), dark lines represent grand averages over n = 8 animals and 4 stimulus repetitions per animal; gray shaded regions are bootstrapped 95% CIs. Colored vertical bars represent 5 s stimulus periods. (G) Scatter plots of ipsilateral and contralateral MBIN activity in the 15 s following stimulus onset. Bold points represent peak responses. Diagonal lines represent equality between ipsilateral and contralateral response amplitudes. Each column shows responses in a different anatomically defined MBIN compartment. One pair of MB compartments, the intermediate toe (IT) and lower toe (LT) of the medial lobe, could not be reliably distinguished and are thus combined for purposes of data visualization. See also fig. S3. Anatomical abbreviations: CA, calyx; IP, intermediate penduncle; LP, lower peduncle; LA, lateral appendix; UVL, upper vertical lobe; IVL, intermediate vertical lobe; LVL, lower vertical lobe; SHA, shaft; I/LT, intermediate/lower toe; UT, upper toe. Statistics: n.s., Padj ≥ 0.05 (paired Student's t test with Holm's correction).

**圖說中譯：** MBIN 族群把單側嗅覺刺激對稱化。(A) 一齡幼蟲腦的代表性三維體積（單一時間點）最大強度投影，腦中以 `Vmat-T2A-GAL4` 在 MBIN 表現突觸前定向的 GCaMP、以 `MB247-RFP` 在 KC 表現 RFP。比例尺 30 µm。(B) 11 個幼蟲蕈狀體區室的簡化解剖示意，依葉（柄部、垂直葉、內側葉、萼部）上色。虛線標出在本研究的記錄中無法穩定分開、因此被合併的那兩格（IT 與 LT）。(C) 幼蟲嗅覺系統的摘要接線圖，同圖 1D。MBIN（綠色）表現 GCaMP 供鈣成像。紅色「X」標示單側燒斷的效果。(D 到 F) 圖中畫的是單側以甲基苯基硫醚（10⁻⁴）刺激誘發的同側（D）與對側（E）突觸前 GCaMP6s 瞬變，以及同側對對側的峰值反應幅度（F）。(D) 與 (E) 中深色線為 n ＝ 8 隻動物、每隻 4 次刺激重複的總平均；灰色陰影為自助法 95% 信賴區間。彩色直條代表 5 秒的刺激期。(G) 刺激開始後 15 秒內同側與對側 MBIN 活動的散布圖。粗點代表峰值反應。對角線代表同側與對側反應幅度相等。每一欄是一個不同的、以解剖定義的 MBIN 區室的反應。有一對蕈狀體區室——內側葉的中趾（IT）與下趾（LT）——無法可靠地分辨，因此為了資料呈現而合併。另見補充圖 S3。解剖縮寫：CA，萼部；IP，中柄；LP，下柄；LA，側附區；UVL，上垂直葉；IVL，中垂直葉；LVL，下垂直葉；SHA，幹部；I/LT，中／下趾；UT，上趾。統計：n.s.，Padj ≥ 0.05（配對 t 檢定加 Holm 校正）。

**解讀：**

**(1) 這張圖最該看的是 D 與 E 兩列放在一起有多像，而不是 F 的十個 n.s.** 同側（D）與對側（E）的總平均曲線逐格比對，形狀、上升時間與峰值都接近；**真正出現「對側高於同側」的是 SHA（約 5.6% 對 8.2%，差 2.6 個百分點）與 LVL（2.5% 對 3.6%）**，而 IP 其實是同側略高（9.9% 對 9.3%）；其餘各格的差都在判讀誤差之內（※ 從圖判讀，以軸上 10 個百分點 ＝ 55.8 px 校準）。F 的十個 n.s. 是統計結論，D 與 E 的相似才是可以直接看到的現象。

**(2) 視覺陷阱：F 的「ns」不等於「兩組分布一樣」。** F 是配對連線圖，十格每格 32 條線（8 隻 × 4 次）。**連線的方向在同一格裡上下都有**——例如 IP、LA、UVL 三格都有好幾條明顯往上（對側較高）與往下（同側較高）的線並存。「校正後不顯著」在這裡的意思是「上升與下降大致抵消」，不是「每一次測量都對稱」。要支持「真的對稱」需要等價性檢定，本篇沒有做。

**(3) 正文沒算、但可以從這張圖算的量：MBIN 的反應幅度比 KC 低。** 由 D 判讀（※ 從圖判讀，誤差約 ±1 個百分點），十格依序（CA、IP、LP、LA、UVL、IVL、LVL、SHA、I/LT、UT）約為 5.9、9.9、4.3、7.5、7.7、4.5、2.5、5.6、2.0、2.5（%），最強的是 IP、最弱的是 I/LT；而圖 1E 的 KC 同側峰值最高到約 13.4%。兩套實驗用的是不同的感測器（KC 是 GCaMP6m、MBIN 是突觸前定向的 syt::GCaMP6s）與不同的腔室（bulk 軸突 vs 各區室 ROI），**所以這個比較只能當成「兩套量測的動態範圍不同」的提醒，不能當成神經元活動強弱的比較**（※ 推論，論文沒有並列這兩組數字）。

**(4) B 圖是本庫目前唯一一張標出 11 格解剖位置的幼蟲蕈狀體示意圖。** 它把 11 格分成四群：垂直葉（VL：UVL、IVL、LVL、LA）、內側葉（ML：UT、IT、LT、SHA）、柄部（ped：LP、IP）、萼部（CA）。**本庫另一篇幼蟲來源 [[s-franke-2026-octopamine-tunes-dan]] 用的是 a–k 的字母命名，兩套沒有人對照過**（見問題與限制第 10 條）。

**(5) 這張圖不能回答的事：哪一型 MBIN 對稱。** `Vmat-T2A-GAL4` 是把全腦單胺神經元一起標記，所以每一格的訊號是該格所有 MBIN 的合計。幼蟲每格有 1–3 顆 MBIN，型別不同（見問題與限制第 8 條）。

### 圖 3：五型 MBON 有三種側別樣式

![Figure 3：不同的 MBON 表現出不同程度的半腦間整合](../../assets/zimmerman2026-fig3.jpg)

<small>圖片出處：Zimmerman DM, de Bivort BL, Samuel ADT. *Sci Adv* 12:eaeg1229 (2026)，Figure 3。© 2026 The Authors，CC BY 4.0，依授權重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13537232/)。</small>

> **原圖說（Figure 3）：** Different MBONs exhibit varying degrees of interhemispheric integration. (A) Summarized wiring diagram of the larval olfactory system as in Fig. 1D. MBONs (green) express GCaMP for calcium imaging. Red 'X' indicates effect of unilateral ablation. (B) Simplified anatomical representation of the larval MB compartments as in Fig. 2B, with arrows indicating (symmetrized) synaptic input onto MBONs from KC in various compartments and from other MBONs. Pointed arrows represent excitation, blunt arrows represent inhibition. (C) Schematic projection patterns of 5 different MBON types. Filled circles denote cell bodies. Inverted triangles and semicircular arcs denote pre-­and postsynaptic sites, respectively; their size is proportional to the number of such sites per cell type. (D) Quantification of ipsi−/contralateral distribution of pre−/postsynaptic sites for each of the MBON types shown in (C) Error bars represent s.e.m. (which, for the case of n = 2 cells, is simply half of the absolute difference in counts). (E to G) MBONs exhibit diverse ipsi-­vs contralateral tuning to asymmetric odor stimuli; see also fig. S4. Plots show ipsilateral (E) and contralateral (F) presynaptic GCaMP6s transients and peak ipsilateral vs. contralateral response amplitudes (G) evoked by one-­sided stimulation with methyl phenyl sulfide (10−4). In (E) and (F), dark lines represent grand averages over n = 7 ± 1 animals and 3 stimulus repetitions per animal; gray shaded regions are bootstrapped 95% CIs. Colored vertical bars represent 5 s stimulus periods. (H) Scatter plots of ipsilateral and contralateral MBIN activity in the 15 s following stimulus onset. Bold points represent peak responses. Diagonal lines represent equality between ipsilateral and contralateral response amplitudes. Each column shows responses in a specific MBON type, labeled by the corresponding split-­GAL4 line (see Methods). Statistics: n.s., Padj ≥ 0.05; \*Padj < 0.05; \*\*Padj < 0.01 (paired Student's t test with Holm's correction).

**圖說中譯：** 不同的 MBON 表現出不同程度的半腦間整合。(A) 幼蟲嗅覺系統的摘要接線圖，同圖 1D。MBON（綠色）表現 GCaMP 供鈣成像。紅色「X」標示單側燒斷的效果。(B) 幼蟲蕈狀體區室的簡化解剖示意，同圖 2B，箭頭標示（已對稱化的）各區室 KC 以及其他 MBON 對 MBON 的突觸輸入。尖頭箭頭代表興奮，鈍頭箭頭代表抑制。(C) 五種不同 MBON 型別的投射樣式示意。實心圓代表細胞體。倒三角形與半圓弧分別代表突觸前與突觸後位點，大小正比於該細胞型每顆細胞的該類位點數目。(D) (C) 所示各 MBON 型別的突觸前／後位點在同側／對側的分布量化。誤差棒代表標準誤（在 n ＝ 2 顆細胞的情況下，它就只是兩個計數之差的絕對值的一半）。(E 到 G) MBON 對不對稱的氣味刺激表現出各異的同側與對側調性；另見補充圖 S4。圖中畫的是單側以甲基苯基硫醚（10⁻⁴）刺激誘發的同側（E）與對側（F）突觸前 GCaMP6s 瞬變，以及同側對對側的峰值反應幅度（G）。(E) 與 (F) 中深色線為 n ＝ 7 ± 1 隻動物、每隻 3 次刺激重複的總平均；灰色陰影為自助法 95% 信賴區間。彩色直條代表 5 秒的刺激期。(H) 刺激開始後 15 秒內同側與對側 **MBIN** 活動的散布圖〔**原文如此，應為 MBON**〕。粗點代表峰值反應。對角線代表同側與對側反應幅度相等。每一欄是一種特定 MBON 型別的反應，以對應的 split-GAL4 品系標示（見方法）。統計：n.s.，Padj ≥ 0.05；\*Padj < 0.05；\*\*Padj < 0.01（配對 t 檢定加 Holm 校正）。

**解讀：**

**(1) 整張圖最重要的一格是 G 的第二欄，而正文只用一句帶過它。** MBON-m1 在 G 裡的連線**是往上走的**——對側大於同側——與第一欄的 MBON-c1（往下走）方向相反。E 與 F 看得更清楚：m1 的同側總平均峰值只有約 2%，對側升到約 6–7% ΔF/F₀（※ 從圖判讀，誤差約 ±1 個百分點）。**正文寫「MBON-c1 與 MBON-m1 幾乎完美地保留了刺激側別的資訊」，兩型放在同一句、沒有寫出方向相反。** 讀者若不看圖，很容易把 m1 讀成「同側反應強」。

**(2) 方向相反的原因就畫在同一張圖上。** C 欄的 m1 示意：細胞體與半圓弧（突觸後）在一側，倒三角（突觸前）主要在另一側；D 欄的 m1 柱狀圖也是 post 偏同側、pre 偏對側。**※ 推論（本頁依 C、D 推得，論文沒有寫）：成像量的是突觸前鈣，而 m1 的軸突跨過中線，所以「訊號出現在對側」代表側別被保留下來，不代表 m1 對另一邊的氣味有反應。** 不確定範圍見「3.4」那一條 `？待查`——圖 3 的「同側／對側」是以哪個解剖參照定義的，圖說沒有明寫。

**(3) 視覺陷阱：D 的縱軸是對數尺度（10¹ 到 10⁴）。** 目視看起來差一小截的柱子，實際上差一個數量級。例如 m1 的 post 同側約 8×10²、對側約 6×10¹（差約 13 倍），柱高看起來只差三分之一。**要比較突觸數必須讀刻度，不能比柱高。**

**(4) 誤差棒在這裡幾乎沒有資訊量，而圖說誠實地說了。** 「n ＝ 2 顆細胞時，標準誤就只是兩個計數之差的絕對值的一半」——換句話說，D 的誤差棒不是變異度的估計，而是「左右兩顆差多少」的另一種畫法。**這是本篇少見的、作者主動指出自己統計量侷限的地方，值得記上一筆。**

**(5) B 圖給出本庫目前唯一的一份「MBON 落在哪一格」對照，但只有五型。** 依 B 圖讀出（尖頭箭頭為 KC 的興奮性輸入）：**a2 的樹突在萼部（CA）、c1 在下柄（LP）、i1 在上趾（UT）、h1/h2 在幹部（SHA）；m1 則同時從中垂葉（IVL）、下垂葉（LVL）與側附區（LA）三格收 KC 輸入**，另從 i1 與 h1/h2 收 MBON 輸入（兩者都是鈍頭箭頭＝抑制）。**※ 推論：這組對照支持「字母命名大致對應區室位置」的讀法**（a↔CA、c↔LP、h↔SHA、i↔UT），但 m1 跨三格、而且字母 m 超出 a–k 的範圍，所以這不是一對一的映射。不確定範圍：本頁沒有任何來源可以核對 b、d、e、f、g、j、k 這幾個字母對應哪一格。

**(6) 正文沒提到的一條連結：B 圖畫了 i1 ⊣ m1。** 正文談 m1 的抑制性輸入時只點名 h1/h2 與 k1，而 k1 不在這張圖上。`？待查`：正文所謂 k1 的「2 跳」是不是經由 i1。

### 圖 4：單側活化 MBON 使轉彎偏向

![Figure 4：不同的 MBON 接到側別各異的下游細胞型，對轉彎的效果也不同](../../assets/zimmerman2026-fig4.jpg)

<small>圖片出處：Zimmerman DM, de Bivort BL, Samuel ADT. *Sci Adv* 12:eaeg1229 (2026)，Figure 4。© 2026 The Authors，CC BY 4.0，依授權重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13537232/)。</small>

> **原圖說（Figure 4）：** Different MBONs target variously lateralized downstream cell types and exert diverse effects on turning. (A) Schematic of the behavior rig used for optogenetic activation experiments. Filtered light (cut-­on wavelength 610 nm) from a computer-­controlled DLP projector illuminates an array of single-­animal behavioral arenas, which are also backlit with IR light from below. An overhead camera with IR filter records larval locomotion. (B) Larvae stochastically expressing CsChrimson in various MBON types are placed in individual arenas and stimulated with red light. Stimulation-­induced turning is recorded and correlated post hoc with each animal's expression pattern. (C to E) Optogenetic activation of individual MBONs modulates turning in a variably side-­biased manner; see also fig. S5 for complete sample size information. Plots depict the change in side-­specific turn rates triggered by optogenetic stimulation of 0 (C), 1 (D), or 2 (E) cells of the indicated MBON type in each row. For the 2-­cell case of MBON-­h1/h2, animals expressed the optogenetic effector CsChrimson::mVenus in 1 cell of each hemisphere. Dark lines represent ensemble averages and shaded regions represent ±1 s.e.m. (F) Quantification of the number of ipsi−/contralateral presynaptic sites for all major postsynaptic partners (receiving at least 5 synapses in both brain hemispheres) of the indicated MBON type. Data for the MBON itself are in red. Statistics: n.s., Padj ≥ 0.05; \*Padj < 0.05; \*\*Padj < 0.01 (unpaired Student's t test with Holm's correction).

**圖說中譯：** 不同的 MBON 接到側別各異的下游細胞型，對轉彎的效果也不同。(A) 光遺傳活化實驗所用行為裝置的示意。由電腦控制的 DLP 投影機射出濾過的光（cut-on 波長 610 nm），照亮一整排單隻動物的行為競技場，競技場下方另以紅外光背照。裝有紅外濾片的頂置相機記錄幼蟲運動。(B) 把在各種 MBON 型別中隨機表現 CsChrimson 的幼蟲放進個別競技場，以紅光刺激。刺激誘發的轉彎被記錄下來，事後與每隻動物的表現樣式對應。(C 到 E) 光遺傳活化個別 MBON 會以側別偏向程度不一的方式調節轉彎；完整的樣本數資訊另見補充圖 S5。圖中畫的是以光遺傳刺激各列所示 MBON 型別的 0 顆（C）、1 顆（D）或 2 顆（E）細胞所觸發的、分側的轉彎率變化。MBON-h1/h2 的 2 顆細胞情況，是動物在每個半腦各有 1 顆細胞表現光遺傳效應子 CsChrimson::mVenus。深色線為族群平均，陰影為 ±1 標準誤。(F) 各所示 MBON 型別的全部主要突觸後夥伴（在兩個腦半球都收到至少 5 個突觸者）的同側／對側突觸前位點數目量化。該 MBON 自己的資料以紅色表示。統計：n.s.，Padj ≥ 0.05；\*Padj < 0.05；\*\*Padj < 0.01（**非配對** t 檢定加 Holm 校正）。

**解讀：**

**(1) 這張圖真正的主角是 D 中間那一列的兩個星號，而第二個星號在圖說裡沒有被解釋。** MBON-m1 的 1 顆細胞條件有兩個標記：刺激期間的 \*\*（同側轉彎下降得比對側多），以及**刺激結束之後**的 \*（同側轉彎回升得比對側多）。正文把後者稱為「不對稱的 OFF 反應」。**在圖上它是第二個獨立的效應，位置在紅色刺激區塊的右緣之外**（約 6.5 秒處，※ 從圖判讀），很容易被當成同一個效應的尾巴。

**(2) 效應的絕對大小很小，縱軸的範圍放大了它。** 縱軸只跨 0.04 到 0.08 Hz。MBON-m1 同側轉彎率從基線約 0.047 Hz 降到 **0.0366**、對側降到 **0.0415**（※ 從圖判讀，以軸上 0.02 Hz ＝ 93.8 px 校準，誤差約 ±0.001 Hz）；MBON-a2 同側升到 **0.071**、對側 **0.065**。**換算成相對變化，m1 的同側—對側差約是基線的一成**（0.0366 對 0.0415，差 0.005，基線 0.047；※ 以軸上 0.02 Hz ＝ 93.8 px 校準重量，**原本本頁寫 15%，2026-12-03 驗收更正**）。這個換算論文沒有做。

**(3) 對照組（C 與 E）比的不是同一個比較，而圖例就寫在上面。** C 與 E 的圖例是 left／right，D 是 ipsi／contra。0 顆與 2 顆的動物沒有「同側」可言——**它們能排除的是「紅光本身造成左右偏向」，不是「兩顆都點亮時不對稱消失」。** 另外 **C 與 E 兩欄完全沒有標註任何檢定結果，連 n.s. 都沒有**，所以正文「這些不對稱在對照動物身上不存在」在圖面上沒有對應的檢定標記。

**(4) F 的「m1 特別突出」沒有可驗算的量。** F 只畫散布點，沒有不對稱指標、沒有檢定。三格目視都有遠離對角線的點——例如 a2 那一格有一個夥伴的對側突觸前位點達約 700、同側接近 0（※ 從圖判讀）。**要支持「m1 的下游特別不對稱」，需要一個跨三型可比的指標，本篇沒有給。**

**(5) 這張圖不能回答的事：每一條曲線背後有幾隻幼蟲。** 圖說把完整樣本數指向補充圖 S5，本庫未取得。**對 n.s. 的那一列（MBON-h1/h2）尤其要緊**——沒有 N 就無法判斷那是「真的沒有不對稱」還是「樣本不足」。

### 圖 5：兩側各一顆嗅覺神經元，比同側兩顆爬得好

![Figure 5：兩側的空間比較提升趨化表現](../../assets/zimmerman2026-fig5.jpg)

<small>圖片出處：Zimmerman DM, de Bivort BL, Samuel ADT. *Sci Adv* 12:eaeg1229 (2026)，Figure 5。© 2026 The Authors，CC BY 4.0，依授權重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13537232/)。</small>

> **原圖說（Figure 5）：** Bilateral spatial comparisons enhance chemotaxis performance. (A) Schematic representation of the CsChrimson expression pattern in 42a/42b ORNs for each class of experimental animals. "No cell" larvae express CsChrimson in 0/4 ORNs and "1 cell" larvae in 1/4 ORNs; "cis" and "trans" larvae express CsChrimson in 2/4 ORNs on the same or opposite sides, respectively. (B) Representative spatial trajectories of each class of larvae in a radially symmetric exponential optogenetic gradient. (C) Ensemble-­averaged time course of fictive stimulus intensity (normalized to maximum value) for each class of larvae. Retinal-­fed larvae (ATR+) are shown in orange, control larvae (ATR−) in blue. (D) Quantification of chemotaxis scores for each class of larvae. Scores represent the increase in relative stimulus intensity over time for each ATR+ larva normalized to ATR− controls of the same class (see Methods). Larvae in the trans configuration achieve significantly higher mean chemotaxis scores than those in the cis configuration. See also fig. S7. Statistics: n.s., Padj ≥ 0.05; \*Padj < 0.05; \*\*Padj < 0.01; \*\*\*Padj < 0.001 (unpaired Student's t test with Holm's correction).

**圖說中譯：** 兩側的空間比較提升趨化表現。(A) 各類實驗動物在 42a／42b 嗅覺受體神經元中 CsChrimson 表現樣式的示意。「No cell」幼蟲在 4 顆嗅覺受體神經元中有 0 顆表現 CsChrimson，「1 cell」幼蟲有 1 顆；「cis」與「trans」幼蟲在 4 顆中有 2 顆表現，分別位於同一側或相對兩側。(B) 各類幼蟲在徑向對稱的指數光遺傳梯度中的代表性空間軌跡。(C) 各類幼蟲虛擬刺激強度（以最大值標準化）的族群平均時間歷程。餵過視黃醛的幼蟲（ATR＋）以橘色表示，對照幼蟲（ATR−）以藍色表示。(D) 各類幼蟲趨化分數的量化。分數代表每一隻 ATR＋ 幼蟲在全程中相對刺激強度的增加量，以同類別的 ATR− 對照標準化（見方法）。trans 構型的幼蟲達到的**平均**趨化分數顯著高於 cis 構型。另見補充圖 S7。統計：n.s.，Padj ≥ 0.05；\*Padj < 0.05；\*\*Padj < 0.01；\*\*\*Padj < 0.001（非配對 t 檢定加 Holm 校正）。

**解讀：**

**(1) 這張圖真正該看的是「cis 對 1 顆」那一條 n.s.，不是「cis 對 trans」那一個星號。** 把一顆加到同一邊（1 顆 → cis）沒有造成可偵測的改善；把它加到另一邊（cis → trans）才有。**兩個比較並排，才構成「有用的是分佈、不是數量」這個論證**；只看 cis vs trans 一條，無法排除「trans 組只是剛好比較會爬」。

**(2) 視覺陷阱：C 的四格縱軸範圍各不相同。** 約為 0.05–0.25、0.05–0.35、0.1–0.4、0.0–0.4（※ 從圖判讀）。**四類動物的橘色曲線不能跨格目視比較**，能比較的量在 D。

**(3) 正文的數字與圖上的數字是兩個不同的統計量，不要混用。** 正文的 ∆[chemotaxis score] ＝ **0.30 ± 0.11** 是**平均**差，圖說也寫 mean；而 D 畫的是小提琴圖加中位數（※ 從圖判讀，以 y 軸刻度校準：no cells **0.37**、1 cell **0.67**、cis **0.83**、trans **1.44**，誤差約 ±0.05）。**cis 與 trans 的中位數差 0.61，是平均差 0.30 的兩倍**，原因很可能是 trans 組下緣有一個約 −4.6 的極端值把平均拉低（※ 推論，本頁依 D 的分布形狀推得）。本庫引用時一律用正文的平均差。

**(4) 「± 0.11」是什麼，全篇沒有交代。** 已 `grep` 過 `±` 與 `s.e.m`。**全篇有定義的誤差表示有三類**：圖 1E/F、2D/E、3E/F 的灰色陰影是**自助法 95% 信賴區間**；圖 3D 的誤差棒是 **s.e.m.**（圖說並自陳「n ＝ 2 顆時就只是兩個計數之差的一半」）；圖 4C–E 的陰影是 **±1 s.e.m.**。**只有正文這個 ∆ 值的「±」沒有任何定義。**如果它是差值的標準誤，那麼 t ≈ 2.7，與 D 上的單星相符；如果是標準差，顯著性就說不通。`？待查`。

**(5) 圖上畫了五組比較，沒有「no cells 對 trans」。** 括號由下而上是：no cells–1 cell（\*）、1 cell–cis（n.s.）、no cells–cis（\*\*\*）、cis–trans（\*）、1 cell–trans（\*\*\*）。**（以 300 dpi 圖上括號端點的像素位置確認過，不是目測。）** 最基本的「完全沒有開關 vs 兩側各一顆」沒有被畫出來，雖然它可以由 no cells–cis 與 cis–trans 間接推得。

**(5b) B 的「代表性軌跡」怎麼挑的，圖說沒有交代，本頁也不從它下任何結論。** 圖 5B 的圖說只寫 "Representative spatial trajectories"，沒有說一格畫了幾隻、依什麼標準挑。**外行讀者最容易從 B 目視下結論**，而四類動物的差別只有 0.3 個趨化分數，不是軌跡圖上看得出來的量。要比較請看 D。

**(6) 「no cells」這一組依建構應以 0 為中心，實測中位數 ＋0.37。** 趨化分數是以**同類別**的 ATR− 幼蟲為基準的 z 分數，而「no cells」的 ATR＋ 與 ATR− 都沒有可活化的開關。**※ 推論（本頁）：這個偏移表示餵食視黃醛本身、或 ATR＋／ATR− 兩群之間的其他差異帶來了一點系統性差距**，而其餘三組的分數都疊著同一個偏移。不確定範圍：中位數是判讀值，而且分布左尾很長，平均可能更接近 0。這不影響組間比較，但影響「分數大於 0 就代表會趨化」這種讀法。論文沒有討論這一點。

---

## 相關

- [[numbers]] — 本篇貢獻的數字：三套成像的樣本數與統計門檻、11 個幼蟲蕈狀體區室的解剖縮寫、五型 MBON 的側別結果、趨化分數的定義與四類動物的 n、以及全套成像與行為的儀器參數
- [[e-larval-l1-connectome]] — 本次依開頁門檻新開；本篇圖 3D 與圖 4F 直接從這份資料數突觸
- [[c-larval-chemotaxis]] — 本次依開頁門檻新開；本篇的趨化分數、weathervaning 與 tropotaxis／klinotaxis 的分工都在那裡
- [[s-eschbach-2021-learned-innate-valence-integration]] — 同一批幼蟲 MBON split-GAL4 品系的來源；MBON-m1、a2、h1/h2 的趨近／躲避標定
- [[s-franke-2026-octopamine-tunes-dan]] — 另一篇幼蟲來源（同日收錄）；用的是 a–k 的區室命名，與本篇的解剖縮寫沒有人對照過
- [[t-mbon-to-action]]、[[c-mb-compartment]]、[[c-presynaptic-calcium]]、[[c-valence-coding]]、[[e-kenyon-cell]]、[[e-mushroom-body]]、[[e-mbon]]、[[e-cschrimson]]、[[e-gcamp]]、[[e-split-gal4]]、[[e-mb247-gal4]]
- [[syn-contradictions]] — 新增空缺 3.49（單側訓練、另一側測驗的實驗庫內一篇都沒有）。**另：幼蟲 KC 顆數「約 70 對約 100」經查是定義不同（Aso 2023 寫的是「成熟 KC」），依硬規則不開矛盾條目**
- 待開頁面：[[e-r14h06-gal4]]（2026-12-03 已開頁，與 [[s-eschbach-2021-learned-innate-valence-integration]]、[[s-jones-2025-memory-transcriptome-time-course]] 共三篇）、`e-vmat-t2a-gal4`（全部單胺神經元的驅動品系）、[[e-sparc]]（比例可控的隨機表現系統，**2026-12-08 已開頁**：本篇與 [[s-chen-2026-sleep-sk-pattern-separation]] 共兩篇）、`e-syt-gcamp6s`、`e-margo`（追蹤軟體）、`e-magatanalyzer`（幼蟲行為分析）、`e-itk-elastix`、`e-napari`、`e-microfluidic-odor-chip`（微流道氣味遞送晶片）、`e-dorsal-organ`（幼蟲的背器）、[[e-lateral-horn]]（2026-12-03 已開頁）、`e-mbon-m1`、`e-mbon-a2-larval`、`c-weathervaning`、`c-laser-ablation`、`c-stochastic-labeling`

## 出處

Zimmerman DM, de Bivort BL, Samuel ADT. The larval *Drosophila* mushroom body balances lateralized sensing and interhemispheric integration. *Science Advances* 12, eaeg1229 (2026). https://doi.org/10.1126/sciadv.aeg1229

本篇為 Creative Commons Attribution 4.0（CC BY）開放取用，圖片與全文可自由使用與散布，本頁依授權重製五張主圖並逐圖標明出處。依本庫政策，全文 PDF 不進 repo；全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC13537232/ 免費閱讀。
