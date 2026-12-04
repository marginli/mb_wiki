---
title: "Octopamine regulates neural circuits in the mushroom body and central complex, influencing sleep and arousal"
citation: "*iScience* 29(5): 115564 (2026). doi: 10.1016/j.isci.2026.115564 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13122709/)（CC BY 開放取用）"
created: 2026-12-04
updated: 2026-12-04
tags: [source, active, sleep-arousal]
confidence: medium
---
<!-- 本機 PDF：papers/2026-Octopamine%20regulates%20neural%20circuits%20in%20the%20mushroom%20body%20and%20central%20complex%2C%20influencing%20sleep%20and%20arousal.pdf -->

# Octopamine regulates neural circuits in the mushroom body and central complex, influencing sleep and arousal

**章魚胺調控蕈狀體與中央複合體的神經迴路，影響睡眠與激發狀態**

| 項目 | 內容 |
|---|---|
| **出處** | *iScience* 29(5): 115564 (2026). doi: 10.1016/j.isci.2026.115564 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC13122709/)（CC BY 開放取用） |
| 日期 | 收稿 2025-07-02；修訂 2025-11-04；接受 2026-03-30；**線上出版 2026-04-02**；刊期 2026-05-15。PMID 42058909 |
| 通訊作者 | Divya Sitaraman（divya.sitaraman@csueastbay.edu），加州州立大學東灣分校心理學系；同時是 lead contact。PDF 只有英文名 |
| 作者 | 共 9 人：**Martin Reyes、Yi Shen Lee（兩人標註為共同第一作者）**、Maria Muhammad Ali、Preeti Sundaramurthi、Namrata Dhungana、Amanda Nguyen、Thomas Zimmerman、Sara Capponi、Divya Sitaraman。Amanda Nguyen 的現職為猶他大學醫學院。**與本庫有關的人：致謝裡點名 Janelia 的 Gerry Rubin 提供 split-GAL4 與半驅動品系以及腦與腹神經索影像**；Rubin 是本庫 [[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-li-2020-mb-connectome]] 等多篇的作者。通訊作者 Sitaraman 本人是 [[s-aso-2014-mbon-valence]] 的共同作者 |
| 機構 | 三個掛名單位：1 加州州立大學東灣分校（Hayward, CA）心理學系；2 IBM Almaden Research Center（San Jose, CA）；3 Center for Cellular Construction（San Francisco, CA）。IBM 的兩位（Zimmerman、Capponi）負責喚醒閾值實驗的硬體與頻率測試 |
| 資料庫 | **沒有新建資料庫。** 聲明寫「本研究未產生新的程式碼」，但同一段給了兩份 MATLAB：行為分析與繪圖的指令稿「向 lead contact 索取」，送出正弦脈衝的程式存在 Zenodo（doi: 10.5281/zenodo.18471737）。⚠️ 見「單篇自身不一致」第 13 條。果蠅追蹤用的是 Janelia 的 pysolo-tools（https://github.com/cgoina/pysolo-tools），不是本篇新寫 |
| 補充資料 | 圖 **S1–S11**、表 **S1**（突觸夥伴排名，檔案為 `mmc2.xlsx`）、影片 **S1–S3**。**本庫全部未取得**：PMC 的補充檔下載通道要通過瀏覽器端的工作量證明（HTTP 回傳的是「Preparing to download…」的 HTML），Europe PMC 的 `fulltextRepo` 介面回 403／500，PMC 開放資料 S3 封包（`pmc-oa-opendata`）查無此篇。受影響最大的四項列在「五、問題與限制」 |
| 編輯／審查 | *iScience*（Cell Press）。**審查採不具名制，PDF 未列編輯或審查人姓名**（已搜 PDF 全文的 `editor`／`review`，只有 "review and editing" 的作者貢獻欄） |

> 與本庫有關的人：通訊作者 Divya Sitaraman 是 [[s-aso-2014-mbon-valence]] 的共同作者，該篇是本庫目前唯一另一篇量過睡眠的 2014 年以前來源；本篇結果節第二段直接引用該篇與同組的 Sitaraman 等 2015 當成「哪幾格蕈狀體促醒」的依據。
>
> **本篇為 Creative Commons Attribution（CC BY 4.0）開放取用**（PDF 第 1 頁頁尾：*This is an open access article under the CC BY license*）。圖片與全文可自由使用與散布，本頁仍逐圖標明出處與授權。依本庫政策，全文 PDF 不進 repo，資料表「出處」列連到 PMC 免費全文。

---

## 為什麼重要

> 本節說的是這篇論文在本知識庫裡的位置。**完全不熟果蠅腦迴路的讀者請先看「科普文」一節。** 本頁的三個標記先交代：像 [[e-kenyon-cell]] 這樣的雙中括號是指向本庫另一頁的內部連結；「※ 推論」是論文沒有明說、由本頁自行推得的內容，標的地方都會寫出依據；「？待查」是值得查證但目前沒有來源可以回答的事，標了就先不填。

**先把本頁反覆出現的八個詞固定下來。** **章魚胺（octopamine, OA）**＝昆蟲腦中一種調節性傳遞物質，功能上常被拿來與哺乳類的正腎上腺素類比。**VPM3**＝一對（左右各一顆）製造章魚胺的神經元，本篇的主角；**論文全文沒有展開 VPM 這個縮寫**，它出自本篇引用的章魚胺神經元圖譜（Busch 等 2009，本篇參考文獻 33）。**蕈狀體（mushroom body, MB）**＝果蠅腦中把氣味與好壞結果連起來的構造。**中央複合體（central complex, CX）**＝腦正中央一組與導航、方向感有關的構造，本篇只用到其中的**扇形體（fan-shaped body, FB）**，見 [[e-fan-shaped-body]]。**dFB**＝扇形體背層，長期被當成果蠅的「睡眠開關」所在。**ZT**＝授時因子時間，ZT 0 是開燈、ZT 12 是關燈，所以 ZT 0–12 是白天、ZT 12–24 是夜晚。**P(wake) 與 P(doze)**＝從不動轉成動、以及從動轉成不動的瞬時機率，用來把「睡多久」拆成「多容易醒」與「多容易睡著」兩件事。**上位實驗（epistasis）**＝同時打開上游、關掉下游，看上游的效果還在不在。

**另外十個只出現幾次、但不先講就讀不下去的詞。** **SMP／SLP／SIP**＝上內側／上外側／上中間原腦（superior medial／lateral／intermediate protocerebrum），蕈狀體上方的三片腦區，VPM3 的末梢大量落在前兩片；本篇正文寫 SMP/SLP、圖 5 圖說寫 SMP/SIP（見不一致表第 14 條）。**LD**＝12 小時亮、12 小時暗的正常光週期；**DD**＝全程黑暗；在 DD 之下沒有外界的光可以對時，所以時間改稱 **CT（circadian time, 主觀時間）**，CT 0–12 對應牠自己的「主觀白天」。**ROI**＝感興趣區（region of interest），在影像上手工畫出來、用來算螢光強度的那一塊範圍。**萼部（calyx）**是蕈狀體收氣味訊號的那一端，**腳柱（peduncle）**是把萼部與葉連起來的那一束軸突幹；本頁圖 5 說的「近腳柱處」就是指這一帶。**Tβh**＝酪胺 β 羥化酶，把酪胺轉成章魚胺的酵素，突變株做不出章魚胺但會堆積酪胺。**hΔ 神經元**＝扇形體裡跨柱連接的一類細胞（hDelta）。**AstC**＝Allatostatin C，一種神經胜肽。**pars intercerebralis**＝腦間部，果蠅分泌胰島素樣胜肽的神經內分泌中心。**無效／低效突變株（null／hypomorph）**＝基因完全不作用／只剩部分功能；本篇把七條品系一律合稱 "nulls/hypomorphs"，沒有逐條說哪一條是哪一種。**半驅動品系（hemi-driver）**＝split-GAL4 的其中一半（只有 AD 或只有 DBD），單獨不會驅動表現。

**本篇的核心主張是一句話：一對章魚胺神經元（VPM3）同時推動清醒與雄性的求偶行為，它的促醒作用需要蕈狀體裡的 γ 型 Kenyon 細胞、多巴胺神經元與特定輸出神經元，而它自己受到扇形體第 6 層神經元的抑制。**

**這對本庫有五層意義。**

第一層，**這是本庫第三篇量過睡眠的來源，也是第一篇把睡眠當成唯一讀數的來源。** 本庫 52 篇來源裡提到睡眠的只有五篇，其中實際測量過睡眠的只有兩篇（以 `grep -ril '睡眠' wiki/sources/` 逐篇清點）：[[s-aso-2014-mbon-valence]] 把睡眠當成 28 型輸出神經元活化篩選裡的一項讀數，[[s-yan-2026-pam-dpm-sleep-ltm]] 把睡眠當成「多巴胺干擾為什麼會壞掉長期記憶」的中介變數。本篇不談學習，睡眠與激發狀態本身就是題目——它落在本庫範圍的理由是**蕈狀體這一側**（本庫收「蕈狀體本身，即使不談學習」），而不是學習那一側。

第二層，**它把蕈狀體的角色從「記憶的倉庫」擴成「狀態的節點」，而且用的是本庫已經熟悉的那幾個零件。** 本篇的下游不是新細胞：γ 型 Kenyon 細胞（[[e-r14h06-gal4]]）、PAM 與 PPL1 多巴胺神經元（[[e-r58e02]]、[[e-th-gal4]]、[[e-r48b04-gal4]]）、MBON5（[[e-mbon-gamma4]]，即 γ4>γ1γ2）與 MBON11（[[e-mbon-gamma1pedc]]，即 γ1pedc>α/β）。本庫既有的頁面把這些零件寫成學習的電路；本篇用同一批驅動品系、同一批細胞，量的是睡眠。**同一個區室在兩套頁面裡做兩件事，這一點本庫先前沒有任何來源並列過。**

第三層，**它替章魚胺補上第二種角色。** 本庫既有的章魚胺證據幾乎全在獎賞那一側（[[c-octopamine-reward-signal]]）：[[s-burke-2012-octopamine-dopamine-reward]] 說章魚胺傳遞的是糖的「甜」那一份、作用在多巴胺神經元的上游；[[s-franke-2026-octopamine-tunes-dan]] 說它在幼蟲身上不是增強訊號而是調音台。本篇測的是同一種傳遞物質、同一個腦區，但行為完全不同。**兩者並不牴觸**：Burke 2012 的結論是「四類伸進蕈狀體的章魚胺神經元對糖獎賞既不充分也不必要」，其中就包含 VPM3／VPM4；本篇沒有測學習，所以兩篇沒有共同的量可以比。**要注意的是本篇討論節引了一篇說 VPM3 活化會促進糖的短期記憶、抑制長期記憶的研究（參考文獻 89，Kapoor & Waddell 2024），那是 bioRxiv 預印本，未經同儕審查。**

第四層，**它逼出本庫第一個以睡眠與激發狀態為題的研究問題群，以及三個新頁面。** `index.md` 新增 H2「睡眠與激發狀態」（tag `sleep-arousal`），[[s-yan-2026-pam-dpm-sleep-ltm]] 一併掛進去。依開頁門檻本次新開 [[c-sleep-regulation]]（三篇實際量過睡眠）、[[e-octopamine-receptor]]（本篇與 [[s-burke-2012-octopamine-dopamine-reward]]、[[s-franke-2026-octopamine-tunes-dan]] 三篇實際操作過受體）、[[e-fan-shaped-body]]（本篇與 [[s-li-2020-mb-connectome]]、[[s-frances-2026-sugar-sensor-ltm]] 三篇實際用到它）。**一篇論文撐不起一條主題線，所以本篇目前沒有 `t-` 頁，等第二篇睡眠迴路的來源出現再考慮。**

第五層，**它是本庫目前「正文與自己的圖對不上」最多的一篇。** 本頁的「單篇自身不一致」清單有 **21 條**（收錄時 14 條，驗收輪補 7 條），其中**五條**直接推翻正文的結論句（睡眠剝奪後訊號的方向、三個受體名單、P(wake) 的名單、MBON5 的敲低效果，以及「多巴胺神經元敲低四種受體全部有效」）。**這些不是跨來源矛盾**（沒有第二篇來源要選），依本庫規則標 ⚠️ 記錄、不進待裁決清單。

**接著是最需要警覺的五點，本頁其餘每一句的份量都由它們決定。**

**其一，正文說睡眠剝奪讓 VPM3 的鈣報導訊號「增加」，圖與討論都說「減少」。** 結果節寫「sleep-deprived flies 的 SMP/SLP 訊號顯著增加」，但圖 5H 的量化是剝奪組約 540、休息組約 1,000（`**`），圖 5K 的中央複合體區是 395 對 520（`*`），討論節兩處也都寫 reduced。**三對一，本頁一律採「剝奪後訊號降低」**，並把正文那一句列為第 1 條不一致。這個方向決定整個故事：訊號降低才與「促醒細胞在需要睡眠時被壓下去」一致，而升高會指向相反的恆定機制。

**其二，本篇的促醒效果幾乎全在夜間，而抑制實驗的效果幾乎全在白天。** 活化 VPM3（圖 1G、1H）：夜間睡眠由對照約 580 分鐘掉到約 150 分鐘，白天則是實驗組（`SS46630`）約 470 分鐘、空白對照約 425 分鐘——**方向還相反，而且不顯著**。抑制 VPM3（圖 2D、2E）：白天雄蠅由兩個對照的約 535／505 升到約 580 分鐘，夜間只升約 15–25 分鐘。**兩個方向的效應量差約六倍，而且落在相反的時段，論文沒有並列這兩個數字。**（※ 推論：夜間睡眠在對照已達約 580–610 分鐘／720 分鐘，接近上限，抑制實驗在夜間本來就沒有空間可以往上加。）

**其三，細胞上位實驗缺少一個對照：31 °C 下不活化 VPM3 的組。** 圖 6 的全部基因型都帶著 VPM3-LexA>dTRPA1，所謂「對照」是把下游那一半換成空白驅動品系。因此「部分抑制」只有下限（比空白對照多睡多少），沒有上限（距離「完全沒有被活化」還差多少），**論文用的「partially repressed」這個詞在圖上沒有可驗證的分母。**

**其四，八成的結果只做了雄蠅。** 圖 1 的 A、D–I 全是雄蠅，圖 3–圖 9 全是雄蠅（圖 6H–6J 的表現樣式影像是雌蠅腦，雄蠅版在未取得的圖 S9）。雌蠅只出現在圖 2 與補充圖 **S1、S3、S4、S5、S7**（S3 與 S5 都是雌雄並列，正文寫「Both male and female flies lost sleep during activation on day 2」）。作者自陳「females showed weaker and more variable sleep suppression than males, but the mechanisms underlying this sex difference could not be resolved」。

**其五，除了圖 9 的一次鈣成像，本篇沒有任何直接的生理紀錄。** 其餘全部是熱遺傳或光遺傳的操作加上行為讀數，加上一次靠轉錄累積的鈣報導（CaLexA）。作者自己把這一條列為限制的第一項：熱遺傳操作「may not reflect endogenous firing dynamics」。

---

## 論文摘要（原文與中譯）

> **SUMMARY.** Sleep is a widespread yet incompletely understood phenomenon, and animals exhibit diverse arousal states beyond the simple binary of sleep and wake. Essential behaviors such as feeding, courtship, and escape often compete with sleep, and biogenic amines—including dopamine, norepinephrine, and serotonin—help regulate these behavioral states across species. Here, we leverage the small number and well-defined connectivity of neuromodulatory neurons in *Drosophila* to investigate how specific octopamine (OA) neurons regulate sleep and arousal. We focus on a pair of OA neurons, VPM3, which project broadly to the mushroom body (MB) and central complex (CX). We find that VPM3 neurons are sexually monomorphic, required for sleep suppression and male courtship, and modulated by sleep history. In addition, the male-specific fruitless isoform in these neurons is necessary for sleep regulation. Combining connectomics with targeted genetic manipulations, we identify key inputs from the CX, MB-mediated downstream pathways, and OA receptor signaling that together reveal how OA circuits coordinate sleep and arousal states.

**中譯**（本節為忠實翻譯，非自撰內容）：

