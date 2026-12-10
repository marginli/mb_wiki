---
title: "Convergence-divergence circuits for multimodal integration of innate and learned opponent valences"
citation: "*Frontiers in Systems Neuroscience* 20, 1822122 (2026)（文章編號制，無起迄頁；PDF 共 30 頁）. doi: 10.3389/fnsys.2026.1822122 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13190573/)（CC BY 4.0）"
created: 2026-12-10
updated: 2026-12-10
tags: [source, active, mb-memory-dynamics]
confidence: medium
---
<!-- 本機 PDF：papers/2026-Convergence-divergence%20circuits%20for%20multimodal%20integration%20of%20innate%20and%20learned%20opponent%20valences.pdf -->

# Convergence-divergence circuits for multimodal integration of innate and learned opponent valences

**用於整合先天與習得之相反價值的「收斂—發散」迴路**

| 項目 | 內容 |
|---|---|
| **出處** | *Frontiers in Systems Neuroscience* 20, 1822122 (2026)（文章編號制，無起迄頁；PDF 共 30 頁）. doi: 10.3389/fnsys.2026.1822122 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13190573/)（CC BY 4.0） |
| 日期 | 收稿 2026-03-03；修訂 2026-04-06；接受 2026-04-13；**出版 2026-05-07**。四個日期都印在 PDF 首頁側欄 |
| 通訊作者 | Yi Sun（sunyi@westlake.edu.cn），西湖大學。PDF 只有英文名 |
| 作者 | 共 8 人：Wenjing Wang、Yaokai Yang、Qiong Liu、Yunming Gao、Qiantao Lv、Kaiqi Zhang、Jing Ning、Yi Sun。**PDF 沒有標註共同第一作者。** 與本庫有關的人：通訊作者與其中**六位**（Wenjing Wang、Yaokai Yang、Qiong Liu、Yunming Gao、Qiantao Lv、Jing Ning；Kaiqi Zhang 不在，攻擊那篇的是 Xingjiang Zhang）也是 [[s-wang-2026-hunger-aggression-mbon11]] 的作者，**兩篇出自同一個實驗室**；本篇正是該篇的參考文獻 55 |
| 機構 | 五個掛名單位：1 復旦大學（上海）；2 西湖大學生命科學學院「未來產業研究中心」與浙江省生長調控及轉化研究重點實驗室；3 西湖生命科學與生物醫學實驗室；4 西湖高等研究院基礎醫學研究所；5 浙江大學。全部在中國 |
| 資料庫 | **本篇不釋出新資料、也不釋出程式碼**（Data availability 只寫「原始貢獻包含在文章／補充資料中」）。分析用兩份現成連結體並寫明版本：[[e-hemibrain]] **v1.2.1** 與 [[e-flywire]] **v783**。工具：`umap`、[[e-navis]]（形態分析）、`dotmotif`（基序計數）、Neuroglancer（電顯 2D 檢視）、Blender（3D 重建）、MolView（化學結構圖）、[[e-nblast]]（形態相似度） |
| 補充資料 | 補充圖 **S1–S9**、補充表 **S1**（腦區與細胞型縮寫）、補充影片 **S1–S3**。**本庫已全部取得**（2026-12-10 經 Europe PMC 的 `supplementaryFiles` 介面；Data_Sheet_1.pdf 共 22 頁）。本頁的精確 *P* 值一律取自補充圖 S3 的圖說 |
| 編輯／審查 | *Frontiers* 採具名審查。編輯 **Yuri B. Saalmann**（University of Wisconsin-Madison）；審查人 **Anna Phan**（University of Alberta）與 **Ayaka Kato**（Icahn School of Medicine at Mount Sinai）。三人都不是本篇所比較的既有方法的作者 |

> **本篇為 CC BY 4.0 開放取用**（PDF 首頁版權欄：Creative Commons Attribution License），圖片與 PDF 可自由使用與散布，本頁仍逐圖標明出處與授權。依本庫政策，全文 PDF 不進 repo，資料表「出處」列連到 PMC 免費全文。
>
> **圖檔命名的前綴是 `wang2026b-`，不是 `wang2026-`。** 本庫的機械命名規則是「第一作者姓氏＋年份」，而 [[s-wang-2026-hunger-aggression-mbon11]]（同一個實驗室的另一篇，第一作者 Junlong Wang）已經佔用了 `wang2026-fig1`–`fig8`。本篇依收錄順序加後綴 `b`。**這是本庫第一次發生同姓同年撞號**，規則本身未改（規則檔 `CLAUDE.md` 由使用者維護，本次未動），處理方式記在回報檔。

---

## 為什麼重要

> 本節說的是這篇論文在本知識庫裡的位置。**完全不熟果蠅腦迴路的讀者請先看「科普文」一節。** 本頁的三個標記先交代：像 [[e-kenyon-cell]] 這樣的雙中括號是指向本庫另一頁的內部連結；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據；「？待查」是值得查證但目前沒有來源可以回答的事，標了就先不填。

**先把本頁反覆出現的十二個詞固定下來。** **蕈狀體（mushroom body, MB）**＝果蠅腦中把氣味與好壞結果連起來的構造，存放**學到的**價值（見 [[e-mushroom-body]]）。**側角（lateral horn, LH）**＝與蕈狀體並列的另一個嗅覺出口，一般認為負責**天生就有的**好惡（見 [[e-lateral-horn]]）。**MBON／LHON**＝蕈狀體輸出神經元與側角輸出神經元，分別把這兩種價值送出去（[[e-mbon]]）。**DAN**＝多巴胺神經元，把獎賞或懲罰訊號送進蕈狀體（[[e-dopaminergic-neuron]]）。**中央複合體（central complex, CX）／扇形體（fan-shaped body, FB）**＝腦中央一組與導航、目標導向動作選擇有關的構造；FB 的細胞分成切向（tangential, FBt）與柱狀（columnar, FBc）兩類（[[e-fan-shaped-body]]）。**上原腦（superior protocerebrum, SP）**＝本篇把四塊神經氈合起來的統稱：SMP（上內側）、SIP（上中間）、SLP（上外側）與 CRE（冠狀區）；它夾在蕈狀體、側角與中央複合體之間（[[e-superior-protocerebrum]]）。**SPIN（SP 內在神經元，SP intrinsic neuron）**＝本篇自創的定義：突觸有八成五以上落在 SP 之內的細胞。**uPN／mPN**＝單一嗅小球投射神經元與多嗅小球投射神經元，把嗅葉的訊號往上送（[[e-projection-neuron]]）。**價值（valence）**＝一個刺激是「好」還是「壞」，是一個純量。**分流抑制（shunting inhibition）**＝抑制性突觸打開氯離子通道，把流經樹突的興奮電流「短路」掉；它的效果強烈取決於抑制突觸長在樹突的哪一段。**測地距離（geodesic distance）**＝沿著細胞的分枝量出來的距離，不是空間直線距離。**自編碼器（autoencoder）**＝機器學習裡一種先把高維輸入壓成低維、再展開回去的網路。

**本篇的核心主張是一句話：果蠅腦裡存在一群夾在蕈狀體、側角與中央複合體之間的神經元（SPIN），先天價值（來自側角）與習得價值（來自蕈狀體）在同一顆 SPIN 的樹突上以興奮與抑制的形式合流，再發散給扇形體；而「誰壓得過誰」是由突觸長在樹突哪一段決定的。**

**這對本庫有五層意義。**

第一層，**它直接填進 [[t-innate-learned-integration]] 的第一個位置，而那個位置十二年來只有解剖推測。** [[s-aso-2014-mb-architecture]] 量到 MBON 軸突末梢有 99% 落在**蕈狀體的葉**與 CRE、SMP、SIP、SLP、側角這五塊神經氈（**分母包含蕈狀體的葉本身**，所以這不是「99% 落在上原腦與側角」），姊妹篇 [[s-aso-2014-mbon-valence]] 據此在圖 15 畫出「匯聚區」的概念圖，並自稱那是一個**假設**（postulate）。該主題頁寫得很直白：「兩篇都沒有找出任何一個同時收 MBON 與側角輸入的下游細胞。」**本篇在成蟲身上系統性地找出了這些細胞**——而且不只找到候選，還量出它們的拓樸（多對一的匯入、一對多的發散）與樹突上的排列。**但它仍然不能把那個缺口補滿**：全篇沒有做過任何一次行為、電生理或成像實驗，所有「整合」「壓過」「閘控」都是從接線圖與傳遞物質預測推出來的結構推論。缺的那一項（成蟲匯聚細胞的功能資料）還在。

第二層，**本庫原本只有一顆成蟲的候選匯聚細胞，本篇把它放進了一個 1,411 顆的族群裡。** [[s-aso-2023-upwind-neurons]] 的迎風神經元（UpWiN）同時收 MBON-α1、MBON-α3 與大量側角輸入，本庫在 [[e-smp353-354]] 記下它。**本篇的主角 SMP353 正是同一顆細胞**（hemibrain 裡每半腦一顆、乙醯膽鹼性），而本篇給它的輸入清單比本庫既有的長得多——**二十八型**側角輸出神經元（乙醯膽鹼性 20、GABA 性 4、麩胺酸性 4；2026-12-10 對圖 4B 逐個標籤數過）、兩型 MBON、一型章魚胺神經元（OA-VPM3）與一型血清素神經元。**同一顆細胞因此在本庫有了三份互補的描述**：Aso 2023 的「兩型 MBON 的匯聚點」、[[s-yamada-2023-second-order-conditioning]] 的「MBON-α1 通往獎賞 DAN 的第一站」、以及本篇的「先天與習得價值的收斂—發散樞紐」。

第三層，**它給了本庫第一筆「同一型 MBON 的輸出被安在樹突哪一段」的資料。** 本庫既有的 MBON 下游討論一律停在「誰接到誰、幾個突觸」這一層（[[t-mbon-to-action]]、[[t-mbon-dan-feedback]]）。本篇把 SMP353 與 SIP015 的骨架攤平成樹狀圖，逐個突觸量它到動作電位起始處的測地距離，得到一個新的維度：在 SMP353 上，MBON 的突觸比側角的突觸更靠近起始處（所以習得價值可以蓋過先天價值）；在 SIP015 上剛好相反。**這個「位置決定優先權」的讀法，庫內沒有第二篇來源用過。**

第四層，**它和庫內兩頁的說法對不上，而其中一條必須標為未裁決的矛盾。** 本篇把 MBON07（＝MBON-α1）稱為「嫌惡的」、把 MBON14（＝MBON-α3）稱為「吸引的」，依據是它們的傳遞物質（麩胺酸 vs 乙醯膽鹼）。但 [[s-aso-2014-mbon-valence]] 用 CsChrimson 直接活化這兩型，**兩型都測不出趨避**（MBON-α1 中位數約 0；MBON-α3 的兩條品系都不顯著）。見「四、討論」第 3 條與 [[syn-contradictions]]。

第五層，**它是本庫第一篇把「自編碼器」當成腦區設計原則的來源，而本庫已經有一篇走相反方向的。** [[s-caron-2013-random-convergence]] 與 [[c-sparse-coding]] 講的是嗅葉 → Kenyon 細胞這一段的**發散**（少數通道打散到兩千顆細胞，為的是把相似的氣味分開）；本篇講的是側角／蕈狀體 → SPIN → 扇形體這一段的**收斂再發散**（把全腦多模態輸入壓成一個價值純量，再廣播出去）。作者自己點出兩者方向相反。**庫內先前唯一提過 autoencoder 的是 [[s-minnick-2026-untrained-connectome]]**（2026-12-10 全庫 `grep -rn 'autoencoder\|自編碼' wiki/` 清點，只有那一頁），而那裡講的是模型訓練方式，不是腦區架構。

---

## 論文摘要（原文與中譯）

> Valence detection in complex environment is critical for natural behaviors like foraging. Previous studies have explored valence processing in brain regions like lateral horn (LH) and mushroom body (MB) using simple synthetic stimuli in *Drosophila*. However, the neural basis for valence detection of natural objects in complex contexts remains unclear. Here, by brain-wide connectome analysis, we identified the evolutionarily conserved superior protocerebrum (SP) that integrates brain-wide multimodal inputs mainly via LH and MB, and sends widespread outputs particularly to the central complex (CX). This forms a convergence-divergence circuit resembling an autoencoder architecture, with SP as the bottleneck integrating multimodal information into low-dimensional valence signals. Specifically, SP input LH neurons integrate ethologically related innate valences for robust valence detection in natural environments, and the integration can be unimodal, such as that of diverse odors signaling food, or multimodal, such as that of wind and temperature signaling lousy weather. Opponent valences of attraction and aversion are further integrated into SP for complex valence detection. MB learned valences are also integrated into SP to update LH innate valences with recent experience for flexible valence detection. Attractive and aversive valences, either innate or learned, are integrated via excitatory and inhibitory synapses, respectively to form complex valence signals in a single SP neuron. Organized synaptic compartments support dendritic computation, with SP neurons exhibiting opposite synaptic organizations for opponent valences, indicating dendritic integration for complex valence detection. Our study highlights the importance of SP in multimodal opponent valence integration and suggests generalizable network and dendritic structures for complex valence processing.

**中譯**（本節為忠實翻譯，非自撰內容）：

