---
title: 章魚胺受體（octopamine receptors：OAMB、Octα2R、Octβ1R、Octβ2R、Octβ3R、Oct-TyrR）
created: 2026-12-04
updated: 2026-12-04
tags: [entity, active, mb-learning, sleep-arousal]
confidence: medium
---

# 章魚胺受體（octopamine receptors：OAMB、Octα2R、Octβ1R、Octβ2R、Octβ3R、Oct-TyrR）

**這一頁把本庫四篇操作過章魚胺受體的來源放在一起，重點是：各篇指認出來的「受體—細胞型」配對沒有一對被兩篇獨立驗證過。**

（**要分清楚受體層級與細胞型層級。** 在**受體**這一層，OAMB 與 Octβ2R 在成蟲已經有兩篇指向——[[s-burke-2012-octopamine-dopamine-reward]]（學習）與 [[s-reyes-2026-vpm3-sleep-arousal]]（睡眠）。沒有被重複驗證的是**配對**：Burke 指的是 PAM 與 MB-MP1，Reyes 指的是 γ KC 與多巴胺神經元，而兩篇的讀數本來就不同。）

章魚胺（octopamine, OA）要起作用，接收端的細胞表面必須有受體。果蠅身上常被測的有六個基因：**OAMB**（又寫作 Oamb 或 OctαR，α1 型）、**Octα2R**、**Octβ1R**、**Octβ2R**、**Octβ3R**（四個 β 型），以及 **Oct-TyrR**（CG7485，同時接章魚胺與酪胺，舊稱 honoka；文獻上也曾寫成 TyrR）。此外還有兩個**純酪胺受體**（TyrR、TyrRII）常被一併測掉——**它們是另外兩個基因，不是 Oct-TyrR**，下表 [[s-franke-2026-octopamine-tunes-dan]] 敲低的 TyrR／TyrRII 指的是這兩個。**本頁不整理藥理學，只整理「本庫哪一篇在哪一種細胞上動過哪一個受體、結論是什麼」。** 受體所屬的訊號路徑（Gs／Gq）本庫沒有來源實測過，`？待查`。

## 三篇主要來源的操作範圍差在哪裡

（第四篇 [[s-wang-2023-forgotten-memory-retrieval]] 只有一組陰性對照，列在下面的「庫內的用法」表。）

| | [[s-burke-2012-octopamine-dopamine-reward]] | [[s-franke-2026-octopamine-tunes-dan]] | [[s-reyes-2026-vpm3-sleep-arousal]] |
|---|---|---|---|
| 發育階段 | 成蟲 | **幼蟲** | 成蟲 |
| 讀數 | 糖獎賞的 3 分鐘記憶 | 糖獎賞的學習分數 | **睡眠量**（不做任何學習實驗） |
| 測了幾個受體 | **3**（OAMB、Octβ1R、Octβ2R；Octβ1R 是陰性，用來排除） | **7**（五個章魚胺受體，含 Octβ3R；加兩個酪胺受體 TyrR、TyrRII） | **6**（全部六個基因、七條突變品系） |
| 怎麼測 | 全身突變 ＋ **細胞型專一 RNAi**（`0104-GAL4` 上的 *oamb*、`c061-GAL4;MBGAL80` 上的 *octβ2R*） | 在三顆 pPAM 上 RNAi ＋ 全身突變 ＋ pPAM 救援 | 全身突變 ＋ 泛神經元 RNAi ＋ 蕈狀體細胞型 RNAi ＋ 受體 CRM-GAL4 篩選 |
| 指認出來的配對 | **OAMB 在 PAM**（`0104-GAL4`，約 40 顆）、**Octβ2R 在 MB-MP1**（＝[[e-ppl1-gamma1pedc]]） | **Octβ3R 在 pPAM**；其餘六種敲低都沒有影響 | **OAMB 與 Octβ2R 在 γ Kenyon 細胞與多巴胺神經元** |
| 有沒有雙向（拿掉會壞、補回去會好） | 沒有 | **有**（全身突變＋pPAM 救援） | 沒有 |

