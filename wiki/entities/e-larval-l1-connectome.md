---
title: 一齡幼蟲（L1）電子顯微鏡連結體
created: 2026-12-03
updated: 2026-12-03
tags: [entity, active, cross-domain]
confidence: medium
---

# 一齡幼蟲（L1）電子顯微鏡連結體

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **連結體（connectome）**：把一塊腦組織連續切成薄片、以電子顯微鏡逐片拍照，再把每一顆神經元的形狀重建出來、把每一個突觸標出來，得到的「接線圖」。它給的是**解剖上有沒有連、連了幾個突觸**，不是**功能上強不強**。
- **一齡（first instar, L1）**：果蠅幼蟲孵化後的第一個齡期，本庫的幼蟲電顯資料都取自這個階段。幼蟲共三個齡期，行為實驗常用三齡。
- **突觸數 vs 連結處數**：同一對細胞之間可以有很多個突觸。本頁的表格一律註明某個數字算的是哪一種。
- **蕈狀體、KC、MBIN、MBON**：蕈狀體（[[e-mushroom-body]]）是果蠅腦中把氣味與好壞結果連起來的構造；Kenyon 細胞（[[e-kenyon-cell]]）代表氣味；蕈狀體輸入神經元（MBIN）送進獎懲訊號；輸出神經元（[[e-mbon]]）把價值送往下游。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**一隻一齡幼蟲的完整中樞神經系統被連續切片、以電子顯微鏡拍完、逐顆重建出來的接線圖。** 它是本庫「幼蟲」那一側全部解剖論述的共同底座：庫內三篇幼蟲來源（[[s-eschbach-2021-learned-innate-valence-integration]]、[[s-franke-2026-octopamine-tunes-dan]]、[[s-zimmerman-2026-larval-mb-laterality]]）的細胞命名（MBON-a2、m1、DAN-h1 這一套單字母加數字）全部出自它，而不是出自各篇自己的解剖。

**它在文獻上分成好幾次釋出，而本庫不確定它們是不是同一份影像。** 依庫內來源可以點名的有四次：

| 釋出 | 內容 | 本庫知道它的途徑 |
|---|---|---|
| Ohyama et al. 2015 | 影像資料本身首次出現 | [[s-eschbach-2021-learned-innate-valence-integration]] 的登記（見 [[numbers]]） |
| Berck et al. 2016 | 嗅葉（antennal lobe）的完整接線圖 | [[s-zimmerman-2026-larval-mb-laterality]] 的文獻 12 |
| Eichler et al. 2017 | **蕈狀體**的完整連結體，含傳遞物質標定與 24 型 MBON 的命名 | 庫內**九篇**來源頁點名引用過（2026-12-03 `grep -rl Eichler wiki/sources/` 的結果）；另有 [[s-aso-2023-upwind-neurons]] 把它的數字登記在 [[numbers]]，但該來源頁正文沒有點名 |
| Winding et al. 2023 | **全腦**連結體 | [[s-eschbach-2021-learned-innate-valence-integration]] 與 [[s-zimmerman-2026-larval-mb-laterality]]（文獻 27） |

**`？待查`：這四次釋出是不是同一隻幼蟲、同一份電顯影像。** [[s-eschbach-2021-learned-innate-valence-integration]] 的來源頁已經記下「論文沒有明說兩者是不是同一份電顯影像」（指該篇自己新重建的部分與 Eichler 2017）；Zimmerman 2026 的圖 1D 同時引 Berck 2016 與 Winding 2023 卻沒有說明兩份資料怎麼合併。標了就不填。

**已知的取像參數只有一組**：切片解析度 3.8 × 3.8 × 50 nm，材料是一隻雌性一齡幼蟲的完整中樞神經系統（由 [[s-eschbach-2021-learned-innate-valence-integration]] 登記）。

## 庫內的用法

**本頁的開頁門檻是「至少兩篇來源實際使用這份資料」，而不是「引用它的數字做比較」**（使用者 2026-12-01 裁示）。下表的前兩列是實際使用，第三列起是只轉述。

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-eschbach-2021-learned-innate-valence-integration]] | **重新分析**：拿 Eichler 2017 的突觸連結與傳遞物質標定，疊上自己用光活化測出的 MBON 價值標籤，數連線（該頁第三套實驗，圖 2i） | 價值相反的 MBON 之間有側向抑制：負價值以抑制性突觸接到正價值的有 **6 處**，反方向有 **3 處**（讀數是連結的處數，不是突觸數）。該篇另外自己新重建了一部分（第四套） |
| [[s-zimmerman-2026-larval-mb-laterality]] | **自己數突觸**：圖 3D 量五型 MBON 的突觸前／後位點在同側與對側的分布（引 Eichler 2017）；圖 4F 量三型 MBON 的主要突觸後夥伴（在兩個半腦都收到至少 5 個突觸者）的同側／對側突觸前位點數 | 五型 MBON 的樹突／軸突側別各不相同，而且**與功能上的側別調性對不起來**（MBON-a2 軸突兩側相當卻有顯著同側偏向；MBON-h1/h2 兩側都偏同側卻左右對稱）。`？待查`：圖 4F 用的是哪一次釋出的資料，圖說沒有寫 |
| [[s-franke-2026-octopamine-tunes-dan]] | 只轉述比例 | 討論節引 OAN-g1 的輸出突觸有 **28%** 落在 MBON-g1／g2 上（對 DAN-g1 占 0.02%、對 KC 占 0.04%） |
| [[s-li-2020-mb-connectome]] | 只當平行參照 | 以「幼蟲每一型細胞數少得多」當成蟲 hemibrain 結果的對照；並引它與自己同樣看不出 KC 對嗅覺 uPN 的取樣結構 |
| [[s-takemura-2017-alpha-lobe-connectome]] | 只當平行發表的對照 | 兩篇同期發表，看到相同的新連結（KC→DAN、DAN→MBON） |
| [[s-gkanias-2022-incentive-circuit]] | 只轉述比例 | 引「幼蟲 KC 的輸入有 60% 來自其他 KC」，用來推論成蟲 KC 的局部競爭（**跨發育階段外推，該篇未標明**） |
| [[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-jiang-2021-heterogeneous-dopamine-model]] | 只當解剖佐證 | 分別引「同一個 DAN 末梢裡同時有清亮小泡與緻密核心小泡」「多巴胺可直接作用在突觸後的解剖基礎」「模型的生物學背景」 |

