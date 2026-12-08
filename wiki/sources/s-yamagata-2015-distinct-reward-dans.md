---
title: "Distinct dopamine neurons mediate reward signals for short- and long-term memories"
citation: "PNAS 112(2), 578–583 (2015). doi: 10.1073/pnas.1421930112 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC4299218/)"
created: 2026-12-09
updated: 2026-12-09
tags: [source, active, mb-learning, mb-memory-dynamics]
confidence: medium
---
<!-- 本機 PDF：papers/2015-Distinct%20dopamine%20neurons%20mediate%20reward%20signals%20for%20short-%20and%20long-term%20memories.pdf -->

# Distinct dopamine neurons mediate reward signals for short- and long-term memories

**一口糖裡有兩種獎賞：甜味交給一群多巴胺神經元寫短期記憶，熱量交給另一群寫長期記憶**

| 項目 | 內容 |
|---|---|
| **出處** | PNAS 112(2), 578–583 (2015). doi: 10.1073/pnas.1421930112 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC4299218/) |
| 日期 | 送審（sent for review）2014-08-19、由院士 Gerald M. Rubin 轉呈（Contributed）2014-11-20、刊期 2015-01-13（vol 112, no 2）。**PDF 本身沒有印線上先行日期**；`intake.md` 依 PubMed 的 ePub 欄登記為 2014-12-29 |
| 通訊作者 | 三位並列：**Hiromu Tanimoto（谷本拓）**，hiromut@m.tohoku.ac.jp；**Nobuhiro Yamagata（山形展廣）**，yamagata@m.tohoku.ac.jp；**Gerald M. Rubin（魯賓）**，rubing@janelia.hhmi.org |
| 作者 | 共 9 人：Nobuhiro Yamagata、Toshiharu Ichinose、**Yoshinori Aso**、Pierre-Yves Plaçais、Anja B. Friedrich、Richard J. Sima、**Thomas Preat**、**Gerald M. Rubin**、Hiromu Tanimoto。**PDF 沒有共同第一作者的註腳**（已 `grep` 過 equally／contributed equally／co-first，零命中）。與本庫有關的人：**Yoshinori Aso** 是 [[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-aso-2023-upwind-neurons]] 的第一作者；**Gerald M. Rubin** 是同一批 split-GAL4 資源的共同作者；**Thomas Preat** 是 [[s-frances-2026-sugar-sensor-ltm]]、[[s-roussel-2026-nadph-flim-metabolism]]、[[s-hsu-2026-lead-ltm]] 一系的實驗室負責人；第二作者 **Toshiharu Ichinose** 是 [[s-ichinose-2015-reward-recurrent-circuit]] 的第一作者 |
| 機構 | 四處：日本東北大學生命科學研究科（仙台 980-8577）；德國馬克斯普朗克神經生物學研究所（Martinsried 82152）；美國霍華休斯醫學研究所 Janelia Research Campus（Ashburn, VA 20147）；法國 CNRS／ESPCI-ParisTech／PSL 的「記憶系統的基因與動態」實驗室（巴黎 75005） |
| 資料庫 | **沒有。** 全文沒有資料或程式碼存放聲明（已 `grep` 過：deposit、accession、github **零命中**；available 與 database 各命中一次，分別是首頁的 "Freely available online through the PNAS open access option" 與結果節的 "screening our confocal image database"，都與資料存放無關）。本篇發表於 2015 年，早於 PNAS 要求資料可取得性聲明之前 |
| 補充資料 | SI Materials and Methods、圖 S1–S9、影片 S1–S3（正文引用處可逐一數出）。**本庫全部未取得**：PNAS 的 `suppl_file` 與 `lookup/suppl` 兩個路徑都回 HTTP 403（反機器人），Europe PMC 的 `supplementaryFiles` 端點回「PMC4299218 is not open access one」，PMC 開放取用封包查詢回 404。依規則不繞過。**受影響最大的是整節方法**——正文的 Materials and Methods 只有一段 21 行，其餘全在 SI |
| 編輯／審查 | PNAS 的 Contributed track：由作者之一的美國國家科學院院士 **Gerald M. Rubin** 轉呈。**這條路徑的審查人由轉呈的院士自己挑選**，論文沒有列出審查人姓名 |

> 與本庫有關的人：**Yoshinori Aso**、**Gerald M. Rubin**（本篇第 5 節用的 20 條 split-GAL4 驅動品系出自他們的 [[s-aso-2014-mb-architecture]] 與 [[s-aso-2014-mbon-valence]]）、**Thomas Preat**、**Toshiharu Ichinose**。
>
> **付費期刊，但本篇選用了 PNAS 的開放取用選項**（PDF 第 578 頁逐字：Freely available online through the PNAS open access option）。**這不是 CC 授權**：全文可免費閱讀，版權仍屬 PNAS。所以本庫只給全文連結、不散布 PDF；本頁的四張圖擷取自原文，以教學與評論目的引用，每張圖下方標明出處。
>
> **本篇是庫內「LTM-PAM／STM-PAM」這組切法的原始出處，而在此之前庫內有三頁、十處以上在二手轉述它。** [[e-r15a04-gal4]] 整頁內容、[[e-r48b04-gal4]] 的一列、[[e-pam-cluster]] 的陷阱 3 都明寫「庫內沒有收錄 Yamagata 2015 本身」。本頁把那個缺口補上。
>
> **也因此，本頁的首要工作不是摘要這篇，而是逐條核對庫內那些轉述與原文是否相符。** 核對結果列在第 3.9 節：四條轉述裡**兩條與原文相符、一條相符但少了一個限定條件、一條庫內寫成了「不成立」而其實只是少了時機限定**。

---

## 為什麼重要

**先交代名詞。** 蕈狀體（mushroom body, MB）是果蠅腦中把氣味和好壞經驗連起來的構造。氣味由其中的 Kenyon 細胞（Kenyon cell, KC）代表；KC 把訊號交給輸出神經元（MB output neuron, MBON），MBON 推動果蠅靠近或走開；多巴胺神經元（dopaminergic neuron, DAN）傳遞獎賞或懲罰，改變 KC→MBON 突觸的強弱（見 [[e-mushroom-body]]、[[c-kc-mbon-plasticity]]）。**PAM** 是前腦前內側群的一大群 DAN，多半傳遞獎賞（見 [[e-pam-cluster]]）。**STM** 與 **LTM** 分別是短期記憶（short-term memory）與長期記憶（long-term memory）；本篇的操作定義很窄——**訓練後立即測得的是 STM，訓練後 24 小時測得的是 LTM**，中間沒有再細分。

**本篇在研究線上的位置：它把「一次訓練就能形成長期記憶」這件事拆成兩條平行的線。** 2015 年之前的標準圖像是接力式的：訓練先寫下一筆短期記憶，這筆記憶再經過鞏固變成長期記憶。本篇給的是另一種圖像——**兩筆記憶從一開始就由不同的多巴胺神經元分別寫入，各自有各自的時間曲線，疊起來才是行為上看到的那條平坦的保留曲線**。證據的關鍵在一組雙向解離：人工活化 `R48B04-GAL4` 標到的那群 PAM，只造出短期記憶、造不出 24 小時記憶；活化 `R15A04-GAL4` 標到的那群，**當場量不到任何記憶，24 小時後卻有**。

**第二件事是獎賞本身被拆開。** 糖對果蠅至少有兩種好處：嚐起來甜，以及吃下去有熱量。[[s-burke-2012-octopamine-dopamine-reward]] 已經把「甜」這一半接到章魚胺（octopamine）上（見 [[c-octopamine-reward-signal]]、[[e-arabinose]]）。本篇把兩半各自接到 PAM 群的不同次群：甜味那一半走短期記憶的次群（而且那條驅動品系的 DNA 片段正好取自一個章魚胺受體基因），熱量那一半走長期記憶的次群，而上游是腦內偵測果糖的 Gr43a 神經元。

**第三件事是縮到一型細胞。** 作者用 20 條 split-GAL4 驅動品系做了一次行為篩選，再把每條品系在各區室的螢光強度拿去和記憶分數做相關，**指向支配 α1 格的那一型 PAM（PAM-α1）**；接著用只標它的 `MB299B` 驗證必要與充分。**本篇是「PAM-α1 傳遞長期記憶獎賞」這個結論的出處**（這一型細胞的命名與形態出自 [[s-aso-2014-mb-architecture]]）。庫內 [[e-pam-alpha1]] 列了八篇來源，多數在這個結論上往下接；但其中兩篇不是——[[s-aso-2014-mb-architecture]] 是命名與形態的出處，[[s-yamagata-2026-nachr-dan-odor-choice]] 量的是 α1 末梢的氣味反應。

**它留給庫內的最大開口，是本頁稽核出來的一個算術問題。** 作者說兩個次群的記憶曲線「相加大致等於整群 PAM 造出的記憶」（圖 1J）。本庫逐點相加後發現**每一個時間點都短少了 0.075 到 0.14 的學習指數，相對短少 17% 到 29%**（第 3.2 節）。**論文沒有把這個差算出來，但討論裡提了其中一種解釋**：「其他 PAM 群神經元也可能貢獻長期記憶的獎賞」。

---

## 論文摘要（原文與中譯）

> *Drosophila melanogaster* can acquire a stable appetitive olfactory memory when the presentation of a sugar reward and an odor are paired. However, the neuronal mechanisms by which a single training induces long-term memory are poorly understood. Here we show that two distinct subsets of dopamine neurons in the fly brain signal reward for short-term (STM) and long-term memories (LTM). One subset induces memory that decays within several hours, whereas the other induces memory that gradually develops after training. They convey reward signals to spatially segregated synaptic domains of the mushroom body (MB), a potential site for convergence. Furthermore, we identified a single type of dopamine neuron that conveys the reward signal to restricted subdomains of the mushroom body lobes and induces long-term memory. Constant appetitive memory retention after a single training session thus comprises two memory components triggered by distinct dopamine neurons.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 黑腹果蠅在糖獎賞與氣味配對呈現時，能取得穩定的食慾嗅覺記憶。然而，單次訓練誘發長期記憶的神經機制仍所知有限。本研究顯示，果蠅腦中兩群不同的多巴胺神經元，分別為短期記憶（STM）與長期記憶（LTM）傳遞獎賞訊號。其中一群誘發的記憶在數小時內衰退，另一群誘發的記憶則在訓練後逐漸形成。牠們把獎賞訊號送到蕈狀體（MB）中空間上彼此分隔的突觸區域，而蕈狀體可能正是兩者匯聚之處。此外，我們辨識出單一型的多巴胺神經元，它把獎賞訊號送到蕈狀體葉的有限次區域，並誘發長期記憶。因此，單次訓練之後穩定不變的食慾記憶保留，是由不同多巴胺神經元觸發的兩個記憶成分所構成。

---

