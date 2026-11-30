---
title: "Multimodal cue integration and learning in a neural representation of head direction"
citation: "Nature Neuroscience 28(8), 1729–1740 (2025). doi: 10.1038/s41593-024-01823-z [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12321575/)"
created: 2026-12-01
updated: 2026-12-01
tags: [source, active, visual-learning]
confidence: medium
---
<!-- 本機 PDF：papers/2025-Multimodal%20cue%20integration%20and%20learning%20in%20a%20neural%20representation%20of%20head%20direction.pdf -->

# Multimodal cue integration and learning in a neural representation of head direction

**頭向神經表徵中的多模態線索整合與學習**

| 項目 | 內容 |
|---|---|
| **出處** | Nature Neuroscience 28(8), 1729–1740 (2025). doi: 10.1038/s41593-024-01823-z [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12321575/) |
| 日期 | 收稿 2022-12-25・接受 2024-10-17・線上發表 2025-07-23・刊期 2025 年 8 月（PDF p.1）。**接受到發表隔了九個多月** |
| 通訊作者 | Rachel I. Wilson（rachel_wilson@hms.harvard.edu）。PDF 只有英文名 |
| 作者 | 共 7 人：Melanie A. Basnak、Anna Kutschireiter、Tatsuo S. Okubo、Albert Chen、Pavel Gorelik、Jan Drugowitsch、Rachel I. Wilson。PDF 未標示共同第一作者。分工（作者貢獻段）：Basnak 設計並執行實驗與資料分析；Okubo 與 Gorelik 設計並建造視覺＋風的虛擬環境；Kutschireiter 與 Chen 做計算模型，Drugowitsch 指導 |
| 機構 | Department of Neurobiology, Harvard Medical School（美國波士頓） |
| 資料庫 | 原始資料：DANDI 000289（https://dandiarchive.org/dandiset/000289）。分析程式：Zenodo doi:10.5281/zenodo.15733533；模型程式：Zenodo doi:10.5281/zenodo.13270653；模型模擬資料：figshare doi:10.6084/m9.figshare.26510239 |
| 補充資料 | 延伸資料圖 1–8（Extended Data Fig. 1–8）**都在本機 PDF 內**（PDF p.19–26），本頁已逐張看過；另有 Reporting Summary。PDF 未列其他補充檔 |
| 編輯／審查 | *Nature Neuroscience* 不具名審查，PDF 未列審查人姓名 |
| 經費 | NIH（R34NS123819、U19NS104655、U19NS118246、P40OD018537）；Harvard Medical School 的 Quan 獎學金（Basnak）、瑞士國家科學基金會（Kutschireiter）、Warren Alpert 基金會（Okubo）、NSF 研究生獎學金（Chen）。Wilson 為 HHMI 研究員 |

> 與本庫有關的作者：無。本篇與庫內既有來源的交會處有兩個。其一，它的送風裝置「概念上類似」一個已發表的裝置，引的是 Handler et al. 2019（本庫 [[s-handler-2019-dopamine-receptor-timing]]，該篇第六套實驗的閉迴路送氣管）。其二，它記錄的是**中央複合體**（central complex）的神經元活動，而本庫唯一一篇關於中央複合體功能的來源 [[s-ofstad-2011-visual-place-learning]] 只做了行為（本篇的參考文獻沒有引 Ofstad 2011，已 grep `Ofstad`）。
>
> **本篇為 CC BY 4.0 開放取用**（PDF p.11：「Open Access This article is licensed under a Creative Commons Attribution 4.0 International License」，© The Author(s) 2025），圖片與 PDF 可自由使用與散布。本頁仍逐圖標明出處與授權。

---

## 為什麼重要

**這是本庫第一篇在果蠅學習的當下、記錄到中央複合體神經元活動的來源。** 中央複合體是果蠅腦正中央的一組構造，橢球體（[[e-ellipsoid-body]]）是其中一個環狀部分；把外界線索送進橢球體的細胞叫環狀神經元（ring neuron，本篇叫 ER neuron），依進入哪一圈分成 R1、R2 等型。本庫原本關於中央複合體的全部功能證據只有 [[s-ofstad-2011-visual-place-learning]] 一篇：關掉 R1 型環狀神經元，果蠅就學不會用遠處景物記住一個地點。但那一篇從頭到尾只量行為，所以「果蠅用視覺學地點時，這一區的細胞在做什麼」在本庫是空白（本庫把它列為待填的空缺，見 [[syn-contradictions]]）。本篇用雙光子顯微鏡看一群叫 EPG 的「羅盤細胞」，牠們的活動在一個環上形成一個亮點（活動峰），亮點的位置代表果蠅認為自己面朝哪裡。作者在虛擬實境裡換光線強弱、加風、讓兩種線索衝突、甚至把視覺左右反轉，看這個亮點怎麼變寬變窄、怎麼改認線索。

**它提出的學習機制與本庫其餘來源的蕈狀體機制不同。** 本庫十餘篇談的是蕈狀體（另一個腦區）裡的氣味學習：代表氣味的 Kenyon 細胞（KC）把訊號交給輸出神經元（MBON），兩者之間的接點（突觸）改不改，由多巴胺這個「剛剛發生好事或壞事」的訊號決定。本篇的模型裡沒有好壞訊號：環狀神經元會抑制 EPG（壓低它的活動），模型假設兩者同時活動時這份抑制就變弱，這種「一起活動就改連結」的規則叫赫布式（Hebbian）規則。這條連結一直在改，於是熟悉、穩定的線索自動被賦予較大的權重。這給了本庫一個對照：**同一顆果蠅腦裡，至少有兩種不同的學習規則被提出來**（※ 推論：本庫來源各自量了一種，沒有一篇比較兩者）。

**但要先講清楚它量到與沒量到的。** 本篇量的是 EPG 的活動，從來沒有記錄環狀神經元，也沒有量過任何突觸的強弱。「ER→EPG 突觸在改變」是模型的假設，再用模型解釋活動峰的寬度、高度與位置怎麼變；作者自己寫「我們無法直接觀察這些突觸權重」。所以本篇把 3.28 的空白填了一半：導航時的細胞活動有了，而且活動會隨經驗改變；但改變發生在哪個突觸、是不是 Ofstad 2011 那群 R1 環狀神經元，本篇沒有說。

---

## 論文摘要（原文與中譯）

> Navigation requires us to take account of multiple spatial cues with varying levels of informativeness and learn their spatial relationships. Here we investigate this process in the Drosophila head direction system, which functions as a ring attractor and a topographic map of head direction. Using population calcium imaging and multimodal virtual reality environments, we show that increasing cue informativeness improves encoding accuracy and produces a narrower and higher bump of activity. When cues conflict, the more informative cue exerts more weight. A familiar cue is weighted more heavily and used to guide the remapping of a less familiar cue. When a cue is less informative, it is remapped more readily in response to cue conflict. All these results can be explained by an attractor model with plastic sensory synapses. Our findings provide a mechanistic explanation for how the brain assembles spatial representations through inference and learning.

**中譯**（本節為忠實翻譯，非自撰內容）：

導航需要我們考量資訊量各不相同的多種空間線索，並學會它們之間的空間關係。我們在果蠅的頭向系統中研究這個過程；這個系統以環形吸引子（ring attractor）的方式運作，同時是一張頭向的拓撲地圖。我們用族群鈣成像與多模態虛擬實境環境顯示：提高線索的資訊量會改善編碼準確度，並產生更窄、更高的活動峰。線索衝突時，資訊量較高的線索佔較大的權重。熟悉的線索被賦予較大的權重，並被用來引導較不熟悉的線索重新對應。線索的資訊量較低時，它在線索衝突下較容易被重新對應。這些結果全都能以一個感覺突觸可塑的吸引子模型解釋。我們的發現為「大腦如何透過推論與學習組裝空間表徵」提供了機制上的解釋。

---

## 科普文

### 先說一個限制，它決定下面每一句話有多重

這篇只看了一種細胞（EPG 神經元）的活動。文中所有「某條突觸變強、變弱」的說法，都是電腦模型裡的事，不是在果蠅腦裡量到的。實驗量到的是「亮點怎麼變」，模型負責解釋「為什麼會這樣變」。

### 名詞表（白話）

