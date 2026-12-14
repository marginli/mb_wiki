---
title: "Recurrent architecture for adaptive regulation of learning in the insect brain"
citation: "Nature Neuroscience 23(4), 544–555 (2020). doi: 10.1038/s41593-020-0607-9 [全文（PMC 免費閱讀，作者稿）](https://pmc.ncbi.nlm.nih.gov/articles/PMC7145459/)"
created: 2026-12-15
updated: 2026-12-15
tags: [source, active, mb-learning, mb-memory-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2020-Recurrent%20architecture%20for%20adaptive%20regulation%20of%20learning%20in%20the%20insect%20brain.pdf -->

# Recurrent architecture for adaptive regulation of learning in the insect brain

**昆蟲大腦中適應性調控學習的循環迴路架構**

| 欄位 | 內容 |
|---|---|
| 出處 | Nature Neuroscience 23(4), 544–555 (2020). doi: 10.1038/s41593-020-0607-9 [全文（PMC 免費閱讀，作者稿）](https://pmc.ncbi.nlm.nih.gov/articles/PMC7145459/) |
| 日期 | 2020-04 刊期出版（PMC 作者稿公開日 2020-09-23；本機作者稿 PDF 未印投稿／修訂／接受日期） |
| 通訊作者 | **Marta Zlatic**（Lead Contact，zlaticm@janelia.hhmi.org）、**Albert Cardona**（cardonaa@janelia.hhmi.org）、**Ashok Litwin-Kumar**（ak3625@columbia.edu） |
| 作者 | 共 16 人；共同第一作者：**Claire Eschbach**、Akira Fushiki；共同第二作者：Michael Winding、Casey M. Schneider-Mizell、Mei Shao；其餘含 Rebecca Arruda、Katharina Eichler、Javier Valdes-Aleman、Tomoko Ohyama、Andreas S. Thum、Bertram Gerber、Richard D. Fetter、James W. Truman、**Ashok Litwin-Kumar**、**Albert Cardona**、**Marta Zlatic** |
| 機構 | HHMI Janelia Research Campus；Columbia University（Zuckerman Mind Brain Institute / Center for Theoretical Neuroscience）；Allen Institute for Brain Science；Univ. of Puerto Rico；McGill Univ.；Univ. of Leipzig；Leibniz Institut für Neurobiologie / Otto von Guericke Univ. Magdeburg；Univ. of Washington；MRC Laboratory of Molecular Biology / Univ. of Cambridge |
| 資料庫 | EM 全中樞神經系統體積與 CATMAID 重建公開於 https://l1em.catmaid.virtualflybrain.org/?pid=1 ；模型 Python 與 Matlab 程式碼稱附於 `Supplementary_Software.zip`；連結矩陣 `Supplementary Adjacency Matrix 1–3.csv` 與 `SourceData_Figure1.xls`（本機作者稿未附） |
| 補充資料 | Extended Data Figs. 1–10（**本機作者稿僅含圖說文字、缺圖檔**）、Supplementary Figs. 1–6、Supplementary Table、Supplementary Atlas、Supplementary Adjacency Matrices 1–3、Supplementary Software、SourceData_Figure1.xls（以上均未取得） |
| 編輯／審查 | 非具名審查期刊，PDF 未載編輯與審查人姓名 |

> **與本庫有關的作者**：**Claire Eschbach**、**Marta Zlatic**、**Albert Cardona** 為 [[s-eschbach-2021-learned-innate-valence-integration]] 的核心作者；**Ashok Litwin-Kumar** 為 [[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-li-2020-mb-connectome]]、[[s-yamada-2023-second-order-conditioning]]、[[s-ganguly-2024-visual-inputs-to-kc]] 與 [[s-jiang-2021-heterogeneous-dopamine-model]] 的共同作者。
> **授權說明**：付費期刊（非 CC 開放取用，Nature 條款）。全文請由資料表「出處」列的連結到 PMC 免費閱讀（Europe PMC Funders Group 作者稿）。**本庫不散布全文 PDF。** 本頁的 7 張主圖擷取自作者稿原文，版權屬原出版社，以教學與評論目的引用，每張圖下方標明出處。

---

## 為什麼重要

這篇論文補齊了本庫長期仰賴二手引述的一塊關鍵地基：收錄前庫內至少 11 個頁面（含 [[t-mbon-dan-feedback]]、[[e-mb054b]]、[[e-split-gal4]]、[[e-cschrimson]]、[[s-eschbach-2021-learned-innate-valence-integration]]、[[s-toshima-2026-individual-dan-multifunction]]、[[s-bennett-2021-rpe-model]]、[[s-poppinga-2026-no-memory-through-metamorphosis]]）提到它，卻無人核對過原文。它一方面是四條幼蟲多巴胺神經元 split-GAL4 品系（[[e-mb054b]]、`MB328B`、`SS02180`、`SS01716`）與單顆幼蟲垂直葉 DAN 光遺傳嫌惡學習的原始發表，另一方面更是動物界第一張「學習中樞全部調節神經元上游突觸級回饋線路圖」。

在 [[t-mbon-dan-feedback]] 的論述線上，先前庫內收錄的成蟲回饋研究（Ichinose 2015、Cohn 2015、Felsenberg 2017/2018、Huang 2024、Yamada 2023）多半聚焦於少數直接的 MBON→DAN 連結或單一區室的特定迴路。Eschbach 等 2020 在一齡幼蟲全腦電顯體積（[[e-larval-l1-connectome]]）中完整重建了所有調節神經元（MBIN）上游 102 對強連結輸入神經元，發現其中 **61 對（59.8%）** 並非來自外界感官，而是負責把 MBON 輸出回傳給調節神經元的間接回饋神經元（40 對一階 FBN、21 對二階 FB2N），且多數 DAN 超過一半的樹突輸入都來自這套多層回饋系統。

本篇同時結合離體全細胞電生理（在 DAN-i1 實證同區室抑制與跨區室去抑制匯聚）、單顆回饋神經元光遺傳行為（直接改寫記憶價性），以及連結體約束的循環網路模型（展示拿掉多層或跨區室回饋對消退、二階制約與情境依賴學習的打擊），將「預測價值」與「預測誤差」的迴路基礎推進到突觸級精度；然而，本機作者稿亦暴露出圖 7d/7e 互換、圖 4f 潛伏期數字不一致與 100 mM mecamylamine 筆誤等細節，收錄時逐一留存核對。

---

## 論文摘要（原文與中譯）

> Dopaminergic neurons (DANs) drive learning across the animal kingdom, but the upstream circuits that regulate their activity and thereby learning remain poorly understood. We provide the first synaptic-resolution connectome of the circuitry upstream of all DANs in a learning center, the mush-room body (MB) of *Drosophila* larva. We discover afferent sensory pathways and a large population of neurons that provide feedback from MB output neurons and link distinct memory systems (aversive and appetitive). We combine this with functional studies of DANs and their presynaptic partners and with comprehensive circuit modelling. We find that DANs compare convergent feedback from aversive and appetitive systems which enables the computation of integrated predictions that may improve future learning. Computational modelling reveals that the discovered feedback motifs increase model flexibility and performance on learning tasks. Our study provides the most detailed view to date of biological circuit motifs that support associative learning.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 多巴胺神經元（DANs）在整個動物界都驅動學習，但調控它們活性進而調控學習的上游迴路仍所知甚少。我們提供了某個學習中樞——果蠅幼蟲蕈狀體（MB）——之中所有多巴胺神經元上游迴路的第一份突觸解析度連結體。我們發現了傳入感覺路徑，以及一大群從蕈狀體輸出神經元提供回饋並連結不同記憶系統（嫌惡與食慾）的神經元。我們將此與多巴胺神經元及其突觸前夥伴的功能研究，以及全面的迴路建模結合起來。我們發現多巴胺神經元會比較來自嫌惡與食慾系統的匯聚回饋，使整合預測的計算成為可能，進而改善未來的學習。計算模型顯示，所發現的回饋模體提升了模型在學習任務上的彈性與表現。我們的研究為支持聯想學習的生物迴路模體提供了迄今最詳盡的視角。

---

## 科普文

想像一間負責記錄好壞經驗的教室：學生是負責記住各種氣味的 Kenyon 細胞（KC），黑板上的輸出評分員是蕈狀體輸出神經元（MBON），而在教室旁負責「打賞或處罰」的老師則是多巴胺神經元（DAN）等調節神經元。在最簡單的教科書模型裡，老師只看外界發生的事——電擊來了就開罰、糖來了就給賞——學生就把氣味和好壞連起來。但真實世界遠比這複雜：如果上次預期會挨電卻沒挨電（記憶「消退」），或是想拿「已經代表危險的氣味」再去教會另一個新氣味（「二階制約」），老師就不能只盯著外界，而必須**先聽聽評分員回報「我原本以為會發生什麼」**，再拿實際結果和預期相減。

**難題在於：沒人畫出過這張完整的「教室回饋網路圖」。** 過去在成蟲果蠅與哺乳動物腦中，科學家雖然零星找到幾條記憶輸出回頭影響多巴胺老師的路徑，但大腦太龐大，始終無法盤點「每一位老師的樹突上，到底有多少比例的輸入來自外界感官、又有多少來自先前的記憶」。Eschbach 團隊利用果蠅一齡幼蟲腦體積小、已拍出全中樞神經系統連續電子顯微照片（[[e-larval-l1-connectome]]）的優勢，把記憶中樞裡**所有**調節神經元上游的突觸前夥伴一條一條完整重建出來。

**解法帶來了一個出人意料的發現：老師一半以上的話，其實是聽舊記憶說的。** 團隊找出 213 對左右對稱的輸入神經元（加 5 顆不成對），聚焦在連結最強且左右穩定的 **102 對**，結果發現其中 **61 對（近六成）** 都是把 MBON 輸出回傳給老師的回饋神經元——包含 40 對「轉一手」的一階回饋神經元（FBN）與 21 對「轉兩手」的二階回饋神經元（FB2N），另外 41 對才是未收可靠 MBON 回饋的前饋神經元（FFN）。多數多巴胺老師超過 50% 的樹突輸入都來自這套多層回饋，遠高於少數直接從 MBON 連過來的突觸。而且，老師不是只聽自己那一格的回報：在已知傳遞物質的少數一階路徑裡，來自「自己同一格」的回饋全是抑制性的（4/4），而跨區室回饋多為興奮性或去抑制性（8/11）。團隊在離體幼蟲腦把微電極插進單顆獎賞老師 DAN-i1，果然證實活化同區室 MBON-i1 會抑制它、活化相反區室 MBON-m1 會透過雙重抑制把它推高。

更進一步，團隊設計了高度專一的遺傳開關，在活體幼蟲裡用紅光直接活化單獨一型回饋神經元並配對氣味：活化興奮性回饋神經元 `FB2N-19` 會像活化它的下游懲罰老師 `DAN-f1` 一樣製造嫌惡記憶；反之，活化抑制性 `FAN-7` 或麩胺酸性的 `FB2N-18/11` 則會壓住懲罰老師，反而讓幼蟲形成**獎賞**記憶。最後，團隊把整張真實接線圖與傳遞物質正負號套進循環神經網路模型，拿掉不同回饋層再讓模型學四種任務：只要抽掉間接回饋，一階制約、消退、二階制約與情境依賴學習全部惡化；抽掉跨區室回饋會重創二階制約；而只抽掉二階回饋就足以讓情境依賴學習表現大幅崩跌。

**代價與最容易被誤讀的地方是：不要把「模型算得出預測誤差」當成「已經在活體幼蟲腦中量到預測誤差」。** 本篇的電子顯微鏡連結體來自單一隻 6 小時大一齡幼蟲，行為與電生理則在三齡幼蟲進行；102 對上游神經元裡實際測過傳遞物質的只有少數（8 對 FBN、7 對二階回饋），真正插電極驗證的只有 DAN-i1 一顆（且同區室抑制在 9 隻幼蟲中有 3 隻出現在刺激開始、5 隻只在刺激結束才出現）。至於模型中出現的「預測誤差」神經元反應，是經過梯度下降最佳化後的模擬產物，作者自己也在討論節明言：果蠅調節神經元是否真的在活體表徵預測誤差，尚未獲得直接證實。

---

## 專業文

### 一、概述

- **主要問題**：果蠅蕈狀體（[[e-mushroom-body]]）中的調節神經元（modulatory neurons / MBINs，含多巴胺神經元 [[e-dopaminergic-neuron]]、章魚胺神經元 OAN 與傳遞物質未明的 MBIN）上游究竟由哪些前饋感官路徑與多層回饋迴路構成？這些迴路如何整合既有記憶輸出（[[e-mbon]]）與非條件刺激（US）來適應性地調控教學訊號？
- **重要性**：強化學習理論假設教學訊號反映預測誤差（[[c-prediction-error]]），前提是上游同時匯聚實際 US 與先前記憶預測。過去無論在脊椎動物中腦（腹側被蓋區 VTA）或成蟲果蠅，皆缺乏學習中樞全部調節神經元上游的完整突觸級連結體；本篇首度在全腦單突觸解析度下完成此盤點，並整合功能性電生理、光遺傳行為與連結體約束模型（[[c-connectome-model]]）。
- **發表當時的領域現狀（2020）**：先前 Eichler et al. 2017 已完成一齡幼蟲蕈狀體核心元件（KC、MBON、MBIN）的重構，Saumweber et al. 2018 與 Rohwedder et al. 2016 分別確認內側葉 pPAM 群單顆或群體活化可誘導幼蟲食慾記憶，而 Schroll et al. 2006 僅以寬譜 `TH-GAL4` 顯示垂直葉／側附肢／柄部 DL1 群整體可誘導嫌惡記憶，個別垂直葉 DAN 的懲罰編碼與全體 MBIN 上游的系統性回饋結構仍未知。在成蟲端，Ichinose 2015（[[s-ichinose-2015-reward-recurrent-circuit]]）、Cohn 2015（[[s-cohn-2015-coordinated-neuromodulation]]）、Felsenberg 2017/2018（[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]）已報導少數直接或功能性 MBON→DAN 回饋，但間接多層回饋的規模與比重尚未明朗。

### 二、方法

```mermaid
flowchart TD
    A["1. 幼蟲單型 MBIN split-GAL4<br/>CsChrimson 三回合單氣味光遺傳制約（三齡）"] --> B["2. 體感懲罰路徑（Ch/MD IV/Basin）<br/>光遺傳制約 ＋ 離體雙光子 GCaMP6f 鈣成像"]
    B --> C["3. 一齡幼蟲全 CNS 電顯體積（3.8×3.8×50 nm）<br/>CATMAID 重建全部 MBIN 上游 213 對（強連結 102 對）"]
    C --> D["4. 免疫染色定傳遞物質（ChAT/GABA/DVGlut）<br/>＋ 離體全細胞電流鉗記錄 DAN-i1（MBON-i1/m1 光活化）"]
    D --> E["5. 單型 FBN/FB2N split-GAL4<br/>光遺傳學習（FB2N-19, FAN-7, FB2N-18/11）"]
    E --> F["6. 連結體約束循環網路模型（PyTorch RMSprop）<br/>70 KC ＋ 反赫布可塑性，四項任務消融測試（n=20）"]
```

- **遺傳品系與對照**：於 Janelia 以雙位點（`attP40` AD、`attP2` DBD）建立專一 [[e-split-gal4]] 品系靶向單型或少數 MBIN 與回饋神經元，對照組為空白 `y w;;attP2`（單 GAL4）或 `y w;attP40;attP2`（split-GAL4）雜交效應器。效應器含 `20xUAS-CsChrimson-mVenus`（BDSC 55134，[[e-cschrimson]]）與 `20xUAS-IVS-GCaMP6f`（[[e-gcamp]]）。
- **幼蟲光遺傳聯想學習（三齡幼蟲）**：暗處 25 °C 飼養於含 1:200 全反式視黃醛培養基；每批兩組各 30 隻三齡幼蟲（盲測），於 4% 瓊脂糖平皿進行 3 回合單氣味訓練（乙酸乙酯 $10^{-4}$ 水稀釋 12 µl；紅光 629 nm、350 µW/cm²，`ppk-1.9-GAL4` 降為 35 µW/cm²）。配對組 3 分鐘氣味＋紅光與 3 分鐘無氣味暗處交替 3 次；非配對組氣味（暗）與紅光（無氣味）分離；訓練後立即於單側氣味測 3 分鐘。偏好指數 $\text{PI} = (N_{\text{odor}} - N_{\text{no-odor}}) / N_{\text{total}}$（分母含中央 1 cm 區），學習表現分數 $\text{LPS} = (\text{PI}_{\text{paired}} - \text{PI}_{\text{unpaired}}) / 2$（正值表食慾記憶、負值表嫌惡記憶）。組間比較採雙尾 Mann-Whitney U 檢定搭配 Holm-Bonferroni 校正。
- **離體功能性鈣成像**：剝離三齡幼蟲中樞神經系統（冷緩衝液，2 mM Ca²⁺、4 mM Mg²⁺），以 617 nm LED 刺激機械感覺（`iav-LexA`）、痛覺 MD IV（`ppk-1kb-hs43-lexA`）或 Basin（`GMR72F11-LexA`）神經元（1 s 或 15 s、20 ms on / 5 ms off；最高強度 4.6 mW/mm²，間隔 30 s 重複 3 次），雙光子 925 nm 成像（Bruker 60× 1.1 NA，5.15 fps）。為避免 `MB143B`（DAN-d1）與 `attP40` 效應器間的跨位點反式活化（transvection），改採雙光子 1040 nm 空間光調變器（SLM）全像刺激 MD IV（1–1.5 mW/mm²，2 ms on / 18 ms off，50 循環），並以等距偏離目標刺激相減校正（25× 1.1 NA，約 5 fps）；另以 **100 mM mecamylamine**（原文如此，疑為 100 µM 筆誤，見問題與限制）檢測反式活化。統計採配對 Wilcoxon 檢定比較刺激前 1 秒最大值＋1 SD 與刺激中 1 秒／自刺激開始起算 1–3 秒（即刺激結束後 0–2 秒）最大值。
- **電顯連結體重建**：沿用單一 6 小時雌性 `[iso] Canton S G1 × w1118 [iso] 5905` 一齡幼蟲全 CNS 連續切片 TEM 體積（體素 3.8 × 3.8 × 50 nm，[[e-larval-l1-connectome]]），以 [[e-catmaid]] 依四項成熟突觸判準重建全部 MBIN 上游神經元。可靠連結定義為左右同源神經元各自 ≥ 3 個突觸且雙側總和 ≥ 10 個突觸（單突觸偽陽率估計 0.0167，左右對稱 426 顆突觸前神經元中，佔突觸後輸入 ≥ 2% 者 99% 在對側保守、≥ 3% 者 100% 保守）。
- **免疫染色與全細胞膜片鉗**：抗體為抗 GABA（1:100）、抗 ChAT（ChAT4B1，1:50）、抗 DVGlut（1:1000）。全細胞電流鉗記錄於離體三齡幼蟲腦＋VNC（Baines 外液 pH 7.15、310–320 mOsm；內液含 140 mM 葡萄糖酸鉀與 0.5% biocytin，pH 7.4、280 mOsm，電極阻值 10–15 MΩ，20 kHz 取樣、6 kHz 濾波），以 `SS01726`（MBON-i1）或 `SS02163`（MBON-m1）驅動 `CsChrimson`（617 nm LED）並以 `58E02-LexA > GCaMP6f` 定位內側葉 DAN，事後染色確認記錄細胞為 DAN-i1。
- **連結體約束循環網路模型**：70 顆 KC（編碼比例 $f = 0.1$，全連接至 MBON），MBON、DAN 與回饋神經元間連結由 EM 可靠連結初始化（輸入 $\ell_2$ 範數歸一化為 1.5），已知抑制性傳遞物質權重固定為負、興奮性固定為正。KC→MBON 權重依低通濾波之反赫布時序可塑性公式（式 2、式 3）即時演化，其餘權重與偏置以 PyTorch RMSprop（1,500 epochs，每批 30 試次，Δt = 0.5，加 DAN 超過 0.1 基線之正則化懲罰）針對一階制約、消退、二階制約與情境依賴制約四項任務最佳化（每種消融條件獨立最佳化 $n = 20$ 個網路，雙尾 Mann-Whitney U 檢定比較誤差）。

### 三、結果

#### 3.1 幼蟲個別調節神經元的價性分群與懲罰組合編碼（圖 1）

以單型或少數細胞 split-GAL4 配 `CsChrimson` 進行三回合單氣味訓練（圖 1a–c），確立幼蟲蕈狀體至少分成三類功能區室：
- **嫌惡記憶區室（垂直葉與側附肢）**：活化 `DAN-f1`（中垂直葉 IVL：`MB145B`、`SS02180`、`MB065B`〔註：亦標 `DAN-c1`〕）、`DAN-g1`（下垂直葉 LVL：`SS01716`）、`DAN-d1`（側附肢 LA：`MB143B`、`MB328B`），或同時活化 `DAN-f1 + DAN-g1`（[[e-mb054b]]），皆誘發顯著負向嫌惡記憶；且 `MB054B` 共同活化顯著強於單獨活化 `DAN-f1`（`SS02180`）或單獨活化 `DAN-g1`（`SS01716`）（圖 1c）。
- **食慾記憶區室（內側葉）**：以 `SS01948` 共同活化內側葉 `DAN-h1 + i1 + k1`（有時含 `j1`）誘發強烈正向食慾記憶（均值約 +0.6）。
- **未誘發短期記憶者**：`DAN-c1`（下柄部 LP，`SS02160`）以及非多巴胺調節神經元 `OAN-a1`（萼，`SS24765`）、`OAN-e1`（上垂直葉 UVL，`SS01958`）、`MBIN-e2`（`SS01702`〔註：亦標 `DAN-c1`〕）、`OAN-g1`（`SS04268`）均未建立顯著短期記憶。

體感懲罰路徑（圖 1d–e）中，光活化痛覺 MD IV（`ppk1.9-GAL4`）、多模態 Basin（`GMR72F11-GAL4`）與上行 A00c（`GMR71A10` 搭 `ppk-GAL80; repo-GAL80`，或專一 `SS00883`）皆誘發顯著嫌惡記憶。離體鈣成像（圖 1f）顯示三型嫌惡 DAN 對機械感覺（`iav-LexA`）、痛覺（`ppk1.9-LexA`）與 Basin（`72F11-LexA`）皆具顯著但互異的調諧組合（每型至少對兩種懲罰顯著反應、每種懲罰至少活化兩型 DAN）：`DAN-f1` 對機械感覺與痛覺顯著反應、`DAN-g1` 對三者皆顯著反應、`DAN-d1` 對痛覺與 Basin 顯著反應；而未能誘導嫌惡記憶的 `OAN-e1`、`MBIN-e2` 與獎賞型 `DAN-i1` 均無顯著反應。

![Figure 1：幼蟲個別調節神經元誘發嫌惡／食慾記憶與體感懲罰組合編碼](../../assets/eschbach2020-fig1.jpg)

<small>圖片出處：Eschbach, Fushiki, Winding et al. *Nat Neurosci* 23(4): 544–555 (2020)，Figure 1。© 2020 Springer Nature 教學引用（Europe PMC 作者稿）；全文見 [PMC7145459](https://pmc.ncbi.nlm.nih.gov/articles/PMC7145459/)。</small>

> **原圖說（Figure 1）：** Individual vertical lobe DANs can induce aversive memory and represent different kinds of punishments in *Drosophila* larva. (a) Schematic diagram of the larval MB compartments with an example KC, all MBONs and modulatory neurons. (b) Schematic diagram of the one-odor associative memory optogenetic training protocol. Individual performance score is the difference between odor preferences of larvae after 'paired' or 'unpaired' protocol. (c) Scores obtained with SplitGAL4-driven optogenetic activation of modulatory neurons in the training protocol shown in (b): Activating DANs of vertical (red) and medial (blue) lobe compartments induces aversive and appetitive memory, respectively. N=21,11,12,16,18,14,12,14,12,16,12,14,12,12 (see Supplementary SourceData_Figure1 for more details). Mean and standard deviations shown. *, **, ***, P<0.05, 0.01, 0.001, two-sided Mann-Whitney U test with Holm-Bonferroni correction in all legends unless otherwise stated. (d) Different somatosensory neurons induce distinct innate escape responses. (e) Optogenetic activation of nociceptive neurons, Basins, or the Basin-target A00c induces aversive memory when paired with odor. (See Extended Data 2). N=25,33,52,21,14. Scores (computed as in b) are compared to the control group. (f) "Aversive DANs" respond to optogenetic activation of somatosensory neurons with specific tuning. Plots show calcium transients in selected modulatory neurons evoked by mechanosensory, nociceptive and Basin neurons activation. thin lines: averaged responses for one brain (3 repeats); thick lines: median across all animals. Black plots: median peak δF/F0 of individual curves in different time windows: 1 sec before, 1 sec during, and 2 sec following the stimulation. Error bars show the 25th and 75th percentile of peak δF/F0.

**圖說中譯：** 圖 1：果蠅幼蟲個別垂直葉 DAN 可誘發嫌惡記憶並表徵不同種類的懲罰。(a) 幼蟲蕈狀體區室示意圖，含一顆範例 KC、所有 MBON 與調節神經元。(b) 單氣味聯想記憶光遺傳訓練流程示意圖；個體表現分數為「配對」與「非配對」組氣味偏好之差（註：方法節明載公式再除以 2）。(c) 以 Split-GAL4 光遺傳活化調節神經元所得分數：活化垂直葉（紅）與內側葉（藍）區室 DAN 分別誘發嫌惡與食慾記憶。N 依序為 21、11、12、16、18、14、12、14、12、16、12、14、12、12。標示均值與標準差，雙尾 Mann-Whitney U 檢定搭 Holm-Bonferroni 校正。(d) 不同體感神經元誘發不同天生逃逸反應。(e) 光活化痛覺神經元、Basins 或其下游 A00c 配氣味誘發嫌惡記憶。N = 25、33、52、21、14。(f) 「嫌惡 DAN」對光活化機械感覺、痛覺與 Basin 神經元具特異調諧；細線為單腦平均（3 次重複），粗線為動物間中位數，黑圖為刺激前 1 秒、刺激中 1 秒與刺激後 2 秒之峰值 δF/F0 中位數與四分位距。

**解讀：**
1. **與 [[s-toshima-2026-individual-dan-multifunction]] 的直接對照（效應器與配對／非配對拆解）**：本圖 c 用 `CsChrimson` 單獨活化 `DAN-f1`（`SS02180`）或 `DAN-g1`（`SS01716`）在黑暗測試即可得到顯著負向學習分數（約 −0.20 至 −0.16），而 [[s-toshima-2026-individual-dan-multifunction]] 改用 [[e-chr2-xxl]] 時單顆僅在亮光測驗表現。不過依本機作者稿收錄的 Extended Data Fig. 2 圖說（正文未附圖檔），其實在本篇 `CsChrimson` 下，單獨 `DAN-f1`（以及 `MD IV`、`FB2N-19`）的負向分數同樣只來自**非配對組顯著上升**，唯獨 `MB054B` 共活化才同時壓低配對組並拉高非配對組（與 Toshima 2026 的拆解結果高度一致；另 `MD IV` 與 `FB2N-19` 須在測試時持續光活化才完全表現）。本圖亦顯示 `MB054B`（均值約 −0.48）顯著深於單獨 `SS02180`（`DAN-f1`）與 `SS01716`（`DAN-g1`）（圖上 `*` 括號）。
2. **圖 1e 缺一個 N 值**：圖 1e 橫軸共有 6 條品系（`empty GAL4`、`ppk1.9-GAL4`、`GMR72F11-GAL4`、`GMR71A10-GAL4; ppk-GAL80; repo-GAL80`、`empty SplitGAL4`、`SS00883`），但圖說只印出 **5 個 N 值**（`N=25,33,52,21,14`），漏列一組樣本數（單篇自身不一致）。
3. **圖 1b 圖說漏寫除以 2**：圖 1b 圖說僅稱「difference between odor preferences」，方法節第 14–15 頁則明寫 `LPS = [PI(paired) - PI(unpaired)] / 2`。
4. **圖 1f 跨組樣本數落差大且未盲測**：`DAN-d1` 搭 `ppk1.9-LexA` 因改用 SLM 克服反式活化，樣本數僅 `N = 6`（相較 `MBIN-e2` 的 `N = 30`）；且方法節明言鈣成像資料收集與分析未盲測。

#### 3.2 全部調節神經元上游的 102 對強連結輸入與多層回饋架構（圖 2）

在一齡幼蟲全 CNS 電顯體積中，團隊共重建所有 MBIN 上游 **213 對**左右同源神經元與 **5 顆**不成對神經元，其中 **102 對**符合強且可靠連結標準（圖 2a–c、e）。這 102 對分成三類：
- **40 對一階回饋神經元（FBN）**：直接收 MBON 可靠輸入（平均佔其總突觸輸入 12%，含其他 FBN 共佔 26%）。
- **21 對二階回饋神經元（FB2N）**：不直接收 MBON、但收 FBN 可靠輸入（平均佔其總輸入 17%，含其他 FB2N 共佔 28%）。兩類回饋合計 **61/102 對（59.8%）**。
- **41 對前饋神經元（FFN）**：未收可靠 MBON 或 FBN 輸入。

從圖 2d 逐細胞樹突輸入比例表可見，多數垂直葉與部分內側葉多巴胺神經元（如 `DAN-f1` 左/右 82%/89%、`DAN-g1` 80%/72%、`DAN-d1` 左/右 50%/48%、`DAN-k1` 66%/68%）約一半或超過一半的總樹突輸入來自 MBON＋FBN＋FB2N 回饋路徑（回饋／前饋比值多大於 1，最高達 `MBIN-l1 L` 的 46 與 `DAN-f1 R` 的 19，`DAN-f1 L` 與 `MBIN-l1 R` 均為 9）；相對地，萼與柄部調節神經元（`OAN-a1/a2` 15%/17%、`MBIN-b1/b2` 1%–7%、`DAN-c1` 23%/34%）則以弱連結或 FFN 輸入為主。此外，體感懲罰路徑（痛覺 MD IV、Basin、機械感覺 Ch）在 2–4 步內經上游前調節神經元連至垂直葉與側附肢調節神經元（圖 2f：正文稱 3 對 FFN ＋ 3 對 FB2N 共 6 顆，但圖 2f 實際繪出 4 顆 FFN〔`FFN-28`、`FFN-20`、`FFN-23`、`FFN-29`〕與 3 顆 FB2N〔`FB2N-12`、`FB2N-19`、`FB2N-15`〕共 7 顆），證明外界 US 與記憶回饋在「調節神經元本身」及「上游 FB2N」兩個層次匯聚。

![Figure 2：全體調節神經元上游 102 對強連結神經元之電顯重建與回饋比例](../../assets/eschbach2020-fig2.jpg)

<small>圖片出處：Eschbach, Fushiki, Winding et al. *Nat Neurosci* 23(4): 544–555 (2020)，Figure 2。© 2020 Springer Nature 教學引用（Europe PMC 作者稿）；全文見 [PMC7145459](https://pmc.ncbi.nlm.nih.gov/articles/PMC7145459/)。</small>

> **原圖說（Figure 2）：** Comprehensive EM reconstruction of pre-modulatory neurons reveals a multilayered recurrent architecture for regulating learning. (a) Projections of EM reconstructions of 102 neuron pairs found to be strongly connected to modulatory neurons. The majority (61) relays inputs from MBONs: 40 FBNs pairs (light blue); and 21 FB2Ns (yellow). The remaining 41 are classified as FFNs (light green). (b) Connectivity matrix showing normalized synaptic input (in %) each homologous pair of postsynaptic (columns) neurons receives from each pair of presynaptic (rows) neurons. (c) Schematic wiring diagram of the Extended MB circuit. (d) Fraction of total dendritic input each modulatory neuron receives from different neuron types. Most DANs receive more than half of their input from MBON feedback pathways, whereas most OANs receive most input from weakly connected partners. Some DANs extend dendritic arbors to the KCs which accounts for KCs dendritic input; KCs axonic inputs are described elsewhere (Eichler et al. 2017). Red and blue, aversive and appetitive memory compartments, respectively, in all legends. Bottom: Percent of inputs onto modulatory neurons from (I.) MBON, FBN, and FB2N, (II.) FFNs, and their ratio. This ratio is greater than 1 in most cases. (e) Connectivity matrix showing normalized synaptic input (expressed as % input) each modulatory neuron (columns) receives from each pre-modulatory neuron (rows). Pre-modulatory neurons synapse onto a single or a few functionally related modulatory neuron(s) (See also Extended Data 3). (f) US pathways converge with feedback pathways at modulatory neurons and at FB2Ns. Diagram shows the shortest identified US pathways from somatosensory neurons to vertical lobe modulatory neurons. Thickness of the arrow represents fraction of input.

**圖說中譯：** 圖 2：前調節神經元的全面電顯重建揭示調控學習的多層循環架構。(a) 與調節神經元強連結的 102 對神經元電顯投射：多數（61 對）中繼 MBON 輸入，含 40 對 FBN（淺藍）與 21 對 FB2N（黃），其餘 41 對歸類為 FFN（淺綠）。(b) 連結矩陣顯示每對突觸後神經元（欄）接收自每對突觸前神經元（列）的歸一化突觸輸入（%）。(c) 延伸蕈狀體迴路示意圖。(d) 每顆調節神經元接收自不同類型神經元的總樹突輸入比例；多數 DAN 超過半數輸入來自 MBON 回饋路徑，多數 OAN 則主要來自弱連結夥伴。下方附 (I.) MBON/FBN/FB2N、(II.) FFN 輸入百分比及其比值。(e) 每顆調節神經元（欄）接收自每對前調節神經元（列）的歸一化突觸輸入矩陣。(f) US 路徑與回饋路徑在調節神經元與 FB2N 匯聚；顯示自體感神經元至垂直葉調節神經元的最短路徑。

**解讀：**
1. **「多數超過 50%」的實際分子分母**：逐欄實數圖 2d 下方列出的全部 **30 顆**調節神經元（`OAN-a1/a2` 各 1 欄，其餘 14 型各分 L/R 共 28 欄），回饋輸入嚴格 > 50% 者共 **14/30 顆**（46.7%），含恰為 50% 的 `DAN-d1 L` 則為 **15/30（50.0%）**；若只算標為 DAN 的 7 對 **14 顆**（圖 2d 不含 `DAN-h1`），嚴格 > 50% 者僅 **6/14 顆**（42.9%，為 `DAN-f1`、`DAN-g1`、`DAN-k1` 之 L/R），含 `DAN-d1 L`（50%）為 **7/14（50.0%）**，而 `DAN-c1`（23%/34%）、`DAN-d1 R`（48%）、`DAN-i1`（36%/38%）、`DAN-j1`（34%/29%）均低於 50%。也就是說，超過 50% 確為垂直葉嫌惡 DAN 與 `DAN-k1`、UVL 調節神經元的顯著特徵，但對全部 DAN 整體而言僅約半數。
2. **「弱連結夥伴」仍佔可觀比例**：在 `OAN-a1/a2`、`MBIN-b1/b2` 與 `OAN-g1` 身上，未被納入 102 對主分析的弱連結輸入（灰色區）佔總樹突輸入約 40%–65%，作者雖自陳這些弱夥伴聯手也可能影響活性，但模型與主分析均未納入。
3. **圖 2f 的文字與圖說小落差**：圖 2f 圖說僅稱「to vertical lobe modulatory neurons」，但圖面最下方包含 `DAN-d1`（位於側附肢 LA，非垂直葉；正文第 6 頁則正確寫作「vertical lobe and lateral appendix」）。

#### 3.3 一階回饋整合對立區室且同區室抑制、跨區室興奮／去抑制（圖 3）

40 對 FBN 中，7 對純粹提供同區室回饋，13 對純粹跨區室回饋，17 對整合功能不同區室的 MBON 輸入——其中至少 13/17 對同時收 GABA／麩胺酸（抑制性）與乙醯膽鹼（興奮性）MBON 輸入（圖 3a、d）。團隊以免疫染色測定 8 對 FBN 的傳遞物質：4 對膽鹼性（興奮）、3 對 GABA 性（抑制）、1 對麩胺酸性（推定抑制）。在 MBON 與 FBN 傳遞物質皆已知的組合中（圖 3b、e）：
- **4/4 條純同區室一階回饋**皆推定為**抑制性**（抑制性 MBON → 興奮性 FBN → DAN）；
- **8/11 條跨區室一階回饋**推定為**興奮性**（雙重抑制的去抑制，或興奮性 MBON → 興奮性 FBN）。
因此，單顆 DAN（如 `DAN-g1`、`DAN-i1`）會同時收到自己區室的抑制性回饋與相反價性區室的興奮性／去抑制回饋（圖 3e）。

![Figure 3：調節神經元透過 FBN 接收來自不同功能區室 MBON 的匯聚一階回饋](../../assets/eschbach2020-fig3.jpg)

<small>圖片出處：Eschbach, Fushiki, Winding et al. *Nat Neurosci* 23(4): 544–555 (2020)，Figure 3。© 2020 Springer Nature 教學引用（Europe PMC 作者稿）；全文見 [PMC7145459](https://pmc.ncbi.nlm.nih.gov/articles/PMC7145459/)。</small>

> **原圖說（Figure 3）：** Modulatory neurons receive convergent one-step feedback from multiple MBONs from functionally distinct compartments. (a) Diagram representing the connectivity of 7 example pairs of homologous FBNs. Boxes indicate separate MB compartments, with presynaptic MBON(s) on the left side, and postsynaptic modulatory neuron(s) on the right. When known (Extended Data 9 and Eichler et al. 2017), the neurotransmitter profiles of the MBONs and FBNs are indicated by the type of arrow. See Extended Data 5 for diagrams of each of the 40 FBNs. (b) Connectivity matrix shows the one-step feedback connections between MBONs and modulatory neurons via FBNs, obtained by multiplying the MBON→FBN, and FBN→modulatory neuron normalized connectivity matrices. Connectivity indexes are the square roots of the matrix products. Colored circles indicate putative signs of connections if neurotransmitters of both MBONs and FBN(s) are known. Red and blue color shades, aversive and appetitive compartments, respectively. Pure within-compartment connections (excluding multi-compartment MBONs) are boxed in bold. The four pure within-compartment connections with known neurotransmitters are potentially inhibitory, in contrast to cross-compartment connections. (c) Connectivity indexes from (b) pooled per compartment. (d-e) Summary diagram of commonly observed convergence motifs. (d) Many FBNs (at least 13) receive convergent inputs of opposite sign (i.e. excitatory and inhibitory) from functionally distinct compartments. (e) DANs (e.g. DAN-g1 and DAN-i1) receive convergent inputs of opposite sign from functionally distinct compartments, via distinct one-step FBN pathways.

**圖說中譯：** 圖 3：調節神經元接收來自不同功能區室多顆 MBON 的匯聚一階回饋。(a) 7 對範例同源 FBN 的連結示意圖（左為突觸前 MBON、右為突觸後調節神經元）。(b) 經 FBN 連結之 MBON→調節神經元一階回饋矩陣（矩陣乘積開平方根為連結指數）；色圓標示雙方傳遞物質皆已知時之推定正負號；粗框為純同區室連結，已知傳遞物質之 4 條皆推定為抑制性。(c) 依區室匯總之連結指數。(d–e) 常見匯聚模體總結：(d) 至少 13 對 FBN 收相反符號輸入；(e) DAN（如 DAN-g1、DAN-i1）透過不同一階 FBN 收相反符號輸入。

**解讀：**
1. **推定符號的樣本覆蓋率低**：全矩陣涵蓋 40 對 FBN 與上百組 MBON→FBN→MBIN 路徑，但雙方傳遞物質皆測定的僅 15 條（4 條同區室＋11 條跨區室），且麩胺酸均預設為抑制性（依 GluClα 推測，未於這批突觸實測）。
2. **純同區室與純跨區室合計僅 20/40 對**：正文指出 40 對 FBN 中 7 對純同區室、13 對純跨區室，其餘 20 對兼跨同／異區室；而「17 對整合不同功能區室」與「13 對純跨區室」有所重疊（如圖 3d 範例 `FAN-8`、`FAN-9` 即屬純跨區室），顯示混合與跨區室整合才是主體。

#### 3.4 離體全細胞電生理驗證 DAN-i1 接收同區室抑制與跨區室去抑制（圖 4）

在離體三齡幼蟲腦＋VNC 製備中，於 `DAN-i1` 進行全細胞電流鉗記錄並光活化上游 MBON（兩條路徑均無直接 MBON→DAN-i1 突觸）：
- **活化同區室麩胺酸性 `MBON-i1`**（`SS01726`，9 隻動物共 180 試次）：3/9 隻在刺激開始出現長潛伏期抑制（正文 55 ± 17 ms，圖說 55.3 ± 17.3 ms，推定經膽鹼性 `FBN-7`）；5/9 隻僅在刺激結束出現更長潛伏期抑制（正文 95 ± 44 ms，圖說 95.3 ± 43.5 ms，作者推測經二階回饋）；1/9 隻無明顯抑制（圖 4c–d）。
- **活化相反價性區室 GABA 性 `MBON-m1`**（`SS02163`，3 隻動物共 30 試次）：3/3 隻皆在刺激開始出現長潛伏期興奮反應（**正文寫 47 ± 9 ms，圖 4f 圖說寫 51.3 ± 7.7 ms**，推定經 GABA 性 `FBN-23` 去抑制，圖 4e–g）。

![Figure 4：離體全細胞電生理驗證 DAN-i1 接收同區室抑制與跨區室去抑制回饋](../../assets/eschbach2020-fig4.jpg)

<small>圖片出處：Eschbach, Fushiki, Winding et al. *Nat Neurosci* 23(4): 544–555 (2020)，Figure 4。© 2020 Springer Nature 教學引用（Europe PMC 作者稿）；全文見 [PMC7145459](https://pmc.ncbi.nlm.nih.gov/articles/PMC7145459/)。</small>

> **原圖說（Figure 4）：** Functional inhibitory and excitatory feedbacks from compartments of opposite valence converge onto a DAN. (a) Schematic diagram showing potentially inhibitory within-compartment and disinhibitory cross-compartment feedbacks converging onto a DAN. These two predicted connections are tested separately (b-d and e-g). (b) The cholinergic FBN-7 downstream of the glutamatergic MBON-i1 could mediate inhibitory one-step within-compartment feedback onto DAN-i1. (c) Whole-cell patch-clamp recording of DAN-i1 reveals inhibitory within-compartment feedback connection from MBON-i1 (purple bar). Action potentials from 180 traces from 9 animals are shown as raster plots. Dashes on the left separate distinct animals. We observed long-latency inhibitory responses in DAN-i1 at the onset (top 3/9 animals, 55.3 ± 17.3 ms, mean ± std) or offset (next 5/9 animals, 95.3 ± 43.5 ms) of MBON-i1 activation (purple bar). (d) Example trace from (c) (more in Supplementary Fig. 3a). (e) The GABAergic FBN-23 downstream of the GABAergic MBON-m1 could mediate disinhibitory cross-compartment one-step feedback onto DAN-i1. (f) Whole-cell patch-clamp recording of DAN-i1 reveals a functionally excitatory cross-compartment connection from MBON-m1. Action potentials from 30 traces from 3 animals are shown as raster plots. We observed a long-latency excitatory response in DAN-i1 at the onset of MBON-m1 activation (purple bar, 3/3 animals, 51.3 ± 7.7 ms). (g) Example trace from (f) (more in Supplementary Fig. 3d).

**圖說中譯：** 圖 4：來自相反價性區室的功能性抑制與興奮回饋匯聚於同一顆 DAN。(a) 示意圖：同區室抑制與跨區室去抑制匯聚於 DAN，分別於 (b–d) 與 (e–g) 驗證。(b) 麩胺酸性 MBON-i1 下游的膽鹼性 FBN-7 可介導對 DAN-i1 的同區室抑制。(c) DAN-i1 全細胞膜片鉗顯示活化 MBON-i1（紫條）引發長潛伏期抑制（9 隻動物 180 條跡線：前 3/9 隻於開始時抑制 55.3 ± 17.3 ms，次 5/9 隻於結束時抑制 95.3 ± 43.5 ms）。(d) 範例膜電位跡線。(e) GABA 性 MBON-m1 下游的 GABA 性 FBN-23 可介導跨區室去抑制。(f) 活化 MBON-m1 在 3/3 隻動物（30 條跡線）於開始時引發長潛伏期興奮（51.3 ± 7.7 ms）。(g) 範例跡線。

**解讀：**
1. **正文與圖說數值不一致**：`MBON-m1 → DAN-i1` 潛伏期正文第 7 頁寫 `47 ms ± 9`，圖 4f 圖說卻寫 `51.3 ± 7.7 ms`（兩組數字不同，已登記單篇自身不一致）。
2. **樣本數極小且異質性高**：跨區室去抑制僅測了 3 隻動物（每隻 10 試次），同區室起始抑制僅 3/9 隻出現（多數 5/9 隻只在刺激結束後抑制），且並未在電生理中阻斷 `FBN-7` 或 `FBN-23` 來直接證明是由該單一中間神經元介導（故圖面與正文謹慎標為 *Possible pathway*）。

#### 3.5 二階回饋使幾乎全體 MBON 連向全體調節神經元（圖 5）

納入經由 `FBN → FB2N` 與 `FBN → FBN` 的二階路徑後，連結矩陣（圖 5e，採三層歸一化突觸乘積開立方根）覆蓋多數 MBON 對多數調節神經元的組合（但 CA 與 IP 的 4 欄 `OAN-a1/a2`、`MBIN-b1/b2` 與 `MBON-f1` 列仍空白）。7 對已測傳遞物質的二階回饋神經元包含 3 對膽鹼性、2 對 GABA 性與 2 對麩胺酸性（圖 5b、d）。

![Figure 5：二階回饋路徑大幅擴展跨區室連結](../../assets/eschbach2020-fig5.jpg)

<small>圖片出處：Eschbach, Fushiki, Winding et al. *Nat Neurosci* 23(4): 544–555 (2020)，Figure 5。© 2020 Springer Nature 教學引用（Europe PMC 作者稿）；全文見 [PMC7145459](https://pmc.ncbi.nlm.nih.gov/articles/PMC7145459/)。</small>

> **原圖說（Figure 5）：** Two-step feedback from most MBONs to most modulatory neurons further increases inter-compartment connectivity. (a) Schematic diagram of a two-step feedback motif involving an FBN (blue) and an inhibitory FB2N (yellow). The FBN provides one-step feedback to some compartments and two-step feedback to others via the FB2N. Arrowheads denote the type of synaptic connection in a-d. (b) Two example two-step within-compartment feedback motifs involving FB2Ns with identified neurotransmitters. (c) Schematic diagram of a two-step feedback motif involving two FBNs (blue) rather than an FBN and an FB2N. (d) Five example two-step within-compartment feedback motifs involving FBNs with identified neurotransmitters illustrate the diversity of two-step feedback connections. (e) Most modulatory neurons receive two-step feedback from most MBONs. Connectivity matrix shows connections between MBONs and modulatory neurons via two-step feedback pathways, obtained by multiplying the MBON→FBN, FBN→FB2N/FBN and FB2N/FBN→modulatory neuron connectivity matrices. The connectivity indexes are the cubic root of the resulting matrix products.

**圖說中譯：** 圖 5：多數 MBON 到多數調節神經元的二階回饋進一步提高跨區室連結性。(a) 由 FBN（藍）與抑制性 FB2N（黃）組成的二階回饋模體。(b) 兩個已知傳遞物質之 FB2N 同區室二階回饋範例。(c) 由兩層 FBN 組成的二階回饋模體。(d) 五個已知傳遞物質之雙 FBN 同區室二階回饋範例。(e) 二階回饋連結矩陣（三段矩陣乘積之立方根）。

**解讀：**
1. **立方根指標會放大微弱多步路徑**：將三段小數比例相乘後開立方根，屬於幾何平均，可使三段皆為 0.05 的路徑顯示為 0.05（而非實際突觸傳遞衰減後的 0.000125）；在未做電生理驗證前，圖 5e 應讀作「解剖可達性矩陣」而非實測功能增益。

#### 3.6 光遺傳活化單型回饋神經元足以驅動聯想記憶（圖 6）

團隊針對三組投影至嫌惡垂直葉／側附肢 DAN 的回饋神經元建立 split-GAL4 進行光遺傳制約（圖 6a–c）：
- 興奮性膽鹼性 `FB2N-19`（`SS02401`，連至 `DAN-f1`、`MBIN-e2`）：光活化誘發顯著**嫌惡記憶**（N = 13、20），與直接活化 `DAN-f1` 同方向。
- 抑制性 GABA 性 `FAN-7`（`SS02108`，連至 `DAN-d1`；該品系同時標到 `MB2ON-86`，另以專標 `MB2ON-86` 的 `SS04330` 排除）：光活化誘發顯著**食慾記憶**（N = 52、27、11），與 `DAN-d1` 方向相反。
- 麩胺酸性 `FB2N-18`（搭 `MB2IN-207` 的 `SS02181`，或搭 `FB2N-11` 的 `SS01778`，主要連至 `DAN-f1`）：光活化皆誘發顯著**食慾記憶**（N = 18、18、31），與 `DAN-f1` 方向相反，支持麩胺酸在此處具抑制功能。

![Figure 6：光遺傳活化單型回饋神經元足以驅動嫌惡或食慾聯想記憶](../../assets/eschbach2020-fig6.jpg)

<small>圖片出處：Eschbach, Fushiki, Winding et al. *Nat Neurosci* 23(4): 544–555 (2020)，Figure 6。© 2020 Springer Nature 教學引用（Europe PMC 作者稿）；全文見 [PMC7145459](https://pmc.ncbi.nlm.nih.gov/articles/PMC7145459/)。</small>

> **原圖說（Figure 6）：** Feedback neurons can drive associative memory formation. (a-c) We generated Split-GAL4 lines to target CsChrimson expression almost exclusively to single FBNs or FB2Ns that innervate vertical lobe DANs (See Extended Data 10). We optogenetically activated these neurons instead of a US in our associative memory paradigm (as in Fig. 1b-c). Horizontal lines, means and standard deviations. Statistics are as in Fig. 1c. (a) Activation of the excitatory FB2N-19 in the training paradigm induces aversive memory, same as the activation of its postsynaptic DAN-f1 (Fig. 1c). N=13,20. (b) Activation of FAN-7 induces appetitive memory, opposite to its postsynaptic DAN-d1 (Fig. 1c). The SS02108-Split-GAL4 line drives expression in two brain neurons: the GABAergic FAN-7 and MB2ON-86, and a few somatosensory interneurons in the nerve cord (unlikely to evoke an appetitive memory). We therefore used the SS04330-Split-GAL4 line that drives expression specifically in MB2ON-86 as an additional control and found this neuron did not induce memory formation. N=52,27,11. (c) Activation of FB2N-18 with or without FB2N-11 induces appetitive memory, opposite to activation of their presynaptic DANs (Fig. 1c). The SS01778-Split-GAL4 line drives expression in the glutamatergic FB2N-18 and FB2N-11, which have very similar morphology and connectivity (Supplementary Fig. 3, 4b-d, and Extended Data 10). Both connect most strongly to DAN-f1 and weakly to MBIN-e2 (and DAN-g1 for FB2N-18). The SS02181-Split-GAL4 line drives expression in FB2N-18 and in MB2IN-207, a weakly connected pre-modulatory neuron (unlikely to be able to significantly influence modulatory neuron activity). N=18,18,31.

**圖說中譯：** 圖 6：回饋神經元可驅動聯想記憶形成。(a–c) 以專一 Split-GAL4 活化單型 FBN 或 FB2N 取代 US 進行訓練。(a) 活化興奮性 FB2N-19 誘發嫌惡記憶，與其突觸後 DAN-f1 同向（N = 13、20）。(b) 活化 GABA 性 FAN-7（`SS02108`）誘發食慾記憶，與其突觸後 DAN-d1 反向；另以專標 `MB2ON-86` 的 `SS04330` 排除該脫靶細胞（N = 52、27、11）。(c) 活化麩胺酸性 FB2N-18（單獨搭 `MB2IN-207` 或搭 `FB2N-11`）誘發食慾記憶，與其「突觸前」DAN（原文筆誤，應為突觸後）反向（N = 18、18、31）。

**解讀：**
1. **圖 6c 原圖說筆誤**：印作 `their presynaptic DANs`，實應為 `postsynaptic DANs`（正文第 8 頁寫得正確：`their postsynaptic DANs`）。
2. **三條品系均非完全單細胞純淨**：`SS02108` 含 `MB2ON-86` 與神經索體感中間神經元（已測 `MB2ON-86` 陰性對照，但未單獨排除神經索細胞）；`SS02181` 含 `MB2IN-207`（未測單獨陰性對照，僅以弱連結推論無影響）。此外，此實驗證明回饋神經元對驅動記憶具有「充分性」，尚未測試自然學習（如消退或二階制約）中這些神經元的「必要性」。

#### 3.7 連結體約束模型顯示多層與跨區室回饋顯著提升複雜學習表現（圖 7）

在 20 組獨立最佳化的連結體約束模型中（圖 7a–b），相較完整對照網路（`Control`）：
- **移除全部回饋（`No FB`）**：四項任務誤差全數顯著暴增（一階 *P* < 10⁻⁶、消退 *P* < 10⁻⁷、二階 *P* < 10⁻⁷、情境依賴 *P* < 10⁻⁷，情境依賴誤差升至約 15 倍）。
- **只留直接 MBON→DAN、移除間接回饋（`No FB neurons`）**：四項任務仍全數顯著惡化（一階 *P* < 10⁻⁴、消退 *P* < 10⁻⁵、二階 *P* < 10⁻⁷、情境依賴 *P* < 10⁻⁷）。
- **僅移除二階回饋（`No 2-step`）**：顯著惡化二階制約（*P* < 0.05）與情境依賴制約（*P* < 10⁻⁷，誤差約 3 倍），但不顯著影響一階與消退。
- **僅移除跨區室間接回饋（`No cross`）**：特別重創二階制約（*P* < 10⁻⁶），且與 `No FB`（*P* < 10⁻⁷）、`No FB neurons`（*P* < 10⁻⁵）一樣顯著削弱條件化後 CS+/US 反應重疊度（`No cross` *P* < 0.01，圖面 d／圖說 e）。
- **僅移除同區室間接回饋（`No within`）**：四項任務誤差均顯著上升（一階 *P* < 10⁻³、消退 *P* < 10⁻⁴、二階 *P* < 0.01、情境依賴 *P* < 10⁻⁵）。

在適應性反應指數上（圖 7c），移除全部回饋使指數歸零（*P* < 10⁻⁷），移除間接回饋亦大幅壓低（*P* < 10⁻⁷），移除同區室回饋下降（*P* < 10⁻³），但移除二階回饋反而略升（*P* < 0.05）。最佳化網路的 DAN 展現四類反應（圖面 7e／圖說 7d）：純 US 反應（i）、習得與 US 同向之 CS+ 預測價值反應（ii）、受 US 抑制且於 US 省略時活化之正預測誤差樣反應（iii），以及受 US 興奮且於 US 省略時延長抑制之負預測誤差樣反應（iv）。

![Figure 7：連結體約束模型消融測試顯示多層與跨區室回饋對四項學習任務之貢獻](../../assets/eschbach2020-fig7.jpg)

<small>圖片出處：Eschbach, Fushiki, Winding et al. *Nat Neurosci* 23(4): 544–555 (2020)，Figure 7。© 2020 Springer Nature 教學引用（Europe PMC 作者稿）；全文見 [PMC7145459](https://pmc.ncbi.nlm.nih.gov/articles/PMC7145459/)。</small>

> **原圖說（Figure 7）：** Model reveals effects of feedback motifs on learning task performance. (a) Normalized error (mean-squared difference between decoded and target valence, normalized to error for control networks) after optimizing models to perform first-order conditioning, extinction, and second-order conditioning. Error shown for six cases: Control: full network; No FB: networks in which feedback onto modulatory neurons, including direct MBON connections, is removed; No FB neurons: indirect FBN/FB2N feedback is removed but direct MBON connections are intact; No 2-step: only FB2Ns and all FBN-to-FBN connections are removed; No cross: indirect cross-compartment connections are removed; No within: indirect within-compartment connections are removed. Performance of model networks was assessed by optimizing n=20 networks independently. Performance measures were compared across network types and significance assessed with a two-sided Mann-Whitney U test (a-d). p-values represent a comparison to control networks after conditioning. Box: lower and upper quartiles, line: median, whiskers: range of the data up to 1.5 interquartile range, points: outliers of the whiskers range (a-c). (b) Similar to a, but for networks optimized to perform a context-dependent conditioning task. (c) Adaptive response index for networks in a, defined as the magnitude of firing rate change to CS+ presentation before and after conditioning, averaged over modulatory neurons. Results are normalized by the index for control networks. (d) Example responses of DANs from networks in a to US alone (US), CS+ paired with US following training (CS+ w/ US), CS+ alone after training (CS+), and CS prior to training (CS). Row i: A DAN selective only to US. Row ii: A DAN selective to US that acquires a CS+ response after conditioning. Row iii, iv: DANs with "prediction-error" like responses. CS+ responses are opposite in sign to US responses. Row iii: A DAN inhibited by US and activated when US is omitted. Row iv: A DAN excited by US and inhibited when US is omitted. (e) CS+/US response overlap before and after conditioning. Overlap equals the dot product of the vectors of firing rate changes across the modulatory neuron population during CS+ and US presentations.

**圖說中譯：** 圖 7：模型揭示回饋模體對學習任務表現之效應。(a) 一階制約、消退與二階制約的歸一化誤差（6 種消融條件，各 n = 20 個獨立最佳化網路，雙尾 Mann-Whitney U 檢定對 Control 比較）。(b) 情境依賴制約的歸一化誤差。(c) 調節神經元適應性反應指數。(d) 範例 DAN 對單獨 US、訓練後 CS+ 配 US、訓練後單獨 CS+ 與訓練前 CS 的反應（註：作者稿圖面上此格誤印為 e）。(e) 條件化前後之 CS+/US 反應重疊度（註：作者稿圖面上此格誤印為 d）。

**解讀：**
1. **作者稿圖 7d 與 7e 分格字母完全互換**：頁面圖面上 `d` 為 `CS+/US response overlap`、`e` 為四列 DAN 跡線，與圖說與正文（第 9–10 頁）剛好相反（圖 7a 圖說寫 `two-sided Mann-Whitney U test (a-d)` 反倒與圖面編號一致，顯示作者稿整理時誤換了 d/e 標籤）；且圖面 `e` 第四欄標為 `CS-`，圖說卻稱 `CS prior to training (CS)`。
2. **圖 7c 中 `No 2-step` 反而顯著高於 Control（*P* < 0.05）**：移除二階回饋後調節神經元的 CS+ 反應變化幅度反而高於完整網路，正文未單獨討論此上升現象。
3. **模型自由參數與簡化假設**：網路假設全部 70 顆 KC 全連接至所有 MBON、且全部調節神經元套用同一套反赫布可塑性公式，並透過梯度下降調整未定傳遞物質的連線權重與偏置；因此模型證明的是「此拓樸在可塑性＋最佳化下具備較高計算能力」，不等於生物真實突觸權重已採此解。

### 四、討論

1. **從單一全域 RPE 轉向分散式區室教學訊號**：每顆調節神經元接收獨一無二的上游回饋組合，模型亦產生多樣化的適應性反應（純 US、預測價值、正／負預測誤差），挑戰經典強化學習「單一純量全域 RPE 廣播至全體 DAN」的簡化假設（與 [[s-jiang-2021-heterogeneous-dopamine-model]] 異質性多巴胺模型高度呼應）。
2. **雙層匯聚**：US 傳入與 MBON 回饋不只在調節神經元本身匯聚，也在二階回饋神經元（FB2N）匯聚，與哺乳動物 VTA 上游前多巴胺神經元各自編碼實際／預期獎賞或兩者兼備的發現具平行性。
3. **本篇與庫內既有二手引述的對帳**：
   - [[e-mb054b]] 原記 `MB054B`「每半腦驅動 1–3 顆」係二手轉引且稱「兩顆無一手依據」：本篇方法節第 13 頁明寫 `MB054B-Split-GAL4 ... was also used to co-activate DAN-g1 and DAN-f1`（Extended Data 1 未附，仍無法自本機 PDF 目視核對解剖圖）。
   - [[t-mbon-dan-feedback]] 與 [[s-eschbach-2021-learned-innate-valence-integration]] 對本篇「61 對多層回饋、跨區室整合與預測誤差模型」的引述與原文相符。

### 五、問題與限制

1. **發育階段錯位（一齡電顯 vs 三齡功能）**：連結體重建自單一隻 6 小時一齡幼蟲（N = 1），而所有行為、鈣成像與電生理實驗均在三齡幼蟲進行；發育期間突觸數與連線權重可能已有變化。
2. **補充資料與原始數據缺漏**：本機為 Europe PMC 作者稿，Extended Data Figs. 1–10 僅留圖說文字、缺圖檔（如品系表現圖與 40 對 FBN 完整圖），而 Supplementary Figs. 1–6、`SourceData_Figure1.xls` 與 `Supplementary_Software.zip` 則全數未取得。
3. **傳遞物質與電生理覆蓋率低**：102 對強連結神經元中僅 8 對 FBN 與 7 對二階回饋神經元測定傳遞物質；電生理僅記錄 DAN-i1 一型（跨區室去抑制 n = 3 隻），且未對 FBN-7／FBN-23 做阻斷驗證因果中介。
4. **回饋神經元僅證充分性、未證自然學習必要性**：圖 6 以光遺傳取代 US 證明 `FB2N-19`、`FAN-7`、`FB2N-18/11` 足以寫入記憶，但未在自然消退、二階制約或情境依賴學習中阻斷它們。
5. **（本庫稽核）單篇自身不一致 7 項**：(1) 圖 7d 與 7e 圖面與圖說／正文完全互換，且圖面 e 第四欄標 `CS-`、圖說稱訓練前 `CS`；(2) `MBON-m1 → DAN-i1` 潛伏期正文寫 `47 ± 9 ms`、圖 4f 圖說寫 `51.3 ± 7.7 ms`；(3) 圖 6c 圖說誤印 `presynaptic DANs`（應為 `postsynaptic`）；(4) 圖 1e 橫軸 6 組品系但圖說僅列 5 個 N 值；(5) 方法節第 14 頁印 `100 mM mecamylamine`（比標準 100 µM 高千倍，高度疑似單位筆誤）；(6) 正文第 8 頁重複印 `Fig. 5e, 5c, 5e`，且圖 1b 圖說漏寫公式除以 2；(7) 正文第 6 頁寫圖 2f 為 3 FFN + 3 FB2N 共 6 顆，圖 2f 圖面實繪 4 FFN（多出 `FFN-23`）+ 3 FB2N 共 7 顆。

### 六、未來

**論文自陳的方向：** 以專一遺傳工具在活體幼蟲中監測與操弄個別 FBN／FB2N，直接檢驗本篇連結體約束模型對預測價值、預測誤差與複雜學習（消退、二階制約、情境依賴學習）的預測。

**本庫關注的後續：** 本篇同團隊翌年發表的 [[s-eschbach-2021-learned-innate-valence-integration]] 進一步追查 MBON 下游的匯聚神經元（CN）如何整合先天與習得價性；[[s-toshima-2026-individual-dan-multifunction]] 直接沿用本篇的 `MB328B`、`SS02180`、`SS01716` 與 [[e-mb054b]] 並揭露 `ChR2-XXL` 與 `CsChrimson` 效應器不可互換；模型端則由 [[s-bennett-2021-rpe-model]] 與 [[s-jiang-2021-heterogeneous-dopamine-model]] 延續多巴胺預測誤差與異質性教學訊號的理論分析。

**尚未被回答的：** (1) 在活體幼蟲學習或消退過程中，個別 DAN 是否真的展現如圖 7 模型預測的預測誤差反應？(2) 在自然消退或二階制約中阻斷關鍵 FBN／FB2N（如 `FBN-7`、`FBN-23`、`FB2N-18/19`）是否真的破壞該行為？(3) 弱連結夥伴（在 OAN 與部分 MBIN 佔 40%–65% 樹突輸入）對教學訊號調控的實質貢獻為何？

---

## 相關

- 主題：[[t-mbon-dan-feedback]]、[[t-dopamine-to-plasticity]]、[[t-memory-updating]]
- 概念：[[c-mb-compartment]]、[[c-prediction-error]]、[[c-connectome-model]]、[[c-kc-mbon-plasticity]]、[[c-us-substitution]]、[[c-performance-index]]
- 實體：[[e-larval-l1-connectome]]、[[e-mb054b]]、[[e-split-gal4]]、[[e-cschrimson]]、[[e-gcamp]]、[[e-catmaid]]、[[e-dopaminergic-neuron]]、[[e-mbon]]、[[e-kenyon-cell]]、[[e-mecamylamine]]
- 來源：[[s-eschbach-2021-learned-innate-valence-integration]]、[[s-toshima-2026-individual-dan-multifunction]]、[[s-franke-2026-octopamine-tunes-dan]]、[[s-bennett-2021-rpe-model]]、[[s-jiang-2021-heterogeneous-dopamine-model]]、[[s-yamada-2023-second-order-conditioning]]
- 待開頁面：`e-mb328b`、`e-ss02180`、`e-ss01716`（與 [[s-toshima-2026-individual-dan-multifunction]] 湊到兩篇，排入週日門檻回查）

---

## 出處

- Eschbach C, Fushiki A, Winding M, Schneider-Mizell CM, Shao M, Arruda R, Eichler K, Valdes-Aleman J, Ohyama T, Thum AS, Gerber B, Fetter RD, Truman JW, Litwin-Kumar A, Cardona A, Zlatic M. (2020). Recurrent architecture for adaptive regulation of learning in the insect brain. *Nature Neuroscience*, 23(4), 544–555. https://doi.org/10.1038/s41593-020-0607-9 （免費作者稿：[PMC7145459](https://pmc.ncbi.nlm.nih.gov/articles/PMC7145459/)）
- 圖片版權聲明：本頁 7 張圖擷取自 PMC7145459 作者稿，版權屬原出版社 Springer Nature，僅供非商業教學與學術評論引用。
