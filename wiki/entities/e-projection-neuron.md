---
title: 嗅覺投射神經元（olfactory projection neuron, PN）
created: 2026-12-08
updated: 2026-12-20
tags: [entity, active, mb-odor-coding]
confidence: medium
---

# 嗅覺投射神經元（olfactory projection neuron, PN）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **嗅葉（antennal lobe, AL）**：氣味訊號進腦後的第一站，由一顆一顆的**嗅小球（glomerulus）**組成，每個嗅小球匯集同一種嗅覺受體的感覺神經元。
- **投射神經元（PN）**：把嗅葉的訊號往上送的細胞。**單小球 PN（uniglomerular PN, uPN）**的樹突只伸進一個嗅小球；**多小球 PN** 則跨多個嗅小球。
- **萼部（calyx）**：蕈狀體（[[e-mushroom-body]]）接收輸入的那一端，Kenyon 細胞（[[e-kenyon-cell]]）的樹突在這裡。
- **鈕扣（bouton）**：PN 軸突在萼裡膨大的突觸前構造，一個鈕扣被多隻 KC 的**爪（claw）**包住，合稱**微嗅小球（microglomerulus）**。
- **側角（lateral horn）**：PN 軸突的另一個去處，見 [[e-lateral-horn]]。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝值得查證但本庫沒有來源可以回答。

## 是什麼

**PN 是蕈狀體的輸入端，也是「氣味代碼在哪一層固定、在哪一層失去固定」這個問題的分界線。** 嗅葉那一層固定得很徹底：同一個氣味在每隻果蠅點亮同一組位置固定的嗅小球；**而 PN 自己的刻板性，庫內只有一筆轉引的證據**——[[s-caron-2013-random-convergence]] 的引言寫「PN 軸突在側角的投射是刻板的」並引 Jefferis et al. 2007（本庫未收錄原文），**所以「PN 的形態在個體之間可以疊合」這種全形態的說法在庫內沒有依據**（`？待查`）。PN 的軸突離開嗅葉後**分岔**，一支進蕈狀體的萼、一支進側角——**兩者是並排的兩個去處，不是一前一後的兩站**（[[e-lateral-horn]] 特別標註過這一點，因為讀成串聯會讓整張嗅覺路徑圖錯位）。

**在萼裡，PN 的鈕扣被 KC 的爪包住。** 每顆 KC 只有幾隻爪（hemibrain：αβ 平均 5 隻、α′β′ 4 隻、γ 8 隻；⚠️ [[s-chan-2026-biased-connectivity-categorization]] 的圖 1A 圖說寫「αβ 與 α′β′ 平均 5」，與同篇方法節不一致，本頁採方法節），每隻爪抓一個鈕扣，所以每顆 KC 收到的是幾條 PN 的混合；而一顆 KC 通常要半數以上的爪同時被活化才放電（[[s-chan-2026-biased-connectivity-categorization]] 轉引 Gruntman & Turner 2013，本庫未收錄原文）。**本庫整條「氣味代碼的刻板性與個體化」主題線（[[t-stereotypy-to-individualization]]）要問的，就是這個「幾條 PN 的混合」是怎麼挑的。**

## 庫內有幾條 PN？——四個 PN 數字（表的第五列是嗅小球數，不是 PN 條數）

**這是本頁最實用的一張表。** 庫內寫到「有幾條 PN」時至少用過四個不同的數字（下表前四列），全部正確，但分母與門檻不同，**不可互相取代**；第五列是嗅小球數，放在同一張表只為了對照定義。

