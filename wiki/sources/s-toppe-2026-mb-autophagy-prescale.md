---
title: "Local autophagy impairment triggers brain-wide presynaptic remodeling and resilience"
citation: "The EMBO Journal 45(17), 6054–6085 (2026). doi: 10.1038/s44318-026-00847-4 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13534471/)"
created: 2026-12-25
updated: 2026-12-25
tags: [source, active, sleep-arousal]
confidence: high
---

<!-- 本機 PDF：papers/2026-Local%20autophagy%20impairment%20triggers%20brain-wide%20presynaptic%20remodeling%20and%20resilience.pdf -->

# Local autophagy impairment triggers brain-wide presynaptic remodeling and resilience
**局部自噬受損觸發全腦突觸前重塑與韌性**

| 項目 | 內容 |
|---|---|
| 出處 | The EMBO Journal 45(17), 6054–6085 (2026). doi: 10.1038/s44318-026-00847-4 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13534471/) |
| 日期 | 線上發表：2026-07-08；刊期：2026 年 9 月（收稿 2025-08-06・修訂 2026-05-19・接受 2026-05-28） |
| 通訊作者 | Stephan J. Sigrist（stephan.sigrist@fu-berlin.de） |
| 作者 | 共 13 人：David Toppe、Sheng Huang、Janine Lützkendorf、Pin-Lian Jiang、Raquel Suárez-Grimalt、Alexander Neumann、Zhiying Zhao、Péter Lőrincz、Lisa Scheunemann、Gábor Juhász、Fan Liu、Marta Maglione、Stephan J. Sigrist |
| 機構 | 柏林自由大學（Freie Universität Berlin）；夏里特醫學院 NeuroCure Cluster of Excellence；萊布尼茨分子藥理學研究所（FMP）；匈牙利 HUN-REN 生物研究中心與羅蘭大學（Eötvös Loránd University） |
| 資料庫 | RNA-seq 寄存 ArrayExpress（`E-MTAB-17037`）；蛋白體寄存 PRIDE（`PXD076163`）；Source Data 寄存 BioStudies（`S-SCDT-10_1038-S44318-026-00847-4`） |
| 補充資料 | Expanded View Figs. EV1–EV4（收錄於本機 PDF 後半段）；Appendix Figs. S1–S8 與 Appendix Tables S1–S2（**本機 PDF 未附，本庫未取得**） |
| 編輯／審查 | 公開同儕審查檔位於出版社頁面（未下載） |

> **本篇為 CC BY 4.0 開放取用**（© The Author(s) 2026），圖片與 PDF 可自由使用與散布（本庫依統一規則不將 PDF 納入 git，主圖八張依授權 300 dpi 裁切重製並逐張標明出處與授權）。本篇**未進行任何學習或記憶行為測試**，係依本庫「蕈狀體本身（即使不談學習）」與「睡眠與激發狀態（`sleep-arousal`）」範圍收錄。

---

## 為什麼重要

在果蠅腦中，睡眠剝奪或早期老化會誘發一種全腦性的突觸前活性區（active zone, AZ）支架蛋白 Bruchpilot（BRP）上調重塑程式，Sigrist 團隊先前將其命名為 **PreScale**。本篇延續該團隊 2019–2022 年脈絡，證明僅在約佔全腦 3% 神經元的蕈狀體 Kenyon 細胞（約 4,000 顆，雙側合計）中局部敲降自噬關鍵基因 `Atg5`，就足以加速早期老化（5–15 日齡）的全腦 BRP 上升、增加 15 日齡每日睡眠（並部分拯救短眠突變株 `sss^P1` 的夜間睡眠），且在雄蠅延長中位壽命（且此壽命益處會被減半 `brp` 基因劑量 `1xBRP` 消除）。反之，於蕈狀體過量表現 `Atg5` 可延緩 15 日齡全腦 BRP 上升，而於全身缺自噬的 `Atg7^d77` 突變株中僅在蕈狀體回補 `Atg7` 即能壓回過多睡眠並改善存活，將蕈狀體定位為感測局部蛋白質恆定壓力並統籌全腦突觸重塑與睡眠的樞紐。

在分子層次上，全腦無標記定量蛋白體（`ok107 > Atg5-RNAi`，10 日齡雌腦）與頭部 RNA-seq 比對顯示，這套重塑主要是**轉錄後調控**（<6% 蛋白變化伴隨 mRNA 變化；惟需留意蛋白體採手剖全腦而 RNA-seq 採整顆果蠅頭）：多個活性區支架蛋白（BRP、RIM、RBP、Liprin-α、Syd-1、Unc13A、Spinophilin）與內質網／分子伴侶蛋白顯著上升，軸突電壓門控鈣通道（Cac、stj）、突觸囊泡鈣感測器 Syt1 與鈣活化鉀通道 Slo 顯著下降，電壓門控鉀通道 Shaw 顯著上升，但囊泡融合核心 SNARE 與粒線體呼吸鏈幾乎不變。同時，選擇性自噬受體 `Ref(2)P/P62` 與泛素化蛋白聚集體以**非細胞自主**方式擴散至蕈狀體以外的全腦神經元，且在蕈狀體外仍與 `ATG8a` 共定位並進入溶體降解（未誘發整合壓力反應 ISR）。**惟本庫稽核同時抓出四項關鍵瑕疵**（摘要與正文宣稱 `Shaker` 鉀通道強烈上調但圖 6C 實為不顯著 `p = 0.06` 且正文漏提 `Slo` 顯著下降；正文稱 5 日齡 `Atg5` 過表現無差異但圖 1D′ 實為顯著上升 `*p = 0.0462`；圖 4I `BRP FlySam2.0` 染色實為 `ns`；圖 4M 雌蠅 GFP 對照組受 Auxin 顯著縮短壽命 `****`），引用時須特別留意。

---

## 論文摘要（原文與中譯）

> Neural circuits must remain functionally stable while adapting to changing demands and levels of stress. While this balance is thought to rely on plasticity programs integrating molecular and activity-dependent signals, mechanistic models of how such adaptations are orchestrated remain limited. Here, we show that impairment of autophagy in the *Drosophila* mushroom body (MB) induces brain-wide, post-transcriptional remodeling of presynaptic active zones, characterized by increased expression levels of active zone scaffold proteins, reduced abundance of calcium channel subunits, and elevated levels of Shaker-type potassium channels. This remodeling promotes organismal resilience, as reflected by increased sleep and extended lifespan. Mechanistically, early-life activation of this program is sufficient to extend lifespan, identifying synaptic remodeling as a causal driver of adaptive responses. MB-specific autophagy disruption further leads to non-cell autonomous accumulation of autophagic substrates across the brain, consistent with a system-level proteostatic imbalance in which degradative pathways remain active, but appear insufficient to match cargo load. Our findings identify autophagy in the mushroom body as a key regulator of brain-wide synaptic architecture and resilience, and establish a genetically tractable model for how local proteostatic impairment can trigger adaptive, system-level circuit remodeling.

