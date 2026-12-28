---
title: OK107-GAL4 驅動品系（OK107-GAL4）
created: 2026-11-13
updated: 2026-12-26
tags: [entity, active, cross-domain]
confidence: medium
---

# OK107-GAL4 驅動品系（OK107-GAL4）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **驅動品系（driver line）**：讓外加基因只在選定神經元表現的果蠅品系。GAL4 與 LexA 是兩套互不干擾的開關；split-GAL4 把 GAL4 拆成兩半，兩半都在的細胞才有作用（[[e-split-gal4]]）。基因型寫「GAL4>UAS-X」表示由該 GAL4 驅動 X。
- **蕈狀體（mushroom body）、KC、葉、區室**：果蠅腦中把氣味和好壞經驗連起來的構造（[[e-mushroom-body]]）。代表氣味的 Kenyon 細胞（KC，[[e-kenyon-cell]]）把軸突成束排成 α、α′、β、β′、γ 幾條「葉」，每條葉沿長度切成一格一格的「區室」（[[c-mb-compartment]]）。KC 分三類：α/β、α′/β′、γ。
- **DAN、MBON**：送出獎賞或懲罰訊號的多巴胺神經元；讀出 KC 訊號、推動果蠅靠近或走開的蕈狀體輸出神經元。
- **IPCs（insulin-producing cells）**：製造胰島素的細胞，不屬於蕈狀體。
- **感測器**：GCaMP 遇鈣變亮（[[e-gcamp]]）；EPAC 量 cAMP（[[e-epac-camp-sensor]]）；GRAB_DA1m 量細胞外多巴胺；ER-GCaMP6-210 放在內質網腔內，變暗代表內質網放出鈣。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值。

## 是什麼

**OK107-GAL4 是庫內各篇用來代表「全部 Kenyon 細胞」的 GAL4 驅動品系。** 庫內**十一篇**用到它（2026-12-08 由「六篇」更正為十篇，2026-12-09 收 Honegger 2011 後再加一篇，下表逐列數過）：**九篇**把它當成把感測器或效應基因送進 KC 的工具（Dylla 2017、Handler 2019、Kaldun 2025、Ofstad 2011、Matsuno 2026、Caron 2013、Barnstedt 2016、Chan 2026、**Honegger 2011**），一篇只拿它當「這裡是蕈狀體、是全部的葉」的解剖地標（Mao 2009），一篇在方法的驅動品系清單中列出它、但沒有指明用在哪一個實驗（Pribbenow 2022）。它是一般的 GAL4，不是 split-GAL4。來源編號只有 [[s-kaldun-2025-dop1r2-memory-phases]] 寫出：京都 DGGR_106098。

它標到多少顆 KC、是否涵蓋全部三類 KC，**十一篇沒有一篇給出數字**：？待查。[[s-honegger-2011-sparse-coding-population]] 的寫法最接近——它引 Lee et al. 1999 與 Aso et al. 2009 說 OK107「essentially all KCs」，並在同一句裡給出蕈狀體約 2,000 顆 KC 這個分母，但**沒有量 OK107 自己標到幾顆**。庫內另外三個 KC 驅動品系是 [[e-c739-gal4]]（α/β）、[[e-c305a-gal4]]（α′/β′）、[[e-238y-gal4]]（三類 KC），可與它對照。

## 版本與規模（庫內各篇的用量）

| 來源 | 標到的細胞（該頁寫法） | 搭配的效應基因／感測器 |
|---|---|---|
| **Honegger 2011** | 原文逐字 "essentially all KCs"（引 Lee 1999、Aso 2009），未給顆數 | UAS-GCaMP3（[[e-gcamp]]）；全部實驗均為 F1 雌性雜合子，羽化後 2–5 天 |
| Kaldun 2025 | 全蕈狀體 | 20×UAS-FLP<sup>G5.PEST</sup>（BL 55807），在 Dop1R2<sup>cko</sup> 背景下切除多巴胺受體 |
| Dylla 2017 | 全部 KC | UAS-GCaMP3（子代稱 OK107>GCaMP3） |
| Handler 2019 | KC 軸突 | EPAC（cAMP，FRET）、ER-GCaMP6-210（內質網鈣）、GRAB_DA1m（多巴胺） |
| Pribbenow 2022 | KC | 該頁只在驅動品系清單中列出，未寫搭配哪一個效應基因：？待查 |
| Mao 2009 | 全部 KC | UAS-mCD8::GFP（當作「哪一葉」的地標，與抗 TH 疊圖） |
| Ofstad 2011 | 蕈狀體內在神經元（原文 mushroom body intrinsic neurons），未寫涵蓋哪幾類 KC | UAS-Kir2.1（配 tubP-GAL80<sup>ts</sup> 限成蟲期） |

