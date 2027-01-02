---
title: "Blobby is a synaptic active zone assembly protein required for memory in Drosophila"
citation: "Nature Communications 16: 271 (2025). doi: 10.1038/s41467-024-55382-9 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC11696761/)"
created: 2026-12-30
updated: 2026-12-30
tags: [source, active, mb-learning, mb-memory-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2025-Blobby%20is%20a%20synaptic%20active%20zone%20assembly%20protein%20required%20for%20memory%20in%20Drosophila.pdf -->

# Blobby is a synaptic active zone assembly protein required for memory in *Drosophila*

**果蠅記憶所需的突觸前活性區組裝蛋白 Blobby**

| 欄位 | 內容 |
|---|---|
| 出處 | Nature Communications 16: 271 (2025). doi: 10.1038/s41467-024-55382-9 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC11696761/) |
| 日期 | 收稿 2024-03-27／接受 2024-12-10／線上發表 2025-01-02 |
| 通訊作者 | Stephan J. Sigrist（stephan.sigrist@fu-berlin.de） |
| 作者 | 共 24 人（共同第一作者：J. Lützkendorf、T. Matkovic-Rachid）：J. Lützkendorf、T. Matkovic-Rachid、S. Liu、T. Götz、L. Gao、O. Turrel、M. Maglione、M. Grieger、S. Putignano、N. Ramesh、T. Ghelani、A. Neumann、N. Gimber、J. Schmoranzer、A. Stawrakakis、B. Brence、D. Baum、Kai Ludwig、M. Heine、T. Mielke、F. Liu、A. M. Walter、M. C. Wahl、S. J. Sigrist |
| 機構 | 柏林自由大學（Freie Universität Berlin）；Leibniz-Forschungsinstitut für Molekulare Pharmakologie（FMP）；Charité – Universitätsmedizin Berlin；Zuse Institute Berlin；Johannes Gutenberg University Mainz；Max Planck Institute for Molecular Genetics；哥本哈根大學（University of Copenhagen） |
| 資料庫 | 質譜資料 PRIDE：`PXD058345`；活性區分割腳本：`https://github.com/ngimber/BruchpilotSegmentation` |
| 補充資料 | Supplementary Figs. S1–S7、Supplementary Table I、Source Data Excel 與 Reporting Summary 均不含於本機 PDF（？待查） |
| 編輯／審查 | 具名審稿人：Anna-Leena Siren、Kristina Lippmann 及其他匿名審稿人（附公開 Peer review file） |

> **本篇為 CC BY 4.0 開放取用**（Creative Commons Attribution 4.0 International License），圖片與文字可自由使用與再散布，仍逐圖標明出處與授權。通訊作者 Stephan J. Sigrist 團隊亦為本庫 [[s-toppe-2026-mb-autophagy-prescale]] 與 [[s-huang-2025-inc-pka-sleep-memory]] 的通訊團隊。

---

## 為什麼重要

突觸前活性區（active zone, AZ）核心支架蛋白 Bruchpilot（BRP）如何在發育期正確組裝、並在成蟲大腦支持記憶鞏固，是突觸可塑性的核心問題。本篇從成蟲果蠅腦突觸碎片中用抗 BRP 抗體拉出結合夥伴並做質譜分析，鑑定出一個過去未獲表徵的大型蛋白 `CG42795`（命名為 **Blobby**），證實它是比 BRP 更晚納入活性區的支架輔助蛋白，缺少它會導致幼蟲神經與肌肉交接處（神經肌肉接點 NMJ）的活性區數目減少、BRP 奈米支架變形塌陷、堆積異位晚期支架團塊（「blobs」），並使神經刺激誘發的突觸電流因「可用釋放位點減少」與「囊泡釋放機率下降」而幾乎腰斬。

在學習與記憶層面上，本篇在成蟲羽化後利用低溫關閉、升溫開啟的溫度開關（`Gal80^ts`）搭配只在蕈狀體（[[e-mushroom-body]]）肯揚細胞（[[e-kenyon-cell]]）啟動的工具（`VT30559`）與基因剪刀（CRISPR/Cas9）單獨剪除 `blobby`，結果 5 分鐘短期記憶未達顯著受損（*p* = 0.0574），但 **1 小時與 3 小時中期嫌惡記憶（MTM）幾乎歸零**，與先前成蟲期敲降 BRP 的表型吻合。由於 Blobby 前端帶有與調節囊泡蛋白 Rab3 相關的結構域，本篇把庫內 [[s-sachidanandan-2026-rab3-presynaptic-depression]]（Rab3 突觸前抑制）、[[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]]（突觸前囊泡池）與 [[s-toppe-2026-mb-autophagy-prescale]]（BRP 突觸前重塑）串成一條「活性區支架組裝與中期記憶鞏固」的分子主線。

但本庫稽核發現本篇在成蟲行為與數據呈報上存在多項嚴肅瑕疵：所有超微結構與電生理機制皆在幼蟲肌肉接點完成，成蟲蕈狀體內並未量測 BRP 形態或實際剪除效率（僅稱某泛神經元品系降約 50% 卻未附圖、升溫 29 °C 誘導幾天也未交代，且僅用單一導引 RNA、缺回補救援）；方法節詳述了四項實驗（24 小時長期記憶、嗅覺／電擊感官對照、電生理 100 Hz 高頻刺激列、成蟲腦超解析 Drep2 染色），正文與圖表卻完全沒交出結果；此外，圖 6J–P 與圖 7F 的圖說數字均與原圖散點嚴重不符，圖 8A 圖例顏色顛倒、圖 8E–H 變異數分析自由度全錯。

---

## 論文摘要（原文與中譯）

> At presynaptic active zones (AZs), scaffold proteins are critical for coordinating synaptic vesicle release and forming essential nanoarchitectures. However, regulatory principles steering AZ scaffold assembly, function, and plasticity remain insufficiently understood. We here identify an additional *Drosophila* AZ protein, "Blobby", essential for proper AZ nano-organization. Blobby biochemically associates with the ELKS family AZ scaffold protein Bruchpilot (BRP) and integrates into newly forming AZs. Loss of Blobby results in fewer AZs forming, ectopic AZ scaffold protein accumulations ("blobs") and disrupts nanoscale architecture of the BRP-AZ scaffold. Functionally, *blobby* mutants show diminished evoked synaptic currents due to reduced synaptic vesicle release probability and fewer functional release sites. Blobby is also present in adult brain synapses, and post-developmental knockdown of Blobby in the mushroom body impairs olfactory aversive memory consolidation. Thus, our analysis identifies an additional layer of AZ regulation critical for developmental AZ assembly but also for AZ-mediated plasticity controlling behavior.

**中譯**（本節為忠實翻譯，非自撰內容）：

在突觸前活性區（AZs）中，支架蛋白對於協調突觸囊泡釋放及形成關鍵奈米結構至關重要。然而，引導 AZ 支架組裝、功能與可塑性的調控原則仍未充分釐清。我們在此鑑定出一個新的果蠅 AZ 蛋白「Blobby」，其為正常 AZ 奈米組織所必需。Blobby 在生化上與 ELKS 家族 AZ 支架蛋白 Bruchpilot（BRP）結合，並融入新形成的 AZs 中。缺失 Blobby 會導致形成的 AZ 數量減少、產生異位 AZ 支架蛋白聚集（「blobs」），並破壞 BRP-AZ 支架的奈米級結構。在功能上，*blobby* 突變株因突觸囊泡釋放機率降低與功能性釋放位點減少，而表現出誘發突觸電流減弱。Blobby 亦存在於成蟲大腦突觸中，且在發育後於蕈狀體敲降 Blobby 會損害嫌惡嗅覺記憶鞏固。因此，我們的分析揭示了另一層 AZ 調控機制，其對發育期 AZ 組裝以及控制行為的 AZ 媒介可塑性皆至關重要。

