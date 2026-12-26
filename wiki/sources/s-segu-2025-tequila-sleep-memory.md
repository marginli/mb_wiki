---
title: "Tequila, the Serine Protease, Is Involved in Sleep-Dependent Memory Consolidation in Drosophila"
citation: "eNeuro 12(8), ENEURO.0566-24.2025 (2025). doi: 10.1523/ENEURO.0566-24.2025 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12501825/)"
created: 2026-12-27
updated: 2026-12-27
tags: [source, active, mb-memory-dynamics, sleep-arousal]
confidence: medium
---
<!-- 本機 PDF：papers/2025-Tequila,%20the%20Serine%20Protease,%20Is%20Involved%20in%20Sleep-Dependent%20Memory%20Consolidation%20in%20Drosophila.pdf -->

# Tequila, the Serine Protease, Is Involved in Sleep-Dependent Memory Consolidation in *Drosophila*

**絲胺酸蛋白酶 Tequila 參與果蠅睡眠依賴型記憶鞏固**

| 欄位 | 內容 |
|---|---|
| 出處 | eNeuro 12(8), ENEURO.0566-24.2025 (2025). doi: 10.1523/ENEURO.0566-24.2025 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12501825/) |
| 日期 | 刊期 2025 年 8 月（收稿 2024-12-12・修訂 2025-06-27・接受 2025-07-02） |
| 通訊作者 | Nisha N. Kannan（nishankannan@iisertvm.ac.in） |
| 作者 | 共 3 人：Aishwarya Segu、Shrutika Sansaria、Nisha N. Kannan |
| 機構 | Chronobiology Laboratory, School of Biology, Indian Institute of Science Education and Research (IISER) Thiruvananthapuram（印度喀拉拉邦） |
| 資料庫 | 自寫 Python 3.10.14 睡眠片段化分析腳本公開於 GitHub（`https://github.com/Aishwarya-segu/Light-and-deep-sleep-fragmentation-analysis-in-Drosophila.git`）；原始行為與 DAM2 數據未公開 |
| 補充資料 | Extended Data Fig. 1-1、Extended Data Fig. 4-1（**本機 PDF 未附，未取得**） |
| 編輯／審查 | 未具名（*eNeuro* 雙盲／合成審查制，本 PDF 未載編輯與審查人姓名） |

> 本篇歸入「記憶寫入之後（`mb-memory-dynamics`）」與「睡眠與激發狀態（`sleep-arousal`）」兩問題群，直接對話本庫 [[t-sleep-and-memory]] 與 [[c-sleep-regulation]]。**本篇為 CC BY 4.0 開放取用**（Copyright © 2025 Segu et al.），五張主圖以 300 dpi 裁切重製並逐張標明出處與授權。`confidence: medium`：因本篇缺乏遺傳救援與第二突變等位、Y 迷宮野生型對照組 24 小時表現指數基準極低（中位數僅約 +0.05）、蕈狀體敲低 `tequila` 並未破壞睡眠卻損害長期記憶，且正文與圖面存在逾十處重大數據與統計矛盾（詳見第五節稽核）。

---

## 為什麼重要

果蠅絲胺酸蛋白酶基因 *tequila*（`teq`）早在 2006 年（Didelot et al. 2006）即被確立為蕈狀體（[[e-mushroom-body]]）嫌惡長期記憶（LTM）所必需，後來也陸續與胰島素樣訊號（dILP）調控壽命（Huang et al. 2015）及營養依賴型記憶（Plaçais & Preat 2013）相連。本庫先前收錄 [[s-krashes-2008-appetitive-ltm-single-session]] 時已見文獻多次引用 *tequila*，但本篇是庫內首度以 *tequila* 作為主角的第一手來源，並把視角拉向「睡眠品質（片段化）」與「趨向（蔗糖獎賞）長期記憶鞏固」的交叉點。

作者發現，回交 7 代的 *tequila* 低效突變株 `tequila^f01792` 總睡眠時長反而較野生型 [[e-w1118]] **增加**（主要在夜間），但在 2 天齡雄蠅即出現明顯的**日間睡眠片段化**（日間睡眠段數增加、平均段長縮短），並伴隨 Y 迷宮 24 小時蔗糖獎賞 LTM 顯著受損（3 小時短期記憶正常）。餵食 GABA-A 促效劑 Gaboxadol（THIP，0.1 mg/ml）改善 `tequila^f01792` 雄蠅的日間睡眠與平均段長後，24 小時 LTM 亦顯著回升，且同步施以 48 小時機械剝奪睡眠會消除此救援效果；然而，以 [[e-mb247-gal4]] 專一在蕈狀體敲低 *tequila* 雖損害 24 小時 LTM，卻未重現日間睡眠片段化，顯示 *tequila* 影響睡眠品質的迴路位於蕈狀體以外。

在本庫的知識座標中，本篇為 [[t-sleep-and-memory]] 與 [[c-sleep-regulation]] 增添了一個「總睡眠量增加、但日間片段化仍伴隨 LTM 受損，且可由 THIP 改善」的案例，與 [[s-kumar-2026-amp-sleep-plasticity]]（THIP 救回 Bomanin 突變株記憶）及 [[s-yan-2026-pam-dpm-sleep-ltm]]（鞏固期睡眠片段化損及 LTM）互相呼應。但本庫稽核同時揭露本篇多處嚴重報告與統計瑕疵——特別是**Significance Statement 稱總睡眠不受影響卻與圖 1–2 直接矛盾、圖 5B 與 5D 圖面明明標出 `***` 顯著差異但圖說宣稱「無顯著差異」（且未拆日夜睡眠）、圖 2A–B 20 天齡雄雌兩組出現一字不差的 `t(46) = 3.236`**——引用本篇結論時務必審慎區分實證與推論。

## 論文摘要（原文與中譯）

