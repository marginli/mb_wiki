---
title: "Long-term memory requires sequential protein synthesis in three subsets of mushroom body output neurons in Drosophila"
citation: "Scientific Reports 7, 7112 (2017). doi: 10.1038/s41598-017-07600-2 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC5540930/)"
created: 2026-12-18
updated: 2026-12-18
tags: [source, active, mb-memory-dynamics]
confidence: high
---

<!-- 本機 PDF：papers/2017-Long-term%20memory%20requires%20sequential%20protein%20synthesis%20in%20three%20subsets%20of%20mushroom%20body%20output%20neurons%20in%20Drosophila.pdf -->

# Long-term memory requires sequential protein synthesis in three subsets of mushroom body output neurons in *Drosophila*
**果蠅長期記憶的形成需要三類蕈狀體輸出神經元依序進行蛋白質合成**

| 項目 | 內容 |
|---|---|
| 出處 | Scientific Reports 7, 7112 (2017). doi: 10.1038/s41598-017-07600-2 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC5540930/) |
| 日期 | 線上發表：2017-08-02（收稿 2017-04-25・接受 2017-06-27） |
| 通訊作者 | **江安世（Ann-Shyn Chiang）**（aschiang@life.nthu.edu.tw） |
| 作者 | 共 6 人：Jie-Kai Wu（吳杰凱）、Chu-Yi Tai、Kuan-Lin Feng、Shiu-Ling Chen、**Chun-Chao Chen（陳俊朝）**、**Ann-Shyn Chiang（江安世）** |
| 機構 | 國立清華大學系統神經科學研究所、國立清華大學腦科學研究中心、中央研究院物理研究所（原文拼為 Institue of Physics）、美國加州大學聖地牙哥分校 Kavli Institute for Brain and Mind |
| 資料庫 | 無公開原始資料或程式碼寄存連結（`grep` 原文未見 GitHub／Zenodo／Dryad／accession） |
| 補充資料 | Supplementary Table 1、Supplementary Figs. 1–7（doi:10.1038/s41598-017-07600-2；**本機 PDF 未附，本庫未取得**） |
| 編輯／審查 | 非具名審查制（*Scientific Reports* 未公開編輯與審查人姓名） |

> 本篇通訊作者為本庫「江安世優先佇列」之核心主持人**江安世（Ann-Shyn Chiang）**，共同作者含**陳俊朝（Chun-Chao Chen）**，與本庫 [[s-lin-2021-creba-crebb-dal-gating]]、[[s-lin-2022-crebb-5ht1a-mb-gating]]、[[s-hsu-2025-rrp1-redox-ltm]] 屬同一條「蕈狀體輸出神經元—DAL 長期記憶鞏固」研究線。**本篇為 CC BY 4.0 開放取用**（© The Author(s) 2017），圖片與 PDF 可自由使用與散布（本庫依統一規則不將 PDF 納入 git，主圖五張依授權裁切重製並逐張標明出處與授權）。

---

## 為什麼重要

長期記憶（long-term memory, LTM）的鞏固既需要單一神經元內部的「新蛋白質合成」，也需要跨腦區迴路的「系統層級重組」，但兩者如何在單一細胞解析度下接軌一直是核心難題。在 2017 年以前，果蠅嫌惡嗅覺 LTM 的細胞層級蛋白質合成位置只鎖定過兩處：蕈狀體外的成對 [[e-dal-neuron]]（仰賴 CREB 轉錄，Chen et al. 2012）與單一型蕈狀體輸出神經元 [[e-mbon-alpha3]]（仰賴 ORB 局部轉譯，Pai et al. 2013）。本篇擴大篩選涵蓋幾乎全部 21 型 [[e-mbon]] 的 183 條 Gal4 品系，再找出兩型必需新蛋白質合成的輸出神經元——`MBON-γ3,γ3β′1` 與 [[e-mbon-beta2mp]]，使三型 MBON 剛好各對應一類 Kenyon 細胞（α/β、γ、α′/β′），並首次揭露三者的蛋白質合成時間窗並非同時，而是以 2 小時為間隔依序接力啟動（0–12 h → 2–14 h → 4–16 h）。

在機制與迴路定位上，本篇同時確立三件事：(1) 三型 MBON 皆仰賴局部轉譯調控蛋白 **ORB**（而非 Orb2、CrebA 或 dCreb2）來形成 10 輪間隔訓練（10xS）的 24 小時 LTM，卻完全不影響 10 輪集中訓練（10xM）產生的抗麻醉記憶（ARM）；(2) 三者在訓練後 24 小時記憶提取階段皆需神經傳導物質輸出（[[e-shibire-ts]] 阻斷），構成各自獨立且缺一不可的必要節點；(3) 跨突觸螢光重組（GRASP）提供解剖線索，指向 [[e-mbon-alpha3]] 與 [[e-mbon-beta2mp]] 匯聚至 [[e-dal-neuron]] 的雙路徑迴路。

在本庫的知識座標中，本篇直接承接 [[s-lin-2021-creba-crebb-dal-gating]]（圖 5C 直接引用本篇作為 MB→MBON→DAL 的連接依據）與 [[e-mbon-beta2mp]]、[[e-mbon-alpha3]]、[[e-dal-neuron]]、[[e-ricin-cs]]；同時它對 [[e-mbon-beta2mp]] 在 24 小時 10xM ARM 提取呈陰性，也與同日收錄之 [[s-yang-2016-additive-arm-mb-subsets]]（3 小時冷休克 ARM 提取呈陽性）形成對照，提醒讀者區分兩種 ARM 範式。惟本篇所有補充圖表（含 183 條品系篩選清單與 8/10 小時縮短阻斷數據）皆未取得，且主圖 2 與 3c 缺單親本對照、圖 5 染色配色與圖說矛盾，引用其精細時間邊界與 GRASP 結論時必須審慎。

---

## 論文摘要（原文與中譯）

> Creating long-term memory (LTM) requires new protein synthesis to stabilize learning-induced synaptic changes in the brain. In the fruit fly, *Drosophila melanogaster*, aversive olfactory learning forms several phases of labile memory to associate an odor with coincident punishment in the mushroom body (MB). It remains unclear how the brain consolidates early labile memory into LTM. Here, we survey 183 Gal4 lines containing almost all 21 distinct types of MB output neurons (MBONs) and show that sequential synthesis of learning-induced proteins occurs at three types of MBONs. Downregulation of oo18 RNA-binding proteins (ORBs) in any of these MBONs impaired LTM. And, neurotransmission outputs from these MBONs are all required during LTM retrieval. Together, these results suggest an LTM consolidation model in which transient neural activities of early labile memory in the MB are consolidated into stable LTM at a few postsynaptic MBONs through sequential ORB-regulated local protein synthesis.

