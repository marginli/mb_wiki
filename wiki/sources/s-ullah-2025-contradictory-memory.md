---
title: "A distinct neural ensemble to integrate contradictory information and form long-term memory in Drosophila"
citation: "Science Advances 11(33), eadv2441 (2025). doi: 10.1126/sciadv.adv2441 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12356261/)"
created: 2026-12-04
updated: 2026-12-04
tags: [source, active, mb-memory-dynamics, mb-learning]
confidence: medium
---
<!-- 本機 PDF：papers/2025-A%20distinct%20neural%20ensemble%20to%20integrate%20contradictory%20information%20and%20form%20long-term%20memory%20in%20Drosophila.pdf -->

# A distinct neural ensemble to integrate contradictory information and form long-term memory in *Drosophila*

**果蠅用一組不一樣的神經元把互相牴觸的訊息整合起來，形成長期記憶**

| 項目 | 內容 |
|---|---|
| **出處** | Science Advances 11(33), eadv2441 (2025). doi: 10.1126/sciadv.adv2441 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12356261/) |
| 日期 | 投稿 2024-12-11、接受 2025-07-15、出版 2025-08-15（PDF 末頁）。審查歷時約 7 個月 |
| 通訊作者 | Hsueh-Cheng Chiang（江學誠，chianghc@mail.ncku.edu.tw），成功大學。PDF 只有英文名 |
| 作者 | 共 4 人：Habib Ullah†、Yu-Luen Hwang†、Ming-Chi Hsu、Hsueh-Cheng Chiang*。†為共同第一作者（Ullah 與 Hwang）。**與本庫有關的機構：第四位作者 Ming-Chi Hsu 掛名清華大學腦科學研究中心**，該中心也是本庫母庫 `research_with_AI` 所屬的單位；但本庫沒有任何一頁指出本篇作者與母庫成員為同一人，**不要據此推論作者關係**。致謝也把經費的一部分歸給該中心 |
| 機構 | 四個：1 台灣國際研究生學程跨領域神經科學（成功大學與中央研究院合辦，台北）；2 成功大學藥理學科（台南）；3 成功大學醫學院基礎醫學研究所（台南）；4 清華大學腦科學研究中心 |
| 資料庫 | 無新建資料庫，也沒有公開程式碼。資料可得性聲明只寫「評估本文結論所需的全部資料都在正文與補充資料內」 |
| 補充資料 | 只有一個 PDF，內含圖 S1–S7（PDF 末頁「This PDF file includes: Figs. S1 to S7」）。**本庫未取得該檔**，只有正文對它的敘述；沒有補充表格，也沒有原始數值檔 |
| 編輯／審查 | *Science Advances*，審查人與編輯皆未具名，PDF 未附審查報告 |

> **與本庫有關的人：** 見上表「作者」列的機構註記。本庫沒有與本篇作者直接相關的其他頁面。
>
> **本篇為 CC BY-NC（姓名標示－非商業性）開放取用**（PDF 首頁版權欄：Copyright © 2025 The Authors … Distributed under a Creative Commons Attribution NonCommercial License 4.0）。**NC 條款限制商業再利用，但不禁止改作**，所以本頁的圖仍整張原樣重製、不裁分格，並逐張標明出處與授權。本庫依規定只給全文連結、不散布 PDF。

---

## 為什麼重要

> 本節說的是這篇論文在本知識庫裡的位置。**完全不熟果蠅嗅覺學習的讀者請先看「科普文」一節。** 本頁的三個標記先交代：像 [[e-kenyon-cell]] 這樣的雙中括號是指向本庫另一頁的內部連結；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據；「？待查」是值得查證但目前沒有來源可以回答的事，標了就先不填。

**先把本頁反覆出現的六個詞固定下來。** **CS+** ＝訓練時配上電擊或糖的那個氣味；**CS−** ＝同一次訓練裡沒配東西的另一個氣味，當比較基準。**嫌惡訓練（punishment, P）** ＝給 CS+ 配電擊，果蠅事後會躲開它；**獎賞訓練（reward, R）** ＝給 CS+ 配糖，果蠅事後會靠近它。**牴觸訓練（contradictory training）** ＝本篇的作法，取自小鼠的反向制約（counterconditioning，原文 ref 28 ＝ Bouton & Peck 1992）：**同一個氣味先後既配電擊也配糖**，依先後分成兩種——**P + R**（先電擊、後糖）與 **R + P**（先糖、後電擊）。**表現指數（performance index, PI）** ＝讓一群果蠅在兩個氣味之間選邊算出的分數，本篇圖上正值代表靠近 CS+、負值代表躲開 CS+（見 [[c-performance-index]]，以及下文限制第 1 條指出的公式與圖號不一致）。

**本篇問的問題，庫內以前沒有一頁問過。** 本庫 [[t-memory-updating]] 整條線上的論文都是「先學一件事，再讓這件事失效」——消退（再聞 CS+ 卻沒有電擊）、再鞏固、二階制約、說好的獎賞沒來。**這些作法都是把一筆既有的記錄推翻。本篇不推翻任何東西，而是把兩筆方向相反的記錄同時塞給果蠅**，然後問腦袋拿它們怎麼辦：是兩筆並存、互相競爭，還是合併成一筆？領域裡對這件事有兩個互不相容的說法——**平行競爭模式**（parallel competing mode，兩筆記憶各自存在，誰衰減得慢誰就主導行為）與**記憶匯聚模式**（memory convergence mode，兩種訊號在同一批神經元上合流）。本篇主張兩者都對，只是發生在不同時段，並把這個折衷叫作**競爭—整合模式**（competition-integration mode）。

**對本庫最有用的一層，是它把三型 Kenyon 細胞的分工重新洗牌。** 庫內既有的分工說法（見 [[e-kenyon-cell]]）大致是：**KCγ 管獲得、KCα′β′ 管鞏固、KCαβ 管提取**。本篇的牴觸訓練打破了這個對應——同樣是「嫌惡＋獎賞」兩種訓練，**只是先後順序換過來，需要的 KC 就換一組**：P + R 的 24 小時記憶靠 KCαβ 與 KCα′β′ 提取、靠 KCγ 鞏固；R + P 靠 KCγ 與 KCα′β′ 提取、靠 KCγ 與 KCαβ 鞏固。**唯一在兩種順序裡都必要的是獲得期的 KCγ。** 如果這個結果站得住，那麼「某型 KC 負責某個記憶階段」這種說法就不是細胞的性質，而是訓練協定的性質。

**第三層是記憶痕跡的位置。** 庫內多篇（[[s-wang-2023-forgotten-memory-retrieval]]、[[s-huang-2024-dopamine-memory-dynamics]]）把 24 小時嗅覺記憶的痕跡定位在 KCαβ 的 α3 區。本篇在同一個地方量到：單獨嫌惡訓練與單獨獎賞訓練各自留下 CS+ 強於 CS− 的鈣訊號，**而牴觸訓練之後那裡量不到 CS+ 與 CS− 的差異**（P ＝ 0.1074，n ＝ 10；注意「量不到」不等於「沒有反應」，該格圖上 CS− 的平均反而高於 CS+，見 3.10）；取而代之的是 KCα′β′ 的 β′1 區與 KCγ 的 γ1pedc 區出現差異。這正是本篇標題裡「a distinct neural ensemble」的實證來源——**但它成立與否，取決於三個「沒有量到」的陰性結果，而本篇沒有為任何一個做效力分析**（見限制第 4 條）。

---

## 論文摘要（原文與中譯）

> Interpreting contradictory information to favor survival is a crucial challenge for the brain. Although the parallel competing mode and memory convergence mode are proposed to resolve how contradictory information is processed in the brain, no detailed regulatory mechanism is proposed, and the formation of a memory trace to support either one is also lacking. The current study demonstrated that competition and integration existed after contradictory training, i.e., aversive/appetitive, followed by appetitive/aversive conditioning. Although information from aversive and appetitive training competes within 3 hours after conditioning, approach behavior gradually prevails, and avoidance behavior decays. The training type–dependent neural network consolidating and storing contradictory memory differs from the circuit for sole aversive and reward memory. A contradictory memory trace formation in the brain, indicating aversive and reward memories, is integrated into one approach memory. Our study reconciles the current two modes and proposes a competition-integration mode for contradictory memory expression.

**中譯**（本節為忠實翻譯，非自撰內容）：解讀互相牴觸的訊息以求生存，是腦面臨的一項關鍵挑戰。雖然學界提出了平行競爭模式與記憶匯聚模式來解決腦如何處理牴觸訊息的問題，卻沒有人提出詳細的調控機制，也缺少支持其中任一說法的記憶痕跡形成證據。本研究顯示，牴觸訓練——也就是嫌惡／獎賞訓練之後接著獎賞／嫌惡制約——之後，競爭與整合兩者並存。雖然來自嫌惡訓練與獎賞訓練的訊息在制約後 3 小時內互相競爭，趨近行為會逐漸勝出，躲避行為則衰退。鞏固並儲存牴觸記憶的神經網路取決於訓練類型，與單獨的嫌惡記憶和獎賞記憶所用的迴路不同。腦中形成的牴觸記憶痕跡顯示，嫌惡記憶與獎賞記憶被整合成單一的趨近記憶。本研究調和了當前的兩種模式，並為牴觸記憶的表現提出競爭—整合模式。

---

## 科普文

想像你在同一家店吃了兩次。第一次踩到地雷、吃壞肚子，第二次卻意外好吃。下次經過那家店，你要進去還是繞開？你腦裡並不是只剩一筆記錄；兩筆記錄都在，而且方向相反。這篇論文做的事，就是在果蠅身上把這個情境做出來，然後一格一格地問：互相牴觸的兩筆記錄，腦袋最後拿它們怎麼辦。

果蠅的標準學習實驗很簡單。把果蠅放進一支管子裡，送進一種氣味，同時從管壁給牠微弱的電擊；換另一種氣味時不給電擊。**配過電擊（或糖）的那個氣味叫 CS+，沒配東西的那個叫 CS−，下文一直用這兩個代號。**事後讓牠在兩種氣味之間二選一，牠會躲開配過電擊的那一個。把電擊換成糖，結果相反：牠會靠近配過糖的那一個。這兩種訓練在這個領域裡做了四十年，各自的答案都很乾淨。

本篇作者把兩種訓練**接在一起**：同一個氣味，先配電擊，再配糖（他們叫它 **P + R**）；或者先配糖，再配電擊（**R + P**）。對果蠅來說，這等於同一個招牌同時掛著「好吃」與「有毒」。**關鍵在於，兩種訓練用的是同一個氣味，所以兩筆記錄必定互相牴觸，不可能各管各的。**

第一個發現是：**果蠅聽最後一句話。** 訓練結束馬上測，先電後糖（P + R）的果蠅會靠近那個氣味，先糖後電（R + P）的果蠅會躲開它——牠跟著最近一次的經驗走。但牠的反應比只受過單一種訓練的果蠅弱，大約只剩一半左右。換句話說，前一段訓練沒有被擦掉，它在扯後腿。如果在兩段訓練中間讓果蠅休息半小時到一小時，這個扯後腿的效果就不見了：果蠅的反應回到和單一訓練差不多。**所以兩筆記錄只有在時間上靠得夠近時才會打架。**

第二個發現是：**打架只打三小時，之後「好」的那一邊贏。** 訓練後三小時再測，不管是哪一種順序，果蠅都倒向靠近那個氣味。躲避慢慢褪掉，趨近浮上來。作者認為這與一件已知的事有關——糖造成的記憶定型得比電擊快；加上實驗裡的果蠅都餓著肚子，對食物的渴望也會把天平往趨近那邊壓。作者自己把這一點列為限制：**他們的結論只適用於挨餓的果蠅。**

第三個發現比較反直覺：**這筆合併後的記憶，定型得異常地慢。** 檢查記憶有沒有定型的標準手法是「冷休克」——把果蠅放進泡在冰裡的管子兩分鐘，還沒定型的記憶會被敲掉，定型的不會。只受過糖訓練的果蠅，記憶很快就敲不掉。而牴觸訓練過的果蠅，在訓練後 3、7、11、15 小時冷休克，記憶每次都掉一截；要到 24 小時才敲不動。**合併兩筆相反的記錄，比單純記住一件好事費時得多。**

接下來作者去找這筆記憶住在哪裡。果蠅腦中負責這類學習的構造叫**蕈狀體（mushroom body）**，它由大約兩千顆叫做 **Kenyon 細胞**的神經元組成，依形狀分成三型：αβ、α′β′、γ。教科書式的分工是「γ 管學進去、α′β′ 管定型、αβ 管拿出來用」。作者用一種溫度開關，在特定時段讓某一型細胞暫時送不出訊號，再看記憶壞在哪裡。

