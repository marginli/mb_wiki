---
title: "Neuropeptide F inhibits dopamine neuron interference of long-term memory consolidation in Drosophila"
citation: "iScience 24, 103506 (2021). doi: 10.1016/j.isci.2021.103506 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC8661542/)"
created: 2026-12-19
updated: 2026-12-19
tags: [source, active, mb-memory-dynamics]
confidence: high
---

<!-- 本機 PDF：papers/2021-Neuropeptide%20F%20inhibits%20dopamine%20neuron%20interference%20of%20long-term%20memory%20consolidation%20in%20Drosophila.pdf -->

# Neuropeptide F inhibits dopamine neuron interference of long-term memory consolidation in *Drosophila*
**神經胜肽 F 抑制多巴胺神經元對果蠅長期記憶鞏固的干擾**

| 項目 | 內容 |
|---|---|
| 出處 | iScience 24, 103506 (2021). doi: 10.1016/j.isci.2021.103506 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC8661542/) |
| 日期 | 出版：2021-12-17（收稿 2021-06-28・修訂 2021-09-13・接受 2021-11-22） |
| 通訊作者 | **連正章（Cheng-Chang Lien）**（cclien@ym.edu.tw）、**江安世（Ann-Shyn Chiang）**（aschiang@life.nthu.edu.tw，Lead contact） |
| 作者 | 共 11 人：**Kuan-Lin Feng**（共同第一作者）、Ju-Yun Weng（共同第一作者）、**Chun-Chao Chen（陳俊朝）**、Mohammed Bin Abubaker、Hsuan-Wen Lin（林宣文）、Ching-Che Charng、**Chung-Chuan Lo（羅中泉）**、J. Steven de Belle、**Tim Tully**、**Cheng-Chang Lien（連正章）**、**Ann-Shyn Chiang（江安世）** |
| 機構 | 國立清華大學生物科技研究所、腦科學研究中心、系統神經科學研究所與生命科學系；國立陽明交通大學神經科學研究所與腦科學研究中心；高雄醫學大學；國家衛生研究院；中國醫藥大學；美國聖地牙哥大學、內華達大學拉斯維加斯分校、MnemOdyssey LLC、加州大學聖地牙哥分校 Kavli Institute for Brain and Mind |
| 資料庫 | 原始數據寄存於 Mendeley Data（`https://doi.org/10.17632/g4rdw8rvxf.1`）；聲明無自創程式碼（連結體座標轉換使用開源套件 `navis`／`navis-flybrains` 與 `probreg`） |
| 補充資料 | Figures S1–S4、Data S1（`https://doi.org/10.1016/j.isci.2021.103506`；**本機 PDF 未附，本庫未取得**） |
| 編輯／審查 | 非具名審查制（*iScience* 未公開編輯與審查人姓名） |

> 本篇通訊作者為**江安世（Ann-Shyn Chiang）**與**連正章（Cheng-Chang Lien）**，共同作者含**陳俊朝（Chun-Chao Chen）**、**林宣文（Hsuan-Wen Lin）**、**羅中泉（Chung-Chuan Lo）**與 **Tim Tully**，直接銜接本庫 [[s-wu-2017-sequential-mbon-protein-synthesis]]、[[s-lin-2021-creba-crebb-dal-gating]]、[[s-lin-2022-crebb-5ht1a-mb-gating]] 與 [[s-hsu-2025-rrp1-redox-ltm]]。**本篇為 CC BY-NC-ND 4.0 開放取用**（© 2021 The Authors）；依本庫對禁止改作（ND）授權的統一規則，全篇六張主圖均以整頁原樣重製（不裁分格、不改色、不加標註）並逐張標明出處與授權。

---

## 為什麼重要

在果蠅嫌惡嗅覺學習中，訓練當下需要後外側原腦（PPL1）多巴胺神經元（[[e-dopaminergic-neuron]]）傳遞電擊懲罰訊號以寫入記憶，但訓練結束後，這些多巴胺神經元持續的自發放電卻會主動抹除記憶（[[c-active-forgetting]]）。大腦如何在 10 輪間隔訓練（10xS）後的鞏固期壓住這股「遺忘干擾」，讓記憶順利轉成依賴新蛋白質合成的長期記憶（LTM），一直是關鍵缺口。

本篇結合行為遺傳學、離體全細胞與細胞貼附電生理紀錄（ex vivo patch-clamp）及光遺傳學，提出一條完整的「去抑制門控（disinhibitory gate）」迴路：(1) 在 10xS 鞏固期，阻斷 [[e-mb504b]] 標記的四型 PPL1 DAN 會提升 1 天 LTM、活化則破壞 LTM（但不影響 10xM 抗麻醉記憶 ARM）；(2) 合成神經胜肽 F（NPF）可過極化全部四型 PPL1 DAN，但行為與電生理篩選鎖定僅 [[e-ppl1-alpha2alpha2]] 與 [[e-ppl1-alpha3]] 兩型上的 NPFR 為 10xS LTM 所必需；(3) 透過自建 split-Gal4 鎖定腦內一對 NPF 陽性的 `DAL2` 神經元——10xS（而非 10xM）會提高 DAL2 自發放電率，光活化 DAL2 可經 NPF 引起 PPL1-α2α′2 持續過極化，且 DAL2 的 NPF 與神經傳導輸出為 LTM 鞏固與提取所必需。

在本庫的知識座標中，本篇直接串接 [[c-active-forgetting]]、[[c-memory-consolidation]]、[[e-mb504b]]、[[e-ppl1-alpha2alpha2]] 與 [[e-ppl1-alpha3]]，也為本庫 [[s-charonitakis-2026-dishabituation-circuit]] 引用「Feng 2021」提供一手來源。然而閱讀本篇數據時必須留意幾項關鍵限制：全部 TARGET-RNAi 行為實驗均缺乏單親本對照（且圖 3O–P 顯示 `MB058B` 在未誘導的 20 °C 即出現 3 小時記憶異常升高）、PPL1-α3 的自發放電檢定僅達邊緣 *p* = 0.0522 且未測光遺傳抑制、DAL2 與 PPL1 之間在 [[e-hemibrain]] 連結體未見直接突觸，且全篇補充圖 S1–S4 與 Data S1 均未取得。

---

## 論文摘要（原文與中譯）

