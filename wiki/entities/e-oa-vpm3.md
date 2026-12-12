---
title: OA-VPM3（一對章魚胺神經元）
created: 2026-12-10
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: medium
---

# OA-VPM3（一對章魚胺神經元）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **章魚胺（octopamine, OA）**：昆蟲腦中一種調節性傳遞物質，功能上常被拿來與哺乳類的正腎上腺素類比。合成它的酵素是 Tβh（[[e-tbh]]），驅動它那一群細胞的常用工具是 [[e-tdc2-gal4]]。
- **VPM**：**論文裡從來沒有展開這個縮寫**，它出自 Busch 等 2009 的章魚胺神經元圖譜；庫內四篇都照抄這個標籤。
- **蕈狀體（mushroom body, MB）／KC／MBON／DAN**：見 [[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-mbon]]、[[e-dopaminergic-neuron]]。
- **扇形體（fan-shaped body, FB）**：中央複合體的一部分，見 [[e-fan-shaped-body]]；dFB 是它的背層，長期被當成果蠅的睡眠開關所在。
- **上原腦（SP）**：SMP／SIP／SLP／CRE 四塊神經氈，見 [[e-superior-protocerebrum]]。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**每腦一對（左右各一顆）的章魚胺神經元，細胞體在前腹外側的食道區，末梢廣泛鋪在上原腦（主要是 SMP 與 SLP）、蕈狀體的 γ 葉與扇形體。** 它屬於 Busch 等 2009 圖譜裡「伸進蕈狀體的四類章魚胺神經元」之一（另三類是 OA-VUMa2、OA-VPM4、OA-VPM5）。

**庫內四條線在它身上交會，而四條線量的是完全不同的東西**：糖獎賞學習（它被排除）、睡眠與雄性求偶（它是主角）、攻擊（章魚胺壓抑撲擊需要它）、價值整合的接線圖（它是一個調控輸入）。這是本頁存在的理由——**同一顆細胞在四個子領域各有一種身分，而四篇論文互不引用對方的讀數**（唯一的例外是本庫自己在 [[e-mbon-gamma1pedc]] 接出來的那一條）。

## 版本與規模（庫內各篇標到它的工具）

| 來源 | 工具 | 這個工具涵蓋誰 |
|---|---|---|
| [[s-burke-2012-octopamine-dopamine-reward]] | `NP7088`、`0665-GAL4`、`0891-GAL4` | 三者是**套疊**的：NP7088 ＝ VUMa2 ＋ VPM3 ＋ VPM4；`0665-GAL4` ＝ VPM3 ＋ VPM4；`0891-GAL4` ＝ 只有 VPM4。**所以 VPM3 從來沒有被單獨標到**，對它的檢驗全部是「有它的組」減「沒它的組」 |
| [[s-reyes-2026-vpm3-sleep-arousal]] | `SS46630`（＝ `77F03-p65ADZp` ＋ `VT058566-ZpGdbd`，見 [[e-split-gal4]]）；另有 `MB022B`（VPM3＋4）、`R24E06`（VPM3＋4）、`24E06-LexA` | **`SS46630` 是庫內唯一一條只標 VPM3、不碰 VPM4、也不碰腹神經索的品系**。注意該篇的 CaLexA 影像改用 `24E06-GAL4`（含 VPM4），作者自陳「無法排除 VPM4 的參與」 |
| [[s-wang-2026-hunger-aggression-mbon11]] | `MB022B`（VPM3＋4）、`MB021B`（只有 VPM4） | 用「有 VPM3 的組顯著、只有 VPM4 的組 `ns`」這個對比把效果歸給 VPM3 |
| [[s-wang-2026-sp-convergence-divergence]] | 不用遺傳工具，只查 [[e-hemibrain]] v1.2.1 與 [[e-flywire]] v783 的連結 | 細胞身分來自連結體既有的標註 |

