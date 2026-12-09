---
title: 蕈狀體輸出神經元（mushroom body output neuron, MBON）
created: 2026-10-25
updated: 2026-12-10
tags: [entity, active, mb-learning]
confidence: medium
---

# 蕈狀體輸出神經元（mushroom body output neuron, MBON）

## 是什麼

讀取 [[e-kenyon-cell]]（KC）訊號、再把結果送出 [[e-mushroom-body]] 去影響行為的神經元。每型 MBON 的樹突佔據葉上的一個區室（[[c-mb-compartment]]），在那裡收 KC 軸突送來的訊號；同一區室裡另有一型 [[e-dopaminergic-neuron]]（DAN）調整這個「KC → MBON」突觸的強弱。MBON 以所在區室命名，例如 MBON-γ1pedc 的樹突在 γ1pedc 區室。

**清單有幾型：連結體把 22 型改成 34 型。** 光學顯微鏡時代的名單是 22 型（[[s-aso-2014-mb-architecture]]、Takemura et al. 2017）。[[s-li-2020-mb-connectome]] 在 [[e-hemibrain]] 裡找到其中除 **MBON08** 以外的全部（**MBON08 不在這隻果蠅裡**），並另外加上 **14 型「非典型」MBON**，最終是 **34 型 ＝ 20 型典型 ＋ 14 型非典型**，編號的聯集是 MBON01–MBON35 扣掉 MBON08。

| | 典型（typical） | 非典型（atypical） |
|---|---|---|
| 型數 | 20 | 14 |
| 定義 | 樹突幾乎全在蕈狀體葉內 | 樹突除了在葉內收大量 KC 輸入，還**延伸到葉外**的鄰近腦區 |
| 來歷 | 沿用舊名單 | **12 型由 Li 2020 首次描述**；另兩型（**MBON10、MBON20**）是把 Aso 2014a 描述過的細胞**由典型改判為非典型** |
| 輸出偏好 | 多投到蕈狀體**背側**的腦區（GABA 型有 83% 落在 CRE） | **6 型投到腹側**，特別是側副葉（LAL；GABA 型有 37% 落在 LAL、只有 11% 在 CRE） |

這 14 型非典型 MBON 是「學習的輸出怎麼接上運動」這條線的主角（見 [[t-mbon-to-action]]）：**典型 MBON 幾乎不往腹側去，而腹側正是下行神經元樹突所在。** 但 12 型是首次描述，意思是**還沒有 GAL4 品系可以單獨操作它們**，Li 2020 自己寫「no experimental data yet exists on their function(s) or physiology」。

**價值（valence）**：直接活化不同的 MBON，會讓果蠅靠近或走開。Hige 2015 與 Handler 2019 都引 Aso et al. 2014b 說明這件事；Hige 2015 另引該文說，一般而言 MBON 推動的行為方向，與同區室 DAN 傳遞的價值相反（例如懲罰 DAN 配推動靠近的 MBON）；這條通則在 Aso 2014b 原文只寫到「一般而言」，而且是依傳遞物質分組，有反例（見「已知的問題」）。而懲罰 DAN 放出的多巴胺，會讓同區室 KC→MBON 的突觸變弱（例：Hige 2015 的 γ1pedc，見下表）。因此學到「這個氣味不好」，就是把推動靠近的 MBON 對該氣味的反應壓低。

## 庫內誰用了它

