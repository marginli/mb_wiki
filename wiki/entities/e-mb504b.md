---
title: MB504B 驅動品系（MB504B split-GAL4）
created: 2026-10-25
updated: 2026-12-19
tags: [entity, active, cross-domain]
confidence: medium
---

# MB504B 驅動品系（MB504B split-GAL4）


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

**MB504B 是一個 split-GAL4 驅動品系，讓外加基因只在 PPL1 群（傳遞懲罰的那群多巴胺神經元，DAN）中的幾型表現。** split-GAL4 把開啟基因的 GAL4 拆成兩半，各由一段調控序列控制，兩半都在的細胞才有作用（見 [[e-split-gal4]]）。依 Handler 2019 的基因型表，MB504B 的兩半是 52H03-p65.AD 與 TH-Gal4.DBD（TH 是合成多巴胺所需酵素的調控序列），與原始發表 [[s-vogt-2014-shared-visual-olfactory-circuits]] 給的 R52H03-p65ADZp（attP40）＋TH-ZpGAL4DBD（attP2）完全一致。本庫十篇用它（下面的用法表共十列）：**九篇用來操作它**——八篇阻斷或抑制（shibire^ts1^、GtACR1 或 NPFR-RNAi）、三篇活化（CsChrimson、ChR2-XXL 或 dTrpA1），其中 [[s-charonitakis-2026-dishabituation-circuit]] 與 [[s-feng-2021-npf-inhibits-dan-ltm]] 兩者都做——另一篇用來表現電壓指示劑。

## 版本與規模（它標到誰）

| 來源 | 怎麼描述 |
|---|---|
| **Vogt 2014（原始發表）** | 正文：「MB504B is a Split GAL4 line we generated to specifically label **four** individual dopamine neurons in the PPL1 cluster: MB-MP1, MB-MV1, MB-V1, and the neuron that projects to the tip of the α lobe」。方法節給出構築：R52H03-p65ADZp（attP40）＋TH-ZpGAL4DBD（attP2） |
| Handler 2019 | 「支配蕈狀體六個區室的一部分 PPL 神經元」（text.txt 第 196–197 行）；沒列是哪六個 |
| Felsenberg 2017 | 延伸圖 6c：四型 PPL1——PPL1-γ1pedc（MB-MP1）、PPL1-γ2α′1（MB-MV1）、PPL1-α′2α2（MB-V1）、PPL1-α3 |
| Felsenberg 2018 | 「獲得嫌惡記憶所必需」的 PPL1 群；沒列型別 |
| Huang 2024 | 圖 1b：pAce 在 PPL1-γ1pedc、-γ2α′1、-α′2α2 表現的螢光影像（品系 MB504B-GAL4）。只點名這三型，**沒有說它標不標 PPL1-α3** |
| [[s-charonitakis-2026-dishabituation-circuit]] | 「表現於 PPL1-γ1pedc、γ2α′1、α2α′2、α3」四型（方法節）；該篇另用四條單型品系把這四型逐一拆開 |

**只標一型的對照品系。** 同一帶的 PPL1 另有一條只標 PPL1-α′2α2 的 [[e-mb058b]]，庫內四篇用它做過單型操作；本頁的 MB504B 則含多型，兩者常在同一張圖裡並列。

**舊名對照的出處。** Felsenberg 2017 在型名旁附的舊名（MB-MP1、MB-MV1、MB-V1）與 [[s-aso-2014-mb-architecture]] 表 1 一致：MB-MP1 ＝ PPL1-γ1pedc、MB-MV1 ＝ PPL1-γ2α′1、MB-V1 ＝ PPL1-α′2α2（三者都引 Tanaka 2008）。該表另列出每一型 PPL1 的專屬 split-GAL4（γ1pedc：MB438B；γ2α′1：MB296B、MB439B；α′2α2：MB058B；α′3：MB304B；α3：MB065B、MB060B），**但沒有 MB504B**（全文搜過品系名，Aso 2014a 一次都沒提到它）。

**MB504B 標到哪幾型，有兩份獨立依據。最早的是 [[s-vogt-2014-shared-visual-olfactory-circuits]]——本品系的原始發表——正文點名的四顆**（舊名 MB-MP1、MB-MV1、MB-V1，以及投射到 α 葉尖端者）；其次是 Felsenberg 2017 延伸圖 6c 以新名列出的同四型。兩者一致。Huang 2024 只點名其中三型，但沒有說它不標第四型，不構成反證。

