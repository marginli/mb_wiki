---
title: "Aversive learning hijacks a brain sugar sensor to consolidate memory"
citation: "Nature 654, 476–484 (2026). doi: 10.1038/s41586-026-10306-z [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13253336/)"
created: 2026-11-30
updated: 2026-12-04
tags: [source, active, mb-memory-dynamics]
confidence: medium
---
<!-- 本機 PDF：papers/2026-Aversive%20learning%20hijacks%20a%20brain%20sugar%20sensor%20to%20consolidate%20memory.pdf -->

# Aversive learning hijacks a brain sugar sensor to consolidate memory

**嫌惡學習劫持了腦中的糖感測器來鞏固記憶**

| 項目 | 內容 |
|---|---|
| **出處** | Nature 654, 476–484 (2026). doi: 10.1038/s41586-026-10306-z [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13253336/) |
| 日期 | 投稿（received）2024-11-25；接受 2026-02-19；線上先行 2026-03-25；紙本刊期 2026-06-11（Vol 654，頁 476–484；**期號 PDF 上沒有印**，本頁不寫）。PDF 的 Reporting Summary 註明「Last updated by author(s): Feb 6, 2026」 |
| 通訊作者 | Thomas Preat（thomas.preat@espci.fr）與 Pierre-Yves Plaçais（pierre-yves.placais@espci.fr），兩人共同指導本研究。PDF 只有英文名 |
| 作者 | 共 7 人：Raquel Francés、Typhaine Comyn、Coraline Desnous、Francesca Bettoni、Alice Pavlowsky、Thomas Preat、Pierre-Yves Plaçais。PDF **沒有標示共同第一作者**，只標了兩位共同指導者。與本庫有關的作者：無 |
| 機構 | 全員同一單位：Energy & Memory, Brain Plasticity Unit, CNRS, ESPCI Paris, PSL Research University, Paris, France |
| 資料庫 | 本研究沒有產生需要強制存放的資料集。使用了兩份公開資源：FlyWire（https://flywire.ai/ ，見 [[e-fafb]]、[[e-flywire]]）與 Davie et al. 2018 單細胞轉錄組的 SCope 介面。Source Data 隨論文提供；未處理的原始影像需寫信向通訊作者索取 |
| 補充資料 | Supplementary Note 一份、Supplementary Tables 1–9、Supplementary Data 1。本機 PDF 只有正文、延伸資料圖 1–10 與 Reporting Summary（共 32 頁）；**補充檔案 2026-12-01 已自出版社下載到 `.cache/supp/frances2026/`（不在 repo）**。2026-12-02 已依 Supplementary Note 與 Supplementary Tables 5、7、8 回填本頁（第 3.3 節、圖 2g 的說明、RNAi 敲低幅度）。**Supplementary Tables 1–4、6、9 與 Supplementary Data 1 雖然已在本機，本頁尚未逐項核對**，引用它們的地方（例如 Fig. 5a 之外的「是否顯著不為零」檢定）仍標 `？待查` |
| 編輯／審查 | *Nature* 不具名審查；PDF 寫「Nature thanks the anonymous reviewers for their contribution to the peer review of this work. Peer reviewer reports are available.」審查人姓名未公開 |

> 與本庫有關的作者：無。本篇引用了本庫已收錄的 Tully & Quinn 1985（[[s-tully-1985-classical-conditioning]]，T 迷宮氣味—電擊制約）。本篇的實驗室（Preat／Plaçais）過去的能量代謝系列（Plaçais 2017、de Tredern 2021、Comyn 2024 等）是本篇的直接前身，但那些論文本庫都沒有收。
>
> **本篇為 Creative Commons Attribution-NonCommercial-NoDerivatives 4.0（CC BY-NC-ND 4.0）開放取用**（PDF 參考文獻頁的版權欄）。這個授權允許**非商業的**散布與重製，但**不允許散布改作過的版本**。所以本頁的圖一律整張重製、不裁去分格也不改動內容，並逐圖標明出處與授權；本庫仍依規定只給全文連結、不放 PDF。

---

## 為什麼重要

> 本節假設讀者已略知果蠅嗅覺學習的輪廓。**完全不熟的讀者可以先看「科普文」一節**；術語另見「專業文」開頭的「本頁用語」表。本節說的是這篇論文在本知識庫裡的位置，論文本身的內容見「科普文」與「專業文」。

（本頁的三個標記先交代：像 [[e-mushroom-body]] 這樣的雙中括號是指向本庫另一頁的內部連結；「？待查」是本庫用來標「值得查證、但目前沒有來源可以回答」的記號，標了就先不填答案；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據。）

**本庫已有的圖像是這樣的：氣味讓一小群 Kenyon 細胞（KC）活動，多巴胺神經元（DAN）帶來好壞訊號，兩者同時出現時 KC 與輸出神經元（MBON）之間的突觸就改變。** 這套圖像裡沒有「果蠅剛才吃了什麼」的位置。本篇補進去的就是這一塊：**電擊學習要變成長期記憶，果蠅必須在訓練後幾小時內吃東西，而且腦中一組專門偵測果糖的神經元必須正在「能感覺得到」的狀態。** 兩個條件缺一不可，作者把它寫成一個 AND 邏輯閘。

**為什麼這件事不是理所當然。** 嫌惡制約的果蠅整場實驗都吃得飽飽的，訓練裡也沒有任何食物線索；按常理，吃飽的動物不需要再偵測糖。而本篇發現，**間隔訓練本身會把這組糖感測器從「吃飽」切回「飢餓」的狀態**——不是因為果蠅真的餓了，而是上游一組抑制它的神經元被學習經驗關小了。作者稱這是「非恆定性的飢餓」（non-homeostatic hunger），並把它連到人類的「情緒性進食」。

**它接到本庫哪幾條線。**

1. **間隔訓練（[[c-spaced-training]]）**。本庫先前六篇多半把間隔訓練當成「做幾次、隔多久」的協定變數（[[s-huang-2024-dopamine-memory-dynamics]] 是例外：它量到間隔長短會改變 MBON-α3 的放電）；本篇第一次把間隔訓練的生理後果指到**蕈狀體以外**：訓練後一小時內量到上游 dFB 神經元的自發鈣活動變小（圖 2a），糖感測器因此恢復反應（圖 1e）。這也是本庫第一次看到有人主張**間隔效應的一部分可以被繞過**：敲低糖感測器上的抑制性受體之後，只要兩個回合（2× 間隔訓練）就能產生 24 小時記憶（圖 5a）。
2. **記憶鞏固（[[c-memory-consolidation]]）**。本庫的鞏固判準一向是「在某個時間窗干擾腦，記憶就壞掉」。本篇的時間窗落在訓練後 0–3 小時，而且**干擾的不是蕈狀體，是蕈狀體以外的一組感測神經元**；更特別的是，單純不給食物（完全不動基因）也會毀掉長期記憶（圖 1b）。
3. **α/β 葉的角色**。本篇指出 Gpa2–Gpb5 這個激素的受體 Lgr1 專一表現在 α/β KC 的軸突（圖 3e），而且在 α/β KC 敲低 Lgr1 會毀掉長期記憶（圖 3f，c739-GAL4）；代謝那一組換成涵蓋範圍較大的驅動品系（圖 3g，VT30559-GAL4，圖說只寫 in MB neurons），訓練後的代謝上升同樣消失。本庫 [[e-kenyon-cell]] 先前對 α/β 與長期記憶的關係只有引用式的記載，這是第一筆直接的受體定位資料。
4. **本庫沒有的那一半：能量代謝。** 本篇的「蕈狀體那一端」讀數是丙酮酸與葡萄糖的代謝速率（圖 3d、3g），**本頁寫作當時（2026-11-30）本庫沒有任何一篇量過這個**，所以本頁對那一側的評價能力有限——相關的方法細節與前人結果都只能轉述。**2026-12-04 更新：庫內加入了第二篇量代謝的來源 [[s-roussel-2026-nadph-flim-metabolism]]（出自本篇同一個實驗室），但它量的是 NAD(P)H 自由比例而不是丙酮酸通量，部位在細胞本體而不是軸突，訓練用單循環而不是間隔。所以「本篇的丙酮酸讀數在庫內沒有第二筆可以對照」這句話仍然成立**；兩篇的落差見 [[c-energy-metabolism-memory]] 與 [[syn-contradictions]] 3.52。

**最核心的限制，本節其餘每一句的份量都由它決定。** 本篇的行為結論幾乎全部建立在**一種讀數**上：一群果蠅在 T 迷宮裡選邊、換算成一個分數。全篇沒有任何一筆電生理紀錄；鈣成像只量了兩種細胞（Gr43a 神經元、dFB 神經元）對浴槽加糖或自發活動的反應，**沒有量過蕈狀體的神經活動**，也沒有量過 Gpa2–Gpb5 這個激素實際被放出來多少（抗體染色只看細胞體裡存著多少，圖 3b）。因此「Gr43a 神經元放出激素 → 激素走到蕈狀體 → α/β KC 的 Lgr1 接住」這條路，是由三組分別做的遺傳操作拼起來的，**沒有任何一組實驗同時看到前後兩端**。

---

## 論文摘要（原文與中譯）

> The formation of food-related memories involves post-ingestion nutrient sensing signals. Whether nutrient sensors act beyond feeding-relevant behaviour is less well understood. Here we show that an internal sugar sensor in the *Drosophila* brain is involved in memory consolidation, both in fasted flies subjected to an appetitive learning task involving a sucrose reward and in flies fed ad libitum subjected to an aversive learning task independent of food cues. In the latter, spaced repetition of learning sessions, a prerequisite to induce long-term memory, lures brain fructose-sensing neurons into a fasted state through a disinhibition mechanism that transiently restores their sensing ability despite satiation. Post-learning sugar ingestion activates disinhibited fructose-sensing neurons, which triggers memory consolidation through the release of the glycoprotein hormone thyrostimulin, as in appetitive learning. The reset of fructose-sensing neurons by spaced training also results in a fasted state-like feeding behaviour, manifesting in a strong increase in sucrose preference and intake. By revealing a mechanism of non-homeostatic hunger and its critical relevance for memory consolidation, our results provide a neural circuit basis, and a cognitive value, to a behaviour akin to emotional eating.

（*Nature* 的摘要不分段，照原樣一段。）

**中譯**（本節為忠實翻譯，非自撰內容）：

