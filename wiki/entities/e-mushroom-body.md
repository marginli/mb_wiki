---
title: 蕈狀體（mushroom body）
created: 2026-10-25
updated: 2026-12-11
tags: [entity, active, mb-learning]
confidence: high
---

# 蕈狀體（mushroom body）

## 是什麼

果蠅腦中負責把「聞到什麼」和「好事或壞事」連起來的構造，簡稱 MB。中文也有人譯作「蘑菇體」，本庫一律寫「蕈狀體」。[[s-minnick-2026-untrained-connectome]] 在一個整腦模擬中切除它：果蠅走路完全正常，卻再也走不到氣味源，可見它在該模型中的角色是替行為定方向，不是驅動行走本身。本庫各篇來源都把它當成嗅覺學習發生的地方。它由三種神經元的纖維交織而成：

- **Kenyon 細胞**（[[e-kenyon-cell]]，KC）：蕈狀體的主體神經元，負責代表氣味。
- **多巴胺神經元**（[[e-dopaminergic-neuron]]，DAN）：送來懲罰或獎賞訊號。
- **蕈狀體輸出神經元**（[[e-mbon]]，MBON）：讀取 KC 的訊號，影響行為。

**結構**（依 [[s-tomchik-2009-camp-dynamics]] 的讀前說明與 [[s-hige-2015-heterosynaptic-plasticity]]）：

| 部位 | 是什麼 |
|---|---|
| 萼部（calyx） | KC 的樹突（接收訊號的分枝）所在處，嗅覺投射神經元（projection neuron, PN；把嗅覺訊號從嗅葉送進來的神經元）在這裡把氣味交給 KC |
| 葉（lobe） | KC 的軸突（送出訊號的長纖維）成束形成的分枝。α/β 型與 α′/β′ 型 KC 的軸突分岔成往上的垂直葉（α、α′）與往內的水平葉（β、β′）；γ 型 KC 只有水平的 γ 葉 |
| 區室（compartment） | 葉沿長度切成的段落。依 Hige 2015 所引 Aso et al. 2014a，共 15 個互不重疊的區室（見 [[numbers]]），每一格各配一型 DAN 與一型 MBON；Handler 2019 的描述是「一小群 DAN 的軸突加一到兩個 MBON 的樹突」共同定義一格（兩篇計數的單位不同：前者講「型」，後者講「個」，原文沒有進一步對照）。γ 葉上的 γ1–γ5 就是區室編號 |

一條 KC 軸突會依序穿過好幾個區室，沿途與各區室的 MBON 接觸（Hige 2015）。區室為什麼重要、能不能獨立改變，見 [[c-mb-compartment]]，本頁只講結構。

MBON 與 DAN 都以所在區室命名，例如 MBON-γ1pedc（γ1pedc 區的輸出神經元）、PPL1-γ1pedc（PPL1 這群 DAN 中支配 γ1pedc 區的那一型）。有些名稱串了兩段，例如 γ2α′1、α′2α2；※ 推論：表示該細胞跨 γ2 與 α′1 兩個區室，但本庫各篇都沒有說明命名規則。字尾 pedc 與 MBON-α2sc 的 sc 是什麼意思，各篇原文都沒有直接寫出，但 [[s-aso-2014-mb-architecture]] 給了依據（※ 推論）：pedc 指柄（pedunculus）遠端的核心，因為該篇寫 MBON-γ1pedc>α/β 的樹突「在同側的 γ1 與柄核心」；sc 指表層（surface）與核心層（core），因為該篇寫 MBON-α2sc 取 α2 的表層與核心層、MBON-α2p3p 取後層（p）。兩者都是從該篇的描述推回字母，論文沒有明文定義縮寫。（Aso 2016 圖 3F 圖說把 γ1pedc 拆成 γ1 與 pedc 兩個區室。）

## 版本與規模

