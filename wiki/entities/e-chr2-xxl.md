---
title: ChR2-XXL（藍光活化通道；亦寫作 Chr2XXL、chop2^XXL^）
created: 2026-12-04
updated: 2026-12-07
tags: [entity, active, mb-learning]
confidence: medium
---

# ChR2-XXL（藍光活化通道；亦寫作 Chr2XXL、chop2^XXL^）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **通道視紫質（channelrhodopsin, ChR2）**：一種照光就打開、讓正離子流進細胞的膜蛋白。把它裝在特定神經元上，照光就能讓那群神經元放電；這種作法叫**光遺傳（optogenetics）**。
- **效應器（effector）／驅動品系（driver）**：前者帶著通道蛋白的基因（寫成 `UAS-…` 或 `LexAop-…`），後者決定哪些細胞會製造它（見 [[e-split-gal4]]）。兩者都在的果蠅才會真的做出通道蛋白。
- **取代學習（US substitution）**：訓練時不給糖或電擊，改用光直接打開某一群神經元來當增強訊號（見 [[c-us-substitution]]）。
- **LexA 系統**：與 GAL4／UAS 互不干擾的第二套驅動—效應器配對，寫成 `…-LexA` 配 `LexAop-…`；要在同一隻動物上分別控制兩群細胞時用它。**TH-LexA**、**R58E02-LexA** 就是這套的驅動品系（見 [[e-th-gal4]]、[[e-r58e02]]）。
- **ΔPI**：[[s-tumkaya-2025-synthetic-memory-inception]] 用的讀數，是訓練前後兩個偏好指數之差（見 [[c-performance-index]] 陷阱 8）。**WALISAR** 是該篇的單隻果蠅風光自投裝置。
- **CsChrimson、Chrimson**：紅光活化的通道視紫質，本頁統稱「Chrimson 類通道」（見 [[e-cschrimson]]）。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**ChR2-XXL 是通道視紫質 2 的一個變體，特點有兩個：表現量高、通道開得久。** 因此它在比原版低好幾個數量級的光強下就有效。三篇來源都用它當藍光側的效應器。其中兩篇把它與紅光側的 Chrimson 類通道放在同一隻動物上，用來分別控制兩群細胞——**但那建立在「兩種顏色互不干擾」這個前提上，而本庫的來源沒有一篇檢驗過它**（[[s-tumkaya-2025-synthetic-memory-inception]] 的來源頁已搜過 `spectral`、`crosstalk`，只命中論文承接前人工具時的那一句宣告；本庫先前把它寫成定論，2026-11-26 更正）。

**全反式視黃醛（all-trans-retinal）在三篇裡的處理方式不同，不要以為有統一慣例。** 這個分子是通道視紫質的發色團；[[e-cschrimson]] 一定要補餵，ChR2-XXL 則是「不補也能用、補了會更強」（[[s-toshima-2026-individual-dan-multifunction]] 寫「已知會提高本效應器的效能」，引 Dawydow 等 2014）。三篇的實際做法是：

| 來源 | ChR2-XXL 組餵不餵視黃醛 |
|---|---|
| [[s-toshima-2026-individual-dan-multifunction]] | **不餵**（只有 CsChrimson 組加 400 µM）。但有一次例外：為了追查 DAN-d1 的陰性結果，刻意把 ChR2-XXL 的幼蟲養在加視黃醛的食物上，結果**測不到嫌惡記憶** |
| [[s-franke-2026-octopamine-tunes-dan]] | 以 chop2^XXL^ 做的實驗沒有提到視黃醛；以姊妹變體 chop2^XXM^ 重做的那一組**食物加 250 µM** |
| [[s-tumkaya-2025-synthetic-memory-inception]] | **餵**：全程黑暗飼養，實驗前 2 天換成含 0.5 mM 全反式視黃醛的飼料。該篇的**全合成**實驗同時帶 Chrimson 與 Chr2XXL，所以餵視黃醛不是專為 ChR2-XXL 而設；**但只帶 Chr2XXL 的那幾套（真氣味配藍光）也照樣餵了** |
| [[s-charonitakis-2026-dishabituation-circuit]] | **不餵**（該篇寫明 ChR2-XXL 是 ChR2 的 D156C 突變型，開放狀態延長、不需補充視黃醛）；BDSC #58374 |

所以「這一組有沒有補視黃醛」是跨篇比較活化強度時必須對齊的第二個變數（第一個是光強度，見下）。