| 數字 | 出處 | 定義／門檻 |
|---:|---|---|
| **共約 200 條** | [[s-aso-2014-mb-architecture]] 圖 1 圖說 | 51 個嗅小球各派 3–4 條，**不設突觸門檻**。**圖說原文只寫 "a total of ∼200 PN"，「一側嗅葉」是本庫的 ※ 推論**（依 51 × 3–4 推得，見該來源頁）。這是庫內最常被轉述的一個 |
| **126 條** | [[s-li-2020-mb-connectome]] | 在 [[e-hemibrain]] 中**以 25 個突觸為門檻**支配**主萼**的 PN 條數（原文 "a threshold of 25 synapses"）（另有 2 條支配側副萼） |
| **206 條** | [[s-li-2020-mb-connectome]] 圖 9 圖說 | 同一篇、同一個主萼，**不設門檻**並逐類拆開：嗅覺 uPN 129 ＋ 嗅覺 mPN 23 ＋ 溫濕覺 mPN 35 ＋ 溫濕覺 uPN 19。**其中 54 條（35 ＋ 19）不是嗅覺的**；該篇引言另寫「約 150 條」，三個數字論文沒有在任何一處並列 |
| **102 條（50 型）** | [[s-chan-2026-biased-connectivity-categorization]] 的網路模型 | 只算**單小球** PN，50 型。**這是模型 PN 層的規模，方法節直接給定；該篇查連結體時另用「權重 > 4（即 ≥ 5 個突觸）」當門檻，而 102 這個數是不是在那個門檻下數出來的，論文沒有明寫**（`？待查`） |
| **53 個嗅小球** | [[s-caron-2013-random-convergence]] | 51 個嗅小球 ＋ 2 個感溫假小球；是連結矩陣的**欄**數（200 顆 KC 是列），圖 4 的配對矩陣為 53 × 53，而圖 3 那一軸另含一格 "other" 共 54 格。該篇追到的 200 顆 KC 裡 DA3 與 VL1 一次都沒出現 |

> **所以「50」「51」「53」這三個嗅小球數字也不是同一個量**：Chan 2026 的 50 是「有單小球 PN 的嗅小球型別數」，Aso 2014 的 51 是嗅葉的嗅小球總數，Caron 2013 的 53 是把兩個感溫假小球一起算進去的矩陣欄數。引用前先看定義欄（[[numbers]] 有逐列登記）。

## 庫內的用法

下表一列一篇，只列 PN 在該篇裡**有實質角色**的來源（「提到嗅覺路徑」不算）。視覺投射神經元是另一類細胞，見 [[e-visual-projection-neuron]]。

