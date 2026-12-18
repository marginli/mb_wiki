---
title: "Long-term social memory of mate copying in Drosophila melanogaster is localized in mushroom bodies"
citation: "Scientific Reports 15, 5262 (2025). doi: 10.1038/s41598-025-88535-x [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC11822108/)"
created: 2026-12-18
updated: 2026-12-18
tags: [source, active, mb-memory-dynamics]
confidence: high
---

<!-- 本機 PDF：papers/2025-Long-term%20social%20memory%20of%20mate%20copying%20in%20Drosophila%20melanogaster%20is%20localized%20in%20mushroom%20bodies.pdf -->

# Long-term social memory of mate copying in *Drosophila melanogaster* is localized in mushroom bodies
**黑腹果蠅交配模仿之長期社會記憶定位於蕈狀體**

| 項目 | 內容 |
|---|---|
| 出處 | Scientific Reports 15, 5262 (2025). doi: 10.1038/s41598-025-88535-x [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC11822108/) |
| 日期 | 線上發表：2025-02-12（收稿 2024-08-30・接受 2025-01-29） |
| 通訊作者 | Sabine Nöbel（sabine.noebel@zoologie.uni-halle.de） |
| 作者 | 共 3 人：Sabine Nöbel、Etienne Danchin、Guillaume Isabel |
| 機構 | 德國哈雷-維滕貝格馬丁路德大學動物學系；法國圖盧茲第一大學與 IAST；法國圖盧茲大學演化與生物多樣性實驗室（EDB UMR 5174）；法國圖盧茲大學動物認知研究中心（CRCA, CBI, CNRS UMR 5169） |
| 資料庫 | 原始資料集寄存於 Dryad：[doi:10.5061/dryad.gxd2547xf](https://doi.org/10.5061/dryad.gxd2547xf)（無公開程式碼連結） |
| 補充資料 | 線上補充資料（含遺傳雜交設計圖，doi:10.1038/s41598-025-88535-x；**本機 PDF 未附，本庫未取得**） |
| 編輯／審查 | 非具名審查制（*Scientific Reports* 未公開編輯與審查人姓名） |

> 本篇為本庫首篇探討「社會學習（交配模仿）」與長期社會記憶（long-term social memory, LTSM）神經基質的來源；末位作者 Guillaume Isabel 曾參與早期蕈狀體長期記憶經典研究（Isabel et al. 2004）。**本篇為 CC BY 4.0 開放取用**（© The Author(s) 2025），圖片與 PDF 可自由使用與散布（本庫依統一規則不將 PDF 納入 git，主圖四張依授權裁切重製並逐張標明出處與授權）。

---

## 為什麼重要

果蠅的「交配模仿（mate copying）」是動物界少數可在遺傳模式生物中重現的社會觀察學習：處女雌蠅隔著玻璃連續觀看五輪間隔示範（每輪見另一隻示範雌蠅選擇特定體色雄蠅交配），22–25 小時後就會偏好同色系雄蠅；若搭配從眾效應，這種長期社會記憶（LTSM）可跨世代形成局部文化傳統（Danchin et al. 2018）。然而，這類純粹透過視覺觀察建立的社會記憶，究竟是由特化的「社會腦迴路」負責，還是共用傳統非社會性古典制約（嗅覺或視覺）的蕈狀體（mushroom body, MB）分子與細胞路徑，過去缺乏長期記憶層次的細胞定位證據。

本篇沿用團隊前作（Nöbel et al. 2023，指出短期交配模仿記憶僅需 γ Kenyon 細胞表現 [[e-rutabaga]]）的遺傳救援策略，在 `rut^2080` 突變雌蠅中分別於 α/β（[[e-c739-gal4]]）、γ（`NP1131`）或兩者兼顧（[[e-mb247-gal4]]）的 [[e-kenyon-cell]] 回補功能性腺苷酸環化酶 `AC-Rut+`，結果顯示**單獨回補 α/β 或單獨回補 γ 皆不足以救回 22–25 小時的長期社會記憶，必須同時在 α/β 與 γ Kenyon 細胞表現 `AC-Rut+` 才能完全救援**。此外，將活體示範換成 2D 交配靜態照片（5 張間隔呈現）後，同樣的 `MB247` 雙葉救援依然成立，且餵食蛋白質合成抑制劑 [[e-cycloheximide]]（35 mM）會完全消除野生型的照片長期社會記憶，證明視覺社會長期記憶同樣仰賴新蛋白質合成與蕈狀體共現偵測器。

在本庫的知識座標中，本篇把 [[e-rutabaga]]、[[e-mb247-gal4]]、[[e-c739-gal4]]、[[e-cycloheximide]] 與 [[c-memory-consolidation]] 的討論由嗅覺／非社會視覺制約（如 [[s-vogt-2014-shared-visual-olfactory-circuits]]、[[t-visual-learning-circuits]]）推進至「社會觀察學習」，並凸顯一個有趣張力：作者先前指出觀看交配對雌蠅偏向獎賞性，但本篇卻發現其 `rutabaga` 葉區需求（α/β ＋ γ 同時必需）反而近似非社會**嫌惡** LTM（Blum et al. 2009），而非僅需 α/β 葉的非社會**獎賞** LTM（Trannoy et al. 2011）。同時，本篇實驗淘汰率極高（活體 64.5%、照片 51.9%）、未設 `UAS-rut+ / +` 效應子單親本對照與 α′/β′ 葉測試、事後檢定未做多重比較校正，且圖 1 C739 的 GLMM 報告值存在自由度與 *P* 值不符，引用時必須留意。

---

## 論文摘要（原文與中譯）

> Long-term social memory (LTSM) is a key feature to elicit the cultural inheritance of behaviour independently of genetics. However, the neurobiological basis of LTSM remains largely unknown. We previously used the *Drosophila* animal model, which is known to perform mate copying through observational learning of the mate choice of conspecifics to show that the expression of the *rutabaga* gene, a calcium/calmodulin-dependent adenylyl cyclase (AC-Rut+) that acts as a coincidence detector enabling associative learning, is necessary and sufficient in the γ-Kenyon cells (KCs) of the mushroom bodies (MBs). Here, we show that the expression of AC-Rut+ in both the γ- and the α/β-KCs is required for LTSM involving de novo protein synthesis in a mate-copying context, whether using demonstrations involving real flies or involving pictures of copulating conspecifics. Thus, pathways of short- and long-term memory show considerable overlap in the MBs across social vs. asocial learning contexts.

**中譯**（本節為忠實翻譯，非自撰內容）：

長期社會記憶（LTSM）是獨立於遺傳之外、引發行為文化遺傳的關鍵特徵。然而，LTSM 的神經生物學基礎至今大多未知。我們先前使用果蠅動物模型——已知能透過觀察學習同種個體的擇偶行為來進行交配模仿——證明 *rutabaga* 基因（一種作為共現偵測器以促成聯結學習的鈣／鈣調蛋白依賴型腺苷酸環化酶，AC-Rut+）在蕈狀體（MB）的 γ-Kenyon 細胞（KC）中表現，是必要且充分的。在此，我們證明無論示範採用活體果蠅或同種交配照片，在交配模仿情境中形成涉及新蛋白質合成的 LTSM，皆需要 AC-Rut+ 同時在 γ- 與 α/β-KC 中表現。因此，短期與長期記憶的路徑在社會與非社會學習情境之間的蕈狀體中具有相當大的重疊。

---

## 科普文

想像你搬到一座陌生的城市，想挑一間好吃的餐廳：如果你只經過一次、看見門口大排長龍，這個印象大概幾小時後就忘了；但如果你一連五天都在不同時段看見不同客人排進同一家綠招牌小店、跳過隔壁粉紅招牌的店，隔天你自己出門吃飯時，多半會直接走進綠招牌那家。在動物行為學裡，這種「看別人選什麼、自己隔天就跟著選」的能力叫做**交配模仿（mate copying）**的**長期社會記憶（long-term social memory, LTSM）**——黑腹果蠅的處女雌蠅隔著玻璃看別隻雌蠅和身上沾滿綠粉或粉紅粉的雄蠅交配，連續看五場間隔示範後，隔了一整天依然會偏好同色雄蠅。

但大腦處理這種「看別人談戀愛」的社會記憶，到底是用一套演化出來專管社交的特殊迴路，還是直接借用原本用來記住「哪個氣味會被電擊、哪個顏色有糖水」的通用記憶中樞？研究團隊鎖定果蠅大腦的記憶核心**蕈狀體（mushroom body, MB）**，裡面的內在神經元稱為 **Kenyon 細胞（Kenyon cells, KCs）**，分成 α/β、α′/β′、γ 三大葉區。他們利用一種天生缺少 **Rutabaga 蛋白（`AC-Rut+`，一種鈣離子／鈣調蛋白依賴型腺苷酸環化酶）** 的突變雌蠅——這個酵素就像大腦裡的「同時發生偵測器」，負責把兩個同時出現的訊號（雄蠅體色與交配畫面）黏成記憶。少了它，果蠅看再多場示範也記不住。

團隊先前已經知道，如果只考短期記憶，只要把 `AC-Rut+` 單獨放回 **γ 葉**的 Kenyon 細胞，突變雌蠅就能恢復交配模仿。**但當記憶拉長到隔天（22–25 小時）的長期社會記憶時，只修好 γ 葉不行、只修好 α/β 葉也不行，必須用 `MB247` 驅動品系同時把 `AC-Rut+` 放回 α/β 與 γ 兩塊葉區，突變雌蠅隔天才能穩定複製示範者的擇偶偏好。** 更驚人的是，為了確認雌蠅不是靠氣味、聲音或活體互動學習，作者把五場活體交配全換成五張「跟真果蠅一樣大（約 2.5 毫米）的 2D 交配照片」，結果只看靜態照片的雌蠅一樣能建立 24 小時記憶、一樣能靠 `MB247` 雙葉回補救回，而且只要事前餵食阻斷新蛋白質合成的藥物**環己醯亞胺（cycloheximide, CXM）**，野生型雌蠅隔天就會忘得一乾二淨、變回隨機亂選。這說明，即使刺激來源變成純視覺的社會資訊，大腦在蕈狀體裡動用的分子開關（Rutabaga 與新蛋白質合成）依然和非社會性學習高度重疊。

**不過，這份「社會記憶共用蕈狀體雙葉」的漂亮結論背後，藏著幾個解讀時不能忽略的實驗代價與缺口。** 第一，行為實驗的淘汰率極高：活體示範總共測了 1,644 隻雌蠅，卻刪掉了 1,061 隻（高達 **64.5%**，因為示範失敗、只有一隻雄蠅求偶或 30 分鐘內未交配）；照片示範也刪掉了一半以上（540 隻刪 280 隻，**51.9%**）。作者沒有按基因型列出各組淘汰比例，因此無法完全排除「留下來的樣本是否有選擇偏差」。第二，本篇把單獨救 γ 葉的結果判為失敗（與 0.5 隨機值無顯著差異），但這組和陽性對照組之間的差異其實也沒有達到顯著（*P* = 0.071），而雙葉救援組雖然顯著勝過突變對照（*P* = 0.034），但這些事後檢定並未做多重比較校正，且全篇缺少「只有 `UAS-rut+`、沒有 Gal4」的對照組，也完全沒測在傳統長期記憶鞏固中扮演關鍵角色的 α′/β′ 葉。**因此，本篇最扎實的貢獻是證實 2D 視覺社會觀察學習與長期社會記憶仰賴蕈狀體 α/β＋γ 葉的 `rutabaga` 表現與新蛋白質合成；但它尚未證明 α′/β′ 葉不參與，也不足以宣告社會與非社會長期記憶的迴路完全相同。**

---

## 專業文

### 一、概述

- **主要問題**：果蠅透過觀察同種交配建立的 24 小時長期社會記憶（LTSM）究竟定位在蕈狀體的哪些 [[e-kenyon-cell]] 葉區？單獨在 α/β 葉或 γ 葉回補 [[e-rutabaga]]（`AC-Rut+`）是否足以在 `rut^2080` 突變雌蠅中救援 LTSM，抑或需兩葉同時表現？以 2D 靜態照片取代活體示範時，是否動用相同蕈狀體葉區且依賴 *de novo* 蛋白質合成？
- **重要性**：將 [[e-rutabaga]] 空間救援實驗首次延伸至**社會觀察學習的 24 小時長期記憶**，在單一葉區解析度下直接比較社會 LTSM 與非社會嫌惡／獎賞嗅覺 LTM 的蕈狀體基質重疊與分歧；並以 2D 照片示範把每次實驗所需果蠅數由 18 隻降至 3 隻，為視覺社會記憶建立高度可控的純視覺範式。
- **發表當時的領域現狀（2025）**：Danchin et al. (2018) 證實果蠅經五輪間隔交配示範可形成依賴新蛋白質合成（CXM 敏感）的 24 h LTSM 並具從眾與文化傳承潛力；Nöbel et al. (2022, *Sci. Rep.*) 證明純 2D 靜態照片即足以誘發交配模仿；Nöbel et al. (2023) 確立交配模仿的習得／短期記憶（STM）僅需 γ-KC 表現 `AC-Rut+`。在非社會學習側，Vogt et al. (2014, 2016)（[[s-vogt-2014-shared-visual-olfactory-circuits]]）指出古典視覺與嗅覺記憶共用蕈狀體迴路，而操作型視覺模式學習則依賴中央複合體（Liu et al. 2006; Pan et al. 2009）；在非社會嗅覺 LTM 中，Blum et al. (2009) 顯示嫌惡 LTM 需要 α/β 與 γ 葉同時表現 `rutabaga`，Trannoy et al. (2011) 則顯示獎賞 LTM 僅需 α/β 葉，而 Akalal et al. (2010) 指出 γ 葉亦具獨立 LTM 痕跡。然而，視覺社會 LTSM 的細胞定位仍屬空白。

### 二、方法

```mermaid
flowchart TD
    A["品系與飼養<br/>Canton-S (WT)、rut2080、rut2080;UAS-rut+<br/>Gal4 回交 w1118(CS) ≥5 代：C739 (α/β)、NP1131 (γ)、MB247 (α/β+γ)<br/>25 °C、~60% RH、12:12 L:D；羽化後 2–6 h 無麻醉分性別，測時 3–4 日齡處女蠅"] --> C["蛋白質合成抑制（僅照片組 WT）<br/>示範前 20–25 h 餵食 35 mM CXM 蔗糖液"]
    A --> B["示範階段（5 輪間隔訓練）<br/>雙塑膠管（各 1.1×3 cm）中隔 16×16 mm 蓋玻片<br/>活體組：移入已開始交配之配對（綠或粉紅粉雄蠅）＋被拒異色雄蠅，每輪至交配結束（約 20 min）即移出，間隔 15–30 min<br/>照片組：25 張庫取 5 張 2.5 mm 原尺寸照片，每輪 25 min，紙板遮蔽間隔 15 min"]
    C --> B
    B --> D["單獨靜置<br/>移入個別食物管 22–25 h"]
    D --> E["擇偶測試（30 min）<br/>移除隔板，給兩隻新雄蠅（一綠一粉）<br/>僅保留「雙雄皆振翅求偶且 30 min 內交配」之重複<br/>活體：1644 測／棄 1061（留 583）；照片：540 測／棄 280（留 260）"]
    E --> F["統計分析（R 4.0.2）<br/>與 0.5 隨機值比較：雙尾二項檢定<br/>組間差異：二元邏輯斯 GLMM（lme4，固定效應含氣壓±照片 ID、隨機區組效應 6 試/組）＋ car Wald χ² ＋ 事後 Fisher 精確檢定"]
```

- **動物與遺傳**：示範蠅與測試雄蠅一律為 Canton-S 野生型，雄蠅以綠粉或粉紅粉隨機著色，所有雄蠅與雌蠅皆僅用一次（測試雄蠅永遠不同於示範雄蠅），全程溫和吸管操作、不用麻醉。三個 Gal4 驅動品系 [[e-c739-gal4]]（α/β-KC）、`NP1131`（γ-KC）、[[e-mb247-gal4]]（α/β＋γ-KC）先回交 `w^1118`（Canton-S 背景）至少 5 代，但雜交示意圖列於補充資料（**本庫未取得**）。
- **行為指標**：觀察雌蠅若與示範同色雄蠅交配得 1 分、異色得 0 分；組平均即**交配模仿指數（mate-copying index, MCI）**，0.5 為隨機選擇，顯著高於 0.5 代表交配模仿。
- **品質過濾與淘汰**：每輪以 6 組並排（紙板隔開防干擾）為一區組（block）。僅保留同時滿足 (i) 測試 30 分鐘內發生交配、(ii) 兩隻雄蠅在交配前皆主動振翅求偶之重複。活體實驗共測 1,644 隻、淘汰 1,061 隻（64.5%）；照片實驗共測 540 隻、淘汰 280 隻（51.9%）。
- **統計模型**：R 4.0.2，`lme4` 二元邏輯斯 GLMM，所有模型納入大氣壓力為固定效應（依前作 Dagaeff et al. 2016，作者稱納不納入氣壓皆不改變結論）、照片組另加照片編號（photo ID）為固定效應、並以 6 試並列之區組為隨機效應；以向後淘汰法從最高階交互作用開始逐步刪除不顯著效應（含主效應），用 `car` 套件 Wald χ² 檢定主效應，事後兩兩比較用 Fisher 精確檢定（惟 Methods 統計節漏未交代事後 Fisher 檢定，Results 亦未報告大氣壓力之統計值）。

### 三、結果

#### 3.1 活體示範下各蕈狀體葉區之 `rutabaga` 救援（Figure 1）

| 目標葉區（驅動品系） | 處理組（基因型） | 有效樣本數 *n* | MCI（圖 1 判讀） | 二項檢定 *P*（對 0.5） | 組內 GLMM（Wald χ²） | 事後 Fisher 精確檢定 |
|---|---|---:|---:|---:|---|---|
| **α/β-KC**（`C739`） | `rut/rut; C739/+`（突變對照） | 65 | 約 0.54 | 0.620 | χ² = 12.073, df = 2, *P* = 0.0005 ⚠️ | 突變 vs 救援：*n* = 129, *P* = 0.483 |
| α/β-KC（`C739`） | `rut/rut; C739/UAS-rut+`（救援組） | 64 | 約 0.47 | 0.708 | 同上 | 救援 vs 陽性對照：*n* = 128, *P* = 0.004 |
| α/β-KC（`C739`） | `+/+; C739/+`（陽性對照） | 64 | 約 0.73 | 0.0002 | 同上 | — |
| **γ-KC**（`NP1131`） | `rut/rut; NP1131/+`（突變對照） | 65 | 約 0.51 | 1.0 | χ² = 6.448, df = 2, *P* = 0.04 | 突變 vs 救援：*n* = 130, *P* = 0.725 |
| γ-KC（`NP1131`） | `rut/rut; NP1131/UAS-rut+`（救援組） | 65 | 約 0.55 | 0.457 | 同上 | 救援 vs 陽性對照：*n* = 131, *P* = 0.071 |
| γ-KC（`NP1131`） | `+/+; NP1131/+`（陽性對照） | 66 | 約 0.71 | 0.0008 | 同上 | — |
| **α/β＋γ-KC**（`MB247`） | `rut/rut;; MB247/+`（突變對照） | 65 | 約 0.46 | 0.620 | χ² = 8.5458, df = 2, *P* = 0.014 | 突變 vs 救援：*n* = 130, *P* = 0.034 |
| α/β＋γ-KC（`MB247`） | `rut/rut; UAS-rut+/+; MB247/+`（救援組） | 65 | 約 0.65 | 0.025 | 同上 | 救援 vs 陽性對照：*n* = 129, *P* = 0.705 |
| α/β＋γ-KC（`MB247`） | `+/+;; MB247/+`（陽性對照） | 64 | 約 0.70 | 0.002 | 同上 | — |
| **合計** | **9 組活體示範** | **583** | — | — | — | **總測試 1,644 − 淘汰 1,061 ＝ 583** |

> 依正文第 2–3 頁與 Figure 1 整理並驗算。正文未印出各組精確 MCI 數值，表內「約」值為自 Figure 1 柱高判讀；9 組 *n* 總和為 65+64+64+65+65+66+65+65+64 ＝ 583，與 Methods 報告之 1,644 − 1,061 精確吻合。⚠️ `C739` 之 GLMM χ² = 12.073 於 df = 2 時精確尾機率為 0.00239，原文報告 *P* = 0.0005 實為 df = 1 之數值（0.00051）。

![Figure 1：α/β、γ 與 α/β+γ Kenyon 細胞中回補 AC-Rut+ 對活體示範長期社會記憶之影響](../../assets/nobel2025-fig1.jpg)

<small>圖片出處：Nöbel, Danchin & Isabel. *Scientific Reports* 15:5262 (2025)，Figure 1。CC BY 4.0（© The Author(s) 2025）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11822108/)。</small>