> **更正紀錄（2026-11-21）。** 本段原寫「所以 MB504B 標到哪幾型，仍只能靠 Felsenberg 2017 的延伸圖 6c」。收錄 Vogt 2014 後發現它是本品系的原始發表、比 Felsenberg 2017 更早也更直接，該句不成立，已改寫。見 [[syn-changelog]]「本庫更正過自己的地方」丙類。

※ 推論：Vogt 2014 的第四顆寫的是「投射到 α 葉尖端的那一顆」，沒有用新名；對應到 PPL1-α3 是依 [[s-aso-2014-mb-architecture]] 表 1 的投射描述推得。**兩份依據都只是文字陳述，沒有逐顆計數或逐型確認的影像資料。**

※ 推論：Felsenberg 2017 的四型，名稱裡的區室恰好是 γ1pedc、γ2、α′1、α′2、α2、α3 六個，可能就是 Handler 說的「六個區室」；但兩篇都沒有這樣對照，而且 γ1pedc 算一格還是兩格（γ1 與 pedc），來源之間也不一致（見 [[s-aso-2016-dan-cell-type-rules]] 對區室計數的討論）。

## 庫內誰用了它

| 來源 | 接上什麼 | 用來做什麼 |
|---|---|---|
| [[s-vogt-2014-shared-visual-olfactory-circuits]] | shi<sup>ts1</sup>（[[e-shibire-ts]]）；dTrpA1（[[e-dtrpa1]]） | 阻斷：嫌惡**顏色**記憶由 −0.14 升到 −0.03（殘存約 21%），欲求顏色記憶不受影響（圖 3F、3D；⚠️ 該圖說把 E、F 兩格的品系寫反，見該來源頁）。熱活化取代電擊：足以造出嫌惡顏色記憶（LI ≈ −0.085，圖 4C）。天生電擊迴避正常（表 1：−0.382 對 −0.385／−0.429），所以這一組不受感覺缺陷干擾 |
| [[s-handler-2019-dopamine-receptor-timing]] | CsChrimson | 行為：以光活化 PPL，與氣味依不同時間差配對，量果蠅之後追氣味的變化 |
| [[s-felsenberg-2017-re-evaluation]] | shi^ts1 | 糖獎賞記憶再聞 CS+ 時阻斷：消退被部分擋住（PI 約 0.13，見該來源頁 3.1 節）；再聞 CS− 時阻斷：記憶喪失 |
| [[s-felsenberg-2018-memory-extinction]] | Shi^ts1 | 嫌惡記憶再暴露期間阻斷：消退照常（圖 1D） |
| [[s-huang-2024-dopamine-memory-dynamics]] | pAce（電壓指示劑） | 電壓成像量 PPL1 各型的單次放電；三型在影像中分得開，是因為它們支配不同區室（圖 1b）。各型實際用哪個品系量，在延伸表 1，未印出（？待查） |
| [[s-jovanoski-2023-reward-seeking-despite-punishment]] | GtACR1（綠光連續抑制） | **測驗期間**抑制 PPL1，量天真的電擊迴避（沒有訓練、沒有氣味）：偏好指數由約 −0.41 升到約 −0.26（n ＝ 16，※ 從圖 3e 判讀）。⚠️ **與 [[s-vogt-2014-shared-visual-olfactory-circuits]] 牴觸**：該篇以 shibire^ts1^ 阻斷同一條品系時，天生電擊迴避完全正常（表 1：−0.382 對 −0.385／−0.429），見 [[syn-contradictions]] 1.20 |
| [[s-wang-2023-forgotten-memory-retrieval]] | shi^ts^ | 在 90 V 訓練時加訓練後 3 小時阻斷這四型 PPL1，八天後叫不回「忘掉的記憶」（p ＝ 0.0468，補充圖 2b）；同一組實驗阻斷 PAM 群（[[e-r58e02]]）則無影響。該篇另以單型品系 MB630B 指認出其中的 PPL1-α3（見 [[e-ppl1-alpha3]]） |
| [[s-ullah-2025-contradictory-memory]] | shi^ts^ | 牴觸訓練（P + R）後阻斷這四型 PPL1 **2 小時**：未餵 CHX 時只有輕微下降（n ＝ 6、5、6；P ＝ 0.590、0.207），**餵了 CHX 就整個消失**（P ＝ 0.032、0.038）。作者的解讀是「原本屬於冷休克敏感的那筆記憶，現在變成蛋白質合成依賴的」。不在這四型之內的 PPL1-α′3（MB304B）沒有影響（圖 S6I）。⚠️ 這一格的對照命名與同圖其他各格不同（寫成 `MB504B-Gal4` 與 `UAS-shi^ts^`，而同圖 A–C 寫 `shi^ts^/2u` 與 `2u/MB320C`） |
| [[s-charonitakis-2026-dishabituation-circuit]] | shibire^ts1^、ChR2-XXL | 沉默 PPL1 四型 → 只擋掉**電擊**（跨模態）的去習慣化，酵母味的不受影響（圖 5J，同一批果蠅的 UN／IN 對照）；活化 → 部分恢復躲避。把習慣化刺激換成酵母味、去習慣化換成 OCT 之後 PPL1 **兩種都壞**，所以它跟的是價性（嫌惡）而不是模態（圖 6） |
| [[s-feng-2021-npf-inhibits-dan-ltm]] | shi^ts^、dTrpA1、NPFR-RNAi（± tub-Gal80^ts^） | 10xS（間隔 10 min）鞏固期 32 °C 阻斷四型 PPL1 提高 1 天 LTM（PI 約 12→17，`*`，n=20–22）、活化則損害 LTM（約 14–15→7，`*`，n=12–13），不影響 10xM；敲低四型 NPFR 損害 LTM（約 19→8，`*`），可被鞏固期 `shi^ts` 阻斷完全救回（圖 2M，`**`） |

