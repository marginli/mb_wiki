---
title: "Ectopic sodium channel expression decreases excitability of Drosophila Kenyon cells"
citation: "The Journal of Physiology 603(19), 5565–5612 (2025). doi: 10.1113/JP288790 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12487611/)"
created: 2026-12-22
updated: 2026-12-22
tags: [source, active, mb-learning]
confidence: high
---

<!-- 本機 PDF：papers/2025-Ectopic%20sodium%20channel%20expression%20decreases%20excitability%20of%20Drosophila%20Kenyon%20cells.pdf -->

# Ectopic sodium channel expression decreases excitability of *Drosophila* Kenyon cells

**異位表現細菌鈉通道反而降低果蠅 Kenyon 細胞的興奮性**

| 項目 | 內容 |
|---|---|
| 出處 | The Journal of Physiology 603(19), 5565–5612 (2025). doi: 10.1113/JP288790 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12487611/) |
| 日期 | 收稿 2025-02-22；修訂接受 2025-07-16；線上先行 2025-08-16；刊期 2025 |
| 通訊作者 | Andrew C. Lin，andrew.lin@sheffield.ac.uk（英國雪菲爾大學） |
| 作者 | 共 8 人：Katie Greenin-Whitehead、Eyal Rozenfeld\*、Anthony Moreno-Sanchez\*、Melissa W. Tan\*、Kurtulus Kullu、Jessica Ausborn†、Moshe Parnas†、Andrew C. Lin（\*共同第二作者、†共同資深貢獻） |
| 機構 | University of Sheffield（英國）；Tel Aviv University（以色列）；NYU Langone Medical Center、Drexel University College of Medicine、University of Central Florida（美國） |
| 資料庫 | 鈣成像程式碼：<https://github.com/aclinlab/calcium-imaging>；電生理程式碼：<https://github.com/aclinlab/greenin-whitehead-et-al>；房室模型程式碼：<https://github.com/AusbornLab/KC_NaChBac_Model>；原始數據為線上 Dataset S1 |
| 補充資料 | 附錄圖 A1–A8 與附錄表 A1–A3（含完整基因型與精確統計 *P* 值）皆印於本機 48 頁 PDF 內；線上另有 Dataset S1 與同儕審查紀錄（未下載） |
| 編輯／審查 | Handling Editor: Nathan Schoppa |

> **授權聲明**：**本篇為 CC BY 開放取用**（© 2025 The Author(s), *The Journal of Physiology* published by John Wiley & Sons Ltd on behalf of The Physiological Society，Creative Commons Attribution License），圖片依授權標明出處即可自由使用與重製。本庫 PDF 仍不進 git，全文見 PMC12487611。

---

## 為什麼重要

在果蠅神經科學中，源自嗜鹽細菌的慢失活電壓門控鈉通道 **NaChBac** 長期被當成「持續過度活化神經元」的標準遺傳工具（本庫如 [[s-lin-2021-creba-crebb-dal-gating]] 即曾在 DAL 神經元表現 NaChBac 宣稱提高興奮性並降低 LTM 門檻）。然而本篇提出一記極具份量的方法學與生理學警訊：在果蠅蕈狀體 [[e-kenyon-cell|Kenyon 細胞]]（KC）中異位表現 NaChBac，**結果竟然與預期完全相反——不但沒有提高放電，反而幾乎全面壓滅動作電位、下調內源電壓門控鈉通道 Para、降低氣味鈣反應並損害嫌惡嗅覺學習。**

對本庫而言，本篇在三個層面帶來關鍵補強：
- **離子通道恆定補償的活體雙重機制**：結合活體膜片鉗、`Para-FlpTag` 內源蛋白標記與 FlyWire 單細胞房室模型，證實 NaChBac 同時透過「去極化阻斷」與「下調動作電位起始區（SIZ）內源鈉通道 Para」雙重路徑抑制放電。模型亦預測 NaChBac 具雙相劑量效應（低電導略增興奮、高於約 0.175 mS/cm² 反抑放電），解釋了文獻中 NaChBac 行為結果彼此相反的謎團。
- **軸突／樹突鈣反應與胞體放電／學習的分離**：以成蟲專一誘導系統（`GAL80^ts` 與生長素誘導 AGES）表現 NaChBac 4 天後，軸突與樹突的氣味鈣反應恢復正常，但胞體放電、胞體稀疏化與嫌惡學習均未恢復。這說明突觸前鈣流入本身不足以支撐正常嗅覺學習，且發育期表現會把鈣恆定設定點鎖死在低檔。
- **與姊妹作 [[s-bergmann-2026-conflicting-adaptations-kc-apl]] 互為基礎**：兩篇出自同一實驗室，共同證實 KC 面臨過度去極化或鈉內流時會主動下調內源 Para；本篇圖 A4 亦直接驗證 [[e-r13f02]]（`R13F02-GAL4`）與 [[e-ok107-gal4]] 在**每半球**皆標記約 2,000 顆 KC。

---

## 論文摘要（原文與中譯）