> Sleep is a vital physiological phenomenon observed among almost all organisms. Although its exact purpose remains elusive, sleep has been linked to memory consolidation. In our present study, we investigated the role of sleep quality on sleep-dependent memory consolidation. Previous studies have shown that *tequila*, a serine protease, affects long-term memory (LTM) consolidation in flies. In the present study, we identified that the hypomorphic mutation in the *tequila* gene (*tequila*^f01792) leads to increased daytime sleep fragmentation at a very early age in male flies. Intrigued by this observation, we delved into further understanding the role of *tequila* in sleep-dependent memory consolidation by manipulating sleep duration using pharmacological methods such as GABA-A agonist. Inducing sleep using GABA-A agonist resulted in improved sleep during the day. This further led to a significant improvement in the LTM of these flies when compared with the vehicle-treated flies. In conclusion, daytime-dependent sleep fragmentation is possibly one of the reasons behind the LTM deficit observed in *tequila*^f01792 flies. Furthermore, we observed that these flies had disturbed sleep only during the daytime, whereas in the night the flies had increased sleep duration. The increased sleep fragmentation during the daytime possibly leads to memory impairment and rescuing sleep fragmentation partially rescues memory consolidation. These outcomes suggest that the *tequila* gene is involved in sleep-dependent memory consolidation.

**中譯**（本節為忠實翻譯，非自撰內容）：

睡眠是在幾乎所有生物中都能觀察到的重要生理現象。雖然其確切目的仍未完全明瞭，睡眠已被證實與記憶鞏固有關。在本研究中，我們探討睡眠品質在睡眠依賴型記憶鞏固中的角色。先前研究顯示，絲胺酸蛋白酶 *tequila* 影響果蠅的長期記憶（LTM）鞏固。在本研究中，我們發現 *tequila* 基因的低效突變（`tequila^f01792`）會導致雄果蠅在非常年輕時即出現日間睡眠片段化增加。受此觀察啟發，我們進一步以藥理學方法（例如 GABA-A 促效劑）操弄睡眠時長，以探討 *tequila* 在睡眠依賴型記憶鞏固中的作用。以 GABA-A 促效劑誘發睡眠可改善日間睡眠，進而使這些果蠅相較於溶劑對照組在 LTM 上出現顯著改善。總結而言，日間睡眠片段化可能是 `tequila^f01792` 果蠅出現 LTM 缺損的原因之一。此外，我們觀察到這些果蠅僅在日間睡眠受擾，夜間睡眠時長反而增加。日間睡眠片段化增加可能導致記憶受損，而挽救睡眠片段化可部分挽救記憶鞏固。這些結果提示 *tequila* 基因參與睡眠依賴型記憶鞏固。

---

## 科普文

想像你每天睡足九小時，總時數比別人都長，但白天午休時每過幾分鐘就驚醒一次、完全無法連貫熟睡——這會不會害你記不住昨天學到的事？過去科學家研究「睡眠與記憶」時，多半用粗暴的通宵剝奪睡眠或觀察「睡得太少」的突變果蠅，較少碰到「總睡眠時間反而變多、卻因為白天睡得太碎而記不住」的例子。

2025 年這篇研究盯上一個名為 *tequila* 的果蠅基因（它製造一種切斷蛋白質的酵素「絲胺酸蛋白酶」，前人早已知道壞掉它會讓果蠅留不住 24 小時長期記憶）。作者把 *tequila* 功能變弱的突變果蠅（`tequila^f01792`）放進紅外線活動監測管（連續不動超過 5 分鐘記為一段睡眠），追蹤牠們在 2、10、20、30 天齡的日夜睡眠。結果出現一個有趣的反差：不論公母、不分年齡，突變果蠅的「總睡眠時間」竟然比正常果蠅還多，夜間甚至睡得更長更穩；唯獨在「白天」，剛成年（羽化）2 天的年輕雄蠅與雌蠅都出現明顯的睡眠片段化（白天醒醒睡睡的次數大增、每一小覺的平均長度變短；10 至 30 天齡雌蠅則呈現分化）。同時，在 Y 型迷宮（讓飢餓雄蠅學「哪種氣味配高濃度糖水」）測驗裡，這些突變雄蠅 3 小時短期記憶無礙，但 24 小時長期記憶顯著下滑。

如果記憶變差真的是「白天睡太碎」惹的禍，那幫牠們把白天的覺補穩，記憶會不會回來？作者在飼料裡加入一種能增強大腦抑制訊號的助眠藥物——GABA-A 受體促效劑 Gaboxadol（簡稱 THIP，0.1 mg/ml），結果突變雄蠅白天睡得更久、平均每段睡眠拉長，24 小時糖水記憶也跟著顯著回升；更關鍵的是，如果餵藥的同時把管子放在搖晃器上連續 48 小時不讓牠們睡覺，記憶回升的效果就完全消失。**這組搖晃對照支持救回記憶的是藥物帶來的睡眠改善，而不是藥物本身的直接作用。**

接著作者追問：這個基因究竟是在學習中樞「蕈狀體（mushroom body）」裡同時管睡眠和記憶，還是分頭行事？他們用遺傳工具（`MB247-GAL4`）只在學習中樞蕈狀體裡調低 *tequila* 基因表現，結果果蠅的 24 小時記憶一樣壞掉，卻沒有出現日間睡眠片段化。作者據此推測，*tequila* 在蕈狀體裡管記憶，影響睡眠品質的開關則藏在蕈狀體以外的其他腦區。

不過，這篇論文有幾個讀起來必須格外打折的硬傷。第一，作者自己承認手邊只有唯一一個突變株、還沒做把正常基因補回去的「遺傳救援」，而且蕈狀體調低 *tequila* 照樣壞了記憶，表示 *tequila* 至少有一條不靠睡眠的直接記憶路徑，本篇卻沒測 THIP 能不能救這一組，且 THIP 給藥落在訓練前而非訓練後鞏固期。第二，Y 迷宮實驗裡，正常野生型果蠅的 24 小時記憶中位數其實低到只有約 0.05（滿分 1.0、0 代表完全隨機、負值代表反而略為避開糖水氣味），而突變果蠅掉到負值（約 −0.09），基準分數這麼貼近零讓記憶改善的實質幅度相當有限。第三，細看原文圖表與文字會發現多處明顯的粗心矛盾——例如圖 5B 與 5D 圖面明明標著三顆星（顯著差異），圖說卻寫著「沒有顯著差異」。**因此，這篇提供了「睡眠片段化與 *tequila* 記憶缺損相關、且 THIP 誘眠可改善」的初步線索，但因果鏈條與數據嚴謹度仍有明顯缺口。**

