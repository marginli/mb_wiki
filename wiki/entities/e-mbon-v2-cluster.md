---
title: V2 群 MBON（V2 cluster MBONs）
created: 2026-12-04
updated: 2026-12-20
tags: [entity, active, cross-domain]
confidence: medium
---

# V2 群 MBON（V2 cluster MBONs）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body, MB）**：果蠅腦中把氣味和好壞經驗連起來的構造。代表氣味的 **Kenyon 細胞（KC）** 把軸突成束排成幾條「葉」（α、α′、β、β′、γ），每條葉再沿長度切成一格一格的「區室」（例如 α2、α′3）。見 [[e-mushroom-body]]、[[c-mb-compartment]]。
- **MBON（蕈狀體輸出神經元）**：接收 KC 訊號、推動果蠅靠近或走開的細胞，依樹突所在的區室命名。見 [[e-mbon]]。
- **DAN、PPL1、PAM**：多巴胺神經元。PPL1 群多傳遞懲罰，PAM 群多傳遞獎賞。見 [[e-dopaminergic-neuron]]。
- **細胞體群（cluster）**：細胞體聚在一起的幾型 MBON。[[s-aso-2014-mbon-valence]] 由此推測同群是同一發育來源，其中四個群沿用舊稱（M4/M6、MV2、V2、V3/V4），第五個「γ3 群」則依區室格名另給。**群名從型名推不出來，只能查該篇表 1。**
- **驅動品系（driver line）**：讓外加基因只在選定神經元裡表現的果蠅品系。**split-GAL4** 把 GAL4 拆成兩半（AD 與 DBD），兩半都在的細胞才有作用；**LexA** 是與 GAL4 互不干擾的另一套開關。見 [[e-split-gal4]]。
- **常搭配的工具與術語**：**shibire^ts^**（升溫時暫時關掉神經元**輸出**，見 [[e-shibire-ts]]）、**CsChrimson**（照紅光讓神經元放電，見 [[e-cschrimson]]）、**dTrpA1**（升溫讓神經元放電，見 [[e-dtrpa1]]）、**GCaMP5／GCaMP6f**（遇鈣變亮的螢光蛋白，見 [[e-gcamp]]）、**OCT／MCH**（兩種常用嫌惡測試氣味）、**MVP2**（[[e-mbon-gamma1pedc]] 舊名）、**M4/6、M4β′、M6**（水平葉麩胺酸 MBON 群，見 [[e-mbon-beta2mp]]、[[e-mbon-gamma5beta2a]]）、**離體（ex vivo）**（解剖取腦置於生理液中實驗）、**T 迷宮／Fly Bowl**（二選一氣味記憶裝置／開放場運動追蹤裝置）、**連結體（connectome）**（電顯重建之神經突觸接線圖）。
- **CS+／CS−**：訓練時配了糖或電擊的氣味（CS+），與沒配的對照氣味（CS−）。
- **消退、再鞏固**：學會後再聞 CS+ 卻沒有糖或電擊，學到的反應減弱，叫消退（[[c-memory-extinction]]）；記憶被叫出來後暫時變得不穩定、再重新存好，叫再鞏固（[[c-memory-consolidation]]）。
- **PI（表現指數）**：一群果蠅在兩種氣味之間選邊換算出的分數，0 ＝沒有偏好（見 [[c-performance-index]]）。
- **許可溫度／限制溫度**：shibire^ts^ 要升到限制溫度才關掉神經元；留在許可溫度的那一組是溫度對照。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**五型乙醯膽鹼性 MBON 的細胞體群，樹突都落在垂直的 α 葉與 α′ 葉上。** 依 [[s-aso-2014-mbon-valence]] 的分群，V2 群是 **MBON-α′1、MBON-α′3ap、MBON-α′3m、MBON-α2sc、MBON-α2p3p**。依 [[s-aso-2014-mb-architecture]] 表 1 的顆數逐列加總（五列分別是 2、1、2、1、2 顆），**每半腦共 8 顆**（本庫依表 1 加總，原文沒有給群的總數）。