## 科普文

### 難題：記得住一整天的記憶，是怎麼從一口糖裡長出來的

想像你在陌生的城市裡第一次吃到某家店的麵包，店門口飄著一種特別的香味。隔天你還記得那個香味代表好東西。**只吃了一次，記憶卻撐過了一整天**——這件事對果蠅也成立：讓一種氣味和糖同時出現一分鐘，果蠅第二天還會往那個氣味走。

問題是：這一整天的記憶是怎麼來的？最直覺的答案是接力——**先形成一筆「當下的」記憶，這筆記憶再慢慢變硬、變成「長久的」記憶**。這個說法在很多教科書裡是預設值，而且聽起來很自然：記憶像水泥，先倒下去再凝固。

**但如果真是接力，就會有一個可檢驗的預言：凡是能造出長久記憶的訊號，都必須先造出當下的記憶。** 本篇做的事，就是去找有沒有例外。

### 解法：把「獎賞」這個訊號拆成兩群細胞，分開按

果蠅腦中負責傳「好事發生了」的是一群多巴胺神經元，叫 PAM 群，大約上百顆，全都把末梢伸進蕈狀體——那是果蠅存放氣味記憶的地方。蕈狀體被切成十幾個「區室」（像一條長棍麵包被切成一段一段），每一段由不同的多巴胺神經元負責。

作者手上有一個方便的工具：**遙控開關**。用遺傳方法讓選定的神經元帶上一種「升溫就打開」的離子通道（dTrpA1），再把果蠅升溫，那群神經元就會被強迫活動（**升到幾度、升多久，論文正文沒有寫**，細節在本庫未取得的補充材料裡）。這等於跳過真的糖，直接告訴果蠅的腦「好事發生了」（這個作法在本庫叫 **US 替代**——US 是 unconditioned stimulus（非制約刺激），也就是制約實驗裡的那個「好事」或「壞事」本身；見 [[c-us-substitution]]）。

他們從兩條驅動品系開始。**第一條叫 `R48B04`，它標到的那群 PAM 大多在水平那幾段；第二條叫 `R15A04`，標到的那群在另外幾段，兩條只有一段（γ5）重疊。** 把氣味配上升溫，結果乾淨得出乎意料：

- 活化 `R48B04` 那群：**當場測得到記憶（分數約 0.38），隔天完全沒有**。
- 活化 `R15A04` 那群：**當場什麼都測不到（分數約 −0.02），隔天卻有（約 0.38）**。

**第二條結果就是那個例外。** 一個訊號造出了隔天的記憶，卻從來沒有造出當下的記憶。接力說要解釋這件事，就得說「水泥還沒倒就先凝固了」。作者因此把這兩群分別叫 stm-PAM（短期記憶那群）與 ltm-PAM（長期記憶那群）。

**作者接著把方向反過來驗證。** 剛才是「只按開關、不給糖」，現在改成「給真的糖、但在訓練當下關掉某一群」——用的是另一個遙控工具 shibire（升溫時讓神經元暫時交不出訊號）。結果對稱：關掉 stm-PAM，當場的記憶壞掉、隔天的記憶好好的；關掉 ltm-PAM，當場的記憶好好的、隔天的壞掉。**一邊是「夠不夠」，一邊是「少不少得了」，兩邊都指向同一組分工。**

### 為什麼會有兩群：因為糖本身就不只一種好處

為什麼獎賞要分兩群細胞來傳？作者的答案是：**因為「糖很好」這句話裡其實藏著兩件事——它嚐起來甜，而且它吃下去有熱量。**

果蠅學家有一個拆開這兩件事的現成工具：**阿拉伯糖**（arabinose）。果蠅嚐得出它是甜的，但身體代謝不了它，所以它是「甜而無熱量」。另一邊是**山梨醇**（sorbitol），不甜但有熱量。把兩者混在一起，就補回了一顆完整的糖。

用這組工具，作者得到一對對稱的結果：

- 只用阿拉伯糖訓練（只有甜）：**關掉 stm-PAM，當場的記憶壞掉；關掉 ltm-PAM，沒事。**
- 用阿拉伯糖加山梨醇訓練（甜＋熱量）：**關掉 ltm-PAM，隔天的記憶壞掉；關掉 stm-PAM，沒事。**

**所以甜味走一群、熱量走另一群。** 這裡還有一個漂亮的旁證：`R48B04` 這條驅動品系所用的那段 DNA，本來就是從一個**章魚胺受體基因**上剪下來的——而章魚胺在果蠅正是傳遞「甜」這一半獎賞的物質（庫內 [[s-burke-2012-octopamine-dopamine-reward]] 建立）。

熱量那一側的上游也找到了。果蠅吃下糖之後，血淋巴裡的果糖會很快上升，而腦中有一小群神經元專門偵測果糖，靠的是一個叫 **Gr43a** 的受體。作者在訓練當下關掉這群果糖感測器：**當場的記憶沒事，隔天的記憶壞掉**——和關掉 ltm-PAM 是同一個樣子。解剖上也對得起來：果糖感測器的末梢伸到腦的外側，**正好落在 ltm-PAM 的樹突附近，而不在 stm-PAM 附近**。

### 再縮一步：縮到大約五顆細胞

到這裡為止，「長期記憶那群」還是幾十顆細胞的集合。作者最後用一種笨但有效的辦法把它縮小：拿 **20 條**只標到少數幾型 PAM 的驅動品系，每一條都做一次「活化＋氣味」的訓練，量當場與隔天的記憶，再把每條品系在各個區室的螢光亮度和記憶分數放在一起算相關。

**結果只有一型細胞和隔天的記憶顯著相關：支配 α1 這一格的那一型，簡稱 PAM-α1。** 而和當場的記憶顯著相關的，一型也沒有——作者的解釋是短期記憶那一側由好幾型細胞共同負責，所以分不出單一型。

用只標 PAM-α1 的品系（`MB299B`，大約五顆細胞）驗證：訓練時關掉它，當場的記憶沒事、隔天的記憶壞掉；用「甜而無熱量」的阿拉伯糖訓練，關掉它沒事；用「甜＋熱量」訓練，關掉它隔天的記憶就壞。**一型細胞、五顆左右，扛起了一整天記憶的獎賞訊號。**

### 代價一：兩條曲線加起來，比整群少了四分之一

作者畫了一張很有說服力的圖（圖 1J）：三條曲線，stm-PAM 那條從高往下掉，ltm-PAM 那條從零往上爬，而整群 PAM 那條**從頭到尾是平的**。文字說明是：兩條互補的曲線「相加大致等於」整群那一條。

**本庫把三條曲線逐點相加之後，發現「大致」這兩個字擔的事比想像中多。** 在訓練剛結束、3 小時、24 小時三個時間點，兩條相加分別是 0.35、0.355、0.375，而整群 PAM 實測是 0.49、0.43、0.51。**每一點都短少了 0.075 到 0.14，相對短少 17% 到 29%。** 論文沒有把這個差算出來、也沒有畫出來，**但在討論裡留了一句**：這兩群以外的 PAM 神經元也可能貢獻長期記憶的獎賞。

差在哪裡？有幾種可能：整群 PAM 裡還有第三種不屬於這兩群的獎賞訊號（**作者在討論裡提的就是這一種**）；或者兩群同時活化時彼此加成，不是單純相加；也可能「學習指數」這種分數本來就不能當成可加的量——分開給兩個較弱的獎賞訊號時各自偏低，合起來才衝上去。**本篇的資料分不出是哪一種**，而這正是它留給後人的開口。

### 代價二：「只管長期記憶」這句話，要看是什麼時候動手

本篇的分工乾淨，但它的全部操作都發生在**訓練當下**——活化是配著氣味一起給，阻斷是在訓練那段時間關掉。庫內後來有兩篇在**訓練結束之後**才動同樣的細胞，結果就不是這個樣子了：[[s-warnecke-2026-us-re-exposure-devaluation]] 在訓練後 15 分鐘活化 `R15A04`，**1 小時的記憶也掉**；[[s-yan-2026-pam-dpm-sleep-ltm]] 在訓練後活化它，隔天的記憶反而**變差**，與本篇的「活化造出記憶」方向相反。

這不是矛盾，而是提醒：**本篇量的是「寫入的時候誰在場」，不是「這群細胞一輩子只管哪一種記憶」。** 庫內 [[e-r15a04-gal4]] 的陷阱 3 原本把這一點寫成「『只影響長期記憶』不成立」，本頁把它改寫成帶時機限定的版本。

### 最後一段：最容易被誤讀的一點

**這篇不是在說「短期記憶和長期記憶互不相干」。** 它說的是兩件比較窄的事：第一，**獎賞訊號**可以被拆成兩條平行線，分別支撐兩個時段的記憶；第二，隔天的那一筆不必經過當場那一筆才長得出來。

它沒有說的是：兩筆記憶存在哪裡、彼此有沒有互動、少了其中一筆另一筆會不會改變。作者自己在討論裡用的措辭是「多個不同品質的獎賞訊號形成互補的記憶，**而不是**單一獎賞系統先形成短期記憶、再轉換成長期記憶」——那是對一個特定接力模型的否定，不是對兩者關係的完整描述。

---

## 專業文

### 一、概述

**主要問題。** 單次氣味—糖配對就能形成 24 小時的食慾記憶，而這筆長期記憶的獎賞訊號由誰傳遞？它和短期記憶的獎賞訊號是同一個嗎？

**重要性。** 若兩者是同一個訊號，記憶階段的轉換就得發生在訊號之後（鞏固）；若是兩個訊號，階段的分化在輸入端就已經發生。這兩種架構對「鞏固」這個概念的位置完全不同。本篇以 PAM 群內部的次群分工回答，並把分工的來源追到糖的兩種屬性（甜味與營養）。

**發表當時的領域現狀（2014–2015）。** 引言把本篇放進三條線：(1) **單次訓練的 LTM**——高相關性的刺激（食物、毒物）一次就能寫下 LTM（引 Garcia et al. 1955；Alexander et al. 1984；Krashes & Waddell 2008；Colomb et al. 2009），而重複訓練誘發的 LTM 的分子機制已有相當進展（引 Pagani et al. 2009；Plaçais et al. 2012；Zhang et al. 2012；Huang et al. 2012），單次訓練那一側卻「所知有限」（引 Hirano et al. 2013）。(2) **PAM 群的異質性**——Liu et al. 2012 證明一群 PAM 的單次活化就能造出撐過 24 小時的食慾記憶；而 PAM 的結構與功能不均質，不同 DAN 切進 MB 葉的不同段（引 Tanaka et al. 2008；Aso et al. 2010、2012；Keleman et al. 2012；Riemensperger et al. 2013；Aso et al. 2014a、2014b，後兩篇即庫內 [[s-aso-2014-mb-architecture]] 與 [[s-aso-2014-mbon-valence]]）。(3) **MB 的三類 KC 在食慾記憶的不同階段各有角色**（引 Krashes et al. 2007；Trannoy et al. 2011；Cervantes-Sandoval et al. 2013；Xie et al. 2013；Huang et al. 2013）。**本篇要做的是把 (2) 的異質性與 (3) 的階段分工接起來。**