> **摘要。** 睡眠是一個普遍存在卻尚未被完全理解的現象，而動物表現出的激發狀態遠不只「睡著」與「醒著」這個簡單的二分。取食、求偶與逃脫這些必要行為常常與睡眠相互競爭，而生物胺——包括多巴胺、正腎上腺素與血清素——在各個物種身上都協助調節這些行為狀態。在這裡，我們利用果蠅調節性神經元數量少、連結明確這兩項優勢，研究特定的章魚胺（OA）神經元如何調節睡眠與激發狀態。我們聚焦在一對 OA 神經元 VPM3，它們廣泛投射到蕈狀體（MB）與中央複合體（CX）。我們發現 VPM3 神經元在兩性之間形態相同、是壓制睡眠與雄性求偶所必需的，而且會受睡眠史調節。此外，這些神經元裡雄性專一的 fruitless 異構物是睡眠調節所必需的。結合連結體學與標的式的遺傳操作，我們指認出來自 CX 的關鍵輸入、由 MB 中介的下游路徑，以及 OA 受體訊號，三者共同揭示 OA 迴路如何協調睡眠與激發狀態。

---

## 科普文

想像一棟工廠有一間廣播室，裡面只有**兩個人**——左右腦各一個。他們不生產任何東西，只負責對全廠廣播。廣播一響，正在打瞌睡的工人全醒過來；廣播停了，工人又慢慢睡回去。這篇論文做的事，就是把這兩個人找出來、確認廣播真的是他們發的、追出廣播送到哪幾個部門、再查出誰有權力叫他們閉嘴。那兩個人在果蠅腦裡叫做 **VPM3**，它們放出的訊號物質叫**章魚胺（octopamine）**——昆蟲版的「提神物質」，功能上常被拿來和人體的正腎上腺素相提並論。

**先講一件反直覺的事：果蠅會睡覺。** 果蠅不動超過五分鐘，就符合科學界對昆蟲「睡眠」的操作型定義：牠在那段時間裡對外界刺激的反應變遲鈍，被強迫不睡之後還會補眠。研究者把一隻果蠅關進一根細玻璃管，管中央有一道紅外線光束；果蠅每走過一次就擋一次光，電腦記下來。一整天下來，哪幾段時間牠完全沒擋光，就是牠睡著的時間。這套裝置簡單到有點粗糙，但它可以同時量幾百隻，而且已經用了二十多年。**果蠅睡眠研究的通用判準是「連續五分鐘以上沒有擋光」**（本庫唯一把這個門檻寫出來的來源是 [[s-aso-2014-mbon-valence]]）。**要注意本篇的方法節並沒有寫出自己用的門檻**，只說睡眠與轉換機率「依前人的方法擷取」（※ 推論：依該領域慣例應為五分鐘；已 grep 全文的 `5 min`、`five min`、`immobil`、`quiescen`，零命中）。

**難題在於：腦裡能影響睡眠的細胞太多了。** 過去的做法是一次打開**一整群**章魚胺神經元（用 `Tdc2-GAL4` 這類涵蓋全部章魚胺與酪胺神經元的工具；本篇沒有報告那一群有幾顆），果蠅確實睡得少，但這等於把整間工廠的廣播、電鈴、警報器一起按下去，說明不了是哪一個起的作用。本篇的解法是**把範圍縮到只剩兩顆細胞**。作者用一種叫 split-GAL4 的技術：把啟動基因的開關拆成兩半，分別掛在兩段不同的 DNA 調控片段後面，只有兩半同時存在的細胞才會被點亮。他們一共測了六條驅動品系，其中四條（`SS46630`、`SS46603`、`MB021B`、`MB022B`）是 split-GAL4，另兩條（`R24E06`、`R95A10`）是單一片段的一般 GAL4；最後挑出的是 **SS46630**——它只點亮 VPM3 這一對，不碰隔壁長得很像的 VPM4，也不碰腹神經索（果蠅的「脊髓」，裡面也有管睡眠的細胞，是過去許多研究講不清楚的汙染源）。

**有了這兩顆細胞，作者做了一正一反兩個實驗。** 正向：在細胞裡裝一個遇熱就打開的離子通道（dTRPA1），把溫度從 21 °C 升到 29 °C，細胞就被打開。結果果蠅**夜裡的睡眠從大約 580 分鐘掉到大約 150 分鐘**——一整夜 720 分鐘裡只睡兩個半小時。反向：裝一個會把細胞「壓住」的鉀離子通道（Kir2.1），讓細胞幾乎不能放電。結果果蠅**白天多睡了大約 50 到 75 分鐘**（兩個對照分別是 535 與 505 分鐘，實驗組約 580），而且每一段睡眠變長。**兩個方向都成立，所以這兩顆細胞不只是「能夠」推動清醒，而是日常就在推動清醒。**

**不過這裡藏著一個容易看漏的不對稱。** 打開細胞的效果幾乎全在夜裡，關掉細胞的效果幾乎全在白天，而且前者大約是後者的六倍。原因多半很簡單：果蠅本來白天就睡得多、夜裡睡得滿，夜裡的睡眠已經快到上限，再怎麼關掉促醒細胞也加不上去多少。**所以「六倍」描述的是量測的天花板，不一定是細胞本身的強弱。** 這是讀任何一篇用「睡多久」當讀數的論文時都該先問的問題。

**第二個問題是：牠是真的比較清醒，還是只是比較吵？** 一隻不停亂撞的果蠅也會被記成「沒睡」。作者的檢查是算「醒著的每一分鐘擋了幾次光」——如果果蠅只是變得過動，這個數字應該上升。結果它**沒有上升，有些品系還下降**。另一項檢查更直接：把裝了果蠅的監測器架在一個喇叭上，用音訊訊號讓整個平台以固定頻率震動，看多大的震動才叫得醒牠。被壓住 VPM3 的雄蠅，在 125、150、175 赫茲的震動下都比對照睡得更沉、被叫醒的比例更低；**只有在最強的 200 赫茲，兩組才拉近**——也就是說，震動夠大的時候誰都會醒。**這代表牠們不是「比較不想動」，而是「比較叫不醒」，也就是睡得比較深。**

**第三步，作者問這兩顆細胞只管睡眠嗎。** 他們把一隻公蠅和一隻母蠅放進一個直徑一公分的小圓盤，錄影三十分鐘，人工計算公蠅花多少時間追逐、展翅唱歌、嘗試交配。打開 VPM3 之後，這三項全部增加。**但關鍵的對照在下一格**：把同一批公蠅單獨放進小圓盤、沒有母蠅，牠們完全不展翅、不求偶，走的距離和速度也和沒打開細胞時一樣。**所以這兩顆細胞給的不是「動起來」的指令，而是「對眼前這件事提起勁」的指令——有對象才看得到效果。** 這一點和前段的「不是過動」互相呼應。

**接著是一個性別上的轉折。** 公蠅和母蠅的 VPM3 在顯微鏡下長得一模一樣，連在連結體裡排出來的突觸夥伴也幾乎相同；但打開它們的效果，公蠅明顯強過母蠅。作者的解釋落在一個叫 **fruitless** 的基因上：它有一種只在雄性身上做出來的蛋白質版本（FruM），長期被認為負責把求偶的線路「裝」進雄蠅腦裡。作者只在 VPM3 這兩顆細胞裡把 FruM 降下來，**打開細胞就不再壓制睡眠了**。換句話說，同樣兩顆細胞、同樣的開關，拿掉這個雄性專屬的零件，廣播就失效。

**第四步是追蹤廣播送到哪裡。** 這裡要先交代廣播的主要收聽單位。**蕈狀體（mushroom body）**是果蠅腦裡一對左右對稱的構造，職責是「把氣味和好壞結果連起來」——果蠅學會躲開某個氣味，改變就發生在這裡。本篇自己的引言寫它由大約兩千顆**Kenyon 細胞**組成，這些細胞的軸突併成幾束「葉」，依形狀分成 α/β、α′/β′ 與 **γ** 三型（本篇只用到 γ 型）；葉的旁邊有送來好壞訊號的**多巴胺神經元**，以及把結果讀出去、推動果蠅靠近或走開的**輸出神經元（MBON）**。本篇用到電子顯微鏡重建的全腦接線圖（連結體）去查 VPM3 把訊號送給誰，前幾名就落在這三種細胞上：γ 型 Kenyon 細胞、幾群多巴胺神經元，以及兩型輸出神經元。要驗證這些是不是真的在路徑上，作者做了一個叫**上位實驗**的操作：一邊用熱打開 VPM3，一邊用另一套遺傳開關把某一群下游細胞的輸出關掉，看 VPM3 的效果還在不在。結果關掉多巴胺神經元、關掉 γ 型 Kenyon 細胞、關掉編號 1 到 5 的輸出神經元，**都讓失眠的程度變輕**；而關掉另外兩型輸出神經元（編號 10、11）沒有效果，**雖然連結體說它們也在 VPM3 的下游**。這條分界本身就是結果：解剖上接得到，不等於功能上用得到。

**第五步問訊號怎麼被接收。** 章魚胺要起作用，下游細胞表面得有接收器（受體）。果蠅有六種章魚胺／酪胺受體，作者三種做法並用：把受體壞掉的突變株拿來量睡眠（多睡）、在全腦神經元裡把受體降下來（多睡）、以及只在蕈狀體的特定細胞型裡降（也多睡）。**最後指向 OAMB 與 Octβ2R 兩種受體，位置在 γ 型 Kenyon 細胞與多巴胺神經元上。**（要留意的是，這一組實驗的正文敘述與自己的圖對不上好幾處，本頁在「單篇自身不一致」裡逐條列出。）

**最後一步反過來問：誰管得住這兩顆細胞？** 連結體顯示 VPM3 最大的輸入來自**扇形體**第 6 層——扇形體背層在果蠅的睡眠研究裡是出了名的「睡眠開關」所在。作者用光遺傳打開那群細胞，同時用鈣感測器看 VPM3 的反應，**訊號往下掉**。所以是抑制：睡眠那一側的細胞直接壓住促醒的這一側。

**但作者在討論裡親手拆掉了最順口的那個故事。** 如果這真的只是一個蹺蹺板——促睡的扇形體往上、促醒的 VPM3 就往下——那麼缺眠的果蠅身上應該看到扇形體變強、VPM3 變弱。實際量到的是**兩邊一起變弱**：睡眠剝奪後 VPM3 的活動報導訊號下降，而其中**包含它伸進扇形體的那一段**。作者自己寫這個結果「如果這條迴路純粹是一個雙穩態的蹺蹺板，就說不通」，並猜測扇形體第 6 層裡還混著促醒的細胞，所以那一層量到的訊號不是單一來源。**換句話說，本篇確立的是「扇形體能壓住 VPM3」這一個箭頭，不是一整個閉環。**

**最後留給最容易被誤讀的一點。** 本篇**沒有**做任何學習或記憶實驗——它從頭到尾只量睡眠、求偶與爬行。文中反覆出現的 Kenyon 細胞、多巴胺神經元、MBON，在本庫其他頁面裡是學習的零件；在這一頁，它們是睡眠的零件。**同一批細胞在兩套實驗裡被點亮，不代表兩件事是同一件事。** 要把「打開 VPM3 會失眠」讀成「打開 VPM3 會改變記憶」，需要一個本篇沒有做的實驗。

---

## 專業文

### 一、概述

**主要問題。** 果蠅腦中與睡眠／激發有關的調節性神經元為數不多，但過去的操作多半以整群為單位（例如 `Tdc2-GAL4` 涵蓋全部章魚胺／酪胺神經元）。本篇問的是：**把範圍縮到單一對章魚胺神經元之後，睡眠與激發的調控長什麼樣子，它的上游與下游分別是誰。**

**重要性。** 睡眠與其他必要行為（取食、求偶、逃脫）在時間上互斥，而動物必須在兩者之間排序。本篇主張 VPM3 同時推動清醒與雄性的求偶動機，因此它不是單純的「促醒細胞」，而是一個**行為排序的節點**。

**發表當時的領域現狀（引文年份照本篇）。** 果蠅的促醒多巴胺路徑在 2012 年前後定案：本篇引言只寫「不同的多巴胺神經元打到促睡的扇形體神經元」（引 Liu 等 2012、Ueno 等 2012、Donlea 等 2014），**沒有寫幾顆**；「兩顆」出自 Liu 等 2012 的標題（*Two dopaminergic neurons signal to the dorsal fan-shaped body…*），不是本篇的敘述；Sitaraman 等 2015a、2015b 與 Driscoll 等 2021 指出蕈狀體的區室各自促睡或促醒。章魚胺促醒則早在 Crocker & Sehgal 2008、Crocker 等 2010 就已確立，但**已知的章魚胺微迴路很少**：ASM 群打到 pars intercerebralis 的胰島素樣胜肽神經元；雄性專一的 MS1 群調節「性驅力造成的睡眠喪失」（Machado 等 2017）。章魚胺神經元與蕈狀體的解剖關係來自 Busch 等 2009 的圖譜與 Selcho 2024 的回顧：OA-VPM3 與 OA-VPM4 廣泛投射到蕈狀體並與 KC、DAN、MBON 形成突觸，OA-VUMa2 則打在萼部的 KC 上。dFB 這一側同時正在被重新檢視：本篇引 **Hulse 等 2021**（參考文獻 73）指出 `23E10-GAL4` 至少涵蓋九種細胞型，引 **Jones 等 2023 與 Dissel 等 2015**（文獻 10、87）指出它在腹神經索也有表現、而腹神經索的那些細胞本身就促眠；**De 等 2023 與 Jones 等 2025**（文獻 74、75）則是因為這些不一致而回頭重新檢視 dFB 在睡眠恆定中的角色。

### 二、方法

```mermaid
flowchart TD
  A["驅動品系篩選<br/>六條 GAL4／split-GAL4<br/>VPM3：SS46630；VPM4：SS46603、MB021B、R95A10<br/>兩者皆含：MB022B、R24E06"] --> B["睡眠量測<br/>DAM2（TriKinetics）<br/>65×5 mm 玻璃管，5% 蔗糖＋1.5% 瓊脂<br/>1 分鐘一格，12:12 明暗，3–7 天"]
  B --> C["熱活化<br/>UAS-dTRPA1<br/>第 1 天 21 °C、第 2 天 29 °C、第 3 天 21 °C"]
  B --> D["慢性抑制<br/>UAS-Kir2.1，全程 21 °C"]
  D --> E["喚醒閾值<br/>喇叭平台＋加速度計<br/>ZT 4–8，60 分鐘內隨機 2 秒正弦震動共 15 分鐘<br/>125／150／175／200 Hz"]
  C --> F["求偶與單蠅爬行<br/>雙層圓盤 ⌀1 cm、每層高 2.5 mm<br/>ZT 2–8 用攝影機；ZT 12–18 用 850 nm 紅外背光、30 fps<br/>單盲人工計分"]
  G["睡眠剝奪<br/>多管渦旋器每分鐘震 6 秒、連續 12 小時<br/>離開裝置 30 分鐘內解剖"] --> H["CaLexA 活動報導<br/>24E06-GAL4>CaLexA<br/>量 SMP/SLP、CX、腹側三區的螢光強度"]
  I["連結體查詢<br/>hemibrain（VPM3 id 329566174、5813061260）<br/>FAFB／FlyWire codex、雄性 CNS<br/>依突觸數排序輸入與輸出（表 S1）"] --> J["細胞上位實驗<br/>24E06-LexA;LexAop-dTRPA1 活化 VPM3<br/>同時 X-GAL4;UAS-Shi^ts1 關掉下游<br/>第 2 天夜間 31 °C"]
  I --> K["GRASP ＋ 鈣成像<br/>23E10-LexA>CsChrimson 刺激 dFB<br/>24E06-GAL4>GCaMP6s 量 VPM3"]
  L["章魚胺受體<br/>(1) 六種受體的無效／低效突變株<br/>(2) elav-GAL4 泛神經元 RNAi（qPCR 驗效）<br/>(3) 25 條受體 CRM-GAL4 篩選＋上位<br/>(4) MB 細胞型專一 RNAi"] --> B
```

**果蠅與飼養。** 成蟲雌雄皆用，4–10 日齡，群養。飼養 21 °C 或 25 °C、50% 濕度、12:12 明暗，標準玉米粉培養基（配方與比例照 BDSC：瓊脂 0.56%、玉米粉 6.71%、不活化酵母 1.59%、大豆粉 0.92%、玉米糖漿 7%，每公升計）。**睡眠實驗另寫 3–8 日齡雄蠅**；免疫染色用 6–10 日齡。