在複雜環境中偵測價值，對覓食這類自然行為而言至關重要。先前研究以簡單的合成刺激，探討過果蠅側角（LH）與蕈狀體（MB）等腦區的價值處理。然而，在複雜脈絡下偵測自然物件之價值的神經基礎仍不清楚。在此，我們以全腦連結體分析，指認出演化上保守的上原腦（SP）：它主要經由側角與蕈狀體整合全腦的多模態輸入，並送出廣泛的輸出，特別是送往中央複合體（CX）。這形成一個類似自編碼器架構的收斂—發散迴路，SP 是其中的瓶頸，把多模態資訊整合成低維度的價值訊號。具體而言，輸入 SP 的側角神經元會整合生態學上相關的先天價值，以在自然環境中穩健地偵測價值；這種整合可以是單模態的，例如多種標示食物的氣味，也可以是多模態的，例如標示惡劣天候的風與溫度。吸引與嫌惡這組相反的價值，進一步整合進 SP，以偵測複雜的價值。蕈狀體的習得價值同樣整合進 SP，用近期經驗更新側角的先天價值，以達成有彈性的價值偵測。無論先天或習得，吸引與嫌惡的價值分別經由興奮性與抑制性突觸整合，在單一顆 SP 神經元中形成複雜的價值訊號。有組織的突觸區隔支持樹突計算：相反價值的 SP 神經元表現出相反的突觸組織方式，顯示複雜價值的偵測倚賴樹突整合。我們的研究凸顯 SP 在多模態相反價值整合中的重要性，並提出可推廣的網路與樹突結構，供複雜價值處理之用。

---

## 科普文

想像你走進一家從沒去過的餐廳。門口飄出食物的香氣，耳朵聽見有人在吵架，眼角瞄到桌上有一碟看起來不太新鮮的沙拉，而你上禮拜才在隔壁那家吃壞肚子。你不會把這些線索一條一條分開評分，而是在一瞬間得到一個結論：進去，或者走人。**你的腦把一大堆高維度的感覺，壓成了一個一維的答案。**

果蠅也要做同一件事，而且牠的腦只有十萬顆細胞，所以這件事做在哪裡、怎麼做，有機會被完整地畫出來。這篇論文就是在畫這張圖——但它畫的方式和多數神經科學論文不一樣：**作者沒有養果蠅、沒有做實驗，全部結論都來自兩份已經公開的「接線圖」。** 這一點從頭到尾都要記住，後面會再回來談它的代價。

**果蠅的好惡分成兩套，走兩條不同的路。** 一套是天生的：腐爛水果的氣味天生吸引牠，某些細菌產生的氣味天生讓牠閃避。這一套據信由**側角（lateral horn）**負責。另一套是學來的：如果某個氣味上次伴隨著電擊，牠下次就躲開。這一套由**蕈狀體（mushroom body）**負責，也是本知識庫大部分論文的主角。兩條路最後只能有一個結果——動或不動、往左或往右——所以某個地方必須把它們合起來。**合在哪裡，是這條研究線懸了十幾年的問題。**

作者的猜測是：合在**上原腦（superior protocerebrum）**。這是腦子最上方的一塊區域，位置剛好夾在蕈狀體、側角與中央複合體（腦中央負責「往哪裡走」的構造）之間。要研究一塊腦區，作者先問一個聽起來很技術、其實很關鍵的問題：**有沒有細胞是「屬於」這塊區域的？** 他們的作法是逐顆算每個細胞有多少比例的突觸落在這塊區域裡，把超過八成五的那些挑出來，稱為 SPIN。在 hemibrain 這份半腦接線圖裡是 1,411 顆，在另一份全腦接線圖 FlyWire 裡是左右合計 2,844 顆——**後者幾乎正好是前者的兩倍，而這正是兩份資料互相驗證的方式**（一份只有半邊腦，一份兩邊都有）。

**挑出來之後，第一個發現是形狀。** 把這 1,411 顆細胞的全腦連線攤開來看，它們的輸入絕大多數來自側角，輸出絕大多數送往扇形體。而且輸入與輸出的拓樸不對稱：**很多顆側角細胞匯進同一顆 SPIN（多對一），同一顆 SPIN 再散開給很多顆扇形體細胞（一對多）。** 這個形狀有個現成的名字——機器學習裡的**自編碼器**，先把高維資料壓進一個窄腰，再展開回去。窄腰裡剩下的，就是被壓縮之後最重要的那點東西。作者認為那點東西就是「價值」：好，還是壞。

**第二個發現是化學。** 腦細胞彼此說話用的分子不只一種，而在果蠅腦裡，乙醯膽鹼大致是「催」，麩胺酸與 GABA 大致是「踩煞車」。全腦來看，乙醯膽鹼性的細胞佔多數（FlyWire 62%、hemibrain 47%——**兩份資料在這一格本身就差很多，見下**）；但在 SPIN 這一群裡比例翻了過來——麩胺酸性的接近一半。換句話說，**這塊區域裡踩煞車的細胞特別多**。作者由此推論，這裡做的計算不只是把東西加起來，也包括把東西減掉；而「減掉」正是「吸引與嫌惡互相抵消」所需要的操作。

**第三個發現最具體，也是全篇最有意思的部分：作者挑了兩顆細胞，追到它們的上游源頭。** 第一顆叫 SMP353，乙醯膽鹼性，每半腦只有一顆。往上追，它的側角輸入各自已經先做過一輪整合：有一顆側角細胞專收二十幾種「腐爛水果」相關的氣味通道，另一顆專收「酵母發酵」路徑上好幾個階段的化學物質（丙酮酸、乙偶姻、醋酸……）。**單獨看每一種分子，好壞是含糊的；合起來看，才指向「這裡有一顆長了酵母的爛水果」這個具體的東西。** 另一顆側角細胞則相反，專收危險訊號：土臭素（霉菌的味道）、2-壬酮（細菌的味道）。還有一顆更誇張，把求偶歌的聽覺訊號、看動作與看顏色的視覺訊號，以及偵測費洛蒙的嗅覺通道全都收在一起——**這三種感覺合起來只指向一件事：附近有另一隻公蠅。** 要注意的是，只有費洛蒙那一路是直接送進這顆細胞的，聽覺與視覺都還經過一兩個中繼細胞（圖 4F）；論文的正文把三者並列著寫，看起來像三種都直接進來。

這些線索最後全部匯進 SMP353 這一顆細胞，而且**帶著正負號**：代表食物的走興奮性突觸，代表細菌與同類雄蠅的走抑制性突觸。作者把這個安排類比成視覺系統裡的「感受野」——亮與暗的訊號在同一顆細胞上相減，才產生了能偵測邊緣的細胞。這裡相減的不是亮暗，是好壞。

**第四個發現回答了「誰壓得過誰」。** 一顆細胞同時收到「有食物」與「有細菌」兩個相反的訊號時，該聽誰的？作者的答案是：**看突觸長在樹突的哪一段。** 抑制性突觸如果長在靠近樹突主幹、靠近細胞輸出端的位置，它就能把下游所有興奮訊號一次「短路」掉——這叫分流抑制。他們把 SMP353 的骨架攤平成一棵樹，發現麩胺酸性（抑制）的突觸確實比乙醯膽鹼性（興奮）的更靠近主幹，而且散布在樹的各個層級上，像一排一排的閘門。**同樣的邏輯也用在先天與習得之間**：蕈狀體送來的突觸比側角送來的更靠近輸出端，所以學到的東西可以蓋過天生的反應——「這個氣味本來代表食物，但上次吃了會吐」。

第二顆細胞叫 SIP015，麩胺酸性，收的東西完全不同：風、溫度、濕度、二氧化碳、生理時鐘——**合起來是「外面天氣很差，不適合出門」。** 而它樹突上的排列和 SMP353 正好鏡像對稱。作者據此說，吸引型與嫌惡型的 SPIN 是一組對偶。

**最後一段留給最容易被誤讀的一點。** 這篇論文從頭到尾沒有量過任何一顆細胞的活動。「整合」「壓過」「閘控」「偵測到同類雄蠅」這些動詞，全部是從**接線圖加上傳遞物質的電腦預測**推出來的結構推論。連「麩胺酸在這裡是抑制性的」這一步，用的也不是量測，而是「別人做的單細胞定序顯示抑制型的麩胺酸受體比較常見」。接線圖告訴你哪兩顆細胞握了手，但握手之後發生什麼事，要另外去量。**這是一張很好的地圖，不是一份行車紀錄。**

---

## 專業文

### 一、概述

**主要問題：** 果蠅腦中，先天價值（側角）與習得價值（蕈狀體）在哪一個解剖位置合流、以什麼拓樸合流、合流之後送往何處？作者進一步問：在單一顆神經元的尺度上，相互衝突的價值如何被排序？

**重要性：** 價值處理在果蠅身上一向以單一合成化學物質為刺激來研究，而自然界的「物件」（一顆爛水果、一隻同種雄蠅、一場壞天氣）是多種感覺特徵的集合。作者主張，要解釋自然情境下的價值偵測，必須先找出跨模態、跨先天／習得兩條路的匯聚節點。

**發表當時的領域現狀（2026）：** 側角被視為先天價值中心（Jefferis et al. 2007；Dolan et al. 2019；Frechter et al. 2019；Bates et al. 2020；Schlegel et al. 2021），蕈狀體被視為習得價值中心（Heisenberg 2003；Aso et al. 2014b；Cognigni et al. 2018），中央複合體被視為依價值做目標導向動作選擇的地方（Hulse & Jayaraman 2020；Hulse et al. 2021）。三者之間的**直接**連結已被檢視過（Frechter et al. 2019；Li et al. 2020；Hulse et al. 2021；Winding et al. 2023），MBON 直接調控 LHON 的整合方式也報導過（Dolan et al. 2018）。**作者指出的空白是：三者之間有沒有一層中間神經元網路，而它在哪裡。** 在許多節肢動物身上，上原腦在解剖上正好坐落於三者之間並在演化上保守（Heinze et al. 2012；Ito et al. 2014；El Jundi et al. 2018；Hensgen et al. 2020），這是作者選定它的理由。

### 二、方法

本篇是**純連結體再分析**，沒有任何活體實驗。整條管線如下。

```mermaid
flowchart TD
    A["兩份連結體<br/>hemibrain v1.2.1（右半腦）<br/>FlyWire v783（全腦）<br/>連結門檻：兩顆細胞間 ≥2 個突觸"] --> B["定義 SP<br/>SMP ＋ SIP ＋ SLP ＋ CRE<br/>（CRE 併入的依據見補充圖 S1B、S1C）"]
    B --> C["篩出 well-traced 細胞<br/>hemibrain：總突觸數 ≥75（補充圖 S1D）<br/>FlyWire：前、後突觸位點各 >40（補充圖 S1F）"]
    C --> D["定義 SPIN<br/>突觸有 >85% 落在 SP 內<br/>hemibrain 1,411（右半腦）<br/>FlyWire 2,844（左 1,365 ＋ 右 1,479）"]
    D --> E["連結矩陣 → 階層分群<br/>Bray-Curtis 距離 ＋ Ward 連結法"]
    D --> F["UMAP 降維 ＋ HDBSCAN 分群<br/>hemibrain：neighbor 36、dim 3、mindist 0.1 → 15 群<br/>FlyWire：neighbor 32、dim 3、mindist 0.13 → 12 群"]
    D --> G["Shannon 熵 ＋ 三個虛無模型<br/>（標示線／混合／隨機重排 100 次）"]
    D --> H["三元組基序計數（dotmotif）<br/>門檻 hemibrain ≥5、FlyWire ≥2 個突觸<br/>隨機重排 100 次 → Z 分數 → NSP"]
    E --> I["挑出細胞集群 SMP34x 與 SIP01x<br/>依 NBLAST 形態相似度篩選（t 檢定）<br/>跨資料集以 JRC2018F 模板對位"]
    I --> J["次細胞拓樸<br/>骨架 → sfdp 力導向樹狀圖／階層排序樹狀圖<br/>逐突觸量到 AIS 的測地距離"]
```

**幾個參數只寫在方法節或補充圖說，值得抄出來。**

- **連結門檻一律 ≥2 個突觸**（方法 2.3），這是為了濾掉偽連結。但**基序分析另用一套門檻**：hemibrain ≥5、FlyWire ≥2。作者為這個不一致寫了一整段理由：hemibrain 是 FIB-SEM、z 方向解析度約 8 nm，FlyWire 是 ssTEM、約 40 nm；一個典型的果蠅中央腦突觸沿 z 軸跨約 200–500 nm，所以在 hemibrain 會被切成 25–60 張連續切片、在 FlyWire 只有 5–12 張，**同一個生物突觸在 FlyWire 會被標註到較少的突觸後位點**。作者另在 FlyWire 用 T ＝ 5 重跑一次（補充圖 S4），稱結論一致，但自陳輸出基序的顯著性樣貌「不如 T ＝ 2 時明顯」。
- **SPIN 的門檻是兩階段的，而第二階段是手工的。** 先以 75 個突觸切出 well-traced 細胞，但作者發現這樣切出來的突觸前位點直方圖左緣被截斷（補充圖 S1E 上圖），於是**把「同型中已有細胞被算成 SPIN、但自己突觸前位點少於 75」的細胞補回來**，讓直方圖看起來自然（S1E 下圖）。接著**人工逐顆檢視全部 SPIN，剔除已知細胞型**（LHON、下行神經元 DNp25、已知的調控神經元如 PPL107）。
- **傳遞物質是預測值，不是量測值**（方法 2.12）。主要採 hemibrain 與 FlyWire 的「top」預測（Eckstein et al. 2024）；同型細胞預測不一致時取比例較高者；**與光學顯微鏡資料衝突時以光鏡為準**。
- **「麩胺酸是抑制性的」這一步也是推論**（方法 2.13、結果 3.4）：作者用四份已發表的中央腦單細胞定序資料（Croset 2018、Davie 2018、Janssens 2022、Li 2022）算 GluClα 等四個麩胺酸受體基因的表現頻率，以 GluClα 的相對頻率當作「麩胺酸傳遞為抑制性」的機率代理。作者自陳原始資料含少量非神經元細胞（星狀膠細胞、脂肪體細胞等），「可能在某種程度上影響結果」。
- **多層相對連結強度**（方法 2.8）定義為上游矩陣（感覺神經元 → 中繼神經元）與下游矩陣（中繼神經元 → SPIN）分別按列、按行正規化後相乘。作者明寫這個量捕捉的是「經所有中繼神經元的總結構路徑強度」，**不是動態因果模型意義下的因果影響**。

