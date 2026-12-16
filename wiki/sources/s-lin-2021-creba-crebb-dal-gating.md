---
title: "CREBA and CREBB in two identified neurons gate long-term memory formation in Drosophila"
citation: "PNAS 118(37), e2100624118 (2021). doi: 10.1073/pnas.2100624118 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC8449312/)"
created: 2026-12-17
updated: 2026-12-17
tags: [source, active, mb-memory-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2021-CREBA%20and%20CREBB%20in%20two%20identified%20neurons%20gate%20long-term%20memory%20formation%20in%20Drosophila.pdf -->

# CREBA and CREBB in two identified neurons gate long-term memory formation in *Drosophila*

**兩顆特定神經元（DAL）中的 CREBA 與 CREBB 門控果蠅長期記憶形成**

| 欄位 | 內容 |
|---|---|
| 出處 | PNAS 118(37), e2100624118 (2021). doi: 10.1073/pnas.2100624118 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC8449312/) |
| 日期 | 2021-09-10 發表（2021-01-15 收稿；2021-07-17 接受；*PNAS* Vol. 118, No. 37） |
| 通訊作者 | **Tim Tully**（`ttully@gapp.nthu.edu.tw`）、**Ann-Shyn Chiang（江安世）**（`aschiang@life.nthu.edu.tw`）（共同通訊作者） |
| 作者 | 共 5 人：Hsuan-Wen Lin（共同第一作者）、**Chun-Chao Chen**（共同第一作者）、J. Steven de Belle、**Tim Tully**、**Ann-Shyn Chiang** |
| 機構 | 國立清華大學（腦科學研究中心、系統神經科學研究所與生科系）；聖地牙哥大學；內華達大學拉斯維加斯分校；MnemOdyssey LLC；高雄醫學大學；國家衛生研究院；中國醫藥大學；加州大學聖地牙哥分校（UCSD）Kavli Institute for Brain and Mind |
| 資料庫 | Data Availability 稱所有資料已包含於正文與 SI Appendix，未提供公開外部資料庫連結 |
| 補充資料 | SI Appendix（SI Materials and Methods、Figs. S1–S5、Table S1），**本庫未取得** |
| 編輯／審查 | Edited by L. B. Vosshall（Rockefeller University）；PNAS Direct Submission |

> **與本庫有關的作者**：全體五位作者均為同日收錄續作 [[s-lin-2022-crebb-5ht1a-mb-gating]] 之核心團隊成員；**Ann-Shyn Chiang** 與 **Chun-Chao Chen**、**Hsuan-Wen Lin** 亦為 [[s-hsu-2025-rrp1-redox-ltm]] 作者；**Tim Tully** 為 [[s-tully-1985-classical-conditioning]] 第一作者。
> **授權說明**：**本篇為 CC BY-NC-ND 4.0 開放取用**（© 2021 the Author(s). Published by PNAS；禁止改作）。依本庫規範，全文 PDF 不進 git；本頁 5 張主圖均採**整頁原樣重製**、不裁分格、不改色、不加標註，逐張標明出處與授權。

---

## 為什麼重要

果蠅基因組有兩個 *creb* 基因：研究數十年的 `crebB`（又稱 `dCREB2`）與過去只知參與胚胎發育、從未在成蟲記憶中被證實有功能的 `crebA`。本篇是確立 **CREBA 在成蟲 DAL（dorsal-anterior-lateral）神經元中扮演長期記憶（LTM）正調控因子**的奠基論文，也是知識庫 [[e-dal-neuron]] 與 [[e-creb]] 長期二手引述卻未收錄的一手源頭。

本篇證明：在僅此一對（2 顆）DAL 神經元中，10 輪間隔訓練（10xS）會誘導 `crebA` 自身轉錄，而 `crebB` 過量表現會壓抑此誘導；成蟲期在 DAL 敲低 `crebA` 專一破壞 10xS 蛋白質合成依賴型 LTM，反之過量表現 `crebA`（或以細菌鈉離子通道 `NaChBac` 提高膜興奮性）則讓原本不足以形成 LTM 的 3 輪間隔訓練（3xS）甚至單次訓練（1x）產生維持至少 4 天的長期記憶，並同步開啟下游 *CaMKII* 與 *per* 轉錄。由於 4 天記憶測試是在訓練後第 1 天即降溫回 18 °C 關閉轉殖基因後測得，本篇亦支持 DAL 中的 CREBA 與興奮性主要在獲得／鞏固期作用，而非提取期所必需。

本篇的關鍵限制與圖面細節同樣值得記錄：正文方法節僅 10 行（全指 SI Appendix）；圖 2B–D 與圖 4A–C 的增強實驗均缺乏單親本對照；圖 1C、3A–D、4D–E 多張發光報導（KAEDE）柱狀圖採用**非線性斷軸縱座標**，且圖 1C 上排、3D 與 4E 將 1x 訓練與 **3 輪集中訓練（3xM）**（而非未受訓對照）比較。此外，圖 1D、3A–D、4D–E 的操弄皆由廣域啟動子共驅動（圖 1D 與圖 4D–E 未見溫控開關或空白佔位基因對照），且討論節宣稱 *CaMKII*／*per* 表現維持 4 天，但正文與圖 3 並未測過第 4 天。

---

## 論文摘要（原文與中譯）

