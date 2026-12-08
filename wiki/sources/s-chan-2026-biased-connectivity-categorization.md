---
title: "Biased connectivity shapes food odor categorization in the *Drosophila* mushroom body"
citation: "Cell Reports 45(10), 117911 (2026；期號取自 PubMed，不在 PDF 上). doi: 10.1016/j.celrep.2026.117911 [全文（出版社開放取用，CC BY-NC 4.0）](https://doi.org/10.1016/j.celrep.2026.117911)"
created: 2026-12-08
updated: 2026-12-08
tags: [source, active, mb-odor-coding]
confidence: high
---

<!-- 本機 PDF：papers/2026-Biased%20connectivity%20shapes%20food%20odor%20categorization%20in%20the%20Drosophila%20mushroom%20body.pdf -->

# Biased connectivity shapes food odor categorization in the *Drosophila* mushroom body

**有偏誤的接線塑造果蠅蕈狀體對食物氣味的分類**

| 項目 | 內容 |
|---|---|
| **出處** | Cell Reports 45(10), 117911 (2026；**期號不在 PDF 上，取自 PubMed PMID 42789392**). doi: 10.1016/j.celrep.2026.117911 [全文（出版社開放取用，CC BY-NC 4.0）](https://doi.org/10.1016/j.celrep.2026.117911) |
| 日期 | 投稿 2026-03-24；修訂 2026-06-30；接受 2026-08-10；線上發表 2026-09-24；**PDF 每頁頁腳印的刊期是 2026-10-27**（Europe PMC 給的首次發表日為 2026-09-24，兩者皆列於此） |
| 通訊作者 | Gaia Tavosanis（塔沃薩尼斯，RWTH Aachen 大學發育生物學系；gaia@devbiol.rwth-aachen.de） |
| 作者 | 共 3 人：**Ivy Chi Wai Chan**（陳芷慧）、**Felipe Yaroslav Kalle Kossio**、Gaia Tavosanis。PDF 的腳註 4 同時掛在三人身上（現職地址），**沒有共同第一作者的標示**；作者貢獻欄寫明實驗由 Chan 一人做、模型由 Kalle Kossio 主導 |
| 機構 | 德國神經退化疾病中心（DZNE）波昂神經迴路動態組；波昂大學遺傳學研究所神經網路動態與計算組；國際馬克斯普朗克腦與行為研究學院；RWTH Aachen 大學發育生物學系（三位作者的現職） |
| 資料庫 | **有，而且本庫實際下載並用了它。** 造影原始資料與全部產圖程式碼存於 Zenodo（doi:10.5281/zenodo.21821328，資料 CC BY 4.0、程式碼 GPL-3.0+）。本頁的表 2 與表 4 是從那份封包的 `metadata.json`、`traces/` 與 `settings.py` 重建出來的 |
| 補充資料 | 圖 S1（A–H）、S2、S3（B–D）、S4（A–B）、表 S1–S3。**全部未取得**——本篇查無 PMCID（PMID 42789392；以 DOI 查 PMC 的 idconv API 回 "Identifier not found in PMC"），出版社 cell.com 對自動下載回 HTTP 403，依規則不繞過。受影響最大的三處：(1) 表 S1（氣味身分與稀釋倍數）、(2) 表 S2（全部統計的實際 *p* 值，正文與圖都只給 `p < 0.0x`）、(3) 表 S3（每隻果蠅的 KC 數與基因型）——**其中表 S3 的 KC 數本頁已由 Zenodo 的 `traces/` 自行重建，見表 2** |
| 編輯／審查 | PDF 裡查不到任何審查相關敘述（無 reviewer／editor 欄；已 `grep -i review` 確認）。**本庫不知道本篇的審查方式**（原本寫「不具名審查，未列出審查人」，那是期刊常識而非本篇的依據，2026-12-08 驗收輪刪除） |

> **與本庫有關的人**：通訊作者 **Gaia Tavosanis** 也是 Prisco et al. 2021（APL 把萼部的氣味反應常態化）的通訊作者，本篇的模型直接拿那一篇的 APL 迴路當零件；**那一篇本庫尚未收錄**（2026-12-08 以 `grep -rli prisco wiki/` 確認：[[e-apl-neuron]] 沒有引用它，庫內提到它的只有 [[s-charonitakis-2026-dishabituation-circuit]] 的一句「本庫沒有收錄」）。本篇全文引用的文獻中，**有 5 篇已是本庫的來源頁**：Caron et al. 2013（[[s-caron-2013-random-convergence]]，本篇正面挑戰的對象）、Li et al. 2020（[[s-li-2020-mb-connectome]]）、Aso et al. 2014（[[s-aso-2014-mb-architecture]]）、Hige et al. 2015（[[s-hige-2015-individualized-mbon-tuning]]，本篇的分類器與「5 秒反應窗」直接照抄它）、Takemura et al. 2017（[[s-takemura-2017-alpha-lobe-connectome]]）。另有兩篇**被本篇引用、但庫內還沒有來源頁**：Keleman et al. 2012（求偶制約，庫內多頁引用）與 Berg et al. 2026（雄性中樞神經系統連結體，*Cell* 189:5504；`intake.md` 裡「暫時擱置」的那一份是 **Berg 等 2025 的 bioRxiv 預印本**，不是這個正式版）。**（2026-12-08 驗收輪更正：本段原寫「8 篇已是本庫的來源頁」並把 Barnstedt et al. 2016 列入——`grep -i barnstedt` 在本篇全文與 76 條參考文獻裡都是 0 筆，本篇根本沒有引用它；Keleman 與 Berg 則是引用了但庫內沒有來源頁。）**
>
> **本篇為 CC BY-NC 4.0 開放取用**（**PDF 第 2 頁**、也就是論文的第 1 頁，頁腳："This is an open access article under the CC BY-NC license"；PDF 第 1 頁是圖像摘要與 Highlights）。圖片與全文可自由使用與散布於非商業用途，本頁仍逐圖標明出處與授權。

---

## 為什麼重要

**本篇是庫內第一篇直接對撞 [[s-caron-2013-random-convergence]] 的來源，而且撞的是它摘要裡的一個整句。** Caron 2013 的摘要寫「不同類別的 KC 也不像是優先整合來自特定嗅小球組合的輸入」；本篇在同樣是果蠅、同樣是嗅覺投射神經元（PN）到 Kenyon 細胞（KC）這一層，報告 αβ 與 α′β′ 兩型 KC **比洗牌對照更常**接到一組事先指定的九型「食物氣味 PN」（*p* < 0.001），而 γ 型沒有這個偏向。兩篇的虛無模型不同（見「四、討論」），所以這不是同一個檢定得到相反答案，但**兩句話確實不能同時為真**，已依規則登記為未裁決的跨來源矛盾（[[syn-contradictions]]）。本庫不自行裁決。

**它也是庫內第一篇把「KC 的三個型別要分開量」做成整篇主張的來源**（2026-12-08 驗收輪以 `grep -rl "α′β′\|αβ KC" wiki/sources/` 逐篇看過：[[s-li-2020-mb-connectome]] 的「KC 型別 × 嗅小球」與 [[s-ganguly-2024-visual-inputs-to-kc]] 的 KCγ-d 都分型處理，但都不是整篇的主張；**唯一性只在「整篇主張」這個限定下成立**）。 庫內既有的氣味編碼頁幾乎都把 KC 當成一個族群處理——[[c-sparse-coding]] 的「活化比例 5–15%」、[[s-hige-2015-individualized-mbon-tuning]] 的「虛擬果蠅」、各模型論文的「200 顆 KC、10% 活化」都是。本篇把同一套氣味、同一台顯微鏡的量測拆成四組果蠅（全部 KC、αβ、α′β′、γ 各 5 隻），結果是三型的編碼密度最高與最低差約四倍（α′β′ 約 30% 對 γ 約 7%；αβ 約 10%），而「食物氣味自成一類」這件事只在 αβ 身上清楚成立。**「蕈狀體的編碼」這句話在本篇之後，庫內必須問「哪一型」。**

**而本篇最值得一讀的，是它自己提供的那個對照組幾乎追平了主張。** 作者造了三種接線邏輯的網路模型：照 hemibrain 接、按各型 PN 的實際連結比例隨機接（「非均勻隨機」）、完全均勻隨機接。結論句是「hemibrain 的接法明顯勝過其他兩種」。本頁把圖 4C 的點逐一像素量測之後得到：αβ 的三種接法分別是 **0.695／0.687／0.678**——也就是說，「各型 PN 的鈕扣數本來就不一樣」這個與 KC 型別無關的因素，已經拿走了全部增益的一半，而全部增益本身只有 1.7 個百分點。**這不否定論文的方向，但它把「偏誤接線造成分類」這句話的幅度釘在一個很小的數字上**，而論文正文沒有給任何一個數值。

---

## 論文摘要（原文與中譯）

> Animals rely on neural representations of sensory stimuli to rapidly recognize familiar environments and precisely identify salient cues. In the *Drosophila* mushroom body, odors are represented by the activity of Kenyon cells (KCs), whose random wiring with olfactory projection neurons (PNs) is generally thought to promote odor discrimination. Here, we investigated how deviations from this random wiring shape odor representations. By recording the responses of individual KC types to odors, we found that food-related odor representations formed by αβ and, in part, α'β' KCs were separated from representations of odors with other ethological relevance, supporting odor categorization. In contrast, representations formed by γ KCs did not differ across odor ethological groups. Computational simulations constrained by our functional data indicated that the biased PN input to αβ KCs largely accounts for these representations. Thus, individual KC types process information differently, supporting not only discrimination of odors but also their ethological categorization.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 動物依賴感覺刺激的神經表徵來快速辨認熟悉的環境、並精確辨識突顯的線索。在果蠅的蕈狀體裡，氣味由 Kenyon 細胞（KC）的活動來表徵，而 KC 與嗅覺投射神經元（PN）之間的隨機接線一般被認為有助於氣味的辨別。在此我們探討偏離這種隨機接線的狀況如何塑造氣味表徵。藉由記錄個別 KC 型別對氣味的反應，我們發現由 αβ KC、以及部分由 α′β′ KC 所形成的食物相關氣味表徵，與其他生態意義的氣味表徵是分開的，支持氣味的分類。相對地，γ KC 形成的表徵在不同生態類別的氣味之間沒有差異。以我們的功能性資料為約束的計算模擬指出，αβ KC 所收到的有偏誤的 PN 輸入，大致可以解釋這些表徵。因此，個別的 KC 型別處理資訊的方式不同，支持的不只是氣味的辨別，還有氣味的生態分類。

---

## 科普文

想像一間超市的收銀台。每一件商品都有自己的條碼，掃過去就是唯一的一個號碼——這讓系統能把「這一瓶牛奶」和「那一瓶牛奶」分得清清楚楚。但店長還需要另一件事：他要知道今天賣掉了多少「生鮮」。條碼本身不會告訴他這個，除非條碼的編法事先就把生鮮編在一起。**「能把每件東西分開」和「能把同一類東西歸在一起」，是兩個互相拉扯的要求**，而這篇論文問的就是：果蠅的腦有沒有同時做到？

### 蕈狀體的標準說法：先把秩序打散

果蠅的鼻子（其實是觸角）把氣味送進嗅葉（antennal lobe），那裡有 50 個小球，每個小球對應一種氣味受體。從小球出發的嗅覺投射神經元（olfactory projection neuron，PN）把訊號帶進蕈狀體（mushroom body）的「萼」（calyx）。萼裡有大約 2,000 多顆 Kenyon 細胞（Kenyon cell，KC），每顆伸出幾隻「爪」（claw），每隻爪抓住一個 PN 的「鈕扣」（bouton）——所以每顆 KC 收到的是幾條 PN 的混合。

**標準說法是：這一步是隨機抽籤。** 50 條線路亂灑到 2,000 顆細胞上，每顆細胞抓到的組合都不一樣，於是每一種氣味都會點亮一組獨特而稀疏的 KC。這正是「分得開」的機制，而它在庫內的原始出處就是 [[s-caron-2013-random-convergence]]。代價是：既然是亂抽，**腦就沒有辦法事先知道「這一組 KC 代表的是食物」**——分類的能力被抽籤抽掉了。

### 這篇做了什麼

作者分三步走。

**第一步，去連結體上數線頭。** 他們拿現成的全腦電子顯微鏡重建（hemibrain，雌蠅；以及新發表的雄性中樞神經系統連結體），先把 50 型 PN 分成兩堆：9 型負責報告「食物」——酵母發酵與熟果子的氣味（以下稱 FPN）；8 型負責報告「繁殖」——費洛蒙與產卵地點的氣味（以下稱 RPN）。然後逐顆數：αβ、α′β′、γ 三型 KC 各自接到幾條 FPN、幾條 RPN？對照組是把 PN 隨機重新分堆（同樣抓 14 條當作「假 FPN」），做 5,000 次。

**答案是：αβ 與 α′β′ 接 FPN 比對照多、接 RPN 比對照少，γ 兩邊都和對照沒有差別。** 而且雌蠅與雄蠅的連結體給的是同一個答案。

**第二步，去活的果蠅腦上量反應。** 作者在果蠅頭上開一個小窗，用雙光子顯微鏡看 KC 細胞體裡的鈣訊號（鈣感測器 GCaMP6f：細胞活躍時會變亮），一次吹 12 種氣味。氣味分三堆：食物 4 種、繁殖 4 種、其他 4 種。**關鍵的設計是用四種不同的基因驅動品系，把感測器分別裝進「全部 KC」「只有 αβ」「只有 α′β′」「只有 γ」**，每一組 5 隻果蠅。

**第三步，問「食物那 4 種氣味的反應，有沒有自成一群」。** 作者用兩種方法問同一件事：一種是統計檢定（PERMANOVA，一種「組間距離有沒有大過組內距離」的檢定），另一種是訓練一個簡單的分類器（linear classifier，相當於替下游神經元代勞，看它能不能只憑 KC 的活動就說出「這是食物味」）。

**結果：αβ 最清楚，α′β′ 其次，γ 完全沒有。**

### 最有意思的一段：分開靠的是「大聲」，不是「不同人說話」

作者接著追問：αβ 把食物氣味分出來，靠的是哪一種差別？

他們比較兩種「距離」。一種是歐氏距離（Euclidean distance，把每顆 KC 的亮度當成一個座標軸，量兩個氣味在這個高維空間裡隔多遠），它同時受「哪些細胞在反應」和「反應多強」影響。另一種是餘弦距離（cosine distance，只看兩個反應樣式的夾角），它只管「哪些細胞在反應」，不管強弱。

**用歐氏距離，食物氣味分得開；改用餘弦距離，三型 KC 全部分不開。** 也就是說，αβ 之所以把食物氣味放到活動空間的另一塊區域，是因為食物氣味讓它**反應得更強、而且叫醒更多顆細胞**，不是因為叫醒的是「另一批」細胞。

這一點很容易被讀成壞消息（「不過就是比較大聲而已」），但作者的論證恰好相反：下游的蕈狀體輸出神經元（MBON）是**把所有 KC 的輸入大致線性加起來**的，所以「總音量」正是它讀得到的量。**用音量來標記類別，對這個下游來說是夠用的。**

### 模型：哪一種接線才造出這個效果

最後作者建了一個三層網路（嗅覺受體神經元 → PN → KC），把三種接線方式各跑一次：照連結體接、按各型 PN 的實際連結比例隨機接、完全均勻隨機接。**αβ 在照連結體接的時候分類最準；而 α′β′ 和 γ 反而是隨機接比較準。** 作者據此認為，連結體裡那個偏誤是專門嘉惠 αβ 的。

同時他們檢查了代價：既然 αβ 把四種食物氣味都推到同一塊區域，會不會就分不出「哪一種食物」了？他們隨機給每種食物氣味安一個好壞標籤，再訓練分類器去認。**三型 KC 的正確率都在 96% 以上，差別極小。** 所以「歸類」沒有吃掉「辨別」。

### 最容易被誤讀的一點

**這篇不是在說「蕈狀體的接線是為食物設計的」，它說的是「在隨機的大背景上有一道可測量的傾斜，而這道傾斜只對 αβ 有用」。** 傾斜有多大，論文正文一個數字都沒給；本頁把圖 4C 量出來是 **0.695 對 0.678**（照連結體接 vs 均勻隨機接），1.7 個百分點。而且那三種接線的誤差棒彼此重疊，之所以能標到三顆星，是因為統計是對 **200 次模擬重複**做的，不是對果蠅做的——重複跑得越多，*p* 值就越小，但效果的大小不會變。

同樣要小心的是「γ KC 不分類」這句話。本頁把圖 3C 印出來的每隻果蠅的 *p* 值抄下來重算（用論文自己用的 Mudholkar-George 合併法），得到 γ 的合併 *p* ＝ 0.1359——和論文印的 0.14 一致。但同一個算法下，**α′β′ 的「合併 *p* < 0.01」是由五隻果蠅中四隻不顯著的 *p* 值（0.13、0.17、0.23、0.31）加上一隻 0.01 合成的**。合併 *p* 值是一個正當的統計工具，但它掩蓋了「五隻裡有幾隻自己就看得到」這個訊息，而那個訊息在圖上印著。

---

## 專業文

### 一、概述

**主要問題。** 蕈狀體的萼被當成一個「模式分離」迴路：少數 PN 把訊號擴散到多得多的 KC 上，配合抑制，產生稀疏、去相關、高維度的反應，因而把相似的氣味分開。本篇問的是另一半：**同一個迴路能不能同時把氣味依生態意義歸類**，而如果能，是哪一型 KC 在做、靠什麼接線做到的。

**重要性。** 這個問題直接決定庫內多條線的前提。[[c-sparse-coding]] 的全部論證、[[c-kc-mbon-plasticity]] 對「學習寫在哪些突觸」的描述、以及庫內三篇把 KC 層當成隨機或任意指定之投影的模型（[[s-jiang-2021-heterogeneous-dopamine-model]] 隨機指派 10%、[[s-bennett-2021-rpe-model]] 以 *p* ＝ 0.05 隨機指派、[[s-gkanias-2022-incentive-circuit]] 手工指定 10 顆 KC 的 30% 重疊），都建立在「PN→KC 的組合不帶系統性結構」這個假設上。若接線在 KC 型別這一層有系統性的偏誤，這些模型的輸入層就不是它們假設的那一個。

**發表當時的領域現狀（2026）。** 「隨機接線」這一派的經典依據是 Caron et al. 2013（[[s-caron-2013-random-convergence]]，手工追蹤 200 顆 KC）與 Litwin-Kumar et al. 2017（理論上的最適連結度）。反方的證據近年累積得很快：Zheng et al. 2022（*Curr Biol* 32:3334，FAFB 連結體，發現報告食物氣味的 PN 比隨機更常匯聚到同一顆 αβ 或 α′β′ KC）、Li et al. 2020（[[s-li-2020-mb-connectome]]，hemibrain 上「KC 型別 × 嗅小球」的交互作用）、Cheng et al. 2025（*Sci Adv* 11:eadq9893，混合式神經網路）。哺乳類那一側也有同向的證據：Bengtsson & Jörntell 2009 指出小腦某些區域的苔狀纖維輸入到同一顆顆粒細胞時帶有一致的感覺模態。**本篇是這一串證據裡第一次把「功能量測」補上去的一篇**——先前全部是解剖。

### 二、方法

```mermaid
flowchart TD
    A["連結體分析<br/>hemibrain v1.2.1（雌）＋ male-cns v0.9<br/>NAVis-neuprint；連結權重 > 4 才算"] --> B["PN 分組<br/>50 型 uPN → FPN 9 型（14–15 顆/半腦）<br/>RPN 8 型（22–23 顆/半腦），依 Zheng 2022 並改動 2 型"]
    B --> C["三項統計，各對 5,000 份洗牌組<br/>(1) 突觸位置的 Wasserstein 距離（萼切成 5×5×5 體素）<br/>(2) 每顆 KC 的連接數<br/>(3) 每顆 KC 的輸入突觸權重比例"]
    D["活體造影<br/>雌蠅羽化後 3–6 天；雙光子 TriM Scope II<br/>25× NA 1.1 水鏡；激發 1,000 nm<br/>6 個 z 切面、間隔 2–3 µm、0.84–1.09 Hz（中位數 0.96）"] --> E["四組驅動品系 × 各 5 隻<br/>OK107（全部 KC）／NP3061（αβ）<br/>c305a（α′β′）／GMR71G10（γ）<br/>UAS-GCaMP6f ＋ UAS-NLS-mCherry"]
    E --> F["氣味刺激<br/>220A 嗅覺計；每次 2 s、間隔 45 s 淨空氣<br/>每輪 10–12 種偽隨機；每隻 2–4 輪，中間休息 10 min"]
    F --> G["影像處理<br/>ANTs 對位 ＋ 6–8 顆地標 KC ＋ 薄板樣條<br/>5 µm 圓形遮罩；扣 0.7 × 神經氈環帶（2–4 µm）<br/>F0 ＝ 氣味前 20 幀；反應 ＝ 起始後至約 5 s 的平均"]
    C --> H["網路模型<br/>OSN（50 小球，反應取自 Hallem 2006 的 23 個，其餘設 0）<br/>→ 102 顆 PN（除法常態化，Rmax 165 Hz，加雜訊）<br/>→ KC：887 αβ／337 α′β′／697 γ，ReLU ＋ 全域 APL 前饋抑制"]
    G --> H
    H --> I["三種接線邏輯各跑 200 次<br/>hemibrain／非均勻隨機／均勻隨機<br/>線性分類器（SVM，hinge ＋ l2，α=0.0001）"]
    G --> J["統計<br/>PERMANOVA（歐氏／餘弦距離）<br/>每型 5 隻以 Mudholkar-George 合併 p<br/>線性分類器：留一氣味交叉驗證 ＋ 試驗自助重抽"]
```

**連結體與門檻。** 兩份連結體分別是 hemibrain v1.2.1（雌性，Scheffer et al. 2020）與 male-cns v0.9（雄性，Berg et al. 2026），都透過 NAVis 的 neuprint 介面查詢。**只有權重大於 4 的連結才算數**（即至少 5 個突觸），依 Scheffer et al. 2020 的慣例，更弱的一律當成沒有連結。兩份連結體都把同一對神經元之間的多個「鈕扣—爪」連結合併成一條、權重相加；作者以 Zheng et al. 2022 的 FAFB 資料估計，會發生這種合併的機率只有 **3.8%**。

**PN 的生態分組。** 50 型單小球 PN 中，9 型歸為食物氣味 PN（FPN；每半腦 14–15 顆）：DL2v adPN、DM1 lPN、DM2 lPN、DM3 adPN、DM4 adPN、DP1m adPN、VA4 lPN、VM2 adPN、VM3 adPN。8 型歸為繁殖氣味 PN（RPN；每半腦 22–23 顆）：D adPN、DA1 lPN、DC1 adPN、DC3 adPN、DL3 lPN、VA1d adPN、VA1v adPN、VC5 adPN。分法沿用 Zheng et al. 2022，**但 D adPN 與 DC3 adPN 的歸屬被改動**（依 Mansourian & Stensmyr 2015 與 Lebreton et al. 2017）。洗牌組的作法是：從全部 PN 裡等機率抽出同樣數量的神經元（hemibrain 的 FPN 抽 14 顆、RPN 抽 22 顆），做 5,000 次。

**Wasserstein 距離。** 把萼的體積切成 5 × 5 × 5 的體素格，數每個體素裡的突觸前／後位點個數，得到兩個離散的三維分布，再算它們之間的 Wasserstein 距離（把一個分布搬成另一個分布所需的最小「搬運成本」＝搬動的突觸數 × 搬動的距離）。顯著性用單尾排列檢定（式 1）：虛無假設是「FPN 到該型 KC 的距離不比 RPN 近」，**γ KC 的不等號方向相反**（虛無假設改成「不比 RPN 遠」）。洗牌分布的「典型值」以 Wasserstein 重心（barycenter）呈現。

**造影參數。** 雌蠅羽化後 3–6 天（飼養 25–27 °C、60% 相對濕度、12/12 光暗、標準玉米粉食物）。**全部功能性造影只做雌蠅**，論文自陳「因此本研究無法處理性別的影響」。冰上短暫麻醉後固定於聚碳酸酯造影室，**先以 1.2% 低熔點瓊脂固定頭部（原文寫「在解剖之前立即進行」）**，再在林格氏液（5 mM HEPES pH 7.4、130 mM NaCl、5 mM KCl、2 mM CaCl₂、2 mM MgCl₂，調至 pH 7.2）下開頭殼小窗。雙光子 TriM Scope II（LaVision BioTec）＋ PIFOC 超快 z 馬達（行程 100 µm）＋ 25× CFI APO LWD 1.1 NA 水浸物鏡（Nikon）。GCaMP6f 與 NLS-mCherry 同以 1,000 nm 激發，收光濾片 525/550 nm 與 595/640 nm。體積造影涵蓋 100 µm × 100 µm × 25 µm，**6 個 z 切面、間隔 2–3 µm，速率 0.84–1.09 Hz（視果蠅而定，中位數 0.96 Hz）**。

**氣味刺激。** 220A 嗅覺計（Aurora Scientific），到達果蠅前再以空氣稀釋 1:10。每一輪給 10–12 種氣味，偽隨機順序，每種 2 秒，中間 45 秒淨空氣；每隻果蠅做 2 至 4 輪，輪與輪之間休息 10 分鐘。氣味身分與最終稀釋倍數列在表 S1（**本庫未取得**）。

**影像處理與反應的定義。** 以 NLS-mCherry 做結構標記、ANTs 對位（v0.6.1）。每隻果蠅手動指認 6–8 顆地標 KC，其餘 ROI 的位置由平均影像取得、再以薄板樣條轉換外推到各幀。細胞體用直徑 5 µm 的圓形遮罩，重疊的像素一律排除。為了扣掉神經氈的汙染，另畫一圈離 ROI 邊緣 2–4 µm 的環帶遮罩，**把 ROI 訊號減去 0.7 倍的環帶訊號**。F0 取氣味起始前的 20 幀；一個 KC 對某氣味的「平均活動」是跨全部輪次、並從氣味起始平均到盡可能接近 5 秒處（實際 4.5–5.5 秒，中位數 4.9 秒；這個 5 秒窗沿用 [[s-hige-2015-individualized-mbon-tuning]]）。**分析納入全部 KC，不管它有沒有反應。** 只有在算「編碼水準」時才判定有無反應：該 KC 對該氣味的平均活動要在**至少兩輪**中超過自身基線的 **4 個標準差**。

**統計與分類器。** 分組的顯著性用 PERMANOVA（Anderson 2001），距離量度為歐氏距離（另以餘弦距離重做一次）；每型 5 隻果蠅的 *p* 值以 Mudholkar-George 法合併。線性分類器是線性核的支持向量機（scikit-learn 的 `SGDClassifier`，hinge 損失、l2 正則化、alpha ＝ 0.0001），訓練資料以「把不同輪次的單細胞活動隨機混搭」的方式自助擴增，留一個氣味出來測試；方法節寫**每隻果蠅訓練 1,000 個分類器**。

**網路模型。** 第一層是對應 50 個嗅小球的 OSN，反應取自 Hallem & Carlson 2006；**那份資料只涵蓋 23 個嗅小球，其餘 27 個的反應一律設為 0**。OSN 前饋激發 50 型共 102 顆 PN，並由一顆局部抑制神經元（LN）提供側抑制，PN 的反應依式 11 的除法常態化（Luo et al. 2010），最大發放率上限 165 Hz，另依式 12 加入雜訊（η 為零均值、變異數 10 Hz 的高斯變數，ε ＝ 0.025 s）。KC 層共 **887 顆 αβ、337 顆 α′β′、697 顆 γ**，每顆是一個整流線性單元，輸入為 PN 的加權總和減去 APL 的前饋抑制（式 13，APL 設為全域）。每型 KC 調三個參數：閾值 *b*、APL 抑制增益 α、興奮性 *s*。調法是：先在 α ＝ 0 時把 *b* 調到編碼水準為實測的兩倍（依 Abdelrahman et al. 2021），再調 α 使模擬的編碼水準接近實測（**αβ 約 10%、α′β′ 約 30%、γ 約 7%**），最後調 *s* 使平均反應強度對上實測。

**三種接線邏輯。** 兩個隨機模型都從 hemibrain 取得各型 KC 的爪數經驗分布（**αβ 平均 5 隻爪、α′β′ 4 隻、γ 8 隻**）與連結權重分布。「均勻隨機」是每隻爪等機率連到 50 型 PN 中的任一型；「非均勻隨機」是每隻爪連到某型 PN 的機率正比於該型 PN 在 hemibrain 中實際佔的連結比例——**這一個模型存在的理由，就是作者自己承認「各型 PN 在萼裡形成的鈕扣數本來就不一樣，而 FPN 一般比較多」**。模型的分類作業用 12 種食物氣味對 12 種非食物氣味（在實驗面板之外另加 8 種食物與 10 種非食物），留一個氣味交叉驗證、以升採樣平衡兩組，重複 200 次；組間比較用 Kruskal-Wallis 檢定，事後以 Dunn 檢定加 Benjamini-Hochberg 校正。辨識作業則是替每種食物氣味隨機指派正或負的價性，用 Luo & Abbott 2010 的雜訊模型產生同一氣味的多個帶雜訊版本，一半訓練、一半測試，同樣重複 200 次。

### 三、結果

#### 3.1 資料規模與兩組 PN 的空間分離（圖 1B、1C）

連結體這一側的規模是：50 型單小球 PN，其中 9 型 FPN（每半腦 14–15 顆）、8 型 RPN（每半腦 22–23 顆）；三型 KC 的規模由模型層給出（887／337／697，合計 1,921 顆，與正文「超過 2,000 顆」略有差距）。**差距的來源論文沒有說明**：作者的 `network.py` 顯示這三個數是執行時直接從 neuPrint 以細胞型與萼部 ROI 查出來的神經元數，**在任何權重過濾之前**，所以落差來自連結體本身涵蓋的範圍，不是「只取有效連結」（2026-12-08 驗收輪更正：原句寫「差在模型只取有效連結的那些」，那是沒有依據的推測）。

在 hemibrain 裡，FPN 與 RPN 的鈕扣在萼內**空間上是分開的**：FPN 的側枝分布在萼的腹後側，RPN 在背前側（圖 1B）。本頁對圖 1C 做像素量測得到的 Wasserstein 距離是：αβ 的突觸後位點離 FPN 約 **7.1 µm**、離 RPN 約 **14.7 µm**；α′β′ 離 FPN 約 **8.8 µm**、離 RPN 約 **11.4 µm**；γ 離 FPN 約 **13.5 µm**、離 RPN 約 **7.6 µm**。αβ 顯著較靠近 FPN（*p* < 0.01），γ 顯著較靠近 RPN（*p* < 0.01），α′β′ 沒有顯著偏向。雄性連結體大致重現：αβ 在左右半腦都較靠近 FPN（*p* < 0.01 與 *p* < 0.05），**α′β′ 則右半腦沒有偏向、左半腦卻有清楚的偏向（*p* < 0.001）**——作者自己用 "Surprisingly" 形容這個左右不對稱，但沒有進一步討論。

#### 3.2 連接數與突觸權重：偏誤只出現在 αβ 與 α′β′（圖 1D、1E）

**連接數。** αβ 與 α′β′ 個別細胞平均接到的 FPN 連結數都多於洗牌組（兩者皆 *p* < 0.001），而接到的 RPN 連結數少於洗牌組（αβ *p* < 0.05、α′β′ *p* < 0.01）。**γ 兩邊都不顯著**——儘管 3.1 已經指出 γ 的突觸後位點在空間上更靠近 RPN。作者據此認為，物理上的鄰近不是決定連結的唯一因素。

**突觸權重比例。** 以「來自某組 PN 的突觸權重 ÷ 該 KC 來自全部 PN 的總權重」計算，αβ 與 α′β′ 從 FPN 得到的比例高於洗牌組（αβ *p* < 0.001、α′β′ *p* < 0.01），從 RPN 得到的比例低於洗牌組（各 *p* < 0.05）；γ 與洗牌組相當。雄性連結體的兩個半腦同樣重現（圖 S1，**本庫未取得**）。

作者在這一段附了一個關鍵的機制說明：**由於一顆 KC 通常要它半數以上的爪同時收到輸入才會放電**（引 Gruntman & Turner 2013），所以「同時被活化的 FPN 連到同一顆 KC 的條數變多」會直接提高該 KC 在食物氣味下放電的機率。

#### 3.3 氣味面板與全 KC 族群的表徵（圖 2）

氣味面板共 12 種單分子氣味，分三組各 4 種：食物（EA 乙酸乙酯、PA 乙酸戊酯、EH 己酸乙酯、Ace 丙酮）、繁殖（cVA、Fa 法尼醇、MP 棕櫚酸甲酯、ML 月桂酸甲酯）、其他（BB 丁酸丁酯、Hex 1-己醇、Non 2-壬酮、Pyr 吡咯烷）。另有礦物油作為溶媒對照。**分組的依據在正文裡沒有明說，但作者釋出的程式碼把三組的變數分別命名為 `FOODODORS`、`MATINGODORS`、`DANGERODORS`**（見第五節第 14 條）。

在表現全部 KC 的果蠅身上（OK107-Gal4），把每種氣味的 KC 族群反應向量投影到前兩個主成分上，食物氣味已經與繁殖、其他兩組分開（圖 2E，該隻 *n* ＝ 195 顆 KC）。正式檢定用 PERMANOVA（歐氏距離），合併 *p* < 0.001；線性分類器的合併 *p* < 0.01。

#### 3.4 分型造影：αβ 最清楚、α′β′ 其次、γ 沒有（圖 3A–3C）

PERMANOVA：αβ 合併 *p* < 0.001、α′β′ 合併 *p* < 0.01、**γ 合併 *p* ＝ 0.31**（圖 3B）。線性分類器：αβ 合併 *p* < 0.001、α′β′ 合併 *p* < 0.01、**γ 合併 *p* ＝ 0.14**（圖 3C）。

**圖 3C 把每一隻果蠅的 *p* 值都印了出來，而它們值得單獨看**：全 KC 組為 0.08、0.05、< 0.01、0.31、0.23；αβ 組 0.17、0.06、0.04、0.04、0.03；α′β′ 組 0.17、0.13、0.01、0.23、0.31；γ 組 0.09、0.29、0.38、0.87、0.07。也就是說，**單隻果蠅就達到 0.05 的比例是：αβ 3/5、α′β′ 1/5、全 KC 1/5、γ 0/5**。論文自己寫了「並非所有個別果蠅都顯著高於洗牌對照，但牠們的表現通常落在洗牌分布的上四分位」。本頁用論文指定的 Mudholkar-George 法把這些 *p* 值重算一次，得到 αβ 0.0006、α′β′ 0.0076、γ 0.1359——**與圖上印的 "p < 0.001"、"p < 0.01"、"n.s. (p = 0.14)" 完全對得上**，可作為本頁判讀圖 3C 的驗證。

#### 3.5 分離來自振幅，不是來自「換一批細胞」（圖 3D、3E）

改用餘弦距離（只看反應樣式、不看幅度）重做 PERMANOVA，**三型 KC 全部不顯著**（圖 S3C，本庫未取得）。作者因此轉而比較振幅與編碼水準：

- **平均反應強度**（有反應的 KC 的平均 ΔF/F₀）：只有 αβ 的食物氣味顯著高於非食物；α′β′ 與 γ 不顯著。**本頁由作者釋出的軌跡資料重算**（見下方方框）得五隻平均 αβ **0.179 對 0.132**、α′β′ **0.471 對 0.484**、γ **0.116 對 0.118**——**後兩型的方向其實是食物略低。**
- **平均編碼水準**（有反應的 KC 佔錄到的 KC 的比例）：αβ 與 γ 都是食物顯著較高（兩者 *p* < 0.05），α′β′ 不顯著（論文認為可能受一隻離群果蠅影響，該隻「造影時沒有異常」）。本頁重算：αβ **0.156 對 0.109**（*p* ＝ 0.016）、α′β′ **0.291 對 0.210**（*p* ＝ 0.050）、γ **0.096 對 0.070**（*p* ＝ 0.028）。

> **本頁的數值是怎麼來的（2026-12-08 驗收輪之後改用這個方法）。** 圖 3D、3E 與 4D 的數值原本是從圖上像素量測的；驗收時發現圖 4D 的食物組被量低了（αβ 量成 0.82，實為約 1.03——重疊的圓點被漏掉）。由於作者把**原始軌跡與產圖程式碼都公開了**，本頁改以**自行實作作者程式的計算邏輯**重算（讀 `traces.py`、`figure_3D.py`、`figure_3E.py`、`figure_4D.py` 之後另寫一份等價的程式；**沒有執行作者的程式**，下載物一律只讀）。重算的 *p* 值與圖上星號逐格吻合（3E：0.016 `*`／0.050 `ns`／0.028 `*`；4D：0.0027 `**`／0.29 `ns`／0.61 `ns`），**唯一的例外是圖 3D 的 αβ**（見第五節第 20 條）。

兩者相乘的結果是 αβ 在食物氣味下的族群反應向量更長（圖 S3D，*p* < 0.01）。

#### 3.6 模型：三種接線邏輯的分類正確率（圖 4A–4C）

本頁對圖 4C 逐點做像素量測（校正用 y 軸的四個刻度），得到下表（完整版見「表」一節的表 3）：

| | hemibrain | 非均勻隨機 | 均勻隨機 |
|---|---:|---:|---:|
| PN 層 | 0.678 | — | — |
| αβ | **0.695** | 0.687 | 0.678 |
| α′β′ | 0.676 | 0.692 | 0.693 |
| γ | 0.649 | 0.687 | 0.674 |

三件事同時成立：(1) **αβ 是唯一一型「照連結體接」勝過兩種隨機接法的**；(2) α′β′ 與 γ 剛好相反，照連結體接反而比兩種隨機接法差（γ 最明顯）；(3) 兩種隨機接法本身都明顯高於 0.5 的機率水準，作者據此認為同一生態類別內的氣味在 PN 層就已經相關。作者另指出 αβ（0.695）勝過 PN 層本身（0.678），所以這個轉換發生在 PN 之後。

#### 3.7 分類沒有犧牲辨識（圖 4D、圖 S4）

先看實測：圖 4D 比較「食物氣味彼此之間的歐氏距離」與「非食物氣味彼此之間的歐氏距離」。αβ 是食物組的內部距離**較大**（本頁由原始軌跡重算：五隻平均 **1.03 對 0.63**，*p* ＝ 0.003，與圖上的 `**` 吻合），α′β′ 不顯著（**3.59 對 3.18**，*p* ＝ 0.29），γ 不顯著而且方向相反（**0.58 對 0.63**，*p* ＝ 0.61——差距只有 0.04，比本頁原先從圖上量到的 0.52 對 0.63 小得多）。這與直覺相反——食物氣味在物理化學性質上彼此比較相似（圖 S4A，引 Haddad et al. 2008）。

再看模型：隨機給每種食物氣味安正或負的價性，訓練分類器去辨認。**三型 KC 的正確率都超過 96%**（圖 S4B），KC 型別之間與接線模型之間的差異極小（論文寫「儘管有統計顯著性」）。作者的結論是：αβ 把食物氣味整體推離非食物氣味，並沒有壓縮食物氣味彼此之間的分辨度。論文自己補了一句限制：換成更大的氣味面板，辨識表現的差異可能就會浮現。

### 四、討論

**論文的四條主張，以及它們各自多強。**

1. **「兩型 KC 在不同連結體上都有一致的偏誤」**——這一條最強。它同時有雌性 hemibrain 與新發表的雄性連結體，兩者在連接數與權重比例上給出同向的答案，所以「這不是單一個體的特徵」「這不是性別二型的」兩句都站得住。**但要注意這兩句的證據是解剖層的；功能層全部只做雌蠅**，所以「雄蠅的 αβ 也把食物氣味分成一類」在本篇沒有證據。

2. **「αβ 與 α′β′ 的表徵支持生態分類，γ 不支持」**——中等強度。三種互相獨立的量度（PCA 目視、PERMANOVA、線性分類器）同向，這是好的；但每型只有 5 隻果蠅，而個別果蠅的 *p* 值顯示 α′β′ 的「顯著」幾乎完全來自一隻（見 3.4）。**γ 的陰性結論在本篇反而比 α′β′ 的陽性結論穩**：五隻的 *p* 值全部在 0.07 以上，兩種量度一致。

3. **「分離來自振幅而非反應樣式」**——強，而且是本篇最乾淨的一段。餘弦距離的陰性結果不是「沒做出來」，它是一個設計好的對照：同一批資料、同一個檢定，只換距離量度，結論就翻面。作者還補上了下游的論證（MBON 電學上緊緻、輸入大致線性相加，引 Hafez et al. 2023 與 [[s-takemura-2017-alpha-lobe-connectome]]），所以「總輸入量」是 MBON 讀得到的量。**本庫注意到這條論證與 [[s-hige-2015-individualized-mbon-tuning]] 的結果方向一致**：該篇量到 MBON 層的反應寬而且彼此高度相關，分類正確率從 KC 的約 1.00 掉到約 0.64——**也就是說，MBON 層保留的正是「總量」這一類粗的資訊，而不是 KC 層的細樣式。**

4. **「偏誤的取樣造成了 αβ 的分類能力」**——這是本篇標題那一句，也是最弱的一條。它完全靠模型，而模型的三種接線在 αβ 上的差距只有 1.7 個百分點（0.695 對 0.678），其中約一半由「各型 PN 的連結豐度不同」解釋（非均勻隨機 0.687）。**論文正文從頭到尾沒有給這三個數字，只寫 "clearly outperformed"。** 把統計與幅度分開看：統計上的三顆星來自 200 次模擬重複，重複次數可以任意加大；幅度則是 1.7 個百分點，而且是在一個**把六種實驗用過的非食物氣味換掉之後**的氣味集合上算的（見第五節第 12 條）。

**與庫內既有說法的關係。**

- **與 [[s-caron-2013-random-convergence]]：這是一個真正的矛盾，而不只是語氣差別。** Caron 2013 的摘要寫「不同類別的 KC 也不像是優先整合來自特定嗅小球組合的輸入」，本篇的圖 1D 正是這句話的反例。兩篇的虛無模型不同：Caron 2013 洗的是「同一顆 KC 上的輸入彼此的搭配」，**保留每個嗅小球的總頻率**；本篇洗的是「哪 9 型 PN 算作一組」，**不保留那 9 型的連結豐度**。所以本篇測到的偏誤，原則上可以由「FPN 這幾型本來就有比較多鈕扣」解釋——而這正是作者在建模型時承認、並另造一個「非均勻隨機」模型來處理的因素。**擋住這個解釋的是 γ 的陰性結果**：若只是豐度，γ 也應該看得到。本庫把這一條登記為未裁決矛盾，裁決的條件寫在 [[syn-contradictions]]：**把本篇的 FPN／RPN 分組原樣套進 Caron 2013 那種「保留嗅小球頻率」的洗牌，或反過來把 Caron 2013 的七種分組套進 hemibrain**，兩個方向都不需要新實驗。
- **與 [[s-li-2020-mb-connectome]]：方向一致，而且互相補強。** Li 2020 在 hemibrain 上找到的偏離正是「KC 型別 × 嗅小球」的交互作用（α/β 與 α′/β′ 偏重少數嗅小球，最顯著的是 **DP1m 與 DM1**；γ 的分布比較平均）。**DP1m 與 DM1 兩型都在本篇的 FPN 名單上**，而 γ 在兩篇裡都是「看不出偏離」的那一型。這是兩篇獨立分析在同一份連結體上對上的一個具體交集。
- **與 [[c-sparse-coding]]：本篇把那一頁開頭的「5–15%」拆開了。** 本篇量到 αβ 約 10%、γ 約 7%，都在範圍內；**但 α′β′ 約 30%，是範圍上限的兩倍。** 這不是矛盾而是定義不同——庫內其他來源量的是全體 KC 或不分型的 KC，本篇量的是單一型別，而且分母是「這隻果蠅錄到的該型 KC」。該頁已補上一條陷阱。
- **與 [[s-hige-2015-individualized-mbon-tuning]]：本篇直接沿用它的兩件事**——5 秒的反應窗，以及「用試驗自助重抽訓練線性分類器」的作法。兩篇的 KC 造影都在細胞體、都用 GCaMP6f。

### 五、問題與限制

**1. 只用單分子氣味。** 論文自陳：自然界的氣味團多半是複雜混合物，本篇用單分子化合物定義 KC 的表徵。

**2. 沒有任何行為實驗。** 論文自陳：沒有檢驗這些表徵的行為後果，並建議未來以氣味類化實驗配合分型沉默來補。**這使「分類」這個詞在本篇只有表徵層的定義**（網路能不能形成可分離的表徵），沒有行為層的證據。

**3. 功能性資料全部來自雌蠅。** 論文自陳是技術原因，並明寫「性別的影響無法在本研究中處理」。注意本篇同時主張「這些偏誤不是性別二型的」——那是解剖層的主張，用的是雄性連結體。

**4. 每型 5 隻，而個別果蠅多數不顯著。** 圖 3C 的個別 *p* 值顯示單隻達到 0.05 的比例是 αβ 3/5、α′β′ 1/5、全 KC 1/5、γ 0/5。α′β′ 的合併 *p* < 0.01 由 {0.17, 0.13, 0.01, 0.23, 0.31} 合成。

**5. 三型 KC 的取樣完整度差三倍。** 本頁由 Zenodo 的 `traces/` 重建出每隻果蠅錄到的 KC 數（表 2）：αβ 平均 95.8 顆、α′β′ 98.4 顆、γ 98.8 顆、全 KC 183.4 顆。對照模型層的族群大小（887／337／697），**α′β′ 的取樣率約 29%，αβ 約 11%、γ 約 14%**。歐氏距離與分類器都在「維度＝錄到的細胞數」的空間裡操作，而三型的取樣率並不可比。論文沒有討論這一點。

**6. 連結體統計的洗牌不保留 PN 型別的連結豐度。** 洗牌組是從全部 PN 等機率抽同樣數量的神經元，所以「FPN 這幾型鈕扣比較多」這個與 KC 型別無關的性質沒有被保留。作者在模型那一側明白承認這個因素存在（並為此另造非均勻隨機模型），**但圖 1D／1E 的檢定沒有控制它**。γ 的陰性結果是目前唯一擋住「純豐度解釋」的對照。

**7. 模型的嗅覺輸入只覆蓋 50 個嗅小球中的一半，其餘設為 0。** 方法節寫「資料只涵蓋 23 個嗅小球，其餘 27 個的反應設為零」。**本頁由作者釋出的 `settings.py` 與 `hallem2006.csv` 逐一核對過這份名單**（把 `OR2GLOM` 的受體—嗅小球對照套到 50 型 `PNTYPES` 上，再與 csv 的 24 個受體欄求交集），結果是 **24 個有資料、26 個為 0**，不是論文寫的 23／27（詳見第 18 條）。有資料的 24 個是：DA3、DA4l、DA4m、DC1、DL1、DL3、DL4、DL5、DM2、DM3、DM4、DM5、DM6、VA1d、VA1v、VA5、VA6、VC3l、VC3m、VC4、VM2、VM3、VM5d、VM5v。**（2026-12-08 更正：本條原寫「被設為 0 的裡面包含費洛蒙通道（DA1、VA1v 等）」——DA1 確實為 0，但 VA1v 對應 Or47b，csv 裡有這一欄，所以 VA1v 有資料。）** 真正為 0 的費洛蒙通道是 DA1（Or67d，cVA 的通道）。

**8. 圖 4C 的統計是對模擬重複做的，不是對生物重複。** Kruskal-Wallis 的樣本是 200 次模擬重複（已由釋出的 `figure_4C.py` 確認 `REPEAT = 200`），誤差棒是這 200 次的標準差。**重複次數越多 *p* 值越小，但效果量不變**，而效果量只有 1–2 個百分點。

**9. 氣味的生態分組是指定的，不是測出來的。** FPN／RPN 的分法沿用 Zheng et al. 2022 並改動兩型；十二種氣味的三分法也由作者指定。論文沒有做「換一種分法結果會不會變」的敏感度分析。圖 3C 的洗牌對照雖然遍歷了所有「挑 4 種當食物」的分法，但那是檢定用的虛無分布，不是敏感度分析。

**10. 表 S1、S2、S3 本庫未取得，所以沒有一個實際的 *p* 值可以核對。** 正文與圖一律只給 `p < 0.05`／`p < 0.01`／`p < 0.001`，實際值全在表 S2。cell.com 對自動下載回 HTTP 403，本篇又查無 PMCID，依規則不繞過。

**11. 正文五處引用「Figure S1」，指的是三件不同的事**（突觸權重的定義、爪—鈕扣連接數的量法、雄性連結體兩半腦的重複驗證）。本庫未取得 S1，無法判斷這是一張多格圖還是引用失誤。

**12.（本頁稽核）模型用的「非食物」氣味組與實驗用的不是同一組，而論文說它「反映了實驗結果」。** 方法節寫「在實驗面板之外另加 8 種食物與 10 種非食物氣味，形成 12 對 12 的集合」——但實驗面板的非食物氣味有 8 種，8 ＋ 10 ＝ 18，不是 12。**作者釋出的 `settings.py` 解開了這個算術**：模型的非食物組只保留實驗面板中的 Hex 與 BB 兩種，**四種繁殖氣味（cVA、Fa、MP、ML）與另外兩種（Non、Pyr）全部被換掉**。所以圖 4C 的「食物 vs 非食物」與圖 3C 的不是同一個分類作業，而正文寫的是 "reflecting the experimental results (Figure 3)"。另外，`settings.py` 中模型用的 `BB` 取自 Hallem & Carlson 2006 的 **butyric acid（丁酸）**，而實驗面板的 BB 是 **butyl butyrate（丁酸丁酯）**——同一個縮寫在兩處指不同的化合物（本頁以 `hallem2006.csv` 的氣味欄與論文關鍵資源表的 CAS 號逐一比對）。**於是模型的 12 種非食物氣味裡，真正也出現在實驗面板的只有一種（Hex ＝ 1-hexanol）。**

**13.（本頁稽核）編碼水準的提升三型幾乎一樣大，而論文把它歸因於只有 αβ 才有的偏誤。** 論文寫「這些發現也顯示 FPN 到 αβ KC 的偏誤連結造成了這些細胞對食物氣味較大的反應強度與較高的編碼水準」。**較大的反應強度確實是 αβ 獨有的**（3.5），**但較高的編碼水準不是**：本頁由原始軌跡重算的食物／非食物比值是 αβ **1.44**、α′β′ **1.39**、γ **1.37**——γ 既沒有連結偏誤、也沒有分類能力，卻有幾乎相同的相對提升。論文自己在正文裡報告了「αβ 與 γ 的編碼水準都較高」，但在總結句把兩個量一起歸給 αβ 的偏誤。**只有「反應強度」這一項支持那個歸因。**

**14.（本頁稽核）釋出的程式碼把第三組氣味命名為 `DANGERODORS`（危險氣味），論文一律寫 "other"。** 那四種是 BB、Hex、Non、Pyr。若它們確實偏嫌惡，則本篇的「食物 vs 非食物」分離與「趨近 vs 嫌惡」分離在設計上分不開——而論文在討論節正好引用 [[s-hige-2015-individualized-mbon-tuning]]「MBON 的活動空間裡趨性與嫌惡性氣味的表徵有清楚的分離」來支持自己的解讀。**本庫不主張這兩者就是同一件事**（本篇沒有量過這 12 種氣味的價性），但論文沒有排除它，而排除它所需要的實驗（量這 12 種氣味的天生趨避）是現成的。

**15.（本頁稽核）方法節的造影參數與作者釋出的 metadata 對不上三處。** (a) 方法節寫「6 個 z 切面、間隔 2–3 µm」，而 `metadata.json` 的 20 隻果蠅中有 **7 隻的 z 間隔是 1.5 或 1.6 µm**；(b) γ 組的第五隻（`g4`）的三輪影像檔名都寫 `5zstep`，只取了 **5 個**切面；(c) 方法節寫「每隻果蠅訓練 1,000 個分類器」，而 `figure_3C.py` 的 `NUMCLASS = 50` 乘上氣味數，實際是 **550–600 個**。另外造影體積寫成 100 × 100 × 25 µm，而 6 個切面 × 2–3 µm 的跨度只有 10–15 µm，25 µm 無法由方法節的其他參數推出。

**16.（本頁稽核）每隻果蠅聞到的氣味不完全一樣，而且有一個氣味只有一次重複。** 由 Zenodo 的 `traces/` 清點：20 隻中有 **5 隻只有 11 種氣味**（`all2` 與 `apbp0` 缺 ML、`g0` 缺 MP、`g2` 與 `g3` 缺 Pyr），其餘 15 隻是 12 種。重複次數方面，處理後的軌跡裡每個氣味多半有 3 次（全體範圍 2–4 次），**唯一的例外是 `apbp2` 的 ML 只有 1 次**——而編碼水準的判定要求「至少兩輪」超過 4 個標準差，所以那一格對該隻果蠅必然被判為無反應。原始取像其實有更多殘缺的輪次（`metadata.json` 裡有只給 1、2、4、5、7、8 或 9 種氣味的輪次），**處理後的軌跡顯示這些殘缺輪已經被整理過**，所以這一條不是資料品質的問題，而是「每隻果蠅的氣味集合不同」這件事沒有被交代。本庫未取得表 S3，無法確認論文是否在補充資料裡寫了；正文與方法節沒有提。

**17.（本頁稽核）兩處版本號不一致。** 關鍵資源表寫 NAVis v1.10.0，參考文獻 60 寫 Version 1.11.0（Zenodo doi:10.5281/zenodo.18801093）。這一條是論文自身不一致，不需裁決。

**18.（本頁稽核）模型的輸入覆蓋範圍與論文寫的不同，而且被設為 0 的嗅小球裡有近一半的 FPN。** 本頁由 `settings.py`（`OR2GLOM`、`PNTYPES`、`FPNTYPES`、`RPNTYPES`）與 `hallem2006.csv` 逐一核對：

- **數目對不上。** 方法節寫「23 個有資料、27 個設為零」，實際是 **24 個有資料、26 個設為零**。差一個的原因可以指出來：csv 有 24 個受體欄，其中 **Or33b 沒有對應到 50 型 PN 裡的任何一個嗅小球**（所以不被使用），而 **Or35a 這一欄的同一組數值被同時指派給 VC3l 與 VC3m 兩個嗅小球**（`OR2GLOM` 裡兩列都寫 Or35a），於是 24 欄受體覆蓋到 24 個嗅小球。※ 推論：論文那個 23 可能是把 VC3l／VC3m 算成一個。
- **更要緊的是哪些被設為 0。** **9 型 FPN 裡有 4 型（DL2v、DM1、DP1m、VA4）的 OSN 輸入全部是零**，只有 DM2、DM3、DM4、VM2、VM3 這 5 型有真實的氣味反應；**8 型 RPN 裡也有 4 型（D、DA1、DC3、VC5）是零**，有資料的是 DC1、DL3、VA1d、VA1v。
- **影響。** 模型是本篇標題那句話（偏誤的取樣造成分類能力）的唯一證據，而模型裡「被偏誤多接到的那一組 PN」有 44% 根本不會被任何氣味驅動。**這個方向會讓偏誤的效果被低估**（真實的 FPN 輸入更多），所以它不推翻那 1.7 個百分點的差距，但它確實意味著模型層的數值不能當成偏誤效果的估計值。**論文沒有提這一點**，而正文形容三種接線的差距是 "clearly outperformed"。
- **這一條能被查出來，完全是因為作者公開了程式碼**（見第 10 條：補充表全部未取得）。

**19.（本頁稽核）同一張圖的 D 格與 E 格用的氣味集合不一樣，而論文沒有說。** 本頁自行重算時發現：`figure_3D.py` 與 `figure_4D.py` 都在分析前把溶媒對照（礦物油）移除，**而 `figure_3E.py` 沒有**——所以圖 3E 的「非食物」那一組**包含了礦物油**。這不是小事，因為油幾乎不引起反應，把它算進非食物組會壓低該組的編碼水準：

| 圖 3E 的平均編碼水準 | αβ 食物／非食物 | α′β′ | γ |
|---|---|---|---|
| **含油（＝論文的作法）** | 0.156／0.109，*p* ＝ 0.016 `*` | 0.291／0.210，*p* ＝ **0.0503** `ns` | 0.096／0.070，*p* ＝ 0.028 `*` |
| 移除油（與 D、4D 一致） | 0.156／0.109，*p* ＝ 0.016 | 0.291／0.215，*p* ＝ 0.081 | 0.096／0.075，*p* ＝ 0.047 |

**α′β′ 的「不顯著」是 0.0503，而 γ 的那顆星是 0.028——兩者都落在溶媒對照進出之間擺動的範圍裡。** αβ 幾乎不受影響。論文正文把 α′β′ 的不顯著解釋成「可能受一隻離群果蠅影響」，**而沒有提這個更簡單的因素**。

**20.（本頁稽核）圖 3D 的 αβ 標 `**`，而本頁依作者的程式邏輯重算得 *p* ＝ 0.012。** 0.012 落在 `*`（< 0.05）與 `**`（< 0.01）之間，依圖說自己的定義應該是一顆星。**本頁無法判定這是本庫實作與作者有細微差異，還是星號標錯**（`？待查`，要有表 S2 的實際值才能定案）——但值得注意的是，用同一份重算程式算出的圖 3E 三格（0.016／0.050／0.028）與圖 4D 三格（0.0027／0.29／0.61）**與圖上星號逐格吻合**，所以實作本身沒有系統性偏差。

**21.（本頁稽核）Wasserstein 重心用在哪幾格，方法節與圖說寫的不一樣。** 方法節寫「為了把 5,000 個洗牌分布的平均畫出來（**Figures 1C and 1D**），我們計算了 Wasserstein 重心」；而圖說裡用到重心的是 **(D) 的淺色方塊**與 **(E) 的陰影區**，**(C) 畫的是小提琴圖**（Wasserstein 距離的分布，不是重心）。這是單篇自身不一致，不需裁決。

### 六、未來

**論文自陳的方向。** 三件事：(1) 用自然的氣味混合物重做；(2) 補上行為——氣味類化實驗配合分型沉默，看三型 KC 在氣味導向行為中各自的角色；(3) 把「KC 型別在記憶形成與提取上的分工」（短期記憶主要靠 α′β′ 與 γ、長期記憶靠 αβ 與 γ，引 Davis 2023）與本篇的「KC 型別在氣味類別上的分工」連起來——作者點名兩個現成的接點：αβ 對飢餓果蠅持續追蹤食物氣味是關鍵的（Sayin et al. 2019），而 γ 是雄蠅求偶制約（把費洛蒙 cVA 與嫌惡經驗連起來）的核心（Keleman et al. 2012）。

**本庫關注的後續。** 第一，**那個矛盾可以用現成的資料裁決**，不需要新實驗：把本篇的 FPN／RPN 分組套進 [[s-caron-2013-random-convergence]] 的洗牌（保留每個嗅小球的總頻率），就能知道本篇測到的偏誤有多少是豐度造成的；反過來把 Caron 2013 的七種分組套進 hemibrain，就能知道 Caron 的陰性結果是真的沒有結構還是樣本不足。後者 [[s-caron-2013-random-convergence]] 的「未來」一節已經提過。第二，**本篇的原始資料與程式碼都公開**（Zenodo doi:10.5281/zenodo.21821328，資料 CC BY 4.0、程式碼 GPL-3.0+），本頁已經用它重建了表 S3 的 KC 數與造影參數；**剩下可以回填的是圖 3D／3E／4D 的實際數值**——本頁目前用的是像素量測，而那些數字就在 `traces/` 裡。第三，**庫內沒有任何一篇把「氣味的生態類別」與「學習」放在同一個實驗裡**。本篇量的是天真果蠅；[[c-odor-generalization]] 整頁講的是學會之後對相似氣味的類化，而「類化」與本篇的「分類」是兩個不同的東西——前者由學習造出來，後者在學習之前就在接線裡。

**尚未被回答的。** 本篇沒有回答「這個偏誤是怎麼長出來的」：是基因指定了哪幾型 PN 的鈕扣長在萼的哪一區，還是發育期的活動依賴修剪？本篇的 3.2 其實給了一個線索——**γ KC 的突觸後位點在空間上更靠近 RPN，卻沒有形成對應的連結偏好**，所以位置不是唯一的決定因素。這個線索在庫內沒有任何一篇接得上：**本庫 61 篇來源（含本篇）裡沒有任何一篇是以「萼部的 PN→KC 連結如何建立」為題的**（2026-12-08 驗收輪逐一看過 61 個 `title:` 並 `grep` 過「為什麼重要」一節；提到發育的幾篇都只是引用 KC 的譜系來源，例如 Lee et al. 1999 的三型依序產生）。

---

## 圖

### 圖 1：三型 KC 對食物氣味 PN 的取樣不同

![Figure 1：三型 Kenyon 細胞對食物氣味投射神經元的取樣不同](../../assets/chan2026-fig1.jpg)

<small>圖片出處：Chan, Kalle Kossio & Tavosanis. *Cell Reports* 45:117911 (2026)，Figure 1。© 2026 作者，CC BY-NC 4.0 授權（非商業用途可自由使用與散布）；全文見 [doi:10.1016/j.celrep.2026.117911](https://doi.org/10.1016/j.celrep.2026.117911)。</small>

> **原圖說（Figure 1）：** Distinct sampling of the FPNs by the three KC types. (A) In the MB calyx, over 2,000 KCs receive olfactory inputs from 50 types of uniglomerular olfactory PNs. KCs are divided into three main types based on their developmental origin and axonal projections into the α and β, α′ and β′, or γ lobes. Each KC has multiple dendritic claws: on average 5 for αβ and α'β', and 8 for γ KCs in the hemibrain connectome. Each claw receives input from a single PN bouton; thus, each KC integrates a combination of inputs from multiple PNs. (B) Reconstructed FPN (orange) and RPN (blue) axonal collaterals from the hemibrain connectome in the calycal volume (gray). The FPNs distribute their collaterals in the ventral-posterior region of the calyx, while the RPNs in the dorsal-anterior region. Orthographic projection, 3D axes scale bars, 10 μm. (C) The dots represent the Wasserstein distance between the presynapse distribution of the FPNs/RPNs (orange/blue) and the postsynapse distribution of each KC type for the hemibrain connectome. The light orange/light blue violin plot represents the distribution of Wasserstein distances between the shuffled FPN/RPN presynapses and the postsynapses of each KC type (see STAR Methods). For each KC type, statistical significance was assessed using a one-sided permutation test. *p < 0.05, **p < 0.01, ***p < 0.001. (D) Distribution of the number of connections from FPNs/RPNs (orange/blue) for each KC type. The darker dots correspond to the probabilities calculated from the hemibrain connectome (dots connected for visualization only); the lighter squares correspond to the typical distribution (Wasserstein barycenter, STAR Methods) for the shuffled FPNs/RPNs. For each PN group-to-KC type, statistical significance was assessed using a one-sided permutation test. (E) Distribution of synaptic input fraction from FPNs/RPNs (orange/blue) to αβ KCs, α'β' KCs, or γ KCs for the hemibrain connectome (solid line). The shaded region represents a typical distribution (Wasserstein barycenter, STAR Methods) for the shuffled PN-to-KC type input fraction. For each PN group-to-KC type, statistical significance was assessed using a one-sided permutation test.

**圖說中譯：** 三型 KC 對 FPN 的取樣不同。(A) 在蕈狀體的萼裡，超過 2,000 顆 KC 從 50 型單小球嗅覺 PN 接收嗅覺輸入。KC 依發育來源與軸突投射到 α／β、α′／β′ 或 γ 葉分成三大型。每顆 KC 有多隻樹突爪：在 hemibrain 連結體中，αβ 與 α′β′ 平均 5 隻、γ 平均 8 隻。每隻爪從單一個 PN 鈕扣接收輸入，所以每顆 KC 整合的是多條 PN 輸入的組合。(B) 由 hemibrain 連結體重建的 FPN（橘）與 RPN（藍）軸突側枝在萼的體積（灰）內的分布。FPN 的側枝分布在萼的腹後區，RPN 在背前區。正投影，三維軸比例尺 10 µm。(C) 圓點代表 FPN／RPN（橘／藍）的突觸前位點分布與各型 KC 的突觸後位點分布之間的 Wasserstein 距離（hemibrain）。淺橘／淺藍的小提琴圖是洗牌後的 FPN／RPN 突觸前位點與各型 KC 突觸後位點之間 Wasserstein 距離的分布。各型 KC 的顯著性以單尾排列檢定評估。*p < 0.05、**p < 0.01、***p < 0.001。(D) 各型 KC 來自 FPN／RPN（橘／藍）的連接數分布。深色圓點是由 hemibrain 連結體算出的機率（連線僅為視覺輔助）；淺色方塊是洗牌 FPN／RPN 的典型分布（Wasserstein 重心）。每一個「PN 組 → KC 型別」的顯著性以單尾排列檢定評估。(E) hemibrain 中 FPN／RPN（橘／藍）到 αβ、α′β′ 或 γ KC 的突觸輸入比例分布（實線）。陰影區是洗牌後「PN 組 → KC 型別」輸入比例的典型分布。每一個組合的顯著性以單尾排列檢定評估。

**解讀：** (1) **C 圖的數值正文一個都沒給。** 本頁逐點像素量測（以 y 軸的 0／5／10／15／20 µm 四段刻度校正）得到：αβ 離 FPN 約 **7.1 µm**、離 RPN 約 **14.7 µm**（差 7.6 µm）；α′β′ 約 **8.8** 對 **11.4 µm**（差 2.6 µm）；γ 約 **13.5** 對 **7.6 µm**（差 5.9 µm）。**三型的偏向幅度相差近三倍，而圖上只有「有星號／沒星號」兩種狀態。** (2) **這一張圖真正該看的是 E 而不是 D。** D 只顯示平均數移動了一點點；E 顯示的是分布形狀的差異，而那個差異大得多：αβ 的 RPN 那一格裡，**hemibrain 有 63% 的 KC 落在最低的那一個區間**（幾乎完全不收 RPN 輸入），洗牌只有約 20%；而在 FPN 那一格，hemibrain 的尾巴一路平坦地拉到 100%，洗牌在約 30% 之後就幾乎沒有了。**換句話說，真實連結體裡的 αβ KC 分成「吃很多 FPN」與「幾乎不吃 FPN」兩群，而洗牌版是單峰的。** 這件事沒有進入任何一個檢定——式 2 到式 7 比較的全部是**平均值**。 (3) **A 圖的圖說與方法節對不上。** 圖說寫「αβ 與 α′β′ 平均 5 隻爪」，方法節的隨機模型那一段寫「αβ 平均 5 隻爪、α′β′ 4 隻、γ 8 隻」。α′β′ 的爪數在同一篇論文裡有 5 與 4 兩個值（⚠️ 單篇自身不一致，不需裁決）。 (4) **C 圖是一個視覺陷阱。** 小提琴畫的是「洗牌組到該型 KC 的**各自距離**」的分布，而式 1 的檢定做的是「RPN 距離 − FPN 距離」這個**差值**的洗牌分布。**所以星號的有無沒辦法從圓點落在小提琴的哪裡讀出來**：α′β′ 與 γ 的四個實測點全部高於各自的小提琴主體，但一個是 n.s.、一個是 **。另外 E 圖**六格中有五格**的 y 軸有斷軸（斷點分別是 63、66、35、43、48；**αβ–FPN 那一格沒有斷軸**，y 軸從 0 連續畫到約 30），**柱高不能跨格目視比較**。 (5) **踩煞車：這三項檢定本身不能區分「αβ 偏好 FPN」與「FPN 這幾型本來就比較多連結」。** 洗牌組是從全部 PN 等機率抽同樣**數量**的神經元，不保留連結豐度——而作者在設計網路模型時明白承認「FPN 一般形成較多鈕扣」，並為此另造了「非均勻隨機」模型。目前擋住「純豐度」解釋的只有 γ 的 n.s.。

### 圖 2：KC 族群把食物氣味表徵成一個獨立的類別

![Figure 2：鈣造影設定與全 KC 族群的氣味表徵](../../assets/chan2026-fig2.jpg)

<small>圖片出處：Chan, Kalle Kossio & Tavosanis. *Cell Reports* 45:117911 (2026)，Figure 2。© 2026 作者，CC BY-NC 4.0 授權（非商業用途可自由使用與散布）；全文見 [doi:10.1016/j.celrep.2026.117911](https://doi.org/10.1016/j.celrep.2026.117911)。</small>

> **原圖說（Figure 2）：** KCs represent food odors as a distinct category. (A) A female fly expressing GCaMP6f and NLS-mCherry in KCs was immobilized to an imaging chamber, with cuticle and fat bodies removed at the posterior side of the head, exposing the KCs. The fly was then placed under a 25 × immersion objective at a two-photon microscope. Odor delivery was conducted via a nozzle positioned in front of the fly's antennae, with each odor presented for 2 s (gray) followed by a 45-s interval of clean air flow (black). The sequence of odors was administered in a pseudo-random order. (B) An example imaging plane averaged across time frames from an all-KCs fly. The NLS-mCherry (magenta) localized in the nuclei of the KCs provided the structural labeling for motion correction while the GCaMP6f (green) in the cytoplasm allowed the measurement of calcium activity. (UAS-NLS-mCherry, UAS-GCaMP6f/+;;OK107-Gal4/+. Scale bars, 10 μm). (C) Normalized fluorescence changes (ΔF/F0) of five KCs for a panel of 11 odors in a single trial. The gray shaded region indicates the 2-s odor delivery period. The vertical scale bars represent 0.5 ΔF/F0. (D) Normalized fluorescence changes (gray lines) of a single KC across three exposures to the odor 11-cis-vaccenyl acetate (cVA) and the averaged trace (black line). The gray shaded region indicates the 2-s odor delivery period. (E) Projections of the KC odor-representation vectors onto the first two principal components of the activity space of an all-KC fly (n = 195 KCs). The food, reproduction-related, and other odors are shown in orange, blue, and gray, respectively. The percentage of the explained variance is shown in brackets. All data presented in (C)–(E) are from the same fly.

**圖說中譯：** KC 把食物氣味表徵成一個獨立的類別。(A) 在 KC 中表現 GCaMP6f 與 NLS-mCherry 的雌蠅被固定在造影室中，頭部後側的表皮與脂肪體被移除，露出 KC。果蠅接著置於雙光子顯微鏡的 25 倍浸液物鏡下。氣味由位於果蠅觸角前方的噴嘴送出，每種氣味給 2 秒（灰），接著是 45 秒的淨空氣（黑）。氣味順序以偽隨機方式給予。(B) 一隻全 KC 果蠅的某個造影平面，跨時間幀平均。定位在 KC 細胞核的 NLS-mCherry（洋紅）提供移動校正用的結構標記，細胞質中的 GCaMP6f（綠）則讓鈣活動得以量測。（基因型 UAS-NLS-mCherry, UAS-GCaMP6f/+;;OK107-Gal4/+。比例尺 10 µm。）(C) 單一輪次中五顆 KC 對 11 種氣味面板的正規化螢光變化（ΔF/F₀）。灰色區間為 2 秒的氣味給予期。垂直比例尺代表 0.5 ΔF/F₀。(D) 單一顆 KC 在三次暴露於 11-順式-乙酸十八碳烯酯（cVA）下的正規化螢光變化（灰線）與平均軌跡（黑線）。灰色區間為 2 秒的氣味給予期。(E) 一隻全 KC 果蠅（*n* ＝ 195 顆 KC）的活動空間中，KC 氣味表徵向量在前兩個主成分上的投影。食物、繁殖相關與其他氣味分別以橘、藍、灰表示。括號內為解釋的變異百分比。(C)–(E) 的全部資料來自同一隻果蠅。

**圖說中譯的補註：** C 格最下方那一行氣味標籤本身帶著分組的顏色（橘＝食物、藍＝繁殖、灰＝其他、黑＝油），這是全篇唯一一處把**氣味標籤本身**著色來標出分組的地方（該格只有 11 種氣味 ＋ 油，缺 ML）。**圖 3A 也以點的顏色逐一標出全部 12 種氣味**，所以「唯一標出分組」要限定在「標籤著色」這個做法上（2026-12-08 驗收輪更正：原寫「全篇唯一一處把 12 種氣味的分組逐一標出來」，兩個限定詞都不成立）。

**解讀：** (1) **圖說自己寫 "a panel of 11 odors"，而正文寫「12 種單分子氣味」。** 這不是筆誤：本頁由作者釋出的 `metadata.json` 確認，20 隻果蠅中有 5 隻只聞到 11 種（這一隻缺的是 ML），其餘 15 隻是 12 種（見表 2）。方法節寫的是「每輪 10–12 種」。**三個數字各自為真，但論文沒有把它們連起來。** (2) **這張圖最該看的是 D，而它最容易被當成插圖略過。** 全篇的統計都建立在「跨輪次平均」與「把不同輪次的單細胞活動隨機混搭」之上，而 D 是唯一一張讓讀者看到輪次之間差多少的圖：三條灰線的峰值明顯不同：最高的約 **0.72**，次高的約 **0.48**（※ 從圖判讀），第三條與前兩條交疊、被黑色平均線壓住，分不出來。**所以能說的是「最高與次高差約五成」**，而圖說只寫 "generally consistent"。（2026-12-08 驗收輪更正：原寫「峰值從約 0.4 到約 0.7、差了約七成」，最低那一條其實量不出來。） (3) **E 圖的兩個主成分合起來只解釋 26.1% ＋ 21.0% ＝ 47.1% 的變異**，正文寫「已經沿著前兩個主成分清楚分開」。超過一半的變異不在這張圖上——這不是缺點（PERMANOVA 是在完整的高維空間裡做的），但它說明**為什麼不能只靠這張圖下結論**。 (4) **視覺陷阱：四個橘點在 PC1 上確實都落在灰／藍群的右側，但它們彼此之間也離得很開**（EH 在上、EA 在右下）。「食物氣味自成一類」在本篇的定義是「組間距離大於組內距離」，**不是「橘點聚成一團」**——事實上圖 4D 顯示 αβ 的食物氣味內部距離反而**比**非食物氣味內部距離大。 (5) **踩煞車：C 圖有「油」這一行，E 圖沒有。** 畫這一格的 `figure_2E_3A_S2.py` 顯示分析前會把溶媒對照移除（2026-12-08 驗收輪更正：原寫 `figure_3C.py`，那是畫 C 格的程式）。所以 E 圖沒有「零反應」的參考點，**圖上任何一點離原點多遠都不能解讀成「反應多強」**。

### 圖 3：αβ 與 α′β′ 支持食物／非食物的分類，γ 不支持

![Figure 3：分型造影與三種量度下的分類能力](../../assets/chan2026-fig3.jpg)

<small>圖片出處：Chan, Kalle Kossio & Tavosanis. *Cell Reports* 45:117911 (2026)，Figure 3。© 2026 作者，CC BY-NC 4.0 授權（非商業用途可自由使用與散布）；全文見 [doi:10.1016/j.celrep.2026.117911](https://doi.org/10.1016/j.celrep.2026.117911)。</small>

> **原圖說（Figure 3）：** αβ and α'β' KCs, but not γ KCs, support categorization into food and non-food odors. (A) Projections of KC odor-representation vectors onto the first two principal components of the activity space of a single fly of each KC type: a representative (median) fly was chosen based on its PERMANOVA p value (B, purple mark). Food, reproduction-related, and other odors are shown in orange, blue, and gray, respectively. The percentage of the explained variance is shown in brackets. Fly genotypes for each KC type are listed in STAR Methods and Table S3. (B) Individual p values for food vs. non-food odor representations grouping across KC types. Each point represents the p value from a PERMANOVA test based on the Euclidean distance measure computed for a single fly, grouped by the KC type along the y axis (from top to bottom: all, αβ, α'β', and γ KCs). The red dotted vertical lines indicate the typical significance thresholds of 0.01 and 0.05. The combined p values of all five flies per KC type were calculated using Mudholkar-George method (Table S2). The purple points represent the median fly of the respective KC type (shown in A). (C) Linear classifier performance on food vs. non-food odor categorization task. Each point represents the categorization accuracy for a single fly, grouped by the KC type along the x axis (from left to right: all, αβ, α'β', and γ KCs). The violin plots show the distributions of the accuracies for the shuffled odor groups, where odors were randomly assigned to either food or non-food groups. The dashed horizontal line marks the chance categorization accuracy. Statistical significance between a single fly and its shuffled control was assessed using a permutation test. The combined p values of all five flies per KC type, shown above the plot, were calculated using the Mudholkar-George method (Table S2). (D) Average response (ΔF/F0) of KCs to food (orange) and non-food (gray) odors for each KC type. Each pair of orange and gray dots represents the average response evoked by the food and non-food odors, respectively, for an individual fly (n = 5 flies per KC type). The red line shows the mean response strength across flies for each KC type. Statistical significance between food and non-food groups was assessed using a paired t test (Table S2). *p < 0.05, **p < 0.01, ***p < 0.001. (E) Average coding level of KCs for the food (orange) and non-food (gray) odors for each KC type. Each pair of orange and gray dots represents the average coding levels for the food and non-food odors, respectively, for an individual fly (n = 5 flies per KC type). The red line shows the mean coding level across flies for each KC type. Statistical significance between food and non-food groups was assessed using a paired t test (Table S2). *p < 0.05, **p < 0.01, ***p < 0.001.

**圖說中譯：** αβ 與 α′β′ KC 支持食物／非食物的分類，γ KC 不支持。(A) 各型 KC 中一隻果蠅的活動空間裡，KC 氣味表徵向量在前兩個主成分上的投影：代表性（中位數）果蠅依其 PERMANOVA 的 *p* 值挑選（B 圖的紫色標記）。食物、繁殖相關與其他氣味分別以橘、藍、灰表示。括號內為解釋的變異百分比。各型 KC 的果蠅基因型列於 STAR Methods 與表 S3。(B) 跨 KC 型別的「食物對非食物」表徵分組的個別 *p* 值。每個點代表單一隻果蠅以歐氏距離為量度的 PERMANOVA *p* 值，沿 y 軸依 KC 型別分組（由上而下：全部、αβ、α′β′、γ）。紅色虛線標出 0.01 與 0.05 這兩個常用的顯著性門檻。每型五隻果蠅的合併 *p* 值以 Mudholkar-George 法計算（表 S2）。紫色點代表各型的中位數果蠅（即 A 圖）。(C) 線性分類器在「食物對非食物」分類作業上的表現。每個點代表單一隻果蠅的分類正確率，沿 x 軸依 KC 型別分組（由左而右：全部、αβ、α′β′、γ）。小提琴圖顯示洗牌氣味組（把氣味隨機指派到食物或非食物組）的正確率分布。水平虛線標出隨機猜測的正確率。單一果蠅與其洗牌對照之間的顯著性以排列檢定評估。圖上方每型五隻果蠅的合併 *p* 值以 Mudholkar-George 法計算（表 S2）。(D) 各型 KC 對食物（橘）與非食物（灰）氣味的平均反應（ΔF/F₀）。每一對橘點與灰點代表單一隻果蠅由食物與非食物氣味引起的平均反應（每型 *n* ＝ 5 隻）。紅線為跨果蠅的平均反應強度。食物與非食物之間的顯著性以配對 *t* 檢定評估（表 S2）。*p < 0.05、**p < 0.01、***p < 0.001。(E) 各型 KC 對食物（橘）與非食物（灰）氣味的平均編碼水準。每一對橘點與灰點代表單一隻果蠅對食物與非食物氣味的平均編碼水準（每型 *n* ＝ 5 隻）。紅線為跨果蠅的平均編碼水準。顯著性以配對 *t* 檢定評估（表 S2）。*p < 0.05、**p < 0.01、***p < 0.001。

**解讀：** (1) **C 圖把每一隻果蠅的 *p* 值都印在柱子裡，這是全篇資訊量最大的一處，而正文只用一句話帶過。** 抄下來是：全 KC 0.08／0.05／< 0.01／0.31／0.23；αβ 0.17／0.06／0.04／0.04／0.03；α′β′ 0.17／0.13／0.01／0.23／0.31；γ 0.09／0.29／0.38／0.87／0.07。**單隻就達到 0.05 的比例是 αβ 3/5、α′β′ 1/5、全 KC 1/5、γ 0/5。** 本頁把這些值以論文指定的 Mudholkar-George 法重算，得到 αβ **0.0006**、α′β′ **0.0076**、γ **0.1359**，與圖上印的 "p < 0.001"、"p < 0.01"、"n.s. (p = 0.14)" 完全吻合——**這同時驗證了本頁對 C 圖的判讀是正確的**，也說明 α′β′ 的「合併 *p* < 0.01」是由四個不顯著的值（0.13、0.17、0.23、0.31）加上一個 0.01 合成的。 (2) **真正該停下來看的是 E 圖的 γ 那一格。** γ 的編碼水準在食物氣味下顯著較高（*），卻在 B 與 C 兩種量度下都完全沒有分類能力。本頁由原始軌跡重算的食物／非食物比值是 αβ 0.156/0.109 ＝ **1.44**、α′β′ 0.291/0.210 ＝ **1.39**、γ 0.096/0.070 ＝ **1.37**——**三型幾乎一樣。** 而論文的總結句把「較高的編碼水準」與「較大的反應強度」一起歸給 αβ 才有的連結偏誤。**只有反應強度那一項是 αβ 獨有的**（D 圖：αβ 0.179 對 0.132 顯著；α′β′ 0.471 對 0.484、γ 0.116 對 0.118，兩者都不顯著而且方向相反）。 (3) **E 圖的 α′β′ 那一格：五對點中有一對幾乎持平**（約 0.17 對 0.175，※ 從圖判讀），其餘四對都是食物較高。正文說這一格的 *p* ＝ 0.05「可能受一隻離群果蠅影響」，**但沒有指名是哪一隻，本庫無法確認是不是這一對**（表 S3 未取得）。 (4) **視覺陷阱：D 圖與 E 圖的 y 軸都是絕對值，而三型 KC 的絕對水準差很多**（反應強度 α′β′ 約 0.47、αβ 約 0.18、γ 約 0.12；編碼水準 α′β′ 約 0.25、αβ 約 0.13、γ 約 0.08）。這三組用的是**不同的驅動品系、不同的細胞、不同的錄到數**，**跨型別比較柱高沒有意義**；圖的設計把三型並排，很容易誘導讀者這樣做。 (5) **踩煞車：A 圖畫的是每型的「中位數果蠅」，不是平均。** 挑選依據是 B 圖的 *p* 值，圖說有寫。所以 A 圖三格的清楚程度差異，反映的是五隻中那一隻的表現，不是五隻的共識。

### 圖 4：模型——αβ 的偏誤取樣提升分類，而且沒有犧牲辨識

![Figure 4：三種接線邏輯的網路模型與食物氣味內部距離](../../assets/chan2026-fig4.jpg)

<small>圖片出處：Chan, Kalle Kossio & Tavosanis. *Cell Reports* 45:117911 (2026)，Figure 4。© 2026 作者，CC BY-NC 4.0 授權（非商業用途可自由使用與散布）；全文見 [doi:10.1016/j.celrep.2026.117911](https://doi.org/10.1016/j.celrep.2026.117911)。</small>

> **原圖說（Figure 4）：** Biased sampling of FPNs by αβ KCs enhances categorization into food and non-food odor groups. (A) The model consisted of an OSN layer, a PN layer, and a KC layer. The KCs layer linearly summed PN layer activity. All three KC types were present: αβ (dark green), α'β' (light green), and γ (brown). The LN and the APL neuron provided lateral and feedforward inhibition, respectively. (B) In the random-uniform connection model, each KC claw had an equal chance of connecting to one of the 50 PN types. In the random non-uniform connection model, each KC claw connected to a PN of a given type with a probability equal to the fraction of connections that PN type formed with all KCs in the hemibrain connectome. In both models, the number of claws of each KC was drawn from KC type-specific empirical distribution derived from the hemibrain connectome. (C) Linear classifier accuracy for categorization into food and non-food groups for the different KC types in the three connection models: the hemibrain (circles), the random non-uniform (diamonds), and the random uniform (triangles). Statistical significance was assessed using the Kruskal-Wallis test, followed by pairwise comparisons with Dunn's test and the Benjamini-Hochberg correction for multiple testing. *p < 0.05, **p < 0.01, ***p < 0.001. Data shown as mean ± SD. For clarity, not all significant pairwise comparisons were indicated; see Table S2 for the complete results. (D) Euclidean distances within the food group (orange) and within the non-food group (gray) from our functional imaging results for each KC type. Each pair of orange and gray dots represented the average Euclidean distance (ΔF/F0) between the food and between the non-food odor representations, respectively, for an individual fly (n = 5 flies per KC type). The red line indicates the mean distance across flies for each KC type. Statistical significance between the food and non-food groups was assessed using a paired t test (Table S2). *p < 0.05, **p < 0.01, ***p < 0.001.

**圖說中譯：** αβ KC 對 FPN 的偏誤取樣提升了食物／非食物的分類。(A) 模型由 OSN 層、PN 層與 KC 層組成。KC 層把 PN 層的活動線性加總。三型 KC 都在模型裡：αβ（深綠）、α′β′（淺綠）、γ（棕）。LN 與 APL 神經元分別提供側抑制與前饋抑制。(B) 在均勻隨機接線模型中，每隻 KC 爪等機率連到 50 型 PN 中的任一型。在非均勻隨機接線模型中，每隻 KC 爪連到某型 PN 的機率等於該型 PN 在 hemibrain 連結體中與全部 KC 形成的連結所佔的比例。兩個模型中，每顆 KC 的爪數都由 hemibrain 得出的、各型 KC 專屬的經驗分布抽出。(C) 三種接線模型（hemibrain 為圓、非均勻隨機為菱形、均勻隨機為三角）下，各型 KC 在食物／非食物分類上的線性分類器正確率。顯著性以 Kruskal-Wallis 檢定評估，之後以 Dunn 檢定做兩兩比較並以 Benjamini-Hochberg 法校正多重檢定。*p < 0.05、**p < 0.01、***p < 0.001。資料以平均值 ± 標準差呈現。為清楚起見，並未標出所有顯著的兩兩比較；完整結果見表 S2。(D) 由功能性造影結果得出的各型 KC 在食物組內（橘）與非食物組內（灰）的歐氏距離。每一對橘點與灰點代表單一隻果蠅中食物氣味表徵之間、以及非食物氣味表徵之間的平均歐氏距離（ΔF/F₀；每型 *n* ＝ 5 隻）。紅線為跨果蠅的平均距離。食物與非食物之間的顯著性以配對 *t* 檢定評估（表 S2）。*p < 0.05、**p < 0.01、***p < 0.001。

**解讀：** (1) **C 圖的十個數值正文一個都沒給，而這張圖是標題那句話的全部證據。** 本頁逐點像素量測（以 y 軸的 0.5／0.6／0.7／0.8 四段刻度校正）得到：PN 層 0.678；αβ **0.695／0.687／0.678**（hemibrain／非均勻隨機／均勻隨機）；α′β′ 0.676／0.692／0.693；γ 0.649／0.687／0.674。**αβ 的全部增益是 1.7 個百分點，而其中 0.9 個百分點由「各型 PN 的連結豐度本來就不一樣」這個與 KC 型別無關的因素拿走**（均勻 → 非均勻），只剩 0.8 個百分點歸給 KC 型別專屬的偏誤。論文寫的是 "clearly outperformed"。 (2) **真正該看的是 α′β′ 與 γ 那兩組：hemibrain 的接法比兩種隨機接法都**差**。** 論文用一句 "worse categorization performance" 帶過，但這對「偏誤的接線提升分類」是反例——**同一個偏誤在兩型 KC 上是有害的**。作者的詮釋是「結構化的連結只選擇性地嘉惠 αβ」，這個詮釋需要一個機制來說明為什麼同樣的結構在 α′β′ 上會減分，而論文沒有提出。 (3) **圖說寫 "Data shown as mean ± SD"，而那個 SD 是 200 次模擬重複的標準差，不是果蠅之間的差異。** 已由作者釋出的 `figure_4C.py` 確認（`REPEAT = 200`，誤差棒取 200 次重複的標準差）。 (4) **兩個視覺陷阱。** 其一，C 圖的 y 軸從 0.5 畫到 0.8，把 1–2 個百分點的差距放大成清楚的間隔，而三顆星來自 200 次模擬重複——**重複次數越多 *p* 越小，效果量不變**。其二，D 圖的 y 軸是 ΔF/F₀ 的絕對歐氏距離，α′β′ 的值（本頁重算食物 3.59、非食物 3.18）是 αβ（1.03／0.63）的三倍多，**但那只反映 α′β′ 的反應幅度大、錄到的細胞多**，不代表它的食物氣味分得比較開。 (5) **踩煞車：C 圖用的氣味集合與圖 3 用的不是同一組。** 作者釋出的 `settings.py` 顯示，模型的 12 種非食物氣味只保留了實驗面板中的 Hex 與 BB 兩種，四種繁殖氣味（cVA、Fa、MP、ML）與 Non、Pyr 全部被換成 Hallem & Carlson 2006 裡有資料的其他化合物。**正文寫 C 圖「反映了實驗結果（圖 3）」，這句話不能照字面讀**（見第五節第 12 條）。另外 D 圖的 γ 那一格方向與 αβ 相反（食物 0.58 低於非食物 0.63，*p* ＝ 0.61），論文沒有提；**但本頁要把幅度說清楚——差距只有 0.04，「方向相反」成立，份量很小。**

---

## 表

### 表 1：十二種氣味的生態分組（本頁依關鍵資源表、圖 2C 的標籤顏色與作者釋出的 `settings.py` 重製）

| 組別 | 縮寫 | 化合物 | 程式碼中的變數名 |
|---|---|---|---|
| 食物（food） | EA | 乙酸乙酯 ethyl acetate（CAS 141-78-6） | `FOODODORS` |
| 食物 | PA | 乙酸戊酯 pentyl acetate（CAS 628-63-7） | `FOODODORS` |
| 食物 | EH | 己酸乙酯 ethyl hexanoate（CAS 123-66-0） | `FOODODORS` |
| 食物 | Ace | 丙酮 acetone（CAS 67-64-1） | `FOODODORS` |
| 繁殖（reproduction） | cVA | 11-順式-乙酸十八碳烯酯（CAS 6186-98-7） | `MATINGODORS` |
| 繁殖 | Fa | E,E-法尼醇 farnesol（CAS 106-28-5） | `MATINGODORS` |
| 繁殖 | MP | 棕櫚酸甲酯 methyl palmitate（CAS 112-39-0） | `MATINGODORS` |
| 繁殖 | ML | 月桂酸甲酯 methyl laurate（CAS 111-82-0） | `MATINGODORS` |
| 其他（other） | BB | 丁酸丁酯 butyl butyrate（CAS 109-21-7） | `DANGERODORS` |
| 其他 | Hex | 1-己醇 1-hexanol（CAS 111-27-3） | `DANGERODORS` |
| 其他 | Non | 2-壬酮 2-nonanone（CAS 821-55-6） | `DANGERODORS` |
| 其他 | Pyr | 吡咯烷 pyrrolidine（CAS 123-75-1） | `DANGERODORS` |
| 溶媒對照 | oil | 礦物油 mineral oil（CAS 8042-47-5） | `CTRLODOR` |

> 化合物名稱與 CAS 號取自論文的關鍵資源表；分組取自圖 2C 標籤的顏色，並與 Zenodo 封包 `code/settings.py` 的三個常數逐一核對（完全一致）。**最右欄是論文正文裡沒有出現的資訊**：論文一律把第三組叫 "other"，而程式碼叫它 `DANGERODORS`（危險氣味）。各氣味的最終稀釋倍數在表 S1，**本庫未取得**。

### 表 2：二十隻果蠅的造影參數與錄到的 KC 數（本頁依 Zenodo 封包的 `metadata.json` 與 `traces/` 重建）

| 果蠅 | 驅動品系 | 輪次數 | 體積速率(Hz) | z 間隔(µm) | 氣味數 | 缺的氣味 | 錄到的 KC 數 |
|---|---|---:|---:|---:|---:|---|---:|
| all0 | OK107 | 3 | 0.98 | 3 | 12 | — | 166 |
| all1 | OK107 | 4 | 1.02 | 3 | 12 | — | 140 |
| all2 | OK107 | 3 | 1.00 | 3 | 11 | ML | **195** |
| all3 | OK107 | 3 | 0.85 | **1.5** | 12 | — | 240 |
| all4 | OK107 | 4 | 0.88 | **1.5** | 12 | — | 176 |
| ab0 | NP3061 | 3 | 0.98 | 2 | 12 | — | 73 |
| ab1 | NP3061 | 4 | 0.89 | 2 | 12 | — | 85 |
| ab2 | NP3061 | 4 | 0.92 | 2 | 12 | — | 129 |
| ab3 | NP3061 | 4 | 0.84 | **1.6** | 12 | — | 99 |
| ab4 | NP3061 | 3 | 0.84 | **1.5** | 12 | — | 93 |
| apbp0 | c305a | 3 | 1.02 | 3 | 11 | ML | 106 |
| apbp1 | c305a | 3 | 1.09 | 3 | 12 | — | 106 |
| apbp2 | c305a | 3 | 0.96 | 3 | 12 | — | 54 |
| apbp3 | c305a | 3 | 0.95 | **1.6** | 12 | — | 116 |
| apbp4 | c305a | **2** | 0.89 | **1.6** | 12 | — | 110 |
| g0 | GMR71G10 | 4 | 1.06 | 2 | 11 | MP | 102 |
| g1 | GMR71G10 | 4 | 0.88 | 2 | 12 | — | 79 |
| g2 | GMR71G10 | 3 | 0.91 | 2 | 11 | Pyr | 98 |
| g3 | GMR71G10 | 3 | 0.96 | 2 | 11 | Pyr | 103 |
| g4 | GMR71G10 | 3 | 1.03 | **1.5**（**只有 5 個切面**） | 12 | — | 112 |
| **合計／中位數** | | | **中位數 0.955** | | | | **全 KC 917；αβ 479；α′β′ 492；γ 494** |

> 由 `code/metadata.json`（輪次、速率、解析度、每輪的氣味索引）與 `traces/<果蠅>/traces.npz` 的陣列維度（第一維＝細胞數）重建並驗算。**本頁的驗算**：二十隻的體積速率中位數為 0.955 Hz，與方法節的「中位數 0.96 Hz」相符，範圍 0.84–1.09 Hz 也與方法節相同——**這兩項對得上，是本表可信的佐證**；而「6 個 z 切面、間隔 2–3 µm」那一句對不上（7 隻是 1.5 或 1.6 µm，g4 只有 5 個切面）。`all2` 的 195 顆與圖 2E 的 "*n* = 195 KCs" 相同，**可確認圖 2 的那隻果蠅就是 `all2`**。各型平均：全 KC 183.4、αβ 95.8、α′β′ 98.4、γ 98.8 顆。**重複次數**：處理後的軌跡裡每個氣味有 2–4 次重複（多數為 3 次），唯一的例外是 `apbp2` 的 ML 只有 1 次。**「氣味數」一欄不含溶媒對照（油）**；油在每隻果蠅都有，但分析前被移除。

### 表 3：圖 4C 的分類正確率（本頁像素量測重製，並補上論文沒有並列的差值）

| KC 型別 | hemibrain | 非均勻隨機 | 均勻隨機 | hemibrain − 均勻 | 非均勻 − 均勻 |
|---|---:|---:|---:|---:|---:|
| PN 層 | 0.678 | — | — | — | — |
| αβ | **0.695** | 0.687 | 0.678 | **+0.017** | +0.009 |
| α′β′ | 0.676 | 0.692 | 0.693 | −0.017 | −0.001 |
| γ | 0.649 | 0.687 | 0.674 | −0.025 | +0.013 |

> 量測方式：對 300 dpi 重繪的該頁做顏色分群，取每個標記連通區塊的質心，再以 y 軸 0.5／0.6／0.7／0.8 四個刻度的像素位置做線性校正。判讀誤差約 ±0.002。**最後兩欄是論文沒有並列的**：αβ 的全部增益 +0.017 中，有 +0.009 由「各型 PN 的連結豐度不同」解釋，只有 +0.008 歸給 KC 型別專屬的偏誤。隨機猜測的正確率是 0.5。

### 表 4：兩組 PN 的型別名單（本頁依方法節的表與作者釋出的 `settings.py` 重製）

| 組別 | 型別數 | 每半腦神經元數 | 型別 |
|---|---:|---|---|
| 食物氣味 PN（FPN） | 9 | 14–15 | DL2v adPN、DM1 lPN、DM2 lPN、DM3 adPN、DM4 adPN、DP1m adPN、VA4 lPN、VM2 adPN、VM3 adPN |
| 繁殖氣味 PN（RPN） | 8 | 22–23 | D adPN、DA1 lPN、DC1 adPN、DC3 adPN、DL3 lPN、VA1d adPN、VA1v adPN、VC5 adPN |
| 其餘 | 33 | — | 不屬於上面兩組的其他單小球 PN 型別 |

> 名單取自方法節的「Ethology-based grouping of PN types」表，並與 `code/settings.py` 的 `FPNTYPES`／`RPNTYPES` 逐項核對（完全一致，兩組互不重疊，且都是 `PNTYPES` 的 50 型之子集）。**本頁補上的第三列**：論文沒有說剩下的 33 型怎麼辦——它們既不是 FPN 也不是 RPN，但洗牌組是從**全部 50 型**抽的，所以它們是虛無分布的主要成分。**兩組的 PN 型別數與神經元數比例相反**（FPN 9 型只有 14–15 顆、RPN 8 型有 22–23 顆），引用「九型對八型」時要記得神經元數是 14–15 對 22–23。本庫 [[s-li-2020-mb-connectome]] 指認的兩個偏離最強的嗅小球 **DP1m 與 DM1 都在 FPN 名單上**。

---

## 相關

- [[numbers]] — 本篇貢獻了 Wasserstein 距離（六個值）、三型 KC 的編碼水準與反應強度、圖 4C 的十個分類正確率、二十隻果蠅的造影參數與 KC 數，以及 FPN／RPN 的型別與神經元數
- 主題：[[t-stereotypy-to-individualization]]
- 概念：[[c-sparse-coding]]、[[c-odor-generalization]]、[[c-connectome-model]]、[[c-valence-coding]]
- 實體：[[e-kenyon-cell]]、[[e-hemibrain]]、[[e-hallem-carlson-2006]]、[[e-gmr71g10-gal4]]、[[e-navis]]、[[e-mushroom-body]]、[[e-apl-neuron]]、[[e-gcamp]]、[[e-ok107-gal4]]、[[e-c305a-gal4]]、[[e-projection-neuron]]
- 綜述：[[syn-contradictions]]、[[syn-changelog]]
- 來源：[[s-caron-2013-random-convergence]]（本篇正面挑戰的對象）、[[s-li-2020-mb-connectome]]、[[s-hige-2015-individualized-mbon-tuning]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-aso-2014-mb-architecture]]、[[s-barnstedt-2016-kc-cholinergic]]、[[s-ganguly-2024-visual-inputs-to-kc]]、[[s-minnick-2026-untrained-connectome]]
- 待開頁面：`c-odor-categorization`（氣味的生態分類，只有本篇使用）、`e-male-cns-connectome`（雄性中樞神經系統連結體：**2026-12-08 回查，來源頁只有本篇實際使用**，但本庫自己已在 [[e-mbon-gamma1pedc]] 與 [[e-mbon-gamma2alpha1]] 兩頁用 MaleCNS **v1.0** 查過傳遞物質——與本篇的 v0.9 不是同一版；依「本庫實際會用到它的資料」這一條其實已過門檻，但內容會與 [[e-hemibrain]] 大量重複，等第二篇來源使用再開）、`e-np3061-gal4`（αβ 驅動品系）、`c-wasserstein-distance`、`c-permanova`、`e-220a-olfactometer`、`e-ants-registration`

## 出處

Chan, I.C.W., Kalle Kossio, F.Y., and Tavosanis, G. (2026). Biased connectivity shapes food odor categorization in the *Drosophila* mushroom body. *Cell Reports* **45**, 117911. https://doi.org/10.1016/j.celrep.2026.117911

資料與程式碼：Chan, I.C.W., Kalle Kossio, F.Y., and Tavosanis, G. (2026). Data and code for "Biased Connectivity Shapes Food Odour Categorisation in the *Drosophila* Mushroom Body". *Zenodo*. https://doi.org/10.5281/zenodo.21821328（資料 CC BY 4.0；程式碼 GNU GPL v3.0 或更新版）

**本篇為 CC BY-NC 4.0 開放取用。** 本頁的四張圖擷取自原文，依該授權於非商業的教學與評論目的重製與散布，每張圖下方標明出處與授權。全文請至 https://doi.org/10.1016/j.celrep.2026.117911 免費閱讀。**本篇查無 PMCID**（PMID 42789392），所以沒有 PMC 連結。