### 三、結果

#### 3.1 SP 的界定與 SPIN 的規模（圖 1A–1F）

把 CRE 併進「上原腦」是本篇的第一個決定，而它會影響後面每一個數字。作者的理由有三：CRE 與上方神經氈的連結很強（補充圖 S1B）；CRE 與 SIP 分別包覆蕈狀體的水平葉與垂直葉（圖 1B）；**CRE 裡找不到內在神經元**，大多數 CRE 相關細胞其實是 CRE-SMP 或 CRE-SMP-SIP 細胞。最後一條是反過來用的——「有內在神經元」被當成一個獨立腦區的簽名，CRE 既然沒有，就不算獨立的腦區。

數字可以逐步驗算：hemibrain 右半腦有 **11,288** 個在 SP 有突觸的片段，其中 **9,384** 個是 well-traced；再以 85% 的條件切出 SPIN，最終 **1,411** 顆。FlyWire 的 **2,844** ＝右半腦 **1,479** ＋左半腦 **1,365**，而 2,844 / 1,411 ＝ **2.016**，作者說「非常接近 hemibrain 的兩倍」。

**※ 推論：SPIN 大約是 hemibrain 整份資料集的 6.3%。** 依據是 [[e-hemibrain]] 記載的約 22,500 顆（[[s-li-2020-mb-connectome]] 引 Scheffer et al. 2020），1,411 / 22,500 ＝ 6.3%。**不確定範圍：hemibrain 只含右半腦完整連結，22,500 這個分母與「右半腦的 1,411」不是同一個取樣範圍**，所以這個比例只能當量級參考。論文沒有算過這個比例。

#### 3.2 輸入從側角來、輸出往扇形體去（圖 1G–1J）

把 SPIN 的上游與下游依腦區排序（補充圖 S1I、S1J），除 SP 自己之外，**主要輸入區是側角與蕈狀體，最大輸出區是扇形體**，兩份資料集一致。細胞群層級（圖 1G–1J）同樣指向 **LHON → SPIN → FBt** 是主流方向。

**圖 1G–1J 的橫軸刻度上限（從圖判讀）：hemibrain 突觸後 8 × 10⁴、突觸前 3 × 10⁴；FlyWire 突觸後 7 × 10⁴、突觸前 4 × 10⁴。** 正文由此說「突觸後位點大約是突觸前的兩倍」。**要注意這兩個上限不是總數，而是各自最大的那一個細胞群**（突觸後是 LHON，突觸前是 FBt），所以「兩倍」是一個粗略的尺度比較，不是兩個總和相除。

#### 3.3 三個競爭模型與熵分析（圖 2A、補充圖 S3）

作者提出三個模型：**標示線**（labeled-line，每顆 SPIN 各管一條專線）、**混合**（mixed，全連接）、**整合**（integration，收斂—發散）。用 Shannon 熵逐顆檢驗，精確數字在補充圖 S3 的圖說裡（本頁取自補充資料）：

| 虛無模型 | 作法 | hemibrain | FlyWire |
|---|---|---|---|
| 標示線（H ＝ 0） | 單樣本 *t* 檢定對 0 | 輸入 *p* ＝ 0、輸出 *p* ＝ 0 | 輸入 *p* ＝ 0、輸出 *p* ＝ 0 |
| 混合（H ＝ log₂N） | 熵虧損對 0 做單樣本 *t* 檢定 | 輸入 *p* ＝ 1.96 × 10⁻²⁶⁷、輸出 *p* ＝ 6.54 × 10⁻²²⁸ | 輸入 *p* ＝ 0、輸出 *p* ＝ 1.03 × 10⁻²⁹⁴ |
| 隨機重排（100 次，保留度數序列） | *z* 檢定 | 輸入 *p* ＝ 1.77 × 10⁻⁶¹、輸出 *p* ＝ 1.41 × 10⁻³⁶ | 輸入 *p* ＝ 1.76 × 10⁻⁴³、輸出 *p* ＝ 5.98 × 10⁻³⁴ |
| 落在理論上限之下的 SPIN 比例 | — | 輸入 **97.8%**、輸出 **94.0%** | 輸入 **92.8%**、輸出 **87.7%** |

> 依補充圖 S3 的圖說（D–O 各格）逐項抄錄並對齊成表；論文沒有把四列並列。

**本庫推算（論文沒算）：最後一列的補數才是該看的地方。** Shannon 熵在數學上必定 ≤ log₂N，等號只在權重完全均勻時成立。所以「落在上限之下」的比例理應接近 100%；**FlyWire 的輸出有 12.3%、輸入有 7.2% 的 SPIN 沒有落在上限之下**，意思是這些細胞的突觸權重**恰好均勻**——也就是在「混合模型」這個判準上與虛無模型無法區分。hemibrain 對應的數字是 6.0% 與 2.2%。**整體拒絕虛無模型是成立的，但「每一顆 SPIN 都不是混合型」並不成立**，而論文的敘述（「rejecting … the mixed model」）沒有留下這個餘地。

**另一個要寫下來的事實：補充圖 S3 有兩處報告 `p = 0`。** 真正的 *P* 值不會是 0，這是浮點下溢的輸出。論文沒有改寫成「< 10⁻³⁰⁰」之類的形式。（單篇自身的報告瑕疵，不需裁決。）

#### 3.4 基序分析（圖 2B–2G）

三元組基序計數。論點分三步：標示線模型預測三元組基序**很少**，而實測很多，排除之；混合模型預測收斂與發散基序**數量大致相等**，而實測不等，排除之；整合模型預測**輸入迴路富集收斂、輸出迴路富集發散**，實測符合。**論文沒有報告任何一個基序的計數或 NSP 數值**，只有圖上的點與盒鬚圖（2026-12-10 以 `grep` 搜 `motif` 一帶的正文確認，正文與圖說都沒有數字）。

#### 3.5 傳遞物質組成（圖 2H–2L）

| 群體 | ACH | GLU | GABA | DA |
|---|---:|---:|---:|---:|
| SPIN（hemibrain） | 28% | **47%** | 9% | 16% |
| 全腦（hemibrain） | **47%** | 21% | 12% | 15% |
| SPIN（FlyWire） | 43% | **49%** | 5% | （未標示，≤3%） |
| 全腦（FlyWire） | **62%** | 18% | 14% | 4% |

> 逐格讀自圖 2H、2I 的圓餅標籤（300 dpi 放大判讀，標籤為論文自印的整數百分比）。部分圓餅另有 5HT、OCT 與 Unknown 的細片，論文未標數值（300 dpi 放大下，hemibrain 的 SPIN 那一格只看得到一條 5HT 細片，全腦那一格才同時有 5HT 與 OCT）。

論文由此得到兩句話，兩句都該驗算：

1. **「麩胺酸加 GABA 超過一半的 SPIN 是抑制性的」**——hemibrain 47 ＋ 9 ＝ **56%**，FlyWire 49 ＋ 5 ＝ **54%**。成立。
2. **「抑制性加調控性合起來佔 hemibrain SPIN 的四分之三」**——47 ＋ 9 ＋ 16 ＝ **72%**，**而且補不上去**：圖上四個標示值 28 ＋ 47 ＋ 9 ＋ 16 已經等於 100%，未標示的 5HT／OCT 細片只是四捨五入的殘量，不可能把 72% 補到 75%。⚠️ **「三分之四」與圖上數字的 72% 有約三個百分點的落差**，而論文在這一句之後接著寫「對 SP 的功能構成限制」。本庫改寫為「約七成二」。（單篇自身不一致，不需裁決。）

**本庫推算（論文沒並列）：兩份資料集在這一格差得最多。** 多巴胺性 SPIN 在 hemibrain 是 **16%**、在 FlyWire 未達標示門檻（≤3%），乙醯膽鹼性是 **28% vs 43%**。**論文在全篇反覆強調「兩份資料集結果一致」，卻沒有在任何一處討論這個組成差異**（相關段落是**原文**的 3.4 節；本頁自編的 3.x 節號與原文的 3.x 節號不是同一套，引用原文時本頁一律寫「原文 3.x 節」），而第 3.5 節「多巴胺性族群作為輸出」這條結論主要建立在 hemibrain 那一半上。

#### 3.6 細胞型的大小分布（圖 2M、2N）

圖 2M 的長條標了每一格的型數，加起來剛好等於縱軸上限：**195 ＋ 175 ＋ 94 ＋ 69 ＋ 21 ＋ 22 ＋ 3 ＋ 4 ＋ 2 ＝ 585 型**（每型 1、2、3、4、5、6、7、8、9 顆；≥10 顆那一格為 0）。**而把型數乘以每型細胞數再相加，得到 195 ＋ 350 ＋ 282 ＋ 276 ＋ 105 ＋ 132 ＋ 21 ＋ 32 ＋ 18 ＝ 1,411**，與 3.1 節的 SPIN 總數完全吻合。這是全篇最乾淨的一次可驗算——本頁把它寫出來，因為論文只給了「大多數型只有一兩顆」這句定性的話。

**衍生量（論文沒算）：平均每型 1,411 / 585 ＝ 2.41 顆。**

正文另有一句精確的話：「只有九型 SPIN 超過六顆細胞」——3 ＋ 4 ＋ 2 ＝ **9**，成立。作者說這九型中六型是抑制性、三型是多巴胺性；補充圖 S5F 的圖說寫「這些細胞型全部不是多巴胺性就是抑制性」，兩處一致。

對照組是中央複合體的柱狀神經元（圖 2N）：**113 型**（1 ＋ 9 ＋ 13 ＋ 4 ＋ 5 ＋ 3 ＋ 78），其中 **78 型**每型有 10 顆以上。**兩種分布的形狀正好相反**，這是作者「SPIN 編碼低維資訊、CX 柱狀神經元做族群編碼」這個論點的全部依據。

#### 3.7 四種拓樸，四種模型（圖 3）

| 連線 | 拓樸 | 支持哪個模型 | 圖 |
|---|---|---|---|
| LHON → SPIN | **多對一**（每顆 SPIN 收多顆專屬的 LHON；每顆 LHON 只打一個 SPIN 群） | 收斂整合 | 3C、3D |
| SPIN → FBt | **一對多**（同一顆 SPIN 散到多層 FB 的多顆 FBt） | 發散 | 3J、3K |
| MBON → SPIN | **多對多**（多數 MBON 型打多個 SPIN 群，多數 SPIN 群收多型 MBON） | 混合 | 3N、3O |
| mPN → SPIN | **一對一**（每個 OPN-SPIN 群只被一兩顆特定的 mPN 支配） | 標示線 | 補充圖 S6E |

> 圖 3C、3J、3N 只畫出**超過 50 個突觸**的連結（圖說自陳）。

同一篇裡三個互相競爭的模型同時成立，只是落在迴路的不同段——這是本篇在架構上最有價值的一句話，也是它與「找出唯一正確的模型」這類論文不同的地方。

**感覺輸入是間接的。** 直接檢查嗅覺（OPN）、機械感覺（WEDPN）、視覺（VPN）投射神經元與下行神經元：**只有 OPN 有明確的直接輸入**，而且多半是多嗅小球的 mPN 而非 uPN。把層數拉開來看，感覺輸入主要經 1–3 層中繼抵達，**峰值在 2 層**，兩份資料集一致（補充圖 S6F、S6G）。作者由此對比秀麗隱桿線蟲的連結體（多數神經元直接被感覺與運動神經元支配，Cook et al. 2019），主張 SPIN 做的是高階抽象。

#### 3.8 SMP353：輸入清單與價值的正負號（圖 4A–4I）

SMP34x 細胞集群由乙醯膽鹼性與多巴胺性神經元構成；代表細胞 **SMP353**（乙醯膽鹼性，hemibrain 右半腦 1 顆）。圖 4B 把它的全部主要連線畫成一張線路圖：

- **側角輸入（依圖 4B 的顏色分）**：乙醯膽鹼性 LHAD1b2/1b3/1b4/1b5/1b6、LHAD1k1、LHAV2e4/2h1/2i2/2i3/3e4/3e5/3i1/5a1/5a7、LHPV2h1/5a5/5d1/5d2/6a1；麩胺酸性 LHPV4b1/4b2/4b9/4g1；GABA 性 LHAV2f1/3l1/4d2/4j1。
- **蕈狀體輸入**：**MBON07（α1，麩胺酸性）與 MBON14（α3，乙醯膽鹼性）**，線寬顯示 MBON07 明顯較粗。
- **調控輸入**：**OA-VPM3**（章魚胺）與 **5-HTPMPD01**（血清素）。
- **輸出**：扇形體切向神經元 FB7I（FBl7 層）、FB6A/6D/6Q/6T/6U/6V（FBl6）、FB5AA（FBl5）；**另有兩條輸出指向多巴胺神經元 PAM11（α1）與 PPL106（α3）**。

三個單模態整合的例子（圖 4C–4E）：**LHPV6a1** 收二十幾個嗅小球，涵蓋腐爛水果（DL2d、DL2v）、水果酯類（VA3、VM2）與酵母發酵（DP1l/m、VA2）；**LHAD1b2** 偏好酵母相關，而且收的是發酵路徑上不同階段的產物（VL2p、DP1l/m、VA2 處理丙酮酸、2,3-丁二酮、乙偶姻、乙酸）；**LHPV4b2** 專收危險訊號，DA2（土臭素）與 DL5（2-壬酮）。多模態的例子（圖 4F）是 **LHPV4b9**：求偶歌偵測器 AVLP_pr36、pC2l、AVLP_pr12 ＋ 動作偵測器 T4/T5 ＋ 顏色偵測器 Tm5/Tm20 ＋ 費洛蒙嗅小球 DA1、VA1d、VA1v、DC3、DL3。