**驅動品系的組成**（取自關鍵資源表，正文沒有列）：`SS46630`（VPM3）＝ `77F03-p65ADZp in attP40` ＋ `VT058566-ZpGdbd in attP2`；`SS46603`（VPM4）＝ `VT019391-p65ADZp` ＋ **同一個 `VT058566-ZpGdbd`**；`MB022B`（VPM3＋4）＝ `24E06-p65ADZp` ＋ `TDC2-ZpGdbd`；`MB021B`（VPM4）＝ `24E06-p65ADZp` ＋ `95A10-ZpGdbd`。對照一律是空白 split-GAL4 `w[1118];P{p65-AD.Uw}attP40;P{GAL4-DBD.Uw}attP2`（BDSC 79603），即把無增強子片段插在與實驗品系相同的染色體位置。見 [[e-split-gal4]]。

**睡眠與活動。** DAM2 系統，資料以 1 分鐘為格；總睡眠時間、P(wake)、P(doze) 與活動量依 Sitaraman 等 2024、Vecsey 等 2024、Donelson 等 2012 的方法擷取。睡眠曲線畫成每 30 分鐘的平均睡眠分鐘數。活動量的定義是**醒著的每一分鐘擋光次數**（beam counts/waking minute），與「每分鐘擋光次數」是兩個不同的量，本篇兩者都用（圖 1I 用前者，補充圖 S3G、S5 用後者）。

**喚醒閾值裝置**（IBM 兩位作者負責）。Class-D 數位擴大機（TPA3116D2）推動固定在剛性平台上的重砲級低音單體（Pyle 15″ PLPW15D）；DAM 監測器以 3D 列印的楔形座剛性固定在平台上；以三軸加速度計（WTVB01-BT50）確認平台各處震動一致。音訊由筆電產生，經 3.5 mm 線路輸入。**刺激的原始描述是「50–200 Hz 的隨機 2 秒正弦震動，60 分鐘內共 15 分鐘」，但實際比較的只有 125、150、175、200 Hz 四個頻率。**

**求偶與受性測驗。** 雙層圓盤（直徑 1 cm、每層高 2.5 mm）。白天組（ZT 2–8）用 Canon VIXIA HF R800 攝影機，29 °C 與 21 °C 各一組並含基因型對照。夜間組（ZT 12–18）在低光下轉移，以 850 nm 紅外 LED 背光、Point Grey BFS-U3-200S6M-C 單色相機、30 fps 錄影。**計分為單盲人工計分**，取追逐（following）、展翅（wing extension）、嘗試交配（attempted copulation）三項。雌蠅受性測驗的三項指標，**方法節與結果節列得不一樣**：方法節寫停頓（pausing）、產卵管外突（ovipositor extrusion）、交配（copulation）；結果節寫停頓、求偶潛伏期、產卵管外突（見不一致表第 19 條）。單蠅爬行用 Python 的 OpenCV 追蹤，輸出 XY 座標與距離（pysolo-tools）。

**睡眠剝奪與 CaLexA。** 剝奪方式為**每分鐘隨機施加 6 秒震動、連續 12 小時**（多管渦旋器＋Trikinetics 承座），離開裝置 30 分鐘內解剖。CaLexA 的原理：鈣活化鈣調磷酸酶，使 NFAT 去磷酸化，mLexA-VP16-NFAT 得以進核並經 LexAop 驅動 GFP（Masuyama 等 2012）。量化方式為在手繪 ROI 內對多張切片的螢光加總，**比較組之間的切片數、切片厚度與 ROI 尺寸相同**，並扣除 ROI 旁的背景。

**免疫組織化學與共軛焦。** 2% 多聚甲醛室溫固定 1 小時；0.05% PBST 洗三次各 10 分鐘；5% 正常山羊血清阻斷 2 小時或 4 °C 過夜；一抗 4 °C 兩天，二抗 4 °C 兩天；SlowFade Gold 封片。一抗為兔多株 anti-GFP（Invitrogen）與鼠 anti-nc82（DSHB）；二抗為山羊 Alexa 488 anti-rabbit（1:800）與 Alexa 568（1:400）。**稀釋倍數在同一段裡出現兩組（anti-GFP 1:1000 兩處一致；nc82 寫 1:30 又寫 1:50），顯微鏡型號也出現兩種（Leica SP8 與 Leica TCS SP5）**，見「單篇自身不一致」第 10、11 條。物鏡 40×/1.3 NA 或 20×/0.7 NA，z 步距 1–3 µm，八位元影像，Fiji 做最大強度投影。每條品系的代表影像由 5–7 個解剖樣本中選出。

**離體鈣成像。** 腦在 AHL 液中解剖並置於灌流槽（PC-H, Siskiyou）。AHL 配方：5 mM HEPES pH 7.2、70 mM NaCl、20 mM KCl、1.5 mM CaCl₂、20 mM MgCl₂、19 mM NaHCO₃、5 mM 海藻糖、115 mM 蔗糖。Olympus BX51W、40× 水浸物鏡；GCaMP6s 以 470 nm LED 激發，CsChrimson 以 633 nm LED 刺激，ORCA FLASH 4.0 V2 CMOS 相機擷取。ΔF/F ＝ (Ft − Fo)/Fo，**Fo 定義為紅光刺激前 10 幀的背景扣除後平均**。至少 5 個獨立腦製備。

**RNA 與統計。** qRT-PCR 驗證 Octβ2R 與 Oamb 的 RNAi 效率：三組獨立的 30 顆頭，QIAgen RNeasy 抽 RNA，iScript 反轉錄，cDNA 稀釋到 300 ng/µL，內參 *rpl32*，BioRad CFX96，95 °C 30 秒後 40 循環（95 °C 15 秒／60 °C 30 秒），ΔΔCq 法。統計：兩組常態用雙尾未配對 t 檢定，兩組非常態用 Mann–Whitney U；多組常態用單因子或雙因子 ANOVA 加 Tukey 事後檢定，多組非常態用 Kruskal–Wallis 加 Dunn 事後檢定。**軟體在關鍵資源表寫 GraphPad Prism 6、在量化一節寫 GraphPad Prism 8。**

### 三、結果

#### 3.1 六條驅動品系裡只有一條只標到 VPM3

本篇測了六條涵蓋 VPM3／VPM4 的驅動品系，搭配 `UAS-dTRPA1` 在 29 °C 活化（圖 1A、1D–1F）。**六條之中五條在第 2 天顯著降低睡眠**（相對 21 °C 的基線），夜間的壓制比日間強（圖 1G、1H）。VPM4 專一的品系只造成輕微的睡眠壓制，而且 `R95A10` 與 `MB021B` 在腹神經索有表現，解釋上受汙染；作者因此另做了一條沒有腹神經索表現的 VPM4 品系 `SS46603`，效果同樣輕微。**`SS46630` 是唯一一條既不含腹神經索表現、也不含 VPM4 的 VPM3 專一品系**，它造成最強的夜間睡眠壓制與活化後的補眠。

雌蠅（圖 S1，本庫未取得）只有夜間睡眠輕微下降、活化後沒有補眠，醒著每分鐘的擋光次數與對照無異。作者以 GFP 比較 `SS46630` 在兩性的表現樣式，在光學顯微鏡層級「相同或無法分辨」（圖 S2）；再查雌雄連結體資料集，前幾名的輸入／輸出與突觸數也「大致相同」（表 S1）。**解剖學的描述是：VPM3 是單一對 Tdc2⁺ 神經元，自前腹外側的食道區投射到 SMP 與 SLP，在 γ 葉、上原腦與扇形體（含 FB6 與其他 CX 神經元）有廣泛支配。**

#### 3.2 夜間的睡眠壓制在不同環境條件下都成立

作者改動光照與溫度條件重測兩套（本頁已回數：圖 S3 一套、圖 S4／S5 一套）。第一套（圖 S3）是夜間活化：第 1 天 LD 21 °C、第 2 天 LD 21/29 °C、第 3 天 LD 21 °C；雌雄在第 2 天夜間（ZT 12–24）都失眠，第 3 天白天（ZT 0–12）都補眠，雄蠅的失眠較強。第二套（圖 S4、S5）把第 2 天改成**全暗（DD）＋29 °C**，用來排除光遮蔽效應；在 DD 的第 2 天，雌雄在 CT 0–12 都失眠，CT 12–24 的壓制雄蠅強於雌蠅；第 3 天 DD 21 °C 時兩性都比其中一個對照睡得少、**沒有顯著補眠**。活動量在各基因型之間沒有差異，但在不同環境條件之間有差異。**跨條件的共通點是夜間（或主觀夜）的睡眠壓制。**

#### 3.3 抑制 VPM3 增加白天睡眠與片段長度，並降低喚醒

以 `UAS-Kir2.1`（[[e-kir2-1]]）慢性抑制 VPM3（圖 2A–2H）。**白天睡眠增加、白天的平均睡眠片段變長，夜間的效果小得多。** 轉換機率（圖 S6）：兩性的 P(wake) 都下降；P(doze) 在雄蠅不變、在雌蠅下降。每分鐘擋光次數在各組之間無差異。

喚醒閾值（圖 2I–2K）在 ZT 4–8 施測，此時兩種基因型都相對安靜。**雄蠅在 125、150、175 Hz 三個頻率睡得比對照多、被喚醒的比例低；在 200 Hz 兩組的差距縮小**（圖 2I 的 200 Hz 仍標 `*`，圖 2K 的雄性實驗組在 200 Hz 也仍標 `*`，所以「縮小」不等於「消失」）。雌蠅在低頻就比較容易被叫醒，而在 200 Hz 兩組都被叫醒（圖 2J、2K 的雌性在 200 Hz 標 `ns`）。

#### 3.4 活化 VPM3 提高求偶，但在沒有對象時不改變爬行

作者先挖了一份公開資料集（Robie 等 2017 的 Fly Bowl，量化 2,204 條 GAL4 品系）：`R24E06` 活化後在雌雄混群中增加雄蠅的展翅、嘗試交配、觸碰與追逐，雌蠅無顯著效果。接著用 VPM3 專一的 `SS46630` 在 ZT 2–8 活化（圖 3A–3D），**總求偶時間、追逐、展翅、嘗試交配四項全部顯著增加**。

**關鍵對照在圖 3E–3G**：同樣的操作、沒有雌蠅在場時，雄蠅完全沒有展翅或求偶行為，爬行距離與速度也不變。夜間（ZT 12–18）重做並加入基因型與溫度對照（圖 3H–3K）：各基因型的求偶在夜間本來就比較高；`SS46630>dTRPA1` 在 29 °C 的展翅、追逐、嘗試交配都高於自己的 21 °C。**溫度本身不會造成求偶**：`dTRPA1/+` 的展翅與追逐反而是 21 °C 高於 29 °C，`SS46630/+` 沒有溫度依賴的差異。雌蠅的受性（圖 S7）在活化後不變。

作者自陳兩點保留：**求偶增加不必然解釋睡眠喪失**，而且求偶與睡眠用的是不同的競技場與條件，不能直接比較。

#### 3.5 睡眠壓制需要 FruM

在 VPM3 同時表現 `dTRPA1` 與 `FruM-RNAi`，並加一組 `UAS-GFP` 控制 UAS 稀釋（圖 4）。**第 2 天夜間的睡眠壓制在 `VPM3>dTRPA1;FruM-RNAi` 中被逆轉，回到與未被活化的基因型對照相當；`VPM3>dTRPA1;GFP` 則與 `VPM3>dTRPA1` 無異**（圖 4F）。第 3 天的補眠在各基因型之間不同；作者把這歸因於遺傳背景：本圖的 `UAS-dTRPA1(II)` 在 *w1118* 背景，圖 1 與圖 3 用的則是回交過（*w+*）的品系。

**圖 4B 的熱圖給了可驗算的數字。** 第 2 天減第 1 天的夜間（ZT 12–24）睡眠變化（分鐘）：`VPM3 dTRPA1` −306.8、`VPM3 dTRPA1;GFP` −336、`VPM3 dTRPA1;Fru-IR` −125.5、`VPM3 Fru-IR` −50.13、`VPM3 GFP` −40.15、`Empty dTRPA1` −132、`Empty dTRPA1;Fru-IR` −154.1。**本頁推算：兩個空白對照本身就掉了 132 與 154 分鐘（平均 −143.1），所以 VPM3 活化獨有的夜間睡眠損失約 164 分鐘（−306.8 −(−143.1)），只有論文凸顯的 307 分鐘的一半多一點；而 FruM-RNAi 組的 −125.5 已經比兩個空白對照掉得更少，因此在這個尺度上是完全救回，不是部分救回。** 論文沒有做這個扣除。

#### 3.6 睡眠剝奪改變 VPM3 的活動報導——方向在正文與圖之間相反

以 `24E06-GAL4>CaLexA` 比較剝奪與未剝奪（圖 5）。行為上先確認剝奪有效：圖 5B 的睡眠喪失，剝奪組約 −445 分鐘、對照組約 −30 分鐘（`***`）。

**影像的量化結果是：剝奪組的訊號較低。** 圖 5H（SMP/SLP，近腳柱處）剝奪約 540、休息約 1,000（`**`）；圖 5K（CX 區）剝奪約 395、休息約 520（`*`）；圖 5N（腹側食道區）剝奪約 315、休息約 435（`ns`）。**但結果節的文字寫的是「significantly increased signal in the SMP/SLP region … in sleep-deprived flies」**，與自己的三張圖相反；討論節兩處（「reduced VPM activity」「VPM3>CaLexA activity is reduced in sleep deprived flies」）則與圖一致。本頁採圖與討論的方向。

由於 `24E06-GAL4` 同時標到 VPM3 與 VPM4，作者改用 `SS46630` 驅動 CaLexA，**訊號微弱或偵測不到**，推測是驅動強度較低。作者因此承認「無法排除 VPM4 的參與」，只能說睡眠需求調節的是「VPM 神經元在中央腦區的活動」。**本頁補一句：這表示圖 5 全部的影像結果在細胞層級的歸屬是 VPM3＋VPM4，而不是 VPM3。** 兩者在 SMP/SLP 與蕈狀體葉重疊，只有 VPM3 投射到扇形體。

#### 3.7 下游：蕈狀體的三類節點

連結體（hemibrain、FAFB/FlyWire codex、雄性 CNS）依突觸數排序（表 S1、圖 6A、6B）。**雌雄資料集的前幾名輸出都包含兩型 MBON、數類 KC 與數群多巴胺神經元；最強的輸入來自背側與腹側的扇形體神經元。** 作者另以 GRASP 測試 dFB 與 OA-VPM3 之間有沒有直接接觸，重組的 GFP 落在**扇形體第 6 層**（影片 S3）。⚠️ **dFB 那一半用的是哪一套二元系統，論文自己寫了兩種**：結果節寫 `23E10-GAL4`，圖 9A 的圖面與圖說都寫 `23E10-LexA`（見不一致表第 18 條）；本頁在圖 9 一節依圖面寫 LexA。

上位實驗（圖 6C–6G）：`24E06-LexA;LexAop-dTRPA1` 活化 VPM3，同時以 `X-GAL4;UAS-Shi^ts1` 關掉候選下游；第 1 天 21 °C，第 2 天夜間升到 31 °C（白天仍 21 °C）。結果：

- **多巴胺神經元**（`48B04` n=99、`15A04` n=83、`58E02` n=134、`TH` n=147、`Ddc` n=58）五條全部部分壓抑了 VPM3 造成的失眠（圖 6F 的 `***` 橫槓涵蓋五欄）。
- **Kenyon 細胞**：`35B12`（n=109）與 `14H06`（n=138）有效，`19B03`（n=32）無效（`ns`）。
- **MBON**：`MB011B`（n=67）與 `MB298B`（n=48）有效；`MB112C`（n=50）與 `MB078C`（n=32）無效。正文寫的是「inhibition of MBON 11 (γ1pedc>α/β) and MBON 10 (β′1) … did not rescue nighttime sleep」，而圖 6 圖說列的是品系名 `MB112C` 與 `MB078C`；**論文沒有把品系名對到 MBON 編號**，這個對應是本頁依庫內 [[e-mb112c]] 的記載推得的（※ 推論）。重點不變：這兩型依電顯資料同樣是 VPM3 的下游，**卻救不回夜間睡眠**。
- 對照：**名稱在論文三處各不相同**——圖 6D／6F 的 x 軸印 `pBD` 與 `Sp-G4`（兩條都是空驅動品系），結果節正文寫 "empty split-GAL4 (sp-GAL4)/empty GAL4 (pBD) as control"，而圖說寫 "empty-split Gal4 (n = 180) and w1118 (n = 55)"（見不一致表第 17 條）。本頁採圖說的 n 值（180 與 55），兩組在 31 °C 的夜間睡眠約 205 與 222 分鐘（`ns`）。

