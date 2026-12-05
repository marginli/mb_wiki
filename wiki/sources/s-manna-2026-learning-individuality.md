---
title: "Learning is a fundamental source of individuality"
citation: "*eLife* 15:RP111235 (2026). doi: 10.7554/eLife.111235 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13626652/)"
created: 2026-12-05
updated: 2026-12-06
tags: [source, active, visual-learning]
confidence: high
---
<!-- 本機 PDF：papers/2026-Learning%20is%20a%20fundamental%20source%20of%20individuality.pdf -->

# Learning is a fundamental source of individuality

**學習是個體差異的一個根本來源**

| 項目 | 內容 |
|---|---|
| **出處** | *eLife* 15:RP111235 (2026). doi: 10.7554/eLife.111235 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13626652/) |
| 日期 | 預印本上線 2026-03-04・送審 2026-03-17・審查後預印本 v1 2026-06-03・v2 2026-08-13・**定稿版（Version of Record）2026-09-30**。PMID 42814489 |
| 通訊作者 | Ana Marija Jakšić（amjaksic@gmail.com）。PDF 只有英文名 |
| 作者 | 共 6 人：Riddha Manna、Johanni Brea、Gonçalo N Vasconcelos Braga、Alireza Modirshanechi、Ivan Tomić、Ana Marija Jakšić。**PDF 沒有標示共同第一作者**（作者貢獻欄逐項列出各人做了什麼）。實驗由單一實驗者執行：單日實驗由 RM、多日實驗由 GVB、多日實驗的第三組由 AMJ 架設 |
| 機構 | 洛桑聯邦理工學院（EPFL）三個單位：生命科學院腦心智研究所、電腦與通訊科學院、工程學院 Discovery Learning Laboratories |
| 資料庫 | 全部程式與原始資料：https://github.com/jaksiclab/GeneticsOfLearningIndividuality （論文註明已存檔於 Software Heritage，引為 jaksiclab, 2026）。果蠅品系來自 Bloomington（DGRP 面板、*dnc*¹ BDSC:6020、*norpA*^EE5^ BDSC:5685） |
| 補充資料 | Supplementary file 1–13（各實驗的果蠅隻數表、環境條件、ANOVA 表、複製間相關、行為的理論值域、模型參數）、MDAR checklist，另有 Figure 1–4 的 figure supplement 共 **16 張**（圖 1 兩張、圖 2 八張、圖 3 三張、圖 4 三張；2026-12-06 依 `text.txt` 的四份清單逐張重數，此前本欄寫 14 張而括號內四個數字相加就是 16）。**本機 PDF 25 頁只含正文、四張主圖與方法，上述補充檔與 16 張 figure supplement 全部未取得**；凡只在那裡的數值本頁一律標 `？待查` |
| 編輯／審查 | *eLife* 具名審查制：審查編輯 **Marta Zlatic**（MRC 分子生物學實驗室），審查人兩位（Reviewer #1、#2，公開評論有 DOI 但未具名）。PDF 第 1 頁印有 eLife Assessment，稱本研究為 "fundamental"、證據 "compelling and rigorous" |
| 經費 | EPFL 生命科學院 ELISIR 獎學金（Jakšić）。論文聲明出資者未參與研究設計、資料收集與詮釋、投稿決定 |

> 與本庫有關的人：**審查編輯 Marta Zlatic 是本庫 [[s-eschbach-2021-learned-innate-valence-integration]] 的通訊作者之一**，也是 [[s-toshima-2026-individual-dan-multifunction]] 致謝中提供品系的人。本篇作者群與本庫既有來源沒有重疊，六位作者都不是果蠅神經迴路領域的既有面孔（三位來自電腦與通訊科學院、一位來自工程學院的教學實驗室）。
>
> **本篇為 CC BY 開放取用**（PDF 第 1 頁：「This article is distributed under the terms of the Creative Commons Attribution License, which permits unrestricted use and redistribution provided that the original author and source are credited」，© Manna et al.）。圖片與 PDF 可自由使用與散布，本頁仍逐圖標明出處與授權；依本庫政策，全文 PDF 不進 repo，只給免費全文連結。

---

## 為什麼重要

**本庫有一篇來源主張「同一顆可指認的神經元在不同果蠅身上反應不同，而且這個差異需要一個學習基因」，卻沒有做過任何學習實驗；本篇是那個主張在行為層次的對照實驗。** [[s-hige-2015-individualized-mbon-tuning]] 量到 MBON-α2sc——蕈狀體的一型**輸出神經元**（mushroom body output neuron, MBON：把蕈狀體算出來的「這個氣味代表好事還是壞事」送往下游、驅動趨近或躲避的那一類細胞）——對一組氣味的反應強弱排序，在五隻果蠅之間幾乎互不相干，而同一隻果蠅左右兩側的同一顆細胞幾乎相同；在 *rutabaga* 突變果蠅裡這種個體差異大幅消失（[[e-rutabaga]] 與下面的 [[e-dunce]] 是同一條 cAMP 路徑上的兩個古典學習突變，*rut* 壞掉的是製造 cAMP 的腺苷酸環化酶，*dnc* 壞掉的是分解它的磷酸二酯酶）。那一篇據此推論差異來自每隻果蠅各自的經歷，但它**沒有訓練過任何一隻果蠅**，所以「經歷」在那一篇裡是推論而非結果（已記在該頁問題第 4 條）。本篇把這個推論搬到行為上做了實驗：讓基因完全相同、同時出生、同時受測的果蠅去學一件事，看牠們的行為分布會不會因此變得更分歧。答案是會。

**它測的是「個體差異有多大」，不是「學得多好」，而這兩件事在本庫其餘來源裡被混為一談。** 本庫其餘三十餘篇行為論文的讀數都是一群果蠅的平均（表現指數、學習指數，見 [[c-performance-index]]，該頁的用法表連本篇共 32 列），個體之間的散布只當成誤差棒。本篇反過來：平均值的變化只佔一小節，主體是**分布的形狀**怎麼隨著每一個決定而改變。作者為此另造了一個量——「殘餘個體性」（residual individuality, H~resid~）：把每一組果蠅的行為分布依自己的值域縮放到同一個範圍，再算它的**熵**（entropy，一個描述「這個分布攤得多平」的數字：全部擠在一處最低，攤得愈平愈高），於是平均值與變異數的差別被扣掉，剩下形狀。**本庫沒有第二篇用過這個量**，所以它目前不可與庫內任何分數互換。

**但要先說清楚它完全沒有碰的東西：腦。** 本篇沒有任何神經記錄、成像、連結體（connectome，用電子顯微鏡把每顆神經元與每個突觸逐一描出來的全腦接線圖）或迴路操作，用到的遺傳工具只有兩個古典突變株——*dnc*¹（[[e-dunce]]，**學習記憶缺陷**——壞掉的酵素是 cAMP 磷酸二酯酶，也就是負責分解細胞內訊號分子 cAMP 的那個）與 *norpA*^EE5^（視覺傳導缺損，看不見），而且兩者都只當成對照：牠們是**已知學不會的品系**（一個學習缺陷、一個感覺缺陷），用來證明這套作業測得出「學不會」——按慣例這叫陰性對照。所以它與蕈狀體的唯一接點是 *dunce*：**本庫第一次看到 *dunce* 在一個視覺的、操作型的作業上也失效**。至於這條 cAMP 路徑在哪一塊腦被用到，本篇一個字都沒說。

---

## 論文摘要（原文與中譯）

> Learning and memory are essential components of our individuality. While it is established that behaviour can vary across genetically identical individuals, it remains unknown how much of this variation stems from momentary experience during learning compared to genetics and its past interactions with the environment. To address this, we measured behaviour in thousands of flies from 90 genetic backgrounds while they performed tasks in conditions that either did or did not require learning. Flies that were genetically identical, raised under the same conditions, and tested simultaneously in the same environment persistently modified the extent of expressed individuality when they could learn. This learning-induced residual expression of individuality and its dynamics were subdued or absent in innate, learning-independent behaviours. We could quantify and then recreate this phenomenon in computer simulations. The emergence of in silico behaviour individuality was most consistent with the individuality of real flies once we enabled reinforced learning in simulated agents. Moreover, we showed that minor differences in initial conditions of the experiment can exacerbate the expression of individuality within a genotype in a learning-dependent manner. Our results establish that besides the classical genotype × environment (G × E) interactions shared between individuals in the past, learning from individual momentary experience further extends the expression of individuality.

**中譯**（本節為忠實翻譯，非自撰內容）：學習與記憶是我們個體性的必要成分。雖然「行為會在基因完全相同的個體之間有所不同」已經確立，但這種差異有多少來自學習當下的瞬時經驗、相對於有多少來自遺傳及其過去與環境的交互作用，仍然未知。為了處理這個問題，我們量測了來自 90 個遺傳背景的數千隻果蠅在「需要學習」與「不需要學習」兩種條件下執行作業時的行為。基因完全相同、在相同條件下養大、並在相同環境中同時受測的果蠅，在牠們可以學習的時候，**持續地改變了所表現出來的個體性的程度**。這種由學習所誘發的殘餘個體性表現及其動態，在先天的、與學習無關的行為中被壓抑或根本不存在。我們能夠量化這個現象，並接著在電腦模擬中重現它。模擬出來的行為個體性，要在我們讓模擬個體能夠進行增強式學習之後，才最符合真實果蠅的個體性。此外，我們顯示實驗初始條件上的微小差異，能以一種依賴學習的方式加劇一個基因型之內的個體性表現。我們的結果確立了：除了個體之間在過去所共享的古典基因型 × 環境（G × E）交互作用之外，從個體瞬時經驗中學習，進一步擴大了個體性的表現。

---

## 科普文

**想像一間工廠，要做出一百個一模一樣的機器人。** 材料同一批、圖紙同一張、生產線同一條、出廠那天的氣溫也一樣。照理說它們應該一模一樣。可是實際上不會：螺絲鎖的力道每次差一點點，塗料乾的速度每次差一點點，於是一百個機器人多少還是有些微的不同。生物學家早就知道這件事，而且給了它一個名字——**發育隨機性**（developmental stochasticity）。基因一樣、環境一樣的果蠅，走路的速度、左彎右彎的偏好、喜歡藍色還是綠色，彼此都不相同，而且這些差異可以量出來、相當穩定。

本篇要問的是下一個問題：**機器人出廠之後開始工作、開始學東西，它們會變得更像，還是更不像？** 這個問題聽起來簡單，難在它沒辦法用一般的方法做。要比較「學習造成的差異」和「出廠時就有的差異」，你必須讓所有個體的過去完全相同——同一批基因、同一個瓶子、同一個溫度、同一天出生——而且**學習的那二十分鐘也必須是同時發生的**，不然房間裡的氣壓變化、外面的震動、實驗者走動時的影子，就會變成另一個差異的來源，你分不出哪些是學習造成的。

**作者造了一台機器來處理這件事。** 一塊 25 吋的電腦螢幕平放著，上面壓著八片透明玻璃板，每片玻璃上刻著八個小方格，每格裡黏著一個 3D 列印的 Y 字形迷宮——總共 64 個迷宮，每個迷宮裡關一隻果蠅。迷宮的「地板」就是下面的螢幕，所以每一條岔路要亮什麼顏色，電腦說了算；而玻璃上鍍的那層**氧化銦錫**（indium tin oxide, ITO）既導電又透光——它不是金屬，是一種透明的導電氧化物（觸控螢幕用的就是它）——所以電腦也可以在同一塊地板上通電電牠一下，而不擋住底下的光。頭頂一台紅外線攝影機每秒拍六張，電腦即時算出每隻果蠅在哪一條岔路上。**於是 64 隻果蠅同時、各自、獨立地在玩同一個遊戲，而牠們經歷的房間是同一個房間。**

**遊戲規則是這樣的：三條岔路，兩條藍的、一條綠的。** 果蠅走進綠色那一條，腳下就通電；牠走回藍色的，電就停。從藍走到藍，永遠不電。這是**操作型制約**（operant conditioning，見 [[c-operant-conditioning]]）——和本庫大多數論文用的古典制約不同，電不電不是照時間表給的，是果蠅**自己的動作**決定的。牠做了選擇，才有後果；後果又改變牠下一個選擇。這就是本篇最關鍵的設計：**經驗和行為綁成一個迴圈，而這個迴圈只屬於這一隻果蠅**。計分的方式很直接：量牠有百分之幾的時間待在會電人的那條岔路上，數字愈小表示愈成功。

