---
title: GCaMP 系鈣感測器（GCaMP calcium indicators）
created: 2026-10-25
updated: 2026-12-11
tags: [entity, active, mb-learning]
confidence: high
---

# GCaMP 系鈣感測器（GCaMP calcium indicators）

## 是什麼

一類用基因工程讓神經元自己製造、遇到鈣離子就變亮的綠色螢光蛋白。神經元被激發時細胞內的鈣會升高，所以螢光變亮可當作「這顆細胞在活動」的間接指標。讀數通常寫成 ΔF/F（或 ΔF/F0）：螢光比刺激前的基線亮了多少比例。它看不到單一次放電，也不直接告訴你突觸送出了多少訊號。

## 版本與規模

本庫用到的版本如下表。各版本的靈敏度與反應速度，Tomchik、Hige、Handler 三篇原文都沒有介紹或比較（已搜 fast、slow、kinetic、sensitiv），本頁不依記憶補：？待查。

| 版本 | 來源 | 特別之處 |
|---|---|---|
| G-CaMP（版本號未寫） | [[s-wang-2008-early-memory-trace-mb]]（2008，本庫目前收錄年代最早使用第一代 G-CaMP 之來源）、Mao 2009（引 Yu et al. 2004） | 原文只寫 G-CaMP，沒有版本號；Wang 2008 顯示其在 α/β 與 γ 葉的基礎氣味反應遠低於 α′/β′（<5% vs ~10–15% ΔF/F），導致陰性葉區無法排除偵測下限 |
| G-CaMP 1.6 | Tomchik 2009（引 Reiff et al. 2005） | 三篇中最早的版本 |
| GCaMP3／GCaMP3.0 | **Honegger 2011（GCaMP3，庫內最早用它的一篇）**、Dylla 2017（GCaMP3）、Burke 2012（GCaMP3.0）、[[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（GCaMP3）、Caron 2013（GCaMP3） | **庫內唯一一篇說明「為什麼 GCaMP3 夠用」的是 [[s-honegger-2011-sparse-coding-population]]**：它報告訊號強度比前一代 GCaMP1.3 的蕈狀體研究（Wang et al. 2004）高四到六倍，而且偵測到的有反應 KC 比例與電生理（Turner 2008 的 6%）相近，據此主張沒有大量漏看；**作者同時留了保留**（原文逐字 "we do not exclude the possibility that some KC responses go undetected with GCaMP3"）。其餘四篇中三篇用它量 DAN：Dylla 量九個區室的 DAN 與 KC，Burke 量 PAM 對外加章魚胺的反應，Cervantes-Sandoval 量 PPL1 末梢對 KC 刺激與對直接噴乙醯膽鹼的反應 |
| GCaMP6f | Hige 2015、Felsenberg 2017、Felsenberg 2018、Pribbenow 2022、Eschbach 2021（幼蟲）、Jovanoski 2023 | Jovanoski 2023 與不隨活動改變的紅色螢光蛋白 tdTomato 共同表現，讀數改成兩者的比值（ΔR/R₀），用來扣掉果蠅進食時的移動 |
| GCaMP6s | Handler 2019、Cohn 2015、Aso 2023 | — |
| GCaMP6m | Felsenberg 2017（PAM 成像）、Felsenberg 2018 | — |
| sytGCaMP | Cohn 2015 **自製**：GCaMP6s 接在突觸小泡蛋白 synaptotagmin 1 上 | 只待在突觸前末梢，量的是末梢的鈣，不是整個細胞質的鈣（見 [[c-presynaptic-calcium]]） |
| **syt::GCaMP6s** | [[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（`lexAop-syt::GCaMP6s`，致謝中說品系由 Vanessa Ruta 提供） | 與上一列是**同一種設計、不同來源**：Cohn 2015 的 sytGCaMP 出自 Ruta 實驗室自製，而本篇的 syt::GCaMP6s 也由 Ruta 提供。**所以庫內兩篇的末梢型 GCaMP 很可能是同一個品系**（※ 推論，依據是兩篇的致謝與試劑來源；兩篇都沒有給品系編號，無法確認：`？待查`） |
| ER-GCaMP6-210 | Handler 2019 **自製**的轉基因果蠅（感測器設計引 de Juan-Sanz et al. 2017） | 低親和力版本（對鈣結合較弱，依來源頁說法適合內質網內的高鈣濃度），前端接一段把蛋白送進內質網的訊號序列、尾端接留在內質網的序列，所以量的是**內質網（細胞內儲存鈣的小倉庫）裡面**的鈣。**變暗＝內質網放出鈣**，方向與一般 GCaMP 相反 |
| **GCaMP6s.brpS.mCherry** | [[s-yamagata-2026-nachr-dan-odor-choice]]（BDSC #77131）：GCaMP6s 以 Brp-short 定位到活性區，並與 mCherry 共表現做比值法 | 庫內唯一一個把 GCaMP 同時做「活性區定位」與「內建比值參照」的版本（2026-12-03 驗收輪補列） |
| jGCaMP7f | Basnak 2025（引 Dana et al. 2019） | 庫內唯一用在中央複合體（EPG 頭向細胞）的版本；成像位置是原腦橋 |

## 庫內誰用了它

| 來源 | 版本 | 表現在哪裡（驅動品系） | 量哪裡、怎麼讀 | 用它算出什麼 |
|---|---|---|---|---|
| [[s-wang-2008-early-memory-trace-mb]] | G-CaMP（版本未寫） | [[e-kenyon-cell]]（[[e-ok107-gal4]] 與 [[e-238y-gal4]] 互換使用；補充圖另用 `G0050`） | 活體（群體訓練後開窗或固定單蠅）與離體腦（AN＋VNC 電刺激）；雙光子 910 nm、60× NA 0.9 水鏡、~5 Hz；以 `Log10(CS+/CS−)` 或 `Log10(after/before)` 峰值比值統計 | 單次嫌惡訓練後 5–60 min 於 α′/β′ 葉見顯著鈣增強（約 1.46–1.78 倍），且可被 `238Y > Gαs*` 阻斷。⚠️ **α/β 與 γ 葉基礎氣味反應極低（<5% ΔF/F），無法排除偵測下限偽陰性** |
| [[s-lin-2014-apl-sparse-decorrelation]] | GCaMP3（另用 synapto-pHluorin 量囊泡釋放） | 全部 [[e-kenyon-cell]]（`mb247-LexA`，LexA 版）；PN（`NP225-GAL4`）；**APL**（`GH146-GAL4`，或 APL 專一的交集策略） | 活體，雙光子 910 nm（Chameleon Ultra II，140 fs）；Movable Objective Microscope ＋ Zeiss 20×/NA 1.0 W；GaAsP 光電倍增管；ΔF/F 以 ImageJ 手繪 ROI，5 幀移動平均、內插到 0.09 s | 兩類讀數：(1) 葉的最大 ΔF/F 與 32/22 °C 比值；(2) 細胞體活動圖的族群稀疏度與氣味間 Pearson 相關。⚠️ **本篇明確記下一個造影本身的溫度假象：對照果蠅在 22 → 32 °C 的反應下降約 45%**（圖 4d：0.28 → 0.155），論文列了三個可能原因（GCaMP3 的溫度依賴、細胞鈣動力學、KC 放電率）**而沒有分辨是哪一個**。本篇所有 32 °C 的結論都疊在這個下滑上 |
| [[s-honegger-2011-sparse-coding-population]] | GCaMP3 | 全部 [[e-kenyon-cell]]（[[e-ok107-gal4]]） | 活體雌蠅，雙光子（Prairie Ultima ＋ Chameleon XR 調至 920 nm，樣品處 8–10 mW）；水浸 60×/NA 0.9 或 40×/NA 0.8；約 300 × 300 像素、像素駐留 1.6 µs、約 3.8 Hz；**量 KC 細胞體**，每顆畫 6–8 像素直徑的小 ROI；基線取刺激前 8 s，反應窗為刺激後 0.5–4.5 s | 單顆細胞的 dF/F 在 1–3 的量級，據此判定「有反應」（峰值 > 基線 2.33 SD，且五次中超過半數）。**本篇同時示範了一個容易混淆的地方**：該篇圖 1E 的「每像素平均 dF/F」是把整個區域（含大量不變的像素）一起平均，量級在 10⁻⁵，**與單顆細胞的 dF/F 相差五到六個數量級，不是同一個量** |
| [[s-yamagata-2015-distinct-reward-dans]] | GCaMP3 | stm-PAM（`R48B04-GAL4`）與 ltm-PAM（`R15A04-GAL4`） | 活體，雌蠅；以微操作器送上 2 M 蔗糖、3 M 阿拉伯糖或 3 M 阿拉伯糖＋2 M 山梨醇的液滴（圖 S7，本庫未取得） | **結果是陰性的，而且沒有進入任何結論**：兩個次群對三種糖的反應輪廓「沒有明顯差異」，阿拉伯糖的反應與蔗糖相似、只是強度較低。**全篇唯一一次直接量兩群細胞的活動，而兩群分不出來** |
| [[s-tomchik-2009-camp-dynamics]] | G-CaMP 1.6 | [[e-kenyon-cell]]（238Y） | 離體腦，共軛焦；α、α′ 葉與萼部；ΔF/F0（%） | 多巴胺、章魚胺本身幾乎不引起 KC 鈣上升；提高 cAMP 後，KC 對乙醯膽鹼的鈣反應變大 |
| [[s-hige-2015-heterosynaptic-plasticity]] | GCaMP6f | 全部 KC（R13F02-LexA） | 活體，雙光子 920 nm；KC **細胞體**；某顆細胞「有反應」＝峰值超過基線 2.33 個標準差 | 配對前後 KC 對氣味的反應沒有配對專屬的改變；KC 對氣味的稀疏反應與兩種氣味的重疊比例 |
| [[s-handler-2019-dopamine-receptor-timing]] | GCaMP6s | [[e-mbon]]：γ4（離體 VT026001-Gal4、在體 R53C03-LexA）、γ2、γ5；[[e-dopaminergic-neuron]]：基因型表標為「γ4–5 DANs」的 R58E02-LexA（Felsenberg 2017 說同一品系標 13 型 PAM，見 [[e-r58e02]]、[[syn-contradictions]] 1.5） | 雙光子 920 nm；MBON 樹突在區室內的鈣；KC 刺激後 2 s 內的峰值 | KC→MBON 突觸變強或變弱；DAN 活動在順向、逆向配對時是否相同 |
| 同上 | ER-GCaMP6-210 | KC 軸突（OK107-Gal4），γ4/γ5 區室 | KC 刺激後 1 s 平均，以前 2–4 s 標準化 | 只在多巴胺先到時，內質網才放鈣（DopR2 那條路徑） |
| [[s-cohn-2015-coordinated-neuromodulation]] | sytGCaMP；GCaMP6s | sytGCaMP：γ KC 末梢、各格 DAN 末梢（TH＋DDC 啟動子）；GCaMP6s：成對的 γ MBON | 活體與離體，雙光子；γ 葉 12–18 層體積成像；KC 末梢以正規化強度輪廓呈現（相對值） | 同一條 KC 軸突在不同格的末梢鈣不同；DAN 群體的相反樣式；MBON 增強與減弱 |
| [[s-felsenberg-2017-re-evaluation]] | GCaMP6f／6m | PPL1 DAN 細胞體（MB504B 等）、PAM 的 γ5 區（R58E02-LexA，6m）；γ2α′1 MBON、V2 MBON | 離體 910 nm；活體以 5 s 氣味的 AUC 除以同一隻對新氣味的 AUC | MBON 活化後 DAN 的反應；訓練後 γ2α′1 MBON 對 CS− 反應變大 |
| [[s-felsenberg-2018-memory-extinction]] | GCaMP6f／6m | PAM 末梢（R48B04）；MVP2、M4β′、M6 的樹突與軸突 | 同 Felsenberg 2017 的讀法 | γ5 PAM 被 M4β′／M6 活化；消退前後新舊記憶的鈣痕跡 |
| [[s-huang-2024-dopamine-memory-dynamics]] | jGCaMP7b | PPL1-α′2α2（R82C10-LexA）、PPL1-α3（MB065B） | 頭固定的活果蠅；氣味 5 s 或 10 s 期間相對基線的平均 ΔF/F；只當對照，主實驗用電壓成像 | **與同型細胞的電壓成像對照**（延伸圖 13）：吸引氣味讓 PPL1-α3 放電明顯下降，鈣訊號卻幾乎不變（ACV 與基線無統計差異）；OCT 配電擊時鈣訊號小於兩者分別給的相加，作者歸因於指示劑飽和 |
| [[s-mao-2009-dopaminergic-neuron-types]] | G-CaMP（版本未寫） | [[e-dopaminergic-neuron]]（TH-GAL4） | 活體，頭頂開窗、覆塑膠膜；20× 物鏡、488 nm、每秒 4.4 張；垂直葉四段的 DAN 末梢（α 尖端、α′ 尖端、上段、下段連交界）；ΔF/F＝(刺激中最亮的連續 5 張平均 − 刺激前 5 張平均) ÷ 刺激前 5 張平均 | 四段 DAN 對電擊（定電流 0.0001–0.1 mA）與氣味的反應排序不同；配對前後的 Post/Pre（訓練後 10 分鐘 ÷ 訓練前 5 分鐘 × 100%）。**只看得到上升**（對照 Huang 2024 延伸圖 13） |
| [[s-dylla-2017-trace-conditioning-dan-plasticity]] | GCaMP3 | [[e-dopaminergic-neuron]]（TH-GAL4，另帶 mb247-DsRed 當地標）；[[e-kenyon-cell]]（[[e-ok107-gal4]]） | 活體，共軛焦 20× 水鏡、每秒 5 張、每回合只拍前 45 秒；九個蕈狀體區室；ΔF/F0 的 F0 取第 3–24 張，再除以「第 2 回合丁醇反應在反應最強那一區的最大值」 | DAN 與 KC 對 CS、電擊的聯結式改變；DAN 電擊反應與流經果蠅電流的對數相關（Spearman ρ：γ1 0.636、γ2 0.330、γ5 0.481、β′2 0.583）；九區空間樣式的夾角 |
| [[s-burke-2012-octopamine-dopamine-reward]] | GCaMP3.0 | [[e-dopaminergic-neuron]]：0104-GAL4 標的約 40 顆 PAM | 剖開頭殼的活體（800 µl 無糖 HL3 類似液）；β′ 葉尖固定 ROI；每秒 3 張；F 取前 24 張（＝前 8 秒）的平均；取施藥後 5 秒內的峰值 | 浴中終濃度 5 mM 章魚胺使 ΔF/F 峰值達約 0.50，先加 2.45 mM mianserin 則只約 0.13（各 n＝11，※ 從圖 4c 判讀）。**注意 30 秒處單純施液也造成約 0.2 的瞬跳，與 mianserin 組對章魚胺的反應同量級** |
| [[s-pribbenow-2022-postsynaptic-plasticity]] | GCaMP6f | [[e-mbon]]：M4/6（MB011B 或 [[e-vt1211]]）、α′3 MBON（MB027B）；[[e-kenyon-cell]]（[[e-ok107-gal4]]、MB369B） | 離體＋TTX：M6 樹突對噴注乙醯膽鹼的鈣峰值；活體：β′2 樹突與 M4 軸突取氣味開始後 3 秒的 AUC、α′3 取峰值。活體每種條件 9–12 個半腦、來自 5–7 隻果蠅（**圖上的 n 是半腦數，不是果蠅數**） | 離體配對前後的峰值比約 1.05–1.06（n＝18）；活體糖訓練前後的 AUC 比約 0.65（n＝9）；α′3 在十次氣味後 MBON 反應由約 0.32 降到約 0.07，同格 KC 不變（約 0.88 → 0.85） |
| [[s-eschbach-2021-learned-innate-valence-integration]] | GCaMP6f | **幼蟲** MBON-m1（SS02163）與 CN-33（SS02108） | 一齡幼蟲夾在微流道晶片（通道寬 300 µm），雙光子 925 nm、25× 水鏡、每秒 35 張、6 層層距 2 µm；量神經突；以 tdTomato 校正，ΔF/F₀ 的基線取刺激前 5 秒 | 氣味經側角活化兩型細胞（KC 以 TNTe 阻斷後仍上升）；光活化全部 KC 時反應雙向，加 PTX（拿掉抑制）後變強烈興奮、加 MCA（拿掉興奮）後消失；嫌惡訓練後 MBON-m1 對 CS+ 的反應降到約三成（9 隻，※ 從圖判讀） |
| [[s-aso-2023-upwind-neurons]] | GCaMP6s | UpWiN（R64A11-LexA） | 離體腦，雙光子；ROI 取**樹突與軸突徑的交界**；光活化 MBON 1 秒、9 次、間隔 30 秒後平均 | 活化 MBON-α3 時 UpWiN 的峰值約 0.43 ΔF/F（n＝5）、同時活化 MBON-α1 時約 0.04（n＝7）；**單獨活化 MBON-α1 在鈣訊號上看不到可偵測的抑制**（n＝11），但它有效抵消了 MBON-α3 的興奮。圖說沒有報告任何統計檢定，「effectively canceled」是目視判斷 |
| [[s-takemura-2017-alpha-lobe-connectome]] | GCaMP6s（opGCaMP6s，密碼子最佳化） | MBON-α1（52G04-LexA） | 離體腦，雙光子量 α1 區的樹突螢光；**原始螢光、未標準化** | PAM-α1 光刺激後的慢速鈣上升（數秒到峰、約 20 s 回落），n＝7 |
| [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] | **GCaMP3**（離體，四個區室）與 **syt::GCaMP6s**（活體，只在末梢） | 離體：`TH-lexA>lexAop-GCaMP3` 或 `TH-gal4>uas-GCaMP3` 量 PPL1 末梢；活體：`R82C10-LexA>lexAop-syt::GCaMP6s` 量 α2α′2 末梢。活體成像為 Leica TCS SP5 II、25× 水浸、488 nm 氬雷射、PMT 510–550 nm、2 frames/s | %ΔF/F₀。**基線的定義是本篇特有的**：取前 60 s 內每 10 s 分箱的**最小值**的平均，而不是整段平均；訓練那一分鐘（60–120 s）取曲線下面積 | 兩種讀數回答兩個不同的問題：離體 GCaMP3 量「KC 的膽鹼訊號有沒有被 DAN 收到」，活體 syt::GCaMP6s 量「關掉 KC 之後 DAN 的末梢活動掉多少」。⚠️ **後者的讀數沒有扣除自發活動，而同篇顯示自發活動本身被同一個操作壓低約 42%** |
| [[s-frances-2026-sugar-sensor-ltm]] | GCaMP3（主要）、GCaMP6s（較靈敏的重現）、GCaMP6f（dFB） | 腦內 Gr43a 神經元（Gr43a^GAL4^）；dFB 神經元（70H05-GAL4） | 活體雙光子；ROI 手畫，以加糖前 30 s 為基線；反應值＝注入到紀錄結束的平均 | 飽食果蠅對果糖無反應、間隔訓練後恢復（約 +65%）。**作者寫明 GCaMP6f 的基線螢光太暗、找不到 Gr43a 神經元，所以才用 GCaMP3**——這是庫內少見、明講選版本理由的一篇 |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | GCaMP6f | DPM 神經元（VT064246-GAL4 或 VT064246-LexA） | 離體腦（P2X2 ＋ 2.5 mM ATP 灌流 90 s）與活體（CsChrimson、30 s 2 Hz 627 nm）；ΔF/F ＝ (Fn − F0)/F0 × 100%，取 0–30 s 與 31–120 s 兩段平均；**n 的單位是記錄到的細胞體數，不是果蠅隻數** | 活化 PAM 或 PAM-α1 都使 DPM 的鈣下降（離體約 −40%、活體約 −20%，※ 從圖判讀）；抑制在光刺激結束後仍持續加深 |
| [[s-basnak-2025-head-direction-cue-learning]] | jGCaMP7f | EPG 頭向細胞（R60D05-Gal4 > 20XUAS-IVS-jGCaMP7f，VK00005） | 頭固定、走在浮球上的活果蠅（[[e-trackball-assay]]），雙光子成像原腦橋；切 25–40 個 ROI，ΔF/F 的基線 F ＝ 該 ROI 整段試驗的第 10 百分位；每個時間點擬合 von Mises 求活動峰位置、寬度、高度 | 活動峰寬度約 99°–119°、高度約 1.1–1.7 ΔF/F（※ 從圖判讀）隨線索亮度與熟悉度改變；**本庫第一筆用 GCaMP 量中央複合體的來源** |
| [[s-jovanoski-2023-reward-seeking-despite-punishment]] | GCaMP6f ＋ myr::tdTomato | [[e-r48b04-gal4]] 標到的 PAM DAN 末梢：β′2、γ4、γ5n 三個 ROI 在**同一個成像平面**內 | 活體雙光子，910 nm、40× 0.8 NA 水鏡、256×256 @ 5.74 Hz；讀數是 **ΔR/R₀**（GCaMP6f 除以 tdTomato 的比值），R₀ 取刺激前 5 秒（圖 6d 取 10 秒）；峰值取刺激起算 0–20 秒內的最大值 | 同一隻果蠅三格的分工（β′2／γ4 對氣味大、γ5n 對糖大）；飢餓與脫水各自調高哪一格對糖或水的反應。**比值法是為了扣掉果蠅進食時的頭部移動** |
| [[s-wang-2023-forgotten-memory-retrieval]] | jGCaMP7f（20×UAS） | KCαβ 的 α3 區與萼部（VT49246-GAL4）、MBON-α3（G0239-GAL4）；方法節另列 PPL1-α3（MB630B）的參數，**但全篇沒有它的成像結果** | 活體，上置式顯微鏡、40× 水浸物鏡、488 nm（強度 6%）、5 Hz；KC 組 bin 1／曝光 19 ms，MBON 與 PPL1 組 bin 4／曝光 50 ms。讀數一律是同隻果蠅內 CS+ 與 CS− 的配對比較 |
| [[s-matsuno-2026-age-related-memory-generalization]] | GCaMP（型號未指明，？待查）在 MB060B 標到的 PPL1；另以 MB080c 在 MBON-α2sc。PPL1 取 4 Hz × 4 分 16 秒共 1,024 幀做傅立葉轉換；MBON 的氣味刺激每次 30 s、氣流 200 ml/min、間隔 2 分鐘 | **庫內第一筆把鈣訊號當成「振盪」分析的來源**：取 < 0.05 Hz 的功率（老年受訓約 3.2 對年輕受訓約 0.2）。MBON 那一側的讀數是 log~10~(CS+ 峰值／CS− 峰值)，方法節寫明選比值的理由是「以倍率表示選擇性、分布對稱於零、避免基線反應小時百分比不穩」。**同篇的麩胺酸感測器 iGluSnFR 則用絕對螢光值，而兩個年齡畫在不同的縱軸尺度上**（1,500 與 2,000），跨年齡不可比 |
| [[s-caron-2013-random-convergence]] | **GCaMP3**（`UAS-GCaMP3` ×2，由 [[e-ok107-gal4]] 驅動），離體腦，2 Hz 拍萼部 | 庫內**最早的一代 GCaMP**（2013 年）。用途不是量反應大小，而是當成「哪一個微小球被這個嗅小球驅動」的指示器：色階下限設在 **ΔF/F ＝ 15%**、上限 80%，低於下限的不顯示。**所以「刺激一個嗅小球會活化幾個微小球」這個計數取決於這個門檻，而該篇沒有說明門檻怎麼定** |
| [[s-hige-2015-individualized-mbon-tuning]] | **同一篇裡用了兩代**：KC 細胞體 **GCaMP6f**（OK107 驅動），MBON 與 KC 軸突 **GCaMP5**（split-GAL4 或 OK107） | **庫內唯一一筆在同一篇內以不同世代指示劑比較兩層的來源**，而論文沒有做跨指示劑的對照。作者檢查的是另一件事：同一顆 MBON 的軸突與樹突反應高度一致（r ＝ 0.92 ± 0.013，五型 10 顆細胞）。**另一個值得記的觀察**：α2sc 的細胞體有時完全量不到鈣訊號，而全細胞記錄顯示它對每個氣味都放電——作者歸因於細胞體的電壓閘控鈣通道少、以及細胞體到樹突那段極長的主突起 |
| [[s-owald-2015-mbon-activity-behavior]] | **GCaMP6m** | [[e-vt1211]] 驅動（M4β′ ＋ M6） | 雙光子 910 nm（70 fs、80 MHz）、256 × 128 像素、**11.5 Hz**、40×／0.8 NA 水鏡；量 β′ 葉的樹突與突觸前小結。基線 F 取掃描開始後 9 秒起算的 8 秒窗、反應視窗 2.5–12.5 秒；**一側半腦算一個獨立的 n** | 訓練後 CS+ 相對 CS− 的峰值差（對假訓練的百分比）。**γ 葉的訊號低於雜訊所以沒用**，全部結論來自 β′ |
| [[s-franke-2026-octopamine-tunes-dan]] | GCaMP6m | **幼蟲**：KC（`H24-GAL4`）、pPAM 合量（`R58e02-GAL4`）、單顆 DAN（`SS01696`＝DAN-h1、`SS00864`＝i1、`MB316B`＝j1、`SS01757`＝k1）、DL1 兩顆（`MB054B`＝DAN-f1/g1） | KC 量萼部與各葉區室，DAN 量**細胞體**；離體腦浴灌章魚胺／酪胺／多巴胺 | 四顆 pPAM 對兩種胺的反應模式各不相同；DL1 兩顆被壓低（軸名為 norm. **min** ΔF/F₀）。**讀數定義為「相對基線的最大差值」再與載體對照比，誤差棒的統計量全篇未定義** |
| [[s-zimmerman-2026-larval-mb-laterality]] | **GCaMP6m 與 syt::GCaMP6s 兩套** | **幼蟲**：GCaMP6m 在 KC（`R14H06-GAL4`）；突觸前定向的 syt::GCaMP6s 在 MBIN（`Vmat-T2A-GAL4`）與五型 MBON（split-GAL4）。兩套都共表現 `MB247-RFP` 與 `Orco-RFP` | 一齡幼蟲活體雙色體積成像；KC 量葉內軸突的整體（bulk）訊號，MBIN／MBON 逐區室畫 ROI；取刺激開始後 15 秒內的峰值，同側與對側做配對 t 檢定加 Holm 校正 | 單側燒斷觸角神經後：KC 幾乎只有同側反應；MBIN 十格的同側／對側差全部不顯著；五型 MBON 分三群（c1、a2 同側偏，m1 對側偏，i1、h1/h2 對稱）。**※ 本庫提醒：KC 用 GCaMP6m、MBIN／MBON 用 syt::GCaMP6s，而且一個量 bulk、一個量區室 ROI，所以幅度不能跨組比**（來源頁圖 2 解讀 3） |
| [[s-yamagata-2026-nachr-dan-odor-choice]] | **GCaMP6s.brpS.mCherry 比值法** | 成蟲活體：以 `R15A04-GAL4` 表現於 PAM，GCaMP6s 融合活性區蛋白 Brp 的短版（brpS）**定位到活性區**，再除以同株表現的 mCherry 校正感測器量多寡；取 log₁₀ 比值 | 氣味反應在 β′1 與 α1 被 Dα1 敲低減弱、糖反應三格皆不顯著（N ＝ 5）。**比值法的好處是不受表現量差異影響，代價是讀數不是 ΔF/F，不能與庫內其他篇並比** |
| [[s-ullah-2025-contradictory-memory]] | jGCaMP7f（`20×UAS-jGCaMP7f`，BDSC #80906） | 三型 [[e-kenyon-cell]]：αβ（[[e-vt49246-gal4]]）、α′β′（[[e-vt30604-gal4]]）；γ 那三格的圖說**沒有指明品系**（※ 推論：依同篇其餘 KCγ 實驗應為 [[e-r16a06-gal4]]） | 活體，頭部以流動性複合樹脂固定、紫外燈硬化後開窗；Olympus FV3000 共軛焦、40× 水浸物鏡、488 nm 強度 0.2–1%、4 幀／秒。氣流序列：空氣 20 s → CS+ 10 s → 空氣 30 s → CS− 10 s → 空氣 10 s。Fiji 的 TrakEM2 對位、手動 ROI、扣鄰近同大小同形狀背景；F0 取給氣味前 5 s；長條圖為 10 s 給氣味期間 ΔF/F0 的平均 | 訓練後 24 小時 CS+ 與 CS− 的差異在哪一個區室出現：α3 只在單獨獎賞（P ＝ 0.0366）與單獨嫌惡（0.0405）、牴觸訓練後量不到（0.1074）；β′1 在嫌惡（0.0160）與 R + P（0.0357）；γ1pedc 只在 R + P（0.0053）。**九格全部是同一群果蠅內部的配對 t 檢定，沒有任何跨訓練組的比較**，而「痕跡換了地方」這個結論要靠跨組比較 |
| [[s-reyes-2026-vpm3-sleep-arousal]] | GCaMP6s | **成蟲離體腦**：章魚胺神經元 VPM3（`24E06-GAL4`，標 VPM3＋VPM4）；上游的扇形體背層以 `23E10-LexA>CsChrimson` 用 633 nm 光活化 | ROI 畫在**扇形體第 6 層**的 VPM3 末梢（不是細胞體）；讀數取刺激後的 ΔF/F₀ **最低點**，因為預期是抑制；n ＝ 8 個腦 | 刺激 dFB 使 VPM3 的鈣下降到約 −15.8%，而缺 `23E10-LexA`（因此沒有 CsChrimson）的對照約 +3.8%，p ＝ 0.014。**這是庫內少數「量抑制」的鈣成像**，對照同時排除了光漂白與紅光假影；但該篇沒有報告基線螢光、取樣率或平均窗長 |
| [[s-barnstedt-2016-kc-cholinergic]] | **GCaMP5（圖 2A–2E）與 GCaMP6f（其餘全部）** | UAS：R21D02-GAL4、R39A05、R56F01、R66C08、R24H08、MB549C、MB112C；lexAop：R15B01-LexA | 離體腦的 M4/6 樹突（寬場，33.3 Hz）、M4/6 突觸前末梢（雙光子，5.92 Hz）、活果蠅的 M4/6 軸突；峰值 ΔF/F₀ | 乙醯膽鹼劑量反應與菸鹼劑量反應。**⚠️ 本篇正文把 GCaMP5 量到的乙醯膽鹼反應與 GCaMP6f 量到的菸鹼反應並排比較**（「菸鹼大於 100 µM 乙醯膽鹼」），跨指示劑，不能當成藥效強度的比較 |
| [[s-chan-2026-biased-connectivity-categorization]] | **GCaMP6f** | `OK107`（全 KC）、`NP3061`（αβ）、`c305a`（α′β′）、`GMR71G10`（γ），全部搭配 `UAS-NLS-mCherry` 作為定位參考 | **KC 細胞體**；ROI 為直徑 5 µm 圓形，訊號減去 0.7 × 環帶背景；F₀ 取氣味起始前 20 幀，反應窗為起始後約 5 秒 | 平均反應強度（ΔF/F₀）與編碼水準（有反應 KC 的比例，門檻 ≥ 4 個標準差且至少 2 輪）；另以族群向量做 PCA、PERMANOVA 與線性分類 |
| [[s-manoim-2026-voltage-dependent-machr-b]] | **GCaMP6f** | `R71G10-GAL4`（γ KC）；三種基因型分別再加 `UAS-mAChR-B-DP`（VID）或 `UAS-mAChR-B`（過度表現） | 活體 γ 葉，Ti:Sapphire 910 nm、20× NA 1.0 水鏡、30 Hz；ΔF/F 以氣味前的基線算 | on 峰、off 峰、氣味反應積分（封包重算：OCT 的 on 反應野生型 1.124 ± 0.155、VID 0.527 ± 0.047、過度表現 0.455 ± 0.075，n ＝ 11／10／9），以及**逐像素強度的機率分布**（圖 4E／4F；封包標籤為 `all (0-2500)`，但圖只畫到 100） |
| [[s-chen-2026-sleep-sk-pattern-separation]] | GCaMP6f（`UAS-IVS-GCaMP6f`，BDSC_52869）＋ `UAS-CD4-tdTomato` 當形態參考 | 全部 KC（[[e-mb010b]]，基因型寫成 `R13F02-p65.AD` ∩ `R52H09-GAL4.DBD`） | 活體，雙光子 920 nm，20× 水鏡，像素 0.47 × 0.47 µm，5 Hz；**單一成像面**的 KC **細胞體**，每隻圈 150–200 個圓形 ROI（直徑 3–5 µm）；F₀ 取氣味前 6 秒平均、F_t 取氣味後 6 秒平均；**有反應的門檻是 ΔF/F₀ 超過基線 3 個標準差** | 族群稀疏度（Vinje & Gallant 2000 式）與氣味間的皮爾森相關（再做 Fisher z 轉換）。**三種睡眠狀態下的稀疏度約 0.938／0.902／0.945**（※ 從圖 2D 判讀） |
| [[s-warnecke-2026-us-re-exposure-devaluation]] | `UAS-jGCaMP7s`（BDSC_79032）與 `UAS-RSET-jGCaMP8f`（BDSC_605085） | 7s 在 `VT1211-GAL4`（MBON-β′2mp 與 γ5β′2a）；8f 在 `R58E02`（PAM 末梢） | 7s：雙光子 920 nm，750×400 像素（約 300×300 µm）、60 Hz，每隻只取**隨機一側半腦**；F₀ 取氣味前 5 秒，峰值先減同隻對 5 秒空氣噴的峰值，再減去並除以**假訓練組同種氣味的平均**。8f：量水平葉末端，2 M 蔗糖碰口器 60 秒，只納入腹部變藍（確認吞下）的果蠅 | 7s：訓練後 2 小時 CS+ 反應低於 CS−，給糖後差別仍在（圖 3D）。8f：受訓與假訓練果蠅的糖反應無差別（補充圖 S2J）。**本庫稽核：依該篇自己的正規化式，假訓練組兩種氣味的平均恰為 0，所以圖 3D 的假訓練對照在平均層次是算式保證的** |
| [[s-wang-2026-hunger-aggression-mbon11]] | **`jGCaMP7f`（主力）、`jGCaMP7b`、`jGCaMP7s`、`jRGECO1a`（紅）** | MBON11（[[e-mb085c]]）與 PPL101（[[e-mb320c]] 等）的 γ1 與 pedc 區室 | 25× NA 1.1 水鏡、940 nm（雙色用 1000 nm）、128×128 px、84×84 µm、約 **88 Hz**；AUC 的計算窗：MBON11 對固體食物為靠近後 **1–4 秒**、PPL101 為 **1–5 秒** | **本庫第一筆雙色同時成像**：PPL101 配綠 `jGCaMP7b`／MBON11 配紅 `jRGECO1a`，再把顏色對調重做一次，兩次都得到「PPL101 吃飽大、MBON11 飢餓大」。對調顏色正是為了排除兩種指示劑亮度與動力學不同造成的偏差 |

各篇的參數與數值見 [[numbers]]。
## 已知的問題

- **ΔF/F 數值不可跨篇比較。** 版本不同、表現在不同細胞、用不同顯微鏡、讀取的時間窗與基線定義不同。Tomchik 的「15% ΔF/F0」、Hige 的「超過 2.33 SD」、Handler 的「峰值 1.22 → 0.42」不是同一把尺。
- **成像本身會讓訊號變暗。** Hige 2015 的不給光對照組，KC 反應在配對後也一樣小幅下降，作者歸因於雷射反覆照射造成的漂白（螢光蛋白逐漸變暗）與光損傷。沒有這組對照，下降就會被誤讀為 KC 也學到了東西。
- **鈣上升不等於送出更多訊號。** Tomchik 2009 用 KC 軸突的鈣增強推論「突觸前可塑性」，但沒有量 KC 對 MBON 的傳遞（見 [[t-dopamine-to-plasticity]]）；Cohn 2015 的 sytGCaMP 雖然只在末梢發光，量的仍是鈣，不是傳遞物質的釋放量，DAN 末梢的鈣也只是多巴胺釋放的代替指標。
- **正規化後只剩相對值。** Cohn 2015 的 KC 末梢輪廓經正規化，四格的變化相加約為零，一格變亮必然伴隨別格「相對」變暗。
- **同一顆神經元，樹突與軸突的讀數可以不同。** Felsenberg 2018：學習後 M6 的軸突對 CS+ 反應較大、樹突沒有差別。
- **看不到放電「減少」，強刺激時又會飽和。** Huang 2024 延伸圖 13：同一型 PPL1-α3，電壓成像看到吸引氣味讓放電下降，jGCaMP7b 幾乎看不出來；氣味加電擊時鈣訊號又低於相加。所以用 GCaMP 量 DAN 時，「沒看到下降」不能讀成「沒有下降」，「不到相加」也可能只是飽和。限制：兩種成像是不同批果蠅（鈣 14 隻、電壓 16 隻），PPL1-α′2α2 的鈣成像與電壓成像也用不同品系。
- **對小變化不敏感。** Tomchik 來源頁提醒，G-CaMP 1.6 測不到細胞電位的小幅變化，所以「多巴胺不會激發 KC（不引起去極化）」只能讀成「不引起可偵測的鈣上升」。
- **ER-GCaMP 的方向容易讀反。** 變暗代表放鈣。Handler 2019 在順向配對（KC 在前、DAN 在後）時量到一個顯著的小幅變亮，正文沒有提；來源頁的推論是可能代表內質網回收鈣，也可能是感測器假象（見該來源頁 3.5 節）。

- **軌跡會漂，陰性結果要和漂移比。** [[s-dylla-2017-trace-conditioning-dan-plasticity]] 的 ΔF/F0 軌跡在刺激後普遍緩慢漂到基線以下，**訓練前後、配對與不配對兩組都有**（該來源頁第五節第 2 條）。所以任何「低於基線」的訊號都要先和這段漂移比；該篇想找的「預期的電擊沒來時 DAN 下降」正好會被埋在裡面。同一篇的另一個問題同型：不配對組的 CS 反應一路往下掉（作者自承分不出是神經元疲乏、氣味變淡還是漂白），所以「配對組相對較大」也可能是「配對組沒有掉下去」。
- **鈣看不到抑制，卻看得到抑制的後果。** [[s-aso-2023-upwind-neurons]] 圖 4C：單獨光活化抑制性的 MBON-α1 時，UpWiN 的鈣訊號看不到任何可偵測的下降（n＝11），但同時活化 MBON-α1 與 MBON-α3 時，MBON-α3 原本約 0.43 的興奮被壓到約 0.04。**抑制性輸入在鈣上是「看不見的」，只有在它抵消別的興奮時才顯現。** 該篇的電生理（全細胞記錄）才直接看到 17 顆 UpWiN 中有 4 顆被抑制。這條與下面「看不到放電減少」是同一類限制的兩個面向。
- **效果小的時候，比值要看絕對幅度。** [[s-pribbenow-2022-postsynaptic-plasticity]] 離體誘發的增強是後測／前測約 1.05–1.06（約 5–6%，n＝18），而它的陰性對照組（降低 α2）平均約 1.03——兩者差距小，論文沒有做兩組之間的直接比較（該來源頁 3.3 評價）。同篇 FRAP 在 20 分鐘的回復幅度也只有約 8%。
- **ROI 畫在哪裡會換掉問題。** [[s-burke-2012-octopamine-dopamine-reward]] 的 ROI 取在 β′ 葉尖（PAM 的軸突末梢），而它自己的 Brp::GFP 與 GRASP 顯示章魚胺的接觸點在 ampr（PAM 推定的樹突端），論文沒有說明為何選軸突端（※ 推論）。[[s-aso-2023-upwind-neurons]] 則刻意取在樹突與軸突徑的交界。比較兩篇的 ΔF/F 之前，先確認量的是同一段神經突。
- **「用最小值當基線」會把下降的幅度算大。** [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 的基線取前 60 s 內每 10 s 分箱最小值的平均，**比取整段平均更低**，所以同一段訊號換算出的 %ΔF/F₀ 會更大。這在該篇內部一致（實驗組與對照組用同一套算法），但**跨篇比較幅度時要先看基線怎麼定**——本頁其餘各列多數用的是刺激前一段的平均。
- **自發活動是分母也是訊號。** 同一篇裡，α2α′2 DAN 的自發活動在關掉 KC 後降約 42%，而訓練誘發反應的讀數並沒有扣掉它。**所以「誘發反應降 39–52%」這個數字裡，有一部分可能只是起跑線被拉低**（該篇未分離，本庫未能估計比例）。這是「鈣訊號有基線漂移」之外的另一種基線問題：基線本身被實驗操作改變了。
- **幼蟲與成蟲的製備差很多。** [[s-eschbach-2021-learned-innate-valence-integration]] 把一齡幼蟲夾在微流道晶片裡、每秒 35 張、以 tdTomato 校正動作；成蟲的實驗多半是開窗固定、每秒 1–5 張。取樣率、動作校正與基線定義都不同，ΔF/F₀ 不可跨階段比較。

## 相關

- 其他感測器：[[e-epac-camp-sensor]]；活化工具：[[e-p2x2]]、[[e-cschrimson]]；靜音工具：[[e-kir2-1]]、[[e-ttx]]
- 細胞：[[e-kenyon-cell]]、[[e-mbon]]、[[e-dopaminergic-neuron]]、[[e-th-gal4]]、[[e-r58e02]]
- 製備：[[c-ex-vivo-explant]]
- 概念：[[c-kc-mbon-plasticity]]、[[c-camp-signaling]]、[[c-presynaptic-calcium]]
- 主題：[[t-dopamine-to-plasticity]]
- 來源：[[s-wang-2008-early-memory-trace-mb]]（2026-12-21 加入）、[[s-tomchik-2009-camp-dynamics]]、[[s-hige-2015-heterosynaptic-plasticity]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-cohn-2015-coordinated-neuromodulation]]、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-mao-2009-dopaminergic-neuron-types]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-burke-2012-octopamine-dopamine-reward]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-eschbach-2021-learned-innate-valence-integration]]、[[s-aso-2023-upwind-neurons]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-jovanoski-2023-reward-seeking-despite-punishment]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-matsuno-2026-age-related-memory-generalization]]、[[s-caron-2013-random-convergence]]、[[s-hige-2015-individualized-mbon-tuning]]、[[s-owald-2015-mbon-activity-behavior]]、[[s-ullah-2025-contradictory-memory]]、[[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（2026-12-07 加入）

