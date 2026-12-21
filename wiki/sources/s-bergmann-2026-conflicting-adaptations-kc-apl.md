---
title: "Conflicting adaptations in an inhibitory feedback circuit"
citation: "The Journal of Physiology 604(7), 3005–3031 (2026). doi: 10.1113/JP290394 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13039246/)"
created: 2026-12-22
updated: 2026-12-22
tags: [source, active, mb-learning, mb-odor-coding]
confidence: high
---

<!-- 本機 PDF：papers/2026-Conflicting%20adaptations%20in%20an%20inhibitory%20feedback%20circuit.pdf -->

# Conflicting adaptations in an inhibitory feedback circuit

**抑制性回饋迴路中的衝突適應**

| 項目 | 內容 |
|---|---|
| 出處 | The Journal of Physiology 604(7), 3005–3031 (2026). doi: 10.1113/JP290394 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13039246/) |
| 日期 | 收稿 2025-10-27；修訂接受 2026-02-04；線上先行 2026-03-05；刊期 2026 |
| 通訊作者 | Andrew C. Lin，andrew.lin@sheffield.ac.uk（英國雪菲爾大學） |
| 作者 | 共 6 人：Gregor A. Bergmann、Melissa W. Tan、Katie Greenin-Whitehead、Philippe J. Fischer、Thomas C. Cozens、Andrew C. Lin |
| 機構 | School of Biosciences & Neuroscience Institute, University of Sheffield（英國） |
| 資料庫 | 原始資料於出版社網站釋出為 Dataset S1；分析程式碼公開於 GitHub：<https://github.com/aclinlab/calcium-imaging> 與 <https://github.com/aclinlab/bergmann-et-al> |
| 補充資料 | 附錄圖 A1–A3 與附錄表 A1–A3（完整基因型、轉殖基因來源與精確統計 *P* 值）皆直接印於本機 27 頁 PDF 內；出版社線上另有 Dataset S1 與同儕審查紀錄（未下載） |
| 編輯／審查 | Handling Editor: Nathan Schoppa |

> **授權聲明**：**本篇為 CC BY 開放取用**（© 2026 The Author(s), *The Journal of Physiology* published by John Wiley & Sons Ltd on behalf of The Physiological Society，Creative Commons Attribution License），圖片與文字依授權標明出處即可自由使用與重製。本庫 PDF 仍不進 git，全文見 PMC13039246。

---

## 為什麼重要

本篇直接切入神經迴路「恆定可塑性」（homeostatic plasticity）的一個根本難題：在由興奮性神經元與抑制性回饋神經元組成的迴路裡，如果系統對過度興奮做出的補償發生在「局部」（抑制性神經元為了穩定自身活動而降低敏感度），它就會和「網路層級」（興奮性神經元降低自身興奮性）的補償互相抵銷。作者在果蠅蕈狀體 [[e-kenyon-cell|Kenyon 細胞]]（KC）與抑制性 [[e-apl-neuron|APL 神經元]]構成的負回饋迴路中，於完整活體中樞腦內實證了這種「局部與網路衝突適應」。

對本庫而言，本篇補上三塊關鍵拼圖：
- **雙向補強 [[e-apl-neuron]] 與 [[c-sparse-coding]]**：本庫既有 [[s-lin-2014-apl-sparse-decorrelation]] 證實 APL 負責壓稀疏 KC 氣味編碼，本篇進一步顯示長時間過度活化 KC 後，APL 對 KC 輸入的敏感度在樹突輸入區與多數軸突分支顯著下降。
- **揭示被遮蔽的 KC 內在興奮性下降**：表面上看來，過度活化 24 小時後 KC 的氣味鈣反應並未如預期一致下降；但定量內源鈉通道 Para 發現其在發放動作電位的柄部區段顯著減少，且在顯微鏡下急性沉默 APL 移除回饋抑制後，原本被「APL 抑制減弱」所抵銷的 KC 興奮性大幅下降立刻浮現。
- **與姊妹作 [[s-greenin-whitehead-2025-nachbac-kc-excitability]] 直接互證**：兩篇出自同一實驗室（Andrew C. Lin），共同指出果蠅 KC 在面臨過度興奮時會主動下調內源電壓門控鈉通道 Para。

然而本篇有兩項明確界線：全篇**零行為／學習測試**、**零電生理記錄**（所有生理讀數皆為鈣成像與轉錄共活化子核定位），且討論節承認 24 小時 31 °C 熱活化屬於「非自然超強干擾」，未必反映自然生理變異下的恆定規則。此外，本庫在核對附錄統計表與原圖時抓出多處論文自身不一致，詳見「專業文」與「五、問題與限制」。

---

## 論文摘要（原文與中譯）

