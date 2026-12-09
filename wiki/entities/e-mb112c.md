---
title: MB112C 驅動品系（MBON-γ1pedc>α/β，即 MVP2）
created: 2026-12-04
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: medium
---

# MB112C 驅動品系（MBON-γ1pedc>α/β，即 MVP2）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body, MB）**：果蠅腦中把氣味和好壞經驗連起來的構造。代表氣味的 **Kenyon 細胞（KC）** 把軸突成束排成幾條「葉」（α、α′、β、β′、γ），每條葉再沿長度切成一格一格的「區室」（例如 γ1pedc、α3）。見 [[e-mushroom-body]]、[[c-mb-compartment]]。
- **MBON（蕈狀體輸出神經元）**：接收 KC 訊號、推動果蠅靠近或走開的細胞，依樹突所在的區室命名。見 [[e-mbon]]。
- **MVP2 ／ MBON-γ1pedc>α/β**：本品系標到的那一型，每半腦一顆，放 GABA（抑制性傳遞物質），活化時推動趨近。「MVP2」是 Aso 2014a 以前的舊名，兩個名字指同一顆細胞。見 [[e-mbon-gamma1pedc]]。
- **驅動品系（driver line）**：讓外加基因只在選定的一群神經元裡表現的果蠅品系。寫成 `GAL4 > UAS-X`，意思是「在這個 GAL4 標到的細胞裡做出 X」。**split-GAL4** 把 GAL4 拆成兩半（AD 與 DBD），兩半都在的細胞才有作用，所以標記範圍比單一 GAL4 窄。見 [[e-split-gal4]]。
- **常搭配的工具**：**shibire^ts1^**（升溫時暫時關掉神經元**輸出**，見 [[e-shibire-ts]]）、**dTrpA1**（升溫時讓神經元放電，見 [[e-dtrpa1]]）、**CsChrimson**（照紅光讓神經元放電，見 [[e-cschrimson]]）、**GCaMP／GCaMP6f**（遇鈣變亮的螢光蛋白，見 [[e-gcamp]]）。
- **PI（表現指數）**：一群果蠅在兩種氣味之間選邊換算出的分數，0 ＝沒有偏好（見 [[c-performance-index]]）。
- **BDSC**：Bloomington *Drosophila* Stock Center，美國的果蠅品系中心，每條品系有一個編號。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**一條只標到 MBON-γ1pedc>α/β（MVP2）這一型的 split-GAL4 驅動品系**，屬於 Janelia 為蕈狀體細胞型建立的那一套（[[s-aso-2014-mb-architecture]] 表 1；該篇全篇沒有表 2，`grep -c "Table 2"` ＝ 0；見 [[e-split-gal4]]）。BDSC 編號 **#68263**，庫內三篇都印了這個編號（[[s-felsenberg-2018-memory-extinction]] 與 [[s-wang-2023-forgotten-memory-retrieval]] 寫成 `RRID:BDSC_68263`、[[s-ullah-2025-contradictory-memory]] 寫在方法節的品系清單；已登記於 [[numbers]]）。MVP2 每半腦一顆，所以這條品系在一隻果蠅身上操作的是左右各一顆、共兩顆神經元。

**本庫為什麼需要這一頁：十一篇來源用過它，而它在本庫扮演的是「專一性的標準」。**（查法：`grep -rln "MB112C" wiki/sources/`；2026-12-04 命中 9 檔，2026-12-07 收錄 [[s-charonitakis-2026-dishabituation-circuit]] 後下面的用法表共十一列，其中 [[s-gkanias-2022-incentive-circuit]] 只在附錄對照表引用它、沒有做實驗。）同一型細胞在 Aso 2014a 的表 1 裡共列出三條 split-GAL4——MB112C、MB085C、MB262B，**本條是其中之一，不是「另有三條」**，而其他論文還用了表現範圍更寬的一般 GAL4——[[s-perisse-2016-feedforward-inhibition-toggle]] 的 `R83A12-GAL4` 除了 MVP2 另標六顆食道下神經節的大細胞（該篇圖 1A），[[s-hige-2015-heterosynaptic-plasticity]] 與 [[s-aso-2014-mbon-valence]] 用的 `R12G04-LexA` 也不是單型工具。**所以凡是「這個效果真的來自 MVP2 嗎」的疑問，在本庫幾乎都是靠 MB112C 回答的**；反過來說，某一格實驗若只用了 R83A12 而沒有 MB112C 複驗，該格的專一性就是沒有被檢驗過的。