**中譯**（本節為忠實翻譯，非自撰內容）：

神經迴路在適應不斷變化的需求與壓力程度時，必須維持功能穩定。雖然人們認為這種平衡仰賴整合分子與活性依賴訊號的可塑性程式，但關於此類適應如何被統籌調控的機制模型仍相當有限。在此，我們證明損害果蠅蕈狀體（MB）中的自噬作用，會誘發全腦性、轉錄後的突觸前活性區重塑，其特徵為活性區支架蛋白表現量上升、鈣離子通道亞基含量減少，以及 Shaker 型鉀離子通道水準升高。這種重塑促進了個體韌性，反映在睡眠增加與壽命延長。在機制上，於生命早期啟動此程式即足以延長壽命，確立突觸重塑是適應性反應的因果驅動因子。蕈狀體專一性的自噬破壞更進一步導致自噬受質在全腦以非細胞自主方式堆積，符合系統層級的蛋白質恆定失衡——其中降解路徑仍維持活性，但似乎不足以應付貨物負載。我們的研究結果將蕈狀體中的自噬作用確立為全腦突觸架構與韌性的關鍵調控者，並建立了一個便於遺傳操控的模型，說明局部蛋白質恆定受損如何觸發適應性的系統層級迴路重塑。

---

## 科普文

想像一座城市的垃圾清運系統：如果全城同時停收垃圾，街道很快就會癱瘓；但如果只是「市政廳」這一棟核心建築的回收機稍微卡住，會發生什麼事？按直覺想，垃圾堆積應該百害無一利，但柏林自由大學 Stephan Sigrist 團隊在果蠅身上發現了一個出人意料的「以退為進」機制：當他們刻意只把果蠅記憶與睡眠中樞——蕈狀體（mushroom body, MB）——裡面的細胞垃圾回收系統（自噬作用，autophagy）調弱，整個大腦非但沒有提早崩壞，反而提早啟動了一套「節能保護模式」，讓果蠅睡得更多，甚至在某些條件下活得更久。

在果蠅正常老化的前 20 到 30 天，或是熬夜被剝奪睡眠之後，全腦神經元突觸前負責排列神經傳導物質囊泡的「活性區（active zone）」支架蛋白（代表分子是 Bruchpilot，簡稱 BRP）會全面上升，這套現象先前被稱為 **PreScale**。本篇團隊先在約佔全腦僅 3% 神經元的蕈狀體 Kenyon 細胞裡敲降自噬核心基因 `Atg5`。結果發現，原本要隨老化慢慢升高的全腦 BRP，在羽化後第 5 天與第 15 天就提早衝高，到第 30 天才和對照組匯合；反過來，如果在蕈狀體加強 `Atg5` 表現，第 15 天的全腦 BRP 就會被壓低。同樣的操作換到其他三個睡眠腦區（橢球體、背扇形體、螺旋細胞）都誘發不出來，顯示蕈狀體對這套全腦突觸重塑具有特殊主導權。

接著作者檢驗這種「提早進入保護模式」對行為與存活的影響。15 日齡的蕈狀體自噬受損果蠅，白天與夜間睡眠都顯著增加；即使放在天生幾乎不睡覺的短眠突變株 `sleepless` 背景下，也能拉高夜間睡眠；反之，把全身缺自噬（`Atg7` 突變）而嗜睡短命的果蠅，單獨在蕈狀體救回 `Atg7`，睡眠量就往正常值降回、壽命也延長。更耐人尋味的是，全腦敲降 `Atg5` 確實會大幅縮短壽命，但**只**在蕈狀體敲降 `Atg5`（`vt30559` 品系）不但沒短命，雄蠅中位壽命反而延長數天，而且抗雙氧水氧化壓力與進食量都維持正常。一旦把 `brp` 基因劑量砍半（`1xBRP`），這份長壽紅利立刻完全消失（雌蠅甚至變得短命）；反之，用生長素誘導開關（AGES）只在成蟲前 15 天於全腦溫和拉高 BRP，也能延長壽命。**作者據此主張，早期啟動的突觸前重塑正是帶來韌性的因果開關，而不是無用的副作用。**

這套重塑在分子層面到底改了什麼？作者對 10 日齡全腦做定量蛋白質體學（測到約 3,500 種蛋白）並搭配頭部 RNA 定序（測到 10,262 條轉錄本），發現 94% 以上的蛋白變化在 mRNA 層次幾乎沒動靜，說明它主要是「轉錄後」的蛋白質合成或降解速率調整。具體上，突觸活性區的多種支架蛋白（如 BRP、RIM、Unc13A）與內質網摺疊伴侶蛋白一起上升，負責讓鈣離子湧入觸發訊號釋放的軸突鈣通道（如 Cac）與囊泡鈣感測器（Syt1）下降，而鉀通道則呈現分歧（Shaw 上升、Slo 反而下降），粒線體呼吸鏈幾乎不受影響。與此同時，標記待回收蛋白聚集的受體（`Ref(2)P/P62`）竟不只堆在蕈狀體裡，還大量出現在蕈狀體以外的全腦神經元，且在腦外仍會進入溶體降解——代表腦外神經元的回收廠還在運作，只是被擴散出來的貨物負載推向緊繃，且未觸發經典的整合壓力反應。

**不過，把這篇當成「輕度損壞自噬就能延年益壽」的完美劇本之前，有幾個破綻必須看清。** 第一，本篇完全沒有測任何學習或記憶行為，我們無從得知這群睡得較多、活得稍久的果蠅還能不能正常學習。第二，摘要與正文大力宣稱「Shaker 鉀通道強烈上升」，但翻回圖 6C 原圖，`Shaker` 其實沒有達到統計顯著，真正顯著上升的是 `Shaw`，而另一種鉀通道 `Slo` 甚至顯著下降。第三，圖 4 用生長素系統在全腦拉高 BRP 時，15 天腦染色的 BRP 上升量在統計上並不顯著，而且雌蠅的 GFP 控制組光是吃生長素壽命就明顯縮短（雖然 BRP 組反而延長）；再加上蛋白體與 BRP 染色都只和單一邊親本對照比較，且蛋白體取手剖全腦、RNA 定序卻取整顆頭。**因此，這篇最穩健的發現是「蕈狀體局部自噬狀態能以非細胞自主方式重塑全腦活性區蛋白與睡眠」，但關於延壽幅度與 Shaker 通道的宣稱必須打折看待。**