**本頁補兩點論文沒有算的。** 第一，圖 6D（第 1 天 21 °C）上**沒有任何顯著性標記**，所以各基因型的基線是否可比，圖上看不出來（各組中位數落在約 590–630 分鐘）。第二，**圖 6 沒有「31 °C 但不活化 VPM3」的組**，所以「部分壓抑」沒有上限參照。若硬以第 1 天 21 °C 的約 610 分鐘當分母，`TH-GAL4` 這一組救回的比例約 (410−205)/(610−205) ≈ **51%**（※ 推論；第 1 天與第 2 天溫度不同，這個分母只是粗略參照，不是論文的設計）。

#### 3.8 章魚胺受體：四套實驗、三種做法

**第一套：受體 GAL4 篩選（圖 S10）。** 作者取 Watanabe 等 2017 為四個章魚胺受體基因建立的順式調控模組（CRM）GAL4 系列，從中選 25 條表現較稀疏、腹神經索表現少的品系，以 `dTRPA1` 在 21 °C 與 29 °C 篩睡眠。21 °C 無差異；29 °C 有數條睡眠增加或減少。**三條活化後睡眠增加、七條活化後睡眠減少；接著作者寫「選了八條促醒的」做上位實驗**（⚠️ 7 與 8，見第 7 條）。上位的結果是三條品系（`R21B06`、`R50A06`、`R19G08`）抑制了 VPM3 造成的夜間睡眠壓制：前兩條在 KC 有侷限的表現，第三條在扇形體各層有表現。作者自陳 `R19G08` 與 `R50A06` 的表現範圍遠超出 KC 與 dFB，因此不用於後續的活化實驗。**另外點名 `R48B04`（圖 6 用來標 PAM 的品系）本身就含 OAMB 的 CRM，出自同一批 34 條品系的收集。**

**第二套：受體突變株（圖 7A–7F）。** 六個基因、七條品系：`Oct-TyrR`(38558)、`Oamb`(84555)、`Octα2R`(18659)、`Octβ1R-1`(18589)、`Octβ1R-2`(84554)、`Octβ2R`(18896)、`Octβ3R`(43050)，對照 *w1118*。**正文寫「Oamb、Octβ1R、Octβ2R 突變株睡眠增加，主要在白天」，但圖 7A 標星的是 Octβ1R-2（`*`）、Octα2R（`***`）、Octβ2R（`***`）、OAMB（`***`），圖 7C（白天）標星的只有 Octα2R、Octβ2R、OAMB。** 正文完全沒有提到 Octα2R，而 Octβ1R 的兩條品系只有一條在 24 小時尺度上勉強顯著。見第 2 條。

**本頁從圖算出論文沒有算的一件事。** 圖 7A 的 24 小時睡眠：*w1118* 約 965 分鐘、Octβ2R 約 1,230 分鐘（多約 265 分鐘）；圖 7C 白天：約 362 對 660（多約 298 分鐘）；圖 7D 夜間：各組都在 580–620 分鐘之間，只有 Octα2R 標 `*` 且是**下降**。**也就是說，24 小時的增量全部、甚至超過全部，來自白天；而夜間睡眠在對照就已經是 720 分鐘裡的約 610 分鐘，幾乎沒有往上的空間。** 論文寫「primarily during daytime」，但沒有指出夜間本來就接近飽和——**這決定了「白天專一」該被讀成機制還是讀成天花板效應。**

轉換機率（圖 7E、7F）：P(doze) 在 Octβ2R 與 OAMB 升高（兩者 `***`）；P(wake) 在 Octα2R 與 Octβ2R 下降（兩者 `***`）。**正文寫「在這些品系（指 Oamb 與 Octβ2R）P(wake) 相對對照與其他突變株下降」，但圖 7F 的 OAMB 沒有標記。** 見第 3 條。

**第三套：在受體突變背景下活化 VPM（圖 7G–7J）。** 以 `24E06-GAL4>dTRPA1` 在 Oamb 與 Octβ2R 的**雜合**無效背景中活化。第 1 天（21 °C）三組都約 950 分鐘、無標記；第 2 天（29 °C）對照約 480、OAMB 約 555（`**`）、Octβ2R 約 650（`***`）；睡眠變化（第 2 天減第 1 天）分別約 −550、−330、−270（兩者 `***`）。**本頁計算：救回的比例約 40%（OAMB）與 51%（Octβ2R）。** 以 `SS46630` 做 VPM3 專一活化、在 Octβ2R 背景中也部分救回（圖 S11）。

**第四套：RNAi（圖 8）。** 泛神經元 `elav-GAL4` 敲低（圖 8A）：OAMB 的兩條 RNAi 一條 `***` 一條 `ns`；Octβ1R 兩條 `***`／`**`；Octβ2R 兩條 `**`／`***`；Octβ3R 與 Oct-TyrR 全部 `ns`。接著把會增加睡眠的 RNAi 打到蕈狀體的細胞型上：γ KC（`14H06-GAL4`）、多巴胺神經元（`TH;58E02`）、MBON5（`MB298B`），對照為空白 GAL4。

**這裡是本篇正文與圖落差最大的一處。** 正文寫「In MBON5, knockdown of Octβ2R, Octβ3R, and Oamb increased sleep. Similar effects were observed in KCs. In DANs, knockdown of all four receptors … increased sleep」。但圖 8E–8H 的顯著性括號是：`Octβ1-IR` 只有 DANs（`***`）；`Octβ2-IR` 兩條 RNAi 各自是 DANs＋γKC（`***`）；`Oamb` 是 DANs＋γKC（`***`）；`Octβ3-IR` **只有 γKC（`**`）**。**MBON5（紅）在四張圖裡一次都沒有被標記，DANs 在 Octβ3-IR 那張也沒有。** 見第 4、5 條。

#### 3.9 扇形體第 6 層抑制 VPM3

連結體顯示 VPM3 最強的輸入來自扇形體神經元。**作者在結果節寫 hemibrain 的 FB6A 與 FB6C 是主要的互惠夥伴與輸入；討論節寫以雌性全腦（FAFB）連結體看，互惠連結特別多的是 FB6A 與 FB6D。** 兩處用的是不同的資料集，但論文沒有說明為什麼夥伴清單不同（第 9 條）。

功能測試（圖 9A–9D）：`23E10-LexA>CsChrimson` 刺激 dFB，`24E06-GAL4>GCaMP6s` 量 VPM3 在 FB6 層的投射。**紅光刺激使基礎鈣螢光下降**：實驗組的 ΔF/Fo 最低點約 −15.8%，對照組（缺 `23E10-LexA`，因此沒有 CsChrimson）約 +3.8%，Mann–Whitney U，p ＝ 0.014，n ＝ 8 個腦。GRASP 另在 FB 層確認接觸（圖 9A、影片 S3）。**作者據此認為 dFB 抑制 OA-VPM3。**

### 四、討論

**論文的五條主張與本頁的評價。**

**主張一：VPM3 是促醒細胞，而且編碼睡眠驅力。** 證據是三面合一——活化失眠、抑制多睡、睡眠剝奪改變活動報導。**強度中等。** 前兩面的操作方向相反、結果互補，是強的設計；第三面的 CaLexA 是轉錄累積的間接讀數，時間解析度以小時計，而且細胞歸屬是 VPM3＋VPM4。作者自己在討論裡寫「CaLexA-mediated GFP levels show reduced VPM activity」——用的是 VPM，不是 VPM3。

**主張二：廣群操作會蓋掉次群的專一功能。** 作者對比自己的結果與 Seidner 等 2015：`Tdc2-GAL4` 廣活化促醒但壓制補眠，而單對目標的活化在促醒之外還看得到補眠。**這是本篇最乾淨的一條論證**，因為兩種操作的讀數相同、差別只在範圍。

**主張三：VPM3 經由多個蕈狀體節點促醒，而且需要 OAMB 與 Octβ2R。** 作者引了**五條**把章魚胺受體放在蕈狀體（或其輸入）裡的學習結果（OAMB 在 KC 救回學習；α/β KC 的章魚胺訊號是嫌惡嗅覺學習所需；**投射神經元上的章魚胺訊號參與欲求嗅覺學習**；Octβ2R 在 PPL1 調節甜味學習的負向多巴胺訊號；α′/β′ KC 抑制 Octβ2R 損害抗麻醉記憶；引參考文獻 62、79、80、81），主張同一套受體在睡眠裡再用一次。**證據強度不均：受體那一半有四套獨立實驗互相支持，而「位置在 MBON5」這一條在圖上沒有顯著標記。**

**主張四：多節點是為了提供冗餘，讓整個蕈狀體網路可以被有效重設。** 作者引參考文獻 82（Wu 等）：以 Brp-GFP 量活性區，γ1 區室的 OA-VPM3/4 突觸前成分密度特別高，而且這種區室間的異質性在 *Tβh* 無效株與 Octβ2R 敲低時消失，在睡眠剝奪的果蠅身上也消失。**作者認為這與本篇「剝奪後 VPM3 輸出下降」一致。** 這條是本篇與圖 5 方向判讀最直接相關的外部證據——它只與「下降」相容。

**主張五：FB6 與 VPM3 之間不是單純的雙穩態切換。** 如果是嚴格的 flip-flop，剝奪時促睡的 FB6 應該變強、促醒的 VPM3 變弱；但本篇看到的是**連 FB 的投射訊號也一起下降**。作者的解釋是 FB6 層裡還有促醒的切線神經元與 hΔ 神經元，所以同一層的訊號不是單一來源。**本頁的評價：這是一個誠實的否定，但它也等於承認 `24E06` 與 `23E10` 這兩條品系都標到不只一種細胞，整個上游迴路的正負號還沒有被單一細胞型的紀錄確認。**

### 五、問題與限制

1. **（論文自陳）大多數實驗依賴熱遺傳活化或抑制，可能不反映內源的放電動態。** 這一條對本篇格外重要，因為溫度本身就會改變睡眠：圖 4B 的空白對照在第 2 天夜間自己就掉了 132–154 分鐘。
2. **（論文自陳）睡眠與激發的表型受溫度與光照條件影響，可能遮蔽細微的迴路效應。** 作者因此做了 DD 的版本（圖 S4），但 DD 版本的第 3 天**沒有顯著補眠**，與 LD 版本不同。
3. **（論文自陳）雌蠅的睡眠壓制較弱且變異較大，本篇的方法無法解析這個性別差異的機制。**
4. **（論文自陳）連結體只給出候選的突觸夥伴，結構上的預測需要功能驗證。** 本篇只對 FB6→VPM3 這一條做了功能驗證（圖 9）；下游的 KC、DAN、MBON 全部靠行為上位實驗，沒有任何突觸層級的生理紀錄。
5. **（論文自陳）受體突變與 RNAi 都可能受多效性與代償訊號干擾。**
6. **上位實驗缺少「不活化 VPM3 的高溫對照」**（見 3.7）。因此「partially repressed」沒有可驗算的分母。
7. **下游驅動品系的範圍遠大於目標細胞型。** `TH-GAL4` 與 `Ddc-GAL4` 涵蓋全腦大部分的多巴胺（與血清素）神經元，`48B04` 另含 OAMB 的 CRM（作者自己指出），`35B12`、`19B03`、`14H06` 的 KC 涵蓋範圍本篇沒有量化。**五條多巴胺品系全部有效，這個「全部」本身就提示操作範圍太寬，而不是五條各自指向同一個機制。**
8. **補充資料全部未取得，四項因此無法核對**：(a) 表 S1 的突觸數排名——本篇所有「前幾名輸入／輸出」的敘述都靠它，本頁無法登記任何突觸數；(b) 圖 S10 的 25 條受體品系篩選圖——「三條增加、七條減少」與「選了八條」的矛盾無法從圖上判定；(c) 圖 S2 的雌雄表現樣式比較；(d) 圖 S9 的雄蠅下游品系表現樣式（正文明說圖 6H–6J 是雌蠅腦）。
9. **ΔF/Fo 的「min」沒有定義。** 圖 9D 的縱軸是 "ΔF/Fo min (%)"，但方法節只定義了 ΔF/F ＝ (Ft − Fo)/Fo，沒有說明 min 是整段刺激期的最小值、還是某個時窗的平均。**若是逐腦取最小值，這個統計量對雜訊敏感且系統性偏負**；而對照組的值是 +3.8%——要讀懂這個矛盾得先補上一個前提：ΔF/F₀ 是**相對基線的變化量**，基線本身被定為 0，所以軌跡可以在 0 上下擺盪；一段有雜訊的軌跡幾乎不可能最小值為正，除非那個「min」其實是某個時窗的平均。這與「最小值」的字面意思不合（`？待查`）。
10. **GRASP 的陽性只代表膜接觸，不代表功能性突觸。** 本篇用的是 CD4-spGFP 版本（非活性依賴），見 [[e-grasp]] 的陷阱欄。
11. **（本頁稽核，論文沒有處理）本篇的核心結論句在正文與自己的圖之間有四處方向或名單不符，而且全部落在「哪一個受體、哪一種細胞、哪一個方向」這類會被下游引用的句子上。** 詳見下一節。

### 六、未來

**論文自陳的方向。** 需要在自然行為中做活體生理紀錄；需要進一步追蹤連結 VPM3 活動到睡眠與情境依賴激發的上下游迴路。作者另外指出 FB6 神經元會釋放 AstC、部分次群共同釋放麩胺酸與乙醯膽鹼（參考文獻 88，*eLife* 14:RP104764），這些傳遞物質與胜肽如何調節 VPM3 的興奮性是下一步。作者也點名 VPM3 與促進求偶、壓制睡眠的 fruitless 陽性 P1 神經元之間目前**沒有直接的連結證據**，但 VPM3 在食道下區與側角的廣泛投射暗示它可能參與求偶相關線索的感覺處理。

**本庫關注的後續。** 這篇留下的開口，庫內目前沒有任何一頁能接手。**最直接的一個是：本篇反覆使用的 γ 葉區室、MBON5（γ4>γ1γ2）、MBON11（γ1pedc>α/β）與 PAM、PPL1，在本庫其他頁面裡全部是學習的零件**（[[t-dopamine-to-plasticity]]、[[t-mbon-to-action]]、[[t-mbon-dan-feedback]]）。同一個 γ1 區室，在 [[s-perisse-2016-feedforward-inhibition-toggle]] 是前饋抑制的來源、在 [[s-huang-2024-dopamine-memory-dynamics]] 是長期記憶的閘門、在本篇則是章魚胺突觸密度最高、而且密度會因睡眠剝奪而改變的區室（本篇引參考文獻 82）。**沒有任何一篇來源在同一批果蠅身上同時量過這個區室的睡眠角色與學習角色**（空缺，已登記）。第二個開口是章魚胺受體：[[e-octopamine-receptor]] 的「庫內的用法」表現在有三篇，三篇指向三套不同的受體—細胞配對（Burke 2012：OAMB 在 PAM、Octβ2R 在 PPL1；Franke 2026：Octβ3R 在幼蟲 pPAM；本篇：OAMB 與 Octβ2R 在 γ KC 與 DAN），**而沒有任何一對被兩篇獨立驗證過。**

**尚未被回答的。** VPM3 的促醒作用與它的促求偶作用是同一條下游，還是兩條？本篇的圖 3E–3G 顯示沒有對象時不改變爬行，所以求偶那一條需要感覺輸入；但睡眠那一條是不是也需要，本篇沒有測。另一個是：`SS46630` 驅動 CaLexA 訊號太弱，所以**圖 5 的全部活動報導資料在細胞層級都是 VPM3＋VPM4**，作者自己改用 VPM 這個寫法。**唯一可以歸給 VPM3 的活動資料是圖 9 的鈣成像**——它的 ROI 畫在扇形體第 6 層，而本篇自己寫「只有 VPM3 投射到扇形體」，所以那一格在解剖上是 VPM3 專一的。換句話說，本篇量到 VPM3 本身活動的，只有離體腦裡被 dFB 刺激的那八個樣本。

