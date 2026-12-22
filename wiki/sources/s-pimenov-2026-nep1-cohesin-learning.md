---
title: "Dopamine neuron specific RNA-sequencing reveals Neprilysin 1 acts downstream of the cohesin complex to suppress learning"
citation: "Communications Biology 9, 441 (2026). doi: 10.1038/s42003-026-09690-z [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13021968/)"
created: 2026-12-23
updated: 2026-12-23
tags: [source, active, mb-learning]
confidence: high
---
<!-- 本機 PDF：papers/2026-Dopamine%20neuron%20specific%20RNA-sequencing%20reveals%20Neprilysin%201%20acts%20downstream%20of%20the%20cohesin%20complex%20to%20suppress%20learning.pdf -->

# Dopamine neuron specific RNA-sequencing reveals Neprilysin 1 acts downstream of the cohesin complex to suppress learning

**多巴胺神經元專一 RNA 定序揭示 Neprilysin 1 作用於黏連蛋白複合體下游以抑制學習**

| 欄位 | 內容 |
|---|---|
| 出處 | Communications Biology 9, 441 (2026). doi: 10.1038/s42003-026-09690-z [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13021968/) |
| 日期 | 投稿 2025-06-25・接受 2026-01-30・線上發表 2026-02-16（*Commun Biol* 9:441，2026） |
| 通訊作者 | Anna Phan（`anna.phan@ualberta.ca`） |
| 作者 | 共 8 位：Illia Pimenov、Courtney M. MacMullen、Chisom Ezeh、Amoolya Sai Dwijesha、Justine David、Akhila Eswaran、**Ronald L. Davis**、Anna Phan |
| 機構 | Department of Biological Sciences / Neuroscience and Mental Health Research Institute / Women and Children's Health Research Institute, University of Alberta（加拿大）；Department of Neuroscience, Herbert Wertheim UF Scripps Institute for Biomedical Innovation and Technology, University of Florida（美國） |
| 資料庫 | 多巴胺神經元專一 RNA-seq 原始資料存於 GEO（[GSE317817](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE317817)） |
| 補充資料 | Supplementary Figs. 1–3、Supplementary Table 1、Supplementary Data 1–6（均未隨本機 PDF 取得，依正文與圖說轉述處已標明） |
| 編輯／審查 | 主編：Benjamin Bessieres；具名審查人：Scott A. Barbee、Tareq Saquib 及另一位匿名審查人 |

> 本篇包含與本庫既有文獻脈絡密切相關的 **Ronald L. Davis**（[[s-tomchik-2009-camp-dynamics]] 通訊作者）與 Anna Phan 團隊。**本篇為 CC BY 4.0 開放取用**（© Crown 2026），圖片與 PDF 可自由使用與散布，各圖下方仍逐一標明出處與授權。

---

## 為什麼重要

果蠅學習記憶領域長期以來大多關注「哪些基因讓學習發生」（如 [[e-rutabaga]]、[[e-dunce]]、[[e-creb]]），對反向限制學習速度與突觸囊泡數量的「記憶抑制基因」（memory suppressor genes）機制理解相對薄弱。作者團隊前作（Phan et al. 2019）發現黏連蛋白複合體（cohesin complex）亞基 *Stromalin* 在多巴胺神經元（[[e-dopaminergic-neuron]]，DAN）中於發育期限制突觸囊泡（synaptic vesicle, SV）數量，敲降後可使囊泡倍增並增強嫌惡學習，但背後透過哪個下游基因執行一直不明。

本篇以三齡幼蟲 25 顆手動挑取的 [[e-ppl1-gamma1pedc]] 細胞進行微量 RNA 定序，串接 163 條 RNAi 的兩階段行為與囊泡標記篩選、NanoString nCounter／RT-qPCR 跨亞基（*Stromalin* 與 *SMC1*）驗證、活體 `GRAB_DA2m` 多巴胺釋放成像與遺傳救援，將這條路徑收斂至單一鋅依賴性金屬內肽酶 **Neprilysin 1（Nep1）**。本篇最具概念價值之處在於「時間視窗分離」：黏連蛋白複合體在三齡幼蟲發育期設定 *Nep1* 的轉錄基線，而 *Nep1* 本身即使只在成蟲期敲降也足以增強學習——為人類黏連蛋白病（cohesinopathies）提供「發育期轉錄程式既定後，成蟲期仍可介入下游效應子」的初步線索（※ 推論：論文尚未直接測試僅於成蟲期過量表現 *Nep1* 能否拯救發育期黏連蛋白缺失）。

對本庫而言，本篇補上 [[t-dopamine-to-plasticity]] 中「多巴胺釋放端如何透過突觸前囊泡庫大小調控學習獲得（acquisition）」的分子軸線，同時呈現 *Nep1* 在 DAN（抑制學習獲得）與全神經元／蕈狀體（支持中期／長期記憶）之間方向相反的細胞類型特異性，並暴露出微量 RNA-seq、未校正多重檢定與管家基因 `Gapdh2` 在 *SMC1* 敲降下劇烈漂移等關鍵方法學陷阱。

---

## 論文摘要（原文與中譯）

> We previously identified Stromalin, a cohesin complex subunit, as a learning suppressor in *Drosophila melanogaster* that acts by limiting synaptic vesicle numbers in dopamine neurons. However, the mechanism by which Stromalin modulates synaptic vesicles remains unclear. We hypothesized that this occurred through the cohesin complex's function in developmental gene regulation. Through dopamine neuron-specific RNA-sequencing followed by RNAi screening, we identified Neprilysin 1 (Nep1), a zinc-dependent metallopeptidase, to be positively regulated by the cohesin complex and a key downstream effector of Stromalin. Nep1 knockdown phenocopies Stromalin knockdown effects, enhancing learning and memory and increasing synaptic vesicle markers in dopamine neurons. Like Stromalin, Nep1 suppresses synaptic strength between dopamine and mushroom body neurons. Finally, we show Nep1 overexpression rescues both memory and synaptic vesicle phenotypes caused by Stromalin reduction. Interestingly, while cohesin complex appears to set the expression levels for Nep1 during development, Nep1 function in adult flies supports its learning effects.

**中譯**（本節為忠實翻譯，非自撰內容）：

我們先前鑑定出黏連蛋白複合體亞基 Stromalin 是黑腹果蠅的學習抑制因子，透過限制多巴胺神經元中的突觸囊泡數量發揮作用。然而，Stromalin 調節突觸囊泡的機制仍不清楚。我們假設這源於黏連蛋白複合體在發育期基因調控中的功能。透過多巴胺神經元專一的 RNA 定序與後續 RNAi 篩選，我們鑑定出鋅依賴性金屬肽酶 Neprilysin 1（Nep1）受黏連蛋白複合體正向調控，且為 Stromalin 的關鍵下游效應子。敲降 Nep1 可模擬敲降 Stromalin 的效應，增強學習與記憶並提高多巴胺神經元中的突觸囊泡標記。與 Stromalin 相似，Nep1 會抑制多巴胺神經元與蕈狀體神經元之間的突觸強度。最後，我們證明過量表現 Nep1 可拯救因 Stromalin 減少所引起的記憶與突觸囊泡表型。有趣的是，雖然黏連蛋白複合體似乎在發育期間設定 Nep1 的表現量，但 Nep1 在成蟲果蠅中的功能即可支持其對學習的效應。

---

## 科普文

想像一座負責配送快遞的物流總部：包裹出車的次數與每次載貨量，決定了收件端收到訊息的強度。在果蠅的大腦裡，負責傳遞「電擊懲罰」訊號的多巴胺神經元（dopaminergic neurons, DAN）就像這座物流中心，而裡頭裝滿多巴胺的「突觸囊泡」（synaptic vesicles, SV）就是準備出貨的包裹。當果蠅把某種氣味和電擊配對時，多巴胺神經元會朝記憶中樞「蕈狀體」（mushroom body）的特定區域（γ1pedc，又稱蕈狀體踵部）釋放多巴胺，把「這個氣味危險」寫進記憶裡。

直覺上，記憶當然是越強越好，但大腦其實內建了許多「煞車基因」（記憶抑制基因），刻意把學習速度與記憶強度壓在合理範圍內。作者團隊在 2019 年發現了一個出人意料的煞車基因——**Stromalin**。它是細胞分裂時負責把複製好的染色體綁在一起的「黏連蛋白複合體」（cohesin complex）成員之一，但在已經不再分裂的神經元裡，它兼差當起基因開關的調控者。只要在多巴胺神經元裡持續減少 Stromalin，突觸囊泡標記的上升便會在幼蟲發育到產卵後第 5 天（三齡中期）首度浮現，成蟲突觸末端的囊泡數量更直接翻倍（從每立方微米 101 顆暴增到 239 顆），成蟲受到電擊時釋出的多巴胺變多，學得也比正常果蠅更好。**但問題來了：Stromalin 躲在細胞核裡管基因開關，它到底下令關掉或打開了哪一個下游基因，才讓遠在軸突末端的囊泡變多？**

