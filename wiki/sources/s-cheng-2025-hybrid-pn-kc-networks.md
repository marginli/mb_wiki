---
title: "Hybrid neural networks in the mushroom body drive olfactory preference in Drosophila"
citation: "Science Advances 11(22), eadq9893 (2025). doi: 10.1126/sciadv.adq9893 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12124391/)"
created: 2026-12-11
updated: 2026-12-11
tags: [source, active, mb-odor-coding]
confidence: high
---
<!-- 本機 PDF：papers/2025-Hybrid%20neural%20networks%20in%20the%20mushroom%20body%20drive%20olfactory%20preference%20in%20Drosophila.pdf -->

# Hybrid neural networks in the mushroom body drive olfactory preference in *Drosophila*

**果蠅蕈狀體中的混合神經網路驅動嗅覺偏好**

| 項目 | 內容 |
|---|---|
| **出處** | Science Advances 11(22), eadq9893 (2025). doi: 10.1126/sciadv.adq9893 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12124391/) |
| 日期 | 投稿 2024-06-10・接受 2025-04-25・出版 2025-05-30（11 卷 22 期，eadq9893，共 15 頁） |
| 通訊作者 | **Ann-Shyn Chiang（江安世）**（aschiang@life.nthu.edu.tw）、**Chung-Chuan Lo（羅中泉）**（cclo@mx.nthu.edu.tw）、**Ting-Kuo Lee（李定國）**（tklee@phys.sinica.edu.tw） |
| 作者 | 7 人：Li-Shan Cheng†、Ching-Che Charng†（共同第一作者）、Ruei-Huang Chen、Kuan-Lin Feng、**Ann-Shyn Chiang**‡、**Chung-Chuan Lo**‡、**Ting-Kuo Lee**‡ |
| 機構 | 國立清華大學物理系、系統神經科學研究所與生命科學系、腦科學研究中心；加州大學聖地牙哥分校 Kavli 腦與心智研究所；中央研究院物理研究所；高雄醫學大學生物醫學暨環境生物學系；國家衛生研究院分子與基因醫學研究所；中國醫藥大學臨床醫學研究所 |
| 資料庫／程式碼 | Dryad 資料與程式碼：<https://doi.org/10.5061/dryad.jh9w0vtnc>；GitHub 更新版程式碼：<https://github.com/cluster159/-Hybrid-Neural-Networks-in-the-Mushroom-Body-Drive-Olfactory-Preference-in-Drosophila> |
| 補充資料 | Supplementary Methods、Figs. S1–S29、Tables S1–S10（**本庫未下載**，正文凡引述補充圖表之處均標明依正文轉述） |
| 編輯／審查 | *Science Advances* 不公開審查人姓名 |

> 與本庫有關的作者：**江安世（Ann-Shyn Chiang）**、**羅中泉（Chung-Chuan Lo）**、**李定國（Ting-Kuo Lee）**（國立清華大學腦科學研究中心／中央研究院物理研究所）。**本篇為 CC BY 4.0 開放取用**（PDF 首頁版權欄載明 Creative Commons Attribution license 4.0），圖片與 PDF 可自由使用與散布；本庫仍只提供 PMC 全文連結、不把 PDF 放進 git，並逐張標明出處與授權。

---

## 為什麼重要

本庫 [[t-stereotypy-to-individualization]] 這條線長期掛著一個未裁決的正面衝突（[[syn-contradictions]] 1.28）：[[s-caron-2013-random-convergence]] 用保留「每個嗅小球總連結頻率」的洗牌模型，在 200 顆 Kenyon 細胞（KC）上找不到任何接線結構；[[s-chan-2026-biased-connectivity-categorization]] 在 [[e-hemibrain]] 上宣稱 α/β 與 α′/β′ KC 偏好接收食物氣味投射神經元（PN），但它的洗牌沒有扣掉各型 PN 本身的連結豐度，因此「豐度就能解釋偏誤」的質疑一直沒有被拆開。本篇直接補上這塊缺口：**它沿用與 Caron 2013 相同、保留每顆 PN 鈕扣連結數的洗牌基準，在 [[e-hemibrain]] 的 106 條單小球 PN 與 1,745 顆 KC 上依然測出強烈的「L 形混合網路」結構**——食物相關的第 3 群 PN 發散投射到所有三型 KC，而包含費洛蒙通道的第 1 群 PN 則集中匯聚到 γ KC。

本篇的另一個關鍵貢獻，是把過去十年間三批彼此看似矛盾的結論（Caron 2013 的「隨機」、Zheng 2022 在 [[e-fafb]] 看到的「只有食物核心群」、以及本篇在 hemibrain 看到的「L 形混合」）**放回同一把取樣完整度的尺上**。作者將 hemibrain 降採樣到 Caron 2013 的 200 顆部分連結資料時，結構隨即消失；降採樣到 FAFB 較少的 γ 爪數（僅約 hemibrain 的一半）與較少的 α/β 細胞數時，第 1 群的聚類關聯也跟著減弱。換言之，前人之間的歧異至少有一部分來自資料完整度，而不是果蠅大腦本身不同。

同時，本篇把結構分析往前後各延伸了一步：往外看到嗅葉（antennal lobe, AL）、蕈狀體萼（calyx, CA）與側角（[[e-lateral-horn]]）三個腦區共享同一套空間分隔；往下則結合 DoOR 2.0 反應資料庫做了活體鈣造影驗證與人工氣味模擬。但本頁稽核也指出本篇最需要打折的三個環節：行為偏好預測（圖 3I）把 52 個嗅小球的相關係數當權重套回同一批 46 種氣味而未做交叉驗證、活體鈣造影在 β 對 γ 一側只呈現 5 種氣味且回歸高度受單一極端點拉動，以及方法節留有數處明顯的剪貼筆誤（如將 488 nm 寫成紅光刺激）。

---

## 論文摘要（原文與中譯）

In *Drosophila melanogaster*, olfactory encoding in the mushroom body (MB) involves thousands of Kenyon cells (KCs) processing inputs from hundreds of projection neurons (PNs). Recent data challenge the notion of random PN-to-KC connectivity, revealing preferential connections between food-related PNs and specific KCs. Our study further uncovers a broader picture—an L-shaped hybrid network, supported by spatial patterning: Food-related PNs diverge across KC classes, whereas pheromone-sensitive PNs converge on γ KCs. α/β KCs specialize in food odors, whereas γ KCs integrate diverse inputs. Such spatial arrangement extends further to the antennal lobe (AL) and lateral horn (LH), shaping a systematic olfactory landscape. Moreover, our functional validations align with computational predictions of KC odor encoding based on the hybrid connectivity, correlating PN-KC activity with behavioral preferences. In addition, our simulations showcase the network's augmented sensitivity and precise discrimination abilities, underscoring the computational benefits of this hybrid architecture in olfactory processing.

**中譯**（本節為忠實翻譯，非自撰內容）：