> Episodic events are frequently consolidated into labile memory but are not necessarily transferred to persistent long-term memory (LTM). Regulatory mechanisms leading to LTM formation are poorly understood, however, especially at the resolution of identified neurons. Here, we demonstrate enhanced LTM following aversive olfactory conditioning in *Drosophila* when the transcription factor cyclic AMP response element binding protein A (CREBA) is induced in just two dorsal-anterior-lateral (DAL) neurons. Our experiments show that this process is regulated by protein–gene interactions in DAL neurons: (1) *crebA* transcription is induced by training and repressed by *crebB* overexpression, (2) CREBA bidirectionally modulates LTM formation, (3) *crebA* overexpression enhances training-induced gene transcription, and (4) increasing membrane excitability enhances LTM formation and gene expression. These findings suggest that activity-dependent gene expression in DAL neurons during LTM formation is regulated by CREB proteins.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 單次事件經常被鞏固為不穩定的記憶，但未必會轉移成持久的長期記憶（LTM）。然而，導向 LTM 形成的調控機制——特別是在單一具名神經元解析度上——仍所知甚少。在此，我們證明當轉錄因子 cAMP 反應元件結合蛋白 A（CREBA）在僅僅兩顆背前外側（DAL）神經元中被誘導表現時，果蠅在嫌惡嗅覺制約後的 LTM 會顯著增強。我們的實驗顯示此過程受 DAL 神經元內的蛋白質—基因交互作用調控：(1) *crebA* 轉錄受訓練誘導並受 *crebB* 過量表現壓抑；(2) CREBA 雙向調節 LTM 形成；(3) *crebA* 過量表現增強訓練誘導的基因轉錄；(4) 提高膜興奮性可增強 LTM 形成與基因表現。這些發現顯示，LTM 形成期間 DAL 神經元中具活動依賴性的基因表現受 CREB 蛋白調控。

---

## 科普文

想像一座大腦裡只有兩顆細胞的「記憶升等開關」：平常你經歷一次小小的不愉快，大腦只留下一段幾小時就散掉的短暫印象；除非同樣的事隔一段時間反覆發生十次，大腦才願意耗費能量合成新蛋白質，把這段經驗刻成維持好幾天的長期記憶。這篇清大江安世團隊與 Tim Tully 合作的 *PNAS* 論文問了一個極具吸引力的問題：**把「記一次就忘」翻轉成「記一次就忘不掉」的分子開關，能不能精準定位到果蠅大腦裡的區區兩顆神經元？**

**難題在於：過去三十年果蠅長期記憶研究幾乎全盯著 `CREBB` 基因，另一個家族成員 `CREBA` 只知道對胚胎發育重要，成蟲大腦裡它在幹嘛從沒人證明過。** 團隊先前已經找到蕈狀體外面一對叫做 **DAL** 的神經元是長期記憶合成新蛋白質的關鍵位置，但裡面究竟是哪一個開關在點火、又怎麼把「一次訓練」和「十次間隔訓練」區分開來？

**解法是用「雙向開關 CREBA」加上「直接調高細胞放電興奮度」兩條路交叉驗證。** 首先，團隊在小鼠細胞培養中確認果蠅 `CREBA` 能受蛋白激酶 PKA 啟動而打開基因開關，且會被 `CREBB` 抑制子壓住。回到果蠅大腦，他們用光轉換發光蛋白 KAEDE（先把舊蛋白照光變紅，只測新合成的綠色蛋白）發現，單次訓練（1x）或 3 輪間隔訓練（3xS）都叫不醒 DAL 裡的 `crebA` 基因，唯有 10 輪間隔訓練（10xS）才大幅開啟它；而如果在 DAL 過量表現 `CREBB`，這個開啟就會被整個壓掉。接著他們用溫度開關只在成蟲期啟動工具，只在 DAL 兩顆細胞裡敲低 `CREBA`，10xS 長期記憶就大幅衰退；這項缺損和蛋白質合成抑制劑（CXM）的效果重疊（代表兩者打到同一條需新蛋白質合成的記憶路徑），卻不影響連續集中訓練（10xM）所產生的「抗麻醉記憶」（不需新蛋白合成的較短記憶）。

反過來，只要透過溫度開關在成蟲期把 `CREBA` 過量表現進 DAL，果蠅連 3 輪弱訓練甚至**單次訓練（1x）**都能長出維持 4 天的長期記憶，而且下游兩個關鍵記憶基因（*CaMKII* 與 *per*）的新蛋白合成也同步亮起來；更妙的是，如果在 DAL 塞入一種會讓神經元更容易放電的細菌鈉離子通道（`NaChBac`），不直接動 CREBA，果蠅同樣學一次就記住 4 天，且 `crebA`、*CaMKII* 與 *per* 三個基因一起被點亮！而且訓練後第 1 天就把溫度開關關掉，第 4 天記憶依然在，代表這兩顆細胞裡的開關主要負責「把記憶寫穩」，寫完之後就算關掉工具也不影響回憶。**一句話說，DAL 神經元靠「神經活動 → 活化 CREBA 壓過基底 CREBB 抑制 → 開啟正回饋與記憶基因」這道門檻，決定哪段經歷配得上長期記憶。**

