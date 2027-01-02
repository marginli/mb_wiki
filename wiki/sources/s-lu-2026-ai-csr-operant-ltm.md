---
title: "Long-term memory performance optimization via Neural network-based curve fitting in Drosophila"
citation: "bioRxiv (2026, 預印本，未經同儕審查，2026-06-25 張貼). doi: 10.64898/2026.06.22.733713 [全文（bioRxiv 免費閱讀）](https://www.biorxiv.org/content/10.64898/2026.06.22.733713.full.pdf)"
created: 2026-12-16
updated: 2026-12-16
tags: [source, active, mb-memory-dynamics]
confidence: medium
---
<!-- 本機 PDF：papers/2026-Long-term%20memory%20performance%20optimization%20via%20Neural%20network-based%20curve%20fitting%20in%20Drosophila.pdf -->

# Long-term memory performance optimization via Neural network-based curve fitting in *Drosophila*

**以曲面擬合最佳化果蠅長期記憶表現（bioRxiv 預印本）**

| 欄位 | 內容 |
|---|---|
| 出處 | bioRxiv (2026, 預印本，未經同儕審查，2026-06-25 張貼). doi: 10.64898/2026.06.22.733713 [全文（bioRxiv 免費閱讀）](https://www.biorxiv.org/content/10.64898/2026.06.22.733713.full.pdf) |
| 日期 | 2026-06-25 張貼於 bioRxiv（DOI 內嵌日期 2026-06-22；**預印本，未經同儕審查**） |
| 通訊作者 | **Li-An Chu（朱麗安）**（lachu@ntu.edu.tw）、**Shih-Hwa Chiou（邱士華）**（shchiou@vghtpe.gov.tw） |
| 作者 | 共 13 人：Yung-Ching Lu†、Chih-Ying Chen†（共同第一作者）、Ling-Hui Yen、Chi-Lien Yang、Ya-Ding Liu、Wen-Jun Chen、Kuan-Lin Feng、Ming-Chin Wu、**Ann-Shyn Chiang（江安世）**、Da-Jeng Yao、Chi-Ming Ho、**Shih-Hwa Chiou**、**Li-An Chu** |
| 機構 | 國立清華大學（生醫工程與環境科學系、生技所、奈微所、腦科學研究中心、系統神經科學研究所、生命科學系、動機系）；台北榮民總醫院醫學研究部；國立陽明交通大學（生醫光電所、藥理所、附設醫院）；國立台灣大學生醫工程系；中央研究院（物理所、基因體研究中心）；高雄醫學大學；國家衛生研究院；中國醫藥大學；UC San Diego Kavli Institute；UCLA 機械航太系 |
| 資料庫 | PDF 未提供任何原始行為數據、MATLAB 程式碼或 scRNA-seq 公開資料庫登錄號（`？待查`） |
| 補充資料 | 文中引用 `Extended Data Fig. 1, 3, 4`（未見 Fig. 2）、`Supplementary Fig. 2`（未見 Fig. 1）、`Supplementary Tables 1–2`、`Supplementary Equation 1–2`（**全數未附於本機預印本 PDF**） |
| 編輯／審查 | 無（bioRxiv 預印本，未經同儕審查） |

> **與本庫有關的作者**：共同作者 **Ann-Shyn Chiang（江安世）** 為本庫多篇來源（[[s-cheng-2025-hybrid-pn-kc-networks]]、[[s-ullah-2025-contradictory-memory]]、[[s-hsu-2026-lead-ltm]] 等）共同或通訊作者；Chi-Lien Yang、Kuan-Lin Feng、Ming-Chin Wu、Li-An Chu 亦為同團隊成員。
> **授權說明**：**本篇為 CC BY-NC-ND 4.0 開放取用（禁止改作）**。依本庫規則（2026-12-01 裁示），本頁 4 張主圖均**整頁原樣重製**，不裁分格、不改色、不加標註；每張圖下方逐一標明出處與授權。本篇為預印本，頁面可信度依規則降級為 `medium`。

---

## 為什麼重要

本篇切入一個在果蠅學習記憶實驗裡極少被系統性檢驗的方法學問題：**當行為測驗的分數在 24 小時後停滯在某個平台（例如約束指數 RI ≈ 40%，越高代表雄蠅越記得避開雌蠅）時，這是果蠅記憶容量的生理上限，還是訓練參數組合未最佳化造成的假性天花板？** 在本庫既有的 [[c-operant-conditioning]]、[[c-courtship-conditioning]] 與 [[c-memory-consolidation]] 脈絡下，多數研究沿用固定經驗參數，極少把訓練時長、懲罰強度與空間閾值放入多維實驗設計中同步尋優。

作者在自動化雷射追蹤與操控系統 ALTOMS 上比較古典與操作兩種社交懲罰制約，改以正交陣列複合設計（OACD）與二階多項式曲面擬合（作者稱 AI-CSR）搜尋 24 小時長期記憶的最佳參數。結果呈現兩條對照：古典制約的 24 小時分數並未被推高（實測 RI = 45.2%），僅訓練時間縮短一半（3,600 s → 1,800 s）；操作型制約的優化組則呈現「訓後立即低（約 37%）、24 小時後升至 63.3%」的延遲增強，並以單細胞 RNA 定序呼應庫內 [[s-jones-2025-memory-transcriptome-time-course]] 的立即早期基因（活化標記）*Hr38* 發現，主張優化操作訓練招募了蕈狀體核心以外更廣泛的神經元族群，並預測出現由蕈狀體輸出神經元（MBON）向下游調控細胞（`AstA/NPF`）發出的 Wnt 分子訊號。

然而，本篇作為未經同儕審查的預印本，**存在多項極為關鍵的證據缺口與內部矛盾**：核心操作型優化驗證組樣本數僅 **n = 3 隻**且缺乏統計檢定；標題宣稱「神經網路曲線擬合（Neural network-based curve fitting）」，正文實際卻全為二階多項式最小平方迴歸（全文除標題外無 `neural network`）；古典組預測 72.0% 與實測 45.2% 落差達 26.8 個百分點；單細胞定序方法節寫收集 20,000 顆細胞、結果節品管後單組卻多達 24,630 顆；且所有補充圖表皆未附。引用本篇任何結論前，必須先看過「問題與限制」的逐項稽核。

---

## 論文摘要（原文與中譯）

> Long-term memory (LTM) formation typically requires extensive training or highly salient experiences, limiting learning efficiency. Operant conditioning is generally thought to produce stronger memory than classical conditioning because of its active learning component. Unexpectedly, however, laser-based social conditioning in Drosophila melanogaster revealed that while classical paradigms yielded lower short-term memory (STM) scores but higher LTM retention, operant paradigms exhibited higher STM scores followed by rapid LTM decay. To resolve this discrepancy, we employed the AI Complex Systems Response (AI-CSR) framework, which reconstructs high-dimensional learning landscapes from sparse sampling and predicts globally optimal training conditions. Following AI-CSR optimization, operant conditioning produced a twofold increase in LTM scores, yielding the strongest 24-hour social memory performance reported in flies to date and revealing the expected superiority of active learning, which had conversely shown poorer performance under standard training protocols. In contrast, AI-CSR did not further enhance classical conditioning performance but reduced training time by 50%. Single-cell RNA sequencing revealed expanded neuronal recruitment marked by the activation and inhibition of various gene combinations. Together, these findings link circuit-level reorganization with molecular programs underlying efficient long-term memory and demonstrate how AI-guided optimization can uncover latent learning capacity in biological systems.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 長期記憶（LTM）的形成通常需要大量訓練或高度顯著的經驗，限制了學習效率。操作型制約一般被認為因包含主動學習成分而能產生比古典制約更強的記憶。然而出乎意料的是，黑腹果蠅的雷射社交制約顯示，古典範式雖然短期記憶（STM）分數較低但 LTM 保留較高，操作範式則表現出較高的 STM 分數但隨後 LTM 快速衰退。為解決此分歧，我們採用 AI 複雜系統回應（AI-CSR）框架，從稀疏取樣重建高維學習地形並預測全域最佳訓練條件。經 AI-CSR 最佳化後，操作型制約使 LTM 分數提升兩倍，產生迄今果蠅報告中最強的 24 小時社交記憶表現，揭示了在標準訓練協定下反而表現較差的主動學習所預期具有的優勢。相對地，AI-CSR 並未進一步提高古典制約表現，但將訓練時間縮短了 50%。單細胞 RNA 定序揭示了以多種基因組合活化與抑制為特徵的擴張性神經元招募。綜上所述，這些發現將迴路層級的重組與支持高效長期記憶的分子程序連結起來，並展示 AI 引導的最佳化如何發掘生物系統中潛在的學習能力。

---

## 科普文

想像你在練一套體能菜單：練一個小時當場覺得進步神速，但睡一覺隔天卻全掉回原地。過去你可能會認定「我的體能上限大概就是 40 分」，從此不再微調訓練方式。這篇來自台灣清大、台大與北榮合作團隊的預印本想挑戰的正是這個假設：**果蠅在雷射社交記憶測驗中隔天總是掉回 40 分，會不會只是因為訓練參數沒調對？**

**難題在於：訓練參數一旦超過三個，靠人工排列組合幾乎不可能測完。** 作者團隊在自動化雷射追蹤系統（ALTOMS）裡，讓雄果蠅在雌蠅面前學習「不要太靠近」，以約束指數（RI，0%–100%，越高代表越避開雌蠅）評分。在固定週期照雷射的「古典制約」裡，雄蠅剛訓完拿約 60 分，隔天掉到約 40 分；在靠近雌蠅才照雷射的「操作型制約」裡，雄蠅剛訓完衝到近 80 分，隔天卻一樣掉回約 40 分。如果要同時調整訓練時間、雷射功率、觸發距離等三到四個旋鈕，逐一試完所有組合會耗費難以負荷的動物與時間成本。

**解法是用實驗設計加上二階多項式曲面（作者稱為 AI-CSR）直接推算「山頂」在哪裡。** 團隊只挑了 13 組操作型組合與 17 組古典組合做 24 小時測試，在 MATLAB 裡擬合出平滑的二階多項式曲面，再找曲面最高點。結果兩種學習走上完全不同的路：古典制約的隔天分數怎麼調都停在 45 分上下，好處只是把訓練時間從 1 小時砍半成半小時；但操作型制約的新參數（拉長到 1.5 小時、功率微調至 23 mW）出現了意外反轉——剛訓完時分數反而只有約 37 分，隔天 24 小時後卻爬升到平均 63.3 分。團隊接著把訓後 24 小時的果蠅腦做單細胞 RNA 定序（逐顆讀取腦中數萬顆細胞各自開啟了哪些基因），發現兩組都會在記憶核心「蕈狀體」（mushroom body）點亮與長期記憶相關的 *Hr38* 基因，但操作優化組還在蕈狀體核心之外的多群神經元（共六群）拉高 *Hr38*，並由電腦演算法預測出輸出神經元（MBON）向下游調控神經元（`AstA/NPF`）發出與記憶穩固相關的 Wnt 分子訊號。

**代價與最容易被誤讀的地方是：這份預印本的突破分數目前只建立在 3 隻果蠅上，而且內文多處對不上。** 最亮眼的操作優化組在驗證短期與長期記憶時，每組樣本數都只有 **n = 3 隻**，而且圖上完全沒有統計檢定；此外，雖然論文標題寫著「神經網路曲線擬合」，方法裡卻完全沒有神經網路，用的是傳統統計的多項式曲線擬合（最小平方法），且這套模型對古典制約預測 72 分、實測卻只有 45 分。單細胞定序與演算法預測也都只是相關性觀察，還沒做過「關掉這些細胞看記憶會不會消失」的因果實驗。因此，這篇應被看成「訓練參數空間可能藏有延遲記憶效應」的初步探索，而非已經坐實的果蠅記憶新紀錄。

---

## 專業文

### 一、概述

- **主要問題**：在 ALTOMS 雷射社交制約中，操作型制約短期記憶高於古典制約、但 24 小時後兩者同降至 RI ≈ 40%，這是否反映生理上限，抑或源於次佳訓練參數？若透過多參數曲面尋優提升 24 小時操作型 LTM，其對應的全腦轉錄體與細胞間通訊特徵為何？
- **重要性**：將多維實驗設計（OACD）與二階多項式回應曲面引入果蠅行為訓練參數最佳化，並嘗試將行為層級的「延遲增強（低 STM → 高 LTM）」與單細胞轉錄體中 *Hr38* 跨腦區擴張及預測性 Wnt 通訊連結。
- **發表當時的領域現狀（2026）**：果蠅嗅覺 LTM 通常需 5–10 輪間隔訓練（Tully et al. 1994；[[c-spaced-training]]），求偶抑制 LTM 則常需 6–10 小時（Raun et al. 2021；[[c-courtship-conditioning]]）。作者團隊前作 Wu et al. (2014) 建立了 ALTOMS 雷射社交學習平台；Jones et al. (2025)（[[s-jones-2025-memory-transcriptome-time-course]]）於求偶制約轉錄體時序中確立立即早期基因 *Hr38* 為蕈狀體 LTM 必需轉錄因子；Tan et al. (2013) 指出 Wnt 訊息參與果蠅 LTM。然而，系統性跨參數最佳化社交操作 LTM 與其全腦單細胞比較尚缺。

### 二、方法

```mermaid
flowchart TD
    A["1. ALTOMS 基準社交制約（Fig. 1）<br/>5–7 d VT64246>mCD8::GFP 雄蠅 + w1118 雌蠅<br/>473 nm 雷射 20 mW，TD=3600 s，測試 1800 s 算 RI=100%−CI"] --> B["2. OACD 稀疏取樣 ＋ AI-CSR 尋優（Fig. 2–3）<br/>古典 4 參數（TD/BL/LP/TP）17 組；操作 3 參數（TD/RD/LP）13 組<br/>MATLAB 最小平方擬合二階多項式（式 5）＋ 內點法求極值"]
    B --> C["3. 最佳參數驗證與時序比較（Fig. 2B, 3）<br/>CLS-LTM Opt: (1800, 2, 22, 111)<br/>OP-LTM Opt: (5400, 4.5, 23)，比較立即（STM）與 24 h（LTM）"]
    C --> D["4. 全腦 scRNA-seq（Fig. 4A–E）<br/>訓後 24 h 每組 3 腦解離 → 10x Chromium v3.1 / NovaSeq 6000<br/>Cell Ranger v8.0.1 / CellBender / Seurat v5.1.0 / DoubletFinder / FlyPhoneDB"]
    D --> E["5. 解剖影像驗證（Fig. 4F）<br/>Hr38-Gal4, tub-Gal80ts; UAS-mCD8::GFP（18→25→30 °C 3 d）<br/>免疫染色（anti-DLG/GFP）＋ 組織膨脹 ＋ Dragonfly 200 轉盤共軛焦"]
```

- **品系與飼養**：標準玉米粉瓊脂飼料，40–50% RH，12:12 h 光暗。行為組（25 °C 飼養，羽化後 5–7 日齡、約 20 隻/管群養）為 `UAS-mCD8::GFP`（BDSC #5137）× `VT64246-Gal4`（VDRC #264246）雄蠅配 `w1118`（BDSC #3605）雌蠅（**未解釋行為組為何用 `VT64246` 轉殖品系**）。影像組為 `Hr38-Gal4, tub-Gal80ts; UAS-mCD8::GFP`（DGRC #118610）雄蠅配 `w1118` 雌蠅，養於 18 °C、訓練於 25 °C，訓後僅雄蠅轉 30 °C 維持 3 天解除 `GAL80ts`（[[e-gal80ts]]）抑制後解剖（未載齡期）。
- **行為計分與條件**：測試期 1,800 s 關雷射，雄蠅距雌蠅 4 mm 內之累積時間（交配則剩餘時間全計）除以 1,800 s 得 `CI (%)`，`RI (%) = 100% − CI`（式 3–4）。古典制約由代表性操作組（TP = 252 s、85 循環、TD = 3,600 s）推導 3 s 開／39 s 關固定週期（式 1–2）；操作制約當雄蠅停留於 RD 內超過 1 s 即連續給 473 nm 雷射至離開。
- **AI-CSR 最佳化**：式 5 為含 $(P^2+3P+2)/2$ 係數之二階多項式（$P=3$ 需 10 係數，實測 13 組；$P=4$ 需 15 係數，實測 17 組），配合正交陣列複合設計（OACD），於 MATLAB 以最小平方法擬合係數、內點法搜尋最佳解，並以 $R^2$ 評估擬合度（**實際 $R^2$ 數值未於主檔報告，`？待查`**）。
- **scRNA-seq 與免疫膨脹顯微**：每組取 3 顆腦（dispase 2 U、collagenase I 100 µg/mL、trypsin-EDTA 0.05% 於 25 °C 消化 15+10 min），方法稱收集 20,000 細胞（1,000 cells/µL）以 10x Chromium v3.1 建庫、NovaSeq 6000 定序（目標 20,000 reads/cell）。以 Cell Ranger v8.0.1、CellBender、DoubletFinder v2.0.4、Seurat v5.1.0（粒線體基因 < 20%、SCTransform）處理，`RunPCA`/`FindCluster` 分群，`FindMarkers` 抓 DEG（`p-adjust < 0.05`、`average log2FC > |0.58|`），clusterProfiler v4.10.1 做 GO，FlyPhoneDB 預測配體—受體交互作用。免疫染色以 4F3 anti-DLG（1:20）與 anti-GFP（1:200）染色後行 MA-NHS 水凝膠膨脹（20×/0.5 NA 水浸物鏡，Andor Dragonfly 200）。

### 三、結果

#### 3.1 基準雷射古典與操作制約在 24 小時趨同（圖 1）

在基準條件（TD = 3,600 s、LP = 20 mW）下，古典制約受訓組於訓後立即（RI 約 60%，未受訓組約 26%，***）、24 h（約 44% vs 22%，**）與 4 天（約 49% vs 31%，*）皆顯著高於未受訓對照（n = 5–15 隻/組，雙尾未配對 *t* 檢定）。操作型制約（圖說寫 RD = 4.5 mm，示意圖標 `< 4 mm`）立即分數達約 80%（vs 未受訓約 20%，***），24 h 降至約 40%（vs 約 16%，*），4 天降至約 29%（vs 約 17%，**圖 1B 標 `ns`**，與正文「remained stable for up to 4 days」衝突）。

#### 3.2 AI-CSR 曲面尋優與古典／操作之時間動態分歧（圖 2、圖 3）

| 範式 | 原始參數 | AI-CSR 最佳參數 | 模型預測 24 h RI | 實測 24 h RI | STM / LTM 樣本數（原 → 優化） |
|---|---|---|---|---|---|
| 古典制約 | TD=3600 s, BL=3 s, LP=20 mW, TP=252 s（85 bouts） | `CLS-LTM Opt`: (1800, 2, 22, 111) | 72.0% | 45.2% | STM 6→6；LTM 6→12 |
| 操作制約 | TD=3600 s, RD=4.5 mm, LP=20 mW | `OP-LTM Opt`: (5400, 4.5, 23) | 66.9% | 63.3% | STM 17→**3**；LTM 7→**3** |

> 依正文第 139–159 行、圖 2A–B 與圖 3A–B 圖說彙整。圖 2B 與圖 3 均無統計檢定 *p* 值；古典組預測與實測落差達 **26.8 個百分點**；操作優化組驗證僅 n = 3 隻。

在時間動態上（圖 3），古典優化組與原條件在 STM（約 60%）與 LTM（約 45%）幾乎重疊，主要效益為訓練時長減半（3,600 s → 1,800 s）。操作優化組則呈現反轉：立即分數反而低於原條件（圖 3B 約 37% vs 約 76%），但 24 小時後升至 63.3%（原條件掉至約 39%），提示操作型 LTM 最佳條件未必最大化 STM。

#### 3.3 全腦 scRNA-seq、*Hr38* 擴張與預測性 Wnt 訊號（圖 4）

品管後共分析 61,923 顆細胞（Control 13,347、CLS-LTM Opt 24,630、OP-LTM Opt 23,946），聚為 216 群並註釋 70 種神經元類型；三組的 `VAChT`、`VGlut`、`Gad1` 比例相近（圖 4C）。兩組優化訓練於 24 h 後均在 γ 與 αβ KC 誘發 *Hr38*；`OP-LTM Opt` 額外在六個族群（正文列舉 `Mi15`、`LC10a/b`、`DOP`、`TM9`，詳見未附的 Extended Data Fig. 3）上升，且在 αβ-KC、γ-KC 與 Mi15 的 *Hr38* 表現高於 `CLS-LTM Opt`（圖 4E，無統計標記）。`Hr38-Gal4 > UAS-GFP`（30 °C 誘導 3 天）顯示 `OP-LTM Opt` 在蕈狀體與上前額背原腦（SDFP）具較強 GFP 訊號（圖 4F，未報 n 與定量）。FlyPhoneDB 則預測僅 `OP-LTM Opt` 出現 MBON 表達 Wnt 配體並與 KCs、`AstA/NPF` 及 DOP 互動（未附之 Extended Data Fig. 4a），後續表現量分析聚焦於 MBON 上調 `Wnt5` 並與 `AstA/NPF`（`Arr`、`Fz`、`Fz2`、`Arm` 上升）交互作用（Extended Data Fig. 4b）。

#### 3.4 圖表與逐圖解讀

![Figure 1：ALTOMS 雷射古典與操作社交制約系統與 4 天記憶曲線](../../assets/lu2026-fig1.jpg)

<small>圖片出處：Lu, Chen, Yen et al. *bioRxiv* 2026.06.22.733713 (2026)，Figure 1（整頁原樣重製）。CC BY-NC-ND 4.0（禁止改作）；全文見 [bioRxiv](https://www.biorxiv.org/content/10.64898/2026.06.22.733713.full.pdf)。</small>

> **原圖說（Fig. 1）：** Create classical and operant social memory with ALTOMS. (A) ALTOMS setup. (B) Definitions and behavioral outcomes of classical and operant conditioning. Males were trained for 3600 s under three experimental conditions. In classical conditioning, males experienced the same laser schedule in the presence of a female. In operant conditioning, males received 20 mW laser punishment only when approaching females within 4.5 mm. Behavioral performance was evaluated immediately after training, and at 24 hr, and 4 day post-training. Data are presented as mean ± SEM. Statistical significance was determined using unpaired two-tailed Student’s t-test (n = 5–15 flies per group). ns, not significant; *p < 0.05; **p < 0.01; ***p < 0.001.

**圖說中譯：** 以 ALTOMS 建立古典與操作社交記憶。(A) ALTOMS 裝置。(B) 古典與操作制約定義及行為結果。雄蠅在三種實驗條件下訓練 3,600 秒。古典制約中，雄蠅於雌蠅存在下接受相同雷射排程；操作制約中，雄蠅僅在靠近雌蠅 4.5 mm 內接受 20 mW 雷射懲罰。於訓後立即、24 小時與 4 天評估行為表現。資料呈平均 ± SEM，以雙尾未配對 t 檢定（n = 5–15 隻/組）。

**解讀：** 本圖同時暴露三處圖文內部衝突：(1) 右側操作型制約曲線於「4 day memory」明確標示 **`ns`**（受訓組約 29%、未受訓組約 17%），直接推翻正文「remained stable for up to 4 days」之敘述；(2) 圖說稱「three experimental conditions」與「the same laser schedule」，但圖面僅有 Classical 與 Operant 兩種條件，缺少第三種條件之說明；(3) 圖 B 上方操作型示意圖標 `< 4 mm`，而同圖說寫 `4.5 mm`。此外，各組實際 n 落在 5–15 的寬區間內卻未逐組標示，且圖說稱「mean ± SEM」，但圖 1B 僅繪出散點與平均折線、未畫出 SEM 誤差棒。

![Figure 2：AI-CSR 二階多項式回應曲面與預測／實測對照](../../assets/lu2026-fig2.jpg)

<small>圖片出處：Lu, Chen, Yen et al. *bioRxiv* 2026.06.22.733713 (2026)，Figure 2（整頁原樣重製）。CC BY-NC-ND 4.0（禁止改作）；全文見 [bioRxiv](https://www.biorxiv.org/content/10.64898/2026.06.22.733713.full.pdf)。</small>

> **原圖說（Fig. 2）：** Optimization of classical and operant social memory training using AI-CSR. (A) The complex system response (AI-CSR) framework was applied to identify optimal parameter combinations for social memory training. Each response surface is a visualization of the relationship between the two process parameters in the parameter space. Experimental results were fitted using polynomial functions to generate a 3D response surface, with the red dot indicating the predicted global optimum. The specific values of the optimized parameter combinations derived from the CSR fitting are detailed below the panels. (B) Comparison of predicted and experimental outcomes across the LTM conditions, demonstrating that CSR reliably forecasts behavioral performance. Data are presented as mean ± SEM.

**圖說中譯：** 以 AI-CSR 最佳化古典與操作社交記憶訓練。(A) 以 AI-CSR 框架找出最佳參數組合，各回應曲面視覺化參數空間中兩參數之關係，以多項式擬合產生三維曲面，紅點標示預測全域最佳值，最佳參數列於圖下。(B) 比較 LTM 條件下預測與實測結果，證明 CSR 可靠預測行為表現（平均 ± SEM）。

**解讀：** 本圖是全篇最關鍵的檢驗點，卻呈現三個嚴重破口：(1) 圖 B 古典組預測值（72.0%）與實測平均（45.2%，約 12 個散點）落差高達 **26.8 個百分點**（超過 37% 相對誤差），卻在圖說宣稱「reliably forecasts」，且操作組驗證散點僅可見 **3 個點**（對應圖 3B 的 `n = 3`）；(2) 圖 A 古典組 `TP vs BL` 與 `TP vs TD` 曲面明顯呈鞍點形態，直接反駁正文「二階多項式隱含單一全域最佳值」的數學宣稱，且古典組六張切片上紅點對應的 Z 軸高度多落在約 40–50 間，沒有任何一張接近 70 或預測值 72.0（圖 2A 左上 `BL vs TD` 的約 70 黃色高峰位於後方角落，紅點實際落在前緣約 40–45 處）；(3) 圖下標示最佳解 `TD = 1800`、`RD = 4.5`、`LP = 23` 均落在座標軸標示範圍（古典 TD 2000–6000、操作 RD 2–4、LP 18–22）之外或邊界上，屬邊界外推解。

![Figure 3：原始條件與 AI-CSR 最佳化條件之 STM 與 LTM 比較](../../assets/lu2026-fig3.jpg)

<small>圖片出處：Lu, Chen, Yen et al. *bioRxiv* 2026.06.22.733713 (2026)，Figure 3（整頁原樣重製）。CC BY-NC-ND 4.0（禁止改作）；全文見 [bioRxiv](https://www.biorxiv.org/content/10.64898/2026.06.22.733713.full.pdf)。</small>

> **原圖說（Fig. 3）：** Comparison of memory performance across training protocols. Two training protocols were evaluated for each paradigm: the original regime (●) and the CSR–optimized LTM regime (△). Parameter sets for each protocol are listed in parentheses: classical (TD, BL, LP, TP); operant (TD, RD, LP). Memory was assessed immediately after training (STM) and 24 hours later (LTM), with performance quantified as the Restraining Index (RI; mean ± SEM). (A) Classical conditioning. Both protocols yielded comparable memory performance. The original protocol (STM: n = 6; LTM: n = 6) and the CLS-LTM Opt protocol (STM: n = 6; LTM: n = 12) showed similar scores across both short-term and long-term intervals. (B) Operant conditioning. Distinct memory dynamics were observed between the two training regimes. The original protocol (STM: n = 17; LTM: n = 7) followed a typical memory decay pattern. In contrast, the OP-LTM Opt protocol induced only modest STM (n = 3) but exhibited enhanced memory retention at 24 hours (n = 3).

**圖說中譯：** 不同訓練協定之記憶表現比較。每種範式評估原始協定（●）與 CSR 最佳化協定（△），括號列參數：古典 (TD, BL, LP, TP)；操作 (TD, RD, LP)。於立即（STM）與 24 小時（LTM）量測 RI（平均 ± SEM）。(A) 古典制約兩協定表現相近（原組 STM/LTM n=6/6；優化組 n=6/12）。(B) 操作制約兩組動態截然不同：原組（STM n=17；LTM n=7）典型衰退，而 OP-LTM Opt 誘發溫和 STM（n=3）但在 24 小時呈現增強保留（n=3）。

**解讀：** 全圖兩大重點均未經統計檢驗支持：圖 A 與圖 B 未標任何 *p* 值或檢定方法，而核心發現「OP-LTM Opt 延遲增強」的 STM 與 LTM 均僅有 **n = 3 隻**（誤差棒甚寬，無法確立統計顯著性）。圖面亦存在兩處自身不一致：(1) 圖說寫優化組符號為空心三角 `△`，實際圖面為實心紅三角 `▲`（對照組為實心黑圓 `●`）；(2) 圖 A 內嵌圖例寫 `(TD, BL, TP, LP) = (3600, 3, 85, 20)` 與 `(1800, 2, 56, 22)`，不僅將 `LP` 與 `TP` 順序對調，還把**循環次數**（85 與 56，因 111/2 ≈ 55.5）誤填入代表總懲罰秒數的 `TP` 欄。

![Figure 4：不同訓練條件下成蟲果蠅腦單細胞轉錄體分析與 Hr38 解剖驗證](../../assets/lu2026-fig4.jpg)

<small>圖片出處：Lu, Chen, Yen et al. *bioRxiv* 2026.06.22.733713 (2026)，Figure 4（整頁原樣重製）。CC BY-NC-ND 4.0（禁止改作）；全文見 [bioRxiv](https://www.biorxiv.org/content/10.64898/2026.06.22.733713.full.pdf)。</small>

> **原圖說（Fig. 4）：** The single-cell transcriptomics analysis of adult Drosophila brains with various training conditions. (A) The visualization of cell type classification and annotation in adult Drosophila brains. (B) The distinct gene expression of each cell type in adult Drosophila brains. (C) The proportion of neurotransmitter-expressing neurons, including cholinergic (VAChT; red), glutamatergic (VGlut; Green), and GABAergic (Gad1; blue) neurons, in control, CLS-LTM Opt, and OP-LTM Opt flies. (D) The differentially expressed gene (DEG) analysis was used to identify downregulated (blue) and upregulated (red) DEGs in each training group compared to the control group. (E) Violin plots illustrate the log-normalized expression levels of Hr38 in αβ-KC, γ-KC, and Mi15 cells across three groups: Control (red), CLS-LTM Opt (green), and OP-LTM Opt (blue). Each dot represents an individual cell, and the width of each violin reflects the kernel density estimation of the cell population at a given expression level. (F) Anatomical validation of Hr38-positive neurons (Hr38-Gal4>UAS-GFP, green; neuropil marker DLG, magenta). Maximum intensity projections of brains from naïve, laser control (males were placed alone in the arena and exposed to a 20 mW laser with a 3 s on/39 s off cycle), CLS-LTM Opt, and OP-LTM Opt–trained flies expressing UAS-GFP under Hr38-Gal4 control show enhanced GFP signals following OP-LTM Opt training, especially in the mushroom body and superior dorsofrontal protocerebrum (SDFP).

**圖說中譯：** 不同訓練條件下成蟲果蠅腦單細胞轉錄體分析。(A) 細胞分型與註釋 t-SNE 視覺化。(B) 各細胞類型特徵基因熱圖。(C) 三組中膽鹼性（VAChT，紅）、麩胺酸性（VGlut，綠）與 GABA 性（Gad1，藍）神經元比例。(D) 相較於對照組之上下調差異基因火山圖。(E) 三組在 αβ-KC、γ-KC 與 Mi15 之 *Hr38* 對數標準化表現量小提琴圖，圖說稱每個點代表一顆細胞。(F) `Hr38-Gal4 > UAS-GFP`（綠）與神經氈標記 DLG（洋紅）之最大強度投影影像（naïve、雷射對照、古典優化、操作優化）。

**解讀：** 圖 E 小提琴圖雖顯示 `OP-LTM Opt` 分布重心上移，但全圖**無任何個別細胞點**（與圖說「Each dot represents an individual cell」不符），且未標組間統計檢定與每組細胞數；圖 F 僅各展示單張代表性影像（圖面組名標 `Classical LTM`/`Operant LTM`，圖說寫 `CLS-LTM Opt`/`OP-LTM Opt`），未提供樣本數 n 或螢光強度定量，且 `Hr38-Gal4, tub-Gal80ts` 於 30 °C 誘導 3 天才解剖，與 scRNA-seq 訓後 24 小時採樣之時間與溫度條件均不同，無法直接對應。

### 四、討論

1. **「操作型優化打破 LTM 天花板」主張（證據力：弱）**：雖呈現有趣的「低 STM → 高 LTM」時間反轉，但驗證僅 `n = 3`、缺統計檢定，且宣稱「果蠅歷來最高 24 小時記憶分數」未與求偶抑制或嗅覺 LTM 做跨範式標準化比較。
2. **「AI-CSR 系統性尋優」方法主張（證據力：中偏弱）**：在古典組出現 72.0% vs 45.2% 的大幅高估且最佳解卡在搜尋邊界，又缺 $R^2$ 與補充數據，無法確認曲面擬合品質；標題稱神經網路亦與內文完全不符。
3. **「*Hr38* 跨腦區擴張與 MBON → AstA/NPF Wnt 訊息」機制主張（證據力：弱，純相關性與演算法預測）**：scRNA-seq 缺生物學重複與基因型／對照組說明，且作者自承未以遺傳操控驗證 *Hr38* 細胞之因果必要性，Wnt 互動亦全為 FlyPhoneDB 推算。

### 五、問題與限制

1. **預印本，未經同儕審查**（`confidence: medium`）。
2. **核心行為驗證樣本數極小且無統計檢定**：圖 3B `OP-LTM Opt` 的 STM 與 LTM 皆僅 `n = 3`，圖 2B 與圖 3 無任何檢定 *p* 值。
3. **缺乏功能因果驗證**：作者自承 *Hr38* 僅為活化標記、尚未以遺傳沉默／活化檢驗必要性；FlyPhoneDB 預測之 MBON → `AstA/NPF` Wnt 訊息亦無功能驗證。
4. **scRNA-seq 實驗設計與條件交代不全**：每組取 3 腦混合、未提生物學重複，未載基因型與 `Control` 定義（naïve 或雷射對照）；且 scRNA-seq（24 h）與 `Hr38-Gal4` 影像（30 °C 誘導 3 天、無行為驗證與定量）條件不一。行為組使用 `VT64246-Gal4 > UAS-mCD8::GFP` 雄蠅亦未解釋理由。
5. **補充資料全缺與資料未公開**：`Extended Data Fig. 1, 3, 4`、`Supplementary Fig. 2`、`Supplementary Tables 1–2`、`Supplementary Equation 1–2` 全未附，亦無 $R^2$ 數值或原始數據庫連結（`？待查`）。
6. **本庫稽核出之單篇自身不一致（共 10 項）**：
   - (a) 標題寫 `Neural network-based curve fitting`，全文檢索 `neural network` 除標題外零命中，方法實為二階多項式最小平方迴歸。
   - (b) 摘要稱操作組「twofold increase」（實為 ~40% → 63.3%，約 1.58 倍）且稱原操作組「rapid LTM decay」，結果節卻寫「remained stable for up to 4 days」，而圖 1B 實標 `ns`。
   - (c) 圖 1B 圖說寫「three experimental conditions」與「same laser schedule」，圖面僅兩種條件；示意圖標 `< 4 mm`，圖說寫 `4.5 mm`；圖說寫 `mean ± SEM` 但圖面未繪 SEM 誤差棒。
   - (d) 正文宣稱二階多項式必有單一全域最佳值，但圖 2A 古典曲面呈鞍點、六張切片紅點高度多落於 40–50（無一接近預測值 72.0），且最佳參數（`TD=1800`、`RD=4.5`、`LP=23`）超出座標軸刻度。
   - (e) 圖 2B 圖說稱「reliably forecasts」，但古典組預測 72.0% vs 實測 45.2%（差 26.8 百分點）。
   - (f) 圖 3 圖說寫優化組為空心 `△`（圖面為實心紅 `▲`）；圖 3A 內嵌圖例把古典參數寫成 `(TD, BL, TP, LP)` 並填入循環數（85、56）而非秒數（252、111）。
   - (g) 方法節寫收集 20,000 顆細胞建庫，結果節過濾後單組卻達 24,630 與 23,946 顆。
   - (h) FlyPhoneDB 段落寫比較「LTM 與 STM 差異」，實際兩組皆為 24 h LTM。
   - (i) 圖 4E 圖說寫「Each dot represents an individual cell」，圖面無個別點。
   - (j) 補充圖編號跳號：未引用 `Extended Data Fig. 2` 與 `Supplementary Fig. 1`。

### 六、未來

**論文自陳的方向**：以遺傳沉默與活化檢驗 *Hr38* 陽性神經元對優化操作 LTM 的因果必要性，並進一步解析記憶鞏固期間多個神經元族群的時空接力動態。

**本庫關注的後續**：本篇直接對位 [[s-jones-2025-memory-transcriptome-time-course]]（同樣以 *Hr38* 標記求偶／社交 LTM 轉錄痕跡，見 [[c-transcriptional-memory-trace]] 與 [[c-activity-regulated-gene]]）以及 [[c-operant-conditioning]]、[[c-courtship-conditioning]]。待其正式同儕審查版與補充資料釋出後，須優先核對擴大樣本數後的操作優化組是否維持高於原條件之顯著差異。

**尚未被回答的**：為何 `OP-LTM Opt` 在訓後立即分數偏低（~37%）卻於 24 小時反彈至 ~63%？473 nm 雷射在 ALTOMS 社交範式中究竟經由何種痛覺／熱感通道（可對照同團隊 [[s-yang-2026-dan-mbon-nociception-escape]] 雷射痛覺逃逸研究）傳遞懲罰？

---

## 相關

- [[numbers]] — 登記 ALTOMS 基準與 AI-CSR 優化之 RI 數值、參數組與 scRNA-seq 細胞規模
- [[c-operant-conditioning]] — 操作型制約在本庫之社交雷射懲罰案例
- [[c-courtship-conditioning]] — 雄蠅求偶抑制／社交記憶相關範式
- [[c-memory-consolidation]] — 立即低分、24 小時升高之延遲鞏固現象
- [[c-transcriptional-memory-trace]]、[[c-activity-regulated-gene]]、[[s-jones-2025-memory-transcriptome-time-course]] — *Hr38* 作為 LTM 轉錄痕跡之跨研究對照
- [[e-kenyon-cell]]、[[e-mbon]]、[[e-gal80ts]]、[[e-w1118]] — 本篇使用之主要腦區與遺傳工具
- 待開頁面：`e-altoms`、`e-hr38`、`e-wnt5`、[[e-vt64246-gal4]]

## 出處

Lu, Y.-C., Chen, C.-Y., Yen, L.-H., Yang, C.-L., Liu, Y.-D., Chen, W.-J., Feng, K.-L., Wu, M.-C., Chiang, A.-S., Yao, D.-J., Ho, C.-M., Chiou, S.-H., & Chu, L.-A. (2026). Long-term memory performance optimization via Neural network-based curve fitting in *Drosophila*. *bioRxiv* (preprint, posted June 25, 2026). https://doi.org/10.64898/2026.06.22.733713

本篇為 CC BY-NC-ND 4.0 開放取用（禁止改作），圖片整頁原樣重製自原文並逐張標明出處與授權。全文請至 <https://www.biorxiv.org/content/10.64898/2026.06.22.733713.full.pdf> 免費閱讀。
