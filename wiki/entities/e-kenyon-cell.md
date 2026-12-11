---
title: Kenyon 細胞（Kenyon cell, KC）
created: 2026-10-25
updated: 2026-12-11
tags: [entity, active, mb-learning]
confidence: high
---

# Kenyon 細胞（Kenyon cell, KC）

## 是什麼

[[e-mushroom-body]]（蕈狀體）的主體神經元，負責在蕈狀體裡代表氣味。KC 的樹突在萼部（calyx）接收嗅覺輸入，軸突沿著「葉」往外延伸，經由突觸（神經元之間傳訊號的接點）把訊號交給蕈狀體輸出神經元（[[e-mbon]]）。多巴胺神經元（[[e-dopaminergic-neuron]]）的末梢就伸在這些突觸旁邊，本庫各篇都認為學習改變的是「KC → MBON」這個突觸（見 [[c-kc-mbon-plasticity]]）。

**數量**：約 2,000 顆（每半腦）。[[s-roussel-2026-nadph-flim-metabolism]] 在建亞型比例圖時引用 Aso 等 2009 的平均顆數 **α/β 1,002、α′/β′ 370、γ 671（合計 2,043）**——那是引用值不是本篇自測，與下面 Aso 2014 自測的 2,015 顆相近但不同，**來自同一研究群的兩篇不同論文，不開矛盾**。庫內自己計數的是 [[s-aso-2014-mb-architecture]]：以 nlsLacZ 標核、電腦輔助計數，七型逐型為 γd 約 75、γ main 約 600、α′/β′ap 約 210、α′/β′m 約 140、α/βp 約 90、α/βs 約 500、α/βc 約 400，加總 2,015。Aso 2016 引言「~2000」（引 Laurent & Naraghi 1994、Perez-Orive et al. 2002）與 Cohn 2015 引言「~2,000」都是轉述，沒有自己計數。

FlyWire 全腦連結體數到的**視覺** KC 遠多於此：[[s-ganguly-2024-visual-inputs-to-kc]] 在左半腦數到 KCγ-d **147 顆**、KCαβ-p 67 顆（右半腦 148／61），而 Aso 2014a 的 γd 只有約 75 顆。⚠️ **矛盾｜視覺 Kenyon 細胞的顆數：Aso 2014a 約 75 vs Ganguly 2024 的 147｜未裁決**（[[syn-contradictions]] 1.13 之後的 1.14）。兩者的計數方法與分型依據都不同（光學標核計數對連結體逐顆計數；樹突在主萼或副萼對承自 hemibrain 的 `hemibrain_type`），所以先查定義再談矛盾。

**連結體逐顆數出來的是 1,927 顆、14 個亞型。** [[s-li-2020-mb-connectome]] 在 [[e-hemibrain]] 右半腦逐顆清點（該篇引言與圖 2 圖說另有「~2000」的寫法，⚠️ 單篇自身不一致；引用時用 1,927）：

| 大類 | 亞型與顆數 | 小計 |
|---|---|---:|
| γ | KCγs1 1、KCγs2 1、KCγs3 1、KCγs4 1、KCγt 8、**KCγd 99**、KCγm 590 | **701** |
| α′/β′ | KCα′/β′ap1 91、KCα′/β′ap2 127、KCα′/β′m 119 | **337** |
| α/β | **KCα/βp 60**、KCα/βs 223、KCα/βm 354、KCα/βc 252 | **889** |
| | | **1,927** |

> 由該篇圖 3 的 14 格逐格讀出。**n 是「這隻動物的顆數」不是族群值**，圖說自己寫 KC 數因個體而異。粗體兩型是視覺為主的 KC（分別在腹側與背側副萼收訊號，見 [[t-visual-learning-circuits]]）。四顆 n = 1 的 KCγs 各佔一格，意思是**關於它們的任何結論樣本數都是 1**。

⚠️ **KCγd 的顆數三篇三個值**：Aso 2014a 約 75、Li 2020 為 99、Ganguly 2024 在 FlyWire 左半腦為 147（右 148）。三者的計數方法與分型依據都不同，已登記為 [[syn-contradictions]] 1.14，**本頁不裁決**。

**每顆 KC 平均有幾個爪。** [[s-li-2020-mb-connectome]] 正文寫 **5.6 個**（⚠️ 同篇圖 2 圖說寫 **six**，`※ 推論`：由該篇三個大類的 bouton 均值加權平均得 5.9–6.0，兩種算法都不接近 5.6；論文沒有說 5.6 怎麼算的，也沒有區分「主萼內的爪數」與「全部 bouton 數」）。爪是 KC 樹突末端包住一個投射神經元突觸前小球的構造，**每個爪由單一一條投射神經元支配**——這是「一顆 KC 綜合幾路氣味訊息」的直接解剖讀數，也是與脊椎動物小腦苔狀纖維—顆粒細胞突觸最像的一點。⚠️ **第三個值：[[s-lazar-2026-olfactory-intelligence]] 第 2.5 節寫「6 到 7 個爪」，而那一句沒有附任何引用**（[[s-caron-2013-random-convergence]] 的平均是 7，Li 2020 是 5.6／six）。該篇是模型論文，6–7 這個值直接決定了它每顆 KC 抽幾條通道，所以它不只是一句背景敘述。**本庫不裁決，但引用「果蠅 KC 有幾個爪」時不要引這一篇。**