---

## 科普文

想像一座繁忙的貨運碼頭，每當貨船（神經電訊號）靠岸、閘門打開讓鈣離子湧入，碼頭工人就得在幾十奈米的極短距離內，把裝滿貨物的貨櫃（突觸囊泡）瞬間推出去。這座微型發射台叫**突觸前活性區（active zone）**，在果蠅裡，扛起整座碼頭鋼骨主樑的蛋白叫 **Bruchpilot（BRP）**——從側面電子顯微鏡看像一根「T 型支架（T-bar）」，從正面超解析顯微鏡看則是一個平滑的圓環。

**難題在於：這座鋼骨主樑並不是憑空立起來的。** 幼蟲活體追蹤早就發現，新生突觸會先由早期支架蛋白（如 Liprin-α、Syd-1）打地基，BRP 則是花上好幾個小時慢慢運來組裝。過去一直不清楚，除了少數核心支架本身之外，有沒有專門負責「把 BRP 零件正確鎖進主樑、且在成年後協助記憶重塑」的工班師傅？

**作者從 6,000 顆成蟲果蠅腦的突觸碎片裡，用抗 BRP 抗體把黏在它身邊的夥伴整串拉出來，撈到了一個過去沒人研究過的大蛋白 `CG42795`。** 因為剔除它之後，幼蟲神經肌肉接點會堆出一坨坨沒對準對面受體的異常 BRP 團塊，作者幫它取了個可愛的名字叫 **Blobby**。這顆體型龐大的蛋白（分子量約 250–300 kDa，是一般小型蛋白的數倍）前端帶著一段與調節囊泡運輸小蛋白（Rab 家族）有關的 TBC 結構域，後段則是常見於支架的螺旋長鏈與容易聚集成液滴的無序區。用解析度達數十奈米的超解析顯微鏡（gSTED）與 24 小時活體追蹤一看，Blobby 緊貼在 BRP 主樑核心裡（距離僅 17–20 奈米），而且**比 BRP 還要晚一步才進駐新生突觸**——是名副其實的「晚期組裝員」。

**少了這位晚期組裝員，碼頭會同時付出結構與功能兩層代價。** 在全基因剔除突變株 `blobbyNull` 的幼蟲接點裡，活性區總數掉了近三成，剩下的 BRP 圓環不再平滑而是扭曲成鋸齒或三角狀，側面電顯的 T 型支架幾乎絕跡，沒裝上去的晚期原料（BRP 及輔助釋放蛋白 RIM-BP、Unc13A）全堆成異位大團塊。更有趣的是，高壓冷凍電顯發現囊泡其實照樣緊貼在細胞膜上（0–5 與 0–10 奈米內的停靠數目沒變）；作者還在半路加入像「慢速吸鈣海綿」般的緩慢鈣螯合劑 EGTA-AM（如果鈣通道與囊泡距離拉遠，鈣離子擴散途中就會被攔截而使電流劇降），結果突變株並未變得更脆弱，顯示鈣通道距離正常。然而電生理一量，單次刺激的突觸電流依然幾乎腰斬！作者進一步改變細胞外鈣濃度，利用電流均值與起伏變異的數學關係（均值—變異數分析）把帳算清楚：一來是可用發射台（釋放位點）少了，二來是每座發射台在生理鈣濃度下的發射機率掉了（0.74 降到 0.59，拉高鈣濃度可補救），推測問題出在囊泡發射前最後一步的生化「預備（priming）」。

**最關鍵的一步，是把焦點從幼蟲肌肉拉回成蟲大腦的學習記憶。** 因為全基因剔除的成蟲從蛹羽化出來的比例偏低、爬行也變慢，作者改用溫控開關（`Gal80^ts`：平時養在 18 °C 時開關鎖住不動作），等果蠅羽化長大後才升溫至 29 °C，單獨在記憶中樞蕈狀體（[[e-mushroom-body]]）的主體神經元（肯揚細胞）裡用基因剪刀剪除 Blobby。結果果蠅在訓練後 5 分鐘的短期記憶雖未達統計顯著差異，但 *p* = 0.0574 已緊貼傳統 0.05 顯著門檻；過了 **1 小時與 3 小時的中期記憶則幾乎徹底歸零**；留在 18 °C 不剪除的對照組則完全正常。**這顯示 Blobby 不只是幼蟲蓋突觸的工具，更是成蟲大腦把剛學到的教訓「鞏固成幾小時記憶」的必要零件。**

**不過，讀這篇時有兩件最容易誤判的事必須記在心裡。** 第一，這篇所有關於「支架變形、團塊堆積與釋放機率下降」的精細機制全都是在**幼蟲肌肉接點**量出來的，成蟲蕈狀體裡只做了染色和行為測試，並沒有直接量過成蟲肯揚細胞的突觸有沒有長出異常團塊；第二，論文在方法節寫了 24 小時長期記憶與確認果蠅是否仍聞得到氣味、怕不怕電擊的感官對照，正文與圖表卻完全沒放出這些數據，加上 5 分鐘短期記憶的 *p* = 0.0574 已經貼近顯著邊界、且缺 18 °C 短期記憶對照，因此「Blobby 只管鞏固、完全不影響學習與感官」的說法仍需保留幾分彈性。

---

## 專業文

### 一、概述

- **主要問題**：果蠅突觸前活性區（AZ）核心支架蛋白 Bruchpilot（BRP，ELKS 家族）於發育期以數小時尺度逐步組裝，並於成蟲蕈狀體參與記憶鞏固。除了既有的核心支架（Liprin-α、Syd-1、RIM-BP、Unc13A）與激酶 SRPK79D 之外，是否存在專門調控 BRP 支架奈米組裝與成蟲記憶可塑性的新型活性區蛋白？
- **重要性**：本篇以無偏見的腦突觸體 BRP-IP 質譜撈出並命名 `CG42795`／**Blobby**，將其定位於 BRP 奈米支架核心並拆解其對結構（T-bar、BRP 環、異位團塊）、生理（釋放位點 `N` 與釋放機率 `Prel`）與成蟲蕈狀體嫌惡中期記憶（1 h、3 h MTM）的雙重貢獻，直接銜接 Sigrist 團隊長期建立的「活性區支架重塑＝中期記憶鞏固機制」架構。
- **發表當時的領域現狀（2024–2025）**：遺傳與活體成像已確立果蠅 NMJ 活性區組裝時序——Liprin-α 與 Syd-1 為早期支架，BRP 與 RIM-BP、Unc13A 為晚期納入（Fouquet et al. 2009；Owald et al. 2010；Liu et al. 2011；Böhme et al. 2016）。線蟲與哺乳動物研究指出 ELKS/Liprin-α 的液—液相分離（LLPS）與 SRPK 磷酸化調控支架成熟（McDonald et al. 2020；Driller et al. 2019；Ghelani et al. 2023）。在成蟲果蠅行為上，Turrel et al. 2022 與 Sigrist 團隊已證實肯揚細胞成蟲期敲降 BRP 專一損害 1–3 h MTM 而保留 STM，而 Rab3 突變則造成不對稱 BRP 分布與記憶受損（Graf et al. 2009；本庫 [[s-sachidanandan-2026-rab3-presynaptic-depression]]）。

### 二、方法