> **原圖說（Figure 1）：** The Rut-AC+ is required in both the α/β- and γ-KCs to induce LTSM of mate copying. Although the *rut/rut* observer females we used in these experiments were not able to express a functional adenylyl-cyclase coincidence detector, some of the various constructs we used allowed us to re-establish the expression of the wild type *rutabaga* gene in very specific neuron subsets of the MB, namely the α/β-Kenyon cells (using the Gal4 driver line *C739*), the γ-Kenyon cells (using the Gal4 driver line *NP1131*) or both (using the Gal4 driver line *MB247*). Only the use of the latter UAS/Gal4 fully rescued mate copying. Statistics: above bars, P-values of the binomial tests of departure from random choice (represented by the dashed line), and that above the black horizontal bar is that of the treatment effect (GLMM). Grey bars represent post-hoc Fisher tests and error bars represent Agresti-Coull 95% confidence intervals.

**圖說中譯：** 誘發交配模仿的 LTSM 需要 Rut-AC+ 同時存在於 α/β- 與 γ-KC。雖然本實驗使用的 *rut/rut* 觀察雌蠅無法表現具功能的腺苷酸環化酶共現偵測器，但我們使用的數種遺傳建構得以在蕈狀體非常特定的神經元次群中重建野生型 *rutabaga* 基因的表現，分別為 α/β-Kenyon 細胞（使用 Gal4 驅動品系 *C739*）、γ-Kenyon 細胞（使用 *NP1131*）或兩者兼顧（使用 *MB247*）。唯有後者 UAS/Gal4 完全救援了交配模仿。統計：柱上方為偏離隨機選擇（虛線）之二項檢定 *P* 值，黑色水平線上方為處理效應（GLMM）之 *P* 值；灰色水平線代表事後 Fisher 檢定，誤差棒為 Agresti-Coull 95% 信賴區間。

