---
title: Raun et al. 2025 — Trithorax 透過表觀遺傳維持蕈狀體代謝狀態與轉譯能力以調控長期記憶
created: 2026-12-28
updated: 2026-12-28
tags: [source, active, mb-memory-dynamics]
citation: "Raun, N., Jones, S. G., Kerr, O., Keung, C., Butler, E. F., Alka, K., Krupski, J. D., Reid-Taylor, R. A., Ibrahim, V., Williams, M., Top, D., & Kramer, J. M. (2025). Trithorax regulates long-term memory in Drosophila through epigenetic maintenance of mushroom body metabolic state and translation capacity. PLOS Biology, 23(1), e3003004. https://doi.org/10.1371/journal.pbio.3003004 (PMC11835295)"
confidence: high
---
<!-- 本機 PDF：papers/2025-Trithorax%20regulates%20long-term%20memory%20in%20Drosophila%20through%20epigenetic%20maintenance%20of%20mushroom%20body%20metabolic%20state%20and%20translation%20capacity.pdf -->

# Raun et al. 2025 — Trithorax 透過表觀遺傳維持蕈狀體代謝狀態與轉譯能力以調控長期記憶

## 1. 這篇說了什麼（一句話）

本篇主張：果蠅三組 H3K4 甲基轉移酶 COMPASS 複合體在成蟲蕈狀體（[[e-mushroom-body]]）分工不同，其中 **Trithorax（Trx）** 與其專一輔助因子 Menin 1（Mnn1）專一維持成蟲有絲分裂後神經元的求偶長期記憶（LTM，不影響短期記憶 STM），並非靠開啟訓練誘導基因，而是靠維持 *Hr51*（孤兒核受體轉錄因子）、*Dgp-1*（轉譯延伸核糖體停滯解除因子 *Gtpbp1* 同源基因）、*MFS3*（代謝物轉運蛋白）與在蕈狀體內僅於 γ 葉高表現的**乳酸脫氫酶（*Ldh*）**等穩態目標基因，使 γ 葉維持高乳酸／低丙酮酸儲備與基礎蛋白質轉譯能力；在 `trx^RNAi` 蕈狀體中單獨回補 `UAS-Ldh` 即可拯救 LTM。

---

## 2. 給外行人的導讀

果蠅的記憶分成「剛學完就記得、幾小時就淡掉」的短期記憶（STM），和「需要合成新蛋白質才能撐過一天以上」的長期記憶（LTM）。過去大家常以為，長記憶的開關只在學習當下才被按下：神經元先打開一批「訓練誘導基因」，再把這些指令翻譯成新蛋白質。

這篇來自加拿大戴爾豪斯大學（Dalhousie University）Jamie M. Kramer 實驗室的論文，把鏡頭轉向**學習之前**。他們發現，負責在染色質上做標記的酵素 Trithorax（Trx）雖然以調控胚胎發育出名，但在果蠅長大以後，它仍在記憶中樞「蕈狀體」裡持續值班——不是為了等訓練來了才開關基因，而是像後勤主管一樣，平常就幫神經元把發電與造蛋白質的基礎設施維持好。

如果只在成蟲階段關掉 Trx，果蠅的短期求偶記憶完全沒事，但隔天的長期記憶崩盤，而且蕈狀體裡負責求偶記憶的 **γ 葉**（蕈狀體內部可分成 α/β、α′/β′、γ 等不同分支分葉）合成新蛋白質的能力明顯下降。作者進一步查出，Trx 在蕈狀體裡直接維持著十個目標基因，其中最關鍵的一個是**乳酸脫氫酶（Ldh）**。這種酵素在蕈狀體裡特別集中在 γ 葉，平時幫 γ 葉囤積高濃度的「乳酸」作為備用燃料池。把 Ldh 拿掉，γ 葉的乳酸池縮水、糖類分解中間產物「丙酮酸」堆積、蛋白質轉譯掉下去、長期記憶跟著消失；反過來，只要在缺 Trx 的蕈狀體裡把 Ldh 補回去，長期記憶就能整個救回來。

