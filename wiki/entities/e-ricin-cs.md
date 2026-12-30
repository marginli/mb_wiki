---
title: 冷敏感蓖麻毒素 A 鏈（RICIN^CS^ / Ricin^cs^）
created: 2026-12-04
updated: 2026-12-04
tags: [entity, active, cross-domain]
confidence: medium
---

# 冷敏感蓖麻毒素 A 鏈（RICIN<sup>CS</sup> / Ricin<sup>cs</sup>）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body）**：果蠅腦中把氣味和好壞經驗連起來的構造；代表氣味的 Kenyon 細胞（KC）依軸突走向分成 αβ、α′β′、γ 三型。見 [[e-mushroom-body]]、[[e-kenyon-cell]]。
- **驅動品系（driver line）**：讓外加基因只在選定的一群神經元裡表現的果蠅品系。寫成 `GAL4 > UAS-X`，意思是「在這個 GAL4 標到的細胞裡做出 X」。見 [[e-split-gal4]]。
- **長期記憶（long-term memory, LTM）**：需要新合成蛋白質才能維持的那一種記憶。判定方式是阻斷蛋白質合成後記憶是否消失。見 [[c-memory-consolidation]]。
- **CHX（環己醯亞胺，cycloheximide）**：另一種蛋白質合成抑制劑，由餵食投給全身，**沒有細胞專一性**。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**一個能「只在選定的神經元裡、只在選定的時段裡」關掉蛋白質合成的基因工具。** 蓖麻毒素（ricin）的 A 鏈是一種酵素，會切斷核糖體 28S rRNA 上的一個特定位置，使核糖體無法繼續合成蛋白質（Endo et al. 1987）。Moffat et al. 1992 做出一個**冷敏感**的突變版本，在低溫下失去活性、升溫才恢復；把它放在 `UAS-` 之後，就可以用 GAL4 決定「在哪些細胞」、用溫度決定「在哪一段時間」。

**和 CHX 的分工是本頁最該記住的一件事。** CHX 餵食下去全身都受影響，可以回答「這筆記憶需不需要新蛋白質」；RICIN<sup>CS</sup> 則可以回答「新蛋白質要在**哪些細胞**裡合成」。庫內兩篇都是先用 CHX 建立「需要」，再用 RICIN<sup>CS</sup> 定位。

**溫度的方向容易記反：冷敏感＝低溫失效、高溫有效。** 兩篇都是把果蠅移到 30–31 °C 才開始阻斷合成，回到低溫就恢復。這與 shibire<sup>ts</sup>（[[e-shibire-ts]]）的「升溫才阻斷」方向相同，但原理不同——shibire<sup>ts</sup> 擋的是突觸小泡回收，RICIN<sup>CS</sup> 擋的是轉譯。

## 版本與規模

| 來源 | 品系來源與編號 | 溫度與時段 | 搭配的驅動品系 |
|---|---|---|---|
| [[s-wang-2023-forgotten-memory-retrieval]] | 該頁未記編號 | **30 °C**，訓練前 12 小時至訓練後 24 小時 | 掃過 23 條驅動品系、共 24 條次 |
| [[s-ullah-2025-contradictory-memory]] | BDSC #38623（`UAS-ricin^cs^`） | **31 °C**，訓練後的鞏固期 | `VT49246`（KCαβ）、`VT30604`（KCα′β′）、`R16A06`（KCγ） |
| [[s-larnerd-2025-ethanol-memory-like-circuits]] | S1 Table 未附（？待查） | **29 °C**（18 °C 飼養），48 h 慢性乙醇暴露期／24 h 間隔期／全程 | `nSyb,Gal80^ts`（成蟲全神經元）、`R13F02`（全 KC）、`R28H05`（KCαβ）、`DPM^VT`（`VT64246`，DPM） |

## 庫內誰用了它