**代價與最容易被誤讀的地方是：這套俐落的單細胞開關模型，在對照組與圖表尺度上仍有幾個要注意的細節。** 第一，幾乎所有「增強記憶」的行為實驗（圖 2B–D、圖 4A–C）都只和純野生型比、沒有列出只帶有一半基因元件的單親本對照組；第二，好幾張發光蛋白柱狀圖的縱軸刻度並不是均勻等距的（例如圖 4D 最下方從 **4,000** 斷軸後直接跳到 6,000 與 9,000），看柱子高度時容易錯估倍數，而且單次訓練（1x）的發光量是拿去和「3 輪集中訓練（3xM）」比，不是和未受訓組比；第三，用來測發光蛋白的基因驅動子其實在腦內表現範圍比 DAL 廣得多，圖 1D 的 `CREBB` 壓抑實驗也沒見到溫控開關或空白佔位基因對照（用來排除驅動開關被兩個基因分攤稀釋）。儘管如此，本篇仍是串聯後續 2022 年蕈狀體煞車與 2025 年 Rrp1 氧化還原開關的關鍵起點。

---

## 專業文

### 一、概述

- **主要問題**：果蠅另一個 CREB 家族基因 `crebA`（哺乳類 `CREB3L1` 同源蛋白，僅編碼單一亞型）是否在成蟲 DAL 神經元中與 `crebB` 拮抗，透過活動依賴的轉錄正回饋門控長期記憶（LTM）形成？
- **重要性**：本庫 [[e-dal-neuron]] 與 [[e-creb]] 長期引述的一手奠基文獻；首度證明僅在 2 顆 DAL 神經元中過量表現 `crebA` 或提升膜興奮性（`NaChBac`），即可讓單次訓練（1x）形成維持至少 4 天的長期記憶（惟 1x 增強組未直接以 CXM 驗證蛋白質合成依賴性，係由 4 天持久性與 KAEDE 誘導間接推論），為後續 [[s-lin-2022-crebb-5ht1a-mb-gating]] 與 [[s-hsu-2025-rrp1-redox-ltm]] 奠定分子與迴路架構。
- **發表當時的領域現狀（2021）**：Yin et al. (1995，*Mol. Cell. Biol.* 與 *Cell* 兩篇) 確立 `crebB`（`dCREB2`）編碼多數抑制子與一活化子；Chen et al. (2012) 證明阻斷蕈狀體蛋白合成不損 LTM、反而是 2 顆 DAL 神經元需蛋白合成與 CREB 參與鞏固與提取；Wu et al. (2017) 指出三群 MBON 的序貫蛋白合成；Crocker et al. (2016) 顯示 DAL 同時表現 `crebA` 與 `crebB`，但 `crebA` 過去僅知對胚胎發育必需（Rose et al. 1997），成蟲記憶功能完全未知。

### 二、方法

```mermaid
flowchart TD
    A["1. 體外活性、DAL 定位與 crebA KAEDE（Fig. 1, S1–S2A）<br/>小鼠 F9 細胞 CRE-luciferase 測 CREBA（PKA 依賴）vs CREBB（S1）<br/>crebA-Gal4 (BG00224) 共染 anti-CREBA / anti-DDC 與 G0431<br/>crebA>KAEDE 測 1x/3xS/10xS vs 3xM/10xM 及 +CREBB（n ≥ 8）"] --> B["2. DAL 成蟲期雙向操弄 CREBA（Fig. 2, S2B–D）<br/>G0431 (+Gal80ts) 18°C 養→30°C 誘導 3 d（4 d 組訓後 1 d 回 18°C）<br/>crebARNAi 測 10xS (± CXM)、18°C、10xM（n = 8/bar）<br/>+CREBA 測 3xS (1/4 d)、1x (1/4 d)、3xM、10xS"]
    B --> C["3. 下游 CaMKII 與 per 轉錄追蹤（Fig. 3, S3–S4）<br/>CaMKII/per-Gal4 > UAS-kaede（30°C 3 d，n ≥ 4/bar）<br/>測 10xS/10xM (± crebARNAi) 及 3xS/1x vs 3xM (+CREBA)"]
    C --> D["4. 提高 DAL 膜興奮性（NaChBac，Fig. 4, S5）<br/>G0431>UAS-NaChBac (+Gal80ts) 測 3xS/1x (1/4 d)、3xM、10xS（n ≥ 6）<br/>crebA/CaMKII/per>KAEDE (+NaChBac) 測 3xS/1x vs 3xM"]
```

- **行為與溫控工具**：自動化氣味電擊嫌惡制約（[[e-t-maze]]，[[c-performance-index]]）；成蟲期溫控 `tub-Gal80ts`（[[e-gal80ts]]，18 °C 飼養，訓前轉至 30 °C 誘導 **3 天**；4 天記憶組於訓後 1 天轉回 18 °C 關閉誘導 3 天再測）。驅動品系含 `G0431-Gal4`（[[e-g0431-gal4]]）、`crebA-Gal4`（`BG00224`，BDGP）、`CaMKII-Gal4` 與 `per-Gal4`。
- **方法節與統計缺口**：正文「Materials and Methods」僅 **10 行**（指向未取得之 `SI Appendix, Materials and Methods`、`Figs. S1–S5`、`Table S1`，`？待查`）。全篇柱狀圖繪製 `mean ± SE`（標註單一數據點），圖 1 `n ≥ 8/bar`、圖 2 `n = 8/bar`、圖 3 `n ≥ 4/bar`、圖 4 `n ≥ 6/bar`，但**四張數據圖說皆未載明使用何種統計檢定（ANOVA 或 t 檢定）與事後多重比較校正法**。

### 三、結果