| 詞 | 意思（連做法一起說） |
|---|---|
| 頭向（head direction, HD） | 果蠅面朝哪個方向。本篇的果蠅頭和身體固定在一起，所以頭向就等於身體朝向 |
| EPG 神經元 | 中央複合體裡的一群細胞，又被稱為「羅盤細胞」。牠們排成一圈，任何時刻只有相鄰的一小段在活動 |
| 活動峰（bump） | 那一小段正在活動的 EPG。它在環上的**位置**代表果蠅認為自己面朝哪裡。本篇另外量它的**寬度**（佔了幾度）與**高度**（亮多少） |
| 偏移（offset） | 活動峰位置與果蠅實際頭向的角度差。每隻果蠅的偏移是任意的，重要的是它**固定不固定**：固定，代表羅盤準 |
| 頭向編碼準確度 | 一段時間內偏移有多固定。1 ＝ 完全固定，0 ＝ 完全亂跳。作者把它當成「線索帶了多少資訊」的操作定義 |
| 環狀神經元（ER neuron） | 把外界線索（某個方向有亮條、風從哪邊來）送進 EPG 的細胞。牠們是**抑制性**的：最活躍的環狀神經元把活動峰「推」到它抑制最少的位置。本篇**沒有**記錄牠們 |
| 虛擬實境 | 果蠅頭固定在顯微鏡下，腳踩一顆浮在氣流上的小球。牠走路轉身時球會轉，電腦依球的轉動把周圍 LED 螢幕上的亮條與送風管轉到相應位置，讓牠「以為」自己在轉 |
| 閉迴路（closed loop） | 上面那種「果蠅的動作決定牠看到什麼」的安排 |
| 增益（gain） | 果蠅轉一度，畫面轉幾度。正常增益 ＝ 1（往右轉，亮條往左移，跟真實世界一樣）；反轉增益 ＝ −1（往右轉，亮條也往右移，像照鏡子） |
| 赫布式學習（Hebbian learning） | 「一起活動的兩顆細胞，連結會改變」這一類規則。本篇模型裡，同時活動的環狀神經元與 EPG 之間的抑制**變弱** |

### 這個實驗要果蠅做什麼

其實什麼也不用做——果蠅只是在小球上自由走動，沒有獎賞也沒有懲罰。作者控制的是牠周圍的世界：亮條是亮是暗、有沒有風、亮條和風是否保持固定的相對位置、亮條移動的方向對不對。然後看 EPG 的活動峰能不能跟上果蠅的轉身。

### 難題：一張地圖要跟著環境改，又不能一直亂改

想像你在陌生城市裡用指南針加地標認路。地標越清楚、越常看到，你越信它。但如果有人半夜把某座雕像搬到街口另一邊，你會怎麼辦？立刻改信雕像，還是繼續信你走路的感覺？信得太死，環境真的變了你也跟不上；信得太活，地圖每天都在變，就不能拿來導航。作者把這叫做**穩定與彈性的取捨**。

### 第 1 套：亮條越亮，羅盤越準、亮點越窄（圖 2、圖 3）

15 隻果蠅在三種環境間輪流各待 200 秒：全黑、一條很暗的亮條、一條很亮的亮條。結果：

- 頭向編碼準確度三種環境依序升高（約 0.24、0.57、0.82，※ 從圖 2c 判讀）。
- 活動峰越來越窄（約 119°、113°、99°，※ 從圖 2f 判讀）。
- 活動峰的高度只在最亮時才明顯升高。

**同一條暗亮條，在不同果蠅身上準確度差很多**：一隻 0.80，另一隻 0.14（圖 3a、b）。準確度高的果蠅，活動峰也比較窄。

### 第 2 套：亮條和風打架時，聽誰的（圖 4）

13 隻果蠅先單獨用一種線索 10 分鐘、再單獨用另一種 5 分鐘（先亮條或先風，因果蠅而異），然後兩者同時給。之後每 5 分鐘把亮條或風突然轉 120°，看活動峰跟著誰走。平均下來兩者勢均力敵，但**每隻果蠅各有偏好**：單獨測試時哪一種線索讓牠比較準，衝突時活動峰就比較常跟那一種走。

### 第 3 套：熟悉的線索教新的線索（圖 5）

18 隻果蠅先後各單獨經歷兩種線索各 10 分鐘，然後兩者以**固定**的相對位置同時出現約 13 分鐘，最後再各單獨測 5 分鐘。兩種線索同時在時，羅盤最準、亮點最窄最高。更有趣的是：同時出現期間，活動峰保留的是**剛剛才熟悉的那個線索**（第二個）原本的偏移；結束後再單獨測，較早那個線索的偏移被「改寫」成與第二個一致。**一個比較熟悉的線索，教另一個不熟的線索該對到哪裡。**

### 第 4 套：把世界左右顛倒（圖 6、圖 7）

14 隻果蠅先在正常增益下走 200 秒，接著 800 秒反轉增益。有些果蠅最後學會了：活動峰重新跟上牠真正的轉身（不是跟著亮條走）；有些到最後都沒學會，活動峰一直跟著亮條，果蠅往右轉時羅盤卻記成往左轉。**能不能學會，可以事先從正常增益時活動峰的寬度預測：最寬的幾隻全都學得不錯。**

### 模型怎麼解釋這一切

作者建了一個電腦模型：一圈 EPG 互相連成能維持單一亮點的網路；環狀神經元以抑制性突觸接到每一顆 EPG；突觸按一條規則一直在改——環狀神經元與 EPG 同時活動時，兩者之間的抑制變弱（作者稱為「學習」），EPG 活動而那條輸入沒活動時，抑制慢慢回升（作者稱為「遺忘」）。久了，在「每對環狀神經元與 EPG 之間抑制有多強」的那張對照表上，會出現一條斜斜的、抑制特別弱的低谷（作者叫它凹痕，notch），等於把「線索在哪裡」對應「頭朝哪裡」的關係刻進突觸裡。線索越亮，送進來的抑制越多，亮點就越窄；同時凹痕也越深，所以很亮時亮點反而升高。線索越熟，凹痕越深，衝突時就越佔上風。

### 代價：只看到一端，突觸是推出來的

這套解釋很完整，但證據的分量不平均。活動峰的變化是量到的；「凹痕」與「突觸在改」是從模型推回來的。本篇沒有記錄任何一顆環狀神經元，也沒有用藥物或遺傳手段擋掉那條可塑性，看看這些現象會不會消失。

### 最容易被誤讀的一點：這不是本庫說的「記憶」

本庫多數來源的記憶，是果蠅學會「某個氣味配電擊」，事後用行為測驗看得到。本篇的「學習」是羅盤在幾分鐘內重新對準，**沒有任何好壞結果，也沒有在事後測驗記憶留下多久**。它和 [[s-ofstad-2011-visual-place-learning]] 的地點學習都發生在中央複合體，但一個是「記住涼快的地方在哪」，一個是「重新校正方向感」，**兩者是不是同一件事，本篇沒有測。**

---

## 專業文

### 本頁用語

| 詞 | 意思 |
|---|---|
| EPG 神經元 | 本篇稱「equivalence potential gradient (EPG) neurons」，即頭向細胞。樹突在橢球體（EB），軸突投射到原腦橋（protocerebral bridge, PB），在 PB 形成兩份線性化的頭向地圖（圖 1a） |
| ER 神經元 | 環狀神經元（ring neuron）。本篇只寫「encode the positions of visual HD cues or the direction of the wind」，**沒有寫是哪一型（R1、R2、R4 等）**——已 grep `R1`、`R2`、`R4`、`ring neuron`，正文、圖說、方法都沒有 |
| 活動峰寬度、高度 | 每個時間點把 PB 上的 ΔF/F 擬合成 von Mises 函數 f(x) ＝ α exp(κ cos(x − μ)) ＋ c；μ 為位置，寬度由 κ 換算（半高全寬），高度由 α、κ 換算。調整後 R² < 0.5 的時間點丟掉 |
| 頭向編碼準確度（HD encoding accuracy） | 1 − 偏移的圓周變異數（即偏移單位向量的向量強度）；只算果蠅有在動的時間點 |
| 行為定向一致性（consistency of behavioral orienting） | 果蠅頭向本身的向量強度（1 − 圓周變異數），衡量牠是否穩定朝某個方向走 |
| 活動峰偏好指數（bump preference index） | 每次線索移動後，比較活動峰保留了哪一個線索的偏移：−1 ＝ 跟視覺走，＋1 ＝ 跟風走。移動前取 2 分鐘窗、移動後 30 秒起取 2 分鐘窗 |
| 重新對應指數（remapping index） | 向量強度（活動峰對頭向的偏移）− 向量強度（活動峰對亮條位置的偏移）。＋1 ＝ 跟著真正的轉身，−1 ＝ 跟著亮條 |
| 線索衝突（cue conflict） | 雙線索期間的偏移 − 該線索初始單獨期間的偏移 |
| 赫布式可塑性 | 模型的學習規則：突觸後活動門控（postsynaptically gated）。相關聯的 LTD（需前後同時活動）＋非相關聯的 LTP（只需突觸後活動） |