**第一輪先確認這台機器量得到東西。** 作者拿三種果蠅各 64 隻：一種正常的野生型，一種學習記憶有缺陷的突變株 *dunce*（**cAMP** 是細胞內用來傳遞訊號的一種小分子；*dunce* 壞掉的是負責把它分解掉的酵素，所以訊號關不掉。這是果蠅學習研究裡最老的突變之一，見 [[e-dunce]]），還有一種看不見的突變株 *norpA*。結果是：正常果蠅被電的那一組整場只有 10.5% 的時間待在綠色岔路，而同一品系**沒被電的那一組**是 32.5%；兩種突變株的被電組與對照組幾乎一樣（*dunce* 27.8% 對 30.8%、*norpA* 25.4% 對 25.0%）。**這是兩組果蠅互比，不是同一隻果蠅的前後比較**——整場二十分鐘只給出一個分數。**機器成立。**

**第二輪才是正題：88 種基因背景不同的野生型果蠅，每種 64 隻，總共五千多隻。** 每一種果蠅的 64 隻裡，一半被電（制約組），一半完全不被電、只是在同一座迷宮裡自由走動（對照組）。對照組看得到一樣的顏色、聞得到一樣的空氣、在同一個時刻被放進同一台機器，唯一的差別是**牠沒有東西要學**。整場實驗累計了將近五十萬次的「選擇」。

**結果的第一層很平淡：制約組平均待在綠色岔路的時間是 23.3%，對照組是 29.9%。** 學是學到了，但幅度比第一輪那個野生型品系小得多。**原因之一是：第一輪用來驗證機器的那個品系（DGRP-362）也在第二輪的 88 個品系裡，而且它是 88 個裡面學得最好的那一個**——驗證本來就會挑反應最清楚的品系，但引用「從三成壓到一成」這個數字時要記得它是極端值。真正的發現在第二層。

**第二層是：被電過的那一半，牠們的行為分布「形狀」變了。** 對照組那一半，每一種基因型的 32 隻果蠅畫出來的分布都接近一個鐘形曲線——這正是發育隨機性應該造成的樣子，大家圍著一個中心散開。制約組卻常常不是鐘形：有的變成雙峰，有的歪一邊，有的攤平。**而且形狀的改變程度本身還跟著基因型走**：同樣是學習，有的品系學完之後分布變得很怪，有的幾乎不變。

這裡作者碰到一個技術問題：**鐘形曲線的「散開程度」可以用變異數來描述，不是鐘形的就不行了。** 兩個分布可以有一模一樣的平均值和一模一樣的變異數，形狀卻完全不同。於是他們造了「殘餘個體性」這個量：把每一組的分布**依它自己的最高值與最低值縮放到同一個寬度**，再算這個縮放後分布的熵（熵是「這個分布有多平均地攤開」的一個數字）。縮放這個動作把平均值和寬度的差別洗掉了，剩下的就是**純粹的形狀**。他們接著用這個量比較三件事：同一基因型的制約組 vs 對照組（學習造成的分歧）、不同基因型之間（遺傳造成的分歧）、同一基因型的兩個養蠅瓶之間（實驗操作造成的分歧）。**第三項是最重要的對照**——如果兩個養蠅瓶之間的形狀差異在制約組比對照組大，那整件事就可能只是實驗操作的雜訊。結果不是：兩個瓶子之間沒有差別（p = 0.206）。學習那一項與遺傳那一項則都有差別。

**第三層是這篇最漂亮的部分：差異可以追溯到第一個決定。** 實驗開始的那一瞬間，果蠅正好站在哪一條岔路上，純粹是碰運氣。如果牠剛好站在綠色那一條，開關一按，牠第一秒就被電；如果牠站在藍色那一條，牠要等到自己走錯一次才會第一次被電。**從第二次選擇開始，兩隻果蠅面對的規則一模一樣，差別只有那一瞬間。** 作者把每隻果蠅前 50 個決定排成一列對齊，去看「一開始站在綠色」和「一開始站在藍色」這兩群的行為分布差多少。對照組裡，這個差距一路往下掉，大約四十個決定之後就幾乎看不見了——沒有東西要學，起點是哪裡無所謂。制約組裡，這個差距**到第五十個決定都還在上下震盪，而且在原本就偏好綠色（也就是偏好會被電的那個顏色）、後來又學得特別好的那一群身上被放得最大**。那群果蠅在決定序列上還留下一個可以看見的痕跡：牠們一開始會藍、綠、藍、綠反覆橫跳，像是天生的偏好和剛學到的教訓在打架。**一個隨機的起點，透過「選擇改變經驗、經驗又改變下一個選擇」這個迴圈，被放大成一個持久的個體差異。** 作者把它叫做蝴蝶效應。

**第四層用電腦把它重做了一遍。** 他們寫了一個會在虛擬 Y 迷宮裡走路的程式：它決定在一條岔路待多久、決定下次左轉還是右轉，而這兩個決定都可以被「有沒有被電」改變。接著他們做了四個版本：三個各拿掉一樣東西——拿掉個體差異（同一基因型的所有虛擬果蠅參數完全相同）、拿掉基因型的差別、拿掉學習（被電了會立刻跑快一點，但不會留下任何長期的改變）——第四個什麼都不拿掉，當成完整版。**拿掉個體差異那一版壞得最嚴重，拿掉學習那一版壞得最輕。** 但關鍵的不是誰壞得多，而是：**真實果蠅那種「被電過的一半分布變得不像鐘形」的現象，只有在虛擬果蠅會學習的版本裡才重現得出來**——即使在不會學習的版本裡，被電也照樣會讓牠跑得更快。

**最後一段留給最容易被誤讀的地方。** 本篇的結論**不是**「基因不重要」。恰恰相反：沒有基因差異的模型根本模擬不出真實的行為多樣性。它說的是另一件事——作者拿一個神經網路去猜「這隻果蠅是哪一個品系」，只猜對 3.4%（亂猜是 1.1%）。**基因決定了一隻果蠅「可能長成什麼樣子」的範圍，但不決定牠最後落在這個範圍的哪一點；那一點是牠自己的經歷決定的。** 這兩句話並不衝突，而本篇的貢獻就是把第二句從一個說法變成一個量得出來的數字。

---

## 專業文

### 一、概述

**主要問題。** 在基因完全相同、過去完全共享、而且**行為當下也同時發生**的個體之間，學習本身會不會成為一個額外的、不可共享的個體差異來源？更精確地說：若把平均值與變異數都扣掉，個體行為分布的**形狀**會不會因為學習而系統性地改變？

**重要性。** 個體差異的研究傳統上把變異拆成基因、環境、以及兩者的交互作用（G × E），而 G × E 一向被當成**過去**的事——發育期間的隨機擾動、幼年的環境經歷。本篇指出學習是一種特殊的 G × E：它發生在行為當下，而且**原則上不可能在個體之間共享**，因為一隻果蠅走進綠色岔路所經歷的那一秒，不可能同時是另一隻果蠅的那一秒。這使它在方法上無法用「對個體平均」或「對時間平均」來處理（作者稱之為非遍歷性，non-ergodic）。過去的個體差異研究因此幾乎都選擇對瞬時經驗不敏感的自發行為（走路偏好、左右手性），而少數處理學習行為的研究，沒有一篇同時控制住基因與個體環境。

**發表當時的領域現狀。** 本篇把自己放在三條線的交會處。第一條是果蠅的行為個體差異：Ayroles et al. 2015（*PNAS* 112:6706）指出行為的「怪癖」本身受基因控制，Buchanan et al. 2015（*PNAS* 112:6700）找到控制左右手性的神經元，Linneweber et al. 2020 把個體差異追到視覺系統的發育噪音。第二條是學習能力的個體差異：Arican et al. 2019 在蟑螂、Chittka et al. 2003 與 Giurfa et al. 2001 在蜜蜂都報告過個體之間學習能力不同，但這些研究把學習能力當成一個靜態的性狀來測。**本篇的引言把「個體之間不同」與「基因型之間不同」分成兩串引用**：Williams-Simon et al. 2019 與 Nepoux et al. 2015 被放在**基因型之間**那一串（本頁 2026-12-06 更正，原先誤記為個體之間）。第三條是果蠅的學習突變株傳統：Dudai et al. 1976 篩出 *dunce*，Harris & Stark 1977 的 *norpA*，兩者在本篇都只當作**陰性對照**使用（原文 "known learning- and sensory-deficient flies"，兩株都預期學不會，圖 1F 標的也都是 N.S.）。**本篇的新意不在發現「個體不同」，而在把「學習的過程本身製造差異」與「差異早就在那裡、只是被學習顯現出來」兩種解釋分開。**

### 二、方法

```mermaid
flowchart TD
    A["果蠅：88 個 DGRP 野生型品系<br/>＋ dnc¹（BDSC:6020）＋ norpA^EE5（BDSC:5685）<br/>26 °C ±0.5、50% RH ±5、12:12 明暗"] --> B
    B["跨兩代嚴格控制：F0 於 21 °C → F1（9 ♀ ＋ 5 ♂ 產卵 3 天）<br/>→ F2 每品系 2 個複製瓶、各 32 隻<br/>（16 ♂ ＋ 16 ♀，再均分制約／對照）<br/>羽化當天收集分瓶（各約 40 ♂／40 ♀），3 天後受測、5 日齡<br/>每品系原設 3 瓶，第 3 瓶是備援；瓶況不佳即整批重做"] --> C
    C["64 座 Y 迷宮平台<br/>臂長 10 mm、寬 2 mm、夾角 120°<br/>末端迴轉區 ⌀4 mm、腔高 1.2 mm（0.8 mm 處有階）<br/>天花板：PTFE 噴塗玻璃片（25×75 mm，蓋兩座）"] --> D
    D["地板＝LCD 螢幕（LG 25BL56WY，25 吋，1920×1200）<br/>＋ ITO 鍍膜玻璃電擊格柵（見 e-ito-shock-grid）<br/>紅外線 940 nm 照明（12×8 LED 陣列）<br/>攝影 6 fps，灰階，紅外長通濾鏡"] --> E
    E["閉迴路：ArUco 標記定位各迷宮 → 背景相減定位果蠅<br/>→ Arduino Mega 2560 ＋ 8 個移位暫存器（74HC595）控制 64 個繼電器"] --> F
    F["協定：全場紅光 2 s（同時通電，喚醒）<br/>→ 3 min 偏好期（不給電）<br/>→ 20 min 操作型制約"] --> G
    G["主實驗：place learning green（綠色永遠配同一個位置）<br/>N = 5,632（88 品系 × 64 隻）<br/>累計 N = 497,450 次決定"] --> H
    H["過濾：3/4 時間待在電擊臂、或從未進入電擊臂者剔除<br/>→ 制約 N = 2,611、對照 N = 2,628"] --> I
    I["分析：線性混合模型回歸掉干擾因子<br/>→ 熵 H、Hellinger 距離、殘餘個體性 H_resid（10 格直方圖的 Shannon 熵）<br/>→ ΔH_resid 以 KL 散度計算"] --> J
    J["模型：對數常態逃離時長 ＋ Bernoulli 左右轉<br/>＋ 增強式學習更新規則<br/>四個模型以 BIC 比較，10⁴ 次取樣"]
```

**作業與增強訊號。** 主實驗是「綠色場地學習」（place learning green）：Y 迷宮三臂中一臂為綠色、兩臂為藍色，綠臂固定在同一個位置，電擊與綠臂綁定。果蠅**整隻身體進入**綠臂才通電，**整隻身體進入**藍臂才斷電，在中央交會處不通電；藍→藍永不通電。作者點明這等於正懲罰（做錯加上厭惡刺激）與負增強（做對移除厭惡刺激）的組合。另有「藍色場地學習」與兩種「顏色學習」（電擊綁定顏色而顏色每次決定後換位，使顏色與空間位置解耦）作為驗證範式。**綠臂的方位不是 64 座迷宮都一樣**：電擊臂依順時針、逐欄分配到不同的臂位，單一場地內整場固定（方法節 `Operant conditioning`）。這是為了不讓「哪個方位」與「會被電」綁在一起；線性混合模型另把電擊臂位置與迷宮在平台上的位置當成干擾因子回歸掉。