---

## 圖

本節九張主圖全部重製（本篇共九張主圖，與論文一致）。**本篇為 CC BY 4.0，圖片可自由使用與散布，仍逐圖標明出處與授權。** 圖上判讀的數值一律標「約」，誤差約 ±5%（縱軸為分鐘者約 ±15 分鐘）。

### 圖 1：六條驅動品系的活化篩選

![Figure 1：活化 OA-VPM 神經元促進清醒與激發](../../assets/reyes2026-fig1.jpg)

<small>圖片出處：Reyes M, Lee YS, Muhammad Ali M, et al. *iScience* 29(5):115564 (2026)，Figure 1。© 2026 The Author(s)，CC BY 4.0 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13122709/)。</small>

> **原圖說（Figure 1. Activation of OA-VPM neurons promotes wakefulness and arousal）：** (A) Sleep profiles of SS46630 (VPM3, red)>UAS-dTRPA1, SS46603 (VPM4, blue)>UAS-dTRPA1, MB022B (VPM3 and 4, gray)>UAS-dTRPA1, and pBD (empty split-GAL4, black)>UAS-dTRPA1. Sleep amount plotted in 30-min bins and profile represents 3 days, 12 h light and 12 h dark condition (day 1: 21, day 2: 29°C (activation) and day 3: 21). (B and C) Whole-mount brain immunostaining of SS46603 (VPM4)>UAS-mCD8-GFP and SS46630 (VPM3)>UAS-mCD8-GFP flies with anti-GFP (green) and anti-Bruchpilot (BRP, nc82, magenta) antibody staining. Maximal intensity projection of the central brain is shown. Scale bars, 100 μm. (D–F) Sleep duration on days 1, 2, and 3 of flies expressing dTRPA1 in broad and specific VPM3 drivers: SS46630 (n = 47), MB022B (n = 48), R24E06 (n = 72), VPM4 drivers: SS46603 (n = 46), MB021B (n = 47), R95A10 (n = 44), and genotypic controls (empty-split>UAS-dTrpA1 [n = 62] and UAS-dTRPA1/+ [n = 47]). (G, H) Sleep duration during daytime and nighttime on day 2 (activation) of the tested genotypes. (I) Activity or number of beam counts/waking minute on day 2 (activation) is shown for the tested genotypes. For (D)–(I), mean ± SEM is shown and comparisons are made using Kruskal-Wallis test followed by Dunn's multiple comparisons test. (A) and (D)–(I) show male flies. For this and all subsequent figures, statistical significances are indicated as *p < 0.05; **p < 0.01; ***p < 0.001; ns, not significant.

**圖說中譯：** (A) 四條品系驅動 `UAS-dTRPA1` 的睡眠曲線：`SS46630`（VPM3，紅）、`SS46603`（VPM4，藍）、`MB022B`（VPM3 與 4，灰）、`pBD`（空白 split-GAL4，黑）。睡眠量以 30 分鐘為格，三天 12 小時明／12 小時暗（第 1 天 21、第 2 天 29 °C 活化、第 3 天 21）。(B、C) `SS46603`(VPM4) 與 `SS46630`(VPM3) 驅動 `UAS-mCD8-GFP` 的全腦免疫染色，anti-GFP（綠）與 anti-Bruchpilot（BRP, nc82，洋紅）。中央腦的最大強度投影。比例尺 100 µm。(D–F) 第 1、2、3 天的睡眠時間：VPM3 側 `SS46630`(n=47)、`MB022B`(n=48)、`R24E06`(n=72)；VPM4 側 `SS46603`(n=46)、`MB021B`(n=47)、`R95A10`(n=44)；基因型對照 empty-split>UAS-dTrpA1 (n=62) 與 UAS-dTRPA1/+ (n=47)。(G、H) 第 2 天（活化）白天與夜間的睡眠時間。(I) 第 2 天醒著每分鐘的擋光次數。(D)–(I) 為平均 ± SEM，Kruskal–Wallis 加 Dunn 多重比較。(A) 與 (D)–(I) 為雄蠅。本圖與後續所有圖的顯著性標記：*p < 0.05；**p < 0.01；***p < 0.001；ns 為不顯著。

**解讀：**

**這張圖真正該看的是 G 與 H 的對照，而不是 E 的總量。** 第 2 天的**白天**睡眠（G）裡，六條品系只有 `R24E06` 顯著下降（約 310 對對照約 425 分鐘）；VPM3 專一的 `SS46630` 約 470 分鐘，標 `ns`。第 2 天的**夜間**睡眠（H）裡，六條全部顯著，`SS46630` 約 150 分鐘、`MB022B` 約 150、`R24E06` 約 240，對照約 580／480。**所以 VPM3 專一品系的睡眠壓制 100% 落在夜間；而唯一在白天也有效的 `R24E06` 正好是涵蓋範圍最廣（含 VPM4 與稀疏的腹神經索表現）的那一條。** 論文把六條一起寫成「促醒」，沒有指出時段輪廓隨涵蓋範圍而變。

**E 圖的顯著性標記與正文的「五條／六條」對不上第二層。** 正文寫「六條之中五條顯著降低第 2 天的睡眠」，而 E 圖（第 2 天總睡眠）的標記是：對照兩組之間 `ns`；`R24E06`／`MB022B`／`SS46630` 一組 `***`；`R95A10` `***`、`MB021B` `*`；**`SS46603` 標 `ns`**。五顯著一不顯著，與正文的「五條」相符——但在 H 圖（夜間）裡 `SS46603` 又標了 `*`。**兩張圖對同一條品系給出不同的結論，差別在量的是總睡眠還是夜間睡眠，而正文只寫了一個數字。**

**I 圖排除了一個常見的誤讀，而且方向值得注意。** 活動量（醒著每分鐘的擋光次數）在 `R24E06`（`**`）與 `SS46603`（`*`）顯著**下降**，其餘不顯著。**睡得少而活動量不升反降，所以失眠不是過動的副產品**——這是作者自己寫的論證，而圖支持它。

**D、E、F 三張的縱軸完全相同**（刻度 0／500／1000、軸長一致），所以三天可以直接並排比較；第 2 天 `R24E06` 組有大量點落到 300 以下，是資料本身，不是軸的壓縮。

**B、C 兩格的用途與 D–I 不同，容易被當成同一套實驗。** 它們是表現樣式的代表影像（每條品系自 5–7 個解剖樣本中選一），不是定量資料；而且比例尺 100 µm 之下，VPM3 與 VPM4 的差別在這個放大倍率上並不明顯——**真正支持「SS46630 不含 VPM4、不含腹神經索」的影像在未取得的圖 S2**。

### 圖 2：抑制 VPM3 增加白天睡眠、片段長度與睡眠深度

![Figure 2：抑制 OA-VPM3 增加白天睡眠與片段長度](../../assets/reyes2026-fig2.jpg)

<small>圖片出處：Reyes M, Lee YS, Muhammad Ali M, et al. *iScience* 29(5):115564 (2026)，Figure 2。© 2026 The Author(s)，CC BY 4.0 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13122709/)。</small>

> **原圖說（Figure 2. Inhibition of OA-VPM3 neurons increases daytime sleep and bout duration）：** (A and B) Sleep plots (mean) of male and female flies expressing Kir2.1 in VPM3 neurons (SS46630) and controls. (C–E) Total sleep (24 h), daytime (ZT 0–12) and nighttime (ZT 12–24) sleep duration of male and female flies of the genotype SS46630>UAS-Kir2.1, Kir2.1/+, and SS46630/+. (F–H) Mean Bout duration (24 h, daytime ZT 0–12 and nighttime ZT 12–24) duration of male and female flies of the genotype SS46630>UAS-Kir2.1, Kir2.1/+, and SS46630/+. (I and J) Males and female flies SS46630/UAS-Kir2.1 and SS46630/+ were subjected to mechanical stimulation/vibrations at random intervals (totaling 15 min during 60 min recording period). Graphs indicate sleep duration during 60-min interval at different frequencies. (K) Proportion of male and female flies (SS46630/UAS-Kir2.1 and SS46630/+) aroused at the four frequencies. Comparisons were made between experimental and control flies for specific frequencies and trendline indicates proportion of flies aroused at different frequencies. For (C)–(G), mean ± SEM is shown, and comparisons are made using Kruskal-Wallis test followed by Dunn's multiple comparisons test. For (J) and (K), comparisons are made using Mann-Whitney U test. Control (SS46630/+ and Kir2.1/+) groups were compared with SS46630/dTRPA1. Number of flies ranged 51–113 for male and female flies.

**圖說中譯：** (A、B) 在 VPM3（`SS46630`）表現 Kir2.1 的雄蠅與雌蠅及對照的睡眠曲線（平均）。(C–E) `SS46630>UAS-Kir2.1`、`Kir2.1/+`、`SS46630/+` 三種基因型雌雄的 24 小時、白天（ZT 0–12）、夜間（ZT 12–24）總睡眠。(F–H) 同三種基因型的平均睡眠片段長度（24 小時、白天、夜間）。(I、J) 雄蠅與雌蠅（`SS46630/UAS-Kir2.1` 與 `SS46630/+`）接受隨機間隔的機械震動（60 分鐘錄製期內共 15 分鐘），圖示不同頻率下 60 分鐘區間的睡眠時間。(K) 四個頻率下被喚醒的雄蠅與雌蠅比例；比較在特定頻率下的實驗組與對照組之間進行，趨勢線表示不同頻率下被喚醒的比例。(C)–(G) 為平均 ± SEM，Kruskal–Wallis 加 Dunn 多重比較。(J) 與 (K) 用 Mann–Whitney U 檢定。對照組（`SS46630/+` 與 `Kir2.1/+`）與 `SS46630/dTRPA1` 比較。果蠅隻數在 51–113 之間。

**解讀：**

**這張圖最重要的一格是 K，而它是全篇唯一不以「睡多久」為讀數的睡眠量測。** 前面所有結果都在問「睡了幾分鐘」，K 問的是「多大的震動叫得醒牠」。被抑制 VPM3 的雄蠅（紫線）在 125、150、175 Hz 的喚醒比例明顯低於對照（藍線），到 200 Hz 兩線才靠近。**這把「睡得多」升級成「睡得深」**——兩者在只有擋光資料時是分不開的。

**圖說與正文、與圖自己有一處對不上，而且方向相反。** 圖說末句寫「對照組（`SS46630/+` 與 `Kir2.1/+`）與 **`SS46630/dTRPA1`** 比較」，但本圖從頭到尾沒有 `dTRPA1`，實驗組是 `SS46630/Kir2.1`。**這是圖說沿用上一張圖的措辭，不是另一組實驗**（※ 推論，依據是 C–H 的 x 軸標籤只有三種基因型，其中沒有 `dTRPA1`）。

**C–E 三張的量級值得單獨看。** 白天（D）雄蠅實驗組約 580 分鐘、兩對照約 535 與 505（分別 `*`、`***`）；雌蠅實驗組約 505、兩對照約 380 與 390（皆 `***`）。夜間（E）雄蠅約 605 對 590／580（兩個 `*`），雌蠅對 `Kir/+` 是 `ns`。**雌蠅在白天的增幅（約 120 分鐘）比雄蠅（約 50–75 分鐘）大得多**，與活化實驗裡「雄蠅效果強」的方向相反；論文沒有並列這兩個方向。（※ 推論：雌蠅白天的基線睡眠本來就低約 150 分鐘，所以可往上的空間比雄蠅大。）

**F–H 揭露了一件 C–E 看不到的事：夜間的片段長度完全沒有改變。** H 圖四個比較全部 `ns`。**所以夜間那幾十分鐘的增量是靠更多段、不是更長段來的**；而白天（G）雄蠅的片段長度顯著增加。片段長度與總量在這裡解離，是「白天的效應是真的、夜間的效應是邊際的」這個判斷的依據。

**視覺陷阱：I 與 J 的縱軸上限是 60 分鐘，而大量資料點就貼在 60 這條線上。** 60 分鐘等於整個記錄期都在睡，也就是**天花板**。在這種分布下，平均值的差異會被壓縮，而組間的真正差別主要表現在「有多少隻貼在天花板」——這正是 K 圖（比例）比 I、J（平均）更有資訊量的原因。

### 圖 3：活化 VPM3 提高求偶，而且需要對象

![Figure 3：OA-VPM3 活化促進情境依賴的激發](../../assets/reyes2026-fig3.jpg)

<small>圖片出處：Reyes M, Lee YS, Muhammad Ali M, et al. *iScience* 29(5):115564 (2026)，Figure 3。© 2026 The Author(s)，CC BY 4.0 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13122709/)。</small>

> **原圖說（Figure 3. OA-VPM3 activation promotes context-dependent arousal during daytime (ZT2-8) and nighttime (ZT 12–18)）：** (A) Total courtship duration (SS46630>UAS-dTRPA1) during a 30-min recording period (ZT 2–8) at 21°C (blue) and 29°C (red). (B) Total following duration … (C) Total wing extension duration … (D) Total attempted copulation duration (SS46630>UAS-dTRPA1) during a 30-min recording (ZT 2–8) period at 21°C (blue) and 29°C (red). Two conditions were compared using unpaired t test (Mann-Whitney U test). (E) Velocity vs. time trace of single flies (SS46630>UAS-dTRPA1) during a 30-min recording period at 21°C (blue) and 29°C (red). (F and G) Average distance traveled (SS46630>UAS-dTRPA1) and velocity during a 30-min recording period at 21°C (blue) and 29°C (red). (H–K) Courtship duration and individual metrics (wing extension, following and attempted copulation) of SS46630>UAS-dTRPA1, UAS-dTRPA1/+, and SS46630/+ during a 30-min recording period (between ZT 12–18) at 21°C (blue) and 29°C (red). For each genotype, two conditions were compared using unpaired t test (Mann-Whitney U test). Number of flies ranged from 24 to 48 for male and female flies.

**圖說中譯：** (A) 30 分鐘錄製期（ZT 2–8）內 `SS46630>UAS-dTRPA1` 的總求偶時間，21 °C（藍）與 29 °C（紅）。(B) 總追逐時間。(C) 總展翅時間。(D) 總嘗試交配時間。兩種條件以未配對 t 檢定（Mann–Whitney U 檢定）比較。(E) 單蠅在 30 分鐘內的速度對時間軌跡，21 °C（藍）與 29 °C（紅）。(F、G) 30 分鐘內的平均移動距離與速度。(H–K) ZT 12–18 的 30 分鐘錄製期內，`SS46630>UAS-dTRPA1`、`UAS-dTRPA1/+`、`SS46630/+` 的求偶時間與各別指標（展翅、追逐、嘗試交配），21 °C（藍）與 29 °C（紅）。每個基因型比較兩種條件，未配對 t 檢定（Mann–Whitney U 檢定）。果蠅隻數在 24–48 之間。

**解讀：**

**最容易讀錯的是 H–K 裡 `dTRPA1/+` 那一欄的星號——它標的是下降，不是上升。** 在 H（總求偶）、I（追逐）、J（展翅）三格，`dTRPA1/+ (29)` 都標了 `*`，而這一欄的點幾乎全壓在 0；對應的 `dTRPA1/+ (21)` 反而有可觀的求偶。**也就是說，升溫本身讓這條對照品系的求偶變少。** 正文寫得很清楚（"dTRPA1/+ males showed greater wing extension and following at 21°C than 29°C"），但圖上的星號與實驗組 `SS46630>dTRPA1 (29)` 的 `***` 長得一模一樣，**同一個符號在同一張圖裡指向相反的方向**。這一點足以讓快速掃圖的讀者得到完全相反的印象。

**F 與 G 是這張圖的承重牆，而它們沒有任何顯著性標記。** 「沒有對象時爬行不變」這個陰性結果，是「VPM3 給的是動機而不是運動指令」這整句話的唯一依據。**論文沒有報告這兩格的 P 值，也沒有做任何等價性檢定或檢定力分析**（已 grep 全文的 `power`、`equivalen`、`effect size`，零命中；全文唯一與樣本數有關的三處是圖 7 圖說「Sample size ranged from 57 to 64 flies」、圖 8 圖說「Sample sizes ranged from 28 to 64 per genotype」，以及量化一節「Sample sizes … are reported in the corresponding figures and figure legends」——**論文從頭到尾沒有交代樣本數是怎麼決定的**）。以 F 圖目測，兩組的散布幾乎完全重疊、離群值分布相似，陰性結果看起來穩健，但**這仍然是一個沒有被統計檢驗的陰性結論**。

