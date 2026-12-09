---
title: "Forgotten memory storage and retrieval in Drosophila"
citation: "Nature Communications 14:7153 (2023). doi: 10.1038/s41467-023-42753-x [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC10630420/)"
created: 2026-12-01
updated: 2026-12-04
tags: [source, active, mb-memory-dynamics, mb-learning]
confidence: medium
---
<!-- 本機 PDF：papers/2023-Forgotten%20memory%20storage%20and%20retrieval%20in%20Drosophila.pdf -->

# Forgotten memory storage and retrieval in *Drosophila*

**果蠅腦中「忘掉的記憶」怎麼被存起來、又怎麼被叫回來**

| 項目 | 內容 |
|---|---|
| **出處** | Nature Communications 14:7153 (2023). doi: 10.1038/s41467-023-42753-x [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC10630420/) |
| 日期 | 收稿 2022-09-28、接受 2023-10-20（PDF 首頁）；審查歷時約 13 個月。本機 PDF 沒有印「線上發表」日期，檔案建立時間為 2023-11-06、修改 2023-11-07（`pdfinfo`） |
| 通訊作者 | Hsueh-Cheng Chiang（chianghc@mail.ncku.edu.tw）。PDF 只有英文名 |
| 作者 | 共 10 人：Chih-Ming Wang、Chun-Yuan Wu、Chen-En Lin、Ming-Chi Hsu、Jing-Chun Lin、Chuan-Chin Huang、Ting-Yu Lien、Hsin-Kai Lin、Ting-Wei Chang、Hsueh-Cheng Chiang。PDF 沒有標共同第一作者。作者貢獻欄寫 C.Wa. 與 C.Wu. 設計並執行實驗、分析資料，其餘七人執行實驗，H.C. 設計與督導實驗並撰稿。與本庫有關的作者：無（但致謝欄提到 Ann-Shyn Chiang 提供 DAL-Gal4 等品系，見下方引言塊） |
| 機構 | 四個單位，全在台灣：1 國立成功大學醫學院基礎醫學研究所（台南）；2 國立清華大學腦科學研究中心（新竹）；3 國立成功大學醫學系；4 國立成功大學醫學院藥理學科 |
| 資料庫 | 無新建資料庫。論文附 Source Data 檔（原始數值），本庫未下載查核 |
| 補充資料 | 補充圖 1–7（Supplementary Fig. 1–7），**本庫已自出版社取得並逐張看過**（10 頁 PDF，含圖與圖說）。另有 Reporting Summary 與 Source Data，本庫未取得。論文全篇沒有補充表 |
| 編輯／審查 | *Nature Communications* 的同儕審查，審查人匿名（PDF 寫 anonymous reviewers），審查報告未隨 PDF 附上 |

> 與本庫有關的作者：無。致謝欄感謝 Ann-Shyn Chiang（江安世）、Sue-Wei Lin、Chia-Lin Wu 與 Bloomington、VDRC 提供品系，其中 DAL-Gal4 來自 Ann-Shyn Chiang 實驗室；本篇的第二單位國立清華大學腦科學研究中心即該實驗室所在。**這是致謝與品系來源，不是作者身分。**
>
> **本篇為 Creative Commons Attribution 4.0（CC BY 4.0）開放取用**（PDF 末頁版權欄：This article is licensed under a Creative Commons Attribution 4.0 International License），圖片可在標明出處的條件下自由使用與散布。本庫仍依規定只給全文連結、不放 PDF；每張圖下方標明出處與授權。

---

## 為什麼重要

> 本節說的是這篇論文在本知識庫裡的位置。**完全不熟果蠅嗅覺學習的讀者請先看「科普文」一節**。本頁的兩個標記先交代：像 [[e-kenyon-cell]] 這樣的雙中括號是指向本庫另一頁的內部連結；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據；「？待查」是值得查證但目前沒有來源可以回答的事，標了就先不填。

**先把本頁反覆出現的四個詞固定下來。** **一次訓練**（one-cycle／one-trial conditioning）＝一個氣味配上一連串電擊，只做一輪；本篇的電擊是 90 V。**輕度再訓練**（mild retraining）＝八天後再做一次同樣的流程，但電擊降到 30 V；本篇把「輕度再訓練加上測驗」合稱**提取階段**。**細胞記憶痕跡**（cellular memory trace）＝在顯微鏡下看到的、受訓氣味引發的鈣訊號高於另一個氣味；它是一個成像上的差值，不是行為。**忘掉的記憶**（forgotten memory）是本篇自創的用語，專指「一次訓練寫下、幾小時後在行為上已經測不到、但經過輕度再訓練又被叫回來的那筆記憶」。

**本篇的核心主張只有一句：行為上測不到，不等於腦裡沒有。** 一次 90 V 訓練寫下的嫌惡記憶，照傳統作法在 24 小時後就測不到了；本篇在第八天給一次 30 V 的輕度再訓練，果蠅又開始躲原本那個氣味，而沒有受過 90 V 訓練的果蠅光靠 30 V 學不出這個分數。作者據此主張那筆記憶一直存在 α/β 類 Kenyon 細胞（KCαβ）裡，只是平常讀不出來。

**這件事為什麼對本庫重要，要分兩層講。**

第一層是**本庫原本沒有「遺忘」這條線的一手資料**。庫裡談記憶消失的來源有三種講法：[[s-huang-2024-dopamine-memory-dynamics]] 量到 MBON-γ1pedc>α/β 的改變一小時內消失、MBON-α3 的改變撐過 24 小時，講的是痕跡本身的衰退快慢；[[s-yan-2026-pam-dpm-sleep-ltm]] 把訓練後一小時的 PAM-α1 操作標為「遺忘」，但那一組同時改了時長與時點，本庫已就地提醒；[[s-felsenberg-2017-re-evaluation]] 與 [[s-felsenberg-2018-memory-extinction]] 處理的是記憶被**改寫**（消退與再鞏固），不是記憶自己淡掉。**三者都沒有問「淡掉之後還在不在」。** 本篇是本庫第一篇正面檢驗「測不到的記憶是不是還存著」的來源。

第二層是**它給 PPL1-α3 加上一個新角色，而這個角色和本庫已有的兩筆資料方向一致**。[[s-takemura-2017-alpha-lobe-connectome]] 在測驗時活化 PPL1-α3，一天的嫌惡記憶表現變弱；本篇反過來，在輕度再訓練時阻斷 PPL1-α3 的輸出，分數反而從約 34 升到約 50（圖 6a）。一個加、一個減，方向相合：**這一型多巴胺神經元在提取端是踩煞車的。** 本庫因此把「DAN 只負責寫入」這個直覺再往後推一格——它也管讀出（見 [[t-mbon-dan-feedback]]）。

**接著是最需要警覺的一點，本頁其餘每一句的份量都由它決定。** 本篇的因果主張幾乎全部來自**阻斷輸出之後行為分數的變化**（溫度敏感的 shibire，見 [[e-shibire-ts]]），而成像只用來佐證「痕跡在不在」。論文提出的機制——PPL1-α3 放出多巴胺、經由 Dop1R2 削弱 KCαβ 與 MBON-α3 之間的連結——**全篇沒有任何一項直接量測**：沒有量過 PPL1-α3 的活動（本篇唯一對它做的事是阻斷），沒有量過 KCαβ→MBON-α3 的突觸強度，也沒有操作 Dop1R2（本篇只用了 Dop1R1 的 RNAi，而且結論是它不參與提取）。作者自己在討論裡寫得很清楚：「我們沒有直接證據顯示 dop1R2 的參與」。**所以圖 8 那張總結圖是假說，不是結論。**

另外兩個限制影響的是「測不到」那一側。其一，本篇的陰性結果全部沒有檢力分析（power analysis），行為實驗每組多半 N ＝ 5–7（N 的定義隨圖而變，見專業文「本頁用語」），所以「沒有差別」與「差別小到驗不出來」分不開。其二，**輕度再訓練本身也是一次聯結訓練**，作者花了五項對照論證它只是「提醒」而不是「重學」（見專業文 3.1），這五項對照是本篇最關鍵的一段；若它們不成立，全篇的解釋就要換成「30 V 在受過訓的果蠅身上學得比較快」。本庫判斷這五項對照相當完整，但其中「反向輕度再訓練學不出東西」那一項（圖 1c）只有一組 n ＝ 6，是整條論證最薄的一環。

本篇也給本庫帶來一條新的跨來源矛盾（見 [[syn-contradictions]] 1.21）：MBON-α3 在嫌惡訓練後對 CS+ 的反應是變強還是變弱，本篇（鈣訊號、一次訓練、3–4 小時）與 [[s-huang-2024-dopamine-memory-dynamics]]（電壓訊號、六回合訓練、24 小時）方向相反。兩篇的讀數、訓練與時間點都不同，本庫不裁決。

---

## 論文摘要（原文與中譯）

> Inaccessibility of stored memory in ensemble cells through the forgetting process causes animals to be unable to respond to natural recalling cues. While accumulating evidence has demonstrated that reactivating memory-stored cells can switch cells from an inaccessible state to an accessible form and lead to recall of previously learned information, the underlying cellular and molecular mechanisms remain elusive. The current study used *Drosophila* as a model to demonstrate that the memory of one-trial aversive olfactory conditioning, although inaccessible within a few hours after learning, is stored in KCαβ and retrievable after mild retraining. One-trial aversive conditioning triggers protein synthesis to form a long-lasting cellular memory trace, approximately 20 days, via creb in KCαβ, and a transient cellular memory trace, approximately one day, via orb in MBON-α3. PPL1-α3 negatively regulates forgotten one-trial conditioning memory retrieval. The current study demonstrated that KCαβ, PPL1-α3, and MBON-α3 collaboratively regulate the formation of forgotten one-cycle aversive conditioning memory formation and retrieval.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 儲存在神經元群體中的記憶因遺忘過程而變得無法取用，使動物無法對自然的回憶線索做出反應。雖然累積的證據顯示，重新活化儲存記憶的細胞可以把細胞從無法取用的狀態切換為可取用的形式，並導致先前習得資訊的回憶，其背後的細胞與分子機制仍不清楚。本研究以果蠅為模式，證明一次嫌惡嗅覺制約的記憶雖然在學習後數小時內即無法取用，卻儲存在 KCαβ 中，並可在輕度再訓練之後被提取。一次嫌惡制約觸發蛋白質合成，經由 KCαβ 中的 *creb* 形成一個持續約 20 天的長時細胞記憶痕跡，並經由 MBON-α3 中的 *orb* 形成一個持續約一天的短暫細胞記憶痕跡。PPL1-α3 負向調控已遺忘的一次制約記憶之提取。本研究證明 KCαβ、PPL1-α3 與 MBON-α3 共同調控已遺忘的一次嫌惡制約記憶的形成與提取。

> ⚠️ **摘要的兩個「約」都比資料走得遠。** 「約 20 天」的痕跡：本篇最長在**第 8 天**量到痕跡（圖 1e），而**第 20 天量到的是「沒有痕跡」**（圖 7f，p ＝ 0.8426）——20 天是痕跡消失的時間點，不是它持續的長度。「約一天」的 MBON-α3 痕跡：訓練後 3–4 小時量到（圖 5d），24 小時後量不到（補充圖 5c，p ＝ 0.1621），所以它撐不到一天。兩句都屬單篇自身不一致（摘要 vs 圖），本頁就地標記，不需裁決。

---

## 科普文