**中譯**（本節為忠實翻譯，非自撰內容）：

建立長期記憶（LTM）需要新的蛋白質合成，以穩定大腦中由學習誘發的突觸變化。在黑腹果蠅（*Drosophila melanogaster*）中，嫌惡嗅覺學習會在蕈狀體（MB）中形成數個不穩定記憶階段，將氣味與同時發生的懲罰連結起來。大腦如何將早期不穩定記憶鞏固成 LTM 仍不清楚。在此，我們調查了涵蓋幾乎全部 21 種不同類型蕈狀體輸出神經元（MBON）的 183 條 Gal4 品系，並證明學習誘發的蛋白質依序合成發生於三類 MBON。在這些 MBON 中的任一類下調 oo18 RNA 結合蛋白（ORB）都會損害 LTM。此外，在 LTM 提取期間，這些 MBON 的神經傳導輸出全數皆為必需。綜合而言，這些結果提出一套 LTM 鞏固模型：蕈狀體中早期不穩定記憶的短暫神經活動，透過依序由 ORB 調控的局部蛋白質合成，在少數突觸後 MBON 上被鞏固成穩定的 LTM。

---

## 科普文

想像一間在暴風雨過後搶修堤防的工地：如果只有短暫陣雨，工班拿沙包暫時擋水就夠了；但若連下十場暴雨（間隔訓練），工地必須把沙包換成灌漿水泥，才能撐過好幾天（長期記憶）。大腦裡「灌漿」的動作，就是合成新的蛋白質來把剛改變的突觸接點固定下來。過去神經科學家在果蠅大腦的記憶中樞「蕈狀體（mushroom body, MB）」裡已經知道，約 2,200 顆內在神經元（Kenyon 細胞）負責把氣味和電擊配對起來，但真正需要「灌漿」合成新蛋白質的地方，似乎不在這兩千多顆細胞本身，而在它們把訊號往外送的少數「出口閘門」——蕈狀體輸出神經元（MBON）——以及下游的一對 DAL 神經元。

然而，果蠅蕈狀體共有至少 21 種不同的出口閘門（MBON），究竟有幾座閘門需要灌漿？它們是一起開工，還是一棒接一棒？江安世團隊從 183 條果蠅品系裡把幾乎全部 21 種 MBON 篩了一遍。他們用的是一種受溫度控制的核糖體毒素 `RICIN^CS`：平時 18 °C 時毒素休眠，果蠅正常學習；一旦在訓練後升溫到 30 °C，毒素就會在指定的神經元裡暫停新蛋白質合成，降回 18 °C 又會恢復正常。**結果只有三種 MBON 在灌漿被擋住時會讓 24 小時長期記憶垮掉：除了團隊 2013 年找過的 `MBON-α3` 之外，本篇新找到了 `MBON-γ3,γ3β′1` 與 `MBON-β′2mp`，而且這三座閘門剛好分別接在蕈狀體的三大類內在神經元（α/β、γ、α′/β′）上。**

更令人意外的是它們開工的順序。作者把 30 °C 阻斷的時間從訓練後一整天縮短成 12 小時，並且每次往後挪 2 小時滑動測試（0–12、2–14、4–16……直到 12–24 小時）。結果發現三座閘門各自只有「唯一一個」12 小時窗口被擋住會破壞長期記憶：`MBON-α3` 是訓練後立刻開始（0–12 小時），`MBON-γ3,γ3β′1` 晚了兩小時（2–14 小時），`MBON-β′2mp` 又晚了兩小時（4–16 小時）。如果起點不變但只擋 8 小時或 10 小時，長期記憶就不會受損；而把三座閘門同時擋住，也不會讓記憶掉得比只擋一座更慘——**這代表三座閘門不是彼此備援的替補，而是各自獨立、缺一不可的關鍵節點。**

那這三座閘門是怎麼啟動灌漿的？大腦啟動新蛋白質合成主要有兩條路：一條是在細胞核裡啟動基因轉錄（靠 CREB 家族蛋白），另一條是直接在突觸現場把預先送達的 mRNA 立刻翻譯成蛋白質（靠 RNA 結合蛋白 ORB）。作者在新找到的這兩座閘門於成蟲期逐一降低 `crebA`、`creb2`、`orb2` 與 `orb` 的表現，發現把 CREB 家族或 `orb2` 關掉都沒事，唯有降低 **ORB** 才會破壞長期記憶，而且完全不影響不需要新蛋白質的抗麻醉記憶（ARM）；結合團隊 2013 年對 `MBON-α3` 的前作，三座閘門全數仰賴 ORB。等到隔天要考果蠅記不記得電擊氣味時，作者改用另一種溫控開關 `shi^ts` 暫時切斷這兩座新閘門的神經傳導輸出，連同前作已證實的 `MBON-α3`，三座閘門在考試當下也全部缺一不可。最後，作者用跨突觸發光技術（GRASP）檢查這三座閘門往哪裡送訊號，看到 `MBON-α3` 和 `MBON-β′2mp` 的軸突末端與負責長期記憶鞏固的兩顆 DAL 神經元緊密相鄰，而 `MBON-γ3,γ3β′1` 的下游仍是個謎。

**不過，把這套「接力灌漿」故事讀成精準的分子時鐘前，必須先看清它的代價與盲點。** 第一，為什麼 0–12 小時阻斷 `MBON-α3` 會破壞記憶，但只阻斷 0–10 小時或 2–14 小時就完全沒事？這意味著只要窗口頭尾空出 2 小時，記憶就能被救回來——究竟是蛋白質合成必須整整持續 12 小時、還是 `RICIN^CS` 升溫起效與降溫恢復本身有時間延遲，本篇並未驗證。第二，這張「依序時間窗」關鍵圖（圖 2）省略了野生型對照（`+/+`）與驅動子單親本對照組（`MBON-Gal4/+`），只留下效應子單親本對照與實驗組兩條柱，且篩選 183 條品系的完整名單與 8/10 小時實驗全都藏在未附的補充資料裡。第三，GRASP 只表示兩顆細胞的細胞膜靠得很近，不能證明真的有功能性突觸傳遞，且該圖的紅灰染色配色與圖說互相打架。**因此，本篇最扎實的貢獻是把 ORB 依賴的長期記憶輸出節點由 1 型擴展為 3 型並揭示其時間窗口錯開；但「精確 2 小時接力」與「經由 DAL 形成回饋迴路」仍是有待電生理與直接蛋白定量驗證的模型。**