> 與食物有關的記憶，其形成牽涉到進食之後的營養感測訊號。營養感測器是否在與進食有關的行為之外也起作用，則較不清楚。在此我們顯示，果蠅腦中一個內在的糖感測器參與記憶鞏固：在禁食、接受含蔗糖獎賞的趨向學習作業的果蠅身上如此，在任意取食、接受與食物線索無關的嫌惡學習作業的果蠅身上也是如此。在後者中，把學習回合在時間上間隔開來重複（這是誘發長期記憶的先決條件）會透過一個去抑制機制，把腦中的果糖感測神經元誘入一個飢餓狀態，使牠們的感測能力在飽食的情況下仍暫時恢復。學習後攝入糖分會活化這些被去抑制的果糖感測神經元，進而透過釋放糖蛋白激素 thyrostimulin 觸發記憶鞏固，就像在趨向學習中一樣。間隔訓練對果糖感測神經元的重置，也造成一種類似飢餓狀態的進食行為，表現為蔗糖偏好與攝食量大幅上升。藉由揭示一種非恆定性飢餓的機制及其對記憶鞏固的關鍵意義，我們的結果為一種近似於情緒性進食的行為，提供了神經迴路的基礎與認知上的意義。

---

## 科普文

想像一間工廠要把今天的臨時紀錄謄進永久檔案。謄寫很耗電，所以工廠訂了一條規矩：**只有在「電力充足」的燈亮著時才准動工**。而那盞燈不是看電錶，是看倉庫管理員有沒有舉手——管理員吃飽了就把手放下，燈就不亮。這篇論文發現的事情是：果蠅在學習一件很糟的事（被電擊）之後，**腦子會偷偷讓那位管理員舉手**，即使倉庫其實是滿的。燈亮了，果蠅去吃東西，謄寫才開始。

比喻裡每個角色對應到什麼，先說清楚，下文不再重複：**管理員＝腦中偵測果糖的那幾顆神經元**（下稱糖感測器）；**把管理員的手壓下去的主管＝上游抑制者**（扇形體背層的一群神經元）；**倉庫滿＝果蠅吃飽**；**燈亮＝糖感測器處於「感覺得到」的狀態**；**謄寫＝把剛學到的東西轉成長期記憶（鞏固）**。

**白話名詞表**（本節用到的詞都在這裡，看不懂可以回來查）：

| 詞 | 白話意思 |
|---|---|
| 蕈狀體 | 果蠅腦裡負責嗅覺學習與記憶的構造，左右各一個（見 [[e-mushroom-body]]） |
| Kenyon 細胞（KC） | 蕈狀體裡的主要神經元。聞到一個氣味，就有一小群 KC 活動（見 [[e-kenyon-cell]]） |
| α/β 葉 | KC 的軸突成束排成的三種分支之一，前人認為和長期記憶關係最深 |
| Gr43a 神經元 | 腦中偵測果糖的神經元，**每一側四顆**。本文一律稱「糖感測器」 |
| dFB 神經元 | 扇形體背層的一群神經元，吃飽時持續活動，放出一種叫 Tk 的短鏈胜肽去壓住糖感測器。本文一律稱「上游抑制者」 |
| 去抑制（disinhibition） | 甲壓住乙、丙再把甲關掉，於是乙「活過來」。本篇的核心機制就是這個三層結構：上游抑制者壓住糖感測器，學習經驗把上游抑制者關小，糖感測器因此恢復 |
| 非恆定性的飢餓 | 身體其實不缺能量，腦卻進入飢餓時的狀態（相對於真的餓了才餓的「恆定性」飢餓） |
| 間隔訓練 | 同樣的訓練做五次，每次之間休息 15 分鐘。這是果蠅長出「長期記憶」的標準作法 |
| 集中訓練 | 同樣五次，但一次接一次做完，中間不休息 |
| 長期記憶 | 本篇指訓練 24 小時後還測得到的記憶 |
| 敲低（RNAi） | 讓選定的細胞少做出某個蛋白質的手段，不是完全拿掉 |
| 暫時關掉（Shi^ts^） | 升溫到 33 °C 時暫時切斷選定神經元的輸出，降溫就恢復（見 [[e-shibire-ts]]） |
| 暫時打開（TrpA1） | 升溫到 31 °C 時強迫選定神經元活動（見 [[e-dtrpa1]]） |

**難題：吃飽的果蠅為什麼還需要糖感測器？**

果蠅學「某個氣味之後會被電」這件事，實驗做法是：把一群果蠅放進管子，吹進一種氣味的同時給 12 下電擊，45 秒後再吹進第二種氣味、不電。隔天讓牠們在 T 型岔路二選一：一邊是被電過的氣味（簡稱 CS+），一邊是同時出現過、但沒配電擊的那個（CS−）。**記憶分數量的是「偏離一半一半的程度」**：兩邊各半是 0，全部躲到 CS− 那邊是 100。所以圖上的 30 不是「30% 的果蠅躲開」。這整套實驗裡**沒有任何食物**，而且果蠅從頭到尾都有東西吃。所以沒有人預期「糖感測器」會牽涉其中。

但作者先做了一個很乾淨的實驗：**訓練完之後不給食物，隔天的記憶就垮了**（圖 1b 左）。有趣的是，同樣不給食物，集中訓練那種「只撐一天」的記憶完全不受影響（圖 1b 右）。可見挨餓並不是讓果蠅變笨，而是專門擋住了長期記憶那一條路。

**第一步：是「吃東西」這件事在開關**

接著作者用一個溫度開關，在訓練後的不同時段暫時關掉糖感測器的輸出。結果很整齊：**只有訓練後頭三小時關掉會毀掉記憶**，第 3–6 小時關掉沒事（圖 1a 的 ii），第 6–9 小時也沒事（延伸資料圖 1d）。更關鍵的是第三、第四組：如果在關掉感測器的那三小時裡**同時也不給食物**，記憶反而是好的——因為果蠅等到感測器恢復之後才開始吃（圖 1a 的 iii）。反過來，讓果蠅先餓三小時、等牠回到食物旁邊**才**關掉感測器，記憶就又垮了（圖 1a 的 iv）。

這四組拼起來的意思是：**重要的不是時鐘上的那三個小時，而是「果蠅開始吃東西的那一刻，感測器能不能工作」。** 作者又補了一組反向證明：對被餓著的果蠅，用溫度強迫糖感測器活動一小時，記憶就救回來了（圖 1c）。

**第二步：訓練本身把感測器「調回飢餓模式」**

這裡是全篇最反直覺的一段。作者把一隻活果蠅固定在顯微鏡下，直接往腦上加果糖，看糖感測器有沒有反應。**餓了 24 小時的果蠅反應很大，吃飽的果蠅完全沒反應**（圖 1d）——這是前人已知的。新的發現是：**吃飽、但剛做完間隔訓練的果蠅，反應回來了，而且大小和餓了一天的果蠅一樣**（圖 1e）。對照組做的是「未配對」協定（氣味和電擊都給，但錯開時間，所以學不到關聯），牠們的感測器仍然沒反應。

這個恢復有兩個限制：**集中訓練做不到**（延伸資料圖 2b），而且**只維持不到六小時**（延伸資料圖 2c、2d）。配合行為：只讓果蠅在訓練六小時後才吃得到東西，長期記憶也就形成不了（延伸資料圖 2e）。

**第三步：是誰把手放下的**

吃飽時壓住糖感測器的是上游抑制者（dFB 神經元）。作者量牠們的自發活動，發現**間隔訓練讓這群神經元的活動明顯變小**（圖 2a）。如果用溫度強迫牠們繼續活動一小時，長期記憶就毀了（圖 2b），而且糖感測器也不再恢復（圖 2c）。

那是誰去壓制上游抑制者的？前人知道有一群麩胺酸神經元（Janus 神經元）負責在吃飽時「打開」上游抑制者，但作者強迫 Janus 神經元活動，記憶卻沒事（圖 2d）——所以學習走的是另一條路。線索來自一個巧合：能在上游抑制者裡驅動表現的其中一段基因片段（VT038216），取自一個**乙醯膽鹼受體**（mAchR-B），而這個受體特別的地方是它被活化後是**抑制**細胞的。作者在上游抑制者裡敲低這個受體，長期記憶垮了（圖 2e），而且間隔訓練不再能壓低牠們的活動（圖 2f）。再用公開的全腦連結體去找，確實有一對神經元（FB.5／FB.6）接到上游抑制者身上（圖 2g）；關掉或敲低這對神經元的乙醯膽鹼合成酶，長期記憶同樣垮掉（圖 2h、2i）。

**第四步：感測器放出什麼、蕈狀體接到什麼**

糖感測器自己並沒有把軸突伸到蕈狀體去。作者從公開的單細胞轉錄組裡找出大約 10–12 顆**同時強表現 Gr43a 與另一個已知標記 Crz** 的細胞（當成糖感測器的代表），看看牠們還做些什麼，挑中一個糖蛋白激素的次單元 **Gpb5**；它和夥伴 Gpa2 合起來就是脊椎動物裡叫 thyrostimulin 的激素。敲低 Gpb5 之後長期記憶垮了（圖 3c），敲低它的夥伴 Gpa2 也一樣（延伸資料圖 5g、5h）；而它的受體 **Lgr1** 專一出現在蕈狀體 α/β 葉的軸突上（圖 3e），在 α/β KC 敲低 Lgr1，長期記憶同樣垮了（圖 3f）。

作者還量了蕈狀體的「開工跡象」：訓練後兩小時內，KC 軸突消耗丙酮酸（細胞的一種燃料）的速率會上升（圖 3d 左）。

**這個速率怎麼量出來的要先講，否則圖會看反。** 作者不是直接量消耗，而是突然用藥把粒線體（燒掉丙酮酸的地方）關掉，再看丙酮酸在細胞裡**堆積得多快**——堆得越快，表示原本燒得越凶。所以圖上「上升得陡」＝「本來消耗得多」。**只要把糖感測器上的 Gr43a 或 Gpb5 敲低，這個上升就不見了**（圖 3d 中、右）；換成涵蓋整個蕈狀體的驅動品系敲低 Lgr1，也一樣（圖 3g）。

**第五步：被騙的不只是記憶，還有食慾**

既然腦子以為自己餓了，果蠅的進食行為會不會也跟著改變？會。間隔訓練之後，果蠅對蔗糖的偏好大幅上升（圖 4b），集中訓練則沒有（圖 4c）。而且**同一條訊號路**（Gr43a、Gpb5、Lgr1）被敲低時，這個食慾變化也跟著消失（圖 4d–f）。

