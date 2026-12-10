---
title: FlyWire 全腦連結體與平台（FlyWire）
created: 2026-11-30
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: medium
---

# FlyWire 全腦連結體與平台（FlyWire）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **FlyWire**：這個名字同時指兩件事——(1) 以 [[e-fafb]] 影像體積為底、經自動分段加社群校對而成的**成年雌果蠅全腦連結體**；(2) 一個**協作校對與發布平台**，別份連結體（例如 BANC）也在上面校對與發布。本頁把兩者分開寫，因為庫內三篇用的不是同一件。
- **Codex**：FlyWire 連結體的網頁查詢介面（<https://codex.flywire.ai/>），可依型別、神經氈、突觸數檢索。
- **版本（v630 等）**：FlyWire 的校對持續進行，資料以版本快照發布；**不同版本的突觸數會變**，引用時要寫版本。
- **自動分段**：由機器把電顯影像切成一顆一顆神經元，再由人校對。與逐顆人工追蹤（見 [[e-catmaid]]）的錯誤來源完全不同。
- **標記**：`※ 推論`＝本庫推得、原文沒明說；`？待查`＝要靠其他資料確認。

## 是什麼

FlyWire 把 [[e-fafb]] 這份「只有影像、還沒標出誰是誰」的體積，變成一份可以逐顆查詢、逐突觸計數的全腦接線圖，**而且兩邊視葉都在裡面**——這正是 [[e-hemibrain]] 缺的部分（hemibrain 只有半邊中央腦，視葉神經氈未完整重建）。

**對本庫而言，FlyWire 的用途有三個層次，而三者的可信度不同：**

1. **當主資料集**，自己跑全腦範圍的統計（[[s-ganguly-2024-visual-inputs-to-kc]]）。
2. **當查詢工具**，去確認「某兩型細胞之間有沒有突觸、有幾個」（[[s-frances-2026-sugar-sensor-ltm]]）。
3. **當發布平台**，資料其實是別份連結體（[[s-minnick-2026-untrained-connectome]] 的 BANC）。

第三種**不是 FlyWire 連結體的資料**。把三者混寫成「用 FlyWire 做的」，等於把一隻腦的接線圖和另一隻腦的接線圖算成同一份。

FlyWire 的體素大小、神經元總數與校對人時，庫內沒有任何來源頁寫出：`？待查`。

## 庫內的用法

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-ganguly-2024-visual-inputs-to-kc]] | **主資料集**，用 v630 版本，經 Codex 取得逐顆神經元與突觸清單；傳遞物質直接採用 Codex 中已列的預測值 | 全腦 7,851 顆視覺投射神經元中，469 顆是兩側 KCγ-d 的直接或間接輸入；左半腦 3,933 顆 VPN 中 49 顆直接接到 KCγ-d；KCγ-d 左 147／右 148 顆 |
| [[s-minnick-2026-untrained-connectome]] | **只用平台**：資料是 BANC（雌果蠅的腦與腹神經索重建），經 FlyWire 平台發布、由 BANC-FlyWire Consortium 校對與標註 | 整份腦與腹神經索的脈衝網路模擬；**與 FlyWire 連結體不是同一隻果蠅** |
| [[s-frances-2026-sugar-sensor-ltm]] | **當查詢工具**：在 FAFB／FlyWire 中找出接到 dFB 神經元的上游，鎖定一對預測為膽鹼性的 FB.5／FB.6 神經元（細節在該篇的 Supplementary Note 與 Supplementary Tables 7、8，**本庫 2026-12-01 已取得**） | FB.5/6 → dFB 共 **89 個突觸**，位於不對稱體後部；圖上另畫了 7 顆 dFB 的取樣。**未報告版本。** 補充資料補上的型別與分母：dFB ＝ **vDeltaA** 型別、作者認定 21 顆；FB.5/6 ＝ **CB.FB2G0** 型別，對那 21 顆的突觸共 **147 個（佔牠們全部輸入的 7%）**，其中 13 顆直接接受輸入；FB.5/6 自己的總輸出仍未報告 |
| [[s-reyes-2026-vpm3-sleep-arousal]] | **當查詢與作圖工具**：以 codex.flywire.ai 產生 OA-VPM3 的骨架重建圖（圖 5C），並以「10 個以上突觸」為門檻篩出關鍵輸入／輸出（圖 9F） | **該篇唯一寫出來的連結體門檻就是這個 10 個突觸**；其餘關於「前幾名」的敘述都沒有給門檻。**未報告版本。** 本庫補一條：圖 5C 的骨架來自 FlyWire（雌性全腦），而同一張圖其餘各格的功能影像是雄蠅腦，該篇沒有標註這個差異 |
| [[s-wang-2026-hunger-aggression-mbon11]] | **v783**。畫 MBON11 的上下游接線圖（補充圖 3b 左半，與 hemibrain 的圖 3b 對應）；傳遞物質預測門檻設 **0.8**（hemibrain 那邊設 0.6） | 同樣以 PPL101 為最大單一輸入（**894 個突觸**）。**約 80% 的 PPL101–MBON11 突觸被判為多巴胺性**（hemibrain 在 0.6 門檻下是 40%）。⚠️ 與 hemibrain 的差距可達 17 倍（見 [[e-hemibrain]] 與該來源頁 3.11）；**FlyWire 那一張圖沒有畫 DAN^feedback^ 節點**，所以兩張圖的節點數是 13 對 12 |
| [[s-wang-2026-sp-convergence-divergence]] | 當成 hemibrain 結論的獨立驗證集：用同一套流程重跑一遍上原腦神經元的篩選、分群與匯聚—發散統計 | v783 的 SPIN **2,844** 顆 ＝ 左 **1,479** ＋ 右 **1,365**（「追得好」的門檻改成突觸總數 ≥ **40**）。UMAP 參數與群數都與 hemibrain 不同（鄰居 32／3 維／最小距離 0.13 → 12 群，hemibrain 是 36／3／0.1 → 15 群），論文沒說明為何要調。⚠️ **兩份資料的傳導物質組成對不上**：FlyWire SPIN 前三名是麩胺酸 49%／乙醯膽鹼 43%／GABA 5%，**多巴胺不在前三名**，而 hemibrain SPIN 的多巴胺是 16%。論文把 FlyWire 當成「結論可重現」的證據，沒有處理這個落差 |