---

## 專業文

### 一、概述

- **主要問題**：局部於果蠅蕈狀體（[[e-mushroom-body]]）Kenyon 細胞損害自噬作用，如何以非細胞自主方式在早期老化期間誘發全腦性突觸前活性區重塑（PreScale）？此重塑在分子層次（蛋白體與轉錄體）、自噬流空間分布（細胞自主 vs 非細胞自主）及個體層次（睡眠、氧化壓力耐受、壽命）上呈現何種邏輯，是否具因果性？
- **重要性**：補齊 Sigrist 團隊先前建立的 PreScale 模型（Bhukel 2019、Huang 2020/2022）之上游觸發節點與全腦分子藍圖，將蕈狀體定位為感測局部蛋白質恆定壓力並雙向調控睡眠與全腦突觸可塑性的樞紐；同時揭示局部自噬受阻會引發跨腦區的 `Ref(2)P/P62` 聚集擴散，但腦外降解系統仍具活性且獨立於整合壓力反應（ISR）。
- **發表當時的領域現狀（2026）**：Joiner et al. (2006)、Pitman et al. (2006) 與 Sitaraman et al. (2015) 已確立蕈狀體為睡眠恆定中樞；Bhukel et al. (2019) 首度觀察到蕈狀體敲降自噬可於 10 日齡非細胞自主拉高全腦 BRP；Huang et al. (2020, 2022) 提出 PreScale 編碼睡眠需求與老化韌性；Bedont et al. (2021) 發現全身缺自噬會增加睡眠；Shekhar et al. (2025) 則報告感覺剝奪會誘發伴隨 `Ref(2)P` 顆粒的非細胞自主 ISR。本篇於 2026 年把上述脈絡收束並做全腦蛋白體／轉錄體與時窗因果檢驗。

### 二、方法

```mermaid
flowchart TD
    A["蕈狀體局部自噬操弄<br/>vt30559-Gal4（高專一 KC）/ ok107-Gal4<br/>UAS-Atg5-RNAi (#34899) / UAS-GFP-Atg5 / Atg7d77 回補"] --> B["全腦 BRP 免疫染色<br/>5/15/30 d 雌腦，Leica SP8 40× NA1.3<br/>anti-BRPNc82 1:50，對照正規化"]
    A --> C["行為與存活測試<br/>DAM 連測 3 天睡眠（5/15 d 雌蠅）<br/>壽命（25 隻/管，6–10 管/組）<br/>2% H2O2 氧化壓力・FlyPAD 進食"]
    A --> D["時窗因果操弄（AGES 生長素系統）<br/>10 mM Auxin（幼蟲–15 d 敲降 Atg5；<br/>1–15 d 成蟲期 elav>BRP FlySam2.0 活化）"]
    A --> E["10 d 雌腦無標記蛋白體與頭部 RNA-seq<br/>ok107>Atg5-RNAi vs ok107/+（4 重複）<br/>Orbitrap Fusion Lumos・MaxQuant/Perseus<br/>QuantSeq 3' mRNA-seq（DESeq2 padj<0.10）"]
    A --> F["非細胞自主自噬流解析<br/>3xmCherry-Atg8a 共定位・TEM 70 nm 切片<br/>GFP-Ref(2)P 擴散・亞精胺 5 d 處理"]
```

- **果蠅品系與飼養**：背景為 `w1118`（iso31, BDSC #5905），核心蕈狀體驅動子為 `vt30559-Gal4`（VDRC #206077）與 [[e-ok107-gal4]]；全神經元驅動子為 `elav-Gal4`（#458）與 `R27E08-Gal4`（#49226）；其他睡眠腦區對照為 `R58H05-Gal4`（橢球體）、`R23E10-Gal4`（背扇形體）、`R24B11-Gal4`（螺旋細胞）。核心效應子為單一 `UAS-Atg5-RNAi`（BDSC #34899）、`UAS-GFP-Atg5`（#59848）、`Atg7^d77` 缺失突變株與 `UAS-Atg7`、`sss^P1`（#16588）、`1xBRP`（`brp^c04298` 雜合，#85966）、`AGES Gal80`（#92470）、`3xmCherry-Atg8a`、`me31b-GFP` 與 WellGenetics（台北）代工建置之 `BRP FlySam2.0`（CRISPRa 轉錄活化，gRNA 位於 `brp` TSS 上游 186 bp，回交 `w1118` 六代）。
- **免疫染色與造影**：全腦 4% PFA 室溫固定 40 min，0.7% PBS-T 清洗與 10% Roti ImmunoBlock 阻斷，一抗 4 °C 48 h（anti-BRP^Nc82 1:50、anti-Ref(2)P 1:1000、anti-Ubiquitin 1:250、anti-Spn2.2 1:1000、anti-ATF4 1:500），Leica TCS SP8（40× NA 1.3 油鏡、1024×1024、Z 步距 1 µm；高倍 63× NA 1.4）取像，於 Fiji 計算觸角葉前緣至背扇形體後緣之平均投影全腦灰階均值並以對照組均值正規化。亞精胺組之 `Ref(2)P` 顆粒分析採盲測；其餘實驗未交代盲測。
- **睡眠、壽命與壓力行為**：DAM 系統於 12:12 LD 連續記錄 3 天平均（30 min 分箱；方法節 p. 6073 明寫 1 分鐘計次、連續 ≥ 5 分鐘無擋光即判定為睡眠，引 Shaw et al., 2000，並以 SCAMP 分析，見 [[c-sleep-regulation]]）。壽命實驗每管 ~25 隻、每性別每基因型 6–10 管，每 2 天換管計死亡（pair-wise log-rank Mantel–Cox 檢定）；氧化壓力採 45 隻／大管、2% H₂O₂ ＋ 5% 蔗糖濾紙每 24 h 計數；進食採 FlyPAD 量測每小時啜飲次數。
- **蛋白體與 RNA-seq**：10 日齡雌腦 `ok107 > UAS-Atg5-RNAi` vs `ok107/+`（29 °C 飼養），每組 4 生物重複（每重複 10 顆手剖腦），Orbitrap Fusion Lumos 質譜＋MaxQuant 1.6.2.6（FDR 1%）＋Perseus 1.6.2.3（至少 3/4 重複檢出；以未配對雙尾 t 檢定 `-log10 p ≥ 1.75` 即 `p ≤ 0.0178` 界定顯著，未做 FDR 校正）；GO 採 Metascape（`p < 0.01`、EF > 1.5、hits ≥ 2）、PPI 採 Cytoscape STRING（信心分數 ≥ 0.4）。RNA-seq 採 10 日齡雌頭（每重複 ~50 顆、4 重複），Lexogen QuantSeq 3′ mRNA-seq（DESeq2 `padj < 0.10`）。
- **電顯與統計**：5 日齡 `vt30559 > Atg5-RNAi` 雌腦 70 nm 超薄切片，Jeol JEM-1011 穿透電顯觀察。GraphPad Prism 8 統計；兩組用未配對雙尾 t 檢定或 Mann–Whitney 檢定，多組用 one-way ANOVA 配 Tukey 事後比較；BRP 染色與蛋白體圖以 Mean ± SD 呈現，睡眠圖（Fig. 2）以 Mean ± SEM 呈現。

