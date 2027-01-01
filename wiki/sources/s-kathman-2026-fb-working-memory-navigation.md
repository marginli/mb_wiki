---
title: "Neural dynamics for working memory and evidence integration during olfactory navigation in Drosophila"
citation: "Nature Communications 17, 9082 (2026). doi: 10.1038/s41467-026-75945-2 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13518903/)"
created: 2027-01-02
updated: 2027-01-02
tags: [source, active, mb-memory-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2026-Neural%20dynamics%20for%20working%20memory%20and%20evidence%20integration%20during%20olfactory%20navigation%20in%20Drosophila.pdf -->

# Neural dynamics for working memory and evidence integration during olfactory navigation in *Drosophila*

**果蠅嗅覺導航中工作記憶與證據整合的神經動力學**

| 項目 | 內容 |
|---|---|
| **出處** | Nature Communications 17, 9082 (2026). doi: 10.1038/s41467-026-75945-2 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13518903/) |
| 日期 | 收稿 2025-10-16・接受 2026-07-16・線上發表 2026-07-25（PDF p.1 僅印收稿與接受日，線上發表日見 Europe PMC 元資料） |
| 通訊作者 | Katherine I. Nagel（katherine.nagel@nyulangone.org）。PDF 僅列英文名 |
| 作者 | 共 4 人：Nicholas D. Kathman、Aaron J. Lanz、Jacob D. Freed、Katherine I. Nagel（無標示共同第一作者）。分工：Kathman 與 Nagel 設計研究；Kathman 開發閉迴路風與氣味裝置及軟硬體並完成全部踩球成像與行為分析；Lanz 設計、執行並分析自由行走風洞行為並貢獻分析方法與程式；Nagel 撰寫濾波分析程式；Freed 取得共軛焦影像資料（免疫染色影像） |
| 機構 | Department of Neuroscience, NYU School of Medicine（美國紐約）；Kathman 現職 Department of Biological Sciences, Marshall University（美國西維吉尼亞州） |
| 資料庫 | 資料：Zenodo `https://doi.org/10.5281/zenodo.20053990`；分析與模型程式：`https://github.com/nagellab/Kathmanetal2025`；風洞擷取程式：`https://github.com/nagellab/AlvarezSalvado_ElementaryTransformations` |
| 補充資料 | Supplementary Figs. 1–4、Supplementary Tables 1–2、Source Data 與 Reporting Summary 置於出版社線上補充連結，**不含於本機 PDF**（本頁需要它們之處均標 `？待查`） |
| 編輯／審查 | *Nature Communications* 具名審查人之一為 **Barbara Webb**（昆蟲導航與中央複合體計算模型領域知名學者），另含匿名審查人；Peer review file 公開於期刊網站 |

> 與本庫有關的作者：無。本篇前言與結果明確引用本庫 [[s-li-2020-mb-connectome]]、[[s-aso-2023-upwind-neurons]]、[[s-handler-2019-dopamine-receptor-timing]] 與 [[s-basnak-2025-head-direction-cue-learning]]。
>
> **本篇授權為 [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)（禁止改作，非商業使用）**（PDF p.16：「Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License」，© The Author(s) 2026）。依本庫對 CC BY-NC-ND 的版權規則，本頁全部六張主圖均**整頁原樣重製**，不裁分格、不改色、不加標註，並於每張圖下方逐一標明出處與授權。

---

## 為什麼重要

**這是本庫第一篇在中央複合體（central complex）的「扇形體（fan-shaped body, FB）」中，直接以活體雙光子鈣成像捕捉「工作記憶（working memory）」與「證據整合（evidence integration）」神經動力學的來源。** 本庫先前在中央複合體僅收錄兩篇來源：[[s-ofstad-2011-visual-place-learning]] 以行為靜音確立 [[e-ellipsoid-body]] 的 R1 環狀神經元對視覺位置學習不可或缺（無神經活動量測）；[[s-basnak-2025-head-direction-cue-learning]] 則於虛擬實境中記錄橢球體頭向羅盤神經元（EPG）如何透過經驗可塑性整合多模態線索。本篇往導航迴路的下游推進一層，聚焦於接收羅盤座標與嗅覺價值輸入的扇形體局部神經元（`VT062617-GAL4`，主力為 `hΔK` 細胞），展示它們如何在斷續紊流的氣味煙羽中將多次氣味遭遇隨時間累加，並在氣味消失後維持一個局部空間活動峰（bump）數秒鐘，作為引導果蠅持續逆風前行的短期目標記憶。

**本篇同時把本庫「蕈狀體學到的嗅覺價值」與「導航中樞的持續行動控制」這兩段原本分開的拼圖接了起來。** 庫內 [[s-aso-2023-upwind-neurons]] 與 [[t-mbon-to-action]] 已指出蕈狀體輸出神經元（[[e-mbon]]）會透過下游迎風神經元驅動逆風移動，而 [[s-li-2020-mb-connectome]] 也繪製了蕈狀體通往扇形體廣域輸入神經元（切向輸入）的解剖路徑；本篇補上的則是扇形體內部的時間軸計算——面對自然界充滿隨機空檔的紊流煙羽，為什麼果蠅不會每逢氣味中斷半秒就放棄原本方向，也不會盲目衝過頭？作者把活體量到的指數衰減時間常數（$\tau = 5.59 \pm 0.55$ 秒）放進真實近地表紊流煙羽的三狀態模擬，指出其恰好貼近搜尋成功率最高峰（$\tau_p = 6.4$ 秒）。

**但本庫稽核也必須先劃清它「已證實」與「尚未證實」的邊界。** 本篇最強的成像與光遺傳證據來自較寬的驅動品系 `VT062617-GAL4`；當換成專一標記其主力細胞 `hΔK` 的分割驅動品系（split-GAL4）時，不僅必須把藍光強度從 61 調高到 76 µW/mm²，還只在最長的 10 次脈衝後才出現顯著下降（1 次與 5 次皆不顯著），且該圖（Fig. 5g）僅附上一組樣本數而未區分實驗組與對照組。此外，作者在討論節提到的 `hΔK` 與另一群中央複合體神經元 `PFG` 透過雙向循環連結維持活動的「循環吸引子」機制留待另一篇預印本處理，本篇並未直接操作循環連結；而本庫逐圖核對亦抓出至少 **12 項單篇自身不一致或標註錯誤**（含 Fig. 3d 弧度誤標為度、Fig. 1i/j 與 3d 角速度軸疑似弧度/秒誤標、Fig. 1h 圖說顏色顛倒、Fig. 6e 縱軸比例誤標百分比與 Methods Eq. 11 參數表單位對調）。

---

## 論文摘要（原文與中譯）

> Working memory and evidence integration are fundamental components of cognition. Theoretical and behavioral studies argue that both processes are required for plume navigation, a behavior in which animals use stochastic sensory cues to navigate towards an odor source. Here we identify a small population of local neurons in the navigation center of Drosophila that exhibits both theorized processes. During virtual plume navigation, a bump of activity in this population ramps up with successive odor encounters, and can persist for variable intervals after odor loss. While the bump persists, the fly maintains the goal heading it adopted during odor. Silencing these neurons impairs this persistence. Simulations show that the time constant of persistence observed in these neurons optimizes navigation in a turbulent boundary layer plume. Our work localizes working memory and evidence integration to a specific group of neurons, which will facilitate the mechanistic dissection of these building blocks of cognition.

**中譯**（本節為忠實翻譯，非自撰內容）：