**一個常被忽略的限制：MB112C 窄，不等於沒有脫靶。** [[s-aso-2014-mbon-valence]] 的方法自訂了「同一型要有兩條品系都看到效果才算指派功能」這個標準，而它的光遺傳**活化**實驗只用了 MB112C 一條（阻斷實驗才有兩條以上）。本庫 [[e-mbon-gamma1pedc]] 的「已知的問題」第四條已經記下這件事：**「活化 MVP2 就讓果蠅走向光」這個結論（Aso 2014b 的光偏好測驗）一手證據只有 MB112C 一條品系**。這句話必須限定在那一組測驗上：[[s-perisse-2016-feedforward-inhibition-toggle]] 也用 dTrpA1 活化過 MVP2，而且用了 MB112C 與 `R83A12` 兩條品系，但它測的是記憶表現與天真趨避，不是「活化就趨近」；[[s-huang-2024-dopamine-memory-dynamics]] 的圖 4k–4m 則用 **MB085C** 驅動 CsChrimson 活化同一型（測 3 小時記憶）。**所以缺的不是「這一型的活化實驗」，是「光偏好這一種讀數下的第二條品系」。**

## 版本與規模

| 來源 | 對它標到什麼的描述 | 怎麼用 | 編號 |
|---|---|---|---|
| [[s-aso-2014-mb-architecture]] | 表 1 列為 MBON-γ1pedc>α/β 的三條品系之一（另為 MB085C、MB262B） | 抗 GAD1 染色（圖 9B，軸突末梢陽性 → GABA 性）、γ 葉區室化的形態圖（**圖 10F**）、與 `R16D08-LexA` 的雙色標記（圖 11K、11L）、與抗 dVGluT 的雙色標記（**圖 17E**，對應圖 17C 那一型） | 該篇未印 BDSC 編號 |
| [[s-aso-2014-mbon-valence]] | 「MB112C drives expression in MBON-γ1pedc>α/β」（圖 6—補 1A） | CsChrimson 光遺傳活化（**該篇這一型唯一的活化品系**；庫內另有 Huang 2024 以 MB085C 活化同一型）、shibire^ts^ 阻斷 | 未印 |
| [[s-perisse-2016-feedforward-inhibition-toggle]] | 「Neural expression in MB112C is restricted to MVP2 neurons」（**這句引號裡的話出自本篇**，圖 1B，引 Aso 2014a 為依據） | shibire^ts1^ 阻斷、dTrpA1 活化、GCaMP6f 鈣成像、抗 GABA 染色（圖 1E） | 未印 |
| [[s-felsenberg-2017-re-evaluation]] | 標 MVP2 | shibire^ts^ 阻斷（**Methods** 的品系清單與延伸圖 4a 寫 MB112C）。⚠️ 延伸圖 6i 的**圖說**寫成 **MB122C**，而該格的**圖面仍印 MB112C-GAL4**（單篇自身不一致，是圖說單獨寫錯） | 未印 |
| [[s-felsenberg-2018-memory-extinction]] | 「MB112C-GAL4」 | 活體雙光子鈣成像（圖 3 的三組之一）、解剖 | **RRID:BDSC_68263** |
| [[s-gkanias-2022-incentive-circuit]] | 附錄 2 表 1 的「驅動品系」欄對到 MBON-γ1pedc>α/β | 模型的對照表，不做實驗 | 未印 |
| [[s-wang-2023-forgotten-memory-retrieval]] | 正文與**圖 2f** 的圖說寫「MBON-γ1pedc > αβ (MB112C)」，另見材料表 | shibire^ts^ 阻斷（90 V 訓練期間與訓練後 3 小時） | **RRID: BDSC_68263** |
| [[s-ullah-2025-contradictory-memory]] | 「`MB112C` → MBON-γ1pedc>αβ」 | shibire^ts^ 阻斷（只在測驗時） | **BDSC #68263** |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | 方法節的驅動品系清單列出它，沒有寫它標到哪一型 | **哪一格實驗用了它，正文與各圖說都沒有指出**；本庫取得的 PDF 不含補充圖，無從查核：？待查 | 未印 |
| [[s-charonitakis-2026-dishabituation-circuit]] | 「MBON 11」（＝ MBON-γ1pedc>α/β），GABA 性，在 α/β 與 γ 的 KC 軸突上分支 | 沉默與光活化（行為） | 方法節印成「BDSC#6MBON 11」（⚠️ 明顯的排版錯誤，正確編號本庫無法從該篇確定：`？待查`） |
| [[s-wang-2026-hunger-aggression-mbon11]] | 「MBON11」（＝ MBON-γ1pedc>α/β），GABA 性 | `CsChrimson`／`GtACR1`／`dTrpA1`／`Kir2.1`；Dop1R2 RNAi 的複驗品系（補充圖 9c） | 未印編號，但**補充表 S1 印出含插入位點的完整基因型：`R93D10-AD @VK00027, R13F04-DBD @attP2`**（本庫第一份這樣的紀錄） |