### 三、結果

#### 3.1 蕈狀體自噬雙向調控早期老化期間的全腦 BRP 上升時程（圖 1）

於 KC 高專一品系 `vt30559-Gal4` 敲降 `Atg5` 時，5 日齡（`*p = 0.0227`, n = 14–16）與 15 日齡（`***p = 0.0004`, n = 14–15）雌腦全腦 BRP 螢光強度顯著高於 `vt30559/+` 對照，至 30 日齡趨於無差異（`ns`, n = 15）（圖 1A–C′）。反之，於蕈狀體過量表現 `UAS-GFP-Atg5` 在 15 日齡顯著降低全腦 BRP（`**p = 0.0015`, n = 14–15），30 日齡無差異（`ns`, n = 15）（圖 1E–F′）。另於橢球體（`R58H05`）、背扇形體（`R23E10`）與螺旋細胞（`R24B11`）敲降 `Atg5` 均未引起 15 日齡全腦 BRP 上升，其中 `R58H05` 與 `R24B11` 反而下降（Appendix Fig. S1，未附）。

![Figure 1：蕈狀體自噬雙向調控早期老化期間的全腦 BRP 活性區重塑](../../assets/toppe2026-fig1.jpg)

<small>圖片出處：Toppe, Huang, Lützkendorf et al. *The EMBO Journal* 45(17): 6054–6085 (2026), Figure 1。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13534471/)。</small>

> **原圖說節錄（Figure 1）：** Autophagy within the MB controls brain-wide presynaptic plasticity (PreScale) during early aging. (A–C′) *vt30559-Gal4>UAS-Atg5-RNAi* vs *vt30559-Gal4/+* female brains at 5 (*p = 0.0227, n = 14–16), 15 (***p = 0.0004, n = 14–15), 30 d (ns, n = 15). (D–F′) *vt30559-Gal4>UAS-GFP-Atg5* vs *vt30559-Gal4/+* at 5 (*p = 0.0462, n = 14), 15 (**p = 0.0015, n = 14–15), 30 d (ns, n = 15). (G) Model of age-dependent brain-wide BRP levels. Unpaired two-tailed t-test; mean ± SD.

**圖說中譯：** 蕈狀體內自噬調控早期老化期間之全腦突觸前可塑性（PreScale）。(A–C′) 5、15、30 日齡 `vt30559 > Atg5-RNAi` 雌腦 BRP 染色與定量。(D–F′) 5、15、30 日齡 `vt30559 > GFP-Atg5` 雌腦 BRP 染色與定量。(G) 蕈狀體自噬雙向調控 PreScale 時程之示意模型。

**解讀：** 本圖抓出本篇第一項顯著的**正文與原圖／圖說直接矛盾**：正文第 6055–6056 頁明寫過量表現 `Atg5` 在 15 日齡降低 BRP、「**但在 5 日齡無差異**（`but not at 5 days (Fig. 1D,D')`）」，然而圖 1D′ 圖面明確標示 `*` 且圖說白紙黑字載明 `*p = 0.0462`（n = 14），實驗組平均值約為對照的 115%（顯著**上升**而非不顯著），模型圖 1G 的綠線於 5 日齡卻仍畫在低於黑線處。此外，圖 1 全部六組比較皆僅對 `vt30559-Gal4/+` 單親本對照，缺少 `UAS-Atg5-RNAi/+` 與 `UAS-GFP-Atg5/+` 對照組。

#### 3.2 蕈狀體自噬雙向調控睡眠恆定（圖 2）

15 日齡 `vt30559 > Atg5-RNAi` 雌蠅之 24 小時總睡眠（`****p < 0.0001`）、日間與夜間睡眠皆顯著高於兩組單親本對照（n = 45–46，圖 2A–B）。在 5 日齡短眠突變株 `sss^P1` 背景下，蕈狀體敲降 `Atg5` 相較兩組 `sss^P1` 單親本對照顯著拉升 24 小時與夜間睡眠（均 `****p < 0.0001`, n = 46–58，但仍顯著低於 `w1118`：24 h `**p = 0.0028`、夜間 `***p = 0.0007`，屬部分拯救，圖 2C–D）。相反地，全身缺自噬的 5 日齡 `Atg7^d77` 雌蠅睡眠大幅高於 `w1118`（`****p < 0.0001`），僅於蕈狀體回補 `UAS-Atg7` 即顯著將日夜睡眠往野生型壓回（24 h 與日間 `****p < 0.0001`、夜間 `*p = 0.0348`, n = 22–45，圖 2E–F）。

![Figure 2：蕈狀體自噬雙向調控果蠅睡眠恆定](../../assets/toppe2026-fig2.jpg)

<small>圖片出處：Toppe, Huang, Lützkendorf et al. *The EMBO Journal* 45(17): 6054–6085 (2026), Figure 2。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13534471/)。</small>

> **原圖說節錄（Figure 2）：** The functional status of MB-intrinsic autophagy bidirectionally controls sleep homeostasis. (A, B) 15-day-old female *vt30559>Atg5-RNAi* vs controls (n = 45–46; 24 h ****p < 0.0001). (C, D) 5-day-old female *sssP1;vt30559>Atg5-RNAi* vs controls and *w1118* (n = 46–58). (E, F) 5-day-old female *Atg7d77;vt30559>Atg7* vs controls and *w1118* (n = 22–45). One-way ANOVA with Tukey's post hoc test; mean ± SEM.

