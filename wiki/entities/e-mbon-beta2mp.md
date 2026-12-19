---
title: MBON-β′2mp（舊名 MB-M4、M4β′）
created: 2026-12-04
updated: 2026-12-20
tags: [entity, active, cross-domain]
confidence: medium
---

# MBON-β′2mp（舊名 MB-M4、M4β′）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body, MB）**：果蠅腦中把氣味和好壞經驗連起來的構造。代表氣味的 **Kenyon 細胞（KC）** 把軸突成束排成幾條「葉」（α、α′、β、β′、γ），每條葉再沿長度切成一格一格的「區室」（例如 β′2、γ5）。見 [[e-mushroom-body]]、[[c-mb-compartment]]。
- **MBON（蕈狀體輸出神經元）**：接收 KC 訊號、推動果蠅靠近或走開的細胞，依樹突所在的區室命名。見 [[e-mbon]]。
- **樹突、軸突**：樹突是收訊號的那一端，軸突是送訊號的那一端。本頁多處要分開看這兩端。
- **M4/M6 群**：依細胞體位置分的一個 MBON 群，傳遞物質是麩胺酸（glutamate）。「M4」「M6」是 Aso 2014a 以前的舊名；本型的舊名是 **MB-M4**，常被寫成 **M4β′**。
- **驅動品系（driver line）**：讓外加基因只在選定神經元裡表現的果蠅品系。**split-GAL4** 把 GAL4 拆成兩半，兩半都在的細胞才有作用，標記範圍比單一 GAL4 窄（見 [[e-split-gal4]]）。
- **常搭配的工具**：**shibire^ts^（`UAS-shi^ts1^`）**（升溫時暫時關掉神經元**輸出**，見 [[e-shibire-ts]]）、**CsChrimson**（照紅光讓神經元放電，需事先餵食輔因子 retinal，見 [[e-cschrimson]]）、**GCaMP／GCaMP6f**（遇鈣變亮的螢光蛋白，訊號以相對基線變化率 ΔF/F₀ 表示，見 [[e-gcamp]]）、**RICIN^CS^**（溫控核糖體失活毒素，見 [[e-ricin-cs]]）、**GRASP**（跨突觸螢光重組技術，見 [[e-grasp]]）。
- **PAM、CRE、SMP**：PAM 為獎賞多巴胺神經元群（[[e-pam-cluster]]）；CRE（crepine，皺褶區）與 SMP（superior medial protocerebrum，上內側原腦）為 MBON 軸突主要投射之上原腦區（[[e-superior-protocerebrum]]）。
- **10xS／10xM、LTM／ARM、ORB、VGlut**：10 次間隔訓練（誘發長期記憶 LTM）與 10 次密集訓練（誘發抗麻醉記憶 ARM，見 [[c-arm-asm]]）；ORB 為局部轉譯調控蛋白；VGlut 為囊泡麩胺酸轉運蛋白；Dscam::GFP 為樹突極性標記；β′m 為 β′ 葉中間層。
- **CS+／CS−**：訓練時配了糖或電擊的氣味（CS+），與沒配的對照氣味（CS−）。
- **PI（表現指數）**：一群果蠅在兩種氣味之間選邊換算出的分數，0 ＝沒有偏好（見 [[c-performance-index]]）。
- **假訓練（mock）**：同樣進訓練箱、聞同樣氣味，但不給糖或電擊的對照組。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**一型麩胺酸性的蕈狀體輸出神經元，樹突在 β′2 區室的中段與後段（β′2 medial-posterior，縮寫 mp）。** 依 [[s-aso-2014-mb-architecture]] 表 1：編號 MBON-03，**每半腦 1 顆**，推定傳遞物質為麩胺酸，表 1 列出的品系是 MB002B、MB011B、MB210B，舊名 **MB-M4**（對到 Tanaka 2008）。依同篇圖 14G 的圖說，它的**樹突長在對側的 β′2mp**，主軸突同側投射到 CRE 與上內側原腦（SMP）。

