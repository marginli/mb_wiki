---
title: 上原腦（SP：SMP／SIP／SLP／CRE）
created: 2026-12-10
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: medium
---

# 上原腦（superior protocerebrum, SP：SMP／SIP／SLP／CRE）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **神經氈（neuropil）**：腦中由分枝與突觸構成、沒有細胞體的區塊。果蠅腦被前人（Ito et al. 2014）依解剖切成數十個這樣的區塊並各給一個三到四個字母的縮寫，本頁的四個縮寫都出自那一套。
- **SMP／SIP／SLP**：上內側前腦（superior **m**edial protocerebrum）、上中間前腦（superior **i**ntermediate protocerebrum）、上外側前腦（superior **l**ateral protocerebrum）。三者位在腦的最上方，合稱「上方神經氈」（superior neuropils）。
- **CRE**：冠狀區（crepine），圍繞蕈狀體水平（內側）葉的一圈神經氈。**它傳統上不算在上方神經氈裡**，是 [[s-wang-2026-sp-convergence-divergence]] 把它併進來的。
- **蕈狀體（mushroom body, MB）／區室**：見 [[e-mushroom-body]]、[[c-mb-compartment]]。
- **MBON／DAN**：蕈狀體輸出神經元與多巴胺神經元（[[e-mbon]]、[[e-dopaminergic-neuron]]）。
- **內在神經元（intrinsic neuron）**：分枝幾乎全部落在某一個腦區之內的細胞。「有沒有內在神經元」被 [[s-wang-2026-sp-convergence-divergence]] 當成「是不是一個獨立腦區」的判準。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值。

## 是什麼

**這是蕈狀體「外面」那幾塊神經氈的合稱，而本庫的 MBON 故事幾乎都在這裡結束。** 蕈狀體的輸出神經元把軸突送出葉之後，末梢絕大多數落在 CRE、SMP、SIP、SLP 這四塊加上側角；多巴胺神經元的樹突也主要落在前四塊。**所以「MBON 把價值交給誰」這個問題，在解剖上等於「上原腦裡有什麼」。**

本庫先前一直把這四塊當成背景地名——`e-smp353-354`、`e-smp108` 這類頁面只在用語表裡交代一句「SMP 是蕈狀體外面的一個腦區，編號不是功能名」。**開這一頁的理由是：2026-12-10 收錄的 [[s-wang-2026-sp-convergence-divergence]] 第一次把這塊區域當成研究對象本身**，給了它一個族群（1,411 顆內在神經元）、一套拓樸（多對一匯入、一對多發散）與一個功能假設（把全腦多模態輸入壓成價值純量再廣播給中央複合體）。

**「SP」這個合稱是該篇的用法，不是領域共識。** 既有的命名系統（Ito et al. 2014）把 SMP、SIP、SLP 列為上方神經氈，CRE 另列。該篇把 CRE 併進來，理由有三條：CRE 與上方神經氈連結很強（其補充圖 S1B）；CRE 與 SIP 分別包覆蕈狀體的水平葉與垂直葉；**CRE 裡找不到內在神經元**，大多數「CRE 相關」細胞其實是 CRE-SMP 或 CRE-SMP-SIP 細胞。**引用「SP」時要寫清楚包不包含 CRE**，否則數字無法對齊。

## 版本與規模

| 量 | 值 | 出處與定義 |
|---|---|---|
| 包含的神經氈 | SMP、SIP、SLP、CRE（四塊） | [[s-wang-2026-sp-convergence-divergence]] 的定義；Ito et al. 2014 的原系統只把前三塊列為上方神經氈 |
| 在 SP 有突觸的片段（hemibrain 右半腦） | **11,288**，其中 **9,384** 為 well-traced | 同篇方法 2.4.2；「有突觸」的門檻是 ≥2 個突觸前或突觸後位點 |
| 內在神經元（SPIN）數 | hemibrain 右半腦 **1,411**；FlyWire 全腦 **2,844**（右 1,479 ＋ 左 1,365） | 同篇；定義為突觸有 >85% 落在 SP 內 |
| SPIN 的細胞型數 | **585 型**（hemibrain），每型平均 2.41 顆 | 同篇圖 2M；型數與細胞數可逐格驗算（見該來源頁 3.6 節） |
| SPIN 佔 hemibrain 的比例 | **約 6.3%** ※ 推論 | 1,411 / 22,500（整份資料集的神經元數見 [[e-hemibrain]]）。**分母是全資料集、分子只有右半腦，所以只能當量級參考** |
| MBON 軸突末梢落在這裡的比例 | **99%**，但**分母是「蕈狀體的葉 ＋ 這四塊 ＋ 側角」**（原文："99% of the MBON terminals are distributed in the MB lobes and five neuropils"）——**不是「99% 落在上原腦與側角」** | [[s-aso-2014-mb-architecture]]；量的是螢光訊號體積佔比，不是突觸數也不是細胞數 |
| DAN 樹突落在這裡的比例 | **90%**（CRE、SMP、SIP、SLP 四塊） | 同上 |

