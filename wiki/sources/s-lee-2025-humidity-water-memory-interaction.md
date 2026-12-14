---
title: "Dynamics of two distinct memory interactions during water seeking in Drosophila"
citation: "PNAS 122(16), e2422028122 (2025). doi: 10.1073/pnas.2422028122 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12036989/)"
created: 2026-12-15
updated: 2026-12-15
tags: [source, active, mb-learning, mb-memory-dynamics]
confidence: high
---
<!-- 本機 PDF：papers/2025-Dynamics%20of%20two%20distinct%20memory%20interactions%20during%20water%20seeking%20in%20Drosophila.pdf -->

# Dynamics of two distinct memory interactions during water seeking in *Drosophila*

**果蠅尋水過程中兩種獨立記憶交互作用的動態機制**

| 欄位 | 內容 |
|---|---|
| 出處 | PNAS 122(16), e2422028122 (2025). doi: 10.1073/pnas.2422028122 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12036989/) |
| 日期 | 2025-04-17 出版（收稿 2024-10-24；接受 2025-03-21） |
| 通訊作者 | **Chia-Lin Wu（吳嘉霖）**（clwu@mail.cgu.edu.tw） |
| 作者 | 共 14 人：Wang-Pao Lee（第一作者）、Meng-Hsuan Chiang、Yi-Ping Chao、Ying-Fong Wang、Yan-Lin Chen、Yu-Chun Lin、Shan-Yun Jenq、Jun-Wei Lu、Tsai-Feng Fu、Jia-Yu Liang、Kai-Cing Yang、Li-Yun Chang、Tony Wu、**Chia-Lin Wu** |
| 機構 | 長庚大學（生化科、資工系、生醫所、生醫系）；國立清華大學腦科學研究中心；國立暨南國際大學應化系；新北市立土城醫院（長庚紀念醫院）神經內科 |
| 資料庫 | PDF 稱所有研究資料含於論文與補充資料，無公開原始數據庫連結 |
| 補充資料 | SI Appendix（Supplementary Methods、Figs. S1–S10）、Movie S1（**本機 PDF 未附，需另自 PNAS 網頁下載**） |
| 編輯／審查 | Guest Editor：Pierre-Yves Plaçais（ESPCI Paris，本庫 [[s-roussel-2026-nadph-flim-metabolism]] 共同作者）；Editorial Board Member：Amita Sehgal |

> **與本庫有關的作者**：通訊作者吳嘉霖團隊位於台灣長庚大學與清華大學腦科學研究中心（致謝列有 Ann-Shyn Chiang 江安世、Suewei Lin 林書葦、Yoshinori Aso 提供品系）；編輯 Pierre-Yves Plaçais 為本庫 [[s-roussel-2026-nadph-flim-metabolism]] 共同作者。
> **授權說明**：**本篇為 CC BY-NC-ND 4.0 開放取用（禁止改作）**。依本庫規則（2026-12-01 裁示），本頁 8 張主圖均**整頁原樣重製**，不裁分格、不改色、不加標註；每張圖下方逐一標明出處與授權。

---

## 為什麼重要

這篇論文直接銜接本庫剛收錄的 [[s-lin-2014-water-reward-thirsty-drosophila]]（口渴果蠅的水獎賞學習由 PAM-γ4 經 Dop1R1 傳遞）與 [[c-active-forgetting]]（多巴胺神經元自發振盪驅動主動遺忘），回答了一個過去極少被正面拆解的問題：**當動物在同一個尋水行為鏈裡，同時學到「高濕度空氣線索」與「真正喝到水」兩種方向相同的正向記憶時，大腦如何避免舊線索干擾或浪費能量？**

本篇首次建立果蠅的「氣味—濕度聯想記憶」範式，並將其與水記憶的解剖及分子路徑徹底分開：濕度記憶不依賴味覺水通道 `ppk28` 或多巴胺神經元（PAM/PPL1/PPL2ab 阻斷均不影響獲得），而是經觸角囊離子型受體 `Ir40a`/`Ir93a` → 內側觸角葉徑投射神經元 `VP1m+VP5 ilPN`（膽鹼性）直接輸入蕈狀體 γ 葉，由 `rutabaga` 整合，且僅能維持不到 30 分鐘（22 分鐘仍顯著、30 分鐘歸零）。更關鍵的是，水記憶與濕度記憶無法共存——水記憶對濕度記憶同時造成順向與逆向干擾，而執行切換的樞紐正是同一群 **PAM-γ4** 多巴胺神經元：一方面經 γ 葉的 `Dop1R1` 建立水記憶，另一方面經 γ 葉的 `Dop2R` 主動抹除濕度記憶。

本篇同時為 [[t-memory-updating]] 與 [[e-dopamine-receptor]] 添上一筆極具對照價值的案例（同一群 DAN 在同一區室以兩種受體分管「寫入 A 記憶」與「抹除 B 記憶」），但主檔將幾乎所有詳細方法置於未附的 SI Appendix，且存在 11 處顯著圖文自身不一致（含圖 5A 左右顛倒、圖 4A *P* 值順序錯位、圖 4F 正文與圖面 `ns` 衝突），引用前必須逐項核對。

---

## 論文摘要（原文與中譯）

> Forming and forgetting memories shape our self-awareness and help us face future challenges. Therefore, understanding how memories are formed and how different memories interact in the brain is important. Previous studies have shown that thirsty flies sense humidity through ionotropic receptors, which help them locate water sources. Here, we showed that thirsty flies can be trained to associate specific odors with humidity to form a humidity memory that lasts for 30 min after association. Humidity memory formation requires the Ir93a and Ir40a ionotropic receptors, which are essential for environmental humidity sensing. Water memory takes precedence, leading to the forgetting of humidity memory by activating a small subset of dopaminergic neurons called protocerebral anterior medial (PAM)-γ4, that project to the restricted region of the mushroom body (MB) γ lobes. Adult-stage-specific silencing of Dop2R dopaminergic receptors in MB γ neurons prolongs humidity memory for 3 h. Live-brain calcium imaging and dopamine sensor studies revealed significantly increased PAM-γ4 neural activity after odor/humidity association, suggesting its role in forgetting the humidity memory. Our results suggest that overlapping neural circuits are responsible for the acquisition of water memory and forgetting humidity memory in thirsty flies.

**中譯**（本節為忠實翻譯，非自撰內容）：

> 記憶的形成與遺忘塑造我們的自我意識並幫助我們面對未來的挑戰。因此，理解記憶如何形成以及不同記憶在大腦中如何互動相當重要。先前研究顯示口渴的果蠅透過離子型受體偵測濕度，協助尋找水源。在此，我們證明口渴果蠅能被訓練將特定氣味與濕度連結，形成於配對後持續 30 分鐘的濕度記憶。濕度記憶的形成需要對環境濕度感測不可或缺的 Ir93a 與 Ir40a 離子型受體。水記憶佔優先地位，透過活化一小群投射至蕈狀體（MB）γ 葉局部區域的前內側原腦（PAM）-γ4 多巴胺神經元，導致濕度記憶的遺忘。在成蟲期專一沉默蕈狀體 γ 神經元的 Dop2R 多巴胺受體，可將濕度記憶延長至 3 小時。活體腦部鈣成像與多巴胺感測器研究顯示，氣味／濕度配對後 PAM-γ4 神經活性顯著升高，提示其在遺忘濕度記憶中的角色。我們的結果提示，重疊的神經迴路負責口渴果蠅水記憶的獲得與濕度記憶的遺忘。