```mermaid
flowchart TD
    A["生化撈取與驗證<br/>~6,000 顆 10–20 d 成蟲頭突觸體<br/>抗 BRP-last200 Co-IP（4 重複）→ Orbitrap LFQ 質譜<br/>製備抗 BlobbyC-term / ex8b 抗體與 WB"] --> B["CRISPR 基因品系建置（Well Genetics）<br/>blobbyNull（雙段刪 4,724 + 5,000 bp）<br/>blobbyGFP（S772 後插入 eGFP）<br/>blobby-KDRT-4xSTOP-KDRT-ALFA（ok6 / mef2 條件開鎖）<br/>blobbygRNA（成蟲體細胞剪除）"]
    B --> C["幼蟲 NMJ 共軛焦、gSTED 與活體追蹤<br/>3 齡 muscle 4（共軛焦 63× NA 1.4；gSTED 100× NA 1.4, 20 nm 像素）<br/>活體 0 h & 24 h 追蹤（muscle 26/27, BRP-mRuby + Blobby-GFP）"]
    B --> D["傳統電顯與高壓冷凍電顯（HPF-EM）<br/>傳統戊二醛固定（3 齡 muscle 6/7, 60 nm 切片）計 T-bar<br/>HPF-EM（晚 2 齡/早 3 齡, Leica EM ICE）量 0–5 / 0–10 nm 囊泡"]
    B --> E["幼蟲 NMJ 雙電極電壓鉗（TEVC）<br/>3 齡 muscle 6，1.5 mM Ca²⁺ HL3（mEJC −80 mV；eEJC −60 mV）<br/>PP10 / PP30、0.1 mM EGTA-AM 30 min<br/>均值—變異數分析（0.325–4.5 mM Ca²⁺）"]
    B --> F["成蟲羽化、SING 與 T 迷宮嫌惡制約<br/>blobbyNull 羽化率（n=7）與 SING（5–6 d, n=9）<br/>Gal80ts,Cas9/blobbygRNA;VT30559/+（2–3 d 升 29 °C vs 18 °C）<br/>1:100 OCT/MCH + 120 V AC 12×/1 min → 5 min / 1 h / 3 h 測試"]
```

- **生化與質譜**：取 10–20 d 齡成蟲果蠅約 6,000 顆頭／重複（4 生物重複），以 320 mM 蔗糖差速離心純化突觸體（P2），以 20 µg 天竺鼠抗 `BRP^last200`（對照組天竺鼠 IgG）於 4 °C 隔夜 Co-IP，SDS-PAGE 切膠胰蛋白酶消化後於 Orbitrap Fusion Lumos 進行 LC-MS/MS，MaxQuant 1.6.2.6 + Perseus（1% FDR，log₂ LFQ 雙尾 *t* 檢定）分析。
- **CRISPR 工具與條件救援**：與台北 Well Genetics 合作建立 `blobbyNull`（連續刪除 4,724 bp 與 5,000 bp）、`blobbyGFP`（於 `CG42795-RG` S772 後插入 eGFP）、`blobby-KDRT-4xSTOP-KDRT-ALFA`（以 `ok6-Gal4` 或 `mef2-Gal4` 驅動 KD recombinase 切除 STOP）及 `blobbygRNA`（標靶所有 6 種轉錄本 RA/RB/RC/RE/RF/RG）。
- **顯微與電顯**：Abberior Expert Line 雙脈衝 STED（775/595 nm，750 ps 時間閘控，100× NA 1.4 油鏡，20 nm 像素，Richardson-Lucy 去卷積，40 nm FWHM）；AZ 周長以自寫 ImageJ 腳本（Fourier bandpass + MaxEntropy + watershed）量化。傳統電顯（muscle 6/7，60 nm 切片）計 T-bar；HPF-EM（晚二齡／早三齡幼蟲，Leica EM ICE，15% Ficoll400，60 nm 切片，400×450 nm ROI）量囊泡與質膜距離。
- **電生理**：三齡幼蟲 muscle 6（A2/A3），3 M KCl 電極（20–35 MΩ），1.5 mM Ca²⁺ HL3（均值—變異數分析依序換液 0.325、0.75、1.5、3.0、4.5 mM Ca²⁺，每濃度取 7 次重複扣除前 3 次以減超預備效應，以 `SD² = q·Ī − Ī²/N` 擬合拋物線；EGTA-AM 0.1 mM 預孵 30 min）。
- **行為與統計**：T 迷宮嫌惡制約於 25 °C、80% 濕度、微弱紅光下進行（40–50 隻果蠅／組，1:100 OCT/MCH 於石蠟油，120 V 交流電擊 12 次／1 min，測試 1 min，兩組互惠平均得 PI）。2–3 d 齡成蟲移至 29 °C 誘導 gRNA 或留 18 °C（**未寫明 29 °C 誘導天數**）。方法節另寫到 3 輪間隔 15 min 之 24 h LTM、嗅覺靈敏度、電擊趨避及 100 Hz 60 脈衝電生理，**均無對應結果**。統計用 Prism 7/8 與 SPSS 29，明言**未盲測、未隨機分組、未事前估算樣本數**。

### 三、結果

#### 3.1 BRP 互動體鑑定與 Blobby 突觸前晚期組裝（Figs. 1–2）

![Figure 1：BRP 免疫沉澱質譜鑑定 Blobby（CG42795）、結構域與幼蟲 NMJ 表現](../../assets/lutzkendorf2025-fig1.jpg)

<small>圖片出處：Lützkendorf, Matkovic-Rachid, Liu ... Wahl & Sigrist. *Nat Commun* 16: 271 (2025), Figure 1。CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11696761/)。</small>

> **原圖說（Figure 1）：** Identification of a protein enriched in the AZ scaffold protein complex. (A) Volcano plot of LFQ MS data plotting the logarithmic difference from quadruplicate experiments of coprecipitated protein levels from the BRP-IP compared with the IgG control. X-axis represents log2 fold-change values, y-axis displays –log10 of the p-value, p-values < –log10(0.05) was considered significant, differences are highlighted. (B) Western blot analysis of Blobby reactivity in adult brain protein extracts from the indicated genotypes, probed with anti-Blobbyex8b and anti-BlobbyC-term antibodies. Anti-Tubulin probing used as a loading control. Prominent Blobby bands are observed in wild type (w1118, first lane) but absent in blobbyNull mutant brains. This experiment was performed three independent times with similar results. (C) Western blot of anti-BRP immunoprecipitates from Drosophila brain synaptosome preparations, probed for BRP and BlobbyC-term. Left lane: Input (0.5%), middle lane: gpIgG control, right lane: BRP immunoprecipitate. This experiment was independently repeated twice in quadruplicate. (D) Schematic representation of Blobby/CG42795 domain structure, indicating predicted domains: Tre-2, Bub2 and Cdc16 (TBC) domain (green), coiled-coil domains (blue), intrinsically disordered regions (IDR: gray). (E) Representative images of muscle 4 NMJs from third instar control and blobbyNull mutants, labeled with BlobbyC-term antibody and HRP staining. This experiment was independently repeated two times (each 5 biological replicates) with similar results.

**圖說中譯：** 活性區支架蛋白複合體富集蛋白之鑑定。(A) 4 重複 BRP-IP 對 IgG 對照之無標記定量質譜火山圖。(B) 成蟲腦萃取液以抗 Blobbyex8b 與 BlobbyC-term 抗體進行西方墨點法（w1118 有明確 250 kDa 以上條帶，blobbyNull 消失，獨立重複 3 次）。(C) 果蠅腦突觸體抗 BRP 免疫沉澱之西方墨點法（左：0.5% 輸入；中：gpIgG；右：BRP-IP，重複 2 次各 4 重複）。(D) Blobby/CG42795（3,214 aa）預測結構域示意：N 端 TBC 結構域（綠）、捲曲螺旋（藍）、本質無序區 IDR（灰）。(E) 三齡幼蟲 muscle 4 NMJ 抗 BlobbyC-term 與 HRP 染色（blobbyNull 訊號消失）。

**解讀：** 質譜火山圖（圖 1A）清楚顯示 `CG42795/Blobby` 的 log₂ fold-change（**位於 11 右側，約 12.2**）高居所有共沉澱蛋白之首，高於已知核心夥伴 BRP、Unc-13B、Liprin-α、Syd-1、Rim、Unc-13A 與 Srpk79D；雙獨立抗體於 `blobbyNull` 完全消失（圖 1B、E）確認抗體專一性與基因完全剔除。需注意 Co-IP 僅證明兩者位於同一生化複合體，尚未證明純化蛋白間的直接物理結合；圖 1A 圖說把顯著門檻筆誤寫成 `p-values < -log10(0.05)`；且圖 1C 左道標示德文 `Eluat`（洗脫液）卻在圖說寫成 `Input (0,5%)`。

