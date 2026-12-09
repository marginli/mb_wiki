---
title: MB502B 驅動品系（PPL1-γ1pedc，即 PPL101）
created: 2026-12-10
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: low
---

# MB502B 驅動品系（PPL1-γ1pedc，即 PPL101）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **DAN（多巴胺神經元）**：把多巴胺送進某一格蕈狀體區室的細胞。見 [[e-dopaminergic-neuron]]、[[e-mushroom-body]]、[[c-mb-compartment]]。
- **PPL1-γ1pedc ／ PPL101 ／ MB-MP1**：本品系標到的那一型 DAN，支配 γ1 與 pedc 兩格。見 [[e-ppl1-gamma1pedc]]。
- **split-GAL4**：把 GAL4 拆成 AD 與 DBD 兩半。見 [[e-split-gal4]]。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**MB502B 是一條標到 PPL1-γ1pedc 的 split-GAL4。** 建構為 **AD `R52H03` ／ DBD `R14E06`**；完整基因型（含插入位點）為 **`R52H03-AD @attP40, R14E06-DBD @attP2`**，依 [[s-wang-2026-hunger-aggression-mbon11]] 補充表 S1。

**本庫為什麼需要這一頁：兩篇來源用到它，而這兩篇把它指到的細胞型描述得不一樣仔細，引用時必須分辨。** [[s-wang-2026-hunger-aggression-mbon11]] 的圖 4b 圖說明寫「PPL101（以 split-GAL4 驅動品系 MB502B 標記）」，是本庫目前唯一明確的細胞型指派；[[s-huang-2024-dopamine-memory-dynamics]] 只把它列在九條 split-GAL4 的清單裡，**沒有寫它對應哪一型**（該篇的品系—細胞型對照表在延伸表 1，而本庫取得的 PDF 只有表題、沒有內容：`？待查`）。

**它與 [[e-mb320c]]、[[e-mb438b]] 的關係值得記下。** 三條品系在 [[s-wang-2026-hunger-aggression-mbon11]] 裡並列為 PPL101 的三條確認用品系，而**只有 MB502B 的 AD 與 DBD 都與另兩條不同**（MB320C ＝ `ple-AD`／`R22B12-DBD`，MB438B ＝ `R30E11-AD`／`R22B12-DBD`，後兩者共用 DBD）。※ 推論：所以在這三條之中，**MB502B 是最能提供獨立確認的一條**。本庫未見任何來源討論這一點。

本庫目前只有兩篇來源用它、其中一篇沒指派細胞型，所以這一頁的 `confidence` 標 `low`。

## 庫內誰用了它

| 來源 | 效應子與操作 | 得到什麼 |
|---|---|---|
| [[s-huang-2024-dopamine-memory-dynamics]] | 列在九條 Janelia split-GAL4 的清單裡（皆與 `w1118` 回交五代），用來在五型 PPL1 與六型 MBON 表現電壓指示劑 `pAce` | **哪一格實驗用了它、它指到哪一型，該篇正文與各圖說都沒有指出**（對照表在延伸表 1，PDF 缺內容）：`？待查` |
| [[s-wang-2026-hunger-aggression-mbon11]] | 驅動 `GtACR1` 抑制 PPL101：(1) 單獨抑制（圖 3d）；(2) **與 [[e-mb085c]] 同時抑制**做上位實驗（圖 4b）；(3) 驅動 `Kir2.1` 沉默 PPL101 的同時光活化 MBON11（圖 4d–4e） | 單獨抑制 → 撲擊比值上升（*P* ＝ 2.77 × 10⁻⁶）。同時抑制兩者的結果與單獨抑制 MBON11 無差異（*P* ＝ 0.10）、與單獨抑制 PPL101 有差異（*P* ＝ 1.50 × 10⁻⁴）→ **MBON11 在下游**。⚠️ 該篇補充表 S2 的圖 3d 有兩列數值完全相同（兩個不同的對照基因型，都是 11 對 35 對、*P* 都是 2.77 × 10⁻⁶），本庫無法判定是巧合還是抄錄重複 |

## 引用時的陷阱

1. **只有一篇來源明確指派了細胞型**，另一篇沒有（見「是什麼」）。引用「MB502B 標到 PPL1-γ1pedc」時要引 [[s-wang-2026-hunger-aggression-mbon11]]，不要引 Huang 2024。
2. **本庫沒有任何來源重新檢查它的表現範圍。** 它是否也弱標到其他 PPL1（如 [[e-mb438b]] 弱標 PPL1-α2α′2 那樣）：`？待查`。
3. **[[s-wang-2026-hunger-aggression-mbon11]] 的圖 4b 是上位實驗，而它的主要論據是一個「無差異」**（*P* ＝ 0.10）。該篇另外在圖 4e 顯示沉默 PPL101 之後 MBON11 的效果變得不一致（有些個體下降、有些大幅上升），所以不能把「MBON11 在下游」讀成「PPL101 可有可無」。

## 相關

- 細胞：[[e-ppl1-gamma1pedc]]、[[e-mbon-gamma1pedc]]、[[e-dopaminergic-neuron]]
- 同一型的其他品系：[[e-mb320c]]、[[e-mb438b]]、[[e-th-gal4]]
- 其他 PPL1 品系：[[e-mb504b]]、[[e-mb058b]]、[[e-mb099c]]
- 工具：[[e-split-gal4]]、[[e-gtacr1]]、[[e-kir2-1]]
- 主題：[[t-dopamine-to-plasticity]]、[[t-mbon-dan-feedback]]
- 來源：[[s-huang-2024-dopamine-memory-dynamics]]、[[s-wang-2026-hunger-aggression-mbon11]]