---

## 專業文

### 一、概述

- **主要問題**：果蠅經 10 輪間隔訓練（10xS）建立的嫌惡嗅覺長期記憶（LTM）需要新蛋白質合成，但除了已報導的 [[e-dal-neuron]] 與 [[e-mbon-alpha3]] 外，蕈狀體其餘 20 型 [[e-mbon]] 中是否還有其他需要學習誘發新蛋白質合成的細胞？它們的需求時間窗、分子轉譯調控因子（ORB vs CREB）、記憶提取必要性與下游連接（是否匯聚至 DAL）為何？
- **重要性**：把細胞層級的局部蛋白質合成（cellular consolidation）與迴路層級的系統鞏固（systems consolidation）直接對應到三個具名、各連向一類 Kenyon 細胞（α/β、γ、α′/β′；其中 `MBON-γ3,γ3β′1` 兼跨 β′1）的 MBON 類型，並提出三者符合記憶痕跡神經元（[[c-memory-engram]]）三項判準。
- **發表當時的領域現狀（2017）**：Aso et al. (2014a, 2014b)（[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]）剛確立蕈狀體 15 區室與 21 型 MBON 的系統解剖與先天價性；Hige et al. (2015)（[[s-hige-2015-heterosynaptic-plasticity]]）、Cohn et al. (2015)（[[s-cohn-2015-coordinated-neuromodulation]]）、Owald et al. (2015)（[[s-owald-2015-mbon-activity-behavior]]）指出學習在 KC→MBON 突觸產生區室專一可塑性。在 LTM 蛋白質合成方面，Chen et al. (2012) 確立 DAL 需 CREB 依賴型轉錄、Pai et al. (2013) 確立 MBON-α3（原名 MB-V3）需 ORB 依賴型局部轉譯，而 MBON-V2 群已知參與提取（Séjourné et al. 2011），但其餘 MBON 是否參與蛋白質合成依賴型鞏固尚未被系統篩檢。

### 二、方法

```mermaid
flowchart TD
    A["183 條 MBON Gal4 品系篩選<br/>（覆蓋幾乎全部 21 型 MBON）"] --> B["10xS / 10xM 自動化機器人制約<br/>（100 隻/管，2–5 日齡，OCT 1.5:1000 / MCH 1:1000）"]
    B --> C["鞏固期蛋白質合成阻斷<br/>UAS-ricinCS，30 °C（24 h 或滑動 12 h 窗）<br/>測前 40 min 降回 18 °C"]
    B --> D["成蟲期調控因子敲低<br/>tub-Gal80ts；30 °C 誘導 5 d（β′2mp）或 7 d（γ3,γ3β′1）<br/>orb / orb2 / crebA / creb2 RNAi、dcreb2-b"]
    B --> E["提取期突觸輸出阻斷<br/>UAS-shits，測前 40 min 升至 32 °C"]
    C --> F["24 h T 迷宮二選一測試（2 min）<br/>PI 雙向平均，n ≥ 8，one-way ANOVA（JMP 9.0.0）"]
    D --> F
    E --> F
    F --> G["GRASP 解剖連線驗證<br/>spGFP1-10 / spGFP11（DAL vs 三型 MBON）<br/>LexAOP-mKO（紅）、抗 GFP 1:500（灰）"]
```

- **果蠅品系與飼養**：野生型背景為 `Canton-S w1118 (iso1CJ)`，所有行為品系回交至少 5 代；造影組養於 25 ± 0.5 °C，行為組養於 18 ± 0.5 °C、70% 相對濕度、12 h:12 h 光暗循環。主要 MBON 驅動品系為 VDRC 的 VT 品系：`VT16811-Gal4` 與 `VT48852-Gal4`（標記 `MBON-γ3,γ3β′1`）、`VT41043-Gal4` 與 `VT44170-Gal4`（標記 [[e-mbon-beta2mp]]）、`G0239-Gal4`（Bloomington）與 `MB082C` split-Gal4（標記 [[e-mbon-alpha3]]）；另以 `phiC31` 整合至 `attP2` 位點自建 `VT41043-LexA`、`VT16811-LexA` 與 `VT49239-LexA`（DAL，採用 `pPBLexA::p65Uw` 載體）。
- **行為制約與指標**：使用 2–5 日齡預乾燥果蠅（每組約 100 隻），以自動化機器人訓練器進行 10 輪間隔訓練（ST，每輪間休 15 分鐘）或 10 輪集中訓練（MT，無休息）。氣味為 3-辛醇（OCT，礦物油稀釋 1.5:1000）與 4-甲基環己醇（MCH，1:1000），CS+ 配電擊 60 秒 → 空氣 45 秒 → CS− 60 秒（註：原文未載電擊電壓與脈衝參數，標 `？待查`）。訓練後 24 小時於 T 迷宮測試 2 分鐘，計算雙向互補平均之表現指數（PI，見 [[c-performance-index]]）。所有 LTM 缺陷實驗由不知基因型的實驗者盲測重複。
- **溫度操控工具**：
  - `UAS-ricinCS`（[[e-ricin-cs]]）：冷敏感 28S rRNA 切割毒素，18 °C 不活化、30 ± 0.5 °C 活化以可逆阻斷新蛋白質合成；主實驗於 24 h 窗測試前 40 分鐘降回 18 °C 恢復。
  - `tub-Gal80ts`（[[e-gal80ts]]）驅動 RNAi／阻斷子：`orb^RNAi-10868R-1 (R1)`、`orb^RNAi-10868R-5 (R5)`（NIG）、`orb2^RNAi`（K. Si）、`crebA^RNAi`（V108357）、`creb2^RNAi`（v101512）、`dcreb2-b`（R.L. Davis）；於 30 ± 0.5 °C 誘導 5 天（`MBON-β′2mp`）或 7 天（`MBON-γ3,γ3β′1`）（依補充圖 4a–b GFP 表現決定）。
  - `UAS-shits`（[[e-shibire-ts]]）：測前 40 分鐘升至 32 ± 0.5 °C 阻斷神經傳導輸出。