**最後一步：繞過間隔效應**

如果「把感測器調回飢餓模式」真的是間隔訓練之所以有效的一部分，那麼直接替果蠅做掉這一步，應該可以用更少的訓練換到長期記憶。作者把糖感測器上接收抑制訊號的受體（TkR99D）敲低，結果：**只做兩個回合的間隔訓練，就測得到 24 小時記憶，而對照組測不到**（圖 5a）。用溫度暫時關掉上游抑制者三小時，效果一樣（圖 5c 左）——但如果那三小時不給食物，效果就不見了（圖 5c 右），再次說明「吃」這個輸入不能省。

**最容易被誤讀的一點。** 本篇講的是**鞏固的開關**，不是**記憶的內容**。糖感測器沒有參與「哪個氣味配了電擊」的編碼——單次訓練後 3 小時測的記憶、集中訓練後 24 小時測的記憶，不論怎麼動這條路都完好無損（本篇**沒有做訓練後幾分鐘的即時測驗**：方法節寫明測驗是單次訓練後 3 小時、集中或間隔訓練後 24 小時）。它管的是「這筆紀錄要不要花力氣謄進永久檔案」。另外，「吃東西」在本篇是**必要條件**，不是獎賞：訓練裡沒有任何食物，果蠅也沒有把氣味和食物連起來。

---

## 專業文

**本頁用語**：

| 詞 | 本頁的用法 |
|---|---|
| Gr43a 神經元 | 表現果糖受體 Gr43a 的腦內神經元，每側四顆（引言）。`brain Gr43a^GAL4^` 指 `Gr43a^GAL4^` 敲入品系加上 `Cha^7.4kb^-GAL80`，把表現限制在腦內 |
| dFB 神經元 | 扇形體背層（dorsal fan-shaped body）神經元。吃飽時有大振幅自發鈣震盪，放出 tachykinin（Tk）抑制 Gr43a 神經元。**FlyWire 型別為 vDeltaA**；作者在 FlyWire 裡認定的共 21 顆（補充表 7），補充表 8 把這個型別的預測傳遞物質標為麩胺酸 |
| 去抑制（disinhibition） | 甲壓住乙、丙把甲關掉，乙因而恢復活性；本篇的三層結構是 FB.5/6 → dFB → Gr43a |
| 不對稱體（asymmetric body） | 中央複合體旁的一個小區，九成以上的野生型果蠅只有單側有它；本篇兩條上游輸入都在這裡與 dFB 接觸 |
| Janus 神經元 | 不對稱體（asymmetric body）中接到 dFB 的麩胺酸神經元，前人報告牠們在飽足時啟動 dFB 的鈣震盪 |
| FB.5／FB.6 | FlyWire 連結體中一對預測為膽鹼性、接到 dFB 的神經元，本篇以 split-GAL4 品系 SS01491 操作。**FlyWire 型別為 CB.FB2G0**，是一對孿生神經元；對那 21 顆 dFB 的突觸共 147 個（補充表 8） |
| Gpa2–Gpb5 | 糖蛋白激素兩個次單元組成的異二聚體，脊椎動物同源物稱 thyrostimulin；受體為 Lgr1 |
| 5× spaced／5× massed／1× | 五回合間隔 15 分鐘（全程約 1 小時 30 分）／五回合連續（約 20 分鐘）／單回合（約 4 分鐘） |
| CS+／CS− | 訓練時配了電擊（或糖）的氣味／同時出現、但沒有配的對照氣味 |
| 記憶分數 | （CS− 臂的果蠅數 − CS+ 臂的果蠅數）÷ 兩臂總數，再把兩種氣味互換當 CS+ 的兩組平均。**嫌惡記憶為正值** |
| 蔗糖偏好指數 | （咬蔗糖的次數 − 咬洋菜的次數）÷ 兩者之和，單隻果蠅一個值 |
| Shi^ts^ | 升溫 33 °C 暫時阻斷神經傳遞（[[e-shibire-ts]]） |
| TrpA1 | 升溫 31 °C 強迫神經元活動（[[e-dtrpa1]]） |
| TARGET 系統 | `tub-GAL80^ts^` 壓住 GAL4，成蟲期升溫 30.5 °C 三天才誘發 RNAi（[[e-gal80ts]]） |
| 標記 | `※ 推論`＝本庫推得、原文沒明說；`？待查`＝要靠其他資料確認 |

### 一、概述

**主要問題：** 內在營養感測器的作用是否超出「與食物有關的行為」？具體地說，在一個完全不涉及食物線索、而且果蠅全程飽食的嫌惡制約作業裡，腦內的糖感測器是否為長期記憶（LTM）所必需？

**重要性：** 果蠅 LTM 的代謝成本很高，前人（本篇引 Plaçais 2017、de Tredern 2021 等）已經指出間隔訓練會抬高蕈狀體 KC 的粒線體丙酮酸攝取與戊醣磷酸路徑的葡萄糖消耗。但「能量從哪裡來、由誰授權動用」一直沒有迴路層次的答案。本篇把這個授權訊號定位到一組**蕈狀體以外**的感測神經元，並且說明它如何被學習經驗（而非營養狀態）重新設定。

**發表當時的領域現狀（2026 年）：** Gr43a 神經元作為腦內果糖感測器由 Miyamoto et al. 2012（*Cell*）建立；吃飽時由 dFB 神經元經 Tk 抑制、Janus 神經元在飽足時啟動 dFB，由 Musso et al. 2021（*Sci Adv*）建立。間隔效應（spacing effect）本身是跨物種的認知現象（本篇引 Smolen et al. 2016）。趨向 LTM 需要進食後的營養訊號，也已有前人結果（本篇引 Musso 2015 等）。本篇把這兩條線接起來。

### 二、方法

```mermaid
flowchart TD
  A["果蠅：&lt;5 日齡、18 °C 飼育<br/>嫌惡實驗為混性別群體；成像用雌蠅"] --> B["嗅覺制約（barrel 機）<br/>CS+ 1 min ＋ 12 × 5 s、60 V 電擊<br/>45 s 後 CS− 1 min<br/>氣味：3-辛醇／4-甲基環己醇，2.79 × 10⁻¹ g l⁻¹"]
  B --> C1["1× ≈ 4 min"]
  B --> C2["5× massed ≈ 20 min"]
  B --> C3["5× spaced：5 回合、ITI 15 min，≈ 1 h 30 min"]
  C3 --> D["訓練後處理：食物／禁食、33 °C（Shi^ts^）、31 °C（TrpA1）"]
  D --> E1["T 迷宮測驗：1 min 黑暗二選一<br/>24 h（間隔／集中）或 3 h（單次）"]
  D --> E2["雙光子活體成像<br/>Gr43a：GCaMP3／6s，浴槽加果糖 75／20 mM<br/>dFB：GCaMP6f，自發活動"]
  D --> E3["代謝成像：Pyronic（丙酮酸）＋疊氮鈉 5 mM<br/>FLII12Pglu-700μδ6（葡萄糖）＋ validamycin A 4 mM"]
  D --> E4["FlyPAD 二選一取食：0.6 M 蔗糖＋1% 洋菜 vs 1% 洋菜，60 min"]
```

**幾個參數只寫在方法節，正文沒有：** 訓練用的 barrel 機一次可平行訓練六組，氣流固定 2 l min⁻¹；RNAi 以 TARGET 系統在 0–2 日齡成蟲 30.5 °C 誘發 3 天；趨向制約的糖獎賞是前一晚塗在管壁上風乾的 1.5 M 蔗糖；丙酮酸成像的讀數是疊氮鈉注入後訊號上升段 10–70% 之間的斜率；葡萄糖成像因為下降非線性，改以 200–900 s 的曲線上面積（AOC）當指標；鈣成像的反應值是「加糖到紀錄結束」的平均。**RNAi 的效率以 RT–qPCR 驗證（Supplementary Tables 5、6）；本庫 2026-12-01 已取得，11 條的敲低幅度與一個重要保留（量的是 elav-GAL4、不是實際用的品系）見「問題與限制」第 2 條。**

**統計：** 兩組比較用雙尾未配對 t 檢定；多組用單因子 ANOVA ＋ Tukey（圖 1c 用雙因子 ANOVA ＋ Šidák）；FlyPAD 的偏好指數因分布非常態改用 Mann–Whitney U 與 Kruskal–Wallis ＋ Dunn。樣本數依循先前研究，**沒有做檢力分析**；實驗者未盲化，分組依基因型所以無法隨機分派（Reporting Summary 與方法節都寫明）。

### 三、結果

#### 3.1 糖感測器在訓練後 0–3 小時被需要，而且需要的是「開始進食的那一刻」

四組 Shi^ts^ 實驗（圖 1a）：0–3 h 阻斷毀掉 24 h 記憶（n = 12、11、13，F₂,₃₃ = 12.18，P = 0.0001）；3–6 h 阻斷（F₂,₃₀ = 0.20，P = 0.82）與 6–9 h 阻斷（延伸資料圖 1d）都無影響。把食物在 0–3 h 拿走、阻斷同時進行時，記憶正常（F₂,₃₀ = 0.54，P = 0.58）；把禁食放在 0–3 h、阻斷改到 3–6 h（也就是果蠅重新吃得到東西的那一段），記憶又垮（F₂,₃₀ = 8.78，P = 0.001）。

野生型只要訓練後持續禁食，間隔訓練的 24 h 記憶就下降（t₂₂ = 3.19，P = 0.004），集中訓練的 24 h 記憶不受影響（t₂₂ = 0.09，P = 0.92）。禁食果蠅以 TrpA1 強迫 Gr43a 神經元活動 1 小時可救回記憶（雙因子 ANOVA，n 各 16–17）。餵食救援有食物種類的專一性：訓練後 24 小時只給 1 M 蔗糖或 1 M 葡萄糖，記憶與正常餵食組沒有差異；給椰子油則顯著較低（t₂₅ = 2.46，p = 0.02；延伸資料圖 1h）。

#### 3.2 間隔訓練讓飽食果蠅的糖感測器恢復果糖反應

