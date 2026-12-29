---
title: KC 上的多巴胺受體（dopamine receptors DopR1／DopR2）
created: 2026-10-25
updated: 2026-12-30
tags: [entity, active, mb-learning]
confidence: medium
---

# KC 上的多巴胺受體（dopamine receptors DopR1／DopR2）


**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body）**：果蠅腦中把氣味和好壞經驗連起來的構造。代表氣味的 Kenyon 細胞（KC）把軸突成束排成幾條「葉」（α、α′、β、β′、γ），每條葉沿長度切成一格一格的「區室」（例如 γ1pedc、γ2、α1）；細胞以所在區室命名。見 [[e-mushroom-body]]、[[c-mb-compartment]]。
- **DAN、PAM、PPL1**：多巴胺神經元（dopaminergic neuron）送出代表懲罰或獎賞的多巴胺；PAM 群多傳遞獎賞，PPL1 群（Handler 2019 寫作 PPL）多傳遞懲罰。
- **MBON**：蕈狀體輸出神經元，接收 KC 的訊號、推動果蠅靠近或走開；學習改變的是 KC→MBON 突觸的強弱。
- **CS+／CS−、順向／逆向**：訓練時配了糖、電擊或 DAN 活化的氣味（CS+），與沒配的對照氣味（CS−）。順向配對＝氣味先、多巴胺後；逆向配對＝多巴胺先、氣味後。
- **PI（表現指數）、LI（學習指數）**：行為分數。一群果蠅在兩種氣味間選擇，換算成一個數；多數篇落在 −1 到 +1（Hige 2015 的刻度不同），0＝沒有偏好，正負號的意思各篇不同（見 [[c-performance-index]]）。
- **消退、再鞏固**：學會後再聞 CS+ 卻沒有糖或電擊，學到的反應減弱，叫消退（[[c-memory-extinction]]）；記憶被叫出來後暫時變得不穩定、再重新存好，叫再鞏固（[[c-memory-consolidation]]）。
- **驅動品系**：讓外加基因只在選定神經元表現的果蠅品系。GAL4 與 LexA 是兩套互不干擾的開關；split-GAL4 把 GAL4 拆成兩半（AD 與 DBD），兩半都在的細胞才有作用（[[e-split-gal4]]）。基因型寫「X/+」表示只帶一個品系的對照組。
- **活化與阻斷工具**：CsChrimson 照紅光讓神經元放電（[[e-cschrimson]]）；P2X2 遇到 ATP 讓神經元放電（[[e-p2x2]]）；shibire^ts1（shi）升溫時暫時關掉神經元的輸出（[[e-shibire-ts]]），全程維持低溫的「允許溫度對照」用來排除品系本身的效果。
- **讀數與製備**：ΔF/F0＝螢光相對刺激前基線的變化比例（0.5＝亮了 50%），以遇鈣變亮的 GCaMP 量神經元活動（[[e-gcamp]]）；離體＝把腦取出泡在養液裡做實驗（[[c-ex-vivo-explant]]），活體＝活果蠅固定後打開頭殼看。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值；「text.txt 第 N 行」＝本庫保存的論文全文文字檔的行號；「該頁」指表格同一列的來源頁。

## 是什麼

多巴胺神經元（[[e-dopaminergic-neuron]]，DAN）放出的多巴胺，要被細胞表面的「受體」接住，才會在細胞裡引起變化。本庫談的是 [[e-kenyon-cell]]（KC，蕈狀體裡代表氣味的神經元）上的兩種受體：**DopR1** 與 **DopR2**。依 Handler 2019，DopR1 偏好接上刺激 cAMP 生成的路徑（Gαs），DopR2 偏好接上讓內質網（細胞內存鈣的小倉庫）放出鈣的路徑（Gαq）；該篇引用的文獻與所用抗體把 DopR2 稱為 DAMB，DopR1 的基因名寫作 Dop1R。Ichinose 2015 稱 DopR1 為「D1 類」受體。研究者用兩種方法拿掉受體：**突變**（整隻果蠅的該基因失效，例如 DopR1−/−、*dumb²*）與 **RNAi**（只在選定的細胞裡降低該基因的表現，通常降不到零）。

