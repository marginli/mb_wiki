---
title: MB060B（PPL1 的 split-GAL4 驅動品系）
created: 2026-12-02
updated: 2026-12-02
tags: [entity, active, cross-domain]
confidence: medium
---

# MB060B（PPL1 的 split-GAL4 驅動品系）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體、葉、區室**：蕈狀體（mushroom body）是果蠅腦中把氣味與好壞經驗連起來的構造；Kenyon 細胞（KC）的軸突排成幾條「葉」，每條葉沿長度切成一格一格的「區室」（γ1pedc、α′2α2、α3 等），細胞以所在區室命名（見 [[e-mushroom-body]]、[[c-mb-compartment]]）。
- **DAN、PPL1**：多巴胺神經元；PPL1 群多傳遞懲罰（見 [[e-dopaminergic-neuron]]）。
- **split-GAL4**：把 GAL4 拆成兩半、分別由兩個啟動子驅動，只有兩半都在的細胞才有作用，用來把表現範圍縮小到少數細胞型（見 [[e-split-gal4]]）。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**MB060B 是 Aso 2014a 做出的 92 個蕈狀體 split-GAL4 品系之一，標到 PPL1 群的多巴胺神經元。** 它在本庫裡值得單獨一頁，原因不是它被用得多，而是**它的表現範圍在原始論文裡就有兩種寫法，而後續使用者各自挑了一種**：

- [[s-aso-2014-mb-architecture]] 的**表 1** 把 MB060B 與 MB065B 並列為 **PPL1-α3** 這一型的驅動品系；
- 同一篇的**圖 11F 圖說**寫 "The image was generated from line MB060B, **which expresses in four types of PPL1 neurons**"。

兩處不矛盾——表 1 列的是「這一型可以用哪些品系標到」，不是「這條品系只標這一型」（這條通則寫在 [[e-split-gal4]]）——但**引用時差別很大**：用它做的因果實驗，結論只能停在「PPL1 這一群」。[[s-matsuno-2026-age-related-memory-generalization]] 明確採用四型的寫法（γ2α′1、α′3、α′2α2、α3），[[s-wang-2023-forgotten-memory-retrieval]] 則把它當成 PPL1-α3 的第二條品系用來重現 MB630B 的結果。

**四型的名單**：PPL1-γ2α′1（[[e-ppl1-gamma2alpha1]]）、PPL1-α′3（[[e-ppl1-alpha3prime]]）、PPL1-α′2α2（[[e-ppl1-alpha2alpha2]]）、PPL1-α3（[[e-ppl1-alpha3]]）。這份名單出自 Matsuno 2026 的討論節（引 Aso 2014a）；Aso 2014a 圖 11F 只說「四型」，**沒有在圖說裡逐一點名是哪四型**（？待查：Aso 2014a 補充檔 1 的「品系 → 細胞型」反向對照表，本庫未取得）。

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mb-architecture]] | 品系的原始發表。表 1 列為 PPL1-α3 的品系之一（另一條是 MB065B）；圖 11F 以 MCFO 單細胞標記，用它示範三型 PPL1 的末梢分屬不同區室 | 圖 11F 圖說明寫它「在四型 PPL1 表現」。本篇沒有用它做行為或生理操作 |
| [[s-wang-2023-forgotten-memory-retrieval]] | 當成 **PPL1-α3** 的第二條品系，驅動 shi^ts^ 在輕度再訓練時阻斷輸出，重現 MB630B 的結果（補充圖 6） | 分數顯著高於兩個對照（p ＝ 0.0095、0.0040）。**該頁的結論歸給 PPL1-α3，而這條品系還標到另外三型**——本庫在此註明這個限制 |
| [[s-matsuno-2026-age-related-memory-generalization]] | 當成 **PPL1 群**的品系，用於五種操作：敲低 *klg*（圖 3A）、表現 iGluSnFR 量麩胺酸（圖 3B、3C）、螢光素酶量活動（圖 4A–4C）、GCaMP 量鈣振盪（圖 4D、4E）、DREADD 雙向操作與 NR1 的敲低與過表現（圖 5） | 全篇關於 PPL1 的因果結論都來自這一條品系。成像的 ROI 畫在 α2α′2 區室；**但方法節寫垂直葉的 ROI 對應「MB1 與 MP1」多巴胺神經元，MP1 是 PPL1-γ1pedc 的舊名**，不在它列出的四型之內（⚠️ 該篇自身不一致，見該頁「問題與限制」第 2 條） |

## 引用時的陷阱

1. **「表 1 列出某品系」不等於「該品系只標這一型」。** 這條通則的實例就是 MB060B（見 [[e-split-gal4]]）。庫內兩篇使用者對它的範圍採取了不同寫法，兩種都有原文依據。
2. **用它得到的因果結果不能歸給單一型。** Wang 2023 用它重現 PPL1-α3 的結果時，另外三型也被一起阻斷；嚴格說那一組重現的是「這條品系標到的 PPL1 群」。該篇的主要品系 MB630B 是否更窄，本庫沒有資料（？待查）。
3. **成像的 ROI 位置不等於訊號的細胞來源。** Matsuno 2026 把 ROI 畫在 α2α′2，但四型中有三型的末梢不在那一格；ROI 選在哪裡會決定量到的是哪一型的訊號，而論文沒有討論這件事。
4. **本庫沒有任何一篇報告過它標到幾顆細胞。** Aso 2014a 表 1 給的是各型 DAN 的顆數（PPL1-α3 每半腦 1 顆），不是這條品系的總數。

## 相關

- 品系與工具：[[e-split-gal4]]、[[e-mb504b]]、[[e-mb099c]]、[[e-shibire-ts]]、[[e-gcamp]]、[[e-gal80ts]]
- 它標到的細胞型：[[e-ppl1-gamma2alpha1]]、[[e-ppl1-alpha3prime]]、[[e-ppl1-alpha2alpha2]]、[[e-ppl1-alpha3]]；細胞群：[[e-dopaminergic-neuron]]
- 概念：[[c-mb-compartment]]
- 主題：[[t-dopamine-to-plasticity]]、[[t-mbon-dan-feedback]]
- 來源：[[s-aso-2014-mb-architecture]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-matsuno-2026-age-related-memory-generalization]]