**解讀：**
1. **中間群（`NP1131`，γ-KC）呈現灰色地帶而非乾淨的「無救援」**：`NP1131` 救援組（第 5 柱，MCI 約 0.55，二項 *P* = 0.457）雖未顯著高於 0.50，但與陽性對照 `+/+; NP1131/+`（第 6 柱，MCI 約 0.71）相比的 Fisher 檢定亦未達顯著（*P* = 0.071），且與第 8 柱 `MB247` 救援組（MCI 約 0.65）的 95% 信賴區間大幅重疊。作者據此斷言「γ-KC 不足以產生 LTSM」在單組檢定上成立，但缺乏直接跨群交互作用檢定來證明 `MB247` 顯著優於 `NP1131`。
2. **`MB247` 救援效應若做多重比較校正即落於邊緣**：右側 `MB247` 群內做了兩次事後 Fisher 檢定（突變 vs 救援 *P* = 0.034；救援 vs 陽性 *P* = 0.705），全文未報告任何多重比較校正（如 Bonferroni 或 Holm）。若對 2 次比較施以 Bonferroni 校正，*P* = 0.034 將變為 0.068（不顯著），使活體組的統計強度明顯弱於圖 2 照片組（*P* = 0.008）。
3. **GLMM 自由度與 *P* 值不符**：左側 `C739` 頂端標示 `p = 0.0005`（正文寫 `χ² = 12.073, df = 2, P = 0.0005`），但自由度為 2 時 χ² = 12.073 的精確尾機率為 **0.00239**；`0.0005` 實為 `df = 1` 的尾機率（0.00051）。另第 7 柱標示 `p = 0.62`（正文寫 `0.620`），且圖說稱蛋白為 `Rut-AC+`（正文一貫寫 `AC-Rut+`）。
4. **缺少效應子單親本對照**：三群皆有 `rut/rut; Gal4/+` 與 `+/+; Gal4/+`，但沒有任何一群包含 `rut/rut; UAS-rut+ / +`（無 Gal4）對照；雖因 `C739` 與 `NP1131` 皆未出現救援，間接支持 `UAS-rut+` 本身滲漏不足以救援，但遺傳設計上仍缺一角。

