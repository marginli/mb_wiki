---
title: Mecamylamine（菸鹼型乙醯膽鹼受體拮抗劑）
created: 2026-12-06
updated: 2026-12-06
tags: [entity, active, cross-domain]
confidence: medium
---

# Mecamylamine（菸鹼型乙醯膽鹼受體拮抗劑，庫內常簡寫 MEC／MCA）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **菸鹼型乙醯膽鹼受體（nicotinic acetylcholine receptor, nAChR）**：乙醯膽鹼一結合就直接打開的離子通道，果蠅腦裡主要的快速興奮性受體（見 [[e-nachr]]）。相對的是 G 蛋白偶聯的蕈毒鹼型受體。
- **mecamylamine**：非選擇性的 nAChR 拮抗劑，泡在浴液裡用。它不分次單元，所以擋的是**全部**菸鹼型傳遞，與針對單一次單元的 RNAi 不能互換。
- **離體（explant）製備**：把腦或中樞神經系統取出來泡在溶液裡，才加得了藥（見 [[c-ex-vivo-explant]]）。
- **KC、MBON、DAN**：Kenyon 細胞、蕈狀體輸出神經元、多巴胺神經元（見 [[e-kenyon-cell]]、[[e-mbon]]、[[e-dopaminergic-neuron]]）。
- **TTX（河豚毒素）**：擋住電壓閘控鈉通道，因此擋掉動作電位。庫內常與 mecamylamine 併用，兩者擋的是不同環節。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**庫內四篇來源用 mecamylamine 做同一件事：把乙醯膽鹼這條快速興奮性通路拿掉，看剩下什麼。** 因為 KC 的輸出是膽鹼性的（[[s-barnstedt-2016-kc-cholinergic]]），這個藥實際上就是蕈狀體迴路裡的「關掉 KC→下游」的開關——不管下游是 MBON、是匯聚神經元還是多巴胺神經元。

**最要緊的一件事是濃度，而庫內剛好有兩個不同的濃度在用。** [[s-barnstedt-2016-kc-cholinergic]] 同時測了兩個：

- **250 µM 廢除** KC 光遺傳活化在 M4/6 引起的鈣反應（圖 4A–4C），沖洗後恢復（圖 S5K–S5N）。
- **100 µM 不廢除**，只造成「強烈且可逆的下降」（正文逐字 "did not abolish responses in this preparation but caused a strong and reversible reduction"，引 Mauss et al. 2014）。

**所以庫內用 100 µM 的那兩篇，拿掉的是「大部分」而不是「全部」的膽鹼性興奮。** 這不是誰做錯了——兩篇的目的本來就不是完全阻斷——但它決定了那兩篇的陰性結果能講到多強。

## 庫內的用法

| 來源 | 濃度 | 製備 | 用來做什麼 | 有沒有驗證阻斷程度 |
|---|---:|---|---|---|
| [[s-barnstedt-2016-kc-cholinergic]]（成蟲） | **250 µM**（另測 100 µM） | 離體腦、雙光子 | 證明 KC 光遺傳活化引起的 M4/6 鈣反應走菸鹼型受體 | **有，而且是庫內唯一做了濃度比較的一篇**：250 µM 廢除、100 µM 只強烈下降；溶劑對照無效；沖洗可回復。另用 hexamethonium 與 methyllycaconitine 兩種結構不同的拮抗劑重複 |
| [[s-takemura-2017-alpha-lobe-connectome]]（成蟲） | **250 µM**（＋1 µM TTX） | 離體鈣成像與活體全細胞記錄 | 排除 KC 的貢獻，證明 PAM-α1 → MBON-α1 的慢反應是單突觸、不走膽鹼型 | **有**：圖 7—圖補充 1 以全部 α/β KC 表現 ChrimsonR，顯示同一藥物條件下 KC→MBON 傳遞「被有效阻斷」（n ＝ 6） |
| [[s-hige-2015-individualized-mbon-tuning]]（成蟲） | **100 µM** | 活體雙電極全細胞記錄 | 壓低與受測細胞對無關的網路活動，讓極弱的 KC→MBON 連結看得出來 | **無** |
| [[s-eschbach-2021-learned-innate-valence-integration]]（幼蟲） | **0.1 mM（＝100 µM）** | 離體中樞神經系統、鈣成像 | 與 picrotoxin 交替使用，把 KC 給 MBON 與匯聚神經元的輸入拆成興奮與抑制兩部分 | **無**（但兩種藥之間以 4 ml 緩衝液沖洗 3 分鐘，且有一半樣本的給藥順序相反） |