想像你家書架上有一本書，你幾個月沒碰了。有人問起書裡的內容，你一個字也想不起來——但書還在架上，紙上的字一個都沒少。**「想不起來」和「書被丟掉了」是兩件完全不同的事**，而從外面看，兩者一模一樣：你都答不出來。

記憶研究長年卡在同一個地方。測驗一隻動物記不記得，唯一的辦法是給牠當初的線索，看牠有沒有反應。沒有反應，就記成「忘了」。但這個測法分不出「痕跡被抹掉」和「痕跡還在、只是讀不出來」。這篇論文做的事，就是在果蠅身上把這兩種情況分開。

### 難題：怎麼證明一筆測不到的記憶還在

果蠅的嗅覺學習是一套用了幾十年的標準流程：把一群果蠅放進管子，先聞 A 氣味，同時給牠們電擊；再聞 B 氣味，不給電擊。之後讓牠們在 A、B 之間選邊，怕 A 的比例越高，分數越高。這個分數叫**表現指數**（performance index，PI），詳見 [[c-performance-index]]。

只訓練一輪的話，這筆記憶公認在 24 小時內就沒了——第二天測，果蠅在兩個氣味之間五五分。問題是：那筆記憶真的被腦子清掉了嗎？

作者的作法是一個很簡單的巧思：**第八天，再給一次同樣的訓練，但把電擊降到幾乎學不會的強度**（從 90 V 降到 30 V）。如果記憶真的被清掉了，這麼弱的訓練應該什麼也教不會；如果記憶還在、只是讀不出來，那這一點微弱的刺激就有機會把它叫出來。

結果是後者。受過 90 V 訓練的果蠅，在接受 30 V 的輕度再訓練後，分數回到約 23；只接受 30 V、沒有前科的果蠅，分數接近 0。**一筆「已經不存在」的記憶，被一次弱到學不會的訓練叫了回來。**

作者接著把這條時間線拉長：第 2 天、第 6 天、第 8 天都叫得回來，**第 20 天叫不回來了**。所以不是永遠都在——它真的會消失，只是比行為測出來的時間晚得多。

**結論一句話：果蠅「忘掉」的那一刻，記憶還在腦裡；真正消失是十幾天以後的事。**

### 解法：記憶放在哪一群細胞裡

果蠅腦中負責嗅覺學習的構造叫**蕈狀體**（mushroom body，MB），它由數千顆 **Kenyon 細胞**（KC）組成，這些細胞依形狀分成三類，名字叫 γ、α′/β′、α/β。

作者用一種可以「隨時關掉某群神經元」的工具（詳見下節），一類一類地關，看哪一類關掉之後記憶叫不回來。答案是 **α/β 這一類**：關掉它，輕度再訓練再怎麼做，果蠅都想不起來。

更直接的證據來自顯微鏡。作者打開果蠅的頭殼，讓神經元在活躍時發光，然後在訓練後第八天給牠聞兩個氣味。結果是：**在 α/β 細胞末端一個叫 α3 的小區域，受訓氣味引起的光訊號明顯比另一個氣味強**——而這時候果蠅的行為已經完全看不出牠記得任何事。腦裡的痕跡和行為對不上，這就是「書還在架上」的直接畫面。

**結論一句話：那本書放在 α/β 類 Kenyon 細胞的 α3 區。**

### 那誰是壞掉的索引

如果記憶在，讀不出來的原因是什麼？作者的答案是一群**多巴胺神經元**裡的某一型，編號 PPL1-α3，它正好把末梢伸進同一個 α3 區。

這裡出現全篇最漂亮的一個實驗。作者在輕度再訓練的那幾分鐘，把 PPL1-α3 的輸出關掉——**果蠅的分數不但沒掉，反而從約 34 衝到約 50**，比不關的時候還高。換句話說，這一型神經元平常在壓著記憶不讓它出來；把壓的人請走，記憶自己就冒出來了。

這和本庫另一篇論文（[[s-takemura-2017-alpha-lobe-connectome]]）的結果剛好對稱：那篇在測驗時**活化** PPL1-α3，果蠅的記憶表現**變弱**。一邊加、一邊減，指向同一件事。

但同一型神經元在更早的階段做的是相反的事：訓練當下與訓練後三小時內把它關掉，八天後就什麼也叫不回來了。**同一群細胞，早期是建檔的人，後期是鎖檔的人。**

### 代價：這套解釋有哪些地方是推出來的

有三件事必須講清楚，否則讀者會把假說當成結論。

**第一，「壓著記憶」這件事沒有被直接量過。** 全篇沒有記錄過 PPL1-α3 的活動，也沒有量過它和 Kenyon 細胞之間的連結強度。作者提出的分子途徑（多巴胺經由一種叫 Dop1R2 的受體削弱連結）在本篇裡一次也沒有被操作過；他們自己也寫明「沒有直接證據」。論文最後那張總結圖（圖 8）畫得很完整，但那是把本篇的行為結果加上別人的分子結果拼起來的圖，不是本篇量出來的。

**第二，輕度再訓練本身也是一次學習。** 這是整篇最容易被質疑的地方：30 V 的訓練雖然弱，畢竟還是氣味配電擊。作者為此做了五組對照——只給 30 V 訓練而沒有前科、把兩個氣味對調、只給氣味或只給電擊、把提取必需的細胞關掉、把形成新聯結需要的多巴胺受體關掉——結論都支持「這是提醒，不是重學」。五組的細節與各自的強弱見專業文 3.1 的表（**那張表是本頁重新分組的，與論文自己的編號不同**）。這段論證做得相當完整，但其中「把氣味對調就學不出東西」那一組只有六個批次，是這條鏈上最薄的一環。

**第三，「沒有差別」的實驗佔了很大比例，而本篇沒有報告檢力。** 很多結論的形式是「關掉某某之後記憶正常」，每組通常只有五到七個批次。樣本這麼小的時候，「沒有差別」和「差別小到驗不出來」在資料上長得一樣。

### 最後一段，留給最容易被誤讀的一點

這篇論文**沒有**證明果蠅的遺忘是「索引壞掉」而不是「內容被刪」。它證明的是：在這一套特定的流程下（一次 90 V 訓練、八天後 30 V 再訓練），有一筆行為上測不到的記憶可以被叫回來，而且腦裡量得到對應的痕跡。至於日常所說的遺忘是不是都是這種形式，本篇答不出來——它甚至在同一篇裡給出了反例：**第 20 天那筆記憶是真的沒了，痕跡和行為一起消失。** 這是一篇關於「遺忘有一段可逆的窗口」的論文，不是一篇關於「遺忘都是可逆的」的論文。

---

## 專業文

### 本頁用語

| 詞 | 本頁的用法 |
|---|---|
| 一次訓練（90 V-training） | 一個訓練循環：CS+ 氣味 60 秒、期間 12 下 1.5 秒的 90 V 直流電擊，接 45 秒空氣，再接 CS− 氣味。本篇全部的「初始學習」都是這個 |
| 輕度再訓練（mild retraining） | 同樣流程但電擊為 30 V。預設在 90 V 訓練後**第 8 天**做 |
| 提取階段（fm-retrieval phase） | 本篇的合稱：輕度再訓練 ＋ 緊接的測驗。**要注意它包含兩段**，作者在圖 6 才把兩段拆開（「retraining phase」與「retrieval phase」） |
| 忘掉的記憶（forgotten memory） | 本篇自創用語，指「一次 90 V 訓練寫下、在行為上已測不到、但經輕度再訓練叫回來的記憶」。**不是一個獨立的記憶種類，是一個操作型定義** |
| 細胞記憶痕跡（cellular memory trace） | 成像讀數：同一隻果蠅對 CS+ 與 CS− 的鈣訊號（ΔF/F₀）差異顯著。本篇一律用配對 t 檢定比較同組內的 CS+ 與 CS− |
| PI | 本篇寫 one-half performance index ＝（選 CS− 的隻數 − 選 CS+ 的隻數）÷ 總隻數；最終 PI 為兩個互補實驗（兩種氣味各當一次 CS+）的平均。**圖上的數值以 0–60 的尺度呈現**（即百分點），與本庫多數來源用 0–1 的尺度不同，引用時要換算（見 [[c-performance-index]]） |
| N | **定義隨圖而變**：行為實驗的 N ＝ 訓練與測驗的果蠅批次數；成像實驗的 N ＝ 記錄到的果蠅隻數。圖 5、圖 6、圖 7 與補充圖 5 的圖說明文點出這件事，其餘各圖沒有說明，本頁依同一慣例理解（※ 推論） |
| KCαβ／KCα′β′／KCγ | 三類 Kenyon 細胞。本篇分別用 VT49246-Gal4、VT30604-Gal4、R16A06-Gal4 驅動 |
| ASM／ARM | 麻醉敏感記憶（anesthesia-sensitive memory）／麻醉抗性記憶（anesthesia-resistant memory）。操作上以冷休克區分：訓練後給 2 分鐘冰水，被冷休克消掉的是 ASM，剩下的是 ARM |

### 一、概述

**主要問題：** 一次嫌惡制約寫下的記憶在行為上消失之後，它還存在腦裡嗎？若還在，存在哪些細胞、靠什麼分子維持、又是什麼東西讓它讀不出來？

**重要性：** 「遺忘是儲存失敗還是提取失敗」是記憶研究的老問題。哺乳類這一側近十年已有答案的雛形——以光遺傳重新活化印痕細胞（engram cells），可以在失憶的小鼠身上喚回凍結反應（論文引 Ryan 2015、Roy 2016）。但哺乳類的作法依賴立即早期基因（IEG）標記活化過的細胞，而論文引述的近期研究指出 IEG 標不到全部的印痕細胞（Nambu 2022、Lee 2021）。果蠅的優勢是可以指名特定幾型神經元、不必依賴標記法。

**發表當時的領域現狀（2023）：** 果蠅嗅覺記憶的分期（STM／MTM／LTM）與其分子依賴已經建立（Tully & Quinn 1985、Tully 1994、Margulies 2005）；主動遺忘由 Rac1（Shuai 2010）與 cdc42（Zhang 2016）調控，多巴胺也被證明同時參與學習與遺忘（Berry 2012）；α/β 類 KC 被認為負責長期記憶的提取（Krashes 2007、Cervantes-Sandoval 2013、Blum 2009）。**但「一次訓練的記憶在測不到之後還在不在」沒有人做過。** 本篇填的是這一格。

### 二、方法

```mermaid
flowchart TD
  A["一次訓練（90 V）<br/>12×1.5 s 直流脈衝，CS+ 60 s<br/>約 60–100 隻、羽化後 2 日齡"] --> B["等待 8 天<br/>（22 °C 為主；溫度操作時 30 °C）"]
  B --> C["輕度再訓練（30 V）<br/>流程同上，電擊降低"]
  C --> D["T 迷宮測驗 2 分鐘<br/>PI ＝（選 CS− − 選 CS+）÷ 總數"]
  B --> E["活體鈣成像<br/>GCaMP7f、40× 水鏡、488 nm 6%<br/>5 Hz；20 s 空氣→10 s CS+→30 s 空氣→10 s CS−→10 s 空氣"]
  C --> E
```

**行為。** T 迷宮（見 [[e-t-maze]]），氣味為 3-辛醇（OCT）與 4-甲基環己醇（MCH），22 °C 恆溫、70% 相對濕度、暗紅光。每個實驗的 PI 是兩個互補實驗的平均。干擾實驗另用一對新氣味（乙酸乙酯與乙酸異戊酯），在初始學習後 1.5 小時給予。

