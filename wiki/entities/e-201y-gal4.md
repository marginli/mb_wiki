---
title: 201Y-GAL4 驅動品系（201Y-GAL4）
created: 2026-12-27
updated: 2026-12-27
tags: [entity, active, cross-domain]
confidence: high
---

# 201Y-GAL4 驅動品系（201Y-GAL4）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **驅動品系（driver line）**：讓外加基因只在選定神經元表現的果蠅品系，基因型寫「GAL4 > UAS-X」表示由該 GAL4 驅動 X。
- **蕈狀體葉部（γ、α′/β′、α/β）**：果蠅蕈狀體（[[e-mushroom-body]]）內三類 [[e-kenyon-cell]]（KC）軸突投射而成的區域；γ 葉最早於幼蟲期誕生並於變態期修剪重塑，α/β 葉最晚於蛹期誕生。

## 是什麼

**`201Y-GAL4`（BDSC #4440）是果蠅蕈狀體研究中最常用的 γ 葉 Kenyon 細胞驅動品系（同時於成蟲期亦標記部分 α/β core 軸突），橫跨幼蟲學習、變態期軸突重塑與成蟲視覺／水獎賞／求偶記憶等多個子領域。** 它是一般型 GAL4（非 split-GAL4），因此在表現範圍上既涵蓋幼蟲與成蟲 γ 神經元，也會在成蟲期延伸至 α/β core（以及少數蕈狀體外細胞）；當實驗需要嚴格區分 γ 葉與 α/β 葉時，常須與更專一的 split-GAL4（如 `MB009B`）或雙標抗體（抗 FasII、抗 Dlp）對照使用。

本庫目前共 **八篇** 來源實際使用 `201Y-GAL4`。

## 庫內誰用了它

| 來源 | 時期與標的寫法 | 用來做什麼 | 得到什麼 |
|---|---|---|---|
| [[s-wu-2007-ellipsoid-body-nmdar-ltm]] | 成蟲蕈狀體分葉（補充圖） | 驅動 `dsNR1`/`dsNR2` 測試蕈狀體 NMDAR 敲低對 3 h MTM 之影響（與 [[e-ok107-gal4]]、[[e-c739-gal4]] 並列） | 該組數據位於未取得之補充圖，標 `？待查` |
| [[s-vogt-2014-shared-visual-olfactory-circuits]] | 成蟲 α/β 與 γ 葉（原文未細分寫 `core`） | 驅動 `UAS-shi^ts` 做未分段即時阻斷比較視覺與嗅覺記憶（圖 5A 含 `MB247-GAL80` 救援排除 MB 外表現；圖 6A–B），並於**圖 8** 拆開訓練期與測驗期測 30–40 min 記憶 | 未分段阻斷同時損害視覺與嗅覺記憶（`shi/201y` 感覺對照正常，且可被 `MB247-GAL80` 救回）；惟**圖 8** 訓練期阻斷未見顯著受損，與標記範圍重疊的 [[e-mb247-gal4]] 相反（作者稱 `201Y` 標較小群 KC 但未量化顆數） |
| [[s-lin-2014-water-reward-thirsty-drosophila]] | 成蟲 γ 葉（＋α/β core） | **僅用於 `dumb` 突變背景回補 `UAS-DopR1`**（Fig. 2b；該篇未用 `201Y` 阻斷輸出），測試 γ 葉回補是否救回口渴果蠅水獎賞記憶 | `201Y > DopR1` 救回水獎賞記憶（與對照無顯著差異，*P* > 0.38，n ≥ 8），配合 `c739`、`c305a` 等分葉品系支持水獎賞記憶主要依賴 γ 葉多巴胺訊號 |
| [[s-qi-2025-dan-c1-d2r-larval-learning]] | 三齡幼蟲蕈狀體神經元（MBN） | (1) 驅動 **`UAS-D2R-miR`**（microRNA，非 RNAi）敲低幼蟲 MBN 多巴胺 D2 受體（Fig. 6a）；(2) 驅動 **`UAS-ChR2`** 於訓練期藍光活化 MBN（Fig. 6b–d） | 兩種操弄均同時損害幼蟲奎寧嫌惡與蔗糖趨向學習（相對於 `DAN-c1` 敲低僅損嫌惡學習），支持該篇「雙重煞車」假說 |
| [[s-de-queiroz-2025-axonal-rna-ltm]] | 成蟲 γ 葉（無 `Gal80^ts`） | (1) 標記 γ 軸突做全腦 smFISH（Fig. 2）；(2) 驅動 `Flag-Imp` 做 γ 葉 RIP-chip 鑑定 242 種 RNA 及 *eIF4A* smFISH（Fig. 3A/C）；(3) 驅動四種 `gfp-3′UTR` 報告品系測軸突定位（Fig. 4C）；(4) 於 `imp-ΔPLD` 突變背景驅動 `UAS-gfp-imp` 救援 24 h 求偶 LTM（Fig. 7C） | 確認 Imp 結合與 3′UTR 驅動 γ 軸突定位；Fig. 7C 救援組約 0.17 顯著高於突變背景 `imp-ΔPLD; 201Y-Gal4/+`（約 0.04，`p = 0.0389`），但對 `imp-ΔPLD; UAS-gfp-imp/+`（約 0.08）實為 `p = 0.1547`（ns，原圖誤標 `*`），且無 `Gal80^ts` 無法排除發育期效應 |
| [[s-chung-2026-e93-kc-identity]] | 幼蟲／成蟲 γ KC | 以 `GAL4-201Y > E93(EP)` 於 γ 細胞**異位過量表現 `E93`**（Fig. 3C–D），測試 `E93` 改變細胞身分之充分性 | 異位表現 `E93` 足以在部分 γ 細胞開啟晚生 α/β 專一標記 `70F05-LexA` 並伴隨軸突形態異常 |
| [[s-welch-2026-k394-tubulin-tau-mb]] | 晚三齡幼蟲與 0–2 d 成蟲（僅雄腦）γ 葉（BDSC #4440） | 驅動 `UAS-mCD8::GFP` 復染抗 Trio，檢驗 `αTub84B^K394R` 突變株 γ 葉是否越過中線（Fig. 3c–d） | 晚三齡幼蟲（n = 21）與成蟲（n = 26）均 **0%** γ 葉越線（配合 `c305a-GAL4` 測 α′/β′ 葉亦 0%，支持 `K394R` 越線專一發生於 β 葉） |
| [[s-perron-2026-orion-draper-mb-remodeling]] | L3 幼蟲、6 h APF 蛹期與 7 d 成蟲 γ 神經元（＋α/β core） | 驅動 `mCD8-GFP` 追蹤 `orion`/`drpr` 突變株 γ 軸突修剪（Fig. 1），並驅動膜錨定 `UAS-orion-CD2` 與 `UAS-drpr` 做 L3 招募與 6 h APF 滴定救援（Figs. 2–3） | 確立 `drpr^indel3` 100% 未修剪（n = 36）與軸突端 Orion-CD2 誘發 100% 無頭背葉、受 `drpr^indel3`（100%）與 `UAS-drpr`（約 62%）救回 |

