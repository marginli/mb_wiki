---
title: "A J-domain protein enhances memory by promoting physiological amyloid formation in Drosophila"
citation: "PNAS 123(5), e2516310123 (2026). doi: 10.1073/pnas.2516310123 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12867707/)"
created: 2027-01-01
updated: 2027-01-01
tags: [source, active, mb-memory-dynamics]
confidence: high
---

<!-- 本機 PDF：papers/2026-A%20J-domain%20protein%20enhances%20memory%20by%20promoting%20physiological%20amyloid%20formation%20in%20Drosophila.pdf -->

# A J-domain protein enhances memory by promoting physiological amyloid formation in *Drosophila*

**一種 J 結構域伴護蛋白透過促進生理性類澱粉形成來增強果蠅記憶**

| 欄位 | 內容 |
|---|---|
| **出處** | PNAS 123(5), e2516310123 (2026). doi: 10.1073/pnas.2516310123 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12867707/) |
| **日期** | 線上發表 2026-01-30；刊期 2026 Vol. 123 No. 5（投稿 2025-06-22・接受 2025-12-08） |
| **通訊作者** | Ruben Hervas（ruhm@hku.hk）、Kausik Si（ksi@stowers.org） |
| **作者** | 8 人：Kyle Patton、Yangyang Yi、Raj Burt、Kevin Kan-Shing Ng、Mayur Mukhi、Peerzada Shariq Shaheen Khaki、Ruben Hervas、Kausik Si |
| **機構** | Stowers Institute for Medical Research（Kansas City, MO）；School of Biomedical Sciences 與 School of Biomedical Engineering, The University of Hong Kong；Department of Molecular and Integrative Physiology, University of Kansas Medical Center |
| **資料庫** | Cryo-EM 密度圖 [EMD-39095](https://www.ebi.ac.uk/emdb/EMD-39095)；原子模型 [PDB: 8YAC](https://www.rcsb.org/structure/8YAC) |
| **補充資料** | SI Appendix（Fig. S1–S15、Table S1–S2、Dataset S1，置於 PNAS 線上補充連結；本機 PDF 11 頁未含補充資料） |
| **編輯／審查** | PNAS Direct Submission；編輯：Nancy Bonini（University of Pennsylvania）；利益衝突聲明：作者聲明無競爭利益 |

> **授權說明：** 本篇以 **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0（CC BY-NC-ND 4.0）** 開放取用散布（© 2026 the Author(s), Published by PNAS）。依本庫對 ND（禁止改作）授權之規範，本頁七張主圖均**整頁原樣重製**，不裁分格、不改色、不加標註；正文討論特定分格時以圖號指名。本庫不散布全文 PDF，請由「出處」連結至 PMC 免費閱讀。

---

## 為什麼重要

過去十餘年來，Kausik Si 團隊建立了一套顛覆傳統的長期記憶分子模型：RNA 結合蛋白 Orb2 在果蠅大腦中會從抑制轉譯的單體轉變為促進轉譯的「生理性類澱粉（physiological amyloid）」纖維，作為維持數天記憶的生化印記（Majumdar et al. 2012；Khan et al. 2015；Hervas et al. 2020）。然而，這套模型長期缺了一塊關鍵拼圖——**大腦究竟靠什麼分子開關，只在特定學習經驗與營養條件滿足時才把 Orb2 寡聚體推成類澱粉纖維？** 本篇透過系統篩選果蠅 32 種 J-domain 伴護蛋白（JDP），點名先前未表徵的第三型 JDP `CG10375`（命名為 **Funes**），把傳統被視為「拆散蛋白聚集體」的伴護蛋白重新定位為「受經驗調控的生理性類澱粉組裝推手」。

在本庫的脈絡中，本篇直接橋接了兩條長期各自演進的知識線：一端是糖獎賞記憶的甜味與熱量分流（[[s-huetteroth-2015-sweet-nutrient-pam]]、[[s-yamagata-2015-distinct-reward-dans]]、[[e-arabinose]]），本篇證明在 [[e-mb247-gal4]]、γ 葉（蕈狀體軸突分支之一）或長期記憶 PAM 多巴胺神經元過度表現 Funes 可在無熱量甜糖 D-阿拉伯糖或低濃度蔗糖／氣味下提升 24 小時記憶，並順帶補上庫內 [[e-arabinose]] 長期欠缺的「阿拉伯糖訓練、測 24 小時」實測數據；另一端則是局部 mRNA 轉譯支撐長期記憶的分子機制（[[s-pai-2013-orb-mb-v3-ltm]]、[[s-wu-2017-sequential-mbon-protein-synthesis]]、[[s-de-queiroz-2025-axonal-rna-ltm]]）。同時，本篇以 3.30 Å 冷凍電鏡（cryo-EM）直接驗證 Funes 體外誘發的 Orb2 纖維與腦內源 Orb2 類澱粉結構幾乎完全重合（全原子均方根偏差 RMSD 僅 1.24 Å，數值越小代表結構越接近），證據鏈橫跨行為、蛋白體、生化與結構生物學。

不過，本庫逐圖稽核也揭露數個必須在引用前標記的實證缺口：主文所有行為圖均未報告精確樣本數 *n*（且除 Fig. 1C 外，全篇三組以上比較幾乎清一色使用未校正多重比較的雙尾 *t* 檢定）；Fig. 1D 顯示過度表現 Funes 在 2.5 與 5 小時就增強記憶，但 Fig. 6D 獨立重建的完整 Funes 品系在 3 小時卻無顯著差異（`ns`）；活體蛋白聚集電泳（SDD-AGE）在 Fig. 4E 缺少 `Gal4 > GFP` 對照（Fig. 6E 雖有該對照但兩圖皆未定量），且全篇未使用 [[e-gal80ts]] 排除發育期效應。

---

## 論文摘要（原文與中譯）

Memory requires experience-dependent alterations in the synaptic proteome. Chaperones interface between the environment and the proteome. Manipulating J-domain protein (JDP) chaperones, the most diverse family of chaperones, in a *Drosophila* neuronal circuit that encodes associative long-term memories, we identified yet uncharacterized JDPs that transduce sensory cues. One of these JDPs, CG10375, which we named Funes, enhances memory when overexpressed and impairs memory when functionally impaired. Funes overexpression enhances memory formation even when sensory stimuli are suboptimal. At the circuit level, Funes acts on neurons where conditioned and unconditioned stimuli converge to form associative memories. From a proteomic-based screen, we found that overexpression of Funes changes the solubility of a small subset of proteins, one of which is the mRNA-binding protein Orb2. Combining in vitro and in vivo biophysical, biochemical, and cryo-EM structural analyses, we found that Funes associates with oligomeric Orb2 and promotes the formation of translationally active amyloids. Perturbation of the conserved J domain eliminates the ability of Funes to facilitate amyloid assembly and promote memory. We posit that the brain harbors chaperones that influence memory by regulating physiological amyloid formation.

**中譯**（本節為忠實翻譯，非自撰內容）：

記憶需要依賴經驗的突觸蛋白質體變化，而分子伴護蛋白正是環境與蛋白質體之間的介面。我們在編碼聯結式長期記憶的果蠅神經迴路中操弄種類最多樣的伴護蛋白家族——J 結構域蛋白（JDP），藉此鑑定出尚未表徵、能轉導感官線索的 JDP。其中一種名為 CG10375（我們命名為 Funes）的 JDP 在過度表現時會增強記憶，而在功能受損時則會損害記憶。即使在感官刺激次佳的條件下，過度表現 Funes 仍能增強記憶形成。在迴路層級，Funes 作用於條件刺激與非條件刺激匯聚以形成聯結式記憶的神經元。透過蛋白體篩選，我們發現過度表現 Funes 會改變一小群蛋白質的溶解度，其中包括 mRNA 結合蛋白 Orb2。結合體外與體內的生物物理、生化及冷凍電子顯微鏡（cryo-EM）結構分析，我們發現 Funes 會與寡聚體狀態的 Orb2 結合，並促進具轉譯活性之類澱粉的形成。破壞保守的 J 結構域會消除 Funes 促進類澱粉組裝與增強記憶的能力。我們主張大腦中存在能透過調控生理性類澱粉形成來影響記憶的分子伴護蛋白。

---

## 科普文

想像你正在經營一間專門製作精密瓷器的工坊。平常工坊裡有一批「品管師」，他們的工作是盯著剛出爐的陶土，只要看到哪幾塊泥巴不慎黏成一團，就立刻把它們拆開重塑——在細胞裡，這群品管師就是「分子伴護蛋白（molecular chaperone）」，過去生物學家多半以為它們在大腦裡只負責防止蛋白質亂結塊、避免阿茲海默症這類類澱粉（amyloid）沉積病變。但如果有一天，工坊接到一張特殊訂單，必須只在「特定時刻」把一批半成品陶塊精準燒結成堅固的長條瓷磚，好把今天的記憶刻在牆上保存好幾天，這時就得靠一位完全不同風格的師傅：**不是拆散結塊，而是看準時機把小團塊推成規則長磚的「組裝師」**。

果蠅大腦裡的記憶蛋白 **Orb2** 正是那批特殊的陶土。單一分子（單體）的 Orb2 會壓抑目標訊息 RNA（mRNA）合成蛋白質；只有當幾個分子先聚成小團塊（寡聚體），再進一步堆疊成高度規則的無毒類澱粉纖維時，Orb2 的功能才會反轉成「開啟蛋白質合成」，把幾小時內就會消退的短期印象鎖成持續一天以上的長期記憶。這帶來一個顯而易見的難題：**如果 Orb2 自己亂結成纖維，大腦就會把無關緊要的小事都刻成長期記憶；如果結得太慢，重要經驗又留不住。大腦怎麼把外在經驗轉譯成精準的類澱粉組裝？**

研究團隊決定從種類最多樣的伴護蛋白家族——J 結構域蛋白（J-domain protein, JDP；依結構分為三型，前兩型主要協助一般蛋白質摺疊，第三型數量最多且功能大多未知）下手。果蠅共有 46 種 JDP，其中 34 種會在成蟲頭部表現。作者利用指定在學習中樞「蕈狀體（mushroom body）」開啟基因的遺傳開關 `MB247-Gal4`，在負責編碼氣味記憶的肯揚細胞中逐一過度表現 32 種 JDP，測試飢餓果蠅在「氣味配對蔗糖」訓練 24 小時後的長期記憶。結果篩出 4 種顯著改變記憶的成員，全屬於功能未知的第三型 JDP：其中兩種會削弱長期記憶，另兩種會增強記憶。作者鎖定其中最強、且敲低或基因突變後會反過來損害記憶的那一位——基因代號 `CG10375`，並以阿根廷作家波赫士筆下過目不忘的角色，將它命名為 **Funes**。**找到一個「加量讓記憶變好、減量讓記憶變差」的伴護蛋白，證明 Funes 不是無關痛癢的旁觀者，而是長期記憶調控鏈上的雙向開關。**

接著作者拆解 Funes 到底替大腦傳遞了哪一種訊息。把 Funes 過度表現的果蠅拿去聞氣味或嚐糖水，牠們的先天好惡沒有變，代表 Funes 不是靠讓果蠅「覺得糖更甜」作弊。如果只讓果蠅飢餓 2.5 小時（太飽），或餵「有熱量但不甜」的 D-山梨醇，過度表現 Funes 也無法憑空變出記憶；但一旦改用「有甜味但沒熱量」的 D-阿拉伯糖，或者把蔗糖降為原本的四分之一（25 mM）、把氣味稀釋為十分之一，過度表現 Funes 的果蠅竟能形成比對照組強得多的 24 小時長期記憶。把 Funes 放到不同腦區測試後，作者發現在受測的幾個迴路節點中，它於蕈狀體的 γ 葉（負責特定記憶區段的軸突分支）肯揚細胞與傳遞長期獎賞訊號的多巴胺神經元有效，而在下游輸出神經元無效。**換句話說，Funes 站在氣味與獎賞匯聚的關鍵路口，能在營養或刺激偏弱時，代為按下啟動長期記憶的按鈕。**

Funes 在細胞裡抓著誰工作？作者用一種溫和清潔劑 sarkosyl 把果蠅頭部分離出「不易溶解的穩定聚集蛋白」，以質譜一比對，在數千種蛋白裡只有少數幾十種溶解度大變，名列前茅的正是 **Orb2**（另一個溶解度大幅上升的蛋白是與蛋白質合成起始有關的 MRI1）。研究團隊耗費大約一百萬顆果蠅頭純化出天然 Orb2，在試管裡與人工合成的 Funes 混合後發現：Funes 幾乎不理會單一分子的 Orb2，而是主要抓住「寡聚體」小團塊（也偶爾附著在纖維上）；共育 30 小時後，原本鬆散的小團塊長出整齊的類澱粉長纖維。更驚人的是兩項驗證：第一，把這些試管長出來的纖維放進在試管中模擬細胞合成蛋白質的轉譯系統，它確實能把目標 mRNA 的蛋白質產量拉高，表現逼近直接從果蠅腦抽出的天然 Orb2 纖維；第二，用冷凍電子顯微鏡（cryo-EM）拍出 3.30 埃解析度的原子結構（1 埃約為單一氫原子的寬度），發現它同樣由三條細絲纏成三重對稱螺旋，與大腦天然 Orb2 類澱粉的結構誤差僅 1.24 埃——幾乎一模一樣。**Funes 的分子分工相當俐落：尾巴（C 端）負責抓住 Orb2 小團塊，頭部的 J 結構域（特別是簡稱 HPD 的三個保守胺基酸）則是推動纖維化的引擎。只要刪掉這三個胺基酸，Funes 雖仍抓著 Orb2，卻既造不出纖維、也無法啟動轉譯，放回果蠅腦裡甚至會反過來卡住正常運作，專一破壞 24 小時長期記憶。**

不過，讀這篇研究最容易誤讀的一點是：**別以為 Funes 只靠 Orb2 單獨運作，也別把所有結果都視為已經封箱定案。** 實驗中，Funes 過度表現有時在訓練後 2.5 小時就已提升記憶（那是 Orb2 尚未接手的早期時段），但另一組獨立重建的 Funes 品系在 3 小時卻沒有出現增強；全篇行為圖也都沒寫出精確的樣本批數，且多組比較大多採用未校正多重比較的 *t* 檢定。因此，本篇最穩固的貢獻在於揭示「分子伴護蛋白也能主動催生無毒的生理性類澱粉來協助記憶」，至於 Funes 怎麼感應體內營養、是否需要伴護蛋白常見的經典搭檔 Hsp70 幫忙，以及另一個溶解度大變的蛋白 MRI1 扮演什麼角色，仍留待後續研究補齊。

---

## 專業文

### 一、概述

- **主要問題**：分子伴護蛋白（特別是種類最龐大、功能最分歧的 J-domain 蛋白〔JDP / DNAJ〕家族）在大腦中除了抑制毒性聚集外，是否能主動把外在感官與營養經驗轉導為生理性類澱粉（Orb2）的受控組裝，進而調控聯結式長期記憶？
- **重要性**：既有長期記憶模型指出，mRNA 結合蛋白 Orb2 從單體轉變為類澱粉纖維可將其功能由轉譯抑制翻轉為轉譯活化（Khan et al. 2015；Hervas et al. 2020），但大腦如何避免類澱粉無序自發聚集、僅在特定學習條件下觸發「寡聚體 → 類澱粉」轉化，一直是未解環節。本篇以第三型 JDP `CG10375`（Funes）提供第一個由伴護蛋白專一推動神經生理性類澱粉組裝的行為－生化－冷凍電鏡完整證據鏈。
- **發表當時的領域現狀（2025–2026）**：在果蠅中，已知 46 種 JDP（對應人類 49 種）依結構域分為 Type I、II、III（Kampinga et al. 2019）；酵母研究早已顯示 JDP（如 Swa2、Sis1）可促進功能性普利昂聚集，而在果蠅記憶線上，Kausik Si 團隊先前已逐步拼出 Orb2 上游的多層調控：飢餓＋氣味＋甜味透過 Pasilla（Nova）移除 *Orb2* 內含子產生可轉譯 mRNA（Gill et al. 2017），LimKinase 調控 Tob 穩定 Orb2 單體半衰期（White-Grindley et al. 2014），另一第三型 JDP Mrj（DNAJB6 同源物）則被推測作用於單體至寡聚體階段（Desai et al. 2024），而酵母 JDP JJJ2 亦曾被證明可促進 Orb2 聚集與果蠅記憶（Li et al. 2016）。然而，果蠅內源負責「寡聚體 → 成熟類澱粉」關鍵轉換的分子開關始終缺席。

### 二、方法

```mermaid
flowchart TD
    A["1. 行為篩選與感官/迴路拆解<br/>飢餓 22–28 h 1–5 d 蠅；MB247-Gal4 過表現 32 JDP<br/>100 mM 蔗糖 + MCH/OCT 2 min 訓練 → 測 24 h 記憶"] --> B["2. 功能缺失與刺激條件變化<br/>MB247>Funes dsRNA、CRISPR FunesΔN12<br/>2.5 h 飢餓、D-山梨醇/D-阿拉伯糖/D-木糖、25/10 mM 蔗糖、10% 氣味"]
    B --> C["3. 蛋白體與體外結合<br/>600 mg 蠅頭 2% sarkosyl 37°C 60 min 差速離心 → LC-MS/MS<br/>~100 萬顆蠅頭純化內源 Orb2 → SEC + 6/10 nm 免疫金 EM"]
    C --> D["4. 類澱粉轉化、體外轉譯與 Cryo-EM<br/>0–2 h 胚胎 Orb2 單體 vs 頭寡聚體 + JDP 共育 30 h<br/>ThT 485 nm / OC 點墨 / 負染 EM / Δorb2 胚胎雙冷光 / 3.30 Å Cryo-EM"]
    D --> E["5. 結構域突變與體內因果驗證<br/>FunesΔN12、FunesΔHPD、FunesΔC、FunesB(ΔN94)<br/>MB247>UAS-FunesΔHPD 測 3 h/24 h 記憶 + SDD-AGE + LC-MS/MS (n=2)"]
```

- **食慾聯結記憶範式（Methods p. 10）**：1 至 5 天大成蟲於鋪水漬 Kimwipes 的聚苯乙烯管內飢餓 22 至 28 小時；依序先暴露於純水濾紙＋氣味 A 2 分鐘，休息 30 秒，再暴露於含指定糖類與濃度之濾紙＋氣味 B 2 分鐘，測試對糖配對氣味之偏好（Memory index）。⚠️ 正文第 3 頁寫氣味為 3-octanol（OCT）與 4-methylcyclohexanol（MCH），但 Methods 第 10 頁卻誤寫為 `3-methylcyclohexanol (MCH; 48 μL in 50 mL mineral oil)` 與 `2-octanol (OCT; 43 μL in 50 mL mineral oil)`。
- **遺傳品系與對照**：主篩選以 [[e-mb247-gal4]]（α/β＋γ 葉）驅動 32 種 `UAS-JDP`，以 `MB247-Gal4:UAS-GFP` 為過表現對照；敲降以 `UAS-Funes dsRNA`（另於 SI Fig. S3A 用 `mCherry dsRNA` 為對照）；CRISPR/Cas9 建立 `FLAG-FunesΔN40`（純合致死）與 `FLAG-FunesΔN12`（對照 `FLAG-Funes +/+`）。迴路定位（SI Fig. S4）使用 [[e-201y-gal4]]（α/β/γ）、`R11D-Gal4`（γ）、`17D-Gal4`（α/β）、[[e-r48b04-gal4]]（STM-PAM）、[[e-r15a04-gal4]]（LTM-PAM）、`0804-Gal4`（PAM，共享 β2/γ5n）及多種 MBON 品系。全篇未見 [[e-gal80ts]] 溫控限制。
- **Sarkosyl 不溶分層與質譜（Methods p. 10）**：每組約 2 mL（約 600 mg）3 至 7 天果蠅頭以 15 倍體積萃取液（10 mM Tris-HCl pH 7.5、10% 蔗糖、0.8 M NaCl、1 mM EGTA）均質，加 2% sarkosyl 於 37 °C 溫和震盪 60 min；依序 10,000×g 10 min、上清 100,000×g 60 min 取上清為可溶分層，沉澱重懸後 3,000×g 5 min、稀釋至 0.2% sarkosyl 再 100,000×g 30 min，最終沉澱重懸於 20 mM Tris-HCl pH 7.4 / 50 mM NaCl 過夜後 3,000×g 2 min 取上清進行 label-free LC-MS/MS。
- **內源 Orb2 純化、體外組裝、轉譯與 Cryo-EM**：約 100 萬顆成蟲頭部經 Ni²⁺ 親和（NA）、陽離子交換（CX）、陰離子交換（AX）、硫酸銨沉澱（AS）、疏水層析（HP）與二次 NA 純化（依 Hervas et al. 2020）；0–2 h 胚胎純化單體 Orb2。SEC 結合於 4 °C 共育 30 min；類澱粉轉化為 30 h 共育，以 ThT（485 nm）、OC 抗體點墨與負染 EM 檢測。體外轉譯使用 *orb2* 缺失胚胎萃取液（60 min RT），以帶有 *Tequila* 5′/3′UTR 的螢火蟲冷光（FF）比對 SV40 海腎冷光（RL）正規化（依 Khan et al. 2015）。Cryo-EM 代表性顯微照（Fig. 5C）分別於散焦 −1.4 µm 與 −1.6 µm 取像，3D 重建整體解析度達 3.30 Å（EMD-39095, PDB: 8YAC；完整數據收集參數載於 SI Table S2，本庫未取得）。
- **統計分析**：僅 Fig. 1C 採用單因子 ANOVA 搭 Dunnett 多重比較檢定；Fig. 1D–F、Fig. 2A–D、Fig. 4A、Fig. 5B、Fig. 6C–D 皆標註 `Two-tailed Student's t test`（均未見多重比較校正），資料以 mean ± SEM 呈現。

### 三、結果

#### 3.1 篩選 32 種 JDP 找出雙向調控記憶的第三型 JDP Funes

果蠅 46 種 JDP 中 34 種在 3–7 天頭部表現，本篇以 [[e-mb247-gal4]] 過度表現其中 32 種測 24 h 糖獎賞記憶（Fig. 1C）：僅 4 種與 GFP 對照顯著差異（皆屬 Type III），CG17187 與 CG32640 降低記憶（`P < 0.01`），CG43322（`P < 0.01`）與 Funes（`CG10375`，`P < 0.001`）增強記憶。時程實驗（Fig. 1D）顯示 CG17187 與 CG32640 在 2.5、5、10 h 與 GFP 無異，僅於 24 h 顯著下降；Funes 與 CG43322 在 2.5、5、24 h 均顯著高於 GFP（未測 10 h）。功能缺失驗證顯示，`MB247 > Funes dsRNA` 降低 24 h 記憶（Fig. 1E），而 `CG43322` dsRNA 與 CRISPR 剔除株 `CG43322Δ/Δ` 均不影響記憶（SI Fig. S3A–B）；`FunesΔN40` 純合致死，存活且蛋白總量不變的 `FunesΔN12/FunesΔN12` 在 2.5 h（`*`）、5 h（`*`）與 24 h（`**`）顯著受損，3.5 h 為 `ns`（Fig. 1F）。

![Figure 1：JDP 家族分類與食慾長期記憶篩選、時程及功能缺失驗證（整頁原樣重製）](../../assets/patton2026-fig1.jpg)

<small>圖片出處：Patton et al. *PNAS* 123(5): e2516310123 (2026)，Figure 1（p. 2 整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 the Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12867707/)。</small>

