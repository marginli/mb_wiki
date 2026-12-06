---
title: Epac 系 cAMP 感測器（Epac-based cAMP sensor）
created: 2026-10-25
updated: 2026-12-07
tags: [entity, active, mb-learning]
confidence: medium
---

# Epac 系 cAMP 感測器（Epac-based cAMP sensor）

## 是什麼

一種用基因工程讓神經元自己製造、會隨 cAMP 濃度改變螢光顏色比例的蛋白質。cAMP（環腺苷酸）是細胞內的「第二傳訊者」：多巴胺受體被活化後，細胞內的 cAMP 會升高，再啟動下游的改變（見 [[c-camp-signaling]]）。有了這個感測器，就能在顯微鏡下看到 [[e-kenyon-cell]] 軸突裡 cAMP 的起落。

**原理：FRET。** 感測器兩端各接一個螢光蛋白，青色（CFP）與黃色（YFP），中間夾一段會抓 cAMP 的片段。兩者靠得近時，CFP 吸收的能量轉給 YFP（螢光共振能量轉移，Förster resonance energy transfer, FRET），黃光多、青光少；cAMP 結合後兩者分開，青光相對黃光上升。所以讀數是 CFP/YFP 的比值變化，寫成 ΔR/R0 或 ΔR/R（比值相對基線變化了多少）。

## 版本與規模

| 來源 | 論文中的名稱 | 出處 | 版本關係 |
|---|---|---|---|
| Tomchik 2009 | Epac1-camps（UAS-epac1-camps） | 引 Nikolaev et al. 2004（原始感測器）與 Shafer et al. 2008（已用於果蠅）；致謝中說果蠅品系由 Paul Taghert 提供 | 明說 |
| Handler 2019 | UAS-EPAC（cAMP） | 試劑表的來源欄寫 Shafer et al. 2008 | 是不是 Epac1-camps，論文沒有明說 |
| [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] | `uas-epac1`／`lexAop-epac1`（正文寫 "Epac1 reporter"） | 品系表只列名稱，**沒有引用出處文獻**（本庫逐行查過方法節的品系清單） | 全名與版本都沒寫：`？待查`。**庫內唯一同時備有 GAL4 與 LexA 兩套版本的一篇**，這是它能「一套系統活化、另一套系統讀數」的前提 |

※ 推論：Handler 2019 的 UAS-EPAC 很可能就是 Epac1-camps，或至少是同一來源的品系。依據：兩篇都把它的出處引到 Shafer et al. 2008，而 Tomchik 的品系提供者 Taghert 也是 Shafer 2008 的作者之一。不確定之處：同一篇文獻可能做了不止一種品系或插入位置，Handler 沒寫感測器全名：？待查。

## 庫內誰用了它

| 來源 | 表現在哪裡（驅動品系） | 成像方式 | 讀法 | 用它算出什麼 |
|---|---|---|---|---|
| [[s-tomchik-2009-camp-dynamics]] | KC：238Y、c739（這一組同時改用另一個感測器轉基因品系，插在第 3 號染色體，用來排除插入位置造成的假象）、c305a、1471；另有 DPM 神經元（c316）、投射神經元（GH146） | 離體腦，共軛焦顯微鏡 | 「反 FRET 比」（CFP 放分子、YFP 放分母，cAMP 升高時比值上升）的變化 ΔR/R0，以百分比表示 | 多巴胺、章魚胺（昆蟲腦中類似腎上腺素的物質）的劑量反應；乙醯膽鹼與多巴胺配對時的協同（配對比兩者單獨相加還大）及其時間窗 |
| [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] | **DAN 的軸突末梢**（`TH-lexA/lexAop-epac1`），在 α3、α′3、α2α′2、γ2α′1 四格各量一次；反方向實驗改在 KC（`uas-epac1`） | 離體腦，浴液給 ATP 30 s（0.1–2.5 mM），灌流 2 mL/min | %ΔR/R₀（反 FRET 比，與 Tomchik 2009 同向） | **庫內唯一一篇把 cAMP 當成「突觸後收到膽鹼訊號」的讀數**，而不是「收到多巴胺」的讀數。2.5 mM ATP 下的峰值：α3 約 39、α′3 約 39、**α2α′2 約 67**、γ2α′1 約 28（※ 從圖判讀，*N* ＝ 9–14），據此選定 α2α′2 做後續全部實驗。另在反方向量到 KC 的 cAMP，並說 DAN 這一側「大約是反方向的兩倍」——**但作者同一句自陳「嚴格說來不可比」** |
| [[s-handler-2019-dopamine-receptor-timing]] | KC：OK107-Gal4；在 γ4/γ5 區室量軸突 | 離體腦，雙光子，激發波長 850 nm（其他感測器用 920 nm） | DAN 活化後 4 s 內的 CFP/YFP 比平均，除以刺激前 2–4 s 的比值，寫成 ΔR/R（小數） | 不同時間差（ISI）下的 cAMP；DopR1、DopR2 突變後 cAMP 的變化 |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | **DPM 神經元**（VT046004-GAL4 ＋ UAS-dcr2） | 離體腦，全程有 TTX（方法節寫 1 µM、圖 10B 圖說寫 2.0 mM，⚠️ 單篇自身不一致）；先照光 5 min 減少光漂白 | CFP/YFP 比值相對前 20 張的變化；取 31–150 s（給藥）與 151–240 s（沖洗）的最大變化 | 多巴胺（1 mM）使 DPM 的 cAMP 上升；敲低 Dop1R1 使上升變小（`*`），敲低 Dop1R2 只有相反趨勢。**縱軸下降＝cAMP 上升**，右方「Maximum (%)」數字越大代表 cAMP 升得越少 |
| [[s-franke-2026-octopamine-tunes-dan]] | **幼蟲** DAN-i1（`SS00864-GAL4`） | 離體腦 FRET，每 5 s 一幀、照明 120 ms、激發 435 nm，CFP 480/30 與 YFP 535/30，溢漏校正係數 0.6 | 比值＝CFP(校正)/YFP(校正)，對施藥前一分鐘的基線標準化 | **救一個鈣讀數的陰性結果**：DAN-i1 的鈣對章魚胺與酪胺都不動，cAMP 卻顯著變化（SI 圖 S2 K、L，本庫未取得，只有正文敘述）。作者據此說四顆 pPAM 全部都有反應，只是走鈣或走 cAMP |

