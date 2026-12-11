---
title: "Sleep facilitates pattern separation through SK channel-mediated sparse coding"
citation: "Current Biology 36, 1633–1643.e6 (2026). doi: 10.1016/j.cub.2026.02.028 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13075853/)"
created: 2026-12-08
updated: 2026-12-09
tags: [source, active, sleep-arousal, mb-odor-coding]
confidence: medium
---
<!-- 本機 PDF：papers/2026-Sleep%20facilitates%20pattern%20separation%20through%20SK%20channel-mediated%20sparse%20coding.pdf -->

# Sleep facilitates pattern separation through SK channel-mediated sparse coding

**睡眠透過 SK 通道媒介的稀疏編碼，讓「相似但不相同」分得開**

| 項目 | 內容 |
|---|---|
| **出處** | Current Biology 36, 1633–1643.e6 (2026). doi: 10.1016/j.cub.2026.02.028 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13075853/) |
| 日期 | 收稿 2025-08-29、修訂 2026-02-10、接受 2026-02-16、**線上先行 2026-03-16**、刊期 2026-04-06 |
| 通訊作者 | Sha Liu（劉沙；PDF 印簡體「刘沙」），sha.liu@kuleuven.be；同時是 lead contact |
| 作者 | 共 9 人：Chien-Chun Chen、Yu-Chun Huang、Antonio Ortega、Raquel Suárez-Grimalt、Erik Tedre、El-Sayed Baz、Yifan Wu、Andrew C. Lin、Sha Liu。**PDF 上沒有「共同貢獻」的註腳**，所以本頁不指定共同第一作者；首頁「In brief」寫 "Chen et al."。與本庫有關的人：**Andrew C. Lin** 是庫內 [[e-apl-neuron]] 多筆資料的來源作者（Lin et al. 2014、Amin et al. 2020；兩篇本庫都沒有收錄） |
| 機構 | 七處：VIB-KU Leuven 神經科學中心（比利時魯汶）；魯汶大學神經科學系；魯汶大學 Leuven Brain Institute；英國雪菲爾大學生物科學院；雪菲爾大學神經科學研究所；埃及蘇伊士運河大學動物學系（Ismailia）；現職地址：柏林自由大學生物學研究所（Suárez-Grimalt） |
| 資料庫 | **有，而且本頁用到了。** 原始資料：Zenodo <https://doi.org/10.5281/zenodo.18644411>（**CC BY 4.0**，三個壓縮檔：`Ephys_sparse coding.zip` 2.29 GB、`idoc_sparse coding.zip` 194 MB、`2P data_sparse coding_Fig2.zip` 30.7 GB）。論文的「Data and code availability」寫 **This paper did not generate any original code**，而關鍵資源表仍列出行為分析套件 `idocr`（<https://github.com/shaliulab/idocr>，該套件出自本實驗室前作 Ortega 2024，不是本篇新寫的）。**本頁只用了 `idoc_sparse coding.zip` 裡的六個 `.xlsx` 結果表**，做法與邊界見下方引言塊；兩個大檔（電生理、雙光子）未下載 |
| 補充資料 | Figure S1（正文引 S1A–S1H）、Figure S2（正文引 S2A–S2E，方法節另引 S2F–S2I）。**兩張補充圖本庫全部未取得**：Europe PMC 的補充檔案端點回傳一個只含空白 `gr4.gif` 的壓縮檔（130 bytes）。受影響最大的三處列在「問題與限制」第 10 條 |
| 編輯／審查 | *Current Biology* 不公開審查人與處理編輯，無可列項目 |

> 與本庫有關的人：**Andrew C. Lin**（雪菲爾大學）。本庫 [[e-apl-neuron]]、[[c-sparse-coding]] 兩頁多處轉述的 Lin et al. 2014（*Nat Neurosci* 17:559–568，「稀疏、去相關的氣味編碼提升學到的辨別力」）與 Amin et al. 2020（*eLife* 9:e56954，APL 的局部抑制）都出自他，而**那兩篇本庫都沒有收錄**。所以本頁凡是寫「先前已知 APL 提供回饋抑制」之處，都只能轉述，不能核對。
>
> **本篇為 CC BY-NC-ND 4.0 開放取用**（PDF 第 1633 頁頁尾逐字：This is an open access article under the CC BY-NC-ND license）。**禁止改作**，所以本頁的圖一律**整張原樣重製**，不裁分格、不改色、不加標註；要指某一格時在正文寫出格號。本庫依規定只給全文連結、不放 PDF。
>
> **本頁第三次使用作者公開的資料封包回填數字**（前兩次是 [[s-chan-2026-biased-connectivity-categorization]] 與 [[s-manoim-2026-voltage-dependent-machr-b]]，都在 2026-12-08）。做法與安全邊界：**沒有下載整個 194 MB 的壓縮檔，也沒有下載或執行作者的任何程式碼**；改以 HTTP range 請求取出壓縮檔尾端的中央目錄，解析出六個 `.xlsx` 的位置後只取那幾段位元組，用 `openpyxl` 讀取；本庫自寫的分析腳本放在下載目錄之外，以 `python3 -I` 執行。
>
> **驗證：本庫從封包重建的資料逐位重現了論文圖 1H 的回歸式。** 本庫算得斜率 −0.3239、截距 0.000292、*p* ＝ 0.0375，論文圖上印的是 Y ＝ −0.3239\*X ＋ 0.0002916、*p* ＝ 0.0375。九組行為資料的隻數（圖 1 的 39／37／32／42／27 與圖 5 的 43／41／44／31）也全部對得上**圖上印的值**（圖 1D 的圖說寫 33、圖面印 32，封包為 32；見 3.1）。**這一項吻合是本頁其他重算值可信的依據。**
>
> **本篇是庫內第一篇以「樣式分離（pattern separation）」為主題的來源**，也是第一篇把 **SK 通道**（小電導鈣活化鉀通道）寫進蕈狀體迴路的來源（`grep -ri "SK channel" wiki/` 在收錄前零命中）。

---

## 為什麼重要

**庫內的睡眠這條線，一直停在「睡眠改變記憶的多寡」。** [[s-yan-2026-pam-dpm-sleep-ltm]] 說學習之後把睡眠打碎會讓長期記憶消失，[[s-reyes-2026-vpm3-sleep-arousal]] 找出一對控制睡眠深淺的章魚胺神經元但完全不碰學習，[[s-kurata-2026-clock-neuron-octopamine-ltm]] 則把睡眠當成排除性的對照。三篇問的都是「睡得好不好，記得牢不牢」。**本篇問的是另一件事：睡眠在學習『之前』替腦做了什麼準備。**

**它給的答案落在一個本庫一直缺證據的位置上：APL 神經元到底有沒有在壓稀疏。** 庫內 [[c-sparse-coding]] 把「一種氣味只讓一小部分 Kenyon 細胞（KC）反應」當成蕈狀體分得開記憶的關鍵，而 [[e-apl-neuron]] 到 2026-12-07 為止寫的是：庫內有 APL 的行為功能（[[s-charonitakis-2026-dishabituation-circuit]] 做過沉默與活化），**卻沒有任何一筆 APL 的生理量測**。本篇補上的正是這一格——它做了（作者自稱是第一次的）APL 全細胞膜片鉗記錄，並且把 APL 的一個電生理參數、KC 的族群稀疏度、以及一項行為缺損串成同一條鏈。

**而這條鏈留了一個缺口，缺口本身比結論更值得記。** 本篇量了「剝奪睡眠 → APL 的後超極化變大」，也量了「剝奪睡眠 → KC 的編碼變密」，還量了「在 APL 敲降 SK → 行為救回來」；**但它從來沒有量過「在 APL 敲降 SK → KC 的編碼恢復稀疏」**。中間那一步是整個機制的樞紐，而它是推論出來的。本頁把這一點單獨標出來（問題與限制第 3 條），因為庫內接下來任何一頁若要引用「APL 的 SK 通道控制稀疏編碼」，引的都只會是這個缺口的另一側。

---

## 論文摘要（原文與中譯）

> **SUMMARY.** The roles of sleep in priming the brain for associative learning remain unclear. Here, we report that acute sleep deprivation in *Drosophila* selectively impairs pattern separation—the ability to distinguish between similar stimuli—without affecting classical conditioning. This deficit correlates with disrupted sparse coding in the mushroom body, reflected by an increased number of active Kenyon cells and greater overlap in their odor representations. Electrophysiological analyses reveal that sleep loss enhances small conductance calcium-activated potassium (SK) channel-mediated afterhyperpolarization in GABAergic anterior paired lateral (APL) neurons, leading to reduced levels of feedback inhibition onto Kenyon cells and compromised sparse coding. Targeted knockdown of SK channels in APL neurons reduces their augmented afterhyperpolarization and rescues the pattern separation deficits caused by sleep deprivation. These findings identify a critical role for SK channels in inhibitory interneurons to enable sleep to preserve sparse and decorrelated neural representations, thereby supporting cognitive processes such as pattern separation.

**中譯**（本節為忠實翻譯，非自撰內容）：睡眠在替腦做好聯結學習的準備這件事上扮演什麼角色，至今仍不清楚。在這裡我們報告，果蠅的急性睡眠剝奪會選擇性地損害樣式分離——也就是分辨相似刺激的能力——而不影響古典制約。這個缺損與蕈狀體中稀疏編碼的瓦解相關，表現為活躍的 Kenyon 細胞數目增加、以及牠們的氣味表徵重疊變大。電生理分析顯示，睡眠喪失會增強 GABA 性前側配對（APL）神經元上由小電導鈣活化鉀（SK）通道媒介的後超極化，導致對 Kenyon 細胞的回饋抑制量下降、稀疏編碼受損。針對 APL 神經元的 SK 通道做專一敲降，可以減少牠們被放大的後超極化，並救回睡眠剝奪造成的樣式分離缺損。這些發現指認出抑制性中間神經元的 SK 通道有一個關鍵角色：它讓睡眠得以保存稀疏而去相關的神經表徵，從而支撐樣式分離這類認知歷程。

---

## 科普文

想像你有一個抽屜櫃，每個抽屜放一樣東西。要是每樣東西都只佔一個抽屜，那麼你改動任何一樣，別的都不受影響。但如果每樣東西都攤開在五個抽屜裡、而且彼此重疊，那麼你動一樣，旁邊幾樣就跟著被弄亂。

果蠅的腦用的是第一種作法，而且作法很極端。負責記氣味的那群細胞叫 **Kenyon 細胞（Kenyon cell，以下簡稱 KC）**，一隻果蠅的一側腦裡大約有兩千顆。一種氣味飄過來，只有大約其中的二十分之一會有反應，其餘安靜不動；換一種氣味，又換另外一小批。這種「一次只用一小撮、而且彼此幾乎不重疊」的編碼方式叫做**稀疏編碼（sparse coding）**，它正是上面那個「一樣東西一個抽屜」的腦版本。

### 難題：相似的氣味本來就會擠在同一批抽屜裡

稀疏編碼有一個天生的弱點。兩種差很多的氣味用到的 KC 幾乎不重疊，沒問題；但兩種**很像**的氣味——比方說同樣兩種成分、只是比例一個四比一、一個一比四——用到的 KC 就會大量重疊。重疊一多，學到「躲開其中一種」就會順帶躲開另一種，等於分不出來。

**把高度重疊的輸入硬是整理成彼此分得開的表徵，這件事叫做樣式分離（pattern separation）。** 它不是果蠅特有的名詞：人的海馬迴被認為也在做同一件事，而且已經有研究指出，人熬夜一晚之後，樣式分離這一項會特別容易出錯，其他的記憶功能卻還好。本篇論文要問的就是：果蠅會不會也這樣？如果會，壞掉的是哪一顆零件？

**所以本篇的主題不是「睡眠幫你記住」，而是「睡眠讓你分得清」。** 這兩件事在實驗上可以分開，而且本篇主張它們真的被分開了。

### 第一套實驗：讓果蠅一夜沒睡，然後考牠

研究團隊用的是自家開發的單隻果蠅嗅覺制約裝置（iDOC）：二十條細長的小室，每條裝一隻果蠅，兩端分別吹進不同的氣味，攝影機從上方錄下牠在哪一側。小室的玻璃鍍了一層透明導電膜，可以通電給牠一點電擊當懲罰。

**「不讓牠睡」是這樣做的：**玻璃管裝在一台會旋轉的機器上，只要一隻果蠅連續十秒不動，牠那一管就轉 1.5 秒把牠晃醒。整夜十二小時都這樣。這個作法有個好處——只在牠要睡著時才打擾，不會像定時震動那樣連清醒的果蠅也一起折騰。

考題有兩種。**考題甲（相似）**：訓練時把「四份辛醇配一份環己醇」這個混合氣味配上電擊，之後讓牠在這個混合氣味和「一份辛醇配四份環己醇」之間選——兩者成分相同，只有比例相反。**考題乙（不相似）**：一樣用那個四比一的混合氣味配電擊，但對照的氣味換成化學上完全不同的乙酸戊酯。

結果是：**睡飽的果蠅兩種考題都過得了；一夜沒睡的果蠅，考題乙照樣過，考題甲則完全看不出學習。**而且讓牠補睡三小時，考題甲的成績就回來了。論文據此說：被壞掉的是樣式分離，不是學習本身。

### 第二套實驗：打開腦看 KC 在做什麼

接著他們換一批果蠅，在 KC 裡裝上一種鈣離子一多就發亮的螢光蛋白，用雙光子顯微鏡直接看哪些細胞對氣味有反應。每隻果蠅看一個切面、約一百五十到兩百顆細胞，輪流聞七種刺激（六種氣味加上一次純溶劑當空白）。

兩個讀數都往同一個方向走：**一夜沒睡之後，編碼變得比較不稀疏**（論文用一個叫「族群稀疏度」的指數，從約 0.94 掉到約 0.90），而且**那兩種相似氣味引起的反應樣式變得更像**（相關係數從約 0.5 升到約 0.8）。至於化學上完全不同的那一對氣味，相關係數三組之間沒有差別。補睡三小時，兩個讀數都回到睡飽的水準。