餓 24 小時的果蠅對浴槽果糖有大而持久的鈣反應，飽食果蠅沒有（t₂₂ = 2.50，P = 0.02；圖 1d）。飽食但做過 5× 間隔訓練的果蠅反應回來，與未配對協定組有顯著差異（t₃₂ = 3.21，P = 0.003；圖 1e）；改用較靈敏的 GCaMP6s 與生理濃度的 20 mM 果糖重現（t₂₅ = 2.24，p = 0.03）。集中訓練不能恢復（t₂₂ = 0.02，p = 0.97）。恢復的時間窗：訓練後 3 小時仍在（t₃₇ = 2.71，p = 0.01），6 小時消失（t₁₈ = 0.40，p = 0.69）；行為上，訓練後 6 小時才給食物就形成不了 LTM（t₂₅ = 3.34，p = 0.002）。

#### 3.3 去抑制的迴路：mAchR-B 與 FB.5/6

間隔訓練讓 dFB 神經元的自發鈣振幅下降（n = 19 與 21，t₃₈ = 3.83，P = 0.0005），功率頻譜整體降低（圖 2a）。TrpA1 強迫 dFB 活動 1 小時毀掉 LTM（F₂,₃₃ = 15.95，P = 0.00001），對集中訓練與單次訓練的記憶無影響，並以另外三個驅動品系重現（延伸資料圖 3b）。同樣的活化也讓訓練後的果糖反應消失（t₂₅ = 0.28，P = 0.77）。

Janus 神經元活化不影響 LTM（F₂,₃₃ = 1.14，P = 0.33）。在 dFB 敲低 mAchR-B 則毀掉 LTM（F₂,₃₃ = 10.28，P = 0.0003），並且**使間隔訓練不再壓低 dFB 的鈣活動**（t₃₀ = 0.58，P = 0.57；同批的無 RNAi 陽性對照 t₃₀ = 3.69，p = 0.0009）。FlyWire 中 FB.5/6 對 dFB 的突觸共 **89 個**，位於不對稱體後部（圖 2g）；在 FB.5/6 敲低 ChAT（F₂,₃₈ = 9.60，P = 0.0004）或以 Shi^ts^ 阻斷 3 小時（F₂,₃₆ = 18.32，P = 3 × 10⁻⁶）都毀掉 LTM，雌雄皆然，而集中與單次訓練的記憶不受影響。

**FB.5/6 是怎麼被找出來的（2026-12-02 依 Supplementary Note 與補充表 7、8 補寫）。** 作者的入口是前人已知的 Janus 神經元：在 FlyWire 搜 `H-neuron`，得到 SA1（11 顆，細胞體在右半腦）與 SA2（9 顆，左半腦）兩個型別，都伸進不對稱體。看 SA1／SA2 的下游，**dFB 神經元在 FlyWire 裡的型別名稱是 vDeltaA**；取 SA1 或 SA2 下游中屬於 vDeltaA 的細胞，得到 **21 顆**（補充表 7 列出細胞編號），全部接到 SA1，其中 19 顆也接到 SA2。接著排這 21 顆的上游型別（補充表 8，前十名，括號內是佔全部輸入突觸的比例）：vDeltaA 自己互連 482 個（22%）／25 個夥伴、SA1 353 個（16%）、SA2 308 個（14%）、CB.FB8D2 187 個（9%）、hDeltaD 158 個（7%）、**CB.FB2G0 147 個（7%）**、CB.FBTI1 138 個（6%）、CB.FB9C0 120 個（6%）、SA3 86 個（4%）、CB.FB8E1 55 個（3%）。前十名合計 2,034 個（本頁加總）；依 vDeltaA 的 482 ＝ 22% 反推，全部輸入約 2,190 個（※ 推論，本頁計算）。十個型別裡只有兩個被預測為膽鹼性（hDeltaD 與 CB.FB2G0），其餘預測為麩胺酸；作者排除 hDeltaD，理由是它同時是 vDelta 神經元的頭號輸出對象、而且在 dFB 區以外沒有任何連結，看起來是 dFB 內部的局部迴路。**剩下的 CB.FB2G0 就是 FB.5 與 FB.6 這一對孿生神經元**：大量輸入來自上原腦，突觸的前後端都落在腹側扇形體與不對稱體，而與 dFB 的接觸基本上都在不對稱體。那 21 顆 dFB 裡有 **13 顆直接接受 FB.5/6 的輸入**，另外 4 顆再經其中一顆多隔一個突觸。驅動品系 SS01491 是用 NeuronBridge 搜出來的最佳匹配，古典 GAL4 品系裡找不到夠專一的。

**這段補充資料裡有一件值得記下來的事：補充表 8 把 vDeltaA（也就是 dFB）的預測傳遞物質標成麩胺酸**，而本篇的機制講的是 dFB 放出 Tk 這個胜肽去壓住糖感測器。兩者並不互斥（胜肽與小分子傳遞物質可以由同一顆細胞共同釋放），但**本篇完全沒有討論 dFB 的麩胺酸輸出**，那條輸出去了哪裡、在這個迴路裡有沒有角色，論文沒有說：`？待查`。

#### 3.4 訊號分子：Gpa2–Gpb5 與 α/β 葉上的 Lgr1

在腦內 Gr43a 神經元敲低 Gr43a 受體毀掉 LTM（F₂,₄₀ = 10.11，P = 0.0003），以第二個不重疊的 RNAi 與另一個驅動品系重現；敲低 Gr64a（另一個糖受體）無影響；敲低 corazonin（Crz）也無影響。從約 60,000 顆細胞的公開單細胞轉錄組中挑出約 **10–12 顆**同時強表現 Gr43a 與 Crz 的細胞，發現 Gpb5 穩定高表現。抗體染色確認 Gpb5 在 Gr43a 細胞體內，RNAi 後螢光強度降到約 0.15（t₉ = 7.06，P = 0.00006）。敲低 Gpb5（F₂,₃₃ = 14.7，P = 0.00002）或 Gpa2（F₂,₃₃ = 8.23，p = 0.001）都專一毀掉 LTM。

受體端：Lgr1–HA 敲入品系顯示染色只出現在 α 與 β 葉（圖 3e），c739-GAL4 驅動 Lgr1 RNAi 後 HA/nc82 比值降到約 0.36（t₁₂ = 5.04，P = 0.0003）。在 α/β KC 敲低 Lgr1 毀掉 LTM（F₂,₃₃ = 20.55，P = 2 × 10⁻⁶）。

代謝讀數：對照組間隔訓練後丙酮酸消耗速率由約 1.05 升到約 1.85 a.u.（t₁₇ = 4.70，P = 0.0002）；Gr43a 敲低（t₁₆ = 0.39，P = 0.70）或 Gpb5 敲低（t₁₇ = 0.73，P = 0.47）後此上升消失。葡萄糖消耗的對應結果見延伸資料圖 6a（對照 t₄₈ = 4.81，p = 0.0001；Gr43a 敲低 t₂₅ = 1.13，p = 0.26；**Gpb5 敲低 t₂₀ = 2.06，p = 0.05**）。MB 端：Lgr1 敲低也使丙酮酸上升消失（對照 t₁₃ = 3.68，P = 0.002；敲低 t₁₄ = 0.05，P = 0.96）。**但這一組的驅動品系是 VT30559-GAL4，不是行為實驗用的 c739-GAL4**：圖 3g 與延伸資料圖 6d 的圖說都寫 `in MB neurons`，圖上的基因型也是 VT30559；正文卻寫成 `Lgr1 knockdown in α/β MB neurons prevented the increased pyruvate metabolism and glucose consumption`（第 482 頁）。**「受體在 α/β、代謝也在 α/β」這條鏈，代謝那一半其實沒有做到 α/β 的解析度。**

#### 3.5 進食行為：間隔訓練讓飽食果蠅表現得像餓過

FlyPAD 二選一取食：5× 間隔訓練後雌蠅的蔗糖偏好顯著高於未配對組（n = 32、33，U = 236，P = 0.007），集中訓練無差異（U = 220，P = 0.81）；雄蠅同向（U = 403，p = 0.02）。敲低 Gr43a（H = 12.50，P = 0.0019）、Gpb5（H = 11.90，P = 0.0026）或 α/β 的 Lgr1（H = 8.46，P = 0.01）都削弱這個效應。

#### 3.6 繞過間隔效應

敲低 Gr43a 神經元上的 Tk 受體 TkR99D 後，5× 間隔訓練的 24 h 記憶沒有增加（F₂,₂₁ = 0.43，P = 0.65），但 **2× 間隔訓練就產生了 24 h 記憶**（F₂,₃₃ = 4.54，P = 0.018），分數與同批野生型 5× 間隔訓練相當（圖 5a 右，約 31 對約 34，※ 從圖判讀）。成像對應：2× 間隔訓練在 TkR99D 敲低果蠅恢復果糖反應（t₂₅ = 3.11，P = 0.004），對照組沒有（t₂₂ = 0.99，P = 0.33）。以 Shi^ts^ 在 2× 間隔訓練後阻斷 dFB 3 小時也造成同樣的促進（F₂,₃₃ = 7.46，P = 0.002），而**同一段時間不給食物就沒有促進**（F₂,₃₃ = 0.01，P = 0.98）。

### 四、討論

**主張一：記憶鞏固由一個 AND 閘控制，兩個輸入是「感測能力」與「糖的攝入」。** 這是本篇最強的主張，四條獨立證據支持（阻斷時間窗、禁食、TrpA1 救援、2× 繞過），而且「禁食毀掉 LTM」完全不涉及基因操作。弱點在於 AND 閘是形式化的描述，不是量測到的運算：沒有任何實驗同時把兩個輸入做連續調節並觀察輸出。

**主張二：間隔效應的一部分等同於「把糖感測器騙回飢餓狀態」。** 證據是 2× 間隔訓練在去抑制後就足夠（圖 5a、5c）。評價：這是**充分性**的證據，不是必要性的證據——它顯示「去抑制 ＋ 進食」可以替代第 3–5 個訓練回合，但沒有證明正常的 5× 間隔訓練之所以有效**只**因為這一步。作者的用語（"amounts to"、"integral to"）比資料略強。另外，5× 間隔訓練在 TkR99D 敲低果蠅身上**沒有**變得更好（天花板效應，作者自己指出），所以這條路只能解釋「從不夠到夠」的那一段。

