---
title: R52H09 驅動序列（split-GAL4 的其中一半）
created: 2026-12-08
updated: 2026-12-08
tags: [entity, active, cross-domain]
confidence: low
---

# R52H09 驅動序列（split-GAL4 的其中一半）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **增強子片段（enhancer fragment）**：一段基因組 DNA，決定接在它後面的工具在哪些細胞被做出來。Janelia 的 GMR 系列以「R」加編號命名（R13F02、R52H09……）。
- **split-GAL4**：把 GAL4 拆成「抓 DNA」的 DBD 與「啟動表現」的 AD 兩半，**兩半都在的細胞才有作用**（見 [[e-split-gal4]]）。同一段增強子片段可以做成 AD 半，也可以做成 DBD 半。
- **著陸位（attP40、attP2）**：轉殖基因插入基因組的固定地點；同一個構築插在不同著陸位，表現量可能不同。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**R52H09 在本庫出現時從來不是一條完整的驅動品系，而是 split-GAL4 的其中一半——而且兩半都當過。**

- 當 **DBD 半**（`R52H09-ZpGAL4DBD`／`R52H09-GAL4.DBD`，插在 attP2）時，它與 [[e-r13f02]] 的 AD 半配成 [[e-mb010b]]，標記**蕈狀體全部的葉**。
- 當 **AD 半**（`R52H09-p65ADZp`，插在 attP40）時，它與 `R34A03-ZpGAL4DBD` 配成 **MB186B**，標記 **α′/β′ 葉**。

**兩種配對標到的範圍差很多，而那是另一半決定的，不是 R52H09 決定的。** 所以「R52H09 標到哪些細胞」這個問題在本庫**沒有答案**：兩篇來源都只在品系構築表裡列出它，沒有任何一篇單獨表現過它、也沒有任何一篇報告過它自己的表現圖樣。`？待查`

## 版本與規模（庫內出現過的配對）

| 形式與著陸位 | 配對的另一半 | 組成的品系 | 標記範圍 | 來源 |
|---|---|---|---|---|
| `R52H09-ZpGAL4DBD`（attP2） | `R13F02-p65ADZp`（attP40） | **MB010B** | 蕈狀體全部的葉 | [[s-vogt-2014-shared-visual-olfactory-circuits]] 方法表（引 Bräcker et al. 2013）、[[s-chen-2026-sleep-sk-pattern-separation]] |
| `R52H09-p65ADZp`（attP40） | `R34A03-ZpGAL4DBD`（attP2） | **MB186B** | α′/β′ 葉 | [[s-vogt-2014-shared-visual-olfactory-circuits]] 方法表 |

> **同一段片段在兩個品系裡插在不同的著陸位**（DBD 版在 attP2、AD 版在 attP40）。兩篇都沒有討論這件事會不會改變表現量。

## 庫內的用法

| 來源 | 形式 | 用來做什麼、得到什麼 |
|---|---|---|
| [[s-vogt-2014-shared-visual-olfactory-circuits]] | 兩種形式都用：DBD 半組成 MB010B、AD 半組成 MB186B | 以 [[e-shibire-ts]] 阻斷不同範圍的 Kenyon 細胞，比較顏色記憶與氣味記憶。MB010B（全葉）在獲得與提取兩段都必要；**MB186B（α′/β′）在顏色記憶上「沒有偵測到差異」（約 111% 與 107%）**，而該篇據此主張 α′/β′ 只管氣味——本庫已記下這是一個沒有功效分析的陰性結果（見該頁限制第 3 與第 7 條） |
| [[s-chen-2026-sleep-sk-pattern-separation]] | DBD 半（`R52H09-GAL4.DBD`） | 與 `R13F02-p65.AD` 組成 [[e-mb010b]]，在全部 Kenyon 細胞中表現鈣感測器、SPARC 標記或光遺傳工具（見 [[e-sparc]]）。**該篇從不寫 `MB010B` 這個名字**（只在關鍵資源表列出），基因型一律把兩半拆開寫 |

## 已知的問題

- **庫內沒有任何一篇報告 R52H09 自己的表現圖樣。** 它在兩篇裡都只是構築的一半，所以本頁無法回答「它標到幾類 KC」或「它有沒有蕈狀體以外的表現」。`？待查`
- **MB186B 的標記範圍只有一篇來源，而那一篇的關鍵結果是陰性的。** 要引用「α′/β′ 不參與顏色記憶」時，依據是 MB186B 的一組 shi^ts^ 實驗，不是 R52H09 本身。
- **與 [[e-r13f02]] 不同，本頁兩篇都沒有用過它的完整 GAL4 或 LexA 版本**，所以「R52H09-GAL4」這個名字在本庫不指任何實際使用過的品系。

## 相關

- 片段與品系：[[e-r13f02]]、[[e-split-gal4]]、[[e-mb010b]]、[[e-mb008b]]
- 工具：[[e-shibire-ts]]、[[e-gcamp]]、[[e-sparc]]
- 細胞：[[e-kenyon-cell]]、[[e-mushroom-body]]
- 來源：[[s-vogt-2014-shared-visual-olfactory-circuits]]、[[s-chen-2026-sleep-sk-pattern-separation]]
- 待開頁面：`e-r34a03`（MB186B 的另一半，目前只有一篇）