**傳遞物質與價值的對應（圖 4H、4I）**：吸引型 LHON（LHPV6a1、LHAD1b 系列）是乙醯膽鹼性，嫌惡型（LHPV4b2、LHPV4b9）是麩胺酸性；圖 4I 把全部 LHON 的 uPN 輸入依氣味類別做差，食物相關（fruity、yeasty）富集於乙醯膽鹼性側（各約 ＋13%，從圖判讀），而濕度／溫度、細菌、費洛蒙富集於麩胺酸性側（各約 −8% 到 −13%）。

#### 3.9 SMP353 的樹突排列（圖 5）

把骨架攤平成樹狀圖後逐突觸量到推定的動作電位起始處（AIS）的測地距離。四個結果：

1. **區隔化成立**：送往 FB 的突觸前位點集中在 AIS 的一側，突觸後位點在另一側（圖 5B、5C）。
2. **麩胺酸性側角突觸比乙醯膽鹼性更近端**（圖 5D–5F），而且**分布在樹狀圖各層級的主幹上、靠近分枝點**，作者稱之為「階層式分流抑制」。
3. **麩胺酸性突觸的數目遠少於乙醯膽鹼性**。作者據此推論單個麩胺酸突觸必須更強，並引 Ammer et al. 2023「GluClα 受體可比膽鹼性強十倍」支持；結構上的依據是圖 5G–5L：LHPV4b2 的一個突觸前膨大對著 SMP353 樹突上一個**棘狀突起**。
4. **MBON 突觸比 LHON 突觸更近端**（圖 5M–5S），其中一個麩胺酸性的 MBON07 突觸就長在樹突主幹上。作者由此主張習得價值可以閘控先天價值。

#### 3.10 SIP015：鏡像對稱的那一顆（圖 6）

**SIP015**（麩胺酸性，hemibrain 每半腦 4 顆、FlyWire 6 顆）。輸入組成與 SMP353 相反：抑制性 LHON 與興奮性 MBON 的比例較高。

- **LHPD2d1** 單模態整合機械感覺：單突觸來自 WEDPN3、WEDPN12，雙突觸來自 WEDPN6A、WEDPN8C（經 WEDPN3 等中繼）；這些 WEDPN 處理聲學白噪音與風向，且以抑制性為主（GABA 性 WEDPN3/6A、麩胺酸性 WEDPN12；僅 WEDPN8C 為乙醯膽鹼性）。
- **LHPD2d2** 多模態整合：冷（GABA 性 VP3）、暖／濕（乙醯膽鹼性 VP1m）、熱（乙醯膽鹼性 VP2）、晝夜節律 DN1a、嫌惡性嗅小球 VA6／DC1，以及二氧化碳的 V 嗅小球（原文寫「via LHPD2d1/LHPD2d2」，**兩型都收**）。
- **蕈狀體輸入**：乙醯膽鹼性的 MBON12（γ2α′1）、MBON13（α′2）、MBON14（α3）、MBON17（α′3m）、MBON18（α2sc）、MBON19（α2p3p）——作者註明這些屬垂直葉 V3/4 與 V2 群、與長期記憶的提取有關；麩胺酸性的 MBON01（γ5β′2a）、MBON02（β2β′2a）、MBON03（β′2mp）——水平葉 M4/6 群。
- **兩層 MBON 調控**：和 SMP353 一樣，主要的 MBON 也去打 SIP015 的上游 LHON；**但與 SMP353 不同，這裡的 MBON 同時打乙醯膽鹼性與麩胺酸性的 LHON**（圖 6G）。作者指出三條路徑（單突觸、經膽鹼性 LHON、經麩胺酸性 LHON）都來自同一批蕈狀體區室：膽鹼性的 α2、α′2、α′1 與麩胺酸性的 β′2。
- **輸出**：FBt（FBl1–FBl8 多層，圖 6B 上可讀出 FB8G、FB7K、FB6C、FB6D、FB6T、FB6V、FB5AB、FB2F）、橢球體的 **ExR3**，以及多巴胺神經元 PPL104（α′3）、PAM02（β′2a）、PAM05（β′2p）、PAM06（β′2m）、PAM10（β1）。
- **樹突排列相反**：乙醯膽鹼性 LHON 突觸比麩胺酸性更近端；LHON 突觸比 MBON 突觸更近端（圖 6K–6S）。所以 SIP015 的優先權順序是「先天壓過習得、吸引壓過嫌惡」，與 SMP353 鏡像。

#### 3.11 本庫稽核：論文沒有「限制」一節

2026-12-10 對 `.cache/wang2026b/text.txt` 搜 `limitation`、`caveat`，**正文與討論零命中**；討論只有 4.1、4.2 兩小節，之後直接進 Data availability。**本篇沒有任何自陳限制的段落。** 最接近自陳限制的三處都在別的地方：方法 2.13 的「非神經元細胞可能影響結果」、方法 2.8 的「不是因果影響」、以及補充圖 S8 的圖說（見下一節第 6 條）。

### 四、討論

作者的主張與本頁對其強弱的評價，逐條列出。

1. **「SP 是先天與習得價值的整合樞紐」——結構證據強，功能證據為零。** 多對一的匯入、一對多的發散、興奮與抑制的分工、樹突上的排列，四項互相獨立且在兩份資料集上重現，這是強的**結構**證據。但「整合」這個動詞需要量到細胞的反應才能成立，而本篇一次都沒有量。
2. **「吸引走興奮性、嫌惡走抑制性」——這是一個相關，而不是一個被驗證的對應。** 鏈條是：傳遞物質由機器預測 → 麩胺酸的抑制性由單細胞定序中 GluClα 的相對頻率推得 → 「嫌惡」由上游嗅小球的已知氣味偏好推得。三步都是推論，而且第三步的分類（哪個嗅小球算吸引、哪個算嫌惡）引的是十幾篇不同的行為論文，分類標準沒有列出。
3. ⚠️ **矛盾｜MBON-α1 與 MBON-α3 的價值正負號｜未裁決。** 本篇寫「吸引的 MBON14 是乙醯膽鹼性，而嫌惡的 MBON07 是麩胺酸性」（3.12 節），把價值的正負號從傳遞物質讀出來。**[[s-aso-2014-mbon-valence]] 用 CsChrimson 直接活化這兩型，兩型都測不到趨避**：MBON-α1（MB310C）活化後中位數約 0，MBON-α3（MB082C、MB093C）兩條品系都不顯著（見 [[e-mbon-alpha1]]、[[e-mbon-alpha3]] 的用法表）。更進一步，[[s-ichinose-2015-reward-recurrent-circuit]] 顯示 MBON-α1 是**獎賞**長期記憶形成所必需的，方向與「嫌惡」相反。**什麼條件下算解決：有來源在成蟲身上單獨活化或抑制 MBON-α1／MBON-α3 並量到明確的趨避方向，或量到這兩型對 SMP353 的實際符號（興奮或抑制）。** 已登記為 [[syn-contradictions]]。
4. **本頁稽核：本篇對 [[s-aso-2023-upwind-neurons]] 的轉述把範圍縮小了。** 本篇寫「先前研究已顯示 SMP353 驅動迎風移動（Aso et al., 2023），確認了它的正向價值角色」。而依 [[e-smp353-354]]：Aso 2023 的迎風行為是用驅動品系 SS33917／SS33918 做的，那兩條品系在 hemibrain 上對應 **11 顆細胞、5 型**（SMP353 1 顆、SMP354 3 顆、SLP400 3 顆、SLP399 2 顆、SMP348 2 顆），**該篇沒有能單獨標記 SMP353 的工具**。所以 Aso 2023 支持的是「UpWiN 這一群驅動迎風」，不是「SMP353 驅動迎風」。本篇後續的「SMP353 是吸引型 SPIN」這個身分設定，有一部分壓在這句被放大的轉述上。
5. ⚠️ **單篇自身不一致（不需裁決）：圖 7F 的通則與 3.15 節的結果相反。** 圖 7F 的圖說寫「麩胺酸性突觸傾向比乙醯膽鹼性突觸位置更近端……使嫌惡壓過吸引、習得壓過先天」，寫成一條**通則**。但 3.15 節對 SIP015 報告的是相反的排列（乙醯膽鹼性 LHON 更近端、LHON 比 MBON 更近端），而圖 7G 自己也把兩者畫成鏡像。**那條通則只在 SMP353 上成立。**
6. ⚠️ **單篇自身不一致（不需裁決）：正文把多突觸輸入寫成直接輸入，而圖 4F 自己畫出了中繼站。** 正文（原文 3.9 節）寫「LHPV4b9 receives input from highly selective pulse song detectors…」，三種模態並列、讀起來像三種都直接進 LHPV4b9。但**圖 4F 畫的是**：聽覺的 AVLP_pr12／pr36／pC2l 與視覺的 LC4／LPLC2 → **LHAD1g1 → SLP132 →** LHPV4b9；視覺的 T4/T5 與 Tm5/Tm20 → **LLPC3／LTe12 → LHPV6g1 →** LHPV4b9。**只有費洛蒙嗅小球（DA1、VA1d/v、DC3、DL3）是直接進 LHPV4b9 的**。這會改變「多模態整合發生在哪一層」——若聽覺與視覺是經過一兩個中繼站才匯進來，整合有一部分發生在 LHPV4b9 的上游，不在它身上。
7. ⚠️ **單篇自身不一致（不需裁決）：正文最倚重的那個結構，作者在補充資料裡自己說它不準。** 圖 5K、5L 的棘狀突起是「稀疏的抑制為何能有效」這個論證的唯一結構依據；而補充圖 S8 的圖說寫明，SMP353 的突觸後緻密帶有一部分**沒有被正確分段**，被切成一個獨立的小碎片（編號 637478821），「因此重建出來的棘狀突起比實際更小」。這個警告沒有出現在正文。
8. ⚠️ **單篇自身不一致（不需裁決）：圖 5 的圖說把單位寫成 mm，圖上的軸是 µm。** 圖 5C、5P–5S 的圖說**兩處**寫 "counted in mm"／"measured from synaptic sites to AIS in mm"，而面板的橫軸明寫 "Geodesic distance (µm)"，刻度到 240。圖 6J、6Q–6S 同樣是 µm。差三個數量級。
9. **本頁稽核：「significantly」用在沒有檢定的地方，至少三處。** 3.14 節兩處：「麩胺酸性突觸在數量上顯著少於（significantly fewer）乙醯膽鹼性突觸」、「個別麩胺酸突觸應該顯著更強（significantly stronger）」；**3.4 節還有一處**：「麩胺酸性與乙醯膽鹼性 SPIN 的比例分別顯著富集與顯著缺乏（significantly enriched and depleted，圖 2H、2I）」——**而這一處正是「SPIN 以抑制性為主」這個立論的出發點，兩張圓餅圖上沒有任何檢定**。2026-12-10 搜全文，本篇列出的統計檢定只有三種：熵分析的單樣本 *t* 檢定與 *z* 檢定（方法 2.7.1）、基序的 *Z* 分數（2.7.2）、NBLAST 群內／群間相似度的 *t* 檢定（2.9.1）。**突觸數目的比較沒有對應的檢定**，這裡的 significantly 是口語用法。
10. **本頁稽核：圖 4G 的圓餅與「多模態是普遍特徵」這句話方向不一致。** 3.10 節結尾寫「我們觀察到廣泛的多感覺輸入，顯示多模態整合是 SMP353 輸入的一般特徵（圖 4G）」。而圖 4G 左側的圓餅顯示，SMP353 上游 LHON 的**單突觸**感覺輸入幾乎全部是嗅覺（約 97%，從圖判讀；視覺約 2%、機械感覺不到 1%），右側的**雙突觸**圓餅嗅覺仍約七成五。**論文自己舉的多模態例子（LHPV4b9、LHPV6a1 的相鄰通道）是個案，而彙總的分布是嗅覺主導。** 圖 4G 沒有標任何數值。
11. **「收斂—發散＝自編碼器」是一個類比，不是一個被檢驗的模型。** 本篇沒有訓練任何網路、沒有做任何重建誤差或維度的量化，「低維」的全部依據是 3.6 節的細胞型大小分布。類比本身是有用的框架，但它在本篇裡不產生可否證的預測。

### 五、問題與限制

1. **沒有任何功能量測。** 行為、電生理、成像一項都沒有。價值的正負號、興奮或抑制、誰壓過誰，全部來自接線圖加預測。
2. **傳遞物質是預測值。** 採 Eckstein et al. 2024 的分類器輸出；同型細胞預測衝突時取多數。本庫對這類預測的既有討論見 [[c-neurotransmitter-prediction]]。
3. **「麩胺酸＝抑制」靠的是受體表現頻率的代理指標**，而不是在 SPIN 上量到的反應。作者自己也承認資料裡混有非神經元細胞。
4. **SPIN 的定義含兩個任意門檻與一次人工修正。** 85%、75（或 40）個突觸都沒有外部依據；「把同型的小碎片補回來」的理由是直方圖的形狀，不是獨立的證據。門檻一改，1,411 這個數字就會改，而後面每一個比例都建立在它上面。
5. **兩份資料集只在「結論方向」上一致，組成上差異明顯而論文未討論**（見 3.5 節的推算：多巴胺性 16% vs ≤3%）。
6. **hemibrain 只有右半腦，所以跨側的連結看不到。** 本庫在 [[e-hemibrain]] 已記下這個限制；本篇在 FlyWire 上用兩側做了對照（圖 1O），但 SMP353 與 SIP015 的樹突分析全部在單側做。
7. **「多對一」「一對多」是在 >50 個突觸這個顯示門檻下畫出來的**（圖 3C、3J、3N 的圖說），而連結矩陣的分析門檻是 ≥2。**同一個拓樸結論在不同門檻下穩不穩定，論文沒有測。**
8. **論文自己沒有「限制」一節**（見 3.11 節的搜尋紀錄）。
9. **本庫稽核出來、論文沒有處理的問題：SMP353 → PAM11（α1）這條直接連線，與本庫既有的三跳路徑並存，而沒有人說明兩者的關係。** 圖 4B 畫出 SMP353 直接輸出到 PAM11（α1）與 PPL106（α3）；而 [[s-yamada-2023-second-order-conditioning]] 在同一份 hemibrain 上給的主路是 **MBON-α1 →（SMP353／SMP354）→ SMP108 → 多型獎賞 DAN**（三跳）。若圖 4B 的直接連線成立，**MBON-α1 → SMP353 → PAM-α1 就是一條兩跳的迴圈**，而 [[s-ichinose-2015-reward-recurrent-circuit]] 的 α1 迴圈（PAM-α1 → KC → MBON-α1 → PAM-α1）正好需要 MBON-α1 的訊號回到 PAM-α1。**兩篇論文都沒有引用對方這一段，本庫也無法從圖 4B 的線寬判出突觸數。？待查：SMP353 → PAM11 的突觸數。** 已登記為空缺。