> Long-term memory (LTM) formation requires consolidation processes to overcome interfering signals that erode memory formation. Olfactory memory in Drosophila involves convergent projection neuron (PN; odor) and dopaminergic neuron (DAN; reinforcement) input to the mushroom body (MB). How post-training DAN activity in the posterior lateral protocerebrum (PPL1) continues to regulate memory consolidation remains unknown. Here we address this question using targeted transgenes in behavior and electrophysiology experiments to show that (1) persistent post-training activity of PPL1-α2α′2 and PPL1-α3 DANs interferes with aversive LTM formation; (2) neuropeptide F (NPF) signaling blocks this interference in PPL1-α2α′2 and PPL1-α3 DANs after spaced training to enable LTM formation; and (3) training-induced NPF release and neurotransmission from two upstream dorsal-anterior-lateral (DAL2) neurons are required to form LTM. Thus, NPF signals from DAL2 neurons to specific PPL1 DANs disinhibit the memory circuit, ensuring that periodic events are remembered as consolidated LTM.

**中譯**（本節為忠實翻譯，非自撰內容）：

長期記憶（LTM）的形成需要鞏固過程來克服會侵蝕記憶形成的干擾訊號。果蠅的嗅覺記憶涉及投射神經元（PN；氣味）與多巴胺神經元（DAN；強化訊號）匯聚輸入至蕈狀體（MB）。訓練後位於後外側原腦（PPL1）的 DAN 活性如何持續調控記憶鞏固仍屬未知。在此，我們在行為與電生理實驗中使用標靶轉殖基因探討此問題，並證明：（1）PPL1-α2α′2 與 PPL1-α3 DAN 訓練後的持續活性會干擾嫌惡 LTM 的形成；（2）間隔訓練後，神經胜肽 F（NPF）訊號會阻斷 PPL1-α2α′2 與 PPL1-α3 DAN 中的此項干擾，使 LTM 得以形成；（3）上游兩顆背前外側（DAL2）神經元受訓練誘發的 NPF 釋放與神經傳導為形成 LTM 所必需。因此，從 DAL2 神經元傳至特定 PPL1 DAN 的 NPF 訊號會對記憶迴路去抑制，確保週期性事件被記住並鞏固為 LTM。

---

## 科普文

想像你在暴風雨過後剛粉刷好一道水泥牆（長期記憶）：施工當下需要工人（多巴胺神經元）把水泥抹上去，但粉刷結束之後，如果工人還留在牆邊不停拿刮刀來回刮牆，未乾的水泥就會被刮花、永遠無法硬化（鞏固失敗）。在果蠅大腦裡，負責傳遞電擊懲罰訊號的後外側原腦多巴胺神經元（PPL1 DANs）就扮演這種雙面角色——訓練時它幫忙把「氣味＝危險」寫進記憶中樞「蕈狀體（mushroom body, MB）」，但訓練結束後它持續不斷的自發放電，反而像刮刀一樣不斷把剛形成的記憶抹掉。那麼，當果蠅經歷 10 輪中間穿插休息的間隔訓練（spaced training）時，大腦究竟怎麼叫這群「過動工人」先暫停手邊動作，好讓長期記憶順利硬化？

江安世與連正章團隊先用兩種溫控遺傳工具，在間隔訓練結束後的 24 小時鞏固期雙向操弄涵蓋四類 PPL1 多巴胺神經元的品系（`MB504B`）：用 `shibire^ts` 暫時關掉它們的輸出，1 天後的長期記憶反而顯著變好；用 `dTrpA1` 強迫它們持續興奮，長期記憶就大幅掉分，而不需要新蛋白質合成的 10 輪集中訓練記憶（ARM）則完全不受影響。**這說明訓練後 PPL1 多巴胺神經元的持續活躍，的確在雙向拉扯長期記憶的鞏固成敗。**

接著，作者把電極插進離體果蠅腦的單顆 PPL1 多巴胺神經元裡，在培養液滴入 500 nM 的神經胜肽 F（Neuropeptide F, NPF——一種常與飢餓和獎賞相關的神經調控胜肽），發現四類 PPL1 多巴胺神經元的膜電位全部明顯往下掉（過極化 4 到 7 毫伏），代表 NPF 就像一劑鎮定劑，能直接壓低它們的活躍度。於是作者在成蟲期用 RNA 干擾降低四類 PPL1 上的 NPF 受體（NPFR），結果果蠅失去長期記憶；但只要在鞏固期同步用 `shibire^ts` 關掉 PPL1 的輸出，失去的長期記憶又能完全救回來。進一步逐型拆分四類 PPL1 後，作者發現真正負責這道關卡的只有兩型——投射到垂直葉的 `PPL1-α2α′2` 與 `PPL1-α3`：把這兩型的 NPFR 關掉，長期記憶就會瓦解；在 `PPL1-α2α′2` 上直接測自發放電也顯示，10 輪間隔訓練後野生型的放電率顯著低於 NPFR 敲低組，而在未受訓果蠅中兩組並無差異（`PPL1-α3` 則呈現相同趨勢但尚未達傳統統計門檻）。

最後的問題是：這個關鍵的「鎮定劑 NPF」究竟是誰送來的？作者結合 `NPF` 與 `VT26999` 兩個驅動系統，在大腦裡精準抓出一對（全腦僅兩顆）過去未曾定名的背前外側神經元，命名為 **DAL2**（以區別於江安世團隊 2012 年發現、負責蛋白質合成的經典 DAL 神經元）。在成蟲期降低 DAL2 的 NPF 或在鞏固期切斷 DAL2 輸出，10 輪間隔訓練的長期記憶就垮掉；相反地，把電極插進 DAL2 量測，發現只有 10 輪間隔訓練會讓 DAL2 自發放電顯著變快（10 輪集中訓練則與未受訓組無顯著差異）。更直接的是，用橘紅光（590 nm）刺激表現光敏感通道 `CsChrimson` 的 DAL2 30 秒，同步記錄到的 `PPL1-α2α′2` 便出現長達數十秒的過極化，而在 DAL2 降低 NPF 後這段過極化就大幅縮小。**換言之，間隔訓練會啟動 DAL2 這對開關、釋放 NPF 去壓制會干擾鞏固的多巴胺神經元，透過「抑制一個抑制者（去抑制）」替長期記憶清出安全空間。**