| 來源 | 記錄的 MBON | 推動靠近或走開（依來源所引） | 怎麼量 | 看到什麼 |
|---|---|---|---|---|
| [[s-tomchik-2009-camp-dynamics]] | **未量 MBON** | — | — | 只量 KC 內部；KC→MBON 突觸是否改變，本篇無從回答 |
| [[s-hige-2015-heterosynaptic-plasticity]] | **γ1pedc**（舊名 MB-MVP2，R12G04-LexA 讓它帶綠色螢光蛋白 GFP，方便電極對準）；**α2sc**（R34B02-LexA）；**γ2α′1**（R25D01-LexA） | γ1pedc：靠近（引 Aso 2014b）。α2sc、γ2α′1：Hige 2015 未說明，？待查 | 活體全細胞膜片鉗（把玻璃電極接上細胞、直接量細胞內的電訊號）：記錄放電次數（尖峰數）與從突觸流進來的電流（興奮性突觸後電流，EPSC；其累積總量稱電荷，單位 pC） | γ1pedc：氣味配 DAN 一次，突觸長期變弱（長期抑制，LTD）；α2sc：要 1 分鐘的配對才變弱；在 γ1 區配對、讓 γ1 突觸變弱時，鄰區的 γ2α′1 不變 |
| [[s-handler-2019-dopamine-receptor-timing]] | **γ4**（主力；離體 VT026001-Gal4，在體 R53C03-LexA）；**γ2**（25D01-Gal4／25D01-LexA）、**γ5**（66C08-Gal4），兩者在補充圖 S3：？待查 | γ2：靠近；γ4、γ5：走開（皆引 Aso 2014b） | GCaMP6s（[[e-gcamp]]）量區室內樹突的鈣反應 | γ4：多巴胺在後→變弱，多巴胺在前→變強（雙向）；論文說 γ2、γ5 也有類似的雙向改變 |
| [[s-cohn-2015-coordinated-neuromodulation]] | **γ2、γ3、γ4、γ5**（品系名主文未寫） | 該篇未自行檢驗 | γ4 膜片鉗（EPSC）；成對 MBON 的 GCaMP6s；以 P2X2 單獨活化某一顆 MBON | 活體中 γ2/γ3 MBON 對氣味反應遠大於 γ4/γ5，離體時無差別；單獨活化本格 DAN 讓 MBON 增強；**活化任一 γ MBON 都改變各格 DAN** |
| [[s-ichinose-2015-reward-recurrent-circuit]] | **α1**（MB310C、MB323B；兩顆麩胺酸性細胞） | 未量，靠阻斷看記憶 | shibire^ts 阻斷、dTrpA1 活化、RNAi | 訓練與訓練後 1 小時需要它才有 24 小時記憶；活化它可代替糖；末梢緊貼 PAM-α1 樹突 |
| [[s-felsenberg-2017-re-evaluation]] | **V2 群**（MB052B，五型）、**γ2α′1**（MB077C、R25D01-LexA）、**MVP2**（MB112C） | 依延伸圖 1b：PPL1 支配格的 MBON 推動靠近 | 阻斷、離體光遺傳活化、活體 GCaMP | 消退需要 V2、再鞏固需要 γ2α′1；訓練後 γ2α′1 對 CS− 反應變大；阻斷 MVP2 兩者都不受影響 |
| [[s-felsenberg-2018-memory-extinction]] | **MVP2**（γ1pedc>α/β，GABA）、**M4β′**（β′2mp）、**M6**（γ5β′2a）（後兩者麩胺酸） | MVP2 靠近；M4β′、M6 走開（依該篇） | 活體 GCaMP 量樹突與軸突；電顯數突觸 | 消退後 MVP2 的嫌惡痕跡仍在，M6 樹突出現新痕跡；MVP2 → M6 為 16–17 個突觸、→ M4β′ 47 個 |
| [[s-aso-2014-mb-architecture]] | **葉上全部 21 型**（另有非典型的萼部 MBON-calyx，合計 22 型） | 本篇未測行為 | 解剖：對位到標準腦、MCFO 單細胞標記、Syt::smGFP-HA 判極性、抗 dVGluT／GAD1／ChAT 判傳遞物質 | 21 型共 34 顆（每側）；麩胺酸 7 型 8 顆、GABA 4 型 11 顆、乙醯膽鹼 8 型 13 顆、2 型未定；三型把軸突送回葉內，形成前饋網路 |
| [[s-aso-2014-mbon-valence]] | **22 型的篩檢**（31 條 split-GAL4，光遺傳用 25 條、覆蓋 22 型中的 20 型） | **本篇自己測**：25 條中 9 條顯著——走開 3 條全標麩胺酸 MBON，靠近 6 條全標 GABA 或乙醯膽鹼 MBON；16 條不顯著（含 MBON-α1、β2β′2a、β′1） | CsChrimson 光遺傳活化（未訓練、無氣味的四象限場地）；shibire<sup>ts</sup> 阻斷六種記憶作業；dTrpA1 活化看睡眠 | 2 小時嫌惡氣味與嫌惡顏色記憶需要 MBON-γ1pedc>α/β；獎賞記憶需要多型；24 小時長期記憶的讀出需要 V2 群整群；走開型促醒、靠近型促眠；**全篇沒有量任何 MBON 的生理反應** |
| [[s-eschbach-2021-learned-innate-valence-integration]] | **幼蟲**的 24 型 MBON（a1…q1，幼蟲自己的命名，不對應成蟲型別）；功能實驗集中在 MBON-m1（SS02163） | **該篇自己測**：15 個品系涵蓋 18 型——正價值（推動靠近）8 型：a1、b1、b2、d1、e1、g1、g2、m1；負價值（推動走開）6 型：a2、e2、h1、h2、i1、k1；無效果 4 型 | 三齡幼蟲光活化看轉彎與爬行速度；一齡幼蟲鈣成像（GCaMP6f）；電顯追出全部下游 | 負價值 MBON 多住在獎賞記憶的區室、正價值多住在懲罰記憶的區室；價值相反的 MBON 之間有 9 處側向抑制；下游共 167 對；MBON-m1 同時收側角輸入，嫌惡訓練後對 CS+ 的反應約剩三成（※ 從圖判讀） |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | **M4/6 群**（M6 ＝ MBON-γ5β′2a，另含 β′2mp、β2β′2a、β′2mp bilateral；MB011B 或 VT1211-GAL4）；**α′3 的 MBON**（MB027B） | M4/6：高活動把天平推向躲避（該篇圖 9，引 Owald & Waddell 2015）。α′3：Pribbenow 2022 未說明，？待查 | 行為（RNAi 後的 T 迷宮與理毛測驗）；GCaMP6f 量樹突與軸突；內生 GFP 標記的受體做 FRAP | 獎賞記憶需要 M4/6 上的 α5（立即）與 α1／α2／Dlg（3 小時），嫌惡記憶不需要；α′3 的熟悉度學習需要 α5 與 α2；重複給同一氣味十次後 α′3 的 MBON 反應降到約 0.07，同格 KC 不變 |
| [[s-yamada-2023-second-order-conditioning]] | **MBON-α1**（麩胺酸性）、**MBON-γ5β′2a**（SS01308） | 依該篇所引，獎賞記憶區室的 MBON 多為麩胺酸性 | 活體全細胞記錄 | 光活化 PAM-α1 配氣味後，MBON-α1 對該氣味的反應下降（補充圖 3-2，本庫未取得）；二階制約後 MBON-γ5β′2a 對 S2+ 的次閾值反應下降。**MBON-α1 是唯一不直接接到其他區室 DAN 的 MBON**（Yamada 2023 的句子，引 Li et al. 2020；⚠️ 2026-11-24 回查原文：[[s-li-2020-mb-connectome]] 寫的是「只有 **α1 區室**只有自我回饋」，唯一掛在區室上而不是 MBON 型，而且同一段寫 20 型典型 MBON 有 19 型、14 型非典型有 12 型會直接接到 DAN——另外 3 型根本不接任何 DAN，當然也不接別區室的，所以字面上的「唯一」過強） |
| [[s-aso-2023-upwind-neurons]] | **未記錄 MBON 本身**：光活化 MBON-α1（MB310C）與 MBON-α3（MB082C；離體鈣成像改用 G0239-GAL4），記錄下游的迎風神經元 UpWiN | 活化篩選中 MBON-γ2α′1（MB077B）與 MBON-γ3／γ3β′1（MB083C）達校正後顯著的迎風；MBON-α3（MB082C）只達未校正的顯著；MBON-α1（MB310C）無效果 | 活體全細胞記錄下游；離體 GCaMP6s；hemibrain 連結體 | MBON-α1（麩胺酸）抑制 UpWiN（17 顆中 4 顆），MBON-α3（乙醯膽鹼）興奮 UpWiN（11 顆中 3 顆）；兩者同時活化時相抵；連結體上 SMP354 收 MBON-α1 268 個、MBON-α3 319 個突觸 |
| [[s-huang-2024-dopamine-memory-dynamics]] | **γ1pedc>α/β、γ2α′1、α2sc、α′2、α3、α′3m** 六型（split-GAL4；阻斷與活化 γ1pedc>α/β 用 MB085C、阻斷 α3 用 MB093C） | 未逐型說明；MBON 對五種氣味都是放電上升，幅度與氣味價值無關（延伸圖 4g） | 頭固定、腳踩小球的活果蠅，電壓成像（pAce）量單次放電；TnT 阻斷、CsChrimson 活化 | 自發約 11–38 次／s（※ 從圖判讀）；電擊訓練後 γ1pedc>α/β、γ2α′1 對 CS+ 下降、約 1 小時恢復，α3 下降持續 24 小時以上；阻斷 α3 → 3 小時記憶消失；γ1pedc>α/β 對 PPL1-α3 的抑制性回饋閘控 α3 的長期改變 |
| [[s-li-2020-mb-connectome]] | **全部 34 型**（20 典型 ＋ 14 非典型），以 [[e-hemibrain]] v1.1 右半腦的形態與連結重新清點 | 本篇未測行為；傳遞物質 14 型非典型中只有 MBON10 是實測（GABA），其餘 13 型全是預測值（見 [[c-neurotransmitter-prediction]]） | 連結體：電顯重建的形態分群（NBLAST）＋ 逐一數突觸；傳遞物質在 **FAFB** 上用 Eckstein et al. 2020 的模型預測 | 清單從 22 型變 34 型（12 型首次描述、MBON08 不在這隻果蠅裡、MBON10 與 MBON20 由典型改判非典型）；下游以 10 突觸為門檻有約 1,550 顆神經元、其中約 600 顆收到**至少兩個 MBON 細胞型**的輸入（零模型預期 ~3,200 顆、只有 14% 收兩型以上）；20 型典型中 19 型、14 型非典型中 12 型直接接到 DAN（[[t-mbon-dan-feedback]]）；四型非典型 MBON 直接接到下行神經元 DNa03（[[t-mbon-to-action]]） |
| [[s-takemura-2017-alpha-lobe-connectome]] | α 葉的 MBON-α1、α2sc、α2p3p、α2sp（新型）、α3；前饋 MBON-β1>α、MBON-γ1pedc>α/β | 本篇未測價性；圖 8D 活化 PPL1-α3 引起趨近，作者以 DAN→MBON 的興奮解釋 | 電顯連結數；MBON-α1 以 GCaMP6s 鈣成像（離體）與活體全細胞記錄 | 每顆 MBON 在主分枝區收每顆經過的 KC 的突觸；**DAN 直接接到 MBON**（佔 KC 輸入 1.7–7.9%），在 α1 為慢速興奮、可引發放電；MBON 在葉內只有樹突、無輸出位點 |
| [[s-jiang-2021-heterogeneous-dopamine-model]] | **20 顆模擬 MBON，沒有型別、沒有名字**（純模型） | **由最佳化自行分派**：讀出權重 **W**^readout^ 正負不拘，正值對應趨近、負值對應迴避；分派結果見 S4 Fig | 不量測。MBON 的放電率由式 1 決定，價值是它們的一維線性讀出 | 一次聯結只改動少數幾顆（圖 3A 的十條範例中，測驗期約三條反應消失，其餘與制約時相當；※ 從圖判讀）。**S4 Fig 顯示 20 格裡有 5 格的 DAN 對正負 US 的反應差幾乎為 0**，而這 5 格的讀出權重從 −0.22 到 +0.40 都有 |
| [[s-hige-2015-individualized-mbon-tuning]] | 以 Aso 2014a 的 split-GAL4 一型一型裝 GCaMP5，活體量 10 個氣味的反應：**17 型／型別組合，涵蓋 22 型中的 19 型**，每型 5 隻 | **庫內唯一一筆 MBON 族群的生理學普查。** 三個結論：(1) MBON 反應寬、彼此高度相關，**而相關的分群與輸入 KC 型別、神經傳導物質、投射區都無關**；(2) 族群層次出現**負相關**（KC 那一層幾乎沒有），價性相反的兩群氣味離得最遠；(3) **同一型在不同個體之間反應不同**，而同一隻左右兩側幾乎相同。沒有品系可用的三型：β′2mp_bilateral、γ1γ2、γ4γ5 |
| [[s-owald-2015-mbon-activity-behavior]] | **三型水平葉末端的麩胺酸能 MBON**：M4β ＝ MBON-β2β′2a、M4β′ ＝ MBON-β′2mp、M6 ＝ MBON-γ5β′2a | **走開**（本篇自己量的，不是引別人）：活化三型造成躲避、阻斷把躲避翻成趨近 | 三個涵蓋範圍嵌套的 GAL4（R21D02 ⊃ VT1211 ⊃ R66C08）× shi<sup>ts1</sup>（行為）或 GCaMP6m（成像）；DenMark／Syd-1 定極性；anti-DVGlut 定傳遞物質；GRASP 看鄰居 | 樹突在葉內、輸出在葉外的 SMP 與 crepine。阻斷損害獎賞與嫌惡記憶的表現（九組全部顯著）。**討論指出垂直葉的輸出是膽鹼能（興奮）、水平葉是麩胺酸能且可能是抑制性的（引 Liu & Wilson 2013），所以「KC 的兩支分岔可能驅動不同的訊號模式」** |
| [[s-zimmerman-2026-larval-mb-laterality]] | **幼蟲**五型：MBON-c1（`SS01776`）、m1（`SS02163`）、i1（`SS01726`）、a2（`SS01417`）、h1/h2（`SS00894`）——品系全部出自 Eschbach 2021 的集合 | 直接引用 Eschbach 2021：m1 趨近、a2 躲避、h1/h2 躲避。**本篇沒有重做價值標定** | 一齡幼蟲突觸前鈣（`syt::GCaMP6s`），單側燒斷觸角神經後給單側氣味；三齡幼蟲隨機標記 CsChrimson、量分側轉彎率；另從幼蟲連結體數突觸前／後位點的左右分布 | **庫內唯一一筆逐型量 MBON 左右側別的來源。** 五型分出三種樣式：c1 同側 > 對側（\*\*）、**m1 對側 > 同側（\*）**、a2 同側 > 對側（\*\*）、i1 與 h1/h2 n.s.。**異質性不是從 KC 層繼承的**（KC 幾乎全同側），而由各型自己的投射樣式造成——a2 兩側軸突數相當卻有同側偏向，h1/h2 兩側都偏同側卻左右對稱。行為上，單側活化 m1 使同向轉彎下降得比對向多、a2 相反、h1/h2 無偏向 |
| [[s-ullah-2025-contradictory-memory]] | **β′2**（MB011B）、**β′1**（MB057B）、**γ1pedc>αβ**（MB112C） | **本篇沒有為這三型指派價性**（全篇只以阻斷輸出看記憶，沒有引用價性文獻來標它們推動靠近或走開） | 沒有量任何 MBON 的生理反應；只用 [[e-shibire-ts]] 在訓練後 24 小時升溫阻斷輸出 | P + R（先電後糖）的 24 小時提取需要 β′2 與 β′1（圖 3D，n ＝ 8、7、8；P ＝ 0.036、0.029）；R + P（先糖後電）需要 β′1 與 γ1pedc>αβ（圖 3H，n ＝ 9 與 10，P ＝ 0.027；n ＝ 6 與 6，P ＝ 0.004）。**MBON-β′1 是兩種訓練順序共用的唯一一型**。圖 3H 的 P ＝ 0.027 在圖上標成 `**`，按該篇圖例應為 `*` |
| [[s-barnstedt-2016-kc-cholinergic]] | 六組：MBON-β′2mp、MBON-β2β′2a、MBON-γ5β′2a、MBON-α′3ap＋α2sc、MBON-α′3ap＋α′3m、MBON-γ1pedc>αβ | 涵蓋麩胺酸性（走開）、膽鹼性、GABA 性三類 | 離體腦噴 1 mM 乙醯膽鹼到樹突，GCaMP6f 寬場成像，每組三個腦 | **六組全部有反應**，涵蓋五條主要葉。但沒有定量、沒有統計，而每組三個腦的幅度差距可達十倍以上 |
| [[s-charonitakis-2026-dishabituation-circuit]] | MBON 11（γ1pedc>α/β，`MB112C`）、16／17（α′3ap、α′3m，`MB027B`）、18（α2sc，`MB050B`）、8／9（γ3、γ3β′1，`MB110C`） | **該篇不以趨避分類，而以「促進習慣化」與「促進去習慣化」分成兩側**：11、16、17 在習慣化側，18、8、9 在去習慣化側 | **只有行為**（T 迷宮 PI）：shibire^ts1^ 沉默與 ChR2-XXL 光活化，沒有任何成像或電生理 | 沉默習慣化側的三組都廢掉習慣化；活化去習慣化側的兩組都（部分）恢復躲避。**同一群細胞被拆成功能相反的兩側，而兩側之間的交互作用只有連結體層級的假說**（圖 13） |
| [[s-manoim-2026-voltage-dependent-machr-b]] | **只有模型裡的兩顆抽象 MBON**：MBON⁺（媒介趨近）與 MBON⁻（媒介躲避），不對應任何實際型別 | MBON⁺ ＝ 靠近、MBON⁻ ＝ 走開（模型設定，引本篇參考文獻 14–17） | **完全沒有量 MBON**：700 顆 KC 前饋興奮這兩顆，可塑權重 w_i 設在 KC 鈕扣與 MBON 之間，DAN⁻ 另收 MBON⁺ 的興奮與 MBON⁻ 的抑制 | ⚠️ 圖 2A 圖說寫可塑突觸在 KC 與 **MBON⁻** 之間，正文與圖上的連線都是 **MBON⁺**（單篇自身不一致；本庫採正文與圖） |
| [[s-wang-2026-hunger-aggression-mbon11]] | **MBON11（＝ MBON-γ1pedc>α/β）** | 該篇不處理價性，處理的是「增益」：它把攻擊強度寫成「食物價值 × 增益」，而增益就是 MBON11 的膜興奮性 | 三條 split-GAL4 雙向光遺傳與熱遺傳；γ1-pedc 樹突鈣與 cAMP 成像；**活體全細胞記錄＋電流階注射**；連結體 | **本庫第一篇量到 MBON 的膜興奮性被內在狀態調節的來源。** 飢餓時放電率對電流的斜率 0.47、吃飽 0.35（*P* ＝ 5.00 × 10⁻³）。另由圖 3b 算出 MBON11 的輸出總量約 **7,653** 個突觸、排除 KC 後的輸入約 **4,036**（比值約 1.9，本庫相加，論文未給總和） |

