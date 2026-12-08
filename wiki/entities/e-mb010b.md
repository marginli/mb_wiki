---
title: MB010B split-GAL4 品系（MB010B）
created: 2026-12-08
updated: 2026-12-08
tags: [entity, active, cross-domain]
confidence: medium
---

# MB010B split-GAL4 品系（MB010B）

**標記蕈狀體全部三型 Kenyon 細胞（KC）的 split-GAL4 品系，庫內三篇實際用過它。** 它是 Janelia 那批蕈狀體 split-GAL4 的一員（[[e-split-gal4]]），由 [[s-aso-2014-mb-architecture]] 做品系評估。**庫內需要「一次標到全部 KC」時，用的幾乎都是它**——這一頁存在的理由，是三篇用它的方式完全不同：一篇用來關掉 KC、一篇用來圈出量測範圍、一篇用來裝鈣感測器。

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **KC**：Kenyon 細胞，蕈狀體裡代表氣味（與顏色）的神經元，分 α/β、α′/β′、γ 三型。
- **split-GAL4**：把轉錄活化子切成兩半，只有兩段調控序列都作用到的細胞才組得回完整的活化子，所以標記範圍比單一 GAL4 窄（[[e-split-gal4]]）。
- **AD／DBD**：split-GAL4 的兩半，分別是活化區（activation domain）與 DNA 結合區（DNA-binding domain）。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

構築式由 [[s-vogt-2014-shared-visual-olfactory-circuits]] 的方法表寫出（該篇另引 Bräcker et al. 2013 為出處）：

> **R13F02-p65ADZp（attP40）／R52H09-ZpGAL4DBD（attP2）**，標記蕈狀體**全部的葉**。

AD 那一半 `R13F02` 本身是庫內多篇共用的 KC 調控片段，見 [[e-r13f02]]；DBD 那一半 `R52H09` 庫內沒有單獨的頁（待開：`e-r52h09-gal4`）。BDSC 編號 **#68293**，由 [[s-roussel-2026-nadph-flim-metabolism]] 與 [[s-chen-2026-sleep-sk-pattern-separation]] 兩篇各自列出。

同一批的其他四條（MB504B、MB009B、[[e-mb008b]]、MB186B）見 [[e-split-gal4]]；本頁只處理 MB010B。

## 版本與規模

| 來源 | 它對 MB010B 寫了什麼 |
|---|---|
| [[s-vogt-2014-shared-visual-olfactory-circuits]] | 「蕈狀體全部的葉」（方法表）；影像為**部分投影**，解析度只到「葉」，沒有區室。給出完整構築式 |
| [[s-roussel-2026-nadph-flim-metabolism]] | 「MB010B（全 KC）」，RRID:BDSC_68293，來源註明 Aso et al. 2014 |
| [[s-chen-2026-sleep-sk-pattern-separation]] | 關鍵資源表寫 `D. melanogaster: MB010B　BDSC_68293`；**但實驗基因型是把兩半拆開寫的**——`R13F02-p65.AD` 與 `R52H09-GAL4.DBD` 分別列在不同染色體上，正文與圖說只說「在全部 Kenyon 細胞表現 GCaMP6f」，從未出現 `MB010B` 這個名字。※ 推論：兩者是同一條品系的兩種寫法，依據是構築式逐段相符（本庫比對 Vogt 2014 的方法表） |

**三篇都沒有量它標了幾顆 KC**：`？待查`。Vogt 2014 只給「全部的葉」這個定性描述，Roussel 2026 用它建遮罩但報的是遮罩內的細胞數（第 4 組實驗 19 隻果蠅、32 個樣本），Chen 2026 報的是單一成像面上圈出的 150–200 顆 ROI——**那是視野的限制，不是品系的標記數**。

## 庫內誰用了它