結果出乎意料：**同樣兩段訓練，只是順序對調，用到的細胞就換一組。** 先電後糖（P + R）的記憶，要靠 αβ 與 α′β′ 才拿得出來；先糖後電（R + P）的記憶，要靠 γ 與 α′β′。定型的階段也一樣分家。**唯一兩種順序都少不了的，是學習當下的 γ 型細胞**——不論訊息多矛盾，都得先從這道門進去。

最後作者直接去看神經元的反應。他們讓 Kenyon 細胞帶上一種「鈣一多就發亮」的蛋白質，在訓練後 24 小時把果蠅固定在顯微鏡下，輪流送兩種氣味，比較哪一種讓那一區亮得多。只受過電擊訓練或只受過糖訓練的果蠅，在 αβ 細胞的一個叫 **α3** 的位置，對 CS+ 的反應明顯比 CS− 強——這是過去文獻熟悉的「記憶痕跡」。**牴觸訓練過的果蠅，α3 那裡量不到這個差別**；差別改出現在另外兩個位置（α′β′ 的 β′1、γ 的 γ1pedc）。作者據此主張：合併後的記憶不是原來兩筆記憶的疊加，而是寫在別的地方的一筆新記錄。

還有一顆神經元值得一提。蕈狀體上有一顆報「壞事」的多巴胺神經元叫 **PPL1-γ1pedc**。訓練後把它關掉三小時，果蠅 24 小時後反而更傾向靠近那個氣味。作者的解讀是：**把報壞事的那條線壓低，趨近那一邊就更容易勝出**，這顆細胞的活動強弱決定了兩筆記錄合併時天平倒向哪邊。

**最後一段留給最容易被誤讀的一點。** 本篇最醒目的句子是「牴觸訓練之後，原本的嫌惡與獎賞痕跡不見了」。但「量不到差別」和「確定沒有差別」不是同一件事。支撐這句話的是三個不顯著的檢定（α3 那一格 P ＝ 0.107，另外兩格 0.128 與 0.068），三格的果蠅數分別是 10、16、13 隻，而本篇沒有做任何效力分析，也沒有做等效性檢驗。**更要緊的是，這九格鈣訊號全部只在同一群果蠅內部比 CS+ 與 CS−，從頭到尾沒有拿不同訓練組互相比過**——而「痕跡換了地方」這句話正是要靠組與組之間的比較才能成立。**這篇論文真正站得住的部分，是那些量到了東西的陽性結果——順序決定用哪組細胞、冷休克要到 24 小時才失效、關掉 PPL1-γ1pedc 會讓趨近變強；而「原本的痕跡消失了」這一句，目前只是沒找到，不等於不存在。**

---

## 專業文

### 一、概述

**主要問題：** 當同一個條件刺激先後被賦予相反的價值（先電擊後糖，或先糖後電擊），果蠅腦中會出現什麼？是兩筆獨立記憶並行競爭，還是合併為一筆新的記憶？合併後的記憶由哪些神經元獲得、鞏固、儲存與提取？

**重要性：** 這是本庫第一篇不以「推翻既有記憶」為手段來研究記憶改寫的來源。[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]] 的消退、[[s-yamada-2023-second-order-conditioning]] 的「說好的獎賞沒來」、[[s-aso-2016-dan-cell-type-rules]] 的 DAN 光致削弱，都是先建立一筆記憶，再讓它的預測落空。本篇改成**在兩筆記憶都還新鮮時直接把它們對撞**，因此可以同時觀察競爭與整合，而不是只看到競爭的結果。

**發表當時的領域現狀（本篇自陳，標出年份與文獻）：**

- **平行競爭這一側。** Das et al. 2014（本篇 ref 22）讓果蠅同時聞到 DEET（忌避劑）與蔗糖的混合物，顯示嫌惡與獎賞記憶**同時形成且彼此獨立**；Rahman et al. 2024（ref 19）在蟋蟀身上顯示獎賞與嫌惡制約系統獨立運作、同時產生互相衝突的記憶；Molina-García et al. 2024（ref 23）在線蟲身上顯示獎賞與懲罰記憶互相競爭。
- **匯聚這一側。** Matsumoto & Hikosaka 2009（ref 24）、Li et al. 2021（ref 25）顯示小鼠與靈長類外側韁核、腹側被蓋區的單一神經元同時對嫌惡與獎賞刺激有反應；Morrison & Salzman 2009（ref 26）在猴子眼眶額葉皮質有類似發現。
- **果蠅這一側最接近的前例是消退。** Felsenberg et al. 2017（ref 27，即庫內 [[s-felsenberg-2017-re-evaluation]]）顯示重新暴露於 CS+ 會召集一組神經迴路寫下一筆**競爭的**記憶，讓腦重新評估第一次訓練的意義。
- **本篇的典範來源是哺乳類的反向制約。** Bouton & Peck 1992（ref 28）在小鼠上建立的 counterconditioning 協定。

**作者的定位宣稱（照原文轉述，本庫不背書）：** 討論節寫「To our knowledge, our study is the first to reveal a neural circuit integrating contradictory information and localizing the memory trace to confirm a distinct memory trace formation.」這是作者自己的唯一性宣稱，**本庫沒有做過足以證實或推翻它的文獻檢索**。

### 二、方法

```mermaid
flowchart TD
  A["2–5 日齡果蠅<br/>斷食 16–20 h（濕濾紙、無食物）"] --> B["第一段制約<br/>嫌惡：CS+ 1 min ＋ 12×1.5 s 的 90 V 直流電擊<br/>→ 45 s 淨空氣 → CS−（時長未載）<br/>獎賞：CS− 管 2 min → 30 s 淨空氣<br/>→ 乾燥 2 M 蔗糖管內 CS+ 2 min"]
  B --> C["第二段制約<br/>同一對氣味、同一個 CS+<br/>順序 P + R 或 R + P"]
  C --> D["保留期<br/>23 °C 或 31 °C；餵 CHX 或 ddH2O"]
  D --> E["冷休克（選用）<br/>測驗前 1 h 移入預冷空管<br/>浸 4 °C 冰桶 2 min"]
  E --> F["T 迷宮測驗 2 min<br/>兩種氣味二選一"]
  F --> G["半 PI → 兩次互補實驗取平均 → 最終 PI"]
  C --> H["活體鈣成像（訓練後 24 h）<br/>jGCaMP7f、FV3000、40× 水鏡<br/>488 nm 0.2–1%、4 幀/s"]
  H --> I["氣流序列：空氣 20 s → CS+ 10 s<br/>→ 空氣 30 s → CS− 10 s → 空氣 10 s"]
  I --> J["TrakEM2 對位 → 手動 ROI → 扣背景<br/>F0 ＝ 給氣味前 5 s 平均<br/>長條圖 ＝ 10 s 給氣味期間的 ΔF/F0 平均"]
```

**行為。** 2–5 日齡果蠅，在 T 迷宮中依 Wu et al. 2012（ref 45）的作法訓練。制約前在含濕濾紙的空管內斷食 16–20 小時。氣味為 3-辛醇（OCT）與 4-甲基環己醇（MCH）；圖 S1A 另用乙酸異戊酯（IA）與乙酸乙酯（EA）作第二對氣味。**嫌惡制約**：先給 CS+ 1 分鐘，配 12 次、每次 1.5 秒的 90 V 直流電擊，接 45 秒淨空氣，再給 CS−（不配電擊）。**獎賞制約**：先把果蠅放進無蔗糖的 CS− 管給第一個氣味 2 分鐘，接 30 秒淨空氣，再移入內壁鋪乾燥 2 M 蔗糖溶液的 CS+ 管給第二個氣味 2 分鐘。測驗時在 T 迷宮給 2 分鐘二選一。環境為控溫室、相對濕度 70%、暗紅光。不涉及溫度敏感轉殖品系的實驗一律在 27 °C 進行。

**冷休克。** 依 Folkers et al. 1993（ref 60）：測驗前 1 小時把果蠅移進預冷的空管，整管浸入 4 °C 冰桶 2 分鐘，待果蠅不動後移回原管恢復。

**藥物。** 35 mM 環己醯亞胺（cycloheximide, CHX）溶於 ddH2O，訓練前 16–18 小時與訓練後 24 小時餵食；對照組同時長只給 ddH2O。

**基因工具三件。** `UAS-Shi^ts^`（溫度敏感的 shibire，限制溫度下阻斷突觸小泡回收，見 [[e-shibire-ts]]）用於**輸出阻斷**；`UAS-TrpA1`（熱活化陽離子通道，見 [[e-dtrpa1]]）用於**神經元活化**；`UAS-RICIN^CS^`（冷敏感的 28S rRNA 切割毒素）用於**轉譯抑制**。帶 TrpA1 或 Shi^ts^ 的果蠅養在 18 °C，實驗在 23 °C 進行，依需要升到 31 °C「15 到 30 分鐘」（**原文如此；但多數實驗的 31 °C 時段是 3 小時或 24 小時，見限制第 2 條**）。RICIN^CS^ 以維持在 31 °C 來表現並破壞蛋白質合成。

**驅動品系。** `VT49246-GAL4` → KCαβ、`VT30604-GAL4` → KCα′β′、`R16A06-GAL4` → KCγ、`VT57244-GAL4` → KCα′β′、`C739-GAL4` → KCαβ（見 [[e-c739-gal4]]）、`MB011B` → MBON-β′2、`MB057B` → MBON-β′1、`MB112C` → MBON-γ1pedc>αβ（見 [[e-mbon-gamma1pedc]]）、`MB320C` → PPL1-γ1pedc（見 [[e-ppl1-gamma1pedc]]）、`MB504B` → PPL1-γ1pedc、γ2α′1、α2α′2、α3 四型（見 [[e-mb504b]]）、`MB304B` → PPL1-α′3（見 [[e-ppl1-alpha3prime]]）。MB 系列為 split-GAL4（見 [[e-split-gal4]]）。對照組寫成 `shi^ts^/2u`（只帶 UAS）與 `2u/GAL4`（只帶 GAL4）兩種。

**鈣成像。** `20xUAS-jGCaMP7f`（見 [[e-gcamp]]）。果蠅頭部以流動性複合樹脂固定、紫外燈硬化，開窗除去表皮與脂肪體，置於自製腔室，以成蟲血淋巴樣緩衝液（AHL，ref 61）為介質。Olympus FV3000 共軛焦顯微鏡、40× 水浸物鏡、488 nm 激發、強度 0.2–1%、4 幀/秒。Fiji 的 TrakEM2 外掛做影像對位，手動畫 ROI，扣除鄰近同大小同形狀背景區的螢光，F0 取給氣味前 5 秒（t ＝ −5 至 0 s）的平均，長條圖呈現 10 秒給氣味期間 ΔF/F0 的平均。

**統計。** 多重比較用單因子或雙因子 ANOVA ＋ Sidak 事後檢定；兩組比較用未配對 t 檢定；同一組內 CS+ 與 CS− 的比較用雙尾配對 t 檢定。**全篇七張主圖的圖說沒有一處報告雙因子 ANOVA**，方法節提到它但未使用（本頁逐張圖說核對）。

**方法節沒有交代的事（本頁逐項 `grep` 全文後確認）：** 氣味的稀釋比例與氣流流速（全文只出現「Mineral oil (heavy)」一個試劑編號，沒有任何稀釋倍數或 ml/min）；每個 PI 用多少隻果蠅（只給 n ＝ 幾組）；果蠅的性別（全文無 female／male 字樣）；是否盲化或隨機分組（全文無 blind／random 字樣）；效力分析與效果量（全文無 power／effect size／Cohen 字樣）。

### 三、結果

#### 3.1 典範：兩段訓練用同一個 CS+

牴觸訓練的定義在圖 1A：一個訓練週期內，**同一個氣味（Odor A）在兩段制約裡都當 CS+**，一次配 90 V 電擊、一次配 2 M 蔗糖，另一個氣味（Odor B）兩次都當 CS−。依先後分成 **P + R**（先嫌惡後獎賞）與 **R + P**（先獎賞後嫌惡）。本篇後面還用到一個對照典範——**一致訓練（consistent training）**：獎賞那一段的 CS+ 在懲罰那一段改當 CS−，於是兩段訊息不衝突（圖 3J）。

#### 3.2 立即測驗：跟著最近一次訓練走，但強度打折

