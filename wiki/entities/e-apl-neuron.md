---
title: APL 神經元（anterior paired lateral neuron, MB-APL）
created: 2026-11-13
updated: 2026-12-03
tags: [entity, active, cross-domain]
confidence: medium
---

# APL 神經元（anterior paired lateral neuron, MB-APL）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body）**：果蠅腦中把氣味和好壞經驗連起來的構造。代表氣味的 Kenyon 細胞（KC）把軸突排成幾條「葉」，每條葉切成一格一格的「區室」（[[e-mushroom-body]]、[[c-mb-compartment]]）。
- **內在神經元（intrinsic neuron）**：Aso 2014a 對「整顆都在蕈狀體內、廣泛支配它」的神經元的分類；APL 與 DPM 屬此類，不分區室。
- **MBON、DAN**：蕈狀體輸出神經元；多巴胺神經元。
- **GABA、膽鹼性**：GABA 是常見的抑制性傳遞物質；膽鹼性＝用乙醯膽鹼，在果蠅中樞多為興奮性。
- **活化比例、稀疏編碼**：一種氣味讓多少比例的 KC 放電；比例小叫稀疏（[[c-sparse-coding]]）。
- **PA-GFP**：照光後才發亮的螢光蛋白，用來從一塊被照亮的區域反查有哪些神經元伸進來。
- **連結體、BANC**：用電子顯微鏡追蹤出的接線圖；BANC 是 Minnick 2026 用的雌果蠅腦＋腹神經索連結體。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**APL 是一型廣泛支配整個蕈狀體的大型內在神經元，在真果蠅中是 GABA 性（抑制性）的，被認為是把 KC 的氣味編碼壓稀疏的回饋來源。** Aso 2014a 把 MB-APL 與 MB-DPM 列為蕈狀體的兩型內在神經元（GABA 性），在葉內的投射不分區室；以 PA-GFP 照整條葉時，在同側找到單獨一顆 MB-APL。Tomchik 2009 的背景介紹稱它為「一對」。Minnick 2026 的連結體中有兩顆（※ 推論：即左右腦各一顆；來源頁沒有明說兩顆的位置）。

## 版本與規模

| 項目 | 數值 | 來源 |
|---|---|---|
| 顆數 | PA-GFP 在照射同側找到 1 顆；BANC 連結體 2 顆 | Aso 2014a 圖 4；Minnick 2026 |
| 對 KC 的突觸 | 22,926 個（兩顆合計） | Minnick 2026（BANC；見 [[numbers]]） |
| RNA 定序取樣 | 每重複 56 ± 18 顆（與 DPM 同列） | Aso 2019（見 [[numbers]]） |
| 佔 KC 樹突輸入的比例（四個萼） | 主萼 **9.5%**、腹側副萼 **9.1%**、背側副萼 **10.9%**、側副萼 **0.9%** | Li 2020 圖 9–12（見下） |

**APL 對四個萼的控制力差了一個數量級，而這四個數是本庫並列的。** [[s-li-2020-mb-connectome]] 把四個萼分四張圖、四段文字寫，**從來沒有把這四個百分比並列過**；圖 12 的圖說只定性地說側副萼（lACA）的 APL 輸入「比背側與腹側副萼少得多」。並列之後可以看到：主萼（嗅覺，1,757 顆 KC）、腹側副萼（視覺，99 顆 KCγd ＋ 1 顆 KCγs1）、背側副萼（視覺，60 顆 KCα/βp）三者都在 9–11%，而側副萼（溫覺，14 顆 KCα′/β′ap1 ＋ 1 顆 KCγs2）只有 **0.9%**。如果 APL 真是蕈狀體的增益控制元件（見「已知的問題」：庫內沒有直接證據），那麼**溫覺這一條通道幾乎不受它控制**，而論文沒有展開這件事。

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mb-architecture]] | 解剖普查：PA-GFP 反查蕈狀體葉的輸入、圖 12 的分區矩陣 | 列為兩型內在神經元之一（GABA 性），廣泛支配蕈狀體、不分區室；PA-GFP 照整條葉時找到的 8 顆單獨細胞之一 |
| [[s-aso-2019-nitric-oxide-cotransmitter]] | 手挑或 FACS 分選 APL 細胞做 RNA 定序，作為各型細胞表現譜的一部分 | 每重複 56 ± 18 顆；來源頁沒有記錄 APL 的個別表現結果：？待查 |
| [[s-minnick-2026-untrained-connectome]] | 全連結體模擬中的一個元件；另做「沉默一顆 APL」的操作 | 兩顆都被自動預測為膽鹼性（興奮性），論文照此使用；沉默帶型別標註的那一顆，KC 活化比例 68% → 61%；一顆無標籤的 APL 經 62 個突觸驅動 MBON05 |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | [[e-hemibrain]] v1.2.1 分析：KC 每個釋放點的突觸後夥伴 | APL 是與 M4、M6、α′3 MBON 共用 KC 釋放點的對象之一（圖 10h） |
| [[s-li-2020-mb-connectome]] | [[e-hemibrain]] v1.1 右半腦：逐個萼數 KC 樹突的輸入組成，APL 是其中一個扇形；另把 APL 與 [[e-dpm-neuron]]、KC、其他 DAN 一起**排除**在 DAN 上游分析之外（以免葉內輸入主導相似度） | 四個萼的 APL 佔比 9.5%（主萼）／9.1%（腹側副萼）／10.9%（背側副萼）／**0.9%（側副萼）**——**lACA 低一個數量級，而論文只定性說少、沒有並列這四個數**（並列是本庫的加值）。側副萼 KC 彼此之間的突觸也只佔 0.2%（其餘三個萼為 10.8–13.3%），**整個 lACA 的局部迴路都比其他萼弱** |
| [[s-ganguly-2024-visual-inputs-to-kc]] | 在 FlyWire 中數 APL 對**視覺** Kenyon 細胞的突觸 | APL 平均對每顆 KCγ-d 做 **16 個（左）、10 個（右）**突觸，作者說「與對每顆 KCγ-m 的平均相當」。注意該篇把 APL 排除在「視覺輸入」的分母之外，所以它的那幾張比例圖不含 APL |
| [[s-takemura-2017-alpha-lobe-connectome]] | 電顯重建它在 α 葉的部分 | 從 KC 收 9,128 個突觸，輸出主要回給 KC；不接任何 DAN，除 MBON-α1（29／34 個）外不接 MBON；在 α 葉以一系列彼此不相連的分支穿過，作者推測各為獨立的局部回饋單位 |
| [[s-gkanias-2022-incentive-circuit]] | 模型（不量測）。**刻意不納入 APL**，並在討論裡說明理由 | 先前模型（Peng & Chittka 2017、Delahunt 2018）用 APL 的全域／局部抑制做增益控制，使不同刺激下放電的 KC 數目相近；本篇的 KC 活躍數已由 WTA 函數固定為前 50%，所以這個功能用不上。作者另提出 APL 加上 KC→KC 連結可能形成局部「贏者全拿」網路，使同一條 KC 軸突在某一格活躍、另一格不活躍（引 Bilz 2020），未檢驗。**KC→APL 之間有沒有可塑性仍是開放問題**（引 Zhou 2019） |