> Neural networks maintain stable activity levels by compensating for perturbations through homeostatic plasticity. However, homeostatic mechanisms operating at different levels may conflict with each other. For example, in inhibitory feedback circuits, if inhibitory neurons receive excess excitation, compensation at a 'local' level (e.g. reducing inhibitory neurons' activity) could conflict with 'network-level' compensation (e.g. suppressing the excitatory neurons responsible for over-exciting the inhibitory neurons). We studied this problem in the *Drosophila* mushroom body, where excitatory Kenyon cells (KCs) receive feedback inhibition from the anterior paired lateral (APL) neuron. Dual-colour calcium imaging revealed that prolonged (24 h) artificial activation of KCs causes APL to become less sensitive to KC activity. Meanwhile, KCs compensate for their excess activity by reducing excitation, yet this change is opposed by reduced inhibition from APL. This conflict meant that KCs did not consistently show the expected homeostatic reduction in odour responses. Our findings show that neurons sometimes adapt their activity locally in a way that counteracts broader adaptations in the network.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 神經網路透過恆定可塑性補償外界干擾，以維持穩定的活動水準。然而，運作於不同層級的恆定機制可能彼此衝突。例如，在抑制性回饋迴路中，若抑制性神經元接收到過度興奮，局部層級的補償（例如降低抑制性神經元自身的活動）可能會與網路層級的補償（例如壓抑造成過度興奮的興奮性神經元）互相牴觸。我們在果蠅蕈狀體中研究此問題——在此處，興奮性的 Kenyon 細胞（KC）接收來自前配對側神經元（APL）的回饋抑制。雙色鈣成像顯示，長時間（24 小時）人工活化 KC 會使 APL 對 KC 活動的敏感度下降。與此同時，KC 透過降低興奮來補償自身過度活動，但這項改變卻被來自 APL 減弱的抑制所抵銷。此衝突導致 KC 並未一致表現出預期的氣味反應恆定下降。我們的研究結果顯示，神經元有時會以局部方式適應自身活動，進而抵銷更大範圍網路層級的適應。

---

## 科普文

想像一棟裝有自動空調的負回饋大樓：大廳裡的暖氣機（興奮性神經元）一開強，就會直接把天花板的冷氣機（抑制性回饋神經元）拉到滿載運轉。照理說，為了避免過熱，暖氣機應該自己調小火力，冷氣機則保持或加大馬力把溫度壓回來——這就是神經科學裡典型的「網路恆定」邏輯。但如果冷氣機被操得太累，為了保護自己的壓縮機而選擇自動降速呢？結果就會變成暖氣開小、冷氣也開小，兩邊互相打架，室溫反而降不下來。

**這篇研究在果蠅的記憶中樞「蕈狀體」裡，真的抓到了這種互相抵銷的適應。** 蕈狀體裡約 2,000 顆負責認氣味的 Kenyon 細胞（KC）是暖氣機，它們一端在「萼部」接收氣味輸入，另一端把神經纖維分岔成數條「葉」（軸突分支）送出訊號；而每側半腦唯一一顆大型抑制神經元 APL 則是冷氣機——KC 一興奮就會啟動 APL，APL 再反過來把 KC 壓冷靜，讓每種氣味只點亮少數 KC。作者用溫控開關通道把果蠅放在 31 °C 下連續 24 小時，強迫 KC 長時間過度興奮，然後同時用紅、綠兩種螢光鈣指示劑偷看 KC 和 APL 之間的對話。

結果出乎網路恆定理論的意料。追蹤會隨神經活動進出細胞核的報告蛋白發現，24 小時過後 KC 依然處於高度活躍狀態，但 APL 在第 15 分鐘與第 6 小時還很活躍，到了第 24 小時卻退回靜止基準；對七種氣味做同步成像也證實，APL 反應對 KC 反應的斜率在輸入端萼部與多數輸出分支顯著變平——也就是說，**冷氣機 APL 因為被 KC 操得太久，對 KC 變遲鈍了。** 照理說，少了 APL 煞車，KC 聞到氣味應該要大爆亮才對；但實際量測時，KC 的氣味反應卻沒有全面暴衝，在不同分支裡有的沒變、有的甚至上升（α′ 葉），整體呈現高度分歧。

**為什麼少了煞車卻沒有暴衝？答案是暖氣機 KC 自己也悄悄把火力關小了。** 作者用基因螢光標記直接量果蠅唯一一種負責發射電脈衝的電壓門控鈉通道 Para，發現過度活化 24 小時後，KC 發射電訊號的關鍵區段（柄部）鈉通道明顯變少。接著作者做了一個漂亮的「拆遮罩」實驗：讓 APL 帶上一個遇藥就靜音的開關，在顯微鏡下滴入組織胺，暫時大幅阻斷 APL 的抑制。結果一拿下 APL 的影響，過度活化過的 KC 氣味反應在輸入端與全部五條輸出分支都大幅低於正常果蠅！這證實 **KC 其實大幅降低了自己的興奮性，只是這個補償在平常被「APL 抑制同時變弱」完美掩蓋了。** 作者再用 2,000 顆 KC 的網路模型確認，只要「降興奮」與「降抑制」兩支箭頭的比例稍微不同，淨結果就能在上升、不變與下降之間擺盪。

不過，讀這篇論文時最該留意的界線是：**作者給的是連續 24 小時的超強人工加熱刺激，而且全篇沒有做任何學習記憶行為測驗。** 這種「局部護己卻害了整體」的衝突適應，究竟是神經網路在自然界也會犯的通病，還是大腦從未演化來應付 24 小時極端超載的病理反應？這仍是作者在文末留下的開放問題。

---

## 專業文

### 一、概述

- **主要問題**：在完整活體中樞腦的抑制性回饋迴路（果蠅蕈狀體 KC↔APL）中，當興奮性神經元（KC）遭受長時間（24 小時）過度活化時，抑制性神經元（APL）究竟會採取「網路層級恆定」（提高敏感度以壓抑 KC）還是「局部恆定」（降低敏感度以穩定自身活動）？若發生後者，是否會在活體內抵銷 KC 自身的降興奮補償？
- **重要性**：過去在離體培養神經元與腦切片中曾觀察到抑制性神經元的局部恆定（Bartley et al., 2008；Desai et al., 1999；Gibson et al., 2006），但始終缺乏完整活體中樞腦內「局部抑制適應直接造成抗恆定效應」的實證。本篇亦直接延續同一實驗室前作 Apostolopoulou & Lin (2020)（人工過度活化 APL 促使 KC 增強且 APL 減弱），反向操弄 KC 以區分 APL 穩定的是「自身活動」還是「KC 總輸出」。
- **發表當時的領域現狀（2026 年）**：已知果蠅 KC 靠 APL 負回饋維持約 5–10% 稀疏編碼（[[s-honegger-2011-sparse-coding-population]]、[[s-lin-2014-apl-sparse-decorrelation]]），且 APL 抑制具局部性（Amin et al., 2020）；同實驗室姊妹作 [[s-greenin-whitehead-2025-nachbac-kc-excitability]]（2025）甫以 `Para-FlpTag` 證實異位表現 NaChBac 會下調 KC 的 Para 鈉通道。本篇進一步把雙色活體鈣成像、CRTC::GFP、Para-FlpTag、`APL>Ort` 急性沉默與 Abdelrahman et al. (2021) 網路模型整合起來，解析 KC↔APL 的衝突適應。

### 二、方法

```mermaid
flowchart TD
    A["0–1 日齡成蟲單獨置於 5 mm 玻璃管<br/>mb247-LexA > lexAop-dTRPA1<br/>22 °C 對照 vs 31 °C 預熱 15 min / 6 h / 24 h"] --> B["雙色雙光子鈣成像（1000 nm, ~60 Hz 平均 10 幀）<br/>KC: mb247-LexA > jRGECO1a<br/>APL: VT43924-GAL4.2 > GCaMP6f<br/>7 種氣味 5 s 脈衝（0.5 L/min）"]
    A --> C["活動歷史報告子 CRTC::GFP<br/>OK107-GAL4（KC 20 顆/半腦）或 VT43924-GAL4.2（APL）<br/>盲測手動圈選計算核定位指數 NLI"]
    A --> D["內源鈉通道 Para-FlpTag 定量<br/>para[FlpTag]/+; mb247-dsRed, lexAop-FLP<br/>3D 骨架標準化 20 µm 區段（排除垂直葉）"]
    A --> E["急性阻斷 APL（22 °C 成像, 910 nm, 5.3 Hz 體積掃描）<br/>NP2631-GAL4 ∩ GH146-FLP > UAS-Ort + 2 mM 組織胺<br/>KC: mb247-LexA > GCaMP6f（10^-2 IA）"]
    E --> F["2,000 KC + 24 PN + 1 APL 速率模型<br/>Abdelrahman 2021 框架，掃描權重 w、α 與閾值 θ"]
```

- **動物與溫度處理**：黑腹果蠅羽化後 0–1 天單獨置於 5 mm 玻璃管中，於 22 °C（允許溫度）或 31 °C（開啟 `dTRPA1`）放置 24 小時後立即解剖或於 22 °C 進行雙光子鈣成像；其中 CRTC::GFP 實驗為維持各組解剖日齡一致，採四種等齡時程：(1) 22 °C 24 h、(2) 22 °C 24 h 後 31 °C 15 min、(3) 22 °C 18 h 後 31 °C 6 h、(4) 31 °C 24 h。完整基因型見附錄 Table A1–A2。
- **雙色鈣成像與氣味面板**：於 1000 nm 雷射（雙色 `jRGECO1a` ＋ `GCaMP6f`，單切面 ~60 Hz 每 10 幀平均）或 910 nm（單色 `GCaMP6f`，FastZ 8 切面 ~5.3 Hz）下記錄。氣味面板共 7 種（5 s 脈衝，流速 ~0.5 L/min）：`10^-1` EB、`10^-2` IA、`10^-1` OCT、`10^-1` MCH、`5×10^-2` ACV（水稀釋）、`10^-4` IA、`10^-2` dDL（其餘礦物油稀釋）。以 5 s 氣味期間平均 ΔF/F 定量（因 APL 單細胞於 1000 nm 訊號較弱且有雜訊，故不取峰值）。
- **CRTC::GFP 與 Para-FlpTag**：CRTC 核定位指數 `NLI = (nuclear GFP − cytoplasmic GFP) / (nuclear GFP + cytoplasmic GFP)`，盲測手動圈選（KC 每半腦取 20 顆平均，APL 單顆），因左右半腦 NLI 無顯著相關故視半腦為獨立樣本。`Para-FlpTag` 以 `mb247-dsRed` 繪製 3D 遮罩並標準化為 17 個 20 µm 骨架區段（萼部、柄部、水平葉；**垂直葉因背景誤差致大量異常值而排除**，另剔除 2 筆 dTRPA1 負值與 1 筆對照極高值）。
- **急性沉默 APL**：使用隨機交集驅動 `NP2631-GAL4, GH146-FLP, UAS-mCherry / tubP-FRT-GAL80-FRT, UAS-Ort`（僅約 60% 半腦切除 GAL80，未表現 Ort 的半腦作同基因型陰性對照，實驗者盲測至事後解剖確認），成像前 5 分鐘浴槽加入 2 mM 組織胺（histamine）。
- **網路模型**：沿用 Abdelrahman et al. (2021) 的 2,000 顆 KC、24 顆嗅覺 PN（取自 [[e-hallem-carlson-2006]] 110 氣味經 Olsen 2010 轉換；**正文 p. 3009 誤引年份為 2011**）與 1 顆樹突-樹突回饋 APL 之 ReLU 速率模型，調整興奮權重 `w`（0–1.2）、抑制權重 `α`（0–1.2）與閾值 `θ`（0.8–2）模擬 20 組實例 × 30 試次之 IA 反應。

### 三、結果

#### 3.1 24 小時過度活化後 KC 維持活躍，但 APL 活動退回基準且對熱活化 KC 反應減弱

加熱至 ~31–32 °C 30 分鐘前後，KC 與 APL 皆持續呈現顯著鈣上升與冷卻下降（`N = 8`，Fig. 1A–B，雙因子重複測量 ANOVA 細胞類型×時間交互作用 *P* = 0.1232）。以 `CRTC::GFP` 追蹤長期活動顯示：KC 的 NLI 在 31 °C 15 分鐘（*P* = 0.0002）與 24 小時（*P* < 0.0001 對 22 °C 與對照 31 °C 24 h，Dunn's test，Fig. 1F）均顯著升高，且 `OK107` 標記約 2,000 顆 KC 在兩組無差異（`n = 6, 6`, *P* = 0.6667，Fig. 1G）。相對地，APL 的 CRTC NLI 在 15 分鐘（*P* = 0.0001 對 22 °C；*P* = 0.014 對對照 15 min）與 6 小時（*P* = 0.0007 對 22 °C；*P* = 0.0011 對對照 6 h）顯著升高，卻在 **24 小時退回基準**（*P* > 0.9999 對 22 °C 與對照 24 h；*P* < 0.0001 對 15 min 與 6 h，Fig. 1I–J）。預熱 31 °C 24 小時後再次於萼部加熱測鈣反應，KC 反應不變（*P* = 0.9015，`N = 7, 7`），但 **APL 反應顯著下降**（*P* = 0.0023，Mann–Whitney test，Fig. 1K–L）。

![Figure 1：過度活化 KC 24 小時後 KC 維持 CRTC 核定位與熱反應，但 APL 退回基準且反應下降](../../assets/bergmann2026-fig1.jpg)

<small>圖片出處：Bergmann, Tan, Greenin-Whitehead et al. *J Physiol* 604(7):3005–3031 (2026), Figure 1. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13039246/)。</small>

