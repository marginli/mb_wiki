---
title: "Neuronal fatty acid oxidation fuels memory after intensive learning in Drosophila"
citation: "Nature Metabolism 7, 2438–2450 (2025). doi: 10.1038/s42255-025-01416-5 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12727536/)"
created: 2026-12-25
updated: 2026-12-25
tags: [source, active, mb-memory-dynamics]
confidence: high
---

<!-- 本機 PDF：papers/2025-Neuronal%20fatty%20acid%20oxidation%20fuels%20memory%20after%20intensive%20learning%20in%20Drosophila.pdf -->

# Neuronal fatty acid oxidation fuels memory after intensive learning in *Drosophila*
**神經元脂肪酸氧化為果蠅高強度學習後的記憶供能**

| 項目 | 內容 |
|---|---|
| 出處 | Nature Metabolism 7, 2438–2450 (2025). doi: 10.1038/s42255-025-01416-5 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12727536/) |
| 日期 | 線上發表：2025-12-10；刊期：2025 年 12 月（收稿 2024-12-12・接受 2025-10-24） |
| 通訊作者 | Pierre-Yves Plaçais（pierre-yves.placais@espci.fr）、Thomas Preat（thomas.preat@espci.fr） |
| 作者 | 共 8 人：Alice Pavlowsky（共同第一）、Bryon Silva（共同第一）、Ruchira Basu、Amandine Correia Delecourt、David Geny、Lydia Danglot、Pierre-Yves Plaçais（共同監督）、Thomas Preat（共同監督） |
| 機構 | 巴黎高等物理化工學院（ESPCI Paris, CNRS, PSL Research University）腦可塑性組 Energy & Memory 團隊；巴黎精神與神經科學研究所（IPNP, INSERM U1266, Université Paris Cité）NeurImag 核心設施 |
| 資料庫 | 行為原始資料與成像處理資料以 Source Data 附於出版社線上版（本庫未下載）；分析程式沿用既有公開碼（Zenodo `10.5281/ZENODO.7118602`） |
| 補充資料 | Extended Data Figs. 1–6（**全部收錄於本機 PDF 後半段**）；Supplementary Tables 1–8（感官對照、qPCR 敲低效率與引子清單，**本機 PDF 未附，本庫未取得**） |
| 編輯／審查 | 責任編輯：Yanina-Yasmin Pesch；具名審稿人：Jaime de Juan-Sanz、Ilona C. Grunwald Kadow 與匿名審稿人 |

> **本篇為 CC BY 4.0 開放取用**（© The Author(s) 2025），圖片與 PDF 可自由使用與散布（本庫依統一規則不將 PDF 納入 git，主圖四張依授權 300 dpi 裁切重製並逐張標明出處與授權）。本篇與本庫已收錄之 [[s-frances-2026-sugar-sensor-ltm]] 及 [[s-roussel-2026-nadph-flim-metabolism]] 同屬 ESPCI Paris 的 Plaçais & Preat 團隊。

---

## 為什麼重要

神經生物學長期存在一條教條：高耗能的神經元在活體中幾乎只能依賴葡萄糖及其衍生物（丙酮酸、乳酸、丙胺酸）供能，脂肪酸（FA）β-氧化則被認為幾乎由膠細胞承擔。ESPCI 的 Plaçais & Preat 團隊先前已證明果蠅間隔訓練（5× spaced）形成的長期記憶（LTM）仰賴蕈狀體（[[e-mushroom-body]]）神經元上調粒線體**丙酮酸**代謝，而飢餓狀態下改由皮質膠細胞提供**酮體**；但「臨時抱佛腳式」的 **5× 集中訓練（5× massed，形成不依賴新蛋白質合成的 24 小時抗麻醉記憶 ARM）** 既不依賴丙酮酸、也不依賴酮體，其燃料來源始終成謎。

本篇以成蟲期專一遺傳敲低、活體 ATP FRET 成像（`AT1.03NL`）與 3D-STED 超解析影像，首度在健康活體腦中證明：**5× 集中訓練記憶仰賴一條完整的「皮質膠細胞→蕈狀體神經元」脂肪酸供能軸**——由皮質膠細胞合成脂肪酸並以載脂蛋白輸出，經蕈狀體神經元受體 `LRP1` 攝入，再透過脂解與胞內脂肪酸運送進入粒線體進行 β-氧化（`CPT1`、`MTPα`、`HAD1`）產製 ATP。

更關鍵的是，5× 集中訓練會重塑蕈狀體胞體粒線體網絡、增加大型粒線體密度；而**人工抑制粒線體分裂（敲降 `Drp1` 或 `Tango11`）增大粒線體即可提高基礎 ATP 消耗並顯著「增強」集中訓練記憶**（專一依賴脂肪酸氧化 `CPT1`，不依賴丙酮酸 `PDH` 或酮體 `ACAT1`），但代價是同時**損害間隔訓練 LTM**。本篇直接填補 [[c-energy-metabolism-memory]] 長期缺乏「膠細胞端實證」的重大空缺，並把果蠅三種記憶能量燃料（間隔＝丙酮酸、飢餓＝酮體、集中＝脂肪酸）拼圖完整化。

---

## 論文摘要（原文與中譯）