**三類**（依 [[s-tomchik-2009-camp-dynamics]]）：α/β、α′/β′、γ。前兩類的軸突分岔成垂直葉與水平葉，γ 類只有水平的 γ 葉。所以「量 α 葉」就是量 α/β KC 的軸突。[[s-aso-2014-mb-architecture]] 把這三類再細分成「數量」一節列的**七型**，依據是樹突在主萼還是副萼、軸突走葉的哪一層；[[s-li-2020-mb-connectome]] 再細分成**十四個亞型**（上表），依據是電顯重建的軸突形態分群（NBLAST）。

**稀疏編碼**（sparse coding）：每種氣味只活化一小群 KC，不同氣味用到的 KC 大多不重疊（Hige 2015）。好處是改動一種氣味的突觸，較不會波及另一種；但只要有重疊，就會有一部分波及。Hige 2015 的資料：每隻果蠅圈出約 82 顆 KC 細胞體，對某一氣味有反應的約佔 12–13%（本庫推算）；對 3-辛醇（OCT）有反應的 KC 中約 30%、對 4-甲基環己醇（MCH）有反應的 KC 中約 33% 對兩者都反應（數字見 [[numbers]]）。

## 庫內誰用了它

| 來源 | 標記 KC 的驅動品系 | 量 KC 的哪個部位、量什麼 | 怎麼刺激 KC |
|---|---|---|---|
| [[s-lin-2014-apl-sparse-decorrelation]] | LexA：`mb247-LexA::VP16` 驅動 `lexAop-GCaMP3`（全部 KC）；分類操弄用 [[e-c739-gal4]]（αβ）、`R35B12-GAL4`（α′β′）、`R64C08-GAL4`（γ）；另以 [[e-ok107-gal4]] 驅動 TeTx | **兩個部位都量**：(1) 五條葉（α、β、α′、β′、γ）的 ΔF/F 峰值；(2) **細胞體**的活動圖——逐像素以 2σ 為門檻判定有無反應，再算族群稀疏度與氣味間相關（**套在未分割的像素上，不是逐顆細胞**） | 真的氣味（乙酸乙酯、七種氣味的組合、兩種 IA:EB 混合與 δ-癸內酯），5 秒脈衝；另以 `lexAop-dTRPA1` 加熱活化 KC |
| [[s-honegger-2011-sparse-coding-population]] | GAL4：[[e-ok107-gal4]]（原文寫 "essentially all KCs"，未給顆數）驅動 GCaMP3 | **細胞體**；雙光子一次拍一個切面上約 100 顆（約占兩千顆的 5%），逐顆畫 6–8 像素的小 ROI 量 dF/F | 真的氣味（11 種單體、兩組 50:50 混合、四種天然氣味、香蕉），另有空瓶對照 |
| [[s-tomchik-2009-camp-dynamics]] | GAL4：238Y（三類都標）、c739（α/β）、c305a（α′/β′）、1471（γ） | 軸突（α、α′、γ 葉）與樹突（萼部）；cAMP（[[e-epac-camp-sensor]]）與鈣（[[e-gcamp]]） | 乙醯膽鹼 30 mM 噴萼部，模擬氣味 |
| [[s-gervasi-2010-pka-dynamics]] | GAL4：238Y（[[e-238y-gal4]]，三類都標，但不只表現於蕈狀體） | 活體：萼部（樹突）與 α、β、γ 葉（軸突）的 PKA（感測器 AKAR2）；α′、β′ 葉太暗、量不到；細胞體對 forskolin 幾乎不反應，之後不量 | 浴灌藥物：forskolin、IBMX、多巴胺、章魚胺、乙醯膽鹼（模擬氣味） |
| [[s-hige-2015-heterosynaptic-plasticity]] | LexA（另一套表現系統，見表下說明；該篇的 GAL4 已用來讓 DAN 帶上光敏感通道）：R13F02-LexA（全部 KC）表現 GCaMP6f；R14H06-LexA 標 γ KC | **細胞體**的鈣反應，確認「配對」（讓氣味與 DAN 活化同時出現，即實驗中的學習操作）前後 KC 對氣味的反應沒有改變；γ KC 是否變得較難放電（興奮性），以電極直接記錄的測試在補充圖 S7：？待查 | 真的氣味（OCT、MCH） |
| [[s-handler-2019-dopamine-receptor-timing]] | GAL4：OK107（論文標為「KCs」，涵蓋哪幾類沒有寫：？待查） | **軸突**在 γ4/γ5 區室的 cAMP、內質網鈣（細胞內儲鈣小倉庫放出的鈣）與收到的多巴胺；KC 軸突上的兩種多巴胺受體 DopR1、DopR2 | 乙醯膽鹼 10 mM 以離子導入（用電流把藥從玻璃細針推出）送到萼部，脈衝 500 ms |
| [[s-cohn-2015-coordinated-neuromodulation]] | 讓全部 γ KC 表現 sytGCaMP（啟動子名稱 ？待查）；另以稀疏標記只標少數幾顆 | **突觸前末梢**的鈣，逐格比較同一條軸突；KC 本身的膜電位與放電（膜片鉗，補充圖 S6B：？待查） | 活體用真的氣味；離體以乙醯膽鹼離子導入萼部 |
| [[s-ichinose-2015-reward-recurrent-circuit]] | α/β KC：c739（[[e-c739-gal4]]）、MB008B；KC：MB247 | **沒有量 KC 活動**；以 shibire^ts 阻斷 α/β KC 輸出、以 RNAi 在 α/β KC 降低 DopR1（[[e-dopamine-receptor]]） | 真的氣味與糖（行為） |
| [[s-minnick-2026-untrained-connectome]] | **不是實驗，是模擬**：BANC 連結體中的 4,504 顆 KC，每顆為一個 LIF 單元 | 活化比例與兩種氣味的重疊度（見 [[c-sparse-coding]]）；KC→MBON 的 28,415 個突觸中 8,377 條可塑 | 模擬的氣味驅動受體神經元；增強訊號為外加的純量 |
| [[s-aso-2014-mb-architecture]] | 七型各有自己的 split-GAL4（表 1；圖 6、圖 7 的單細胞影像出自 MB463B、MB418B、MB369B、MB469B、MB371B） | **不量活性，只看形態**：以 nlsLacZ 標核在高解析（0.1 µm 等向體素）下電腦輔助計數，以 MCFO 看單顆 KC 的軸突分枝 | 不刺激（固定腦） |
| [[s-dylla-2017-trace-conditioning-dan-plasticity]] | GAL4：OK107（全部 KC，也標到製造胰島素的 IPCs） | 活體；九個區室內 KC 軸突的細胞質鈣（GCaMP3），每格是數百顆 KC 的總和 | 真的氣味（BUT、MCH、礦物油）與足部電擊 |
| [[s-aso-2019-nitric-oxide-cotransmitter]] | RNA 定序分選三類 KC（每個重複挑 1,000–2,500 顆）；以 MB247-switch 在成蟲期於 KC 誘發 Gycβ100B-shRNA 或 *scrib*-shRNA | **不量活性**：量 KC 的轉錄本（KC γ 的 sGC 兩個次單元 Gycα99B 99、Gycβ100B 42 TPM，其他鳥苷酸環化酶低得多）與敲低後的記憶 | 不刺激 KC；刺激的是 DAN（紅光） |
| [[s-eschbach-2021-learned-innate-valence-integration]] | **幼蟲**；GMR14H06-LexA（表現 TNTe 阻斷或 CsChrimson 活化）、GMR14H06-GAL4（表現 Kir2.1 慢性抑制） | 未量 KC 本身，量的是下游 MBON-m1 與 CN-33 的鈣 | 紅光同時活化全部 KC（作者引 Honegger 2011 說自然氣味只活化約 5%；**2026-12-09 更正：Honegger 2011 的「約 5%」出自單體氣味面板，天然氣味在該篇量到的值反而偏高（本庫量測該篇圖 7I：6.0%、6.6%、8.2%、8.4%），所以「自然氣味約 5%」是 Eschbach 2021 自己的轉述，不是原文的數字**，見 [[s-honegger-2011-sparse-coding-population]] 第 3.9 節）；或把 KC 關掉，看側角通路單獨的效果 |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | GAL4：R13F02（全部 KC，表現 Shi）、OK107（離體對照，表現 GCaMP6f 或 SynaptoPhluorin）、MB369B（稀疏的 α′/β′ KC） | 離體：軸突的鈣與囊泡釋放，用來確認 KC 沒有被外加的乙醯膽鹼活化；活體：α′3 區室內 α′/β′ KC 的氣味反應 | **刻意繞過 KC**：乙醯膽鹼噴在 MBON 樹突上（加大到 8–14 psi、150–525 ms，KC 仍無反應）。行為實驗則在訓練時以 Shi 阻斷 KC 的輸出 |
| [[s-ofstad-2011-visual-place-learning]] | R9A11、R10B08、R67B04、[[e-ok107-gal4]]；本篇稱為 mushroom body intrinsic neurons，未說明涵蓋哪幾類 KC | 不量 KC；只以 [[e-kir2-1]] 長期靜音（成蟲期 40 小時），讀數是行為 | 不刺激。另有一組以羥基脲在幼蟲期化學剝除整個蕈狀體（補充圖 4，未取得） |
| [[s-vogt-2014-shared-visual-olfactory-circuits]] | GAL4：201y（α/β 與 γ）、[[e-mb247-gal4]]（α/β 與 γ）、17D（α/β）、[[e-c305a-gal4]]（α′/β′）；split-GAL4：MB010B（全部葉）、MB009B（γ）、[[e-mb008b]]（α/β）、MB186B（α′/β′）；另有 MB247-GAL80 當抑制對照 | **完全不量 KC 的活動，只做必要性**（[[e-shibire-ts]] 阻斷輸出）與表現樣式影像（圖 7A，部分投影）。解析度只到「葉」，沒有區室 | 行為實驗中的真顏色（藍 452/456 nm、綠 520 nm）與真氣味（3-辛醇、苯甲醛）；不做離體刺激 |
| [[s-ganguly-2024-visual-inputs-to-kc]] | **無驅動品系**：在 FlyWire v630 的 Codex 中以 `hemibrain_type = KCg-d` 與 `KCab-p` 搜出細胞 | **樹突（副萼）的突觸前夥伴**，逐顆數輸入的身分與突觸數；不量活動 | **不刺激**，純連結體解剖 |
| [[s-li-2020-mb-connectome]] | **無驅動品系**：[[e-hemibrain]] v1.1 右半腦全部 1,927 顆 KC，以軸突形態分群（NBLAST，prune_twigs=2）分成 14 個亞型 | **樹突（四個萼）的輸入組成**逐顆數；**軸突側**數每顆 KC 接到哪些 MBON、收哪些 DAN；另以主成分分析與空間洗牌檢驗取樣是否隨機（見 [[c-sparse-coding]]）；不量活動 | **不刺激**，純連結體解剖 |
| [[s-takemura-2017-alpha-lobe-connectome]] | **無驅動品系**：一隻雄蠅一側 α 葉的電顯重建，949 顆 α/β KC（480 表層＋132 外核心＋259 內核心＋78 後層）；功能對照另以 MB008D 讓全部 α/β KC 表現 ChrimsonR | **軸突側**：逐顆數 KC 對 MBON、DAN、APL、DPM 與其他 KC 的突觸；每顆 KC 在每個區室都接到該格 MBON；KC→MBON 突觸數呈卜瓦松分布；KC 有 48% 的突觸接到其他 KC（形態判定） | 光遺傳 100 ms（只在圖 7—圖補充 1 當對照） |
| [[s-frances-2026-sugar-sensor-ltm]] | c739-GAL4（α/β）、VT30559-GAL4 與 13F02-LexA（全 KC） | 軸突（垂直葉）的丙酮酸消耗速率、細胞體的葡萄糖消耗；另以 Lgr1–HA 敲入看受體分布 | 不刺激 KC；比較間隔訓練與未配對協定之後的代謝差異 |
| [[s-roussel-2026-nadph-flim-metabolism]] | split-GAL4 四條只驅動核標記：MB010B（全 KC）、MB008B（α/β）、MB005B（α′/β′）、MB009B（γ）；另有 MB-DsRed 的細胞質標記。兩組 RNAi：MB009B>Ldh^RNAi^、MB008B>ALAT^RNAi^ | **量三型 KC 細胞本體周圍的 NAD(P)H 自由比例 f_free（無標記 FLIM）。基礎值 α/β 0.730 ± 0.019 > α′/β′ 0.715 ± 0.018 > γ 0.701 ± 0.022**（ANOVA p ＝ 2.3×10⁻³；事後只有 α/β 對 γ 顯著）。**這是庫內第一筆三型 KC 在代謝層次的差異**（本表其餘各列的讀數是鈣、電壓、cAMP、轉錄本或突觸計數）。單循環制約後只有 α/β 下降（0.735 → 0.718，p ＝ 4.99×10⁻²）。**論文自陳遮罩可能含周圍皮質膠細胞** | 不刺激 KC；比較單循環配對與未配對協定之後的代謝差異，訓練後 30 min–1.5 h 取像 |
| [[s-wang-2023-forgotten-memory-retrieval]] | VT49246-GAL4（α/β）、VT30604-GAL4（α′/β′）、R16A06-GAL4（γ）、[[e-r13f02]]（全部 KC）；接 shi^ts^、Ricin^CS^、RNAi 或 jGCaMP7f | 三類 KC 的分工在同一篇裡被切得很乾淨：α/β 在獲得、儲存與提取三段都必要，γ 只在獲得與早期必要，α′/β′ **在本篇的任何一段都測不出必要性**（但沒有檢力分析）。α/β 的 α3 區在訓練後第 8 天仍有 CS+ 專一的鈣訊號，萼部沒有 |
| [[s-jiang-2021-heterogeneous-dopamine-model]] | **不標記任何品系——純模型。** 200 顆模擬 KC，每個氣味隨機把其中 10%（20 顆）設為 1 | 不量任何部位。KC 在本篇只是輸入向量 r^KC^，沒有樹突、沒有軸突、沒有區室差異、KC 之間沒有連結 | 以設定值直接給定（氣味 ＝ 一個 0／1 的稀疏向量）；導航作業中另乘上氣味濃度 c(Δx~1~, Δx~2~)。**本篇不建模 KC 的輸入（投射神經元）**，作者把這列為後續工作 |
| [[s-caron-2013-random-convergence]] | 泛神經元 `synaptobrevin-GAL4` 驅動 PA-GFP（`UAS-SPA` ＋ `UAS-C3PA`）逐顆光標記；γ KC 那一批改用 `Fruitless-GAL4` | **庫內唯一一筆逐顆追蹤 KC 上游輸入的來源。** 200 顆 KC（一隻果蠅一顆）：**爪數 2–11、平均 7**；追到 683 條輸入、平均每顆 3.4 條（**覆蓋率 47.5%**，本庫計算）。類別組成 84 α/β、14 α′/β′、102 γ——**隨機挑選的前 100 顆裡只有 2 顆 γ**（期望約 33 顆），因為 γ 的細胞體埋在蕈狀體核心、不易被雷射照到；γ 那一半因此改用 Fru-GAL4 補足，嚴格說是「Fru 陽性的 γ KC」。**α/β 與 γ 的輸入分布有小但顯著的差異（p < 0.001），而正文只呈現合併資料** |
| [[s-hige-2015-individualized-mbon-tuning]] | `OK107-GAL4` 驅動 **GCaMP6f**（細胞體）或 **GCaMP5**（α2 區軸突束）；α/β KC 的全細胞記錄用 `c739` | **KC 這一側是本篇的對照層，而它的兩個結果都是「穩定」**：(1) 細胞體成像一隻果蠅可同時追 141–237 顆，反應稀疏且專一，氣味分類正確率約 0.95，**人工去相關幾乎不能再提高**（KC 本來就幾乎完全去相關）；(2) **α/β KC 軸突束的整體反應在跨蠅與跨側之間無法區分**（n ＝ 7、p > 0.95）——所以下游 MBON 的個體差異不是繼承自 KC 的整體輸出。另外，單一顆 α/β KC 對 α2sc 的功能連結機率 **< 30%**（24 對中 7 對） |
| [[s-franke-2026-octopamine-tunes-dan]] | **幼蟲** `H24-GAL4`（圖說寫它標記幼蟲蕈狀體的全部 KC，另標腹神經索少數細胞） | 萼部（主圖）與各葉區室（SI 圖 S2 A–H）的 GCaMP6m 鈣訊號 | 不刺激 KC，改浴灌章魚胺、酪胺與多巴胺（10⁻¹／10⁻²／10⁻⁴ M）。**三者都只在 10⁻¹ M 才顯著**，所以本篇主張章魚胺不是直接作用在 KC 上 |
| [[s-zimmerman-2026-larval-mb-laterality]] | **幼蟲** `R14H06-GAL4`（與 Eschbach 2021 的 `GMR14H06` 是同一條）驅動 GCaMP6m | 蕈狀體葉裡 KC 軸突的**整體（bulk）**鈣，不分區室；**庫內唯一一筆分「同側／對側」量 KC 的來源** | 真的氣味（五種單一分子，10⁻⁴ v/v），但**先用紫外脈衝雷射燒斷一側的觸角神經**，造出只有一邊聞得到的幼蟲。結果：同側有穩健反應、對側幾乎沒有（五種氣味的配對檢定全部顯著）；唯一的例外是 1-戊醇，它的對側總平均升到約 5% ΔF/F₀（※ 從圖判讀），而它正是唯一徵召雙側 uPN 35a 通道的氣味 |
| [[s-jones-2025-memory-transcriptome-time-course]] | `R14H06-GAL4`（[[e-r14h06-gal4]]，正文稱為 *Adcy1* 的蕈狀體增強子）與 [[e-mb247-gal4]]，**兩條在 48 個候選基因的篩選中混用**；另有 CAMEL（CREB 活化才表現）挑出的細胞 | **細胞核，量轉錄本**——庫內第一筆：以 INTACT 把 KC 的細胞核從一整顆頭裡撈出來，做八個時間點的 RNA 定序；另以 FACS 分選 CAMEL 陽性細胞做單細胞定序（189 顆） | **不刺激 KC**。讀數是記憶行為（求偶條件化）與轉錄量。**該篇沒有說這兩條品系涵蓋 α/β、α′/β′、γ 哪幾類，也沒有給顆數** |
| [[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]] | [[e-r13f02]]（KC，BDSC #48571）做行為操作；**影像卻用 `GH146-GAL4` 標嗅覺投射神經元** | **不量 KC**——該篇所有囊泡蛋白的定位與共定位（Synapsin、Brp、Rab3、Syt1）都量在投射神經元的萼部膨體上，理由是作者自陳 KC 末梢太細、需要超解析度顯微鏡。**庫內唯一一篇「行為操作在 KC、分子量測在另一種細胞」的來源** | 不刺激 KC。讀數是 T 迷宮記憶分數與螢光強度／距離 |
| [[s-ullah-2025-contradictory-memory]] | `VT49246-GAL4`（α/β）、`VT30604-GAL4` 與 `VT57244-GAL4`（α′/β′）、`R16A06-GAL4`（γ）、`C739-GAL4`（α/β）；接 shi^ts^、[[e-ricin-cs]] 或 jGCaMP7f | **本表唯一一筆顯示三型 KC 的分工會隨訓練協定改變的來源。** 同樣是「嫌惡＋獎賞」兩段訓練，只把先後順序對調，需要的 KC 就換一組：24 小時提取 P + R 要 α/β ＋ α′/β′、R + P 要 γ ＋ α′/β′；鞏固 P + R 只要 γ、R + P 要 γ ＋ α/β、單獨獎賞要 γ ＋ α′/β′。**獲得期三種訓練都必要的只有 γ**（同一階段的 αβ 與 α′β′ 三種訓練全部不必要，圖 4E、4F 八個比較皆不顯著）。**但「兩種順序共用」的零件不只這一個**：提取期的 α′β′ 與鞏固期的 γ 也是兩種順序都要。 鈣成像：α3 的 24 小時痕跡只在單獨獎賞（P ＝ 0.0366）與單獨嫌惡（0.0405）出現，牴觸訓練後量不到（0.1074），改出現在 β′1（0.0357）與 γ1pedc（0.0053） | 不刺激 KC；以溫度在獲得期、鞏固期或提取期分段阻斷輸出，或在鞏固期阻斷轉譯 |
| [[s-barnstedt-2016-kc-cholinergic]] | OK107-GAL4（抗體染色、RNAi、行為）；R13F02-GAL4 與 247-LexA::VP16（光遺傳） | **不量 KC，量它的下游**：M4/6 的樹突或突觸前末梢，讀 GCaMP 的 ΔF/F₀ | 以 CsChrimson 照 630 nm 紅光 200 ms（40 Hz × 10 ms），或直接把乙醯膽鹼噴到下游樹突上 |
| [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] | `R13F02-gal4` 與 `R13F02-lexA`（[[e-r13f02]]，泛 KC） | **不量 KC，而是把 KC 當訊號源**；另在反方向實驗量 KC 軸突的 cAMP（活化 DAN 時上升）與鈣（**量不到**，原文寫 'not shown'） | 離體以 ATP／P2X₂ 人工活化（0.1–2.5 mM，浴液 30 s；局部 5 mM）；補充圖另以 Chrimson 紅光活化。**另一個方向：以 `uas-kir2.1, tub-gal80ts` 在成蟲期 16 小時關掉 KC 的輸出**（見 [[e-kir2-1]]） |
| [[s-charonitakis-2026-dishabituation-circuit]] | 全 KC `dnc-Gal4`；αβ `17d-Gal4`、`c739-Gal4`；α′β′ `VT030604-Gal4`、`c305a-Gal4`；γ `VT044966-Gal4`、`MB131B` | **完全沒有量 KC**（零次成像、零次電生理）；讀數只有 T 迷宮躲避分數 | ChR2-XXL 藍光（460 nm、3 秒、2.7／3.5／17 Klx）活化，或 shibire^ts1^（32 °C、訓練前 30 分鐘）沉默 |
| [[s-chan-2026-biased-connectivity-categorization]] | 全 KC `OK107-GAL4`（[[e-ok107-gal4]]）；αβ `NP3061-GAL4`；α′β′ `c305a-GAL4`（[[e-c305a-gal4]]）；γ `GMR71G10-GAL4` | **細胞體，分型別量**：雙光子 GCaMP6f ＋ NLS-mCherry，6 個 z 切面、約 0.96 Hz；每隻錄到 73–240 顆（表 2）。量平均反應強度與編碼水準 | 不刺激 KC，給真實氣味（12 種單分子 ＋ 礦物油，每種 2–4 輪） |
| [[s-manoim-2026-voltage-dependent-machr-b]] | γ KC 用 `R71G10-GAL4`（[[e-gmr71g10-gal4]]，BDSC #39604）；發育期對照配 `tub-GAL80ts`（[[e-gal80ts]]） | **只有 γ 葉（軸突層）**：GCaMP6f 量鈣的 on 峰、off 峰與積分；G-Flamp1 量 cAMP。活性分布（圖 4E／4F）量的是**像素強度**（原文逐字 pixel intensity），不是分割出來的單顆 KC | 氣味（OCT、MCH、IAA；稀釋 10⁻⁵／10⁻³／10⁻¹，到達果蠅的終濃度 5×10⁻⁶／5×10⁻⁴／5×10⁻²）。cAMP 實驗另加藥理刺激：浴灌 5 mM 多巴胺把 cAMP 拉高，再局部吹 0.5 mM 乙醯膽鹼 |
| [[s-chen-2026-sleep-sk-pattern-separation]] | split-GAL4：[[e-mb010b]]（全 KC，拆成 `R13F02-p65.AD` 與 `R52H09-GAL4.DBD` 寫在基因型裡）；電生理不用驅動品系判型，改以 biocytin 事後形態判型 | **兩種讀數**：(1) 活體鈣造影量**細胞本體**的 GCaMP6f（單一成像面 150–200 顆），算族群稀疏度與氣味間相關；(2) 離體全細胞膜片鉗量三型的內在電性（靜止電位、輸入電阻、放電門檻、膜時間常數、AHP、電流—放電率） | 造影：六種氣味 ＋ 礦物油空白，250 ms 脈衝、ISI 30 s，各兩次只取第二次。電生理：電流注入（斜波與階躍），不給氣味 |
| [[s-lazar-2026-olfactory-intelligence]] | **純模擬，沒有果蠅、沒有驅動品系。** KC 是一組數學單元，接收 23 條投射神經元通道的輸入並**線性加總**（引 Gruntman & Turner 2013）。⚠️ **每顆 KC 在模型裡抓幾條通道，論文從未寫出來（？待查）**——該篇第 2.5 節的「平均每顆 KC 有 6 到 7 個爪、每個爪對應一個 PN 鈕扣」是解剖描述，原文把它和「約 2,000 顆 KC、約 50 型單嗅小球 PN」配在一起，不是和模型實跑的 23 條通道配在一起 | 量**樹突的膜電位輸出**與**首次尖峰的先後順序**（該篇稱 marked first spike sequence）。⚠️ **模型用了幾顆 KC 論文從未寫出來**：正文說萼裡約 2,000 顆，而圖 6 的「Rank of KC」軸只到 1000（？待查） | 不刺激 KC，刺激的是上游的氣味濃度波形：白噪音（圖 4C，取自 Kim 等 2011b）、丙酮的階梯波（圖 5C1，取自 Kim 等 2015）、以及 50／100／150／200 ppm 四個定值濃度（圖 6） |