#### 3.1 `crebA` 在 DAL 表現、受 10xS 誘導並受 `crebB` 壓抑（圖 1）

在小鼠 F9 畸胎瘤細胞中，果蠅 CREBA 呈現 PKA 依賴的 `CRE-luciferase` 轉錄活化，並被共轉染的 CREBB 抑制子拮抗（S1）。`crebA-Gal4`（`BG00224`）在果蠅腦中呈稀疏表現並標記 DAL 神經元，與抗 CREBA、抗 DDC 染色及 `G0431-Gal4` 共定位（圖 1A–B）。KAEDE 追蹤顯示（圖 1C，n ≥ 8），1x 或 3xS（對比 3xM）皆不顯著誘導 DAL 中 `crebA` 轉錄，唯有 **10xS**（對比 10xM）顯著升高新生綠色 KAEDE（MCH 約 **430%** `***`；OCT 約 **330%** `**`）。共表現 `crebB`（`+CREBB`，正文未載明具體亞型，討論節括號稱 repressor）則消除 10xS 誘導的 `crebA` KAEDE 上升（柱高 mean：MCH 約 **85–90%**、OCT 約 **15–20%**，均不顯著，圖 1D）。

#### 3.2 DAL 成蟲期雙向操弄 CREBA 調控 LTM（圖 2）

| 操弄（`G0431 (+Gal80ts)`，30 °C 誘導 3 d，n = 8/bar） | 訓練與測試 | 主要結果（圖 2 判讀值標「約」） | 對照條件 |
|---|---|---|---|
| 敲低 CREBA（`crebARNAi`） | 10xS（1 d ± CXM） | 10xS PI 降至約 **12**（三對照 `+/+` 約 30、`G0431;Gal80ts/+` 約 27、`crebARNAi/+` 約 28，圖面標 3 顆直排星號 `***`）；加 CXM 後約 9 vs 未加約 8（`N.S.`，對照 `+/+` 加 CXM 約 12 `**`，Fig. 2A） | 18 °C 10xS（約 25–30）與 30 °C 10xM（約 12–13）無損 |
| 過量表現 `crebA`（`+CREBA`） | 3xS（1 d、4 d） | 1 d 升至約 **33**（`+/+` 約 6，`***`）；4 d（訓後 1 d 回 18 °C）升至約 **29**（`+/+` 約 5，`***`，Fig. 2B） | 18 °C 3xS（約 8–12）與 30 °C 3xM（約 9–11）無效 |
| 過量表現 `crebA`（`+CREBA`） | 1x（1 d、4 d） | 1 d 升至約 **36**（`+/+` 約 5，`***`）；4 d（訓後 1 d 回 18 °C）升至約 **26**（`+/+` 約 4，`***`，Fig. 2C） | 18 °C 1x（約 8 vs 約 1）無效 |
| 過量表現 `crebA`（`+CREBA`） | 10xS（1 d） | 升至約 **36**（`+/+` 約 29，`*`，Fig. 2D） | 僅比 `+/+` |

> 依 Fig. 2A–D 整理。正文另指出在 DAL 測試另外三個 `crebB` 候選轉殖基因（二活化子、一抑制子）與單獨過量表現 *CaMKII* 或 *per* 均不增強 3xS 記憶（S2B）；免疫染色顯示過量表現的 CREBA 集中於 DAL 細胞核（S2C），敲低則專一降低 DAL 而非 EB 的 CREBA 訊號（S2D）。

#### 3.3 CREBA 雙向調控 DAL 中 *CaMKII* 與 *per* 轉錄（圖 3）

10xS（對比 10xM）於 24 小時後顯著誘導 DAL 中 `CaMKII>KAEDE`（MCH 約 140% `**`、OCT 約 150% `**`）與 `per>KAEDE`（MCH 約 270% `**`、OCT 約 250% `***`），敲低 `crebA`（`-CREBA`）則消除兩者顯著上升（圖 3A–B）。反之，過量表現 `crebA`（`+CREBA`，30 °C 3 天）使 **3xS** 與 **1x**（兩者皆對比 `3xM`）大幅誘導 `CaMKII>KAEDE`（3xS 約 470–570% `***`；1x 約 190–290% `*`）與 `per>KAEDE`（3xS 約 1,350–1,750% `*`–`**`；1x 約 1,500–2,900% `*`，圖 3C–D，n ≥ 4/bar）。

#### 3.4 提高 DAL 膜興奮性（`NaChBac`）足以開啟記憶基因並增強 LTM（圖 4）

於成蟲期在 DAL 誘導表現細菌電壓門控鈉離子通道 `UAS-NaChBac`（`G0431 (+Gal80ts)`，30 °C 3 天，n ≥ 6/bar）顯著增強 **3xS**（1 d 約 **27** `***`、4 d 約 **24** `***`）與 **1x**（1 d 約 **25** `***`、4 d 約 **27** `***`）記憶，18 °C、3xM 與 **10xS（約 32 vs `+/+` 約 31，無顯著差異）**皆無影響（圖 4A–C）。細胞層面，共表現 `NaChBac` 使 3xS 與 1x（對比 3xM）皆強烈誘導 DAL 內 `crebA`（約 280–560% `*`–`***`）、`CaMKII`（約 450–1,200% `***`）與 `per`（約 3,200–4,600% `***`）之新生 KAEDE 合成（圖 4D–E）。

#### 3.5 圖表與逐圖解讀