R + P 訓練的果蠅訓練後立刻測，表現為躲避（圖 1B，n ＝ 6、6、6；對獎賞組 P < 0.0001，對懲罰組 P ＝ 0.04）；P + R 訓練的果蠅表現為趨近（圖 1C，n ＝ 7、7、9；對獎賞組 P ＝ 0.003，對懲罰組 P < 0.0001）。**兩種順序的牴觸組都同時不同於兩個單一訓練組**，也就是方向跟著最近一次訓練，但幅度被前一段訓練拉低。本頁由圖上判讀，牴觸組的 PI 約為對應單一訓練組的一半（圖 1B 約 −22 對 −45；圖 1C 約 +15 對 +50；※ 從圖判讀，原文未給數值）。

**中間插入休息就不再牴觸。** 兩段制約之間讓果蠅在無食物的避光盒裡休息 30 分鐘或 1 小時後，P + R 的分數回到與單獨獎賞訓練無異（圖 1D，每組 n ＝ 6；四個 P 值為 0.005、0.035、0.265、0.198）；R + P 加 1 小時休息後的躲避與單獨懲罰訓練無異（圖 1E，n ＝ 9、6、7；P ＝ 0.0043 與 0.528）。作者的結論是「訊息在 30 分鐘的窗口內容易被干擾，30 分鐘之後就不再牴觸」。

#### 3.3 三小時之後：兩種順序都倒向趨近

單週期牴觸訓練後 3 小時測，P + R（圖 1F，每組 n ＝ 6；對獎賞 P ＝ 0.087、對懲罰 P ＝ 0.046）與 R + P（圖 1G，n ＝ 6；對獎賞 P ＝ 0.203、對懲罰 P < 0.0001）都呈現趨近，且與單獨獎賞訓練無顯著差異。**用兩對不同氣味拆開來做的對照（圖 S1A）**：以 OCT/MCH 做獎賞、IA/EA 做嫌惡，結果 OCT/MCH 測出趨近、IA/EA 測出躲避——作者據此主張牴觸效果確實來自「同一個氣味被賦予相反價值」，而非兩種訓練本身互斥。**電擊強度也有影響**：30 V 的嫌惡訓練幾乎產生不出牴觸效果，90 V 才有（圖 S1B）。

**兩個排除性對照（圖 S2）**：單給 2 分鐘 OCT 或 MCH 的預暴露、或單給 1 分鐘 90 V 電擊，都不影響後續單週期獎賞訓練的記憶表現。**所以干擾需要完整的訓練週期，不是氣味或電擊本身造成的。**

#### 3.4 鞏固慢得異常：冷休克要到 24 小時才失效

P + R 訓練後 3 小時冷休克，趨近行為被消除（圖 2A，n ＝ 6、8、7、7、9；五個 P 值 0.999、0.197、0.140、0.002、0.003）。本頁由圖上判讀，**P + R 冷休克組的平均 PI 落到零線以下**（約 −10），也就是不只是「趨近被抹掉」，而是回頭出現微弱躲避；**原文把這格描述成 "abolished"，沒有對零做單一樣本檢定**（※ 從圖判讀）。

延長時間點：訓練後 7、11、15 小時冷休克仍造成損失（圖 2B–D，n ＝ 7 與 9、6 與 7、6 與 6；P ＝ 0.010、0.014、0.049），**24 小時才不再有顯著損失**（圖 2E，n ＝ 8 與 8，P ＝ 0.204）。圖 2F 把「冷休克組 / 未冷休克組」的比值對時間畫出來。

> ⚠️ **單篇自身不一致（圖說 vs 圖）：** 圖 2F 的圖說寫「A progressive increase in consolidated memory formation was observed from 3 to 24 hours」，正文也寫「a gradual increase ... starting from 3 to 24 hours」。**但圖上 24 小時那一點低於 15 小時那一點**（本頁由圖判讀約 0.72 對 0.80），所以「3 到 24 小時持續上升」與圖不符；上升只到 15 小時。該圖沒有誤差棒、沒有 n、沒有統計檢定。

**蛋白質合成的依賴性。** P + R 條件下餵 CHX，24 小時記憶下降（圖 2H，n ＝ 7、8、9；P ＝ 0.030）。R + P 的 24 小時記憶也呈趨近（圖 2G，n ＝ 8、7、6；對獎賞 P ＝ 0.041、對懲罰 P < 0.0001），同樣被 CHX 破壞（圖 2I，P ＝ 0.038 與 0.014）。**訓練後 8 小時還測不到蛋白質合成依賴性**（圖 S3D），與圖 2B 的 7 小時結果一致。餵食會延後但不阻斷趨近行為的出現（圖 S3B、S3C）。

#### 3.5 24 小時記憶的提取：用哪一組 KC 取決於訓練順序

以 Shi^ts^ 在測驗時（31 °C）阻斷輸出：

| 訓練 | KCαβ（VT49246） | KCα′β′（VT30604） | KCγ（R16A06） |
|---|---|---|---|
| **P + R** | **受損**（圖 3A，n ＝ 6、6、6；P ＝ 0.0001、0.001） | **受損**（圖 3B，n ＝ 6、9、8；P ＝ 0.005、0.004） | 不受影響（圖 3C，n ＝ 5、8、9；P ＝ 0.829、0.989） |
| **R + P** | 不受影響（圖 3E 右半，n ＝ 6、6、6；P ＝ 0.997、0.749） | **受損**（圖 3F 右半） | **受損**（圖 3G） |
| **獎賞（對照）** | **受損**（圖 3E 左半，P ＝ 0.01、0.001） | 不受影響（圖 3F 左半） | — |
| **嫌惡（對照）** | — | 不受影響（圖 3F 中段） | — |

> ⚠️ **單篇自身不一致（圖說內部）：** 圖 3 的圖說把「[(F) and (G)] Inhibition of KCγ and KCα′β′ activity led to impairment of R + P 24-hour memory」**整句寫了兩遍，而兩遍的 n 與 P 值不同**。第一遍是「n ＝ 6,6,6；P ＝ 0.951 和 0.996；n ＝ 6,6,6；P ＝ 0.999 和 0.971；n ＝ 6,6,6；P ＝ 0.035 和 0.002」，第二遍是「n ＝ 6,6,6；6,6,6；6,6,6；P ＝ 0.004 和 P ＝ 0.0002；n ＝ 7,7,7；P ＝ 0.004 和 P ＝ 0.027」。**本庫逐格比對圖上的星號後採第二遍**：圖 3F 的 R + P 格標的是 ** 與 ***，對應 0.004 與 0.0002；第一遍的 0.035 只會畫成一顆星，與圖不符。圖 3G 的 ** 與 * 對應第二遍的 0.004 與 0.027（n ＝ 7、7、7）。

**MBON 這一層。** P + R 的 24 小時提取被 MB011B（MBON-β′2）與 MB057B（MBON-β′1）阻斷（圖 3D，n ＝ 8、7、8；P ＝ 0.036、0.029）；R + P 的被 MB057B 與 MB112C（MBON-γ1pedc>αβ）阻斷（圖 3H，n ＝ 9 與 10，P ＝ 0.027；n ＝ 6 與 6，P ＝ 0.004）。**MBON-β′1 是兩種順序共用的唯一一型 MBON。** 另有兩組方向相反的操作：以 TrpA1 活化 MBON-β′1 會在提取時加強對 CS+ 的偏好（圖 S4D）；抑制 MBON-β′1 不影響 24 小時獎賞記憶（圖 S4E）。所有升溫實驗都有 23 °C 的常溫對照（圖 S4B、S4C、S4F）。

**一致訓練的對照。** 在提取時阻斷 KCα′β′ 輸出，牴觸訓練組與一致訓練組的表現有明顯差異（圖 3J，n ＝ 6 與 6，P ＝ 0.013）——作者據此主張是「牴觸」本身改變了記憶的儲存方式。

**1 小時的 R + P 記憶（仍為躲避）** 在阻斷 KCαβ（C739）時受損（圖 3I，n ＝ 7、6、7；P ＝ 0.0002），阻斷 KCα′β′（VT57244）時不受損。

#### 3.6 蛋白質合成與獲得期：KCγ 是唯一的共同關卡

**細胞專一的轉譯抑制（RICIN^CS^，鞏固期 31 °C）。** P + R 的 24 小時記憶只在 KCγ 表現 RICIN^CS^ 時受損（圖 4C，n ＝ 9、11、11；P ＝ 0.005、0.009），KCαβ 與 KCα′β′ 都不受影響（圖 4A，n ＝ 8、7、6；P ＝ 0.993、0.769；圖 4B，n ＝ 7、7、8；P ＝ 0.965、0.173）。**R + P 則三型 KC 全部必要**（圖 4D，n ＝ 6、7、6、6；P ＝ 0.004、0.035、0.023）。

**獲得期阻斷輸出（訓練時 31 °C，之後回到 23 °C）。** 阻斷 KCαβ 或 KCα′β′ 都不影響（圖 4E，n ＝ 5、6、6、6；圖 4F，n ＝ 6、6、6、6；八個 P 值全部 ≥ 0.592）；**阻斷 KCγ 則 P + R 與 R + P 都受損**（圖 4G，n ＝ 5、4、4；P ＝ 0.012、0.022；圖 4H，獎賞 n ＝ 6、7、6，P ＝ 0.0001、0.0001；R + P n ＝ 6、7、6，P ＝ 0.007、0.0001）。**圖 4G 是全篇最小的樣本（兩個對照組各只有 4 組）。**

**以 TrpA1 活化 KCγ** 可以提早促成蛋白質合成依賴的記憶：訓練後立刻升到 31 °C，8 小時測驗時出現 CHX 可破壞的記憶（圖 S5A），同樣的操作對 KCα′β′ 無效（圖 S5B）。

#### 3.7 鞏固期的輸出阻斷：第三組分工

訓練後立刻升到 31 °C、維持到 24 小時再降回 23 °C 測驗：

| 訓練 | KCαβ | KCα′β′ | KCγ |
|---|---|---|---|
| **P + R** | 不受影響（圖 5A，n ＝ 6、7、7；P ＝ 0.239、0.704） | 不受影響（圖 5B，n ＝ 6、6、6；P ＝ 0.866、0.602） | **受損**（圖 5C，n ＝ 9、8、8；P ＝ 0.009、0.017） |
| **R + P** | **受損**（圖 5D 右半，n ＝ 6、6、6；P ＝ 0.0003、0.0001） | 不受影響（圖 5F 右半，n ＝ 6、6、6；P ＝ 0.999、0.514） | **受損**（圖 5E 右半，n ＝ 6、6、6；P ＝ 0.0001、0.0001） |
| **獎賞（對照）** | 不受影響（圖 5D 左半，n ＝ 8、6、6；P ＝ 0.417、0.332） | **受損**（圖 5F 左半，n ＝ 7、6、6；P ＝ 0.0001、0.0001） | **受損**（圖 5E 左半，n ＝ 6、6、6；P ＝ 0.003、0.0001） |

**所以獎賞記憶的鞏固要 KCγ ＋ KCα′β′，P + R 只要 KCγ，R + P 要 KCγ ＋ KCαβ。** 三者都不一樣。

#### 3.8 PPL1-γ1pedc：把報壞事的線壓低，趨近就勝出

以 MB320C 標記 PPL1-γ1pedc（見 [[e-ppl1-gamma1pedc]]）：

- **訓練後立刻操作，對 3 小時記憶無效**（圖 S6A）；**但訓練後間隔 20 分鐘再操作，則不論抑制或活化都促成 3 小時的趨近**（圖 S6B）。作者自己寫「我們不知道為什麼訓練後立刻操作對 3 小時記憶沒有效果」，並推測多巴胺訊號必須在訓練後立刻保持平衡。
- **抑制與活化走的是不同機制。** 訓練後立刻抑制會減弱 1 小時的躲避，活化則不會（圖 S6C，23 °C 對照見圖 S6D）；活化在 2 小時內產生更強的趨近（圖 S6E）。
- **抑制 3 小時會強化 24 小時記憶的趨近**（R + P：圖 6A，n ＝ 9、7、6、7；P ＝ 0.034、0.020、0.885、0.999。P + R：圖 6B，n ＝ 6、6、6、6；P ＝ 0.029、0.999），**活化則沒有效果**；23 °C 對照見圖 S6F。
- **時間窗只限前 3 小時。** 訓練後 3 小時才開始操作 3 小時，對 6 小時記憶沒有影響（圖 6C，n ＝ 8、6、9 與 6、6、9；四個 P 值皆 0.999）。
- **四型 PPL1 一起阻斷 2 小時，會把記憶提早變成蛋白質合成依賴的。** 以 MB504B（PPL1-γ1pedc、γ2α′1、α2α′2、α3 四型）在訓練後阻斷 2 小時，未餵 CHX 時只有輕微下降（圖 6D 左半，n ＝ 6、5、6；P ＝ 0.590、0.207），**餵了 CHX 就整個消失**（右半，n ＝ 6、5、6；P ＝ 0.032、0.038）。作者的解讀是：原本在 Fig 2 裡屬於冷休克敏感的那筆記憶，現在變成蛋白質合成依賴的。**不在 MB504B 範圍內的 PPL1-α′3（MB304B）則沒有影響**（圖 S6I）。