**神經元操作。** 主要工具是溫度敏感的 shibire（shi^ts^，見 [[e-shibire-ts]]）：升到 30 °C 時突觸小泡回收受阻，輸出被阻斷；本篇把果蠅在限制溫度下的時間窗設計成四種（只在 90 V 訓練時、訓練時加訓練後 3 小時、只在提取階段、提取階段再細分再訓練段與測驗段），這是本篇最核心的設計（對照 [[c-acquisition-vs-retrieval]]）。蛋白質合成以兩種方式阻斷：全身餵食 35 mM 環己醯亞胺（CHX，溶於 5% 葡萄糖），或以溫度依賴的核糖體毒素 Ricin^CS^ 在指定細胞中表現（30 °C，訓練前 12 小時到訓練後 24 小時）。轉錄以放線菌素 D（5 µg/ml）阻斷。新合成蛋白質以餵食 600 µM 嘌呤黴素（puromycin）＋抗嘌呤黴素抗體的西方墨點法偵測（每樣本 10 顆頭）。基因剔除以 RNAi ＋ Gal80^ts^ 限制在成蟲期（見 [[e-gal80ts]]）。

**成像。** 20×UAS-jGCaMP7f（見 [[e-gcamp]]），上置式顯微鏡、40× 水浸物鏡、488 nm 激發（強度 6%）、5 Hz、Fiji 的 TrakEM2 做影像對位、ROI 手動劃定、以鄰近同大小的背景區正規化，F₀ 取氣味前 5 秒的平均。KC 成像（VT49246）bin ＝ 1、曝光 19 ms；MBON-α3（G0239）與 PPL1-α3（MB630B）bin ＝ 4、曝光 50 ms。

> **一個方法上的落差：本篇列了 MB630B > GCaMP7f 的成像參數，但全篇沒有任何一張 PPL1-α3 的鈣成像結果。** 本頁對正文、八張主圖與七張補充圖的圖說都搜過「PPL1」與「MB630B」，出現的全是行為實驗。※ 推論：這組參數可能是做了而未報告，或是方法節沿用自其他稿件；論文沒有說明。這一點直接關係到本篇機制主張的可檢驗性（見第五節第 1 條）。

**統計。** 兩組比較用未配對 t 檢定（雙尾），多組用單因子 ANOVA ＋ Dunnett 事後檢定，同組內 CS+ 與 CS− 的比較用配對 t 檢定（雙尾）。GraphPad Prism 6.0。誤差一律為平均 ± SEM。

### 三、結果

#### 3.1 記憶在第 8 天仍可被叫回來，而且叫回來的不是新記憶（圖 1、補充圖 1）

一次 90 V 訓練後，輕度再訓練可在第 2、6、8 天把記憶叫回來（PI 約 19、24.5、23；對應的 unpaired 對照約 4、9、4），**第 20 天不行**（約 2 對 −2，p ＝ 0.2379）。沒有輕度再訓練的話，第 2 天就測不到記憶（圖 1b 的「2 days memory」組約 0）。

**五項對照撐起「這是提醒而不是重學」這個主張，本頁逐項列出，因為全篇其餘的解釋都建立在它們之上。**

> **這張表是本頁重新分組的。** 論文自己編號的五項是：(1) 只給 30 V、(2) 反向再訓練、(3) 三類 KC 的 shi^ts^ 實驗加上「30 V 的電反應在受訓與非配對果蠅之間相同」（補充圖 1f）、(4) Dop1R1、(5) 鈣成像（圖 1e）。本頁把成像另外放在本節末段處理，並把「只給單一成分」（補充圖 1b）單獨列為一項。

| # | 對照 | 結果 | 本頁評價 |
|---|---|---|---|
| 1 | 只給 30 V 訓練（無前科） | 分數接近 0 或很低（補充圖 1c：受訓組約 23，unpaired 與 naïve 各約 7、5，p ＝ 0.0045、0.0022） | 強。直接排除「30 V 自己教得會」 |
| 2 | 反向輕度再訓練（把 CS+ 與 CS− 對調） | 沒有記憶表現（圖 1c，p ＝ 0.3948，n ＝ 6） | **最關鍵也最薄的一項**。若 30 V 真的在教，對調後應該學到相反的偏好；資料看不到。但只有一組 n ＝ 6，而且是陰性結果 |
| 3 | 只給 CS+、只給 CS−、或只給 30 V 電擊 | 都叫不回記憶（補充圖 1b，三個 p 值 0.8034、0.5766、0.8211，N ＝ 5） | 中等。排除單一成分的提醒效果 |
| 4 | 阻斷 KCαβ 的輸出 | 提取失敗（圖 1d 右，p ＝ 0.5756 對 unpaired 無差異） | 強。配合「KCαβ 負責長期記憶提取」的既有文獻，指向提取而非獲得 |
| 5 | 在 KCγ 中剔除 Dop1R1（CS–US 聯結所需） | **不影響**提取（補充圖 1h，三組 p ＝ 0.0433、0.0022、0.001，均仍有記憶） | 中等。**另一組實驗以泛神經元驅動（elav）剔除同一個受體，3 分鐘記憶確實受損**（補充圖 1g，p ＝ 0.0408）——兩組的驅動範圍不同：泛神經元剔除傷得到新學習，KCγ 專一剔除卻不傷這裡的提取，支持「沒有形成新聯結」 |

成像面的證據是圖 1e：第 8 天、沒有輕度再訓練的情況下，KCαβ 的 α3 區對 CS+ 的 ΔF/F₀ 約 0.055、CS− 約 −0.025（N ＝ 11，p ＝ 0.0005），unpaired 組無差異（N ＝ 9，p ＝ 0.1491）。萼部（calyx）沒有這個差異（補充圖 1j，p ＝ 0.1099），對調氣味後結果重現（補充圖 1k，p ＝ 0.0390）。

> **本篇自己點名的跨篇差異：** 作者寫道，Yu et al. 2006 在 24 小時後看不到 CS+／CS− 的鈣訊號差異，與本篇「α 分支有長期痕跡」不同，可能來自 GCaMP 的靈敏度、版本、Gal4 品系與協定差異。**Yu 2006 不在本庫內，所以這不是本庫的跨來源矛盾**，只是本篇自陳的文獻差異。

#### 3.2 形成期需要一整串細胞，而且各自的時間窗不同（圖 2、補充圖 2）

把 shi^ts^ 的升溫窗設在不同階段，得到一張分工表：

| 細胞（驅動品系） | 只在 90 V 訓練時阻斷 | 訓練時 ＋ 訓練後 3 小時 | 只在提取階段阻斷（＝再訓練段 ＋ 測驗段，兩段都阻斷） |
|---|---|---|---|
| KCγ（R16A06） | 受損（圖 2a，p ＝ 0.0416） | 受損更重（圖 2b，p ＝ 0.0001） | 不受影響（圖 1d 左） |
| KCαβ（VT49246） | 受損（圖 2a，p ＝ 0.0098） | 受損更重（圖 2b，p ＝ 0.0002） | 受損（圖 1d 右） |
| KCα′β′（VT30604） | 不受影響（圖 2a） | ？本篇未單獨報告 | 不受影響（圖 1d 中） |
| PPL1-α3（MB630B） | 不受影響（圖 2a） | 受損（圖 2d，p ＝ 0.0386） | **阻斷反而提高分數**（圖 6a） |
| MBON-α3（G0239／MB082C） | 不受影響（圖 2a 的 G0239） | 受損（圖 2e，p ＝ 0.0006、<0.0001） | 受損（圖 2g 的 MB082C，p ＝ 0.0264；補充圖 2c、2d） |
| MBON-γ1pedc>α/β（MB112C） | ？本篇未單獨報告 | 受損（圖 2f，p ＝ 0.0011、0.0003） | ？本篇未單獨報告 |
| PPL1 全體（MB504B） | — | 受損（補充圖 2b，p ＝ 0.0468） | — |
| PAM 群（R58E02） | — | 不受影響（補充圖 2b） | — |

> 表內「？本篇未單獨報告」是本頁核對正文、圖與補充圖說之後的判斷，不是論文的陳述。查法：對 `text.txt` 與補充圖說搜 `MB112C`、`VT30604`，MB112C 只出現在圖 2f 與材料表，VT30604 只出現在圖 1d、圖 2a、圖 3c。

圖 2c 是這一段唯一的成像：訓練早期阻斷 KCγ 之後，第 8 天在 KCαβ 的 α3 區**量不到痕跡**（p ＝ 0.1994），不阻斷的對照量得到（p ＝ 0.0193，N ＝ 7）。**這是本篇唯一一次把「上游細胞的活動」與「下游細胞的痕跡」接起來的實驗**，份量重於它在論文中的篇幅。

作者在這裡下了一個與既有文獻不同的判斷：**KCαβ 在獲得期就需要**，而過去認為它只負責提取。本篇自己的措辭是「unexpected」。本頁補一句比較：[[c-acquisition-vs-retrieval]] 收的 Vogt 2014 也發現標記範圍較大的 KC 品系在獲得與提取兩段都必要，所以「KCαβ 只管提取」在本庫內本來就不是乾淨的結論。

#### 3.3 形成這筆記憶需要新合成的蛋白質（圖 3、補充圖 3）

全身餵 CHX（訓練前 12 小時到訓練後 24 小時），三天後的輕度再訓練叫不回記憶（圖 3a，p ＝ 0.0009、0.0048）。訓練後 24 小時的嘌呤黴素訊號上升（補充圖 3a，N ＝ 4，p ＝ 0.0005），顯示訓練確實提高了蛋白質合成。

以 Ricin^CS^ 在指定細胞中阻斷合成，掃過 **23 條驅動品系、共 24 條次**（圖 3b–e 合計；本頁逐根柱子數過：b 五根、c 十根、d 九根、e 四根，各圖的第一根都是只帶 Ricin^CS^ 的對照 ×，扣掉這四根得 24 條次，其中 MB011B 在 d、e 各測一次，所以不重複的品系是 23 條）：只有 **VT49246（KCαβ）** 與 **MB082C（MBON-α3）** 兩條造成失敗（圖 3c p ＝ 0.0015；圖 3e p 值見圖），其餘 **21 條都不受影響**。不受影響的包括橢圓體（ellipsoid body）、投射神經元（GH146）、膠細胞（repo）、KCγ、KCα′β′，以及 d、e 兩格合計十一條 MBON 品系（依圖內的品系對照表，這些品系涵蓋十型以上的 MBON，因為 MB011B 與 MB434B 各標兩型）。DAL 神經元也不受影響（補充圖 3b）——這一點與長期記憶文獻（Chen 2012）形成對比：**本篇的「忘掉的記憶」不走 DAL 這條長期記憶路徑。**

分子面分成兩條：
- **crebB 在 KCαβ 中必需**：泛神經元剔除 crebB（非 crebA）破壞提取（補充圖 3c，p ＝ 0.0001、0.0005）；限定在 KCαβ 剔除也破壞（圖 3f，p ＝ 0.0001、0.0003），限定在 MBON-α3 則不破壞（補充圖 3d）。CRE 報導系統顯示訓練後 24 小時 α3 區的 RFP 訊號增加（補充圖 3e，N ＝ 9，p ＝ 0.0008）。
- **orb 在 MBON-α3 中必需**：兩條獨立的 orb RNAi 在 MB082C 驅動下都破壞提取（圖 3g，p ＝ 0.0001、0.0011）。