---

## 科普文

想像你在酷熱的沙漠裡口渴難耐：你先聞到一股青草味並感覺空氣變得潮濕，於是循著潮濕的青草味找過去；如果半小時內都沒看到水窪，聰明的做法是忘掉這個可能是假警報的線索，改往別的方向找；而如果你真的找到了綠洲並喝到水，更該立刻記住「真正有水的那個氣味」，沒必要再浪費腦力記著原本那個半路上的潮濕線索。

**難題在於：這兩種記憶方向相同（都是找水用的好線索），大腦怎麼分開記、又怎麼在找到水時把舊的清掉？** 過去研究（如 [[s-lin-2014-water-reward-thirsty-drosophila]]）只知道口渴果蠅喝水時靠味覺通道 `PPK28` 與 `PAM-γ4` 多巴胺神經元建立「水記憶」。台灣長庚大學吳嘉霖團隊先證明，口渴果蠅也能單純把氣味和 98% 高濕度空氣配對，形成獨立的「濕度記憶」——它完全不需要喝水受體 `PPK28`，也不需要多巴胺神經元，而是靠觸角上的濕度受體（`Ir40a`、`Ir93a`）經特定投射神經元（`VP1m+VP5 ilPN`）直接把濕度訊號送進記憶中樞蕈狀體的 γ 葉，與氣味在 `rutabaga` 酵素上會合。不過這個記憶極短命，22 分鐘還測得到，30 分鐘就歸零。

**解法非常精巧：大腦用同一群多巴胺神經元 `PAM-γ4` 配上兩種不同受體，同時管「寫入新記憶」與「刪掉舊記憶」。** 當果蠅同時或先後接受濕度與水配對時，在同氣味合併訓練與雙氣味二選一測試中不論順序誰先誰後，水記憶都壓倒濕度記憶；而以第三種中性氣味 BEN 分別測試「先濕度、後水」訓練時，配濕度的氣味偏好已完全歸零。團隊發現，在訓練後持續阻斷 `PAM-γ4`，或在成蟲期專一敲降 γ 葉的 `Dop2R` 受體，可將原本不到 30 分鐘就消失的濕度記憶延長至 3 小時；而在水與濕度合併訓練時，全程 32 °C 阻斷 `PAM-γ4` 或使用全身性 `Dop2R−/−` 突變株也能防止濕度記憶被水記憶抹除！活體腦部成像證實，氣味配濕度後 0 至 30 分鐘內，`PAM-γ4` 會自發增強慢速鈣振盪並釋放多巴胺，推動 30 分鐘內的自然遺忘；而一旦真的喝到水，`PAM-γ4` 會立刻劇烈活化，大量釋放多巴胺——一邊透過 `Dop1R1` 寫入水記憶，一邊透過 `Dop2R` 把濕度記憶立刻清空。

**代價與最容易被誤讀的地方是：兩種受體「高／低親和力切換」目前只是跨物種推論，還沒在果蠅身上量過。** 作者引用大鼠與人類細胞株的文獻（D2 型親和力比 D1 型高 24–67 倍），推測少量的慢振盪多巴胺只啟動 `Dop2R`（刪濕度記憶）、喝水時的大量多巴胺才同時啟動 `Dop1R1`（寫水記憶），但本篇完全沒有量測果蠅 `Dop1R1` 與 `Dop2R` 的親和力。此外，本篇把幾乎所有詳細實驗方法與補充圖放在主檔之外，主檔本身也有多處圖說與正文顛倒（例如圖 5A 左右寫反、圖 4F 振幅在 30–60 分鐘其實並未顯著回落），閱讀時不能只照字面全收。

---

## 專業文

### 一、概述

- **主要問題**：口渴的果蠅能否以高濕度空氣作為非條件刺激（US）形成獨立的嗅覺聯想記憶（「濕度記憶」）？其感官與中樞迴路為何？當它與喝水建立的「水記憶」共存或相繼出現時，兩者如何在迴路與受體層次交互作用？
- **重要性**：自然界尋水行為包含遠距濕度導引與近距飲水獎賞兩階段。本篇首度確立濕度聯想記憶的完整路徑（`Ir40a/Ir93a → VP1m+VP5 ilPN mALT → γ KC`），並提出同一群多巴胺神經元（`PAM-γ4`）在同一區室透過不同受體（`Dop1R1` vs `Dop2R`）同步執行「新記憶寫入」與「舊記憶主動遺忘」的節能雙工機制。
- **發表當時的領域現狀（2025）**：Lin et al. 2014（[[s-lin-2014-water-reward-thirsty-drosophila]]）與 Shyu et al. 2017 已確立口渴果蠅水獎賞 STM 需 `ppk28`、`PAM-γ4` 與 `Dop1R1`，LTM 需 `PAM-β′1`；Enjin et al. 2016、Knecht et al. 2017、Frank et al. 2017 與 Marin et al. 2020 已解析觸角囊 `Ir25a/Ir40a/Ir68a/Ir93a` 與 mALT 投射神經元（`VP1m+VP5 ilPN`、`VP2++ lvPN`）傳遞溫濕度訊號至蕈狀體萼；Berry et al. 2012/2018 與 Zhang et al. 2022 指出 DAN 自發慢鈣振盪驅動主動遺忘（[[c-active-forgetting]]）。然而，濕度能否作為聯想記憶 US 以及與水記憶的交互機制尚未被研究。

### 二、方法

```mermaid
flowchart TD
    A["1. 禁水 20 h（乾燥蔗糖濾紙）<br/>T 迷宮 30% 乾空氣 CS− / 98% 高濕 CS+（1 min）→ 1 min 測試"] --> B["2. 突變株與上游路徑操控<br/>Ir25a/40a/68a/93a, ppk28, rut2080, dnc1<br/>mALT（VT40053/R24G07/R22C06）shi^ts / GtACR2 / TrpA1 / trans-Tango"]
    B --> C["3. 濕度記憶 vs 水記憶交互範式<br/>同氣味三流程（僅濕度 / 濕→水 / 水→濕）<br/>雙氣味分訓直比 ＋ 第三氣味 BEN 單獨測試"]
    C --> D["4. 遺忘迴路與 γ 葉受體操控<br/>訓後 3 h 連續 32 °C shi^ts 篩 10 條 DAN<br/>32 °C TrpA1 活化；tub-Gal80ts（30 °C 7 d）γ 葉敲降四受體；23 °C rut RNAi"]
    D --> E["5. 活體共軛焦功能成像<br/>GCaMP7（γ 葉濕度反應 ± Kir2.1；PAM-γ4 喝水/濕度與 0–90 min 慢振盪）<br/>GRAB(DA2m)（γ4 區室與 PAM-γ4 軸突配對 vs 非配對）"]
```