**三篇的交集很小，而且已經產生過一筆跨來源矛盾。** Burke 2012 在成蟲 PAM 上指認 OAMB，Franke 2026 在幼蟲 pPAM 上把 OAMB 敲低卻沒有影響——這一筆登記為 [[syn-contradictions]] 的矛盾 **1.25**。**要注意對撞的兩側用的是同一種操作**：兩篇都是在獎賞型多巴胺神經元裡做**細胞專一 RNAi**（Burke 用 `0104-GAL4`、Franke 用 `R58e02-GAL4`），所以沒有「突變對 RNAi」這個變項可以拿來圓場。1.25 自己寫的是「**這是正面對撞的一組，不能用『兩種受體都參與』圓過去**」，三個現成但都沒有人做過對照的解釋是：發育階段不同、Franke 的六個陰性結果是 RNAi 而敲低效率只在 `elav` 下驗證過、以及 Burke 根本沒測 Octβ3R。**Reyes 2026 加進來之後，OAMB 在成蟲多巴胺神經元上的角色多了一筆支持，但那一筆的讀數是睡眠，不是學習，所以它不能用來裁決 1.25。**

## 庫內的用法

| 來源 | 操作與範圍 | 得到什麼 |
|---|---|---|
| [[s-burke-2012-octopamine-dopamine-reward]] | *oamb*、*octβ2R* 全身突變；在 `0104-GAL4`（約 40 顆 PAM）與 MB-MP1 上以 RNAi 定位 | 章魚胺只傳遞糖的「甜」那一份，而且作用在多巴胺神經元的上游。受體位置：OAMB 在獎賞型 PAM、Octβ2R 在懲罰型的 MB-MP1（[[e-ppl1-gamma1pedc]]） |
| [[s-franke-2026-octopamine-tunes-dan]] | 在 `R58e02-GAL4` 涵蓋的三顆幼蟲 pPAM 上逐一敲低七種受體；`Trojan-Octβ3R` 全身突變；在 pPAM 補回 Octβ3R 救援 | **只有 Octβ3R 必要**：敲低使果糖學習降到約 0.00（P ＝ 0.8523）、阿拉伯糖約 0.02（P ＝ 0.606），對照 0.18–0.23；全身突變同樣降到機率水準；pPAM 救援救得回來。OAMB、Octα2R、Octβ1R、Octβ2R、TyrR、TyrRII 六種敲低都沒有影響（SI 圖 S4 A–L） |
| [[s-reyes-2026-vpm3-sleep-arousal]] | 四套：(1) 六個基因、七條無效／低效突變株量睡眠；(2) `elav-GAL4` 泛神經元 RNAi（Octβ2R 與 Oamb 以 qRT-PCR 驗效）；(3) Watanabe 等 2017 的 25 條受體 CRM-GAL4 活化篩選＋細胞上位；(4) 在 γ KC（`14H06`）、多巴胺神經元（`Th;58E02`）、MBON5（`MB298B`）上以 RNAi 敲低 | **突變株**：圖 7A 標星的是 Octα2R、Octβ2R、OAMB 與 Octβ1R 的一條品系，增量幾乎全在白天（Octβ2R 白天多約 298 分鐘）。**泛神經元 RNAi**：OAMB（兩條裡一條）、Octβ1R（兩條）、Octβ2R（兩條）顯著增加睡眠，Octβ3R 與 Oct-TyrR 全部不顯著。**細胞型 RNAi**：多巴胺神經元與 γ KC 在四張圖裡都被標記；**MBON5 只在 Octβ2R 的兩條 RNAi 之一（圖 8F 第一組，50580）與 Oamb（圖 8G）被標記**，正文一併列入的 Octβ3R 在 MBON5 欄沒有標記（見該頁不一致表第 4 條；2026-12-04 以像素量測更正，本頁原寫「四張圖裡一次都沒有被標記」）。**活化救援**：在 OAMB 或 Octβ2R 雜合背景下活化 VPM 神經元，睡眠損失分別救回約 40% 與 51% |
| [[s-wang-2023-forgotten-memory-retrieval]] | **只有一組陰性對照**：在成蟲蕈狀體神經元中剔除 **OCTβ2R**（補充圖 4c，本庫未取得），讀數是「忘掉的記憶」能不能被叫回來 | **不影響**。該篇用它與 *radish* 剔除並列，當成「破壞 ARM 的兩種手段」的對照。**這一筆與 Reyes 2026 的 γ KC 結果落在同一個受體—細胞配對上，但讀數不同**（Reyes 量睡眠、Wang 量記憶），所以兩者不衝突；放在一起才看得出「同一個配對在兩種讀數下的差別」 |

## 引用時的陷阱