**這一段要留意一件事：論文的摘要說「活躍的 Kenyon 細胞數目增加」，但全篇沒有任何一張圖量過細胞數目。** 量的是那個指數，細胞數目只出現在代表性的照片上。本頁從指數反推出一個約略的對應（見專業文 3.3 節），得到「有反應的細胞大約從 6.7% 升到 10.3%」——但那是本庫的換算，不是論文報的數字。

### 第三套實驗：壞掉的零件在哪一顆細胞上

既然編碼變密，可能是興奮變強，也可能是抑制變弱。研究團隊兩邊都量了。

興奮這一側：他們把三種 KC 逐一戳進玻璃微電極記錄電性，量了靜止電位、輸入電阻、放電門檻、放電頻率等六個參數，**全部沒有差別**。

抑制這一側：蕈狀體裡有一顆叫 **APL** 的大型神經元，它收全體 KC 的輸入、再把抑制性的訊號廣播回全體 KC，等於一個自動音量旋鈕。**本篇記錄了 APL 的膜電位，作者說這是第一次有人對這種細胞做全細胞膜片鉗。** 量出來的 APL 很特別：它根本不放電，只跟著輸入平緩地起伏；而且它的輸入電阻只有約 120 百萬歐姆，比 KC 小了將近兩個數量級——也就是說，它是一顆「漏電很嚴重、很難被推動」的細胞。

關鍵的差別出現在一個叫**後超極化（afterhyperpolarization，AHP）**的現象上：給 APL 打一記強電流讓它去極化，電流停掉之後它的膜電位不會直接回到原位，而是先往下盪一段、再慢慢爬回來。這一段「盪下去」就是 AHP，期間它比平常更難被推動，相當於一段不應期。**一夜沒睡的果蠅，APL 的這一段盪得更深（約 −2.5 毫伏變成約 −6.1 毫伏）、也拖得更久（約 62 毫秒變成約 160 毫秒）。補睡三小時就回來。**

### 零件名稱：SK 通道

是什麼讓 AHP 變大？作者的候選是 **SK 通道**——一種「細胞內鈣一多就打開、讓鉀離子流出去」的通道，鉀流出去就會把膜電位往負的方向拉。他們用一種專門擋 SK 通道的藥（NS8593）去洗腦片，AHP 就消失了；而且一夜沒睡的果蠅被這個藥「擋掉」的那一份 AHP 比睡飽的大了一倍多。接著他們用基因工具只在 APL 裡把 SK 通道的量壓低，AHP 的加深與拖長就不再出現。

最後回到行為：**只在 APL 裡壓低 SK 通道的果蠅，即使一夜沒睡，考題甲照樣過得了。**論文的整條故事到此閉合：睡眠不足 → APL 的 SK 通道活性升高 → APL 的不應期變長 → 回饋抑制變弱 → KC 編碼變密 → 相似氣味分不開。

### 最後一段：最容易被誤讀的一點

**這條鏈上有兩個環節是推論，不是量測——而論文對其中一環的用字自己就不一致：結果節同時出現保留語與斷言，引言、摘要與討論則一律是斷言。**

第一，「APL 的不應期變長 → 回饋抑制變弱」這一步沒有被量過。結果節寫的是 "potentially reducing their inhibitory feedback"（可能會減少牠們的抑制性回饋），**而同一段緊接著的下一句就是斷言**："Importantly, recovery sleep renormalizes this increased AHP, effectively restoring sparse coding"（補眠使增大的後超極化回復正常，**有效地**恢復了稀疏編碼）。同一小節的收尾段再寫一次："The enhanced AHP silences APL and reduces inhibitory feedback to excitatory Kenyon cells"（增強的後超極化使 APL 噤聲並減少送往興奮性 Kenyon 細胞的抑制性回饋）。**引言**寫 "...which in turn reduces the levels of feedback inhibition and alters the sparse coding in the mushroom body"、**摘要**寫 "leading to reduced levels of feedback inhibition...and compromised sparse coding"、**討論**寫 "This reduction in feedback inhibition compromises sparse coding"。沒有人在睡眠剝奪的果蠅身上量過 APL 實際送給 KC 的抑制量。⚠️ **這是本篇自身的用字不一致，不需裁決，但引用時要知道：不是只有「不能把它升級」，而是論文自己已經升級過。**

第二，把 SK 通道敲掉之後救回來的是**行為**，不是編碼。**沒有任何一組實驗在敲降 SK 的果蠅身上重做鈣造影**，所以「稀疏編碼恢復了」這一格是空的。

還有第三件事值得先說：**正文兩張行為圖的九個面板，都是用「這一組訓練前後有差、那一組沒差」得來的，從頭到尾沒有把兩組直接比過一次**（補充圖 S1 另有八格行為資料，本庫沒有取得，不知道裡面有沒有跨組比較）。「一組顯著、另一組不顯著」本身不等於「兩組不一樣」。本頁用作者自己公開的原始資料補做了這個比較，結果寫在專業文 3.8 節——**救援那一組經得起考驗，最初的那個缺損本身則沒有**。

---

## 專業文

### 一、概述

**主要問題：** 學習**之前**的睡眠，替嗅覺迴路準備了什麼？具體而言，急性睡眠剝奪會不會選擇性地破壞樣式分離（把高度重疊的輸入轉成彼此分得開的表徵），而不動到一般的古典制約；若會，壞的是哪一個細胞上的哪一個離子通道。

**重要性：** 蕈狀體的稀疏編碼被認為是樣式分離的實作方式（[[c-sparse-coding]]），而稀疏度一般被歸因於 APL 的回饋抑制（[[e-apl-neuron]]）。把「睡眠狀態」接到這條迴路上，等於把一個全身性的生理狀態接到一個已知的單細胞增益控制元件上——這是本庫此前沒有的接法。

**發表當時的領域現狀（2026 年初）：** 人類研究方面，Saletin et al. 2016（*J Neurosci* 36:2355–2363）與 Blokland et al. 2024（*Neurosci Lett* 818:137535）報告急性睡眠剝奪選擇性損害樣式分離，後者更指出受損的是物件樣式分離而非空間樣式分離；在非人類動物上則未有報告（本篇引言語）。果蠅方面，睡眠與記憶鞏固的關係已經相當成熟（Donlea et al. 2011、Chouhan et al. 2021、Melnattur et al. 2021、Dissel 2020、Marquand et al. 2023 等），但那些研究問的都是**學習之後**的睡眠。稀疏編碼方面，Turner et al. 2008、Honegger et al. 2011（即 [[s-honegger-2011-sparse-coding-population]]，**2026-12-09 收錄後對帳：這個區間與原文相符**——原文有「平均約 5%」與「任何一種氣味的平均都不超過 0.1」）、Lin et al. 2014 被本篇引為「一種氣味活化約 5%–10% 的 KC」的依據；APL 提供回饋抑制則引 Lin et al. 2014 與 Papadopoulou et al. 2011（後者是蝗蟲的 GGN）。SK 通道在哺乳類的睡眠調節中已有角色：低頻腦波的維持引 Cueni et al. 2008（本篇參考文獻 52），**SK2 剔除鼠的視丘—皮質振盪失序與睡眠片段化則引 Wimmer et al. 2012（文獻 53）**。

### 二、方法

> **本節先定義三個下面會一直出現的縮寫。** **ZT**（zeitgeber time，授時時間）＝ 以開燈為 ZT0 的 24 小時刻度；果蠅房 12 小時亮、12 小時暗，所以 ZT12 是關燈、ZT12–ZT24 就是夜間。**CS⁺／CS⁻**（conditioned stimulus，條件刺激）＝ 訓練時與電擊配對的那個氣味（CS⁺）與不配對的那個（CS⁻）；測驗時看果蠅躲 CS⁺ 躲得多徹底（見 [[c-performance-index]]）。**SPARC2** ＝ 一套讓效應基因只在目標細胞的隨機一小部分裡被做出來的系統（見 [[e-sparc]]）。本篇用兩種構築：帶 `SPARC2-S` 的那條接螢光標記、帶 `SPARC2-D` 的那條接光遺傳通道；**`S` 與 `D` 本身差在哪裡，本庫的兩篇來源都沒有說明**（`？待查`）。

```mermaid
flowchart TD
  A["單隻果蠅上管<br/>3–4 日齡交配過的雌蠅<br/>2% 洋菜 ＋ 5% 蔗糖"] --> B["ethoscope 錄影追蹤<br/>取樣 2 Hz；連續不動 5 min 判為睡著"]
  B --> C["閉迴路剝奪<br/>連續不動 10 s → 該管旋轉 1.5 s<br/>ZT12–ZT24 共 12 h"]
  C --> D{"納入門檻：<br/>夜間睡眠 4.8 h"}
  D -->|"> 4.8 h"| E["NS 正常睡眠組"]
  D -->|"< 4.8 h"| F["SD 剝奪組"]
  F --> G["RS 補眠組<br/>剝奪後再睡 3 h"]
  E --> H["iDOC 行為<br/>ZT0–3（RS 組為 ZT3–6）"]
  F --> H
  G --> H
  E --> I["活體鈣造影<br/>GCaMP6f in 全 KC<br/>雙光子 920 nm"]
  F --> I
  G --> I
  E --> J["離體全細胞膜片鉗<br/>KC 三型／APL"]
  F --> J
  G --> J
```

**睡眠的量法與剝奪方式（第 962–979 行）。** 裝置不是本庫其他睡眠來源用的 TriKinetics DAM 紅外線光束，而是**影像追蹤的 ethoscope**，取樣率 2 Hz；睡眠事件的判準是「連續 5 分鐘不動」。剝奪採**閉迴路**：某一隻連續 10 秒不動，就把牠那一管旋轉 1.5 秒；也就是只在牠要睡著時才打擾。**分組靠一條事後的納入門檻**：作者先看夜間睡眠時數的分布，發現多數果蠅在 12 小時夜間睡掉四成以上（4.8 小時），於是把 4.8 小時定為門檻——NS 組只留睡超過 4.8 小時的，SD 組只留睡不到 4.8 小時的。NS 與 SD 在 ZT0–3 做行為，RS 組在 ZT3–6 做。

**行為裝置 iDOC（第 980–1009 行）。** 20 條 3D 列印小室（CPE 材質），內部 50 × 5 × 1.5 mm，上下為玻璃。訓練用的玻璃鍍 ITO 導電膜，蝕成一百道寬 0.5 mm、間隔 0.1 mm 的電極；**測驗時換成未鍍膜的玻璃，以免情境記憶混進嗅覺辨別的成績**（見 [[e-ito-shock-grid]]）。電擊為 75 V 直流，CS⁺ 呈現的 1 分鐘內給 12 次（0.2 Hz）。940 nm LED 由下方打光，Basler 相機由上方以 5 Hz 錄影。氣流由主控制器調節後分兩路（每路 2 L/min），再分給 20 條小室（每側 0.1 L/min）。小室中段 14 mm 定義為**抉擇區（decision zone）**，氣味呈現期間果蠅由抉擇區進入任一側的次數即為 PI 的分子與分母：

$$\mathrm{PI}=\frac{E_{CS+}-E_{CS-}}{E_{CS+}+E_{CS-}}$$

**所以本篇的 PI 不是「幾隻果蠅站在哪一邊」，而是「同一隻果蠅進入哪一側幾次」**，與庫內多數來源不同（見 [[c-performance-index]]）。訓練前先測 2 分鐘偏好，**只收 PI 落在 −0.25 到 ＋0.25 的個體**；訓練後 20 分鐘再測 2 分鐘。報的讀數是同一隻果蠅的 ΔPI ＝ 後測 − 前測。

**行為的氣味濃度（第 993–997 行）：** 以礦物油稀釋，MCH 1:375、OCT 1:500、PA 1:10000。混合氣味以氣流比例調配——兩道次流分別以 0.4 與 1.6 L/min 通過 MCH 與 OCT 的瓶子（或對調）。

**活體鈣造影（第 1010–1024 行）。** 全 KC 的 split-GAL4（`MB010B` ＝ `R13F02-p65.AD` ∩ `R52H09-GAL4.DBD`，見 [[e-mb010b]]）驅動 UAS-IVS-GCaMP6f 與 UAS-CD4-tdTomato。冷麻後以細線穿過頸部固定，UV 膠固定翅、眼、背胸，並固定口器與足以減少動作假影與自發運動帶來的多巴胺調節。開窗後清除氣囊與脂肪體。外液（mM）：103 NaCl、3 KCl、1.5 CaCl₂、4 MgCl₂、26 NaHCO₃、5 TES、1 NaH₂PO₄、10 海藻糖、10 葡萄糖（pH 7.3，95% O₂／5% CO₂ 通氣，275 mOsm）。FemtoSmart Dual 雙光子，920 nm，GaAsP 偵測器，20× 水鏡，像素 0.47 × 0.47 µm，5 Hz，**單一成像面，取約 200 顆可辨識的 KC 細胞體**。氣味刺激為 250 ms 脈衝、刺激間隔 30 s，420 秒內共 14 次（七種刺激各兩次，偽隨機序且同一種不連續出現；**只取第二次的反應進分析**；礦物油空白一定排第一）。

**造影的氣味濃度與混合（第 1025–1047 行的「氣味刺激」一節）：** MCH 1:37.5、OCT 1:50、AAC（乙酸）1:1000、PA 1:1000；混合氣味 **4M:1O ＝ MCH 1:46.875 ＋ OCT 1:250**，**4O:1M ＝ MCH 1:187.5 ＋ OCT 1:62.5**。