> **原圖說（Figure 1）：** Screen for JDPs that promote or impair long-term associative appetitive memory. (A) The number of JDPs and other heat shock protein families in *Drosophila melanogaster* and humans (Top) and schematic representation of JDPs’ domain organization and classification (Bottom) (6). J: conserved J domain; (G/F) glycine and phenylalanine-rich domain; (Znf) zinc finger motif; (CTD) client binding domain. (B) The UPGMA similarity cluster analysis of *Drosophila melanogaster* JDPs. (C) Effect of JDP overexpression on long-term memory. One-way ANOVA with Dunnett’s multiple comparisons test was used, with GFP as control; **P < 0.01, ***P < 0.001, and ns for not significant. (D) Time course of memory at indicated timepoints posttraining. The 24-h memory for overexpressing flies is from Fig. 1C. (E) Effect of Funes knockdown in long-term memory. Gal4 alone and RNAi alone are used as genetic background control. (F) Effect of Funes mutation on memory. Memory of FLAG-FunesΔN12 (FunesΔN12/FunesΔN12) compared to FLAG-Funes (+/+) control. D–F; Two-tailed Student’s t test: *P < 0.05, **P < 0.01, ***P < 0.001, ****P < 0.0001, and ns for not significant. Data are presented as mean ± SEM.