**E 圖的資訊量比它佔的版面小。** 它畫的是單蠅的速度對時間，兩條線在整個 30 分鐘裡交錯重疊，且兩條都呈現相同的衰減（從約 2 mm/s 降到約 0.7 mm/s，應是適應環境）。橫軸只有數字（120 到 1800）、**沒有軸名與單位**（※ 推論為秒，依方法節的 30 分鐘錄製 ＝ 1800 秒）。

**A–D 四格的 21 °C 組幾乎全部貼在 0。** D 格（嘗試交配）的 21 °C 組所有點都在 0。**這表示這四格的檢定實際上是在比「有」與「無」，不是比程度**；在這種分布下 Mann–Whitney U 幾乎必然顯著，效應量的意義要靠 29 °C 組的絕對值來看（總求偶約 170 秒／1800 秒 ≈ 9.4% 的時間，本頁計算）。

**圖說寫「unpaired t test (Mann-Whitney U test)」，把參數與無母數檢定並列在同一個括號裡**，無法判定實際用的是哪一個（⚠️ 見不一致第 14 條）。

### 圖 4：睡眠壓制需要雄性專一的 FruM

![Figure 4：OA-VPM3 的睡眠調節依賴 FruM](../../assets/reyes2026-fig4.jpg)

<small>圖片出處：Reyes M, Lee YS, Muhammad Ali M, et al. *iScience* 29(5):115564 (2026)，Figure 4。© 2026 The Author(s)，CC BY 4.0 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13122709/)。</small>

> **原圖說（Figure 4. Sleep regulation by OA-VPM3 is FruM dependent）：** (A) Sleep profile of flies (SS46630(VPM3)>dTRPA1, SS46630>dTRPA1; GFP and SS46630>dTRPA1, FruMIR). (B) Heatmap showing change in sleep (means) during daytime (ZT 0–12) and nighttime (ZT 12–24) for day 2-day 1 and day 3-day 1. (C and D) Sleep duration on day 1 (daytime and nighttime) for indicated genotypes with empty-split or SS46630 (VPM3 driver) expressing UAS-dTRPA1 (II), UAS-FruIR (III), UAS-GFP(III), or combinations (UAS-dTRPA1; UAS-GFP and UAS-dTRPA1; UAS-FruIR). (E and F) Sleep duration on day 2 … (G and H) Sleep duration on day 3 … In (B)–(H), means ± SEM is shown and groups were compared using one-way ANOVA (Kruskal-Wallis test) followed by pairwise comparisons with SS46630>dTRPA1 (Dunn's post hoc correction). … All genotypes were compared with SS46630>UdTRPA1 and number of flies ranged from 63 to 110.

**圖說中譯：** (A) 三種基因型的睡眠曲線（`SS46630(VPM3)>dTRPA1`、`SS46630>dTRPA1;GFP`、`SS46630>dTRPA1,FruM-IR`）。(B) 熱圖顯示白天（ZT 0–12）與夜間（ZT 12–24）的睡眠變化平均值，分別為第 2 天減第 1 天、第 3 天減第 1 天。(C、D) 第 1 天白天與夜間的睡眠時間；基因型為空白 split 或 `SS46630` 驅動 `UAS-dTRPA1(II)`、`UAS-FruIR(III)`、`UAS-GFP(III)` 或其組合。(E、F) 第 2 天。(G、H) 第 3 天。(B)–(H) 為平均 ± SEM，單因子 ANOVA（Kruskal–Wallis）後與 `SS46630>dTRPA1` 做成對比較（Dunn 事後校正）。所有基因型都與 `SS46630>UdTRPA1` 比較，果蠅隻數 63–110。

**解讀：**

**B 圖是本篇唯一一處把數字直接印在圖上的地方，所以它是全篇最可驗算的一格。** 第 2 天減第 1 天的夜間值（分鐘）：`VPM3 Fru-IR` −50.13、`VPM3 GFP` −40.15、`VPM3 dTRPA1` −306.8、`VPM3 dTRPA1 Fru-IR` −125.5、`VPM3 dTRPA1 GFP` −336、`Empty dTRPA1` −132、`Empty dTRPA1 Fru-IR` −154.1。**拿這七個數字做論文沒有做的扣除**：兩個空白對照平均 −143.1，所以 VPM3 活化獨有的夜間損失約 **164 分鐘**，而不是 307；`dTRPA1;Fru-IR` 的 −125.5 **比空白對照掉得還少**，所以 FruM 敲低之後剩下的是純粹的溫度效應。**這個扣除把「部分救回」改寫成「完全救回」，方向與論文一致、量級不同。**

**同一張熱圖還藏著一個論文沒有解釋的反向結果：`VPM3 dTRPA1;GFP`（−336）比 `VPM3 dTRPA1`（−306.8）掉得更多。** 這一組的用途是控制 UAS 稀釋（多一個 UAS 元件會分掉 GAL4），預期應該是效果**變弱**。實際上更強。論文把兩者的差異歸到夜間的時間分布（原文：`VPM3>dTRPA1` 主要在 ZT 12–18 掉，`VPM3>dTRPA1;GFP` 則整個 ZT 12–24 都在掉，並說 ZT 18–24 的差異「或可解釋補眠的差異」），**但沒有解釋為什麼多一個 UAS 元件反而掉得更多**，F 圖對這一對也只標 `ns`。

**C 圖揭露一個基線問題，而它會影響 E–H 的解讀。** 第 1 天（全部 21 °C，沒有任何活化）白天睡眠裡，`VPM3 GFP` 就已經顯著高於 `VPM3 dTRPA1`（`***`）。**也就是說，這一批基因型在活化之前就不等價**；圖說說明所有比較都以 `SS46630>dTRPA1` 為基準，所以第 2 天的差異有一部分是第 1 天就有的。論文沒有做基線校正，而 B 圖的差值熱圖正好是校正過的版本——**兩種呈現方式放在同一張圖裡，結論要以 B 為準。**

**D 圖的夜間基線也有同樣的問題，而且方向相反**：第 1 天夜間 `VPM3 GFP` 約 535，顯著**低於** `VPM3 dTRPA1` 的約 625（`***`）。同一條基因型在白天偏高、在夜間偏低。

**顏色標尺的陷阱：B 圖上下兩張熱圖用的是不同的色階範圍**（上張約 −300 至 +100，下張約 −150 至 +50）。兩張並列時相同的顏色代表不同的分鐘數，**不能靠顏色跨張比較**。

### 圖 5：睡眠剝奪降低 VPM 的鈣報導訊號

![Figure 5：睡眠剝奪改變 VPM 神經元在中央腦區的活動](../../assets/reyes2026-fig5.jpg)

<small>圖片出處：Reyes M, Lee YS, Muhammad Ali M, et al. *iScience* 29(5):115564 (2026)，Figure 5。© 2026 The Author(s)，CC BY 4.0 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13122709/)。</small>

> **原圖說（Figure 5. Sleep deprivation alters activity of VPM neurons in central brain regions）：** (A) Cumulative sleep amount in minutes observed 12 h during deprivation and 24-h recovery period (dashed line). Rested flies (solid lines) represent flies that were not deprived and monitored in parallel for the 36-h duration. pBD and 24E06-Gal4 flies expressing CalexA are shown in blue and red, respectively. (B) Quantification of sleep lost (in minutes). Data represent 24E06-CalexA flies that were deprived (sleep deprived) and non-deprived controls (rested). Statistical comparisons are made by Mann-Whitney U test. (C) EM-based skeleton reconstruction of OA-VPM3 neurons, projections, and innervated brain regions (adapted from https://codex.flywire.ai/). (D and E) Whole-mount brain immunostaining of 24E06-GAL4>CalexA flies (sleep-replete controls (B) and sleep-deprived controls (C)) with anti-GFP (green) and anti-Bruchpilot (BRP, nc82, magenta) staining. … (F and G) … (sleep-replete controls (E) and sleep-deprived controls (F)). … Arrow indicates region around the peduncle to highlight SMP/SIP projections of OA-VPM3 neurons. (H) Quantification of CaLexA (fluorescence intensity) in the SMP/SIP region in flies (sleep-replete and sleep-deprived). … (I and J) … CX region are shown. … Arrows indicate dorsal and ventral projections of FB. (K) Quantification of CaLexA (fluorescence intensity) in the CX region … (L and M) … CX region is shown. … Asterisks indicate VPM cell bodies and es indicates esophagus. (N) Quantification of CaLexA (fluorescence intensity) in the ventral region (sleep-replete and sleep-deprived). Scale bars, 20 μm. Data included 8–10 male fly brains.

**圖說中譯：** (A) 剝奪期 12 小時與其後 24 小時恢復期（虛線）的累積睡眠變化（分鐘）。實線的 rested 組是未被剝奪、並行監測 36 小時的果蠅。`pBD` 與 `24E06-GAL4` 驅動 CaLexA 的果蠅分別為藍與紅。(B) 睡眠喪失量（分鐘）的量化：`24E06-CaLexA` 被剝奪組與未剝奪對照組，Mann–Whitney U 檢定。(C) OA-VPM3 神經元、投射與所支配腦區的電顯骨架重建（取自 https://codex.flywire.ai/）。(D、E) `24E06-GAL4>CaLexA` 的全腦免疫染色，anti-GFP（綠）與 anti-Bruchpilot（洋紅）。(F、G) 同上，GFP 訊號以偽色呈現；箭頭指出腳柱周圍、凸顯 OA-VPM3 的 SMP/SIP 投射的區域。(H) SMP/SIP 區 CaLexA 螢光強度的量化。(I、J) 中央複合體區；箭頭指出扇形體的背側與腹側投射。(K) 中央複合體區的量化。(L、M) 中央複合體區；星號標出 VPM 細胞體，es 為食道。(N) 腹側區的量化。比例尺 20 µm。資料包含 8–10 個雄蠅腦。

**解讀：**

**這張圖是本頁最重要的一張，因為它與正文的結論句方向相反。** H 圖（SMP/SLP 或 SMP/SIP，圖說與正文用詞不一）：剝奪組（SD）約 540、休息組（Rested）約 1,000，標 `**`。K 圖（CX）：約 395 對 520，標 `*`。N 圖（腹側）：約 315 對 435，標 `ns`。**三張圖一致指向「剝奪後訊號降低」，而結果節寫的是「增加」。** 討論節兩處與圖一致。F／G 與 I／J 的偽色影像也以肉眼可見的方式支持圖的方向（Rested 的分支清晰可辨、SD 幾乎只剩背景）。

**圖說的分格字母整段錯置，而且與圖上的標籤順序相反。** 圖說寫「(D and E) … (sleep-replete controls **(B)** and sleep-deprived controls **(C)**)」、「(F and G) … (sleep-replete controls **(E)**, and sleep-deprived controls **(F)**)」。但圖上 D 標 "Sleep-deprived"、E 標 "Rested"、F 標 "Sleep-deprived"、G 標 "Rested"。**括號裡的字母既不對應該格，順序也相反。** 這是會讓讀者把兩組影像看反的錯誤，而且它正好出現在方向已經與正文相反的那一組資料上。

**n 對不上。** 圖說寫「Data included 8–10 male fly brains」，但 H 圖每組約 20 個資料點（K 與 N 約 17–20）。**※ 推論：若每個腦取左右兩側各一個 ROI，8–10 個腦可得 16–20 個測量值，數目對得上；但論文沒有說明 ROI 是逐側取還是逐腦取，也沒有處理同一腦兩側的非獨立性。** 這會影響檢定的自由度。

**A 圖揭示了一個在正文裡看不到的事實：恢復期的補眠非常有限。** 剝奪組（虛線）在 12 小時內累積掉到約 −480 分鐘，而在其後 24 小時只回補到約 −330，**24 小時只補回約 150 分鐘、約 31%**（本頁計算）。論文正文把重點放在剝奪有效（B 圖），沒有討論補眠的幅度。

**C 圖是全篇唯一的解剖總覽，但它與功能資料不是同一個資料來源。** 它來自 FlyWire 的 codex（雌性全腦），而 H、K、N 的影像是雄蠅腦。**連結體與功能影像的性別不同，論文沒有標註這一點**（※ 推論：codex.flywire.ai 的底層資料集 FAFB 是雌性，見 [[e-fafb]]、[[e-flywire]]）。

**最後一件論文自己說了、但很容易被略過的事：這張圖量的不是 VPM3。** `24E06-GAL4` 同時標到 VPM3 與 VPM4；作者試過用 VPM3 專一的 `SS46630` 驅動 CaLexA，訊號弱到偵測不到。**所以圖 5 的全部量化在細胞層級都是 VPM3＋VPM4。**

### 圖 6：下游——蕈狀體三類節點的細胞上位實驗

![Figure 6：OA-VPM3 造成的激發由蕈狀體內調節睡眠的神經元中介](../../assets/reyes2026-fig6.jpg)

<small>圖片出處：Reyes M, Lee YS, Muhammad Ali M, et al. *iScience* 29(5):115564 (2026)，Figure 6。© 2026 The Author(s)，CC BY 4.0 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13122709/)。</small>

> **原圖說（Figure 6. OA-VPM3-dependent arousal is mediated by sleep regulating neurons within MB）：** (A) Schematic of MB KC bodies are represented gray and blue circles depending on the projection lobe. KCs dendrites extend within the calyx and axons project to form α/β, α'/β', and γ lobes. PAM and PPL1 dopamine neurons (DANs) extensively innervate the lobes. MBONs transmit signals from the MBs to various other brain regions. (B) OA-VPM3 (hemibrain id: 329566174, 5813061260) output represented as a starburst pattern from hemibrain connectome shows extensive downstream signaling via γ lobes, PAM-DANs, and specific MBONs. (C) Experimental strategy to study neuronal pairs by simultaneously activating VPM3 neurons (24E06-LexA; LexAop-dTRPA1) and silencing potential downstream neurons (X-Gal4; UAS-Shits1). (D) Nighttime sleep duration (day 1, baseline at 21) of flies expressing 24E06-LexA; LexAop-dTRPA1 and X-Gal4; UAS-Shits1. X-Gal4 includes DANs (48B04 n = 99, 15A04 n = 83, 58E02 n = 134, TH n = 147, and Ddc n = 58), KCs (14H06 n = 138, 19B03 n = 32, and 35B12 n = 109) and MBONs (MB078C n = 32, MB112C n = 50, MB298B n = 48, and MB011B n = 67). Controls include empty-split Gal4 (n = 180) and w1118 (n = 55). (E) Sleep profile of selected lines showing daytime and nighttime sleep at 21. (F) Nighttime sleep duration (day 2, 31) … (G) Sleep profile … (H–J) Whole-mount brain immunostaining of DANs (H), KCs (I), and MBONs (J) expressing 10X-UAS-mCD8-GFP flies … Maximal intensity projection of the central brain was made from original z stack files obtained from https://flweb.janelia.org/cgi-bin. In (D) and (F), mean is shown, and comparisons are made using Kruskal-Wallis test followed by Dunn's multiple comparisons test.

**圖說中譯：** (A) 蕈狀體示意圖：KC 細胞體依投射的葉以灰色與藍色圓圈表示；KC 樹突伸入萼部，軸突形成 α/β、α′/β′ 與 γ 葉。PAM 與 PPL1 多巴胺神經元（DAN）廣泛支配各葉。MBON 把訊號由蕈狀體送往其他腦區。(B) OA-VPM3（hemibrain 編號 329566174、5813061260）的輸出以放射狀圖呈現，顯示經由 γ 葉、PAM-DAN 與特定 MBON 的廣泛下游訊號。(C) 實驗策略：同時活化 VPM3（`24E06-LexA; LexAop-dTRPA1`）並以 `X-Gal4; UAS-Shi^ts1` 使潛在下游神經元靜默。(D) 第 1 天（21 °C 基線）的夜間睡眠時間。X-Gal4 包含 DAN（`48B04` n=99、`15A04` n=83、`58E02` n=134、`TH` n=147、`Ddc` n=58）、KC（`14H06` n=138、`19B03` n=32、`35B12` n=109）與 MBON（`MB078C` n=32、`MB112C` n=50、`MB298B` n=48、`MB011B` n=67）。對照為空白 split-GAL4（n=180）與 *w1118*（n=55）。(E) 選定品系在 21 °C 的日夜睡眠曲線。(F) 第 2 天（31 °C）的夜間睡眠時間。(G) 睡眠曲線。(H–J) DAN、KC、MBON 表現 `10X-UAS-mCD8-GFP` 的全腦免疫染色；中央腦最大強度投影取自 https://flweb.janelia.org/cgi-bin 的原始 z 堆疊。(D) 與 (F) 顯示平均值，Kruskal–Wallis 加 Dunn 多重比較。