![Figure 1：crebA 在 DAL 的定位、10xS 誘導與 CREBB 壓抑](../../assets/lin2021-fig1.jpg)

<small>圖片出處：Lin, Chen, de Belle, Tully & Chiang. *PNAS* 118(37): e2100624118 (2021)，Figure 1（整頁原樣重製）。© 2021 the Author(s)，CC BY-NC-ND 4.0（禁止改作）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8449312/)。</small>

> **原圖說（Figure 1）：** *crebA* expression in DAL neurons was enhanced after 10×S training and repressed by CREBB. (A) CREBA in dissected brains (green), counterstained with anti-DLG immunostaining (magenta). Arrows = DAL neurons. (Scale bar, 20 μm.) (B) Single optical slices of DAL neuron. *crebA* expression (green) colocalized with CREBA antibody (red) (Top) and with DDC antibody (red) (Middle) and *G0431-Gal4* expression (green) colocalized with CREBA antibody (red) (Bottom). (Scale bar, 10 μm.) (C) *crebA* promoter activity after 1×, 3×M, and 3×S training with both MCH and OCT as reported by de novo KAEDE fluorescent protein synthesis (Left), estimated by the ratio of new (green, 488 nm) and preexisting (red, 561 nm) proteins (% Δ F/F̄0) (Right). For each brain, single DAL neuron optical slices were imaged under identical conditions. Training effects of 1× compared with 3×M (Top) and effects of 3×S compared with 3×M (Middle) were not significant. The *crebA* promoter was activated after 10×S but not 10×M (Bottom). (Scale bar, 10 μm.) (D) *crebA* activity was repressed by *crebB* overexpression (+CREBB) after 10×S as compared with 10×M training. (Scale bar, 10 μm.) Bars represent mean ± SE, *n* ≥ 8/bar. **P < 0.01; ***P < 0.001.

**圖說中譯：** DAL 神經元中 `crebA` 表現受 10xS 增強並受 CREBB 壓抑。(A) 腦內 `crebA-Gal4 > GFP`（綠）與抗 DLG（洋紅），箭頭指 DAL（比例尺 20 µm）。(B) DAL 單層光學切片顯示 `crebA` 與抗 CREBA、抗 DDC 及 `G0431` 共定位（10 µm）。(C) 1x、3xS、10xS（對比 3xM/10xM）後以 KAEDE 測 `crebA` 啟動子活性，唯 10xS 顯著升高。(D) 過量表現 `crebB` 壓抑 10xS 誘導之 `crebA` 活性（n ≥ 8/bar）。

**解讀：** 本圖有三個視覺與設計細節容易被忽略：(1) **視覺陷阱**——圖 1C 最下排（10xS vs 10xM）的縱軸為非線性斷軸刻度（`0, 200, 400 // 800, 1,600`），而上兩排與圖 1D 為線性 0–600；(2) 圖 1C 首句漏寫 `10×S` 與 `10×M`（兩句後才補提）；(3) 圖 1D 用 `crebA-Gal4` 同時驅動 `UAS-kaede` 與 `UAS-crebB`（未指明具體 `crebB` 亞型）且未標 `Gal80ts`，未提供中性第二 UAS 對照排除 Gal4 稀釋或發育期影響。

![Figure 2：DAL 神經元中 CREBA 雙向調控長期記憶](../../assets/lin2021-fig2.jpg)

<small>圖片出處：Lin, Chen, de Belle, Tully & Chiang. *PNAS* 118(37): e2100624118 (2021)，Figure 2（整頁原樣重製）。© 2021 the Author(s)，CC BY-NC-ND 4.0（禁止改作）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8449312/)。</small>

> **原圖說（Figure 2）：** CREBA bidirectionally regulates LTM in DAL neurons. (A) Acute RNAi down-regulation of CREBA (–CREBA) in DAL impaired 1-d memory after 10×S (Left). LTM was similarly blocked by CXM feeding (Center Left). Memory was unaffected at 18 °C after 10×S (Center Right) and at 30 °C after 10×M (Right). (B) Overexpressing *crebA* (+CREBA) in DAL neurons at 30 °C enhanced 1-d memory after 3×S (Left) and persisted at least 4 d (Center Left). Memory was unaffected at 18 °C after 3×S (Center Right) and at 30 °C after 3×M (Right). (C) Similarly, overexpressing *crebA* in DAL neurons enhanced 1-d memory after 1× (Left), persisting at least 4 d (Center). Memory was unaffected at 18 °C after 1× (Right). (D) Overexpressing *crebA* in DAL neurons enhanced 1-d memory after 10×S. In all figures, temperature control schedules are indicated (Top). Flies were raised at 18 °C and then transferred to 30 °C to remove GAL4 inhibition by GAL80ts for 3 d before training. Bars represent mean ± SE, *n* = 8/bar. *P < 0.05; **P < 0.01; ***P < 0.001.

**圖說中譯：** DAL 神經元中 CREBA 雙向調控長期記憶。(A) 成蟲期 DAL 敲低 CREBA 破壞 10xS 1 天記憶（左），與 CXM 效果重疊（中左），18 °C 10xS（中右）與 30 °C 10xM（右）無損。(B–C) DAL 過量表現 `crebA` 使 3xS（B）與 1x（C）產生 1 天與 4 天（訓後 1 天回 18 °C）記憶，18 °C 與 3xM 無效。(D) 過量表現 `crebA` 亦小幅提升 10xS 1 天記憶（n = 8/bar）。

