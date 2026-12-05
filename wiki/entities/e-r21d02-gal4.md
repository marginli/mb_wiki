---
title: R21D02 驅動品系（R21D02-GAL4／-LexA）
created: 2026-12-04
updated: 2026-12-06
tags: [entity, active, cross-domain]
confidence: medium
---

# R21D02 驅動品系（R21D02-GAL4／-LexA）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **驅動品系（driver line）**：讓外加基因只在選定神經元表現的果蠅品系。GAL4 與 LexA 是兩套互不干擾的開關，所以一隻果蠅可以同時用兩套各操作一群細胞；split-GAL4 把 GAL4 拆成兩半，兩半都在的細胞才有作用（[[e-split-gal4]]）。
- **MBON、KC、區室**：蕈狀體（mushroom body，[[e-mushroom-body]]）的輸出神經元；代表氣味的 Kenyon 細胞；葉沿長度切成的一格一格，例如 γ5、β′2、β2（[[c-mb-compartment]]）。
- **M4β、M4β′、M6、M4/6**：一群放麩胺酸、活化時讓果蠅「走開」的 MBON 的舊名。M4β ＝ MBON-β2β′2a、M4β′ ＝ MBON-β′2mp（[[e-mbon-beta2mp]]）、M6 ＝ MBON-γ5β′2a（[[e-mbon-gamma5beta2a]]）。「M4/6」在庫內各篇涵蓋的型數不同，見 [[e-vt1211]] 的本頁用語。
- **工具**：shibire<sup>ts1</sup> 升溫時暫時關掉神經元輸出（[[e-shibire-ts]]）；`ReaChR` 與 CsChrimson 都是照紅光讓神經元放電的通道蛋白，但是兩種不同的蛋白（CsChrimson 見 [[e-cschrimson]]；`ReaChR` 庫內尚無頁）；GCaMP 遇鈣變亮（[[e-gcamp]]）；rCD2::mRFP 與 mCD8::GFP 是標膜的螢光蛋白。
- **讀數**：ΔF/F＝螢光相對刺激前基線的變化比例；PI＝表現指數（[[c-performance-index]]）。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值。

## 是什麼

**R21D02 一次標到 M4β、M4β′、M6 三型「走開」型 MBON。** 庫內另一條同時標三型的是 split-GAL4 `MB011B`（[[e-mb011b]]，標 MBON-γ5β′2a、MBON-β′2mp、MBON-β′2mp_bilateral）。**兩者都是三型，而且名單互不包含**——R21D02 有 M4β（MBON-β2β′2a）、MB011B 沒有；MB011B 有 β′2mp_bilateral、R21D02 沒有。所以不能說哪一條「涵蓋最廣」，只能說兩條各缺一型。 它來自 FlyLight 的 GAL4 收藏（引 Jenett et al. 2012），表現範圍由 [[s-owald-2015-mbon-activity-behavior]] 的圖 1A 界定，[[s-perisse-2016-feedforward-inhibition-toggle]] 的補充方法則直接寫「described in Owald et al., 2015」。

**庫內兩篇用它，而兩篇都把它當成「一次取用整群」的工具**——這正是引用它時最容易出錯的地方：涵蓋三型不等於結論涵蓋三型。Owald 2015 的行為阻斷確實作用在三型上，但 Perisse 2016 用它驅動 GCaMP6f 時，取像只取 M4β′ 軸突最腹側的一小段（見下面「已知的問題」第二條）。

它標到幾顆細胞：**[[s-owald-2015-mbon-activity-behavior]] 圖 1 的標題給了答案——三型各一對，所以 R21D02 每半腦標 3 顆 MBON**。**兩篇都沒有報告它在蕈狀體以外標到哪些細胞，但「有沒有葉外標記」這個問題本庫已經有目視答案了：有。** [[s-owald-2015-mbon-activity-behavior]] 圖 1 的 **A 格就是 R21D02-GAL4**（圖說逐字：「(A) R21D02-GAL4 expresses in the M4β…, M4β′…, and M6… neurons」），而該來源頁對這張圖的判讀寫著「**A 與 B 兩格的全腦影像上，蕈狀體以外有大量標記**（※ 從圖判讀：A 格的黑色神經突遍布整個腦）」，並列為該篇的限制 13——**而 shi<sup>ts1</sup> 與 `ReaChR` 都會作用在那些細胞身上**。所以待查的不是「有沒有」，而是**那些是哪些細胞**：？待查。

它與另外兩條品系形成一組嵌套：**R21D02（三型）⊃ VT1211（M4β′＋M6，見 [[e-vt1211]]）⊃ R66C08（只有 M6）**。（`MB011B` 不在這組嵌套裡，因為它的名單與 R21D02 互有出入。）Owald 2015 用這組嵌套來推論哪一型最關鍵。

## 版本與規模（庫內各篇的用量）

