---
title: GH146-GAL4 驅動品系（GH146-GAL4）
created: 2026-12-27
updated: 2026-12-27
tags: [entity, active, cross-domain]
confidence: high
---

# GH146-GAL4 驅動品系（GH146-GAL4）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **驅動品系（driver line）**：讓外加基因只在選定神經元表現的果蠅品系。GAL4、LexA 與 Flp 是可搭配或交集使用的遺傳開關系統；基因型寫「GAL4 > UAS-X」表示由該 GAL4 驅動 X。
- **投射神經元（PN）與嗅葉（antennal lobe）**：將氣味訊號由嗅葉嗅小球送往蕈狀體萼部與側角的第二級嗅覺神經元（[[e-projection-neuron]]）。
- **APL 神經元**：每半腦僅一顆、覆蓋整個蕈狀體的抑制性前配對側神經元（[[e-apl-neuron]]）。

## 是什麼

**`GH146-GAL4` 是果蠅嗅覺與記憶研究中最常被用來標記嗅葉[[e-projection-neuron]]（PN）的經典驅動品系（另有延伸衍生的 `GH146-FLP` 與 `LexA::GAD-GH146` 版本）。** 然而，它在蕈狀體迴路裡有一個必須時刻提防的關鍵特性：**除了標記約 60% 投射神經元（且包含約 6 顆 GABA 性抑制型 PN）之外，`GH146` 還會穩定標記抑制性前配對側神經元 [[e-apl-neuron]]**。這個「同時標 PN 又標 APL」的雙重身分，使不同研究對它採取截然相反的利用方式：

- **作 PN 工具使用時**：必須防範 APL 脫靶混淆（例如 [[s-tamura-2010-pqbp1-pn-acquisition]] 另以不標記 APL 的 `NP225-GAL4` 交叉驗證）；
- **作 APL 工具使用時**：反過來利用它標記 APL 的特性，或與 `NP2631-GAL4` 做隨機交集（`NP2631-GAL4 ∩ GH146-FLP`），把表現範圍精準收斂到單顆 APL（[[s-lin-2014-apl-sparse-decorrelation]]、[[s-bergmann-2026-conflicting-adaptations-kc-apl]]）。

本庫目前共 **十篇** 來源實際使用 `GH146`（含 `GH146-GAL4`、`GH146-FLP` 與 `LexA::GAD-GH146`）。

## 庫內誰用了它

