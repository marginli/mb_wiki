---
title: "Dual roles of Drosophila reward-encoding dopamine neurons in regulating innate and learned behaviors"
citation: "iScience 28(11), 113817 (2025). doi: 10.1016/j.isci.2025.113817 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12661156/)"
created: 2026-12-14
updated: 2026-12-14
tags: [source, active, mb-learning, mb-memory-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2025-Dual%20roles%20of%20Drosophila%20reward-encoding%20dopamine%20neurons%20in%20regulating%20innate%20and%20learned%20behaviors.pdf -->

# Dual roles of *Drosophila* reward-encoding dopamine neurons in regulating innate and learned behaviors

**果蠅獎賞編碼多巴胺神經元在調控天生與習得行為上的雙重角色**

| 欄位 | 內容 |
|---|---|
| 出處 | iScience 28(11), 113817 (2025). doi: 10.1016/j.isci.2025.113817 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12661156/) |
| 日期 | 線上 2025-10-23；刊期 2025-11-21（投稿 2025-05-26・修訂 2025-08-03・接受 2025-10-16） |
| 通訊作者 | Anita V. Devineni（Lead contact；`anita.devineni@emory.edu`） |
| 作者 | 共 7 人：Fiorella V. Lozada-Perdomo、Yuzhen Chen、Ruby V. Jacobs、Joyce Yeo、Meifeng (Maia) Yang、Janhavi Bhalerao、Anita V. Devineni |
| 機構 | Department of Biology, Emory University（Atlanta, GA, USA）；Neuroscience Graduate Program, Emory University |
| 資料庫 | 未釋出新公開資料集或程式碼；原始數據與 MATLAB 行為分析程式依請求向通訊作者索取 |
| 補充資料 | 補充圖 S1–S5、補充表 S1（所有實驗之完整統計結果）——**本庫未下載** |
| 編輯／審查 | iScience 未公開審查人姓名 |

> 與本庫有關的脈絡：本篇直接測試庫內多個核心工具與族群——[[e-r58e02]]、[[e-pam-cluster]]、[[e-cschrimson]]、[[e-gtacr1]]、[[e-gr64f-gal4]] 與 [[e-mb043c]]，並直接接續 [[s-takemura-2017-alpha-lobe-connectome]] 與 [[s-toshima-2026-individual-dan-multifunction]]「多巴胺神經元在即時天生行為與後續習得行為上方向相反」的爭點。**本篇為 CC BY 4.0 開放取用**（© 2025 The Author(s), Published by Elsevier Inc.），圖片可依授權重製，逐張標明出處與授權。

---

## 為什麼重要

在果蠅學習記憶領域，前內側原腦群（PAM）多巴胺神經元長期被視為「獎賞神經元」的同義詞：與氣味配對時，活化這群神經元足以建立強烈的趨向嗅覺記憶。然而，過去文獻對 PAM 在**即時天生行為**（不涉及學習的進食、移動、空間偏好）上的角色眾說紛紜——有的說促進覓食與進食，有的卻觀察到干擾或減弱趨近。

本篇原本預期光遺傳活化全體 PAM（`R58E02-Gal4 > UAS-Chrimson`）會促進蔗糖進食，卻在閉環進食裝置 optoPAD、固定果蠅的伸喙反射（PER）、空間光偏好與運動追蹤四套範式下，**一致測出強烈的即時趨避與進食抑制**——即使同一基因型果蠅在嗅覺制約範式下展現了強烈的習得趨近（終值 PI 約 0.58）。更關鍵的是，在測驗階段同時開燈活化 PAM 會**完全壓過**剛學到的 CS+ 氣味吸引（甚至壓過同步活化 `Gr64f` 甜味味覺神經元的空間吸引）。

另一方面，逐一測試七條 PAM 次群 split-GAL4 後發現，沒有任何一條測過的次群同時重現「即時趨避＋習得趨近」：三條次群（`MB056B`、`MB301B`、`MB441B`）在進食上為促進趨勢或無效，四條次群（`MB042B`、`MB196B`、`MB043C`、`MB213B`）都能建立獎賞學習，卻全都**不造成**空間趨避或加速轉彎（其中 `MB213B` 與 `MB196B` 甚至造成即時空間吸引）。這迫使 [[t-innate-learned-integration]] 與 [[t-mbon-to-action]] 必須嚴格區分「全體 PAM 同步活化」與「個別 PAM 次群」在即時動作與突觸可塑性上的兩條不同作用路徑。

---

## 論文摘要（原文與中譯）

**Abstract:**
Dopaminergic neurons (DANs) play a key role in learning the value of cues that predict reward. The fruit fly *Drosophila* has provided a powerful model to dissect the mechanisms by which reward-encoding DANs mediate reward learning. However, the role of these DANs in regulating innate behaviors is less clear. Here, we show that activating the entire population of reward-encoding DANs in *Drosophila* drives acute aversion in multiple behavioral assays, including feeding, locomotion, and spatial preference, even as these neurons confer a positive value onto associated cues to promote future learned attraction. Activating subsets of DANs reveals that the effects on innate and learned behaviors are dissociable. Based on the known circuitry, it is likely that immediate aversion and learned attraction mediated by DANs arise from distinct effects – direct activation versus synaptic plasticity – on the same target neurons. These results reveal distinct roles for reward-encoding DANs in guiding immediate and future behavior.

**中譯**（本節為忠實翻譯，非自撰內容）：
多巴胺神經元（DAN）在學習預告獎賞之線索價值上扮演關鍵角色。果蠅（*Drosophila*）已提供強大的模型，用以剖析編碼獎賞的 DAN 如何媒介獎賞學習。然而，這些 DAN 在調控天生行為上的角色較不明確。我們在此顯示，活化果蠅體內整個編碼獎賞的 DAN 族群，會在多種行為測驗中驅動急性趨避——包含進食、移動與空間偏好——即便這些神經元同時賦予配對線索正向價值，以促進未來的習得趨近。活化 DAN 的次群顯示，其對天生與習得行為的效應是可分離的。依據已知的迴路結構，DAN 所媒介的即時趨避與習得趨近，很可能是透過對同一批目標神經元的不同作用——直接活化相對於突觸可塑性——所產生。這些結果揭示了編碼獎賞的 DAN 在引導即時行為與未來行為上的不同角色。

---