> **原圖說摘錄（Figure 1）：** Decreased anterior paired lateral (APL) sensitivity following excess Kenyon cell (KC) activity. A, response of KCs and APL to heat in flies expressing jRGECO1a and dTRPA1 in KCs, and GCaMP6f in APL, raised at 22°C, imaged in the calyx. Flies were imaged during heating, held at ~31–32°C for 30 min without imaging, imaged during cooling and heated again. ΔF/F was normalised to the baseline fluorescence within each movie. Blue shaded regions indicate time periods for quantification in (B). Error shading shows SEM. N = 8. B, mean ΔF/F during the shaded periods indicated in (A) (rise 1: 100–140 s; fall: 0–20 s; rise 2: 80–120 s). **P < 0.01, ***P < 0.001, one-sample t test with Holm–Bonferroni multiple comparisons correction. Two-way repeated-measures ANOVA revealed no significant interaction between cell type (KCs vs. APL) and time (rise 1 vs. fall vs. rise 2) (P = 0.123). C–G, CRTC::GFP in KCs driven by OK107-GAL4; N = 17(9), 17(10) (Ctrl); 19(10), 16(8), 24(12) (dTRPA1); G, n = 6, 6, P = 0.667. H–J, CRTC::GFP in APL driven by VT43924-GAL4.2; N = 18(10), 15(9), 17(9), 17(9), 21(12), 27(14), 19(10), 15(8). K, L, response to heat in calyx after 24 h at 22°C or 31°C; N = 7, 7. Graphs in (B), (F), (G), (J) and (L) show mean ± 95% CI.