工作記憶與證據整合是認知的基本組成要素。理論與行為研究主張，動物利用隨機感覺線索導航至氣味源的煙羽導航行為，同時需要這兩種過程。在此我們於果蠅（*Drosophila*）的導航中樞裡鑑定出一小群局部神經元，同時展現出這兩種理論所預測的過程。在虛擬煙羽導航期間，這群神經元中的一團活動峰會隨著連續的氣味遭遇而逐步攀升，並可在氣味消失後持續一段長短不一的時間。只要活動峰持續存在，果蠅就會維持牠在氣味期間所採納的目標朝向。將這群神經元靜音會損害這種持續性。模擬結果顯示，在這群神經元中觀察到的持續時間常數，能使紊流邊界層煙羽中的導航達到最佳化。我們的工作將工作記憶與證據整合定位到一群特定的神經元，這將有助於從機制層面剖析這些認知的基礎構件。

---

## 科普文

想像你在海邊的營地聞到遠處傳來的烤肉香。海風一陣一陣地吹，香味並不是一條筆直不斷的絲帶，而是被風撕碎成一團一團、時有時無的「氣味煙羽」。你往前走了兩步聞到一口香味，下一步突然什麼都聞不到了。這時候你該怎麼辦？如果每斷掉一秒你就停下來原地打轉，你永遠走不到烤肉架；但如果你一口香味就讓你埋頭直衝五分鐘，你早就衝過頭走到海裡去了。

果蠅在地面上循著發酵水果的氣味找食物，每天都在解這道數學題。理論科學家早就推論，要解開這道題，大腦裡需要兩個基本零件：一個是「積分器」（證據整合），把連續幾秒內斷斷續續聞到的氣味累加起來，判斷自己是不是真的走對方向；另一個是「計時器」（工作記憶），在氣味突然斷掉後的幾秒鐘內，把剛才選定的方向暫存在腦中，撐過煙羽裡常見的短暫空檔。這兩個零件在猴子與老鼠的大腦裡分散在好幾個皮質與皮質下區域，很難直接鎖定因果關係。**果蠅的大腦只有一粒罌粟籽大，卻把導航中樞濃縮在正中央的「中央複合體」裡，讓人能一次拍下整群細胞的活動。**

這篇研究把飢餓的雌果蠅頭部固定在雙光子顯微鏡下，讓牠的六隻腳踩在一顆由氣流托起的氣浮小球上。果蠅只要往左轉，馬達就立刻把吹向牠的風管往反方向轉，讓牠體驗逼真的「閉迴路」風向；研究團隊還把真實雷射拍下的近地表紊流氣味煙羽錄影接進電腦，讓果蠅在虛擬二維世界裡一邊踩球一邊追尋氣味。結果他們在中央複合體的「扇形體」裡，拍到一群由遺傳標記品系 `VT062617-GAL4` 標定的局部神經元（主力叫 `hΔK`）：當氣味飄來時，扇形體 8 個空間分區裡會有相鄰的幾格亮起一團「活動峰」。**這團亮點最迷人的地方在於兩件事：第一，它會隨著連續聞到氣味越亮越高（證據整合）；第二，氣味切斷後它不會立刻熄滅，而是像餘燼一樣隨機撐個幾秒才關掉（指數衰減時間常數約 5.59 秒，平均大約能撐 5.6 秒）。** 只要這團亮點還亮著，果蠅就會維持原本的目標方向筆直往前衝；一旦亮點熄滅，果蠅就開始增加轉彎、偏離原本方向。

更聰明的檢驗是「突然轉風」。果蠅腦中原本就有一組「羅盤神經元」，負責以風向為基準追蹤自己現在面朝哪裡。當研究人員在給氣味時突然把風管轉了 90 度，果蠅為了繼續對準原本相對於風的角度，身體會跟著補償轉向；但扇形體裡的那團活動峰卻穩如泰山、留在原本的位置不動。**這說明它記的不是「我現在頭朝哪」，而是「我想朝哪裡走（相對於風向的目標方向）」。** 作為對照，研究人員去拍了扇形體腹側另一群局部神經元（遺傳品系 `52G12`），發現那群細胞對氣味只有短暫反應，而且主要在轉彎時活躍，證明工作記憶與證據整合不是整個扇形體都有的背景雜訊，而是特定細胞族群的專長。

光看活動還不夠，為了證明這群細胞真的在指揮行為，團隊讓果蠅在自由行走風洞裡聞 1 到 10 次氣味脈衝，並用藍光啟動抑制性離子通道把這群神經元暫時關掉。結果發現：關掉這群細胞後，果蠅聞到氣味時還是會立刻轉向逆風，但在氣味結束後的 10 秒鐘裡，牠們維持逆風直線走的機率顯著掉下來了。最後，團隊把這套「聞到氣味進入目標狀態、氣味消失後以機率衰減切回原地搜尋」的規則寫進電腦模擬，把果蠅放進真實的近地表紊流煙羽裡測試從 0.1 秒到 819 秒共 14 種記憶長度。結果記憶太短會卡在起點打轉、太長會衝過頭，**模擬中停在氣味源附近的最佳記憶時間常數是 6.4 秒，與果蠅腦中實測的 5.59 秒幾乎重疊。**

**讀這篇最容易誤解的一點，是把「`VT062617` 靜音有效」直接等同於「`hΔK` 單獨就搞定了一切」。** 當作者改用只標記 `hΔK` 的超專一品系重做藍光靜音時，必須調高藍光強度，而且只有在連續 10 次氣味脈衝後才看得出顯著下降（1 次和 5 次都沒顯著）。換句話說，這群細胞確實扮演了維持方向工作記憶的關鍵齒輪，但它背後還有沒有其他共同運作的細胞、以及它們怎麼靠循環迴路撐住那 5.59 秒，還得等下一篇研究把迴路拆開來看。

---

## 專業文

### 一、概述

- **主要問題**：動物在紊流氣味煙羽（turbulent odor plume）中導航時，必須整合斷續隨機的感覺證據（evidence integration），並在氣味短暫中斷時以工作記憶（working memory）維持目標方向。這兩種認知基礎計算在果蠅大腦中是否定位於特定一群中央複合體神經元？其持續時間常數是否與自然地表煙羽的物理統計匹配？
- **重要性**：靈長類與囓齒類的證據累積與工作記憶訊號分散於多個皮質與皮質下腦區（Brody & Hanks 2016；Wang 2021；Gupta et al. 2026），難以單一迴路因果拆解。果蠅中央複合體扇形體（FB）具完整連結體（Hulse et al. 2021）與高解析度遺傳工具，若能將兩種計算定位到具名局部神經元（如 `hΔK`），即可在單突觸層級檢驗循環吸引子（recurrent attractor）理論。
- **發表當時的領域現狀（2026）**：前人已確立果蠅橢球體 EPG 羅盤神經元可由風向驅動（Okubo et al. 2020）並透過可塑性與視覺地標對齊（[[s-basnak-2025-head-direction-cue-learning]]），扇形體輸出神經元可將世界座標目標與當前頭向相減以驅動轉向（Mussells-Pires et al. 2024；Westeinde et al. 2024），且稀疏活化 `VT062617-GAL4` 可驅動果蠅朝特定相對風向行走（Matheson et al. 2022）；同時兩篇純理論研究（Verano et al. 2023；Rando et al. 2025）預測最佳煙羽搜尋者應具備與煙羽空檔長度匹配的有限時間工作記憶。但扇形體目標訊號在活體自然紊流導航中的即時動力學與因果角色尚未釐清。