1. **「哪一個受體重要」在本庫完全取決於讀數與發育階段。** 學習（成蟲）→ OAMB 與 Octβ2R；學習（幼蟲）→ 只有 Octβ3R；睡眠（成蟲）→ OAMB 與 Octβ2R。**不要把三組結論合併成一句「章魚胺經 OAMB／Octβ2R 作用」。** 第四篇 [[s-wang-2023-forgotten-memory-retrieval]] 又加一種讀數：在 KC 剔除 Octβ2R 對「忘掉的記憶」沒有影響。
2. **「無效（null）」與「低效（hypomorph）」在論文裡被合稱，而七條品系其實分兩類。** [[s-reyes-2026-vpm3-sleep-arousal]] 的關鍵資源表顯示：**五條是插入式**——`PBac{WH}`（18589 Octβ1R-1、18659 Octα2R、18896 Octβ2R）與 `Mi{MIC}`（38558 Oct-TyrR、43050 Octβ3R）；**另兩條（84554 Octβ1R-2、84555 Oamb）是 `TI{RFP[3xP3.cUa]=TI}…[attP]` 的標的置換等位**，那一類一般是真無效（※ 推論，論文只寫 "validated nulls/hypomorphs"，沒有逐條說明）。殘餘功能的程度本篇一條都沒有量。該篇的活化救援實驗更只是**雜合**（圖 7G–7J），而圖例寫的是 "null"。
3. **「果蠅有幾個章魚胺受體」在不同論文裡是四或六，而這是定義不同、不是矛盾。** 本頁開頭寫「常被測的有六個基因」（五個章魚胺受體 ＋ 同時接章魚胺與酪胺的 Oct-TyrR）；[[s-kurata-2026-clock-neuron-octopamine-ltm]] 的討論節寫「*Drosophila* has four distinct octopamine receptors（Oamb、Octβ1R、Octβ2R、Octβ3R）」。**差的兩個是 Octα2R 與 Oct-TyrR**（※ 推論：依本頁開頭對 Oct-TyrR 的描述，它同時接兩種胺，一般不被算進「專一的章魚胺受體」；Octα2R 被排除的理由 Kurata 2026 沒有寫，本庫也查不到：`？待查`）。**本庫依 `CLAUDE.md`「值不同不等於矛盾，先查定義欄」的規則，不為此開矛盾條目**，但引用「四個」或「六個」時要寫明是哪一種算法。**本篇沒有操作任何受體，所以它不列進上面的「庫內的用法」表。**
4. **RNAi 的敲低效率多半沒有量。** [[s-reyes-2026-vpm3-sleep-arousal]] 的方法節只對 Octβ2R 與 Oamb 做了 qRT-PCR（圖 S11，本庫未取得；引子清單也只有這兩對加內參 rpl32），**而結果節卻宣稱 Oamb、Octβ1R、Octβ2R 三條都「經 qPCR 確認」**——多出 Octβ1R，這一處已登記為該頁不一致表第 23 條（2026-12-04 補做品質檢查時發現，原本本頁與來源頁都寫成「Octβ1R 的效率找不到」，方向錯了：論文有宣稱、只是方法節沒有這一項）。Octβ3R 兩處都沒有。[[s-franke-2026-octopamine-tunes-dan]] 的六個陰性結果同樣沒有敲低效率，**所以「這六種沒有影響」有一部分可能是沒敲下去**。
5. **同一條 GAL4 可能同時是受體品系與細胞型品系。** [[s-reyes-2026-vpm3-sleep-arousal]] 自己指出，它用來標 PAM 的 `R48B04`（[[e-r48b04-gal4]]）本身就含 OAMB 的順式調控模組，出自 Watanabe 等 2017 那批為四個章魚胺受體基因建立的品系。**用它當「PAM 驅動品系」時要記得它的表現樣式是由受體基因的調控區決定的。**
6. **酪胺（tyramine）是章魚胺的前驅物，而 Oct-TyrR 兩者都接。** 牽涉 `Tdc2-GAL4`（[[e-tdc2-gal4]]）的實驗都同時動到兩種傳遞物質，區分它們要靠 *Tβh* 突變（做不出章魚胺但酪胺堆積）。

## 相關

- 概念：[[c-octopamine-reward-signal]]、[[c-sleep-regulation]]
- 實體：[[e-tdc2-gal4]]、[[e-ppl1-gamma1pedc]]、[[e-pam-cluster]]、[[e-r48b04-gal4]]、[[e-r58e02]]、[[e-r14h06-gal4]]、[[e-mbon-gamma4]]、[[e-dopamine-receptor]]（同型的受體頁，結構可對照）
- 來源：[[s-burke-2012-octopamine-dopamine-reward]]、[[s-franke-2026-octopamine-tunes-dan]]、[[s-reyes-2026-vpm3-sleep-arousal]]、[[s-wang-2023-forgotten-memory-retrieval]]
- 待開頁面：[[e-tbh]]（Tβh，章魚胺合成酶，2026-12-04 已開頁）、`e-tyramine`、`c-conditional-knockout`