在黑腹果蠅（*Drosophila melanogaster*）中，蕈狀體（MB）的嗅覺編碼涉及數千顆 Kenyon 細胞（KC）處理來自數百條投射神經元（PN）的輸入。近期資料挑戰了 PN 到 KC 隨機連結的觀點，揭示食物相關 PN 與特定 KC 之間存在偏好性連結。本研究進一步揭露更廣泛的全貌——一種由空間排列支撐的 L 形混合網路：食物相關 PN 發散投射至各類 KC，而費洛蒙敏感 PN 則匯聚至 γ KC。α/β KC 專精於食物氣味，而 γ KC 整合多樣輸入。這種空間安排進一步延伸至嗅葉（AL）與側角（LH），塑造出系統性的嗅覺地景。此外，我們的功能驗證與基於混合連結的 KC 氣味編碼計算預測相符，並將 PN-KC 活動與行為偏好連結起來。我們的模擬也展示該網路提升的靈敏度與精確辨別能力，凸顯這種混合架構在嗅覺處理上的計算優勢。

---

## 科普文

想像一座大型圖書館的收發室，要把來自 52 個不同部門的信件分發給 1,745 位整理員。過去十幾年，果蠅神經科學界一直在爭論這間收發室的運作方式：一派認為分信完全靠抽籤，每位整理員隨機拿取大約六封信，好讓不同氣味在腦中留下彼此不重疊的密碼；另一派則發現，凡是與「食物」有關的信件，似乎特別常被送到特定幾組整理員手上。到底收發室是隨機抽籤，還是暗藏分工？

這篇由台灣團隊完成的研究，把完整度更高的果蠅半腦電子顯微鏡接線圖（[[e-hemibrain]]）攤開來算了一次，給出一個把兩派收攏在一起的答案：**它不是純隨機，也不是單一規則，而是一張「L 形混合網路」**。如果把 52 個嗅覺通道（嗅小球）依照它們偏愛連到哪一類 Kenyon 細胞（KC）排成一列，會自然分成三群：第 1 群包含感知費洛蒙的通道，幾乎一面倒地集中送給 γ 型 KC；第 3 群有高達九成三與食物氣味有關，則像灑水一樣發散送給 γ、α′/β′、α/β 三類 KC。換個角度看接收端：α/β KC 像「食物專科醫生」，主要只收第 3 群的訊號；γ KC 則像「全科醫生」，食物與非食物的輸入全都收。**這套 L 形分工同時兼顧了兩件原本互相拉扯的任務：專科負責對食物氣味極度敏銳，全科負責在複雜氣味裡拉開高維度的分辨空間。**

這也順帶解開了為何以前的研究會各說各話。作者把這份完整的半腦接線圖刻意「砍成不完整」再重算：砍到只剩 200 顆細胞且連結不全（模擬 2013 年手工染色的規模）時，結構訊號就完全掉進雜訊裡，看起來和隨機抽籤無異；砍到另一份舊版全腦接線圖（[[e-fafb]]）較低的 γ 細胞分枝覆蓋率時，第 1 群的集中現象也跟著變弱。**換句話說，先前「看不出結構」的結論，很可能受限於樣本太小與追蹤不全，而不是結構本身不存在。**

那麼，這套偏好接線是細胞一對一精準辨認出來的，還是單純「住得近就容易牽手」？作者在三個尺度（神經突、鈕扣與爪、突觸）畫出空間密度圖，發現第 1 群投射神經元集中在蕈狀體萼的背前側，第 3 群集中在腹後側，而 α/β 與 α′/β′ KC 的樹突剛好也擠在腹後側——空間重疊度與連結權重差異的相關性高達 $r^2 = 0.96$。更有趣的是，同樣的兩群空間分隔不只出現在蕈狀體，往前看嗅葉、往旁看主管先天行為的側角，都維持著一致的排隊格局。**也就是說，蕈狀體的混合網路並非憑空長出，而是繼承了整條嗅覺通路從頭到尾的空間藍圖。**

為了確認這張接線圖不只是解剖上的巧合，作者拿公開的氣味反應資料庫（DoOR 2.0）套進接線圖，先預測不同 KC 亞群聞到幾種氣味時誰亮得比較強，再真的在活體果蠅腦裡用鈣造影量測。結果預測與實測在幾個關鍵酯類氣味上方向一致（整體差值回歸 $r^2 = 0.57$），而且在人工氣味模擬中，α/β KC 對食物型氣味的靈敏度最高，γ KC 則對第 1 群氣味最敏銳，且編碼維度約為另外兩類的兩倍至兩倍半。

但讀者最容易誤讀的，是標題裡「驅動嗅覺偏好」這幾個字。**本篇沒有做任何新的行為實驗，也沒有操弄接線去改變果蠅的趨避**；所謂與行為偏好的連結，是把前人 2012 年測得的 46 種氣味偏好排序，拿來和嗅小球反應做相關分析。其中「把 52 個嗅小球的相關係數當權重相加，得到 $r_s = 0.59$」那張圖，權重是直接從這同一批 46 種氣味算出來的，沒有留出測試集做交叉驗證，容易高估預測力。因此本篇真正站得最穩的，是「從嗅葉到蕈狀體再到側角的空間與混合接線架構」；至於這套架構在活體果蠅身上「驅動」多少先天偏好，仍停留在相關與模擬層次。

---

## 專業文

### 一、概述

- **主要問題：** 果蠅嗅覺投射神經元（[[e-projection-neuron]]，PN）在蕈狀體萼（calyx, CA）連接至 Kenyon 細胞（[[e-kenyon-cell]]，KC）究竟是隨機取樣還是具有結構性偏好？若存在結構，它在不同 KC 類別間如何組織、是否由空間分布支撐、是否延伸至嗅葉（AL）與側角（[[e-lateral-horn]]，LH），又對氣味編碼與行為偏好有何功能意義？
- **重要性：** PN→KC 連結的隨機與否，直接決定蕈狀體如何權衡「高維度氣味辨別（容量）」與「特定生態氣味的靈敏偵測／類化（靈敏度）」。本篇以更完整的突觸級連結體 [[e-hemibrain]] v1.2.1 重新檢驗，並同時回應兩份前作的取樣落差（[[s-caron-2013-random-convergence]] 與 Zheng et al. 2022）。
- **發表當時的領域現狀（2025 年）：** 隨機假說立基於單細胞功能反應跨個體不刻板（Murthy et al. 2008）與 200 顆 KC 的單細胞染料逆向追蹤（[[s-caron-2013-random-convergence]]）。相對地，結構假說則有解剖重疊（Lin et al. 2007；Jefferis et al. 2007）、無嗅覺受體突變株仍維持輸入比例（Hayashi et al. 2022），以及在 [[e-fafb]] 上發現食物相關 PN 聚類並偏好連向特定 KC（Zheng et al. 2022）。然而，除了食物相關 PN 之外是否還有更廣泛的組織原則、結構是否對應活體功能反應，以及為何不同研究結論分歧，尚未系統整合。

### 二、方法

