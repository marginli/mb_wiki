---
title: MB011B 驅動品系（M4/M6 群麩胺酸 MBON）
created: 2026-12-04
updated: 2026-12-04
tags: [entity, active, cross-domain]
confidence: medium
---

# MB011B 驅動品系（M4/M6 群麩胺酸 MBON）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body, MB）**：果蠅腦中把氣味和好壞經驗連起來的構造。代表氣味的 **Kenyon 細胞（KC）** 把軸突成束排成幾條「葉」（α、α′、β、β′、γ），每條葉再沿長度切成一格一格的「區室」（例如 γ5、β′2）。見 [[e-mushroom-body]]、[[c-mb-compartment]]。
- **MBON（蕈狀體輸出神經元）**：接收 KC 訊號、推動果蠅靠近或走開的細胞，依樹突所在的區室命名。見 [[e-mbon]]。
- **M4/M6 群**：依細胞體位置分的一個 MBON 群，樹突落在 γ5 與 β′2 一帶，傳遞物質是麩胺酸（glutamate）。「M4」「M6」是 Aso 2014a 以前的舊名，新名改以區室稱呼（例如 MBON-γ5β′2a）。
- **驅動品系（driver line）**：讓外加基因只在選定的一群神經元裡表現的果蠅品系。寫成 `GAL4 > UAS-X`，意思是「在這個 GAL4 標到的細胞裡做出 X」。**split-GAL4** 把 GAL4 拆成兩半，兩半都在的細胞才有作用，所以標記範圍比單一 GAL4 窄。見 [[e-split-gal4]]。
- **常搭配的工具**：**shibire^ts^**（升溫時暫時關掉神經元**輸出**，見 [[e-shibire-ts]]）、**CsChrimson**（照紅光讓神經元放電，見 [[e-cschrimson]]）、**GCaMP／GCaMP6f**（遇鈣變亮的螢光蛋白，用來量活動，見 [[e-gcamp]]）、**RICIN^CS^**（在選定細胞裡關掉蛋白質合成，見 [[e-ricin-cs]]）、**RNAi**（把某個基因的產物降下來）。
- **PI（表現指數）**：一群果蠅在兩種氣味之間選邊換算出的分數，0 ＝沒有偏好（見 [[c-performance-index]]）。
- **BDSC**：Bloomington *Drosophila* Stock Center，美國的果蠅品系中心，每條品系有一個編號。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**一條 split-GAL4 驅動品系，同時標到 M4/M6 群裡三型麩胺酸 MBON。** 三型是 **MBON-γ5β′2a、MBON-β′2mp、MBON-β′2mp_bilateral**——這句出自建立這條品系的那篇論文本身（[[s-aso-2014-mbon-valence]]，原文："MB011B labels three types of M4/M6 cluster glutamatergic MBONs"，見該篇正文與表 2）。它屬於 Janelia 為蕈狀體細胞型做的那一套 split-GAL4（見 [[e-split-gal4]]），BDSC 編號 **#68294**（[[s-ullah-2025-contradictory-memory]] 方法節）。

**本庫為什麼需要這一頁：六篇來源用過它，而它們給它五種不同的名字。** 同一條品系在 [[s-aso-2014-mbon-valence]] 是「三型麩胺酸 MBON」、在 [[s-pribbenow-2022-postsynaptic-plasticity]] 是「M4/6 MBON」（該篇把這一群列為四型）、在 [[s-wang-2023-forgotten-memory-retrieval]] 的圖 3 品系表裡是「MBON-γ5β′2a、MBON-β′2mp」兩型、在 [[s-gkanias-2022-incentive-circuit]] 的對照表裡是「MBON-γ5β′2a，1 顆」、在 [[s-ullah-2025-contradictory-memory]] 是「MBON-β′2」。**五種寫法指的是同一條品系，但指涉的細胞範圍一次比一次窄**；不把這件事攤開，跨篇比較會把「三型合起來的效果」讀成「某一型的效果」。這一頁的主要用途就是擋住這個誤讀。