**電擊參數。** 恆定 **30 V 直流**，電流限制在 64 座場地合計 500 mA，**平均每隻 7.8 mA**。論文說這個電流是最佳化實驗訂出來的：目標是讓數個隨機選出的野生型品系都有可重複的電擊迴避，同時讓最常被電到的 *dnc*¹（因為學不會）不致受傷。

**電擊格柵的規格（只在方法節）。** ITO 鍍膜玻璃板 150 × 100 × 1 mm，鍍層 400 nm、面電阻 4–6 Ω/sq，雷射蝕刻成 8 個互相絕緣的 30 × 30 mm 電擊墊；每墊為交指狀，接地側與通電側各 **15 根 1 mm 寬的指狀電極**，指間距 **20 µm**。另在對應各臂末端圓形區的位置雷射切出 ⌀0.8 mm 的孔，實驗結束時由此送 CO₂ 麻醉取蠅。

**養殖與時辰。** 玉米粉洋菜培養基（配方在方法節逐項列出）。**養蠅的品管協定值得單獨記一筆，因為全篇最關鍵的陰性對照就建立在「兩個複製瓶的環境相同」上**：每品系一開始設三瓶，只用兩瓶，第三瓶是備援；任何一瓶出現食物乾掉、生物膜、幼蟲或蛹太少、過度擁擠，整瓶丟棄並**從頭重做養殖流程**（除非有備援瓶可頂替），而且這個判斷一律由同一位實驗者做。所有果蠅在非午睡時段受測（ZT 0–1 佔 20%、ZT 1–2 佔 30%、ZT 2–3 佔 30%、ZT 3–4 佔 15%），約 4% 因技術問題延後（ZT 4–5 佔 3%、ZT 5–6 與 ZT 6–7 各 1%）；ANOVA 檢定時辰與處理的交互作用 p = 0.531。

**行為量的定義（方法節「Definitions of behaviours and other behaviour-based measures」一節共定義九個量；以下只列與本頁有關的五個，另四個是速度、相對速度、顏色偏好、正確決定百分比）。**

- **作業表現 T~shocked~**：果蠅待在制約臂的時間佔整場 20 分鐘的比例。**不論有沒有通電都用同一個算法**，所以對照組的 T~shocked~ 量的是天生的顏色／位置偏好。
- **手性（handedness）**：|左轉總數 − 右轉總數| ÷ 總轉彎數。
- **發育噪音（developmental noise）**：制約開始前 3 分鐘內的手性絕對值。
- **電擊反應（shock response）**：制約**開始前** 3 分鐘的平均速度，與**制約期最初 1/4（5 分鐘）**平均速度之差的絕對值（原文 "the first quarter (5 min) of the conditioning experiment"——後面那一段在制約期之內，不是之前）。作者刻意不用軛控（yoked）設計，以保留「同一個體內部」的量測。
- **學習分數（learning score, LS）**：把 20 分鐘切成 10 個 2 分鐘區段，取兩個 Spearman 等級相關的平均再取負號——(1) 區段序號與該區段待在電擊臂的相對時間、(2) 區段序號與該區段進入電擊臂的相對次數。

**過濾規則。** 兩種果蠅被剔除：整場 3/4 的時間待在電擊臂者，以及從未進入電擊臂／電擊顏色者（制約組與對照組同一規則）。作者說這類異常行為來自架設時的意外傷害（把果蠅放到迷宮邊界外、被玻璃片夾到），並寫「過濾佔全部受測野生型果蠅的 **3.78%**」。

**殘餘個體性的算法。** 每一組的行為分布先**依該分布自己的值域**切成 **10 格**直方圖，算出各格機率後取 Shannon 熵，即 H~resid~。兩組之間的形狀分歧 ΔH~resid~ 以 Kullback–Leibler 散度計算；因為 KL 不對稱，學習分歧取「制約相對於對照」的方向，遺傳分歧則兩個方向都算，實驗分歧則把配對隨機化並在不同處理之間保持一致。作者另用 Hellinger 距離與 Jensen–Shannon 散度做過對照，但說明那些量仍受變異數與中央趨勢影響，因此不用來量殘餘個體性。

**行為模型。** 每隻果蠅被表示成一串狀態：所在臂 x~i~ ∈ {1,2,3}、臂色 c~i~ ∈ {綠, 藍}、有無電擊 s~i~、離臂時長 Δt~i~、轉向 y~i~ ∈ {左, 右}。離臂時長服從對數常態分布（平均隨時間變、標準差固定），轉向服從 Bernoulli 分布。兩者都可被一條增強式學習規則更新：轉向權重的更新量為 (η~g~·I(下一臂為綠) + η~s~/(1+φ~w~n~i~)·I(下一臂通電)) × (I(y~i~ = 右) − ρ~i~)，其中 n~i~ 是「至今被電過幾次」的計數器。四個模型的差別見下表。

**統計與軟體。** R 4.0.2；`cor.test`、雙尾 `t.test`、`permuco::lmperm`（重抽樣檢定）、`coin::independence_test`、`lmerTest::lmer` 與 `anova`、`lsmeans::pairs` 與 `emmeans`（`pbkrtest.limit = 1e8`）；多重比較用 Bonferroni 校正；密度分布用 `density()` 預設參數的核密度估計。基因型預測用一層 32 個 LSTM 單元（relu 活化）的循環網路，四折交叉驗證。

### 三、結果

#### 3.1 平台的規模與驗證

驗證實驗用三個基因型，跑過「綠色場地學習」「藍色場地學習」「綠色顏色學習」「藍色顏色學習」四種範式。**這裡的隻數有一個對不上的地方：** 原文寫 "measured N=192, n=64 individuals per genotype and per paradigm"，而 3 個基因型 × 64 隻 × 4 個範式應該是 768 隻，不是 192。**※ 推論：N = 192 指的是每一個範式的隻數**（3 × 64），不是四個範式的合計；但論文沒有這樣寫明，確切隻數只在未取得的 Supplementary files 2–4，所以本頁標 `？待查`。引用時不要把「192」當成整個驗證實驗的果蠅總數。另有另有一組多日實驗（DGRP-362 與 *dnc*¹，每型 12 個複製瓶、收 256 隻，共 N = 512 隻，實際成功測得 **N = 507**；其中一組因實驗者誤把果蠅身分弄混而只有 59 隻）。多日實驗的協定是每天 5 分鐘無電擊 → 20 分鐘制約 → 5 分鐘無電擊，連測 2 天、休 1 天、再測 2 天，果蠅在測試之間住在 3D 列印的 64 孔單隻居住板裡以保留身分。**兩件事要連著記：多日實驗全部在制約處理下進行**（原文 "All tests were done under conditioned treatment"），**所以它沒有對照組**，只能回答「同一隻果蠅在不同日、不同範式之間表現是否一致」，不能回答「這些改變是不是學習造成的」；而 12 個複製瓶的說法有一個例外——*dnc*¹ 在最後兩個實驗各只有 2 瓶（原設每個實驗類型 3 瓶，有兩瓶因發育不良丟棄）。

綠色場地學習的驗證結果（圖 1F）：

| 基因型 | 制約組 T~shocked~ | 對照組 T~shocked~ | 差值（對照 − 制約）※ 本庫計算 | 檢定 | 隻數 |
|---|---:|---:|---:|---|---|
| 野生型 DGRP-362 | **10.5%** | **32.5%** | **22.0 個百分點** | Student's t，p = 2.52e–10 | 每基因型 N = 64（圖 1F 圖說），即每處理約 32 隻，**過濾前** |
| 記憶缺陷 *dnc*¹ | 27.8% | 30.8% | 3.0 個百分點 | p = 0.20（N.S.） | 同上 |
| 失明 *norpA*^EE5^ | 25.4% | 25.0% | −0.4 個百分點 | p = 0.90（N.S.） | 同上 |

> 三個基準列由「Experimental validation of the Y-maze conditioning assay」一節逐項讀出（`text.txt` 第 1628–1635 行）；差值欄是本庫相減得到，論文沒有並列。偶然期望值為 T~shocked~ = 1/3 ≈ 33.3%（圖 1F 虛線）。

**作者自己對 *norpA*^EE5^ 留了一條但書，本頁原先漏收：** 原文在解釋這三列時寫 "Alternatively, **the norpA^EE5^ mutation may also induce learning impairment beyond perceptual deficiency**"（引 Melnattur et al. 2014）。也就是說，*norpA*^EE5^ 學不會這件事不一定只是「看不見」，牠可能本身就有超出感覺層次的學習缺陷。**這會削弱圖 4 解讀 A 段那句「失明的 *norpA*^EE5^ 出現在不需要學習的那一群，是一個合理的內部一致性檢核」**——若牠本來就學不會，那個位置就不再是獨立的檢核。

**這張表有一件事論文沒有說：對照組的兩個突變株都明顯低於偶然期望值。** *norpA*^EE5^ 的對照組是 25.0%——牠看不見顏色，照理應該落在 1/3 附近。**※ 推論：** 最可能的解釋是中央交會處的時間不計入任何一臂（方法節把 T~shocked~ 定義為「待在制約臂的時間佔整場的比例」，三臂的比例因此加總小於 1），於是三臂的期望值都低於 1/3，圖 1F 那條 1/3 的虛線並不是正確的虛無基準。論文沒有說明交會處的時間如何處理，也沒有對任何一組做「是否偏離偶然期望值」的檢定，所以本頁不能斷定。**而且這個推論最多只能解釋一部分：** 同一張表裡野生型的對照組是 32.5%，幾乎就落在 1/3 上；若交會處佔掉可觀的時間，野生型對照也該同幅下移。三組對照偏離 1/3 的量差很多（−0.8、−2.5、−8.3 個百分點），*norpA*^EE5^ 的 25.0% 另有來源（`？待查`）——但**這條虛線一旦不是正確的基準，「對照組反映天生顏色偏好」這句話就缺少一個可以對照的零點**。

#### 3.2 主實驗：平均值確實改變，但效果量只有驗證基因型的三分之一

88 個 DGRP 品系、N = 5,632 隻、累計 **N = 497,450 次決定**。過濾後制約組 N = 2,611、對照組 N = 2,628。

- 制約組平均 T~shocked~ = **23.3%**，對照組 **29.9%**，t 檢定 p < 2.2e–16（圖 2A）。
- **87.5% 的野生型品系**的平均作業表現朝「迴避被電顏色」的方向改變（圖 1G；ANOVA p < 2.2e–16，Sum Sq. = 3.143）。
- 這個改變在兩性之間、在時間歷程上、在不同範式之間都一致（圖 1—figure supplement 1，本庫未取得）。**原文對這一句沒有附任何統計值。**
- **另一整套結果：除了作業表現，「大多數其他與作業有關的行為」在制約組與對照組之間也顯著不同**（圖 1—figure supplement 2，本庫未取得）；而這些差別在時間歷程、範式、複製瓶與兩性之間都一致（ANOVA p = 0.537，Sum Sq. = 0.004）。**p = 0.537 這個數字屬於這一句，不是上一句**（本頁 2026-12-06 更正；原本把它接在作業表現的一致性後面）。
- **個體差異的大小本身依基因型而不同，而且方向在野生型與突變株之間相反。** 野生型這一側：個體作業表現的分布在某些品系比其他品系寬，而且**這種差異在制約組的野生型果蠅身上更明顯**。*dnc*¹ 那一側正好相反：原文寫 "smaller inter-individual variability in task performance in the conditioned learning mutants dnc1"——**制約之後，記憶缺陷突變株的個體間差異反而變小**（兩者都在圖 1—figure supplement 2A，本庫未取得）。**這一筆要與 3.6 節一起讀**：*dnc*¹ 的行為仍由含學習的模型勝出，但牠表現出來的個體差異方向與野生型相反。
- 決定次數：平均每 20 分鐘 **76 次**；雄 82、雌 62；對照 89、制約 63。