**它是「M4/M6」這一對名字裡的 M4。** [[s-owald-2015-mbon-activity-behavior]] 把它與 M4β（MBON-β2β′2a）、M6（MBON-γ5β′2a）合稱 M4/6，並在同一篇裡並用新舊兩套名字（原文明寫 "We use both names here for clarity"）。該篇圖 1 的標題是「**Three Pairs** of Glutamatergic …」，也就是三型各在每半腦一顆，與 Aso 2014a 表 1 的 1 顆一致；**顆數只寫在圖說，正文沒有給**。

**本庫為什麼需要這一頁：它在**十一篇**來源裡出現，早期多被別型帶著一起操作，2016–2018 年起才有多篇單獨操作本型。**（2026-12-18 加入 [[s-wu-2017-sequential-mbon-protein-synthesis]] 與 [[s-yang-2016-additive-arm-mb-subsets]] 後重數。） 本型與 [[e-mbon-gamma5beta2a]]（M6）常被一起阻斷或一起成像，所以「M4β′ 做了什麼」的證據多半是兩型合起來的；庫內要分辨「這一句能不能歸給它一型」時，必須回到品系涵蓋範圍。詳見下面兩張表。

## 版本與規模（標記它的品系）

| 品系 | 涵蓋 | 來源與用途 |
|---|---|---|
| MB011B（split-GAL4） | 本型＋MBON-γ5β′2a＋MBON-β′2mp_bilateral（三型） | [[s-aso-2014-mbon-valence]] 表 2；見 [[e-mb011b]] |
| MB210B（split-GAL4） | MBON-γ5β′2a＋本型，另括號標 MBON-β′2mp_bilateral | [[s-aso-2014-mbon-valence]] 表 2（**括號＝弱表現、隨機表現，或只在部分 UAS 報導基因下看到**） |
| MB002B（split-GAL4） | 括號標 MBON-γ5β′2a，另強標本型 | 同上表 2 |
| R21D02-GAL4 | M4β＋本型＋M6（三型） | [[s-owald-2015-mbon-activity-behavior]] |
| VT1211-GAL4／LexA | 本型＋M6，**不含** M4β | [[s-owald-2015-mbon-activity-behavior]]、[[s-felsenberg-2018-memory-extinction]]、[[s-pribbenow-2022-postsynaptic-plasticity]]；見 [[e-vt1211]] |
| **R39A05-GAL4** | **只有本型** | [[s-felsenberg-2018-memory-extinction]] 的成像品系（圖 3、圖 6）、[[s-barnstedt-2016-kc-cholinergic]] |
| **VT41043-GAL4／VT44170-GAL4** | **單獨標本型**（依該二篇全腦染色） | [[s-yang-2016-additive-arm-mb-subsets]]（`VT41043` 阻斷 3 h ARM 提取與敲低 `VGlut`）、[[s-wu-2017-sequential-mbon-protein-synthesis]]（兩條皆用於 `RICIN^CS^` 4–16 h 阻斷、`orb^RNAi` 與 24 h LTM `shibire^ts^` 提取） |

> **「只標它一型」這一格自 2016 年起陸續被填上。** [[s-owald-2015-mbon-activity-behavior]] 自己認為本型最關鍵（原文說它扮演 "particularly prominent role"），**而該篇三條品系的涵蓋範圍構成一個嵌套系列（M6 ⊂ 本型＋M6 ⊂ 三型），缺的正是「只有本型」那一格**；後續 2016 年起由 [[s-barnstedt-2016-kc-cholinergic]]（`R39A05-GAL4` 離體成像）、[[s-yang-2016-additive-arm-mb-subsets]]（`VT41043-GAL4` 行為操作）、[[s-wu-2017-sequential-mbon-protein-synthesis]]（`VT41043`/`VT44170`）與 [[s-felsenberg-2018-memory-extinction]]（`R39A05` 活體成像，見該頁 3.7 總表與 [[e-vt1211]]）補齊。