這篇研究的亮點是把「表觀遺傳維持細胞身分」和「神經元能量代謝」接在一起：不同分葉的蕈狀體神經元似乎各自內建不同的燃料策略（α/β 葉在嗅覺長期記憶靠膠細胞送來的胺基酸「丙胺酸」，γ 葉在求偶長期記憶靠 Ldh 囤積的乳酸）。不過讀者也要留意幾個關鍵的保留：作者量乳酸與丙酮酸用的是「以螢光顏色比值間接量測代謝物濃度的感測器（FRET）」，且實際拍攝的是**固定後的腦切片**而非活體即時造影，同時圖 7 圖說與方法節對 FRET 比值的分子分母寫法互相顛倒（圖說寫 YFP/CFP，方法節寫成倒數 CFP/YFP）；此外，文中有幾處數字與圖號前後對不上（例如圖 2A 韋恩圖兩區加總 429 卻標 425、圖 5B 重疊基因圖上 345 正文寫 395），閱讀時必須以原圖與原始資料核對。

---

## 3. 關鍵發現與證據評價

### 3.1 核心實驗設計與範圍

- **體裁**：同儕審查原著論文（*PLOS Biology*，2025-01-27 發表；CC BY 授權，PDF 共 31 頁，7 張主圖；Supporting Information `S1–S5 Fig`、`S1–S5 Table`、`S1 Data` 未下載）。
- **行為範式**：全部行為實驗均為**雄蠅求偶制約（[[c-courtship-conditioning]]）**——1 h 訓練＋1 h 休息測 STM，7 h 訓練＋20 h 休息測 LTM，以 10 min 求偶指數（CI）與記憶指數（MI）評估，兩組 MI 比較以 10,000 次自助重抽檢定（randomization test）計算 *p* 值。**未測嗅覺 T 迷宮記憶。**
- **驅動品系與純化技術**：全篇以 [[e-r14h06-gal4]]（BDSC #48677）驅動 RNAi、過表現、FRET 感測器、FUNCAT（`UAS-MetRS*::GFP`）與 [[e-intact]]（`UAS-Unc84::GFP`，每重複 50–70 隻雄蠅頭）。本篇與庫內 [[s-jones-2025-memory-transcriptome-time-course]]、[[s-jones-2026-bap60-swi-snf-ltm]] 出自**同一個實驗室（Kramer 組）**，兩者對 `R14H06-Gal4` 與 INTACT 結果非獨立複製。

### 3.2 論文沒有做、但本頁必須點出的檢核

| 檢核面向 | 原文報告了什麼 | 原文沒有算／沒有做什麼 | 本頁評價 |
|---|---|---|---|
| **活體代謝動態** | 以 4% PFA 固定 30–45 min 後的腦切片量測 Laconic／Pyronic 靜態 FRET 比值（圖 7A–B），並於 S5A 附 40 mM 乳酸浸泡 20 min 的陽性對照 | **未做活體或離體（ex vivo）即時造影，亦未在求偶訓練鞏固期間量測乳酸／丙酮酸通量** | 固定過程的缺氧與分子滲漏無法排除；目前僅證實「穩態比值改變」，未直接證明鞏固期乳酸流向 TCA 循環 |
| **ChIP-seq 細胞型別專一性** | H3K4me1／H3K4me3 ChIP-seq 與 ATAC-seq 在 INTACT 蕈狀體細胞核執行 | **Trx ChIP-seq（`GSE24521`）取自 S2 細胞、Hr51 ChIP-seq（`ENCSR555TTB`）取自公開 ENCODE 資料集，均非成蟲蕈狀體實測**，僅靠與 MB ATAC-seq 開放區重疊做代理篩選 | 屬合理的保守代理，但無法直接排除非蕈狀體結合假陽性或遺漏蕈狀體專一結合位點 |
| **RNA-seq 批次可比性** | `trx^RNAi`（N=7）與對照（N=8）於 NextSeq500（Nugen Ovation，75 bp SE）定序；`trr^RNAi`（N=5）、`Set1^RNAi`（N=4）與對照（N=5）於 NovaSeq 6000（Tecan，100 bp PE）定序 | **兩批使用完全不同的建庫試劑、定序平台、讀長與單／雙端格式**，跨 COMPASS 比較（S4G–J）受技術批次干擾 | 雖各自配有同批次基因背景對照，但跨複合體轉錄本重疊數與靈敏度不可直接視為等權 |
| **RNAi 敲低效率與盲測** | 僅對 *Ldh* 以 `Ldh::GFP` 染色定量敲低（圖 6B）；`GlyP`、`PyK`、`Pdp`、`Cs1` 僅以普遍性 `Act-Gal4` 致死性做間接驗證（p. 13） | 全文 `grep` `blind` 零命中，**未報告行為、FUNCAT 或 FRET 手動選取 ROI 是否盲測**；亦未在單葉解析度定量 `GlyP`/`PyK` 敲低效率（作者於 p. 13 自陳不能完全排除糖解作用） | 對 `GlyP`/`PyK` 的陰性結果應視為「單一 RNAi 未見效」，不可過度宣稱為完全否定糖解 |
| **單親本對照與基因型** | 方法節 p. 17 稱 `Gal80^ts` 實驗均做過 `Gal4/Gal80` 與 `UAS-RNAi/+` 單親本溫度對照且記憶正常 | **圖 1A、4E、7C 僅繪製相對 MI（無個別單親本柱與誤差線，原始數據在未取得之 S1/S4/S5 Fig 與 S1 Data）**；圖 6C 僅比對有 `R14H06-Gal4` 的四組，未畫無 Gal4 單親本 | 整體設計採同基因背景雜交（v60000、attP2、attP40 等）屬嚴謹，但主圖呈現「相對 MI 單柱」隱藏了基準 MI 與離散度 |