## 科普文

想像一個在餐廳裡負責給菜色打分數的美食評審：每次你吃到一道好菜，評審就在旁邊大聲按鈴、幫這道菜蓋上「下次必點」的印章。照理說，按鈴本身聽起來應該讓人開心、胃口大開；但如果鈴聲響起的那一瞬間，刺耳到讓你當場放下筷子想逃離座位，事後你卻反而深深愛上了剛剛配著鈴聲聞到的菜香——這就是這篇論文在果蠅大腦裡撞見的反直覺現象。

在果蠅大腦的記憶中樞「蕈狀體」（mushroom body）裡，有一大群負責傳遞獎賞訊號的多巴胺神經元，稱為 PAM 群（protocerebral anterior medial cluster）。過去十幾年來，神經科學家一再驗證：只要讓果蠅聞到某種氣味時同時用光打開這群 PAM 細胞，果蠅就會把那個氣味當成「代表糖的好消息」，之後拼命往那個氣味跑。既然它們是果蠅的「獎賞中心」，研究團隊一開始很自然地猜想：如果果蠅在吃糖的當下，順便用光加強這群細胞的活動，果蠅應該會吃得更起勁才對。

為了驗證這個想法，作者使用了一套叫做 optoPAD 的精密進食裝置：圓盤裡有兩滴一模一樣的糖水，只要果蠅伸出嘴碰觸其中一滴，電容感測器就會在幾毫秒內偵測到，並立刻開燈控制 PAM 細胞。第一步先「關掉」PAM 細胞（用綠光打開抑制通道 `GtACR`），果蠅吃那一滴糖的次數與總時間果然變少，符合「PAM 平常幫忙促進進食」的預期。但第二步換成「打開」PAM 細胞（用紅光打開興奮通道 `Chrimson`）時，結果完全顛倒：**果蠅不但沒有吃更多，反而大幅減少進食，抑制效果甚至比關掉 PAM 還強**。而且不管把糖水調淡十倍、把果蠅餓兩天、還是換成雄蠅，打開全體 PAM 都會強烈壓抑進食。

為了排除「這只是果蠅在進食裝置裡誤學了什麼」的可能，團隊用同一基因型的果蠅進行另外三套完全不涉及學習的即時測試。第一套把果蠅黏住背部、用沾了糖水的紙尖碰嘴唇，測最基本的伸喙反射（proboscis extension）：打開 PAM 立刻把伸喙率從近八成腰斬到約四成。第二套把圓形競技場分成四格，對角兩格打紅光、另兩格全黑：果蠅在多種光強下明顯躲開亮區（空間趨避）。第三套全場打光 5 秒並追蹤步速與轉彎：果蠅立刻衝刺加速並猛烈轉彎，這正是碰到苦味時想逃跑的動作模式——而且光關掉之後加速還會持續好幾秒。甚至，當團隊把「剛剛學到的好氣味」和「打開 PAM 的紅光」放在同一格，**即時趨避會徹底壓過剛學到的氣味吸引**；把紅光同時拿去刺激甜味味覺神經元與 PAM 時，空間上仍是趨避佔上風。

這怎麼可能？同一群細胞怎麼會「當下讓人想逃，事後卻讓人喜歡」？作者進一步把 PAM 這一大群拆開，用七條標記不同 PAM 次群（從單一兩型到數型不等）的品系逐一測試。結果兩件事立刻分家了：進食測試中，`MB441B`（PAM-γ3）沒有造成進食抑制，另外兩群（`MB056B`、`MB301B`）在部分條件下反而有增加進食的趨勢；學習與偏好測試中，另四群（`MB042B`、`MB196B`、`MB043C`、`MB213B`）都能教會果蠅喜歡配對氣味，卻**沒有任何一群會引發空間趨避或逃跑加速**，其中兩群（`MB213B`、`MB196B`）甚至讓果蠅當下就愛往亮區跑。**換句話說，「即時逃避」與「事後學會喜歡」在迴路上是可以拆開的。**

作者借用已知的蕈狀體接線提出一個直覺的解釋：PAM 細胞支配的下游輸出神經元（MBON）平常其實負責推動「躲避行為」。當 PAM 與氣味同時活化時，多巴胺會**削弱**氣味細胞傳給這些「躲避輸出神經元」的突觸，所以未來再聞到該氣味時，躲避訊號變弱、果蠅就表現出趨近（學會喜歡）；但就在開燈的當下，PAM 細胞可能同時**直接興奮**這些躲避輸出神經元，立刻把果蠅嚇跑。**最容易被誤讀的一點是：這個「雙重作用在同批輸出神經元」的機制模型，本篇並沒有用電生理或成像直接驗證，只是依前人接線所做的推論；而且另一篇 2024 年的論文（Mohammad et al.）用完全相同的 `R58E02-Gal4` 品系在長條形通道裡卻測出即時空間吸引而非趨避，雙方至今尚未找到原因。**

---

## 專業文

### 一、概述

**主要問題：** 果蠅前內側原腦群（PAM）多巴胺神經元是公認的獎賞教學訊號來源，但它們在即時、非學習的天生行為（進食、伸喙反射、空間偏好與運動）上究竟扮演趨近還是趨避角色？以及同一群神經元對即時天生行為與後續習得行為的效應是否來自同一組細胞或可分離的機制？

**重要性：** 在哺乳動物中腦邊緣多巴胺系統中，多巴胺既提供強化學習的教學訊號，也即時激勵（invigorate）尋求獎賞的進行中行為（Berke 2018；Lerner et al. 2021）。果蠅 PAM 族群常被視為類比系統，但若全體 PAM 活化會造成強烈即時趨避卻同時建立正向聯結記憶，就意味著「教學訊號的長期可塑性方向」與「即時調控動作的效應方向」可以完全相反，直接挑戰「獎賞 DAN 必然促進即時趨近」的直覺假設。