### 一、概述

**主要問題。** 果蠅的頭向系統被認為是一個環形吸引子：EPG 之間的興奮與全域抑制讓網路維持單一活動峰，自身運動訊號推動它轉，外界線索經環狀神經元把它固定到正確位置。理論上，環狀神經元→EPG 的權重應該依赫布式規則調整，讓顯著、穩定、熟悉的線索自動獲得較大權重。本篇問：線索的顯著度（以亮度代表）與熟悉度，是否改變活動峰的形狀、線索之間的權重分配，以及重新對應的難易？

**重要性。** 若權重真的隨經驗連續調整，頭向系統就同時是「工作記憶」（記住現在面朝哪裡）與「學習系統」（記住線索之間的空間關係）。作者把這個雙重角色框成穩定與彈性的取捨：學得快的網路忘得也快。

**發表當時的領域現狀（依本篇引文）。** 2015 年起 Seelig & Jayaraman 在 EPG 上看到追蹤頭向的活動峰（本篇參考文獻 34），Kim et al. 2017 證明它是環形吸引子（參考文獻 36）；2019 年 Kim et al.（參考文獻 22）以光遺傳學人工製造視覺對應的反轉、Fisher et al.（參考文獻 23）在環狀神經元→EPG 發現依活動改變的可塑性；2022 年 Fisher et al.（參考文獻 24）報告多巴胺控制學習速率；Hulse et al. 2021 的中央複合體連結體（參考文獻 35）顯示 ER→EPG 在解剖上是全對全。**以上都是本篇的引文，本庫沒有收錄這些論文**，所以「ER→EPG 突觸可塑」在本庫只有本篇轉述這一手：？待查（Fisher 2019、Kim 2019 未收錄）。

### 二、方法

```mermaid
flowchart TD
    A["果蠅：羽化後 14–36 h 的未交配雌蠅<br/>R60D05-Gal4 > 20XUAS-jGCaMP7f（EPG）<br/>實驗前飢餓 0–27 h（依實驗套別不同）"] --> B["頭固定、腳踩氣浮球<br/>FicTrac 50 Hz 讀球的轉動"]
    B --> C["閉迴路虛擬環境<br/>LED 全景亮條：亮 15/15、暗 1/15、背景 0/15<br/>風：0.2 m/s，噴嘴內徑 2.8 mm、距觸角 10 mm"]
    C --> D["雙光子成像原腦橋 PB<br/>切成 25–40 個 ROI，涵蓋 675°"]
    D --> E["逐時間點擬合 von Mises<br/>得活動峰位置、寬度、高度<br/>調整後 R² < 0.5 者丟棄"]
    E --> F["偏移 → 頭向編碼準確度<br/>偏好指數、重新對應指數"]
    F --> G["線性混合效應模型＋Tukey＋Bonferroni<br/>配對 Wilcoxon、Pearson 相關"]
    H["環形吸引子模型<br/>32 EPG × 32 ER（每種線索）<br/>突觸後門控的赫布式規則"] --> I["圖 2、5、7 每條件模擬 100 次<br/>圖 3 每強度 5 次、圖 4 共 132 次<br/>模擬 1 s ＝ 實驗 24 s"]
    I --> F
```

**果蠅與成像。** 未交配雌蠅，羽化後 14–36 小時；基因型 w/+;+;R60D05-Gal4/20XUAS-IVS-jGCaMP7f。飢餓時間依套別不同，理由是「哪個時間在那幾個月裡行為最好」：第 1 套與第 5 套 5–24 h、第 2 套 0 h、第 3 套 0–3 h、第 4 套 18–27 h。⚠️ 單篇自身不一致：同一段先寫總範圍「0–24 h」，再列第 4 套為 18–27 h（方法節「Fly selection and housing」）。成像在 PB；作者把 PB 切成多達 40 個 ROI（先前研究用 16 個），理由是 EPG 的螢光會溢到相鄰小球，細切較能解析活動峰形狀（延伸資料圖 1）。

**送風裝置。** 自製旋轉接頭，讓噴嘴能繞果蠅 360° 而氣流不斷；方法節說它「概念上類似」Handler et al. 2019 的裝置（[[s-handler-2019-dopamine-receptor-timing]]）。噴嘴印成黑色以減少可見性；對照實驗中「噴嘴照轉但關掉氣流」時活動峰相對環境漂移，表示噴嘴本身不是視覺線索。風的移動受步進馬達限制，轉到新位置約需 0.4 秒；視覺線索則幾乎瞬間移動。

**五套實驗的協定**（方法節「Stimulus protocols」）：

| 套 | 圖 | n | 協定 |
|---|---|---:|---|
| 第 1 套 | 圖 2、3；延伸 2、8 | 15 | 閉迴路 20 分鐘，在亮條、暗條、全黑三者間以 200 秒區塊隨機切換 |
| 第 2 套 | 圖 4；延伸 3 | 13 | 單一線索 10 分鐘 → 另一線索 5 分鐘 → 兩者同時 45 分鐘，其間每 5 分鐘輪流把視覺或風轉 ±120°（方向隨機）；每隻 4 次風移、4 次視覺移 |
| 第 3 套 | 圖 5；延伸 4 | 18 | 線索 1 單獨 10 分鐘 → 線索 2 單獨 10 分鐘 → 兩者固定相對位置 800 秒 → 線索 1 單獨 5 分鐘 → 線索 2 單獨 5 分鐘；先視覺或先風隨機 |
| 第 4 套 | 圖 6、7；延伸 6 | 14（圖 7c、d 為 12） | 亮條閉迴路 15–20 分鐘穩定期 → 正常增益 200 秒 → 反轉增益 800 秒 → 正常增益 200 秒 → 全黑 200 秒 |
| 第 5 套 | 延伸 5、7 | 28；7（開迴路） | 新環境中亮條閉迴路 15–20 分鐘（看熟悉化過程）；另 7 隻做開迴路旋轉亮條，30–200°/s，每速 2 個 60 秒區塊 |

**統計。** 線性混合效應模型＋Tukey 事後比較＋Bonferroni 校正；配對雙尾 Wilcoxon；Pearson 相關。方法自陳：Tukey 與 Pearson 假設常態但未檢驗；樣本數未事先計算（「與先前文獻相近」）；**沒有排除任何果蠅**；實驗者未盲化（作者說只有第 1 套的區塊順序是隨機分派的處理，而刺激對實驗者可見，無法盲化）。

**模型參數**（方法節「Network model」）：N ＝ M ＝ 32；時間常數 τ ＝ 50 ms；局部興奮 α ＝ −8.93、D ＝ 5.19；全域抑制 β ＝ 0.11；角速度縮放 v<sub>rel</sub> ＝ 3.64；學習速率 η ＝ 0.34（再乘上果蠅轉速的絕對值）；w<sub>max</sub> ＝ 1/17、g<sub>0</sub> ＝ 1；ER 基線雜訊因子 b<sub>ER</sub> ＝ 0.45；運動雜訊 σ<sub>u</sub> ＝ 8 rad/s、角速度雜訊 σ<sub>AV</sub> ＝ 1 rad/s；時間步 2.5 ms。學習規則為 dW/dt ＝ η|v| f<sub>n</sub>(w<sub>max</sub> − W) − η|v| f<sub>n</sub> w<sub>max</sub> g<sub>m</sub>/g<sub>0</sub>，前項為非相關聯 LTP、後項為相關聯 LTD。作者說 w<sub>max</sub> 與 g<sub>0</sub> 與先前研究不同，是為了平衡穩定與彈性而改的：權重太大，模型忽略角速度輸入；太小，永遠建立不起穩定對應。**模擬時間換算成實驗時間時假設 1 秒模擬 ＝ 24 秒實驗。**

### 三、結果

#### 3.1 線索亮度改變準確度與活動峰形狀（第 1 套）

