---
title: NAVis（神經解剖分析的 Python 套件）
created: 2026-12-08
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: medium
---

# NAVis（神經解剖分析的 Python 套件）

**庫內三篇用來查詢與分析連結體的 Python 套件。** 它不是資料，是工具：連結體資料放在 neuPrint 等伺服器上（[[e-neuprint]]），NAVis 負責把神經元的骨架、突觸座標與連結表抓下來、對齊到共同的腦模板、再算形態相似度。**本頁的用途是記下庫內各篇用的版本**——版本不同可能影響形態比對與座標轉換的結果，而三篇用的版本都不一樣。

## 是什麼

NAVis（**N**euron **A**nalysis and **Vis**ualization）是 natverse 這一套工具的 Python 版（R 版叫 nat）。庫內各篇實際用到的功能有三類：

- **查詢連結體**：透過 `neuprint-python` 介面抓某一型神經元的骨架與連結表（Chan 2026、Jovanoski 2023）。
- **座標轉換**：用 `navis-flybrains` 把不同資料集的神經元搬到同一個腦模板（例如 JRC2018F），不同隻腦的細胞才能比對（Ganguly 2024）。
- **形態相似度**：配合 [[e-nblast]] 做全對全比對，用來把一份連結體裡的細胞配到另一份上（Ganguly 2024）。

## 版本與規模（庫內各篇寫明的版本）

| 來源 | 版本 | 用它做什麼 |
|---|---|---|
| [[s-jovanoski-2023-reward-seeking-despite-punishment]] | **1.3.0** | 以 Python 查 hemibrain v1.2.1，撈出 β′2／γ4／γ5 共 86 顆 DAN 的上游；分群另用 natverse（R），網路圖用 Cytoscape 3.9.1 |
| [[s-ganguly-2024-visual-inputs-to-kc]] | **1.3.1**（另有 `fafbseg-py` 1.13.0、`flybrains` 0.2.6、`neuprint-python` 0.4.25） | 把 FlyWire 的視覺 KC 與投射神經元轉到 JRC2018F，再 NBLAST 對 hemibrain 全庫做一對一指派（可信度只有 66%，見該頁） |
| [[s-chan-2026-biased-connectivity-categorization]] | **⚠️ 同篇兩個值**：關鍵資源表寫 **v1.10.0**，參考文獻 60 寫 **Version 1.11.0**（Zenodo doi:10.5281/zenodo.18801093） | 以 neuprint 介面查 hemibrain v1.2.1 與 male-cns v0.9：50 型單小球 PN → 全部 KC 的連結矩陣（門檻權重 > 4）與鈕扣的三維座標 |
| [[s-wang-2026-hunger-aggression-mbon11]] | 版本號未印出：`？待查` | 重建 MBON11 與 PPL101 的骨架與體積圖（圖 3a、3c、圖 5a 內嵌圖）；搭配 `navis-flybrains` 在 hemibrain、FlyWire 與 male-cns 三份連結體之間做模板轉換 |
| [[s-wang-2026-sp-convergence-divergence]] | 版本號未印出（只給 GitHub 連結）：`？待查` | 讀取骨架、計算每個突觸位點到推定軸突起始段（AIS）的**測地距離**，並以可擴展力導向配置演算法把 3D 形態攤成 2D 樹狀圖（圖 5A、5B，圖 6）。⚠️ 圖 5 的圖說三處把距離單位寫成 **mm**，而圖 5C、5P–5S 的橫軸明寫 **µm**、刻度到 240 |

**庫內沒有任何一篇說明版本差異會不會改變結果**：`？待查`。從 1.3.x 到 1.10／1.11 跨了好幾個主版本，而 Ganguly 2024 的跨資料集配對正是最可能受影響的那一類分析。

## 已知的問題

1. **⚠️ [[s-chan-2026-biased-connectivity-categorization]] 自己的兩處版本號不一致**（v1.10.0 對 v1.11.0）。這是單篇自身不一致，不需裁決（已登記於 [[syn-contradictions]] 第二節）。本庫引用時兩個都寫。
2. **「用 NAVis 查到的數字」與「資料集本身」要分開記。** 連結門檻、是否合併多鈕扣、要不要把弱連結歸零，全部是使用者的選擇，不是 NAVis 的性質。Chan 2026 的門檻是權重 > 4，[[s-li-2020-mb-connectome]] 在萼部用 25 個突觸——**兩篇的連結數不能並列**（見 [[e-projection-neuron]] 的陷阱）。
3. **本庫沒有收錄 NAVis 的原始發表**，所以它的功能範圍在庫內只能從三篇的方法節反推。

## 相關

- [[e-neuprint]] — 連結體的查詢伺服器；NAVis 是它的其中一種客戶端
- [[e-nblast]] — 形態相似度的演算法，庫內由 NAVis 呼叫
- [[e-hemibrain]] — 三篇都用它當資料來源
- [[s-chan-2026-biased-connectivity-categorization]]、[[s-ganguly-2024-visual-inputs-to-kc]]、[[s-jovanoski-2023-reward-seeking-despite-punishment]] — 庫內用它的三篇