> ⚠️ **單篇自身不一致（圖內標題 vs 方法節）：** 圖 2c 的格內標題寫「R16A06 > shi^ts^, VT49246 > **GCaMP6s**」，但方法節與全篇其餘成像用的都是 20×UAS-**jGCaMP7f**。論文沒有說明這一格為什麼用不同的感測器，也沒有說是筆誤。

> ⚠️ **單篇自身不一致（圖說 vs 方法節）：** 方法節寫「兩組之間的比較以未配對 t 檢定」，但圖 5f 與補充圖 1b、1c、1d、1e、1f、1h 的圖說把「受訓組 vs 非配對組」這種**獨立兩組**的比較寫成 **paired t-test**。兩種檢定的前提不同，論文沒有說明。

> ⚠️ **單篇自身不一致（圖說 vs 正文）：** 圖 3 的圖說寫「Disruption of forgotten memory was found only in VT29246-Gal4>Ricin^cs^ and MB082C-Gal4>Ricin^cs^」，品系編號 **VT29246** 與正文、材料表的 **VT49246** 差一位數。依全篇其餘出現處，正確者為 VT49246。
>
> ⚠️ **補充圖 3c 的圖說有兩處寫錯**：寫成「Elav-Gal4>ricin^cs^ flies」但該實驗用的是 CrebB RNAi（不是 Ricin）；且「Knocked down CrebB but CrebA」依結果應為「but not CrebA」。

#### 3.4 被叫回來的是麻醉敏感記憶（ASM）那一支（圖 4、補充圖 4）

先交代被排除掉的那一條路：***amnesiac*（amn）不是這筆記憶所需。** 在成蟲 KCαβ 中剔除 *amn* 不影響提取（補充圖 4a，N ＝ 3——全篇樣本最小的一組），而同樣的 RNAi 在全蕈狀體驅動下確實減少 3 小時記憶（補充圖 4b，p ＝ 0.0231）。作者據此主張 *amn* 管的是 3 小時記憶的**提取**，不是儲存與形成。

訓練後 30–40 分鐘給 2 分鐘冷休克，第 8 天叫不回記憶（圖 4a，p ＝ 0.0376）；訓練後 2 小時給冷休克，第 8 天的 α3 痕跡也消失（圖 4b，p ＝ 0.2456，對照 p ＝ 0.0002）。另一側，破壞 ARM 的兩種手段都**不**影響這筆記憶：在蕈狀體神經元中剔除 *radish*（圖 4c）與章魚胺受體 OCTβ2R（補充圖 4c）。作者另外確認 *radish* RNAi 確實減少 ARM（圖 4d，p ＝ 0.0127）。

Rac1 與 cdc42 的對照給出一個有意思的不對稱：**過表現 Rac1^V12^（破壞 ASM）會毀掉這筆記憶**（圖 4e，p ＝ 0.6874 對 unpaired 無差異），而**過表現 cdc42^V12^（破壞 ARM 維持）反而讓分數更高**（圖 4f，約 50 對 27／34，p 值見圖）。作者據此主張 ARM 與這筆記憶之間存在競爭。

> ⚠️ **單篇自身不一致（正文語意殘缺）：** 正文寫「Overexpression of Rac1 V12 was observed during 90V-training but not after inhibition of forgotten memory」，句子缺了動詞對象；依圖 4e 與補充圖 4d，意思應為「訓練前表現 Rac1^V12^ 會破壞這筆記憶，提取前才表現則不會」。

> **本頁計算：論文沒有把「ARM 競爭」這個主張量化。** 圖 4f 的增幅（約 +16 到 +23 個 PI 點）與圖 6a 阻斷 PPL1-α3 的增幅（約 +16 到 +19 個 PI 點，見 3.5）在數量上相當。論文沒有並列這兩個數字，也沒有檢驗兩種增強是否互相獨立。若兩者是同一條路徑的兩個入口，本篇的兩個「增強」結果就不是互相獨立的證據（※ 推論，依據是兩組圖的柱高，判讀誤差約 ±2 個 PI 點）。

#### 3.5 PPL1-α3 在提取端是負向的，而且只在「再訓練」那一段（圖 6、補充圖 6、補充圖 7）

在輕度再訓練期間阻斷 PPL1-α3（MB630B > shi^ts^），分數由兩個對照的約 35、31 升到約 50（圖 6a，p ＝ 0.001、0.0001）；第二條 PPL1-α3 品系 MB060B 重現這個結果（補充圖 6，p ＝ 0.0095、0.0040）。

接著作者把提取階段拆成「再訓練段」與「測驗段」：

| 阻斷的段落 | PPL1-α3（MB630B） | KCαβ（VT49246） | MBON-α3（G0239） |
|---|---|---|---|
| 只在再訓練段（圖 6b） | **提高**（約 28 對對照 19，p ＝ 0.0269） | 破壞（約 4） | 破壞（約 2） |
| 只在測驗段（圖 6c） | 無變化（約 14 對 13） | 破壞（約 2，p ＝ 0.0284） | 破壞（約 −1，p ＝ 0.0423） |

**這張拆分表是本篇對 [[c-acquisition-vs-retrieval]] 最有價值的貢獻**：同一型神經元在相隔十五分鐘的兩個段落裡，一段有作用、一段沒有。補充圖 7 確認三條品系在許可溫度下都沒有缺陷（p ＝ 0.5026、0.7624、0.6747）。

#### 3.6 兩種痕跡的時間歷程不同（圖 5、補充圖 5）

| 位置 | 訓練後 3–4 h | 9–10 h | 24 h | 8 天 | 輕度再訓練後立刻 |
|---|---|---|---|---|---|
| KCαβ 的 α3 區 | 無（p ＝ 0.3683） | **有**（p ＝ 0.0424） | 有（補充圖 5a，p ＝ 0.0292） | **有**（圖 1e，p ＝ 0.0005） | — |
| MBON-α3 | **有**（p ＝ 0.0036） | — | 無（補充圖 5c，p ＝ 0.1621） | 無（圖 5c，p ＝ 0.4782） | **有**（p ＝ 0.0005） |

MBON-α3 的痕跡在輕度再訓練後**立刻**重新出現，而 90 V 訓練後**不會**立刻出現（補充圖 5d，p ＝ 0.8974）——這組對比是作者提出「mRNA 已經備好、再訓練時就地轉譯」假說的主要依據。支持的藥理證據是：提取前 24 小時餵 CHX 會阻斷記憶（圖 5f，該組 p ＝ 0.1999 代表無記憶）並降低 MBON-α3 的反應（圖 5g，N ＝ 12，p ＝ 0.0085）；提取前 24 小時餵放線菌素 D **不**阻斷（圖 5f，p ＝ 0.0007 代表仍有記憶），但訓練前餵放線菌素 D 會阻斷（p ＝ 0.4316）。

> ⚠️ **單篇自身不一致（圖說 vs 圖與正文）：** 圖 5 的圖說寫「CHX ... but actinomycin D (act.) (5 µg/ml) 24 h before mild retraining abolished forgotten memory」，但同一圖說列出的 p 值（第三組 0.0007）與正文（「CHX but not actinomycin application during the fm-retrieval phase blocked」）都顯示**放線菌素 D 在再訓練前並未破壞記憶**。圖說的這一句與圖相反。
>
> ⚠️ 另有一處用語出入：圖 5 圖說把 Act. 註為「actin」（實為 actinomycin D）。

#### 3.7 主動遺忘（干擾）走同一條路，只是比較快（圖 7）

在初始學習後 1.5 小時用一對新氣味做干擾訓練：第 **3** 天還叫得回記憶（p ＝ 0.0003、0.0162），第 **8** 天叫不回（p ＝ 0.7805）。對應的成像：干擾後第 8 天 α3 區沒有痕跡（p ＝ 0.2192），沒有干擾的對照有（p ＝ 0.0190）。過表現 Rac1^V12^ 的果蠅在第 8 天也沒有痕跡（p ＝ 0.0681），不表現的對照有（p ＝ 0.0054）。最後，沒有任何操作的果蠅在第 **20** 天也沒有痕跡（p ＝ 0.8426）。

作者由此主張：被動遺忘（自然衰退）與主動遺忘（干擾）是**同一個過程、不同的速率**。

> ⚠️ **單篇自身不一致（討論 vs 結果）：** 討論節寫「The forgotten STM could be retrieved in passive and active forgetting, 12 days vs three days, respectively」，但**本篇沒有在第 12 天做過任何實驗**——本篇用過的間隔是訓練後第 2、3、4、5、6、8、20 天（圖 1b 的四個時間點，加上圖 3a 的 3 天、圖 4c 與補充圖 3c／4a／4c 的 4 天、補充圖 1d 老齡果蠅的 5 天）。本頁對 `text.txt` 與補充資料的文字檔都搜過 `12 day`、`12-day`，只有討論節這一處。那個「12 天」沒有對應的資料。

### 四、討論

作者的主張與本頁的評價，逐條列出。

**主張一：一次訓練的記憶儲存在 KCαβ，且在行為測不到之後仍可提取。** 證據是行為（五項對照）加成像（第 8 天的 α3 痕跡）。**本頁評價：這是本篇最硬的結論**，兩種互相獨立的讀數指向同一件事，而且有一個乾淨的時間上限（第 20 天兩種讀數一起變陰性）。主要的弱點在對照 2（反向再訓練）只有單組 n ＝ 6。

**主張二：PPL1-α3 負向調控提取。** 證據是兩條品系的阻斷實驗，加上段落拆分（只在再訓練段有效）。**本頁評價：行為證據紮實且可重複，但機制完全沒有量過。** 論文寫 PPL1-α3 放多巴胺、經 Dop1R2 削弱 KCαβ–MBON-α3 的連結，這條鏈上的三個環節（PPL1-α3 的活動、Dop1R2 的參與、突觸強度）本篇一個都沒有測。作者自陳「我們沒有直接證據顯示 dop1R2 的參與」。本庫因此把這條機制登記為空缺（見 [[syn-contradictions]] 3.35）。

**主張三：PPL1-α3 早期是形成所需、後期是提取的阻力。** 作者自己注意到這看起來矛盾，並給了兩個調和方案（早期抑制 PPL1-α3 會阻止「遺忘」啟動，所以八天後沒有「忘掉的記憶」可叫；或 PPL1-α3 為儲存所需，但作者認為不太可能）。**本頁評價：第一個方案在邏輯上自洽，但它預測「早期抑制 PPL1-α3 的果蠅應該在第 8 天不經再訓練就記得」——本篇沒有做這個檢驗。** 這是一個現成、成本不高的判別實驗。

**主張四：被動與主動遺忘是同一過程的不同速率。** 證據是兩者都破壞 α3 痕跡、兩者的可提取窗口都有限（本篇量到的是 8 天與 3 天）。**本頁評價：這是本篇推得最遠的一步。** 「同一過程」需要的是機制上的共同點，本篇提供的是兩個現象學上的相似點；而且上面已指出討論節的「12 天」沒有資料支撐。

**主張五：KCαβ 與 MBON-α3 用不同的分子途徑（creb 對 orb）。** 證據是細胞專一的 RNAi。**本頁評價：這組對比乾淨**（crebB 在 KCαβ 有效、在 MBON-α3 無效；orb 在 MBON-α3 有效），而且兩條 orb RNAi 互相印證。但「creb 支撐 20 天的痕跡」這個說法超出資料（見摘要的標記）。

### 五、問題與限制