**不過，在把這個乾淨的「兩顆細胞去抑制模型」當作定論之前，有三個關鍵保留點不可忽略。** 第一，全篇所有成蟲期 RNA 干擾行為實驗（圖 2G–L、圖 3、圖 4B–G）都只跟野生型對照組（`+/+`）相比，缺少只帶一半遺傳元件的單親本對照組；而圖 3O–P 自己就揭露 `MB058B` 品系即使在未啟動 RNA 干擾的 20 °C 下，3 小時記憶也莫名偏高，提醒我們遺傳背景可能混入干擾。第二，論文把 `PPL1-α2α′2` 與 `PPL1-α3` 並列為雙主角，但 `PPL1-α3` 的電生理放電差異只到邊緣不顯著（*p* = 0.0522），而且光刺激 DAL2 的實驗完全沒有測過 `PPL1-α3`。第三，作者在全腦電顯連結體裡找不到 DAL2 與 PPL1 之間的直接突觸，暗示 NPF 可能是隔空擴散的體積傳導（volume transmission），而且阻斷 DAL2 輸出竟然連隔天的「記憶提取期」都會出問題（圖 5B），這點還沒被放進作者的鞏固模型裡。**因此，本篇最強的貢獻是為「間隔訓練如何壓制多巴胺主動遺忘」提供了一組具名且有電生理佐證的上游胜肽開關（DAL2→NPF→PPL1-α2α′2），但 PPL1-α3 的生理細節、非突觸傳導路徑與提取期角色仍有待後續補齊。**

---

## 專業文

### 一、概述

- **主要問題**：果蠅經 10 輪間隔訓練（10xS）後，後外側原腦多巴胺神經元（PPL1 DANs）在訓練後的持續活性如何影響長期記憶（LTM）鞏固？神經胜肽 F（NPF）是否作為上游抑制訊號壓制特定 PPL1 DAN 的干擾活性？該 NPF 訊號源自腦內哪一群神經元？
- **重要性**：把「訓練後多巴胺神經元造成主動遺忘（[[c-active-forgetting]]）」與「間隔訓練如何成功進入蛋白質合成依賴型 [[c-memory-consolidation]]」兩條研究線接起來，並以活體行為搭配離體單細胞電生理與光遺傳，定位出一對釋放 NPF 的新識別神經元 `DAL2` 作為鞏固期的去抑制閘門。
- **發表當時的領域現狀（2021）**：Berry et al. (2012, 2018) 與 Sabandal et al. (2021) 已確立訓練後 PPL1 DANs（特別是 γ1pedc／MP1 與 γ2α′1／MV1）的持續振盪或放電經由 DAMB（[[e-dopamine-receptor]]）驅動主動遺忘，而睡眠與休息可壓低這股活性；Krashes et al. (2009) 則發現 dNPF 透過抑制 MB-MP1（[[e-ppl1-gamma1pedc]]）門控飢餓狀態下的獎賞記憶提取。在 LTM 鞏固方面，Plaçais et al. (2012) 曾指出 MP1/MV1 訓練後慢速振盪對 10xS LTM 鞏固有益，但垂直葉投射型 PPL1（[[e-ppl1-alpha2alpha2]]、[[e-ppl1-alpha3]]）在鞏固期的作用與調控機制尚未釐清。

### 二、方法

```mermaid
flowchart TD
    A["3–7 日齡果蠅（iso1CJ 背景）<br/>10xS（間隔 10 min）／10xM／1x<br/>OCT 0.15%、MCH 0.1%、70–75 V 電擊"] --> B["鞏固期 PPL1 雙向操弄（Fig. 1）<br/>MB504B > shits / dTrpA1（32 °C）"]
    A --> C["NPF 浴液電生理與 NPFR 敲低（Fig. 2–3）<br/>500 nM NPF 灌流（-60 mV）<br/>MB504B/320C/296B/058B/630B > NPFRi"]
    A --> D["DAL2 定位與功能驗證（Fig. 4–5）<br/>自建 DAL2 split-Gal4（NPF-DBD ∩ VT026999-AD）<br/>NPFi / shits（鞏固期與提取期）"]
    C --> E["訓練後 1–6 h 離體電生理<br/>PPL1 細胞貼附 SFR（25 °C，構成性 RNAi）<br/>DAL2 全細胞 SFR"]
    D --> F["光遺傳跨細胞驗證（Fig. 4J）<br/>DAL2 > CsChrimson（590 nm, 30 s）<br/>同步記錄 PPL1-α2α′2 膜電位"]
    B --> G["T 迷宮 120 s 測試（PI）<br/>One-way ANOVA + SNK／t-test（Prism 9）"]
    E --> G
    F --> G
```

- **果蠅品系與飼養**：`Canton-S w^1118 (iso1CJ)` 背景，標準玉米粉／酵母／洋菜飼料，20 ± 2 °C、70 ± 10% 相對濕度、12 h:12 h 光暗週期。PPL1 split-Gal4 皆採 Janelia／Aso 2014 品系：[[e-mb504b]]（四型全標）、[[e-mb320c]]（PPL1-γ1pedc）、`MB296B`（PPL1-γ2α′1）、`MB058B`（PPL1-α2α′2）、`MB630B`（PPL1-α3）。`DAL2 split-Gal4` 由 WellGenetics 以 CRISPR 建構 `NPF-T2A-Gal4DBD (III)`（靶向 `NPF/CG10342`）並與 `VT026999-p65AD@attP2` 重組。效應子含 [[e-shibire-ts]]、[[e-dtrpa1]]、[[e-gal80ts]]、`UAS-NPFR-RNAi (X)`、`UAS-NPF-RNAi (X)`（單一品系，Kacsoh et al. 2013）、`UAS-CsChrimson::mVenus (X)`。
- **行為訓練與測試**：3–7 日齡果蠅，每回兩組約 80–100 隻（互為 CS+/CS− 平衡）。氣味為 0.15% OCT 與 0.1% MCH；單輪為 90 s 適應 → 60 s CS+ 配 12 次 1.5 s、70–75 V dc 電擊（間隔 5 s）→ 45 s 空氣沖洗 → 60 s CS−。`10xS` 在自動化機器人訓練器執行 10 輪，**每輪間隔 10 分鐘**（與本庫多數團隊常用的 15 分鐘間隔不同）；`10xM` 連續 10 輪無間隔。T 迷宮 120 s 選擇計 PI（[[c-performance-index]]）。成蟲期 TARGET 敲低於訓練前 5 天移至 30–32 °C（圖標 32 °C）並持續至鞏固期；`shi^ts` 與 `dTrpA1` 於鞏固期移至 32 °C、測試前 30 min 移回 20 °C（提取期阻斷為測試前 30 min 升至 32 °C）。35 mM [[e-cycloheximide]]（溶於 5% 葡萄糖）過夜餵食。
- **電生理與光遺傳**：離體腦灌流人工血淋巴液（1.5 mM CaCl₂、4 mM MgCl₂，95% O₂/5% CO₂），Multiclamp 700B＋DigiData 1550B，10 kHz 取樣／4 kHz 低通濾波。合成 *Drosophila* NPF（86% 純度，500 nM）浴液灌流採全細胞電流鉗，注入固定負電流維持初始膜電位 −60 mV。PPL1 自發放電率（SFR）於訓練後 1–6 h 採細胞貼附（cell-attached）紀錄（穩定 > 5 min，紀錄後破膜注 biocytin 確認形態）；DAL2 SFR 因細胞貼附不穩改採全細胞紀錄。光遺傳以 590 nm 照光 30 s 活化 `DAL2 > CsChrimson`（± `NPF-RNAi`）並同步記錄以 `GMR82C10-lexA > LexAop-rCD2::GFP` 標記之 PPL1-α2α′2 膜電位（原文未載全反式視黃醛 ATR 餵食濃度與 590 nm 光強，亦未明寫該實驗完整雙系統雜交基因型組合）。
- **免疫染色與連結體比對**：4% PFA 固定、抗 DLG (1:20)、抗 NPF (1:200)、抗 NPFR-C (1:200)，FocusClear 封片於 Zeiss LSM 710（40× NA 1.2）成像。DAL2（FlyCircuit `npf-M-200004`）經 `navis-flybrains` 與 `probreg` 轉換至 [[e-hemibrain]] 比對突觸。統計採 GraphPad Prism 9：≥3 組用 one-way ANOVA＋SNK（*p* < 0.05）；2 組先以 Anderson-Darling 驗常態，常態用 unpaired Student's t-test、非常態用 Mann-Whitney U-test。