**圖說中譯：** 促進或損害聯結式食慾長期記憶之 JDP 篩選。(A) 黑腹果蠅與人類之 JDP 及其他熱休克蛋白家族數量（上），以及 JDP 結構域組成與分類示意圖（下）(6)。J：保守 J 結構域；G/F：富含甘胺酸與苯丙胺酸結構域；Znf：鋅指基序；CTD：受質結合域。(B) 果蠅 JDP 之 UPGMA 相似性聚類分析。(C) JDP 過度表現對長期記憶之影響。以單因子變異數分析搭 Dunnett 多重比較檢定，以 GFP 為對照；**P < 0.01，***P < 0.001，ns 不顯著。(D) 訓練後各指定時間點之記憶時程。過度表現組之 24 小時記憶取自圖 1C。(E) Funes 敲降對長期記憶之影響。以單獨 Gal4 與單獨 RNAi 為遺傳背景對照。(F) Funes 突變對記憶之影響。比較 FLAG-FunesΔN12（FunesΔN12/FunesΔN12）與 FLAG-Funes（+/+）對照組之記憶。D–F 採雙尾 Student *t* 檢定：*P < 0.05，**P < 0.01，***P < 0.001，****P < 0.0001，ns 不顯著。資料以均值 ± SEM 表示。

