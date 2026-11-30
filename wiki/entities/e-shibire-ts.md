---
title: 溫度敏感型阻斷工具（shibire^ts1）
created: 2026-10-25
updated: 2026-11-30
tags: [entity, active, mb-memory-dynamics]
confidence: high
---

# 溫度敏感型阻斷工具（shibire^ts1）


**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body）**：果蠅腦中把氣味和好壞經驗連起來的構造。代表氣味的 Kenyon 細胞（KC）把軸突成束排成幾條「葉」（α、α′、β、β′、γ），每條葉沿長度切成一格一格的「區室」（例如 γ1pedc、γ2、α1）；細胞以所在區室命名。見 [[e-mushroom-body]]、[[c-mb-compartment]]。
- **DAN、PAM、PPL1**：多巴胺神經元（dopaminergic neuron）送出代表懲罰或獎賞的多巴胺；PAM 群多傳遞獎賞，PPL1 群（Handler 2019 寫作 PPL）多傳遞懲罰。
- **MBON**：蕈狀體輸出神經元，接收 KC 的訊號、推動果蠅靠近或走開；學習改變的是 KC→MBON 突觸的強弱。
- **CS+／CS−、順向／逆向**：訓練時配了糖、電擊或 DAN 活化的氣味（CS+），與沒配的對照氣味（CS−）。順向配對＝氣味先、多巴胺後；逆向配對＝多巴胺先、氣味後。
- **PI（表現指數）、LI（學習指數）**：行為分數。一群果蠅在兩種氣味間選擇，換算成一個數；多數篇落在 −1 到 +1（Hige 2015 的刻度不同），0＝沒有偏好，正負號的意思各篇不同（見 [[c-performance-index]]）。
- **消退、再鞏固**：學會後再聞 CS+ 卻沒有糖或電擊，學到的反應減弱，叫消退（[[c-memory-extinction]]）；記憶被叫出來後暫時變得不穩定、再重新存好，叫再鞏固（[[c-memory-consolidation]]）。
- **驅動品系**：讓外加基因只在選定神經元表現的果蠅品系。GAL4 與 LexA 是兩套互不干擾的開關；split-GAL4 把 GAL4 拆成兩半（AD 與 DBD），兩半都在的細胞才有作用（[[e-split-gal4]]）。基因型寫「X/+」表示只帶一個品系的對照組。
- **活化與阻斷工具**：CsChrimson 照紅光讓神經元放電（[[e-cschrimson]]）；P2X2 遇到 ATP 讓神經元放電（[[e-p2x2]]）；shibire^ts1（shi）升溫時暫時關掉神經元的輸出（[[e-shibire-ts]]），全程維持低溫的「允許溫度對照」用來排除品系本身的效果。
- **讀數與製備**：ΔF/F0＝螢光相對刺激前基線的變化比例（0.5＝亮了 50%），以遇鈣變亮的 GCaMP 量神經元活動（[[e-gcamp]]）；離體＝把腦取出泡在養液裡做實驗（[[c-ex-vivo-explant]]），活體＝活果蠅固定後打開頭殼看。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值；「text.txt 第 N 行」＝本庫保存的論文全文文字檔的行號；「該頁」指表格同一列的來源頁。

## 是什麼

一個溫度敏感的突變基因，論文寫作 shibire<sup>ts1</sup>、Shi^ts1 或 shi。用驅動品系（見 [[e-split-gal4]]）讓它只在選定的神經元表現，把果蠅移到高溫，這些神經元就**送不出訊號**；降回低溫又恢復。依 Felsenberg 2017／2018 的說明，高於 29 °C 時它擋住細胞膜回收、因而擋住突觸小泡釋放，低於 25 °C 時恢復；Ichinose 2015 稱它為「溫度敏感的顯性負向 dynamin」（dynamin 是一種蛋白，本庫只用到它的效果）。好處是可以只在某一段時間（訓練、訓練後、再聞氣味、測驗）關掉某群神經元。它回答的是「這個過程少了這群神經元行不行」（必要性），和光遺傳活化（見 [[e-cschrimson]]）回答的「足不足以」相反。

## 版本與規模（溫度與時段）