**電生理（第 1048–1105 行）。** 冰上麻醉後斷頭，在與造影相同的外液中取腦，移除膠質鞘。KC 的電極電阻 11–14 MΩ（火拋光時加約 35 psi 背壓），APL 的電極 6–9 MΩ（不加背壓）。內液（mM）：140 葡萄糖酸鉀、10 HEPES、1 EGTA、4 MgATP、0.5 Na₃GTP、1 KCl、13 biocytin。MultiClamp 700B，3 kHz 低通，10 kHz 取樣；校正液接電位。細胞保持在約 −60 ± 5 mV。KC：只收靜止電位低於 −50 mV 且對去極化電流有放電的細胞；以 600 ms 的 −2 到 ＋30 pA 斜波估放電門檻與 AHP（AHP ＝ 第一個動作電位後的下行峰與放電門檻之差）；以 500 ms 的 −1 pA 恆定階躍加 750 ms、1 pA 遞增的階躍（由 −5 pA 起）估輸入電阻、膜時間常數與放電率。APL：500 ms 的 −50 pA 恆定階躍加 500 ms、50 pA 遞增的階躍（由 −100 pA 起）；bump 與 AHP 的幅度由 **1 nA** 電流注入時的膜電位偏移估計。**AHP 的動力學以「由峰值的 70% 衰減到 30% 所需的時間」量**，而不是指數時間常數——方法節寫明理由：正常睡眠組許多記錄的 AHP 幅度太低，指數擬合得到的衰減估計不可靠。藥理：NS8593（不是 apamin，因為果蠅 SK 對 apamin 不敏感）10 mM DMSO 原液稀釋到外液中，終濃度 10 µM、DMSO 0.1%（v/v）；對照為 0.1% DMSO；ΔAHP ＝ 給藥前與給藥 20 分鐘後在 1 nA 下的 AHP 幅度之差。**方法節另有一句關於樣本數的交代：「各項內在興奮性參數的 *n* 不同，因為不是每一顆記錄到的細胞都能取得每一個參數」**，所有可用的量測都納入。

**基因型（第 950–958 行）。** 行為（圖 1、S1）：`+; nsyb-phiC31, R13F02-p65.AD/UAS-SPARC2-S-mCD8::GFP; R52H09-GAL4.DBD/+`。造影（圖 2）：`+; R13F02-p65.AD/UAS-IVS-GCaMP6f, UAS-CD4-tdTomato; R52H09-GAL4.DBD/+`。KC 電生理（圖 3）與 APL 電生理（圖 4B–4G、S2B–S2E）另加 SPARC2-D-CsChrimson::tdTomato；APL 以 `VT43924-LexA::GAD`（本篇新建）標記。SK 敲降（圖 4H–4J、圖 5、S2F–S2I）：`UAS-Dcr-2.D/+; UAS-mCD8::GFP/UAS-dSK RNAi; VT43924-Gal4.2/+`，對照為 VDRC KK 空著陸位（VDRC 的 KK 文庫把每一條 RNAi 插在同一個固定位點，「空著陸位」就是只有那個位點、沒有裝 RNAi 的對照品系）（`UAS-RNAi Ctrl`，VDRC60100）。**所有品系都在 *w^1118^*（BDSC_5905，見 [[e-w1118]]）背景回交至少五代，RNAi 實驗用的品系除外。**

**統計（第 1181–1185 行的「統計分析」一節）。** 該節只有四句，其中三句是檢定規則：配對兩組用配對 *t* 檢定或 Wilcoxon 配對符號等級檢定（依常態與否）；非配對兩組用不配對 *t* 檢定或 Mann-Whitney U；電流—放電率曲線用重複量數雙因子 ANOVA 加 Bonferroni 事後檢定。全部以 Prism 10 執行。

⚠️ **論文實際用到的檢定有兩種不在這一節裡。** 圖 2E、2F 的一般單因子 ANOVA 加 Tukey 寫在另一節（「氣味間相關」，第 1178–1179 行）；而**圖 2D、4D、4E 的 Kruskal-Wallis 加 Dunn 多重比較全篇只出現在圖說裡**（第 322、620 行），統計節一字未提。本庫以 `grep -ni "kruskal|dunn|tukey"` 逐處核對。**另一個同型的落差在圖 3**：該圖圖說寫「統計比較以 Mann-Whitney 檢定進行」，但其中 B、I、P 三格是電流—放電率曲線，依統計節應為重複量數雙因子 ANOVA——**18 項比較裡有 3 項的檢定名稱，圖說與方法節對不上**。

### 三、結果

#### 3.1 剝奪睡眠選擇性地廢掉相似氣味的辨別（圖 1A–1G）

**第一套（相似）：** CS⁺ ＝ 4O:1M，CS⁻ ＝ 1O:4M。正常睡眠組學得起來（*n* ＝ 39，*p* ＝ 0.01），剝奪組學不起來（*n* ＝ 37，*p* ＝ 0.7342），補眠三小時後恢復（圖上 *n* ＝ 32、圖說寫 *n* ＝ 33，見下；*p* ＝ 0.0026）。

**第二套（不相似）：** CS⁺ 仍是 4O:1M，CS⁻ 換成化學上無關的 PA。正常睡眠組與剝奪組**都**學得起來（*n* ＝ 42 與 27，兩組都 *p* < 0.0001）。

**第三套（互換對照，圖 S1D–S1F，本庫未取得圖）：** 把 1O:4M 當 CS⁺ 訓練，剝奪組一樣學不起來——用來排除「只是對某個比例的先天偏好被改變」。

**第四套（單一氣味，圖 S1A–S1C，本庫未取得圖）：** 只用 OCT 配電擊、對照是乾淨空氣，兩組都學得起來，用來確認古典制約本身沒壞。

> ⚠️ **圖 1D 的 *n* 在圖上與圖說裡不一致**：圖上印 `n=32`，圖說寫 *n* ＝ 33。本庫下載的作者資料封包中，該組實際是 **32 隻**（見 3.8 節），與圖上一致。**這是單一來源自身的不一致，不需裁決。**

#### 3.2 睡眠量與學習表現的回歸（圖 1H、1I）

把 NS 與 SD 兩組的果蠅合在一起，以「夜間（ZT12–ZT24）睡著時間的比例」對 ΔPI 作線性回歸：相似氣味那一套得 Y ＝ −0.3239X ＋ 0.00029、*p* ＝ 0.0375；不相似那一套得 Y ＝ 0.04390X − 0.4856、*p* ＝ 0.7843。論文的讀法是「睡得越多，表現指數越負（學得越好），而且這個關係只在樣式分離上成立」。

> **本庫重算（封包，見 3.8 節）：這條回歸的 *R*² ＝ 0.057**，也就是只解釋 5.7% 的變異；論文只報 *p*。**更要緊的是它在組內不成立**：單看 NS 組（*n* ＝ 39）斜率 −1.047、*p* ＝ 0.108；單看 SD 組（*n* ＝ 37）斜率 −0.718、*p* ＝ 0.396。**合併後顯著、分開後都不顯著**，而兩組的睡眠量本來就被 4.8 小時這條納入門檻切成互不重疊的兩團（圖 1H 上肉眼可見：粉紅點全擠在 0–0.37，灰點散在 0.45–0.95）。**這是把兩個分離的群體合併作回歸會產生的典型結果**，不是連續的劑量—反應關係。

#### 3.3 剝奪睡眠降低族群稀疏度、提高相似氣味的相關（圖 2）

七種刺激（MO 礦物油空白、MCH、OCT、PA、1O:4M、4O:1M、AAC）逐一呈現。**族群稀疏度**（Vinje & Gallant 2000 的指數，公式見方法節）在七種刺激上平均：SD（*n* ＝ 13）顯著低於 NS（*n* ＝ 18），RS（*n* ＝ 13）回到 NS 的水準（NS vs RS 為 ns）。**相似氣味對（4O:1M vs 1O:4M）的 Fisher z 轉換相關**在 SD 顯著高於 NS（***）、RS 顯著低於 SD（**）、NS vs RS 為 ns。**不相似氣味對（4O:1M vs PA）三組之間全部 ns。**

**本庫從圖 2D 判讀的三個點值為 0.938（NS）、0.902（SD）、0.945（RS）**（誤差約 ±0.005；縱軸範圍只有 0.80–1.00，**視覺上的落差被放大了五倍**）。

> **※ 推論：把稀疏度指數換算成「有反應的細胞比例」。** 若把族群稀疏度的定義代入一個理想化的情形——有反應的細胞強度相同、其餘為零——可得 $S_p=(1-f)/(1-1/N)$，其中 *f* 是有反應的比例、*N* 是 ROI 數。以 *N* ＝ 175（方法節寫每隻取 150–200 顆）代入，三組對應到 ***f* ≈ 6.7%（NS）、10.3%（SD）、6.0%（RS）**。**這個換算是本庫做的，論文沒有算**；它是下界——真實的反應幅度有強弱之分，同一個 *S_p* 會對應到更大的 *f*。意義在於：摘要說「活躍的 Kenyon 細胞數目增加」，**而全篇沒有任何一張圖量過細胞數目**（已 `grep` 全文 `number of active`、`fraction of`、`responsive`、`responding`，只命中摘要與正文的那兩句敘述，以及方法節的門檻定義），這個換算是本頁能給的最接近的量。6.7% 與 10.3% 都落在論文引言自己引的「5%–10%」區間附近——**6.7% 落在區間內，10.3% 略高於上緣**。

**本庫另以 300 dpi 重繪圖 2C 的三張矩陣，以色標逐格反查相關係數**（色標刻度 0.2／65 像素，判讀誤差約 ±0.03；對角線一律讀到色標上限 0.81，實際為 1.0，表示色標在頂端被截斷）：

| 氣味對 | NS | SD | RS |
|---|---|---|---|
| **4O:1M vs 1O:4M（相似，圖上洋紅虛線框）** | 0.48 | **0.77** | 0.51 |
| **4O:1M vs PA（不相似，圖上橘色虛線框）** | 0.39 | 0.48 | 0.29 |
| 4O:1M vs OCT | 0.53 | **0.65** | 0.57 |
| 氣味—氣味 15 格的平均（不含 MO） | 0.363 | 0.449 | 0.401 |
| **與礦物油空白（MO）的 6 格平均** | **0.368** | **0.482** | **0.362** |

> **這張表最值得看的是最後一列，而論文從未提過它。** 剝奪睡眠之後，KC 的反應樣式**與礦物油空白的相關**也從約 0.37 升到約 0.48，補眠後回到 0.36——幅度與相似氣味那一對的變化同一個量級。礦物油是溶劑對照，照理不該有氣味表徵可言。**所以「重疊變大」至少有一部分不是氣味之間的重疊，而是整體相關性（或雜訊）普遍上升。** 論文只挑了兩格做統計（圖 2E、2F），其餘各格只以顏色呈現。※ 推論：本列是色階判讀值的平均，不是論文報的數字。
>
> 另一個同方向的細節：**圖 2D 的稀疏度是「七種刺激的平均」，而七種裡有一種是礦物油空白**（圖 2C 的矩陣恰好是 MO ＋ 六種氣味）。空白刺激幾乎不引起反應，它的稀疏度會接近 1，把三組的平均一起往上推。**本庫由方法節斷定空白確實納入平均**（礦物油被明寫為全部嗅覺刺激中的空白刺激，且 14 次試驗 ÷ 每種兩次 ＝ 7 種）；論文仍沒有分別報告各氣味的稀疏度：`？待查`。

#### 3.4 Kenyon 細胞的內在電性沒有改變（圖 3）

αβ、α′β′、γ 三型各做全細胞記錄，逐一比較靜止電位、輸入電阻、放電門檻、膜時間常數、AHP 幅度與電流—放電率曲線，**18 項比較全部不顯著**（Mann-Whitney）。論文只報了一個 *p* 值：αβ 的 AHP 幅度 *p* ＝ 0.1119（NS *n* ＝ 11、SD *n* ＝ 8）。

> **這是一個陰性結論，而它的檢定力沒有被評估。** 各項的 *n* 由 4 到 25 不等，**最小的一格是 α′β′ 的 AHP 幅度（NS *n* ＝ 4、SD *n* ＝ 7）**。沒有效應量、沒有檢定力分析、沒有等價性檢定。更要注意方向：**唯一被報出 *p* 值的那一項（αβ 的 AHP，*p* ＝ 0.1119）趨勢與 APL 上的發現同向**（SD 的 AHP 更深），只是沒到顯著。論文據此寫「12 小時急性睡眠剝奪不改變 KC 的內在興奮性」——以本庫的規則，這句話應該讀成「在這個樣本數下測不出差別」。**本頁把它列為問題與限制第 2 條。**

**陽性對照是有的**：同一套記錄在 APL 上測出了差別（圖 4），所以這套方法並非測不出任何東西。但那是不同的細胞與不同的刺激協定，不是嚴格意義上的陽性對照。

#### 3.5 APL 的首次全細胞記錄，以及剝奪睡眠後的 AHP（圖 4A–4E）

**APL 的基本電性（圖 4B、圖 S2B，後者本庫未取得）：不放電，對體細胞電流注入呈平緩的梯度反應；強去極化時出現一個類似小動作電位的「bump」，作者據此推測它仍有電壓閘控通道。輸入電阻約 120 MΩ，比 KC 的約 8–11 GΩ 低將近兩個數量級**（本庫換算：67 到 92 倍）。作者把這個高漏電導與它「分區活動、局部抑制」的性質連起來（引 Amin et al. 2020）。論文寫「昆蟲的 APL 將近二十年前就被指認出來，卻一直沒有人對它做過全細胞膜片鉗記錄」——這是一句唯一性宣稱，本庫無法核實（Liu & Davis 2009、Tanaka et al. 2008 都不在庫內）。

**剝奪睡眠後沒有改變的：** 靜止電位、輸入電阻、bump 的幅度、觸發 bump 的門檻電流（圖 S2B–S2E，本庫未取得）。

**改變的是 AHP（1 nA 電流注入後）：**

| 讀數 | NS | SD | RS | 檢定 |
|---|---|---|---|---|
| AHP 幅度（mV，圖 4D） | 約 −2.5（*n* ＝ 20） | 約 −6.1（*n* ＝ 20） | 約 −1.8（*n* ＝ 11） | NS vs SD ***；SD vs RS ****；NS vs RS ns |
| 30–70% 衰減時間（ms，圖 4E） | 約 62（*n* ＝ 17） | 約 160（*n* ＝ 18） | 約 24（*n* ＝ 11） | NS vs SD **；SD vs RS ****；NS vs RS ns |

（三組的點值為本庫從圖上判讀，誤差約 ±0.3 mV 與 ±8 ms。）