## 版本與規模（本庫用到的操作）

| 來源 | 操作 | 範圍 |
|---|---|---|
| Cohn 2015 | DopR1、DopR2 突變；DopR1/DopR2 雙突變；另有多巴胺回收轉運子 DAT 突變；只在 γ KC 以 RNAi 降低 DopR2 | 突變為全身；RNAi 限 γ KC |
| Handler 2019 | DopR1−/−、DopR2−/−（基因型表寫 DopR1null、DopR2attP） | 全身 |
| Kaldun 2025 | **條件式剔除**（CRISPR-Cas9 把 Dop1R2 的兩個共同編碼外顯子加上 FRT 與 3×HA 標籤，再以 UAS-FLP 切掉；那兩段含全部七個跨膜結構域，三個轉錄本一起失效） | 由 GAL4 決定：OK107（全蕈狀體）、5HTR1B（γ 葉）、c739（α/β 葉）、c305a（α′/β′ 葉）、elav（泛神經元，只用於補充實驗） |
| Ichinose 2015 | 以 c739、MB008B 在 α/β KC，或以 MB310C、MB323B 在 MBON-α1 用 RNAi 降低 DopR1；在 *dumb²*（DopR1 失效的突變）背景下以 MB247 在 KC 補回 DopR1（救援） | RNAi 限選定細胞；降低程度未驗證 |
| Vogt 2014 | ***dumb²***（DopR 的 PiggyBac 無效突變，插入片段帶 UAS，見 [[e-dumb2]]）；以 [[e-mb247-gal4]] 在 KC 中驅動 DopR⁺ 救援 | 突變為全身性；救援限 MB247 涵蓋的 KC（正文只寫「in the KCs」，未說明涵蓋哪幾類） |

另：Aso 2016 討論中引 Crocker et al. 2016 說 KC 表現四種多巴胺受體，可能在各區室用法不同；Aso 2016 本身沒有操作受體，只是提到。[[s-gervasi-2010-pka-dynamics]] 也只是提到：它的模型（圖 8）只有「一個 D1 型受體」、沒有指名；討論中說 dDA1 與 DAMB 兩種受體都「正向偶聯到環化酶」、而且在各葉平均分布（PDF 第 11 頁）。這與 Handler 2019 的「DopR2（即 DAMB）偏好 Gαq、走內質網放鈣」不同。

**dDA1 就是本庫寫的 DopR1**（※ 推論，依據照搬 [[s-kaldun-2025-dop1r2-memory-phases]]：該篇把自己的 **Dop1R1** 註明別名 **Dumb**、並引 Kim et al. 2003 為來源文獻，而 Kim et al. 2003 的標題把同一個受體稱作 **dDA1／DmDOP1**；沒有任何一篇並列兩種寫法明文斷言兩者相同）。同理，**Kaldun 2025 的 Dop1R2 與 Handler 2019 的 DopR2、Damb／DAMB 是同一個受體**（※ 推論，依據同樣照搬該來源頁：兩篇寫的別名與所引文獻 Feng et al. 1996、Han et al. 1996 完全重疊，Handler 2019 用的還是 anti-DAMB 抗體；兩篇都沒有並列對方的寫法）。

## 庫內誰用了它

