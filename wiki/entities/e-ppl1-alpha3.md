---
title: PPL1-α3 多巴胺神經元（PPL1-α3）
created: 2026-11-13
updated: 2026-11-13
tags: [entity, active, cross-domain]
confidence: medium
---

# PPL1-α3 多巴胺神經元（PPL1-α3）


**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body）**：果蠅腦中把氣味和好壞經驗連起來的構造。代表氣味的 Kenyon 細胞（KC）把軸突成束排成幾條「葉」（α、α′、β、β′、γ），每條葉沿長度切成一格一格的「區室」（例如 γ1pedc、α2、α3）；細胞以所在區室命名。見 [[e-mushroom-body]]、[[c-mb-compartment]]。
- **DAN、PAM、PPL1**：多巴胺神經元（dopaminergic neuron）送出代表懲罰或獎賞的多巴胺；PAM 群多傳遞獎賞，PPL1 群多傳遞懲罰（見 [[e-dopaminergic-neuron]]）。
- **MBON**：蕈狀體輸出神經元，接收 KC 的訊號、推動果蠅靠近或走開；學習改變的是 KC→MBON 突觸的強弱（見 [[e-mbon]]）。
- **CS+／CS−**：訓練時配了電擊、糖或 DAN 活化的氣味（CS+），與沒配的對照氣味（CS−）。
- **PI（表現指數）**：行為分數。一群果蠅在兩種氣味間選擇，換算成 −1 到 +1 的一個數，0＝沒有偏好（見 [[c-performance-index]]）。
- **驅動品系**：讓外加基因只在選定神經元表現的果蠅品系；split-GAL4 把 GAL4 拆成兩半，兩半都在的細胞才有作用（[[e-split-gal4]]）。GAL4 與 LexA 是兩套互不干擾的開關。
- **工具**：CsChrimson 照紅光讓神經元放電（[[e-cschrimson]]）；shibire^ts1 升溫時暫時關掉神經元的輸出（[[e-shibire-ts]]）；TnT（破傷風毒素輕鏈）讓神經元無法釋放傳遞物質，從發育期起一直作用；RNAi 降低指定基因的表現量。
- **電壓成像、放電率**：電壓成像（voltage imaging）用會隨膜電壓變亮變暗的螢光蛋白（Huang 2024 用 pAce）、每秒拍 1,000 張，看得到每一次放電；放電率＝每秒放電幾次。鈣成像（[[e-gcamp]]）看的是細胞內鈣，反應較慢，放電減少時不易看出。
- **偏差（bias）**：Huang 2024 的讀數，(CS+ 引起的放電改變 − CS− 引起的放電改變) 減去訓練前的同一值，單位每秒放電次數。
- **舊名與新名**：Aso 2014a（[[s-aso-2014-mb-architecture]]）以前，蕈狀體的細胞型多用 Tanaka 2008 的舊名（MB-MP1、MB-V2α 等），同一顆細胞在不同論文裡名字不同；Aso 2014a 改以所在區室命名，並在表 1 給出新舊名對照。
- **一氧化氮（NO）、TPM、TH 突變**：Aso 2019 發現部分 DAN 除了多巴胺還放出 NO（由 NOS 酵素合成），作用與多巴胺可以相反；TPM 是 RNA 定序的表現量單位；TH 突變背景＝不能合成多巴胺的果蠅，用來看 DAN 在沒有多巴胺時還能寫入什麼。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值；「該頁」指表格同一列的來源頁。

## 是什麼

**PPL1-α3 是 PPL1 群（多傳遞懲罰）中的一型多巴胺神經元（DAN），把多巴胺送進蕈狀體 α 葉的 α3 區室。** 同一格讀取 KC 訊號的輸出神經元是 [[e-mbon-alpha3]]。名稱來自 Aso 2014a 表 1（每半腦 1 顆；表 1 沒給舊名，文獻欄寫 Mao，印作「Mao 2008」）。Mao 2009 描述的「α 葉尖端」型 PPL1，本庫依位置對到這一型（※ 推論，見「已知的問題」）。在本庫它是「學得慢、記得久」的代表：Aso 2016 單獨活化它，一次訓練幾乎學不到，間隔訓練十次後四天仍記得；Huang 2024 則看到它在訓練中途開始對 CS+ 放電，並主張這是長期記憶寫進 α3 的閘門。區室見 [[c-mb-compartment]]。

## 版本與規模（標記它的品系）