**本庫需要這一頁的理由有兩個，而第二個才是真正的坑。**

第一個是**它幾乎只以整群的身分出現**。庫內關於 V2 的結論——活化它推動靠近、長期記憶的讀出需要它、糖記憶的消退需要它——全部來自同時標好幾型的品系；本庫沒有任何來源只操作其中一型。[[s-aso-2014-mbon-valence]] 圖 13 自己把 V2 五型全部畫成斜線（＝「有顯著表型，但品系標多型，只容許歸給該組」）。

第二個是**「V2」這個名字在不同年代涵蓋的型數不同**。舊名 **MB-V2** 來自 Tanaka 2008，[[s-aso-2014-mb-architecture]] 表 1 只替其中三型列出這個舊名：**MBON-α2sc ＝ MB-V2α**，**MBON-α′3ap 與 MBON-α′3m ＝ MB-V2α′**（兩型共用一個舊名，並對到 Séjourné 2011）；**MBON-α′1 與 MBON-α2p3p 在表 1 沒有舊名**。所以 [[s-owald-2015-mbon-activity-behavior]] 寫「MB-V2α／MBON-α2sc 與 MB-V2α′／MBON-α′3」時講的是三型裡的兩個名字，而 [[s-aso-2014-mbon-valence]]、[[s-felsenberg-2017-re-evaluation]] 寫「V2 群」時講的是五型。**兩者不是互相牴觸的事實，而是兩套範圍不同的名字**；依本庫規則（值不同先查定義）不列為矛盾，但跨篇引用時必須指明是哪一套。

## 版本與規模（成員與標記它們的品系）

| 型 | 編號 | 每半腦顆數 | 表 1 列的舊名 | 表 1 列的品系 |
|---|---|---|---|---|
| MBON-α′1 | MBON-15 | 2 | —（無） | MB543B |
| MBON-α′3ap | MBON-16 | 1 | MB-V2α′ | MB027B、MB549C |
| MBON-α′3m | MBON-17 | 2 | MB-V2α′ | MB027B |
| MBON-α2sc | MBON-18 | 1 | MB-V2α | MB549C、MB080C、MB050B |
| MBON-α2p3p | MBON-19 | 2 | —（無） | MB542B、(MB062B) |

（全表出自 [[s-aso-2014-mb-architecture]] 表 1；括號＝弱表現、隨機表現，或只在部分 UAS 報導基因下看到。）

| 品系 | 涵蓋 | 用在哪裡 |
|---|---|---|
| **MB052B**（split-GAL4；AD R71D08／DBD R11F03） | MBON-α2sc、**(α2p3p)**、**(α′3m)**、α′3ap、α′1 | 庫內「阻斷或活化 V2 整群」幾乎都是這一條：[[s-aso-2014-mbon-valence]]、[[s-felsenberg-2017-re-evaluation]] |
| MB542B（AD R65B09／DBD R51D04） | MBON-α2p3p、(α′3m)、α′1（三型） | [[s-aso-2014-mbon-valence]] 的顏色—糖記憶篩檢 |
| MB549C（AD R71D08／DBD R49C12） | MBON-α2sc、α′3ap | [[s-aso-2014-mbon-valence]]（**僅用於 Fly Olympiad 先天行為篩檢**，未用於顏色—糖記憶） |
| MB050B（AD R65B09／DBD R11F03） | MBON-α2sc、α′1 | [[s-aso-2014-mbon-valence]]（2 h 氣味—糖記憶）；[[s-gkanias-2022-incentive-circuit]]（圖 7D 鈣成像與模型對照）；[[s-charonitakis-2026-dishabituation-circuit]]（去習慣化活化） |
| MB027B（AD R24H08／DBD R53F03） | MBON-α′3m、α′3ap | [[s-aso-2014-mbon-valence]]（24 h 酒精記憶等）；[[s-pribbenow-2022-postsynaptic-plasticity]]（氣味熟悉度理毛）；[[s-charonitakis-2026-dishabituation-circuit]]（習慣化沉默與活化） |
| R71D08-LexA、R65B09-LexA、R24H08-LexA | 依 [[s-felsenberg-2017-re-evaluation]] 延伸圖 6：分別為三型（α2sc、α′3ap、α′3m）、六型（V2 五型＋α′2）、三型（α′1、α′3ap、α′3m） | 該篇的離體光遺傳活化 |
| NP2492-GAL4 | MBON-α2sc 與 MBON-α′3（該篇寫法） | [[s-owald-2015-mbon-activity-behavior]] 的天真躲避對照 |