| 來源 | 量什麼 | 得到什麼 |
|---|---|---|
| [[s-cohn-2015-coordinated-neuromodulation]] | γ KC 突觸前末梢的鈣沿 γ 葉的分布（見 [[c-presynaptic-calcium]]） | DopR2 突變讓「γ2/γ3 強、γ4/γ5 弱」的樣式**倒過來**；γ KC 的 DopR2 RNAi 讓它**變平**（正文寫「similarly altered」）；DopR1 突變表型「較細微」、雙突變仍不對稱（補充圖，？待查） |
| [[s-handler-2019-dopamine-receptor-timing]] | 離體 γ4/γ5 的 KC 軸突 cAMP、內質網鈣；γ4 MBON 的突觸變化；行為 | DopR1−/− 的 cAMP 降到野生型約 27%；DopR1−/−（兩份 DopR1 基因都剔除）不再出現順向配對（KC 先、多巴胺後）的減弱，DopR2−/− 不再出現逆向配對（多巴胺先、KC 後）的增強；兩種突變的行為彈性都受損 |
| [[s-ichinose-2015-reward-recurrent-circuit]] | 24 小時糖獎賞記憶（LTM，見 [[c-memory-consolidation]]） | 在 α/β KC 降低 DopR1，LTM 約 0.13（c739）與約 0（MB008B），對照約 0.43–0.53；在 MBON-α1 降低則 n.s.；*dumb²* 救援組約 0.40、野生型約 0.57（圖判讀） |
| [[s-burke-2012-octopamine-dopamine-reward]] | 在 *dumb¹*（DopR 突變，全身）中以 dTrpA1 活化章魚胺神經元，看能不能造出人工的糖記憶 | 帶 *dumb¹* 的各組都形不成記憶（全部 p > 0.05），同圖非突變的 Tdc2-GAL4;uas-dTrpA1 對照 p < 0.001（n ≥ 8）。作者據此主張多巴胺系統在章魚胺的下游；本篇沒有做細胞專一的救援，「DopR 要在 KC 上」是引 Kim et al. 2007 |
| [[s-vogt-2014-shared-visual-olfactory-circuits]] | **顏色**制約的欲求與嫌惡記憶（立即測） | *dumb²* 兩種顏色記憶皆近零（+0.22／−0.21 → −0.01／−0.01）；KC 中補回 DopR⁺ 後，**嫌惡回復到約 97%、欲求只回到約 58%**（本庫計算；論文只寫 restores both forms，且只檢定「突變 vs 救援」）。關鍵對照：*dumb²* 與救援組的天生電擊迴避**都**異常（表 1），但救援組記憶回復，因此記憶缺陷不是感覺缺陷 |
| [[s-kaldun-2025-dop1r2-memory-phases]] | 嫌惡（電擊）與獎賞（糖）制約後 0、2、24 小時的學習指數，四種剔除範圍 | 剔除 Dop1R2（即 DopR2）**不影響當場測的記憶**（八格全部 ns）；2 與 24 小時的記憶在 α/β 與 α′/β′ 葉受損、γ 葉不受影響。剔除組相對於三組對照平均的殘存比例：2 小時嫌惡 15–21%、2 小時獎賞 53–59%、24 小時兩種訓練 12–25%（※ 從圖判讀，本庫計算） |
| [[s-takemura-2017-alpha-lobe-connectome]] | 在 TTX＋MEC 下灌入 D1 型拮抗劑 SCH 23390（100 µM），看 PAM-α1→MBON-α1 的慢速去極化 | 反應大幅但不完全縮小（約降到三成，※ 從圖判讀）；作者據此說 DAN→MBON 主要經多巴胺受體，並引 Crocker 2016 的 MBON 受體表現 |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | 在 **DPM 神經元**（不是 KC）上做：Dop1R1-GAL4／Dop1R2-GAL4／DopEcR-GAL4／Dop2R-GAL4 雙標記；以 RNAi 分別敲低 Dop1R1、Dop1R2，量 EPAC（cAMP）、GCaMP（鈣）、睡眠與記憶 | DPM 表現 Dop1R1 與 Dop1R2，測不到 DopEcR 與 Dop2R。敲低 Dop1R1 使多巴胺引起的 cAMP 上升變小（`*`），敲低 Dop1R2 只有相反趨勢（與對照之間未標比較）。**敲低任一個都沒有消除多巴胺引起的鈣下降**。行為：Dop1R1 敲低使白天睡眠減少、P(wake) 上升（段數不變）且 24 h 記憶受損；Dop1R2 敲低對睡眠毫無影響、24 h 記憶同樣受損。兩者的 2 分鐘記憶都正常。**但要注意：cAMP 成像由 `VT046004-GAL4` 驅動、睡眠與記憶由 `VT064246` 驅動，論文沒有說明 VT046004 標到的是不是 DPM；鈣成像那一組的品系論文沒有寫（皆 `？待查`）。****這是本庫第一筆指認蕈狀體內在神經元（而非 KC）上多巴胺受體型別的資料**——[[s-tomchik-2009-camp-dynamics]] 早就量過 DPM 對多巴胺的 cAMP 反應，但沒有指認是哪一種受體 |
| [[s-wang-2023-forgotten-memory-retrieval]] | **只做 Dop1R1**：泛神經元與 KCγ 專一的 RNAi（配 [[e-gal80ts]]） | 泛神經元剔除降低 3 分鐘記憶（p ＝ 0.0408）；在 KCγ 於提取前 4 天剔除**不影響**「忘掉的記憶」的提取——這是該篇用來論證「輕度再訓練沒有建立新聯結」的對照之一。**Dop1R2 在該篇的機制主張裡是核心，卻一次也沒有被操作過**（見 [[syn-contradictions]] 3.35） |
| [[s-gkanias-2022-incentive-circuit]] | 模型（不量測）。把 Handler 2019 的 DopR1／DopR2 改寫成兩條時間常數不同的多巴胺成分 D_▽（壓低）與 D_△（抬高），兩者相減即多巴胺因子 δ | 在壓低型 DAN 末梢，D_▽ 峰值高、約 0.5 秒走完，D_△ 低而慢、約 1 秒；兩條交叉的時間點就是順向／逆向制約的分界。作者註明兩者「假定」對應 DopR1 與 DopR2，也可能涉及一氧化氮等共同傳遞物（引 Aso 2019）。**這個對應是模型假設，本篇沒有操作任何受體** |
| [[s-matsuno-2026-age-related-memory-generalization]] | 在 `kayak-GAL4` 標到的記憶痕跡細胞裡分別敲低四種受體（配 GAL80^ts^，升溫只在訓練期間），並以 D2 拮抗劑舒必利（5 µM，訓練後餵到測驗）驗證 | **庫內第一筆把 Dop2R 放在因果鏈上的來源。** 老果蠅：只有敲低 Dop2R 讓 24 小時 PI 回升（約 4 → 14，`*`）並讓類化消失；Dop1R1、Dop1R2、DopEcR 都無效。年輕果蠅：敲低 Dop1R1、Dop1R2、Dop2R 三者**都**損害 LTM（Dop2R 約 38 → 14），DopEcR 無效。**所以「D2 專一」只在「救援老年類化」這個方向上成立，不能寫成「只有 D2 參與記憶」**；而 Dop2R 敲低把兩個年齡都壓到同一個值（約 14），不是把老年拉回年輕 |
| [[s-manoim-2026-voltage-dependent-machr-b]] | **不操作受體**，只把 Dop1R1–Gs 當成把 γ KC 的 cAMP 拉高的手段：浴灌 5 mM 多巴胺，以 G-Flamp1 讀 cAMP，再吹乙醯膽鹼讓 mAChR-B（Gi/o）把 cAMP 壓回去 | 多巴胺造成的 cAMP 上升在有無氣味時相同（封包重算 0.713 ± 0.103 對 0.708 ± 0.122，n ＝ 5／組，圖上標 n.s.），所以氣味不影響 cAMP 的產生端，只影響 mAChR-B 的作用。**受體歸屬（Dop1R1 偶聯 Gs）只引本篇參考文獻 58，本篇自己沒有驗證** |
| [[s-wang-2026-hunger-aggression-mbon11]] | 在 MBON11 裡以 RNAi 分別敲低 **Dop1R1、Dop1R2、Dop2R、DopEcR** 四種，量撲擊頻率；再以鈣（`jGCaMP7f`）與 cAMP（`G-Flamp1`）成像量兩種受體的第二信使 | **四種裡只有前兩種有強效果，而方向相反**：敲低 Dop1R1 大幅提高撲擊（*P* ＝ 3.58 × 10⁻¹¹），敲低 Dop1R2 大幅降低（4.29 × 10⁻¹⁷）；Dop2R 與 DopEcR 不顯著或較弱。灌流實驗顯示 **Dop1R1 偵測多巴胺上升、Dop1R2 偵測多巴胺下降**（交叉對照皆 `ns`）。第二信使那一層只有一半顯著：Dop1R2–鈣 *P* ＝ 1.10 × 10⁻³、Dop1R1–cAMP 6.00 × 10⁻⁴，而兩個交叉格是 0.83 與 0.10（`ns`） |
| [[s-qi-2025-dan-c1-d2r-larval-learning]] | 以 `D2R-GFP`（BDSC #60276）繪製三齡幼蟲大腦 **D2R（Dop2R）** 分布，並以 `UAS-D2R-miR` 分別於單對 `DAN-c1` 與蕈狀體 `201Y-GAL4` 敲低 | D2R 同時表現於多數幼蟲 DAN（含 `DAN-c1`、DM1、pPAM、DL2b、部分 DL1，不含 DL2a）與 MB 細胞體及葉／柄部（不含萼部與柄部核心）；於 `DAN-c1` 敲低專一損害奎寧嫌惡學習（不損蔗糖學習），於 `201Y` MBN 敲低則同時損害嫌惡與趨向學習。⚠️ 全程零生理／cAMP／多巴胺量測，且敲低效率僅於 `TH-GAL4` 之 DM1 驗證（N = 7 vs 6, *p* = 0.0125） |
| [[s-hiramatsu-2025-dopamine-receptor-localization]] | 以 CRISPR 內源 `7×GFP11` split-GFP 在成蟲 KC（`MB-Switch`）、[[e-mbon-gamma1pedc]]（`R83A12`）、PAM（`R58E02`/`R15A04`）與 PPL1（`TH`）中定位內源 **Dop1R1 與 Dop2R**，測飢餓動態並以 `MB504B` 敲降 PPL1 `Dop2R` | **庫內首份成蟲蕈狀體內源 Dop1R1／Dop2R 細胞型專一次細胞定位圖譜。** KC 軸突葉（α3、β2）與 PAM-β′1 末梢均同時濃縮兩種受體且 **Dop2R LI 顯著高於 Dop1R1**（KC 萼部反之），Airyscan 與 `Brp^short::mStraw` 顯示兩者同時見於 KC 突觸前與突觸後（但非每個活性區皆有）；MBON-γ1pedc>αβ 於樹突與軸突膨大皆濃縮。飢餓於 PAM-γ5 上調 Dop1R1（10–48 h）、於 PPL1-α3 上調 Dop2R（24 h）；`MB504B > Dop2R-RNAi` 降 3 h 糖記憶（約 0.36–0.37 → 0.21，`*`）。⚠️ 缺生理／多巴胺量測、Fig. 8 未經膜標準化且行為僅測 PPL1 一側無 `Gal80^ts` |

