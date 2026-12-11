---
title: hemibrain 連結體資料集（hemibrain）
created: 2026-11-13
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: medium
---

# hemibrain 連結體資料集（hemibrain）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **連結體（connectome）**：用電子顯微鏡（電顯）逐一追蹤神經元、畫出的接線圖，可數出兩顆細胞之間有幾個突觸。
- **neuPrint、neuprint-python**：neuPrint 是查詢 hemibrain 的網站；neuprint-python 是從程式查詢它的工具。
- **KC、MBON、DAN**：蕈狀體（mushroom body）裡代表氣味的 Kenyon 細胞；讀出 KC 訊號的輸出神經元；送出多巴胺、代表獎賞或懲罰的多巴胺神經元（PAM 群多為獎賞、PPL1 群多為懲罰）。見 [[e-kenyon-cell]]、[[e-mbon]]、[[e-dopaminergic-neuron]]。
- **區室（compartment）**：KC 軸突排成的幾條「葉」沿長度切成的一格一格，例如 α1、γ1pedc；細胞以所在區室命名（[[c-mb-compartment]]）。
- **型名（例如 SMP354）、編號（例如 MBON07）**：hemibrain 的型名多以所在腦區開頭（SMP＝上內側前大腦）；MBON07、PAM11 這類是它給的編號，Yamada 2023 對照為 MBON07＝MBON-α1、PAM11＝PAM-α1。
- **傳遞物質預測**：用訓練好的神經網路，從突觸的電顯影像判斷它用哪一種神經傳遞物質。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認；「從圖判讀」＝從圖上估讀的值。

## 是什麼

**hemibrain 是一份以電顯重建的成年果蠅半腦連結體（Scheffer et al. 2020），經 neuPrint 網站查詢。** 庫內**十一篇**用它（2026-12-08 由「八篇」更正，逐列數過）：**六篇**拿它找實驗中的細胞彼此怎麼接（Pribbenow 2022、Yamada 2023、Aso 2023、Yan 2026、Jovanoski 2023、Reyes 2026），**三篇**模型拿它定接線、分區，或借用爪數與連結權重的經驗分布（Huang 2024、Minnick 2026、Chan 2026），一篇**只拿它當第二隻腦的對照**（Ganguly 2024），**兩篇以這份資料集本身為研究對象**（[[s-li-2020-mb-connectome]] 與 [[s-chan-2026-biased-connectivity-categorization]]，見下表）。**Chan 2026 同時落在第二類與第四類，所以逐類相加會多算一次。**它只涵蓋半邊中央腦（Minnick 2026 的說明），而且庫內兩篇（Aso 2023、Yamada 2023）只用右半腦，Yamada 2023 的理由是左半腦重建不完整。Aso 2014a 寫成時它還不存在，該篇來源頁只在限制中提到「要到 2020 年的 hemibrain 才能回答哪些重疊是真突觸」，沒有使用。

## 版本與規模

| 來源 | 寫明的版本 | 用到的範圍 |
|---|---|---|
| Huang 2024 | v1.2.1 | γ1、α2、α3 三個模組的九神經元接線 |
| Pribbenow 2022 | v1.2.1（neuprint-python） | 只取狀態為 Traced 的 KC，接到 M4、M6、α′3 三型 MBON 者 |
| Yamada 2023 | 只給資料集 DOI 10.25378/janelia.12818645.v1，未寫版本號 | 右半腦；396 型中間神經元（與 MBON 及 DAN 合計至少 100 個突觸） |
| Aso 2023 | 未寫（該頁標 ？待查） | 右半腦；與 UpWiN 任一顆有 ≥ 20 個連結的上下游 |
| Minnick 2026 | 未寫 | 只用它的區室對應表；模擬本身跑的是另一份連結體 BANC |
| Ganguly 2024 | 未寫版本號（該頁標 ？待查） | 只當**對照**資料集：把 FlyWire 左半腦的視覺投射神經元與局部視覺中間神經元轉到 JRC2018F 模板後，用 NBLAST 對 hemibrain 全庫比對（對到的是 hemibrain 右半腦） |
| Li 2020 | **v1.1**（寫明；論文另承諾該版本永久保留） | 右半腦；蕈狀體相關的整塊——蕈狀體內有分枝的神經元、MBON 的下游、DAN 的上游 |