### 3.3 單篇自身不一致與稽核清單

1. **⚠️ 圖 2A 韋恩圖加總矛盾（429 vs 425）**：圖 2A 左側控制組 `76 + 76 = 152`（吻合 `N=152`），但右側 `trx^RNAi` 圓標 `n=425`，而圓內兩區數字卻是 `76 + 353 = 429`（差 4 個基因）；正文 p. 4 亦寫 `n = 425`。
2. **⚠️ 圖 5B 重疊基因數矛盾（345 vs 395）**：圖 5B 韋恩圖與圖說（p. 10）均寫 Hr51 結合基因與 `trx^RNAi` 下調基因交集為 **345 個**，但同頁正文卻寫 `This includes 395 genes`（相差 50 個基因）。
3. **⚠️ 圖 5B 拼字錯誤**：圖 5B 右側圓標籤誤拼為 `Downregualted in trx^RNAi MBs`。
4. **⚠️ 圖 7 圖說與方法節 FRET 比值公式完全相反**：圖 7 圖說（p. 12）寫 `YFP/CFP`，與「結合後失去 FRET 活性→高比值代表低乳酸、低比值代表高丙酮酸」的判讀方向一致；但方法節 p. 21 卻寫 `the corrected CFP channel is divided by the corrected YFP channel`（正好倒數，若按方法節公式算，圖 7A–B 方向將完全顛倒）。
5. **⚠️ 討論節 p. 14 圖號誤引**：討論節寫 `disrupting the entrance of pyruvate into the TCA cycle also impairs courtship LTM (Fig 6D)`，但圖 6 根本沒有 D 分格，實為 **圖 7C**。
6. **⚠️ 圖 6B 畫面殘留雜字**：圖 6B 中列（`trx^RNAi`）的 Fas2 與 Ldh::GFP 影像交界處誤殘留一行小黑字 `Ldh^RNAi`。
7. **⚠️ FUNCAT 方法節漏寫 MBα 葉**：方法節 p. 18 僅稱自 MBγ 葉中層切片量測平均強度，未提及 MBα 葉，但圖 2E 與圖 6A 皆同時定量並呈現 MBα 與 MBγ 兩葉。
8. **⚠️ `Mnn1^RNAi-1` 的 STM 缺陷與整體結論張力**：摘要與結論強調 Trx-COMPASS 專一調控 LTM 而非 STM，但圖 1A 上半兩條 `Mnn1` RNAi 中，`Mnn1^RNAi-1` 其實造成約 50% 的顯著 STM 下降（`***`，正文 p. 3 有提及但歸因於單一品系差異，未進一步釐清是否脫靶或較強敲低）。
9. **⚠️ 圖 2E 圖面與圖說品系編號矛盾**：圖 2E 兩張點圖的 x 軸標為 `trx^RNAi-1`，但同圖圖說（p. 6）卻寫 `{trx-RNAi-2}v60000`（且基因型括號多出未配對的 `)`）。
10. **⚠️ 圖 3A–B 顯著閾值正文與圖說矛盾**：正文 p. 6 寫 `FDR < 0.05, Fold change > 1.25`，但圖 3 圖說（p. 7）寫 `FDR < 0.01 and Fold change > 1.25`。
11. **⚠️ 正文 p. 4 圖號誤引 `Figs 2D and S2A`**：正文 p. 4 描述 TIG 表現量升高時誤引 `Figs 2D and S2A`，實應為 `Figs 2C and S2A`（圖 2D 為 GO 富集）。
12. **⚠️ `Set1^RNAi`/`trr^RNAi` RNA-seq 對照基因型與行為未驗證品系**：方法節 p. 19 稱對照為 `{mCherry-RNAi}attP2`，但 S4G 圖說（p. 23）寫為空位點 `attP2`；另 `trr^RNAi` RNA-seq 改用第三條品系 `trr-RNAi-3`（BDSC #36916），未於圖 1A 呈現行為表型。