- **免疫染色與 GRASP**：全腦固定後以 4 °C 孵育一抗兩天（鼠抗 DLG 4F3 1:10、兔抗 HA 1:500、兔抗 GFP 1:500），生物素化二抗（1:200）與 Alexa Fluor 635 鏈黴親和素（1:200）各室溫過夜。GRASP 使用 `UAS-CD4::spGFP1-10` 與 `LexAop-CD4::spGFP11`（K. Scott），搭配 `LexAOP-mKO` 標記 LexA。
- **統計**：使用 JMP 9.0.0 軟體，假定 PI 呈常態分布，以單因子變異數分析（one-way ANOVA）及針對整體 α = 0.05 校正實驗誤差（α′）的成對計畫比較；全部數值以 mean ± SEM（n ≥ 8）呈現。

### 三、結果

#### 3.1 篩選 183 條 Gal4 確認三類 MBON 為 24 小時 LTM 合成新蛋白質所必需（圖 1）

作者以 `UAS-ricinCS` 在 183 條涵蓋幾乎全部 21 型 MBON 的 Gal4 品系中進行 24 小時鞏固期（30 °C）阻斷篩選（完整表列於未取得之 Supplementary Table 1）。除已知的 [[e-mbon-alpha3]]（陽性對照，補充圖 1c–d）外，僅在 `MBON-γ3,γ3β′1`（`VT16811`、`VT48852`）與 [[e-mbon-beta2mp]]（`VT41043`、`VT44170`）阻斷新蛋白質合成會顯著降低 10xS 的 24 小時 LTM（圖 1a–b），且不影響 10xM 產生的 24 小時 ARM 或 18 °C 未誘導對照；單獨阻斷 MBON-V2 群、`MBON-γ5β′2a` 或 `MBON-β2β′2a` 均無效（補充圖 1a–b）。結果另以 split-Gal4 驗證（補充圖 1c–d），且訓練前 24 小時預先阻斷不影響單次學習的即時記憶（補充圖 2g–i）。

![Figure 1：在 MBON-γ3,γ3β′1 或 MBON-β′2mp 阻斷蛋白質合成專一破壞 24 小時 LTM](../../assets/wu2017-fig1.jpg)

<small>圖片出處：Wu, Tai, Feng, Chen, Chen & Chiang. *Scientific Reports* 7: 7112 (2017), Figure 1。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5540930/)。</small>

> **原圖說（Figure 1）：** Protein synthesis requirement of LTM in MBON-γ3,γ3β′1 (magenta) or MBON-β′2mp (green). Blocking protein synthesis in MBON-γ3,γ3β′1 (a) or MBON-β′2mp (b) specifically impaired LTM, but not ARM. Flies were shifted to 30 °C to activate RICIN^CS immediately after training (ST: spaced training; MT: massed training) and then shifted back to 18 °C to inactivate RICIN^CS 40 min before testing (T). All experiments were tested 24 h after training. Driver alone (*VT-Gal4*/+) or effector alone (*UAS-ricin^CS*/+) did not affect LTM under the same treatment compared with the wild-type control (+/+). Flies of all genotypes under a permissive temperature exhibited normal LTM. Each value = mean ± SEM (n ≥ 8). *p < 0.05, **p < 0.01.

**圖說中譯：** `MBON-γ3,γ3β′1`（洋紅）或 `MBON-β′2mp`（綠）中 LTM 對蛋白質合成之需求。在 `MBON-γ3,γ3β′1` (a) 或 `MBON-β′2mp` (b) 中阻斷蛋白質合成專一損害 LTM，但不損害 ARM。果蠅於訓練（ST：間隔訓練；MT：集中訓練）後立即移至 30 °C 以活化 `RICIN^CS`，並於測試（T）前 40 分鐘移回 18 °C 以去活化 `RICIN^CS`。所有實驗均於訓練後 24 小時測試。在相同處理下，僅驅動子（`VT-Gal4/+`）或僅效應子（`UAS-ricin^CS/+`）與野生型對照（`+/+`）相比皆不影響 LTM。所有基因型在容許溫度下均表現正常 LTM。每值＝mean ± SEM（n ≥ 8）。*p < 0.05，**p < 0.01。

**解讀：** 本圖是全篇對照最完整的一組行為數據（每格均含 `+/+`、`MBON-Gal4/+`、`UAS-ricin^CS/+` 與實驗組四條柱）。從圖面判讀，30 °C 10xS 下對照組 PI 約 15–19%，實驗組降為約 8–11%（`VT16811` 約 11%、`*`；`VT48852` 約 8%、`**`；`VT41043` 約 8%、`**`；`VT44170` 約 10%、`*`），降幅約 40–55%，**並非歸零**——這與 10xM 組的 24 小時殘餘 ARM 基準（約 7–13%）相當，表示阻斷單一 MBON 蛋白質合成後，留下來的大致是不依賴蛋白質合成的 ARM 成分（`※ 推論`：需待加餵 CXM 遮蔽測試確認，本篇未做）。另須注意本圖完全未呈現陽性對照 `MBON-α3` 的數據（推至未附之補充圖 1c–d）。

#### 3.2 三類 MBON 的蛋白質合成時間窗以 2 小時為間隔依序啟動（圖 2）

將 `RICIN^CS` 30 °C 阻斷時間縮短為 12 小時並以每 2 小時步進往後滑動（0–12、2–14、4–16、6–18、8–20、10–22、12–24 小時），結果三類 MBON 各自只在單一 12 小時窗口阻斷會損害 24 小時 LTM：[[e-mbon-alpha3]] 為 **0–12 小時**（`G0239` 與 `MB082C` 皆 `**`）、`MBON-γ3,γ3β′1` 為 **2–14 小時**（`VT16811` 與 `VT48852` 皆 `*`）、[[e-mbon-beta2mp]] 為 **4–16 小時**（`VT41043` 為 `**`、`VT44170` 為 `*`）。訓練前 24 小時阻斷均無效（圖 2 第一列）；將阻斷縮短至 10 小時或 8 小時（起點不變）均不再損害 LTM（未附之補充圖 2d–f）；同時在三型 MBON 阻斷蛋白質合成的 LTM 降幅與單獨阻斷相當（未附之補充圖 3a）。