![Figure 2：線索亮度對頭向編碼準確度與活動峰形狀的影響](../../assets/basnak2025-fig2.jpg)

<small>圖片出處：Basnak MA, Kutschireiter A, Okubo TS et al. *Nature Neuroscience* 28:1729–1740 (2025)，Fig. 2。© The Author(s) 2025，CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12321575/)。</small>

> **原圖說（Fig. 2）：** Increasing cue intensity changes the bump profile. This figure shows data for 15 flies. a, EPG ΔF/F in the PB is used to infer the position of the EPG bump in the EB (green). When a visual cue is present, the bump tracks HD (blue). The offset between HD and bump is fairly constant when a bright visual HD cue is available. b, Offset distributions for the fly in a. Black lines are vector averages, with line length denoting HD encoding accuracy. Polar histograms are shown on the same scale. c, HD encoding accuracy in each condition. In c,d,f,g, single flies are shown in gray, mean values are shown in black and P values are shown (linear mixed-effects models with Tukey comparisons and Bonferroni corrections). d, Consistency of behavioral orienting in each condition. e, ΔF/F and fit (Extended Data Fig. 1) at two time points for the same fly. f, Bump width in each condition. g, Bump amplitude in each condition. h, Model of the effect of increasing cue intensity on HD encoding accuracy, EPG bump width, EPG bump amplitude and the range of ER → EPG weights (max–min). Mean of 100 simulation runs ± s.e.m. i, Model of the spatial profile of ER and EPG population activity at one HD for each condition. Bottom, ER → EPG weights at the end of each block. The maximum weight represents maximum inhibition. The bright cue produces a deeper notch in the weight matrix.

**圖說中譯：** 提高線索強度會改變活動峰的形狀。本圖為 15 隻果蠅的資料。(a) 以 PB 的 EPG ΔF/F 推得 EB 中 EPG 活動峰的位置（綠）。有視覺線索時，活動峰追蹤頭向（藍）。有明亮的視覺頭向線索時，頭向與活動峰的偏移相當固定。(b) a 那隻果蠅的偏移分布。黑線為向量平均，線長代表頭向編碼準確度；極座標直方圖同一尺度。(c) 各條件的頭向編碼準確度。c、d、f、g 中灰線為單隻果蠅、黑線為平均，並標出 P 值（線性混合效應模型，Tukey 比較與 Bonferroni 校正）。(d) 各條件的行為定向一致性。(e) 同一隻果蠅兩個時間點的 ΔF/F 與擬合（延伸資料圖 1）。(f) 各條件的活動峰寬度。(g) 各條件的活動峰高度。(h) 模型：提高線索強度對頭向編碼準確度、EPG 活動峰寬度、高度與 ER→EPG 權重範圍（最大−最小）的影響；100 次模擬的平均 ± 標準誤。(i) 模型：各條件下某一頭向時 ER 與 EPG 族群活動的空間分布；下方為各區塊結束時的 ER→EPG 權重。最大權重代表最強抑制。亮條造成權重矩陣中更深的凹痕。

**解讀：**

- **圖上印的平均值與 P 值，正文一個都沒有寫出來。** 準確度約 0.24 → 0.57 → 0.82（全黑→暗→亮，※ 從圖 2c 判讀），兩兩比較 P ＝ 2 × 10⁻⁸（全黑對暗）、3.87 × 10⁻⁵（暗對亮）。寬度約 119° → 113° → 99°（※ 從圖 2f 判讀），P ＝ 3.52 × 10⁻²、1.73 × 10⁻¹¹。**寬度的變化主要發生在暗→亮那一步**（約 14°），全黑→暗只差約 6°，而準確度的變化主要在全黑→暗那一步（約 0.33）——※ 推論：所以「寬度與準確度同步變化」在三個條件的平均值上並不是等比例的。
- **高度那一格要看清楚分層。** 圖 2g 只有全黑對亮 P ＝ 0.005 顯著，相鄰兩對都不顯著（0.23、0.30）。正文寫「只在最高強度時才明顯」是對的。行為定向一致性（圖 2d）則相反：全黑對暗顯著（3.64 × 10⁻³），暗對亮不顯著（0.203）。
- **圖上「P ＝ 0」出現兩次**：圖 2c 與 2f 的全黑對亮比較都印成「0」（圖 2d 同一位置印的是 1.24 × 10⁻⁶）。這是軟體把極小值四捨五入成 0，不是真的零，引用時應寫 P < 10⁻¹¹ 之類的上限（※ 推論：本頁無法得知實際值）。
- **模型與資料的絕對值對不上。** 模型在線索強度 0 時的準確度約 0.58（圖 2h），資料的全黑約 0.24（圖 2c）；模型的寬度範圍約 122°→99°，高度約 0.7–0.9（任意單位）。※ 推論：兩者的準確度算法不同——模型在因果的 8 秒窗口裡算，資料在整個 200 秒區塊裡算（方法節）——所以模型只該拿來比較趨勢，不能比較數值。論文沒有並列這兩組數字。
- **模型的高度曲線是非單調的**（先降後升，最低點約在強度 0.7），作者用「抑制驅動壓低高度」與「LTD 凹痕加深而去抑制」兩股力量解釋。這是模型的預測，資料只有三個強度點，無法驗證是否真有先降的那一段。

![Figure 3：同一條暗亮條在不同個體身上的效果](../../assets/basnak2025-fig3.jpg)

<small>圖片出處：Basnak MA, Kutschireiter A, Okubo TS et al. *Nature Neuroscience* 28:1729–1740 (2025)，Fig. 3。© The Author(s) 2025，CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12321575/)。</small>

> **原圖說（Fig. 3）：** The influence of a cue varies across individuals. This figure shows data for the 15 flies from Fig. 2. a, An example fly navigating in the virtual environment with the dim visual cue (HD encoding accuracy = 0.80). The polar histogram shows offset distribution. b, Another fly in the same environment (HD encoding accuracy = 0.14). c, Individual variations in HD encoding accuracy correlate with bump width (P = 0.01, Pearson correlation). Data are from the first block where the dim visual cue was presented (200 s in duration). The dim cue produced the most individual variation (Extended Data Fig. 2). d, Model showing that, with the dim cue, small variations in ER amplitude produce strongly correlated changes in bump width and HD encoding accuracy. e, Individual variations in HD encoding accuracy do not correlate with bump amplitude (P = 0.18, Pearson correlation). All data are from the environment with the dim cue. f, Model showing that, with a dim cue, small variations in ER amplitude produce weakly correlated changes in bump amplitude and HD encoding accuracy.

**圖說中譯：** 線索的影響力因個體而異。本圖為圖 2 那 15 隻果蠅的資料。(a) 一隻在暗亮條虛擬環境中的果蠅（頭向編碼準確度 ＝ 0.80）；極座標直方圖為偏移分布。(b) 同一環境中的另一隻（準確度 ＝ 0.14）。(c) 個體間的準確度差異與活動峰寬度相關（P ＝ 0.01，Pearson 相關）。資料取自第一次出現暗亮條的區塊（200 秒）。暗亮條造成的個體差異最大（延伸資料圖 2）。(d) 模型：暗亮條下，ER 振幅的小幅變異造成寬度與準確度強相關的變化。(e) 個體間的準確度差異與活動峰高度不相關（P ＝ 0.18）。全部資料來自暗亮條環境。(f) 模型：暗亮條下，ER 振幅的小幅變異造成高度與準確度弱相關的變化。

**解讀：**

- **這張圖該看的是 c 的樣本選擇。** 15 隻各取「第一次暗亮條區塊」的一個點，因為方法節說暗亮條是個體差異最大的條件。※ 推論：這是事後選出最能顯示差異的條件，P ＝ 0.01 是在挑選過的條件上算的。延伸資料圖 2a 把三個條件合併後 p < 0.001，**但那個相關主要反映條件之間的平均差異**（全黑寬而不準、亮條窄而準，見圖 2），不能用來證明「同一條件下個體間」也有相關。
- **模型的個體差異幅度比資料小得多。** 圖 3d 的模型寬度只在約 112°–120° 之間變、準確度在約 0.6–0.9；資料的寬度約 94°–129°、準確度約 0.05–0.88（※ 從圖 3c、d 判讀；0.14 是範例果蠅 2，不是最低值）。模型能重現方向，重現不了範圍。
- **「個體差異來自 ER 振幅」是模型的選擇，不是量測。** 作者在結果節寫的是「可能源自個體處理視覺線索的差異」；本篇沒有量任何一隻果蠅的 ER 活動，也沒有量牠的視覺敏感度。