### 二、方法

```mermaid
flowchart TD
    A["1. 頭固定閉迴路踩球＋雙光子鈣成像<br/>7–12 d 飢餓 24 h 雌蠅；9 mm 氣浮球 FicTrac 100 fps<br/>20× NA 1.0，920 nm 20–40 mW，4–8 vol/s；0.5% ACV 15 s<br/>VT062617 > GCaMP7f, tdTom（風速 8/25/33 cm/s）"] --> B["1a. 單次脈衝持續性（Fig. 1）<br/>8 柱 ROI；門檻 mean+0.5 SD、最長合併間隔 3 s"]
    A --> C["1b. 轉風 ±90°（45°/s，Fig. 2）<br/>檢驗活動峰位置 vs 身體朝向位移"]
    A --> D["2. 虛擬近地表紊流煙羽（Figs. 3–4）<br/>離地 6 mm、10 cm/s 丙酮煙羽錄影；自適應壓縮 β=0.025, τ=5 s<br/>頻域正則化反摺積（λ=10⁻⁴）拆氣味／前進速／角速率<br/>比較 VT062617（N=6/8）vs 腹側 52G12（N=5）"]
    E["3. 自由行走層流風洞＋光遺傳靜音（Fig. 5）<br/>3–7 d 飢餓 18–24 h 雌蠅；風速 ~12 cm/s；1% ACV 500 ms @ 1 Hz<br/>470 nm 藍光 61 或 76 µW/mm²；VT062617 / hΔK split > GtACR1"] --> F["4. 三狀態有限狀態機模擬（Fig. 6）<br/>Baseline／Goal／Search；5 單元下行運動模型（15 Hz）<br/>掃描 14 個 τ_p（0.1–819.2 s），各 500 次試驗"]
```

- **動物與品系**：飼養於室溫 24–26 °C、12 h 光暗週期。成像用 7–12 天大、飢餓 ~24 h 雌蠅（ZT 0–9 執行）；自由風洞用 3–7 天大、光週期轉移 ≥ 3 天並飢餓 18–24 h 雌蠅（GtACR1 組飼料含 35 mM all-trans-retinal 儲備液）。主要品系：`VT062617-Gal4`、`52G12-Gal4`、`hΔK` 分割品系 `VT062617AD;VT037223DB`、`Empty-Gal4`、`EmptySplit-Gal4`、`w1118 5905`（完整基因型表見 Supplementary Table 1：`？待查`）。
- **閉迴路風向與氣浮球系統**：使用三通道旋轉接頭（風、0.5% 蘋果醋氣味、補償濕空氣，維持氣味開關時總風速恆定），由 TeensyDuino＋步進馬達依 FicTrac 100 Hz 球體 z 軸轉動（10 幀移動平均，>1000°/s 截斷）同步旋轉送風管。**關鍵硬體參數**：快速轉向時馬達控制器濾除高頻變化，單次試驗可能累積約 **0–90°** 風向誤差，故每試驗前以 IR 光閘歸零。細胞外生理食鹽水持續灌流（~1 mL/min，**加溫至 33 °C**，通 95% O₂ / 5% CO₂）。
- **雙光子成像與活動峰偵測**：920 nm 雷射 20–40 mW，Olympus 20×/1.0 水浸物鏡，每體積 3–4 層光學切片（122 × 74 µm，z 間距 8–12 µm），4–8 vol/s。最大強度投影經 NoRMCorre 剛體運動校正，以 ImageJ 於 tdTomato 通道手繪背側 FB 8 個推定柱狀 ROI，取全實驗最低 3% 螢光均值為基準算 $\Delta F/F$。活動峰門檻設為全實驗均值 $+ 0.5$ SD，最短持續 3 s、相鄰間隔 < 3 s 合併。
- **排除門檻**：成像實驗先跑 5–20 次 50 s 適應試驗（於 8、25、33 cm/s 挑選最佳風速），排除預備行走 < 5 次或活動峰出現 ≤ 2 次試驗的果蠅；風洞實驗排除移動 < 25 mm 的試驗及有效試驗 < 5 次的果蠅。
- **虛擬煙羽與去相關線性濾波**：以既有 6 mm 高、10 cm/s 近地表丙酮雷射煙羽錄影（300.44 × 159.84 mm）即時查詢虛擬 $(x,y,t)$ 濃度，經希爾自適應壓縮 $x_i = C_i / (C_i + A_i + \beta)$（$\beta = 0.025, \tau = 5\text{ s}$），$x > 0.5$ 開氣味閥。濾波計算取 0.2–5 Hz 共 256 頻點建構氣味、前進速度與絕對角速度自相關矩陣，以 SVD 正則化偽逆（$\lambda = 0.0001$）去相關。
- **三狀態模擬**：15 Hz 步進；氣味超閾值進入 Goal，以 $P_{\text{leave}} = 1/(\tau_p f_s)$ 機率切至 Search，再以固定時間常數 6.7 s 切回 Baseline；各狀態運動由 5 單元下行抑制網路（Gattuso et al. 2025）驅動；成功指標為停留在氣味源 15 mm 半徑內的時間比例（每 $\tau_p$ 跑 500 試驗，起點位於下風 $222 \pm 12$ mm、橫向 $\pm 100$ mm）。

### 三、結果

#### 3.1 單次氣味脈衝誘發之持續性活動峰與目標方向維持（Fig. 1）

![Figure 1：VT062617 扇形體局部神經元之持續性氣味誘發活動峰與目標導向行走](../../assets/kathman2026-fig1.jpg)

<small>圖片出處：Kathman ND, Lanz AJ, Freed JD & Nagel KI. *Nature Communications* 17:9082 (2026)，Figure 1（整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 The Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13518903/)。</small>

> **原圖說（Figure 1）：** Fig. 1 | Persistent odor-evoked activity in VT062617 FB local neurons is associated with persistent goal-directed walking. a Schematic of the preparation. A head-fixed fly walking on an air-supported ball can control wind direction (through a motorized rotary union) and odor (apple cider vinegar 0.5%) in open- or closed-loop. An IR camera tracks ball rotations. A 2-photon microscope images concurrent neural activity. b Example trajectories from one fly performing closed-loop wind navigation. Odor evokes straight trajectories that are biased towards upwind directions. Yellow star: starting position, purple bars: odor ON, odor OFF. c Examples of VT062617 activity during closed-loop wind with an odor pulse. Top: virtual trajectories, color-coded by bump amplitude (max ΔF/F across columns). Black bars indicate wind ON and wind OFF, purple bars indicate odor ON and odor OFF and red arrows indicate bump OFF. Note strongest activity during and after odor. Middle heatmap: activity across FB columns as a function of time. Wind and odor periods indicated above heatmaps, red arrow indicates time of bump OFF (left: 5.1 s, right: 5.8 s after odor OFF). Bottom: heading trace, 0° is upwind, black arrow indicates start of turn after straight walk. d Bump amplitude as a function of time for one fly across trials. Note robust responses to odor with variable offset timing, and more variable and transient responses to wind ON. e Timing of bumps for all trials and flies (202 trials from 14 flies) relative to measured odor time course (PID— top). Note that bumps initiated during odor (black arrow) often persist after odor offset (red arrow). f Normalized bump amplitude for all trials with bump activity that started during odor and ended after odor offset (n = 82 bumps from N = 14 flies), aligned at odor OFF and sorted by bump persistence duration. g Probability distribution (black) of bump persistence durations shown in f. Exponential fit (dashed line) with confidence intervals (shaded in grey, tau = 5.59+/-0.55 s). h Standard deviation of unwrapped heading (y-axis) versus bump amplitude (x-axis) for all bumps (222 bumps from 14 flies, blue) and for equivalent durations before each bump. Marginal distributions at left. Heading standard deviation during bumps is significantly lower than during pre-bump periods (paired two-sided t-test, p = 5.0e-6). i Trajectory features associated with bump offset in the post-odor period (red), compared to periods when the bump remained on (black). Lines show mean bump amplitude (top), angular speed (middle), and deviation from goal (bottom, see “Methods”) for n = 78 bumps from N = 14 flies. Shaded regions represent S.E. across bumps. j Both angular speed (top) and deviation from goal direction (bottom) increase significantly after bump OFF (comparison periods shown as blue shaded regions in i, paired two-sided t-test, ang speed: p = 0.02, goal dev.: p = 0.0002). * is p < 0.05, ** is p < 0.01, *** is p < 0.001. Source data are provided as a Source Data file.