**主張三：訊號分子是 Gpa2–Gpb5，作用在 α/β KC 的 Lgr1。** 證據是兩端各自的 RNAi ＋ 受體定位 ＋ 代謝讀數的一致消失。弱點：**沒有量過激素的釋放**（抗體染色量的是細胞內存量），也沒有在這條激素路徑上做救援（例如在 Gpb5 敲低背景下直接給激素或強迫活化 Lgr1；本篇另外兩處的「救援」是 TrpA1 強迫 Gr43a 活動與餵糖，見圖 1c 與延伸資料圖 1h）。「直接的激素作用」這句話在原文裡用的是 "argue for"，不是證明。

**主張四：這條路同時解釋了記憶與食慾。** 圖 4 的三組敲低都同時削弱蔗糖偏好。評價：這建立了共用的訊號路，但**沒有驗證兩者的因果方向**——「吃得多」與「記得久」是否互為因果，本篇沒有做分離實驗（例如限制進食量但保留感測器活性）。延伸資料圖 10c 把它畫成一個「self-sustained loop（自我維持的迴圈）」，**那個迴圈是模型，不是量測結果**。

**主張五：這是「情緒性進食」的迴路基礎。** 這是推測，作者自己用了 "resembling what is often designated in humans as emotional eating"。本頁不把它當結論。

### 五、問題與限制

1. **沒有任何蕈狀體的神經活動資料。** 全篇沒有電生理；蕈狀體那一端只量了代謝速率。所以「記憶痕跡在 α/β 被鞏固」這件事本篇沒有直接觀察，只能從行為與代謝推得。
2. **RNAi 的敲低幅度（2026-12-02 依補充表 5 補上，但有一個重要保留）。** 補充表 5 用 RT–qPCR 量了 11 條 RNAi 的 mRNA 下降幅度，**全部是在泛神經元驅動品系 elav-GAL4 底下量的，不是行為實驗實際用的那些品系**：Lgr1 JF02659 降 50%、Lgr1 KK104877 降 80%、Gr43a HMC05754 降 75%、Gr43a KK113182 降 83%、Gpb5 vsh330796 降 60%、Gpb5 自製品系降 52%、TkR99D HMC03749 降 51%、TkR99D GD375 降 60%、Gpa2 vsh330752 降 63%、Crz JF02023 降 62%、Gr64a vsh330092 降 50%（n = 4–8，雙尾未配對 t 檢定，p 由 0.0007 到 0.04）。另有五條沒有測、引前人報告：Crz KK110968、Gr64a KK112930、mAchR-B HMS05691、mAchR-B KK107137、ChAT JF01877。**所以陰性結果的解讀變成這樣**：Gr64a 與 Crz 各有一條品系測到只降一半左右（50%、62%），敲低並不完全，「真的沒有作用」與「敲低不足」還是分不開；而那些數字是在 elav-GAL4 下量的，換成 Gr43a 神經元專一的品系之後還剩多少，本篇沒有資料（`？待查`）。
3. **跨基因型的「效果消失」沒有交互作用檢定。** 圖 3d、3g、延伸資料圖 6a 的作法是各基因型內部各做一次 t 檢定，顯著／不顯著並列。**「敲低消除了效果」在統計上需要交互作用項，本篇沒有做。** 尤其延伸資料圖 6a 的 Gpb5 敲低組 p = 0.05（本頁重算 t₂₀ = 2.06 的雙尾 p ≈ 0.053），被歸類成「效果消失」，但它與顯著的界線幾乎重合。
4. **延伸資料圖 1h 的三組救援各只有兩根柱子（正常餵食 vs 該食物），沒有同批的禁食對照。** 因此「蔗糖與葡萄糖救回了 LTM」是靠「與正常餵食組**沒有**顯著差異」推得的，不是靠與禁食組的正向對比；而椰子油那一組的顯著差異（p = 0.02）只告訴我們它比正常餵食差。
5. **圖 5a 的「與野生型 5× 相當」沒有統計支持。** 右半格（2×）有四根柱子，而 F₂,₃₃ 對應三組；圖 5c 與延伸資料圖 9b、9d 的圖說都寫明野生型 5× 那一組「未納入統計分析」，圖 5a 的圖說沒寫，但自由度顯示同樣排除。「comparable」因此是目視比較。
6. **「2× 間隔訓練在對照組不產生顯著記憶」的依據在 Supplementary Table 4**，本庫未取得，無法查核那是哪一種檢定（`？待查`）。
7. **FB.5/6 的操作有脫靶風險，作者自己點名。** SS01491 另外標記三對雌性專一的 PC1 神經元；作者的處理是雌雄分開分析（延伸資料圖 4f、4g），兩性都有效果。這處理得當，但仍不是細胞層級的專一性。
8. **dFB 的抑制來源沒有閉環。** 作者寫明「完整的迴路仍待釐清」：本篇沒有量過 FB.5/6 在間隔訓練後的活動，也沒有量過牠們釋放乙醯膽鹼。從「間隔訓練」到「FB.5/6 活化」之間是空的。
9. **本頁稽核出來、論文自己沒有處理的問題：圖 1c 的雙因子 ANOVA 自由度與實驗設計對不上。** 圖說寫 `F^genotype^₂,₉₂ = 3.55`、`F^feeding status^₂,₉₂ = 19.23, P = 0.0003`、`F^interaction^₁,₉₂ = 3.00, P = 0.05`。但該實驗是 3 種基因型 × 2 種餵食條件：基因型的分子自由度應為 2、餵食條件應為 1、交互作用應為 2。**圖說把餵食條件與交互作用的自由度標反了。** 旁證是算出來的 P 值：F(2, 92) = 3.00 的 P ≈ 0.055（圖說寫 0.05，相符），而 F(1, 92) = 3.00 的 P ≈ 0.087（不符）。另外 F(1, 92) = 19.23 的 P ≈ 3 × 10⁻⁵、F(2, 92) = 19.23 的 P ≈ 1 × 10⁻⁷，兩者都不是圖說寫的 0.0003（`？待查`：是否 Prism 報的是另一種修正後的值）。這不影響結論的方向（救援效果在圖上很清楚），但引用該圖的統計值時要注意。
10. **本頁稽核出來的第二項：三處圖號交叉引用指錯了圖。** 延伸資料圖 3d 的圖說寫「Positive control for Fig. 3c」，但該組實驗是 dFB 活化後 Gr43a 的果糖反應，對應的是 **圖 2c**（圖 2c 的圖說也正確地指回延伸資料圖 3d）。延伸資料圖 4d 的圖說寫「Positive control for Fig. 4f」，而該組是 dFB 鈣活動的無 RNAi 對照，對應的是 **圖 2f**。第三處在正文第 480 頁：`the split-GAL4 line SS01491 targets these neurons (Extended Data Fig. 4d)`，而 SS01491 的表現樣式在 **延伸資料圖 4e**。三處都是單篇自身不一致，已登記於 [[syn-contradictions]] 第二節。
11. **本頁稽核出來的第三項：樣本量的兩種寫法不一致。** 方法節寫「Groups of 20–50 flies」，圖 1a 的圖說寫「each datapoint is derived from two groups of typically 30–50 flies, as described in the Methods」。圖說自稱依照方法節，兩個範圍卻不同。
12. **本頁稽核出來的第四項，也是四項裡最實質的一項：代謝實驗的驅動品系與正文的敘述不符**（見 3.4 節末）。正文寫「在 α/β 敲低 Lgr1」，圖 3g 與延伸資料圖 6d 用的卻是 VT30559-GAL4、圖說寫 `in MB neurons`。**它直接降低了「代謝效果定位在 α/β」這個結論的空間解析度。**
13. **另外兩處輕微的不一致：** 正文第 479 頁寫 RNAi 誘發是「30 °C 三天」，方法節寫 30.5 °C；圖 5 的圖說寫 RNAi 編號 `HMC003749`，延伸資料圖 9a 寫 `HMC03749`（少一個 0）。

### 六、未來

**作者自陳的方向：** 完整釐清「間隔訓練如何把抑制性膽鹼輸入打開」這一段迴路；檢驗糖感測的 AND 閘是否為跨物種的普遍機制（作者認為間隔效應的廣泛存在是個提示）；以及 Gr43a 神經元的下游在進食與記憶之外是否還有別的作用。

**本庫關注的後續：** (a) 本篇的「訓練後時間窗」與 [[s-ichinose-2015-reward-recurrent-circuit]] 的「訓練後第一小時需要 PAM-α1／MBON-α1 迴圈」在時間上重疊，**兩條路是否同一件事的兩端，庫內沒有來源可以回答**（`？待查`）。(b) 本篇把 LTM 的代謝需求當成前提。**2026-12-04 加入 [[s-roussel-2026-nadph-flim-metabolism]] 之後，庫內有了第二篇代謝來源，但讀數與部位都不同（[[syn-contradictions]] 3.52）**；要評價圖 3d、3g 的**方法**，仍然需要收錄 Plaçais 2017 或 de Tredern 2021。(c) α/β KC 上 Lgr1 的定位可以接到 [[e-kenyon-cell]] 與 [[c-mb-compartment]]：Lgr1 是**葉**層級的標記，不是區室層級，本篇沒有分辨 α1／α2／α3 之間有無差異。

**尚未被回答的：** 激素實際釋放了多少、在哪裡擴散、花多久走到蕈狀體，本篇一概沒有量。「hormonal action」在本篇是由「感測器不在蕈狀體附近 ＋ 兩端的遺傳操作效果一致」推得的，不是直接觀察。

---

## 圖

### 圖 1

![Figure 1：進食活化腦內 Gr43a 神經元，使長期記憶得以形成](../../assets/frances2026-fig1.jpg)

<small>圖片出處：Francés, R., Comyn, T., Desnous, C. et al. *Nature* 654:476–484 (2026)，Figure 1。© 2026 作者，依 CC BY-NC-ND 4.0 授權非商業重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13253336/)。</small>

