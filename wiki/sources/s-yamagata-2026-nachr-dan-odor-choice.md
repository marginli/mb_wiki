---
title: "Nicotinic receptor in dopamine neurons mediates learned odor choice"
citation: "*PLoS Genetics* 22(10): e1012356 (2026). doi: 10.1371/journal.pgen.1012356 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13739223/)（CC BY 4.0 開放取用）"
created: 2026-12-03
updated: 2026-12-03
tags: [source, active, mb-learning]
confidence: medium
---
<!-- 本機 PDF：papers/2026-Nicotinic%20receptor%20in%20dopamine%20neurons%20mediates%20learned%20odor%20choice.pdf -->

# Nicotinic receptor in dopamine neurons mediates learned odor choice

**多巴胺神經元裡的菸鹼型受體居中促成學會之後的氣味選擇**

| 項目 | 內容 |
|---|---|
| 作者 | **十人**：**Nobuhiro Yamagata**（山形伸紘，第一作者兼通訊作者）、Nobuhiro Takahashi、Rino Ichikawa、Eru Wada、Momo Murakami、Ayako Abe、Mai Kanno、Toshiharu Ichinose、**Norihiro Katayama**（第九作者，尚絅學院大學）、**Hiromu Tanimoto**（谷本拓）（2026-12-03 驗收輪更正，原漏列 Katayama 並寫成九人；**本篇為 CC BY，正確署名是授權條件**） |
| 機構 | 日本秋田大學理工學研究科（Yamagata 等）；東北大學生命科學研究科（Tanimoto 等）；東北大學學際科學前沿研究所 FRIS；尚絅學院大學資訊教育中心 |
| 發表 | *PLoS Genetics* 22(10): e1012356，2026-10-29 出版；2026-03-13 投稿、2026-10-15 接受。編輯 Chun Han（美國康乃爾大學）。**PLOS 公開同儕審查**：審查歷程全文可讀 |
| 授權 | **CC BY 4.0**（PDF 首頁 Creative Commons Attribution License），圖可重製 |
| 做了什麼 | 在獎賞型多巴胺神經元（PAM 群）裡逐一敲低九個菸鹼型乙醯膽鹼受體次單元，找出 **Dα1**；再用影像看牠缺了之後哪一種刺激的反應變弱，並用四種行為作業把「選擇」與「單純追一個氣味」分開 |
| 測量方式 | T 迷宮糖獎賞制約的學習指數 LI；活體活性區鈣影像（GCaMP6s.brpS.mCherry 比值法）；轉錄報導子與 MiMiC／smOLLAS 蛋白標記的共軛焦影像；hemibrain 連結體的膽鹼性輸入統計 |
| 主要結論 | PAM 神經元需要 Dα1 才有正常的**氣味**誘發末梢活性（糖誘發的大致不受影響）；缺了 Dα1，果蠅在**兩個氣味二選一**時表現變差，而在**單一氣味對空氣**的追逐作業裡測不到缺損 |
| 出處 | *PLoS Genetics* 22(10): e1012356 (2026). doi: 10.1371/journal.pgen.1012356 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13739223/)（CC BY 4.0 開放取用） |

> **一句話：** 獎賞多巴胺神經元不只負責「送糖的訊號」，牠們自己也要聽得見氣味——而聽不見的時候，果蠅記得住糖，卻在兩個氣味之間選不好。

## 為什麼重要

**本篇把菸鹼型受體的問題移到了突觸的另一側。** 庫內已有 [[s-pribbenow-2022-postsynaptic-plasticity]] 做 nAChR 次單元，但它做的是 **MBON**（M4/6）這一側（α5 為獎賞記憶誘導所需、α2 與記憶表現有關）；本篇做的是**多巴胺神經元**這一側的 **Dα1**。庫內多篇都說 KC 是膽鹼性的、也都引用過 KC 回頭接到 DAN 的解剖事實（[[s-li-2020-mb-connectome]]、[[s-takemura-2017-alpha-lobe-connectome]]），而這是本庫第一次看到有人問「**DAN 身上接收這些膽鹼訊號的是哪一個次單元**」（查法：對 `wiki/sources/` 全部來源頁 grep `nAChR|nicotinic|菸鹼`，命中三頁，逐一回查用途——Pribbenow 2022 在 KC 側，Eschbach 2021 與 Takemura 2017 只用菸鹼拮抗劑或提到膽鹼性身分）。本篇把十個次單元裡的九個逐一敲低，收斂到 Dα1，再以獨立的 CRISPR 剔除複製同一個表型。

**第二，它把一個常被當成同義詞的區分拆開了：「記得住」與「選得好」。** 庫內絕大多數行為來源用的都是 T 迷宮二選一，而**二選一的分數低，一向被直接讀成「記憶差」**。本篇同時做了二選一（CS+ 對 CS−）、單一氣味對空氣（no-choice）、CS+ 對新氣味，發現缺損只出現在**有競爭對手**的條件下。**這對庫內每一條以 PI／LI 為依據的結論都是一個提醒**——見 [[c-performance-index]]。

**第三，它替自己的否定句附上了效果量與信賴區間，而本庫因此能用它自己的數字檢驗它。** 本篇的核心主張之一是個否定句（「單一氣味追逐沒有缺損」），而它在補充表 S1 給出四組比較的平均差、95% 信賴區間與 Cohen's d，並在討論裡明說「task demands 的差異與單一氣味追逐上較小的效果不能排除」。**本庫稽核的結果是：這份自我節制做得不夠徹底——四組裡有兩組的信賴區間寬到裝得下二選一作業的整個缺損**（見限制 2）。

> 本庫沒有把這件事排名。對 45 頁 grep `Cohen|效果量|信賴區間|confidence interval` 有 23 頁命中，但多數命中用在顯著的結果、或轉引他人的數值上，本庫沒有逐頁回查每一處的用途，**所以這裡只說本篇做了這件事，不說它是第幾篇**。可以確定的對照是同週收錄的兩篇：[[s-jones-2025-memory-transcriptome-time-course]] 的 16 個「必需基因」與 [[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]] 的三個「選擇性」主張都是從不顯著推出來的，而兩篇都**沒有**附效果量或信賴區間。

## 論文摘要（原文與中譯）

> **Abstract（原文逐字）：** Nicotinic acetylcholine signaling modulates dopaminergic output in mammalian midbrain circuits and can thereby influence decision-making. In *Drosophila*, dopamine neurons (DANs) in the protocerebral anterior medial (PAM) cluster convey sugar reward signals and promote approach toward a rewarded odor after associative learning. Although nicotinic acetylcholine receptors (nAChRs) have been implicated in regulating PAM DAN excitability and transmitter release, how this modulation supports specific cognitive operations during learning and memory remains unclear. Here, we tested the role of nAChRs in PAM DANs in odor–sugar associative learning and memory. Among nine nAChR genes examined, loss of the nicotinic acetylcholine receptor α1 subunit (Dα1) in PAM neurons impaired appetitive memory. Consistent with this requirement, Dα1 was detected in these DANs at both the transcript and protein levels, with Dα1 puncta observed in PAM axon-terminal and putative dendritic regions. Importantly, live imaging showed that Dα1 knockdown in PAM DANs attenuated odor-evoked synaptic Ca2+ signals, whereas sugar-evoked Ca2+ responses were largely preserved. Behaviorally, Dα1 knockdown in PAM DANs reduced performance in a two-odor forced-choice discrimination task, whereas no performance deficit was detected across the single-odor pursuit conditions or innate odor choice. Together, these results identify a nicotinic mechanism in PAM DANs that supports odor-evoked synaptic activity and contributes to learned odor-choice performance when competing odor cues are present.

**中譯**（本節為忠實翻譯，非自撰內容）：菸鹼型乙醯膽鹼訊號調節哺乳類中腦迴路的多巴胺輸出，並因而能影響決策。在果蠅身上，前腦前內側（protocerebral anterior medial, PAM）群的多巴胺神經元（DAN）傳遞糖獎賞訊號，並在聯結式學習之後促進對被獎賞氣味的趨近。雖然菸鹼型乙醯膽鹼受體（nAChR）已被認為參與調控 PAM DAN 的興奮性與傳遞物質釋放，**這種調節如何支撐學習與記憶過程中特定的認知操作，仍不清楚**。我們在此檢驗 PAM DAN 裡的 nAChR 在氣味—糖聯結式學習與記憶中的角色。在所檢驗的**九個** nAChR 基因之中，在 PAM 神經元裡失去菸鹼型乙醯膽鹼受體 **α1 次單元（Dα1）**會損害獎賞記憶。與這個需求一致，Dα1 在這些 DAN 裡於**轉錄本與蛋白質兩個層次**都被偵測到，且 Dα1 的點狀訊號出現在 PAM 的軸突末梢區與**推定的樹突區**。重要的是，活體影像顯示，在 PAM DAN 裡敲低 Dα1 **減弱了氣味誘發的突觸鈣訊號，而糖誘發的鈣反應則大致保留**。在行為上，PAM DAN 的 Dα1 敲低降低了**兩氣味強迫選擇**辨別作業的表現，而在**單一氣味追逐**的各條件或天生氣味選擇上則未偵測到表現缺損。合起來，這些結果指認出 PAM DAN 裡的一個菸鹼型機制，它支撐氣味誘發的突觸活性，並在**有競爭氣味線索存在時**促成學會之後的氣味選擇表現。