**Tomchik 2009 的驗證**：用 forskolin（直接活化製造 cAMP 的酵素）確認感測器有濃度依賴的反應，最高可達約 40%（從圖判讀，見 [[numbers]]），而多巴胺即使加到最高劑量（10 mM），ΔR/R0 也只升到約 12%（見 [[numbers]]），可見多巴胺停在約 12% 不是感測器到頂；若 YFP 自己因褪色等原因變暗，CFP/YFP 比值也會上升、像是 cAMP 升高；作者用 514 nm 的光只激發 YFP，看到 YFP 沒有變暗，排除了這種假訊號；另一種結構相近的訊號分子 cGMP 也可能讓感測器反應，這項干擾的檢查在補充圖 2：？待查。Handler 2019 的正文與方法沒有提到這類驗證（已搜 forskolin、validat、bleach；補充圖未取得，裡面有沒有：？待查），作者在討論中自陳感測器的靈敏度與動態範圍有限。

**2015–2018 新收的六篇裡只有一篇用 cAMP 感測器。** Cohn 2015、Ichinose 2015、Aso 2016、Felsenberg 2017、Felsenberg 2018 五篇全文 grep `epac` 無結果；[[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（2026-12-07 收錄）用了。（2026-12-07 更新：原句寫「2015–2018 新收的五篇…都沒有用」，收錄本篇後那個時段多了一篇而結論要改。）

**[[s-gervasi-2010-pka-dynamics]] 沒有用它，但用它的靈敏度解釋與 Tomchik 2009 的分歧**：Epac1-camps 對 cAMP 的 EC50 約 2.4 µM（引 Nikolaev et al. 2004），PKA 的調節次單元約 100–500 nM，所以 PKA 感測器 AKAR2 看得到的少量 cAMP，Epac1-camps 可能看不到（PDF 第 9 頁）。這個解釋對多巴胺的劑量差異說得通、對章魚胺說不通，見 [[syn-contradictions]] 1.7。
## 已知的問題

- **兩篇的 cAMP 結論不同，本頁不裁決。** Tomchik：只有乙醯膽鹼在前、多巴胺在後才出現協同，倒過來沒有。Handler：順向、逆向都產生 cAMP，同時發生最多，因此 cAMP「分不出先後」。見 [[syn-contradictions]] 1.2 與 [[c-coincidence-detection]]。
- **數值不能跨篇比較。** Tomchik 以百分比、共軛焦、浴灌或噴藥；Handler 以小數、雙光子、離子導入與 P2X2 活化 DAN；讀取的時間窗也不同。同一篇裡，Tomchik 也提醒不同驅動品系的表現量不同，跨品系比絕對幅度只能當參考。
- **Tomchik 的「協同」靠的是「配對 vs 單獨相加」，Handler 沒有做這個比較**，只比不同時間差下的 cAMP 大小。兩篇對「同時性偵測」的操作定義不同。
- **本頁五篇沒有一篇校正過感測器的絕對濃度，所以 cAMP 的「大小」只能在同一篇、同一批內比。** [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 的「DAN 的 cAMP 約是 KC 的兩倍」是本頁唯一一個跨細胞型的比值，而作者自己標明不可比——兩側的驅動品系（TH 對 R13F02）、感測器版本（`lexAop` 對 `uas`）與表現量都不同。**引用它時要連那句保留一起引。**
- **cAMP 升高不保證突觸後有事發生。** [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 在 DAN 末梢同時量到 cAMP 與鈣上升，但**兩個讀數的區室排序不一致**：cAMP 以 α2α′2 最大（約為次高者的 1.7 倍），鈣則 α2α′2（約 138）與 γ2α′1（約 136）幾乎相同。該篇選 α2α′2 的理由只引 cAMP 那一半。

## 相關

- 概念：[[c-camp-signaling]]、[[c-coincidence-detection]]、[[c-cs-us-timing]]
- 細胞：[[e-kenyon-cell]]、[[e-dopaminergic-neuron]]、[[e-ppl1-alpha2alpha2]]、[[e-dpm-neuron]]；其他感測器：[[e-gcamp]]
- 活化工具：[[e-p2x2]]、[[e-cschrimson]]；藥：[[e-nachr]]、[[e-mecamylamine]]、[[e-ttx]]
- 來源：[[s-tomchik-2009-camp-dynamics]]、[[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（2026-12-07 加入）、[[s-handler-2019-dopamine-receptor-timing]]、[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-franke-2026-octopamine-tunes-dan]]
- 主題：[[t-dopamine-to-plasticity]]、[[t-timing-rules]]；矛盾：[[syn-contradictions]]
- 來源：[[s-tomchik-2009-camp-dynamics]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-yan-2026-pam-dpm-sleep-ltm]]