> **「V2 群五型一起阻斷」這句話要帶一個括號。** 依 [[s-aso-2014-mbon-valence]] 表 2，MB052B 對 **MBON-α2p3p 與 MBON-α′3m 是括號標記**，也就是弱表現、隨機表現，或只在部分報導基因下看得到；強標的只有 α2sc、α′3ap、α′1 三型。本庫 [[e-split-gal4]] 與 [[e-mbon-alpha2sc]] 已記這一點，但庫內多處仍只寫「五型」。**凡是以 MB052B 的結果推論某一型（尤其 α2p3p 與 α′3m）時，這個括號是關鍵**。
>
> ※ 推論：**Felsenberg 2017 的三條 LexA 品系，名稱正好是三條 split-GAL4 的半驅動片段**（R71D08 是 MB052B 與 MB549C 的 AD，R65B09 是 MB542B 與 MB050B 的 AD，R24H08 是 MB027B 的 AD）。把半片段單獨做成 LexA 時表現範圍會比 split 組合寬，這可以解釋為什麼 R65B09-LexA 多標到一型 α′2；但兩篇都沒有說明這層關係，本庫只記為線索。

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mb-architecture]] | 命名、顆數與形態的原始出處（表 1） | 五型的編號、顆數、推定傳遞物質（乙醯膽鹼）與舊名對照。**本篇沒有「V2 群」這個分群的功能結論** |
| [[s-aso-2014-mbon-valence]] | 三件事：(1) CsChrimson 逐條活化（MB052B 等）；(2) shibire^ts^ 阻斷篩檢；(3) **只在測驗時阻斷**的 24 小時長期嫌惡記憶 | **活化 MB052B 顯著推動「靠近」**（\*\*\*，中位數約 0.27，對照約 +0.06，※ 從圖判讀），而只標子集的品系都不顯著。**24 小時長期記憶的提取需要整群**：MB052B/Shi 約 0、對照約 −0.3（※ 從圖判讀），限制溫度 F₂,₃₃＝14.84、p < 0.0001，許可溫度 F₂,₂₄＝0.95、p＝0.40。**這是全篇唯一只在測驗時阻斷的記憶實驗**，所以結論乾淨落在「讀出」而不是「寫入」。顏色—糖記憶中 MB052B 與 MB542B 都顯著。另有兩處值得記：**2 小時氣味—糖記憶是 MB050B 顯著、涵蓋更廣的 MB052B 反而沒有表型**，圖 7 圖說因此把那兩型寫成「未解決」；**MB052B/dTrpA1 在 Fly Bowl 的活動量表型只出現在雄蠅**，作者以 presumably 推測該品系在雄蠅有雄性專一表現 |
| [[s-felsenberg-2017-re-evaluation]] | 糖獎賞記憶的再活化期間以 MB052B 驅動 shi^ts^ 阻斷；離體腦中以 R71D08-LexA 等活化 V2、同時量 MB504B 標的 PPL1 DAN 細胞體 | **消退需要 V2，再鞏固不需要**：阻斷後再聞 CS+ 的 PI 約 0.12，兩個對照的 CS+ 約 −0.12 與 −0.02（※ 從圖判讀），**是部分擋住而不是完全擋住**。V2 **不是**表現 3 小時記憶所必需（這一點讓前一條結論不能用「叫不出記憶」解釋）。活化 V2 使每隻果蠅三顆 PPL1 中的兩顆有可重複的鈣反應，**一顆升、一顆降、一顆不顯著，振幅只有約 ±0.05**；同篇圖 4c 的 γ2α′1 → MB-MV1 是約 0.03 升到約 0.72，**差一個量級**，摘要的「drive」說得比圖強（⚠️ 該頁已記）。**訓練後 V2 對 CS+ 與 CS− 的反應與假訓練組無差異**（延伸圖 4e），所以模型中「CS+ 偏向驅動 V2」那一步是靠引 Owald 2015，本篇沒有量到 |
| [[s-perisse-2016-feedforward-inhibition-toggle]] | 也把它當**對照**：以 `R71D08-GAL4` 驅動 GCaMP6f 量 V2αV2α′ 的近端軸突，同時以 CsChrimson 活化 MVP2；補充圖 S6B 另比較飢餓與餵食 | **活化 MVP2 對它幾乎沒有效果**（OCT：雙因子重複量測變異數分析〔two-way RM ANOVA〕無交互作用，p > 0.6，n ＝ 13），而同一套系統在 M4β′ 上測得出強烈抑制——所以這是有陽性對照的陰性結果。飢餓與餵食之間、LED ON 與 OFF 之間也都沒有差別（補充圖 S6B，全部 P > 0.7，n ＝ 5–13）。**解剖上卻相反**：該篇圖 3D–3F 顯示 MVP2 的末梢大量落在 V2α／V2α′ 的樹突堆內，比落在 M4/6 樹突場的還多；作者據此推測那些末梢接的是 α2 區的 DAN 或其他神經元，**未檢驗**。⚠️ 該篇圖 4B 的圖說自己列出 MCH 組交互作用 p < 0.05、「a」點 LED OFF 對 ON p ＝ 0.001（方向是反應**變大**），而圖標題與正文一律寫「no effect」 |
| [[s-owald-2015-mbon-activity-behavior]] | 把它當**對照**：以 NP2492-GAL4 阻斷 MBON-α2sc 與 MBON-α′3，看未受訓果蠅的天真氣味躲避 | **不影響 MCH 的躲避**（只做在圖 4C，**OCT 那一格沒有這一組**）。這一條的用途是證明「關掉任何 MBON 都會翻盤」不成立。該篇討論另提出一個解剖分工：垂直葉的輸出是興奮性的膽鹼能（V2、V3），水平葉的輸出是麩胺酸能、可能是抑制性的（引 Liu & Wilson 2013）。**趨近那一側由誰推動，該篇沒有答案**，而它自己的這組對照既沒有排除 V2、也沒有指認 V2 |
| [[s-felsenberg-2018-memory-extinction]] | 不操作。V2α 出現在討論中，作為「為什麼嫌惡記憶的消退只消掉三分之一到一半」的候選解釋：嫌惡學習改了多條路（KC→MVP2、KC→MBON-V2α），消退只改了 KC→M6 一處 | **這是一個可檢驗但未被檢驗的假說**：該篇沒有量 V2α 在消退後有沒有變化（本庫在該篇全文搜過這個名字，只在結果節與討論各出現一次） |
| [[s-hige-2015-individualized-mbon-tuning]] | 以 **`MB080C`** 驅動 GCaMP5（另以 `MZ160-GAL4` 做電生理），量 MBON-α2sc 等各型 MBON 的氣味調諧 | **MBON-α2sc 的跨蠅相關約 0.37，是全 17 格中最低的一格**（※ 從圖 3a 判讀的中位數；最高的蕈狀體萼部〔KC 樹突輸入區〕神經元約 0.97），也就是這一群裡至少有一型是庫內「個體化」程度最高的 MBON；在 17 型 MBON 氣味調諧兩兩相關矩陣中，它也是與他型相關係數掉到 0 上下的三列之一（另兩列為 β′2mp 與 γ4） |
| [[s-bennett-2021-rpe-model]] | 不操作。模型論文在補充討論裡引 [[s-felsenberg-2017-re-evaluation]] 圖 3，當成「PPL1 群內部不均質」的證據之一 | 論點是：光遺傳活化 V2 MBON 會分別**抑制或興奮** PPL1 群裡不同的 DAN，所以用 TH-GAL4 這類寬品系找「訓練後 DAN 反應改變」時，不同方向的變化會互相抵銷（見 [[e-th-gal4]]）|
| [[s-gkanias-2022-incentive-circuit]] | 附帶與 McCurdy 2021 同批之活體鈣成像資料（圖 7D 為 `MB050B`／`MBON-α′1`，n ＝ 9），並於附錄 2 表 1 列為模型長期型迴避 MBON（`m_av`） | 將 `MBON-α′1` 對映至模型 `m_av` 並與鈣成像曲線對照。⚠️ 該表寫 MBON-α′1 為 **3 顆**，[[s-aso-2014-mb-architecture]] 表 1 寫 **2 顆**；該表註明資料取自 McCurdy 2021 與 Aso 2014a，所以是不同普查來源的差別，依本庫規則**不列為矛盾**，引用顆數時要寫出處 |
| [[s-charonitakis-2026-dishabituation-circuit]] | **以 MBON 編號稱呼群內三型**：`MB027B` 沉默或活化 MBON 16、17（α′3ap、α′3m），`MB050B` 活化 MBON 18（α2sc）；另以 `MB543B`（標三型：15、16、17）複製 | **群內兩側互相對立**：16／17 是習慣化所需（沉默廢掉習慣化、活化天真果蠅壓低躲避），18 則促進去習慣化（活化恢復躲避）。**這是庫內第一次把 V2 群內部拆成功能相反的兩組**，而且用的是行為而非群層級的操作。但主力兩條品系（`MB027B`、`MB050B`）各標兩型、`MB543B` 標三型，沒有一型被單獨操作 |
| [[s-wang-2026-sp-convergence-divergence]] | 在上原腦下游細胞型 **SIP015**（每半腦 4–6 顆）的輸入清單裡點名乙醯膽鹼性的 MBON12（γ2α′1）、MBON13（α′2）、MBON14（α3）及 V2 群五型中的 **3 型**（MBON17＝α′3m、MBON18＝α2sc、MBON19＝α2p3p；不含 α′1 與 α′3ap） | SIP015 同時收上述垂直葉膽鹼性 MBON 與水平葉麩胺酸性 MBON01／02／03（M4/6 群），展現相反價值 MBON 在下游的結構匯聚。⚠️ 純連結體（電顯接線圖）分析，沒有功能驗證 |