#### 3.2 衝突時，資訊量高的線索佔上風（第 2 套）

![Figure 4：視覺與風衝突時的權重分配](../../assets/basnak2025-fig4.jpg)

<small>圖片出處：Basnak MA, Kutschireiter A, Okubo TS et al. *Nature Neuroscience* 28:1729–1740 (2025)，Fig. 4。© The Author(s) 2025，CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12321575/)。</small>

> **原圖說（Fig. 4）：** More informative cues are accorded more weight. This figure shows data for 13 flies. a, A bright visual cue and wind cue were tested individually and then combined. One cue was shifted 120° in an alternating sequence every 5 min. In some experiments, the visual cue came first (as shown here) while, in others, the wind came first. b, In the initial single-cue epochs, mean HD encoding accuracy is similar for the two cues (P = 0.76, paired two-sided Wilcoxon test). Thick horizontal lines are mean values. Gray lines are individual flies. c, In the initial single-cue epochs, the difference in HD encoding accuracy for the two cues is correlated with the bump width difference (R2 = −0.68, P = 0.01, Pearson correlation) and the bump amplitude difference (R2 = 0.58, P = 0.04, Pearson correlation). d, Example responses to +120° shifts of the visual cue. In example 1, the bump shifts upward to follow the upward (positive) shift of the cue, whereas, in example 2, it does not. In both cases, the wind does not shift. Extended Data Figure 3a shows these examples in more detail. e, The bump preference index is significantly correlated with relative HD encoding accuracy in the two single-cue environments (P = 0.03, Pearson correlation). Each gray line at a single encoding accuracy connects the data for one fly (four wind shifts in orange and four visual shifts in blue). An index of −1 means that the bump follows the visual cue, whereas +1 means that the bump follows the wind. This index is close to −1 for example 1 and close to +1 for example 2 (blue numerals). f,g, Same as c (f) and e (g) but for model networks with two populations of ER neurons. In different simulation runs, we varied the amplitude of sensory activity of one ER population while holding the amplitude constant in the other population.

**圖說中譯：** 資訊量較高的線索被賦予較大權重。本圖為 13 隻果蠅的資料。(a) 亮的視覺線索與風先分別測試再合併。之後每 5 分鐘輪流把其中一個線索移動 120°。有些實驗先給視覺（如圖），有些先給風。(b) 最初的單一線索期間，兩種線索的平均準確度相近（P ＝ 0.76，配對雙尾 Wilcoxon）。粗橫線為平均，灰線為個體。(c) 最初的單一線索期間，兩線索的準確度差與活動峰寬度差相關（R² ＝ −0.68，P ＝ 0.01），與高度差相關（R² ＝ 0.58，P ＝ 0.04）（Pearson 相關）。(d) 視覺線索 +120° 移動的例子。例 1 活動峰跟著線索上移；例 2 沒有。兩例中風都沒有動。延伸資料圖 3a 有細節。(e) 活動峰偏好指數與兩個單一線索環境中的相對準確度顯著相關（P ＝ 0.03）。同一準確度上的每條灰線連起一隻果蠅的資料（橘色 4 次風移、藍色 4 次視覺移）。−1 代表跟視覺，＋1 代表跟風。例 1 接近 −1、例 2 接近 ＋1（藍色數字）。(f、g) 同 c、e，但為具兩群 ER 神經元的模型網路；不同模擬中改變其中一群的感覺活動振幅，另一群固定。

**解讀：**

- ⚠️ **單篇自身不一致：圖 4c 圖說寫「R² ＝ −0.68」。** 決定係數 R² 是相關係數的平方，不可能是負數。最可能的情形是作者報的是 Pearson 相關係數 r（−0.68 與 0.58），標籤寫錯（※ 推論）。若真的是 r，則 r² 只有約 0.46 與 0.34，**寬度差與高度差各只解釋了準確度差的不到一半**。
- **橫軸換了尺度要注意。** 圖 4c 的縱軸是準確度的**差**（風 − 視覺），圖 4e 的橫軸是準確度的**比**（風／視覺）。同一個量在同一張圖裡用了兩種表示，論文沒有說明為何。
- **圖 4e 的個體內變異常比個體間差異還大。** 延伸資料圖 3c 把 13 隻依平均偏好排序：偏向視覺那端的前 4 隻（1–4 號）8 次移動多數在 −0.6 以下，其餘多數果蠅的 8 次移動（4 次風、4 次視覺）在偏好指數上從接近 −1 跨到接近 ＋1；各隻平均值由約 −0.85 連續分布到約 0.6（※ 從圖判讀）。**所以「每隻果蠅各有偏好」是平均趨勢，單次衝突時活動峰跟誰走仍高度不確定。**
- **兩種線索「平均一樣強」是刻意調出來的。** 方法節說亮度與風速是依先導實驗選的，使兩者平均準確度相近（圖 4b，P ＝ 0.76）。這是好設計，但也表示「平均而言視覺與風權重相當」（延伸資料圖 3）是實驗參數的結果，不是果蠅的普遍性質。
- **行為與羅盤分家。** 延伸資料圖 3e：行為偏好指數每隻果蠅都接近 0——即使羅盤強烈偏向視覺的果蠅，風一移動也會轉身迎風。作者解釋為繞過頭向系統的定向路徑；這一點與 [[t-mbon-to-action]] 的「學到了」與「怎麼走過去」可以分開的主題同型（※ 推論：兩者講的是不同迴路）。

#### 3.3 熟悉的線索引導較不熟悉線索的重新對應（第 3 套）

![Figure 5：兩種線索合併後的活動峰變化與學習](../../assets/basnak2025-fig5.jpg)

<small>圖片出處：Basnak MA, Kutschireiter A, Okubo TS et al. *Nature Neuroscience* 28:1729–1740 (2025)，Fig. 5。© The Author(s) 2025，CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12321575/)。</small>

> **原圖說（Fig. 5）：** Cue combinations change the bump profile and drive learning. This figure shows data for 18 flies. a, Experimental protocol. Each cue was tested alone, then the two cues were combined and, finally, each cue was retested alone. The first cue was either the bright visual cue or wind. During the initial single-cue blocks, the two cues produce similar HD encoding accuracy and similar bump profiles, on average (Extended Data Fig. 4). b, HD encoding accuracy, bump width and bump amplitude for all three blocks; P values are for linear mixed-effects models with Tukey comparisons and Bonferroni corrections. c, Offset distributions for three example flies (Extended Data Fig. 4). d, Absolute difference between the offset with both cues and the initial offset. This difference is significantly smaller for cue 2, which is the more familiar cue (P value from paired two-sided Wilcoxon test). In most flies, cue 2 captures the bump during the epoch with both cues. e, Offset change (final − initial) versus offset conflict during the cue combination period (both − initial). There are two data points per fly, one for cue 1 (the less familiar cue) and the other for cue 2 (the more familiar cue). The line shown in the plot is a fit to all these points, based on the model that describes the offset change as a linear function of conflict with von Mises noise (Methods). f, Model showing the temporal evolution of max–min ER → EPG weight (that is, the range of weight values in the matrix), HD encoding accuracy, bump width and bump amplitude. g, Model showing ER → EPG weights at three time points (i, ii and iii). h, The same parameters tracked over time in the experimental data (mean ± s.e.m. across flies). Here, all parameters were measured in a rolling 60-s time window (Extended Data Fig. 5).

**圖說中譯：** 線索合併改變活動峰形狀並驅動學習。本圖為 18 隻果蠅的資料。(a) 實驗協定：每個線索先單獨測，然後合併，最後各自再單獨測。第一個線索是亮條或風。最初的單一線索區塊中，兩種線索的平均準確度與活動峰形狀相近（延伸資料圖 4）。(b) 三個階段的準確度、寬度與高度；P 值為線性混合效應模型（Tukey 比較、Bonferroni 校正）。(c) 三隻範例果蠅的偏移分布。(d) 雙線索期間的偏移與初始偏移之差的絕對值；線索 2（較熟悉者）顯著較小（配對雙尾 Wilcoxon）。多數果蠅在雙線索期間由線索 2 掌握活動峰。(e) 偏移改變（最終 − 初始）對雙線索期間的偏移衝突（雙線索 − 初始）。每隻兩點，線索 1（較不熟悉）與線索 2（較熟悉）各一。直線為對全部點的擬合，模型把偏移改變描述成衝突的線性函數加上 von Mises 雜訊（方法）。(f) 模型：ER→EPG 權重範圍、準確度、寬度與高度隨時間的變化。(g) 模型在三個時間點（i、ii、iii）的 ER→EPG 權重。(h) 實驗資料中相同參數的時間變化（果蠅間平均 ± 標準誤），以 60 秒滾動窗口量測（延伸資料圖 5）。

