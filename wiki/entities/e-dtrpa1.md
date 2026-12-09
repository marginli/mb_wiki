---
title: 熱活化通道（dTrpA1）
created: 2026-11-13
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: medium
---

# 熱活化通道（dTrpA1）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **驅動品系（driver line）**：讓外加基因只在選定神經元表現的果蠅品系。GAL4 與 LexA 是兩套互不干擾的開關；split-GAL4 把 GAL4 拆成兩半，兩半都在的細胞才有作用（[[e-split-gal4]]）。基因型寫「X/+」表示只帶一個品系的對照組。
- **蕈狀體、KC、MBON、DAN、PAM／PPL1**：果蠅腦中把氣味和好壞經驗連起來的構造（[[e-mushroom-body]]）；代表氣味的 Kenyon 細胞；讀出 KC 訊號的輸出神經元（[[e-mbon]]）；送出獎賞或懲罰訊號的多巴胺神經元（[[e-dopaminergic-neuron]]），PAM 群多傳獎賞、PPL1 群多傳懲罰。
- **章魚胺（octopamine）**：另一種神經調節物，庫內與甜味獎賞有關（[[c-octopamine-reward-signal]]）。
- **CS+／CS−、US**：訓練時配了糖、電擊或人工活化的氣味，與沒配的對照氣味；US 是增強物本身。
- **PI（表現指數）**：行為分數（[[c-performance-index]]）。
- **轉殖基因的插入位置（attP16、attP18、VK00005 等）**：同一個基因放進基因組的不同位置，表現量會不同；換插入位置重做是一種獨立驗證。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值。

## 是什麼

**dTrpA1 是一個溫度敏感的陽離子通道：把表現它的神經元升到高溫，那些神經元就放電；降溫就停。** 庫內**十篇（表中十一列**，[[s-aso-2014-mbon-valence]] 占兩列；**2026-12-09 逐列數過後重數，本句原寫「六篇、七列」**）用它，多數是回答「這群神經元**夠不夠**」（充分性），正好和 [[e-shibire-ts]] 回答的「少了它行不行」（必要性）相反。[[s-burke-2012-octopamine-dopamine-reward]] 寫它在 25 °C 以上就讓神經元放電。

它最常見的用法是**把人工活化塞進制約協定裡取代真的增強物**：聞某個氣味的時候升溫，等於告訴果蠅「這個氣味有好事（或壞事）」。庫內四篇各用它取代一種增強：章魚胺神經元取代糖（Burke 2012）、PPL1-γ1pedc 取代電擊（Aso 2014b）、PAM 群取代糖以造出顏色記憶（Vogt 2014）、MBON-α1 取代糖（Ichinose 2015）。另外兩篇不是取代增強，而是在訓練之後的鞏固窗口內強迫某群細胞活動（Francés 2026 的 Gr43a 與 dFB、Yan 2026 的 PAM 群、PAM-α1 與 MBON-α1）。[[s-aso-2014-mbon-valence]] 另外用它做兩天的連續活化，看睡眠。

## 版本與規模（庫內各篇的溫度與時段）

| 來源 | 活化溫度 | 基線溫度 | 活化時段 | 轉殖基因版本 |
|---|---|---|---|---|
| Burke 2012 | 31 °C | 23 °C | 第二個氣味的 2 分鐘 | uas-dTrpA1；章魚胺神經元那組另以 Tdc2-LexA 驅動 lexAop-dTrpA1 |
| Aso 2014b（睡眠） | 28.5 °C | 21.5 °C | 第 4–5 天連續 2 天 | 初篩 10X UAS-dTrpA1（attP16），複篩 pJFRC124-20XUAS-IVS-dTrpA1（attP18） |
| Aso 2014b（取代電擊） | 該頁未寫：？待查 | — | 訓練時 | 同上 |
| Ichinose 2015 | 30 °C | 24 °C | 聞氣味的 1 分鐘 | UAS-dTrpA1 |
| Vogt 2014 | 31 °C | 24 °C | 一回合中配對的那一個顏色呈現期間（60 s），兩次 CS 之間插 60 s 的 24 °C 間隔；重複 4 回合；測驗在 24 °C | UAS-dTrpA1（Hamada et al., 2008） |