- **動物飼養與禁水**：標準玉米粉飼料，23 °C、相對濕度 60%、12 h:12 h 光暗循環。禁水處理係將果蠅置於含乾燥蔗糖濾紙的玻璃奶瓶中 20 小時。
- **行為測驗**：T 型迷宮（[[e-t-maze]]），濕度訓練為 1 分鐘氣味／98% 濕度配對、1 分鐘測試；嗅覺敏銳度與濕度偏好測試各給 2 分鐘（23 °C）。**主檔 Materials and Methods 各小節均指向 `SI Appendix, Supplementary Methods`**，因此 PI 具體公式、每組隻數、氣味稀釋濃度、CS− 暴露時長與成像掃描參數均未載於主檔（`？待查`）。
- **遺傳操控**：`UAS-shits`（[[e-shibire-ts]]，32 °C 阻斷／23 °C 容許）、`UAS-TrpA1`（[[e-dtrpa1]]，32 °C 活化／23 °C 容許）、藍光抑制 `GtACR2`、`UAS-Kir2.1`（[[e-kir2-1]]）、成蟲期誘導 `tub-Gal80ts`（[[e-gal80ts]]，羽化前 18 °C、羽化後轉 30 °C 7 天）。
- **統計分析**：GraphPad Prism 8.0 參數檢定，宣稱兩組採非配對雙尾 *t* 檢定、三組以上採單因子 ANOVA 搭 Tukey 事後檢定（*P* < 0.05 顯著），數據呈 mean ± SEM。（註：圖 1C、1F、1D′ 實與此宣稱不符，見問題與限制。）

### 三、結果

#### 3.1 濕度記憶的形成、30 分鐘消退與感官受體分離（圖 1）

禁水 20 小時的口渴果蠅（N = 18）呈現顯著正向濕度記憶（PI 約 +41），飽水果蠅（N = 20）在圖 1B 反而呈約 −37 至 −38 的負向迴避（圖 1B 未附檢定 *P* 值）。`rut2080`（N = 12，*P* = 0.0007）與 `dnc1`（N = 16，*P* = 0.0004）突變株均顯著低於野生型（N = 14，圖 1C）。單次訓練後衰退曲線顯示，3、7、15、22 分鐘記憶顯著異於零（*P* 依序為 <0.0001、<0.0001、<0.0001、0.0475），30 分鐘即歸零（*P* = 0.4481，圖 1D–D′）。訓練後測前喝水 1.5 分鐘顯著削弱濕度記憶（N = 13/組，*P* = 0.0024，圖 1E）。受體篩選中，僅 `Ir40a`（N = 11，*P* < 0.0001）與 `Ir93a`（N = 8，*P* = 0.0004）喪失濕度記憶，`Ir25a`（N = 10，*P* = 0.6241）、`Ir68a`（N = 11，*P* = 0.0636）與 `ppk28`（N = 7，*P* = 0.9286）皆正常（圖 1F）；反之水記憶僅 `ppk28` 受損（SI Fig. S1G）。98% 與 30% 濕度不影響 OCT/MCH 嗅覺迴避（N = 8/組，*P* = 0.9322、0.9822，圖 1G）。

![Figure 1：口渴果蠅形成維持不到 30 分鐘且依賴 Ir40a/Ir93a 的濕度記憶（CC BY-NC-ND 整頁原樣重製）](../../assets/lee2025-fig1.jpg)

