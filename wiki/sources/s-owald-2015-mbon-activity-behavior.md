---
title: "Activity of Defined Mushroom Body Output Neurons Underlies Learned Olfactory Behavior in Drosophila"
citation: "Neuron 86(2):417–427 (2015). doi: 10.1016/j.neuron.2015.03.025（CC BY 4.0 開放取用）"
created: 2026-12-02
updated: 2026-12-04
tags: [source, active, mb-learning, mbon-behavior]
confidence: high
---
<!-- 本機 PDF：papers/2015-Activity%20of%20Defined%20Mushroom%20Body%20Output%20Neurons%20Underlies%20Learned%20Olfactory%20Behavior%20in%20Drosophila.pdf -->

# Activity of Defined Mushroom Body Output Neurons Underlies Learned Olfactory Behavior in Drosophila

**已定義的蕈狀體輸出神經元的活動，是果蠅學到的嗅覺行為的基礎**

| 項目 | 內容 |
|---|---|
| **出處** | Neuron 86(2):417–427 (2015). doi: 10.1016/j.neuron.2015.03.025（CC BY 4.0 開放取用） |
| 日期 | 收稿 2014-10-28、修訂 2014-12-16、接受 2015-02-20、線上發表 2015-04-09（刊期 2015-04-22） |
| 通訊作者 | Scott Waddell，scott.waddell@cncb.ox.ac.uk（PDF 只印這一位，只有英文名） |
| 作者 | 共 7 人：David Owald、Johannes Felsenberg、Clifford B. Talbot、Gaurav Das、Emmanuel Perisse、Wolf Huetteroth、Scott Waddell\*。**無共同第一作者標示**。**分工（PDF 逐字摘要）**：D.O. 與 S.W. 構想並設計全部實驗；J.F.、G.D.、E.P.、D.O. 做全部行為實驗；活體成像由 D.O. 執行，儀器與軟體由 D.O. 與 C.B.T. 設計、C.B.T. 建造與編程；GAL4 品系由 W.H. 與 D.O. 目視篩選；解剖資料由 W.H. 與 D.O. 產生；論文由 S.W. 與 D.O. 撰寫 |
| 機構 | 全部七人同一單位：Centre for Neural Circuits and Behaviour, The University of Oxford, Tinsley Building, Mansfield Road, Oxford OX1 3SR, UK |
| 資料庫 | **無公開資料庫或程式碼連結**（分析以 Matlab 自寫程式與 Prism 6 完成；成像控制用 ScanImage 3.8） |
| 補充資料 | **本機 PDF 只有正文 12 頁，補充資料不在裡面**：論文列出 Figure S1–S8 與 Movie S1–S3，全部缺。**本庫已試過三條路都失敗**：PMC4416108 擋自動抓取；Europe PMC 的 REST 全文 XML 有正文但沒有補充段落；牛津 ORA 的典藏記錄只放一個檔（出版社版 PDF，2.6 MB，CC BY），沒有任何補充檔，所以 S1（GRASP 另一組）、S2／S5／S8（三組允許溫度對照）、S3（γ 葉樹突成像）、S4（其他氣味）、S6／S7（正規化後的曲線與分析流程）的內容與樣本數一律標 `？待查` |
| 經費 | D.O.：EMBO 長期研究員、Sir Henry Wellcome 博士後研究員；E.P. 感謝 Philippe 與 Bettencourt-Schueller 基金會；S.W.：Wellcome Trust 基礎生醫資深研究員、Gatsby 慈善基金會、Oxford Martin School。**未印利益衝突聲明**（已 grep `competing`、`conflict`，零命中） |

