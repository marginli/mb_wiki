---
title: R14H06 驅動品系（R14H06-GAL4／GMR14H06）
created: 2026-12-03
updated: 2026-12-28
tags: [entity, active, cross-domain]
confidence: medium
---

# R14H06 驅動品系（R14H06-GAL4／GMR14H06）

**庫內五篇用它代表「Kenyon 細胞」的增強子片段（2026-12-04 清點「庫內誰用了它」表的列數；本句原寫「三篇」，而該表在 Reyes 2026 與 Jones 2026 加入後已是五列），而這五篇橫跨幼蟲與成蟲、橫跨鈣成像、基因剔除與細胞核定序。** 它在庫內的特別之處是：**說明這段序列出自哪個基因的只有一篇，而那是成蟲的一篇**——[[s-jones-2025-memory-transcriptome-time-course]] 寫它是 ***Adcy1* 的蕈狀體專一增強子**，也就是說，這條被用來代表 KC 的品系，取自庫內 [[e-rutabaga]] 那個基因的調控區。兩篇幼蟲來源都沒有提這件事。

## 是什麼

R14H06 是 Janelia GAL4 收藏（Rubin 系列）裡的一段增強子片段，命名慣例上 **`GMR14H06` 與 `R14H06` 是同一條序列**，前綴只表示載體與命名世代。庫內出現三個版本，**不可互換**：

| 版本 | 做什麼 | 庫內用例 |
|---|---|---|
| **R14H06-GAL4**（本頁主體） | 在 KC 裡打開外加基因 | Zimmerman 2026（幼蟲，GCaMP6m）、Eschbach 2021（幼蟲，Kir2.1）、Jones 2025（成蟲，RNAi 與 INTACT）、Reyes 2026（成蟲，Shi^ts1^ 與 RNAi）、Jones 2026（成蟲，RNAi、INTACT 與帶標籤的 Brm）**（2026-12-04 補：本欄原只列三篇，Reyes 2026 當時已在下表卻沒有列進來）** |
| **GMR14H06-LexA** | 用 LexA 系統在 KC 裡表現，可與另一套 GAL4 併用 | Eschbach 2021（TNTe 阻斷或 CsChrimson 活化） |

品系編號有兩篇給，而且相同：Jones 2025 與 [[s-jones-2026-bap60-swi-snf-ltm]] 都寫 **BDSC #48677**（成蟲用）。兩篇幼蟲來源都沒有給編號：？待查，因此**無法確認三篇用的是不是同一個品系編號**（序列片段同名，不保證插入位點與載體相同）。

## 庫內誰用了它

| 來源 | 版本與載貨 | 用來做什麼 | 該篇怎麼描述它標到誰 |
|---|---|---|---|
| [[s-eschbach-2021-learned-innate-valence-integration]] | **幼蟲**；GMR14H06-LexA 表現 TNTe（阻斷）或 CsChrimson（活化）；GMR14H06-GAL4 表現 [[e-kir2-1]]（慢性抑制） | 把 KC 整批關掉或整批打開，看下游 MBON-m1 與 CN-33 的鈣還剩什麼——用來拆開「學到的」與「天生的」兩條價性通路 | 只寫 KC。紅光同時活化**全部** KC（該篇引 Honegger 2011 說自然氣味只活化約 5%；**2026-12-09 更正：該數字在 [[s-honegger-2011-sparse-coding-population]] 原文是單體氣味的平均，天然氣味在該篇量到的是 6.0%、6.6%、8.2%、8.4%（本庫量測該篇圖 7I），偏高**）。**沒有給顆數** |
| [[s-zimmerman-2026-larval-mb-laterality]] | **幼蟲**；R14H06-GAL4 驅動 GCaMP6m | 量蕈狀體葉裡 KC 軸突的**整體（bulk）**鈣，不分區室；庫內唯一一筆分「同側／對側」量 KC 的來源 | 方法節的表 1 列為「Kenyon 細胞」。該頁已註明與 Eschbach 2021 的 `GMR14H06` 是同一條。**沒有給顆數** |
| [[s-jones-2025-memory-transcriptome-time-course]] | **成蟲**；(1) 驅動 `UAS-Unc84::2xGFP` 做 INTACT 細胞核純化；(2) 驅動 RNAi 做 48 個候選基因的功能篩選，需避開發育期時搭 [[e-gal80ts]] | (1) 把蕈狀體的細胞核從一整顆頭裡撈出來定序；(2) 成蟲期專一剔除 *Hr38*、*sr* 等基因後測求偶長期記憶 | 正文寫 **a mushroom body-specific enhancer of *Adcy1***。篩選中與 [[e-mb247-gal4]] 混用（補充圖 S8 的八個子圖各用不同驅動品系）。**沒有給顆數，也沒有說涵蓋哪幾類 KC** |
| [[s-reyes-2026-vpm3-sleep-arousal]] | **成蟲**；`14H06-GAL4` 驅動 `UAS-Shi^ts1^`，或驅動四種章魚胺受體的 RNAi | (1) 在 31 °C 關掉輸出，同時活化章魚胺神經元 VPM3（n ＝ 138）；(2) 在同一批細胞敲低 Octβ1R、Octβ2R、Octβ3R、Oamb 並量睡眠 | 該篇一律稱它為「γ KCs」。(1) 阻斷部分壓抑了 VPM3 造成的夜間失眠（圖 6F，`***`）；(2) 敲低 Octβ2R（兩條 RNAi）、Oamb 與 Octβ3R 都增加睡眠（圖 8F–8H）。**同樣沒有給顆數，也沒有說涵蓋哪幾類 γ KC** |
| [[s-jones-2026-bap60-swi-snf-ltm]] | **成蟲**；(1) 驅動 `UAS-Unc84::GFP` 做 [[e-intact]] 細胞核純化（RNA-seq 與 CUT&RUN 都用）；(2) 驅動 `UAS-Bap60 RNAi`（BDSC #32503）或 `UAS-pros RNAi`（BDSC #42538）做成蟲期專一敲低，搭 [[e-gal80ts]]；(3) 驅動帶標籤的 Brm 基因體構築以定位 SWI/SNF | (1) 把蕈狀體細胞核撈出來做轉錄體與 Brm 的 CUT&RUN；(2) 訓練前 24 小時敲低 *Bap60* 或 *pros*，測求偶短期與長期記憶 | 正文寫 **"specifically expressed in postmitotic MB neurons, including MBα/b and MBγ neurons"**，引 Jones 2018、Jones 2025、Chubak 2019，**品系編號與 Jones 2025 相同（BDSC #48677）**。**本篇是庫內第一篇明說它同時涵蓋 α/β 與 γ 兩型的來源**，而這一點在本篇裡有實質後果：求偶記憶主要靠 MBγ、Pros 的已知功能在 MBα/β，**本篇因此無法分辨 *pros* 是在哪一型裡被需要的**（該篇自陳）。**依舊沒有給顆數，也沒有展示表現圖譜** |
| [[s-raun-2025-trithorax-mb-metabolism-ltm]] | **成蟲**（與 Jones 2025/2026 同實驗室，BDSC #48677）；驅動 `UAS-Unc84::GFP`（INTACT）、各類 `UAS-RNAi`（常搭 `UAS-Dcr2`／`tubP-Gal80^ts`）、`UAS-Ldh`、`UAS-MetRS*::GFP`（FUNCAT）與 `UAS-Laconic`/`UAS-Pyronic`（FRET） | (1) INTACT 核內 RNA-seq、H3K4me1/3 ChIP-seq 與 ATAC-seq；(2) 成蟲專一敲低 `trx`/`Mnn1`/`Hr51` 及 `Ldh` 救援測求偶 LTM；(3) MBγ vs MBα 葉 FUNCAT 轉譯與乳酸／丙酮酸 FRET 定量 | 方法節稱 `MB-specific enhancer for the adenyl cyclase gene rutabaga (BDSC #48677)`，圖 1C `mCD8::GFP` 影像清楚可見 α/β 與 γ 葉；仍未報告精確 KC 顆數 |