---

## 專業文

### 一、概述

- **主要問題：** 已知絲胺酸蛋白酶基因 *tequila* 的低效突變株 `tequila^f01792` 損害果蠅嫌惡長期記憶（Didelot et al. 2006），但 *tequila* 是否調控睡眠量與睡眠品質（片段化）、是否同樣為趨向（糖獎賞）長期記憶所需，以及藥理改善睡眠能否挽救其長期記憶缺損？
- **重要性：** 在既有睡眠—記憶文獻多聚焦「總睡眠時長不足」（如 *dunce*、*rutabaga*、睡眠剝奪）的背景下，檢驗「總睡眠反增、僅日間片段化」表型對趨向 24 h LTM 的影響，並以 THIP 誘眠搭配機械睡眠剝奪驗證睡眠媒介角色，同時以 `MB247-GAL4` 拆解蕈狀體與非蕈狀體功能分工。
- **發表當時的領域現狀（2025 年）：** 果蠅睡眠與記憶鞏固的雙向關聯已由多項研究確立（Donlea et al. 2011；Dissel et al. 2015；Chouhan et al. 2021；Lei et al. 2022），包含以 GABA-A 促效劑 THIP 誘眠拯救 *dunce*、*rutabaga* 與阿茲海默症模型記憶（Dissel et al. 2015, 2017）。*tequila* 先前已知於蕈狀體參與嫌惡 LTM（Didelot et al. 2006）、營養依賴記憶（Plaçais & Preat 2013）及透過降低 dILP2 胰島素訊號延長壽命（Huang et al. 2015），而 `dILP2/3/5` 三突變亦呈現日間少眠、夜間多眠（Metaxakis et al. 2014），惟 *tequila* 本身的睡眠表型與趨向 LTM 尚未見系統報告。

### 二、方法

```mermaid
flowchart TD
    A["品系與飼養<br/>25 °C、65–70% RH、12:12 LD<br/>tequila^f01792 回交 w1118 7 代（BDSC 18473）<br/>MB247-GAL4（回交）× TRiP.GL01328（BDSC 41896）"] --> B["DAM2 紅外線睡眠監測（Figs. 1–3, 5）<br/>5 mm 管、每組 25–32 隻、連測 5 天<br/>>5 min 不動＝睡眠；SCAMP＋自寫 Python 拆<br/>淺眠（5–<10 min）與深眠（>10 min）；測 2/10/20/30 d 雄雌"]
    A --> C["Y 迷宮趨向嗅覺記憶（Figs. 1I–J, 4F–G, 5E–F）<br/>僅測 2–5 d 雄蠅（60–75 隻/組，5–15 重複）<br/>1% 瓊脂飢餓 12 h；OCT/MCH (1:1000) + 2 M 蔗糖<br/>CS− 2 min → 休 5 min → CS+ 2 min；測 3 h STM / 24 h LTM（90 s 選擇）"]
    A --> D["THIP 藥理誘眠與機械剝奪（Fig. 4）<br/>0.1 mg/ml THIP vs MilliQ 溶劑<br/>睡眠：2 d 基線＋24 h 給藥（25–32 隻）<br/>記憶：36 h 給藥＋12 h 含藥飢餓（6–7 重複）<br/>剝奪：搖晃器 48 h 給藥＋12 h 含藥飢餓（n=3）"]
    B & C & D --> E["統計分析（GraphPad Prism 10.2）<br/>KS 常態檢定（n=3–4 用 Shapiro-Wilk）<br/>t test / Mann-Whitney；多組 ANOVA/Tukey 或 Kruskal-Wallis/Dunn"]
```

- **果蠅品系：** 對照 `w^1118`（BDSC 5905）；低效突變 `w^1118; PBac{WH}tequila^f01792`（BDSC 18473，回交 `w^1118` 7 代）；`MB247-Gal4`（回交，Jishy Varghese 贈）；`tequila^RNAi`（`y^1 v^1; P{TRiP.GL01328}attP40`，BDSC 41896，Table 1 註明 `backcrossed with TRiP control`）。單親本對照均與 `w^1118` 雜交。
- **睡眠量測：** DAM2（5 mm 管，每條件 25–32 隻，20 日齡 `tequila^f01792` 雌蠅 n = 20），連測 5 天 LD，>5 min 不動定義為睡眠；SCAMP 計算總睡眠、平均段長、段數與睡眠曲線，自寫 Python 腳本將片段分為淺眠（5 至 <10 min）與深眠（>10 min）。
- **Y 迷宮趨向嗅覺記憶：** 依 Mohandasan et al. (2022) 修改，**僅測 2–5 天齡雄蠅**（因訓練前 12 h＋訓練後 24 h 合計 36 h 飢餓期間雌蠅產卵孵化液化培養基致死）。每組 60–75 隻，1% 瓊脂飢餓 12 h；氣味 OCT 與 MCH（礦物油 1:1,000，20 µl 濾紙飽和 20 min），CS− 2 min → 1% 瓊脂休 5 min → CS+（配 2 M 蔗糖）2 min；測驗前適應 60 s、選擇 90 s。表現指數 PI = (Half PI 1 + Half PI 2) / 2，範圍 −1 至 +1（+1 為完全趨向 CS+）；5–15 重複（THIP 記憶 6–7 重複；機械剝奪僅 3 重複，每重複 60–80 隻）。
- **THIP 處理與睡眠剝奪：** 0.1 mg/ml Gaboxadol（THIP）對照 MilliQ 水溶劑。睡眠實驗：2 天齡雄蠅錄 2 天基線後換含藥管錄 24 h。記憶實驗：方法節寫給藥 36 h＋含藥 1% 瓊脂飢餓 12 h（合計 48 h），但結果節第 9 頁寫「於飢餓期**前**給藥 48 h」；機械剝奪則將含藥管置於搖晃器 48 h 後再含藥飢餓 12 h（合計 60 h）。

### 三、結果

#### 3.1 2 天齡 `tequila^f01792` 突變株夜間增眠、日間睡眠片段化，且雄蠅 24 h 趨向 LTM 受損（圖 1）