## 庫內誰用了它

| 來源 | 活化哪些神經元（品系） | 得到什麼 |
|---|---|---|
| [[s-yamagata-2015-distinct-reward-dans]] | PAM 群（`R58E02-GAL4`）、stm-PAM（`R48B04-GAL4`）、ltm-PAM（`R15A04-GAL4`）、PAM-α1（`MB299B`），另有 20 條 split-GAL4 的篩選 | 33 °C、配著氣味活化（圖上標 2 min）。**活化 ltm-PAM 造出 24 小時記憶卻造不出立即記憶**（立即三組都在 0 以下，`ns`；24 小時約 0.38，`***`），活化 stm-PAM 相反。這是庫內最乾淨的一組「US 替代」雙向解離。活化溫度與時長以外的參數全在 SI，本庫未取得 |
| [[s-burke-2012-octopamine-dopamine-reward]] | 章魚胺神經元（Tdc2-GAL4、Tdc2-LexA） | 不給糖也植入了欲求記憶，**而且果蠅是飽足的**：立即（3 分鐘）記憶顯著高於全部其他組（p < 0.001，n ≥ 14），30 分鐘仍顯著（p < 0.05）。在 *dumb¹*（DopR 突變）或 *oamb* 突變背景中植入不成，所以章魚胺的增強走多巴胺的下游（見 [[c-us-substitution]]） |
| [[s-aso-2014-mbon-valence]] | PPL1-γ1pedc（MB438B）取代電擊 | 3 分鐘記憶約 −0.53（對照約 0）。MB438B 依該篇表 2 也弱標 PPL1-α2α′2，效果可能部分來自這型 DAN |
| [[s-aso-2014-mbon-valence]] | 各型 MBON 連續活化兩天，量睡眠 | 初篩 12 條陽性（5 條減少睡眠、7 條增加）；換插入位置複篩，圖 12D 的 8 條都重現。減少的約 −20% 到 −30%、增加的約 +23% 到 +28%，對照約 +5%（※ 從圖判讀）。促醒的大致是「走開」那群（麩胺酸），促眠的大致是「靠近」那群 |
| [[s-vogt-2014-shared-visual-olfactory-circuits]] | PAM 群（[[e-r58e02]]）、PPL1 四型（[[e-mb504b]]） | 以熱取代糖或電擊，造出**顏色**記憶：PAM 組 LI ≈ +0.12（兩對照 −0.02、−0.01），PPL1 組 ≈ −0.085（+0.02、−0.02），n = 6–18。兩者都約為真增強訊號的六成（本庫計算）。**溫度與顏色在訓練期完全共變**，靠只帶 GAL4／只帶 UAS 的對照分離 |
| [[s-ichinose-2015-reward-recurrent-circuit]] | MBON-α1（MB310C） | 不給糖，只在聞氣味那 1 分鐘活化 MBON-α1，隔天仍偏好該氣味。作者據此說 MBON-α1 的活動本身足以觸發長期記憶，並推論它是經由迴圈帶動 PAM-α1（見 [[t-mbon-dan-feedback]]） |
| [[s-frances-2026-sugar-sensor-ltm]] | 腦內 Gr43a 神經元；dFB 神經元（70H05-GAL4、70H05-LexA）；Janus 神經元（72A10-GAL4） | 31 °C、1 小時。活化 Gr43a 救回禁食果蠅的長期記憶；活化 dFB 毀掉長期記憶並使訓練後的果糖反應消失；活化 Janus 神經元**無影響**（這個陰性結果排除了已知的飽足路徑，逼出後面的膽鹼路徑） |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | PAM 群（R58E02-GAL4）、PAM-α1（MB299B、MB043B）、DPM（c316-GAL4）、MBON-α1（MB310C） | 30 °C、1 小時，訓練後。活化 PAM 群、PAM-α1（兩條品系）與 MBON-α1 都傷 24 h 趨向記憶；活化 DPM 增加睡眠但不傷記憶。**活化 MBON-α1 完全不改變睡眠**，是本篇四個「睡眠與記憶脫鉤」的例子之一 |
| [[s-bennett-2021-rpe-model]] | **不活化真細胞，而是把 dTrpA1 當成「被模擬的對象」。**（庫內另一篇模型 [[s-gkanias-2022-incentive-circuit]] 也以同一批 92 個干預實驗做過同樣的事，只是晚一年發表；本表沒有它那一列。） 模型裡的 D~+~、D~−~、M~+~、M~−~ 四者之一，依協定在指定階段被加上一個常數電流（放電率 *y* → *y* ＋ 5） | 以此重現 27 種基因干預、共 92 個比較點。**模擬只動放電率，不模擬溫度、不模擬表現量、不模擬非目標細胞的漏表現**，所以本頁「已知的問題」列的幾項（升溫本身的效應、品系特異性）在模型裡全部不存在——這是把模型 Δ*f* 與實驗 Δ*f* 並列時要先知道的事 |
| [[s-ullah-2025-contradictory-memory]] | PPL1-γ1pedc（MB320C）；KCγ（R16A06）；MBON-β′1（MB057B） | 31 °C。**三組活化裡只有兩組有效，而最關鍵的那一組無效**：活化 PPL1-γ1pedc 3 小時對 24 小時牴觸記憶完全沒有影響（三個 P 值 0.885、0.999、0.999），而同一條品系接 shi^ts^ 的抑制組有效——作者自陳無法排除「過度刺激多巴胺神經元」的非專一效應。有效的兩組：活化 KCγ 使蛋白質合成依賴的記憶提早在 8 小時出現（圖 S5A），對 KCα′β′ 做同樣操作則無效（圖 S5B）；活化 MBON-β′1 在提取時加強對 CS+ 的偏好（圖 S4D） |
| [[s-reyes-2026-vpm3-sleep-arousal]] | 章魚胺神經元 VPM3（`SS46630`）與 VPM3＋VPM4（`24E06`、`MB022B` 等六條品系）；另以 `LexAop-dTRPA1` 搭 `24E06-LexA` 做上位實驗 | **讀數是睡眠（[[c-sleep-regulation]]），不是記憶。** 29 °C 活化一天使夜間睡眠由約 580 降到約 150 分鐘，白天不顯著。**該篇的圖 4B 提供了庫內最直接的一筆「升溫本身改變睡眠」的數字**：空白 split-GAL4 對照在活化日的夜間睡眠自己就掉了 132 與 154 分鐘，所以 VPM3 活化獨有的損失約 164 分鐘（本庫扣除），不是 307 分鐘。上位實驗改用 31 °C，因為同一批果蠅還要同時驅動 shibire^ts1^ |
| [[s-warnecke-2026-us-re-exposure-devaluation]] | `R58E02`、`R48B04`、[[e-r15a04-gal4]]（三條 PAM 品系），對照為 `empty-GAL4`；方法節寫 32 °C、活化 30 分鐘，**圖面的溫度軸一律標 30 °C**（⚠️ 論文自身不一致） | 以活化時間點切出次群分工：訓練後 15 分鐘活化 `R48B04` 只傷 1 小時記憶、不傷 27 小時；活化 `R15A04` 兩者都傷；活化整群 `R58E02` 在 15 分鐘、3 小時、24 小時都有效。對照乾淨：四種基因型學習相當（補充圖 S2C）、`empty-GAL4` 在三種時程下升溫皆無效（補充圖 S2D）、野生型升溫無效（補充圖 S2E、S2F） |
| [[s-wang-2026-hunger-aggression-mbon11]] | MBON11 三條品系（[[e-mb085c]]、[[e-mb112c]]、[[e-mb262b]]），29 °C 活化 | **用途是「換一種工具複驗光遺傳的結果」**：熱活化三條品系都重現了光活化造成的撲擊上升（補充圖 2b）。這是本庫少數把 dTrpA1 當成光遺傳的獨立複驗、而不是主操作的用法 |

