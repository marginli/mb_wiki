---
title: 獎賞記憶（appetitive memory）
created: 2026-11-13
updated: 2026-12-09
tags: [concept, active, mb-learning]
confidence: medium
---

# 獎賞記憶（appetitive memory）

**果蠅把一個氣味（或顏色）和好事連起來之後，再遇到它就偏向它走，這筆記憶叫獎賞記憶，也譯作欲求記憶。** 本庫的「好事」主要是糖；也有以光活化獎賞型多巴胺神經元（PAM 群）或糖味覺神經元代替糖的人工版本。它和電擊造成的嫌惡記憶共用蕈狀體，但所需的細胞、時間進程與實驗條件都不同，不能直接互換。

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **CS+／CS−**：訓練時配糖的氣味／同樣聞但不配糖的對照氣味。
- **PAM、PPL1**：兩群多巴胺神經元（DAN）。PAM 群多半傳獎賞，PPL1 群多半傳懲罰（只是整群的傾向）。
- **MBON**：蕈狀體輸出神經元，推動果蠅靠近或走開。
- **飢餓處理**：訓練前讓果蠅禁食。果蠅要餓才學得會、也才表現得出糖記憶，所以每篇都先餓果蠅。
- **人工獎賞**：不給糖，改用光或熱活化某群神經元當獎賞（見 [[c-us-substitution]]）。
- **PI**：偏好指數，正值表示偏向 CS+（見 [[c-performance-index]]）。

## 怎麼判定

庫內最常見的作法（糖版 T 迷宮，見 [[e-t-maze]]；Ichinose 2015、Felsenberg 2017、Pribbenow 2022、Kaldun 2025）：果蠅先禁食，在管中依序聞 CS− 與 CS+，聞 CS+ 時管內有吸過蔗糖再晾乾的濾紙；之後在兩氣味間選邊，算 PI。四象限競技場（[[e-olfactory-arena]]）與迎風移動是另外兩種讀法。**各篇的禁食時數、糖的形式與測驗時間點都不同**，見陷阱 1。