#### 3.9 鈣成像：24 小時的痕跡換了地方

訓練後 24 小時，以 jGCaMP7f 比較同一隻果蠅對 CS+ 與 CS− 的反應（雙尾配對 t 檢定）。下表的 P 值取**圖上印的數值**，括號內為圖說所寫（兩者的差異見下方的不一致註記）：

| 區域（驅動品系） | 獎賞訓練 | 嫌惡訓練 | R + P 訓練 |
|---|---|---|---|
| **α3（KCαβ，VT49246）** | CS+ > CS−，n ＝ 10，P ＝ 0.0366（0.035） | CS+ > CS−，n ＝ 7，P ＝ 0.0405（0.040） | **量不到差異**，n ＝ 10，P ＝ 0.1074（0.107）；圖上 CS− 的平均反而高於 CS+ |
| **β′1（KCα′β′，VT30604）** | **量不到差異**，n ＝ 12，P ＝ 0.9953（0.995） | CS+ > CS−，n ＝ 12，P ＝ 0.0160（0.016） | CS+ > CS−，n ＝ 24，P ＝ 0.0357（0.035） |
| **γ1pedc（KCγ）** | **量不到差異**，n ＝ 16，P ＝ 0.1287（0.128） | **量不到差異**，n ＝ 13，P ＝ 0.0676（0.067）；圖上 CS− 高於 CS+ | CS+ > CS−，n ＝ 18，P ＝ 0.0053（0.005） |

α2 區的結果與 α3 相同（圖 S7A–C）。訓練後 2–3 小時的 γ1pedc：嫌惡訓練下 CS− 高於 CS+，獎賞訓練下 CS+ 高於 CS−，R + P 的型態像獎賞訓練但差異不明顯（圖 S7D–F）。γ2 區在 2–3 小時時獎賞與嫌惡都有痕跡、R + P 沒有（圖 S7G–I），24 小時時 R + P 也沒有（圖 S7J–L）——作者據此主張 R + P 的痕跡專一於 γ1pedc。

> ⚠️ **單篇自身不一致（圖上數值 vs 圖說）：** 圖說把九個 P 值一律截到小數第三位，但 **圖 7A 的 0.0366 在圖說裡寫成 0.035**（截斷應為 0.036，四捨五入應為 0.037），是九格裡唯一對不上的一格。其餘八格的截斷都正確。

#### 3.10 模型（圖 7J）

作者把三種訓練的分工畫成一張流程圖：

| 訓練 | 獲得 | 競爭（3 小時內） | 鞏固 | 提取 |
|---|---|---|---|---|
| 獎賞制約（傳統模式） | KCγ | — | KCγ 與 KCα′β′ | KCαβ |
| P + R（競爭—整合模式） | KCγ | 在 KCγ 迴路中，由多巴胺訊號調控 | KCγ（鞏固與整合） | KCαβ 與 KCα′β′ |
| R + P（競爭—整合模式） | KCγ | 同上 | KCγ 與 KCαβ | KCγ 與 KCα′β′ |

> 依圖 7J 逐格讀出。此表與討論節第 (i)–(iv) 點的敘述一致，本頁已逐條核對。

### 四、討論

**主張一：競爭只在早期出現，之後整合。** 證據是行為時間序列——3 小時內兩種價值互相拉扯（圖 1B、1C 的幅度打折；圖 6A–C 顯示 PPL1-γ1pedc 的操作只在前 3 小時有效），3 小時後趨近勝出（圖 1F、1G）。**這是本篇最紮實的一組證據**：有正負兩個方向的操作、有時間窗的上下界、有 23 °C 常溫對照。弱點是「整合」這個詞的操作型定義始終沒有給——行為上「趨近勝出」與「獎賞記憶衰減得慢、嫌惡記憶衰減得快」是同一個觀察，本篇沒有能把兩者分開的實驗。

**主張二：牴觸記憶用的是一組不同的迴路。** 證據是三張表（3.5、3.6、3.7）顯示 P + R、R + P 與單獨獎賞訓練在三個階段各自需要不同的 KC。**這是強的定性證據**，因為它建立在十幾組彼此獨立的阻斷實驗上，而且有兩個遺傳對照。**但它的強度被兩件事打折**：第一，判定「不受影響」的依據全是不顯著（本頁數過，全篇 118 個 P 值裡有 50 個不顯著，而所有的「某型 KC 不必要」都是其中之一），沒有任何一處做效力分析；第二，圖 3D、3H 與圖 4D 只有一個共用對照組，缺少 GAL4-only 的第二對照（見限制第 3 條）。

**主張三：牴觸訓練之後，傳統的嫌惡／獎賞痕跡不見了，換成另外兩個區。** 這是標題的來源，也是本篇最弱的一環。**三個「不見了」全部是不顯著**（α3 的 R + P：P ＝ 0.107；γ1pedc 的獎賞與嫌惡：0.128 與 0.068）。**而且本篇沒有做任何跨組比較**：九格全部是同一組內 CS+ 對 CS− 的配對 t 檢定，沒有一處檢定「R + P 組的 CS+ − CS− 差值是否不同於嫌惡組的差值」。要支持「痕跡換了地方」，需要的是**訓練類型 × 氣味**的交互作用，而本篇沒有報告（見限制第 5 條）。

**主張四：多巴胺訊號決定天平倒向哪邊。** 抑制 PPL1-γ1pedc 3 小時使 24 小時記憶更趨近，活化則無效（圖 6A、6B）。作者由此提出「PPL1-γ1pedc 的活性在訓練後先低、再逐漸升高」這個動態假說。**原文用的是 "we suspected" 與 "lead us to hypothesize"，本篇沒有直接量過 PPL1-γ1pedc 在這 3 小時內的活動**；這個時間曲線是推論，不是觀測。

**與其他研究的不一致，作者自己處理了兩處。** (1) Kong et al. 2024（ref 20，預印本）在小鼠顯示獎賞經驗促進恐懼記憶的消退；本篇認為差別在於 Kong 把獎賞與嫌惡線索放在消退階段，而本篇是把兩段制約接在一起。(2) Rahman et al. 2024（ref 19）的蟋蟀研究用類似典範卻得到「平行競爭」；本篇歸因於蟋蟀以章胺與多巴胺分管獎賞與懲罰，而果蠅兩者都由多巴胺負責，所以迴路本來就不同。

### 五、問題與限制

1. **⚠️ 方法節寫的 PI 公式方向與圖上的正負號相反。** 原文：「the half PI was calculated by subtracting the number of flies choosing the CS+ odor from those choosing the CS− odor and then dividing by the total number of flies」，照字面是（選 CS− 的隻數 − 選 CS+ 的隻數）÷ 總數，**對獎賞記憶會算出負值**。但圖 1B、1C 的縱軸明寫「Avoidance ←→ approach」，獎賞組是正值。**兩者至少有一個寫錯，本庫依圖採「正值＝趨近」。** 另外公式的結果是分數（±1），而圖上的刻度到 ±70，所以圖上的值應是乘過 100 的，原文未說明。
2. **溫度操作的時長在方法節與圖說之間對不上。** 方法節寫帶 Shi^ts^／TrpA1 的果蠅「依需要升到 31 °C 15 到 30 分鐘」，但圖 3–圖 6 的實驗設計圖寫的是 3 小時、2 小時、24 小時。**31 °C 的實際維持時間只能從每張圖的設計圖讀，方法節不可用。**
3. **三格實驗只有一個對照組。** 圖 3D（MB011B、MB057B）、圖 3H（MB057B、MB112C）、圖 4D（三型 KC 的 RICIN^CS^）都只有 `shi^ts^/2u` 或 `RICIN^CS^/2u` 這一個「只帶 UAS」的對照，**沒有對應的「只帶 GAL4」對照**；而同一篇的圖 3A–C、圖 4A–C、圖 5A–F 都做了兩個對照。**缺的那個對照正是用來排除驅動品系本身的插入效應的那一個。**
4. **全篇所有的陰性結論都靠不顯著，而且沒有效力分析。** 本頁 `grep` 全文確認沒有 power、effect size、equivalence、Cohen 任何一個字。最關鍵的三個陰性結果（圖 7C 的 P ＝ 0.107、圖 7G 的 0.128、圖 7H 的 0.068）樣本為 10、16、13 隻果蠅，其中圖 7H 的 0.068 已經接近顯著且方向明確（CS− 高於 CS+），把它當成「沒有痕跡」尤其冒險。
5. **圖 7 沒有做任何跨組比較。** 九格都是組內配對 t 檢定。要支持「R + P 的痕跡與嫌惡／獎賞的痕跡不同」，需要的是跨訓練類型的比較或交互作用檢定，本篇一次都沒做。**附帶一個同方向的問題：α3 區在獎賞訓練與嫌惡訓練下的痕跡方向相同（都是 CS+ > CS−），所以那個訊號本身分不出價值的正負**；既然分不出，它在 R + P 下消失，也就無法區分「兩筆記憶被整合了」與「兩筆記憶都沒寫進去」。本篇沒有討論這一點。
6. **圖 6A 的 n 比柱子少一個。** 圖上有五個基因型（`shi^ts^/MB320C`、`shi^ts^/2u`、`TRPA1/MB320C`、`TRPA1/2u`、`2u/MB320C`），圖說只給四個 n（9、7、6、7），`2u/MB320C` 的樣本數沒有報告。同一張圖的 C 格給了六個 n（8、6、9 與 6、6、9，共用最後一組），B 格則少了 `2u/MB320C` 這個基因型。
7. **CHX 的餵食時長在兩處不同。** 方法節寫「訓練前 16 到 18 小時」，圖 2I 的設計圖寫「16–20 hours」；行為方法節的斷食時間也是 16–20 小時。差異雖小，但 CHX 是全身投藥，暴露時間直接決定抑制程度。
8. **嫌惡制約的 CS− 時長沒有寫。** 方法節給了 CS+ 1 分鐘、電擊 12 × 1.5 秒、45 秒淨空氣，**然後只寫「再給第二個氣味（CS−），不配電擊」，沒有時長**。獎賞制約的兩個氣味都明寫 2 分鐘。所以兩種制約的氣味暴露總量不可比。
9. **本頁稽核出來、本篇自己沒有處理的問題：全篇報告了 118 個 P 值，其中 68 個顯著，而這 68 個裡有 29 個（43%）落在 0.01 < P < 0.05 這一段。** 逐圖的數目是：圖 1 共 14 個 P 值（9 顯著，3 個在該區間）、圖 2 共 14（10／6）、圖 3 共 26（18／6，其中 4 個來自圖說重複敘述的那一句）、圖 4 共 23（11／4）、圖 5 共 18（10／1）、圖 6 共 14（5／5）、圖 7 共 9（5／4）。Sidak 校正只作用在每一個 ANOVA 家族內部，**跨圖、跨實驗沒有任何校正**。這不表示結論錯，但表示**單看一個剛好低於 0.05 的 P 值不足以支撐一條結論**；本篇有幾條結論（例如圖 3H 的 MBON-β′1，P ＝ 0.027；圖 6D 的 PPL1 四型，P ＝ 0.032 與 0.038）正好就只靠這樣的值。
10. **星號與 P 值在兩處對不上。** 圖 3H 的 P ＝ 0.027 標成 `**`（圖例定義 `**` 為 P < 0.01），圖 4H 的 R + P 格 P ＝ 0.007 標成 `***`（圖例定義 `***` 為 P < 0.001）。兩處都是星號比 P 值該得的多一顆。
11. **作者自陳的限制。** (1) 結論只適用於**挨餓的果蠅**——獎賞制約必須靠飢餓驅動，而飢餓本身會把天平推向趨近；作者建議未來用非飢餓動物或設計能降低內在慾望的協定。(2) RICIN^CS^ 的限制（引 Davis & Giurfa 2012，ref 56）使他們無法排除獎賞長期記憶的蛋白質合成發生在 KC 之外。(3) 嫌惡長期記憶的蛋白質合成已知發生在蕈狀體外的 DAL 神經元（引 Chen et al. 2012，ref 55），本篇沒有檢查 DAL。

### 六、未來

**論文自陳的方向：** 用非飢餓的果蠅、或設計能讓嫌惡與獎賞動機等權的協定來重做牴觸訓練；直接量 PPL1-γ1pedc 在訓練後 3 小時內的活動變化，檢驗「先低後高」這個假說。