> Metabolic flexibility allows cells to adapt to different fuel sources, which is particularly important for cells with high metabolic demands. In contrast, neurons, which are major energy consumers, are considered to rely essentially on glucose and its derivatives to support their metabolism. Here, using *Drosophila melanogaster*, we show that memory formed after intensive massed training is dependent on mitochondrial fatty acid (FA) β-oxidation to produce ATP in neurons of the mushroom body (MB), a major integrative centre in insect brains. We identify cortex glia as the provider of lipids to sustain the usage of FAs for this type of memory. Furthermore, we demonstrate that massed training is associated with mitochondria network remodelling in the soma of MB neurons, resulting in increased mitochondrial size. Artificially increasing mitochondria size in adult MB neurons increases ATP production in their soma and, at the behavioural level, strikingly results in improved memory performance after massed training. These findings challenge the prevailing view that neurons are unable to use FAs for energy production, revealing, on the contrary, that in vivo neuronal FA oxidation has an essential role in cognitive function, including memory formation.

**中譯**（本節為忠實翻譯，非自撰內容）：

代謝彈性使細胞能適應不同燃料來源，這對能量需求極高的細胞尤為重要。相對地，身為主要耗能者的神經元，向來被認為基本上只仰賴葡萄糖及其衍生物來維持代謝。在此，我們以黑腹果蠅證明，高強度集中訓練後形成的記憶，仰賴昆蟲腦主要整合中樞——蕈狀體（MB）神經元中的粒線體脂肪酸（FA）β-氧化來產生 ATP。我們鑑定出皮質膠細胞是提供脂質以支持此類記憶使用脂肪酸的來源。此外，我們證明集中訓練伴隨著蕈狀體神經元胞體中的粒線體網絡重塑，導致粒線體體積增大。在成蟲蕈狀體神經元中人工增大粒線體體積會提高其胞體的 ATP 產生，並在行為層次上出人意料地提升集中訓練後的記憶表現。這些發現挑戰了「神經元無法利用脂肪酸產能」的既有觀點，反之揭示活體神經元脂肪酸氧化在包含記憶形成在內的認知功能中扮演不可或缺的角色。

---

## 科普文

長久以來，神經科學教科書都有一條幾乎不容置疑的鐵律：大腦神經元是個極度挑食的耗能大戶，只吃葡萄糖和它的衍生小分子（丙酮酸、乳酸），絕對不碰油膩的「脂肪酸」，因為燃燒脂肪酸容易產生傷細胞的活性氧自由基，這種粗活向來交給旁邊的膠細胞處理。但巴黎 ESPCI 的 Plaçais 與 Preat 團隊卻在果蠅身上發現了一個大例外——當果蠅進行「臨時抱佛腳」式的高強度連續訓練時，負責記憶的蕈狀體神經元竟會直接改燒脂肪酸來供能。

果蠅的氣味電擊訓練主要有兩種高強度排法：每次訓練中間休息的「間隔訓練（5× spaced）」，會形成需要合成新蛋白質、撐上一週的長期記憶（LTM）；連續做五輪不休息的「集中訓練（5× massed）」，則會形成不需新蛋白質合成、維持約 1–2 天的記憶（傳統歸為抗麻醉記憶 ARM）。這個團隊過去已經證明，間隔訓練燒的是粒線體丙酮酸、挨餓時改燒膠細胞送來的酮體，唯獨集中訓練既不吃丙酮酸也不吃酮體。這次作者把目標鎖定在脂肪酸燃燒流水線：他們用成蟲期溫控開關只在成蟲蕈狀體神經元中敲降負責把脂肪酸運進粒線體的閘門蛋白 `CPT1`，以及粒線體內分段拆解脂肪酸的兩種酵素 `MTPα` 與 `HAD1`。結果非常乾淨——三者敲降全部專一打垮「集中訓練」的 24 小時記憶，卻對「間隔訓練」的 24 小時記憶毫髮無傷；而且利用活體 ATP 螢光感測器搭配呼吸鏈阻斷劑量測，作者看到集中訓練後蕈狀體胞體（與負責提取集中記憶的突觸區）的 ATP 消耗速率明顯加快，但一旦敲降 `MTPα`，這股能量加速便徹底消失，且神經元胞體裡開始異常堆積一顆顆脂滴。

這些脂肪酸從哪裡來？作者一路往上游追，把整條「膠細胞送油→神經元燒油」的供應鏈一環一環拆出來驗證：在緊包著蕈狀體神經元胞體的「皮質膠細胞」裡，敲降脂肪酸合成限速酵素 `ACC`，或敲降負責把脂質打包外送的兩種載脂蛋白 `Apolpp`、`Apoltp`（會讓膠細胞內脂滴脹大），全都會專一損害集中訓練記憶；在神經元接收端，敲降脂蛋白受體 `LRP1`（同時消除訓練後的 ATP 上升）、負責拆解三酸甘油酯的脂解酶 `Bmm`（同時導致胞體脂滴堆積），以及細胞內運送脂肪酸的護送蛋白 `FABP`，結果在行為上全數一致——集中訓練記憶受損，而間隔訓練記憶照樣完好。