> **原圖說（Fig. 1）：** Food intake after spaced training activates brain Gr43a neurons to allow LTM formation. **a**, Schematic and results of experiments measuring LTM performance in flies subjected to different combinations of silencing of brain Gr43a neurons expressing Shi^ts^ and periods of restricted food access. In all cases, the flies were fed ad libitum before training (*n* = 12, 11 and 13, *F*₂,₃₃ = 12.18, *P* = 0.0001 (i); *n* = 11, *F*₂,₃₀ = 0.20, *P* = 0.82 (ii); *n* = 11, *F*₂,₃₀ = 0.54, *P* = 0.58 (iii); *n* = 11, *F*₂,₃₀ = 8.78, *P* = 0.001 (iv); each datapoint is derived from two groups of typically 30–50 flies, as described in the Methods). **b**, The effect of continuous food deprivation on 24 h memory in wild-type flies after spaced training (*n* = 12, *t*₂₂ = 3.19, *P* = 0.004) or massed training (*n* = 12, *t*₂₂ = 0.09, *P* = 0.92). **c**, The combined effect of food deprivation and 1 h activation of brain Gr43a neurons after spaced training as illustrated (two-way analysis of variance (ANOVA); *n* = 17, 17, 16, 16, 16 and 16; *F*^genotype^₂,₉₂ = 3.55, *P* = 0.03; *F*^feeding status^₂,₉₂ = 19.23, *P* = 0.0003; *F*^interaction^₁,₉₂ = 3.00, *P* = 0.05). **d**, Time traces and quantification (*n* = 12, *t*₂₂ = 2.50, *P* = 0.02) of the calcium response in starved or fed flies to bath application of fructose to brain Gr43a neurons, recorded using two-photon in vivo imaging; typical region of interest is indicated on one example. Scale bar, 10 μm. **e**, The calcium response as in **d**, comparing fed flies subjected to spaced training and to the unpaired spaced protocol (*n* = 18; 16, *t*₃₂ = 3.21, *P* = 0.003). Data are mean ± s.e.m. *P* values were calculated using one-way ANOVA followed by Tukey's pairwise comparisons (**a** and **b**), two-way ANOVA followed by Šidák pairwise comparisons (**c**) or two-tailed unpaired *t*-tests (**d** and **e**); pairwise comparisons: \**P* < 0.05, \*\**P* < 0.01, \*\*\**P* < 0.001; NS, not significant (*P* > 0.05).

**圖說中譯：** **a**，以 Shi^ts^ 阻斷腦內 Gr43a 神經元並搭配不同食物取用期間的 LTM 實驗示意圖與結果；所有組別在訓練前都任意取食。**b**，野生型果蠅間隔訓練或集中訓練後持續禁食對 24 小時記憶的影響。**c**，禁食與訓練後 1 小時活化腦內 Gr43a 神經元的合併效果（雙因子 ANOVA）。**d**，飢餓或飽食果蠅的腦內 Gr43a 神經元對浴槽加果糖的鈣反應時間曲線與定量（雙光子活體成像；單一範例上標出典型的感興趣區；比例尺 10 μm）。**e**，同 **d** 的鈣反應，比較飽食、接受間隔訓練與接受未配對間隔協定的果蠅。資料為平均值 ± 標準誤。

**解讀：**

**這張圖真正該看的是 a 的第三、第四組，不是第一組。** 第一組（0–3 h 阻斷毀掉記憶）只說明「有一段時間窗」；真正把「時鐘」與「進食」拆開的是第三、第四組——同樣阻斷三小時，結果完全相反，差別只在那三小時裡有沒有食物。**這是全篇論證的樞紐**，而它在圖上被放在不顯眼的位置。

**c 的六根柱子要兩兩成對讀，而不是六組並列。** 白（對照基因型）、藍（實驗組）、灰（對照基因型）各一對，每對左為任意取食、右為禁食。對照基因型禁食後掉下來（白 * ；灰 \*\*\*），實驗組禁食後沒掉（NS）——**救援的證據是「不顯著」**，所以第 3 條限制在這裡也適用。另外值得注意的是兩組對照基因型禁食後的分數差很多（白約 15、灰約 4；掉幅分別約 16 與約 30，※ 從圖判讀），論文沒有討論這個差異。

**d 與 e 的縱軸相同但實驗設計不同，不要當成同一組資料的延伸。** d 比較的是「飢餓 vs 飽食」的天然狀態差異，e 比較的是「飽食＋間隔訓練 vs 飽食＋未配對」。**e 的對照組是未配對協定，不是飽食未訓練組**；所以 e 能說「學習造成了恢復」，不能直接說「恢復到飢餓果蠅的程度」——那個比較跨越了兩個獨立實驗（作者在正文寫 "of the same magnitude as in naive fasted flies"，※ 推論：這是跨實驗的目視比較，論文沒有做統計檢定）。

**統計的自由度標示有誤，見第五節第 9 條。**

### 圖 2

![Figure 2：間隔訓練在飽食狀態下使果糖感測神經元去抑制](../../assets/frances2026-fig2.jpg)

<small>圖片出處：Francés, R., Comyn, T., Desnous, C. et al. *Nature* 654:476–484 (2026)，Figure 2。© 2026 作者，依 CC BY-NC-ND 4.0 授權非商業重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13253336/)。</small>

> **原圖說（Fig. 2）：** Spaced training disinhibits fructose-sensing neurons despite satiety. **a**, Spontaneous activity in dFB neurons. Calcium signals in dFB neurons were recorded using two-photon in vivo imaging within 1 h after the indicated conditioning; a typical region of interest is indicated on one example image. Scale bar, 40 μm. Shown are two individual time traces, the average power spectra across all collected flies and a comparison of signal amplitudes (*n* = 19 and 21, *t*₃₈ = 3.83, *P* = 0.0005). **b**, The effect of dFB neuron activation on LTM (*n* = 12, *F*₂,₃₃ = 15.95, *P* = 0.00001). **c**, The effect of 1 h dFB neuron activation after conditioning on Gr43a neuron fructose response (*n* = 14 and 13, *t*₂₅ = 0.28, *P* = 0.77). Genotypic controls assayed in parallel are shown in Extended Data Fig. 3d. **d**, The effect of Janus neuron activation on LTM (*n* = 12, *F*₂,₃₃ = 1.14, *P* = 0.33). **e**, The LTM performance of flies with *mAchR-B* knockdown (RNAi KK107137) in dFB neurons (*n* = 12, *F*₂,₃₃ = 10.28, *P* = 0.0003). **f**, Power spectra and amplitude of calcium activity after conditioning in dFB neurons with *mAchR-B* knockdown (*n* = 16, *t*₃₀ = 0.58, *P* = 0.57). Genotypic controls assayed in parallel are shown in Extended Data Fig. 4d. **g**, FB.5 and FB.6 neurons (grey) and a sample of 7 dFB neurons (yellow) from FAFB dataset, visualized using FlyWire. The 89 synapses (red dots in the inset) from FB.5/6 neurons to dFB neurons are located in the posterior part of the asymmetric body. **h**, The effect of *ChAT* knockdown (RNAi JF01877) in FB.5/6 neurons on LTM (*n* = 11, 14 and 16, *F*₂,₃₈ = 9.60, *P* = 0.0004). **i**, The effect of 3 h silencing of FB.5/6 neurons on LTM (*n* = 13, *F*₂,₃₆ = 18.32, *P* = 3 × 10⁻⁶). Data are mean ± s.e.m.

**圖說中譯：** **a**，dFB 神經元的自發活動；鈣訊號以雙光子活體成像在指定制約後 1 小時內記錄（比例尺 40 μm），圖中為兩條個別時間曲線、所有果蠅的平均功率頻譜，以及訊號振幅的比較。**b**，活化 dFB 神經元對 LTM 的影響。**c**，制約後活化 dFB 神經元 1 小時對 Gr43a 神經元果糖反應的影響（同批的基因型對照見延伸資料圖 3d）。**d**，活化 Janus 神經元對 LTM 的影響。**e**，在 dFB 神經元敲低 *mAchR-B* 的果蠅的 LTM 表現。**f**，敲低 *mAchR-B* 的 dFB 神經元在制約後的鈣活動功率頻譜與振幅（同批基因型對照見延伸資料圖 4d）。**g**，FAFB 資料集中的 FB.5 與 FB.6 神經元（灰）與 7 顆 dFB 神經元的取樣（黃），以 FlyWire 呈現；FB.5/6 到 dFB 的 89 個突觸（插圖中的紅點）位於不對稱體的後部。**h**，在 FB.5/6 神經元敲低 *ChAT* 對 LTM 的影響。**i**，阻斷 FB.5/6 神經元 3 小時對 LTM 的影響。

**解讀：**

**f 是這張圖裡最重要、也最容易被略過的一格。** 它不是又一個「敲低之後行為變差」的結果，而是**機制的閉合**：敲低 mAchR-B 之後，間隔訓練**不再**壓低 dFB 的活動（NS）。沒有這一格，e 的行為缺陷可以有十種解釋；有了這一格，mAchR-B 才被放進「間隔訓練 → dFB 變安靜」這條因果鏈上。要注意它仍然是跨基因型的「不顯著」，所以第五節第 3 條適用。

**a 與 f 的兩對時間曲線在視覺上有陷阱。** 兩格都用 100% ΔF/F₀ 的比例尺，但 a 的兩條曲線左右並排在兩個各自獨立的小框裡、f 的兩條上下堆疊；掃過去會覺得 f 的差異比 a 小，實際上要看的是右邊的振幅柱狀圖（a：約 60% 對約 35%；f：約 38% 對約 43%，※ 從圖判讀）。

**g 是全篇唯一的解剖資料，而且它只是一張檢索結果，不是本篇的重建。** 89 個突觸這個數字來自 FlyWire 的自動分段（見 [[e-flywire]]）。校對程度與 FB.5/6 的總突觸數正文與圖說都沒給。**2026-12-02 依補充資料補上了分母**：補充表 8 列出 FB.5/6 所屬的型別 CB.FB2G0 對那 21 顆 dFB 神經元的突觸共 **147 個**，佔那 21 顆全部輸入突觸的 **7%**。圖 2g 標的 89 個應該是其中落在不對稱體後部的部分（※ 推論：論文沒有明說 89 與 147 的關係，但 147 是該型別對 dFB 的總數，而 89 在圖說裡明確限定在不對稱體後部）。補充資料也補上另兩件圖上看不出來的事：作者認定的 dFB 共 **21 顆**（型別 vDeltaA），其中 **13 顆**直接接受 FB.5/6 的輸入，所以圖上黃色畫的「7 顆取樣」只是那 21 顆裡的一部分。**FB.5/6 自己的全部輸出有多少、送到 dFB 以外的地方佔多少，補充資料仍然沒有給**：`？待查`。

**d 是一個有價值的陰性結果，不要略過。** 它排除了「間隔訓練經由已知的飽足路徑（Janus → dFB）起作用」這個最簡單的假說，因此逼出了後面的膽鹼路徑。但它同樣受限於第五節第 2 條：TrpA1 活化的強度沒有校準。

### 圖 3

