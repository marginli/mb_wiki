---
title: MB299B（標 PAM-α1 的 split-GAL4 品系）
created: 2026-12-09
updated: 2026-12-09
tags: [entity, active, cross-domain]
confidence: medium
---

# MB299B（標 PAM-α1 的 split-GAL4 品系）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體與區室：** 蕈狀體（mushroom body）是果蠅腦中把氣味與好壞經驗連起來的構造；Kenyon 細胞（KC）的軸突成束排成幾條葉（α、α′、β、β′、γ），每條葉沿長度切成一格一格的「區室」，每格由一型多巴胺神經元（DAN）支配、一到兩型輸出神經元（MBON）讀取（見 [[e-mushroom-body]]、[[c-mb-compartment]]）。**α1 是 α 葉最靠近根部的那一格。**
- **PAM 與 PAM-α1：** PAM 是前腦前內側群的多巴胺神經元，多半傳遞獎賞；支配 α1 格的那一型叫 PAM-α1（見 [[e-pam-cluster]]、[[e-pam-alpha1]]）。
- **split-GAL4：** 把 GAL4 拆成 AD 與 DBD 兩半，分別由兩段調控序列驅動，**兩半都在的細胞才有作用**，所以涵蓋範圍比單一 GAL4 窄得多（見 [[e-split-gal4]]）。`MB299B` 是這類品系的編號。
- **STM／LTM：** 短期記憶與長期記憶。本頁各來源的操作定義不同，見下表。
- **標記：** ※ 推論＝本庫推得、原文沒明說；？待查＝要靠本庫沒有的資料才能確認。

## 是什麼

**`MB299B` 是 Aso 等人 2014 年建立的一批蕈狀體 split-GAL4 品系之一，用途是把外加基因限制在支配 α1 格的那一型獎賞多巴胺神經元（PAM-α1）上。** 同一型細胞在庫內另有 `MB043B`／`MB043C` 兩條品系，各篇分別使用，**三者不可互換**（見 [[e-mb043c]] 與下面的陷阱 2）。**庫內四篇來源引用它，而只有三篇真的拿它做實驗**（[[s-yamagata-2015-distinct-reward-dans]]、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-yan-2026-pam-dpm-sleep-ltm]]；第四篇 [[s-aso-2014-mb-architecture]] 只在表 1 把它列為這一型可用的品系）。三篇的用途橫跨阻斷、活化、RNAi、功能連結與基因表現連錄。**它不是庫內操作 PAM-α1 用得最多的品系**：`MB043C` 有四篇來源拿它做實驗（見 [[e-mb043c]]），比 `MB299B` 多一篇。

**它的來歷決定了它的限制：這是一條用交集縮出來的品系，不是依細胞型分選出來的。** 兩段調控序列的交集落在哪些細胞，要靠影像逐條確認；所以「`MB299B` 標到的」與「PAM-α1 這一型」**不是同義詞**，而庫內各來源給的顆數不一致，量的對象也不同（見下節）。

## 版本與規模（各來源怎麼描述它標到誰）

| 來源 | 描述 | 有沒有自己清點 |
|---|---|---|
| [[s-aso-2014-mb-architecture]] | 表 1 把 `MB043B` 與 `MB299B` 列為 PAM-α1 這一型的品系；該型每半腦 **6 顆以上** | 有，但清的是**細胞型**不是這條品系（表 1 腳註逐字：*"The number of cells in each cell type per brain hemisphere is given."*）。品系標到哪些細胞型的對照表在補充檔 1，**本庫未取得** |
| [[s-yamagata-2015-distinct-reward-dans]] | 正文：以 `MB299B` 標到的「這一類多巴胺神經元**由大約五顆細胞組成**」，並具有 ltm-PAM 特有的外側樹突（圖 4G） | **沒有給計數方法**；句子的主詞是細胞型，不是品系 |
| [[s-ichinose-2015-reward-recurrent-circuit]] | 只寫「`MB299B` 標 PAM-α1」，引 Aso et al. 2014a 與 Yamagata et al. 2015 | 沒有 |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | `MB299B` **每側 12 ± 5 顆**，`MB043B` 每側 6 ± 2 顆 | 有（該篇自己數） |

**上表三個數字不是同一個量：6 以上（細胞**型**，Aso 2014a）、約 5（細胞**型**，Yamagata 2015）、12 ± 5（這條**品系**標到的細胞，Yan 2026）。** 第四個數字來自電顯：hemibrain v1.2 的型別 `PAM11(a1)` **共 14 顆**，其中後綴 `_R` 7 顆、`_L` 7 顆（後綴標的是細胞本體在哪一側，※ 推論），而 **hemibrain 只涵蓋右側蕈狀體，這 14 顆全部分布到右側的 α1**——所以 14 是「支配一格 α1 的顆數」，不是「每腦」也不是「每側」（見 [[syn-contradictions]] 1.18，該條已查證、判定為計數範圍不同）。本庫不把這些值開成矛盾，理由是**量的對象不同**（細胞型 vs 品系標記 vs 電顯的一格涵蓋），而且只有兩個來源自己清點過（Aso 2014a 清的是細胞型，Yan 2026 清的是品系）。**但這也意味著「`MB299B` ＝ 五顆 PAM-α1」這種寫法在庫內站不住**：Yamagata 2015 的「約五顆」講的是細胞型，而 Yan 2026 實際數這條品系時得到的是兩倍以上。**這條品系到底標到幾顆、其中幾顆是 α1 以外的，庫內回答不了：`？待查`。** Yan 2026 圖 6G 只給各區室的投射強度分級，而該格沒有列 β′2 與 γ5 兩欄（見 [[s-yan-2026-pam-dpm-sleep-ltm]] 的問題與限制）。

## 庫內誰用了它