> **本型與 MBON-β′2mp_bilateral 是兩型，不要合寫。** 依 [[s-aso-2014-mb-architecture]] 表 1，後者是 MBON-04、每半腦 1 顆、只有 MB011B 標到；圖 14G 的圖說說它的樹突在 β′2mp 分枝得**稀疏**、軸突則密集地雙側投射。[[s-hige-2015-individualized-mbon-tuning]] 的 Extended Data Table 1 把 β′2mp_bilateral 標 N.A.（沒有合用的品系），所以該篇的族群分析不含它。

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mb-architecture]] | 命名與形態的原始出處（表 1、圖 14G） | MBON-03、每半腦 1 顆、推定麩胺酸、舊名 MB-M4；樹突在**對側**的 β′2mp，主軸突到同側 CRE 與 SMP |
| [[s-aso-2014-mbon-valence]] | 只以 M4/M6 群的一員被操作：CsChrimson 活化與 shibire^ts^ 阻斷都走 MB011B（三型）、MB210B、MB002B | **活化只有三型合標的 MB011B 顯著推動「走開」**，只標子集的 MB210B、MB002B 不顯著（圖 2C）；阻斷 MB011B 損害三種獎賞記憶。**本篇的證據只到群層級**——該頁自己列出「單一型別就顯著」的名單，M4/M6 群四型都不在裡面 |
| [[s-owald-2015-mbon-activity-behavior]] | 早期以本型所屬 M4/6 群為主角的來源。三件事：(1) VT1211（本型＋M6）或 R21D02（三型）以 shibire^ts^ 阻斷，測 3 分鐘與 24 小時記憶；(2) VT1211 驅動 GCaMP，在 β′ 葉的樹突與突觸前小結成像；(3) 阻斷未受訓果蠅的這一群，看天真氣味偏好 | **氣味驅動被制約雙向改變**：相對於假訓練組，電擊訓練把 CS+ 的反應推高、糖訓練推低，四組的效果量約 −15%、−13%、＋13%、＋15%（※ 從圖 3K、3L 判讀；假訓練組 SEM 約 ±4–5%）。**阻斷的缺陷深度與涵蓋範圍不成比例**：最深的是只關兩型的 VT1211（九格換算成「剩下幾成」為 10%／24%／12%），不是涵蓋最廣的 R21D02（46%／−11%／51%）；論文沒有對這個差距做跨品系檢定。**只關 M6 不夠翻盤**（原文 "blunted the aversion but did not induce behavioral reversal"），翻盤要把本型也關掉 |
| [[s-perisse-2016-feedforward-inhibition-toggle]] | 不是主角，而是**被抑制的下游**。以 `R21D02-GAL4` 驅動 GCaMP6f，量 **M4β′ 軸突最腹側**那一段，同時以 CsChrimson 活化 MVP2（[[e-mbon-gamma1pedc]]）；另在補充圖 S6A 比較飢餓與餵食果蠅 | **活化 MVP2 一秒，氣味反應被壓低並在光停後恢復**（two-way RM ANOVA，OCT 與 MCH 交互作用皆 p < 0.001，n ＝ 9），三組**陰性／專一性**對照乾淨（無 retinal、無 CsChrimson、不送氣味，補充圖 S3，各 n ＝ 5；這三組都預期沒有效果，陽性對照是圖 4A 自己）。**飢餓果蠅的氣味反應明顯小於餵食果蠅**（補充圖 S6A，四種情形皆 Mann-Whitney P < 0.05，n ＝ 5–12）；**餵食那一組是重用圖 4 的資料**，不是同批收的。該篇據此主張 [[s-owald-2015-mbon-activity-behavior]] 量到的「電擊訓練推高 CS+ 反應」是 MVP2 的前饋抑制鬆開造成的表觀增強，不是突觸直接變強——**但它沒有在同一批果蠅身上同時量 MVP2 與本型**。另注意：該篇量的是**軸突**；正文說本型**樹突**區的飢餓—餵食差異看不出來，而那一項是 `data not shown` |
| [[s-felsenberg-2018-memory-extinction]] | **用 R39A05 只量它一型的樹突（圖 3B、3E）與軸突（圖 6B、6E）**，比較「只訓練」與「訓練後再消退」兩組的 CS+ 與 CS−；另以 FAFB 電顯重建 MVP2 → 本型突觸（3.4 節） | **樹突與軸突結果相反**（見該頁 3.7 節總表）：**樹突**在兩種情形下 CS+ 與 CS− 皆無顯著差別；但**軸突**在只訓練（0.55 vs 0.40）與消退後（0.32 vs 0.23）**兩種情形下 CS+ 皆顯著大於 CS−**（原圖說："Training-induced potentiation of CS+ response in M4β′ axon survives extinction"）。FAFB 電顯重建右腦 **MVP2 → M4β′ 共 47 個突觸**（左 4＋右 43，估計範圍 46–50.8）。另本篇把 VT1211 用在活化（連同 M6 一起活化會活化 γ5 的 PAM，圖 2B）與阻斷（圖 2F）上，分不開兩型 |
| [[s-hige-2015-individualized-mbon-tuning]] | 以 Aso 2014a 之 split-GAL4 驅動 GCaMP5 量氣味調諧（該來源頁未列具體品系名；Extended Data Table 1 把本型列為「a ＝ 單一顆神經元」等級，9 型之一） | **跨蠅相關約 0.66**（※ 從圖 3a 判讀的中位數，全 17 格由 0.97 到 0.37 的連續梯度中段）。本庫逐列核對 d 格：**樹狀圖最先分出去的一支是本型與 γ4**，而它也是只有三列掉到 0 上下的其中一列（對 γ5β′2a、β2β′2a、β′1、萼部的 r 落在 −0.15 到 +0.10）；**論文沒有點名這三列** |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | 把它列在 M4/6 群內（原文列 MBON-γ5β′2a、MBON-β′2mp、MBON-β2β′2a、MBON-β′2mp bilateral）；實驗取用 M4/6 走 MB011B，基因型太複雜時改用 VT1211 | **本篇沒有單獨操作它。** 該頁另記一件事：**原文沒有指派「M4」具體指哪幾型**，只寫 M6 ＝ MBON-γ5β′2a，M4 被描述為「M4/6 群的另一型 MBON」（本庫 2026-11-26 把「M4 指後兩型 β′2mp」改標 ？待查）|
| [[s-barnstedt-2016-kc-cholinergic]] | R39A05-GAL4 驅動 GCaMP6f，離體腦噴 1 mM 乙醯膽鹼（圖 3A）；另以 VT1211、R21D02 整群操弄 | 圖 3A 三個腦的峰值差距最大（像素量測為 **82%／12%／3% ΔF/F₀**，誤差 ±3 個百分點），是六格中跨腦差異最明顯的一格 |
| [[s-warnecke-2026-us-re-exposure-devaluation]] | 與 MBON-γ5β′2a 一起由 `VT1211-GAL4` 驅動 `UAS-jGCaMP7s`（兩型合量），訓練後 2 小時量 CS+／CS− | 糖獎賞訓練後對 CS+ 的正規化反應低於 CS−；**訓練後 1 小時給糖、行為上記憶已消失的果蠅，這個差別仍在**（圖 3D，n ≥ 9）。該篇據此主張記憶痕跡未被抹除。**兩型合量，本篇分不出 β′2mp 自己的貢獻** |
| [[s-wu-2017-sequential-mbon-protein-synthesis]] | 以 `VT41043-Gal4`、`VT44170-Gal4` 單獨驅動 `UAS-ricinCS`（鞏固期）、`orb^RNAi`（成蟲期）與 `UAS-shibire^ts^`（24 h 提取期）；另以 `VT41043-LexA` 與 DAL 做 [[e-grasp]] | **10xS 24 h LTM 在 4–16 h 需新蛋白合成與 ORB，提取期需突觸輸出；10xM 24 h ARM 完全無損**（圖 1b、2c、3b、4b）；GRASP 顯示與 [[e-dal-neuron]] 在 CRE 鄰接（圖 5k，但訊號微弱且配色與圖說矛盾） |
| [[s-yang-2016-additive-arm-mb-subsets]] | 以 `VT41043-GAL4` 驅動 `Dscam::GFP`、`UAS-shibire^ts^`（0–1 h 鞏固或 3 h 提取）與 `VGlut^RNAi` | **樹突專一分布於 β′ 中間層（`β′m`）；3 h 冷休克 ARM 提取期阻斷（*P = 0.0058）或敲低 `VGlut`（*P = 0.0022）皆顯著受損，且與 `MBON-β2β′2a` 雙敲低 `VGlut` 呈加成效果**（與 Wu 2017 的 24 h 10xM ARM 陰性形成範式分化） |