| MBON 類型 | 對應 KC 類型 | 測試驅動品系 | 唯一顯著損害 24 h LTM 之 12 h 窗口 | 實驗組 vs `UAS-ricin^CS/+` PI（圖 2 判讀） | 10 h／8 h 同起點阻斷（正文轉述 S2d–f） |
|---|---|---|---|---|---|
| [[e-mbon-alpha3]] | α/β（α3 尖端） | `G0239-Gal4`、`MB082C` | **0–12 h** | 約 9% vs 24%（`**`）；約 13% vs 20%（`**`） | 無顯著損害（未附圖） |
| `MBON-γ3,γ3β′1` | γ（及 β′1） | `VT16811-Gal4`、`VT48852-Gal4` | **2–14 h** | 約 8% vs 21%（`*`）；約 9% vs 21%（`*`） | 無顯著損害（未附圖） |
| [[e-mbon-beta2mp]] | α′/β′（β′2mp） | `VT41043-Gal4`、`VT44170-Gal4` | **4–16 h** | 約 10% vs 24%（`**`）；約 12% vs 24%（`*`） | 無顯著損害（未附圖） |

> 依 Figure 2 橫條圖逐格判讀（標「約」）；所有數值僅有兩組（無 `+/+` 與 `MBON-Gal4/+`）。

![Figure 2：MBON-α3、MBON-γ3,γ3β′1 與 MBON-β′2mp 依序呈現 0–12 h、2–14 h、4–16 h 之新蛋白質需求窗口](../../assets/wu2017-fig2.jpg)

<small>圖片出處：Wu, Tai, Feng, Chen, Chen & Chiang. *Scientific Reports* 7: 7112 (2017), Figure 2。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5540930/)。</small>

> **原圖說（Figure 2）：** Sequential requirements of new proteins in MBON-α3 (blue), MBON-γ3,γ3β′1 (magenta), and MBON-β′2mp (green) for LTM formation. Flies were shifted to 30 °C to activate RICIN^CS for a 24-h window before spaced training (ST) or for a 12-h window with increasing delay after ST. All experiments were tested (T) 24 h after training. (a) Effects of RICIN^CS in MBON-α3 driven by G0239-Gal4 and MB082C split-Gal4. (b) Effects of RICIN^CS in MBON-γ3,γ3β′1 driven by VT16811-Gal4 and VT48852-Gal4. (c) Effects of RICIN^CS in MBON-β′2mp driven by VT41043-Gal4 and VT44170-Gal4. Each value = mean ± SEM (n ≥ 8). *p < 0.05, **p < 0.01.

**圖說中譯：** `MBON-α3`（藍）、`MBON-γ3,γ3β′1`（洋紅）與 `MBON-β′2mp`（綠）對 LTM 形成的新蛋白質依序需求。果蠅於間隔訓練（ST）前 24 小時窗口，或 ST 後以遞增延遲的 12 小時窗口移至 30 °C 活化 `RICIN^CS`。所有實驗於訓練後 24 小時測試（T）。(a) 以 `G0239-Gal4` 與 `MB082C` split-Gal4 驅動 `MBON-α3` 之 `RICIN^CS` 效應。(b) 以 `VT16811-Gal4` 與 `VT48852-Gal4` 驅動 `MBON-γ3,γ3β′1` 之效應。(c) 以 `VT41043-Gal4` 與 `VT44170-Gal4` 驅動 `MBON-β′2mp` 之效應。每值＝mean ± SEM（n ≥ 8）。*p < 0.05，**p < 0.01。

**解讀：** 這是全篇最核心的發現，但同時藏有兩項重大稽核：(1) **對照縮水**：圖 2 每一列僅有 `UAS-ricin^CS/+` 與實驗組兩條柱，完全缺少 `+/+` 與 `MBON-Gal4/+` 對照組；(2) **時間窗的動力學悖論**：以 `MBON-α3` 為例，阻斷 `0–12 h` 破壞 LTM，但阻斷 `0–10 h`（少最後 2 小時）或 `2–14 h`（少最初 2 小時）**兩者皆不損害 LTM**。這表示在數學上，蛋白質合成並非只在某一短暫瞬間發生，而是**必須跨滿整段 12 小時才無法補償**——頭尾任一端只要空出 2 小時就能完全救回記憶，或者反映 `RICIN^CS` 升溫生效與降溫解除本身具有數小時的動力學延遲（本篇未實測時間解析的 KAEDE 阻斷曲線）。另正文第 3 頁將後續六組誤植為 `"2–24 to 12–24 h"`（應為 `2–14 to 12–24 h`），且圖 2a 頂端標 `MB082C-Gal4`（實為 split-Gal4）。

#### 3.3 三類 MBON 皆仰賴 ORB（而非 Orb2 或 CREB）支援 LTM（圖 3）

以 `tub-Gal80ts` 在成蟲期於 `MBON-γ3,γ3β′1`（30 °C 誘導 7 天）與 [[e-mbon-beta2mp]]（30 °C 誘導 5 天）分別以兩條獨立 RNAi（`orb^RNAi-R1`、`orb^RNAi-R5`）敲低 `orb`，兩者均顯著損害 10xS 的 24 小時 LTM（`*`），而不影響 10xM 的 ARM 或 18 °C 未誘導對照（圖 3a–b）；另以第二條驅動品系驗證（補充圖 4c–d）且不影響 1x 學習（補充圖 4e–f）。相反地，敲低 `orb2`、`crebA`、`creb2` 或過量表現 `dcreb2-b` 阻斷子在兩群 MBON 中皆無顯著影響（圖 3c–d）。結合 Pai et al. (2013) 對 `MBON-α3` 的結果，作者結論三類 MBON 皆靠 ORB 局部轉譯調控 LTM。

![Figure 3：成蟲期敲低 orb 專一破壞 LTM，而 orb2、crebA、creb2 與 dcreb2-b 操弄無效](../../assets/wu2017-fig3.jpg)

<small>圖片出處：Wu, Tai, Feng, Chen, Chen & Chiang. *Scientific Reports* 7: 7112 (2017), Figure 3。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5540930/)。</small>

> **原圖說（Figure 3）：** The effects of RNAi-mediated downregulation of protein synthesis regulators on LTM. Flies were trained (ST: spaced training; MT: massed training) and then tested (T) following adult-stage-specific *UAS-RNAi* induction in MBON-γ3,γ3β′1 for 7 days or in MBON-β′2mp for 5 days (30 °C). In both types of MBONs, downregulation of either *orb^RNAi*-10868R-1 (R1) or *orb^RNAi*-10868R-5 (R5) impaired 24-h LTM after ST, but not after MT (a,b). In contrast, *orb2^RNAi*-, *creb2^RNAi*-, *dcreb2* blocker (*dcreb2-b*)-, and *crebA^RNAi*-mediated downregulation did not affect LTM (c,d). In control experiments on flies carrying the same transgenes kept at 18 °C, or with no effector (*tub-Gal80^ts*/+;*VT-Gal4*/+) and effector alone (*UAS-RNAi*/+) kept at 30 °C, LTM was also not affected. Each value = mean ± SEM (n ≥ 8). Not significant (NS): p > 0.05; *p < 0.05.

