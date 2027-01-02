---
title: "Re-exposure to reward re-evaluates related memories"
citation: "Current Biology 36, 565–575 (2026). doi: 10.1016/j.cub.2025.11.058 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12881916/)"
created: 2026-12-09
updated: 2026-12-09
tags: [source, active, mb-memory-dynamics]
confidence: medium
---
<!-- 本機 PDF：papers/2026-Re-exposure%20to%20reward%20re-evaluates%20related%20memories.pdf -->

# Re-exposure to reward re-evaluates related memories

**再吃一次糖，就把所有跟糖有關的記憶一起打折**

| 項目 | 內容 |
|---|---|
| **出處** | Current Biology 36, 565–575 (2026). doi: 10.1016/j.cub.2025.11.058 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12881916/) |
| 日期 | 收稿 2025-03-21、修訂 2025-07-27、接受 2025-11-21、**線上先行 2025-12-19**、刊期 2026-02-02 |
| 通訊作者 | Johannes Felsenberg（費爾森貝格），johannes.felsenberg@fmi.ch；同時是 lead contact |
| 作者 | 共 6 人：Carolin Warnecke、Johanna A. Schweizer、Benedetta Zattera、Dennis Goldschmidt、Kerstin Leptien、**Johannes Felsenberg**。**PDF 上沒有「共同貢獻」註腳**（已 `grep` 過 equally／co-first／these authors，零命中），所以本頁不指定共同第一作者。與本庫有關的人：**Johannes Felsenberg** 是庫內 [[s-felsenberg-2017-re-evaluation]] 與 [[s-felsenberg-2018-memory-extinction]] 的第一作者，本篇是他自己實驗室的後續 |
| 機構 | 兩處：瑞士巴塞爾 Friedrich Miescher Institute for Biomedical Research（Fabrikstrasse 24, 4056 Basel）；巴塞爾大學（Petersplatz 1, 4001 Basel） |
| 資料庫 | **沒有。** 「Data and code availability」逐字寫：本研究未產生大規模資料集，所有支持本研究結論的資料「available from the lead contact upon reasonable request」；未產生新的自訂程式碼，分析腳本同樣只能向 lead contact 索取。**所以本頁沒有任何一個數字可以從公開封包回填** |
| 補充資料 | Figure S1、S2、S3、S4。**本庫已全部取得**（Europe PMC 的 `supplementaryFiles` 端點，`mmc1.pdf` 共 6 頁），抽出的文字與渲染圖放在 `.cache/warnecke2026/supp/` |
| 編輯／審查 | *Current Biology* 不公開審查人與處理編輯，無可列項目 |