更令人驚艷的是第四張圖的「加分實驗」。過去在細胞培養中曾觀察到，當細胞改燒脂肪酸時，粒線體會彼此融合變大以提高效率。作者用 3D-STED 超解析顯微鏡觀察果蠅蕈狀體胞體，果然看到集中訓練 1 小時後，最小顆的粒線體變少、最大顆的粒線體變多。於是他們反過來測試因果：在成蟲蕈狀體中敲降負責「剪斷」粒線體的分裂蛋白 `Drp1`（或 `Tango11`），強迫粒線體融合變大。結果在還沒訓練的基礎狀態下，胞體 ATP 消耗就已經拉高到訓練後的水準，而且果蠅的**集中訓練記憶竟然顯著比野生型還要好**！再把 `CPT1` 一起敲降，這份記憶增強立刻消失；但敲降丙酮酸或酮體酵素則毫無影響。**這說明在活體腦中，提升粒線體燃燒脂肪酸的能力，本身就足以推高認知表現。**

**然而，這份「變大粒線體就能變聰明」的發現背後藏著一個不能忽略的代價與幾道方法限制。** 首先，人工把粒線體變大雖然讓「臨時抱佛腳（集中訓練）」考得更好，卻在延伸實驗裡明確**損害了「間隔訓練」的長期記憶**——因為間隔訓練需要把小粒線體運送到軸突遠端，大粒線體反而卡住了運輸，兩種記憶在粒線體形態上存在此消彼長的取捨。其次，本篇雖然把集中訓練 24 小時記憶當作抗麻醉記憶（ARM），卻全程沒有做冰水冷休克驗證；上游膠細胞與受體基因只用了單一條 RNAi 品系，脂滴實驗沒有加上成蟲期溫控開關，且所有影像實驗僅測雌蠅、未採盲測（細節見專業文「問題與限制」）。**儘管如此，本篇把果蠅三種記憶的燃料地圖（間隔燒丙酮酸、飢餓燒酮體、集中燒脂肪酸）徹底拼齊，並為本庫首度打開了皮質膠細胞向神經元送油的黑箱。**

---

## 專業文

### 一、概述

- **主要問題**：果蠅 5× 集中訓練（5× massed）形成的 24 小時記憶既不依賴粒線體丙酮酸代謝，也不依賴酮體氧化；蕈狀體（[[e-mushroom-body]]）神經元在活體中是否直接透過粒線體脂肪酸 β-氧化產製 ATP 支撐此類記憶？脂肪酸是來自神經元內庫還是由皮質膠細胞供應？粒線體網絡重塑（融合增大）是否具因果增效作用？
- **重要性**：打破「活體神經元幾乎不以脂肪酸 β-氧化供能」的傳統觀點，完整勾勒出 `皮質膠細胞（ACC → Apolpp/Apoltp）→ 蕈狀體神經元（LRP1 → Bmm → FABP → CPT1 → MTPα/HAD1 → 粒線體 β-氧化 ATP）` 的跨細胞代謝軸，並證明以遺傳方式促進粒線體融合（`Drp1` KD）可經由脂肪酸氧化單獨提升集中訓練記憶（同時犧牲間隔訓練 LTM）。
- **發表當時的領域現狀（2025）**：Plaçais et al. (2017)、Comyn et al. (2024) 與 Rabah et al. (2023) 已建立間隔訓練 LTM 仰賴皮質膠細胞糖解／丙胺酸供應與 KC 粒線體丙酮酸氧化；Silva et al. (2022) 建立飢餓時皮質膠細胞供應酮體；Pavlowsky et al. (2024) 顯示間隔訓練仰賴 Miro/Milton 粒線體軸突運輸，而集中訓練不依賴粒線體移動；Kumar et al. (2025) 與 Saber et al. (2025) 剛在體外培養神經元證明 DDHD2 脂解維持突觸 ATP。本篇將神經元脂肪酸 β-氧化推向活體認知功能層次。

### 二、方法

```mermaid
flowchart TD
    A["成蟲期專一 RNAi 敲降<br/>tub-Gal80ts;VT30559-Gal4（MB）/ R54H02-Gal4（皮質膠細胞）<br/>行為 18→30 °C 2–3 d；ATP 23→30 °C 3 d；STED 30.5 °C 3 d"] --> B["5× 集中訓練（5× massed）vs 5× 間隔訓練（5× spaced）<br/>OCT vs MCH 氣味電擊，24 h T 迷宮記憶分數<br/>（主圖 n = 8–22，全篇 n = 6–22 組）"]
    A --> C["活體雙光子 ATP FRET 成像<br/>UAS-AT1.03NL（胞體與 β′2 區室）<br/>5 mM 疊氮鈉阻斷呼吸鏈，量 90%–30% 斜率（s⁻¹）"]
    A --> D["脂滴（LD）與氧化脂質造影<br/>VT30559>LD-GFP（25 °C 無 Gal80ts，Olympus FV1000 60×）<br/>BODIPY493/503・C11-BODIPY581/591（Nikon A1R 100×）"]
    A --> E["3D-STED 超解析粒線體形態<br/>VT30559>UAS-mtDsRed，Leica SP8 STED 3DX<br/>依控制組四分位體積分為 4 級（0.05/0.14/0.34 µm³）"]
    B --> F["統計分析（GraphPad Prism 8.0）<br/>Mean ± SEM；兩組未配對雙尾 t 檢定<br/>多組 one-way ANOVA + Newman–Keuls 事後比較"]
    C --> F
    E --> F
```

