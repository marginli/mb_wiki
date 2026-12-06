---
title: MB027B（標 α′3 區室兩型 MBON 的 split-GAL4）
created: 2026-12-07
updated: 2026-12-07
tags: [entity, active, cross-domain]
confidence: medium
---

# MB027B（標 α′3 區室兩型 MBON 的 split-GAL4）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **split-GAL4**：把基因開關 GAL4 拆成兩半（AD 與 DBD），分別由兩段不同的調控序列驅動，只有兩半都出現的細胞才會表現外加基因。這是目前標到「單一型神經元」最常用的辦法（見 [[e-split-gal4]]）。
- **區室（compartment）**：蕈狀體沿長度切出的一格一格，每格由固定的多巴胺神經元與輸出神經元配對（見 [[c-mb-compartment]]）。**α′3 是 α′ 葉最尖端的那一格，與 α 葉尖端的 α3 是不同的兩格**——兩個名字只差一撇，混用會把結論接到錯的細胞上。
- **MBON**：蕈狀體輸出神經元，接收 Kenyon 細胞（KC）的訊號、推動果蠅靠近或走開（見 [[e-mbon]]）。
- **MBON 編號**：Aso 2014a 給每型 MBON 一個編號，**MBON-16 ＝ MBON-α′3ap、MBON-17 ＝ MBON-α′3m**（見 [[e-mbon-v2-cluster]] 的對照表）。有些論文用編號、有些用區室名，同一顆細胞因此有兩個名字。
- **習慣化（habituation）**：同一個刺激重複或持續出現後，反應變弱；**去習慣化（dishabituation）**：給一個新刺激之後，變弱的反應回來（見 [[c-nonassociative-learning]]）。
- **工具**：shibire^ts1^ 升溫時暫時關掉神經元的輸出（[[e-shibire-ts]]）；ChR2-XXL 照藍光讓神經元放電（[[e-chr2-xxl]]）；GCaMP 是會隨鈣濃度變亮的螢光蛋白（[[e-gcamp]]）；RNAi 降低某個基因的表現量。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**`MB027B` 是 Janelia 那套蕈狀體 split-GAL4 收藏裡的一條，標到 α′3 區室的兩型 MBON：MBON-α′3ap 與 MBON-α′3m。** 命名與指派的原始出處是 [[s-aso-2014-mb-architecture]] 表 1；半驅動片段是 AD `R24H08`／DBD `R53F03`，依表 1 的顆數，兩型分別是每半腦 1 顆與 2 顆，**合計每半腦 3 顆**（本庫由表 1 兩列加總，原文沒有給這條品系的總顆數）。[[s-charonitakis-2026-dishabituation-circuit]] 方法節登記的庫藏編號是 BDSC #68301。兩型都是乙醯膽鹼性，屬 V2 群（[[e-mbon-v2-cluster]]），舊名合稱 MB-V2α′。

**本庫需要這一頁的理由是一個交集：庫內兩篇研究習慣化的來源，用的是同一條品系、同一格、同一批細胞，而兩篇互不引用。** [[s-pribbenow-2022-postsynaptic-plasticity]] 用它量 α′3 MBON 的鈣反應在重複氣味下如何變小，[[s-charonitakis-2026-dishabituation-circuit]] 用它關掉同一批細胞、發現習慣化整個消失。**一篇量到訊號變小，一篇量到行為需要它。** 這在本庫是罕見的正面交集——庫內多數「兩篇講同一顆細胞」的情形是兩篇用了不同品系、不同讀數，而這裡連工具都相同。

## 版本與規模（它標到誰）

| 來源 | 它標到誰（依該篇） | 怎麼確認的 |
|---|---|---|
| [[s-aso-2014-mb-architecture]] | MBON-α′3ap（1 顆）、MBON-α′3m（2 顆） | 這條品系的原始指派（表 1），依形態與雙色標記 |
| [[s-aso-2014-mbon-valence]] | 同上兩型（表 2） | 該篇的品系—型別總表 |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | 「α′3 的 MBON」（以複數稱呼，**該篇沒有寫幾型**：`？待查`） | 引 Aso 2014a，自己沒有定性 |
| [[s-charonitakis-2026-dishabituation-circuit]] | MBON 16、17（方法節），另說第二條複製用品系 `MB543B` 含 MBON 15（α′1） | 引 Aso 2014b、Takemura 2017、Li 2020；自己沒有做表現圖譜 |

**所以「它標哪兩型」在庫內只有一個獨立來源（Aso 2014a 的指派），後面三篇都是引用。** 本庫沒有任何來源重新驗證過它的表現範圍，也沒有來源檢查它在蕈狀體以外標到什麼（`？待查`）。

## 庫內的用法