**圖說中譯：** 過度活化 KC 後 APL 敏感度下降。(A–B) 22 °C 飼養果蠅於萼部加熱、持續 ~31–32 °C 30 分鐘、冷卻與再次加熱之 KC（jRGECO1a）與 APL（GCaMP6f）鈣反應（N = 8）。(C–G) 以 `OK107-GAL4` 於 KC 表現 CRTC::GFP 之核定位指數（NLI）與細胞計數（約 2,000 顆，P = 0.667）。(H–J) 以 `VT43924-GAL4.2` 於 APL 表現 CRTC::GFP 之 0 min、15 min、6 h 與 24 h NLI。(K–L) 22 °C 或 31 °C 預熱 24 h 後萼部加熱反應（N = 7, 7；KC *P* = 0.9015、APL *P* = 0.0023）。誤差棒為均值 ± 95% 信賴區間。

**解讀：**
1. **APL 適應發生在 6–24 小時之間**：CRTC::GFP 精準框出時間窗——6 小時時 APL 仍高度活躍（NLI 約 0.54，與 15 分鐘無異 *P* > 0.9999），直到 24 小時才徹底回到基準（約 0.28），顯示 APL 的降敏是慢速恆定適應而非秒級或分鐘級的短期突觸疲乏。
2. **圖 1L 的統計力與個體散度**：雖然 31 °C 組 APL 熱反應顯著低於 22 °C 組（從圖判讀均值由約 5.0–5.1 降至約 1.1，*P* = 0.0023），但每組僅 N = 7，且 22 °C 組有一離群高點達 ~13。
3. **兩組 CRTC 使用不同 KC 驅動與報告子系統**：`dTRPA1` 皆由 `mb247-LexA` 驅動，但圖 1F 的 CRTC 用 `OK107-GAL4`（涵蓋全體 ~2,000 KC，含 `mb247` 表現較弱的 α′β′），並未區分三型 KC 各自的 NLI。

#### 3.2 自然氣味刺激下 APL 對 KC 的輸入-輸出斜率全面變平

以 7 種氣味同步記錄 KC 與 APL 反應，跨 222 份樣本之相關分布與「APL ＝ KC ＋ 高斯雜訊（SD = 0.135）」模擬無顯著差異（Monte Carlo K-S *P* = 0.71，Fig. 2D）。以過原點線性回歸 `APL = k * KC` 估算各腦區斜率 `k`（Fig. 2E–J，Table A3）：31 °C 預熱 24 小時後，KC>dTRPA1 組斜率在**萼部**（Dunn's *P* = 0.007 對對照 31 °C、*P* = 0.011 對 dTRPA1 22 °C；交互作用 *P* = 0.0004）、**α′ 葉**（*P* = 0.029 / 0.007；交互作用 *P* = 0.0163）、**β′ 葉**（*P* = 0.021 / <0.001；交互作用 *P* = 0.0026）與 **γ 葉**（*P* = 0.014 / 0.01；但雙因子交互作用不顯著 *P* = 0.1016）顯著下降；**α 葉** Kruskal–Wallis 整體不顯著（*P* = 0.062）但雙因子交互作用顯著（*P* = 0.0214）；**β 葉**的 Kruskal–Wallis 整體檢定雖達顯著（*P* = 0.025），但事後 Dunn 兩兩比較（對照 31 °C vs TRPA 31 °C *P* = 0.055；TRPA 22 °C vs 31 °C *P* = 0.187）與雙因子交互作用（*P* = 0.2785）均未達顯著。