**圖說中譯：** 蕈狀體內在自噬功能狀態雙向調控睡眠恆定。(A, B) 15 日齡雌蠅 `vt30559 > Atg5-RNAi` 之 24 小時睡眠曲線與分時段總量。(C, D) 5 日齡 `sss^P1` 短眠背景之救援效應。(E, F) 5 日齡 `Atg7^d77` 突變株蕈狀體回補 `Atg7` 之睡眠壓回效應。

**解讀：** 本圖是全篇設計最完整、雙向對稱度最高的一組行為數據（包含雙單親本對照與功能回補，n = 22–58）；但需注意三點：(1) 全部僅測雌蠅、未測雄蠅（與圖 3 雄蠅壽命益處較明顯形成性別錯位）；(2) 圖 2B 中兩組單親本對照組之間在日間（`**p = 0.0034`）與夜間（`***p = 0.0003`）本身已有顯著差異（`**p = 0.0035` 則為夜間實驗組對 `vt30559/+` 之比較）；(3) 圖 2E–F 的 `Atg7^d77` 回補組缺少 `Atg7^d77; vt30559-Gal4/+` 驅動子單親本對照。

#### 3.3 蕈狀體局部敲降 `Atg5` 的壽命效應仰賴足量 BRP 劑量（圖 3）

全神經元敲降 `Atg5`（`elav > Atg5-RNAi`）大幅縮短雌雄壽命（`****p < 0.0001`, n = 144–148，圖 3A–B）。換成 `ok107 > Atg5-RNAi`（n = 242–247，圖 3C–D）時，雄蠅對 `ok107/+` 不顯著、對 `UAS/+` 反呈顯著縮短（`***p = 0.0003`），雌蠅對 `ok107/+` 延長（`****`）但對 `UAS/+` 縮短（`****`）。改用更專一的 `vt30559 > Atg5-RNAi`（兩批次獨立重複，圖 3E–H，n = 236–254）時，雄蠅中位壽命皆顯著長於兩組對照（`****p < 0.0001`），雌蠅在批次一對 `UAS/+` 不顯著（`ns`）、批次二對兩對照均顯著（`*p = 0.0378` 與 `****`）。當引入雜合 `brp^c04298`（`1xBRP`）將 BRP 劑量減半後，雄蠅的延壽益處完全消失（對兩對照均 `ns`，圖 3I），雌蠅壽命則顯著低於兩組對照（`****p < 0.0001`, n = 234–251，圖 3J）。另於 2% H₂O₂ 氧化壓力與 FlyPAD 進食測試中，蕈狀體自噬受損組整體維持正常、無顯著弱化（Fig. EV1）。

![Figure 3：蕈狀體局部敲降 Atg5 的壽命延長效應仰賴足量 BRP 劑量](../../assets/toppe2026-fig3.jpg)

<small>圖片出處：Toppe, Huang, Lützkendorf et al. *The EMBO Journal* 45(17): 6054–6085 (2026), Figure 3。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13534471/)。</small>

> **原圖說節錄（Figure 3）：** Improved survival of flies with MB-specific Atg5 knockdown requires adequate BRP levels. Kaplan–Meier survival curves for (A, B) *elav>Atg5-RNAi* (n = 144–148), (C, D) *ok107>Atg5-RNAi* (n = 242–247), (E, F) *vt30559>Atg5-RNAi* Exp 1 (n = 240–248), (G, H) Exp 2 (n = 236–254), (I, J) *1xBRP* background (n = 234–251). Pairwise log-rank (Mantel–Cox) test.

**圖說中譯：** 蕈狀體專一敲降 `Atg5` 的存活改善需要足量 BRP 水準。(A–B) 全神經元敲降；(C–D) `ok107` 敲降；(E–H) 兩批次 `vt30559` 敲降；(I–J) 減半 `brp` 劑量（`1xBRP`）背景下的壽命曲線。

**解讀：** 比較 `ok107`（圖 3C–D）與 `vt30559`（圖 3E–H）極具啟發性：`ok107` 其實並未穩定延壽（兩性別均顯著短命於 `UAS-Atg5-RNAi/+` 對照，作者於正文用 `"slightly shorter lived"` 淡化），真正顯現跨兩對照延壽的只有 `vt30559` 雄蠅（以及批次二雌蠅）——**然而本篇所有的蛋白體與 RNA-seq 分析（圖 5–7）用的卻是 `ok107` 而非 `vt30559`**，兩條品系在表現範圍與壽命結局上並不完全等價。

#### 3.4 早期老化時窗誘導 PreScale 的壽命實驗（圖 4）

作者利用生長素誘導系統（AGES）嘗試限縮操弄時窗。成蟲期單獨誘導 `vt30559,AGES > Atg5-RNAi` 15 天未見明顯 `Ref(2)P` 堆積（Appendix Fig. S3），故改從幼蟲發育期即投予 10 mM Auxin 至羽化後第 15 天（因 Auxin 延遲發育，改以同位點 `UAS-mcd8-GFP` 加 Auxin 作對照），15 日齡全腦 BRP 顯著升高（`*p = 0.0113`, n = 13，圖 4B–C），雌雄壽命皆顯著延長（雄 `**p = 0.028`、雌 `****p < 0.0001`, n = 161–167，圖 4E–F）。接著以 `elav;;AGES > BRP FlySam2.0` 於成蟲前 15 天（1–15 d）全腦誘導 BRP，雌雄壽命相較無 Auxin 同基因型皆顯著延長（`****p < 0.0001`, n = 100–171，圖 4L–M）。

![Figure 4：以 AGES 系統於生命早期時窗誘導 Atg5 敲降或全腦 BRP 上調之壽命測試](../../assets/toppe2026-fig4.jpg)

<small>圖片出處：Toppe, Huang, Lützkendorf et al. *The EMBO Journal* 45(17): 6054–6085 (2026), Figure 4。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13534471/)。</small>

> **原圖說節錄（Figure 4）：** Temporally-controlled activation of PreScale restricted to early aging is sufficient to promote longevity. (A–F) *vt30559,AGES > Atg5-RNAi* vs *UAS-mcd8-GFP* with 10 mM auxin from larval stage to day 15: BRP (*p = 0.0113, n = 13), survival (**p = 0.028, ****p < 0.0001, n = 161–167). (G–M) *elav;;AGES > BRP FlySam2.0* or *UAS-mcd8-GFP* ± 10 mM auxin (day 1–15): BRP (I, ns, n = 7), GFP (K, *p = 0.0357, n = 3–5), survival (L–M, n = 100–171).