**圖說中譯：** RNAi 介導之蛋白質合成調控因子下調對 LTM 的效應。果蠅於成蟲期在 `MBON-γ3,γ3β′1` 誘導 `UAS-RNAi` 7 天或在 `MBON-β′2mp` 誘導 5 天（30 °C）後進行訓練（ST：間隔訓練；MT：集中訓練）並測試（T）。在兩類 MBON 中，以 `orb^RNAi-10868R-1 (R1)` 或 `orb^RNAi-10868R-5 (R5)` 下調皆損害 ST 後 24 小時 LTM，但不影響 MT（a, b）。相對地，`orb2^RNAi`、`creb2^RNAi`、`dcreb2` 阻斷子（`dcreb2-b`）與 `crebA^RNAi` 皆不影響 LTM（c, d）。在攜帶相同轉殖基因但維持 18 °C，或無效應子（`tub-Gal80^ts/+;VT-Gal4/+`）與僅效應子（`UAS-RNAi/+`）於 30 °C 之對照實驗中，LTM 亦未受影響。每值＝mean ± SEM（n ≥ 8）。無顯著差異（NS）：p > 0.05；*p < 0.05。

**解讀：** 檢視圖面立刻發現 **3c 與 3d 的對照極度不對稱**：圖 3d（`MBON-β′2mp`）四個陰性子圖皆具完整四條柱，但圖 3c（`MBON-γ3,γ3β′1`）四個陰性子圖**全數只有 `+/+` 與實驗組兩條柱**，完全沒有 `Gal80^ts/+;VT16811/+` 與 `RNAi/+` 單親本對照，與圖說末段泛稱兩側對照皆未受影響存在落差。此外，圖 3c 的 `creb2^RNAi` 實驗組 PI 由約 18% 降至約 13%（單獨標了 `NS`，其餘陰性圖均未標 `NS`），由於全篇未附各 RNAi 的敲低效率（qPCR 或抗體染色）數據，`orb2`、`crebA`、`creb2` 的陰性結論不能排除敲低不足的可能（對 `creb2^RNAi` 尤需留心）。

#### 3.4 三類 MBON 在 LTM 提取階段皆需神經傳導輸出（圖 4）

於 10xS 訓練後 24 小時測試前 40 分鐘升溫至 32 °C 啟動 `UAS-shits`，阻斷 `MBON-γ3,γ3β′1`（`VT16811`、`VT48852`）或 [[e-mbon-beta2mp]]（`VT41043`、`VT44170`）之神經傳導輸出均顯著損害 24 小時 LTM（四組皆 `*`，PI 由對照約 15–20% 降至約 7–10%），而 10xM 的 24 小時 ARM 與 18 °C 對照均不受影響（圖 4a–b）；另以 split-Gal4 驗證（補充圖 5），且在訓練期間阻斷不影響 LTM（補充圖 6a–b），在訓練與測試全程阻斷亦不影響 1x 學習（補充圖 6c–d）。

![Figure 4：在 24 小時提取期以 shits 阻斷 MBON-γ3,γ3β′1 或 MBON-β′2mp 輸出專一損害 LTM](../../assets/wu2017-fig4.jpg)

<small>圖片出處：Wu, Tai, Feng, Chen, Chen & Chiang. *Scientific Reports* 7: 7112 (2017), Figure 4。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5540930/)。</small>

> **原圖說（Figure 4）：** Blocking neurotransmission outputs of MBON-γ3,γ3β′1 or MBON-β′2mp during memory retrieval impaired LTM. Flies were trained with spaced training (ST) or massed training (MT) and were then shifted to a restrictive temperature (32 °C) 40 min before the test to block neurotransmission output during testing (T). The effects of activated SHI^ts during LTM retrieval in MBON-γ3,γ3β′1 (a) or MBON-β′2mp (b). Inactivating neurotransmission output during retrieval after MT did not affect ARM in MBON-γ3,γ3β′1 or MBON-β′2mp. Driver alone (*MBON-Gal4*/+) and effector alone (*UAS-shi^ts*) controls showed normal LTM under the same treatment, and permissive temperature controls for all genotypes had normal LTM. Each value = mean ± SEM (n ≥ 8). *p < 0.05.

**圖說中譯：** 記憶提取期間阻斷 `MBON-γ3,γ3β′1` 或 `MBON-β′2mp` 神經傳導輸出損害 LTM。果蠅經間隔訓練（ST）或集中訓練（MT），於測試（T）前 40 分鐘移至限制溫度（32 °C）以於測試期間阻斷神經傳導輸出。活化 `SHI^ts` 於 LTM 提取期間對 `MBON-γ3,γ3β′1` (a) 或 `MBON-β′2mp` (b) 的效應。於 MT 後提取期去活化神經傳導輸出不影響兩者之 ARM。相同處理下僅驅動子（`MBON-Gal4/+`）與僅效應子（`UAS-shi^ts`［應為 `/+`］）對照呈現正常 LTM，且所有基因型於容許溫度均具正常 LTM。每值＝mean ± SEM（n ≥ 8）。*p < 0.05。

**解讀：** 本圖對照完整，但與庫內他篇並排時產生重要對照點：圖 4b 的 MT（10xM 後 24 小時 ARM）在以 `VT41043-Gal4 > UAS-shits` 阻斷 `MBON-β′2mp` 提取時完全無損（PI 約 10% 對對照約 11–14%）；然而同為台灣團隊（含江安世共同作者）的 [[s-yang-2016-additive-arm-mb-subsets]]（本篇參考文獻 66）以**完全相同的 `VT41043-Gal4 > UAS-shits`** 在 3 小時冷休克 ARM 提取期阻斷 `MBON-β′2mp`，卻測得顯著 ARM 缺陷。這顯示「1x 訓練＋冷休克之 3 小時 ARM」與「10xM 之 24 小時 ARM」在 `MBON-β′2mp` 輸出需求上並不相同（本篇僅於討論節泛引文獻 66 提及 `MBON-β′2mp` 參與中期記憶，未討論此 3 h vs 24 h ARM 差異）。