> 與本庫有關的人：**Johannes Felsenberg**。庫內 [[t-memory-updating]] 這條線的兩塊基石（糖獎賞記憶的消退與再鞏固、電擊記憶的消退）都是他的論文，本篇由同一間實驗室做出、用同一套 T 迷宮與同一條 `R58E02-GAL4` 品系，**所以本篇與那兩篇之間的差異不能用「不同實驗室、不同手法」解釋掉**。
>
> **本篇為 CC BY 4.0 開放取用**（PDF 第 565 頁頁尾逐字：This is an open access article under the CC BY license (http://creativecommons.org/licenses/by/4.0/)）。圖片與 PDF 可自由使用與散布，本頁仍逐圖標明出處與授權。本庫依規定只給全文連結、不把 PDF 放進 repo。
>
> **本篇是庫內第一篇以真實的無條件刺激（糖）本身、完全不給受訓氣味，就改變了既有記憶的來源。** 庫內先前的改寫實驗——消退、再鞏固、二階制約、反轉訓練——都要讓果蠅再聞到某一種氣味。
>
> **但「不給氣味就改變既有記憶」本身不是本篇首創，這一點 2026-12-09 的驗收輪更正過一次。** [[s-aso-2016-dan-cell-type-rules]] 的「未配對 DAN 活化」（不給氣味、只用光叫醒多巴胺神經元）同樣削弱了已有記憶（該頁圖 D 第二階段，躲避由約 −0.5 回到約 −0.2）；[[s-yan-2026-pam-dpm-sleep-ltm]] 在測驗前 1 小時活化 PAM-α1 也讓分數下降。**差別在那兩篇給的是 US 的替代訊號（人工活化神經元），本篇給的是糖本身。** 原本的佐證句寫成「庫內先前所有的改寫實驗都要讓果蠅再聞到某一種氣味」，被這兩筆推翻；原本附的 `grep` 只搜了英文詞組 `US re-exposure`／`unpaired US`，而本庫是中文庫——[[s-jiang-2021-heterogeneous-dopamine-model]] 用的是中文「未配對的 US」，英文搜法搜不到（CLAUDE.md「搜對詞」那一條）。
>
> **補充圖 S1–S4 本庫全部取得，這是本庫少數幾次陰性結果可以完整核對的收錄。** 本篇把「哪些迴路不參與」放在補充圖 S2 的九個格子裡，而那九格正是全篇最重要的陰性宣稱所在。

---

## 為什麼重要

**先交代名詞。** 蕈狀體（mushroom body, MB）是果蠅腦中把氣味和好壞經驗連起來的構造。氣味由其中的 Kenyon 細胞（Kenyon cell, KC）代表；KC 經由突觸把訊號交給輸出神經元（MB output neuron, MBON），MBON 推動果蠅靠近或走開；多巴胺神經元（dopaminergic neuron, DAN）傳遞獎賞或懲罰，改變 KC→MBON 突觸的強弱（見 [[e-mushroom-body]]、[[c-kc-mbon-plasticity]]）。古典制約的兩個標準縮寫：**CS**（conditioned stimulus，條件刺激）在本篇是氣味，**US**（unconditioned stimulus，非條件刺激）在本篇是蔗糖。訓練時與糖配對的氣味叫 CS+，同一次訓練也聞過但沒配糖的叫 CS−。**PAM** 是前腦前內側群的一大群 DAN，多半傳遞獎賞（見 [[e-pam-cluster]]）。

**本篇在本庫的位置：它換掉了改寫記憶的鑰匙。** 庫內 [[t-memory-updating]] 整理的所有改寫實驗——[[s-felsenberg-2017-re-evaluation]] 的消退與再鞏固、[[s-felsenberg-2018-memory-extinction]] 的電擊記憶消退、[[s-yamada-2023-second-order-conditioning]] 的「說好的糖沒來」、[[s-huang-2024-dopamine-memory-dynamics]] 的消退時機——**都靠再讓果蠅聞到某一種氣味**。差別只在聞哪一種、聞幾次、什麼時候聞。本篇把氣味整個拿掉：訓練後 3 小時，只把果蠅放進鋪了乾蔗糖的瓶子裡 5 分鐘，不給任何氣味。3 小時後測驗，學到的趨近就不見了。**而且不是只有一筆記憶受影響**——先後用兩組不同氣味訓練兩次，再給一次糖，兩筆記憶同時掉下來（圖 1G、1H）。

**它為什麼不是「果蠅吃飽了所以不想找糖」。** 這是讀本篇時第一個會冒出來的質疑，作者用兩個對照擋掉：換成一般果蠅食物，記憶不掉（圖 1E）；換成有甜味但果蠅代謝不了的阿拉伯糖（arabinose），記憶也不掉（圖 1F）。**但這兩個對照合起來只證明「不是任何能吃的東西都行」，沒有證明「必須是受訓時用的那一種糖」**——本篇從頭到尾沒有試過第三種有熱量的糖（已 `grep` 過 fructose、glucose、sorbitol、trehalose，正文與補充資料零命中）。這一點寫在「問題與限制」第 1 條。

**留給庫內後續最大的開口是一個陰性結果。** 作者在糖再暴露的那 30 分鐘裡逐一阻斷九群神經元——KC、非 PAM 的 DAN、章魚胺神經元、側角輸出神經元、血清素神經元、DPM、甜味味覺神經元、多數膽鹼性神經元、膠細胞——**沒有一群擋得住記憶被打折**（補充圖 S2K–S2S；**嚴格說是八群——甜味味覺神經元那一格的 *p* ＝ 0.091，見問題與限制第 4 條**）。再加上 PAM 本身的阻斷也擋不住（圖 2G），作者在討論裡只能寫：這條路大概走在蕈狀體之外。**庫內目前沒有任何一頁能接手這個開口**，因為庫內所有的記憶改寫機制都落在蕈狀體裡。

---

## 論文摘要（原文與中譯）

> To adapt behavior in changing environments, animals must continuously re-evaluate previously learned associations. This flexibility of memory systems has been identified as a promising strategy to target maladaptive memories. Here, we show that re-exposure to an unconditioned stimulus (US) alone, a sugar reward, can re-evaluate appetitive memories in *Drosophila melanogaster*. Using olfactory conditioning, we demonstrate that unpaired US exposure after memory formation reduces conditioned responses to multiple odor-reward associations. This reduction is specific to the re-exposure of the trained US and does not result from an altered motivational state or generalized behavioral suppression. Importantly, this US-induced memory devaluation engages mechanisms distinct from dopamine-driven modulation of memory accessibility, indicating a separate process of memory re-evaluation. Moreover, we find that sugar re-exposure diminishes both short- and long-term memory phases and can act on consolidated memories, suggesting broad temporal applicability. Notably, this devaluation does not change the reward-memory trace in specific mushroom body output neurons, implying that the underlying memory trace remains intact despite behavioral suppression. Our findings reveal a mechanism by which reward re-experience pervasively devalues associated memories, offering a potential approach to target multiple memories without requiring re-exposure to individual cues. This work provides insight into how experience can broadly reshape memory networks and may inform future approaches for persistent memory modification.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 為了在變動的環境中調整行為，動物必須持續重新評估先前學到的關聯。記憶系統的這種彈性已被認為是處理適應不良記憶的一條有希望的途徑。本研究顯示，單獨再次接觸非條件刺激（US）——此處為糖獎賞——就能在黑腹果蠅身上重新評估食慾記憶。我們以嗅覺制約證明，記憶形成之後給予未配對的 US，會減弱對多筆氣味—獎賞關聯的條件反應。這種減弱專一於再次接觸受訓時所用的 US，而非源自動機狀態的改變或一般性的行為壓抑。重要的是，這種由 US 引起的記憶貶值所動用的機制，與多巴胺驅動的記憶可取得性調節不同，顯示它是一個獨立的記憶再評估過程。此外，我們發現糖的再接觸同時減弱短期與長期記憶階段，而且可以作用在已鞏固的記憶上，顯示它在時間上的適用範圍很廣。值得注意的是，這種貶值並未改變特定蕈狀體輸出神經元中的獎賞記憶痕跡，意味著即使行為受到壓抑，底層的記憶痕跡仍然完整。我們的發現揭示了一個機制：獎賞的再經驗會廣泛地貶低相關聯的記憶，提供一條不必逐一再現各個線索就能處理多筆記憶的可能途徑。本研究提供了經驗如何廣泛重塑記憶網路的見解，也可能對未來持久修改記憶的方法有所啟發。

---

## 科普文

想像你手機裡存著三家餐廳的訂位紀錄，三家都是因為同一位朋友推薦才去的。某一天你跟那位朋友單獨吃了一頓飯——沒有提到任何一家餐廳，只是見了面。回家之後你發現，三家餐廳在你心裡的分數同時掉了一截。**這件怪事，在果蠅身上是真的。**

### 難題：要改掉一筆記憶，一直都得先把它叫出來

動物學會「這個氣味代表糖」之後，這筆記憶不是刻死的。只要環境變了，牠得有辦法改。過去幾十年找到的改法有兩種，但兩種都有同一個前提：**得先讓動物再碰到那個線索**。讓牠再聞一次那個氣味卻不給糖，牠會慢慢不再相信那個氣味，這叫**消退**（extinction）。或者只讓牠短暫碰一下，記憶會被翻出來、重新存一次，這段期間它是脆弱的，這叫**再鞏固**（reconsolidation）。

問題是，真實的記憶很少只掛在一個線索上。一個讓人成癮的經驗，可能同時連著一首歌、一條街、一個人。**要一筆一筆改，就得一個一個線索重現**，而且常常改完一陣子又彈回來。**所以人們一直在問：有沒有一把鑰匙，可以一次開全部的鎖？**

### 解法：把鑰匙換成「結果」本身

本篇的做法是把線索整個拿掉，只給**結果**——也就是糖。

實驗長這樣。果蠅先在一支叫 T 迷宮的管子裡受訓：先聞一種不配糖的氣味 2 分鐘，再聞另一種配著乾蔗糖的氣味 2 分鐘。訓練完 3 小時，把一半的果蠅放進鋪了乾蔗糖的住家瓶裡 5 分鐘，另一半放進只有濾紙的同款瓶子。再過 3 小時考試：讓牠們在兩種氣味之間選邊。**吃過那 5 分鐘糖的果蠅，不再偏好受訓過的氣味。**

接下來的三個對照決定了這個現象值不值得相信。第一，把糖換成一般果蠅食物，記憶不掉——所以不是「吃飽了就懶得找糖」。第二，把糖換成阿拉伯糖（一種有甜味但果蠅代謝不了的糖），記憶也不掉——所以光有甜味不夠。第三，**在訓練之前 3 小時給糖，記憶完全不受影響**——所以關鍵不是「碰過糖」，而是「學會之後又碰到糖」。

**最漂亮的一步是：這把鑰匙開的不只一把鎖。** 作者用兩組不同的氣味訓練果蠅兩次，讓牠身上同時存著兩筆糖記憶。然後只給一次糖。**兩筆記憶一起掉。**

### 代價一：找不到它走哪條路

接下來作者花了大半篇幅找迴路，結果幾乎全是陰性的。

果蠅腦中報告「有糖」的是一群叫 PAM 的多巴胺神經元。最自然的猜測是：再吃到糖讓 PAM 又叫了一次，而這次的叫聲沒有配上氣味，於是把記憶洗掉。作者用一個溫度敏感的工具（升溫就讓神經元送不出訊號）在吃糖的那 30 分鐘裡關掉 PAM——**記憶照樣掉。** 他們又接連關掉 Kenyon 細胞、其他幾群多巴胺神經元、章魚胺神經元、血清素神經元、一對叫 DPM 的神經元、側角的輸出神經元、偵測甜味的味覺神經元、大部分用乙醯膽鹼的神經元、膠細胞，一共九群，**沒有一群擋得住**（**嚴格說是八群**：偵測甜味那一格的 *p* ＝ 0.091，沒有達到作者自己的標準，見下文「專業文」的問題 4）。（2026-12-09 驗收輪更正：本句原本只列了八項，漏掉 DPM。）作者在討論裡只好寫：這條路可能走在蕈狀體之外。

**但同一組實驗裡掉出了一個意外的陽性結果**，而它可能比主線更重要：**只關掉 PAM、不給糖**，記憶反而比正常果蠅**更強**（指數由約 0.26 升到約 0.46）。換句話說，PAM 平常持續送出的訊號，似乎一直在壓著這筆記憶，讓它表現不出全部實力。

### 代價二：記憶其實沒有不見

作者打開果蠅的腦，看兩型輸出神經元（MBON-β′2mp 與 MBON-γ5β′2a）對兩種氣味的反應。受過訓練的果蠅，這兩型細胞對 CS+ 的反應比對 CS− 小——這就是糖記憶留下的痕跡。**吃過糖、行為上已經測不到記憶的那批果蠅，這個痕跡還在。**

所以「記憶被打折」不等於「記憶被刪掉」。**被壓住的是表現，不是內容。** 這一點和庫內 [[s-wang-2023-forgotten-memory-retrieval]]「行為上消失、腦裡還在」的結論方向一致。

### 代價三：換個地方做就沒用了

最後一組實驗最像人的經驗。同樣是訓練後 3 小時給糖，**放在住家瓶裡給，記憶掉；放在 T 迷宮（也就是受訓的那個裝置）裡給，記憶不掉。** 而且如果在給糖的同時讓果蠅聞一種全新的氣味——也就是讓牠當場學一筆新的——原來那筆記憶也保住了。

**這兩句的「不掉」與「保住」都要打折扣，而折扣在論文自己的圖上。** T 迷宮那一組，論文沒有把它與控制組直接比（圖上沒有畫那條線），所以「不掉」的意思是「沒有顯著低於控制」，不是「和控制一樣」；新氣味那一組，圖上直接印著 *p* ＝ 0.067，沒有達到作者自己的標準。（2026-12-09 驗收輪補：本段原本把兩個未達標的比較寫成定論。）

**所以這把鑰匙有條件：果蠅要在「不該出現糖的地方」吃到糖，記憶才會被改。** 作者引用預測誤差（prediction error）的說法：在訓練裝置裡出現糖，本來就在預期之內，所以沒有誤差，也就沒有改寫。

### 最後一段：最容易被誤讀的一點

**本篇沒有證明「必須是訓練時用的那一種糖」。** 摘要寫的是「專一於再次接觸受訓時所用的 US」，但實際做過的對照只有兩個：一般食物（味道不同）與阿拉伯糖（沒有熱量）。**從頭到尾沒有試過另一種有熱量的糖。** 所以目前這些資料同樣支持一個更弱的說法——「要有熱量的甜味才行」——而這兩種說法的差別很大：前者意味著記憶被某個具體的經驗標籤索引起來，後者只意味著某種營養訊號會全面壓低食慾記憶。

---

## 專業文

### 一、概述

**主要問題：單獨再給一次 US（不給任何 CS），能不能改變已經形成的食慾嗅覺記憶？如果能，它走的是不是已知的那幾條改寫路徑？**

**重要性：** 這是把「改寫記憶」從逐一線索的操作，換成一次性、跨多筆記憶的操作。臨床動機在引言第一段寫得很明白（引 Kindt 2014、Milton & Everitt 2012、Lee et al. 2017）：針對適應不良記憶的現有方案都要重現特定線索，而且效果常不持久。

**發表當時的領域現狀（2025–2026）。** 消退與再鞏固的行為學框架已經成熟（Bouton, Maren & McNally 2021 的生理學綜述；Pedreira & Maldonado 2003 以提醒時長區分再鞏固與消退）。US 單獨再暴露這條路在哺乳類已有先例但結論分歧：Debiec et al. 2013 與 Liu et al. 2014 報告 US 再暴露只誘發再鞏固、本身不改變記憶，還要再加藥物或行為干擾才有效；Teng et al. 2023 則用 US 啟動的記憶更新處理恐懼記憶。果蠅這一側，獎賞由 PAM 群 DAN 編碼（Liu et al. 2012、Burke et al. 2012，庫內有 [[s-burke-2012-octopamine-dopamine-reward]]），而 PAM 的不同次群分別支撐短期與長期記憶（Yamagata et al. 2015、Huetteroth et al. 2015、Ichinose et al. 2015，庫內有 [[s-ichinose-2015-reward-recurrent-circuit]]）。DAN 除了寫入記憶之外也被指為更新與遺忘的執行者（本篇引為文獻 31、38、41–44 ＝ Berry 2012、Aso & Rubin 2016、Berry 2015、Felsenberg 2017、Felsenberg 2018、Yamazaki 2023；**2026-12-09 驗收輪更正：本句原寫「Berry et al. 2012、2018 一系」，而該文獻表裡沒有 Berry 2018**）。**本篇要做的，就是把「US 再暴露造成的貶值」與「DAN 驅動的遺忘」在同一套行為裡分開。**

### 二、方法

```mermaid
flowchart TD
  A["野生型用 Canton S；基因操作用 GAL4／LexA 雄蠅 × UAS／lexAOP 處女蠅<br/>混性別、羽化後 2–8 天<br/>飼養 22 或 25 °C、60% 濕度、12:12 光暗"] --> B
  B["飢餓 16–20 h<br/>80–100 隻／25 ml 住家瓶<br/>3 ml 1% 洋菜當水源 ＋ 15×30 mm 濾紙"] --> C
  C["差別式食慾制約（T 迷宮，23 °C、60% 濕度）<br/>CS− 2 min（無糖）→ 淨空氣 30 s → CS+ 2 min ＋ 乾蔗糖<br/>氣味 MCH／OCT／EB／IPA，礦物油稀釋約 10⁻³"] --> D
  D["再暴露：訓練後 3 h（或 24 h、30 min、1 h）<br/>5 min（另測 2 min 與 10 min）<br/>25 ml 瓶或 T 迷宮管，鋪滿乾蔗糖的濾紙<br/>對照組同款容器、只有濾紙，兩組同時跑、順序交替"] --> E
  E["測驗：T 迷宮二選一，暗中 2 min<br/>PI ＝（選 CS+ 隻數 − 選 CS− 隻數）／總隻數<br/>**一個 n ＝ 氣味身分互換的兩組果蠅**"] --> F
  F["統計：Shapiro-Wilk 檢常態<br/>兩組常態→unpaired t；非常態→Mann-Whitney<br/>多組→單因子 ANOVA＋Tukey；非常態→Kruskal-Wallis<br/>單組對 0→one-sample t；α ＝ 0.05"]
```

**神經操作的三套工具。** 熱活化用 `UAS-dTRPA1`（見 [[e-dtrpa1]]），阻斷輸出用溫度敏感的 `UAS-shi^ts^`（見 [[e-shibire-ts]]），兩者都把溫度升到 **32 °C**；`shi^ts^` 的實驗另外在該階段開始前 **30 分鐘**就先升溫。光遺傳用 `UAS-CsChrimson`（見 [[e-cschrimson]]），**634 nm、500 Hz、20 mW/cm²**，實驗前 3 天餵 **125 mM** 全反式視黃醛並養在暗處。**這裡有一個方法節與圖面對不上的地方：方法寫熱操作一律用 32 °C，圖 2A–2I 與補充圖 S2 的所有溫度示意圖都標 30 °C**（⚠️ 論文自身不一致，見「問題與限制」第 9 條）。

**驅動品系（詳見下方表 1）。** `R58E02-GAL4`（涵蓋多數獎賞 PAM，見 [[e-r58e02]]）、`R48B04-GAL4`（短期記憶 PAM，見 [[e-r48b04-gal4]]）、`R15A04-GAL4`（長期記憶 PAM，見 [[e-r15a04-gal4]]）、`VT1211-GAL4`（MBON-β′2mp 與 MBON-γ5β′2a，見 [[e-vt1211]]）、`R13F02-GAL4`（KC，見 [[e-r13f02]]）、`TH-GAL4`（PPL1／PPL2／PAL／PPM1–3 的 DAN，見 [[e-th-gal4]]）、`Tdc2-GAL4`（章魚胺神經元，見 [[e-tdc2-gal4]]）、`LH989-GAL4`／`SS04956`（PD2a1/b1 側角輸出神經元，見 [[e-lateral-horn]]）、`Trh-GAL4`（血清素）、`5015-GAL4`（DPM，見 [[e-dpm-neuron]]）、`Gr64f-GAL4`（甜味味覺受體神經元）、`ChAT-GAL4`（多數膽鹼性神經元）、`repo-GAL4`（膠細胞）。對照是 `empty-GAL4`（BDSC_68384）與 `empty split-GAL4`（BDSC_79603）。

**藥理。** 以 **L-NNA**（Nω-nitro-L-arginine）抑制一氧化氮合成酵素（NOS），兩種給法：含 **100 mM** L-NNA 的食物，或以自來水配的飽和溶液浸濕濾紙。**論文沒有寫兩種給法各用在哪一張圖，也沒有寫餵食時長以外的劑量換算（？待查）。**

**鈣成像（兩套，用的感測器與對象不同，不可互比）。**

- **第一套（圖 3）：MBON。** `VT1211-GAL4` 驅動 `UAS-jGCaMP7s`。3–8 日齡、雌雄皆用，冰上麻醉 10 秒後固定在 3D 列印平台，口器固定，在緩衝液中開頭殼、移除氣管與膜。Thorlabs Bergamo II 雙光子，**920 nm** 激發，物鏡下功率 10–25 mW，影像 **750×400 像素（約 300×300 µm）、60 Hz**，Stytra 控制刺激與同步。氣流 **0.9 L/min** 直吹觸角。每次記錄先給兩次 **5 秒空氣噴**（間隔 30 秒），再交替呈現 CS−／CS+ 各兩次，每次 5 秒、間隔 30 秒。**每隻果蠅只隨機取一側半腦。**
- **第二套（補充圖 S2J）：PAM 末梢。** `R58E02` 驅動 `UAS-RSET-jGCaMP8f`，量水平葉末端。訓練或假訓練後 **2.5–3.5 小時**固定；口器以低熔點石蠟固定在未伸出的位置、確保唇瓣能張開，前腳固定以確保只有口器碰到糖。以食用色素靛藍胭脂紅染色的 **2 M 蔗糖**由自動餵食器送出，先記錄 30 秒再把口器浸入糖液 60 秒。**只有腹部變藍（證明真的吃進去）的果蠅納入分析。**

**鈣訊號的正規化（決定圖 3D 怎麼讀，見該圖解讀）。** 基線 F₀ 取每次氣味前 5 秒的平均。對每隻果蠅 *i* 的每種氣味，先減掉同一隻對空氣噴的峰值，再**減去並除以假訓練組該種氣味的平均**：

```
[Peak(CS±)ᵢ − Peak(Puff)ᵢ − ⟨Peak(CS±)⟩_mock] / ⟨Peak(CS±)⟩_mock
其中 ⟨Peak(CS±)⟩_mock = (1/N_mock) Σⱼ [Peak(CS±)ⱼ − Peak(Puff)ⱼ]
```

**免疫組織化學。** 4% 甲醛固定 30 分鐘；5% 羊血清／PBS-T（0.3% Triton X）4 °C 隔夜阻斷；一抗 chicken anti-GFP（Abcam ab13970，1:2000）與 mouse anti-Bruchpilot（DSHB nc82，1:50）室溫至少 5 小時；二抗 1:300、4 °C 隔夜；Vectashield 封片；Zeiss Axio Imager M2 ＋ Yokogawa CSU W1 轉盤共軛焦（針孔 50 µm）、**20× 空氣物鏡**；Fiji 分析。

### 三、結果

#### 3.1 糖再暴露削弱 6 小時與 27 小時的食慾記憶，而且對已鞏固的記憶也有效（圖 1A–1C）

一次訓練後 3 小時給 5 分鐘乾蔗糖，6 小時測驗的 PI 由約 **0.26** 掉到約 **−0.05**（圖 1A，n ≥ 10，`*`；※ 從圖判讀，下同，誤差約 ±0.02）。27 小時測驗同樣受影響：3 小時給糖由約 0.34 掉到約 0.13，**24 小時才給糖**（此時記憶已鞏固）也掉到約 0.18（圖 1B，n ≥ 10，兩組各對控制組顯著）。再暴露時長不是關鍵：2 分鐘與 10 分鐘都造成顯著的貶值（補充圖 S1A，n ≥ 9，控制約 0.155、兩組各約 0.0 與 0.01）。**嚴格說這不是與 5 分鐘的直接比較**——S1A 只有「控制／2 分鐘／10 分鐘」三根柱，與 5 分鐘的對照是跨圖看圖 1A 得到的，論文正文也是這樣寫的。

**方向性的關鍵對照在圖 1C：訓練前 3 小時給糖完全無效。** 控制約 0.18、訓練前給糖約 0.13（彼此無顯著）、訓練後給糖約 0.04（對前兩者皆顯著，n ≥ 25）。**所以起作用的不是「碰過糖」這件事本身，而是「記憶存在之後又碰到糖」。**

#### 3.2 掉下來的是對 CS+ 的趨近，不是對 CS− 的偏好（圖 1D、補充圖 S1B）

二選一的 PI 下降有兩種可能來源。作者把測驗改成「CS+ 對一個全新氣味」與「CS− 對一個全新氣味」兩個分開的測驗。前者：控制約 **0.49**、糖組約 **0.19**（圖 1D，n ≥ 12，`*`）。後者：兩組都在 0 附近、彼此無差異（補充圖 S1B，n ≥ 10）。**結論是對 CS+ 的趨近變弱，而不是對 CS− 變得更喜歡。**

#### 3.3 專一性：一般食物與阿拉伯糖都不行（圖 1E、1F）

把再暴露的東西換成標準果蠅食物：控制約 0.33、蔗糖組約 0.11、食物組約 0.28，食物組與蔗糖組顯著不同、與控制組無差異（圖 1E，n ≥ 11）。換成甜而無熱量的阿拉伯糖：控制約 0.16、蔗糖組約 **−0.09**、阿拉伯糖組約 0.19（圖 1F，n ≥ 12）。另外在短期記憶的時程上重做一次（訓練後 30 分鐘再暴露、1 小時測驗）：控制約 0.325、蔗糖組約 **0.035**、阿拉伯糖組約 0.28（補充圖 S2H，n ≥ 8，兩條 `*`；**2026-12-09 驗收輪放大重量：蔗糖那一根原寫 −0.03，是把誤差棒下緣當成柱頂**，柱頂在 0 以上）。

**作者由此推出「專一於受訓的 US」。本庫認為這一步超出資料**，理由見「問題與限制」第 1 條。

#### 3.4 一次糖同時打折兩筆記憶（圖 1G、1H）

以兩組不同氣味（CS−1/CS+1 與 CS−2/CS+2）在 0 小時與 3 小時各訓練一次，6 小時給糖，9 小時分別測第一筆與第二筆記憶。第一筆：控制約 0.285、只訓練第一次＋給糖約 0.085、兩次都訓練＋給糖約 0.015（圖 1G，n ≥ 10）。第二筆：控制約 0.245、只訓練第二次＋給糖約 0.05、兩次都訓練＋給糖約 0.03（圖 1H，n ≥ 10）。**兩筆都掉，而且掉到接近 0。**

#### 3.5 人工活化 PAM 也能削弱記憶，但次群的分工與糖不同（圖 2A–2F）

訓練後 3 小時以 dTrpA1 活化 `R58E02` 標記的 PAM 30 分鐘：6 小時 PI 由約 0.16 掉到約 0.04（圖 2A，n ≥ 12）。改在訓練後 **15 分鐘**活化：1 小時的短期記憶由約 0.33 掉到約 −0.01，27 小時的長期記憶由約 0.39 掉到約 0.08；**24 小時才活化**，27 小時記憶也由約 0.21 掉到約 0.05（圖 2C，n ≥ 9）。溫度與基因型的對照都乾淨：四種基因型的學習表現無差異（補充圖 S2C，n ≥ 8）、`empty-GAL4` 在三種升溫時程下皆無效（補充圖 S2D，n ≥ 8）、野生型升溫無效（補充圖 S2E、S2F，n ≥ 8）。

**次群分工。** 活化短期記憶 PAM（`R48B04`）15 分鐘後：1 小時記憶由約 0.17 掉到約 0.045（`*`），**27 小時記憶完全不受影響**（早活化約 0.355 → 0.375；晚活化約 0.215 → 0.18，皆不顯著；圖 2D，n ≥ 9）。活化長期記憶 PAM（`R15A04`）：**1 小時與 27 小時都掉**（約 0.33 → 0.045；早活化約 0.12 → −0.015；晚活化約 0.31 → 0.08；圖 2E，n ≥ 10）。

**但在 3 小時這個時間點，兩個次群都無效**（圖 2F，n ≥ 16；`R15A04` 約 0.19 → 0.115、`R48B04` 約 0.19 → 0.16，皆不顯著），而整群 PAM 在同一時間點有效（圖 2A）。作者給了兩個解釋並列、沒有選邊：3 小時時兩套平行記憶並存，壞掉一套由另一套補上；或者這個時段需要第三群尚未被標到的 PAM。

#### 3.6 糖造成的貶值不需要 PAM 輸出，而人工活化造成的削弱需要（圖 2G、2H）

在糖再暴露的 30 分鐘裡以 `shi^ts^` 阻斷 `R58E02` 的輸出，**貶值照常發生**：阻斷組無糖約 0.455、有糖約 0.095，兩者顯著不同（圖 2G，n ≥ 12）。四根柱共標出五條顯著線（控制無糖 ≈ 0.26 對控制有糖 ≈ 0.045、控制無糖對阻斷無糖、控制無糖對阻斷有糖、控制有糖對阻斷無糖、阻斷無糖對阻斷有糖），**唯一沒有被畫線的配對是兩組「有糖」之間**——依該篇只畫顯著線的慣例，這表示阻斷 PAM 沒有改變糖的效果（※ 推論，依據是同圖其餘五條線都標了顯著；論文沒有把這一對列出來）。**遺傳對照在容許溫度下的記憶與對照相當**（補充圖 S2i，n ≥ 10，約 0.31 對約 0.375，不顯著）。⚠️ **這一格沒有阻斷**：圖上只有 23 °C 一條虛線、沒有升溫段，兩組都不曾被關掉；圖說逐字寫的也是「show similar memory performance after sucrose training compared to genetic controls」。**而正文第 426–427 行把它與圖 2G 並列，當成「不給糖只阻斷 PAM 會讓記憶上升」的證據**（見問題與限制第 17 條）。（2026-12-09 驗收輪更正：本句原寫「阻斷本身不影響學習」，是誤讀。）

**同一張圖裡的意外陽性：只阻斷 PAM、不給糖，記憶由約 0.26 升到約 0.455。** 作者的解讀是 PAM 持續的囊泡釋放平常在限制獎賞記憶的持久度或可取得性，並類比到嫌惡記憶的多巴胺驅動主動遺忘（引文獻 31 ＝ Berry et al. 2012）。**這一筆對庫內 [[c-active-forgetting]] 的影響最大，見該頁。**

**反方向的對照（圖 2H）用的不是糖記憶。** 共表現 CsChrimson 與 `shi^ts^` 的果蠅「無法從糖學習」（正文寫 data not shown），所以作者改用**人工訓練**：以光活化 PAM 代替糖，形成 6 小時記憶。3 小時再活化 30 分鐘會削弱它（約 0.22 → 0.025）；**同時阻斷囊泡釋放就擋住了這個削弱**（約 0.26，n ≥ 6）。另外，`R58E02` 驅動 GCaMP8f 量 PAM 末梢對糖的反應，受訓與假訓練果蠅沒有差別（補充圖 S2J，mock n = 12、trained n = 13）。

**所以「兩個過程機制不同」這個主張的證據，是一個跨記憶種類的對照：糖記憶的貶值不需要 PAM 囊泡釋放（圖 2G），人工記憶的削弱需要（圖 2H）。** 作者自己在正文裡寫明了這個限制（"although we were only able to investigate artificial memory"）。

#### 3.7 一氧化氮：訓練期需要，再暴露期不需要（圖 2I、補充圖 S2T）

訓練前 3 小時餵 L-NNA 抑制 NOS，6 小時記憶由約 0.19 升到約 0.30（補充圖 S2T，n ≥ 8，`*`）。訓練之後才餵則無效，且擋不住糖的貶值：控制約 0.335、糖約 0.105、L-NNA 約 0.345、L-NNA＋糖約 0.085（圖 2I，n ≥ 8）。四條顯著線為控制對糖、糖對 L-NNA、L-NNA 對 L-NNA＋糖、控制對 L-NNA＋糖；**控制與 L-NNA 之間、兩組有糖之間都不顯著**。

**與庫內的接點：** [[s-aso-2019-nitric-oxide-cotransmitter]] 在**嫌惡**記憶上報告壓低 NOS 之後 3 與 6 小時記憶變強。本篇在**食慾**記憶上得到同方向的結果，是庫內第一筆把這個現象推到食慾側的證據。

#### 3.8 九群神經元全部阻斷不住（補充圖 S2K–S2S）

在糖再暴露的 30 分鐘裡以 `shi^ts^` 逐一阻斷：KC（`R13F02`，n ≥ 15）、非 PAM 的 DAN（`TH-GAL4`，n ≥ 10）、章魚胺神經元（`Tdc2`，n ≥ 12）、PD2a1/b1 側角輸出神經元（`LH989`，n ≥ 11）、血清素神經元（`Trh`，n ≥ 11）、DPM（`5015`，n ≥ 12）、甜味味覺受體神經元（`Gr64f`，n ≥ 7）、多數膽鹼性神經元（`ChAT`，n ≥ 14）、膠細胞（`repo`，n ≥ 10）。**九格裡有八格的「阻斷＋糖」顯著低於「阻斷＋無糖」，也就是貶值照常發生。**

**兩件圖說沒有寫、但圖上看得到的事：**

1. **第九格（`Gr64f`）其實不顯著，圖上標 *p* ＝ 0.091。** 阻斷組由約 0.17 掉到約 0.005，沒有達到該篇自己的 α ＝ 0.05。所以「九群全部阻斷不住」這句話，嚴格說只成立八群。
2. **阻斷 KC 本身就讓記憶掉了大半。** 補充圖 S2K 的四根柱是 0.345（控制無糖）、0.04（控制有糖）、0.135（阻斷 KC 無糖）、0.01（阻斷 KC 有糖），而**第一根與第三根之間標了顯著**。也就是說，只在 3 小時阻斷 KC 輸出 30 分鐘，6 小時記憶就由 0.345 掉到 0.135。在這個已經被壓低的基線上再測糖的效果，解釋力比其他八格弱。**論文正文與圖說都沒有提到這一點。**

#### 3.9 記憶痕跡沒有被抹掉（圖 3）

以 `VT1211-GAL4` 驅動 jGCaMP7s，量 MBON-β′2mp 與 MBON-γ5β′2a 在訓練後 2 小時對兩種氣味的反應。三組：假訓練無糖、受訓無糖、受訓有糖（1 小時時給糖）。同一批果蠅分流出去做行為測驗，確認貶值發生（約 0.13 → 0.025，圖 3B，n ≥ 18，`*`）。

成像結果：**假訓練組 CS+ 與 CS− 無差異；受訓組 CS+ 顯著低於 CS−；受訓＋給糖組 CS+ 仍然顯著低於 CS−**（圖 3D，n ≥ 9）。給糖那一組的整體反應明顯上移（兩種氣味都變大），但 CS+／CS− 的差別還在。作者據此認為 US 貶值不抹掉原始痕跡，而是透過其他機制造成行為上的壓抑。另外，在較高的氣味濃度（2×10⁻³）下測驗，貶值一樣發生（補充圖 S3B，n ≥ 11）。

**本庫要指出兩件事（詳見圖 3 的解讀）：** 一是圖 3D 畫的是**箱線圖**而圖說寫「mean ± SEM」；二是**圖 3D 畫出來的量與方法節印出的正規化公式對不上**——照那條公式，假訓練組每一種氣味的平均在代數上應該恰為 0，而圖上兩組的箱線都不以 0 為中心、彼此也不相等（見問題與限制第 16 條）。

#### 3.10 貶值受情境與新學習管制（圖 4）

**情境（圖 4A、4B）。** 同樣在訓練後 3 小時給糖：在住家瓶裡給，PI 由約 0.41 掉到約 0.11（`*`）；**在 T 迷宮管裡給，PI 約 0.29，與瓶中給糖組顯著不同**（圖 4A）。圖上**沒有**標出控制組與 T 迷宮組之間的比較，所以「記憶保住了」指的是「沒有顯著低於控制」而非「與控制相等」。**本格的 n 在圖說裡沒有給**（B、C、D 三格都有）。

為了排除「差別來自訓練經驗本身」，作者改在住家瓶裡訓練、再在同款瓶裡給糖：記憶照樣掉（約 0.20 → 0.07，圖 4B，n ≥ 10）。**所以決定貶值的是再暴露當下的情境，不是訓練時待過哪裡。**

**人工活化不受情境管制（圖 4C）。** 在 T 迷宮裡以熱活化 PAM：約 0.14 → 0.00（n ≥ 12，`*`）。同一個地點，糖沒有效果、人工活化有效果——這是「兩個過程不同」的第二條證據。

**新學習擋住貶值（圖 4D）。** 在住家瓶裡給糖的同時配上一個全新氣味（形成 CS+2）：控制約 0.145、只給糖約 0.045（`*`）、給糖＋新氣味約 0.13。**但「給糖」與「給糖＋新氣味」之間圖上標的是 *p* ＝ 0.067，沒有達到顯著**（n ≥ 18）。

### 四、討論

**主張一：單獨再暴露於 US 足以貶低多筆相關的食慾記憶。證據強。** 行為效果在 6 小時與 27 小時、在短期與長期記憶、在未鞏固與已鞏固的記憶上都重複出現，時長 2／5／10 分鐘都有效，且有訓練前給糖的方向性對照。兩筆記憶同時被打折（圖 1G、1H）是全篇最新穎的一筆。

**主張二：這個效果專一於受訓的 US。證據弱。** 只有兩個比較對象（一般食物、阿拉伯糖），沒有第三種有熱量的糖。見「問題與限制」第 1 條。

**主張三：US 貶值與多巴胺驅動的記憶調節是兩個過程。證據中等。** 三條支持：阻斷 PAM 輸出不影響貶值（圖 2G），阻斷囊泡釋放可以擋住人工活化造成的削弱（圖 2H），人工活化不受情境管制而糖受管制（圖 4C 對 4A）。**弱點在第二條的對照不同質**——它比的是人工訓練造成的記憶，不是糖記憶，作者自己寫明了。

**主張四：記憶痕跡在貶值之後仍然完整。證據中等偏弱。** 差別本身很小（作者自己寫 "the observed changes are subtle"，並引同樣用這套方法的前作 Owald et al. 2015 說明），n ≥ 9，而且圖 3D 是兩型 MBON 合在一起量（`VT1211` 同時標到 β′2mp 與 γ5β′2a，見 [[e-vt1211]]），無法分辨兩型各自發生了什麼。另外這是一個「差別還在」的陽性結論，不是「完全沒變」——給糖組兩種氣味的反應整體都上移了，而這個上移沒有被解釋。

**主張五：貶值受情境與新學習管制。證據中等。** 情境那一組（圖 4A、4B）設計乾淨，對照方向互補。新學習那一組（圖 4D）的關鍵比較只有 *p* ＝ 0.067，而作者在正文與首頁的 Highlights／In brief 裡都寫成確定的結論（正文："the pairing of a novel odor (CS+2) with the US left the initial memory intact"；Highlights："Contextual information and new learning constrain memory devaluation"）。**逐字核對過的 SUMMARY 本身沒有提到情境或新學習**（2026-12-09 驗收輪更正，本句原寫「正文與摘要」）。

**主張六：迴路在蕈狀體之外。這是推測，作者也標為 "allows the speculation"。** 它建立在十個陰性結果上（PAM 加上九群），而陰性結果的強度取決於阻斷是否確實生效。**PAM 那一格有陽性對照**（圖 2H：同時阻斷囊泡釋放確實擋住了光活化造成的削弱），**其餘九格一格都沒有**（例如證明同一批果蠅在同樣的升溫下某個已知依賴該群的行為確實壞掉）。而那九格裡還有一格（`Gr64f`）自己的檢定就沒通過（*p* ＝ 0.091）。（2026-12-09 驗收輪更正：本句原寫「本篇沒有任何一格附上陽性對照」，被圖 2H 推翻。）

### 五、問題與限制

1. **「專一於受訓的 US」沒有被真正檢驗。** 兩個陰性對照分別變動了味道（一般食物）與熱量（阿拉伯糖），**沒有一個保留「有熱量的甜」卻換掉身分**。目前的資料同樣相容於一個更弱的說法：「有熱量的甜味會全面壓低食慾記憶」。做法很直接——用蔗糖訓練、用果糖再暴露——本篇沒有做（2026-12-09 驗收輪逐詞重搜：全文 `fructose`、`sorbitol` 零命中，`glucose` 與 `trehalose` 只出現在第 1023 行的成像緩衝液配方裡，**沒有一處是拿第三種有熱量的糖當 US**。本句原附的註記寫成「四個詞全部零命中」，不準確）。
2. **「不是一般性的行為壓抑」沒有直接量過。** 支持它的只有兩個嗅覺二選一測驗（圖 1D、補充圖 S1B）。糖再暴露之後果蠅的自發活動、嗅覺敏感度、對糖本身的趨近，全篇都沒有量（2026-12-09 驗收輪重搜：`locomot`、`naive`、`acuity` 零命中；**`preference` 有一處命中**，是第 105 行描述「對 CS+ 的偏好」的句子與補充圖 S1B 的縱軸，不是行為量測。本條原寫「四個詞零命中」，不準確）。**唯一沾到邊的是補充圖 S3B**：在兩倍氣味濃度下重做測驗，貶值一樣發生——它不是嗅覺閾值測定，但確實部分擋住「果蠅聞不到了」這個替代解釋。
3. **圖 4D 的關鍵比較不顯著（*p* ＝ 0.067），正文與 Highlights／In brief 卻寫成結論。**（2026-12-09 驗收輪更正：本條原寫「正文與摘要」，而逐字核對過的 SUMMARY 從頭到尾沒有提到情境或新學習；那句話出現在首頁的 Highlights「Contextual information and new learning constrain memory devaluation」與 In brief，以及正文第 540–541 行。） 「新學習可以擋住貶值」這個主張，圖上唯一直接支持它的比較沒有通過作者自己的 α ＝ 0.05。
4. **「九群阻斷不住」實際上是八群。** `Gr64f`（甜味味覺受體神經元）那一格的 *p* ＝ 0.091（補充圖 S2Q）。這一格特別重要，因為甜味輸入正是糖訊號進腦的第一站——**最可能的那一條路，剛好是唯一沒通過的那一格。**
5. **阻斷 KC 本身就讓 6 小時記憶掉了六成（補充圖 S2K，0.345 → 0.135，顯著），論文沒有提。** 這使得「阻斷 KC 不影響貶值」這個陰性結果的解釋力比其他格弱。
6. **九個非 PAM 品系的陰性結果沒有一個附阻斷有效的陽性對照。** 本篇用 `shi^ts^` 在 32 °C 阻斷 30 分鐘，而在 `R13F02`、`TH`、`Tdc2`、`LH989`、`Trh`、`5015`、`Gr64f`、`ChAT`、`repo` 這九條品系上，都沒有示範這個條件確實阻斷了該群神經元的功能。（**2026-12-09 驗收輪更正：本條原寫「十個陰性結果沒有一個」，被圖 2H 推翻。** 圖 2H 顯示同時表現 CsChrimson 與 `shi^ts^` 時，光活化 PAM 造成的記憶削弱**被擋住了**——那正是「同一條件下 `shi^ts^` 確實癱瘓了 `R58E02` 標到的神經元」的陽性對照；正文另寫共表現兩者的果蠅「fail to learn from sugar」。所以 PAM 那一格有陽性對照，其餘九格沒有。）
7. **沒有做統計檢力分析，也沒有給效應量下界。** 全篇最重要的結論是一串陰性結果，而各格的 n 下限由 **4**（補充圖 S2A）、**6**（圖 2H）到 **25**（圖 1C）不等，多數落在 8–15 之間。（2026-12-09 驗收輪更正：本條原寫「多半在 7–15 之間」，範圍比實際窄。）
8. **補充圖 S2B 的「人工訓練只產生長期記憶」靠併資料才顯著。** 圖說逐字寫：該資料集沒有表現出 6 小時記憶，但把 6 小時的資料點與其他資料集合併之後才顯示穩健的記憶（最後一根柱「6 h pooled」）。合併的資料來自哪些實驗、為什麼可以合併，沒有說明。
9. **方法節與全部圖面的熱操作溫度不一致**：方法寫 32 °C，圖 2 與補充圖 S2 的溫度軸一律標 30 °C（⚠️ 論文自身不一致）。
10. **方法節指向一張不存在的補充圖。** 方法節寫「Expression patterns are displayed in Figure S5」，而補充資料只到 Figure S4（S4 的標題正是 GAL4 expression patterns）。方法節另一處（果蠅品系那一段，第 977 行）又寫「All other lines are listed in the key resources table and in Figure S4」（⚠️ 論文自身不一致）。（2026-12-09 驗收輪更正：兩句不在同一段——`Figure S5` 在免疫組織化學一節第 1017 行，`Figure S4` 在實驗模型一節第 977 行。）
11. **補充圖 S2Q 的基因型標示列印的是 `Gr46f-GAL4`，圖說、正文與關鍵資源表都寫 `Gr64f`**（BDSC_57669）。（2026-12-09 驗收輪更正：本條原寫「縱軸標籤」，實際位置是橫軸下方第二列的基因型標示；該格的縱軸寫的是 `Performance index`。）Gr46f 與 Gr64f 是不同的味覺受體，差一個數字就換了一群細胞（⚠️ 論文自身不一致）。
12. **圖 3D 畫的是箱線圖（箱＝四分位、中線＝中位數），圖說卻寫「Shown is the mean ± SEM」**；補充圖 S2J 的右半同樣是箱線圖，圖說同樣寫 mean ± s.e.m.（⚠️ 論文自身不一致）。
13. **補充圖 S2A、S2B 的顯著性記號是 `#`，而圖說只定義了星號。** S2 圖說最後一句寫「Asterisks denote significant differences to 0 ... in A&B」，圖上 A 與 B 用的卻是井號。
14. **圖 4A 沒有給 n**（同一張圖的 B、C、D 都有）。
15. **L-NNA 的給藥法有兩種（100 mM 食物、飽和溶液濾紙），論文沒有說哪一張圖用哪一種**（？待查）。
16. **⚠️ 圖 3D 畫出來的量，與方法節印出的正規化公式對不上。** 方法節第一條公式是 `([Peak(CS±)ᵢ − Peak(Puff)ᵢ] − ⟨Peak(CS±)⟩_mock) / ⟨Peak(CS±)⟩_mock`，而 `⟨Peak(CS±)⟩_mock` 又定義為假訓練組**同一種氣味**的平均。**照這條式子，假訓練組每一種氣味的平均在代數上恰為 0**（分子是「自己減自己的平均」），兩組的平均差必然是 0。**但圖 3D 的假訓練組不是這樣**：兩組的箱線都不以 0 為中心，而且 CS− 整體高於 CS+（中位數約 ＋1.2 對約 0，※ 從圖判讀，2026-12-09 驗收輪放大重量）。所以圖上畫的不是這條式子的輸出——可能是未減去 mock 平均、只除以它的版本，也可能正規化不是按 CS+／CS− 的角色分開做的。**論文沒有說明，`？待查`。**

    **這一條在 2026-12-09 的驗收輪被降級過一次，更正的內容本身值得記下來。** 本頁原本寫的是一條斷言式的本庫稽核：「假訓練組沒有差別這個陰性對照，在平均數的層次是算式保證的，不是量出來的」。代數推導沒有錯，**但那個推導從來沒有拿去對圖**——而圖面直接推翻了它，也與本頁自己讀出的中位數（0 與 ＋1.2，兩者不相等）互相矛盾。**真正該寫下來的問題不是「這個對照是算式保證的」，而是「圖與方法節對不上」**，後者對讀者的意義完全不同：前者說作者做了一個沒有資訊的對照，後者說本庫（以及任何讀者）無法確定圖上那個數字是怎麼算出來的。

17. **⚠️ 正文把一張沒有做阻斷的對照圖，當成「阻斷使記憶上升」的證據。** 正文第 426–427 行寫 "blocking PAM-DANs without US re-exposure led to increased memory performance (**Figures 2G and S2I**)"。**而補充圖 S2i 的時間軸只有 23 °C、沒有升溫段**，兩組都不曾被阻斷，圖說寫的也是兩組「similar」（不是 increased）。所以這個括號裡的第二個圖號支持不了那句話（論文自身不一致；2026-12-09 驗收輪新增）。

18. **⚠️ 「短期記憶 PAM 的活化損害 1 小時記憶」在兩次重複裡只有一次顯著。** 補充圖 S2G 把兩次獨立重複分開畫：第一次 0.17 → 0.08，圖上印 ***p* ＝ 0.055**（未達該篇自己的 α ＝ 0.05）；第二次 0.17 → 0.01，顯著。圖說逐字寫「The two graphs show the separate data of two repetitions of the same experiment. Combined data shown in Fig. 2D」——**所以圖 2D 的顯著是合併之後才有的**。這與第 8 條（補充圖 S2B 靠併資料才顯著）是同一型，而本篇在正文裡把圖 2D 寫成兩次獨立實驗的一致結果（"we found in two independent experiments"）。（2026-12-09 驗收輪新增，由本庫逐格放大圖面讀出。）

19. **⚠️ `TH-GAL4` 與 `ChAT-GAL4` 兩條實際用到的品系不在關鍵資源表裡。** 方法節第 977 行寫 "All other lines are listed in the key resources table and in Figure S4"，而關鍵資源表（第 936–960 行）逐列核對沒有這兩條；它們只出現在正文第 412、416 行。**後果是本庫無法確認這兩條品系的來源與編號**（論文自身不一致；2026-12-09 驗收輪新增）。

20. **⚠️ 補充圖 S2J 的圖說與方法節互相牴觸兩處。** 一是部位：圖說寫 "The averaged calcium signal in **PAM dendrites**"，而方法節寫的是量 PAM 投射到**水平葉**的末梢（"projections of PAM-DANs to the horizontal lobe"、"Fluorescence in the horizontal lobe was recorded"）——末梢是突觸前，不是樹突。二是時間：圖說寫 "**3 h** post training"，方法節寫 "**2.5 h–3.5 h** later"。本頁採用方法節的版本（論文自身不一致；2026-12-09 驗收輪新增）。

### 六、未來

**作者自陳的方向。** 找出執行貶值的迴路（討論節明說「could not pinpoint the precise circuit components」，並推測在蕈狀體之外，例如側角）；釐清什麼決定記憶可不可以被改（"what defines the boundary conditions ... remains a challenging question"）；以及把這套不必重現個別線索的作法往轉譯方向推。

**本庫關注的後續：這篇留下的開口，庫內目前沒有一頁接得住。** 庫內所有的記憶改寫機制都落在蕈狀體內——[[t-memory-updating]] 的每一條線、[[t-mbon-dan-feedback]] 的回饋迴路、[[c-memory-extinction]] 的對立痕跡，全部如此。本篇把 KC、PAM、其他 DAN、DPM、側角輸出神經元逐一排除之後，指向的是庫內沒有頁面的地方。**最接近的候選是 [[e-lateral-horn]]**，但本篇自己阻斷過 PD2a1/b1 側角輸出神經元並得到陰性結果（補充圖 S2N），所以連這個候選也只剩「側角的其他細胞」。另一個可接的是 [[c-prediction-error]]：本篇的情境依賴被作者解釋成預測誤差的大小差異，而庫內這一頁的既有內容全部來自氣味再暴露的實驗。

**尚未被回答的。** 貶值會不會自己恢復（spontaneous recovery）？本篇每一組都只測一個時間點，所以「持久」這個詞在本篇沒有資料支持——**不是因為間隔太短**（圖 1B 的「3 小時給糖、27 小時測驗」那一組，再暴露到測驗之間隔了 **24 小時**；圖 2C 的人工活化組更長），**而是因為沒有任何一組做過多時間點追蹤，也沒有測自發恢復**。（2026-12-09 驗收輪更正：本句原寫「最長的間隔是再暴露後 3 小時」，把圖 1B 兩組的時間軸讀反了。）嫌惡記憶會不會被電擊的再暴露以同樣方式貶值？本篇只做了食慾側。情境是由什麼感覺通道定義的（視覺、觸覺、氣味殘留）？本篇只比了兩種容器，沒有拆解。

---

## 圖

### 圖 1：糖的再暴露削弱嗅覺獎賞記憶的表現

![Figure 1：糖的再暴露削弱嗅覺獎賞記憶的表現，八個分格 A–H](../../assets/warnecke2026-fig1.jpg)

<small>圖片出處：Warnecke C, Schweizer JA, Zattera B, et al. *Current Biology* 36:565–575 (2026)，Figure 1。© 2025 The Authors，**CC BY 4.0**，可自由使用與散布；全文見 [PMC12881916](https://pmc.ncbi.nlm.nih.gov/articles/PMC12881916/)。</small>

> **原圖說（Figure 1）：** Reward re-exposure diminishes the expression of olfactory reward memory
> (A) Re-exposing flies to the sucrose reward (US) for 5 min at 3 h after training leads to a reduction of 6-h memory performance (n ≥ 10).
> (B) Re-exposing flies to the sucrose at 3 or 24 h after training leads to diminished memory retrieval in a 27-h test (n ≥ 10).
> (C) Exposing flies to sucrose 3 h before training does not affect 6-h memory (n ≥ 25).
> (D) In a test against a novel odor, the approach to the CS+ is reduced after sucrose re-exposure (n ≥ 12).
> (E) Although re-exposing flies to sucrose for 5 min at 3 h after training leads to memory devaluation, feeding flies regular fly food instead does not affect 6-h memory performance (n ≥ 11).
> (F) Re-exposing flies to sweet but non-caloric sugar arabinose for 5 min 3 h after training does not reduce memory performance at 6 h (n ≥ 12).
> (G and H) Sucrose re-exposure after two sets of training using different odor sets leads to the devaluation of both memories (n ≥ 10).
> In all figures, data represent the mean ± SEM. Individual n indicated by circles. Asterisks denote significant differences (p < 0.05, t test or ANOVA). See also Figure S1.

**圖說中譯：** 獎賞的再暴露削弱嗅覺獎賞記憶的表現。(A) 訓練後 3 小時讓果蠅再接觸蔗糖獎賞（US）5 分鐘，6 小時記憶表現下降（n ≥ 10）。(B) 訓練後 3 或 24 小時再接觸蔗糖，27 小時測驗的記憶提取減弱（n ≥ 10）。(C) 訓練前 3 小時接觸蔗糖不影響 6 小時記憶（n ≥ 25）。(D) 以新奇氣味為對手的測驗中，蔗糖再暴露後對 CS+ 的趨近減弱（n ≥ 12）。(E) 訓練後 3 小時再接觸蔗糖 5 分鐘會造成記憶貶值，改餵一般果蠅食物則不影響 6 小時記憶表現（n ≥ 11）。(F) 訓練後 3 小時再接觸甜但無熱量的阿拉伯糖 5 分鐘，不降低 6 小時的記憶表現（n ≥ 12）。(G 與 H) 以兩組不同氣味訓練兩次之後再接觸蔗糖，兩筆記憶都被貶值（n ≥ 10）。全部圖中資料為平均 ± 標準誤。個別 n 以圓點表示。星號表示顯著差異（p < 0.05，t 檢定或 ANOVA）。另見圖 S1。

**解讀：**

- **這張圖真正該看的是 C 格，而不是 A 格。** A 格證明「給糖之後記憶掉了」，但那還可以用飽食、搬動、環境改變解釋。C 格把同樣 5 分鐘的糖移到訓練**之前** 3 小時，記憶完全不受影響（約 0.18 對約 0.13，不顯著）。**同一個刺激、同一段時長、同樣的搬動，只差在記憶存不存在，結果相反**——全篇的方向性全靠這一格。
- **F 格的蔗糖組掉到 0 以下（約 −0.09），而 A 格也是（約 −0.05）。** 負值表示果蠅在測驗中偏向 CS−。論文只把這解釋成記憶消失，但「記憶消失」預測的是 0，不是負值。**本篇沒有處理這個偏移**，而庫內 [[s-felsenberg-2017-re-evaluation]] 的頁面也記錄過同型的負值未被解釋。兩種可能（躲開 CS+、或變得喜歡 CS−）在二選一測驗裡分不開，而 D 格與補充圖 S1B 正好可以分開——但那一組實驗是在 6 小時測的另一批果蠅，不是 A、F 的同一批。
- **E 格的「一般食物」對照只排除了飽食，沒有排除熱量。** 一般果蠅食物含糖，所以這一格真正變動的是**味道組成與進食情境**，不是熱量有無。要排除熱量必須靠 F 格的阿拉伯糖，而阿拉伯糖同時變動了「是不是受訓用的那一種糖」。**兩個對照各自只鎖住一個變因，而它們鎖的不是同一個**，所以「專一於受訓的 US」推不出來。
- **G 與 H 不是同一批果蠅的兩個讀數，是兩組獨立的實驗。** 兩格的 x 軸標籤不同（G 的第二根是「只訓練第一次」，H 的第二根是「只訓練第二次」），表示作者各自做了單次訓練的對照。**這一點值得點出，因為「一次給糖打掉兩筆記憶」最弱的反駁是「第二次訓練本身干擾了第一筆」，而 G 的第二根柱正是為了擋這個反駁。**
- **八格的 n 全部以「≥」表示，沒有一格給出各組的實際隻數。** 這是本篇**全部主圖**的共同作法，使得組間 n 的不平衡無法檢查。**補充圖只有兩格例外**：S2A 寫 `n = 4`、S2J 寫 `mock n = 12、trained n = 13`。（2026-12-09 驗收輪更正：本句原寫「本篇全部圖表」，與本頁自己引用的那兩筆矛盾。）

### 圖 2：獎賞型多巴胺神經元的活動雙向影響糖記憶的提取

![Figure 2：獎賞型 DAN 的活動雙向影響糖記憶提取，九個分格 A–I](../../assets/warnecke2026-fig2.jpg)

<small>圖片出處：Warnecke C, Schweizer JA, Zattera B, et al. *Current Biology* 36:565–575 (2026)，Figure 2。© 2025 The Authors，**CC BY 4.0**，可自由使用與散布；全文見 [PMC12881916](https://pmc.ncbi.nlm.nih.gov/articles/PMC12881916/)。</small>

> **原圖說（Figure 2）：** Activity of reward DANs bidirectionally influences sugar-memory retrieval
> (A) Activating PAM-DANs 3 h after sucrose training reduces 6-h memory retrieval (n ≥ 12).
> (B) Depiction of the different time protocols.
> (C) Artificially activating PAM-DANs (R58E02-GAL4) 15 min after training reduces 1-h memory performance. Likewise, activating PAM-DANs for 30 min at 15 min or 24 h after sucrose training diminishes 27-h memory (n ≥ 9).
> (D) Activating STM-DANs (R48B04-GAL4) 15 min after training leads to memory reduction in a 1-h memory test (data from two independent experiments; Figure S2D), whereas activating STM-DANs 15 min or 24 h after sucrose training leaves 27-h memory unaltered (n ≥ 9).
> (E) Activation of LTM-DANs labeled by R15A04-GAL4 15 min after training diminishes 1-h memory retrieval. Likewise, activating LTM-DANs 15 min or 24 h after sucrose training lowers 27-h memory (n ≥ 10).
> (F) When LTM- or STM-DANs are activated 3 h after sucrose training, 6-h memory retrieval stays intact (n ≥ 16).
> (G) When blocking R58E02-GAL4-labeled neurons (using shits) during sucrose re-exposure, sucrose-mediated memory devaluation still occurs (n ≥ 12). Only blocking PAM-DANs for 30 min at 3 h after training enhances 6-h memory expression (n ≥ 12).
> (H) When output from PAM-DANs is restricted while artificially reactivating neurons at 3 h for 30 min, DAN activity-mediated memory reduction is impaired (n ≥ 6).
> (I) Blocking NOS activity between training and sucrose re-exposure does not impact sucrose-mediated memory devaluation (n ≥ 8).
> In all figures, data represent the mean ± SEM. Individual n indicated by circles. Asterisks denote significant differences (p < 0.05, t test or ANOVA). See also Figure S2.

**圖說中譯：** 獎賞型多巴胺神經元的活動雙向影響糖記憶的提取。(A) 蔗糖訓練後 3 小時活化 PAM-DAN，6 小時記憶提取下降（n ≥ 12）。(B) 不同時間協定的示意。(C) 訓練後 15 分鐘人工活化 PAM-DAN（R58E02-GAL4）降低 1 小時記憶表現。同樣地，在蔗糖訓練後 15 分鐘或 24 小時活化 PAM-DAN 30 分鐘，27 小時記憶減弱（n ≥ 9）。(D) 訓練後 15 分鐘活化短期記憶 DAN（R48B04-GAL4），1 小時記憶測驗中記憶降低（資料來自兩次獨立實驗；圖 S2D），而在蔗糖訓練後 15 分鐘或 24 小時活化短期記憶 DAN，27 小時記憶不變（n ≥ 9）。(E) 訓練後 15 分鐘活化 R15A04-GAL4 標記的長期記憶 DAN，1 小時記憶提取減弱。同樣地，在蔗糖訓練後 15 分鐘或 24 小時活化長期記憶 DAN，27 小時記憶降低（n ≥ 10）。(F) 蔗糖訓練後 3 小時活化長期或短期記憶 DAN，6 小時記憶提取維持完整（n ≥ 16）。(G) 在蔗糖再暴露期間以 shi^ts^ 阻斷 R58E02-GAL4 標記的神經元，蔗糖造成的記憶貶值仍然發生（n ≥ 12）。只在訓練後 3 小時阻斷 PAM-DAN 30 分鐘，則 6 小時記憶表現增強（n ≥ 12）。(H) 在 3 小時人工再活化神經元 30 分鐘的同時限制 PAM-DAN 的輸出，DAN 活動造成的記憶減弱被阻止（n ≥ 6）。(I) 在訓練與蔗糖再暴露之間阻斷 NOS 活性，不影響蔗糖造成的記憶貶值（n ≥ 8）。全部圖中資料為平均 ± 標準誤。個別 n 以圓點表示。星號表示顯著差異（p < 0.05，t 檢定或 ANOVA）。另見圖 S2。

**解讀：**

- **G 格第三根柱是全篇最被低估的結果。** 只阻斷 PAM 輸出 30 分鐘、不給糖，6 小時記憶由約 0.26 升到約 0.455——**比不做任何事還強**。這不是順帶的對照，而是一個獨立的陽性發現：它同時滿足庫內 [[c-active-forgetting]] 列出的兩條判準（關掉候選執行者之後記憶留得更久；操作落在獲得期與提取期之外）。**在本篇之前，庫內沒有任何一筆同時滿足兩條。** 論文把它放在一句話裡帶過。
- **D 格與 E 格的對比是「次群分工」的全部依據，而兩格的證據強度不對等。** D 格的短期記憶那一欄，兩次獨立重複裡只有一次顯著（補充圖 S2G 左圖 *p* ＝ 0.055、右圖 `*`），正文與圖說都只寫「reduced STM」。**圖 2D 呈現的是兩次合併後的結果**，而合併前有一次沒過。E 格三欄全部顯著，沒有這個問題。
- **D 格的圖說把補充圖指錯了。** 圖說寫「data from two independent experiments; Figure S2D」，但兩次重複的分開資料在**補充圖 S2G**；S2D 是 `empty-GAL4` 的升溫對照（⚠️ 論文自身不一致）。
- **F 格是一個沒有被追下去的陰性結果，而它會動搖 C 格的解釋。** 整群 PAM 在 3 小時有效（A 格），兩個次群在同一時間點都無效（F 格），兩者合起來意味著 3 小時那個時間窗需要 `R58E02` 涵蓋、而 `R48B04` 與 `R15A04` 都沒涵蓋的細胞。作者並列了兩個解釋（兩套平行記憶互相代償／第三群 PAM）卻沒有做任何實驗區分。**而這兩個解釋的差別很大**：前者意味著次群分工不存在於 3 小時，後者意味著還有一群未被命名的獎賞 DAN。
- **G 與 H 比的不是同一種記憶，而圖面沒有提示這一點。** G 的四根柱全部是蔗糖訓練出來的記憶，H 的三根柱全部是**光活化 PAM 代替糖**訓練出來的人工記憶（x 軸寫「Artificial training」）。「貶值不需要囊泡釋放、活化造成的削弱需要」這個對比，因此跨了兩種記憶。正文承認了，圖面沒有。
- **視覺陷阱：G 與 I 的粉紅／淡藍底色標的是不同的東西。** G 的粉紅底標的是「帶 `R58E02-GAL4` 的基因型」，I 的淡藍底標的是「餵了 L-NNA」。兩格在同一列、中間只隔著 H 格，底色同樣只蓋住右邊兩根柱，容易被讀成同一種標示。（2026-12-09 驗收輪更正：本句原寫「兩格並排」。）

### 圖 3：US 再暴露之後記憶痕跡仍然存在

![Figure 3：US 再暴露之後 MBON 的記憶痕跡仍然存在，四個分格 A–D](../../assets/warnecke2026-fig3.jpg)

<small>圖片出處：Warnecke C, Schweizer JA, Zattera B, et al. *Current Biology* 36:565–575 (2026)，Figure 3。© 2025 The Authors，**CC BY 4.0**，可自由使用與散布；全文見 [PMC12881916](https://pmc.ncbi.nlm.nih.gov/articles/PMC12881916/)。</small>

> **原圖說（Figure 3）：** Memory trace is intact after US-re-exposure
> (A) Scheme of experimental procedure.
> (B) Re-exposure to sucrose 1 h after learning leads to diminished memory in a 2-h test (n ≥ 18).
> (C) Illustration of the setup for head-fixed flies under two-photon microscope (top). Depiction of MBON-β′2mp and MBON-γ5β′2a neurons (bottom).
> (D) Calcium responses in MBON-β′2mp and MBON-γ5β′2a at 2 h after training show differences between the CS− and the CS+ in trained flies but not in flies receiving mock treatment. These differences in the responses are still present when flies are re-exposed to the sucrose reward 1 h after training. Normalized peak responses to the paired and unpaired odors are shown. Peak responses are normalized to the group average of the mock group for that odor and to the response to the air puff (STAR Methods) (n ≥ 9)
> Shown is the mean ± SEM. Individual n indicated by circles. Asterisks denote significant differences (p < 0.05, t test). See also Figure S3.

**圖說中譯：** US 再暴露之後記憶痕跡仍然完整。(A) 實驗流程示意。(B) 學習後 1 小時再接觸蔗糖，2 小時測驗的記憶減弱（n ≥ 18）。(C) 雙光子顯微鏡下頭部固定果蠅的裝置示意（上）；MBON-β′2mp 與 MBON-γ5β′2a 神經元的示意（下）。(D) 訓練後 2 小時 MBON-β′2mp 與 MBON-γ5β′2a 的鈣反應，在受訓果蠅身上 CS− 與 CS+ 之間有差異，假處理的果蠅則沒有。果蠅在訓練後 1 小時再接觸蔗糖獎賞時，這些反應差異仍然存在。圖中為對配對與未配對氣味的正規化峰值反應。峰值反應以假訓練組該種氣味的組平均與對空氣噴的反應正規化（見 STAR Methods）（n ≥ 9）。圖中為平均 ± 標準誤。個別 n 以圓點表示。星號表示顯著差異（p < 0.05，t 檢定）。

**解讀：**

- **本庫以論文自己的公式推算：D 格假訓練組的「沒有差異」在平均數層次是算式保證的。** 方法節的正規化對每一種氣味**各自**減去並除以假訓練組同一種氣味的平均，所以假訓練組 CS+ 的平均恰為 0、CS− 的平均也恰為 0，兩者的平均差必定是 0。圖說寫本圖用 *t* 檢定（比較平均），因此這個陰性對照不可能得到別的結果。**這不是論文算錯，而是這個對照無法提供它被用來提供的資訊**——它被放在圖面上與兩個陽性結果並排，讀者會把它當成一個量測出來的陰性。（本庫推算；論文未提及這一點。）
- **圖畫的是箱線圖，圖說寫的是平均 ± 標準誤。** D 格每一組是一個有中線的方框加上下鬚線與散點，這是四分位數的畫法；圖說最後一行卻寫 "Shown is the mean ± SEM"（⚠️ 論文自身不一致）。**後果是讀者無法從圖上取得檢定實際比較的那個量**：中位數看得到、平均看不到。以假訓練組為例，CS+ 的中位數明顯低於 CS−（約 **0** 對約 **＋1.2**，※ 從圖判讀，誤差約 ±0.5；**2026-12-09 驗收輪放大重量，原寫 0.3 對 1.4**），而**論文沒有畫出檢定實際比較的那個量**。（本頁原本在這裡接了一句「但依該篇的公式，兩者的平均必定相同，所以中位數與平均給出相反的印象」——**那句話在同一輪被刪掉了**：公式推導雖然成立，圖面卻不符合它，所以不能拿它去推論平均值是多少。詳見問題與限制第 16 條。）
- **「痕跡還在」是一個比值還在，不是強度還在。** 給糖組的兩種氣味反應整體都往上移（CS+ 中位數約 1.9、CS− 約 5.8；對照受訓未給糖組約 −0.2 與 1.7，※ 從圖判讀）。論文在正文裡提了一句 "appears to increase the responses to both odors"，之後沒有再處理。**如果 MBON 的絕對輸出變大而行為上的趨近變小，那麼「痕跡完整所以行為壓抑來自下游」這個推論就少了一環**——下游收到的輸入本身已經不同了。
- **`VT1211-GAL4` 同時標到兩型 MBON，而圖上只有一條曲線。** C 格的示意圖畫了兩型細胞，D 格的量測把兩型合在一起。所以本圖無法回答「兩型各自怎麼變」，而庫內 [[e-mbon-beta2mp]] 與 [[e-mbon-gamma5beta2a]] 是分開的兩頁、在別篇裡角色並不相同。
- **B 格的行為對照與 D 格的成像來自同一批果蠅分流（A 格的流程圖寫得很清楚）。** 這一點比大多數成像論文嚴謹：行為與成像不是兩批動物。**本圖最該被肯定的設計就在 A 格**，而 A 格是最容易被跳過的一格。

### 圖 4：蔗糖造成的貶值依賴情境

![Figure 4：蔗糖造成的記憶貶值依賴情境，四個分格 A–D](../../assets/warnecke2026-fig4.jpg)

<small>圖片出處：Warnecke C, Schweizer JA, Zattera B, et al. *Current Biology* 36:565–575 (2026)，Figure 4。© 2025 The Authors，**CC BY 4.0**，可自由使用與散布；全文見 [PMC12881916](https://pmc.ncbi.nlm.nih.gov/articles/PMC12881916/)。</small>

> **原圖說（Figure 4）：** Sucrose-mediated memory devaluation is context dependent
> (A) Sucrose memory is diminished when sucrose re-exposure is performed in housing vials. Conversely, when sucrose is presented in the T-maze context, the memory stays intact.
> (B) When flies are trained in housing vials, re-exposure to sucrose in the same vials leads to memory devaluation (n ≥ 10).
> (C) Artificial reactivation of PAM-DANs in the T-maze does lead to diminished memory independent of the context (n ≥ 12).
> (D) Exposing flies to a novel odor during sucrose re-exposure in housing vials leaves the memory intact (n ≥ 18).
> In all figures, data represent the mean ± SEM. Individual n indicated by circles. Asterisks denote significant differences (p < 0.05, t test or ANOVA).

**圖說中譯：** 蔗糖造成的記憶貶值依賴情境。(A) 在住家瓶中進行蔗糖再暴露時，蔗糖記憶減弱；反之，在 T 迷宮的情境中呈現蔗糖時，記憶維持完整。(B) 果蠅在住家瓶中受訓時，在同樣的瓶中再接觸蔗糖會造成記憶貶值（n ≥ 10）。(C) 在 T 迷宮中人工再活化 PAM-DAN 確實會造成記憶減弱，與情境無關（n ≥ 12）。(D) 在住家瓶中蔗糖再暴露期間讓果蠅接觸新奇氣味，記憶維持完整（n ≥ 18）。

**解讀：**

- **D 格的關鍵比較是 *p* ＝ 0.067，圖上就印著，而正文與摘要都寫成結論。** 「新學習擋住貶值」要成立，必須是「給糖＋新氣味」顯著高於「只給糖」。圖上這一條標的是 0.067。另一條支持它的線索是「給糖＋新氣味」與控制組之間**沒有**標出顯著差異，但那是一個未檢定或不顯著的比較，不能當成等價的證據。**本庫的讀法：這一格支持的強度只到「趨勢一致」。**
- **A 格的「記憶維持完整」同樣是一個沒有顯著差異，而不是一個相等。** 三根柱為約 0.41、0.11、0.29，星號只標在第一對與第二對之間。T 迷宮組比控制組低了約 0.12（相對降幅約 29%），圖上沒有這一對的比較。**所以 A 格證明的是「在 T 迷宮給糖的效果顯著小於在瓶中給糖」，不是「在 T 迷宮給糖完全沒有效果」。**
- **A 格沒有給 n，而同圖其他三格都有。** 這是全篇唯一漏掉 n 的分格。
- **B 格是全篇設計最聰明的一格，也最容易被略過。** 它的作用是把「情境」與「訓練經驗」拆開：如果貶值之所以在瓶中發生是因為瓶子不是受訓的地方，那麼改在瓶中受訓之後，瓶子就變成受訓的地方，貶值應該消失。**結果貶值照樣發生**（0.20 → 0.07）。所以決定貶值的不是「這裡是不是我受訓的地方」，而是再暴露當下的情境本身有什麼性質。作者的措辭很謹慎：contextual information that gates devaluation is **not linked to the experience during training**。
- **C 格與 A 格相比的是兩種不同的操作，而兩格的對照組不同。** A 格的對照是「在瓶中不給糖」，C 格的對照是「在 T 迷宮中不加熱」。兩格的控制值差很多（約 0.41 對約 0.14）。**所以「人工活化不受情境管制」這個對比，不能用兩格的效應量大小直接比較**，只能比較「在 T 迷宮這個情境裡，各自有沒有效果」。

### 補充圖 S2：獎賞 DAN 的雙向影響，以及九群神經元的阻斷篩選

![Figure S2：獎賞 DAN 的對照實驗與九群神經元的阻斷篩選，分格 A–T](../../assets/warnecke2026-figS2.jpg)

<small>圖片出處：Warnecke C, Schweizer JA, Zattera B, et al. *Current Biology* 36:565–575 (2026)，Supplemental Information（`mmc1.pdf`），Figure S2。© 2025 The Authors，**CC BY 4.0**，可自由使用與散布；全文見 [PMC12881916](https://pmc.ncbi.nlm.nih.gov/articles/PMC12881916/)。</small>

> **原圖說（Figure S2，節錄 K–T）：** K-S) Blocking any of the tested neuronal population during sucrose re-exposure does not impede sucrose-mediated memory devaluation. Candidates tested: KCs (R13F02-GAL4) (n ≥ 15) (K), PPL1-, PPL2-, PAL-, PPM1-3-DANs (TH-GAL4) (n ≥ 10) (L), octopaminergic neurons (Tdc2-GAL4) (n ≥ 12) (M), PD2a1/b1 LHONs (LH989-GAL4) (n ≥ 11) (N), serotonergic neurons (Trh-GAL4) (n ≥ 11) (O), pair of DPM-neurons (5015-GAL4) (n ≥ 12) (P), sweet gustatory receptor neurons (Gr64f-GAL4) (n ≥ 7) (Q), cholinergic neurons (ChAT-GAL4) (n ≥ 14) (R) and glia cells (repo-GAL4) (n ≥ 10) (S). T) Feeding L-NNA for 3 h before training to inhibit NOS activity leads to increased memory retrieval at a 6-h test (n ≥ 8). In all figures, data represent the mean ± s.e.m. Individual n are indicated by circles. Asterisks denote significant differences (p < 0.05, t-test or ANOVA). Asterisks denote significant differences to 0 (p < 0.05, one sample t-test) in A&B and unpaired t-test (p < 0.05) in G.

**圖說中譯（K–T）：** K–S) 在蔗糖再暴露期間阻斷任何一群受測神經元，都不會阻止蔗糖造成的記憶貶值。受測對象：Kenyon 細胞（R13F02-GAL4，n ≥ 15）(K)、PPL1／PPL2／PAL／PPM1–3 多巴胺神經元（TH-GAL4，n ≥ 10）(L)、章魚胺神經元（Tdc2-GAL4，n ≥ 12）(M)、PD2a1/b1 側角輸出神經元（LH989-GAL4，n ≥ 11）(N)、血清素神經元（Trh-GAL4，n ≥ 11）(O)、一對 DPM 神經元（5015-GAL4，n ≥ 12）(P)、甜味味覺受體神經元（Gr64f-GAL4，n ≥ 7）(Q)、膽鹼性神經元（ChAT-GAL4，n ≥ 14）(R)、膠細胞（repo-GAL4，n ≥ 10）(S)。T) 訓練前 3 小時餵 L-NNA 抑制 NOS 活性，6 小時測驗的記憶提取增加（n ≥ 8）。全部圖中資料為平均 ± 標準誤。個別 n 以圓點表示。星號表示顯著差異（p < 0.05，t 檢定或 ANOVA）。A 與 B 中星號表示與 0 的顯著差異（p < 0.05，單樣本 t 檢定），G 中為未配對 t 檢定（p < 0.05）。

**解讀：**

- **圖說的「任何一群都不會阻止」與圖面上的 Q 格對不上。** Q 格（`Gr64f`，甜味味覺受體神經元）在阻斷的基因型裡，有糖與無糖之間標的是 *p* ＝ 0.091，沒有達到作者自己的 α ＝ 0.05。九格裡八格顯著、一格不顯著，而不顯著的那一格恰好是最有先驗理由參與的那一群——糖的味覺輸入。**論文沒有在任何地方討論這一格。**
- **Q 格橫軸下方的基因型標示列印的是 `Gr46f-GAL4`（縱軸寫的是 `Performance index`）。** 圖說、正文與關鍵資源表（BDSC_57669）都是 `Gr64f`。兩者是不同的味覺受體基因（⚠️ 論文自身不一致）。
- **K 格藏著一個論文沒說的陽性結果：阻斷 KC 本身就讓記憶掉了六成。** 四根柱約為 0.345、0.04、0.135、0.01，而**第一根與第三根之間標了星號**（兩根都是「無糖」組，差別只在有沒有阻斷 KC）。也就是在訓練後 3 小時阻斷 KC 輸出 30 分鐘，6 小時記憶就由 0.345 掉到 0.135。**論文正文與圖說都只說貶值沒有被擋住，沒有提這一條。** 後果是：這一格的陰性結論是在一個已經被壓低六成的基線上得到的。
- **九格的設計並不一致：K、L、M、O、P、Q、S 有四根柱（含基因對照），N 與 R 只有兩根。** `LH989`（側角輸出神經元）與 `ChAT`（膽鹼性神經元）這兩格只測了實驗基因型的有糖／無糖，沒有同圖的基因對照。**而側角正是作者在討論裡點名的下一個候選位置**，所以這一格的對照缺口特別值得記下。
- **A 與 B 兩格的顯著性記號是井號（`#`），圖說只定義了星號。** 井號在本圖其他地方沒有出現過，圖說也沒有定義它。A 格的 n ＝ 4（全篇最小），B 格的「6 h pooled」是合併其他資料集之後才顯著的一根柱。
- **G 格顯示「短期記憶 PAM 削弱短期記憶」兩次重複裡有一次沒過。** 左圖 *p* ＝ 0.055、右圖 `*`。主圖 2D 呈現的是兩次合併的結果，而正文寫「in two independent experiments ... reduced STM」。**嚴格說兩次裡有一次是不顯著的。**
- **i 格（圖上印小寫 `i`）沒有做任何阻斷。** 時間軸只有 23 °C 一條虛線、Training 0h → Test 6h，兩根柱都是深灰，基因型列是 `UAS-shi`＋`Empty-GAL4` 對 `UAS-shi`＋`R58E02-GAL4`（約 0.31 對約 0.375，不顯著）。**它是容許溫度下的基因型對照**，圖說寫的也是「similar memory performance」。⚠️ **而正文第 426–427 行把它與圖 2G 並列，當成「不給糖只阻斷 PAM 會讓記憶上升」的證據**（見問題與限制第 17 條）。本頁先前把這一格讀成「阻斷本身不影響學習」，2026-12-09 的驗收輪更正。
- **J 格右半是箱線圖，圖說卻寫平均 ± 標準誤**，與主圖 3D 同一個問題。⚠️ **同一格的圖說另有兩處與方法節牴觸**：圖說寫訊號量在「PAM dendrites（樹突）」，方法節寫的是量投射到水平葉的**末梢**；圖說寫「3 h post training」，方法節寫「2.5 h–3.5 h later」。本頁採用方法節的版本。

---

## 表

### 表 1：本篇用到的驅動品系與它們標到誰（本頁依關鍵資源表、正文與補充圖說重製；論文沒有並列此表）

| 品系 | 編號 | 論文說它標到誰 | 用在哪裡 | 庫內頁面 |
|---|---|---|---|---|
| `R58E02-GAL4` | BDSC_41347 | 「大部分獎賞 DAN」（PAM 群） | 圖 2A、2C、2G、2H、4C；補充圖 S2C、S2i（**基因型對照，沒有阻斷**）、S2J | [[e-r58e02]] |
| `R58E02-lexA` | BDSC_52740 | 同上 | 關鍵資源表列出，**正文未說明用在哪一格（？待查）** | [[e-r58e02]] |
| `R48B04-GAL4` | BDSC_50347 | 短期記憶 PAM（STM-DAN） | 圖 2D、2F；補充圖 S2A、S2C、S2G | [[e-r48b04-gal4]] |
| `R15A04-GAL4` | BDSC_48671 | 長期記憶 PAM（LTM-DAN） | 圖 2E、2F；補充圖 S2B、S2C | [[e-r15a04-gal4]] |
| `VT1211-GAL4` | VDRC v202324 | MBON-β′2mp 與 MBON-γ5β′2a | 圖 3B、3D；補充圖 S3A | [[e-vt1211]] |
| `R13F02-GAL4` | BDSC_48571 | Kenyon 細胞 | 補充圖 S2K | [[e-r13f02]] |
| `TH-GAL4` | **整列不在關鍵資源表裡**（2026-12-09 逐列核對；本欄原寫「未列 BDSC 編號」） | PPL1、PPL2、PAL、PPM1–3 的 DAN（正文第 412 行寫 non-PAM DANs） | 補充圖 S2L | [[e-th-gal4]] |
| `Tdc2-GAL4`（表中印 `Tcd2`） | BDSC_9313 | 章魚胺神經元 | 補充圖 S2M | [[e-tdc2-gal4]] |
| `LH989-GAL4`／`SS04956` | BDSC_86697 | PD2a1/b1 側角輸出神經元 | 補充圖 S2N | [[e-lateral-horn]] |
| `Trh-GAL4`（表中印 `Trhn`） | BDSC_38388 | 血清素神經元 | 補充圖 S2O | — |
| `5015-GAL4` | BDSC_2721 | 一對 DPM 神經元 | 補充圖 S2P | [[e-dpm-neuron]] |
| `Gr64f-GAL4` | BDSC_57669 | 甜味味覺受體神經元 | 補充圖 S2Q（**圖上印 `Gr46f`**） | [[e-gr64f-gal4]]（2026-12-09 依門檻開頁） |
| `ChAT-GAL4` | **整列不在關鍵資源表裡**（同上） | 多數膽鹼性神經元 | 補充圖 S2R | — |
| `repo-GAL4` | BDSC_7415 | 膠細胞 | 補充圖 S2S | — |
| `MB194B-GAL4` | BDSC_68269 | **關鍵資源表列出，正文與全部圖說零命中（？待查）** | — | — |
| `MB043C-GAL4` | BDSC_68363 | **關鍵資源表列出，正文與全部圖說零命中（？待查）** | — | [[e-mb043c]] |
| `empty-GAL4` | BDSC_68384 | 空對照 | 圖 2A、2F、2G；補充圖 S2C、S2D、S2i | [[e-split-gal4]] |
| `empty split-GAL4` | BDSC_79603 | 空對照 | **正文未說明用在哪一格（？待查）** | [[e-split-gal4]] |

> 依關鍵資源表（`.cache/warnecke2026/text.txt` 第 919–973 行）、正文與補充圖 S2 圖說逐項比對。**十八列裡有四列的用處在正文裡找不到**（`R58E02-lexA`、`MB194B`、`MB043C`、`empty split-GAL4`），已逐一 `grep` 過正文與補充資料全文。`Tcd2`（應為 `Tdc2`）與 `Trhn`（應為 `Trh`）是關鍵資源表的拼寫，正文寫的是正確的拼法。

### 表 2：九群神經元阻斷篩選的結果（本頁依補充圖 S2K–S2S 逐格判讀重製；論文沒有並列此表）

| 分格 | 品系 | 神經元 | 四根柱還是兩根 | 阻斷組：無糖 → 有糖 | 這一對顯著嗎 |
|---|---|---|---|---|---|
| S2K | `R13F02` | Kenyon 細胞 | 四根 | 約 0.135 → 0.01 | `*`（但**阻斷本身已使無糖組由 0.345 掉到 0.135，且顯著**） |
| S2L | `TH-GAL4` | PPL1／PPL2／PAL／PPM1–3 DAN | 四根 | 約 0.255 → 0.025 | `*` |
| S2M | `Tdc2` | 章魚胺神經元 | 四根 | 約 0.32 → 0.13 | `*` |
| S2N | `LH989` | PD2a1/b1 側角輸出神經元 | **兩根（無基因對照）** | 約 0.21 → 約 0.00 | `*` |
| S2O | `Trh` | 血清素神經元 | 四根 | 約 0.28 → 0.06 | `*` |
| S2P | `5015` | DPM 神經元 | 四根 | 約 0.325 → 0.17 | `*` |
| S2Q | `Gr64f`（圖上印 `Gr46f`） | 甜味味覺受體神經元 | 四根 | 約 0.17 → 0.005 | **否，*p* ＝ 0.091** |
| S2R | `ChAT` | 多數膽鹼性神經元 | **兩根（無基因對照）** | 約 0.13 → 0.04 | `*` |
| S2S | `repo` | 膠細胞 | 四根 | 約 0.18 → 0.02 | `*` |

> 柱高為 ※ 從圖判讀（誤差約 ±0.02）；顯著性記號逐格放大確認。**九格中八格顯著、一格不顯著，而圖說寫的是「任何一群都不會阻止」。** 另外兩格缺基因對照，所以嚴格可比的只有七格。

---

## 相關

- [[s-felsenberg-2017-re-evaluation]] — 同一實驗室的前作，糖記憶的消退與再鞏固。**兩篇的差別是鑰匙**：那篇讓果蠅再聞 CS+ 或 CS−，本篇什麼氣味都不給。那篇的再鞏固需要事後的 PAM，本篇的貶值完全不需要 PAM 輸出
- [[s-felsenberg-2018-memory-extinction]] — 同一實驗室的另一篇前作，電擊記憶的消退；舊痕跡留著、新痕跡寫在別格。本篇的「痕跡留著、行為被壓住」與它方向一致，但本篇沒有找到承載新痕跡的位置
- [[s-wang-2023-forgotten-memory-retrieval]] — 「行為上測不到、腦裡還在」的另一個版本，走的是自然遺忘而非再暴露
- [[s-yamada-2023-second-order-conditioning]] — 改寫的觸發點不是再聞到受訓氣味（「說好的糖沒來」），與本篇同樣在鬆動「必須重現 CS」這個前提，但該篇仍然要給氣味
- [[s-aso-2019-nitric-oxide-cotransmitter]] — 一氧化氮：該篇在嫌惡記憶上報告壓低 NOS 讓 3 與 6 小時記憶變強，本篇在食慾記憶上得到同方向的結果（補充圖 S2T）
- [[s-yan-2026-pam-dpm-sleep-ltm]] — 同樣用 `R15A04`／`R48B04` 分流長期與短期記憶 PAM，並同樣在訓練後活化；兩篇對 `R48B04` 活化不傷長期記憶的結論一致
- [[s-ichinose-2015-reward-recurrent-circuit]] — 背景：長期記憶需要訓練後 1 小時內的 PAM-α1 迴路
- [[s-burke-2012-octopamine-dopamine-reward]] — 本庫另一篇用阿拉伯糖把「甜」與「熱量」拆開的來源
- [[s-owald-2015-mbon-activity-behavior]] — 本篇圖 3 的成像方法與正規化作法引用的就是這一篇（文獻 29）
- 主題：[[t-memory-updating]]、[[t-mbon-dan-feedback]]、[[t-mbon-to-action]]
- 概念：[[c-active-forgetting]]、[[c-memory-extinction]]、[[c-memory-consolidation]]、[[c-prediction-error]]、[[c-appetitive-memory]]、[[c-performance-index]]、[[c-us-substitution]]、[[c-acquisition-vs-retrieval]]、[[c-memory-engram]]
- 實體：[[e-r58e02]]、[[e-r48b04-gal4]]、[[e-r15a04-gal4]]、[[e-arabinose]]（2026-12-09 依門檻開頁，三篇使用）、[[e-gr64f-gal4]]（同日開頁，三篇使用）、[[e-vt1211]]、[[e-r13f02]]、[[e-th-gal4]]、[[e-tdc2-gal4]]、[[e-dpm-neuron]]、[[e-lateral-horn]]、[[e-pam-cluster]]、[[e-mbon-beta2mp]]、[[e-mbon-gamma5beta2a]]、[[e-dtrpa1]]、[[e-shibire-ts]]、[[e-cschrimson]]、[[e-gcamp]]、[[e-t-maze]]、[[e-canton-s]]、[[e-split-gal4]]
- [[numbers]] — 本篇貢獻了 T 迷宮食慾制約的完整參數、十個行為實驗的柱高與顯著性結構、以及兩套鈣成像的取像參數
- 矛盾與空缺：[[syn-contradictions]] 3.76（阻斷 PAM 輸出時有沒有同時給氣味，決定記憶變高還是不變）
- 待開頁面：`c-us-re-exposure`、`c-context-dependent-retrieval`、`e-trh-gal4`、`e-chat-gal4`、[[e-repo-gal4]]、`e-5015-gal4`、`e-l-nna`、`e-stytra`、`e-caiman`、`e-jgcamp8f`

## 出處

Warnecke C, Schweizer JA, Zattera B, Goldschmidt D, Leptien K, Felsenberg J (2026). Re-exposure to reward re-evaluates related memories. *Current Biology* **36**(3): 565–575. <https://doi.org/10.1016/j.cub.2025.11.058>

本篇為 **CC BY 4.0** 開放取用（PDF 第 565 頁頁尾：This is an open access article under the CC BY license, http://creativecommons.org/licenses/by/4.0/）。圖片與全文可自由使用與散布，本頁仍逐圖標明出處與授權。全文請至 <https://pmc.ncbi.nlm.nih.gov/articles/PMC12881916/> 免費閱讀。補充資料（`mmc1.pdf`，Figure S1–S4）取自 Europe PMC 的 `supplementaryFiles` 端點，授權相同。