**解讀：** Fig. 1 藏有四處必須注意的稽核點：(1) **1A 上圖與下表左右顛倒且缺欄標**：上圖果蠅（46）在左、人類（49）在右，但下表左欄加總為 `4+14+31 = 49`（人類）、右欄 `3+4+39 = 46`（果蠅），與上圖順序相反。(2) **1C 與 1D 同一批 24 h 數據顯著等級變動**：1D 圖說明寫 24 h 數據直接來自 1C，但因檢定方法由 1C 的 ANOVA+Dunnett 換成 1D 未校正的雙尾 *t* 檢定，`CG32640` 由 `**` 變 `*`、`CG43322` 由 `**` 變 `***`（正文第 3 頁仍沿用 `P < 0.01`）。(3) **1D 缺少 10 h 數據點**：Funes 與 CG43322 僅測 2.5、5、24 h，10 h 只有 GFP、CG32640 與 CG17187 三組；且 Funes 在 2.5 h（約 0.45 vs GFP 約 0.20）就顯著提升，這與後續 Fig. 6D 獨立重建 Funes 品系在 3 h 無顯著差異（`ns`）形成直接張力。(4) **1E 統計比較對象不明**：實驗組上方僅有單一 `*`、無比較括號，無法從圖面判斷對兩組親本對照（`MB247/+` 約 0.46、`UAS-Funes dsRNA/+` 約 0.40）是否皆達顯著；且 1C、1D、1F 均未繪散點亦未報 *n*。

#### 3.2 Funes 可部分補償營養與弱刺激訊號，作用於 γ 葉與 LTM-PAM

感官對照（Fig. 2A）顯示過度表現 Funes 不影響對 MCH／OCT（相對礦物油）的先天厭惡，也不影響對 100 mM 或 5 mM 蔗糖（相對純水）的先天偏好；相對地，CG43322 顯著減弱對 MCH（`****`）與 OCT（`*`）的先天厭惡。飢餓縮短為 2.5 h 時三組記憶均低且無顯著差異（Fig. 2B）。在質性 US 測試中（Fig. 2C，1 M 糖），僅有營養不甜的 D-山梨醇無法形成記憶；有甜味無營養的 D-阿拉伯糖在 GFP 對照組保有約 0.25 的 24 h 記憶指數，而 Funes 過表現將其拉高至約 0.45（`****P < 0.0001`），D-木糖則不顯著。在量性刺激測試中（Fig. 2D），蔗糖降至 25 mM（`*`）或氣味降至 10%（`**`）時 Funes 仍顯著增強 24 h 記憶，但 10 mM 蔗糖無效。迴路定位（SI Fig. S4B–D）顯示 Funes 於 α/β/γ（[[e-201y-gal4]]）、γ（`R11D-Gal4`）及 LTM-PAM（[[e-r15a04-gal4]]、`0804-Gal4`，共享 β2 與 γ5n 區室）有效，於 α/β（`17D-Gal4`）、STM-PAM（[[e-r48b04-gal4]]）及下游 MBON（含 γ5、β′2）無效。

| 測試變項（Fig. 2） | 條件 | GFP（對照，圖讀約值） | CG43322（圖讀約值） | Funes（圖讀約值） | Funes vs. GFP |
|---|---|---:|---:|---:|---|
| 氣味先天趨避（2A 左） | MCH / OCT | −0.25 / −0.17 | −0.03（`****`） / −0.02（`*`） | −0.25 / −0.17 | `ns` / `ns` |
| 蔗糖先天偏好（2A 右） | 100 mM / 5 mM（每組約 3–4 點） | 0.90 / 0.72 | 0.91 / 0.77 | 0.92 / 0.74 | `ns` / `ns` |
| 短飢餓（2B） | 2.5 h 飢餓（圖標題誤印 Fed） | 0.14 | 0.17 | 0.15 | `ns` |
| 營養不甜（2C 左） | 1 M D-山梨醇，24 h | 0.00 | 0.05 | 0.00 | `ns` |
| 甜無營養（2C 中） | 1 M D-阿拉伯糖，24 h | 0.25 | 0.24 | 0.45 | `****`（`P < 0.0001`） |
| 甜無營養（2C 右） | 1 M D-木糖，24 h | 0.10 | 0.15 | 0.18 | `ns` |
| 低蔗糖（2D 左／中） | 10 mM / 25 mM，24 h | 0.13 / 0.28 | 0.15 / 0.30 | 0.09 / 0.38 | `ns` / `*`（`P < 0.05`） |
| 低氣味（2D 右） | 10% 氣味 + 100 mM 蔗糖，24 h | 0.33 | 0.33 | 0.47 | `**`（`P < 0.01`） |

> 依 Fig. 2A–D 散點均值橫線目視讀出並對照正文第 3–4 頁；全圖未標明各組精確 *n*，其中 Fig. 2A 右圖每組僅約 3–4 個散點。

![Figure 2：Funes 過度表現對先天感官、飢餓狀態、糖質性與刺激量性變化的影響（整頁原樣重製）](../../assets/patton2026-fig2.jpg)

<small>圖片出處：Patton et al. *PNAS* 123(5): e2516310123 (2026)，Figure 2（p. 4 整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 the Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12867707/)。</small>

> **原圖說（Figure 2）：** Funes can substitute for essential attributes of unconditioned stimuli in long-term memory. (A) Funes overexpression does not change innate response. Innate responses of starved Funes- and CG43322-overexpressing flies to odor (conditioned stimulus; CS) and sucrose (unconditioned stimulus; US). Left panel: preference for indicated odor relative to mineral oil vehicle. Right panel: sucrose acuity at indicated concentrations relative to water. (B) 24-h memory of CG43322- and Funes-overexpressed flies starved for only 2.5-h prior to training. GFP serves as a control. (C) 24-h memory of CG43322- and Funes-overexpressed flies for qualitative variations in the US. 1 M D-sorbitol (nutritious but not-sweet), D-arabinose (sweet but non-nutritious), or D-xylose (sweet but non-nutritious) is used as US. (D) 24-h memory of CG43322- and Funes-overexpressed flies for quantitative variations in US and CS. Left panel: 10 mM sucrose memory; Middle panel: 25 mM sucrose memory; Right panel: 100 mM sucrose memory when odor concentration was reduced 10-fold from the standard assay condition. For all experiments, two-tailed Student’s t test was applied with significance levels: *P < 0.05, **P < 0.01, ****P < 0.0001, and ns for not significant.

**圖說中譯：** Funes 可在長期記憶中替代非條件刺激的關鍵屬性。(A) Funes 過度表現不改變先天反應。飢餓的 Funes 與 CG43322 過度表現果蠅對氣味（條件刺激 CS）與蔗糖（非條件刺激 US）之先天反應。左圖：對指定氣味相對於礦物油溶劑之偏好。右圖：於指定濃度下對蔗糖相對於水之敏感度。(B) 訓練前僅飢餓 2.5 小時之 CG43322 與 Funes 過度表現果蠅之 24 小時記憶。GFP 為對照。(C) 非條件刺激質性變化下之 24 小時記憶，以 1 M D-山梨醇（有營養不甜）、D-阿拉伯糖（甜無營養）或 D-木糖（甜無營養）作為 US。(D) 非條件與條件刺激量性變化下之 24 小時記憶。左圖：10 mM 蔗糖；中圖：25 mM 蔗糖；右圖：氣味濃度降為標準條件十分之一時之 100 mM 蔗糖記憶。所有實驗皆採雙尾 Student *t* 檢定：*P < 0.05，**P < 0.01，****P < 0.0001，ns 不顯著。

