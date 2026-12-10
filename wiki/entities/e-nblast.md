---
title: NBLAST 形態比對演算法（NBLAST）
created: 2026-11-24
updated: 2026-11-30
tags: [entity, active, cross-domain]
confidence: medium
---

# NBLAST 形態比對演算法（NBLAST）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **NBLAST**：比較兩顆神經元形態相似度的演算法（Costa et al. 2016），輸出一個分數。
- **骨架（skeleton）**：把神經元的分枝簡化成一串有連接關係的點。
- **dotprops**：把骨架轉成「位置 ＋ 局部走向」的點雲，NBLAST 比的就是這個；`k` 是估局部走向時取幾個鄰居。
- **修枝（prune twigs）**：砍掉短於某長度的細枝。電顯重建會產生大量細枝，不砍會主導分數。
- **CBLAST**：NBLAST 的連結度版本，用「輸入輸出分配到哪些細胞型」而不是形狀定義相似度。
- **模板腦（如 JRC2018F）**：把不同個體的腦對位到同一個座標系所用的參考腦。
- **標記**：`※ 推論`＝本庫推得、原文沒明說；`？待查`＝要靠其他資料確認。

## 是什麼

**NBLAST 回答的是「這兩顆細胞長得像不像」，不是「這兩顆是不是同一型」。** 它把兩顆神經元各自轉成帶方向的點雲，逐點找最近的對應點，依距離與走向夾角打分再彙總。庫內兩篇用它產生結果，而**用途完全不同**：[[s-li-2020-mb-connectome]] 用它在**同一隻腦內**把細胞分成亞型，[[s-ganguly-2024-visual-inputs-to-kc]] 用它在**兩隻腦之間**配對同一顆細胞。前者要的是分群，後者要的是一對一指派，**兩者對分數的要求不一樣，而兩篇都沒有校正過自己用的門檻。**

[[s-aso-2023-upwind-neurons]] 的本頁用語也定義了 NBLAST（它以 [[e-mcfo]] 單細胞影像比對 hemibrain 找品系標到的細胞），但**該來源頁沒有記錄它實際怎麼跑、用了什麼參數**，所以不列入下表。

**[[s-li-2020-mb-connectome]] 寫出的參數**（引用該篇的任何分型結果時要一併帶上）：骨架用 R natverse 下載，補洞並以細胞體為根；必要時用 `nat::simplify_neuron` 簡化成一條主幹。NBLAST 之前**縮放成微米、重取樣步長 1 µm、轉 dotprops 用 k = 5**；修枝用 `nat::prune_twigs`，**KC 用 twig_length = 2、DAN 用 5**（DAN 不做 simplify，以保留樹突與軸突的細微差異）。

## 庫內的用法

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-li-2020-mb-connectome]] | 同一隻腦內分群。KC：**逐步人工 NBLAST ＋ 人工覆核**；DAN：NBLAST ＋ 人工檢視，圖 28 的階層分群用 Euclidean 距離 ＋ average linkage。所有 NBLAST 分群另以 **CBLAST 獨立驗證**，少數不一致以人工檢查解決 | **1,927 顆 KC 分成 14 個亞型**（10 個主型 ＋ 4 顆胚胎期生成的 KCγs）；15 個區室底下拆出 **40 個 DAN 亞型／功能群**（34 PAM ＋ 6 PPL1）。**人工介入的規模寫在方法節最末：KC 分型過程產生了 17 次重新指派，正文完全沒提** |
| [[s-ganguly-2024-visual-inputs-to-kc]] | 跨連結體配對。先用全對全 NBLAST ＋ 階層分群定出 VPN／LVIN 的形態型別（再以人眼比對微調）；再用 `navis-flybrains` 把 FlyWire 左半腦的網格轉到 **JRC2018F** 模板，對 hemibrain 全庫比對，**取正反向分數平均、反覆指派到一對一** | 作者報告**對 66% 的 VPN／LVIN 找到可信對應（分數 > 0.5）**；配對成功者在兩份資料中對 KCγ-d 的突觸數「高度相關」（**但論文沒給相關係數或 p 值**），合併兩個連結體的 PCA 同樣看不出刻板性 |
| [[s-wang-2026-sp-convergence-divergence]] | 用於把 FlyWire 的神經元與 hemibrain 的細胞型對應起來，使同一套 SPIN 篩選流程能在兩份資料上跑 | 兩份資料各自算出 1,411（hemibrain 右半腦）與 2,844（FlyWire 兩側）顆 SPIN。**細胞型的對應品質沒有報告任何數值**（沒有給相似度分數或錯配率），而 FlyWire 的分群數與參數都與 hemibrain 不同 |

各篇引用的數字見 [[numbers]]。

## 引用時的陷阱

1. **分數不是機率，而庫內唯一用過的門檻沒有校正依據。** [[s-ganguly-2024-visual-inputs-to-kc]] 把 0.5 當「可信」，但該篇圖 7A 自己的四個範例就顯示問題：**0.677 與 0.679 幾乎同分，兩對的視覺相似程度卻明顯不同**；0.5 這條界線剛好落在範例最稀疏的區間，論文沒有給驗證依據（見該頁第 5 條）。
2. **用它報出來的比例，本庫稽核時對不上圖。** 「66% 找到可信對應」與圖 7A 直方圖判讀出的約 94% 相差很大（該頁第 8 條，⚠️ 兩者之一的分母不是「該篇資料集的 VPN／LVIN」）。**引用 66% 時要知道本庫對它存疑。**
3. **它只看形狀，看不到接線——所以兩篇都另外加了一層。** [[s-li-2020-mb-connectome]] 跑 CBLAST 獨立驗證，[[s-ganguly-2024-visual-inputs-to-kc]] 以人眼比對微調。**把「NBLAST 分出來的亞型」說成「連結體分出來的亞型」是跨了一層**；在本庫，14 個 KC 亞型是形態分群的產物，不是連結分群的產物。
4. **前處理決定結果，而參數是人選的。** 同一篇對 KC 與 DAN 用了不同的修枝長度（2 µm vs 5 µm），DAN 還刻意不做 simplify。**比較兩篇的 NBLAST 分數之前，先比參數**；分數在不同前處理下不可通約。
5. **跨腦比對多了一層模板轉換，而它的誤差沒人量過。** [[s-ganguly-2024-visual-inputs-to-kc]] 先轉到 JRC2018F 再比對，模板轉換本身引入多少分數損失，庫內沒有來源量化：`？待查`。
6. **人工介入的次數要跟著引。** [[s-li-2020-mb-connectome]] 的 KC 分型不是跑完演算法就定案，中間有 17 次重新指派（作者推測那些細胞出生在 KCα/βs→m 或 m→c 的發育轉換期）。**「依形態分群自動得到 14 型」這種寫法不準確。**

## 相關

- 資料集與介面：[[e-hemibrain]]、[[e-fafb]]、[[e-neuprint]]
- 一起用的影像工具：[[e-mcfo]]、[[e-catmaid]]
- 被它分出來的對象：[[e-kenyon-cell]]、[[e-dopaminergic-neuron]]、[[e-visual-projection-neuron]]、[[e-lvin]]
- 方法：[[c-neurotransmitter-prediction]]（同樣是「演算法輸出被當成事實引用」的一類）
- 來源：[[s-li-2020-mb-connectome]]、[[s-ganguly-2024-visual-inputs-to-kc]]、[[s-aso-2023-upwind-neurons]]（只在本頁用語定義，未記錄實際參數）
- 待開頁面：`e-natverse`（natverse／`nat`／`fafbseg` 工具組）、[[e-flywire]]、`c-cblast`（連結度版本的相似度）