| 來源 | 用來做什麼 | 得到什麼 |
|---|---|---|
| [[s-wang-2023-forgotten-memory-retrieval]] | 一次 90 V 嫌惡訓練後，找出「忘掉的記憶」需要在哪些細胞裡合成新蛋白質。先以 CHX 建立「需要」，再以 RICIN<sup>CS</sup> 掃 23 條品系 | **只有 VT49246（KCαβ，p ＝ 0.0015）與 MB082C（MBON-α3）兩條造成失敗，其餘 21 條不受影響**；包括橢圓體、投射神經元、膠細胞、KCγ、KCα′β′ 與十一條 MBON 品系。**DAL 神經元也不受影響**，與長期記憶文獻（Chen 2012）分道 |
| [[s-ullah-2025-contradictory-memory]] | 牴觸訓練（同一氣味先後配電擊與糖）後，找出 24 小時記憶需要在哪些 KC 裡合成新蛋白質 | **訓練順序決定答案**：P + R（先電後糖）只需要 KCγ（圖 4C，n ＝ 9、11、11；P ＝ 0.005、0.009），KCαβ 與 KCα′β′ 都不需要（圖 4A、4B，四個 P 值 0.993、0.769、0.965、0.173）；**R + P（先糖後電）則三型 KC 全部需要**（圖 4D，n ＝ 6、7、6、6；P ＝ 0.004、0.035、0.023） |
| [[s-larnerd-2025-ethanol-memory-like-circuits]] | 定位 48 h 低濃度（16%）慢性乙醇耐受所需的新蛋白質合成位點與時間窗 | 成蟲全神經元阻斷降低慢性耐受（Fig 6A，分岔括號 `*`）；全 KC 與 αβ 葉於暴露期、間隔期或全程皆無效（Fig 6B、9B）；**僅 DPM 神經元在 48 h 暴露期間（非 24 h 間隔期）需要蛋白質合成**（Fig 9A 中，分岔括號 `*`），與經典 LTM 需 KC 蛋白質合成截然不同 |

數值見 [[numbers]]。

## 引用時的陷阱

1. **兩篇的溫度與時段不同，結果不可直接並比。** Wang 2023 從訓練前 12 小時就開始阻斷（含獲得期），Ullah 2025 只阻斷訓練之後（鞏固期）。**前者測的是「整段過程需不需要」，後者測的是「鞏固期需不需要」**；若某型 KC 只在獲得期需要新蛋白質，兩篇會得到相反的結論。
2. **陰性結果的解釋受工具本身限制。** Ullah 2025 在討論節引 Davis & Giurfa 2012（該篇 ref 56）指出 RICIN<sup>CS</sup> 有已知限制，因此**無法排除獎賞長期記憶所需的蛋白質合成其實發生在 KC 之外**。這一句同樣適用於 Wang 2023 那 21 條「不受影響」的品系。
3. **兩篇都沒有直接驗證阻斷效率。** 庫內沒有任何一頁記載 RICIN<sup>CS</sup> 在果蠅神經元裡實際把轉譯壓低了多少、需要多久生效、升溫後多久恢復：？待查。**所以「某型細胞不需要新蛋白質」這一類結論，無法與「這些細胞裡的 RICIN<sup>CS</sup> 沒有充分作用」區分開。**
4. **升溫本身是一個干預。** 兩篇把果蠅移到 30–31 °C 達 24 小時以上，而同樣的溫度在別的實驗裡被用來活化 TrpA1（[[e-dtrpa1]]）。**溫度對行為與記憶本身的影響需要另外的對照**：Ullah 2025 的 shibire<sup>ts</sup> 實驗做了 23 °C 常溫對照，**但 RICIN<sup>CS</sup> 的實驗（圖 4A–D）沒有對應的常溫對照**（本頁逐張圖說核對）。
5. **對照組的設計在庫內不一致。** Ullah 2025 的圖 4A–C 有「只帶 UAS」與「只帶 GAL4」兩個對照，**圖 4D 只有「只帶 UAS」一個**，而圖 4D 正是支撐較強主張（R + P 需要三型 KC 全部合成）的那一張。

## 相關

- 工具：[[e-shibire-ts]]（同樣靠溫度切換，但擋的是輸出不是轉譯）、[[e-dtrpa1]]、[[e-gal80ts]]、[[e-split-gal4]]
- 細胞與品系：[[e-kenyon-cell]]、[[e-mbon-alpha3]]
- 概念：[[c-memory-consolidation]]（需要蛋白質合成的 LTM 怎麼判定）、[[c-arm-asm]]、[[c-acquisition-vs-retrieval]]
- 來源：[[s-wang-2023-forgotten-memory-retrieval]]、[[s-ullah-2025-contradictory-memory]]、[[s-larnerd-2025-ethanol-memory-like-circuits]]
- 工具（已開頁）：[[e-cycloheximide]]（CHX／CXM，**庫內四篇實際餵食且濃度都是 35 mM**：[[s-wang-2023-forgotten-memory-retrieval]]、[[s-jones-2025-memory-transcriptome-time-course]]、[[s-ullah-2025-contradictory-memory]]、[[s-hsu-2026-lead-ltm]]；2026-12-07 開頁，本句原寫「三篇」）、[[e-vt49246-gal4]]（KCαβ 驅動品系）
- 待開頁面：`e-mb082c`