**為什麼它會被這麼多篇用到：想操作 γ5／β′2 這幾格的麩胺酸 MBON，沒有更窄的工具。** [[s-aso-2014-mbon-valence]] 表 1 把 M4/M6 群列為**四型**（MBON-γ5β′2a、MBON-β2β′2a、MBON-β′2mp、MBON-β′2mp_bilateral，各 1 顆）；表 2 裡能標到這一群的品系有**四條**——MB011B（前述第一、三、四型）、MB210B（γ5β′2a 與 β′2mp，括號標 β′2mp_bilateral）、MB002B（括號標 γ5β′2a，另加 β′2mp）、**MB399B（只標 MBON-β2β′2a 一型）**；**括號在該表表示弱表現或隨機表現**。所以這一群並非每一型都缺單型工具：MB399B 就只標一型，**但沒有任何一條只標 MBON-γ5β′2a**，而本庫多數「走開」「獎賞記憶需要它」的結論都掛在 γ5β′2a 身上。MB011B 在這幾條裡標得最全，行為效果也最強。

## 版本與規模

| 來源 | 對 MB011B 的稱呼 | 指涉的細胞 | 編號 |
|---|---|---|---|
| [[s-aso-2014-mbon-valence]] | 「three types of M4/M6 cluster glutamatergic MBONs」 | MBON-γ5β′2a、MBON-β′2mp、MBON-β′2mp_bilateral（表 2） | 該篇未印 BDSC 編號 |
| [[s-hige-2015-individualized-mbon-tuning]] | 表上只寫品系名 | 該篇 Extended Data Table 1 把它對到 **γ5β′2a**，成像部位寫「γ5 dendrite」（本庫由原文文字檔第 1060 行核對） | 未印 |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | 「M4/6 MBONs (driver line MB011B [Split-GAL4])」 | 該篇把 M4/6 群列為**四型**：MBON-γ5β′2a（即 M6）、MBON-β′2mp、MBON-β2β′2a、MBON-β′2mp bilateral（與 [[s-aso-2014-mbon-valence]] 表 1 的分群相同；MBON-β2β′2a 不在本品系的名單上） | 未印 |
| [[s-gkanias-2022-incentive-circuit]] | 附錄 2 表 1 的「驅動品系」欄 | **MBON-γ5β′2a 一型、1 顆**（該表每列一型，資料註明取自 McCurdy 2021 與 Aso 2014a） | 未印 |
| [[s-wang-2023-forgotten-memory-retrieval]] | 「MBON-γ5β′2a、MBON-β′2mp」**兩型** | 出自該篇圖 3 右側的「Strains used in this figure」對照表（本庫 2026-12-04 回查該圖確認）。同一張表也列了 MB399B → MBON-β2β′2a | 材料表 `RRID: BDSC_68294` |
| [[s-ullah-2025-contradictory-memory]] | 「MB011B-GAL4 > UAS-Shi^ts^ (MBON-β′2)」 | 寫成單一個 **MBON-β′2** | **BDSC #68294** |
| [[s-handler-2019-dopamine-receptor-timing]] | **沒有提到這條品系** | 只概括引用 [[s-aso-2014-mbon-valence]]「γ4 或 γ5 MBON 推動走開」；該篇自己量 γ5 MBON 用 `66C08-Gal4` | — |