**本庫關注的後續：這篇留下的開口，庫內現在有三處可以接。** 第一處是 [[c-arm-asm]] 的限制第 1 條——「三篇的冷休克時機不同，而沒有人檢驗過時機是否重要」。本篇把冷休克固定在測驗前 1 小時、把**測驗時間**掃過 3/7/11/15/24 小時，是庫內第一份冷休克敏感度隨時間變化的曲線；**但它掃的是記憶的年齡，不是冷休克的施用時機**，所以那一條限制仍然成立。第二處是 [[c-memory-consolidation]] 的限制第 9 條——「以時間點定義的 LTM 不等於需要蛋白質合成的 LTM」。本篇在同一批動物上同時做了冷休克與 CHX 兩種判準，而且得到**兩者脫鉤**的結果（圖 6D：阻斷 PPL1 之後，原本冷休克敏感的記憶變成 CHX 敏感的），這是庫內第一個「同一筆記憶可以在兩種判準之間移動」的直接例子。第三處是 [[e-kenyon-cell]]：庫內既有的 KC 三型分工表假設分工由細胞型別決定，本篇指出它至少也由訓練協定決定。

**尚未被回答的：** 「整合」除了「趨近勝出」之外有沒有獨立的讀數？如果把兩段訓練的強度調成等權（例如把電擊提高、或把果蠅餵飽），勝出的還是趨近嗎？本篇用 30 V 對 90 V 做過一半的答案（圖 S1B：30 V 幾乎產生不出牴觸效果），但那是在削弱嫌惡端，不是在加強它。

---

## 圖

### 圖 1：牴觸訓練的設計，與「跟著最近一次訓練走」

![圖 1](../../assets/ullah2025-fig1.jpg)

<small>圖片出處：Ullah, Hwang, Hsu & Chiang. *Science Advances* 11(33):eadv2441 (2025)，Figure 1。© 2025 The Authors，CC BY-NC 4.0 授權，整張原樣重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12356261/)。</small>

> **原圖說（Figure 1）：** Contradictory training interferes with initial learning. (**A**) Contradictory training paradigm: Wild-type flies were trained consecutively under two different olfactory classical conditioning paradigms, aversive (punishment) and appetitive (reward) associative conditioning. The same odor paired with a negative reinforcement (electric shock) was also paired with a positive reinforcement (sugar). (**B**) Reward + punish (R + P)–trained flies exhibited avoidance behavior after training (n = 6 for each group, P < 0.0001 and P = 0.04 respectively). (**C**) Punish + reward (P + R)–trained flies produced approach behavior after training (n = 7, 7, and 9) (P = 0.003 and P < 0.0001). (**D**) The P + R effect was reduced when there were 0.5- to 1-hour resting intervals between punish and appetitive trainings (n = 6 for each group, P = 0.005, 0.035, 0.265, and 0.198). (**E**) The effect of R + P was reduced when flies were given a 1-hour break between punishment and appetitive training (n = 9, 6, and 7, P = 0.0043 and 0.528). (**F** and **G**) Approach behavior was observed in 3-hour memory in (F) P + R (n = 6 for each group, P = 0.087 and 0.046) and (G) R + P condition (n = 6, P = 0.203 and P < 0.0001). Statistical analysis was performed using one-way analysis of variance (ANOVA) with Sidak's post hoc test. Asterisks indicate statistical significance. *P < 0.05, **P < 0.01, ***P < 0.001, and ****P < 0.0001. ns, not significant. In all figures, each value represents mean ± SEM. h, hours.

**圖說中譯：** 牴觸訓練干擾最初的學習。(A) 牴觸訓練典範：野生型果蠅連續接受嫌惡（懲罰）與獎賞兩種不同的嗅覺古典制約；配過負增強（電擊）的同一個氣味也配上正增強（糖）。(B) 獎賞＋懲罰（R + P）訓練的果蠅在訓練後表現躲避（每組 n ＝ 6，P 分別 < 0.0001 與 ＝ 0.04）。(C) 懲罰＋獎賞（P + R）訓練的果蠅在訓練後表現趨近（n ＝ 7、7、9）（P ＝ 0.003 與 P < 0.0001）。(D) 懲罰與獎賞訓練之間插入 0.5 至 1 小時的休息後，P + R 的效果減弱（每組 n ＝ 6，P ＝ 0.005、0.035、0.265、0.198）。(E) 懲罰與獎賞訓練之間給 1 小時休息後，R + P 的效果減弱（n ＝ 9、6、7，P ＝ 0.0043 與 0.528）。(F、G) 3 小時記憶中觀察到趨近行為：(F) P + R（每組 n ＝ 6，P ＝ 0.087 與 0.046）與 (G) R + P（n ＝ 6，P ＝ 0.203 與 P < 0.0001）。統計以單因子 ANOVA ＋ Sidak 事後檢定。星號表示統計顯著性。*P < 0.05、**P < 0.01、***P < 0.001、****P < 0.0001。ns 為不顯著。所有圖的數值皆為平均值 ± SEM。h 為小時。

**解讀：** **這張圖真正該看的是 A 格，而它最容易被跳過。** A 格的示意圖交代了全篇的關鍵設計：兩段制約用的是**同一對氣味、同一個 CS+**。如果不是同一個 CS+，兩段訓練就不牴觸，果蠅可以各記各的——這正是圖 S1A 的對照所驗證的。沒看懂 A 格，後面所有的「牴觸」都會被誤解成「先後做了兩種訓練」。

**B、C 兩格的重點不在「方向跟著最近一次」，而在牴觸組同時不同於兩個單一訓練組。** 四個比較全部顯著（B 的 P < 0.0001 與 0.04、C 的 0.003 與 < 0.0001）。這個雙重差異排除了「前一段訓練被完全擦掉」的可能——若擦掉了，牴觸組應該與最近那一段的單一訓練組無異。本頁由圖上量得牴觸組的幅度約為對應單一訓練組的一半（B 約 −22 對 −45，C 約 +15 對 +50；※ 從圖判讀，原文沒有給數值，也沒有把兩組的差值拿去做檢定）。

**D 格的括號畫法與圖說的四個 P 值對不上。** 圖上可以辨認出五段括號：`***` 跨「Reward–P + R」、`*` 的線從 P + R 延伸到右邊兩組、`ns` 的叉狀括號從 Reward 分岔到右邊兩組。叉狀括號代表兩個比較，所以五段括號至少對應五個比較，而圖說只給四個 P 值（0.005、0.035、0.265、0.198）。**本頁不替它指派對應關係**；能確定的只有圖說自己說的那句話：插入休息之後 P + R 的效果減弱。

**E 格的視覺陷阱：縱軸的 0 在最上面、−70 在最下面，柱子從上往下長。** 看起來「高」的柱子其實是躲避得少的那一組。R + P 的柱子最短（約 −22），加了 1 小時休息的 R_1hr_P（約 −32）與單獨懲罰（約 −45）之間標 `ns`（P ＝ 0.528）。

**F、G 兩格要注意的是「ns」的位置。** 3 小時記憶中，牴觸組與**獎賞組**之間是 ns（F 的 0.087、G 的 0.203），與**懲罰組**之間才顯著。所以這兩格說的是「牴觸組看起來像獎賞組」，而不是「牴觸組達到了獎賞組的水準」——前者是沒有差異的證據不足，後者是等效性，而本篇沒有做等效性檢驗。F 格的 0.087 與 0.046 一個在 0.05 上面、一個在下面，**兩者的實際差距遠小於「顯著／不顯著」這個二分法給人的印象**。

### 圖 2：鞏固慢、而且需要新的蛋白質

![圖 2](../../assets/ullah2025-fig2.jpg)

<small>圖片出處：Ullah, Hwang, Hsu & Chiang. *Science Advances* 11(33):eadv2441 (2025)，Figure 2。© 2025 The Authors，CC BY-NC 4.0 授權，整張原樣重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12356261/)。</small>

> **原圖說（Figure 2）：** Reward memory predominates over time. (**A**) P + R contradictory trained flies followed by cold shock did not show stable memory (n = 6, 8, 7, 7, and 9; P = 0.999, 0.197, 0.140, 0.002, and 0.003). (**B** to **E**) Cold shock treatment was applied at different time points to examine the anesthesia resistant memory (n = 7 and 9, 6 and 7, 6 and 6, and 8 and 8; P = 0.010, P = 0.014, P = 0.049, and P = 0.204). (**F**) A progressive increase in consolidated memory formation was observed from 3 to 24 hours. (**G**) The 24-hour c-LTM was observed in R + P training (n = 8, 7, and 6; P = 0.041 and P < 0.0001). (**H**) CHX-fed flies exhibited disrupted 24-hour memory (n = 7, 8, and 9; P = 0.030). (**I**) The 24-hour P + R and R + P memories were compromised in CHX-fed flies compared to the untreated flies (n = 8 and 8; 7 and 9; P = 0.038 and P = 0.014). All figures display values as mean ± SEM. Statistical comparison was carried out by two-tailed unpaired t test for [(B) to (E), (H), and (I)], *P < 0.05. However, for other groups, one-way ANOVA with Sidak's post hoc test was conducted to analyze statistical significance. Asterisks indicate statistical significance. *P < 0.05, **P < 0.01, and ****P < 0.0001.

**圖說中譯：** 獎賞記憶隨時間勝出。(A) P + R 牴觸訓練後施以冷休克的果蠅沒有表現出穩定的記憶（n ＝ 6、8、7、7、9；P ＝ 0.999、0.197、0.140、0.002、0.003）。(B–E) 在不同時間點施以冷休克以檢查抗麻醉記憶（n ＝ 7 與 9、6 與 7、6 與 6、8 與 8；P ＝ 0.010、0.014、0.049、0.204）。(F) 從 3 到 24 小時觀察到已鞏固記憶的形成逐步增加。(G) R + P 訓練中觀察到 24 小時的 c-LTM（n ＝ 8、7、6；P ＝ 0.041 與 P < 0.0001）。(H) 餵食 CHX 的果蠅 24 小時記憶受損（n ＝ 7、8、9；P ＝ 0.030）。(I) 與未處理的果蠅相比，餵食 CHX 的果蠅 24 小時 P + R 與 R + P 記憶都受損（n ＝ 8 與 8；7 與 9；P ＝ 0.038 與 P ＝ 0.014）。所有圖的數值為平均值 ± SEM。(B)–(E)、(H)、(I) 以雙尾未配對 t 檢定比較，*P < 0.05；其餘各組以單因子 ANOVA ＋ Sidak 事後檢定。星號表示統計顯著性。*P < 0.05、**P < 0.01、****P < 0.0001。

**解讀：** **F 格是全篇最重要也最被低估的一張小圖，而它同時是本篇與自己對不上的地方。** 圖說與正文都說「從 3 到 24 小時逐步增加」，但圖上 24 小時那一點低於 15 小時那一點（本頁由圖判讀約 0.72 對 0.80）。F 格沒有誤差棒、沒有 n、沒有統計檢定，**它是 B–E 四組的組平均相除得到的單一數列**，因此和 [[c-arm-asm]] 頁指出的 ASM 一樣是個沒有離散度的差值／比值，不能直接對它做趨勢檢定。本篇的結論「鞏固是漸進的」實際上只有 B–E 四個獨立的兩組比較支撐。

**B–E 四格要一起看才看得出論證的形狀。** 四個 P 值是 0.010、0.014、0.049、0.204，**顯著性隨時間單調下降，第三個（15 小時，P ＝ 0.049）只是勉強低於 0.05**。本篇的主張「24 小時才鞏固完成」實際上是「第四個檢定不顯著」，而第四組的 n 只有 8 與 8。把 15 小時的 0.049 與 24 小時的 0.204 當成質的轉變，是在過度解讀兩個相鄰的檢定結果。

**A 格的視覺陷阱：最右邊那根柱子低於零線。** 圖說用 "did not show stable memory"，正文用 "abolished"，但圖上 P + R 冷休克組的平均落在約 −10（※ 從圖判讀），也就是從趨近翻成微弱躲避。**本篇沒有對這一格做「是否顯著不等於零」的單一樣本檢定**，所以「翻成躲避」只能當作觀察，不能當作結論；但「abolished」這個詞也掩蓋了它。

**I 格的 n 指派有歧義。** 圖上的橫軸順序是 R+P_CHX−、R+P_CHX+、P+R_CHX−、P+R_CHX+，圖說的句子順序卻是「P + R and R + P」，而 n 寫成「8 and 8；7 and 9」。**照圖的順序，8 與 8 是 R + P；照圖說的句子，8 與 8 是 P + R。** 本頁不替它指派。另外 I 格的縱軸是 0–50，與同一張圖其他各格的 0–70 不同，柱子的視覺高度不可跨格比較。

