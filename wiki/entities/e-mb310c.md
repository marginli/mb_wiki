---
title: MB310C 驅動品系（MB310C split-GAL4）
created: 2026-11-30
updated: 2026-11-30
tags: [entity, active, cross-domain]
confidence: medium
---

# MB310C 驅動品系（MB310C split-GAL4）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body）**：果蠅腦中把氣味和好壞經驗連起來的構造。代表氣味的 Kenyon 細胞（KC）把軸突排成幾條「葉」（α、α′、β、β′、γ），每條葉沿長度切成一格一格的「區室」（例如 α1、γ1pedc）。見 [[e-mushroom-body]]、[[c-mb-compartment]]。
- **MBON**：蕈狀體輸出神經元，讀取某一格 KC 的訊號、推動果蠅靠近或走開。**MBON-α1** 是 α1 格的輸出神經元（[[e-mbon-alpha1]]）。
- **DAN、PAM-α1**：多巴胺神經元；PAM-α1 是支配 α1 格的那一型（[[e-pam-alpha1]]）。
- **驅動品系、split-GAL4**：讓外加基因只在選定神經元表現的果蠅品系。split-GAL4 把 GAL4 拆成兩半（AD 與 DBD），兩半都在的細胞才有作用（[[e-split-gal4]]）。基因型寫「X/+」表示只帶一個品系的對照組。
- **活化與阻斷工具**：CsChrimson／Chrimson88 照紅光讓神經元放電（[[e-cschrimson]]）；dTrpA1 升溫讓神經元放電（[[e-dtrpa1]]）；shibire^ts1^ 升溫時暫時關掉神經元的輸出（[[e-shibire-ts]]）。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**MB310C 是一條 split-GAL4 品系，用來只操作 MBON-α1 這一型輸出神經元。** 它出現在 [[s-aso-2014-mb-architecture]] 的品系總表與圖 11A，而在 [[s-aso-2014-mbon-valence]] 的氣味—糖記憶實驗裡，MBON-α1 **只有 MB310C 一條品系**（該篇來源頁已記下這一點不符合作者自訂的「兩條品系都看到才算」標準）。本庫四篇來源用它做過活化、阻斷、GRASP 與電生理；除了 Ichinose 2015 在同一篇內另用 MB323B 之外，沒有跨篇的第二條 α1-MBON 品系作為交叉驗證，**本庫所有關於 MBON-α1 的功能結論，幾乎都經過這一條品系**。

## 版本與規模

| 項目 | 數值 | 來源 |
|---|---|---|
| 標到的細胞型 | 只標 MBON-α1 一型 | Aso 2014a 表 1；[[e-mbon-alpha1]] |
| MBON-α1 的顆數 | 每半腦 2 顆（電顯重建；本庫記為 MBON-α1-A 與 -B） | [[s-takemura-2017-alpha-lobe-connectome]] 圖 2O |
| 本品系標到幾顆 | **沒有任何一篇量過**：`？待查` | 本庫稽核；四篇都沒有報告涵蓋率 |

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mbon-valence]] | 驅動 CsChrimson 活化未受訓果蠅（圖 2C）；驅動 shi^ts1^ 阻斷，量 2 小時氣味—糖記憶（圖 7） | 活化沒有偏好（中位數約 0）；阻斷使 2 小時獎賞記憶顯著受損。只有一條品系，依該篇方法只算「提示性」 |
| [[s-ichinose-2015-reward-recurrent-circuit]] | 與 MB323B 並用：shi^ts1^ 在訓練時、訓練後、測試時阻斷；dTrpA1 活化 1 分鐘代替糖；GRASP（配 R72D01-LexA） | 訓練時阻斷使 24 h 記憶剩對照的約 34%；訓練後 0–1 h 阻斷剩約 24%，22 h 後阻斷無效；活化 1 分鐘配氣味即可寫入 24 h 偏好 |
| [[s-aso-2023-upwind-neurons]] | 驅動 Chrimson88 光活化，對下游迎風神經元 UpWiN 做全細胞記錄；離體鈣成像；單獨活化看迎風行為 | 活化它讓 17 顆 UpWiN 中 4 顆（12 隻果蠅）被抑制；鈣成像看不到下降；單獨活化不引起迎風 |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | 驅動 dTrpA1 活化 1 h 或 shi^ts1^ 阻斷 2.5 h，在飢餓與飽食兩種狀態下量睡眠，並量訓練後 24 h 記憶 | 活化不改變睡眠、卻傷 24 h 記憶（`*`，n = 17–20）；阻斷在兩種狀態下都減少睡眠並增加段數與 P(wake)，也傷 24 h 記憶（`**`，n = 17–18）。**阻斷的記憶結果與 Ichinose 2015 同方向，是本庫少數的跨篇重現** |

## 已知的問題

- **涵蓋率從來沒被量過。** 四篇都把它當成「MBON-α1 的工具」，但沒有一篇報告它標到兩顆 MBON-α1 中的幾顆、有沒有標到別的細胞。`？待查`。
- **單一品系的陰性結果不能當成否證。** Aso 2014b 活化它沒有偏好、Aso 2023 單獨活化不引起迎風，這兩個陰性結果都只有這一條品系；[[e-mbon-alpha1]] 已記錄這一點。
- **活化與阻斷在本庫產生同方向的記憶缺損。** Yan 2026 的圖 11E、11F 兩種相反的操作都傷 24 h 記憶，Ichinose 2015 的阻斷也傷。**「活化也壞、阻斷也壞」在本庫目前沒有機制解釋**，Yan 2026 自己把它歸為「睡眠角色與記憶角色可以分離」。

## 相關

- 標到的細胞：[[e-mbon-alpha1]]；同格的 DAN：[[e-pam-alpha1]]
- 品系機制：[[e-split-gal4]]；工具：[[e-cschrimson]]、[[e-dtrpa1]]、[[e-shibire-ts]]、[[e-grasp]]
- 主題：[[t-mbon-dan-feedback]]、[[t-mbon-to-action]]
- 來源：[[s-aso-2014-mbon-valence]]、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-aso-2023-upwind-neurons]]、[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-aso-2014-mb-architecture]]（品系的原始出處）
- 待開頁面：`e-mb323b`
