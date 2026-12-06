---
title: 河豚毒素（TTX，電壓閘控鈉通道阻斷劑）
created: 2026-12-07
updated: 2026-12-07
tags: [entity, active, cross-domain]
confidence: medium
---

# 河豚毒素（tetrodotoxin, TTX）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **動作電位（action potential）**：神經元把電訊號沿著纖維傳到遠處的方式，由電壓閘控鈉通道產生。
- **TTX**：堵住電壓閘控鈉通道的毒素，因此擋掉動作電位。庫內七篇都泡在浴液裡用。
- **分級傳遞（graded transmission）**：神經末梢不靠動作電位、只靠膜電位的連續變化就釋放傳遞物質。果蠅腦裡很多局部迴路以這種方式工作。
- **單突觸／多突觸**：A 直接接到 B，或中間還隔著別的神經元。
- **離體（explant）製備**：把腦取出來泡在溶液裡才加得了藥（見 [[c-ex-vivo-explant]]）。
- **P2X₂、Chrimson／CsChrimson**：外加的離子通道，遇 ATP 或照紅光就打開（見 [[e-p2x2]]、[[e-cschrimson]]）。**它們直接讓細胞去極化，不需要動作電位。**
- **KC、MBON、DAN**：Kenyon 細胞、蕈狀體輸出神經元、多巴胺神經元（見 [[e-kenyon-cell]]、[[e-mbon]]、[[e-dopaminergic-neuron]]）。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**庫內七篇來源用 TTX 做同一件事的兩種版本：要嘛拿它當「排除中介神經元」的對照，要嘛拿它當「讓背景網路安靜下來」的前處理。** 兩種用法的推論強度差很多，而混用這兩種意思是引用時最常見的錯。