## 庫內的用法

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mbon-valence]] | 逐型阻斷 MBON，測 2 小時氣味—糖、顏色—糖與氣味—酒精三種獎賞記憶 | 需要很多型（氣味配糖 8 條品系、顏色配糖 5 條、酒精 8 條）；三種都需要 M4/M6 麩胺酸 MBON。作者稱「嫌惡集中、獎賞分散」，但篩檢流程不對稱，證據中等 |
| [[s-burke-2012-octopamine-dopamine-reward]] | 以 [[e-shibire-ts]] 阻斷、[[e-dtrpa1]] 活化章魚胺神經元，對照蔗糖與「甜而無熱量」的阿拉伯糖 | 章魚胺只負責糖的甜味那一份，且在 PAM 多巴胺神經元的上游；活化章魚胺造的記憶撐不過 3 小時，活化 PAM 則在無章魚胺的突變株照樣成形 |
| [[s-perisse-2016-feedforward-inhibition-toggle]] | 禁食 **19–23 小時**；2 分鐘氣味 A 無增強 → 30 秒空氣 → 2 分鐘氣味 B ＋ 飽和 **5.8 M** 蔗糖（乾於濾紙）。以 [[e-shibire-ts]] 阻斷或 [[e-dtrpa1]] 活化 [[e-mbon-gamma1pedc]]（MVP2），在 30 分鐘／3 小時／24 小時三個時間點測記憶；另在**訓練後餵食**的果蠅身上活化 MVP2 | **阻斷 MVP2 三個時間點的糖記憶全部受損**（對照之下嫌惡記憶只有 30 分鐘受損）；⚠️ 3 小時那一格只用了 `R83A12` 一條驅動品系，正文卻寫「at every time point」。**在飽食果蠅身上活化 MVP2，被壓抑的 3 小時糖記憶回來**（約 0.16 對 0.03–0.05，※ 從圖判讀）；在飢餓果蠅身上活化則未偵測到提升（p > 0.1、p > 0.5，n ＝ 8–10，**無效力分析**）。本篇把「飢餓」從動機前提變成可量的變數：飢餓果蠅的 MVP2 對四種氣味的反應整體高出約 50–80%（※ 從圖判讀，n ＝ 20／21，皆 p < 0.05），**且沒有氣味專一性**。它與 [[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-frances-2026-sugar-sensor-ltm]] 的差別在時間窗：那兩篇處理**鞏固期**，本篇處理**提取期**（測驗前 15–30 分鐘的操作） |
| [[s-ichinose-2015-reward-recurrent-circuit]] | 一次糖訓練後，分階段阻斷 α/β KC、[[e-mbon-alpha1]]、[[e-pam-alpha1]] | 三者在訓練時與訓練後 1 小時內都必要，只影響 24 小時記憶、不影響 5 分鐘記憶；作者提出 PAM-α1→KC→MBON-α1→PAM-α1 迴圈 |
| [[s-aso-2016-dan-cell-type-rules]] | 以光活化單型 PAM（α1、β1/β2、γ5/β′2a）代替糖，比較六項學習性質 | PAM-α1 學得慢、記得穩，連學兩組氣味都記得；α1、β1/β2 的記憶一天後仍留一部分 |
| [[s-handler-2019-dopamine-receptor-timing]] | 以光活化 PAM 配蘋果醋氣味，量迎風距離 | 一次配對即可改變追氣味的程度，方向與懲罰 DAN 相反；順序對調（DAN 在前）時方向也翻過來 |
| [[s-felsenberg-2017-re-evaluation]] | 糖訓練後 3 小時再聞 CS+ 或 CS−、不給糖 | 再聞 CS+ 造成消退；再聞 CS− 使記憶進入可被冷休克破壞的再鞏固期 |
| [[s-felsenberg-2018-memory-extinction]] | 電擊記憶消退時阻斷 PAM 群（[[e-r58e02]]） | 消退需要 PAM，作者把消退記憶視為一筆**獎賞記憶**（「該來的懲罰沒來」被記成好事）；這是依 PAM 需求與 M6 變化方向所作的解讀 |
| [[s-aso-2019-nitric-oxide-cotransmitter]] | 在無多巴胺的 TH 突變果蠅活化懲罰型 PPL1-γ1pedc | 果蠅反而學會喜歡該氣味（價性反轉）；據此找到共同傳遞物一氧化氮 |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | 在 M4/6 降低乙醯膽鹼受體次單元，對照糖與電擊記憶 | 降 α5 時立即記憶就學不起來，降 α2、α1 或 Dlg 時 3 小時記憶消失；同樣處理對電擊記憶幾乎無影響 |
| [[s-yamada-2023-second-order-conditioning]] | 以糖或光活化 PAM-α1 寫一階記憶，再做二階制約 | α1 的一階記憶經 SMP353/354、SMP108 活化別格的獎賞 DAN，教出二階記憶（見 [[c-second-order-conditioning]]） |
| [[s-aso-2023-upwind-neurons]] | 在四個區室分別以光寫入獎賞記憶，並以糖訓練、[[e-tnt]] 阻斷 UpWiN | 四組 PI 都顯著，只有 α1 與 β1β2 兩組會迎風走向氣味 |
| [[s-kaldun-2025-dop1r2-memory-phases]] | 在各葉條件式剔除 Dop1R2，測糖記憶 0、2、24 小時 | 立即記憶不受影響；2 小時起 α/β、α′/β′ 剔除組下降，γ 不受影響。2 小時獎賞記憶剩 53–59%，嫌惡剩 15–21%（本庫由圖判讀計算，論文未檢定兩者差異） |
| [[s-tumkaya-2025-synthetic-memory-inception]] | 紅光活化嗅覺受體神經元當氣味，藍光活化 PAM（R58E02-LexA）當獎賞 | 全人工獎賞記憶在兩台裝置都成立：ΔPI +0.50（MOT）、+0.38（WALISAR） |
| [[s-vogt-2014-shared-visual-olfactory-circuits]] | 把 CS 換成**顏色**（不是氣味），用同樣的 2 M 蔗糖獎賞；以 [[e-shibire-ts]] 阻斷、[[e-dtrpa1]] 活化，並測 DopR 突變與救援（[[e-dumb2]]） | 欲求**顏色**記憶需要 PAM 群（殘存約 44%）、KC 的 γ 葉（MB009B 殘存約 34%）、KC 中的 DopR；熱活化 PAM 足以造出它。章魚胺／酪胺神經元（TDC2）無影響——**但本篇用的是有熱量的蔗糖**，依 [[s-burke-2012-octopamine-dopamine-reward]] 章魚胺只傳遞甜味那一份，所以這個陰性結果不能推廣到無熱量的糖 |
| [[s-frances-2026-sugar-sensor-ltm]] | 單次氣味配乾燥蔗糖的標準趨向制約（果蠅學習前後都禁食），檢驗腦內果糖感測器是否也參與：阻斷 Gr43a 神經元 1 h（STM）或 3 h（LTM），並敲低 Gr43a、Gpb5、Gpa2 或 α/β KC 的 Lgr1 | 五種操作都**只**損害 24 h 趨向長期記憶，2 h 短期記憶完好（延伸資料圖 8b–j）。作者據此主張 thyrostimulin 從果糖感測器送到蕈狀體是**嫌惡與趨向共用**的鞏固訊號。注意：趨向制約的果蠅本來就是飢餓的，所以感測器一直是開著的——**兩種作業共用的是下游，不是上游那段去抑制** |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | 單次氣味配蔗糖 2 分鐘（Krashes & Waddell 2008 協定）、24 h 後測驗；2 分鐘記憶當學習對照；果蠅先餓 30–46 h（以死亡率 10–20% 為終點） | 趨向 24 h 記憶需要訓練後 0–2.5 h 內 DPM、PAM-α1（MB299B）與 MBON-α1 的正常活動。**本篇把「飢餓」從動機條件變成機制變數**：同一組操作在飽食果蠅身上幾乎不改變睡眠，而趨向記憶本來就要求果蠅飢餓，所以本篇的睡眠效果與記憶效果共用同一個狀態前提——這也使「狀態」成為兩者相關的替代解釋 |