為了找到這把真正的下游鑰匙，研究團隊做了一場極精細的「細胞大海撈針」。他們在三齡幼蟲（產卵後 5 天）的腦部，只挑出那 2 到 3 顆負責傳遞電擊懲罰、會發綠光的多巴胺神經元（PPL1-γ1pedc），每次手動吸取 25 顆細胞送去做 RNA 定序，比對敲降 Stromalin 後哪些基因的表現量變了。結果找出 160 個表現異常的基因。接著他們像過篩子一樣層層淘汰：第一關把能買到的 163 條干擾品系（對應 150 個基因）逐一在多巴胺神經元裡敲降，測果蠅 3 小時後的嫌惡記憶，篩出 37 個方向與 Stromalin 吻合的候選基因；第二關測這些基因敲降後會不會讓突觸囊泡標記（Syt:eGFP）跟著變亮，剩下 10 個；第三關重複驗證，剩下 5 個；最後一關用不需擴增的直接定量技術檢查全腦 mRNA，要求這個基因在敲降 Stromalin **與**黏連蛋白另一個成員 **SMC1** 時**兩者皆**必須確實下降。**一路過關斬將後，唯一存活下來的答案叫做 Neprilysin 1（簡稱 Nep1）。**

Nep1 是一種掛在細胞膜外表面、含鋅的蛋白質剪刀（金屬肽酶），專門負責剪斷細胞外的胜肽分子。實驗證實，只要在多巴胺神經元裡減少 Nep1，就會完美複製敲降 Stromalin 的所有現象：不管在幼蟲還是成蟲，多巴胺神經元末端的囊泡標記都顯著上升；用多巴胺螢光感測器（GRAB_DA2m）活體拍攝 12 次連續電擊，正常果蠅後半段（第 7 到 12 次）的多巴胺釋放會明顯疲乏下降，而少了 Nep1 的果蠅雖然後半段也同樣衰減，但衰減幅度較緩和、整體釋放曲線下面積仍顯著高於對照；成蟲的學習與 3 小時記憶分數也跟著顯著提高。若同時敲降負責把囊泡從細胞體運往末端的搬運馬達蛋白 **unc-104**，囊泡就會塞在細胞體裡運不出去，記憶增強與末端標記上升也雙雙消失。反之，只要在少了 Stromalin 的多巴胺神經元裡強行補回過量的 Nep1，原本暴增的囊泡標記與記憶增強就會被拉回正常水準。**這說明 Stromalin 並不是直接去數囊泡，而是靠維持 Nep1 的表現量來替突觸囊泡踩煞車。**

這項發現還帶來一個令人振奮的時間轉折。過去團隊已知，Stromalin 必須在幼蟲發育期就被敲降才會增強成蟲記憶；但當研究人員用溫控開關把 Nep1 的敲降嚴格限制在**成蟲羽化之後**才啟動，果蠅的學習成績依然顯著提升！換句話說，黏連蛋白複合體像是在童年時期設定好「煞車靈敏度」的旋鈕，但真正踩住煞車的 Nep1 在成年後仍在持續運作。對人類而言，黏連蛋白複合體突變會導致「黏連蛋白病」（如柯妮莉亞・德朗症候群），造成嚴重的認知與智力障礙，過去多認為發育期一旦錯過就難以逆轉；這篇果蠅研究暗示，未來或許能在發育定型後，改從成年期調節下游分子（如 Nep1）來緩解部分症狀（※ 推論：本篇尚未直接驗證僅在成蟲期補回 Nep1 能否逆轉發育期的黏連蛋白缺陷）。

不過，讀這篇研究最容易誤會的一點，是把「敲降 Nep1 能讓果蠅變聰明」當成普遍真理。事實上，當作者把 Nep1 或 SMC1 在**全腦所有神經元**一起敲降時，果蠅的 3 小時記憶反而**顯著變差**——因為 Nep1 在蕈狀體本身其實是支持中期與長期記憶的好幫手，只有在多巴胺神經元裡敲降才會出現「記憶增強」。**此外，Nep1 是細胞膜外面的剪刀，它究竟剪斷了哪個神經胜肽或受質，才會讓細胞體裡製造或運送到末端的突觸囊泡變少，這篇論文完全還沒回答。**

---

## 專業文

### 一、概述

- **主要問題**：黏連蛋白複合體（cohesin complex）亞基 *Stromalin*（SA）在果蠅多巴胺神經元（[[e-dopaminergic-neuron]]）中於三齡幼蟲期限制突觸囊泡（SV）庫大小並抑制成蟲嫌惡學習，但其下游究竟經由哪一個（或哪幾個）轉錄目標基因調節突觸囊泡數量與多巴胺突觸強度？
- **重要性**：神經元胞體如何調控突觸囊泡生成量（biogenesis）遠不如末端回收機制清楚；同時，人類黏連蛋白複合體雜合突變導致黏連蛋白病（cohesinopathies，如 Cornelia de Lange syndrome），若發育期轉錄失調可收斂至成蟲期仍具可調控性的下游效應子，將為發育定型後的治療介入提供概念基礎。
- **發表當時的領域現狀（2026）**：自 Abel et al. (1998) 提出「記憶抑制基因」以來，果蠅已鑑定出近百個抑制基因（Walkinshaw et al. 2015；Noyes et al. 2021；Noyes & Davis 2024），其中 Rac1 與 Scribble 參與多巴胺受體下游主動遺忘（Shuai et al. 2010；Cervantes-Sandoval et al. 2016），SLC22A 經膽鹼能傳遞限制獲得（Gai et al. 2016）。Phan et al. (2019) 以連續切片電顯證明於 DAN 敲降 *Stromalin* 使突觸囊泡密度倍增（101 → 239 SV/µm³；緻密核心囊泡 46 → 104 /µm³）而不改變突觸扣結（bouton）數與大小。另一方面，果蠅金屬內肽酶 *Neprilysin 1*（*Nep1*）先前已被 Turrel et al. (2016, 2017, 2020) 證明在蕈狀體 α/β 葉支持中期記憶（MTM）與長期記憶（LTM）並可分解 Aβ 胜肽，但在 DAN 中的角色先前未明。

### 二、方法

```mermaid
flowchart TD
    A["三齡幼蟲 5 d AEL<br/>ΔTH-D'-GAL4 > mCD8:GFP + SA RNAi<br/>每批解剖 ~140 腦，手挑 25 顆 GFP+ PPL1-γ1pedc<br/>n = 3 生物重複/組"] --> B["微量 RNA-seq<br/>NuGEN Ovation SoLo + Illumina NextSeq 500<br/>~30M reads (2×40 bp), DESeq2 (padj < 0.05)<br/>檢出 160 DEGs (92 升 / 68 降)"]
    B --> C["一階行為篩選 (盲測)<br/>TH-GAL4 + UAS-dicer2 驅動 163 RNAi (150 基因)<br/>3 h 嫌惡 T-maze (n=4 去 1 極端值 = 3)<br/>門檻 ±25% 且與 RNA-seq 方向一致 → 37 基因"]
    C --> D["二階囊泡標記篩選 (盲測)<br/>TH-GAL4 > Syt:eGFP (6 腦/組)<br/>量 γ1pedc 螢光，門檻 ±25% → 10 基因"]
    D --> E["行為與 Syt:eGFP 獨立複驗<br/>5 基因通過：Su(z)12, CG17698, COX7C, Nep1, ttm2"]
    C --> F["全腦 mRNA 驗證<br/>nSyb-GAL4 > SA / SMC1 / Su(z)12 RNAi<br/>NanoString nCounter (150 腦/樣本, n=3–4)<br/>與 RT-qPCR (80–100 腦/樣本, n=5–6)"]
    E --> G["唯一雙重交集：Nep1<br/>DAN & 全腦 KD + 雙 RNAi + TARGET 成蟲限時 KD<br/>GRAB_DA2m 活體電擊成像 + unc-104 救援 + Nep1 OE 救援 SA KD"]
    F --> G
```