**整份資料集約 22,500 顆神經元**（[[s-li-2020-mb-connectome]] 正文引 Scheffer et al. 2020）。**這是整個 hemibrain 的數，不是蕈狀體的**：其中約 **2,600 顆**在蕈狀體內有軸突或樹突，約 **1,500 顆**在 MBON 下游（門檻 10 個突觸），約 **3,200 顆**在 DAN 上游（門檻 5 個突觸），Li 2020 說這三者合計約占中央腦神經元的三分之一。**整份資料集有多少突觸，庫內仍沒有任何來源頁寫出：？待查。** 各篇引用的數字見 [[numbers]]（Pribbenow 2022、Aso 2023、Yamada 2023、Minnick 2026 各節）。

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-huang-2024-dopamine-memory-dynamics]] | 依 v1.2.1 定模型接線，兩神經元間少於 5 個突觸設為 0；非零權重全由擬合決定，不參考突觸數 | 接線顯示 γ1pedc 的 MBON 有一條抑制性連線接到 α3 的 DAN，作者據此推論並檢驗「訓練後它放鬆對 α3 DAN 的抑制」 |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | v1.2.1，對每個接到 M4、M6、α′3 MBON 的 KC 釋放點，數它同時接到幾個突觸後對象 | 眾數 3–4 個，比例約 0.30–0.35（※ 從圖判讀）；共同接收者含其他 KC、MBON、DAN、[[e-apl-neuron]] 與 [[e-dpm-neuron]] |
| [[s-yamada-2023-second-order-conditioning]] | 右半腦查 MBON-α1 到 DAN 的兩跳路徑，配合傳遞物質預測；並以 hemibrain 的型別細胞總數當作品系涵蓋率的分母 | 主路 MBON-α1 →（SMP353／SMP354）→ SMP108 → 多型獎賞 DAN，兩層都是乙醯膽鹼性；品系標到的細胞數對 hemibrain 總數：α1 5／7、γ5＋β′2a 16／30、β1＋β2 12／22、γ4 11／23 |
| [[s-aso-2023-upwind-neurons]] | 以 MCFO 單細胞影像（[[e-mcfo]]）比對 hemibrain 神經元，找出品系 SS33917 標到的細胞並查其上下游 | 對到 11 顆、5 型：SMP353（1）、SMP354（3）、SLP400（3）、SLP399（2）、SMP348（2）；MBON-α1 → SMP354 共 268 個突觸 |
| [[s-minnick-2026-untrained-connectome]] | 借用 hemibrain 的區室圖，決定 BANC 模型中哪些 KC→MBON 連結可塑 | 可塑的是嫌惡區室的 8,377 條（MBON11–14、16–20、23、25、28、30、32–35，共 50 顆） |
| [[s-li-2020-mb-connectome]] | **本庫唯一一篇以這份資料集本身為研究對象的來源**（其餘六篇都是拿它當工具查某條線在不在）。把 hemibrain:v1.1 裡與蕈狀體有關的那一整塊撈出來重新分型、數連結，並自陳資料的缺陷 | 整份資料集約 22,500 顆神經元；KC 重分成 14 個亞型共 1,927 顆（[[e-kenyon-cell]]）；MBON 從 22 型改成 34 型（[[e-mbon]]）；15 個區室底下有 40 個 DAN 亞型／功能群（[[c-mb-compartment]]）；MBON 下游約 1,550 顆、其中約 600 顆收兩型以上 |
| [[s-ganguly-2024-visual-inputs-to-kc]] | 本庫**第一篇把 hemibrain 當對照、而非主資料集**的來源。主資料是 FlyWire 全腦；hemibrain 用來檢查「主要視覺輸入在第二隻腦裡是不是同一批」 | 66% 的 VPN／LVIN 找到 NBLAST > 0.5 的對應（⚠️ 此比例與該篇圖 7A 的直方圖對不上，見該頁問題與限制第 8 條）；兩份資料的突觸數「高度相關」但**論文沒給相關係數或 p 值**；hemibrain 的 KCγ-d 只有 99 顆，FlyWire 右半腦有 148 顆 |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | 只當工具：查 PAM-α1 與 DPM 之間的突觸連結，並以 NeuPrint 產生 3D 圖與桑基圖（圖 8A）；**版本號未寫** | 右半腦 **14 顆** PAM-α1 接到右側 DPM，逐顆突觸數正文列出 11、12、13、12、16、16、12、17、21、17（⚠️ 只有 10 個數字對 14 顆）；5 顆對左側 DPM 只有 1 個突觸、1 顆有 4 個。2026-12-01 本庫以 hemibrain v1.2 官方匯出表查證：PAM11(a1) 共 14 顆（後綴 `_R`、`_L` 各 7），全部接到右側 DPM，突觸數 7–21、合計 200，Yan 2026 的 10 個數字都在其中；Yamada 2023 的 7 最可能只算了 `_R` 一半（※ 推論）。見 [[syn-contradictions]] 1.18（已查證，不算矛盾） |
| [[s-jovanoski-2023-reward-seeking-despite-punishment]] | 只當工具，但**版本號寫得最清楚的一篇**（v1.2.1）：撈出 β′2（PAM02、PAM05、PAM06）、γ4（PAM08）、γ4<γ1γ2（PAM07）、γ5（PAM01）、γ5β′2a（PAM15）共 86 顆 DAN 的全部樹突上游 | 1,996 顆上游神經元（已排除 KC、其他 PAM、PPL、APL、DPM 與三型提供軸突對軸突輸入的 MBON：MBON05、MBON11、MBON09），其中 1,718 顆連到 β′2 或 γ4。上游集群只連一格的占多數（40 群只連 β′2、8 群只連 γ4、33 群只連 γ5），同時連 β′2 與 γ4 的只有 24 群、其中只有 2 群是 SEZ 輸出神經元。**全部落在葉外，屬於本頁下一節所說要打折的那一類** |
| [[s-reyes-2026-vpm3-sleep-arousal]] | 只當工具：查章魚胺神經元 OA-VPM3（**hemibrain 編號 329566174、5813061260**）的輸入與輸出，依突觸數排序；**版本號未寫、查詢門檻未寫** | 前幾名輸出含兩型 MBON、數類 KC 與數群多巴胺神經元，最強輸入來自扇形體神經元（FB6A、FB6C）。**全部的排名與突觸數都在未取得的表 S1 裡**，正文與圖 6B 的放射狀圖都沒有印數字，所以本庫無法登記任何突觸數。⚠️ 該篇討論節改用 FAFB，互惠夥伴寫成 FB6A 與 FB6D，與結果節的 FB6C 不同 |
| [[s-chan-2026-biased-connectivity-categorization]] | **v1.2.1（寫明）** | 50 型單小球嗅覺 PN → 全部 KC 的連結矩陣（門檻：權重 > 4），以及鈕扣的三維座標（用來算 Wasserstein 距離）；另以 male-cns v0.9 複驗。**庫內第一篇把 hemibrain 與雄性連結體並列的來源** |
| [[s-wang-2026-hunger-aggression-mbon11]] | **v1.2.1**。畫 MBON11 的上下游接線圖（圖 3b，**排除 Kenyon 細胞**），線寬取突觸數的對數；另與 FlyWire v783 畫同一張圖（補充圖 3b）；以 [[e-navis]] 重建骨架 | 排除 KC 後 **PPL101 是 MBON11 最大的單一輸入（1,964 個突觸）**；MBON11 往上原腦 3,751、往 MBON^feedback^ 1,521。**本庫從兩張圖逐條並列算出 hemibrain 與 FlyWire 的突觸數差距可達 17 倍**（MBON11 → 扇形體 208 對 12），而論文從未把兩張圖並列或討論差異（見該來源頁 3.11） |
| [[s-wang-2026-sp-convergence-divergence]] | 用 v1.2.1 右半腦定義「上原腦神經元」（SPIN）這個族群，並在單一細胞上做逐突觸的測地距離分析 | 三道門檻：在 SMP／SIP／SLP／CRE 任一處有突觸的片段 **11,288** → 突觸總數 ≥ **75** 者 **9,384** → 其中 **> 85%** 突觸落在上原腦四區者 **1,411**，即本篇的 SPIN。**1,411 顆分屬 585 型，直方圖的加權和與總數完全吻合**（見 [[numbers]]）。連結門檻一般為 ≥2 個突觸。作者另以 [[e-flywire]] v783 兩側腦（2,844 顆）做對照，而**兩份資料的傳導物質組成差很多（多巴胺 16% vs ≤3%），論文未討論** |
| [[s-cheng-2025-hybrid-pn-kc-networks]] | **v1.2.1（右半腦，門檻 ≥ 3 突觸，排除 VP 球）**。分析 52 嗅小球、106 uPN 與 1,745 KC 的 L 形混合連結與三腦區（AL／CA／LH）空間分布，並以 [[e-fafb]] 複驗 | 在保留每個嗅小球與每顆 KC 總連結數的洗牌（1,000 次）下，測出 Cluster 1（21 球）集中連 γ、Cluster 3（15 球，93% 食物）發散並偏好 α/β（$r = -0.96$）；並指出 hemibrain 的 γ KC 爪數是 FAFB 的 ~1.94 倍、α/β 細胞數是 1.69 倍，降採樣至 Caron 2013 或 FAFB 規模可重現前人差異 |