**本庫的算術：主實驗的平均效果量是 29.9 − 23.3 = 6.6 個百分點，而驗證用的 DGRP-362 是 22.0 個百分點——相差 3.3 倍。** 圖 1G 把 90 個基因型依「對照 − 制約」排序，**DGRP-362 落在最底端，是全部品系中效果最大的那一個**（※ 從圖判讀約 **0.21**）。**但這兩個數字不是同一個量，只是數值接近：** 圖 1G 的縱軸是方法節定義的「相對作業表現」——先用線性混合模型把性別、複製瓶、活動量、發育噪音、迷宮位置、電擊臂位置與起始臂都回歸掉，取基因型 × 處理的**最小平方均值**（least square mean），再算制約與對照之差的 Tukey HSD；而 3.1 節的 22.0 個百分點是**原始平均**相減。引用時不要把兩者混成一個數字。而圖 4E 的圖說把同一個 DGRP-362（青綠色）稱為「一個離群的基因型」（an outlier genotype）。**也就是說，這套作業是用它最敏感的基因型驗證的。** 這不是錯誤——驗證本來就該選反應清楚的品系——但引用「果蠅把待在電擊臂的時間從三成壓到一成」這個數字時，必須連「那是 88 個品系裡的極端值」一起寫。

**電擊反應「不太可能」解釋這些改變——作者用的是 unlikely 與 more likely，不是排除。** 個體層次與基因型層次的電擊反應都與作業表現不相關（圖 2—figure supplement 3C、4A，兩者本庫未取得），但制約組的電擊反應確實較高（對照 0.294 mm/s，制約 0.451 mm/s，t 檢定 p < 2.2e–16，n = 5,239）。原文的結論句是 "shock response alone is **unlikely to** account for the change… This leaves learning as the **more likely** explanation"。**作者另外還排除了一個本頁原先漏掉的解釋：品系的殘餘雜合度（residual heterozygosity，圖 2—figure supplement 4A，本庫未取得）。**

#### 3.3 分布的形狀：殘餘個體性

- 制約組的 T~shocked~ 分布常常不是高斯的（圖 2B、2C）。Shapiro–Wilk 檢定的 W 值（圖 2C）分四組並列：「32 個常態樣本」的虛無組、觀測資料、以及兩個模擬資料組。
- 熵（H）在制約組顯著較高（圖 2—figure supplement 5），但制約組與對照組的熵在品系之間只有**弱**相關（Pearson r = 0.232，p = 0.03，n = 88 品系）。作者據此認為：觀測到的個體差異有相當一部分來自分組之前的生命史。
- 同一品系兩個複製瓶之間的分布差異在兩組一樣小（Hellinger 平均 0.06 與 0.05，t 檢定 p = 0.256，n = 88）。**論文把兩個值的下標都寫成 `replicates`，讀者只能靠「respectively」的語序判斷前者是制約、後者是對照**（見第五節）。
- 熵強烈依賴基因型（重抽樣檢定，參數 p < 2.2e–16，重抽樣 p = 1e–06）。
- **殘餘個體性的這些系統性差異不只出現在作業表現上，其他行為也一樣**（圖 2—figure supplement 1E–F 與 supplement 7，本庫未取得）。
- **學習分歧會隨著每一個做出的決定而演進**（圖 2F；原文 "learning divergence also evolved within each genotype with every made decision"）。作者據此認為，決策的動態有助於指出這份額外個體性的來源。**這是摘要裡「and its dynamics」那半句的證據**，本頁原先漏收。

#### 3.4 三種分歧的拆解

| 分歧 | 比較對象 | 對照組 | 制約組 | 檢定 | 圖 |
|---|---|---:|---:|---|---|
| **學習** ΔH~resid~ Learning | 同品系的制約 vs 對照 | — | — | 跨品系差異顯著：重抽樣，參數 p < 2.2e–16、重抽樣 p = 1e–06 | 2E |
| **遺傳** ΔH~resid~ Genetic | 品系 A vs 品系 B（同處理） | **0.70** | **0.83** | t 檢定 p < 2.2e–16，n = 88 品系 | 2H |
| **實驗** ΔH~resid~ Experimental | 同品系的複製瓶 1 vs 2 | **2.08** | **1.85** | t 檢定 p = 0.206（N.S.），n = 88 | 2I |
| **起點** ΔH~resid~ Start | 三種起點兩兩互比（見 3.5 節） | 隨決定數單調下降（「全部」欄；※ 從圖判讀） | 持續震盪 | 論文未給數值 | 3E、3F |

> **論文只定義三種分歧**（原文 "we used three different measures of shape divergence between distributions"：Learning、Experimental、Genetic）。**第四列的「起點」是圖 3 那一節另外引入的 ΔH~resid~ Start**，本表併列只為方便對照，不要讀成「作者分了四類」。前三列的數值與 n 都取自結果節（`text.txt` 第 373–383 行；**n = 88 是論文自己寫的**，本頁 2026-12-06 更正——原註誤稱樣本數是本庫補上的）。學習分歧那一列論文沒有給 n。

**本庫的推算：實驗分歧的絕對值是遺傳分歧的約 2.5 倍，而論文沒有並列這兩個數字。** 兩個**同一品系、同一處理**的養蠅瓶之間的形狀分歧（1.85–2.08）比兩個**不同品系**之間的形狀分歧（0.70–0.83）大上一倍有餘。**※ 推論：這多半是樣本數造成的，不是生物學上的發現。** 每個品系每個處理約 32 隻，每個複製瓶每個處理只有約 16 隻，而 H~resid~ 一律切成 10 格直方圖；16 個觀測值分進 10 格，空格與單點格必然很多，KL 散度因此被系統性地撐大。論文沒有報告 KL 散度對每格樣本數的敏感度，也沒有說明空格（機率為 0 時 KL 發散）如何處理——方法節算 Shannon 熵時引了 Hausser & Strimmer 2008（小樣本熵估計的收縮法），但算 KL 散度時只引 philentropy 套件與 Kullback & Leibler 1951。**所以「實驗分歧在兩組之間沒有差別」這個結論仍然成立（它是組間比較，樣本數對兩組一樣），但「實驗分歧比遺傳分歧大」不能被當成結果來引用。**

**另一個須注意的數字：重抽樣 p = 1e–06 是 10⁶ 次置換的下限，不是估計值。** 它的意思是「在一百萬次置換裡沒有一次達到觀測值」，正確的寫法是 p < 1e–06。論文兩處都寫成等號。

#### 3.5 蝴蝶效應：第一個決定

實驗開始的瞬間果蠅站在哪一臂是隨機的，但後果不對稱：站在綠臂的果蠅在第一秒就被電，站在藍臂的要等到自己走錯一次。從第二個決定起規則完全相同。

- **分歧在第一個決定時最大**（原文 "Divergence was maximised at the first decision"，圖 3E、3F），之後對照組塌掉、制約組不塌。
- 作者另報告**學習會逐步壓過天生的起始偏好**，成為個體作業表現的主要決定因素（圖 3F 與三張未取得的 figure supplement）。
- 起點臂在基因型層次上不是均勻的：起始位置在基因完全相同的果蠅之間呈常態分布，而**平均值依基因型而不同**（圖 3—figure supplement 1A、1B，本庫未取得）。
- 圖 3D 把個體的 ΔT~shocked~ 對學習分數作迴歸，制約與對照各一張、每張再依起點顏色分兩條線（四條迴歸式只印在圖上，正文一個數字都沒提）：

| 組 | 起點 | 迴歸式 | R² | P |
|---|---|---|---:|---|
| 對照 | 綠 | y = 0.00576 − 0.283x | 0.49 | < 0.001 |
| 對照 | 藍 | y = −0.00164 − 0.281x | 0.55 | < 0.001 |
| 制約 | 綠 | y = 0.00796 − 0.385x | 0.54 | < 0.001 |
| 制約 | 藍 | y = 0.00484 − 0.334x | 0.53 | < 0.001 |

> 四式逐字由圖 3D 面板讀出（300 dpi 重繪）。**最後一欄的「兩條線斜率之差」是本庫相減得到的，論文沒有算。**

**本庫的推算：對照組兩個起點的斜率差是 0.002，制約組是 0.051——相差約 25 倍。** 這正是圖 3D 圖說那句「會學習的果蠅，作業表現的改變更強烈地依賴初始條件」的定量內容，而論文**沒有對兩條斜率之差做任何統計檢定**（面板上只有各線自己的 P 值）。

- **圖 3E 比的不是兩群，是三條線**（圖例：點線 NL vs S、虛線 NR vs S、**實線 NL vs NR**）。S 是會被電的綠臂，NL 與 NR 是兩條都不會被電的藍臂。**實線那一條是最乾淨的內部對照**——兩個起點的後果完全相同，所以它理應貼著 0；在多數欄位它確實如此，**但在「學習分數高 × 綠色偏好」這一欄的制約組，它也大幅震盪**。本頁原先只寫「起點在綠臂 vs 起點在藍臂」，漏掉了這條對照線。
- 對照組的 ΔH~resid~ Start **隨決定數單調下降**（原文只寫 "rapidly collapsed"，沒有給決定數；※ 從圖 3E 判讀：「全部」那一欄到第 40 個決定前後才接近 0，不是幾個決定就塌掉）；制約組則持續震盪到第 50 個決定，而且在「學習分數高、起始偏好又不利（偏好綠色）」的那一欄被放到最大（圖 3E）。**只有 High LS × Green bias 這一欄震盪特別大**，High LS × Blue bias 欄的線仍大致單調下降——這與原文 "amplified in individuals with high learning scores **and unfavourable initial biases**" 的限定一致（不利偏好＝偏好會被電的綠色）。
- 這群果蠅的決定序列上有可見的痕跡：早期出現藍綠交替的來回模式（圖 3C 的黃框）。作者認為這是學習與天生偏好互相拉扯的表現。

**踩煞車：圖 3D 的強相關有一部分是定義上的。** 學習分數的定義是「區段序號與該區段待在電擊臂的相對時間之等級相關取負號」，而 ΔT~shocked~ 量的也是待在電擊臂的時間隨時間的變化。**兩個量測的是同一件事的兩種算法，所以 R² 在 0.49–0.55 之間不能被當成獨立的驗證。** 論文把它們畫在同一張圖上而沒有討論這個重疊（※ 推論：ΔT~shocked~ 的精確定義——比較哪兩段時間——並不在方法節的行為定義清單裡，見第五節第 2 條，所以本頁無法確定重疊的程度）。

#### 3.6 四個模型與模擬

| 模型 | 做了什麼 | 每品系參數 k | BIC（※ 由圖 4B 判讀，±0.005×10⁶） | 與最佳模型的 ΔBIC（※ 本庫計算） |
|---|---|---:|---:|---:|
| **Individuality** | 全部參數由品系相依的常態先驗抽樣，**學習率 η~s~、η~g~、η~μ~ 與因子 φ~w~、φ~μ~ 由同品系果蠅共享** | 11 + 6 = **17** | 約 3.096 × 10⁶ | 0（最佳） |
| **No learning** | 同上，但 η~s~ = η~g~ = η~μ~ = η~t~ = 0、φ~w~ = φ~μ~ = 1 | 11 + 5 − 6 = **10** | 約 3.157 × 10⁶ | 約 **6.1 × 10⁴** |
| **No genetics** | 以 individuality 模型擬合，但不模擬品系造成的共享參數 | **17** | 約 3.191 × 10⁶ | 約 **9.5 × 10⁴** |
| **No individuality** | 同品系果蠅參數完全相同（所有先驗標準差為 0） | **11** | 約 3.462 × 10⁶ | 約 **3.7 × 10⁵** |

> 參數個數逐字取自方法節 `Modeling behaviour` 一節；BIC 由圖 4B 以 300 dpi 重繪後量點位讀出（格線 3.10–3.40 × 10⁶，每 0.10 × 10⁶ 相距 92.5 px）。**ΔBIC 欄論文沒有給**，是本庫相減得到。排序與正文「最佳是 individuality，其次 no learning、再其次 no genetics」一致。

- **拿掉個體差異的模型完全重現不出觀測到的行為個體性**（圖 4A、4B）；最醒目的落差在「每隻果蠅做了幾個決定」這個分布上（圖 4—figure supplement 1，本庫未取得）。
- 相較於整段生命史的經驗或遺傳，**瞬時學習對個體行為的影響小得多，對某些品系甚至看似無關**（圖 4A）。但不含學習的模型抓不到許多行為的時間動態（圖 4C）。
- **關鍵的一條：制約組那種「非高斯分布過多」的現象，只有在模擬果蠅能夠學習時才重現得出來**（圖 2C），即使不會學習的模型照樣模擬了電擊對活動量的立即影響，而且模型所有參數都抽自常態分布。
- 個體的行為策略（policy）在實驗中顯著改變，而**會學習的那一組改變得更多**（圖 4F，p = 0.003）。
- 多維尺度圖顯示個體行為**不依基因型聚集**（圖 4E）。