```mermaid
flowchart TD
    A["連結體取樣<br/>hemibrain v1.2.1（右半腦）<br/>52 嗅小球、106 uPN、1,745 KC<br/>連結門檻 ≥ 3 突觸；排除 VP 球"] --> B["偏好分數 G_k 與分群<br/>1,000 次保留各嗅小球連結數洗牌<br/>依 G_γ 分 3 群（≥2／±2 內／≤−2）"]
    B --> C["全域／局部洗牌 PCA<br/>全域 0–100% 洗牌（1,000 次）<br/>DBSCAN 辨識鈕扣／爪（r=1.6 µm, 合併<2.8 µm）<br/>局部半徑 R 洗牌（1,000 次）"]
    B --> D["三腦區空間分布分析<br/>KDE ＋ Jensen-Shannon 散度<br/>S = 1 − JSD（AL／CA／LH）<br/>跨資料集複驗：FAFB"]
    A --> E["DoOR 2.0 反應模擬與行為相關<br/>52 OR × 693 氣味（減去礦物油基線）<br/>46 氣味行為偏好（Knaden 2012）<br/>Spearman 加權排序"]
    E --> F["活體共軛焦鈣造影驗證<br/>Zeiss LSM 780, 40× 水鏡, 2 fps<br/>OK107-Gal4（GCaMP7f）與 VT57244-Gal4<br/>8 種氣味（10⁻⁶；梯度 10⁻⁶–10⁻²）, n=10"]
    A --> G["人工氣味模擬（靈敏度與維度）<br/>ReLU 模型 s=0.3, θ=1, C_odor=7–11<br/>活化率 ~10%（C_odor=8）；1,000 氣味/型<br/>參與比率維度 dim = (Σλ)² / Σλ²"]
```

- **連結體取樣：** 取自 [[e-hemibrain]] v1.2.1（雌蠅右半腦），突觸數 $\ge 3$ 定義為一條 PN–KC 連結（以神經元層級計數，不採原始突觸數，以避開個體間突觸可塑性差異；但補充圖 S3 以突觸權重複驗）。排除溫濕覺 VP 型嗅小球與未收到任何所選單小球 PN 連結的 KC，最終納入 **52 型嗅覺嗅小球、106 條單小球 PN（uPN）、1,745 顆 KC**（分 γ、α′/β′、α/β 三大類，或細分為 γ-m、γ-super、γ-d、α′/β′-ap1、α′/β′-ap2、α′/β′-m、α/β-m、α/β-c、α/β-p、α/β-s 十個亞類）。多小球 PN（MGPN）分析則檢查 hemibrain 全部 164 顆 MGPN（僅 13 顆連到 KC）。跨資料集複驗使用 [[e-fafb]]。
- **偏好分數 $G_k$ 與全域洗牌：** 針對每個嗅小球 $g$ 與 KC 類別 $k \in \{\gamma, \alpha'/\beta', \alpha/\beta\}$，計算 $G_k = (P^{\text{observed}}_{gk} - P^{\text{random}}_{gk}) / \sigma^{\text{random}}_{gk}$，其中 $P^{\text{observed}}_{gk}$ 經正規化使 $\sum_g P^{\text{observed}}_{gk} = 1$。洗牌（1,000 次）**保留每個嗅小球（及每顆 KC）的總連結數**（與 [[s-caron-2013-random-convergence]] 的全洗牌規則相同）。$|G_k| \le 2$ 判為無顯著偏好；依 $G_\gamma$ 將 52 個嗅小球分為 Cluster 1（$G_\gamma \ge 2$）、Cluster 2（$2 > G_\gamma > -2$）、Cluster 3（$G_\gamma \le -2$）。
- **全域／局部輸入偏好（PCA）：** 對「嗅小球→KC」連結矩陣的 Pearson 相關矩陣做 PCA，觀察第一主成分（PC1）解釋變異。全域部分洗牌以 $x\%$（0–100%）隨機重排各類 KC 內部連結，原文式 (3) 寫為滿足 $\text{PC}^1_{x\%} - \text{PC}^1_{100\%} \ge (\sigma^1_{x\%} + \sigma^1_{100\%})/2$ 的最小 $x\%$（1,000 次；⚠️ 原文式 (3) 符號疑誤植，依正文「打亂至與 100% 全洗牌無法區分」的語意應為 $<$ 或取最大 $x\%$）。局部洗牌先用 DBSCAN（最小點數 3、半徑 1.6 µm，中心距離 < 2.8 µm 自動合併）辨識 PN 鈕扣與 KC 爪，只允許距離小於半徑 $R$ 的兩隻爪互換上游鈕扣（1,000 次）。
- **空間分布相似度：** 收集骨架點（neurite）、鈕扣／爪中心、與突觸座標，以 SciPy 核密度估計（KDE）求分布，並以 Jensen-Shannon 散度（JSD）定義相似度 $S = 1 - \text{JSD}$。對照組以類別洗牌（保留各類神經元／爪／突觸數，並將一對神經元間的所有突觸視為單一單位置換）計算差值與 z-score。
- **DoOR 2.0 與行為偏好分析：** 自 DoOR 2.0 取得 52 種嗅覺受體（OR）對 693 種氣味的反應，$A = (F_{\text{activated}} - F_{\text{resting}})/F_{\text{resting}}$（$F_{\text{resting}}$ 為礦物油基線；缺失值手動填為 0）。模擬 MB 葉反應時，將每個 KC 的連結爪數除以該 KC 總爪數正規化（原文式 (5) 印作 $R_{gk} = W_{gk} / \sum_k W_{gk}$；⚠️ 分母誤印為對 $k$ 加總，依內文對單一 KC 總爪數正規化之定義應為 $\sum_g W_{gk}$），再取同類 KC 平均。行為偏好排序取自 Knaden et al. 2012 的 46 種氣味（排除 DoOR 資料不足的 6 種）；以各群或各嗅小球與行為排序的 Spearman 相關係數 $r_s$ 作為權重，計算加權總活動 $A_{\text{total}} = \sum A_c r_s$。
- **活體鈣造影：** 品系使用 [[e-ok107-gal4]]（全蕈狀體）與 `VT57244-Gal4`（VDRC v200970，α′/β′ KC），搭配 [[e-gcamp]]（Fly strains 列 `UAS-GCaMP7f` BDSC 79031；In vivo 節另寫 α′/β′ 用 `UAS-GCaMP6`，未註品系編號）。飼養於 25°C 或 18°C、~70% 濕度、12h:12h 光暗週期（未寫日齡與性別）。開頭殼浸於 AHL 生理食鹽水（108 mM NaCl、5 mM KCl、2 mM CaCl₂、8.2 mM MgCl₂、4 mM NaHCO₃、1 mM NaH₂PO₄、5 mM trehalose、10 mM sucrose、5 mM Hepes，pH 7.5，265 mosmol/kg H₂O）。以 Zeiss LSM 780 配 40× C-Apochromat 水鏡、512×512 像素、2 frames/s 錄 60 幀（每試次 30 s，第 10–20 s 給氣味，試次間隔 1 min）。單濃度測驗為 $10^{-6}$（v/v，礦物油稀釋；cVA 為 $10^{-3}$），梯度為 $10^{-6}$–$10^{-2}$。兩葉比較採無母數 Wilcoxon 符號等級檢定（$n = 10$）。
- **人工氣味模擬（靈敏度與維度）：** 連結矩陣按欄位（單一 KC 總輸入突觸數）正規化；每次隨機挑 7 個嗅小球設活性 $C_{\text{odor}} \in [7, 11]$（其餘為 0），每類氣味生成 1,000 種不重複組合。KC 活性為 ReLU：$A_{\text{KC}} = \max(0, s_{\text{scaling}} A_{\text{PN}} W_{\text{PN}>\text{KC}} - \theta)$，設 $s_{\text{scaling}} = 0.3$、$\theta = 1$（在 $C_{\text{odor}} = 8$ 時 KC 活化率約 10%）。靈敏度（acuity）定義為活化比例對 $C_{\text{odor}}$ 線性回歸的斜率；編碼容量以二值化（$A_{\text{KC}} > 0 \to 1$）後的 PCA 特徵值參與比率 $\dim(A_{\text{KC}}) = (\sum \lambda)^2 / \sum \lambda^2$ 計算。