![Figure 2：Blobby 奈米定位於 BRP 支架核心、仰賴 BRP 且於新生 AZ 晚期融入](../../assets/lutzkendorf2025-fig2.jpg)

<small>圖片出處：Lützkendorf et al. *Nat Commun* 16: 271 (2025), Figure 2。CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11696761/)。</small>

> **原圖說（Figure 2）：** Blobby is integrated into the AZ scaffolds of developing NMJ synapses. (A, B) Confocal images of muscle 4 NMJs from third instar larvae, labeled with the indicated antibodies. A shows wild type (w1118) animals, B blobby-STOP-ALFA and ok6>blobby-ALFA. (C) gSTED images of muscle 4 NMJs from larvae expressing endogenously GFP-tagged Blobby, stained for BRPNC82, BlobbyC-term and GFP. Magnified images show individual AZs in planar (I) and vertical (II) orientations. Measurements: BlobbyGFP–BRPNC82: 20 ± 2 nm (n = 150 AZs, 4 animals); BlobbyGFP–BlobbyC-Term: 14 ± 2 nm (n = 47 AZs, 4 animals); BlobbyC-Term–BRPNC82: 17 ± 2 nm (n = 47 AZs, 4 animals). (D) Representative confocal images of muscle 4 NMJs from w1118 and brpNull mutants, stained with Blobbyex8b (magenta) and RIM-BPC-term (green). (E, F) Quantification of overlap between BRP [⚠️ 實為 RIM-BP] and Blobbyex8b signals in controls and brpNull: (E) Pearson's: w1118 0.59 ± 0.03, n = 31, N = 4; brpNull 0.14 ± 0.05, n = 31, N = 4, p < 0.0001; (F) Manders tM2: w1118 0.5 ± 0.04, brpNull 0.35 ± 0.04, p = 0.0014 (Kolmogorov-Smirnov test). (G) Confocal live imaging of muscles 26/27 with Blobby-GFP and BRP-mRuby at 0 hr and 24 hr. Orange arrowheads: persisting AZs; white arrowheads: newly forming AZs with BRP without Blobby at 24 hr. (H) Normalized intensity of BRP and Blobby vs AZ spot area (n = 11): 0.05 µm² diff 0.2267 ± 0.03978, p < 0.0001; 0.1 µm² diff 0.1077 ± 0.03616, p = 0.0074; 0.15–0.35 µm² ns (unpaired two-sided t-test).

**圖說中譯：** Blobby 融入發育中 NMJ 突觸之 AZ 支架。(A、B) 三齡幼蟲 muscle 4 共軛焦影像：Blobby 與 BRP/RIM-BP 共定位（A），`ok6>blobby-ALFA` 專一於運動神經元恢復 ALFA 標記（B）。(C) 內源 `Blobby-GFP` 三色 gSTED：與 BRP^NC82 相距 17–20 nm。(D–F) `brpNull` 突變株中 Blobby 與 RIM-BP 的共定位顯著下降（Pearson 0.59→0.14，p < 0.0001；Manders 0.50→0.35，p = 0.0014）。(G) 活體幼蟲 muscle 26/27 間隔 24 h 追蹤：新生 AZ（白箭頭）於 24 h 具 BRP 但缺 Blobby。(H) 依 AZ 面積分組，0.05 與 0.10 µm² 小型未成熟 AZ 的 BRP 相對強度顯著高於 Blobby（n = 11）。

**解讀：** 這張圖建立三項關鍵事實：突觸前來源（B 與肌肉陰性對照 Fig. S2）、距 BRP 末梢表位僅 17–20 nm 且受 BRP 錨定（C–F，但在 `brpNull` 中大量 Blobby 仍抵達 AZ 附近顯示長程軸突運輸不完全仰賴 BRP）、以及比 BRP 更晚整合進新生 AZ（G–H）。稽核抓到三處內部不一致：(1) 正文 p. 2 寫圖 2C 用 `Blobbyex8b`，圖與圖說實為 `BlobbyC-term`（且插圖標題誤印 `BlobbyC-termFP`）；(2) 圖 2E–F 圖說誤寫量化對象為 `BRP and Blobbyex8b`（`brpNull` 根本無 BRP，實際是 `RIM-BP`）；(3) 圖 2H 繪出 8 個 0.05 µm² 區間（含 0.40 µm²），但圖說只報到 0.35 µm²、方法節寫成 `0.1 µm² bins`，且逐組做未校正 *t* 檢定。

#### 3.2 缺失 Blobby 導致活性區減少、BRP 支架變形、異位團塊與 T-bar 消失（Figs. 3–5）

![Figure 3：blobbyNull 與條件品系幼蟲 NMJ 之面積、活性區數目與異位 BRP 團塊量化](../../assets/lutzkendorf2025-fig3.jpg)

<small>圖片出處：Lützkendorf et al. *Nat Commun* 16: 271 (2025), Figure 3。CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11696761/)。</small>

> **原圖說（Figure 3）：** Analysis of *blobby* mutant NMJs via confocal microscopy. (A, F) Representative confocal images of muscle 4 NMJs stained with BRP^NC82 (green) and GluRIID (magenta) for *w1118* vs *blobbyNull* (A–E) and *ok6>blobby-ALFA* vs *blobby-STOP-ALFA* (F–J). (B, G) Normalized NMJ area: *w1118* 100 ± 8.1 (n=16, N=4) vs *blobbyNull* 74.58 ± 7.26 (n=16, N=4), p = 0.0263; *ok6>blobby-ALFA* 100 ± 7.9 (n=16, N=4) vs *blobby-STOP-ALFA* 72.78 ± 7.66 (n=15, N=4), p = 0.0197. (C, H) Normalized #AZs: *w1118* 100 ± 9.6 vs *blobbyNull* 70.7 ± 9.4 (n=16, N=4), p = 0.0368; *ok6>blobby-ALFA* 100 ± 9.49 (n=15, N=4) vs *blobby-STOP-ALFA* 74.29 ± 6.78 (n=14, N=4), p = 0.0385. (D, I) Normalized AZ density: *w1118* 100 ± 5.71 (n=16) vs *blobbyNull* 92.35 ± 6.89 (n=17), p = 0.4023; *ok6>blobby-ALFA* 100 ± 4.35 (n=15) vs *blobby-STOP-ALFA* 113.7 ± 7.7 (n=16), p = 0.1384. (E, J) Ectopic BRP not apposed to GluRIID (%): *w1118* 0.7 ± 0.07% (n=32, N=5) vs *blobbyNull* 11.2 ± 1.7% (n=38, N=5), p < 0.0001; *ok6>blobby-ALFA* 0.59 ± 0.1% (n=15, N=4) vs *blobby-STOP-ALFA* 3.5 ± 1.2% (n=15, N=4), p = 0.0281 (Kolmogorov-Smirnov test).

**圖說中譯：** 共軛焦顯微分析 *blobby* 突變株 NMJ。(A–E) *w1118* 對 *blobbyNull*、(F–J) *ok6>blobby-ALFA* 對 *blobby-STOP-ALFA*：缺失 Blobby 使相對 NMJ 面積（B、G）與總活性區數（C、H）均顯著降至約 71–75%，活性區密度不變（D、I），而未對準突觸後 GluRIID 的異位 BRP 比例顯著上升（E：0.7%→11.2%；J：0.59%→3.5%）。