## 已知的問題

- **重建完整度在腦區之間差很多，而差的那一半正是蕈狀體以外的部分。**（[[s-li-2020-mb-connectome]] 自陳，**引用 hemibrain 時最該打折的一條**）蕈狀體葉內的校對極為徹底：**超過 80% 的電腦預測突觸被指派給了已辨識的神經元**；但原文緊接著寫「in other brain regions, where MBON outputs and DAN inputs lie, reconstruction was often much less complete」，在那些區域**無法估計被標出的突觸能代表多少真實連結**。這削弱的是哪一類引用：凡是**數「某顆細胞在蕈狀體之外收到誰的輸入」或「MBON 的輸出落在哪些腦區」**的結果都要打折——Li 2020 自己約有一半的結果落在這一邊（DAN 的上游分析、MBON 的輸出腦區分布、MBON→扇形體、MBON→下行神經元）；而**只數葉內連結**的結果（KC→MBON、DAN→KC、區室內部的接線）不受這一條影響。庫內既有的引用裡，Yamada 2023 的 MBON-α1→中間神經元→DAN 兩跳路徑與 Aso 2023 的 UpWiN 上下游都落在葉外，屬於要打折的一類。
- **只用右半腦。** Yamada 2023 的 SMP108 左右各一顆、軸突跨到對側（圖 4E、F），但連結數只取自右半腦，跨側輸入在資料裡看不到；行為與生理實驗卻是雙側的腦。[[s-li-2020-mb-connectome]] 的理由寫得最明確：**左半腦的連結不完整**，所以它的 DAN 上游分析與全部亞型分群都只用右半腦。
- **只取 Traced 的細胞會低估。** Pribbenow 2022 排除未完成追蹤的 KC，夥伴數可能偏低（※ 推論：重建不完整只會漏算，不會多算；該篇未討論）。
- **拿 A 資料集的分區表標 B 資料集。** Minnick 2026 用 hemibrain 區室圖選 BANC 的可塑連結，兩者型別是否一一吻合，該篇沒有交代：？待查。
- **接線不等於權重。** Huang 2024 只用 hemibrain 決定「接不接」，強弱全靠擬合；不能把該模型的權重讀成突觸數的結果。
- **型別細胞數當分母要小心。** Yamada 2023 的「5／7」是本庫推論的讀法（※ 推論，見該頁）：品系標到 5 顆、hemibrain 該型共 7 顆。
- **視葉沒有被完整重建，所以視覺輸入的身分查不出來。** [[s-ganguly-2024-visual-inputs-to-kc]] 的引言明說：先前用 hemibrain 做的分析能看出有視覺投射神經元伸進蕈狀體萼部，**但因為視葉沒有被完整重建（原文 `the lack of comprehensive reconstruction of the optic lobe neuropils`），那些神經元是誰無法確定**（2026-11-26 更正：本頁先前寫成「沒有重建」，而該篇同一句就說 hemibrain 裡辨認出了髓質、小葉、aMe 的 VPN）。這是該篇改用 FlyWire 全腦連結體的直接理由，也獨立支持本頁「只涵蓋半邊中央腦」的寫法。**但這句話要帶上 [[s-li-2020-mb-connectome]] 自己的分寸，否則會過強。** 該篇寫小葉（LO）大致包含在 hemibrain 裡、髓質（ME）不在，並緊接著說「**在許多情況下，我們能夠藉由把神經元片段與它們在 FAFB 或光學顯微影像中的完整對應體比對，來確定地標註髓質視覺投射神經元**」——它的圖 10 圓餅只把 0.9% 歸為「無法判定來自髓質或小葉」、1.6% 歸為「離開體積、身分未定」。**然而同一段緊接著寫「we have little definitive insight into the type of visual information conveyed by their VPN inputs.」** 兩句合起來是：**來源腦區確認到了，細胞身分與它們在傳什麼視覺訊息沒有。** 引用時不要只取一半。
- **食道下區（SEZ）也不在體積內。** [[s-li-2020-mb-connectome]] 說 SEZ 是 DAN 輸入的主要來源之一，而 SEZ 輸出神經元的樹突形態只能去 FAFB 補。
- **已辨識的下行神經元只有一小部分。** [[s-li-2020-mb-connectome]] 的圖 42 圖說：hemibrain v1.1 只辨識出**約 15% 的下行神經元、約 50 個型**（同篇正文另一處寫「at most one-third」，⚠️ 單篇自身不一致）。任何「只有某某下行神經元收到某輸入」的陳述，分母都只有這一小部分。
- **版本不一。** 七篇中只有三篇寫明版本（兩篇 v1.2.1、Li 2020 為 v1.1）；其餘四篇的突觸數無法確定與 v1.2.1 可比。