**庫內座標。** 本篇是庫內三個現役結論的出處：「R15A04 ＝ LTM-PAM、R48B04 ＝ STM-PAM、兩者只在 γ5 重疊」（[[e-r15a04-gal4]]、[[e-r48b04-gal4]]、[[e-pam-cluster]]）、「PAM-α1 是 LTM 的獎賞訊號」（[[e-pam-alpha1]]、[[s-ichinose-2015-reward-recurrent-circuit]] 的出發點）、以及「α1 與營養價值學習有關」（[[s-aso-2023-upwind-neurons]] 的引用）。

### 二、方法

```mermaid
flowchart TD
  A["果蠅<br/>飢餓處理後，差別式嗅覺制約"] --> B["訓練：氣味 A 1 分鐘 ＋ 獎賞<br/>→ 氣味 B 1 分鐘（無獎賞）"]
  B --> C1["獎賞＝真的糖<br/>2 M 蔗糖／3 M 阿拉伯糖／3 M 阿拉伯糖＋2 M 山梨醇"]
  B --> C2["獎賞＝熱活化 DAN<br/>UAS-dTrpA1，溫度與時長正文未給"]
  C1 --> D["操作：UAS-shibire^ts1^ 在訓練期間<br/>33 °C 關掉目標神經元的輸出"]
  C2 --> E["操作：驅動品系決定活化哪一群"]
  D --> F["測驗：二選一（※ 推論：T 迷宮）<br/>立即（STM）或 24 小時後（LTM）"]
  E --> F
  F --> G["學習指數 LI<br/>0 ＝ 沒學到，1 ＝ 全部的果蠅都選受訓氣味"]
  H["解剖：免疫染色 ＋ 共軛焦<br/>BrainAligner 地標式註冊到標準腦"] --> I["表現樣式比較、影像相減（in silico）"]
  J["活體鈣成像：GCaMP3<br/>以微操作器送上糖滴"] --> K["PAM 次群對三種糖的反應"]
```

**正文的 Materials and Methods 只有一段，其餘全在 SI，而 SI 本庫未取得。** 下面逐項標明來源；凡只在 SI 的參數一律寫「SI，本庫未取得」。

