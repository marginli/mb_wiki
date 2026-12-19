---
title: radish（rsh，果蠅的抗麻醉記憶基因）
created: 2026-12-10
updated: 2026-12-20
tags: [entity, active, mb-memory-dynamics]
confidence: medium
---

# *radish*（`rsh`，果蠅的抗麻醉記憶基因）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **ARM（anesthesia-resistant memory，抗麻醉記憶）**：訓練後給冷休克麻醉仍留得下來、而且不需要新合成蛋白質的那一部分穩定記憶（見 [[c-arm-asm]]）。
- **LTM（long-term memory，長期記憶）**：需要新合成蛋白質才維持得住的那一部分（見 [[c-memory-consolidation]]）。
- **冷休克麻醉**：把果蠅移進預冷的管子、浸冰浴數分鐘，運動立刻停止，回溫後恢復；用來擦掉尚未鞏固的記憶。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**`radish` 是果蠅身上被用來定義「抗麻醉記憶」的那個基因。** 它由 Folkers、Drain & Quinn 1993 從化學誘變篩選中找出，表現型是「已鞏固的記憶有缺陷」；Folkers、Waddell & Quinn 2006 完成選殖，並報告 **radish 蛋白質的一級序列不含任何已知的功能域**，所以從序列看不出機制。

**在庫內，`radish` 幾乎只以一種角色出現：當成「ARM 這一支是不是參與了」的試劑。** 它不是被研究的對象，而是被當成開關使用——某筆記憶在 `rsh` 突變株或 `radish` 剔除之後還在，就當成「這筆記憶不靠 ARM」；不在，就當成「這筆記憶靠 ARM」。

**本庫收錄的來源當中，只有一篇報告它在趨向（糖）記憶上的表現型**（[[s-krashes-2008-appetitive-ltm-single-session]]），而那一篇的結果與上面這個用法衝突——見「已知的問題」第 1 條。

## 庫內的用法

| 來源 | 操作方式 | 用它做什麼 | 得到什麼 |
|---|---|---|---|
| [[s-krashes-2008-appetitive-ltm-single-session]] | **全身性的 `rsh` 突變株**（引 Folkers et al. 1993；**原文只寫「品系如先前所述」，沒有描述突變型態**，所以本頁不寫成點突變），單次氣味配蔗糖訓練 | 檢驗單次趨向訓練形成的長期記憶是不是不受 `radish` 影響——當時的預期是「不受影響」 | **24 小時記憶幾乎歸零**（PI 約 0.022 對野生型約 0.251，*p* < 0.0001，n ≥ 12，圖 4B）；**3 小時中期記憶也掉了約一半**（約 0.118 對約 0.261，*p* < 0.01，n ≥ 11，圖 4C）。表 1 顯示該品系的蔗糖敏感度正常（0.64 ± 0.06） |
| [[s-wang-2023-forgotten-memory-retrieval]] | **成蟲蕈狀體神經元專一的 RNAi 剔除**，訓練前 8 天至訓練後 4 天 | 檢驗「忘掉的記憶」（第 8 天可被輕度再訓練叫回的那一筆）是不是 ARM | **剔除不影響那筆記憶**（圖 4c）。作者另外**驗證了同一套 RNAi 確實減少 ARM**（圖 4d，*p* ＝ 0.0127） |
| [[s-matsuno-2026-age-related-memory-generalization]] | **全身性的 `rsh` 突變株** | 檢驗老化相關的記憶類化是不是來自 ARM 的缺陷 | **`rsh` 突變株照樣出現老化相關類化**（補充圖 S2C），與「ARM 本身不產生類化」（S2B）合起來，把老化類化與 ARM 脫鉤。**本庫只有這兩格的圖說，沒有原圖** |
| [[s-lee-2011-serotonin-dpm-arm]] | **全身性 `rsh^1` 突變株**搭配 pCPA（5HT 合成抑制劑）餵食與訓練後 2 h 冷休克 | 檢驗 5HT 與 Radish 是否作用於同一條 3 h 嫌惡 ARM 路徑 | `rsh^1` 3 h 記憶仍受冷休克顯著扣分（約 25 → 約 11，`**`，n = 8），但餵食 pCPA 毫無進一步影響（約 24 vs 約 22，n = 8；遮蔽效應），反觀 `amn^X8` 對冷休克無感卻被 pCPA 顯著壓低（約 21 → 約 8，`**`），確立 5HT 與 Radish 同路徑 |
| [[s-yang-2016-additive-arm-mb-subsets]] | **成蟲期分葉專一 RNAi（`tub-GAL80ts`，30 °C 7 天，`v39931` 經 qPCR 驗證見 S3A–B）** 與 **`rsh^1` 突變株背景組合** | 區分 `radish` 在 α/β、α′/β′、γ 哪一葉作用，並檢驗 `rsh^1` 殘餘 3 h ARM（PI ≈ 10–17）的來源 | **僅在 α/β（`VT49246`）敲低 `radish` 損害 3 h ARM**（*P = 0.0005），α′/β′ 與 γ 無損；在 `rsh^1` 背景下，阻斷 α′/β′ 輸出或敲低 α′/β′ 的 `octβ2R` 才進一步把殘餘 ARM 打至趨近零（圖 2A–C），確立 `radish` 專一作用於 α/β 路徑 |

