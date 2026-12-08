---
title: GMR71G10-GAL4 品系（R71G10）
created: 2026-12-08
updated: 2026-12-08
tags: [entity, active, cross-domain]
confidence: medium
---

# GMR71G10-GAL4 品系（R71G10）

**庫內四篇用它取用 γ 型 Kenyon 細胞（KC）的 GAL4 驅動品系，BDSC #39604。** 它屬於 Janelia 的 GMR（Rubin GAL4）系列，由一段基因體增強子片段驅動 GAL4，不是 split-GAL4（[[e-split-gal4]]），所以標記範圍比 split 寬。**本頁存在的理由是庫內四篇對它標哪一型 KC 的說法不一致，而三篇對一篇**（見「已知的問題」）。

## 是什麼

Pfeiffer et al. 2008 把果蠅基因體切成數千段調控序列，各自接上 GAL4 做成一套品系庫，命名規則是 `R` ＋ 片段編號（也寫成 `GMR`，兩種寫法指同一條品系）。**`R71G10` 與 `GMR71G10` 是同一條**，庫內兩種寫法各兩篇（`GMR71G10-Gal4`：Chan 2026、Poppinga 2026；`R71G10-GAL4`：Jones 2026、Manoim 2026）。

- **BDSC 編號：#39604**（四篇一致）
- **RRID：BDSC_39604；FlyBase：FBti0309439**（只有 [[s-chan-2026-biased-connectivity-categorization]] 的關鍵資源表登記到這兩項）
- **原始發表：**Pfeiffer et al. 2008（*PNAS* 105:9715–9720）。**本庫沒有收錄這一篇**，所以「這條片段標到哪些細胞」的第一手表現圖譜，庫內沒有。

## 版本與規模（庫內各篇的寫法）

| 來源 | 寫法 | 該頁說它標什麼 | 引的依據 |
|---|---|---|---|
| [[s-chan-2026-biased-connectivity-categorization]] | `GMR71G10-Gal4` | **γ KC** | Pfeiffer et al. 2008（文獻 56） |
| [[s-poppinga-2026-no-memory-through-metamorphosis]] | `GMR71G10-Gal4` | **γ-KC 專一**（原文 "γ-KC specific"） | Pfeiffer et al. 2008；Alyagor et al. 2018 |
| [[s-jones-2026-bap60-swi-snf-ltm]] | `R71G10-GAL4` | **方法節寫 MBα/β，結果節寫 MBγ**（同篇相反，見下） | 未引原始發表 |
| [[s-manoim-2026-voltage-dependent-machr-b]] | `R71G10-GAL4` | **正文寫 "in KCs"（不分型），圖 7C 圖說寫 "γ KCs"**；造影只量 γ 葉 | 未引原始發表（關鍵資源表只給 BDSC #39604 與 RRID） |

**四篇都沒有量它標了幾顆細胞**，也沒有一篇附表現圖譜：`？待查`。

## 庫內誰用了它

| 來源 | 用來做什麼 | 得到什麼 |
|---|---|---|
| [[s-chan-2026-biased-connectivity-categorization]] | 驅動 `UAS-GCaMP6f` ＋ `UAS-NLS-mCherry`，在 γ KC 細胞體量 12 種氣味的鈣反應（5 隻果蠅，每隻 79–112 顆） | γ 的平均反應強度最低（約 0.11）、編碼水準約 7%；**族群反應分不出食物／非食物**（合併 *p* ＝ 0.14，五隻全部 > 0.07）——這是該篇最穩的一個陰性結果 |
| [[s-poppinga-2026-no-memory-through-metamorphosis]] | 驅動 `UAS-EcR^DN^` ＋ `UAS-Tai^DN^`，阻斷 γ-KC 在變態期的軸突修剪 | 修剪被擋掉的幼蟲仍有 5 小時記憶；但不論修剪有沒有被擋，記憶都撐不過變態。**所以該篇的陰性結果不是「因為沒修剪」** |
| [[s-jones-2026-bap60-swi-snf-ltm]] | 驅動 `UAS-Unc84::GFP` 標記細胞核，做核分選與抗 Pros 染色（圖 4e、補充圖 S3） | 兩型 KC 的多數細胞都有 Pros 蛋白，各有一小群染得更強；訓練沒有讓任一型顯著上升 |
| [[s-manoim-2026-voltage-dependent-machr-b]] | 四種用途：驅動 `UAS-GCaMP6f` 量 γ 葉鈣反應、驅動 `UAS-G-Flamp1` 量 γ 葉 cAMP、驅動 `UAS-mAChR-B-DP`（電壓不依賴的受體）做增益實驗、驅動 `UAS-mAChR-B` 在基因組突變背景上做救援 | 只在 γ KC 表現電壓不依賴的受體就足以把學習指數從 43.46／43.86 壓到 32.80（封包重算，n ＝ 81／65／88）；反過來只在 γ KC 補回正常受體就把基因組突變果蠅救回 46.98（n ＝ 68）。**這條品系在本篇承擔了「效應發生在 KC」的全部證據** |

