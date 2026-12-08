---
title: Orco（嗅覺受體共受體）及其衍生的工具品系
created: 2026-12-08
updated: 2026-12-08
tags: [entity, active, cross-domain]
confidence: medium
---

# Orco（嗅覺受體共受體）及其衍生的工具品系

**果蠅絕大多數嗅覺受體神經元（olfactory receptor neuron, ORN）共用的一個次單元**，庫內各頁稱它為「嗅覺受體共受體」或「嗅覺總開關基因」。實務上它有兩個後果：**它壞掉，果蠅對多數氣味沒有反應（[[s-charonitakis-2026-dishabituation-circuit]] 的 `Orco²` 對照）；而它的啟動子可以當成「所有 ORN」的總開關（`Orco-GAL4`）**。庫內四篇來源分別用到它的三種面貌。**它在分子層次怎麼和各種氣味受體配對，庫內沒有來源說明，本頁不補。**

**舊名是 Or83b。** [[s-charonitakis-2026-dishabituation-circuit]] 的品系表把 *Orco* 突變等位基因寫作 `Or83b¹` 與 `Or83b²`（BDSC #23129、#23130）——**查文獻或品系庫時這兩個名字指的是同一個基因**。

## 三種用法，不要混在一起

| 用法 | 它是什麼 | 誰這樣用 |
|---|---|---|
| (1) **驅動品系 `Orco-GAL4`** | 以 Orco 的啟動子在（近乎）全部 ORN 中表現 GAL4，用來在 ORN 裡放效應子 | [[s-manoim-2026-voltage-dependent-machr-b]]、[[s-tumkaya-2025-synthetic-memory-inception]] |
| (2) **無效等位基因 `Orco²`（＝`Or83b²`）** | 同型合子果蠅幾乎聞不到氣味，當成「無嗅覺」的陰性對照 | [[s-charonitakis-2026-dishabituation-circuit]] |
| (3) **解剖標記 `Orco-RFP`** | 以紅色螢光標出 ORN 的軸突，當成雷射瞄準與辨位用的參照 | [[s-zimmerman-2026-larval-mb-laterality]] |

**(1) 與 (2) 的邏輯方向相反**：驅動品系是「在 ORN 裡加東西」，突變株是「把 ORN 的功能拿掉」。兩者都寫作「用了 Orco」，但一篇用它當工具、一篇用它當對象。

## 庫內的用法

| 來源 | 它在那篇裡是什麼 | 註記 |
|---|---|---|
| [[s-manoim-2026-voltage-dependent-machr-b]] | `orco-GAL4`（**BDSC #26818**）驅動 `UAS-mAChR-B`，在電壓無關 mAChR-B 的背景上試著救回學習（圖 5C） | **沒有救回**（三組學習指數 34.77、34.50、33.85，全部 n.s.）。這是該篇用來排除「表型來自嗅覺受體神經元」的關鍵陰性對照，而它的陽性對照是同一張圖的 5B（換成 KC 的驅動品系就救得回來）。⚠️ **該篇做的是「在 ORN 補回正常受體無效」，不是「在 ORN 表現突變受體不會造成表型」**——對稱的實驗沒有做 |
| [[s-tumkaya-2025-synthetic-memory-inception]] | `Orco-Gal4` 是五條驅動品系中涵蓋最廣的一條，配 `UAS-Chrimson` 做「人工氣味」（紅光取代真氣味） | 該頁記下論文自己說的涵蓋率：**約 70% 的嗅覺受體細胞**；另外兩條 `Or42b-Gal4`、`Gr21a-Gal4` 各只對應一類。**只帶 `Orco-Gal4`（不帶效應子）的果蠅是該篇第二、三、五套實驗的對照組** |
| [[s-charonitakis-2026-dishabituation-circuit]] | `Orco²` 同型合子當無嗅覺對照，用來證明「酵母氣味是用聞的，不是用嚐的」 | 兩層證據：圖 2C 顯示 *Orco²* 對酵母氣味與 OCT 都近乎零反應（約 2 與 9，對照約 70 與 75，n ＝ 12）；**圖 2D 更關鍵**——*Orco²* 對**電擊**照樣會習慣化（n ＝ 16），所以牠不是整體行為失能。該頁的待開頁面清單原本列的就是本頁 |
| [[s-zimmerman-2026-larval-mb-laterality]] | `Orco-RFP` 當 ORN 軸突的解剖標記，供雷射瞄準 | 與 `UAS-GCaMP6m` 或 `UAS-syt::GCaMP6s, MB247-RFP` 併用；**這裡的 Orco 不是實驗變項，只是一個路標** |

## 引用時的陷阱

1. **「Orco-GAL4 涵蓋全部 ORN」是近似，不是事實。** 庫內唯一給出數字的是 [[s-tumkaya-2025-synthetic-memory-inception]] 的**約 70%**（轉引自該篇論文）。用它做陰性結論時（例如 [[s-manoim-2026-voltage-dependent-machr-b]] 的圖 5C），**剩下那三成沒有被操作**，所以「ORN 不參與」這個結論嚴格說只涵蓋被驅動到的那一部分：`？待查`（庫內沒有來源量過這個涵蓋率）。
2. **`Orco²` 果蠅在庫內被量到的「聞不到」只涵蓋兩種氣味。** [[s-charonitakis-2026-dishabituation-circuit]] 的圖 2C 測的是酵母氣味與 OCT，反應約 2 與 9（對照約 70 與 75）。**「牠對所有氣味都沒有反應」是庫內沒有來源支持的更強說法**，引用時不要擴大：`？待查`。
3. **三種用法的對照組不能互換。** 用 `Orco-GAL4` 當驅動品系時，對照是「只帶 GAL4」或「只帶 UAS」；用 `Orco²` 當突變株時，對照是同背景的野生型。庫內兩篇各用各的，**沒有任何一篇同時用到兩種**。

## 相關

- [[e-projection-neuron]]（ORN 的下游）、[[e-kenyon-cell]]、[[e-mushroom-body]]
- [[c-odor-generalization]]、[[c-nonassociative-learning]]
- [[s-manoim-2026-voltage-dependent-machr-b]]（庫內唯一用 `orco-GAL4` 做救援實驗的來源）
- [[numbers]]
- 待開頁面：`e-or42b-gal4`、`e-gr21a-gal4`、`e-ir-receptor`