數值見 [[numbers]]。

## 已知的問題

1. **庫內沒有任何「只行為操作 V2 群中單一型」的來源。**（單型成像／電生理已有，如 [[e-mbon-alpha2sc]] 的 `MB080C`／`MZ160-GAL4`。）所有行為活化與阻斷結論都是群層級，而且阻斷用的品系（MB052B）與活化用的品系（R71D08-LexA 等）涵蓋的子型不一樣。[[s-felsenberg-2017-re-evaluation]] 自己的結論只能寫到「V2 群中的某些型能影響 PPL1」（※ 推論，見該頁）。
2. **「五型」裡有兩型是括號標記。** 見上面的但書。寫「阻斷 V2 群五型」不算錯（原文表 2 確實列了五型），但推論到 α2p3p 或 α′3m 時就會踩到這個括號。
3. **一個涵蓋更廣的品系反而沒有表型。** [[s-aso-2014-mbon-valence]] 的 2 小時氣味—糖記憶裡 MB050B（α2sc＋α′1）顯著、MB052B（含這兩型再加其他型）沒有。可能是表現量差異，也可能是 MB052B 多標的型別作用互相抵消；**論文沒有分辨，也因此把那一格寫成「未解決」**。這是本庫少數「標得更多卻看不到效果」的實例，引用 V2 的任何陽性結果時要並列它。
4. **「V2 驅動懲罰 DAN」的效果量小，而且方向不一致。** 三顆 PPL1 細胞一升、一降、一不顯著，振幅約 ±0.05；[[s-bennett-2021-rpe-model]] 正是拿這個不一致去論證「寬品系會抵銷」。把 [[s-felsenberg-2017-re-evaluation]] 的摘要用語（drive）照抄進主題頁，會讓讀者以為方向是一致的。
5. **模型裡最關鍵的那一步沒有被量到。** 「再聞 CS+ 時整個 MBON 網路偏向 V2」依賴 Owald 2015 的另一側結果；而 [[s-felsenberg-2017-re-evaluation]] 自己成像時 V2 對 CS+ 與 CS− 沒有差別（延伸圖 4e，正文承認 "we detected no obvious change"）。**所以 V2 這一群在本庫裡有行為上的必要性，卻沒有生理上的選擇性訊號。**
6. **同一格裡兩型 MBON 走相反的路，沒有人交代怎麼分開。** α′1 這一格既在 V2 群名下（走消退），也屬於 MBON-γ2α′1 的樹突範圍（走再鞏固，見 [[e-mbon-gamma2alpha1]]）；[[s-felsenberg-2017-re-evaluation]] 沒有討論兩者如何不互相干擾（該頁限制）。注意 **MBON-α′1 與 MBON-γ2α′1 是兩型**：後者並寫兩格名，表示樹突跨 γ2 與 α′1。
7. **⚠️ [[s-felsenberg-2017-re-evaluation]] 延伸圖 4f 的圖說把 DAN 的品系寫成 MB052B-GAL4**，而 MB052B 依該篇延伸圖 6j 標的是 V2 MBON（單篇自身不一致，實際用了哪一條：？待查）。
8. **尚未涵蓋逆風導航與動機競爭作業。** 庫內對 V2 的行為操作涵蓋 T 迷宮嗅覺記憶／習慣化、顏色記憶、無氣味光偏好、Fly Bowl／Fly Olympiad 運動、Y 迷宮酒精記憶、沾粉塵理毛熟悉度（[[s-pribbenow-2022-postsynaptic-plasticity]] `MB027B`）與熱痛逃逸（[[s-yang-2026-dan-mbon-nociception-escape]] 預印本），但在逆風移動（[[s-aso-2023-upwind-neurons]]）與動機競爭（[[s-jovanoski-2023-reward-seeking-despite-punishment]]）這類較新讀數上的角色，庫內仍無資料：？待查。