**解讀：**

- **雙線索最準，但撤掉之後並沒有完全退回。** 準確度：初始約 0.61 → 雙線索約 0.76 → 最終約 0.72（※ 從圖 5b 判讀），初始對雙線索 P ＝ 0.00126，雙線索對最終 P ＝ 0.987。高度則初始約 1.13 → 雙線索約 1.71 → 最終約 1.28，兩步都顯著（2.08 × 10⁻⁸、2.80 × 10⁻⁵）。**準確度保住了、高度掉回去了。** 作者用模型的「線索 1 已被學熟」解釋前者（作者稱「priming」）；後者對應模型中雙線索時兩道凹痕對齊造成的額外去抑制，單一線索時自然消失。
- **「線索 2 較熟悉」的意思要讀準。** 作者的「熟悉」是**最近才經歷**（剛剛的 10 分鐘），不是累積時間較長——兩個線索都各給了 10 分鐘。所以本篇的「熟悉度」在操作上等於「新近度」，模型裡對應的是線索 1 的凹痕在線索 2 期間因 LTP 而被「遺忘」了一部分。
- **圖 5e 的擬合把兩種點混在一起。** 線索 1（黑點）大多落在對角線上——衝突多大，偏移就改多少，等於完全重新對應；線索 2（灰點）集中在原點附近。一條線擬合全部 36 點，斜率自然接近 1，但這主要由黑點決定。※ 推論：分組擬合會更直接回答「熟悉線索是否也有被改一點」，論文沒做。
- **圖 5h 與模型 5f 在時間上大致對得上，但線索 2 那段不像。** 模型裡線索 2 一出現準確度短暫下降後回升到約 0.9；資料中線索 2 單獨那 10 分鐘的準確度大多停在約 0.6–0.7，沒有明顯回升（※ 從圖判讀）。模型的時間軸是用 1:24 的換算比貼上去的；方法節只寫「假設」實驗 24 秒對應模擬 1 秒，沒有說明這個比值怎麼選定。

#### 3.4 寬活動峰預測較容易重新對應（第 4 套）

![Figure 6：學習反轉視覺線索的對應](../../assets/basnak2025-fig6.jpg)

<small>圖片出處：Basnak MA, Kutschireiter A, Okubo TS et al. *Nature Neuroscience* 28:1729–1740 (2025)，Fig. 6。© The Author(s) 2025，CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12321575/)。</small>

> **原圖說（Fig. 6）：** Learning to invert the mapping of a visual cue. a, Schematic of the protocol. b, Data from an example experiment, shown for the last 300 s of the inverted gain block. The EPG bump begins to track the fly's HD (arrowhead). c, Data from another example experiment. In this case, the HD system simply follows the visual cue for the entire inverted gain block and, thus, it does not accurately track HD.

**圖說中譯：** 學習反轉視覺線索的對應。(a) 協定示意。(b) 一個範例實驗，顯示反轉增益區塊的最後 300 秒；EPG 活動峰開始追蹤果蠅的頭向（箭頭）。(c) 另一個範例。此例中頭向系統在整個反轉增益區塊裡只跟著視覺線索走，因此沒有正確追蹤頭向。

**解讀：**

- **這張圖該看的是 b 的「開始追蹤」之前那一段。** 箭頭約在反轉後 608 秒；在箭頭之前約 565–608 秒（持平延續到箭頭後約 615 秒），活動峰（綠線）近乎水平，同一列的頭向（橘線）也近乎水平——**果蠅那段時間幾乎沒有轉身**（※ 從圖 6b 第三列判讀；500–560 秒之間兩者都大幅擺動）。※ 推論：模型的學習速率乘上了轉速 |v|，不轉身就不學；若真是如此，「何時開始追蹤」可能部分取決於果蠅何時恢復轉身，而不只是學了多久。論文沒有就這一點討論。
- **協定圖的時間分段要記住**：反轉 800 秒裡，「初始段」取前 200 秒、「最終段」取最後 200 秒，中間 400 秒不進入統計（圖 6a）。

![Figure 7：正常增益下的活動峰寬度預測反轉增益下的重新對應](../../assets/basnak2025-fig7.jpg)

<small>圖片出處：Basnak MA, Kutschireiter A, Okubo TS et al. *Nature Neuroscience* 28:1729–1740 (2025)，Fig. 7。© The Author(s) 2025，CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12321575/)。</small>

> **原圖說（Fig. 7）：** Bump width in normal gain predicts cue remapping in inverted gain. Panels b,e,f show data from 14 flies, while c,d show data from 12 flies because two flies did not receive a 'darkness' trial. a, Offset distributions for the two example flies from Fig. 6. The remapping index is positive for fly 1 because the offset with respect to HD is more stable. The remapping index is negative for fly 2 because the offset with respect to the visual cue is more stable. b, Remapping index in the initial and final part of the inverted gain block. Across all flies, the remapping index is larger in the final part (P value from two-sided Wilcoxon test). Black and gray lines denote individuals with final remapping indices above or below the mean (horizontal bar); this is preserved in c–f. c,d, HD encoding accuracy (c) and consistency of behavioral orientation (d) in darkness versus inverted gain (P values from linear mixed-effects models with Tukey comparisons and Bonferroni corrections). e,f, Final remapping index is predicted by bump width (e; P = 0.02, Pearson's correlation) but not bump amplitude (f; P = 0.79, Pearson's correlation) during the preceding normal gain block (n = 14 flies) (Extended Data Fig. 6). g, Model showing the effect of varying the amplitude of visual responses in ER neurons. Lower ER amplitude produces a faster recovery of HD encoding accuracy after the onset of inverted gain. Note that lower ER amplitude produces lower overall HD encoding accuracy; to facilitate a comparison between conditions, we show the normalized HD encoding accuracy (normalized to 1 at end of normal gain epoch) beginning halfway through the normal gain epoch (arrow). Results are shown as the mean ± s.e.m. across 100 simulation runs. Panel h shows weight matrices for the indicated time points (i, ii and iii). h, Model showing ER → EPG weights at the end of the normal gain block (i), soon after the onset of inverted gain (ii) and when remapping is nearly complete (iii). Results are shown for two ER amplitudes (1.327 and 2.123). At the intermediate time point (ii), remapping has progressed further with the lower ER amplitude.

**圖說中譯：** 正常增益下的活動峰寬度預測反轉增益下的線索重新對應。b、e、f 為 14 隻果蠅，c、d 為 12 隻（兩隻沒有做全黑試驗）。(a) 圖 6 兩隻範例的偏移分布。果蠅 1 對頭向的偏移較穩定，故重新對應指數為正；果蠅 2 對視覺線索的偏移較穩定，故為負。(b) 反轉增益區塊初始段與最終段的重新對應指數；整體而言最終段較大（雙尾 Wilcoxon）。黑線與灰線分別為最終指數高於或低於平均（橫棒）的個體；c–f 沿用此分色。(c、d) 全黑與反轉增益下的準確度（c）與行為定向一致性（d）（線性混合效應模型，Tukey、Bonferroni）。(e、f) 最終重新對應指數可由先前正常增益區塊的活動峰寬度預測（e；P ＝ 0.02），但不能由高度預測（f；P ＝ 0.79）（n ＝ 14）（延伸資料圖 6）。(g) 模型：改變 ER 神經元視覺反應的振幅。ER 振幅較低時，反轉增益開始後準確度恢復較快。較低的 ER 振幅整體準確度也較低；為便於比較，顯示從正常增益區塊一半處開始、以正常增益結束時為 1 標準化的準確度（箭頭）。100 次模擬的平均 ± 標準誤。h 為所示時間點（i、ii、iii）的權重矩陣。(h) 模型：正常增益結束時（i）、反轉後不久（ii）與重新對應接近完成時（iii）的 ER→EPG 權重，兩種 ER 振幅（1.327 與 2.123）。在中間時間點（ii），較低 ER 振幅的重新對應進展較多。