數字（降幅、n、協定）見 [[numbers]] 與 [[c-kc-mbon-plasticity]]。

※ 推論：Handler 2019 的「γ2 MBON」與 Hige 2015 的 MBON-γ2α′1 可能是同一型細胞。依據是兩篇標記它用的都是 25D01 這段調控序列（Hige：R25D01-LexA；Handler：25D01-Gal4 與 25D01-LexA），而 Felsenberg 2017 延伸圖 6p 明說 R25D01-LexA 標 MBON-γ2α′1。不確定之處：同一段序列做成 GAL4 與 LexA 品系，標到的細胞不一定完全相同，GAL4 版本沒有人比對：？待查（見 [[e-mbon-gamma2alpha1]]）。同理，Handler 的「γ5 MBON」（66C08-Gal4）與 Felsenberg 2018 的 M6（R66C08-GAL4）用同一段序列，※ 推論為同一型（[[e-mbon-gamma5beta2a]]）。

**MBON 不只把結果送出去，也回頭影響 DAN。** Ichinose 2015（α1）、Cohn 2015（γ 葉）、Felsenberg 2017（V2、γ2α′1）、Felsenberg 2018（M4β′／M6 → γ5 PAM）、Huang 2024（γ1pedc>α/β → PPL1-α3 與 PPL1-α′2α2 的抑制）都有這類證據，見 [[t-mbon-dan-feedback]]。