原始描述出自 Dawydow 等 2014（本庫未收錄該篇）。[[s-toshima-2026-individual-dan-multifunction]] 與 [[s-franke-2026-octopamine-tunes-dan]] 都引用它；[[s-tumkaya-2025-synthetic-memory-inception]] 的來源頁沒有這筆引用的記載（`grep -ril dawydow wiki/` 只命中前兩篇）。品系編號 BDSC 58374（`UAS-ChR2-XXL`）；`LexAop-Chr2XXL` 版本見下表。

**名字在三篇來源裡寫法不同**：Toshima 2026 寫 `ChR2-XXL`，Tumkaya 2025 寫 `Chr2XXL`（該篇另寫作 ChrXXL），Franke 2026 寫 `chop2^XXL^`。**三者指同一個工具。** Franke 2026 另外用了姊妹變體 `chop2^XXM^`，那**不是**同一個東西（見「引用時的陷阱」第 1 條）。

## 庫內的用法

| 來源 | 裝在哪裡、怎麼給光 | 得到什麼 |
|---|---|---|
| [[s-tumkaya-2025-synthetic-memory-inception]]（成蟲） | `LexAop-Chr2XXL`（品系由 Christian Wegener 提供），配 `TH-LexA`（嫌惡側）或 `R58E02-LexA`（獎賞側）。藍光 LED 由上方照整條通道，峰值 **460 nm**（WALISAR 裝置為 470 nm）；**強度論文未給** | 以藍光代替電擊或糖寫入記憶，同時用紅光的 Chrimson 代替氣味。**嫌惡制約用 12 次脈衝一次就成功，獎賞制約用 12 次脈衝完全失敗，改成 60 秒訓練期最初 3 秒只給一次才做出來**；理由是這個通道關得慢 |
| [[s-franke-2026-octopamine-tunes-dan]]（幼蟲） | `chop2^XXL^` 配 `Tdc2-GAL4`（章魚胺／酪胺神經元）、`R58e02-GAL4`（pPAM）、`SS24765`、`SS25844`（逐型章魚胺神經元）。**另有一組 `MB054>chop2^XXL^` 的資料，但那是該篇對前人既有資料的重新分析，不是它自己做的實驗**（見 [[e-mb054b]]）。**475 nm 連續藍光，兩種強度：約 10⁻¹ 與約 10⁻⁴ mW/mm²**；培養瓶以紅色膜包覆，避免環境藍光持續活化 | 光取代學習。**光強降一千倍（10⁻¹ → 10⁻⁴ mW/mm²），pPAM 那一組的學習指數只由約 0.50 掉到約 0.31**（P ＝ 0.0089）——顯著變弱，但遠不是按比例變小，低光強下仍然學得起來。另以 `chop2^XXM^` 重做，用來排除「順序效應是 chop2^XXL^ 的長開放時間造成的」 |
| [[s-toshima-2026-individual-dan-multifunction]]（幼蟲） | `UAS-ChR2-XXL`（BDSC 58374）配 `TH-Gal4`、`R58E02-Gal4` 與四條 split-GAL4。**470 nm，120 µW/cm²（學習實驗）或 1000 µW/cm²（爬行、藥理實驗，以及方法節所列的光偏好實驗——⚠️ 但圖 7 的圖說寫的是「weak blue light」，與方法節對不上，見該來源頁的單篇自身不一致戊項）** | 既當虛擬 US 寫入記憶，也當即時活化工具測爬行。**兩個與本通道直接有關的發現**：(1) DAN-d1 在十倍強的光下做不出嫌惡記憶，養在加了全反式視黃醛的食物上（已知會提高本通道效能）也做不出；(2) **用本通道時，DAN-d1 與 DAN-f1 建立的記憶只在測驗時也給光才提取得到**（DAN-g1 與 `MB054B` 不受此限，黑暗中也提取得到）；換成 CsChrimson 之後，前兩者的記憶在黑暗中也提取得到——**作者據此呼籲不要把不同的光遺傳效應器當成可互換的工具** |
| [[s-charonitakis-2026-dishabituation-circuit]] | 裝在 KC 三葉、DAN（全群／PAM／PPL1 四型／PPL1 分型）、MBON 11／16／17／18／8／9、橢球體；**460 nm 藍光連續 3 秒**，三種強度由 LED 電位 4.5／5／6 V 產生，以 UNI-T UT383S 照度計量得 **2.7 Klx／3.5 Klx／17 Klx** | **本庫第一次看到有人用光活化「取代」一個行為刺激**：藍光 3 秒放在原本給電擊或酵母味的時間點上。因此全篇的劑量—反應曲線都是「光強度」而不是「刺激強度」。**三種強度的效果常常不是單調的**（PAM 只有 17 Klx 有效、PPL1-γ2α′1 只有低強度有效），而該篇沒有量過任何一條品系的表現量，所以**劑量差異無法區分「細胞的閾值不同」與「品系的表現量不同」** |