1. **機制那一條鏈一格都沒有量過。** 全篇沒有 PPL1-α3 的活動記錄（儘管方法節列了它的成像參數）、沒有 Dop1R2 的操作、沒有突觸強度的量測。圖 8 是假說圖。
2. **陰性結果佔比高，而且論文沒有報告檢力分析。** 「阻斷或剔除某某不影響這筆記憶」至少出現在十組實驗裡：補充圖 1h（KCγ 的 Dop1R1）、3b（DAL 的蛋白質合成）、4a（KCαβ 的 *amnesiac*）、4c（蕈狀體的 OCTβ2R）、4d（提取前才表現 Rac1^V12^），圖 2a 的 KCα′β′／PPL1-α3／MBON-α3 三格、圖 3b 與 3d 的兩組篩檢、圖 4c 的 *radish*、圖 6c 的 MB630B 格。**樣本數範圍是 N ＝ 2–7，不是一致的 5–7**——最小的兩組在補充圖 4a（N ＝ 3）與補充圖 4d（N ＝ 5、2、5、3、3、3）。樣本這麼小時，「沒有差別」與「差別小到驗不出來」分不開。注意這一條講的是**統計檢力沒有被估算**，與「樣本數夠不夠大」是兩件可以分開看的事：圖 7f 的陰性結果就用了 N ＝ 18 與 15（見該圖解讀）。
3. **成像的 N 與行為的 N 不是同一種東西**（隻數對批次數），而論文只在圖 5、圖 6、圖 7 與補充圖 5 的圖說裡說明這件事，其餘各圖沒有交代。跨圖比較 N 的大小時要小心。
4. **「輕度再訓練」沒有劑量曲線。** 本篇只用了一個強度（30 V）與一個主要時間點（第 8 天）。30 V 是不是剛好落在「叫得回來但教不會」的窗口裡，論文沒有掃過。
5. **ASM／ARM 的歸屬靠的是藥理與遺傳的間接對照**，本篇沒有直接測過這筆記憶對冷休克的敏感度曲線。
6. **「忘掉的記憶」沒有與既有的記憶分期對齊。** 它需要蛋白質合成（像長期記憶），卻不需要 DAL 神經元（不像長期記憶）；它來自 ASM（像短期記憶），卻能撐到第 8 天。論文沒有說它是不是一個新的分期。
7. **本頁稽核出來、論文自己沒有處理的問題：摘要的兩個時間長度與圖相反。** 「約 20 天的長時痕跡」——第 20 天量到的是沒有痕跡；「約一天的短暫痕跡」——24 小時量到的是沒有痕跡。兩句都把「消失的時間點」寫成了「持續的長度」。這是本頁對本篇最重要的更正：**引用本篇時不要寫「KCαβ 的痕跡持續 20 天」，本篇量到的上限是 8 天。**

### 六、未來

**論文自陳的方向。** 進一步解析 cdc42 在遺忘中的角色；釐清 orb 調控 mRNA 轉譯的分子細節；把「印痕細胞異質性」的概念用在不同時間點被活化的細胞上。作者也把這條線連到病理性遺忘（自閉症、阿茲海默症）。

**本庫關注的後續。** 本篇留下三個開口，庫內已有頁面可以接手：
- **PPL1-α3 的活動從沒被量過**——[[s-huang-2024-dopamine-memory-dynamics]] 有這一型的電壓成像基線（自發約 14 次/s、單下電擊升到約 27），是現成的對照基準。若有人在「忘掉的記憶」協定下量它，本庫就能把 3.5 的行為結果接到活動上。
- **MBON-α3 的痕跡方向**——本篇（鈣、增強）與 Huang 2024（電壓、減弱）相反，見矛盾 1.21。[[e-mbon-alpha3]] 的「已知的問題」已記下這件事。
- **KCαβ 在獲得期的角色**——本篇說「出乎意料地需要」，而 [[c-acquisition-vs-retrieval]] 收的 Vogt 2014 本來就顯示大範圍 KC 品系在獲得期必要。兩者併看，「KCαβ 只管提取」這個說法在本庫內已經站不住。

**尚未被回答的。** 「忘掉的記憶」與標準的 ARM／LTM 是不是同一筆記憶的不同讀法，本篇沒有答案；而最直接的判別實驗（早期抑制 PPL1-α3 之後，第 8 天不經再訓練測一次）本篇沒有做。

---

## 圖

> 本篇主圖 8 張全部收錄。圖 1–7 直接取自 PDF 內嵌的 300 dpi 原圖，圖 8 為整頁 300 dpi 渲染後裁切；裁完逐張檢查過四個角與各分格字母完整。補充圖 1–7 本庫已取得並逐張看過，內容寫進正文，但不放圖。**柱狀圖的數值凡標「約」者為本頁從圖判讀，誤差約 ±2 個 PI 點或 ±0.01 ΔF/F₀。**

![Figure 1：一次嫌惡制約的記憶在第 8 天仍可被輕度再訓練叫回來](../../assets/wang2023-fig1.jpg)

<small>圖片出處：Wang CM, Wu CY, Lin CE et al. *Nature Communications* 14:7153 (2023)，Figure 1。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10630420/)。</small>

> **原圖說（Figure 1）：** The memory of one-cycle aversive conditioning is retrievable. **a** Experimental protocol. **b** The memory of one-cycle aversive conditioning remained retrievable after mild-stimulation, 30 V training in the pretrained group. There was no significant behavioral performance observed in the unpaired group. There was no retrieved memory found 2 days after 90 V training, 2 days memory. For the 2-day group, statistical comparison was carried out by one-way ANOVA with Dunnett's post-hoc test. N = 9, 8 and 8, p = 0.0201, 0.0057. For the other groups, statistical comparison was carried out by two-tailed unpaired t-test. N = 6 and 6, p = 0.0346 for the 6-day group. N = 8 and 8, p = 0.0006 for the 8-day group. N = 6 and 6, p = 0.2379 for the 20-day group. **c** No memory performance was found when the CS+ and CS- odors were reversed during mild retraining. N = 6 for each group. Statistical comparison was carried out by two-tailed unpaired t-test, p = 0.3948. **d** Output activity inhibition in KCαβ during the fm-retrieval phase inhibited forgotten memory. N = 6, 6, 7, 7, 6, 6; 6, 6, 6, 6, 6, 6; 6, 7, 6, 5, 7, 5. Statistical comparison was carried out by two-tailed unpaired t-test, p = 0.0022, 0.0017, 0.0012; 0.005, 0.0004, 0.0291; 0.0022, 0.0408, 0.5756 (from left to right). **e** Left: experimental setup. Right: Increased calcium signal from GCaMP7f was found during CS+ exposure in the flies 8 days after 90 V training but not 8 days after unpaired training. The gray bar represents the time of odor delivery and the area for statistical analysis. N = 11 and 9. Calcium imaging data (ΔF/F0) were evaluated by two-tailed paired t-test, p = 0.0005 and 0.1491.

**圖說中譯：** 一次嫌惡制約的記憶可被提取。(a) 實驗流程。(b) 在預先受訓組中，一次嫌惡制約的記憶在輕度刺激（30 V 訓練）之後仍可提取；非配對組沒有顯著的行為表現；90 V 訓練後 2 天（「2 days memory」組）沒有可提取的記憶。2 天組以單因子 ANOVA ＋ Dunnett 事後檢定，N ＝ 9、8、8，p ＝ 0.0201、0.0057；其餘各組以雙尾未配對 t 檢定，6 天組 N ＝ 6 與 6、p ＝ 0.0346，8 天組 N ＝ 8 與 8、p ＝ 0.0006，20 天組 N ＝ 6 與 6、p ＝ 0.2379。(c) 輕度再訓練時把 CS+ 與 CS− 對調，看不到記憶表現；每組 N ＝ 6，雙尾未配對 t 檢定，p ＝ 0.3948。(d) 在提取階段抑制 KCαβ 的輸出會阻止忘掉的記憶被提取；N 與 p 值如原文所列。(e) 左：實驗裝置。右：90 V 訓練後第 8 天，CS+ 呈現期間 GCaMP7f 的鈣訊號升高，非配對訓練後第 8 天則沒有。灰色橫槓代表氣味呈現時間，也是統計分析的區間。N ＝ 11 與 9，鈣成像資料（ΔF/F₀）以雙尾配對 t 檢定，p ＝ 0.0005 與 0.1491。

**解讀：**
- **b 圖的第三根柱子（黑色，「2 days memory」）是全篇的出發點，卻最容易被略過。** 它是「不做輕度再訓練、單純在第 2 天測」的組，值約 0。沒有它，整張圖就只是「訓練兩次的果蠅記得比較牢」。**有了它，圖的意思才變成「同一筆記憶在第 2 天測不到、第 8 天卻叫得回來」。**
- **20 天那一組是本篇最有價值的陰性結果**，因為它給了主張一個上限。但它也是全篇樣本最小的關鍵組之一（N ＝ 6 與 6），而且是陰性；若換成 N ＝ 20，結論可能改變。這一點論文沒有討論。
- **d 圖右欄最後一對柱子不是「分數變低」，而是「兩組靠在一起」。** 實驗組與 unpaired 對照都掉到約 12 與 8（p ＝ 0.5756）。判讀阻斷實驗時要看的是**配對組與非配對組的差距消失**，不是柱子的絕對高度——這一點在 d 圖左欄（KCγ）形成反例：KCγ 的阻斷組（shi^ts^ 與 R16A06 都帶）配對組仍有約 33，**掉到約 −5 的是它旁邊的非配對對照**，兩者差異顯著（p ＝ 0.0012，圖說三個 p 值由左至右對應三對柱子，0.0022 是第一對）。
- **e 圖的縱軸範圍是 −0.2 到 0.2，而效果量約 0.08。** 這在鈣成像裡是小訊號；論文用的是同隻果蠅內的配對比較（圖上每條虛線是一隻），這個設計讓小訊號仍可檢定，但也表示**不能把 CS+ 的絕對值拿去和別篇比**。
- **a 圖的流程圖用的是羽化後的天數（「X days after eclosion」），b 圖標的卻是訓練後的間隔。** 正文說「8-day interval between the 90 V training and mild retraining」，所以 b 圖的「2 days／6 days／8 days」是從訓練算起。同一張圖上出現兩種計日方式，論文沒有並列說明。
- ⚠️ **這張圖還藏著一個單篇自身不一致：** a 圖把 90 V 訓練畫在「1 days after eclosion」，方法節卻寫受訓果蠅是「2-day-old」。差一天，論文沒有解釋。

![Figure 2：形成與提取「忘掉的記憶」所需的神經迴路](../../assets/wang2023-fig2.jpg)

<small>圖片出處：Wang CM, Wu CY, Lin CE et al. *Nature Communications* 14:7153 (2023)，Figure 2。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10630420/)。</small>