**圖說中譯：** 圖 1｜VT062617 扇形體局部神經元中持續的氣味誘發活動與持續的目標導向行走相關。(a) 實驗裝置示意圖：頭固定於氣浮球上行走的果蠅可透過馬達旋轉接頭控制風向並以開／閉迴路接收 0.5% 蘋果醋氣味，紅外攝影機追蹤球體轉動，雙光子顯微鏡同步成像神經活動。(b) 單一果蠅於閉迴路風向導航的範例軌跡，氣味誘發偏向逆風的筆直軌跡（黃星為起點，紫條標示氣味開／關）。(c) 閉迴路風向配氣味脈衝期間 VT062617 活動範例：上為依活動峰振幅著色的虛擬軌跡（黑條為風開／關，紫條為氣味開／關，紅箭頭為活動峰熄滅）；中為跨 FB 柱狀分區熱圖（左 5.1 s、右 5.8 s 熄滅）；下為朝向軌跡（0° 為逆風，黑箭頭為直走後轉向起點）。(d) 單一果蠅跨試驗活動峰振幅，對氣味反應強且結束時間變異大，對開風反應較短暫。(e) 全部 14 隻果蠅 202 次試驗之活動峰時間與光離子偵測器（PID）氣味歷程。(f) 氣味期間啟動並於氣味結束後才熄滅的 82 次活動峰（14 隻果蠅）歸一化振幅，對齊氣味結束並依持續時長排序。(g) (f) 之持續時長機率分布與指數擬合（$\tau = 5.59 \pm 0.55$ s，灰帶為信賴區間）。(h) 全部 222 次活動峰（14 隻果蠅）與等長前段之展開朝向標準差對活動峰振幅（成對雙尾 *t* 檢定，$p = 5.0 \times 10^{-6}$）。(i) 氣味後活動峰熄滅前後（紅）與活動峰維持期（黑）之軌跡特徵（$n = 78$ 次活動峰，$N = 14$ 隻果蠅，陰影為 SE）。(j) 活動峰熄滅後角速率（上，$p = 0.02$）與目標偏離（下，$p = 0.0002$）皆顯著上升（成對雙尾 *t* 檢定）。

**解讀：**
1. **比例算術揭示多數試驗並未產生持續活動峰**：圖 1e 共有 202 次試驗（14 隻果蠅），但圖 1f 中「氣味期間啟動且延續至氣味結束後」的活動峰僅 82 次（40.6%），圖 1i/j 可納入熄滅分析者 78 次（38.6%），且圖 1e 顯示在氣味期間任何單一時點的活動峰機率僅約 0.5–0.6、開風前基線亦有約 0.2。換言之，持續活動峰並非每次聞到氣味都會穩定點燃，而是高度機率性的狀態。
2. **圖 1h 圖說與圖例顏色直接相反**：圖說寫 `(222 bumps from 14 flies, blue)`，但原圖右上角圖例清楚印著深灰點為 `bump`、淺藍點為 `pre-bump`，且左側邊際分布確實是灰柱貼近 0°、藍柱拖長尾至 250°。
3. **圖 1i/j 角速度軸疑似弧度/秒誤標為 `deg/s`**：圖 1i 中圖均值僅約 0.3–0.6 `deg/s`、圖 1j 範圍 0–1.2 `deg/s`，但同批踩球果蠅在 Fig. 6c 的平均角速度為 `35.5 ± 4.25 deg/s`——兩者恰好相差約 $180/\pi \approx 57.3$ 倍，強烈顯示圖 1i/j 實為 `rad/s` 誤標為 `deg/s`。此外，圖 1i 下圖紅線在 `lag = 0` 之前約 -2 至 0 s 已開始緩升，顯示行為偏離與螢光閾值熄滅在時間上緊密耦合而非絕對瞬間跳變。

#### 3.2 活動峰位置於身體轉向與轉風 90° 下維持穩定（Fig. 2）

![Figure 2：VT062617 活動峰位置在身體朝向改變與轉風時保持穩定](../../assets/kathman2026-fig2.jpg)

<small>圖片出處：Kathman ND, Lanz AJ, Freed JD & Nagel KI. *Nature Communications* 17:9082 (2026)，Figure 2（整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 The Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13518903/)。</small>

> **原圖說（Figure 2）：** Fig. 2 | Bump activity in VT062617 neurons is stable during changes in heading. a Example trial where bump position does not change with changes in heading. Top: fictive 2-D trajectory color-coded by bump amplitude; symbols as in Fig. 1c. Bottom: Heatmap shows activity across columns with bump position (green) and heading (red) overlaid. Heading for whole trial shown below. b Distribution of correlation coefficients between bump position and heading for all trials from all flies (top, n = 196 trials) and averaged for each fly (N = 14 flies). Pooled data were not significantly different from zero (mean = 0.043; one-sample, two-sided t-test against zero, p = 0.220). Fly averages showed a very small positive correlation (mean = 0.095; one-sample, two-sided t-test against zero, n = 14 flies, p = 0.03). c Response of a single fly to a 90° wind shift during odor. Top: fictive 2-D trajectory color-coded by bump amplitude; symbols as in Fig. 1c. Bottom: allocentric wind direction (top), VT062617 activity across columns (middle), and heading (bottom). Note stability of bump position during heading deviation following wind shift. d Left: Heading response to open-loop wind shift (n = 8 trials from N = 4 flies that responded significantly to the wind shift). Dashed lines represent start and stop of shift. Middle: Bump position for the same trials shown to the left, offset to an initial position of 0. Note lack of consistent movement. Right: Displacement of heading and bump position for the 8 trials shown. Heading displacement is significantly different from zero (mean: 25.41°; q1,q3: 8.76,38.34°; whiskers: 4.86,55.57°; one-way t-test: p = 0.006) while bump displacement is not (mean: 9.87°; q1,q3: -0.01,17.42°; whiskers: -1.41, 36.58°; one-way t-test: p = 0.072). Source data are provided as a Source Data file.