**解讀：** 圖 2A 左與中右具備完整四組對照（含 `G0431;Gal80ts/+` 與 `crebARNAi/+`），但圖 2A 右（10xM）及圖 2B–D 全數僅與 `+/+` 比較，缺乏單親本對照。值得與圖 4C 對比的是：過量表現 `crebA` 在 10xS 仍能進一步拉高記憶（圖 2D，`*`，約 36 vs 約 29），而提高膜興奮性的 `NaChBac` 在 10xS 卻已達天花板（圖 4C，`ns`），顯示 CREBA 總量可能比單純放電興奮度具有更高的上限。

![Figure 3：CREBA 雙向調控 DAL 中 CaMKII 與 per 轉錄](../../assets/lin2021-fig3.jpg)

<small>圖片出處：Lin, Chen, de Belle, Tully & Chiang. *PNAS* 118(37): e2100624118 (2021)，Figure 3（整頁原樣重製）。© 2021 the Author(s)，CC BY-NC-ND 4.0（禁止改作）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8449312/)。</small>

> **原圖說（Figure 3）：** CREBA bidirectionally regulates *CaMKII* and *per* transcription in DAL neurons. (A) The *CaMKII* promoter was activated in DAL neurons 24 h after 10×S but not after 10×M, as reported by de novo KAEDE fluorescent protein synthesis (Left) (refer to Fig. 1 for details). Elevated de novo KAEDE synthesis was suppressed following RNAi down-regulation of CREBA (–CREBA, Right). (B) The *per* promoter was similarly activated in DAL neurons 24 h after 10×S but not 10×M (Left). This activity was also abolished by RNAi down-regulation of CREBA (Right). (C and D) By contrast, levels of *CaMKII* (Left) and *per* (Right) gene activation were elevated by *crebA* overexpression (+CREBA) after 3×S and 1× but not after 3×M. Flies were raised at 18 °C and then transferred to 30 °C to remove GAL4 inhibition by GAL80ts for 3 d before training. Refer to *SI Appendix*, Figs. S3 and S4 for representative images. Bars represent mean ± SE, *n* ≥ 4/bar. *P < 0.05; **P < 0.01; ***P < 0.001.

**圖說中譯：** CREBA 雙向調控 DAL 中 *CaMKII* 與 *per* 轉錄。(A–B) 10xS 誘導 DAL 中 *CaMKII*（A）與 *per*（B）新生 KAEDE，敲低 CREBA 後消失。(C–D) 過量表現 `crebA`（30 °C 3 天）使 3xS（C）與 1x（D）而非 3xM 大幅升高 *CaMKII* 與 *per* 活性（n ≥ 4/bar）。

**解讀：** 本圖樣本數下限為全篇最小（`n ≥ 4/bar`），圖 3A（`0, 200 // 400, 600`）、3B（`0, 200, 400 // 800`）、3C（右圖 `0, 1,000, 2,000 // 3,000, 4,000`）與 3D 左（`0, 200, 400, 600 // 1,000`）皆採非線性斷軸刻度（僅 3D 右 `0–5,000` 為線性），且圖 3D 是拿 **1x** 與 **3xM** 比較而非與未受訓對照比較。此外，操弄基因係由廣域 `CaMKII-Gal4` 或 `per-Gal4` 與 KAEDE 共驅動（僅在成像時圈選 DAL 細胞體），非 DAL 專一表現。

![Figure 4：提高 DAL 膜興奮性（NaChBac）開啟記憶基因並增強 LTM](../../assets/lin2021-fig4.jpg)

<small>圖片出處：Lin, Chen, de Belle, Tully & Chiang. *PNAS* 118(37): e2100624118 (2021)，Figure 4（整頁原樣重製）。© 2021 the Author(s)，CC BY-NC-ND 4.0（禁止改作）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8449312/)。</small>

> **原圖說（Figure 4）：** Increased DAL neuron membrane excitability activates genes and enhances LTM. (A) *NaChBac* overexpression (+NaChBac) increased DAL neurons excitability and elevated 1-d memory after 3×S (Left), persisting for at least 4 d (Center Left). Memory was unaffected at 18 °C after 3×S (Center Right). Memory was similarly unaffected after 3×M (Right). (B) *NaChBac* overexpression also elevated 1-d memory after 1× (Left), persisting for at least 4 d (Center). Memory was unaffected at 18 °C after 1× (Right). (C) *NaChBac* overexpression in DAL neurons had no effect on 1-d memory after 10×S. (D and E) *crebA* (Top), *CaMKII* (Middle), and *per* (Bottom) activity in DAL neurons as reflected by de novo KAEDE synthesis (see Fig. 1) was elevated by *NaChBac* overexpression after 3×S and 1×. Refer to *SI Appendix*, Fig. S5 for representative images. Bars represent mean ± SE, *n* ≥ 6/bar. *P < 0.05; ***P < 0.001.

**圖說中譯：** 提高 DAL 神經元膜興奮性活化基因並增強 LTM。(A–B) 過量表現 `NaChBac` 增強 3xS（A）與 1x（B）之 1 天與 4 天記憶，18 °C 與 3xM 無影響。(C) `NaChBac` 不影響 10xS 1 天記憶。(D–E) `NaChBac` 使 3xS（D）與 1x（E）皆升高 DAL 中 `crebA`、`CaMKII` 與 `per` 之新生 KAEDE（n ≥ 6/bar）。