數值見各來源頁與 [[numbers]]。

## 已知的問題

- **Huang 2024 只點名三型，不是說它只標三型。** 圖 1b 列出 γ1pedc、γ2α′1、α′2α2；α3 有沒有被標，該圖說沒有交代，不能拿來反駁四型的描述——**現在另有 [[s-vogt-2014-shared-visual-olfactory-circuits]] 的原始描述支持四型**，所以「四型」這一側有兩份獨立來源，而三型那一側沒有任何否定的陳述。
- **一個品系＝四型 DAN 一起動。** 讀到「阻斷 MB504B」時要記得是四型 PPL1 同時被關；Felsenberg 2017 逐一阻斷單一型時，消退都不受影響。
- **γ1 可能還有第二型 DAN。** [[s-aso-2014-mb-architecture]] 表 1 列出一型稀疏支配 γ1 的 PPL1-γ1，它做不出 split-GAL4、只在 TH-GAL4 的隨機標記中看得到。MB504B 標不標它，沒有來源說過：？待查。
- **PPL 與 PPL1 是不是同一群。** Handler 寫 PPL、Felsenberg 兩篇寫 PPL1，但三篇用的是同一個品系名，這讓「指同一群」的說法有了品系上的依據；見 [[syn-contradictions]] 4.4（部分解決）。Felsenberg 2017 延伸圖 6b 另列支配蕈狀體的 PPL1 共六型（多了 PPL1-γ1 與 PPL1-α′3），MB504B 沒標這兩型。
- **兩個記憶方向、兩種結果。** 同一個品系，阻斷時對獎賞記憶的消退有影響（Felsenberg 2017），對嫌惡記憶的消退沒有影響（Felsenberg 2018）。這是不同實驗的不同結論，不是矛盾；兩篇的記憶種類、訓練與時間點都不同。
- **Felsenberg 2018 的 PPL1 實驗缺允許溫度對照**（該來源頁 3.1 第 4 點）。

## 相關

- 品系：[[e-split-gal4]]、[[e-r58e02]]、[[e-mb099c]]
- 細胞：[[e-dopaminergic-neuron]]、[[e-ppl1-gamma1pedc]]、[[e-ppl1-gamma2alpha1]]、[[e-ppl1-alpha2alpha2]]、[[e-ppl1-alpha3]]
- 工具：[[e-shibire-ts]]、[[e-cschrimson]]、[[e-dtrpa1]]
- 概念與主題：[[c-memory-extinction]]、[[c-us-substitution]]、[[t-memory-updating]]、[[t-timing-rules]]、[[t-visual-learning-circuits]]；矛盾：[[syn-contradictions]]
- 來源：[[s-vogt-2014-shared-visual-olfactory-circuits]]（原始發表）、[[s-handler-2019-dopamine-receptor-timing]]、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-aso-2014-mb-architecture]]、[[s-jovanoski-2023-reward-seeking-despite-punishment]]、[[s-wang-2023-forgotten-memory-retrieval]]

