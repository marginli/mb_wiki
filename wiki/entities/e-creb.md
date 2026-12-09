---
title: CREB／CrebB（果蠅的 cAMP 反應元件結合蛋白）
created: 2026-12-10
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: medium
---

# CREB／CrebB（果蠅的 cAMP 反應元件結合蛋白）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **轉錄因子**：一種蛋白質，結合到 DNA 上的特定序列，決定附近的基因要不要被讀成 mRNA。
- **CRE（cAMP response element）**：CREB 結合的那段 DNA 序列。
- **顯性負型（dominant-negative）**：一種人工做出來的蛋白質變體，自己沒有功能，但會把正常版本擠開，所以表現它等於把原本的功能關掉。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**CREB 是把「細胞被刺激了」翻譯成「開始轉錄新基因」的那個開關，而長期記憶需要它。** 這條線從海兔與老鼠一路延伸到果蠅，是記憶研究裡最早被建立的分子環節之一。

**果蠅的命名要先釐清，因為庫內三種寫法都在用：**

| 寫法 | 出現在 | 指的是 |
|---|---|---|
| **dCreb2**、**dCREB2b** | [[s-krashes-2008-appetitive-ltm-single-session]] | 2008 年當時的基因名；`dCreb2-b` 是它的**阻遏型異構體**，表現它等於關掉 CREB 依賴的轉錄 |
| **CrebB**、**crebB** | [[s-wang-2023-forgotten-memory-retrieval]]、[[s-jones-2025-memory-transcriptome-time-course]] | 現行的基因名，與 `dCreb2` 是同一個基因 |
| **CrebA** | [[s-wang-2023-forgotten-memory-retrieval]] | **另一個基因，不是同一個**。該篇用它當陰性對照：剔除 `crebA` 不破壞提取 |

※ 推論：`dCreb2` 與 `CrebB` 為同一基因的新舊名，依據是兩篇的描述對象一致（阻遏型／RNAi 都指向同一條 CREB 依賴的轉錄途徑）。**本庫沒有收錄任何一篇做過命名對照的來源**：`？待查`。

## 庫內的用法

| 來源 | 操作方式 | 用它做什麼 | 得到什麼 |
|---|---|---|---|
| [[s-krashes-2008-appetitive-ltm-single-session]] | **兩套互補的手法。** (1) `hs-dCreb2-b`（品系 17-2，引 Yin et al. 1994）：37 °C 熱休克 30 分鐘、恢復 2 小時後訓練，**全身性但有時間控制**。(2) `uas-dCreb2-b`（引 Yu et al. 2006）配三條蕈狀體驅動品系 `c739`、`c772`、`MB247`，**有組織專一性但從發育期就作用** | 檢驗單次糖訓練形成的長期記憶是不是 CREB 依賴的 | **兩套都把 24 小時與 3 小時分開了。** 熱休克：24 小時 PI 由約 0.26 掉到約 0.066（對其餘三組全部 *p* < 0.006），3 小時四組無差異（全部 *p* > 0.06）。蕈狀體表現：三條驅動品系的 24 小時都掉到約 0.09（全部 *p* < 0.03），3 小時八組無差異（全部 *p* > 0.3） |
| [[s-wang-2023-forgotten-memory-retrieval]] | **RNAi 剔除（單一條品系）**，泛神經元或細胞專一；另用 **CRE 報導系統**看 CREB 活化 | 檢驗「忘掉的記憶」要靠哪一條分子途徑、在哪一群細胞 | 泛神經元剔除 `crebB`（**不是** `crebA`）破壞提取（補充圖 3c，*p* ＝ 0.0001、0.0005）；限定在 KCαβ 剔除也破壞（圖 3f，*p* ＝ 0.0001、0.0003）；限定在 MBON-α3 則不破壞（補充圖 3d）。CRE 報導顯示訓練後 24 小時 α3 區訊號增加（補充圖 3e）。**該篇的 `crebB` 只用了一條 RNAi 品系**，而同頁的 `orb` 用了兩條互相印證——兩個結論的強度不同 |
| [[s-jones-2025-memory-transcriptome-time-course]] | **兩種用法。** (1) **CAMEL** 報導工具（`6xCRE-splitGal4AD` ＋ `UAS-eGFP;R21B06-splitGal4DBD`）：CREB 被活化時才發 GFP，用來把細胞挑出來定序。(2) 以公開的胚胎／前蛹 ChIP-seq **CrebB 結合位**與蕈狀體 ATAC 開放區取交集 | 把「CREB 活化過的細胞」當成記憶痕跡細胞的候選；並問訓練誘導的基因是不是 CrebB 的目標 | CAMEL 主要表現在 αβ 與 γ 神經元。756 個蕈狀體訓練誘導基因裡，**CrebB 結合 235 個（31%）**，是三個轉錄因子中最廣的（Sr 220 個、Hr38 只有 47 個）。**但結合位不是在蕈狀體量的**，是全生物體胚胎／前蛹資料與蕈狀體開放區的交集，所以這一條是間接的 |