## 已知的問題

- **逆向配對的結果兩篇不同。** Hige 2015 的 γ1pedc：先用光活化 DAN、再給氣味（即多巴胺在前），突觸不變；Handler 2019 的 γ4：多巴胺在前，突觸變強。兩篇的區室、DAN、製備、時間間隔都不同，本頁不裁決，見 [[syn-contradictions]] 1.1。
- **讀出方式不同，數值不能並排。** Hige 用電極量尖峰數與電荷（pC），Handler 用鈣影像的 ΔF/F（螢光相對基線的變化比例）。「降九成」與「ΔF/F 從 1.22 降到 0.42」不是同一種量。Huang 2024 用電壓成像量放電率（次／s），又是第三種量；它對 MBON 的偵測錯誤率最高每秒 1.7 次，對自發只有十幾次的 α′2、α′3m 不可忽略。
- **「推動靠近或走開」多數是引用 Aso 2014b**；Hige 2015、Handler 2019 都沒有自己檢驗所記錄 MBON 的行為效果。**回到 [[s-aso-2014-mbon-valence]] 原文，各型的證據層級並不相同**：單一型別就顯著的只有 MBON-γ4>γ1γ2（MB298B）、MBON-γ1pedc>α/β（只有 MB112C 一條，依 Aso 2014b 的方法只算「提示性」）與 MBON-γ2α′1（MB077B、MB090C 兩條）；**γ5β′2a「走開」只有 M4/M6 三型合併（MB011B）的證據**，單標子集的 MB210B、MB002B 不顯著；γ3 與 γ3β′1 沒有品系能分開，只能當一組。引用某一型的方向時要先查它屬於哪一級。
- **「與同區室 DAN 的價值相反」是通則，不是逐格成立。** Aso 2014b 原文寫的是「in general」，而且是**依傳遞物質**分組（麩胺酸＝走開；GABA、乙醯膽鹼＝靠近），不是依 DAN 群（PAM／PPL1）分。原文自己就有反例：γ3、γ3β′1 是 GABA 性 MBON、位在 PAM 支配的範圍，活化後推動靠近；同在 PAM 範圍的 MBON-α1（MB310C）與 MBON-β2β′2a（MB399B）活化後完全沒有偏好（中位數約 0）。所以「PAM 的格裡 MBON 推動走開」不能當成推論某一型方向的依據。
- **「某型 MBON 對某氣味的反應」在庫內幾乎都是雙側輸入下量的。** 唯一的例外是 [[s-zimmerman-2026-larval-mb-laterality]]（幼蟲），而它發現同一型 MBON 的同側與對側反應可以差到「同側只有約 2%、對側升到約 6–7% ΔF/F₀」（MBON-m1，※ 從圖判讀）。**所以「某型 MBON 的氣味反應」這個量在本庫其他頁都含有未分離的對側成分。**
- **MBON-m1 的「保留側別」方向與 MBON-c1 相反，而原文沒有寫出方向。** [[s-zimmerman-2026-larval-mb-laterality]] 的正文把兩型放在同一句、都說「幾乎完美地保留了刺激側別」；回查圖 3G，c1 是同側大於對側、**m1 是對側大於同側**。※ 推論（依該篇圖 3C、3D）：m1 的軸突跨過中線，而成像量的是突觸前鈣，所以「訊號出現在對側」是側別被保留、不是它對另一邊的氣味有反應。**引用這一型時一定要連方向一起寫。**
- **「傳遞物質決定推動方向」只在成蟲成立。** 成蟲（Aso 2014b）顯著推動走開的全是麩胺酸性。幼蟲（Eschbach 2021）推動走開的 6 型中有 GABA 性（h1、h2）與乙醯膽鹼性（a2）（※ 依該篇圖 3d 的符號推論，見該來源頁）。引用這條通則時要註明是成蟲。
- **「MBON」的定義是解剖的，不是功能的。** [[s-aso-2014-mb-architecture]] 的定義是「樹突在蕈狀體裡的神經元」，不分傳遞物質，也不管它是不是真的把訊號送出蕈狀體——其中三型的軸突其實送回葉內。另外，短名編到 MBON-22，但「21 型」不含第 22 個（MBON-calyx 樹突在萼部與柄，被歸為非典型），讀到「MBON-22」不要以為有 22 型葉上 MBON。**[[s-li-2020-mb-connectome]] 之後編號擴到 MBON35，而「非典型」在兩篇裡不是同一個意思**：Aso 2014a 的非典型指 MBON-calyx（樹突在萼部與柄），Li 2020 的非典型指「樹突有一部分在葉外」的 14 型，**MBON22（萼）在 Li 2020 被算進 20 型典型裡**。引用「幾型」之前要先確定用的是哪一篇的分類。
- **「非典型」沒有量化門檻，而這個分類撐著後面所有「典型 vs 非典型」的對照。** [[s-li-2020-mb-connectome]] 的圖 8 圖說寫「樹突只有一部分在葉內」，正文寫「除了在葉內收大量 KC 輸入之外還延伸到葉外」——兩種說法強度不同，而**論文沒有說突觸後位點在葉外的比例低於多少就算典型**。這不是吹毛求疵：三顆 MBON10 的葉外比例分別是 **69%、68%、50%**，第三顆剛好卡在一半。**如果 MBON10 被歸回典型，那麼「典型 20 型 vs 非典型 14 型」的所有對照（輸出腦區分布、下游匯聚的兩張直方圖、MBON→DAN 回饋表）分母全部要重算。** 引用「14 型非典型」時要知道它是一個沒有數值界線的分類。
- **非典型 MBON 的傳遞物質幾乎全是預測值。** 同篇圖 8 的 14 格裡只有 MBON10 畫實線（實測 GABA），其餘 13 格都是虛線（預測），**包含圖說直接稱為「the GABAergic MBON10 and MBON20」的 MBON20**（⚠️ 圖說把預測寫成事實，見 [[c-neurotransmitter-prediction]]）。這有實質後果：「非典型 GABA」那一欄 37% 的輸出落在側副葉，是「非典型 MBON 直通運動系統」的核心數字，**而那一欄其實只有一型是量到的**。
- **傳遞物質與葉的對應只是趨勢。** Aso 2014a 正文寫「乙醯膽鹼性在垂直葉、麩胺酸性在內側葉、GABA 性在交界」，但同篇表 1 的 MBON-α1、MBON-β1>α 是麩胺酸性而與 α 葉有關，MBON-γ2α′1 是乙醯膽鹼性而樹突有一半在 γ2（⚠️ 單篇自身不一致，見該來源頁第五節）。照字面當分類規則會出錯。
- **「推動靠近或走開」與「推動迎風」是不同的讀數。** Aso 2023：活化 MBON-γ2α′1 讓已經朝上風的果蠅維持朝向，活化 UpWiN 則讓果蠅主動轉往上風；兩者在迎風位移上都顯著，但運動策略不同。同一型 MBON 在二選一偏好上沒有效果（MBON-α1），不表示它對下游沒有作用。
- **有些品系有「第二條品系結果不一致」的前例。** Aso 2014b 表 2 記 MB093C 標 MBON-α3 並弱標 MBON-α′2，而該篇長期記憶（圖 10）與酒精記憶（圖 11）中，MB093C 與另一條 α3 品系 MB082C 的結果不一致，作者推測是非目標表現或遺傳背景不同。Huang 2024 阻斷 MBON-α3 用的正是 MB093C。
- **樹突沒變不等於輸出沒變。** Felsenberg 2018 的 M6：只訓練時樹突的 CS+／CS− 沒差別，軸突卻有；作者以 MVP2 的抑制性輸入落在 M6 樹突根部附近解釋。MBON 之間也互相連結（前饋抑制），一顆 MBON 的輸出可被別格改寫。
- **Huang 2024 的「長期」不是蛋白質合成依賴的長期記憶。** 該篇的「長期」指 MBON-α3 持續 3 到 24 小時的放電改變，沒有用蛋白質合成抑制劑、也沒有測數天的記憶（見 [[c-memory-consolidation]]）。
- **行為由多個區室合成。** Hige 只量 γ1pedc 一個區室就對照整隻果蠅的類化行為（學會躲一種氣味後，也躲相似的氣味）；Handler 也承認行為不只來自 γ4。