![Figure 2：七種氣味雙色鈣成像顯示 24 h 過度活化後 APL 對 KC 反應之斜率下降](../../assets/bergmann2026-fig2.jpg)

<small>圖片出處：Bergmann, Tan, Greenin-Whitehead et al. *J Physiol* 604(7):3005–3031 (2026), Figure 2. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13039246/)。</small>

> **原圖說摘錄（Figure 2）：** Decreased anterior paired lateral (APL) sensitivity in odour responses following excess Kenyon cell (KC) activity. A, schematic. B, responses in KCs (blue) and APL (green) to EB 10^-1, IA 10^-2, OCT 10^-1, MCH 10^-1, ACV 5×10^-2, IA 10^-4, dDL 10^-2 in calyx of an example 22°C control fly. C, scatter plot of (B) with linear regression through origin. D, cumulative distribution of APL vs KC correlations (n = 222 lobes) vs simulation (P = 0.71). E–J, scatter plots and slopes for calyx (E), α (F), β (G), α′ (H), β′ (I) and γ (J) lobes at 22°C or 31°C for 24 h. N (# hemispheres (# flies)): 6(6), 9(8), 10(10), 11(11) (calyx); 5(5), 10(9), 9(9), 9(9) (α, α′); 7(6), 11(1), 11(11), 10(10) (β, γ); 7(6), 11(10), 11(11), 11(11) (β′). *P < 0.05, **P < 0.01, ***P < 0.001. Mean ± 95% CI.

**圖說中譯：** 過度活化 KC 後氣味反應中 APL 敏感度下降。(A) 實驗示意。(B–C) 22 °C 對照例蠅萼部對七種氣味之 KC（藍）與 APL（綠）反應及過原點線性回歸。(D) 222 份樣本相關係數累積分布與高斯雜訊模擬比較（*P* = 0.71）。(E–J) 萼部與五條葉區於 22 °C 或 31 °C 24 小時後之散佈圖與斜率。均值 ± 95% 信賴區間。

**解讀：**
1. **附錄統計表 Table A3 編號全線錯位，且圖說有筆誤**：Table A3（p. 3024–3025）將圖 2D–J 全部錯標為 `2B–2H`（前移兩格）；此外圖 2 圖說將 β/γ 葉第二組樣本數誤印為 `11 (1)`（對照圖 3 圖說應為 `11 (10)`）。
2. **過原點回歸在 γ 葉負值區間受限**：圖 2J 顯示 γ 葉 KC 平均 ΔF/F 出現低至 −0.5 的負值點，強迫回歸線通過原點會扭曲斜率估計；且 γ 葉在雙因子交互作用上其實不顯著（*P* = 0.1016），β 葉在兩種檢定下皆不顯著（*P* = 0.055 / 0.2785）。

#### 3.3 單純看 KC 氣味反應並未一致下降，且各葉表現異質

以 10⁻² IA 單獨比較各區反應（Fig. 3）：萼部 APL 反應幾乎歸零（Dunn's *P* = 0.0043 對 31 °C 對照；交互作用 *P* = 0.0064，Fig. 3A, C）。然而 KC 反應卻呈異質表現（Fig. 3B, D）：**α′ 葉反而顯著升高**（Sidak *P* = 0.0015 對 31 °C 對照、*P* < 0.0001 對 22 °C dTRPA1；交互作用 *P* = 0.000351）；**α 葉**在 31 °C 下高於對照（Dunnett's T3 *P* = 0.0132，交互作用 *P* = 0.057）；**γ 葉**在 31 °C 下低於對照（Dunn's *P* = 0.0141，但交互作用 *P* = 0.8082 不顯著）；萼部（交互作用 *P* = 0.2203）、β（*P* = 0.7845）與 β′（*P* = 0.1044）皆無顯著交互作用。

![Figure 3：24 h 過度活化後萼部 APL 反應近乎消失，但 KC 氣味反應於各葉區呈現異質變化](../../assets/bergmann2026-fig3.jpg)

<small>圖片出處：Bergmann, Tan, Greenin-Whitehead et al. *J Physiol* 604(7):3005–3031 (2026), Figure 3. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13039246/)。</small>