數值見 [[numbers]]。

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mb-architecture]] | 把蕈狀體各型神經元對位到標準腦，在 38 個腦區裡量分枝落點 | MBON 末梢 **99%** 落在蕈狀體的葉與 CRE、SMP、SIP、SLP、側角；DAN 樹突 **90%** 落在前四塊。**這是本庫「上原腦是 MBON 的出口」這句話的原始依據** |
| [[s-aso-2014-mbon-valence]] | 依姊妹篇的分布畫出概念圖（圖 15） | 提出 CRE、SMP、SIP、SLP 是「依先天與習得價值選擇適應行為」的匯聚區。**作者自稱這是假設（postulate），兩篇都沒有找出任何一顆匯聚細胞** |
| [[s-owald-2015-mbon-activity-behavior]] | 以 DenMark／Syd-1 定三型麩胺酸性 MBON 的極性 | 樹突在葉內、**輸出在葉外的 SMP 與 CRE** |
| [[s-perisse-2016-feedforward-inhibition-toggle]] | 以 DenMark 標 MVP2 樹突、GFP-Syd-1 標突觸前活化區 | 突觸前點散布在 α、β 葉，以及蕈狀體外的 **CRE 與 SIP** |
| [[s-yamada-2023-second-order-conditioning]] | hemibrain：找 MBON-α1 通往獎賞 DAN 的兩跳路徑 | 中繼站 **SMP353／SMP354 → SMP108** 全部位在 SMP（見 [[e-smp353-354]]、[[e-smp108]]） |
| [[s-aso-2023-upwind-neurons]] | hemibrain 連結數 ＋ 全細胞記錄 ＋ 行為 | 迎風神經元（UpWiN）**11 顆、5 型，位在 SMP 與 SLP**；它們同時收 MBON-α1、MBON-α3 與大量側角輸入 |
| [[s-charonitakis-2026-dishabituation-circuit]] | 依連結體畫去習慣化訊號的輸出路線（圖 10G） | GABA 性 MBON 8／9 投射到 **CRE**，而 CRE 與側角相連，作者據此提出一條把去習慣化訊號間接送往側角的路線。**該篇在 CRE 上沒有做任何操作** |
| [[s-yamagata-2026-nachr-dan-odor-choice]] | 內源性 Dα1-smOLLAS 的細胞型受限標記（圖 2J、2K） | PAM 神經元在 **CRE 與 SMP** 的蕈狀體外神經突，被標為推定的樹突／輸入富集區 |
| [[s-wang-2026-sp-convergence-divergence]] | **本庫唯一一篇以這塊區域本身為研究對象的來源。** 在 hemibrain 與 FlyWire 上定義 SP 與 SP 內在神經元（SPIN），做全腦連結分析、基序分析、傳遞物質分布與次細胞拓樸 | SPIN 1,411／2,844 顆、585 個細胞型；主要輸入來自側角、主要輸出去扇形體；**LHON → SPIN 多對一、SPIN → FBt 一對多、MBON → SPIN 多對多、mPN → SPIN 一對一**；SPIN 以麩胺酸性為主（hemibrain 47%、FlyWire 49%，全腦分別只有 21% 與 18%）。**全篇沒有任何功能實驗** |
| [[s-wang-2026-hunger-aggression-mbon11]] | 在 MBON11 的連結體圖（圖 3b、補充圖 3b）裡把這四塊**合成一個節點**，標籤明寫「上原腦 ＝ SIP ＋ SMP ＋ SLP ＋ CRE（本篇定義）」 | **上原腦是 MBON11 最大的輸出目標**：hemibrain 3,751 個突觸、FlyWire 1,957（比值 1.92），遠超過第二名的 MBON 回饋（1,521）。⚠️ **這一篇與 [[s-wang-2026-sp-convergence-divergence]] 出自同一個實驗室**（通訊作者都是西湖大學的 Yi Sun，Wenjing Wang 與 Qiantao Lv 兩人都掛名；**攻擊那一篇的參考文獻 55 就是本篇**），所以「把四塊併成一個單位」在本庫有兩篇來源**而不是兩個獨立的來源** |
| [[s-reyes-2026-vpm3-sleep-arousal]] | **庫內唯一一篇在這塊區域做區域層級量測的來源**：以 `24E06-GAL4>CaLexA` 比較睡眠剝奪與未剝奪的果蠅，直接量 **SMP/SLP**（近腳柱處）的累積活動螢光 | 剝奪組約 540、休息組約 1,000（`**`，圖 5H），即**睡眠剝奪後訊號下降**。⚠️ 兩個但書：(1) `24E06-GAL4` 同時標到 VPM3 與 VPM4，所以細胞層級的歸屬是兩者（作者自陳「無法排除 VPM4」）；(2) 量的是**落在這塊區域裡的某幾顆細胞的末梢**，不是這塊區域本身的活動。該篇正文寫 SMP/SLP、圖 5 圖說寫 SMP/SIP（該頁不一致表第 14 條） |