## 相關

- 細胞：[[e-kenyon-cell]]、[[e-dopaminergic-neuron]]；結構：[[e-mushroom-body]]
- 各型 MBON：[[e-mbon-gamma1pedc]]、[[e-mbon-gamma2alpha1]]、[[e-mbon-alpha2sc]]、[[e-mbon-gamma4]]、[[e-mbon-gamma5beta2a]]、[[e-mbon-beta2mp]]、[[e-mbon-alpha1]]、[[e-mbon-alpha3]]
- 細胞體群：[[e-mbon-v2-cluster]]（V2 群五型）；幼蟲的下游條件：[[c-convergence-neuron]]
- 工具：[[e-gcamp]]、[[e-split-gal4]]、[[e-cschrimson]]
- 概念：[[c-kc-mbon-plasticity]]、[[c-mb-compartment]]、[[c-cs-us-timing]]、[[c-larval-chemotaxis]]
- 主題：[[t-dopamine-to-plasticity]]、[[t-timing-rules]]、[[t-mbon-dan-feedback]]、[[t-memory-updating]]、[[t-mbon-to-action]]、[[t-innate-learned-integration]]；矛盾：[[syn-contradictions]]
- 來源：[[s-li-2020-mb-connectome]]（34 型的清單）、[[s-hige-2015-heterosynaptic-plasticity]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-tomchik-2009-camp-dynamics]]、[[s-cohn-2015-coordinated-neuromodulation]]、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-eschbach-2021-learned-innate-valence-integration]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-yamada-2023-second-order-conditioning]]、[[s-aso-2023-upwind-neurons]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-hige-2015-individualized-mbon-tuning]]、[[s-owald-2015-mbon-activity-behavior]]、[[s-zimmerman-2026-larval-mb-laterality]]、[[s-ullah-2025-contradictory-memory]]