**五篇都沒有量它標了幾顆 KC。涵蓋哪幾類 KC 則有一筆資訊**：[[s-jones-2026-bap60-swi-snf-ltm]] 正文寫它涵蓋 **MBγ 與一部分 MBα/β**（引 Jones 2018、Jones 2025、Chubak 2019），而 [[s-reyes-2026-vpm3-sleep-arousal]] 一律稱它為「γ KCs」——**兩種說法不一致，而且都是斷言、都沒有附表現圖譜**。α′/β′ 則五篇都沒有提：？待查。數值見 [[numbers]]。

## 已知的問題

1. **「蕈狀體專一」在五篇裡都是斷言，不是各篇自己的資料。** 五篇都沒有展示這條品系的完整表現圖譜（Eschbach 2021 與 Zimmerman 2026 連品系編號都沒給），也沒有任何一篇報告它在蕈狀體之外標到什麼。庫內對照：[[e-ok107-gal4]] 已知會標到製造胰島素的 IPCs（[[s-dylla-2017-trace-conditioning-dan-plasticity]]），**所以「KC 驅動品系都只標 KC」這個預設在庫內已經被推翻過一次**。
2. **※ 推論：它是 *Adcy1* 的增強子這件事，對 Jones 2025 的篩選有一個未被討論的後果。** 若這段序列的表現本身由 *Adcy1* 的調控區決定，而 *Adcy1*（[[e-rutabaga]]）又是記憶形成的核心基因，那麼**在需要 cAMP 訊號的細胞裡，這條品系的表現強度可能與該細胞的記憶狀態相關**。Jones 2025 用它驅動 RNAi，等於讓剔除的強度與細胞狀態掛在一起。這是本庫的推論，三篇來源都沒有提，**也沒有任何資料可以判斷這個效應有多大**。
3. **幼蟲與成蟲用同一條片段，但沒有任何一篇做過跨齡期的比對。** 幼蟲蕈狀體約 100 顆 KC（Zimmerman 2026）、成蟲約 2,000 顆，兩者的 KC 組成也不同。**同名的增強子在兩個齡期標到的是不是對應的細胞群，庫內無從判斷**：？待查。

## 相關

- [[e-kenyon-cell]]（庫內各篇用什麼品系代表 KC 的總表）
- [[e-mb247-gal4]]、[[e-ok107-gal4]]（庫內其他 KC 驅動品系；`e-r13f02-gal4` 尚未開頁）
- [[e-split-gal4]]、[[e-gal80ts]]（搭配使用的工具）
- [[e-rutabaga]]（本片段所出的基因）
- [[e-kir2-1]]、[[e-tnt]]、[[e-cschrimson]]、[[e-gcamp]]、[[e-shibire-ts]]、[[e-intact]]（各篇讓它載的貨）
- [[numbers]]