> **原圖說摘錄（Figure 3）：** Kenyon cell (KC) and anterior paired lateral neuron (APL) odour responses after adaptation to Kenyon cell overactivation. A, traces of responses to 5 s 10^-2 isoamyl acetate in APL > GCaMP6f in calyx (22°C top, 31°C middle). B, KC > jRGECO1a responses in calyx and five lobes. C, D, mean ΔF/F from (A, B). N (# hemispheres (# flies)): 6(6), 9(8), 11(11), 11(11) (calyx); 7(6), 11(10), 11(11), 10(10) (γ APL); 7(6), 11(10), 11(11), 11(11) (β, β′, γ KCs); 6(5), 11(10), 11(11), 11(11) (α, α′). Mean ± 95% CI.

**圖說中譯：** KC 過度活化適應後之 KC 與 APL 氣味反應。(A) 萼部 APL 對 5 秒 10⁻² IA 之反應曲線。(B) 萼部與五葉 KC 之反應曲線。(C–D) 5 秒氣味期間平均 ΔF/F。均值 ± 95% 信賴區間。

**解讀：**
1. **⚠️ 正文與原圖／統計表直接矛盾**：正文 p. 3014 寫 *"In γ KC axons, odour responses were lower in preheated dTRPA1 flies than preheated controls, but this difference was not significantly different from the difference in non-preheated flies (two-way ANOVA, **interaction P = 0.22**)."* 核對圖 3D 底部與 Table A3（p. 3025–3026），`P = 0.220`（0.2203）實為**萼部（calyx）**的交互作用 *P* 值，**γ 葉的交互作用 *P* 值為 `0.808`**（0.8082）！
2. **22 °C 下已見基準差異趨勢**：在 γ 葉（22 °C dTRPA1 均值約 0.22 vs 對照約 0.43，雖 Dunn's *P* = 0.1766 未達顯著）與萼部（*P* = 0.0604）可見 dTRPA1 轉殖基因在 22 °C 即有輕微下壓趨勢，這也解釋為何 γ 葉 31 °C 雖顯著低於對照（*P* = 0.0141），雙因子交互作用卻高達 0.808。

#### 3.4 KC 過度活化後在柄部顯著下調內源電壓門控鈉通道 Para

以 `para[FlpTag]` 搭配 `mb247-LexA > lexAop-FLP` 專一標定 KC 內源 Para 並以 `mb247-dsRed` 歸一化（31 °C 24 小時，`N = 37 (19)` 對照 vs `22 (11)` dTRPA1，Fig. 4）：空間分段分析顯示顯著基因型×區段交互作用（*P* < 0.0001），dTRPA1 組在柄部區段 6–10（段 6–9 皆 *P* < 0.0001、段 10 *P* = 0.0138）與水平葉段 15（*P* = 0.0334）顯著下降；整個柄部平均 Para 訊號由對照約 1.15 驟降至約 0.65（降幅逾 40%，非配對 *t* test *P* = 0.0002，Fig. 4E）。

![Figure 4：24 h 過度活化使 KC 柄部內源 Para 鈉通道表現顯著下降](../../assets/bergmann2026-fig4.jpg)

<small>圖片出處：Bergmann, Tan, Greenin-Whitehead et al. *J Physiol* 604(7):3005–3031 (2026), Figure 4. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13039246/)。</small>

> **原圖說摘錄（Figure 4）：** Kenyon cells (KCs) reduce expression of Para Na+ channels. A, schematic of FlpTag. B, example control and KC > dTRPA1 mushroom bodies labelled with Para-FlpTag (green) and dsRed (magenta). Scale bar = 25 µm. C, skeletonisation into 20 µm segments (vertical lobe not analysed). D, normalised GFP/dsRed ratio per segment after 24 h at 31°C (*P < 0.05, two-way RM ANOVA with Sidak's test). E, mean normalised GFP signal in peduncle (***P < 0.001, unpaired t test). N = 37(19) Ctrl, 22(11) dTRPA1. Mean ± 95% CI.

**圖說中譯：** KC 下調 Para 鈉通道表現。(A) FlpTag 細胞專一標記示意。(B) 對照與 KC>dTRPA1 之 Para-FlpTag（綠）與 dsRed（洋紅）最大投影（比例尺 25 µm）。(C) 20 µm 骨架分段示意（垂直葉未分析）。(D) 31 °C 24 h 後各區段歸一化 GFP/dsRed 比值。(E) 柄部平均訊號（*P* = 0.0002）。均值 ± 95% 信賴區間。

**解讀：**
1. **缺 22 °C 未預熱對照與垂直葉數據**：圖 4 全數在 31 °C 24 h 下測量，未提供 22 °C 基線對照（因此無法完全排除 `lexAop-dTRPA1` 基礎滲漏的影響）；此外垂直葉因背景相減異常被整體排除。
2. **未量測電生理放電**：作者於討論中承認，Para 螢光下降是否直接轉化為動作電位放電減少，需援引姊妹作 [[s-greenin-whitehead-2025-nachbac-kc-excitability]] 的膜片鉗證據，且萼部（樹突）幾乎不表現 Para，顯示另有非 Para 機制（如鈣通道或突觸輸入下降）貢獻萼部興奮性減弱。

#### 3.5 急性沉默 APL 揭露被遮蔽的 KC 興奮性大幅喪失

預熱 31 °C 24 h 後於 22 °C 成像並滴加 2 mM 組織胺急性沉默 `APL > Ort`（10⁻² IA，Fig. 5）：在對照組（無 dTRPA1），組織胺大幅拉升 KC 氣味反應（萼部 *P* = 0.0027、α *P* = 0.0008、β *P* = 0.0033、α′ *P* = 0.0006、β′ *P* < 0.0001；γ 邊緣 *P* = 0.052，Fig. 5C）。相對地，在 `KC > dTRPA1` 組，組織胺僅在 α（*P* = 0.0332）與 β（*P* = 0.0196）引起小幅上升，在萼部（*P* = 0.9874）、α′（*P* = 0.2754）、β′（*P* = 0.0915）與 γ（*P* = 0.964）均無顯著變化；且在加入組織胺去除 APL 抑制後，**`KC > dTRPA1` 組在全部六個腦區的氣味反應均極顯著低於對照組**（萼部 *P* = 0.0008、α *P* = 0.006、β *P* = 0.0004、α′ *P* = 0.0004、β′ *P* < 0.0001、γ *P* < 0.0001；六區組織胺×基因型交互作用皆顯著 *P* ≤ 0.0159）。

![Figure 5：組織胺急性阻斷 APL>Ort 揭露過度活化 KC 隱藏的興奮性大幅下降](../../assets/bergmann2026-fig5.jpg)

<small>圖片出處：Bergmann, Tan, Greenin-Whitehead et al. *J Physiol* 604(7):3005–3031 (2026), Figure 5. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13039246/)。</small>