**解讀：** 本圖是將「電生理興奮性」接上「轉錄開關」的關鍵證據，但有三處須留意：(1) 圖 4 頂端圖例標示 `G0431>NaChBac` 漏寫了 `(+Gal80ts)`，且**整段圖 4 圖說與圖 4D–E 均未載明 `Gal80ts` 或 30 °C 誘導 3 天**（僅圖 4A–C 時間軸與正文記載）；(2) 本篇**並未對 DAL 進行電生理膜片鉗或鈣造影實測**，「increased DAL neurons excitability」係基於 `NaChBac` 文獻預設；(3) 圖 4D–E 縱軸具劇烈非線性跳躍（4D 最下方 `per>KAEDE` 為 `0–4,000 // 6,000, 9,000`；4E 最下方為 `0–5,000 // 7,000, 9,000`），且圖 4E 同樣以 1x 對比 3xM。

![Figure 5：DAL 中 CREBA/CREBB 正負回饋門控與 MB–DAL 迴路模型](../../assets/lin2021-fig5.jpg)

<small>圖片出處：Lin, Chen, de Belle, Tully & Chiang. *PNAS* 118(37): e2100624118 (2021)，Figure 5（整頁原樣重製）。© 2021 the Author(s)，CC BY-NC-ND 4.0（禁止改作）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8449312/)。</small>

> **原圖說（Figure 5）：** CREBA and CREBB interactions regulate transcription in DAL neurons and gate LTM formation. (A) In normal flies, 1× or 3×S training (Top) induces neural activity in the memory circuit, which includes DAL neurons. Increased neural activity elevates cAMP signaling and activates PKA, which then directly or indirectly leads to phosphorylation and activation of CREBA. However, basal levels of CREBB repressor inhibit activated CREBA from inducing effector gene expression, thereby blocking LTM formation. With 10×S training (Bottom) activated CREBA accumulates to levels sufficient to overcome basal CREBB repression and promotes transcription of downstream effector "memory genes." One downstream gene is *crebA* itself, establishing a putative positive feedback loop and contributing to further CREBA accumulation. CREBA then induces (further) transcription of downstream effector genes, which yields long-lasting changes in intrinsic neuronal excitability and/or synaptic plasticity during memory consolidation. (B) Transgenic overexpression of *crebA* (+CREBA) or sodium channels (+NaChBac) (Top) provides sufficient CREBA or activity (respectively) to overcome basal CREBB antagonism, establish the CREBA-positive feedback loop, and induce effector gene expression, even with subthreshold 1× or 3×S training, hence the appearance of enhanced LTM (eLTM). Conversely, transgenic overexpression of *crebB* (+CREBB) (Bottom) yields enough CREBB to block activation of the CREBA feedback loop and transcription of downstream effector genes even after 10×S training, thereby preventing LTM formation. (C) DAL neurons contribute to a circuit-level feedback loop among neurons intrinsic and extrinsic to MBs during olfactory memory consolidation and retrieval. The association of odor (CS) via PNs and foot shock (US) via DANs first is registered as an increase in neural activity within MBs, which then promotes a persistent neural trace among intrinsic and extrinsic MB neurons. Persistent output from MBs then drives neural activity directly or indirectly between MB and DAL neurons via several MBONs. After CREBA-induced changes in gene expression within DAL neurons is complete, output from DAL neurons projecting back to the dendrites of pioneer α/β neurons of the MB is required for memory retrieval.

**圖說中譯：** CREBA 與 CREBB 交互作用調控 DAL 轉錄並門控 LTM。(A) 弱訓練（1x/3xS）雖經 cAMP/PKA 活化 CREBA，但受基底 CREBB 抑制子壓制；10xS 使 CREBA 累積並壓過 CREBB，啟動 *crebA* 自體正回饋與下游效應基因。(B) 過量表現 `+CREBA` 或 `+NaChBac` 可於弱訓練跨越門檻形成增強長期記憶（eLTM），過量表現 `+CREBB` 則連 10xS 亦阻斷。(C) MB–MBON–DAL–pioneer α/β 迴路鞏固與提取示意圖。

**解讀：** 圖 5A 畫出「activity → PKA → 磷酸化 CREBA → 壓過基底 CREBB → 啟動 `crebA` 自體正回饋」之完整路徑，但注意本篇在果蠅活體中**並未直接操弄 PKA、未實測 CREBA 磷酸化位點、未做 `crebB` 敲低（僅做 `+CREBB` 過量表現），也未實測 DAL 膜電位變化**；PKA 依賴性僅來自體外小鼠 F9 細胞（S1）。因此圖 5A 為整合性的工作假說，而非全段皆經活體直接驗證。

### 四、討論

1. **單一對神經元（DAL）中的 CREBA 雙向門控（證據強度：強，惟增強組缺單親本對照）**：首次確立 `crebA` 在成蟲長期記憶中的正調控角色，且 4 天記憶在訓後第 1 天降回 18 °C 仍持續，有力區分鞏固期與提取期需求。
2. **活動依賴轉錄與 `NaChBac` 興奮性假說（證據強度：中，缺電生理實測）**：`NaChBac` 在行為與三個 KAEDE 報導子上完美複製 `+CREBA` 效應，但全篇未直接量測 DAL 的放電頻率、膜電位或鈣訊號。
3. **跨腦區 CREBB 角色的預告對照**：本篇中 CREBB 在 DAL 扮演**抑制子**（壓抑 `crebA`），而在隔年續作 [[s-lin-2022-crebb-5ht1a-mb-gating]] 中，CREBB-c 在蕈狀體早期 α/β 葉則透過壓抑 5-HT1A 扮演**促 LTM 的去抑制因子**——兩篇共同呈現了 CREBB 的細胞類型專一性。