數值見 [[numbers]]。

## 已知的問題

1. **⚠️ 它標哪一型 KC，庫內四篇說法不一致，而且其中一篇自己前後矛盾。** [[s-jones-2026-bap60-swi-snf-ltm]] 的方法節寫 "To label MBα/β and MBγ neurons separately, we used **R71G10-Gal4** (BDSC #39604) and the **MB008B** Split-Gal4 (BDSC #68291), **respectively**"（＝ R71G10 標 α/β），結果節寫 "MBαβ and MBγ nuclei were labeled by expressing UAS-Unc84::GFP with the **MB008B** Split-Gal4 and **R71G10-Gal4** drivers, **respectively**"（＝ R71G10 標 γ）。**本庫 2026-12-08 以兩條外部證據判定結果節版本為準**（※ 推論）：

   - [[s-chan-2026-biased-connectivity-categorization]]、[[s-poppinga-2026-no-memory-through-metamorphosis]] 與 [[s-manoim-2026-voltage-dependent-machr-b]]（圖 7C 圖說逐字 "γ KCs"；正文只寫 "KCs"，但造影只量 γ 葉）都說 #39604 標 **γ**，三篇互不引用、用途也不同（造影、阻斷修剪、受體過度表現）。
   - [[e-mb008b]] 底下三篇（Vogt 2014、Ichinose 2015、Roussel 2026）一致說 MB008B（#68291）標 **α/β**，其中 Vogt 2014 是該品系的原始發表。

   **兩條證據指向同一個方向**：#39604 ＝ γ、#68291 ＝ α/β，也就是 Jones 2026 的結果節。**不確定範圍：**本庫沒有任何一篇的表現圖譜可以直接看，判定全靠其他論文的文字陳述；而且 Jones 2026 的兩節都用 "respectively"，所以不能排除是本庫讀錯句序（兩句的主詞順序確實相反，已逐字核對）。**這一項已回寫進 [[s-jones-2026-bap60-swi-snf-ltm]]，該頁原本採方法節版本。**

2. **沒有任何一篇報告它的脫靶範圍。** GMR 系列是單一增強子片段驅動的一般 GAL4，常同時標到蕈狀體以外的細胞。四篇都沒有附表現圖譜，也沒有一篇做「只標 γ 不標別的」的驗證：`？待查`。這一點與 [[e-r14h06-gal4]] 的狀況相同（該條品系在庫內也有「標 γ 還是 γ ＋ 一部分 α/β」的爭點，見 [[syn-contradictions]] 1.27）。

3. **它在庫內還有第三種用途，而那個用途不要求它標得準。** [[s-poppinga-2026-no-memory-through-metamorphosis]] 的對照組之一是 `GMR71G10-Gal4/+`（只有驅動品系、沒有效應基因），用途是控制遺傳背景；[[e-canton-s]] 的問題 1 也點到它是庫內少數附了 BDSC 編號的品系之一。

## 相關

- [[e-kenyon-cell]] — γ 型 KC 本身；庫內各篇用來取用三型 KC 的品系總表
- [[e-mb008b]] — 問題 1 的另一半：#68291 標 α/β，三篇一致
- [[e-split-gal4]] — 為什麼 split-GAL4 的標記範圍比 GMR 系列窄
- [[e-ok107-gal4]]、[[e-c305a-gal4]] — 庫內另兩條 KC 驅動品系；[[s-chan-2026-biased-connectivity-categorization]] 四條並用
- [[e-r14h06-gal4]] — 同樣有「標哪幾型 KC」爭點的另一條品系
- [[s-chan-2026-biased-connectivity-categorization]]、[[s-poppinga-2026-no-memory-through-metamorphosis]]、[[s-jones-2026-bap60-swi-snf-ltm]]、[[s-manoim-2026-voltage-dependent-machr-b]] — 庫內用它的四篇