> 「驅動品系」是決定外加基因只在哪些細胞表現的果蠅品系；GAL4 與 LexA 是兩套互不干擾的系統，所以同一隻果蠅可以用一套標 DAN、另一套標 KC 或 MBON。split-GAL4 見 [[e-split-gal4]]。
## 已知的問題

- **沒有一篇直接量到 KC 末梢「送出多少訊號」。** Tomchik 量的是軸突內部的 cAMP 與鈣；Hige 量的是細胞體（離突觸很遠），排除的是「KC 整體變了」，排除不了「末梢局部少送了」；Handler 量的是軸突內的第二傳訊者（受體被活化後在細胞內傳遞訊號的小分子，如 cAMP）；Cohn 2015 量到了突觸前末梢的鈣，而且看到它隨多巴胺逐格改變，但鈣仍不是釋放量，配對後的末梢鈣也沒有量（見 [[c-presynaptic-calcium]]）。突觸的改變在 KC 這一側（突觸前）還是 MBON 那一側（突觸後），本庫各篇都沒有定案（見 [[t-dopamine-to-plasticity]]）。
- **「KC 對某氣味的反應」在庫內幾乎都是雙側輸入下量的。** 只有 [[s-zimmerman-2026-larval-mb-laterality]]（幼蟲）把左右分開量過，而它的結果是 KC 幾乎完全只對同側有反應。**成蟲的嗅覺受體神經元本來就雙側投射**（該篇討論節；幼蟲則幾乎只投同側），所以這個結果不能直接搬到成蟲，但「某型 KC 或某格的反應裡有多少來自對側」在成蟲同樣沒有人分離過。
- **同一條軸突在不同區室的末梢可以不一樣。** Cohn 2015：活體中同一條 γ KC 軸突在 γ2/γ3 的末梢反應強、γ4/γ5 弱；所以「KC 對某氣味的反應」要說清楚量的是哪一格。
- **細胞體與軸突的結果不能互相代替。** Hige 2015 討論中引 Boto et al. 2014：同一個 γ1 區，氣味與 DAN 活化配對之後，Boto 在 KC 軸突末梢看不到鈣變化；Hige 卻量到 MBON 對該氣味收到的突觸電流總量比配對前少約九成。
- **各篇用的驅動品系涵蓋的 KC 類別不同**（238Y 三類、R13F02 全部、OK107 未說明、c739 與 MB008B 只有 α/β），跨篇比較 KC 反應的絕對大小沒有意義。[[s-kaldun-2025-dop1r2-memory-phases]] 用 OK107（全蕈狀體）、5HTR1B（γ）、c739（α/β）、c305a（α′/β′）把受體的需求定位到**葉**，沒有做到區室層級，所以不能和 Hige 2015、Aso 2016 的區室結果並排；而且它只驗證了 OK107 那一組的剪除效率。
- **「同樣寫 α/β＋γ」的兩條品系並不等價。** [[s-vogt-2014-shared-visual-olfactory-circuits]] 正文把 201y 與 [[e-mb247-gal4]] 都描述成標記 α/β 與 γ 葉，但訓練期阻斷的結果相反（MB247 受損、201y 無效，圖 8E vs 8G）；論文唯一的解釋是 201y 標的是「較小的一組 KC」，而**該篇沒有量過任何一條品系標了幾顆 KC**。引用「阻斷 α/β＋γ」時要寫出用的是哪一條品系。
- **α/β 的需求出現在較晚的時間點，而視覺側只測到 30 分鐘以內。** [[s-vogt-2014-shared-visual-olfactory-circuits]] 圖 6B 的 17D（α/β）阻斷輸出，嫌惡**氣味**記憶完全不受影響（−0.625 對 −0.625／−0.815，立即測）；[[s-kaldun-2025-dop1r2-memory-phases]] 在 α/β 葉剔除 Dop1R2，**2 小時**嫌惡記憶由約 40.5 降到約 6，但訓練後立刻測是不顯著。**兩者其實一致**（立即記憶都不需要 α/β），不是矛盾——差別在時間點，而 Vogt 2014 最長只測到 30 分鐘。
- **七型不是終點。** [[s-aso-2014-mb-architecture]] 自己寫明 α/βc 還可以再分內核與外核（引 Tanaka 2008），但界線不明確，他們也做不出只標外核的品系（圖 7C 圖說）。所以「七型」受限於當時的遺傳工具。[[s-li-2020-mb-connectome]] 用電顯形態分群得到十四個亞型，但**那是連結體的分型，不是可操作的分型**：十四型裡沒有幾型有對應的驅動品系，而且分型過程含「逐步人工 NBLAST ＋ 人工覆核」、產生了 **17 次重新指派**（論文把這句話放在方法節最末，正文完全沒提）。
- **本數字來自一隻果蠅的右半腦。** [[s-li-2020-mb-connectome]] 的 1,927 顆與十四亞型全部出自單一個體的右半腦（該篇說左半腦重建不完整），所以它是一個樣本而不是族群均值；圖說自己註明 KC 數會因個體而異。另外該篇圖 3 圖說藏著全篇唯一自陳的重建缺口：**78 顆 KCα/β 在主萼的重建不完整**（佔 889 顆 KCα/β 的 8.8%），圖說只保證「不影響形態分群」，**沒有說不影響主萼的輸入統計**——而每顆 KC 的爪數、主萼的輸入組成、取樣隨機性的分析全部建立在主萼的連結上。這 78 顆有沒有被排除在那些分析之外：？待查。
- **刺激方式不同**：Tomchik、Handler 用乙醯膽鹼滴萼部模擬氣味，Hige 用真的氣味。滴藥的時間長度與濃度不等於真實氣味。
- **視覺 KC 的活動從來沒有人量過。** [[s-ganguly-2024-visual-inputs-to-kc]] 給的是接線（每顆 KCγ-d 收 1–7 個視覺輸入、中位數 3），[[s-vogt-2014-shared-visual-olfactory-circuits]] 給的是必要性（阻斷 γ 葉兩種顏色記憶都壞掉），**沒有人記錄過一顆 KC 對藍色或綠色的反應**（上表「怎麼刺激 KC」一欄顯示，所有量過 KC 活動的來源，刺激一律是氣味或乙醯膽鹼）。所以「γ 葉代表視覺訊息」在本庫是推論，不是量測：必要性不等於表徵（見 [[syn-contradictions]]）。