**解讀：**

- **「寬者學得好」只在一個方向成立。** 圖 7e 的 14 點中，正常增益時最寬的三隻（約 118°、118°、130°）都是黑點（最終指數高於平均）；**但最窄的兩隻（約 90°、94°）也是黑點**（指數約 0.38、0.20，※ 從圖判讀）。灰點（學得差的 6 隻）全落在約 97°–111° 的中段。作者的措辭「寬度最寬的個體全都有相對高的重新對應指數」是準確的；但讀成「窄的學不會」就錯了。P ＝ 0.02 的線性相關在 14 點上由少數極端點決定。
- **學會的程度不大。** 重新對應指數的平均由約 −0.12 升到約 0.2（※ 從圖 7b 判讀，P ＝ 0.004），最高的一隻約 0.77；而 −1 到 ＋1 是全範圍。準確度由全黑約 0.19、初始段約 0.36 升到最終段約 0.51（※ 從圖 7c 判讀；P ＝ 0.00709、0.0356，全黑對最終 8.25 × 10⁻⁸），仍低於正常增益時亮條的約 0.8。**800 秒裡多數果蠅只是部分重新對應。**
- **模型預測了資料沒有的一項，作者自己承認。** 模型中較低的 ER 振幅同時造成較寬的峰與較矮的峰，但資料中高度與學習無關（圖 7f，P ＝ 0.79）。作者寫這「可能反映樣本數有限，或模型與資料的真實差異」。
- **模型時間軸與實驗協定不完全對齊**：模擬反轉增益 32 秒，乘 24 等於 768 秒，實驗是 800 秒；正常增益模擬 8 秒 ＝ 192 秒，實驗 200 秒（方法節）。差距小，不影響定性比較。

#### 3.5 新環境中的熟悉化、轉速的影響與活動峰的持續性（第 5 套與延伸資料）

- **熟悉化（延伸資料圖 5，28 隻）。** 首次進入亮條環境的 20 分鐘內，準確度上升、定向一致性上升、寬度下降（三者 p < 0.001），高度先升後降（p ＝ 0.03）。同期旋轉速度由約 43°/s 降到約 30°/s（※ 從圖判讀）。※ 推論：轉速本身就影響寬度與準確度（延伸資料圖 7：轉得越快，準確度越低、寬度越大，p < 0.001），所以熟悉化曲線的一部分可能來自果蠅變得較少轉身，而不只是學習；論文沒有把轉速當共變數放進熟悉化的分析。
- **開迴路旋轉亮條（延伸資料圖 7e–g，7 隻）。** 亮條轉得越快，活動峰追蹤亮條的準確度越低（p < 0.001）、寬度越大（p ＝ 0.007）、**高度越低**（p < 0.001）。注意閉迴路時果蠅自己轉得快，高度是**升高**（延伸資料圖 7d）；開迴路時亮條轉得快，高度**降低**。論文並列了兩者但沒有討論方向相反的原因。
- **活動峰不保留「確定度」（延伸資料圖 8）。** 作者論證的關鍵是**高度**（延伸資料圖 8b）：最佳推論要求提供資訊的線索消失後，活動峰高度仍持續偏高一段時間；資料中亮條撤掉後高度隨即下降（約由 1.6 降到 1.4 ΔF/F，※ 從圖判讀；曲線起伏大、誤差帶前後有重疊，所以這是定性的證據）。寬度（8a）也同步：亮條出現時立刻變窄、消失時立刻變寬（圖說原文「abruptly」）。作者據此主張網路沒有以持續活動儲存估計的確定度，因此不是最佳貝氏推論。

### 四、討論

1. **「線索的資訊量決定活動峰形狀」——強。** 三套實驗（亮度、個體差異、熟悉化）都看到窄峰配高準確度（延伸資料圖 2a 的合併相關 p < 0.001 主要來自條件間差異；同一條件下個體間的證據是圖 3c 的 P ＝ 0.01）。但這是相關，沒有直接操弄寬度。
2. **「資訊量高的線索在衝突時佔較大權重」——中。** 個體間相關 P ＝ 0.03（13 隻），而每隻內部 8 次移動的變異很大（3.2 節）。
3. **「熟悉線索引導較不熟悉線索重新對應」——中到強。** 圖 5d（P ＝ 0.01，18 隻）與 5e 的對角線分布一致；但「熟悉」在操作上等於「最近經歷」（3.3 節）。
4. **「較不顯著的線索較容易重新對應」——弱到中。** 只有一個相關（P ＝ 0.02，14 隻），而且只在寬峰那端成立（3.4 節）。
5. **「這一切由 ER→EPG 的赫布式可塑性解釋」——模型層級，未經直接檢驗。** 模型的定性預測多數對上，一項（高度與學習）對不上，絕對值普遍對不上（3.1 節）。本篇沒有擋掉可塑性、沒有記錄 ER、沒有量突觸。作者把「活動峰形狀」當成權重的代理，並明說「我們無法直接觀察這些突觸權重」。
6. **「多巴胺控制學習速率」——引文，本篇未測。** 討論節引 Fisher et al. 2022（參考文獻 24），說多巴胺隨探索性運動增加、提供提高彈性的機制。本篇的模型以轉速 |v| 調學習速率，但沒有任何多巴胺的實驗。本庫沒有收錄那一篇：？待查。

### 五、問題與限制

1. **環狀神經元沒有被記錄，也沒有被分型。** 所有關於 ER 的敘述來自模型與引文。作者沒有寫視覺線索與風各由哪一型環狀神經元攜帶（已 grep，見本頁用語）。
2. **可塑性沒有被因果性地檢驗。** 沒有阻斷學習的操作（遺傳、藥物或光遺傳），只有模型對現象的解釋。
3. **樣本小、相關多。** 每套 13–18 隻，個體間相關的 P 值多在 0.01–0.04；本篇報了十餘個 Pearson 相關，未對跨圖的多重比較做校正（各圖內的多組比較有 Bonferroni）。
4. **飢餓時間隨套別不同**（0 到 27 小時），理由是那幾個月的行為表現；跨套比較（例如第 1 套與第 4 套的準確度）要小心這個差異。
5. **只用 1 日齡未交配雌蠅**，Reporting Summary 的「Reporting on sex」說這是領域慣例（體型大、綁定時行為較好）。
6. **⚠️ 單篇自身不一致（本庫稽核），共 2 項：** (a) 圖 4c 的「R² ＝ −0.68」——決定係數不可能為負；最可能是相關係數 r 被標成 R²。若是 r，解釋的變異約 46% 與 34%。(b) 方法節的飢餓時間先寫總範圍「0–24 h」，再列第 4 套 18–27 h。
7. **本庫稽核：反轉學習之後的「再反轉」只在延伸資料圖說裡出現。** 第 4 套在反轉增益 800 秒之後，又給了 200 秒正常增益。延伸資料圖 6c 說一隻已學會反轉的果蠅在這段正常增益中活動峰「準確追蹤頭向」，延伸資料圖 6d 說整體準確度在第一段與最後一段正常增益之間沒有差別（p ＝ 0.67，14 隻）。※ 推論：如果學會反轉的果蠅真的把亮條的對應翻了過來，切回正常增益時應該再付一次代價、準確度先掉。**群體平均看不到這個代價，但個體看得到**：延伸資料圖 6d 至少有兩隻由約 0.9 掉到約 0.3–0.5（※ 從圖判讀），而圖上沒有標出這幾隻是不是學會反轉的那幾隻；6c 那隻範例在最後一段正常增益的前約 20 秒偏移也有擾動。所以「再反轉有沒有代價、代價落在誰身上」是可以用本篇資料回答、但本篇沒有回答的問題。論文對最後這 200 秒只放在延伸資料圖說裡，正文與討論都沒有提。
8. **本庫稽核：模型與資料的絕對值不能並列。** 模型的無線索準確度約 0.58，資料約 0.24；兩者的準確度窗口不同（8 秒因果窗口 vs 200 秒區塊）。論文的圖把兩者並排在同一張圖裡，讀者容易拿數值直接比。

### 六、未來

**論文自陳的方向。** 討論節提出兩個開放問題：一是昆蟲是否有表示「導航確定度」的神經機制（引螞蟻歸巢時依旅程長短調整搜尋半徑與順風偏移），本篇的資料顯示頭向系統的活動峰沒有儲存確定度；二是個體差異是來自過去經驗，還是物種層級的策略（一些個體穩定、一些個體彈性）。