### 三、結果

#### 3.1 鞏固期 PPL1 DAN 活性雙向調控 10xS 長期記憶（圖 1）

![Figure 1](../../assets/feng2021-fig1.jpg)
<small>圖片出處：Feng, Weng, Chen et al. *iScience* 24: 103506 (2021), Figure 1（整頁原樣重製）。CC BY-NC-ND 4.0 開放取用（© 2021 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8661542/)。</small>

**原圖說（節錄）**：
> Figure 1. Post-training PPL1 DAN activity bidirectionally regulates aversive LTM. (A) *MB504B > UAS-mCD8::GFP* labeling of PPL1-γ1pedc, PPL1-γ2α′1, PPL1-α2α′2, and PPL1-α3 DANs (green) counterstained with anti-DLG immunostaining (magenta). Scale bar, 50 μm. (B) Blocking output from PPL1 DANs in *MB504B > UAS-shi^ts* flies during consolidation elevated 1-day memory after 10×S training (*n* = 20–22). (C) Memory was unaffected in these flies after 10×S when neuronal output was not blocked at 20°C (*n* = 8). (D) Blocking PPL1 DAN output during consolidation had no effect on 1-day memory after 10×M training (*n* = 8–14). (E) Activating PPL1 DANs in *MB504B > UAS-dTrpA1* flies during consolidation impaired 1-day memory after 10×S training (*n* = 12–13). (F) Memory was unaffected in these flies after 10×S when neuronal output was not activated at 20°C (*n* = 8–9). (G) Activating PPL1 DANs during consolidation had no effect on 1-day memory after 10×M training (*n* = 8–9).

**中譯**：圖 1：訓練後 PPL1 多巴胺神經元活性雙向調控嫌惡長期記憶。（A）`MB504B > UAS-mCD8::GFP` 標記 PPL1-γ1pedc、γ2α′1、α2α′2 與 α3（綠）並以抗 DLG 復染（洋紅），比例尺 50 μm。（B）在 10xS 鞏固期以 `MB504B > UAS-shi^ts` 阻斷輸出提高 1 天記憶（n = 20–22）。（C）20 °C 未阻斷時無影響（n = 8）。（D）10xM 鞏固期阻斷無影響（n = 8–14）。（E）10xS 鞏固期以 `MB504B > UAS-dTrpA1` 活化 PPL1 損害 1 天記憶（n = 12–13）。（F）20 °C 未活化時無影響（n = 8–9）。（G）10xM 鞏固期活化無影響（n = 8–9）。

**解讀**：本圖具備完整的雙單親本對照（`shi^ts/+`、`dTrpA1/+`、`MB504B/+`），是全篇遺傳對照最嚴謹的一套行為數據。從圖判讀，鞏固期阻斷 PPL1 讓 10xS 1 天記憶均值由兩對照組約 12 升至約 17（`*`, *p* < 0.05，n = 20–22，圖 1B）；活化則由約 14–15 降至約 7（`*`, *p* < 0.05，n = 12–13，圖 1E）。值得注意的是：(1) 兩組對照的 32 °C 10xS 基準 PI 偏低（僅約 12–15，相較於 20 °C 圖 1F 實驗組均值約 29 與圖 5C 的約 32–36），顯示 24 小時 32 °C 熱暴露本身已壓低基礎表現，故 `shi^ts` 的提升幅度（約 +5 分）需要高樣本數（n = 20–22）才達 *p* < 0.05；(2) 兩項操弄皆不影響 10xM 24 小時 ARM（圖 1D、1G），支持 PPL1 訓練後干擾具 LTM 專一性，但本圖未測 1x 學習與周邊感官對照。

#### 3.2 NPF 過極化四型 PPL1，且 PPL1 上之 NPFR 為 LTM 所必需（圖 2）

![Figure 2](../../assets/feng2021-fig2.jpg)
<small>圖片出處：Feng, Weng, Chen et al. *iScience* 24: 103506 (2021), Figure 2（整頁原樣重製）。CC BY-NC-ND 4.0 開放取用（© 2021 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8661542/)。</small>

