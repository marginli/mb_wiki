---
title: MBON-α3（α3 輸出神經元）
created: 2026-11-13
updated: 2026-12-19
tags: [entity, active, cross-domain]
confidence: medium
---

# MBON-α3（α3 輸出神經元）


**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body）**：果蠅腦中把氣味和好壞經驗連起來的構造。代表氣味的 Kenyon 細胞（KC）把軸突成束排成幾條「葉」（α、α′、β、β′、γ），每條葉沿長度切成一格一格的「區室」；α3 在 α 葉的尖端。細胞以所在區室命名。見 [[e-mushroom-body]]、[[c-mb-compartment]]。
- **α3 與 α′3 不同。** α 與 α′ 是兩條不同的葉；α′3 是 α′ 葉尖端的一格，那裡的輸出神經元是 MBON-α′3ap、MBON-α′3m（Pribbenow 2022 稱「α′3 MBON」），都不是本頁的細胞。
- **MBON**：蕈狀體輸出神經元，接收 KC 的訊號、把結果送出蕈狀體；學習改變的是 KC→MBON 突觸的強弱（見 [[e-mbon]]）。
- **DAN、PPL1**：多巴胺神經元（dopaminergic neuron）送出代表懲罰或獎賞的多巴胺；PPL1 群多傳遞懲罰。PPL1-α3 是送多巴胺進 α3 的那一型（[[e-ppl1-alpha3]]）。
- **CS+／CS−、bias**：訓練時配了電擊的氣味（CS+）與沒配的對照氣味（CS−）。Huang 2024 的 bias＝（CS+ 引起的放電改變 − CS− 引起的放電改變）減去訓練前的同一值，單位每秒放電次數。
- **驅動品系**：讓外加基因只在選定神經元表現的果蠅品系；split-GAL4 把 GAL4 拆成兩半，兩半都在的細胞才有作用（[[e-split-gal4]]）。「弱標」＝也標到另一型，但表現量低。
- **工具**：CsChrimson／Chrimson88 照紅光讓神經元放電（[[e-cschrimson]]）；shibire^ts1（shi）升溫時暫時關掉神經元的輸出（[[e-shibire-ts]]）；TnT（破傷風毒素輕鏈）讓神經元從發育期起就無法釋放傳遞物質（[[e-tnt]]）；電壓成像＝用會隨膜電壓變亮變暗的螢光蛋白（Huang 2024 用 pAce）、每秒拍 1,000 張，看每一次放電。
- **連結體、hemibrain**：用電子顯微鏡重建的神經接線圖；hemibrain 是其中一份（[[e-hemibrain]]），只涵蓋半邊中央腦。
- **UpWiN**：Aso 2023 命名的一群「迎風神經元」，活化時果蠅轉向上風。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值；「該頁」指表格同一列的來源頁。

## 是什麼

**MBON-α3 是樹突在蕈狀體 α3 區室的輸出神經元，用乙醯膽鹼（acetylcholine）傳訊，每側腦 2 顆。** 短名 MBON-14（Aso 2014b 表 1；Aso 2023 寫 MBON14），屬於 V3/V4 群（乙醯膽鹼；與 MBON-γ2α′1、MBON-α′2 同群，Aso 2014b）。同一格的 DAN 是 [[e-ppl1-alpha3]]。在本庫它是「懲罰的長期記憶在哪裡讀出」的主角：Huang 2024 量到電擊訓練讓它對 CS+ 的放電下降並維持到 24 小時；Aso 2023 則發現它與 [[e-mbon-alpha1]] 的末梢匯聚在同一群迎風神經元上，一興奮、一抑制。

## 版本與規模（標記它的品系）

