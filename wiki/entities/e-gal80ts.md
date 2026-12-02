---
title: 溫度開關型 GAL4 抑制蛋白（Gal80<sup>ts</sup>）
created: 2026-11-13
updated: 2026-12-02
tags: [entity, active, cross-domain]
confidence: medium
---

# 溫度開關型 GAL4 抑制蛋白（Gal80<sup>ts</sup>）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **GAL4／UAS、驅動品系**：果蠅的雙元表現系統。驅動品系（GAL4）決定外加基因在哪些細胞表現，UAS 決定表現什麼（[[e-split-gal4]]）。
- **GAL80**：GAL4 的抑制蛋白。有 GAL80 的細胞裡 GAL4 不作用。
- **RNAi、條件式剔除（cko）、FLP／FRT**：RNAi 降低指定基因的表現量；條件式剔除把基因在選定細胞中整段剪掉，本庫兩篇用的剪刀是翻轉酶 FLP 與它認得的 FRT 標記。
- **蕈狀體、KC、MBON、M4/6**：果蠅腦中把氣味和好壞經驗連起來的構造（[[e-mushroom-body]]）；代表氣味的 Kenyon 細胞；讀出 KC 訊號的輸出神經元；M4/6 是一群「走開」型 MBON 的舊名（見 [[e-vt1211]]）。
- **STM／LTM**：短期記憶（訓練後立刻測）／長期記憶（本庫這兩篇指 24 小時）。
- **PI、LI**：行為分數（[[c-performance-index]]）。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值。

## 是什麼

**Gal80<sup>ts</sup> 是溫度敏感版的 GAL80：低溫時它壓住 GAL4，把 GAL4 驅動的操作整個關掉；移到高溫它失效，操作才開始。** 它的用途是把基因操作限制在果蠅生命的某一段（通常是成蟲期），用來排除「從發育期就缺少這個基因」造成的腦部缺陷。庫內四篇用它，角色分成三種：Pribbenow 2022 與 Kaldun 2025 拿它當**對照實驗**（主結果用的是全程作用的操作，Gal80<sup>ts</sup> 那一組只回答「主結果會不會其實是發育缺陷」）；[[s-ofstad-2011-visual-place-learning]] 則**把它用在主實驗上**——該篇全部的靜音結果都是在成蟲期 40 小時誘導 [[e-kir2-1]] 得到的，沒有全程作用的版本；[[s-frances-2026-sugar-sensor-ltm]] 是第三種：它的**每一組 RNAi 都走這條路**，而「不誘發」那一組同時充當主結果的對照，兩種角色合而為一。

**不要和空間用的 GAL80 混為一談。** 庫內另有幾篇用不帶溫度開關的 GAL80 在空間上扣掉某群細胞（[[s-burke-2012-octopamine-dopamine-reward]] 與 [[s-felsenberg-2017-re-evaluation]] 的 `c061-GAL4;MBGAL80`＝用 c061 標記但擋掉蕈狀體內的表現；[[s-aso-2014-mb-architecture]] 的 MB247-GAL80、R58E02-GAL80）。那是「哪些細胞」的工具，不是「哪一段時間」的工具。

## 版本與規模（庫內各篇的溫度與時段）

| 來源 | 壓住（低溫） | 放開（高溫） | 誘發時長 | 對照 |
|---|---|---|---|---|
| Pribbenow 2022 | 18–20 °C | 32 °C | 實驗前 3–5 天 | 全程 18–20 °C 的溫度對照（圖 2 補 2a–d，本庫未取得） |
| Kaldun 2025 | 18 °C 養到羽化 | 30 °C | 羽化後 5–7 天，第 5 天訓練、隨即測驗 | 該頁未寫（相關圖在本庫未取得的補充資料裡） |
| Francés 2026 | 18 °C 飼育 | 30.5 °C | 0–2 日齡成蟲誘發 **3 天**，之後才制約（趨向制約的果蠅在誘發的最後 16 小時移到飢餓管） | 每一種 RNAi 都另做一組「不誘發」的同基因型果蠅 |
| Ofstad 2011 | 18 °C 養育 | 30 °C | 2 日齡成蠅移 30 °C 共 **40 小時**，測試前回 18 °C 2 小時 | w<sup>1118</sup>;attP2 與同一效應品系（w<sup>+</sup>;tubP-GAL80<sup>ts</sup>;UAS-Kir2.1，已回交 DL 背景 10 代）的子代；**另有「同一品系誘導前（18 °C）vs 誘導後（30 °C）」的自身對照** |

Kaldun 2025 說明了為什麼要等這麼久：**受體的半衰期沒有人量過**，基因被剪掉之後細胞裡既有的蛋白還要多久才降解完，無法確定；既然等待時間拿不準，作者就在同一批果蠅上同時測了嫌惡 STM 與 LTM。

## 庫內誰用了它