## 科普文

想像你訓練一隻果蠅：聞到 A 味的時候給牠糖，聞到 B 味的時候什麼都不給。過一會兒把牠放進一個 T 字形的岔路，一邊飄 A 味、一邊飄 B 味，牠會往 A 那邊走。這就是果蠅的獎賞記憶，也是這個領域幾十年來最常用的一把尺。

**糖的訊號是誰送進腦裡的，大家已經知道得很清楚**：果蠅腦中一群叫 PAM 的多巴胺神經元。牠們在嚐到糖的時候活躍起來，把「這是好事」的訊息送到蕈狀體——果蠅的學習中樞。一直以來，大家給 PAM 的角色寫得很乾淨：**牠們是報信的，負責說「有糖」**。

這篇論文問的是一個被跳過的問題：**那牠們聞得到味道嗎？**

這個問題不是憑空來的。解剖上早就知道，蕈狀體裡負責編碼氣味的那群神經元（Kenyon 細胞）會回頭接到 PAM 身上，而且接得很多——多到有些 PAM 從 Kenyon 細胞收到的突觸比牠自己送出去的還多。Kenyon 細胞用的傳遞物質是乙醯膽鹼。所以問題變得具體：**PAM 身上有沒有接收乙醯膽鹼的受體？是哪一個？拿掉它會怎樣？**

果蠅的菸鹼型乙醯膽鹼受體有十個次單元。作者把其中九個一個一個在 PAM 裡敲低，然後測記憶。十個條柱裡有兩個明顯矮了一截。再補上完整的遺傳對照之後，只有一個站得住——**Dα1**。換一種完全不同的手法（用 CRISPR 把基因剪掉，而不是用 RNAi 壓低）也得到同一個結果。同時，這些果蠅聞得到氣味、也還是愛吃糖，所以不是感官壞了。

接著是這篇論文最漂亮的一段。作者把一個會發光的鈣感測器裝進 PAM 的末梢，讓果蠅聞氣味、或者用糖水碰牠的口器，直接看哪一種刺激會讓末梢亮起來。結果很乾脆：**敲掉 Dα1 之後，氣味引起的訊號變弱了，而糖引起的訊號幾乎沒變。**

這就把 PAM 的角色改寫了一半。牠們確實還是報信的，但牠們同時也在聽味道，而且聽味道這件事要靠 Dα1。

那麼，聽不見味道的果蠅，記憶到底壞在哪裡？

這裡出現了全篇最有意思的轉折。作者沒有停在「記憶變差」這個結論上，而是把「記憶」這個詞拆開來。**標準的測驗是在兩個氣味之間二選一**——果蠅得同時聞到 A 和 B，比較兩者，然後選一邊。但你也可以換個問法：只給牠 A，另一邊是乾淨的空氣，看牠要不要過去。這個版本不需要比較，只需要「我喜歡 A」。

缺了 Dα1 的果蠅，在**二選一**的時候明顯比較差；在**只給一個氣味**的時候，測不出差別。再換一組：讓牠在「學過的 A」和「從來沒聞過的 C」之間選——又變差了。所以不是「對 A 的喜歡」消失了，而是**在有對手的時候選不好**。

作者還順手排除了一個最自然的替代解釋。如果果蠅只是把氣味聞得比較糊、A 和 B 分不太開，那牠應該會更容易把相似的氣味當成同一個。作者拿一個和 A 很像的氣味去測，結果恰恰相反：**缺了 Dα1 的果蠅不是更容易混淆，而是更不容易。**

**這篇論文有一個地方值得特別說，因為它在這個領域並不常見。** 它的核心主張之一是個否定句——「單一氣味的作業沒有缺損」。而「沒測出差別」和「沒有差別」是兩回事：樣本數少一點、個體差異大一點，真有的效果也會測不出來。作者顯然知道這件事，所以在補充表裡附上了每一組比較的差值與信賴區間，等於把「我這個否定句有多可信」攤給讀者看。

**本庫把那張表拿來算了一遍，發現這份誠實還可以再徹底一點。** 用 4MCH 這個氣味做的單一氣味測驗，信賴區間夠窄，確實排除得掉二選一作業裡那麼大的缺損；但用 3-OCT 做的那一組，樣本數只有一半，信賴區間寬到**整個二選一的缺損都塞得進去**。換句話說，兩組「沒有缺損」裡，只有一組真的說明了什麼。而更巧的是，比較吃虧的那個氣味，正好是二選一作業裡缺損最大的那一個。

這不減損這篇論文的主要發現，但它說明一件更普遍的事：**當一篇論文的結論建立在「這裡有、那裡沒有」的對比上，「那裡沒有」那一半需要的樣本數，往往比「這裡有」那一半更多，而實際上常常更少。**

## 專業文

### 一、概述

本篇問的是一個定位問題：獎賞型多巴胺神經元（PAM 群 DAN）身上的菸鹼型乙醯膽鹼受體（nicotinic acetylcholine receptor, nAChR），在氣味—糖聯結式學習裡負責哪一件**認知操作**。前提來自解剖：Kenyon 細胞（KC）是膽鹼性的，而連結體顯示 KC 回頭接到 PAM 的突觸數量很大，個別 PAM 從 KC 收到的突觸數有時超過牠送回 KC 的數量。既然如此，PAM 身上理應有菸鹼型受體在接收這些訊號。

作法分四層：(1) 在 PAM 裡逐一敲低九個 nAChR 次單元做篩選，補上完整遺傳對照，再以 CRISPR 剔除獨立複製；(2) 用轉錄報導子、交集標記、MiMiC 蛋白陷阱與細胞型別受限的 smOLLAS 標記，確認 Dα1 在 PAM 裡的表現與定位；(3) 以活性區鈣感測器分別量氣味與糖誘發的末梢活性；(4) 用四種行為作業把「二選一」與「單一氣味追逐」分開。

結論是一個雙重解離：**Dα1 缺失削弱氣味誘發的末梢活性而不是糖誘發的；行為上削弱的是有競爭對手時的選擇，而不是對單一氣味的追逐。** 本庫認為前一個解離的證據明顯強於後一個——後者的兩組對照裡只有一組的統計精度足以支撐（限制 2）。

### 二、方法

```mermaid
flowchart TD
  A["果蠅：R58E02-GAL4 驅動<br/>（行為）／R15A04-GAL4（影像）<br/>24 °C，羽化後 3–12 天"] --> B
  B["篩選：九個 nAChR 次單元<br/>Dα1–Dα7、Dβ1、Dβ3 各一支 UAS-RNAi"] --> C
  C["T 迷宮糖獎賞制約<br/>約 50 隻一組；3-OCT 與 4MCH 各 1 分鐘<br/>乾燥 2 M 蔗糖紙；1 分鐘刺激間隔"] --> D
  D["訓練後立即測驗 2 分鐘<br/>LI ＝ 兩個互換組的偏好指數平均"]
  D --> E["圖 1A 篩選（無遺傳對照）<br/>Dα1 與 Dα5 命中"]
  E --> F["圖 1B 補完整遺傳對照<br/>→ Dα5 不成立，只剩 Dα1"]
  F --> G["圖 1C CRISPR：R58E02>Cas9.P2<br/>＋ sgRNA.Dα1，複製同一表型"]
  F --> H["圖 1D–1F 感官對照<br/>氣味躲避、糖偏好"]
  G --> I["圖 2 表現與定位<br/>Dα1-2A-GAL4 轉錄報導子（＋MB247-GAL80）<br/>R58E02-p65.AD ∩ Dα1-2A-GAL4 交集標記<br/>MiMiC-GFSTF ＋ 抗 TH<br/>Dα1-KDRT-STOP-smOLLAS 細胞型別受限標記"]
  I --> J["hemibrain v1.2.1 連結體<br/>γ5、β′2、β′1、α1 的膽鹼性輸入統計<br/>（Eckstein 預測，信心 ≥ 0.7）"]
  G --> K["圖 3 活體鈣影像<br/>GCaMP6s.brpS.mCherry 比值<br/>氣味 3 秒／500 mM 蔗糖碰口器 3 秒<br/>N ＝ 5–7 隻"]
  G --> L["圖 4 行為拆解"]
  L --> M["4A CS+ 對 CS−（二選一）"]
  L --> N["4B、4C 單一氣味對空氣（no-choice）"]
  L --> O["4D CS+ 對新氣味（二選一）"]
  L --> P["4E 4MCH:2MCH 混合比例（類化）"]
```