**圖說中譯：** 圖 2｜VT062617 神經元的活動峰於朝向改變期間維持穩定。(a) 活動峰位置（綠）不隨朝向（紅）變動之範例試驗。(b) 活動峰位置與朝向之相關係數分布：全試驗匯總（上，$n = 196$，均值 0.043，$p = 0.220$）與逐蠅平均（下，$N = 14$，均值 0.095，$p = 0.03$，對零單樣本雙尾 *t* 檢定）。(c) 單一果蠅於氣味期間遇 90° 轉風之反應：由上而下為虛擬軌跡、世界座標風向、跨柱活動與朝向。(d) 對轉風有顯著行為反應之 8 次試驗（4 隻果蠅）：左為朝向反應、中為歸零之活動峰位置、右為位移箱形圖（朝向位移均值 25.41°，$p = 0.006$；活動峰位移均值 9.87°，$p = 0.072$）。

**解讀：**
1. **圖 2d 檢定力偏低且未做組間比較**：作者將「不顯著」當成「不動」的證據，但僅納入 4 隻果蠅、8 次試驗（且未報告共有多少次轉風試驗未達篩選門檻），活動峰位移均值為 $9.87^\circ$（鬍鬚上限達 $36.58^\circ$）、$p = 0.072$ 屬邊緣值，且未對 `Heading` 與 `Bump Pos` 兩組做配對組間比較。
2. **圖 2d 兩項標註錯誤**：圖上在 `Heading` 上方標註 `***`（依本篇 Fig. 1 與 Fig. 5 慣例為 $p < 0.001$），但圖說實為 $p = 0.006$（應為 `**`）；此外圖說寫 `one-way t-test` 屬非標準名詞（應為 `one-sample t-test`）。
3. **圖 2b 單蠅平均存在微弱正相關**：雖然 196 次匯總試驗相關均值 0.043 不顯著，但 14 隻果蠅個體均值 0.095 達顯著（$p = 0.03$），且匯總直方圖在 0 處有極高尖峰（大量活動峰完全停在同一格，導致相關係數為 0），而在 $\pm 0.5\text{–}1$ 之間仍有零星分布。

#### 3.3 虛擬紊流氣味煙羽中的證據整合與去相關濾波（Fig. 3）

![Figure 3：閉迴路紊流煙羽導航中的證據整合動力學](../../assets/kathman2026-fig3.jpg)

<small>圖片出處：Kathman ND, Lanz AJ, Freed JD & Nagel KI. *Nature Communications* 17:9082 (2026)，Figure 3（整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 The Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13518903/)。</small>

> **原圖說（Figure 3）：** Fig. 3 | Evidence integration dynamics during closed-loop plume navigation. a Closed-loop plume navigation paradigm. Time and fictive fly position are used to index into a previously recorded movie of plume dynamics. Measured odor concentrations are converted into binary odor signals based on an adaptive compression algorithm (see “Methods”). The frequency of the resulting odor pulses depends on location and distance from the source. b Example trial from a fly navigating the virtual plume. Left: virtual 2D trajectory color-coded by bump amplitude, superimposed on a still of the plume movie. Purple dots indicate fictive locations at which odor was presented. Right: activity across FB columns (top), bump amplitude (middle), and heading as a function of time (bottom). Purple bars indicate odor periods. Note minimal responses to early odor presentations and gradual ramping of activity over time. c Trajectory and activity for another example trial. Note prolonged period of activity associated with straight walking. d Left: Analysis of locomotor features around the bump OFF period (red) compared to the bump ON period (of equal length, black) during plume navigation (n = 143 bumps from N = 8 flies). Shaded regions represent S.E. across bumps. Right: Goal deviation was significantly higher over the time window shaded in blue (left) while angular speed was not (paired two-sample t-test, ang. speed, means = 0.64,0.40 deg/s, p = 0.12; goal dev: means = 1.01,0.41 deg, p = 0.01, N = 8 flies). e Linear filters relating neural activity to odor, angular speed, and forward velocity, each mean +/- S.E. for N = 6 flies. Odor and forward velocities have an integrating shape with a longer integration time for odor than for forward velocity. Angular speed filter is negative indicating a correlation with decreased angular speed (straight walking). Source data are provided as a Source Data file.

**圖說中譯：** 圖 3｜閉迴路煙羽導航中的證據整合動力學。(a) 閉迴路煙羽導航範式：以時間與虛擬位置查詢既錄煙羽影片並經自適應壓縮轉為二元氣味脈衝。(b) 虛擬煙羽範例試驗，顯示早期氣味反應微弱並隨連續遭遇逐步攀升。(c) 另一範例試驗，顯示長時間持續活動伴隨筆直行走。(d) 煙羽導航中活動峰熄滅（紅）對比維持期（黑）之運動特徵（$n = 143$ 次活動峰，$N = 8$ 隻果蠅）：目標偏離顯著升高（均值 1.01 vs 0.41，$p = 0.01$），角速率無顯著差異（均值 0.64 vs 0.40，$p = 0.12$）。(e) 氣味、角速率與前進速度對神經活動之去相關線性濾波器（$N = 6$ 隻果蠅，均值 ± SE）：氣味與前進速度呈正向整合（氣味時間窗較長），角速率為負。

**解讀：**
1. **圖 3d 兩項明確的單位誤標**：目標偏離（`goal deviation (θ)`）縱軸為 `0–2`、圖說均值 `1.01, 0.41 deg`——換算弧度恰為 `57.9°` 與 `23.5°`，與 Fig. 1j 的 `20–80°` 吻合，確認原圖與圖說誤將**弧度（rad）**標為度（deg）；同理，角速度縱軸為 `0–1.4`、均值 `0.64, 0.40 deg/s`（換算弧度/秒為 `36.7, 22.9 deg/s`），亦為 `rad/s` 誤標。
2. **樣本縮水未在正文交代原因**：煙羽熄滅分析（Fig. 3d）為 $N = 8$ 隻果蠅，但去相關線性濾波（Fig. 3e）只剩 $N = 6$ 隻，正文未說明為何排除 2 隻。
3. **前進速度濾波器較窄但同樣顯著**：圖 3e 右圖顯示前進速度在 `lag ≈ -5 至 0 s` 具明顯正峰，與角速率在 `lag ≈ -5 至 0 s` 的負谷共同說明 `VT062617` 活動不僅整合氣味，也即時耦合於「快速且筆直行走」的運動狀態。

#### 3.4 腹側扇形體對照族群 `52G12` 之相反局部動態與共同慢速調控（Fig. 4）

![Figure 4：腹側局部神經元 52G12 之不同局部動態與共同慢速動態](../../assets/kathman2026-fig4.jpg)

<small>圖片出處：Kathman ND, Lanz AJ, Freed JD & Nagel KI. *Nature Communications* 17:9082 (2026)，Figure 4（整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 The Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13518903/)。</small>

> **原圖說（Figure 4）：** Fig. 4 | Distinct local dynamics and shared slow dynamics in a population of ventral local neurons. a Example trial from a fly expressing GCaMP in 52G12 neurons navigating the virtual plume. Left: trajectory color-coded by bump amplitude. Right: activity across FB columns (top), bump amplitude (middle), and heading (bottom) as a function of time. Purple bars indicate odor periods. b Linear filters relating odor to activity in 52G12 neurons (green, mean +/- S.E. from N = 5 flies) and VT062617 neurons (orange, replotted from Fig. 3e). 52G12 filters are significantly narrower than VT062617 filters (two-sample two-sided t-test, means= 8.1,5.29 s; p = 0.03). c Linear filters relating angular speed to activity in 52G12 (green, mean +/- S.E. from N = 5 flies) versus VT062617 neurons. 52G12 filters have a positive area under the curve, indicating a correlation with turning, while VT062617 filters have a negative area (two-sample two-sided t-test, means = -4.59e-5,4.3e-5deg/s, p = 0.015). d Example data from 4 flies (top: VT062617, bottom: 52G12) showing upwind velocity during odor (color bar, left) and bump amplitude (right) across trials. e Trial-by-trial correlation coefficients between upwind velocity and total bump amplitude for each fly are significantly higher than for trial-shuffled control data (paired two-sided t-test, p-values: VT062617, p = 0.001; 52G12, p = 0.013). Source data are provided as a Source Data file.