#### 3.2 2D 照片示範之 `MB247` 救援與環己醯亞胺（CXM）抑制（Figure 2）

| 處理組（基因型／處理） | 有效樣本數 *n* | MCI（圖 2 判讀） | 二項檢定 *P*（對 0.5） | 事後 Fisher 精確檢定 |
|---|---:|---:|---:|---|
| `rut/rut;; MB247/+`（突變對照） | 64 | 約 0.44 | 0.382 | vs 救援組：*n* = 129, *P* = 0.008 |
| `rut/rut; UAS-rut+/+; MB247/+`（`MB247` 救援組） | 65 | 約 0.68 | 0.006 | vs 野生型：*n* = 131, *P* = 0.707 |
| Wild type `(+/+)`（Canton-S 野生型） | 66 | 約 0.71 | 0.0008 | vs WT + CXM：*n* = 131, *P* = 0.0008 |
| Wild type `(+/+)` fed with CXM（35 mM CXM） | 65 | 約 0.42 | 0.215 | — |
| **合計** | **260** | — | — | **GLMM：χ² = 19.8341, df = 3, *P* = 0.0002；照片 ID *P* = 0.807；總測 540 − 棄 280 ＝ 260** |

> 依正文第 3、5 頁與 Figure 2 整理並驗算。4 組 *n* 總和為 64+65+66+65 ＝ 260，與 Methods 報告之 540 − 280 精確吻合。GLMM χ² = 19.8341、df = 3 對應精確尾機率 0.000184（四捨五入即 0.0002）。