**H 格用兩尾未配對 t 檢定處理三個組。** 圖說明寫 (H) 屬於用 t 檢定的那一群，而 H 格有三根柱子、只報一個 P 值（0.030）。三組資料用兩組的檢定，沒有說明是哪兩組在比，也沒有做多重比較校正。

### 圖 3：24 小時記憶的提取，用哪一組 KC 取決於訓練順序

![圖 3](../../assets/ullah2025-fig3.jpg)

<small>圖片出處：Ullah, Hwang, Hsu & Chiang. *Science Advances* 11(33):eadv2441 (2025)，Figure 3。© 2025 The Authors，CC BY-NC 4.0 授權，整張原樣重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12356261/)。</small>

> **原圖說（Figure 3）：** KCα'β' and KCαβ are necessary for contradictory memory retrieval. (**A** to **H**) Transgenic flies expressing shi^ts^ were trained in contradictory paradigms and rested for 24 hours at a permissive temperature of 23°C, followed by testing at a restrictive temperature of 31°C. [(A) and (B)] The 24-hour P + R memory was compromised in VT49246-GAL4 > UAS-Shi^ts^ (KCαβ) and VT30604-GAL4 > UAS-Shi^ts^ (KCα'β') flies (n = 6, 6, and 6; P = 0.0001 and P = 0.001; n = 6, 9, and 8; P = 0.005 and P = 0.004). (**C**) No 24-hour P + R memory deficit was observed in R16A06-GAL4 > UAS-Shi^ts^ (KCγ) flies (n = 5, 8, and 9; P = 0.829 and P = 0.989). (**D**) Recall of 24-hour P + R memory was disrupted in MB011B-GAL4 > UAS-Shi^ts^ (MBON-β'2) and MB057B-GAL4 > UAS-Shi^ts^ (MBON-β'1) flies (n = 8, 7, and 8; P = 0.036 and P = 0.029). (**E**) Disruption of KCαβ output activity affected 24-hour reward memory, whereas 24-hour R + P memory was intact (n = 6, 6, and 6; P = 0.01 and P = 0.001; n = 6, 6, and 6; P = 0.997 and 0.749). [(F) and (G)] Inhibition of KCγ and KCα'β' activity led to impairment of R + P 24-hour memory (n = 6, 6, and 6; P = 0.951 and 0.996; n = 6, 6, and 6; P = 0.999 and 0.971; n = 6, 6, and 6; P = 0.035 and 0.002). [(F) and (G)] Inhibition of KCγ and KCα'β' activity led to impairment of R + P 24-hour memory (n = 6, 6, and 6; 6, 6, and 6; 6, 6, and 6; P = 0.004 and P = 0.0002; n = 7, 7, and 7; P = 0.004 and P = 0.027). (**H**) The 24-hour R + P memory was disrupted in MB057B-GAL4 > UAS-Shi^ts^ and MB112C-G GAL4 > UAS-Shi^ts^ (MBON-γ1pedc > αβ) flies (n = 9 and 10, P = 0.027; n = 6 and 6, P = 0.004). (**I**) The 1-hour R + P memory was disrupted in C739-GAL4 > UAS-Shi^ts^ (KCαβ) flies (n = 7, 6, and 7; P = 0.0002). VT57244-GAL4 labeled KCα'β'. (**J**) VT30604-GAL4 > UAS-Shi^ts^ flies trained with R + P contradictory condition showed 24-hour memory damage (n = 6 and 6, P = 0.013). All figures display values as mean ± SEM. Statistical comparisons were carried out by one-way ANOVA with Sidak's post hoc test. Asterisks indicate statistical significance. *P < 0.05, **P < 0.01, ***P < 0.001, and ****P < 0.0001.

**圖說中譯：** KCα′β′ 與 KCαβ 是牴觸記憶提取所必需。(A–H) 表現 shi^ts^ 的轉殖果蠅接受牴觸訓練，在許可溫度 23 °C 下休息 24 小時，再於限制溫度 31 °C 下測驗。(A、B) VT49246-GAL4 > UAS-Shi^ts^（KCαβ）與 VT30604-GAL4 > UAS-Shi^ts^（KCα′β′）果蠅的 24 小時 P + R 記憶受損（n ＝ 6、6、6；P ＝ 0.0001 與 0.001；n ＝ 6、9、8；P ＝ 0.005 與 0.004）。(C) R16A06-GAL4 > UAS-Shi^ts^（KCγ）果蠅沒有 24 小時 P + R 記憶缺損（n ＝ 5、8、9；P ＝ 0.829 與 0.989）。(D) MB011B-GAL4 > UAS-Shi^ts^（MBON-β′2）與 MB057B-GAL4 > UAS-Shi^ts^（MBON-β′1）果蠅的 24 小時 P + R 記憶回憶受到破壞（n ＝ 8、7、8；P ＝ 0.036 與 0.029）。(E) 阻斷 KCαβ 輸出影響 24 小時獎賞記憶，而 24 小時 R + P 記憶完好（n ＝ 6、6、6；P ＝ 0.01 與 0.001；n ＝ 6、6、6；P ＝ 0.997 與 0.749）。(F、G) 抑制 KCγ 與 KCα′β′ 活動導致 R + P 的 24 小時記憶受損（n ＝ 6、6、6；P ＝ 0.951 與 0.996；n ＝ 6、6、6；P ＝ 0.999 與 0.971；n ＝ 6、6、6；P ＝ 0.035 與 0.002）。(F、G) 抑制 KCγ 與 KCα′β′ 活動導致 R + P 的 24 小時記憶受損（n ＝ 6、6、6；6、6、6；6、6、6；P ＝ 0.004 與 0.0002；n ＝ 7、7、7；P ＝ 0.004 與 0.027）。(H) MB057B-GAL4 > UAS-Shi^ts^ 與 MB112C-GAL4 > UAS-Shi^ts^（MBON-γ1pedc>αβ）果蠅的 24 小時 R + P 記憶受到破壞（n ＝ 9 與 10，P ＝ 0.027；n ＝ 6 與 6，P ＝ 0.004）。(I) C739-GAL4 > UAS-Shi^ts^（KCαβ）果蠅的 1 小時 R + P 記憶受到破壞（n ＝ 7、6、7；P ＝ 0.0002）。VT57244-GAL4 標記 KCα′β′。(J) 以 R + P 牴觸條件訓練的 VT30604-GAL4 > UAS-Shi^ts^ 果蠅 24 小時記憶受損（n ＝ 6 與 6，P ＝ 0.013）。所有圖的數值為平均值 ± SEM。統計以單因子 ANOVA ＋ Sidak 事後檢定。星號表示統計顯著性。*P < 0.05、**P < 0.01、***P < 0.001、****P < 0.0001。

**解讀：** **圖說把「[(F) and (G)]」那一句整句印了兩遍，而兩遍的數字不同。** 這是本篇最嚴重的一處自身不一致。本頁逐格比對圖上的星號後確定要採第二遍：圖 3F 的 R + P 群標的是 `**` 與 `***`，只有第二遍的 0.004 與 0.0002 對得上；第一遍的「0.035 與 0.002」會畫成 `*` 與 `**`。圖 3G 的 `**` 與 `*` 對應 0.004 與 0.027，n 是第二遍的 7、7、7 而非第一遍的 6、6、6。**引用這張圖的 n 或 P 時務必指明採哪一遍。**

**E 格與 F 格並排看，才是這張圖的論證核心，而圖說沒有把它講出來。** E 格顯示阻斷 KCαβ 會毀掉 24 小時**獎賞**記憶（P ＝ 0.01、0.001），卻不影響 R + P（P ＝ 0.997、0.749）；F 格顯示阻斷 KCα′β′ 不影響獎賞、也不影響懲罰，**只影響 R + P**。**兩格合起來才成立「R + P 不是獎賞記憶，也不是嫌惡記憶」這個結論**——單看任何一格都不夠。這兩格各自內含的三個訓練條件（Reward／Punish／R + P）是同一篇裡唯一把三種訓練並排在同一張圖、同一批基因型上的地方。

**F 格還有一個圖說沒提的細節：R + P 群的實驗組柱子落在零線以下。** 阻斷 KCα′β′ 之後，24 小時的 R + P 表現不是回到零，而是約 −7（※ 從圖判讀），也就是回頭出現躲避。如果整合後的記憶只是「獎賞記憶蓋過嫌惡記憶」，阻斷提取應該讓分數趨近於零；**翻成負值比較像是「趨近那一半被拿掉之後，底下的躲避露出來」**。這個觀察支持作者的整合說，但本篇沒有用到它，也沒有對零做檢定。

**D 格與 H 格的對照設計比同圖其他各格弱一級。** A、B、C、E、F、G 都有 `shi^ts^/2u` 與 `2u/GAL4` 兩個對照，**D 與 H 只有 `shi^ts^/2u` 一個**。缺的正是「只帶 GAL4」的那個，而它才是用來排除 MB011B／MB057B／MB112C 這些 split-GAL4 插入本身造成行為差異的對照。

**H 格的星號給多了。** P ＝ 0.027 按圖例（`**` 為 P < 0.01）應標 `*`，圖上標的是 `**`。同格另一個比較的 P ＝ 0.004 標 `**` 才是對的。

**I 格的視覺陷阱：縱軸只標了 −10 與 −50 兩個刻度，0 在最上面那條線上但沒有標數字。** 不細看會把它讀成一張「正值」的圖。三根柱子由上而下掛著，`shi^ts^/C739` 最短（約 −5，※ 從圖判讀），表示阻斷 KCαβ 之後 1 小時的躲避幾乎消失。本格的縱軸範圍（0 至 −50）與同圖其餘各格（0 至 50）相反，柱高不可跨格比較。

### 圖 4：蛋白質合成的位置，與獲得期的共同關卡

![圖 4](../../assets/ullah2025-fig4.jpg)

<small>圖片出處：Ullah, Hwang, Hsu & Chiang. *Science Advances* 11(33):eadv2441 (2025)，Figure 4。© 2025 The Authors，CC BY-NC 4.0 授權，整張原樣重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12356261/)。</small>

> **原圖說（Figure 4）：** Protein synthesis is crucial for c-LTM expression. (**A** to **C**) R16A06-GAL4 > UAS-RICIN^cs^ flies but not VT49246 > UAS-RICIN^cs^ and VT30604 > UAS-RICIN^cs^ flies exhibited loss of 24-hour P + R memory (n = 8, 7, and 6; P = 0.993 and 0.769; n = 7, 7, and 8; P = 0.965 and 0.173; n = 9, 11, and 11; P = 0.005 and 0.009). (**D**) Expression of RICIN^cs^ in KCαβ, KCα'β', and KCγ showed disrupted memory in R + P (n = 6, 7, 6, and 6; P = 0.004, P = 0.035, and P = 0.023). (**E** to **H**) VT30604-GAL4 > UAS-Shi^ts^, VT49246-Gal4 > UAS-Shi^ts^, and R16A06-Gal4 > UAS-Shi^ts^ flies were subjected to P + R, R + P, or appetitive training at 31°C. R16A06-GAL4 > UAS-Shi^ts^ flies exhibited a marked impairment across all training types (n = 5, 6, 6, and 6; P = 0.994, 0.999, 0.592, and 0.999; n = 6, 6, 6, and 6; P = 0.994, 0.948, 0.999, and 0.938; n = 5, 4, and 4; P = 0.012 and 0.022; n = 6, 7, and 6; P = 0.0001 and 0.0001; n = 6, 7, and 6; P = 0.007 and 0.0001). Statistical analysis was performed using one-way ANOVA with Sidak's post hoc test. Asterisks indicate statistical significance. *P < 0.05, **P < 0.01, ***P < 0.001, and ****P < 0.0001. In all figures, each value represents mean ± SEM.