未列入：[[s-cohn-2015-coordinated-neuromodulation]] 與 [[s-huang-2024-dopamine-memory-dynamics]] 只拿糖當刺激，量 DAN 的反應，沒有做獎賞記憶；[[s-gervasi-2010-pka-dynamics]] 與 [[s-tomchik-2009-camp-dynamics]] 只把章魚胺當獎賞的代用品加在 KC 上（見 [[c-octopamine-reward-signal]]）。

> 參數見 [[numbers]]。

| [[s-jovanoski-2023-reward-seeking-despite-punishment]] | 單次氣味配光的趨向制約，US 是光活化 PAM 的 β′2 與 γ4 DAN（不是糖）；測驗時把記憶放進兩種競爭：CS+ 管通 90 V 電擊，或 CS− 管鋪乾燥蔗糖 | 這份「趨向記憶」強到讓飢餓果蠅放棄現成的糖（PI 約 +0.35）、也不躲 90 V 電擊；**以真糖訓練的同一批果蠅不會如此**（面對糖時 PI 約 +0.04、面對電擊時約 −0.45）。所以「趨向記憶」的強度不是單一刻度——它在不同的競爭對手面前表現不同 |
| [[s-franke-2026-octopamine-tunes-dan]] | **幼蟲**氣味—糖學習（果糖 2 M 或阿拉伯糖 2 M，1 或 3 循環），以及以光活化章魚胺／多巴胺神經元取代糖 | 幼蟲趨近記憶需要 pPAM 上的 Octβ3R：敲低後兩種糖的學習都落到機率水準，救援後回復；縮到單顆 DAN-h1 敲低則**只有阿拉伯糖壞、果糖不壞**。另見「章魚胺造出的趨近記憶只在 CS1 學習出現」（見 [[c-us-substitution]]） |
| [[s-yamagata-2026-nachr-dan-odor-choice]] | 成蟲氣味—糖學習（乾燥 2 M 蔗糖紙，單循環），訓練後**立即**測驗 | **把獎賞記憶的讀數拆成四種作業結構**：二選一、單一氣味對空氣、對新氣味、相似氣味混合 | 缺損只出現在兩個氣味競爭時；**這把「獎賞記憶」這個詞底下的兩件事（記得住、選得好）分開了** |
| [[s-ullah-2025-contradictory-memory]] | 乾燥 2 M 蔗糖鋪管，CS+ 給 2 分鐘；果蠅斷食 16–20 小時。本篇把獎賞制約與嫌惡制約**接在同一個 CS+ 上**，比較單獨獎賞與兩種牴觸順序 | **獎賞記憶在兩筆相反的記錄裡會慢慢勝出**：牴觸訓練後 3 小時，兩種順序都倒向趨近。作者提出兩個可能的理由（都未直接檢驗）：獎賞記憶鞏固得比嫌惡記憶快（引 Krashes & Waddell 2008）；以及獎賞制約必須靠飢餓驅動，而飢餓本身把天平推向趨近。**作者自陳結論只適用於挨餓的果蠅**。另外，餵食會延後但不阻斷趨近行為的出現 |
| [[s-warnecke-2026-us-re-exposure-devaluation]] | 一次差別式食慾制約（乾蔗糖），測 1、2、6、27 小時 | **庫內唯一一篇只用 US、不用任何 CS 就削弱食慾記憶的來源**：訓練後 3 小時給 5 分鐘乾蔗糖，6 小時 PI 由約 0.26 掉到約 −0.05；24 小時給糖也能削弱 27 小時記憶。同一次給糖可以同時打折兩組不同氣味形成的兩筆糖記憶。訓練**之前** 3 小時給糖則完全無效 |