數值見 [[numbers]]。

## 引用時的陷阱

1. **`chop2^XXM^` 不是 `chop2^XXL^`。** [[s-franke-2026-octopamine-tunes-dan]] 兩者都用，而且正是用 XXM 當對照來排除 XXL 的長開放時間。看到 XX 開頭的縮寫要讀完最後一個字母。
2. **兩篇的光強度單位不同、換算之後差距很大，第三篇根本沒給。** 把有數字的兩篇換成同一個單位（本庫換算，論文沒有並列）：

   | 來源 | 原文寫法 | 換算成 mW/mm² |
   |---|---|---|
   | Franke 2026「強」 | 約 10⁻¹ mW/mm² | 0.1 |
   | Franke 2026「弱」 | 約 10⁻⁴ mW/mm² | 0.0001 |
   | Toshima 2026「強」 | 1000 µW/cm² | 0.01 |
   | Toshima 2026「弱」 | 120 µW/cm² | 0.0012 |
   | Tumkaya 2025 | 未給 | — |

   **Franke 的「強」是 Toshima 的「強」的十倍，而 Franke 的「弱」比 Toshima 的「弱」還低一個數量級。** 所以「強光」「弱光」這兩個詞在兩篇裡指的不是同一件事，跨篇比較活化強度一定要先換算。（1 µW/cm² ＝ 10⁻⁵ mW/mm²。）
3. **這個通道關得慢，而三篇來源各以不同方式處理它。** [[s-tumkaya-2025-synthetic-memory-inception]] 把獎賞制約由 12 次脈衝改成「60 秒訓練期的最初 3 秒只給一次」（**論文並列了兩個理由——方法節說通道關得慢、討論節說 12 脈衝試過沒成功——沒有說哪一個才是決定依據**，該來源頁已記為單篇自身不一致）。[[s-franke-2026-octopamine-tunes-dan]] 改用姊妹變體 chop2^XXM^ 重做，專門用來排除長開放時間的影響。[[s-toshima-2026-individual-dan-multifunction]] **沒有為此改設計**，但在圖 5A 事後觀察到 `TH-Gal4` 組熄燈之後尾速的壓抑還延續一段，並歸因於慢關閉（該篇換用 CsChrimson 的理由是另一件事：紅光本身引起的光反應較輕微）。**「效果限於光照期間」這個前提，在用這個通道時不成立。**
4. **活化強度與行為效果不是單調關係。** Toshima 2026 的 DAN-d1 在低強度下做得出嫌惡記憶、在十倍強度下做不出，養在加視黃醛的食物上（更有效的活化）也做不出。**所以「光更強＝活化更強＝效果更大」在本庫至少有一個反例。** 這與 Franke 2026 的方向相反（該篇是光強降低、分數也降低），兩者不構成矛盾——測的是不同細胞、不同記憶，但並列起來說明劑量關係要逐案驗證。
5. **本庫三篇都沒有量過「照這個光，細胞實際放了多少電」。** 三篇都把光強度當成活化強度的代理。Tumkaya 2025 連光強度本身都沒給，所以該篇的活化程度在本庫無法與其他兩篇比較。？待查

## 相關

- 其他光遺傳工具：[[e-cschrimson]]、[[e-dtrpa1]]、[[e-p2x2]]、[[e-shibire-ts]]、[[e-tnt]]、[[e-kir2-1]]
- 驅動品系：[[e-split-gal4]]、[[e-th-gal4]]、[[e-r58e02]]、[[e-tdc2-gal4]]、[[e-mb054b]]
- 概念：[[c-us-substitution]]、[[c-cs-us-timing]]、[[c-performance-index]]
- 來源：[[s-tumkaya-2025-synthetic-memory-inception]]、[[s-franke-2026-octopamine-tunes-dan]]、[[s-toshima-2026-individual-dan-multifunction]]