**解讀：** Fig. 2 有三項值得留意的細節：(1) **2B 圖內標題與圖說矛盾**：圖面標註 `Fed`（飽食），但同頁圖說與正文皆為 `starved for only 2.5-h`。(2) **2C 中圖直接補上本庫 [[e-arabinose]] 長期缺口**：GFP 對照組在 1 M D-阿拉伯糖訓練 24 h 後仍保有約 0.25 的記憶指數（與 Fig. 1C–D 100 mM 蔗糖 GFP 水準相當），顯示在該實驗室條件下 1 M 阿拉伯糖並非完全無法留下 24 h 記憶；Funes 是在此基礎上進一步顯著提升（`P < 0.0001`），且對另一無熱量甜糖 D-木糖不顯著（因此「替代營養訊號」的宣稱只對阿拉伯糖成立）。(3) **2A 右圖樣本數極小**：蔗糖先天偏好每組僅約 3–4 個散點，檢定力偏低。

#### 3.3 蛋白體篩出 Orb2 與 MRI1，體外證實 Funes 主要結合 Orb2 寡聚體

免疫沉澱（IP-MS）雖抓到少數共純化蛋白，但細胞內成對互作檢驗未獲驗證；改採 sarkosyl 不可溶分層 LC-MS/MS 後，在 `MB247 > Funes` 頭部找出 36 個增加、20 個減少（正文稱逾兩倍，圖 3A 圖說標 ±2 SD）的蛋白，以 **Orb2** 與 **MRI1**（eIF2B 變體）最顯著，且頭部總 Orb2 蛋白量不變（SI Fig. S5B）。以約 100 萬顆成蟲頭部純化的內源 Orb2 與重組 JDP 進行 SEC 結合分析：單獨 JDP 均於低分子量處洗脫（Fig. 3D），與內源 Orb2 混合後僅 Funes（非 CG43322 或 CG17187）位移至高分子量分層（Fig. 3F）；此位移於缺乏 Q-rich 區的 `Orb2ΔQ` 突變體完全消失（Fig. 3G）。免疫金負染 EM（Fig. 3H）顯示抗 His 金顆粒主要標記於 Orb2 寡聚體（iii），亦有少數見於類澱粉纖維（iv），而不見於單體（ii）或 CG43322 組（i）。

![Figure 3：Sarkosyl 不可溶蛋白體篩選與體外 Orb2–Funes 結合分析（整頁原樣重製）](../../assets/patton2026-fig3.jpg)

<small>圖片出處：Patton et al. *PNAS* 123(5): e2516310123 (2026)，Figure 3（p. 5 整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 the Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12867707/)。</small>

> **原圖說（Figure 3）：** Funes interacts with oligomeric Orb2. (A) Identification of putative clients of Funes. Correlation between average protein solubility in Funes-overexpressing versus GFP control sarkosyl-insoluble fly head extractions. The solid line represents the average log2 fold-change across the range of protein solubility levels. The dashed lines indicate ±2 SD from the average log2 fold-change. Orb2 and MRI1 showed most alteration in solubility state between Funes-overexpressing and control brains. (B) Orb2 purification from *Drosophila* head. The purity is assessed by silver stain analysis (Left), identity by SDS-PAGE western blotting (Middle) and aggregation by Semi-Denaturing Detergent-Agarose Gel Electrophoresis (SDD-AGE, Right) after the final step of purification. The schematic indicates the positions of the Orb2 monomer, oligomer, and amyloid filaments. H-homogenate; NA-Ni²⁺-affinity; CX-cation exchange; and AX-anion exchange; HP-Hydrophobic; SEC-size exclusion chromatography. AS-Ammonium sulfate precipitation. (C) Schematic representation of the interaction assay. SEC-size exclusion chromatography. (D) SDS-PAGE western blotting analysis of elution profiles of recombinant CG17187, CG43322, and Funes in size-exclusion chromatography. (E) SDD-PAGE western blotting analysis of Orb2 purified from adult fly heads following size-exclusion chromatography. The position of Orb2 monomer, oligomer, and amyloid filaments is indicated along with a representative electron micrograph for each state. (F) Orb2–JDP interaction assay. The elution profile of Funes, but not that of CG43322 and CG17187, shifts to high molecular weight fractions in presence of Orb2. The framed fractions (i–iv) are used for immunogold labeling and visualized under negative-stain EM in Fig. 3H. (G) SDD-AGE western blotting of Orb2 purified from Orb2ΔQ mutant fly heads (Upper panel). The size exclusion profiles of Funes’ do not shift when incubated with aggregation-defective Orb2ΔQ protein (Bottom panel). (H) Immunogold negative-stain electron micrograph of a sample containing CG43322 with Orb2 oligomers (i), Funes with Orb2 monomers (ii), Funes with Orb2 oligomers (iii), and Funes with Orb2 amyloid (iv). Black dots indicated by black arrows are gold particles (~ 6/10 nm) attached to Funes.

**圖說中譯：** Funes 與寡聚體 Orb2 交互作用。(A) 鑑定 Funes 候選受質：Funes 過度表現組與 GFP 對照組頭部 sarkosyl 不可溶萃取物之平均蛋白溶解度相關圖。實線為平均 log2 倍數變化，虛線為 ±2 SD；Orb2 與 MRI1 溶解度變化最顯著。(B) 由果蠅頭部純化 Orb2，以銀染（左）、SDS-PAGE 西方墨點（中）與 SDD-AGE（右）驗證純度、身分與聚集狀態。(C) SEC 交互作用分析示意圖。(D) 重組 CG17187、CG43322 與 Funes 單獨於 SEC 的洗脫分布。(E) 成蟲頭部純化 Orb2 經 SEC 後之 SDD-AGE 西方墨點與各狀態電鏡代表圖。(F) Orb2–JDP 交互作用：僅 Funes 於存在 Orb2 時位移至高分子量分層；方框分層 (i–iv) 用於圖 3H 免疫金電鏡。(G) `Orb2ΔQ` 突變果蠅頭部純化 Orb2 之 SDD-AGE（上）與 Funes 洗脫分布無位移（下）。(H) 免疫金負染電鏡：(i) CG43322＋Orb2 寡聚體、(ii) Funes＋Orb2 單體、(iii) Funes＋Orb2 寡聚體、(iv) Funes＋Orb2 類澱粉；黑箭頭指附著於 Funes 之金顆粒（約 6/10 nm）。

**解讀：** Fig. 3 的生化證據相當扎實，但須留意三點：(1) **3A 質譜未報告重複次數 *n***，且正文篩選門檻寫「逾兩倍（more than twofold）」而圖說虛線為「±2 SD」。(2) 正文第 5 頁將 sarkosyl（N-Lauroylsarcosine）誤寫為陽離子（`cationic`）清潔劑，實為陰離子清潔劑；3E 圖說將 `SDD-AGE` 誤拼為 `SDD-PAGE`。(3) **3H (iv) 顯示 Funes 也少量結合類澱粉纖維**，因此正文精確寫為 `mostly associates with Orb2 oligomers`，不可簡化為完全不結合纖維。

#### 3.4 Funes 專一推動內源 Orb2 寡聚體轉變為類澱粉纖維

將重組 Funes 與 0–2 h 胚胎純化之 Orb2 單體或成蟲頭部純化之 Orb2 寡聚體共育 30 h：僅「Orb2 寡聚體 + Funes」大幅提升 ThT 螢光（約 2.2×10³，相較寡聚體單獨約 0.4×10³、單體+Funes 約 0.2×10³；Fig. 4A）與 OC 抗體反應（Fig. 4B），負染 EM 證實 12 h 起出現原絲、30 h 以成熟類澱粉纖維為主（Fig. 4C–D、SI Fig. S6B）；單獨放置三週的 Orb2 單體或寡聚體皆不自發成纖。Funes 對細菌重組 Orb2、海兔 ApCPEB、Aβ42、TDP-43 與重組 MRI1 均無促聚集效應（SI Fig. S6–S7）。活體 SDD-AGE（Fig. 4E）顯示以全神經元 `Elav-Gal4` 或 `MB247-Gal4` 過度表現 Funes 皆增加抗 SDS 之 Orb2 聚集條帶（相較野生型 CS 與 `Orb2ΔQ`），且全篩選 32 品系中僅 Funes 組在 sarkosyl 不可溶分層呈現一致的 ThT 與 OC 上升（SI Fig. S8）。

![Figure 4：Funes 於體外與體內促進 Orb2 寡聚體轉化為類澱粉纖維（整頁原樣重製）](../../assets/patton2026-fig4.jpg)

<small>圖片出處：Patton et al. *PNAS* 123(5): e2516310123 (2026)，Figure 4（p. 6 整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 the Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12867707/)。</small>