**解讀：** 兩套遺傳對照（全剔除 vs 運動神經元專一救援）方向高度一致，證實減小的 NMJ 與異位 BRP 團塊均屬突觸前細胞自主效應。注意一個視覺標示瑕疵：B–D 與 G–I 的數據均已正規化為對照組 = 100（%），但圖軸仍沿用原始單位 `NMJ area (µm²)`、`# AZs/ NMJ area (µm²)`，容易讓未細讀圖說的讀者誤以為實際面積恰好 100 µm²。此外，`blobby-STOP-ALFA` 的異位 BRP 比例（3.5%）僅約 `blobbyNull`（11.2%）的三分之一，推測源於遺傳背景差異或少量滲漏。

![Figure 4：gSTED 顯示 blobbyNull 活性區 BRP 環呈鋸齒變形、Cac 間距正常且 blobs 含晚期支架蛋白](../../assets/lutzkendorf2025-fig4.jpg)

<small>圖片出處：Lützkendorf et al. *Nat Commun* 16: 271 (2025), Figure 4。CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11696761/)。</small>

> **原圖說（Figure 4）：** gSTED characterization AZ scaffolds and ectopic scaffold accumulations ("blobs") in *blobbyNull*. (A) gSTED images of muscle 4 NMJs stained for BRP; arrows indicate disrupted "zig-zag-like" BRP scaffolds. (B) Perimeters of BRP gSTED images: *w1118* 1.40 ± 0.01 µm (n = 37) vs *blobbyNull* 1.60 ± 0.02 µm (n = 42), p < 0.0001 (unpaired two-sided t-test). (C, D) gSTED co-staining of BRP with RIM-BP (C) and Unc13A (D). (E) gSTED of on-locus *Cac^GFP* with BRP. (F) Nearest-neighbor inter-*sfCac^GFP* distances within 1 µm: *sfCac^GFP* 252.52 ± 17.09 nm (n = 43) vs *sfCac^GFP; blobbyNull* 214.27 ± 11.54 nm (n = 30), Mann-Whitney U, ns. (G–J) gSTED of individual "blobs" stained for BRP with RIM-BP (G), Unc13A (H), Syd-1 (I), Unc13B (J).

**圖說中譯：** `blobbyNull` 活性區支架與異位團塊（「blobs」）之 gSTED 分析。(A–B) `blobbyNull` 的 BRP 奈米環呈鋸齒／三角狀，周長由 1.40 增至 1.60 µm（p < 0.0001）。(C–D) RIM-BP 與 Unc13A 隨變形 BRP 分布。(E–F) 鈣通道 Cac^GFP 聚落仍位於中心且最近鄰距離無顯著差異（252.5 vs 214.3 nm，ns）。(G–J) 異常 blobs 含 RIM-BP（G）與 Unc13A（H），大多不含 Syd-1（I）與 Unc13B（J）。

**解讀：** 這張圖把 `blobbyNull` 與 `brpNull` 切出質的差異：`brpNull` 會使鈣通道 Cac 聚落瓦解，而 `blobbyNull` 保留了位於中心的 Cac 聚落與鄰近間距（圖 4E–F），且異常團塊專一聚集「晚期組裝原料」（BRP/RIM-BP/Unc13A）而非早期元件（Syd-1/Unc13B），與 `SRPK79D` 突變的 blobs 成分一致。稽核抓到兩處矛盾：(1) 圖 4B 圖說寫 `n = 37` 與 `n = 42` 膨大，Methods p. 15 卻寫 `22–26 boutons (4–5 animals)`；(2) Discussion p. 10 宣稱 blobs 缺乏「Liprin-α 與 Syd-1」，但全文從未對 blobs 染過 Liprin-α。

![Figure 5：傳統電顯 T-bar 幾乎消失，但高壓冷凍電顯（HPF-EM）顯示囊泡停靠距離未受損](../../assets/lutzkendorf2025-fig5.jpg)

<small>圖片出處：Lützkendorf et al. *Nat Commun* 16: 271 (2025), Figure 5。CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11696761/)。</small>

> **原圖說（Figure 5）：** Electron microscopic analysis of *blobby* mutant NMJs. (A, B) Conventional transmission EM (glutaraldehyde fixation): T-bars per AZ section: *w1118* 0.24 ± 0.05 (n = 38 boutons, N = 80 AZs) vs *blobbyNull* 0.05 ± 0.02 (n = 33 boutons, N = 76 AZs), 3 animals/genotype, p = 0.0039 (Mann-Whitney). (C–G) High-pressure freeze (HPF) EM: (D) SVs (<40 nm) within 0–5 nm of PM per 400 nm AZ: *w1118* 0.62 ± 0.07 (n = 14) vs *blobbyNull* 0.51 ± 0.11 (n = 19), p = 0.1207; (E) 0–10 nm: *w1118* 0.88 ± 0.12 vs *blobbyNull* 0.79 ± 0.10, p = 0.8381 (Kolmogorov-Smirnov, 3 animals). (F) SV distance distribution: *w1118* 0.18 ± 0.003 µm (n = 702) vs *blobbyNull* 0.18 ± 0.004 µm (n = 497), p = 0.1042 (Mann-Whitney). (G) Larger clear vesicles (>40 nm): *w1118* 0.18 ± 0.02 µm (n = 30) vs *blobbyNull* 0.22 ± 0.02 µm (n = 35), p = 0.0743 (t-test).

**圖說中譯：** *blobby* 突變株 NMJ 的電子顯微分析。(A–B) 傳統戊二醛固定電顯顯示每 60 nm 活性區切片之 T-bar 數由 0.24 暴跌至 0.05（p = 0.0039）。(C–G) 高壓冷凍電顯顯示距質膜 0–5 nm（D）與 0–10 nm（E）之停靠囊泡數及整體距離分布（F）皆無顯著差異，大於 40 nm 之透明囊泡呈略遠離趨勢（G，p = 0.0743）。

**解讀：** 這是全篇機轉解離最漂亮的一步：即使經典 T-bar 形態幾乎瓦解（掉近八成），HPF-EM 卻證明物理上的囊泡停靠（0–5 nm 與 0–10 nm）並未顯著受損，把後面電生理輸出下降的元兇指向「功能性釋放位點減少」與「分子預備（priming）效率下降」。注意兩處細部瑕疵：Methods p. 16 把分組寫成 `0–5 nm` 與 `5–10 nm`，但圖 5E 實為累積的 `0–10 nm`；圖 5F–G 圖說把囊泡數 `n = 702/497` 錯定義為 `n: number of boutons`，圖 5G Y 軸拼錯 `Distance ov vesicles`（圖上 `p=0.0743` 印製正確，文字抽取時的雙 `p` 為 PDF 抽字假象）。

#### 3.3 雙電極電壓鉗與均值—變異數分析（Figs. 6–7）

![Figure 6：blobbyNull 與條件缺失品系之雙電極電壓鉗（TEVC）電生理分析](../../assets/lutzkendorf2025-fig6.jpg)

<small>圖片出處：Lützkendorf et al. *Nat Commun* 16: 271 (2025), Figure 6。CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11696761/)。</small>