> Neurons stabilize their physiological properties in part by homeostatic compensation between different ion channel conductances. However, little is known about this process in the central brain in vivo. We studied this problem in Kenyon cells, the third-order olfactory neurons in the fruit fly *Drosophila* that store olfactory associative memories. We investigated whether Kenyon cells regulate their excitability homeostatically by testing how their activity is affected by ectopic expression of the bacterial voltage-gated sodium channel NaChBac, a manipulation previously reported to increase neuronal excitability in other systems. Surprisingly, NaChBac expression decreases Kenyon cell excitability. Whether expressed constitutively (throughout development) or only in the adult, NaChBac expression in Kenyon cells suppresses Kenyon cell spiking, reduces odour-evoked calcium influx, and prevents olfactory aversive conditioning. However, odour-evoked calcium influx in Kenyon cell axons and dendrites (but not somata) is normal after 4-day adult-only NaChBac expression (but not 2-day adult-only or constitutive expression), suggesting limited homeostatic regulation of calcium influx that is prevented by developmental NaChBac expression. NaChBac expression also decreases expression of endogenous voltage-gated sodium channels (Para) in the spike initiation zone, suggesting homeostatic regulation of sodium influx. Indeed, a compartmental model best fits the data when the exogenous NaChBac conductance is accompanied by a decrease in endogenous sodium conductance. These results suggest that manipulating neuronal activity with ion channels can have unexpected effects depending on compensatory plasticity.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 神經元部分藉由不同離子通道電導之間的恆定補償來穩定自身的生理特性。然而，我們對於完整活體中樞腦內此過程的運作所知甚少。我們在果蠅的 Kenyon 細胞——儲存嗅覺聯結記憶的三級嗅覺神經元——中研究此問題。我們藉由異位表現細菌電壓門控鈉通道 NaChBac（一種過去在其他系統中被報告可提高神經元興奮性的操弄），檢驗 Kenyon 細胞是否會以恆定方式調控自身興奮性。令人意外的是，表現 NaChBac 反而降低 Kenyon 細胞的興奮性。無論是在發育全程持續表現或僅於成蟲期表現，在 Kenyon 細胞表現 NaChBac 皆會壓抑動作電位放電、降低氣味誘發的鈣離子內流，並阻斷嫌惡嗅覺制約。然而，僅於成蟲期表現 NaChBac 4 天後（但非 2 天或發育全程表現），Kenyon 細胞軸突與樹突（而非細胞體）的氣味誘發鈣內流恢復正常，顯示存在受限的鈣內流恆定調控，而發育期表現 NaChBac 會阻止此調控。表現 NaChBac 亦會降低動作電位起始區的內源電壓門控鈉通道（Para）表現量，提示鈉離子內流受到恆定調控。確實，當外源 NaChBac 電導伴隨內源鈉電導下降時，房室模型最能擬合實驗數據。這些結果顯示，以離子通道操弄神經元活動可能會因補償性可塑性而產生非預期效果。

---

## 科普文

想像你替一台老式收音機換裝了一顆號稱「訊號超強、開了就關不掉」的外掛放大器（細菌鈉通道 NaChBac），原本期待喇叭音量大增，結果一插上電，收音機不但沒有變大聲，反而幾乎啞巴了。拆開一看才發現兩件事：第一，這顆外掛放大器持續灌進去的直流電把原本的發聲零件卡死了；第二，收音機內建的保護電路偵測到電流太猛，乾脆把原廠的開關零件（果蠅內源鈉通道 Para）大量拆掉。

**這篇研究揭露了神經科學常用工具 NaChBac 在果蠅記憶中樞「蕈狀體」裡完全相反的真實效果。** 過去許多研究把細菌鈉通道 NaChBac 放進果蠅或哺乳類神經元裡，想藉它緩慢關閉的特性製造長達數百毫秒的去極化波，讓神經元更興奮；但文獻裡偶爾會出現表現 NaChBac 卻像把神經元關靜音一樣的矛盾行為。作者直接在果蠅負責氣味記憶的 Kenyon 細胞（KC）裡做活體電生理記錄、鈣離子螢光成像與嗅覺學習測驗，發現不論從發育期就表現，還是成年後才用植物荷爾蒙（生長素）開關打開 2 天或 4 天，**KC 都幾乎發不出正常的動作電位，果蠅的嫌惡氣味學習也跟著明顯受損或歸零**（軸突與樹突的鈣成像另以溫度開關驗證）。

為什麼原本該讓人興奮的鈉通道反而讓細胞啞火？作者找到兩層原因。第一層是**活體恆定補償**：用基因螢光標記直接量果蠅唯一一種內源電壓門控鈉通道 Para，發現在 KC 發射電訊號的起點（柄部起始區），Para 蛋白量大幅下滑，殘存的動作電位也變得更矮、上升更慢，但負責讓電位恢復平靜的鉀通道電流卻沒變。第二層是**去極化阻斷**：作者依據電子顯微鏡接線圖重建出一顆精細的 KC 電腦模型，發現 NaChBac 過強的電流一方面會讓內源鈉通道卡在失活狀態，另一方面也必須同步調降內源 Para 通道量，才能完整重現真細胞的放電曲線。更重要的是，模型顯示 **NaChBac 在低劑量時確實會微微提高興奮性，一旦超過臨界量就會反轉成壓抑放電**——一舉解開過去不同實驗室做出相反結果的矛盾。

整篇研究還有一個更精巧的發現：如果只在成蟲期打開 NaChBac **4 天**（而不是 2 天或發育全程），KC 樹突與軸突末梢聞到氣味時的鈣離子反應竟然奇蹟似地**恢復正常**了，但細胞體依然安靜、動作電位依然發不出來、學習依然受損！這代表成年 KC 能在突觸區局部調高鈣流入來補償，但如果在發育期就表現 NaChBac，這種補償機制就會被永久「鎖死」；同時也證明**光靠突觸末梢鈣濃度正常，還不足以讓果蠅學會氣味記憶**。

對讀這篇論文的人來說，最該記住的一點是：**以後看到任何論文用 NaChBac 宣稱「過度活化某群神經元」卻沒有附電生理驗證時，都必須打上一個大問號**——因為細胞自身的恆定補償與通道表現量高低，完全可能把原本的「油門」變成「煞車」。

---

## 專業文

### 一、概述