- **驅動品系的來源。** `R48B04` 與 `R15A04` 是從作者自己的 PAM 共軛焦影像資料庫篩出來的（正文方法第一句，引 Jenett et al. 2012）。20 條 split-GAL4 的建構與解剖分析出自 Aso et al. 2014a、2014b（庫內 [[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]）。
- **訓練程序。** 一組果蠅先聞 1 分鐘氣味並同時得到糖獎賞或熱活化，接著聞另一種氣味 1 分鐘、不給獎賞也不升溫（正文方法）。**兩種氣味是哪兩種、濃度多少、兩段之間間隔多久、果蠅性別、每組幾隻、飢餓程度怎麼定義——正文一字未提**（SI，本庫未取得）。程序本身註明依循 Liu et al. 2012、Aso et al. 2010、2012 的差別式制約。**※ 推論：測驗裝置是 T 迷宮**——正文從頭到尾沒有出現 "maze" 這個字（已 `grep` 全文，零命中），本庫是依它引用的那些協定判斷的。
- **熱活化（dTrpA1）的溫度與時長，正文一個數字都沒有給**（"thermogenetic stimulation with a temperature-sensitive cation channel dTrpA1 (35)"；細節在 SI，本庫未取得）。圖 1 的六格 dTrpA1 實驗（1B、1C、1E、1F、1H、1I）**圖上沒有溫度示意圖**（已逐格放大確認）。
- **阻斷（`shibire^ts1^`）的溫度是 33 °C，非阻斷期 25 °C**（圖 1K、1L、3A–3D、4H–4K 的時程示意圖刻度）。那張示意圖上的 **2 min 是「制約（c）到測驗（t）」的間隔，不是升溫時長**；LTM 組的對應標記是 0 與 24 hrs。
- **阻斷。** `UAS-shibire^ts1^`（引 Kitamoto 2001），在制約期間升溫關閉輸出。
- **糖。** 2 M 蔗糖、3 M 阿拉伯糖、3 M 阿拉伯糖＋2 M 山梨醇（圖 1K、1L、3A–3D、4H–4K 的圖內標籤）。**給法（乾粉或濾紙吸附）正文沒有寫**（SI，本庫未取得）。
- **統計。** 正文方法寫：多數資料不違反常態性與變異數同質性的假設，故採參數統計；**顯著偏離常態者（明指圖 3B 與圖 4I）改用無母數統計**。**檢定的名稱、事後比較的方法、有沒有做多重比較校正，正文全部沒有寫**（SI，本庫未取得；已 `grep` 過 ANOVA、Bonferroni、Tukey、Mann、Kruskal，正文零命中）。圖 4A 的相關顯著性以 bootstrap 檢定（圖說）。
- **解剖。** 免疫組織化學依 Liu et al. 2012、Aso et al. 2010、2012；主圖的共軛焦影像一律以 **BrainAligner**（引 Peng et al.）做地標式註冊到標準腦。圖 2E、2F 的 stm-／ltm-PAM 樣式是以 `R58E02-LexA` 的 GRASP 精煉過的（圖 2 圖說，細節在 Fig. S5，本庫未取得）。圖 2H、2I 的相減影像用的是平均樣式，**stm-PAM n ＝ 14 腦、ltm-PAM n ＝ 9 腦**（圖 2 圖說）。比例尺 20 μm。
- **鈣成像。** 雌蠅，`R48B04-GAL4` 或 `R15A04-GAL4` 驅動 **GCaMP3**（引 Tian et al.），製備依 Liu et al. 2012；以微操作器把一滴 2 M 蔗糖、3 M 阿拉伯糖，或 3 M 阿拉伯糖＋2 M 山梨醇（溶於礦泉水）送到塑膠板上（正文方法）。**成像的物鏡、取樣率、ROI 定義與 n 都在 SI，本庫未取得。**

### 三、結果

#### 3.1 活化兩群 PAM，分別只造出 STM 或只造出 LTM（圖 1A–1I）

`R58E02-GAL4` 標到多數具獎賞性的 PAM（正文，引 Liu et al. 2012）。熱活化配氣味後，STM 與 LTM 都造得出來（圖 1B、1C；實驗組約 0.50 與約 0.51，兩個基因型對照約 0 到 −0.16；標記分別為 `***` 與 `*`）。

`R48B04-GAL4`：STM 約 0.38（`***`），LTM 三組都落在 0 附近（`ns`）。
`R15A04-GAL4`：STM 三組都在 −0.02 到 −0.12 之間（`ns`），LTM 約 0.38（`***`）。

**作者用 `R58E02-GAL80` 檢驗「記憶是不是來自 PAM 以外的細胞」。** `R58E02-GAL80` 壓住的是 **PAM 群之內**的表現（原文逐字 "suppresses transgene expression in the PAM cluster neurons"，圖 S1）；加上它之後兩條品系誘發的記憶都消失（圖 S3A、S3B，本庫未取得），**所以記憶不可能來自這兩條品系在 PAM 以外標到的細胞**，獎賞訊號被定位到各自的 PAM 細胞上。被標到的細胞多數對酪胺酸羥化酶（TH）呈陽性（圖 S2，本庫未取得）。

**評價：這一組是全篇最強的證據**，因為它是雙重解離而非單一缺損，而且兩個方向的對照組都在圖上。**弱點在對照組的絕對值**：圖 1C 的 `R58E02/+` 是 −0.16、圖 1I 的兩個對照是 −0.17 左右，也就是**基因型對照**（同樣受完整訓練、只是缺少有功能的 dTrpA1）在 24 小時後對 CS+ 有輕微的**迴避**。論文沒有解釋這個負值從何而來。（**※ 推論**：這些對照一樣經歷「氣味配升溫」的訓練，升溫本身若略帶嫌惡性就足以造出 −0.16 到 −0.19 的負值；本篇沒有不升溫的對照，無法分辨。）

#### 3.2 兩條時間曲線互補——但相加短少了 17% 到 29%（圖 1J）

圖 1J 給三條保留曲線（n ＝ 10–19）。本庫從圖判讀（誤差約 ±0.02；下文凡出現第三位小數的值，是在 300 dpi 下對刻度定位後讀出的，仍以 ±0.02 為準）：

| 時間點 | stm-PAM（`R48B04`） | ltm-PAM（`R15A04`） | 兩者相加 | 整群 PAM（`R58E02`） | 差 |
|---|---:|---:|---:|---:|---:|
| 訓練後立即 | 0.38 | −0.03 | 0.35 | 0.49 | −0.14（−29%） |
| 約 0.5 小時 | 0.205 | 0.02 | 0.225 | （未測） | — |
| 3 小時 | 0.145 | 0.21 | 0.355 | 0.43 | −0.075（−17%） |
| 24 小時 | −0.01 | 0.385 | 0.375 | 0.51 | −0.135（−26%） |

> 逐點由圖 1J 判讀並相加（※ 從圖判讀）。`R58E02` 只有三個時間點，`R48B04` 與 `R15A04` 各四個。

**正文的句子是「complementary and sum roughly to the memory induced by activation of the PAM cluster neurons with R58E02-GAL4」。** 「roughly」承擔的是 17%–29% 的系統性短少，而且三個時間點全部同方向。**論文沒有把這個差算出來、也沒有畫出來，但它不是完全沒碰：討論第一段逐字寫 "whereas the other PAM cluster neurons may also contribute to LTM reward"，結果第 5 節也寫 β 葉的 PAM 相關係數不低，"suggesting the contributions of other cell types to the reward signal for LTM"。** 也就是下面的解釋 (a) 是作者自己提的，只是沒有連到這個加總差上。三種解釋都相容於本篇的資料：(a) `R58E02` 還涵蓋**第三類**不在這兩群裡的獎賞 DAN（**作者自己提的那一種**）；(b) 同時活化多群時有**超加成**（一起活化的效果大於各自效果相加）；(c) 反應函數在低強度區呈加速（閾值或 S 形），使兩個弱訊號分開給時各自偏低。**天花板效應解釋不了這個方向**——學習指數有上限時反應函數是凹的，整群應該**低於**兩半之和，而觀察到的是整群**高於**兩半之和（況且 0.49 離上限 1.0 並不近）。**本篇沒有做能區分這三者的實驗**，本庫登記為空缺 [[syn-contradictions]] **3.77**。

#### 3.3 真糖訓練時分別阻斷，得到對稱的缺損（圖 1K、1L）

以 `UAS-shibire^ts1^` 在 2 M 蔗糖訓練期間關閉輸出（n ＝ 11–36）：

| 基因型 | STM（圖 1K） | LTM（圖 1L） |
|---|---|---|
| `R58E02/UAS-Shi` | 0.10（`***`） | 0.05（`***`） |
| `R48B04/UAS-Shi` | **−0.05（`***`）** | 0.28（`ns`） |
| `R15A04/UAS-Shi` | 0.275（`ns`） | **0.13（`**`）** |
| 四個對照（`R58E02/+`、`R48B04/+`、`R15A04/+`、`UAS-Shi/+`） | 0.41／0.42／0.345／0.33 | 0.36／0.315／0.34／0.35 |

> 由圖 1K、1L 判讀（※ 從圖判讀）；顯著性標記照圖面。

**這是本篇的必要性證據，與 3.1 的充分性證據方向對稱。** 兩點值得注意：(1) **兩個「ns」的組其實都略低於對照**（STM 的 `R15A04` 0.275 對 0.33–0.345；LTM 的 `R48B04` 0.28 對 0.315–0.35）。所以「選擇性」是統計上的，不是數值上的歸零。(2) **`R48B04/UAS-Shi` 的 STM 是負值（−0.05）**，比單純「沒學到」更低——阻斷 stm-PAM 不只讓果蠅學不到，還讓牠略微躲開 CS+。論文沒有提這個負值。

#### 3.4 兩群的輸入與輸出在空間上分開（圖 2）

**MB 側（輸出）。** 圖 2B 的矩陣把三條品系涵蓋的 **11 個區室**（β2、β′2、β1、α1、β′1、γ5、γ4、γ3、γ2、γ1、ped）一次攤開：

- `R58E02`：11 格全有（β′1 與 γ3 標為弱表現）。
- stm-PAM：β′2、β1、γ5、γ4、γ3、γ2、γ1（**7 格**；β1、γ3、γ2、γ1 為弱表現）。
- ltm-PAM：β2、α1、β′1、γ5、ped（**5 格**）。
- **唯一的交集是 γ5**，與正文「with the exception of overlapping expression in the neurons projecting to the γ5 subdomain」相符。

**原腦側（輸入）。** 兩群的樹突也分開。**正文逐字說 stm-／ltm-PAM 的獨有樹突「分別聚在內側與外側原腦」**（"differentially clustered to the medial and lateral protocerebrum, respectively"）。圖 2H 替 stm 專屬的部分標了 **asmpr**（前上內側原腦）、**aimpr**（前下內側原腦）與 γ4；圖 2I 替 ltm 專屬的部分標了 **msmpr**（中上內側原腦）、**mslpr**（中上外側原腦）與 α1、β2。**⚠️ 這裡論文自己對不上**：圖 2 圖說明寫 msmpr ＝ middle superior**medial** protocerebrum（中上**內側**原腦），它卻被標在「外側」那一側（圖 2E–2I）。這兩張圖是影像相減（in silico）的結果，平均樣式 *n* ＝ 14（stm）與 9（ltm）。

**本庫稽核：圖 2A、2B 的三列名稱與圖 2C、2D 畫的東西不是同一回事**（C、D 只畫兩條品系 `R48B04-GAL4` 與 `R15A04-GAL4`，A、B 才是三列）。圖 2E、2F 的圖說明寫 stm-／ltm-PAM 的樣式「經 `R58E02-LexA` GRASP 精煉」。**GRASP**（GFP Reconstitution Across Synaptic Partners）把綠色螢光蛋白拆成兩半，分別放進兩群細胞，只有兩群貼得夠近時綠光才會重新亮起來；作者在這裡不是拿它看突觸，而是**拿它當交集的篩子**——只留下同時被 `R48B04`（或 `R15A04`）與 `R58E02-LexA` 標到的那部分，所以精煉後的樣式比原品系窄。圖說自己也補了一句：「在這個處理過程中，有些細胞型的表現變弱（例如 ltm-PAM 的 β′1 神經元）」。**所以 B 表裡的 stm-PAM 列並不等於 `R48B04-GAL4` 的原始表現樣式**，而兩者的差異記在 Fig. S5——本庫未取得。**庫內三頁把「R48B04 標到 β′2、β1、γ1–5」當成該品系的涵蓋範圍引用，嚴格說引用的是精煉後的 stm-PAM**（見 3.9 節）。

#### 3.5 甜味走 stm-PAM、營養走 ltm-PAM（圖 3A、3B）

用「甜而無熱量」的 3 M 阿拉伯糖訓練（n ＝ 6–18）：阻斷 stm-PAM 使 STM 掉到 0.03（`*`），阻斷 ltm-PAM 為 0.23（`ns`），三個對照 0.22／0.21／0.315（圖 3A）。
用 3 M 阿拉伯糖＋2 M 山梨醇訓練（n ＝ 11–20）：阻斷 ltm-PAM 使 LTM 掉到 0.16（`*`），阻斷 stm-PAM 為 0.33（`ns`），三個對照 0.34／0.395／0.40（圖 3B；本組依正文採無母數統計）。

**作者補的旁證是序列層次的：`R48B04` 用的那段基因組片段取自果蠅的章魚胺受體基因**（正文，引 Jenett et al. 2012），而章魚胺傳遞甜味與水的獎賞、不傳遞營養（引 Burke et al. 2012、Lin et al. 2014；庫內 [[s-burke-2012-octopamine-dopamine-reward]]）。

**評價：這一組的對照設計比庫內其他用阿拉伯糖的來源完整**——它同時有「只有甜」與「甜＋熱量」兩格，所以「缺的是熱量」與「換了糖」可以分開（見 [[e-arabinose]] 陷阱 1）。**但兩格量的記憶階段不同**（阿拉伯糖那格量 STM、混合糖那格量 LTM），所以嚴格說它證明的是「甜味足以支撐 stm-PAM 依賴的 STM」與「加上熱量之後的 LTM 依賴 ltm-PAM」，**沒有證明「阿拉伯糖造不出 LTM」——那一格（阿拉伯糖、測 24 小時）本篇沒有做**（已逐圖檢查圖 3 的四格與圖 4J、4K，無此組合）。那個前提本篇是引用來的（引 Burke & Waddell 2011；Cervantes-Sandoval & Davis 2012）。

#### 3.6 腦內果糖感測器 Gr43a 是營養那一側的上游（圖 3C–3F）

以 `Gr43a-GAL4; Cha^7.4kbp^-GAL80` 限定在腦內的 Gr43a 神經元，在 2 M 蔗糖訓練期間阻斷（n ＝ 11–20）：STM 0.375 對兩個對照 0.54 與 0.445（`ns`，圖 3C）；LTM 0.205 對 0.375 與 0.43（`*`，圖 3D）。另有一組對照在圖 S6B（本庫未取得）。

解剖上，Gr43a 神經元的投射限在外側原腦，**與 ltm-PAM 的樹突靠近（圖 3E），與 stm-PAM 不靠近（圖 3F）**；另見圖 S6C、S6D 與影片 S3（本庫未取得）。

**本庫稽核三點。** (1) **圖 3C 的 `ns` 擔了不小的數值差**：0.375 對 0.54，相對低三成；n 低到 11。所以「Gr43a 專一於 LTM」在本篇是以一個檢定力未知的陰性結果支撐的。(2) **「靠近」不是「連接」**：本篇**在 Gr43a 與 ltm-PAM 這一對之間**沒有做 GRASP、沒有電生理、沒有電顯，所以 Gr43a→ltm-PAM 是解剖上的鄰接推論（本庫登記為空缺 [[syn-contradictions]] **3.78**）。（本篇用過 GRASP，但那是拿 `R58E02-LexA` 去精煉兩條品系的表現樣式，見 3.4。）(3) 正文自己把因果鏈寫得比資料保守——"potentially upon the input of nutrition"（第 5 節），用的是 potentially。

**庫內對位：** [[s-frances-2026-sugar-sensor-ltm]]（2026）用同一個 `Cha^7.4kb^-GAL80` 組合限定腦內 Gr43a 神經元，得到同方向的結論（只傷 LTM、不傷 STM），但走的是完全不同的下游（激素 Gpa2–Gpb5 → α/β KC 的 Lgr1），**而且是在嫌惡與趨向兩種作業上**。兩篇相隔十一年、同一個入口、兩條不同的下游，本庫據此開出 [[e-gr43a-neuron]]。

#### 3.7 20 條 split-GAL4 的相關分析指向 PAM-α1（圖 4A–4F）

20 條 split-GAL4 各做一次熱活化訓練，量 STM 與 LTM。**兩者之間沒有顯著相關**（圖 4A，bootstrap 檢定，n ＝ 20；回歸線幾乎水平）——這本身是「兩條線獨立」的第三組證據。

接著把每條品系在各區室的 GFP 螢光強度對記憶分數做線性回歸（**11 個細胞型**：α1、β1、β2、β′1、β′2a、β′2m、β′2p、γ3、γ4+γ1,2,4、γ5、β2β′2a(M3)）：

- **STM：沒有任何一型顯著**（圖 4B、4D、4E 與圖 S8A）。作者在此處補了一句話，說這也暗示某些 PAM 與其輸入神經元之間的連結尚未被定義，**就像投射神經元與 Kenyon 細胞之間的連結那樣**（引 Murthy et al. 2008；Caron et al. 2013，後者即庫內 [[s-caron-2013-random-convergence]]）。
- **LTM：只有 α1 顯著（`***`，相關係數約 0.89）**（圖 4C、4D、4F 與圖 S8B）。PAM-α1 在誘發顯著 LTM 的前五條品系裡都被標到（圖 S8B，本庫未取得）。

**本庫稽核四點（這是全篇最該停下來看的一張圖）。**

1. **β1 與 β2 的相關係數不低，卻沒有顯著標記——而 β2 其實已經越過 0.05。** 圖 4D 中 β1 的 24 小時係數約 0.43、β2 約 0.45，正文寫它們「also appeared to be correlated with LTM」，**圖上卻只有 α1 標星號**。以 *n* ＝ 20 的 Pearson 參數式推算（本庫重算）：*r* ＝ 0.43 → 未校正雙尾 *p* ＝ 0.058，*r* ＝ 0.45 → *p* ＝ 0.046，**也就是 β2 在未校正下是名目顯著的，圖上卻沒有星號**。（**限定**：圖 4A 的顯著性論文明寫用 bootstrap，E、F 兩格的 *P* 怎麼算正文沒有寫，所以本庫的參數式推算只是量級參考。）而 11 個細胞型 × 2 個時間點等於 22 次檢定，**正文沒有提到任何多重比較校正**（已 `grep` 過 correct、Bonferroni、false discovery，正文零命中）。
2. **β1 的兩個係數一樣大，解讀卻不同。** 圖 4D 中 β1 的 2 分鐘係數也是約 0.43，與 24 小時幾乎相同。正文把 LTM 那一半寫成「似乎也相關」，而把 STM 那一半併進「沒有任何一型與 STM 顯著相關」。**同一個數值，兩種敘述。**
3. **α1 的相關高度依賴一個高槓桿點**（**高槓桿點**＝在自變數上離其他資料點很遠的一個點；回歸線會被它強力拉動，去掉它之後相關常常大幅改變）。 圖 4C 中最右邊那一點（LTM ≈ 0.72，GAL4 表現量 ≈ 45）單獨拉開了整條回歸線的 x 範圍；其餘 19 點集中在 LTM −0.15 到 0.32 之間。**移除該點之後相關還剩多少，論文沒有報告**（※ 推論：依圖 4C 的點分布，判斷為單點槓桿；本庫沒有原始數值，無法重算）。
4. **圖 4E、4F 的色標上限是 log P ＝ −4，也就是被截斷。** 若 α1 的 r 真為 0.89、n ＝ 20，p 約 10⁻⁷ 量級（本庫推算），遠小於色標能表示的下限。**所以 F 圖的深藍只說明「≤ 10⁻⁴」，不能據以比較各格之間的強弱。**

另外：**圖 4B、4C 把 GAL4 表現量放在 y 軸、學習指數放在 x 軸。** 相關係數不受軸向影響，但「以表現量預測記憶」這個敘述方向與圖面相反，讀圖時容易把因果看反。

#### 3.8 MB299B：PAM-α1 的必要性與充分性（圖 4G–4K）

`MB299B` 標到的 PAM-α1 **約五顆細胞**，具 ltm-PAM 特徵的外側樹突（正文與圖 4G）。訓練期間阻斷（n ＝ 6–12）：

| 訓練用的糖 | 讀數 | `MB299B/+` | `MB299B/UAS-Shi` | `UAS-Shi/+` | 標記 |
|---|---|---:|---:|---:|---|
| 2 M 蔗糖 | STM（圖 4H） | 0.31 | 0.33 | 0.35 | `ns` |
| 2 M 蔗糖 | LTM（圖 4I） | 0.315 | **0.065** | 0.44 | `**`（無母數） |
| 3 M 阿拉伯糖 | STM（圖 4J） | 0.155 | 0.12 | 0.165 | `ns` |
| 3 M 阿拉伯糖＋2 M 山梨醇 | LTM（圖 4K） | 0.30 | **0.057** | 0.37 | `*` |

> 由圖 4H–4K 判讀（※ 從圖判讀）。

充分性由圖 S9 的熱活化實驗提供（本庫未取得）。**所以「充分」這一半在庫內無法核對**——正文只寫 "thermoactivation of MB299B in starved flies revealed sufficiency of these neurons for LTM"，沒有給數值。

**本庫稽核：圖 4I 的兩個對照相差 0.125（0.315 對 0.44），而實驗組是 0.065。** 若以較低的那個對照為基準，缺損幅度是 79%；以較高的為基準是 85%。論文沒有報告這個對照間差異，也沒有說明它是否顯著。**在只有三根柱子的設計裡，兩個對照彼此差四成是值得標註的。**

#### 3.9 本頁的核心工作：逐條核對庫內對本篇的四項轉述

| 庫內的轉述 | 出處頁 | 對照原文的結果 |
|---|---|---|
| 「`R15A04` 標到的 LTM-PAM 末梢在 β2、α1、β′1、γ5 與柄」 | [[e-r15a04-gal4]]、[[e-pam-cluster]]（均轉自 [[s-yan-2026-pam-dpm-sleep-ltm]]） | **相符**。圖 2B 的 ltm-PAM 列正是這五格 |
| 「`R48B04` 標到的 STM-PAM 末梢在 β′2、β1、γ1–5」 | [[e-r48b04-gal4]]、[[e-pam-cluster]] | **相符**，但要加限定：圖 2B 的 stm-PAM 列是**以 `R58E02-LexA` GRASP 精煉後**的樣式，不是 `R48B04-GAL4` 的原始表現（見 3.4）。另外該列有四格標為弱表現 |
| 「兩者只在 γ5 重疊」 | [[e-r15a04-gal4]]、[[e-r48b04-gal4]]、[[e-pam-cluster]] | **相符**。正文與圖 2B 一致 |
| 「`R15A04` 只影響長期記憶」這個名稱暗示 | [[e-r15a04-gal4]] 陷阱 3 曾寫「不成立」 | **要改寫**。本篇的全部操作都在**訓練當下**，在這個時機上它確實只影響 LTM（圖 1H、1K）；庫內推翻它的兩筆（[[s-warnecke-2026-us-re-exposure-devaluation]]、[[s-yan-2026-pam-dpm-sleep-ltm]]）都是**訓練之後**才操作。原句少了時機這個限定 |

**第四列是本頁對庫內的更正**，已同步到 [[e-r15a04-gal4]] 與 [[syn-changelog]]。

### 四、討論

**主張一：觀察到的食慾記憶是兩個成分的合成，而不是一個成分的轉換。** 證據是雙向解離（3.1、3.3）加上互補的時間曲線（3.2）。**強度：強。** 這是本篇最站得住的主張，因為它同時有充分性與必要性、而且兩個方向的對照都在圖上。**但 3.2 的加總短少 17%–29% 說明「合成」的算式本篇沒有寫對**，作者用「roughly」帶過。

**主張二：兩個次群分別代表糖的甜味與營養。** 證據是阿拉伯糖與阿拉伯糖＋山梨醇的雙向對照（3.5）、`R48B04` 片段的基因來源，以及 Gr43a 的阻斷（3.6）。**強度：中等偏強，但有一個缺格。** 缺的是「阿拉伯糖訓練、測 24 小時」那一組——本篇沒做，而「阿拉伯糖只造 STM」是引用來的前提。

**主張三：PAM-α1 是 LTM 獎賞訊號的必要成分，而 STM 由多型細胞共同負責。** 前半由 `MB299B` 的阻斷與活化支撐（3.8），後半由「沒有任何一型與 STM 顯著相關」支撐（3.7）。**強度：前半強、後半弱。** 後半是一個陰性結果，而本篇沒有做檢定力分析，也沒有在圖面上標出各型的信賴區間；作者自己也承認它同時相容於另一種解釋——「有些 PAM 與其輸入神經元的連結尚未定義」（正文第 4 節）。

**主張四：與海兔（*Aplysia*）的對照顯示果蠅的獎賞編碼更細緻。** 作者引 Emptage & Carew 1993（文獻 46）、Martin et al. 1997（47）、Wright et al. 1995（48）：海兔足神經節與胸膜神經節的感覺神經元以不同模式接受血清素，分別誘發短期與長期敏感化，而兩個神經節由**同一顆**可辨識的血清素神經元支配，所以尾部電擊很可能是用同一顆細胞獨立誘發兩種形式；果蠅用的則是兩群不同的細胞。**強度：這是文獻比較，不是本篇的資料**；而且兩個系統的行為範式（敏感化 vs 聯結式制約）不同，可比性有限。

**主張五：獎賞的「意圖」隨時間由適口性轉向熱量。** 作者把本篇的時間曲線與取食選擇（引 Stafford et al. 2012，文獻 58：果蠅先依甜味選糖，之後才改依熱量）、乙醇先嫌惡後獎賞（引 Kaun et al. 2011，文獻 51）並列，提出一個普遍設計原則。**強度：弱，屬於推測。** 本篇沒有在同一批果蠅上同時量取食選擇與記憶。

**主張六：ltm-PAM 誘發的記憶「逐漸發展」反映的是轉錄／轉譯所需的時間。** 作者引 CRTC–CREB 一系（Hirano et al. 2013 等）。**強度：弱。本篇沒有做任何分子操作或量測**（已 `grep` 過 CREB、CRTC、transcription、translation、cycloheximide，只出現在討論的引用句）。

### 五、問題與限制

1. **SI 全部未取得，所以方法層面幾乎無法核對。** 氣味種類與濃度、果蠅性別與年齡、每組隻數、飢餓程度、糖的給法、成像參數、統計檢定的名稱與事後比較——這些全在 SI。**本頁所有的「論文沒說」都只限於正文與圖說。**
2. **統計方法不明，而本篇有九處關鍵的 `ns`**（逐圖清點：圖 1F、1H、1K、1L、3A、3B、3C、4H、4J）。**沒有一個陰性結果附上檢定力分析或效應量下界**，而其中兩個（圖 1K 的 `R15A04` 0.275 對 0.33–0.345、圖 3C 的 0.375 對 0.54）的數值差並不小。
3. **多重比較未交代。** 圖 4D 的 22 次相關檢定、圖 1K/L 的七組比較、圖 3A/3B 的五組比較，正文都沒有提校正（見 3.7）。
4. **「阿拉伯糖造不出 LTM」是引用的前提，不是本篇的資料。** 本篇沒有做「阿拉伯糖訓練、測 24 小時」那一格（見 3.5）。
5. **Gr43a 與 ltm-PAM 的關係只有「鄰近」。** 這一對之間沒有 GRASP、沒有電生理、沒有連結體（見 3.6；本篇的 GRASP 用在精煉品系表現樣式，不是用在這一對）。
6. **鈣成像那一段是陰性的，而且沒有進入任何結論。** 正文寫：阿拉伯糖在 PAM 的表現與蔗糖相似（圖 S7A–S7D，本庫未取得），只是強度較低、蔗糖的 off 反應較明顯，**「兩個次群的反應輪廓沒有明顯差異」**。也就是說，**作者的行為分工在生理層次沒有被對應的訊號差異支持**；作者的說法是「糖反應廣泛分布於 PAM 次群之外，並不令人意外」（引 Boto et al. 2014）。**本庫的看法是這一段該被看得更重**：全篇唯一一次直接量兩群細胞的活動，結果是兩群分不出來。
7. **`R58E02` 本身涵蓋多少、是否完整，本篇沒有定量。** 正文只寫「標到多數具獎賞性的 PAM」。庫內對這條品系的涵蓋範圍已有一條未裁決矛盾（[[syn-contradictions]] 1.5）。
8. **⚠️ 單篇自身不一致共四項**（2026-12-09 驗收輪由 1 項增為 4 項）。依本庫規則，單一來源自身的不一致只記錄、不需裁決（見 [[syn-contradictions]] 第二節）。
   (a) **圖 2 圖說為原腦分區命名引用了文獻 27**（Lammel et al. 2014，哺乳類中腦多巴胺綜述），而該表中果蠅腦區命名的來源是文獻 28（Tanaka et al. 2008）。
   (b) **同一個相關分析在圖 4C 標 `**`、在圖 4D 標 `***`。** 兩格畫的都是 PAM-α1 的 GAL4 表現量對 LTM 的相關（已放大逐格確認星號個數）。
   (c) **圖 4 圖說的星號圖例不完整**：只定義 `**P < 0.01; ns, not significant`，而圖面上 D 用了 `***`、K 用了 `*`。
   (d) **正文把 ltm-PAM 的獨有樹突歸到「外側原腦」，而圖 2 圖說自己把其中一個分區 msmpr 定義為 middle superior*medial*（中上內側）。**
9. **本頁稽核出來、論文自己沒有處理的問題：兩條曲線相加比整群少 17%–29%（3.2）。** 這個差在三個時間點上同方向、同量級，而論文在圖 1J 那一句用一個副詞（roughly）略過。**它正好是「還有沒有第三條獎賞線」這個問題的入口**——而作者在討論裡其實提了同一個方向（"the other PAM cluster neurons may also contribute to LTM reward"），只是沒有回頭把它與圖 1J 的加總差連起來，也沒有做實驗去分。

### 六、未來

**作者自陳的方向。** 比較不同獎賞刺激（乙醇、水）的神經表徵；理解 MB 如何把不同的多巴胺輸入算成趨近行為。

**本庫關注的後續。** 這篇留下的三個開口，庫內各有不同的接手程度：

- **α1 的迴圈。** [[s-ichinose-2015-reward-recurrent-circuit]]（同年、同實驗室、第二作者為本篇第二作者）直接從本篇的結論出發，問 PAM-α1 的上游是誰，答出 MBON-α1→PAM-α1 的正回饋迴圈（見 [[t-mbon-dan-feedback]]）。**這是庫內對本篇接得最緊的一篇。**
- **營養感測那一側。** [[s-frances-2026-sugar-sensor-ltm]] 十一年後用同一個 Gr43a 入口，接到完全不同的下游（激素 → α/β KC）。**兩篇之間缺的是「Gr43a → ltm-PAM」這一段有沒有功能連結**，庫內沒有來源做過。
- **操作時機的差異。** [[s-warnecke-2026-us-re-exposure-devaluation]] 與 [[s-yan-2026-pam-dpm-sleep-ltm]] 都在訓練**之後**操作同一條品系，得到與本篇不同方向的結果（見 3.9 第四列）。**「同一群細胞在寫入期與鞏固期做的事不同」目前在庫內只有並列，沒有一篇在同一套實驗裡比較過兩個時機。**

**尚未被回答的。** (a) 圖 1J 的加總差值從哪裡來；(b) 兩個次群同時活化時會不會互相影響；(c) 本篇的 LTM 是不是蛋白質合成依賴的那一種（本篇沒有做 CXM 或 `radish` 的檢驗，而庫內 [[e-cycloheximide]] 已有四篇來源的對照可比）。

---

## 圖

### 圖 1：兩群多巴胺神經元各自獨立誘發食慾短期與長期記憶

![Figure 1：兩群 PAM 分別誘發短期與長期記憶](../../assets/yamagata2015-fig1.jpg)

<small>圖片出處：Yamagata N, Ichinose T, Aso Y, et al. *PNAS* 112(2):578–583 (2015)，Figure 1。© 2015 National Academy of Sciences 教學引用（PNAS open access option，非 CC 授權）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4299218/)。</small>