| 來源 | 搭配什麼、做什麼 | 得到什麼 |
|---|---|---|
| [[s-pribbenow-2022-postsynaptic-plasticity]] | `MB027B` 驅動 GCaMP6f 量 α′3 MBON 的鈣峰值（KC 側另用 `MB369B`）；以及驅動 nAChR α2 或 α5 的 RNAi，測沾粉塵果蠅的理毛行為 | **重複 10 次氣味（每次 1 秒、間隔 6 秒）後 MBON 的反應由中位數約 0.32 降到約 0.07，同一格的 α′β′ KC 幾乎不動（約 0.88 → 0.85）**（※ 從圖判讀）。降低 α2：學習期間停止理毛的機率顯著升高（約 0.6 對 0.35，n ＝ 9），也就是學得慢；降低 α5：第一次就不停下來。FRAP 顯示訓練後 α2 次單元的回復被改變 |
| [[s-charonitakis-2026-dishabituation-circuit]] | `MB027B>shibire^ts1^` 在非許可溫度沉默（圖 9F）；`MB027B>ChR2-XXL` 以藍光活化，分別在習慣化後（圖 9G）與天真果蠅身上（圖 9H） | **沉默廢掉對 OCT 的習慣化**（HAB 柱升到與天真柱齊平，68 對 69.5，n ＝ 14；以 `MB543B` 複製，該圖本庫未取得）。習慣化後活化三種光強度都無法恢復躲避。**天真果蠅活化把躲避壓到習慣化水準**（46.5／42／41），與活化 α′β′ KC 同型 |
| [[s-aso-2014-mbon-valence]] | 阻斷篩檢：只在測驗時以 shibire^ts^ 阻斷，測 24 小時氣味—酒精記憶（圖 11） | **顯著**（圖 11B 的八條之一，※ 依星號計數）。該作業的「顯著」指 24 小時後**沒有轉成偏好**。**但這一條在該篇正文完全沒被提到，只出現在圖 11F 的括號裡**——所以庫內關於它的這一筆是從圖上讀來的，不是作者論述過的結論 |
| [[s-barnstedt-2016-kc-cholinergic]] | 只列在遺傳工具清單裡 | **本庫該篇的來源頁沒有把它對到任何一張圖**，也沒有寫它配哪個報導基因（`？待查`）。本頁因此不把它算成一次操作 |

數值見 [[numbers]] 與各來源頁。

## 已知的問題

1. **四篇用了同一條品系，而兩篇真正操作它的來源互不引用。** [[s-charonitakis-2026-dishabituation-circuit]] 全文（本庫 `grep` 抽取的 41 頁全文）**沒有出現 Pribbenow 這個名字**；該篇在引言裡講「熟悉度編碼的抑制痕跡」時引的是 Ramaswami 2014 與 Cooke & Ramaswami 2020，不是 Pribbenow 2022。反方向不可能（2022 早於 2026）。**所以這個交集是本庫接出來的，不是文獻裡已有的對話。**
2. **兩篇的「習慣化」是兩種操作定義，不能互相代入數字。** Pribbenow 是秒級的 10 次氣味脈衝、讀數為鈣反應與理毛機率；Charonitakis 是連續 4 分鐘暴露、讀數為 T 迷宮躲避分數（[[c-performance-index]]）。**兩套數字沒有共同的刻度**（見 [[c-nonassociative-learning]] 陷阱 7）。
3. **沒有任何來源能把 α′3ap 與 α′3m 分開。** 這條品系同時標兩型，而 [[s-charonitakis-2026-dishabituation-circuit]] 用來複製的第二條 `MB543B` 更不純——它另含 MBON 15（α′1），而 α′1 在該篇的模型裡屬於**同一側**（促進習慣化）還是另一側，該篇沒有交代；該篇在圖 10B 處則明確說 `MB050B` 輕微標到的 α′1 可能**抵消** MBON 18 的效果。**同一型在同一篇裡被安在兩個位置，本庫記為該篇的保留。**
4. **⚠️ [[s-charonitakis-2026-dishabituation-circuit]] 的討論節把 MBON 16 與 17 寫成「MBON-α′1 與 MBON-α′3ap」，比方節的指派錯位一格**（方法節：16 ＝ α′3ap、17 ＝ α′3m）。這是單篇自身不一致，不需裁決，但引用該篇討論節時要以方法節與圖說為準。
5. **α′3 與 α3 只差一撇，而本庫已經為此留過一條註。** [[e-mbon-alpha3]] 頁上明確註明 Pribbenow 2022 研究的是 α′3 的 MBON，不是 α3 的；該篇所說的 α3 則是**受體次單元** nAChR α3，第三個不同的東西。**本頁的三型名字（α′3ap、α′3m、α3）在三種語境下都出現過，引用前務必確認哪一個。**

## 相關

- 它標到的細胞：[[e-mbon-v2-cluster]]（含 MBON 編號與顆數對照表）；同群其他型：[[e-mbon-alpha2sc]]
- 同一篇用的其他 MBON 品系：[[e-mb112c]]（MBON 11）、`MB050B`（MBON 18）、[[e-mb110c]]（MBON 8／9）
- 工具：[[e-split-gal4]]、[[e-shibire-ts]]、[[e-chr2-xxl]]、[[e-gcamp]]、[[e-nachr]]
- 概念：[[c-mb-compartment]]、[[c-nonassociative-learning]]、[[c-performance-index]]、[[c-kc-mbon-plasticity]]
- 主題：[[t-mbon-to-action]]、[[t-innate-learned-integration]]
- 來源：[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-barnstedt-2016-kc-cholinergic]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-charonitakis-2026-dishabituation-circuit]]
- [[numbers]]
- 待開頁面：`e-mb543b`、`e-mb050b`、`e-mbon-alpha-prime-3`