![Figure 3：來自果糖感測神經元的 thyrostimulin 以蕈狀體為標的](../../assets/frances2026-fig3.jpg)

<small>圖片出處：Francés, R., Comyn, T., Desnous, C. et al. *Nature* 654:476–484 (2026)，Figure 3。© 2026 作者，依 CC BY-NC-ND 4.0 授權非商業重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13253336/)。</small>

> **原圖說（Fig. 3）：** Thyrostimulin from fructose-sensing neurons targets the MB. **a**, The effect of *Gr43a* knockdown (RNAi HMC05754) in brain fructose-sensing Gr43a neurons on LTM (*n* = 14, 13 and 16, *F*₂,₄₀ = 10.11, *P* = 0.0003). **b**, Gpb5 immunostaining in Gr43a neurons expressing GFP, and the effect of *Gpb5* knockdown (RNAi line from ref. 41; *n* = 5 and 6, *t*₉ = 7.06, *P* = 0.00006); images from two single brains are shown for illustration. Scale bar, 5 µm. **c**, The effect of *Gpb5* knockdown (RNAi vsh330796) in brain Gr43a neurons on LTM (*n* = 12, *F*₂,₃₃ = 14.7, *P* = 0.00002). **d**, Pyruvate imaging in MB vertical lobes within 2 h after conditioning, showing time traces of pyruvate accumulation after sodium azide application and bar plots of pyruvate surge rate (reflecting pyruvate consumption) in the control condition (no RNAi (*n* = 10 and 9, *t*₁₇ = 4.70, *P* = 0.0002), *Gr43a* knockdown (RNAi HMC05754) in Gr43a neurons (*n* = 9, *t*₁₆ = 0.39, *P* = 0.70) and *Gpb5* knockdown (RNAi vsh330796) in Gr43a neurons (*n* = 9 and 10, *t*₁₇ = 0.73, *P* = 0.47). a.u., arbitrary units. **e**, Lgr1–HA immunostaining and nc82 neuropil counterstaining with or without *Lgr1* RNAi (JF02659) expressed in MB α/β neurons using c739-GAL4 driver (*n* = 7, *t*₁₂ = 5.04, *P* = 0.0003); images from two single brains are shown for illustration. Scale bar, 50 µm. The dashed lines show α/β lobes; the arrowheads point to other MB lobes. **f**, The effect of *Lgr1* knockdown (RNAi JF02659) in α/β MB neurons on LTM (*n* = 12, *F*₂,₃₃ = 20.55, *P* = 2 × 10⁻⁶). **g**, Pyruvate imaging in MB neurons as in **d** for control (no RNAi; *n* = 7; 8, *t*₁₃ = 3.68, *P* = 0.002) and *Lgr1* knockdown (RNAi JF02659) in MB neurons (*n* = 8, *t*₁₄ = 0.05, *P* = 0.96).

**圖說中譯：** **a**，在腦內果糖感測 Gr43a 神經元敲低 *Gr43a* 對 LTM 的影響。**b**，在表現 GFP 的 Gr43a 神經元中做 Gpb5 免疫染色，以及敲低 *Gpb5* 的效果（圖為兩顆單獨的腦，僅作示意；比例尺 5 µm）。**c**，在腦內 Gr43a 神經元敲低 *Gpb5* 對 LTM 的影響。**d**，制約後 2 小時內在蕈狀體垂直葉做丙酮酸成像，顯示加入疊氮鈉後丙酮酸累積的時間曲線，以及丙酮酸湧升速率（反映丙酮酸消耗）的柱狀圖，分為對照（無 RNAi）、在 Gr43a 神經元敲低 *Gr43a*、在 Gr43a 神經元敲低 *Gpb5* 三種條件。a.u. 為任意單位。**e**，以 c739-GAL4 在蕈狀體 α/β 神經元表現或不表現 *Lgr1* RNAi 時的 Lgr1–HA 免疫染色與 nc82 神經氈對比染色（圖為兩顆單獨的腦；比例尺 50 µm；虛線標出 α/β 葉，箭頭指向其他蕈狀體葉）。**f**，在 α/β 蕈狀體神經元敲低 *Lgr1* 對 LTM 的影響。**g**，與 **d** 相同的蕈狀體神經元丙酮酸成像，分為對照與在蕈狀體神經元敲低 *Lgr1*。

**解讀：**

**d 的三格不是同一個實驗的三個條件，而是三個獨立實驗並排。** 看絕對值就知道：對照組的未配對基線約 1.05，兩個敲低組的未配對基線都在 1.2 左右（※ 從圖判讀）。**敲低並沒有把基線壓低，它只是讓配對與未配對之間的差距消失。** 這一點在生物學上很重要（糖訊號管的是「訓練造成的上升」，不是基礎代謝），但論文沒有明說，也沒有做跨格的統計比較。

**e 的箭頭指的是「其他蕈狀體葉」，那是陰性證據的所在。** 作者的主張是 Lgr1 只在 α 與 β 葉，所以真正要看的不是虛線框內的亮度，而是箭頭所指之處**沒有**訊號。本庫的硬規則在這裡要反過來用一次：這是作者的否定宣稱，而它只靠一種抗體、一條敲入品系，**沒有做 RNAi 之外的專一性對照**（例如 Lgr1 缺失突變背景）。所以「exclusively（專一地）」這個詞在原文裡出現，但證據強度是中等。

**b 的量化只有 n = 5 與 6。** 染色強度降到約 0.15 是很大的效應，但樣本數是全篇最小的一組；而且「細胞體內的存量下降」與「釋放量下降」是兩件事（見第五節）。

**g 只做了一種濃度、一個時間窗。** 丙酮酸的讀數是疊氮鈉阻斷呼吸鏈後的上升斜率，反映的是阻斷**之前**的消耗速率；這是前人建立的間接指標，本篇沒有重新驗證它。

### 圖 4

![Figure 4：腦內果糖感測神經元在間隔訓練後引發類似飢餓的進食行為](../../assets/frances2026-fig4.jpg)

<small>圖片出處：Francés, R., Comyn, T., Desnous, C. et al. *Nature* 654:476–484 (2026)，Figure 4。© 2026 作者，依 CC BY-NC-ND 4.0 授權非商業重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13253336/)。</small>

> **原圖說（Fig. 4）：** Brain fructose-sensing neurons mediate a fasted-like feeding behaviour after spaced training. **a**, Illustration of sucrose intake measurement using FlyPad. **b**, The sucrose preference index in female flies after 5× spaced associative or unpaired training (*n* = 32 and 33, *U* = 236, *P* = 0.007). **c**, The sucrose preference in female flies after 5× massed associative or unpaired training (*n* = 23 and 20, *U* = 220, *P* = 0.81). **d**, The effect of Gr43a receptor knockdown (RNAi HMC05754) in Gr43a brain neurons on sucrose preference after 5× spaced training (*n* = 31, 37 and 32, *H* = 12.50, *P* = 0.0019). **e**, The effect of *Gpb5* knockdown (RNAi vsh330796) in Gr43a brain neurons on sucrose preference after 5× spaced training (*n* = 19, 22 and 24, *H* = 11.90, *P* = 0.0026). **f**, The effect of *Lgr1* knockdown (RNAi JF02659) in MB α/β neurons on sucrose preference after 5× spaced training (*n* = 43, 44 and 36, *H* = 8.46, *P* = 0.01). Data are mean ± s.e.m. *P* values were calculated using two-tailed Mann–Whitney *U*-tests (**b**, **c**) or Kruskal–Wallis tests followed by Dunn's multiple-comparison correction (**d**–**f**).

**圖說中譯：** **a**，以 FlyPad 量測蔗糖攝食的示意圖。**b**，雌蠅在 5× 間隔的配對或未配對訓練後的蔗糖偏好指數。**c**，雌蠅在 5× 集中的配對或未配對訓練後的蔗糖偏好。**d**，在腦內 Gr43a 神經元敲低 Gr43a 受體對 5× 間隔訓練後蔗糖偏好的影響。**e**，在腦內 Gr43a 神經元敲低 *Gpb5* 的對應影響。**f**，在蕈狀體 α/β 神經元敲低 *Lgr1* 的對應影響。資料為平均值 ± 標準誤。

**解讀：**

**縱軸的分布形狀才是這張圖的重點，不是柱子的高度。** 每一格的散點幾乎都堆在 +1 與 −1 兩端——這是「單隻果蠅只咬了其中一種食物」的典型結果。**平均值 ± 標準誤在這種雙峰分布上幾乎沒有意義**，作者自己也因此改用無母數檢定（方法節寫明「data series were intrinsically non-normally distributed」）。讀者若只看柱高，會把「比例改變」誤讀成「每隻果蠅都稍微多吃一點」。

**b 的圖例是視覺陷阱：配對組與未配對組都用紫色，只差深淺。** 在黑白列印或縮圖上幾乎分不出來。

**f 的效果比 d、e 小得多。** Lgr1 敲低組的偏好指數約 0.33，兩個對照約 0.62（※ 從圖判讀），而 d 的敲低組約 0.07、e 約 −0.04。三格都標一顆星，但效應大小差了一倍以上。**論文把三者一律寫成 "strongly impaired"，這個用詞對 f 偏強。**

**這張圖量的是「偏好」，不是「吃了多少」。** 攝食量（咬的次數）另外畫在延伸資料圖 7b、7c，那裡顯示間隔訓練後配對組咬蔗糖的次數顯著較多（雌：t₆₄ = 3.96，p = 0.00018）。**偏好與攝食量是兩個讀數，正文的「sucrose preference and intake」合在一起寫，但資料分屬兩張圖。**

### 圖 5

![Figure 5：腦內果糖感測神經元的去抑制促進嫌惡長期記憶](../../assets/frances2026-fig5.jpg)

<small>圖片出處：Francés, R., Comyn, T., Desnous, C. et al. *Nature* 654:476–484 (2026)，Figure 5。© 2026 作者，依 CC BY-NC-ND 4.0 授權非商業重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13253336/)。</small>