**發表當時的領域現狀（2025 年）：** 過去研究已確立 PAM 族群（[[e-r58e02]] 標記）受糖、水等自然獎賞活化，且為食慾嗅覺學習所必需並足以取代獎賞（Liu et al. 2012；[[s-burke-2012-octopamine-dopamine-reward]]；[[s-lin-2014-water-reward-thirsty-drosophila]]；[[s-yamagata-2015-distinct-reward-dans]]；[[s-aso-2016-dan-cell-type-rules]]；Jelen et al. 2023）。但在即時天生行為上文獻明顯分歧：部分研究支持特定 PAM 次群促進覓食或進食（Landayan et al. 2018；Tsao et al. 2018；Musso et al. 2019 指出 `MB056B`、`MB301B` 促進進食而 `PAM-γ3` 抑制進食；Zolin et al. 2021），但 [[s-takemura-2017-alpha-lobe-connectome]] 曾發現光活化 PPL1 造成即時空間吸引、且在測驗時重啟 PAM/PPL1 會削弱習得行為，幼蟲亦有類似現象（Schleyer et al. 2020）。尤為尖銳的是，近期兩篇直接測 `R58E02-Gal4` 即時空間偏好的研究得出相反結果：預印本 Rohrsen et al. (2021) 在 T 迷宮測到紅光趨避，而 Mohammad et al. (2024, *PLoS Biol*) 在線性通道中測到穩定空間吸引。

### 二、方法

```mermaid
flowchart TD
    A["果蠅品系飼養<br/>25°C 全暗，1 mM 全反式視黃醛 2–4 天<br/>除 Fig. 2D 雄蠅與 S2H–J 飽食外，皆為飢餓 1 天交配雌蠅"] --> B["閉環進食 optoPAD<br/>3 cm 圓室，100/10/0 mM 蔗糖，1 h，24 隻並行<br/>觸食觸發 1.5 s 光脈衝（紅 625 nm / 綠 523 nm）"]
    A --> C["伸喙反射 PER<br/>冰麻醉黏背，100 mM 蔗糖紙尖 <1 s<br/>先 5 次無光→休 ≥5 min→5 次紅光 617 nm, 42 µW/mm²"]
    A --> D["四象限圓形競技場（10 cm, 30 fps, FlyTracker）<br/>每試次 20–25 隻，23°C，紅光 627 nm"]
    D --> D1["聯結學習（Fig. 1B）<br/>CS+ 配 30×1 s 光（30 µW/mm²）1 min→休 1 min→CS- 1 min<br/>測驗 1 & 2 各 1 min（象限對調），OCT 1:1000 / MCH 1:750"]
    D --> D2["運動追蹤（5 s 光）<br/>連續光 10%/40%/70%（4/20/35 µW/mm²）及 6%（未報功率）<br/>或 50 Hz 脈衝；計算 5 s 減去前 4 s 基線"]
    D --> D3["空間光偏好（30 s×2）<br/>基線 60 s→對角象限亮 30 s→休 30 s→另對角亮 30 s<br/>PI = (亮區−暗區)/總數，取末 5 s（或末 25/30 s）平均"]
```

- **動物與光遺傳準備**：25°C 全暗飼養於玉米粉／糖蜜培養基，羽化數日內移至含 1 mM 全反式視黃醛食物 2–4 天；除非特別註明，實驗前於含 1 mM 全反式視黃醛水的 Kimwipe 管中禁食 1 天，使用交配雌蠅（僅圖 2D 用雄蠅，圖 S2H–J 用飽食蠅）。抑制效應器為 `UAS-GtACR`（未註明 GtACR1 或 GtACR2 亞型與品系編號，僅引 Mohammad et al. 2017），興奮效應器為 `UAS-Chrimson-TdT`（VK5）與 `lexAop-CS-Chrimson`（attP40）。對照組皆為單獨 `Gal4/+` 與 `UAS/+`，實驗組**必須同時顯著異於兩組對照**（*p* < 0.05）才算有效。
- **optoPAD 閉環進食**：直徑 3 cm 透明壓克力圓室，底部兩個電容進食電極含 1% 瓊脂糖混合蔗糖（預設 100 mM，另有 10 mM、0 mM），其中一個不連光（control）、一個由 Bonsai 偵測進食事件即時觸發 1.5 s 連續光脈衝（紅 625 nm，13.5 或 3.8 或 37 µW/mm²；綠 523 nm）。每輪 24 隻並行、黑暗中記錄 1 h（約 23°C），以 Easy Behavior MATLAB 程式計算總進食時間、進食回合（bouts）數與平均回合長度。
- **伸喙反射（PER）**：冰麻醉並以肉豆蔻酸蠟固定於背側、黏住前兩對足，於濕室恢復 30–60 分鐘並餵水至飽，以 100 mM 蔗糖紙尖輕觸唇瓣 <1 s（不讓吞食），僅計完全伸喙。每隻先測 5 次無光→休 ≥5 min 再餵水→5 次同步紅光（617 nm，42 µW/mm²，Arduino 手動控制）。
- **圓形競技場（學習、空間偏好與運動）**：依 [[s-aso-2014-mbon-valence]] 與 [[s-aso-2016-dan-cell-type-rules]] 規格（10 cm 圓室、850 nm 紅外照明、627 nm 紅光 LED、30 fps 錄影、FlyTracker 追蹤）。每試次 20–25 隻，適應約 3 min＋基線 60 s。氣味為 OCT（1:1000）與 MCH（1:750）溶於礦物油，每象限氣流 100 mL/min（總抽氣 400 mL/min）；無氣味實驗不開氣流。統計以 GraphPad Prism 10 進行（單因子 ANOVA ＋ Dunnett 事後檢定對照雙控制組；雙因子重複量測 ANOVA ＋ Bonferroni；成對 *t* 檢定），圖表皆為 mean ± SEM。

### 三、結果

#### 3.1 沉默與活化全體 PAM 皆壓抑蔗糖進食（圖 1、圖 2）

![Figure 1：沉默與活化全體 PAM DAN 均降低進食](../../assets/lozada2025-fig1.jpg)