- **主要問題**：在完整活體中樞腦的果蠅 Kenyon 細胞（KC）中異位表現原核慢失活電壓門控鈉通道 NaChBac 時，KC 會如何透過離子通道恆定可塑性回應？這種回應對動作電位放電、氣味鈣反應、族群稀疏編碼與嫌惡嗅覺學習造成何種後果？
- **重要性**：NaChBac 被廣泛用作果蠅與哺乳類的「慢性興奮工具」，卻在多篇果蠅行為研究中呈現與「沉默神經元」一致的矛盾結果（Luan et al., 2006；Flood et al., 2014；Alphen et al., 2021）。本篇提供從單細胞膜片鉗、多區雙光子成像、行為學習、`Para-FlpTag` 蛋白定量到 FlyWire 單細胞房室模型的完整機轉解析，對所有使用 NaChBac 推論神經元「過度活化」的文獻（包含本庫 [[s-lin-2021-creba-crebb-dal-gating]]）構成直接的方法學警訊。
- **發表當時的領域現狀（2025 年）**：已知果蠅運動神經元會依突觸興奮高低反向調節唯一內源鈉通道 *para*（Mee et al., 2004），而 Andrew Lin 團隊先前已建立果蠅蕈狀體作為活體恆定可塑性模型（Apostolopoulou & Lin, 2020）。然而中樞腦活體內「外源離子通道誘導內源離子通道補償」的因果證據仍稀缺，且過去少有研究同步對照胞體放電、軸突／樹突鈣反應與學習行為。

### 二、方法

```mermaid
flowchart TD
    A["表現 NaChBac 於 KC<br/>1) 全程發育：mb247-GAL4 \ R44E04-LexA>GAL80（γKC）或 R13F02-GAL4（全 KC）<br/>2) 成蟲專一 2 d / 4 d / 8 d：tubP-GAL80^ts（18→31 °C）或 AGES（10 mM auxin）"] --> B["活體全細胞膜片鉗（2–4 日齡, 25 °C）<br/>電流鉗 −40 至 +100 pA（10 pA 步階）<br/>電壓鉗 −100 至 +30 mV（排除 Rin < 0.8 GΩ）"]
    A --> C["雙光子鈣成像（910 nm, GCaMP6f）<br/>1) 萼部與五葉軸突（10^-2 IA）<br/>2) 胞體層活動圖（7 氣味：稀疏度 SP 與相關）"]
    A --> D["單蠅嫌惡嗅覺學習（醋 1:100 vs 空氣）<br/>2 min 前測 → 1 min 醋＋電擊 → 2 min 後測<br/>僅用 AGES（因 GAL80^ts 升溫後果蠅不愛走動）"]
    A --> E["Para-FlpTag 內源鈉通道定量<br/>para[FlpTag]/+; mb247-dsRed, lexAop-FLP; mb247-LexA<br/>24 段骨架定量 SIZ／柄部（10 段均值）"]
    B --> F["FlyWire γKC 房室模型<br/>cell ID 720575940606954507<br/>逐細胞擬合 NaT/NaP/Ks/NaChBac 電導"]
```

- **遺傳操弄與成蟲專一誘導**：全程表現以 `mb247-GAL4` 搭配 `R44E04-LexA > lexAop-GAL80` 限於 γ KC（Fig. 1），或以全 KC 驅動 `R13F02-GAL4`（[[e-r13f02]]，圖 A4 確認與 [[e-ok107-gal4]] 同標約 2,000 顆 KC）。成蟲專一誘導採兩套獨立系統：(1) `tubP-GAL80^ts`（18 °C 飼養、羽化後移至 31 °C 2/4/8 天）；(2) 生長素誘導系統 AGES（`AtTIR1-T2A-AID-GAL80-AID`，於 25 °C 餵食含 10 mM NAA 鉀鹽食物 2 或 4 天，避免溫度變化）。
- **活體全細胞膜片鉗**：2–4 日齡果蠅、9–15 MΩ 電極、−60 mV 維持電位、50 kHz 取樣／1 kHz 低通濾波；**排除輸入電阻 `R_in < 0.8 GΩ` 之細胞**（被排除點仍附於圖 A1、A3）。快內向電流（反映未鉗制動作電位）取自電壓步階最後 400 ms；穩態外向電流取自最後 100 ms 扣除滲漏與殘餘 NaChBac 電流。
- **雙光子鈣成像與稀疏度**：910 nm 雷射，**實驗者非盲測**；軸突／樹突以 10⁻² IA 5 s 脈衝量測，胞體層以 7 種氣味（IA、OCT、BA、EB、ACV、dDL、MCH）計算像素層級族群稀疏度（[[c-population-sparseness]]，Vinje & Gallant 2000 公式）與成對氣味 Pearson 相關。
- **單蠅嗅覺學習**：於透明長條室追蹤單隻果蠅，前測 2 min 決定對 1:100 蘋果醋 vs 空氣（`Ø`）之天真偏好，休息 2 min 後以醋配對電擊 1 min，再 2 min 後測 2 min，以「偏好醋決策百分比的變化（Decision changes %，負值代表習得逃避）」量化。
- **房室模型**：取自 FlyWire 連結體之 γ KC 形態（`720575940606954507`），區分胞體、樹突、動作電位起始區（SIZ）與軸突，納入瞬時鈉（NaT）、持續鈉（NaP）、延遲整流鉀（Ks，Günay 2015）與基於 HEK293 數據擬合的 Hodgkin–Huxley NaChBac 模型（Strege 2023）。

### 三、結果

#### 3.1 全程表現 NaChBac 壓滅 γ KC 放電、誘發慢內向電流並壓低氣味鈣反應