**關鍵的方法細節有三個。** 第一，**行為與影像用的不是同一個驅動品系**：行為全部用 R58E02-GAL4（涵蓋大部分 PAM），影像全部用 R15A04-GAL4。依庫內 [[s-yan-2026-pam-dpm-sleep-ltm]] 的記載，R15A04-GAL4 標到的是末梢在 β2、α1、β′1、γ5 與柄的那一群，該篇沿用 Yamagata 2015 的切法稱之為「LTM-PAM」，與 R48B04 標到的「STM-PAM」只在 γ5 重疊。本篇沒有說明為什麼換品系，也沒有討論兩者的涵蓋差異（見限制 5）。

第二，**學習指數的算法在方法節寫成 LI ＝ (PI1 − PI2)/2，並已註明「符號經過安排，使正值代表對配糖氣味的習得偏好」**（原文 "with the sign arranged so that positive LI values indicate learned preference for the sucrose-paired odor"）。（2026-12-03 驗收輪更正：原寫「但要加上…才讀得通」，而論文整句都在，[[numbers]] 當時就寫對了，兩頁互相打架。）本庫用論文公開的原始資料（S1 Data）試著由補充圖 S2A、S2B 的兩個互換偏好指數重建圖 4A 的逐點 LI：對照組 16 筆中 14 筆、剔除組 11 筆以 **(PI1 ＋ PI2)/2** 相符，第三組完全對不上。**最可能的解釋是三張工作表的列順序不同（工作表沒有重複編號可供對齊），不是數值有誤**，但本庫無法完全重建，記為 `？待查`。

第三，**統計方法有兩件事做得比庫內多數來源仔細**：依常態性（D'Agostino）與變異數齊一性（Brown-Forsythe）檢定結果決定用參數或無母數方法，並把每一格的檢定結果逐列列在表 1 裡；影像用的是雙因子重複量數 ANOVA，以**基因型 × 時段的交互作用**為主要檢定，而不是直接比兩個基因型的平均。

### 三、結果

**3.1 篩選與確認（圖 1）。** 九支 UAS-RNAi 在 R58E02-GAL4 下敲低，與共用的 `w × R58E02-GAL4` 對照（**N ＝ 29，其餘各組 N ＝ 8–12**）比較，Dunnett 檢定命中兩個：**Dα1（LI 0.168 對 0.408，P < 0.0001）與 Dα5（0.223，P ＝ 0.0025）**。補上完整遺傳對照之後（圖 1B，Kruskal-Wallis P ＝ 0.0013），**Dα1 兩側都成立**（GAL4 對照 0.413 對剔除 0.206，P ＝ 0.0011；剔除對 UAS 對照 0.378，P ＝ 0.0131），而 **Dα5 兩側都不成立**（0.352 對 0.250，P ＝ 0.4697）。CRISPR 條件剔除複製了 Dα1 的結果（圖 1C：0.529／**0.300**／0.637，P ＝ 0.0094 與 0.0009）。RNAi 試劑的效力由成蟲期全神經元敲低的 qRT-PCR 驗證（補充圖 S1：轉錄本降到對照的 **0.646**，Mann-Whitney P ＝ 0.0127，N ＝ 11 與 10）。感官對照三項皆不顯著（圖 1D–1F：3-OCT 躲避 0.707／0.761／0.733、4MCH 躲避、糖偏好 0.703／0.673／0.667，各 N ＝ 8）。

> **數值全部取自論文公開的原始資料 S1 Data（逐點數值的工作表），由本庫重新計算各組平均，不是從圖上判讀**：本篇把圖 1A–1F、3C–3E、4A–4E 與全部補充圖的逐點數值以 xlsx 隨文公開（S1 Data）。詳見 [[numbers]]。

**3.2 表現與定位（圖 2）。** 四條互補的證據線：轉錄報導子 `nAChRα1-2A-GAL4`（加 `MB247-GAL80` 壓掉 KC）標到 PAM 胞體區與蕈狀體葉的神經突；`R58E02-p65.AD` 與 Dα1 轉錄報導子驅動的 `UAS-LexA.DBD` 做**交集標記**，確認兩者都有活性的細胞確實落在 PAM 區；MiMiC 蛋白陷阱與抗 TH 染色在 γ5 區空間重疊；細胞型別受限的 `Dα1-KDRT-STOP-smOLLAS`（由 PAM 驅動的 KDR.PEST 移除終止卡匣）在蕈狀體葉**內**（軸突末梢區）與葉**外**的 CRE、SMP（推定的樹突／輸入區）都測到 Dα1 點狀訊號。**論文對每一步的限制都自己寫了出來**：轉錄報導子「單憑這個樣式無法把 Dα1 表現指派給 PAM 多巴胺神經元」，區域重疊「單憑這種區域層次的重疊無法把個別 Dα1 點指派給 PAM 神經突」。

**3.3 連結體佐證（補充表 S2）。** 以 hemibrain v1.2.1 統計 γ5、β′2、β′1、α1 對應的 PAM 類別所收到的膽鹼性輸入，分成蕈狀體葉**內**的 KC→PAM 突觸與葉**外**的預測／人工校正膽鹼性輸入。葉內的 KC→PAM 突觸數可觀（例：PAM01_a 兩側合計 **11,258** 個突觸、來自 **858** 顆 KC；PAM06_a **7,926** 個；PAM11（α1）**6,240** 個）；葉外的膽鹼性輸入以 **SMP** 為主（PAM01_a 共 812 個，其中 SMP 679、CRE 37）。**這一節是解剖學上的可能性論證，不是功能證據**，論文也只寫「為膽鹼性輸入路徑提供解剖支持」。

**3.4 鈣影像（圖 3）。** 對照果蠅裡，**氣味**在 β′1 與 α1 末梢引起清楚的反應，γ5 則弱或測不到；**糖**在 α1 與 γ5 引起反應，β′1 沒有顯著的興奮性反應（至多是不顯著的小幅下降）。Dα1 敲低後，β′1 與 α1 的**氣味**反應減弱，以基因型 × 時段的交互作用判定（β′1：3-OCT P ＝ 0.0001、4MCH P ＝ 0.0245；α1：3-OCT P ＝ 0.0017、4MCH P ＝ 0.0065）。**刺激時段的事後基因型比較則只有三格顯著**：β′1 的 3-OCT（P ＝ 0.0018）與 4MCH（P ＝ 0.0108）、α1 的 3-OCT（P ＝ 0.0446）；**α1 的 4MCH 不顯著（P ＝ 0.1150）**，論文正文如實寫了這件事。糖反應的交互作用三格全不顯著（γ5 P ＝ 0.5428、β′1 P ＝ 0.4744、α1 P ＝ 0.4966），**N ＝ 5**。

**3.5 行為拆解（圖 4）。** 四種作業的結果如下（平均值由 S1 Data 計算）：

| 作業 | 對照（GAL4/＋） | Dα1 敲低 | 對照（＋/UAS） | N | 判定 |
|---|---|---|---|---|---|
| CS+ 對 CS−，二選一（4A） | 0.408 | **0.249** | 0.473 | 16 | 兩側皆顯著（P ＝ 0.0487、0.0041） |
| 4MCH 對空氣，無選擇（4B） | 0.342 | **0.360** | 0.303 | 15–16 | 皆不顯著 |
| 3-OCT 對空氣，無選擇（4C） | 0.441 | **0.435** | 0.385 | 8–10 | 皆不顯著 |
| CS+ 對新氣味，二選一（4D） | 0.505 | **0.282** | 0.499 | 7–8 | 兩側皆顯著（P ＝ 0.0038、0.0047） |
| 天生氣味選擇（S2G） | 0.392 | 0.493 | 0.368 | 14–16 | 不顯著 |

**所以缺損只出現在兩個氣味互相競爭的兩格（4A、4D），而且在「對新氣味」那一格比在「對 CS−」那一格更大。** 類化作業（圖 4E）的結果與「氣味變糊」這個替代解釋相反：交互作用 F(4, 91) ＝ 2.546、P ＝ 0.0447，而**敲低組的類化比對照少**，不是多；基因型主效應不顯著（F(2, 91) ＝ 0.5199、P ＝ 0.5963），六個事後比較裡只有一個顯著（0:100 的剔除對 UAS 對照，P ＝ 0.021）。