![Figure 2：以 2D 交配照片示範時 MB247 救援與 CXM 蛋白質合成抑制之效應](../../assets/nobel2025-fig2.jpg)

<small>圖片出處：Nöbel, Danchin & Isabel. *Scientific Reports* 15:5262 (2025)，Figure 2。CC BY 4.0（© The Author(s) 2025）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11822108/)。</small>

> **原圖說（Figure 2）：** Establishment of LTSM in mate-copying experiments using photos in the demonstration. We expressed the wild type AC-Rut+ gene in the α/β- and γ-KCs of the MB with the Gal4 driver line *MB247* and used pictures of copulating flies instead of live demonstrations. Wild type (third bar) and wild type females fed with the protein synthesis blocker CXM (fourth bar) were used as control. Statistics: above bars, P-values of the binomial tests of departure from random choice (represented by the dashed line), and that above the horizontal bar is that of the treatment effect (GLMM) including post-hoc tests in grey. Error bars represent Agresti-Coull 95% confidence intervals.

**圖說中譯：** 在示範中使用照片建立交配模仿之 LTSM。我們利用 Gal4 驅動品系 *MB247* 在蕈狀體的 α/β- 與 γ-KC 中表現野生型 AC-Rut+ 基因，並以交配果蠅的照片取代活體示範。以野生型（第三柱）與餵食蛋白質合成阻斷劑 CXM 的野生型雌蠅（第四柱）作為對照。統計：柱上方為偏離隨機選擇（虛線）之二項檢定 *P* 值，水平線上方為處理效應（GLMM）之 *P* 值，灰色為事後檢定。誤差棒代表 Agresti-Coull 95% 信賴區間。

