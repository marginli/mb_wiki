---
title: TH-GAL4 與 TH＋DDC 驅動（TH-GAL4 and TH/DDC drivers）
created: 2026-10-25
updated: 2026-12-09
tags: [entity, active, cross-domain]
confidence: medium
---

# TH-GAL4 與 TH＋DDC 驅動（TH-GAL4 and TH/DDC drivers）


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

**TH-GAL4** 是一個「廣泛」的驅動品系（驅動品系的原理見 [[e-split-gal4]]）：它借用 TH 基因的調控序列決定在哪些細胞表現。TH 指酪胺酸羥化酶，合成多巴胺所需的酵素，所以 TH-GAL4 大致標到會製造多巴胺的神經元（[[e-dopaminergic-neuron]]，DAN）。DDC（多巴脫羧酶）是合成多巴胺的另一個酵素，DDC 的調控序列與 TH 合用，可以補上 TH 漏掉的 DAN（Cohn 2015 用兩者讓 γ 葉每一格的 DAN 都帶上感測器）。它們的特點是**範圍大、不專一**：一次標到很多型 DAN，也標到蕈狀體以外的 DAN。本庫的 split-GAL4 品系也常把 TH 序列當作其中一半（例：MB320C、MB099C 的一半是 TH；MB504B 的 DBD 是 TH-Gal4.DBD），見 [[e-split-gal4]]。

## 版本與規模（各篇怎麼描述它標到誰）

| 來源 | 寫法 | 標到誰（依該篇） |
|---|---|---|
| Hige 2015 | TH-GAL4 | 多數 PPL1（含 PPL1-γ1pedc）、少數 PAM，以及蕈狀體以外的許多 DAN |
| Felsenberg 2017 | TH-GAL4 | 全腦大範圍的 DAN，含全部六型支配蕈狀體的 PPL1（γ1pedc、γ1、γ2α′1、α′2α2、α3、α′3；延伸圖 6b） |
| Handler 2019 | TH-Gal4（基因型表標「DAN subset」）＋ DDC-Gal4 | 用來在 DAN 表現多巴胺釋放感測器 VMAT-pHluorin |
| Tumkaya 2025 | **TH-LexA**（BDSC:99050，不是 TH-GAL4） | 自述為「含 PPL1 神經元在內的 TH⁺ 神經元子集」，**沒有列出型別或顆數**。論文的 Highlights 卻直接寫成「PPL1 neurons」 |
| Huang 2024 | **TH-LexA**（不是 TH-GAL4；與 13×LexAop-pAce 合用） | 沒有列出型別；圖 4i–j 用它表現電壓指示劑，量的是 PPL1-α3 |
| Cohn 2015 | 「TH 與 DDC 啟動子」 | γ 葉各區室的 DAN；**主文沒寫品系名**（全文搜 Gal4 只找到 58E02-LexA），是不是 TH-GAL4 與 DDC-GAL4 兩個品系：？待查（補充資料未取得） |
| Mao 2009 | TH-GAL4（S. Birman 提供，Friggi-Grelin et al. 2003） | 前大腦約 127 顆、13 類（表 1），其中 8 群抗 TH 陽性。與抗 TH 染色逐群比對：**PPL1 的 12 顆抗 TH 細胞全部被標到**（另可能多標一兩顆）；**PAM 只標到約 13 顆，而抗 TH 約 100 顆**；PPM1（每腦 5.46 顆 vs 抗 TH 每腦 2 顆）與 PPL2c（4.62 vs 2）多標了抗 TH 陰性的細胞；另有 5 類（PPD、PPM4、PPL3、PPL4、PPL5）抗 TH 陰性，作者判為不太可能是 DAN |
| Dylla 2017 | TH-GAL4（引 Friggi-Grelin et al. 2003），與 mb247-DsRed 地標合用 | 依該篇引 Mao & Davis 2009、Aso 2010、2014a：γ1 有 1–2 顆 PPL1-γ1pedc 與 1 顆 PPL1-γ1；γ2 與 α′1 有 1 顆 PPL1-γ2α′1；PAM 群被標到 12 顆（3 顆支配 β2β′2a，其餘支配 β′2 或 γ5）；γ3、γ4、β′1 看得到被標的 PAM 末梢。作者提醒支配水平葉的 PAM 約 120 顆，只標到一小部分 |
| Aso 2014a | TH 的調控序列只當 split-GAL4 的半套（與 Ddc、Trh、Tdc2 並列）；表 1 中 PPL1-γ1 與兩型 PPL2ab 只能寫「(TH-GAL4)」 | 本篇沒有自己盤點 TH-GAL4 的涵蓋範圍，但指出 **PPL1-γ1 只在 TH-GAL4 的隨機標記中看得到**（表 1 註，Igor Siwanowicz 個人交流），做不出 split-GAL4。這是庫內「支配蕈狀體的 PPL1 是五型還是六型」的來源之一 |
| Aso 2019 | TH-ZpGAL4DBD（與 R52H03-p65ADZp 組成 split-GAL4）；另以 **TH 突變**（不是 TH-GAL4）當「沒有多巴胺」的背景 | 依圖 1C 圖說，R52H03∩TH 這個組合標 PPL1-γ1pedc、γ2α′1、α′2α2、α3 四型 |
| Vogt 2014 | TH-GAL4 | 「a large fraction of dopamine neurons」（正文）；引 Friggi-Grelin et al. 2003。與 [[e-r58e02]] 在 PAM 群中**很少**共表現（正文，引 Liu et al. 2012）。沒有列型別或顆數 |
| [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] | **同一篇同時用 TH-gal4（引 Friggi-Grelin et al. 2003）與 TH-lexA（引 Berry et al. 2015）** | **庫內唯一一筆逐格列出 TH-lexA 支配範圍的來源**：圖 1B 的共標影像顯示它支配 **α′3、α3、α2α′2、γ1ped、γ1、γ2α′1、β2、β′2 共八格**。沒有列型別或顆數，也沒有與抗 TH 染色比對。**這一列直接縮小了本頁對 Huang 2024 的 `？待查`**（那一篇用同一個 TH-lexA 卻沒有列範圍），但只縮到「區室」這一層，不到「型別」 |