#### 3.5 GRASP 指向 MBON-α3 與 MBON-β′2mp 鄰近 DAL 神經元（圖 5）

作者以跨突觸 GFP 重組（GRASP：`spGFP1-10` 與 `spGFP11`）檢驗三型 MBON 與 [[e-dal-neuron]] 的解剖鄰接：[[e-mbon-alpha3]] 與 DAL 在 SMP／SIP 出現綠色 GRASP 訊號（圖 5c）；`MBON-γ3,γ3β′1` 與 DAL 未見 GRASP 訊號（圖 5g）；[[e-mbon-beta2mp]] 與 DAL 在 CRE 出現 GRASP 訊號（圖 5k）。據此提出 `MB → MBON-α3 → DAL` 與 `MB → MBON-β′2mp → DAL` 兩條匯聚至 DAL 的 LTM 鞏固與提取迴路，而 `MBON-γ3,γ3β′1` 下游未知。

![Figure 5：GRASP 檢驗三類 MBON 與 DAL 神經元之解剖鄰接（SMP/SIP 與 CRE）](../../assets/wu2017-fig5.jpg)

<small>圖片出處：Wu, Tai, Feng, Chen, Chen & Chiang. *Scientific Reports* 7: 7112 (2017), Figure 5。CC BY 4.0 開放取用；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5540930/)。</small>

> **原圖說（Figure 5）：** DAL as the downstream neurons of MBON-α3 and MBON-β′2mp. The connectivity of MBON-α3/MBON-β′2mp and DAL was visualized by GRASP. DAL (a,e,i) and MBONs (b,f,j) contributed GRASP signal in (c and k). The white dashed circle indicates the connectivity of DAL and MBONs (c in SMP and SIP; k in CRE). The white arrowhead indicates soma of DAL, and the yellow arrowhead indicates the innervated compartments of MBON. LexA drivers were visualized by LexAOP-mKO (red), and Gal4 drivers were visualized by anti-GFP immunostaining (gray). Scale bar for all images: 50 µm.

**圖說中譯：** DAL 作為 `MBON-α3` 與 `MBON-β′2mp` 的下游神經元。以 GRASP 呈現 `MBON-α3`/`MBON-β′2mp` 與 DAL 之連結性。DAL（a, e, i）與 MBON（b, f, j）在 (c 與 k) 產生 GRASP 訊號。白色虛線圓圈標示 DAL 與 MBON 之連結處（c 位於 SMP 與 SIP；k 位於 CRE）。白色箭頭指 DAL 細胞體，黃色箭頭指 MBON 支配區室。LexA 驅動子以 `LexAOP-mKO`（紅）顯像，Gal4 驅動子以抗 GFP 免疫染色（灰）顯像。所有影像比例尺：50 µm。

**解讀：** 逐格對照原文與圖面抓出三項嚴重缺陷：(1) **圖說顏色與驅動子系統完全打架**：正文寫 a–d 用 `DAL-LexA` 與 `MBON-α3-Gal4`，但 e–h 與 i–l **交換為 `DAL-Gal4` 與 `MBON-LexA`**；然而圖說堅稱「LexA 為紅（`LexAOP-mKO`）、Gal4 為灰（抗 GFP）」，實際影像中 **e 與 i 的 DAL 仍畫成紅色、f 與 j 的 MBON 仍畫成灰色**，兩者必有一方（正文基因型交換或圖說配色說明）寫錯；(2) **圖 5k 白色虛線圈內的 GRASP 訊號極為微弱稀疏**，反而比圈外左下方與右下方大量未標註的亮綠點弱得多（可能來自 `VT41043-LexA` 或 `DAL-Gal4` 之脫靶重疊，且全圖未提供單一夥伴 `spGFP1-10` 或 `spGFP11` 陰性對照，亦未報取像腦數 `n`）；(3) GRASP 只代表膜間距夠近，無法判定突觸方向性（誰是突觸前、誰是突觸後）或功能強度（作者於討論節自承需後續功能活化驗證），圖 5 標題逕稱「DAL as the downstream neurons」略超前證據。

### 四、討論

1. **三型 MBON 的功能分工與價性假說**：作者結合 [[s-aso-2014-mbon-valence]] 與 [[s-aso-2016-dan-cell-type-rules]] 推測三型 MBON 在嫌惡 LTM 中分工不同——膽鹼性 `MBON-α3`（中性價性，上游 `PPL1-α3` 10x 配對可建立 ≥4 天 LTM）最早（0–12 h）鎖定長期懲罰記憶；GABA 性 `MBON-γ3,γ3β′1`（先天吸引價性，但上游 `PAM-γ3` 活化可取代嫌惡 US）於 2–14 h 啟動，作者推測可能編碼對 CS− 的「解除痛苦學習（relief learning）」；麩胺酸能 `MBON-β′2mp`（強趨避價性）於 4–16 h 啟動作為高權重逃避輸出中樞。**評價**：此三段分工屬整合文獻的推測（作者明用 `speculated`），本篇未量測這三型 MBON 在 10xS 後的鈣反應或價性變化。
2. **「MB 迴圈（MB loops）」與記憶痕跡神經元主張**：作者結合 GRASP 推測麩胺酸能 `MBON-β′2mp` 與膽鹼性 `MBON-α3` 共同活化需 NMDA 受體的 DAL，而 DAL 再回饋至先驅 α/β 葉萼部 K5 區，維持神經活動並觸發三型 MBON 依序蛋白合成。**評價**：此模型預測「鞏固期間也需要 DAL 與三型 MBON 的神經傳導輸出」，但本篇 `UAS-shits` 僅測訓練期與提取期（未測鞏固期 0–16 h 的 `shits` 阻斷），模型的核心預測在篇內尚未驗證。

### 五、問題與限制