**原圖說（節錄）**：
> Figure 2. Aversive LTM formation requires inhibitory NPF signaling to PPL1 DANs. (A) Schematic of current-clamp recording of four types of PPL1 DANs. (B–E) Morphologies of PPL1 DANs (FlyCircuit database) (top). Post-hoc staining of recorded PPL1 DANs (middle). Scale bar, 50 μm. Representative traces of tested PPL1 DANs upon bath application of 500 nM NPF (bottom). (F) Quantification of hyperpolarized membrane potentials compared with the baseline before NPF application (*n* = 5–7). (G) Adult-stage-specific downregulation of *NPFR* targeted to all PPL1 DANs in *MB504B > UAS-NPFRi; tub-Gal80^ts* flies impaired 1-day memory after 10×S training (*n* = 10–11). (H) Memory was unaffected after 10×S at 20°C (*n* = 9–11). (I) LTM reduction was not further impaired by CXM feeding (*n* = 8). (J) No effect on 1-day memory after 10×M (*n* = 8–12). (K) Did not affect 5-min memory after 10×S (*n* = 8). (L) Did not affect 3-h memory after 1× (*n* = 8–10). (M) Acute *shi^ts* expression in PPL1 DANs during consolidation at 32°C rescued 1-day memory impaired by *NPFR* downregulation (*n* = 20–23). (N) Deficit was not rescued at 20°C (*n* = 20–22).

**中譯**：圖 2：嫌惡長期記憶形成需要對 PPL1 DANs 的抑制性 NPF 訊號。（A–F）四型 PPL1 的電流鉗紀錄與 500 nM NPF 浴液灌流過極化定量（n = 5–7）。（G–L）成蟲期於 `MB504B` 敲低 `NPFR` 破壞 10xS 1 天記憶（G，n = 10–11），20 °C 無影響（H），CXM 不再進一步降低（I），且不影響 10xM 1 天（J）、10xS 5 分鐘（K）與 1x 3 小時記憶（L）。（M–N）於鞏固期以 32 °C `shi^ts` 阻斷 PPL1 可救回構成性 `NPFR` 敲低之 10xS LTM 缺陷（M，n = 20–23），20 °C 則無法救回（N，n = 20–22）。

**解讀**：電生理（圖 2B–F，從圖判讀，n = 5–7）提供直接證據：500 nM NPF 使四型 PPL1 均顯著過極化（γ1pedc 約 −5.5 mV `***`、γ2α′1 約 −4.3 mV `**`、α2α′2 約 −6.7 mV `***`、α3 約 −7.1 mV `***`）。行為上，成蟲期敲低四型 PPL1 的 NPFR 使 10xS 1 天 PI 由 `+/+` 約 19 降至約 8（`*`，圖 2G），且餵食 35 mM CXM 呈遮蔽（occlusion，約 7 vs 約 10，ns，圖 2I），不影響 10xM、5 分鐘或 3 小時記憶（圖 2J–L）。最關鍵的上位（epistasis）證據在圖 2M–N（具完整單親本對照，n = 20–23）：構成性 `MB504B > NPFRi` 使 PI 由約 14 降至約 5（`**`），而在鞏固期升溫 32 °C 啟動 `shi^ts` 阻斷 PPL1 後即救回至約 14（`**`），20 °C 未啟動則不救回（約 14–16 vs 對照約 20–23，`*`）——確立 NPFR 缺失造成的 LTM 缺陷確實透過「PPL1 鞏固期過度輸出」媒介。惟圖 2G–L 全缺單親本對照，且圖 2M–N 改用無 `tub-Gal80^ts` 的構成性 RNAi。

#### 3.3 鎖定 PPL1-α2α′2 與 PPL1-α3 兩型垂直葉 DAN（圖 3）

![Figure 3](../../assets/feng2021-fig3.jpg)
<small>圖片出處：Feng, Weng, Chen et al. *iScience* 24: 103506 (2021), Figure 3（整頁原樣重製）。CC BY-NC-ND 4.0 開放取用（© 2021 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8661542/)。</small>

**原圖說（節錄）**：
> Figure 3. NPF-mediated inhibition of two types of PPL1 DANs is required for LTM formation. (A–C) PPL1-γ1pedc (`MB320C`): *NPFR* downregulation did not affect 10×S 1-day memory (*n* = 13–15) or SFR (*n* = 8–9). (D–F) PPL1-γ2α′1 (`MB296B`): no effect on 10×S 1-day memory (*n* = 9–10) or SFR (*n* = 7). (G–I) PPL1-α2α′2 (`MB058B`): impaired 10×S 1-day memory (*n* = 8) and abolished the 10×S-induced decrease in SFR (*n* = 7–9). (J–L) PPL1-α3 (`MB630B`): impaired 10×S 1-day memory (*n* = 10) and showed a trend toward increased SFR after 10×S (p = 0.0522, *n* = 5–7). (M–P) Controls: 20°C 10×S 1-day (*n* = 8), 32°C 1× learning (*n* = 8–11), 32°C 1× 3-h (*n* = 8), 20°C 1× 3-h (*n* = 7–8).

**中譯**：圖 3：長期記憶形成需要 NPF 對兩型 PPL1 DANs 的抑制。（A–F）在 PPL1-γ1pedc（`MB320C`）或 PPL1-γ2α′1（`MB296B`）敲低 `NPFR` 不影響 10xS 1 天記憶或訓練後自發放電率（SFR）。（G–L）在 PPL1-α2α′2（`MB058B`）與 PPL1-α3（`MB630B`）敲低 `NPFR` 均破壞 10xS 1 天記憶（H、K），並消除 PPL1-α2α′2 受 10xS 誘發的 SFR 下降（I），在 PPL1-α3 則呈 SFR 上升趨勢（L，*p* = 0.0522）。（M–P）20 °C 10xS、1x 即時學習與 3 小時記憶對照。

**解讀**：逐型拆分四條 split-Gal4 後呈現明確的垂直葉 vs 水平葉分化：γ1pedc（圖 3B，約 20 vs 約 19，ns）與 γ2α′1（圖 3E，約 17 vs 約 12，ns）敲低 NPFR 不影響 10xS LTM；唯有 [[e-ppl1-alpha2alpha2]]（`MB058B`，圖 3H，約 19 降至約 0，`***`，n = 8）與 [[e-ppl1-alpha3]]（`MB630B`，圖 3K，約 18 降至約 7，`***`，n = 10）顯著垮掉。細胞貼附 SFR 紀錄（訓練後 1–6 h，25 °C，構成性 RNAi）顯示，10xS 訓練後野生型 PPL1-α2α′2 放電率（約 2.1 Hz）顯著低於 NPFR 敲低組（約 3.8 Hz，`*`），而未受訓（naïve）果蠅兩組無顯著差異（約 3.4 vs 約 3.3 Hz，圖 3I；注意 `10xS WT` 與未受訓 `WT` 之間圖面並無顯著標記，但原文圖說仍寫「消除了 10xS 誘發的 SFR 下降」，屬單篇圖文輕微不一致）。然而本圖另存在三處重大稽核點：(1) **PPL1-α3 的電生理並未達統計顯著**（約 1.4 vs 約 2.2 Hz，**p = 0.0522**，n = 5–7，且缺 Naïve 對照，圖 3L）；(2) **圖 3O–P 暴露遺傳背景問題**：`MB058B > NPFRi;tub-Gal80^ts` 的 1x 3 小時記憶在 32 °C（約 52 vs 約 33，`**`）與未誘導的 20 °C（約 41 vs 約 26，`*`）皆異常升高，且全圖行為組皆缺單親本對照；(3) 圖 3B 圖說誤寫成「10xS 訓練後才升至 32 °C」，與上方 5 天誘導時間軸圖示不符。