| 來源 | 用來做什麼 | 得到什麼 |
|---|---|---|
| [[s-pribbenow-2022-postsynaptic-plasticity]] | 配 [[e-vt1211]]，只在成蟲期最後 3–5 天在 M4/6 降低 α5（立即與 3 小時）、α2（3 小時）、Dlg（3 小時） | 四組缺陷都重現（圖 2e–h）：實驗組 PI 約 0.08–0.17，兩個對照組約 0.30–0.40（※ 從圖判讀）。作者據此說受體的需求不是發育造成的 |
| [[s-kaldun-2025-dop1r2-memory-phases]] | 把 Dop1R2 的條件式剔除（[[e-dopamine-receptor]]）推遲到羽化之後，只做全蕈狀體（[[e-ok107-gal4]]）這一組 | 嫌惡 STM 仍正常、嫌惡 LTM 仍顯著受損（Figure 4—figure supplement 3）。**該圖在本庫未取得的補充資料裡，來源頁只能轉述、標 ？待查** |
| [[s-ofstad-2011-visual-place-learning]] | 把 [[e-kir2-1]] 的表現推遲到成蟲期，避開發育期；七條 GAL4 品系（3 條蕈狀體、3 條橢球體、1 條對照） | 兩條橢球體品系（R15B07、R28D01）的探測學習指數中位數由 0.485／0.46 掉到 0.065／0.05，蕈狀體品系不受影響（※ 從圖 4g 判讀）。**本篇同時留下一個本庫其他篇沒有的對照資訊：單純把對照組移到 30 °C，指數本身就由 0.51 掉到 0.375（降 26%），所以「30 °C 的灰盒」不是乾淨基線**（論文未討論） |
| [[s-frances-2026-sugar-sensor-ltm]] | 把多數 RNAi（Gr43a、Gpb5、Gpa2、Lgr1、mAchR-B、TkR99D 等）限制在成蟲期：0–2 日齡成蟲 30.5 °C 三天後才制約 | 排除發育期的影響；這些組都附「不誘發」對照，全部無缺陷。**例外是 FB.5/6 的 ChAT RNAi 與 Shi^ts^（圖 2h、2i），圖上的基因型沒有 Inducible 字樣，※ 推論：那兩組沒有走 TARGET 系統，因此沒有發育期的對照。****敲低幅度以 RT–qPCR 驗證，但那張表（Supplementary Table 5）不在本機 PDF** |
| [[s-wang-2023-forgotten-memory-retrieval]] | 配 [[e-r13f02]]（全蕈狀體神經元）或泛神經元 Elav，把 *amnesiac*、*radish*、*octβ2R*、*crebA*／*crebB*、*orb* 的 RNAi 與 Rac1^V12^／cdc42^V12^ 的過表現限制在成蟲期；各組的 30 °C 時長不同（訓練前 4 天、8 天，或訓練前 8 天至訓練後 4 天） | **時長本身就是變項，而論文沒有解釋為什麼各組不同**：Rac1^V12^ 表現 8 天、cdc42^V12^ 表現 4 天，兩者的結論卻被並列比較（圖 4e、4f） |
| [[s-matsuno-2026-age-related-memory-generalization]] | 兩種用法：(1) 配 `kayak-GAL4`（c-Fos）標記記憶痕跡細胞——18 °C 養、**訓練時升到 32 °C**，讓 GFP 只標到訓練期間 *kayak* 被誘導的細胞；(2) 配 `kayak-GAL4` 驅動受體 RNAi，比較允許溫度（−hs）與限制溫度（＋hs） | **升溫在這裡不是為了限制敲低的時窗，而是為了把報導基因的時窗對準訓練**——庫內其他用法都是前者。代價是升溫期與訓練期重合，所以「訓練依賴」與「升溫依賴」兩個因素綁在一起：未訓練果蠅在同樣升溫下仍有背景 GFP（年輕約 2.5、老年約 6 顆，圖 1D），而老年的背景是年輕的兩倍多。該篇用的是絕對計數、不是減去背景 |

數值見 [[numbers]]。

## 已知的問題

- **溫度位移本身就會壓低行為分數。** [[s-ofstad-2011-visual-place-learning]] 的對照組只是被移到 30 °C，探測學習指數就降 26%（0.51 → 0.375），另一條無效的品系降 32%。**這是庫內唯一一篇能看出這個效果有多大的來源**，而它意味著凡用本工具做的「誘導前 vs 誘導後」比較，都含一份與基因操作無關的下降。
- **庫內只有三篇用它，而其中一篇的圖本庫看不到。** [[s-kaldun-2025-dop1r2-memory-phases]] 的 Gal80<sup>ts</sup> 結果只有正文的轉述，數值與統計都在未取得的補充圖裡（該頁標 ？待查）。本頁的門檻因此是「兩篇都做了這個實驗」，不是「兩篇都有可查的數字」。
- **這組對照的覆蓋面很窄。** [[s-kaldun-2025-dop1r2-memory-phases]] 只做了全蕈狀體、只做了嫌惡的 STM 與 LTM；三條葉與獎賞訓練都沒有做。
- **「限制在成蟲期」不等於「只在訓練時」。** 兩篇的誘發都長達 3–7 天，時間解析度是天，不是分鐘。要只在訓練那幾分鐘操弄，得換 [[e-shibire-ts]] 或 [[e-cschrimson]] 這類工具。
- **抑制是否完全、放開是否完全，兩篇都沒有直接驗證**（例如量操作後蛋白真的減少多少）：？待查。
- **溫度本身是一種干擾。** 32 °C 或 30 °C 既是開關，也改變果蠅的整體狀態；Pribbenow 2022 有全程低溫的溫度對照，Kaldun 2025 的來源頁沒有寫出對應的對照：？待查。

## 相關

- 品系與工具：[[e-split-gal4]]、[[e-vt1211]]、[[e-ok107-gal4]]、[[e-shibire-ts]]、[[e-cschrimson]]、[[e-kir2-1]]
- 受體與基因：[[e-dopamine-receptor]]
- 概念：[[c-appetitive-memory]]、[[c-memory-consolidation]]、[[c-performance-index]]
- 來源：[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-kaldun-2025-dop1r2-memory-phases]]、[[s-ofstad-2011-visual-place-learning]]；只用非溫度型 GAL80 者：[[s-burke-2012-octopamine-dopamine-reward]]、[[s-felsenberg-2017-re-evaluation]]、[[s-aso-2014-mb-architecture]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-matsuno-2026-age-related-memory-generalization]]
- 待開頁面：`c-conditional-knockout`、`e-mb011b`、`e-nachr`、`e-dlg`