### 六、未來

**作者自陳的方向：** 幼蟲的匯聚神經元（Eschbach et al. 2021）與成蟲的 SPIN 在發育上是否相關；把「相反的正負號」翻轉之後，同一組輸入可以用來算「顯著性（salience）」而非價值；GluClα 媒介的乘法性去抑制是否真的在 SPIN 上發生。

**本庫關注的後續（這篇留下的開口由庫內哪幾篇接手）：** 本篇把 [[t-innate-learned-integration]] 的第一個位置從「解剖推測」推進到「逐突觸的接線圖」，但該頁列出的缺口——**成蟲的匯聚細胞沒有任何功能資料**——一項也沒有被填。最有可能接手的是 [[s-aso-2023-upwind-neurons]] 那一條線：它已經在 SMP353 所屬的 UpWiN 群上做過全細胞記錄與鈣成像，缺的只是能單獨標記 SMP353 的驅動品系。[[e-smp353-354]] 另記著一件相關的事：Aso 2023 量到的「兩型 MBON 相抵」是在整群層次得到的，而本篇預測相抵應該發生在樹突的特定位置上——**這是一個可以被現有工具檢驗的預測。**

**尚未被回答的：** SPIN 的輸出端（FBt）接到的是什麼行為？本篇把 FBt 的功能全部交給引用文獻（覓食、代謝、睡眠的情境依賴動作選擇），本庫的 [[e-fan-shaped-body]] 也沒有來源在這一段做過功能實驗。另外，「每顆 SPIN 各自整合一組專屬的 LHON」這個多對一結構，意味著 SPIN 群裡應該有幾百種不同的「價值感受野」；本篇只打開了其中兩顆。

---

## 圖

> 本篇為 CC BY 4.0，圖片可自由使用與散布，每張仍標明出處與授權。七張主圖皆由 PDF 的 300 dpi 整頁渲染裁出圖框、不裁分格。**本頁的圖檔前綴是 `wang2026b-`**（見頁首說明）。

### 圖 1：SP 內在神經元（SPIN）的定義與連結

![圖 1 SPIN 的定義與連結](../../assets/wang2026b-fig1.jpg)

<small>圖片出處：Wang, Yang, Liu et al. *Frontiers in Systems Neuroscience* 20:1822122 (2026)，Figure 1。© 2026 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13190573/)。</small>

> **原圖說（Figure 1）：** Definition and connectivity of SP intrinsic neurons (SPINs). (A) Superior protocerebrum (SP) neuropiles in the right hemisphere of *Drosophila* brain (based on hemibrain template), including superior lateral protocerebrum (SLP), superior intermediate protocerebrum (SIP), superior medial protocerebrum (SMP), and crepine (CRE), highlighted in brown and shown in anterior, dorsal, and lateral views. See Supplementary Table 1 for abbreviations. (B) SP-related neuropiles, including the mushroom body (MB), lateral horn (LH), and fan-shaped body (FB) in the fly brain (based on hemibrain template), highlighted in magenta and shown in anterior, dorsal, and lateral views. (C,D) SP-related neuron synapse location distribution in SP with binning (5% bin size) in hemibrain (C) and FlyWire (D). The horizontal axis shows the percentage of pre-synaptic sites inside SP, while the vertical axis shows the percentage of post-synaptic sites inside SP. Blue curve, y = x; orange curve, polynomial fitting curve of SP-related neuron post-synaptic site versus pre-synaptic site distributions in SP, hemibrain (C), y = 0.31x² + 0.45x + 0.08, R² = 0.67; FlyWire (D), y = 0.62x² + 0.10x + 0.10, R² = 0.63. The green squares denote SPINs. Also see Supplementary Figure 1H for synapse location distribution of all SP-related neurons without binning. (E,F) Anterior view morphology of 500 randomly selected SPINs in the right hemisphere in hemibrain (E) and FlyWire (F), randomly colored for each SPIN. (G–J) SPIN connectivity with major cell groups in MB, LH, FB, and modulatory neurons as upstream in hemibrain (G) or FlyWire (I) or downstream in hemibrain (H) or FlyWire (J), shown as the percentage of synaptic contribution for each SPIN. SPINs are clustered by connectivity. The summated synaptic counts of each major cell group with SPINs are displayed on the right of each panel (blue bars). LHON and FBt (black arrows) are the dominant upstream and downstream cell groups of SPINs. (K,L) SPIN whole-brain connectivity atlas (hemibrain) via UMAP. Each dot denotes a single SPIN. SPINs are color-coded by 15 clusters based on brain-wide connectivity (K) and connectivity preference to LH, MB, or FB (L). (M,N) SPIN whole-brain connectivity atlas (FlyWire) via UMAP. Each dot denotes a single SPIN. SPINs are color-coded by 12 clusters based on brain-wide connectivity (M) and connectivity preference to LH, MB, or FB (N). (O) Hemisphere distribution on SPIN whole-brain connectivity atlas (FlyWire). SPINs in the left or right hemisphere are colored blue and orange, respectively.

**圖說中譯：** SP 內在神經元（SPIN）的定義與連結。(A) 果蠅右半腦的上原腦（SP）神經氈（依 hemibrain 模板），包含上外側前腦（SLP）、上中間前腦（SIP）、上內側前腦（SMP）與冠狀區（CRE），以棕色標示，分別以前視、背視與側視呈現。縮寫見補充表 1。(B) 與 SP 相關的神經氈，包含蕈狀體（MB）、側角（LH）與扇形體（FB），以洋紅標示，三種視角同上。(C,D) SP 相關神經元在 SP 內的突觸位置分布（分箱大小 5%），hemibrain (C) 與 FlyWire (D)。橫軸為該細胞落在 SP 內的突觸前位點百分比，縱軸為突觸後位點百分比。藍線為 y = x；橘線為多項式擬合曲線，hemibrain (C) 為 y = 0.31x² + 0.45x + 0.08、R² = 0.67，FlyWire (D) 為 y = 0.62x² + 0.10x + 0.10、R² = 0.63。綠色方框標示 SPIN。未分箱的版本見補充圖 1H。(E,F) hemibrain (E) 與 FlyWire (F) 右半腦中隨機選取 500 顆 SPIN 的前視形態，逐顆隨機上色。(G–J) SPIN 與蕈狀體、側角、扇形體及調控神經元中各主要細胞群的連結，上游為 hemibrain (G) 或 FlyWire (I)，下游為 hemibrain (H) 或 FlyWire (J)，以每顆 SPIN 的突觸貢獻百分比呈現。SPIN 依連結分群。各主要細胞群與 SPIN 的突觸總數顯示於各面板右側（藍色長條）。LHON 與 FBt（黑色箭頭）分別是 SPIN 最主要的上游與下游細胞群。(K,L) 以 UMAP 繪製的 SPIN 全腦連結圖譜（hemibrain）。每一點為一顆 SPIN，依全腦連結分成的 15 群上色 (K)，或依對側角、蕈狀體、扇形體的連結偏好上色 (L)。(M,N) FlyWire 的對應圖譜，12 群。(O) FlyWire 的 SPIN 全腦連結圖譜上的左右半腦分布，左半腦為藍、右半腦為橘。

**解讀：**

- **這張圖真正該看的是 C 與 D 兩格的橘線，而作者只用它定義 SPIN、沒有討論它的含意。** 橘線是「突觸後比例對突觸前比例」的多項式擬合，兩格都落在藍色的 y = x **下方**（hemibrain 的二次項 0.31、一次項 0.45；FlyWire 的二次項 0.62、一次項 0.10）。落在下方的意思是：**在 SP 裡有分枝的細胞，突觸前位點的比例高於突觸後位點的比例**——它們把輸出放在 SP 裡，把輸入放在 SP 外。正文確實由此推出「SP 收到的輸入多於它送出的輸出」這個「資訊整合」的假設，但沒有把 R² ＝ 0.67 與 0.63 的離散程度放進來談：**三分之一的變異沒有被這條曲線解釋**，而定義 SPIN 的 85% 門檻切的正是右上角那一小塊，曲線擬合得好不好其實不影響門檻。
- **E 與 F 兩格各畫 500 顆，不是全部。** 圖說寫明是「隨機選取 500 顆」，hemibrain 的全部是 1,411 顆、FlyWire 是 2,844 顆。兩格的視覺密度因此不能用來比較兩份資料集的細胞數。
- **G–J 四格的縱軸是七個細胞群，而「Mod」那一列幾乎看不到。** 調控神經元在熱圖上的連結百分比接近空白，但在右側的突觸總數長條上仍有可見的長度（尤其是 H 與 J 兩格）。**這是熱圖與長條圖量的不是同一件事**：熱圖是「對每一顆 SPIN 而言的百分比」，長條是「加總的突觸數」。一個分散在很多顆 SPIN 上的細胞群，會在熱圖上淡、在長條上長。
- **視覺陷阱：K–N 四格的 UMAP 看起來像「五個分開的臂」，但那是降維後的形狀。** 作者自己在 3.2 節把它描述成 pentagram-shaped（五角星形），並用「UMAP 上的鄰近反映高維空間的相似」來論證 FB 是樞紐（因為 FB 相關的 SPIN 落在中間）。補充圖 S2 用四種 n_neighbors × 四種 min_dist 檢查過骨架穩定，這一點做得比多數連結體論文謹慎；但**「位在中間」在 UMAP 上不是一個有量化定義的性質**，它只能當線索。
- **O 格是本圖最實用的一格，而正文只用了一句。** 左右半腦的 SPIN 在 UMAP 上互相交錯而不是分成兩團，意思是同一型 SPIN 的左右兩顆連結樣貌相似。**這是 FlyWire 能做而 hemibrain 做不到的唯一一項內部驗證**（hemibrain 只有右半腦），本庫把它記下來，因為 [[e-hemibrain]] 的限制討論正需要這類對照。

### 圖 2：SPIN 的迴路基序、傳遞物質與細胞型

![圖 2 SPIN 的迴路基序、傳遞物質與細胞型](../../assets/wang2026b-fig2.jpg)

<small>圖片出處：Wang, Yang, Liu et al. *Frontiers in Systems Neuroscience* 20:1822122 (2026)，Figure 2。© 2026 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13190573/)。</small>

> **原圖說（Figure 2）：** Circuit motif, neurotransmitter, and cell type analysis of SPINs. (A) Hypothesized SPIN circuit models, including labeled-line model (left), mixed model (middle), and convergence-divergence integration model (right). (B) Divergence and convergence triplet motifs in SPIN input circuits. (C,D) Triplet motif analysis of SPIN input circuits in hemibrain (C) and FlyWire (D). The left and right panels show the counts and network significance profiles (NSP) of triplet motifs in SPIN input circuits. Orange dots in the left panels denote the counts of each triplet motif in SPIN input circuits, while the blue box plots show the count distribution of 100 times of random reshuffling (boxes look like bars, same as follows). See Methods for details of the analysis. (E) Divergence and convergence triplet motifs in SPIN output circuits. (F,G) Triplet motif analysis of SPIN output circuits in hemibrain (F) and FlyWire (G). Left and right panels show the counts and network significance profiles (NSP) of triplet motifs in SPIN output circuits. (H,I) Neurotransmitter distribution of SPINs (left) and whole brain neurons (right) in hemibrain (H) and FlyWire (I). (J,K) SPIN neurotransmitter distribution on whole-brain connectivity atlas in hemibrain (J) and FlyWire (K), color-coded by neurotransmitters. Also see distributions of each transmitter in Supplementary Figure 5. (L) Glutamate receptor subtypes in *Drosophila* central brain, based on single-cell sequencing datasets [1 from Davie et al. (2018); 2 from Janssens et al. (2022); 3 from Croset et al. (2018); 4 from Li et al. (2022)]. Most of the glutamate receptors are the inhibitory GluClα. (M,N) Histogram and cumulative distribution (orange curve) of the numbers of cells in each cell type of all SPIN (M) and central complex (N) cell types in hemibrain. The numbers of cells in each type are labeled on top of each bar. (O) Working model of SPIN circuit architecture mediating MB-modulated LH to FB network.