**本庫的推算（一）：學習對模型擬合的貢獻約是「先於作業的個體差異」的六分之一、遺傳的三分之二。** ΔBIC 分別約 6.1 × 10⁴（學習）、9.5 × 10⁴（遺傳）、3.7 × 10⁵（個體差異）。**但「小得多」不等於「可有可無」：** BIC 是在近五千隻果蠅、近五十萬次決定上加總出來的（※ 方法節沒有說明擬合用的是過濾前還是過濾後的資料集，所以這裡不寫確切隻數），6.1 × 10⁴ 的 ΔBIC 仍然是壓倒性的證據。正文的「much smaller」講的是相對幅度，不是統計上的可有可無，引用時兩者要分開。

**本庫的推算（二）：圖 4A 的後驗面板逐列數過之後，「individuality 模型勝出」的是 90 列中的 84 列。** 本頁以 300 dpi 重繪圖 4A 後逐列量取後驗面板三欄的色值（白＝後驗 1，深紅＝0），結果是：84 個基因型由 individuality 模型完全勝出；**3 個由 no learning 模型完全勝出——*norpA*^EE5^、DGRP-790、DGRP-75**；另 3 個的後驗在兩者之間分掉——DGRP-808、DGRP-804、DGRP-21。正文只寫「對某些品系看似無關」，沒有給數目與名單。**值得注意的是 *dnc*¹ 不在這份名單裡**：這個記憶缺陷突變株的行為仍由含學習的模型勝出。※ 推論：這與 3.1 節一致——*dnc*¹ 的平均作業表現沒有改變（p = 0.20），但「平均沒變」不等於「沒有任何依經驗的更新」，而模型比較看的是整串決定序列。本頁不進一步推論。

**本庫的推算（三）：圖 2C 的 Shapiro–Wilk 中位數顯示模型只重現了約一半的幅度。** 以像素量測四組箱型圖的中位線（誤差約 ±0.003）：虛無組（32 個常態樣本）約 0.968；觀測資料對照 0.966、制約 0.946，差距約 **0.020**；individuality 模型對照 0.962、制約 0.953，差距約 **0.009**；no learning 模型對照 0.960、制約 0.956，差距約 **0.004**。**方向只有在會學習的模型裡才出現，這一點支持論文的主張；但幅度只有觀測值的一半左右，論文沒有提。** 另外值得注意：**觀測的對照組（0.966）與「32 個常態樣本」的虛無組（0.968）幾乎相同**——也就是說對照組的行為分布在這個檢定下與高斯分布無從區分，這是「形狀改變來自學習」這個論證最乾淨的一塊，而正文沒有把這個對照講出來。

#### 3.7 從行為預測基因型

以 LSTM 分類器讀個體的行為序列預測品系，**正確率 3.4%**（偶然水準 1.1%，四折交叉驗證）。作者的結論是：遺傳變異是產生觀測到的行為多樣性所必需的，但它只決定了任一個體行為中近乎隨機的一小部分。

**本庫註記：3.4% 是 1.1% 的約 3 倍，所以「預測不到」要寫準——是遠高於亂猜、但絕對值極低。** 論文沒有報告這個分類器的信賴區間或置換檢定。**1.1% 這個「偶然水準」怎麼來的，論文沒有明說，而且有兩個都說得通的來源**：(a) 90 個類別的均勻亂猜是 1/90 = 1.11%，與該值相符；(b) 方法節另外描述了一個**前饋基準模型**（feed-forward baseline：兩層各 32 個 relu 神經元，輸入是把「決定次數」編成 20 維的高斯調諧向量），而論文沒有說 1.1% 是不是它的正確率。**※ 推論：兩者都有可能；本頁原先只寫 (a) 並說「論文沒有說明怎麼算」，漏掉了方法節裡的這個基準模型。**

### 四、討論

**作者的主張一：學習是一種內在個體化的 G × E，因此是行為分歧的根本來源。** 證據是 3.3 與 3.4 節——在基因、過去環境、當下環境都受控的條件下，形狀分歧仍然隨處理而系統性改變，而實驗操作這一項的對照（複製瓶之間）為陰性。**評價：這是本篇最紮實的一塊**，因為它的關鍵在於一個**陰性**的對照（p = 0.206）而非一個陽性的效果，而陰性對照的設計（兩個獨立養大的瓶子、同時受測、同一人操作）確實排除了最明顯的替代解釋。但它有一個未排除的替代解釋，作者自己在討論節寫明了：個體對電擊的敏感度若以非線性的方式映射到作業表現，相關分析與模擬都偵測不到。作者解釋為什麼不做軛控（yoked）對照——在個體層次，要把一隻「自己觸發電擊」的果蠅與另一隻「只是承受電擊」的果蠅配成行為輪廓完全相符的一對，依個體的定義就不可行；隨機配對則會把電擊敏感度與其他未量測的個體差異混在一起。**這個論證成立，但它的代價是本篇沒有任何一個能把「學習」與「電擊經驗」分開的實驗操作**，全部依賴相關與模型。

**作者的主張二：基因型界定行為的範圍，不指定個體落在哪裡。** 證據是 3.6 與 3.7 節的並置——沒有遺傳變異就模擬不出觀測到的多樣性，但從行為幾乎預測不出基因型。作者強調這不是矛盾，並引 Ayroles et al. 2015 與 Linneweber et al. 2020 支持「基因只是劃界」這個說法。**評價：並置本身成立，但「行為地景在品系之間大幅重疊」這個推論所依據的圖 4E 是一張多維尺度投影圖，沒有量化的重疊度指標。** 論文說「幾乎任何一個量到的行為表型，原則上都可以從任何一個基因型長出來」，這句話比圖上的證據強。

**作者的主張三：第一個決定可以啟動蝴蝶效應。** 證據是 3.5 節。**評價：定性的模式清楚（對照組塌掉、制約組不塌），但定量的部分——制約組兩條斜率差了 25 倍——是本庫算出來的，論文自己沒有對斜率差做檢定。** 另外論文在討論節把本篇的初始條件效應與 Rozenfeld & Parnas 2024（經歷古典制約會影響日後操作型學習的效率）相提並論，並據此推測果蠅可能具備「一次學成」（one-shot learning）的能力——作者用的是 "We speculate"，這是明確標示的推測，不是結論。

**作者自己劃的適用範圍。** 行為只追蹤了 20 分鐘，所以「學習穩定下來之後，這種行為分歧會不會持續到更長的時間尺度」仍不清楚；同理，遺傳可預測性的下降也可能只是這個作業、這個時間尺度上的暫時現象，而非全面且根本的。作者說要回答這些問題需要更長時間的追蹤與更廣的行為取樣，以及在更多基因完全相同的個體上、更嚴格的環境條件下重做，才知道本篇對殘餘個體性的估計是高估還是低估。

### 五、問題與限制

1. **沒有任何神經層次的量測。** 全篇沒有記錄、成像、操作或連結體資料，遺傳工具只有兩個古典全身突變株，且只當對照使用。**「學習製造個體差異」這個結論在本篇完全是行為與統計的**，它發生在哪一塊腦、哪一個突觸，本篇不提供任何線索。
2. **圖 3D 的 y 軸量 ΔT~shocked~ 沒有被定義。** 方法節「Definitions of behaviours and other behaviour-based measures」一節逐項定義了 T~shocked~、手性、發育噪音、速度、相對速度、電擊反應、顏色偏好、正確決定百分比與學習分數九個量，**裡面沒有 ΔT~shocked~**（已 `grep` 全文 `ΔT`／`∆T`／`Delta T`，除模型的 Δt~i~（離臂時長）外零命中）。圖 3D 的圖說只說是「個體作業表現的改變」，沒有說是哪兩段時間相比。**而圖 3D 是「蝴蝶效應」這一節的主要定量證據。**
3. **軛控對照不存在，作者自陳無法做。** 見第四節。因此「學習」與「被電的經驗本身」在本篇沒有被任何實驗操作分開。
4. **觀察窗只有 20 分鐘，作者自陳。** 無法回答分歧是否持續。
5. **補充資料全部未取得，影響多項判讀。** 16 張 figure supplement 與 13 個 Supplementary file 都不在本機 PDF 裡。受影響最重的三項：(a) 「熵在制約組顯著較高」的實際數值與檢定（圖 2—figure supplement 5）；(b) 電擊反應與作業表現不相關的散布圖與相關係數（圖 2—figure supplement 3、4）；(c) 各品系過濾後的確切隻數（Supplementary file 6）——而**第 10 條**的算術落差只有它能解決。
6. **多重比較的處理只寫了方法、沒有逐處標明。** 方法節說「比較多個檢定時用 Bonferroni 校正」，但結果節報告的 p 值沒有一個標明是否已校正。
7. **模型比較裡有一個 `data not shown`，而它正是四個模型設定的理由。** 方法節寫「把學習率 η~s~、η~g~、η~μ~ 與因子 φ~w~、φ~μ~ 設成同品系共享，BIC 比『所有參數都個體化』的模型更低」，並註明 **(not shown)**。也就是說「學習率不個體化」這個關鍵設定的依據沒有呈現在論文裡——而四個模型的 ΔBIC 全部建立在這個設定上。全文 `grep "not shown"` 只有這一處。
8. **重抽樣檢定的 p 值寫成等號。** `p = 1e–06` 出現兩次（3.3 與 3.4 節），而 10⁶ 次置換的下限應寫成 `p < 1e–06`。
9. **⚠️ 論文自身不一致（八項，不需裁決；2026-12-06 的驗收輪新增 (f)(g)(h) 三項，原為五項）。**
   - **(a) 圖 2G 的圖說與圖 2G 的面板相反。** 圖說寫「連接同一基因型在兩種處理下數值的線，表示制約組與對照組的平均作業表現之間有**顯著**相關」（原文 "indicate a significant correlation"），而面板右上角印的是 **r = 0.014、p = 0.895**，亦即完全不顯著。本頁依面板。**方向很重要：不相關才是支持本篇論點的那個結果**（天生偏好的個體差異不會線性地轉移到學習後的行為上），所以這很可能是圖說寫反了，而不是面板印錯。
   - **(b) 正文引用了一張不存在這種內容的圖。** 「不同品系的個體作業表現分布寬窄不同（Figures 1E, F, and 2A…）」——**圖 1E 是 64 座迷宮平台的俯視照片**，上面沒有任何分布。
   - **(c) 兩個不同的值共用同一個下標。** 「mean Hellinger~replicates~ = 0.06, mean Hellinger~replicates~ = 0.05, respectively」，讀者只能靠語序判斷哪個是制約組。
   - **(d) 圖 3E 的圖說寫 `H~resid~ Start`，面板的 x 軸與正文都寫 `ΔH~resid~ Start`**（前者是一個分布的熵，後者是兩個分布之間的散度，不是同一個量）。
   - **(e) 圖 4A 只有三個模型，圖 4B 有四個。** 圖 4A 的三欄是 No individuality／Individuality／No learning，**沒有 No genetics**；而圖 4B 與正文都把 No genetics 當成四個模型之一來比較。圖 4A 的圖說沒有說明為何少一欄。
   - **(f) 圖 1F 的圖說把平均值與中位數對調了。** 圖說寫 "Mean and medians are represented as **bar and red plus**"（橫條＝平均、紅十字＝中位數），但六組的紅十字位置與正文的**平均值**一一吻合（32.5／10.5／30.8／27.8／25.0／25.4），而箱內黑橫線明顯不同（例如野生型制約組紅十字約 0.105、黑線約 0.07）。**所以紅十字是平均、箱內橫線是中位數，圖說寫反了。** 本頁依正文與紅十字。
   - **(g) 圖 4D 的圖說寫 "mean task performance"，而面板的兩個座標軸是 Median 與 SD。** 全文沒有任何地方說明這兩者可以互換。本頁依面板，所以 3.6 節與圖 4 解讀講的是中位數。
   - **(h) 多日實驗的瓶數，總數與逐項相加對不上。** 同一句話裡先寫「每個基因型 12 個複製瓶（每種實驗類型 3 瓶）」，接著寫「*dnc*¹ 的最後兩個實驗各只有 2 瓶，因為兩瓶發育不良被丟棄」——照後者，*dnc*¹ 實際是 3 ＋ 3 ＋ 2 ＋ 2 ＝ **10 瓶**，不是 12。**這一項的份量比 (a)(d)(e) 輕**：論文自己用 "except for dnc1…" 明白交代了例外，只是總數那一句沒有跟著改；列在這裡是提醒逐項相加的結果與總數不同，不是說作者前後矛盾。