NaChBac-GFP 廣泛表現於 KC 胞體、萼部與全部五葉（Fig. 1A）。在 γ KC 活體膜片鉗中，NaChBac 幾乎完全壓滅動作電位（最大放電率大幅下降，Mann–Whitney *P* = 0.000583，`n = 7, 7`，Fig. 1B, D, E），但不改變輸入電阻（*P* = 0.209，Fig. 1F, G）。5/7 顆 NaChBac 細胞呈現持續 >100 ms 的慢去極化「NaChBac 電位」與慢內向電流（對照 0/7 與 0/4；絕對峰值 −124.0 ± 162.6 pA vs 對照 −7.0 ± 5.0 pA，但圖 1I 峰值電流密度 Mann–Whitney *P* = 0.0727 未達 0.05，Fig. 1C, H, I）。雙光子鈣成像確認 γ KC 氣味反應在萼部（*P* = 0.000155，`n = 8(8), 8(8)`）與葉部（*P* < 0.01，`n = 9(8), 11(8)`）皆大幅下降（Fig. 1J）。

![Figure 1：全程表現 NaChBac 壓抑 γ KC 放電並降低氣味鈣反應](../../assets/greenin2025-fig1.jpg)

<small>圖片出處：Greenin-Whitehead, Rozenfeld, Moreno-Sanchez et al. *J Physiol* 603(19):5565–5612 (2025), Figure 1. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12487611/)。</small>

> **原圖說摘錄（Figure 1）：** NaChBac expression decreases Kenyon cell excitability and odour responses. A, confocal Z-projections of R13F02>NaChBac-GFP (scale bar 50 µm). B–C, current-clamp (−40 to +100 pA) and voltage-clamp (−100 to +30 mV) traces of γ KCs. D–G, spike rate, max spike rate (***P < 0.001), median membrane potential, input resistance (n = 7, 7). H–I, peak slow inward current density (n = 4, 7; absolute −7.0 ± 5.0 vs −124.0 ± 162.6 pA). J, GCaMP6f responses of γ KCs to 5 s IA in calyx (n = 8, 8; ***P < 0.001) and lobe (n = 9, 11; **P < 0.01).

**圖說中譯：** 表現 NaChBac 降低 KC 興奮性與氣味反應。(A) `R13F02>NaChBac-GFP` 共軛焦投影。(B–C) γ KC 電流鉗與電壓鉗例圖。(D–G) 放電率、最大放電率（*P* = 0.000583）、膜電位與輸入電阻。(H–I) 慢內向電流密度峰值。(J) γ KC 萼部與葉部對 IA 之鈣反應。

**解讀：**
1. **圖 1I 慢內向電流密度在統計上不顯著（*P* = 0.0727）**：雖 5/7 顆 NaChBac 細胞出現明顯慢電流，但組內變異極大（SD 162.6 pA 超過均值 124.0 pA）且對照組僅 n = 4，因此圖 1I 未標星號（Table A3 明載 *P* = 0.0727 ns）。
2. **圖 1A 與圖 1B–J 使用不同驅動品系**：圖 1A 展示的是全 KC `R13F02-GAL4`，但圖 1B–J 實測的是 γ KC 專一（`mb247-GAL4` ＋ `R44E04-LexA > GAL80`）。

#### 3.2 軸突／樹突鈣反應在全程與成蟲 2 天組下降，但在成蟲 4 天組恢復正常

在全 KC（`R13F02-GAL4`）測試 **7 種**時程條件（Fig. 2E；加上圖 A6 的 8 天 `GAL80^ts` 共 8 種）：全程發育表現（混合效應主效應 `****`）、`GAL80^ts` 成蟲 2 天（`****`）、AGES 成蟲 2 天（`**`）、全程發育再於 31 °C 4 天（`***`）以及 4 日齡成蟲僅於最後 2 天開啟 `GAL80^ts`（`***`）均顯著壓低萼部與五葉的氣味鈣反應。**唯獨成蟲專一表現 4 天（無論 `GAL80^ts` 或 AGES，以及圖 A6 的 8 天）與對照無顯著差異（ns，Fig. 2D–E）**，排除年齡與溫度本身影響，指向成蟲期 2→4 天間發生受發育期「鎖定（lock-in）」限制的局部鈣補償。

![Figure 2：全程與成蟲 2 天表現 NaChBac 降低軸突／樹突氣味鈣反應，但成蟲 4 天組恢復正常](../../assets/greenin2025-fig2.jpg)

<small>圖片出處：Greenin-Whitehead, Rozenfeld, Moreno-Sanchez et al. *J Physiol* 603(19):5565–5612 (2025), Figure 2. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12487611/)。</small>

> **原圖說摘錄（Figure 2）：** Odour-evoked calcium influx is reduced by constitutive or 2-d, but not 4-d, NaChBac expression. A, constitutive R13F02>NaChBac across calyx and five lobes. B–C, schematics of GAL80^ts and AGES (AID-GAL80 + auxin). D, 2-d vs 4-d adult-only expression via GAL80^ts or AID-GAL80. E, summary of mixed-effects model mean difference (NaChBac − Control, ± 95% CI) across all lobes.

**圖說中譯：** 全程或成蟲 2 天（而非 4 天）表現 NaChBac 降低氣味鈣內流。(A) 全程表現於萼部與五葉之鈣反應。(B–C) `GAL80^ts` 與 AGES 示意。(D) 2 天與 4 天成蟲專一表現結果。(E) 混合效應模型跨腦區均值差異總覽。

**解讀：**
1. **單葉事後比較並不一致**：如 2 天 `GAL80^ts` 在萼部（*P* = 0.176 ns）、α′（0.999 ns）與 α（0.228 ns）未達事後顯著（β′ 則達 `*** P = 0.000407`），但在整體混合效應主效應高度顯著（`****`）；作者據此聚焦於跨腦區整體效應而非單葉差異。

#### 3.3 成蟲 2 天與 4 天表現 NaChBac 皆同樣壓滅動作電位