> **九篇之中有八篇指明了它標到哪一型，而這八篇的說法一致**（都是 MBON-γ1pedc>α/β，寫法差在 `>α/β` 與 `>αβ`）；第九篇（Pribbenow 2022）只把它列在品系清單裡，沒有寫對應的細胞型。**這一點與 [[e-mb011b]] 不同**——那一條品系在庫內有五種互不相同的細胞範圍描述，所以那一頁必須擋住誤讀；MB112C 不需要那種警告。

## 庫內誰用了它

| 來源 | 做了什麼 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mb-architecture]] | 抗 GAD1 免疫染色軸突末梢 | 陽性 → MBON-γ1pedc>α/β 推定為 GABA 性（該篇四型 GABA 性 MBON 之一） |
| [[s-aso-2014-mbon-valence]] | CsChrimson 活化（未訓練、無氣味）；shibire^ts^ 阻斷 | 活化 → 推動靠近（中位數約 0.26，※ 從該篇圖 4 判讀）；阻斷 → 2 小時嫌惡氣味記憶與嫌惡顏色記憶受損。與 GABA 性的 MB083C 一起活化沒有加成 |
| [[s-perisse-2016-feedforward-inhibition-toggle]] | **十一格行為實驗中的十格**（與 `R83A12` 互為專一性對照）＋ GCaMP6f 鈣成像 | 阻斷 → 30 分鐘嫌惡記憶受損、3 小時不受損；食慾記憶 30 分鐘與 24 小時受損（**3 小時那一格只做了 R83A12**）。活化 → 30 分鐘嫌惡記憶受損、天真趨避減弱、飽食果蠅的 3 小時食慾記憶回復。成像 → 嫌惡訓練壓低 CS+ 驅動、飢餓抬高整體氣味反應 |
| [[s-felsenberg-2017-re-evaluation]] | 糖記憶再活化期間阻斷 | 不影響消退與再鞏固；作者據此排除 MVP2、指向 V2 群 |
| [[s-felsenberg-2018-memory-extinction]] | 電擊訓練後活體鈣成像樹突 | 訓練後對 CS+ 的反應比 CS− 小，消退後仍然比較小（中位數約 0.2 對 0.4，※ 從圖判讀） |
| [[s-wang-2023-forgotten-memory-retrieval]] | 90 V 訓練期間與訓練後 3 小時阻斷 | 阻斷會毀掉八天後才被叫回來的「忘掉的記憶」（p ＝ 0.0011、0.0003，N ＝ 5）。**只測了這一個時間窗** |
| [[s-ullah-2025-contradictory-memory]] | 只在測驗時（31 °C）阻斷 | 24 小時 R + P（先糖後電）記憶的提取受損（n ＝ 6 與 6，P ＝ 0.004）。⚠️ 這一格只有「只帶 UAS」一個對照 |
| [[s-gkanias-2022-incentive-circuit]] | 不做實驗，只在附錄的對照表引用 | 把模型中的 s_at 單元對應到這一型 |
| [[s-reyes-2026-vpm3-sleep-arousal]] | 驅動 `UAS-Shi^ts1^` 在 31 °C 阻斷，同時活化章魚胺神經元 VPM3（n ＝ 50） | **阻斷它沒有救回 VPM3 造成的夜間失眠（圖 6F `ns`）**，而該篇的電顯資料把 MBON11 列為 VPM3 的下游——庫內第一筆用這條品系做出的「解剖上接得到、功能上用不到」（2026-12-04 清點本表各列；讀數是睡眠而不是記憶，與 [[s-perisse-2016-feedforward-inhibition-toggle]] 那一筆「解剖鄰接但功能無連線」不是同一種否證，後者量的是離體鈣訊號） |
| [[s-barnstedt-2016-kc-cholinergic]] | 以 MB112C 驅動 GCaMP6f，在離體腦對 MVP2 的樹突噴 1 mM 乙醯膽鹼（圖 3F） | MVP2 對乙醯膽鹼有反應（三個腦，無定量、無統計）。**意義在於 KC 的膽鹼訊號同時推動興奮性與抑制性的輸出**；本圖不說明兩者的相對權重 |
| [[s-charonitakis-2026-dishabituation-circuit]] | `MB112C>shibire^ts1^` 沉默（圖 9B）；`MB112C>ChR2-XXL` 藍光活化，分別在習慣化後（圖 9C）與天真果蠅（圖 9D） | **沉默廢掉對 OCT 的習慣化**（HAB 柱升到與天真柱齊平，67 對 71.5，n ＝ 16），而以電擊或酵母味的習慣化與去習慣化不受影響。習慣化後活化三種光強度都無法恢復躲避（n ＝ 20）；**天真果蠅活化降低 OCT 躲避**（三種強度皆然，n ＝ 20）。該篇據此把 MBON 11 放在「促進習慣化」那一側，並推測它經由抑制 APL 解除 APL 對 α′β′ 的抑制——**中間兩步沒有測量** |
| [[s-wang-2026-hunger-aggression-mbon11]] | 三驅動品系矩陣之一（與 [[e-mb085c]]、[[e-mb262b]] 並用）：`CsChrimson` 活化、`GtACR1` 抑制；另有 `dTrpA1`／`Kir2.1` 的熱遺傳版本。**讀數是攻擊（撲擊頻率），不是記憶** | 活化 → 食物圓室裡撲擊比值上升；抑制 → 下降。十二組兩兩比較的 *P* 介於 1.60 × 10⁻⁴ 與 4.06 × 10⁻¹⁹。**這是本庫第一筆用這條品系操作攻擊的紀錄**；該篇另以它驅動 Dop1R2 的 RNAi 複驗受體效果（補充圖 9c） |