- **微量 DAN 分離與 RNA-seq**：於葡萄汁洋菜盤收集 2 小時產卵同步批次，25 °C 培養至產卵後 120 小時（5 d AEL，三齡幼蟲中期）；2 位操作者在 1 小時內解剖約 140 顆幼蟲腦（去除腹神經索），以含神經活性抑制劑（20 µM DNQX、50 µM APV、0.1 µM [[e-ttx]]）之解剖生理食鹽水清洗，再用 0.004% (w/v) 膠原酶加 5 U L-半胱胺酸活化木瓜蛋白酶（100 µL）室溫解離 20 分鐘（每 5 分鐘吹打 30 次），經 26 G 針頭吹散後，於倒立螢光顯微鏡下以 10–20 µm 玻璃微管兩階段手動挑取 **25 顆 GFP⁺ 細胞**（攜液 < 0.5 µL，以 DIC 確認零 GFP⁻ 污染），交替日收集對照與 *Stromalin* RNAi 各 `n = 3` 樣本。建庫採 NuGEN Ovation SoLo（含 AnyDeplete），NextSeq 500 雙端 2×40 bp 定序約 3,000 萬 reads；因 RNA 微量無法預測 RIN，僅以檢出基因數（~2,700–4,500）對標單細胞文獻（Li et al. 2017）。
- **兩階段盲測 RNAi 篩選**：針對 160 個 DEGs（92 升、68 降）自 VDRC（優先 KK、次選 GD）與 BDSC TRiP（5 條）取得 169 條 RNAi（覆蓋 156 基因；4 基因無品系：*CR44474*、*CG6511*、*Hsc20*、*l(3)psg2*），與 `;UAS-dicer2;TH-GAL4` 雜交後 6 條致死（*Bap55*、*Pop2*、*ftz-f1*、*CG8034*、*Rpt1*、*CG3529*），共篩 **163 條 RNAi（150 基因）**。一階篩選測 5–7 日齡成蟲 3 小時嫌惡記憶（氣味為苯甲醛與 3-辛醇，0.05–0.15% 礦物油稀釋），每條測 `n = 4` 後**剔除離均值最遠之 1 筆**（保留 `n = 3`）並除以篩選期平均對照 PI，門檻設 ±25%；二階於 `;UAS-Syt:eGFP;UAS-dicer2,TH-GAL4` 測 5–6 日齡雌蠅 6 顆腦 γ1pedc 螢光（門檻 ±25%）。複驗時改將 `UAS-Syt:eGFP` 與 RNAi 先合併再交 `TH-GAL4` 以避免持續表現干擾。
- **全腦 mRNA 驗證（NanoString nCounter 與 RT-qPCR）**：`;UAS-dicer2;nSyb-GAL4` 驅動 *Stromalin*、*SMC1* 或 *Su(z)12* RNAi，5–6 日齡（nCounter，150 腦／樣本；方法節寫 4 重複、圖 4A 圖說寫 `n = 3`）或 5–7 日齡（RT-qPCR，80–100 腦／樣本，`n = 5–6`）兩性成蟲腦以 RNAlater 固定抽 RNA。nCounter 採 6 個管家基因常態化（*αTub84B*、*Gapdh2*、*Act5C*、*brp*、*unc-104*、*dicer2*）；RT-qPCR 僅用 *Gapdh2* 常態化（$2^{-\Delta\Delta C_T}$）。
- **嫌惡嗅覺制約與 TARGET 溫控**：標準 [[e-t-maze]] 實驗（1–5 日齡兩性成蟲，24–26 °C、紅光、60–80% 濕度，每數據點 2 管各 60 隻互易平衡；正式實驗氣味為 MCH 與 OCT）。學習獲得（3 min 測）給 30 秒氣味配 6 次電擊，中期記憶（3 hr 測）給 60 秒配 12 次電擊（每次 90 V、1.25 秒、間隔 5 秒）；[[c-performance-index]] $\text{PI} = (\text{CS}^- - \text{CS}^+)/(\text{CS}^- + \text{CS}^+)$。TARGET（[[e-gal80ts]]）以 18 °C／30 °C 切換發育期與成蟲期表現（圖 6G）。
- **活體功能成像（`GRAB_DA2m`）與固定免疫染色**：5–6 日齡雌蠅固定於銅網電擊平台（12 次 90 V、1.25 秒、間隔 5 秒），於蕈狀體神經元表現 `GRAB_DA2m`（488 nm、4 Hz 共振掃描，Leica STELLARIS 5，25× 水鏡），分析單側半腦 γ1pedc 踵部 $\Delta F/F_0 = (F_t - F_0)/F_0 \times 100\%$（$F_0$ 為電擊前 5 秒平均），定量第 7–12 次電擊曲線下面積（AUC）。固定染色用 1% PFA 4 °C 過夜、anti-GFP (1:1000) 與 anti-NC82 (1:25 或 1:50)、1 µm Z 步距，定量雙側半腦平均（受遮蔽之半腦或全腦剔除）。統計採 SPSS 雙尾檢定（$\alpha = 0.05$）；行為一律採母數檢定（Student's *t* test 或 One-Way ANOVA＋Tukey），成像依分布採 *t* test、Mann–Whitney U、ANOVA 或 Kruskal–Wallis＋Dunn。

### 三、結果

#### 3.1 幼蟲 PPL1-γ1pedc 微量 RNA-seq 鑑定 160 個差異表現基因

在更專一的 `ΔTH-D'-GAL4`（三齡幼蟲期於中央腦僅標記 2–3 顆 [[e-ppl1-gamma1pedc]]）驅動 *Stromalin* RNAi 下，Syt:eGFP 螢光於 4 d AEL（三齡早期）無顯著變化，於 5 d AEL（三齡中期）顯著上升約 36%（圖 1A，`***p < 0.001`，`n = 14, 15`），重現前作 `TH-GAL4` 時間窗。自 5 d AEL 手挑 25 顆細胞定序，DESeq2 檢出 **160 個顯著 DEGs**（adjusted *p* < 0.05：92 個上升、68 個下降），但 GO 富集分析無任何顯著詞條，且 log₂FC 數值異常偏大（圖 1D，作者歸因於微量 RNA 雜訊）。

![Figure 1：多巴胺神經元專一 RNA 定序鑑定受 Stromalin RNAi 調控之差異表現基因](../../assets/pimenov2026-fig1.jpg)

<small>圖片出處：Pimenov, MacMullen, Ezeh et al. *Communications Biology* 9:441 (2026)，Figure 1。CC BY 4.0（© Crown 2026）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13021968/)。</small>