> 與本庫有關的作者：**七人中有五人是庫內熟面孔。** **David Owald** 後來是 [[s-pribbenow-2022-postsynaptic-plasticity]] 的通訊作者、[[s-matsuno-2026-age-related-memory-generalization]] 的共同作者，也是 [[s-burke-2012-octopamine-dopamine-reward]] 的作者之一；**Johannes Felsenberg** 是 [[s-felsenberg-2017-re-evaluation]] 與 [[s-felsenberg-2018-memory-extinction]] 的第一作者；**Gaurav Das** 與 **Wolf Huetteroth** 是 [[s-burke-2012-octopamine-dopamine-reward]] 的作者（Huetteroth 為該篇共同第一作者）；**Scott Waddell** 是 Burke 2012、Felsenberg 2017、Felsenberg 2018 的通訊作者。**所以本篇與庫內的 Felsenberg 兩篇是同一間實驗室的前後作**，而那兩篇大量引用本篇（[[s-felsenberg-2018-memory-extinction]] 提到 Owald 九次）。
>
> **CC BY 4.0**：PDF 首頁逐字印「This is an open access article under the CC BY license (http://creativecommons.org/licenses/by/4.0/)」。所以本篇的圖可依授權重製，本庫仍逐圖標明出處。

---

> **一句話**：這篇把「蕈狀體輸出神經元的活動＝果蠅要靠近還是走開」從模型變成實驗——阻斷水平葉末端那三型放麩胺酸的 MBON，天真果蠅對氣味的躲避會翻成趨近；活化它們，果蠅躲避紅光；而訓練會雙向改變 CS+ 相對 CS− 送到它們的驅動。

## 為什麼重要

**本庫 41 篇來源裡，這一篇在收錄前就已經被 24 個檔案引用**（※ 不宣稱「最頻繁」：Tanaka 2008 與 Krashes 2007 等未收錄的文獻被提及次數同樣多）。引用它的理由集中在三句話上：(1)「MBON 的價性以族群的偏斜編碼，未學習時兩側相抵」、(2)「獎賞學習壓低 CS+ 送到『走開』MBON 的驅動」、(3)「T 迷宮表現指數的算法見 Owald 2015」。本頁把這三句話逐一對回原文：第 (1) 句要改——它是論文**討論裡的提案**、不是測量（見 3.7 與限制 3）；第 (2) 句成立但要加上「相對」兩個字（見限制 6）；第 (3) 句正確。另有一句是庫內別人轉述本篇時放寬了（見限制 11 與 [[syn-contradictions]] 1.24）。

**論文本身的貢獻是把一個推論鏈補上中間那一環。** 在此之前：Aso 2014b（[[s-aso-2014-mbon-valence]]，與本篇同期）顯示人工活化各型 MBON 會讓果蠅趨近或走開；垂直葉那一側已有兩篇報告訓練改變 MBON 的氣味驅動（論文引 Séjourné 2011、Pai 2013、Plaçais 2013）。但「某顆 MBON 的氣味驅動變了」與「果蠅的行為變了」之間，缺一個直接的對照。**（本頁原先把 [[s-hige-2015-heterosynaptic-plasticity]] 寫成本篇的前作，那是錯的：該篇是 *Neuron* 88(5)、2015 年 11 月，比本篇晚七個月，本篇的參考文獻裡沒有它。）**本篇在同一群細胞（M4/6）上同時做了四件事：阻斷它們使記憶表現受損、量到訓練雙向改變它們的相對氣味驅動、**直接阻斷它們就足以把天真果蠅的躲避變成趨近**、以及活化它們造成躲避。

**而這篇還翻掉了一個當時的既有結論。** 在此之前「關掉蕈狀體對天真的氣味行為沒有影響」是領域共識（論文在討論第一段一口氣列了 **11 筆**：Heimbeck 2001、Heisenberg 1985、Dubnau 2001、McGuire 2001、Schwaerzel 2002、Krashes 2007、Cervantes-Sandoval 2013、Isabel 2004、Huang 2012、Perisse 2013、Xie 2013）。本篇指出那些實驗一律是**整群 KC 的輸出全部關掉**；而只關掉其中一條輸出通道，天真行為會大幅改變。作者因此提出「多條輸出通道在天真果蠅身上彼此抵消、淨值為零」的說法——**要注意這是討論裡提出的假說，不是本篇量到的**（見 3.7 與限制 3）。

## 論文摘要（原文與中譯）

> **SUMMARY（原文逐字）：** During olfactory learning in fruit flies, dopaminergic neurons assign value to odor representations in the mushroom body Kenyon cells. Here we identify a class of downstream glutamatergic mushroom body output neurons (MBONs) called M4/6, or MBON-β2β′2a, MBON-β′2mp, and MBON-γ5β′2a, whose dendritic fields overlap with dopaminergic neuron projections in the tips of the β, β′, and γ lobes. This anatomy and their odor tuning suggests that M4/6 neurons pool odor-driven Kenyon cell synaptic outputs. Like that of mushroom body neurons, M4/6 output is required for expression of appetitive and aversive memory performance. Moreover, appetitive and aversive olfactory conditioning bidirectionally alters the relative odor-drive of M4β′ neurons (MBON-β′2mp). Direct block of M4/6 neurons in naive flies mimics appetitive conditioning, being sufficient to convert odor-driven avoidance into approach, while optogenetically activating these neurons induces avoidance behavior. We therefore propose that drive to the M4/6 neurons reflects odor-directed behavioral choice.

**中譯：** 果蠅在嗅覺學習時，多巴胺神經元把價值賦予蕈狀體 Kenyon 細胞裡的氣味表徵。我們在這裡指認出一類下游的麩胺酸能蕈狀體輸出神經元（MBON），稱為 M4/6，也就是 MBON-β2β′2a、MBON-β′2mp 與 MBON-γ5β′2a；它們的樹突區與多巴胺神經元在 β、β′、γ 葉末端的投射重疊。這個解剖位置與它們的氣味調頻顯示，M4/6 神經元把氣味驅動的 Kenyon 細胞突觸輸出匯總起來。和蕈狀體神經元一樣，M4/6 的輸出是表現獎賞與嫌惡記憶所必需的。此外，獎賞與嫌惡嗅覺制約會**雙向**改變 M4β′ 神經元（MBON-β′2mp）的相對氣味驅動。在天真果蠅身上直接阻斷 M4/6 神經元可以模仿獎賞制約，**足以把氣味驅動的躲避轉成趨近**；而以光遺傳活化這些神經元則誘發躲避行為。我們因此提出，送到 M4/6 神經元的驅動反映了氣味導向的行為選擇。

## 科普文

蕈狀體像一間收發室。大約兩千名員工（Kenyon 細胞，Kenyon cell）各自只認得少數幾種氣味，聞到就寫信；讀信的主管只有不到四十位（蕈狀體輸出神經元，mushroom body output neuron，MBON），每位主管只收某一段信箱的信。主管讀完信就決定一件事：靠近，還是走開。**這間收發室的結構早就畫出來了，難題在於：主管手上那封信的厚薄，真的就是果蠅接下來要做的動作嗎？**

這篇論文挑了三位主管來查，它們的信箱都在水平那幾條葉子的末端——舊名叫 M4β、M4β′、M6，新名叫 MBON-β2β′2a、MBON-β′2mp、MBON-γ5β′2a。作者先把三件基本事實釘死：這三位用的傳話分子是麩胺酸（glutamate），不是其他 MBON 用的乙醯膽鹼；它們收信的那一端（樹突，dendrite）確實泡在蕈狀體葉末端裡，送信的那一端則伸到蕈狀體外面；而報「剛剛有好事」的多巴胺神經元（dopaminergic neuron），末梢就灑在同一塊地方。**換句話說，這三位主管的信箱，正好擺在督察站崗的位置底下。**

然後作者把這三位主管的嘴巴暫時封起來。方法是一個溫度開關：升溫到 32 °C，`shibire` 這個基因產物就讓神經元送不出訊號，降溫又恢復。結果果蠅記不起來——不管是用糖教的「這個氣味有好事」，還是用電擊教的「這個氣味有壞事」，記憶分數都掉下來。更有意思的是，作者試了只在**考試前半小時**才封嘴：訓練時這三位是通的，測驗時才關掉，記憶分數照樣歸零。**所以壞掉的不是「學」，是「把學到的東西拿出來用」。**

接著是這篇最漂亮的一段。作者在活果蠅的腦裡，直接看這三位主管收到的訊號強度（讓神經元帶著一個遇到鈣就會發亮的螢光蛋白 GCaMP，拿雙光子顯微鏡拍）。吃過糖之後，配過糖的那個氣味（CS+）相對另一個沒配過的氣味（CS−）送進來的訊號**變小**；被電過之後，CS+ 相對 CS− 送進來的訊號**變大**。兩種訓練，把同一個接點往兩個相反的方向推。**而且把兩個氣味的角色對調重做，結果一樣——所以這不是某個氣味的脾氣，是訓練本身造成的。**

最後一步最反直覺。如果「吃糖學習＝把送到這三位的訊號調小」，那麼**不學習、直接把這三位關掉**，會怎樣？果蠅本來聞到濃氣味會躲開；關掉之後，牠**走向**氣味。也就是說，不用教，光是把這條通道關掉，果蠅的行為就變得像剛吃過糖一樣。反過來，用紅光硬把這三位打開（給它們裝一個照光就會放電的開關 ReaChR），果蠅就躲開被紅光照到的那一臂。**一關一開，行為往兩邊倒，這就是「這群細胞的活動直接對應行為選擇」最直白的證據。**

論文最後提出一個說法來解釋一件舊事。在這篇之前，領域裡的共識是「把蕈狀體整個關掉，果蠅對氣味的天生反應不受影響」。作者說，那些實驗一律是**所有輸出通道一起關掉**；如果這些通道推往不同方向、力量在天真果蠅身上本來就互相抵消，那麼全部關掉當然看不出變化，而只關掉一條就會讓天平倒向一邊。**這個「淨值為零」的說法很好用，但它是從兩組實驗推出來的，本篇並沒有真的去量過多條通道相加等於多少。**

最後留一個最容易被誤讀的地方。「關掉就翻盤」有條件：只在氣味**不太濃**的時候成立（1:1000、1:4000 的稀釋）。最濃的那一檔，關不關都躲，作者自己說那可能是天花板效應，也可能是另一條不經過蕈狀體的路（側角）在主導。而且**只關掉三位中的一位（M6）並不夠**——躲避會變弱，但不會翻成趨近，要翻盤得把 M4β′ 也一起關掉。**所以這篇的結論應該讀成「這一群細胞合起來的活動對應行為選擇」，而不是「某一顆細胞就是開關」。**

## 專業文

### 一、概述

**問題。** KC→MBON 這個突觸的可塑性與果蠅的行為選擇之間，當時只有間接的連結。本篇要在同一群已定義的細胞上，把「解剖位置」「傳遞物質」「記憶需不需要它」「訓練有沒有改變它的氣味驅動」「直接操弄它會不會改變行為」五件事串起來。

**細胞。** 三型放麩胺酸的 MBON，樹突在水平葉末端：**M4β ＝ MBON-β2β′2a**（β2 末端）、**M4β′ ＝ MBON-β′2mp**（β′2 末端）、**M6 ＝ MBON-γ5β′2a**（γ5 末端，另有一支進 β′2 的前段）。舊名 MB-M4／MB-M6 來自 Tanaka 2008，新名來自同年的 Aso 2014a（[[s-aso-2014-mb-architecture]]）；**本篇兩套名字並用**，明寫 "We use both names here for clarity"。

**三個驅動品系的涵蓋範圍（本篇的工具骨架）**：

| 品系 | 涵蓋 | 每半腦顆數 |
|---|---|---|
| **R21D02-GAL4** | M4β ＋ M4β′ ＋ M6（全部三型） | **3** |
| **VT1211-GAL4**（[[e-vt1211]]） | M4β′ ＋ M6，**不含** M4β | **2** |
| **R66C08-GAL4** | 只有 M6（原文寫 "the two M6/MBON-γ5β′2a neurons"，兩顆＝左右各一） | **1** |

**顆數的依據是圖 1 的標題**：「**Three Pairs** of Glutamatergic M4β/MBON-β2β′2a, M4β′/MBON-β′2mp, and M6/MBON-γ5β′2a Output Neurons」——三對，也就是每型每半腦各一顆，與 [[e-mbon-gamma5beta2a]] 記的「每半腦一顆」一致。**正文沒有給顆數，只有圖說有。**

### 二、方法

```mermaid
graph TD
  A["三型 M4/6 MBON<br/>樹突在 β2、β′2、γ5 末端"] --> B["解剖：三個 GAL4 品系<br/>＋ DenMark／Syd-1 定極性<br/>＋ anti-DVGlut ＋ GRASP"]
  A --> C["行為：UAS-shibire ts1 阻斷輸出<br/>23°C 允許／32°C 限制"]
  A --> D["生理：VT1211>GCaMP6m<br/>雙光子量 β′ 樹突與末梢"]
  A --> E["光遺傳：R21D02>ReaChR<br/>630 nm 紅光"]
  C --> C1["3 分鐘糖記憶<br/>24 小時糖記憶（只在提取時阻斷）<br/>3 分鐘電擊記憶<br/>2 小時糖／電擊記憶"]
  C --> C2["天真氣味選擇<br/>MCH／OCT × 1:100／1:1000／1:4000"]
  D --> D1["訓練後 1–2 小時成像<br/>CS+ 對 CS− 的差值曲線<br/>與假訓練組比"]
  E --> E1["T 迷宮：亮臂 vs 暗臂"]
```

- **阻斷**：`UAS-shibire^ts1`（[[e-shibire-ts]]），允許溫度 23 °C、限制溫度 32 °C。對照組一律是**只帶 GAL4** 與**只帶 UAS-shi^ts1** 的兩組雜合子（與 Canton-S 交配）。
- **訓練**（[[e-t-maze]]）：獎賞——飢餓 21–24 小時，先給 CS− 2 分鐘、空氣 30 秒，再給 CS+ 配乾蔗糖 2 分鐘；嫌惡——CS+ 1 分鐘配 **12 下 90 V 電擊**（間隔 5 秒），空氣 45 秒，再 CS− 1 分鐘。測驗 2 分鐘。**PI ＝（選對邊的果蠅數 − 選另一邊的果蠅數）÷ 總數，一個 PI 值是互換 CS+／CS− 兩組的平均**（[[c-performance-index]]）。氣味是 MCH 與 OCT（MCH 5–8 µl／8 ml 礦物油、OCT 7–8 µl／8 ml，**逐批微調以減少偏好**）。果蠅 4–9 日齡、雌雄混合。
- **成像**：`UAS-GCaMP6m; VT1211-GAL4`，3–8 日齡**雌蠅**，訓練後 1–2 小時。910 nm 激發、256 × 128 像素、**11.5 Hz**、40×／0.8 NA 水鏡。氣味 5 秒脈衝，**濃度是「礦物油中 10⁻² 稀釋，再以 1:9 與乾淨空氣混合」**（逐字；而行為實驗用的是 MCH 5–8 µl／8 ml 礦物油，兩套不能直接換算）。**一側半腦各自評估、各算一個獨立的「n」**（方法逐字：「each hemisphere was separately evaluated and treated as an independent "n"」）——這就是 n ＝ 22 而果蠅只有 11 隻的由來。**先給兩次 5 秒純空氣（間隔 30 秒），第一次丟棄、第二次定義為「無氣味反應」**；基線 F 取掃描開始後 9 秒起算的 8 秒窗。反應視窗取指令後 2.5–12.5 秒（扣掉管路與機械延遲）。
- **成像的關鍵量（兩條公式）**：先把每次的 CS+ 與 CS− 曲線**各自除以兩者總反應的平均**（Equation 1），再取差值 Dₙ(t) ＝ CS+ − CS−；然後取**峰值窗 5 ± 0.5 秒**（即 4.5–5.5 秒）的曲線下面積，以**對該組假訓練平均的百分比差**表示（Equation 2）。**⚠️ 論文自己指出「由定義可知，每個假訓練組的 Peak 平均值必為零」**——所以圖 3K、3L 裡假訓練那根柱子是零是算出來的，不是量出來的（見限制 5）。
- **光遺傳**：`UAS-ReaChR`，餵 **1 mM retinal 兩天**；T 迷宮一臂裝**三顆高功率 LED（700 mA、中心 630 nm）**，以 **100 ms、5 Hz** 觸發；果蠅有 **1 分鐘**選亮臂或暗臂。
- **天真氣味選擇**：**5 日齡**、飢餓 21–24 小時；在氣味與礦物油氣流之間選 2 分鐘；**偏好指數 ＝（走向氣味 − 走向礦物油）÷ 總數**。**這一套的雜交在 18 °C 養**，與記憶實驗的 25 °C 不同；**一個「n」是一次測驗**。
- **統計**：行為用單因子 ANOVA ＋ Tukey HSD；成像用 Mann-Whitney U 檢定；顯著水準 p < 0.05。**全篇沒有報告任何一個精確的 p 值，一律只寫 p < 0.05**；也沒有檢定力分析、盲化或隨機化的敘述（已 grep `blind`、`random`、`competing`、`conflict`、`p =`，零命中；`power` 只命中一處，是「Three high-power LEDs」）。

### 三、結果

#### 3.1 三型細胞：麩胺酸、樹突在葉內、與獎賞 DAN 貼在一起

極性用兩個標記定出來：樹突標記 **DenMark** 只在水平葉末端，突觸前活性區蛋白 **Syd-1** 在蕈狀體之外的上內側原腦（SMP）與 crepine 區。**所以這三型的樹突在葉裡（收 KC 的信）、輸出在葉外**。anti-DVGlut 抗體與 GFP 標的突觸前囊泡**完全重疊**（原文 "perfectly overlapped"），所以是麩胺酸能的；而 VT1211 這個品系的基因片段本來就取自 DVGlut 基因附近（引 Bidaye 2014）。

**GRASP（[[e-grasp]]）看到兩處訊號**：一處在水平葉末端（M4/6 的樹突與 PAM 多巴胺神經元的突觸前末梢所在），另一處在 **SMP**（M4/6 的突觸前末梢與多巴胺神經元的**樹突**之間）。**作者自己先踩煞車**：「GRASP is most reliably a proximity marker」，但指出 SMP 的訊號偏好標在末梢而非非突觸性的神經突上，所以接觸點可能真的是突觸。**這第二處是 [[t-mbon-dan-feedback]] 那條回饋迴路在本庫的早期證據之一。**

#### 3.2 阻斷輸出：九格全部受損，而深度與涵蓋範圍不成比例

三個品系 × 三種測驗，九組全部顯著受損（圖 2）。本庫從圖判讀的 PI：

| 實驗 | R21D02（三型） | VT1211（M4β′＋M6） | R66C08（只有 M6） |
|---|---|---|---|
| 3 分鐘糖記憶 | 0.44／0.38 → **0.19** | 0.40／0.39 → **0.04** | 0.41／0.39 → **0.26** |
| 24 小時糖記憶（**只在提取時阻斷**） | 0.15／0.22 → **−0.02** | 0.25／0.25 → **0.06** | 0.36／0.40 → **0.19** |
| 3 分鐘電擊記憶 | −0.64／−0.62 → **−0.32** | −0.40／−0.42 → **−0.05** | −0.62／−0.68 → **−0.42** |

（每格前兩個是兩組對照、箭頭後是阻斷組；※ 全為從圖判讀。樣本數：3 分鐘糖 n ≥ 10／7／13；24 小時糖 n ≥ 9／16／7；3 分鐘電擊 n ≥ 10／8／10；全部 p < 0.05。）

**兩件事值得單獨記。** 第一，**本篇有兩組做到了只在提取時阻斷**：24 小時那一組（圖 2A2–C2）與 2 小時那兩組（圖 3E、3F；溫度流程圖上訓練在 23 °C、約 1.5 小時處才升到 32 °C、2 小時測驗）。這兩組的缺陷落在「提取」而不是「形成」（[[c-acquisition-vs-retrieval]]）；**只有 3 分鐘那三組是全程 32 °C**。第二，**缺陷的深度與涵蓋範圍不成比例**：只關 M6 的 R66C08 最淺，但**最深的是關兩型的 VT1211（接近歸零），不是涵蓋最廣的 R21D02**。**論文自己注意到這一點**（原文：缺陷「appeared more pronounced」當同時阻斷 M4β′ 或 M4β′＋M4β），並據此提出三型可能一起運作。

**但「涵蓋越廣、缺陷越深」並不成立**——本庫把九格換算成「剩下幾成」之後，三種測驗裡缺陷最深的都是 VT1211 而不是涵蓋最廣的 R21D02（算式見圖 2 的解讀）。而論文**沒有做跨品系的統計比較**（三個品系各自與自己的兩組對照比，彼此之間沒有比），所以「三型一起運作」是推論。

#### 3.3 β′ 樹突對氣味的反應：有反應，但空氣也有

VT1211>GCaMP6m 在 β′ 葉末端的樹突可以量到 MCH 與 OCT 誘發的鈣瞬變，而且**突觸前末梢也量得到**（所以訊號確實傳到釋放位點）。γ 葉那邊的樹突反應**比較小，在本篇的設定下低於雜訊**（圖 S3，`？待查`），所以後續分析全部集中在 β′。對 6-methyl-5-hepten-2-one 與 pentyl acetate 也有反應（圖 S4A，`？待查`）；用這兩個氣味訓練之後阻斷 M4/6 也一樣損害記憶（圖 S4B），**所以 M4/6 的提取角色不限於 OCT 與 MCH**。

**本庫要指出圖裡一件論文沒有討論的事：純空氣本身就誘發一個清楚的瞬變。** 圖 3C 最左那一格（"air"）的峰值**約為 MCH／OCT 峰值的七成**（※ 從圖判讀，以曲線遮色片量測振幅：空氣 85 px、MCH 119–121 px、OCT 129–131 px，即 0.66–0.70）。而方法裡把**第二次空氣脈衝定義為「無氣味反應」**。這不影響 CS+／CS− 的差值分析（兩者都含同一個空氣成分、且差值會抵消），但它說明**這層細胞的反應有相當比例不是氣味專一的**，而論文談「氣味驅動」時沒有提這一點。

#### 3.4 訓練雙向改變 CS+ 相對 CS− 的驅動

這是本篇的核心結果。訓練後 1–2 小時成像，比較 CS+ 與 CS− 的差值曲線與**假訓練**組的差值曲線：

- **獎賞訓練後，CS+ 相對 CS− 的反應下降**：峰值差約 **−15%**（MCH 當 CS+）與 **−13%**（OCT 當 CS+）（※ 從圖 3K 判讀）。
- **嫌惡訓練後，方向相反、CS+ 相對 CS− 的反應上升**：約 **＋13%**（MCH）與 **＋15%**（OCT）（※ 從圖 3L 判讀）。
- 四組都 p < 0.05（Mann-Whitney U）。**樣本數很不平均，而且 n 是半腦不是果蠅**：MCH 當 CS+ 的獎賞組 n ＝ 22（11 隻），OCT 當 CS+ 的獎賞組 n ＝ **59（32 隻）**；嫌惡組分別是 24（13 隻）與 37（20 隻）。**以果蠅計，兩組差了近三倍**（見限制 5b）。
- **而且兩個方向都是互換氣味做過的**，所以不是某個氣味的特性。

**同一個時間點的行為對照（圖 3E、3F；不是同一批果蠅——行為用 `VT1211>shi^ts1^`、成像用 `UAS-GCaMP6m; VT1211-GAL4`，基因型不同）**：VT1211 阻斷讓 2 小時糖記憶從 0.12／0.17 掉到 **0.01**、2 小時電擊記憶從 −0.14／−0.15 掉到 **0.00**（※ 從圖判讀；n ≥ 16 與 n ≥ 19）。**也就是成像用的那個時間點，行為上的記憶確實需要這群細胞。**

**而論文討論裡有一句話，正是庫內那句被放寬的轉述的來源**：「a **depression of the M4β′/MBON-β′2mp and M6/MBON-γ5β′2a output being sufficient to code learned approach**」——注意主詞是**兩型一起**。[[s-felsenberg-2018-memory-extinction]] 轉述時只留下 M6（見限制 11 與 [[syn-contradictions]] 1.24）。

**作者對「這是不是 KC→MBON 突觸的可塑性」明確地踩了兩次煞車**，兩次用詞幾乎相同：「At this stage we cannot be sure that our observed decrease in the relative odor drive reflects plasticity of the synapses between odor-specific KCs and the M4/6 neurons」，以及嫌惡那一側的「Increased odor drive to M4β′/MBON-β′2mp neurons could, for example, also result from plasticity elsewhere in the KCs that enhances signal propagation along the horizontal KC arbor」。**本頁凡寫「驅動改變」都照這個分寸，不寫成「突觸變弱／變強」。**

#### 3.5 直接阻斷就足以把躲避變成趨近——但有條件

天真果蠅（沒有訓練）對高濃度氣味本來就躲。阻斷 M4/6 之後（圖 4A、4B，※ 全為從圖判讀）：

**每一格有三根對照，不是兩根**（R21D02-GAL4、VT1211-GAL4、UAS-shi^ts1^ 各一），下表依這個順序列（※ 全為從圖判讀）：

| 氣味／稀釋 | 三根對照（R21D02-GAL4／VT1211-GAL4／UAS-shi） | R21D02>shi（三型） | VT1211>shi（M4β′＋M6） |
|---|---|---|---|
| MCH 1:100 | −0.97／**−0.87**／−0.98 | **−0.92**（顯著，但差距只有約 0.05） | −0.84（**不顯著**，n ＝ 8、p > 0.05） |
| MCH 1:1000 | −0.36／−0.36／−0.53 | **＋0.14** | **＋0.46** |
| MCH 1:4000 | −0.25／−0.23／−0.25 | **＋0.22** | **＋0.07** |
| OCT 1:100 | −0.87／−0.83／−0.85 | **−0.57** | **−0.26** |
| OCT 1:1000 | −0.67／**−0.54**／−0.78 | **−0.30** | **＋0.01** |
| OCT 1:4000 | −0.31／−0.40／−0.42 | −0.07（**p > 0.05**，圖說明寫） | **＋0.10** |

**四件要記的事。** 第一，**真正的翻盤只發生在 MCH**：1:1000 的 ＋0.14／＋0.46 與 1:4000 的 ＋0.22／＋0.07。**OCT 這一邊最多只是抹平**——最大的正值是 VT1211 在 1:4000 的 ＋0.10 與 1:1000 的 ＋0.01，而 R21D02 在 OCT 測的三種稀釋（1:100、1:1000、1:4000）三格全部還是負的（−0.57／−0.30／−0.07；2026-12-04 更正，原寫「六格」——六格是 MCH 與 OCT 兩種氣味加起來的格數，R21D02 在 OCT 這一邊只有三格）。論文把兩者一起寫成「impairs or reverses OCT avoidance」。第二，MCH 1:100 幾乎沒動，作者說那「反映天花板效應或側角扮演重要角色」（原文用 "We speculate"）。第三，**MCH 1:100 那一格的「顯著」在行為上微不足道**（阻斷組 −0.92、三根對照 −0.97／−0.87／−0.98，差距約 0.05）；而同一格 VT1211>shi 的 −0.84 不顯著，**原因不是天花板，而是它自己的 GAL4 對照就只有 −0.87**。第四，**OCT 1:4000 的 R21D02 那一格 p > 0.05**（圖說明寫），不能當成效果。

**只關 M6 不夠翻盤（圖 4C、4D）**：R66C08>shi 在 MCH 1:1000 是 **−0.03**（對照 −0.31、−0.50）、OCT 1:1000 是 **−0.20**（對照 −0.58、−0.67）。原文寫 "blunted the aversion but did not induce behavioral reversal"，並說 M4β′ 扮演「particularly prominent role」。**本庫要補一句：MCH 那一格的 −0.03 其實已經是幾乎完全消除躲避，只是沒有越過零線**；把它說成「只是變弱」會低估。

**垂直葉的對照是本篇很重要的一塊**：阻斷 MB-V3／MBON-α3（G0239-GAL4）**不影響 MCH 與 OCT 的天真躲避**（圖 4C、4D）；阻斷 MB-V2α／MBON-α2sc 與 MB-V2α′／MBON-α′3（NP2492-GAL4）**不影響 MCH 的躲避**（**只做在圖 4C，OCT 那一格沒有這一組**）。所以翻盤不是「關掉任何一型 MBON 都會」的普遍現象。

#### 3.6 活化造成躲避——但幅度比氣味小一個檔次

R21D02>ReaChR 的果蠅躲避亮臂，PI 約 **−0.195**（兩組對照約 −0.02 與 −0.01；※ 從圖 4E 判讀，n ≥ 13，p < 0.05）。

**要注意圖 4E 的縱軸跨度只有 0.4（±0.2），圖 4A–D 是 1.5（−1.0 到 +0.5），所以同樣的數值在 E 格被放大約五倍**（本庫以像素量測：E 的 0.1 ＝ 123.5 px、A–D 的 0.5 ＝ 118 px，每單位放大 5.2 倍）。**換算到同一尺度，這個躲避只有天真果蠅躲 1:100 MCH（約 −0.96）的五分之一。**論文只寫「a significant fraction of R21D02;ReaChR flies avoided the illuminated arm」，沒有把幅度與氣味躲避並列。**這不否定結論（方向是對的），但「活化 M4/6 ＝ 走開」的強度在本篇是弱的。**

#### 3.7 討論裡提出的「淨零」模型：是假說，不是測量

作者的提法逐字是：「We propose that ordinarily, in naive flies, the multiple mushroom body output channels are ultimately pooled and contribute a net zero to odor-driven behavior.」推理是：全部 KC 輸出一起關掉 → 天真行為不變（既有文獻）；只關一條通道 → 天真行為大幅改變（本篇）。**這個「淨零」說法後來被庫內多頁當成既有模型引用**（[[s-eschbach-2021-learned-innate-valence-integration]] 明寫它是 "Owald & Waddell 2015 的 prevailing model"，[[s-felsenberg-2017-re-evaluation]] 的「偏斜」模型也以它為前提）。**本篇沒有量過任何一組 MBON 的輸出相加，所以它是推論。** 另注意：庫內引用時常寫成 **Owald & Waddell 2015**，那是**另一份文獻**，不在庫內——Owald D & Waddell S (2015)「Olfactory learning skews mushroom body output pathways to steer behavioral choice in *Drosophila*」，*Current Opinion in Neurobiology*，2015 年 12 月，doi:10.1016/j.conb.2015.10.002，作者恰為兩人（本庫經 Crossref 查證；**Crossref 的類型標 journal-article、沒有標 review**，該刊以評論文章為主，卷期與頁碼 `？待查`）。與本篇（Owald et al. 2015，七位作者的原始研究）不是同一篇。

### 四、討論

**作者自己最在意的翻案。** 討論第一段就說，過去那些「關掉蕈狀體不影響天真行為」的結論「should be reconsidered」，理由是那些實驗都用整群 KC 表現 shi^ts1。本篇的邏輯對庫內有用：**「關掉 A 沒有影響」不等於「A 不參與」，也可能是 A 底下的多條通道彼此抵消。**

**作者承認的一個不對稱。** 本篇說明了「獎賞學習壓低走開通道」怎麼產生趨近，但**趨近那一側是誰在推動，本篇沒有答案**。原文：既然阻斷 M4β′／M6 會把躲避轉成趨近，「other mushroom body output channels, perhaps some of which lie on the vertical α-lobe projection, must drive the approach behavior」。而本篇自己證明阻斷 V2／V3 不影響天真躲避，所以那幾型沒有被排除、也沒有被指認。**這個缺口到 [[s-aso-2023-upwind-neurons]] 才被另一批人從「逆風」這一面接上。**

**作者替「嫌惡學習增強 M4β′」提了一個解剖上的候選機制**：**MB-M3 這型多巴胺神經元**（嫌惡增強所需）也支配 β 與 β′ 葉末端（引 Aso 2012）。另外他引 Zhang & Roman 2013「嫌惡學習專一地降低 γ 神經元的非條件氣味傳遞」，說那「大概會反映成受訓氣味反應的相對增加」。**本篇沒有測這兩條，它們是討論裡的推測。**

**「淨零」這個邏輯在討論裡還用了第二次。** 作者用它解釋另一件舊事：阻斷 M4β′／M6 有明確的提取缺陷，**而阻斷全部 α′β′ KC 的輸出卻不影響較晚的記憶提取**（引 Krashes 2007、Krashes & Waddell 2008；同時指出 Wang 2008、Cervantes-Sandoval 2013 報告 α′β′ 對較早期記憶有作用）。他還引了蜜蜂（Okada 2007）與蝗蟲（Cassenaer & Laurent 2012）在 β 葉輸出端的可塑性，並註明「這些連結在那些昆蟲行為上的重要性並不清楚」。

**與垂直葉那一側的並列。** 討論列出一組當時已知的方向：嫌惡學習壓低 MB-V2α／MBON-α2sc 與 MB-V2α′／MBON-α′3 的氣味驅動（引 Séjourné 2011、Aso 2014b），並增強 MB-V3／MBON-α3（引 Pai 2013；**但作者同時註明 Plaçais 2013 報告的是獎賞學習後的增強**）。加上本篇的「嫌惡學習增強 M4β′」，就構成了後來「價性以 MBON 族群的偏斜編碼」這個說法的骨架。**作者還點出一個解剖上的分工**：垂直葉的輸出是興奮性的膽鹼能（V2、V3），水平葉的輸出是麩胺酸能、**可能是抑制性的**（引 Liu & Wilson 2013），所以「KC 的兩支分岔可能驅動不同的訊號模式」。

**本篇對 DAN 回饋的貢獻。** SMP 那一處 GRASP（M4/6 的末梢 ↔ 獎賞 DAN 的樹突）加上「相對電擊強度的學習會用到獎賞 DAN」（引 Perisse 2013），讓作者提出一個可能的前饋或回饋迴路，執行「相對判斷」。**庫內 [[t-mbon-dan-feedback]] 的那條線，本篇是其中一塊早期磚。**

### 五、問題與限制

1. **補充資料整批缺。** Figure S1–S8 與 Movie S1–S3 不在本機 PDF 裡，本庫也沒能從 PMC 或 Europe PMC 取得。**受影響的包括三組允許溫度對照（S2、S5、S8）**——也就是「缺陷不是基因型本身造成的」這個關鍵對照，本庫只能從正文的敘述（"did not reveal significant differences"）接受，看不到資料。
2. **全篇沒有一個精確的 p 值**，一律寫 p < 0.05；也沒有檢定力分析、盲化或隨機化。
3. **「淨零」模型是推論**（見 3.7）。本篇沒有量過多條通道的輸出相加。
4. **「驅動改變」不等於「突觸改變」**，作者自己說了兩次（見 3.4）。本頁一律照這個分寸。
5. **⚠️ 圖 3K、3L 的假訓練組是零，這是定義造成的。** 論文在方法裡自己寫明「by inspection of Equation 2, the average of the Peakₙ values for each mock group will be zero」。**所以那根柱子不提供獨立的訊息，只有它的誤差棒是資料。** 讀圖時容易誤以為「假訓練沒有變化」是一個量出來的結果。
5b. **⚠️ 成像的 n 是半腦，不是果蠅。** 方法逐字「each hemisphere was separately evaluated and treated as an independent "n"」，所以圖 3K 的「n ＝ 22、11 隻果蠅」其實是每隻取兩個半腦。**同一隻果蠅的左右半腦不是獨立樣本**（[[s-hige-2015-individualized-mbon-tuning]] 正好量過這件事：同一隻的左右兩側 MBON 反應高度相似、跨蠅才不同），所以這裡的統計把樣本數放大了一倍。**本頁對「同一張圖裡 n 差三倍」的批評要掛在這個定義上**：22 與 59 的差距其實是 11 隻對 32 隻。

6. **相對量掩蓋了絕對量。** 全部成像結果都是 CS+ 相對 CS− 的**差值再正規化**（Equation 1 除以兩者總和的平均）。**所以本篇無法分辨「CS+ 下降」與「CS− 上升」**——兩者在這個量上完全等價。論文的行文（「depressed by appetitive learning」）比它的量測更強。
7. **成像只做 β′，而且只用一個品系。** γ 葉的樹突反應低於雜訊（圖 S3），所以「M6 的驅動也雙向改變」在本篇沒有直接證據；而 VT1211 同時標 M4β′ 與 M6，**β′ 這個平面的訊號是否混有 M6 伸進 β′2 前段的那一支，論文沒有討論**（R66C08 的圖說自己寫 M6「also have a projection into the anterior zone of the β′ tip」）：`？待查`。
8. **三套實驗的果蠅條件都不同，連品系都不同。** 成像用雌蠅（3–8 日齡）、行為用雌雄混合（4–9 日齡）、天真選擇用 5 日齡而且**雜交在 18 °C 養**（其餘在 25 °C）。**而且 `UAS-shi^ts1^` 的插入位置不一樣**：記憶實驗一律用「X 與第三染色體各一套」的品系，天真氣味選擇一律用「只有第三染色體一套」的品系（方法兩段各自寫明）。**所以「阻斷的強度」在記憶與天真這兩組實驗之間並不相同**，論文沒有討論。
9. **⚠️ 單篇自身不一致（三處）。** (a) 方法的 Fly Strains 段列的是「**R66D08-GAL4**」，但全篇其他地方（正文、圖說、圖）都是 **R66C08-GAL4**；(b) 圖 4B 的圖說把 R21D02 印成「**R21DO2**」（字母 O 而非數字 0）；(c) 正文寫 **superior medial** protocerebrum，圖 1 的圖說寫 **superior median** protocerebrum。

9b. **⚠️ 單篇自身不一致：PI 的定義式與圖 2 的符號對不上。** 方法逐字是「Performance index (PI) was calculated as the number of flies **approaching (appetitive memory) or avoiding (aversive memory)** the conditioned odor, minus the number of flies going the other direction, divided by the total number of flies」——**照這個定義，嫌惡記憶學得好應該是正值**；但圖 2A3、2B3、2C3 與圖 3F 把嫌惡記憶一律畫成負值（−0.64 等）。兩者只能擇一為真。**這一點對庫內有直接影響，因為 [[c-performance-index]] 以本篇為「PI 算法」的出處**；該頁已照方法原文記錄，並加註這個落差。
10. **對照組的基準線彼此差很多。** 圖 4C 裡，R66C08-GAL4 單獨的躲避是 −0.31，而 UAS-shi^ts1 單獨是 −0.50；圖 4A 的 MCH 1:1000 也有 −0.36 對 −0.53 的落差。ANOVA 用的是三組比較，但**兩組對照之間的差距有時比「對照與實驗組」的差距還值得解釋**，論文沒有提。
11. **⚠️ 矛盾（與庫內其他來源）｜「只降低 M6 的氣味驅動是否足以把躲避轉成趨近」｜未裁決。** [[s-felsenberg-2018-memory-extinction]] 在討論裡寫「文獻說降低 M6 的氣味驅動就足以把躲避轉成趨近」，引的是 Owald et al. 2015（本篇）與 Barnstedt et al. 2016。**但本篇在 M6 這一型上量到的是「變弱但沒有翻盤」**（圖 4C、4D；原文 "blunted the aversion but did not induce behavioral reversal"），翻盤要加上 M4β′。**而且本篇討論裡那句最接近的話，主詞是兩型一起**：「a depression of the **M4β′/MBON-β′2mp and M6/MBON-γ5β′2a** output being sufficient to code learned approach」——**所以問題出在轉述時把兩型縮成一型，不是憑空多出一個結論**。Barnstedt 2016 不在庫內，所以不能排除那一半的引用支持此說。**已登記於 [[syn-contradictions]]，待人類裁決。**
12. **「表現」這個詞只有五組之中的三組站得住。** 24 小時那一組（圖 2A2–C2，三個品系）與 2 小時那兩組（圖 3E、3F，只有 VT1211）都是訓練在 23 °C、測驗前才升溫，所以缺陷確實落在提取；**但 3 分鐘的九格之中有六格（圖 2A1–C1、2A3–C3）是全程 32 °C**，不能排除「學不起來」。論文行文沒有區分，一律寫 memory expression。
13. **蕈狀體以外標到多少細胞，完全沒有交代。** MBON 的顆數由圖 1 標題給了（三對），但**圖 1A、1B 的全腦影像上明顯有大量蕈狀體以外的標記**（※ 從圖判讀），論文一字未提，也沒有討論它們會不會影響 shi^ts1 與 ReaChR 的結果。這一點對 [[e-vt1211]] 直接相關：該頁原記「標到幾顆、是否標到蕈狀體以外，兩篇都沒寫：？待查」——**前半現在有答案（2 顆），後半仍然沒有，而本篇的圖顯示確實有葉外標記**。
14. **光遺傳只有一個品系、一個強度。** 沒有劑量關係，也沒有「只活化 M6」或「只活化 M4β′」的對照；R21D02 同時活化三型。
15. **（本頁稽核）本頁對圖 2 的比值計算是本庫算的，不是論文的。** 論文沒有做跨品系的統計比較。

### 六、未來

**第一，趨近那一側是誰。** 本篇指出必然有別的通道推動趨近，但沒有指認。庫內已有兩個候選方向：[[s-aso-2023-upwind-neurons]] 的逆風神經元（UpWiN，收 **MBON-α1** 的抑制與 **MBON-α3** 的興奮），以及垂直葉那幾型膽鹼能 MBON。**把本篇的「阻斷 M4/6 → 趨近」與 Aso 2023 的「活化 UpWiN → 逆風」接起來，需要一個實驗：在阻斷 M4/6 的果蠅身上同時阻斷 UpWiN，看趨近會不會消失。** 庫內沒有這個實驗。

**第二，分辨「CS+ 降」與「CS− 升」。** 本篇的量法（相對差值）在原理上做不到（限制 6）。**要分辨就得有一個不隨訓練改變的第三個參照**——例如第三個未訓練過的氣味。庫內 [[s-hige-2015-heterosynaptic-plasticity]] 用的是 CS− 當對照、而且是電生理絕對值，兩篇可以互補，但**沒有人在 M4/6 上用絕對量重做本篇**。

**第三，把「只關一條通道」做成系統性的地圖。** 本篇只測了三條水平通道與兩條垂直通道對天真行為的影響。**「每一條 MBON 通道單獨阻斷，天真氣味行為怎麼變」這張表，庫內沒有任何一篇做完**（[[s-aso-2014-mbon-valence]] 確實做過系統性的 shibire 阻斷、多達 23 條品系，**但它測的是記憶分數，不是天真的氣味躲避**）。

## 圖

### 圖 1：三型 M4/6 MBON 的解剖、極性、傳遞物質與鄰居

![Owald 2015 圖 1](../../assets/owald2015-fig1.jpg)

<small>圖片出處：Owald D, Felsenberg J, Talbot CB, Das G, Perisse E, Huetteroth W, Waddell S. *Neuron* 86(2):417–427 (2015)，Figure 1。CC BY 4.0，原文授權可重製；doi: [10.1016/j.neuron.2015.03.025](https://doi.org/10.1016/j.neuron.2015.03.025)。</small>

> **原圖說（Figure 1，逐字；PDF 文字層把希臘字母打散，此處已還原）：** Three Pairs of Glutamatergic M4β/MBON-β2β′2a, M4β′/MBON-β′2mp, and M6/MBON-γ5β′2a Output Neurons Innervate the Tips of the Horizontal Mushroom Body Lobes. (A–C) The M4β/MBON-β2β′2a, M4β′/MBON-β′2mp, and M6/MBON-γ5β′2a neurons predominantly innervate either the tips of the β, β′, or γ lobes of the mushroom bodies (MB). (A) R21D02-GAL4 expresses in the M4β/MBON-β2β′2a, M4β′/MBON-β′2mp, and M6/MBON-γ5β′2a neurons that predominantly innervate the β, β′, and γ lobe, respectively. (B) VT1211-GAL4 labels the M4β′/MBON-β′2mp and M6/MBON-γ5β′2a that innervate the β′ and γ lobes. (C) R66C08-GAL4 only expresses in the two M6/MBON-γ5β′2a neurons that predominantly innervate the γ lobes but also have a projection into the anterior zone of the β′ tip. (A–C) Scale bar is 50 μm. Right panels provide magnified sagittal views through the tips of the horizontal MB lobes and illustrate the respective innervation of M4/6 neurons in the β, β′, and γ lobes (indicated by dashed lines in A). Cartoons summarize the neurons covered by each GAL4 driver. Movies S1, S2, and S3 show projection view examples of each GAL4 line. (D) Expression of neuronal compartment markers reveals that the M4β/MBON-β2β′2a, M4β′/MBON-β′2mp, and M6/MBON-γ5β′2a neurons likely receive input from MB neurons through their DenMark-labeled dendritic region that lies within the MB lobe tips. Additionally, their Syd-1-labeled presynaptic output region is concentrated in the superior median protocerebrum (SMP) and the crepine region. Scale bar is 25 μm. Below: schematic of the polarity of M4/6 neurons. (E) Presynaptic boutons of the M4β/MBON-β2β′2a, M4β′/MBON-β′2mp, and M6/MBON-γ5β′2a neurons (green label, white arrows) co-stain with antibody to the *Drosophila* vesicular glutamate transporter (DVGlut, magenta). Scale bar is 10 μm. (F) GFP reconstitution across synaptic partners (GRASP) suggests that the dendrites of M4β′/MBON-β′2mp and M6/MBON-γ5β′2a neurons are in close proximity to the output regions of rewarding dopaminergic neurons in the MB lobe tips. One half of GRASP is driven by R48B04-LexA (Figure S1A) (Lin et al., 2014) and the other by VT1211-GAL4. Similar results are seen when GRASP is driven by R58E02-LexA and R66C08-GAL4 (Figure S1B). In addition, in both cases GRASP is observed between the M4β′/MBON-β′2mp and M6/MBON-γ5β′2a output synapses and the dendrites of rewarding dopaminergic neurons in the SMP. Scale bar is 20 μm.

**圖說中譯：** 三對麩胺酸能的 M4β/MBON-β2β′2a、M4β′/MBON-β′2mp 與 M6/MBON-γ5β′2a 輸出神經元支配水平蕈狀體葉的末端。(A–C) 這三型主要分別支配蕈狀體 β、β′ 或 γ 葉的末端。(A) R21D02-GAL4 在三型都表現。(B) VT1211-GAL4 標到支配 β′ 與 γ 葉的 M4β′ 與 M6。(C) R66C08-GAL4 **只**在那兩顆 M6 表現，它們主要支配 γ 葉，但也有一支投射進 β′ 末端的前段區。比例尺 50 µm。右側小圖是通過水平葉末端的放大矢狀面。卡通圖摘要每個 GAL4 涵蓋的神經元。(D) 神經元區隔標記顯示，這三型很可能透過位於葉末端內、以 DenMark 標示的樹突區接收蕈狀體神經元的輸入；它們以 Syd-1 標示的突觸前輸出區則集中在上內側原腦（SMP）與 crepine 區。比例尺 25 µm。下方：M4/6 極性的示意圖。(E) 三型的突觸前小結（綠、白箭頭）與果蠅囊泡麩胺酸轉運蛋白抗體（DVGlut，洋紅）共染。比例尺 10 µm。(F) GRASP 顯示 M4β′ 與 M6 的樹突與獎賞型多巴胺神經元在葉末端的輸出區非常接近。GRASP 的一半由 R48B04-LexA 驅動、另一半由 VT1211-GAL4 驅動；改用 R58E02-LexA 與 R66C08-GAL4 結果相似。此外兩種組合都在 SMP 看到 M4β′／M6 的輸出突觸與獎賞型多巴胺神經元**樹突**之間的 GRASP 訊號。比例尺 20 µm。

**解讀：**

- **D 格是全圖最該先看的一格，因為「誰是輸入端」整篇都靠它。** DenMark（洋紅）集中在葉末端一塊，Syd-1（綠）在上方 SMP 散成一片顆粒。**兩者幾乎不重疊**，這是「樹突在葉裡、輸出在葉外」這個論斷的全部依據。※ 兩個要注意的地方：DenMark 與 Syd-1 都是**過表現的標記蛋白**，不是內生分布；而且**放大之後，洋紅色（DenMark）同時標到上方的細胞體群與主神經突**，所以「只在水平葉末端」是論文的敘述（原文 "localized exclusively"），不是圖上看到的全部。
- **A 與 B 兩格的全腦影像上，蕈狀體以外有大量標記**（※ 從圖判讀：A 格的黑色神經突遍布整個腦、B 格下方有濃密的一團）。論文沒有討論這些細胞——**而 shi^ts1 與 ReaChR 都會作用在它們身上**。這是本頁限制 13。**[[e-vt1211]] 原先把「是否標到蕈狀體以外」記為 ？待查，本圖至少給了一個肯定的目視答案。**
- **C 格的卡通只畫了一顆 M6，但圖說寫「兩顆」**：兩顆是同一型的左右對，不是兩個亞型。本庫在 [[e-mbon-gamma5beta2a]] 記的「每半腦一顆」與此一致。
- **F 格的兩處訊號不是同一件事，而圖說把它們寫在一起。** 葉末端那一處是「M4/6 的**樹突** ↔ DAN 的**軸突**」（正向的教學訊號路線）；SMP 那一處是「M4/6 的**軸突** ↔ DAN 的**樹突**」（回饋路線）。**後者才是 [[t-mbon-dan-feedback]] 要的那一處**，而它只有 GRASP 這一個證據。
- **第六條判準（拿論文自己的材料算它沒算的量）：三個品系的涵蓋範圍構成一個嵌套系列（M6 ⊂ M4β′＋M6 ⊂ 三型），本篇在圖 2 也正好測了這三層。** 所以本篇其實具備「逐型加上去」的設計，但**沒有做跨品系的統計比較**；而嵌套設計真正缺的那一格是「只有 M4β′」——論文自己認為 M4β′ 最關鍵，卻沒有單獨取用它的品系（庫內 [[s-felsenberg-2018-memory-extinction]] 用的 R39A05 就是那一格，三年後才被用上）。

### 圖 2：阻斷三型 MBON，獎賞與嫌惡記憶的表現都受損

![Owald 2015 圖 2](../../assets/owald2015-fig2.jpg)

<small>圖片出處：Owald D et al. *Neuron* 86(2):417–427 (2015)，Figure 2。CC BY 4.0，原文授權可重製；doi: [10.1016/j.neuron.2015.03.025](https://doi.org/10.1016/j.neuron.2015.03.025)。</small>

> **原圖說（Figure 2，逐字）：** Blocking M4β/MBON-β2β′2a, M4β′/MBON-β′2mp, and M6/MBON-γ5β′2a Neurons Impairs the Expression of Appetitive and Aversive Memory Performance. (A–C) Schematic representations of the MBON neuron coverage in each GAL4 line used. R21D02 labels all M4β/MBON-β2β′2a, M4β′/MBON-β′2mp, and M6/MBON-γ5β′2a neurons. VT1211 labels M4β′/MBON-β′2mp and M6/MBON-γ5β′2a. R66C08 only labels the M6/MBON-γ5β′2a neurons. Blocking M4/6 neurons with UAS-shi^ts1 (A1, B1, and C1) significantly impairs 3 min appetitive memory performance (A1: n ≥ 10, p < 0.05; B1: n ≥ 7, p < 0.05; C1: n ≥ 13, p < 0.05). Blocking M4/6 neurons only during testing (A2, B2, and C2) significantly impairs 24 hr appetitive memory performance (A2: n ≥ 9, p < 0.05; B2: n ≥ 16, p < 0.05; C2: n ≥ 7, p < 0.05). Blocking M4/6 neurons (A3, B3, C3) significantly impairs 3 min aversive memory (A3: n ≥ 10, p < 0.05; B3: n ≥ 8, p < 0.05; C3: n ≥ 10, p < 0.05). All data are represented as the mean ± SEM. Asterisks denote p < 0.05; all statistics are one-way ANOVA followed by a Tukey's HSD post-hoc test.

**圖說中譯：** 阻斷 M4β、M4β′ 與 M6 神經元會損害獎賞與嫌惡記憶表現。(A–C) 各 GAL4 品系涵蓋的 MBON 示意圖。以 UAS-shi^ts1 阻斷 M4/6（A1、B1、C1）顯著損害 3 分鐘獎賞記憶（n ≥ 10／7／13，p < 0.05）。只在測驗期間阻斷（A2、B2、C2）顯著損害 24 小時獎賞記憶（n ≥ 9／16／7）。阻斷 M4/6（A3、B3、C3）顯著損害 3 分鐘嫌惡記憶（n ≥ 10／8／10）。資料為平均 ± SEM。星號表示 p < 0.05；統計為單因子 ANOVA 後接 Tukey HSD 事後檢定。

**解讀：**

- **最上面那排溫度流程圖是這張圖的重點，不是裝飾。** A1／B1／C1 與 A3／B3／C3 是**訓練前 30 分鐘就升到 32 °C 並維持到測驗結束**；只有 A2／B2／C2 是**訓練在 23 °C、測驗前 30 分鐘才升溫**。所以「缺陷在提取」這個結論，**只有中間那一欄支持**（本頁限制 12）。
- **A2 的阻斷組是 −0.02，也就是把 24 小時糖記憶完全抹平、甚至微微翻負。** 這是全圖最強的一格，而它同時是分離得最乾淨的一格。
- **C 欄（只關 M6）全部顯著，但幅度明顯淺。** 0.41→0.26、0.36→0.19、−0.62→−0.42（※ 從圖判讀）。**與圖 4C 的「只關 M6 不足以翻盤」是同一個方向的證據**：M6 參與，但不是全部。
- **兩組對照之間的差距有時不小。** C3 的 R66C08-GAL4 是 −0.62、UAS-shi^ts1 是 −0.68；A2 是 0.15 對 0.22。**在一個三組 ANOVA 裡，實驗組要同時低於兩組才算數，所以對照之間的落差會直接影響結論的嚴格程度**，論文沒有討論。
- **第六條判準：把九格各自換算成「剩下幾成」（阻斷組 ÷ 兩組對照的平均），順序不一致。** VT1211：10%／24%／12%；R21D02：46%／−11%／51%；R66C08：65%／50%／65%。**也就是在三種測驗裡，缺陷最深的都是 VT1211 而不是涵蓋最廣的 R21D02。** 論文只寫「同時阻斷 M4β′ 或 M4β′＋M4β 時缺陷較明顯」，把 VT1211 與 R21D02 歸成一類；但本庫算出來，這兩者之間的差距（例如 3 分鐘糖記憶的 10% 對 46%）比 R21D02 與 R66C08 之間還大。**論文沒有對這個差距提出解釋，也沒有做跨品系檢定。**

### 圖 3：β′ 樹突的氣味反應，以及訓練造成的雙向改變

![Owald 2015 圖 3](../../assets/owald2015-fig3.jpg)

<small>圖片出處：Owald D et al. *Neuron* 86(2):417–427 (2015)，Figure 3。CC BY 4.0，原文授權可重製；doi: [10.1016/j.neuron.2015.03.025](https://doi.org/10.1016/j.neuron.2015.03.025)。</small>

> **原圖說（Figure 3，逐字）：** Odor-Evoked Responses in MBON Dendrites in the β′ Lobe Are Bidirectionally Altered by Conditioning. (A) Schematic of the imaging plane and area of interest of the M4β′/MBON-β′2mp neuron. (B) Example pseudocolored traces of calcium transients measured in the MBON dendrites in the β′ lobe in a naive fly exposed to MCH or OCT, the odors used in conditioning. Scale bar is 10 μm. (C and D) Time courses of odor-evoked GCaMP responses (ΔF/F) collected at the level of the M4β′ neuron dendrites (C) (n = 18, nine animals) or presynaptic boutons (D) (n = 9, nine animals). Traces represent mean odor responses (solid line) and standard deviation (gray shading). Arrows indicate onset of odor presentation. (E and F) Blocking M4β′/MBON-β′2mp and M6/MBON-γ5β′2a neurons significantly impairs 2 hr appetitive (E) (n ≥ 16, p < 0.05) and aversive memory retrieval (F) (n ≥ 19, p < 0.05). Statistics are one-way ANOVA followed by a Tukey's HSD post-hoc test. Data shown are the mean ± SEM. (G and H) Single example traces of calcium transients evoked by trained odors recorded from MBON dendrites in the β′ lobe 1–2 hr after (G) appetitive and (H) aversive conditioning. In these examples CS+ is the MCH responses and CS− is the OCT response. Arrows indicate onset of odor presentation. (I) Difference of responses evoked by the CS+ (MCH in red, OCT in blue) and CS− following appetitive training relative to the mean transients of mock trained flies (also see Figures S6 and S7). (J) Difference of responses evoked by the CS+ (MCH in red, OCT in blue) and CS− following aversive training. Shock training shifts the curve toward a relative increase of the CS+ response, while sugar training shifts the curve in the opposite direction. Data shown are the mean ± SEM. Light gray boxes indicate the time of the odor exposure. (K and L) Bar graphs illustrate peak ± 0.5 s values of the odor response difference curves for trained and mock trained animals expressed as a percentage difference to the mean of the mock (see Experimental Procedures, Equation 2), for (K) appetitive or (L) aversive paradigms. Data are mean ± SEM; for MCH as CS+: n (appetitively trained) = 22, 11 animals, n (mock) = 19, 11 animals, p < 0.05; n (aversively trained) = 24, 13 animals, n (mock) = 19, 11 animals, p < 0.05; for OCT as CS+: n (appetitively trained) = 59, 32 animals, n (mock) = 58, 31 animals, p < 0.05; n (aversively trained) = 37, 20 animals, n (mock) = 29, 16 animals, p < 0.05; statistics are Mann-Whitney U-test.

**圖說中譯：** β′ 葉中 MBON 樹突的氣味誘發反應會被制約雙向改變。(A) 成像平面與 M4β′ 感興趣區的示意圖。(B) 天真果蠅暴露於 MCH 或 OCT（制約所用的氣味）時，β′ 葉 MBON 樹突鈣瞬變的偽彩色範例。比例尺 10 µm。(C、D) 在 M4β′ 樹突層面（C，n ＝ 18，九隻果蠅）或突觸前小結（D，n ＝ 9，九隻果蠅）收集的氣味誘發 GCaMP 反應（ΔF/F）時間歷程。曲線為平均（實線）與標準差（灰色陰影）。箭頭表示氣味開始。(E、F) 阻斷 M4β′ 與 M6 顯著損害 2 小時獎賞（E，n ≥ 16）與嫌惡（F，n ≥ 19）記憶的提取。(G、H) 獎賞（G）與嫌惡（H）制約後 1–2 小時，自 β′ 葉 MBON 樹突記錄到的、由受訓氣味誘發的單次鈣瞬變範例。這些例子中 CS+ 是 MCH 的反應、CS− 是 OCT 的反應。(I) 獎賞訓練後 CS+（MCH 紅、OCT 藍）與 CS− 誘發反應的差值，相對於假訓練果蠅的平均瞬變（另見圖 S6、S7）。(J) 嫌惡訓練後的同一差值。**電擊訓練把曲線推向 CS+ 反應的相對增加，糖訓練則把曲線推向相反方向。** 淺灰色方塊標示氣味暴露的時間。(K、L) 長條圖為受訓與假訓練動物的氣味反應差值曲線在峰值 ± 0.5 秒的值，以對假訓練平均的百分比差表示（見實驗方法，公式 2），(K) 為獎賞、(L) 為嫌惡範式。（樣本數與統計見原圖說。）

**解讀：**

- **C 格最左邊那一格是「air」，而它的峰值並不小。** 以曲線遮色片量測振幅：空氣 85 px、MCH 119–121 px、OCT 129–131 px，**也就是空氣反應約為氣味反應的七成**（※ 從圖判讀）。**論文把第二次空氣脈衝定義為「無氣味反應」，但沒有在正文裡提這個反應有多大。** 這不影響 CS+／CS− 的差值（空氣成分兩邊都有），但它說明這層細胞的反應有相當比例不是氣味專一的。
- **D 格（突觸前末梢）的振幅只有 C 格（樹突）的一半**（※ 從圖判讀，兩格共用同一支 0.3 的比例尺：MCH 62 px 對 119 px、OCT 66 px 對 131 px）。**回復速度則兩個氣味不一樣**：MCH 的半幅回復從 34 px 縮到 19 px（末梢較快），OCT 幾乎沒變（46 px 對 45 px）。論文只用這一格說明「訊號傳到釋放位點」，沒有討論振幅減半或波形差異。**而真正送給下游的是 D 格那個波形。**
- **I 與 J 兩格的縱軸是 ×10⁻²，範圍只有 ±0.04 的正規化 ΔF/F。** 兩條曲線在氣味期間（灰框 3–8 秒）明顯偏離零，氣味結束後 J 格的藍線仍停在正值、紅線反而掉到負值——**嫌惡那一格的兩個氣味在氣味結束後走向相反**，論文沒有提。
- **⚠️ K、L 兩格裡「mock」那根白柱是零，這是公式造成的，不是量出來的**（方法逐字：「by inspection of Equation 2, the average of the Peakₙ values for each mock group will be zero」）。**只有它的誤差棒是資料。** 本庫把這一條列為限制 5，因為它極易被讀成「假訓練沒有變化」這個獨立結果。
- **第六條判準：把四組的效果量與假訓練組的誤差棒並列，論文沒有做。** 本庫從圖判讀：四組的效果量分別是 −15%、−13%、＋13%、＋15%，而假訓練組的 SEM 約 ±4–5%（四格目測相近）。**也就是效果量大約是假訓練組標準誤的三倍，而不是一個勉強過關的差距**——這一點對本篇的主張是有利的，論文卻沒有把它寫出來（它只寫 p < 0.05）。
- **樣本數在同一張圖裡差了近三倍（MCH 當 CS+ 的 n ＝ 22，OCT 當 CS+ 的 n ＝ 59），論文沒有說明為什麼。** 兩組都達到 p < 0.05，所以不影響結論；但**兩者的效果量相近而樣本數差三倍**，意味著若按同一標準，MCH 那一組的資料量其實偏少。

### 圖 4：阻斷把躲避翻成趨近，活化造成躲避

![Owald 2015 圖 4](../../assets/owald2015-fig4.jpg)

<small>圖片出處：Owald D et al. *Neuron* 86(2):417–427 (2015)，Figure 4。CC BY 4.0，原文授權可重製；doi: [10.1016/j.neuron.2015.03.025](https://doi.org/10.1016/j.neuron.2015.03.025)。</small>

> **原圖說（Figure 4，逐字）：** Blocking M4/6 Neurons Mimics Appetitive Conditioning by Converting Naive Odor Avoidance into Attraction. (A) Blocking M4/6 neurons in naive flies with either R21D02 (M4β/MBON-β2β′2a, M4β′/MBON-β′2mp, and M6/MBON-γ5β′2a) or VT1211-driven (M4β′/MBON-β′2mp and M6/MBON-γ5β′2a) UAS-shi^ts1 reverses the behavioral response to 1:1,000 and 1:4,000 MCH. Robust avoidance behavior is converted into approach behavior (1:1,000: n ≥ 8, p < 0.05; 1:4,000: n ≥ 14, p < 0.05). R21D02; UAS-shi^ts1 flies showed a significant decrease in avoidance of 1:100 MCH (n = 8, p < 0.05), but VT1211; UAS-shi^ts1 flies were not significantly different from VT1211 alone (n = 8, p > 0.05). (B) Blocking M4/6 neurons in naive flies also impairs or reverses OCT avoidance (1:100: n ≥ 8, p < 0.05; 1:1,000: n ≥ 11, p < 0.05; 1:4,000: n = 8, p < 0.05 for VT1211;shi^ts1 and p > 0.05 for R21DO2;shi^ts1). (C and D) Blocking M6/MBON-γ5β′2a neurons in naive flies with R66C08-driven UAS-shi^ts1 reduces avoidance to MCH (C) (1:1,000 dilution; n ≥ 10, p < 0.05) and OCT (D) (1:1,000 dilution; n = 6, p < 0.05). Blocking the vertical α-lobe output MB-V3/MBON-α3 (n ≥ 5, p < 0.05) using G0239-GAL4 does not impair naive MCH or OCT avoidance. Blocking the MB-V2α/MBON-α2sc and MB-V2α′/MBON-α′3 vertical α- and α′-lobe outputs (n ≥ 6, p < 0.05) using NP2492-GAL4 does not impair MCH avoidance. (E) Flies avoid optogenetic activation of M4β/MBON-β2β′2a, M4β′/MBON-β′2mp, and M6/MBON-γ5β′2a neurons (n ≥ 13, p < 0.05). Data are the mean ± SEM. Asterisks denote p < 0.05; all statistics are one-way ANOVA followed by a Tukey's HSD post-hoc test.

**圖說中譯：** 阻斷 M4/6 神經元把天真的氣味躲避轉成趨近，藉此模仿獎賞制約。(A) 以 R21D02（三型）或 VT1211（兩型）驅動 UAS-shi^ts1 阻斷 M4/6，使果蠅對 1:1,000 與 1:4,000 MCH 的行為反應**反轉**：強烈的躲避轉成趨近（1:1,000：n ≥ 8；1:4,000：n ≥ 14）。R21D02; UAS-shi^ts1 果蠅對 1:100 MCH 的躲避顯著減少（n ＝ 8），但 VT1211; UAS-shi^ts1 與單獨的 VT1211 沒有顯著差異（n ＝ 8，p > 0.05）。(B) 阻斷 M4/6 也損害或反轉 OCT 的躲避（1:100：n ≥ 8；1:1,000：n ≥ 11；1:4,000：n ＝ 8，VT1211;shi^ts1 為 p < 0.05、R21DO2;shi^ts1 為 p > 0.05）。(C、D) 以 R66C08 驅動 UAS-shi^ts1 阻斷 M6 會**減少**對 MCH（C）與 OCT（D）的躲避（1:1,000 稀釋；n ≥ 10 與 n ＝ 6）。以 G0239-GAL4 阻斷垂直 α 葉的輸出 MB-V3/MBON-α3（n ≥ 5）**不**損害天真的 MCH 或 OCT 躲避。以 NP2492-GAL4 阻斷 MB-V2α/MBON-α2sc 與 MB-V2α′/MBON-α′3（n ≥ 6）**不**損害 MCH 躲避。(E) 果蠅躲避以光遺傳活化 M4β、M4β′ 與 M6（n ≥ 13）。資料為平均 ± SEM；星號表示 p < 0.05。

**解讀：**

- **E 格的縱軸跨度是 0.4，A–D 是 1.5；以像素量測，E 的 0.1 ＝ 123.5 px、A–D 的 0.5 ＝ 118 px，所以同一個數值在 E 格被放大約 5.2 倍。** 本庫從圖判讀：R21D02>ReaChR 約 **−0.194**、兩組對照 −0.019 與 −0.005。**換算到同一尺度，光遺傳造成的躲避只有天真果蠅躲 1:100 MCH（約 −0.96）的五分之一。** 方向支持「活化 M4/6 ＝ 走開」，但強度弱，而放大的軸讓它看起來像一根很長的柱子。
- **A 格 1:100 那一組的星號要讀兩次，而且要看清楚有三根對照。** 三根是 R21D02-GAL4 −0.97、**VT1211-GAL4 −0.87**、UAS-shi −0.98（※ 從圖判讀）。R21D02>shi 是 −0.92，**比它自己的對照高約 0.05，在一個跨度 1.5 的尺度上**；論文寫成「significant decrease in avoidance」，沒有提效果量。而同一格 VT1211>shi 的 −0.84 不顯著——**關鍵在 VT1211-GAL4 這根對照本身就只有 −0.87，差距不到 0.03**。所以這一格的兩個結果不是同一回事：一個是天花板下的微小差異，另一個是對照基線本來就低。
- **C 格的 R66C08>shi（MCH 1:1000）是 −0.03，幾乎正好在零線上。** 論文寫 "blunted the aversion but did not induce behavioral reversal"——**在文字上成立（沒有越過零），但把它說成「只是變弱」會低估：躲避事實上被抹平了。** 這一格正是本頁限制 11 那條矛盾的關鍵證據。
- **C、D 兩格右半邊那兩組灰柱（G0239 ＝ MBON-α3）是本篇最乾淨的陰性對照**：三根幾乎一樣高（約 −0.38 到 −0.52）。**「關掉任何一型 MBON 都會改變天真行為」被這一組排除掉了。**
- **第六條判準（拿論文自己的數字算出它沒報告的量）：把六個濃度格的「對照組躲避強度」與「阻斷造成的改變量」並列，可以看出效果依賴基線。** 本庫算出的改變量（阻斷組 − 自己的 GAL4 對照與 UAS 對照之平均，**每格註明基因型**）：MCH 1:100（R21D02）約 ＋0.06、1:1000（VT1211）約 ＋0.91、1:4000（VT1211）約 ＋0.31；OCT 1:100（VT1211）約 ＋0.58、1:1000（VT1211）約 ＋0.67、1:4000（VT1211）約 ＋0.51。**最大的改變出現在「對照組躲避中等」的那幾格，而不是躲避最強或最弱的格。** 這與作者說的天花板效應一致，但**也意味著最低濃度那一檔（對照只有 −0.25）同樣壓縮了可改變的空間**——論文只用天花板解釋了高濃度那一端。

## 相關

- 細胞與品系：[[e-mbon]]、[[e-mbon-gamma5beta2a]]、[[e-mbon-beta2mp]]、[[e-vt1211]]、[[e-r21d02-gal4]]（2026-12-04 開頁；本篇與 [[s-perisse-2016-feedforward-inhibition-toggle]] 兩篇使用）、[[e-kenyon-cell]]、[[e-r48b04-gal4]]、[[e-r58e02]]、[[e-dopaminergic-neuron]]
- 工具：[[e-shibire-ts]]、[[e-gcamp]]、[[e-grasp]]、[[e-t-maze]]、[[e-canton-s]]（本篇用它做遺傳對照的交配對象）
- 概念：[[c-valence-coding]]、[[c-kc-mbon-plasticity]]、[[c-mb-compartment]]、[[c-performance-index]]、[[c-acquisition-vs-retrieval]]、[[c-appetitive-memory]]
- 主題：[[t-mbon-to-action]]、[[t-mbon-dan-feedback]]、[[t-dopamine-to-plasticity]]、[[t-innate-learned-integration]]
- 同實驗室前後作：[[s-burke-2012-octopamine-dopamine-reward]]、[[s-perisse-2016-feedforward-inhibition-toggle]]（**本篇的正反面**：本篇量 M4/6 怎麼被學習改寫，該篇量壓在它上面的抑制者，並以「符號反轉」解釋本篇量到的「嫌惡學習讓 M4/6 反應變強」）、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-pribbenow-2022-postsynaptic-plasticity]]
- 同時期的對照：[[s-aso-2014-mbon-valence]]、[[s-aso-2014-mb-architecture]]、[[s-hige-2015-heterosynaptic-plasticity]]、[[s-cohn-2015-coordinated-neuromodulation]]
- 綜述與矛盾：[[syn-contradictions]]、[[numbers]]

## 出處

Owald, D., Felsenberg, J., Talbot, C. B., Das, G., Perisse, E., Huetteroth, W., and Waddell, S. (2015). Activity of defined mushroom body output neurons underlies learned olfactory behavior in *Drosophila*. *Neuron* 86(2), 417–427. doi: [10.1016/j.neuron.2015.03.025](https://doi.org/10.1016/j.neuron.2015.03.025)（CC BY 4.0）

本機 PDF：`papers/2015-Activity of Defined Mushroom Body Output Neurons Underlies Learned Olfactory Behavior in Drosophila.pdf`（12 頁，正文；補充資料 Figure S1–S8 與 Movie S1–S3 不在其中）
