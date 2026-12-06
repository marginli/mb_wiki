---
title: 菸鹼型乙醯膽鹼受體（nAChR）
created: 2026-12-03
updated: 2026-12-07
tags: [entity, active, cross-domain]
confidence: medium
---

# 菸鹼型乙醯膽鹼受體（nicotinic acetylcholine receptor, nAChR）

**乙醯膽鹼是果蠅腦裡主要的快速興奮性傳遞物質，而 nAChR 是直接開離子通道的那一類受體（相對於 G 蛋白偶聯的蕈毒鹼型）。** 在蕈狀體的迴路裡，Kenyon 細胞（KC）、嗅覺投射神經元與一部分 MBON 都是膽鹼性的，所以「誰身上帶哪個 nAChR 次單元」決定了這些膽鹼訊號實際被誰收到。

**果蠅的 nAChR 由十個 α／β 次單元基因組成**（Dα1–Dα7、Dβ1–Dβ3），五個次單元組成一個通道，組合不同則藥理與動力學不同。**庫內目前沒有任何一篇量過果蠅腦內實際的次單元組成**：`？待查`。

**2026-12-06 補：「KC 是膽鹼性的」這個前提現在有庫內的一手出處了。** [[s-barnstedt-2016-kc-cholinergic]] 是本頁**四篇**來源中最早的一篇，也是其餘三篇都引用的那一篇（[[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 既引它立論「KC 是膽鹼性的」，也照抄它的光遺傳參數，並在討論裡與它共用同一個保留）：它證明 KC 表現 ChAT 與 VAChT、MBON 對乙醯膽鹼的反應被菸鹼型拮抗劑廢除而蕈毒鹼不起作用，並第一次把 nAChR 次單元逐一降低。

## 庫內的用法

| 來源 | 在哪個細胞 | 哪個次單元 | 做了什麼 | 得到什麼 |
|---|---|---|---|---|
| [[s-yamagata-2026-nachr-dan-odor-choice]] | **PAM 多巴胺神經元**（突觸**後**，收 KC 的膽鹼訊號） | 篩十個中的九個（Dα1–Dα7、Dβ1、Dβ3），收斂到 **Dα1** | R58E02-GAL4 驅動 RNAi 篩選，補完整遺傳對照，再以 CRISPR 剔除複製 | Dα1 敲低使**氣味**誘發的末梢鈣訊號減弱、糖誘發的大致保留；行為上只在**兩氣味二選一**時變差。Dα5 在篩選中命中，補對照後不成立 |
| [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] | **PPL1 多巴胺神經元的軸突末梢**（突觸**後**，收 KC 的膽鹼訊號；**軸突對軸突**） | 測 **α1、α4、α5、α6** 四個（**編號與次單元的對應論文未列**，見下方問題 7；**敲低效率零驗證**） | `TH-gal4` 驅動 RNAi 測 3 分鐘嫌惡記憶，再用只標 PPL1-α′2α2 的 `MB058B` 複製；另以 mecamylamine 與直接噴乙醯膽鹼驗證藥理 | α1／α4／α5 敲低使 3 分鐘嫌惡記憶顯著下降（**降 13%／30%／12%**，※ 從圖判讀），α6 不顯著；mecamylamine 把 KC 誘發的 DAN 鈣反應最多壓掉約六成，乙醯膽鹼直接噴到 DAN 末梢則引起鈣上升。⚠️ **α5（顯著）與 α6（不顯著）的柱高只差約 0.025** |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | **MBON**（突觸後，收 KC 的膽鹼訊號） | **α5** 與 **α2**（另逐一降低其餘五個 α 次單元與支架蛋白 Dlg，**這六個成分未驗證敲低效率**） | 在 M4/6 等 MBON 裡逐一降低受體成分，測記憶；另以活體影像看受體動態 | α5 為**獎賞記憶誘導**所需、嫌惡記憶不需要；α2 與**記憶表現**有關，且兩格的受體動態方向相反 |
| [[s-barnstedt-2016-kc-cholinergic]] | **MBON**（突觸後，收 KC 的膽鹼訊號） | 測 **Dα1、Dα3、Dα4、Dα5、Dα6** 五個（**敲低效率一條都沒驗證，編號與次單元的對應也沒列**） | R21D02-GAL4 驅動 RNAi＋GCaMP6f，量活果蠅 M4/6 的氣味反應；另以 VT1211-GAL4 驅動同樣的 RNAi 測天真氣味二選一 | MCH 反應在 Dα1、Dα4、Dα5、Dα6 顯著下降（−27% 至 −47%，本庫換算），OCT 只有 Dα4 與 Dα6；**同樣四個次單元讓天真躲避翻成趨近，而且四者的行為效果幾乎一樣大**（+0.30 至 +0.33），所以行為在這個區間已飽和、不能用來排序次單元。Dα3 兩邊都不顯著 |

> **只提到、未使用的來源**：[[s-eschbach-2021-learned-innate-valence-integration]] 與 [[s-takemura-2017-alpha-lobe-connectome]] 用菸鹼型拮抗劑（mecamylamine，250 µM）或只提到某群神經元的膽鹼性身分，沒有針對次單元做操作。 **（2026-12-03 驗收輪補充）**另有兩篇用的是別的詞而本庫原先的 grep（`nAChR|nicotinic|菸鹼`）沒抓到：[[s-hige-2015-individualized-mbon-tuning]]（浴液加 100 μM **mecamylamine**，菸鹼型受體拮抗劑）與 [[s-tomchik-2009-camp-dynamics]]（提到毒蕈鹼型受體候選）。**以「對 nAChR 次單元做操作」為準，當時只有兩篇使用，開頁門檻成立。**（2026-12-06 更新：收錄 [[s-barnstedt-2016-kc-cholinergic]] 之後變成三篇；上面提到的 mecamylamine 用法已另開 [[e-mecamylamine]]，各篇的濃度差異記在那一頁。）

## 已知的問題

1. **⚠️ 四篇都是在突觸後這一側，但「後」指的不是同一群細胞。** [[s-barnstedt-2016-kc-cholinergic]] 與 Pribbenow 2022 做的是 **KC→MBON** 這條突觸的 MBON 側；Yamagata 2026 與 [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 做的是 **KC→DAN** 的 DAN 側。四者共用同一群突觸前細胞（KC），而下游分別是輸出神經元與多巴胺神經元。**庫內沒有一篇同時量過這兩條下游**：`？待查`。
   **KC→DAN 這一側現在有兩篇，但它們做的是不同的 DAN 群、不同的價性**：Yamagata 2026 在獎賞型的 PAM 上收斂到 Dα1，Cervantes-Sandoval 2017 在懲罰型的 PPL1 上得到 α1／α4／α5 三個都有效。**兩篇都命中 α1**，這是庫內唯一一組跨篇一致的次單元結果；但兩篇的讀出量不同（氣味誘發的末梢鈣對 3 分鐘記憶分數）、Cervantes-Sandoval 2017 沒有做 Dα1 的遺傳複製（CRISPR 剔除），所以只能說**方向一致**，不算互相驗證。
2. **次單元與功能的對應，目前每一條都只有一篇來源。** Dα1→PAM 的氣味反應、α5→獎賞記憶誘導、α2→記憶表現、Dα1／Dα4／Dα5／Dα6→M4/6 的氣味反應與天真氣味趨避，四條都沒有第二篇獨立驗證。**引用時要寫成「某篇在某個細胞裡發現」，不要寫成「α5 負責獎賞記憶」。**
   ⚠️ **同一個名字 Dα1 在兩篇裡指向不同的細胞與不同的結論**：[[s-yamagata-2026-nachr-dan-odor-choice]] 的 Dα1 在 PAM 多巴胺神經元上，[[s-barnstedt-2016-kc-cholinergic]] 的 Dα1 在 M4/6 MBON 上。**兩篇的突觸前都是 KC，突觸後不同**，所以這不是互相驗證，是兩個獨立的發現。
3. **RNAi 的敲低效率多半沒有在目標細胞裡驗證，而四篇裡只有一篇做了間接驗證。** [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 同樣零驗證（全文 grep `qPCR`／`efficien`／`validat`／`western` 零命中）。 [[s-barnstedt-2016-kc-cholinergic]] 的五條 nAChR RNAi 完全沒有效率驗證（全文 grep `efficien`／`qPCR`／`validat`／`knockdown` 零命中）。 Pribbenow 2022 只驗證了 α2 與 α5 兩個，其餘六個沒有；Yamagata 2026 驗證 Dα1 的方式是**成蟲期全神經元**敲低後量全頭轉錄本（降到 0.646），**不是在 PAM 裡量**。所以「某個次單元敲低沒有表型」在三篇裡都不能讀成「這個次單元不需要」。
4. **十個次單元沒有一篇測完。** [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 只測四個（α1、α4、α5、α6）。 [[s-barnstedt-2016-kc-cholinergic]] 只測五個（Dα1、Dα3、Dα4、Dα5、Dα6，沒有測 Dα2、Dα7 與三個 β）；Yamagata 2026 測九個（缺 Dβ2，論文未說明原因）；Pribbenow 2022 測 **α1–α7 這七個 α 次單元**（另加支架蛋白 Dlg，**Dlg 不是 nAChR 次單元**）。（2026-12-03 驗收輪更正，原寫「Pribbenow 2022 測八個」——那是把 Dlg 算進次單元裡，而這一句的主詞正是次單元。）
5. **藥理阻斷與遺傳操作不可互換。** mecamylamine 阻斷的是所有 nAChR，遺傳敲低只動一個次單元；兩類實驗的陰性結果意義不同。**濃度也要看**：[[s-barnstedt-2016-kc-cholinergic]] 顯示 250 µM 廢除 KC→MBON 的傳遞，100 µM 只造成強烈但不完全的下降（見 [[e-mecamylamine]]）。
6. **五條 RNAi 品系在三篇之間重疊，所以它們不是獨立樣本。** [[s-pribbenow-2022-postsynaptic-plasticity]] 用的七條 Bloomington 品系中，有五條（28688、27671、31985、25943、25835）與 [[s-barnstedt-2016-kc-cholinergic]] 相同，而後者是前者實驗室系譜的上游。**2026-12-07 補：[[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 用的四條（28688、31985、25943、25835）也全部落在這五條之內。** 所以本頁四篇來源裡有三篇共用同一批品系；它們的陰性結果若來自同一條無效的品系，會一起錯。只有 Yamagata 2026 換了大半（Dα3、Dα5、Dα6、Dα7 都改用別的編號）。
7. **⚠️ 這批品系的編號與次單元的對應，拿庫內四篇去拼會拼出兩個互相牴觸的答案，而沒有任何一篇自己列出。** 唯一一篇逐條標明的是 [[s-yamagata-2026-nachr-dan-odor-choice]]：**#28688 ＝ Dα1、#27493 ＝ Dα2、#31985 ＝ Dα4**（本登記簿 Yamagata 一節）。其餘三篇只給編號清單，所以只能靠「方法節的列舉順序 ＝ 圖上的次單元順序」去對——**而這個做法在兩個方向上給出不同的答案**：

   - **讀法一（依 Barnstedt 2016 與 Cervantes-Sandoval 2017）。** Barnstedt 的五條依 28688、27671、31985、25943、25835 排列，圖 5 的標籤依 Dα1、Dα3、Dα4、Dα5、Dα6 排列；Cervantes-Sandoval 的四條依 28688、31985、25943、25835 排列，圖 3F 的標籤依 α1、α4、α5、α6 排列。**兩篇都遞增、前幾項都與 Yamagata 2026 對得上**，推得 **#27671 ＝ Dα3、#25943 ＝ Dα5、#25835 ＝ Dα6**。
   - **讀法二（依 Pribbenow 2022）。** 該篇的七條依 28688、27493、27671、31985、25943、27251、25835 排列，對應「α1–α7 這七個 α 次單元」。同樣的順序假設推得 **#27251 ＝ Dα6、#25835 ＝ Dα7**。
   - **兩者在 #25835 上牴觸**（Dα6 對 Dα7），而且只要接受讀法一，Pribbenow 的清單就不是依次單元排序的（會變成 α1、α2、α3、α4、α5、**α7、α6**）。**本庫無法判定**：`？待查`，要靠 Bloomington／TRiP 的品系紀錄才解得開，而那不是本庫的來源。已登記為 [[syn-contradictions]] 3.65。

   **所以凡是引用「Dα6 敲低有／沒有效果」的句子，都要先問那條品系是哪一個編號。** 這一條也說明一件事：**三篇共用同一批品系，卻沒有一篇寫下編號與次單元的對應**，所以「同一個次單元在兩篇裡結果一致／不一致」這種跨篇比較，目前在 α6／α7 這一帶根本做不成。

## 相關

- [[e-kenyon-cell]]（庫內主要的膽鹼性來源細胞）、[[e-dopaminergic-neuron]]、[[e-mbon]]
- [[c-kc-mbon-plasticity]]、[[c-neurotransmitter-prediction]]（連結體的膽鹼性身分多半來自預測，不是量測）、[[e-mecamylamine]]（2026-12-06 開頁）
- 來源：[[s-barnstedt-2016-kc-cholinergic]]、[[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（2026-12-07 加入）、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-yamagata-2026-nachr-dan-odor-choice]]
- 空缺：[[syn-contradictions]] 3.65（這批 RNAi 品系的編號與次單元對應不明）
- [[c-presynaptic-calcium]]、[[c-performance-index]]、[[e-ttx]]（2026-12-07 開頁；庫內七篇用它排除衝動傳遞的紀錄）、[[t-mbon-dan-feedback]]（KC→DAN 這條路的論述線）
- [[numbers]]
- 待開頁面：`e-da1-nachr`、`e-machr`（蕈毒鹼型）、`c-receptor-subunit-composition`、`e-chat`、`e-vacht`