> **原圖說（Figure 1）：** **Fig. 1 | Dopamine neuron specific RNA-sequencing identifies genes dysregulated by Stromalin RNAi.** **A** Stromalin (SA) KD in PPL1-γ1pedc dopaminergic neurons (using ΔTH-D'-GAL4 driver) increases the synaptic vesicle marker Syt:eGFP in the mushroom body heel starting at the middle of the 3rd instar larval stage (3rd instar mid, 5 d AEL). No significant differences were seen at 4 d AEL (3rd instar early). Student's t test, ***p < 0.001 (n = 14,15). All data points were normalized to the control group average (in %). **B** The expression pattern of ΔTH-D'-GAL4 driver in the 3rd instar larval brain using a membrane marker UAS-mCD8:GFP. White arrowheads indicate cell bodies of the PPL1 subset of dopaminergic neurons. **C** GFP-positive PPL1-γ1pedc dopaminergic neurons (25 neurons per sample) were manually collected from 5 d AEL 3rd instar larvae of control and SA KD conditions. Larval brains were dissected, their neurons were dissociated, and then the neurons were processed for RNA-sequencing. **D** Clustering and heatmap of significantly differentially expressed genes identified from our RNA-sequencing experiment (log2 of normalized gene counts). Relative expression changes are indicated by the color scale (red: high; blue: low). All graphs depict mean + SEM. White dotted lines on micrographs outline the mushroom body heel. Scale bar: 20 µm.

**圖說中譯：** **圖 1｜多巴胺神經元專一 RNA 定序鑑定受 Stromalin RNAi 調控的基因。** (A) 於 PPL1-γ1pedc 多巴胺神經元以 `ΔTH-D'-GAL4` 敲降 *Stromalin*（SA），自三齡幼蟲中期（5 d AEL）起提高蕈狀體踵部之突觸囊泡標記 Syt:eGFP，4 d AEL 無顯著差異；Student's *t* test，`***p < 0.001`（`n = 14, 15`），所有數據點以對照組平均常態化為百分比。(B) `ΔTH-D'-GAL4 > UAS-mCD8:GFP` 於三齡幼蟲腦之表現模式，白色箭頭標示 PPL1 胞體。(C) 自 5 d AEL 幼蟲手動收集每樣本 25 顆 GFP⁺ PPL1-γ1pedc 進行 RNA-seq 之流程圖。(D) 顯著差異表現基因的聚類與熱圖（常態化基因計數之 log₂ 值，紅高藍低）。所有圖表呈現均值＋SEM；虛線框出蕈狀體踵部；比例尺 20 µm。

**解讀：** (1) 圖 1A 圖說只寫一組 `n = 14, 15`，卻對應兩對共四根柱（3rd instar early 與 mid），漏報另一時間點之精確 n；由圖面散點數估計 early 約 13–14、mid 約 14–15。(2) 圖 1D 熱圖**上方**的樣本聚類樹清楚顯示，3 個對照重複與 3 個 SA KD 重複內部變異極大（例如對照第 1 管與第 2、3 管在上方區塊幾乎互補），且 log₂FC 座標軸在圖 2C 中橫跨 −20 至 +30（散點分布約落於 −15 至 +25），說明 25 顆細胞低投入建庫存在高度 dropout（某組為 0 讀數導致極端倍數），也是為何 GO 分析零富集且後續 163 條 RNAi 篩選假陽性率極高的根本原因。

#### 3.2 兩階段盲測 RNAi 篩選與獨立複驗收斂至 5 個候選基因

163 條 RNAi（150 基因）經一階 3 小時記憶篩選，共 22 基因（23 條）記憶降 > 25%、44 基因升 > 25%；其中與 RNA-seq 方向一致者共 **37 基因（38 條 RNAi：10 降記憶、27 升記憶）**（圖 2A）。二階於 γ1pedc 測 Syt:eGFP，10 降記憶基因中 2 個（*CG42336*、*AP-1σ*）螢光降 > 25%，27 升記憶基因中 8 個（*atms*、*Elp1*、*CG2278*、*Su(z)12*、*CG17698*、*COX7C*、*Nep1*、*ttm2*）螢光升 > 25%，合計 **10 個候選基因**（圖 2B–C）。進一步獨立複驗行為（圖 3A–J）與 Syt:eGFP（Supplementary Fig. 1，未取得）後，僅 **5 個升記憶基因**雙雙通過：*Su(z)12*、*CG17698*、*COX7C*、*Nep1*、*ttm2*；兩降記憶基因與另三升記憶基因均未通過（圖 3F–J）。

![Figure 2：差異表現基因之兩階段 RNAi 篩選](../../assets/pimenov2026-fig2.jpg)

<small>圖片出處：Pimenov, MacMullen, Ezeh et al. *Communications Biology* 9:441 (2026)，Figure 2。CC BY 4.0（© Crown 2026）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13021968/)。</small>

> **原圖說（Figure 2）：** **Fig. 2 | RNAi screens of differentially expressed genes identify gene candidates acting downstream of Stromalin.** **A** Primary aversive olfactory memory screen results. The bars indicate the intermediate (3 hr) memory score ratios (RNAi PI/Control PI). RNAis were expressed in the dopaminergic neurons using the TH-GAL4 driver. Red and green bars represent RNAi lines with a > 25% decrease or a > 25% increase in memory scores (relative to control), respectively. Of the RNAi lines that produced effects >±25%, green arrows indicate statistically significantly upregulated genes in our SA KD cells, and red arrows show statistically significantly downregulated genes in our SA KD cells from our RNA-sequencing dataset. Black dashed lines denote the thresholds at ±25% of control PI score. **B** Secondary synaptic vesicle marker (UAS-Syt:eGFP) screen results. The bars represent Syt:eGFP fluorescence intensity ratios (RNAi/Control). 38 RNAi lines were tested using TH-GAL4. Red and green bars represent RNAi lines with a > 25% decrease or a > 25% increase in fluorescence intensity (relative to control), respectively. Of the RNAi lines that produced effects >±25%, green arrows indicate statistically significantly upregulated genes in our SA KD cells, and red arrows show statistically significantly downregulated genes in our SA KD cells from our RNA-sequencing dataset. Black dashed lines denote the thresholds at ±25% of control Syt:eGFP intensity. **C** A 3D scatter plot of the 37 genes that passed the primary screen plotted along axes representing RNA-seq Log2 Fold Change (RNA-seq data), memory score ratio (primary screen results), and Syt:eGFP intensity ratio (secondary screen results). Ten genes that passed the secondary screen are indicated on the plot.

**圖說中譯：** **圖 2｜差異表現基因的 RNAi 篩選鑑定出作用於 Stromalin 下游的候選基因。** (A) 一階 3 小時嫌惡嗅覺記憶篩選（`TH-GAL4` 驅動，柱高為 RNAi PI / 對照 PI）；紅／綠柱示降／升逾 25%，綠／紅箭頭分別標示於 SA KD RNA-seq 中顯著上升／下降的基因，黑虛線為 ±25% 門檻。(B) 二階 Syt:eGFP 篩選（38 條 RNAi，柱高為 RNAi / 對照螢光比值）。(C) 通過一階篩選之 37 個基因的三維散點圖（RNA-seq log₂FC、記憶比值、Syt:eGFP 比值），標出通過二階之 10 基因。

**解讀：** (1) 檢視圖 2A/B 圖例與圖說發現**定義落差**：圖內圖例只將方向與 RNA-seq 一致者標箭頭（所有紅箭頭皆出現在綠柱上），而圖說文字則寫得彷彿所有 >±25% 的柱子皆標示了轉錄方向；此外，圖 2B 中 `Su(z)12`、`atms`、`CG17698`、`Nep1` 等紅箭頭落於剛跨過 1.25 虛線處，視覺上 `Su(z)12` 與 `atms` 柱頂幾乎貼齊 1.25 線。(2) 篩選階段的「方向過濾」預設 *Stromalin* 敲降引起的上調基因必須敲降後「降記憶」，下調基因必須敲降後「升記憶」——這其實漏掉了若某基因受 *Stromalin* 正調控且與其同向作用於記憶增強的可能，但邏輯上符合單純線性通路假設。(3) 一階篩選「測 4 筆刪最遠 1 筆」雖降低單點離群影響，但未報告原始 4 筆分散度，且 10 個過二階候選最終有一半（5/10）在複驗落馬，印證 ±25% 門檻與 `n = 3` 的高假陽性。

![Figure 3：十個二階候選基因之獨立行為複驗](../../assets/pimenov2026-fig3.jpg)

<small>圖片出處：Pimenov, MacMullen, Ezeh et al. *Communications Biology* 9:441 (2026)，Figure 3。CC BY 4.0（© Crown 2026）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13021968/)。</small>

> **原圖說（Figure 3）：** **Fig. 3 | Validation of the primary behavioral RNAi screen results reveals five primary candidates potentially acting downstream of Stromalin.** **A** Su(z)12 KD in DANs resulted in significantly higher intermediate memory (3 hr) scores. Student's t test, *p < 0.05 (n = 9,10). **B** CG17698 KD in DANs enhanced flies' intermediate memory retention scores. Student's t test, **p < 0.01 (n = 7,9). **C** COX7C KD in DANs improved flies' intermediate memory. Student's t test, *p < 0.05 (n = 10). **D** Nep1 KD in DANs resulted in significantly increased intermediate memory scores. Student's t test, *p < 0.05 (n = 11,9). **E** ttm2 KD in DANs resulted in significantly higher intermediate memory scores. Student's t test, **p < 0.01 (n = 13,14). **F** CG42336 KD in DANs did not change 3 hr memory scores. Student's t test (n = 9). **G** AP-1σ KD in DANs did not alter intermediate memory scores. Student's t test (n = 4,5). **H** atms KD in DANs did not alter intermediate memory retention. Student's t test (n = 8,9). **I** Elp1 KD in DANs did not affect intermediate memory. Student's t test (n = 13). **J** CG2278 KD in DANs did not affect intermediate memory performance. Student's t test (n = 16,17). All graphs depict mean + SEM.

**圖說中譯：** **圖 3｜一階行為 RNAi 篩選結果複驗揭示五個潛在作用於 Stromalin 下游的候選基因。** 於多巴胺神經元（`TH-GAL4`）敲降 (A) *Su(z)12*（`*p < 0.05`，`n = 9, 10`）、(B) *CG17698*（`**p < 0.01`，`n = 7, 9`）、(C) *COX7C*（`*p < 0.05`，`n = 10`）、(D) *Nep1*（`*p < 0.05`，`n = 11, 9`）與 (E) *ttm2*（`**p < 0.01`，`n = 13, 14`）皆顯著提高 3 小時中期記憶；(F) *CG42336*（`n = 9`）、(G) *AP-1σ*（`n = 4, 5`）、(H) *atms*（`n = 8, 9`）、(I) *Elp1*（`n = 13`）與 (J) *CG2278*（`n = 16, 17`）均無顯著差異。皆為 Student's *t* test；均值＋SEM。

**解讀：** (1) **全部 10 組複驗均缺乏 `UAS-RNAi/+` 單親本對照**，只拿 `TH-GAL4 > RNAi` 與單一對照（`TH-GAL4/+` 或空載體對照）做兩組 *t* 檢定，且 10 次檢定未做多重比較校正（若依 Bonferroni $\alpha = 0.005$，僅 B、E 等 `**` 存活，A、C、D 的 `*` 屬邊緣顯著）。(2) 圖 3G（*AP-1σ*）樣本數僅 `n = 4, 5`，對行為記憶實驗而言檢定力偏低，與其他組（`n = 7–17`）明顯不均。(3) 圖 3D 中對照組有一離群點落於負值（PI ≈ −0.1），拉低對照均值至 ~0.30（*Nep1* KD ~0.48），這是後續圖 6C（對照 ~0.40、*Nep1* KD ~0.56，`***`）必須獨立再驗證的原因。

#### 3.3 全腦 nCounter 與 RT-qPCR 跨亞基（Stromalin、SMC1）驗證與排除 Su(z)12／Lkr／Octβ1R

為驗證微量 RNA-seq 的轉錄變化，作者改於全神經元（`nSyb-GAL4`）敲降 *Stromalin* 或 *SMC1*，以無擴增 NanoString nCounter 同步量測 37 個過一階篩選基因之全腦 mRNA。*Stromalin* KD 使自身 mRNA 降至 **0.50**（`p = 0.00000008`），並顯著下調 3 個與 RNA-seq 同向之基因：*Lkr*（0.73）、*Octβ1R*（0.94）與 ***Nep1*（0.87，`p = 0.033`）**（圖 4A）。全神經元 *SMC1* KD 同樣拉高全腦 Syt:eGFP（約 138%，`**p < 0.01`，圖 4B），卻**損害** 3 小時記憶（PI 由 ~0.32 降至 ~0.10，`**p < 0.01`，圖 4D）；其 nCounter 顯示 **11 個基因**與 RNA-seq 同向（含 *Nep1* 降至 **0.74，`p = 0.0027`**、*CG17698* 0.86、*COX7C* 0.86；圖 4C）。RT-qPCR 亦在全腦測得 *Nep1/Gapdh2* 於 *Stromalin* KD 降至約 0.52（`*p < 0.05`，圖 4E）、於 *SMC1* KD 降至約 0.48（`***p < 0.001`，圖 4F）。

針對另外三個候選：(1) 全腦敲降 PRC2 亞基 *Su(z)12* 僅微調 *mRpL1*（0.84）與 *brp*（0.92），未重現 *Stromalin*/*SMC1* 的轉錄譜，故被排除（圖 5A）；(2) *Lkr* 與 *Octβ1R* 在 DAN 敲降雖能顯著提高 γ1pedc Syt:eGFP（圖 5B–C，約 115% 與 128%），但全神經元敲降不影響全腦 Syt:eGFP（圖 5D–E），故被判無法完整重現 *Stromalin* 效應。**最終唯一同時通過兩階段篩選與 *Stromalin*／*SMC1* 雙重 mRNA 下調驗證的基因僅剩 *Nep1*。**

![Figure 4：黏連蛋白亞基 SMC1 敲降與 Stromalin 敲降之全腦轉錄與表型驗證](../../assets/pimenov2026-fig4.jpg)

<small>圖片出處：Pimenov, MacMullen, Ezeh et al. *Communications Biology* 9:441 (2026)，Figure 4。CC BY 4.0（© Crown 2026）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13021968/)。</small>

> **原圖說（Figure 4）：** **Fig. 4 | Cohesin complex subunit SMC1 knockdown phenocopies Stromalin's effects.** **A** List of genes having significantly different mRNA levels upon pan-neuronal SA KD compared to controls, measured using NanoString nCounter (n = 3). Expression was normalized to housekeeping genes αTub84B, Gapdh2, and to internal housekeeping genes Act5C, brp, dcr2, unc-104 (highly expressed and unchanged in our RNA-sequencing data). Lkr, Octβ1R, Nep1 replicated the downregulation seen in our RNA-seq experiment. Expression ratio indicates the ratio of RNAi group's average normalized reads to control group's average normalized reads. NanoString nSolver software was used for data analysis. **B** Pan-neuronal SMC1 KD increases Syt:eGFP levels in the whole brain of adult female flies. Mann-Whitney U test, **p < 0.01 (n = 12,11). All data points were normalized to the control group average (in %). **C** Significantly differentially expressed genes in adult brains with pan-neuronal SMC1 reduction compared to controls, quantified using NanoString nCounter. Analysis was done in the same way as for SA KD nCounter (see Fig. 4A). **D** Pan-neuronal SMC1 KD impairs intermediate memory retention scores. Student's t test, **p < 0.01 (n = 8,9). **E** RT-qPCR demonstrates Nep1 expression is reduced when SA is knocked down in the whole adult brain, replicating NanoString nCounter results. Student's t test, *p < 0.05 (n = 5). Gapdh2 was used as a housekeeping gene. Fold gene expression is shown as a 2-(ΔΔCT) value. **F** RT-qPCR shows Nep1 expression is also reduced when SMC1 is knocked down pan-neuronally in adult brains, replicating NanoString nCounter results. Student's t test, ***p < 0.001 (n = 6). Gapdh2 was used as a housekeeping gene. Fold gene expression is shown as a 2-(ΔΔCT) value. All graphs depict mean + SEM. White dotted lines on micrographs outline the whole brain. Scale bar: 50 µm.

**圖說中譯：** **圖 4｜黏連蛋白複合體亞基 SMC1 敲降模擬 Stromalin 效應。** (A) 全神經元 SA KD 之 NanoString nCounter 顯著差異基因表（`n = 3`），以 6 個管家基因常態化。(B) 全神經元 *SMC1* KD 提高成蟲雌蠅全腦 Syt:eGFP（Mann–Whitney U，`**p < 0.01`，`n = 12, 11`）。(C) 全神經元 *SMC1* KD 之 nCounter 顯著差異基因表。(D) 全神經元 *SMC1* KD 損害 3 小時中期記憶（Student's *t* test，`**p < 0.01`，`n = 8, 9`）。(E–F) 全腦 RT-qPCR 驗證 SA KD（`*p < 0.05`，`n = 5`）與 *SMC1* KD（`***p < 0.001`，`n = 6`）下調 *Nep1*（以 *Gapdh2* 常態化，$2^{-\Delta\Delta C_T}$）。比例尺 50 µm。

**解讀：** (1) **本頁最關鍵的定量稽核落在圖 4C 與圖 4F 的內部衝突**：圖 4C 的 nCounter 表親口報告，在全神經元 *SMC1* KD 下，原本使用的 **6 個管家基因中有 4 個**發生顯著改變——*unc-104* 降至 0.77（`p = 0.00001954`）、***Gapdh2* 暴升至 1.36（`p = 0.00009619`）**、*αTub84B* 降至 0.92、*brp* 降至 0.90（同時 *Stromalin* 自身亦顯著下調至 `0.82`，`p = 0.0028`，顯示兩亞基轉錄變化非完全獨立）！然而圖 4F 的 RT-qPCR 依然單獨拿 ***Gapdh2*** 當分母計算 `Nep1/Gapdh2`！將圖 4F 的 `Nep1/Gapdh2` ≈ 0.48 乘回分母膨脹的 1.36 倍，實際 *Nep1* 降幅約為 **0.65**（與圖 4C nCounter 的 0.74 相符），也就是說 **圖 4F 視覺上「砍半以上且 `***`」的戲劇性降幅，有相當一部分是分母 *Gapdh2* 上升 36% 造成的假象**（方法節雖坦承 SMC1 與 Su(z)12 樣本中有管家基因變動，但未重做 RT-qPCR 常態化）。(2) **圖 4A 樣本數與方法節矛盾**：圖 4A 圖說寫 `n = 3`，方法節（p. 14）卻寫 `with 4 biological replicates per experiment`。(3) **標題過強**：圖 4 標題寫「SMC1 knockdown phenocopies Stromalin's effects」，但圖 4D 全神經元 *SMC1* KD 是**損害**記憶，與前作全神經元 *Stromalin* KD **增強**記憶（討論節 p. 12 明言）方向完全相反。

![Figure 5：排除 Su(z)12、Lkr 與 Octβ1R 為 Stromalin 下游主要媒介](../../assets/pimenov2026-fig5.jpg)

<small>圖片出處：Pimenov, MacMullen, Ezeh et al. *Communications Biology* 9:441 (2026)，Figure 5。CC BY 4.0（© Crown 2026）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13021968/)。</small>

> **原圖說（Figure 5）：** **Fig. 5 | Su(z)12, Lkr, and Octβ1R are unlikely to mediate the effects of Stromalin knockdown.** **A** Significantly differentially expressed genes in adult brains with pan-neuronal Su(z)12 reduction when compared to controls, quantified using NanoString nCounter. Analysis was done in the same way as for SA KD nCounter (see Fig. 4A). **B** Lkr KD in DANs resulted in a significant increase in Syt:eGFP levels in the PPL1-γ1pedc of adult female flies. Mann-Whitney U test, **p < 0.01 (n = 16,13). All data points were normalized to the control group average (in %). **C** Octβ1R KD in DANs resulted in a significant increase in Syt:eGFP levels in the PPL1-γ1pedc of adult female flies. Student's t test, ***p < 0.001 (n = 14,12). All data points were normalized to the control group average (in %). **D** Pan-neuronal Lkr KD did not affect Syt:eGFP levels in the whole brain of adult female flies. Student's t test (n = 14,15). All data points were normalized to the control group average (in %). **E** Pan-neuronal Octβ1R KD did not affect Syt:eGFP levels in the whole brain of adult female flies. Student's t test (n = 12,10). All data points were normalized to the control group average (in %). All graphs depict mean + SEM. White dotted lines on micrographs outline the mushroom body heel (B, C) or whole brain (D, E). Scale bar: 20 µm (B, C) or 50 µm (D, E).

**圖說中譯：** **圖 5｜Su(z)12、Lkr 與 Octβ1R 不太可能媒介 Stromalin 敲降的效應。** (A) 全神經元 *Su(z)12* KD 之 nCounter 顯著差異基因表（僅 *mRpL1* 0.84 與 *brp* 0.92）。(B–C) 於 DAN 敲降 *Lkr*（`**p < 0.01`，`n = 16, 13`）與 *Octβ1R*（`***p < 0.001`，`n = 14, 12`）均提高成蟲雌蠅 PPL1-γ1pedc 之 Syt:eGFP。(D–E) 全神經元敲降 *Lkr*（`n = 14, 15`）與 *Octβ1R*（`n = 12, 10`）均不影響全腦 Syt:eGFP。比例尺 20 µm（B, C）或 50 µm（D, E）。

**解讀：** (1) 排除 *Lkr* 與 *Octβ1R* 的理由其實有個邏輯漏洞：兩者在 DAN 敲降都確實通過了一階記憶篩選且顯著拉高 γ1pedc 的 Syt:eGFP（圖 5B–C），作者只因為「全神經元敲降沒拉高全腦 Syt:eGFP」（圖 5D–E）就將它們排除；但 *Lkr* 與 *Octβ1R* 本身是受體而非廣泛表現蛋白，本來就可能只在少數神經元（如 DAN）表現，全腦平均量測不到變化並不能排除它們在 DAN 內協同參與 *Stromalin* 的效應。

#### 3.4 Nep1 敲降模擬 Stromalin 效應，且成蟲期專一敲降即足以增強學習

於 DAN（[[e-th-gal4]]）敲降 *Nep1* 使成蟲 γ1pedc 之 Syt:eGFP 升至約 135%（`***p < 0.001`，`n = 9, 11`，圖 6A）、三齡晚期幼蟲 γ1pedc 升至約 110%（`**p < 0.01`，`n = 13`，圖 6D），並顯著增強成蟲 3 分鐘學習獲得（PI ~0.68 → ~0.79，`*p < 0.05`，`n = 11, 12`，圖 6B）與 3 小時中期記憶（PI ~0.40 → ~0.56，`***p < 0.001`，`n = 12, 11`，圖 6C），且以第二條獨立 *Nep1* RNAi 複驗（Supplementary Fig. 2A–D，未取得）。全神經元（`nSyb-GAL4`）敲降 *Nep1* 雖使全腦 Syt:eGFP 飆升至約 162%（`****p < 0.0001`，`n = 13, 14`，圖 6E），但 3 小時中期記憶反而**顯著下降**（PI ~0.58 → ~0.45，`*p < 0.05`，`n = 13`，圖 6F），與全神經元 *SMC1* KD 及 *Nep1* 突變株（Supplementary Fig. 2E，未取得；另 Supp. Fig. 2F 確認 *Nep1* 於蕈狀體神經元高表現）一致。最關鍵的 TARGET 溫控實驗（圖 6G）顯示：全程 18 °C（RNAi 關閉）時兩組學習無差異（ns，`n = 6, 8`），僅在成蟲期升至 30 °C（發育期 18 °C）開啟 DAN *Nep1* RNAi 即可顯著增強 3 分鐘學習獲得（PI ~0.70 → ~0.87，`*p < 0.05`，`n = 7, 6`）。

![Figure 6：Neprilysin 1 敲降在成蟲、幼蟲、全神經元與成蟲期 TARGET 條件下的表型](../../assets/pimenov2026-fig6.jpg)

<small>圖片出處：Pimenov, MacMullen, Ezeh et al. *Communications Biology* 9:441 (2026)，Figure 6。CC BY 4.0（© Crown 2026）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13021968/)。</small>

> **原圖說（Figure 6）：** **Fig. 6 | Neprilysin 1 knockdown phenocopies the effects of Stromalin knockdown.** **A** Nep1 KD in DANs of adult female flies increases Syt:eGFP levels in PPL1-γ1pedc. Student's t test, ***p < 0.001 (n = 9,11). All data points were normalized to control group average (in %). **B** KD of Nep1 resulted in enhanced memory acquisition. Student's t test, *p < 0.05 (n = 11,12). **C** Nep1 KD in DANs enhances 3 hr aversive olfactory memory. Student's t test, ***p < 0.001 (n = 12,11). **D** Dopaminergic Nep1 KD increases Syt:eGFP levels in the PPL1-γ1pedc of late 3rd instar larvae. Mann-Whitney U test, **p < 0.01 (n = 13). All data points were normalized to the control group average (in %). **E** Pan-neuronal KD of Nep1 increases Syt:eGFP levels in the whole brain of adult female flies. Student's t test, ****p < 0.0001 (n = 13,14). All data points were normalized to the control group average (in %). **F** Knocking down Nep1 pan-neuronally decreases 3 hr aversive olfactory memory. Student's t test, *p < 0.05 (n = 13). **G** Nep1 KD in DANs only during adulthood resulted in enhanced memory acquisition. D – development; A – adulthood. Student's t test, *p < 0.05 (n = 6,8; 7,6). All graphs depict mean + SEM. White dotted lines on micrographs outline the mushroom body heel (A, D) or whole brain (E), Scale bar: 20 µm (A, D) or 50 µm (E).

**圖說中譯：** **圖 6｜Neprilysin 1 敲降模擬 Stromalin 敲降之效應。** (A) 成蟲雌蠅 DAN 敲降 *Nep1* 提高 PPL1-γ1pedc 之 Syt:eGFP（`***p < 0.001`，`n = 9, 11`）。(B–C) DAN 敲降 *Nep1* 增強學習獲得（`*p < 0.05`，`n = 11, 12`）與 3 小時中期記憶（`***p < 0.001`，`n = 12, 11`）。(D) 三齡晚期幼蟲 DAN 敲降 *Nep1* 提高 PPL1-γ1pedc 之 Syt:eGFP（Mann–Whitney U，`**p < 0.01`，`n = 13`）。(E–F) 全神經元敲降 *Nep1* 提高全腦 Syt:eGFP（`****p < 0.0001`，`n = 13, 14`），但降低 3 小時記憶（`*p < 0.05`，`n = 13`）。(G) TARGET 系統僅於成蟲期（D: 18 °C, A: 30 °C）於 DAN 敲降 *Nep1* 即增強學習獲得（`*p < 0.05`，`n = 6, 8; 7, 6`）。比例尺 20 µm（A, D）或 50 µm（E）。

**解讀：** (1) **圖 6G 的關鍵視覺與設計陷阱**：全程 18 °C 對照組的 PI（灰柱 ~0.84）竟然比成蟲升溫 30 °C 的對照組（灰柱 ~0.70）高出一大截，而 30 °C 實驗組（~0.87）其實只與 18 °C 對照組（~0.84）相近！換言之，30 °C 本身壓低了對照組表現（或單獨拆成兩組 *t* 檢定而未做雙因子交互作用 ANOVA），且樣本數僅 `n = 6–8`、缺少「只於發育期敲降、成蟲期關閉」的對稱條件與成蟲期 TARGET 的 Syt:eGFP 成像（不知道成蟲期敲降 *Nep1* 是否真的增加了突觸囊泡數）。(2) 圖 6D 三齡幼蟲 Syt:eGFP 雖達 `**p < 0.01`，但由圖面判讀增幅僅約 **10%**（100% → ~110%），遠小於成蟲的 ~35%（圖 6A）與圖 1A *Stromalin* KD 在 5 d AEL 的 ~36%。

#### 3.5 Nep1 限制電擊誘發的多巴胺釋放，且受 unc-104 囊泡順向運輸與 Nep1 過量表現雙向驗證

活體 `GRAB_DA2m` 成像（圖 7B）顯示，面對 12 次 90 V 電擊，對照組在後半段（第 7–12 次）多巴胺釋放顯著衰減，而 DAN *Nep1* KD 組衰減較緩和，後半段曲線下面積（AUC）顯著高於對照（Mann–Whitney U，`*p < 0.05`，`n = 12`，約 `1.1 × 10³` vs `1.7–1.8 × 10³`），重現前作 *Stromalin* KD 引起突觸後 cAMP 持續偏高的形態（圖 7A 重製自 Phan et al. 2019）。同時敲降順向囊泡運輸馬達 `unc-104` 可完全拯救 *Nep1* KD 的 3 分鐘學習增強（圖 7C，ANOVA＋Tukey，`n = 13, 13, 12, 12`）、3 小時記憶增強（圖 7D，`n = 7, 6, 7, 6`）以及 γ1pedc 末端 Syt:eGFP 上升（圖 7E，Kruskal–Wallis＋Dunn，`n = 16, 14, 14, 12`），並使 Syt:eGFP 同步堆積於 PPL1 胞體內（圖 7F，對照 ~100% → `unc-104` KD ~280%、雙敲降 ~250%，`****p < 0.0001`）。

最後，利用 `Nep1^EY21255`（據 Turrel et al. 2017 可使 *Nep1* mRNA 升至 2.4 倍）於 DAN 過量表現 *Nep1*：單獨過量表現於圖 8A–B 不影響 3 小時記憶（`n = 15, 14, 14`）與 γ1pedc Syt:eGFP（`n = 15, 17`）；但與 *Stromalin* RNAi 共同表現時，完全將 *Stromalin* KD 的 3 小時記憶增強拉回對照水準（圖 8C，`SA RNAi` vs `SA RNAi + Nep1 OE` `**p < 0.01`，`n = 9, 9, 8, 8`），並將成蟲 γ1pedc Syt:eGFP 拉回對照水準（圖 8D，`SA RNAi` vs `SA RNAi + Nep1 OE` 僅 `*p < 0.05`，`Control vs SA RNAi` 與 `Nep1 OE vs 雙表現` 為 `****p < 0.0001`，`n = 16, 18, 18, 17`；惟此批單獨 *Nep1* OE 卻出現 Syt:eGFP 顯著下降 `***p < 0.001`，與圖 8B 不符）；在三齡晚期幼蟲，共同表現則部分降低 *Stromalin* KD 的 Syt:eGFP，但仍顯著高於對照（圖 8E，`*p < 0.05`，`n = 12, 19, 15, 17`）。此外，正文亦報告未隨本機 PDF 取得之補充圖 3（Supplementary Fig. 3A–E）：於 DAN 同時敲降 *Nep1* 與 *Stromalin* 不產生加成性記憶增強（Supp. Fig. 3A）；全神經元單獨過量表現 *Nep1* 不改變記憶（Supp. Fig. 3B）且全腦 Syt:eGFP 僅呈上升趨勢（Supp. Fig. 3C），但與全神經元 *Stromalin* KD 共同表現時可反轉全腦 Syt:eGFP 上升（Supp. Fig. 3E）並消除記憶增強——不過記憶表現反而低於對照組（Supp. Fig. 3D）。

![Figure 7：Nep1 限制電擊誘發的多巴胺釋放，且 unc-104 敲降拯救 Nep1 KD 表型](../../assets/pimenov2026-fig7.jpg)

<small>圖片出處：Pimenov, MacMullen, Ezeh et al. *Communications Biology* 9:441 (2026)，Figure 7。CC BY 4.0（© Crown 2026）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13021968/)。</small>

> **原圖說（Figure 7）：** **Fig. 7 | Like Stromalin, Neprilysin 1 appears to limit synaptic vesicle numbers.** **A** SA KD in DANs resulted in increased cAMP release in response to electric shocks. The mean responses are shown as dark lines and SEM as shaded areas. R = ratio of CFP/YFP fluorescence intensity of cAMP reporter Tepacvv (n = 18). Data reproduced and adapted from9. **B** Left. Dopamine release in response to 12 electric shock pulses (90 V, 1.25 s each, red bars) measured using GRABDA2m. The mean responses shown as dark lines and SEM as shaded areas. Right. Quantification of second half of shock responses (7-12) as the area under the curve. Mann-Whitney U test, *p < 0.05 (n = 12). **C** Concurrent Nep1 and unc-104 KD in DANs rescues the learning enhancement of Nep1 KD only. One-Way ANOVA with Tukey's post hoc, *p < 0.05, ***p < 0.001 (n = 13,13,12,12). **D** Concurrent Nep1 and unc-104 KD in DANs rescued the intermediate (3 hr) memory enhancement seen in Nep1 KD flies. One-Way ANOVA with Tukey's post hoc, *p < 0.05, **p < 0.01 (n = 7,6,7,6). **E** Simultaneous KD of Nep1 and unc-104 in DANs normalized the Syt:eGFP levels in the PPL1-γ1pedc terminals of adult female flies. Kruskal-Wallis test with Dunn's post hoc, *p < 0.05, **p < 0.01 (n = 16,14,14,12). All data points were normalized to the control group average (in %). **F** Simultaneous KD of Nep1 and unc-104 in DANs, like unc-104 KD alone, increases Syt:eGFP levels in the cell bodies of PPL1 DANs. Kruskal-Wallis test with Dunn's post hoc, *p < 0.05, ****p < 0.0001 (n = 16,14,14,12). All data points were normalized to the control group average (in %). All graphs depict mean + SEM. White dotted lines on micrographs outline the mushroom body heel (E) or cell bodies (F). Scale bar: 20 µm (E) or 10 µm (F).

**圖說中譯：** **圖 7｜如同 Stromalin，Neprilysin 1 似乎限制突觸囊泡數量。** (A) DAN 敲降 *Stromalin* 提高電擊誘發之突觸後 cAMP 訊號（`Tepac^vv`，`n = 18`，重製改繪自 Phan et al. 2019）。(B) 左：以 `GRAB_DA2m` 量測 12 次 90 V 電擊誘發之多巴胺釋放；右：後半段（第 7–12 次電擊）曲線下面積定量（Mann–Whitney U，`*p < 0.05`，`n = 12`）。(C–D) DAN 同時敲降 *Nep1* 與 *unc-104* 拯救學習獲得（`n = 13, 13, 12, 12`）與 3 小時中期記憶增強（`n = 7, 6, 7, 6`；One-Way ANOVA＋Tukey）。(E) 雙敲降使成蟲雌蠅 PPL1-γ1pedc 末端 Syt:eGFP 回到對照水準（Kruskal–Wallis＋Dunn，`n = 16, 14, 14, 12`）。(F) 單獨或同時敲降 *unc-104* 均使 PPL1 胞體 Syt:eGFP 大幅上升（`n = 16, 14, 14, 12`）。比例尺 20 µm（E）或 10 µm（F）。

**解讀：** (1) **圖 7B 缺乏對前半段（第 1–6 次電擊）與全程 AUC 的統計報告**，且視覺上 `Nep1 RNAi` 曲線在後半段與對照組的 SEM 陰影大面積重疊，僅靠事後挑選「後半段 7–12 次電擊」達 `*p < 0.05`。(2) **圖 7F 出現 `Nep1` 單敲降胞體上升的邊緣訊號（`p = 0.06`）**，由約 100% 升至約 160%，若 *Nep1* KD 真在胞體端就已提高 Syt:eGFP 表現，將支持「囊泡生成增加」假說，但圖 7F 同時顯示 `unc-104` 單敲降組的胞體堆積（~280%）甚至略高於雙敲降組（~250%，ns），未見額外加成。(3) **圖 7C–D 中 `unc-104` 單獨敲降未重現前作的學習損害**（對照組無異，ns），雖然末端 Syt:eGFP 已顯著下降逾三成（圖 7E，`**`），作者歸因於實驗室搬遷等環境差異，顯示 `unc-104` 行為表型具環境敏感度。(4) 圖 7A 圖說誤寫成「cAMP release」（cAMP 為胞內第二信使而非釋放物質）。

![Figure 8：過量表現 Nep1 拯救 Stromalin RNAi 引起之記憶與突觸囊泡增強，以及總結模型](../../assets/pimenov2026-fig8.jpg)

<small>圖片出處：Pimenov, MacMullen, Ezeh et al. *Communications Biology* 9:441 (2026)，Figure 8。CC BY 4.0（© Crown 2026）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13021968/)。</small>

> **原圖說（Figure 8）：** **Fig. 8 | Overexpressing Neprilysin 1 rescues Stromalin RNAi effects on enhanced learning and increased synaptic vesicle numbers.** **A** Overexpressing Nep1 in DANs did not lead to changes in flies' intermediate memory retention when compared to the genetic controls. One-Way ANOVA with Tukey's post hoc (n = 15,14,14). **B** Nep1 overexpression in dopaminergic neurons did not change Syt:eGFP fluorescence intensity in the PPL1-γ1pedc. Mann-Whitney U test (n = 15,17). All data points were normalized to the control group average (in %). **C** Nep1 overexpression with a simultaneous SA KD resulted in a rescue of a memory enhancement caused by SA KD alone. One-Way ANOVA with Tukey's post hoc, **p < 0.01 (n = 9,9,8,8). **D** Nep1 overexpression with concurrent SA KD resulted in a rescue of a synaptic vesicle pool size enhancement in the PPL1-γ1pedc observed upon SA KD alone. One-Way ANOVA with Tukey's post hoc, *p < 0.05, ***p < 0.001, ****p < 0.0001 (n = 16,18,18,17). All data points were normalized to the control group average (in %). **E** Nep1 overexpression combined with SA KD in dopaminergic neurons of late 3rd instar larvae resulted in a significant decrease in fluorescence intensity in the PPL1-γ1pedc when compared to SA KD alone. One-Way ANOVA with Tukey's post hoc, *p < 0.05, ****p < 0.0001 (n = 12,19,15,17). All data points were normalized to the control group average (in %). **F** A summary of the findings presented in this paper. Our current hypothesis is that Nep1 expression levels are set by the cohesin complex during a previously identified critical developmental window at the 3rd instar larval stage and the expression level changes persist into adulthood, resulting in the learning and synaptic vesicle numbers phenotypes observed. Created in BioRender. Pimenov, I. (2026) https://BioRender.com/6tajfd8. All graphs depict mean + SEM. White dotted lines on micrographs outline the mushroom body heel. Scale bar: 20 µm.

**圖說中譯：** **圖 8｜過量表現 Neprilysin 1 拯救 Stromalin RNAi 的學習增強與突觸囊泡增加效應。** (A–B) 於 DAN 單獨過量表現 *Nep1* 不改變 3 小時記憶（`n = 15, 14, 14`）或 γ1pedc Syt:eGFP（`n = 15, 17`）。(C–D) 同時過量表現 *Nep1* 與敲降 *Stromalin* 拯救 3 小時記憶增強（`**p < 0.01`，`n = 9, 9, 8, 8`）與成蟲 γ1pedc Syt:eGFP 上升（`n = 16, 18, 18, 17`）。(E) 於三齡晚期幼蟲，共同表現顯著降低 *Stromalin* KD 之 Syt:eGFP，但仍高於對照（`n = 12, 19, 15, 17`）。(F) 本篇假說總結圖：黏連蛋白複合體於三齡幼蟲關鍵窗設定 *Nep1* 表現量並延續至成蟲，進而調控突觸囊泡數與學習。比例尺 20 µm。

**解讀：** (1) **雙 UAS 稀釋對照未設，且 *Nep1* OE 單獨表型自相矛盾**：在圖 8C–E 的救援實驗中，實驗組（`SA RNAi + Nep1 OE`）攜帶兩套 UAS（加 `Syt:eGFP` 共三套），而單敲降組（`SA RNAi`）只帶較少 UAS，未以 `UAS-GFP` 或 `UAS-Luciferase` 平衡 GAL4 稀釋效應；更明顯的是，單獨 `Nep1 OE` 在圖 8B 毫無變化（~100%，ns），在圖 8D 卻顯著降至約 75%（`***p < 0.001`），兩批同基因型實驗結果互相矛盾，作者雖在正文承認但無解釋。(2) **未直接測 `Nep1 OE` 是否逆轉 *Stromalin* KD 的電擊多巴胺釋放，也未做電顯直接計數突觸囊泡**：本篇全文所有「突觸囊泡數增加」皆以過量表現的 `UAS-Syt:eGFP` 螢光強度作為代理指標，未如前作（Phan et al. 2019）以電顯確認 *Nep1* KD 是否真的使囊泡顆數翻倍。(3) **圖 8A 單獨有 3 組基因型對照（含 `Nep1 OE/+`），全篇其餘行為圖（圖 3、4D、6B–C、6F–G、7C–D、8C）卻全缺 `UAS/+` 單親本對照**。

### 四、討論

- **黏連蛋白病轉譯意義（中等推論）**：作者指出小鼠與人類黏連蛋白病 RNA-seq 資料集中亦常見 *NEP*（*MME*）以及 *CAMKK1/2*（*CG17698* 同源）與 *SUZ12* 失調，加上成蟲期敲降 *Nep1* 即可影響學習，提出成蟲期調控下游分子的可能性。此連結仍屬跨物種相關性，且全腦敲降 *Nep1* 在果蠅實為「損害記憶」，與 DAN 專一敲降方向相反，臨床外推需高度謹慎。
- **全腦 vs DAN 方向反轉的解釋（弱證據）**：作者推測全神經元 *Stromalin* KD 增強記憶、全神經元 *SMC1* 或 *Nep1* KD 卻損害記憶，是因為 *Stromalin* RNAi 敲降效率較低或具細胞特異性（只在 DAN 強烈降 *Nep1*）。此假說未經單細胞驗證。
- **Nep1 分子機制的開放缺口（誠實自陳）**：作者坦承完全不知道位於細胞膜外側的金屬肽酶 Nep1 透過切割哪一種神經胜肽或膜蛋白受質，去跨膜影響突觸囊泡數量。

### 五、問題與限制

1. **缺乏 *Nep1* 敲降與過量表現的電顯突觸囊泡直接計數與直接生化受質**：全文以過量表現之 `UAS-Syt:eGFP` 螢光強度作為囊泡數代理指標，未以電顯驗證真實囊泡數量與緻密核心囊泡變化，也未確認 *Nep1* 催化的胜肽受質。
2. **成蟲期 TARGET 實驗不對稱且未測囊泡標記**：圖 6G 僅測 3 分鐘學習獲得，未測 3 小時記憶、未測「僅發育期敲降」、未測成蟲期敲降後的 Syt:eGFP 與 `GRAB_DA2m` 多巴胺釋放，且 18 °C 與 30 °C 對照組基線差異顯著（~0.84 vs ~0.70）。
3. **跨實驗對照組與 GAL4 稀釋控制不足**：除了圖 8A 之外，幾乎所有行為與成像實驗均缺 `UAS/+` 單親本對照；圖 7C–F 與圖 8C–E 的雙轉基因救援實驗均未補上中性 `UAS` 載體以排除 GAL4 稀釋效應。
4. **補充資料（Supplementary Figs. 1–3、Table 1、Data 1–6）未隨本機 PDF 取得**：第二條 *Nep1* RNAi（Supp. Fig. 2）、雙敲降無加成性與全腦救援（Supp. Fig. 3）、基因型表（Supp. Table 1）與精確統計值（Supp. Data 5）均無法由本機 PDF 核對，僅能依正文轉述。
5. **本庫稽核出之論文內部不一致與方法學問題**：
   - **RT-qPCR 管家基因漂移未校正**：圖 4C 的 nCounter 顯示 *SMC1* KD 使 *Gapdh2* 顯著上升 **1.36 倍**（`p = 0.000096`），但圖 4F 仍以 *Gapdh2* 單一常態化計算 `Nep1/Gapdh2`，誇大了 *Nep1* 降幅（校正後實際約 0.65，而非圖上 ~0.48）。
   - **nCounter 生物重複數前後矛盾**：方法節（p. 14）寫 `4 biological replicates per experiment`，圖 4A 圖說卻寫 `n = 3`。
   - **同基因型 `Nep1 OE` 成像結果自相矛盾**：圖 8B 顯示 DAN `Nep1 OE` 不改變 γ1pedc Syt:eGFP（ns），圖 8D 同樣基因型卻顯著下降（`***p < 0.001`）。
   - **基因編號、圖號與術語筆誤**：正文與圖 2–4 全寫 `CG17698`，討論節（p. 12）誤植為 `CG17689`；正文 p. 2 將 `ΔTH-D'-GAL4` 幼蟲表現模式誤引為 `Fig. 1A`（實為 `Fig. 1B`）、p. 4 將 *SMC1* KD nCounter 誤引為 `Fig. 4A, B`（實為 `Fig. 4C`）；PI 全稱於正文稱 `performance index`、方法節（p. 14）卻寫 `preference index`；二階篩選中 *Lkr* RNAi 的 Syt:eGFP 比值約 0.75（下降 25%，圖 2B），圖 5B 獨立重測卻顯著上升約 16%（`**p < 0.01`）。
   - **圖 7A 圖說誤稱「cAMP release」**，且圖 1A 僅報告單一 `n = 14, 15` 涵蓋四組數據，圖 4C 與圖 5A 均漏報 `n`。
   - **成蟲成像全限雌蠅，行為混用兩性未分性別分析**；且除兩階段篩選外，正式行為與成像實驗未註明盲測。

### 六、未來

作者自陳未來方向包括：驗證黏連蛋白其他亞基（如 SMC3、Rad21）是否同樣調控 *Nep1*；於成蟲期誘導過量表現 *Nep1* 檢驗是否真能逆轉發育期黏連蛋白缺失造成的行為表型；鑑定 Nep1 在果蠅 DAN 內的真實胜肽或蛋白受質；以及檢驗另一批通過篩選的基因（*CG17698*、*COX7C*、*ttm2*）是否直接調控突觸囊泡生成。

在本庫的脈絡中，本篇將 [[t-dopamine-to-plasticity]] 往前推進到「多巴胺釋放端突觸囊泡庫大小的轉錄與肽酶調控」，與同期探討 KC 突觸前囊泡池（Rab3）的 Sachidanandan 2026（待收錄）形成突觸前兩端的鏡像對話，亦與 [[s-tomchik-2009-camp-dynamics]]（同一 Davis 實驗室之突觸後 cAMP 成像）直接銜接。

尚未被回答的核心問題是：(1) Nep1 在 DAN 細胞膜外切割何種受質才能遠距改變胞體囊泡生成或末端囊泡庫？(2) 在成蟲期單獨過量表現 *Nep1*（而非全程過量表現）是否真能拯救發育期 *Stromalin*/*SMC1* 缺陷？(3) 囊泡數倍增帶來的「學習增強」是否伴隨過度泛化、能量負擔或遺忘異常等代價？

---

## 相關

- [[t-dopamine-to-plasticity]] — 補上多巴胺神經元釋放端以黏連蛋白—Nep1 軸線限制突觸囊泡庫大小與電擊多巴胺釋放的分子機制
- [[e-ppl1-gamma1pedc]] — 本篇微量 RNA-seq（25 顆三齡幼蟲細胞）、Syt:eGFP 成像與 `GRAB_DA2m` 電擊多巴胺釋放的核心靶點
- [[e-th-gal4]] — 本篇一、二階 RNAi 篩選（163 條）與所有成蟲 DAN 功能實驗的主力驅動品系
- [[e-dopaminergic-neuron]] — 檢驗記憶抑制基因 *Stromalin*、*SMC1*、*Nep1* 調控突觸囊泡與多巴胺釋放之細胞群
- [[e-gal80ts]] — 圖 6G 以 TARGET 系統證明僅於成蟲期敲降 *Nep1* 即足以增強學習獲得
- [[c-performance-index]] — 3 分鐘學習獲得與 3 小時中期記憶之 T-maze 評分指標
- [[e-t-maze]] — 行為篩選與複驗儀器
- [[s-tomchik-2009-camp-dynamics]] — 同屬 Ronald L. Davis 團隊之前作脈絡（突觸後 cAMP 成像）
- [[numbers]] — 登記 160 DEGs、163 條 RNAi 篩選漏斗、nCounter 表現比值、*Nep1* 行為與成像樣本數
- 待開頁面：`e-stromalin`、`e-neprilysin-1`、`e-unc-104`、`e-grab-da`、`e-nsyb-gal4`、`c-memory-suppressor-gene`

## 出處

Pimenov, I., MacMullen, C. M., Ezeh, C., Dwijesha, A. S., David, J., Eswaran, A., Davis, R. L., & Phan, A. (2026). Dopamine neuron specific RNA-sequencing reveals Neprilysin 1 acts downstream of the cohesin complex to suppress learning. *Communications Biology*, 9, 441. https://doi.org/10.1038/s42003-026-09690-z

本篇為 CC BY 4.0 開放取用（© Crown 2026），圖片與文字依授權可自由使用與重製並標明出處。全文見 <https://pmc.ncbi.nlm.nih.gov/articles/PMC13021968/>。