> **原圖說（Figure 6）：** Two-electrode voltage clamp analysis of *blobby* mutant NMJs comparing *blobbyNull* vs *w1118* (A–H) and *ok6,blobby-STOP-ALFA* vs *ok6>blobby-ALFA* (I–P). (B, J) eEJC amplitudes: *w1118* −86.91 ± 8.96 nA (n=12) vs *blobbyNull* −43.03 ± 4.40 nA (n=12), p = 0.0002; *ok6>blobby-ALFA* −93.42 ± 6.13 nA (n=10) vs *ok6,blobby-STOP-ALFA* −45.73 ± 3.40 nA (n=10), p < 0.0001. (C, K) Quantal content: *w1118* 115.70 ± 11.09 vs *blobbyNull* 69.88 ± 4.49 (p = 0.0009); *ok6>blobby-ALFA* 222.20 ± 23.23 (n=7) vs *ok6,blobby-STOP-ALFA* 87.74 ± 6.96 (n=10, p = 0.0002). (D, L) PPR 10 ms: *w1118* 0.74 ± 0.05 (n=12) vs *blobbyNull* 1.01 ± 0.10 (n=11, p = 0.0269); *ok6>blobby-ALFA* 0.57 ± 0.02 vs *ok6,blobby-STOP-ALFA* 1.03 ± 0.05 (n=10, p = 0.0002). (E, M) PPR 30 ms: *w1118* 0.99 ± 0.02 (n=12) vs *blobbyNull* 1.39 ± 0.06 (n=11, p < 0.0001); *ok6>blobby-ALFA* 0.92 ± 0.01 vs *ok6,blobby-STOP-ALFA* 1.30 ± 0.02 (n=10, p < 0.0001). (G, O) mEJC amplitude: *w1118* −0.75 ± 0.04 nA vs *blobbyNull* −0.60 ± 0.05 nA (p = 0.0228); *ok6>blobby-ALFA* −0.41 ± 0.03 nA (n=7) vs *ok6,blobby-STOP-ALFA* −0.55 ± 0.05 nA (n=10, p = 0.1658). (H, P) mEJC frequency: ns (p = 0.2261, 0.1663). Unpaired two-sided t-test, 4–6 animals (1–2 cells/animal).

**圖說中譯：** *blobby* 突變株 NMJ 之雙電極電壓鉗分析。兩套遺傳對照（全剔除 A–H；條件缺失對運動神經元救援 I–P）均呈現 eEJC 減半、量子含量驟降及 10/30 ms 雙脈衝比值顯著升高（代表釋放機率下降）；但 mEJC 振幅僅在 `blobbyNull` 顯著下降（G，p = 0.0228），條件品系無顯著差異（O，p = 0.1658）。

**解讀：** 兩套獨立遺傳背景一致重現 eEJC 腰斬（約 −50%）與 10/30 ms 雙脈衝比值升高，是強的突觸前釋放機率受損證據。需注意兩項嚴重瑕疵：(1) 兩組品系並非在所有指標上完全相同：`blobbyNull` 的自發 mEJC 振幅顯著下降（−0.75 → −0.60 nA，p = 0.0228），而條件品系 `ok6,blobby-STOP-ALFA` 無顯著差異（p = 0.1658）；(2) **【重大】Fig. 6J–P（`ok6,blobby-STOP-ALFA`）圖說數字與原圖散點全面不符**——與 Fig. 7F 同屬嚴重製稿事故：6J 圖說寫 `−45.73 nA (n=10)` 而原圖紫點均值約 `−50.5 nA`（11 點）；6K 圖說寫 `87.74` 而原圖約 `113`；6L 圖說寫 `1.03` 而原圖約 `0.83`（實為抑制減弱而非 >1 易化）；6M 圖說寫 `1.30` 而原圖約 `1.07`；6O 圖說寫 `−0.55` 而原圖約 `−0.46`；6P 圖說寫 `1.66 Hz` 而原圖約 `3.7 Hz`（相差逾兩倍）。

![Figure 7：不同鈣濃度下之均值—變異數分析拆解釋放機率 Prel 與功能性釋放位點數 N](../../assets/lutzkendorf2025-fig7.jpg)

<small>圖片出處：Lützkendorf et al. *Nat Commun* 16: 271 (2025), Figure 7。CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11696761/)。</small>

> **原圖說（Figure 7）：** Mean-variance analysis of SV release in *blobby* mutants. (A) eEJC across Ca²⁺ (0.325–4.5 mM): significant reduction at 0.75 mM (*w1118* −33.56 vs *blobbyNull* −17.76 nA, p = 0.0455) and 1.5 mM (−70.40 vs −49.62 nA, p = 0.0086); 0.325 (p = 0.0578), 3.0 (p = 0.1169), 4.5 mM (p = 0.1258) ns. (B) Variance vs mean eEJC parabolic fit (圖說寫 n = 1 animal，與方法節矛盾). (C) Quantal size *q*: *w1118* −0.25 ± 0.04 pC (n=8) vs *blobbyNull* −0.32 ± 0.04 pC (n=9), p = 0.2267. (D) Release probability *Prel*: reduced at 1.5 mM (*w1118* 0.74 ± 0.03, n=8 vs *blobbyNull* 0.59 ± 0.02, n=9, p = 0.0016), overcome at 3.0 (p = 0.7497) and 4.5 mM (p = 0.9027). (E) Hill curve shows unchanged Ca²⁺ cooperativity. (F) Functional release sites *N*: caption prints *w1118* 316.90 ± 27.56 (n=8) vs *blobbyNull* 146.20 ± 28.35 (n=6), p = 0.0314.

**圖說中譯：** *blobby* 突變株囊泡釋放之均值—變異數分析。在 1.5 mM 生理鈣濃度下，eEJC（A）與釋放機率 `Prel`（D，0.74→0.59，p = 0.0016）顯著下降，高鈣（3.0、4.5 mM）可克服 `Prel` 缺陷；單量子大小 `q`（C）與鈣協同性（E）不變；功能性釋放位點數 `N` 顯著減少（F，p = 0.0314）。

**解讀：** 均值—變異數分析在生理概念上相當清楚，但**本圖存在全篇最嚴重的數據與圖說內部矛盾（至少 5 處）**：(1) **圖 7F 原圖散點與圖說相差近一倍**：圖說印 `w1118 316.90 ± 27.56 (n = 8)` 對 `blobbyNull 146.20 ± 28.35 (n = 6)`，但原圖上 `w1118`（8 點，~220–840）均值線近 **~490**，`blobbyNull` 實際畫出 **9 點**（~160–420）均值線約 **~275**，且 Y 軸拼錯 `N (realease sites)`；(2) 圖 7A 圖說寫 `blobbyNull n = 6`，但 1.5–4.5 mM 原圖散點明顯為 9 點；(3) 圖 7C `q` 單位印 `pC`（電荷），但 Methods p. 16 拋物線擬合用電流振幅 `nA` 與 `Variance (nA²)`；(4) 圖 7D 無因次的 `Prel` 在 0.325 與 4.5 mM 誤加單位 `nA`，且 3.0 mM `blobbyNull` 的 `0.90 ± 0.23` 與圖上極短誤差棒不符（疑為 `0.023`）；(5) 圖 7B 圖說寫 `n = 1 animal`，與 Methods p. 16「全資料集均值擬合」矛盾；且 A、D 跨 5 濃度皆採未校正 *t* 檢定。

#### 3.4 成蟲腦表現、運動與蕈狀體記憶鞏固（Fig. 8）

![Figure 8：blobbyNull 羽化率與爬行、成蟲全腦染色與成蟲蕈狀體剪除 Blobby 之嫌惡記憶測驗](../../assets/lutzkendorf2025-fig8.jpg)

<small>圖片出處：Lützkendorf et al. *Nat Commun* 16: 271 (2025), Figure 8。CC BY 4.0 授權；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11696761/)。</small>

> **原圖說（Figure 8）：** Blobby in the adult *Drosophila* brain and behavior. (A) Eclosion rates of *blobbyNull* vs *blobbyNull/TM6B*: *blobbyNull/TM6B* 81.71 ± 2.766, n = 7; *blobbyNull* 18.29 ± 2.766, n = 7 (Chi-square = 21.51, df = 6, p = 0.0015; expected 33%). Graphs show mean ± SD [⚠️ 數字實為 SEM]. (B) SING locomotion: *w1118* 0.7259 ± 0.03448, n = 9; *blobbyNull* 0.3926 ± 0.04523, n = 9, p < 0.0001 (t-test). (C) Adult brain immunostaining: Blobby extensively colocalizes with BRP in neuropil and is enriched in MB α/β lobes; absent in *blobbyNull*. (D–H) Post-developmental KD of *blobby* in KCs (`Gal80ts,Cas9/blobbygRNA;VT30559/+`): (D) STM 5 min, p = 0.0.0574 [⚠️ 筆誤], n = 10, ns; (E) MTM 1 h, F(3,30) = 20.23, p < 0.0001, n = 10, both Tukey vs controls ***p < 0.001; (F) MTM 1 h 18 °C, F(3,18) = 1.003, p = 0.3902, n = 6, ns; (G) MTM 3 h, F(3,20) = 24.35, p < 0.0001, n = 6, both Tukey ***p < 0.001; (H) MTM 3 h 18 °C, F(3,17) = 0.1574, p = 0.8558, n = 5, ns.