---

## 4. 主圖逐張解讀

### 圖 1：三類 COMPASS 複合體在求偶記憶的分工與 Trx 敲低之睡眠／節律檢定

![Raun et al. 2025 圖 1](../../assets/raun2025-fig1.jpg)
<small>圖片出處：Raun et al. (2025), *PLOS Biology* 23(1): e3003004, Fig 1（doi:10.1371/journal.pbio.3003004；CC BY）。</small>

- **原圖呈現**：(A) 以 `R14H06-Gal4` 分別敲低 `Set1`、`trr`、`trx` 與 `Mnn1` 各兩條 RNAi 的求偶 STM（上）與 LTM（下）相對 MI；(B) 搭 `tubP-Gal80^ts` 區分幼蟲／蛹期（29 °C→18 °C）與成蟲期專一（18 °C→29 °C）敲低 `trx` 與 `Mnn1` 的 LTM；(C) `mCD8::GFP` 顯示 `trx^RNAi` 蕈狀體形態正常；(D–F) DAM5M 量測總睡眠（`Con` 約 1,000 min vs `trx^RNAi` 約 890 min，`**`）、每日活動量（n.s.）與自由運行週期 `Tau`（約 23.7 h vs 23.6 h，n.s.）。
- **解讀與證據評價**：
  - (A) 顯示 `Set1` 與 `trr` 敲低同時破壞 STM 與 LTM（`trr` 在 STM 甚至呈負值，約 −0.25），而 `trx` 兩條 RNAi 皆保留正常 STM（約 0.80 與 1.15，n.s.）且專一損害 LTM（約 0.33 與 0.35，`*`／`**`）。但 `Mnn1^RNAi-1` 在 STM 明確下降至約 0.52（`***`），使「整個 Trx-COMPASS 皆不影響 STM」的說法出現內部張力；且 (A)(B) 皆採無誤差棒的相對 MI 單柱，無法由主圖直接判讀原對照組基準 MI。
  - (B) 漂亮地排除了發育缺陷假說：僅在幼蟲／蛹期敲低 `trx` 或 `Mnn1` 不影響成蟲 LTM（約 0.92 與 0.81，n.s.），成蟲羽化後才啟動敲低則明顯損害 LTM（約 0.25 `*` 與 0.22 `**`）。
  - (D) 顯示 `trx^RNAi` 總睡眠小幅但顯著下降約 110 分鐘（`**`），正文 p. 4 引用 S1C 指出差異全集中於**夜間（暗期，dark period）**、白天正常；不過本篇未檢驗「夜間少睡約 110 分鐘」是否與隔日 LTM 下降存在因果關聯（見 [[c-sleep-regulation]]）。

---

### 圖 2：Trx 敲低不阻斷訓練誘導基因，反而下調轉譯基因並損害 γ 葉基礎蛋白質合成

![Raun et al. 2025 圖 2](../../assets/raun2025-fig2.jpg)
<small>圖片出處：Raun et al. (2025), *PLOS Biology* 23(1): e3003004, Fig 2（doi:10.1371/journal.pbio.3003004；CC BY）。</small>