數值見 [[numbers]]。[[s-takemura-2017-alpha-lobe-connectome]] 與 [[s-handler-2019-dopamine-receptor-timing]] 各只提到它一次，且都是轉述他人（前者引 Perisse 2016「MBON-γ1pedc>α/β 調控 β′2mp 的輸出而非樹突反應」，後者是本庫在該頁回查 MB011B 標記範圍時提到），兩篇都沒有操作或量它，不列入表。

## 已知的問題

1. **庫內多數關於它的句子只到群層級。** [[s-aso-2014-mbon-valence]] 的「麩胺酸 MBON 推動走開」在這一群只有 MB011B（三型合標）顯著；[[s-owald-2015-mbon-activity-behavior]] 的阻斷最少兩型一起。**凡是寫「MBON-β′2mp 推動走開」或「阻斷它會翻盤」，都要改寫成群層級**，否則會重犯本庫已有的同型錯誤（見 [[e-mbon-gamma5beta2a]] 的「已知的問題」）。
2. **已登記的矛盾 1.24 就落在它身上。** [[s-felsenberg-2018-memory-extinction]] 在討論裡寫「文獻說降低 M6 的氣味驅動就足以把躲避轉成趨近」，引 Owald 2015；而 Owald 2015 只關 M6 時是「躲避被抹平但沒有翻盤」，**翻盤要加上本型**，而且該篇討論裡最接近的那句話主詞是兩型一起（"the M4β′/MBON-β′2mp **and** M6/MBON-γ5β′2a output being sufficient…"）。見 [[syn-contradictions]] 1.24。
3. **兩篇在它的樹突上得到看起來相反的結果，而兩篇量的不是同一個量，所以本庫不開矛盾。** [[s-owald-2015-mbon-activity-behavior]] 量的是「受訓組的 CS+ 減 CS− 差值曲線，相對於假訓練組平均的百分比差」（方法公式 2；該篇 K、L 兩格裡假訓練那根柱子是零，**是公式造成的，不是量出來的**），效果量約 ±13–15%；[[s-felsenberg-2018-memory-extinction]] 比的是**同一組果蠅內** CS+ 與 CS− 的中位數，沒有假訓練正規化。此外兩篇的品系不同（VT1211 的 β′ 平面對 R39A05 專一品系）、電擊強度與成像時點也不同。**一個相對於假訓練約 13–15% 的位移，在組內 CS+ 對 CS− 的檢定裡很可能測不出來**；依本庫規則（值不同先查定義欄）列為定義不同，不是矛盾。要變成矛盾，需要有人在同一條件下同時做這兩種比較。
4. **成像平面可能混到 M6 的訊號。** [[s-owald-2015-mbon-activity-behavior]] 的 β′ 成像全部用 VT1211（同時標本型與 M6），而 M6 自己有一支伸進 β′ 末端的前段區（R66C08 的圖說自述）；論文沒有討論這一支會不會混進 β′ 平面：？待查（該頁限制 7）。反過來，[[s-felsenberg-2018-memory-extinction]] 用 VT1211 量 M6 時靠「成像平面選在 γ5、本型的樹突不在那裡」來分開，論文同樣沒有說明怎麼排除混入（※ 推論）。
5. **「樹突在對側」這一點很容易漏掉。** Aso 2014a 圖 14G 明寫樹突在**對側**的 β′2mp；庫內多數敘述只寫「樹突在 β′2」。涉及左右側別或單側操作時（例如幼蟲那一側的 [[s-zimmerman-2026-larval-mb-laterality]] 式問題），這個方向不能省。
6. **它的樹突陰性結果沒有附檢定力。** [[s-felsenberg-2018-memory-extinction]] 在本型**樹突**上的「兩種情形都沒有差別」是陰性結論（註：同一篇在**軸突**上兩種情形皆測得顯著 CS+ > CS−），該篇沒有做檢定力分析或效應量下界；而同一篇對 M6 樹突在同樣樣本規模下測到了差別，這只構成「同一套方法測得出東西」的陽性對照，不等於本型樹突的差別被排除到某個大小以下：？待查。
7. **連結體資料目前偏零散。** [[s-felsenberg-2018-memory-extinction]] 已有 FAFB 電顯重建之 MVP2 → M4β′ **47 個突觸**；[[s-li-2020-mb-connectome]] 則記載 `MBON09↔MBON03` 葉外軸突互連（門檻 30 突觸）與 `MBON11→MBON03` 突觸位置偏離，[[s-wang-2026-sp-convergence-divergence]] 亦將 MBON03 列入上原腦匯聚清單；唯本型在 β′2 區室內的完整 KC→MBON03 突觸統計仍待整理，[[s-minnick-2026-untrained-connectome]] 的全腦連結體（BANC）名單本庫也未逐型核對到它：？待查。