> **原圖說（Fig. 1）：** Two dopamine subsets induce appetitive STM and LTM independently. (*A*) Expression pattern of *R58E02-GAL4* shown in a standardized brain. (*B* and *C*) Thermoactivation with *58E02-GAL4* tested immediately (*B*) or 24 h later (*C*). LI, learning index; STM, short-term memory; LTM, long-term memory; *n* = 10–12. (*D*) Expression pattern of *R48B04-GAL4* shown in a standardized brain. (*E* and *F*) Thermoactivation with *48B04-GAL4* tested immediately (*E*) or 24 h later (*F*). *n* = 12. (*G*) Expression pattern of *R15A04-GAL4* shown in a standardized brain. (*H* and *I*) Thermoactivation with *15A04-GAL4* tested immediately (*H*) or 24 h later (*I*). *n* = 12. (*J*) Retention of induced memory. *n* = 10–19. (*K* and *L*) Blockade of the PAM neurons in *R58E02-GAL4*, *stm-PAM-GAL4* (*R48B04-GAL4*), and *ltm-PAM-GAL4* (*R15A04-GAL4*) with *UAS-shi^ts1^* during memory acquisition with sucrose tested immediately (*K*) or 24 h later (*L*). *n* = 11–36. c, conditioning; t, training. Results are means ± SEM. \**P* < 0.05, \*\**P* < 0.01, \*\*\**P* < 0.001; ns, not significant.