以 AGES 於成蟲表現 2 天或 4 天進行全 KC 活體膜片鉗（Fig. 3）：與軸突／樹突鈣恢復相反，**2 天與 4 天組皆極顯著壓抑動作電位放電**（Kruskal–Wallis *P* < 0.0001；2 d `***`、4 d `**`，`n = 15, 9, 11, 9`，Fig. 3A–B），輸入電阻無差異（*P* = 0.138，Fig. 3C–D），兩組皆有 100% 細胞呈現慢內向電流（8/8 與 7/7，峰值密度 *P* < 0.0001，Fig. 3E–F）與 NaChBac 電位（9/9 與 9/9），且 2 d、4 d 與全程組在誘發電流、平均去極化與衰減時間常數上皆無顯著差異（*P* = 0.269、0.231、0.519，Fig. 3G–J）。

![Figure 3：成蟲專一表現 NaChBac 2 天與 4 天皆顯著壓抑 KC 動作電位放電](../../assets/greenin2025-fig3.jpg)

<small>圖片出處：Greenin-Whitehead, Rozenfeld, Moreno-Sanchez et al. *J Physiol* 603(19):5565–5612 (2025), Figure 3. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12487611/)。</small>

> **原圖說摘錄（Figure 3）：** Adult-only NaChBac expression decreases Kenyon cell excitability. A–B, spike rate and max spike rate for 2 d and 4 d AID-GAL80 (n = 15, 9, 11, 9; ***P < 0.001, **P < 0.01). C–D, median membrane potential and input resistance (n = 15, 8, 11, 9 for D). E–F, peak slow inward current density (n = 15, 8, 11, 7). G–J, current to induce NaChBac potential, mean depolarization, normalized NaChBac current traces and decay time constant.

**圖說中譯：** 成蟲專一表現 NaChBac 降低 KC 興奮性。(A–B) 2 天與 4 天組放電率與最大放電率。(C–D) 膜電位與輸入電阻。(E–F) 慢內向電流密度峰值。(G–J) NaChBac 電位誘發電流、平均去極化、歸一化電流波形與衰減時間常數。

**解讀：**
1. **直接否定「4 天組是放電恢復」的假說**：4 天組雖有個別細胞偶發放電（圖 3B 均值略高於 2 天組但 ns），但多數細胞仍為零放電，圖 A7 的主成分分析亦確認 2 天與 4 天組在電生理空間中無顯著分離。

#### 3.4 胞體層氣味鈣反應在全部五組（含成蟲 4 天）皆變弱且更稀疏

記錄 KC 胞體層對 7 種氣味的活動圖（Fig. 4）：與軸突／樹突不同，**全部五種條件（含 4 天 `GAL80^ts` 與 4 天 AGES）的胞體平均 ΔF/F 均顯著下降**（`*` 至 `***`，Fig. 4F–G），且族群稀疏度（[[c-population-sparseness]]）在全部五組均顯著上升（`*` 至 `****`，Fig. 4C），氣味間相關在其中四組顯著下降（唯 4 天 AGES 為邊緣 *P* = 0.10，Fig. 4D–E）。

![Figure 4：全部五種 NaChBac 表現條件皆降低 KC 胞體氣味反應並提高族群稀疏度](../../assets/greenin2025-fig4.jpg)

<small>圖片出處：Greenin-Whitehead, Rozenfeld, Moreno-Sanchez et al. *J Physiol* 603(19):5565–5612 (2025), Figure 4. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12487611/)。</small>

> **原圖說摘錄（Figure 4）：** NaChBac expression increases sparseness of Kenyon cell odour responses. A–B, schematics and example soma activity maps to IA (scale bar 10 µm). C, mean population sparseness across 7 odours. D–E, pairwise inter-odour correlation matrices and means (4-d AID-GAL80 P = 0.10). F–G, mean soma ΔF/F traces and quantification (n = 10–22 hemispheres).

**圖說中譯：** 表現 NaChBac 提高 KC 氣味反應稀疏度。(A–B) 五組時程與胞體活動圖例。(C) 七氣味平均族群稀疏度。(D–E) 氣味間相關矩陣與均值。(F–G) 胞體平均 ΔF/F 曲線與定量。

**解讀：**
1. **附錄統計表 Table A3 誤標圖號與星號**：Table A3（p. 5602）把圖 4 三格全數錯位（`4D` Correlation 實為 `4E`、`4E` Sparseness 實為 `4C`、`4F` Average odour response 實為 `4G`），且圖 4C 全程組稀疏度原圖標 `***`，但 Table A3 實為 `P = 0.00188 **`。
2. **胞體與軸突的脫鉤指向局部鈣通道補償**：4 天組的胞體反應與放電均未恢復，唯獨軸突／樹突鈣反應恢復（Fig. 2），有力支持補償發生在突觸神經氈區（例如 Cacophony 鈣通道）而非上游 PN 輸入或胞體興奮性。

#### 3.5 無論全程、成蟲 2 天或 4 天表現 NaChBac 皆損害嫌惡嗅覺學習

在單蠅醋 vs 空氣嫌惡制約中（Fig. 5）：全程表現組完全喪失學習（決策變化中位數近 0%，與 0 無顯著差異；顯著低於兩組單親本對照，*P* = 0.000445 / `***`，`n = 124[9], 109[7], 140[10]`，Fig. 5A–B）。成蟲 AGES 2 天（`P = 0.002102, **`）與 4 天（`**`）組的學習亦顯著低於對照，但仍保留顯著負向偏離 0（即習得逃避）的殘餘學習（`#`，`n = 119[8], 61[5], 120[10], 133[10]`，Fig. 5D–E；註：方法節與正文以正值敘述學習，但圖 5B/5E 實際將縱軸反轉以負值繪製）。所有組別對醋的天真偏好均顯著高於 50% 且組間無差異（Fig. 5C, F）。

![Figure 5：全程與成蟲 2/4 天表現 NaChBac 皆顯著損害單蠅嫌惡嗅覺學習（天真氣味偏好正常）](../../assets/greenin2025-fig5.jpg)