| 來源 | 形式 | 標到的細胞（該頁寫法） | 搭配的工具 | 什麼時候用它、什麼時候用別的 |
|---|---|---|---|---|
| [[s-owald-2015-mbon-activity-behavior]] | R21D02-GAL4 | M4β ＋ M4β′ ＋ M6（全部三型） | shi<sup>ts1</sup>（行為阻斷）、`ReaChR`（光遺傳活化）。**該篇的鈣成像不是用它**——成像基因型是 `UAS-GCaMP6m; VT1211-GAL4`（方法節），所以 GCaMP6m 不是這條品系的工具 | 要一次操弄整群時用它；要縮小範圍時改用 VT1211（兩型）或 R66C08（只有 M6）。**光遺傳只用了它一條品系、一個強度**，所以沒有只活化單一型的對照 |
| [[s-perisse-2016-feedforward-inhibition-toggle]] | R21D02-GAL4（成像）；R21D02-LexA（解剖共標） | M4/6 | GCaMP6f（配 `R12G04-LexA` 驅動 CsChrimson 在 MVP2）；lexAop-rCD2::mRFP | GAL4 那一套用在功能成像，LexA 那一套用在與 MVP2 的共標（圖 3A）。垂直葉那一側的對照細胞改用 `R71D08-GAL4`（V2αV2α′，見 [[e-mbon-v2-cluster]]） |

## 庫內誰用了它

| 來源 | 用來做什麼 | 得到什麼 |
|---|---|---|
| [[s-owald-2015-mbon-activity-behavior]] | 以 shi<sup>ts1</sup> 阻斷三型，測 3 分鐘糖記憶、24 小時糖記憶與 **3 分鐘**電擊記憶（圖 2；圖說逐字「3 min aversive memory」）。**該篇的 2 小時記憶那兩組在圖 3E、3F，只用了 VT1211，沒有這條品系** | 三種測驗都有缺陷，但**換算成「剩下幾成」之後是 46%／−11%／51%，比只標兩型的 VT1211（10%／24%／12%）淺**（本庫計算，見下面問題第一條） |
| [[s-owald-2015-mbon-activity-behavior]] | 以 shi<sup>ts1</sup> 阻斷未受訓果蠅，測天真氣味二選一（**圖 4A、4B**；圖 4C、4D 用的是 R66C08、`G0239-GAL4` 與 `NP2492-GAL4`，不是這條品系） | MCH 1:100 的躲避顯著減少（−0.92 對三根對照 −0.97／−0.87／−0.98，※ 從圖判讀，效果量約 0.05）；MCH 1:1000 與 1:4000 翻成正值（＋0.14、＋0.22）。**OCT 這一邊它測了三種稀釋，三格全部仍為負**（−0.57／−0.30／−0.07，最後一格 p > 0.05），沒有翻盤 |
| [[s-owald-2015-mbon-activity-behavior]] | 以 ReaChR 活化三型，測亮臂偏好（圖 4E） | 果蠅躲避亮臂，PI 約 −0.195（兩組對照約 −0.02 與 −0.01，n ≥ 13，p < 0.05）。**圖 4E 的縱軸跨度是 0.4（±0.2），圖 4A–D 是 1.5（−1.0 到 +0.5）**——所以軸的跨度約為 A–D 的四分之一（0.4 ÷ 1.5 ≈ 0.27），而**每單位被放大 5.2 倍**（該來源頁以像素量測：E 的 0.1 ＝ 123.5 px、A–D 的 0.5 ＝ 118 px）。換算到同一尺度後，這個躲避只有天真果蠅躲 1:100 MCH（約 −0.96）的五分之一 |
| [[s-perisse-2016-feedforward-inhibition-toggle]] | 以 R21D02-GAL4 驅動 GCaMP6f，量氣味反應，同時以 CsChrimson 活化 MVP2（[[e-mbon-gamma1pedc]]）（圖 4A） | 活化 MVP2 一秒，氣味反應被壓低並在光停後恢復（two-way RM ANOVA，OCT 與 MCH 的交互作用皆 p < 0.001，n ＝ 9）。**但取像只取 M4β′ 軸突最腹側那一段**（圖說明寫），M6 沒有被單獨量過 |
| [[s-perisse-2016-feedforward-inhibition-toggle]] | 以 R21D02-LexA 與 MVP2 共標，看兩者的分枝關係（圖 3A–3C） | MVP2 的突觸前末梢大多落在 M4/6 樹突場**之外**，集中在 M4/6 離開蕈狀體葉的那一段軸突（β′2 層面）；**γ5 層面（M6 的樹突）幾乎沒有 MVP2 的訊號** |
| [[s-perisse-2016-feedforward-inhibition-toggle]] | 同一套成像，比較飢餓與自由取食的果蠅（補充圖 S6A） | 飢餓果蠅的氣味反應明顯較小（四種情形皆 Mann-Whitney P < 0.05，n ＝ 5–12）。**餵食那一組是「data from Figure 4」的重用資料**，不是與飢餓組同批收的 |
| [[s-barnstedt-2016-kc-cholinergic]] | 全篇的鈣成像主力：離體腦噴藥（圖 2、圖 3 的對照、圖 6）、光遺傳配拮抗劑（圖 4A–4F）、活體氣味反應配 nAChR RNAi（圖 5A、5B） | 確立 M4/6 由乙醯膽鹼經菸鹼型受體驅動。**要注意本篇在圖 5 換過品系**：生理（5A、5B）用這一條（三型），行為（5C）改用 [[e-vt1211]]（兩型），正文與圖說都沒有提到這次更換 |