| 來源 | 限制溫度（阻斷） | 允許溫度（正常） | 典型阻斷時段 |
|---|---|---|---|
| Ichinose 2015 | 32 °C | 24 °C | 只在訓練；訓練後立刻 1 h；訓練後 22 h 起 1 h；只在測驗 |
| Felsenberg 2017 | 正文與各圖 32 °C；Methods 寫 33 °C（⚠️ 單篇不一致） | 23 °C | 再聞氣味前 30 min 起至結束；或再聞後立即／90 min 才升溫 |
| Felsenberg 2018 | 30–33 °C | 23 °C | 再暴露期間（協定圖顯示約 40–45 min）；或只在測驗 |
| Aso 2014b | 依作業而異（用語表寫本篇 31–34 °C）：2 h 氣味記憶 32 °C；顏色記憶 33 °C；長期記憶測驗 32 °C；酒精記憶方法寫 31 °C、圖 11 寫 33 °C（⚠️ 單篇自身不一致） | 18–25 °C（長期記憶訓練 25 °C、保存 18 °C；初篩飼養 25 °C、複篩 18 °C） | 2 h 記憶：訓練前 30 min 起到測驗結束全程；長期記憶：**只在測驗前 30 min 起**；酒精記憶：訓練與測驗時，中間 24 h 維持允許溫度 |
| Burke 2012 | 31 °C | 23 °C | 訓練前 30 min 預熱，訓練與 3 min 記憶測驗全程維持；**3 h 記憶那一組，訓練到測驗之間的保存溫度正文與方法都沒寫（？待查）** |
| Pribbenow 2022 | 32 °C | 約 23 °C（室溫） | 訓練前 30 min 起到訓練結束；之後立即回室溫，30 min 後測驗 |
| Aso 2023 | 32 °C | 25 °C | 只在測驗時（1 天獎賞記憶）。**溫度只標在圖 7C 上，正文與方法都沒有寫** |
| Yamada 2023 | 32 °C | — | **做不成**：想只在二階制約期間關掉 SMP108，但限制溫度下連對照基因型都迅速把一階記憶消退掉（正文寫 data not shown），只好改用從發育期就作用的 TNT |
| Vogt 2014 | **同一篇兩套**：圖 2B/C 標 33 °C，圖 8A/B 標 31 °C（方法節並列寫成「31/33 °C」，未說明哪個實驗用哪一組，⚠️） | 同樣兩套：圖 2 為 25 °C、圖 8 為 26 °C（方法寫「25/26 °C」） | 全程（訓練＋測驗）；或只在訓練；或只在測驗。測驗在訓練後 30–40 min，重新放入場地後 60 s 開始 |

## 庫內誰用了它