#### 3.4 間隔訓練活化一對 NPF 陽性 DAL2 神經元並光遺傳抑制 PPL1-α2α′2（圖 4）

![Figure 4](../../assets/feng2021-fig4.jpg)
<small>圖片出處：Feng, Weng, Chen et al. *iScience* 24: 103506 (2021), Figure 4（整頁原樣重製）。CC BY-NC-ND 4.0 開放取用（© 2021 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8661542/)。</small>

**原圖說（節錄）**：
> Figure 4. Training-induced NPF signaling from DAL2 neurons inhibits PPL1 DANs. (A1–A4) DAL2 split-Gal4 expression of *mCD8::GFP* (green), anti-DLG (magenta), and NPF immunostaining (red). Scale bar, 50 μm. (B) Adult-stage *NPF* downregulation in DAL2 impaired 10×S 1-day memory (*n* = 8). (C) Unaffected at 20°C (*n* = 8). (D) Not further impaired by CXM (*n* = 10). (E) No effect on 10×M 1-day (*n* = 10). (F) No effect on 1× learning (*n* = 8–10). (G) No effect on 1× 3-h (*n* = 6–8). (H–I) DAL2 whole-cell SFR was higher after 10×S than naïve and 10×M (*n* = 9–17). (J) Photoactivation of `DAL2 > CsChrimson` (590 nm, 30 s) induced prolonged hyperpolarization in PPL1-α2α′2 DANs (black), reduced by `NPFi` (red) (*n* = 6).

**中譯**：圖 4：訓練誘發之 DAL2 神經元 NPF 訊號抑制 PPL1 DANs。（A1–A4）`DAL2 split-Gal4` 專一標記一對 NPF 陽性 DAL2 神經元（註：原圖說誤拼為 `NFP`）。（B–G）成蟲期於 DAL2 敲低 `NPF` 破壞 10xS 1 天記憶（B，n = 8），20 °C 無影響（C），CXM 遮蔽（D），不影響 10xM、1x 學習與 3 小時記憶（E–G；註：原圖說 E 誤拼為 `NPR`）。（H–I）DAL2 自發放電率於 10xS 後高於未受訓與 10xM（n = 9–17）。（J）590 nm 光活化 DAL2 30 秒在 PPL1-α2α′2 誘發持久過極化（黑），敲低 DAL2 的 NPF 後顯著減弱（紅）（n = 6）。

**解讀**：本圖是全篇核心突破：自建 `DAL2 split-Gal4`（`NPF-DBD ∩ VT026999-AD`）精準標記全腦唯一一對 NPF 陽性 DAL2 神經元（圖 4A1–A4）。成蟲期敲低 DAL2 的 NPF 使 10xS 1 天 PI 由 `+/+` 約 19 降至約 10（`*`，n = 8，圖 4B），且呈 CXM 遮蔽、不影響 10xM／1x／3h（圖 4D–G）。全細胞電生理顯示 10xS 後 DAL2 自發放電率升至約 0.90 Hz（顯著高於未受訓組約 0.50 Hz `*` 與 10xM 約 0.25 Hz `**`，而 10xM 與未受訓組無顯著差異；n = 9–17，圖 4H–I；縱軸漏標單位 `Hz`，且未說明訓練後紀錄時間窗）。圖 4J 光遺傳跨細胞電生理直接證實，590 nm 活化 DAL2 30 秒在 PPL1-α2α′2 誘發約 −2.5 mV 的持久過極化，共表現 `NPF-RNAi` 後減弱至約 −0.7 mV（`**`，n = 6）。惟圖 4J 波形顯示光刺激開始初期其實先出現短暫去極化、隨後才轉為持久過極化——作者雖於正文有記錄並以無 CsChrimson 對照（Fig. S4）確認其特異性，但未對該雙相反應的機制提出解釋，且未交代 ATR 濃度與光強，也未測試 PPL1-α3。

#### 3.5 DAL2 神經傳導輸出於鞏固期與提取期皆為 LTM 所必需（圖 5）

![Figure 5](../../assets/feng2021-fig5.jpg)
<small>圖片出處：Feng, Weng, Chen et al. *iScience* 24: 103506 (2021), Figure 5（整頁原樣重製）。CC BY-NC-ND 4.0 開放取用（© 2021 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8661542/)。</small>

**原圖說（節錄）**：
> Figure 5. Aversive LTM consolidation and retrieval requires DAL2 neuron output. (A) Blocking output from DAL2 neurons in *DAL2 > UAS-shi^ts* at 32°C during consolidation impaired 1-day memory after 10×S (*n* = 7–12). (B) Blocking during retrieval impaired 1-day memory after 10×S (*n* = 8–10). (C) Unaffected at 20°C (*n* = 8–10). (D) No effect on 10×M consolidation (*n* = 8–12). (E) No effect on 1× learning (*n* = 8).

**中譯**：圖 5：嫌惡長期記憶的鞏固與提取均需要 DAL2 神經元輸出。（A）鞏固期 32 °C 阻斷 DAL2 輸出破壞 10xS 1 天記憶（n = 7–12）。（B）提取期 32 °C 阻斷亦破壞 10xS 1 天記憶（n = 8–10）。（C）20 °C 無影響（n = 8–10）。（D）不影響 10xM 鞏固（n = 8–12）。（E）不影響 1x 學習（n = 8）。