> **原圖說（Figure 2）：** A neural circuit is involved in forming and retrieving forgotten memory. **a** Output activity inhibition in KCγ and KCαβ during 90 V training affected forgotten memory. N = 6 for each group. Statistical comparison was carried out by one-way ANOVA with Dunnett's post-hoc test, p = 0.0416, 0.0098. **b, d, e, f** Output activity inhibition in KCγ, KCαβ, PPL1-α3 (MB630B), MBON-γ1pedc > αβ (MB112C) and MBON-α3 (G0239) during 90 V training and 3 h after 90 V training affected forgotten memory. For b, N = 6, 6, 6, 6, 5, 5, 6, 6, 5, 5, statistical comparison was carried out by one-way ANOVA with Dunnett's post-hoc test, p = 0.0001, 0.0002. For d, N = 6 for each group, statistical comparison was carried out by two-tailed unpaired t-test, p = 0.0386. For e, N = 6 for each group, statistical comparison was carried out by two-tailed unpaired t-test, p = 0.0006, <0.0001, 0.2125. For f, N = 5 for each group, statistical comparison was carried out by two-tailed unpaired t-test, p = 0.0011, 0.0003, 0.5391. **c** Output activity inhibition of KCγ during the early stage prevented memory trace expression in the α3 region of KCαβ. N = 7 for each test group. Calcium imaging data (ΔF/F0) were evaluated by two-tailed paired t-test, p = 0.1994 and 0.0193. **g** Output activity inhibition in MBON-α3 (MB082C) during mild retraining affected forgotten memory. N = 6 for each test group. Statistical comparison was carried out by two-tailed unpaired t-test, p = 0.0264.

**圖說中譯：** 一條神經迴路參與忘掉的記憶之形成與提取。(a) 在 90 V 訓練期間抑制 KCγ 與 KCαβ 的輸出會影響忘掉的記憶；每組 N ＝ 6，單因子 ANOVA ＋ Dunnett，p ＝ 0.0416、0.0098。(b、d、e、f) 在 90 V 訓練期間與訓練後 3 小時抑制 KCγ、KCαβ、PPL1-α3（MB630B）、MBON-γ1pedc>αβ（MB112C）與 MBON-α3（G0239）的輸出會影響忘掉的記憶；N 與 p 值如原文。(c) 早期抑制 KCγ 的輸出會阻止 KCαβ 的 α3 區表現記憶痕跡；每個測試組 N ＝ 7，鈣成像資料以雙尾配對 t 檢定，p ＝ 0.1994 與 0.0193。(g) 在輕度再訓練期間抑制 MBON-α3（MB082C）的輸出會影響忘掉的記憶；每個測試組 N ＝ 6，雙尾未配對 t 檢定，p ＝ 0.0264。

**解讀：**
- **c 圖是這一頁最被低估的一格，也是全篇唯一的「上游活動 → 下游痕跡」因果連結。** 其餘各格都在同一個層次上（阻斷 → 行為分數）；只有這一格說明了早期 KCγ 的活動是 KCαβ 寫下痕跡的前提。**論文把它放在圖 2 中段、正文一句話帶過**，但它承擔的論證份量大於旁邊的六格行為圖。
- **a 圖與 b 圖的比較要看兩件事，不只一件。** 作者的說法是「早期阻斷比獲得期阻斷傷得更重」。對照兩圖：a 圖 VT49246 組約 16（對照約 22），b 圖同一條品系約 3（對照約 29）。差距確實擴大，但**兩張圖的對照組基線不同（22 對 29），而且不是同一批實驗**，所以「更重」這個比較是跨圖的，沒有在同一組果蠅裡做過。
- **g 圖是一張篩檢圖，五條 MBON 品系裡只有 MB082C 掉下來**（約 13，其餘 33–39，p ＝ 0.0264；圖上共六根柱，第一根是只帶 shi^ts^ 的對照）。圖下附的品系對照表（MB399B＝MBON-β2β′2a、MB549C＝MBON-α2sc、MB542B＝MBON-α2p3p、MB310C＝MBON-α1、MB082C＝MBON-α3）讓這張圖可以直接讀，是本篇版面上做得好的地方。**但這組篩檢只做了「提取階段」一個時間窗**，所以不能推論其他 MBON 在別的階段也不必要。
- **視覺陷阱：各格的縱軸刻度不一致。** a 圖最高刻度 24、b 圖 30、d 圖 20、e 圖 20、f 圖 40、g 圖 40。同樣高度的柱子在不同格代表不同的分數，跨格比較一定要先看軸。
- **d 圖只有兩組配對（四根柱子），而且 p ＝ 0.0386 落在顯著邊緣。** PPL1-α3 在早期為必需，是主張三的基礎，但它的證據強度明顯弱於 e、f 兩格（p ＝ 0.0006、<0.0001 與 0.0011、0.0003）。

![Figure 3：一次制約觸發的蛋白質合成是形成「忘掉的記憶」所必需](../../assets/wang2023-fig3.jpg)

<small>圖片出處：Wang CM, Wu CY, Lin CE et al. *Nature Communications* 14:7153 (2023)，Figure 3。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10630420/)。</small>

> **原圖說（Figure 3）：** One cycle of aversive conditioning triggers protein synthesis for forgotten memory formation. **a** Flies fed CHX 12 h before and 24 h after 90 V training showed disruption of forgotten memory. N = 6 for each test group, statistical comparison was carried out by one-way ANOVA with Dunnett's post-hoc test, p = 0.0009, 0.0048. **b, c, d, and e)** Transgenic flies were transferred to a 30 °C environment 12 h before and 24 h after 90 V training to abolish protein synthesis. Disruption of forgotten memory was found only in VT29246-Gal4>Ricin^cs^ and MB082C-Gal4>Ricin^cs^ flies. For b, N = 5 for each group, statistical comparison was carried out by two-tailed unpaired t-test. For c, N = 5, 5, 5, 5, 5, 5, 5, 4, 4, 4, statistical comparison was carried out by two-tailed unpaired t-test, p = 0.0015. For d, N = 6, 7, 5, 6, 6, 5, 6, 6, 6, statistical comparison was carried out by two-tailed unpaired t-test. For e, N = 6, 6, 4, 6, statistical comparison was carried out by two-tailed unpaired t-test, p = 0.0042. **f and g** Knockdown of CrebB and Orb in adult flies in KCαβ and MBON-α3 abolished forgotten memory, respectively. For f, N = 6 for each group, statistical comparison was carried out by two-tailed unpaired t-test, p = 0.0001, 0.0003, 0.1556. For g, N = 6 for each group, statistical comparison was carried out done by one-way ANOVA with Dunnett's post-hoc test, p = 0.0001, 0.0011.

**圖說中譯：** 一次嫌惡制約觸發蛋白質合成以形成忘掉的記憶。(a) 在 90 V 訓練前 12 小時與訓練後 24 小時餵食 CHX 的果蠅，忘掉的記憶被破壞；每個測試組 N ＝ 6，單因子 ANOVA ＋ Dunnett，p ＝ 0.0009、0.0048。(b–e) 轉殖果蠅在 90 V 訓練前 12 小時至訓練後 24 小時移至 30 °C 以阻斷蛋白質合成；只有 VT29246-Gal4>Ricin^cs^（按：應為 VT49246）與 MB082C-Gal4>Ricin^cs^ 果蠅的忘掉的記憶被破壞；各組 N 與 p 值如原文。(f、g) 在成蟲期分別於 KCαβ 與 MBON-α3 剔除 CrebB 與 Orb，均使忘掉的記憶消失；N 與 p 值如原文。

**解讀：**
- **這張圖的真正內容是一次 23 條品系的篩檢，但版面把它拆成四格，讀者很難看出規模。** 本頁逐根柱子數過：b 圖 5 根、c 圖 10 根、d 圖 9 根、e 圖 4 根，每格的第一根都是對照 ×。**篩檢陰性的那 21 條才是這張圖的主要資訊**——它們排除了橢圓體、投射神經元、膠細胞、KCγ、KCα′β′ 與八型 MBON。
- **c 圖的 VT49246 組是全篇最極端的一格（約 −1）**，而相鄰的 VT30604（KCα′β′）與 R16A06（KCγ）都在 22–23。同一類工具、同一個時間窗，只有一條品系掉到零以下：這是本篇對「KCαβ 是儲存位置」最強的單一證據。
- **d 圖沒有任何一格顯著，圖說卻沒有給 d 的 p 值。** 圖說只寫 N 值與「two-tailed unpaired t-test」。**要注意這是一張全陰性的篩檢圖，而全篇沒有報告檢力**——八型 MBON 的「不需要」只能讀成「在 N ＝ 5–7 的條件下測不出差別」。
- **f 圖最右邊那對柱子是負值（約 −10），而且實驗組與對照組一起掉。** 這代表剔除 crebB 之後果蠅不但沒有記憶，還略偏向 CS+ 那一側。圖說把它記為 p ＝ 0.1556（不顯著）。**負的 PI 不等於「學到相反的東西」**，在這種小樣本下更可能是雜訊；論文沒有討論這一點。
- **g 圖用了兩條獨立的 orb RNAi 品系，是本篇唯一做了 RNAi 雙品系驗證的分子結論。** 相較之下 crebB 只用了一條 RNAi（補充圖 3c、圖 3f），強度不同，引用時要分開說。

![Figure 4：被叫回來的是麻醉敏感記憶那一支](../../assets/wang2023-fig4.jpg)

<small>圖片出處：Wang CM, Wu CY, Lin CE et al. *Nature Communications* 14:7153 (2023)，Figure 4。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10630420/)。</small>

> **原圖說（Figure 4）：** Unconsolidated memory is the main component that forms forgotten memory. **a** 90 V trained flies experienced 2 min of cold-shock 30 min after 90 V training abolished the forgotten memory. N = 6, 6, 5. Statistical comparison was carried out by one-way ANOVA with Dunnett's post-hoc test, p = 0.0376. **b** 90 V trained flies that experienced 2 min of cold shock 2 h after 90 V training prevented the formation of a cellular memory trace. N = 9 and 8. Calcium imaging data (ΔF/F0) were evaluated by two-tailed paired t-test, p = 0.0002 and 0.2456. **c** Knocking down radish in adult MBNs for 8 days before and 4 days after 90 V training did not affect forgotten memory. Mild retraining was performed 4 days after 90 V training. N = 6 for each group. Statistical comparison was carried out by two-tailed unpaired t-test, p = 0.0001, 0.0011, 0.0002, 0.0012. **d** Knockdown of radish in adult MBNs for 8 days reduced ARM expression. N = 6 for each group. Statistical comparison was carried out by one-way ANOVA with Dunnett's post-hoc test, p = 0.0127. **e, f** Overexpressed Rac1 V12 and cdc42 V12 in MBNs disruption and enhanced forgotten memory, respectively. Rac1 V12 was expressed for 8 days before 90 V training. cdc42 V12 was expressed for 4 days before 90 V training. N = 6 for each group. For e, statistical comparison was carried out by two-tailed unpaired t-test, p < 0.0001, p = 0.001, 0.6874. For f, statistical comparison was carried out by one-way ANOVA with Dunnett's post-hoc test, p = 0.002, 0.0301, 0.0387, p < 0.0001.

**圖說中譯：** 未鞏固的記憶是構成忘掉的記憶的主要成分。(a) 90 V 訓練後 30 分鐘給 2 分鐘冷休克，忘掉的記憶消失；N ＝ 6、6、5，單因子 ANOVA ＋ Dunnett，p ＝ 0.0376。(b) 90 V 訓練後 2 小時給 2 分鐘冷休克，細胞記憶痕跡無法形成；N ＝ 9 與 8，鈣成像資料以雙尾配對 t 檢定，p ＝ 0.0002 與 0.2456。(c) 在成蟲蕈狀體神經元中於訓練前 8 天至訓練後 4 天剔除 radish，不影響忘掉的記憶（輕度再訓練在訓練後第 4 天進行）；每組 N ＝ 6，雙尾未配對 t 檢定，p ＝ 0.0001、0.0011、0.0002、0.0012。(d) 在成蟲蕈狀體神經元中剔除 radish 8 天會降低 ARM 的表現；每組 N ＝ 6，單因子 ANOVA ＋ Dunnett，p ＝ 0.0127。(e、f) 在蕈狀體神經元中過表現 Rac1 V12 與 cdc42 V12 分別破壞與增強忘掉的記憶；Rac1 V12 於訓練前 8 天表現，cdc42 V12 於訓練前 4 天表現；每組 N ＝ 6，p 值如原文。