**圖說中譯：** 兩個多巴胺次群各自獨立誘發食慾短期與長期記憶。(*A*) `R58E02-GAL4` 在標準腦上的表現樣式。(*B*、*C*) 以 `58E02-GAL4` 熱活化後立即（*B*）或 24 小時後（*C*）測驗；LI ＝ 學習指數，STM ＝ 短期記憶，LTM ＝ 長期記憶；*n* ＝ 10–12。(*D*) `R48B04-GAL4` 的表現樣式。(*E*、*F*) 以 `48B04-GAL4` 熱活化後立即（*E*）或 24 小時後（*F*）測驗；*n* ＝ 12。(*G*) `R15A04-GAL4` 的表現樣式。(*H*、*I*) 以 `15A04-GAL4` 熱活化後立即（*H*）或 24 小時後（*I*）測驗；*n* ＝ 12。(*J*) 誘發記憶的保留。*n* ＝ 10–19。(*K*、*L*) 在蔗糖獲取記憶期間，以 `UAS-shi^ts1^` 阻斷 `R58E02-GAL4`、stm-PAM-GAL4（`R48B04-GAL4`）與 ltm-PAM-GAL4（`R15A04-GAL4`）的 PAM 神經元，立即（*K*）或 24 小時後（*L*）測驗；*n* ＝ 11–36。c ＝ 制約，t ＝ 訓練。結果為平均值 ± 標準誤。

**解讀：**

- **這張圖真正該看的是 H 與 I 的那一對，而不是作者強調的互補性。** H 的三根柱子全在零線以下（−0.02 到 −0.12，`ns`），I 的實驗組是 0.38（`***`）。**一個訓練程序在當下量不到任何記憶，24 小時後卻量得到**——這是「長期記憶不必經過短期記憶」最直接的單張證據，而且它不依賴任何加總或相關分析。
- **B 與 C 的對照組不對稱，論文沒提。** C 圖的 `R58E02/+` 是 −0.16，而 B 圖的同一基因型在 0 附近。也就是**基因型對照**在 24 小時後對受訓氣味有輕微迴避。同樣的負值也出現在 I 圖的兩個對照（約 −0.17）。**這使得 C 與 I 的「顯著」有一部分來自對照組往下走，而不只是實驗組往上走。**（※ 從圖判讀）
- **K 圖的 `R48B04/UAS-Shi` 是 −0.05，不是 0。** 阻斷 stm-PAM 之後，果蠅不只沒學到，還略微躲開 CS+。這在「只是缺損」的框架裡解釋不了；論文沒有討論。
- **J 圖的加總差是本篇最大的未處理問題**（見 3.2 的表）。視覺上三條曲線的「互補」很有說服力，但互補指的是形狀，不是數量——**藍線始終在另外兩條之和的上方**。
- **視覺陷阱：J 圖的 x 軸不等距。** 0 到 3 小時之間有四個資料點擠在最左邊（含一個約 0.5 小時的點），3 到 24 小時之間一個點也沒有。所以「ltm-PAM 的記憶逐漸發展」這條上升線，在 3 到 24 小時之間完全是直線內插，**沒有任何中間時間點的資料**。
- **K 與 L 的圖例配色需要對著柱子數**：七根柱子依序是實驗、對照、實驗、對照、實驗、對照、共同對照（`UAS-Shi/+`），而圖例分兩欄排列，左欄是三個實驗組加共同對照、右欄是三個品系對照。**不照這個順序讀，很容易把 `ns` 標在哪一組認錯。**

### 圖 2：兩群的輸出區室與輸入樹突都互補

![Figure 2：stm-PAM 與 ltm-PAM 的互補表現樣式](../../assets/yamagata2015-fig2.jpg)

<small>圖片出處：Yamagata N, Ichinose T, Aso Y, et al. *PNAS* 112(2):578–583 (2015)，Figure 2。© 2015 National Academy of Sciences 教學引用（PNAS open access option，非 CC 授權）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4299218/)。</small>

> **原圖說（Fig. 2）：** Complementary expression patterns of stm- and ltm-PAM neurons. (*A*) Schematic drawings of expression patterns of *R58E02-GAL4*, stm-PAM, and ltm-PAM neurons (Fig. S5) in the MB. (*B*) The MB subdomains innervated by the three lines. Dark blue in *R58E02* and dark magenta in stm-PAM indicates weak GFP expression. (*C* and *D*) Expression patterns of *R48B04-GAL4* (magenta) and *R15A04-GAL4* (green) neurons visualized in different MB subdomains of a standardized brain. Outline, MB. (*E* and *F*) Stm-PAM (magenta) and ltm-PAM (green) neurons visualized in a standardized brain at different protocerebrum regions. The *R48B04-GAL4* and *R15A04-GAL4* expression patterns were refined with *R58E02-LexA* GRASP (Fig. S5). In the course of this processing, expression pattern of some cell types got weaker (e.g., β′1 neurons in the ltm-PAM). (*G*) Schematic drawing of innervation areas by the two PAM groups in the protocerebrum. (*H* and *I*) Image subtraction of ltm-PAM from stm-PAM (*H*) and stm-PAM from ltm-PAM (*I*). To improve the signal-to-noise ratio of the signals, averaged expression patterns (*n* = 14 for stm-PAM, 9 for ltm-PAM) are used. (Scale bars, 20 μm.) Aimpr, anterior inferiormedial protocerebrum; asmpr, anterior superiormedial protocerebrum; mslpr, middle superiorlateral protocerebrum; and msmpr, middle superiormedial protocerebrum (27).