數值見 [[numbers]]。

## 已知的問題

- **「救回」與「回到原水準」不同。** Ichinose 2015 的救援組與野生型「無顯著差異」，但柱高約為野生型七成，且 n＝7、缺「同型合子只帶 MB247」的對照。[[s-vogt-2014-shared-visual-olfactory-circuits]] 是同一個問題的第二例：嫌惡顏色記憶回復到約 97%、欲求只回到約 58%，而論文一律寫成 restores both forms，星號只畫在「突變 vs 救援」之間。**兩篇都用 *dumb²* ＋ MB247 這同一套救援，兩篇都沒有檢定「救援 vs 野生型」。** 見 [[e-dumb2]]。
- **突變與 RNAi 結果不一定一致。** Cohn 2015 的 DopR2 突變是「倒轉」，RNAi 是「變平」；可能是減量不完全，也可能有 KC 以外的 DopR2 參與（該來源頁的推論，論文未討論）。突變為全身性，不能單獨定位到 KC。
- **量的東西不同，方向不能直接拼。** Cohn 量末梢鈣分布（不是突觸強弱，也不是配對後）；Handler 量配對後的 KC→MBON 突觸；Ichinose 量行為。Cohn 只看到 DopR2 影響 KC 末梢的鈣分布；說 DopR2 與突觸「變強」有關，是該篇討論段的推測，配對實驗中沒有操弄受體（見 [[s-cohn-2015-coordinated-neuromodulation]] 第六節）。
- **Handler 的 DopR1−/− 在順向配對後反成弱增強，Handler 的模型解釋不了。** 這個模型把突觸變化看成兩條路相減：DopR1（cAMP）推向減弱，DopR2（內質網放鈣）推向增強；內質網只在多巴胺先到時才放鈣（見 [[e-gcamp]]），DopR1−/− 在順向配對時也沒有放鈣。照模型，拿掉 DopR1 只會讓「減弱」消失，不會變成增強（見 [[s-handler-2019-dopamine-receptor-timing]] 3.6）。
- RNAi 是持續性的，Ichinose 2015 無法區分 DopR1 在獲得、鞏固或提取哪一段被需要。
- **三種工具的強度不同，陰性結果的份量也不同。** 全身突變（Cohn 2015、Handler 2019、Burke 2012）、RNA 干擾（Cohn 2015、Ichinose 2015）、條件式剔除（Kaldun 2025）。條件式剔除最乾淨——它把基因整段切掉，而且只在指定的細胞——但 [[s-kaldun-2025-dop1r2-memory-phases]] 只用染色驗證了 OK107（全蕈狀體）那一組的剪除效率，三個分葉品系一次都沒驗證，**所以它的「γ 葉不需要 Dop1R2」不能當定論**：受體根本沒被剪掉也會得到同樣的結果。
- **同一個受體可以接不只一條下游，描述不同不一定是衝突。** [[s-kaldun-2025-dop1r2-memory-phases]] 引言寫 Dop1R2 同時能接 Gαs（cAMP）與 Gαq（鈣）（引 Han 1996、Himmelreich 2017、Sun 2020）。若真是如此，Gervasi 2010 的「dDA1 與 DAMB 都正向偶聯到環化酶」與 Handler 2019 的「DopR2 走 Gαq、內質網放鈣」可以並存，差別變成在哪個細胞、哪個時刻以哪一條為主。這不表示那組歧異已經解決（見 [[syn-contradictions]]）。
- **Kaldun 2025 全篇只有行為分數。** 沒有量過任何一顆神經元的活動，也沒有量剔除後受體少了多少；「Dop1R2 在 α/β 做了什麼」該篇答不出來，只知道少了它 2 小時以後分數會掉。另外三個時間點用了兩台裝置（24 小時嫌惡改 Y 迷宮）與兩種電壓，三個時間點的分數不能互相比大小。

## 相關

- 細胞：[[e-kenyon-cell]]、[[e-dopaminergic-neuron]]
- 概念：[[c-camp-signaling]]、[[c-kc-mbon-plasticity]]、[[c-coincidence-detection]]、[[c-presynaptic-calcium]]、[[c-memory-consolidation]]
- 品系：[[e-c739-gal4]]
- 主題：[[t-dopamine-to-plasticity]]、[[t-timing-rules]]、[[t-visual-learning-circuits]]
- 來源：[[s-cohn-2015-coordinated-neuromodulation]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-burke-2012-octopamine-dopamine-reward]]、[[s-kaldun-2025-dop1r2-memory-phases]]、[[s-vogt-2014-shared-visual-olfactory-circuits]]（見 [[e-dumb2]]）、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-gkanias-2022-incentive-circuit]]、[[s-matsuno-2026-age-related-memory-generalization]]、[[s-qi-2025-dan-c1-d2r-larval-learning]]、[[s-hiramatsu-2025-dopamine-receptor-localization]]