1. **缺乏功能性突觸與生理量測（作者自承）**：GRASP 僅示解剖鄰接，未以鈣造影或電生理證實 `MBON-α3`／`MBON-β′2mp` 活化能驅動 DAL 反應，亦未實測三型 MBON 在 10xS 後的蛋白合成或價性變化。
2. **`MBON-γ3,γ3β′1` 下游未知（作者自承）**：GRASP 呈陰性，其如何匯入 LTM 提取迴路未明。
3. **本庫稽核——全部補充資料未附於本機 PDF**：`Supplementary Table 1`（183 條品系完整篩選結果與哪些 MBON 型未覆蓋）與 `Supplementary Figs. 1–7`（含 `MBON-α3` 主數據、split-Gal4 驗證、8/10 h 縮短阻斷、三型同時阻斷、RNAi 誘導時程、1x 學習對照）全缺，致使多項關鍵結論僅能依正文轉述。
4. **本庫稽核——圖 2 與圖 3c 缺乏單親本對照**：圖 2（依序時間窗核心圖）僅 2 柱（缺 `+/+` 與 `MBON-Gal4/+`）；圖 3c（`MBON-γ3,γ3β′1` 四種陰性調控因子）僅 2 柱（缺兩個單親本對照），與圖 3d 四柱及圖說敘述不對稱。
5. **本庫稽核——12 h vs 10 h 窗口的動力學悖論未解釋**：0–12 h 阻斷有缺陷，但 0–10 h 與 2–14 h 皆無缺陷，卻未實測 `RICIN^CS` 在 30 °C／18 °C 切換下的即時轉譯阻斷與恢復時間常數。
6. **本庫稽核——RNAi 陰性結果缺乏敲低效率驗證，且圖 3 缺乏鞏固期時間專一性**：圖 3c–d 排除 `orb2`、`crebA`、`creb2`（其中 `creb2^RNAi` 在 `MBON-γ3,γ3β′1` 已降至約 13%）時，未提供 qPCR 或免疫染色證實各 RNAi 確已有效敲低目標基因；且圖 3 全程在 30 °C 誘導 5–7 天並持續維持至 24 h 測試結束，無法完全排除 ORB 敲低影響記憶提取或基底突觸狀態的可能。
7. **本庫稽核——單一 24 h 時間點、缺 CXM 遮蔽與 183 品系篩選校正**：全篇僅測訓練後 24 小時（未測 48 h／72 h 等純 LTM 時間點），阻斷單一 MBON 後殘留約 8–11% PI 與 10xM ARM 相當，但未做 CXM 遮蔽確認；183 條 Gal4 大規模篩選亦未交代品系層級的多重比較校正或假陰性風險（其餘 18 型 MBON 是否因驅動強度不足而漏檢）。
8. **本庫稽核——單篇自身不一致與細部瑕疵**：(a) 圖 5 紅／灰染色與圖說「LexA=紅、Gal4=灰」在 e–l 互相矛盾，且 Methods 漏寫圖 5e、5i 所用 `DAL-Gal4` 之品系身分，圖 5k 圈外亮點強於圈內、無單夥伴陰性對照；(b) 圖 3 圖說將過量表現之 `dcreb2-b` 誤歸入「下調（downregulation）」，且圖例未另標 `dcreb2-b`；(c) 正文第 3 頁誤寫 `"2–24 to 12–24 h"`（應為 `2–14`）；(d) 行為方法未載電擊電壓／脈衝與精確樣本數 `n`／*p* 值，2 組圖（圖 2、3c）套用 one-way ANOVA 未說明；(e) 拼字瑕疵：`Institue of Physics`、`VDRG`（應為 `VDRC`）、圖 4 圖說漏 `/+`（`UAS-shits`）。

### 六、未來

**論文自陳的方向**：驗證 `orb` 下調是否消除 10xS 誘發的特定 mRNA 上升（對應 Crocker et al. 2016）；以功能生理實驗證實 `MBON-α3` 與 `MBON-β′2mp` 到 DAL 的突觸傳遞；尋找 `MBON-γ3,γ3β′1` 的下游目標；並在鞏固期測試 DAL 與三型 MBON 的輸出必要性。

**本庫關注的後續**：江安世團隊後續在 [[s-lin-2021-creba-crebb-dal-gating]] 直接引用本篇（圖 5C）建立「MB → 三型 MBON → DAL（CREBA/CREBB 門控）」系統框架，並於 [[s-lin-2022-crebb-5ht1a-mb-gating]] 與 [[s-hsu-2025-rrp1-redox-ltm]] 深入解析早期 α/β 葉與 DAL 的分子開關；另與同佇列之 [[s-yang-2016-additive-arm-mb-subsets]]（3 小時 ARM 中 `MBON-β′2mp` 輸出需求）及 [[s-li-2020-mb-connectome]]（hemibrain 連結體中 MBON→DAL 實測突觸數）形成直接檢驗點。

**尚未被回答的**：三型 MBON 各自在 0–12 h、2–14 h、4–16 h 具體由 ORB 局部轉譯了哪些下游蛋白質？為何阻斷頭尾任少 2 小時即可完全補償？

---

## 相關

- [[numbers]] — 登記三型 MBON 之 12 h 依序蛋白合成窗口、PI 柱高判讀值與品系篩選規模
- 主題：[[t-mbon-to-action]]、[[t-mbon-dan-feedback]]
- 概念：[[c-memory-consolidation]]、[[c-memory-engram]]、[[c-arm-asm]]、[[c-spaced-training]]、[[c-performance-index]]、[[c-acquisition-vs-retrieval]]、[[c-valence-coding]]、[[c-mb-compartment]]
- 實體：[[e-mbon]]、[[e-mbon-alpha3]]、[[e-mbon-beta2mp]]、[[e-mbon-v2-cluster]]、[[e-mbon-gamma5beta2a]]、[[e-dal-neuron]]、[[e-ricin-cs]]、[[e-shibire-ts]]、[[e-gal80ts]]、[[e-creb]]、[[e-grasp]]、[[e-t-maze]]、[[e-canton-s]]
- 相關來源：[[s-lin-2021-creba-crebb-dal-gating]]、[[s-lin-2022-crebb-5ht1a-mb-gating]]、[[s-hsu-2025-rrp1-redox-ltm]]、[[s-yang-2016-additive-arm-mb-subsets]]、[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-li-2020-mb-connectome]]
- 待開頁面：`e-orb`（oo18 RNA-binding protein）、`e-mbon-gamma3-gamma3beta1`、`e-mb082c`、`e-vt41043-gal4`、`e-vt16811-gal4`

## 出處

Wu, J.-K., Tai, C.-Y., Feng, K.-L., Chen, S.-L., Chen, C.-C., & Chiang, A.-S. (2017). Long-term memory requires sequential protein synthesis in three subsets of mushroom body output neurons in *Drosophila*. *Scientific Reports*, 7, 7112. https://doi.org/10.1038/s41598-017-07600-2

本篇為 CC BY 4.0 開放取用（© The Author(s) 2017），圖片依授權重製並標明出處。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC5540930/ 免費閱讀。