**解讀：**
1. **照片示範的效應反較活體更清晰，但遺傳背景對照換成了野生型**：照片組 `MB247` 救援（MCI 約 0.68，*P* = 0.006；對突變對照 Fisher *P* = 0.008）的訊噪比比活體組更強（即便經 3 次比較 Bonferroni 校正，0.008 × 3 = 0.024 仍顯著），同時總淘汰率也由 64.5% 降為 51.9%。然而，陽性對照由圖 1 的 `+/+;; MB247/+` 改成了純 Canton-S `(+/+)`，不再控制 `MB247` 驅動子本身的遺傳背景效應。
2. **蛋白質合成依賴性只測在野生型，未測在 `MB247` 救援組，且缺載體對照**：圖 2 僅證明野生型雌蠅餵食 35 mM CXM 蔗糖液後失去照片 LTSM（MCI 約 0.42，對未餵藥 WT *P* = 0.0008），並未對 `MB247` 救援組施予 CXM，亦未報告未含 CXM 之純蔗糖液餵食對照組（vehicle control），也未在本篇檢驗 CXM 是否損害短期交配模仿或一般視覺／求偶能力。
3. **未驗證照片示範下的 `C739` 與 `NP1131`**：照片實驗僅重複了 `MB247`，未重複單葉驅動品系 `C739` 與 `NP1131`；因此「無論活體或照片皆需 α/β 與 γ 雙葉」在照片側實際上只證明了「雙葉充分」，並未直接證明「單葉不充分」。

#### 3.3 實驗裝置與時間軸（Figure 3、Figure 4）

![Figure 3：活體示範與照片示範之雙塑膠管實驗裝置示意圖](../../assets/nobel2025-fig3.jpg)

<small>圖片出處：Nöbel, Danchin & Isabel. *Scientific Reports* 15:5262 (2025)，Figure 3。CC BY 4.0（© The Author(s) 2025）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11822108/)。</small>

> **原圖說（Figure 3）：** Schematic drawing of the experimental set-ups used. On the left you can see the normal set-up with live demonstrations and mate-choice tests of the experiments with pictures. The modified set-up for demonstrations with pictures instead of living flies is on the right.

**圖說中譯：** 所使用實驗裝置之示意圖。左側為活體示範與照片實驗擇偶測試所用之常規裝置；右側為以照片取代活體果蠅進行示範的改良裝置。

**解讀：**
1. **隔絕非視覺線索的物理限制**：常規裝置（左）以 16 × 16 mm 顯微蓋玻片夾在兩段 1.1 × 3 cm 塑膠管之間，理應阻擋大部分揮發性氣味與接觸費洛蒙，但未說明蓋玻片與管口是否完全氣密，亦無法完全排除示範雄蠅求偶歌的聲學震動；這正是右側照片裝置（右）的關鍵價值——完全去除活體示範的化學與聲音線索，證實純 2D 視覺影像足以驅動 24 h 社會記憶。
2. **圖與正文編號錯置**：Methods 第 7 頁「Proof of concept using photos during the demonstration」首句引用 `(Fig. 4)` 來指向照片示範，但圖 4 實為活體示範流程圖，照片裝置應為 **Fig. 3（右）**。

![Figure 4：活體示範五輪間隔訓練與 22–25 小時後擇偶測試流程圖](../../assets/nobel2025-fig4.jpg)

<small>圖片出處：Nöbel, Danchin & Isabel. *Scientific Reports* 15:5262 (2025)，Figure 4。CC BY 4.0（© The Author(s) 2025）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11822108/)。</small>