### 五、問題與限制

1. **（作者自陳）尚未驗證動機／注意力迴路如何調控 DAL，亦未量測 DAL 自身的突觸可塑性或電生理活動**（討論節末段）。
2. **（本庫稽核）遺傳對照、空間專一性與統計缺口**：(a) 圖 2B–D、圖 2A 右（10xM）與圖 4A–C 全數缺乏 `G0431;Gal80ts/+` 與 `+/UAS` 單親本對照；(b) 圖 1D、3A–D、4D–E 係由廣域啟動子（`crebA-Gal4`、`CaMKII-Gal4`、`per-Gal4`）同時驅動 KAEDE 與操弄基因，非 DAL 專一操弄，且圖 1D（未明載具體 `crebB` 亞型）與圖 4D–E 均未標 `Gal80ts`，亦無中性第二 UAS 稀釋對照；(c) 圖 1C 上排、圖 3D 與 4E 將 1x 訓練與 `3xM` 比較而非與未受訓對照比；(d) 活體未測 `crebB` 敲低、未對 1x/3xS 增強組測 CXM、未測 PKA 操弄或 CREBA 磷酸化、未實測 `NaChBac` 電生理興奮性，且正文與主圖未見未訓練氣味迴避與電擊敏感度對照；(e) 正文方法節僅 10 行，四張數據圖說均未寫統計檢定名稱與事後校正法，SI Appendix 全缺；另利益衝突欄聲明無利益衝突，但致謝欄載明 CRE-luciferase 實驗由 Dart NeuroScience LLC 人員執行並獲其經費支持。
3. **（本庫稽核）單篇自身不一致與視覺陷阱共 6 項**：(1) **討論節過度宣稱**：第 326–328 行宣稱不需持續轉殖基因即可讓 *CaMKII* 或 *per* 表現維持至訓後 4 天，但正文與圖 3 僅測過 24 小時、從未測過第 4 天 KAEDE；(2) 圖 1C（10xS/10xM）、3A–C、3D 左、4D–E 縱軸皆採非線性斷軸刻度，視覺上易誤判倍數；(3) 圖 1C 圖說首句漏寫 `10×S` 與 `10×M`；(4) 圖 4 頂端圖例 `G0431>NaChBac` 與整段圖說及 4D–E 均漏標 `(+Gal80ts)`；(5) 正文第 236 行拼字誤植 `space training`（應為 `spaced training`）；(6) 圖 4A 圖說 `increased DAL neurons excitability` 語法小誤且未經電生理實測。

### 六、未來

作者提出應探討動機與注意力迴路是否調控 DAL，以及延長的神經活動是否也在 DAL 中引發突觸可塑性。

在本庫中，本篇（2021）與 [[s-lin-2022-crebb-5ht1a-mb-gating]]（2022）、[[s-hsu-2025-rrp1-redox-ltm]]（2025）、[[s-hsu-2026-lead-ltm]]（2026）已串成完整的「DAL–早期 α/β 葉長期記憶門控四部曲」，並徹底補齊 [[e-dal-neuron]] 與 [[e-creb]] 先前僅依賴二手引述的缺口。

尚未被回答的核心問題包括：在活體 DAL 神經元中直接記錄 10xS 與 `NaChBac` 引起的電生理／鈣動態變化；以及驗證 DAL 內源 `crebB` 敲低是否如圖 5A 模型預測般足以降低 LTM 形成門檻。

---

## 相關

- 實體：[[e-dal-neuron]]、[[e-g0431-gal4]]、[[e-creb]]、[[e-gal80ts]]、[[e-cycloheximide]]、[[e-t-maze]]、[[e-mushroom-body]]、[[e-mbon-alpha3]]、[[e-mbon-beta2mp]]
- 概念：[[c-memory-consolidation]]、[[c-spaced-training]]、[[c-arm-asm]]、[[c-performance-index]]
- 相關來源：[[s-lin-2022-crebb-5ht1a-mb-gating]]、[[s-hsu-2025-rrp1-redox-ltm]]、[[s-hsu-2026-lead-ltm]]、[[s-tully-1985-classical-conditioning]]
- [[numbers]] — 登記 DAL 中 CREBA 雙向操弄、NaChBac 興奮性與 crebA/CaMKII/per KAEDE 數值
- 待開頁面：`e-nachbac`、`e-kaede`、`e-per-gal4`、`e-camkii-gal4`、`e-creba-gal4`

## 出處

Lin, H.-W., Chen, C.-C., de Belle, J. S., Tully, T., & Chiang, A.-S. (2021). CREBA and CREBB in two identified neurons gate long-term memory formation in *Drosophila*. *Proceedings of the National Academy of Sciences of the United States of America*, 118(37), e2100624118. https://doi.org/10.1073/pnas.2100624118

本篇為 CC BY-NC-ND 4.0 開放取用（© 2021 the Author(s). Published by PNAS），五張主圖依授權整頁原樣重製（不改作）。全文請至 <https://pmc.ncbi.nlm.nih.gov/articles/PMC8449312/> 免費閱讀。