| 來源 | PN 在該篇的角色 | 得到什麼 |
|---|---|---|
| [[s-tamura-2010-pqbp1-pn-acquisition]] | **學習獲得分子調控之目標細胞。** 以 `GH146-GAL4` 與不標記 APL 的 `NP225-GAL4` 專一敲低轉錄／剪接因子 *dPQBP1*（對照 MB 品系 `c747`、`OK107`），並於 `dPQBP1` 突變株計數 `NP225` PN 細胞數與量化嗅葉 GFP／dNR1 強度 | `dPQBP1` 突變株之 `NP225` PN 數目正常（79.7 ± 7.0 vs WT 82.2 ± 8.6 顆／半球，n = 3）且 iACT/mACT/MZ19 投射完整，但嗅葉 GFP 降 34%、dNR1（AL/SMP）降 35%；僅 PN（非 MB）敲低 `dPQBP1` 即重現 0 h 學習缺損（約 42／50 vs 70／81，*p* < 0.01）。⚠️ 摘要稱 PN 過量表現 NR1 救援，但圖 8A 實為全中樞內源強化子 `GAL4Δ` 驅動 |
| [[s-lin-2014-apl-sparse-decorrelation]] | **當對照層，用來排除「回饋繞到上游」。** 以 `NP225-GAL4` 驅動 GCaMP3 看支配萼的 PN，同時以 `mb247-LexA` 驅動 `shi^ts1^` 阻斷全部 KC 的輸出。另以 `GH146-GAL4` 驅動報告子（該品系同時覆蓋 PN 與 APL，是 APL 交集策略的一半） | **阻斷 KC 輸出沒有提高 PN 的氣味反應**，兩組（有無 `mb247-LexA`）在升溫後都略降，降幅沒有差別（*P* ＝ 0.60），**所以回饋直接作用在蕈狀體上**。⚠️ 精確的說法是「PN 受溫度影響，但不受 KC 阻斷影響」，不是「PN 完全沒變」。論文另記 `GH146-GAL4` 標到約 **60% 的 PN，其中約 6 顆是 GABA 性的**（引 Wilson & Laurent 2005），這正是它不能單獨用來操弄 APL 的理由 |
| [[s-chan-2026-biased-connectivity-categorization]] | **整篇的主角。** 把 50 型單小球 PN 依生態意義分成 9 型「食物氣味 PN」（FPN，每半腦 14–15 顆）與 8 型「繁殖氣味 PN」（RPN，22–23 顆），在兩份連結體上問三型 KC 各自接到幾條、權重多少；再用三種 PN→KC 接線邏輯建網路模型 | αβ 與 α′β′ 接 FPN 多於洗牌組、接 RPN 少於洗牌組（*p* < 0.001 至 *p* < 0.05），**γ 兩邊都不顯著**；雌雄兩份連結體一致。模型顯示這個偏誤只對 αβ 的分類有幫助（來源頁的像素量測：增益 1.7 個百分點，論文正文沒有給數字），**對 α′β′ 與 γ 反而減分** |
| [[s-caron-2013-random-convergence]] | **逐爪追蹤 PN 的來源嗅小球**：在活腦上光標記單顆 KC，再把染料一爪一爪電穿進去逆向標出對應的嗅小球。200 顆 KC、683 條追到的輸入 | 找不到結構：重複輸入、特定配對、七種分組、無預設的 SVD 全部與洗牌相符。**唯一的結構是嗅小球分布不均勻**（DA1、DC3 各 5.1%，最低者 1–2 條），而洗牌模型把它保留了。摘要那句「不同類別的 KC 也**不像是**優先整合來自特定嗅小球組合的輸入」是 Chan 2026 直接挑戰的對象（[[syn-contradictions]] 1.28，未裁決；**引用時不要把 "do not appear to" 的 hedge 去掉**） |
| [[s-li-2020-mb-connectome]] | 在 hemibrain 上數 PN→KC 的連結矩陣，並檢驗取樣是否隨機（主成分分析 ＋ 兩種洗牌） | **不是隨機，但偏離幅度小**（相對差 9–14%），而且偏離來自 **KC 型別 × 嗅小球**的交互作用，值最突出的是 **DP1m 與 DM1**（圖 13B；該篇只給 95% CI，沒有效果量也沒有逐個嗅小球的 *p* 值）（兩者都在 Chan 2026 的 FPN 名單上）；γ 的分布比較平均。另數到 **54 條溫濕覺 PN** 進主萼與 102 顆同時收嗅覺與溫濕覺的 KC |
| [[s-aso-2014-mb-architecture]] | 解剖的座標系：嗅葉 51 個嗅小球 → 約 200 條 PN → 萼部與側角 | 庫內「約 200 條 PN」這個數字的出處。另指出**兩個副萼（vAC、dAC）都不接收嗅葉 PN 的輸入**，因此**被認為**承載非嗅覺訊息（原圖說是 "are thought to receive non-olfactory input"，不是斷言） |
| [[s-minnick-2026-untrained-connectome]] | 把連結體原樣跑成脈衝網路，量各層的活化比例與重疊度 | **PN 層就已經有 74% 活化、重疊度 0.86**——編碼不稀疏的問題不在 KC 那一層，而在嗅葉。**這兩個數是模型值，不是果蠅的量測**，而且該篇的模型有一個已登記的已知錯誤（傳遞物質自動預測把兩顆 APL 判成興奮性，見該來源頁）。作者把主因歸給「PN ↔ 膽鹼性局部神經元」的興奮迴圈，調降該迴圈增益才讓 KC 的編碼密度落回果蠅的範圍 |
| [[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]] | **囊泡池的全部影像量測都做在 PN 的萼部膨體上**（Synapsin、Rab3、Syt1、Brp 的位置與共定位） | 這一篇因此留下一個細胞型的斷層：囊泡那一側量在 PN，記憶那一側（*synj*、*rab3*、*synapsin*）操作在 KC 或泛神經元，**沒有任何一項實驗在同一種細胞上同時做到兩件事** |
| [[s-zimmerman-2026-larval-mb-laterality]] | 幼蟲的對應構造：21 顆單小球 PN 與嗅小球一對一 | 除對應 Or35a 通道的那一對之外，幼蟲 uPN 只投到**同側**的蕈狀體與側角（該篇引言，轉引他人；該篇明確掛 Berck 等 2016 的是「14 顆 mPN」與「同側突觸是對側的 18 倍」兩句）。**※ 推論：幼蟲與成蟲的 PN 規模差一個數量級**（21 顆幼蟲 uPN 對成蟲約 200 條全部 PN）——**兩個數的定義不同**（幼蟲另有 14 顆 mPN），兩邊來源都沒有做這個比較 |
| [[s-wang-2026-sp-convergence-divergence]] | 把單一嗅覺投射神經元（uPN）當成先天價值的最上游來源，用「uPN → LHON」的連結矩陣（圖 4H、4I）反推每一型 LHON 代表什麼氣味意義 | **同一型 LHON 收到的 uPN 集合本身就構成一個語意群**：LHAD1b2 收的是酵母發酵路徑上連續幾個階段的化學物，LHPV4b2 收的是毒性細菌的揮發物。作者據此主張「單一分子的好壞含糊，組合起來才指向具體的東西」。圖 4I 比較全體乙醯膽鹼性與麩胺酸性 LHON 的 uPN 輸入差異 |
| [[s-lazar-2026-olfactory-intelligence]] | **PN 是這篇的主角。** 一個嗅小球配一條 uPN，整個嗅葉被寫成 23 條平行通道；PN 的輸出同時承載兩種東西，由三型局部神經元分工抽出 | Pre-LN 的跨嗅小球突觸前抑制讓 PN 的**穩態**反應與濃度無關（＝氣味身分），Post-eLN／Post-iLN 讓 PN 的 ON／OFF **暫態**隨濃度變化（＝濃度波形）。⚠️ 通道數 23 與該篇自己引述的「嗅葉約 50 個嗅小球」差一倍以上，論文沒有解釋拿掉了哪些 |
| [[s-cheng-2025-hybrid-pn-kc-networks]] | **整篇的主角。** 從 hemibrain v1.2.1 篩出 52 嗅小球、**106 條單小球 PN**（門檻 ≥ 3 突觸，排除 VP 球）與 13 條連至 KC 的多小球 PN（MGPN，全部 164 顆中），依 $G_\gamma$ 分為三群並跨 AL／CA／LH 比較空間分布 | 在保留各嗅小球連結數的洗牌（1,000 次）下，Cluster 1（21 球，含費洛蒙）集中連 γ、Cluster 3（15 球，93% 食物）發散至三類 KC 且偏好 α/β；13 顆連到 KC 的 MGPN 也主要收 Cluster 1 輸入。空間分隔貫穿 AL、CA 與 LH（CA vs LH $r^2 = 0.61$） |