<small>圖片出處：Greenin-Whitehead, Rozenfeld, Moreno-Sanchez et al. *J Physiol* 603(19):5565–5612 (2025), Figure 5. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12487611/)。</small>

> **原圖說摘錄（Figure 5）：** NaChBac expression prevents olfactory learning. A–C, constitutive R13F02>NaChBac single-fly trajectories, decision changes (%, ***P < 0.001, n = 124[9], 109[7], 140[10]) and naive vinegar preference (ns). D–F, adult-only AGES 2 d and 4 d (n = 119[8], 61[5], 120[10], 133[10]; **P < 0.01; # significantly different from 0 or 50).

**圖說中譯：** 表現 NaChBac 阻斷嗅覺學習。(A–C) 全程表現之單蠅軌跡、決策變化與天真偏好。(D–F) 成蟲 AGES 2 天與 4 天組。

**解讀：**
1. **單氣味非雙向範式，且缺乏 `GAL80^ts` 行為驗證**：本篇使用「醋 vs 空氣」單氣味單蠅範式，與庫內主流雙氣味互惠 T 型迷宮不同；作者亦明言 `GAL80^ts` 果蠅於 18→31 °C 處理後因不愛走動而無法進行行為測試。
2. **成蟲 4 天組「鈣正常但學習仍差」**：雖然 4 天組保留部分殘餘學習（顯著異於 0），但仍顯著低於對照組（`**`），顯示軸突鈣幅度恢復不足以取代正常動作電位與尖峰時序。

#### 3.6 表現 NaChBac 顯著下調柄部起始區內源 Para 鈉通道，並縮小動作電位與快內向電流（穩態外向電流不變）

以 `Para-FlpTag` 定量 24 個骨架區段（Fig. 6）：全程表現（`n = 25(17)` vs `42(28)`，`**** P < 0.0001`）與成蟲 2 天（`n = 9(5)` vs `10(6)`，`P = 0.00414, **`）、4 天（`n = 18(10)` vs `23(14)`，`**`）皆使柄部起始區（SIZ）的 `Para-GFP/dsRed` 比值顯著下降（Fig. 6C–H）。相應地，在少數仍能放電的 NaChBac 細胞中（Fig. 7），放電閾值（最低胞體起始電壓）顯著升高（`*` 至 `***`，Fig. 7B），動作電位高度與最大上升斜率 `dV/dt` 在整體比較中顯著變小變慢（雙因子 ANOVA 主效應 *P* ≈ 0.005，Fig. 7C–F），且在成蟲組跨全部起始電壓區間亦然（混合效應模型主效應 7G *P* = 0.00134、7H *P* = 0.00827，Fig. 7G–H），快內向電流（半高全寬 1.9 ± 0.37 ms）在成蟲組顯著變小（*P* = 0.0129，Fig. 7I–L）且與殘餘 NaChBac 電流無關（Fig. 7P）。另一方面，穩態電壓門控外向電流（推估由 Shaw/Shab 鉀通道承載）在全部條件均無顯著變化（*P* = 0.212，Fig. 8）。

![Figure 6：全程與成蟲 2/4 天表現 NaChBac 均顯著降低柄部起始區內源 Para 表現](../../assets/greenin2025-fig6.jpg)

<small>圖片出處：Greenin-Whitehead, Rozenfeld, Moreno-Sanchez et al. *J Physiol* 603(19):5565–5612 (2025), Figure 6. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12487611/)。</small>

> **原圖說摘錄（Figure 6）：** NaChBac expression reduces Para expression. A–C, FlpTag schematic, SIZ diagram and confocal Z-projections (scale bar 50 µm). D–F, 24-segment Para-GFP/dsRed profile and peduncle 10-segment mean for constitutive expression (n = 25(17), 42(28); ****P < 0.0001). G–H, 2-d (n = 9(5), 10(6)) and 4-d (n = 18(10), 23(14)) acute expression (**P < 0.01).

**圖說中譯：** 表現 NaChBac 降低 Para 表現。(A–C) FlpTag 示意、SIZ 位置與共軛焦影像。(D–F) 全程表現之 24 區段分布與柄部 10 段均值。(G–H) 成蟲 2 天與 4 天組柄部 Para 定量。

**解讀：**
1. **圖 6H 成蟲 2 天組原始 GFP 未達單獨顯著**：雖然歸一化比值 `Para-GFP/dsRed` 在 2 天組顯著下降（`P = 0.00414`，Fig. 6G），但未歸一化的原始 GFP 螢光在 2 天組不顯著（Table A3 *P* = 0.3824 ns，Fig. 6H 僅 4 天組 `*`），顯示歸一化至 `mb247-dsRed` 對降低腦間變異至關重要。

![Figure 7：NaChBac 細胞殘餘動作電位閾值升高、高度與上升斜率下降，快內向電流變小](../../assets/greenin2025-fig7.jpg)

<small>圖片出處：Greenin-Whitehead, Rozenfeld, Moreno-Sanchez et al. *J Physiol* 603(19):5565–5612 (2025), Figure 7. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12487611/)。</small>

> **原圖說摘錄（Figure 7）：** Action potentials and fast inward currents are smaller in NaChBac-expressing cells. A–B, example spikes and minimum somatic voltage at spike onset (n = 26, 5, 7, 5). C–H, spike waveforms, dV/dt, spike height, peak dV/dt across voltage bins. I–P, fast inward currents (n = 25, 4, 4, 4; *P = 0.0129), correlations with spike height/dV/dt/total spikes, and independence from residual NaChBac current.

**圖說中譯：** 表現 NaChBac 細胞之動作電位與快內向電流變小。(A–B) 動作電位例圖與最低起始電壓。(C–H) 波形、斜率、高度與分電壓區間比較。(I–P) 快內向電流幅度、與動作電位特徵之相關性及與殘餘 NaChBac 電流之獨立性。