> **原圖說摘錄（Figure 5）：** Removing inhibition from anterior paired lateral (APL) reveals hidden loss of excitation. A, schematic (KCs > GCaMP6f, dTRPA1; APL > Ort; 24 h at 31°C, imaged at 22°C ± histamine). B, traces to 5 s 10^-2 IA before (black) and after (orange) histamine in calyx, α, α′, γ. C, mean ΔF/F from (B). N = 12(11), 11(10) (calyx); 11(10), 10(9) (α, α′); 10(9), 10(9) (β, β′, γ). *P < 0.05, **P < 0.01, ***P < 0.001.

**圖說中譯：** 移除 APL 抑制揭露隱藏的興奮性喪失。(A) 實驗流程。(B) 滴加組織胺前（黑）與後（橘）對 10⁻² IA 之 KC 鈣反應曲線。(C) 全部六區平均 ΔF/F 與個體配對線。

**解讀：**
1. **α 與 β 葉仍保留殘餘 APL 抑制**：在 `KC > dTRPA1` 組中，組織胺於 α（*P* = 0.0332）與 β（*P* = 0.0196）仍造成顯著上升，與圖 2F–G（α 與 β 葉 APL 斜率下降最弱、未達 Dunn 顯著）高度吻合。
2. **圖 5 與圖 3 的基準差異**：在圖 5（`GCaMP6f`）滴組織胺之前，α′ 葉並未出現圖 3（`jRGECO1a`）的反應上升，且 γ 葉在滴組織胺前即已幾乎歸零（*P* < 0.0001），顯示不同指示劑或遺傳背景會微調兩股衝突力量的淨平衡。

#### 3.6 速率網路模型重現衝突適應的異質淨效應

在 2,000 KC＋24 PN＋1 APL 網路模型（Fig. 6）中，同時下調興奮權重（或提高閾值）與下調抑制權重（在參數熱圖上往「西南方」移動），依兩者縮放比例的角度不同，可分別產生淨反應「上升（圖 6D 星號 Incr）」「略降／近不變（α，灰柱約 2.7 vs 對照約 3.4）」「明顯下降（α′，灰柱約 1.4）」或「歸零（γ）」，並在將抑制歸零（模擬組織胺阻斷 APL）時於圖 6E 定性重現圖 5C 的各葉差異。

![Figure 6：2,000 KC＋APL 網路模型掃描參數空間重現衝突適應的異質淨效應](../../assets/bergmann2026-fig6.jpg)

<small>圖片出處：Bergmann, Tan, Greenin-Whitehead et al. *J Physiol* 604(7):3005–3031 (2026), Figure 6. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13039246/)。</small>

> **原圖說摘錄（Figure 6）：** Model network reproduces heterogeneous net effects of conflicting adaptations. A, schematic. B, C, heat maps of total KC activity to IA. Inhibitory gain, excitatory gain (B) and thresholds (C) were scaled relative to Abdelrahman et al. (2021) (n = 20 model instances × 30 trials). D, moving 'southwest' by different angles (stars); orange arrows = blocking APL. E, parameter shifts from (D) qualitatively reproduce Fig. 5C.

**圖說中譯：** 網路模型重現衝突適應之異質淨效應。(A) 模型示意。(B、C) 對 IA 之總 KC 活動熱圖（20 實例 × 30 試次）。(D) 沿不同角度同時下調興奮與抑制權重（星號），橘色箭頭示阻斷 APL。(E) 定性重現圖 5C 之異質效應。

**解讀：**
1. **⚠️ 圖 6 圖說把 `(B)` 與 `(C)` 寫反**：原圖橫軸清楚標示 **B 為 `Threshold scaling`**、**C 為 `Exc. weight scaling`**，但圖說卻寫成 `excitatory gain (B) and thresholds (C)`。
2. **模型僅作定性存在性證明**：圖 6D 的四顆星號為人工挑選參數點（抑制權重統一縮至 ~0.35，興奮權重分別取不同值），且模型把 APL 回饋寫成依賴「經 PN→KC 突觸權重 $w_{ij}$ 加權後的總輸入」（不依賴 KC 放電率），並將「APL 輸入下降」與「APL 輸出下降」合併於單一參數 `α`，因此無法區分突觸前／突觸後位置，也無法動態模擬 KC 放電下降對 APL 的二次回饋。

### 四、討論

- **局部恆定 vs 網路恆定的活體實證（強證據）**：CRTC::GFP、雙色氣味斜率、Para-FlpTag 與 `APL > Ort` 組織胺阻斷四路證據環環相扣，有力證明 24 小時過度活化 KC 會同步誘發「KC 降興奮」與「APL 降敏」兩套互相抵銷的適應。
- **機制尚未完全定位（中等證據）**：APL 降敏發生在突觸前（KC→APL 囊泡釋放減少）還是突觸後（APL 的 nAChR 或鈣通道減少）尚未區分；KC 興奮性下降在柄部與 Para 減少相符，但萼部幾乎無 Para，顯示另有突觸輸入或鈣通道機制未明。
- **是否屬病理性超常適應與排除「解剖空窗二階反彈」（合理保留）**：作者在討論末節專門反駁「移除 31 °C 後至記錄前 10–15 分鐘解剖空窗期內發生二階反彈適應」假說（依據為 24 h 結束當下 APL 的 CRTC 已回基準且前作 Apostolopoulou & Lin 2020 顯示 KC 不對 APL 沉默適應），並提出連續 24 小時 31 °C `dTRPA1` 屬於演化上未曾遭遇的超生理干擾（類比 [[s-jovanoski-2023-reward-seeking-despite-punishment]] 的超刺激獎賞），未必代表自然變異下的恆定規則。

### 五、問題與限制