## 庫內誰用了它

| 來源 | 用來做什麼 | 得到什麼 |
|---|---|---|
| [[s-lin-2014-apl-sparse-decorrelation]] | 驅動 TeTx 或失活 TeTx 阻斷全部 KC 的輸出，**配 `tubP-GAL80^ts^` 限制在成蟲期**；並以 `mb247-LexA>GAL80` 把 KC 從它的表現範圍裡減掉當對照 | α 葉反應（※ 本庫從圖 1c 判讀，四根柱共用 0–2.0 縱軸）：**左半**是 TeTx **1.19** 對失活 TeTx **0.15**；**右半是另一組果蠅**——`mb247-LexA>GAL80` 把 KC 減掉後 **0.60**，不減掉 **1.79**。加 GAL80 把效果壓掉約三分之二，**而論文的用字是「abolished（消除）」**。⚠️ **本庫稽核：0.60 仍是失活對照的約 4 倍，而論文沒有做「GAL80 ＋ 失活 TeTx」這一組**，所以無法判斷殘餘是否等於基線（見該來源頁圖 1 解讀 2）。論文另記成蟲期誘導的表現樣式與 Aso 2009 報告的 `OK107` 樣式相符（圖 1f） |
| [[s-honegger-2011-sparse-coding-population]] | **庫內唯一一篇用它做族群層級鈣造影的來源。** 驅動 GCaMP3 到全部 KC，雙光子一次拍一個切面上約 100 顆**細胞體**，量氣味引起的反應比例與空間排列 | 單體氣味平均約 5% 的 KC 可靠反應（8 隻、933 顆）；有反應的細胞在細胞體層沒有空間群集。**本篇是庫內唯一說明為什麼要用泛 KC 品系的來源**——它要一次看到盡量多的細胞體，而細胞體層是個盤狀排列，泛 KC 標記加上頭前傾的擺位才拍得到約 5% 的族群 |
| [[s-kaldun-2025-dop1r2-memory-phases]] | 在整個蕈狀體切除 Dop1R2（[[e-dopamine-receptor]]），並以抗 HA 染色驗證剪除系統 | 訓練後立刻測不受影響；2 小時記憶嫌惡由三組對照均值約 38.7 降到約 18、獎賞約 46.5 → 26.5；24 小時嫌惡約 54.5 → 11、獎賞約 45.7 → 8（皆 ※ 從圖判讀，各組 N＝12）。染色：y w 對照只有背景、Dop1R2<sup>cko</sup> 腦整個蕈狀體都亮、OK107 剪除後訊號消失（圖 1D–F） |
| [[s-dylla-2017-trace-conditioning-dan-plasticity]] | 在 KC 表現 GCaMP3，痕跡制約期間做鈣成像，與 TH-GAL4 標的 DAN（[[e-th-gal4]]）對照 | KC 對 CS 的反應只在 β′1、β′2 與 junction 相對減弱（第 10 回合差值 −0.09、−0.10、−0.17），γ 葉無顯著差異；KC 對電擊幾乎沒有反應（約 0.1） |
| [[s-handler-2019-dopamine-receptor-timing]] | 在 KC 軸突表現三種感測器，量 γ4/γ5 區室在順向與逆向配對下的第二傳訊者 | cAMP 在六個 ISI 全部顯著大於零（−6 至 +6 s，ΔR/R 約 0.067–0.15）；內質網鈣只在 −1.2 s 與 +0.5 s 顯著（※ 從圖判讀，見 [[c-cs-us-timing]]） |
| [[s-mao-2009-dopaminergic-neuron-types]] | 標出全部 KC 的位置，與抗 TH 染色疊圖（圖 4D） | 作為四個「哪一葉」地標中涵蓋最廣的一個，用來判定多巴胺末梢落在哪一葉 |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | 該頁列在 KC 的驅動品系中（與 R13F02-GAL4 並列） | 該頁沒有指明它用在哪一個實驗：？待查 |
| [[s-ofstad-2011-visual-place-learning]] | 與另外三條蕈狀體 GAL4 品系（R9A11、R10B08、R67B04）並列，用 [[e-kir2-1]] 靜音蕈狀體內在神經元，測視覺位置學習 | **對位置學習沒有顯著影響。但本篇只在正文列出 OK107 的名字，沒有引任何圖、沒有給 n，也沒有說它是在哪一組實驗裡測的**——圖 4g 的七條品系裡沒有它。本庫無法檢查這一組的任何數值：？待查 |
| [[s-matsuno-2026-age-related-memory-generalization]] | 在 13 條驅動品系的 *klg* 敲低篩選中當成蕈狀體的代表之一（圖 3A；另有 c309、MB247） | **陰性結果：三條蕈狀體品系敲低 *klg* 都不影響 24 小時記憶**，而星形膠（Eaat1、Alrm）、多巴胺（TH、MB060B）與麩胺酸（vGlut1）品系都顯著。該篇據此把 Klg 的作用放在膠細胞與神經元之間的溝通上。**值得注意的是這張篩選圖完全沒有碰到該篇最後一段的結論**（記憶痕跡細胞上的 Dop2R，而那些細胞就在蕈狀體） |
| [[s-caron-2013-random-convergence]] | 驅動 `UAS-GCaMP3` ×2，用於功能驗證（n ＝ 10）：刺激單一嗅小球後在萼部找出亮起來的微小球 | 這裡用它的理由是「KC 專一」而且**涵蓋廣**——要在萼部看到任何一顆被活化的 KC 爪，驅動品系必須標到大部分 KC。該篇沒有報告它在各類 KC 的涵蓋率（`？待查`），而同篇的主資料集改用泛神經元品系加 PA-GFP 逐顆標記，不經 OK107 |
| [[s-barnstedt-2016-kc-cholinergic]] | 在 KC 裡驅動 ChAT^RNAi^、VAChT^RNAi^（以及 GAD、vGAT、vGlut 的 RNAi），做抗體定量與 3 分鐘嫌惡記憶 | anti-ChAT 與 anti-VAChT 訊號顯著下降；兩種 RNAi 的記憶都變差但**只是部分缺陷**（剩約 58% 與 68%，本庫換算）。GAD／vGAT／vGlut 的 RNAi 記憶與對照無法區分（圖 S2B，本庫未取得） |
| [[s-chan-2026-biased-connectivity-categorization]] | **全部三型 KC**（該頁寫 "all KCs"），用來與三條分型品系對照 | `UAS-GCaMP6f` ＋ `UAS-NLS-mCherry`；5 隻果蠅，每隻錄到 140–240 顆細胞體 |
| [[s-iijima-2004-abeta-drosophila-ad]] | 在蕈狀體優先表現人類 `UAS-Aβ42`，檢驗 45 天齡 Kenyon 細胞層神經退化空泡（圖 5I） | 僅附 45 天齡單張定性共軛焦圖（其餘年齡與對照標 `data not shown`），且**未用 OK107 做任何嗅覺學習測試** |
| [[s-welch-2026-k394-tubulin-tau-mb]] | 在蕈狀體過量表現野生型 `UAS-αTub84B`（救援 `K394R`）、`UAS-HDAC6` 或 `UAS-tau::HA`（BDSC #854），檢驗 0–2 日齡雄腦 β 葉中線越線與畸形（Figs. 1e–f, 2, 4） | 野生型 `αTub84B` 將 `K394R` 完全越線由約 35% 壓回 <10%（*P* = 0.488）；`HDAC6 O/E` 誘發較弱越線；`tau O/E + K394R` 造成 91% 異常 β 葉。⚠️ 全篇過量表現組皆缺 `OK107/+` 與 `UAS/+` 單親本對照 |
| [[s-toppe-2026-mb-autophagy-prescale]] | 驅動 `UAS-Atg5-RNAi`（BDSC #34899）做 10 日齡雌腦全腦無標記蛋白體、頭部 RNA-seq、全腦 `Ref(2)P` 染色與雌雄壽命（Figs. 3C–D, 5–7） | 全腦檢出 ~3,500 蛋白（471 升／172 降）與廣泛非細胞自主 `Ref(2)P` 堆積；但壽命上 `ok107 > Atg5-RNAi` 雌雄皆短命於 `UAS-Atg5-RNAi/+` 對照（僅更專一的 `vt30559` 雄蠅延壽），且蛋白體與 RNA-seq 皆缺 `UAS/+` 對照 |
| [[s-martinez-cordera-2025-sucrose-preference-memory]] | 在 [[e-dumb2]]（`Dop1R1`）突變背景驅動內源 UAS 補回多巴胺 D1 受體（`dumb²/dumb²; OK107/+`），測 3 min 30:30 預暴露後 4:4 蔗糖偏好強化（Fig. 5） | 救援組由 Naive 25.41% 升至 Exp 41.44%（*p* = 0.0104，與 `OK107/+` 對照 26.07% → 43.53% 相當）；惟未檢定救援 Exp vs 突變 Exp 跨組差異，且未用 `Gal80^ts` 排除發育期或非蕈狀體表現 |
| [[s-keret-2025-scz-screen-mmp-mb-remodeling]] | 神經元側 RNAi 篩選 29 個思覺失調症同源基因（搭配獨立 `R71G10-QF2 > QUAS-mtdT:3xHA` 標記成蟲 γ-KC）及單／雙敲 `Mmp1`/`Mmp2`（BDSC #854，Figs. 2, 4, 5） | 29 個基因中 4 致死、11 修剪缺陷、1 形態異常、13 WT-like；`Mmp2` RNAi（BL#61309）顯著受損（7/10, *P* = 0.009），`Mmp1` RNAi 未達顯著（6/10, *P* = 0.289），且所有組合皆顯著輕於全膠細胞 `Repo-Gal4` 敲降；⚠️ 第二條 VDRC `Mmp2` RNAi 在 `OK107` 下陰性（Fig S6C），對照 `luciferase` RNAi 亦僅 9/12 完全野生型 |
| [[s-hawley-2025-hdac4-oligomerization-condensation]] | 搭配 [[e-gal80ts]] 於成蟲期（30 °C 72 h）或全程（25 °C／18 °C 活體成像）驅動 `UAS-HDAC4` 寡聚化突變體、鎖核 `3SA` 變體、`MEF2-RNAi` 與 `Aβ42` 對照，定量 Kenyon 細胞核內凝聚體數、尺寸、動態移動與 FSB/THT 類澱粉染色（BDSC #854，Figs. 2, 3, 7） | 寡聚化突變 `F65A`/`9QA`/`9QAΔQ` 顯著減少核內凝聚體、`S69F` 幾乎倍增；`HDAC4^WT-GFP` 100 s 內 137/174 具動態移動、3 次融合，FSB/THT 陰性（`Aβ42` 陽性）；⚠️ 本篇全部蕈狀體 β 葉融合發育表型卻改由全神經元 `elav-GAL4` 驅動，未以 `OK107` 測試 β 葉融合 |