**圖說中譯：** 圖 4｜腹側局部神經元族群的不同局部動態與共同慢速動態。(a) 52G12 表現 GCaMP 之果蠅虛擬煙羽範例試驗。(b) 52G12（綠，$N = 5$）與 VT062617（橘，重繪自圖 3e）之氣味線性濾波器比較：52G12 顯著較窄（均值 8.1 vs 5.29 s，$p = 0.03$）。(c) 角速率濾波器比較：VT062617 曲線下面積為負（均值 $-4.59 \times 10^{-5}$ deg/s）、52G12 為正（與轉彎正相關，均值 $4.3 \times 10^{-5}$ deg/s，$p = 0.015$）。(d) 4 隻果蠅（上 VT062617、下 52G12）跨試驗氣味期逆風速度與活動峰振幅。(e) 各果蠅逐試驗逆風速度與總活動峰振幅之相關係數顯著高於洗牌對照（成對雙尾 *t* 檢定：VT062617 $p = 0.001$；52G12 $p = 0.013$）。

**解讀：**
1. **圖 4d–e 屬第一套單次氣味脈衝範式而非虛擬煙羽**：由熱圖頂端單段連續的 `wind`/`odor` 標記與 Methods p.11（`Figs. 1, 4`）可確認圖 4d–e 來自閉迴路風向、開迴路氣味單次脈衝試驗，而非圖 4a–c 的煙羽試驗。
2. **數值與標註三處瑕疵**：(i) 圖 4e 圖說完全漏報兩品系的樣本數 $N$（從折線目測 VT062617 約 14 條、52G12 約 10 條）；(ii) 圖 4e 中 `52G12`（$p = 0.013$）標註 `**`，與本篇 `**` 為 $p < 0.01$ 之慣例不符；(iii) 正文（p.4）將橫軸／變數寫成 `upwind displacement` 與 `total bump activity`，圖 4d/e 寫 `upwind velocity` 與 `total bump amplitude`，Methods（p.13）又寫 `mean ΔF/F`，三處術語未統一。另圖 4c 右圖紅點（VT062617）平均位置目視約 `-1.8 × 10⁻⁵`，與圖說 `-4.59e-5` 似乎存在落差（`？待查`，需 Source Data 核實）。

#### 3.5 自由行走風洞之光遺傳靜音因果驗證（Fig. 5）

![Figure 5：VT062617 神經元對持續逆風導航具因果貢獻](../../assets/kathman2026-fig5.jpg)

<small>圖片出處：Kathman ND, Lanz AJ, Freed JD & Nagel KI. *Nature Communications* 17:9082 (2026)，Figure 5（整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 The Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13518903/)。</small>

> **原圖說（Figure 5）：** Fig. 5 | VT062617 neurons contribute causally to persistent upwind navigation. a Schematic of freely walking wind-tunnel assay, showing odor and wind inputs. b Upwind walking probability presented with different numbers of odor pulses (500 ms each) in wild type flies. Data are mean +/- S.E. across flies. c Mean probability of upwind walking during peak response period (2–6 s, relative to odor start) for each pulse number. Data are mean +/- S.E. across flies (N1 pulse = 30 flies, N4 pulses = 28 flies, N7 pulses = 29 flies, N10 pulses = 30 flies). d Probability of upwind walking in VT062617>GtACR flies responding to 1, 5, or 10 pulses of odor with light OFF or light ON. Note decrease in upwind walking probability after odor OFF on light ON trials across stimuli. Data are mean +/- S.E. across flies. e Probability of upwind walking in empty-gal4>GtACR flies responding to the same stimuli with light OFF and light ON. Data are mean +/- S.E. across flies. f Left: Mean probability of upwind walking during the 10 s post-odor period in VT062617 > GtACR1 flies during light ON (blue) is significantly lower than in light OFF (grey) trials. Data are mean +/- S.E. across flies (N1 pulse = 26 flies, N5 pulses = 26 flies, N10 pulses = 26 flies). Right: same comparison, but with empty-gal4 > GtACR1 flies during light ON (green) and light OFF (grey) trials. Data are mean +/- S.E. across flies (N1 pulse = 25 flies, N5 pulses = 27 flies, N10 pulses = 28 flies). g Left: Mean probability of upwind walking during the 10 s post-odor period in hΔK split > GtACR1 flies during light ON (red) is significantly lower than in light OFF (grey) trials after 10 pulses. Right: same comparison, but with empty-gal4 > GtACR1 flies at the same light level during light ON (green) and light OFF (grey) trials. Data are mean +/- S.E. across flies (N1 pulse = 26 flies, N5 pulses = 28 flies, N10 pulses = 29 flies). All statistics shown in Supplementary Table 2. (*0.01<p < 0.05, **0.001<p < 0.01, ***0.0001<p < 0.001, ****p < 0.0001). Source data are provided as a Source Data file.

**圖說中譯：** 圖 5｜VT062617 神經元對持續逆風導航具因果貢獻。(a) 自由行走風洞裝置示意圖（風速 ~12 cm/s）。(b) 野生型果蠅對不同次數 500 ms 氣味脈衝之逆風行走機率。(c) 高峰期（氣味開始後 2–6 s）平均逆風機率（$N = 28\text{–}30$ 隻）。(d) `VT062617 > GtACR` 對 1、5、10 次脈衝於開／關藍光下之逆風機率。(e) `empty-gal4 > GtACR` 對照組。(f) 氣味結束後 10 s 內平均逆風機率：左為 `VT062617 > GtACR1`（$N = 26$，三條件皆顯著下降：`****`、`**`、`***`），右為 `empty-gal4 > GtACR1`（$N = 25\text{–}28$，無顯著差異）。(g) 高光強下 `hΔK split > GtACR1`（左，僅 10 脈衝顯著 `**`）與對照組（右，圖標 `empty split > GtACR1`；圖說僅給一組 $N = 26, 28, 29$）。

**解讀：**
1. **`hΔK` 專一品系效果明顯弱於寬品系 `VT062617`**：`VT062617 > GtACR1` 在 61 µW/mm² 下 1、5、10 次脈衝氣味後 10 s 逆風機率全數顯著下降（從約 0.25–0.32 降至約 0.16–0.21），但換成專一 `hΔK` 分割品系並加光至 76 µW/mm² 後，1 與 5 次脈衝皆無顯著差異，僅 10 次脈衝由約 0.25 降至約 0.19（`**`）。這暗示 `VT062617` 標記的其他神經元可能亦參與其中，或分割品系表現量較低。
2. **氣味期間（1 脈衝）開光峰值似亦偏低**：圖 5d 最左圖（1 脈衝）藍線（light）在 `0–2 s` 的尖峰低於灰線（no light，約 0.30 vs 0.40），但論文未對氣味期間作統計檢定（全部精確檢定表在未取得之 Supplementary Table 2：`？待查`）。
3. **圖面與圖說數處筆誤**：圖 5c 橫軸拼字錯為 `Number of pusles`；圖 5b/5e 縱軸寫 `P(upwind orientation)` 而 5d 寫 `P(upwind walking)`；圖 5g 右圖標題為 `empty split > GtACR1` 但圖說誤寫為 `empty-gal4 > GtACR1` 且漏報其中一組的 $N$。