**解讀：**

**F 圖的分組方式本身就是結果：四條顯著性橫槓把十二條品系切成「有效」與「無效」兩類，而分界線不是解剖上的分類。** 有效：五條 DAN 全部、KC 的 `35B12` 與 `14H06`、MBON 的 `MB011B` 與 `MB298B`。無效：KC 的 `19B03`、MBON 的 `MB112C` 與 `MB078C`。**正文把無效的兩條 MBON 對應到 MBON11（γ1pedc>α/β）與 MBON10（β′1），並指出它們依電顯同樣是 VPM3 的下游——「解剖上接得到但功能上救不回」這一句，是這張圖最有價值的產出**，因為它是本篇少數可以反過來限制連結體推論的地方。

**但這條分界的可信度受制於一個缺失的對照。** 全部十二條實驗品系與兩條對照都帶著 `24E06-LexA;LexAop-dTRPA1`，所以 31 °C 時 VPM3 一律被活化。**圖上沒有任何一組是「31 °C 但 VPM3 沒有被活化」**，因此「部分壓抑」的分母不存在。若以 D 圖（21 °C）的約 610 分鐘當粗略參照，`TH` 這一組救回的比例約 51%（※ 推論，見 3.7）。

**D 圖沒有任何顯著性標記，這一點會被誤讀成「基線相同」。** 圖說只說它是第 1 天的基線，沒有說做過檢定。從圖上看，`pBD` 的分布明顯比其他組寬（有相當多點落在 400–500），而各組中位數落在約 590–630。**「基線沒有差異」這句話在本篇沒有被陳述、也沒有被檢定；本頁不替它下結論。**

**五條多巴胺品系全部有效，這本身是一個警訊而不是一個強結果。** `TH-GAL4`（[[e-th-gal4]]）與 `Ddc-GAL4` 涵蓋全腦大部分的多巴胺神經元（Ddc 另含血清素神經元），`48B04`、`58E02`、`15A04` 是 PAM 的廣驅動品系，`48B04` 還含 OAMB 的順式調控模組（作者自己指出）。**在這個涵蓋範圍下，「關掉多巴胺神經元就救得回來」不能定位到任何特定區室。**

**B 圖的放射狀圖在印刷尺寸下幾乎不可讀。** 外圈的標籤字高只有數個像素，內圈只看得出 SMP(R)、SLP(R)、FB、gL(R)、KCab-p、MBON05、KCg-m、CRE(R)、SIP(R)、LH(L) 等少數幾個。**它無法支持任何定量敘述**；正文所有「前幾名」的說法都要靠未取得的表 S1。

**H–J 是雌蠅腦，而 D–G 的行為是雄蠅**。**這兩句都在結果節正文裡**（"Figures 6H–6J (female brains) and Figure S9 (male brains)"）；**圖 6 的圖說從頭到尾沒有提性別**，所以只看圖說會以為表現樣式與行為同性別。

### 圖 7：章魚胺受體突變株與活化救援

![Figure 7：特定章魚胺受體參與睡眠調節並阻斷 OA-VPM 造成的睡眠喪失](../../assets/reyes2026-fig7.jpg)

<small>圖片出處：Reyes M, Lee YS, Muhammad Ali M, et al. *iScience* 29(5):115564 (2026)，Figure 7。© 2026 The Author(s)，CC BY 4.0 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13122709/)。</small>

> **原圖說（Figure 7. Specific octopamine receptors are involved in sleep regulation and block OA-VPM-induced sleep loss）：** (A) Sleep duration of null/hypomorphs of octopamine receptors (Oct/tyrR [purple] 38558, Oamb [orange] 84555, Octα2R [gray] 18659, Octβ1R-1 [green] 18589, Octβ1R-2 [green] 84554, Octβ2R [red] 18896, and Octβ3R [blue] 43050) are shown. w1118 (black) is used as a genotypic control and data represents mean and SEM and comparisons are made by Kruskal-Wallis test followed by Dunn's multiple comparisons test. (B) Representative sleep plot (mean and SEM) of Octβ2R−/− (red) and w1118 (black) flies. (C and D) Sleep duration during daytime (ZT 0–12) and nighttime ZT (12–24). (E and F) P(wake) and P(doze) of null/hypomorphs of 5 octopamine receptors (Oct/Tyr [purple], Oamb [orange], Octα2R [gray], Octβ1R [green], Octβ2R [red], and Octβ3R [blue]) are shown. … (G) Sleep profile of flies expressing UAS-dTRPA1 in OA-VPM neurons (24E06-GAL4) in Octβ2R and OAMB heterozygous null background (day 1: 21, day 2: 29 (activation), and day 3: 21). (H and I) Sleep duration on day 1 (21) and day 2 (29) of 24E06-GAL4>UAS-dTRPA1 (black), 24E06-GAL4>UAS-dTRPA1 in OAMB heterozygous null (gray), and Octβ2R background (red). (J) Change in sleep induced by activation of OA-VPM neurons (day 2-day 1). Sample size ranged from 57 to 64 flies.

**圖說中譯：** (A) 章魚胺受體無效／低效突變株的睡眠時間（`Oct/tyrR`[紫]38558、`Oamb`[橘]84555、`Octα2R`[灰]18659、`Octβ1R-1`[綠]18589、`Octβ1R-2`[綠]84554、`Octβ2R`[紅]18896、`Octβ3R`[藍]43050），*w1118*（黑）為基因型對照；平均與 SEM，Kruskal–Wallis 加 Dunn 多重比較。(B) `Octβ2R−/−`（紅）與 *w1118*（黑）的代表睡眠曲線。(C、D) 白天（ZT 0–12）與夜間（ZT 12–24）的睡眠時間。(E、F) 五種章魚胺受體無效／低效突變株的 P(wake) 與 P(doze)（括號內列出六個）。(G) `24E06-GAL4>UAS-dTRPA1` 在 `Octβ2R` 與 `OAMB` 雜合無效背景下的睡眠曲線（第 1 天 21、第 2 天 29 活化、第 3 天 21）。(H、I) 第 1 天（21）與第 2 天（29）的睡眠時間：`24E06-GAL4>UAS-dTRPA1`（黑）、在 OAMB 雜合無效背景（灰）、在 Octβ2R 背景（紅）。(J) 活化造成的睡眠變化（第 2 天減第 1 天）。樣本數 57–64 隻。

**解讀：**

**A 與 C 的星號與正文的受體名單對不上，而且差的不是細節。** A 圖標星：`Octβ1R-2`（`*`）、`Octα2R`（`***`）、`Octβ2R`（`***`）、`OAMB`（`***`）；`Octβ1R-1`、`Octβ3R`、`Oct/TyrR` 無標記。C 圖（白天）標星：`Octα2R`（`***`）、`Octβ2R`（`***`）、`OAMB`（`**`）。**正文寫的是「Oamb、Octβ1R、Octβ2R 三種突變株睡眠增加」——它把圖上最強的 Octα2R 整個略過，而把只有一條品系勉強顯著的 Octβ1R 列進去。** 下游若引用正文的三個名字，會引到一份與圖不符的名單。

**F 圖同樣與正文衝突。** 正文寫「在這些品系（Oamb 與 Octβ2R）P(wake) 相對對照與其他突變株降低」，但 F 圖標 `***` 的是 `Octα2R` 與 `Octβ2R`；`OAMB`（約 0.077 對 *w1118* 約 0.113）**沒有標記**。E 圖（P(doze)）標 `***` 的則確實是 `Octβ2R` 與 `OAMB`。**所以「睡得更沉」這個說法在 Octβ2R 成立（兩項都顯著），在 OAMB 只成立一半。**

**拿論文自己的數字算一件它沒算的事：全部增量都在白天，而夜間已經接近天花板。** A 圖 24 小時：*w1118* 約 965、`Octβ2R` 約 1,230（多約 265 分鐘）。C 圖白天：約 362 對 660（多約 298 分鐘）。D 圖夜間：各組都在 580–620 之間，**唯一的標記是 `Octα2R` 的 `*`，而且方向是下降**。**白天的增量（298）比 24 小時的增量（265）還大，差額來自夜間的小幅下降**（本頁計算）。夜間睡眠在對照已占 720 分鐘裡的約 610 分鐘（85%），**所以「主要在白天」這個現象與天花板效應完全相容，論文沒有討論這一點。**

**G–J 的救援是部分的，而且兩個受體不等量。** J 圖的睡眠變化：對照約 −550、`OAMB` 雜合約 −330、`Octβ2R` 雜合約 −270。**救回的比例約 40% 與 51%（本頁計算）。** H 圖（第 1 天）三組都約 950 且無標記，所以基線可比。

**三個印在圖上的小陷阱。** 其一，A、C、D、E、F 五格的 x 軸把 Octα2R 印成 **OctαR**（圖說與關鍵資源表才寫 Octα2R，同一個基因、同一條品系 BDSC 18659）。其二，**圖說把 E、F 兩格寫成「(E and F) P(wake) and P(doze)」，而圖面是 E ＝ PDoze、F ＝ PWake，順序相反**——這一格正好是用來推翻正文的那一格，看圖說會判反（不一致表第 15 條）。其三：**G 圖的圖例寫 "OAMB null" 與 "OctB2R null"，而圖說與正文都寫 heterozygous null（雜合）。** 雜合與純合的解讀完全不同——雜合只降低劑量、不消除受體。**圖上的字面會讓讀者以為是純合無效株。**

**圖說的「5 種受體」與括號裡的六個名字對不上**（Oct/Tyr、Oamb、Octα2R、Octβ1R、Octβ2R、Octβ3R）。見不一致第 8 條。

### 圖 8：受體 RNAi——泛神經元與蕈狀體細胞型

![Figure 8：在 OA-VPM3 下游的蕈狀體細胞型中標的敲低特定章魚胺受體會增加睡眠](../../assets/reyes2026-fig8.jpg)

<small>圖片出處：Reyes M, Lee YS, Muhammad Ali M, et al. *iScience* 29(5):115564 (2026)，Figure 8。© 2026 The Author(s)，CC BY 4.0 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13122709/)。</small>

> **原圖說（Figure 8. Targeted knockdown of specific octopamine receptor within MB cell types downstream of OA-VPM3 neurons increases sleep duration）：** (A) Sleep duration of flies expressing elav-GAL4 and octopamine receptor RNAi lines. Oct/tyrR (purple, 28332 [n = 63]), Oamb (red, 31233 [n = 43] and 31171[n = 82]), Octβ1R (green, 58179 [n = 37] and 50701 [n = 58]), Octβ2R (gray, 50580 [n = 54] and 34673 [n = 63]), and Octβ3R (blue, 62283 [n = 31] and 31108 [n = 48]) are shown. Elav-GAL4>36303 (black, empty RNAi) is used as a genotypic control, and data are represented as scatterplots and comparisons are made by Kruskal-Wallis test followed by Dunn's multiple comparisons test. (B) Representative sleep profile (mean and SEM) of Elav-GAL4>36303 (black), Elav-GAL4>UAS-Octβ2R-IR (red), and Elav-GAL4>UAS-Octβ1R-IR (green). (C) The schematic of MB where KC bodies are represented in gray and blue circles depending on the projection lobe. KCs dendrites extend within the calyx and axons project to form α/β, α'/β', and γ lobes (targeted by 14H06-GAL4). PAM and PPL1 dopamine neurons (DANs) extensively innervate the lobes (green, Th;58E02). MB output neurons (MBON5), a key OA-VPM3 output is shown in red (MB298B). (D–H) Sleep duration of flies expressing split-pBD (empty-GAL4, black), MB298B (MBON5, red), Th;58E02 GAL4 (DANs, green), 14H06-GAL4 (γKCs, gray) and octopamine receptor RNAi lines (RNAi control [36303], Octβ1R [58179], Octβ2R [50580, 34673], Octβ3R [31108], and OAMB [31233]). Empty-GAL4 expressing specific receptor RNAi line is used as a genotypic control, and data are represented as mean and SEM and comparisons are made by Kruskal-Wallis test followed by Dunn's multiple comparisons test. Sample sizes ranged from 28 to 64 per genotype.

**圖說中譯：** (A) `elav-GAL4` 驅動各條章魚胺受體 RNAi 的睡眠時間：`Oct/tyrR`（紫，28332，n=63）、`Oamb`（紅，31233 n=43 與 31171 n=82）、`Octβ1R`（綠，58179 n=37 與 50701 n=58）、`Octβ2R`（灰，50580 n=54 與 34673 n=63）、`Octβ3R`（藍，62283 n=31 與 31108 n=48）。`Elav-GAL4>36303`（黑，空白 RNAi）為基因型對照。(B) 三種基因型的代表睡眠曲線。(C) 蕈狀體示意圖：KC 細胞體依投射葉以灰與藍圓圈表示，軸突形成 α/β、α′/β′ 與 γ 葉（由 `14H06-GAL4` 標的）；PAM 與 PPL1 多巴胺神經元廣泛支配各葉（綠，`Th;58E02`）；MBON5 這個 OA-VPM3 的關鍵輸出以紅色表示（`MB298B`）。(D–H) 以空白 GAL4（黑）、`MB298B`（MBON5，紅）、`Th;58E02`（DAN，綠）、`14H06-GAL4`（γKC，灰）驅動各受體 RNAi 的睡眠時間。空白 GAL4 配同一條 RNAi 為基因型對照。每個基因型樣本數 28–64。

**解讀：**

**這張圖與正文的落差最大，而且落在最會被引用的那一句上。** 正文寫「In MBON5, knockdown of Octβ2R, Octβ3R, and Oamb increased sleep. Similar effects were observed in KCs. In DANs, knockdown of all four receptors (Octβ1R, Octβ2R, Octβ3R, and Oamb) increased sleep.」**但圖上的顯著性括號是：** E（`Octβ1-IR`）只在 DAN 欄（`***`）；F（`Octβ2-IR` 兩條 RNAi）各自是跨 DAN 與 γKC 兩欄的 `***`；G（`Oamb`）是跨 DAN 與 γKC 兩欄的 `***`；H（`Octβ3-IR`）**只在 γKC 欄（`**`）**。欄位順序依圖說是黑（空白）、紅（MBON5）、綠（DAN）、灰（γKC），已以 300 dpi 重繪該頁放大核對。**MBON5 在四張圖裡一次都沒有被標記；而 Octβ3R 在 DAN 上也沒有。** 兩句正文各有一處與圖相反。

**D 圖是陰性對照，而它做對了一件事：四組的空白 RNAi 全部 `ns`，中位數都在約 1,020–1,060 分鐘。** 這排除了「驅動品系本身就改變睡眠」這個解釋。**這是本圖最乾淨的一格。**

**A 圖的 Oamb 兩條 RNAi 結果不一致（31233 `***`、31171 `ns`），而後續的細胞型實驗只用了其中會顯著的那一條（31233）。** 圖說列出兩條，D–H 的括號只寫 `OAMB [31233]`。**挑出兩條裡有效的那一條做下游實驗，而沒有在細胞型層級重複另一條，這一點論文沒有討論。** Octβ2R 兩條（50580、34673）在 A 圖都顯著，而且 F 圖兩條都做了——**這是本篇受體結論裡唯一有兩條獨立 RNAi 互相支持的一個。**

**縱軸從 0 起跳，但資料全部擠在 900–1,300 分鐘之間。** 效應量在視覺上被壓縮：A 圖對照約 985、最強的 Octβ1R-IR 約 1,105，**差約 120 分鐘（約 12%）**，但圖上看起來只是一點點位移。**本篇所有 RNAi 的效應量都在這個量級，遠小於圖 1 活化實驗的 430 分鐘。**