**本庫關注的後續。** 本篇最直接的接口是 [[s-ofstad-2011-visual-place-learning]]：那一篇證明橢球體的 R1 環狀神經元是視覺位置學習所必需，本篇證明環狀神經元輸入的 EPG 活動會隨視覺經驗在幾分鐘內重新對應。**兩者能不能接起來，取決於本篇的「視覺 ER 神經元」是不是 R1**——本篇沒有寫：？待查。第二個接口是學習規則的對照：本庫 [[c-kc-mbon-plasticity]] 的蕈狀體規則是「多巴胺門控的突觸變弱」（第三因子決定改不改），本篇的頭向規則是「兩端同時活動就變弱」（沒有第三因子，多巴胺只調速率）。※ 推論：兩者都以 LTD 為「學習」，但門控方式不同；本庫沒有任何一篇在同一隻果蠅身上比較兩者。第三個接口是送風裝置：本篇的閉迴路送風改自 [[s-handler-2019-dopamine-receptor-timing]] 的閉迴路送氣管（見 [[e-trackball-assay]]）。

**尚未被回答的。** (a) 重新對應的痕跡能保留多久——本篇的測驗全在數十分鐘內，沒有隔天的測試。(b) 可塑性真的在 ER→EPG 嗎？需要在學習中記錄環狀神經元，或在 ER 中阻斷可塑性。(c) 視覺位置學習（Ofstad 2011，有溫度獎懲、10 次訓練）與本篇的羅盤重新對應（無獎懲、分鐘級）是不是同一套機制的不同時間尺度。

---

![Figure 1：果蠅的頭向系統與本篇的假說](../../assets/basnak2025-fig1.jpg)

<small>圖片出處：Basnak MA, Kutschireiter A, Okubo TS et al. *Nature Neuroscience* 28:1729–1740 (2025)，Fig. 1。© The Author(s) 2025，CC BY 4.0；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12321575/)。</small>

> **原圖說（Fig. 1）：** The Drosophila HD system. a, HD cells (EPG neurons) form a ring attractor network in the EB. Their axons project to the PB, where they form two linearized topographic maps of HD. b, The position of the EPG activity bump is influenced by ER neurons that encode the positions of visual HD cues or the direction of the wind. ER neurons are inhibitory and the most active ER neurons push the bump to the location where their inhibitory output is minimal. ER → EPG connections are anatomically all-to-all but their weights are shaped by Hebbian plasticity at ER → EPG synapses, such that each ER neuron generally makes functional synapses onto only a subset of EPG neurons. c, Schematic ER → EPG weights. Given a single visual cue and a steady wind direction, associative LTD is predicted to produce a diagonal notch of weak connections in each weight matrix. EPG neurons are sorted by their preferred HD. ER neurons are sorted by their preferred cue position. If the two cues are aligned in the simulated environment, Hebbian plasticity should align the notches. d, We hypothesize that cue salience and stability affect bump attractor dynamics and learning. e, We image EPG neurons in head-fixed flies walking on a spherical treadmill. As the fly turns on the spherical treadmill, the virtual environment rotates around the fly in the expected direction. Here, the environment contains a bright vertical stripe that serves as an HD cue. f, The bump of EPG activity tracks the fly's fictive HD in a virtual reality environment, with a relatively constant angular offset. Bump position rotates clockwise in the EB (imaged from the posterior side of the head) as HD rotates counterclockwise; therefore, to account for this directionality, we always plot (−HD) to make it easier to visualize the correspondence between bump position and HD.

**圖說中譯：** 果蠅的頭向系統。(a) 頭向細胞（EPG 神經元）在 EB 中形成環形吸引子網路；其軸突投射到 PB，形成兩份線性化的頭向拓撲地圖。(b) EPG 活動峰的位置受 ER 神經元影響，ER 神經元編碼視覺頭向線索的位置或風向。ER 神經元是抑制性的，最活躍的 ER 神經元把活動峰推到其抑制輸出最小的位置。ER→EPG 連結在解剖上是全對全，但權重由 ER→EPG 突觸的赫布式可塑性塑造，因此每個 ER 神經元一般只對一部分 EPG 形成功能性突觸。(c) ER→EPG 權重示意。在單一視覺線索與穩定風向下，預期相關聯 LTD 會在每個權重矩陣中造成一條弱連結的對角凹痕。EPG 依偏好頭向排序，ER 依偏好線索位置排序。若兩線索在模擬環境中對齊，赫布式可塑性應使兩道凹痕對齊。(d) 我們假設線索的顯著度與穩定度影響吸引子動態與學習。(e) 我們在頭固定、走在球形跑步機上的果蠅中成像 EPG。果蠅在球上轉身時，虛擬環境依預期方向繞果蠅旋轉；此處環境含一條明亮的垂直條紋作為頭向線索。(f) 虛擬環境中 EPG 活動峰以相對固定的角度偏移追蹤果蠅的虛擬頭向。由頭的後方成像時，頭向逆時針轉、活動峰在 EB 中順時針轉，所以圖中一律畫 −HD。

**解讀：**

- **這張圖把「已知」與「假說」畫在一起，讀的時候要分開。** a、e、f 是先前研究與本篇的實驗裝置；b 的「全對全連結」引自連結體（參考文獻 35），「權重由赫布式可塑性塑造」引自 Kim 2019、Fisher 2019（參考文獻 22–24）；c 與 d 是本篇的假說與模型示意。**c 那兩張權重矩陣是理論預測，不是量到的。**
- **成像位置與活動峰所在位置不同。** 活動峰在 EB 的環上，但本篇成像的是 EPG 軸突所在的 PB（圖 2a 說「以 PB 的 ΔF/F 推得 EB 中活動峰的位置」）。這是領域的標準做法，但表示本篇所有寬度與高度都是在 PB 的兩份線性地圖上量的（延伸資料圖 1：ROI 合起來涵蓋 675°，即一份完整的 360° 加上第二份的 7/8、315°）。

> 本頁七張主圖全收。延伸資料圖 1–8 已逐張看過，內容寫進 3.1–3.5 與「問題與限制」，未放入頁面。

---

## 相關

- 主題：[[t-visual-learning-circuits]] — 本篇在「把活動量出來」那一段：第一筆中央複合體在視覺學習中的活動資料
- [[s-ofstad-2011-visual-place-learning]] — 橢球體 R1 環狀神經元是視覺位置學習所必需，但沒有活動量測；本篇補了活動，沒補細胞型（本篇未引 Ofstad 2011）
- [[s-handler-2019-dopamine-receptor-timing]] — 本篇送風裝置所依據的閉迴路送氣管
- [[e-ellipsoid-body]] — EPG 的樹突與環狀神經元的突觸所在
- [[e-ring-neuron]] — 本篇的「ER 神經元」；本頁開始與 Ofstad 2011 一起構成兩篇使用
- [[e-trackball-assay]] — 頭固定、腳踩氣浮球的行為裝置
- [[e-gcamp]] — 本篇用 jGCaMP7f
- [[c-kc-mbon-plasticity]] — 蕈狀體的學習規則，與本篇的赫布式規則對照
- [[numbers]] — 本篇的實驗協定、樣本數、P 值與模型參數
- [[syn-contradictions]] — 3.28（視覺位置記憶存在哪裡）部分填補；第二節登記本篇 1 項單篇自身不一致
- 待開頁面：`e-epg-neuron`（頭向細胞）、`c-ring-attractor`（環形吸引子）、`c-hebbian-plasticity`（赫布式可塑性）、`e-protocerebral-bridge`（原腦橋）、`c-head-direction`（頭向表徵）、`e-r60d05-gal4`、`c-remapping`（重新對應）

## 出處

Basnak MA, Kutschireiter A, Okubo TS, Chen A, Gorelik P, Drugowitsch J, Wilson RI. Multimodal cue integration and learning in a neural representation of head direction. *Nature Neuroscience* 28(8):1729–1740 (2025). https://doi.org/10.1038/s41593-024-01823-z

本篇以 Creative Commons Attribution 4.0 International License（CC BY 4.0）發表，© The Author(s) 2025。本頁的圖擷取自原文，依 CC BY 4.0 使用，未經修改（僅裁切掉圖說）。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC12321575/ 免費閱讀。