> **明確沒有使用的來源**：[[s-yamagata-2015-distinct-reward-dans]] 把「本篇的長期記憶是不是蛋白質合成依賴的那一種」列為未回答的問題，並明寫該篇沒有做 CXM 或 `radish` 的檢驗。

**五篇的操作層次不同，引用時不要混用：** Krashes 2008、Lee 2011 與 Matsuno 2026 用的是全身性突變株（整隻果蠅一輩子都缺），Wang 2023 與 Yang 2016 用的是成蟲、蕈狀體（或分葉）專一、限定時窗的 RNAi（Yang 2016 另結合 `rsh^1` 背景）。**「`radish` 不影響某筆記憶」這句話，在各篇裡指的不是同一個操作。**

## 已知的問題

1. **⚠️ 庫內兩篇對「`radish` 與長期記憶的關係」給出相反的圖像，而兩者測的是不同的記憶。** [[s-krashes-2008-appetitive-ltm-single-session]] 的趨向長期記憶在 `rsh` 突變株中完全消失，**而該篇同時證明這筆記憶需要蛋白質合成**——也就是同一筆記憶同時需要兩套當時被認為互斥的機制。該篇引用的既有架構（Tully et al. 1994；Isabel et al. 2004，兩篇庫內都沒有收）說的是「LTM 不受 `radish` 影響」。**作者自己的結論句是「這對 ARM 與 LTM 在機制上獨立的說法提出了疑問」，不是「推翻」。** 本庫**不把這記為跨來源矛盾**，理由是：被牴觸的那一方（Tully 1994）庫內沒有收，沒有兩個本庫的來源要選。等 Tully 1994 或 Isabel 2004 進庫，這一條要重新判定。
2. **沒有任何一篇做過組織專一的救援。** 三篇裡兩篇是全身突變、一篇是蕈狀體專一的剔除，**沒有一篇把 `radish` 補回特定細胞看記憶會不會回來**。所以庫內對「`radish` 在哪裡作用」沒有正向證據。
3. **本庫沒有收錄 `radish` 的原始論文**（Folkers et al. 1993 的篩選、Folkers et al. 2006 的選殖）。本頁關於「序列不含已知功能域」「蛋白質免疫定位在神經氈」「在 αβ 神經元強烈表現」三項，全部是 [[s-krashes-2008-appetitive-ltm-single-session]] 討論節的二手引述，**本庫沒有看過原文**：`？待查`。
4. **Krashes 2008 提出的機制猜想在庫內零檢驗。** 該篇猜 `radish` 可能在做突觸標記（synaptic tagging），標出哪些突觸要捕捉 dCreb2 依賴的轉錄產物（原文用 "We speculate"、"might function"）。**庫內沒有任何來源做過這個檢驗**，十八年後的今天仍然如此。
5. **`radish` 突變株的非特異效果，庫內只有一篇做過排除。** Krashes 2008 查了蔗糖敏感度（表 1，正常），沒有查嗅覺敏感度（該篇引 Folkers et al. 1993 說已知沒有問題）。Matsuno 2026 的對照設計本庫只有圖說。Wang 2023 因為是條件式 RNAi，發育期的影響本來就被排除。

## 相關

- 概念：[[c-arm-asm]]（本基因是這個概念的操作型定義）、[[c-memory-consolidation]]、[[c-active-forgetting]]
- 同類的分子工具：[[e-cycloheximide]]（區分 LTM 的另一把尺）、[[e-creb]]
- 細胞：[[e-kenyon-cell]]、[[e-mushroom-body]]
- 來源：[[s-krashes-2008-appetitive-ltm-single-session]]、[[s-lee-2011-serotonin-dpm-arm]]、[[s-yang-2016-additive-arm-mb-subsets]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-matsuno-2026-age-related-memory-generalization]]、[[s-yamagata-2015-distinct-reward-dans]]（明寫沒做）
- [[numbers]]
- 待開頁面：`c-cold-shock-anaesthesia`、`c-synaptic-tagging`、`e-crammer`、`e-tequila`