數值見 [[numbers]]。

## 引用時的陷阱

1. **100 µM 的阻斷是部分的，這會改變兩篇的讀法。** [[s-hige-2015-individualized-mbon-tuning]] 在 100 µM mecamylamine 存在下量到的 KC→MBON 單一突觸電位只有約 0.2 mV，而該頁已經記下「本篇判定『有連結』靠的是零點幾毫伏的訊號」。**※ 推論：依 [[s-barnstedt-2016-kc-cholinergic]] 的 100 µM 結果，那些振幅應該被讀成未受藥時的下界，而不是真值**——兩篇用的製備不同（活體全細胞 vs 離體鈣成像），所以下降的比例不能直接搬過去，但方向是確定的。這一點兩篇原文都沒有討論。
2. **「KC→MBON 被擋住了」要指明濃度與驗證方式。** [[s-takemura-2017-alpha-lobe-connectome]] 的核心論證是「DAN→MBON 的反應在 TTX＋MEC 下還在，所以不是經由 KC」，而這個論證的強度完全押在阻斷是否完全上。該篇做了專門的對照圖，是庫內的範例作法。
3. **它不分次單元，所以不能與 RNAi 的結果互推。** [[e-nachr]] 的陷阱第 5 條已經記下這一點：mecamylamine 擋全部 nAChR，RNAi 只動一個次單元，兩類實驗的陰性結果意義不同。**反過來也成立**——mecamylamine 能廢除某個反應，不表示任何單一次單元是必需的。
4. **與 TTX 併用時，兩者擋的環節不同，不要混成一句「阻斷劑」。** TTX 擋動作電位，但**光遺傳直接打開通道蛋白時，神經末梢不需要動作電位就能釋放傳遞物**——[[s-takemura-2017-alpha-lobe-connectome]] 的補充圖直接顯示，只加 TTX 時 KC→MBON 的反應仍然很強，必須再加 mecamylamine 才擋得住。**所以「加了 TTX 就排除了多突觸」這句話在光遺傳實驗裡是不成立的。**
5. **庫內沒有任何一篇量過 mecamylamine 在果蠅組織中的實際作用濃度或穿透程度。** 各篇寫的都是加進浴液的濃度。`？待查`
6. **成蟲與幼蟲的結果不要互推。** [[s-eschbach-2021-learned-innate-valence-integration]] 是幼蟲中樞神經系統，其餘三篇是成蟲腦。庫內沒有來源比較過同一濃度在兩個階段的效果。

## 相關

- 受體與傳遞：[[e-nachr]]、[[e-kenyon-cell]]、[[c-neurotransmitter-prediction]]
- 細胞：[[e-mbon]]、[[e-dopaminergic-neuron]]、[[e-mbon-alpha2sc]]
- 方法：[[c-ex-vivo-explant]]、[[c-whole-cell-patch-clamp]]、[[e-gcamp]]、[[e-cschrimson]]
- 來源：[[s-barnstedt-2016-kc-cholinergic]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-hige-2015-individualized-mbon-tuning]]、[[s-eschbach-2021-learned-innate-valence-integration]]
- [[numbers]]
- 待開頁面：`e-hexamethonium`、`e-methyllycaconitine`、`e-ttx`、`e-picrotoxin`、`e-nicotine`、`e-muscarine`、`e-machr`