- **區室**：葉上共 15 個（γ、α′/β′、α/β 各 5 個），另有柄遠端核心 pedc 由一型 MBON 與一型 DAN 專屬支配——庫內被反覆引用的這個數字，第一出處就是本庫收錄的 [[s-aso-2014-mb-architecture]]（Hige 2015、Aso 2016、Felsenberg 2017 都引它，見 [[numbers]]）。區室再依「哪幾型 KC 的軸突經過」細分成基本分區，全葉 37 個。[[s-pribbenow-2022-postsynaptic-plasticity]] 寫「至少 15 個功能區室」，與此一致，但它量化受體分布的熱圖橫軸只有 13 格（⚠️ 單篇自身不一致，見該來源頁）。
- **KC 總數**：約 2,000 顆（每半腦）。[[s-aso-2014-mb-architecture]] 自己計數（nlsLacZ 標核、電腦輔助計數），七型加總 2,015。Aso 2016 第 57 行「~2000 Kenyon cells」（引 Laurent & Naraghi 1994、Perez-Orive et al. 2002）與 Cohn 2015 第 132 行「~2,000 KCs」都是引言中的轉述。
- **各型 KC 的數量**（[[s-aso-2014-mb-architecture]] 表 1、圖 6、圖 7，每半腦）：γd 約 75、γ main 約 600、α′/β′ap 約 210、α′/β′m 約 140、α/βp 約 90、α/βs 約 500、α/βc 約 400。
- **MBON 與 DAN**：葉上 21 型 MBON 共 34 顆、20 型 DAN 約 130 顆（PAM 14 型、PPL1 6 型），加上約 2,000 顆 KC，全葉約 2,200 個神經元（[[s-aso-2014-mb-architecture]]）。
- **其他**：一型 MBON 在一到兩個區室中接收約 90 到約 2000 顆 KC 的輸入，一顆 KC 沿軸突與 5–6 型 MBON 形成途經式突觸（Aso 2016 引 Aso et al. 2009、2014a；收斂比的上下限 2300:1 與 90:1 出自 [[s-aso-2014-mb-architecture]] 圖 12B，前提是「每顆 KC 在它經過的每個分區都形成突觸」）。

## 庫內誰用了它