**3.6 ⚠️ 本庫從論文自己的數字算出的一個對比。** 圖 4A 的缺損量是 **−0.159**（剔除 0.249 減 GAL4 對照 0.408）與 **−0.224**（減 UAS 對照）。論文在補充表 S1 給出兩個無選擇作業的平均差與 95% 信賴區間：

| 作業 | 比較 | 平均差 | 95% CI | Cohen's d | Welch P |
|---|---|---|---|---|---|
| 4MCH 對空氣（4B） | 對 GAL4 對照 | ＋0.018 | −0.095 ～ ＋0.132 | 0.118 | 0.746 |
| 4MCH 對空氣（4B） | 對 UAS 對照 | ＋0.057 | −0.041 ～ ＋0.156 | 0.422 | 0.242 |
| 3-OCT 對空氣（4C） | 對 GAL4 對照 | −0.006 | **−0.190 ～ ＋0.178** | −0.037 | 0.942 |
| 3-OCT 對空氣（4C） | 對 UAS 對照 | ＋0.050 | **−0.157 ～ ＋0.257** | 0.239 | 0.615 |

**⚠️ 本庫原先寫「3-OCT 那兩列排除不掉、下界都涵蓋二選一作業的整個缺損」，逐一比對四個組合之後不成立**（2026-12-03 驗收輪更正）。實際上只有**一個**組合排除不掉：

| 3-OCT 的 95% 信賴區間 | 含 −0.159？ | 含 −0.224？ |
|---|---|---|
| −0.190 ～ ＋0.178 | **是（排除不掉）** | 否（−0.224 ＜ −0.190） |
| −0.157 ～ ＋0.257 | 否（−0.159 ＜ −0.157，差 0.002） | 否 |

所以正確的說法是：**四個「信賴區間 × 缺損」的組合裡只有一個排除不掉，而且是較小的那個缺損**。這一條的方向沒有說反（S1 表自述負值代表表現較差，所以「區間含某個負幅度 ⇒ 排除不掉該幅度」是對的），**錯在把自己的結論說得太強**。本庫的平均差與論文的 S1 表四列逐列相符（例：0.360 − 0.342 ＝ ＋0.018），所以這個對比是用論文自己的數字做出來的，不是另一套量測。**論文把四格一起寫成「across several single-odor pursuit assays 未偵測到缺損」，而其中只有兩格的精度足以支撐這句話**（見限制 2）。

### 四、討論

論文自己的討論分三層。**第一層是把結果放進跨物種的框架**：哺乳類文獻裡 nAChR 調控中腦 DAN 活性、並與紋狀體突觸可塑性互動，本篇把這條 ACh–DA 軸線延伸到果蠅 PAM，具體化為「支撐氣味誘發的末梢活性，而糖誘發的大致保留」。

**第二層是迴路層次的推測，而論文把它明確標成推測。** 既然投射神經元（PN）直接接到 PAM 的輸入有限，氣味相關的膽鹼訊號很可能主要來自 PN 的下游——最直接的候選就是 KC。論文援引連結體說個別 PAM DAN 從 KC 收到數以百計的突觸，有時超過經典的 DAN→KC 接觸數，因此 PAM 的軸突末梢是膽鹼性調節的可能位置。另一條平行（且不互斥）的路線是 MBON 的間接路徑：膽鹼性的 MBON-γ2α′1 直接興奮 PAM-β′2a，而 PAM-β′2a 能編碼相對價值。**論文在這一段用的全是 "may"、"could"、"one possibility is" 這類措辭，並在結尾寫「下游機制仍待定義」。**

**第三層是論文自己列的限制**，有三條值得抄下來：(1) **PAM 的 Dα1 操作沒有時間限制**，因此無法排除發育期的貢獻——論文的辯護是成蟲末梢的反應選擇性減弱、糖反應與基本感官行為保留，支持成熟迴路的需求；(2) **糖反應不依賴 Dα1，而其機制未解**，可能是別的 nAChR 次單元、蕈毒鹼型受體，或非膽鹼性的獎賞輸入；(3) **「單一氣味追逐上較小的效果與作業難度的差異不能排除」**——這句話在討論裡原文寫出，本庫認為它比論文摘要與標題所傳達的語氣誠實得多。

**與庫內的關係。** 本篇與 [[s-pribbenow-2022-postsynaptic-plasticity]] 構成同一個問題的兩側：Pribbenow 2022 做 **MBON（M4/6）**身上的 nAChR α5 與 α2，本篇做 PAM DAN 身上的 Dα1——**兩篇量的都是同一群 KC 的下游細胞，只是下游不同**（2026-12-03 驗收輪更正：本頁原先三處寫成「KC 這一側」，而同一批新開的 [[e-nachr]] 寫的是 MBON，**同一個 commit 內自相矛盾**）。**兩篇不構成矛盾**（細胞不同、次單元不同、記憶種類不同），但庫內沒有一篇同時量過兩側。本篇對 PAM 的描述也修正了庫內既有的敘述重心：[[c-appetitive-memory]] 與 [[t-dopamine-to-plasticity]] 底下的來源多半把 PAM 當成「送獎賞訊號進來的那一端」，而本篇顯示牠同時是**聽氣味的一端**。

### 五、問題與限制

1. **篩選那一格沒有遺傳對照，而且對照組的 N 是其他各組的三倍以上。** 圖 1A 的共用對照 N ＝ 29，九個 RNAi 組各 N ＝ 8–12。論文自己察覺了這個問題並在圖 1B 補上完整對照，**結果十格裡命中的兩個有一個（Dα5）就此消失**。這同時是本篇做得好的地方與一個提醒：**沒有遺傳對照的篩選，偽陽性率在這一格是二分之一。**
2. **⚠️ 四個「無選擇作業沒有缺損」的比較裡，只有兩個的精度足以支撐那句話。** 3-OCT 那一組（圖 4C）的 N ＝ 8–10，95% 信賴區間 −0.190 ～ ＋0.178 與 −0.157 ～ ＋0.257，**其中只有第一個區間排除不掉較小的那個缺損（−0.159）；兩個區間都排除得掉 −0.224，而第二個區間連 −0.159 都排除得掉（差 0.002）**（2026-12-03 驗收輪更正，原寫「涵蓋整個缺損」）；4MCH 那一組（圖 4B，N ＝ 15–16）的區間則排除得掉。論文把四格並列寫成同一個結論。**更值得注意的是，精度不足的那個氣味正好是二選一作業裡缺損最大的那一個**：補充圖 S2B（對 3-OCT 的偏好）的敲低組平均為 **0.051**，而對照是 0.356 與 0.363；相對地 S2A（對 4MCH 的偏好）是 0.307 對 0.533 與 0.626。論文把 S2A、S2B 合起來寫成「兩個互換配置都降低，所以不是單一氣味條件特有的」——**這句話成立，但兩者的降幅差了將近一倍，論文未提。**
3. **糖反應「大致保留」是從三格不顯著的交互作用推出來的，而那三格的 N ＝ 5，且沒有附效果量或信賴區間。** 本篇在行為那一邊替否定句附了 S1 表，**在影像這一邊沒有做同一件事**。由於「氣味受影響而糖不受影響」這個雙重解離是全篇的骨架，糖那一半的證據強度明顯弱於氣味那一半。
4. **圖 3 的星號標的是交互作用，不是基因型差異，而圖上看不出這個區別。** 圖說寫明了「Asterisks indicate significant genotype × epoch interactions」，表 1 也逐格給出事後比較，所以這不是隱瞞；但 α1 的 4MCH 那一格頂著 `**`，而該格刺激時段的基因型比較是 **P ＝ 0.1150**。**只看圖會得到比正文更強的印象。**
5. **行為用 R58E02-GAL4、影像用 R15A04-GAL4，而論文沒有說明為什麼換、也沒有比較兩者的涵蓋。** 依庫內 [[s-yan-2026-pam-dpm-sleep-ltm]]，R15A04 標到的是「LTM-PAM」（末梢在 β2、α1、β′1、γ5 與柄），而 R58E02 涵蓋大部分 PAM。本篇所成的三個影像區室（γ5、β′1、α1）都落在 R15A04 的樣式內，所以選擇是解剖上合理的；**但「某個品系裡的細胞反應變弱」與「另一個品系裡的細胞被敲低導致行為變差」之間，缺一個共同的細胞集合**。同型的問題見 [[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]] 限制 6（影像在投射神經元、行為在 KC）。
6. **十個次單元只測了九個。** 論文正文寫「the nAChR repertoire comprises ten α/β subunit genes」，而篩選的是 Dα1–Dα7、Dβ1、Dβ3，**Dβ2 不在其中**，論文沒有說明為什麼。這不影響 Dα1 的陽性結果，但「Among nine nAChR genes examined」這句話所隱含的覆蓋度要打一點折。
7. **RNAi 的效力驗證不是在 PAM 裡做的。** 補充圖 S1 用的是成蟲期**全神經元**驅動（`tubP-GAL80ts; R57C10-GAL4`）測全頭的 Dα1 轉錄本，降到 0.646。**PAM 裡實際降了多少沒有量**，而 PAM 只佔全頭神經元的極小部分，這個數字對 PAM 的敲低效率幾乎沒有約束力。CRISPR 那一組也沒有驗證剔除效率。
8. **類化作業的解讀要小心。** 「敲低組類化較少」這個結論來自一個顯著的交互作用（P ＝ 0.0447）與**六個事後比較裡的一個**（P ＝ 0.021），而基因型主效應不顯著（P ＝ 0.5963）。論文用它來反駁「過度類化」這個替代解釋是合理的（方向相反），**但不足以支持「Dα1 敲低使類化減少」這個正面主張**，論文也沒有那樣寫。
9. **本庫未能完全重建學習指數。** 用 S1 Data 由補充圖 S2A、S2B 的兩個互換偏好指數重建圖 4A 的逐點 LI，三組裡只有兩組的多數列相符（14/16、11/16），第三組完全對不上。**最可能的解釋是工作表之間列順序不同且沒有重複編號可對齊**，不是數值有誤；但本庫無法證實：`？待查`。這同時說明一件事——**公開逐點資料的價值會被「沒有樣本識別碼」大幅折損**。
10. **本庫稽核的最後一項：本篇把「不顯著」當證據的地方有五處，而它只替其中兩處附了效果量。** 五處是：Dα5 不成立（圖 1B）、感官對照三項（圖 1D–1F）、糖反應三格（圖 3C–3E）、無選擇作業**五格**（圖 4B、4C 與 S2E、S2F、S2H）、天生氣味選擇（S2G）。**只有圖 4B 與 4C 這兩格有 S1 表。** 本篇因此同時示範了這個領域可以做到什麼、以及做到一半會留下什麼——**它在最受注目的那個否定句上提高了標準，而在支撐同一個結論的其他否定句上沿用了舊作法**。