> **原圖說（Figure 4）：** Funes promotes Orb2 oligomer-to-amyloid transition. (A) Funes increases binding to amyloid-specific dye Thioflavin T. Thioflavin T fluorescence when incubated with just the JDPs or JDPs incubated for 30-h with Orb2 monomer or oligomers. ThT binding to amyloids increases emission at 485 nm. Orb2 monomers were isolated from early embryo and oligomer and amyloids from heads. Purified Orb2 amyloid serves as positive control. Two-tailed Student’s t test applied with significance levels: ***P = 0.0001 and ****P < 0.0001. Data are presented as mean ± SEM. (B) Funes increases reactivity to amyloid-specific antibody, OC. Immuno-dot blot analysis of increasing amounts of just the JDPs or JDPs incubated with Orb2 monomer and oligomers for 30 h. Some OC reactivity was also observed in Orb2 monomer fraction in presence of Funes. (C) Representative micrographs of purified Orb2 monomer, oligomer and amyloid. (D) Representative micrographs of CG17187, CG43322, and Funes incubated Orb2 oligomer. Funes specifically promotes the formation of Orb2 amyloid from oligomers. White arrowheads indicate Funes-induced Orb2 protofilaments, while white arrows indicate oligomeric Orb2 associated with Funes-induced amyloids. (E) SDD-AGE western blotting analysis of Orb2 isolated from wild type, Orb2ΔQ mutant, ElavGal4:UAS-Funes, MB247Gal4:UAS-Funes adult fly heads. The same amount of protein was used for each condition, as quantified by BCA. The positions of Orb2 monomer, oligomer, and amyloid are indicated schematically. Samples indicated with asterisks are used in size exclusion chromatography in SI Appendix, Fig. S5I.

**圖說中譯：** Funes 促進 Orb2 由寡聚體轉變為類澱粉。(A) Funes 增加類澱粉專一染料 Thioflavin T（485 nm）之結合螢光，比較單獨 JDP 或與胚胎單體／頭部寡聚體共育 30 小時，並以純化 Orb2 類澱粉為陽性對照。採雙尾 Student *t* 檢定：***P = 0.0001，****P < 0.0001，mean ± SEM。(B) 類澱粉專一抗體 OC 點墨法；單體加 Funes 亦見微弱 OC 訊號。(C) 純化 Orb2 單體、寡聚體與類澱粉之代表性電鏡圖。(D) CG17187、CG43322 與 Funes 與 Orb2 寡聚體共育之負染電鏡；白箭頭尖指原絲，白箭頭指附著於纖維之寡聚體。(E) 野生型、`Orb2ΔQ`、`ElavGal4:UAS-Funes` 與 `MB247Gal4:UAS-Funes` 成蟲頭部 Orb2 之 SDD-AGE 西方墨點（等量蛋白上樣，星號樣本另做 SEC 於 Fig. S5I）。

**解讀：** Fig. 4 有兩處關鍵稽核：(1) **4A 統計括號對應組別易被誤讀**：`***`（P = 0.0001）連的是陽性對照「純化 Orb2 類澱粉（~2.9×10³）」與「寡聚體+Funes（~2.2×10³）」——說明 Funes 誘發的訊號仍顯著低於純化陽性對照；`****`（P < 0.0001）連的是「單體+Funes」與陽性對照。圖上並未標示「寡聚體+Funes」相較於「寡聚體單獨組（~0.4×10³）」的檢定星號，亦未報告重複次數 *n*。(2) **4E 活體 SDD-AGE 缺少 `Gal4 > GFP` 對照與統計定量**：僅以單張凝膠比較 `CS` 與過表現組，且 `Elav`（全腦神經元）與 `MB247`（僅約兩千顆 KC）竟產生相近幅度的全頭 Orb2 聚集增加，作者於正文第 7 頁自承這可能是組織裂解後蕈狀體種子引發管內播種（post-lysis seeding）所致。

#### 3.5 Funes 誘發的類澱粉具促轉譯功能，且 3.30 Å 冷凍電鏡結構與內源 Orb2 類澱粉幾乎一致

在 *orb2* 缺失胚胎體外轉譯系統中（Fig. 5A–B），加入任何 JDP 皆不改變單體 Orb2 的轉譯抑制（~40–65%），但「Orb2 寡聚體 + Funes」將 *Tequila* 3′UTR 螢火蟲／海腎冷光比值推升至約 355%（相較 BSA 100% 約 3.5 倍、相較寡聚體單獨約 210% 約 1.7 倍），逼近腦內源 Orb2 類澱粉（約 430%）；免疫金電鏡另顯示其可與 *Tequila* 3′UTR mRNA 及 CG4612 形成三元複合物（SI Fig. S9）。3.30 Å Cryo-EM 3D 重建（Fig. 5C–F；EMD-39095, PDB: 8YAC）顯示主要纖維呈 C3 對稱三原絲、4.7 Å β 股間距，Q176–S206 構成單一髮夾狀 cross-β 核心並由交錯穀胺醯胺與極性介面穩定，與內源果蠅腦 Orb2 類澱粉（PDB: 6VPS）之全非氫原子 RMSD 僅 **1.24 Å**。

![Figure 5：Funes 誘發之 Orb2 類澱粉的體外轉譯活性與 3.30 Å 冷凍電鏡原子結構（整頁原樣重製）](../../assets/patton2026-fig5.jpg)

<small>圖片出處：Patton et al. *PNAS* 123(5): e2516310123 (2026)，Figure 5（p. 8 整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 the Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12867707/)。</small>

> **原圖說（Figure 5）：** Funes-induced amyloid and endogenous Orb2 amyloid are functionally and structurally similar. (A) Schematic representation of the Orb2-dependent in vitro reconstituted translation assay. The translation extract is prepared from Orb2 null mutant embryos to assay the activity of exogenously added Orb2. Firefly luciferase reports Orb2-dependent translation, while renila luciferase reports general translation. (B) Funes-induced in vitro Orb2 amyloid enhances translation similar to Orb2 amyloid isolated from heads. Translation of Orb2-target mRNA incubated with Orb2 monomer (Left panel) or oligomer (Right panel) with or without the addition of recombinant JDPs. Orb2 monomer isolated from early embryo serves as control for translation repression, while Orb2 oligomer and amyloid isolated from adult fly head serve as control for translation activation. BSA is used as negative control. Two-tailed Student’s t test applied with significance levels: *P < 0.05, ****P < 0.0001, and ns for not significant. Data are presented as mean ± SEM. (C) Cryogenic electron micrographs obtained at a defocus of -1.4 µm and -1.6 µm showing individual Orb2 oligomers isolated from adult fly head (Left panel) and Funes-induced Orb2 amyloid filaments (Right panel). Insets show representatives reference-free 2D class average for heterogeneous Orb2 oligomers, for the minor filament polymorph (protofilament), and for the major filament polymorph (Funes-induced Orb2 amyloid). (D) Cross-section through the 3D cryo-EM reconstruction of Funes-induced Orb2 amyloid filament at 3.30 Å, with a projected thickness of approximately one rung, showing the C3 symmetry. (E) Atomic structure of Funes-induced Orb2 amyloid filaments. Side view of the three-dimensional cryo-EM reconstruction showing the 4.7 Å separation of the β-strands (Left). Refined cryo-EM density, in transparent gray, with the corresponding atomic model overlaid in brown (Right). The polar interface between protofilaments is highlighted. (F) Comparison of the ex vivo Orb2 amyloid structure (PDB ID: 6VPS, gray) with the Funes-induced Orb2 amyloid structure (brown). The structures are shown as sticks for two protofilaments and as tubes for the third protofilament. The Funes-induced Orb2 amyloid structure has an overall all-atom r.m.s.d. value of 1.24 Å relative to the ex vivo Orb2 amyloid structure.

**圖說中譯：** Funes 誘發之類澱粉與內源 Orb2 類澱粉在功能與結構上相似。(A) 依賴 Orb2 之體外重組轉譯分析示意圖（使用 *orb2* 缺失胚胎萃取液，螢火蟲冷光報告 Orb2 依賴轉譯、海腎冷光報告整體轉譯）。(B) Funes 誘發之類澱粉與頭部純化類澱粉皆提升轉譯；左圖為單體組，右圖為寡聚體組，BSA 為陰性對照；雙尾 *t* 檢定，*P < 0.05，****P < 0.0001，mean ± SEM。(C) 散焦 −1.4 與 −1.6 µm 冷凍電鏡圖，顯示頭部寡聚體（左）與 Funes 誘發纖維（右）及 2D 類別平均（含次要原絲型與主要纖維型）。(D) 3.30 Å 3D 重建之單層橫截面，呈現 C3 對稱。(E) 原子結構側視圖（β 股間距 4.7 Å）與精修密度／模型疊合（極性介面高亮）。(F) 內源 Orb2 類澱粉（PDB: 6VPS，灰）與 Funes 誘發結構（棕）疊合，全原子 RMSD 為 1.24 Å。

