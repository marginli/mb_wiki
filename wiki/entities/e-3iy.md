---
title: 3IY（3-碘-L-酪胺酸，酪胺酸羥化酶抑制劑）
created: 2026-12-04
updated: 2026-12-23
tags: [entity, active, mb-learning]
confidence: medium
---

# 3IY（3-碘-L-酪胺酸，酪胺酸羥化酶抑制劑）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **酪胺酸羥化酶（tyrosine hydroxylase, TH）**：把酪胺酸變成 L-DOPA 的酵素，是多巴胺合成路徑的限速步驟。在果蠅由 *ple* 基因編碼（見 [[e-th-gal4]]）。
- **3IY（3-iodo-L-tyrosine，3-碘-L-酪胺酸）**：酪胺酸的類似物，抑制 TH，因此**擋住多巴胺的合成**。餵食給藥。（抑制的動力學型態——競爭性或非競爭性——本庫兩篇來源都沒有寫，Toshima 原文 grep `competitive` 零命中：`？待查`。）
- **藥理 vs 遺傳**：3IY 是藥理手段（急性、可逆、劑量可調、作用全身）；RNA 干擾或突變是遺傳手段（長期、可限定細胞、但會引發發育補償）。
- **PPL1、MBON-α2sc**：成蟲腦中一群傳遞懲罰訊號的多巴胺神經元，以及讀取 α2 區室的那一型蕈狀體輸出神經元（見 [[e-ppl1-alpha3]]、[[e-mbon-alpha2sc]]）。
- **CS+／CS−**：訓練時與懲罰配對的氣味，以及同一次訓練也聞過、但沒有配對的對照氣味。**log₁₀ 比值**＝兩者鈣反應相除再取對數，0 表示兩個氣味反應一樣大。
- **美金剛（memantine）、抑制型 DREADD**：擋 NMDA 受體的藥，以及一種只有餵了配對藥物（CNO）才會把目標神經元關小的人工受體。兩者與 3IY 作用在不同位置。
- **TH-RNAi**：用 RNA 干擾把 *ple*（編碼 TH 的基因）的表現壓低，作用從發育期就開始。**尾速（tail speed）**是幼蟲爬行分析裡衡量前進快慢的指標（見 [[c-larval-chemotaxis]]）。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**3IY 是本庫兩篇來源共用的「把多巴胺關小」的藥理工具。** 它的價值在於與遺傳手段互補：遺傳手段可以只動幾顆細胞但會被發育補償掩蓋，3IY 動的是全身但只要幾小時、而且時間點可以選在訓練之後。

**但它在兩篇裡的份量不同，不要併成一句話。** [[s-matsuno-2026-age-related-memory-generalization]] 把它當成**三種作用位置不同的救援手段之一**（另兩種是美金剛與抑制型 DREADD），三者結果一致，所以它是旁證。[[s-toshima-2026-individual-dan-multifunction]] 則是**只有它撐得住**：同篇的遺傳手段（TH-RNAi）效果微弱——彎曲只降一點點，**尾速完全不受影響（圖 8E 標 ns）**——而作者的結論句自己寫明「這個結論**主要**建立在以 3IY 急性抑制酪胺酸羥化酶上」。

巧合的是，兩篇的餵食濃度相同（5 mg/ml），但給藥時機與時長不同（見下表）——**所以兩篇的「抑制程度」不可直接比較。**

## 庫內的用法

