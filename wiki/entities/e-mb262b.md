---
title: MB262B 驅動品系（MBON-γ1pedc>α/β，即 MVP2）
created: 2026-12-10
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: low
---

# MB262B 驅動品系（MBON-γ1pedc>α/β，即 MVP2）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **MBON（蕈狀體輸出神經元）**：接收 Kenyon 細胞訊號、推動果蠅靠近或走開的細胞，依樹突所在的區室命名。見 [[e-mbon]]、[[e-mushroom-body]]、[[c-mb-compartment]]。
- **MVP2 ／ MBON-γ1pedc>α/β ／ MBON11**：本品系標到的那一型，每半腦一顆、放 GABA。三個名字指同一顆細胞。見 [[e-mbon-gamma1pedc]]。
- **split-GAL4**：把 GAL4 拆成 AD 與 DBD 兩半，兩半都在的細胞才表現外加基因。見 [[e-split-gal4]]。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**MB262B 是 Janelia 為 MBON-γ1pedc>α/β 建立的三條 split-GAL4 之一**（另兩條是 [[e-mb112c]] 與 [[e-mb085c]]；見 [[s-aso-2014-mb-architecture]] 表 1）。建構為 **AD `R52B07` ／ DBD `R52H01`**（依 [[e-split-gal4]] 的對照表）。[[s-wang-2026-hunger-aggression-mbon11]] 的補充表 S1 印出完整基因型，含插入位點：**`R52B07-AD @attP40, R52H01-DBD @attP2`**。

**本庫為什麼需要這一頁：它在本庫一直扮演「第二條確認用品系」的角色，而這個角色有一個結構性的弱點。** MB262B 與 [[e-mb085c]] 用的是**同一對增強子，只是 AD 與 DBD 對調，連插入位點也不同**（MB085C ＝ `R52H01-AD @VK00027, R52B07-DBD @attP2`）。※ 推論：兩條品系的標記範圍因此高度相關，所以「MB085C 加 MB262B 都看到效果」在排除脫靶上的力道弱於「MB085C 加 MB112C」（後者的增強子完全不同）。**本庫未見任何來源討論這一點，而兩篇用到 MB262B 的來源都是把它當成獨立的第二條品系。**

本庫目前只有兩篇來源用它，所以這一頁的 `confidence` 標 `low`。

## 庫內誰用了它

| 來源 | 效應子與操作 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mbon-valence]] | `shibire^ts1^` 阻斷；在顏色—電擊記憶那一組當第二條確認用品系 | 強效應子篩檢先找到 MB112C，再以 MB262B 與 [[e-mb085c]]（後者標為「資料未示」）確認同一型。該篇把這三條並列為 MBON-γ1pedc>α/β 的品系 |
| [[s-wang-2026-hunger-aggression-mbon11]] | `CsChrimson` 活化與 `GtACR1` 抑制（與 [[e-mb085c]]、[[e-mb112c]] 並列的三驅動品系矩陣）；另有 `dTrpA1`／`Kir2.1` 的熱遺傳版本 | 活化 → 食物圓室裡撲擊頻率比值上升；抑制 → 下降。三條品系在兩個方向上都一致（十二組兩兩比較的 *P* 介於 1.60 × 10⁻⁴ 與 4.06 × 10⁻¹⁹） |

## 引用時的陷阱

1. **它與 [[e-mb085c]] 不是互相獨立的確認。** 見「是什麼」。
2. **它操作的是兩顆細胞**（每半腦一顆），驅動品系不分左右。
3. **本庫沒有任何來源用它做過成像或電生理**，兩篇都只用它做行為操作。
4. **BDSC 編號本庫尚未查得：`？待查`。**

## 相關

- 細胞：[[e-mbon-gamma1pedc]]、[[e-mbon]]
- 同一型的其他品系：[[e-mb085c]]、[[e-mb112c]]
- 工具：[[e-split-gal4]]、[[e-cschrimson]]、[[e-gtacr1]]、[[e-shibire-ts]]、[[e-dtrpa1]]、[[e-kir2-1]]
- 主題：[[t-mbon-to-action]]
- 來源：[[s-aso-2014-mbon-valence]]、[[s-wang-2026-hunger-aggression-mbon11]]