10. **⚠️ 本頁稽核出來、論文自己沒有處理的三個算術落差（第一個最重）。** 論文說主實驗受測 **N = 5,632**（88 品系 × 64 隻），過濾後制約 **2,611** ＋ 對照 **2,628** ＝ **5,239**，實際扣除 **393 隻（6.98%）**；而方法節寫「過濾佔全部受測野生型果蠅的 **3.78%**」，3.78% × 5,632 ＝ 約 **213 隻**。**差額約 180 隻（3.2%）論文沒有交代。** 可能的解釋有幾種——實際受測數少於名目的 5,632（瓶子發育不良被丟棄）、另有未寫出的排除步驟、或 3.78% 的分母不是 5,632——而**確切數字只在未取得的 Supplementary file 6**，所以本頁標 `？待查`、不做判定。同一節另有第二個算術落差：**497,450 ÷ 5,632 ≈ 每隻 88 次決定**，而方法節寫「平均每 20 分鐘 76 次」；論文沒有說明 497,450 是否含測偏好的 3 分鐘、是否含被過濾掉的果蠅、或是否跨越多個範式。**第三個落差在驗證實驗：** 原文寫 "measured N=192, n=64 individuals per genotype and per paradigm"，而 3 個基因型 × 64 隻 × 4 個範式是 768 隻；※ 推論 192 指的是每一個範式的隻數，但論文沒有寫明（見 3.1 節）。**三個落差的共同點是：論文每一個數字單獨看都合理，放在一起才對不上，而能解決的補充檔案都沒有取得。**

### 六、未來

**論文自陳的方向。** 更長時間的追蹤，以確認行為分歧在學習穩定之後是否持續；更廣的行為取樣，以確認遺傳可預測性的下降是這個作業的特性還是普遍現象；在更多基因完全相同的個體上、更嚴格的環境條件下同時量測，以判斷本篇對殘餘個體性的估計是高估還是低估。作者也提出一個折衷的電擊對照設計——在學習作業之前多加一段「電擊與顏色解耦」的偏好期來量電擊反應——但隨即自己指出它同樣有缺陷：依本篇的發現，哪怕只經歷一次電擊也可能改變後續的學習動態，反而製造新的初始條件差異。

**本庫關注的後續。** 這篇留下的開口，庫內有兩處可以接手。**第一，也是最直接的一處：[[s-hige-2015-individualized-mbon-tuning]] 的缺口正好是本篇的強項，反之亦然。** 那一篇量到可指認的 MBON 在個體之間反應不同、並且需要 *rutabaga*，但**從未訓練過果蠅**；本篇證明學習會持續擴大行為的個體差異，但**從未量過任何神經元**。兩篇合起來才能問出那個真正的問題：**在同一批果蠅身上，讓一半學習、一半不學習，然後量同一型 MBON 的個體間差異，學習那一半會不會變得更分歧？** 本庫沒有任何一篇做過這件事（已登記為空缺）。**第二，*dunce* 的適用範圍。** [[e-dunce]] 的「庫內的用法」表原本只有嗅覺的 T 迷宮古典制約（[[s-tully-1985-classical-conditioning]]）與 KC 內的 PKA 成像（[[s-gervasi-2010-pka-dynamics]]）兩列；本篇加上第三列，而且是**視覺的、操作型的**作業。這使「*dunce* 的缺陷是不是嗅覺專屬」這個問題有了第一筆跨模態的否定證據，但本篇沒有測 *dnc*¹ 的視覺或電擊感覺是否正常（只引 Dudai et al. 1976 說牠感覺得到電擊），所以還不能排除是一般性的感覺或運動缺陷。

**尚未被回答的。** 本篇的核心量 H~resid~ 在本庫沒有第二篇用過，所以它目前不可與任何既有分數換算；而更根本的是，**沒有人知道「分布形狀的改變」對應到神經層次的什麼東西**。本篇自己也只能說它是學習過程的隨機性所致，而沒有指出那個隨機性發生在哪一步——是多巴胺釋放的隨機性、突觸可塑性的隨機性、還是決策讀出的隨機性。本庫 [[t-dopamine-to-plasticity]] 的全部來源量的都是一群果蠅的平均反應，沒有一篇報告過個體之間的差異。

---

## 圖

### 圖 1：平台、作業與驗證

![Figure 1：捕捉個體學習依賴行為的來源](../../assets/manna2026-fig1.jpg)

<small>圖片出處：Manna R, Brea J, Vasconcelos Braga GN et al. *eLife* 15:RP111235 (2026)，Figure 1。© 2026 Manna et al.，CC BY 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13626652/)。</small>

> **原圖說（Figure 1）：** Capturing sources of individual learning-dependent behaviour. (**A**) Variation in behaviour between individuals can be caused by variation in genetic background, variation in environment (which can be fixed and shared between individuals or stochastically individual), and genotype × environment interactions. We can experimentally fix the genotype × environment interaction in the past and thus control the shared extent of individuality at the beginning of the task. When task behaviour is measured in parallel across individuals, we expect that the extent of behavioural variability within genotype will correlate between spontaneous and learning-dependent behaviour, while the genotype means may change (H0). Alternatively, learning may change the extent of individuality as well as genotype means over time (H1). (**B**) Schematic of the Y-maze design. (**C**) During the course of the assay, each fly is first tested for its individual behavioural biases. Then, the task part of the assay is initiated for all flies simultaneously. Control flies are not shocked when choosing green colour during the task, while conditioned flies are. Shock delivery and shock removal timing in conditioned task for a bad decision (blue to green) and after a bad decision (green to blue) is depicted below. (When switching from blue to blue, no shock is ever applied.) (**D**) Representative tracks of two flies traversing a Y-maze in control and conditioned task. Lines on the bottom plane represent colour occupancy over time. (**E**) Top-down view of the 64-maze multiplexed platform. (**F**) Task performance of a wild-type genotype compared to the memory- and learning-deficient mutant (*dnc*¹) and the visually impaired mutant (*norpA*^EE5^). Points are individual fly measurements. Mean and medians are represented as bar and red plus. Dashed line represents chance level T~shocked~ = 1/3 (N = 64 flies per genotype). (**G**) Difference in mean task performance between conditioned and control flies in 90 genotypes (64 flies per genotype, see Supplementary file 6 for details). Grey shading is SE. Vertical dashed line indicates no change in average performance upon conditioning. Horizontal dashed lines indicate mean values of memory- and vision-deficient genotypes (*dnc*¹ and *norpA*^EE5^, horizontal).

**圖說中譯：** 捕捉個體學習依賴行為的來源。(A) 個體之間的行為差異可以來自遺傳背景的差異、環境的差異（環境可以是固定並共享的，也可以是隨機而個體化的），以及基因型 × 環境的交互作用。我們可以用實驗固定住過去的基因型 × 環境交互作用，從而控制住作業開始時所共享的個體性程度。當作業行為在個體之間平行量測時，我們預期一個基因型之內的行為變異程度，會在自發行為與學習依賴行為之間相關，而基因型的平均值可能改變（H0）。另一種可能是，學習會隨時間改變個體性的程度與基因型的平均值（H1）。(B) Y 迷宮設計的示意圖。(C) 在測驗過程中，每隻果蠅先被測量個體的行為偏好。接著作業部分對所有果蠅同時開始。作業期間對照組的果蠅選擇綠色時不會被電擊，制約組會。下方描繪制約作業中，做出一個錯誤決定（藍到綠）時給電擊、以及做出錯誤決定之後（綠到藍）移除電擊的時間安排。（從藍換到藍時，永遠不施加電擊。）(D) 兩隻果蠅在對照與制約作業中穿越 Y 迷宮的代表性軌跡。底面的線代表顏色佔據隨時間的變化。(E) 64 座迷宮多工平台的俯視圖。(F) 一個野生型基因型的作業表現，與記憶暨學習缺陷突變株（*dnc*¹）及視覺受損突變株（*norpA*^EE5^）比較。點是個別果蠅的量測值。平均值與中位數分別以橫條與紅色加號表示。虛線代表偶然水準 T~shocked~ = 1/3（每基因型 N = 64 隻）。(G) 90 個基因型中制約組與對照組平均作業表現的差值（每基因型 64 隻，細節見 Supplementary file 6）。灰色陰影是標準誤。垂直虛線表示制約後平均表現沒有變化。水平虛線表示記憶缺陷與視覺缺陷基因型（*dnc*¹ 與 *norpA*^EE5^）的平均值。

**解讀：**

- **這張圖裡真正該看的是 G，不是 F。** F 是驗證、G 是結果，而兩者的量級差了三倍以上（見 3.2 節）。G 把 90 個基因型排成一條從約 −0.08 到約 +0.21 的連續曲線（※ 從圖判讀），**沒有任何一處出現分群**——沒有「會學的品系」與「不會學的品系」兩堆，只有一條平滑的梯度。*dnc*¹ 與 *norpA*^EE5^ 的兩條水平虛線落在這條曲線的上段而非端點：**有數個野生型品系的制約效果比失明的 *norpA*^EE5^ 還要弱（甚至是負的）**。這對「遺傳背景決定學習能力」這個常見說法是一個有用的提醒：差距是連續的，而且野生型的尾端可以低到和一個感覺缺損突變株重疊。
- **B 與 E 揭露了一件圖說沒說的事：這套裝置把電擊格柵做成了透明的，而且 B 把它標成 ITO grid。** 本篇之外，本庫另有三篇用透明 ITO 電擊格柵的來源（連本篇共四篇，見 [[e-ito-shock-grid]]），而**四篇裡只有本篇把鍍層厚度（400 nm）與面電阻（4–6 Ω/sq）寫出來**。
- **視覺陷阱：G 的 x 軸是「對照 − 制約」，所以「向右」代表學得好。** 而圖的最下方標著「Change to blue preference」（偏好轉向藍色）——藍色是**沒有**被電的顏色，所以「轉向偏好藍色」與「學會迴避綠色」是同一件事的兩種說法。兩套標籤疊在同一條軸上，容易被讀成兩個不同的量。
- **⚠️ F 的圖說把平均值與中位數寫反了**（見第五節 9f）。紅十字才是平均值——六組紅十字的位置與正文的平均值一一對上（依面板由左到右：野生型對照 32.5／野生型制約 10.5／*dnc*¹ 對照 30.8／*dnc*¹ 制約 27.8／*norpA* 對照 25.0／*norpA* 制約 25.4），而箱內的黑橫線是中位數（野生型制約組的中位數約 0.07，比平均值 0.105 低，因為分布右偏）。**引用這張圖時要認紅十字，不要認橫線。**
- **F 的 1/3 虛線可能不是正確的虛無基準**，理由見 3.1 節（中央交會處的時間不計入任何一臂）。論文沒有對任何一組做偏離偶然水準的檢定。
- **A 是一張假說圖，不是結果圖。** 它把 H0（形狀不變、只有平均值移動）與 H1（形狀也改變）畫在一起，是全篇邏輯的骨架；但圖上三組曲線都是示意，沒有任何資料。本頁把它與 2D 一起當成「本篇在量什麼」的定義圖來讀。

### 圖 2：殘餘個體性

![Figure 2：作業表現中的殘餘個體性](../../assets/manna2026-fig2.jpg)

<small>圖片出處：Manna R, Brea J, Vasconcelos Braga GN et al. *eLife* 15:RP111235 (2026)，Figure 2。© 2026 Manna et al.，CC BY 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13626652/)。</small>