| 來源 | 關掉哪些神經元（品系） | 得到什麼 |
|---|---|---|
| [[s-ichinose-2015-reward-recurrent-circuit]] | PAM-α1（MB299B）、MBON-α1（MB310C、MB323B）、α/β KC（c739、MB008B） | 訓練時或訓練後 1 h 內關掉三者任一，24 小時記憶受損，22 h 後才關則不受損；提取需要 MBON-α1、不需要 PAM-α1（見 [[c-memory-consolidation]]） |
| [[s-felsenberg-2017-re-evaluation]] | PPL1（TH-GAL4、MB504B）、PAM（R58E02）、PPL1-γ2α′1（MB296B、R73F07）、V2 群 MBON（MB052B）、MBON-γ2α′1（MB077C）等 | 獎賞記憶的消退需要 PPL1 與 V2；再鞏固需要 MBON-γ2α′1、PPL1-γ2α′1，以及再聞之後的 PAM（見 [[c-memory-extinction]]） |
| [[s-felsenberg-2018-memory-extinction]] | PAM（R58E02）、PPL1（MB504B）、M4β′／M6（VT1211） | 嫌惡記憶的消退需要 PAM、不需要 PPL1；關掉 M4β′／M6 讓消退變弱 |
| [[s-aso-2014-mbon-valence]] | 23 條 MBON 品系初篩（強效應子 pJFRC100-20XUAS-TTS-Shibire-ts1-p10），陽性者以弱效應子 UAS-Shi x1 複篩；另阻斷 PPL1-γ1pedc（MB438B） | 2 h 嫌惡氣味記憶初篩 9 條陽性，複篩只剩 MB112C（MBON-γ1pedc>α/β），第二條品系 MB085C 確認：對照約 −0.45 到 −0.57、MB112C/Shi 約 −0.25（記憶剩一半左右，不是消失）。獎賞記憶初篩 8 條。24 h 長期記憶**只在測驗時阻斷**，需要 V2 群整群（MB052B），只標其子集的五條都不顯著。作者自陳設計「強調避免偽陽性」，所以可能漏掉一些細胞型別 |
| [[s-burke-2012-octopamine-dopamine-reward]] | 章魚胺神經元（Tdc2-GAL4）、章魚胺子集（NP7088、0665-GAL4、0891-GAL4）、PAM 多巴胺神經元（0104-GAL4）、MB-MP1（c061-GAL4;MBGAL80） | 阻斷章魚胺神經元只損害「甜而無熱量」的阿拉伯糖記憶（降約 74%），蔗糖與「阿拉伯糖＋山梨醇」都無影響；阻斷 0104 的 PAM 則連蔗糖記憶也受損（阿拉伯糖降約 98%、蔗糖降約一半）。在活化章魚胺神經元的同時阻斷 MB-MP1，人工記憶形不成 |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | KC（R13F02-GAL4）；M4/6 MBON（MB011B） | 訓練時關掉 KC：獎賞記憶完全消失（PI 由約 0.29／0.26 降到約 −0.03），嫌惡記憶只略降且不顯著（約 −0.55 對 −0.65／−0.68）；**但 23 °C 對照也看得到同樣幅度的下降**。訓練時關掉 M4/6：獎賞記憶不受影響，作者據此推論可塑性在 KC→MBON 突觸本身 |
| [[s-aso-2023-upwind-neurons]] | UpWiN（SS33917，含 AD、DBD 兩半各自的對照） | 只在測驗時升溫，1 天獎賞記憶的 PI 約 0.12，三組對照約 0.32–0.43；允許溫度下四組無差異（約 0.23–0.35）。**作者無法用這組實驗檢驗迎風移動，因為對照組在限制溫度下根本不迎風**（資料未示） |
| [[s-vogt-2014-shared-visual-olfactory-circuits]] | 胺類：TDC2、TH、DDC；DAN：R58E02（PAM）、MB504B（PPL1 四型）；KC：201y、MB247、17D、c305a、MB010B、MB009B、MB008B、MB186B | **顏色**記憶的必要性地圖：獎賞走 PAM、懲罰走 PPL1，兩者都只在訓練時必要；KC 的 γ 葉兩種顏色記憶都必要，α′/β′ 完全不必要，α/β 剩約 55%（n.s.）。**MB247-GAL80 把 201y 的損害完全救回**（圖 5A），是庫內少見的「可以失敗而沒有失敗」的對照 |
| [[s-yamada-2023-second-order-conditioning]] | 想關掉 SMP108（SS67221），**但做不成** | 32 °C 下連對照基因型的果蠅都迅速消退掉一階記憶、無法完成二階制約（正文寫 data not shown）。這是本庫第一次記錄到 shibire^ts 的限制溫度本身干擾了行為協定；該篇因此只能用從發育期就作用的 TNT |
| [[s-frances-2026-sugar-sensor-ltm]] | 腦內 Gr43a 果糖感測神經元（brain Gr43a^GAL4^、Gr43a-GAL4）；dFB 神經元（70H05-GAL4 等四條品系）；FB.5/6（SS01491） | 33 °C。Gr43a 阻斷 0–3 h 毀掉 24 h 嫌惡記憶、3–6 h 與 6–9 h 無影響；**同一段時間若不給食物則記憶正常**，顯示關鍵是「開始進食時感測器能不能工作」。阻斷 dFB 3 h 反而**促進** 2× 間隔訓練的記憶（全庫少見的增益效果） |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | PAM 群（R58E02-GAL4）、PAM-α1（MB299B、MB043B）、DPM（c316-GAL4、VT064246-GAL4）、MBON-α1（MB310C）；睡眠實驗另有 PAM-α1 與 DPM 的雙重阻斷 | 32 °C、2.5 小時，一律在訓練後。傷 24 h 記憶的是：DPM（兩條品系）、PAM-α1（MB299B）、MBON-α1。不傷的是：PAM 群（R58E02）、PAM-α1（MB043B）。睡眠上，**MB299B 阻斷幾乎無影響而 MB043B 阻斷強烈片段化**，與記憶結果正好相反（見該來源頁的對照表） |
| [[s-wang-2023-forgotten-memory-retrieval]] | KCγ（R16A06）、KCα′β′（VT30604）、KCαβ（VT49246）、PPL1-α3（MB630B、MB060B）、MBON-α3（G0239、MB082C）、MBON-γ1pedc>α/β（MB112C）、PPL1 群（MB504B）、PAM 群（R58E02）、六條 MBON split-GAL4 | 30 °C 升溫，四種時間窗（只在 90 V 訓練時／訓練時加訓練後 3 小時／只在提取階段／提取階段再拆成再訓練段與測驗段）。補充圖 7 做了許可溫度對照（三條品系，p ＝ 0.5026、0.7624、0.6747）。**本庫目前把同一種工具切得最細的一篇**（見 [[c-acquisition-vs-retrieval]]） |

品系見 [[e-r58e02]]、[[e-mb504b]]、[[e-th-gal4]]、[[e-c739-gal4]]。

## 已知的問題