### 三、結果

#### 3.1 L 形混合網路、分群與跨資料集降採樣驗證

在 hemibrain 52 個嗅小球與三類 KC 之間，多數嗅小球表現出顯著偏好或迴避（$|G_k| > 2$）：γ 類有 36 個（~69%）、α′/β′ 類有 19 個（~36%）、α/β 類有 39 個（~75%）。52 個嗅小球中有 39 個同時對某類偏好且對另一類迴避，6 個對三類均無顯著偏好。$G_\gamma$ 與 $G_{\alpha/\beta}$ 呈強烈負相關（Pearson $r = -0.96, P < 0.001$）。

依 $G_\gamma$ 將 52 個嗅小球分為三群（依圖 1B 逐一清點驗證）：

| PN 群別 | 定義（$G_\gamma$） | 嗅小球數（共 52） | 功能特徵 | 投射模式（從 PN 看） |
|---|---|---:|---|---|
| **Cluster 1**（紅） | $G_\gamma \ge 2$ | **21** | 含雌蠅費洛蒙吸引球（DA1、VA1d，標 `*`）與多數非食物球（另有 6 個標 `#`） | 集中匯聚（convergent）至 γ KC |
| **Cluster 2**（黃） | $2 > G_\gamma > -2$ | **16** | 中間型（4 個標 `#`），部分亞類對特定球有偏好 | 較無對 γ 的偏好 |
| **Cluster 3**（藍） | $G_\gamma \le -2$ | **15** | **14/15（93.3%，正文報 93%）**標 `#` 為食物氣味相關（僅 DC1 未標） | 發散投射（divergent）至所有三類 KC |

> 依圖 1B 標籤逐一清點：Cluster 1 共 21 球（DC3#、VA5、DA2、D、DA1*、VL2a#、VA7l、VA7m、VA6#、VM5d#、VM4、VM5v#、VC3m#、VA1d*、VC1、DL4、DC2、DA4l、VL1、VC5、DL1）；Cluster 2 共 16 球（VA3、DA4m、VC4、VA1v、VL2p、DL5、DL2d#、VM1#、DC4、VC2、lvVM4、VM7v、DL3、VM7d#、DA3、DP1l#）；Cluster 3 共 15 球（V#、VM2#、DC1、VA4#、VM3#、DL2v#、DM6#、VC3l#、DM3#、VA2#、DM5#、DM4#、DP1m#、DM1#、DM2#）。合計 **21 ＋ 16 ＋ 15 ＝ 52**，14/15 ＝ 93.3% 與正文「93%」吻合。

從連結矩陣（圖 1A）看，Cluster 3 橫跨所有 KC 類別、Cluster 1 集中於 γ KC，形成「L 形混合架構」：從接收端看，γ KC 是「廣譜接收者（generalist）」，α/β KC 是「專科接收者（specialist）」。亞類分析（補充圖 S5，未取得）另指出 CO₂ 的 V 嗅小球偏好連到 α′/β′-ap1，而 α′/β′-m 主要收 Cluster 3 的食物訊號。多小球 PN（MGPN）在 hemibrain 共 164 顆，僅 13 顆連到 KC，可分三類分別偏好 γ、α′/β′、α/β，且上游輸入主要來自 Cluster 1 嗅小球（最多跨 23/52 球）。

在全域洗牌 PCA（圖 1D）中，將連結隨機打亂至與 100% 全洗牌無法區分所需的洗牌比例分別為：γ **45%**、α′/β′ **45%**、α/β **65%**。降採樣分析（補充圖 S10、S11，未取得）顯示，要檢出顯著的輸入偏好，單一類別至少需要 **100 顆** α′/β′ 或 γ KC、或 **80 顆** α/β KC；即使取全部 γ KC，若只保留 50% 連結，偏好也會消失。依 [[s-caron-2013-random-convergence]] 的 200 顆規模降採樣，結果與隨機無異。與 [[e-fafb]] 比較時，FAFB 的 Cluster 3 看似偏匯聚而非發散，作者歸因於 hemibrain 的 γ KC 爪數是 FAFB 的 **~1.94 倍**、抽樣的 α/β KC 數是 FAFB 的 **1.69 倍**；把 hemibrain 降採樣至 FAFB 規模後，Cluster 1 內部條件關聯隨之減弱（補充圖 S6–S8，未取得）。

![Figure 1：嗅覺 PN 與三類 KC 之間的偏好連結與 L 形混合網路](../../assets/cheng2025-fig1.jpg)

<small>圖片出處：Cheng, Charng, Chen et al. *Science Advances* 11(22): eadq9893 (2025)，Figure 1。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12124391/)。</small>

> **原圖說（Figure 1）：** Preferential connectivity between olfactory PNs and three classes of KCs. (A) The connectivity matrix of PN-to-KC synapses derived from the hemibrain dataset (32) exhibits an L-shaped configuration. PNs originating from individual glomeruli were categorized into three clusters based on their connection preferences in (B). The color coding indicates the number of uniglomerular PNs connected to a particular KC. Note the hybrid pattern in which the PN cluster 3 projects to all KC classes (divergent) whereas PN cluster 1 projects predominantly to γ KC (convergent) (figs. S6 and S7) (B) Connection preferences indicated by the $G_i$ score between a KC class ($i = \gamma, \alpha'/\beta'$, or $\alpha/\beta$) and PNs from a particular glomerulus (see Materials and Methods). The glomeruli are ordered by the $G_\gamma$ score. Dashed lines indicate the range of $G_\gamma$ scores of the shuffled results between −2 and 2. "#" indicates food-responsive glomeruli (22). "*" indicates pheromone-attractive glomeruli for a female fly (69). (C) Frequency distribution of PN numbers received by each individual neuron in three KC classes (see more details in fig. S2). (D) Analysis of global input preferences revealed by PCA on the PN-to-KC connection matrix after global shuffling of upstream PNs for individual KCs within the same class (refer to fig. S9 for detailed information). The color indicates the shuffled ratio of each KC class.