**庫內共十一篇**（上表十一列，2026-12-10 驗收輪補上 [[s-reyes-2026-vpm3-sleep-arousal]] 之後逐列重數）。另有 [[s-frances-2026-sugar-sensor-ltm]] 一處帶過（寫扇形體的 FB.5/6「大量輸入來自上原腦」），只是把它當成一個輸入來源提及、沒有用到它的任何資料，依開頁門檻的但書不另列一行。**十一篇裡有兩篇出自同一個實驗室**（兩篇 Wang 2026），而那兩篇正是唯一把四塊併成一個分析單位的兩篇——**所以這個分組目前只有一個團隊在用。**

## 已知的問題

1. **「上原腦」的範圍有兩種，而數字不能混用。** Ito et al. 2014 的上方神經氈＝SMP ＋ SIP ＋ SLP；[[s-wang-2026-sp-convergence-divergence]] 的 SP ＝ 再加 CRE。**1,411 這個數字是後者的**。前者的對應數字庫內沒有：`？待查`。
2. **這塊區域在庫內一直只有解剖，沒有功能。** 列在上表的十一篇裡（2026-12-10 驗收輪後逐列重數），**沒有一篇把上原腦當成一個區域去操作**（沒有人抑制或活化整塊）——Aso 2014a/b 是解剖，Owald 2015、Perisse 2016、Yamagata 2026 是用它來判定某型細胞的極性，Yamada 2023 與 Aso 2023 操作的是落在這裡的**特定細胞**（SMP108、UpWiN）而不是區域，Charonitakis 2026 只畫了假說圖，Wang 2026 是純連結體。[[t-innate-learned-integration]] 的「成蟲的匯聚細胞沒有功能資料」這個缺口，說的就是這件事。
3. **把 CRE 併進來的第三條理由（「CRE 裡沒有內在神經元」）是一個否定斷言，而它的檢驗範圍有限。** [[s-wang-2026-sp-convergence-divergence]] 的作法是把「CRE 相關細胞」定義為在 CRE 有 ≥2 個突觸的 traced 片段，再看它們的突觸分布。**這個否定句與「有沒有內在神經元」的門檻綁在一起**（多少比例的突觸落在 CRE 才算內在），而該篇對 CRE 沒有套用它對 SP 用的 85% 門檻。本庫無法從論文重建這一步：`？待查`。
4. **「SMP353」「SMP108」這類名字是編號，不是功能名。** 連結體裡沒有既有名字的細胞依所在腦區加流水號命名，所以同一個前綴底下的細胞彼此之間沒有功能關係。[[e-smp353-354]] 與 [[e-smp108]] 恰好有上下游關係，那是巧合之外另有證據，不是名字帶來的。
5. **四塊神經氈之間的分界在不同資料集裡不一定一致。** 本庫沒有任何來源比較過 hemibrain 與 FlyWire 的腦區分割邊界：`？待查`。[[s-wang-2026-sp-convergence-divergence]] 在兩份資料集上得到 1,411 與 2,844（比值 2.016），這間接支持兩邊的分割相近，但那不是直接的比較。

## 相關

- 位在這裡的細胞：[[e-smp353-354]]、[[e-smp108]]
- 相鄰與相連的腦區：[[e-mushroom-body]]、[[e-lateral-horn]]、[[e-fan-shaped-body]]、[[e-ellipsoid-body]]
- 把輸出送到這裡的細胞：[[e-mbon]]、[[e-mbon-alpha1]]、[[e-mbon-alpha3]]、[[e-mbon-gamma5beta2a]]、[[e-mbon-beta2mp]]、[[e-mbon-gamma1pedc]]
- 把樹突放在這裡的細胞：[[e-dopaminergic-neuron]]、[[e-pam-cluster]]、[[e-pam-alpha1]]
- 資料集：[[e-hemibrain]]、[[e-flywire]]、[[e-neuprint]]
- 主題：[[t-innate-learned-integration]]、[[t-mbon-to-action]]、[[t-mbon-dan-feedback]]
- 待開頁面：`e-crepine`（冠狀區；[[e-mb110c]] 與 [[s-charonitakis-2026-dishabituation-circuit]] 的「待開頁面」清單都列過它。**本頁成立後它的內容大半併入此處**，若日後有來源專門研究 CRE 再單獨開頁）、`e-lhon`、`e-fbt`