## 相關

- 結構：[[e-mushroom-body]]；下游：[[e-mbon]]；調控：[[e-dopaminergic-neuron]]
- 感測器：[[e-gcamp]]、[[e-epac-camp-sensor]]；工具：[[e-split-gal4]]
- 概念：[[c-kc-mbon-plasticity]]、[[c-coincidence-detection]]、[[c-camp-signaling]]、[[c-mb-compartment]]、[[c-presynaptic-calcium]]、[[c-sparse-coding]]、[[c-neurotransmitter-prediction]]、[[c-acquisition-vs-retrieval]]
- 品系與受體：[[e-c739-gal4]]、[[e-vt49246-gal4]]（αβ）、[[e-vt30604-gal4]]（α′β′）、[[e-r16a06-gal4]]（γ）、[[e-dopamine-receptor]]
- 主題：[[t-dopamine-to-plasticity]]、[[t-timing-rules]]、[[t-visual-learning-circuits]]
- 模型中的 KC：[[s-lazar-2026-olfactory-intelligence]]（萼的除法常態化模型，[[c-divisive-normalization]]）
- 來源：[[s-tomchik-2009-camp-dynamics]]、[[s-hige-2015-heterosynaptic-plasticity]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-cohn-2015-coordinated-neuromodulation]]、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-aso-2014-mb-architecture]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-eschbach-2021-learned-innate-valence-integration]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-kaldun-2025-dop1r2-memory-phases]]、[[s-ofstad-2011-visual-place-learning]]、[[s-vogt-2014-shared-visual-olfactory-circuits]]、[[s-ganguly-2024-visual-inputs-to-kc]]、[[s-li-2020-mb-connectome]]（14 個亞型、1,927 顆）、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-caron-2013-random-convergence]]、[[s-hige-2015-individualized-mbon-tuning]]、[[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（2026-12-07 加入）