**圖說中譯：** stm-PAM 與 ltm-PAM 神經元的互補表現樣式。(*A*) `R58E02-GAL4`、stm-PAM 與 ltm-PAM 神經元在蕈狀體的表現樣式示意圖（見圖 S5）。(*B*) 三條品系所支配的蕈狀體次區域；`R58E02` 中的深藍與 stm-PAM 中的深洋紅表示 GFP 表現較弱。(*C*、*D*) `R48B04-GAL4`（洋紅）與 `R15A04-GAL4`（綠）神經元在標準腦不同蕈狀體次區域的表現樣式；外框為蕈狀體。(*E*、*F*) stm-PAM（洋紅）與 ltm-PAM（綠）神經元在標準腦不同原腦區域的呈現；`R48B04-GAL4` 與 `R15A04-GAL4` 的表現樣式以 `R58E02-LexA` GRASP 精煉（見圖 S5）；在此處理過程中，部分細胞型的表現變弱（例如 ltm-PAM 中的 β′1 神經元）。(*G*) 兩個 PAM 群在原腦支配區域的示意圖。(*H*、*I*) 以 stm-PAM 減去 ltm-PAM（*H*）與以 ltm-PAM 減去 stm-PAM（*I*）的影像相減；為提高訊噪比，使用平均後的表現樣式（stm-PAM *n* ＝ 14，ltm-PAM *n* ＝ 9）。比例尺 20 μm。aimpr ＝ 前下內側原腦，asmpr ＝ 前上內側原腦，mslpr ＝ 中上外側原腦，msmpr ＝ 中上內側原腦（原圖說在此處附文獻 27）。

**解讀：**

- **B 這張 3 × 11 的矩陣是全篇被引用最多、也最常被引錯的一格。** 它一次給出三條品系的區室涵蓋，而庫內三頁的轉述都來自它。**但它的第二、三列掛的是 stm-PAM／ltm-PAM 這兩個精煉後的標籤，不是 `R48B04-GAL4`／`R15A04-GAL4` 的原始表現**（E、F 的圖說寫明精煉步驟會讓某些細胞型變弱）。圖說同時寫 "The MB subdomains innervated by the three lines"，**所以同一張圖說裡「三條品系」與「精煉後的樣式」被當成同一回事**，而兩者的差異在 Fig. S5——本庫未取得。
- **弱表現的格子只用深色標示，沒有定量。** stm-PAM 的 β1、γ3、γ2、γ1 四格與 `R58E02` 的 β′1、γ3 兩格都是深色（弱）。**所以「stm-PAM 涵蓋七格」這句話裡，有四格是弱的。** 庫內轉述「β′2、β1、γ1–5」時沒有帶上這個強弱差別。
- **A 圖的細胞體示意圖洩漏了一件正文沒寫的事：兩個次群加起來不等於 `R58E02`。** 三張示意圖的細胞體團中，`R58E02` 幾乎全部上色，stm-PAM 與 ltm-PAM 各有相當比例畫成灰色（未標到）。**兩張圖的灰點加起來多於 `R58E02` 的灰點，意味著有些細胞兩條品系都標不到**——這與 3.2 的加總短少方向一致。（※ 推論：示意圖不保證按實際顆數繪製，本庫未逐點計數；正文沒有給三條品系的細胞數。）
- **H、I 的相減影像用的是平均樣式，n 不同（14 對 9）。** 兩張圖的色階各自獨立（各有自己的 min–max 標尺），**所以 H 的亮度和 I 的亮度不可互相比較**，只能各自看分布。
- **⚠️ 論文自身不一致：圖說替原腦分區的命名引用了一篇哺乳類論文。** 圖 2 圖說的最後一句在四個原腦縮寫（aimpr、asmpr、mslpr、msmpr）之後附上文獻 27，而文獻 27 是 Lammel, Lim & Malenka (2014) *Neuropharmacology* 「Reward and aversion in a heterogeneous midbrain dopamine system」——**一篇關於哺乳類中腦多巴胺的綜述，與果蠅原腦的分區命名無關**。同一份參考文獻表裡，果蠅腦區與蕈狀體命名的來源是文獻 28（Tanaka, Tanimoto & Ito 2008）。本庫判定為引用編號錯置（單篇自身不一致，不需裁決）。
- **C 與 D 證明了重疊只在 γ5，但那是兩張不同深度的切面。** C 顯示 γ3、γ4、γ5 與 β′1，D 顯示 β2、β′2、α1。**完整的共定位判斷需要整個立體影像**，而正文把它放在影片 S1、S2（本庫未取得）。

### 圖 3：甜味與營養分別走兩群，而營養的上游是腦內果糖感測器

![Figure 3：甜味與營養兩種增強屬性的分流處理](../../assets/yamagata2015-fig3.jpg)

<small>圖片出處：Yamagata N, Ichinose T, Aso Y, et al. *PNAS* 112(2):578–583 (2015)，Figure 3。© 2015 National Academy of Sciences 教學引用（PNAS open access option，非 CC 授權）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4299218/)。</small>

> **原圖說（Fig. 3）：** Differential processing of reinforcing properties of sugar sweetness and nutrition. (*A*) Blocking stm-PAM but not ltm-PAM neurons during conditioning with arabinose significantly impairs appetitive STM. *n* = 6–18. (*B*) Blocking ltm-PAM but not stm-PAM neurons during conditioning with arabinose supplemented with sorbitol significantly impairs appetitive LTM. *n* = 11–20. c, conditioning; t, training. (*C* and *D*) Blockade of *Gr43a*; *Cha^7.4kbp^-GAL80* neurons during memory acquisition with sucrose tested immediately (*C*) or 24 h later (*D*). *n* = 11–20. (*E* and *F*) Overlapped expression patterns of *Gr43a*; *Cha^7.4kbp^-GAL80* neurons (yellow) with ltm-PAM neurons (green, *E*) but not with stm-PAM neurons (magenta, *F*) in the standardized brain. (Scale bars, 20 μm.) Results are means ± SEM. \**P* < 0.05; ns, not significant.

**圖說中譯：** 糖的甜味與營養兩種增強屬性的分流處理。(*A*) 以阿拉伯糖制約期間阻斷 stm-PAM 而非 ltm-PAM 神經元，顯著損害食慾短期記憶；*n* ＝ 6–18。(*B*) 以阿拉伯糖加山梨醇制約期間阻斷 ltm-PAM 而非 stm-PAM 神經元，顯著損害食慾長期記憶；*n* ＝ 11–20。c ＝ 制約，t ＝ 訓練。(*C*、*D*) 以蔗糖獲取記憶期間阻斷 `Gr43a`; `Cha^7.4kbp^-GAL80` 神經元，立即（*C*）或 24 小時後（*D*）測驗；*n* ＝ 11–20。(*E*、*F*) 標準腦中 `Gr43a`; `Cha^7.4kbp^-GAL80` 神經元（黃）與 ltm-PAM 神經元（綠，*E*）的表現樣式重疊，而與 stm-PAM 神經元（洋紅，*F*）不重疊。比例尺 20 μm。結果為平均值 ± 標準誤。

**解讀：**

- **A 與 B 不是同一個實驗的兩半，而是兩個不同作業的各一半。** A 用「只有甜」的糖量 STM，B 用「甜＋熱量」的糖量 LTM。**本篇沒有做 A 的 24 小時版本，也沒有做 B 的立即版本**（逐圖確認圖 3 四格與圖 4J、4K 的六種組合後）。所以這一對圖證明的是「甜味足以支撐 stm-PAM 依賴的 STM」與「有熱量時的 LTM 依賴 ltm-PAM」，**不是一張 2 × 2 的完整解離表**。
- **C 圖的 `ns` 是本篇最值得追問的陰性結果。** 實驗組 0.375，兩個對照 0.54 與 0.445——相對低了 16% 到 31%，而 *n* 只有 11–20。**「Gr43a 專一於 LTM」這個結論，有一半建立在這個陰性結果上。** 論文沒有報告效應量或檢定力。
- **E、F 只支持「鄰近」，不支持「連接」。** 圖上黃色（Gr43a）與綠色（ltm-PAM）在外側原腦彼此靠近但主體分離；洋紅（stm-PAM）則在另一側。**判斷兩群細胞有沒有突觸需要 GRASP、電生理或電顯，本篇在這一對細胞之間一樣都沒有做**（該篇的 GRASP 用在別處，見 3.4）。正文用的字是 "in close proximity"，討論裡用的是 "potentially upon the input of nutrition"——論文自己是保留的，而庫內先前引用時（[[s-aso-2023-upwind-neurons]]「α1 與營養價值學習有關」）把這條鏈寫得比原文緊。
- **A 圖的 `R15A04/UAS-Shi` 誤差棒特別長**（約 0.14 到 0.32），而該組正是陰性結論所在；*n* 的下限是 6。**陰性結果落在樣本最小、變異最大的那一組**，這一點圖說沒有提（圖說只給 6–18 的範圍，不給逐組的 *n*）。
- **C、D 的縱軸範圍（0 到 0.8）與 A、B（−0.1 到 0.5）不同。** 同一張圖裡四格柱狀圖的縱軸不一致，視覺上 C、D 的柱子看起來比 A、B 矮，實際分數反而高。

### 圖 4：篩選收斂到 PAM-α1，並以 MB299B 驗證

![Figure 4：PAM-α1 對食慾長期記憶是必要且充分的](../../assets/yamagata2015-fig4.jpg)

<small>圖片出處：Yamagata N, Ichinose T, Aso Y, et al. *PNAS* 112(2):578–583 (2015)，Figure 4。© 2015 National Academy of Sciences 教學引用（PNAS open access option，非 CC 授權）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4299218/)。</small>

> **原圖說（Fig. 4）：** PAM-α1 neurons are necessary and sufficient for appetitive LTM formation. (*A*) Correlation of STM and LTM scores. For each SplitGAL4 line, LTM score induced by thermoactivation is plotted against STM score. Linear regression is overlaid. Significance of the correlation was tested by bootstrap, revealing no association between STM and LTM (*n* = 20). (*B* and *C*) GAL4 expression levels in each PAM cell type plotted against learning indices of appetitive STM (*B*) or LTM (*C*) of all 20 SplitGAL4 lines. Different colors and markers indicate different cell types. Linear regression is shown together for PAM-α1, which marked significant positive association with LTM (*C*). (*D*) Correlation coefficient of GAL4 expression level versus STM and LTM in each cell type. (*E* and *F*) Color map of logarithm of *P* values calculated from correlation analyses of GAL4 expression and learning indices of STM (*E*) or LTM (*F*). (*G*) Expression pattern of *MB299B-GAL4* shown in a standardized brain. (Scale bar, 20 μm.) (*H* and *I*) Blockade of the PAM-α1 neurons by *MB299B-GAL4* during memory acquisition with sucrose tested immediately (*H*) or 24 h later (*I*). *n* = 6–12. c, conditioning; t, training. Results with error bars are means ± SEM. \*\**P* < 0.01; ns, not significant. (*J* and *K*) Blockade of the PAM-α1 neurons has no significant effects during acquisition of arabinose memory tested immediately (*J*) but impairs formation of 24-h memory induced by arabinose supplemented with sorbitol (*K*). (*L*) Model of a reward circuit in the fly brain. Reinforcement properties of sugar sweetness and nutrition are independently conveyed by octopamine or Gr43a neurons to distinct subclusters of the PAM cluster. The stm-PAM neurons collectively mediate reinforcement signal of STM. In contrast, the reinforcement signal of LTM is mainly conveyed by the PAM-α1 neurons.