> **只提到、未使用的來源**：[[s-jones-2026-bap60-swi-snf-ltm]] 在「重要性」一段把 CREB 當成這條研究線的起點來交代背景；[[s-yamagata-2015-distinct-reward-dans]] 明寫該篇沒有做任何 CREB 的操作或量測；[[s-hsu-2026-lead-ltm]] 把本頁列在待開頁面清單裡（那個缺口已由本頁於 2026-12-10 填上）。三篇都不算使用。

## 已知的問題

1. **三篇用的是三種完全不同的操作，而且分別對應「關掉它」「關掉它」「看它在哪裡開著」。** Krashes 2008 用顯性負型蛋白質（兩種時空控制），Wang 2023 用 RNAi，Jones 2025 用報導工具與公開的結合位資料。**沒有任何兩篇用的是同一套工具**，所以庫內對 CREB 的結論沒有被真正重複驗證過。
2. **只有一篇在同一個實驗裡做到時間控制。** Krashes 2008 的 `hs-dCreb2-b` 在訓練前 2 小時誘導，這是庫內唯一一筆有時間解析度的 CREB 操作。另外兩篇（`uas-dCreb2-b` 從發育期表現、Wang 2023 的 RNAi）都無法分辨「訓練當時需要」與「發育期就需要」。
3. **「CREB 在蕈狀體裡作用」這個定位，庫內只能到葉的層次，到不了格。** Krashes 2008 的三條驅動品系標到的細胞不完全相同（`c739` 以 αβ 為主、`MB247` 另有 γ、`c772` 另有 γ 與少數 α′β′），三組結果一致，所以支持的是「蕈狀體裡需要」，不是「哪一條葉需要」。Wang 2023 把它定位到 KCαβ（而非 MBON-α3），是目前庫內最細的一筆。
4. **Krashes 2008 的「未誘導時不滲漏」這個對照值得注意，因為它不是必然的。** 該篇報告未熱休克的 `hs-dCreb2-b` 與野生型無差異（*p* > 0.9、*p* > 0.4），所以阻遏型蛋白質的基礎表現量不足以損害記憶。**庫內另外兩篇沒有對應的對照**（RNAi 與報導工具的滲漏問題性質不同）。
5. **Jones 2025 的 CrebB 結合位是跨組織、跨發育期推斷出來的。** 該頁自己寫明這一點，並把「CrebB、Hr38、Sr 合作驅動記憶痕跡」這個主張的強度再往下壓了一級。引用「CrebB 結合 31% 的訓練誘導基因」時要連這個限制一起引。

## 相關

- 概念：[[c-memory-consolidation]]、[[c-transcriptional-memory-trace]]、[[c-activity-regulated-gene]]、[[c-camp-signaling]]（CREB 是這條訊號的下游終點）、[[c-memory-engram]]
- 同類工具：[[e-cycloheximide]]（阻斷轉譯而非轉錄）、[[e-radish]]（另一條被認為與 CREB 平行的穩定記憶途徑）
- 細胞：[[e-kenyon-cell]]、[[e-mushroom-body]]、[[e-mbon-alpha3]]
- 來源：[[s-krashes-2008-appetitive-ltm-single-session]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-jones-2025-memory-transcriptome-time-course]]、[[s-jones-2026-bap60-swi-snf-ltm]]（只提到）、[[s-yamagata-2015-distinct-reward-dans]]（明寫沒做）
- [[numbers]]
- 待開頁面：`e-creba`、`e-camel`、`e-orb`、`c-synaptic-tagging`