| 來源 | 量了蕈狀體的哪一部分 | 空間解析度 |
|---|---|---|
| [[s-tomchik-2009-camp-dynamics]] | α 葉末端、α′ 葉、γ 葉（KC 軸突）與萼部（KC 樹突）；另量萼部的 PN 軸突、α 葉上 DPM 神經元（一對支配整個蕈狀體葉部的大型神經元）的神經突。在萼部噴乙醯膽鹼（嗅覺訊號傳給 KC 時用的物質，用來模擬氣味），在垂直葉噴多巴胺（模擬懲罰） | 到「葉」為止，沒有分區室 |
| [[s-gervasi-2010-pka-dynamics]] | 萼部與 α、β、γ 葉（KC 軸突與樹突，活體）；α′、β′ 葉量不到 | 整條葉或整個萼部，不分區室（平均了範圍內所有纖維；顆數論文未給，本庫先前寫的「數百顆」已刪除） |
| [[s-hige-2015-heterosynaptic-plasticity]] | 三個區室的 MBON：γ1pedc、γ2α′1、α2（MBON-α2sc）；另以鈣影像量 KC 細胞體層 | 區室 |
| [[s-handler-2019-dopamine-receptor-timing]] | γ 葉的 γ2、γ4、γ5 區室的 MBON；KC 軸突在 γ4/γ5 區室的 cAMP（多巴胺受體被活化後在細胞內升高的訊號分子）與內質網鈣（細胞內儲鈣小倉庫放出的鈣）；γ2/γ3 的比較在補充圖 S6D–F：？待查。乙醯膽鹼以離子導入（用電流把藥從玻璃細針推出）送到萼部模擬氣味 | 區室 |
| [[s-cohn-2015-coordinated-neuromodulation]] | γ 葉的 γ2–γ5：KC 末梢、DAN 末梢、MBON（γ1 沒有常規成像） | 區室；KC 末梢到單一突觸小結 |
| [[s-aso-2016-dan-cell-type-rules]] | 六組品系的 DAN 支配的區室（正文說 15 格中的 11 格，圖上數得 12 格）；只有行為 | 區室（由品系的解剖推回） |
| [[s-ichinose-2015-reward-recurrent-circuit]] | α1 區室，以及 MB 外的 SMP、SIP、SLP（PAM-α1 樹突與 MBON-α1 末梢相遇處） | 區室；光學超解析解剖 |
| [[s-felsenberg-2017-re-evaluation]] | α／α′ 葉的 V2 群 MBON、γ2α′1、γ5 的 PAM 末梢；PPL1 的細胞體 | 區室 |
| [[s-felsenberg-2018-memory-extinction]] | γ1pedc（MVP2）、β′2（M4β′）、γ5（M6）；γ4、γ5、β′2p、β′2m 的 PAM 末梢；全腦電顯影像 FAFB 上的突觸 | 區室；電顯到單一突觸 |
| [[s-huang-2024-dopamine-memory-dynamics]] | 五型 PPL1（γ1pedc、γ2α′1、α′2α2、α3、α′3）支配的八個區室（圖 1a，原文未逐一列出八格）與六型 MBON（γ1pedc>α/β、γ2α′1、α2sc、α′2、α3、α′3m）；活體電壓成像量單次放電。模型只取 γ1、α2、α3 三個模組，接線依連結體 hemibrain v1.2.1 | 區室；MBON 在區室內的樹突拍攝（放電從軸突反向傳進樹突，延伸圖 2，所以樹突上看到的是整顆細胞的放電） |
| [[s-mao-2009-dopaminergic-neuron-types]] | 解剖：全蕈狀體的 DAN 支配（含萼部，在此之前一般認為萼部沒有多巴胺）；功能：垂直葉四段的 DAN 末梢鈣 | 光學切片的「段」（α／α′ 尖端、上段、下段連交界），段的邊界沒有定義；共軛焦 20× |
| [[s-aso-2014-mb-architecture]] | 葉、柄與萼部的**全部**細胞組成與分區：7 型 KC、21 型 MBON、20 型 DAN，以及它們如何鋪成 15 個區室與 37 個基本分區 | 共軛焦 20× 全腦加 63× 局部，對位到標準腦 JFRC2013（0.38 µm 等向體素）；細胞計數用 0.1 µm 等向體素；神經氈共存的分析以 3.8 µm 立方塊為單位 |
| [[s-aso-2014-mbon-valence]] | 不量蕈狀體，而是逐型操作：15 個區室（加 pedc）的 MBON 以光活化或阻斷測行為 | 細胞型別（由品系的解剖推回） |
| [[s-dylla-2017-trace-conditioning-dan-plasticity]] | 九個區室的 DAN 與 KC：γ1–γ5、β′1、β′2、α1/α′1，加上作者自訂的 junction（各葉在根部的交會處） | 區室（目視圈出的 ROI）；共軛焦 20×、每秒 5 張 |
| [[s-eschbach-2021-learned-innate-valence-integration]] | **幼蟲**蕈狀體的輸出端：24 型 MBON 與它們的全部下游；KC 只作為被整體活化或阻斷的對象 | 電顯重建 3.8 × 3.8 × 50 nm；功能量測以單一細胞型為單位 |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | 乙醯膽鹼受體次單元與 Dlg 在各區室的分布（熱圖 13 格）；M4/6 的樹突與軸突、α′3 區室 | 區室；受體影像體素 123 × 123 × 500 nm |
| [[s-ofstad-2011-visual-place-learning]] | **不量蕈狀體，而是整個關掉它**：三條內在神經元 GAL4 品系（R9A11、R10B08、R67B04）加 [[e-ok107-gal4]] 以 [[e-kir2-1]] 靜音，另以羥基脲在幼蟲期化學剝除整個蕈狀體（補充圖 4，本庫未取得） | 無（全腦低倍 GFP 影像，圖 4a–c）；功能上只到「整個蕈狀體」這一層，沒有分葉、沒有分區室 |
| [[s-vogt-2014-shared-visual-olfactory-circuits]] | 不量活性。以 [[e-shibire-ts]] 阻斷輸出的方式問「哪一條葉是**顏色**記憶所需」：α/β、α′/β′、γ 三條葉各有專一品系；另有 [[e-r58e02]]（PAM）與 [[e-mb504b]]（PPL1 四型）的表現樣式影像（圖 3A/B，比例尺 50 µm）與四條 split-GAL4 的部分投影（圖 7A，比例尺 100 µm） | **到「葉」為止，沒有分區室**；且圖 7A 為部分投影，無法用來評估蕈狀體外的表現 |
| [[s-ganguly-2024-visual-inputs-to-kc]] | 不量活性。在 FlyWire 全腦連結體裡數蕈狀體**輸入端**的接線：視覺 Kenyon 細胞（KCγ-d、KCαβ-p）在背側與腹側副萼的樹突收到哪些上游、各幾個突觸 | 單一突觸（電顯重建）；只涵蓋萼部與副萼，不處理葉與區室 |
| [[s-takemura-2017-alpha-lobe-connectome]] | α 葉三個區室（α1、α2、α3）全部細胞 | 電顯 8 nm 體素，逐突觸（一隻雄蠅） |
| [[s-frances-2026-sugar-sensor-ltm]] | 垂直葉的軸突（丙酮酸）與細胞體（葡萄糖）；α 與 β 葉的 Lgr1 受體分布 | 葉的層級（未分辨 α1／α2／α3 等區室） |
| [[s-roussel-2026-nadph-flim-metabolism]] | **不量活性、不量接線，量代謝**：先以無標記的 NAD(P)H FLIM 掃過整顆中央腦，再把蕈狀體切成柄、垂直葉、水平葉與後部（細胞本體＋萼）四塊；之後用模板與遮罩把後部再分成細胞本體與萼兩塊；最細的一層是以核標記圈出 α/β、α′/β′、γ 三型細胞本體周圍 | **四塊 → 兩塊 → 三型，沒有到區室。** 全腦組 X-Y 0.74 µm／Z 2.00 µm；後部組 X-Y 0.35–0.40 µm／Z 0.60–4.00 µm。**空間合併（21 體素圓盤）會再降低有效解析度**；論文自陳在細胞質標記的解析度下分不開皮質區與緊鄰的萼，這正是它要建模板的理由 |
| [[s-jiang-2021-heterogeneous-dopamine-model]] | **不量測任何部位——純模型。** 只保留三項架構特徵：KC→MBON 的連接、MBON 與 DAN 的區室化（20 格）、輸出迴路有遞迴（MBON、DAN 與 60 顆回饋神經元共 100 顆全連接） | 無空間解析度。**本篇刻意不使用任何連結體**（見 [[c-connectome-model]] 陷阱 7）；區室數在 S5 Fig 中被當成自變數掃過 1、2、4、10、20 |
| [[s-caron-2013-random-convergence]] | 在活體腦（離體）上逐顆光標記 KC、逐爪電穿染料逆向追蹤到觸角葉 | **萼部的輸入沒有可辨識的組織。** 683 條輸入連到 51 個嗅小球中的 49 個；分布不均勻（DA1、DC3 各 5.1%），但在這個不均勻之上看不出搭配偏好。**另有 11 條來自感溫假小球、18 條來自未辨識腦區**——同一顆 KC 可以同時收到食物氣味、費洛蒙與溫度的輸入。庫內處理「非嗅覺訊息進入蕈狀體」的來源只有這一筆與 [[s-ganguly-2024-visual-inputs-to-kc]]（視覺） |
| [[s-franke-2026-octopamine-tunes-dan]] | **幼蟲**蕈狀體：萼部與葉的各區室（圖 2A 的示意圖把幼蟲蕈狀體標成 a–k 十一格，與成蟲的 15 格是兩套命名） | 光學成像（離體腦，GCaMP6m 與 Epac1-camps）；行為實驗不涉及空間解析 |
| [[s-zimmerman-2026-larval-mb-laterality]] | **幼蟲**蕈狀體，而且是**左右兩個一起看**：KC 軸突的整體鈣、11 個區室裡 MBIN 末梢的鈣、五型 MBON 的突觸前鈣。圖 2B 是本庫目前唯一一張標出 11 格解剖位置與縮寫的幼蟲蕈狀體示意圖（UVL／IVL／LVL／LA 屬垂直葉，UT／IT／LT／SHA 屬內側葉，LP／IP 屬柄部，CA 為萼部） | 旋轉盤共軛焦，40×／1.15 水鏡，約 18 ± 4 層、間距 1.5 µm、0.9 ± 0.2 Hz；區室由 `MB247-RFP` 的共表現界定。**IT 與 LT 兩格在記錄中分不開，被合併成一欄** |
| [[s-ullah-2025-contradictory-memory]] | 行為上以整型 KC 為單位（αβ、α′β′、γ）分段阻斷輸出或轉譯；成像量三個區室的 KC 軸突——α3、β′1、γ1pedc（圖 7），另有 α2 與 γ2（補充圖 S7，本庫未取得）。MBON 那一層量的是 β′2、β′1、γ1pedc>αβ 三型 | 成像到區室；行為到「整型 KC」，比區室粗一級 |
| [[s-reyes-2026-vpm3-sleep-arousal]] | **只做操作、不量蕈狀體**：以 `14H06`／`19B03`／`35B12` 阻斷 KC 輸出，以 `MB011B`（MBON 1–5）、`MB298B`（MBON5）、`MB112C`（MBON11）、`MB078C`（MBON10）阻斷 MBON，以五條多巴胺品系阻斷 DAN，看章魚胺神經元 VPM3 造成的夜間失眠還在不在；鈣成像量的是蕈狀體**之外**的扇形體第 6 層 | **行為到「整型 KC 或 MBON 類群」，沒有任何區室解析度**；該篇的連結體查詢（hemibrain、FlyWire）列出 VPM3 的 KC／MBON 夥伴，但突觸數全在未取得的表 S1 裡，所以本庫連「哪幾格」都無法登記 |
| [[s-charonitakis-2026-dishabituation-circuit]] | **沒有量，只操作**：以驅動品系把三葉分開沉默或活化（αβ 用 `17d-Gal4`、`c739-Gal4`；α′β′ 用 `VT030604-Gal4`、`c305a-Gal4`；γ 用 `VT044966-Gal4`、`MB131B`），讀數是行為 | **葉層級**（三葉），沒有區室層級、沒有細胞層級，**全篇零次神經活動量測** |
| [[s-chan-2026-biased-connectivity-categorization]] | **解剖層**：萼（calyx）裡的 PN 鈕扣與 KC 爪，切成 5×5×5 µm 的體素格算分布距離。**功能層**：三型 KC 的細胞體群 | 解剖 5 µm 體素；功能 100 × 100 × 25 µm 視野、6 個 z 切面（※ 由作者的 metadata 重建，實際 z 間隔 1.5–3 µm，見該頁限制 15） |
| [[s-manoim-2026-voltage-dependent-machr-b]] | **只有 γ 葉**（活體雙光子：GCaMP6f 的鈣、G-Flamp1 的 cAMP），其餘區室完全不量。模型層另建 700 顆 KC 的「萼內樹突區室 ＋ 葉內軸突區室」架構，葉內有 KC 之間相互的軸突側向抑制 | **整個 γ 葉一個視野，逐像素取強度**做機率分布分析；沒有單顆 KC 的分割，所以「高活性 KC 變多／變少」是從像素強度分布推來的 |
| [[s-wang-2026-hunger-aggression-mbon11]] | **γ1 與 pedc 兩個區室**（MBON11 的樹突與 PPL101 的軸突） | 雙光子鈣／多巴胺／cAMP 成像以整個 γ1-pedc 為單一 ROI（128×128 px、84×84 µm、約 88 Hz）；另有單顆細胞的全細胞記錄。**該篇把蕈狀體的功能清單從學習記憶擴到「內在狀態的增益控制」**，而這是本庫少數不以學習為讀數的蕈狀體來源 |
| [[s-lazar-2026-olfactory-intelligence]] | **只有萼（calyx），而且是模型不是果蠅。** 把 PN 鈕扣 → KC 爪 → APL 回饋寫成一組方程式，不碰葉、不碰 MBON、不碰多巴胺神經元 | 沒有空間解析度可言：解剖只進到「一顆 KC 有 6–7 個爪」這個層次，鈕扣與微嗅小球的幾何（引 Yasuyama 等 2002）只用來說明建模動機，沒有進方程式。PN 鈕扣與 APL 之間的交互作用論文明說「為求簡化此處略去」 |
## 已知的問題

