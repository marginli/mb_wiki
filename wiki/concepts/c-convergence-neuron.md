---
title: 匯聚神經元（convergence neuron, CN）
created: 2026-12-04
updated: 2026-12-20
tags: [concept, active, cross-domain]
confidence: medium
---

# 匯聚神經元（convergence neuron, CN）

**同時收到蕈狀體輸出神經元（MBON）與側角神經元（LHN）兩邊輸入的神經元。** 這個名字是 [[s-eschbach-2021-learned-innate-valence-integration]] 在果蠅幼蟲上造的（原文："Collectively, we call the neurons that receive LHN and MBON input, 'Convergence Neurons' (CNs)"），用意是指認「學來的價值」與「天生的價值」在哪裡合流。它不是一個解剖部位，是一個**輸入條件**。

## 怎麼判定

判定要兩步，而第二步最常被略過。

**第一步：兩份下游名單。** [[s-eschbach-2021-learned-innate-valence-integration]] 在一隻一齡幼蟲的全腦電顯資料上，列出全部 MBON 的下游（圖 3a 寫 **167 對**，稱 MB2ON）與一條天生吸引氣味通路（嗅覺受體神經元 Or42a／Or42b → 投射神經元 PN42a／PN42b）在側角的全部下游（圖 3a 寫 **22 對**，稱 LHN）。「可靠連結」的門檻是左右兩側各至少 3 個突觸、合計至少 10 個。

**第二步：把兩份名單對起來，分三種形式**（原文圖 3a、3e；數字出自結果節）：

| 形式 | 是誰 | 數目 |
|---|---|---|
| (i) 側角神經元收到 MBON 的直接輸入 | LHN（論文為簡潔仍稱它們 LHN） | **14** |
| (ii) MBON 收到側角神經元的直接輸入 | MBON（正文只點名 MBON-m1；圖 3e 另可讀出 c1、o1、p1） | **4** |
| (iii) 既不是 MBON 也不是 LHN 的第三方細胞同時收兩邊 | MB2ON，命名為 **CN-1 至 CN-44** | **44** |

14 ＋ 4 ＋ 44 ＝ **62**。

> **前兩種形式的界定有層次差別。** 原文結果節正文與圖 3 圖說補充說明：**多數（Most；圖說寫 Some）**收 MBON 輸入的側角神經元同時也收其他側角神經元的可靠輸入，而**部分（some，例如 MBON-m1）**收側角輸入的 MBON 同時也收其他 MBON 的輸入，因此也算 CN（討論節更只寫「One MBON (m1) was also a CN」）；但全篇計數仍將全部 `14 + 4 + 44 = 62` 一併列為匯聚點／CN。
>
> **62 這個數字的單位，論文自己寫得不一致。** 討論節寫「我們指認出**每半腦 62 顆**神經元」（62 neurons per brain hemisphere），圖 3a 以「對」計（167 對、22 對）；但摘要寫「多種匯聚神經元**型**」（multiple convergence neuron types），結果節（MBON-m1 行為段末）寫「另外 10 **型**相似、部分冗餘的 CN」（討論節則寫 `a population of 10 CNs`）。幼蟲連結體裡每個被命名的 CN 就是每側一顆，所以兩種讀法在本篇重合；**要跨到成蟲去比時，「型」與「顆」就不能混用**（成蟲一型常有多顆）。本庫先前一律寫「型」，依原文討論節的用字應寫「顆（每半腦）」。⚠️ 單篇自身用語不一致，不需裁決。

**還有一個獨立的判定：價值的預測。** 作者結合上游 MBON 的傳遞物質標定（Eichler 2017）、圖 2 光活化測得的行為價值標籤，以及突觸數比例門檻（「相關的 MBON 輸入至少佔這顆細胞總輸入的 5%」），替一部分 CN **預測**它代表正價值還是負價值。論文對 5% 門檻只給了「為了讓預測穩健」一句理由，沒有交代為什麼是 5%。**這一步是未在 CN 身上實測、由上游 MBON 價值與連結推得的預測。**