#### 3.6 三狀態有限狀態機模擬與最佳記憶時間常數（Fig. 6）

![Figure 6：實測持續時間常數與邊界層煙羽最佳記憶時長高度吻合](../../assets/kathman2026-fig6.jpg)

<small>圖片出處：Kathman ND, Lanz AJ, Freed JD & Nagel KI. *Nature Communications* 17:9082 (2026)，Figure 6（整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 The Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13518903/)。</small>

> **原圖說（Figure 6）：** Fig. 6 | Measured persistence times closely match optimal memory durations for a walking fly navigating a boundary-layer plume. a Schematic of the state transition model. The agent switches between three behavioral states, baseline (gray), goal-directed upwind walking (blue), and local search (green) based on odor inputs and internal probabilistic dynamics. Transitions between the goal state and the search state are governed by a tunable time constant τp. b Still frame of a boundary layer plume as the simulation environment. Dashed black rectangle is starting zone for each trial. Symbols define graphical elements used in subsequent panels: yellow star is trial start location, red square and triangle is the plume sampled area and odor envelope estimate, red circle is the “success” area for finding the source location; colored lines are state annotations for example trajectories. c Distributions of locomotor parameters (forward and angular velocity) for real flies in our walking ball data (red) and simulated agents (black) during baseline walking. Real and model means are shown in the inset with +/- 95% confidence intervals. Forward vel, real: 2.3+/-0.77 mm/s, model: 1.99+/-0.2 mm/s. Ang vel, real: 35.5+/-4.25 deg/s, model: 31.7+/-2.28 deg/s. d Example trajectories from the model (left) and state-specific occupancy maps (right) showing positions during baseline (top), goal (middle), and search (bottom) states for three different values of τp (rows). At the optimal τp, the agent adopts that goal state at most locations within the plume envelope and the search state is concentrated at the edges of the plume envelope. e Success rate (see “Methods”) as a function of τp for 500 runs of the model (n = 500 trials for 14 τp values). Peak performance occurs at an intermediate τp value 6.4 s. Red line is the mean. Box plots show the median, interquartile range, and whiskers extending to the most extreme observed values within 1.5× the interquartile range from the first and third quartiles. Red arrow shows measured τreal = 5.59 s from VT062617 imaging. Source data are provided as a Source Data file.

**圖說中譯：** 圖 6｜實測持續時間與步行果蠅在邊界層煙羽導航的最佳記憶時長高度吻合。(a) 三狀態轉移模型示意（baseline、goal、search，goal→search 由 $\tau_p$ 控制）。(b) 邊界層煙羽模擬環境靜幀（紅圈為半徑 15 mm 氣味源成功區）。(c) 真實踩球果蠅（紅）與模擬代理（黑）之基線前進速度與角速度分布（附 95% CI 均值小圖）。(d) 三種 $\tau_p$（25.6、6.4、0.8 s）下之範例軌跡與各狀態空間佔有率熱圖。(e) 14 種 $\tau_p$（各 500 次模擬）之成功率分布（紅線為均值，最高峰在 6.4 s；紅箭頭為實測 $\tau_{\text{real}} = 5.59$ s）。

**解讀：**
1. **中位數近零與未做統計比較**：圖 6e 最高峰（$\tau_p = 6.4$ s）的平均值（紅線）約為 `0.14`（停留在 15 mm 氣味源內佔總時間 14%），但箱線圖的中位數在幾乎所有 $\tau_p$ 都貼近 0，顯示大部分模擬試驗並未長時間停留源點，平均值主要由右側散點驅動；此外 3.2 s、6.4 s、12.8 s 之間並無統計檢定。
2. **三處圖表與公式筆誤**：(i) 圖 6c 左圖（forward velocity）小圖橫軸誤標為 `ang. vel.`；(ii) 圖 6d 圖說把左／中／右三欄狀態誤寫成 `baseline (top), goal (middle), and search (bottom)`（由上到下實為三種 $\tau_p$）；(iii) 圖 6e 縱軸標 `% time at source`，但數值範圍 `0–0.7` 實為比例（proportion，Methods p.14）而非百分比；(iv) Methods p.13–14 公式 11 將 $\alpha_1, \alpha_2$ 乘於前進速度 $v_t$、$\gamma_1, \gamma_2$ 乘於角速度 $a_t$，但參數表卻將單位對調為 $\alpha_1 = 0.7^\circ/\text{s}$、$\gamma_1 = 0.1\text{ mm/s}$。

#### 3.7 主要量化指標重製表

| 實驗範式 | 指標／對照 | 關鍵數值與統計 | 樣本與備註 |
|---|---|---|---|
| 單次氣味脈衝（Fig. 1f–j） | 氣味後活動峰持續時間 $\tau$ | **$5.59 \pm 0.55$ s**（95% CI，指數擬合） | $n = 82$ 活動峰，$N = 14$ 隻雌蠅（共 202 試驗） |
| 單次氣味脈衝（Fig. 1h, j） | 活動峰期朝向 SD；熄滅後角速率與目標偏離 | 朝向 SD 降（$p = 5.0 \times 10^{-6}$）；熄滅後角速率升（$p = 0.02$）、目標偏離升（$p = 0.0002$） | $n = 222$（Fig. 1h）、$n = 78$（Fig. 1i–j），$N = 14$；角速率疑為 `rad/s` 誤標 |
| 轉風 90°（Fig. 2d） | 身體轉向 vs 活動峰空間位移 | 朝向 **$25.41^\circ$**（$p = 0.006$）vs 活動峰 **$9.87^\circ$**（$p = 0.072$，ns） | $n = 8$ 試驗，$N = 4$ 隻；無組間比較；圖標 `***` 與 $p=0.006$ 不符 |
| 虛擬煙羽濾波（Figs. 3d–e, 4b–c） | `VT062617` vs `52G12` 氣味半寬與角速率 AUC | 氣味半寬 **8.1 s** vs **5.29 s**（$p = 0.03$）；角速率 AUC 負 vs 正（$p = 0.015$）；煙羽熄滅目標偏離 $p = 0.01$ | `VT062617` $N = 6$（濾波）／8（熄滅）；`52G12` $N = 5$；Fig. 3d 偏離單位疑為 `rad` 誤標 |
| 自由風洞靜音（Fig. 5f–g） | 氣味後 10 s 逆風機率（開光 vs 關光） | `VT062617` 1/5/10 脈衝全降（`****`/`**`/`***`）；`hΔK split` 僅 10 脈衝降（`**`）；兩空對照全 ns | `VT062617` $N = 26$；`empty-Gal4` $N = 25\text{–}28$；Fig. 5g 僅報一組 $N = 26\text{–}29$ |
| 三狀態模擬（Fig. 6c, e） | 最佳記憶常數 $\tau_p$ 與停留源點比例 | 最高峰 **$\tau_p = 6.4$ s**（均值約 **0.14**，中位數近 0；實測 $\tau_{\text{real}} = 5.59$ s） | 每 $\tau_p$ 跑 500 試驗；未做相鄰值統計檢定 |

> 依原文 Figs. 1–6、Results 與 Methods 重製。

### 四、討論