**解讀：** Fig. 5C–F 是全篇最具說服力的硬證據——將試管中 Funes 促成的纖維直接解到 3.30 Å 並對齊內源 6VPS（1.24 Å RMSD），排除了體外重組常見的非生理多型性疑慮。惟 **5B 右圖**的 `*`（P < 0.05）括號同樣連在陽性對照（~430%）與「寡聚體+Funes（~355%）」之間，未標示「寡聚體+Funes」對 BSA 或寡聚體單獨組（~210%）之檢定結果，且重複次數未標明。

#### 3.6 結構域解離：`FunesΔC` 失結合、`FunesΔHPD` 仍結合但專一損害 24 h 記憶

四種截短／突變體（`FunesΔN12`、`FunesΔHPD`、`FunesΔC`、`FunesB/ΔN94`）的 SEC 與免疫金 EM 顯示，除缺乏 C 端的 `FunesΔC` 無法結合 Orb2 外，其餘三種均保留結合 Orb2 寡聚體的能力（Fig. 6A–B）；但四者皆完全喪失促進類澱粉形成（SI Fig. S13F–I）與活化體外轉譯的能力（Fig. 6C 右圖）。在體內，以 `MB247-Gal4` 過度表現 `FunesΔHPD` 不影響 3 h 記憶，但顯著降低 24 h 記憶（約 0.14 vs GFP 約 0.30，`**P < 0.01`；獨立重建之完整 Funes 則提升至約 0.45，`**P < 0.01`；Fig. 6D），且腦內 SDD-AGE 與質譜（*n* = 2，Fig. 6E–F）顯示 Orb2 不再如完整 Funes 組般高度富集於不溶分層（回到與 GFP 相當水準），但 MRI1 仍維持高不溶度。

![Figure 6：Funes 結構域突變體的結合、轉譯、記憶與蛋白體解離分析（整頁原樣重製）](../../assets/patton2026-fig6.jpg)

<small>圖片出處：Patton et al. *PNAS* 123(5): e2516310123 (2026)，Figure 6（p. 9 整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 the Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12867707/)。</small>

> **原圖說（Figure 6）：** The amyloid-inducing activity of Funes is necessary to promote memory. (A) Orb2-Funes variants interaction assay. Different Orb2 species isolated from wild type heads are incubated with individual Funes variants. In presence of Orb2, the elution profiles of FunesB, FunesΔHPD, and FunesΔN12, but not that of FunesΔC, shift to high molecular weight fractions. The framed fractions for FunesΔHPD (i) and FunesΔC (ii) are utilized for immunogold labeling and visualized under negative-stain EM in Fig. 6B. (B) Immunogold negative-stain electron micrograph of Orb2 oligomer incubated with FunesΔHPD (i) or FunesΔC (ii). Black arrows indicate gold particles (~6/10 nm) attached to FunesΔHPD. (C) Orb2-dependent translation in presence of Funes variants. Normalized firefly/renila values for Orb2 monomer (Left panel) and oligomer (Right panel) with Funes variants. BSA serves as negative control. Two-tailed Student’s t test applied with significance levels: ***P < 0.001, ****P < 0.0001, and ns for not significant. Data are presented as mean ± SEM. (D) Short and long-term memory of flies expressing Funes (independently generated line) or FunesΔHPD in MBs relative to GFP control. Two-tailed Student’s t test applied with significance levels: **P < 0.01, and ns for not significant. Data are presented as mean ± SEM. (E) SDD-AGE western blotting analysis of Orb2 isolated from MB247Gal4:UAS-GFP, MB247Gal4:UAS-Funes, and MB247Gal4:UAS-FunesΔHPD fly heads. Schematic representation indicates the positions of Orb2 monomer, oligomer, and amyloid. (F) Correlation between sarkosyl-insoluble proteins in FunesΔHPD-overexpressing versus control (GFP) (n = 2), as determined by label-free quantitative LC-MS/MS. The solid line represents the average log2 fold-change across the range of protein solubility levels. The dashed lines indicate ±2 SD from the average log2 fold-change. Orb2 aggregation is attenuated in FunesΔHPD-overexpressing brains. Curiously, MRI1 solubility remains similar to that in full-length Funes-overexpressing brains (Fig. 3A), suggesting Funes effect on MRI1 is different from Orb2.

**圖說中譯：** Funes 的類澱粉誘導活性為促進記憶所必需。(A) Orb2 與各 Funes 變體的 SEC 結合分析：FunesB、FunesΔHPD 與 FunesΔN12 均位移至高分子量分層，僅 FunesΔC 不位移。(B) 免疫金負染電鏡顯示 FunesΔHPD（i）附著於寡聚體而 FunesΔC（ii）無。(C) 各變體於 Orb2 單體（左）與寡聚體（右）體外轉譯系統的正規化 FF/RL 比值，BSA 為對照；雙尾 *t* 檢定，***P < 0.001，****P < 0.0001，ns 不顯著。(D) 蕈狀體表現獨立重建之完整 Funes 或 FunesΔHPD 相較 GFP 之 3 小時與 24 小時記憶；**P < 0.01，ns 不顯著。(E) `MB247Gal4:UAS-GFP`、`MB247Gal4:UAS-Funes` 與 `MB247Gal4:UAS-FunesΔHPD` 果蠅頭部純化 Orb2 之 SDD-AGE 西方墨點（圖面另註「Head collection after assay」，圖說未說明取樣時機）。(F) `FunesΔHPD` 對 GFP 頭部 sarkosyl 不可溶蛋白體之 LC-MS/MS（*n* = 2）；Orb2 聚集減弱，而 MRI1 溶解度仍與完整 Funes 組相似。

**解讀：** Fig. 6 暴露出三項值得記錄的內部張力與細節：(1) **6D 與 1D 存在重大內部矛盾**：獨立重建的完整 Funes 品系在 6D 的 **3 小時**記憶（約 0.48 vs GFP 約 0.42）完全不顯著（`ns`），與 1D 中 2.5 h（`***`）及 5 h（`****`）的強烈增強形成明顯落差，而正文未做任何解釋。(2) **6C 左圖對照異常未討論**：單獨加入 `FunesΔC`（無 Orb2）即顯著壓低冷光比值至約 75%（`***P < 0.001`）。(3) **6F 拼字錯誤與小樣本**：圖中標題與縱軸將 `FunesΔHPD` 誤拼為 `FunesΔHDP`，且質譜僅 `n = 2`；另 6F 中 Orb2 緊貼對角實線，代表 `FunesΔHPD` 是「未能像完整 Funes 般增加 Orb2 聚集」，而非顯著低於 GFP（即使 6D 的 24 h 記憶顯著低於 GFP）。

#### 3.7 整合模型：多步驟感官與營養門控之生理性類澱粉組裝

![Figure 7：Funes 促進功能性類澱粉依賴型長期記憶之多步驟模型（整頁原樣重製）](../../assets/patton2026-fig7.jpg)

<small>圖片出處：Patton et al. *PNAS* 123(5): e2516310123 (2026)，Figure 7（p. 10 整頁原樣重製）。CC BY-NC-ND 4.0（© 2026 the Author(s)）；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12867707/)。</small>

> **原圖說（Figure 7）：** Model depicting Funes’ role in promoting functional amyloidogenesis-dependent memory. While odor, sweetness, and starvation trigger Orb2 mRNA splicing, Funes, enhances memory by conveying odor and nutritional information in the mushroom body KCs and PAM neurons, facilitating the transition of Orb2 from an oligomeric state to a translationally active amyloid.

**圖說中譯：** 描繪 Funes 促進功能性類澱粉依賴型記憶的模型。氣味、甜味與飢餓觸發 *Orb2* mRNA 剪接，而 Funes 則在蕈狀體 KC 與 PAM 神經元中傳遞氣味與營養訊息，促進 Orb2 從寡聚體狀態轉變為具轉譯活性的類澱粉。

**解讀：** Fig. 7 把 Kausik Si 團隊歷年研究（Pasilla 剪接 → Tob/LimKinase 單體穩定 → Mrj 單體轉寡聚體 → Funes 寡聚體轉類澱粉）串成單一流程，但圖中箭頭標示的「營養訊號如何活化 Funes」仍打著問號（`?`），目前屬於假說整合而非完整體外重組實證。

### 四、討論