**解讀：**
1. **⚠️ 圖 7 圖說與 Table A3 將 E 與 F 的整組統計互換**：圖 7E（spike height）與圖 7F（peak dV/dt）的主效應（`0.00555` vs `0.00508`）、事後比較（`0.00235` vs `0.00407`）與交互作用（`0.149` vs `0.213`）在圖說（p. 5586）與 Table A3（p. 5604）整組對調。
2. **樣本數極小**：因多數 NaChBac 細胞無法達標（至少 10 個尖峰），圖 7B/E/F 實驗組僅 `n = 5`（2/4 d 合併）與 `n = 5`（全程），圖 7L 更僅 `n = 4, 4`。

![Figure 8：NaChBac 不改變穩態電壓門控外向（鉀）電流幅度](../../assets/greenin2025-fig8.jpg)

<small>圖片出處：Greenin-Whitehead, Rozenfeld, Moreno-Sanchez et al. *J Physiol* 603(19):5565–5612 (2025), Figure 8. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12487611/)。</small>

> **原圖說摘錄（Figure 8）：** NaChBac expression does not alter voltage-gated steady-state outward current amplitudes. A, leak-subtracted voltage-clamp traces (2 d AID-GAL80). B, median current in last 100 ms minus leak and residual NaChBac at +30 mV (P = 0.212, Kruskal–Wallis). C, I–V curves across 2 d, 4 d and constitutive groups.

**圖說中譯：** 表現 NaChBac 不改變穩態電壓門控外向電流。(A) 扣除滲漏後之電壓鉗例圖。(B) +30 mV 最後 100 ms 外向電流中位數（*P* = 0.212）。(C) 三組 I–V 曲線。

**解讀：**
1. **無法量測快失活外向（A 型鉀）電流**：作者明言快失活外向電流被慢速 NaChBac 內向電流遮蔽，本圖僅排除慢失活穩態外向電流（Shaw/Shab）之變化。

#### 3.7 FlyWire 單細胞房室模型證實「去極化阻斷＋Para 下調」雙重機制與雙相劑量效應

基於 FlyWire γ KC 形態建置的逐細胞房室模型（Fig. 9）顯示：若僅加入 NaChBac 而不調降內源瞬時鈉（NaT / Para）電導，模型雖在 NaChBac 電位峰值因去極化阻斷暫時壓抑放電（NaT 失活門接近 0，Fig. 9J），卻會在脈衝後段或結束後出現實驗中從未見過的高頻反彈放電（Fig. 9G）；唯有同時將 SIZ 的 NaT 電導顯著下調（*P* < 0.05，Fig. 9K）才能重現實驗放電曲線（Fig. 9E, L）。系統性掃描均勻 NaChBac 電導（0–40 mS/cm²，Fig. 9M）更預測出**雙相效應**：低電導（≤ 0.1 mS/cm²）略增放電，超過 **~0.175 mS/cm²** 則急劇壓抑放電。

![Figure 9：FlyWire γ KC 房室模型揭示去極化阻斷、Para 下調需求與 NaChBac 雙相劑量效應](../../assets/greenin2025-fig9.jpg)

<small>圖片出處：Greenin-Whitehead, Rozenfeld, Moreno-Sanchez et al. *J Physiol* 603(19):5565–5612 (2025), Figure 9. CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12487611/)。</small>

> **原圖說摘錄（Figure 9）：** Compartmental modelling reveals the dual effects of NaChBac on Kenyon cell excitability. A, FlyWire γ KC model (soma, dendrites, SIZ, axon). B–G, experimental vs simulated current-clamp traces (WT, NaChBac+decreased Para, decreased Para only, NaChBac without Para decrease). H–J, activation/inactivation gates at 20 pA. K, best-fit SIZ NaT conductance (*P < 0.05, unpaired t test). L, action potentials across models. M, varying NaChBac conductance in a single WT model.

**圖說中譯：** 房室模型揭示 NaChBac 對 KC 興奮性的雙重效應。(A) FlyWire γ KC 房室模型。(B–G) 實測與模擬電流鉗波形對照。(H–J) 20 pA 刺激下各通道閘門變數。(K) 最佳擬合 SIZ NaT 電導。(L) 跨模型放電數曲線。(M) 單一野生型模型掃描 NaChBac 電導之雙相效應。

**解讀：**
1. **⚠️ 討論節 p. 5591 引錯分格編號**：討論節稱 *"our compartmental model predicts that NaChBac can both enhance excitability at low expression levels and suppress it at high levels (**Fig. 9J**)"*，但 **Fig. 9J** 是通道閘門時間曲線，實際呈現雙相電導掃描的是 **Fig. 9M**。

### 四、討論

- **對 NaChBac 作為興奮工具的強警訊（強證據）**：跨電生理、鈣成像、行為、`Para-FlpTag` 與房室模型五路互證，確立在 KC 中表現 NaChBac 實際造成抑制而非興奮，且雙相電導曲線解釋了不同系統／驅動強度下結果分歧的原因。
- **「主動恆定補償」vs「被動副作用」保留開放（誠實界線）**：作者以穩態鉀電流不變排除一般性蛋白運輸競爭，但坦承仍不能完全排除 Para 下降源自過度去極化引發的細胞壓力，而非主動感測鈉內流的恆定調控；同理，2→4 天鈣恢復亦未直接量測 Cacophony 蛋白或鈣電流。
- **突觸前鈣 ≠ 學習充分條件（中強證據）**：4 天成蟲組軸突鈣正常但學習仍顯著受損，與 Yamada et al. (2024) 強調去極化除 cAMP 外的獨立角色呼應；反之，成蟲組幾乎無動作電位卻仍保留顯著非零學習，提示異常的 NaChBac 電位仍可能承載部分氣味資訊。