<small>圖片出處：Lee, Chiang, Chao et al. *PNAS* 122(16): e2422028122 (2025)，Fig. 1。© 2025 the Author(s)，授權 CC BY-NC-ND 4.0（整頁原樣重製、未改作）；全文見 [PMC12036989](https://pmc.ncbi.nlm.nih.gov/articles/PMC12036989/)。</small>

> **原圖說（Fig. 1）：** Thirsty flies form humidity memory. (A) Illustration depicting experimental design for humidity memory condition in *Drosophila*. (B) Formation of humidity memory depends on thirst state. Each value represents mean ± SEM (N = 18 and 20 from left to right bars). (C) *rut* or *dnc* (*rut2080* and *dnc1*) mutant flies show significant humidity memory defects compared to wild-type flies (+/+). Each value represents mean ± SEM (N = 14, 12, and 16 from left to right bars). P-values: 0.0007 and 0.0004; unpaired two-tailed t test. (D) Memory curve after humidity memory conditioning in wild-type flies. After a single training session, different fly populations were tested once for humidity memory at 3 min, 7 min, 15 min, 22 min, 30 min, 1 h, 3 h, 6 h, 12 h, and 24 h after training. Each value represents mean ± SEM (N = 9, 8, 9, 13, 10, 9, 11, 16, and 27 from left to right points). (D′) Enlarged display of 3 to 30 min memory performances in graph (D). P-values: <0.0001, <0.0001, <0.0001, 0.0475, and 0.4481; *significantly different from zero; unpaired two-tailed t test. (E) Water drinking after training but before testing significantly reduced humidity memory performance in water-deprived flies. Each value represents mean ± SEM (N = 13 for each bar). P = 0.0024; unpaired two-tailed t test. (F) *Ir93a* and *Ir40a* mutant flies fail to form humidity memory but *ppk28* mutant flies show normal humidity memory compared to wild-type flies (+/+). Each value represents mean ± SEM (N = 10, 11, 10, 11, 8, and 7 from left to right bars). P-values: <0.0001, 0.6241, 0.0636, 0.0004, and 0.9286; unpaired two-tailed t test. (G) Flies show the same odor avoidance for OCT and MCH in both high (98%) and low (30%) humidity environments. Each value represents mean ± SEM (N = 8, 8, 8, and 8 from left to right bars). P-values: 0.9322 and 0.9822; unpaired two-tailed t test.

**圖說中譯：** 圖 1：口渴果蠅形成濕度記憶。(A) 濕度記憶制約實驗示意。(B) 濕度記憶依賴口渴狀態（N = 18、20）。(C) *rut2080* 與 *dnc1* 突變株濕度記憶顯著低於野生型（N = 14、12、16；*P* = 0.0007、0.0004；非配對雙尾 t 檢定）。(D) 野生型單次訓練後於 3、7、15、22、30 分鐘與 1、3、6、12、24 小時之記憶曲線（圖說僅列 9 個 N 值：9、8、9、13、10、9、11、16、27）。(D′) 3 至 30 分鐘放大圖（*P* = <0.0001、<0.0001、<0.0001、0.0475、0.4481）。(E) 訓後測前喝水顯著降低濕度記憶（N = 13/組，*P* = 0.0024）。(F) *Ir40a* 與 *Ir93a* 無法形成濕度記憶，*ppk28* 正常（N = 10、11、10、11、8、7；*P* = <0.0001、0.6241、0.0636、0.0004、0.9286）。(G) 98% 與 30% 濕度下 OCT/MCH 氣味迴避無異（N = 8/組，*P* = 0.9322、0.9822）。

**解讀：**
1. **圖 1B 飽水組實呈強烈負向嫌惡記憶（柱高約 −37 至 −38）**：正文僅輕描淡寫稱「only thirsty flies can form a robust humidity memory and not water-sated flies」，卻忽略飽水組並非 0 而是約 −37 至 −38（下方誤差棒末端達約 −42；與口渴果蠅對高濕度趨近、飽水果蠅對高濕度厭惡之生理轉換相符），且此圖完全無統計檢定。
2. **圖 1D 時間點與 N 值少一個**：圖說列 10 個時間點（含 12 h），但僅列 9 個 N 值且圖面 x 軸僅繪製 9 個點（缺 12 h）。
3. **檢定法與方法節自相矛盾**：圖 1C（3 組）與 1F（6 組）違反方法節「三組以上用 ANOVA + Tukey」而使用未校正的雙尾 t 檢定；圖 1D′ 與 0 比較亦標為 `unpaired two-tailed t test` 而非單樣本 t 檢定。

#### 3.2 `Ir40a/Ir93a → VP1m+VP5 ilPN` 傳遞濕度訊號至蕈狀體（圖 2）

32 °C 阻斷 `VT40053-Gal4`（標 `VP2++ lvPN`＋`VP1m+VP5 ilPN`，N = 7、8、8，*P* = 0.0233；23 °C N = 8、8、9，*P* = 0.7752，圖 2A）或專標 `VP1m+VP5 ilPN` 的 `R24G07-Gal4`（N = 12、14、12，*P* = 0.0278；23 °C N = 8、8、7，*P* = 0.5439，圖 2B）均損害濕度記憶，而阻斷 `VP2++ lvPN`（`R22C06-Gal4`）無效（SI Fig. S2D）。光遺傳 `GtACR2` 顯示 `VP1m+VP5 ilPN` 在獲得期必需（*P* = 0.005）、提取期無顯著效應（*P* = 0.3974，N = 8/組，圖 2C）。以 `TrpA1` 活化 `VP1m+VP5 ilPN` 配氣味足以在口渴果蠅植入人工濕度記憶（N = 9/組，*P* = 0.0045），飽水無效（N = 16、12、11，*P* = 0.8542，圖 2D）。成蟲期在 `VP1m+VP5 ilPN` 敲降 ChAT 破壞濕度記憶（SI Fig. S2B，提示膽鹼性傳遞）。雙標記（圖 2E）與 `trans-Tango`（圖 2F）支持 `VP1m+VP5 ilPN` 位於 `Ir40a` 下游。

![Figure 2：VP1m+VP5 ilPN mALT 神經元為濕度記憶形成所必需且充分（CC BY-NC-ND 整頁原樣重製）](../../assets/lee2025-fig2.jpg)

<small>圖片出處：Lee, Chiang, Chao et al. *PNAS* 122(16): e2422028122 (2025)，Fig. 2。© 2025 the Author(s)，授權 CC BY-NC-ND 4.0（整頁原樣重製、未改作）；全文見 [PMC12036989](https://pmc.ncbi.nlm.nih.gov/articles/PMC12036989/)。</small>

> **原圖說節錄（Fig. 2）：** Humidity memory formation requires VP1m+VP5 ilPN mALT neurons. (A) Blocking synaptic output in mALT neurons (VP2++ lvPN and VP1m+VP5 ilPN) via *VT40053-Gal4* driven *UAS-shits* expression at 32 °C significantly impairs humidity memory. Each value represents mean ± SEM (N = 7, 8, and 8 from left to right bars). P = 0.0233; one-way ANOVA followed by Tukey's test. The humidity memory in *VT40053/shits* flies was normal at 23 °C (N = 8, 8, and 9; P = 0.7752). (B) Blocking synaptic output in mALT (VP1m+VP5 ilPN) neurons using *shits* significantly impairs humidity memory (N = 12, 14, and 12; P = 0.0278; at 23 °C N = 8, 8, and 7; P = 0.5439). (C) Silencing mALT (VP1m+VP5 ilPN) neural activity via the GtACR2 transgene with blue light irradiation during acquisition disrupts humidity memory (Left). Silencing during retrieval does not affect humidity memory (Right). N = 8 for each bar; P-values: 0.005 and 0.3974; one-way ANOVA followed by Tukey's test. (D) Temporal activation of mALT (VP1m+VP5 ilPN) neurons via TrpA1 transgene, simultaneously paired with odor, led to the formation of artificial humidity memory in thirsty flies (Left), but not in water-sated flies (Right). N = 9, 9, 9, 16, 12, and 11; P-values: 0.0045 and 0.8542. (E) Colocalization of mALT (VP1m+VP5 ilPN) and *Ir40a*-positive neurons in antenna lobes (*R24G07-LexA* green; *Ir40a-Gal4* red). Scale bar, 25 µm. (F) *Ir40a-Gal4* (green) and *trans-Tango* (red). Scale bar, 25 µm.

**圖說中譯：** 圖 2：濕度記憶形成需要 VP1m+VP5 ilPN mALT 神經元。(A–B) 32 °C 下以 `shits` 阻斷 `VT40053`（*P* = 0.0233）或 `R24G07`（*P* = 0.0278）顯著損害濕度記憶，23 °C 正常。(C) `GtACR2` 藍光沉默在獲得期損害（*P* = 0.005）、提取期無顯著效應（*P* = 0.3974）。(D) `TrpA1` 活化 `VP1m+VP5 ilPN` 配氣味在口渴組形成人工濕度記憶（*P* = 0.0045），飽水組無效（*P* = 0.8542）。(E) `R24G07-LexA`（綠）與 `Ir40a-Gal4`（紅）於嗅葉共定位。(F) `Ir40a-Gal4`（綠）之 `trans-Tango` 下游訊號（紅）標記 `VP1m+VP5 ilPN`。

**解讀：**
1. **圖 2E 正文與圖說顏色對調**：正文第 3 頁寫 `Ir40a-Gal4 driven UAS-mCD8::GFP`（綠）與 `R24G07-LexA driven LexAop-RFP`（紅），圖 2E 圖面標示與圖說皆為 `R24G07-LexA` 綠、`Ir40a-Gal4` 紅，正好相反；同頁正文亦將 `R24G07-Gal4` 誤植為 `R24G04-Gal4`。
2. **圖 2C 提取期陰性受相同藍光穿透限制**：作者在討論節（第 10 頁）自陳 `GtACR2` 藍光可能無法穿透 T 迷宮選擇點以解釋 γ 葉提取期陰性結果（SI Fig. S8），同一裝置限制理應同樣適用於圖 2C。
3. **阻斷並非完全歸零**：圖 2A–C 中，實驗組 PI 仍保留約 28–33（對照約 45–52），顯示 `VP1m+VP5 ilPN` 阻斷僅造成部分下降而非完全廢除。

#### 3.3 水記憶優先並主動抹除濕度記憶（圖 3）

由於單純濕度記憶即時分數顯著高於單純水記憶（SI Fig. S1E），同一氣味進行「濕度→水」或「水→濕度」合併訓練時，野生型分數顯著掉至水記憶水準（N = 7、8、8，*P* < 0.0001，圖 3B 左）；不能形成濕度記憶的 `Ir40a`（N = 7、9、8，*P* < 0.0001）與 `Ir93a`（N = 10、8、8，*P* < 0.0001）突變株在合併流程表現出與野生型相當的水記憶；不能形成水記憶的 `ppk28` 突變株三組皆維持高濕度記憶（N = 8/組，*P* = 0.5525，圖 3B 右）。以兩種氣味（OCT、MCH）分別配水與配濕度時，果蠅二選一偏向配水氣味（N = 7、8，圖 3C，未附 *P* 值）；各自對第三氣味苯甲醛（BEN）測試時，僅對配水氣味保持顯著偏好，配濕度氣味偏好歸零（兩次互換 *P* = 0.0014、0.0006，N = 10、10、8、8，圖 3D）。

![Figure 3：水記憶同時以順向與逆向干擾壓倒並抹除濕度記憶（CC BY-NC-ND 整頁原樣重製）](../../assets/lee2025-fig3.jpg)

<small>圖片出處：Lee, Chiang, Chao et al. *PNAS* 122(16): e2422028122 (2025)，Fig. 3。© 2025 the Author(s)，授權 CC BY-NC-ND 4.0（整頁原樣重製、未改作）；全文見 [PMC12036989](https://pmc.ncbi.nlm.nih.gov/articles/PMC12036989/)。</small>

> **原圖說節錄（Fig. 3）：** Water memory concurrently inhibits humidity memory. (A) Schematic diagram of different training protocols. (B) Training flies with CS+ odor paired separately with water and humidity results in significantly reduced memory performance (Left, green and red bars) as compared to CS+ odor paired with humidity alone (Left, white bar). *Ir40a* and *Ir93a* mutants exhibit significant memory performance in combined groups; *ppk28* mutants show no change across all three protocols. N = 7, 8, 8, 7, 9, 8, 10, 8, 8, 8, 8, and 8; P-values: < 0.0001, < 0.0001, < 0.0001, and 0.5525; one-way ANOVA followed by Tukey's test. (C) Training flies with different odors (OCT or MCH) paired with water and humidity separately causes flies to approach the water-paired odor (N = 7 and 8). (D) Formation of water memory causes forgetting of humidity memory (trial 1: OCT+humidity, MCH+water; trial 2: reversed; tested vs. BEN). N = 10, 10, 8, and 8; P-values: 0.0014 and 0.0006; unpaired two-tailed t test.

**圖說中譯：** 圖 3：水記憶同時抑制濕度記憶。(A) 三種訓練流程示意。(B) 同氣味合併訓練（濕→水或水→濕）使野生型記憶分數顯著低於僅濕度訓練（*P* < 0.0001）；*Ir40a*、*Ir93a* 突變株在合併流程呈現水記憶（皆 *P* < 0.0001）；*ppk28* 三組無異（*P* = 0.5525）。(C) 雙氣味分別配水與配濕度，果蠅直接選配水氣味（N = 7、8）。(D) 分別對中性氣味 BEN 測試顯示僅保留水記憶、濕度記憶消失（*P* = 0.0014、0.0006）。

**解讀：**
1. **圖 3D 是區分「抹除」與「競爭蓋過」的關鍵**：若僅看圖 3B 與 3C，無法排除濕度記憶只是在選擇點上被水記憶壓過；圖 3D 改用第三氣味 BEN 分別單獨檢驗，確認配濕度氣味對 BEN 的 PI 實已歸零（約 0 至 +2），證據力最強。

#### 3.4 PAM-γ4 自發慢振盪驅動濕度記憶主動遺忘（圖 4）

訓練後於 32 °C 連續阻斷 3 小時再測，僅多數 PAM（`DDC-Gal4`，*P* = 0.0002）與專一 PAM-γ4（`MB312B-Gal4`，*P* = 0.0002）將濕度記憶延長至 3 小時，其餘 8 條（含 `TH-Gal4`、`MB299B`、`MB063B`、`MB209B`、`VT8167`、`MB056B`、`MB441B`、`MB313C`）皆無效（*P* = 0.2048–0.9783，圖 4A）。反之，在涵蓋訓練與訓後 3 分鐘的 32 °C 時段以 `TrpA1` 活化 `DDC`（*P* < 0.0001）、`R48B04`（*P* < 0.0001）或 `MB312B`（*P* = 0.0073），隨即降回 23 °C 測試即顯著削弱濕度記憶，活化 PAM-β′1（`VT8167`）無效（*P* = 0.4679，圖 4B）。活體鈣成像顯示 PAM-γ4 對喝水強烈反應、對濕度無反應（N = 9、7，未附 *P* 值，圖 4C），但在氣味—濕度配對訓練後 0–30 分鐘，自發慢鈣振盪頻率顯著高於未訓練、非配對與 30–60／60–90 分鐘組（*P* = 0.0015，N = 10、13、11、11、6，圖 4D–E）；振幅整體顯著（*P* = 0.0022，N = 10、13、11、11、10，圖 4F），但圖面顯示 0–30 分鐘與 30–60 分鐘皆有 `*` 且兩者之間為 `ns`。

![Figure 4：PAM-γ4 活性與配對後自發慢鈣振盪誘導濕度記憶遺忘（CC BY-NC-ND 整頁原樣重製）](../../assets/lee2025-fig4.jpg)

<small>圖片出處：Lee, Chiang, Chao et al. *PNAS* 122(16): e2422028122 (2025)，Fig. 4。© 2025 the Author(s)，授權 CC BY-NC-ND 4.0（整頁原樣重製、未改作）；全文見 [PMC12036989](https://pmc.ncbi.nlm.nih.gov/articles/PMC12036989/)。</small>

> **原圖說節錄（Fig. 4）：** PAM-γ4 neural activity induces humidity memory forgetting. (A) Flies were trained for odor paired with humidity and tested at 3 h after training. Inhibiting neurotransmission in majority of PAM (*DDC-Gal4*) or PAM-γ4 (*MB312B-Gal4*) by *shits* significantly prolongs humidity memory. N = 89, 10, 10, 9, 8, 9, 8, 9, 8, 12, 10, 7, 8, 8, 9, 10, 10, 11, 13, 11, and 11; P-values: 0.0002, 0.5188, 0.5509, 0.9783, 0.3029, 0.3394, 0.2048, 0.5928, 0.0002, and 0.6502; one-way ANOVA + Tukey. (B) Artificial activation of PAM (*DDC*), PAM-β′2,γ4,γ5 (*R48B04*), or PAM-γ4 (*MB312B*) by TrpA1 significantly reduced humidity memory; PAM-β′1 (*VT8167*) had no effect. N = 29, 9, 10, 7, 7, 8, 8, 12, and 12; P-values: <0.0001, 0.4679, <0.0001, and 0.0073. (C) Live calcium imaging shows PAM-γ4 responds to water (Top, N = 9) but not humidity (Bottom, N = 7). (D) Increased slow calcium oscillations in PAM-γ4 after paired training (0–30 min). (E) Frequency quantification (N = 10, 13, 11, 11, and 6; P = 0.0015). (F) Amplitude quantification (N = 10, 13, 11, 11, and 10; P = 0.0022).

**圖說中譯：** 圖 4：PAM-γ4 神經活性誘導濕度記憶遺忘。(A) 訓練後 3 小時內阻斷 `DDC` 或 `MB312B`（PAM-γ4）顯著延長濕度記憶至 3 小時。(B) 以 `TrpA1` 活化 `DDC`、`R48B04` 或 `MB312B` 顯著削弱濕度記憶，`VT8167` 無效。(C) PAM-γ4 對喝水有反應、對濕度無反應。(D–F) 氣味—濕度配對訓練後 PAM-γ4 自發慢鈣振盪之頻率（*P* = 0.0015）與振幅（*P* = 0.0022）量化。

**解讀：**
1. **圖 4A 圖說 *P* 值順序與圖面顛倒**：圖面第 1 條 Gal4 為 `TH-Gal4`（無 `*`）、第 2 條為 `DDC-Gal4`（有 `*`），圖說卻將 `0.0002` 排在第 1 位、`0.5188` 排在第 2 位。
2. **圖 4F 振幅並未在 30 分鐘後立刻回落**：圖面上 `0–30 min` 與 `30–60 min` 兩組間標示 `ns` 且 `30–60 min` 亦標 `*`，與正文「0–30 min 頻率與振幅皆高於其餘各組」的籠統寫法不符；且圖 4E 與 4F 的第 5 組（60–90 min）樣本數不同（N = 6 vs N = 10），正文未解釋為何減少 4 筆。

#### 3.5 γ 葉與 Dop2R 介導濕度記憶的形成與遺忘（圖 5）

32 °C 阻斷 γ 葉（`5HT1B-Gal4`，N = 8、11、8，*P* < 0.0001；23 °C N = 8/組，*P* = 0.3240，圖 5A）或 γ dorsal（`MB607B`、`R33G04`）／γ main（`R64C08`、`MB108B`）次群（4 條品系皆 *P* < 0.0001 至 0.0004，圖 5B）均破壞濕度記憶。在 γ 葉恆溫 23 °C 下敲降 `rut` 亦破壞濕度記憶（N = 9、11、12，*P* < 0.0001，圖 5G，未搭 `Gal80ts`）。以 `tub-Gal80ts` 於成蟲期專一在 γ 葉敲降四種多巴胺受體時，敲降 `Dop1R1`（N = 8/組，*P* = 0.9928）、`DopEcR`（N = 10、10、9，*P* = 0.7401）與 `Dop1R2`（N = 13、12、8，*P* = 0.2772）於 3 小時測試皆無效（圖 5C–E），唯獨敲降 `Dop2R` 將濕度記憶顯著延長至 3 小時（30 °C 誘導 N = 21、14、18，*P* < 0.0001；18 °C 未誘導對照 N = 9、9、8，*P* = 0.6097，圖 5F）。

![Figure 5：γ 葉與 Dop2R 分別負責濕度記憶的形成（rut）與主動遺忘（Dop2R）（CC BY-NC-ND 整頁原樣重製）](../../assets/lee2025-fig5.jpg)

<small>圖片出處：Lee, Chiang, Chao et al. *PNAS* 122(16): e2422028122 (2025)，Fig. 5。© 2025 the Author(s)，授權 CC BY-NC-ND 4.0（整頁原樣重製、未改作）；全文見 [PMC12036989](https://pmc.ncbi.nlm.nih.gov/articles/PMC12036989/)。</small>

> **原圖說節錄（Fig. 5）：** Dop2R in γ MBn is critical for humidity memory forgetting. (A) Inhibiting synaptic output in γ MBn using *shits* significantly decreased humidity memory (Right) [圖面實為 Left]. N = 8, 11, and 8; P < 0.0001. Permissive temperature (23 °C) control (Left) [圖面實為 Right]. N = 8, 8, and 8; P = 0.3240. (B) Blocking synaptic output in γ dorsal and γ main MBn subsets impaired humidity memory (N = 35, 9, 9, 9, 11, 8, 8, 8, and 8; P-values: <0.0001, 0.0004, <0.0001, and <0.0001). (C–E) Adult-stage-specific knockdown of *Dop1R1*, *DopEcR*, and *Dop1R2* in γ do not affect humidity memory (N = 8, 8, 8; 10, 10, 9; 13, 12, 8; P = 0.9928, 0.7401, 0.2772). (F) Adult-stage-specific knockdown of *Dop2R* in γ extended humidity memory to 3 h after training (N = 21, 14, and 18 for Left, P < 0.0001; N = 9, 9, and 8 for Left [實為 Right], P = 0.6097). (G) Genetic knockdown of *rut* in γ MBn significantly disrupted humidity memory (N = 9, 11, and 12; P < 0.0001).

**圖說中譯：** 圖 5：γ MBn 的 Dop2R 對濕度記憶遺忘至關重要。(A) `shits` 阻斷 γ 葉顯著降低濕度記憶（32 °C *P* < 0.0001；23 °C *P* = 0.3240；原圖說左右寫反）。(B) 阻斷 γ dorsal 與 γ main 均受損。(C–E) 成蟲期敲降 `Dop1R1`、`DopEcR`、`Dop1R2` 均無效。(F) 成蟲期敲降 `Dop2R` 將濕度記憶延長至 3 小時（*P* < 0.0001；18 °C 對照 *P* = 0.6097）。(G) 敲降 γ 葉 `rut` 破壞濕度記憶（*P* < 0.0001）。

**解讀：**
1. **圖 5A 與 5F 兩處圖說筆誤**：圖 5A 左側才是 32 °C 實驗組、右側才是 23 °C 對照組，原圖說把 Left 與 Right 寫反；圖 5F 兩組 N 值皆誤印 `for Left`（第二組對應右側 18 °C）。
2. **圖 5G 的 `rut` 敲降未使用 `tub-Gal80ts`**：圖面標示 `5HT1B/rutRNAi` 且全程 23 °C，因此無法完全排除發育期敲降 `rut` 的效應。

#### 3.6 活體鈣成像與多巴胺感測器確認 `VP1m+VP5 → γ 葉` 與 `PAM-γ4` 多巴胺釋放（圖 6）

活體共軛焦鈣成像（`VT44966-LexA > GCaMP7s`）顯示 γ 葉對 98% 高濕度空氣呈明顯鈣上升，以 `R24G07-Gal4 > Kir2.1` 沉默 `VP1m+VP5 ilPN` 可完全消除該反應（N = 8、10，*P* = 0.0005，圖 6A）。以 `GRAB(DA2m)` 在固定活體果蠅進行氣味—濕度配對與非配對訓練後記錄，配對組在 γ4 區室（`5HT1B; VT44966 > DA2m`，N = 10、8，*P* < 0.0001，圖 6C）與 PAM-γ4 軸突（`MB312B > DA2m`，N = 11、9，*P* = 0.0163，圖 6D）的多巴胺訊號均顯著高於非配對組。

![Figure 6：活體成像證實 mALT 傳遞濕度訊號至 γ 葉且配對訓練後 γ4 區室多巴胺訊號上升（CC BY-NC-ND 整頁原樣重製）](../../assets/lee2025-fig6.jpg)

<small>圖片出處：Lee, Chiang, Chao et al. *PNAS* 122(16): e2422028122 (2025)，Fig. 6。© 2025 the Author(s)，授權 CC BY-NC-ND 4.0（整頁原樣重製、未改作）；全文見 [PMC12036989](https://pmc.ncbi.nlm.nih.gov/articles/PMC12036989/)。</small>

> **原圖說節錄（Fig. 6）：** mALT neurons convey humidity signals and PAM-γ4 neurons convey forgetting signals to γ MBn for humidity memory process. (A) Live calcium brain imaging shows γ lobe is responsive to humidity stimulus; Kir2.1 inhibition of mALT disrupted the GCaMP7 response (N = 8 and 10; P = 0.0005; unpaired two-tailed t test). (B) DA2m schematic for paired vs. unpaired training. (C) DA2m fluorescence changes in γ4 compartment of MB γ lobe (N = 10 and 8; P < 0.0001). (D) DA2m fluorescence changes in PAM-γ4 axons (N = 11 and 9; P = 0.0163).

**圖說中譯：** 圖 6：mALT 傳遞濕度訊號且 PAM-γ4 傳遞遺忘訊號至 γ MBn。(A) γ 葉對濕度有鈣反應，Kir2.1 沉默 mALT 消除反應（N = 8、10，*P* = 0.0005）。(B) DA2m 配對與非配對訓練成像示意。(C) 配對訓練後 γ4 區室 DA2m 訊號顯著升高（N = 10、8，*P* < 0.0001）。(D) PAM-γ4 軸突 DA2m 訊號顯著升高（N = 11、9，*P* = 0.0163）。

**解讀：**
1. **圖 6D 的軸突自發/自分泌 DA2m 訊號**：將多巴胺感測器表現於釋放端（`MB312B > DA2m`）量到的是 PAM-γ4 軸突膜周邊細胞外多巴胺上升，與圖 6C 表現於突觸後 γ KC 的訊號方向一致，互為佐證。

#### 3.7 阻斷 PAM-γ4、突變 `ppk28` 或缺失 `Dop2R` 可保護濕度記憶免受水記憶抹除（圖 7、圖 8）

當口渴果蠅接受氣味同時或先後與濕度及水配對時，阻斷 PAM（`DDC > shits`，32 °C *P* = 0.0026；23 °C *P* = 0.7532，N = 9/組，圖 7A）、專一阻斷 PAM-γ4（先後訓練 32 °C *P* = 0.0103，N = 14/組，圖 7C；23 °C *P* = 0.9982，N = 9/組，圖 7D；同時訓練 32 °C *P* < 0.0001、23 °C *P* = 0.5072，N = 9、9、9、8、8、8，圖 7E）、`ppk28` 突變株（N = 12/組，*P* = 0.0051，圖 7B）以及 `Dop2R−/−` 突變株（N = 10/組，*P* = 0.0002，圖 7F）均維持較高的濕度記憶分數；在 `Dop2R−/−` 背景下改用 `VT44966-Gal4` 於 γ 葉補回 `Dop2R`（`Dop2R−/−; VT44966/UAS-Dop2R`）則恢復水記憶對濕度記憶的抑制（圖 7F）。圖 8 總結兩階段模型：濕度記憶由 `Ir40a/Ir93a → VP1m+VP5 ilPN → γ MBn` 建立；喝水時 `PAM-γ4` 強烈活化，經 `Dop1R1` 寫入水記憶並經 `Dop2R` 抹除濕度記憶；未喝水時配對後 `PAM-γ4` 自發慢振盪在 30 分鐘內經 `Dop2R` 清除濕度記憶。

![Figure 7：抑制 PAM-γ4、突變 ppk28 或缺失 Dop2R 可保護濕度記憶免受水記憶抹除（CC BY-NC-ND 整頁原樣重製）](../../assets/lee2025-fig7.jpg)

<small>圖片出處：Lee, Chiang, Chao et al. *PNAS* 122(16): e2422028122 (2025)，Fig. 7。© 2025 the Author(s)，授權 CC BY-NC-ND 4.0（整頁原樣重製、未改作）；全文見 [PMC12036989](https://pmc.ncbi.nlm.nih.gov/articles/PMC12036989/)。</small>

> **原圖說節錄（Fig. 7）：** Inhibiting synaptic output from PAM-γ4 neurons protects humidity memory from being inhibited by water memory. (A) Simultaneous water + humidity conditioning with *DDC/shits* at 32 °C (P = 0.0026) and 23 °C (P = 0.7532), N = 9 each. (B) *ppk28* mutant vs. +/+ under simultaneous conditioning (N = 12 each, P = 0.0051). (C–D) Sequential humidity then water conditioning with *MB312B/shits* at 32 °C (N = 14 each, P = 0.0103) and 23 °C (N = 9 each, P = 0.9982). (E) Simultaneous conditioning with *MB312B/shits* at 32 °C and 23 °C (N = 9, 9, 9, 8, 8, 8; P < 0.0001 and 0.5072). (F) *Dop2R−/−; UAS-Dop2R* vs. +/+ vs. *Dop2R−/−; VT44966/UAS-Dop2R* rescue (N = 10 each, P = 0.0002).

**圖說中譯：** 圖 7：抑制 PAM-γ4 突觸輸出可保護濕度記憶不受水記憶抑制。(A) 同時訓練下 32 °C 阻斷 `DDC` 顯著提升保留之濕度記憶（*P* = 0.0026；23 °C *P* = 0.7532）。(B) `ppk28` 突變株同呈較高分數（*P* = 0.0051）。(C–E) 先後或同時訓練下 32 °C 阻斷 `MB312B`（PAM-γ4）皆顯著提升記憶，23 °C 無異。(F) `Dop2R−/−` 突變株免受壓抑，於 γ 葉補回 `Dop2R`（`VT44966/UAS-Dop2R`）恢復壓抑（*P* = 0.0002）。

**解讀：**
1. **圖 7F 換用 γ 葉驅動品系且缺單獨驅動對照**：圖 5 全程使用 `5HT1B-Gal4`，圖 7F 補回則換用 `VT44966-Gal4`（圖 6A/6C 亦用 `VT44966`），主檔未說明兩者表現範圍差異；且圖 7F 僅比較 `+/+`、`Dop2R−/−; UAS-Dop2R` 與 `Dop2R−/−; VT44966/UAS-Dop2R`，未附 `Dop2R−/−; VT44966/+` 對照組（原文將補回組稱為 `overexpression`）。

![Figure 8：口渴果蠅濕度記憶形成、水記憶覆寫與 30 分鐘自然遺忘模型（CC BY-NC-ND 整頁原樣重製）](../../assets/lee2025-fig8.jpg)

<small>圖片出處：Lee, Chiang, Chao et al. *PNAS* 122(16): e2422028122 (2025)，Fig. 8。© 2025 the Author(s)，授權 CC BY-NC-ND 4.0（整頁原樣重製、未改作）；全文見 [PMC12036989](https://pmc.ncbi.nlm.nih.gov/articles/PMC12036989/)。</small>

> **原圖說節錄（Fig. 8）：** A model of humidity memory formation and forgetting in thirsty *Drosophila*. (A) Humidity memory formed via ORN + Ir40a/Ir93a/HSN → VP1m+VP5 ilPN → γ MBn. (B) Water consumption strongly activates PAM-γ4, inducing water memory via Dop1R1 and inhibiting humidity memory via Dop2R. (C) If no water is found within 30 min, increased PAM-γ4 oscillations erase humidity memory via Dop2R.

**圖說中譯：** 圖 8：口渴果蠅濕度記憶形成與遺忘模型。(A) 氣味與濕度經 ORN 與 Ir40a/Ir93a → VP1m+VP5 ilPN 匯聚於 γ MBn 形成濕度記憶。(B) 喝水強烈活化 PAM-γ4，經 Dop1R1 寫入水記憶並經 Dop2R 抑制濕度記憶。(C) 若 30 分鐘內未找到水，PAM-γ4 振盪經 Dop2R 抹除濕度記憶。

**解讀：**
1. **模型依賴跨物種受體親和力外推**：圖 8B 與 8C 區分高量／低量多巴胺分別活化 `Dop1R1+Dop2R` 與僅活化 `Dop2R`，係引用大鼠與人類細胞株數據（24–67 倍親和力差），非果蠅實測。

### 四、討論

1. **同一 DAN 區室的受體雙工切換**：本篇在 [[s-lin-2014-water-reward-thirsty-drosophila]] 確立 `PAM-γ4 → Dop1R1` 寫入水記憶的基礎上，疊加上 `PAM-γ4 → Dop2R` 抹除濕度記憶的功能，提供一種不需額外迴路的記憶覆寫節能機制。
2. **無多巴胺參與的 `rut` 依賴學習**：阻斷 PAM、PPL1、PPL2ab 均不影響濕度記憶獲得（SI Fig. S3），但 γ 葉 `rut` 敲降完全破壞濕度記憶（圖 5G）。由於傳統模型中 `rutabaga` 需同時接收鈣（CS）與 GPCR 訊號（多巴胺 US），而 `VP1m+VP5 ilPN` 為膽鹼性，濕度記憶究竟透過何種 GPCR／第二信使在 γ KC 啟動 `rut`，作者自陳尚待釐清。

### 五、問題與限制

1. **受體親和力差異未於果蠅實測**：核心模型「低量多巴胺優先啟動 Dop2R、高量才啟動 Dop1R1」引用哺乳動物數據（24–67 倍），未測果蠅受體。
2. **補充資料（SI Appendix 與 Movie S1）未取得**：主檔幾乎所有詳細方法參數與補充圖 S1–S10 皆缺漏（含 PI 公式、品系基因型表、SI Fig. S3 的 DAN 陰性篩檢）。
3. **藍光穿透與溫度切換干擾限制**：作者自陳 `GtACR2` 藍光可能無法完全穿透 T 迷宮選擇點（限制同時適用圖 2C 與 SI Fig. S8）；亦自陳 `Ir40a/Ir93a` 與 mALT 同時傳遞溫度訊號，為何 23 °C ↔ 32 °C 切換未干擾濕度記憶仍不清楚。
4. **單因子 ANOVA 圖說多僅報單一整體 *P* 值，且部分圖缺統計檢定**：圖 2、4、5、7 未逐一列明對兩組遺傳對照各自的事後 *P* 值；圖 1B、3C、4C 無統計檢定。
5. **（本庫稽核）單篇自身不一致 11 項**：(1) 圖 5A 圖說將 32 °C 與 23 °C 左右寫反；(2) 圖 5F 圖說兩段皆誤印 `for Left`；(3) 圖 1D 圖說列 10 時間點（含 12 h）但僅 9 個 N 與 9 個點；(4) 圖 4A 圖說 *P* 值前兩位（`0.0002`、`0.5188`）與圖面 `TH`/`DDC` 順序顛倒；(5) 圖 2E 正文與圖說綠／紅標記對調；(6) 正文稱圖 4F 振幅 0–30 min 高於他組，但圖面 0–30 與 30–60 min 標 `ns` 且後者亦有 `*`（且第 5 組 N 在 4E/4F 分為 6 與 10）；(7) 方法節稱 ≥3 組用 ANOVA，圖 1C（3 組）與 1F（6 組）卻用雙尾 t 檢定，圖 1D′ 與 0 比較亦標雙樣本 t 檢定；(8) 正文第 6 頁誤寫 PAM-γ4「negatively regulates forgetting」（方向反了）；(9) 引言第 2 頁將 `Dop2R` 誤植為 `DopR2`；(10) 正文第 3 頁將 `R24G07-Gal4` 誤植為 `R24G04-Gal4`；(11) 討論第 10 頁將 `Ir68a` 誤植為 `IR86a`。

### 六、未來

**論文自陳的方向：** 釐清 `VP1m+VP5 ilPN` 膽鹼性濕度輸入如何在 γ KC 內與氣味訊號整合啟動 `rutabaga`、驗證果蠅 `Dop1R1` 與 `Dop2R` 對多巴胺的親和力差異，以及解析不同記憶之間提取優先權的完整迴路機制。

**本庫關注的後續：** 本篇直接延伸 [[s-lin-2014-water-reward-thirsty-drosophila]] 的 `PAM-γ4` 水獎賞路徑與 [[c-active-forgetting]]；未來可與 [[s-ullah-2025-contradictory-memory]]（相反價性記憶競爭）及 [[s-warnecke-2026-us-re-exposure-devaluation]]（US 再暴露貶值）並排於 [[t-memory-updating]] 討論「同價性高優先獎賞如何覆寫舊記憶」。

**尚未被回答的：** (1) 在不經過多巴胺的情況下，何種受體在 γ KC 促成濕度訊號啟動 `rutabaga`？(2) 圖 1B 飽水果蠅的強烈負向分數（柱高約 −37 至 −38）是否為獨立的「高濕嫌惡記憶」？(3) 配對訓練後是什麼上游回饋訊號觸發 `PAM-γ4` 在 0–30 分鐘增強慢速鈣振盪？

---

## 相關

- 主題：[[t-memory-updating]]、[[t-dopamine-to-plasticity]]
- 概念：[[c-active-forgetting]]、[[c-mb-compartment]]、[[c-appetitive-memory]]、[[c-performance-index]]
- 實體：[[e-dopamine-receptor]]、[[e-r48b04-gal4]]、[[e-rutabaga]]、[[e-dunce]]、[[e-shibire-ts]]、[[e-dtrpa1]]、[[e-gal80ts]]、[[e-kir2-1]]、[[e-t-maze]]、[[e-gcamp]]
- 來源：[[s-lin-2014-water-reward-thirsty-drosophila]]、[[s-huetteroth-2015-sweet-nutrient-pam]]、[[s-yamagata-2015-distinct-reward-dans]]、[[s-ullah-2025-contradictory-memory]]、[[s-warnecke-2026-us-re-exposure-devaluation]]
- 待開頁面：`e-ppk28`（與 [[s-lin-2014-water-reward-thirsty-drosophila]] 湊到兩篇，排入週日門檻回查）、`e-mb312b`、`e-grab-da2m`

---

## 出處

- Lee WP, Chiang MH, Chao YP, Wang YF, Chen YL, Lin YC, Jenq SY, Lu JW, Fu TF, Liang JY, Yang KC, Chang LY, Wu T, Wu CL. (2025). Dynamics of two distinct memory interactions during water seeking in *Drosophila*. *Proceedings of the National Academy of Sciences of the United States of America*, 122(16), e2422028122. https://doi.org/10.1073/pnas.2422028122 （免費全文：[PMC12036989](https://pmc.ncbi.nlm.nih.gov/articles/PMC12036989/)）
- 圖片版權聲明：本頁 8 張圖依原論文 CC BY-NC-ND 4.0 授權整頁原樣重製（未裁切分格、未改色、未加標註）。
