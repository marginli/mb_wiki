---
title: 神經活動調控基因與即時早期基因（activity-regulated gene, ARG／immediate early gene, IEG）
created: 2026-12-04
updated: 2026-12-04
tags: [concept, active, cross-domain]
confidence: medium
---

# 神經活動調控基因與即時早期基因（activity-regulated gene, ARG／immediate early gene, IEG）

**庫內三篇來源實際用到這類基因，而三篇用它的方式完全不同：一篇當篩選的終點、一篇當染色質需求的分界線、一篇當記憶痕跡細胞的標記。** 更麻煩的是**同一批基因（*Hr38* 與 *sr*）在庫內被兩個名字叫**：[[s-jones-2025-memory-transcriptome-time-course]] 主要稱它們 ARG（activity-regulated gene，但該篇兩個詞都用），[[s-jones-2026-bap60-swi-snf-ltm]] 一律稱 IEG（immediate early gene）。**兩個詞不是同義，而是包含關係（IEG ⊂ ARG），定義由前作自己給出**（見下）。本頁的用途就是把這兩個名字的關係釘清楚，並說明三種用法各自支持什麼。

## 是什麼

神經元被活化之後，細胞核裡的轉錄反應是分波進行的。[[s-jones-2026-bap60-swi-snf-ltm]] 的引言把這個背景寫得最完整：**「這個轉錄反應以即時早期基因（IEG）對神經活動的快速誘導為起點」，而在許多物種與許多記憶範式裡，啟動這第一波的是 CREB 這類轉錄因子**（IEG 那一句引 Chen 2016 與 Yap & Greenberg 2018 兩篇；CREB 那一句另引九篇，含 Brunelli 1976、Dudai 1976、Montarolo 1986、Tully 1994、Yin 1994、Davis 2023 等）。「即時早期」指的是誘導快、而且**不需要先合成新的蛋白質**——所需的轉錄因子平時就在細胞裡等著被活化。**本庫三篇來源都沒有自己量過這個時間尺度**（見下方陷阱 1），所以本頁不給具體的分鐘數。

**IEG 裡有相當高的比例自己也是轉錄因子**，所以它們打開之後會再去打開第二波基因（有時稱為延遲反應基因）。**這個「兩波」結構是本頁兩篇 Jones 的共同背景假設**（[[s-matsuno-2026-age-related-memory-generalization]] 不談它，該篇全文 IEG 與 ARG 兩個詞都沒有出現），也是 [[s-jones-2026-bap60-swi-snf-ltm]] 的核心論證形狀：它主張 SWI/SNF 染色質重塑機器不是第一波所需要的，而是第二波所需要的。

**「ARG」與「IEG」不是同義詞，而是包含關係，而這是前作自己下的定義。** [[s-jones-2025-memory-transcriptome-time-course]] 的引言逐字寫：CREB「被認為觸發一波神經活動調控基因（ARG），**其中包含**即時早期基因（IEG）」，而「這些 IEG 接著被認為去調控下游的**次級反應基因**（secondary response genes）」。**所以 IEG ⊂ ARG。** 用詞上兩篇不同：前作兩個詞都用（ARG 16 次、IEG 11 次），[[s-jones-2026-bap60-swi-snf-ltm]] 只用 IEG（17 次、ARG 0 次），**而兩篇指的是同一批基因（*Hr38* 與 *sr*）**。引用時一律寫出原文用的是哪一個詞，不要互換。

**哺乳類那邊有一組定義明確的記憶 IEG，而果蠅沒有**——[[s-jones-2025-memory-transcriptome-time-course]] 的引言以 *Arc* 與 *cFos* 為例，把這件事寫成它自己的動機。本頁三篇用到的果蠅基因與哺乳類的對應如下（對應關係取自各篇原文，不是本庫推的）：

| 果蠅基因 | 哺乳類同源／對應 | 在庫內出現在哪 |
|---|---|---|
| ***Hr38*** | *NR4A2*（Nurr1 一族） | Jones 2025、Jones 2026 |
| ***sr***（*stripe*） | *EGR1* | Jones 2025、Jones 2026 |
| ***kayak*** | *c-Fos* | Matsuno 2026 |

## 庫內的用法