![Figure 1：2 天齡 tequila^f01792 突變株日夜睡眠參數與雄蠅趨向 LTM／STM](../../assets/segu2025-fig1.jpg)

<small>圖片出處：Segu, Sansaria & Kannan. *eNeuro* 12(8):ENEURO.0566-24.2025 (2025)，Figure 1。CC BY 4.0 授權；全文見 [PMC12501825](https://pmc.ncbi.nlm.nih.gov/articles/PMC12501825/)。</small>

> **原圖說（Figure 1）：** Mutation of *tequila* gene alters sleep quality of flies. A, B, Sleep in minutes for every 30 min over a period of 24 h under LD for 2-d-old *w*^1118 and *tequila*^f01792 flies. A and B depict the sleep profile of male and female flies, respectively. C, Quantified day and night sleep in minutes of 2-d-old male *w*^1118 and *tequila*^f01792 flies. D, Quantified day and night sleep in minutes of 2-d-old female *w*^1118 and *tequila*^f01792 flies. E, F, Quantified mean sleep bout duration in min for 2-d-old male and female *w*^1118 and *tequila*^f01792 flies, respectively. G, H, Average sleep bout number for 2-d-old male and female *w*^1118 and *tequila*^f01792 flies, respectively. I, LTM performance index using pavlovian appetitive olfactory memory of *w*^1118 and *tequila*^f01792 flies. A significant decrease in memory is observed in *tequila*^f01792 flies. J, STM performance index using operant appetitive olfactory memory of *w*^1118 and *tequila*^f01792 flies. Extended Data Figure 1-1 supports this figure.

**圖說中譯：** *tequila* 突變改變果蠅睡眠品質。A、B，2 天齡雄、雌 `w^1118` 與 `tequila^f01792` 24 h 睡眠曲線。C、D，2 天齡雄、雌日／夜間睡眠時長（雄夜間 `t(61)=8.135, p<0.001`、日間 `ns`；雌日間 `t(53)=3.319, p=0.002`、夜間 Mann–Whitney `p<0.001`）。E、F，平均睡眠段長（雄日間下降 `t(59)=4.213, p<0.001`、夜間上升 `p<0.001`；雌日間下降 `p=0.03`、夜間上升 `p<0.001`）。G、H，平均睡眠段數（雄日間上升 `t(61)=7.041, p<0.001`、夜間 `ns`；雌日間上升 `t(52)=10.97, p<0.001`、夜間下降 `t(51)=4.652, p<0.001`）。I、J，雄蠅趨向 24 h LTM（`t(28)=3.599, p=0.001`）與 3 h STM（`ns`）。

**解讀：**
1. **LTM 基準分數極低且突變組為負值：** 從圖 1I 判讀，對照組 `w^1118` 的 24 h LTM 中位數僅約 **+0.05**（四分位距約 +0.01 至 +0.19，部分點低於 0），而 `tequila^f01792` 中位數跌至約 **−0.09**（範圍約 −0.23 至 +0.08，n 推算約每組 15，`df = 28`）；圖 1J 3 h STM 中位數亦僅約 +0.04 vs +0.06。Y 迷宮在 `w^1118` 背景下的訊號微弱，加上 Extended Data Fig. 1-1C 稱突變株總活動量下降（未取得），本篇未做氣味／蔗糖先天偏好對照。
2. **兩處原文不一致：** 圖 1J（以及後述圖 5E–F）圖說誤把古典巴夫洛夫式制約寫成 **`operant`（操作型）**；圖 1H 雌蠅日間段數圖面標 **`**`**，但正文寫 `t(52) = 10.97, p < 0.001`（圖 2D Day 2 同一批資料則標 `***`）。

#### 3.2 跨年齡（2、10、20、30 天齡）總睡眠與睡眠段數、段長之性別分化（圖 2–3）

![Figure 2：2 至 30 天齡雄雌 tequila^f01792 突變株總睡眠與日夜間睡眠段數](../../assets/segu2025-fig2.jpg)

<small>圖片出處：Segu, Sansaria & Kannan. *eNeuro* 12(8):ENEURO.0566-24.2025 (2025)，Figure 2。CC BY 4.0 授權；全文見 [PMC12501825](https://pmc.ncbi.nlm.nih.gov/articles/PMC12501825/)。</small>

> **原圖說（Figure 2）：** Mutation of *tequila* gene leads to an increase in sleep fragmentation at an early age in flies. A, B, Total sleep duration in minutes of male and female *w*^1118 and *tequila*^f01792 flies across four different ages, namely, 2, 10, 20, and 30 d old. An increase in total sleep is observed in *tequila*^f01792 flies across all ages. In Day 20, *tequila*^f01792 female the sample size of flies was 20. C, D, Quantified average number of sleep bouts in the day for male and female *w*^1118 and *tequila*^f01792 flies across four different ages, namely, 2, 10, 20, and 30 d old. E, F, Quantified average number of sleep episodes in the night for male and female *w*^1118 and *tequila*^f01792 flies across four different ages, namely, 2, 10, 20, and 30 d old.

**圖說中譯：** *tequila* 突變導致早期睡眠片段化增加。A、B，2、10、20、30 天齡雄、雌總睡眠均顯著高於對照（全年齡 `***`；20 d 雌突變 n = 20）。C、D，日間段數：雄蠅僅 2 d（`***`）與 20 d（`*`）顯著增加（10、30 d 不顯著）；雌蠅全四年齡均顯著增加（`***`）。E、F，夜間段數：雄蠅 10、20、30 d 顯著減少；雌蠅全四年齡均顯著減少。

![Figure 3：跨年齡日夜間平均睡眠段長與 10／30 天齡雌蠅淺／深眠拆分](../../assets/segu2025-fig3.jpg)

<small>圖片出處：Segu, Sansaria & Kannan. *eNeuro* 12(8):ENEURO.0566-24.2025 (2025)，Figure 3。CC BY 4.0 授權；全文見 [PMC12501825](https://pmc.ncbi.nlm.nih.gov/articles/PMC12501825/)。</small>

> **原圖說（Figure 3）：** Mutation of *tequila* gene shows sexual dimorphism in sleep fragmentation with increasing age flies. A, Quantified daytime mean sleep bout duration in minutes for 2-, 10-, 20-, and 30-d-old *w*^1118 and *tequila*^f01792 male flies, respectively. B, Quantified nighttime mean sleep bout duration in minutes for 2-, 10-, 20-, and 30-day-old *w*^1118 and *tequila*^f01792 male flies, respectively. C, Quantified daytime mean sleep bout duration in minutes for 2-, 10-, 20-, and 30-d-old *w*^1118 and *tequila*^f01792 female flies, respectively. D, Quantified nighttime mean sleep bout duration in minutes for 2-, 10-, 20-, and 30-d-old *w*^1118 and *tequila*^f01792 female flies, respectively. E, Quantified day and nighttime light and deep sleep bout duration in minutes for 10-d-old female *w*^1118 and *tequila*^f01792 flies. F, Quantified day and nighttime light and deep sleep bout duration in minutes for 30-d-old female *w*^1118 and *tequila*^f01792 flies. G, Day and night time light and deep sleep bout numbers of 10-d-old *w*^1118 and *tequila*^f01792 female flies. H, Day and night time light and deep sleep bout numbers of 30-d-old *w*^1118 and *tequila*^f01792 female flies.

**圖說中譯：** *tequila* 突變之睡眠片段化隨年齡呈現性別二態性。A、B，雄蠅日間段長於 2 d（`***`）與 30 d（`*`）顯著縮短，夜間全四年齡顯著延長（`***`）。C、D，雌蠅日間段長於 2 d 縮短（`*`），但 10 d（`**`）與 30 d（`***`）反呈顯著延長；夜間全四年齡顯著延長。E–H，10 d 與 30 d 雌蠅日夜間淺眠（5–<10 min）與深眠（>10 min）之平均段長與段數拆分。

**解讀：**
1. **⚠️ 嚴重數據複製與統計矛盾（圖 2–3）：**
   - 正文第 6 頁報出 20 天齡總睡眠時，雄蠅 `w1118(♂) vs tequilaf01792(♂)` 寫 **`t(46) = 3.236, p < 0.01`**，隔兩行雌蠅 `w1118(♀) vs tequilaf01792(♀)` 竟然出現**完全一模一樣的 `t(46) = 3.236`（`p = 0.002`）**，明顯為複製貼上錯誤！
   - 正文第 7 頁敘述 30 天齡雌蠅夜間深眠段長「增加（increased deep sleep bout duration）」，括號內卻印 **`p = 0.06`**（不顯著），而圖 3F 圖面同一組竟然標了 **`**`**！
   - 正文第 7 頁敘述圖 3H 30 天齡雌蠅「淺眠段數增加（light sleep bout numbers）」，括號內卻錯貼成 `(30-d-old, deep sleep) p < 0.001`，且圖 3H 30 天齡雌蠅自由度 `df = 60` 與圖 2B/D/F（`df = 49–50`）不符。
   - 圖 2A–B 縱軸把 `Total` 拼錯為 **`Totol sleep (min)`**，且 20 天齡雄蠅（`p < 0.01`）與 20 天齡雌蠅（`p = 0.002`）在圖 2A–B 圖面皆標 `***`。
2. **數據重用與未校正多時間點：** 2 天齡資料直接重用於圖 1 與圖 2–3（同一組 `t` 值與 `df`），且四個年齡均各做獨立 *t* test／Mann–Whitney 而未採 two-way ANOVA 或多重比較校正。

#### 3.3 GABA-A 促效劑 THIP 改善雄蠅日間睡眠並回升 24 h LTM，機械剝奪睡眠則消除救援（圖 4）

![Figure 4：THIP 誘眠對 tequila^f01792 雄蠅睡眠與 24 h 趨向 LTM 之影響及睡眠剝奪對照](../../assets/segu2025-fig4.jpg)

<small>圖片出處：Segu, Sansaria & Kannan. *eNeuro* 12(8):ENEURO.0566-24.2025 (2025)，Figure 4。CC BY 4.0 授權；全文見 [PMC12501825](https://pmc.ncbi.nlm.nih.gov/articles/PMC12501825/)。</small>

> **原圖說（Figure 4）：** Pharmacological induction of sleep, using GABA-A agonist, rescues sleep quality in male flies. A, Sleep profile of 2 consecutive days of *w*^1118 and *tequila*^f01792 flies. The first 24 h depicts the baseline sleep of *w*^1118 and *tequila*^f01792 flies. After 24 h just before the lights on, the flies were flipped to either media containing 0.1 mg/ml THIP or their vehicle control (MilliQ), and their sleep was recorded for the next 24 h. The gray shaded bar on top of the graph represents the duration of THIP treatment. B, Quantified day sleep in minutes of *w*^1118 and *tequila*^f01792 flies before and after THIP treatment. An increase in day sleep was observed in both control and experimental flies treated with THIP. C, Quantified night sleep in minutes of *w*^1118 and *tequila*^f01792 flies before and after THIP treatment. An increase in sleep was observed only in the control flies after drug treatment. D, Quantified mean sleep bout duration of *w*^1118 and *tequila*^f01792 flies before and after THIP treatment. An increase in sleep bout duration was observed in both control and experimental flies post-drug treatment. E, Average sleep bout number of *w*^1118 and *tequila*^f01792 flies before and after THIP treatment. F, Performance index for pavlovian appetitive olfactory memory of *w*^1118 and *tequila*^f01792 flies before and after THIP treatment. *tequila*^f01792 flies showed an increase in the performance index post 0.1 mg/ml of THIP ingestion. G, Performance index of *w*^1118 and *tequila*^f01792 flies who underwent mechanical sleep deprivation (sleep dep) along with 0.1 mg/ml of THIP treatment. The presence of sleep deprivation along with the drug does not improve the memory indicating it to be due to the effect of sleep and not the ingestion of the drug. Extended Data Figure 4-1 supports this figure.

**圖說中譯：** 以 GABA-A 促效劑藥理誘眠改善雄蠅睡眠品質。A，連續兩天睡眠曲線（後 24 h 給予 0.1 mg/ml THIP 或 MilliQ 溶劑）。B、C，THIP 增加兩組日間睡眠（`w^1118` `p=0.008`，`teq^f01792` `p<0.001`），夜間僅 `w^1118` 增加（`p=0.002`）。D、E，平均睡眠段長在 `teq^f01792` 顯著增加（`p<0.01`，Kruskal–Wallis + Dunn；`w^1118` 圖面為 `ns`）；平均段數下降但未達顯著（`ns`）。F，24 h 趨向 LTM：`teq^f01792 + THIP` 顯著高於溶劑組（`t(20)=2.320, p=0.03`），且與 `w^1118 + THIP` 無顯著差異（`ns`）。G，THIP 搭配 48 h 機械睡眠剝奪取消 `teq^f01792` 的記憶回升（`t(4)=7.096, p<0.002`，每組 n = 3）。

**解讀：**
1. **圖 4F 與 4G 的效應與設計落差：** 從圖 4F 判讀，`teq^f01792` 溶劑組中位數約 **−0.04**，THIP 組升至約 **+0.08**（`w^1118` 溶劑與 THIP 均約 +0.04，*p* = 0.03 僅為勉強跨門檻，且對 4 組僅用未校正的兩組 unpaired *t* test，自由度 `df = 20` 推算每組 n = 11，但方法節第 3 頁寫 THIP 記憶為 `6–7` 重複！）。圖 4G 每組僅 **n = 3**（`df = 4`），無剝奪組 `w^1118 + THIP` 與 `teq^f01792 + THIP` 中位數均高達約 +0.24–0.25（遠高於圖 4F 的 +0.04–0.08），而機械剝奪把 `teq^f01792 + THIP` 拉回約 −0.05（`w^1118 + THIP + SD` 亦掉至約 +0.06，但標 `ns`）。
2. **四處原文自身矛盾：** (1) 圖 4D 圖說寫「對照組與實驗組平均段長皆增加」，但圖 4D 圖面與正文第 7 頁明寫對照組為 **`ns`**；(2) 正文第 9 頁對圖 4G 寫出統計上不可能存在的 **`unpaired t test followed by Tukey's multiple comparison`**，且將比較組名誤植為 `tequilaf01792 vs tequilaf01792 + THIP`（圖 4G 四組皆給 THIP，實為 `teq^f01792 + THIP` vs `teq^f01792 + THIP + Sleep Dep`）；(3) THIP 處理時間在方法節為 `36 h + 12 h 含藥飢餓`（48 h），結果節寫「飢餓前 48 h」，機械剝奪組寫「48 h 搖晃＋12 h 含藥飢餓」（60 h），且圖 4A 基線圖說寫 24 h（圖面亦畫 1 天基線）與方法節寫 2 天基線矛盾；圖 4B–E 圖說稱 `before and after THIP`，實為獨立的「溶劑對照組 vs THIP 組」；(4) THIP 給藥全落在訓練前而非訓練後 24 h 鞏固期。

#### 3.4 蕈狀體專一敲低 *tequila* 損害 24 h LTM，惟圖 5B、5D 與正文宣稱「不影響睡眠」矛盾（圖 5）

![Figure 5：MB247-GAL4 敲低 tequila 對雄蠅睡眠與趨向 STM／LTM 之影響](../../assets/segu2025-fig5.jpg)

<small>圖片出處：Segu, Sansaria & Kannan. *eNeuro* 12(8):ENEURO.0566-24.2025 (2025)，Figure 5。CC BY 4.0 授權；全文見 [PMC12501825](https://pmc.ncbi.nlm.nih.gov/articles/PMC12501825/)。</small>

> **原圖說（Figure 5）：** Downregulation of *tequila* in the MB does not affect sleep quality in male flies. A, Sleep in minutes for every 30 min over a period of 24 h averaged across 5 d under LD for 2-d-old *MB247-Gal4* > *w*^1118, *w*^1118 × *teq*RNAi, *MB247-Gal4* > *teq*RNAi flies. B, Total sleep duration of *MB247-Gal4* > *w*^1118, *w*^1118 × *teq*RNAi, *MB247-Gal4* > *teq*RNAi flies. No significant difference in sleep duration was observed. C, Average sleep bout numbers of *MB247-Gal4* > *w*^1118, *w*^1118 × *teq*RNAi, *MB247-Gal4* > *teq*RNAi flies across 5 d. No significant difference was observed. D, Mean sleep bout duration of *MB247-Gal4* > *w*^1118, *w*^1118 × *teq*RNAi, *MB247-Gal4* > *teq*RNAi of 2-d-old flies averaged across 5 d. No significant difference in sleep duration was observed. E, STM performance index using operant appetitive olfactory memory of *MB247-Gal4* > *w*^1118, *w*^1118 × *teq*RNAi, *MB247-Gal4* > *teq*RNAi of 2-d-old flies. F, LTM performance index using operant appetitive olfactory memory of *MB247-Gal4* > *w*^1118, *w*^1118 × *teq*RNAi, *MB247-Gal4* > *teq*RNAi of 2-d-old flies.

**圖說中譯：** 在蕈狀體下調 *tequila* 不影響雄蠅睡眠品質。A，三組基因型 5 天平均 24 h 睡眠曲線。B–D，總睡眠時長、平均段數與平均段長（圖說皆稱無顯著差異，但圖面見多處 `***`）。E、F，3 h STM（`ns`）與 24 h LTM（`MB247-Gal4 > teqRNAi` 顯著低於 `MB247-Gal4 > w^1118` `p = 0.003` 及 `w^1118 × teqRNAi` `p = 0.03`，ANOVA + Tukey）。

**解讀：**
1. **⚠️ 圖說與圖面矛盾且未拆日夜睡眠：** 圖 5B 與 5D 圖說均籠統寫「`No significant difference in sleep duration was observed`」（5D 還將 `mean sleep bout duration` 誤寫成 `sleep duration`），但實看圖面，`MB247-GAL4 > teqRNAi`（中位數約 1,240 min）與 `teqRNAi × w^1118`（約 1,250 min）皆顯著高於 `MB247-GAL4 > w^1118`（約 1,015 min，兩條線皆標 **`***`**，僅與 `teqRNAi/+` 為 `ns`），圖 5D 在 `MB247/+`（約 82 min）與 `MB247 > teqRNAi`（約 120 min）間亦標 **`***`**。正文依果蠅雙親本慣例稱「未同時異於兩對照組」，但完全未討論 `teqRNAi/+` 遺傳背景自身即較 `MB247/+` 多睡逾 200 分鐘，且圖 5 僅報 24 h 全天指標而未拆分日夜（無法排除日夜反向變化抵銷）。
2. **其他圖 5 瑕疵與核心邏輯張力：** (1) 圖 5A 橫軸刻度誤印為 **`00  00  12  00  00`**（應為 `00  06  12  18  00`）；(2) 圖 5E–F 再次誤寫 `operant`，且圖 5F 兩對照組 LTM 中位數達約 +0.40 與 +0.19（遠高於圖 1I 與 4F 的 +0.04–0.05），實驗組 `MB247 > teqRNAi` 僅約 5 個點（中位數約 0.00、兩個點低至 −0.50）；(3) 本實驗未搭配 `Gal80^ts`、未驗證 `teqRNAi` 敲低效率（qPCR），也未測試 THIP 能否救回 `MB247 > teqRNAi` 的 LTM，而 `MB247 > teqRNAi` 既未造成日間睡眠片段化卻損害 LTM，反過來削弱了「*tequila* 主要透過睡眠品質影響 LTM」的單一解釋。

| 實驗模組 | 對象與條件 | 主要量化結果（圖上判讀標「約」） | 樣本數與統計 |
|---|---|---|---|
| 2 天齡睡眠（Fig. 1C–H） | `w^1118` vs `teq^f01792`（雄、雌） | 雄：夜間睡眠增（`p<0.001`）、日間段長縮短（`p<0.001`）、日間段數增（`p<0.001`）；雌：日夜睡眠均增、日間段長縮短（`p=0.03`） | 每組 25–32 隻（`df=51–61`）；unpaired *t* / Mann–Whitney |
| 趨向記憶（Fig. 1I–J） | 2–5 d 雄蠅 Y 迷宮（2 M 蔗糖） | 24 h LTM：`w^1118` 中位數約 **+0.05** vs `teq^f01792` 約 **−0.09**（`t(28)=3.599, p=0.001`）；3 h STM `ns`（約 +0.04 vs +0.06） | 推算每組 n≈15（LTM）；STM 約 7–8 重複 |
| THIP 睡眠與 LTM 救援（Fig. 4） | 0.1 mg/ml THIP vs MilliQ（雄） | 兩組日間睡眠均增（`p=0.008 / <0.001`）；`teq^f01792` 平均段長增（`p<0.01`）、段數 `ns`；LTM 由約 **−0.04** 升至約 **+0.08**（`t(20)=2.320, p=0.03`）；加 48 h 剝奪跌回約 **−0.05**（`t(4)=7.096, p<0.002`） | 睡眠 25–32 隻；LTM `df=20`（與方法寫 6–7 矛盾）；剝奪 n = 3 |
| 蕈狀體敲低（Fig. 5） | `MB247-GAL4 > teqRNAi`（雄） | 睡眠未見日間片段化（但圖 5B、5D 對 `MB247/+` 標 `***`）；3 h STM `ns`；24 h LTM 顯著下降（`p=0.003` vs `MB247/+`、`p=0.03` vs `teqRNAi/+`） | 睡眠 ~25–32 隻；記憶每組約 5–6 重複；ANOVA + Tukey |

> 依正文與 Figure 1–5 整理；圖面中位數判讀均標「約」。

### 四、討論

1. **總睡眠增加卻日間片段化（證據強度：中）：** 在 2 天齡雄蠅中，夜間增眠伴隨日間段長縮短與段數增加，且以 `w^1118` 回交 7 代，現象本身具一致性，作者將其連結到 `tequila` 調控 dILP 胰島素訊號的文獻（Metaxakis et al. 2014；Huang et al. 2015）屬合理假說（但未實測 dILP）。
2. **THIP 誘眠拯救 LTM 與機械剝奪對照（證據強度：中弱）：** 雖然 THIP 同時改善日間睡眠與 LTM、且機械剝奪取消效果，但 `w^1118` 在圖 1I 與 4F 的基準 PI 僅 +0.04–0.05、圖 4F 統計顯著性僅勉強達標（`p = 0.03` 且未做多組校正）、圖 4G 僅 n = 3 且非剝奪組基準驟跳至 +0.25，整體穩健度有限。
3. **蕈狀體內外分工（證據強度：弱至中）：** `MB247 > teqRNAi` 在不引發日間睡眠片段化的前提下仍損害 24 h LTM，反而證明 *tequila* 在蕈狀體有不依賴睡眠品質的直接記憶角色；加上未做遺傳救援、未測第二突變等位、未驗證 RNAi 效率與未加 `Gal80^ts`，無法確立睡眠片段化為 `teq^f01792` 記憶缺損的充分或主要原因。

### 五、問題與限制

1. **作者自陳之限制：** 僅測試單一突變等位 `tequila^f01792`、缺乏功能基因遺傳救援；未以其他促眠工具（如血清素或遺傳誘眠）交叉驗證；未能排除 THIP 是否透過補回蕈狀體 GABA-A 受體訊號直接作用；未定位介導睡眠片段化的非蕈狀體神經元。
2. **實驗設計缺口：** 全篇記憶實驗僅測雄蠅、未測嗅覺與蔗糖先天趨向對照；THIP 給藥落在訓練前而非訓練後鞏固期；`MB247 > teqRNAi` 未拆分日夜睡眠、缺乏 `Gal80^ts` 無法排除發育期效應、未驗 qPCR 敲低效率、亦未測 THIP 能否救回該組；Extended Data Fig. 1-1 與 4-1 未取得。
3. **（本庫稽核）十二處重大單篇自身不一致與統計報告瑕疵：**
   - ⚠️ **Significance Statement 與正文結果直接矛盾：** p. 1 寫 `tequilaf01792` 突變株「`showed no effect on sleep duration`」，與圖 1C–D、圖 2A–B 全年齡雄雌總睡眠顯著增加（`p < 0.001`）完全牴觸（另 Significance Statement 與 Discussion 反覆宣稱「`for the first time`」展示睡眠品質對記憶鞏固的重要性，屬過度宣稱）。
   - ⚠️ **圖 5B、5D 圖說與圖面星號矛盾：** 圖說宣稱無顯著差異，但圖 5B 與 5D 圖面均對 `MB247-GAL4 > w^1118` 標出 **`***`**（且 5D 圖說將 `mean sleep bout duration` 誤寫成 `sleep duration`；正文稱未異於雙親本卻未討論 `teqRNAi/+` 背景多睡逾 200 min）。
   - ⚠️ **圖 2A–B 20 天齡雄雌統計值疑似複製貼上：** 雄蠅與雌蠅 20 天齡總睡眠報出完全相同的 **`t(46) = 3.236`**（且圖說註明 20 天齡雌突變 n = 20），且兩組在圖面均標 `***` 與正文 `p < 0.01`／`p = 0.002` 不符。
   - ⚠️ **圖 3F 30 天齡雌蠅夜間深眠段長正文報 `p = 0.06`（不顯著）卻稱為增加，且圖面標 `**`；圖 3H 30 天齡雌蠅 `df = 60` 與圖 2（`df = 49–50`）矛盾。**
   - ⚠️ **圖 4D 圖說宣稱對照與突變組平均段長皆增加，但圖面與正文對照組為 `ns`。**
   - ⚠️ **圖 4G 出現不可能的統計敘述且比較組名誤植：** 正文寫 `unpaired t test followed by Tukey's multiple comparison`（`t(4)=7.096, p<0.002`），且誤寫組名為 `tequilaf01792 vs tequilaf01792 + THIP`（四組皆給 THIP，實為無剝奪 vs 機械剝奪）。
   - ⚠️ **圖 4F 樣本數前後矛盾：** 方法節寫 THIP 記憶為 `6–7` 重複，但正文 `t(20)` 對應每組約 11 重複；且 4 組比較僅用兩組 unpaired *t* test。
   - ⚠️ **THIP 處理與基線時長多處矛盾：** 方法節寫 `36 h + 12 h 含藥飢餓`（48 h），結果節寫「飢餓前 48 h」，剝奪段寫「48 h 搖晃＋12 h 含藥飢餓」（60 h）；圖 4A 基線圖說寫 24 h（方法節寫 2 天）；圖 4B–E 圖說稱 `before and after THIP`，實為獨立組對照。
   - ⚠️ **圖 1J、5E、5F 圖說將巴夫洛夫式 Y 迷宮誤寫為 `operant`（操作型）。**
   - ⚠️ **圖 1H 圖面標 `**` 與正文 `p < 0.001`（及圖 2D 標 `***`）不符；圖 3H 淺眠段數括號誤貼 `deep sleep`。**
   - ⚠️ **圖 1J 橫軸將 `teq^f01792` 誤印為 `teq^f01972`。**
   - ⚠️ **其餘排版錯誤：** 圖 5A 橫軸誤印 `00  00  12  00  00`；圖 2A–B 縱軸誤拼 `Totol sleep`；討論節第 12 頁將 Didelot 2006 的 `LTM` 誤寫為 `LTP`。

### 六、未來

- **論文自陳的方向：** 於 `tequila^f01792` 背景執行功能基因遺傳救援；以其他非 GABA-A 促眠手段驗證睡眠品質與 LTM 的因果關係；尋找蕈狀體以外調控 `tequila` 睡眠品質的神經迴路與其與胰島素（dILP）或 GABA-A 訊號的交互作用。
- **本庫關注的後續：** 本篇直接銜接 [[t-sleep-and-memory]]（補充「日間睡眠片段化＋總睡眠增加」案例）、[[c-sleep-regulation]]（新增 DAM2／SCAMP＋淺深眠 10 min 分界一列）、[[e-mb247-gal4]] 與 [[e-w1118]]，並與 [[s-kumar-2026-amp-sleep-plasticity]] 共享 0.1 mg/ml THIP 誘眠拯救記憶的操作（可納入週日門檻回查評估 [[e-thip]] 開頁）。
- **尚未被回答的：** 在更高基準表現指數（例如標準 T 迷宮或較高 PI 的 Y 迷宮條件）下，`tequila^f01792` 與 `MB247 > teqRNAi` 的趨向 LTM 缺損是否均能被 THIP 或遺傳誘眠拯救；以及雌蠅在 10–30 天齡日間睡眠段長反增後的記憶表現為何。

---

## 相關

- [[numbers]] — 登記 `tequila^f01792` 日夜睡眠參數、Y 迷宮 LTM／STM、THIP 救援與 `MB247 > teqRNAi` 數據
- [[t-sleep-and-memory]] — 補充「日間睡眠片段化＋THIP 改善 LTM」之來源案例
- [[c-sleep-regulation]] — 補入本篇 DAM2（>5 min 不動、5–<10 min 淺眠 vs >10 min 深眠）與 0.1 mg/ml THIP 用法
- [[e-mb247-gal4]]、[[e-w1118]]、[[e-mushroom-body]] — 本篇使用之蕈狀體驅動品系與遺傳背景對照
- [[s-kumar-2026-amp-sleep-plasticity]]、[[s-yan-2026-pam-dpm-sleep-ltm]] — 同樣探討睡眠片段化或 THIP 誘眠與記憶之來源
- [[s-krashes-2008-appetitive-ltm-single-session]] — 先前提及 *tequila* 參與長期記憶之來源
- 待開頁面：`e-tequila`、[[e-thip]]、`e-dam2`

## 出處

Segu A, Sansaria S, Kannan NN (2025) Tequila, the Serine Protease, Is Involved in Sleep-Dependent Memory Consolidation in *Drosophila*. *eNeuro* 12(8): ENEURO.0566-24.2025. https://doi.org/10.1523/ENEURO.0566-24.2025

本篇為 CC BY 4.0 開放取用（Copyright © 2025 Segu et al.），圖片可依授權自由重製與散布，全文請至 [PMC12501825](https://pmc.ncbi.nlm.nih.gov/articles/PMC12501825/) 免費閱讀。