| 品系 | 來源 | 說明 |
|---|---|---|
| MB082C（split-GAL4） | Aso 2014b 圖 2C、7、10、11；Aso 2023 圖 2A、4A | 標 MBON-α3，**也弱標 MBON-α′2**；Aso 2023 型別欄寫「MBON13, 14」 |
| MB093C（split-GAL4） | Aso 2014b；Huang 2024 延伸圖 7d–e | 同上，也弱標 MBON-α′2 |
| G0239-GAL4 | Aso 2014a 表 1、圖 20K（引 Chiang 2011）；Aso 2014b（Plaçais 2013 用過）；Aso 2023 圖 4C | 非 Janelia 品系 |

Huang 2024 電壓成像用哪一條品系標它，來源頁沒有逐型列出（？待查）。細胞數：Aso 2014b 表 1 為 2 顆；Aso 2023 在 hemibrain 右腦數到 2 顆。

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mb-architecture]] | 以 split-GAL4 與雙色標記做解剖分類（表 1、圖 17、20） | 歸為乙醯膽鹼性；末梢與麩胺酸性 MBON-α1 的末梢在次微米距離內重疊；MBON-β1>α 的軸突終止於 α1–α3；MBON-γ1pedc>α/β 在 α3 的末梢偏表層，正是它樹突所在處 |
| [[s-aso-2014-mbon-valence]] | MB082C、MB093C 驅動 CsChrimson 活化；驅動 shi 阻斷，量四種記憶 | 活化：兩條都不顯著。2 小時氣味—糖：兩條都受損，但單獨阻斷 MBON-α′2（MB018B）也顯著，無法排除效果來自 α′2。24 小時電擊長期記憶（只在測驗時阻斷）：MB082C 受損，MB093C 與 G0239 沒有，作者不把它歸給 MBON-α3。酒精記憶：兩條結果不一致 |
| [[s-huang-2024-dopamine-memory-dynamics]] | 頭固定、腳踩小球的活果蠅上以電壓成像量放電；MB093C 驅動 TnT 阻斷；模型中的 Mα3 | 自發約 16 次／s（※ 從圖判讀）。吸引氣味對訓練後，它對 CS+ 的下降持續超過 1 小時，24 小時 bias 仍為負但不顯著；嫌惡氣味對時 CS+、CS− 起初一起降，24 小時 CS− 回升約 +9、CS+ 約 −4，bias 才顯著（※ 從圖判讀）。訓練後自發放電上升。阻斷後 5 分鐘記憶正常、3 小時記憶消失（每組 10 隻）。模型中拿掉 MBON-γ1pedc>α/β 的回饋，3 小時的 α3 改變少 36–63%；它到 PPL1-α3 的興奮性連線擬合出來近乎 0 |
| [[s-aso-2023-upwind-neurons]] | hemibrain 連結數；MB082C 光活化、全細胞記錄 UpWiN；G0239 光活化、離體鈣成像；單獨活化看迎風 | 2 顆 → SMP354 共 319 個突觸、→ SMP353 共 9 個；活化它讓 11 顆 UpWiN 中 3 顆（7 隻）被興奮，有的強到放電；鈣成像峰值約 0.43（n＝5），與 MBON-α1 同時活化時約 0.04（n＝7），沒有統計檢定（※ 從圖判讀）；MB082C 引發迎風只有未經多重比較校正的星號 |
| [[s-takemura-2017-alpha-lobe-connectome]] | 電顯重建兩顆的樹突輸入；光遺傳活化同格 DAN（MB630B）看記憶表現與偏好 | 每顆收 948 顆 KC 約 12,800–13,100 個突觸、PPL1-α3 約 450 個（3.4–3.6%）、兩型前饋 MBON 合計約 160 個（MBON-β1>α 約 100、MBON-γ1pedc>α/β 約 60）；測試時活化 PPL1-α3 使 1 天嫌惡記憶的表現變弱，未訓練果蠅偏好活化 PPL1-α3 的光（與 Aso 2014b 直接活化它沒有趨避效果並不一致，見該來源頁第五節第 11 條） |