> **「三型、四型、兩型、一型」不是互相牴觸的事實，而是幾種記法。** Aso 2014b 說的是**這條品系標到幾型**（三型）；「M4/M6 群共四型」則是 **Aso 2014b 表 1 自己的分群**（Pribbenow 2022 沿用），其中 MBON-β2β′2a 不在 MB011B 的名單上；Wang 2023 的圖 3 品系表只列兩型（少了 MBON-β′2mp_bilateral，該篇沒有說明為什麼）；Gkanias 2022 的表是**模型裡一型對一條品系**的對照，取了群裡的代表。數到的對象不同，所以值不同；依本庫規則（值不同先查定義欄）**不列為矛盾**。真正要小心的是最後一種：Ullah 2025 的「MBON-β′2」把範圍縮到一個區室名，而 MB011B 標到的三型裡，MBON-γ5β′2a 的樹突同時跨 γ5 與 β′2a。

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mbon-valence]] | 建立這條品系，並用它做三件事：CsChrimson 光遺傳活化（看未受訓的果蠅往哪走）、shibire^ts^ 阻斷（看哪種記憶變差）、dTrpA1 活化的睡眠篩檢 | **活化時顯著推動「走開」**，而只標其子集的 MB210B、MB002B 不顯著（圖 2C）；兩條品系合併活化時，MB434B＋MB011B 的光偏好 PI 約 −0.40（單獨各約 −0.19，※ 從圖判讀）。**阻斷它會損害三種獎賞記憶**：2 小時氣味—糖（圖 7）、顏色—糖（圖 9）、24 小時氣味—酒精（圖 11）。睡眠初篩中它屬於「減少睡眠」的五條之一 |
| [[s-hige-2015-individualized-mbon-tuning]] | 驅動 GCaMP5，在 γ5 樹突做活體鈣成像，量氣味調諧 | 這一型的跨蠅相關約 0.74（※ 從圖 3a 判讀的中位數，見該來源頁）；本篇注意到它有一段其他 MBON 都沒有的短暫抑制期（Extended Data Fig 4） |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | 兩種用法：(1) 在 M4/6 裡用 RNAi 逐一降低菸鹼型乙醯膽鹼受體的七個 α 次單元與 Dlg，測 T 迷宮記憶；(2) 驅動 GCaMP6f，在離體腦（加 TTX）量 M6 樹突對局部噴乙醯膽鹼的反應。另外也用它阻斷 M4/6 的輸出做對照 | 降低 α5 損害立即獎賞記憶、降低 α1／α2／α5／Dlg 損害 3 小時獎賞記憶，而立即嫌惡學習不受影響（圖 2a–c）；**3 小時嫌惡記憶只有降低 α7 時受損**（圖 2d，作者以「α7 在脊椎動物也作用於突觸前神經突」為由沒有追下去）；**訓練時阻斷 M4/6 的輸出不影響 30 分鐘獎賞記憶**（圖 1c），作者據此把可塑性的位置放在 KC→MBON 突觸而不是更下游。**基因型太複雜時，該篇把 MB011B 換成 [[e-vt1211]]**（圖 2e–h 的 Gal80^ts^ 實驗） |
| [[s-gkanias-2022-incentive-circuit]] | 不做實驗。模型的附錄 2 表 1 用它當「MBON-γ5β′2a」的對照品系，該型在模型裡是驅動迴避的「受抑型」（r_av） | 模型預測這一型儲存**短期（susceptible）記憶**：平常被 MBON-γ1pedc>α/β 壓著，解除抑制後**從獲得期第二回合起**就開始對新氣味反應（原文圖 5E 的敘述）。**這是庫內唯一一次 MB011B 以「一型一顆」的身分出現**（2026-12-04 驗收輪更正：原寫「在反轉條件下被放出來」，原文講的是獲得期第二回合） |
| [[s-wang-2023-forgotten-memory-retrieval]] | 以 RICIN^CS^ 阻斷蛋白質合成的篩檢中，它是 23 條驅動品系之一，在圖 3d、3e 各測一次 | **不受影響**。全篩只有 VT49246（KCαβ，p ＝ 0.0015）與 MB082C（MBON-α3）造成失敗，其餘 21 條（含 MB011B）都測不到缺損 |
| [[s-ullah-2025-contradictory-memory]] | 牴觸訓練（同一個氣味先後配電擊與糖）之後，以 shi^ts^ 在提取期阻斷輸出 | **24 小時「先電擊後糖」（P + R）記憶的提取受損**（圖 3D，n ＝ 8、7、8；P ＝ 0.036；同一格的 MB057B＝MBON-β′1 為 P ＝ 0.029）。⚠️ 該頁已記：這兩格只有「只帶 UAS」一種對照 |
| [[s-handler-2019-dopamine-receptor-timing]] | **沒有用到，也沒有提到它**（全文搜不到 MB011B／MB210B／MB002B；該篇量 γ5 MBON 用的是 `66C08-Gal4`） | 列在這裡是因為**本庫在那一頁上做過一次與本品系有關的回查**（2026-11-13）：該篇只概括引用 Aso 2014b「γ4 或 γ5 MBON 推動走開」，而回查 Aso 2014b 後發現 γ5 那一半只有三型合標的 MB011B 顯著。**那段分析是本庫寫的，不是 Handler 2019 寫的**（2026-12-04 驗收輪更正，原本誤掛在該篇名下） |
| [[s-reyes-2026-vpm3-sleep-arousal]] | 驅動 `UAS-Shi^ts1^` 在 31 °C 阻斷，同時以 `24E06-LexA;LexAop-dTRPA1` 活化章魚胺神經元 VPM3（n ＝ 67） | 阻斷部分壓抑了 VPM3 造成的夜間失眠（圖 6F，`***`），與 `MB298B` 同組；該篇正文把這一組對應到「MBON 1–5」。方向與 [[s-aso-2014-mbon-valence]] 的睡眠篩選一致（活化 `MB011B` 減少睡眠）。**讀數是睡眠，不是記憶** |