- **果蠅品系與溫控誘導**：核心蕈狀體驅動子為 `tub-Gal80^ts; VT30559-Gal4`（全 KC），皮質膠細胞驅動子為 `tub-Gal80^ts; R54H02-Gal4`；行為實驗於 18 °C 發育、羽化後移至 30 °C 誘導 2–3 天（未誘導對照全程 18 °C）；活體 ATP 成像則於 23 °C 發育、30 °C 誘導 3 天；3D-STED 於 30.5 °C 誘導 3 天；`LD-GFP` 與 qPCR 全程 25 °C（無 `Gal80^ts`）。關鍵標的與獨立驗證：`CPT1`（`HMS00040`、`KK100935`）、`MTPα`（`HMS00660`、`GD11299` 配 `UAS-Dcr2`）、`HAD1`（`HMC05280` 與無效突變雜合子 `+/HAD1^nl`）、`ACC`（`GD3482`）、`Apolpp`（`HM05157`）、`Apoltp`（`HMC03294`）、`LRP1`（`HMS02875`）、`Bmm`（`JF09146`、`GD5139` 配 `UAS-Dcr2`；表現圖譜用 `Mi{Trojan-GAL4.1}bmm^MI13321-TG4.1`）、`FABP`（`HMS01163`、`KK116001`）、`Drp1`（`HMC03230`、`GD10456`）、`Tango11`、`PDH`（`KK107865`）、`ACAT1`、`GLaz`（2 條 RNAi）。各品系 qPCR（以 `α-Tub84B` 正規化）與感官對照列於未附之 Supplementary Tables 1–8。
- **行為實驗**：5× 集中訓練（連續 5 輪無間隔）與 5× 間隔訓練（含休息間隔），每組 40–50 隻果蠅於 24 小時後測 T 迷宮 24 h 記憶分數（全篇**未做冰水冷休克處理**）。
- **活體 ATP 成像**：表現低溫優化型 FRET 感測器 `UAS-AT1.03NL`（無功能對照為 `AT1.03RK`，Extended Data Fig. 2a），於訓練後施加 **5 mM 疊氮鈉（sodium azide）**阻斷粒線體呼吸鏈，量測 `ΔR/R0` 自基線 90% 降至 30% 之下降斜率（`Slope, s⁻¹`）估算阻斷前之粒線體 ATP 消耗速率；比較配對訓練（Paired）與非聯結對照（Unpaired）。
- **脂滴、過氧化脂質與 3D-STED**：神經元脂滴採持續性表現 `VT30559 > UAS-LD-GFP`（25 °C，**無 `tub-Gal80^ts`**，Olympus FV1000 60× NA 1.35 油鏡、473 nm 雷射），CellProfiler 4 3D 物件分割計算每 µm³ 脂滴密度與單顆體積；皮質膠細胞中性脂滴（`1 µM BODIPY493/503`）與脂質過氧化（`C11-BODIPY581/591`）採 Nikon A1R 100× NA 1.40 油鏡（`Bmm` 免疫染色 Fig. 3a 採 Nikon A1R 40× NA 1.15 水鏡）。3D-STED 以 `UAS-mtDsRed` 在 Leica TCS SP8 STED 3X（Acknowledgements 寫 STED 3DX）造影，依未配對對照組之四分位體積切點（`0.05`、`0.14`、`0.34 µm³`）分為 1–4 級計算最小包絡體積內密度。
- **統計**：GraphPad Prism 8.0，全篇以 `mean ± s.e.m.` 呈現；**明確聲明假設常態分佈但未做正式常態檢定**；兩組採未配對雙尾 Student's t 檢定，多組採 one-way ANOVA 接續 **Newman–Keuls** 成對比較（`P < 0.05`）。

### 三、結果

#### 3.1 蕈狀體神經元粒線體脂肪酸 β-氧化為集中訓練記憶與 ATP 消耗上升所必需（圖 1）

於成蟲蕈狀體敲降脂肪酸線粒體輸入限速酵素 `CPT1`（圖 1b：`n = 18, F2,51 = 4.40, P = 0.017`；第二條 RNAi `KK100935` `P = 0.0004`，ED Fig. 1b）或 β-氧化酵素 `MTPα`（圖 1c：`n = 20,22,22, F2,61 = 4.43, P = 0.016`；第二條 `GD11299` `P = 0.0016`，ED Fig. 1d）與 `HAD1`（圖 1d：`n = 18, F2,51 = 9.43, P = 0.0003`；`+/HAD1^nl` 突變株 `P = 0.0071`，ED Fig. 1f），全數專一損害 5× 集中訓練 24 h 記憶，但 5× 間隔訓練 24 h 記憶均正常（`P = 0.171 / 0.221 / 0.812`）且 18 °C 未誘導對照正常（ED Fig. 1a,c,e）。活體 `AT1.03NL` 成像顯示 5× 集中訓練加速蕈狀體胞體（圖 1e：`n = 12, t22 = 3.06, P = 0.0057`）與 β′2 突觸區（ED Fig. 2e：`P = 0.0243`）的 ATP 消耗斜率（5× 間隔訓練則無此變化，ED Fig. 2g `P = 0.304`），而敲降 `MTPα` 完全消除此加速（`n = 10,11, t19 = 0.06, P = 0.956`）。此外，敲降皮質膠細胞氧化脂質輸入蛋白 `GLaz` 不影響集中記憶，且 `C11-BODIPY581/591` 未測出脂質過氧化上升（ED Fig. 3）。以 `LD-GFP` 標記則見敲降 `CPT1` 或 `MTPα` 顯著增加蕈狀體胞體脂滴密度（圖 1g：`n = 7,8,7, F2,19 = 26.51, P = 0.000003`），單顆脂滴體積無顯著變化（圖 1h）。