- **庫內只有兩篇量過這個構造「燒什麼燃料」，而兩篇量的不是同一個東西。** [[s-frances-2026-sugar-sensor-ltm]] 量垂直葉軸突的丙酮酸消耗速率，[[s-roussel-2026-nadph-flim-metabolism]] 量細胞本體區的 NAD(P)H 自由比例；部位、訓練協定、時窗與讀數四樣全部不同（[[syn-contradictions]] 3.52、[[c-energy-metabolism-memory]]）。
- **各篇量的部位幾乎不重疊。** Tomchik 量 α、α′ 葉與萼部；Hige 量 γ1pedc 與 α2；Handler 量 γ4/γ5；Cohn 量 γ2–γ5；Ichinose 操作 α1；Felsenberg 兩篇操作 α/α′ 葉的 V2、γ2α′1、γ1pedc、β′2、γ5；Huang 2024 量 PPL1 支配的 γ1pedc、γ2α′1、α′2α2、α3、α′3，沒有量 PAM 支配的區室。把各篇的結論接在一起時，等於假設不同葉、不同區室遵守同樣的規則，而 Hige 2015 自己就發現 γ1 與 α2 的誘發門檻（要多少「氣味＋多巴胺」的配對才會讓突觸變弱）不同。
- **Tomchik 2009 的空間解析度只到葉。** 它看到 cAMP 的協同（乙醯膽鹼與多巴胺一起給時，cAMP 上升比兩者分開給的總和還大）出現在葉部，但無法回答協同是否只出現在收到多巴胺的那一個區室（該來源頁「未來」一節）。
- **幼蟲的蕈狀體不照成蟲的分法，而且幼蟲自己也有兩套名字。** [[s-eschbach-2021-learned-innate-valence-integration]] 用的是萼、柄、側附區、垂直葉、垂直葉上段、內側葉這一套幼蟲區室，與成蟲 γ、α′/β′、α/β 三條葉的 15 格不對應；幼蟲 MBON 只有 24 型。引用幼蟲的結果時要註明是哪一套座標。**更麻煩的是，兩篇幼蟲來源用的是兩套不同的 11 格命名**：[[s-franke-2026-octopamine-tunes-dan]] 用字母 a–k，[[s-zimmerman-2026-larval-mb-laterality]] 用解剖縮寫（CA、IP、LP、LA、UVL、IVL、LVL、SHA、IT、LT、UT）。**沒有任何一篇把兩套逐格對照過**；本庫目前只能從 Zimmerman 2026 的圖 3B 讀出五型 MBON 的樹突落在哪一格（a2 在 CA、c1 在 LP、i1 在 UT、h1/h2 在 SHA，m1 跨 IVL／LVL／LA 三格）。
- **幼蟲蕈狀體有幾顆 KC，本庫有兩個數字，而差別在一個限定詞。** 約 **70 顆「成熟」** KC（[[s-aso-2023-upwind-neurons]]）對約 **100 顆** KC（[[s-zimmerman-2026-larval-mb-laterality]]），兩筆都標「引 Eichler 2017」。**不是矛盾，是定義不同**（2026-12-03 回查兩篇原文確認 Aso 2023 寫的是 mature KCs）；Eichler 2017 不在本庫，總數與成熟數各多少 ？待查。見 [[e-larval-l1-connectome]] 陷阱 2。
- **光學顯微鏡層級的「相鄰」不等於相連。** [[s-aso-2014-mb-architecture]] 自陳它給的是 potential connections：兩條纖維落在同一塊 3.8 µm 立方體內就算共存，而 3.8 µm 比一個突觸大兩個數量級。
- **「蕈狀體是嗅覺的」這個簡寫在庫內已經不成立，但程度有限。** [[s-vogt-2014-shared-visual-olfactory-circuits]] 顯示顏色記憶需要 γ 葉 KC 的輸出，[[s-ganguly-2024-visual-inputs-to-kc]] 在連結體裡找出視覺訊息進萼部的路；而 [[s-ofstad-2011-visual-place-learning]] 顯示視覺**位置**學習完全不需要蕈狀體，並以「果蠅的蕈狀體輸入以嗅覺為主」來解釋這一點。三者是否相容是本庫的待裁決矛盾 1.13（見 [[syn-contradictions]]）；在裁決之前，**不要把任何一篇的視覺結論推廣成「蕈狀體（不）做視覺學習」**。
- ⚠️ **Handler 2019 方法中區室的近端／遠端標示自相矛盾**：同一段先說「近端的 γ2/γ3」，三行後又說「遠端（γ2/γ3）與近端（γ4/γ5）」（單篇不一致，見該來源頁 3.5 節）。近、遠是相對於什麼，原文也沒說；哪一組在近端，本頁不補。

## 相關

- 細胞：[[e-kenyon-cell]]、[[e-dopaminergic-neuron]]、[[e-mbon]]、[[e-ellipsoid-body]]（庫內唯一一個「不經過蕈狀體的學習」的腦區）
- 概念：[[c-mb-compartment]]、[[c-kc-mbon-plasticity]]、[[c-ex-vivo-explant]]、[[c-larval-chemotaxis]]、[[c-divisive-normalization]]（萼裡的 APL 回饋，見 [[s-lazar-2026-olfactory-intelligence]]）
- 主題：[[t-dopamine-to-plasticity]]、[[t-timing-rules]]、[[t-visual-learning-circuits]]
- 來源：[[s-tomchik-2009-camp-dynamics]]、[[s-hige-2015-heterosynaptic-plasticity]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-cohn-2015-coordinated-neuromodulation]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-mao-2009-dopaminergic-neuron-types]]、[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-eschbach-2021-learned-innate-valence-integration]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-ofstad-2011-visual-place-learning]]、[[s-vogt-2014-shared-visual-olfactory-circuits]]、[[s-ganguly-2024-visual-inputs-to-kc]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-caron-2013-random-convergence]]、[[s-ullah-2025-contradictory-memory]]