> **原圖說（Fig. 5）：** Disinhibition of brain fructose-sensing neurons facilitates aversive LTM. **a**, The memory performance of flies with *TkR99D* knockdown (RNAi HMC003749) in Gr43a brain neurons and of genotypic controls, measured 24 h after 5× spaced training (*n* = 8, *F*₂,₂₁ = 0.43, *P* = 0.65) or only 2× spaced training (*n* = 12, *F*₂,₃₃ = 4.54, *P* = 0.018). **b**, The fructose response of brain Gr43a neurons after 2× spaced associative or unpaired training without (*n* = 13 and 11, *t*₂₂ = 0.99, *P* = 0.33) or with (*n* = 13 and 14, *t*₂₅ = 3.11, *P* = 0.004) *TkR99D* knockdown (RNAi HMC003749) in these neurons. **c**, Memory performance was measured 24 h after 2× spaced training in flies expressing Shi^ts^ in dFB neurons and in genotypic controls. Flies were placed at 33 °C for the first 3 h after the end of the conditioning protocol, as illustrated by the schematics accompanying the bar plots. When flies had continuous food access, silencing dFB neurons allowed LTM formation, which did not occur in the genotypic control groups (*n* = 12, *F*₂,₃₃ = 7.46, *P* = 0.002). When flies did not have access to food while dFB neurons were silenced, the LTM facilitation effect did not occur (*n* = 12, *F*₂,₃₃ = 0.01, *P* = 0.98). Wild-type flies were trained in parallel with 5× spaced training as a reference for regular LTM performance but were not included in the statistical analysis. Data are mean ± s.e.m.

**圖說中譯：** **a**，在腦內 Gr43a 神經元敲低 *TkR99D* 的果蠅與基因型對照，在 5× 間隔訓練或僅 2× 間隔訓練後 24 小時的記憶表現。**b**，在這些神經元敲低或不敲低 *TkR99D* 時，2× 間隔的配對或未配對訓練後腦內 Gr43a 神經元的果糖反應。**c**，在 dFB 神經元表現 Shi^ts^ 的果蠅與基因型對照，於 2× 間隔訓練後 24 小時的記憶表現；果蠅在制約結束後的頭 3 小時置於 33 °C。當果蠅持續取用食物時，阻斷 dFB 神經元使 LTM 得以形成，基因型對照組則否；當阻斷期間沒有食物時，促進效果不出現。野生型果蠅以 5× 間隔訓練同批進行，作為正常 LTM 表現的參照，但未納入統計分析。

**解讀：**

**這張圖是全篇唯一的「增益」實驗，所以它的證據地位和前四張不同。** 前面都是「把東西弄壞，記憶就壞」，這裡是「把抑制拿掉，本來不夠的訓練就夠了」。**增益實驗較難用脫靶或一般性損傷解釋**，因此它對主張二的支持比圖 1–4 都強。

**但 a 右半格（2×）的四根柱子裡，第四根（野生型 5× 間隔）不在統計裡**（左半格 5× 只有三根）。圖 5a 的圖說沒寫這件事，圖 5c 與延伸資料圖 9b、9d 的圖說則寫明 `wild-type flies were trained in parallel with 5x spaced training as a reference for regular LTM performance but were not included in the statistical analysis`；a 的 *F*₂,₃₃ 對應三組、每組 n = 12，可知同樣排除。正文說敲低組的 2× 成績「comparable to」野生型 5×，那是目視比較。

**c 的兩格之間還有一個沒被討論的差異：野生型 5× 參照柱在左格約 38、右格約 24（※ 從圖判讀）。** 兩格是不同批果蠅，這個差距提醒讀者「24 小時記憶分數在批次之間本來就會浮動約三成」，而右格宣稱的「無促進效果」正是在這個浮動之上做出的判斷。

**b 的兩格各自是一個 t 檢定，跨格比較同樣沒有交互作用檢定**（第五節第 3 條）。

### 延伸資料圖 10

![Extended Data Figure 10：腦內果糖感測系統介導的記憶鞏固統一模型](../../assets/frances2026-ed10.jpg)

<small>圖片出處：Francés, R., Comyn, T., Desnous, C. et al. *Nature* 654:476–484 (2026)，Extended Data Figure 10。© 2026 作者，依 CC BY-NC-ND 4.0 授權非商業重製；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13253336/)。</small>

> **原圖說（Extended Data Fig. 10）：** Proposed unified model of memory consolidation mediated by brain fructose-sensing system. **a**, In a fasted state, dFB neurons are silent and the sensitivity of Gr43a neurons to fructose is switched on (red dots represent Gpa2/Gpb5 neuropeptide stored inside Gr43a neurons). The post-ingestive sensing of the sucrose reward presented during appetitive learning induces a transient increase in circulating fructose, resulting in Gpa2/Gpb5 release that activates Lgr1 receptor in MB α/β neurons. This allows the consolidation of the associative information detected by these neurons during learning into long-term memory. **b**, In a food-sated state, ongoing activity in dFB neurons, set by glutamatergic input from Janus neurons in the asymmetric body, induces Tk release, which through activation of its receptor (TkR) inhibits the sensitivity of brain Gr43a neurons to fructose and subsequent signalling from these neurons. As a consequence, the memory consolidation signalling from Gr43a neurons cannot occur. **c**, Multiple (typically 5) spaced aversive learning events restore the sensing ability of Gr43a neurons by silencing dFB neurons, via an inhibitory cholinergic input from FB.5/6 neurons in the asymmetric body. In this fasting-like configuration, post-learning food intake and the resulting Gpa2/Gpb5 signalling from Gr43a neurons create a self-sustained loop, while Lgr1 activation in MB α/β neurons triggers the consolidation of the labile memory trace encoded by these neurons following learning.

**圖說中譯：** **a**，飢餓狀態下 dFB 神經元靜止，Gr43a 神經元對果糖的敏感度是開啟的（紅點代表儲存在 Gr43a 神經元內的 Gpa2/Gpb5 胜肽）。趨向學習期間給予的蔗糖獎賞經進食後感測，造成循環果糖短暫上升，使 Gpa2/Gpb5 釋放並活化蕈狀體 α/β 神經元上的 Lgr1 受體，讓這些神經元在學習期間偵測到的關聯訊息鞏固為長期記憶。**b**，飽食狀態下，由不對稱體中 Janus 神經元的麩胺酸輸入設定的 dFB 持續活動造成 Tk 釋放，經其受體（TkR）抑制腦內 Gr43a 神經元對果糖的敏感度與後續訊號，因此 Gr43a 神經元的記憶鞏固訊號無法發生。**c**，多次（通常 5 次）間隔的嫌惡學習事件，經由不對稱體中 FB.5/6 神經元的抑制性膽鹼輸入使 dFB 神經元安靜下來，從而恢復 Gr43a 神經元的感測能力。在這個類飢餓的組態下，學習後的進食與隨之而來的 Gpa2/Gpb5 訊號形成一個自我維持的迴圈，而蕈狀體 α/β 神經元上的 Lgr1 活化則觸發學習後由這些神經元編碼的不穩定記憶痕跡的鞏固。

**解讀：**

**這張圖的三列是「同一套零件的三種狀態」，不是三個實驗。** 讀的時候要抓住唯一改變的變數：a 是天然飢餓、b 是天然飽足、c 是飽足但被間隔訓練改寫。三列的右端分別是「有趨向 LTM」「沒有 LTM」「有嫌惡 LTM」。

**圖上有兩處超出了本篇的資料，引用時要分開。** 第一，c 的「self-sustained loop（自我維持的迴圈）」——本篇只證明了「進食 → Gr43a 活化 → 記憶與食慾」以及「Gr43a 路徑被敲低時食慾變化消失」，**沒有任何實驗顯示這個迴圈會自我維持**（例如量測進食—感測—再進食的時間序列）。第二，a 的「circulating fructose（循環中的果糖）短暫上升」是引用前人（Miyamoto 2012），本篇自己沒有量過果蠅體內的果糖濃度。

**b 的 AND 閘上打了紅色的叉，這是圖上唯一說明「為什麼飽食時學不成 LTM」的地方。** 注意它的邏輯：輸入之一（進食）仍然存在，失效的是另一個輸入（感測能力）。**這與「吃不夠」是完全不同的說法**，而口語複述時極容易混成一句「吃飽了就記不住」。

**c 的「within < 6h」把圖 1a 的時間窗與延伸資料圖 2c、2d 的成像時間窗畫成同一件事。** 兩者確實相符，但它們是兩組獨立實驗（行為的 0–3 h 阻斷、成像的 3 h 仍在／6 h 消失），圖上沒有標出這一點。

---

## 相關

- 概念：[[c-spaced-training]]、[[c-memory-consolidation]]、[[c-appetitive-memory]]、[[c-performance-index]]
- 實體：[[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-shibire-ts]]、[[e-dtrpa1]]、[[e-gal80ts]]、[[e-t-maze]]、[[e-gcamp]]、[[e-c739-gal4]]、[[e-split-gal4]]、[[e-fafb]]、[[e-flywire]]
- 主題：[[t-memory-updating]]（鞏固與更新這條線；本篇只在該頁的「相關」列名，沒有改寫該頁的論述）
- 矛盾與空缺：[[syn-contradictions]]（本篇的三項單篇自身不一致）
- [[numbers]] — 本篇貢獻了 Gr43a 神經元顆數、FB.5/6→dFB 突觸數、制約協定參數、鈣與代謝讀數等數字（見該頁「Francés et al. 2026」一節）
- [[s-roussel-2026-nadph-flim-metabolism]] — 同一實驗室的另一條線：以無標記的 NAD(P)H FLIM 量 KC 細胞本體的代謝狀態
- [[c-energy-metabolism-memory]] — 本篇與 Roussel 2026 共同支撐的概念頁（2026-12-04 開頁）
- 待開頁面：[[e-gr43a-neuron]]（腦內果糖感測神經元，2026-12-09 開頁）、`e-dfb-neuron`（扇形體背層神經元）、`e-asymmetric-body`（不對稱體）、`e-flypad`（單蠅取食量測）、`e-pyronic`（丙酮酸 FRET 感測器）、`e-lgr1`（Gpa2–Gpb5 的受體）、`e-tachykinin`（Tk 與 TkR99D）

## 出處

Francés, R., Comyn, T., Desnous, C., Bettoni, F., Pavlowsky, A., Preat, T. & Plaçais, P.-Y. (2026). Aversive learning hijacks a brain sugar sensor to consolidate memory. *Nature* **654**, 476–484. https://doi.org/10.1038/s41586-026-10306-z

本篇依 Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International（CC BY-NC-ND 4.0）授權開放取用。本頁的圖整張重製、未經改作，用於非商業的教學與評論，並標明作者、出處與授權。授權條款見 http://creativecommons.org/licenses/by-nc-nd/4.0/ ；全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC13253336/ 免費閱讀。