![Figure 1：蕈狀體神經元粒線體脂肪酸 β-氧化為集中訓練記憶與胞體 ATP 消耗上升所必需](../../assets/pavlowsky2025-fig1.jpg)

<small>圖片出處：Pavlowsky, Silva, Basu et al. *Nature Metabolism* 7: 2438–2450 (2025), Fig. 1。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12727536/)。</small>

> **原圖說節錄（Fig. 1）：** FA mitochondrial β-oxidation is required in MB neurons for memory after massed training. (a) Pathway schema. (b–d) Adult MB KD of CPT1 (P = 0.017), MTPα (P = 0.016), HAD1 (P = 0.0003) impairs 5× massed but not 5× spaced 24-h memory. (e) AT1.03NL ATP slope increases after 5× massed (P = 0.0057, n = 12) and is abolished by MTPα KD (P = 0.956, n = 10, 11). (f–h) CPT1 or MTPα KD increases LD density (g: F2,19 = 26.51, P = 0.000003) without changing LD volume (h: n = 4, 8, 7; F2,16 = 0.71 and P = 0.051). Mean ± s.e.m.

**圖說中譯：** 蕈狀體神經元粒線體脂肪酸 β-氧化為集中訓練後記憶所必需。(a) 代謝路徑圖。(b–d) 成蟲 MB 敲降 `CPT1`、`MTPα`、`HAD1` 專一損害集中訓練 24 h 記憶。(e) `AT1.03NL` ATP 消耗速率上升與 `MTPα` 依賴性。(f–h) `LD-GFP` 脂滴密度上升而體積不變。

**解讀：** 本圖驗證嚴密（三個獨立酵素皆有第二條 RNAi 或突變株重複），但圖說出現兩項明顯統計撰寫錯誤：(1) **圖 1h 列出 `F2,16 = 0.71 and P = 0.051`**——在自由度 (2, 16) 下 `F = 0.71` 的真實 p 值為 **`0.506`**（`0.051` 顯係漏植小數位或數字錯置）；(2) 圖說尾段稱 `g and h` 以 `two-sided unpaired t-test` 分析，但實際列出的卻是三組 one-way ANOVA（`F2,19` 與 `F2,16`）。另外，圖 1f–h 的 `LD-GFP` 缺乏 `tub-Gal80^ts` 溫控，屬發育期起持續性敲降。

#### 3.2 皮質膠細胞合成並經脂蛋白輸送脂質至蕈狀體神經元（圖 2）

在成蟲皮質膠細胞（`tub-Gal80^ts; R54H02`）敲降脂肪酸合成限速酵素 `ACC`（圖 2a：`n = 15,15,14, F2,41 = 4.7, P = 0.014`）或脂蛋白支架 `Apolpp`（圖 2d：`n = 10, F2,27 = 5.1, P = 0.013`）與 `Apoltp`（圖 2e：`n = 15,16,15, F2,43 = 3.9, P = 0.029`），全數專一損害 5× 集中訓練記憶、不影響 5× 間隔訓練（`P = 0.591 / 0.107 / 0.945`）或 18 °C 未誘導對照（ED Fig. 4a–c）；且敲降 `Apolpp` 或 `Apoltp` 皆使皮質膠細胞 `BODIPY` 脂滴平均面積增大（圖 2b：`P = 0.012, n = 5`；圖 2c：`P = 0.013, n = 5,8`）。在神經元端，敲降脂蛋白受體 `LRP1` 同樣專一損害集中訓練記憶（圖 2f：`n = 15,12,10, F2,34 = 5.8, P = 0.007`；間隔 `P = 0.291`）並消除集中訓練誘發的胞體 ATP 消耗加速（圖 2g：對照 `P = 0.0027`，`LRP1` KD `P = 0.336`）。

![Figure 2：皮質膠細胞透過 ACC、Apolpp、Apoltp 供應脂質並經神經元 LRP1 攝入以維持集中訓練記憶](../../assets/pavlowsky2025-fig2.jpg)

<small>圖片出處：Pavlowsky, Silva, Basu et al. *Nature Metabolism* 7: 2438–2450 (2025), Fig. 2。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12727536/)。</small>

> **原圖說節錄（Fig. 2）：** Cortex glia provide lipids to MB neurons to sustain memory formation after massed training. (a) Cortex glia ACC KD impairs 5× massed (P = 0.014) not spaced memory. (b, c) Apolpp (P = 0.012) and Apoltp (P = 0.013) KD enlarge BODIPY LDs. (d, e) Apolpp (P = 0.013) and Apoltp (P = 0.029) KD impair 5× massed memory. (f, g) MB LRP1 KD impairs 5× massed memory (P = 0.007) and abolishes ATP slope increase (P = 0.336 vs control P = 0.0027).