## 相關

- 成員：[[e-mbon-alpha2sc]]、[[e-mbon-alpha3]]（屬 V3，常被並列）、[[e-mbon]]
- 其他細胞體群的代表頁：[[e-mbon-gamma5beta2a]]、[[e-mbon-beta2mp]]（M4/M6 群）、[[e-mbon-gamma2alpha1]]（V3/V4 群）、[[e-mbon-gamma1pedc]]（γ3 群）、[[e-mbon-alpha1]]
- 下游的教學訊號：[[e-ppl1-alpha2alpha2]]、[[e-ppl1-alpha3]]、[[e-ppl1-gamma1pedc]]、[[e-mb504b]]
- 品系：[[e-split-gal4]]、[[e-mb099c]]；工具：[[e-shibire-ts]]、[[e-cschrimson]]、[[e-dtrpa1]]、[[e-gcamp]]
- 概念：[[c-mb-compartment]]、[[c-memory-extinction]]、[[c-memory-consolidation]]、[[c-acquisition-vs-retrieval]]、[[c-valence-coding]]、[[c-performance-index]]、[[c-prediction-error]]
- 主題：[[t-memory-updating]]、[[t-mbon-dan-feedback]]、[[t-mbon-to-action]]、[[t-stereotypy-to-individualization]]
- 來源：[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-owald-2015-mbon-activity-behavior]]、[[s-hige-2015-individualized-mbon-tuning]]、[[s-perisse-2016-feedforward-inhibition-toggle]]、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-bennett-2021-rpe-model]]、[[s-gkanias-2022-incentive-circuit]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-charonitakis-2026-dishabituation-circuit]]、[[s-wang-2026-sp-convergence-divergence]]、[[s-yang-2026-dan-mbon-nociception-escape]]
- 待開頁面：`e-mbon-alpha-prime-3`（α′3ap 與 α′3m 兩型共用舊名 MB-V2α′）、`e-mbon-alpha2p3p`、`e-mbon-alpha-prime-1`、`e-mb052b`、`e-mbon-v3-v4-cluster`
