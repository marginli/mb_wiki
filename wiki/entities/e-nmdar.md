---
title: 果蠅 NMDA 受體（dNR1 / dNR2, NMDAR）
created: 2026-12-21
updated: 2026-12-21
tags: [entity, active, mb-learning, mb-memory-dynamics]
confidence: high
---

# 果蠅 NMDA 受體（dNR1 / dNR2, NMDAR）

**果蠅基因體編碼兩個離子型麩胺酸受體 NMDA 亞型次單元：`dNR1`（*Nmdar1*）與 `dNR2`（*Nmdar2*）。** 庫內三篇來源（[[s-xia-2005-nmda-receptors-olfactory-memory]]、[[s-wu-2007-ellipsoid-body-nmdar-ltm]]、[[s-tamura-2010-pqbp1-pn-acquisition]]）實際操弄或定量這對次單元，涵蓋分子選殖、異源電生理、全腦與分區敲低／過量表現，以及與人類智力障礙基因同源物 *dPQBP1* 的上游交互作用。

## 是什麼

NMDA 受體（N-methyl-D-aspartate receptor, NMDAR）在脊椎動物中由必須次單元 NR1 與多種 NR2 組成異源通道，因同時需要麩胺酸結合與突觸後膜去極化（解除胞外 Mg²⁺ 阻斷）才大量通透 Ca²⁺，長期被視為赫布型巧合偵測器（coincidence detector）。果蠅基因體中 `dNR1`（15 個外顯子，與 `Itp-r83A` 的 5′ 端重疊）與 `dNR2`（8 種剪接變異、3 種推測蛋白 `dNR2-1/2/3`，與大鼠 NR2B 整體胺基酸一致性僅 32%）分別為單一基因；在果蠅 S2 細胞中共表現 `dNR1 + dNR2-2` 可測得 20 mM 生理 Mg²⁺ 下的電壓依賴性內向阻斷（但在爪蟾卵母細胞 10 mM Mg²⁺ 下測不到，可能與 `dNR2` 孔道區 TM2 天冬醯胺被置換為麩醯胺酸 `Q722` 有關）。

## 庫內的用法

| 來源 | 操弄或量測方式 | 表現／作用腦區 | 得到什麼 |
|---|---|---|---|
| [[s-xia-2005-nmda-receptors-olfactory-memory]] | 選殖 `dNR2`、爪蟾卵母細胞與 S2 細胞電生理；`EP3511`/`EP331` 低表現量突變＋柯斯質體救援；`P26 (hs-GAL4)/EP331` 成蟲熱休克急性反義 RNA 敲低 `dNR1` | 免疫染色微弱遍布全腦，`dNR1` 高表現於環繞蕈狀體萼部之 12 對神經元（DPM2–5、DPL、VP）及側原腦 [[e-dal-neuron]]、VAL 等處；熱休克敲低為全身性 | 確立 `dNR1 + dNR2-2` 形成功能性電壓／Mg²⁺ 依賴通道；成蟲急性敲低 `dNR1`（蛋白降為 ~38%）於 15 h 可逆損害單次 3 min 學習（約 48 vs 85–88，36 h 恢復），且於延長訓練下專一使間隔 1 d 總記憶降 47%（推論消除 LTM）、保留集中 1 d ARM |
| [[s-wu-2007-ellipsoid-body-nmdar-ltm]] | `UAS-dsNR1`/`UAS-dsNR2` 分腦區敲低（橢球體 `Feb170`／`Ruslan`／`C42` vs 蕈狀體 `OK107`／`C739`／`201Y`）、`tub-GAL80^ts`＋CXM＋反轉訓練，以及 `Feb170 > UAS-dNR2-2` 過量表現 | [[e-ellipsoid-body]] 膽鹼性 R4m 環狀神經元（以新抗體 `α-820-2`/`α-820-1` 強染 `dNR2`）vs [[e-mushroom-body]] 萼部／葉部 | 雙重解離：橢球體敲低專一消除 24 h／4 d 蛋白質合成依賴型 LTM 鞏固（保留 STM／MTM／ARM），過量表現 `dNR2-2` 增強 1×／2× 24 h 記憶；蕈狀體敲低則專一損害 3 h MTM（保留 LTM／ARM） |
| [[s-tamura-2010-pqbp1-pn-acquisition]] | 於 *dPQBP1* 突變株進行石蠟切片抗 dNR1 免疫染色與全頭西方墨點，並以內源強化子 `GAL4Δ` 驅動 `UAS-dNR1` 救援 | 嗅葉（AL）／上內側原腦（SMP）免疫染色；`GAL4Δ` 為全中樞廣泛表現（⚠️ 摘要誤稱 PN 專一救援） | *dPQBP1* 突變株之嗅葉／SMP dNR1 訊號降 35%、全頭西方墨點降為 0.65×，`UAS-dNR1` 過量表現（3.04×）可將 0 h 嫌惡學習由約 68 救回約 81 |

## 已知的問題（引用時的陷阱）

1. **同一團隊兩篇論文對「哪個腦區高表現 dNR2」的染色結果不同。** [[s-xia-2005-nmda-receptors-olfactory-memory]]（p. 4）明寫 `dNR1` 在中央複合體僅微弱表現、單株抗 dNR2 亦以萼部周圍大型神經元為主；兩年後 [[s-wu-2007-ellipsoid-body-nmdar-ltm]] 改用新多株抗體（`α-820-2`、`α-820-1`）才在橢球體 R4m 看到強烈表現。引用「表現量高低」時須註明抗體批次與表位差異。
2. **異源表現測得的致效劑門檻極高且尚未於果蠅腦內原位驗證。** Xia 2005 在卵母細胞與 S2 細胞需用 1–10 mM NMDA／麩胺酸與 20 mM Mg²⁺；`dNR2-1 + dNR1` 無反應，`dNR2-3` 未測。
3. **橢球體 NMDAR 的 LTM 鞏固結論與 `Feb170; shi^ts1` 提取爭議須分開看。** [[s-krashes-2008-appetitive-ltm-single-session]] 反駁的是 Wu 2007 的 `Feb170; shi^ts1` 29 °C 提取實驗（[[syn-contradictions]] 1.30），並未重做或反駁 `Feb170`/`Ruslan`/`C42` 的 `dNR1`/`dNR2` RNAi 鞏固實驗。

## 相關

- 腦區與細胞：[[e-mushroom-body]]、[[e-ellipsoid-body]]、[[e-dal-neuron]]、[[e-projection-neuron]]
- 概念：[[c-coincidence-detection]]、[[c-memory-consolidation]]、[[c-arm-asm]]
- 矛盾與空缺：[[syn-contradictions]]（1.30）
- 來源：[[s-xia-2005-nmda-receptors-olfactory-memory]]、[[s-wu-2007-ellipsoid-body-nmdar-ltm]]、[[s-tamura-2010-pqbp1-pn-acquisition]]
- [[numbers]]