## 引用時的陷阱

1. **「用了 MB112C」不等於「排除了脫靶」，要看是哪一種操作。** 這條品系標得窄，但 [[s-aso-2014-mbon-valence]] 自訂的標準是「同一型要有兩條品系都看到效果」；該篇的**阻斷**實驗做到了（MB112C 加 MB085C 或 MB262B），**活化**實驗只有 MB112C。[[s-perisse-2016-feedforward-inhibition-toggle]] 則是用 `R83A12` 與 MB112C 兩條互相驗證，十一格做到十格。
2. **溫度協定各篇不同，阻斷的「時間窗」不可互相換算。** [[s-perisse-2016-feedforward-inhibition-toggle]] 的 shibire 實驗在測驗前 30 分鐘升溫、dTrpA1 實驗在測驗前 15 分鐘升溫（該篇補充方法）；[[s-ullah-2025-contradictory-memory]] 升到 31 °C（**本庫最常見的限制溫度是 32 °C**：以 `grep -rl` 清點 `wiki/sources/`，寫到 32 °C 的有 11 頁、33 °C 有 6 頁、31 °C 有 5 頁。同一篇可能同時出現兩種溫度，例如 Felsenberg 2017 的正文寫 32 °C、方法寫 33 °C）；[[s-wang-2023-forgotten-memory-retrieval]] 操作的是訓練期間與訓練後 3 小時，不是測驗期間。**阻斷在提取期與阻斷在鞏固期問的是不同的問題**（見 [[c-acquisition-vs-retrieval]]）。
3. **它操作的是兩顆細胞，不是一顆。** MVP2 每半腦一顆，驅動品系不分左右，所以所有行為結果都是雙側操作的結果。本庫目前沒有任何來源**在這一型身上**做過單側操作（[[s-zimmerman-2026-larval-mb-laterality]] 在幼蟲身上做過單側 MBON 的操作，但不是這一型）。
4. ⚠️ **[[s-felsenberg-2017-re-evaluation]] 的品系名前後不一，而錯的只有圖說。** Methods 的品系清單與延伸圖 4a（圖說與圖面都是）寫 MB112C；延伸圖 6i 的**圖說**寫 MB122C，但該格的**圖面印的是 MB112C-GAL4**。所以這是圖說單獨寫錯，不是兩套命名（該來源頁的稽核第 8 條 (d) 已記）。
5. **用它做鈣成像時，量的部位各篇不同。** [[s-felsenberg-2018-memory-extinction]] 量樹突、[[s-perisse-2016-feedforward-inhibition-toggle]] 量樹突（γ1 區）、[[s-aso-2014-mbon-valence]] 不做成像。**樹突與軸突的讀數在本庫其他細胞型上已出現過方向相反的例子**：[[s-pribbenow-2022-postsynaptic-plasticity]] 的離體腦在 M6 的**樹突**量到增強約 5–6%，同一篇的活體糖訓練在 M4 的**軸突**量到減弱約 35%，作者自己把「部位不同」列為方向相反的三個可能原因之一。所以引用成像結果時要寫明部位。

## 相關

- 細胞：[[e-mbon-gamma1pedc]]（本品系標到的那一型）、[[e-ppl1-gamma1pedc]]（同格的多巴胺神經元）、[[e-mbon]]
- 工具：[[e-split-gal4]]、[[e-shibire-ts]]、[[e-dtrpa1]]、[[e-cschrimson]]、[[e-gcamp]]
- 其他品系頁：[[e-mb008b]]、[[e-mb011b]]、[[e-mb043c]]、[[e-mb060b]]、[[e-mb099c]]、[[e-mb310c]]、[[e-mb504b]]、[[e-r21d02-gal4]]
- 概念：[[c-feedforward-inhibition]]、[[c-acquisition-vs-retrieval]]、[[c-performance-index]]
- 主題：[[t-mbon-to-action]]、[[t-memory-updating]]、[[t-dopamine-to-plasticity]]
- 來源：見上方兩張表
- 待開頁面：[[e-mb085c]]、[[e-mb262b]]、`e-r83a12-gal4`、`e-r12g04-lexa`