**圖說中譯：** 限於早期老化的時控 PreScale 活化足以促進長壽。(A–F) 幼蟲至 15 日齡 Auxin 誘導蕈狀體 `Atg5` 敲降之 BRP 定量與壽命。(G–M) 成蟲 1–15 日齡 Auxin 誘導全腦 `BRP FlySam2.0` 或 GFP 對照之染色與壽命。

**解讀：** 本圖藏有兩項削弱因果宣稱的關鍵數據：(1) **圖 4I 的 15 日齡全腦 BRP 定量標為 `ns`**（Mann–Whitney test, n = 7），正文卻寫成 `"induced a modest BRP upregulation"`——若 BRP 在 15 日齡未達顯著上升，將圖 4L–M 的延壽直接歸因於 BRP 上調便存在統計缺口；(2) **圖 4M（雌蠅）中 GFP 控制組（`elav;;AGES > mcd8-GFP` ± Auxin）自身就出現極顯著的壽命縮短（`****p < 0.0001`，而 BRP 組方向相反為延長；雄蠅圖 4L 則為 `ns`）**，顯示 10 mM Auxin 本身在雌蠅對壽命具強烈負向效應，使雌蠅延壽幅度難以排除基因型 × Auxin 交互作用。另圖 4E 圖說寫 `**p = 0.028`（按本篇標準 `0.01 < p < 0.05` 應為單星 `*` 而非雙星 `**`）。

#### 3.5 全腦蛋白體與轉錄體：活性區支架與內質網上升、鈣通道下降、轉錄後調控（圖 5、圖 6）

在 10 日齡 `ok107 > Atg5-RNAi` vs `ok107/+` 雌腦中（4 重複、每重複 10 腦），質譜檢出約 3,500 種蛋白，其中 **13%（471 種）顯著上升、5%（172 種）顯著下降**（`-log10 p ≥ 1.75`）。GO 與 STRING PPI 顯示上升群高度富集於內質網、蛋白摺疊與突觸前活性區組織（BRP、RIM、RBP、Liprin-α、Syd-1、Unc13A、Spinophilin 等），下降群富集於電壓門控鈣通道複合體（軸突型 `Cac`、`stj`、`Ca-Mα2δ` 下降，樹突型 `stol` 不變）與 `Syt1`，核心 SNARE（Snap25、nSyb、Syx1A）與粒線體五個呼吸鏈複合體大多不變；頭部 RNA-seq 檢出 10,262 條轉錄本，僅 2.2%（228）上升與 2.6%（270）下降，**<6% 顯著變化蛋白伴隨 mRNA 變化**（僅 `Hsp26` 與 `Cnx99A` 等少數伴侶蛋白同步轉錄上升）。GFP 轉化西方墨點（Fig. EV2，5 日齡雌蠅 **`vt30559 > Atg5-RNAi`** vs `vt30559/+`）另顯示腦中 BRP-170-GFP 裂解產生的 27 kDa 游離 GFP 減少，支持 BRP 溶體降解變慢。

![Figure 5：蕈狀體敲降 Atg5 之全腦蛋白體 GO 功能富集與 PPI 交互作用網路](../../assets/toppe2026-fig5.jpg)

<small>圖片出處：Toppe, Huang, Lützkendorf et al. *The EMBO Journal* 45(17): 6054–6085 (2026), Figure 5。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13534471/)。</small>

> **原圖說節錄（Figure 5）：** Functional enrichment analysis and interactome of significantly changed proteins in fly brains with MB-specific Atg5 knockdown (*ok107>Atg5-RNAi* vs *ok107/+*, 10-day-old female). (A–D) Metascape GO cellular components and biological processes (increased red, decreased blue). (E) Cytoscape STRING PPI clusters.

**圖說中譯：** 蕈狀體專一敲降 `Atg5` 果蠅腦中顯著變化蛋白之 GO 功能富集與交互作用網路分析。(A–D) 上升（紅）與下降（藍）蛋白之細胞組分與生物過程富集。(E) STRING 蛋白交互作用群集。

**解讀：** 全腦質譜樣本為手剖全腦（僅 ~3% 為被操弄的 KC），卻測到 471 種蛋白上升與 172 種下降，有力證明重塑為全腦性；惟統計採未校正的雙尾 t 檢定（`p ≤ 0.0178`）而無 FDR 多重檢定校正，且缺乏 `UAS-Atg5-RNAi/+` 單親本對照。

![Figure 6：蕈狀體敲降 Atg5 引發突觸活性區、離子通道、內質網與伴侶蛋白之廣泛重塑](../../assets/toppe2026-fig6.jpg)

<small>圖片出處：Toppe, Huang, Lützkendorf et al. *The EMBO Journal* 45(17): 6054–6085 (2026), Figure 6。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13534471/)。</small>

> **原圖說節錄（Figure 6）：** MB-specific Atg5 knockdown provokes extensive changes in AZ and ER-related protein abundances (10 d female *ok107>Atg5-RNAi* vs *ok107/+*, n = 3–4 biological replicates, 10 brains/replicate, mean ± SD, unpaired two-tailed t-test). (A) Volcano plot highlighting AZ organization & VGCCs. (B) Synaptic vesicle GO. (C) Selected synaptic proteins (`Slo ***p = 0.0006`, `Shaw ***p = 0.0009`; Shaker not listed as significant). (D) Mitochondrial complexes, ER, and chaperones.

**圖說中譯：** 蕈狀體敲降 `Atg5` 引發突觸活性區與內質網相關蛋白含量之廣泛變化。(A, B) 活性區／鈣通道與突觸囊泡火山圖。(C) 精選突觸與離子通道蛋白相對含量柱狀圖。(D) 粒線體呼吸鏈、內質網與分子伴侶蛋白相對含量柱狀圖。

**解讀：** 本圖揭露本篇最嚴重的**摘要與原圖不一致**：摘要（p. 6054）將 `"elevated levels of Shaker-type potassium channels"` 列為三大核心發現之一，正文（p. 6062）更寫 `"Shaker (Kv1) and Shaw (Kv3), were robustly upregulated (Fig. 6C)"`；然而直接查核圖 6C 的 Potassium channels 柱狀圖，**`Shaker Iso T` 標示 `p = 0.06`（不顯著），`Shaker Iso S` 亦無星號**，圖說列出的兩個顯著鉀通道實為 `Slo`（顯著**下降**約 38%，`***p = 0.0006`——正文對此隻字未提）與 `Shaw`（顯著上升約 48%，`***p = 0.0009`）！此外，圖 6C 圖說將 `nAChRα7` 的 p 值誤植為 `*p = 00483`（漏小數點）。