<small>圖片出處：Lozada-Perdomo et al. *iScience* 28(11):113817 (2025)，Figure 1。CC BY 4.0（© 2025 The Author(s)）；全文見 [PMC12661156](https://pmc.ncbi.nlm.nih.gov/articles/PMC12661156/)。</small>

> **原圖說（Figure 1）：** Both activation and silencing of the entire PAM DAN population reduce feeding. (A) Expression pattern of R58E02-Gal4 driving UAS-Chrimson. (B) Schematic of the associative learning assay, showing odor A as the CS+ and odor B as the CS-. Learned preference is quantified by the preference index (PI), defined as (# flies in the CS+ quadrants – # flies in the CS- quadrants)/total # flies. Data from test 1 and test 2 are combined. (C) PAM activation using R58E02-Gal4 driving UAS-Chrimson elicits appetitive learning, as quantified by the PI for the CS+ over time (left) or final PI (right) (n = 16 trials, 8 sets of flies). Genotypes were compared using one-way ANOVA followed by Dunnett’s post-tests. In all figures showing learning experiments, green shading indicates odors on, and the final PI represents the average PI over the last 5 s, unless otherwise specified. In the line graph, experimental flies may appear to show a negative PI before odor onset because of the repeated tests that are combined (see panel B); after the first test, some flies continue to reside in the CS+ quadrants, which become the CS- quadrants for the second test. (D–I) Both PAM silencing (panels D–F, n = 117–123 flies) and activation (panels G-I, n = 49–60 flies) decrease sugar feeding in the optoPAD. Line graphs (E, H) show cumulative feeding duration over a 60 min assay on control vs. optogenetic-linked food sources (100 mM sucrose) for each genotype. Bar graphs (F and I) show total values for various feeding metrics over the entire assay. Control and opto values were compared by two-way repeated measures ANOVA followed by Bonferroni’s post-tests. See Figure S1 for representative plots of feeding activity over time. For all figures: Flies carrying only the Gal4 (Gal4/+) or UAS (UAS/+) transgenes are used as controls. When comparing metrics across genotypes, experimental flies must significantly differ from both controls in order to show an effect. All graphs represent mean ± SEM, and points represent individual flies or trials. ****p < 0.0001, ***p < 0.001, **p < 0.01, *p < 0.05, ns = not significant (p > 0.05).

**圖說中譯：** 活化與沉默整個 PAM DAN 族群皆降低進食。(A) `R58E02-Gal4` 驅動 `UAS-Chrimson` 之表現樣式。(B) 聯結學習測驗示意圖，氣味 A 為 CS+、氣味 B 為 CS-；偏好指數 PI =（CS+ 象限果蠅數 − CS- 象限果蠅數）/ 總果蠅數，合併測驗 1 與測驗 2 資料。(C) 以 `R58E02-Gal4 > UAS-Chrimson` 活化 PAM 引發食慾學習，左為 PI 隨時間變化，右為終值 PI（最後 5 秒平均；n = 16 試次，8 組果蠅；單因子 ANOVA 與 Dunnett 檢定）。(D–I) 在 optoPAD 中沉默（D–F，n = 117–123 隻）與活化（G–I，n = 49–60 隻）PAM 均減少 100 mM 蔗糖進食；折線圖（E、H）為 60 分鐘累積進食時間，柱狀圖（F、I）為總進食時間、進食回合數與平均回合長度（雙因子重複量測 ANOVA 與 Bonferroni 檢定）。

**解讀：** (1) 確認了核心基準：`R58E02-Gal4 > UAS-Chrimson` 在本實驗室的圓形競技場確實建立強烈食慾嗅覺記憶（圖 1C 終值 PI 從圖判讀約 0.58，對雙對照組皆 `****`）。(2) 比較圖 1E/F 與 1H/I 可見：沉默 PAM 讓累積進食由約 120 s 降至約 75 s（降幅約 38%，總時間 `*`、回合數 `**`），而活化 PAM 讓累積進食由約 60 s 驟降至約 13 s（降幅約 78%，總時間 `*`、回合數 `**`），兩者皆不影響單次平均回合長度（約 0.7–1.0 s，`ns`），支持 PAM 影響的是「是否啟動下一回合」而非「單回合吃多久」。(3) **視覺與基準差異**：圖 1E 的 `Gal4/UAS` 對照食源累積進食約 120 s，而圖 1H 的 `Gal4/UAS` 對照食源僅約 60 s（差一倍），且 `R58E02-Gal4/+` 在圖 1H 的光刺激曲線雖為 `ns` 卻已低於對照食源，顯示品系背景與光刺激本身就有一定基線波動；但實驗組降幅遠超對照組。

![Figure 2：多種條件下活化 PAM DAN 均抑制進食](../../assets/lozada2025-fig2.jpg)

<small>圖片出處：Lozada-Perdomo et al. *iScience* 28(11):113817 (2025)，Figure 2。CC BY 4.0（© 2025 The Author(s)）；全文見 [PMC12661156](https://pmc.ncbi.nlm.nih.gov/articles/PMC12661156/)。</small>

> **原圖說（Figure 2）：** Activation of PAM DANs suppresses feeding under a variety of conditions. The effect of PAM DAN activation (R58E02-Gal4 driving UAS-Chrimson) on feeding was measured under 4 different conditions. Experiments used female flies starved for one day with 13.5 μW/mm2 light activation and 100 mM sucrose but varied one parameter at a time, using low intensity (3.8 μW/mm2) light stimulation in panel A (n = 41–44 flies), 10 mM sucrose in panel B (n = 30–33 flies), two-day starvation in panel C (n = 43–55 flies), and male flies in panel D (n = 66–70 flies). Top graphs show the cumulative feeding duration over 60 min for experimental flies (R58E02-Gal4/UAS-Chrim) on control and optogenetic-linked food sources. Bottom graphs show the total feeding duration over 60 min for experimental and control genotypes. Feeding on control vs. opto food was compared by two-way repeated measures ANOVA followed by Bonferroni’s post-tests. ****p < 0.0001, ***p < 0.001, **p < 0.01, *p < 0.05, ns = not significant (p > 0.05).

**圖說中譯：** 在四種變動條件下測量 `R58E02-Gal4 > UAS-Chrimson` 活化 PAM 對進食的影響（基準為禁食 1 天雌蠅、13.5 µW/mm²、100 mM 蔗糖，每次僅變動一項）：(A) 低光強 3.8 µW/mm²（n = 41–44）；(B) 10 mM 蔗糖（n = 30–33）；(C) 禁食 2 天（n = 43–55）；(D) 雄蠅（n = 66–70）。上排為實驗組 60 分鐘累積進食時間，下排為三基因型總進食時間（雙因子重複量測 ANOVA 與 Bonferroni 檢定）。

**解讀：** (1) 圖 2A 顯示在 3.8 µW/mm² 下進食抑制消失（`ns`，opto 曲線略高於 ctrl 但未達顯著），排除了「低光強會轉為顯著促進進食」的簡單劑量反轉，但仍未能測出 3.8–13.5 µW/mm² 之間的精確閾值。(2) 圖 2B（10 mM，`**`，累積約 85 s → 10 s）、圖 2C（禁食 2 天，`***`，約 123 s → 40 s）與圖 2D（雄蠅，`****`，約 157 s → 25 s）皆呈強烈抑制，排除了高糖飽和、低飢餓度或性別專一性等解釋。

#### 3.2 全體 PAM 活化在伸喙、空間偏好與運動上均引發急性趨避（圖 3）

![Figure 3：活化 PAM DAN 在多種行為測驗中造成急性趨避](../../assets/lozada2025-fig3.jpg)

<small>圖片出處：Lozada-Perdomo et al. *iScience* 28(11):113817 (2025)，Figure 3。CC BY 4.0（© 2025 The Author(s)）；全文見 [PMC12661156](https://pmc.ncbi.nlm.nih.gov/articles/PMC12661156/)。</small>

> **原圖說（Figure 3）：** Activation of PAM DANs causes acute aversion in multiple behavioral assays. (A and B) PAM activation using R58E02-Gal4 driving UAS-Chrimson suppressed proboscis extension to 100 mM sucrose (n = 32–85 flies). (A) Percentage of trials eliciting proboscis extension in the presence or absence of light stimulation (paired t-tests). (B) Difference in the percentage of trials causing proboscis extension with and without light stimulation (one-way ANOVA followed by Dunnett’s test). (C) Schematic of the positional preference assay. Preference for the light quadrants was quantified by the PI, calculated as (# flies in light quadrants - # flies in dark quadrants)/total # of flies. Data for the two tests are combined. (D–E) Flies show positional aversion to PAM activation using R58E02-Gal4 driving UAS-Chrimson (n = 16 trials, 8 sets of flies). (D) PI over time. Experimental flies may appear to show a positive PI before light onset because of the repeated tests that are combined (see panel C); after the first test, flies may continue to avoid the previously illuminated quadrants until the next test. For all figures, yellow shading indicates light on. (E) Comparison of final PI (one-way ANOVA followed by Dunnett’s test). Final PI for all preference figures represents the average PI over the last 5 s, unless otherwise stated. (F–I) PAM activation using R58E02-Gal4 driving UAS-Chrimson (n = 8 sets of flies) caused a strong increase in forward velocity (F-G) and turning (H-I). Line graphs show forward (F) or angular (H) velocity over time; bar graphs show the change in forward (G) or angular (I) velocity during the light period as compared to the pre-light baseline period (one-way ANOVA followed by Dunnett’s test). ****p < 0.0001, ***p < 0.001, **p < 0.01, *p < 0.05, ns = not significant (p > 0.05). See Figure S2 for additional experiments confirming the behavioral effects of PAM activation.

**圖說中譯：** 活化 PAM DAN 在多種行為測驗中引發急性趨避。(A、B) `R58E02-Gal4 > UAS-Chrimson` 抑制對 100 mM 蔗糖的伸喙反射（n = 32–85 隻；A 為成對 *t* 檢定，B 為有無光差值之單因子 ANOVA 與 Dunnett 檢定）。(C) 空間偏好測驗示意圖。(D–E) 四種光強（6%、10%、40%、70%）下對 PAM 活化的空間趨避（n = 16 試次，8 組果蠅；E 為最後 5 秒平均 PI）。(F–I) 5 秒全場照光引發前進速度（F–G）與轉彎角速度（H–I）大幅增加（n = 8 組果蠅；計算照光 5 秒減去照光前 4 秒基線）。

**解讀：** (1) 圖 3A–B 的固定果蠅伸喙反射（實驗組由約 76% 降至約 39%，差值約 −37%，對雙對照組皆 `****`）排除了「只是走開食物」的純運動解釋。(2) **本庫稽核——圖 3E 的 40% 光強未通過作者自訂的雙對照組標準**：細看圖 3E，6%（最終 PI 約 −0.50）、10%（約 −0.46）與 70%（約 −0.43）對雙對照組皆顯著，**但 40% 光強下（約 −0.36）對 `UAS-Chrim/+` 標示為 `ns`**（對 `R58E02-Gal4/+` 為 `***`），原因是 `UAS-Chrim/+` 本身在 40% 略偏向負值（約 −0.16）。正文寫「across a wide range of light intensities」卻未點出 40% 實未達雙對照顯著。(3) **圖 3I 的 6% 光強轉彎為 `ns`**：6% 光強下前進速度已強烈顯著上升（圖 3G 約 +7.5 mm/s，`****`），但角速度變化（圖 3I 約 +0.35 rad/s）對雙對照組皆 `ns`，直到 10%–70% 才顯著上升（約 +0.7 至 +1.0 rad/s）。此外，光結束後速度與轉彎持續高於基線數秒，無苦味神經元特有的光後靜止（freezing）。正文另引未取得的圖 S2 稱 `R58E02-lexA > lexAop-Chrimson`、50 Hz 脈衝光與飽食蠅皆重現相同趨避。

#### 3.3 個別 PAM 次群在進食、學習與即時偏好上呈明顯分化（圖 4、圖 5）

![Figure 4：活化特定 PAM 次群增加進食](../../assets/lozada2025-fig4.jpg)

<small>圖片出處：Lozada-Perdomo et al. *iScience* 28(11):113817 (2025)，Figure 4。CC BY 4.0（© 2025 The Author(s)）；全文見 [PMC12661156](https://pmc.ncbi.nlm.nih.gov/articles/PMC12661156/)。</small>

> **原圖說（Figure 4）：** Activation of certain PAM subsets increases feeding. (A–H) Activation of certain PAM subsets increases feeding in the optoPAD. Because negative results were observed with our initial protocols (13.5 μW/mm2, 100 mM sucrose), additional light intensities or sucrose concentrations were tested for some subsets. Line graphs show cumulative feeding duration over 60 min in experimental flies (MB-Gal4/UAS-Chrim), with significance tested using two-way repeated measures ANOVA, and asterisks report significance for the main effect of food type (control vs. opto); note that an interaction between food type and time (p < 0.0001) was observed for panels F-H. Bar graphs show total feeding duration over 60 min for flies of each genotype (MB-Gal4/+, UAS-Chrim/+, or MB-Gal4/UAS-Chrim), and control vs. opto values were compared using two-way repeated measures ANOVA followed by Bonferroni’s post-tests. Sample sizes were 33–60 flies for MB441B or MB056B activation and 69–84 flies for MB301B activation. (I–L) PAM activation using MB301B did not have a significant effect on associative learning (panel I; n = 16 trials, 8 sets of flies), positional preference (panel J; n = 14–16 trials, 7–8 sets of flies), or forward or angular velocity (panels K-L; n = 7–8 sets of flies) (one-way ANOVA followed by Dunnett’s post-tests). ****p < 0.0001, ***p < 0.001, **p < 0.01, *p < 0.05, ns = not significant (p > 0.05). See Figure S3 for expression patterns of split-Gal4 lines.

**圖說中譯：** 活化特定 PAM 次群增加進食。(A–H) 在 optoPAD 測試 `MB441B`（PAM-γ3）、`MB056B`（PAM β′2p + β′2m）與 `MB301B`（PAM β2β′2a + β′2m）於不同光強與蔗糖濃度下的進食；折線圖為實驗組 60 分鐘累積進食曲線（星號為食源主效應；F–H 另有食源×時間交互作用 *p* < 0.0001），柱狀圖為三基因型總進食時間（`MB441B`/`MB056B` n = 33–60；`MB301B` n = 69–84）。(I–L) `MB301B` 活化對聯結學習（n = 16 試次，8 組）、空間偏好（n = 14–16 試次，7–8 組）與運動（n = 7–8 組）均無顯著影響。

**解讀：** (1) 測試 `MB441B`（PAM-γ3）無進食抑制（圖 4A，`ns`），排除已知具嫌惡學習功能的 PAM-γ3 單獨解釋全體 PAM 的進食抑制。(2) **本庫稽核——「增加進食」的統計證據遠弱於標題措辭**：在所有 A–H 柱狀圖（60 分鐘總進食時間）中，實驗組 `Gal4/UAS` **全數為 `ns`**（無一通過雙對照／成對比較顯著；圖 4H 中反倒是對照組 `Gal4/+` 的 ctrl 與 opto 達 `*`）；僅在實驗組單獨的時間序列折線圖主效應上，圖 4G（37 µW/mm²、10 mM 蔗糖）與 4H（37 µW/mm²、0 mM 蔗糖）達 `*`。且圖說雖稱 F–H 均有食源×時間交互作用（*p* < 0.0001），但圖 4F（37 µW/mm²、100 mM 蔗糖）的 opto 曲線其實**低於** ctrl，方向與 4G/4H 相反。

![Figure 5：活化 PAM 次群引發食慾學習但不引發急性趨避](../../assets/lozada2025-fig5.jpg)

<small>圖片出處：Lozada-Perdomo et al. *iScience* 28(11):113817 (2025)，Figure 5。CC BY 4.0（© 2025 The Author(s)）；全文見 [PMC12661156](https://pmc.ncbi.nlm.nih.gov/articles/PMC12661156/)。</small>

> **原圖說（Figure 5）：** Activation of PAM subsets elicits appetitive learning but not acute aversion. (A–D) Effects of activating PAM subsets using 4 different split-Gal4 lines. Each line was tested for associative learning, positional preference, forward velocity, and turning using the assays described in Figures 1 and 3. Genotypes were compared using one-way ANOVA followed by Dunnett’s post-tests. Experimental flies need to differ from both controls in order to show an effect. Sample sizes are 14–24 trials (7–12 sets of flies) for learning, 22–24 trials (11–12 sets of flies) for positional preference, and 11–12 sets of flies for locomotion. ****p < 0.0001, ***p < 0.001, **p < 0.01, *p < 0.05, ns = not significant (p > 0.05). See Figure S3 for expression patterns of split-Gal4 lines and Figure S4 for graphs showing preference over time.

**圖說中譯：** 活化四條 split-Gal4（`MB042B`、`MB196B`、`MB043C`、`MB213B`）標記之 PAM 次群於聯結學習（14–24 試次，7–12 組）、空間偏好（22–24 試次，11–12 組）與前進／轉彎速度（11–12 組）之效應（單因子 ANOVA 與 Dunnett 檢定；實驗組需同時顯著異於兩對照組）。

**解讀：**

| 品系 | 標記 PAM 次群（依正文與 Aso 2014） | 食慾學習（終值 PI） | 空間偏好（10% / 40% / 70%） | 前進速度 / 轉彎 |
|---|---|---|---|---|
| `MB042B` | 多型 PAM | **顯著正向**（約 0.72，`****`/`****`） | 皆 `ns` | 轉彎在 10% 略降（約 −0.19 rad/s，`*`/`*`）；其餘皆未過雙對照 |
| `MB196B` | 多型 PAM | **顯著正向**（約 0.70，`****`/`****`） | 10% 未過雙對照（`ns`/`*`）；**40%（`*`/`****`）與 70%（`*`/`****`）顯著正向**（約 0.28–0.30） | 皆未過雙對照 |
| [[e-mb043c]] | 1–2 型（PAM-α1） | **顯著正向**（約 0.36，`***`/`**`） | 皆未過雙對照（10%、40% 僅對 `UAS/+` 顯著） | 皆未過雙對照 |
| `MB213B` | 1–2 型 | **顯著正向**（約 0.34，`**`/`***`） | **三光強皆顯著正向**（約 0.21–0.41，`**`/`***` 至 `****`/`****`） | 皆未過雙對照（對 `Gal4/+` 皆 `ns`） |

> 依 Figure 5A–D 逐格核對雙對照顯著性並從圖判讀均值。可見全部四條皆可建立食慾學習，但無任何一條產生即時空間趨避或逃跑加速；且 `MB213B` 與 `MB196B` 呈現即時空間吸引，與全體 PAM（`R58E02`）方向相反。

#### 3.4 全體 PAM 急性趨避不受背景氣味影響，並壓過習得吸引與甜味吸引（圖 6）

![Figure 6：廣泛 PAM 活化的趨避效應壓過習得或天生吸引](../../assets/lozada2025-fig6.jpg)

<small>圖片出處：Lozada-Perdomo et al. *iScience* 28(11):113817 (2025)，Figure 6。CC BY 4.0（© 2025 The Author(s)）；全文見 [PMC12661156](https://pmc.ncbi.nlm.nih.gov/articles/PMC12661156/)。</small>

> **原圖說（Figure 6）：** Aversive effects of broad PAM activation can override learned or innate attraction. (A) Schematic of the mushroom body circuit. PAM DANs drive appetitive odor learning by causing the depression of KC synapses onto MBONs that promote aversion. PAM DANs may also directly excite the same MBONs to cause immediate aversion. (B) Flies showed positional aversion to PAM activation using R58E02-Gal4 driving UAS-Chrimson in the presence of odors (OCT or MCH) or airflow only (n = 12–36 trials, 6–18 sets of flies). 40% light was used. The bar graph quantifies the average PI over the light period. See Figure S5 for OCT and MCH data shown separately. (C and D) PAM activation using 40% light caused an increase in forward (C) or angular (D) velocity in the presence of odors (OCT or MCH) or airflow only (n = 12–20 trials, 6–10 sets of flies). Bar graphs quantify the change in velocity during 5 s light compared to the pre-light baseline. See Figure S5 for OCT and MCH data shown separately. (E) Effects of presenting light (50 Hz at 40% intensity) in the CS+ quadrants during the learning test (CS+ vs. CS-) using the associative learning protocol shown in Figure 1B. Graphs show the preference for quadrants containing the CS+ only (left), light only (middle), or both the CS+ and light (right) (n = 32–40 trials, 16–20 sets of flies for experimental genotype; n = 10–20 trials, 5–10 sets of flies for control genotypes). Bar graphs quantify the average PI over the last 30 s. (F) Effects of co-activating PAM neurons (R58E02-Gal4) and sugar-sensing neurons (Gr64f-Gal4) on positional preference (n = 14–26 trials, 7–13 sets of flies) and locomotion (n = 7–13 sets of flies). Preference was tested using 10% light, an intensity that causes attraction with Gr64f-Gal4 activation, and the bar graph quantifies the average PI over the last 25 s of the light period. Locomotion data are shown for 40% light; see Figure S5 for effects at 10% and 70%. The velocity graph is zoomed in relative to velocity plots in other figures and data are not smoothed in order to show the transient stopping of flies with co-activation. Locomotion bar graphs quantify the change in stopping at the beginning (first 0.5 s) and middle (3–4 s) of the light period. All 3 control genotypes are shown in light gray on both line graphs. Statistics in these figures represent one-way ANOVA followed by Dunnett’s post-tests (panels B-E) or Bonferroni’s post-tests (panel F). ****p < 0.0001, ***p < 0.001, **p < 0.01, *p < 0.05, ns = not significant (p > 0.05).

**圖說中譯：** 廣泛活化 PAM 的趨避效應可壓過習得或天生吸引。(A) 蕈狀體迴路示意圖：PAM 透過壓抑 KC→嫌惡 MBON 突觸驅動食慾學習，並可能直接興奮同一批嫌惡 MBON 造成即時趨避。(B–D) 在有背景氣味（OCT 或 MCH）或僅氣流下，40% 紅光活化 PAM 仍引發同等空間趨避（B，n = 12–36 試次，6–18 組）與前進／轉彎加速（C–D，n = 12–20 試次，6–10 組）。(E) 在聯結學習測驗期間於 CS+ 象限同步給予 50 Hz 40% 紅光：僅氣味（左）、僅紅光（中）與氣味＋紅光（右）之 PI 曲線與最後 30 秒平均 PI（實驗組 n = 32–40 試次，16–20 組；對照組 n = 10–20 試次，5–10 組）。(F) 同步活化 `R58E02-Gal4` 與甜味味覺神經元 [[e-gr64f-gal4]]：左為 10% 紅光空間偏好（最後 25 秒平均 PI，n = 14–26 試次，7–13 組）；右為 40% 紅光前進速度及 0–0.5 s、3–4 s 變化量（n = 7–13 組）。

**解讀：** (1) 圖 6B–D 顯示有無氣味（OCT/MCH vs 僅氣流）對 PAM 引起的空間趨避（平均 PI 約 −0.30 vs −0.21，`ns`）與速度／轉彎上升（`ns`）均無顯著差異。(2) 圖 6E 是全篇最強的行為張力展示：同一訓練程序後，單測氣味出現強烈習得趨近（PI 約 +0.79，`****`/`****`），單測 50 Hz 紅光為趨避（PI 約 −0.29，`****`/`***`），兩者疊加時趨近完全消失、轉為與單測紅光無顯著差異的趨避（PI 約 −0.26，`*`/`**`；與僅光組比 `ns`，與僅氣味組比 `****`）。(3) 圖 6F 顯示同步活化 `Gr64f` 與 `R58E02` 在空間偏好上完全由 PAM 趨避主導（平均 PI 約 −0.26，與單獨 `R58E02` 約 −0.25 無異 `ns`，與單獨 `Gr64f` 約 +0.30 顯著相反 `****`）；但在 40% 光強運動上呈現時間序列切換：前 0.5 s 出現短暫驟停（Δv 約 −5 mm/s，與單獨 `Gr64f` 無異 `ns`），到 3–4 s 則切換成大幅加速（Δv 約 +13 mm/s，與單獨 `R58E02` 無異 `ns`），類似該組先前苦味＋甜味共活化的「勝者全拿」時間切換。

### 四、討論

1. **進食的「倒 U 型」假說（證據強度：中等，僅行為兩端點、缺中間劑量）**：沉默與活化全體 PAM 皆減少進食，作者援引哺乳動物前額葉多巴胺提出倒 U 型模型（適中活性促進進食，過低或過高皆破壞行為）。但本篇只測了沉默、低光強（無效）與中高光強（抑制），並未在 `R58E02` 上觀測到任何「適度增加進食」的中間點。
2. **「直接興奮嫌惡 MBON vs 壓抑 KC→MBON 突觸」雙機制模型（證據強度：純迴路推論，本篇無生理紀錄）**：作者引 [[s-takemura-2017-alpha-lobe-connectome]] 提出同一批 PAM 透過直接興奮嫌惡 MBON 產生即時趨避、透過壓抑 KC→MBON 突觸產生後續習得趨近。此模型合理地解釋圖 6E 的即時壓制，但本篇完全沒有做鈣成像、電生理或下游 MBON 阻斷實驗來直接驗證。
3. **與 Mohammad et al. (2024) 的直接衝突未解**：Mohammad et al. (2024, *PLoS Biol*) 同樣以 `R58E02-Gal4 > UAS-Chrimson` 測空間偏好，卻在多光強下測得**正向吸引**；本篇已排除性別（圖 2D）與飽食狀態（圖 S2H–J）差異，作者坦承目前無法解釋兩研究為何完全相反（可能與線性通道 vs 圓形競技場或未明技術差異有關）。

### 五、問題與限制

1. **作者自陳：完全依賴光遺傳活化，未必重現自然刺激下的異質性 PAM 放電模式**，全體同步活化可能誘發非生理性的跨區室交互作用或湧現效應。
2. **作者自陳：未釐清與 Mohammad et al. (2024) 相反結果的原因**，且「直接興奮 MBON vs 突觸可塑性」的雙機制模型仍待生理與迴路干預驗證。
3. **作者自陳：除圖 2D 外全篇皆用交配雌蠅**，其餘實驗未測試雄蠅；且未找到單一足以重現急性趨避的 PAM 次群。
4. **未取得補充資料（圖 S1–S5、表 S1）**：所有精確 *P* 值、`R58E02-lexA`／50 Hz 脈衝／飽食蠅驗證（圖 S2）、split-GAL4 染色（圖 S3）與 10%/70% 共活化數據（圖 S5）本庫皆無法直接核對。
5. **本庫稽核——統計判準與敘述落差、及正文自身不一致**：
   - (a) 圖 3E 的 40% 光強對 `UAS-Chrim/+` 為 `ns`，未滿足作者自訂「必須顯著異於雙對照組」之標準，正文卻統稱跨多光強一致趨避；圖 3I 的 6% 光強轉彎亦對雙對照組皆 `ns`。
   - (b) 圖 4 標題宣稱「活化特定 PAM 次群增加進食」，但所有 60 分鐘總進食時間柱狀圖（4A–H）對實驗組皆為 `ns`，僅 4G、4H 的實驗組單組時間曲線主效應為 `*`；且圖 4F 圖說雖稱有食源×時間交互作用（*p* < 0.0001），其 opto 曲線卻低於 ctrl（方向相反）。
   - (c) Key Resources Table 未列出 `UAS-GtACR` 的來源與品系編號（僅正文引用 Mohammad et al. 2017）。

### 六、未來

**論文自陳的方向：** 記錄下游 MBON 在不同 PAM 操弄強度下的生理反應以檢驗倒 U 型與雙機制假說；系統測試更多 PAM 次群與共釋放傳遞物質（麩胺酸、章魚胺）及受體組合；甚至探索以多巴胺受體激動劑作為害蟲防治的應用可能。

**本庫關注的後續：** 本篇直接補齊 [[t-innate-learned-integration]] 與 [[t-mbon-to-action]] 中「獎賞 DAN 同步活化反而產生即時趨避」的成蟲系統性行為證據，與幼蟲端 [[s-toshima-2026-individual-dan-multifunction]]（單顆嫌惡 DAN 同時調控學習、提取與即時爬行）及成蟲 [[s-takemura-2017-alpha-lobe-connectome]]（PPL1 即時吸引與重啟削弱學習）形成跨發育階段呼應。

**尚未被回答的：** 為何 `R58E02-Gal4 > UAS-Chrimson` 在本篇（圓形四象限競技場）呈強烈趨避、在 Mohammad et al. (2024)（線性通道）卻呈強烈吸引？以及全體 PAM 趨避究竟來自某個未測次群，還是多區室共活化的非線性湧現效應？

---

## 相關

- [[numbers]] — 登記全體 PAM 學習 PI、進食抑制、PER 降幅、空間偏好 PI、速度與轉彎變化及次群學習與偏好數據
- [[t-innate-learned-integration]] — 全體 PAM 活化在即時天生行為與習得記憶上的正反分化，及壓過甜味吸引的共活化證據
- [[t-mbon-to-action]] — DAN 直接興奮 MBON vs 壓抑 KC→MBON 突觸的雙作用假說
- [[e-r58e02]] — 本篇全體 PAM 操弄核心品系（含 `R58E02-Gal4` 與 `R58E02-lexA`）
- [[e-pam-cluster]] — PAM 族群與七條次群之即時天生與習得行為分化
- [[e-cschrimson]] — 本篇紅光活化效應器（625/627/617 nm）
- [[e-gtacr1]] — 本篇 optoPAD 沉默 PAM 用 `UAS-GtACR`（未明寫亞型）
- [[e-gr64f-gal4]] — 圖 6F 與 `R58E02` 共活化測試天生甜味吸引與 PAM 趨避之競爭
- [[e-mb043c]] — 圖 5C 測試 PAM-α1 學習正向、空間偏好與運動無雙對照顯著效應
- [[c-performance-index]] — 四象限學習 PI 與空間光偏好 PI（末 5 s / 25 s / 30 s 平均）
- [[c-appetitive-memory]] — 光遺傳食慾嗅覺學習及測驗期重啟 PAM 壓過習得趨近
- [[c-operant-conditioning]] — 作者明言 optoPAD 閉環進食設計可能混入操作型制約
- [[s-takemura-2017-alpha-lobe-connectome]] — 本篇雙機制模型與「測驗期重啟 DAN 削弱學習」之直接前作
- [[s-toshima-2026-individual-dan-multifunction]] — 幼蟲端單一 DAN 同時調控學習與即時行為之對照
- 待開頁面：`e-optopad`、`e-mb441b`、`e-mb056b`、`e-mb301b`、`e-mb042b`、`e-mb196b`、`e-mb213b`

## 出處

Lozada-Perdomo, F. V., Chen, Y., Jacobs, R. V., Yeo, J., Yang, M., Bhalerao, J., & Devineni, A. V. (2025). Dual roles of *Drosophila* reward-encoding dopamine neurons in regulating innate and learned behaviors. *iScience*, 28(11), 113817. https://doi.org/10.1016/j.isci.2025.113817

本篇為 CC BY 4.0 開放取用文章（© 2025 The Author(s), Published by Elsevier Inc.），圖片可依授權自由使用與重製，每張圖均已標明出處。全文請至 <https://pmc.ncbi.nlm.nih.gov/articles/PMC12661156/> 免費閱讀。