> **兩點稽核。**
>
> **(a) 「恢復到與正常睡眠無法區分」這句話，在點估計上其實是越過去了。** RS 的 AHP 幅度（約 −1.8 mV）比 NS（約 −2.5 mV）淺，衰減時間（約 24 ms）約為 NS（約 62 ms）的四成，而且 RS 那一組的分布明顯比 NS 緊。兩個比較都標 ns（Dunn 事後檢定，*n* ＝ 11 對 17–20）。**「ns」在這裡只代表沒測出差別，不代表相同**；論文的 "indistinguishable from normal sleep controls" 把前者寫成了後者。
>
> **(b) 論文正文用一個時間常數論證「與 SK 通道的動力學相符」，而那個數字與圖 4E 對不上。** 正文寫「被放大的 AHP 其衰減時間常數為 491.1 ± 72.17 ms（平均 ± SEM），與 SK 通道媒介的 AHP 動力學相符」。**但方法節說明了，指數擬合只對剝奪組可行、正常睡眠組做不到，所以跨組比較才改用 30–70% 衰減時間。** 若 AHP 的衰減是單一指數，兩個量的換算關係是 $t_{30\text{–}70}=\tau\ln(70/30)=0.847\,\tau$；以圖 4E 剝奪組約 160 ms 回推，*τ* 應為約 **190 ms**，而不是 491 ms，差約 2.6 倍。**這表示 AHP 的衰減不是單一指數，或兩個量取自不同的細胞子集**（圖 4E 的 *n* ＝ 18；*τ* 的 *n* 論文沒寫）。詳細統計在本庫未取得的補充資料裡：`？待查`。**這一點要緊，是因為「491 ms 與 SK 的動力學相符」是把 AHP 歸給 SK 的第一條線索**，藥理與基因證據（3.6 節）才是主力。

#### 3.6 那一段 AHP 由 SK 通道媒介（圖 4F–4J）

**藥理（圖 4F、4G）：** NS8593（SK 通道的選擇性負向調節劑）在兩種條件下都讓 AHP 消失；**被它擋掉的那一份 AHP（ΔAHP）在剝奪組顯著較大**：NS 約 3.0 mV（*n* ＝ 6）對 SD 約 6.9 mV（*n* ＝ 7），*p* < 0.05。

> **本庫把這兩個數字與圖 4D 的總 AHP 並列（論文沒有並列）：** NS 的 SK 依賴成分 3.0 mV 對總 AHP 約 2.5 mV；SD 的 6.9 mV 對約 6.1 mV。**兩組的比值都在 1.1–1.2 之間，也就是 SK 幾乎解釋了全部的 AHP，而不只是「增加的那一份」。** 兩組的差值也幾乎相等（總 AHP 差 3.6 mV，SK 依賴成分差 3.9 mV）。論文的措辭是 "largely SK channel-mediated"（大部分由 SK 媒介），本庫的並列支持更強的說法。**但兩張圖是不同的細胞樣本（*n* ＝ 20／20 對 6／7），比值略大於 1 可能只是取樣差異，不必當成「超過 100%」來解釋。**

**基因（圖 4H–4J）：** 只在 APL 裡以 RNAi 敲降 SK，剝奪睡眠後的 AHP 幅度（約 −1.4 mV，*n* ＝ 5）顯著小於 RNAi 對照（約 −3.9 mV，*n* ＝ 6，*p* < 0.01），衰減時間（約 85 ms 對約 380 ms，*p* < 0.05）亦然。

> **注意這一組與圖 4C–4E 不能並排：電流注入是 ＋2 nA（圖 4H 標示），而圖 4C–4E 是 ＋1 nA**；基因型也不同（RNAi 品系未回交到 *w^1118^* 背景，方法節明寫）。所以「敲降後的 −1.4 mV 接近正常睡眠的 −2.5 mV」這種跨圖比較不成立，論文也沒有做。
>
> **缺的對照：正常睡眠下的 APL>SK RNAi 沒有做電生理**（圖 4H–4J 只有剝奪組兩個基因型）。因此嚴格說來，本組實驗證明的是「敲降 SK 會讓剝奪後的 AHP 變小」，而不是「敲降 SK 消除了剝奪造成的增加」——後者需要四格（兩基因型 × 兩睡眠狀態）。方法節提到圖 S2F–S2I 也是敲降實驗，**本庫未取得該圖**，不排除那四格就在裡面：`？待查`。

#### 3.7 APL 專一敲降 SK 救回行為（圖 5）

相似氣味那一套作業，四個組別（兩基因型 × 兩睡眠狀態），全部以組內訓練前後的 Wilcoxon 配對檢定判讀：

| 組別 | *n* | 論文報的 *p* | 判讀 |
|---|---:|---|---|
| APL > RNAi Ctrl，正常睡眠（圖 5A） | 43 | 0.0302 | 學得起來 |
| APL > RNAi Ctrl，剝奪（圖 5B） | 41 | 0.8366 | 學不起來 |
| APL > SK RNAi，正常睡眠（圖 5C） | 44 | 0.0041 | 學得起來 |
| APL > SK RNAi，剝奪（圖 5D） | 31 | 0.0051 | **仍然學得起來** |

論文據此主張：在 APL 裡壓制 SK 通道可以緩解睡眠喪失對樣式分離的損害。

#### 3.8 本庫以作者公開的封包重算行為資料

**論文的兩張行為圖共九個面板（圖 1B、1C、1D、1F、1G 與圖 5A、5B、5C、5D）從頭到尾只做組內的前後比較，沒有任何一次直接比較兩組的 ΔPI。** 全篇唯一跨組的行為分析是圖 1H／1I 的回歸，**而那正是上面 3.2 要拆解的對象**——它把有睡與剝奪兩群果蠅合在一起做回歸。 「一組顯著、另一組不顯著」本身不是兩組有差別的證據。本庫從 Zenodo 的 `idoc_sparse coding.zip` 取出六個結果表，重建每一隻果蠅的 Pre／Post／ΔPI，先確認重建正確（圖 1H 的回歸式逐位重現、各組隻數全部吻合），再補做論文沒做的檢定。

**(a) 組內檢定的重現（scipy 的 Wilcoxon 配對符號等級檢定，預設捨棄零差值）：**

| 組別 | 論文報的 *p* | 本庫重算 |
|---|---|---|
| 相似／NS（*n* ＝ 39） | 0.01 | 0.0108 |
| 相似／SD（*n* ＝ 37） | 0.7342 | 0.7275 |
| 相似／RS（*n* ＝ 32） | 0.0026 | 0.0034 |
| 圖 5A（*n* ＝ 43） | 0.0302 | 0.0311 |
| 圖 5B（*n* ＝ 41） | 0.8366 | 0.8378 |
| 圖 5C（*n* ＝ 44） | 0.0041 | 0.0050 |
| 圖 5D（*n* ＝ 31） | 0.0051 | 0.0063 |

七個值的結論全部相同，差異落在第三位小數。本庫試過三種零差值處理（wilcox／pratt／zsplit）都無法完全對上，論文沒有交代 Prism 的設定：`？待查`。

**(b) 論文沒有做的跨組比較（Mann-Whitney，雙尾，對象是 ΔPI）：**

| 比較 | 兩組的 ΔPI 平均 | *p* | 意義 |
|---|---|---|---|
| **相似：NS vs SD** | −0.219（*n* ＝ 39）對 −0.037（*n* ＝ 37） | **0.1025** | **不顯著** |
| 相似：SD vs RS | −0.037 對 −0.292（*n* ＝ 32） | 0.0432 | 顯著（未校正多重比較） |
| 相似：NS vs RS | −0.219 對 −0.292 | 0.4593 | 不顯著 |
| 三組一起（Kruskal-Wallis） | — | 0.0868 | 不顯著 |
| **圖 5：剝奪下 SK RNAi vs 對照 RNAi** | −0.212（*n* ＝ 31）對 −0.005（*n* ＝ 41） | **0.0347** | **顯著** |
| 圖 5：正常睡眠下 SK RNAi vs 對照 RNAi | −0.182（*n* ＝ 44）對 −0.181（*n* ＝ 43） | 0.8484 | 不顯著（敲降本身不影響學習） |
| 圖 5：對照 RNAi 的 NS vs SD | −0.181 對 −0.005 | 0.1267 | **不顯著** |
| 圖 5：SK RNAi 的 NS vs SD | −0.182 對 −0.212 | 0.5572 | 不顯著 |

> **結論分兩半，而兩半的方向相反。**
>
> **救援那一半經得起考驗。** 「在 APL 敲降 SK 讓剝奪過的果蠅仍能辨別相似氣味」在直接的跨組比較下顯著（*p* ＝ 0.0347），而且敲降本身在正常睡眠下不改變成績（*p* ＝ 0.8484）。這是本篇最硬的一塊行為證據。
>
> **缺損那一半沒有。** 「剝奪睡眠損害樣式分離」這個核心主張，在兩套互相獨立的資料上都沒有通過跨組比較：圖 1 的 *p* ＝ 0.1025，圖 5 的對照基因型 *p* ＝ 0.1267。三組一起的 Kruskal-Wallis 也是 *p* ＝ 0.0868。**兩次的方向都與論文一致、效應量也相當（ΔPI 約 −0.22 對 −0.04、−0.18 對 −0.01），只是都沒到 0.05。** 加上 3.2 節的回歸分解（合併顯著、分組不顯著），本篇對「剝奪造成缺損」這一步的支持，**全部來自「有顯著／無顯著」的對比**。
>
> **而論文對這一半用的動詞是斷言。** 結果節的收句是 "Collectively, these results **demonstrate** that sleep deprivation impairs odor pattern separation in flies"——「demonstrate（證明）」底下的全部檢定都是組內的訓練前後比較。
>
> 這不是說結論是錯的——方向一致、可被補眠逆轉、而且救援實驗自己通過了跨組檢定，都是支持它的理由。**但引用本篇時不應寫成「本篇證明剝奪睡眠損害樣式分離」，而應寫成「本篇在兩套樣本上看到一致方向、但未做（且本庫補做後未通過）跨組檢定的缺損」。**

**(c) 封包裡有兩組不在論文裡的資料。**

| 封包中的組別 | *n* | ΔPI 平均 | 組內 Wilcoxon | 說明 |
|---|---:|---|---|---|
| `NS (zt4-6)` | 33 | −0.112 | **0.2493（不顯著）** | 一組在 **ZT4–6** 測試的正常睡眠果蠅，即與補眠組相同的時段。**論文的任何一張圖都沒有它** |
| `RS`（限 asleep < 0.1） | 24 | −0.259 | 0.0363 | 補眠組中剝奪得最徹底的子集 |

> **`NS (zt4-6)` 這一組值得單獨記。** 論文的 NS 組在 ZT0–3 測試，RS 組在 ZT3–6 測試，兩組差了一個時段；封包裡這一組正好補上「正常睡眠、ZT4–6」這一格，**而它的組內檢定不顯著**。本庫以 Mann-Whitney 比較它與 ZT0–3 的 NS 組，*p* ＝ 0.3392（不顯著），與 RS 組比 *p* ＝ 0.1295（不顯著）——所以它既測不出與正常睡眠組的差別，也測不出與補眠組的差別，*n* ＝ 33 下三組互相分不開。**它最直接的用途是提醒：以「組內顯著與否」判讀時，換一個測試時段就可能讓同一種處理從『學得起來』變成『學不起來』。** ※ 推論（不確定）：圖 1D 圖說那個對不上的 *n* ＝ 33 恰好等於這一組的隻數，但本庫無法確認兩者有關，也不排除只是巧合。
>
> **本庫沒有把這兩組寫成「論文藏起來的資料」。** 作者把它們放進公開封包，本身就是公開的；論文沒有圖也沒有文字提到它們，可能是因為它們是探索性的。本頁只記錄「封包裡有、論文裡沒有」這個事實。

### 四、討論

**論文的主張，逐條評價：**

1. **「睡眠喪失選擇性地損害樣式分離，而不影響古典制約。」** 選擇性這一半（相似壞、不相似與單一氣味不壞）在組內判讀下清楚，而且有三套對照（互換 CS⁺、不相似對、單一氣味）。**但缺損這一半在跨組檢定下不成立（3.8 節）。** 另外「不影響古典制約」的證據（圖 S1A–S1C）本庫未取得。
2. **「這個缺損與蕈狀體稀疏編碼的瓦解相關。」** 相關（correlates）是論文自己的用字，準確。**要注意行為與造影不是同一批果蠅、連基因型都不同**（行為組帶 SPARC2-S-mCD8::GFP，造影組帶 GCaMP6f 與 CD4-tdTomato），而且**造影用的氣味濃度是行為的十倍**（3.3 節下方與問題與限制第 5 條）。
3. **「睡眠喪失增強 APL 上 SK 通道媒介的後超極化。」** 這是本篇最紮實的一塊：藥理與基因兩路互相獨立，而且補眠可逆。**本庫的並列進一步顯示 SK 幾乎解釋了全部的 AHP**（3.6 節）。
4. **「因而降低對 Kenyon 細胞的回饋抑制，損及稀疏編碼。」** **這一步是推論，而論文對它的用字前後不一致。** 保留的一側只有兩句，都在結果節："potentially reducing their inhibitory feedback"、"This mechanism may underlie"。斷言的一側有四處：**引言** "...which in turn reduces the levels of feedback inhibition and alters the sparse coding in the mushroom body"、**摘要** "leading to reduced levels of feedback inhibition onto Kenyon cells and compromised sparse coding"、**結果節**（保留語的同一段下一句 "Importantly, recovery sleep renormalizes this increased AHP, effectively restoring sparse coding"，以及同一小節收尾段的 "The enhanced AHP silences APL and reduces inhibitory feedback to excitatory Kenyon cells"）、**討論** "This reduction in feedback inhibition compromises sparse coding within the mushroom body, impairing pattern separation"（其前一句是 hedge："This augmented AHP **likely** prolongs the refractory period..."）。沒有任何實驗量過睡眠剝奪後 APL 送給 KC 的抑制量，也沒有在敲降 SK 的果蠅身上重做造影。⚠️ 單篇自身用字不一致（見限制第 9 條）。
5. **「APL 是睡眠的靶，而不是睡眠的調節者。」** 論文以文獻（APL 與促眠的 DPM 有電偶合，但抑制 APL 對睡眠只有微弱效果）支持這個分工，**本篇自己沒有做任何操弄 APL 後量睡眠的實驗**。
6. **「稀疏編碼是演化上保守的，所以這個機制可能普遍存在。」** 這是外推，論文自己標示為 "likely"。

**與本庫既有頁面的關係：**