> **原圖說（Figure 2）：** Residual individuality in task performance. (**A**) Distributions of individual task performance for the 88 wild-type genotypes, for conditioned (yellow) and control (grey) groups. Vertical lines show mean task performance. Chance expectation of T~shocked~ shown at 1/3 (black). (**B**) An example of individual task performance distributions in two genotypes (shaded red and blue). Replicates are shown as lines. (**C**) Shapiro-Wilk test for normality for distributions of observed individual task performance in 88 genotypes, and individual task performance of simulated flies that could or could not learn. In blue is a random sample from a normal distribution matching the observed task performance. (**D**) Measuring residual individuality. Difference in variance is commonly used to measure expressed individuality in behaviour when genetically identical individuals from two genotypes (e.g. blue and orange) are raised in identical environments. However, the shape of the distribution can change, even when variance remains the same (e.g. magenta and orange), suggesting still a change in the expression of individuality. By scaling the distribution to a fixed range (R=X) and calculating its entropy, residual individuality (H~resid~) represents the shape of the distribution, while change in residual individuality (ΔH~resid~) captures the difference in shape (green) between two distributions, irrespective of the differences in their means or variances. For example, when comparing blue distribution to orange, the change in residual individuality will be 0 because the shapes are the same. ΔH~resid~ is a measure of how difficult it is to approximate the shape of one distribution (Q) with the shape of the other (P). (**E**) Change in expressed residual individuality due to learning across genotypes. A few genotypes are highlighted to facilitate comparisons with other figures. (**F**) Divergence in residual individuality due to learning evolves with every decision and increases over time. Three representative genotypes are shown. (**G**) Mean task performance across genotypes (points). Lines connecting a genotype's value in the two treatments indicate a significant correlation in mean task performance between conditioned and control groups. (**H**) Change in expressed residual individuality due to genetics indicates that the residual individuality is significantly more diverse between genotypes in conditioned flies. A point is a pairwise divergence between two genotypes. (**I**) Change in expressed residual individuality due to experimental procedures. There is no greater difference in residual individuality between replicates in conditioned flies, compared to control. Point is a pairwise divergence between two replicates of a genotype. For each of the genotype N=64 before filtering. See Materials and methods and supplementary files for detailed information on exact numbers of individuals post filtering.

**圖說中譯：** 作業表現中的殘餘個體性。(A) 88 個野生型基因型的個體作業表現分布，制約組（黃）與對照組（灰）。垂直線表示平均作業表現。T~shocked~ 的偶然期望值標在 1/3（黑）。(B) 兩個基因型（紅、藍陰影）個體作業表現分布的例子。複製組以線表示。(C) 對 88 個基因型中觀測到的個體作業表現分布、以及會學習或不會學習的模擬果蠅的個體作業表現，做常態性的 Shapiro–Wilk 檢定。藍色是取自與觀測作業表現相匹配的常態分布的隨機樣本。(D) 量測殘餘個體性。當兩個基因型（例如藍與橘）的基因完全相同的個體在相同環境中養大時，一般用變異數的差別來量行為中表現出來的個體性。然而，即使變異數維持不變，分布的形狀仍可能改變（例如洋紅與橘），這仍然意味著個體性表現上的改變。把分布縮放到固定的值域（R = X）並計算它的熵，殘餘個體性（H~resid~）就代表分布的形狀，而殘餘個體性的改變（ΔH~resid~）則捕捉兩個分布之間形狀的差別（綠色），與它們平均值或變異數的差別無關。例如，把藍色分布與橘色比較時，殘餘個體性的改變會是 0，因為形狀相同。ΔH~resid~ 量的是「用其中一個分布（P）的形狀去近似另一個分布（Q）的形狀有多困難」。(E) 跨基因型、因學習而產生的殘餘個體性表現的改變。幾個基因型被標示出來，以方便與其他圖比較。(F) 因學習造成的殘餘個體性分歧隨每一個做出的決定而演變，並隨時間增加。顯示三個代表性基因型。(G) 跨基因型的平均作業表現（點）。連接一個基因型在兩種處理下數值的線，表示制約組與對照組的平均作業表現之間有顯著相關。(H) 因遺傳造成的殘餘個體性表現的改變，顯示制約組果蠅的殘餘個體性在基因型之間顯著更為多樣。一個點是兩個基因型之間的成對分歧。(I) 因實驗程序造成的殘餘個體性表現的改變。制約組果蠅的複製組之間，殘餘個體性的差別並沒有比對照組更大。點是一個基因型兩個複製組之間的成對分歧。每個基因型過濾前 N = 64。過濾後個體的確切數目，詳見材料與方法及補充檔案。

**解讀：**

- **⚠️ G 的圖說與 G 的面板相反。** 圖說寫「顯著相關」，面板右上角印著 r = 0.014、p = 0.895。本頁依面板（詳見第五節 9a）。**同一格面板上另外還有一個 `***`**，橫跨 Control 與 Conditioned 兩欄——那標的是兩組**平均值**的差異（對應正文的 t 檢定 p < 2.2e–16），與相關係數是兩回事。**兩個標記要一起讀，否則會以為這一格什麼都不顯著。**
- **澄清一個容易接錯的推論（本頁 2026-12-06 更正）。** 圖 2G 量的是**平均值**在兩種處理之間的相關，而本篇的 H0（圖 1A 圖說）說的是「一個基因型之內的**行為變異程度**，會在自發行為與學習依賴行為之間相關，而基因型的平均值**可能改變**」。**所以 H0 的檢驗不是 2G，是熵的相關**（3.3 節的 r = 0.232、p = 0.03，弱但顯著）。原本本頁寫「如果平均作業表現真的顯著相關，H0 就沒有被推翻」，把兩件事接錯了。
- **I 是全篇最重要的一格，而它是一個陰性結果。** 整個論證的強度取決於「制約組的形狀改變不是實驗操作造成的」，而這一格就是那個對照（p = 0.206）。**一個陰性對照的價值完全取決於它的檢定力**，而論文沒有做檢定力分析，也沒有給效應量的下界。n = 88 對複製瓶、觀測到的差是 2.08 − 1.85 = 0.23，而 H 的差在 E、F 兩格裡可以到 3 以上——所以這個陰性至少不是在一個明顯更小的尺度上做出來的，但確切能排除多大的效應，本頁無法判定（`？待查`：需要未取得的補充資料裡的分布）。
- **把 H 與 I 的縱軸放在一起看，會看到一件論文沒有並列的事：I 的中位數比 H 高一倍有餘。** 這很可能是每格樣本數造成的假象，詳見 3.4 節的推算與但書。**引用時不要寫成「養蠅瓶之間的差異比品系之間還大」。**
- **C 的四組箱型圖裡，最有說服力的一對比較不是論文強調的那一對。** 論文強調的是「只有會學習的模型能重現非高斯」；但同一格裡**觀測的對照組（W 中位數約 0.966）與虛無組（32 個常態樣本，約 0.968）幾乎重合**，這才是「對照組的行為確實是高斯的」這件事的直接證據。數值與推算見 3.6 節。
- **D 是定義圖，而且它說明了為什麼不能用變異數。** 圖上「洋紅 vs 橘」那一對示範了變異數相同但形狀不同的情形。**要注意 D 也暴露了這個量的代價：縮放到各自的值域之後，一個值域很窄的分布會被拉成接近均勻分布，於是熵反而最高。** 方法節明寫 H~resid~ 與 T~shocked~ 的值域負相關，並把這當成「不受環境與發育隨機性影響」的證據；但這同時意味著**「殘餘個體性高」在直覺上不等於「個體差異大」**——它只表示形狀平坦。
- **A 的 88 條曲線疊在一起時，黃色（制約）的峰明顯比灰色（對照）矮而寬**；兩條垂直的平均線相距 6.6 個百分點，而 1/3 的黑線落在灰色平均線的右側。這與 3.1 節提到的基準問題一致：對照組的平均已經低於偶然水準。

### 圖 3：第一個決定與蝴蝶效應

![Figure 3：個體作業表現的分歧取決於透過經驗的學習](../../assets/manna2026-fig3.jpg)

<small>圖片出處：Manna R, Brea J, Vasconcelos Braga GN et al. *eLife* 15:RP111235 (2026)，Figure 3。© 2026 Manna et al.，CC BY 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13626652/)。</small>

> **原圖說（Figure 3）：** Divergence in individual task performance depends on learning through experience. (**A**) Task performance distributions over the first 50 decisions is dependent on starting colour despite their initial colour bias or their final learning score (LS). The distributions of flies starting at the left and right blue arm are overlaid. Only flies that made at least 50 decisions are included. Distributions regardless of starting position are shown in black. (**B**) Schematic of the Y-maze and starting colours. For the conditioned flies, the green coloured arm (S) is associated with the shock, while for control flies it is not. (**C**) Alignment of 50 decisions made by conditioned flies (rows) with different learning score and colour bias combinations. Decisions are sequentially sorted. The yellow rectangles highlight flies with most persistent behaviour of alternating choices between colours. Black lines indicate flies that share the same first decision for easier comparison across groups. (**D**) Change in individual task performance depends more strongly on initial conditions for flies that learn. Each point is an individual fly. (**E**) Evolving change in residual individuality between flies starting at different arms of the Y-maze, that made at least 50 decisions (H~resid~ Start). Residual individuality is sensitive to initial experience and exacerbated by opposing forces of learning and unfavourable bias. (**F**) Schematic showing how the shape of the distributions with every made decision may change for flies that started the assay at different colours and how this may translate to ΔH~resid~ Start.

**圖說中譯：** 個體作業表現的分歧取決於透過經驗的學習。(A) 前 50 個決定的作業表現分布依賴於起始顏色，不論牠們的初始顏色偏好或最終學習分數（LS）為何。從左側與右側藍臂出發的果蠅，其分布疊在一起。只納入至少做了 50 個決定的果蠅。不分起始位置的分布以黑色表示。(B) Y 迷宮與起始顏色的示意圖。對制約組果蠅而言，綠色臂（S）與電擊相關聯；對照組則否。(C) 不同學習分數與顏色偏好組合的制約組果蠅（每列一隻）所做 50 個決定的對齊圖。決定依序排列。黃色方框標示出在兩色之間交替選擇、此一行為最為持久的果蠅。黑線標示第一個決定相同的果蠅，以便跨組比較。(D) 會學習的果蠅，其個體作業表現的改變更強烈地依賴初始條件。每個點是一隻果蠅。(E) 至少做了 50 個決定、從 Y 迷宮不同臂出發的果蠅之間，殘餘個體性的改變如何演變（H~resid~ Start）。殘餘個體性對初始經驗敏感，並被學習與不利偏好這兩股相反的力量所加劇。(F) 示意圖，顯示從不同顏色開始測驗的果蠅，其分布形狀如何隨每一個做出的決定而改變，以及這如何轉換成 ΔH~resid~ Start。

**解讀：**

- **D 的四條迴歸式只印在圖上，正文與方法節一個數字都沒有**（已 `grep` 全文 `slope`／`0.283`／`0.385`／`R2`，除參考文獻外零命中）。本頁把它們逐字抄進 3.5 節的表，並補上論文沒算的那一欄：**兩個起點的斜率差在對照組是 0.002、在制約組是 0.051，相差約 25 倍**。這才是圖說那句話的定量內容。
- **踩煞車：D 的 x 軸與 y 軸不是互相獨立的量。** 學習分數的定義（區段序號與待在電擊臂時間的等級相關取負號）與 ΔT~shocked~ 量的是同一件事，所以 R² ≈ 0.5 不能當成獨立驗證。詳見 3.5 節。
- **C 是全篇唯一一張逐隻果蠅、逐個決定的原始資料圖，也是最難讀的一張**（圖 1D 另有兩隻果蠅的代表性軌跡，但只有兩隻、也不按決定序列排）。它的價值在黃框：那些藍綠交替、來回橫跳的果蠅，被作者解讀為學習與天生偏好在打架。**但「交替」有一個不需要學習的解釋：Y 迷宮的幾何本身。** 果蠅走到臂末端的迴轉區後必須折返，回到交會處時面對兩個選擇；若牠傾向於保持直行或傾向於固定的轉向（這正是「手性」量到的東西），決定序列就會出現週期性的樣式。論文沒有把手性的樣式從 C 裡扣掉；C 本身只畫了制約組，**而對照組的對應資料可能在未取得的圖 3—figure supplement 3（標題就是「對照（未被電）果蠅在測驗不同時段的 T~shocked~ 分布」），所以本頁不能說「論文沒有做對照組的比較」**，只能說正文沒有並列。※ 推論，本頁不裁決。
- **A 的資訊密度極高而座標軸幾乎無法辨讀。** 三欄（藍起點／綠起點／全部）× 十列（處理、偏好、學習分數、以及學習分數與偏好的四種組合），每一格是一疊隨決定數演進的密度曲線。**在正文裡它只被引用一次**，而真正承載結論的是 E。
- **E 的對照組（上排灰線）與制約組（下排黃線）形狀明顯不同：灰線隨決定數單調下降（「全部」那一欄到第 40 個決定前後才接近 0，※ 從圖判讀），黃線則維持震盪到第 50 個決定。** 震盪幅度明顯最大的是**「高學習分數 × 綠色偏好」這一欄**（不是最右邊兩欄——「高學習分數 × 藍色偏好」欄的線仍大致單調下降），與圖說「被學習與**不利**偏好兩股相反的力量所加劇」相符：不利偏好指的是偏好會被電的綠色。**每一欄都有三條線**（NL vs S、NR vs S、NL vs NR），其中 NL vs NR 是兩條都不會被電的臂互比，理應貼著 0——它在 High LS × Green bias 的制約組也震盪，這一點圖說沒有討論。**要注意 E 沒有誤差帶**，所以無法判斷震盪有多少是取樣噪音——只納入做滿 50 個決定的果蠅之後，每一格的隻數論文沒有報告（`？待查`）。
- **⚠️ E 的圖說寫 H~resid~ Start，面板與正文寫 ΔH~resid~ Start**（見第五節 9d）。