**解讀：**
- **c 圖的協定與全篇其他圖不同，容易被誤讀：這一組的輕度再訓練在第 4 天（不是第 8 天）。** 圖說寫明了，但正文沒有特別點出。**同一張圖的 d 格又換成另一套協定**（冷休克後 1 小時測 ARM）。這兩格與其他各圖不能直接比高度。
- **f 圖的增強效果（約 50）比全篇任何一組對照都高**，而它的意義完全依賴一個前提：cdc42^V12^ 破壞的是 ARM 的維持。這個前提來自別人的論文（Zhang 2016），本篇沒有在自己的果蠅上驗證 cdc42^V12^ 確實破壞 ARM——**相較之下，radish 那一側作者就補了驗證（d 圖）。兩條平行的論證，一條有驗證、一條沒有。**
- **e 圖與 f 圖的表現時長不同（8 天對 4 天），圖說有寫，但沒有解釋為什麼。** 若時長本身影響結果，兩格就不是對稱的比較。
- **b 圖的下半格是陰性（p ＝ 0.2456），而它正是作者推論「冷休克擋掉的是痕跡的形成」的依據。** 注意這一格的 N ＝ 8，而 e、f 兩格的 N ＝ 6：在這種樣本下，「沒有痕跡」與「痕跡小到測不出」分不開。
- **「冷休克 30 分鐘後給」（a 格）與「冷休克 2 小時後給」（b 格）是兩種不同的操作。** 方法節寫 ARM 的標準流程是訓練後 2 小時給冷休克、1 小時後測；a 格用的卻是 30–40 分鐘。論文沒有說明為什麼行為與成像用不同的時間點。

![Figure 5：KCαβ 的 α3 區與 MBON-α3 的痕跡，時間歷程不同](../../assets/wang2023-fig5.jpg)

<small>圖片出處：Wang CM, Wu CY, Lin CE et al. *Nature Communications* 14:7153 (2023)，Figure 5。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10630420/)。</small>

> **原圖說（Figure 5）：** Cellular memory trace formed in the α3 region of KCαβ and MBON-α3 after training. Increased calcium signal during CS+ odor exposure in the α3 region of KCαβ 9–10 h (b) but not 3–4 h (a) after 90 V training. For both a and b, N = 14 in each group, and the statistical comparisons were carried out by two-tailed paired t-test, p = 0.3683, 0.3412, 0.0424, 0.2406. (from top to bottom) **c** There was no increased calcium signal during CS+ odor exposure in MBON-α3 8 days after training. N = 10. Statistical comparison was carried out by two-tailed paired t-test, p = 0.4782. **d** Increased calcium signal during CS+ odor exposure in MBON-α3 3–4 h after 90 V-training. N = 16 for the paired group, and N = 15 for the unpaired group. Statistical comparisons were carried out by two-tailed paired t-test, p = 0.0036 and 0.2621. **e** Increased calcium signal during CS+ odor exposure in MBON-α3 after mild retraining in the pretrained group. N = 10 for each group. Statistical comparisons were carried out by two-tailed paired t-test, p = 0.0005 and 0.6045. **f** Flies fed CHX but actinomycin D (act.) (5 µg/ml) 24 h before mild retraining abolished forgotten memory. For the before 90 V training group, act. was applied 12 h before and 24 h after 90 V training. N = 6 for each group. Statistical comparisons were carried out by two-tailed paired t-test, p = 0.0002, 0.1999, 0.0007, 0.4316. **g** CHX treatment 24 h before mild retraining decreases the calcium response during CS+ exposure. The data were reanalyzed from Figure S5f, in order to emphasize the difference between groups; experiments were performed at the same time. N = 12 in each group. Statistical comparison was carried out by two-tailed unpaired t-test, p = 0.0085.

**圖說中譯：** 訓練後在 KCαβ 的 α3 區與 MBON-α3 形成的細胞記憶痕跡。90 V 訓練後 9–10 小時 (b) 而非 3–4 小時 (a)，KCαβ 的 α3 區在 CS+ 呈現期間鈣訊號升高；a 與 b 每組 N ＝ 14，雙尾配對 t 檢定，p 由上而下為 0.3683、0.3412、0.0424、0.2406。(c) 訓練後 8 天 MBON-α3 在 CS+ 呈現期間沒有升高的鈣訊號；N ＝ 10，p ＝ 0.4782。(d) 90 V 訓練後 3–4 小時 MBON-α3 在 CS+ 呈現期間鈣訊號升高；配對組 N ＝ 16、非配對組 N ＝ 15，p ＝ 0.0036 與 0.2621。(e) 預先受訓組在輕度再訓練之後，MBON-α3 於 CS+ 呈現期間鈣訊號升高；每組 N ＝ 10，p ＝ 0.0005 與 0.6045。(f) 見下方解讀對本格圖說的更正；訓練前組的放線菌素 D 於 90 V 訓練前 12 小時至訓練後 24 小時給予；每組 N ＝ 6，p ＝ 0.0002、0.1999、0.0007、0.4316。(g) 輕度再訓練前 24 小時的 CHX 處理降低 CS+ 呈現期間的鈣反應；資料由補充圖 S5f 重新分析而來，以凸顯組間差異，實驗為同時進行；每組 N ＝ 12，雙尾未配對 t 檢定，p ＝ 0.0085。

**解讀：**
- ⚠️ **f 格的圖說與圖本身相反。** 圖說的句子是「Flies fed CHX but actinomycin D (act.) 24 h before mild retraining abolished forgotten memory」，照字面是「放線菌素 D 破壞了記憶」；但同一句列出的第三個 p 值（0.0007）代表該組**有**記憶，而正文明說「CHX 而非放線菌素 D 在提取階段阻斷了記憶表現」。**以圖與正文為準：再訓練前的放線菌素 D 不破壞記憶。**
- **g 格的小字裡有一句方法上的坦白，值得指出：「資料由補充圖 S5f 重新分析而來，以凸顯組間差異」。** 也就是同一批資料在補充圖裡用配對比較（組內 CS+ vs CS−）、在主圖裡改成組間比較（對照 vs CHX）。這不是錯誤，作者也明白寫了出來，但**它表示 g 格不是一組新的獨立實驗**；引用時不應把 g 與 S5f 當成兩個證據。
- **a 與 b 兩格合起來才有意義：KCαβ 的痕跡在 3–4 小時還沒有、9–10 小時才出現。** 這個「延遲出現」與本庫 [[s-aso-2019-nitric-oxide-cotransmitter]] 的行為時間歷程（10 次間隔訓練後，記憶在 0 與 1 小時測不到、3 小時才顯著）屬同一類現象：**痕跡或記憶在訓練後需要時間才長出來。** 兩篇的訓練方式與讀數都不同，本頁只指出形狀相似，不主張同一機制（※ 推論）。
- **c、d、e 三格的順序違反時間：圖上先放 8 天（c）、再放 3–4 小時（d）、再放再訓練後（e）。** 照時間讀應該是 d → c → e。這是版面安排造成的閱讀陷阱。
- **各格縱軸不一致（a、b 為 −0.2–0.4，c、d 為 −0.1–0.1 或 0.2，g 為 −0.1–0.3）**，而 d 格的效果量（約 0.018 對 −0.005）在視覺上被放大的軸撐得很明顯。跨格比較鈣訊號的大小一定要先換算。

![Figure 6：PPL1-α3 負向調控「忘掉的記憶」的提取](../../assets/wang2023-fig6.jpg)

<small>圖片出處：Wang CM, Wu CY, Lin CE et al. *Nature Communications* 14:7153 (2023)，Figure 6。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10630420/)。</small>

> **原圖說（Figure 6）：** PPL1-α3 negatively regulates forgotten memory retrieval. **a** Output activity inhibition of PPL1-α3 (MB630B) during mild retraining promoted forgotten memory retrieval. N = 6 for each group. Statistical comparisons were carried out by one-way ANOVA with Dunnett's post-hoc test, p = 0.001, 0.0001. **b, c** Output activity inhibition of KCαβ and MBON-α3 during the retraining and retrieval phases disrupted forgotten memory retrieval, while inhibition of PPL1-α3 only during the retraining phase promoted forgotten memory performance. For b N = 7, 8, 7, 7 (from left to right). Statistical comparisons were carried out by two-tailed unpaired t-test, p = 0.0269. For c N = 7, 6, 6, 6 (from left to right). Statistical comparisons were carried out by two-tailed unpaired t-test, p = 0.0284, 0.0423.

**圖說中譯：** PPL1-α3 負向調控忘掉的記憶之提取。(a) 在輕度再訓練期間抑制 PPL1-α3（MB630B）的輸出，促進忘掉的記憶被提取；每組 N ＝ 6，單因子 ANOVA ＋ Dunnett，p ＝ 0.001、0.0001。(b、c) 在再訓練段與提取段抑制 KCαβ 與 MBON-α3 的輸出會破壞提取，而只在再訓練段抑制 PPL1-α3 則提升表現；b 的 N ＝ 7、8、7、7，p ＝ 0.0269；c 的 N ＝ 7、6、6、6，p ＝ 0.0284、0.0423。

**解讀：**
- **a 格是全篇最重要的一格：阻斷之後分數不是回到對照，而是超過對照（約 50 對 34、31）。** 這種「關掉之後變更好」的結果，比任何「關掉之後變差」都更難用非專一的副作用解釋——**副作用通常讓表現變差，不會讓它變好。**
- **但要配著 unpaired 那一側一起讀。** a 格三組的 unpaired 對照都在 6–9，沒有跟著上升。這很重要：如果非配對組也跟著升高，就表示阻斷 PPL1-α3 改變的是「對氣味的一般偏好」而不是記憶。**論文沒有把這一點講出來，但圖上看得到。**
- **b 與 c 的拆分是本篇對時段分析最細的一次，而兩格的對照基線不同（約 19 對 14）。** 由於 b、c 是兩組獨立的實驗，PPL1-α3 在 b 的增益（約 +9）與在 c 的無效（約 +1）不能直接相減；能說的是「在 b 的條件下達到顯著、在 c 的條件下沒有」。
- **b、c 兩格的 KCαβ 與 MBON-α3 組都掉到接近 0**，與 a 格的高分形成對照。這組對比支持「PPL1-α3 是煞車、KCαβ 與 MBON-α3 是路徑本身」的讀法。
- **視覺陷阱：a 格的縱軸到 60，b 格到 40，c 格到 30。** c 格的柱子看起來與 b 格相當，實際數值小了約三成。

![Figure 7：干擾訓練加快細胞記憶痕跡的衰退](../../assets/wang2023-fig7.jpg)

<small>圖片出處：Wang CM, Wu CY, Lin CE et al. *Nature Communications* 14:7153 (2023)，Figure 7。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10630420/)。</small>