## 相關

- 另一套連結體與工具：[[e-fafb]]（另一份成蟲全腦電顯體積）、[[e-neuprint]]（查詢 hemibrain 的介面與 Neo4J 後端）、[[e-catmaid]]（FAFB 與幼蟲電顯的追蹤平台）、[[e-nblast]]、[[e-mcfo]]
- 細胞：[[e-mbon-alpha1]]、[[e-mbon-gamma1pedc]]、[[e-kenyon-cell]]、[[e-apl-neuron]]、[[e-dpm-neuron]]
- 概念：[[c-second-order-conditioning]]、[[c-sparse-coding]]、[[c-neurotransmitter-prediction]]
- 主題：[[t-mbon-dan-feedback]]、[[t-mbon-to-action]]
- 來源：[[s-li-2020-mb-connectome]]（**以這份資料集本身為研究對象**）、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-yamada-2023-second-order-conditioning]]、[[s-aso-2023-upwind-neurons]]、[[s-minnick-2026-untrained-connectome]]、[[s-ganguly-2024-visual-inputs-to-kc]]（當對照資料集）、[[s-aso-2014-mb-architecture]]（只提及）、[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-jovanoski-2023-reward-seeking-despite-punishment]]
- 待開頁面：`e-banc`、[[e-flywire]]（[[e-fafb]]、[[e-neuprint]]、[[c-neurotransmitter-prediction]] 已開頁，移到上面各列）