- **只證明「必要」。** 關掉就擋住，不表示這群神經元在正常果蠅身上真的做了作者說的事（Felsenberg 2017 來源頁的限制 1）。
- **時間解析度是數十分鐘。** 升溫要提前開始，所以「再聞氣味期間需要」其實涵蓋前後一段。Felsenberg 2018 正文說阻斷限於再暴露期間，協定圖與圖 S2B 顯示約 40–45 分鐘；PAM 那組沒有「升溫但不再暴露」的對照（見該來源頁 3.1 ⚠️）。
- **關掉的是全部輸出。** Ichinose 2015 的圖題寫「MBON-α1 的回饋」，但 shi 擋的是 MBON-α1 送往所有下游的訊號；「需要的是送回 PAM-α1 那一支」是推論。
- **阻斷可能有與研究問題無關的副作用。** Felsenberg 2018 關掉 M4β′／M6 時再聞 CS−，躲避完全消失（論文只說「unexpectedly」），使「消退變弱」的解讀打折（見該來源頁 3.2）。
- **對照的設計要看齊。** 每個實驗都要 GAL4/+、UAS-shi/+ 兩組對照，以及全程允許溫度的對照；Felsenberg 2018 的 PPL1 實驗找不到允許溫度對照（該來源頁 3.1 ⚠️）。
- 阻斷是否完全，庫內各篇都沒有直接驗證：？待查。
- **限制溫度本身會改變行為，有時候大到讓實驗做不成。** [[s-yamada-2023-second-order-conditioning]] 在 32 °C 下連對照基因型的一階記憶都迅速消退，二階制約做不起來，只好改用從發育期就作用的 TNT；[[s-aso-2023-upwind-neurons]] 的對照果蠅在 32 °C 下不出現迎風移動，所以「測驗時需要 UpWiN 才會迎風」沒有被直接檢驗，只檢驗了二選一的分數。**遇到「升溫後對照組也變了」的報告，要先問這個讀數在限制溫度下還成不成立。**
- **允許溫度對照不等於同一條基線。** [[s-burke-2012-octopamine-dopamine-reward]] 圖 1b（31 °C）的三個對照落在 0.20–0.32，圖 1c（23 °C）的四根柱子落在 0.13–0.23——低溫本身就壓低了阿拉伯糖的記憶表現。這不影響圖 1c 的結論（組間無差異），但 b 與 c 不是「同樣的實驗只差溫度」。同型的問題在 [[s-pribbenow-2022-postsynaptic-plasticity]]：訓練時關掉 KC 的嫌惡記憶下降，在 23 °C 對照也看得到同樣幅度，所以那個下降不能歸給阻斷。
- **效應子的強弱會改變結論。** [[s-aso-2014-mbon-valence]] 初篩用強效應子（pJFRC100-20XUAS-TTS-Shibire-ts1-p10），9 條品系陽性；改用弱效應子 UAS-Shi x1 複篩後只剩 1 條。作者換效應子的理由是強效應子表現量太高、有些品系在允許溫度下就出現表型。**弱效應子看不到效果，可能是初篩為假陽性，也可能是阻斷不夠強，該篇沒有區分。**
- **同一篇用兩套限制溫度而未說明，會讓陰性結果不可解讀。** [[s-vogt-2014-shared-visual-olfactory-circuits]] 的陰性結果集中在用 31 °C 的圖 8（201y 與 MB009B 在訓練時阻斷無效），而陽性結果多在用 33 °C 的圖 2；方法節只並列寫成「31/33 °C」。**若 31 °C 的阻斷較不完全，那些「訓練時可有可無」的結論就有第二種解釋**：？待查。
- **同一篇裡不同作業的限制溫度可以差 3 °C。** [[s-aso-2014-mbon-valence]] 用 31–34 °C（依作業而異），其中酒精記憶的方法寫 31 °C、圖 11 寫 33 °C（⚠️ 單篇自身不一致）。阻斷的完全性隨溫度變，所以同一篇裡不同作業的「阻斷強度」不一定相同。

## 相關

- 概念：[[c-memory-extinction]]、[[c-memory-consolidation]]、[[c-us-substitution]]、[[c-performance-index]]、[[c-spaced-training]]、[[c-acquisition-vs-retrieval]]
- 工具：[[e-split-gal4]]、[[e-cschrimson]]、[[e-t-maze]]、[[e-olfactory-arena]]、[[e-color-conditioning-arena]]、[[e-tnt]]、[[e-dtrpa1]]、[[e-gal80ts]]、[[e-kir2-1]]
- 主題：[[t-memory-updating]]、[[t-mbon-dan-feedback]]、[[t-visual-learning-circuits]]
- 來源：[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-aso-2014-mbon-valence]]、[[s-burke-2012-octopamine-dopamine-reward]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-aso-2023-upwind-neurons]]、[[s-yamada-2023-second-order-conditioning]]、[[s-vogt-2014-shared-visual-olfactory-circuits]]、[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-wang-2023-forgotten-memory-retrieval]]