**圖說中譯：** 蛋白質合成對 c-LTM 的表現至關重要。(A–C) R16A06-GAL4 > UAS-RICIN^cs^ 果蠅喪失 24 小時 P + R 記憶，VT49246 > UAS-RICIN^cs^ 與 VT30604 > UAS-RICIN^cs^ 果蠅則沒有（n ＝ 8、7、6；P ＝ 0.993 與 0.769；n ＝ 7、7、8；P ＝ 0.965 與 0.173；n ＝ 9、11、11；P ＝ 0.005 與 0.009）。(D) 在 KCαβ、KCα′β′ 與 KCγ 表現 RICIN^cs^ 都使 R + P 記憶受損（n ＝ 6、7、6、6；P ＝ 0.004、0.035、0.023）。(E–H) VT30604-GAL4 > UAS-Shi^ts^、VT49246-Gal4 > UAS-Shi^ts^ 與 R16A06-Gal4 > UAS-Shi^ts^ 果蠅在 31 °C 下接受 P + R、R + P 或獎賞訓練。R16A06-GAL4 > UAS-Shi^ts^ 果蠅在所有訓練類型上都明顯受損（n ＝ 5、6、6、6；P ＝ 0.994、0.999、0.592、0.999；n ＝ 6、6、6、6；P ＝ 0.994、0.948、0.999、0.938；n ＝ 5、4、4；P ＝ 0.012 與 0.022；n ＝ 6、7、6；P ＝ 0.0001 與 0.0001；n ＝ 6、7、6；P ＝ 0.007 與 0.0001）。統計以單因子 ANOVA ＋ Sidak 事後檢定。星號表示統計顯著性。*P < 0.05、**P < 0.01、***P < 0.001、****P < 0.0001。所有圖的數值為平均值 ± SEM。

**解讀：** **A–C 與 D 的對照設計不同級，而圖說沒有提醒。** A、B、C 各有 `RICIN^cs^/2u` 與 `2u/GAL4` 兩個對照；**D 把三個實驗基因型並排在同一個 `RICIN^cs^/2u` 對照旁邊，沒有任何 GAL4-only 對照**。D 是支撐「R + P 的長期記憶需要三型 KC 全部合成新蛋白質」這個較強主張的唯一一張圖，卻是對照最少的一張。

**D 格也是全篇唯一一處三個實驗組共用一個對照、做了三次比較的設計。** 三個 P 值 0.004、0.035、0.023 中有兩個落在 0.01–0.05。Sidak 校正只在這個 ANOVA 家族內部作用，而這個家族只有三個比較；**如果把 A–C 與 D 視為同一組問題（「哪一型 KC 需要新蛋白質」），實際上做了九個比較。**

**G 格是全篇樣本最小的一格：n ＝ 5、4、4。** 兩個對照組各只有四組果蠅，而它支撐的是「KCγ 在 P + R 的獲得期必要」這條結論的一半（另一半是 H 格的 R + P，n ＝ 6、7、6）。G 格的 P ＝ 0.012 與 0.022 都落在 0.01–0.05。**引用「KCγ 是獲得期的共同關卡」時，應該引 H 格而不是 G 格。**

**H 格的星號給多了一顆。** R + P 群的 P ＝ 0.007 按圖例（`***` 為 P < 0.001）應標 `**`，圖上標 `***`。同格另一個 0.0001 標 `****` 是對的。

**E、F 兩格的第一根柱子是同基因型的獎賞訓練組，不是對照品系。** 四根柱子的標籤是 `shi^ts^/VT30604_Reward`、`shi^ts^/VT30604_P+R`、`shi^ts^/2u_P+R`、`2u/VT30604_P+R`。所以 ns 括號橫跨的是「同一基因型的兩種訓練」加「同一訓練的三種基因型」兩類比較混在一起，**圖說給的四個 P 值沒有說明哪一個對哪一組**。

### 圖 5：鞏固期的輸出阻斷，又是另一組分工

![圖 5](../../assets/ullah2025-fig5.jpg)

<small>圖片出處：Ullah, Hwang, Hsu & Chiang. *Science Advances* 11(33):eadv2441 (2025)，Figure 5。© 2025 The Authors，CC BY-NC 4.0 授權，整張原樣重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12356261/)。</small>

> **原圖說（Figure 5）：** KCγ is critical to consolidating contradictory memory. (**A** to **C**) Memory deficit was observed in P + R–conditioned R16A06-Gal4 > UAS-Shi^ts^ flies but not VT30604-GAL4 > UAS-Shi^ts^ and VT49246-GAL4 > UAS-Shi^ts^ flies when the output activity was inhibited during consolidation (n = 6, 7, and 7; P = 0.239 and 0.704; n = 6, 6, and 6; P = 0.866 and 0.602; n = 9, 8, and 8; P = 0.009 and 0.017). (**D** to **F**) Memory deficit was observed in appetitive conditioning in R16A06-GAL4 > UAS-Shi^ts^ and VT30604-GAL4 > UAS-Shi^ts^ flies but not VT49246-GAL4 > UAS-Shi^ts^ flies when the output activity was inhibited during consolidation. However, memory deficit was observed in R + P conditioning in R16A06-GAL4 > UAS-Shi^ts^ and VT49246-GAL4 > UAS-Shi^ts^ flies but not VT30604-GAL4 > UAS-Shi^ts^ flies (n = 8, 6, and 6; P = 0.417 and 0.332; n = 6, 6, and 6; P = 0.0003 and 0.0001; n = 6, 6, and 6; P = 0.003 and 0.0001; n = 6, 6, and 6; P = 0.0001 and 0.0001; n = 7, 6, and 6; P = 0.0001 and 0.0001; n = 6, 6, and 6; P = 0.999 and 0.514). Statistical significance was assessed using one-way ANOVA with Sidak's post hoc test. Asterisks denote the significance level; *P < 0.05, **P < 0.01, ***P < 0.001, and ****P < 0.0001. Values in all figures are shown as mean ± SEM.

**圖說中譯：** KCγ 對牴觸記憶的鞏固至關重要。(A–C) 在鞏固期阻斷輸出活動時，P + R 制約的 R16A06-Gal4 > UAS-Shi^ts^ 果蠅出現記憶缺損，VT30604-GAL4 > UAS-Shi^ts^ 與 VT49246-GAL4 > UAS-Shi^ts^ 果蠅則沒有（n ＝ 6、7、7；P ＝ 0.239 與 0.704；n ＝ 6、6、6；P ＝ 0.866 與 0.602；n ＝ 9、8、8；P ＝ 0.009 與 0.017）。(D–F) 在鞏固期阻斷輸出活動時，獎賞制約的 R16A06-GAL4 > UAS-Shi^ts^ 與 VT30604-GAL4 > UAS-Shi^ts^ 果蠅出現記憶缺損，VT49246-GAL4 > UAS-Shi^ts^ 果蠅則沒有；而 R + P 制約則是 R16A06-GAL4 > UAS-Shi^ts^ 與 VT49246-GAL4 > UAS-Shi^ts^ 果蠅出現缺損，VT30604-GAL4 > UAS-Shi^ts^ 果蠅沒有（n ＝ 8、6、6；P ＝ 0.417 與 0.332；n ＝ 6、6、6；P ＝ 0.0003 與 0.0001；n ＝ 6、6、6；P ＝ 0.003 與 0.0001；n ＝ 6、6、6；P ＝ 0.0001 與 0.0001；n ＝ 7、6、6；P ＝ 0.0001 與 0.0001；n ＝ 6、6、6；P ＝ 0.999 與 0.514）。統計以單因子 ANOVA ＋ Sidak 事後檢定評估。星號表示顯著性程度；*P < 0.05、**P < 0.01、***P < 0.001、****P < 0.0001。所有圖的數值為平均值 ± SEM。

**解讀：** **這張圖是全篇對照設計最完整的一張（六組比較、每組兩個對照、十二個 P 值），也是結論最乾淨的一張。** D、E、F 三格各自把「獎賞」與「R + P」並排在同一批基因型上，因此「同一型 KC 對兩種訓練的必要性不同」這件事是在同一張圖內部成立的，不必跨圖比較。

**真正該看的是 D 與 F 的交叉。** D（KCαβ）：獎賞不受影響（P ＝ 0.417、0.332）、R + P 受損（0.0003、0.0001）。F（KCα′β′）：獎賞受損（0.0001、0.0001）、R + P 不受影響（0.999、0.514）。**兩格正好對調**，這種雙向解離比單一方向的缺損強得多，因為它同時排除了「某個品系的果蠅就是比較笨」這一類的解釋。**這是全篇論證強度最高的一處，而圖說把它寫成一長串 n 與 P，沒有點出解離的結構。**

**E 格（KCγ）則是四格全中**：獎賞與 R + P 的鞏固都需要 KCγ。所以 KCγ 不是牴觸記憶專屬的；**它是鞏固期的共同零件**，和獲得期的角色（圖 4G、4H）一致。**「KCγ 對牴觸記憶的鞏固至關重要」這個圖題因此有點誤導**——由這張圖看，KCγ 對獎賞記憶的鞏固同樣重要，有鑑別力的是 KCαβ 與 KCα′β′ 的對調。

**C、D、E 三格的實驗組柱子都落在零線以下**（※ 從圖判讀），與圖 3F 的情形相同：阻斷之後不是回到零，而是翻成躲避。本篇沒有對任何一格做對零的檢定。

**A、B 兩格的縱軸從 0 起跳、沒有負值區**，而 C–F 有負值區。同一張圖內部縱軸範圍不一致，**A、B 的柱子看起來比 C–F 的同高柱子更高**。

### 圖 6：PPL1-γ1pedc 決定天平倒向哪邊

![圖 6](../../assets/ullah2025-fig6.jpg)

<small>圖片出處：Ullah, Hwang, Hsu & Chiang. *Science Advances* 11(33):eadv2441 (2025)，Figure 6。© 2025 The Authors，CC BY-NC 4.0 授權，整張原樣重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12356261/)。</small>

> **原圖說（Figure 6）：** Regulation of behavioral transition by DANs. (**A**) MB320C-GAL4 > UAS-Shi^ts^ and MB320C-GAL4 > UAS-TrpA1 flies were trained in R + P training and maintained at 23°C for 20 min and then moved to 31°C for 3 hours. Enhanced 24-hour memory was observed in MB320C-GAL4 > UAS-Shi^ts^ (n = 9, 7, 6, and 7; P = 0.034, 0.020, 0.885, and 0.999). (**B**) Flies with P + R training were initially maintained at 23°C for 20 min and then moved to 31°C for 3 hours. Enhanced 24-hour memory was observed in MB320C-GAL4 > UAS-Shi^ts^ (n = 6, 6, 6, and 6; P = 0.029 and 0.999). (**C**) Transgenic flies were moved to 31°C for 3 hours after 3 hours of training. No significant difference was observed in either training condition (n = 8, 6, and 9; P = 0.999 and P = 0.999; n = 6, 6, and 9; P = 0.999 and P = 0.999). (**D**) Transgenic flies with P + R training fed with either CHX or water were moved to 31°C for 2 hours after training and tested for memory. CHX-fed MB504B-GAL4 > UAS-Shi^ts^ flies exhibited significant disruption (n = 6, 5, and 6; P = 0.590 and 0.207; n = 6, 5, and 6; P = 0.032 and 0.038). Statistical analysis was conducted using a one-way ANOVA followed by Sidak's post hoc test. Statistical significance is indicated by asterisks: *P < 0.05. All figures show values as mean ± SEM.

**圖說中譯：** 多巴胺神經元對行為轉換的調控。(A) MB320C-GAL4 > UAS-Shi^ts^ 與 MB320C-GAL4 > UAS-TrpA1 果蠅接受 R + P 訓練，先在 23 °C 維持 20 分鐘，再移到 31 °C 3 小時。MB320C-GAL4 > UAS-Shi^ts^ 的 24 小時記憶增強（n ＝ 9、7、6、7；P ＝ 0.034、0.020、0.885、0.999）。(B) P + R 訓練的果蠅先在 23 °C 維持 20 分鐘，再移到 31 °C 3 小時；MB320C-GAL4 > UAS-Shi^ts^ 的 24 小時記憶增強（n ＝ 6、6、6、6；P ＝ 0.029 與 0.999）。(C) 轉殖果蠅在訓練後 3 小時移到 31 °C 3 小時；兩種訓練條件都沒有顯著差異（n ＝ 8、6、9；P ＝ 0.999 與 0.999；n ＝ 6、6、9；P ＝ 0.999 與 0.999）。(D) P + R 訓練、餵食 CHX 或水的轉殖果蠅在訓練後移到 31 °C 2 小時，再測記憶。餵食 CHX 的 MB504B-GAL4 > UAS-Shi^ts^ 果蠅出現顯著破壞（n ＝ 6、5、6；P ＝ 0.590 與 0.207；n ＝ 6、5、6；P ＝ 0.032 與 0.038）。統計以單因子 ANOVA ＋ Sidak 事後檢定。星號表示統計顯著性：*P < 0.05。所有圖的數值為平均值 ± SEM。