### 六、未來

論文自己列的方向有四個：量多巴胺的實際釋放（本篇量的是末梢鈣，不是傳遞物質輸出）、測量制約之後氣味誘發的 PAM 活性如何改變（本篇所有影像都在未訓練的果蠅上做）、在**同時呈現兩個競爭氣味**的條件下記錄 PAM（這正是行為缺損出現的條件，而影像從未在那個條件下做過）、以及氣味與糖訊號如何在 PAM 內整合。

**本庫認為最關鍵的一項是第三項，而它也是本篇論證結構上最大的一個空缺：全篇的行為結論是「有競爭對手時才出問題」，而全篇的生理量測沒有任何一次給過競爭對手。** 兩者之間的連結目前完全是推論。

庫內可以接上的三個問題：(1) 本篇的 Dα1 與 [[s-pribbenow-2022-postsynaptic-plasticity]] 的 α5／α2 分別在同一群 KC 的兩種下游細胞上（PAM DAN 與 MBON），**沒有人同時量過**；(2) 本篇顯示 PAM 聽得見氣味，而 [[c-prediction-error]] 底下的來源把 DAN 的氣味反應當成預測誤差訊號的一部分——**本篇的 Dα1 是不是那條路徑的入口，庫內無從判斷**：`？待查`；(3) 本篇用的「有無競爭對手」這組對照可以回頭套用在庫內任何一條以 T 迷宮二選一為依據的結論上。**查法：對全部來源頁 grep `no-choice|單一氣味|無選擇|對空氣`，逐一回查用途後，庫內已有**四篇**用「單一氣味對空氣」去拆解二選一的差值分數，本篇是第五篇**（2026-12-03 驗收輪更正：原寫三篇／本篇第四篇，漏掉 [[s-takemura-2017-alpha-lobe-connectome]]——該篇圖 B 用「單一氣味 3-辛醇對空氣、訓練 3 次」與同表的二選一 PI 並排，正是這一招；grep 命中了該頁，是「逐一回查用途」那一步漏掉的）——[[s-tully-1985-classical-conditioning]]（用它發現對照程序讓兩個氣味的躲避同等下降，而差值看不出來）、[[s-matsuno-2026-age-related-memory-generalization]]（用它把「學得少」與「學得浮濫」分開，是該篇方法上最關鍵的一步）、[[s-yamada-2023-second-order-conditioning]]（以單一氣味對空氣量一階記憶）。**本篇是第五篇，而它問的問題與前三篇都不同：前三篇用它排除「氣味反應整體改變」這類混淆，本篇用它分離「記得住」與「在競爭中選得好」。（2026-12-03 驗收輪更正：原寫** 四篇合起來已經足以在 [[c-performance-index]] 立一條新的陷阱（陷阱 18）。

## 圖

### 圖 1：在 PAM 裡逐一敲低九個菸鹼型受體次單元

![圖 1](../../assets/yamagata2026-fig1.jpg)

<small>圖片出處：Yamagata, N., Takahashi, N., Ichikawa, R., Wada, E., Murakami, M., Abe, A., Kanno, M., Ichinose, T., Katayama, N., & Tanimoto, H. (2026). Nicotinic receptor in dopamine neurons mediates learned odor choice. *PLoS Genetics* 22(10): e1012356, Figure 1. © 2026 Yamagata et al.，CC BY 4.0。全文：<https://pmc.ncbi.nlm.nih.gov/articles/PMC13739223/></small>

> **原圖說（逐字）：** Cholinergic regulation of appetitive dopamine neurons for sugar learning. (A) RNAi screen for nicotinic receptor subtypes required in PAM neurons for appetitive memory. Bars indicate mean ± SEM. \*\*p < 0.01, \*\*\*p < 0.001, Dunnett's multiple comparisons test; N = 29, 8, 8, 8, 12, 8, 8, 10, 8, and 8. (B) Full genetic controls for Dα1 and Dα5 knockdown in PAM neurons. Dα1 knockdown impaired appetitive memory, whereas the Dα5 effect was not confirmed with genetic controls. \*p < 0.05; ns, not significant; Dunn's multiple comparisons test; N = 11, 11, 11, 12, and 11. (C) PAM-specific conditional knockout of Dα1 using R58E02-GAL4-driven Cas9 and Dα1 sgRNA impaired appetitive memory. \*\*p < 0.01, \*\*\*p < 0.001; Holm-Sidak's multiple comparisons test; N = 10, 9, and 9. (D-F) Sensory-control assays. Dα1 knockdown did not significantly affect 3-OCT avoidance (D), 4MCH avoidance (E), or sugar preference (F). ns, not significant; N = 8, 8, and 8 for each assay.

**圖說中譯：** 膽鹼性調節獎賞多巴胺神經元以進行糖學習。(A) 針對 PAM 神經元中獎賞記憶所需的菸鹼型受體亞型所做的 RNAi 篩選。長條為平均值 ± 標準誤。\*\*p < 0.01、\*\*\*p < 0.001，Dunnett 多重比較檢定；N ＝ 29、8、8、8、12、8、8、10、8、8。(B) Dα1 與 Dα5 在 PAM 神經元敲低的完整遺傳對照。Dα1 敲低損害獎賞記憶，而 Dα5 的效果在加入遺傳對照後未獲確認。\*p < 0.05；ns，不顯著；Dunn 多重比較檢定；N ＝ 11、11、11、12、11。(C) 以 R58E02-GAL4 驅動的 Cas9 與 Dα1 sgRNA 進行 PAM 專一的條件式剔除，損害獎賞記憶。\*\*p < 0.01、\*\*\*p < 0.001；Holm-Sidak 多重比較檢定；N ＝ 10、9、9。(D-F) 感官對照實驗。Dα1 敲低未顯著影響 3-OCT 躲避 (D)、4MCH 躲避 (E) 或糖偏好 (F)。ns，不顯著；各實驗 N ＝ 8、8、8。

**解讀：**