| 品系 | 來源 | 說明 |
|---|---|---|
| **MB630B**（split-GAL4；VT026773-p65ADZp／R72B05-ZpGAL4DBD） | Aso 2016 自述新做 | 只標這一型；沒有放電資料 |
| MB065B | Aso 2014a 表 1；Huang 2024 延伸圖 13 | 表 1 列為這一型的品系；Huang 用它驅動 jGCaMP7b 做這一型的鈣成像 |
| MB060B | Aso 2014a 表 1、圖 11F | 表 1 也列為這一型的品系，但圖 11F 圖說顯示它在四型 PPL1 表現——「表 1 列的品系」不等於「只標這一型」 |
| TH-GAL4 | Mao 2009 | 單細胞選殖與鈣成像都用它（見 [[e-th-gal4]]） |
| TH-LexA | Huang 2024 圖 4i–j | 範圍廣的 DAN 品系，用來表現電壓指示劑（見 [[e-th-gal4]]） |
| MB308B | Felsenberg 2017 延伸圖 3e、6h | 正文寫「PPL1-α3」，延伸圖 3e 圖說寫「PPL1-α3 與 PPL1-α′3」；延伸圖 6h 說它標 PPL1-α′3、**在 α3 只有弱表現** |
| MB504B、MB099C | Felsenberg 2017 延伸圖 6c；Hige 2015 | 涵蓋它在內的多型品系。MB099C 是否含它兩篇說法不同（見 [[e-mb099c]]、[[syn-contradictions]] 1.4）；Huang 2024 圖 1b 的 MB504B 只點名另外三型（見 [[e-mb504b]]） |

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-mao-2009-dopaminergic-neuron-types]] | TH-GAL4 的 flip-out 單細胞選殖，「α 葉尖端」型（該篇未給舊名）；TH-GAL4 > G-CaMP 在 α 尖端成像 | 11 個樣本；兩側支配 α 尖端、不進緊鄰的 α′ 尖端（圖 5B2）。鈣反應：電擊（0.01 mA）約 48%、MCH 約 13%（四段中對氣味最弱）；一分鐘配對後 10 分鐘對 MCH 的反應（後測／前測）：未處理 161%、順向 68%、逆向 16%、只氣味 53%、只電擊 122%，只有「未處理 vs 逆向」標顯著（皆 ※ 從圖判讀）。ROI 是 TH-GAL4 的群體訊號，屬於這一型是依解剖推定 |
| [[s-aso-2014-mb-architecture]] | 命名與形態的原始出處（表 1、圖 16K） | 每半腦 1 顆；表 1 品系 MB065B、MB060B；沒有舊名 |
| [[s-aso-2016-dan-cell-type-rules]] | MB630B 驅動 CsChrimson，以紅光代替電擊；單次訓練 vs 每 15 分鐘一次、共 10 次的間隔訓練（圖 2C） | 即時記憶不顯著，間隔訓練後 1 日與 4 日記憶顯著；中位數約 0.12、0.28、0.2（※ 從圖判讀，嫌惡已改號）。與 MB320C（PPL1-γ1pedc）的即時最強、4 日消失恰好交叉，作者據此說記憶能撐多久是區室的性質 |
| [[s-felsenberg-2017-re-evaluation]] | MB308B 驅動 shi^ts1，在糖獎賞記憶再聞 CS+ 時阻斷 | 消退不受影響（延伸圖 3e）；正文推測 CS+ 會優先活化 MB-MP1、「或許還有 MB-MV1 與 PPL1-α3」，但該篇的成像沒有指認型別，這個推測沒有資料支持 |
| [[s-aso-2019-nitric-oxide-cotransmitter]] | TH 突變（不能合成多巴胺）背景下以光活化（圖 2）；在它裡面異位表現 NOS（圖 4D、4E）；10×1 分鐘間隔訓練測長期記憶的時間歷程（圖 9A） | 幾乎沒有內生 NOS（NOS1 約 2 TPM）。TH 突變下**什麼都學不到**；異位表現 NOS 後，3×1 分鐘訓練就造出正價性記憶（約 +0.18）。正常果蠅 10 次間隔訓練的記憶，0 與 1 小時測不到（約 −0.03）、3 小時才顯著（約 −0.14），維持到 96 小時（約 −0.18）（皆 ※ 從圖判讀） |
| [[s-huang-2024-dopamine-memory-dynamics]] | 頭固定、腳踩小球的活果蠅上以電壓成像量單次放電；RNAi 降低它的 GABA-A 受體 RDL 與麩胺酸門控氯通道 GluCl-α；阻斷上游 MBON-γ1pedc>α/β 後量它；模型中的 Dα3 | 自發約 14 次／s；單下電擊（20 V、0.2 s）約 15 → 27；吃糖約 18 → 11；10 秒內 5 下電擊 +11、ACV −4、兩者同時 +6，OCT +4、OCT 加電擊 +14（16 隻，與分別給的相加無顯著差）（皆 ※ 從圖判讀）。6 回合訓練後，它對吸引氣味 CS+ 的反應由下降轉為上升（Mid、5 分鐘時偏差顯著），1 小時回到下降。RNAi 後對五種氣味的雙向編碼被破壞；以 TnT 阻斷 MBON-γ1pedc>α/β 後，訓練不再讓它對 CS+ 上升 |
| [[s-takemura-2017-alpha-lobe-connectome]] | 電顯重建 2 顆（每腦，一同側一對側）；MB630B、MB065B、MB504B 驅動 CsChrimson | 每顆鋪滿 α3，對 706／786 顆 KC 有突觸；收到的 KC 突觸多於送出（2,822＋2,215 對 1,336＋1,646）；緻密核心小泡直徑約 108 nm，α 葉 DAN 中最大；測試時活化使 1 天嫌惡記憶表現變弱（N＝12）；未訓練果蠅偏好活化它的光象限 |