## 相關

- 同群細胞：[[e-mbon-gamma5beta2a]]（M6）、[[e-mbon]]；同格的教學訊號：[[e-pam-cluster]]
- 壓住它的細胞：[[e-mbon-gamma1pedc]]（MVP2，GABA 前饋抑制，見 [[c-feedforward-inhibition]]）
- 品系：[[e-vt1211]]、[[e-r21d02-gal4]]（2026-12-04 開頁；三型都標，Perisse 2016 的成像用它）、[[e-mb011b]]、[[e-split-gal4]]；工具：[[e-shibire-ts]]、[[e-cschrimson]]、[[e-gcamp]]
- 概念：[[c-mb-compartment]]、[[c-valence-coding]]、[[c-kc-mbon-plasticity]]、[[c-memory-extinction]]、[[c-appetitive-memory]]、[[c-performance-index]]
- 主題：[[t-mbon-to-action]]、[[t-memory-updating]]、[[t-dopamine-to-plasticity]]、[[t-stereotypy-to-individualization]]
- 矛盾：[[syn-contradictions]]（1.24）
- 來源：[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-owald-2015-mbon-activity-behavior]]、[[s-perisse-2016-feedforward-inhibition-toggle]]、[[s-barnstedt-2016-kc-cholinergic]]、[[s-yang-2016-additive-arm-mb-subsets]]、[[s-wu-2017-sequential-mbon-protein-synthesis]]、[[s-felsenberg-2018-memory-extinction]]、[[s-hige-2015-individualized-mbon-tuning]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-warnecke-2026-us-re-exposure-devaluation]]
- 待開頁面：`e-mbon-beta2mp-bilateral`（只有 MB011B 標到，一篇）、`e-r39a05`（已達兩篇：Barnstedt 2016、Felsenberg 2018）、`e-vt41043`（已達兩篇：Yang 2016、Wu 2017）、`e-vt44170`、`e-mb210b`、`e-mb002b`