| [[s-wang-2023-forgotten-memory-retrieval]] | G0239 與 MB082C 驅動 shi^ts^ 分段阻斷；MB082C 驅動 Ricin^CS^ 阻斷蛋白質合成、驅動兩條 *orb* RNAi；G0239 驅動 GCaMP7f 做鈣成像 | 行為：訓練後 3 小時內阻斷（p ＝ 0.0006、<0.0001）、輕度再訓練時阻斷（p ＝ 0.0264）、測驗時阻斷（p ＝ 0.0423）都毀掉「忘掉的記憶」；只在 90 V 訓練時阻斷則不會。分子：在它裡面阻斷蛋白質合成或剔除 *orb* 都毀掉記憶，剔除 *crebB* 不會（對比 KCαβ 相反）。成像：一次 90 V 訓練後 3–4 小時對 CS+ 的鈣訊號高於 CS−（N ＝ 16，p ＝ 0.0036），24 小時與 8 天後都量不到；**輕度再訓練後立刻又出現**（N ＝ 10，p ＝ 0.0005），而 90 V 訓練後不會立刻出現 |
| [[s-wang-2026-sp-convergence-divergence]] | **連結體**：把 MBON14（＝MBON-α3）標成「吸引的」，依據只有傳遞物質是乙醯膽鹼；它同時出現在 SMP353 與 SIP015 兩顆代表細胞的輸入清單裡 | 在 SMP353 上它是弱輸入（圖 4B 線寬明顯細於 MBON07）；在 SIP015 上它屬於作者點名的「垂直葉 V3/4 與 V2 群、與長期記憶提取有關」那一批興奮性 MBON 之一。⚠️ **「吸引的 MBON14」與本頁上方 Aso 2014b（MB082C、MB093C 兩條品系活化後都不顯著）對不上**，已登記為 [[syn-contradictions]] 1.29，未裁決 |
| [[s-pai-2013-orb-mb-v3-ltm]] | `E0067`、`E1132`、`G0239-Gal4` 驅動 `RICIN^cs`（30 °C 抑蛋白合成，正文未標起迄時間窗）；`G0239 > shi^ts1` 分段阻斷（提取期、0–8／8–16／16–24 h）；`G0239 > GCaMP1.6` 樹突鈣成像；`G0239;Gal80^ts` 篩選 11 條 RNAi／阻斷子（8 分子） | 首度確立 MB-V3（MBON-α3）需新蛋白質合成以形成 ST 1 天 LTM（三品系 PI 降至 ~5–9，`***`）；`shi^ts1` 鎖定 8–16 h（*P* = 0.012）與提取期（*P* = 0.015）需神經傳導；ST 24 h 後 `log10(ΔF_CS+/ΔF_CS-)` 升至 ~0.20–0.21（`***`，⚠️ 未報原始 CS+／CS− 振幅）；依賴 `orb`、`CaMKII`、`fmr`、`stau`、`pum` 局部轉譯，不依賴 `creb2`、`NMDAR`、`orb2` |
| [[s-wu-2017-sequential-mbon-protein-synthesis]] | `G0239-Gal4` 與 `MB082C` 驅動 `RICIN^cs`（滑動 12 h 時間窗）與 GRASP（指向 [[e-dal-neuron]]） | 鎖定 MBON-α3 蛋白質合成時間窗為訓練後 **0–12 h**（0–10 h 與 2–14 h 無效），為三類 MBON 接力中最早啟動者；GRASP 顯示其軸突與 DAL 鄰接 |

