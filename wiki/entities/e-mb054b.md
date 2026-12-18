---
title: MB054B（幼蟲 DAN-f1 ＋ DAN-g1 的 split-GAL4）
created: 2026-12-04
updated: 2026-12-15
tags: [entity, active, mb-learning]
confidence: medium
---

# MB054B（幼蟲 DAN-f1 ＋ DAN-g1 的 split-GAL4）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **split-GAL4**：把 GAL4 拆成兩半、分別由兩段不同的調控序列驅動，只有兩半都出現的細胞才會表現外加基因。這是目前標到「單一型神經元」最常用的辦法（見 [[e-split-gal4]]）。
- **DL1**：果蠅幼蟲腦中背外側第一群多巴胺神經元，一般認為傳遞嫌惡訊號；本庫出現過的成員有 DAN-d1、DAN-f1、DAN-g1。
- **區室（compartment）**：蕈狀體沿長度切出的一格一格，每格由固定的多巴胺神經元與輸出神經元配對（見 [[c-mb-compartment]]）。
- **DAN、MBON、pPAM**：多巴胺神經元（送來好壞訊號）、蕈狀體輸出神經元（推動靠近或走開）、幼蟲腦中傳遞獎賞的那一小群多巴胺神經元（見 [[e-dopaminergic-neuron]]、[[e-mbon]]、[[e-r58e02]]）。
- **記憶分數**：本頁引用的學習讀數＝（配對組的氣味偏好 − 非配對組的氣味偏好）÷ 2，負值代表嫌惡聯結（見 [[c-performance-index]] 陷阱 19）。
- **彎曲與尾速**：幼蟲爬行分析的兩個代表指標，分別衡量「轉多少彎」與「往前爬多快」；**隨機森林**是用來排出「哪個指標最能區分基因型」的統計方法（見 [[c-larval-chemotaxis]]）。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**`MB054B` 是一條 split-GAL4，在幼蟲腦中同時標到 DAN-f1 與 DAN-g1 兩型多巴胺神經元。** 它最早於 [[s-eschbach-2020-recurrent-mb-feedback]] 發表（方法節明寫用於共同活化 `DAN-g1` 與 `DAN-f1`，與 `MB328B`、`SS02180`、`SS01716` 同屬一組逐型品系；惟該篇本機作者稿未附 Extended Data 1 解剖圖）。[[s-toshima-2026-individual-dan-multifunction]] 的圖 1 圖說寫它與另外三條品系「各在每半腦驅動 **1 到 3 顆**支配蕈狀體的細胞」，引用 Eschbach 等 2020 與 Weber 等 2023。

**它在本庫的角色是一個中間刻度。** 在用到它的那兩篇幼蟲來源裡，其他的多巴胺操作不是逐顆（`SS02180`＝DAN-f1、`SS01716`＝DAN-g1）就是整群（`TH-Gal4`、`R58E02-Gal4`），`MB054B` 剛好落在中間——**而這個刻度在 [[s-toshima-2026-individual-dan-multifunction]] 裡做出了逐顆做不到的事**（見下表）。（庫內另有 [[e-mb043c]]、[[e-mb060b]] 等中間尺度的成蟲 DAN 品系，所以「不是逐顆就是整群」只在這兩篇幼蟲來源裡成立。）

## 庫內的用法