1. **零行為與學習記憶測試、零電生理記錄**：全篇未檢驗 24 小時衝突適應後的果蠅其嗅覺學習或相似氣味辨別是否受損（儘管兩股適應看似在總鈣訊號上抵銷，單顆 KC 層級的稀疏度或去相關可能已改變），亦未做膜片鉗驗證放電或突觸電流。
2. **實驗設計與統計偏誤風險**：(a) **非盲測與樣本排除風險**：除圖 5 事後解剖外，功能鈣成像（圖 1–3）均非盲測且由人工圈選 ROI，全篇無隨機分派與事前樣本數估算，亦未報告依「無氣味反應／訊號過低」排除的各組樣本數（在 31 °C dTRPA1 組原本反應即近歸零，恐致選擇偏誤）；(b) **偽重複（pseudoreplication）**：圖 1–5 皆以半腦數作為 N，但僅對 CRTC::GFP 檢驗左右半腦無相關，未對鈣成像與 Para-FlpTag 做同樣檢驗；(c) **極端干擾與基線缺口**：24 小時 31 °C 遠超自然氣味刺激，圖 4 與圖 5 均缺 22 °C 未預熱對照，且圖 4 排除全部垂直葉數據與 3 筆離群值。
3. **本庫稽核出之單篇自身不一致與筆誤（共 11 項）**：
   - (a) **正文 p. 3014 引錯交互作用 *P* 值**：將萼部 `P = 0.22` 誤植為 γ 葉（γ 葉於圖 3D 與 Table A3 實為 `P = 0.808`）；
   - (b) **圖 6 圖說對調 `(B)` 與 `(C)`**：原圖 B 為 Threshold scaling、C 為 Exc. weight scaling，圖說寫反；
   - (c) **Table A3 圖 2 編號全線前移兩格**：將圖 2D–J 錯標為 `2B–2H`；
   - (d) **圖 2 圖說樣本數筆誤**：β/γ 葉第二組誤印為 `11 (1)`（實為 `11 (10)`）；
   - (e) **圖 2D 圖說顏色與原圖不符**：圖說稱 `data (blue)`，原圖實為紫紅色；
   - (f) **圖 2D 實測與模擬樣本數不一**：圖說寫實測 `n = 222` lobes，但同段圖說與方法節皆寫模擬用 `220 samples`；
   - (g) **Table A1 漏列 Figure 3**（第一列僅寫 `1, 2`）；
   - (h) **Table A3 星號誤標**：Fig. 3D `Alpha` Welch's ANOVA `P = 0.0163` 誤標為 `**`（應為 `*`）；
   - (i) **Hallem & Carlson (2011) 年份誤植**：Methods p. 3009、Results p. 3017 與 References p. 3029 全數誤植為 2011（實為 2006）；
   - (j) **附錄與正文多處拼字筆誤**：Fig. A1/A2 圖說 `101 3-octanol`（應為 `10^-1`）、Table A3 Fig. 1J `CRTL`、p. 3010 多餘字元 `inactive, C on the timescale`、Fig. 1F/H/K 與 Fig. 5A 多處將 `dTRPA1` 漏寫為 `dTRPA`。

### 六、未來

- **論文自陳方向**：區分 APL 降敏的突觸前／突觸後分子機制、解析萼部非 Para 依賴的興奮性下降機制，以及比較自然生理變異與極端人工干擾下的恆定邊界條件（對癲癇與人工神經網路設計具啟示）。
- **本庫關注的後續**：直接與同日收錄之同實驗室姊妹作 [[s-greenin-whitehead-2025-nachbac-kc-excitability]] 並讀（該篇證實 `NaChBac` 同樣透過下調 `Para` 降低 KC 興奮性並阻斷嗅覺學習），並補入 [[e-apl-neuron]] 作為庫內首篇系統驗證 APL 恆定可塑性之來源。
- **尚未被回答的問題**：(1) 經過 24 小時 KC 過度活化與衝突適應後，果蠅在 [[s-lin-2014-apl-sparse-decorrelation]] 的相似氣味辨別學習作業上表現如何？(2) 若改採間歇性自然高濃度氣味暴露 24 小時，APL 是否仍採取局部降敏而非網路恆定增強？

---

## 相關

- [[numbers]] — 登記 CRTC NLI、7 氣味雙色斜率、Para-FlpTag 柄部降幅與 `APL>Ort` 組織胺阻斷統計
- 實體：[[e-apl-neuron]]、[[e-kenyon-cell]]、[[e-mushroom-body]]、[[e-dtrpa1]]、[[e-ok107-gal4]]、[[e-gcamp]]、[[e-hallem-carlson-2006]]
- 概念：[[c-sparse-coding]]、[[c-connectome-model]]
- 相關來源：[[s-lin-2014-apl-sparse-decorrelation]]、[[s-chen-2026-sleep-sk-pattern-separation]]、[[s-charonitakis-2026-dishabituation-circuit]]、[[s-jovanoski-2023-reward-seeking-despite-punishment]]
- 待開頁面：`e-vt43924`、`e-para-flptag`、`e-ort-histamine`、`e-crtc-gfp`、`c-homeostatic-plasticity`

## 出處

Bergmann, G. A., Tan, M. W., Greenin-Whitehead, K., Fischer, P. J., Cozens, T. C., & Lin, A. C. (2026). Conflicting adaptations in an inhibitory feedback circuit. *The Journal of Physiology*, 604(7), 3005–3031. https://doi.org/10.1113/JP290394

本篇為 CC BY 4.0 開放取用文章（© 2026 The Author(s), *The Journal of Physiology* published by John Wiley & Sons Ltd on behalf of The Physiological Society），圖片依授權標明出處重製。全文見 https://pmc.ncbi.nlm.nih.gov/articles/PMC13039246/ 。