數值見 [[numbers]]。

## 引用時的陷阱

1. **一齡的接線圖配三齡的行為，是本庫幼蟲來源的共同結構，而不是某一篇的疏忽。** [[s-eschbach-2021-learned-innate-valence-integration]] 的電顯與鈣成像是一齡、行為是三齡；[[s-zimmerman-2026-larval-mb-laterality]] 完全一樣（成像一齡、行為三齡），而後者自己在限制裡承認不知道左右整合的功能架構在後續齡期如何維持或重組。**凡是「接線這樣 → 行為那樣」的論證，中間都跨了兩個齡期。**
2. **「幼蟲蕈狀體有幾顆 KC」在本庫有兩個數字，而差別在一個限定詞。** [[s-zimmerman-2026-larval-mb-laterality]] 寫約 **100 顆** KC，[[s-aso-2023-upwind-neurons]] 寫約 **70 顆「成熟（mature）」** KC，兩筆都標「引 Eichler 2017」。**2026-12-03 回查兩篇原文確認：Aso 2023 有 mature 這個限定詞，Zimmerman 2026 沒有**，所以兩個數字很可能算的不是同一群細胞，依本庫硬規則「值不同不等於矛盾」**不開矛盾條目**。？待查：Eichler 2017 自己報的總數與成熟數各是多少——該篇不在本庫，兩筆都是轉引，無法核對。**引用這個數字時一定要把限定詞帶上。**
3. **幼蟲的細胞命名與成蟲完全是兩套，不要對應。** 幼蟲 MBON 是字母加數字（a1…q1，24 型），成蟲是以區室命名（MBON-γ1pedc>α/β 等）。[[s-eschbach-2021-learned-innate-valence-integration]] 的來源頁已明記「論文沒有把兩者對應」。
4. **區室的名字也有兩套，而兩套都是 11 格。** [[s-zimmerman-2026-larval-mb-laterality]] 的圖 2B 用解剖縮寫（CA、IP、LP、LA、UVL、IVL、LVL、SHA、IT、LT、UT），[[s-franke-2026-octopamine-tunes-dan]] 的圖 2A 用字母 a–k。**本庫目前只能從 Zimmerman 2026 的圖 3B 讀出五型 MBON 落在哪一格**（a2 在 CA、c1 在 LP、i1 在 UT、h1/h2 在 SHA、m1 跨 IVL／LVL／LA），其餘字母對應哪一格沒有來源可查。
5. **突觸數不等於功能強度，而這份資料最常被這樣用。** [[s-zimmerman-2026-larval-mb-laterality]] 本身就是最好的反例：五型 MBON 裡有兩型的功能側別與突觸分布相反。該篇正文也明寫「除了樹突與軸突都純粹單側的細胞型之外，光靠解剖很難對某一型 MBON 的反應側別做出有把握的預測」。
6. **傳遞物質是轉引的標定，兩篇都沒有自己量。** 庫內的「興奮／抑制」判定（[[s-eschbach-2021-learned-innate-valence-integration]] 圖 2i 的 6 處與 3 處抑制性連結）與 [[s-zimmerman-2026-larval-mb-laterality]] 對 h1/h2 與 k1 的說法，都建立在 Eichler 2017 的傳遞物質標定上。**Zimmerman 2026 用的動詞是 likely**（原文 "—likely release the inhibitory neurotransmitters GABA and glutamate (13, 31)"），Eschbach 2021 則直接當成既有標定使用。`？待查`：**Eichler 2017 是用什麼方法做這個標定的，庫內兩篇都沒有交代**（該篇不在本庫）。所以引用時只能寫「依 Eichler 2017 的標定」，不要寫成量測結果。另見 [[c-neurotransmitter-prediction]]。

## 相關

- 概念：[[c-connectome-model]]、[[c-mb-compartment]]、[[c-neurotransmitter-prediction]]、[[c-larval-chemotaxis]]
- 實體：[[e-kenyon-cell]]、[[e-mbon]]、[[e-mushroom-body]]、[[e-catmaid]]、[[e-hemibrain]]、[[e-fafb]]、[[e-flywire]]、[[e-split-gal4]]
- 主題：[[t-mbon-to-action]]、[[t-innate-learned-integration]]
- 來源：[[s-eschbach-2021-learned-innate-valence-integration]]、[[s-zimmerman-2026-larval-mb-laterality]]、[[s-franke-2026-octopamine-tunes-dan]]、[[s-li-2020-mb-connectome]]、[[s-takemura-2017-alpha-lobe-connectome]]
- 待開頁面：`e-dorsal-organ`、[[e-lateral-horn]]（2026-12-03 已開頁）、`c-synapse-count-vs-strength`