**圖說中譯：** 皮質膠細胞提供脂質予蕈狀體神經元以支撐集中訓練記憶。(a) 皮質膠細胞 `ACC` 敲降損害集中記憶。(b, c) `Apolpp`/`Apoltp` 敲降擴大脂滴面積。(d, e) `Apolpp`/`Apoltp` 敲降損害集中記憶。(f, g) 神經元 `LRP1` 敲降損害集中記憶並消除 ATP 消耗上升。

**解讀：** 本圖為本庫 [[c-energy-metabolism-memory]] 首度補上膠細胞端遺傳實證；惟 `ACC`、`Apolpp`、`Apoltp`、`LRP1` 四個基因全數僅使用單一 RNAi 品系（未見第二條獨立 RNAi），且 `BODIPY` 脂滴面積（圖 2b–c）未附 `UAS-RNAi/+` 對照組、樣本數偏小（`n = 5–8`），更與 Methods 的 `0.37–1.5 µm²` 過濾下限存在數學矛盾（見問題與限制）。

#### 3.3 蕈狀體神經元內 `Bmm` 脂解與 `FABP` 胞內脂肪酸運送（圖 3）

以 `Trojan-GAL4` 確認三酸甘油酯脂解酶 `Bmm` 表現於蕈狀體胞體與萼部（圖 3a）。敲降 `Bmm` 增加胞體 `LD-GFP` 密度（圖 3c：`n = 7, t12 = 4.78, P = 0.0004`；體積不變圖 3d `P = 0.93`）並專一損害集中訓練記憶（圖 3e：`n = 11, F2,30 = 5.33, P = 0.011`；第二條 RNAi `GD5139` `P = 0.0025`，ED Fig. 5b）；敲降 `FABP` 亦專一損害集中訓練記憶（圖 3f：`n = 15, F2,42 = 7.22, P = 0.002`；第二條 `KK116001` `P = 0.00002`，ED Fig. 5d），間隔訓練均正常。圖 3g 統整整條皮質膠細胞至蕈狀體神經元粒線體之脂肪酸代謝路徑。

![Figure 3：蕈狀體神經元 Bmm 脂解與 FABP 胞內脂肪酸運送為集中訓練記憶所必需](../../assets/pavlowsky2025-fig3.jpg)

<small>圖片出處：Pavlowsky, Silva, Basu et al. *Nature Metabolism* 7: 2438–2450 (2025), Fig. 3。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12727536/)。</small>

> **原圖說節錄（Fig. 3）：** In MB neurons, Bmm lipolysis and FABP-mediated intracellular FA transport are required for memory formation after massed training. (a) Bmm Trojan-GAL4 expression in MB soma and calyx. (b–d) Bmm KD increases LD density (P = 0.0004, n = 7) without volume change (P = 0.93, n = 4, 7). (e, f) Adult MB Bmm KD (P = 0.011) and FABP KD (P = 0.002) impair 5× massed but not spaced memory. (g) Integrated pathway schema.

**圖說中譯：** 蕈狀體神經元之 `Bmm` 脂解與 `FABP` 胞內脂肪酸運送為集中訓練記憶所必需。(a) `Bmm` 於蕈狀體胞體與萼部表現。(b–d) `Bmm` 敲降增加脂滴密度。(e, f) `Bmm` 與 `FABP` 敲降專一損害集中記憶。(g) 完整代謝模型圖。

**解讀：** `Bmm` 與 `FABP` 均具兩條獨立 RNAi 重複驗證，證據穩健；惟 `Bmm` 與 `FABP` 未像 `MTPα`／`LRP1` 那樣補做 `AT1.03NL` 活體 ATP 成像，且圖 3b–d 之 `LD-GFP` 實驗仍無 `tub-Gal80^ts` 溫控，對照組 `n = 4`（圖 3d）樣本偏小。

#### 3.4 粒線體網絡融合增大促進脂肪酸氧化 ATP 並增強集中訓練記憶（圖 4）

3D-STED 超解析顯微影像顯示，5× 集中訓練 1 小時後，蕈狀體胞體中最大型粒線體（Category 4，>0.34 µm³）密度顯著上升（圖 4a：`n = 14, t26 = 3.08, P = 0.0049`），最小型（Category 1，<0.05 µm³）顯著下降（`**`）。在成蟲蕈狀體敲降粒線體分裂蛋白 `Drp1` 可提高較大型粒線體（Category 3 與 Category 4）密度（圖 4b，Category 1 不變 `P = 0.113`，與集中訓練圖 4a 降低 Category 1、提高 Category 4 之分布不完全等同），並在未配對基礎狀態下即把胞體 ATP 消耗速率拉高至與受訓對照組相當的水準（圖 4c：`F3,47 = 4.60, P = 0.0067`），且同時敲降 `MTPα` 可完全消除此基礎 ATP 上升（圖 4d：`F2,24 = 6.48, P = 0.0056`）。在行為上，敲降 `Drp1` 顯著**提升** 5× 集中訓練 24 h 記憶（圖 4e：`n = 21, F2,60 = 5.55, P = 0.0061`；第二條 `Drp1` RNAi `GD10456` `P = 0.0067` 及 `Tango11` RNAi `P = 0.0021`，ED Fig. 6f–g），但同時**損害 5× 間隔訓練記憶**（ED Fig. 6e–g，`P = 0.0325 / 0.0176 / 0.0040`）。雙敲降上位實驗顯示，同時敲降 `CPT1` 完全消除 `Drp1` 敲降帶來的集中記憶增強（圖 4f：`F4,105 = 12.29, P = 3×10⁻⁸`），而敲降丙酮酸代謝 `PDH`（圖 4g：`F4,99 = 6.71, P = 8×10⁻⁵`）或酮體代謝 `ACAT1`（ED Fig. 6h：`P = 2×10⁻⁶`）則保留增強效應。