- **A 格與 B 格的對比，是這張圖最該被記住的地方，而論文把它放在同一張圖裡是對的。** A 格是只有一個共用對照的篩選，十格裡兩格顯著；B 格補上「UAS-RNAi 不交配 GAL4」這一側的對照，**Dα5 立刻消失**（0.352 對 0.250，P ＝ 0.4697）。**也就是說，這個篩選在這一格的偽陽性率是二分之一。** 庫內多篇用過 RNAi 篩選，而本篇把加對照前後的結果並列呈現——**本庫沒有逐篇回查其他 RNAi 篩選來源是否也這樣呈現，所以不說它是第幾篇**（2026-12-03 驗收輪：原句宣稱「這是第一次」而未附查法）。
- **A 格的對照組 N ＝ 29，其餘各組 N ＝ 8–12，而且對照組的散布明顯比較寬**（點從約 0.1 散到約 0.7）。共用對照本身不是問題（Dunnett 檢定就是為此設計的），但**對照組的變異度大、各處理組 N 小**，意味著這個篩選對中等大小的效果檢定力很低——**沒命中的七個次單元不能讀成「不需要」**。
- **C 格用完全不同的遺傳手法複製了同一個表型，這是全篇最強的一步。** RNAi 與 CRISPR 的脫靶模式不同，兩者一致大幅降低「表型來自脫靶」的可能。數值：0.529／**0.300**／0.637。
- **D–F 三格的作用是排除「感官壞了」，而它們做到了方向上該做的事，但 N ＝ 8、全部以不顯著作結，且沒有附效果量**。躲避分數本身很高（0.707／0.761／0.733），所以若有小幅的感官變化，這三格看不出來。※ 這一條不削弱主要結論——因為若氣味聞不到，受影響的應該是所有氣味作業，而圖 4B、4C 的單一氣味追逐是正常的。
- ※ 推論：A 格裡 Dα7 的分數（0.316）也比對照低了約 0.09，P ＝ 0.2400 不顯著。**以 N ＝ 10 與該格的變異度，這個大小的效果本來就難以測出**，所以它既不能算命中，也不能算排除。論文沒有討論。

### 圖 2：Dα1 在 PAM 神經元裡的表現與定位

![圖 2](../../assets/yamagata2026-fig2.jpg)

<small>圖片出處：Yamagata et al. (2026). *PLoS Genetics* 22(10): e1012356, Figure 2. © 2026 Yamagata et al.，CC BY 4.0。全文：<https://pmc.ncbi.nlm.nih.gov/articles/PMC13739223/></small>

> **原圖說（逐字）：** Dα1 expression in PAM DANs. (A) Broad protocerebral view of Dα1-2A-GAL4, MB247-GAL80/UAS-mCD8::GFP labeling. The boxed regions indicate the PAM soma region shown in B and the MB lobe region shown in C. (B) Magnified optical section of the boxed PAM soma region in A. Dashed outlines indicate the anatomical PAM soma regions. (C) Magnified view of the boxed MB lobe region in A, showing labeled neurites in MB compartments associated with PAM dopamine neuron projections. (D, E) Intersectional labeling of neurons with both R58E02/PAM enhancer activity and Dα1 transcriptional reporter activity. GFP expression depends on the intersection between R58E02-p65.AD and Dα1-2A-GAL4-driven UAS-LexA.DBD. The boxed region in D is magnified in E. (F) Schematic summary of the R58E02 ∩ Dα1 intersectional labeling pattern in PAM-associated MB compartments. (G) Endogenous Dα1 MiMiC labeling and anti-TH staining in the MB γ-lobe region. The γ5 region is indicated by a white dashed outline, and the boxed region is magnified in H. (H) Magnified view of the boxed γ5 region in G. White arrowheads indicate regions of spatial overlap between Dα1 and TH signals. (I) Schematic of the cell-type-restricted Dα1-smOLLAS labeling strategy. PAM-directed KDR.PEST removes the KDRT-flanked STOP cassette from the Dα1KDRT-STOP-smOLLAS allele, enabling anti-smOLLAS detection of endogenous Dα1-smOLLAS in KDR-expressing PAM neurons. (J–L) Cell-type-restricted visualization of endogenous Dα1-smOLLAS in PAM neurons. Dα1-smOLLAS puncta were detected with anti-smOLLAS staining. J and K show MB-extrinsic PAM neurites in the crepine (CRE) and superior medial protocerebrum (SMP), corresponding to putative dendritic/input-enriched regions. L shows PAM axon-terminal regions within MB lobes. Scale bars, 20 µm (A-E), 10 µm (G), 2 µm (H), 10 µm (J), 2 µm (K) and 5 µm (L), respectively.

**圖說中譯：** Dα1 在 PAM DAN 中的表現。(A) Dα1-2A-GAL4, MB247-GAL80/UAS-mCD8::GFP 標記的前腦廣角視野。方框區分別為 B 所示的 PAM 胞體區與 C 所示的蕈狀體葉區。(B) A 中方框 PAM 胞體區的放大光學切片。虛線輪廓標示解剖上的 PAM 胞體區。(C) A 中方框蕈狀體葉區的放大圖，顯示被標記的神經突位於與 PAM 多巴胺神經元投射相關的蕈狀體區室。(D, E) 同時具有 R58E02／PAM 增強子活性與 Dα1 轉錄報導子活性的神經元之交集標記。GFP 的表現取決於 R58E02-p65.AD 與 Dα1-2A-GAL4 所驅動的 UAS-LexA.DBD 兩者的交集。D 中方框區於 E 放大。(F) R58E02 ∩ Dα1 交集標記樣式在 PAM 相關蕈狀體區室中的示意摘要。(G) 蕈狀體 γ 葉區的內源性 Dα1 MiMiC 標記與抗 TH 染色。γ5 區以白色虛線輪廓標示，方框區於 H 放大。(H) G 中方框 γ5 區的放大圖。白色箭頭標示 Dα1 與 TH 訊號空間重疊之處。(I) 細胞型別受限的 Dα1-smOLLAS 標記策略示意圖。PAM 導向的 KDR.PEST 自 Dα1KDRT-STOP-smOLLAS 對偶基因上移除 KDRT 側翼的終止卡匣，使抗 smOLLAS 得以偵測表現 KDR 的 PAM 神經元中的內源性 Dα1-smOLLAS。(J–L) PAM 神經元中內源性 Dα1-smOLLAS 的細胞型別受限視覺化。Dα1-smOLLAS 點狀訊號以抗 smOLLAS 染色偵測。J 與 K 顯示位於冠狀區（crepine, CRE）與上內側前腦（superior medial protocerebrum, SMP）的蕈狀體外 PAM 神經突，對應推定的樹突／輸入富集區。L 顯示蕈狀體葉內的 PAM 軸突末梢區。比例尺分別為 20 µm (A-E)、10 µm (G)、2 µm (H)、10 µm (J)、2 µm (K)、5 µm (L)。

**解讀：**

- **這張圖的四條證據線是逐步收緊的，而論文每一步都自己說了上一步不夠。** A–C 是轉錄報導子：看得到 PAM 區有訊號，**但論文自己寫「單憑這個樣式無法把 Dα1 表現指派給 PAM 多巴胺神經元」**，因為蕈狀體區室裡有多種神經元的神經突。D–F 的交集標記把「有 R58E02 活性」與「有 Dα1 報導子活性」兩個條件疊起來，解決了胞體的歸屬問題。G–H 是內源蛋白（MiMiC）與 TH 的空間重疊，**論文再次自己寫「單憑這種區域重疊無法把個別 Dα1 點指派給 PAM 神經突」**。J–L 的細胞型別受限 smOLLAS 標記才真正做到「只有 PAM 裡的 Dα1 會被看到」。**這種逐步自我設限在本篇的解剖章節裡貫徹得很清楚——**本庫沒有統計其他來源的解剖章節，所以不說它常不常見**（2026-12-03 驗收輪：原句寫「在庫內不常見」而未附查法）。**
- **J、K 與 L 分別落在兩個功能上不同的位置，而這一點對後面的解讀很重要。** L 在蕈狀體葉內，是 PAM 的**軸突末梢**；J、K 在 CRE 與 SMP，論文稱之為「推定的樹突／輸入富集區」。**圖 3 量的全部是葉內的末梢**，所以 J、K 那一半的 Dα1 在功能上做什麼，本篇沒有任何量測：`？待查`。
- **⚠️ 這張圖全部是定性的。** 沒有任何一格給出點的數目、密度、共定位係數或統計檢定，也沒有陰性對照影像（例如不給 KDR.PEST 的 smOLLAS 背景）。**「Dα1 在 PAM 裡」這個結論靠的是四條互補的定性證據，不是任何一個量**。這不是錯誤——定位實驗常常如此——但引用時不要寫成「本篇量到 PAM 末梢有多少 Dα1」。
- ※ 推論：F 格的示意圖把交集樣式畫在數個蕈狀體區室上，而圖 3 只量了 γ5、β′1、α1 三個。**交集標記涵蓋而未被量測的區室（例如 β′2）在 Dα1 缺失後會怎樣，本篇沒有測。**

### 圖 3：Dα1 缺失後，氣味誘發的末梢活性減弱而糖誘發的保留

![圖 3](../../assets/yamagata2026-fig3.jpg)

<small>圖片出處：Yamagata et al. (2026). *PLoS Genetics* 22(10): e1012356, Figure 3. © 2026 Yamagata et al.，CC BY 4.0。全文：<https://pmc.ncbi.nlm.nih.gov/articles/PMC13739223/></small>