數值見 [[numbers]]。

## 已知的問題

1. **一條品系的效果不能歸給一型細胞。** 這是 MB011B 最常被誤用的地方，而且庫內已經發生過一次：本庫 2026-11-13 更正過「γ5 MBON 推動走開」這個說法，改成「含它在內的三型合起來推動走開」（見 [[e-mbon-gamma5beta2a]] 的「已知的問題」）。[[s-aso-2014-mbon-valence]] 自己的用詞是「與這些 MBON 的加成作用一致」（consistent with an additive role）。
2. **「MB011B 顯著、MB210B 不顯著」不等於「多出來的那一型是關鍵」。** 原文對這個落差給的解釋是加成：MB011B 標得最全，所以效果最強。**要分辨「哪一型負責」需要只標單一型的品系**：這一群裡只有 MBON-β2β′2a 有（MB399B），而它不在 MB011B 的名單上；最接近 γ5β′2a 的 MB002B 強標的是 MBON-β′2mp、只弱標 γ5β′2a，**沒有任何一條只標 MBON-γ5β′2a**。MB002B 在 [[s-aso-2014-mbon-valence]] 的複篩與活化實驗裡都不顯著。
3. **四種稱呼混用時，最危險的是「MBON-β′2」。** [[s-ullah-2025-contradictory-memory]] 用這個寫法，而 MB011B 標到的三型中有一型（MBON-γ5β′2a）的樹突跨 γ5 與 β′2a 兩處。引用該篇的 24 小時提取結果時，寫「MB011B 標到的這一群」比寫「MBON-β′2」安全。
4. **換品系的實驗不要混著引。** [[s-pribbenow-2022-postsynaptic-plasticity]] 的圖 2a–d 用 MB011B 全程表現 RNAi，圖 2e–h 改用 [[e-vt1211]] 加 Gal80^ts^ 只在成蟲期表現；VT1211 同時標 M4β′ 與 M6，與 MB011B 的範圍不同（見該來源頁第五節第 5 條）。
5. **陰性結果的解釋受限於標記範圍沒被驗證。** [[s-wang-2023-forgotten-memory-retrieval]] 的篩檢中 MB011B 不受影響，但該頁沒有記錄這條品系在那批果蠅身上標到哪些細胞。「阻斷之後沒事」無法排除「這條品系在這一批沒標到要緊的細胞」：？待查。
6. **它同時出現在「獎賞記憶需要它」與「獎賞記憶不需要它」兩類結果裡。** [[s-aso-2014-mbon-valence]] 阻斷它損害三種獎賞記憶；[[s-pribbenow-2022-postsynaptic-plasticity]] 在訓練時阻斷它卻不影響 30 分鐘獎賞記憶。**兩者的阻斷時窗不同**（前者涵蓋測驗，後者只在訓練期間），所以不是矛盾；但引用時必須寫出時窗，否則兩句話會看起來互相否定。

## 相關

- 標到的細胞：[[e-mbon-gamma5beta2a]]、[[e-mbon]]
- 同群或常被並列的品系：[[e-vt1211]]（M4β′＋M6）、[[e-mb043c]]、[[e-mb310c]]、[[e-mb504b]]
- 品系機制：[[e-split-gal4]]、[[e-gal80ts]]
- 工具：[[e-shibire-ts]]、[[e-cschrimson]]、[[e-gcamp]]、[[e-ricin-cs]]、[[e-dtrpa1]]、[[e-nachr]]
- 概念：[[c-mb-compartment]]、[[c-valence-coding]]、[[c-appetitive-memory]]、[[c-kc-mbon-plasticity]]、[[c-performance-index]]
- 主題：[[t-mbon-to-action]]、[[t-dopamine-to-plasticity]]、[[t-memory-updating]]
- 來源：[[s-aso-2014-mbon-valence]]、[[s-hige-2015-individualized-mbon-tuning]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-gkanias-2022-incentive-circuit]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-ullah-2025-contradictory-memory]]、[[s-handler-2019-dopamine-receptor-timing]]
- 待開頁面：`e-mb210b`（只標 MB011B 的子集，兩篇提到但都沒有獨立結果）、`e-mb002b`、[[e-mbon-beta2mp]]（2026-12-04 已開頁）