## 已知的問題與使用陷阱

1. **成蟲期同時標記 γ 葉與 α/β core，不能簡化為「純 γ 葉」：** [[s-perron-2026-orion-draper-mb-remodeling]] 圖 1A–E 以星號標出 `201Y-GAL4` 在成蟲亦標記 α/β core 軸突，[[s-vogt-2014-shared-visual-olfactory-circuits]] 亦指出其與 [[e-mb247-gal4]] 在圖 8 訓練期阻斷給出相反結果而未量化兩者實際標記的 KC 顆數（`？待查`）。
2. **無 `Gal80^ts` 時從幼蟲一路表現到成蟲：** 在成蟲記憶救援或操弄實驗（如 [[s-de-queiroz-2025-axonal-rna-ltm]]）若未搭配 [[e-gal80ts]]，無法排除幼蟲／蛹期 γ 軸突重塑階段的發育效應。
3. **與特定突變背景交互時可能出現螢光訊號減弱：** [[s-perron-2026-orion-draper-mb-remodeling]] 報告 `201Y-GAL4-GFP; drpr^indel3` 的 GFP 訊號因不明原因偏弱、對 `drpr^Δ5` 弱表型檢出率（15%）亦低於抗 Dlp 染色（28%）。

## 相關

- 細胞：[[e-kenyon-cell]]、[[e-mushroom-body]]
- 其他 KC 驅動品系：[[e-ok107-gal4]]、[[e-mb247-gal4]]、[[e-c739-gal4]]、[[e-c305a-gal4]]、[[e-238y-gal4]]
- 工具：[[e-shibire-ts]]、[[e-gal80ts]]
- 來源：[[s-wu-2007-ellipsoid-body-nmdar-ltm]]、[[s-vogt-2014-shared-visual-olfactory-circuits]]、[[s-lin-2014-water-reward-thirsty-drosophila]]、[[s-qi-2025-dan-c1-d2r-larval-learning]]、[[s-de-queiroz-2025-axonal-rna-ltm]]、[[s-chung-2026-e93-kc-identity]]、[[s-welch-2026-k394-tubulin-tau-mb]]、[[s-perron-2026-orion-draper-mb-remodeling]]
- 待開頁面：`e-mb009b`