數值見 [[numbers]]。

## 已知的問題

- **溫度與刺激身分共變，而這是本工具的結構性問題，不只某一篇的疏失。** [[s-burke-2012-octopamine-dopamine-reward]] 的協定是「氣味 A 在 23 °C、氣味 B 在 31 °C」，[[s-vogt-2014-shared-visual-olfactory-circuits]] 是「配對的那個顏色在 31 °C、另一個在 24 °C」——兩篇的結構相同，「果蠅學到 B 配好事」與「果蠅學到 B 配溫度變化」在設計上都分不開。兩篇都靠「只帶 GAL4」「只帶 UAS」的對照分離，不是靠平衡設計；Burke 2012 另做了允許溫度對照（圖 1c）。
- **升溫本身改變果蠅的整體狀態。** 這對行為讀數與睡眠讀數都成立；Aso 2014b 的睡眠實驗連續兩天 28.5 °C。
- **「足以」不等於「正常情況下就是這樣做的」。** 人工活化整群細胞的強度與樣式和自然活動不同。[[s-ichinose-2015-reward-recurrent-circuit]] 的結論「MBON-α1 足以觸發 LTM」只說明充分性，迴圈那一段是推論。
- **各篇的溫度與時長都不同**（28.5、30、31 °C；1 分鐘到 2 天），所以跨篇比較活化強度沒有共同的刻度。
- **活化範圍受品系限制。** Aso 2014b 的 MB438B 也弱標到 PPL1-α2α′2；Burke 2012 的 Tdc2-GAL4 標的是章魚胺神經元整群，不是某一型。
- **兩篇的對比實驗用了不同的活化工具。** Aso 2014b 的光遺傳篩選用 [[e-cschrimson]]、雌蠅、25 °C、數十秒，睡眠用 dTrpA1、處女雌蠅、28.5 °C、兩天，品系也不完全重疊（睡眠用 MB077C、光遺傳用 MB077B）。「促醒＝走開、促眠＝靠近」是兩組獨立實驗的類比，不是同一組果蠅的結果。
- **⚠️ Ichinose 2015 的方法有一處缺單位**：dTrpA1 實驗的氣味杯直徑寫作「3 mm and 5」，第二個值沒有單位（該頁第五節第 9 條）。

## 相關

- 工具：[[e-shibire-ts]]（相反方向的操作）、[[e-cschrimson]]、[[e-p2x2]]、[[e-split-gal4]]、[[e-t-maze]]、[[e-color-conditioning-arena]]
- 細胞：[[e-mbon-alpha1]]、[[e-ppl1-gamma1pedc]]、[[e-pam-alpha1]]、[[e-dopaminergic-neuron]]
- 概念：[[c-us-substitution]]、[[c-octopamine-reward-signal]]、[[c-appetitive-memory]]、[[c-valence-coding]]
- 主題：[[t-mbon-dan-feedback]]、[[t-mbon-to-action]]、[[t-visual-learning-circuits]]
- 來源：[[s-burke-2012-octopamine-dopamine-reward]]、[[s-aso-2014-mbon-valence]]、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-vogt-2014-shared-visual-olfactory-circuits]]、[[s-yan-2026-pam-dpm-sleep-ltm]]
- 待開頁面：[[e-tdc2-gal4]]（2026-12-03 已開頁）、[[e-mb310c]]、[[e-mb438b]]、[[c-sleep-regulation]]（2026-12-04 已開頁）
