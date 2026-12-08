---
title: "A voltage-dependent switch underlies efficient yet specific learning and memory"
citation: "Current Biology 36, 954–967.e4 (2026). doi: 10.1016/j.cub.2026.01.014 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12948350/)"
created: 2026-12-08
updated: 2026-12-08
tags: [source, active, mb-learning]
confidence: high
---
<!-- 本機 PDF：papers/2026-A%20voltage-dependent%20switch%20underlies%20efficient%20yet%20specific%20learning%20and%20memory.pdf -->

# A voltage-dependent switch underlies efficient yet specific learning and memory

**一個電壓依賴的開關，讓學習既有效率又有專一性**

| 項目 | 內容 |
|---|---|
| **出處** | Current Biology 36, 954–967.e4 (2026). doi: 10.1016/j.cub.2026.01.014 [全文（PMC 免費閱讀）](https://pmc.ncbi.nlm.nih.gov/articles/PMC12948350/) |
| 日期 | 收稿 2025-10-15、修訂 2025-12-24、接受 2026-01-08、**線上先行 2026-02-04**、刊期 2026-02-23。⚠️ **PDF 的內嵌中繼資料（`pdfinfo` 的 Subject 欄）寫「36 (2026) 954-971」，而版面頁眉與頁尾一律寫 954–967（另加 e1–e4 的 STAR Methods）**；本庫採版面上的 954–967.e4 |
| 通訊作者 | Moshe Parnas（摩西・帕納斯），mparnas@tauex.tau.ac.il；同時是 lead contact。PDF 只有英文名 |
| 作者 | 共 9 人：Julia E. Manoim Wolkovitz、Ibrahim A. Tunc、Merav Tauber、Itay Wolkovitz、Ronit Ahdut-Hacohen、Eyal Rozenfeld、Martin P. Nawrot、Yair Ben-Chaim、Moshe Parnas。**「These authors contributed equally」這一個註腳同時掛在第 1、2、7、8 位身上**（Manoim Wolkovitz、Tunc、Nawrot、Ben-Chaim），所以同一個註腳涵蓋了共同第一作者與共同資深作者兩種情形；依首頁「In brief」的寫法 "Manoim Wolkovitz, Tunc, et al."，共同第一作者是前兩位。與本庫有關的人：無 |
| 機構 | 五處：以色列特拉維夫大學 Gray 醫學與健康科學院生理與藥理學系；德國科隆大學動物學研究所計算系統神經科學；以色列開放大學自然科學系（Ra'anana）；Independent Contributor（特拉維夫，Itay Wolkovitz）；特拉維夫大學 Sagol 神經科學院 |
| 資料庫 | **有，而且本庫用到了。** 原始資料：ScienceDB <https://doi.org/10.57760/sciencedb.34257>；Zenodo <https://doi.org/10.5281/zenodo.18045004>（**CC BY 4.0**，單一檔案 `Raw data for_…xlsx`，5.1 MB，13 個工作表，涵蓋圖 2–7 與補充圖 S1–S6 的底層數值）。程式碼：GitHub <https://github.com/nawrotlab/KC_KC_lateral_interactions>，另有 Zenodo <https://doi.org/10.5281/zenodo.17698634>。**本頁下載並使用了 Zenodo 18045004**（做法與邊界見下方引言塊）；GitHub 與另一個 Zenodo 程式碼存放本庫未下載 |
| 補充資料 | Methods S1（數學網路模型的完整描述）、Figure S1–S6、Table S1（全部統計分析）。**補充資料的 PDF 本庫未取得**，但 **S1–S6 六張補充圖的底層數值全在上述 Zenodo 封包裡**，所以本頁能報告 S1、S3、S6 的數字；**Table S1 不在封包裡，所以論文自己報告的 *p* 值一個都無法核對**，本頁的 *p* 值要嘛抄自正文與圖說，要嘛註明是本庫重算的 |
| 編輯／審查 | *Current Biology* 不公開審查人與處理編輯，無可列項目 |

> 與本庫有關的人：**無。** 本篇是 Parnas 實驗室（特拉維夫大學）的論文，**本庫沒有收錄該實驗室的任何其他來源**。它最關鍵的前提來自自家前作 Manoim et al. 2022（*Curr Biol* 32:4438–4450.e5，本篇的參考文獻 18）——KC 之間存在由 mAChR-B 媒介的軸突側向調節，敲降它會造成強烈的非專一學習。**那一篇本庫沒有**，所以本頁凡是寫「先前已證明」的地方都只能轉述，不能核對。
>
> **本篇為 CC BY-NC-ND 4.0 開放取用**（PDF 第 954 頁頁尾逐字：This is an open access article under the CC BY-NC-ND license）。**禁止改作**，所以本頁的圖一律**整張原樣重製**，不裁分格、不改色、不加標註；要指某一格時在正文寫出格號。本庫依規定只給全文連結、不放 PDF。
>
> **本頁第二次使用作者公開的資料封包回填數字**（第一次是 [[s-chan-2026-biased-connectivity-categorization]]，2026-12-08 同日）。做法與安全邊界：封包只有一個 `.xlsx`，以 `openpyxl` 讀取，**沒有下載也沒有執行作者的任何程式碼**；本庫自寫的分析腳本放在下載目錄之外，以 `python3 -I` 執行。**本頁凡標「封包重算」者即出自此**。驗證：本庫重算的圖 7B 效應量 η² ＝ 0.1433（MCH）與 0.0128（OCT），與論文正文寫的 0.1433 與 0.01282 相符；圖 7B 三個星號在「只校正三組配對」的 Holm-Šídák 下完全重現（****、****、**）。**這兩項吻合是本頁其他重算值可信的依據。**
>
> **本篇是庫內第一篇把「G 蛋白偶聯受體的電壓依賴性」當成學習機制的來源**，也是第一篇以毒蕈鹼型乙醯膽鹼受體（mAChR）為主角的來源。庫內先前只有兩處碰到 mAChR：[[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 拿阿托品（atropine）當對照阻斷劑，以及 [[e-nachr]]／[[e-mecamylamine]] 這條**菸鹼型**的線——兩者不是同一種受體。

---

## 為什麼重要

**本庫這條「學習的訊號機制」主線一直在回答同一個問題：KC→MBON 的突觸要怎麼知道「現在該改」。** 既有的答案都是加法式的：多巴胺送來增強訊號（[[t-dopamine-to-plasticity]]），KC 的活動送來感覺訊號，兩者同時到才有可塑性（[[c-coincidence-detection]]）。本篇問的是相反的一面——**既然巧合偵測本身就會把可塑性限在有反應的 KC 上，為什麼還需要額外的機制去壓制學習？**

**因為巧合偵測不夠乾淨。** 一次氣味刺激只讓約 5% 的 KC 強而穩定地反應，但另有約 15% 會微弱且不穩定地反應（這兩個點值是本篇**模型採用的設定**；本篇引言轉述 Honegger 2011 時給的是 5%–10% 與 15%–20% 兩個區間。Honegger 2011 即本庫 `papers/` 裡尚未收錄的那一篇）。那 15% 一樣「有活動」，所以一樣滿足巧合條件，於是不該學的氣味也沾到一點負值——這就是 Manoim 2022 敲降 mAChR-B 之後看到的非專一學習。**換句話說，稀疏編碼（[[c-sparse-coding]]）把重疊壓低了，但壓不到零**；庫內 [[s-hige-2015-heterosynaptic-plasticity]] 量到兩種氣味的 KC 重疊有 30%–33%，並據此解釋記憶為什麼會類化（[[c-odor-generalization]]）。本篇等於是說：果蠅腦裡還有第二道濾網，專門處理這些殘餘。

**而第二道濾網本身又製造了新問題，這才是本篇真正的貢獻。** 如果 mAChR-B 無差別地壓制所有 KC 的可塑性，那麼該學的那 5% 也一起被壓住，專一性是用效率換來的。本篇主張這個兩難被一個分子層次的性質解掉了：**mAChR-B 的活性本身受膜電位控制，去極化時轉為低活性**。於是在安靜的 KC 裡它強力抑制、在強烈反應的 KC 裡它自動讓路——同一個分子，在同一個瞬間，對不同的細胞做不同的事。**本庫此前沒有任何一頁描述過「神經調節的強度由接收端自己的活動決定」這種機制**；既有的分區概念（[[c-mb-compartment]]）講的是空間上的分工，本篇講的是同一個區室內、逐顆細胞的分工。

---

## 論文摘要（原文與中譯）

> **SUMMARY.** Learning is vital for animal survival, but it must balance two conflicting demands: sensitivity (to avoid false negatives) and specificity (to avoid false positives). Improving one often worsens the other. Using *Drosophila* olfactory learning, we unravel how animals successfully perform both tasks. In *Drosophila*, odors are sparsely represented by cholinergic Kenyon cells (KCs). KCs form lateral axonal connections mediated by the muscarinic type-B receptor (mAChR-B), which suppresses non-specific learning. Using functional imaging, behavior, electrophysiology, and mathematical modeling, we show that mAChR-B is voltage dependent, switching between high- and low-activity states. In its high-activity state, it blocks plasticity in inactive KCs, whereas in its low-activity state, it permits plasticity in active KCs. This voltage-dependent switch enables differential neuromodulation, allowing learning to be both efficient and specific, minimizing both error types. Our findings reveal a novel mechanism for precise neuromodulatory control, reshaping our understanding of neuronal communication.

**中譯**（本節為忠實翻譯，非自撰內容）：學習對動物的存活至關重要，但它必須在兩個互相衝突的要求之間取得平衡：靈敏度（避免偽陰性）與專一性（避免偽陽性）。改善其中一項往往會惡化另一項。我們利用果蠅的嗅覺學習，解開動物如何成功地同時完成這兩件事。在果蠅中，氣味由膽鹼性的 Kenyon 細胞（KC）稀疏地表徵。KC 之間形成由 B 型毒蕈鹼受體（mAChR-B）媒介的側向軸突連結，而這個連結壓制非專一的學習。我們結合功能性造影、行為、電生理與數學建模，顯示 mAChR-B 具有電壓依賴性，會在高活性與低活性兩個狀態之間切換。在高活性狀態下，它阻斷不活躍 KC 的可塑性；在低活性狀態下，它允許活躍 KC 的可塑性。這個電壓依賴的開關使得差別化的神經調節成為可能，讓學習既有效率又有專一性，把兩種錯誤都降到最低。我們的發現揭示了一個精確調控神經調節的新機制，重塑了我們對神經元之間如何溝通的理解。

---

## 科普文

想像你在一間吵雜的辦公室裡錄音，於是裝了一台自動靜音器：聲音小的時候它把訊號掐掉，聲音大的時候它放行。背景的鍵盤聲被濾掉，你要錄的那句話留下來。這台靜音器要好用，關鍵在一件事——**它必須知道「現在這個聲音算大還是算小」**。如果它一律把音量壓低，連你要錄的那句話也會變小聲。

果蠅的腦裡有一個幾乎一樣的難題，而本篇論文主張，牠用了一個很省事的解法：**讓靜音器的強度由聲音自己決定**。

### 難題：靈敏與專一是互相打架的

果蠅學習「某個氣味之後會被電」的地方，是腦中一個叫**蕈狀體**（mushroom body，MB）的構造。氣味進來之後，由大約兩千顆叫 **Kenyon 細胞**（Kenyon cell，KC）的神經元接手（**這個數字本篇沒有給，取自本庫 [[e-kenyon-cell]]**；本篇只給了模型用的 700 顆）。牠們的反應很「稀疏」：一種氣味只讓大約 **5%** 的 KC 強烈而穩定地反應。這 5% 就是這個氣味的身分證。

同時給電擊的時候，一群**多巴胺神經元**（dopaminergic neuron，DAN）會把多巴胺灑在 KC 的軸突上。凡是「此刻正在反應」且「此刻收到多巴胺」的 KC，牠通往下游的連線就會被調弱——下游讀到的訊號變了，果蠅之後就會躲開那個氣味。這套「兩件事同時發生才改」的規則叫**巧合偵測**（coincidence detection）。

問題出在那 5% 以外。除了強而穩定反應的 5%（本篇引的文獻給的是 5%–10%），還有大約 **15%**（文獻給的是 15%–20%）的 KC 會**微弱而不穩定**地反應。牠們一樣「正在反應」，所以一樣滿足巧合條件，一樣會被調弱。而這 15% 是浮動的——另一個完全沒被電過的氣味，很可能也用到其中一部分。於是果蠅連帶學會躲一個其實無辜的氣味。這叫**非專一學習**（non-specific learning），用統計的講法就是**偽陽性**（false positive，又叫型一錯誤）。

反過來，如果腦子把門檻拉高，只有反應極強的 KC 才准改，偽陽性是少了，但微弱的真訊號也學不起來——這是**偽陰性**（false negative，型二錯誤）。**靈敏與專一，改好一邊通常就害到另一邊。**

**本篇要回答的就是：果蠅怎麼可能兩邊都顧到。**

### 已知的解法，以及它的代價

這個團隊四年前（Manoim 等人 2022，本庫沒有收錄）發現了一道額外的濾網：**KC 的軸突彼此之間會互相壓制**。KC 用的傳遞物質是乙醯膽鹼（acetylcholine，ACh），而 KC 的軸突上帶有一種接收乙醯膽鹼的受體，叫 **mAChR-B**（B 型毒蕈鹼受體，muscarinic type-B receptor）。它和讓神經元興奮的那一類受體不同，它屬於會「踩煞車」的一類：被活化時會讓 KC 的鈣訊號變小，也會讓多巴胺造出來的 cAMP（細胞內的訊號分子，見 [[c-camp-signaling]]）掉回去。**兩個造成可塑性的條件都被它削弱了，所以它等於是在原地踩住學習。**

把 mAChR-B 敲掉，果蠅就會出現強烈的非專一學習。所以在正常果蠅身上，它顯然把那 15% 的雜訊擋住了。

**但這裡有一個誰都繞不過的推論：既然它擋得住不該學的 KC，它憑什麼放過該學的 KC？** 它應該一視同仁才對。那麼專一性就是拿效率換來的。

### 本篇的解法：讓受體自己感覺電壓

mAChR-B 屬於一大類叫 **G 蛋白偶聯受體**（G protein-coupled receptor，GPCR）的蛋白質。大約二十年前有人發現，許多 GPCR 的活性會受**膜電位**影響——細胞的膜電位本來就是神經元活動的直接指標：安靜時偏負（極化），活躍時變正（去極化）。哺乳類身上和 mAChR-B 最接近的親戚叫 M₂R，牠的性質是：**安靜（負電位）時活性高，去極化時活性低。**

於是一個很漂亮的可能性浮現了：**如果果蠅的 mAChR-B 也是這樣，那麼「要不要壓住這顆 KC」這件事根本不需要另一套迴路去判斷——反應強的 KC 自己就把煞車鬆開了。** 不可靠的 KC 反應弱、膜電位沒怎麼變，煞車仍然踩死，於是不該學的不學；可靠的 KC 反應強、膜電位大幅去極化，煞車自動鬆開，於是該學的學得起來。**同一個分子，在同一個瞬間，對不同的細胞做不同的事。**

本篇用四種手段去檢驗這件事，由理論到行為：

**第一，先在電腦裡試。** 作者從頭寫了一個蕈狀體的模型（700 顆 KC），比較四種情況：沒有側向抑制、側向抑制強度固定、側向抑制隨 KC 活動而減弱（也就是「電壓依賴」），以及受體過度表現。結果和預期一致：固定強度的抑制確實把非專一學習壓下去了，但也把該學的那一邊壓低；只有「隨活動而減弱」那一版兩邊都好。

**第二，把受體搬出果蠅、放到青蛙的卵裡量。** 直接在果蠅腦內量單一受體的電壓依賴性太困難，所以作者把果蠅的 mAChR-B 基因放進**非洲爪蟾**（*Xenopus*）的卵母細胞——這是離子通道研究的標準「試管」，因為卵很大、容易插電極、而且背景乾淨。量出來的結果是：把膜電位從 −80 毫伏（安靜）拉到 +40 毫伏（去極化），同樣濃度的乙醯膽鹼效果變差了，劑量—反應曲線往右移，半效濃度從 **516 奈莫耳**升到 **1,470 奈莫耳**（約 2.85 倍）。**這就是「去極化時轉為低活性」。** 要留意：變的是「要多少乙醯膽鹼才達到一半效果」，**不是「最多能做到多少」**——後者兩個電位下沒有差別。

**第三，造一隻「電壓感覺不到」的果蠅。** 這是本篇最關鍵的一步。作者依照哺乳類 M₂R 的前例，在 mAChR-B 的第三個細胞內環上換掉兩個胺基酸（R329 換成 D、E331 換成 P），做出一個**電壓無關**（voltage independent，縮寫 VID）的版本，叫 mAChR-B-DP。它被鎖在高活性狀態：不管細胞是安靜還是去極化，它都照壓不誤。再用 CRISPR-Cas9 把這兩個點突變敲進果蠅的基因組裡。**如果「電壓依賴性」真的是為了讓該學的 KC 讓路，那麼這隻果蠅應該仍然很專一，卻學得比較差。**

結果正是如此。這隻果蠅的學習分數從約 49 掉到約 38；而且另一個氣味完全沒有被連帶學到——專一性保住了，犧牲的是效率。

**第四，排除兩個混淆。** 把受體鎖在高活性狀態會造成兩件事：一是失去電壓造成的位移，二是整體活性上升。要知道哪一件才是原因，作者用了一個很乾淨的對照：**單純把正常（會感覺電壓的）mAChR-B 多做一些出來**。這同樣會提高整體活性，而且提高的幅度調到和 VID 版相當，但它保留了電壓依賴性。結果這批果蠅學習完全正常。**所以壞掉的是「會不會位移」，不是「總活性有多高」。** 另外，把正常受體只補回 KC 裡，缺損完全被救回來；只補回嗅覺受體神經元則無效——**問題確實出在 KC。**

### 最直接的一張圖

上面都是間接推論。本篇還給了一個直接的量測：在活果蠅腦裡看 cAMP。先給多巴胺把 cAMP 拉上去，再給乙醯膽鹼去活化 mAChR-B。**不給氣味時**（KC 安靜、受體在高活性狀態），乙醯膽鹼把 cAMP 壓回基線，抑制幾乎是百分之百；**同時給氣味時**（KC 被活化、膜電位去極化、受體轉低活性），乙醯膽鹼幾乎完全沒有作用。兩種情況的比值一邊接近 0、一邊接近 1。**這是「膜電位真的在調節這個受體」最直接的證據，而且是在活體裡。**

### 最後一段：最容易被誤讀的一點

**「電壓依賴」聽起來像一個開關，但它不是把受體打開或關掉。** 變的只是**要多少乙醯膽鹼才夠**：高活性狀態下 516 奈莫耳就夠一半，低活性狀態下要 1,470 奈莫耳。最大效力沒有變。

這有一個很實際的後果：**這個開關只在乙醯膽鹼濃度剛好落在這兩個數字附近時才真的有用。** 如果濃度遠高於 1,470 奈莫耳，兩個狀態都已經飽和，開關等於不存在；如果遠低於 516 奈莫耳，兩個狀態都沒作用，開關一樣不存在。所以「蕈狀體葉裡實際的乙醯膽鹼濃度是多少」是整套機制的前提——**而本篇沒有量它**，只引用了自家前作說它落在受體的動態範圍內。讀這篇論文的時候，這是最該記住的一個缺口。

---

## 專業文

### 一、概述

**主要問題：** 聯結式學習必須同時壓低兩種錯誤——偽陰性（學不起來，型二錯誤）與偽陽性（學到不相干的東西，型一錯誤）——而壓低其中一種通常會推高另一種。果蠅的嗅覺學習怎麼同時做到兩件事？

**重要性：** 本篇把答案放在一個分子層次的性質上：GPCR 的活性受膜電位調節。這類現象在體外已知約二十年（Ben-Chaim 2003 對 M₂R，即本篇參考文獻 28；本篇的共同資深作者 Ben-Chaim 正是該文作者），但**它是否在活體內參與生理歷程與行為，此前只有一個例子**（本篇參考文獻 31，關於氣味習慣化）。本篇要把它從生物物理現象變成一條學習規則。

**發表當時的領域現狀（2026 年初）：** (1) KC 的氣味編碼是稀疏的——**引言逐字寫的是「約 5%–10% 強而可靠」與「約 15%–20% 弱而不可靠」**（Honegger, Campbell & Turner 2011，本篇參考文獻 4；**本庫尚未收錄，PDF 在 `papers/` 待處理**）。⚠️ **而本篇在結果節描述自己的模型設定時，把這兩個區間收成兩個點值「5%」與「15%」**（原文逐字 `strong and reliable responses in 5% of KCs, while another 15% of the KCs showed weak and unreliable responses`）。**引用時要分清楚：5%–10%／15%–20% 是本篇轉述文獻的範圍，5%／15% 是本篇模型的設定值**（2026-12-08 驗收輪抓到，本頁原本三處都只寫 5%／15% 並掛在參考文獻 4 上）。(2) 學習依賴 KC 活動與 DAN 訊號的巧合，產生 KC–MBON 突觸的長期抑制（Hige 2015＝本庫 [[s-hige-2015-heterosynaptic-plasticity]]、Cohn 2015＝[[s-cohn-2015-coordinated-neuromodulation]]、Handler 2019＝[[s-handler-2019-dopamine-receptor-timing]]、Berry 2018）。(3) cAMP 升高單獨不足以觸發可塑性，還需要 KC 的活動，而**機制未知**（本篇參考文獻 13）——本篇的主張正是對這個缺口的回答之一。(4) KC 之間存在 mAChR-B 媒介的軸突側向調節，是專一性的必要條件（Manoim 2022，參考文獻 18）。(5) 既有的專一性機制清單（稀疏編碼、巧合、資格痕跡、側向抑制、鈣門檻）**都解釋不了為什麼擋掉側向調節會造成那麼強的非專一學習**——這是本篇在討論節自己點出的缺口。

### 二、方法

```mermaid
flowchart TD
  A["① 數學網路模型（de novo）<br/>700 顆 KC，每顆分樹突（萼）與軸突（葉）兩區室<br/>PN 輸入 q_i、萼內適應、葉內互相抑制<br/>MBON⁺（趨近）與 MBON⁻（躲避）<br/>可塑突觸 w_i 在 KC 軸突→MBON⁺<br/>DAN⁻ 收電擊 ＋ MBON⁺ 興奮 ＋ MBON⁻ 抑制"] --> B
  B["四種版本：敲降（無側向抑制）／活動無關（固定抑制）<br/>野生型（抑制 ∝ 1/KC 活動）／過度表現<br/>參數先擬合野生型與敲降的族群鈣動態<br/>模擬古典制約：5 s 氣味 ＋ 12 次電擊；20 次獨立模擬"] --> C
  C["② 非洲爪蟾卵母細胞（Xenopus laevis）<br/>注入 mAChR-B 1 ng ＋ GIRK1/GIRK2 各 200 pg ＋ Gαi3 2 ng<br/>去敏實驗另注 β-arrestin 2 ng ＋ GRK3 1 ng<br/>雙電極電壓箝制，24 mM K⁺ 外液<br/>−80 mV 與 +40 mV 兩個電位各做劑量—反應"] --> D
  D["③ 以 CRISPR-Cas9 做基因組點突變果蠅<br/>mAChR-B R329D／E331P（＝mAChR-B-DP，VID）<br/>兩條 gRNA ＋ 雙股 donor，PAM 位點加沉默突變<br/>注入 nos-Cas9 品系 #54591；PCR 約 600 bp ＋ Sanger 定序確認"] --> E
  E["④ 活體雙光子鈣造影（GCaMP6f）<br/>R71G10-GAL4 驅動，量 γ 葉<br/>20× NA 1.0 水鏡，910 nm，30 Hz<br/>四種氣味，稀釋 10⁻⁵／10⁻³／10⁻¹"] --> F
  F["⑤ 活體 cAMP 造影（G-Flamp1）<br/>浴灌 5 mM 多巴胺；局部吹 0.5 mM ACh<br/>有／無 IAA 氣味兩種條件（IAA 濃度未報告）"] --> G
  G["⑥ 兩種行為讀數（自動化單隻果蠅通道）<br/>通道 50×5×1.3 mm，上下為電擊用 PCB<br/>(a) 學習指數：OCT 與 MCH 各佔半條通道<br/>(b) 氣味價性：單一氣味對礦物油，只訓練一種氣味"] --> H
  H["⑦ 統計：GraphPad Prism 10.4（實驗資料）<br/>Python 3.8.18 statsmodels 0.13.5（模擬資料）<br/>單因子／雙因子 ANOVA ＋ Holm-Šídák；非配對雙尾 t 檢定"]
```

**模型（Methods S1 本庫未取得，以下取自圖 2A 圖說與正文）。** 700 顆 KC，每顆有萼內的樹突區室與葉內的軸突區室，兩者耦合；這個分區室的設計是為了容納「發生在葉內的軸突對軸突側向抑制」。KC 之間在葉內形成**相互**的抑制連結。KC 族群前饋興奮 MBON⁺（媒介趨近）與 MBON⁻（媒介躲避）。可塑的權重 w_i 位於 KC 軸突鈕扣與 **MBON⁺** 之間，在 DAN⁻ 的調節與該鈕扣的同時活動下被抑制。DAN⁻ 另收 MBON⁺ 的興奮與 MBON⁻ 的抑制，構成局部的預測誤差回饋（[[c-prediction-error]]）。模型確保族群稀疏度符合實驗：平均 5% 的 KC 強而可靠反應、另 15% 弱而不可靠。制約協定是 5 秒氣味配 12 次電擊脈衝。**圖 2C 的條件是 CS⁺／CS⁻ 的 KC 活化樣式重疊 40%、學習率 0.12，每格 20 次獨立模擬。**

**電生理（卵母細胞）。** 注入 cRNA 後 3–5 天記錄，Warner OC 725C 雙電極電壓箝制，電極充 3 M KCl、電阻 0.5–2 MΩ；GIRK 電流在 24 mM K⁺ 的外液中量。劑量—反應以 `Y = Bottom + X(Top − Bottom)/(EC50 + X)` 擬合（即希爾係數固定為 1 的形式，Bottom 與 Top 為自由參數）。EC50 的比較用 extra sum-of-squares F 檢定。

**果蠅。** 玉米粉瓊脂培養基、12 小時明暗、25 °C，羽化後 7–10 天使用；**轉殖基因盡量置於 Canton-S 染色體背景上**（見 [[e-canton-s]]）。VID 果蠅以 CRISPR-Cas9 同源導向修復製作：兩條 gRNA、含 R329D（CGA→GAC）與 E331P（GAA→CCG）的雙股 donor，兩個 PAM 位點加沉默突變防止重複切割，donor 兩側再加 gRNA1 辨識位點以促進體內線性化；donor 與 gRNA 以 Golden Gate 組裝，注入表現生殖系 Cas9 的 BDSC #54591 胚胎。突變位於 mAChR-B isoform A（UniProt Q9VHW1）的跨膜區。UAS-mAChR-B-DP 則以 pBID-UASC 質體插入 attP40 著陸位。**發育期對照**用 tub-GAL80ts（[[e-gal80ts]]）：23 °C 養到羽化（GAL80ts 擋住 GAL4），再移到 31 °C 五天讓轉殖基因只在成蟲期表現。

**造影。** 冰上麻醉、固定於自製腔體，開窗、去除氣管；灌流液含 103 mM NaCl、3 mM KCl、5 mM 海藻糖、10 mM 葡萄糖、26 mM NaHCO₃、1 mM NaH₂PO₄、3 mM CaCl₂、4 mM MgCl₂、5 mM TES，pH 7.3，以 95% O₂／5% CO₂ 飽和。氣味以質流控制的載流（0.4 L/min）與刺激流（0.4 L/min）切換，管口距觸角 5 mm；稀釋 10⁻⁵／10⁻³／10⁻¹，到達果蠅的終濃度為 5×10⁻⁶／5×10⁻⁴／5×10⁻²。Ti:Sapphire 雷射 910 nm，20× NA 1.0 水鏡，GaAsP 光電倍增管，30 Hz。**多巴胺浴灌**（方法節明寫 "Dopamine was bath applied"）；局部施加用玻璃吸管貼近蕈狀體葉、以 Harvard PLI-100 微量注射器推出。⚠️ **方法節沒有指名哪些藥物走局部施加這條路**，只列出三種藥（多巴胺、乙醯膽鹼、TTX）。乙醯膽鹼是局部吹送可由圖 6 圖說確認；**TTX 怎麼給，`？待查`**（2026-12-08 更正：本頁原寫「乙醯膽鹼與 TTX 以玻璃微量注射管局部施加」，TTX 那半是本庫推論，原文沒說）。

**行為（兩套，不要混用）。**

| | 第一套：學習指數 | 第二套：氣味價性 |
|---|---|---|
| 用在哪 | 圖 4G、4H，圖 5A–5C | 圖 7B、7C，圖 S6 |
| 訓練期的氣味 | **兩種**（OCT 與 MCH 各佔半條通道），其中一種配電擊 | **一種**（整條通道都是 MCH 或 OCT），配電擊 |
| 測驗 | 再測一次 OCT 對 MCH 的偏好 | 單一氣味對礦物油的偏好 |
| 指標 | 訓練前後對 CS⁺ 的偏好之差 | 該側為空氣時與為氣味時的偏好之差 |
| 時程 | 偏好檢查 2 分 → 訓練 1 分 → 休息 15 分 → 測驗 | 訓練 1 分 → 休息 3 分 → 測驗 |

**統計單位是「一隻果蠅」，不是「一群果蠅」——這在庫內是少數。** 偏好逐字定義為「一隻果蠅待在腔體某一側的時間佔總時間的百分比」，排除標準也逐隻判定，圖 4G、4H 把每一隻都畫成一個點（n ＝ 60–88）。庫內多數行為來源的一個分數由一群果蠅（T 迷宮約 50–150 隻）算出，兩者不可並排比大小，詳見 [[c-performance-index]] 的陷阱 20、21。

兩套共用同一台裝置：20 條聚碳酸酯通道（50 × 5 × 1.3 mm），上下壁為印刷電路板；氣味以 0.3 L/min 通過 10 倍礦物油稀釋液，再與 2.7 L/min 載流混合（終稀釋 100 倍），總流量 3 L/min 分給 20 條通道，每半條約 0.15 L/min；940 nm LED 背光、MAKO CMOS 相機錄影、Python 追蹤、25 °C 恆溫箱。**排除標準：氣味呈現期間進入中央抉擇區少於四次的果蠅全部剔除**（因為不走動的果蠅會被判成完全不學或完全學會）。**行為實驗用雌雄混合的族群。**

⚠️ **電擊電壓在同一篇裡有三個值**：方法節的裝置段寫「PCB 接到 **50 V** 電源」，方法節的訓練段寫「12 次、每次 1.25 秒、**90 V**」，而圖 7A 圖說寫「12 次等距、1.25 秒、**60 V**」。**三者無法同時成立**（50 V 的電源供不出 60 V 或 90 V）。本頁登記三個值並標為單篇自身不一致，不選用任何一個。

### 三、結果

#### 3.1 模型：只有「活動依賴的側向抑制」能同時顧到兩種錯誤（圖 2）

作者先問模型能不能重現 Manoim 2022 的行為事實。四個版本的躲避指數（**封包重算，20 次模擬的平均 ± 標準差**）：

| 模型版本 | CS⁺ | CS⁻ | CS⁺ − CS⁻（本頁計算） |
|---|---|---|---|
| 敲降（無側向抑制） | 0.4234 ± 0.0123 | **0.1222 ± 0.0218** | 0.3012 |
| 活動無關（固定抑制） | **0.3803 ± 0.0113** | 0.0501 ± 0.0168 | 0.3302 |
| 野生型（活動依賴） | 0.4606 ± 0.0116 | 0.0531 ± 0.0215 | 0.4075 |
| 過度表現（活動依賴） | 0.4692 ± 0.0105 | 0.0384 ± 0.0168 | 0.4308 |

敲降版的 CS⁻ 拿到明顯的負價值（非專一學習）；加入固定強度的側向抑制把 CS⁻ 壓下去了，**但 CS⁺ 也從 0.4234 掉到 0.3803**——這就是「專一性以效率為代價」。把抑制改成與 KC 活動成反比（圖 S1F 的乘法項）之後，CS⁻ 仍然被壓住，CS⁺ 反而升到 0.4606。

**本頁要補一個論文沒有明說的點：活動依賴版的 CS⁺（0.4606）不只回到敲降版的水準，而是明顯高過它（0.4234），而且圖 2C 把這一對標了 `****`。** 也就是說在模型裡，側向抑制不是「先扣分再補回來」，它淨增加了 CS⁺ 的學習。論文的敘述框架（抑制只會壓低效率）解釋不了這一點。※ 推論：可能的來源是側向抑制提高了族群稀疏度，使可靠 KC 相對突出；封包的補充圖 S1B–S1D 資料支持方向——稀疏度由敲降的 0.825 升到野生型的 0.932、過度表現的 0.951，CS⁺／CS⁻ 的樣式相關係數由 0.101 降到 0.039 與 0.024。但論文沒有做這個分解，本頁也沒有辦法排除別的解釋。

**另一件要記住的事：非專一學習的強度取決於一個自由參數。** 圖 2C 指定 CS⁺／CS⁻ 的 KC 樣式重疊為 **40%**，而它引用的實測來源（本篇參考文獻 14＝[[s-hige-2015-heterosynaptic-plasticity]]）量到的是 **30% 與 33%**（分母不同的兩個值）。封包的補充圖 S1 跑了三種設定——`random`、指定 30%、指定 40%——實際達成的重疊依序是 **21.22%**、31.70%、41.18%（各 80 列，本庫由 `imposed_overlap` 欄分組重算）。**也就是說隨機指派只有約 21%，而主圖選的是 40%，接近隨機值的兩倍，也是對非專一學習最有利的那一個設定。**

> **2026-12-08 更正（驗收輪抓到）：本段原寫「隨機指派時的實際重疊是 31.37%」。31.37% 是把三種設定 240 列混在一起算的整欄平均，不是隨機那一組。**正確的隨機值是 21.22%。原值會讓讀者以為隨機重疊剛好落在 Hige 2015 的 30–33% 附近——落在那裡的其實是「指定 30%」那一組。**結論（主圖挑了比隨機高的重疊）方向不變，而差距比原本寫的更大。**

封包另有一個區塊（`Figure S1 A-F` 的 E 區，對應補充圖 S1E）給出四個模型版本的躲避指數，CS⁺ 與主圖 2C **逐位相同**（0.4234／0.3803／0.4606／0.4692），CS⁻ 卻一律較低（敲降 **0.0949**、固定抑制 0.0397、活動依賴 0.0414、過度表現 0.0327）。**CS⁺ 不受重疊設定影響、CS⁻ 隨重疊下降，這與「S1E 是較低重疊的那一組」相符，但 `？待查`：該區塊沒有重疊條件欄，封包本身沒說它屬於哪一個設定**（※ 推論的依據就是上面這個樣式）。

#### 3.2 果蠅 mAChR-B 的確是電壓依賴的（圖 3）

在卵母細胞中共表現 mAChR-B 與 GIRK 通道，以 GIRK 電流當讀數。把膜電位由 −80 mV 改為 +40 mV，劑量—反應曲線右移：**EC50 由 516 nM 升到 1,470 nM，2.85 倍，*p* ＝ 0.048（extra sum-of-squares F 檢定）**（以上為論文所報；**本庫由作者自己上傳的封包重算為 *p* ＝ 0.058**，見本節下方）。果蠅 mAChR-B 與哺乳類 M₂R 的全序列同源性只有 32%（僅計完全相同的殘基）或 56%（計入性質相近的置換）。

依哺乳類 M₂R 的前例（把 M₂R 的「N 端殘基 KKDKK」換成 M₁R 的 ELAAL 可廢掉電壓依賴性而保留功能——原文逐字為 "the M2R N-terminal residues, KKDKK"），作者把 mAChR-B 的同源區段 KRSEAK 的 R329 與 E331 換成 mAChR-A 對應的 D301 與 P303，得到 KDSPAK，即 **mAChR-B-DP（VID）**。它的劑量—反應在兩個電位下重合，且與野生型在 −80 mV 的曲線重合（圖 3B 的藍線）——**也就是被鎖在高活性狀態**。兩項對照顯示它不是單純壞掉：飽和乙醯膽鹼下的絕對電流與野生型無異（圖 3C）；β-arrestin 與 GRK3 共表現下的去敏不受影響（圖 S2B–S2D）。

> **2026-12-08 兩處更正（驗收輪抓到）。** (1) 本段原寫這兩個突變在「**第三個細胞內環** N 端」——**全篇沒有 "intracellular loop" 這個詞**（已 `grep`），那是本庫憑記憶補上去的拓撲位置，已刪。論文唯一的拓撲陳述在方法節：「these targeted amino acid changes correspond to residues within the **transmembrane region** of mAChR-B isoform A」。**正文說它同源於 M₂R 的 KKDKK，方法節說它在跨膜區，本篇沒有說明 KRSEAK 落在受體的哪一段，兩者無法從本篇內部對上：`？待查`。** (2) 原本列的第三項對照「劑量—反應的上緣（Top）不變」**是本庫自己加的，論文從未報告 Top**；而且圖 3A 上兩條擬合線的上緣並不重合（本庫重算：−80 mV 的 Top 約 0.97、+40 mV 約 0.94，而 Bottom 差更多，0.39 對 0.22），**只有 10⁵ nM 那一個資料點因為正規化而同為 1**。已刪。

**這一節是整篇最薄的一環，而本庫從封包把它重算出來了。**

> **2026-12-08 更正（驗收輪抓到）：本段原寫「封包裡圖 3A／3B 的原始值不是依卵母細胞對齊排列的……本庫無法重建個別卵母細胞的曲線，也無法重算 EC50 與那個 *p* 值」。這是錯的，而且錯的方式正是本庫最該避免的那一種——「我沒看懂」被寫成「資料做不到」。** 封包的 `Figure 3` 工作表**一欄就是一顆卵母細胞、一列就是一個乙醯膽鹼濃度**；看起來錯落，是因為每顆細胞只測六個濃度裡的四個。

**重算結果（擬合式與論文相同，`Y = Bottom + X(Top − Bottom)/(EC50 + X)`，Top 固定為 1）：**

| 條件 | 卵母細胞數 | 本庫重算 EC50 | 論文 |
|---|---:|---:|---:|
| 野生型 −80 mV | 18 | 542 nM | 516 nM |
| 野生型 +40 mV | 15 | **1,469.8 nM** | **1,470 nM** |
| mAChR-B-DP −80 mV | 25 | 252 nM | 未報告 |
| mAChR-B-DP +40 mV | 24 | 243 nM | 未報告 |

**+40 mV 那一條逐位重現，所以擬合設定幾乎可以確定就是「Top 固定為 1」**（Top 放自由時變成 430／957 nM，差很遠）。DP 的兩條幾乎相同（252 對 243），與論文「去極化不造成位移」的主張一致。

**但那個 *p* 值重現不出來。** 以同一組擬合跑 extra sum-of-squares F 檢定（虛無模型：兩條曲線共用一個 EC50、各自的 Bottom 自由），本庫得到 **F ＝ 3.67，df ＝ (1, 137)，*p* ＝ 0.058**；Top 也放自由時為 *p* ＝ 0.23。**兩種設定都在 0.05 以上，而論文報的是 0.048。** ※ 推論：差異可能來自擬合的加權方式、是否逐顆細胞先擬合再比較、或 Prism 對這個檢定的預設設定；本庫沒有 Table S1（詳細統計），也不知道論文用的是哪一種。**`？待查`：論文的 GraphPad Prism 擬合設定。** 在那之前，本頁對這個 *p* 值的立場是：**它既是整篇唯一直接測到電壓依賴性的證據，也是本庫唯一重算不出來的統計量。**

⚠️ **圖 3A 的 n 範圍與封包不符，這是第八處單篇自身不一致。** 圖說寫 −80 mV「n ＝ 8–13」，而封包逐濃度清點為 **13／8／15／12／15／14**（1、10、10²、10³、10⁴、10⁵ nM），範圍是 **8–15**。其餘三條的範圍（+40 mV 的 9–15、DP 的 8–25 與 11–24）與封包**逐一相符**，所以不是封包多給了沒用到的細胞——是圖說那一個範圍寫錯了。

圖 3C 的樣本數可以核對且相符：封包為 wt −80 mV n ＝ 21、DP −80 mV n ＝ 25、wt +40 mV n ＝ 15、DP +40 mV n ＝ 23，與圖說逐一相同。

#### 3.3 鎖在高活性狀態會壓低 KC 的氣味反應，但不是因為總活性變高（圖 4A–4F）

以 R71G10-GAL4（γ KC 驅動品系，見 [[e-gmr71g10-gal4]]）表現 GCaMP6f，量 γ 葉。VID 果蠅與「過度表現正常受體」的果蠅，**兩者的氣味反應都顯著下降，而且降幅相當**（封包重算，平均 ± 標準誤）：

| 讀數 | 氣味 | 野生型（n ＝ 11） | VID（n ＝ 10） | 過度表現（n ＝ 9） |
|---|---|---|---|---|
| on 反應 ΔF/F | 3-OCT | 1.124 ± 0.155 | 0.527 ± 0.047 | 0.455 ± 0.075 |
| on 反應 ΔF/F | MCH | 1.088 ± 0.151 | 0.518 ± 0.076 | 0.593 ± 0.110 |
| off 反應 ΔF/F | 3-OCT | 0.637 ± 0.064 | 0.309 ± 0.041 | 0.209 ± 0.065 |
| off 反應 ΔF/F | MCH | 0.579 ± 0.064 | 0.346 ± 0.052 | 0.171 ± 0.052 |
| 積分 ∫ΔF/F | 3-OCT | 70.49 ± 9.86 | 35.40 ± 6.62 | 24.45 ± 8.64 |
| 積分 ∫ΔF/F | MCH | 62.44 ± 7.81 | 39.06 ± 6.93 | 26.42 ± 7.22 |

**這個設計是本篇最乾淨的一步**：兩種操作都提高整體 mAChR-B 活性、都壓低整體 KC 反應，但只有 VID 版失去了電壓造成的位移。所以**凡是只出現在 VID 而不出現在過度表現的表型，就不能歸因於「總活性變高」**。

分布分析（圖 4E、4F）是用來分辨兩者的。結論是：過度表現不改變 KC 活性的分布，VID 降低高活性 KC 的機率，敲降則提高。**封包的數值如下（四種氣味各一個值，取平均）：**

| 區間 | 野生型 | VID | 過度表現 | 敲降 |
|---|---|---|---|---|
| 全部（0–2500） | 1.000 | 1.000 | 1.000 | 1.000 |
| 0–100 | 0.788 | 0.862 | 0.831 | 0.448 |
| 0–20 | 0.547 | 0.684 | 0.601 | 0.207 |
| 20–100 | 0.229 | 0.168 | 0.219 | 0.235 |
| **100 以上（＝1 − 0–100，本頁計算）** | **0.212** | **0.138** | **0.169** | **0.552** |

**這張表揭露了一件圖上看不出來的事：圖 4E 的橫軸只畫到 100，而封包裡「全部」那一列的標籤是 `all (0-2500)`。** 也就是說本篇量到的強度分布最高到 2500，**野生型有約 21%、敲降有約 55% 的機率質量落在 100 以上，完全不在圖 4E 的畫面裡，也不在任何一個被量化的區間裡**。而「高活性 KC 變多或變少」正是這一節的結論。在有被量化的 20–100 區間裡，敲降（0.235）只比野生型（0.229）高一點點，圖 4F 也沒有在這兩者之間標星號；**敲降的高活性 KC 真正多出來的部分在 100 以上。** ※ 推論：由此看，圖 4E／4F 的作圖與分箱選擇，低估了敲降與野生型之間的差距，也使 VID 與野生型的差距看起來比全範圍的差距明顯。

⚠️ **封包的敲降那一組有一欄是重複的。** 圖 4E 區塊裡敲降的四條曲線中，前兩欄（101 個強度格）**逐格完全相同**（本庫以欄位比對確認，其餘十二欄兩兩皆不同）；圖 4F 的敲降四個值在 `0-100` 與 `0-20` 兩列也是前兩個相同（0.4267、0.4267；0.1959、0.1959），只有 `20-100` 不同（0.2308、0.2249）。**所以敲降那一組的平均實際上只建立在三個不同的氣味上**，而圖說寫的是四種。**這是封包本身的瑕疵，不是本頁的判讀**，但本頁表中敲降的 0.448／0.207／0.235 都受它影響，引用時要知道。

另要注意：**封包裡圖 4F 每個基因型只有四個值，對應圖說寫的「四種氣味」**，所以該圖的 `****` 是建立在 n ＝ 4 上的（※ 推論：封包只給每個條件四個值，實際檢定用的樣本單位要看本庫未取得的 Table S1）。

#### 3.4 VID 果蠅學得比較差，而過度表現正常受體不會（圖 4G、4H）

學習指數（封包重算）：野生型 **48.70 ± 3.50（n ＝ 60）**，VID **38.18 ± 3.03（n ＝ 65）**，非配對雙尾 t 檢定 **本頁重算 *p* ＝ 0.024**（論文標 `*p < 0.05`）。過度表現正常受體的三組為 43.46 ± 2.78（n ＝ 81）、44.85 ± 3.27（n ＝ 66）、44.15 ± 3.74（n ＝ 68），彼此無差異（本頁重算：三組兩兩比較的 Holm-Šídák 校正後 *p* **全部 ≥ 0.98**，單因子 ANOVA 整體 *p* ＝ 0.95。**2026-12-08 更正：原寫「最小 *p* ＝ 0.99」，是把最大值那一側四捨五入來的**）。

⚠️ **圖 4G 圖說的樣本數與封包相反。** 圖說寫「n（由左至右）：65 and 60」，而圖上由左至右是 wt、VID；封包裡 w1118 有 **60** 筆、mAChR-B-DP 有 **65** 筆。**兩個數字對調了。** 這不影響結論（兩組都在 60–65 之間），但引用 n 時要以封包為準。

**本頁補一個論文沒有並列的比較：KC 反應掉了一半以上（1.124 → 0.527，−53%），學習指數只掉約兩成（48.70 → 38.18，−21.6%）。** 兩個降幅不成比例。※ 推論：這與「可塑性只需要 KC 活動超過某個門檻」相容，也與「行為讀數接近地板／天花板」相容，論文沒有討論；本庫無法分辨。

#### 3.5 效應發生在 KC，不在嗅覺受體神經元（圖 5）

三組救援實驗（封包重算，平均 ± 標準誤；星號為論文所標）：

| 圖 | 組別 | 學習指數 |
|---|---|---|
| 5A | R71G10-GAL4／＋（n ＝ 81） | 43.46 ± 2.78 |
| 5A | UAS-mAChR-B-DP／＋（n ＝ 65） | 43.86 ± 3.49 |
| 5A | **R71G10 > UAS-mAChR-B-DP（n ＝ 88）** | **32.80 ± 2.95**（對兩個親代對照各 `*`） |
| 5B | UAS-mAChR-B；VID（n ＝ 82） | 34.77 ± 3.94 |
| 5B | 71G10-GAL4；VID（n ＝ 80） | 33.08 ± 3.66 |
| 5B | **UAS-mAChR-B／71G10；VID（n ＝ 68）** | **46.98 ± 3.60**（對兩個親代對照各 `*`） |
| 5C | UAS-mAChR-B；VID（n ＝ 82） | 34.77 ± 3.94 |
| 5C | orco-GAL4；VID（n ＝ 83） | 34.50 ± 3.85 |
| 5C | UAS-mAChR-B／orco；VID（n ＝ 82） | 33.85 ± 3.82 |

**本頁替論文做一個它只用「compare Figures 4G and 5A」帶過的驗算**：基因組 VID 造成的降幅是 48.70 → 38.18（−10.5 分，−21.6%），只在 KC 過度表現 VID 受體造成的降幅是 43.46／43.86 → 32.80（−10.7／−11.1 分，−24.6%／−25.2%）。**兩者確實相當**，論文的定性說法成立。

圖 5B 的救援把分數帶回 46.98，**高於兩個親代對照（34.77、33.08）**，而不只是回到對照水準；論文寫 "completely rescued"。發育期對照見圖 S5（本庫未取得圖，但封包有數值）。

**圖 5B 與圖 5C 的第一組也是同一批資料**（`UAS-mAChR-B；VID`，n ＝ 82、平均 34.77 完全相同，封包逐筆同序）。**所以圖 5 的九根柱子裡只有七組是獨立的量測**，而圖上沒有任何標示說明這件事。

**注意圖 5A 與圖 4H 的 R71G10-GAL4／＋ 對照是同一批資料**（n ＝ 81、平均 43.46 完全相同）。這在親代對照共用時是正常作法，但引用時不要當成兩次獨立量測。

#### 3.6 活體直接量：膜電位控制 mAChR-B 對 cAMP 的作用（圖 6）

以 G-Flamp1（單波長 cAMP 螢光感測器）在 R71G10-GAL4 驅動下量 γ KC。先浴灌 5 mM 多巴胺把 cAMP 拉高（經 Dop1R1–Gs，見 [[e-dopamine-receptor]]、[[c-camp-signaling]]），再局部吹 0.5 mM 乙醯膽鹼活化 mAChR-B（Gi/o，降 cAMP）。兩種條件：**不給氣味**（全部 KC 在靜息電位，受體高活性）與**同時給乙酸異戊酯 IAA**（⚠️ **濃度 `？待查`**：正文、圖 6 圖說與圖上都沒有給圖 6 所用 IAA 的稀釋度；方法節只說氣味以 10⁻⁵／10⁻³／10⁻¹ 遞送。2026-12-08 更正：本頁原寫「10⁻¹ 的 IAA」，是本庫自行指定的）（KC 去極化，受體低活性）。

**封包重算（n ＝ 5／組，平均 ± 標準誤）：**

| | 基線 | 多巴胺 | 多巴胺 ＋ 乙醯膽鹼 |
|---|---|---|---|
| 不給氣味 | −0.031 ± 0.031 | 0.713 ± 0.103 | **0.030 ± 0.131** |
| 給氣味 | −0.004 ± 0.030 | 0.708 ± 0.122 | **0.552 ± 0.065** |

比值（ΔF/F 乙醯膽鹼 ÷ ΔF/F 多巴胺，圖 6C）：不給氣味 **0.033 ± 0.158**，給氣味 **0.895 ± 0.201**；本頁重算非配對雙尾 t 檢定 ***p* ＝ 0.0098**，與論文標的 `**p < 0.01` 相符。

**兩個內建對照值得點名：** (1) 多巴胺造成的 cAMP 上升在有無氣味時相同（0.713 對 0.708，圖上標 n.s.）——所以氣味本身不影響 cAMP 的產生，只影響 mAChR-B 的作用；(2) 多巴胺之後再給 IAA 不會讓 cAMP 再上升（圖 6A）。

⚠️ **圖 6 的圖內圖例把兩個狀態寫反了。** 圖上印的是「No Odor - mAChR-B at **low** activity state」與「With Odor - mAChR-B at **high** activity state」，而同一張圖的圖說與正文寫的是相反的：不給氣味＝靜息電位＝**高**活性，給氣味＝去極化＝**低**活性。**整篇論文的論點依賴後者**，所以圖內圖例是印錯的。本頁以 300 dpi 整頁渲染確認過文字（見下方圖 6）。

#### 3.7 行為上，缺損是「學不夠」而不是「學錯」（圖 7、圖 S6）

第二套行為讀數（單一氣味對礦物油的價性）。對 MCH 制約之後（封包重算，平均 ± 標準誤；本頁以合併變異數重算 Holm-Šídák，取與圖上相同的三組配對）：

| 測驗氣味 | 基因型 | 訓練前 | 訓練後 | 本頁重算 |
|---|---|---|---|---|
| **MCH（CS⁺）** | w¹¹¹⁸ | −50.34 ± 1.66（n ＝ 83） | −64.92 ± 2.22（n ＝ 77） | *p* ＝ 6.8×10⁻⁷ `****` |
| **MCH（CS⁺）** | VID | −46.38 ± 1.82（n ＝ 89） | −57.59 ± 2.01（n ＝ 78） | *p* ＝ 8.6×10⁻⁵ `****` |
| MCH 訓練後兩基因型相比 | | | | *p* ＝ 0.0093 `**` |
| **OCT（CS⁻）** | w¹¹¹⁸ | −35.28 ± 2.47（n ＝ 80） | −28.35 ± 1.87（n ＝ 79） | 全部 n.s. |
| **OCT（CS⁻）** | VID | −33.04 ± 2.71（n ＝ 91） | −30.30 ± 2.67（n ＝ 86） | 全部 n.s. |

效應量：MCH 那一組 η² ＝ **0.1433**、OCT 那一組 η² ＝ **0.0128**（論文寫 0.1433 與 0.01282；**本頁由封包獨立重算得到同樣的值**）。結論：VID 果蠅對 CS⁺ 學得顯著比較少（偽陰性），但沒有出現對 CS⁻ 的非專一學習（沒有偽陽性）。把正常受體補回 KC（圖 7C）救回 CS⁺（−51.03 → −61.09，`*`），而 OCT 全部無變化。

**圖 S6（換成對 OCT 制約）的數字比論文的一句「類似結果」要強得多。** 封包重算：

| 測驗氣味 | 基因型 | 訓練前 | 訓練後 | 本頁重算 |
|---|---|---|---|---|
| **OCT（CS⁺）** | w¹¹¹⁸ | −35.19 ± 2.85（n ＝ 117） | −48.50 ± 2.79（n ＝ 117） | *p* ＝ 0.008 `**` |
| **OCT（CS⁺）** | VID | −32.22 ± 3.39（n ＝ 105） | −33.33 ± 4.31（n ＝ 106） | *p* ＝ 0.82 **n.s.** |
| MCH（CS⁻） | w¹¹¹⁸ | −47.99 ± 2.53（n ＝ 70） | −45.86 ± 2.95（n ＝ 71） | n.s. |
| MCH（CS⁻） | VID | −48.05 ± 3.71（n ＝ 70） | −48.24 ± 2.84（n ＝ 71） | n.s. |

**也就是說：以 MCH 為 CS⁺ 時 VID 果蠅仍學得起來（只是比較少），以 OCT 為 CS⁺ 時 VID 果蠅完全沒有學到（價值從 −32.2 變成 −33.3）。** 正文只寫 "Similar results were obtained following aversive conditioning against OCT (Figure S6)"。兩種氣味的缺損程度不同，**而且 OCT 版的缺損是完全的**，這一點論文沒有講出來。※ 本頁的重算基於封包，但對應的圖 S6 本庫沒有取得，星號標法與論文所用的比較集合未知。

### 四、討論

**作者的主張一：mAChR-B 的電壓依賴性是一個開關，讓同一個神經調節訊號對不同活動水準的 KC 產生不同效果。** 證據鏈由強到弱是：活體 cAMP 的直接量測（3.6，最強，效應近乎全有全無，但 n ＝ 5）→ VID 與「過度表現正常受體」的雙向對照（3.3、3.4，設計乾淨，但效應量中等）→ 卵母細胞的 EC50 位移（3.2，是唯一直接測到電壓依賴的實驗，但 *p* ＝ 0.048，而本庫由封包重算為 0.058）→ 模型（3.1，自洽但不是證據）。**評價：中段最強，兩端最弱。** 作者把 3.6 當成「直接量測」是合理的，但 3.6 證明的是「KC 的膜電位改變了 mAChR-B 的作用」，**不能單獨證明那是受體自身的電壓感測器造成的**——去極化同時改變了細胞內鈣、G 蛋白循環與乙醯膽鹼的局部清除。能把這一步釘住的只有 VID 突變，而 VID 突變在活體內的唯一讀數是行為與鈣，不是 cAMP。**論文沒有在 VID 果蠅身上重做圖 6 的 cAMP 實驗**（本頁以 `grep -i 'cAMP'` 逐處核對全文確認；補充圖本庫未取得，但正文沒有引用這樣一張圖）。**這是整篇最醒目的缺口：最直接的量測與最關鍵的突變沒有碰在一起。**

**作者的主張二：這個機制同時降低型一與型二錯誤。** 證據是模型（圖 2C、圖 S1H 的「價性誤差」）加上行為（圖 7）。**評價：行為那一半只覆蓋一半。** 行為實驗顯示 VID 果蠅有偽陰性而沒有偽陽性；**「有偽陽性而沒有偽陰性」那一半來自 Manoim 2022 的敲降實驗，本篇沒有重做**。所以「兩種錯誤都降到最低」在本篇內部只有一半是新資料。

**作者的主張三：GPCR 的電壓依賴性可能是跨物種的學習機制。** 討論節舉 5HT1A 為例：它也是去極化轉低活性，而長期增益（LTP）需要高活動、長期抑制（LTD）多發生在低活動之後，所以高活動神經元裡的 5HT1A 轉低活性、讓 LTP 得以發生。**評價：這是明確標示的推測（原文用 "it is possible that"），本頁照原文的分寸轉述，不要讀成本篇的結論。**

**與本庫既有說法的關係。** 本篇不與庫內任何一頁牴觸，但它改寫了一個隱含前提。[[c-coincidence-detection]] 與 [[t-dopamine-to-plasticity]] 把可塑性寫成「KC 活動 × 多巴胺」的乘積；本篇加進第三個因子——**同一群 KC 彼此之間的膽鹼性抑制，而這個因子的大小又由接收端的膜電位決定**。這等於把乘積寫成「KC 活動 × 多巴胺 × f(KC 膜電位)」，而 f 是遞減的。**庫內既有的可塑性規則（Gkanias 2022、Bennett 2021、Jiang 2021，見 [[c-connectome-model]]）沒有一個包含這一項**，而其中 Bennett 2021 與 Gkanias 2022 分歧的那一點——KC 安靜時突觸會不會動——正好是本篇這個因子最大的地方。※ 推論：本篇的機制在形式上偏向 Bennett 2021（KC 安靜時不動），但本篇量的是 cAMP 不是突觸權重，所以不能用來裁決那一條。

### 五、問題與限制

1. **論文自陳：** 模型的 KC 反應擬合的是族群平均的 ΔF/F，而實驗的活性分布來自原始 F 值、且被量測雜訊拓寬，所以模型與實驗的分布只能做定性比較（正文第 960 頁明說）。
2. **論文自陳：** mAChR-B 在嗅覺受體神經元中也參與氣味去相關（本篇參考文獻 56），可能間接影響學習；作者以 orco-GAL4 救援無效（圖 5C）排除，並引前作說去相關只對混合氣味重要、對純氣味不適用。**本頁的補充：圖 5C 是「補回正常受體無效」，不是「在 ORN 中表現 VID 受體無效」——後者沒有做。**
3. **乙醯膽鹼的活體濃度沒有量。** 整套機制依賴一個窄窗：EC50 在兩個狀態下是 516 與 1,470 nM，**遠高於或遠低於這個範圍時兩個狀態的差別都會消失**。圖 6 用的是局部吹送 0.5 mM（＝500,000 nM）的乙醯膽鹼，比高活性狀態的 EC50 高約三個數量級；作者說在活體內實際到達受體的濃度落在動態範圍內，但**依據是前作（參考文獻 18），本篇沒有給任何數值**。※ **本頁的推論（2026-12-08 以本庫從封包重算的擬合參數重做；原本的版本見下方更正）**：用重算的 −80 mV（Bottom 0.388、EC50 542 nM）與 +40 mV（Bottom 0.215、EC50 1,470 nM）兩條曲線（Top 皆固定為 1）算兩個狀態的反應差：

| 到達受體的乙醯膽鹼 | −80 mV（高活性） | +40 mV（低活性） | 差 | 低／高 |
|---:|---:|---:|---:|---:|
| 100 nM | 0.483 | 0.265 | 0.218 | **0.55**（全域最低） |
| 約 531 nM | 0.690 | 0.422 | **0.267（全域最大）** | 0.61 |
| 1,000 nM | 0.785 | 0.533 | 0.252 | 0.68 |
| 5,000 nM | 0.940 | 0.822 | 0.119 | 0.87 |
| **500,000 nM（＝圖 6 施加的 0.5 mM）** | 0.9993 | 0.9977 | **0.0016（0.16%）** | 0.998 |

**兩個結論。** 第一，若受體附近真的達到 500 µM，兩個狀態只差約 0.2%——與圖 6 的結果完全不相容，所以**到達受體的濃度一定遠低於施加值**，而這個稀釋倍數本篇沒有量。第二（這一條比原本寫的更強）：**無論濃度取多少，兩條曲線的比值都降不到 0.55 以下**，而圖 6C 量到的是 0.033 對 0.895。**所以單靠劑量—反應曲線，任何濃度都生不出圖 6 那種幾乎全有全無的差別。** 要讓兩者相容，還需要「受體活性 → cAMP 讀數」這一步是強烈非線性的（例如 Gi/o 對腺苷酸環化酶的抑制在這個區間已接近飽和），**而本篇沒有量過這條轉換曲線**。

> **2026-12-08 更正（驗收輪抓到）：本條原寫「要得到圖 6 那種幾乎全有全無的差別，到達受體的濃度必須落在約 0.5–1.5 µM」。** 實算之下，1 µM 時兩態為 0.79 對 0.53、0.5 µM 時 0.69 對 0.41，都不是全有全無——**原本的推論指定了一個做不到的濃度窗，正確的結論是「任何濃度都做不到」**。
4. **最直接的量測與最關鍵的突變沒有交會**（見四、主張一）：圖 6 的 cAMP 實驗沒有在 VID 果蠅身上重做。
5. **「KC 活性分布」量的是像素強度。** 圖 4E／4F 的圖說逐字為 "as manifested by pixel intensity at the MB γ lobe"，沒有單顆 KC 的分割；γ 葉是軸突層，像素強度的分布與 KC 活性的分布之間還隔著軸突粗細、密度與對焦深度。本篇最核心的分布結論（哪一種基因型的高活性 KC 比較多）就建立在這條分布上。
6. ***p* ＝ 0.048，而本庫重算為 0.058。** 唯一直接測到電壓依賴性的實驗（圖 3A 的 EC50 位移）勉強低於 0.05，且比較的是曲線參數而非獨立樣本。**本庫從封包重建逐顆卵母細胞的曲線、用論文的擬合式重算，+40 mV 的 EC50 逐位重現（1,469.8 對 1,470），但 F 檢定得到 *p* ＝ 0.058（Top 固定為 1）或 0.23（Top 自由），兩者都在 0.05 以上**（見 3.2）。論文的 Prism 擬合設定沒有交代，Table S1 本庫未取得：`？待查`。**在釐清之前，整篇最關鍵的那個統計結論處於「重算不出來」的狀態。**
7. **只量 γ 葉。** 鈣與 cAMP 都用 R71G10-GAL4，它驅動 γ KC。αβ 與 α′β′ 有沒有同樣的性質沒有測，而庫內 [[s-chan-2026-biased-connectivity-categorization]] 顯示三型 KC 的編碼水準相差約四倍。
8. **行為用雌雄混合的族群**（方法節明寫），沒有分性別報告。
9. **「CS⁻」在第二套行為讀數裡其實是從未呈現過的氣味。** 圖 7A 的協定在訓練期只給一種氣味（整條通道都是 MCH），測驗時才第一次出現 OCT。所以該實驗測到的「非專一學習」是**對新奇氣味的類化**，不是對同場未配對氣味的學習——而正文引言描述 CS⁻「mostly not affected or even receives a positive value」講的是後者。模型（圖 2C）模擬的也是後者（CS⁻ 與 CS⁺ 重疊 40%）。**三處的「CS⁻」不是同一個東西。**
10. **模型與行為的時間尺度不一致。** 模型的制約是 5 秒氣味配 12 次電擊；行為的訓練是 60 秒、12 次電擊（方法節）。12 次電擊壓進 5 秒內與散在 60 秒內，對任何帶有資格痕跡或適應的模型都不是同一件事（見 [[c-eligibility-trace]]、[[c-cs-us-timing]]）。
11. ⚠️ **單篇自身不一致（九處，本頁逐一核對過；第八、九處是 2026-12-08 驗收輪加的）：**
    - **電擊電壓三個值**：50 V（方法節裝置段）、60 V（圖 7A 圖說）、90 V（方法節訓練段）。
    - **圖 2A 圖說寫可塑突觸在 KC 與 MBON⁻ 之間**（"The plastic synapses w_i between KC boutons and MBON⁻ can be depressed"），而正文寫 "enabling depression at the KC-MBON⁺ synapses"，**圖上的 w₁/w₂/wₙ 連線也確實畫到 MBON⁺、而且綠色的「Modulation」楔形指著那些突觸**。本頁採正文與圖：可塑突觸在 KC→MBON⁺。
    - **圖 6 的圖內圖例把高／低活性狀態寫反**（見 3.6）。
    - **圖 4G 圖說的 n 與封包對調**（65／60 應為 60／65，見 3.4）。
    - **"Materials availability" 寫 "This study did not generate new, unique reagents or fly lines"**，而本篇用 CRISPR 做了基因組 VID 品系、又做了 UAS-VID 轉殖品系，兩者在 Key Resources Table 裡都標為 "Generated in-house"。
    - **Key Resources Table 把 Fiji 的出處標成 "Artola et al.⁸¹"**，而參考文獻 81 是 Artola, Bröcher & Singer 1990（視覺皮質的電壓依賴 LTD），Fiji 的原始發表是參考文獻 88（Schindelin et al. 2012）。排版級的錯，但它出現在「工具出處」這一欄（2026-12-08 驗收輪加）。
    - **Key Resources Table 把兩個資料庫的名稱與 DOI 對調**：「Raw and analyzed data … ScienceDB: https://doi.org/10.5281/zenodo.18045004」與「Raw Unprocessed data … Zenodo: https://doi.org/10.57760/sciencedb.34257」——前綴 `10.5281` 是 Zenodo、`10.57760` 是 ScienceDB，正好相反；正文的 "Data and code availability" 段落則是對的。
    - **圖 3A 的 n 範圍寫錯**：圖說寫 −80 mV「n ＝ 8–13」，封包逐濃度清點為 13／8／15／12／15／14，範圍是 **8–15**；同圖其餘三條（+40 mV 的 9–15、DP 的 8–25 與 11–24）與封包逐一相符（見 3.2）。
    - **Key Resources Table 沒有列 G-Flamp1**，而圖 6 全靠它；表裡列了 UAS-cAMPr（Justin Blau 贈）與 TTX，**兩者在正文與七張主圖裡都沒有出現**（本頁 `grep -i 'cAMPr\|TTX'` 核對；它們可能用於本庫未取得的補充圖）。
12. **本頁稽核出來、論文自己沒有處理的問題：圖 4E 只畫到強度 100，而封包顯示分布的全範圍是 0–2500，野生型約 21%、敲降約 55% 的機率質量在 100 以上。** 本節的結論（哪一種基因型的高活性 KC 比較多）談的正是這條右尾，而它既沒有被畫出來，也沒有被分箱量化。在被量化的 20–100 區間裡，敲降與野生型幾乎沒有差別（0.235 對 0.229，圖上這一對沒有星號）。

### 六、未來

**論文自陳的方向：** 把 GPCR 電壓依賴性推廣到其他物種與其他傳遞物質系統（討論節以 5HT1A 與 LTP／LTD 為例），以及把它視為神經疾病的潛在因子與藥物標的。

**本庫關注的後續：** 本篇留下的開口有三個，庫內各有對應的頁可以接。(1) **可塑性規則多了一項，而庫內的三個規則都沒有它**——[[c-connectome-model]] 的三條規則（Gkanias 2022、Bennett 2021、Jiang 2021）全部只有「KC 活動 × 多巴胺」，把 f(KC 膜電位) 加進去會改變哪些預測，是一個現成可做的題目。(2) **三型 KC 的差異**：本篇只量 γ 葉，而 [[s-chan-2026-biased-connectivity-categorization]]（2026-12-08 同日收錄）顯示 αβ／α′β′／γ 的編碼水準相差約四倍、而且只有前兩型表現出食物氣味的偏誤；若 mAChR-B 的電壓依賴性在三型中強度不同，那會直接改寫 [[c-sparse-coding]] 對「稀疏度由誰決定」的說法。(3) **與 APL 的分工**：[[e-apl-neuron]] 是庫內既有的、把 KC 編碼壓稀疏的抑制性神經元（GABA 性、全葉性回饋），而本篇的 mAChR-B 是 KC 對 KC、膽鹼性、逐顆細胞的。**兩者在功能上重疊，庫內沒有任何一篇把它們放在同一個實驗裡比較過。**

**尚未被回答的：** 乙醯膽鹼在蕈狀體葉內的實際濃度與時間過程（限制 3）；VID 果蠅的 cAMP 表型（限制 4）；以及**本篇最大的概念缺口——「不可靠 KC」是一個操作型定義（反應弱、不穩定），沒有人知道同一顆 KC 對不同氣味是不是一律落在同一類**。如果可靠／不可靠是逐氣味而非逐細胞的屬性，那麼「擋住不可靠 KC 的學習」就不是擋住一群固定的細胞，而是逐次重新決定——本篇的機制剛好能做到這件事，但論文沒有把這一點講出來。

---

## 圖

**授權提醒：本篇為 CC BY-NC-ND 4.0，禁止改作，所以以下每一張圖都是整張原樣重製，沒有裁出任何分格、沒有改色、沒有加標註。**（2026-12-08 驗收輪逐張比對整頁渲染確認；圖 1 原本左緣與圖內最左的文字切齊、削到 "Reliable"／"Non-reliable" 的第一個字母外緣，已重抽並在四周留白。）

**標「摘錄」的圖說省略了什麼：** 圖 4 省略部分統計描述；圖 5、6、7 省略的是原文重複出現的 `For detailed statistical analysis, see Table S1.`（圖 5 三處、圖 6 兩處、圖 7 兩處）。**Table S1 本庫未取得**，所以本頁所有 *p* 值不是論文報的，而是由封包重算的。 要指某一格時在文字裡寫出格號。

### 圖 1：四種基因型下側向調節的差別（示意圖）

![Figure 1：四種基因型下 KC 軸突側向調節的示意](../../assets/manoim2026-fig1.jpg)

<small>圖片出處：Manoim Wolkovitz JE, Tunc IA, Tauber M, et al. *Current Biology* 36:954–967.e4 (2026)，Figure 1。© 2026 The Authors，CC BY-NC-ND 4.0；整張原樣重製，未改作。全文見 [PMC12948350](https://pmc.ncbi.nlm.nih.gov/articles/PMC12948350/)。</small>

> **原圖說（Figure 1）：** Schematic representation of the experimental system. Schematic representation of the four different options of the experimental system. mAChR-B knockdown results in no lateral KC axonal neuromodulation. A VID mAChR-B results in uniform strong lateral neuromodulation. In WT flies that have a voltage-dependent mAChR-B, a differential neuromodulation is obtained. In inactive KCs (or with low activity), mAChR-B resides in a high-activity state and exerts strong neuromodulation. In strongly active KCs, mAChR-B shifts to a low-activity state and exerts only weak neuromodulation. In flies with overexpression of a WT voltage-dependent mAChR-B, the differential neuromodulation is still maintained, as mAChR-B can shift to its low-activity state.

**圖說中譯：** 實驗系統的示意圖。四種情況的示意。mAChR-B 敲降導致完全沒有 KC 軸突的側向神經調節。電壓無關（VID）的 mAChR-B 導致一致而強烈的側向神經調節。在具有電壓依賴 mAChR-B 的野生型果蠅中，得到的是差別化的神經調節：在不活躍（或低活性）的 KC 裡，mAChR-B 處於高活性狀態，施加強烈的神經調節；在強烈活躍的 KC 裡，mAChR-B 轉為低活性狀態，只施加微弱的神經調節。在過度表現野生型、電壓依賴 mAChR-B 的果蠅中，差別化的神經調節仍然維持，因為 mAChR-B 仍能轉到低活性狀態。

**解讀：**

1. **這張圖是整篇的論證骨架，而它的關鍵訊息藏在顏色而不是文字裡。** 圖例只有兩行（藍＝低活性狀態、紅＝高活性狀態），但四欄的全部差別就在哪些 mAChR-B 是藍的、哪些是紅的：敲降欄**一個受體都沒有**；VID 欄上下皆紅；**野生型欄與過度表現欄都是「可靠 KC 上藍、不可靠 KC 上紅」，差別只在過度表現欄每一格畫了兩個受體而不是一個**。所以「有沒有同時出現藍與紅」只分得出 {野生型、過度表現} 與 {敲降、VID} 兩組，分不出野生型與過度表現——**後兩者的差別在數量，不在顏色，而本篇正是靠這一點把「總活性變高」與「位移消失」分開的**（見 3.3）。

    > **2026-12-08 更正（驗收輪抓到）：本條原寫「野生型那一欄是唯一『上藍下紅』的」，而緊接著又寫「過度表現欄上藍下紅但各多畫一個受體」——同一條裡自相矛盾。** 以 300 dpi 重看圖 1 確認：野生型與過度表現兩欄都是上藍下紅。
2. **敲降欄的不可靠 KC 標的是「Reduced plasticity」而不是「No plasticity」，而那一點殘餘正是整個故事的起點。** 非專一學習來自這些 KC 仍然會改變，只是改得少；圖上用「減少」兩個字帶過，很容易被讀成「牠不學」。**如果牠真的不學，就不會有 Manoim 2022 的表型，本篇也就不存在。**
3. **四欄裡只有三欄對應本篇做過的果蠅。** 敲降（第一欄）的資料來自參考文獻 18（Manoim 2022），**本篇沒有重做敲降的行為實驗**；本篇做的是 VID、野生型與過度表現。圖 4E／4F 的分布分析確實包含敲降果蠅，所以「本篇完全沒做敲降」並不成立——**做了造影，沒做行為。**
4. **每一欄畫三個 KC 軸突末梢，但「Reliable KCs」這個標籤涵蓋上面兩個、「Non-reliable KCs」只涵蓋最下面一個**，而 Dop1R 與結果標籤只畫在下面兩個上。最上面那個只畫了動作電位符號，沒有受體也沒有結果——它存在的作用是提供側向輸入的來源。這一點圖說沒有說明。
5. **示意圖把「高活性／低活性」畫成兩種離散狀態，而圖 3A 量到的是一條連續的劑量—反應曲線位移。** 真實的量是連續的：膜電位越正，同一濃度乙醯膽鹼的效果越小。**兩色的畫法方便理解，但會讓人以為存在一個閾值，而論文沒有給任何閾值。**

### 圖 2：網路模型與四種版本的學習表現

![Figure 2：蕈狀體網路模型與四種版本的躲避指數](../../assets/manoim2026-fig2.jpg)

<small>圖片出處：Manoim Wolkovitz JE, Tunc IA, Tauber M, et al. *Current Biology* 36:954–967.e4 (2026)，Figure 2。© 2026 The Authors，CC BY-NC-ND 4.0；整張原樣重製，未改作。全文見 [PMC12948350](https://pmc.ncbi.nlm.nih.gov/articles/PMC12948350/)。</small>

> **原圖說（Figure 2）：** Activity-dependent lateral inhibition enhances learning performance in a network model. (A) Schematic representation of the mathematical network model. Each of the 700 KCs is modeled by a dendritic compartment in the MB calyx that is coupled to its axonal compartment in the lobe. KCs receive olfactory input via the projection neuron synapses (q_i) in the calyx. Adaptation processes in the calyx compartment shape the KC odor responses in the calyx and in the lobe boutons. In the MB lobe, KCs form reciprocal inhibitory connections to exert lateral inhibition. The KC population makes feedforward excitatory connections onto the approach-mediating MBON⁺ and the avoidance-mediating MBON⁻. The plastic synapses w_i between KC boutons and MBON⁻ can be depressed under the neuromodulatory influence of the DAN⁻ and coincident activity in the respective KC bouton, allowing the model to form associative memories. During the simulated conditioning protocol, the DAN⁻ is activated by an aversive shock stimulus. In addition, the DAN⁻ receives excitatory input from the MBON⁺ and inhibitory input from the MBON⁻. This establishes a local neuromodulatory feedback motif that allows for the local computation of a prediction error signal in the DAN⁻. (B) Population activity of KCs for model simulations (dashed lines) and experimental data (solid lines) in response to a 5-s-long odor stimulation (green bar). Model parameters were fitted to replicate the experimental Ca²⁺-imaging data in WT flies (black, activity-dependent lateral inhibition) and in the knockdown condition (purple, no lateral inhibition data). The activity-independent lateral inhibition model (red) is identical to the WT model but with constant lateral inhibition, independent of the postsynaptic KC activity. In the overexpression model (blue, activity-dependent lateral inhibition), inhibition strength was adjusted to yield an activity trace similar to that of the lateral inhibition model. (C) Avoidance index resulting from the simulation of the classical conditioning paradigm for the CS⁺ and CS⁻ odors (left and right, respectively) and for the four model variants as indicated (knockdown, no lateral inhibition; WT, activity-dependent lateral inhibition, activity-independent lateral inhibition; and overexpression, activity-dependent lateral inhibition). Error bars indicate standard deviation around the mean across 20 simulations of independent model instances. The overlap between the activation patterns of the KC population for CS⁻ and CS⁺ stimulation was 40%, and the learning rate was 0.12. ****p ≤ 0.0001 (one-way ANOVA for each odor with Tukey's HSD). See Table S1 for detailed statistical analysis. See also Figure S1.

**圖說中譯：** 活動依賴的側向抑制在網路模型中提升學習表現。(A) 數學網路模型的示意。700 顆 KC 的每一顆都以蕈狀體萼內的樹突區室建模，並與其葉內的軸突區室耦合。KC 在萼內經由投射神經元的突觸（q_i）接收嗅覺輸入。萼區室內的適應歷程形塑 KC 在萼與葉鈕扣中的氣味反應。在蕈狀體葉內，KC 形成相互的抑制連結以施加側向抑制。KC 族群對媒介趨近的 MBON⁺ 與媒介躲避的 MBON⁻ 形成前饋興奮連結。KC 鈕扣與 MBON⁻ 之間的可塑突觸 w_i，可在 DAN⁻ 的神經調節影響與該 KC 鈕扣的同時活動之下被抑制，使模型能形成聯結式記憶。在模擬的制約協定中，DAN⁻ 被嫌惡的電擊刺激活化。此外，DAN⁻ 接收 MBON⁺ 的興奮輸入與 MBON⁻ 的抑制輸入。這建立了一個局部的神經調節回饋模體，讓 DAN⁻ 可以局部計算預測誤差訊號。(B) KC 的族群活性，模型模擬（虛線）與實驗資料（實線），對 5 秒長的氣味刺激（綠色橫條）的反應。模型參數擬合為重現野生型果蠅（黑色，活動依賴的側向抑制）與敲降條件（紫色，無側向抑制資料）的鈣造影實驗資料。活動無關的側向抑制模型（紅色）與野生型模型相同，但側向抑制為固定值，與突觸後 KC 的活動無關。在過度表現模型（藍色，活動依賴的側向抑制）中，抑制強度被調整到產生與側向抑制模型相似的活性軌跡。(C) 古典制約範式模擬所得的躲避指數，分別對 CS⁺ 與 CS⁻ 氣味（左、右）以及四種模型版本（敲降，無側向抑制；野生型，活動依賴的側向抑制；活動無關的側向抑制；以及過度表現，活動依賴的側向抑制）。誤差棒為 20 次獨立模型實例模擬的平均值周圍的標準差。CS⁻ 與 CS⁺ 刺激下 KC 族群活化樣式的重疊為 40%，學習率為 0.12。****p ≤ 0.0001（對每種氣味做單因子 ANOVA 加 Tukey's HSD）。詳細統計分析見 Table S1。另見 Figure S1。

**解讀：**

1. ⚠️ **圖說與圖、與正文三處對不上同一件事：可塑突觸接在誰身上。** 圖說寫 "between KC boutons and MBON⁻"，但 A 格裡標 w₁/w₂/wₙ 的黑線明確畫到 **MBON⁺**，而且綠色的 Modulation 楔形正指著那些突觸；正文也寫 "enabling depression at the KC-MBON⁺ synapses"。**功能上只有後者說得通**：嫌惡學習要讓果蠅躲開，必須削弱驅動趨近的 MBON⁺。本頁採正文與圖。
2. **B 格最該看的不是擬合得多好，而是擬合不到的地方。** 實線（實驗）在氣味結束後有一個明顯的「off」峰，再慢慢衰減七秒以上；虛線（模型）在氣味結束時直接掉到零，沒有 off 反應，也沒有長尾。**而 off 反應不是細節——圖 4C 整格就是在量它，而且 VID 與過度表現在 off 反應上的降幅比 on 反應更大。** 模型完全沒有這個成分，所以模型與圖 4C 的結果之間沒有連結。
3. **C 格 CS⁺ 這一邊的排序，比論文敘述的多走了一步。** 論文說側向抑制「壓低了 CS⁺ 的學習」，對應的是活動無關版（0.380）低於敲降版（0.423）。但野生型版（0.461）**高於**敲降版，而圖上這一對標了 `****`。**在模型裡，活動依賴的側向抑制不只是把代價補回來，而是淨賺。** 論文的文字沒有提這件事。
4. **CS⁺ 與 CS⁻ 共用同一條 y 軸，而這讓 CS⁻ 那一半被壓扁。** C 格只有一個座標區、一條縱軸（**2026-12-08 更正：本條原寫「四格裡有三格共用同一個 y 軸範圍」，圖上沒有四格**）。縱軸的上限由 CS⁺ 那一組（0.38–0.47）決定，而 CS⁻ 那一組全部落在 0.03–0.12，於是「敲降的 CS⁻ 是其他三組的兩到三倍」在圖上只表現為一截很短的柱子高度差。**本篇最重要的那個效應，在圖上是視覺最弱的那一個。**
5. **重疊 40% 是一個設定，不是量測，而且它比論文引用的實測值高。** 圖說把它寫在最後一句，容易被略過；但 CS⁻ 柱子的高度直接由它決定。參考文獻 14（[[s-hige-2015-heterosynaptic-plasticity]]）量到的是 30% 與 33%；**封包裡隨機指派實際得到的是 21.22%**，也就是主圖選的 40% 接近隨機值的兩倍（**2026-12-08 更正：本條原寫 31.37%，那是三種設定混算的整欄平均**）。封包另一個區塊（對應補充圖 S1E）敲降的 CS⁻ 是 0.095 而不是主圖的 0.122，但那個區塊沒有標示它屬於哪一個重疊設定：`？待查`。

### 圖 3：mAChR-B 在卵母細胞中的電壓依賴性

![Figure 3：mAChR-B 的劑量—反應曲線在去極化時右移](../../assets/manoim2026-fig3.jpg)

<small>圖片出處：Manoim Wolkovitz JE, Tunc IA, Tauber M, et al. *Current Biology* 36:954–967.e4 (2026)，Figure 3。© 2026 The Authors，CC BY-NC-ND 4.0；整張原樣重製，未改作。全文見 [PMC12948350](https://pmc.ncbi.nlm.nih.gov/articles/PMC12948350/)。</small>

> **原圖說（Figure 3）：** mAChR-B is voltage dependent. (A) Dose-response curves for WT mAChR-B-evoked GIRK currents in oocytes at −80 mV (black; n = 8–13) and +40 mV (red; n = 9–15). The curve at the depolarized membrane potential is shifted to the right, indicating a lower activity state. Data are presented as mean ± SEM. (B) Dose-response curves for mAChR-B-DP-evoked GIRK currents in oocytes at −80 mV (black; n = 8–25) and +40 mV (red; n = 11–24). Depolarization does not induce a shift in the dose-response curve. mAChR-B-DP appears to be in the high-activity state, as indicated by its overlap with the dose-response curve of WT mAChR-B at −80 mV (blue line). Data are presented as mean ± SEM. (C) Absolute current values of WT mAChR-B and mAChR-B-DP for ACh evoked currents in oocytes at −80 mV (left; black: n = 21 and 25, respectively) and +40 mV (right; red: n = 15 and 23, respectively). No significant differences are observed between conditions, indicating that the receptor's maximal activity is not impaired. Data are presented as mean ± SEM (unpaired two-tailed t test). These are unnormalized values corresponding to 10⁴ nM ACh from (A) and (B). For detailed statistical analysis, see Table S1. See also Figure S2.

**圖說中譯：** mAChR-B 具有電壓依賴性。(A) 卵母細胞中由野生型 mAChR-B 引發的 GIRK 電流的劑量—反應曲線，分別在 −80 mV（黑；n = 8–13）與 +40 mV（紅；n = 9–15）。去極化膜電位下的曲線右移，表示處於較低的活性狀態。資料以平均 ± 標準誤表示。(B) 由 mAChR-B-DP 引發的 GIRK 電流的劑量—反應曲線，在 −80 mV（黑；n = 8–25）與 +40 mV（紅；n = 11–24）。去極化不造成劑量—反應曲線的位移。mAChR-B-DP 看來處於高活性狀態，由它與野生型 mAChR-B 在 −80 mV 的劑量—反應曲線重合（藍線）可見。資料以平均 ± 標準誤表示。(C) 卵母細胞中野生型 mAChR-B 與 mAChR-B-DP 對乙醯膽鹼引發電流的絕對電流值，在 −80 mV（左；黑：分別 n = 21 與 25）與 +40 mV（右；紅：分別 n = 15 與 23）。各條件之間未觀察到顯著差異，表示受體的最大活性未受損。資料以平均 ± 標準誤表示（非配對雙尾 t 檢定）。這些是未正規化的值，對應 (A) 與 (B) 中 10⁴ nM 的乙醯膽鹼。詳細統計分析見 Table S1。另見 Figure S2。

**解讀：**

1. **A 格真正的訊息不只是曲線右移，還有曲線的下緣不同。** 黑線（−80 mV）在最低濃度（10⁰ nM）就已經在最大值的約 0.37，紅線（+40 mV）只有約 0.20。擬合式 `Y = Bottom + X(Top − Bottom)/(EC50 + X)` 的 Bottom 是自由參數，所以「右移」與「下緣下降」是一起擬出來的兩件事，論文只報告了 EC50。**兩條曲線的上緣則收在同一點**——這正是 C 格要證明的。
2. **「最大效力不變、只有效價改變」這件事，決定了這個機制在活體裡能不能起作用。** 如果葉內的乙醯膽鹼濃度遠高於 1,470 nM，兩個狀態都飽和，開關等於不存在。圖 6 的局部吹送濃度是 500,000 nM；論文對這個三個數量級的落差只說「在活體內會落在動態範圍內」並引前作，**本篇沒有給數字**。這是整篇最重要的未測量量（見問題與限制 3）。
3. **C 格比較的是「wt 對 DP」，不是「−80 mV 對 +40 mV」。** 兩個子圖的縱軸都是 0–2 µA，看起來 +40 mV 那一組整體偏低（封包：wt 465 對 364 nA、DP 434 對 299 nA），但那是 GIRK 這種內向整流通道在正電位下本來就會出現的，**不是受體活性的指標**，論文也沒有拿它做任何宣稱。**把這一點讀錯，就會把一個通道性質誤認成受體缺陷。**
4. **A 格的 *p* ＝ 0.048 是整篇最細的一環（而本庫重算為 0.058，見 3.2），而它在圖上完全看不到**——圖上沒有標星號，數值只寫在正文。讀圖的人會以為兩條分得很開的曲線是強證據；實際上兩條曲線在 10³ nM 處的誤差棒相當大且幾乎相接（0.71 ± 0.08 對 0.55 ± 0.12），10² nM 處則分得很開（0.55 ± 0.04 對 0.33 ± 0.05）（**2026-12-08 更正：原寫兩個濃度處都「相鄰」**）。
5. **封包幫不上這一格。** 圖 3A／3B 的原始值在 Excel 裡是逐列左靠排列、不依卵母細胞對齊，無法還原個別曲線，所以 EC50 與那個 *p* 值本庫重算不了。圖 3C 則四個樣本數（21、25、15、23）與圖說完全相符。

### 圖 4：VID 與過度表現的鈣造影、活性分布與學習

![Figure 4：VID 與過度表現對 KC 氣味反應、活性分布與學習指數的影響](../../assets/manoim2026-fig4.jpg)

<small>圖片出處：Manoim Wolkovitz JE, Tunc IA, Tauber M, et al. *Current Biology* 36:954–967.e4 (2026)，Figure 4。© 2026 The Authors，CC BY-NC-ND 4.0；整張原樣重製，未改作。全文見 [PMC12948350](https://pmc.ncbi.nlm.nih.gov/articles/PMC12948350/)。</small>

> **原圖說（Figure 4，摘錄）：** mAChR-B-DP VID effect arises from a lack of shift of the dynamic range. (A) ΔF/F of GCaMP6f signal in control (black, R71G10-GAL4 > UAS-GCaMP6f), VID mAChR-B-DP flies (magenta, R71G10-GAL4 > UAS-GCaMP6f; mAChR-B-DP VID), and mAChR-B overexpression flies (blue, R71G10-GAL4 > UAS-GCaMP6f, UAS-mAChR-B), during presentation of odor pulses (OCT and MCH, as designated, horizontal lines). Data are mean (solid line) ± SEM (shaded area). (B–D) Peak "on" response (B), peak "off" response (C), and the integral of the odor response (D) of the traces presented in (A) (mean ± SEM, OCT, and MCH, as designated). Both the VID mAChR-B-DP and mAChR-B overexpression flies show a significant decrease in odor responses compared with the control group. This decrease was observed for both odors and in all modes of analysis. n for OCT and MCH for control, VID mAChR-B-DP, and mAChR-B overexpression, respectively: 11, 11, 10, 10, 9, and 9. *p < 0.05, **p < 0.01, ***p < 0.001, ****p < 0.0001 (one-way ANOVA with Holm-Šídák correction for multiple comparisons). (E and F) The distribution of KC activity as manifested by pixel intensity at the MB γ lobe during an odor pulse for control (black), VID mAChR-B-DP (magenta), mAChR-B overexpression (blue), and mAChR-B knockdown (purple) flies, and data are mean (solid line) ± SEM (shaded area) of the four odors tested (E), along with the integral of the distribution (F, mean ± SEM). mAChR-B overexpression did not change the activity distribution and had no effect compared with the activity distribution of flies with a VID mAChR-B-DP that showed a reduced probability of highly active KCs or compared with mAChR-B knockdown flies that showed an increased probability of highly active KCs. (G) Learning scores in VID mAChR-B-DP flies compared with WT flies. VID mAChR-B-DP caused reduced learning capabilities compared with control (mean ± SEM), n (left to right): 65 and 60; *p < 0.05 (unpaired two-tailed t test). (H) Learning scores in flies with mAChR-B overexpression driven by R71G10-GAL4. mAChR-B overexpression did not affect learning capabilities compared with controls (mean ± SEM), n (left to right): 81, 66, and 68 (one-way ANOVA with Holm-Šídák's correction for multiple comparisons). For detailed statistical analysis, see Table S1. See also Figures S3 and S4.

**圖說中譯（摘錄）：** mAChR-B-DP 的 VID 效應源自動態範圍沒有位移。(A) 對照（黑，R71G10-GAL4 > UAS-GCaMP6f）、VID mAChR-B-DP 果蠅（洋紅）與 mAChR-B 過度表現果蠅（藍）在氣味脈衝（OCT 與 MCH，如標示，橫線）期間 GCaMP6f 訊號的 ΔF/F。資料為平均（實線）± 標準誤（陰影）。(B–D) (A) 中軌跡的峰值「on」反應 (B)、峰值「off」反應 (C) 與氣味反應的積分 (D)。VID mAChR-B-DP 與 mAChR-B 過度表現果蠅的氣味反應都比對照組顯著下降。這個下降在兩種氣味與全部分析方式中都觀察到。對照、VID mAChR-B-DP 與 mAChR-B 過度表現的 OCT 與 MCH 的 n 依序為：11、11、10、10、9、9。*p < 0.05、**p < 0.01、***p < 0.001、****p < 0.0001（單因子 ANOVA 加 Holm-Šídák 多重比較校正）。(E 與 F) 氣味脈衝期間蕈狀體 γ 葉的像素強度所呈現的 KC 活性分布，分別為對照（黑）、VID mAChR-B-DP（洋紅）、mAChR-B 過度表現（藍）與 mAChR-B 敲降（紫）果蠅；資料為所測四種氣味的平均（實線）± 標準誤（陰影）(E)，以及該分布的積分 (F，平均 ± 標準誤)。mAChR-B 過度表現沒有改變活性分布，與具有 VID mAChR-B-DP（高活性 KC 的機率降低）或 mAChR-B 敲降（高活性 KC 的機率升高）的果蠅相比亦無效應。(G) VID mAChR-B-DP 果蠅與野生型果蠅的學習分數。VID mAChR-B-DP 造成學習能力下降（平均 ± 標準誤），n（由左至右）：65 與 60；*p < 0.05（非配對雙尾 t 檢定）。(H) 以 R71G10-GAL4 驅動 mAChR-B 過度表現的果蠅的學習分數。mAChR-B 過度表現與對照相比不影響學習能力（平均 ± 標準誤），n（由左至右）：81、66、68（單因子 ANOVA 加 Holm-Šídák 多重比較校正）。詳細統計分析見 Table S1。另見 Figure S3 與 S4。

**解讀：**

1. **E 格畫到強度 100 為止，但分布不是到 100 為止。** 封包裡 F 格第一列的標籤逐字是 `all (0-2500)`，而四個基因型的 `all` 都等於 1、`0-100` 卻只有 0.45–0.86。**換算出來：強度 100 以上的機率質量，野生型約 21%、VID 約 14%、過度表現約 17%、敲降約 55%。** 這一段既不在 E 格的畫面裡，也不在 F 格任何一個被量化的區間裡——**而本格的結論正是關於這條右尾。**
2. **承上，F 格裡被量化的「高活性」區間（20–100）其實分不開敲降與野生型。** 封包值為敲降 0.235、野生型 0.229，圖上這一對也沒有標星號；20–100 區間裡的三個 `****` 全部是「別人對 VID」。**所以「敲降的高活性 KC 變多」這個結論在被量化的區間裡沒有支持，它的支持在未被量化的 100 以上。** 方向與論文一致，但證據的位置和論文呈現的不一樣。
3. **E 格的內插小圖是全圖最容易被略過、也最關鍵的一格。** 主圖裡四條線在 30 以上幾乎重疊成一條；只有放大之後才看得出排序是紫（敲降）> 黑（野生型）> 藍（過度表現）> 紅（VID）。**主圖的視覺印象（紅線峰最高、紫線峰最低）講的是低強度那一端，與結論的方向剛好相反。**
4. **A 格的軌跡有兩個峰，而第二個峰（off 反應）在三種基因型間的相對降幅比第一個峰更大**（封包：OCT 的 on 反應 1.124 → 0.455，剩 40%；off 反應 0.637 → 0.209，剩 33%）。論文把 B、C、D 當成同一件事的三種算法（圖說逐字：in all modes of analysis），**但 off 反應在模型裡根本不存在**（圖 2B 的虛線沒有 off 成分），所以這三格不是等價的。
5. ⚠️ **G 格圖說的 n 與封包對調。** 圖說寫「n（由左至右）：65 and 60」，x 軸由左至右是 wt、VID；封包裡 w1118 是 60 筆、mAChR-B-DP 是 65 筆。
6. **拿本圖自己的數字算一個論文沒算的量：鈣反應掉了 53%，學習只掉 21.6%。** （1.124 → 0.527 與 48.70 → 38.18，皆為封包重算。）兩者差了超過兩倍。※ 推論：這表示 KC 的鈣訊號與行為輸出之間不是線性的，可能存在門檻或飽和；論文沒有討論，本庫也無法分辨是哪一種。**但它直接關係到怎麼解讀 H 格的陰性結果**——過度表現同樣把鈣壓低了一半以上卻完全不影響學習，如果關係是線性的，那會是個矛盾。
7. **「高活性 KC」這個說法的量測單位不是 KC。** E、F 兩格的圖說逐字是 "The distribution of KC activity as manifested by **pixel intensity** at the MB γ lobe"——量的是 γ 葉影像的**像素強度**，沒有把單顆 KC 分割出來。γ 葉是軸突層，一顆 KC 的軸突在這個切面上占多個像素，不同 KC 的軸突也可能重疊，**所以像素強度的分布不等於 KC 活性的分布**（粗細不均的軸突、對焦深度與軸突密度都會進到這條分布裡）。論文第 960 頁自己也提到實驗分布「被量測雜訊拓寬」、只能與模型做定性比較。本頁照原文寫「高活性 KC」，但引用時要知道它的依據是像素。

### 圖 5：效應發生在 KC

![Figure 5：在 KC 而非嗅覺受體神經元中表現正常受體才能救回學習](../../assets/manoim2026-fig5.jpg)

<small>圖片出處：Manoim Wolkovitz JE, Tunc IA, Tauber M, et al. *Current Biology* 36:954–967.e4 (2026)，Figure 5。© 2026 The Authors，CC BY-NC-ND 4.0；整張原樣重製，未改作。全文見 [PMC12948350](https://pmc.ncbi.nlm.nih.gov/articles/PMC12948350/)。</small>

> **原圖說（Figure 5，摘錄）：** mAChR-B voltage-dependent effect on learning and memory occurs in KCs. (A) Learning scores in flies with overexpression of UAS-VID mAChR-B-DP driven by R71G10-GAL4. VID mAChR-B-DP overexpression resulted in reduced learning scores compared with parental controls (mean ± SEM), n (left to right): 81, 65, and 88; *p < 0.05 (one-way ANOVA with Holm-Šídák's correction for multiple comparisons). (B) Learning scores in flies with overexpression of WT UAS-mAChR-B driven by R71G10-GAL4 on the background of VID mAChR-B-DP flies. Overexpression of a WT mAChR-B in γ KCs rescued learning capabilities, which are impaired in parental controls (mean ± SEM), n (left to right): 82, 80, and 68; *p < 0.05 (one-way ANOVA with Holm-Šídák's correction for multiple comparisons). (C) Learning scores in flies with overexpression of WT UAS-mAChR-B driven by orco-GAL4 on the background of VID mAChR-B-DP flies. Overexpression of a WT mAChR-B in ORNs did not rescue learning capabilities (mean ± SEM), n (left to right): 82, 83, and 82 (one-way ANOVA with Holm-Šídák's correction for multiple comparisons). See also Figure S5.

**圖說中譯：** mAChR-B 的電壓依賴效應發生在 KC。(A) 以 R71G10-GAL4 驅動 UAS-VID mAChR-B-DP 過度表現的果蠅的學習分數。VID mAChR-B-DP 過度表現造成學習分數比親代對照下降（平均 ± 標準誤），n（由左至右）：81、65、88；*p < 0.05（單因子 ANOVA 加 Holm-Šídák 多重比較校正）。(B) 在 VID mAChR-B-DP 背景上，以 R71G10-GAL4 驅動野生型 UAS-mAChR-B 過度表現的果蠅的學習分數。在 γ KC 中過度表現野生型 mAChR-B 救回了在親代對照中受損的學習能力（平均 ± 標準誤），n（由左至右）：82、80、68；*p < 0.05（單因子 ANOVA 加 Holm-Šídák 多重比較校正）。(C) 在 VID mAChR-B-DP 背景上，以 orco-GAL4 驅動野生型 UAS-mAChR-B 過度表現的果蠅的學習分數。在 ORN 中過度表現野生型 mAChR-B 沒有救回學習能力（平均 ± 標準誤），n（由左至右）：82、83、82（單因子 ANOVA 加 Holm-Šídák 多重比較校正）。另見 Figure S5。

**解讀：**

1. **A 格與圖 4G 是本篇最重要的一對比較，而它們被分在兩張圖上。** 兩者問的是同一件事（鎖住電壓依賴性會不會害到學習），只是一個用基因組編輯、一個用 KC 專一的過度表現。本頁替論文補上驗算：基因組 VID 的降幅是 −10.5 分（−21.6%），KC 專一表現 VID 的降幅是 −10.7 與 −11.1 分（−24.6% 與 −25.2%）。**論文只寫 "generated the same reduction"，沒有給數字；兩者確實相當。**
2. **B 格的救援超過了對照水準，而不只是回到對照水準。** 救援組 46.98 對親代 34.77 與 33.08。論文寫 "completely rescued"。※ 推論：過度表現帶來的受體量多於內源量，若電壓依賴性是真的，額外的受體在活躍 KC 裡仍會讓路、在安靜 KC 裡加強抑制，淨效果可能略優於野生型——這與圖 2C 的模型預測（過度表現版 0.4692 略高於野生型 0.4606）方向一致。論文沒有把這一點說出來。
3. **C 格是陰性結果，而它的陽性對照就在同一張圖的 B 格。** 同樣的 UAS-mAChR-B、同樣的 VID 背景，只換驅動品系：換成 KC 有效、換成 ORN 無效。**這是很強的設計**，因為它排除了「UAS 品系本身沒作用」這種解釋。
4. **但 C 格留了一個缺口：它測的是「在 ORN 補回正常受體無效」，不是「ORN 的 mAChR-B 與本表型無關」。** 若 VID 突變在 ORN 造成的缺損本來就無法靠多補受體救回（例如 VID 受體仍在、仍壓制），C 格就不構成排除。**對稱的實驗——只在 ORN 表現 VID 受體看會不會複製表型——沒有做。**
5. **三格頂端的腦示意圖是圖上唯一說明「哪裡」的元素，而 A 與 B 的示意圖完全相同。** 兩格的差別只在 UAS 帶的是 VID 還是野生型受體，示意圖無法表達；**只看示意圖會以為 A 與 B 是同一個實驗。**
6. **A 格的 R71G10-GAL4／＋ 對照與圖 4H 的第一根柱子是同一批資料**（n ＝ 81、平均 43.46 完全相同，封包核對）。共用親代對照是常見作法，但引用時不要當成兩次獨立重複。

### 圖 6：活體中 mAChR-B 對 cAMP 的作用取決於膜電位

![Figure 6：有無氣味時乙醯膽鹼對多巴胺引發的 cAMP 的作用](../../assets/manoim2026-fig6.jpg)

<small>圖片出處：Manoim Wolkovitz JE, Tunc IA, Tauber M, et al. *Current Biology* 36:954–967.e4 (2026)，Figure 6。© 2026 The Authors，CC BY-NC-ND 4.0；整張原樣重製，未改作。全文見 [PMC12948350](https://pmc.ncbi.nlm.nih.gov/articles/PMC12948350/)。</small>

> **原圖說（Figure 6，摘錄）：** mAChR-B decrease of cAMP level is voltage dependent. cAMP level was measured using the single-wavelength fluorescent sensor for cAMP, UAS-G-Flamp1. R71G10-GAL4 was used to drive expression. (A) ΔF/F of G-Flamp1. Application of 5 mM DA resulted in a sustained increase in cAMP levels. The 2 s gap is when a puff of 0.5 mM ACh and 5 mM DA together was given. The experiment was performed with or without an odor pulse of IAA (red). Activation of mAChR-B when KCs were at resting membrane potential, i.e., without an odor pulse, decreased cAMP levels to the initial level. Activation of mAChR-B when an odor pulse was provided, which activates KCs, resulted in no decrease in cAMP level. Data are mean (solid line) ± SEM (shaded area). (B) Mean responses of the traces presented in A (mean ± SEM). n = 5; **p < 0.01 and ***p < 0.001 (two-way ANOVA with Holm-Šídák's test for multiple comparisons). (C) The ratio between the mean of cAMP levels when DA and ACh were applied and cAMP levels when only DA was applied. n = 5; **p < 0.01 (unpaired two-tailed t test). Data presented as mean ± SEM.

**圖說中譯：** mAChR-B 對 cAMP 的降低具有電壓依賴性。cAMP 以單波長 cAMP 螢光感測器 UAS-G-Flamp1 量測，以 R71G10-GAL4 驅動表現。(A) G-Flamp1 的 ΔF/F。施加 5 mM 多巴胺造成 cAMP 持續升高。2 秒的空白處是同時吹入 0.5 mM 乙醯膽鹼與 5 mM 多巴胺的時刻。實驗在有或沒有 IAA 氣味脈衝（紅）的條件下各做一次。KC 處於靜息膜電位時（亦即沒有氣味脈衝）活化 mAChR-B，使 cAMP 降回初始水準。在有氣味脈衝、KC 被活化時活化 mAChR-B，則 cAMP 沒有下降。資料為平均（實線）± 標準誤（陰影）。(B) A 中軌跡的平均反應（平均 ± 標準誤）。n = 5；**p < 0.01、***p < 0.001（雙因子 ANOVA 加 Holm-Šídák 多重比較檢定）。(C) 施加多巴胺與乙醯膽鹼時的 cAMP 平均值，與只施加多巴胺時的 cAMP 平均值之比。n = 5；**p < 0.01（非配對雙尾 t 檢定）。資料以平均 ± 標準誤表示。

**解讀：**

1. ⚠️ **圖內的兩行圖例把高低活性狀態寫反了。** 圖上印的是「No Odor - mAChR-B at **low** activity state」與「With Odor - mAChR-B at **high** activity state」；同一張圖的圖說與正文寫的是「沒有氣味＝靜息電位＝**高**活性」「有氣味＝去極化＝**低**活性」，而後者才是整篇論文的論點。**本頁以 300 dpi 整頁渲染確認過這兩行文字，不是抽圖造成的錯位。** 這是本頁遇過最容易誤導讀者的一種錯：圖例把因果講反之後，B 格與 C 格的方向就全部讀反了。
2. **這張圖是整篇唯一在活體內直接量到「膜電位改變了受體作用」的實驗，而它的效應是全有全無的。** 封包重算：不給氣味時乙醯膽鹼把 cAMP 從 0.713 壓到 0.030（抑制 96%），給氣味時只從 0.708 壓到 0.552（抑制 22%）；比值 0.033 對 0.895。**兩個條件之間不是程度差異，幾乎是開與關。**
3. **B 格裡最重要的一對是標 `n.s.` 的那一對，不是標星號的。** 多巴胺單獨造成的上升在有無氣味時相同（0.713 對 0.708）——**沒有這一條，整張圖可以被解釋成「氣味改變了 cAMP 的產生」而不是「氣味改變了 mAChR-B 的作用」。** 圖上把它標成 n.s.，視覺上像是一個無關緊要的註記。
4. **n ＝ 5，而且是本篇樣本數最小的一組實驗。** 行為實驗每組 60–90 隻，鈣造影每組 9–11 隻，這一組只有 5 隻。**效應大不等於樣本夠**：C 格不給氣味那一組的五個值跨越 −0.44 到 +0.38（封包），標準誤 0.158 比平均值 0.033 大了快五倍。結論靠的是兩組的分離，不是任一組的精度。
5. **濃度的尺度在這張圖上完全看不見。** 吹送的乙醯膽鹼是 0.5 mM，比圖 3A 高活性狀態的 EC50（516 nM）高約一千倍。若受體附近真的達到這個濃度，兩個狀態的差別應該接近零（見問題與限制 3）。**所以這張圖的效應有多大，取決於一個圖上與正文裡都沒有的數字——玻璃管口到受體之間的稀釋倍數。**

### 圖 7：行為上的偽陰性與偽陽性

![Figure 7：VID 果蠅對 CS⁺ 學得較少，而沒有出現非專一學習](../../assets/manoim2026-fig7.jpg)

<small>圖片出處：Manoim Wolkovitz JE, Tunc IA, Tauber M, et al. *Current Biology* 36:954–967.e4 (2026)，Figure 7。© 2026 The Authors，CC BY-NC-ND 4.0；整張原樣重製，未改作。全文見 [PMC12948350](https://pmc.ncbi.nlm.nih.gov/articles/PMC12948350/)。</small>

> **原圖說（Figure 7，摘錄）：** mAChR-B voltage dependence is required to allow efficient learning. (A) Experimental protocol. Flies were conditioned against MCH using 12 equally spaced 1.25 s electric shocks at 60 V. Flies were then subjected to OCT or MCH for valence evaluation (STAR Methods). (B) MCH or OCT valence (as designated) observed with or without pre-exposure to conditioning against MCH in WT flies compared with VID mAChR-B-DP flies. Following conditioning against MCH, both WT and VID mAChR-B-DP flies showed a significant increase in the negative valence toward MCH. However, the negative valence attached to MCH was significantly larger in WT flies than in VID mAChR-B-DP flies. No change in OCT valence was observed (mean ± SEM), n (left to right): MCH: 83, 77, 89, and 78; OCT: 80, 79, 91, and 86; **p < 0.01, ****p < 0.0001 (one-way ANOVA Holm-Šídák's multiple comparisons test). (C) MCH or OCT valence (as designated) observed with or without pre-exposure to conditioning against MCH in flies with overexpression of WT UAS-mAChR-B driven by R71G10-GAL4 on the background of VID mAChR-B-DP. Overexpression of WT mAChR-B in γ KCs rescued the reduced aversive MCH valence observed in VID mAChR-B-DP flies but had no effect on OCT valence (mean ± SEM), n (left to right): MCH: 63, 63, 64, 64, 65, and 65; OCT: 66, 66, 68, 68, 67, and 67; *p < 0.05 (one-way ANOVA Holm-Šídák's multiple comparisons test). See also Figure S6.

**圖說中譯：** mAChR-B 的電壓依賴性是有效率的學習所必需。(A) 實驗協定。果蠅以 12 次等距、每次 1.25 秒、60 V 的電擊對 MCH 進行制約。接著讓果蠅接受 OCT 或 MCH 以評估價性（見 STAR Methods）。(B) 野生型果蠅與 VID mAChR-B-DP 果蠅在有或沒有事先接受對 MCH 制約的情況下，對 MCH 或 OCT（如標示）的價性。對 MCH 制約之後，野生型與 VID mAChR-B-DP 果蠅對 MCH 的負價性都顯著增加。然而野生型果蠅附加在 MCH 上的負價性顯著大於 VID mAChR-B-DP 果蠅。OCT 的價性未觀察到變化（平均 ± 標準誤），n（由左至右）：MCH：83、77、89、78；OCT：80、79、91、86；**p < 0.01、****p < 0.0001（單因子 ANOVA 加 Holm-Šídák 多重比較檢定）。(C) 在 VID mAChR-B-DP 背景上以 R71G10-GAL4 驅動野生型 UAS-mAChR-B 過度表現的果蠅，在有或沒有事先接受對 MCH 制約的情況下對 MCH 或 OCT 的價性。在 γ KC 中過度表現野生型 mAChR-B 救回了 VID mAChR-B-DP 果蠅中減弱的 MCH 嫌惡價性，但對 OCT 價性沒有影響（平均 ± 標準誤），n（由左至右）：MCH：63、63、64、64、65、65；OCT：66、66、68、68、67、67；*p < 0.05（單因子 ANOVA 加 Holm-Šídák 多重比較檢定）。另見 Figure S6。

**解讀：**

1. **A 格的協定決定了這張圖能說什麼，而它與一般的差別制約不同：訓練期間只呈現一種氣味。** 整條通道在訓練時都是 MCH；OCT 要到測驗時才第一次出現。**所以 B 格右半測到的「沒有非專一學習」，嚴格講是「沒有類化到一個從未出現過的氣味」**，不是「沒有學到同場未配對的氣味」。引言描述的 CS⁻（"mostly not affected or even receives a positive value"）與模型模擬的 CS⁻（與 CS⁺ 重疊 40%）都是後者。**三處的「CS⁻」不是同一個東西。**
2. **B 格的 60 V 與方法節的 90 V、50 V 互相矛盾**（見問題與限制 10）。三個值都印在同一篇論文裡。
3. **B 格右半（OCT）看起來「什麼都沒發生」，但野生型那一對其實往正向移動了約 7 個單位**（−35.28 → −28.35，封包重算）。本頁重算的未校正 *p* ＝ 0.056、Holm-Šídák 校正後 **0.16**（0.1594；**2026-12-08 更正：原寫 0.15**），確實不顯著；**但方向是「訓練之後比較不討厭 OCT」，與引言所說「CS⁻ 甚至可能得到正價值」一致。** 圖說寫 "No change in OCT valence was observed"，把一個不顯著的趨勢寫成「沒有變化」——這兩種說法的分寸不同。
4. **C 格的三個 `*` 全部指向同一根柱子（救援組訓練後）。** 其餘五根互相之間沒有任何標記，包括兩組親代對照的訓練前後——也就是說**兩組親代（都帶 VID 背景）在這一套讀數下沒有測到顯著的學習**（本頁重算：−52.23 → −49.07、*p* ＝ 0.42；−52.33 → −50.18、*p* ＝ 0.58）。這與 B 格裡 VID 果蠅確實學得起來（*p* ＝ 8.6×10⁻⁵）不一致。※ 推論：C 格的樣本數（63–65）小於 B 格（77–89），而 C 格的基因型多帶了 GAL4 或 UAS 轉殖基因；論文沒有討論這個差別。**要注意這一點，因為 C 格的「救援」是相對於兩組完全沒學到的對照，而不是相對於學得少一點的對照。**
5. **封包顯示 B 格與 C 格的配對結構不同。** C 格每一組「訓練前」與「訓練後」的 n 完全相同（63/63、64/64、65/65、66/66、68/68、67/67），B 格則不同（83/77、89/78、80/79、91/86）。※ 推論：C 格可能是同一批果蠅的前後測，B 格則是不同批；兩者卻都標為單因子 ANOVA（非配對）。**本庫未取得 Table S1，無法確認，標 `？待查`。**
6. **本頁從封包補一件圖上沒有、而且比論文的說法更強的結果（圖 S6）。** 把制約對象換成 OCT 之後，**VID 果蠅完全沒有學到**：OCT 價性從 −32.22 變成 −33.33（本頁重算 *p* ＝ 0.82），而同一批實驗的野生型從 −35.19 變成 −48.50（*p* ＝ 0.008）。正文只寫 "Similar results were obtained following aversive conditioning against OCT"。**以 MCH 為 CS⁺ 時 VID 果蠅只是學得少，以 OCT 為 CS⁺ 時則是完全沒學到——缺損的嚴重程度依氣味而異，這一點論文沒有講。** 對應的圖 S6 本庫沒有取得，所以論文怎麼標星號未知。

---

## 表

### 表 1：四條證據鏈各證明了什麼、代價是什麼（本頁依正文與七張圖說重製）

| # | 實驗 | 它證明的 | 它不能證明的 |
|---|---|---|---|
| 1 | 網路模型（圖 2、S1） | 活動依賴的側向抑制在原則上可以同時壓低兩種錯誤 | 果蠅真的用這個機制。模型的制約是 5 秒 12 次電擊，行為是 60 秒 12 次 |
| 2 | 卵母細胞電生理（圖 3、S2） | mAChR-B 的效價受膜電位調節（EC50 516 → 1,470 nM） | 在 KC 的生理條件下這個位移有多少作用——取決於葉內的乙醯膽鹼濃度，本篇未量 |
| 3 | VID 果蠅 ＋ 過度表現對照（圖 4、5、S3–S5） | 表型來自「失去位移」而非「總活性升高」；發生在 KC 不在 ORN | 位移是受體自身電壓感測器造成的（VID 果蠅沒有做 cAMP 實驗） |
| 4 | 活體 cAMP（圖 6） | KC 的膜電位改變了 mAChR-B 對 cAMP 的作用（比值 0.033 對 0.895） | 這個改變由受體的電壓依賴性造成（去極化同時改變了鈣、G 蛋白循環與局部清除）；n ＝ 5 |

### 表 2：本篇兩套行為讀數的差別（本頁依方法節與圖說重製；論文沒有並列）

| | 學習指數（圖 4G、4H、5A–5C） | 氣味價性（圖 7B、7C、S6） |
|---|---|---|
| 訓練時通道裡有幾種氣味 | 2（OCT 與 MCH 各佔一半） | 1（整條通道同一種） |
| CS⁻ 在訓練時出現過嗎 | **出現過**（未配對） | **沒有出現過** |
| 測驗 | OCT 對 MCH 二選一 | 單一氣味對礦物油 |
| 訓練後等待 | 15 分 | 3 分 |
| 典型的對照組數值 | 43–49 | −33 至 −52 |
| 它測得到非專一學習嗎 | 原則上可以，但本篇沒有用它測 | 用它測，但測到的是對新奇氣味的類化 |

> 兩套用的是同一台裝置與同一套氣味，但 **CS⁻ 在訓練期有沒有出現過**這一點不同，所以兩套測到的「專一性」不是同一個量。本頁把它列出來，是因為論文在正文裡對兩套都用 CS⁺／CS⁻ 這組詞。

---

## 相關

- 主題：[[t-dopamine-to-plasticity]] — 本篇在「KC 活動 × 多巴胺」之外加進第三個因子：KC 之間的膽鹼性抑制，其強度由接收端的膜電位決定
- 主題：[[t-stereotypy-to-individualization]] — 不可靠 KC 的那 15% 是氣味代碼在個體內浮動的一層
- 概念：[[c-sparse-coding]]（5% 可靠 ＋ 15% 不可靠的來源與本篇的用法）、[[c-coincidence-detection]]、[[c-camp-signaling]]、[[c-kc-mbon-plasticity]]、[[c-odor-generalization]]、[[c-prediction-error]]、[[c-connectome-model]]、[[c-performance-index]]、[[c-cs-us-timing]]、[[c-eligibility-trace]]
- 實體：[[e-kenyon-cell]]、[[e-mushroom-body]]、[[e-gmr71g10-gal4]]、[[e-gcamp]]、[[e-gal80ts]]、[[e-canton-s]]、[[e-dopamine-receptor]]、[[e-mbon]]、[[e-w1118]]、[[e-orco]]、[[e-ito-shock-grid]]（本篇用的是自製 PCB 通道，不是 Ito 電擊柵）
- 相關來源：[[s-hige-2015-heterosynaptic-plasticity]]（KC 重疊 30%／33%，本篇模型用 40%）、[[s-chan-2026-biased-connectivity-categorization]]（三型 KC 的編碼水準差約四倍）、[[s-barnstedt-2016-kc-cholinergic]]（KC 是膽鹼性的，本篇的側向調節才有傳遞物質）、[[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（庫內唯一另一處出現 mAChR 的來源，用阿托品當對照阻斷劑）
- 綜述：[[syn-contradictions]]（本篇的九處單篇自身不一致登記在第二節；新增空缺 3.72、3.73）、[[syn-changelog]]（階段三十二）
- [[numbers]] — 本篇貢獻了 EC50 的電壓位移、KC 活性分布的全範圍、兩套行為讀數的全部均值與樣本數，以及電擊電壓的三個互相矛盾的值
- 待開頁面：`e-machr-b`（B 型毒蕈鹼受體，目前只有本篇實際使用）、`e-xenopus-oocyte`（非洲爪蟾卵母細胞表現系統，只有本篇）、`e-girk`（G 蛋白偶聯內向整流鉀通道，只有本篇）、`e-g-flamp1`（單波長 cAMP 感測器，只有本篇；[[e-epac-camp-sensor]] 是另一種）、`e-crispr-cas9`（本篇與 [[s-yamagata-2026-nachr-dan-odor-choice]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]]、[[s-kaldun-2025-dop1r2-memory-phases]]、[[s-handler-2019-dopamine-receptor-timing]] 都用到，**共 6 篇，早已過門檻，本輪沒有開**）、`c-voltage-dependent-gpcr`（GPCR 的電壓依賴性，只有本篇）、`c-type-i-type-ii-error`（型一與型二錯誤，只有本篇）、`e-attp40`（轉殖基因著陸位；**2026-12-08 清點：庫內 16 篇來源頁提到它，早已過門檻，本輪沒有開**——與 `e-crispr-cas9` 同屬本篇之前就積著的缺口，不是本篇造成的）、`e-bdsc-54591`（生殖系 Cas9 品系，只有本篇）

## 出處

Manoim Wolkovitz, J. E.\*, Tunc, I. A.\*, Tauber, M., Wolkovitz, I., Ahdut-Hacohen, R., Rozenfeld, E., Nawrot, M. P.\*, Ben-Chaim, Y.\* & Parnas, M. (2026). A voltage-dependent switch underlies efficient yet specific learning and memory. *Current Biology* **36**, 954–967.e4. <https://doi.org/10.1016/j.cub.2026.01.014>（\* 標示的四位共用同一個「These authors contributed equally」註腳）

原始資料：Zenodo <https://doi.org/10.5281/zenodo.18045004>（CC BY 4.0，本頁使用）、ScienceDB <https://doi.org/10.57760/sciencedb.34257>（本頁未使用）。程式碼：<https://github.com/nawrotlab/KC_KC_lateral_interactions> 與 Zenodo <https://doi.org/10.5281/zenodo.17698634>（本頁未使用）。

圖片擷取自原文，**本篇為 CC BY-NC-ND 4.0 開放取用**（© 2026 The Authors，Elsevier Inc. 出版）。該授權**禁止改作**，所以本頁的七張圖全部整張原樣重製，未裁分格、未改色、未加標註。全文請至 <https://pmc.ncbi.nlm.nih.gov/articles/PMC12948350/> 免費閱讀。