## 庫內的用法

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-eschbach-2021-learned-innate-valence-integration]]（幼蟲） | 造這個詞，並用它算三件事：(1) 依上述兩步把 62 顆點出來；(2) 依 5% 門檻預測價值，挑出正價值子集；(3) 在該子集裡選兩型做鈣成像與行為操作 | **正價值子集（圖 3f 藍箭頭）的解剖條件為**：從推動靠近的興奮性 MBON（8 型推動靠近中僅 2 型興奮性，點名 MBON-e1）收興奮**並**從推動走開的抑制性 MBON 收抑制，**或**只收多型抑制性負價值 MBON 輸入（側角輸入的興奮性則僅於 MBON-m1 與 CN-33 兩型由鈣成像間接推得）。**子集大小論文有兩種算法**（結果節寫「另外 10 型」含 MBON-m1 即 11，討論節寫 10 顆族群），本庫從圖 3f 數出 11 個箭頭。**62 顆中有 18 顆（與正價值子集有重疊，例如 CN-33）亦為回饋神經元**（原文對 n = 18 是否含間接回饋前後不一，見該來源頁 §五.7(l)；同團隊前作 [[s-eschbach-2020-recurrent-mb-feedback]] 另提供 CN-33〔該篇名 `FAN-7`〕與 MBON-m1 作為回饋神經元的電生理與光遺傳證據）。功能驗證只到 **MBON-m1 與 CN-33 兩型**，鈣成像每組 6–12 隻幼蟲 |
| [[s-zimmerman-2026-larval-mb-laterality]]（幼蟲） | 不重新定義，直接用這個標籤替自己的量測定位：原文寫 MBON-m1「被刻畫為『匯聚神經元』而不是典型的 MBON」（引該篇文獻 21、31、32，其中 31 即 Eschbach 2021），然後量它對單側氣味刺激的反應 | **結果與這個標籤的直覺相反**：m1 離感覺周邊多達 5 個突觸，卻忠實保留刺激的側別（圖 3G 的方向是對側 > 同側）。作者的調和方式是：**那些自己收雙側 Kenyon 細胞（[[e-kenyon-cell]]，KC）輸入的 MBON（h1/h2 與 k1，分別以 1 跳與 2 跳連到 m1）很可能釋放抑制性的 GABA 與麩胺酸**，所以 m1 的主要興奮性輸入仍以**單側（unilateral）**為主——混合的那部分是用來「扣分」的，不是用來「加總」的。原文的用字是「這種安排讓像 MBON-m1 這樣的匯聚神經元能整合多模態與多區室的訊號」 |
| [[s-wang-2026-sp-convergence-divergence]]（成蟲） | 不用「匯聚神經元」這個詞，改造一個新詞 **上原腦內在神經元（SP intrinsic neuron, SPIN）**，並把它從「挑出幾顆」擴成「定義一個族群」：以腦區位置（SMP／SIP／SLP／CRE 四區）加突觸比例（> 85% 落在四區內）的機械門檻圈出 **1,411 顆**（hemibrain 右半腦；FlyWire 全腦為 2,844 顆：右 1,479 ＋ 左 1,365），再用突觸權重的 Shannon 熵（衡量輸入／輸出分散程度的資訊熵指標）去檢定它們是不是匯聚—發散結構 | **族群層次的證據第一次出現在成蟲身上**：SPIN 的突觸權重熵顯著偏離「標示線模型」（每個神經元只走單一通道，熵＝0）、「混合模型」（輸入輸出完全均勻混合，熵＝上限）與隨機重排模型，落在兩個極端之間（前兩者用單樣本 *t* 檢定、第三者用 z 檢定，hemibrain *P* 最大 `1.41 × 10⁻³⁶`、FlyWire *P* 最大 `5.98 × 10⁻³⁴`）；此外，全部 SP 相關神經元（非僅 SPIN）在 SP 內的突觸後位點比例對突觸前位點比例呈下凹二次曲線（hemibrain *R*² ＝ 0.67、FlyWire *R*² ＝ 0.63，曲線落在 `y = x` 下方）。**與 Eschbach 2021 的差別**：兩篇定義母群（62 顆幼蟲 CN vs 1,411／2,844 顆成蟲 SPIN）都用純解剖門檻，但 Eschbach 進一步以突觸來源（同時收 MBON 與 LHN）篩選並挑出正價值子集，而 Wang 2026 僅以腦區位置比例篩出 SPIN，因此多數 SPIN 未經驗證是否整合相反價值，且**本篇完全沒有功能性實驗**。另見 [[e-superior-protocerebrum]] |