## 引用時的陷阱

1. **「有幾條 PN」要連定義一起引**（見上表）。約 200、126、102 這三個數字分別是「不設門檻（『一側』為 ※ 推論）」「主萼、門檻 25 個突觸」「模型的單小球 50 型」，**互相取代會改變結論**：例如「每顆 KC 從約 200 條裡抓 6 條」與「從 126 條裡抓 6 條」算出的組合數差很多。

2. **「單小球 PN」不等於「全部 PN」，也不等於「主萼的全部輸入」。** [[s-chan-2026-biased-connectivity-categorization]] 明寫只分析 50 個嗅小球的單小球 PN。庫內有兩篇把多小球 PN（mPN）數出來：[[s-li-2020-mb-connectome]] 的主萼不設門檻共 206 條，其中 23 條是嗅覺 mPN、另有 54 條是溫濕覺的；[[s-zimmerman-2026-larval-mb-laterality]] 的幼蟲有 21 顆 uPN ＋ **14 顆 mPN**。**所以 Chan 2026 的 102 條只涵蓋成蟲主萼輸入的一部分**，而「萼只收氣味」在庫內已被 Li 2020 否證。

3. **連結門檻各篇不同，所以「幾條 PN 接到這顆 KC」不可跨篇比較。** [[s-li-2020-mb-connectome]] 用 25 個突觸（原文寫 "using a threshold of 25 synapses"，含不含 25 未明寫），[[s-chan-2026-biased-connectivity-categorization]] 用權重 > 4（≥ 5 個突觸，依 Scheffer 等 2020 的慣例），[[s-ganguly-2024-visual-inputs-to-kc]] 對視覺 PN 用「對單一顆 KC 至少 5 個突觸」。**同一份連結體換個門檻，條數就不一樣。**