**解讀**：圖 5 具完整雙單親本對照（`shi^ts/+` 與 `DAL2/+`），顯示鞏固期阻斷 DAL2 幾乎完全消除 10xS LTM（PI 由約 22–23 降至約 2，`***`，圖 5A），幅度比單獨敲低 NPF（圖 4B 降至約 10）更強；作者於討論節亦指出，`shi^ts` 抑制 dynamin 會同時阻斷經典突觸神經傳導與依賴 dynamin 的神經胜肽（NPF）囊泡釋放（引 Wong et al. 2015），因此無法區分 DAL2 是否尚需非 NPF 的經典共傳導訊號，或僅因 `NPF-RNAi` 敲低不完全。更值得注意的是圖 5B：僅在測試前 30 分鐘（提取期）阻斷 DAL2 輸出，10xS 1 天記憶即由約 19–20 降至約 8（`*`，n = 8–10）。這顯示 DAL2 在提取期同樣扮演必要角色，但作者的圖 6 模型完全未涵蓋提取期機制。

#### 3.6 鞏固期去抑制門控模型（圖 6）

![Figure 6](../../assets/feng2021-fig6.jpg)
<small>圖片出處：Feng, Weng, Chen et al. *iScience* 24: 103506 (2021), Figure 6（整頁原樣重製）。CC BY-NC-ND 4.0 開放取用（© 2021 The Authors）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8661542/)。</small>

**原圖說（節錄）**：
> Figure 6. Model: NPF inhibits DAN interference for LTM consolidation. Persistent post-training activity of PPL1-α2α′2 and -α3 DANs interfere with LTM consolidation (left). DAL2 neurons are activated by 10×S training and release NPF. NPF inhibits interfering post-training activity of PPL1-α2α′2 and -α3 DANs allowing LTM consolidation (right).

**中譯**：圖 6：模型：NPF 抑制多巴胺神經元干擾以促成長期記憶鞏固。PPL1-α2α′2 與 -α3 訓練後的持續活性干擾 LTM 鞏固（左）；10xS 訓練活化 DAL2 並釋放 NPF，抑制該干擾活性使 LTM 得以鞏固（右）。

**解讀**：模型清楚對比 `1x / 10xMs`（左）與 `10xSp`（右）的去抑制門控，但至少有三處超過實證邊界：(1) 將 PPL1-α3 與 PPL1-α2α′2 等量齊觀，但前者缺乏顯著 SFR 差異（*p* = 0.0522）與光遺傳驗證；(2) 未反映 FlyEM hemibrain 查無 DAL2→PPL1 直接突觸（需仰賴體積傳導或未識別中間神經元）；(3) 未納入圖 5B 的提取期需求。

### 四、討論