## 庫內誰用了它

| 來源 | 讓 DAN 帶上什麼 | 用來做什麼 |
|---|---|---|
| [[s-hige-2015-heterosynaptic-plasticity]] | CsChrimson（[[e-cschrimson]]） | 正對照（已知應該有效、用來確認方法可行的組）：氣味配光後 MBON-γ1pedc 對配對氣味的放電約 98 → 14（n＝5，圖判讀） |
| [[s-felsenberg-2017-re-evaluation]] | shibire<sup>ts1</sup>（[[e-shibire-ts]]） | 再聞 CS+ 時關掉 → 消退只部分發生（PI 0.17，與 MB504B 的 0.13 並列，以「沒有消退」的偏好為 100%，阻斷後約保住 45–57%，本庫以柱高推算）；再聞 CS− 時關掉 → 記憶消失（見 [[c-memory-extinction]]） |
| [[s-handler-2019-dopamine-receptor-timing]] | VMAT-pHluorin（與 DDC-Gal4 合用） | 確認順向與逆向配對時 DAN 放出的多巴胺一樣多 |
| [[s-tumkaya-2025-synthetic-memory-inception]] | **TH-LexA** 驅動 Chr2XXL（藍光） | 代替電擊當懲罰：配真氣味 ΔPI −0.44；與紅光活化的 ORN 同時給（全合成）則 −0.33（MOT），但 WALISAR 測不到（+0.07） |
| [[s-huang-2024-dopamine-memory-dynamics]] | **TH-LexA** 驅動 pAce（電壓指示劑） | 與 MB085C 驅動 TnT 合用：阻斷 MBON-γ1pedc>α/β 後，PPL1-α3 訓練後不再對 CS+ 增加放電，訓練前對吸引氣味的下降也消失（圖 4i）；只帶 TH-LexA 的對照組重現正常的改變（圖 4j）。LexA 與 GAL4 兩套系統分開，才能在一隻果蠅裡同時「量 DAN」與「阻斷 MBON」 |
| [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] | **四種用法**：`TH-lexA>lexAop-Epac1`（cAMP）、`TH-lexA>lexAop-GCaMP3`（鈣）、`TH-gal4>uas-GCaMP3`（局部噴 ACh 時的鈣）、`TH-gal4>uas-syb::spGFP1-10`（GRASP 的突觸前半）與 `TH-gal4>uas-nAChRα RNAi`（行為） | **庫內唯一一篇把它當成「接收端」的來源**：其餘各列都用它去活化或阻斷 DAN，本篇用它讀 DAN 收到 KC 膽鹼訊號時的反應。得到：四格的 cAMP 與鈣都隨 ATP 劑量上升；在 DAN 裡敲低 nAChRα1／α4／α5 使 3 分鐘嫌惡記憶降 13–35%。⚠️ **行為那一半正是本頁第一條問題的典型**——`TH-gal4` 一次動很多型，所以「DAN 需要菸鹼型受體」定位不到型別；該篇另用 `MB058B`（只標 PPL1-α′2α2）複製了 α4 那一組，這是它為這個弱點做的補強 |
| [[s-cohn-2015-coordinated-neuromodulation]] | sytGCaMP（只在突觸前末梢發光的鈣感測器）、PA-GFP | 看吃糖、電擊、掙扎時各格 DAN 的活動；看活化單一 MBON 時各格 DAN 怎麼變（見 [[t-mbon-dan-feedback]]） |
| [[s-mao-2009-dopaminergic-neuron-types]] | mCD8::GFP（看形態）、syt.eGFP（看突觸前末梢）、GFP::LacZ.nls（細胞核）、flip-out 單細胞標記、G-CaMP | 盤點前大腦的 DAN 分群並與抗 TH 比對；以 flip-out 一次點亮一兩顆，追出各型的投射；活體鈣成像量垂直葉四段 DAN 末梢對電擊與氣味的反應（電擊：下段連交界與 α 尖端最強；MCH：α′ 尖端最強） |
| [[s-dylla-2017-trace-conditioning-dan-plasticity]] | GCaMP3（[[e-gcamp]]） | 痕跡制約中逐區室量 DAN 對氣味與電擊的鈣反應：九格中八格（γ1–γ5、β′1、β′2、交界）配對組對受訓氣味的反應顯著高於不配對組，電擊反應兩組無差 |
| [[s-aso-2014-mb-architecture]] | 只作為 split-GAL4 的半套（TH-p65ADZp 等）；表 1 中少數型別以「(TH-GAL4)」標示 | 把做不出 split-GAL4 的型別（PPL1-γ1、PPL2ab、OA-VPM5 等）留給 TH-GAL4 的隨機標記；本篇主要的細胞型清點靠 split-GAL4 與 PA-GFP，不靠 TH-GAL4 |
| [[s-vogt-2014-shared-visual-olfactory-circuits]] | shi<sup>ts1</sup>（[[e-shibire-ts]]） | 阻斷後嫌惡**顏色**記憶由 −0.18 升到 −0.03（殘存約 18%），欲求顏色記憶不受影響（圖 2A）；只在訓練時必要（圖 2F/G）。**但 shi/TH 的天生電擊迴避本身就受損**（表 1：−0.189 對 −0.429／−0.386，校正後 p = 0.006／0.037，作者歸因於持續性過度活躍），所以這一組單獨不可解讀，撐住結論的是電擊迴避正常的 [[e-mb504b]] |
| [[s-aso-2019-nitric-oxide-cotransmitter]] | CsChrimson（經 R52H03∩TH 這個 split-GAL4 組合） | 在 TH 突變與正常背景下活化四型 PPL1，比較記憶的價性是否反轉（正常約 −0.4、TH 突變約 +0.45）；TH 本身的突變則用來造出「沒有多巴胺」的背景 |
| [[s-bennett-2021-rpe-model]] | **不使用它，而是用它的異質性解釋為什麼實驗上看不到預測誤差訊號。** 補充討論指出，幾篇**尋找**「訓練後 DAN 反應改變」的研究（Riemensperger 2005、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-mao-2009-dopaminergic-neuron-types]]）都用 TH-GAL4 標記 DAN。⚠️ **注意這三篇的結果不一樣**：Riemensperger 2005 沒看到顯著改變，而 Dylla 2017 **看到了** CS+ 反應增加（本篇補充討論自己也這麼寫），Mao 2009 在單次配對後 10 分鐘沒看到專屬配對的改變 | 三類理由：(1) TH-GAL4 標到的 DAN 同時編碼嫌惡與趨向刺激，兩群的反應變化方向相反會互相抵銷（引 Burke 2012、Liu 2012）；(2) 標到的 DAN 還有其他異質性來源——光遺傳活化 V2 MBON 會分別**抑制或興奮** PPL1 群裡不同的 DAN（引 Felsenberg 2017 圖 3），而 PPL1 群對氣味的反應本來就差異很大（引 Mao & Davis 2009）；(3) 鈣指示劑動力學慢，而 CS 與 US 的呈現長達數秒到數分鐘，暫態訊號會被抹平。**作者據此主張，以整群 TH-GAL4 成像找不到預測誤差訊號，不足以排除它存在**，並建議改用更專一的品系配合快速指示劑或電生理。這一條與本頁「已知的問題」記的範圍不確定性互相印證 |