**本篇自己只量了 Octβ2R 與 Oamb 兩條 RNAi 的敲低效率。** 方法節說這兩者以 qRT-PCR 驗證（圖 S11，本庫未取得）；Octβ1R 與 Octβ3R 的效率全文找不到（已 grep `qPCR`、`qRT`、`knockdown efficiency`、`validated`）。**但要連同原文的這一句一起引**：結果節寫「we used validated nulls/hypomorphs and RNAi lines confirmed by qRT-PCR and behavioral assays」並列了參考文獻 61–72，也就是作者主張其餘品系的驗證來自**前人**，不是本篇自己做的。

### 圖 9：扇形體第 6 層抑制 VPM3

![Figure 9：OA-VPM3 接受 FB6 神經元的抑制性輸入並連結 CX 與 MB 的睡眠微迴路](../../assets/reyes2026-fig9.jpg)

<small>圖片出處：Reyes M, Lee YS, Muhammad Ali M, et al. *iScience* 29(5):115564 (2026)，Figure 9。© 2026 The Author(s)，CC BY 4.0 授權，可自由使用與散布；全文見 [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13122709/)。</small>

> **原圖說（Figure 9. OA VPM3 neurons receive inhibitory input from Fb6 neurons and connect key sleep regulating microcircuits between CX and MB）：** (A) Central section of whole mount of male fly brain showing GRASP, Split-GFP reconstitution across synaptic partners-based connectivity between dorsal fan shaped body neurons targeted by 23E10-LexA and OA-VPM3 neurons targeted by 24E06-GAL4. Maximum intensity projection of the confocal image is shown, and scale bar represents 20 μm. (B) Left and right images showing GCamp6s expression in fb6 layer innervations of OA-VPM3 neurons and dfb (dorsal fan-shaped body projections) of 23E10-LexA expressing CsChrimson-tdTomato. We used this region as a region of interest to measure changes in VPM3 activity as a function of dfb activation in male fly brains. (C) Calcium transient (average traces, mean and SEM) of normalized changes in GCamp6s fluorescence. Red light stimulation was provided 30 s after the start of recording to get a baseline fluorescence. Control group comprised of GCamp6s recording in flies with all transgenes except 23E10-LexA to drive CsChrimson. (D) Bar graphs representing experimental (w,23E10-LexA; UAS-GCamp6s, CsChrimson-tdtomato,24E06-GAL4) and control (w;+; UAS-GCamp6s, CsChrimson-tdtomato,24E06-GAL4). Groups were compared using Mann Whitney U test (p = 0.014, n = 8 brains). (E) Schematic of OA-VPM3's role in mediating arousal and sleep suppression between CX and MB microcircuits implicated in sleep regulation. (F) Flywire-based filtering (10 or more synapses) of key inputs/outputs of OA-VPM3 neurons.

**圖說中譯：** (A) 雄蠅全腦中央切面的 GRASP 影像：`23E10-LexA` 標的扇形體背層神經元與 `24E06-GAL4` 標的 OA-VPM3 之間，以分裂 GFP 重組呈現的突觸夥伴連結。共軛焦最大強度投影，比例尺 20 µm。(B) 左右兩張分別顯示 OA-VPM3 在 fb6 層投射的 GCaMP6s 表現，以及 `23E10-LexA` 驅動 CsChrimson-tdTomato 的 dfb 投射；此區域即量測 VPM3 活動的感興趣區。(C) GCaMP6s 螢光標準化變化的鈣瞬變（平均軌跡、平均與 SEM）。紅光刺激在錄製開始 30 秒後給予，以取得基線螢光。對照組是帶有除 `23E10-LexA` 以外全部轉基因的果蠅。(D) 實驗組與對照組的長條圖，Mann–Whitney U 檢定（p ＝ 0.014，n ＝ 8 個腦）。(E) OA-VPM3 在 CX 與 MB 睡眠微迴路之間中介激發與睡眠壓制的示意圖。(F) 以 FlyWire 篩選（10 個以上突觸）得到的 OA-VPM3 關鍵輸入／輸出。

**解讀：**

**D 圖的縱軸是 "ΔF/Fo min (%)"，而這個量在方法節沒有定義。** 方法只定義 ΔF/F ＝ (Ft − Fo)/Fo，Fo 為紅光前 10 幀的平均。**「min」是整段刺激期的最小值、某個時窗的平均、還是最後一點，論文沒有寫**（已 grep 全文 `min`、`minimum`）。**如果是逐腦取最小值，這個統計量對雜訊敏感且系統性偏負；而對照組的值是 +3.8%，與「最小值」的字面意思不相容**——一段有雜訊的軌跡幾乎不可能最小值為正。`？待查`。

**C 圖的對照設計本身是對的，而且它排除了最重要的那個替代解釋。** 對照組帶有全部轉基因、只缺 `23E10-LexA`，所以沒有 CsChrimson，但一樣被照紅光、一樣被長時間成像。**對照的軌跡在整個刺激期維持平坦甚至微升，因此實驗組的下降不是光漂白、也不是紅光本身的假影。**

**但 C 圖的軌跡沒有回復，而且仍在下降時記錄就結束了。** 實驗組從刺激開始後持續單調下滑到約 −18%，直到軌跡末端都沒有觸底或回彈。**論文沒有顯示刺激停止後的恢復**，所以無法判斷這是一個可逆的抑制，還是一個單向的訊號衰減。「抑制」這個詞在圖上只有下降那一半的證據。

**n ＝ 8 個腦，而方法節寫「至少 5 個獨立腦製備」。** 這是本篇唯一的直接生理量測，整個「dFB 抑制 VPM3」的主張建立在這 8 個腦上。

**A 圖的 GRASP 只證明膜接觸。** 本篇用的是 CD4-spGFP11／spGFP1-10（非活性依賴版本），重組訊號只代表兩條神經元的膜在光學解析度內貼近。**它不能區分突觸與單純的鄰接**，見 [[e-grasp]]。影像中的訊號集中在一條背側帶狀區（對應 FB 層），另有中線附近的散點。

**E 圖是示意圖，不是資料，而它比資料多說了一件事。** E 圖把 FB6A 畫成唯一的抑制源（「dorsal fan shaped body neurons (FB6A)」加一條末端為橫槓的抑制箭頭），但功能實驗用的 `23E10-LexA` 涵蓋整個 dFB（依本篇引用的 Hulse 等 2021 至少九種細胞型），**不是 FB6A 專一**。示意圖的專一程度高於實驗的專一程度。

**F 圖的 FlyWire 篩選門檻（10 個以上突觸）是本篇唯一寫出來的連結體門檻。** 其餘關於「前幾名輸入／輸出」的敘述都沒有給門檻或突觸數，全部靠未取得的表 S1。

---

## 單篇自身不一致（21 項）

> 依本庫規則，**這一類是「論文自己的摘要／正文／圖對不上」，標 ⚠️ 記錄即可，不需人類裁決**——沒有兩個來源要選。跨來源矛盾另記於 [[syn-contradictions]]。

| # | 位置 | 不一致的內容 | 本頁採哪一邊 |
|---|---|---|---|
| 1 | 結果節 vs 圖 5H／5K vs 討論節 | 結果節寫睡眠剝奪後 SMP/SLP 訊號「significantly increased」；圖 5H 是剝奪 540、休息 1,000（`**`），圖 5K 是 395 對 520（`*`），討論節兩處都寫 reduced | **採圖與討論：剝奪後降低** |
| 2 | 結果節 vs 圖 7A／7C | 正文列 Oamb、Octβ1R、Octβ2R 三種突變株睡眠增加；圖 7A 標星的是 Octβ1R-2、Octα2R、Octβ2R、OAMB，圖 7C 只有 Octα2R、Octβ2R、OAMB。正文未提 Octα2R | **採圖** |
| 3 | 結果節 vs 圖 7F | 正文寫 Oamb 與 Octβ2R 的 P(wake) 下降；圖 7F 只有 Octα2R 與 Octβ2R 標記，OAMB 無標記 | **採圖** |
| 4 | 結果節 vs 圖 8F–8H | 正文寫 MBON5 敲低 Octβ2R、Octβ3R、Oamb 都增加睡眠；圖上 MBON5 欄四張圖全部無標記 | **採圖** |
| 5 | 結果節 vs 圖 8H | 正文寫 DAN 敲低「全部四種受體」都增加睡眠；圖 8H（Octβ3-IR）只有 γKC 欄標記 | **採圖** |
| 6 | 結果節內部 | 前文兩次寫前人建立了「34 GAL4 driver lines」，隨後寫「Of the 33 GAL4 drivers, we selected 25」 | 無法判定（圖 S10 未取得） |
| 7 | 結果節內部 | 「7 driver lines that suppressed sleep」接著「We selected eight driver lines that were wake promoting」 | 無法判定（圖 S10 未取得） |
| 8 | 圖 7 圖說 | 寫「null/hypomorphs of 5 octopamine receptors」，括號裡列六個（Oct/Tyr、Oamb、Octα2R、Octβ1R、Octβ2R、Octβ3R） | **六個** |
| 9 | 結果節 vs 討論節 | 結果節寫 hemibrain 的主要互惠夥伴是 FB6A 與 **FB6C**；討論節寫 FAFB 的是 FB6A 與 **FB6D**。論文沒有說明差異 | 兩處資料集不同，本頁兩個都記 |
| 10 | 方法節內部 | 免疫組織化學一節寫 Leica **SP8**；共軛焦成像一節寫 Leica TCS **SP5** | 無法判定 |
| 11 | 方法節內部 | 同一段先寫 nc82 稀釋 **1:30**，三行後的抗體清單寫 **1:50** | 無法判定 |
| 12 | 關鍵資源表 vs 量化一節 | 統計軟體寫 GraphPad Prism **6** 與 GraphPad Prism **8** | 無法判定 |
| 13 | 資料與程式可取得性一節內部 | 先寫「This study did not generate new code」，同段隨即給兩份 MATLAB（一份存 Zenodo） | 有程式碼 |
| 14 | 圖 5 圖說 vs 圖面；圖 2 圖說；圖 3 圖說 | (a) 圖 5 圖說的 (D and E)、(F and G) 括號內分格字母錯置且順序與圖相反；(b) 圖 5 圖說寫 8–10 個腦，圖 5H 每組約 20 點；(c) 圖 5 正文寫 SMP/SLP、圖說寫 SMP/SIP；(d) 圖 2 圖說末句寫對照與 `SS46630/dTRPA1` 比較，但本圖沒有 dTRPA1；(e) 圖 3 圖說寫「unpaired t test (Mann-Whitney U test)」並列兩種檢定 | 依圖面 |
| 15 | 圖 7 圖說 vs 圖面 | 圖說寫「(E and F) **P(wake) and P(doze)**」，圖面是 **E ＝ PDoze、F ＝ PWake**，順序相反。**這一格正好是本表第 3 條用來推翻正文的那一格** | **依圖面**（E ＝ P(doze)、F ＝ P(wake)） |
| 16 | 圖 7 圖面 vs 圖說與關鍵資源表 | 圖 7A／7C／7D／7E／7F 的 x 軸標籤印的是 **OctαR**，圖說與資源表寫的是 **Octα2R**（`Octalpha2R[f03483]`，BDSC 18659） | 同一個基因，本頁一律寫 Octα2R |
| 17 | 圖 6 圖面 vs 結果節 vs 圖說 | 對照組的名稱三處不同：圖面印 `pBD` 與 `Sp-G4`；正文寫 "empty split-GAL4 (sp-GAL4)/empty GAL4 (pBD)"；圖說寫 "empty-split Gal4 (n = 180) and w1118 (n = 55)" | 採圖說的 n 值，並註明名稱有三種寫法 |
| 18 | 結果節 vs 圖 9A 圖面與圖說 | GRASP 的 dFB 那一半，結果節寫 `23E10-**GAL4**`，圖 9A 的圖面與圖說都寫 `23E10-**LexA**` | **依圖面**（LexA；同篇的鈣成像也用 `23E10-LexA`） |
| 19 | 方法節 vs 結果節 | 雌蠅受性測驗的三項指標：方法節寫 pausing／ovipositor extrusion／**copulation**；結果節寫 pausing／**courtship latency**／ovipositor extrusion | 兩者都記 |
| 20 | 關鍵資源表內部 | **同一個 BDSC 編號 38558 被列給兩條不同的基因型**：`Mi{MIC}Oct-TyrR[MI03485]` 與 `Mi{MIC}CG43102[MI04839]` | 無法判定；本頁引用 Oct-TyrR 時只寫基因名，不引編號 |
| 21 | 討論節 vs 方法節 | 討論節寫「CaLexA-mediated GFP levels show reduced VPM activity **after deprivation-induced rebound sleep**」，而方法節寫腦是「離開剝奪裝置 **30 分鐘內**」解剖的——那時候果蠅還沒有補眠。**這一條與第 1 條的方向判讀直接相關**：若訊號真的量在補眠之後，解釋會完全不同 | **依方法節**（量到的是剝奪剛結束時的狀態，不是補眠後） |

---

## 相關

- [[numbers]] — 本篇貢獻了 VPM3 活化／抑制的睡眠量級、圖 4B 的七組 Δ睡眠印值、喚醒閾值的四個頻率、受體突變株與 RNAi 的睡眠量、鈣成像的 ΔF/Fo 與上位實驗十二條品系的 n
- 概念：[[c-sleep-regulation]]（2026-12-04 開頁，本篇為主要來源）
- 實體：[[e-octopamine-receptor]]（2026-12-04 開頁）、[[e-fan-shaped-body]]（2026-12-04 開頁）、[[e-tdc2-gal4]]、[[e-dtrpa1]]、[[e-kir2-1]]、[[e-shibire-ts]]、[[e-cschrimson]]、[[e-gcamp]]、[[e-grasp]]、[[e-split-gal4]]、[[e-hemibrain]]、[[e-flywire]]、[[e-fafb]]、[[e-neuprint]]、[[e-r14h06-gal4]]、[[e-r48b04-gal4]]、[[e-r58e02]]、[[e-th-gal4]]、[[e-mb011b]]、[[e-mb112c]]、[[e-mbon-gamma4]]、[[e-mbon-gamma1pedc]]、[[e-kenyon-cell]]、[[e-mushroom-body]]、[[e-canton-s]]
- 相鄰的來源：[[s-yan-2026-pam-dpm-sleep-ltm]]（庫內另一篇以睡眠為核心變數的來源）、[[s-aso-2014-mbon-valence]]（本篇通訊作者為共同作者，也是庫內**2014 年以前**唯一另一篇量過睡眠的來源；2026 年的 [[s-yan-2026-pam-dpm-sleep-ltm]] 是第三篇）、[[s-burke-2012-octopamine-dopamine-reward]] 與 [[s-franke-2026-octopamine-tunes-dan]]（章魚胺的另一種角色）、[[s-li-2020-mb-connectome]]（MBON→扇形體的解剖）、[[s-frances-2026-sugar-sensor-ltm]]（扇形體背層的另一個用途）
- 待開頁面（本庫尚未建立的頁面名稱；`e-` 開頭為實體頁，`c-` 開頭為概念頁）：`e-calexa`（鈣依賴的核輸入報導系統，本篇唯一使用）、`e-dam-system`（Drosophila Activity Monitor，本篇與 [[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-aso-2014-mbon-valence]] 都用過，**已達門檻但本次未開**，見回報檔）、`e-fruitless`（本篇唯一使用）、`e-23e10-gal4`（dFB 驅動品系，本篇唯一使用）、`e-24e06-gal4`（本篇唯一使用）、`e-ss46630`（本篇唯一使用）、`c-arousal-threshold`（喚醒閾值，本篇唯一使用）、`c-sleep-homeostasis`（睡眠恆定，本篇唯一使用）、`e-mbon-beta1`（MBON10，本篇唯一使用）

## 出處

Reyes M, Lee YS, Muhammad Ali M, Sundaramurthi P, Dhungana N, Nguyen A, Zimmerman T, Capponi S, Sitaraman D (2026). Octopamine regulates neural circuits in the mushroom body and central complex, influencing sleep and arousal. *iScience* 29(5): 115564. https://doi.org/10.1016/j.isci.2026.115564（PMID 42058909）

**本篇為 CC BY 4.0 開放取用**，圖片與全文可自由使用與散布，須標示原作者與出處。本頁九張圖為原文主圖的整張重製，逐圖標明出處與授權。全文請至 https://pmc.ncbi.nlm.nih.gov/articles/PMC13122709/ 免費閱讀。