**解讀：** **A 格的圖說少給一個 n。** 圖上有五個基因型（`shi^ts^/MB320C`、`shi^ts^/2u`、`TRPA1/MB320C`、`TRPA1/2u`、`2u/MB320C`），圖說只列四個 n（9、7、6、7），**`2u/MB320C` 的樣本數沒有報告**。同一張圖的 C 格列了六個 n（8、6、9 與 6、6、9），對應兩個共用最後一個對照的三元組，所以 A 格依同樣的寫法應該要有六個 n（兩個三元組）或至少五個。

**B 格少了一個基因型。** A 與 C 都有 `2u/MB320C` 這個 GAL4-only 對照，B 只有四根柱子、沒有它。**所以「抑制 PPL1-γ1pedc 增強 P + R 的 24 小時記憶」這條結論（P ＝ 0.029）只對到一個對照。**

**這張圖真正的發現是方向，而不是強度：抑制有效、活化無效。** A 與 B 的 TrpA1 組全部 ns（0.885、0.999、0.999）。如果 PPL1-γ1pedc 的活性單純線性地決定天平倒向哪邊，活化應該把結果往躲避推；**它沒有。** 作者在正文承認「無法排除過度刺激多巴胺神經元的非專一效應」。這一格的解讀因此應該限制在「這條線的張力可以被調低，但不容易被調高」。

**C 格是全篇設計最漂亮的一個陰性對照，而它四個 P 值全是 0.999。** 把同樣 3 小時的操作延後到訓練後 3 小時才做，效果完全消失。**四個 P 值同時等於 0.999 這件事本身值得注意**：Sidak 校正後的 P 值上限就是 1，貼到 0.999 表示組間差異極小。這一格把「前 3 小時」這個時間窗的後界定得很硬。

**D 格的對照命名和同圖其他各格不一樣。** A–C 用 `shi^ts^/2u` 與 `2u/MB320C`，D 用 `MB504B-Gal4`（GAL4-only）與 `UAS-shi^ts^`（UAS-only）。兩種命名指的是同一類對照，但同一張圖內換了寫法，容易被誤讀成不同的品系。

**D 格的實驗組在 CHX 條件下落到零線附近甚至以下**（※ 從圖判讀）。正文的說法是「原本屬於冷休克敏感的那筆記憶，現在變成蛋白質合成依賴的」。**這是本篇最反直覺的一個結果，而它只有一張圖、兩個 P 值（0.032、0.038）支撐，兩個都落在 0.01–0.05。**

### 圖 7：24 小時的記憶痕跡換了位置，與競爭—整合模式

![圖 7](../../assets/ullah2025-fig7.jpg)

<small>圖片出處：Ullah, Hwang, Hsu & Chiang. *Science Advances* 11(33):eadv2441 (2025)，Figure 7。© 2025 The Authors，CC BY-NC 4.0 授權，整張原樣重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12356261/)。</small>

> **原圖說（Figure 7）：** Contradictory training uses different neural pathways for long-term contradictory information storage. (**A** to **C**) Top: Experimental setup and protocol. Bottom: GCaMP7f was expressed in KCαβ using VT49246-GAL4 driver line. The α3 region of KCαβ was recorded in appetitive, aversive, or R + P–trained flies. Increased GCaMP7f signal was found in response to CS+ in appetitive and aversive trained flies, but not in R + P group (n = 10, P = 0.035; n = 7, P = 0.040; n = 10, P = 0.107). (**D** to **F**) VT30604-GAL4 was used to express GCaMP7f in KCα'β', and the β'1 region was recorded in appetitive, aversive, or R + P–trained flies. The GCaMP7f signal showed an increase of CS+ signal in flies with R + P and aversive conditioning (n = 12, P = 0.995; n = 12, P = 0.016; n = 24, P = 0.035). (**G** to **I**) GCaMP7f was expressed in the KCγ, and γ1pedc region was recorded in flies conditioned with appetitive, aversive, or R + P. Increased GCaMP7f signal was observed in R + P–conditioned flies upon exposure to CS+ (n = 16, P = 0.128; n = 13, P = 0.067; n = 18, P = 0.005). Calcium levels are represented as changes in fluorescence intensity (ΔF/F). (**J**) The current study proposed competition-integration mode: Contradictory training recruits different circuits to process the contradictory memory, which is also training type dependent. All data are presented as mean ± SEM. Statistical comparisons were carried out by two-tailed paired t test. Asterisks indicate statistical significance; *P < 0.05 and **P < 0.01.

**圖說中譯：** 牴觸訓練以不同的神經路徑儲存長期的牴觸訊息。(A–C) 上：實驗裝置與協定。下：以 VT49246-GAL4 驅動品系在 KCαβ 表現 GCaMP7f，於獎賞、嫌惡或 R + P 訓練的果蠅記錄 KCαβ 的 α3 區。獎賞與嫌惡訓練的果蠅對 CS+ 的 GCaMP7f 訊號增加，R + P 組則沒有（n ＝ 10，P ＝ 0.035；n ＝ 7，P ＝ 0.040；n ＝ 10，P ＝ 0.107）。(D–F) 以 VT30604-GAL4 在 KCα′β′ 表現 GCaMP7f，記錄 β′1 區。R + P 與嫌惡制約的果蠅 CS+ 訊號增加（n ＝ 12，P ＝ 0.995；n ＝ 12，P ＝ 0.016；n ＝ 24，P ＝ 0.035）。(G–I) 在 KCγ 表現 GCaMP7f，記錄 γ1pedc 區。R + P 制約的果蠅在接觸 CS+ 時 GCaMP7f 訊號增加（n ＝ 16，P ＝ 0.128；n ＝ 13，P ＝ 0.067；n ＝ 18，P ＝ 0.005）。鈣濃度以螢光強度變化（ΔF/F）表示。(J) 本研究提出的競爭—整合模式：牴觸訓練召集不同的迴路來處理牴觸記憶，而且取決於訓練類型。所有資料為平均值 ± SEM。統計以雙尾配對 t 檢定。星號表示統計顯著性；*P < 0.05、**P < 0.01。

**解讀：** **這張圖的九格全部是組內配對 t 檢定，沒有任何跨組比較。** 要支持圖題「牴觸訓練用不同的路徑」，需要檢定的是「R + P 組的 CS+ − CS− 差值是否不同於嫌惡組或獎賞組的差值」，也就是**訓練類型 × 氣味的交互作用**。**本篇一次都沒有做。** 現在的九個檢定只能說「這一格有／沒有差別」，不能說「這一格的差別和那一格不一樣」。**這是全篇最關鍵的一個缺口，因為標題與摘要的主張完全建立在格與格之間的比較上。**

**α3 區在獎賞與嫌惡訓練下的痕跡方向相同，所以它分不出價值的正負。** A 格（獎賞）與 B 格（嫌惡）都是 CS+ > CS−（P ＝ 0.0366 與 0.0405）。既然同一個訊號在好事與壞事之後長得一樣，**C 格的「量不到」就無法區分兩種情況：是兩筆記憶整合成了一筆（寫在別處），還是兩筆記憶根本都沒有寫進 α3**。本篇把它讀成前者，但資料本身不排除後者。**原文沒有討論這一點。**

**C 格的「量不到」其實帶方向。** 圖上 R + P 的 CS− 曲線明顯高於 CS+，CS+ 甚至在給氣味期間掉到基線以下（※ 從圖判讀），配對散點圖裡多數個體是由 CS+ 往 CS− 上升。P ＝ 0.1074 不顯著，**但這不是「沒有反應」，是「有一個反方向、未達顯著的反應」**。同樣的情形出現在 G 格（P ＝ 0.1287）與 H 格（P ＝ 0.0676），兩格也都是 CS− 高於 CS+。**H 格的 0.0676 尤其應該謹慎對待：方向明確、樣本 13 隻、P 值貼著 0.05，把它當成「沒有痕跡」是在接受虛無假設。**

**β′1 區的 R + P 痕跡與嫌惡痕跡在方向與型態上看不出差別。** E 格（嫌惡，P ＝ 0.0160）與 F 格（R + P，P ＝ 0.0357）都是 CS+ > CS−，兩條曲線的形狀也相似。本篇把 F 格當成「新的牴觸痕跡」的證據之一，**但在沒有跨組比較的情況下，F 格同樣可以讀成「嫌惡痕跡還在」**。真正只在 R + P 出現、而嫌惡與獎賞都沒有的，只有 I 格的 γ1pedc（0.0053）；**本篇最硬的那個證據其實是 I 格，而不是 D–F 那一排。**

**九格的縱軸範圍各不相同**（時間序列格由 0–0.3 到 0–2，配對散點格由 0–0.6 到 0–3），**所以格與格之間的振幅完全不可比**。F 格的 n ＝ 24 是其餘各格（7 至 18）的一到三倍，原文沒有說明為什麼這一格收了兩倍的樣本。

**J 格的流程圖與討論節的四點敘述逐格相符**（本頁已核對）。值得注意的是 J 格把「傳統模式」的獎賞制約鞏固畫成「KCγ 與 KCα′β′」，這一格的依據是本篇自己的圖 5E、5F 左半，不是引用文獻。

---

## 相關

- [[t-memory-updating]] — 本篇是這條線上第一篇不靠「推翻既有記憶」來研究記憶改寫的來源
- [[c-memory-consolidation]] — 牴觸記憶的鞏固慢到 24 小時；且本篇讓同一筆記憶在冷休克判準與蛋白質合成判準之間移動
- [[c-arm-asm]] — 冷休克時間序列（3/7/11/15/24 小時）
- [[c-appetitive-memory]]、[[c-performance-index]]、[[c-acquisition-vs-retrieval]]、[[c-memory-engram]]
- [[e-kenyon-cell]] — 三型 KC 的分工在本篇裡隨訓練協定改變
- [[e-ricin-cs]] — 細胞專一的轉譯抑制；本篇與 [[s-wang-2023-forgotten-memory-retrieval]] 兩篇實際使用
- [[e-ppl1-gamma1pedc]]、[[e-mbon-gamma1pedc]]、[[e-mb504b]]、[[e-shibire-ts]]、[[e-dtrpa1]]、[[e-gcamp]]、[[e-c739-gal4]]、[[e-split-gal4]]、[[e-t-maze]]、[[e-mushroom-body]]、[[e-mbon]]、[[e-dopaminergic-neuron]]、[[e-ppl1-alpha3prime]]
- [[numbers]] — 本篇貢獻了牴觸訓練的協定參數、冷休克時間序列、七張主圖共 118 個 P 值的分布，以及九格鈣成像的 n 與 P
- [[syn-contradictions]] — 空缺 3.53（記憶痕跡的「不見了」缺少跨組比較與效力分析）
- 待開頁面：`c-counterconditioning`（反向制約／牴觸訓練這個典範本身，**目前只有本篇使用，等第二篇**）、`c-cold-shock-anaesthesia`（冷休克麻醉；本篇、[[s-felsenberg-2017-re-evaluation]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]] 都用它，**已達門檻，但與 [[c-arm-asm]] 高度重疊，是否另開待定**）、`e-vt49246-gal4`（KCαβ 驅動品系，**本篇與 [[s-wang-2023-forgotten-memory-retrieval]] 兩篇使用，已達開頁門檻**）、`e-vt30604-gal4`（KCα′β′，同上）、`e-r16a06-gal4`（KCγ，同上）、`e-mb011b`（MBON-β′2，本篇與 [[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-gkanias-2022-incentive-circuit]] 的待開清單都列過，**已達門檻**）、`e-mb057b`（MBON-β′1）、`e-mb112c`（MBON-γ1pedc>αβ，本篇與 [[s-aso-2014-mbon-valence]]、[[s-aso-2014-mb-architecture]] 的待開清單列過，**已達門檻**）、`e-mb320c`（PPL1-γ1pedc split-GAL4，本篇與 [[s-gkanias-2022-incentive-circuit]] 的待開清單列過，**已達門檻**）、`e-mb304b`、`e-vt57244-gal4`、`e-mbon-beta-prime-1`、`e-mbon-beta-prime-2`、`e-cycloheximide`、`c-equivalence-testing`（等效性檢驗；本篇又是一個缺它的例子，但庫內仍沒有任何一篇用過）、`c-recency-effect`（近因效應）

## 出處

Habib Ullah, Yu-Luen Hwang, Ming-Chi Hsu, Hsueh-Cheng Chiang. A distinct neural ensemble to integrate contradictory information and form long-term memory in *Drosophila*. *Science Advances* 11(33), eadv2441 (2025). https://doi.org/10.1126/sciadv.adv2441

本篇為開放取用，採 Creative Commons Attribution NonCommercial License 4.0（CC BY-NC）。圖片擷取自原文，依該授權在標明出處、非商業使用的條件下重製，每張皆為整張原圖、未裁切分格。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC12356261/ 免費閱讀。本庫不散布全文 PDF。