數值見各來源頁與 [[numbers]]。

## 已知的問題

- **「學得慢、記得久」是兩種量法拼起來的。** Aso 2016 是光活化它、量行為（記到 4 天）；Huang 2024 是用真電擊、量它與 MBON-α3 的放電（24 小時）。兩篇沒有共用協定，Aso 的 MB630B 也沒有放電資料，所以「α3 學得慢」可能部分來自光活化強度（見 [[s-aso-2016-dan-cell-type-rules]] 主張二）。
- **Huang 2024 的「長期」不是蛋白質合成依賴的長期記憶。** 該篇的長期指 3 到 24 小時的放電改變，行為只測到 3 小時；Aso 2016 的 4 日記憶才接近文獻中的長期記憶定義（見 [[c-memory-consolidation]]）。
- **鈣成像看不到它的放電下降。** Huang 2024 延伸圖 13：同一型細胞，吸引氣味讓放電明顯下降，jGCaMP7b 的訊號幾乎不變；OCT 加電擊時鈣訊號又因飽和而小於相加。用鈣成像得到的「它對吸引氣味沒反應」不能讀成「沒有下降」。
- **它對氣味的「先天」反應大半來自 MBON 的抑制。** 阻斷 MBON-γ1pedc>α/β 後，它在訓練**前**對吸引氣味的下降就不見了（Huang 2024 圖 4i；只帶 TH-LexA 的對照組在圖 4j 仍有下降）；RNAi 降低抑制性受體也破壞雙向編碼。※ 推論（該來源頁 3.5 節）：這和 Huang 自己「DAN 的氣味反應不只繼承自 MBON」的說法有張力。
- **Felsenberg 2017 的阻斷品系不一定標得到它。** MB308B 依該篇延伸圖 6h 主要標 PPL1-α′3、在 α3 只有弱表現，所以「阻斷 PPL1-α3 不影響消退」的結論要打折。
- **名稱對應是推論。** Mao 2009 稱它「α 葉尖端」型、沒有給舊名；本庫依位置、Huang 2024 的五型名單與 Aso 2014a 表 1 的文獻欄（引 Mao）對到 PPL1-α3。Mao 2009 的單次配對後也沒有看到 Huang 2024 那種對 CS+「由降轉升」。
- **懲罰是否把它與 γ1pedc、γ2α′1 活化到相近程度，來源說法不一。** Aso 2019 圖 9C 的概念模型引 Mao 2009 的鈣成像，假設懲罰把三型活化到相近程度；Huang 2024 的電壓成像中三型的電擊反應幅度不同（見 [[syn-contradictions]]）。
- **它沒有能單獨寫入記憶的第二種傳遞物。** Aso 2019：沒有多巴胺時它什麼都寫不進去，與會反轉的 γ1pedc、不反轉的 γ2α′1 都不同；「學得慢」能不能歸因於缺少 NO，該篇沒有直接檢驗。
- **MB099C 的組成未定。** 若 Hige 2015 的「四型（含 α3）」對，Aso 2016 圖 2C 中 MB099C 的 4 日記憶可能部分來自它（[[syn-contradictions]] 1.4）。

## 相關

- 同群其他型：[[e-ppl1-gamma1pedc]]、[[e-ppl1-gamma2alpha1]]、[[e-ppl1-alpha2alpha2]]；細胞群：[[e-dopaminergic-neuron]]
- 同格輸出：[[e-mbon-alpha3]]；上游回饋：[[e-mbon-gamma1pedc]]；同模型的 MBON：[[e-mbon-alpha2sc]]
- 品系：[[e-split-gal4]]、[[e-mb099c]]、[[e-mb504b]]、[[e-th-gal4]]；工具：[[e-cschrimson]]、[[e-shibire-ts]]、[[e-gcamp]]
- 概念：[[c-mb-compartment]]、[[c-spaced-training]]、[[c-memory-consolidation]]、[[c-memory-extinction]]、[[c-us-substitution]]
- 下游：[[s-aso-2023-upwind-neurons]]（α3 格輸出 MBON-α3 興奮迎風神經元 UpWiN，是 α3 長期改變走向行為的一條路；該篇沒有量 PPL1-α3）
- 主題：[[t-mbon-dan-feedback]]、[[t-memory-updating]]、[[t-mbon-to-action]]；矛盾：[[syn-contradictions]]
- 來源：[[s-mao-2009-dopaminergic-neuron-types]]、[[s-aso-2014-mb-architecture]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-felsenberg-2017-re-evaluation]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-takemura-2017-alpha-lobe-connectome]]