| 來源 | 版本與標的 | 用來做什麼 | 得到什麼 |
|---|---|---|---|
| [[s-tomchik-2009-camp-dynamics]] | `GH146-GAL4`（PN） | 驅動 `UAS-epac1-camps`（[[e-epac-camp-sensor]]），浴灌多巴胺與章魚胺量嗅葉 PN 樹突與萼部 PN 軸突 cAMP | 確立嗅葉 PN 樹突與萼部軸突均對多巴胺／章魚胺呈劑量依賴 cAMP 上升（Fig. 4，n = 5） |
| [[s-tamura-2010-pqbp1-pn-acquisition]] | `GH146-GAL4` 與 `LexA::GAD-GH146`（PN） | (1) 驅動 `mCD8-GFP` 檢驗 `dPQBP1` 突變株 PN 形態與嗅葉 GFP 強度；(2) 與內源 `GAL4Δ > lacZ` 共染確認表現；(3) 驅動 `UAS-ds-dPQBP1` 敲低測 0 h 學習與氣味趨避（並以不標 APL 的 `NP225` 交叉驗證） | `dPQBP1` 突變株嗅葉 GFP 強度降 34%（0.66 vs 1.00；惟方法寫每組 n=3、正文寫 n=3 vs 6）；`GH146/RNAi` 0 h PI 由約 70 降至約 42（`*p < 0.01`，n = 6），與 `NP225/RNAi` 一致且氣味趨避正常 |
| [[s-caron-2013-random-convergence]] | `GH146-GAL4`（大部分 PN） | 在 200 顆主資料集之後 100 顆（`Fruitless-GAL4 > UAS-C3PA` 補 γ KC）批次中，輔助辨識染到的嗅小球（依位置、形狀、PN 胞體與 `GH146` 陽性與否判定） | 作為後 100 顆 γ KC 連結取樣的嗅小球解剖定位地標（前 100 顆則由泛神經元 `synaptobrevin-GAL4` 完成） |
| [[s-lin-2014-apl-sparse-decorrelation]] | `GH146-FLP`（與 `NP2631-GAL4` 交集標 APL）與 `GH146-GAL4` | (1) `NP2631-GAL4 ∩ GH146-FLP` 配 `tubP-FRT-GAL80-FRT` 隨機單／雙側標記 APL，執行阻斷（`shi^ts`／TeTx）、活化（`dTRPA1`，Fig. 4e）與 `GAD^RNAi^`（Fig. 8）；(2) 直接用 `GH146-GAL4` 驅動 `GCaMP3`/`synapto-pHluorin` 造影 APL（Fig. 3）及 `GAD^RNAi^` 廣域對照（Fig. 8） | 精準切出 APL 對 KC 稀疏編碼與相似氣味辨別的必要性，並解釋前人直接用 `GH146-GAL4 > GAD^RNAi^` 反得學習改善之矛盾 |
| [[s-wang-2023-forgotten-memory-retrieval]] | `GH146-GAL4`（PN） | 在 23 條驅動品系 `UAS-Ricin^CS^` 蛋白質合成阻斷篩選中作 PN 代表（Fig. 3b–e） | 陰性結果：僅 `VT49246`（KCαβ）與 `MB082C`（MBON-α3）導致遺忘記憶再提取失敗，`GH146` 不受影響 |
| [[s-wu-2025-octopamine-brp-heterogeneity]] | `GH146-GAL4`（作 APL 標記） | 在 split-GFP 活性區標記（`Brp::rGFP`）示範中作為 [[e-apl-neuron]] 驅動品系（Fig. 1B） | 視覺化 APL 內源 Brp 分布；惟圖 1B 用 `GH146-GAL4` 標 APL 時同時涵蓋嗅葉 PN |
| [[s-bergmann-2026-conflicting-adaptations-kc-apl]] | `GH146-FLP`（與 `NP2631-GAL4` 交集標 APL） | 驅動 `UAS-Ort`（2 mM 組織胺急性沉默約 60% 半腦之 APL），配合 `mb247-LexA > GCaMP6f` 盲測 24 h 過度活化後 APL 抑制強度（Fig. 5） | 24 h 過度活化後 KC 自身因下調 Para 鈉通道而興奮性與鈣反應**下降**（去除 APL 抑制後全六區反應顯著低於對照），而 APL 抑制強度同步減弱恰好抵銷 KC 興奮性下降 |
| [[s-chang-2026-vspim-serotonin-psf]] | `GH146-GAL4`（PN；bioRxiv 預印本，`confidence: medium`） | 驅動 `GCaMP6m` 於 vSPIM 單光子貝索光片系統做 1P vs 2P SNR 基準測試（Fig. 1c），並驅動 **`GCaMP6f`**（n = 20）於 **Fig. 2** 做蕈狀體萼 PN 膨大深度分層與氣味反應成像 | 實測 1P vSPIM SNR 3.09 勝 2P 1.48（Fig. 1c），並觀察到萼部 PN 膨大深度分層（惟 Fig. 2g 五類反應中僅 `Activation` 兩同價對皆顯著高於異價對） |
| [[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]] | `GH146-GAL4`（萼部大型 PN 突觸前末梢） | 驅動 split-GFP 之 `GFP1-10`（配內源 `Synapsin::GFP11`/`Brp::GFP11`）、`UAS-Syt1::7xHalo7`、`UAS-uM-Cas9`（*synj* CRISPR 剔除，Fig. 3D–I）與 `UAS-Rab3-GEF`（Fig. 5A–C），以共軛焦顯微鏡（Olympus FV1200）加 Richardson–Lucy 去卷積成像（註：`EYFP-Rab3` 為內源標定而非 `GH146` 驅動） | ⚠️ 影像用的 PN 末梢與行為操弄的 KC 不是同一細胞型，且非超解析顯微術，構成該篇核心跨細胞外推界線 |
| [[s-matsuno-2026-age-related-memory-generalization]] | `GH146-GAL4`（PN） | 在 13 條驅動品系之 *klg* RNAi 24 h 記憶篩選中作 PN 代表（Fig. 3A） | 陰性結果：於 `GH146` 敲低 *klg* 不顯著影響 24 h 記憶（顯著線落在星形膠、多巴胺與麩胺酸品系） |

## 已知的問題與使用陷阱

1. **同時標記 PN、抑制性 APL 與約 6 顆 GABA 性 PN，單獨用於行為操弄極易混淆：** [[s-lin-2014-apl-sparse-decorrelation]] 指出 `GH146-GAL4` 標記約 60% 嗅葉 PN，其中除穩定標記 [[e-apl-neuron]] 外，還包含**約 6 顆 GABA 性抑制型 PN**；直接以 `GH146-GAL4` 做行為干擾無法區分表型來源，實務上須如 [[s-tamura-2010-pqbp1-pn-acquisition]] 搭配不標 APL 的 `NP225-GAL4` 複驗，或如 [[s-lin-2014-apl-sparse-decorrelation]] 改採 `NP2631-GAL4 ∩ GH146-FLP` 交集鎖定 APL。
2. **並非涵蓋 100% 嗅葉 PN：** [[s-caron-2013-random-convergence]] 等來源明確註明 `GH146` 標記「大部分（most）」而非全部 PN（例如部分腹側或特定嗅小球 PN 呈 `GH146` 陰性）。
3. **影像用 `GH146` 大型萼部末梢、行為用 KC 品系的跨細胞外推陷阱：** [[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]] 因 PN 萼部末梢體積較大而用 `GH146-GAL4` 做囊泡池共軛焦去卷積成像，卻以 KC 行為推論其記憶機制，引用時不可混為同一突觸群。

## 相關

- 細胞：[[e-projection-neuron]]、[[e-apl-neuron]]、[[e-mushroom-body]]
- 工具：[[e-split-gal4]]、[[e-gcamp]]、[[e-epac-camp-sensor]]
- 來源：[[s-tomchik-2009-camp-dynamics]]、[[s-tamura-2010-pqbp1-pn-acquisition]]、[[s-caron-2013-random-convergence]]、[[s-lin-2014-apl-sparse-decorrelation]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-wu-2025-octopamine-brp-heterogeneity]]、[[s-bergmann-2026-conflicting-adaptations-kc-apl]]、[[s-chang-2026-vspim-serotonin-psf]]、[[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]]、[[s-matsuno-2026-age-related-memory-generalization]]
- 待開頁面：`e-np225-gal4`、`e-np2631-gal4`