- **當對照用**：「加了 TTX 之後反應還在，所以這是直接連結。」用這句話的有 [[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（KC→DAN）、[[s-takemura-2017-alpha-lobe-connectome]]（DAN→MBON）、[[s-barnstedt-2016-kc-cholinergic]]（ACh→MBON）、[[s-gervasi-2010-pka-dynamics]]（多巴胺／章魚胺→KC）、[[s-franke-2026-octopamine-tunes-dan]]（章魚胺→DAN）。
- **當前處理用**：「先用 TTX 把網路壓安靜，再看這一條連結。」用這種用法的是 [[s-pribbenow-2022-postsynaptic-plasticity]]（離體誘發突觸後可塑性）與 [[s-yan-2026-pam-dpm-sleep-ltm]]（DPM 的 cAMP 反應）。

**濃度幾乎一致，只有一篇不同，另有一篇自己對不上。** 七篇裡六篇用 1 µM，[[s-pribbenow-2022-postsynaptic-plasticity]] 用 2 µM（方法節逐字「TTX 2 µM，20 ml／10 分鐘」）。**[[s-yan-2026-pam-dpm-sleep-ltm]] 的方法節寫 1 µM，而圖 10B 的圖說寫 2.0 mM，相差兩千倍**（⚠️ 單篇自身不一致，不需裁決；本頁依方法節取 1 µM）。庫內沒有任何一篇比較過不同濃度的效果，也沒有一篇量過 TTX 在果蠅組織中的實際作用濃度或穿透程度（`？待查`）。

## 庫內的用法

| 來源 | 濃度 | 製備 | 用來做什麼 | 有沒有驗證阻斷程度 |
|---|---:|---|---|---|
| [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] | 1 µM | 離體腦、局部噴藥、鈣成像 | 兩處：(a) 噴 ATP 到 α2α′2 活化 KC，看 DAN 的反應會不會變（圖 2E、2F）；(b) 噴 ACh 到 DAN 末梢，看反應是否直接（圖 3E） | **有，而且是庫內做得最明白的一次**：先噴 ACh 到萼，證實 TTX 讓葉的反應消失、萼的反應保留（圖 2C、2D），再進入正式實驗 |
| [[s-takemura-2017-alpha-lobe-connectome]] | 1 µM（＋250 µM mecamylamine） | 活體全細胞記錄、離體鈣成像 | 證明 PAM-α1 → MBON-α1 的慢反應是單突觸、不經 KC | **有**：圖 7—圖補充 1 顯示同一條件下 KC→MBON 傳遞被擋住（n ＝ 6）。**同一張圖也顯示只加 TTX 時 KC→MBON 的光遺傳反應仍很強**（見下方陷阱 1） |
| [[s-barnstedt-2016-kc-cholinergic]] | 1 µM | 離體腦、雙光子 | 排除「噴上去的 ACh 先活化 KC，再由 KC 活化 MBON」；與高鎂離子、吸管德州紅定位併用 | **有**（補充圖 S3，本庫未取得原圖，只能轉述正文） |
| [[s-gervasi-2010-pka-dynamics]] | 1 µM，預處理 10 min | 離體腦、PKA（AKAR2）成像 | 證明浴灌多巴胺／章魚胺造成的 PKA 升高是 KC 自己的反應，不是別的神經元轉手 | **無**（沒有獨立的阻斷驗證；n ＝ 4） |
| [[s-franke-2026-octopamine-tunes-dan]] | 1 µM，預浸 20 min | 離體腦、鈣成像 | 證明章魚胺對 DAN 的作用「不需要突觸傳遞」 | **無**（SI 圖 S5 M、N，本庫未取得） |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | **2 µM**（20 ml／10 min） | 離體腦、鈣成像 | **前處理**：壓住迴路回饋與整體網路活動，再對 M6 樹突噴 ACh 並以紅光活化 PAM | **無**（而且同一組實驗仍以紅光活化 PAM 並量到多巴胺的效果，見陷阱 1） |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | **⚠️ 1 µM（方法節）對 2.0 mM（圖 10B 圖說）——相差兩千倍，單篇自身不一致**（已登記在該來源頁；本頁依方法節取 1 µM） | 離體腦、EPAC FRET | **前處理**：先給 TTX 5 分鐘，再灌多巴胺 120 秒，量 DPM 的 cAMP | **無** |

數值見 [[numbers]]。

## 引用時的陷阱

1. **「加了 TTX 就排除了多突觸」在光遺傳與 P2X₂ 實驗裡不成立。** TTX 擋的是動作電位；**用光或 ATP 直接打開末梢上的通道時，末梢不需要動作電位就能釋放傳遞物質**。[[s-takemura-2017-alpha-lobe-connectome]] 的圖 7—圖補充 1 把這件事直接畫出來：只加 TTX 時，光活化 KC 仍在 MBON 上引起很強的反應（峰值約 −49 mV），必須再加 250 µM mecamylamine 才擋得住。[[s-pribbenow-2022-postsynaptic-plasticity]] 也是同一回事——在 2 µM TTX 存在下，紅光活化 PAM 照樣有效。**所以 TTX 排除的是「需要放電的中介神經元」，不是「全部的間接路徑」**：若中介神經元的末梢就在同一個區室內、以分級方式傳遞，TTX 擋不住它。
2. **這個漏洞直接削弱兩篇的「單突觸」主張。** [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 以 ATP/P2X₂ 活化 KC、[[s-barnstedt-2016-kc-cholinergic]] 以 CsChrimson 活化 KC，兩篇都用 TTX 不變來主張直接連結。※ 推論：兩篇的結論應讀成「不經由需要放電的中介神經元」；兩篇都沒有討論這個區別。要補掉它，需要在同一區室裡排除分級傳遞的膽鹼性中介神經元，而庫內沒有這樣的資料（`？待查`）。
3. **TTX 同時拿掉了「干擾」與「真實的迴路」。** [[s-pribbenow-2022-postsynaptic-plasticity]] 自己點名：TTX 壓掉網路雜訊（作者要的），也壓掉活體中 MVP2（[[e-mbon-gamma1pedc]]）對 M4/6 的去抑制（作者不要的）。該篇離體誘發的方向（增強約 6%）與活體糖訓練的方向（減弱約 35%）相反，而「TTX 排除了 MVP2」正是作者列出的三個可能原因之一。**所以「TTX 下量到的」不等於「活體中會發生的」。**
4. **「TTX 下反應還在」只能支持「不需要突觸傳遞」，不能支持「藥直接作用在這顆細胞上」。** [[s-franke-2026-octopamine-tunes-dan]] 的原文只寫到前者，本庫該頁已註明論文沒有再往前一步。浴灌的藥仍可能先作用在膠細胞或其他不需放電的元件上。
5. **TTX 本身可能改變基線，而基線改變會讓幅度的比較失真。** [[s-gervasi-2010-pka-dynamics]] 的 TTX 組 α 葉反應反而更大（約 5.3 對 3.5，n ＝ 4），論文沒有評論；[[s-takemura-2017-alpha-lobe-connectome]] 的圖 7B 在 TTX＋MEC 之後基線從約 90 降到約 35（未標準化作圖），該頁已把「幅度反而變大」列為稽核項。**兩個例子方向相反，但問題相同：比較「有藥／無藥」的反應幅度之前，要先看基線動了沒有。**
6. **驗證阻斷程度的只有三篇，而其中兩篇的驗證圖本庫取不到。** 只有 [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 的驗證（萼 vs 葉）印在主圖上，可以逐點檢視；[[s-takemura-2017-alpha-lobe-connectome]] 與 [[s-barnstedt-2016-kc-cholinergic]] 的驗證在補充圖。其餘四篇沒有任何阻斷驗證。
7. **與 mecamylamine 併用時，兩者擋的環節不同，不要混成一句「阻斷劑」。** 見 [[e-mecamylamine]] 的陷阱第 4 條（同一件事從該頁的角度寫過一次）。

## 相關

- 藥理：[[e-mecamylamine]]（併用最多的一支）、[[e-nachr]]
- 方法：[[c-ex-vivo-explant]]、[[c-whole-cell-patch-clamp]]、[[e-gcamp]]、[[e-epac-camp-sensor]]、[[e-p2x2]]、[[e-cschrimson]]
- 細胞：[[e-kenyon-cell]]、[[e-dopaminergic-neuron]]、[[e-mbon]]、[[e-mbon-gamma1pedc]]
- 來源：[[s-cervantes-sandoval-2017-kc-dan-reciprocal]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-barnstedt-2016-kc-cholinergic]]、[[s-gervasi-2010-pka-dynamics]]、[[s-franke-2026-octopamine-tunes-dan]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-yan-2026-pam-dpm-sleep-ltm]]
- [[numbers]]
- 待開頁面：`e-picrotoxin`、`e-atropine`、`e-high-magnesium-saline`、`c-graded-transmission`