- **[[e-apl-neuron]] 的「庫內沒有 APL 的生理功能」這句話，從本篇起要改寫**，但改寫的幅度有限：本篇給了 APL 的**內在電性**（非放電、高漏電導、bump、AHP），以及一個**隨睡眠狀態變化的參數**，**仍然沒有量過 APL 對 KC 的抑制量**。所以精確的說法變成：庫內有了 APL 的內在電生理，仍然沒有 APL 的回饋抑制強度。
- **[[c-sparse-coding]] 多了第一筆「把稀疏度當成依變數、拿一個生理狀態去推它」的來源。** 該頁既有的來源不是量稀疏度（Hige 2015、Chan 2026）就是指定稀疏度（模型各篇）；本篇是第一筆讓稀疏度在同一批動物身上來回變動的。
- **[[c-sleep-regulation]] 的「四篇都用 TriKinetics DAM」要改**：本篇用的是影像追蹤的 ethoscope（2 Hz），而且剝奪採閉迴路。本篇也是該頁第二篇寫明「連續 5 分鐘不動」判準的來源。
- **[[c-performance-index]] 多了一種新的 PI**：分子分母都是**同一隻果蠅進入抉擇區的次數**，不是果蠅的隻數。
- **與 [[s-reyes-2026-vpm3-sleep-arousal]] 沒有矛盾，但有一個尚未被任何人處理的交叉點**：Reyes 2026 的 VPM3 是章魚胺神經元，影響睡眠與激發；本篇的 APL 是蕈狀體內的 GABA 神經元，論文主張它是睡眠的靶而非調節者。兩篇用的睡眠讀數與裝置都不同，不可並排（見 [[c-sleep-regulation]]）。
- **與 [[s-manoim-2026-voltage-dependent-machr-b]] 的交叉點最值得注意、而且兩篇互相不知道對方。** 兩篇同年同刊，都主張蕈狀體裡有一道「活動依賴的側向抑制」在維持稀疏與專一性，但指認的零件完全不同：Manoim 2026 說是 **KC 之間**由 mAChR-B 媒介的膽鹼性側向抑制（抑制強度由接收端的膜電位決定），本篇說是 **APL → KC** 的 GABA 回饋抑制（強度由 APL 自己的 SK 通道決定）。**兩者不互斥，也沒有任何一篇做過能分辨兩者的實驗。** 本頁不開矛盾條目——它們不是對同一個量給出牴觸的值，而是兩個未被一起檢驗的機制（已寫進 [[c-sparse-coding]] 的陷阱）。

### 五、問題與限制

1. **圖 1 與圖 5 的九個行為面板從頭到尾只做組內前後比較，沒有任何一次直接比較兩組 ΔPI 的檢定。**（唯一跨組的行為分析是圖 1H／1I 的回歸，而它把有睡與剝奪兩群合在一起跑，正是 3.2 要拆解的對象。）**範圍限定**：補充圖 S1 另有 S1A–S1H 共八格行為資料，本庫未取得，**不排除其中另有跨組檢定**：`？待查`。 本庫以作者公開的原始資料補做之後，救援實驗通過（*p* ＝ 0.0347），而核心的「剝奪造成缺損」在兩套獨立樣本上都沒通過（*p* ＝ 0.1025、0.1267），三組一起的 Kruskal-Wallis 也是 *p* ＝ 0.0868。見 3.8 節。
2. **「KC 的內在興奮性不變」是一個沒有評估檢定力的陰性結論。** 18 項比較全部 ns（圖 3 共 21 格，其中 A、H、O 三格是 biocytin 充填的影像、不是比較；本庫 2026-12-08 逐格重數），而樣本數小到 *n* ＝ 4；唯一報出 *p* 值的那一項（αβ 的 AHP，*p* ＝ 0.1119）趨勢與 APL 上的發現同向。沒有效應量、沒有等價性檢定。**各格 *n* 不同的原因方法節有交代**（第 1102–1105 行）：「樣本數在各項內在興奮性參數之間不同，因為不是每一顆記錄到的細胞都能取得全部參數，有些特徵 Clampfit 在部分記錄中偵測不到；每一項都盡可能納入所有可得的量測」——也就是逐項挑選可用的細胞，而不是每一顆都量完整套。
3. **機制鏈中最關鍵的一環沒有被量過：敲降 SK 之後 KC 的編碼有沒有恢復稀疏。** 圖 2 的造影只做了 NS／SD／RS 三組，沒有任何一組帶 SK RNAi。同樣地，**沒有人量過睡眠剝奪後 APL 送給 KC 的抑制量**。**論文的用字在這一點上自相矛盾**：結果節寫 "potentially"、"may underlie"（與此相符），但引言、摘要、結果節自己的另外兩句與討論都寫成斷言（逐句見 4.4）。**所以引用本篇時，不只是「不要自己升級」，還要註明論文已經升級過。** 另外，核心的行為結論句用的動詞也是斷言——"Collectively, these results **demonstrate** that sleep deprivation impairs odor pattern separation in flies"——而那句話底下的全部檢定都是組內前後比較。
4. **缺一格四宮格的電生理對照：** 圖 4H–4J 只比了剝奪條件下的兩個基因型，沒有正常睡眠下的 APL>SK RNAi。所以嚴格說，這組實驗顯示的是「敲降降低剝奪後的 AHP」，不是「敲降消除了剝奪造成的增加」。圖 S2F–S2I 可能有，本庫未取得。
5. **造影用的氣味濃度是行為的十倍。** 行為：MCH 1:375、OCT 1:500、PA 1:10000；造影：MCH 1:37.5、OCT 1:50、PA 1:1000。混合氣味的做法也不同——行為靠氣流比例（0.4 對 1.6 L/min），造影靠事先稀釋。**而稀疏度本來就隨氣味濃度變**，所以造影量到的稀疏度不能直接當成行為當下的稀疏度。論文沒有討論這個落差。（**本庫換算：造影的兩種混合氣味雖然寫成 1:46.875／1:250 與 1:187.5／1:62.5 這種看起來不是 4:1 的數字，但若換算成「各佔該氣味單獨使用濃度的幾成」，恰好是 0.8 與 0.2，也就是 4:1。這一點論文沒有說明。**）
6. **稀疏度的分母是一個切面上的 150–200 顆 KC**，而一側腦的 KC 約兩千顆。「族群稀疏度」因此是對一個約十分之一的樣本算的，且各隻果蠅取的切面不同。
7. **族群稀疏度的平均含一個空白刺激，而這一點是本庫從方法節查出來的，不是圖說寫的。** 圖 2D 寫「七種嗅覺刺激的平均」，正文卻寫「六種氣味」。方法節（第 1042–1043 行）解開這個落差：「在全部嗅覺刺激之中，礦物油被納為一個空白刺激，每次記錄都最先呈現」；而造影共 14 次刺激試驗、每種刺激各呈現兩次，**14 ÷ 2 ＝ 7 也與「七種刺激含礦物油」吻合**。所以那個平均裡有一格是空白——空白幾乎不引起反應，稀疏度接近 1，會把三組的平均一起往上推（三組都被推高，所以組間差異不受影響）。**論文仍然沒有逐一氣味報告稀疏度**，所以「哪幾種氣味掉得最多」在本庫是 `？待查`。
8. **「重疊變大」不只發生在氣味之間。** 本庫對圖 2C 的色階量測顯示，與礦物油空白的相關也從約 0.37 升到約 0.48、補眠後回到 0.36（3.3 節表）。論文只對兩格做了統計。
9. **論文自身的六處不一致（不需裁決；2026-12-08 驗收輪由四處增為六處——原列 (a)(b)(c) 三項，加上以「另」帶過的分析軟體版本共四項）：** (a) 圖 1D 圖上 `n=32`、圖說 *n* ＝ 33（封包為 32 隻）；(b) 圖 2C 的補眠組寫 *n* ＝ 12，而同一張圖的 D、E、F 三格寫 *n* ＝ 13；(c) 同一個混合氣味在不同位置寫成 `1O:4M`（軸標、圖 2E）與 `4M:1O`（圖 2C、2E 的圖說），兩者是同一種配方。(d) 方法節寫 pCLAMP 10，關鍵資源表寫 pClamp 11.3；**(e) 同一個機制步驟的用字前後不一致**——結果節寫 "potentially reducing their inhibitory feedback"、"may underlie"（保留），而引言、摘要、結果節自己的另外兩句（同段下一句 "effectively restoring sparse coding"、同小節收尾段 "The enhanced AHP silences APL and reduces inhibitory feedback"）與討論都寫成斷言（逐句見 4.4）；**(f) 圖 3 的圖說寫全部比較用 Mann-Whitney，而其中 B、I、P 三格是電流—放電率曲線，依方法節的統計分析一節應為重複量數雙因子 ANOVA 加 Bonferroni**（見方法節）。
10. **兩張補充圖全部未取得**（Europe PMC 的補充檔案端點回傳一個只含空白 `gr4.gif` 的 130 bytes 壓縮檔）。受影響最大的三處：(a) 圖 S1A–S1C 是「古典制約沒壞」這個對照的全部證據；(b) 圖 S1D–S1F 是互換 CS⁺ 的對照；(c) 圖 S2B–S2E 是「APL 其他電性都沒變」的證據，而這正是把結論限縮到 AHP 的依據。
11. **救援實驗依賴單一條 RNAi 品系，而敲降效率全篇沒有量過。** 圖 5 的救援與圖 4H–4J 都用 VDRC 的 `UAS-SK RNAi`（v103985，KK 文庫），對照是 KK 空著陸位（VDRC60100）。**本庫以 `grep -ic "qpcr\|rt-pcr\|knockdown efficiency\|validated"` 核對全文與關鍵資源表，零命中**：沒有定量敲降效率、沒有第二條獨立的 RNAi、沒有 SK 突變體、沒有回復（rescue）實驗。唯一的間接驗證是圖 4I、4J 的 AHP 幅度與衰減時間確實變小，**而那一組 *n* ＝ 5 對 6**。品系來源論文以引用前作交代（關鍵資源表第 946 行掛文獻 54，Walcott et al. 2018），本篇自己沒有重測。**範圍限定**：圖 S2F–S2I 是敲降實驗的電生理，本庫未取得，**不排除驗證在其中**：`？待查`。因為救援是全篇最硬的一塊行為證據（也是唯一通過跨組檢定的一塊），這個缺口值得寫出來。

12. **電生理做在離體腦上，而方法節沒有交代取腦的時機與記錄的持續性。** 原文只寫「在斬首前不久以冰麻醉」（第 1049 行）；ZT 時段只在睡眠那一節統一寫了 ZT0–3（補眠組 ZT3–6），電生理一節本身沒有再寫，**也沒有寫每一次記錄距剝奪結束的實際時距（只有 ZT 窗口），沒有寫 APL 每隻取幾顆細胞，也沒有寫一次記錄能維持多久**。（**Kenyon 細胞那一側論文寫了**：第 1064 行「每側腦只做一次記錄，以便事後乾淨地判定 KC 型別」；APL 那一段沒有對應的交代。）。這同時有兩面：一面是限制（AHP 的差異在離體腦裡能維持多久不明，補眠組的「3 小時」尤其難校準）；另一面是正面的——**差異能活過解剖，指向細胞內在的持續變化，而不是當下的網路狀態**。論文兩面都沒有討論。

13. **方法節寫了載劑對照，正文與圖都沒有呈現它的結果。** 第 1100 行寫「0.1% DMSO（v/v）加進外液作為載劑對照」，但圖 4F、4G 只有正常睡眠與剝奪兩組的 NS8593 ΔAHP，**沒有任何一格是 DMSO 單獨的 ΔAHP**，正文也沒有指向補充圖（本庫以 `grep -ni "DMSO\|vehicle"` 核對全文，只命中關鍵資源表與方法節這兩處）。因為 NS8593 的效應是以「給藥前 vs 給藥 20 分鐘後」算出來的，**時間本身就是一個混淆**，載劑對照正是用來排除它的那一組。**範圍限定**：圖 S2F–S2I 本庫未取得，不排除載劑對照放在其中：`？待查`。

14. **本頁稽核出來、論文自己沒處理的問題：** **「被放大的 AHP 其衰減時間常數 491.1 ± 72.17 ms」與圖 4E 的 30–70% 衰減時間對不上。** 單一指數下兩者應滿足 $t_{30\text{–}70}=0.847\tau$，以圖 4E 剝奪組約 160 ms 回推 *τ* ≈ 190 ms，與 491 ms 差約 2.6 倍。**而那個 491 ms 正是論文把 AHP 歸給 SK 通道的第一條線索**（「與 SK 的動力學相符」）。可能的解釋有二：衰減不是單一指數，或兩個量取自不同的細胞子集；論文都沒有交代，詳細統計在未取得的補充資料裡。

### 六、未來

**論文自陳的方向：** 討論節收在一個問題上——睡眠與清醒如何在不同細胞型別上把 SK 通道的活性維持在最適水準，是未來重要的課題。作者並提出一個尚未檢驗的延伸：學習**之後**的睡眠可能用同一個機制（把 APL 的興奮性重新正規化）來促進記憶鞏固與彈性更新，也就是本篇量到的機制不只作用在編碼階段。

**本庫關注的後續：** 本篇留下的最大開口是「APL 的 SK → KC 的稀疏度」這一格，而庫內已經有兩套可以填它的工具——[[s-charonitakis-2026-dishabituation-circuit]] 的 `APL-Gal4` 行為操弄，和本篇自己的 `VT43924` 驅動品系加鈣造影。第二個開口是把本篇與 [[s-manoim-2026-voltage-dependent-machr-b]] 放在同一套實驗裡：兩篇各指認了一道活動依賴的側向抑制（APL→KC 的 GABA 與 KC→KC 的膽鹼性），**庫內目前沒有任何一筆資料能判斷哪一道負責哪一部分的稀疏度**。第三個開口在 [[c-sleep-regulation]]：本篇是庫內第一篇用影像追蹤與閉迴路剝奪的來源，而其餘四篇都用 TriKinetics 的 DAM 量睡眠，**而其中只有 [[s-reyes-2026-vpm3-sleep-arousal]] 真的做過剝奪（開迴路、每分鐘震 6 秒）**——[[s-yan-2026-pam-dpm-sleep-ltm]] 不做剝奪（睡眠是被活化 PAM-α1／DPM 間接打碎的，再用 THIP 補回來）、[[s-aso-2014-mbon-valence]] 用 dTrpA1 活化各型 MBON 改變睡眠量、[[s-kurata-2026-clock-neuron-octopamine-ltm]] 只把睡眠當排除性對照。**所以「閉迴路對開迴路」這個比較在庫內只有兩篇可比，而兩篇從未被任何一篇並列過**。