**圖說中譯：** 嗅覺 PN 與三類 KC 之間的偏好性連結。(A) 取自 hemibrain 資料集（32）的 PN 到 KC 突觸連結矩陣呈現 L 形構型。來自個別嗅小球的 PN 依 (B) 中的連結偏好分為三群。色階表示連至特定 KC 的單小球 PN 數量。注意其中混合樣式：PN 第 3 群投射至所有 KC 類別（發散），而 PN 第 1 群主要投射至 γ KC（匯聚）（圖 S6 與 S7）。(B) 特定嗅小球 PN 與某一 KC 類別（$i = \gamma, \alpha'/\beta'$ 或 $\alpha/\beta$）之間的連結偏好分數 $G_i$（見材料與方法）。嗅小球依 $G_\gamma$ 分數排序。虛線表示洗牌結果 $G_\gamma$ 介於 −2 與 2 之間的範圍。「#」標示食物反應嗅小球（22）。「*」標示對雌蠅具吸引力的費洛蒙嗅小球（69）。(C) 三類 KC 中個別神經元接收到的 PN 數量頻率分布（詳見圖 S2）。(D) 對同類 KC 內個別細胞的上游 PN 做全域洗牌後，以 PCA 分析 PN 到 KC 連結矩陣所顯示的全域輸入偏好（詳見圖 S9）。顏色表示各 KC 類別的洗牌比例。

**解讀：** 這張圖有三個正文未明說的細節值得注意。第一，圖 1B 把 **CO₂ 感測球 `V` 標上了 `#`（食物反應嗅小球）並歸進 Cluster 3**（$G_\gamma \le -2$、$G_{\alpha'/\beta'} \approx +5.5$、$G_{\alpha/\beta} \approx -0.5$），而正文 3.1 節才剛單獨把 `V` 說成傳遞 CO₂ 至 α′/β′-ap1；這提醒讀者「93% 食物相關」的分母是直接套用 Zheng 2022 的 `#` 標籤，包含了一些生態功能並非純食物的嗅小球。第二，圖 1C 的小提琴圖揭露了 L 形的真正幅度：在 PN Cluster 1 下，γ KC 的中位連結數約 3.5–4 條，而 α′/β′ 與 α/β 的中位數都貼近 1（大量細胞為 0）；但在 PN Cluster 3 下，三類 KC 的中位連結數都落在約 2–3 條（α/β 約 3 條），可見 Cluster 3 的「發散」與 Cluster 1 的「匯聚」在數值上並不對稱。第三，圖 1D 的縱軸拼錯為「Explained variace (%)」，且圖例只畫到 50% 與 100%，並未畫出正文引用的 α/β 65%（須看未取得的圖 S9）；另從 PC1 絕對值看，α′/β′ 的未洗牌 PC1 最高（約 5.5%），高於 α/β（約 4.4%）與 γ（約 3.9%），而 α/β 之所以需要較高洗牌比例（65%）才落回基準，是因為它的 100% 洗牌基線較低（約 2.5%，γ 約 3.0%、α′/β′ 約 3.3%）。

#### 3.2 三個嗅覺腦區的空間分隔與局部連結偏好

在萼部（CA）的空間密度圖（圖 2A、2B）中，Cluster 1 PN 的神經突（神經突背／腹比 D/V ratio 約 **17.4**，圖 2C）與突觸前集中於背前側，Cluster 2 神經突 D/V ratio 約 **4.3**，Cluster 3 則偏腹後側（神經突 D/V ratio 約 **1.1**）。對應地，α/β 與 α′/β′ KC 的樹突與突觸後集中在腹後側，γ KC 則分布較均勻。以 $S = 1 - \text{JSD}$ 量化突觸前／後空間分布相似度（圖 2D），γ 與 Cluster 1 顯著高於洗牌（約 0.67 對 ~0.59）、與 Cluster 3 低於洗牌（約 0.52 對 ~0.61）；α/β 恰好相反（與 Cluster 3 約 0.72 對 ~0.61，與 Cluster 1 約 0.49 對 ~0.59）。將 3 群 PN × 3 類 KC 共 9 組的「空間相似度差值」與「輸入權重比差值」做線性回歸，得 **$r^2 = 0.96, P < 0.001$**（圖 2E；以空間偏好對連結偏好 $G$ 回歸則為 $r^2 = 0.857, P < 0.001$，補充圖 S18），支持 Peter's rule（軸突與樹突空間重疊愈高，成突觸機率愈大），且在 [[e-fafb]] 上獲得複驗（補充圖 S16）。

局部洗牌（圖 2F）進一步顯示：當交換半徑 $R$ 在 40 µm 以內時，α′/β′ 的 PC1 下降 **30%**、α/β 下降 **50%**，而 γ 的 PC1 曲線幾乎不隨半徑變化，說明 α/β 與 α′/β′ 的食物訊號偏好高度仰賴局部空間鄰近性，γ 則較為分散。往上下游延伸（圖 2A、2G）：在嗅葉（AL）中，Cluster 3 占據中央嗅小球、Cluster 1 分布於外側；在側角（LH）中，Cluster 3 聚於中央、Cluster 1 呈雙側分布。各嗅小球的空間偏好分數在 CA 與 LH 間高度相關（**$r^2 = 0.61, P < 0.001$**），在 CA 與 AL 間亦顯著相關（**$r^2 = 0.45, P < 0.001$**）。

![Figure 2：PN 群組與 KC 類別之間的空間偏好連結與跨腦區延伸](../../assets/cheng2025-fig2.jpg)

<small>圖片出處：Cheng, Charng, Chen et al. *Science Advances* 11(22): eadq9893 (2025)，Figure 2。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12124391/)。</small>

> **原圖說（Figure 2）：** Preferential spatial connectivity between PN clusters and KC classes. (A and B) Spatial distribution of neurites and PN-to-KC synapses from each PN cluster (A) and KC class (B) shown by color code. AL, antennal lobe; LH, lateral horn; CA, calyx. (C) Quantitative spatial distribution of PN neurites. The dorsal/ventral (D/V) compartments are separated by the red dashed line in (A). (D) Distribution similarity between presynapse and postsynapse in PN-to-KC connections compared with shuffled data ($n = 30$, error bars: ± SD). (E) Correlation between the distribution similarity of PN-to-KC synapses and their input connection weight ratio (see Materials and Methods; fig. S2E) quantified by the difference between the real network and shuffled networks, as shown by the linear regression plot ($r^2 = 0.96, P < 0.001$). (F) Analysis of local input preferences quantified by PCA after local random shuffling of KC claw inputs. Colors indicate different shuffling radii (refer to fig. S20 for detailed information). (G) Correlation of spatial innervation preference between each glomerulus and each PN cluster by the comparison between the real network and shuffled networks (see Materials and Methods), as shown by the linear regression plot (for the comparison between CA and LH, $r^2 = 0.61, P < 0.001$; for the comparison between CA and AL, $r^2 = 0.45, P < 0.001$).

**解讀：** 圖 2E 的 $r^2 = 0.96$ 視覺上極為搶眼，但必須注意**全圖只有 9 個資料點**（3 群 PN × 3 類 KC），且這 9 點來自同一套分群後加總的群組均值，點數極少、彼此並不完全獨立（每類 KC 的三群權重比差值和為 0），因此不應把它當成單一嗅小球層級的 96% 解釋力；單一嗅小球層級的空間對連結解釋力在正文提及為補充圖 S18 的 $r^2 = 0.857$。其次，圖 2C 的 D/V 比值沒有誤差棒，因為 hemibrain 僅來自單一雌蠅，且圖 2A 的紅色分界虛線位置未在正文給出數學定義。最後，圖 2F 局部洗牌的 0 µm（未洗牌）PC1 在 α/β 與 α′/β′ 約為 7.5%–7.7%，與圖 1D 的 4.4%–5.5% 明顯不同——這是因為圖 2F 是在 DBSCAN 辨識出的「爪／鈕扣」矩陣上做 PCA，而圖 1D 是在神經元層級的「嗅小球→KC」矩陣上做 PCA，兩張圖縱軸同名但分母與矩陣定義不同，不可直接混比。