| 來源 | 搭配什麼、做什麼 | 得到什麼 |
|---|---|---|
| [[s-eschbach-2020-recurrent-mb-feedback]] | 配 [[e-cschrimson]]（629 nm，350 µW/cm²）做三回合單氣味（乙酸乙酯 $10^{-4}$）光遺傳制約（三齡幼蟲，N = 12） | 共同活化 `DAN-f1 + DAN-g1` 誘發強烈嫌惡記憶（均值約 −0.48，`*`），且顯著強於單獨活化 `DAN-f1`（`MB145B`、`SS02180`，圖 1c） |
| [[s-toshima-2026-individual-dan-multifunction]] | 配 [[e-chr2-xxl]] 做光取代學習與爬行分析；藍光 470 nm，學習 120 µW/cm²、爬行 1000 µW/cm² | **把配對與非配對兩側拆開看，逐顆活化 DAN-f1 或 DAN-g1 只做得出安全記憶（非配對後偏好上升），做不出懲罰記憶；兩顆一起活化才兩種都做得出，而且都不挑測驗條件**（圖 3C–3E）。以記憶分數（配對減非配對再除二）看，這條品系在黑暗與亮光測驗下都量到顯著的負值（圖 2E），不像 DAN-d1、DAN-f1 那樣非得在亮光下測才量得到。爬行上，兩顆一起活化讓彎曲顯著增加、尾速顯著下降（N ＝ 99／76／103，圖 9N、9O），隨機森林以第二群（前進速度）居首（圖 9P） |
| [[s-franke-2026-octopamine-tunes-dan]] | 兩種用法：(1) 離體腦鈣成像，量這兩顆對浴灌章魚胺與酪胺的反應；(2) 重新分析前人以 `MB054>chop2^XXL^` 做的學習資料（SI 圖 S1Q，本庫未取得該圖） | (1) 章魚胺與酪胺都讓這兩顆的鈣訊號**顯著下降**（兩者 P < 0.0001）——與獎賞型 pPAM 被推上去的方向相反；(2) **順序效應的趨勢在 DL1 上也看得到**（該篇報告「懲罰型 DAN 在 CS2 學習的分數較高」），**但沒有翻轉價性**。⚠️ 該篇討論節據此主張順序效應專屬於章魚胺，而 [[s-franke-2026-octopamine-tunes-dan]] 的來源頁已記下：那是把「未達顯著的減量」讀成「沒有效應」 |
| [[s-weber-2025-larval-taste-punishment-dans]] | 三齡幼蟲高鹽（1.5 M NaCl）雙氣味互惠制約中，以 `MB054B` 驅動 `UAS-hid,rpr`（凋亡剔除）、`UAS-ChR2^XXL`（光活化替代）與 `UAS-GtACR2`（急性光抑制） | 凋亡剔除專一損害 1 輪高鹽記憶（AM/BA 與 HA/BA 皆受損，3 輪高鹽、奎寧與果糖記憶無損）；光活化於 1 輪與 3 輪皆取代高鹽懲罰；急性光抑制於 1 輪與 3 輪皆顯著削弱高鹽記憶。解剖另見部分腦旁有第 3 顆弱表現細胞（圖 2I–J） |

數值見 [[numbers]]。

## 引用時的陷阱

1. **它標的是兩顆細胞，不是一型。** 任何以 `MB054B` 得到的效果都分不出是 DAN-f1、DAN-g1，還是兩者一起才有。[[s-toshima-2026-individual-dan-multifunction]] 正好提供了拆解：該篇在同一組實驗裡另外用 `SS02180` 與 `SS01716` 逐顆測，**而拆開之後懲罰記憶就消失了**——所以這條品系的效果至少有一部分是「兩顆的和」而不是任一顆的性質。
2. **兩篇來源的操作方向相反。** [[s-toshima-2026-individual-dan-multifunction]] 活化這兩顆，[[s-franke-2026-octopamine-tunes-dan]] 觀察它們被章魚胺壓下去。兩者可以互相參照（活化造成嫌惡學習；章魚胺抑制它們，推測會削弱嫌惡學習），**但後者沒有自己做對應的行為實驗**——它唯一與這條品系有關的行為資料是重新分析前人以 `MB054>chop2^XXL^` 做的學習實驗（SI 圖 S1Q），而那一組測的是「光配在第幾個氣味」的順序效應，不是章魚胺抑制的下游行為。所以這個連結目前是 ※ 推論。
3. **[[s-toshima-2026-individual-dan-multifunction]] 的圖 10A 把它與 `TH-Gal4` 併成同一欄。** 欄名是「DAN-f1, g1 (or *TH-Gal4*)」，理由是兩者結果相同。但 `TH-Gal4` 標到腦中幾乎所有多巴胺神經元，**而且依該篇圖 1E 還標到前胃與表皮的黑色素細胞**。引用那張表時要自己把兩條品系拆開。
4. **幼蟲的命名與成蟲是兩套系統。** DAN-f1、DAN-g1 這種單字母加數字的名稱出自幼蟲連結體，**與成蟲的 PPL1-γ1pedc、PAM-α1 之類沒有逐一對應**（[[s-eschbach-2021-learned-innate-valence-integration]] 的來源頁就為此立過專門的提醒）。不要拿本品系的結果去推論成蟲的哪一型細胞。

## 相關

- 同組品系：`MB328B`（DAN-d1）、`SS02180`（DAN-f1）、`SS01716`（DAN-g1）——目前各只有一篇來源使用，未達開頁門檻
- 實體：[[e-split-gal4]]、[[e-chr2-xxl]]、[[e-mb043c]]、[[e-mb060b]]、[[e-cschrimson]]、[[e-dopaminergic-neuron]]、[[e-th-gal4]]、[[e-r58e02]]、[[e-larval-l1-connectome]]
- 概念：[[c-mb-compartment]]、[[c-us-substitution]]、[[c-valence-coding]]
- 來源：[[s-eschbach-2020-recurrent-mb-feedback]]、[[s-toshima-2026-individual-dan-multifunction]]、[[s-franke-2026-octopamine-tunes-dan]]、[[s-eschbach-2021-learned-innate-valence-integration]]