> **為什麼只有兩篇幼蟲來源直接沿用「convergence neuron」一詞，成蟲來源則採別稱：** [[s-wang-2026-sp-convergence-divergence]] 在成蟲改稱 SPIN；[[s-yamada-2023-second-order-conditioning]] 寫 SMP353 與 SMP354「匯聚到 SMP108」，是描述解剖走向，不是這個術語；[[s-aso-2023-upwind-neurons]] 摘要寫「發散與匯聚的網路」（divergent and convergent networks），也是泛稱。**[[e-smp353-354]] 的頁名裡那個「匯聚神經元」是本庫自己的措辭，不是那兩篇的用詞**（見下面的陷阱）。

## 引用時的陷阱

1. **「匯聚區」與「匯聚神經元」是兩個尺度的東西。** [[s-aso-2014-mb-architecture]]／[[s-aso-2014-mbon-valence]] 講的是**腦區尺度**的重疊——光學顯微鏡下兩型細胞的末梢靠在一起，看不出有沒有突觸，作者自己用的動詞是 postulate；本詞講的是**單顆細胞**層級、以突觸數為門檻的輸入條件。兩者混用會把「末梢靠在一起」讀成「同一顆細胞收了兩邊」。[[e-lateral-horn]] 已記同一件事。
2. **本庫在成蟲頁面上借用了這個詞，而那幾篇論文沒有用它。** [[e-smp353-354]] 被本庫標題描述成「MBON 下游的第一層匯聚神經元」（註：[[e-smp108]] 本頁標題為「中繼神經元」，並未稱匯聚神經元）；實際上 [[s-yamada-2023-second-order-conditioning]] 證明的是 MBON-α1 →（SMP353／354）→ SMP108 → 多型獎賞多巴胺神經元（[[e-dopaminergic-neuron]]，DAN）這條兩跳路徑，並未檢查側角輸入。後續的 [[s-aso-2023-upwind-neurons]] 圖 3C 與 [[s-wang-2026-sp-convergence-divergence]] 圖 4B 已明確指出 **SMP353 同時接收大量側角輸入（28 型 LHON）與 2 型 MBON 輸入**，因此在結構條件上已符合「同時收 MBON 與 LHN」；但成蟲論文仍不使用幼蟲的 CN 稱呼，借用時宜註明。
3. **「匯聚」不等於「加總」。** [[s-zimmerman-2026-larval-mb-laterality]] 的 m1 就是反例：輸入來自多個區室與另一個腦區，而混合的那些輸入是抑制性的，所以整體仍然保留側別。寫「這顆細胞整合了兩邊，所以左右不分」是錯的推論方向。
4. **功能證據只有兩型，而且只有一型做過學習實驗。** [[s-eschbach-2021-learned-innate-valence-integration]] 的學習後反應下降只在 MBON-m1 量過，CN-33 完全沒做；而該篇圖 7 的模型圖題寫的是 CN-33。引用「學習改變匯聚神經元的興奮—抑制平衡」時要記住：**論文摘要的用字是「我們推測」**，該篇自己也承認沒有看到 m1 在嫌惡學習後被抑制。
5. **幼蟲的細胞名與成蟲的是兩套系統。** MBON-m1、CN-33、DAN-g1 這些名字不能對到成蟲的 MBON-γ1pedc>α/β 之類；論文沒有做逐一對應。
6. **MBON-m1 同時在兩層。** 它既是被讀出的 MBON（8 型推動靠近的其中一型），又因為收了側角與其他 MBON 的輸入而算 CN；它**還直接收 KC 的輸入**，而 CN-33 沒有。這個差別在「活化全部 KC」那一類實驗裡會造成不同的結果，不是兩型可以互相代表。

## 相關

- 解剖前提：[[e-lateral-horn]]、[[e-mbon]]、[[e-mushroom-body]]、[[e-larval-l1-connectome]]
- 被本庫借用這個詞的成蟲頁：[[e-smp353-354]]、[[e-smp108]]
- 概念：[[c-feedforward-inhibition]]、[[c-valence-coding]]、[[c-larval-chemotaxis]]、[[c-neurotransmitter-prediction]]、[[c-connectome-model]]
- 主題：[[t-innate-learned-integration]]、[[t-mbon-to-action]]、[[t-mbon-dan-feedback]]
- 來源：[[s-eschbach-2020-recurrent-mb-feedback]]、[[s-eschbach-2021-learned-innate-valence-integration]]、[[s-zimmerman-2026-larval-mb-laterality]]、[[s-wang-2026-sp-convergence-divergence]]
- 待開頁面：`c-innate-valence`、`e-cn-33`、`e-mbon-m1-larval`、`e-mb2on`