#### 3.3 功能關聯、活體鈣造影驗證與行為偏好相關

整合 DoOR 2.0 資料庫（693 種單分子氣味）後，Cluster 3 嗅小球對短鏈酯類（1–2 碳鏈）具高度共同敏感性，且群內氣味反應高度正相關（圖 3A、3B）；Cluster 1 與 2 的最佳配體則分散於醇、芳香族、酯與脂肪族。

將 DoOR 反應與 hemibrain 連結矩陣結合，作者預測不同 MB 葉區對氣味的反應差異，並以活體鈣造影驗證（$n = 10$，圖 3C）：
- **β 對 γ 葉（僅呈現 5 種氣味）：** EP（$*$）與 PA（$**$）實測 β 顯著高於 γ，與預測一致；ANS、BA、EtOH 不顯著（其中 BA 預測幾乎相等、實測略偏 β）。
- **β′-m 對 β′-ap（8 種氣味）：** EP（$**$）、IA（$*$）、OA（$**$）、PA（$**$）實測 β′-m 顯著高於 β′-ap，與預測同向；ANS、BA、EtOH、PYR 不顯著（其中 ANS 與 PYR 預測為 β′-m < β′-ap，實測均值反而 β′-m > β′-ap）。
- 將 13 組「實測差值」對「預測差值」做線性回歸（圖 3D），得 **$r^2 = 0.57, P < 0.01$**。濃度梯度測試（$10^{-6}$–$10^{-2}$，補充圖 S28）與 FAFB 預測（補充圖 S27）正文均稱方向一致。

行為偏好分析採用 Knaden et al. 2012 的 46 種氣味排序（圖 3E–3I）：
- 依前 1–5 名活化嗅小球的群數差（Cluster 1 減 Cluster 3，圖 3E），嫌惡氣味偏向活化 Cluster 1、吸引氣味偏向 Cluster 3，中性氣味則在兩群間較平衡且首名活化嗅小球較常為無偏好球（圖 3F）。
- 但以整群總活動對 46 種氣味偏好排序做 Spearman 相關（圖 3G），**只有 Cluster 1 呈明顯負相關（約 $r \approx -0.32$），Cluster 3（約 $+0.01$）與 Cluster 2（約 $+0.03$）幾乎為零**。
- 改以 46 種氣味算出各嗅小球（圖 3H，橫軸印出 47 球）的 $r_s$ 作為權重，將加權活動加總後再對同一批 46 種氣味的偏好排序求相關，得 **$r_s = 0.59, P < 0.001$**（圖 3I；按 3 群加權為 $r_s = 0.34, P < 0.05$，按 KC 亞類加權為 $r_s = 0.37, P < 0.01$，補充圖 S29）。

![Figure 3：PN–KC 功能連結、活體鈣造影驗證與行為偏好相關](../../assets/cheng2025-fig3.jpg)

<small>圖片出處：Cheng, Charng, Chen et al. *Science Advances* 11(22): eadq9893 (2025)，Figure 3。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12124391/)。</small>

> **原圖說（Figure 3）：** Preferential functional connectivity between PNs and KCs. (A) Most sensitive odorant per glomerulus, classified into three clusters (colors), based on output correlations [fig. S22, DoOR database (43)]. N.A., not applicable. (B) Correlation matrix of ORN odorant responses. Top rows show three preference clusters (Fig. 1C) and glomerular output clusters (A). (C) Experimental validation of predicted calcium responses ($\Delta F/F$) for eight odorants at MB lobes (top: raw data, gray). Predicted responses used the DoOR database (43) and hemibrain dataset (32) (Wilcoxon signed-rank test: $*P < 0.05$ and $**P < 0.01$; error bars: mean + SD, $n = 10$). n.s., not significant. (D) Correlation between simulated and experimental calcium responses. Regression plot shows response differences between $\beta$ versus $\gamma$ lobes (black) and $\beta'$-m versus $\beta'$-ap (orange) in (C) ($r^2 = 0.57, P < 0.01$). Markers represent different odor types. (E) Count difference of glomeruli between clusters 1 and 3 across top-activated rankings of odors with valences (45) (Kruskal-Wallis test with Bonferroni correction: $*P < 0.05$). (F) Normalized no preference glomeruli counts among top-activated rankings for neutral versus non-neutral (attractive + aversive) odors and random models ($n = 100$ for random models; for neutral and non-neutral odor lists, see Materials and Methods; Kruskal-Wallis test with Bonferroni correction: $\#P < 0.05$ for neutral odors compared with others; $***P < 0.001$ for random models compared with others). (G and H) Correlation of behavioral preferences with glomerular activation by cluster (G) and individual glomeruli (H) (Spearman's correlation). (I) Weighted summed glomerular activity ranks correlate with behavioral preferences (46 odors; Spearman's test, $r_s = 0.59, P < 0.001$).

**解讀：** 這張圖是全篇最需要仔細拆解的驗證核心，共有四個重大稽核點。第一，**圖 3I 的 $r_s = 0.59$ 屬於樣本內過擬合（in-sample overfitting）**：方法節（第 12 頁）顯示，作者拿 46 種氣味算出各嗅小球的 $r_s$，再直接拿這批 $r_s$ 當權重去加權同一批 46 種氣味的活動並重算相關；全篇 `grep` `cross-valid`／`leave-one`／`train` 均為零命中，沒有做任何交叉驗證或留出測試。拿 47–52 個參數去擬合 46 個樣本，本來就會大幅推高相關係數。第二，**圖 3G 直接弱化了正文「吸引氣味偏向 Cluster 3」的強敘述**：把整群活動拿去對 46 種氣味偏好算相關時，Cluster 3 的 $r_s$ 幾乎為 0（約 $+0.01$），真正拉出單調相關的只有 Cluster 1（約 $-0.32$）；圖 3H 也顯示 Cluster 3 裡有 6 個球（V、VA4、DM6、VM2、DC1、VA2）其實是負相關，而 Cluster 1 裡也有 7 個球（VA1d、DA2、VM4、D、VC5、VA6、VL1）是正相關。第三，**圖 3D 的回歸（$r^2 = 0.57$，共 13 點）高度依賴單一極端點**——右上角的 EP（$\beta'$-m − $\beta'$-ap，預測差約 24、實測差約 20.5）；其餘 12 點全擠在預測差約 −4 到 +13 之間，且在 ANS 與 PYR（橘點）上預測為負、實測為正。第四，**圖 3C 的「八種氣味」在 $\beta$ 對 $\gamma$ 其實只畫了五種**（缺 IA、OA、PYR），而方法節另外列出的第 9 種氣味 cVA 則完全沒出現在圖 3C。另圖 3B 圖說把三群偏好的出處誤寫成 `(Fig. 1C)`，實為 `Fig. 1B`。

#### 3.4 人工氣味模擬：靈敏度與編碼容量分工

在 ReLU 網路模擬中，針對只活化單一群 7 個嗅小球的人工氣味（Type 1–3，各 1,000 種），計算活化比例隨刺激強度 $C_{\text{odor}}$ 變化的斜率作為靈敏度（acuity，圖 4A）：
- **Type 1 氣味：** γ KC 靈敏度最高（中位數約 0.036），顯著高於 α′/β′（約 0.019）與 α/β（約 0.018）（Friedman 檢定配 Dunn 事後檢定，兩兩比較皆 $P < 0.001$）。
- **Type 2 氣味：** 三類接近（中位數約 0.016、0.019、0.020），但因每組 1,000 個模擬樣本，兩兩比較仍皆達 $P < 0.001$。
- **Type 3 氣味：** α/β KC 靈敏度最高（約 0.047），其次 α′/β′（約 0.035），γ 最低（約 0.022）（皆 $P < 0.001$）。

針對跨群隨機抽取嗅小球的混合人工氣味，計算二值化 KC 碼的 PCA 維度（參與比率，圖 4B）：**γ KC 的維度最高（約 106）**，顯著高於 α/β（約 54）與 α′/β′（約 40）（單因子 ANOVA 配 Tukey 事後檢定，皆 $P < 0.001$）。作者據此主張，L 形混合架構讓 α/β 專注提升食物氣味靈敏度，而 γ 保留對第 1 群的高靈敏度與最高的編碼容量。

![Figure 4：混合網路架構在靈敏度與編碼容量上的分工](../../assets/cheng2025-fig4.jpg)

<small>圖片出處：Cheng, Charng, Chen et al. *Science Advances* 11(22): eadq9893 (2025)，Figure 4。CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12124391/)。</small>