Tomchik 2009 只在背景介紹提到「APL 學習後有記憶痕跡」（與 DPM、嗅葉等並列，引 Yu et al. 2003–2006、Wang et al. 2008、Liu & Davis 2009 一組文獻），Tomchik 2009 自己沒有量 APL，不列入表。

## 已知的問題

- **⚠️ Minnick 2026 把它的正負號用反了。** 該篇的連結體中，自動預測欄寫膽鹼性，註記欄卻把 GABA 列為「已驗證」，論文採用預測欄；而 Aso 2014a 與 Tomchik 2009 都寫它是 GABA 性。這是模型輸入的錯誤，不是兩份實驗觀察互相牴觸（詳見 [[s-minnick-2026-untrained-connectome]] 問題與限制 4b；登記於 [[numbers]]）。
- **「沉默 APL」只關了一半。** Minnick 2026 只沉默有標註的那一顆，另一顆照常運作，且正是校正版殘餘 MBON 輸出（MBON05）的來源；另外，論文討論節有一次未預先登記的探索性測試，把兩顆都改成抑制性：KC 活化比例 68%→42%，仍高於果蠅的範圍，作者據此認為 APL 正負號不是密編碼的主因（見該頁問題與限制 4b）。
- **Minnick 2026 的主結果全在「APL 是興奮性」下算出。** 該篇所有主圖都用自動預測的正負號，只在一次探索性測試把 APL 改回抑制性；KC 編碼的校正（嗅葉增益 0.15）與學習結果都建立在這個錯誤前提上（見 [[s-minnick-2026-untrained-connectome]] 問題與限制 4h）。
- **「壓稀疏」在庫內沒有直接證據。** 這是 Minnick 2026 與 Tomchik 2009 背景敘述中的公認說法；庫內沒有一篇直接操弄 APL 並量 KC 稀疏度的實驗（Minnick 的沉默是在錯誤正負號下做的模擬）：？待查。
- **幼蟲的 APL 在本庫零筆，而它被點名為一條未測的路徑。** [[s-franke-2026-octopamine-tunes-dan]] 的討論節提出，章魚胺神經元對蕈狀體萼部的調節「可能經由 GABA 能的 APL 神經元」，並引連結體資料（該篇 refs 31、66）說這些章魚胺神經元與 APL 之間有直接突觸連結；**該篇沒有做任何 APL 實驗**，本頁也沒有任何一筆資料出自幼蟲。
- **單數與複數。** 本庫 [[c-sparse-coding]] 與 Minnick 來源頁的用語表寫「一顆」，Minnick 正文是「兩顆」；以每半腦一顆讀即不衝突（※ 推論）。

## 相關

- 同類：[[e-dpm-neuron]]；蕈狀體：[[e-mushroom-body]]、[[e-kenyon-cell]]
- 概念：[[c-sparse-coding]]、[[c-neurotransmitter-prediction]]
- 資料：[[e-hemibrain]]
- 來源：[[s-franke-2026-octopamine-tunes-dan]]（只提及，幼蟲）、[[s-aso-2014-mb-architecture]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-minnick-2026-untrained-connectome]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-ganguly-2024-visual-inputs-to-kc]]、[[s-li-2020-mb-connectome]]（四個萼的佔比）、[[s-tomchik-2009-camp-dynamics]]（只提及）、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-gkanias-2022-incentive-circuit]]
- 概念（新增）：[[c-connectome-model]]
- 待開頁面：`e-banc`、[[e-pa-gfp]]