| 來源 | 怎麼給 | 用來證明什麼 | 結果 |
|---|---|---|---|
| [[s-matsuno-2026-age-related-memory-generalization]]（成蟲） | **5 mg/ml，訓練後**餵到測驗或成像；餵法是濾紙條浸藥液加 5% 蔗糖 | 老果蠅在鞏固期的異常多巴胺活動，是「老年記憶變得過度類化」的原因 | **只用在成像、沒有對應的行為實驗**（該來源頁的 3IY 只出現在圖 7C）：餵 3IY 讓老果蠅 MBON-α2sc 對 CS+／CS− 的鈣反應 log~10~ 比值回升。與美金剛、抑制型 DREADD 關掉 PPL1 並列為三種作用位置不同的救援手段，三者結果一致 |
| [[s-toshima-2026-individual-dan-multifunction]]（幼蟲） | **5 mg/ml 拌進酵母糊，實驗前餵 4 小時** | 光活化多巴胺神經元造成的爬行改變，確實靠多巴胺 | 餵藥的動物在光刺激下彎曲增加得較少、尾速下降得也較少，**兩者都回到與遺傳對照沒有統計差異的水準**（圖 8L–8O），並在兩次獨立重複中複製。基線尾速**下降**，與 TH-RNAi 的方向相反 |
| [[s-sato-2026-confinement-stress-dopamine-courtship]]（成蟲雄蠅） | **0.1 或 1.0 mg/mL 拌進標準食物，實驗前連續餵食 2 天（非禁食）** | 狹小空間拘束壓力（SS 壓力）後之雄性求偶抑制是否依賴多巴胺合成 | **0 h 立即抑制完全不受影響**（未餵／0.1／1.0 mg/mL 皆 *P* < 0.001，N = 48），但 **1 h 持續抑制完全消失**（0.1 mg/mL *P* = 0.700、1.0 mg/mL *P* = 0.697，未餵 *P* = 0.004，圖 2A），與全神經元 TH-RNAi #1/#2 結果完全一致 |

數值見 [[numbers]]。

## 引用時的陷阱

1. **它作用在全身，不是只在腦。** 多巴胺在昆蟲還負責表皮硬化與黑化；[[s-toshima-2026-individual-dan-multifunction]] 的圖 1E 直接拍到 `TH-Gal4` 在前胃與體節間黑色素細胞的強表現。**餵 3IY 的動物不只是「腦內多巴胺變少」。** Toshima 2026 的原文沒有任何排除周邊效應的實驗（本庫 grep 過 `peripher`、`outside the brain`、`non-neuronal`，只命中與 3IY 無關的 `TH-Gal4` 表現樣式那一段）；Matsuno 2026 本庫沒有原文，只能說**它的來源頁沒有這類記載**。
2. **急性抑制與長期抑制的效果可能相反，而本庫有一個實例。** [[s-toshima-2026-individual-dan-multifunction]] 比較了同一個酵素的兩種壓低方式：TH-RNAi（整個發育期）讓基線尾速**上升**，3IY（4 小時）讓基線尾速**下降**。作者明白寫出這個相反方向。**所以不能把 3IY 的結果當成 TH 突變或 RNAi 結果的替代品。**
3. **抑制效率沒有被量過。** Toshima 2026 的原文沒有報告餵藥後腦內多巴胺降到多少或 TH 活性剩多少（本庫 grep 過 `HPLC`、`dopamine content`、`dopamine level`、`knockdown efficiency`，全部零命中；該篇只自陳沒有量 *ple* 的 RNAi 敲低效率）；Matsuno 2026 的來源頁同樣沒有這類記載，但本庫沒有該篇原文。**所以「多巴胺被擋住了」在本庫是由行為效果反推的，不是直接測量的。？待查**
4. **陰性結果的解讀要格外小心。** 既然抑制效率沒有量過，「餵 3IY 之後某個效果消失了」不能排除「藥本身讓動物變遲鈍」。[[s-toshima-2026-individual-dan-multifunction]] 部分處理了這一點——餵藥組的基線行為與未餵藥組不同，但差異比 TH-RNAi 小，而且光刺激下的改變是**回到對照水準**而不是歸零。[[s-matsuno-2026-age-related-memory-generalization]] 的處理方式是「在年輕果蠅身上同樣處理沒有作用」。**兩種把關方式不同，引用時要寫明是哪一種。**

## 相關

- 實體：[[e-th-gal4]]、[[e-dopaminergic-neuron]]、[[e-dopamine-receptor]]、[[e-mbon-alpha2sc]]
- 概念：[[c-memory-consolidation]]、[[c-odor-generalization]]
- 來源：[[s-matsuno-2026-age-related-memory-generalization]]、[[s-toshima-2026-individual-dan-multifunction]]、[[s-sato-2026-confinement-stress-dopamine-courtship]]
- 待開頁面：`e-ple`（酪胺酸羥化酶基因本身）、`e-th-rnai`