#### 3.6 非細胞自主的 `Ref(2)P/P62` 聚集體擴散與腦外溶體降解（圖 7、圖 8）

雖然核心自噬機組（ATG4、ATG7、ATG12、ATG8）在全腦蛋白體大多未變，但選擇性自噬受體 `Ref(2)P/P62` 成為全腦富集度最高的蛋白（圖 7A）。共軛焦顯微影像顯示，在 `ok107` 與 `vt30559` 驅動 `Atg5-RNAi`（及 CRISPR/Cas9 敲除，Appendix Fig. S7）之 5 日齡雌腦中，大量 `Ref(2)P/P62` 與泛素化聚集體出現在 GFP 標記之蕈狀體以外的前後腦區（圖 7B–C）；全腦西方墨點（圖 7D）顯示未脂化 `ATG8a-I` 略增但脂化 `ATG8a-II` 並未下降，且未見 p-eIF2α 或 ATF4 整體上升（Fig. EV3，排除典型整合壓力反應 ISR）。進一步結合內源 `3xmCherry-Atg8a`（圖 8A–C）、穿透電顯（圖 8D）與蕈狀體專一表現 `UAS-GFP-Ref(2)P`（圖 8E）顯示：KC 胞體內 `ATG8a` 呈彌散狀（自噬體生成受阻），但蕈狀體外神經元中 `Ref(2)P` 顆粒（圖 8C 共分析 `n = 606` 顆粒，涵蓋大型強共定位與無共定位兩群）之大型顆粒強烈與 `3xmCherry-ATG8a` 共定位並出現在溶體內（L + Pg），且 KC 產生的 `GFP-Ref(2)P` 可擴散至腦外；餵食 5 天亞精胺可縮小腦外（而非 KC 內）`Ref(2)P` 顆粒尺寸與亮度（Fig. EV4），顯示腦外自噬系統仍具功能但受貨物負載挑戰。

![Figure 7：蕈狀體局部敲降 Atg5 導致全腦非細胞自主的 Ref(2)P/P62 與泛素化聚集體堆積](../../assets/toppe2026-fig7.jpg)

<small>圖片出處：Toppe, Huang, Lützkendorf et al. *The EMBO Journal* 45(17): 6054–6085 (2026), Figure 7。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13534471/)。</small>

> **原圖說節錄（Figure 7）：** Widespread non-cell autonomous accumulation of autophagic substrates upon MB-restricted Atg5 knockdown. (A) Autophagy GO volcano plot (*ok107>Atg5-RNAi*). (B) 5-day-old female *ok107* and *vt30559* brains stained for Ref(2)P/P62 and BRP with mcd8-GFP. (C) Ubiquitin and Spn staining. (D) Whole-brain Western blot for BRP^D2, Ref(2)P/P62, ATG8a-I/II, Tubulin (2 brains/lane).

**圖說中譯：** 蕈狀體限域敲降 `Atg5` 後之廣泛非細胞自主自噬受質堆積。(A) 自噬基因群火山圖。(B, C) 5 日齡雌腦 `Ref(2)P/P62` 與泛素染色。(D) 全腦西方墨點分析。

**解讀：** 圖 7B–D 清楚對比了「僅 ~3% 神經元被操弄」與「全腦大量 `Ref(2)P` 堆積但總 `ATG8a-II` 維持」的現象；惟圖 7D 西方墨點僅呈現代表性條帶，未附重複次數與定量柱狀圖。

![Figure 8：腦外非細胞自主 Ref(2)P/P62 聚集體與 ATG8a 共定位並進入溶體降解](../../assets/toppe2026-fig8.jpg)

<small>圖片出處：Toppe, Huang, Lützkendorf et al. *The EMBO Journal* 45(17): 6054–6085 (2026), Figure 8。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13534471/)。</small>

> **原圖說節錄（Figure 8）：** Non-cell autonomous Ref(2)P/P62 aggregates colocalize with ATG8a and are found inside degradative lysosomal compartments. (A–C) 5-day-old female *vt30559>Atg5-RNAi* with *3xmCherry-Atg8a* (C: n = 606 Ref(2)P puncta). (D) TEM of KC and non-KC neurons showing protein granules (Pg) and lysosomes (L+Pg). (E) *vt30559>mcd8-RFP, GFP-Ref(2)P, Atg5-RNAi* showing non-cell autonomous GFP-Ref(2)P puncta outside MB.

**圖說中譯：** 非細胞自主 `Ref(2)P/P62` 聚集體與 `ATG8a` 共定位並位於溶體降解區室。(A–C) `3xmCherry-ATG8a` 與 `Ref(2)P` 共定位影像與 606 顆粒散布圖。(D) KC 與非 KC 穿透電顯。(E) KC 表現之 `GFP-Ref(2)P` 於腦外現蹤。

**解讀：** 圖 8E 提供了「自噬受質實際自 KC 轉移至腦外」的直接影像證據，但作者未交代 `GFP-Ref(2)P` 在對照組（無 `Atg5-RNAi`）是否完全不出現在腦外，也未附腦外 `GFP-Ref(2)P` 顆粒數之定量與樣本數（僅單一代表性切面與投影），且圖 8D 定性電顯未能清楚辨識雙層膜自噬體（作者推論其迅速成熟為溶體降解區室），圖 8C 線性迴歸線亦未報 $R^2$ 與 $p$ 值且未交代 `n = 606` 顆粒來自幾顆獨立腦。

### 四、討論

1. **蕈狀體作為蛋白質恆定感測器與 PreScale 統籌節點**：作者提出局部蕈狀體自噬壓力透過加速全腦 PreScale（活性區支架擴張＋軸突鈣通道下降＋鉀通道上升之低增益、節能傳遞狀態）發揮「毒物興奮效應（hormesis）」般的保護作用，並與全腦睡眠恆定耦合。**評價**：雙向調控睡眠（Fig. 2）與 `1xBRP` 消除延壽（Fig. 3I–J）構成強烈的機能關聯，但本篇未做任何電生理或鈣成像實測突觸釋放機率，也未測任何記憶行為，故「低增益傳遞」與「維持認知功能」仍屬推論。
2. **局部蛋白質恆定失衡的跨腦區傳播**：`Ref(2)P/P62` 聚集體跨出 KC 擴散但未誘發 ISR，為神經退化疾病（如 ALS/FTD 之 `SQSTM1/p62` 突變）中局部病變如何引發系統性補償提供果蠅模型。**評價**：`GFP-Ref(2)P` 跨區追蹤（Fig. 8E）構想巧妙，但擴散機制（外泌體、奈米管、跨突觸或膠細胞中繼）仍完全未知。