| [[s-jovanoski-2023-reward-seeking-despite-punishment]] | GtACR1（綠光抑制）與 CsChrimson（紅光活化）；另有 TH-GAL80（扣除版） | 當成 PPL1 的代表：抑制 TH 神經元本身不寫下任何記憶，但與 0273 神經元同時抑制，會抹掉單獨抑制 0273 所寫下的嫌惡記憶（圖 3b）；活化 TH 神經元不影響天真電擊迴避（延伸資料圖 5a）。TH-GAL80 則同時減少 0273-GAL4 在 PAM 與 PAL 群的標記，並削弱獎賞追求（延伸資料圖 2b、2c） |
| [[s-matsuno-2026-age-related-memory-generalization]] | 在 13 條驅動品系的 *klg* 敲低篩選中當成「多巴胺神經元」的代表（圖 3A） | **敲低顯著降低 24 小時記憶（`**`）**，與 PPL1 專一品系 MB060B（`**`）同方向，而 PAM 專一的 [[e-r58e02]] 不顯著。**所以這一組的 TH-GAL4 效果，依庫內既有的品系比較，較可能來自 PPL1 那一側**（※ 推論：TH-GAL4 不標大部分 PAM，見本頁「版本與規模」）。該篇沒有用它做任何成像或操作，只用於這一張篩選圖 |
| [[s-toshima-2026-individual-dan-multifunction]] | BDSC 8848，配 [[e-chr2-xxl]]（藍光）或 [[e-cschrimson]]（紅光）做**幼蟲**的取代學習、爬行分析與光偏好；效應對照改用 `w1118` | **本庫目前對這條品系「標到腦外哪些細胞」最直接的一筆影像證據**：圖 1E 以光片顯微鏡拍全身，看到它在**體節交界處製造黑色素的細胞與前胃（proventriculus）**有強表現，而四條 split-GAL4 在身體其餘部位完全沒有額外細胞。作者自己寫「任何用 `TH-Gal4` 的遺傳操作都可能影響中樞神經系統以外的細胞」。**⚠️ 但同一篇圖 10A 的總表把它與只標兩顆細胞的 `MB054B` 併成一欄**（欄名「DAN-f1, g1 (or *TH-Gal4*)」），那句警告在表上消失了 |
| [[s-reyes-2026-vpm3-sleep-arousal]] | **成蟲**；驅動 `UAS-Shi^ts1^` 做上位實驗（n ＝ 147）：31 °C 關掉輸出，同時以 `24E06-LexA;LexAop-dTRPA1` 活化章魚胺神經元 VPM3；另與 `58E02-GAL4` 併用（寫作 `Th;58E02`）驅動章魚胺受體 RNAi | **讀數是睡眠（[[c-sleep-regulation]]），不是學習。** 阻斷部分壓抑了 VPM3 造成的夜間失眠（圖 6F，`***`）。**本頁補一條警告**：同圖五條多巴胺品系（`48B04`、`15A04`、`58E02`、`TH`、`Ddc`）全部有效，而涵蓋範圍從「全腦多巴胺甚至血清素（`Ddc`）」到「PAM 廣驅動」都有——**五條全中表示操作範圍太寬，無法定位到任何特定區室**。受體敲低那一側，`Th;58E02` 上敲低 Octβ1R、Octβ2R、Oamb 都增加睡眠（圖 8E–8G） |
| [[s-warnecke-2026-us-re-exposure-devaluation]] | `TH-GAL4` 驅動 `UAS-shi^ts^`，在糖再暴露的 30 分鐘內阻斷 | 當成「非 PAM 的 DAN」對照（該篇列為 PPL1、PPL2、PAL、PPM1–3）：阻斷它擋不住糖造成的記憶貶值（補充圖 S2L，n ≥ 10）。**這是庫內少數幾次以 `TH-GAL4` 當成純陰性篩選項目的用法**，該篇沒有驗證阻斷確實生效 |
| [[s-pimenov-2026-nep1-cohesin-learning]] | `;UAS-dicer2;TH-GAL4` 驅動 163 條 RNAi（含 *Nep1*、*Stromalin*、*unc-104*、*Lkr*、*Octβ1R*）與 `Nep1^EY21255` 過量表現，並配 `UAS-Syt:eGFP` 與 `GAL80^ts`（成蟲期 TARGET） | 兩階段篩選與功能驗證均用 `TH-GAL4`（幼蟲微量 RNA-seq 則改用更專一的 `ΔTH-D'-GAL4`）；敲降 *Nep1* 增強 3 min 學習與 3 h 記憶並提高 γ1pedc Syt:eGFP 與電擊後半段多巴胺釋放，且成蟲期 TARGET 敲降即足以增強學習。全篇僅圖 8A 具 `UAS/+` 單親本對照 |