| 來源 | 用哪幾個 | 怎麼用（操作） | 得到什麼 |
|---|---|---|---|
| [[s-jones-2025-memory-transcriptome-time-course]] | *Hr38*、*sr*（原文用詞：**ARG**） | 從蕈狀體轉錄體的時序裡找出被訓練誘導的基因（受訓公蠅取八個時間點，差異表現做得了六個比較），再以成蟲期專一 RNAi（[[e-gal80ts]] ＋ [[e-r14h06-gal4]]）剔除，測求偶長期與短期記憶；另以 RT-qPCR 獨立驗證誘導，並查兩者的 ChIP-seq 結合位 | 兩者都在訓練後 1 小時於蕈狀體誘導（RT-qPCR：*Hr38* 約 2.1 倍、*p* ＝ 0.0029；*sr* 約 1.7 倍、*p* ＝ 0.011），**長期訓練誘導、短期訓練不誘導**；剔除後長期記憶的受訓對天真差異消失。**⚠️ 但三個轉錄因子的結合廣度差很多**：CrebB 235 個、Sr 220 個、**Hr38 只有 47 個**（佔 756 個蕈狀體 TIG 的 6.2%） |
| [[s-jones-2026-bap60-swi-snf-ltm]] | *Hr38*、*sr*（原文用詞：**IEG**） | **把它們當成一條分界線**：敲低 *Bap60* 之後幾乎所有訓練誘導都消失，而這兩個還在 → 推論 SWI/SNF 作用在 IEG 下游。另以 CUT&RUN 查 Brm 有沒有坐在它們的啟動子上 | Brm 確實結合在兩者的啟動子上、位置在蕈狀體開放染色質內；但誘導不依賴 Bap60。**⚠️ *sr* 在對照組的 FDR ＝ 0.11（未過該篇自己的門檻），在敲低組才是 0.002；而全篇沒有做過基因型 × 訓練的交互作用檢定**（見該頁 3.5） |
| [[s-matsuno-2026-age-related-memory-generalization]] | *kayak*（c-Fos 的果蠅同源基因） | **當成記憶痕跡細胞的標記，不是當成記憶機制的一環**：以 *kayak* 啟動子驅動 GAL4，搭 [[e-gal80ts]]，訓練時才升溫解除壓制，讓 GFP 只標到訓練期間 *kayak* 被誘導的細胞 | 蕈傘背側的 GFP 陽性細胞在年輕與年老果蠅一樣多（圖 1D）；光遺傳活化這群細胞（ChR2::YFP ＋ ATR）足以把**顏色偏好分數**由偏好藍光翻成偏好綠光（年輕約 ＋31 → 約 −6、老年約 ＋10 → 約 −22，皆 `****`，圖 1G）——**也就是說那群細胞攜帶嫌惡內容**。**⚠️ 未訓練果蠅在同樣升溫下仍有背景 GFP（年輕約 2.5、老年約 6 顆），老年的背景是年輕的兩倍多** |

數值見 [[numbers]]。

## 引用時的陷阱

1. **「IEG」是一個時間上的定義，而庫內三篇都沒有量過它的時間。** IEG 的定義是「刺激後數分鐘內、不需新蛋白質合成就被打開」。**三篇沒有一篇做過放線菌酮（蛋白質合成抑制劑）存在下的誘導實驗**（那是判定 IEG 的標準作法）——[[s-jones-2025-memory-transcriptome-time-course]] 確實餵過 35 mM 放線菌酮，**但只用來測行為，沒有在藥物存在下量基因誘導**，也沒有一篇在訓練後數分鐘取樣：Jones 2025 最早的訓練後取樣點是 1hAT，Jones 2026 只有 1 小時一個點，Matsuno 2026 的 GFP 是在訓練後 24 小時看的。**所以本庫這三篇裡的「IEG」身分全部來自前人文獻與哺乳類同源性，不是本庫來源自己量出來的。**
2. **不要把「*Hr38* 與 *sr*」當成對等的一對。** 兩篇都把它們並列，但兩篇自己的資料都顯示兩者不對等：前作的結合廣度 Sr 220 vs Hr38 47（差 4.7 倍），本篇的結合數 Sr 43 vs Hr38 11（差 3.9 倍）。**本篇的差距幾乎可以用兩份外部 ChIP-seq 的深度差解釋**（Sr 2,131 個峰 vs Hr38 523 個峰，比值 4.07，見該頁 3.6），**而前作的差距適用同一個解釋**：兩篇用的是**同一批 ENCODE 檔案**（Hr38 為 ENCFF144OZH，Sr 為 ENCFF186BCY 與 ENCFF247KLE；兩篇方法節逐字相同），所以 Sr 測得比較深這件事在前作也成立，**只是前作沒有討論**。
3. **「IEG 不需要 Bap60」這句話只在一個時間點上成立。** 本篇自己寫明 "their induction **at the time point that we tested**（1 h after the end of a 7-hour training period）is not dependent on Bap60"，並同時保留 SWI/SNF 可能參與**製造**這兩個啟動子開放狀態的可能。**兩個保留引用時都不能掉。**
4. **果蠅 IEG 與哺乳類 IEG 的對應不是一對一。** *Hr38* 對 *NR4A2*、*sr* 對 *EGR1*、*kayak* 對 *c-Fos* 這三組對應都由各篇原文給出，**而 [[s-jones-2025-memory-transcriptome-time-course]] 的引言把這件事寫成它自己的動機：哺乳類有 *Arc*、*cFos* 這類定義明確的記憶 IEG，果蠅一個都還沒有。** 本庫沒有任何來源討論過 *Arc* 在果蠅有沒有同源基因：`？待查`。**所以跨物種搬運結論時要逐個基因檢查，不要假設清單對得上。**
5. **IEG 被誘導不等於這顆細胞帶著記憶。** Matsuno 2026 的用法是最直接的例子：*kayak* 的誘導被當成「這顆細胞在訓練期間活躍過」，而活躍過不等於儲存了這段記憶。該篇的因果檢驗（光遺傳活化足以改變行為）是另一回事，見 [[c-memory-engram]]。

## 相關

- 概念：[[c-transcriptional-memory-trace]]（這批轉錄因子打開的那一大群基因）、[[c-memory-consolidation]]（誘導發生的時間窗）、[[c-memory-engram]]（用 IEG 當細胞標記的那一支）、[[c-camp-signaling]]（CREB 上游的那條路）
- 實體：[[e-gal80ts]]（三篇都用它把操作限制在成蟲期或訓練期）、[[e-r14h06-gal4]]、[[e-intact]]、[[e-mushroom-body]]
- 來源：[[s-jones-2025-memory-transcriptome-time-course]]、[[s-jones-2026-bap60-swi-snf-ltm]]、[[s-matsuno-2026-age-related-memory-generalization]]
- [[numbers]]
- 待開頁面：`e-hr38`、`e-sr`、`e-kayak`、[[e-creb]]（2026-12-10 已開頁）、`e-pros`