數值見 [[numbers]]。

## 已知的問題

- **它不只標到 KC。** [[s-dylla-2017-trace-conditioning-dan-plasticity]] 指出 OK107 也標到 IPCs（製造胰島素的細胞，不屬蕈狀體）。該篇 KC 的成像表因此多出 IPCs 一列，而 IPCs 第 5 回合的差值 0.35 是全表最大（不顯著）。**這一格不是 KC，不應混入「KC 的可塑性」。**
- **「全部 KC」沒有被量化。** 六篇都沒有寫它標到幾顆、三類 KC 是否都涵蓋：？待查。
- **陰性結果的前提只在這一組被驗證。** [[s-kaldun-2025-dop1r2-memory-phases]] 的抗 HA 染色只做了 OK107 這一組，三個分葉品系（5HTR1B、c739、c305a）沒有對應的染色。反過來說，OK107 是該篇唯一有染色證據支持「真的剪掉了」的品系。
- **同一篇裡取用 KC 的品系不只一個。** [[s-pribbenow-2022-postsynaptic-plasticity]] 同時列了 R13F02-GAL4 與 OK107-GAL4；該篇沒有比較兩者標到的細胞是否相同：？待查。
- **Dylla 2017 的 KC 組沒有 mb247-DsRed 地標。** 該篇 DAN 組以 DsRed 做移動校正，OK107>GCaMP3 的 KC 組沒有帶這個轉殖基因，移動校正怎麼做該篇沒有交代：？待查。

## 相關

- 細胞：[[e-kenyon-cell]]、[[e-mushroom-body]]
- 其他 KC 品系：[[e-c739-gal4]]（α/β）、[[e-238y-gal4]]（三類 KC）、[[e-c305a-gal4]]（α′/β′）；品系原理見 [[e-split-gal4]]
- 工具：[[e-gcamp]]、[[e-epac-camp-sensor]]、[[e-dopamine-receptor]]、[[e-kir2-1]]、[[e-gal80ts]]
- 概念：[[c-mb-compartment]]、[[c-cs-us-timing]]、[[c-coincidence-detection]]
- 來源：[[s-kaldun-2025-dop1r2-memory-phases]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-mao-2009-dopaminergic-neuron-types]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-ofstad-2011-visual-place-learning]]、[[s-matsuno-2026-age-related-memory-generalization]]、[[s-caron-2013-random-convergence]]
- 待開頁面：[[e-r13f02]]、`e-mb247-dsred`、`e-5htr1b-gal4`、`e-grab-da`