數值見 [[numbers]]。

## 引用時的陷阱

- **在同一篇的那組嵌套裡，涵蓋最廣不等於缺陷最深。** [[s-owald-2015-mbon-activity-behavior]] 的三種記憶測驗裡，缺陷最深的都是只標兩型的 VT1211，不是 R21D02；本庫算出的差距（3 分鐘糖記憶 10% 對 46%）比 R21D02 與只標 M6 的 R66C08 之間還大。**論文自己注意到這一點，但沒有解釋，也沒有做跨品系的統計比較**（三條品系各自與自己的兩組對照比）。所以「三型一起運作」是推論。
- **「用 R21D02 量到的」不等於「在三型身上量到的」。** [[s-perisse-2016-feedforward-inhibition-toggle]] 的圖 4A 以它驅動 GCaMP6f，標題與正文一律寫「M4/6」，而圖說寫明資料取自 M4β′ 軸突最腹側的部分。**所以該篇「MVP2 抑制 M4/6」的直接證據只涵蓋 M4β′**；而同篇的解剖顯示 γ5 區幾乎沒有 MVP2 的末梢。引用這條抑制時要寫清楚量的是哪一型（另見 [[c-feedforward-inhibition]] 陷阱 2）。
- **行為阻斷與成像的涵蓋範圍不同步。** Owald 2015 的行為用 R21D02（三型），成像卻用 VT1211（兩型，GCaMP6m）；Perisse 2016 的成像用 R21D02 但只取一型的軸突。**庫內沒有任何一篇用同一條品系、在同一隻果蠅上同時量過這三型的氣味反應。** 逐型量過是有的：[[s-hige-2015-individualized-mbon-tuning]] 的 Extended Data Table 1 用 Aso 2014a 的 split-GAL4 逐型記錄，三型（β2β′2a、β′2mp、γ5β′2a）都落在「單一顆神經元」那一級。但那是三組不同的果蠅、三條不同的品系，拿不到「同一隻腦裡三型如何分工」。
- **⚠️ Owald 2015 圖 4B 的圖說把它印成 `R21DO2`**（字母 O 而非數字 0），全篇其餘處皆為 R21D02（單篇自身不一致，不影響結論）。
- **葉外標記存在，但沒有人交代那是什麼。** [[s-owald-2015-mbon-activity-behavior]] 圖 1A 的全腦影像上，蕈狀體以外有大量標記（※ 從圖判讀，見該來源頁限制 13），而兩篇都沒有報告那些是哪些細胞：？待查。相對地，Perisse 2016 對自己的 MVP2 品系就查過（`R83A12` 另標六顆食道下神經節細胞，`MB112C` 只標 MVP2，見 [[e-mb112c]]）。

## 相關

- 細胞：[[e-mbon-beta2mp]]（M4β′）、[[e-mbon-gamma5beta2a]]（M6）、[[e-mbon-gamma1pedc]]（抑制它們的 MVP2）、[[e-mbon-v2-cluster]]（Perisse 2016 的對照細胞）、[[e-mbon]]、[[e-kenyon-cell]]
- 品系與工具：[[e-vt1211]]（涵蓋範圍小一級）、[[e-mb112c]]、[[e-mb011b]]、[[e-split-gal4]]、[[e-shibire-ts]]、[[e-cschrimson]]、[[e-dtrpa1]]、[[e-gcamp]]
- 概念：[[c-feedforward-inhibition]]、[[c-appetitive-memory]]、[[c-kc-mbon-plasticity]]、[[c-performance-index]]
- 主題：[[t-mbon-to-action]]、[[t-memory-updating]]、[[t-dopamine-to-plasticity]]
- 來源：[[s-owald-2015-mbon-activity-behavior]]、[[s-perisse-2016-feedforward-inhibition-toggle]]
- 待開頁面：`e-mbon-beta2b2a`（M4β／MBON-β2β′2a，本品系標到的三型中唯一庫內還沒有頁的一型）、`e-reachr`、`e-r71d08-gal4`（V2αV2α′ 的品系，Felsenberg 2017 與 Perisse 2016 兩篇已用，但內容與 [[e-mbon-v2-cluster]] 高度重疊，暫不另開）、`e-r66c08-gal4`（只標 M6，目前只有 Owald 2015 一篇）、`e-r83a12-gal4`