![Figure 4：粒線體網絡融合增大促進蕈狀體脂肪酸氧化產能並增強集中訓練記憶](../../assets/pavlowsky2025-fig4.jpg)

<small>圖片出處：Pavlowsky, Silva, Basu et al. *Nature Metabolism* 7: 2438–2450 (2025), Fig. 4。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12727536/)。</small>

> **原圖說節錄（Fig. 4）：** Mitochondrial network remodelling facilitates ATP production through FA oxidation in MB neurons and improves memory after massed training. (a) 3D-STED 1 h after 5× massed training increases largest mitochondria (Cat. 4, P = 0.0049, n = 14) and decreases smallest (Cat. 1). (b) Drp1 KD mimics large mitochondria increase. (c, d) Drp1 KD elevates basal ATP consumption (P = 0.0067), abolished by MTPα KD (P = 0.0056). (e) Drp1 KD improves 5× massed memory (P = 0.0061, n = 21). (f, g) Enhancement is abolished by CPT1 KD (P = 3×10⁻⁸) but preserved under PDH KD (P = 8×10⁻⁵).

**圖說中譯：** 粒線體網絡重塑促進蕈狀體神經元經脂肪酸氧化產生 ATP 並改善集中訓練記憶。(a) 集中訓練後 1 h 3D-STED 粒線體四分位分布變化。(b) `Drp1` 敲降重現大型粒線體增加。(c, d) `Drp1` 敲降拉高基礎 ATP 消耗且為 `MTPα` 依賴。(e) `Drp1` 敲降提升集中訓練記憶。(f, g) 上位實驗證明此增益依賴 `CPT1` 而非 `PDH`。

**解讀：** 圖 4 是全篇最亮眼的增益（gain-of-function）因果論證，但需併看 Extended Data Fig. 6e–g 才不致片面解讀：**增大粒線體並非「全面增智」，而是把代謝偏向集中訓練 ARM、同時犧牲了依賴小粒線體軸突運輸的間隔訓練 LTM**。此外，圖 4f–g 雖有 5 組基因型，雙轉殖實驗組的 `UAS-Drp1 RNAi` 係改用第二條 `GD10456`（與圖 4e 的 `HMC03230` 不同），且對照組缺少單獨 `+/UAS-CPT1 RNAi`、`+/UAS-PDH RNAi` 與 `+/UAS-Drp1 RNAi`。

### 四、討論

1. **膠細胞—神經元燃料切換框架**：綜合本團隊系列作，皮質膠細胞依果蠅生理狀態與學習協定彈性切換輸送給蕈狀體的燃料——飽食間隔訓練送糖解產物（丙胺酸→丙酮酸，[[s-frances-2026-sugar-sensor-ltm]]）、飢餓時送酮體、高強度集中訓練送脂蛋白脂質（本篇）。**評價**：這套三分法在行為解離（5× massed vs 5× spaced）與活體 ATP 成像上高度一致，惟不同研究使用不同感測器（Pyronic vs AT1.03NL），尚未在同一批動物同時量測多燃料通量。
2. **粒線體融合增大與人類疾病關聯**：作者對照人類 `DDHD2` 脂解酶缺失造成認知障礙與小鼠 LTM 缺陷，提出脂蛋白攝入與融合增大可能是演化保守的代謝可塑性機制。**評價**：果蠅 `Drp1` 敲降雖增強 24 h 集中記憶，但同時損害間隔 LTM，長期抑制粒線體分裂的潛在毒性（軸突粒線體耗竭）並未於老齡果蠅檢驗。

### 五、問題與限制