連結體裡的識別碼：hemibrain 的兩顆是 **329566174** 與 **5813061260**（依 [[s-reyes-2026-vpm3-sleep-arousal]]）。

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-burke-2012-octopamine-dopamine-reward]] | 用三條套疊的驅動品系逐一活化，問糖獎賞需不需要伸進蕈狀體的章魚胺神經元 | **陰性，而且是該篇的第一筆代價**：四類（含 VPM3）對糖獎賞「既不充分也不必要」。該篇另以解剖理由排除 VPM5，但**沒有排除 VPM3 在別處有作用**——它只排除了「在蕈狀體裡傳遞糖的獎賞」 |
| [[s-reyes-2026-vpm3-sleep-arousal]] | 整篇的主角：活化、抑制、求偶計分、CaLexA 活動報導、連結體查詢、細胞上位實驗、受體敲低、GRASP ＋ 鈣成像 | **它同時推動清醒與雄性求偶**：活化 `SS46630` 夜間睡眠由約 580 分鐘掉到約 150；抑制（Kir2.1）增加白天睡眠並降低 P(wake)；震動喚醒實驗顯示被壓住的雄蠅「叫不醒」而非「不想動」。促醒作用需要 KC（`35B12`、`14H06` 有效，`19B03` 無效；原文把三條品系涵蓋的細胞合稱「γ 與 α′β′」）、五條 DAN 品系，以及 **MBON 品系 `MB011B` 與 `MB298B`**；而 **`MB112C` 與 `MB078C`（該篇正文稱 MBON11、MBON10）無效**——**解剖上接得到不等於功能上用得到**。※ 推論：品系名對到 MBON 編號這一步是本庫依 [[e-mb112c]] 推得的，該篇沒有自己對應。受它的雄性專一 FruM 控制。它自己受扇形體第 6 層抑制。⚠️ 該篇**完全沒有做學習或記憶實驗** |
| [[s-wang-2026-hunger-aggression-mbon11]] | 把它當成章魚胺壓抑撲擊的來源：比較 `MB022B`（含 VPM3）與 `MB021B`（只有 VPM4） | 章魚胺對撲擊的壓抑**需要 VPM3**（補充圖 3j：`MB022B` `**`、`MB021B` `ns`）。同篇的連結體圖另顯示 **MBON11 ↔ OA-VPM3 是雙向的**（hemibrain，依圖 3b）：MBON11 → OA-VPM3 **154** 個突觸、OA-VPM3 → MBON11 **144** 個。**FlyWire 那一張（補充圖 3b）的輸入方向只有 20 個突觸**（OA-VPM4 是 45），輸出方向的對應值該頁沒有登記：`？待查`。兩個方向在兩張圖上都是較小的連結，而該篇沒有並列這兩張圖 |
| [[s-wang-2026-sp-convergence-divergence]] | 不操作它，只把它列進 SMP353 與 SIP015 的輸入清單（圖 4B、圖 6B） | 它是這兩顆上原腦匯聚神經元**唯一的章魚胺輸入**（SMP353 另有一型血清素輸入 5-HTPMPD01；SIP015 除了這兩者還有 ExR3 與 PPL107）。⚠️ **該篇的總結模型圖（圖 7）把全部調控輸入省略了**，所以這條線在論文自己的結論裡沒有角色。突觸數 `？待查`（圖 4B 線寬只分五級） |
| [[s-wu-2025-octopamine-brp-heterogeneity]] | 以 `MB022B-GAL4`（OA-VPM3＋4）標記 `CD8::GFP` 與囊泡標記 `nSyb::CLIP` 觀察其沿 γ 葉之突觸分布（未操作其活性） | 顯示 OA-VPM3/4 囊泡高度集中於 γ1（與 `Tdc2-GAL4` 在 γ1 達最高 AZ 密度約 0.036 /µm³ 一致），和 γ KC 內源 Brp 在 γ1 最低、往 γ5 遞增近三倍的梯度互補；作者推論其透過 Octβ2R/Rut 調控 γ KC 活性區異質性，但未單獨沉默 OA-VPM3/4 驗證 |

## 已知的問題

1. **「VPM3 的效果」在庫內有兩種成立方式，強度差很多。** [[s-reyes-2026-vpm3-sleep-arousal]] 有一條只標 VPM3 的品系（`SS46630`），這是直接證據；[[s-burke-2012-octopamine-dopamine-reward]] 與 [[s-wang-2026-hunger-aggression-mbon11]] 都是靠「含 VPM3 的品系 vs 只含 VPM4 的品系」相減推出來的。**後者的推論前提是兩條品系除了 VPM3 之外涵蓋範圍相同，而兩篇都沒有逐顆比對過。**
2. **四篇的讀數之間沒有任何橋接。** 糖獎賞（陰性）、睡眠與求偶（陽性）、攻擊（陽性）、價值整合的接線（只有解剖）——**庫內沒有任何一篇在同一批果蠅身上量過其中兩種**。特別是「它在 SMP353 上做什麼」完全沒有功能資料。
3. **它和 MBON-γ1pedc>α/β 的關係在庫內有三種讀數，其中一種是陰性。** [[s-reyes-2026-vpm3-sleep-arousal]] 圖 6F：阻斷 MBON11 **不**救回 VPM3 造成的夜間失眠（`ns`）；[[s-wang-2026-hunger-aggression-mbon11]]：操作同一顆 MBON11 **改變**攻擊（陽性），而章魚胺壓抑撲擊需要 VPM3。**兩篇的工具、時間窗與行為讀數都不同，本庫不裁決**（見 [[e-mbon-gamma1pedc]]）。
4. **它伸進蕈狀體的那一段在「學習」這條線上只被測過一次，而那一次是陰性。** 所以本庫不能說「章魚胺經 VPM3 影響學習」，也不能說「不影響」——Burke 2012 測的只有糖獎賞的充分性與必要性。[[s-reyes-2026-vpm3-sleep-arousal]] 討論節引了一篇說 VPM3 活化促進糖的短期記憶、抑制長期記憶的研究（Kapoor & Waddell 2024），**那是未經同儕審查的 bioRxiv 預印本**，本庫未收錄。
5. **CaLexA 那組影像的細胞歸屬是 VPM3＋VPM4，不是 VPM3。** [[s-reyes-2026-vpm3-sleep-arousal]] 用 `SS46630` 驅動 CaLexA 時訊號微弱或偵測不到，只能改用 `24E06-GAL4`；作者自陳無法排除 VPM4，但結果節的結論句仍寫 VPM3。
6. **VPM 這個縮寫在庫內四篇都沒有被展開。** 它的全稱要回查 Busch 等 2009，而那篇不在本庫：`？待查`。

## 相關

- 腦區：[[e-superior-protocerebrum]]、[[e-fan-shaped-body]]、[[e-mushroom-body]]
- 細胞：[[e-mbon-gamma1pedc]]、[[e-smp353-354]]、[[e-kenyon-cell]]、[[e-dopaminergic-neuron]]
- 工具與資料：[[e-tdc2-gal4]]、[[e-tbh]]、[[e-split-gal4]]、[[e-kir2-1]]、[[e-dtrpa1]]、[[e-grasp]]、[[e-hemibrain]]、[[e-flywire]]
- 概念：[[c-octopamine-reward-signal]]、[[c-sleep-regulation]]、[[c-valence-coding]]
- 主題：[[t-innate-learned-integration]]、[[t-mbon-to-action]]
- 待開頁面：`e-calexa`（累積活動報導系統）、`e-oamb`、`e-octbeta2r`（兩種章魚胺受體）、`e-fruitless`