- **原圖呈現**：(A) 求偶訓練後 1 h 的 INTACT RNA-seq 訓練誘導基因（TIGs）韋恩圖；(B) 訓練誘導基因的 GO 富集氣泡圖；(C) 152 個對照組 TIGs（左）與 152 個隨機基因（右）在未受訓／受訓之正規化表現量；(D) `trx^RNAi` 蕈狀體上調（左）與下調（右）基因之 GO 富集；(E) FUNCAT 非典型胺基酸標記（10 mM ANL 餵食 4 天）定量 MBα 與 MBγ 葉新生蛋白質（標準化於 `MetRS*::GFP`）。
- **解讀與證據評價**：
  - (A)(C) 顛覆了「表觀遺傳因子缺失＝無法啟動活動誘導基因」的直覺：`trx^RNAi` 在未受訓基線時就已使 152 個 TIGs 整體升高（`****`），訓練後更進一步升高（`****`），甚至誘導出更多基因（圖上標 `n=425`，但 `76 + 353 = 429` 存在算術誤差）。這與 [[s-jones-2026-bap60-swi-snf-ltm]] 敲低 SWI/SNF 導致活動誘導失敗的模式截然不同。
  - (D) 揭示 `trx^RNAi` 下調的 861 個基因高度富集於細胞質轉譯、tRNA 胺醯化、轉譯起始與 rRNA 加工；(E) 的 FUNCAT 直接在蛋白層次驗證此預測，但效應具嚴格分葉專一性：**僅在 MBγ 葉顯著下降（由約 0.95 降至約 0.58，`****`），MBα 葉無顯著差異（約 1.85 vs 1.58，n.s.）**。需注意 FUNCAT 餵食 ANL 長達 4 天，量的是「未受訓成蟲的基礎穩態轉譯累積量」，而非訓練後數小時內的新生蛋白突增。

---

### 圖 3：以 MB 專一 H3K4me3 ChIP-seq、ATAC-seq 與 S2 細胞 Trx 結合圖譜篩出 10 個直接目標基因

![Raun et al. 2025 圖 3](../../assets/raun2025-fig3.jpg)
<small>圖片出處：Raun et al. (2025), *PLOS Biology* 23(1): e3003004, Fig 3（doi:10.1371/journal.pbio.3003004；CC BY）。</small>

- **原圖呈現**：(A)(B) `trx^RNAi` vs 對照蕈狀體之 H3K4me1（6 降／4 升）與 H3K4me3（48 降／15 升）差異波峰火山圖（正文寫 FDR < 0.05、圖說寫 FDR < 0.01）；(C) 同時滿足「H3K4me3 下降＋MB 開放染色質內具 S2 細胞 Trx 結合＋RNA-seq 表現下降」之 10 個直接目標基因（*Dgp-1*、*Gp93*、*Hr51*、*JhI-21*、*Ldh*、*MFS3*、*Ppa*、*Vsx2*、*Xrp1*、*CG15747*）的正規化讀序數點圖；(D) 該 10 個基因的 ATAC-seq（綠）、Trx ChIP-seq（紫）與對照紅／`trx^RNAi` 藍 H3K4me3 軌道。
- **解讀與證據評價**：
  - 儘管 `trx^RNAi` 下調了 861 個基因，H3K4me3 顯著下降的波峰僅 48 個（H3K4me1 更僅 6 個），且全數 10 個候選目標基因在 `trx^RNAi` 後均僅為**部分下降**（例如 *Ldh* 約由 3,100 降至 1,300、*MFS3* 約由 700 降至 330），並非完全歸零——支持作者「Trx 屬促進維持因子而非唯一指令開關」的詮釋。
  - 軌道 (D) 清楚顯示 H3K4me3 波峰坐落於轉錄起始點（TSS）下游並緊鄰 Trx 結合峰，但 Trx 軌道來自胚胎來源的 S2 細胞公開資料（`GSE24521`），而非成蟲蕈狀體實測，此一步驟的細胞專一性仰賴 MB ATAC-seq 重疊做過濾。

---

### 圖 4：四個蕈狀體富集之 Trx 目標基因的表現定位與求偶記憶需求

![Raun et al. 2025 圖 4](../../assets/raun2025-fig4.jpg)
<small>圖片出處：Raun et al. (2025), *PLOS Biology* 23(1): e3003004, Fig 4（doi:10.1371/journal.pbio.3003004；CC BY）。</small>