數值見各來源頁與 [[numbers]]。Ichinose 2015（引 Plaçais 2013：它參與獎賞長期記憶的提取）只轉述前人結果，不列入表。⚠️ **2026-12-19 一手對帳更正**：[[s-aso-2019-nitric-oxide-cotransmitter]] 曾引 Pai 2013 與 Wu 2017 稱「訓練後頭 3 小時 MBON-α3 需要蛋白質合成」，經核對 [[s-pai-2013-orb-mb-v3-ltm]]（正文未標明時間窗亦未拆解蛋白質合成窗）與 [[s-wu-2017-sequential-mbon-protein-synthesis]]（時間窗為 0–12 h），「頭 3 小時」無一手數據支撐。[[s-pribbenow-2022-postsynaptic-plasticity]] 研究的是 α′3 的 MBON（MB027B），不是本頁的細胞；它的 α3 指的是受體次單元 nAChR α3，也與本頁無關。

## 已知的問題

- **常用的兩條品系都漏到 MBON-α′2。** Aso 2014b 因此不把 2 小時獎賞記憶與 24 小時電擊記憶的效果歸給它。Huang 2024 用的 MB093C 正是 Aso 2014b 在長期記憶中陰性的那一條；兩篇的條件也不同（Huang 用 TnT 從發育期起阻斷、測 3 小時、電擊 20 V；Aso 2014b 只在測驗時以 shi 阻斷、測 24 小時、60 V），所以兩個結果不能直接並排（※ 推論）。
- **「長期改變」裡混有非聯結的成分。** Huang 2024 用嫌惡氣味對訓練時，沒配電擊的 CS− 也一起大幅下降，bias 會低估 CS+ 本身的改變；吸引氣味對在 24 小時已不顯著；48 小時只量了 2 隻。
- **Huang 2024 的「長期」只到 24 小時、行為只測到 3 小時**，不是蛋白質合成依賴的長期記憶的直接證據。
- **它與 MBON-α1 在 UpWiN 上「相抵」的證據較弱。** 離體、三組不同基因型的果蠅、無統計；Aso 2023 圖 4A（MB082C）與 4C（G0239）用不同品系活化它。
- ⚠️ **訓練後它對 CS+ 的反應是變強還是變弱，兩篇相反。** Wang 2023 以鈣成像在一次 90 V 訓練後 3–4 小時量到 CS+ **高於** CS−；Huang 2024 以電壓成像在六回合嫌惡訓練後量到 CS+ 與 CS− 一起**下降**、24 小時才出現負向的 bias。讀數（鈣對放電）、訓練量（一次對六回合）與時間點都不同，本庫不裁決，見 [[syn-contradictions]] 1.21。Wang 2023 自己也引述了文獻中同樣的分歧（Plaçais 2013 等為增強、Jacob & Waddell 2020 為減弱）。
- **α3 與 α′3 容易混。** Huang 2024 也量了 MBON-α′3m，且該篇正文與圖對 α′3、α′3m 的寫法不一致（⚠️ 單篇自身不一致）；Aso 2014a 圖 16D 曾把「MBON-α′3ap」誤植為「MBON-α3′ap」。引用前先確認是哪一條葉。

## 相關

- 腦區：[[e-superior-protocerebrum]]
- 同格 DAN：[[e-ppl1-alpha3]]；末梢交會的另一型：[[e-mbon-alpha1]]；上游回饋：[[e-mbon-gamma1pedc]]；同模型：[[e-mbon-alpha2sc]]
- 細胞：[[e-mbon]]、[[e-dopaminergic-neuron]]；下游：[[e-smp353-354]]（SMP354 收它 319 個突觸）
- 品系與工具：[[e-split-gal4]]、[[e-tnt]]、[[e-shibire-ts]]、[[e-cschrimson]]、[[e-hemibrain]]
- 概念：[[c-memory-consolidation]]、[[c-kc-mbon-plasticity]]、[[c-odor-generalization]]、[[c-valence-coding]]、[[c-memory-extinction]]
- 主題：[[t-mbon-to-action]]、[[t-mbon-dan-feedback]]、[[t-memory-updating]]、[[t-innate-learned-integration]]
- 來源：[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-aso-2023-upwind-neurons]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-wang-2023-forgotten-memory-retrieval]]
- 待開頁面：`e-mb082c`、`e-mb093c`、`e-upwin`