> **原圖說（Figure 4）：** Schematic drawing of the experimental protocol with live demonstrators. The demonstration phase consisted of five successive observation phases with already mating couples of the same colour. The observer female remains in the same compartment of the whole demonstration phase, only demonstrators were replaced After the last demonstration, the observer female was transferred to a food vial for 22–25 h and tested afterwards with two new males.

**圖說中譯：** 活體示範實驗流程示意圖。示範階段包含五次連續觀察，每次呈現已開始交配的同色配對。觀察雌蠅於整個示範階段皆留在同一隔間中，僅更換示範者。最後一次示範後，觀察雌蠅被移入食物管中 22–25 小時，隨後以兩隻新雄蠅進行測試。

**解讀：**
1. **活體與照片示範之時間參數不完全對齊**：活體示範採直接移入已交配對並於分開時移出（交配約 20 分鐘；原文所述 30 分鐘為一般單次示範上限，5 輪間隔實作未明定上限）、輪間休息 15–30 分鐘；照片示範則固定每輪 25 分鐘、輪間遮蔽 15 分鐘。兩者皆為 5 輪間隔訓練並於 22–25 h 後測試，但每輪暴露時長與間隔變異度不同，比較兩組 MCI 幅度時須留意。
2. **圖說排版疏漏**：原圖說 `only demonstrators were replaced After the last demonstration` 漏掉句點。

### 四、討論

- **社會與非社會學習在蕈狀體的重疊（中等強度證據）**：結合團隊前作（Nöbel et al. 2023，交配模仿 STM 僅需 γ-KC 表現 `AC-Rut+`）與本篇（24 h LTSM 需 α/β ＋ γ-KC 同時表現 `AC-Rut+`），支持「社會觀察學習直接沿用蕈狀體古典制約之核心分子與葉區路徑，差異主要在上游感官輸入與下游行為輸出」的通用迴路假說。
- **與非社會獎賞／嫌惡 LTM 的葉區分歧（有趣但未解）**：作者在討論中主動指出一個出乎意料的對照——團隊先前（Nöbel et al. 2022 *Behav Ecol*）主張雌蠅複製「接受」而非「拒絕」，意即觀看交配偏向正價性獎賞；然而本篇 `AC-Rut+` 需求（α/β ＋ γ 缺一不可）反而與非社會**嫌惡**電擊 LTM（Blum et al. 2009）一致，而與非社會**糖水獎賞** LTM 僅需 α/β-KC（Trannoy et al. 2011）不同。作者據此推測 γ-KC 可能協助維持 α/β-KC 的 `AC-Rut+` 依賴型 LTSM，但未提供生理或時間窗實驗驗證。
- **2D 照片範式的方法學價值（強證據）**：在單一實驗中同時把每重複所需果蠅由 18 隻減至 3 隻（下降 83.3%）、淘汰率由 64.5% 降至 51.9%，且消除活體示範的氣味／聲音與交配時長變異，對未來自動化與神經成像研究極具實用性。

### 五、問題與限制

1. **極高的樣本淘汰率與未報告之分組流失**：活體組 1,644 測棄 1,061（64.5%）、照片組 540 測棄 280（51.9%），且未按基因型或 CXM 處理分別列出淘汰原因與比例，無法排除特定基因型（如 `rut^2080` 或 CXM 餵食）因求偶接受度改變造成的選擇偏差。
2. **未檢驗 α′/β′ Kenyon 細胞與發育期效應**：本篇僅測試 `C739`（α/β）、`NP1131`（γ）與 `MB247`（α/β＋γ），完全未測試 α′/β′-KC（如 `c305a`），儘管導言自行引用 Krashes et al. (2007, 2008) 強調 α′/β′ 輸出對鞏固至關重要；此外，`UAS-rut+` 為全程持續表現（未加 `tub-Gal80^ts` 溫控），無法區分發育期結構救援與成蟲期學習當下之急性共現偵測功能。
3. **驅動品系殘餘表現未控制**：Methods 自承 `C739`、`NP1131`、`MB247` 皆具殘餘非目標表現（引 Aso et al. 2009），且未使用 `MB-Gal80` 排除蕈狀體外表現，亦未在照片組重複 `C739` 與 `NP1131`。
4. **多重對照組缺漏**：(a) 全篇缺少 `rut/rut; UAS-rut+ / +`（效應子單親本）對照；(b) 圖 2 陽性對照由 `+/+;; MB247/+` 換為 Canton-S WT，未控 `MB247` 背景；(c) CXM 僅施於 WT、未施於 `MB247` 救援組，且未明列純蔗糖液載體對照與 CXM 下之短期記憶／視覺功能對照。
5. **本庫稽核出、論文未處理之統計與文本不一致**：
   - ⚠️ **GLMM 自由度與 *P* 值不符**：`C739` 報告 `χ² = 12.073, df = 2, P = 0.0005`（圖 1 與正文第 2 頁皆同），但 df = 2 之精確 *P* 值為 0.00239，0.0005 實為 df = 1 之結果（0.00051）。
   - ⚠️ **事後檢定未做多重比較校正與 `NP1131` 灰色區**：各群事後 Fisher 精確檢定未見校正；若施以 Bonferroni 校正，活體 `MB247` 救援對突變對照（*P* = 0.034）將失顯著（0.068），且 `NP1131` 救援組與其陽性對照亦無顯著差異（*P* = 0.071）。
   - ⚠️ **導言宣稱設「缺 Gal4 對照組」，與結果／圖表自相矛盾**：導言第 2 頁明寫 `"Females lacking either UAS-rut+ or lacking Gal4 were used as control groups"`，但 Results、Fig. 1、Fig. 2 與 Methods 全文實際皆無 `rut/rut; UAS-rut+ / +`（僅缺 Gal4）之效應子單親本對照組。
   - ⚠️ **性別與常染色體基因型術語兩處誤用**：Methods 第 7 頁將觀察雌蠅誤寫為 `rut^2080 hemizygous`（半合子僅適用 XY 雄蠅，XX 雌蠅為 `homozygous`，如 Results 第 2 頁所寫）；Results 第 2 頁另將常染色體驅動子 `C739/+` 誤寫為 `hemizygote copy of C739`（應為 `heterozygous`）。
   - ⚠️ **統計方法節漏列事後檢定且未報告氣壓統計值**：Methods 統計分析節完全未提 Results 與圖 1–2 大量使用之事後 Fisher 精確檢定；大氣壓力雖列為固定效應，Results 未報告任何 χ² 或 *P* 值。
   - ⚠️ **圖號錯引與小幅不一致**：Methods 第 7 頁照片示範首句誤引 `(Fig. 4)`（實為活體流程圖，照片裝置在 Fig. 3 右）；照片視角前句寫 `top or front view`、數句後寫 `top and lateral views`；Results 第 3 頁筆誤 `eight bar`（應為 `eighth`）；基因型寫法混用 `rut/rut; MB247/+` 與 `rut/rut;;MB247/+`；蛋白縮寫混用 `AC-Rut+`（正文）與 `Rut-AC+`（圖 1 圖說）；導言稱蕈狀體「約 4,000 顆 KC 在每側半腦形成三葉」（4,000 實為雙側總數，單側約 2,000–2,200 顆，易致誤讀）；圖 4 圖說漏句點。