### 圖 4：模型與模擬

![Figure 4：經驗、遺傳與學習塑造個體性](../../assets/manna2026-fig4.jpg)

<small>圖片出處：Manna R, Brea J, Vasconcelos Braga GN et al. *eLife* 15:RP111235 (2026)，Figure 4。© 2026 Manna et al.，CC BY 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13626652/)。</small>

> **原圖說（Figure 4）：** Experience, genetics, and learning shape individuality. (**A**) Variation in behaviour observed across genotypes is best explained by a model that includes genetically controlled but individually random prior life experience and learning (*individuality*). (**B**) High Bayesian information criterion for models omitting variability in behaviour prior to the task, genetics, and learning demonstrate that they are necessary for close in silico recapitulation of observed individuality. (**C**) Change in individual behaviours during conditioning can be attributed to the effect of learning. Boxplots summarise the behaviours of observed, real flies and of flies simulated with and without learning. (**D**) Flies simulated under the assumption of genetic control over variability in life experience and with learning during task can faithfully reproduce observed mean task performance and individual variation in behaviour of real flies. Points are genotypes. (**E**) Genetic effect on behavioural policy projects to the entire individual behaviour space. Mean genotype policies and overlapping individual policies measured at the start and at the end of the experiment are projected on a multidimensional scaling plot. Points show genotypes and individuals. Highlighted points correspond to individuals from an outlier genotype (turquoise), two average genotypes (red and dark red), and a memory-deficient genotype (magenta). (**F**) Change from initial behavioural policy from the start until the end of the task changes more in flies that learn. Points are individuals.

**圖說中譯：** 經驗、遺傳與學習塑造個體性。(A) 跨基因型觀測到的行為差異，最適合由一個包含「受遺傳控制但個體隨機的先前生命經驗」與「學習」的模型（*individuality*）來解釋。(B) 省略了作業前行為變異、遺傳、以及學習的模型具有高的貝氏資訊準則，顯示這三者對於在電腦中緊密重現觀測到的個體性是必要的。(C) 制約期間個體行為的改變可以歸因於學習的效果。箱型圖摘要了觀測到的真實果蠅、以及在有學習與無學習兩種情形下模擬的果蠅的行為。(D) 在「生命經驗的變異受遺傳控制」且「作業期間有學習」這兩個假設下模擬的果蠅，能夠忠實重現觀測到的真實果蠅的平均作業表現與個體行為差異。點是基因型。(E) 遺傳對行為策略的效果投射到整個個體行為空間。基因型的平均策略與重疊的個體策略（在實驗開始與結束時量測）被投影到一張多維尺度圖上。點表示基因型與個體。被標示出來的點，對應於一個離群基因型（青綠）、兩個平均的基因型（紅與深紅）、以及一個記憶缺陷基因型（洋紅）的個體。(F) 從作業開始到結束，初始行為策略的改變在會學習的果蠅身上更大。點是個體。

**解讀：**

- **A 的後驗面板是這張圖最有資訊量的部分，而圖說只用一句話帶過。** 本頁逐列量了 90 列三欄的色值（白＝後驗 1、深紅＝0）：**84 列由 individuality 勝出；3 列由 no learning 完全勝出（*norpA*^EE5^、DGRP-790、DGRP-75）；3 列的後驗在兩者之間分掉（DGRP-808、DGRP-804、DGRP-21）。** 正文只寫「對某些品系看似無關」。**這份名單本身就是一個結果**：失明的 *norpA*^EE5^ 出現在「不需要學習」的那一群，看起來是一個合理的內部一致性檢核——**但這個檢核不是獨立的**：作者自己說過 *norpA*^EE5^ 可能有超出感覺缺陷的學習損傷（見 3.1 節），若是如此，牠落在那一群就不能用來驗證「看不見的果蠅不需要學習模型」。而**記憶缺陷的 *dnc*¹ 不在那一群**。
- **⚠️ A 只有三個模型，B 有四個**（A 缺 No genetics，見第五節 9e）。所以 A 與 B 不能逐欄對照著讀。
- **B 的四個點沒有誤差棒，也沒有標出數值。** 本頁以像素量測補上（見 3.6 節的表）。**關鍵的衍生量是 ΔBIC：學習約 6.1 × 10⁴、遺傳約 9.5 × 10⁴、先於作業的個體差異約 3.7 × 10⁵**，論文一個都沒算。
- **視覺陷阱：B 的 y 軸從 3.10 × 10⁶ 起跳，不從 0 起跳。** 四個點看起來「差很多」，但相對差距其實只有 10% 以內（3.096 到 3.462 × 10⁶）。BIC 的絕對值在這裡沒有意義，有意義的只有差值——而差值要自己算。
- **C 是本頁原先整格漏掉的一張。** 它把三個行為（作業表現 T~shocked~、逃離時長的對數 log(Escape duration)、手性 Handedness）各畫一組箱型圖，每組又分三個資料集（Observed 觀測、No learning 模型、Learning 模型）× 兩個處理（黃＝制約、灰＝對照），縱軸是「實驗期間的改變量」。**關鍵落差在逃離時長**：觀測資料與含學習的模型都呈現制約組往正向移動，而不會學習的模型兩組幾乎重疊（※ 從圖判讀，論文沒有給數值）；手性的落差遠小於逃離時長，三個資料集都看不出明顯差別。**這一格正是正文那句「不含學習的模型抓不到許多行為的時間動態」的具體內容**，而圖說只用一句 "can be attributed to the effect of learning" 帶過。
- **D 是四張圖裡最值得細看的一格，因為它暴露了模型的極限。** 「Observed」那一張裡，黃點（制約）明顯往左上方移動——中位數變小、標準差變大；而「Individuality」那一張裡黃灰兩群重疊得多，**往左上的位移明顯小於觀測值**；「No individuality」那一張的縱軸範圍則整體塌到約 0.05–0.10，不到觀測值（約 0.10–0.20）的一半。**也就是說，最佳模型只在方向上重現了觀測，幅度上系統性地低估。** 圖說寫的是 "faithfully reproduce"（忠實重現），這個措辭比圖上的東西強；論文也沒有給任何「重現得多好」的量化指標。**⚠️ 另外，D 的兩個座標軸是 Median 與 SD，而圖說寫的是 "mean task performance"**（見第五節 9g）——本頁依面板，所以上面說的是中位數。同樣的半幅度現象在圖 2C 的 Shapiro–Wilk 中位數上重複出現（見 3.6 節推算三）。
- **E 的「不依基因型聚集」是用肉眼看一張多維尺度投影圖得出的，沒有量化指標。** 四個被標出的基因型（圖面印出品系名：青綠＝DGRP-362、紅＝DGRP-563、深紅＝DGRP-879、洋紅＝*dnc*¹；圖說只說「一個離群基因型、兩個平均的基因型、一個記憶缺陷基因型」，沒有寫名字）的點確實散布在整張圖上，但多維尺度圖的前兩個維度解釋了多少變異，論文沒有報告（`？待查`）。**真正支持這個結論的是 3.7 節的 LSTM 分類器（3.4% vs 1.1%），而那是一個數字，不是一張圖。**
- **F 的 p = 0.003 印在圖上，而正文只寫「顯著更大」。** 從箱型圖看，對照組的中位數約 0.03、制約組約 0.05（※ 從圖判讀），制約組的箱體整體略高；**這是一個顯著但很小的效應**，而點雲在兩組都一路延伸到 1.0。引用時要連這個分布形狀一起寫，不要只寫「會學習的果蠅策略改變更大」。

---

## 相關

- [[numbers]] — 本篇貢獻了 Y 迷宮操作型制約平台的硬體與電擊參數、88 個 DGRP 品系的樣本數與作業表現、三種 ΔH~resid~ 的值、四個行為模型的參數個數與 BIC，以及本庫由圖判讀的 ΔBIC 與 Shapiro–Wilk 中位數
- 概念：[[c-operant-conditioning]]（該頁的用法表共三列。本篇是庫內**唯一自稱**操作型制約的來源，原文逐處使用 operant conditioning 並點明是正懲罰與負增強的組合；[[s-ofstad-2011-visual-place-learning]] 的涼磚作業依本庫判準也是整篇的操作型作業，但該篇沒有用這個詞；[[s-vogt-2014-shared-visual-olfactory-circuits]] 的操作版只是四套協定中的一套）、[[c-performance-index]]（本篇的 T~shocked~ 與庫內各種分數刻度不可互換）、[[c-nonassociative-learning]]
- 實體：[[e-dunce]]（本篇是該頁第三筆用法，也是第一筆視覺的、操作型的作業）、[[e-ito-shock-grid]]（本篇是庫內四篇用透明 ITO 電擊格柵的來源之一，也是唯一寫出鍍層厚度與面電阻的一篇）
- 主題：[[t-visual-learning-circuits]]、[[t-stereotypy-to-individualization]]
- 來源：[[s-hige-2015-individualized-mbon-tuning]]（神經層次的個體化，缺學習實驗；本篇是它的行為對照）、[[s-vogt-2014-shared-visual-olfactory-circuits]]（同為顏色制約、同用 ITO 格柵）、[[s-ofstad-2011-visual-place-learning]]（同為視覺場地學習，但果蠅找的是涼磚而非躲電擊）、[[s-zimmerman-2026-larval-mb-laterality]]（de Bivort 實驗室，本篇多次引用該實驗室的個體差異研究）
- 綜述：[[syn-contradictions]]（本篇新增單篇自身不一致 **8 項**與空缺 1 條）
- 待開頁面（本庫尚未建立的頁面名稱；`e-` 開頭為實體頁，`c-` 開頭為概念頁）：`e-dgrp`（Drosophila Genetic Reference Panel，本篇是庫內第一篇使用）、`e-norpa`（*norpA* 視覺傳導突變，庫內第一篇）、`c-behavioural-individuality`（行為個體性，目前只有本篇與 [[s-hige-2015-individualized-mbon-tuning]] 從不同層次碰到它，而後者量的是神經反應不是行為）、`c-residual-individuality`（殘餘個體性 H~resid~，本篇獨有）、`e-aruco-marker`、`e-y-maze-64-platform`（與本篇一對一，依開頁門檻的但書不另開頁，參數記在本頁與 [[numbers]]）

## 出處

Manna, R., Brea, J., Vasconcelos Braga, G. N., Modirshanechi, A., Tomić, I., & Jakšić, A. M. (2026). Learning is a fundamental source of individuality. *eLife*, 15, RP111235. https://doi.org/10.7554/eLife.111235

**本篇為 CC BY 授權**（Creative Commons Attribution License），圖片與 PDF 可自由使用與散布，惟須標明原作者與出處。本頁四張圖擷取自原文，依該授權重製，每張圖下方標明出處與授權。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC13626652/ 免費閱讀。依本庫政策，全文 PDF 不進 repo。