各篇引用的數字見 [[numbers]]。

## 引用時的陷阱

1. **「用 FlyWire」有三種意思**（見上）。寫這句話時要同時寫出是哪一種，否則讀者無從判斷錯誤來源。
2. **沒寫版本的突觸數不可直接並排比較。** FlyWire 的校對持續進行；[[s-ganguly-2024-visual-inputs-to-kc]] 寫了 v630，[[s-frances-2026-sugar-sensor-ltm]] **沒有寫版本**（`？待查`），所以後者的 89 個突觸對應哪一次快照無法確定。
3. **連結體給的是「有沒有接、接幾個」，不是「傳的是什麼」。** FlyWire 中的傳遞物質是機器預測（逐突觸準確率 FAFB 88%、hemibrain 79%，見 [[c-neurotransmitter-prediction]]）。[[s-frances-2026-sugar-sensor-ltm]] 的 FB.5/6「預測為膽鹼性」就是這種預測；該篇另外以 ChAT 敲低的行為結果支持它，**但沒有直接量過傳遞物質**。
4. **突觸數要有分母才有意義。** 89 這個數字在 FB.5/6 的全部輸出裡佔多少、在 dFB 收到的全部輸入裡佔多少，[[s-frances-2026-sugar-sensor-ltm]] 的正文與圖說都沒有報告。**2026-12-02 由該篇補充表 8 補上了其中一半的分母**：FB.5/6 所屬型別 CB.FB2G0 對那 21 顆 dFB 的突觸共 147 個，佔那 21 顆全部輸入突觸的 7%，在前十名的上游型別裡排第六（最大的是 dFB 自己互連的 22%）。**另一半分母仍然缺**：FB.5/6 自己的全部輸出有多少，補充資料沒有給。所以現在可以說「這不是 dFB 的主要輸入」，但仍不能說「這是 FB.5/6 的主要輸出」。
5. **型別名稱要寫到亞型，而本篇沒有。** 該篇補充資料只寫 dFB 屬 `vDeltaA`。本機的 FlyWire v783 標註檔（`Supplemental_file1_neuron_annotations.tsv`，Schlegel 等 2023 的附檔）把這個名稱分成兩個亞型：**vDeltaA_a 共 55 顆、vDeltaA_b 共 26 顆**（兩半腦合計，本庫 2026-12-02 自行統計）。該篇認定的 21 顆落在哪一個亞型、或橫跨兩個，論文沒有說，補充表 7 給的是 `FB.1144` 這類細胞編號、不是 FlyWire 的 root id，所以本庫無法對應：`？待查`。**引用時寫 `vDeltaA`（照原文），不要自己補成 `vDeltaA_a`。**
6. **FlyWire 與 hemibrain 的數值不可互換。** 兩份是不同的果蠅、不同的重建流程；[[numbers]] 已經登記過一次「兩個 49 條 VPN 不是同一群」的巧合。

## 相關

- 底下的影像體積：[[e-fafb]]；另一份連結體與它的介面：[[e-hemibrain]]、[[e-neuprint]]
- 追蹤與比對工具：[[e-catmaid]]、[[e-nblast]]
- 方法：[[c-neurotransmitter-prediction]]
- 來源：[[s-ganguly-2024-visual-inputs-to-kc]]、[[s-minnick-2026-untrained-connectome]]、[[s-frances-2026-sugar-sensor-ltm]]
- 待開頁面：`e-codex`（FlyWire 的查詢介面）、`e-banc`（腦與腹神經索連結體）