**圖說中譯：** SPIN 的迴路基序、傳遞物質與細胞型分析。(A) 假設的三種 SPIN 迴路模型：標示線模型（左）、混合模型（中）、收斂—發散整合模型（右）。(B) SPIN 輸入迴路中的發散與收斂三元組基序。(C,D) hemibrain (C) 與 FlyWire (D) 中 SPIN 輸入迴路的三元組基序分析。左右面板分別為基序計數與網路顯著性剖面（NSP）。左面板的橘點為實際計數，藍色盒鬚圖為 100 次隨機重排的計數分布（盒鬚看起來像長條，以下同）。分析細節見方法。(E) SPIN 輸出迴路中的發散與收斂三元組基序。(F,G) hemibrain (F) 與 FlyWire (G) 中 SPIN 輸出迴路的對應分析。(H,I) hemibrain (H) 與 FlyWire (I) 中 SPIN（左）與全腦神經元（右）的傳遞物質分布。(J,K) hemibrain (J) 與 FlyWire (K) 全腦連結圖譜上的 SPIN 傳遞物質分布，依傳遞物質上色。各傳遞物質的個別分布見補充圖 5。(L) 果蠅中央腦的麩胺酸受體次型，依單細胞定序資料集〔1 為 Davie et al. (2018)、2 為 Janssens et al. (2022)、3 為 Croset et al. (2018)、4 為 Li et al. (2022)〕。多數麩胺酸受體是抑制性的 GluClα。(M,N) hemibrain 中全部 SPIN (M) 與中央複合體 (N) 細胞型之每型細胞數的直方圖與累積分布（橘線）。各型的細胞數標在長條上方。(O) SPIN 迴路架構的工作模型：蕈狀體調控的「側角 → 扇形體」網路。

**解讀：**

- **M 格是全篇唯一可以被完整驗算的一張圖，而論文只用一句定性的話帶過。** 把標在長條上的型數相加得 585（＝縱軸上限），把型數乘以每型細胞數再相加得 **1,411**，與 3.1 節的 SPIN 總數完全吻合。本庫因此可以直接寫出論文沒給的平均值：**每型 2.41 顆**。
- **M 與 N 兩格的縱軸刻度不同（585 對 113），而兩格並排的用意是比較形狀。** 直接目視會低估 N 格右端那根 78 的份量：**中央複合體的 113 型裡有 78 型（69%）每型 10 顆以上，而 SPIN 的 585 型裡一型都沒有。** 這個對比成立，但**要注意兩者的「型」不是同一套標準產生的**——SPIN 的型是本篇自己從連結體的細胞型標註挑出來再人工修正的，CX 柱狀神經元的型沿用 Hulse et al. 2021。
- **H 與 I 兩格放在一起，暴露了論文沒有討論的資料集差異。** 多巴胺性 SPIN 在 hemibrain 是 **16%**，在 FlyWire 沒有大到足以被標數值（餘下未標示的三種加起來約 3%）；乙醯膽鹼性是 **28% vs 43%**。而**原文** 3.4 節「多巴胺性族群作為輸出、類似哺乳類多巴胺迴路」這條結論，在 FlyWire 這一半上幾乎沒有基礎。
- **對過度解讀踩煞車：L 格證明的是「果蠅中央腦的麩胺酸受體以 GluClα 為主」，不是「SPIN 的麩胺酸突觸是抑制性的」。** 四份定序資料都是整個中央腦的，不是 SPIN 的；而且判準是「表現該基因的細胞比例」，不是受體蛋白在突觸上的數量。從這一格到「超過一半的 SPIN 是抑制性」中間跳了兩步。
- **C、D、F、G 四格各有一個左面板與一個右面板，而圖說自己提醒「盒鬚看起來像長條」。** 這是一個誠實的提醒：隨機重排 100 次得到的分布極窄，所以盒鬚被壓成一條線，視覺上與實測的橘點差距巨大。**但四格都沒有標數據標籤**（左面板有 `Count_motif(log₁₀)` 軸、刻度 5 與 6；右面板有 0–1 的 NSP 軸，所以能從軸上粗估，卻讀不出確切值），讀者無法精確知道「收斂多於發散」多了多少。

### 圖 3：SPIN 的輸入與輸出迴路

![圖 3 SPIN 的輸入與輸出迴路](../../assets/wang2026b-fig3.jpg)

<small>圖片出處：Wang, Yang, Liu et al. *Frontiers in Systems Neuroscience* 20:1822122 (2026)，Figure 3。© 2026 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13190573/)。</small>

> **原圖說（Figure 3，摘錄）：** SP intrinsic neurons (SPIN) input and output circuits. (A) SPIN connectivity strengths with LHON as upstream (upper) or LHCENT as downstream (lower) in hemibrain (left) and FlyWire (right), shown on SPIN whole-brain connectivity atlas. … (C) Many-to-one connectivity from LHONs to LH-related SPINs in hemibrain. SPINs are clustered and color-coded by connectivity (see Methods). Connections exceeding 50 synapses are shown. (D) Schematic of the convergent (fan-in) architecture of LHON-SPIN circuits. Multiple LHONs converge onto a single SPIN, which then projects to FBt neurons directly or indirectly via intermediate SPINs. (E) Schematic of disynaptic (upper) and trisynaptic (lower) sensory input network of SPIN. (F) SPIN sensory modality preferences on whole-brain connectivity atlas … (G) Brain-wide sensory modality preferences of disynaptic (upper) and trisynaptic (lower) multimodal SPIN input circuits in FlyWire. … (J) One-to-many connectivity from FB-related SPINs to FBt neurons in hemibrain. … Connections exceeding 50 synapses are shown. (K) Schematic of the divergent (fan-out) architecture of SPIN-FBt circuits. … (N) Many-to-many connectivity from MBONs to MB-related SPINs in hemibrain. … Connections exceeding 50 synapses are shown. (O) Schematic of the many-to-many architecture of MBON-SPIN circuits. Multiple MBON types project to multiple SPIN clusters. (P) Summary of SPIN circuit motifs, including labeled-line mPN-SPIN circuit, mixed MBON-SPIN circuit, and convergence-divergence integration LHON-SPIN-FBt circuit. (Q) LHON/MBON-SPIN-FBt convergence-divergence multimodal integration circuit.

**圖說中譯（摘錄）：** SP 內在神經元的輸入與輸出迴路。(A) 以 LHON 為上游（上）或 LHCENT 為下游（下）時，SPIN 的連結強度，顯示在 SPIN 全腦連結圖譜上；hemibrain（左）與 FlyWire（右）。(C) hemibrain 中 LHON 到側角相關 SPIN 的多對一連結。SPIN 依連結分群上色。**只顯示超過 50 個突觸的連結。** (D) LHON-SPIN 迴路之收斂（扇入）架構示意：多顆 LHON 匯聚到單一顆 SPIN，該 SPIN 再直接或經中繼 SPIN 投射到 FBt。(E) SPIN 的雙突觸（上）與三突觸（下）感覺輸入網路示意。(F) 全腦連結圖譜上的 SPIN 感覺模態偏好。(G) FlyWire 中雙突觸（上）與三突觸（下）多模態 SPIN 輸入迴路的全腦感覺模態偏好。(J) hemibrain 中扇形體相關 SPIN 到 FBt 的一對多連結，**只顯示超過 50 個突觸的連結**。(K) SPIN-FBt 迴路之發散（扇出）架構示意。(N) hemibrain 中 MBON 到蕈狀體相關 SPIN 的多對多連結，**只顯示超過 50 個突觸的連結**。(O) MBON-SPIN 迴路之多對多架構示意。(P) SPIN 迴路基序總結：標示線型的 mPN-SPIN 迴路、混合型的 MBON-SPIN 迴路、收斂—發散整合型的 LHON-SPIN-FBt 迴路。(Q) LHON/MBON-SPIN-FBt 收斂—發散多模態整合迴路。

**解讀：**

- **P 格是全篇的論點濃縮，而它把三個互相競爭的模型同時留下來。** 這一點很容易被讀成「論文最後選了收斂—發散模型」，但 P 格畫的是三種拓樸各自佔據迴路的一段：嗅覺的 mPN 走標示線、蕈狀體的 MBON 走混合、側角到扇形體那一條主幹走收斂—發散。**同一個網路在不同的輸入端用不同的接線規則**，這是本篇與一般「模型二選一」論文最不一樣的地方。
- **C、J、N 三格的 >50 突觸顯示門檻會放大拓樸的乾淨程度。** 分析門檻是 ≥2 個突觸，而畫圖只畫 >50。**被濾掉的那些弱連結正好是「多對多」與「多對一」的差別所在**——如果把弱連結也畫進來，C 格的「每顆 LHON 只打一個 SPIN 群」會變得模糊。論文沒有在其他門檻下重畫。
- **視覺陷阱：A、H、L 三組熱圖式的 UMAP 用「點的深淺」表示連結強度，而三組的色階上限不同。** A 組的箭頭指的是「主要的側角相關 SPIN 族群」，但深淺要對照各自的圖例看，不能跨格比。
- **G 格是本圖資訊量最高的一格，而正文只用了一句「來自幾乎每一個腦區」。** 它把全腦各區依「單突觸來自視覺、嗅覺、上行神經元的突觸前位點百分比」上色，再分成前、中、後三層。**它實際顯示的是：視覺（藍）佔據整個視葉與腦的外側，嗅覺（綠）集中在中央**——也就是 SPIN 的雙／三突觸輸入覆蓋範圍大，但覆蓋到的腦區本身的模態分布並不均勻。「多模態」與「每個模態等量」是兩回事。
- **與圖 4G 一起看才看得出矛盾。** G 格給的印象是感覺來源遍布全腦，而圖 4G 的圓餅顯示 SMP353 上游 LHON 的單突觸感覺輸入約 97% 是嗅覺。兩張圖的統計對象不同（G 是全體 SPIN 的多層輸入、4G 是一顆 SPIN 的上游 LHON），**但論文把兩者都當成「多模態」的證據，沒有區分。**

### 圖 4：SMP353 的收斂—發散迴路

![圖 4 SMP353 的收斂—發散迴路](../../assets/wang2026b-fig4.jpg)

<small>圖片出處：Wang, Yang, Liu et al. *Frontiers in Systems Neuroscience* 20:1822122 (2026)，Figure 4。© 2026 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13190573/)。</small>

> **原圖說（Figure 4，摘錄）：** Convergence-divergence SMP353 circuit for complex valence processing. (A,B) Connectivity of SMP34x ensemble (A) and the representative SMP353 neuron (B) with major cell groups, including LHON, MBON, FBt, DAN, and other modulatory neurons. Line width denotes connection strengths in terms of synapse count. Line and text colors denote neurotransmitter types, where red is cholinergic, green glutamatergic, blue GABAergic, purple dopaminergic, orange octopaminergic, and cyan serotonergic. (C–E) Unimodal integration of chemosensory inputs from uPNs into prominent SMP353 input LHONs, including cholinergic LHPV6a1 (C) and LHAD1b2 (D) processing fruit- and yeast-related attractive cues, and glutamatergic LHPV4b2 (E) processing toxic bacteria related aversive cues. … (F) Multimodal valence integration into LHPV4b9. LHPV4b9 integrates pulse song auditory features, pheromone olfactory features, as well as color, motion, and loom visual features to signal conspecific males. … (G) Modality distributions of monosynaptic (left) and disynaptic (right) sensory inputs to SMP353 upstream LHONs. (H) Monosynaptic connections between uPNs and prominent SMP353 input LHONs in hemibrain … revealing food-related attractive valences (green box) in cholinergic LHONs and bacteria and conspecific related aversive valences (red and purple boxes) in glutamatergic LHONs. … (I) Differences of uPN inputs between all cholinergic and glutamatergic SMP353 input LHONs in hemibrain. … (J) Schematic for SPIN attractive and aversive valence integration, in analogy to integrating ON and OFF features into the receptive field in the visual circuits. … (K) SMP353 and its major input LHONs (LHAD1b series) and MBON (MBON07) processes converge together, forming a corridor (black dashed box). … (L) Connectivity matrix from MBONs to SMP353 input LHONs in hemibrain. … (M) The MB-modulated LHON-SMP353-FBt circuit schematic, including attractive aversive innate and learned valence integration and two-layer MBON modulation.

**圖說中譯（摘錄）：** 用於複雜價值處理的 SMP353 收斂—發散迴路。(A,B) SMP34x 細胞集群 (A) 與代表性的 SMP353 神經元 (B) 與各主要細胞群（LHON、MBON、FBt、DAN 與其他調控神經元）的連結。線寬代表以突觸數計的連結強度。線與文字的顏色代表傳遞物質：紅為乙醯膽鹼、綠為麩胺酸、藍為 GABA、紫為多巴胺、橘為章魚胺、青為血清素。(C–E) 來自 uPN 的化學感覺輸入單模態整合進主要的 SMP353 輸入 LHON：乙醯膽鹼性的 LHPV6a1 (C) 與 LHAD1b2 (D) 處理水果與酵母相關的吸引線索，麩胺酸性的 LHPV4b2 (E) 處理有毒細菌相關的嫌惡線索。(F) LHPV4b9 的多模態價值整合：它整合脈衝歌的聽覺特徵、費洛蒙的嗅覺特徵，以及顏色、動作與逼近的視覺特徵，用以標示同種雄蠅。(G) SMP353 上游 LHON 的單突觸（左）與雙突觸（右）感覺輸入之模態分布。(H) hemibrain 中 uPN 與主要 SMP353 輸入 LHON 之間的單突觸連結……顯示乙醯膽鹼性 LHON 帶有食物相關的吸引價值（綠框），而麩胺酸性 LHON 帶有細菌與同種相關的嫌惡價值（紅框與紫框）。(I) hemibrain 中全部乙醯膽鹼性與麩胺酸性 SMP353 輸入 LHON 之間的 uPN 輸入差異。(J) SPIN 吸引與嫌惡價值整合示意，類比於視覺迴路中 ON 與 OFF 特徵整合成感受野。(K) SMP353 與其主要輸入 LHON（LHAD1b 系列）及 MBON（MBON07）的分枝匯聚在一起，形成一條走廊（黑色虛線框）。(L) hemibrain 中 MBON 到 SMP353 輸入 LHON 的連結矩陣。(M) 蕈狀體調控的 LHON-SMP353-FBt 迴路示意，含吸引／嫌惡與先天／習得價值的整合，以及兩層 MBON 調控。