1. **粒線體融合增強集中記憶的代價（作者自承）**：`Drp1` 與 `Tango11` 敲降在增強 5× 集中記憶的同時，顯著損害 5× 間隔 LTM（ED Fig. 6e–g），顯示兩種記憶對粒線體動態具相反需求。
2. **未區分全蕈狀體內哪一類 KC 亞群負責脂肪酸氧化**：全篇均使用泛 KC 驅動子 `VT30559-Gal4`（標記全部 α/β、α′/β′、γ 葉），未拆解是 α/β 還是 α′/β′（與 [[s-yang-2016-additive-arm-mb-subsets]] 兩條 ARM 迴路的對應關係未知，`？待查`）。
3. **本庫稽核——單篇自身不一致與方法學限制（至少 10 項）**：
   - **(a) Fig. 1h 統計數值明顯錯誤與檢定名矛盾**：圖說列 `F2,16 = 0.71 and P = 0.051`（實際 `F(2,16) = 0.71` 對應 `P = 0.506`），且同段尾句誤稱 `g and h` 使用 `two-sided unpaired t-test`（實為三組 ANOVA）；另 Fig. 1e（`P = 0.0057`）與 Fig. 2g（`P = 0.0027`）皆 `< 0.01` 卻僅標單星 `*`（Fig. 1 圖說亦漏列 `**P < 0.01`）。
   - **(b) `BODIPY493/503` 面積下限與圖 2b–c 數據數學矛盾**：Methods (p. 2447) 稱僅計入面積 `0.37–1.5 µm²` 之脂滴，但圖 2b–c 對照組平均面積僅約 `0.23` 與 `0.27 µm²`，絕大多數樣本低於 `0.37 µm²` 下限。
   - **(c) 未檢驗常態分佈、使用較寬鬆的 Newman–Keuls 檢定，且未盲測／性別偏差**：Methods 自承假設常態而未檢定、未隨機化亦未盲測（僅 STED 閾值設定盲測）；行為為雌雄混合但全部影像實驗僅用雌蠅（論文自引文獻正指 `Bmm` 與神經元脂滴具性別差異）；另 Methods 行為組隻數前後矛盾（p. 2445 寫 `30–40 隻` vs p. 2448 寫 `40–50 隻`）。
   - **(d) 共用對照影像未註明且 `LD-GFP` 無成蟲溫控**：Fig. 1f 左圖與 Fig. 3b 左圖為同一張影像且圖 1g–h 與圖 3c–d 共用控制組數據但圖說未註明；全部 `LD-GFP` 實驗（25 °C）未加 `tub-Gal80^ts` 溫控，且 Fig. 1h 與 Fig. 3d 對照僅 `n = 4`；Fig. 2b–c 缺 `UAS/+` 對照。
   - **(e) 上游膠細胞與受體基因（`ACC`、`Apolpp`、`Apoltp`、`LRP1`）全數僅用單一 RNAi 品系**，且 Supplementary Tables 1–8（全部 qPCR 驗證與感官對照數值）未附於本機 PDF（本庫未取得）。
   - **(f) Methods STED 誤植圖號與基因型**：p. 2446 將四分位體積圖誤引為 `Extended Data Fig. 3a`（實為 `6a`），同句 `tub-Gal80ts>UAS-mtDsRed` 漏寫 `VT30559`。
   - **(g) 全篇未做冰水冷休克驗證 ARM**，且疊氮鈉斜率法推估 ATP 消耗屬間接量測（與 [[c-energy-metabolism-memory]] 已知問題第 5 條同型）。

### 六、未來

**論文自陳的方向**：檢驗這種「皮質膠細胞→神經元」脂肪酸代謝對話是否專屬於記憶中樞蕈狀體，抑或也存在於其他複雜行為中樞。

**本庫關注的後續**：本篇直接充實 [[c-energy-metabolism-memory]]（新增第 6 列並首度補上膠細胞端實證）與 [[c-arm-asm]]（5× massed 24 h ARM 的專屬粒線體脂肪酸燃料），並與同團隊 [[s-frances-2026-sugar-sensor-ltm]] 及 [[s-roussel-2026-nadph-flim-metabolism]] 構成完整對照。

**尚未被回答的問題**：(1) 5× 集中訓練的脂肪酸 β-氧化發生在 α/β、α′/β′ 還是 γ KC？(2) 單次訓練後 3 小時冷休克 ARM 是否同樣仰賴此脂肪酸路徑？

---

## 相關

- [[c-energy-metabolism-memory]] — 本篇首度提供活體神經元脂肪酸 β-氧化與皮質膠細胞脂質供應之實證
- [[c-arm-asm]] — 本篇以 5× 集中訓練 24 h 記憶對照 5× 間隔訓練 LTM
- [[c-spaced-training]]、[[c-memory-consolidation]]
- [[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-gal80ts]]
- [[s-frances-2026-sugar-sensor-ltm]]、[[s-roussel-2026-nadph-flim-metabolism]]、[[s-yang-2016-additive-arm-mb-subsets]]
- [[numbers]] — 登記本篇 5× massed vs 5× spaced 行為、AT1.03NL ATP 斜率、LD 密度與 3D-STED 粒線體四分位數值
- 待開頁面：[[e-vt30559-gal4]]（已由 Toppe 2026 與本篇兩篇使用，達門檻留待週日門檻回查開頁）、`c-glia-neuron-metabolic-coupling`、`e-at1-03nl`

---

## 出處

Pavlowsky, A., Silva, B., Basu, R., Correia Delecourt, A., Geny, D., Danglot, L., Plaçais, P.-Y., & Preat, T. (2025). Neuronal fatty acid oxidation fuels memory after intensive learning in *Drosophila*. *Nature Metabolism*, 7, 2438–2450. https://doi.org/10.1038/s42255-025-01416-5

> 圖片版權：本篇為 CC BY 4.0 開放取用（© The Author(s) 2025），圖片依授權重製並逐張標明出處。