| 來源 | 讓細胞帶上什麼 | 用法類型 | 得到什麼 |
|---|---|---|---|
| [[s-vogt-2014-shared-visual-olfactory-circuits]] | `UAS-shi^ts1^`（[[e-shibire-ts]]），阻斷全部 KC 的輸出 | **功能操弄（關掉）** | 顏色記憶在**訓練與測驗兩段都需要**全部 KC（標記範圍小的 201y、MB009B 只在測驗時測得到需求，見 [[c-acquisition-vs-retrieval]]）。全程阻斷後嫌惡與欲求的顏色記憶各剩約 19%／20%（**殘存比例為本庫由該篇圖 7B 柱高計算**，欲求 *n* ＝ 10–23、嫌惡 *n* ＝ 8–23），兩者都顯著。⚠️ 測驗時阻斷使嫌惡學習指數變成 ＋0.03（越過零點），而該篇沒有做「實驗組對零」的檢定 |
| [[s-roussel-2026-nadph-flim-metabolism]] | `UAS-Stinger`（核定位 GFP），**不做任何功能操弄** | **界定量測範圍** | 核標記經門檻後當成無標記 NAD(P)H FLIM 影像的遮罩，用來界定「訊號取自哪些細胞周圍」。**論文自陳遮罩可能含緊貼的皮質膠細胞突起**，所以它圈出的不等於「只有 KC」 |
| [[s-chen-2026-sleep-sk-pattern-separation]] | `UAS-IVS-GCaMP6f` ＋ `UAS-CD4-tdTomato` | **裝感測器（讀出）** | 活體雙光子鈣造影，單一成像面取約 150–200 顆 KC 細胞體，量七種刺激下的族群稀疏度與氣味間相關。**庫內第一筆用它讀 KC 活動的來源**——前兩篇一篇關掉它、一篇只拿它當遮罩 |

> **行為實驗用的是同一組 AD／DBD，但帶的不是效應子。** Chen 2026 的行為果蠅基因型為 `+; nsyb-phiC31, R13F02-p65.AD/UAS-SPARC2-S-mCD8::GFP; R52H09-GAL4.DBD/+`——也就是**行為組的 KC 上帶的是 SPARC 隨機稀疏標記的 GFP，不是任何會改變功能的東西**。本庫未見該篇說明為什麼行為組要帶這個標記（※ 推論：為了讓行為、造影、電生理三套實驗共用同一個遺傳背景；論文沒有明說）。引用「Chen 2026 的行為果蠅是野生型」是錯的。

## 已知的問題

- **三篇的用法分屬三類，不可互相推論。** Vogt 2014 證明的是「關掉它標到的細胞，顏色記憶會壞」；Roussel 2026 只拿它圈範圍；Chen 2026 拿它讀活動。**「MB010B 標到全部 KC」這個前提，庫內只有 Vogt 2014 的部分投影影像支持，而那張圖的解析度只到葉。**
- **「全部的葉」不等於「全部的 KC」。** 三篇沒有一篇報告標記效率（標到的佔 KC 總數幾成），也沒有一篇報告有沒有標到蕈狀體以外的細胞：`？待查`。Chen 2026 的造影分母是視野內圈得出來的 150–200 顆，與品系標了多少無關（見 [[c-sparse-coding]] 的陷阱 6）。
- **Chen 2026 從不寫 `MB010B` 這個名字**，只在關鍵資源表列出它。把該篇的造影品系稱為 MB010B 是本庫依構築式做的對應（※ 推論）。

## 相關

- 同批品系：[[e-split-gal4]]、[[e-mb008b]]、[[e-mb011b]]、[[e-mb112c]]
- 組成片段：[[e-r13f02]]；待開：`e-r52h09-gal4`
- 細胞：[[e-kenyon-cell]]、[[e-mushroom-body]]
- 概念：[[c-acquisition-vs-retrieval]]、[[c-sparse-coding]]
- 工具：[[e-shibire-ts]]、[[e-gcamp]]
- 來源：[[s-vogt-2014-shared-visual-olfactory-circuits]]、[[s-roussel-2026-nadph-flim-metabolism]]、[[s-chen-2026-sleep-sk-pattern-separation]]、[[s-aso-2014-mb-architecture]]（品系評估）