> **原圖說（Figure 4）：** Hybrid network architecture diversifies olfactory coding strategies. (A) Olfactory acuity among KC classes to artificially generated odors in three odor types by numerical simulation (see Materials and Methods; Friedman test with Dunn's post hoc test for pairwise group comparisons; for each comparison, the $P$ value was $< 0.001$). The inset illustrates the calculation of odor acuity, which is the change in KC activation ratio over different odor concentrations. a.u., arbitrary units. (B) The coding capacity among KC classes for artificially generated odors is defined by dimensionality (see Materials and Methods; one-way ANOVA with Tukey's post hoc test for pairwise group comparisons; for each comparison, the $P$ value was $< 0.001$). The inset shows a simplified depiction of coding capacity measured by dimensionality.

**解讀：** 圖 4B 的維度比較有一個正文未處理的規模效應：參與比率 $\dim = (\sum \lambda)^2 / \sum \lambda^2$ 的上限隨神經元數目 $N$ 增加。在 hemibrain 中，三類 KC 數量並不相等（α/β 最多、γ 次之、α′/β′ 最少）。這對兩個比較的影響方向相反：**γ 細胞數比 α/β 少，維度卻高出近一倍（約 106 對約 54）**，這一點反而強化了「γ 的混合接線結構本身提升了編碼容量」的結論；但 **α′/β′ 維度最低（約 40）則至少部分受到其細胞總數最少所限**，論文未做等細胞數降採樣對照。此外，圖 4A 與 4B 的所有比較都標 $P < 0.001$，這是因為模擬重複數 $n = 1,000$ 可以任意加大，在 Type 2 氣味中三個中位數肉眼幾乎重疊（0.016–0.020）仍達 $P < 0.001$，閱讀時應看效應量而非星號。最後，這套模擬完全沒有納入 [[e-apl-neuron]] 的回饋抑制（作者於討論節自陳），只靠固定閾值 $\theta = 1$ 調出約 10% 活化率。

### 四、討論

作者將本篇的 L 形混合網路定位為把過去三種看似矛盾的文獻（[[s-caron-2013-random-convergence]] 的隨機、Zheng 2022 的食物核心群、本篇的混合架構）統一在取樣完整度與空間排列之下的模型。這個整合論述在解剖與降採樣驗證層面證據強；在功能層面，作者指出即使單一 α/β-c KC 跨個體反應不刻板（Murthy 2008），族群層級的類別偏好仍可透過空間接線跨個體保持穩定，這點與 [[s-hige-2015-individualized-mbon-tuning]] 測到「α/β KC 族群反應跨蠅一致、個體化發生在下游 MBON」相容。

然而，討論節把 Cluster 1→γ 連結延伸到求偶行為、並將相關分析包裝成「連結體＋功能資料可預測行為氣味偏好」，證據強度明顯弱於解剖段——全篇既未量測任何果蠅行為，也未建立與下游 [[e-mbon]] 的接線或權重模型，因此「驅動嗅覺偏好」在目前僅屬間接相關。

### 五、問題與限制

**論文自陳的限制：**
1. 僅分析三大類 KC 與部分亞類，更細的 KC 家族與幼蟲（僅有 γ KC）未納入。
2. 未納入 [[e-apl-neuron]] 的 GABA 回饋抑制，APL 抑制是否均勻或具選擇性仍未知。
3. 人工氣味模擬著重低濃度、僅活化少數同群嗅小球的純氣味；高濃度與複雜氣味混合物的嗅葉跨球互動未模擬。
4. 同一個嗅小球派出的姊妹 PN 是否在萼部有次級空間分工尚未釐清。
5. ORN 反應套用至 PN 活性時假設一對一線性比例，忽略了嗅葉局部神經元的非線性轉換與跨球交互作用。

**本頁稽核出的問題與論文自身不一致：**
6. **圖 3I 的行為偏好預測未做交叉驗證（樣本內過擬合）：** 用 46 種氣味求得各嗅小球 Spearman $r_s$ 作為權重，再套回同一批 46 種氣味算加權排序相關（$r_s = 0.59$）；全篇 `grep` 確認無交叉驗證或留出集測試。
7. **Cluster 3 與行為偏好在整群層級幾乎零相關（圖 3G）：** 正文反覆強調吸引氣味偏向 Cluster 3，但圖 3G 顯示 Cluster 3 總活動的 $r_s \approx +0.01$，顯著相關只出現在 Cluster 1（約 $-0.32$）。
8. **活體鈣造影驗證的氣味覆蓋不對稱且回歸受單點主導：** 正文與圖 3C 標題稱驗證「八種氣味」，但 β 對 γ 只呈現 5 種（缺 IA、OA、PYR）；圖 3D 回歸（$r^2 = 0.57$）高度受 EP 的單一極端點拉動，且 ANS、PYR 在 β′ 亞群上預測與實測差值反號。
9. **方法節多處剪貼筆誤與資訊缺漏（單篇自身不一致）：**
   - (a) 第 13 頁寫「A **488-nm** light-emitting diode light source was placed beneath the chamber to provide **red-light** stimulations」——488 nm 為藍光（GCaMP 激發光），非紅光，且全篇無光遺傳實驗。
   - (b) 第 13 頁資料分析寫「within the 10 s following **light onset**」——應為氣味（odor）刺激起始。
   - (c) Fly strains 僅列 `UAS-GCaMP7f`（BDSC 79031），但 In vivo 造影節寫 α′/β′ KC 使用 `UAS-GCaMP6`，未交代品系與亞型（6f/6m/6s）。
   - (d) Chemicals 節列出 **9 種**氣味（含 cVA $10^{-3}$），但正文與圖 3C 均稱 8 種氣味，cVA 未出現於正文結果或主圖。
   - (e) 活體造影未交代果蠅日齡與性別。
   - (f) 圖 3B 圖說把三群偏好的出處誤寫為 `(Fig. 1C)`，實為 `Fig. 1B`；圖 1D 縱軸拼寫為 `Explained variace (%)`。
   - (g) 方法節式 (3) 寫為滿足 $\ge$ 的最小 $x\%$（依內文語意應為 $<$ 或最大 $x\%$）；式 (5) 分母誤印為 $\sum_k W_{gk}$（依內文應為對嗅小球加總 $\sum_g W_{gk}$）。