## 已知的問題

- **一次動很多型。** 「活化或阻斷 TH-GAL4 有效」只說明「這一大群裡有某些是必要或足夠的」，不能定位到哪一型。Felsenberg 2017 正是如此：TH-GAL4 與 MB504B 的阻斷有效，逐一阻斷單一型 PPL1 都無效。
- **含蕈狀體以外的 DAN。** 行為或生理的效果可能來自蕈狀體以外（Hige 2015 的描述）。
- **阻斷它可能連天生的感覺反應一起壞掉。** [[s-vogt-2014-shared-visual-olfactory-circuits]] 表 1 顯示 shi/TH 果蠅的天生電擊迴避本身就顯著低於兩個對照（−0.189 對 −0.429／−0.386），作者歸因於持續性過度活躍。**這使該組的記憶缺陷無法與感覺缺陷分開**；該篇靠另一條品系（MB504B，電擊迴避正常）撐住結論。用 TH-GAL4 做嫌惡實驗時要連這個對照一起看。
- **PAM 群大量漏標，所以「水平葉沒有多巴胺」是假象。** Mao 2009 以抗 TH 染色對照：TH-GAL4 只標到約 13 顆 PAM，抗 TH 卻染出約 100 顆（約八分之一；圖 1C 示意圖上的點數同樣只反映被標到的那十來顆）。作者自己說，以 TH-GAL4 做的多巴胺功能研究「可能低估了 PAM—水平葉這一部分」，而該篇的鈣成像也因此只做垂直葉與交界。這與 Hige 2015 說它只標「少數 PAM」一致；Dylla 2017 的數字（PAM 標到 12 顆、水平葉的 PAM 約 120 顆）也同一量級。
- **多標的那一側同樣要小心。** Mao 2009 中 PPM1、PPL2c 兩群，TH-GAL4 標到的顆數多於抗 TH 陽性的顆數，也就是標了不含 TH 的細胞；另有 5 類（PPD、PPM4、PPL3、PPL4、PPL5）完全抗 TH 陰性。所以「TH-GAL4 標到的」不等於「多巴胺神經元」。
- **PPL1 這一群反而幾乎標滿。** 同一篇裡，PPL1 的 12 顆抗 TH 細胞全部被標到（另可能多標一兩顆；表 1 另在 26 個半腦數到平均 11.77 ± 0.22，略低於 12，原文沒有說明原因）。所以同一個品系在 PPL1 與 PAM 兩群的可信度不同：以它談 PPL1 大致涵蓋得到，談 PAM 不行。
- **同一品系、不同讀數，結論可以相反。** Hige 2015 討論指出：Boto et al. 2014 用同一個 TH-GAL4 活化 DAN，量的是 KC 軸突末梢的鈣，看不到變化；Hige 改量 MBON 收到的突觸電流，看到強烈減弱（見 [[e-kenyon-cell]]）。所以「用 TH-GAL4 沒看到效果」可能只是量錯了位置。
- **TH-LexA 範圍廣，量到的是哪一型要另外確認，而 2026-12-07 之後這一條有了一半的答案。** [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 圖 1B 逐格列出 TH-lexA 支配 α′3、α3、α2α′2、γ1ped、γ1、γ2α′1、β2、β′2 八格，**所以在蕈狀體之內，TH-lexA 的訊號可以靠「成像 ROI 畫在哪一格」來限定型別**（α2α′2 這一格依 [[s-aso-2014-mb-architecture]] 只有 [[e-ppl1-alpha2alpha2]] 一型 DAN）。**剩下的一半仍待查**：八格之外、蕈狀體以外它標到什麼，兩篇都沒有盤點；Huang 2024 圖 4i–j 的訊號如何限定在 PPL1-α3，來源頁仍沒有記載：？待查。
- **各篇描述的涵蓋範圍措辭不同**（「多數 PPL1」vs「全部六型 PPL1」），可能只是詳略不同；兩者是否同一個 TH-GAL4 插入品系，本庫沒有比對：？待查。

## 相關

- 品系：[[e-split-gal4]]、[[e-mb504b]]、[[e-r58e02]]
- 細胞：[[e-dopaminergic-neuron]]
- 工具：[[e-cschrimson]]、[[e-shibire-ts]]、[[e-gcamp]]、[[e-epac-camp-sensor]]、[[e-p2x2]]、[[e-nachr]]
- 細胞型：[[e-ppl1-alpha2alpha2]]、[[e-ppl1-alpha3]]、[[e-ppl1-gamma2alpha1]]
- 來源：[[s-hige-2015-heterosynaptic-plasticity]]、[[s-felsenberg-2017-re-evaluation]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-cohn-2015-coordinated-neuromodulation]]、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-mao-2009-dopaminergic-neuron-types]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-aso-2014-mb-architecture]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-jovanoski-2023-reward-seeking-despite-punishment]]、[[s-matsuno-2026-age-related-memory-generalization]]、[[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（2026-12-07 加入）、[[s-pimenov-2026-nep1-cohesin-learning]]（2026-12-23 加入）