### 六、未來

- **論文自陳的方向**：利用 2D 照片示範高度可控且省蠅的優勢，進一步自動化示範流程，並以蕈狀體 α/β 與 γ-KC 為起點向上游（視覺投射路徑）與下游（輸出神經元）追蹤社會學習迴路，釐清社會視覺 LTM 與非社會嗅覺（獎賞／嫌惡）LTM 在葉區需求差異的原因。
- **本庫關注的後續**：本篇為庫內首篇「社會觀察學習」來源，可與 [[s-vogt-2014-shared-visual-olfactory-circuits]]、[[t-visual-learning-circuits]] 並讀，檢驗視覺社會記憶是否同樣走 [[e-visual-projection-neuron]] → γ/αβ KC 的視覺輸入路線；另其 `rutabaga` 雙葉需求與 [[e-cycloheximide]] 敏感性，直接銜接 [[c-memory-consolidation]]、[[e-rutabaga]] 與 [[e-mb247-gal4]]。
- **尚未被回答的問題**：(1) 觀看交配時是哪一群 [[e-dopaminergic-neuron]]（PAM 或 PPL1）向 α/β 與 γ-KC 提供社會增強訊號？(2) α′/β′-KC、[[e-dal-neuron]] 或特定 [[e-mbon]] 是否參與交配模仿 LTSM 的鞏固與提取？(3) 僅在成蟲期誘導 `AC-Rut+`（加 `tub-Gal80^ts`）是否仍能救援 LTSM？

---

## 相關

- [[numbers]] — 登記活體與照片示範之有效樣本數（583／260）、淘汰率（64.5%／51.9%）、GLMM 與二項檢定統計量及 35 mM CXM 條件
- [[e-rutabaga]] — 本篇以 `rut^2080` 與 `UAS-rut+` 空間救援證明長期社會記憶需 α/β 與 γ-KC 同時表現 `AC-Rut+`
- [[e-mb247-gal4]] — 本篇唯一成功救援活體與照片長期社會記憶之 α/β＋γ 雙葉驅動品系
- [[e-c739-gal4]] — 本篇用以測試單獨 α/β-KC 回補 `AC-Rut+`（結果陰性）
- [[e-cycloheximide]] — 本篇以 35 mM CXM 餵食 20–25 h 證明 2D 照片長期社會記憶依賴新蛋白質合成
- [[e-kenyon-cell]] — 社會學習短期（γ）與長期（α/β＋γ）記憶之葉區分工
- [[c-memory-consolidation]] — 5 輪間隔社會示範誘發 CXM 敏感之 24 h 鞏固記憶
- [[t-visual-learning-circuits]] — 純 2D 視覺照片即可驅動蕈狀體依賴之長期社會記憶，呼應古典視覺學習走蕈狀體之路徑
- [[s-vogt-2014-shared-visual-olfactory-circuits]] — 確立視覺與嗅覺古典制約共用蕈狀體迴路之前作
- 待開頁面：`e-np1131-gal4`、`c-mate-copying`、`c-long-term-social-memory`

## 出處

Nöbel, S., Danchin, E., & Isabel, G. (2025). Long-term social memory of mate copying in *Drosophila melanogaster* is localized in mushroom bodies. *Scientific Reports*, 15, 5262. https://doi.org/10.1038/s41598-025-88535-x

本篇以 CC BY 4.0 國際授權條款釋出（© The Author(s) 2025），圖片與內容可於標示出處之前提下自由使用與散布。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC11822108/ 免費閱讀。