### 五、問題與限制

1. **未測任何學習或記憶行為，亦未實測突觸電生理**：全篇聚焦睡眠、壽命與蛋白體，無法回答此全腦突觸重塑對果蠅學習記憶是保護還是干擾。
2. **全篇主實驗依賴單一 `UAS-Atg5-RNAi` 品系（BDSC #34899）**，且 `ok107`（用於蛋白體與 RNA-seq）與 `vt30559`（用於 BRP 時程、睡眠與主要延壽）兩條品系在壽命結局上並不一致（`ok107` 雌雄皆短命於 `UAS/+` 對照）。
3. **擴散機制與信號媒介未明**：蕈狀體究竟透過何種分子（荷爾蒙、神經胜肽、外泌體或突觸輸出）觸發全腦活性區重塑與 `Ref(2)P` 擴散，本篇尚未釐清。
4. **本庫稽核——單篇自身不一致與統計瑕疵（至少 10 項）**：
   - **(a) 摘要／正文宣稱 `Shaker` 鉀通道強烈上調且漏提 `Slo` 顯著下降，與圖 6C 矛盾**：圖 6C `Shaker Iso T` 標 `p = 0.06`（不顯著）、`Shaker Iso S` 無星號；真正顯著的鉀通道為 `Shaw` 上升（`***p = 0.0009`）與 `Slo` **下降**（`***p = 0.0006`）。
   - **(b) 正文宣稱 5 日齡 `Atg5` 過表現不影響 BRP，與圖 1D′ 矛盾**：圖 1D′ 與圖說實為顯著上升（`*p = 0.0462`），模型圖 1G 卻畫低於對照；另正文 p. 6055 寫 `UAS-Atg5-GFP`，圖 1 與 Reagents table 寫 `UAS-GFP-Atg5`。
   - **(c) 圖 4I 全腦 `BRP FlySam2.0` 染色實為 `ns`（不顯著，n = 7）**，正文卻稱 `"modest BRP upregulation"` 並歸因延壽；圖 4K 樣本極小（n = 3–5）；圖 4M 雌蠅 GFP 對照組受 Auxin 顯著縮短壽命（`****p < 0.0001`）；另圖 4A 示意圖標示 Auxin 自 `Embryo` 開始，正文與圖說寫 `larval development`。
   - **(d) 蛋白體與 RNA-seq 存在組織不對等與溫度落差**：蛋白體取手剖全腦、RNA-seq 卻取整顆果蠅頭（含複眼與非腦組織，易稀釋腦內轉錄變化），且兩者飼養於 29 °C（不同於行為與 BRP 時程之 25 °C）。
   - **(e) 多處缺單親本對照與多重檢定校正**：圖 1（BRP 染色）與圖 5–7（蛋白體／RNA-seq）皆缺 `UAS-Atg5-RNAi/+` 對照；蛋白體採未校正雙尾 t 檢定（`p ≤ 0.0178`）；圖 2E–F 缺 `Atg7^d77;vt30559/+` 對照。
   - **(f) 圖 4E 星號級數與定義不符**：`p = 0.028` 依 Methods 定義應標 `*` 卻標為 `**`；圖 6C 圖說 `nAChRα7` 誤拼 `*p = 00483`。
   - **(g) 睡眠實驗僅測雌蠅**（與雄蠅延壽最明顯呈性別不對稱），圖 8C 迴歸線缺 $R^2$／$p$ 值與獨立腦數，圖 8E 缺無 `Atg5-RNAi` 之 `GFP-Ref(2)P` 對照與定量，且 Appendix Figs. S1–S8 與 Appendix Tables S1–S2 未附於本機 PDF。

### 六、未來

**論文自陳的方向**：解析自噬受質與重塑訊號如何自蕈狀體跨細胞傳遞至全腦；釐清早期保護性突觸重塑與晚期病態神經退化之間的轉折點，以供 ALS／FTD／阿茲海默症等蛋白質恆定疾病借鏡。

**本庫關注的後續**：本篇直接充實 [[c-sleep-regulation]]（新增第 7 列：蕈狀體自噬雙向調控睡眠）與 [[e-ok107-gal4]]，並與庫內 [[s-wu-2025-octopamine-brp-heterogeneity]]（章魚胺調控蕈狀體內源 Brp 區室梯度）及 [[s-kumar-2026-amp-sleep-plasticity]]（中樞腦 Brp 訊號與睡眠／味覺記憶之關聯）形成跨篇對話。

**尚未被回答的問題**：(1) 蕈狀體自噬受損引發的全腦 PreScale 會增強還是損害果蠅的嗅覺短期／長期記憶？(2) 跨腦區傳遞重塑訊號的是神經電活動、胰島素樣胜肽／神經胜肽，還是外泌體攜帶之 `Ref(2)P` 聚集體？

---

## 相關

- [[c-sleep-regulation]] — 本篇提供蕈狀體自噬雙向調控睡眠的實證（圖 2）
- [[t-sleep-and-memory]] — 睡眠恆定與突觸重塑脈絡（本篇未測記憶）
- [[e-ok107-gal4]] — 本篇用於全腦蛋白體、RNA-seq 與壽命對照（圖 3C–D、5–7）
- [[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-w1118]]
- [[s-wu-2025-octopamine-brp-heterogeneity]]、[[s-kumar-2026-amp-sleep-plasticity]]、[[s-reyes-2026-vpm3-sleep-arousal]]
- [[numbers]] — 登記本篇蛋白體（3,500 檢出、471 升／172 降）、RNA-seq（10,262 轉錄本、<6% 重疊）與睡眠／壽命關鍵數值
- 待開頁面：`e-bruchpilot`（已由多篇使用，留待門檻回查開頁）、[[e-vt30559-gal4]]、`c-autophagy`

---

## 出處

Toppe, D., Huang, S., Lützkendorf, J., Jiang, P.-L., Suárez-Grimalt, R., Neumann, A., Zhao, Z., Lőrincz, P., Scheunemann, L., Juhász, G., Liu, F., Maglione, M., & Sigrist, S. J. (2026). Local autophagy impairment triggers brain-wide presynaptic remodeling and resilience. *The EMBO Journal*, 45(17), 6054–6085. https://doi.org/10.1038/s44318-026-00847-4

> 圖片版權：本篇為 CC BY 4.0 開放取用（© The Author(s) 2026），圖片依授權重製並逐張標明出處。