**解讀：**

- **B 格裡有一條本庫從沒記過的連線：SMP353 → PAM11（α1）與 → PPL106（α3）。** 本庫既有的路徑來自 [[s-yamada-2023-second-order-conditioning]]，是 **MBON-α1 → SMP353／SMP354 → SMP108 → 獎賞 DAN**，三跳。B 格畫的是 SMP353 直接接到 α1 的多巴胺神經元，兩跳。**兩篇用的是同一份 hemibrain，而互不引用。** 線寬只能判出它落在圖例的某一段，無法給出突觸數：`？待查`。這條連線若成立，就與 [[s-ichinose-2015-reward-recurrent-circuit]] 的 α1 迴圈接上了。
- **B 格的 MBON07 線比 MBON14 粗，而本庫既有的數字方向相同。** 依 [[e-smp353-354]]（引 Aso 2023 圖 3C）：MBON-α1 → SMP353 共 **67** 個突觸、MBON-α3 → SMP353 共 **9** 個。B 格的綠線（MBON07）確實明顯粗於紅線（MBON14）。**但兩者的絕對值對不對得上無法判定**——圖例的最細一級是 [5, 50)，而 67 落在 [50, 100)，綠線看起來更接近 [100, 150)。`？待查`。
- **C、D、E 三格的格式是本篇最好的發明：四層的「物件 → 特徵 → uPN 通道 → LHON 價值」。** 它把「單一分子的價值是含糊的、一組相關分子才指向一個物件」這件事畫成了可檢查的形式。**D 格最值得看**：VL2p、DP1l/m、VA2 這三個嗅小球處理的丙酮酸、2,3-丁二酮、乙偶姻、乙酸，是酵母酒精發酵路徑上**不同階段**的產物；作者的論點是，整合這幾個階段才能在發酵進行到任何時點都認出「長了酵母的爛水果」。**這是一個關於不變性（invariance）的論證，不是關於強度的論證。**
- **本庫稽核：C 格的「二十幾個嗅小球」在圖上只畫了四條。** 正文寫 LHPV6a1 整合「超過二十個嗅小球」的 uPN 輸入，而 C 格的 uPN 欄只有四個方塊：VM2、VA3、VA2、DP1l/m（DP1l/m 若當成兩個嗅小球算則為五個；2026-12-10 放大重數）。圖說沒有說明挑選標準。**「圖上只有五個」不等於「論文只有五個」**——完整清單應在未編號的分析裡，本庫無法從圖上重建。
- **視覺陷阱：H 格的四列不是四顆細胞。** 列標籤是 LHPV6a1 (ACH)、LHAD1b (ACH)、LHPV4b2 (GLU)、LHPV4b9 (GLU)，其中 **LHAD1b 是一個系列而不是一型**（B 格列出 LHAD1b2 到 LHAD1b6 共五型）。綠框橫跨前兩列（乙醯膽鹼性）、紅框在第三列、紫框在第四列。
- **對過度解讀踩煞車：G 格的兩個圓餅沒有數值，而它們與正文的方向不一致。** 從圖判讀，左（單突觸）約 97% 嗅覺、約 2% 視覺、不到 1% 機械感覺；右（雙突觸）約 75% 嗅覺、約 20% 視覺、約 5% 機械感覺。**正文在這一段的結論是「多模態整合是 SMP353 輸入的一般特徵」**，而這張彙總圖顯示的是嗅覺主導。F 格那顆三模態的 LHPV4b9 是個案，不是通例。
- **K 格是全篇唯一一張真正的解剖圖，而它只能證明「靠在一起」。** 它顯示 LHAD1b 系列（黃）、MBON07（綠）與 SMP353（藍）的分枝在 SIP–SLP 形成一條內外向的走廊。**這和 [[s-aso-2014-mbon-valence]] 當年用光學顯微鏡看到的「緊貼」是同一種證據，只是解析度高得多**；真正把它推進一步的是圖 5 的逐突觸測地距離，不是這一格。

### 圖 5：SMP353 的突觸組織

![圖 5 SMP353 的突觸組織](../../assets/wang2026b-fig5.jpg)

<small>圖片出處：Wang, Yang, Liu et al. *Frontiers in Systems Neuroscience* 20:1822122 (2026)，Figure 5。© 2026 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13190573/)。</small>

> **原圖說（Figure 5，摘錄）：** SMP353 synaptic organization. (A,B) Synaptic distribution of SMP353 in 3D anatomical (A) and 2D topological (B) views. Anatomical morphology shown in anterior view (A) is transformed into a force-directed dendrogram (B) via the scalable force-directed placement algorithm (see Methods). Pre- and post-synaptic sites are colored orange and blue, respectively. The putative axon initial segment (AIS) is shown in purple. (C) Geodesic distance distribution of all SMP353 pre- (orange) and post- (blue) synaptic sites from AIS, counted in mm. (D) Distribution of LHON synaptic inputs shown on SMP353 force-directed dendrogram. … (E,F) SMP353 local branch cholinergic and glutamatergic synapse distribution. … Post-synaptic sites from glutamatergic LHONs (green arrows) are located on the trunks of the dendrogram. … (G,H) A single glutamatergic synapse from LHPV4b2 to SMP353 located near the root of the local branch in panel (E), shown on ranked dendrogram (G), and on EM image (H). Scale bar: 600 nm. (I–L) 3D reconstruction of the single glutamatergic synapse in panels (G,H) … post-synaptic structure highlighting spine-like protrusion (L). Scale bar in panel (K): 1000 nm. (M–O) Organized synaptic distribution of LHON and MBON inputs to SMP353 and FBt outputs … MBON synapses are distributed more proximally than LHON synapses on a representative local branch … especially glutamatergic synapses from MBON07 (O). (P–S) SMP353 geodesic distance distribution of LHON (P) and MBON (Q) inputs and FBt (R) outputs, measured from synaptic sites to AIS in mm. Overlaid distributions (S) of MBONs and LHONs show that MBON input synapses are located more proximally than LHON synapses. Arrows highlight peaks of MBON and LHON distributions.

**圖說中譯（摘錄）：** SMP353 的突觸組織。(A,B) SMP353 突觸分布的 3D 解剖視圖 (A) 與 2D 拓樸視圖 (B)。(A) 的前視形態以可擴展力導向配置演算法轉成力導向樹狀圖 (B)。突觸前與突觸後位點分別為橘色與藍色，推定的軸突起始段（AIS）為紫色。(C) 全部 SMP353 突觸前（橘）與突觸後（藍）位點到 AIS 的測地距離分布，**以 mm 計**。(D) LHON 突觸輸入在力導向樹狀圖上的分布。(E,F) SMP353 局部分枝上乙醯膽鹼性與麩胺酸性突觸的分布。來自麩胺酸性 LHON 的突觸後位點（綠箭頭）位在樹狀圖的主幹上。(G,H) 來自 LHPV4b2 的單一麩胺酸性突觸，位在 (E) 中局部分枝的根部附近，顯示於排序樹狀圖 (G) 與電顯影像 (H)。比例尺 600 nm。(I–L) 該突觸的 3D 重建，(L) 標出棘狀突起。(K) 的比例尺 1000 nm。(M–O) LHON 與 MBON 輸入及 FBt 輸出的有組織突觸分布……在代表性的局部分枝上，MBON 突觸比 LHON 突觸分布得更近端，尤以來自 MBON07 的麩胺酸性突觸為然 (O)。(P–S) SMP353 上 LHON (P) 與 MBON (Q) 輸入、FBt (R) 輸出的測地距離分布，**由突觸位點量到 AIS，以 mm 計**。(S) 疊合 MBON 與 LHON 的分布，顯示 MBON 的輸入突觸位置比 LHON 更近端。箭頭標出兩者分布的峰值。

**解讀：**

- ⚠️ **圖說的單位與圖上的軸差三個數量級。** 圖說**兩處**寫 "counted in mm"／"in mm"（2026-12-10 逐處數過；另以 PDF 原版渲染確認不是 `pdftotext` 的抽字事故），而 C、P、Q、R、S 各格的橫軸都明寫 "Geodesic distance (µm)"，刻度到 240。以果蠅腦的尺度判斷，µm 才是對的（整個中央腦不到 1 mm）。**單篇自身不一致，不需裁決。**
- **C 格值得停下來看，因為它不支持正文說的「清楚的空間區隔」那麼強。** 橘色（突觸前）有**兩群**：一群密集而高，在約 15–72 µm（峰約 2.9%）；**另一群低而寬，從約 95 µm 一路延伸到約 200 µm，與藍色（突觸後）的主分布（約 90–150 µm）完全交疊**，並在約 158 µm 有一根明顯的高柱（2026-12-10 放大重讀；本頁原寫「150–210 µm」，起點偏右了約 55 µm）。**正文只描述了前一個。** 要注意的是，測地距離是純量、不帶方向，所以這張圖本身分不出「AIS 的哪一側」——※ 推論：第二個橘色峰是長在樹突側的突觸前位點。**依據**：B 格的樹狀圖上橘色確實散布在藍色區域內；**不確定範圍**：也可能是軸突側有一段分枝的測地距離恰好落在同一區間，單憑 C 格無法排除。無論哪一種，「清楚區隔」要打折。
- **E、F 兩格是「階層式分流抑制」的全部證據，而它只畫了一條局部分枝。** 綠箭頭標出麩胺酸性突觸落在主幹上，F 格再把同一批點換算成「到局部分枝根部的測地距離」。**圖說自陳 F 格的綠箭頭與 E 格「一對一對應」**，所以兩格是同一組資料的兩種畫法，不是兩次獨立觀察。
- **G–L 五格把論證壓在**一個**突觸上，而補充資料說這個突觸的重建不準。** 正文的邏輯是「麩胺酸突觸少，所以每個必須強，而棘狀突起提供了結構依據」。補充圖 S8 的圖說寫明，SMP353 的突觸後緻密帶有一部分沒被正確分段（被切成編號 637478821 的小碎片），「因此重建出來的棘狀突起比實際更小」。**這句警告沒有進正文**，而棘狀突起的大小正是這個論證的全部內容。
- **S 格的兩個箭頭是整篇「習得壓過先天」的量化核心，而兩個峰靠得很近。** 從圖判讀，兩個峰都落在約 **95–110 µm** 之間，MBON（粉）的峰在左、LHON（藍）的峰在右，相距大約 5–10 µm，兩個分布大幅重疊。**這個距離本庫判讀過兩次，分別得到約 98 µm 與約 104 µm，所以單一數值的誤差至少 ±5 µm**，本頁不給精確值。**論文沒有報告任何統計檢定、也沒有報告兩個分布的中位數或四分位距**；結論完全由「峰的位置」決定。與圖 6S 對照時要用同樣的眼光。
- **本庫推算（論文沒並列）：P、Q、R 三格的縱軸都是「百分比」，所以三者的高低不反映突觸的絕對數量。** MBON 輸入的總數遠少於 LHON 輸入（B 格的線寬即可看出），而 Q 格經過正規化後看起來與 P 格一樣高。**正規化讓分布的形狀可以比較，但也讓「MBON 只佔一小部分輸入」這件事在圖上消失了。**

### 圖 6：SIP015 的收斂—發散迴路與突觸組織

![圖 6 SIP015 的收斂—發散迴路與突觸組織](../../assets/wang2026b-fig6.jpg)

<small>圖片出處：Wang, Yang, Liu et al. *Frontiers in Systems Neuroscience* 20:1822122 (2026)，Figure 6。© 2026 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13190573/)。</small>

> **原圖說（Figure 6，摘錄）：** Convergence-divergence circuit and synaptic organization in SIP015 for complex valence processing. (A,B) Connectivity of SIP01x ensemble (A) and the representative SIP015 neuron type (B) with major cell groups … (C) Multimodal valence integration into LHPD2d1 and LHPD2d2, two primary glutamatergic LHON inputs of SIP015. LHPD2d1 broadly integrates mechanosensory inputs via a hierarchical convergent circuit. LHPD2d2 integrates thermal, hygral, olfactory, and circadian multimodal inputs. … (D) Modality distributions of monosynaptic (upper) and disynaptic (lower) sensory inputs to SIP015 upstream LHONs. (E) Monosynaptic connections between uPNs and prominent SIP015 input LHONs … (F) Differences of uPN inputs between all cholinergic and glutamatergic SIP015 input LHONs. … (G) Connectivity matrix from MBONs to SIP015 input LHONs. … (H,I) Synaptic distribution of a representative SIP015 neuron in 3D anatomical (H) and 2D topological (I) views. … (L,M) SIP015 local branch cholinergic and glutamatergic synapse distribution. … Post-synaptic sites from cholinergic LHONs (pink arrows) are located more proximally on the trunks of the dendrogram. … See Figures 5E,F for comparison. (N–P) Organized synaptic distribution of LHON and MBON inputs to SIP015. … LHON synapses are distributed more proximally than MBON synapses … especially glutamatergic synapses from LHPD2d1 versus cholinergic synapses from MBON12. See Figures 5M,N for comparison. (Q–S) SIP015 geodesic distance distribution of LHON (Q) and MBON (R) inputs … Overlaid distributions (S) of MBONs and LHONs show that LHON input synapses are located more proximally than MBON synapses.