- **原圖呈現**：(A) 四個在蕈狀體（MB）相較整頭（WH）富集逾 2 倍的 Trx 目標基因（*Dgp-1*、*Hr51*、*Ldh*、*MFS3*）與四個已知 MB 標記基因（*Dop1R2*、*ey*、*prt*、*rut*）之核內 RNA 讀數比較（全 `****`）；(B) 整頭與蕈狀體全基因表現排序曲線；(C) `Ldh::GFP` 與抗 Fas2 共染顯示 Ldh 蛋白高度集中於 MBγ 葉而幾乎不見於 MBα 葉；(D) `Hr51::GFP` 與抗 Dac 共染顯示 Hr51 專一集中於 KC 細胞核；(E) 敲低四個基因的求偶 STM（深灰）與 LTM（淺灰）相對 MI（其中 `Hr51^RNAi` 採成蟲專一 `Gal80^ts`）。
- **解讀與證據評價**：
  - (C) 是本篇最關鍵的解剖發現之一：**Ldh 蛋白在蕈狀體內呈現高度 γ 葉專一性**（與抗 Fas2 標記的 α 葉垂直分支明顯錯開），直接呼應圖 2E 中 FUNCAT 轉譯下降只發生在 γ 葉而非 α 葉的空間格局。
  - (E) 清楚區分兩類下游效應：*Dgp-1*、*Ldh*、*MFS3* 敲低皆不損 STM（相對 MI 約 1.14、0.77、1.12，n.s.）而專一損害 LTM（約 0.33、0.35、0.49，`*`）；*Hr51* 則即便避開發育期改以成蟲專一敲低，仍同時摧毀 STM（負值約 −0.17，`****`）與 LTM（約 0.44，`**`），顯示 *Hr51* 的成蟲調控範圍比 Trx 更廣。須留意 *Dgp-1*、*MFS3* 與 *Hr51* 均僅使用單一 RNAi 品系（僅 *Ldh* 在 S4E 有第二條獨立 RNAi 複驗）。

---

### 圖 5：Hr51 結合所有四個 Trx 目標基因並與 `trx^RNAi` 下調之轉譯基因高度重疊

![Raun et al. 2025 圖 5](../../assets/raun2025-fig5.jpg)
<small>圖片出處：Raun et al. (2025), *PLOS Biology* 23(1): e3003004, Fig 5（doi:10.1371/journal.pbio.3003004；CC BY）。</small>

- **原圖呈現**：(A) MB ATAC-seq（綠）與公開 Hr51 ChIP-seq（`ENCSR555TTB`，紫）在 *Dgp-1*、*Hr51*、*Ldh*、*MFS3* 基因座之軌道；(B) 左為 Hr51 結合基因（n=4,025）與 `trx^RNAi` 下調基因（n=861）的韋恩圖（交集標 345，超幾何檢定 *p* < 1.45×10⁻¹³），右為該 345 個重疊基因的 GO 富集氣泡圖（最高為細胞質轉譯、tRNA 胺醯化與胺基酸活化）。
- **解讀與證據評價**：
  - (A) 顯示 Hr51 結合峰與自身及另三個 Trx 目標基因的 MB 開放染色質高度重合，支持 Hr51 自我活化並與 Trx 協同維持目標基因的「終端選擇子（terminal selector）」假說；但同樣受限於 Hr51 ChIP-seq 非成蟲蕈狀體原位實測。
  - (B) 存在兩處明顯編輯瑕疵：圖上與圖說皆為 **345** 個重疊基因，正文 p. 10 卻誤寫為 **395** 個；圖中右側標籤亦誤拼為 `Downregualted`。

---

### 圖 6：Ldh 維持 γ 葉轉譯能力，且在 `trx^RNAi` 蕈狀體中過表現 Ldh 足以拯救長期記憶

![Raun et al. 2025 圖 6](../../assets/raun2025-fig6.jpg)
<small>圖片出處：Raun et al. (2025), *PLOS Biology* 23(1): e3003004, Fig 6（doi:10.1371/journal.pbio.3003004；CC BY）。</small>

- **原圖呈現**：(A) `Ldh^RNAi` 與 `MFS3^RNAi` 的 FUNCAT 轉譯定量（MBγ 與 MBα 葉）；(B) `Ldh::GFP` 蛋白訊號定量顯示 `trx^RNAi`（`***`）與 `Ldh^RNAi`（`****`）皆顯著降低 MBγ 葉 Ldh 蛋白；(C) 救援實驗：在 `trx^RNAi` 蕈狀體共同表現 `UAS-mCD8::GFP`（紅）或 `UAS-Ldh`（黃）之未受訓（N）／受訓（T）求偶指數（中）與記憶指數（右）。
- **解讀與證據評價**：
  - (A) 證實代謝酵素 *Ldh* 的缺失會直接壓低 MBγ 葉蛋白質轉譯（約由 0.95 降至 0.65，`**`）且不影響 MBα 葉（n.s.），而同樣損 LTM 的 `MFS3^RNAi` 對兩葉轉譯皆無影響（n.s.）——表示 Trx 下游至少存在「仰賴轉譯（Ldh）」與「不靠整體基礎轉譯（MFS3）」兩條以上分支。
  - (C) 是全篇最強的因果證據：對照組 `UAS-mCD8::GFP` 下，`trx^RNAi` 使受訓與未受訓 CI 喪失差異（n.s.），MI 由約 0.42 跌至約 0.16（`*`）；改為共表現 `UAS-Ldh` 後，`trx^RNAi` 恢復高度顯著的受訓抑制（`****`），MI 回升至約 0.32，與對照組約 0.39 無顯著差異（n.s.）。值得注意的是，兩組配對的未受訓基線 CI（`UAS-mCD8::GFP` 組內與 `UAS-Ldh` 組內）均無顯著差異（`n.s.`；圖上未做跨組基線比較），排除了同背景內的單純求偶動機異常。