**圖說中譯：** PAM-α1 神經元對食慾長期記憶的形成是必要且充分的。(*A*) STM 與 LTM 分數的相關；每一條 split-GAL4 品系以熱活化誘發的 LTM 分數對 STM 分數作圖，疊上線性回歸；相關的顯著性以 bootstrap 檢定，顯示 STM 與 LTM 之間沒有關聯（*n* ＝ 20）。(*B*、*C*) 20 條 split-GAL4 品系中，各 PAM 細胞型的 GAL4 表現量對食慾 STM（*B*）或 LTM（*C*）的學習指數作圖；不同顏色與記號代表不同細胞型；圖中一併顯示 PAM-α1 的線性回歸，它與 LTM 有顯著正相關（*C*）。(*D*) 各細胞型中 GAL4 表現量對 STM 與 LTM 的相關係數。(*E*、*F*) 由 GAL4 表現量與 STM（*E*）或 LTM（*F*）學習指數的相關分析算出的 *P* 值取對數後的色階圖。(*G*) `MB299B-GAL4` 在標準腦的表現樣式；比例尺 20 μm。(*H*、*I*) 以 `MB299B-GAL4` 在蔗糖獲取記憶期間阻斷 PAM-α1 神經元，立即（*H*）或 24 小時後（*I*）測驗；*n* ＝ 6–12。c ＝ 制約，t ＝ 訓練。附誤差棒的結果為平均值 ± 標準誤。(*J*、*K*) 阻斷 PAM-α1 神經元對阿拉伯糖記憶的立即測驗沒有顯著影響（*J*），但損害由阿拉伯糖加山梨醇誘發的 24 小時記憶的形成（*K*）。(*L*) 果蠅腦中獎賞迴路的模型；糖的甜味與營養兩種增強屬性分別由章魚胺神經元或 Gr43a 神經元獨立傳遞到 PAM 群的不同次群；stm-PAM 神經元集體傳遞 STM 的增強訊號，而 LTM 的增強訊號主要由 PAM-α1 神經元傳遞。

**解讀：**

- **⚠️ 這張圖的星號圖例不完整。** 圖 4 圖說只定義了 `**P < 0.01; ns, not significant`，而圖面上 D 用了 `***`、K 用了 `*`。讀者得回頭看圖 1 或圖 3 的圖說才知道這兩級代表什麼。
- **D 是這張圖的重心，而它只有一個星號。** 11 個細胞型 × 2 個時間點共 22 根柱子，只有 α1 的 24 小時那根標 `***`（係數約 0.89）。**β1（約 0.43）與 β2（約 0.45）的 24 小時係數並不低，正文也說它們「似乎也相關」，但圖上沒有任何標記。** 以 *n* ＝ 20 的 Pearson 參數式推算（本庫重算）：*r* ＝ 0.43 → *p* ＝ 0.058，*r* ＝ 0.45 → *p* ＝ 0.046。**所以正文那句「appeared to be correlated」在圖面上對應的是一個剛好不到 0.05（β1）與一個剛好越過 0.05（β2）的值，而兩根都沒有星號。**（圖 4A 的顯著性論文用 bootstrap，E、F 的算法正文沒寫，本庫的推算只作量級參考。）
- **同一個 0.43 被用了兩種讀法。** β1 的 2 分鐘係數也是約 0.43，與 24 小時幾乎相同；但正文把 STM 那一側整句寫成「沒有任何細胞型與 STM 顯著相關」。**一個數字在 LTM 欄被稱為「似乎相關」，在 STM 欄被歸入「沒有相關」。**
- **C 圖的回歸線由一個高槓桿點主導。** 最右那一點（LTM ≈ 0.72）把 x 範圍拉開了一倍以上，其餘 19 個黑方塊擠在 −0.15 到 0.32 之間。**去掉該點後的相關係數，論文沒有報告，本庫也無法重算**（沒有原始數值）。這是把篩選結果縮到單一細胞型時最該附上的穩健性檢查。（※ 推論）
- **E、F 的色標在 log *P* ＝ −4 截斷。** 若 α1 的 *r* 真為 0.89、*n* ＝ 20，*p* 應在 10⁻⁷ 量級（本庫推算）。**所以 F 圖的深藍只代表「≤ 10⁻⁴」，各格顏色不能拿來比強弱**；而 E 圖整片淡黃也只代表「全部 > 10⁻⁴ 的某個程度」。
- **軸向陷阱：B、C 把應變數（記憶）放在 x 軸、自變數（表現量）放在 y 軸。** 線性回歸對 x 與 y 不對稱，而圖說寫的是 "GAL4 expression levels … plotted against learning indices"——與一般「以表現量預測記憶」的敘述方向相反。相關係數不受影響，回歸線的斜率則會。
- **I 圖的兩個對照相差 0.125（0.315 對 0.44）。** 在三柱設計裡，兩個基因型對照彼此差四成，而論文沒有報告這個差。缺損幅度因此落在 79%–85% 的區間，取決於拿哪個對照當基準。
- **L 的模型圖把本篇的全部主張畫成兩條平行線，但其中一條的上游在本篇沒有被檢驗。** 「甜味 → 章魚胺 → stm-PAM」這一段，本篇只提供了「`R48B04` 片段取自章魚胺受體基因」這個序列層次的旁證，**沒有做任何章魚胺的操作或量測**（已 `grep` 過 octopamine：**引言與討論都零命中**，正文只有結果第 4 節那一句引用，其餘命中在圖 4L 的圖面文字、圖 4 圖說與參考文獻 18、52；**全篇沒有任何章魚胺實驗**）。章魚胺那一段的實驗證據在 [[s-burke-2012-octopamine-dopamine-reward]]。

---

## 表

### 表 1：三條品系涵蓋的蕈狀體區室（本頁依圖 2B 逐格判讀重製；深色格另標「弱」）

| 區室 | `R58E02` | stm-PAM（源自 `R48B04`，已精煉） | ltm-PAM（源自 `R15A04`，已精煉） |
|---|:---:|:---:|:---:|
| β2 | ● | — | ● |
| β′2 | ● | ● | — |
| β1 | ● | ●（弱） | — |
| α1 | ● | — | ● |
| β′1 | ●（弱） | — | ● |
| γ5 | ● | ● | ● |
| γ4 | ● | ● | — |
| γ3 | ●（弱） | ●（弱） | — |
| γ2 | ● | ●（弱） | — |
| γ1 | ● | ●（弱） | — |
| 柄（ped） | ● | — | ● |
| **合計** | **11 格** | **7 格（其中 4 格弱）** | **5 格** |

> 依圖 2B 逐格判讀並與正文核對。**唯一同時出現在後兩列的是 γ5**，與正文「兩條品系只在 γ5 重疊」相符。**注意第二、三欄掛的是精煉後的 stm-／ltm-PAM 標籤**（見圖 2 解讀第一點）。

### 表 2：本篇六種「糖 × 時間點 × 阻斷對象」組合的覆蓋情形（本頁重製；論文沒有並列此表）

| 訓練用的糖 | 立即（STM） | 24 小時（LTM） |
|---|---|---|
| 2 M 蔗糖 | 圖 1K（三條品系）、圖 3C（Gr43a）、圖 4H（MB299B） | 圖 1L（三條品系）、圖 3D（Gr43a）、圖 4I（MB299B） |
| 3 M 阿拉伯糖（只有甜） | 圖 3A（stm／ltm-PAM）、圖 4J（MB299B） | **未做** |
| 3 M 阿拉伯糖＋2 M 山梨醇（甜＋熱量） | **未做** | 圖 3B（stm／ltm-PAM）、圖 4K（MB299B） |

> 逐圖清點圖 1、3、4 的全部柱狀圖後重製。**「未做」指的是「正文與主圖裡沒有」**——本篇的 SI（含圖 S3、S4、S9 等行為格）本庫未取得，所以不能排除那兩格做在 SI 裡。**兩個「未做」的格子正是「阿拉伯糖只造 STM、加了山梨醇才造 LTM」這個前提所在**——該前提本篇引自 Burke & Waddell 2011 與 Cervantes-Sandoval & Davis 2012，自己沒有重做。

---

## 相關

- 概念：[[c-appetitive-memory]]、[[c-us-substitution]]、[[c-memory-consolidation]]、[[c-octopamine-reward-signal]]、[[c-mb-compartment]]、[[c-performance-index]]、[[c-energy-metabolism-memory]]
- 實體：[[e-pam-cluster]]、[[e-pam-alpha1]]、[[e-r58e02]]、[[e-r48b04-gal4]]、[[e-r15a04-gal4]]、[[e-mb299b]]、[[e-gr43a-neuron]]、[[e-arabinose]]、[[e-dtrpa1]]、[[e-shibire-ts]]、[[e-t-maze]]、[[e-gcamp]]、[[e-split-gal4]]、[[e-mushroom-body]]
- 主題：[[t-dopamine-to-plasticity]]、[[t-mbon-dan-feedback]]、[[t-memory-updating]]
- 來源：[[s-burke-2012-octopamine-dopamine-reward]]（甜味那一半的實驗證據）、[[s-ichinose-2015-reward-recurrent-circuit]]（直接接手本篇的 α1 結論）、[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]（20 條 split-GAL4 的來源）、[[s-frances-2026-sugar-sensor-ltm]]（十一年後的同一個 Gr43a 入口）、[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-warnecke-2026-us-re-exposure-devaluation]]（訓練後才操作同一條品系）
- [[numbers]] — 本篇貢獻了兩條品系的區室涵蓋、三條保留曲線的逐點值與加總差、六組阻斷實驗的柱高與 *n*、相關分析的係數與細胞型數
- 待開頁面：`e-sorbitol`（山梨醇，本篇與 [[s-burke-2012-octopamine-dopamine-reward]] 都用，已達兩篇）、`e-brainaligner`（本篇用的影像註冊工具，只有本篇）、`e-cha-gal80`（限制表現在非膽鹼性細胞，本篇與 [[s-frances-2026-sugar-sensor-ltm]] 都用）、`c-nutrient-value-learning`（營養價值學習）、`c-memory-phase-parallel`（記憶階段的平行形成）

## 出處

Yamagata N, Ichinose T, Aso Y, Plaçais P-Y, Friedrich AB, Sima RJ, Preat T, Rubin GM, Tanimoto H (2015). Distinct dopamine neurons mediate reward signals for short- and long-term memories. *Proceedings of the National Academy of Sciences of the United States of America* 112(2):578–583. https://doi.org/10.1073/pnas.1421930112

圖片擷取自原文，版權屬原出版社（© 2015 National Academy of Sciences），本庫以教學與評論目的引用，不代表出版社授權。**本篇採用 PNAS open access option，可免費閱讀，但不是 CC 授權，不得再散布全文。** 全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC4299218/ 免費閱讀。