### 五、問題與限制

1. **關鍵分子機制未直接實測**：(a) Para 下降未區分轉錄、轉譯或降解層級，且未直接過量表現 Para 測試是否能救回放電；(b) 2→4 天軸突／樹突鈣恢復推論涉及 Cacophony 等 VGCC，但全篇未量測鈣電流或 Cac 表現；(c) 未排除「過度去極化導致細胞壓力」的被動副作用。
2. **實驗、建模與行為設計限制**：(a) **鈣成像非盲測與排除偏誤**：未事前估算樣本數，且排除「對氣味無反應果蠅」在壓抑氣味反應的 NaChBac 組恐高估殘餘反應；(b) **行為與電生理條件缺口**：行為僅測 2 分鐘立即學習（單氣味醋 vs 空氣，未報進入選擇區 <2 次的各組排除數，且標題「prevents」對保有殘餘學習的成蟲組略強），成蟲膜片鉗與行為皆僅用 AGES（未以 `GAL80^ts` 驗證）；(c) **空間鉗制與樣本限制**：KC 胞體與 SIZ 間細長神經突造成空間鉗制不完全（胞體動作電位僅 2–4 mV），膜片鉗排除 `R_in < 0.8 GΩ` 且保留 3 顆高串聯電阻細胞（80、83、320 MΩ，誤差 <21%）；圖 7 殘餘放電細胞樣本數極小（n = 4–5）；圖 6H 2 天組原始 GFP 未達顯著；(d) **房室模型限制**：Fig. 9K 僅手動擬合 `n = 3 WT` 與 `n = 3 NaChBac` 細胞於單一 γ KC 形態，且 NaChBac 動力學借自哺乳類 HEK293 細胞。
3. **本庫稽核出之單篇自身不一致（共 6 項）**：
   - (a) **討論節 p. 5591 圖號誤植**：將雙相劑量效應引為 `Fig. 9J`（實為 `Fig. 9M`）；Fig. 9M 與 Fig. A8A 圖說亦誤稱參數取自實測圖 `Fig. 9B`（實為模型 `Fig. 9C`）；
   - (b) **Fig. 5 正負號矛盾**：方法節與正文寫正值／高於 0 代表學習，但圖 5B/5E 實繪負值並反轉縱軸；
   - (c) **Table A3 與圖 7 圖說 E/F 整組統計互換**：主效應、事後比較與交互作用在圖說與 Table A3 全數對調；
   - (d) **Table A3 多處分格編號錯位**：p. 5602 圖 4 三格全錯（`4D→4E`、`4E→4C`、`4F→4G`）；p. 5605 `9H→9K`、`A4A→A4B`、`A3-Fig.1H→1I`，且 `A5` 底部誤貼兩列 `A7H` 數據；
   - (e) **星號與 *P* 值不符**：圖 4C 原圖標 `***` 但 Table A3 為 `0.00188 **`；Table A3 另有 `5C (0.02604 **)`、`5E (0.00128 ****)`、`7B (0.00331 **** / 0.007403 ***)` 等多處星號過標。

### 六、未來

- **論文自陳方向**：直接檢驗 Cacophony 等 VGCC 在 2→4 天成蟲補償中的角色、釐清 Para 下調的分子感測路徑（轉錄 vs 降解），以及以果蠅蕈狀體作為活體模型研究通道病變（如 Dravet 症候群）的離子通道補償。
- **本庫關注的後續**：直接與同日收錄之 [[s-bergmann-2026-conflicting-adaptations-kc-apl]] 並讀，並提醒讀者重新檢視庫內使用 NaChBac 宣稱提高興奮性的來源（如 [[s-lin-2021-creba-crebb-dal-gating]] 在 DAL 神經元未做電生理驗證即以 NaChBac 推論去極化增強）。
- **尚未被回答的問題**：(1) 在 DAL 等非 KC 神經元中表現 NaChBac 時，實際電生理表現是位於雙相曲線的「低電導興奮區」還是「高電導抑制區」？(2) 在成蟲 4 天組同步阻斷或記錄 VGCC（如 Cacophony）是否能直接證實軸突鈣恢復源自 VGCC 上調？

---

## 相關

- [[numbers]] — 登記膜片鉗放電率、慢內向電流、5 組軸突／胞體鈣成像與稀疏度、單蠅學習與 Para-FlpTag 定量
- 實體：[[e-kenyon-cell]]、[[e-mushroom-body]]、[[e-r13f02]]、[[e-ok107-gal4]]、[[e-mb247-gal4]]、[[e-gal80ts]]、[[e-gcamp]]
- 概念：[[c-population-sparseness]]、[[c-sparse-coding]]、[[c-whole-cell-patch-clamp]]
- 相關來源：[[s-bergmann-2026-conflicting-adaptations-kc-apl]]、[[s-lin-2021-creba-crebb-dal-gating]]、[[s-honegger-2011-sparse-coding-population]]、[[s-lin-2014-apl-sparse-decorrelation]]
- 待開頁面：`e-nachbac`、`e-para-flptag`、`e-ages-auxin`、`c-homeostatic-plasticity`

## 出處

Greenin-Whitehead, K., Rozenfeld, E., Moreno-Sanchez, A., Tan, M. W., Kullu, K., Ausborn, J., Parnas, M., & Lin, A. C. (2025). Ectopic sodium channel expression decreases excitability of *Drosophila* Kenyon cells. *The Journal of Physiology*, 603(19), 5565–5612. https://doi.org/10.1113/JP288790

本篇為 CC BY 4.0 開放取用文章（© 2025 The Author(s), *The Journal of Physiology* published by John Wiley & Sons Ltd on behalf of The Physiological Society），圖片依授權標明出處重製。全文見 https://pmc.ncbi.nlm.nih.gov/articles/PMC12487611/ 。
