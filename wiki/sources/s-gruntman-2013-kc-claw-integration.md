---
title: "Integration of the olfactory code across dendritic claws of single mushroom body neurons"
citation: "Nature Neuroscience 16(12), 1821–1829 (2013). doi: 10.1038/nn.3547 [全文（PMC 免費閱讀，作者稿）](https://pmc.ncbi.nlm.nih.gov/articles/PMC3908930/)"
created: 2026-12-15
updated: 2026-12-15
tags: [source, active, mb-odor-coding]
confidence: high
---
<!-- 本機 PDF：papers/2013-Integration%20of%20the%20olfactory%20code%20across%20dendritic%20claws%20of%20single%20mushroom%20body%20neurons.pdf -->

# Integration of the olfactory code across dendritic claws of single mushroom body neurons

**單一蕈狀體神經元跨越樹突爪整合嗅覺編碼的機制**

| 欄位 | 內容 |
|---|---|
| 出處 | Nature Neuroscience 16(12), 1821–1829 (2013). doi: 10.1038/nn.3547 [全文（PMC 免費閱讀，作者稿）](https://pmc.ncbi.nlm.nih.gov/articles/PMC3908930/) |
| 日期 | 2013-12 刊期出版（PMC 作者稿公開日 2014-06-01；本機作者稿 PDF 未印投稿／修訂／接受日期） |
| 通訊作者 | **Glenn C. Turner**（turner@cshl.edu） |
| 作者 | 共 2 人：Eyal Gruntman（第一作者）、**Glenn C. Turner** |
| 機構 | Cold Spring Harbor Laboratory；Watson School of Biological Sciences, Cold Spring Harbor Laboratory（New York, USA） |
| 資料庫 | 無公開原始數據庫連結；使用客製 Matlab 分析腳本 |
| 補充資料 | Supplementary Figs. 1–6、Supplementary Movies 1–2（**本機 HHS 作者稿 PDF 未附，需另赴 PMC 網頁查閱**） |
| 編輯／審查 | 非具名審查期刊，PDF 未載編輯與審查人姓名 |

> **與本庫有關的作者**：通訊作者 **Glenn C. Turner** 為本庫 [[s-honegger-2011-sparse-coding-population]]、[[s-hige-2015-heterosynaptic-plasticity]] 與 [[s-hige-2015-individualized-mbon-tuning]] 的通訊作者；致謝並提及 Toshihide Hige 協助全細胞膜片鉗記錄。
> **授權說明**：付費期刊（非 CC 開放取用，Nature 條款）。全文請由資料表「出處」列的連結到 PMC 免費閱讀（NIH HHS Public Access 作者稿）。**本庫不散布全文 PDF。** 本頁 5 張主圖擷取自作者稿原文，版權屬原出版社，以教學與評論目的引用，每張圖下方標明出處。

---

## 為什麼重要

這篇論文是本庫收錄前已被 9 個頁面（含 [[e-kenyon-cell]]、[[e-projection-neuron]]、[[s-caron-2013-random-convergence]]、[[s-chan-2026-biased-connectivity-categorization]]、[[s-lazar-2026-olfactory-intelligence]]、[[t-stereotypy-to-individualization]]）長期二手引述的核心基礎研究，直接回答了「果蠅嗅葉（54 個嗅小球）的密集組合碼，究竟如何靠單顆 Kenyon 細胞（KC）的生物物理特性轉換成 [[c-sparse-coding]]」這個細胞層級機制問題。

不同於同年 Caron 等 2013（[[s-caron-2013-random-convergence]]）純粹靠光標記與逆向電穿孔追蹤解剖連線，Gruntman & Turner 同時結合了**單顆 KC 樹突爪活體雙光子鈣成像**（n = 34）與 **Mz19 投射神經元光遺傳全細胞電流鉗記錄**（兩批獨立樣本 n = 80 與 n = 191），確立三件本庫多頁當成前提的核心事實：(1) 單顆 KC 的不同樹突爪確實接收氣味偏好迥異的輸入；(2) 多爪突觸輸入在果蠅 KC 樹突上呈**被動線性至次線性加總**（沒有像蝗蟲 KC 或哺乳動物皮質那樣的電壓門控超線性放大，也不特別偏好同步輸入）；(3) 跨越放電閾值通常需要過半數（4–6 隻，KC 平均 7 隻）樹突爪同時活化，但也容許少數單爪例外（2/191 顆），使 KC 扮演「簡併解碼器（degenerate decoder）」。

更關鍵的是，本篇在 2013 年就從活體同細胞爪相關係數與 Mz19 多爪連結率（$p = 0.05$ 時 2、3、5 爪顯著高於隨機預期，改用 $p = 0.14$ 時 3、5 爪仍高於隨機預期）測出 **PN→KC 連線具區域化偏置、非純隨機**，為本庫 [[syn-contradictions]] 矛盾 1.28（Caron 2013 隨機匯聚 vs Chan 2026 偏置連結 vs Cheng 2025 L 形混合網路）補上最早的功能與電生理一手證據。同時，本機 HHS 作者稿存在圖 3 分格字母嚴重錯位、圖 3e 紅點數值與正文不符、圖 4b 5 爪曲線反低於 2/3 爪等 5 處自身不一致，收錄時逐一核實留存。

---

## 論文摘要（原文與中譯）

> In the olfactory system, sensory inputs are arranged in different glomerular channels, which respond in combinatorial ensembles to the various chemical features of an odor. Here we investigate where and how this combinatorial code is read out deeper in the brain. We exploit the unique morphology of neurons in the mushroom body (MB), which receive input on large dendritic claws. Imaging odor responses of these dendritic claws shows that input channels with distinct odor tuning converge on individual MB neurons. We determined how these inputs interact to drive the cell to spike threshold using intracellular recordings to examine MB responses to optogenetically controlled input. Our results provide an elegant explanation for the characteristic selectivity of MB neurons: these cells receive different types of input, and require those inputs to be coactive in order to spike. These results establish the MB as an important site of integration in the fly olfactory system.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 在嗅覺系統中，感覺輸入排列於不同的嗅小球通道中，以組合群體的方式回應氣味的各種化學特徵。在此我們探討這個組合編碼在大腦更深處何地及如何被讀出。我們利用蕈狀體（MB）神經元獨特的形態——它們在大型樹突爪上接收輸入。對這些樹突爪進行氣味反應成像顯示，具有不同氣味調諧的輸入通道匯聚於單一蕈狀體神經元上。我們利用胞內記錄檢視蕈狀體對光遺傳控制輸入的反應，以釐清這些輸入如何交互作用並推動細胞跨越放電閾值。我們的結果為蕈狀體神經元特有的選擇性提供了簡潔的解釋：這些細胞接收不同類型的輸入，且需要這些輸入共同活化才會放電。這些結果確立了蕈狀體作為果蠅嗅覺系統重要整合樞紐的地位。

---

## 科普文

想像你站在一座有 54 顆燈泡的控制台前（果蠅大腦嗅葉的 54 個嗅小球）。每一種水果或花香都會同時點亮十幾二十顆燈泡，所以嗅葉裡一片熱鬧，每顆燈泡都很常亮；但下一站的記憶中樞（蕈狀體，約 2,000 顆 Kenyon 細胞，簡稱 KC）卻異常安靜——同一種氣味只叫得醒極少數 KC（[[c-sparse-coding]]）。這種從「熱鬧」瞬間變成「極度挑剔」的轉換，背後的硬體秘密藏在每顆 KC 長著的 5 到 7 隻「樹突爪」上，每隻爪像手套一樣包住一顆上游投射神經元（PN）的末梢。

**難題在於：沒人直接量過「同一顆 KC 的幾隻爪，究竟聽的是不同燈泡還是同一顆？而且幾隻爪同時亮起時，訊號是怎麼相加的？」** 當時有兩種猜想：一種像蝗蟲或哺乳動物大腦皮質，靠樹突上的主動電壓通道把同時抵達的訊號「超線性放大」；另一種則是像單純的被動電線，單純把各爪的訊號加起來，靠夠高的放電門檻刷掉不夠強的組合。

**解法靠兩套硬功夫同時上陣。** 第一套是用鑲嵌標記讓活體果蠅腦中只亮起 1 到 2 顆 KC，再用雙光子顯微鏡同時盯著一顆 KC 上的幾隻爪聞 10 種氣味（共 34 顆）。結果發現絕大多數 KC 的不同爪對氣味偏好各異（近四成細胞有負相關的爪對，逾七成低於 0.5），但同一顆 KC 的爪之間仍比純隨機配對稍微更像一點。第二套則把藍光開關裝進 54 個嗅小球裡的 3 個（`Mz19-Gal4`，約佔全腦 PN 末梢的 5%），在 80 顆隨機挑選的 KC 上直接插微電極量電壓、再灌染料數清楚這顆 KC 究竟連了幾隻標記爪（39 顆完整重建）。結果顯示，多隻爪的訊號既沒有超線性放大，也不挑抵達的時間差——2 爪剛好是 1 爪的兩倍，3 爪略低於線性、5 爪則明顯低於線性（不到線性預測的一半，次線性），表現完全像一條純被動的電纜。最後，團隊另從 191 顆 KC 裡專門篩出 13 顆會穩定放電的細胞反推比例，發現從 3 爪跨到 4–6 爪時放電比例大幅躍升——也就是平均有 7 隻爪的 KC，通常得同時點亮過半數的爪才會放電！

**代價與最容易被誤讀的地方是：這並不是「非得全部爪亮起才放電」的嚴格邏輯閘，而且本篇光遺傳測到的「非隨機聚集」只代表 3 個嗅小球。** 實驗裡仍有 2/191 顆 KC 僅靠 1 隻爪就穩定放電（因單一突觸強度變異極大），且只要過半數（子集）亮起就夠，代表多種不同的氣味組合都能點亮同一顆 KC（作者稱之為「簡併解碼器」）。此外，光遺傳實驗移除了觸角、也未納入抑制性迴路（如 [[e-apl-neuron]]）對稀疏度的貢獻，且 `Mz19` 標記的 DA1 與 VA1d 正好是費洛蒙相關嗅小球——後來十餘年的連結體研究（[[s-cheng-2025-hybrid-pn-kc-networks]]）也顯示這類費洛蒙通道特別容易在 γ 葉偏置聚集，不能直接等價於全部 54 個嗅小球。

---

## 專業文

### 一、概述

- **主要問題**：單一果蠅 Kenyon 細胞（[[e-kenyon-cell]]）的各隻樹突爪是否接收氣味調諧各異的投射神經元（[[e-projection-neuron]]）輸入？多爪突觸輸入如何跨空間與時間加總（超線性協同 vs 被動線性／次線性）？需要幾隻樹突爪共同活化才能推動 KC 跨越動作電位閾值？
- **重要性**：確立從嗅葉密集組合碼轉換為蕈狀體稀疏編碼（[[c-sparse-coding]]）的單細胞生物物理與突觸整合機制，並以功能與電生理手段檢驗同年 Caron et al. 2013（[[s-caron-2013-random-convergence]]）的純隨機匯聚主張。
- **發表當時的領域現狀（2013）**：Turner et al. 2008 與 Honegger et al. 2011（[[s-honegger-2011-sparse-coding-population]]）已證明果蠅 KC 氣味反應高度稀疏；Leiss et al. 2009 與 Butcher et al. 2012 確立單隻 KC 樹突爪通常包覆單一 ~5 µm PN 膨大、每顆 KC 約 5–7 隻爪；Caron et al. 2013 剛以單細胞光標記主張 PN→KC 連線純屬隨機；而在蝗蟲 KC（Laurent & Naraghi 1994；Perez-Orive et al. 2004），電刺激顯示具電壓依賴性超線性放大。果蠅單顆 KC 樹突爪的活體功能與多爪加總規律尚未被直接量測。

### 二、方法

```mermaid
flowchart TD
    A["1. 單顆 KC 樹突爪活體雙光子鈣成像（n=34）<br/>MARCM（OK107-Gal4, GCaMP3 + myr-tdTomato）<br/>2–5 d 雌蠅，10 種氣味（5% 飽和蒸氣，1 s，≥3 重複）"] --> B["2. 第一批光遺傳全細胞記錄（n=80；39 顆連結且完整染色）<br/>Mz19-Gal4 > ChR2-YFP（DA1/DC3/VA1d，13 PN，~5% 膨大）<br/>4–7 d 去觸角雌蠅，470 nm 1–250 ms，Alexa 568 事後盲測數爪"]
    B --> C["3. 時間重合（n=7）與保持膜電位檢驗（n 未報）<br/>3 ms 胞體電流注入 ＋ 10 ms 樹突光刺激改變 Δt<br/>另於不同保持膜電位給光／單獨注電流（SI Fig. 5）"]
    C --> D["4. 第二批定向篩選放電 KC（獨立樣本 n=191；13 顆穩定放電重建）<br/>25/250 ms 各 10 次篩選；借第一批幾何分布擬合（1,000 次）推估各爪數放電比例"]
```

- **單細胞樹突鈣成像**：以 MARCM 雜交 `hs-FLP, tubP-Gal80, neoFRT(19A); UAS-GCaMP3; myr-tdTomato/TM3, ser` × `neoFRT; OK107-Gal4`（[[e-ok107-gal4]]、[[e-gcamp]]），於產卵後 4 天（後文又寫孵化後 4 天，見問題與限制）37 °C 水浴熱休克 20–30 分鐘以偏好標記對氣味較敏感的 α′/β′ KC，平均每 4 隻果蠅標記 1–2 顆 KC。2–5 天齡活體雌蠅（神經鞘保留，必要時黏固口器），920 nm 雙光子（≤8 mW，60× 0.90 NA 水鏡，~12 Hz，120×150 像素），10 種氣味（1-hexanol、2-phenylethanol、pentyl acetate、methyl benzoate、trans-2-hexanal、geraniol、apple cider vinegar、peppermint、pine、orange，5% 飽和蒸氣，總氣流 1 L/min，1 s 脈衝，間隔 18 s，≥3 區塊偽隨機）。以 `ΔG/R = (F(t)Green − FbGreen)/F(t)Red` 超過基線 2 SD 總和量化，隨機對照為混池依實測爪數分布重抽 1,000 次。
- **光遺傳 PN 刺激與全細胞電生理**：4–7 天齡雌蠅 `Mz19-Gal4 > UAS-ChR2-YFP`（標 3 嗅小球 DA1、DC3、VA1d 共 13 顆 PN；手動計數膨大佔比 0.05，引 Kremer 2010 中位數 0.04），羽化後置 5 mM 全反式視黃醛酵母膏 3 天。手術移除觸角並剝除神經鞘。470 nm LED（1 A，60× 0.90 NA），8 種光脈衝（1、2、5、10、25、50、100、250 ms）。PN 細胞貼附記錄（封阻 60–100 MΩ，n = 8）確認放電率類似強氣味反應。KC 全細胞電流鉗記錄（內液含 125 mM L-K aspartate 與 250 µM Alexa Fluor 568，265 mOsm；藥理驗證用 1 µM [[e-ttx]] 或 100 µM [[e-mecamylamine]]），事後 4% PFA 固定 10 分鐘以 Zeiss LSM-510（63× 1.4 NA，0.4 µm z 步距）盲測清點接觸爪數。
- **統計與分布擬合**：圖 3g 採二項分布（$p = 0.05$，對 80 顆 KC 模擬 1,000 次取 99% 信賴區間）；圖 5d 則以 EzyFit 對第一批連結數擬合幾何分布（模擬 1,000 次）以換算各連結爪數的放電比例。

### 三、結果

#### 3.1 單顆 KC 樹突爪接收氣味調諧各異的輸入，且同細胞相似性略高於隨機（圖 1、圖 2）

活體雙光子成像顯示單顆 KC 的不同樹突爪（即使空間緊鄰，如圖 1b–d 的爪 3 與爪 4）對 10 種氣味展現截然不同的反應輪廓。在 34 顆 KC 中，**13/34 顆（38.2%）** 至少有一對爪的皮爾森相關係數 < 0，**25/34 顆（73.5%）** < 0.5，**30/34 顆（88.2%）** < 1（圖 2A–B；作者稱僅測 10 種氣味應屬差異下界）。然而，同細胞爪對的相關係數分布仍顯著高於跨細胞隨機重抽；即使剔除引發細胞體反應的氣味以排除全細胞膜電位效應，差異仍顯著（圖 2C，未印具體檢定名與 *P* 值）。對照細胞體鈣訊號（圖 2D），只活化 1–2 隻爪的氣味極少引起細胞體反應，而活化 6–7 隻爪的氣味則 100% 引起細胞體反應。

![Figure 1：單顆 Kenyon 細胞樹突爪活體雙光子鈣成像顯示各爪具截然不同的氣味反應](../../assets/gruntman2013-fig1.jpg)

<small>圖片出處：Gruntman & Turner. *Nat Neurosci* 16(12): 1821–1829 (2013)，Figure 1。© 2013 Springer Nature 教學引用（NIH HHS 作者稿）；全文見 [PMC3908930](https://pmc.ncbi.nlm.nih.gov/articles/PMC3908930/)。</small>

> **原圖說節錄（Figure 1）：** Imaging dendritic claws of Kenyon cells reveals distinct odor responses. (a) Schematic of the *Drosophila* olfactory circuit. Projection Neurons (PNs) in the antennal lobe (AL) send axons to mushroom body calyx (CX) where they make synaptic contact with Kenyon cells (KCs) via large synaptic boutons that are enwrapped by claw-shaped dendrites. (b) An example KC with five claws labeled with GCaMP3 and the anatomical marker myr-tdTomato. Image is a projection of a z-series that bracketed the cell body and dendritic region of the MB. Boxes demarcate claws whose odor responses were characterized (4 of 5 claws; 5th on bottom left). Scale bar, 5 µm. (c) Odor response timecourses (ΔG/R) from dendritic claws numbered in b (individual trials black n=3, mean red). (d) ΔG/R responses of each claw from b to panel of 10 odorants (3 trials per odor).

**圖說中譯：** 圖 1：Kenyon 細胞樹突爪成像揭示截然不同的氣味反應。(a) 果蠅嗅覺迴路示意。(b) 一顆具 5 隻爪之範例 KC（量測框選 4 隻爪，比例尺 5 µm）。(c) 4 隻爪對 3 種氣味之反應時間曲線（黑單次 n=3、紅平均）。(d) 4 隻爪對 10 種氣味外加最底列空氣對照（`Air`，共 11 橫列）之 ΔG/R 熱圖。

**解讀：**
1. **取樣不完整是本組數據的內生限制**：如圖 1b 範例所示，該 KC 共有 5 隻爪但功能成像僅量測 4 隻（第 5 隻係事後高解析 z-stack 才看到）；這使圖 2D「有反應爪數」為下界估計。

![Figure 2：34 顆 KC 樹突爪氣味調諧相關性分布與多爪活化對細胞體反應機率之影響](../../assets/gruntman2013-fig2.jpg)

<small>圖片出處：Gruntman & Turner. *Nat Neurosci* 16(12): 1821–1829 (2013)，Figure 2。© 2013 Springer Nature 教學引用（NIH HHS 作者稿）；全文見 [PMC3908930](https://pmc.ncbi.nlm.nih.gov/articles/PMC3908930/)。</small>

> **原圖說節錄（Figure 2）：** KC dendrites collect inputs with diverse odor response profiles. (A) Odor response profiles of dendritic claws and cell bodies from five different KCs (a–e); points are single trials, bars represent median. (B) Pairwise correlations of claw response profiles (n=34 KCs; 13 < 0, 25 < 0.5). (C) Correlation between claws is higher than expected by chance (Shuffled, Observed, Excluded). (D) Somatic responses as a function of responding claws; black fill = somatic response in ≥2 of 3 trials; blue curve = percentage somatic responses.

**圖說中譯：** 圖 2：KC 樹突收集具多樣氣味調諧的輸入。(A) 5 顆範例 KC 的爪與細胞體反應輪廓（柱為中位數）。(B) 34 顆 KC 同細胞爪對相關係數分布。(C) 實測、隨機重抽與排除細胞體反應氣味後之相關係數分布。(D) 依有反應爪數統計之氣味反應次數與細胞體反應比例（藍線）。

**解讀：**
1. **圖 2C 未提供任何統計檢定名或 *P* 值**：正文僅口頭宣稱「significantly more correlated than expected by chance」，正文與圖說均未印出檢定方法與 *P* 值；此外 `Excluded` 曲線在 r ≈ −0.2 處的負相關峰亦大幅回升，顯示部分正向高相關確與引發細胞體反應之氣味相關。

#### 3.2 `Mz19` 光遺傳全細胞記錄顯示多爪連結顯著高於隨機預期（圖 3）

在 80 顆隨機記錄的 KC 中，39 顆有清楚突觸反應且染色完整，接觸 `Mz19` ChR2+ PN 膨大的爪數分布為：1 爪 n = 17、2 爪 n = 14、3 爪 n = 6、5 爪 n = 2（圖 3a–g；TTX 與 mecamylamine 驗證為動作電位依賴之膽鹼性傳遞，SI Fig. 1；少數單爪接觸多顆膨大，SI Fig. 2）。相較於二項分布隨機預期（$p = 0.05$，1,000 次模擬 99% CI），2、3、5 爪細胞數皆顯著高於隨機（單顆出現 5 爪隨機機率 $p < 0.00001$）、1 爪低於隨機；即使改用 Caron 2013 的 $p = 0.14$，3 爪與 5 爪仍高於隨機。

![Figure 3：以 Mz19 光遺傳刺激結合全細胞記錄與事後染色量測 PN→KC 連結數（註：作者稿分格字母與圖說錯位）](../../assets/gruntman2013-fig3.jpg)

<small>圖片出處：Gruntman & Turner. *Nat Neurosci* 16(12): 1821–1829 (2013)，Figure 3。© 2013 Springer Nature 教學引用（NIH HHS 作者稿）；全文見 [PMC3908930](https://pmc.ncbi.nlm.nih.gov/articles/PMC3908930/)。</small>

> **原圖說節錄（Figure 3）：** Detecting functional and anatomical connectivity between PNs and KCs using ChR2-based stimulation. (a) Experimental schematic (3 of 54 glomeruli). (b) PN spiking responses to photostimulation [圖面實標 c]. (c) Mean PN spiking rates (n=8) [圖面實標 f]. (d) Postsynaptic responses of an example KC (n=50 trials). (e) Overlay of single trial responses [圖面實標 g]. (f) Examples of PN to KC connections (scale bar 2 µm) [圖面實標 b]. (g) Comparison of connected claws expected from random connectivity (blue bars, 99% CI, p=0.05) with observed (red dots; 2 KCs with 5 claws, random p < 0.00001) [圖面實標 e].

**圖說中譯：** 圖 3：以 ChR2 光刺激偵測 PN 與 KC 之功能與解剖連結。(a) 實驗示意。(b/圖面 c) PN 光刺激放電點陣圖。(c/圖面 f) PN 平均放電率（n = 8）。(d) 範例 KC 突觸後反應（n = 50 試次）。(e/圖面 g) 單次疊加反應曲線。(f/圖面 b) 共軛焦 PN–KC 接觸影像（比例尺 2 µm）。(g/圖面 e) 實測連結爪數（紅點）對隨機二項分布 99% CI（藍條，$p = 0.05$）。

**解讀：**
1. **作者稿兩項重大圖文不一致**：(1) 圖面字母 b、c、e、f、g 依序對應圖說 f、b、g、c、e，僅 a 與 d 相符；(2) 圖面 e（圖說 g）實際繪出的 1–5 爪紅點機率約為 0.19、0.16、0.14、0、0.025，與正文及圖 5a 的 17、14、6、0、2 / 80（換算機率 0.2125、0.175、0.075、0、0.025）明顯不符（3 爪紅點幾乎是 0.075 的兩倍高）。
2. **光刺激 PN 動態非自然**：圖面 f（圖說 c）顯示藍光起始瞬間 PN 放電率飆破 300 Hz 才回落至 ~100 Hz 平台，作者自陳此瞬態峰比自然氣味反應更顯著。

#### 3.3 樹突輸入呈被動線性至次線性加總，無超線性放大（圖 4）

光刺激開始約 30 ms 後 KC 膜電位即達平台，後續 PN 持續 >100 Hz 放電亦不再推近閾值（圖 4a）。以 1 爪平均反應乘以爪數作為線性預測時，2 爪實測與線性預測無顯著差異（未列 *P* 值），3 爪呈次線性趨勢（圖說則直接斷言次線性），5 爪（n = 2）次線性更明顯，全時長均未見超線性放大（圖 4c）。在 7 顆 KC 改變 3 ms 胞體電流脈衝與 10 ms 光刺激的相對時間差，實測／線性加總預測比值始終貼近 1.0（圖 4d–e）；在不同保持膜電位（holding membrane potentials）下給光或單獨注電流亦未見電壓依賴性放大（SI Fig. 5）。

![Figure 4：多爪突觸輸入在 KC 樹突呈線性至次線性被動加總](../../assets/gruntman2013-fig4.jpg)

<small>圖片出處：Gruntman & Turner. *Nat Neurosci* 16(12): 1821–1829 (2013)，Figure 4。© 2013 Springer Nature 教學引用（NIH HHS 作者稿）；全文見 [PMC3908930](https://pmc.ncbi.nlm.nih.gov/articles/PMC3908930/)。</small>

> **原圖說節錄（Figure 4）：** Additivity of synaptic input in KCs. (a) Average timecourses of KC membrane potential grouped by connected claws (CC). (b) Mean peak responses of KCs with n connected claws; insets show individual KCs. (c) Multiple synaptic inputs interact sublinearly in KCs (observed vs. linear prediction from 1CC; bars ± SEM). (d) Overlay of responses to combined photostimulation and somatic current injection at three relative timings. (e) Observed/Expected ratio across relative timings (n=7 KCs).

**圖說中譯：** 圖 4：KC 突觸輸入的加總性。(a) 依連結爪數分組之平均膜電位時間曲線。(b) 各連結爪數平均峰值反應（小圖為個別 KC）。(c) 實測反應對 1 爪線性預測（3 爪與 5 爪落於線性預測下方）。(d–e) 樹突光刺激與胞體電流注入不同時間差之疊加曲線與實測／預期比值（n = 7）。

**解讀：**
1. **圖 4b 圖面與正文／圖說矛盾**：正文第 6 頁與圖 4b 圖說皆寫反應幅度隨連結爪數增加，但圖 4b 實際曲線上在 50–250 ms 長刺激下，5CC（深藍線，n = 2，峰值約 8.5 mV）明顯**低於** 2CC（250 ms 約 9.6–9.8 mV）與 3CC（100 ms 約 10.4–10.6 mV），圖 4a 亦同（5CC 峰值約 −47 mV 低於 3CC 約 −44 mV；僅在 1–10 ms 短刺激時 5CC 略高）。在被動電纜物理中分流效應可解釋 5CC 遠低於線性預測（~22 mV），但無法使同質細胞 5CC 曲線反低於 2CC/3CC，主因顯係 5CC 樣本極小（n = 2）的抽樣變異。

#### 3.4 需活化過半數樹突爪才跨越放電閾值，但容許少數單爪例外（圖 5）

在第一批 39 顆有突觸反應的 KC 中，僅 **2 顆**出現穩定放電（>0.5 spikes/trial），分別連結 3 爪與 5 爪（另有 2 顆低連結細胞出現微弱光誘發放電但伴隨非典型自發放電且反應較不可靠，未計入，圖 5a）。在第二批獨立篩選的 **191 顆** KC 中，13 顆染色完整的穩定放電細胞分別連結 1 爪（n = 2）、2 爪（n = 3）、3 爪（n = 1）、4 爪（n = 6）與 6 爪（n = 1）（另 2 顆不放電陰性對照）。跨過閾值後，放電次數與連結爪數幾乎無關（$R^2 = 0.02$，圖 5c）；但借用第一批擬合之幾何分布推估各爪數分母後，放電比例在 **3 爪跨到 4–6 爪**時大幅躍升（圖 5d，KC 平均 7 爪，即多數需活化過半數輸入）。由於 2/191 顆單爪即穩定放電且單一 EPSP 幅度變異大（SI Fig. 6），且多數 KC 僅需部分子集爪共活化即可放電，多種不同 PN 模式皆可驅動同一 KC（簡併解碼器）。

![Figure 5：KC 跨越放電閾值通常需多爪共活化（4–6 爪比例躍升），但放電次數與爪數無關](../../assets/gruntman2013-fig5.jpg)

<small>圖片出處：Gruntman & Turner. *Nat Neurosci* 16(12): 1821–1829 (2013)，Figure 5。© 2013 Springer Nature 教學引用（NIH HHS 作者稿）；全文見 [PMC3908930](https://pmc.ncbi.nlm.nih.gov/articles/PMC3908930/)。</small>

> **原圖說節錄（Figure 5）：** Kenyon cells require activation of multiple dendritic claws to spike. (a) Histogram depicting subthreshold (grayscale) and suprathreshold (z-axis) responses in synaptically connected KCs (n=39; only 2 reliable spikers: 3CC and 5CC). (b) Example KC spiking rasters from distinct dataset (n=191 recorded, 13 reliable spikers reconstructed). (c) Number of spikes vs. connected claws (n=13 spiking KCs). (d) Proportion of KCs spiking across connectivity levels (4–6CC combined); inset shows geometric fit expected (blue, 99% CI) vs. observed spiking frequency (red).

**圖說中譯：** 圖 5：KC 需活化多隻樹突爪才會放電。(a) 第一批 39 顆連結 KC 之閾下（灰階）與閾上（高度）反應，僅 2 顆穩定放電（3 爪與 5 爪）。(b) 第二批獨立篩選（n = 191，重建 13 顆）之放電點陣圖。(c) 13 顆放電細胞之放電次數對連結爪數。(d) 依幾何分布分母換算之各連結爪數放電比例（4–6 爪合併）。

**解讀：**
1. **圖 5d 仰賴跨批次幾何分布假設**：除 2 顆陰性對照（僅 1 顆染色成功）外，第二批未重建未放電細胞，且第一批 80 顆中有 41 顆為無反應中止或染色失敗，未報告各自比例；因此圖 5d 的比例估計高度依賴「第一批 39 顆幾何分布即代表整體連結分布」的假設。

### 四、討論

1. **對位矛盾 1.28（隨機 vs 偏置 PN→KC 連線）**：本篇與 [[s-caron-2013-random-convergence]] 同年發表，卻在活體爪調諧相關（圖 2C）與 `Mz19` 多爪連結率（圖 3g）雙雙得到**高於純隨機預期**的結果，支持區域化機率性連線模型（Tanaka 2004；Lin 2007），並預示十餘年後 [[s-chan-2026-biased-connectivity-categorization]] 與 [[s-cheng-2025-hybrid-pn-kc-networks]]（指出 DA1、VA1d 等費洛蒙嗅小球在 γ 葉偏置聚集）的連結體結論。
2. **純被動線性整合的計算意義**：與蝗蟲 KC 的主動放大不同，果蠅 KC 樹突呈被動電纜，正好保留嗅葉經除法常態化（[[c-divisive-normalization]]）後線性可分的 PN 表徵格式，再靠較高放電閾值實現多爪共活化篩選。

### 五、問題與限制

1. **光遺傳僅涵蓋 3 個嗅小球且未分 KC 亞型**：`Mz19` 只標記 DA1、DC3、VA1d（含費洛蒙球），偏置未必能推廣至全 54 球；5 爪樣本僅 n = 2；未對全細胞記錄的 KC 區分 γ、α′/β′、α/β 亞型，而活體成像則刻意熱休克偏好標記 α′/β′ KC 且僅測 10 種高濃度（5% 飽和蒸氣）氣味。
2. **未納入抑制性迴路與觸角自發輸入**：光遺傳實驗移除觸角以降低雜訊，且作者明言未探討抑制性迴路元件（文中引蝗蟲 GGN，未具名果蠅 [[e-apl-neuron]]）對稀疏度與選擇性的貢獻。
3. **技術與取樣缺口**：活體成像未能完整量測每顆 KC 的全部樹突爪，亦無法同步電生理校準細胞體鈣訊號與放電之對應；ChR2 藍光誘發之 PN 瞬態峰值 >300 Hz 異於自然氣味；第一批 41/80 未重建細胞的組成與第二批排除染色失敗前的總放電細胞數均未報告；補充圖 1–6 與兩支影片未附於作者稿。
4. **（本庫稽核）單篇自身不一致 5 項**：(1) 作者稿圖 3 圖面分格字母 b、c、e、f、g 與圖說 f、b、g、c、e 嚴重錯位（僅 a、d 相符）；(2) 圖 3e（圖說 3g）實繪紅點機率（約 0.19、0.16、0.14、0、0.025）與正文及圖 5a（17、14、6、0、2 / 80，即 0.2125、0.175、0.075、0、0.025）不符；(3) 正文與圖 4b 圖說稱反應幅度隨爪數增加，但圖 4b 實際曲線上 5CC（約 8.5 mV）低於 2CC（約 9.6 mV）與 3CC（約 10.4 mV）；(4) 正文稱 3 爪有次線性「趨勢」，圖 4c 圖說直接斷言呈次線性；(5) 方法節第 12 頁前句寫產卵後發育 4 天熱休克，三行後改稱「孵化後 4 天」熱休克。另圖 2C 與圖 4c 均未印出統計檢定名與 *P* 值。

### 六、未來

**論文自陳的方向：** 在保留抑制性迴路的條件下，進一步檢驗抑制性元件與多元 PN 組合輸入如何共同決定 KC 選擇性，以及單一突觸強度調整如何重塑簡併解碼器的氣味調諧。

**本庫關注的後續：** 翌年 [[s-lin-2014-apl-sparse-decorrelation]] 補上本篇留白的抑制性迴路（[[e-apl-neuron]] 負回饋壓稀疏與去相關）；連結體端則由 [[s-li-2020-mb-connectome]]、[[s-chan-2026-biased-connectivity-categorization]] 與 [[s-cheng-2025-hybrid-pn-kc-networks]] 在全腦尺度重檢本篇對 `Mz19` 偏置連線的觀察。

**尚未被回答的：** (1) 在不同 KC 亞型（γ vs α′/β′ vs α/β）之間，多爪放電門檻與線性／次線性加總規律是否相同？(2) 在保留完整觸角與 APL 抑制的活體狀態下，跨過放電閾值所需的最小共活化爪數是否與去觸角光遺傳結果一致？

---

## 相關

- 主題：[[t-stereotypy-to-individualization]]
- 概念：[[c-sparse-coding]]、[[c-population-sparseness]]、[[c-divisive-normalization]]、[[c-whole-cell-patch-clamp]]
- 實體：[[e-kenyon-cell]]、[[e-projection-neuron]]、[[e-ok107-gal4]]、[[e-gcamp]]、[[e-ttx]]、[[e-mecamylamine]]、[[e-apl-neuron]]
- 來源：[[s-caron-2013-random-convergence]]、[[s-honegger-2011-sparse-coding-population]]、[[s-lin-2014-apl-sparse-decorrelation]]、[[s-chan-2026-biased-connectivity-categorization]]、[[s-cheng-2025-hybrid-pn-kc-networks]]、[[s-lazar-2026-olfactory-intelligence]]
- 待開頁面：`e-mz19-gal4`

---

## 出處

- Gruntman E, Turner GC. (2013). Integration of the olfactory code across dendritic claws of single mushroom body neurons. *Nature Neuroscience*, 16(12), 1821–1829. https://doi.org/10.1038/nn.3547 （免費作者稿：[PMC3908930](https://pmc.ncbi.nlm.nih.gov/articles/PMC3908930/)）
- 圖片版權聲明：本頁 5 張圖擷取自 PMC3908930 作者稿，版權屬原出版社 Springer Nature，僅供非商業教學與學術評論引用。