- **垂直葉 vs 水平葉 PPL1 的功能分工**：過去主動遺忘研究多聚焦於投射至 γ 葉與柄部的 PPL1-γ1pedc（MP1）與 PPL1-γ2α′1（MV1）（Berry et al. 2012, 2018），且 Krashes et al. (2009) 指出 dNPF 抑制 MP1 以門控飢餓下的獎賞記憶提取。本篇雖證實外源 500 nM NPF 能過極化全部四型 PPL1（圖 2F），但在 10xS 嫌惡 LTM 鞏固中，唯有投射至垂直葉 α/α′ 區的 [[e-ppl1-alpha2alpha2]] 與 [[e-ppl1-alpha3]] 需要 NPFR（圖 3），與垂直葉 MBON（如 [[e-mbon-alpha3]]）負責 LTM 鞏固的解剖線索吻合。
- **非突觸體積傳導的推測**：作者比對 FlyCircuit 與 [[e-hemibrain]] 連結體後未找到 DAL2 至 PPL1 的直接突觸（Fig. S3F–G，未取得），因此推測 NPF 採神經胜肽常見的旁分泌／體積傳導（volume transmission）或經由未定位的間接路徑作用。此推測與圖 4J 光刺激後數十秒的緩慢持久過極化時間尺度相容，但無法解釋光刺激初期的快速去極化。
- **與既有 DAL 記憶迴路的關係**：作者強調本篇命名的 **DAL2**（一對 NPF 陽性神經元，投射至上背前原腦 SDFP）與江安世團隊 2012 年發現、由 [[e-g0431-gal4]] 標記的經典 [[e-dal-neuron]]（負責 CREBA/CREBB 與 *CaMKII*/*per* 轉錄，見 [[s-lin-2021-creba-crebb-dal-gating]]）是**不同對細胞**，但兩者皆位於背前外側皮質區且在 10xS LTM 鞏固與提取期均為必需。

### 五、問題與限制

1. **論文 Limitations 專節自陳的三項限制與 `shi^ts` 機制侷限**：(a) 內源 NPF 生理濃度未知，500 nM 合成 NPF 的過極化幅度是否對應真實生理濃度或突觸後 NPFR 數量均未知；(b) 無法排除多對多作用（DAL2 釋放的 NPF 可能同時作用於 KC／MBON，PPL1 亦可能接收其他來源的 NPF）；(c) 相同條件下個體間 DAN 自發放電變異大；(d) 討論節另承認 `shi^ts` 同時阻斷經典突觸傳遞與胜肽囊泡釋放，無法分離兩者。
2. **所有 TARGET-RNAi 行為實驗均缺乏單親本遺傳對照**：圖 2G–L、圖 3B/E/H/K/M–P 與圖 4B–G 全部只和 `+/+` 野生型比較，未設 `Gal4/+` 與 `UAS-RNAi;tub-Gal80^ts/+` 對照組；圖 3O–P 顯示 `MB058B > NPFRi;tub-Gal80^ts` 即使在未誘導的 20 °C 下 3 小時記憶仍異常顯著升高（`*`），直接暴露遺傳背景干擾的風險。
3. **單一 RNAi 品系且缺乏周邊感官對照**：`NPF-RNAi` 與 `NPFR-RNAi` 皆只使用單一品系（無第二條獨立 RNAi 或回補實驗），全文亦未提供任何氣味迴避或電擊迴避測試，且未見驗證 DAL2 端 `NPF-RNAi` 敲低效率的免疫染色數據。
4. **PPL1-α3 的電生理與光遺傳證據薄弱**：圖 3L 的 PPL1-α3 自發放電差異未達顯著（*p* = 0.0522，n = 5–7）且缺未受訓對照；圖 4J 光遺傳跨細胞紀錄亦只測了 PPL1-α2α′2、未測 PPL1-α3。
5. **電生理與行為實驗的溫度與表現方式不一致**：行為採 `tub-Gal80^ts` 32 °C 成蟲誘導 5 天，電生理（圖 3C/F/I/L）改用構成性 RNAi 且圖示溫度為 25 °C（方法節飼養溫度為 20 ± 2 °C）；DAL2 電生理改用全細胞紀錄且未交代訓練後量測時間窗。
6. **10xS 間隔為 10 分鐘且對照組 LTM 基準偏低**：本篇 10xS 採用 10 分鐘間隔（非多數文獻之 15 分鐘），且多數 32 °C 實驗對照組 PI 僅約 12–20（低於 20 °C 圖 5C 的約 32–36），壓縮了組間動態範圍。
7. **本庫稽核之單篇自身不一致與方法缺漏（至少 10 項）**：(a) 圖 3I 圖說宣稱「消除了 10xS 誘發的 SFR 下降」，但圖面在未受訓 WT 與 10xS WT 之間並無顯著標記（唯一 `*` 在 10xS WT vs 10xS NPFRi）；(b) 圖 4J 未交代 ATR 餵食濃度與 590 nm 光強，對光刺激初期之短暫去極化亦無機制解釋；(c) 圖 5B 提取期阻斷 DAL2 顯著損壞 LTM，但圖 6 模型完全未納入；(d) Key Resources Table 寫 `biotinylated goat anti-rabbit IgG` 貨號 `B2770`，STAR Methods 正文卻寫 `A10518`；(e) Key Resources Table 誤拼 `VT026999-p56AD`（應為 `p65AD`）、`BDRC`（應為 `BDSC`）與軟體名 `Clamplex 10`（應為 `Clampex 10`）；(f) 圖 4 圖說出現 `NFP immunostaining`（應為 `NPF`）與 `Acute NPR downregulation`（應為 `NPF`），圖 4I 縱軸漏標單位 `Hz`；(g) 圖 3B 圖說誤寫「訓練後升至 32 °C」，與上方 5 天誘導圖示矛盾；(h) 圖 2B/F 與圖 3A 標記 `PPL1-γ1ped`（漏 `c`），Discussion 第 9 頁漏印 `′1`（寫成 `PPL1-γ2α`）；(i) Key Resources Table 列出 `VT45661-LexA`、`UAS-syt::HA`、`UAS-Dscam::GFP` 與 GRASP 工具但正文未述用途（推測位於未取得之補充資料 Figs. S1–S4、Data S1）。

### 六、未來

**論文自陳的方向**：作者建議未來需釐清 (1) 10xS 間隔訓練經由何種上游迴路選擇性活化 DAL2（而非 10xM）；(2) DAL2 釋放 NPF 抑制 PPL1-α2α′2 與 PPL1-α3 的精確傳導模式（體積傳導或間接中間神經元）；(3) NPF 在 PPL1 上啟動的下游細胞內訊號（如 Gi/o 抑制 cAMP 或開啟內向整流鉀通道）。

**本庫關注的後續**：本篇與同團隊的 [[s-lin-2021-creba-crebb-dal-gating]]、[[s-lin-2022-crebb-5ht1a-mb-gating]]、[[s-hsu-2025-rrp1-redox-ltm]] 共同拼出「間隔訓練多層門控（DAL 的 CREBA/Rrp1、早期 α/β KC 的 CREBB/5-HT1A、DAL2 的 NPF→PPL1 去抑制）」藍圖；同時亦與 [[s-wang-2023-forgotten-memory-retrieval]]、[[s-lee-2025-humidity-water-memory-interaction]] 的主動遺忘線形成互補——前者研究遺忘後如何喚回，本篇則研究鞏固期如何擋下多巴胺遺忘干擾。

**尚未被回答的問題**：(1) 單獨在鞏固期阻斷或活化 PPL1-α2α′2 或 PPL1-α3（而非整群 `MB504B`）是否足以雙向調控 LTM？(2) 在 DAL2 表現 `NPF-RNAi` 並於鞏固期同時阻斷 PPL1-α2α′2 能否救回 LTM？(3) DAL2 在記憶提取期（圖 5B）的作用是否同樣經由 NPF 與 PPL1，抑或另有下游路徑？

---

## 相關

- [[c-memory-consolidation]] — 本篇確立間隔訓練鞏固期需要 DAL2→NPF→PPL1 去抑制門控
- [[c-active-forgetting]] — 訓練後 PPL1-α2α′2 與 PPL1-α3 持續放電扮演干擾鞏固的主動遺忘訊號
- [[c-spaced-training]] — 僅 10xS（非 10xM）提高 DAL2 自發放電率並啟動 NPF 去抑制
- [[e-mb504b]] — 本篇圖 1–2 用於標記與操弄四型 PPL1 DANs
- [[e-ppl1-alpha2alpha2]] — 本篇鎖定之兩型 LTM 鞏固干擾 DAN 之一，具完整行為、SFR 與光遺傳過極化證據
- [[e-ppl1-alpha3]] — 本篇鎖定之另一型 LTM 鞏固干擾 DAN（行為顯著，SFR 僅 *p* = 0.0522）
- [[e-ppl1-gamma1pedc]]、[[e-ppl1-gamma2alpha1]] — 外源 NPF 可過極化，但敲低 NPFR 不影響 10xS 1 天 LTM
- [[e-dal-neuron]] — 經典 DAL 神經元，須與本篇新命名的 NPF 陽性 `DAL2` 嚴格區分
- [[s-lin-2021-creba-crebb-dal-gating]]、[[s-wu-2017-sequential-mbon-protein-synthesis]] — 同團隊 LTM 鞏固研究線
- [[s-charonitakis-2026-dishabituation-circuit]] — 引用本篇作為 PPL1 細胞體相鄰之依據
- [[e-mb058b]] — 標記 PPL1-α2α′2 之單型驅動品系
- 待開頁面：`e-dal2-neuron`（目前僅本篇 1 篇來源使用，未過兩篇門檻）、`e-npf`（待累計第二篇實際操弄來源）、`e-mb630b`

---

## 出處

Feng, K.-L., Weng, J.-Y., Chen, C.-C., Abubaker, M. B., Lin, H.-W., Charng, C.-C., Lo, C.-C., de Belle, J. S., Tully, T., Lien, C.-C., & Chiang, A.-S. (2021). Neuropeptide F inhibits dopamine neuron interference of long-term memory consolidation in *Drosophila*. *iScience*, 24, 103506. https://doi.org/10.1016/j.isci.2021.103506

> 圖片版權：本頁六張圖均以 CC BY-NC-ND 4.0 授權整頁原樣重製自原文（© 2021 The Authors），未裁分格、未改色、未加標註。