> **原圖說（逐字）：** Dα1-mediated odor response in the PAM terminals. (A, B) Time course of odor-and sugar-evoked active-zone Ca2+ transient of PAM-γ5, PAM-β′1, and PAM-α1 terminals in control (WT; A) and Dα1 knock-down (Dα1-KD; B) flies. Gray shading indicates stimulation for 3 s. Traces show mean ± SEM, N = 7 (WT/odor), 6 (Dα1-KD/odor), 5 (WT/sugar), 5 (Dα1-KD/sugar). Scale bars, 3s and 0.3 log10(GCaMP6s/mCherry). (C-E) Mean log10(GCaMP6s/mCherry) signals during pre-stimulus, stimulus, and post-stimulus epochs in PAM-γ5 (C), PAM-β′1 (D), and PAM-α1 (E) terminals. Values from the same biological replicates are shown across the pre-stimulus, stimulus, and post-stimulus epochs. Asterisks indicate significant genotype × epoch interactions (\*p < 0.05, \*\*p < 0.01, \*\*\*p < 0.001; two-way repeated-measures ANOVA). Sidak-adjusted genotype comparisons within individual epochs and complete statistical results are provided in Table 1.

**圖說中譯：** Dα1 居中促成的 PAM 末梢氣味反應。(A, B) 對照（WT；A）與 Dα1 敲低（Dα1-KD；B）果蠅中，PAM-γ5、PAM-β′1 與 PAM-α1 末梢的氣味與糖誘發活性區鈣瞬變的時間歷程。灰色陰影標示 3 秒的刺激。軌跡為平均值 ± 標準誤，N ＝ 7（WT／氣味）、6（Dα1-KD／氣味）、5（WT／糖）、5（Dα1-KD／糖）。比例尺為 3 秒與 0.3 log10(GCaMP6s/mCherry)。(C-E) PAM-γ5 (C)、PAM-β′1 (D) 與 PAM-α1 (E) 末梢在刺激前、刺激中與刺激後三個時段的平均 log10(GCaMP6s/mCherry) 訊號。同一批生物重複的數值跨三個時段呈現。**星號標示顯著的基因型 × 時段交互作用**（\*p < 0.05、\*\*p < 0.01、\*\*\*p < 0.001；雙因子重複量數 ANOVA）。各時段內經 Sidak 校正的基因型比較與完整統計結果見表 1。

**解讀：**

- **這張圖的星號標的是交互作用，不是「這一格兩個基因型不一樣」，而圖上看不出這個區別。** 圖說寫明了，表 1 也逐格給出事後比較，所以論文沒有隱瞞；但 **α1 的 4MCH 那一格頂著 `**`（交互作用 P ＝ 0.0065），而該格刺激時段的基因型比較是 P ＝ 0.1150，不顯著**。正文如實寫了「for 3-OCT, but not 4MCH, in α1 terminals」。**只看圖會得到比正文更強的印象**——這是本庫在這張圖上最想標出來的一件事。
- **三個區室對兩種刺激的分工，本身就是一個有訊息量的結果，而且它與 Dα1 無關。** 對照果蠅裡：**氣味**在 β′1 與 α1 有反應、γ5 弱或無；**糖**在 α1 與 γ5 有反應、β′1 沒有顯著的興奮性反應。也就是說 **α1 兩種都收，β′1 偏氣味，γ5 偏糖**。這一層分工可以接上 [[c-mb-compartment]] 的區室分工敘述——**本庫沒有回查該頁既有的資料是否已涵蓋這一層，所以不說它是不是新的**（2026-12-03 驗收輪：原句寫「是新的資料」而未附查法）。
- **糖那一欄的三格全部不顯著，而 N ＝ 5。** 「糖反應大致保留」這個結論撐起了全篇雙重解離的一半，**而它的證據是三個 N ＝ 5 的不顯著交互作用，沒有效果量，也沒有信賴區間**——本篇在行為那一邊替否定句附了補充表 S1，在這裡沒有做同一件事（見限制 3）。
- ※ 從圖判讀：幾個 Dα1-KD 的**刺激前**（Pre）箱子看起來略低於對照（例如 β′1 的 4MCH 那一格）。交互作用檢定正是為了處理基線差異而設的，所以這不構成問題；但**如果基線本身被 Dα1 影響，「反應幅度減少」與「整體訊號降低」就不容易分開**，而論文沒有討論基線。
- **所有影像都在未經訓練的果蠅上做。** 本篇沒有量過制約之後氣味誘發的 PAM 活性如何改變，論文自己把這一項列為未來工作。**因此「Dα1 支撐氣味誘發活性」與「Dα1 影響學會之後的選擇」兩件事之間，沒有任何一次量測是在學習之後做的。**

### 圖 4：缺損只出現在有競爭對手的時候

![圖 4](../../assets/yamagata2026-fig4.jpg)

<small>圖片出處：Yamagata et al. (2026). *PLoS Genetics* 22(10): e1012356, Figure 4. © 2026 Yamagata et al.，CC BY 4.0。全文：<https://pmc.ncbi.nlm.nih.gov/articles/PMC13739223/></small>