---

### 圖 7：Trx 與 Ldh 維持 MBγ 葉高乳酸／低丙酮酸儲備，且求偶長期記憶依賴丙酮酸進入 TCA 循環而非糖解

![Raun et al. 2025 圖 7](../../assets/raun2025-fig7.jpg)
<small>圖片出處：Raun et al. (2025), *PLOS Biology* 23(1): e3003004, Fig 7（doi:10.1371/journal.pbio.3003004；CC BY）。</small>

- **原圖呈現**：(A) MBγ 葉 Laconic FRET 比值（對照約 2.35，`trx^RNAi` 約 2.55 `*`，`Ldh^RNAi` 約 2.75 `****`；比值升高＝乳酸下降）；(B) MBγ 葉 Pyronic FRET 比值（對照約 1.88，`trx^RNAi` 約 1.73 `***`，`Ldh^RNAi` 約 1.76 `*`；比值下降＝丙酮酸上升）；(C) 敲低糖原分解（`GlyP`）、糖解（`PyK`）與乳酸／丙酮酸進入 TCA 循環酵素（`Ldh`、`Pdp`、`Cs1`）的求偶 LTM 相對 MI，及右側代謝路徑示意圖。
- **解讀與證據評價**：
  - (A)(B) 方向完全互補（乳酸降＋丙酮酸升），支持穩態下 MBγ 葉的 Ldh 主要維持高乳酸池而非反向消耗乳酸；且正文提及 MBα 葉無變化（S5B）、`MFS3^RNAi` 不影響乳酸（S5C），與 Ldh 的 γ 葉專一表現高度一致。
  - **關鍵保留**：(A)(B) 均取自 **4% PFA 固定 30–45 min 後的腦切片**（p. 21），且方法節寫的 `CFP/YFP` 與圖 7 圖說寫的 `YFP/CFP` 互為倒數。雖然作者在 S5A 以 40 mM 外源乳酸浸泡驗證感測器在固定流程下仍具反應，但固定態讀數無法反映訓練鞏固期的動態代謝通量。
  - (C) 顯示敲低丙酮酸去氫酶磷酸酶（`Pdp`，`***`，相對 MI 約 0.42）與檸檬酸合成酶（`Cs1`，`**`，約 0.44）皆專一損害 LTM（S5E 示 STM 正常），而 `GlyP`（約 1.26）與 `PyK`（約 0.77）無顯著影響（皆為單一 RNAi）。此結果將庫內原本僅在嗅覺記憶 α/β 葉建立的「不靠糖解、靠 TCA 循環供能」原則延伸至求偶記憶，並提出「α/β 葉用丙胺酸、γ 葉用 Ldh 乳酸池」的分葉代謝身分假說。

---

## 5. 與庫內既有知識的關聯