## 引用時的陷阱

1. **飢餓處理各篇不同，分數不宜並排。** 禁食時數：Burke 2012 為 18–20 小時；Perisse 2016 為 19–23 小時；Felsenberg 2017 為 18–24 小時；Kaldun 2025 為 19–21 小時；Pribbenow 2022 為 20–24 小時；Aso 2016 方法寫 24–48 小時、圖 4 圖說寫 48 小時；Yamada 2023 為 40–48 小時。Ichinose 2015 與 Aso 2014b 改以死亡率為準：前者餓到測試時死亡 5–15%，後者約 10%（圖 7 圖說寫 28–40 小時）。Aso 2016 光活化 PAM 的實驗是否先餓過，PDF 沒有明說。
2. **24 小時記憶的「中間餵食」也不同。** Burke 2012 訓練後先餵 3 小時、再禁食 21 小時；Kaldun 2025 也是先餵 3 小時再餓。不同的餵食安排會改變測驗時的動機，跨篇比較 24 小時分數前要先對齊。
3. **「糖」不是單一訊號。** Burke 2012 把甜味與熱量拆開：阻斷章魚胺只在阿拉伯糖訓練時有影響。Ichinose 2015 引言也說，有營養的糖一次就能形成長期記憶，沒營養的只形成短期記憶。引用「糖獎賞需要 X」時要寫明用的是哪一種糖。
4. **人工獎賞不等於糖。** 光活化單型 PAM 留下的記憶性質，不代表真糖訓練時的分工（Aso 2016 自承）；Aso 2023 量 UpWiN 可塑性用的 R58E02-LexA 會叫醒多格 PAM，不只 α1。Tumkaya 2025 的全人工記憶比自然學習弱。
5. **PI 顯著不代表果蠅會主動靠近。** Aso 2023 四組 PI 都顯著，卻只有兩組迎風。只用二選一分數，看不到記憶叫出的是哪種動作（見 [[t-mbon-to-action]]）。
6. **「獎賞記憶靠突觸後」只是推測。** Pribbenow 2022 據受體降低與 KC 阻斷的差別推測獎賞記憶靠突觸後、電擊記憶可能靠突觸前；最直接的突觸後證據只有約 6% 的增強，方向還與活體學習相反（見該頁第五節）。
7. **「消退記憶是獎賞記憶」是解讀。** Felsenberg 2018 的證據是「需要 PAM」與「M6 的變化方向和糖學習相同」；活體內 γ5 DAN 的教學訊號沒量到。

## 相關

- 主題：[[t-dopamine-to-plasticity]]、[[t-memory-updating]]、[[t-mbon-dan-feedback]]、[[t-mbon-to-action]]、[[t-timing-rules]]、[[t-visual-learning-circuits]]
- 概念：[[c-valence-coding]]、[[c-prediction-error]]、[[c-second-order-conditioning]]、[[c-us-substitution]]、[[c-octopamine-reward-signal]]、[[c-memory-extinction]]、[[c-memory-consolidation]]、[[c-performance-index]]、[[c-mb-compartment]]
- 實體：[[e-pam-alpha1]]、[[e-mbon-alpha1]]、[[e-r58e02]]、[[e-dtrpa1]]、[[e-tnt]]、[[e-t-maze]]、[[e-olfactory-arena]]、[[e-color-conditioning-arena]]、[[e-dopamine-receptor]]、[[e-dumb2]]
- 綜述：[[syn-contradictions]]
- 來源：見上方「庫內的用法」表；2026-12-04 新增 [[s-perisse-2016-feedforward-inhibition-toggle]]（飢餓在**提取期**經 MVP2 門控糖記憶的表現）；2026-11-30 新增 [[s-frances-2026-sugar-sensor-ltm]]（趨向長期記憶同樣需要腦內果糖感測器）；2026-11-30 另新增 [[s-yan-2026-pam-dpm-sleep-ltm]]；2026-12-01 新增 [[s-jovanoski-2023-reward-seeking-despite-punishment]]（以光代替糖寫下的趨向記憶壓過電擊與飢餓）
- 待開頁面：[[e-pam-cluster]]、`c-sweet-vs-nutrient`