**尚未被回答的：** 樣式分離在果蠅身上是否還有蕈狀體以外的實作（本庫的 [[t-visual-learning-circuits]] 那條線完全沒有碰過）；SK 通道的活性是被什麼訊號依睡眠狀態調上調下的（本篇只量結果，不碰上游）；以及本篇量到的一切是否只適用於雌蠅（全部實驗都用交配過的雌蠅）。

---

## 圖

### 圖 1：剝奪睡眠廢掉相似氣味的辨別，不相似的不受影響

![Figure 1：剝奪睡眠後相似與不相似氣味辨別學習的比較](../../assets/chen2026-fig1.jpg)

<small>圖片出處：Chen, Huang, Ortega et al. *Current Biology* 36(7):1633–1643.e6 (2026)，Figure 1。© 2026 The Authors，CC BY-NC-ND 4.0；整張原樣重製，未裁切分格、未改色、未加標註。全文見 [PMC13075853](https://pmc.ncbi.nlm.nih.gov/articles/PMC13075853/)。</small>

> **原圖說（Figure 1）：** Acute SD impaired learned discrimination of similar but not dissimilar odor pairs. (A) Experimental paradigm illustrating the learned odor discrimination task, comprising pre-training test, aversive conditioning (training), and post-training test phases plotted vertically against time. Colored rectangles indicate odor presentations. For similar odor discrimination, blends of OCT and MCH were used at ratios of 4:1 (4O:1M; CS+) and 1:4 (1O:4M; CS−). (B–D) Discrimination performance for similar odor mixtures. Upper: bars show 12:12 light-dark cycles (white: light, black: dark), zeitgeber time 0 (ZT0) indicates the light on, and arrows indicate the timing of the learned odor discrimination task. Left: representative trajectories of fly positions in the chamber (horizontal dimension) over time (vertical dimension) before and after conditioning. Right: quantification of learning (performance index). (B) Normal sleep flies (n = 39; p = 0.01) successfully learned to discriminate similar odor mixtures, with the performance index significantly reduced after conditioning. (C) Sleep-deprived (SD) flies (12 h; n = 37; p = 0.7342) failed discrimination. (D) Sleep recovery flies (3 h recovery after 12 h deprivation; n = 33; p = 0.0026) regained discrimination. (E) Experimental paradigm of the dissimilar odor mixture discrimination task, with 4O:1M as CS+ and PA only as CS−. (F and G) Representative trajectories and learning performance quantification are presented similarly as described above. Both (F) the normal sleep (n = 42; p < 0.0001) and (G) the SD groups (n = 27; p < 0.0001) successfully learn to discriminate the dissimilar odors. (H and I) Correlation analysis between sleep amount (fraction of time asleep during ZT12–ZT24) and learning performance (Δ performance index) for flies shown in (B), (C), (F), and (G). Solid lines represent linear regression fits, and dashed lines indicate 95% confidence intervals. (H) For similar odor discrimination (4O:1M vs. 1O:4M), a significant negative association was observed between sleep amount and learning performance (p = 0.0375). The regression line (y = −0.3239x + 0.00029) indicates that increased sleep was associated with more negative performance indices. (I) For dissimilar odor discrimination (4O:1M vs. PA), no significant association was detected between sleep amount and learning performance (p = 0.7843). Individual fly performance indices are shown as light-colored dots, and mean values are represented by dark-colored dots. Error bars represent SEM. Statistical significance was examined by the Wilcoxon matched-pairs signed rank test (B–D, F, and G) and linear regression analysis (H and I); ns, not significant; *p < 0.05, **p < 0.01, ***p < 0.001, ****p < 0.0001.

**圖說中譯：** 急性睡眠剝奪損害相似氣味對的辨別學習，不相似者不受影響。(A) 辨別作業的流程示意，分訓練前測驗、嫌惡制約（訓練）、訓練後測驗三段，依時間縱向排列；彩色方塊代表氣味呈現。相似氣味辨別用 OCT 與 MCH 的 4:1 混合（4O:1M，CS⁺）與 1:4 混合（1O:4M，CS⁻）。(B–D) 相似氣味混合的辨別表現。上方：12:12 明暗週期（白＝明、黑＝暗），ZT0 為開燈，箭頭標出作業時點。左：訓練前後代表性的果蠅位置軌跡（橫軸為小室內位置，縱軸為時間）。右：學習量化（表現指數）。(B) 正常睡眠果蠅（*n* ＝ 39，*p* ＝ 0.01）學會辨別相似混合氣味，訓練後表現指數顯著下降。(C) 睡眠剝奪（12 小時）果蠅（*n* ＝ 37，*p* ＝ 0.7342）辨別失敗。(D) 補眠果蠅（12 小時剝奪後補睡 3 小時，*n* ＝ 33，*p* ＝ 0.0026）恢復辨別。(E) 不相似氣味辨別作業的流程，CS⁺ 為 4O:1M、CS⁻ 為單獨的 PA。(F、G) 代表性軌跡與表現量化同上。(F) 正常睡眠（*n* ＝ 42，*p* < 0.0001）與 (G) 剝奪組（*n* ＝ 27，*p* < 0.0001）都學會辨別不相似氣味。(H、I) 睡眠量（ZT12–ZT24 睡著時間的比例）與學習表現（ΔPI）的相關分析，對象為 (B)、(C)、(F)、(G) 的果蠅。實線為線性回歸擬合，虛線為 95% 信賴區間。(H) 相似氣味辨別：睡眠量與學習表現呈顯著的負相關（*p* ＝ 0.0375），回歸線 y ＝ −0.3239x ＋ 0.00029 表示睡得越多、表現指數越負。(I) 不相似氣味辨別：未偵測到顯著關聯（*p* ＝ 0.7843）。個別果蠅的表現指數以淺色點表示，平均值以深色點表示。誤差棒為 SEM。統計以 Wilcoxon 配對符號等級檢定（B–D、F、G）與線性回歸分析（H、I）進行。

**解讀：**

- **圖上印 `n=32`，圖說寫 *n* ＝ 33（D 格）。** 作者公開封包裡該組是 32 隻，與圖上一致。單篇自身不一致，不需裁決。
- **H 格最該看的不是那條線，而是兩團點的位置。** 粉紅（剝奪）點全部擠在橫軸 0 到 0.37 之間，灰（正常睡眠）點散在 0.45 到 0.95 之間——**中間是空的**，因為分組本來就是用 4.8 小時（＝橫軸 0.4）這條門檻切出來的。把兩團合起來作回歸，斜率幾乎只反映兩團的高度差。本庫重算證實了這一點：合併 *p* ＝ 0.0375、*R*² ＝ 0.057，而 NS 組內 *p* ＝ 0.108、SD 組內 *p* ＝ 0.396（3.2 節）。
- **I 格的對照價值比 H 格高。** 不相似那一套裡，兩團點的縱向位置幾乎重合（兩組都在 −0.5 上下），所以回歸線是平的。**這是「同樣的分組方式在這一套作業上沒有造出斜率」的一個旁證**，而不只是「不相似氣味沒有關聯」。**但它不足以反證 H 格的斜率來自分組**：兩格是不同批果蠅（B、C 對 F、G），而且 I 格的剝奪組幾乎全部壓在 asleep ≈ 0–0.05、比 H 格（0–0.37）更集中，兩格的 x 分布並不相同。
- **B 到 G 六格的縱軸都是 −1 到 ＋1 的表現指數，但那是「同一隻果蠅進入兩側抉擇區的次數差」算出來的**，不是傳統 T 迷宮的隻數比例（見 [[c-performance-index]]）。灰線一隻一條，因此圖上看得到個體的前後變化——這是單隻果蠅裝置才有的資訊，而論文只用它做組內檢定，沒有拿它做跨組比較。
- **軌跡圖（每格左側兩欄）是代表性的單隻果蠅，不是平均。** 圖上看不出任何量化資訊，用途是示意作業流程。

### 圖 2：剝奪睡眠降低族群稀疏度、提高相似氣味的相關

![Figure 2：睡眠對蕈狀體族群稀疏度與氣味表徵去相關的調節](../../assets/chen2026-fig2.jpg)

<small>圖片出處：Chen, Huang, Ortega et al. *Current Biology* 36(7):1633–1643.e6 (2026)，Figure 2。© 2026 The Authors，CC BY-NC-ND 4.0；整張原樣重製，未裁切分格、未改色、未加標註。全文見 [PMC13075853](https://pmc.ncbi.nlm.nih.gov/articles/PMC13075853/)。</small>

> **原圖說（Figure 2）：** Sleep regulates population sparseness and decorrelation of olfactory representations in the mushroom body. (A) Top: schematic illustrating in vivo calcium imaging in flies expressing GCaMP6f in all Kenyon cells using two-photon microscopy. Bottom: experimental paradigm showing repeated application of a randomized sequence of odor stimuli to individual flies, with an inter-stimulus interval (ISI) of 30 s. (B) Representative pseudo-colored calcium response maps in Kenyon cells from normal sleep (NS; top row), sleep deprivation (SD; middle row) flies, and sleep recovery (RS; bottom row) evoked by three odors used in Figure 1: 4O:1M, 4M:1O, and PA, overlaid on grayscale baseline fluorescence images. Scale bar, 10 μm. (C) Color-coded matrices displaying average pairwise correlations between Kenyon cell response patterns to multiple odors for NS flies (n = 18), SD flies (n = 13), and rebound sleep flies (RS; n = 12). Magenta dashed boxes indicate the inter-odor correlation of similar odor pairs (4O:1M vs. 4M:1O). Orange dashed boxes indicate the inter-odor correlation of dissimilar odor pairs (4O:1M vs. PA). (D) Quantification of population sparseness averaged across seven olfactory stimuli. SD (n = 13) significantly reduces population sparseness compared with NS (n = 18), while RS (n = 13) restores sparseness to normal levels. (E) Inter-odor correlation between similar odors (4O:1M vs. 4M:1O) is significantly increased in SD flies (n = 13) compared with NS controls (n = 18). RS (n = 13) restores the decorrelation of similar odors. Each data point represents the Fisher z-transformed Pearson correlation for a given odor pair in an individual fly, lines indicate group means, and error bars represent SEM. (F) Inter-odor correlation between dissimilar odors (4O:1M vs. PA) remains unchanged across NS (n = 18), SD (n = 13), and RS (n = 13) groups. Each data point represents the Fisher z-transformed Pearson correlation for a given odor pair in an individual fly, lines indicate group means, and error bars represent SEM. Statistical significance was examined by the Kruskal-Wallis test followed by Dunn's multiple comparisons test (D). For each odor pair, Fisher z-transformed Pearson correlation coefficients were compared across sleep conditions using ordinary one-way ANOVA followed by Tukey's multiple comparisons test (E and F); ns, not significant; *p < 0.05, **p < 0.01, ***p < 0.001.

**圖說中譯：** 睡眠調節蕈狀體中嗅覺表徵的族群稀疏度與去相關。(A) 上：在全 Kenyon 細胞表現 GCaMP6f 的果蠅身上以雙光子顯微鏡做活體鈣造影的示意。下：實驗流程，對個別果蠅重複施予隨機序列的氣味刺激，刺激間隔 30 秒。(B) 正常睡眠（NS，上排）、睡眠剝奪（SD，中排）與補眠（RS，下排）果蠅的 Kenyon 細胞代表性假色鈣反應圖，由圖 1 用過的三種氣味（4O:1M、4M:1O、PA）引發，疊在灰階的基線螢光影像上。比例尺 10 µm。(C) 彩色編碼矩陣，顯示多種氣味之間 Kenyon 細胞反應樣式的平均成對相關：NS（*n* ＝ 18）、SD（*n* ＝ 13）、補眠（RS，*n* ＝ 12）。洋紅虛線框標出相似氣味對（4O:1M vs 4M:1O）的氣味間相關，橘色虛線框標出不相似氣味對（4O:1M vs PA）。(D) 七種嗅覺刺激平均後的族群稀疏度量化。SD（*n* ＝ 13）顯著低於 NS（*n* ＝ 18），RS（*n* ＝ 13）回復到正常水準。(E) 相似氣味之間的相關在 SD（*n* ＝ 13）顯著高於 NS（*n* ＝ 18），RS（*n* ＝ 13）恢復相似氣味的去相關。每個點是一隻果蠅在該氣味對上的 Fisher z 轉換皮爾森相關，橫線為組平均，誤差棒為 SEM。(F) 不相似氣味之間的相關在 NS（*n* ＝ 18）、SD（*n* ＝ 13）、RS（*n* ＝ 13）三組之間維持不變。統計：(D) Kruskal-Wallis 加 Dunn 多重比較；(E、F) 各氣味對的 Fisher z 轉換相關係數以一般單因子 ANOVA 加 Tukey 多重比較跨睡眠狀態比較。

**解讀：**

- **D 格的縱軸只有 0.80 到 1.00，把 0.04 的差距放大成半張圖高。** 以全距 0–1 計，三組的點值約 0.938／0.902／0.945（本庫判讀），差距在絕對尺度上很小。這不是作圖不當——稀疏度指數本來就擠在 1 附近——但引用「族群稀疏度顯著下降」時要連幅度一起引。本頁在 3.3 節把它換算成「有反應的細胞比例約 6.7% → 10.3% → 6.0%」，正是為了讓這個幅度可讀。
- **C 格的 *n* 寫 12，同一張圖的 D、E、F 寫 13。** 單篇自身不一致。
- **C 格有一整列資訊論文完全沒用：與礦物油空白（MO）的相關。** 本庫以色標逐格反查（3.3 節表）發現它在剝奪組也升高（約 0.37 → 0.48），補眠後回落（0.36）。**空白刺激沒有氣味表徵可言，所以這一列的變化指向整體相關性的普遍上升**，而不只是相似氣味之間的重疊。論文只挑了矩陣裡的兩格（兩個虛線框）做統計。
- **C 格的對角線一律是飽和的黃色（相關 ＝ 1），而色標上限只到 0.81（3.3 節的判讀值）。** 也就是對角線超出色標範圍、被截在頂端；判讀非對角線的格子時不受影響，但不要用對角線去校正色標。
- **B 格的三排影像不是同一隻果蠅、也不是同一個切面。** 中排（剝奪）的細胞團看起來比上下兩排大，那是不同製備的差別，不是效應。代表性影像在這張圖裡只能支持「看得出有反應的細胞變多」這種定性印象——**而摘要那句「活躍的 Kenyon 細胞數目增加」在全篇就只有這一格做依據**，沒有任何量化（見 3.3 節）。
- **A 格下方的流程圖列出六種氣味（MCH、OCT、PA、1OCT:4MCH、4OCT:1MCH、AAC），而 C 格的矩陣有七列**——多出來的那一列是 MO（礦物油空白）。正文寫「六種氣味」、D 格圖說寫「七種嗅覺刺激」，兩者因此並不牴觸。**而「那個平均含不含空白」可以由方法節斷定：含。** 方法節寫明礦物油被納為全部嗅覺刺激中的一個空白刺激，且全程 14 次試驗、每種刺激各兩次（14 ÷ 2 ＝ 7）。見限制第 7 條。
- **E 格的 Fisher z 可以換回相關係數：** 組平均約 0.55／1.05／0.60（本庫判讀）換算為 *r* ≈ 0.50／0.78／0.54，與本庫由 C 格色標讀出的 0.48／0.77／0.51 一致。**兩種獨立的判讀方式互相吻合，是本頁 C 格色標量測可信的依據。**
- **F 格的點值（*r* ≈ 0.41／0.49／0.28；與 3.3 表用色標逐格反查得到的 0.39／0.48／0.29 相符，兩種獨立判讀差距都在 ±0.03 之內）顯示，即使是「化學上完全不同」的一對氣味，在 KC 層級的相關也有 0.3 到 0.5。** 換句話說，本篇量到的 KC 編碼並不是教科書式的「幾乎不重疊」。這一點論文沒有評論。

### 圖 3：Kenyon 細胞的內在電性不隨睡眠剝奪改變

![Figure 3：三型 Kenyon 細胞的內在膜性質在正常睡眠與睡眠剝奪之間的比較](../../assets/chen2026-fig3.jpg)

<small>圖片出處：Chen, Huang, Ortega et al. *Current Biology* 36(7):1633–1643.e6 (2026)，Figure 3。© 2026 The Authors，CC BY-NC-ND 4.0；整張原樣重製，未裁切分格、未改色、未加標註。全文見 [PMC13075853](https://pmc.ncbi.nlm.nih.gov/articles/PMC13075853/)。</small>

> **原圖說（Figure 3）：** Sleep deprivation does not alter the intrinsic electrical properties of KCs. (A–G) Intrinsic membrane properties of αβ Kenyon cells (KCs) under normal sleep (NS) and sleep deprivation (SD) conditions. (A) Post hoc immunohistochemistry of a representative biocytin-filled αβ KC. Scale bar, 20 μm. (B) Left: representative voltage traces from αβ KCs in NS (black) and SD (magenta) flies in response to current steps (−1 to 12 pA). Right: current-firing-rate relationships show no significant difference between groups (NS, n = 12; SD, n = 14). (C–G) Quantification of resting membrane potential (RMP; NS, n = 11; SD, n = 12; C), input resistance (Rin; NS, n = 11; SD, n = 12; D), spike threshold (Vthres; NS, n = 11; SD, n = 12; E), membrane time constant (NS, n = 10; SD, n = 12; F), and afterhyperpolarization (AHP) amplitude (NS, n = 11; SD, n = 8; G) reveals no significant differences (p = 0.1119 for AHP). (H–N) Intrinsic membrane properties of α′β′ KCs under NS (n = 7) and SD (n = 13) conditions. (H) Post hoc immunohistochemistry of a representative biocytin-filled α′β′ KC. Scale bar, 20 μm. (I) Left: representative firing responses to current steps in NS and SD flies; right: no significant difference in current-firing-rate curves. (J–N) No significant differences were observed in RMP (NS, n = 7; SD, n = 13; J), Rin (NS, n = 7; SD, n = 13; K), Vthres (NS, n = 7; SD, n = 13; L), membrane time constant (NS, n = 6; SD, n = 13; M), or AHP amplitude (NS, n = 4; SD, n = 7; N). (O–U) Intrinsic membrane properties of γ KCs under NS (n = 25) and SD (n = 13) conditions. (O) Post hoc staining of a representative biocytin-filled γ KC. Scale bar, 20 μm. (P) Left: representative voltage responses to current injections; right: no significant difference in firing rate across conditions. (Q–U) RMP (NS, n = 25; SD, n = 12; Q), Rin (NS, n = 25; SD, n = 13; R), Vthres (NS, n = 23; SD, n = 12; S), membrane time constant (NS, n = 25; SD, n = 13; T), and AHP amplitude (NS, n = 22; SD, n = 12; U) were not significantly different between NS and SD groups. Data are presented as mean ± SEM. Individual data points are shown. Statistical comparisons were performed using the Mann-Whitney test. ns, not significant.

**圖說中譯：** 睡眠剝奪不改變 Kenyon 細胞的內在電性。(A–G) αβ 型 Kenyon 細胞在正常睡眠（NS）與睡眠剝奪（SD）下的內在膜性質。(A) 代表性 biocytin 充填 αβ KC 的事後免疫組織化學影像，比例尺 20 µm。(B) 左：NS（黑）與 SD（洋紅）果蠅的 αβ KC 對電流階躍（−1 到 12 pA）的代表性電壓軌跡。右：電流—放電率關係兩組無顯著差異（NS *n* ＝ 12；SD *n* ＝ 14）。(C–G) 靜止膜電位（C）、輸入電阻（D）、放電門檻（E）、膜時間常數（F）與後超極化幅度（G）的量化，各 *n* 如原文，均無顯著差異（AHP 的 *p* ＝ 0.1119）。(H–N) α′β′ 型 KC 在 NS（*n* ＝ 7）與 SD（*n* ＝ 13）下的內在膜性質，各項均無顯著差異（AHP 幅度 NS *n* ＝ 4、SD *n* ＝ 7）。(O–U) γ 型 KC 在 NS（*n* ＝ 25）與 SD（*n* ＝ 13）下的內在膜性質，各項均無顯著差異。資料為平均 ± SEM，並顯示個別資料點。統計以 Mann-Whitney 檢定進行。ns，不顯著。

**解讀：**

- **這是一張陰性結果的圖，而它的說服力取決於樣本數，不取決於有幾個 ns。** 十八格全部 ns 看起來很硬（圖 3 的 21 格裡有 3 格是影像），但各格的 *n* 從 4 到 25 不等。**最弱的一格是 N（α′β′ 的 AHP，NS *n* ＝ 4）**——四顆細胞幾乎測不出任何中等大小的差別。論文沒有做檢定力分析，也沒有做等價性檢定。
- **唯一被報出 *p* 值的那一格（G，*p* ＝ 0.1119），方向與全篇的機制同向。** αβ 的 AHP 在剝奪組更深（NS 約 −3 mV、SD 約 −5.4 mV，本庫從圖 3G 判讀，縱軸 0 至 −15 mV）。這正是作者在 APL 上找到的那個變化。**也就是說，「KC 完全沒變」這個前提，在它唯一報出數字的那一格上是最接近被推翻的。** 其餘二十格只標 ns、不給 *p*，無法判斷它們離顯著有多遠。
- **逐格看的那些量全部是「內在」性質，也就是把細胞從網路裡孤立出來測的。** 這張圖不排除 KC 收到的**突觸輸入**改變了——事實上整篇的主張正是這個（來自 APL 的抑制變少）。所以這張圖的正確讀法是「變化不在 KC 自己身上」，不是「KC 沒有變化」。
- **三型 KC 的輸入電阻都在 8 到 11 GΩ 的量級**（D、K、R 三格），這個數字在 3.5 節被拿來與 APL 的約 120 MΩ 對比。**兩個數字分屬不同的圖，而論文把它們並列在正文裡**——這是全篇少數幾個跨圖並列的數字之一。
- **A、H、O 三格的 biocytin 充填影像是型別判定的依據。** 方法節寫明記錄時並不知道細胞型別（依解剖位置下針），事後才靠形態確認，而且每側腦只取一顆以免事後判型混淆。**這是一個降低選擇偏誤的設計，而論文沒有強調它。**

### 圖 4：剝奪睡眠增強、補眠減弱 APL 上由 SK 通道媒介的後超極化

![Figure 4：APL 神經元的全細胞記錄與 SK 通道依賴的後超極化](../../assets/chen2026-fig4.jpg)

<small>圖片出處：Chen, Huang, Ortega et al. *Current Biology* 36(7):1633–1643.e6 (2026)，Figure 4。© 2026 The Authors，CC BY-NC-ND 4.0；整張原樣重製，未裁切分格、未改色、未加標註。全文見 [PMC13075853](https://pmc.ncbi.nlm.nih.gov/articles/PMC13075853/)。</small>

> **原圖說（Figure 4）：** Sleep deprivation enhances and recovery sleep reduces SK channel-mediated AHP in APL neurons in the mushroom body. (A) Schematic illustrating the mushroom body circuit network, highlighting the local feedback inhibition between excitatory Kenyon cells and the inhibitory anterior paired lateral (APL) neuron. (B) Representative current-clamp recordings show the discharge pattern of APL neurons (top) in response to current steps (bottom). The recorded APL neuron manifests a non-spiking property but exhibits initial membrane bumps upon strong depolarization (red inset). (C) Representative traces of AHP responses in APL neurons following 1 nA current injection after 12 h of sleep deprivation (SD) compared with normal sleep (NS) and sleep recovery (RS) conditions. (D) Quantification of AHP magnitude shows a significant increase in SD flies (n = 20) compared with those with NS (n = 20) and with rebound sleep (RS; n = 11). (E) Quantification of AHP decay time (30%–70%), significantly prolonged in SD flies (n = 18) compared with NS flies (n = 17) and RS flies (n = 11). (F and G) Representative traces (F) and quantification (G) of AHP amplitude changes (ΔAHP; amplitude difference before and after treatment) induced by NS8593, an SK channel negative modulator. SD flies (n = 7) showed significantly greater ΔAHP compared with NS flies (n = 6), indicating that AHP enhancement by SD was largely SK channel-mediated. (H–J) Effects of APL-specific SK channel knockdown (APL > SK RNAi) on AHP responses following 12-h SD. Representative traces (H), AHP amplitude quantification (I), and AHP decay time quantification (J) in APL-specific SK knockdown flies (APL > SK RNAi, n = 5) compared with RNAi control flies (APL > RNAi Ctrl, n = 6). APL-specific SK knockdown significantly reduced AHP amplitude and decay time following SD. Data are presented as mean ± SEM. Individual data points are shown. Statistical significance was examined by the Kruskal-Wallis test followed by Dunn's multiple comparisons test (D and E) and by the Mann-Whitney test (G, I, and J); ns, not significant; *p < 0.05, **p < 0.01, ***p < 0.001, ****p < 0.0001.

**圖說中譯：** 睡眠剝奪增強、補眠減弱蕈狀體中 APL 神經元上由 SK 通道媒介的後超極化。(A) 蕈狀體迴路示意，標出興奮性 Kenyon 細胞與抑制性 APL 神經元之間的局部回饋抑制。(B) 代表性電流鉗記錄，顯示 APL 神經元（上）對電流階躍（下）的放電型態。被記錄的 APL 不放電，但在強去極化時出現起始的膜「bump」（紅色插圖）。(C) 12 小時睡眠剝奪（SD）與正常睡眠（NS）、補眠（RS）條件下，APL 神經元在 1 nA 電流注入後 AHP 反應的代表性軌跡。(D) AHP 幅度量化：SD（*n* ＝ 20）顯著大於 NS（*n* ＝ 20）與補眠（RS，*n* ＝ 11）。(E) AHP 衰減時間（30%–70%）量化：SD（*n* ＝ 18）顯著長於 NS（*n* ＝ 17）與 RS（*n* ＝ 11）。(F、G) SK 通道負向調節劑 NS8593 引起的 AHP 幅度變化（ΔAHP ＝ 給藥前後的幅度差）的代表性軌跡（F）與量化（G）。SD 果蠅（*n* ＝ 7）的 ΔAHP 顯著大於 NS（*n* ＝ 6），顯示 SD 造成的 AHP 增強大部分由 SK 通道媒介。(H–J) APL 專一 SK 通道敲降（APL > SK RNAi）對 12 小時 SD 後 AHP 反應的影響：代表性軌跡（H）、AHP 幅度量化（I）、AHP 衰減時間量化（J）；敲降組 *n* ＝ 5、RNAi 對照 *n* ＝ 6。APL 專一敲降 SK 顯著降低 SD 後的 AHP 幅度與衰減時間。資料為平均 ± SEM，並顯示個別資料點。統計：(D、E) Kruskal-Wallis 加 Dunn 多重比較；(G、I、J) Mann-Whitney 檢定。

**解讀：**

- **最該看的是 C 格那三條疊起來的軌跡，而不是 D、E 兩張散點圖。** 三條軌跡在電流注入期間（方波的上半）幾乎完全重合——也就是說，APL 對電流的**反應本身**沒有改變；差別全部出現在電流關掉之後那一段往下盪的尾巴。**這正是「APL 的輸入電阻、bump 幅度、bump 門檻都沒變，只有 AHP 變了」這個結論的視覺證據**，而它比任何一張量化圖都直接。
- **D、E 兩格的 RS 組都「越過」了 NS。** AHP 幅度 RS 約 −1.8 mV 比 NS 約 −2.5 mV 淺，衰減時間 RS 約 24 ms 只有 NS 約 62 ms 的四成，兩個比較都標 ns（*n* ＝ 11 對 17–20）。**「ns」只表示沒測出差別**；論文寫成 "restoring ... to levels indistinguishable from normal sleep controls"，把沒測出差別寫成了相同。
- **E 格的縱軸與正文那個 491.1 ms 不是同一個量，而兩者對不上。** 本庫換算：單一指數下 $t_{30\text{–}70}=0.847\tau$，由 E 格剝奪組約 160 ms 回推 *τ* ≈ 190 ms，與正文的 491 ms 差約 2.6 倍（詳見 3.5 節 (b)）。**而 491 ms 正是「與 SK 動力學相符」這句話的依據。**
- **G 格的兩個數字可以和 D 格相除，而論文沒有相除。** NS 的 SK 依賴成分約 3.0 mV ÷ 總 AHP 約 2.5 mV ≈ 1.2；SD 的約 6.9 ÷ 6.1 ≈ 1.1。**也就是 SK 幾乎解釋了全部的 AHP，不只是增加的那一份**（兩格是不同細胞樣本，比值略大於 1 不必另作解釋）。論文的措辭 "largely" 比這保守。
- **H 格的電流注入是 ＋2 nA，C 格是 ＋1 nA。** 所以 I、J 兩格的絕對值不能和 D、E 並排；基因型也不同（RNAi 品系未回交）。論文沒有做這種跨圖比較，引用的人要小心不要自己做。
- **H–J 這一組缺正常睡眠下的敲降對照**，所以它支持的是「敲降降低剝奪後的 AHP」，而不是「敲降消除了剝奪帶來的增加」。
- **A 格的示意圖把 KC 畫成一個 8 欄 × 7 列、共 56 格的陣列，只有 8 顆上色（3 青、5 綠；本庫逐格數）**——那是稀疏編碼的示意，不是量化。粉紅箭頭是 KC → APL，水藍橫槓是 APL → KC。**這張示意圖把 APL 畫成單一一顆細胞接收全體 KC，但本庫 [[e-apl-neuron]] 記錄到 APL 的抑制是分區的**（Amin et al. 2020；庫內 [[s-takemura-2017-alpha-lobe-connectome]] 也看到它在 α 葉是一系列互不相連的分支）。本篇在正文引用了局部抑制這個性質（用來解釋高漏電導），但示意圖畫的是全域抑制。

### 圖 5：APL 專一敲降 SK 救回剝奪後的相似氣味辨別

![Figure 5：在 APL 敲降 SK 通道對睡眠剝奪後辨別學習的救援](../../assets/chen2026-fig5.jpg)

<small>圖片出處：Chen, Huang, Ortega et al. *Current Biology* 36(7):1633–1643.e6 (2026)，Figure 5。© 2026 The Authors，CC BY-NC-ND 4.0；整張原樣重製，未裁切分格、未改色、未加標註。全文見 [PMC13075853](https://pmc.ncbi.nlm.nih.gov/articles/PMC13075853/)。</small>

> **原圖說（Figure 5）：** SK channel knockdown in APL neurons rescues sleep loss-induced deficits in learned discrimination of similar odors. Odor discrimination learning performance for the similar odor pair (4O:1M vs. 1O:4M) was assessed in flies expressing control RNAi (APL > RNAi Ctrl) or SK RNAi (APL > SK RNAi) specifically in APL neurons under conditions of normal sleep and 12 h sleep deprivation. (A) Representative trajectories (left) illustrate fly positions within the chamber (horizontal dimension) over time (vertical dimension). Performance indices (right) pre- and post-training of APL > RNAi Ctrl flies under normal sleep conditions (n = 43, p = 0.0302) indicate successful learning discrimination. (B) Sleep-deprived APL > RNAi Ctrl flies (n = 41, p = 0.8366) failed to discriminate the similar odor mixtures, as indicated by no significant difference in performance index post-training. (C) APL > SK RNAi flies under normal sleep conditions (n = 44, p = 0.0041) exhibited significant learning discrimination of similar odors. (D) Sleep-deprived APL > SK RNAi flies (n = 31, p = 0.0051) retained their ability to discriminate similar odors. Individual fly performance indices are shown as light-colored dots, and mean values are represented by dark-colored dots. Error bars represent SEM. Statistical significance was examined by the Wilcoxon matched-pairs signed rank test; ns, not significant; *p < 0.05, **p < 0.01.

**圖說中譯：** 在 APL 神經元敲降 SK 通道，可救回睡眠喪失造成的相似氣味辨別缺損。以相似氣味對（4O:1M vs 1O:4M）測試在 APL 神經元專一表現對照 RNAi（APL > RNAi Ctrl）或 SK RNAi（APL > SK RNAi）的果蠅，條件為正常睡眠與 12 小時睡眠剝奪。(A) 左為代表性軌跡；右為正常睡眠下 APL > RNAi Ctrl 果蠅訓練前後的表現指數（*n* ＝ 43，*p* ＝ 0.0302），顯示學會辨別。(B) 睡眠剝奪的 APL > RNAi Ctrl 果蠅（*n* ＝ 41，*p* ＝ 0.8366）辨別失敗，訓練後表現指數無顯著差異。(C) 正常睡眠下的 APL > SK RNAi 果蠅（*n* ＝ 44，*p* ＝ 0.0041）顯示顯著的辨別學習。(D) 睡眠剝奪的 APL > SK RNAi 果蠅（*n* ＝ 31，*p* ＝ 0.0051）保有辨別相似氣味的能力。個別果蠅的表現指數以淺色點表示，平均值以深色點表示。誤差棒為 SEM。統計以 Wilcoxon 配對符號等級檢定進行。

**解讀：**

- **這張圖做的全部是組內（Pre 對 Post）的比較，四格之間一次都沒有互比。** 要支持「救援」，需要的是 B 與 D 兩格的 ΔPI 直接比較，而圖上沒有。**本庫以作者公開的資料補做了這個檢定，結果是顯著的（*p* ＝ 0.0347）**——也就是這張圖的結論站得住，只是論文給的證據型式不對（3.8 節）。
- **同一套資料也顯示 B 格與 A 格之間不顯著（*p* ＝ 0.1267）。** 亦即「剝奪造成缺損」這一步在這批果蠅上也沒有通過跨組檢定，與圖 1 的情形一致。
- **C 格是本圖最重要的對照，而它容易被略過：敲降 SK 本身不會讓果蠅學得更好或更差。** 本庫重算 A 與 C 的 ΔPI 幾乎相同（−0.181 對 −0.182，*p* ＝ 0.8484）。**沒有這一格，「救援」就可能只是「這個基因型本來就比較會學」。**
- **四格的 *n* 不等（43／41／44／31），而最小的一格正是結論所在的 D 格。** 這在單隻果蠅的裝置上是常態（前測 PI 超出 ±0.25 的個體會被剔除），但 D 格的 31 隻比 B 格的 41 隻少了四分之一，論文沒有說明剔除率是否在四組之間一致：`？待查`。
- **本圖的基因型與圖 1 不同，且方法節明寫 RNAi 實驗用的品系「未回交到 *w^1118^* 背景」**（其餘品系都回交至少五代）。所以圖 5 的四格之間可以互比，但圖 5 與圖 1 之間不行。

---

## 表

### 表 1：機制鏈的七個環節各有什麼證據（本頁依正文與五張圖重製；論文沒有並列。**七環裡有兩環沒有任何實驗**）

| 機制鏈的環節 | 本篇的證據 | 證據型式 | 強度 |
|---|---|---|---|
| 剝奪睡眠 → 相似氣味辨別變差 | 圖 1B、1C（組內 *p* ＝ 0.01 對 0.7342）；圖 5A、5B | 行為，組內前後比較 | **弱**。跨組檢定在兩套樣本上都不顯著（本庫重算：*p* ＝ 0.1025、0.1267） |
| 剝奪睡眠 → KC 編碼變密、相似氣味相關升高 | 圖 2D、2E（Kruskal-Wallis／ANOVA 加事後檢定） | 鈣造影，跨組比較 | **中等**。有跨組檢定與補眠可逆性；但氣味濃度是行為的十倍、分母只有一個切面的 150–200 顆細胞 |
| 剝奪睡眠 → APL 的 AHP 變大變長 | 圖 4D、4E（跨組，*n* ＝ 11–20） | 電生理，跨組比較 | **強**。有補眠可逆性，且 APL 其他電性不變（圖 S2，本庫未取得） |
| 那段 AHP 由 SK 通道媒介 | 圖 4F、4G（藥理）＋ 圖 4H–4J（RNAi） | 兩路獨立 | **強**。本庫並列顯示 SK 幾乎解釋全部的 AHP |
| APL 的 SK → KC 的稀疏度 | **沒有實驗** | — | **缺**。敲降組從未做過鈣造影 |
| APL 的 AHP → 送給 KC 的抑制量 | **沒有實驗** | — | **缺**。結果節用 "potentially reducing"，摘要與討論卻寫成斷言 |
| APL 的 SK → 行為 | 圖 5C、5D | 行為，組內前後比較 | **中等偏強**。本庫補做的跨組檢定顯著（*p* ＝ 0.0347），且有敲降本身無效的對照 |

### 表 2：本篇與庫內其他睡眠來源在「睡眠怎麼量、怎麼剝奪」上的差別（本頁依各來源頁的方法節重製）

| | 本篇（Chen 2026） | [[s-reyes-2026-vpm3-sleep-arousal]] | [[s-yan-2026-pam-dpm-sleep-ltm]] |
|---|---|---|---|
| 量測裝置 | **ethoscope 影像追蹤**，2 Hz | TriKinetics DAM 紅外線光束 | TriKinetics DAM 紅外線光束 |
| 睡眠判準 | 連續不動 5 分鐘（**寫明**） | 論文未寫閾值 | 論文未寫閾值（見該頁） |
| 剝奪方式 | **閉迴路**：某一隻連續不動 10 s → 該管旋轉 1.5 s | **開迴路**：每分鐘震 6 秒，連續 12 小時 | 不做剝奪 |
| 分組方式 | **事後納入門檻**：夜間睡眠 4.8 h 以上入 NS、以下入 SD | 基因型對照 | 基因型對照 |
| 性別 | 交配過的雌蠅 | 主要為雄蠅 | 單隻雌蠅（記憶實驗為混合性別整群） |
| 容器內容 | 2% 洋菜 ＋ 5% 蔗糖 | 5% 蔗糖 ＋ 1.5% 瓊脂 | 飢餓管 2% 洋菜／正常管加 5% 蔗糖 |

> **最要緊的一欄是「剝奪方式」。** 閉迴路只在果蠅要睡著時打擾牠，開迴路則連清醒的果蠅一起震。**兩種手段造成的非睡眠副作用（機械應激、活動量）差很多，而庫內沒有任何一篇比較過它們**，所以「睡眠剝奪」這四個字在兩篇之間不是同一個處理。

---

## 相關

- 主題：[[t-stereotypy-to-individualization]]（氣味編碼）、[[t-dopamine-to-plasticity]]
- 概念：[[c-sparse-coding]]、[[c-sleep-regulation]]、[[c-performance-index]]、[[c-odor-generalization]]、[[c-whole-cell-patch-clamp]]、[[c-memory-consolidation]]
- 實體：[[e-apl-neuron]]、[[e-kenyon-cell]]、[[e-mushroom-body]]、[[e-mb010b]]、[[e-r13f02]]、[[e-gcamp]]、[[e-split-gal4]]、[[e-ito-shock-grid]]、[[e-w1118]]
- 同一條睡眠線：[[s-reyes-2026-vpm3-sleep-arousal]]、[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-kurata-2026-clock-neuron-octopamine-ltm]]
- 同一條稀疏編碼線：[[s-manoim-2026-voltage-dependent-machr-b]]、[[s-chan-2026-biased-connectivity-categorization]]、[[s-hige-2015-individualized-mbon-tuning]]、[[s-caron-2013-random-convergence]]
- APL 的另一筆功能證據：[[s-charonitakis-2026-dishabituation-circuit]]
- 數字：[[numbers]]
- 綜述：[[syn-contradictions]]、[[syn-changelog]]
- 待開頁面：[[c-pattern-separation]]（樣式分離，**2026-12-11 開頁**：本篇與 [[s-lin-2014-apl-sparse-decorrelation]] 共兩篇，而**後者全文沒有用這個詞**，用的是 decorrelation 與 learned discrimination of similar odors）、`e-sk-channel`（SK 通道，只有本篇）、`e-ns8593`（SK 阻斷劑，只有本篇）、`e-ethoscope`（影像追蹤睡眠量測，只有本篇）、`e-idoc`（單隻果蠅嗅覺制約裝置，與本篇一對一，依但書不另開）、`e-vt43924`（APL 驅動品系，只有本篇）、[[e-sparc]]（隨機稀疏表現系統，**2026-12-08 開頁**：本篇與 [[s-zimmerman-2026-larval-mb-laterality]] 共兩篇）、[[c-population-sparseness]]（族群稀疏度，**2026-12-09 開頁**：本篇、[[s-honegger-2011-sparse-coding-population]] 與 [[s-manoim-2026-voltage-dependent-machr-b]] 共三篇，而**三篇用的算法不同**，該頁把三種算法並列）、[[e-r52h09-gal4]]（**2026-12-08 開頁**：本篇與 [[s-vogt-2014-shared-visual-olfactory-circuits]] 共兩篇）

## 出處

Chen, C.-C., Huang, Y.-C., Ortega, A., Suárez-Grimalt, R., Tedre, E., Baz, E.-S., Wu, Y., Lin, A. C., & Liu, S. (2026). Sleep facilitates pattern separation through SK channel-mediated sparse coding. *Current Biology* 36(7), 1633–1643.e6. <https://doi.org/10.1016/j.cub.2026.02.028>（PMID 41844155；PMC13075853）

原始資料：Chen et al. (2026). Raw data for "Sleep Facilitates Pattern Separation through SK Channel-Mediated Sparse Coding". Zenodo, CC BY 4.0. <https://doi.org/10.5281/zenodo.18644411>

經費：European Research Council StG 758580（S.L.）；Fonds voor Wetenschappelijk Onderzoek（FWO）Research Project G052922N（S.L.）。作者宣告無利益衝突。

本篇為 **CC BY-NC-ND 4.0** 開放取用（© 2026 The Authors，Elsevier Inc. 出版）。該授權**禁止改作**，所以本頁的五張圖一律整張原樣重製，不裁切分格、不改色、不加標註；每張圖下方標明出處與授權。全文請至 <https://pmc.ncbi.nlm.nih.gov/articles/PMC13075853/> 免費閱讀。