1. **JDP 作為感官訊號轉導介面**：作者將 Funes 定位為連結外在經驗（氣味與熱量）與突觸蛋白質體的轉導器，並於討論節提及第三型 JDP `CG43322`（DNAJC28）與 `CG6693`（DNAJC9）在人類思覺失調症中曾被報導表現或剪接異常。**評價**：⚠️ 討論節（p. 8）把 `CG6693` 歸入「本篇鑑定出的記憶調控型第三型 JDP」，但 Fig. 1C 中 `CG6693` 明明白白落在 `ns` 區間，屬於論文自身不一致；此外，果蠅 Funes 的哺乳類功能同源物尚未確定（結構推測同源物 `DNAJC8` 位於細胞核且作者稱其不影響果蠅記憶，惟未附數據或圖表引用），因此跨物種臨床外推仍屬間接推論。
2. **Hsp70 依賴性未決**：`FunesΔHPD` 喪失功能指向 J 結構域經典 HPD 基序的必要性，但體外實驗在無外加 Hsp70 下即可成纖、且 IP-MS 未抓到 Hsp70。作者坦承三種可能皆未排除：純化內源 Orb2 殘留微量 Hsp70、體內仍需 Hsp70 增效、或屬 Hsp70 非依賴型 J 結構域功能（如酵母 Cwc23）。**評價**：這是本篇誠實且關鍵的未解機制問題。
3. **AlphaFold3 與 HADDOCK2.4 對接模擬（SI Fig. S15）**：作者以模擬預測 Funes CTD 的 α 螺旋與 Orb2 PrD 的 α 螺旋交互作用，並推測這促使後者轉折為 β 折疊；同時承認此計算預測仍待實驗驗證。

### 五、問題與限制

1. **Funes 如何感應營養／氣味訊號與 Hsp70 是否參與仍屬未知**（作者自陳）：缺乏體內即時監測 Funes 活性或表現量隨學習／營養變化的實驗。
2. **其他受質（如 MRI1）與早期時段效應未釐清**（作者自陳）：sarkosyl 不溶分層有 56 種蛋白變化逾門檻，作者只深度表徵了 Orb2；體外重組 MRI1 不受 Funes 影響，但體內功能未測。
3. **全篇行為樣本數未揭露、多組檢定未校正、功能缺失缺感官對照且缺 `Gal80^ts` 溫控（本庫稽核）**：
   - Fig. 1C/1D/1F 連散點都未繪出，所有行為圖與體外生化圖（Fig. 4A、5B、6C）均未標明精確 *n*；Fig. 2A 右圖每組僅約 3–4 點；Fig. 6F 質譜僅 `n = 2`、Fig. 3A 未報 *n*。
   - 除 Fig. 1C 外，所有三組以上比較皆用未校正多重比較的雙尾 *t* 檢定，增加偽陽性風險。
   - 全篇遺傳過表現與敲降未搭 [[e-gal80ts]]，無法完全排除發育期效應；功能缺失組（`Funes dsRNA` 與 `FunesΔN12`）缺先天感官對照與 0 分鐘即時學習測驗（正文 p. 3 稱 `FunesΔN12`「能學習」，但 Fig. 1F 最早測點已是 2.5 h 且已顯著受損），也未檢驗活體腦內 Orb2 聚集是否下降；Methods（p. 10）未說明是否執行氣味反平衡，Discussion（p. 8）稱 `DNAJC8` 不影響果蠅記憶但無數據引用。
4. **單篇自身不一致共 13 項（本庫稽核）**：(a) Fig. 1D（2.5/5 h 強烈增強）與 Fig. 6D（獨立重建 Funes 品系 3 h `ns`）內部矛盾；(b) Discussion（p. 8）稱 `CG6693/DNAJC9` 為本篇鑑定之記憶調控 JDP，但 Fig. 1C 為 `ns`；(c) 正文 p. 6 稱僅寡聚體組具 OC 抗體反應，但 Fig. 4B 圖說承認單體加 Funes 亦見微弱 OC 訊號；(d) 正文 p. 3 僅提 Fig. 1F 的 2.5 h 與 24 h，遺漏圖上 3.5 h（`ns`）與 5 h（`*`）之非單調走勢；(e) Fig. 1C 與 1D 同批 24 h 數據星號等級不同；(f) Fig. 2B 圖內標 `Fed` 但圖說與正文為飢餓 2.5 h；(g) Fig. 6E 圖面標 `Head collection after assay` 但圖說未說明行為取樣時點；(h) Methods 氣味誤寫 `3-MCH` 與 `2-OCT`（正文為 `4-MCH` 與 `3-OCT`）；(i) 第 5 頁將陰離子清潔劑 sarkosyl 誤寫為陽離子清潔劑；(j) Fig. 3E 圖說誤拼 `SDD-PAGE`；(k) Fig. 6F 將 `FunesΔHPD` 誤拼為 `FunesΔHDP`（另有 Fig. 5A/6C 誤拼 `renila`）；(l) Fig. 1A 上圖與下表物種欄序顛倒且缺欄標；(m) Fig. 3A 正文寫「逾兩倍」與圖說「±2 SD」不一致。

### 六、未來

- **作者自陳的方向**：找出 Funes 在哺乳類的功能同源物、釐清營養／氣味如何傳導至 Funes、確認 Hsp70 與 MRI1 等其他受質在體內的角色，以及探索大腦是否還利用其他受伴護蛋白調控的生理性類澱粉。
- **本庫關注的後續**：本篇與庫內 [[s-huetteroth-2015-sweet-nutrient-pam]]、[[s-yamagata-2015-distinct-reward-dans]] 的甜味／熱量 PAM 分流直接銜接，並填補 [[e-arabinose]] 24 h 記憶實測空缺；未來若收錄 Kausik Si 團隊前作（Hervas 2020 *Science* 內源 Orb2 結構、Desai 2024 *PLoS Biol* Mrj）或本庫其他局部轉譯來源（[[s-pai-2013-orb-mb-v3-ltm]]、[[s-wu-2017-sequential-mbon-protein-synthesis]]、[[s-de-queiroz-2025-axonal-rna-ltm]]），可進一步檢視 `Orb2` 與 `Orb` 兩條局部轉譯路徑在蕈狀體與 MBON 的分工。
- **尚未被回答的問題**：(1) 內源 `Funes` 敲降或 `FunesΔN12` 是否真的降低學習後蕈狀體內源 Orb2 類澱粉生成？(2) 在成蟲期以 `Gal80^ts` 急性誘導 Funes 是否仍能重現 24 h 記憶增強與阿拉伯糖補償效應？(3) 為何在 Fig. 2C 中 1 M D-阿拉伯糖在對照組就能產生約 0.25 的 24 h 記憶，與先前文獻「無熱量糖不形成 LTM」的共識差異源於何種實驗條件？

---

## 相關

- 概念：[[c-appetitive-memory]]、[[c-memory-consolidation]]、[[c-us-substitution]]
- 實體：[[e-mb247-gal4]]、[[e-arabinose]]、[[e-201y-gal4]]、[[e-r15a04-gal4]]、[[e-r48b04-gal4]]、[[e-kenyon-cell]]、[[e-pam-cluster]]、[[e-gal80ts]]
- 來源：[[s-huetteroth-2015-sweet-nutrient-pam]]、[[s-yamagata-2015-distinct-reward-dans]]、[[s-pai-2013-orb-mb-v3-ltm]]、[[s-wu-2017-sequential-mbon-protein-synthesis]]、[[s-de-queiroz-2025-axonal-rna-ltm]]
- [[numbers]] — 登記 JDP 篩選規模（46／34／32／4）、D-阿拉伯糖與低濃度刺激 24 h 記憶、sarkosyl 蛋白體變化（36 升／20 降）、3.30 Å Cryo-EM 結構與 1.24 Å RMSD 等數字
- 待開頁面：`e-orb2`、`e-funes`、`e-sorbitol`

## 出處

Patton, K., Yi, Y., Burt, R., Ng, K. K.-S., Mukhi, M., Khaki, P. S. S., Hervas, R., & Si, K. (2026). A J-domain protein enhances memory by promoting physiological amyloid formation in *Drosophila*. *Proceedings of the National Academy of Sciences of the United States of America*, 123(5), e2516310123. https://doi.org/10.1073/pnas.2516310123

本篇依 Creative Commons Attribution-NonCommercial-NoDerivatives 4.0（CC BY-NC-ND 4.0）授權發布（© 2026 the Author(s)）。本頁七張主圖均整頁原樣重製、未作裁切或修改。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC12867707/ 免費閱讀。