1. **相對於風向座標的目標方向表徵（強證據，但轉風樣本偏小）**：活動峰在身體轉彎時相關近零、在 90° 轉風時未顯著位移，支持其屬於世界座標（風向錨定）目標訊號而非即時頭向或身體動作；惟轉風僅 4 隻、8 試驗且 $p = 0.072$ 邊緣不顯著，需更大樣本與直接同步記錄 EPG＋`hΔK` 加強。
2. **數秒級證據整合與持續工作記憶的細胞專一性（強證據）**：以 `52G12` 腹側局部神經元作平行對照，清楚拉開局部編碼（窄濾波＋正向轉彎耦合 vs 寬整合＋直走耦合）與跨試驗慢速行為狀態調控（兩者皆與逆風速度正相關）兩個時間尺度。
3. **因果貢獻定位於「維持」而非「啟動」（中等至強證據）**：`VT062617 > GtACR1` 在三種脈衝數皆顯著削弱氣味後 10 s 逆風持續性，但更專一的 `hΔK` 分割品系僅於高光強＋10 次脈衝顯著，顯示「單靠 `hΔK` 維持」尚不能完全排除其他共同標記細胞或平行目標迴路。
4. **循環吸引子與跨物種對比（推論，非本篇實驗證明）**：作者引 Hulse et al. 2021 連結體指出 `hΔK` 與 `PFG` 具強循環連結，並提及後續預印本（Lanz et al. 2025）將檢驗該循環機制；本篇並未進行突觸或迴路擾動驗證。

### 五、問題與限制

1. **驅動品系專一性與表現強度落差**：最穩健的成像與光遺傳靜音來自較寬的 `VT062617-GAL4`，專一 `hΔK` 分割品系需較高光強（76 vs 61 µW/mm²）且僅在 10 次脈衝達顯著（Fig. 5g）。
2. **跨實驗條件與性別限制**：全篇僅測飢餓雌蠅；踩球風速（8/25/33 cm/s）、風洞風速（~12 cm/s）與虛擬煙羽風速（10 cm/s）不完全一致；嚴格的動物與試驗排除門檻（預備行走 < 5 次或活動峰 ≤ 2 次即排除）可能偏向高動機個體。
3. **硬體閉迴路累積誤差**：快速轉向時步進馬達濾除高頻分量，單次試驗可累積高達 0–90° 風向誤差（Methods p.11）。
4. **補充資料未取得**：Supplementary Figs. 1–4、Supplementary Tables 1–2（含 Fig. 5 全部精確統計值與完整品系表）與 Source Data 不在本機 PDF，相關處標 `？待查`。
5. **本庫稽核——12 項單篇自身不一致與標註錯誤**：(1) Fig. 3d `goal deviation` 軸 0–2 誤標 `deg`（實為 `rad`）；(2) Fig. 1i/j（0–1.2）與 Fig. 3d（0–1.4）角速度疑似 `rad/s` 誤標為 `deg/s`；(3) Fig. 1h 圖說寫 `bump` 為藍點但圖例實為灰點；(4) Fig. 2d 標 `***` 但 $p = 0.006$ 且寫 `one-way t-test`；(5) Fig. 4e `52G12` 標 `**` 但 $p = 0.013$ 且全圖漏報 $N$；(6) Fig. 4d/e 正文寫 `upwind displacement`、圖標寫 `upwind vel.`、方法寫 `mean ΔF/F`；(7) Fig. 5c 拼字 `pusles`；(8) Fig. 5b/e `P(upwind orientation)` vs 5d `P(upwind walking)`；(9) Fig. 5g 右圖標題 `empty split > GtACR1` 與圖說 `empty-gal4 > GtACR1` 矛盾且僅給一組 $N$；(10) Fig. 6c 左小圖橫軸誤標 `ang. vel.`；(11) Fig. 6d 圖說把左／中／右三欄寫成上／中／下三列；(12) Fig. 6e 縱軸 `% time at source` 實為 0–0.7 比例，且 Methods Eq. 11 與參數表 $\alpha$/$\gamma$ 單位對調。

### 六、未來

作者自陳的方向包括：檢驗 `VT062617`／`hΔK` 的記憶時間常數是否具可塑性（因不同果蠅平均持續時間不同，Supplementary Fig. 1i），釐清不同風速或飛行／步行模式下是否動態調整；透過 `hΔK` 與 `PFG` 的專一分割品系拆解循環吸引子機制（後續預印本 Lanz et al. 2025）；以及檢驗扇形體究竟僅編碼「目標方向」還是能進一步編碼「目標位置」。

本庫關注的後續是將中央複合體的工作記憶線與蕈狀體的聯結式記憶線正式串接：本篇與 [[s-basnak-2025-head-direction-cue-learning]]、[[s-ofstad-2011-visual-place-learning]] 皆落於中央複合體，但三篇分別量測視覺位置學習、頭向羅盤可塑性與氣味導航工作記憶，尚未有一篇在同一批果蠅中同時記錄蕈狀體輸出（[[s-aso-2023-upwind-neurons]]）與扇形體 `hΔK` 活動峰如何互動。

尚未被回答的問題包括：當果蠅透過蕈狀體古典制約學會某個氣味是懲罰（而非本篇先天喜好的蘋果醋）時，`VT062617`/`hΔK` 是否會改編碼「順風逃離」方向或完全不啟動？以及在保留完整自由行走感官回饋（無頭固定與無馬達誤差）下，`hΔK` 的真實記憶時間常數是否仍約為 5–6 秒？

---

## 相關

- [[numbers]] — 登記本篇 `VT062617` 活動峰持續時間常數（5.59 ± 0.55 s）、轉風位移、濾波半寬、風洞靜音與三狀態模擬最佳 $\tau_p$（6.4 s）等數字
- [[e-trackball-assay]] — 本篇第一、二套實驗採用頭固定氣浮球＋閉迴路風向＋虛擬煙羽同步雙光子成像
- [[e-ellipsoid-body]] — 中央複合體上游羅盤區（EPG 頭向系統）
- [[e-fan-shaped-body]] — 本篇核心成像與光遺傳靜音所在之中央複合體導航目標區（`VT062617`／`hΔK`、`52G12`）
- [[e-gcamp]] — 本篇使用 `GCaMP7f` 進行扇形體雙光子鈣成像
- [[e-gtacr1]] — 本篇於自由行走風洞以藍光啟動 `GtACR1` 靜音 `VT062617` 與 `hΔK` 分割品系
- [[s-basnak-2025-head-direction-cue-learning]] — 同屬中央複合體導航與空間記憶脈絡（上游羅盤可塑性）
- [[s-ofstad-2011-visual-place-learning]] — 同屬中央複合體空間學習脈絡
- [[s-aso-2023-upwind-neurons]]、[[s-li-2020-mb-connectome]]、[[s-handler-2019-dopamine-receptor-timing]] — 本篇前言與結果直接引用之庫內來源
- [[t-mbon-to-action]] — 蕈狀體輸出轉化為逆風導航行動之下游脈絡
- 待開頁面：`c-working-memory`

## 出處

Kathman ND, Lanz AJ, Freed JD & Nagel KI. Neural dynamics for working memory and evidence integration during olfactory navigation in *Drosophila*. *Nature Communications* 17, 9082 (2026). https://doi.org/10.1038/s41467-026-75945-2

本篇為 [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) 開放取用（© 2026 The Author(s)），圖片為整頁原樣重製（未改作）供非商業教學與評論使用。全文請至 [PMC13518903](https://pmc.ncbi.nlm.nih.gov/articles/PMC13518903/) 免費閱讀。