> **原圖說（逐字）：** Dα1 in the PAM DANs mediates learned odor choice. (A) Dα1 knockdown in PAM neurons impaired appetitive memory in a forced two-odor discrimination task. \*p < 0.05, \*\*p < 0.01, Sidak's multiple comparisons test; N = 16. (B, C) Single-odor no-choice tests in which the same test odor was evaluated after reciprocal paired or unpaired training. The response to 4MCH versus air was tested after 4MCH had been experienced either as sucrose-paired or sucrose-unpaired (B). The same design was used for 3-OCT (C). Dα1 knockdown did not significantly reduce learned odor pursuit for 4MCH (B; Dunn's multiple comparisons test; N = 15, 16, and 16) or 3-OCT (C; Sidak's multiple comparisons test; N = 8, 8, and 10). (D) Dα1 knockdown impaired choice between the conditioned odor and a novel odor. \*\*p < 0.01, Sidak's multiple comparisons test; N = 8, 7, and 8. (E) Odor generalization assay using mixtures of the trained odor 4MCH and the similar odor 2MCH. Flies were tested with 4MCH/2MCH mixtures at the indicated ratios after paired or unpaired training with 4MCH. Dα1 knockdown did not increase generalization to similar odors. Individual points indicate biological replicates. Bars indicate mean ± SEM. Asterisks indicate significant genotype × mixture ratio interactions (\*p < 0.05, two-way ANOVA, N = 12, 12, 11, 12, 12, 10, 11, 10, and 10). Complete statistical results are provided in Table 1.

**圖說中譯：** PAM DAN 中的 Dα1 居中促成學會之後的氣味選擇。(A) 在 PAM 神經元敲低 Dα1 損害了強迫兩氣味辨別作業中的獎賞記憶。\*p < 0.05、\*\*p < 0.01，Sidak 多重比較檢定；N ＝ 16。(B, C) 單一氣味無選擇測驗，其中同一個測試氣味在互換的配對或未配對訓練之後受評。對 4MCH 相對於空氣的反應，是在 4MCH 曾被經驗為配蔗糖或未配蔗糖之後測得 (B)。3-OCT 採用相同設計 (C)。Dα1 敲低並未顯著降低對 4MCH (B；Dunn 多重比較檢定；N ＝ 15、16、16) 或 3-OCT (C；Sidak 多重比較檢定；N ＝ 8、8、10) 的習得氣味追逐。(D) Dα1 敲低損害了在制約氣味與新奇氣味之間的選擇。\*\*p < 0.01，Sidak 多重比較檢定；N ＝ 8、7、8。(E) 以訓練氣味 4MCH 與相似氣味 2MCH 的混合物所做的氣味類化實驗。果蠅在以 4MCH 做配對或未配對訓練之後，以所示比例的 4MCH/2MCH 混合物受測。Dα1 敲低並未增加對相似氣味的類化。個別點代表生物重複。長條為平均值 ± 標準誤。星號標示顯著的基因型 × 混合比例交互作用（\*p < 0.05，雙因子 ANOVA，N ＝ 12、12、11、12、12、10、11、10、10）。完整統計結果見表 1。

**解讀：**

- **這張圖是全篇的論證核心，而它的力量來自四格之間的對比，不是任何單獨一格。** A（CS+ 對 CS−）與 D（CS+ 對新氣味）兩格有缺損，B、C（單一氣味對空氣）兩格沒有。**兩個有缺損的格子的共同點是「果蠅必須在兩個氣味之間選」，而不是「果蠅必須記得糖」**。
- **⚠️ 本庫用論文自己的補充表 S1 檢驗了那兩個「沒有缺損」，結果只有一個站得住。** A 格的缺損是 **−0.159**（對 GAL4 對照）與 **−0.224**（對 UAS 對照）。B 格（4MCH）的 95% 信賴區間是 −0.095 ～ ＋0.132 與 −0.041 ～ ＋0.156，**排除得掉這兩個數**；**C 格（3-OCT）的區間是 −0.190 ～ ＋0.178 與 −0.157 ～ ＋0.257，排除不掉**。C 格的 N ＝ 8–10，只有 A 格的一半。**論文把 B、C 並列寫成同一個結論。**
- **⚠️ 而且吃虧的那個氣味正好是缺損最大的那一個。** 補充圖 S2A、S2B 把 A 格拆成兩個互換成分：對 4MCH 的偏好為 0.533／**0.307**／0.626，對 3-OCT 的偏好為 0.356／**0.051**／0.363。**敲低組對 3-OCT 的偏好幾乎歸零**（降幅約 86%），對 4MCH 的降幅約 42%。論文把這兩格寫成「兩個互換配置都降低，所以不是單一氣味條件特有的」——**這句話成立，但兩者差了將近一倍，而論文沒有提**。偏偏 C 格（3-OCT 的單一氣味測驗）就是精度最差的那一格。
- **⚠️ 單篇自身不一致（2026-12-03 驗收輪新增，本頁原記「0 項」）：圖 4E 的長條與誤差棒畫的是中位數與四分位距，而圖說寫 "Bars indicate mean ± SEM"。**
  依據：以 y 軸刻度校正後逐像素量三組的誤差棒上下端，再用 S1 Data 重算同組的四分位距與 mean±SEM——
  `+/R58E02` 100:0 量到 [0.194, 0.353]，四分位距 [0.195, 0.355]、mean±SEM [0.249, 0.300]；
  `+/R58E02` 0:100 量到 [0.010, 0.150]，四分位距 [0.011, 0.150]、mean±SEM [0.044, 0.102]；
  `Dα1-RNAi/R58E02` 0:100 量到 [−0.083, 0.060]，四分位距 [−0.083, 0.060]、mean±SEM [−0.033, 0.031]。
  **三組都與四分位距吻合到 0.003 以內，與 mean±SEM 相差一個量級。** 而**同一張圖的 A 格誤差棒確實是 mean ± SEM**（對照柱量到 0.36–0.455，SEM 區間 [0.363, 0.454]），圖 1A 亦然——**所以是同一張圖的 A–D 用 SEM、E 用四分位距，而圖說只寫了 SEM。**
  連帶：**E 格的長條高度也是中位數不是平均**（本庫原先從圖讀出的「0.08 與 0.11」正好等於兩個對照的中位數 0.0843 與 0.1104，平均是 0.0729 與 0.1281）。
- **⚠️ 本頁的 3.5 表與 [[numbers]] 用的是 S1 Data 重算的平均，而 E 格畫的是中位數——兩種集中量數混在同一頁**，引用時要看清楚是哪一個。
- **E 格排除了「氣味變糊」這個最自然的替代解釋，而且方向是反的。** 若 Dα1 缺失讓果蠅分不清相似氣味，牠應該**更**容易把 2MCH 當成 4MCH。實際上敲低組的**類化斜率**比兩個對照陡：100:0 → 0:100 由 0.339 降到 −0.001（降 0.340），兩個對照只降 0.202 與 0.128（由 S1 Data 重算）。（2026-12-03 驗收輪更正：原寫「敲低組在 50:50 與 0:100 的分數比對照低」，而 50:50 那一格敲低組 0.1645 **高於** GAL4 對照 0.1526，只有對 UAS 對照才成立；0:100 的三組由 S1 Data 重算為 −0.0011／0.0729／0.1281，原寫「約 0.0、0.08、0.11」是從圖判讀的中位數，而這一格本來就算得出平均。兩個對照約 0.08 與 0.11），也就是**類化得更少**。
- **但 E 格只能用來反駁，不能用來主張。** 交互作用 P ＝ 0.0447，而**基因型主效應不顯著（P ＝ 0.5963），六個事後比較裡只有一個顯著**（0:100 的敲低對 UAS 對照，P ＝ 0.021）。論文的措辭是「did not increase generalization」——一個否定句——而不是「減少了類化」。**這個分寸是對的，引用時不要升級成正面主張。**
- ※ 推論：A 格與 D 格的兩個對照組彼此也差了一些（A 格 0.408 對 0.473，D 格 0.505 對 0.499），而 A 格兩個對照之間的差距（0.065）約為該格缺損量（0.159）的四成。**論文沒有比較兩個對照**；庫內 [[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]] 限制 7 記過同型的問題。

## 相關

- 細胞與構造：[[e-dopaminergic-neuron]]、[[e-pam-alpha1]]、[[e-kenyon-cell]]、[[e-mushroom-body]]、[[c-mb-compartment]]（本篇量的三個區室 γ5、β′1、α1 對氣味與糖的分工不同）
- 品系與工具：[[e-r58e02]]（本篇的行為驅動品系）、[[e-gcamp]]（本篇用 GCaMP6s.brpS.mCherry 比值法）、[[e-t-maze]]、[[e-gal80ts]]（本篇只用在 RNAi 效力驗證，不用在行為）、[[e-nachr]]（2026-12-03 開頁）、[[e-pam-cluster]]（2026-12-03 開頁）
- 行為與指標：[[c-performance-index]]（本篇的 LI 與庫內主流算法同型；本篇另立陷阱 18）、[[c-appetitive-memory]]、[[c-odor-generalization]]（本篇圖 4E）
- 概念：[[c-presynaptic-calcium]]、[[c-valence-coding]]、[[c-prediction-error]]、[[c-neurotransmitter-prediction]]（本篇的連結體分析用 Eckstein 等的預測，信心 ≥ 0.7）、[[c-connectome-model]]
- 直接相關的來源：[[s-pribbenow-2022-postsynaptic-plasticity]]（同一類受體在**另一個下游細胞**上：MBON M4/6 的 nAChR α5／α2）、[[s-yan-2026-pam-dpm-sleep-ltm]]（R15A04-GAL4 標到的「LTM-PAM」，本篇影像用的就是它）、[[s-jovanoski-2023-reward-seeking-despite-punishment]]（R58E02 與 PAM 次群的切法）、[[s-ichinose-2015-reward-recurrent-circuit]]（PAM 與 MBON 的回饋迴路）、[[s-burke-2012-octopamine-dopamine-reward]]（PAM 傳遞糖獎賞訊號的來源）、[[s-tully-1985-classical-conditioning]] 與 [[s-matsuno-2026-age-related-memory-generalization]]（同樣用「單一氣味對空氣」拆解二選一的差值分數）、[[s-li-2020-mb-connectome]] 與 [[s-takemura-2017-alpha-lobe-connectome]]（KC→DAN 的解剖前提）
- [[numbers]] — 本篇貢獻了九個次單元的篩選分數、四種行為作業的 LI、兩個無選擇作業的效果量與信賴區間、三個區室的鈣反應統計，以及 hemibrain 的膽鹼性輸入計數
- 待開頁面：`e-da1-nachr`（Dα1 次單元本身）、[[e-r15a04-gal4]]、`e-mimic`、`e-smollas`、`c-intersectional-labeling`（交集標記；庫內多篇用過，可能已過門檻）、`c-forced-choice-vs-no-choice`（有無競爭對手的作業設計）

## 出處

Yamagata, N., Takahashi, N., Ichikawa, R., Wada, E., Murakami, M., Abe, A., Kanno, M., Ichinose, T., Katayama, N., and Tanimoto, H. (2026). Nicotinic receptor in dopamine neurons mediates learned odor choice. *PLoS Genetics* 22(10), e1012356. doi: [10.1371/journal.pgen.1012356](https://doi.org/10.1371/journal.pgen.1012356)（CC BY 4.0）

本機 PDF：`papers/2026-Nicotinic receptor in dopamine neurons mediates learned odor choice.pdf`（22 頁，含 Materials and methods 與完整的表 1 統計表）。**補充資料本庫已取得**：補充圖 S1、S2，補充表 S1（效果量與信賴區間）、S2（連結體統計），以及 **S1 Data（逐點原始數值 xlsx，涵蓋圖 1A–1F、3C–3E、4A–4E 與全部補充圖）**，存於 `.cache/yamagata_si/`（不進 git）。本頁的各組平均值由 S1 Data 重新計算。

**本篇為 CC BY 4.0 開放取用**，圖片與全文依授權可自由使用與散布；本庫仍逐圖標明出處。全文免費閱讀：<https://pmc.ncbi.nlm.nih.gov/articles/PMC13739223/>。**PLOS 公開同儕審查**：編輯歷程與作者回覆全文可讀，見 <https://doi.org/10.1371/journal.pgen.1012356>。