| 來源 | 用哪些工具 | 用來做什麼、得到什麼 |
|---|---|---|
| [[s-aso-2014-mb-architecture]] | 建立（**非使用**） | 表 1 列為 PAM-α1 的品系之一（該列逐字為 `PAM-α1`、`PAM-11`、`>6`、`MB043B, MB299B`）。**正文與圖說都沒有單獨呈現 `MB299B` 的表現樣式。** 同篇圖 14O 指出 PAM-α1 的末梢**略超出** [[e-mbon-alpha1]] 樹突的範圍、延伸到柄的遠端，是「DAN 與 MBON 完全對齊」的例外——**但那是細胞型的結果，圖說沒有寫用哪一條品系** |
| [[s-yamagata-2015-distinct-reward-dans]] | `UAS-shibire^ts1^`（訓練期間阻斷，33 °C）；`UAS-dTrpA1`（熱活化，圖 S9） | **庫內把 PAM-α1 指認為長期記憶獎賞訊號的那一篇。** 四組阻斷：2 M 蔗糖的 STM 不受影響（0.33 對 0.31／0.35，`ns`）、LTM 掉到 0.065（對照 0.315／0.44，`**`）；3 M 阿拉伯糖的 STM 不受影響（`ns`）、3 M 阿拉伯糖＋2 M 山梨醇的 LTM 掉到 0.057（`*`）。**充分性那一半在圖 S9，本庫未取得**（該篇的補充資料全部取不到） |
| [[s-ichinose-2015-reward-recurrent-circuit]] | `UAS-shibire^ts1^`（訓練時、訓練後 1 小時、測驗時分別阻斷）；RNAi 降低 NMDA 受體次單元 | 訓練時阻斷：24 小時記憶剩約 18%（實驗組約 0.06，兩對照約 0.27 與 0.38）；訓練後立刻阻斷 1 小時也傷 24 小時記憶，22 小時後阻斷不傷；測驗時阻斷不顯著（n 小）。**這是把 [[s-yamagata-2015-distinct-reward-dans]] 的「寫入期需要」延伸到「訓練後第一個小時也需要」的來源** |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | `UAS-dTrpA1`（活化 1 小時）、`UAS-shi^ts1^`（阻斷 2.5 小時）、`UAS-P2X2`（功能連結）、`Tric-LUC`（連錄訓練後 3 小時的鈣依賴轉錄） | **訓練後**活化傷 24 小時趨向記憶並切碎當晚睡眠；**阻斷的結果與 `MB043B` 相反**——`MB299B` 阻斷傷記憶、不傷睡眠，`MB043B` 阻斷傷睡眠、不傷記憶。以 P2X2 活化它使 DPM 的鈣下降 |

數值見各來源頁與 [[numbers]]。

## 引用時的陷阱

1. **活化它是造出記憶還是傷害記憶，取決於時機。** [[s-yamagata-2015-distinct-reward-dans]] 在**訓練當下**配著氣味熱活化它，造出長期記憶（正文逐字 "thermoactivation of MB299B in starved flies revealed sufficiency of these neurons for LTM"，**資料在圖 S9，本庫未取得、沒有數值可核**）；[[s-yan-2026-pam-dpm-sleep-ltm]] 在**訓練之後**活化它，24 小時記憶反而變差。**兩者不矛盾**（一個是在寫入窗內補上獎賞訊號、一個是在鞏固期加入不該有的訊號），**但「活化 PAM-α1 對記憶好或不好」這句話沒有時機就沒有意義**。阻斷那一側則兩個時機同向：訓練當下阻斷（Yamagata 2015，圖 4I）與訓練後阻斷 2.5 小時（Yan 2026）都傷 24 小時記憶。
2. **`MB299B` 與 `MB043B`／`MB043C` 不可互換。** [[s-yan-2026-pam-dpm-sleep-ltm]] 用同樣的阻斷在兩條品系上得到相反的表現型（記憶 vs 睡眠），而 [[s-aso-2014-mb-architecture]] 已說明 `MB043B` 與 `MB043C` 是同一對增強子、AD 插在不同位置的兩個品系。**凡引用「PAM-α1 的實驗」都要指明用的是哪一條。**
3. **「約五顆」這個數字的主詞是細胞型，不是這條品系。** 見上節。
4. **它在 PAM-α1 以外標到什麼，庫內無法判斷——因為能回答的資料本庫都沒有取得。** 這不等於「沒有人做過」：Aso 2014a 表 1 腳註指向補充檔 1（每條 split-GAL4 標到哪些細胞型的對照表），Yan 2026 圖 6G 圖說指向補充檔 1 與 2，Yamagata 2015 的 TH 免疫染色在圖 S2——**三份都未取得**。另外 Yamagata 2015 那句「被標到的細胞多數對 TH 呈陽性」的主詞是 `R48B04` 與 `R15A04` 兩條 GAL4，**不是 `MB299B`**。所以此項為 `？待查`。

## 相關

- 細胞：[[e-pam-alpha1]]、[[e-pam-cluster]]、[[e-dopaminergic-neuron]]、[[e-mbon-alpha1]]
- 品系：[[e-split-gal4]]、[[e-mb043c]]、[[e-r15a04-gal4]]、[[e-r58e02]]
- 工具：[[e-shibire-ts]]、[[e-dtrpa1]]、[[e-p2x2]]
- 概念：[[c-mb-compartment]]、[[c-memory-consolidation]]、[[c-appetitive-memory]]
- 主題：[[t-mbon-dan-feedback]]、[[t-memory-updating]]
- 來源：[[s-aso-2014-mb-architecture]]、[[s-yamagata-2015-distinct-reward-dans]]、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-yan-2026-pam-dpm-sleep-ltm]]
- 待開頁面：`e-mb043b`、`e-tric-luc`