4. **PN 的軸突分岔到萼部與側角，兩者是並排的。** 把它讀成「先進萼、再到側角」會讓 [[t-innate-learned-integration]] 整條線錯位。

5. **「食物氣味 PN」是一個被指定的分組，不是量出來的。** [[s-chan-2026-biased-connectivity-categorization]] 的 FPN／RPN 名單沿用 Zheng 等 2022 並改動兩型，論文沒有做「換一種分法會怎樣」的敏感度分析。引用「食物氣味 PN」時要連這一點一起講。

6. **PN 的鈕扣數各型不同，而這件事會假扮成「連結偏誤」。** [[s-chan-2026-biased-connectivity-categorization]] 自己承認 FPN 一般形成較多鈕扣，並為此另造一個「非均勻隨機」模型；但該篇在連結體上的洗牌組只保留**組的大小**、不保留連結豐度。**所以圖 1D／1E 那兩項檢定本身分不開「αβ 偏好 FPN」與「FPN 本來就多」**（來源頁限制第 6 條只點這兩項；圖 1C 量的是突觸位置的空間距離，該篇沒有說它是否同受影響），擋住後者的是 γ 的陰性結果。

## 相關

- 主題：[[t-stereotypy-to-individualization]]、[[t-innate-learned-integration]]
- 概念：[[c-sparse-coding]]、[[c-connectome-model]]、[[c-divisive-normalization]]（PN 的濃度不變性在庫內唯一一篇模型裡就是靠它做出來的，見 [[s-lazar-2026-olfactory-intelligence]]）
- 實體：[[e-kenyon-cell]]、[[e-mushroom-body]]、[[e-lateral-horn]]、[[e-accessory-calyx]]、[[e-apl-neuron]]、[[e-hemibrain]]、[[e-visual-projection-neuron]]、[[e-hallem-carlson-2006]]（把嗅小球換成氣味反應的那張對照表）
- 綜述：[[syn-contradictions]]
- 來源：[[s-tamura-2010-pqbp1-pn-acquisition]]、[[s-chan-2026-biased-connectivity-categorization]]、[[s-caron-2013-random-convergence]]、[[s-li-2020-mb-connectome]]、[[s-aso-2014-mb-architecture]]、[[s-minnick-2026-untrained-connectome]]、[[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]]、[[s-zimmerman-2026-larval-mb-laterality]]
- 待開頁面：`c-microglomerulus`（微嗅小球；**來源頁只有 [[s-caron-2013-random-convergence]] 一篇提到**——2026-12-08 以 `grep -rln '微嗅小球\|microglomerul' wiki/` 確認，[[s-chan-2026-biased-connectivity-categorization]] 零命中；未過門檻）、`c-glomerulus`（嗅小球）、[[e-gh146-gal4]]