**圖說中譯（摘錄）：** 用於複雜價值處理的 SIP015 收斂—發散迴路與突觸組織。(A,B) SIP01x 細胞集群 (A) 與代表性的 SIP015 細胞型 (B) 與各主要細胞群的連結。(C) 兩個主要的麩胺酸性 SIP015 輸入 LHON——LHPD2d1 與 LHPD2d2——的多模態價值整合。LHPD2d1 經階層式收斂迴路廣泛整合機械感覺輸入；LHPD2d2 整合溫度、濕度、嗅覺與晝夜節律的多模態輸入。(D) SIP015 上游 LHON 的單突觸（上）與雙突觸（下）感覺輸入之模態分布。(E) uPN 與主要 SIP015 輸入 LHON 之間的單突觸連結。(F) 全部乙醯膽鹼性與麩胺酸性 SIP015 輸入 LHON 之間的 uPN 輸入差異。(G) MBON 到 SIP015 輸入 LHON 的連結矩陣。(H,I) 代表性 SIP015 神經元突觸分布的 3D 解剖視圖 (H) 與 2D 拓樸視圖 (I)。(L,M) SIP015 局部分枝上乙醯膽鹼性與麩胺酸性突觸的分布。來自乙醯膽鹼性 LHON 的突觸後位點（粉紅箭頭）在樹狀圖主幹上的位置**更近端**。與圖 5E、5F 對照。(N–P) LHON 與 MBON 輸入的有組織突觸分布。LHON 突觸比 MBON 突觸分布得**更近端**，尤以來自 LHPD2d1 的麩胺酸性突觸對來自 MBON12 的乙醯膽鹼性突觸為然。與圖 5M、5N 對照。(Q–S) SIP015 上 LHON (Q) 與 MBON (R) 輸入的測地距離分布。(S) 疊合兩者，顯示 LHON 的輸入突觸位置比 MBON 更近端。

**解讀：**

- **這張圖與圖 5 是成對設計的，而對照的方向在兩處正好相反，所以必須逐項對讀。** SMP353：麩胺酸性比乙醯膽鹼性近端、MBON 比 LHON 近端。SIP015：乙醯膽鹼性比麩胺酸性近端、LHON 比 MBON 近端。**換算成功能語言：SMP353 的優先權是「嫌惡 > 吸引、習得 > 先天」，SIP015 是「吸引 > 嫌惡、先天 > 習得」。**
- ⚠️ **而圖 7F 把其中一半寫成了通則。** 圖 7F 的圖說寫「麩胺酸性突觸傾向比乙醯膽鹼性突觸更近端」，這句話在 SIP015 上不成立（L、M 兩格的粉紅箭頭標的就是乙醯膽鹼性更近端）。單篇自身不一致。
- **B 格的 MBON 清單是本庫最該抄下來的一欄。** 乙醯膽鹼性那一側是 MBON12（γ2α′1）、MBON13（α′2）、MBON14（α3）、MBON17（α′3m）、MBON18（α2sc）、MBON19（α2p3p）——正文明指這些屬垂直葉的 V3/4 與 V2 群、與長期記憶提取有關；麩胺酸性那一側是 MBON01（γ5β′2a）、MBON02（β2β′2a）、MBON03（β′2mp），即水平葉 M4/6 群。**本庫對 V2 群有獨立的一頁 [[e-mbon-v2-cluster]]，對 M4/6 三型也各有頁**，所以這一欄可以逐型接回庫內。
- **G 格顯示的「MBON 同時打兩種 LHON」是 SIP015 與 SMP353 的第三個差異，而它削弱了一條通則。** 圖 4L 的綠框顯示 MBON 幾乎不打麩胺酸性的 LHON（SMP353 的情形），正文據此說「MBON 優先調控興奮性 LHON」。G 格顯示 SIP015 這邊兩種都打。**同一篇裡的兩個例子給出相反的規則，而討論只說「更複雜的版本」。**
- **C 格的「風」與「天氣」是全篇最大膽的一次語意跳躍。** 從 WEDPN3／WEDPN12 處理「聲學白噪音與風向」，到 LHPD2d1 代表「嫌惡偏向的風訊號」，再到 SIP015 代表「不宜外出的惡劣天候」，中間沒有任何行為或生理資料。**作者自己在 3.15 節用的動詞是 signal 與 portray**，不是 encode。
- **D 格與圖 4G 相比，機械感覺的比例明顯較高（從圖判讀：單突觸約 10% 對不到 1%）**，這與 SIP015 的主要輸入 LHPD2d1 是機械感覺細胞一致。**這是本篇內部少數可以互相驗證的一致性**，而正文沒有點出來。
- **M 格與 S 格的橫軸範圍不同（0–64 µm 對 0–40 µm 以上），且與圖 5 的對應格也不同。** 比較兩顆細胞的「近端／遠端」時不能直接疊圖：SMP353 的樹突跨到 240 µm，SIP015 的跨到約 180 µm。

### 圖 7：階層式的基序、迴路與樹突模型

![圖 7 階層式的基序、迴路與樹突模型](../../assets/wang2026b-fig7.jpg)

<small>圖片出處：Wang, Yang, Liu et al. *Frontiers in Systems Neuroscience* 20:1822122 (2026)，Figure 7。© 2026 作者，CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13190573/)。</small>

> **原圖說（Figure 7）：** Hierarchical SPIN motif, circuit, and dendritic models for complex valence integration. (A–D) Schematic of four types of convergent circuits for coherent (A,B) and opponent (C,D) integration of valences discovered in this study. Coherent integration includes both unimodal (A) and multimodal (B) integration, where a hierarchical combination of unimodal integration circuits gives rise to a multimodal integration circuit. Opponent integration includes the integration of attractive (red) and aversive (green) valences (C) and the integration of innate and learned valences (D). Integrating excitatory attractive and inhibitory aversive valences generally applies to both innate and learned valences. These four circuit motifs constitute building blocks for more complex valence integration circuits. (E) Schematic of hierarchical convergent integration SPIN input circuit, by the combinatorial use of the four types of circuit motifs (A–D). (F) Schematic for dendritic integration of opponent valences. Glutamatergic synapses tend to locate more proximally than cholinergic synapses, providing a single cell structure for complex valence integration via shunting inhibition, both for aversive overriding attractive valences and for learned overriding innate valences. (G) Symmetrically opponent organization in convergence integration circuits. Cholinergic attractive SPIN, like SMP353, receives more cholinergic than glutamatergic LHON inputs, but more glutamatergic than cholinergic MBON inputs; while glutamatergic aversive SPIN, like SIP015, exhibits an opposite organization.

**圖說中譯：** 用於複雜價值整合的階層式 SPIN 基序、迴路與樹突模型。(A–D) 本研究發現的四類收斂迴路示意：一致性整合 (A,B) 與相反性整合 (C,D)。一致性整合包含單模態 (A) 與多模態 (B)，其中多模態整合迴路由單模態整合迴路階層式組合而成。相反性整合包含吸引（紅）與嫌惡（綠）價值的整合 (C)，以及先天與習得價值的整合 (D)。「以興奮性整合吸引、以抑制性整合嫌惡」一般適用於先天與習得兩者。這四種迴路基序構成更複雜之價值整合迴路的建構單元。(E) 以四種基序組合而成的階層式收斂整合 SPIN 輸入迴路示意。(F) 相反價值的樹突整合示意。麩胺酸性突觸傾向比乙醯膽鹼性突觸位置更近端，為經由分流抑制進行的複雜價值整合提供了單細胞層次的結構，既用於嫌惡壓過吸引，也用於習得壓過先天。(G) 收斂整合迴路中對稱而相反的組織方式。乙醯膽鹼性的吸引型 SPIN（如 SMP353）收到的乙醯膽鹼性 LHON 輸入多於麩胺酸性，但麩胺酸性 MBON 輸入多於乙醯膽鹼性；麩胺酸性的嫌惡型 SPIN（如 SIP015）則呈現相反的組織。

**解讀：**

- ⚠️ **F 格的圖說與 G 格的內容互相牴觸，而兩格就印在同一張圖上。** F 格把「麩胺酸性突觸更近端」寫成通則；G 格把 SMP353 與 SIP015 畫成鏡像。**依 3.15 節與圖 6L、6M，SIP015 上是乙醯膽鹼性更近端**，所以 F 格的通則只覆蓋了兩個例子中的一個。**單篇自身不一致，不需裁決。**
- **G 格是本篇最可被檢驗的一個預測，而它只有兩個資料點。** 「吸引型 SPIN 收較多膽鹼性 LHON ＋ 較多麩胺酸性 MBON；嫌惡型 SPIN 相反」是一個可以在 1,411 顆 SPIN 上做統計的陳述。**論文只拿 SMP353 與 SIP015 兩顆（或兩個細胞集群）來支持它**，沒有做族群層次的檢定。
- **A–D 四格把本篇的發現抽象成四個建構單元，而其中 D 格是最沒有資料支撐的一格。** A（單模態一致整合）有圖 4C–4E；B（多模態一致整合）有圖 4F 與圖 6C；C（吸引與嫌惡相反整合）有圖 4H、4I 與圖 6E、6F。**D（先天與習得相反整合）的全部資料是圖 4B 與圖 6B 兩張線路圖上各兩到三條線**，而價值的正負號又是從傳遞物質讀出來的（見「四、討論」第 3 條的未裁決矛盾）。
- **E 格把四種基序疊成一個階層，而「階層」這個詞在本篇有兩種用法。** 一種是迴路的階層（uPN → LHON → SPIN，E 格畫的是這個）；另一種是樹突上的階層（分流抑制分布在樹的各個層級，F 格與圖 5E 講的是這個）。**兩者是不同尺度的事，正文交替使用同一個詞。**
- **本頁稽核：這張圖沒有畫出 SPIN 的調控輸入與 DAN 輸出。** 圖 4B 畫了 SMP353 的兩個調控輸入（章魚胺 OA-VPM3、血清素 5-HTPMPD01）與兩條 DAN 輸出（PAM11、PPL106）；圖 6B 畫了 SIP015 的三個調控輸入（5-HTPMPD01、OA-VPM3、**PPL107**）、一條往 **ExR3** 的輸出，以及五條 DAN 輸出（PPL104、PAM02、PAM05、PAM06、PAM10）。**總結模型圖把這些全部省略了**。對本庫而言這恰好是最值得接出去的兩條線（見「相關」）。（**2026-12-10 更正**：本條原寫「圖 4B 與圖 6B 都畫了……與 ExR3、PPL107 的輸入」，回查兩張圖後確認——ExR3 與 PPL107 只出現在圖 6B，而且 **ExR3 的箭頭方向是輸出、不是輸入**。）

---

## 相關

- [[numbers]] — 本篇貢獻的數字：SPIN 的規模（1,411／2,844）、細胞型分布（585 型、可逐格驗算回 1,411）、傳遞物質組成、熵分析的精確 *P* 值、兩套突觸門檻與其理由
- 主題：[[t-innate-learned-integration]]（本篇把第一個位置從解剖推測推進到逐突觸的接線圖）、[[t-mbon-to-action]]（MBON 下游的讀出多了一個「突觸長在哪一段」的維度）、[[t-mbon-dan-feedback]]（SMP353 → PAM11 的直接連線）
- 實體：[[e-superior-protocerebrum]]（本次新開）、[[e-smp353-354]]、[[e-smp108]]、[[e-lateral-horn]]、[[e-fan-shaped-body]]、[[e-mbon-alpha1]]、[[e-mbon-alpha3]]、[[e-mbon-v2-cluster]]、[[e-mbon-gamma5beta2a]]、[[e-mbon-beta2mp]]、[[e-mbon-gamma2alpha1]]、[[e-mbon-alpha2sc]]、[[e-pam-alpha1]]、[[e-ppl1-alpha3]]、[[e-projection-neuron]]、[[e-hemibrain]]、[[e-flywire]]、[[e-fafb]]、[[e-nblast]]、[[e-navis]]、[[e-kenyon-cell]]
- 概念：[[c-neurotransmitter-prediction]]、[[c-connectome-model]]、[[c-valence-coding]]、[[c-convergence-neuron]]、[[c-sparse-coding]]
- 綜述：[[syn-contradictions]]（新增矛盾：MBON-α1 與 MBON-α3 的價值正負號；新增空缺：SMP353 → PAM11 的突觸數）、[[syn-changelog]]
- 同一實驗室的另一篇：[[s-wang-2026-hunger-aggression-mbon11]]（本篇是該篇的參考文獻 55）
- 實體：[[e-oa-vpm3]]（2026-12-10 本輪開頁；本篇把它列為 SMP353 與 SIP015 唯一的章魚胺輸入，使它湊到四篇來源）
- 待開頁面（本庫尚未建立的頁面名稱；`e-` 開頭為實體頁，`c-` 開頭為概念頁）：`c-dendritic-computation`（樹突計算與分流抑制；本篇是第一篇真的用它算東西的來源，[[s-takemura-2017-alpha-lobe-connectome]] 量過 MBON-β1>α 的突觸集中在樹突根部，**待確認那算不算「使用」**）、`e-lhon`（側角輸出神經元的命名系統 LHAD／LHAV／LHPD／LHPV）、`e-fbt`（扇形體切向神經元）、`e-umap`（本篇唯一使用）、`e-dotmotif`（本篇唯一使用）、`e-glucl-alpha`（麩胺酸閘控氯離子通道）、`c-network-motif`（三元組基序與 NSP）、`c-autoencoder-architecture`（本篇唯一使用）、`e-wedpn`（楔前投射神經元）、`e-jrc2018f`（標準腦模板）

## 出處

Wang W, Yang Y, Liu Q, Gao Y, Lv Q, Zhang K, Ning J, Sun Y (2026). Convergence-divergence circuits for multimodal integration of innate and learned opponent valences. *Frontiers in Systems Neuroscience* 20: 1822122. https://doi.org/10.3389/fnsys.2026.1822122

本篇為 **CC BY 4.0**（Creative Commons 姓名標示 4.0 國際）開放取用，圖片與全文可自由使用與散布，惟須標明原作者與原出處。本頁的七張圖擷取自原文，依該授權重製並逐圖標明出處。依本庫政策，全文 PDF 不進 repo；全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC13190573/ 免費閱讀。補充資料（圖 S1–S9、表 S1、影片 S1–S3）本庫已於 2026-12-10 取得，來源為 Europe PMC 的 `supplementaryFiles` 介面。