**圖說中譯：** Blobby 在成蟲果蠅腦與行為中的角色。(A) `blobbyNull` 羽化率 18.29% 顯著低於預期 33%（p = 0.0015）。(B) 震動負趨地爬行（SING）由 0.73 降至 0.39（p < 0.0001）。(C) 成蟲全腦染色顯示 Blobby 廣泛分布於突觸神經氈並富集於蕈狀體 α/β 葉，`blobbyNull` 完全消失。(D–H) 發育後於肯揚細胞（`VT30559` + `Gal80^ts,Cas9/blobbygRNA`）剪除 Blobby：5 min STM 未達顯著（D，p = 0.0574），1 h MTM（E）與 3 h MTM（G）均大幅受損（***p < 0.001），18 °C 非誘導對照（F、H）則正常。

**解讀：** 成蟲溫控剪除在 1 h 與 3 h MTM 的效應量極為劇烈（從圖判讀：1 h PI 由約 0.38、0.43 降至約 0.05；3 h PI 由約 0.32、0.38 降至約 **+0.02**；18 °C 對照皆正常約 0.35–0.51），為全篇最核心的記憶證據。然而本圖同時暴露出多項硬傷：(1) **圖 8A 圖例顏色顛倒**（黑點 ~82% 標成 `blobbyNull`、藍點 ~18% 標成 `blobbyNull/TM6B`，與圖說完全相反）；(2) **圖 8A–B SEM/SD 混淆**（圖說稱 `mean ± SD`，但印出的 `±2.766`、`±0.03448` 實為 SEM，圖上誤差棒才是 `SEM × √n` 的 SD）；(3) **圖 8E–H ANOVA 自由度全錯**：3 組基因型卻全印成 `F(3, N)`（正確應為 `F(2, N−3)`，如 8F 應為 `F(2,15)`、8H 應為 `F(2,14)`、8G 應為 `F(2,17)`），且 8G/8H 圖說只寫最小組 `n = 6`／`5`（實點為 7/7/6 與 6/6/5）；(4) **5 min STM 的 *p* = 0.0574（誤印 `0.0.0574`）逼近顯著且缺 18 °C 對照**，Methods 稱 STM 為「立即測試」而圖標 `5 min`，且成蟲僅用單一條 gRNA、無非標靶 gRNA 對照或回補救援，Fig. 8C 宣稱「富集於 α/β 葉」亦未定量或以分葉標記共染。

| 實驗項目（圖號） | 對照組 | 實驗／突變組 | 統計與樣本數 |
|---|---|---|---|
| NMJ 相對面積／AZ 總數（Fig. 3B–C） | `w1118`：100 ± 8.1%／100 ± 9.6% | `blobbyNull`：**74.58 ± 7.26%**／**70.7 ± 9.4%** | *t*-test，n = 16, N = 4，*p* = **0.0263**／**0.0368** |
| 異位 BRP（Fig. 3E, J） | `w1118`：**0.7 ± 0.07%**；`ok6>blobby-ALFA`：**0.59 ± 0.1%** | `blobbyNull`：**11.2 ± 1.7%**；`blobby-STOP-ALFA`：**3.5 ± 1.2%** | KS test，n = 32/38 (N=5), *p* < **0.0001**；n = 15 (N=4), *p* = **0.0281** |
| gSTED BRP 周長／電顯 T-bar（Fig. 4B, 5B） | 周長 **1.40 ± 0.01 µm**；T-bar **0.24 ± 0.05**/AZ 切片 | 周長 **1.60 ± 0.02 µm**；T-bar **0.05 ± 0.02**/AZ 切片 | 周長 n = 37/42, *p* < **0.0001**；T-bar n = 38/33 (N=80/76, 3 隻), *p* = **0.0039** |
| TEVC 誘發電流／30 ms PPR（Fig. 6B, E） | `w1118`：**−86.91 nA**／**0.99** | `blobbyNull`：**−43.03 nA**／**1.39** | *t*-test，n = 11–12（4–6 隻），*p* = **0.0002**／**<0.0001**（註：6J–P 條件品系因圖說與原圖散點全面不符未列入均值） |
| 均值—變異數 `Prel`（1.5 mM Ca²⁺, Fig. 7D） | `w1118`：**0.74 ± 0.03**（n = 8） | `blobbyNull`：**0.59 ± 0.02**（n = 9） | *t*-test，*p* = **0.0016**（3.0/4.5 mM ns） |
| 成蟲 KC 剪除記憶（Fig. 8D–H，從圖判讀 PI） | 29 °C 兩對照：STM ~0.37/0.38；1 h ~0.38/0.43；3 h ~0.32/0.38 | 實驗組：STM ~**0.30**（*p*=0.0574）；1 h ~**0.05**；3 h ~**+0.02** | 1 h/3 h ANOVA *p* < **0.0001**，Tukey 皆 `***p<0.001`；18 °C 皆 ns |

> 依 Figures 3–8 圖說與原圖彙整；Fig. 6J–P 與 Fig. 7F 因圖說與原圖散點嚴重矛盾未列入均值。

### 四、討論

作者將 Blobby 定位為「與 BRP 共存於活性區核心、在晚期融入的支架組裝調控蛋白」，並提出兩條機制假說：
1. **IDR 維持液態相分離（LLPS）與 SRPK79D 類似的防過早沉積角色**（屬推測，作者明言待實證）：Blobby 帶大片本質無序區，且 `blobbyNull` 的 blobs 成分（含 BRP/RIM-BP/Unc13A、缺 Syd-1/Unc13B）與 `SRPK79D` 突變幾乎一致，故推測 Blobby 協助把軸突運來的晚期支架前驅物轉化為可融入新生 AZ 的「可消耗狀態」。
2. **N 端 TBC 結構域（同源於人類 TBC1D30）可能經 Rab3 調控囊泡預備（priming）**（屬推測，作者明言待結構域缺失實驗驗證）：`Arl8` 突變雖也減少 AZ 數目卻不改變 PPR，而 `blobbyNull` 同時降低 `N` 與 `Prel` 且對 EGTA-AM 不敏感，指向囊泡預備而非僅僅原料不足。
3. **成蟲蕈狀體活性區重塑支撐 1–3 h MTM 鞏固**（行為表型強，但成蟲腦突觸機制屬自幼蟲 NMJ 外推）。

### 五、問題與限制