10. **維度比較未做細胞數正規化（圖 4B）：** α′/β′ 維度最低可能部分源自其 KC 總數最少，未做等 $N$ 降採樣對照。
11. **連結體全為單一雌蠅且缺雄蠅對照：** hemibrain 與 FAFB 皆為單一雌蠅腦（$n = 1 + 1$），缺乏雄蠅接線資料，卻於討論節推論費洛蒙與求偶行為迴路。
12. **圖 3C 的 13 組 Wilcoxon 檢定未做多重比較校正：** 圖 3E 與 3F 均明寫 Bonferroni 校正，但圖 3C 同時做 13 組配對檢定（5 組 β vs γ ＋ 8 組 β′-m vs β′-ap）卻未提任何多重比較校正（EP 的 β vs γ 與 IA 的 β′-m vs β′-ap 僅達 $*P < 0.05$）。
13. **DoOR 2.0 缺失值全填為 0：** 方法節將 DoOR 缺失值手動轉為 0，可能系統性壓低資料較不全嗅小球的模擬反應與行為相關權重。
14. **補充資料全部未取得（Figs. S1–S29、Tables S1–S10）：** 降採樣曲線（S10、S11）、FAFB 完整比較（S6–S8、S16）、濃度梯度（S28）與 KC 亞類行為相關（S29）均只能依正文轉述，本庫無法逐一核對原始數值。

### 六、未來

論文自陳的方向包括：把分析推進到更細的 KC 家族與姊妹 PN、釐清 APL 回饋抑制在混合網路中的角色、以及納入嗅葉跨球交互作用與高濃度混合氣味。

**本庫關注的後續：** 本篇直接補上了 [[syn-contradictions]] 1.28（[[s-caron-2013-random-convergence]] 對 [[s-chan-2026-biased-connectivity-categorization]]）最關鍵的技術檢驗——在保留每顆 PN 連結豐度的洗牌下，型別層級的食物／費洛蒙分工依然成立，且降採樣能重現 Caron 2013 的陰性結果。同時，它也與 [[s-lazar-2026-olfactory-intelligence]] 形成直接互補：後者建模時未交代 PN→KC 抽樣規則，若把本篇的 L 形混合接線換進 Lazar 2026 的排序碼模型，就能直接檢驗排序碼在真實混合接線下的穩定度。

**尚未被回答的問題：** (1) 若對圖 3I 的 46 種氣味做留一法交叉驗證，PN→KC 加權模型對未知氣味的行為偏好預測力還剩多少？(2) 本篇的 L 形混合架構在真實學習實驗中，是否造成食物氣味在 α/β 路徑上比非食物氣味更容易類化或更快形成長期記憶（接 [[syn-contradictions]] 3.71）？

---

## 相關

- [[t-stereotypy-to-individualization]] — 本篇提供「L 形混合網路」與降採樣解釋，把 Caron 2013、Li 2020、Chan 2026 放上同一把尺
- [[s-caron-2013-random-convergence]] — 本篇沿用其保留頻率的洗牌邏輯，並以 200 顆降採樣重現其隨機結果
- [[s-chan-2026-biased-connectivity-categorization]] — 同樣在 hemibrain 發現 α/β 偏向食物 PN、γ 相反，本篇進一步扣掉豐度並補出 Cluster 1→γ 匯聚
- [[s-li-2020-mb-connectome]] — 同樣用 hemibrain 發現 KC 類別對嗅小球的非隨機取樣
- [[s-hige-2015-individualized-mbon-tuning]] — α/β KC 族群反應跨蠅一致，與本篇活體鈣造影跨個體一致性相容
- [[s-lazar-2026-olfactory-intelligence]] — 同樣使用 DoOR 2.0 建構嗅覺編碼模型，未交代 PN→KC 接線規則
- [[e-hemibrain]] — 本篇主要連結體資料集（v1.2.1，106 uPN、1,745 KC）
- [[e-fafb]] — 跨個體複驗資料集，並揭示 γ 爪數與 α/β 細胞數覆蓋率差異
- [[e-kenyon-cell]] — 三大類（γ、α′/β′、α/β）與十個亞類的功能分工
- [[e-projection-neuron]] — 52 嗅小球、106 條 uPN 與 13 條連至 KC 的 MGPN
- [[e-lateral-horn]] — 展示與萼部一致的 Cluster 1／3 空間分隔（$r^2 = 0.61$）
- [[e-mushroom-body]] — 蕈狀體萼的背前／腹後空間結構
- [[e-apl-neuron]] — 本篇討論提及但模擬未納入的回饋抑制元件
- [[e-ok107-gal4]] — 活體鈣造影用來驅動全蕈狀體 KC 的品系
- [[e-gcamp]] — 活體造影感測器（GCaMP7f／GCaMP6）
- [[e-neuprint]] — 劃定 α′/β′-m 與 α′/β′-ap ROI 的解剖依據
- [[c-sparse-coding]] — 人工氣味模擬設定活化率約 10%
- [[c-valence-coding]] — Cluster 1 與 Cluster 3 與先天嫌惡／吸引氣味的對應
- [[c-connectome-model]] — 以 hemibrain 接線矩陣結合 DoOR 反應預測活體鈣訊號
- [[syn-contradictions]] — 直接回應矛盾 1.28（隨機 vs 偏置連結）與空缺 3.71
- [[numbers]] — 登記本篇的連結體規模、洗牌閾值、空間相關、造影驗證與模擬維度等數字
- 待開頁面：`e-door-database`、`e-vt57244-gal4`、`c-glomerulus`、`c-peters-rule`、`c-coding-dimensionality`

## 出處

Li-Shan Cheng, Ching-Che Charng, Ruei-Huang Chen, Kuan-Lin Feng, Ann-Shyn Chiang, Chung-Chuan Lo, and Ting-Kuo Lee (2025). Hybrid neural networks in the mushroom body drive olfactory preference in *Drosophila*. *Science Advances*, 11(22), eadq9893. https://doi.org/10.1126/sciadv.adq9893

本篇為 CC BY 4.0 開放取用，圖片取自原文（300 dpi 整頁渲染裁切），可依 CC BY 4.0 授權自由使用並標明出處。全文請至 <https://pmc.ncbi.nlm.nih.gov/articles/PMC12124391/> 免費閱讀。