- **延伸 [[c-energy-metabolism-memory]]**：本篇為本庫**第一篇**針對**求偶長期記憶**與 **MBγ 葉乳酸／Ldh** 提供代謝證據的來源，與 ESPCI 團隊在嗅覺記憶中以 α/β 葉丙胺酸（[[s-frances-2026-sugar-sensor-ltm]]、[[s-roussel-2026-nadph-flim-metabolism]]）及 β′2 脂肪酸氧化（[[s-pavlowsky-2025-fatty-acid-oxidation-memory]]）形成分葉對照；但本篇 Pyronic／Laconic 採固定腦靜態比值，與 Francés 2026 的疊氮鈉阻斷活體消耗斜率屬不同量測架構，不可直接數值並比。
- **同實驗室三部曲（[[e-intact]]、[[e-r14h06-gal4]]）**：與 [[s-jones-2025-memory-transcriptome-time-course]]、[[s-jones-2026-bap60-swi-snf-ltm]] 同屬 Kramer 實驗室，皆採 `R14H06-Gal4`＋INTACT＋求偶制約，三篇分別解析了「活動誘導轉錄時序」、「SWI/SNF（Bap60）調控活動誘導基因」與「Trx 表觀遺傳維持穩態代謝／轉譯能力」三層機制。
- **補充 [[c-sleep-regulation]]**：本篇以 DAM5M、5 分鐘靜止閾值量測 `trx^RNAi` 總睡眠小幅下降約 110 min（集中於夜間／暗期，白天正常），為本庫第 11 筆系統化睡眠讀數。
- **補充 [[c-courtship-conditioning]]**：提供完整的求偶 STM（1 h＋1 h）／LTM（7 h＋20 h）與 10,000 次自助重抽統計案例。

---

## 6. 限制與未解問題

1. **未直接量測訓練期間的乳酸動員**：目前僅知未受訓穩態下 MBγ 葉有 Ldh 依賴的乳酸池，未證明求偶訓練後該乳酸池確實被轉回丙酮酸並流入粒線體 TCA 循環（作者於 p. 15 自陳目前技術上無法在求偶鞏固期即時量測乳酸通量，並保留乳酸作為訊號分子或組蛋白乳酸化修飾的替代假說）。
2. **固定腦 FRET、單切片手動 ROI 與比值公式矛盾**：4% PFA 固定 30–45 min 的腦切片是否保留真實活體代謝物濃度梯度、僅取單張 1 μm 切片手動框選 ROI（且未盲測）之偏差，以及方法節 `CFP/YFP` 與圖說 `YFP/CFP` 之筆誤，仍待原實驗室或獨立活體造影驗證。
3. **多數下游敲低與 `UAS-Ldh` 救援未加 `Gal80^ts`，且救援組未驗轉譯與乳酸恢復**：僅 `trx`、`Mnn1`、`Hr51` 進行了成蟲專一 `Gal80^ts` 控制，`Dgp-1`/`Ldh`/`MFS3`（圖 4E）、代謝酵素（圖 7C）與 `UAS-Ldh` 救援（圖 6C）均為全期持續表現，無法完全排除發育期累積效應；此外，並未在 `trx^RNAi + UAS-Ldh` 救援組實測 FUNCAT 轉譯或 Laconic 乳酸是否同步恢復，亦未對 `Dgp-1^RNAi` 或 `Hr51^RNAi` 執行 FUNCAT。
4. **γ 葉外部燃料來源未知**：α/β 葉由膠細胞輸入丙胺酸，但 MBγ 葉用來合成並維持乳酸池的碳源從何而來（膠細胞轉運或自體糖解，抑或 `PyK^RNAi` 單一品系敲低不足），本篇未能回答。
5. **未下載 Supporting Information**：`S1–S5 Fig`、`S1–S5 Table` 與 `S1 Data` 未取得，故各圖確切樣本數 `n`、精確 *p* 值、對照組原始 MI、夜間睡眠細分與 `Ldh` 第二條 RNAi 數據均以正文與圖說轉述為準。

---

## 7. 相關頁面

- 概念：[[c-energy-metabolism-memory]]、[[c-courtship-conditioning]]、[[c-memory-consolidation]]、[[c-sleep-regulation]]、[[c-transcriptional-memory-trace]]
- 實體：[[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-r14h06-gal4]]、[[e-intact]]、[[e-gal80ts]]
- 來源：[[s-jones-2025-memory-transcriptome-time-course]]、[[s-jones-2026-bap60-swi-snf-ltm]]、[[s-frances-2026-sugar-sensor-ltm]]、[[s-roussel-2026-nadph-flim-metabolism]]、[[s-pavlowsky-2025-fatty-acid-oxidation-memory]]
- [[numbers]]
- 待開頁面：`e-trithorax`（Trx／COMPASS 複合體）、`e-ldh`（乳酸脫氫酶，與 [[c-energy-metabolism-memory]] 累計已提及）、`e-hr51`（核受體終端選擇子）、`e-laconic`（乳酸 FRET 感測器）、`e-pyronic`（丙酮酸 FRET 感測器，已跨兩篇使用：Francés 2026 與本篇，可於下次週日門檻回查評估開頁）、`c-funcat`（非典型胺基酸新生蛋白標記）