1. **跨發育階段與跨突觸外推（幼蟲麩胺酸能 NMJ → 成蟲膽鹼能 KC）**：所有超微結構（gSTED、EM、HPF-EM）與電生理（TEVC、均值—變異數、EGTA-AM）皆於幼蟲 NMJ 執行，成蟲蕈狀體內完全未檢驗 `VT30559 > Cas9, blobbygRNA` 是否真的引發 BRP blobs 或突觸釋放下降。
2. **成蟲誘導天數、敲除效率與關鍵行為對照全缺**：正文稱某未具名泛神經元品系可降 Blobby 約 50% 且標註 `(not shown)`；成蟲 `VT30559` 內的剪除效率與 29 °C 誘導天數全文未交代；僅用單一條 gRNA、缺乏第二獨立 gRNA／RNAi、非標靶 gRNA 對照或回補救援；Fig. 8C 宣稱富集於 α/β 葉亦無定量或分葉標記共染；5 min STM（*p* = 0.0574）逼近顯著且缺 18 °C 對照；方法節詳述卻**完全未呈報結果的四項實驗**包括 24 h LTM、嗅覺靈敏度／電擊趨避感官對照、100 Hz 高頻刺激列與成蟲腦 STED／`anti-Drep2` 染色（Methods p. 15 亦多印 `anti anti-Drep2`）。
3. **實驗設計與統計紀律限制**：Methods p. 17 明言實驗者未盲測、未隨機分組、未事前估算樣本數；Fig. 2H（7–8 區間）與 Fig. 7A、7D（5 鈣濃度）均採未校正之多次 *t* 檢定；全部補充圖表（Figs. S1–S7、Table I、Source Data）皆不在本機 PDF（？待查）。
4. **本庫稽核——16 項論文自身不一致與筆誤（不需人類裁決）**：
   - (1) **【重大】Fig. 6J–P（`ok6,blobby-STOP-ALFA`）圖說數字與原圖散點全面不符**（6J −45.73/n=10 vs 圖 ~−50.5/11 點；6K 87.74 vs ~113；6L 1.03 vs ~0.83；6M 1.30 vs ~1.07；6O −0.55 vs ~−0.46；6P 1.66 vs ~3.7 Hz）；
   - (2) **【重大】Fig. 7F 圖說與原圖散點嚴重矛盾**（圖說 316.90 vs 146.20、n = 8/6；原圖均值 ~490 vs ~275、突變組 9 點；Y 軸拼錯 `realease`）；
   - (3) **Fig. 8A 圖例顏色顛倒**（把高柱 ~82% 標成 `blobbyNull`、低柱 ~18% 標成 `blobbyNull/TM6B`）；
   - (4) **Fig. 8A–B SEM/SD 混淆**（圖說寫 `mean ± SD` 但所印誤差為 SEM，圖上誤差棒才是 SD）；
   - (5) **Fig. 8E–H ANOVA 自由度全錯**（3 組誤寫 `F(3, N)`，應為 `F(2, N−3)`），Fig. 8D 誤印 `p = 0.0.0574`，且 Methods 寫 STM 為「立即測試」而圖標 `5 min`；
   - (6) **Fig. 1C 左道標籤為 `Eluat`（洗脫液）卻於圖說寫 `Input (0,5%)`**，且 Fig. 1A 顯著條件誤寫 `p-values < -log10(0.05)`；
   - (7) **Fig. 2C 正文寫 `Blobbyex8b`、圖與圖說寫 `BlobbyC-term`**（插圖誤印 `BlobbyC-termFP`）；
   - (8) **Fig. 2E–F 圖說寫錯量化對象**（寫 `BRP and Blobbyex8b`，實為 `RIM-BP`）；
   - (9) **Fig. 2H 0.25 µm² 區間 `0.05053 ± 0.05296` 卻報 `p = 0.9293`**（與相鄰區間 p ≈ 0.32–0.34 不相容），且分箱數矛盾（圖 8 區間、圖說 7 區間、Methods `0.1 µm² bins`）；
   - (10) **Fig. 3B–D/G–I 正規化為 100% 卻留原始物理單位**；
   - (11) **Fig. 4B 膨大數矛盾**（圖說 n = 37/42 vs Methods 22–26 boutons）；
   - (12) **Discussion p. 10 誤稱 blobs 不含 Liprin-α**（全文未染 Liprin-α）；
   - (13) **Fig. 7 多處單位與 n 矛盾**（7C `q` 單位 `pC` vs Methods `nA`；7D `Prel` 誤加 `nA` 且 3.0 mM `±0.23` 疑為 `0.023`；7B `n = 1 animal` vs Methods 全資料集均值；7A `blobbyNull n = 6` vs 圖上 9 點）；
   - (14) **Fig. 5E（`0–10 nm`）vs Methods（`5–10 nm`）**、Fig. 5F–G 誤將囊泡數標為 `boutons`、5G 拼錯 `Distance ov vesicles`；
   - (15) **Methods p. 16 統計規則漏寫 `not`**（`If data did have a normal distribution, the nonparametric...`）；
   - (16) **Methods 漏列 `blobbygRNA/+; +/+`** 且誤寫 `A current of 120 AC`。

### 六、未來

作者自陳的方向包括：進行結構域缺失分析（區分 N 端 TBC 結構域與 C 端 IDR/CC 各自對釋放機率 `Prel` 與相分離組裝的貢獻）、測試 Blobby 與 `Rab3-GTP` 及激酶 `SRPK79D` 的生化交互作用，並以單分子超解析探測 `blobbyNull` 中 Unc13A/RIM-BP 的細微奈米偏移。

**本庫關注的後續**：本篇與同團隊 [[s-toppe-2026-mb-autophagy-prescale]]（蕈狀體自噬受損引發全腦 BRP 突觸前重塑）及 [[s-huang-2025-inc-pka-sleep-memory]] 緊密相扣，並與 [[s-sachidanandan-2026-rab3-presynaptic-depression]]（Rab3 媒介突觸前抑制與 3 min／3 h 記憶）及 [[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]]（逆行性遺忘與囊泡池）形成「活性區支架—Rab3—囊泡池」跨實驗室三角對話。

**尚未被回答的問題**：(1) 成蟲蕈狀體剪除 Blobby 後，肯揚細胞軸突葉的 BRP 奈米結構與突觸前鈣／乙醯膽鹼釋放是否真的發生與幼蟲 NMJ 相同的變化？(2) Blobby 的 TBC 結構域是否真的對 Rab3 具有 GAP 酵素活性，並與 [[s-sachidanandan-2026-rab3-presynaptic-depression]] 的 Rab3/PKA 路徑匯流？(3) 補齊 24 小時 LTM（ARM vs 蛋白質合成依賴型 LTM）與感官對照後，Blobby 缺失究竟是專一摧毀冷休克敏感型 ASM、還是同時影響 ARM 與 LTM？

---

## 相關

- [[numbers]] — 登記 NMJ 面積／AZ 數／異位 BRP、gSTED BRP 周長、電顯 T-bar、TEVC eEJC／PPR／`Prel` 與成蟲 KC 剪除 Blobby 之 STM／1 h／3 h MTM 分數
- 實體：[[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-gal80ts]]、[[e-w1118]]、[[e-t-maze]]
- 概念：[[c-memory-consolidation]]、[[c-performance-index]]、[[c-kc-mbon-plasticity]]
- 相關來源：[[s-toppe-2026-mb-autophagy-prescale]]、[[s-huang-2025-inc-pka-sleep-memory]]、[[s-sachidanandan-2026-rab3-presynaptic-depression]]、[[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]]、[[s-tully-1985-classical-conditioning]]
- 待開頁面：`e-bruchpilot`、`e-blobby`、`e-unc13a`、`e-rim-bp`、`e-cacophony`、[[e-vt30559-gal4]]、`e-ok6-gal4`

## 出處

Lützkendorf, J., Matkovic-Rachid, T., Liu, S., Götz, T., Gao, L., Turrel, O., Maglione, M., Grieger, M., Putignano, S., Ramesh, N., Ghelani, T., Neumann, A., Gimber, N., Schmoranzer, J., Stawrakakis, A., Brence, B., Baum, D., Ludwig, K., Heine, M., Mielke, T., Liu, F., Walter, A. M., Wahl, M. C., & Sigrist, S. J. (2025). Blobby is a synaptic active zone assembly protein required for memory in *Drosophila*. *Nature Communications*, 16: 271. https://doi.org/10.1038/s41467-024-55382-9

本篇依 Creative Commons Attribution 4.0 International License（CC BY 4.0）開放取用，本頁圖片均依 CC BY 4.0 授權自原文裁切重製並標明出處。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC11696761/ 免費閱讀。