> **原圖說（Figure 7）：** Interference training promotes the decay of cellular memory traces. **a** Experimental protocol. The forgotten memory could be retrieved with mild retraining 3 days (c) but not 8 days (b) after interference training. For b, N = 7 in each group. Statistical comparisons were carried out by two-tailed unpaired t-test, p = 0.0047 and 0.7805. For c, N = 7 in each group. Statistical comparisons were carried out by two-tailed unpaired t-test, p = 0.0003 and 0.0162. **d** There was no observed cellular memory trace 8 days after interference training. N = 11 and N = 12 (top to bottom). Statistical comparisons were carried out by two-tailed paired t-test, p = 0.2192 and 0.0190. **e** There was no observed cellular memory trace in Rac1 V12 overexpression flies 8 days after 90 V training. Rac1 V12 was expressed 8 days before 90 V training. N = 11 and N = 10 (top to bottom). Statistical comparisons were carried out by two-tailed paired t-test, p = 0.0681 and 0.0054. **f** There was no observed cellular memory trace 20 days after 90 V training in the pretrained group. N = 18 and N = 15 (top to bottom). Statistical comparisons were carried out by two-tailed paired t-test, p = 0.8426 and 0.2104.

**圖說中譯：** 干擾訓練加速細胞記憶痕跡的衰退。(a) 實驗流程。干擾訓練後 3 天 (c) 而非 8 天 (b)，忘掉的記憶仍可被輕度再訓練提取；b 每組 N ＝ 7，p ＝ 0.0047 與 0.7805；c 每組 N ＝ 7，p ＝ 0.0003 與 0.0162。(d) 干擾訓練後 8 天觀察不到細胞記憶痕跡；N ＝ 11 與 12（由上而下），p ＝ 0.2192 與 0.0190。(e) 過表現 Rac1 V12 的果蠅在 90 V 訓練後 8 天觀察不到細胞記憶痕跡（Rac1 V12 於訓練前 8 天表現）；N ＝ 11 與 10，p ＝ 0.0681 與 0.0054。(f) 預先受訓組在 90 V 訓練後 20 天觀察不到細胞記憶痕跡；N ＝ 18 與 15，p ＝ 0.8426 與 0.2104。

**解讀：**
- **f 格是全篇樣本最大的成像實驗（N ＝ 18 與 15），而它的結論是陰性。** 這個安排是對的：要宣稱「痕跡在第 20 天消失」，陰性結果就必須有足夠的樣本。**本篇在這一格做到了，在其他陰性結果上沒有**（多為 N ＝ 5–8）。引用本篇的陰性結果時，應該分開看待 f 格與其餘。
- **e 格上半的 p ＝ 0.0681 是一個邊緣值，論文把它讀成「沒有痕跡」。** 與同格下半的對照（p ＝ 0.0054）相比，差別存在，但 0.0681 嚴格說是「未達顯著」而非「沒有差異」。這是一個應該標出來的灰區。
- **d 格與 b 格合起來的邏輯很乾淨：干擾之後，行為上叫不回來（b），腦裡也沒有痕跡（d）。** 兩種讀數同時轉陰，比單一讀數可信。**這也是本篇對「主動遺忘真的刪掉了東西」最直接的證據。**
- **a 格的流程圖裡「Test at X day」寫的是「X days after interference」，而 b、c 的標題寫「3 days」「8 days」。** 由正文可知 b、c 的天數是從**初始學習**算起（正文：「tested either three days after the initial learning or 8 days」），與 a 格流程圖的基準不同。兩種計日方式出現在同一張圖上。
- **四個成像格（d、e、f 與 d 的下半）全部用同一個指標（CS+ vs CS− 的 ΔF/F₀ 配對比較），這是本篇方法上的一致性優點。** 讀者可以把這幾格直接並排比較，不需要換算。

![Figure 8：作者提出的「忘掉的記憶」形成與提取模型](../../assets/wang2023-fig8.jpg)

<small>圖片出處：Wang CM, Wu CY, Lin CE et al. *Nature Communications* 14:7153 (2023)，Figure 8。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10630420/)。部分元件取自 BioRender 範本（作者於圖說中聲明）。</small>

> **原圖說（Figure 8）：** Proposed forgotten memory formation and retrieval. During acquisition and consolidation, 90 V training activates the neural circuit, including KCαβ, MBON-α3, and PPL1-α3. The cellular pathways of CREB and orb are activated in KCαβ and MBON-α3, respectively. The corresponding cellular memory trace is formed in KCαβ and MBON-α3 with different time courses and decay rates. Therefore, the memory of one-cycle aversive conditioning is stored between these two neurons in the early stage. We speculate, dot line, that activated MBON-α3 activates PPL1-α3 to release dopamine to negatively regulate KCαβ and MBON-α3 activity. Forgetting process: released dopamine from PPL1-α3 via dop1R2 to affect the synaptic connection between KCαβ and MBON-α3. Since the cellular memory trace has vanished in MBON-α3 within 24 h, the memory of one-cycle aversive conditioning is only stored in KCαβ. However, the mark of one-cycle conditioning was left in MBON-α3 as mRNA accumulation. During retraining, mild retraining 1) restores and enhances the synaptic connectivity between KCαβ and MBON-α3 and 2) reduces the activity of PPL1-α3. Activated MBON-α3 translates accumulated mRNA to form stable cellular memory. During retrieval, since the positive force, the synaptic connectivity between KCαβ and MBON-α3 is stronger than the negative force, inhibition from PPL1-α3, the memory is retrieved. Passive decay: if there is no similar stimulation in the future to strengthen the activity of KCαβ, the memory would eventually decay, and the memory disappears. Active decay: if there is interference activity from the environment to interfere with memory formation and storage, memory decay will be facilitated. The experience of interference would not affect the formation of memory traces but facilitate memory trace decay. Part of images were Adapted from "Synaptic Cleft with Signaling Molecules (Layout, Horizontal)", by BioRender.com (2022).

**圖說中譯：** 所提出的忘掉的記憶之形成與提取模型。在獲得與鞏固期，90 V 訓練活化包含 KCαβ、MBON-α3 與 PPL1-α3 的神經迴路；CREB 與 orb 的細胞途徑分別在 KCαβ 與 MBON-α3 中被活化，兩者形成時間歷程與衰退速率不同的細胞記憶痕跡，因此早期這筆記憶儲存在這兩顆神經元之間。虛線部分為推測：活化的 MBON-α3 活化 PPL1-α3，使其釋放多巴胺以負向調控 KCαβ 與 MBON-α3 的活性。遺忘過程：PPL1-α3 釋放的多巴胺經由 dop1R2 影響 KCαβ 與 MBON-α3 之間的突觸連結。由於 MBON-α3 的痕跡在 24 小時內消失，這筆記憶只儲存在 KCαβ，但一次制約的痕跡以 mRNA 累積的形式留在 MBON-α3。再訓練時，輕度再訓練 (1) 恢復並增強 KCαβ 與 MBON-α3 的突觸連結，(2) 降低 PPL1-α3 的活性；被活化的 MBON-α3 轉譯累積的 mRNA 以形成穩定的細胞記憶。提取時，由於正向力量（KCαβ–MBON-α3 的突觸連結）大於負向力量（PPL1-α3 的抑制），記憶被提取。被動衰退：若未來沒有類似刺激來增強 KCαβ 的活性，記憶終將衰退消失。主動衰退：若環境中有干擾活動，衰退會被加速；干擾的經驗不影響記憶痕跡的形成，但會促進痕跡的衰退。部分圖像改編自 BioRender 的範本。

**解讀：**
- **這張圖畫的五個階段裡，本篇量過的只有兩種東西：行為分數，以及 α3 區與 MBON-α3 的鈣訊號。** 圖上的其他元件——多巴胺的釋放、dop1R2、突觸連結的強弱、mRNA 的累積與就地轉譯——**本篇一項都沒有量過**。mRNA 累積是從藥理推論（放線菌素 D 在訓練前有效、再訓練前無效）；dop1R2 作者自陳沒有直接證據。
- **圖說把「MBON-α3 活化 PPL1-α3」明確標為推測（虛線），這一點做得誠實。** 本庫可以補一句旁證：[[s-huang-2024-dopamine-memory-dynamics]] 的模型擬合中，MBON-α3 到 PPL1-α3 的興奮性連線**近乎 0**；而 [[s-takemura-2017-alpha-lobe-connectome]] 的連結體顯示 MBON-α3 的樹突收到 PPL1-α3 約 450 個突觸（反方向）。**也就是本庫目前的資料不支持圖上那條虛線的方向。** 這不是本篇的錯誤（它標了推測），但引用這張圖時要知道這條線最弱。
- **「REACTIVATION」與「RETRIEVAL」被畫成兩格，對應圖 6b 與 6c 的拆分，這是圖與資料對得上的地方。** 相對地，「FORGETTING」那一格畫的分子事件沒有對應的實驗。
- **這張圖沒有畫 KCγ**，但圖 2c 顯示早期 KCγ 的活動是 α3 痕跡的前提。**模型圖漏掉了本篇唯一一條上下游因果連結。**

---

## 相關

- [[numbers]] — 本篇貢獻了「忘掉的記憶」協定的全部參數（90 V／30 V、8 天間隔、12×1.5 s）、八張主圖與七張補充圖的 p 值與 N、鈣成像的 ΔF/F₀ 差值，以及藥物濃度
- 主題：[[t-memory-updating]]（記憶被改寫與被叫回來的那一條線；本篇補上「淡掉之後還在不在」）、[[t-mbon-dan-feedback]]（PPL1-α3 在提取端的負向作用）
- 概念：[[c-performance-index]]、[[c-memory-consolidation]]、[[c-acquisition-vs-retrieval]]、[[c-memory-extinction]]、[[c-spaced-training]]
- 實體：[[e-kenyon-cell]]、[[e-mushroom-body]]、[[e-mbon-alpha3]]、[[e-ppl1-alpha3]]、[[e-mbon-gamma1pedc]]、[[e-mb504b]]、[[e-r58e02]]、[[e-shibire-ts]]、[[e-gal80ts]]、[[e-gcamp]]、[[e-t-maze]]、[[e-dopamine-receptor]]、[[e-dopaminergic-neuron]]、[[e-mbon]]、[[e-split-gal4]]、[[e-r13f02]]、[[e-mb310c]]、[[e-mbon-alpha2sc]]、[[e-mbon-gamma5beta2a]]
- 矛盾：[[syn-contradictions]] 1.21（MBON-α3 的痕跡方向，本篇對 Huang 2024）、3.35（「PPL1-α3 壓住提取」的中間步驟沒有人量過）
- 待開頁面：[[c-memory-engram]]（記憶痕跡細胞；2026-12-03 已開頁，本篇只做背景引用，操作型定義來自另兩篇）、[[c-active-forgetting]]、[[c-arm-asm]]（麻醉抗性與麻醉敏感記憶；2026-12-03 已開頁，三篇實際使用）、[[e-ricin-cs]]（冷敏型蓖麻毒素；2026-12-04 已開頁）、[[e-vt49246-gal4]]、`e-g0239-gal4`、`e-mb630b`、`e-mb082c`、[[e-creb]]（2026-12-10 已開頁）、`e-orb`、[[e-radish]]（2026-12-10 已開頁，三篇實際使用）

## 出處

Wang, C.-M., Wu, C.-Y., Lin, C.-E., Hsu, M.-C., Lin, J.-C., Huang, C.-C., Lien, T.-Y., Lin, H.-K., Chang, T.-W., and Chiang, H.-C. (2023). Forgotten memory storage and retrieval in *Drosophila*. *Nature Communications* 14, 7153. https://doi.org/10.1038/s41467-023-42753-x

本篇為 Creative Commons Attribution 4.0（CC BY 4.0）開放取用，版權屬作者。圖片擷取自原文，依該授權在標明出處的條件下重製，本庫以教學與評論目的引用。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC10630420/ 免費閱讀。
