# 果蠅學習與記憶知識庫：索引

**[[syn-changelog|更新履歷]]**：這座知識庫怎麼長成現在的樣子，以及它更正過自己幾次
**[[syn-contradictions|矛盾與空缺]]**：論文之間說法不同、等人裁決的地方，以及沒有人做過的實驗

範圍是果蠅（*Drosophila*）的學習與記憶研究，以及蕈狀體（mushroom body）本身的研究（2026-11-12 由只收蕈狀體擴大而來）。蕈狀體是果蠅腦中負責「把氣味和好壞結果連起來」的區域，是研究學習與記憶最常用的模型，也是目前已收論文的共同主軸；蕈狀體以外的學習記憶研究（例如中央複合體的空間學習、求偶制約、幼蟲的學習）收到論文後會各自成為新的研究問題群，**第一個這樣的問題群已在 2026-11-21 成立**（下方的「視覺的學習與記憶」，由中央複合體的視覺位置學習開張）。**2026-12-04 另成立「睡眠與激發狀態」**——那一群收的是蕈狀體（與中央複合體）在睡眠／清醒上的角色，完全不談學習，依本庫範圍的「蕈狀體本身，即使不談學習」一條收進來。**2026-12-10 又以同一條理由成立「攻擊行為與內在狀態」**（由 [[s-wang-2026-hunger-aggression-mbon11]] 逼出來：同一批細胞與驅動品系，量的是雄蠅之間的打架）。目前 **108 篇來源**、**9 條主題**、**41 個概念**、**127 個實體**、2 個綜述（合計 **287 頁**），分屬**九個**研究問題群。（2026-12-23 每日自動收錄 Pimenov 2026、Lee 2026、Sato 2026 後更新。）

**怎麼讀這份索引。** 第一層是**研究問題群**，第二層是**主題**。主題頁（`t-`）回答「這批論文對這件事說了什麼、彼此怎麼對話」，用白話寫成，是讀者的入口。概念頁（`c-`）與實體頁（`e-`）掛在主題底下，供查詞。來源頁（`s-`）是一篇論文一頁，含科普文、專業文與每張主圖的解讀。完整的來源清單在文末。

**先讀什麼。** 不熟蕈狀體的讀者，依序讀 [[e-mushroom-body]]、[[e-kenyon-cell]] 兩頁短的參考頁，再讀 [[t-timing-rules]] 與 [[t-dopamine-to-plasticity]]，最後讀第二個問題群的 [[t-memory-updating]] 與 [[t-mbon-dan-feedback]]。想知道本庫目前最沒有共識的地方長什麼樣子，讀第三個問題群的 [[t-visual-learning-circuits]]——它記錄的是一個三方不一致、而且還不能裁決的爭點。在 GitHub 網頁上，頁面之間的 `[[ ]]` 連結不能點；要點開某一頁，請開 [README](README.md)（也就是 GitHub 上 repo 首頁下方的說明），那裡有一份每頁都能點的目錄。

---

## 學習的訊號機制：多巴胺如何改變 KC→MBON 突觸

蕈狀體的學習模型是：每個氣味活化一小群 Kenyon 細胞（KC），所以「哪一群 KC 在活動」就代表是哪個氣味；多巴胺神經元（DAN）帶來好壞訊號（在實驗裡常用電擊當懲罰、用糖當獎賞）；兩者同時出現時，KC 與輸出神經元（MBON，它的活動推動果蠅靠近或走開）之間的接點（突觸）會變強或變弱。蕈狀體沿長度分成一格一格的區室，每格由一型 DAN 支配、一型 MBON 讀取。最早收錄的三篇都在這條線上，分別量了 KC 內部的化學訊號、輸出突觸的電流、以及受體與時序的關係；第二批的 Cohn 2015 直接看了 KC 送訊號那一端的鈣，Aso 2016 在行為上比較了各型多巴胺神經元的時序規則。2026-10-26 收錄的 Tully 1985 年代最早、全文沒有提到蕈狀體：它建立了庫內多篇沿用的 T 迷宮「氣味—電擊」學習測驗，用它量了電擊要在氣味之後多快來才學得到，並比較了 *rutabaga* 等學習突變株的記憶曲線。這些突變株壞掉的基因都在製造或分解 cAMP 的路徑上，但這是作者引用前人的生化結果，Tully 1985 自己沒有量 cAMP。 2026-11-12 收錄的 Tumkaya 2025 走到這條線的另一端：它把氣味和懲罰（或獎賞）都換成光，整場訓練沒有任何自然刺激，果蠅照樣學得起來，可見「兩條路徑同時有活動」就足以指揮記憶形成；同一篇也發現，ORN 放電的精細節奏果蠅學不起來。 2026-12-03 收錄的 Franke 2026 把這條線搬到**幼蟲**身上——那裡傳遞獎賞的多巴胺神經元只有四顆，所以能逐顆量反應：章魚胺把這四顆推上去、把兩顆傳懲罰的壓下去，而接收章魚胺的受體是 Octβ3R（與成蟲的 Burke 2012 指認的 OAMB 不同，列為矛盾 1.25）。 2026-12-04 收錄的 Toshima 2026 留在幼蟲、換成逐顆**活化**：三顆傳懲罰的多巴胺神經元各自只做得出「這個氣味代表安全」那一半記憶，要兩顆一起活化才做得出懲罰那一半；而測驗時要不要再活化同一顆細胞才提取得到記憶，三顆的答案各不相同。同一篇還量了這些細胞對爬行的即時作用，並證明爬行的改變**不是**氣味偏好改變的成因。

### [[t-timing-rules]]｜先後與間隔：氣味和多巴胺的時序如何決定學到什麼

同一個氣味、同一次懲罰，只差氣味和懲罰誰先誰後、隔多久，學到的東西就不一樣。「時間窗」指氣味與懲罰最多能相隔多久，仍然學得到。幾篇論文在不同的層次上量它，得到的長短不同：

- 行為上（看果蠅學不學得到）：以數十秒計。只活化一型多巴胺神經元時，相隔數十秒甚至會決定學到的是躲開還是喜歡。
- KC 內的化學訊號：以數秒計。
- 單一突觸上：以一秒計，見下一句。

突觸上，多巴胺比氣味早約一秒到時，突觸變強；兩者同時、或多巴胺比氣味晚到時，突觸變弱。突觸變強或變弱，對應果蠅學到躲開還是喜歡，要看那一格的 MBON 推動的是靠近還是走開，所以同一個方向的突觸改變，在不同格會變成相反的行為。各篇計算「相隔多久」的起算點不同，數字不能直接比。**懲罰比氣味先到時，果蠅是沒學到、還是學到相反的偏好，各篇說法不一；多巴胺神經元在完全沒有氣味時被活化，會不會讓突觸變強（這不符合「要配對才會學」的模型），兩篇說法也不同。兩者都列為待裁決。**

- 概念：[[c-cs-us-timing]]、[[c-coincidence-detection]]、[[c-kc-mbon-plasticity]]、[[c-us-substitution]]、[[c-performance-index]]
- 實體：[[e-dopaminergic-neuron]]、[[e-mbon]]、[[e-kenyon-cell]]
- 來源：[[s-tully-1985-classical-conditioning]]、[[s-tomchik-2009-camp-dynamics]]、[[s-hige-2015-heterosynaptic-plasticity]]、[[s-cohn-2015-coordinated-neuromodulation]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-tumkaya-2025-synthetic-memory-inception]]、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-mao-2009-dopaminergic-neuron-types]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-kaldun-2025-dop1r2-memory-phases]]、[[s-vogt-2014-shared-visual-olfactory-circuits]]、[[s-gkanias-2022-incentive-circuit]]、[[s-jiang-2021-heterogeneous-dopamine-model]]、[[s-franke-2026-octopamine-tunes-dan]]、[[s-toshima-2026-individual-dan-multifunction]]、[[s-wu-2025-octopamine-brp-heterogeneity]]、[[s-lin-2014-water-reward-thirsty-drosophila]]、[[s-lozada-perdomo-2025-pam-dual-roles]]、[[s-huetteroth-2015-sweet-nutrient-pam]]

### [[t-dopamine-to-plasticity]]｜從多巴胺到突觸改變：KC 軸突怎麼讀出增強訊號

多巴胺神經元送來的多巴胺量，不論氣味先還是多巴胺先都一樣（Handler 2019 量過）；差別在 KC 的軸突收到多巴胺之後，細胞內啟動了哪些化學反應。兩篇給了不同的答案：

- **問題的起點（Tully 1985）：** 只有行為與遺傳。學不好的突變株，壞掉的基因都落在製造或分解 cAMP 的路徑上；但 *rutabaga* 突變株缺了被認為負責偵測「氣味與懲罰同時到」的酵素活性，卻仍學得到一些，作者因此指出，以海兔（*Aplysia*）提出的「這個酵素是學習必需」的模型解釋不了果蠅。
- **較早的答案（Tomchik 2009）：** *rutabaga* 基因製造的一個酵素負責製造 cAMP（一種細胞內的訊號分子）。它要同時收到兩種訊號才大量工作：氣味讓 KC 活動時流進細胞的鈣，以及多巴胺。所以它像一個「兩者都到才響」的偵測器；作者還發現，只有氣味先、多巴胺後時，cAMP 才會多出來。
- **較新的答案（Handler 2019）：** KC 上有兩種多巴胺受體，各接一條路徑。一條製造 cAMP，讓突觸變弱；這篇量到的 cAMP 不論誰先都會上升。另一條讓內質網（細胞內儲存鈣的構造）放出鈣，讓突觸變強，只在多巴胺先到時才發生。所以氣味先到時只有變弱的那條在作用；多巴胺先到時兩條都在作用，變強的那條勝出。

- **往下游量一步（Gervasi 2010）：** 在活的果蠅裡看 cAMP 打開的下一個酵素 PKA。多巴胺只在 α 葉打開 PKA，拿掉分解 cAMP 的 Dunce 後就打開所有葉，作者據此主張 *dunce* 突變的問題在 cAMP 的「位置」而非「量」。它也重做了配對的放大，但 *rutabaga* 突變只測了配對組；與 Tomchik 2009 另有兩處相反，列為待裁決

**兩篇對「cAMP 分不分得出先後」說法相反，列為待裁決**（Handler 2019 正文沒有點名 *rutabaga*，它量到的 cAMP 是不是同一個酵素製造的，沒有交代）。另外兩點：學習造成的突觸改變主要限在一格（區室）之內，但 Cohn 2015 發現活化一格的多巴胺神經元時，別格的 MBON 反應也會小幅下降；Cohn 2015 也直接看到 KC 送訊號那一端（末梢）的鈣會隨多巴胺改變，不過那是沒有配對氣味時的結果。**配對之後末梢怎麼變沒有人量過，所以學習的改變發生在 KC 這一側（突觸前）還是 MBON 那一側（突觸後），仍沒有答案。**

**零件之外還有一個問題：那條更新突觸的公式長什麼樣。** 庫內有**三個**完整答案（2026-12-02 由兩個增為三個）。前兩個在同一個關鍵點上形狀相反——Kenyon 細胞安靜時突觸會不會動：Gkanias 2022 說會（因此排除預測誤差），Bennett 2021 的規則說不會（它把改變量乘上 Kenyon 細胞的活動）。**判別只需要一個實驗，而沒有人做過。** 第三個（Jiang 2021）不自己發明規則，而是把 Handler 2019 量到的規則整條當成前提，改去問「要解決哪些作業，多巴胺神經元就得長成什麼樣」；**它的主規則屬於後者、持續學習版本屬於前者，所以那條分界線在它身上切不開。**

**三條公式有一個共同的空格：KC 自己的電壓**（2026-12-08 由 Manoim 2026 補上）。三條規則用到的量都只有兩個——這顆 KC 剛才活動了沒有、多巴胺有沒有到。Manoim 2026 指出 KC 之間還會互相壓抑：一顆 KC 放電時放出乙醯膽鹼，鄰居細胞上的 mAChR-B 受體接到它就把鄰居的 cAMP 壓低，而這個受體**自己會看電壓**——細胞安靜時靈敏、被氣味激得去極化之後變鈍。等於把公式寫成「KC 活動 × 多巴胺 × f(KC 膜電位)」，f 遞減。好處是那些微弱而不穩定反應的 KC（不該學的氣味就靠它們沾到負分）被壓住；代價是如果壓抑強度固定，該學的也會被壓低。**但該篇沒有量到任何突觸**，最深只到 γ 葉 KC 軸突裡的 cAMP。

- 概念：[[c-camp-signaling]]、[[c-coincidence-detection]]、[[c-mb-compartment]]、[[c-kc-mbon-plasticity]]、[[c-sparse-coding]]、[[c-prediction-error]]、[[c-connectome-model]]
- 2026-12-02 因 Bennett 2021 新開：[[c-blocking]]
- 2026-12-02 因 Jiang 2021 新開：[[c-eligibility-trace]]（與 [[s-minnick-2026-untrained-connectome]] 兩篇實際使用）
- 實體：[[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-dopaminergic-neuron]]、[[e-mbon]]、[[e-epac-camp-sensor]]、[[e-nachr]]、[[e-mecamylamine]]（2026-12-06 因 Barnstedt 2016 開頁）、[[e-nmdar]]（2026-12-21 因 Xia 2005＋Wu 2007＋Tamura 2010 達門檻開頁）
- 概念（第二批）：[[c-presynaptic-calcium]]、[[c-ex-vivo-explant]]、[[c-whole-cell-patch-clamp]]、[[c-odor-generalization]]
- 實體（第二批）：[[e-dopamine-receptor]]、[[e-mbon-gamma4]]、[[e-mbon-gamma1pedc]]、[[e-ppl1-gamma1pedc]]
- 實體（2026-10-26）：[[e-rutabaga]]
- 2026-11-12 因 Gervasi 2010 新開：[[e-dunce]]、[[e-238y-gal4]]、[[c-octopamine-reward-signal]]
- 來源：[[s-tully-1985-classical-conditioning]]、[[s-tomchik-2009-camp-dynamics]]、[[s-gervasi-2010-pka-dynamics]]、[[s-hige-2015-heterosynaptic-plasticity]]、[[s-cohn-2015-coordinated-neuromodulation]]、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-felsenberg-2018-memory-extinction]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-tumkaya-2025-synthetic-memory-inception]]、[[s-minnick-2026-untrained-connectome]]、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-mao-2009-dopaminergic-neuron-types]]、[[s-burke-2012-octopamine-dopamine-reward]]、[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-pribbenow-2022-postsynaptic-plasticity]]、[[s-yamada-2023-second-order-conditioning]]、[[s-kaldun-2025-dop1r2-memory-phases]]、[[s-vogt-2014-shared-visual-olfactory-circuits]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-gkanias-2022-incentive-circuit]]、[[s-bennett-2021-rpe-model]]、[[s-jiang-2021-heterogeneous-dopamine-model]]、[[s-matsuno-2026-age-related-memory-generalization]]、[[s-franke-2026-octopamine-tunes-dan]]、[[s-barnstedt-2016-kc-cholinergic]]（這條線上所有「突觸變強變弱」講的是哪一種傳遞物質，由這一篇定下來）、[[s-perisse-2016-feedforward-inhibition-toggle]]（符號反轉：某一格量到的增強可能來自別格的可塑性）、[[s-toshima-2026-individual-dan-multifunction]]（行為端撞上 DAN→MBON 這個入口：提取時需不需要再活化同一顆 DAN；另提供一筆活化越強效果越小的劑量反例）、[[s-manoim-2026-voltage-dependent-machr-b]]（2026-12-08：在公式上多加一項 f(KC 膜電位)，由 mAChR-B 的電壓依賴性決定；只量到 cAMP，沒有量到突觸）、[[s-yamagata-2015-distinct-reward-dans]]（2026-12-09 收錄：本庫「stm-PAM／ltm-PAM」這組切法與 PAM-α1 傳遞長期記憶獎賞的原始出處）、[[s-qi-2025-dan-c1-d2r-larval-learning]]（2026-12-18 收錄：幼蟲 `DAN-c1` 與蕈狀體 D2R 之「雙重煞車」假說）、[[s-weber-2025-larval-taste-punishment-dans]]（2026-12-18 收錄：幼蟲 DL1 四對 DAN 的高鹽味覺懲罰單細胞分工與連結體）、[[s-zhou-2012-octopamine-oamb-courtship-conditioning]]（2026-12-19 收錄：章魚胺與受體 OAMB 透過蕈狀體 α/β 葉媒介求偶制約短期性拒絕學習與 cVA 增敏）、[[s-tamura-2010-pqbp1-pn-acquisition]]（2026-12-20 收錄：人類智力障礙基因同源物 *dPQBP1* 於投射神經元而非蕈狀體調控嫌惡嗅覺學習獲得，並牽動嗅葉 `dNR1` 表現）、[[s-wang-2008-early-memory-trace-mb]]（2026-12-21 收錄：三種活體／離體雙光子鈣成像製備確立單次嫌惡訓練後 α′/β′ 葉 5–60 min 早期鈣記憶痕跡與 Gαs 依賴性）、[[s-xia-2005-nmda-receptors-olfactory-memory]]（2026-12-21 收錄：完整選殖 `dNR2`、確立 `dNR1+dNR2-2` 電壓／Mg²⁺ 依賴通道與成蟲急性敲低 `dNR1` 可逆損害學習與間隔 LTM）、[[s-iijima-2004-abeta-drosophila-ad]]（2026-12-22 收錄：全神經元與蕈狀體過度表現人類分泌型 Aβ42／Aβ40，確立早期嫌惡學習與 1 h 記憶障礙早於顯著神經退化與斑塊沉積）、[[s-bergmann-2026-conflicting-adaptations-kc-apl]]（2026-12-22 收錄：24 h 過度活化 KC 後 KC↔APL 回饋迴路產生兩項互相抵銷的局部恆定適應，而行為上氣味辨別與學習大多無損）、[[s-greenin-whitehead-2025-nachbac-kc-excitability]]（2026-12-22 收錄：於成蟲 KC 表現細菌鈉通道 `NaChBac` 反而下調內源鈉通道 `Para`、降低放電興奮性並阻斷嫌惡嗅覺學習；4 天組軸突鈣恢復但學習仍受損）、[[s-pimenov-2026-nep1-cohesin-learning]]（2026-12-23 收錄：發育期黏連蛋白 Stromalin/SMC1 正向設定 DAN 金屬肽酶 `Nep1`，成蟲期透過限縮囊泡標記與連續電擊多巴胺釋放壓抑嫌惡學習）、[[s-lee-2026-dan-activity-physiological-states]]（2026-12-23 收錄：抗 TH 免疫染色與長期鈣報告子 TRIC 系統檢驗 13 類支配蕈狀體 DAN 於飽食、16 h 口渴與 24 h 飢餓無外在刺激下之基礎表現與活性，104 組比較全數陰性）、[[s-sato-2026-confinement-stress-dopamine-courtship]]（2026-12-23 收錄：雄果蠅狹小空間拘束壓力誘發時長依賴且可逆之求偶抑制，PAM/PPL1 釋放與蕈狀體 `Dop1R1`/`Dop2R` 為 1 h 維持而非 0 h 啟動所必需）

---

**這一節的四條主題線都把多巴胺神經元當成「送訊號進來的那一端」，而 2026-12-03 收錄的 [[s-yamagata-2026-nachr-dan-odor-choice]] 顯示牠同時也在接收。** 該篇在 PAM 身上找到菸鹼型受體次單元 Dα1，缺了它，PAM 末梢的**氣味**反應變弱、糖反應大致不變。依開頁門檻，一篇論文撐不起一條新線，所以它掛在 [[e-pam-cluster]] 與 [[e-nachr]]（兩頁皆 2026-12-03 開頁）與 [[c-appetitive-memory]]、[[c-performance-index]] 底下。**它最可能長成主題線的一面不在受體，而在作業設計**：它示範了「二選一分數低」可以是「選得差」而不是「記得少」，而庫內已有四篇用「單一氣味對空氣」做過這種拆解（見 [[c-performance-index]] 陷阱 18）。

## 記憶寫入之後：鞏固、更新與迴路回饋

記憶寫下之後並沒有定案。它要經過一段時間才穩定（鞏固）；再遇到同一個氣味卻沒有獎賞或懲罰時，它會被改寫（消退、再鞏固）。上一節的圖像是單向的：氣味從 KC 流到 MBON，DAN 從旁改寫兩者之間的接點。這些過程卻需要反方向的路：MBON 回頭改變 DAN 的活動。2026-10-25 第二批收錄的五篇（Cohn 2015、Ichinose 2015、Aso 2016、Felsenberg 2017、Felsenberg 2018）大多落在這裡。2026-11-30 收錄的 Francés 2026 從完全不同的方向切進這一節：嫌惡制約的果蠅整場都吃得飽飽的，但牠的長期記憶要成形，**必須在訓練後幾小時內吃東西**，而且腦中一組偵測果糖的神經元必須正在「感覺得到」的狀態——間隔訓練本身會把這組感測器從「吃飽」切回「飢餓」。這是本庫第一個把鞏固的必要條件放在蕈狀體以外的來源。同一天收錄的 Yan 2026 從另一個方向補上這一節：訓練後那幾個小時裡，α1 格的獎賞多巴胺神經元**活動量太高或太低都會讓隔天的記憶壞掉**，而它影響記憶的途徑據作者主張是先影響睡眠——這是本庫第一篇以睡眠為核心變數的來源（Aso 2014b 曾在篩選中量過睡眠，但那只是該篇八種作業之一），也是第一次有來源測出 α1 的多巴胺神經元對 DPM 是**抑制**。2026-12-04 收錄的 Kurata 2026 把這一節的範圍再往外推一層：長期記憶的必要零件不只不在蕈狀體裡，**還落在腦中的生理時鐘上**——兩群時鐘神經元（LNd 與分泌 Pdf 的那群）必須自己做得出章魚胺，求偶長期記憶才記得住，而兩群負責的階段不同（LNd 在鞏固與維持期都要、Pdf 神經元只在鞏固期要）。同一篇也證明**管節律的是酪胺、不是章魚胺**，所以這不是「時鐘壞了所以記不住」。同日收錄的 Jones 2026 則把這一節往另一個方向推：它不往蕈狀體外面走，而是往**細胞核裡面**走——訓練在蕈狀體裡誘導的那一批基因，需要一台叫 SWI/SNF 的染色質重塑機器（次單元 Bap60）才打得開；把它敲掉，長期記憶整個消失，而被訓練誘導的基因有 468 個跟著不再開啟。**這是本庫第一篇去操作染色質重塑機器的來源。** 2026-12-10 收錄的 Krashes & Waddell 2008 補的是這一節的**地基，而不是新的一層**——庫內多處把「氣味配糖兩分鐘、單次訓練就有 24 小時記憶」當成不必再說明的常識，而那個協定出自這一篇（細節見下一段）。2026-10-26 收錄的 Tully 1985 提供了最早的行為資料：學會之後只聞氣味、不再挨電（消退），要 20 輪（約 1 小時）才讓分數減半；先學「甲是壞的」再學「乙是壞的」，學習分數（0＝沒學到、1＝全部躲開被電的氣味）只有 0.26（單學一次約 0.89），果蠅只略偏向較近的那一次。

**本節尚未落在任何主題線上的八篇**（2026-12-10 重數段內實際列出的篇數；本句 2026-12-04 由「三篇」改為「六篇」、2026-12-07 改為「七篇」，每次都是段落先長大、數字後補）（[[s-yamagata-2026-nachr-dan-odor-choice]] 在上一節也還沒有主題線）**。** [[s-jones-2025-memory-transcriptome-time-course]] 做的是鞏固期的**轉錄**層次，而本節現有四條主題線都在迴路與行為層次。依開頁門檻，一篇論文撐不起一條新線，所以它暫時只掛在 [[c-memory-consolidation]]（它替該頁限制第 9 條補上了求偶記憶的蛋白質合成檢驗）與 [[c-memory-engram]]（2026-12-03 開頁）底下，等第二篇轉錄體來源出現再考慮開線。同日收錄的 [[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]] 也還沒有主題線——它做的是**突觸前囊泡**層次，目前掛在 [[c-arm-asm]]（2026-12-03 開頁，三篇實際使用）與 [[c-memory-consolidation]] 底下，而它與 [[s-pribbenow-2022-postsynaptic-plasticity]] 的突觸後可塑性構成同一個突觸的兩側，已記為空缺 3.51。　同樣在 2026-12-03 收錄的 [[s-poppinga-2026-no-memory-through-metamorphosis]] 也還沒有主題線——它問的是**幼蟲期學到的記憶能不能撐過變態**，而本庫目前的四篇幼蟲來源各自在談側化、章魚胺、價性整合與變態，**四篇之間沒有共同的論述線**，依開頁門檻（至少兩篇對同一件事有實質的話要說，而且說的不一樣）還不能開幼蟲主題線：`？待查`。它目前掛在 [[c-kc-mbon-plasticity]]（**庫內唯一一篇反過來用這個前提做預測的來源**）、[[c-larval-chemotaxis]] 與 [[c-memory-consolidation]] 底下。它同時逼出了 [[e-canton-s]]（2026-12-03 開頁，**12 篇使用、四種角色**）。　2026-12-04 收錄的 [[s-roussel-2026-nadph-flim-metabolism]] 同樣還沒有主題線——它量的是**能量代謝**這一層，而本節四條主題線都在迴路層次。它與 2026-11-30 收錄的 [[s-frances-2026-sugar-sensor-ltm]] 出自同一個實驗室、指向同一個方向（訓練後 KC 更依賴粒線體），**兩篇因此湊足了 [[c-energy-metabolism-memory]] 的開頁門檻（2026-12-04 開頁）**；但兩篇的讀數、部位、訓練協定與時窗四樣全部不同，所以這是兩筆不可並比的證據指向同一個方向，不是一筆被重複驗證的結果（空缺 3.52）。依開頁門檻，兩篇還撐不起一條主題線。　同日收錄的 [[s-kurata-2026-clock-neuron-octopamine-ltm]] 也還沒有主題線——它做的是**時鐘神經元**這一層，而本節四條主題線都在蕈狀體內部的迴路層次。它目前掛在 [[c-memory-consolidation]]（替該頁補上第二種「鞏固期」的操作定義，見該頁陷阱 13 與空缺 3.59）、[[c-courtship-conditioning]]（2026-12-04 開頁，本篇是第二篇使用者）、[[c-octopamine-reward-signal]] 與 [[c-sleep-regulation]] 底下。它與 [[s-frances-2026-sugar-sensor-ltm]]、[[s-yan-2026-pam-dpm-sleep-ltm]] 同屬「鞏固的必要條件在蕈狀體以外」這一型，**三篇的共通難處也相同——都只定位了「在哪裡、在什麼時候必要」，沒有一篇量到那條路上的訊號本身**；但三篇的行為範式（嗅覺 vs 求偶）、時窗與讀數全不相同，依開頁門檻還開不出一條線。　同日收錄的 [[s-jones-2026-bap60-swi-snf-ltm]] 是第六篇——它做的是**染色質與轉錄**這一層，比本節任何一條主題線都低一階。它與 [[s-jones-2025-memory-transcriptome-time-course]] **是庫內第一次有兩篇在同一層次上對話**（同一個實驗室、同一套求偶制約：前作問「訓練誘導了哪些基因」，本篇問「誰讓它們被誘導」），兩篇因此湊足了 [[c-transcriptional-memory-trace]] 與 [[c-activity-regulated-gene]] 的開頁門檻（皆 2026-12-04 開頁），也湊足了 [[e-intact]]（同日開頁）。**但兩篇不是互相獨立的證實**（同實驗室、部分重疊的作者、同一條驅動品系），依開頁門檻與這一點，還開不出一條主題線。　2026-12-07 收錄的 [[s-hsu-2026-lead-ltm]] 是第七篇，而且是本庫**第一篇以環境毒物為自變項**的來源——把果蠅養在含醋酸鉛的食物裡，隔天的記憶就壞掉，而當場的學習與集中訓練形成的記憶不壞。它接到本節的方式與前六篇都不同：**它不增加任何一條迴路的解析度，而是在既有的鞏固機制上指出一個可以從外面被推歪的環節**。機制那一半是氧化還原：鉛讓粒線體的過氧化氫升高（乙醯膽鹼神經元由約 12% 升到約 67%），而四種抗氧化劑都救得回記憶，**連在暴露結束之後才給都救得回來**。它同時讓庫內三篇碰過 DAL 神經元的來源湊足開頁門檻（[[e-dal-neuron]]、[[e-g0431-gal4]]，皆 2026-12-07 開頁），也讓四篇用過 35 mM 環己醯亞胺的來源湊足門檻（[[e-cycloheximide]]，同日開頁）。**最核心的限制是：全篇沒有在 DAL 內部做過任何操作**，所有給藥都是全身性的，所以「DAL 是作用位置」在庫內仍只有相關性證據（空缺 3.68）。依開頁門檻，它與既有四條主題線都沾不上邊，目前掛在 [[c-memory-consolidation]]、[[c-arm-asm]]、[[c-spaced-training]] 與 [[c-energy-metabolism-memory]] 底下。　2026-12-10 收錄的 [[s-krashes-2008-appetitive-ltm-single-session]] 是第八篇，而它與前七篇都不同：**前七篇都是替既有的圖像多加一層，它是把圖像底下的地基挖出來給人看。** 庫內先前有 27 處在轉述它（散在 15 個檔），沒有一處來自原文；本次收錄逐條核對，**四條相符、一條要加限定、一條要把合引的歸屬拆開**，並填掉了 [[c-performance-index]]、[[e-t-maze]]、[[s-felsenberg-2017-re-evaluation]] 三處長期的「PI 公式只引該篇」。它同時讓兩個積欠的實體頁湊足門檻（[[e-radish]]、[[e-creb]]，皆 2026-12-10 開頁）。**它留下的問題也最老**：那筆記憶既需要蛋白質合成也需要 *radish*，而當時的架構說兩者分屬不同階段；作者的解釋（*radish* 做突觸標記）是明寫的猜想，**十八年來庫內沒有任何一篇檢驗過它**。依開頁門檻，它與既有四條主題線都沾不上邊，目前掛在 [[c-appetitive-memory]]、[[c-memory-consolidation]]、[[c-arm-asm]]、[[c-spaced-training]] 與 [[c-performance-index]] 底下。

### [[t-memory-updating]]｜記憶怎麼被改寫：消退、再鞏固與新舊記憶並存

訓練時果蠅會先後聞兩個氣味：一個配糖或電擊（受訓氣味），另一個不配（對照氣味）。學會之後，再聞受訓氣味卻沒有糖或電擊，記憶會變弱，這叫消退。另一種情況是再聞對照氣味，記憶反而被叫出來、重新穩定一次，這叫再鞏固。變弱的原因，是舊記憶被擦掉了，還是另外寫下一筆方向相反的新記憶把它蓋過去？DAN 依細胞體的位置分成兩大群，簡稱 PPL1 與 PAM：PPL1 群的活動通常代表懲罰，PAM 群通常代表獎賞。同一團隊的兩篇（Felsenberg 2017、2018）互為鏡像：獎賞記憶的消退要靠 PPL1 群（「該來的糖沒來」被當成壞事記下），懲罰記憶的消退要靠 PAM 群（「該來的電擊沒來」被當成好事記下）；後一篇（Felsenberg 2018）並看到舊的痕跡還在，新的痕跡寫在另一格。另一篇（Aso 2016）只用光叫醒單一型多巴胺神經元，發現各格改寫記憶的規則不同：有的格只記得最新的一組「氣味—結果」配對，有的格能同時記住兩組、而且不容易被抹掉。2026-12-04 收錄的 Ullah 2025 從相反的方向切進來：**不推翻任何既有記憶，而是把兩筆方向相反的記錄同時塞給果蠅**（同一個氣味先配電擊再配糖，或反過來）。前 3 小時果蠅跟著最近一次訓練走但幅度只剩一半，3 小時後兩種順序都倒向趨近；作者據此主張「競爭」與「整合」兩種說法各管一段時間。**最硬的一格是鞏固期 KCαβ 與 KCα′β′ 的雙向解離**（αβ 管 R + P 卻不管單獨獎賞，α′β′ 正好相反）；而只把兩段訓練的順序對調，提取期用到的 Kenyon 細胞也換一組（P + R 要 αβ、R + P 改要 γ）。2026-12-09 收錄的 Warnecke 2026 換掉了這一節共用的那把鑰匙：先前每一種改寫都要讓果蠅**再聞一次氣味**，而這一篇**完全不給氣味，只讓果蠅再吃一次糖**，六小時與二十七小時的記憶就一起打折——連同一天裡學的兩筆不同氣味的記憶也一起掉。它還把執行這件事的迴路逐一排除：Kenyon 細胞、獎賞多巴胺神經元、其他多巴胺神經元、章魚胺、血清素、DPM、甜味神經元、膠細胞全部阻斷不住，而鈣成像顯示原來的記憶痕跡還在。**所以這一節多出一個庫內沒有頁面可以接的方向：改寫記憶的機器不一定在蕈狀體裡。**（同一篇另外意外做出一筆：只阻斷獎賞多巴胺神經元三十分鐘、什麼都不給，記憶反而變強，見 [[c-active-forgetting]] 與空缺 3.76。）**「抹除」與「被蓋過」在行為上分不出來，庫內兩篇直接量過神經痕跡（Felsenberg 2018、Ullah 2025），而後者的三個「痕跡不見了」全是不顯著、九格鈣成像一次跨組比較都沒做（空缺 3.53）；而且兩篇鏡像實驗消退的記憶，一個是訓練後 3 小時、一個是訓練後 30 分鐘，不是條件對齊的比較。**

- 概念：[[c-memory-extinction]]、[[c-memory-consolidation]]、[[c-spaced-training]]、[[c-performance-index]]、[[c-active-forgetting]]
- 實體：[[e-shibire-ts]]、[[e-t-maze]]、[[e-olfactory-arena]]、[[e-mb504b]]、[[e-r58e02]]、[[e-mbon-gamma5beta2a]]、[[e-mbon-beta2mp]]、[[e-mbon-v2-cluster]]（消退的兩側：嫌惡記憶的消退在 M4β′／M6，獎賞記憶的消退在 V2 群；兩頁 2026-12-04 開頁）、[[e-mbon-gamma2alpha1]]、[[e-ppl1-gamma2alpha1]]、[[e-ricin-cs]]、[[e-ppl1-gamma1pedc]]、[[e-dtrpa1]]、[[e-vt49246-gal4]]、[[e-vt30604-gal4]]、[[e-r16a06-gal4]]
- 來源：[[s-tully-1985-classical-conditioning]]、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-yamada-2023-second-order-conditioning]]、[[s-kaldun-2025-dop1r2-memory-phases]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-gkanias-2022-incentive-circuit]]、[[s-jiang-2021-heterogeneous-dopamine-model]]、[[s-bennett-2021-rpe-model]]、[[s-matsuno-2026-age-related-memory-generalization]]、[[s-ullah-2025-contradictory-memory]]、[[s-perisse-2016-feedforward-inhibition-toggle]]、[[s-warnecke-2026-us-re-exposure-devaluation]]（2026-12-09 收錄）、[[s-wu-2007-ellipsoid-body-nmdar-ltm]]（2026-12-21 收錄：以橢球體 R4m vs 蕈狀體 NMDAR 雙重解離提出果蠅系統層級 LTM 鞏固假說；其 `Feb170; shi^ts1` 提取實驗與 Krashes 2008 列為未裁決矛盾 1.30）

### [[t-mbon-dan-feedback]]｜輸出神經元回頭指揮多巴胺神經元：MBON→DAN 回饋迴路

教科書上的蕈狀體是單向的：氣味從 KC 流到輸出神經元，多巴胺神經元從旁改寫兩者之間的接點。**六篇論文各找到反方向的路，主題頁把它們分成六種**（2026-12-02 更正：本段原寫「五篇⋯四種」，漏了 Yamada 2023 與兩種分類；種數以主題頁的「六種回饋說的不是同一件事」一節為準）：

1. 同一格裡的迴路（Ichinose 2015）：α1 格的 MBON 回頭讓同格的 DAN 更活躍，糖吃完之後獎賞訊號還能延續一段時間；少了這段延續，就形成不了長期記憶。
2. 一型牽動全體（Cohn 2015）：活化任一型 MBON，各格 DAN 的活動都跟著改變。
3. 糖記憶的消退與再鞏固（Felsenberg 2017）：一格的 MBON 去叫醒另一格、代表相反好壞的 DAN。
4. 電擊記憶的消退（Felsenberg 2018）：獎賞型 DAN 提供「懲罰沒來」的教學訊號，新舊記憶在同一顆 MBON 相抵。
5. 短期記憶打開長期記憶的閘門（Huang 2024）：γ1pedc 格的 MBON 平常抑制 α3 格的 DAN；訓練讓這條抑制放鬆，α3 的 DAN 才對受訓氣味放電，長期改變才寫進 α3。
6. 一格的記憶拿來教另一格（Yamada 2023）：α1 格的一階記憶經兩層興奮性中間神經元去活化別格的獎賞型 DAN，二階制約因此成立。

**另有一條回頭的路不經過 MBON：KC 的軸突直接接到 DAN 的軸突。** 2026-12-07 收錄的 [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 證明這條路是膽鹼性的、在末梢就地傳遞，而且學習需要它：關掉 KC 的輸出，DAN 連「什麼都沒發生時」的自發活動都掉了約 42%。它與同年的 [[s-takemura-2017-alpha-lobe-connectome]] 對同一條連結推出**相反符號**的回饋（正回饋對負回饋），本庫不裁決（[[syn-contradictions]] 3.64）。

**這些路的位置、作用時機與證據強度都不同，多數只有解剖上的相鄰，或在取出的腦（離體製備）裡的少量紀錄。只有第 5 種在活的果蠅學習時量到 DAN 隨 MBON 改變（電壓成像），但阻斷用的是從發育期就作用的毒素，成像與行為也是不同的果蠅。** 其中一處，兩篇說法相反：活化 γ2 格的 MBON 之後，同一格的 DAN 是變安靜（Cohn 2015）還是被叫醒（Felsenberg 2017），列為待裁決。

**兩篇模型論文把同一個麻煩當成不同的東西。** 這些回饋的正負號在果蠅身上並不一致（有時同價值放大、有時反價值修正），而這對「多巴胺神經元計算預測誤差」這個理論是致命的。Gkanias 2022 把不一致當成**答案**——正負號的組合決定一顆神經元扮演什麼角色；Bennett 2021（早一年）把它當成**還缺連結**，並推出一條新連結（輸出神經元經抑制性中介神經元回饋到同價性的多巴胺神經元）——本庫在現象層面有一筆最接近的（Cohn 2015 活化 γ3 輸出神經元時同格多巴胺神經元下降），但沒有人辨識過中介神經元是誰。兩篇都沒有自己的實驗資料。

- 概念：[[c-memory-consolidation]]、[[c-memory-extinction]]、[[c-ex-vivo-explant]]、[[c-connectome-model]]
- 實體：[[e-pam-alpha1]]、[[e-mbon-gamma2alpha1]]、[[e-ppl1-gamma2alpha1]]、[[e-mbon-gamma5beta2a]]、[[e-dopaminergic-neuron]]、[[e-mbon]]、[[e-p2x2]]、[[e-ppl1-alpha3]]、[[e-ppl1-alpha2alpha2]]、[[e-mb058b]]（2026-12-07 開頁：只標 PPL1-α′2α2 的 split-GAL4）、[[e-nachr]]、[[e-ttx]]（2026-12-07 開頁）、[[e-mbon-alpha2sc]]、[[e-smp353-354]]、[[e-smp108]]（2026-12-04 開頁：MBON-α1 的訊號離開蕈狀體之後的兩層中繼）
- 來源：[[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（2026-12-07 收錄）、[[s-cohn-2015-coordinated-neuromodulation]]、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-aso-2016-dan-cell-type-rules]]、[[s-felsenberg-2017-re-evaluation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-burke-2012-octopamine-dopamine-reward]]、[[s-aso-2019-nitric-oxide-cotransmitter]]、[[s-mao-2009-dopaminergic-neuron-types]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-yamada-2023-second-order-conditioning]]、[[s-aso-2023-upwind-neurons]]、[[s-eschbach-2021-learned-innate-valence-integration]]、[[s-li-2020-mb-connectome]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-jovanoski-2023-reward-seeking-despite-punishment]]、[[s-wang-2023-forgotten-memory-retrieval]]、[[s-gkanias-2022-incentive-circuit]]、[[s-bennett-2021-rpe-model]]、[[s-jiang-2021-heterogeneous-dopamine-model]]、[[s-perisse-2016-feedforward-inhibition-toggle]]（不是 MBON→DAN，而是本節多處引用的那條 MBON→MBON 抑制的功能出處）、[[s-yamagata-2015-distinct-reward-dans]]（2026-12-09 收錄：本庫「stm-PAM／ltm-PAM」這組切法與 PAM-α1 傳遞長期記憶獎賞的原始出處）


### [[t-mbon-to-action]]｜學到的價值怎麼變成動作：MBON 下游的讀出

MBON 的活動怎麼變成果蠅的動作？成蟲的逐型活化顯示推動靠近或走開大致依傳遞物質分邊，而迎風神經元把兩型 MBON 的訊號整合成迎風移動；二選一的分數和迎風行為可以分開，所以「學到了」和「怎麼走過去」是兩件事。幼蟲的通則與成蟲不同。**關掉一條通道這一面有兩篇，而且方向相反**：Owald 2015 關掉推人走開的三型麩胺酸 MBON，天真躲避翻成趨近；2026-12-04 加入的 Perisse 2016 關掉壓在它們上面的那顆 GABA MBON，躲避反而更強——兩個相反的方向指向同一個架構。2026-12-03 加入的 Zimmerman 2026 再加一個維度：**同一型 MBON 讀出的是左右哪一邊**——只點亮左右一對當中的一顆，幼蟲的轉彎就有左右偏向，而價值與側別是兩件可以分開的事。 2026-12-04 加入的 Toshima 2026 補的不是新維度，而是一個一直沒人做的對照：**同樣的運動狀態可以配上相反的氣味偏好**，所以幼蟲的偏好分數不是爬行能力的副產品——但「少轉彎＝靠近」這條換算也因此不是恆等式。

- 實體：[[e-smp353-354]]、[[e-smp108]]（兩層讀出 MBON 訊號的蕈狀體外神經元，2026-12-04 開頁）、[[e-mbon-alpha1]]、[[e-mbon-alpha3]]、[[e-mbon-gamma5beta2a]]、[[e-mbon-beta2mp]]、[[e-mbon-v2-cluster]]（M4β′ 與 V2 群，2026-12-04 開頁）、[[e-lateral-horn]]、[[e-superior-protocerebrum]]（2026-12-10 開頁）
- 概念：[[c-convergence-neuron]]（幼蟲用「同時收 MBON 與側角輸入」定義的讀出層，2026-12-04 開頁）
- 來源：[[s-aso-2014-mbon-valence]]、[[s-aso-2023-upwind-neurons]]、[[s-owald-2015-mbon-activity-behavior]]、[[s-barnstedt-2016-kc-cholinergic]]（不關掉 MBON 的輸出，而是切掉它的輸入：降低 M4/6 的菸鹼型受體次單元，天真躲避同樣翻成趨近）、[[s-perisse-2016-feedforward-inhibition-toggle]]、[[s-yamada-2023-second-order-conditioning]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-eschbach-2021-learned-innate-valence-integration]]、[[s-tully-1985-classical-conditioning]]、[[s-vogt-2014-shared-visual-olfactory-circuits]]、[[s-li-2020-mb-connectome]]、[[s-zimmerman-2026-larval-mb-laterality]]、[[s-toshima-2026-individual-dan-multifunction]]、[[s-wang-2026-sp-convergence-divergence]]（新增一個維度：**突觸長在下游樹突的哪一段**也是權重——近端的抑制能把遠端的興奮一次短路掉）、[[s-wu-2017-sequential-mbon-protein-synthesis]]（三型 MBON 在 24 h LTM 鞏固期依序 0–12／2–14／4–16 h 需 ORB 局部轉譯，且提取期皆需輸出）、[[s-yang-2016-additive-arm-mb-subsets]]（`MBON-β2β′2a` 與 `MBON-β′2mp` 以麩胺酸能傳遞加成貢獻 3 h 冷休克 ARM 提取）、[[s-feng-2021-npf-inhibits-dan-ltm]]（10xS 活化一對 NPF 陽性 `DAL2` 神經元，經 NPF 抑制 PPL1-α2α′2 與 PPL1-α3 的訓練後干擾以門控 LTM 鞏固）、[[s-pai-2013-orb-mb-v3-ltm]]（全庫逾 13 頁引用之奠基缺篇：確立每半腦 2 顆 MB-V3／MBON-α3 依賴 ORB/CaMKII/FMR/STAU/PUM 局部轉譯與 8–16 h／提取期輸出形成 ST 1 天 LTM）、[[s-lee-2011-serotonin-dpm-arm]]（2026-12-20 收錄：確立一對 [[e-dpm-neuron]] 合成並釋放 5HT 作用於 α/β 葉 `d5HT1A` 受體並沿 [[e-radish]] 通路調控 3 h 嫌惡 ARM）

### [[t-innate-learned-integration]]｜先天與習得的價值在哪裡整合

天生的好惡與學來的好惡在哪裡加總？三個位置：神經氈的匯聚區、成蟲的多巴胺神經元（電壓成像）、幼蟲 MBON 下游的匯聚神經元（電顯追蹤）。三者不互斥，也沒有一篇在同一個實驗裡同時測過兩處。**第一個位置在 2026-12-10 換了一個量級**：原本只有 Aso 2014a/b 的解剖推測加一顆候選細胞，Wang 2026b 用同樣的四塊神經氈圈出 1,411 顆成蟲神經元，還把其中兩顆攤成樹狀圖、逐個突觸量出「蕈狀體送來的比側角送來的更靠近輸出端」——**「誰壓得過誰」第一次有了可以量的結構依據，而這一篇一個功能實驗也沒做**。另有三篇補的是反方向——教學訊號流出去改變先天行為：Jovanoski 2023（人工活化獎賞多巴胺神經元就直接削弱對電擊的先天迴避，不需學習）、Perisse 2016（雙向操作一顆抑制性 MBON 就改變未訓練果蠅的氣味趨避）、以及 2026-12-04 加入的 Toshima 2026（幼蟲版的同一個方向，**而且是這條線唯一排除了「運動能力被改掉」這個混淆的一篇**）。

- 概念：[[c-convergence-neuron]]（這條線的核心術語；2026-12-04 開頁，並釐清「匯聚區」與「匯聚神經元」是兩個尺度）；實體：[[e-lateral-horn]]、[[e-superior-protocerebrum]]（SMP／SIP／SLP／CRE 四塊合起來當成一個單位看；2026-12-10 開頁）、[[e-smp353-354]]、[[e-oa-vpm3]]（2026-12-10 開頁）
- 來源：[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-huang-2024-dopamine-memory-dynamics]]、[[s-eschbach-2021-learned-innate-valence-integration]]、[[s-aso-2023-upwind-neurons]]、[[s-jovanoski-2023-reward-seeking-despite-punishment]]、[[s-perisse-2016-feedforward-inhibition-toggle]]（雙向操作一顆抑制性 MBON 就改變未訓練果蠅的氣味趨避，但沒有任何側角量測）、[[s-toshima-2026-individual-dan-multifunction]]（幼蟲版的同一個方向：只給光就改變爬行與光偏好；庫內唯一排除了運動混淆的一筆）、[[s-wang-2026-sp-convergence-divergence]]（把第一個位置從解剖推測推到逐突觸的接線圖：1,411 顆上原腦神經元、三個虛無模型都被拒絕、SMP353 與 SIP015 的突觸位置給出相反的優先權順序；**零功能實驗**）

---

## 習慣化與去習慣化：沒有獎賞也沒有懲罰的那一種學習

**同一個氣味一直聞下去，果蠅就不太躲它了；這時候給牠一個完全不相干的刺激，躲避又回來。** 這是 2026-12-07 成立的問題群（tag `habituation`），也是本庫第一個**整群都不涉及獎賞或懲罰配對**的問題群。前面幾群問的都是「配對之後突觸怎麼變」，這一群問的是另一件事：**反應變弱本身是不是也要用到同一套零件**。這一群目前有兩篇，而兩篇講的是同一格（α′3）上的兩件事，不是同一件事的兩種主張——所以依開頁門檻（至少兩篇對同一件事有實質的話要說，而且說的不一樣）**還開不出 `t-` 主題線**，兩篇目前掛在 [[c-nonassociative-learning]] 底下。

[[s-pribbenow-2022-postsynaptic-plasticity]] 量的是訊號：重複給同一個氣味十次，α′3 區室 MBON 的鈣反應由中位數約 0.32 掉到約 0.07，而同一格的 Kenyon 細胞幾乎不動——**變弱的地方在突觸後**。[[s-charonitakis-2026-dishabituation-circuit]] 量的是行為：連續吹四分鐘氣味造成習慣化，再用一次電擊或一陣酵母味把躲避叫回來，然後逐個節點關掉或打開，問「少了誰就做不到」。**兩篇用的是同一條驅動品系 `MB027B`、同一批細胞**（見 [[e-mb027b]]），而且互不引用——這個交集是本庫接出來的。

第二篇的結構主張值得單獨記一筆：**習慣化與去習慣化不是同一條路的正反兩端，而是蕈狀體裡兩組對立的零件**。α′β′ 那一側製造習慣化，αβ 與 γ 那一側製造去習慣化；兩群多巴胺神經元依去習慣化刺激的**好壞**分工（PAM 管趨近的、PPL1 管嫌惡的），而 APL 這顆大抑制性神經元依**是不是同一個感官**分工。最後一筆是時間：去習慣化的效果**在兩分鐘內就衰退回去**，所以它是暫時覆蓋，不是把習慣化擦掉。**但這一整套都只有行為證據——該篇全篇沒有任何神經活動量測。**

- 概念：[[c-nonassociative-learning]]（本群的核心術語頁，含習慣化與去習慣化的定義與八條陷阱）、[[c-performance-index]]、[[c-valence-coding]]、[[c-feedforward-inhibition]]、[[c-acquisition-vs-retrieval]]
- 實體：[[e-apl-neuron]]、[[e-lateral-horn]]、[[e-mb027b]]（2026-12-07 開頁，本群兩篇的共同工具）、[[e-mb110c]]（2026-12-07 開頁）、[[e-mbon-alpha2sc]]、[[e-mbon-gamma1pedc]]、[[e-chr2-xxl]]、[[e-shibire-ts]]、[[e-t-maze]]
- 來源：[[s-pribbenow-2022-postsynaptic-plasticity]]（熟悉度學習：十次氣味、鈣成像加理毛行為）、[[s-charonitakis-2026-dishabituation-circuit]]（四分鐘暴露、T 迷宮躲避分數、十四張圖的逐節點沉默與光活化）

---

## 視覺的學習與記憶

**果蠅記住看到的東西時用的是哪一塊腦，本庫目前的來源給出互不相容的答案。** 這是 2026-11-21 成立的問題群（tag `visual-learning`），也是本庫第一個不以蕈狀體為中心的問題群。這一群成立時，本庫原有的二十餘篇幾乎都以氣味為條件刺激，多巴胺、KC 與 MBON 的規則全是在嗅覺裡量出來的；把「要記住的東西」換成顏色或地點之後，連「蕈狀體參不參與」都還沒有定論。這一群目前有**六篇**（2026-11-24 加入蕈狀體連結體、2026-12-01 加入羅盤細胞、2026-12-05 加入視覺操作型制約），所以它記錄的是爭點而不是結論。

### [[t-visual-learning-circuits]]｜果蠅用哪一塊腦記住看到的東西

一篇說視覺**位置**學習完全不需要蕈狀體、必要節點在橢球體的 R1 環；一篇說**顏色**記憶需要蕈狀體的 γ 葉、而且走的是同一批多巴胺神經元與同一個受體；兩篇在連結體裡確認視覺訊息確實進得了蕈狀體——一份用 hemibrain 半腦（[[s-li-2020-mb-connectome]]，約 8% 的 Kenyon 細胞以視覺為主，而且腹側與背側副萼走的是直接與間接兩條相反的路），一份用 FlyWire 全腦——但兩篇都完全沒有測功能，而且它們對視覺 Kenyon 細胞的突觸形態說法相反（[[syn-contradictions]] 1.15）。三者的作業、操作範圍與讀數刻度都不同，所以現在還不能說誰對；**不能裁決的理由本身就是這一頁的主要內容**（登記為 [[syn-contradictions]] 1.13）。另一個關聯的分歧是「視覺 Kenyon 細胞有幾顆」：光學計數約 75 顆、連結體計數 147 顆，差近一倍（1.14），而在它被釐清之前，「某個遺傳操作有沒有蓋到視覺 KC」就沒有分母可算。

**2026-12-05 加入的一篇不回答腦區問題，卻改變了這一群的作業清單。** [[s-manna-2026-learning-individuality]] 用 64 座並行的 Y 迷宮做視覺的**操作型**制約（果蠅走進綠臂才被電、走回藍臂才斷電），問的是「學習會不會擴大基因完全相同個體之間的行為差異」。它全篇沒有任何神經層次的量測，所以對矛盾 1.13 不提供證據；但它帶來兩件事。第一，**本群三個視覺作業裡有兩個其實是操作型的**（找涼磚、躲綠臂），而 Vogt 2014 的主協定是古典制約——這是「地點 vs 特徵」之外的第二個未控制變數（見 [[c-operant-conditioning]]）。第二，***dunce* 在視覺的操作型作業上也失效**（27.8% 對 30.8%，p = 0.20；同場野生型 10.5% 對 32.5%，p = 2.52e–10），這是本庫第一筆跨出嗅覺古典制約的 *dunce* 證據（見 [[e-dunce]]）。**它的歸屬是暫定的**：作業是視覺的，但它的主張屬於「個體化」那一群；等第二篇行為個體性的來源進來再決定要不要另立問題群。

- 概念：[[c-acquisition-vs-retrieval]]、[[c-neurotransmitter-prediction]]、[[c-sparse-coding]]、[[c-performance-index]]、[[c-us-substitution]]、[[c-operant-conditioning]]（本群三個視覺作業有兩個是操作型的）
- 實體：[[e-ellipsoid-body]]、[[e-ring-neuron]]、[[e-trackball-assay]]、[[e-kir2-1]]、[[e-color-conditioning-arena]]、[[e-dumb2]]、[[e-mb247-gal4]]、[[e-mb008b]]、[[e-ito-shock-grid]]
- 來源：[[s-ofstad-2011-visual-place-learning]]、[[s-vogt-2014-shared-visual-olfactory-circuits]]、[[s-ganguly-2024-visual-inputs-to-kc]]、[[s-li-2020-mb-connectome]]、[[s-basnak-2025-head-direction-cue-learning]]、[[s-manna-2026-learning-individuality]]（視覺操作型制約，88 個 DGRP 品系、近五十萬次決定；無任何神經量測）、[[s-nobel-2025-mate-copying-ltsm]]（2026-12-18 收錄：純 2D 交配照片即可驅動 α/β＋γ 蕈狀體與新蛋白質合成依賴之長期社會記憶）

---

## 氣味代碼的刻板性與個體化

**同一個氣味在每隻果蠅的嗅葉點亮同一組嗅小球，在蕈狀體卻點亮一群至今找不出固定樣式的 Kenyon 細胞。** 這是 2026-11-24 成立的問題群（tag `mb-odor-coding`），由使用者讀 [[s-aso-2014-mb-architecture]] 的科普文時提出的兩個問題逼出來：「真的每隻果蠅都不一樣嗎」與「學習會不會改變 PN 到 KC 的接線」。前者使本庫發現自己把一句三手轉述寫成了定論，後者使本庫發現庫內沒有一篇來源測過這件事（2026-12-08 重新 `grep` 並重數：全庫 63 篇，仍然沒有一篇；原句寫「28 篇」，寫於全庫 28 篇時）。這一群關心的是**學習之前**的那張代碼表——它在哪一層固定、在哪一層失去固定、以及固定與否如何限制了「能從一份連結體推論到哪裡」。

### [[t-stereotypy-to-individualization]]｜氣味代碼在哪一層不再固定

嗅葉那一層固定得很徹底（氣味對應一組位置固定的嗅小球；**「PN 的形態在個體間可疊合」這一句 2026-12-08 查不到庫內依據，已降級為 `？待查`**——庫內最接近的證據是 [[s-caron-2013-random-convergence]] 引言轉引 Jefferis 等 2007 的「PN 軸突在側角的投射是刻板的」，而本庫未收錄那一篇），而蕈狀體的萼「丟棄」了這個秩序：每顆 Kenyon 細胞從約 200 條投射神經元裡抓 6 條左右，知道一條推不出其餘。但「丟棄」不等於均勻亂灑——[[s-li-2020-mb-connectome]] 實測出結構，而結構在「KC 型別 × 嗅小球」這個層級（相對幅度 9–14%，γ 型看不到偏離），不在單顆 KC 的組合；[[s-ganguly-2024-visual-inputs-to-kc]] 在視覺側連隨機與刻板兩個模型都分不開。**2026-12-08 加入的 [[s-chan-2026-biased-connectivity-categorization]] 又往下挖了一層：被 αβ 與 α′β′ 多接到的那些投射神經元，恰好都是食物氣味的通道（空間上也較近），γ 沒有這個偏向**——所以型別層級那個固定的偏好有生態上的內容，不是隨便偏向某幾個嗅小球。**但這一篇與 [[s-caron-2013-random-convergence]] 的摘要正面牴觸**（該篇寫「不同類別的 KC 也不像是優先整合來自特定嗅小球組合的輸入」），兩篇的洗牌模型不同，已登記為未裁決的矛盾（[[syn-contradictions]] 1.28）。秩序在輸出端以另一種形式回來：**回來的是 21 型 MBON「誰讀哪一段、推動靠近還是走開」的固定分工，不是內容**——同一型 MBON 的氣味反應在天真個體之間就已經分歧，而且被歸因於可塑性。學習寫在 KC→MBON 那一層而不是接線上（[[s-hige-2015-heterosynaptic-plasticity]] 直接量到 KC 的代碼沒動、MBON 的輸入降約九成），但「接線不會因學習而變」在本庫是**沒有人測過**，不是已被否證。

**行為那一側 2026-12-05 第一次有了來源，但它列在上面的「視覺的學習與記憶」。** [[s-manna-2026-learning-individuality]] 證明學習會持續擴大基因完全相同個體之間的**行為**分歧，正好補上 [[s-hige-2015-individualized-mbon-tuning]] 缺的那一塊（該篇量到神經層次的個體化，卻從未訓練過果蠅）。**但兩篇一個細胞都沒有共用、模態也不同（嗅覺對視覺），所以合起來仍然做不出那個關鍵實驗**——在同一批果蠅身上，讓一半學習、一半不學習，再量同一型 MBON 的個體間差異（已登記為 [[syn-contradictions]] 3.62）。

**2026-12-08 另一篇從完全不同的方向進到這一群：代碼的稀疏度不是固定的，它每天晚上被重設一次。** [[s-chen-2026-sleep-sk-pattern-separation]] 量的不是「個體之間一樣不一樣」，而是**同一隻果蠅在睡與不睡之間一樣不一樣**：剝奪一夜睡眠之後，Kenyon 細胞的族群稀疏度從 0.938 掉到 0.902，兩種相似氣味引發的細胞群相關係數由 0.48 升到 0.77，而行為上牠就分不開那兩種氣味了。**這對「代碼表」這個比喻是一個限制：稀疏度這個參數由抑制性的 [[e-apl-neuron]] 即時控制，而 APL 的可興奮性會隨睡眠史改變**——所以就算接線固定，讀出來的樣式也不保證固定。注意本庫對該篇的稽核：行為那一側的直接組間檢定並不顯著（見該頁）。

**2026-12-09 補上這一群長年缺的那一篇原始量測，而它同時關掉一個 `？待查`、打開一個新的。** [[s-honegger-2011-sparse-coding-population]] 是庫內第一筆族群層級的 Kenyon 細胞氣味反應量測，也是「一種氣味活化約 5% 的 KC」這句話的出處——這句話在它收錄之前，已經被庫內五頁、以三個互不相同的版本轉引了。對帳的結果是：**「5%–10%」與原文相符；「15%–20%」的上緣有依據、下緣在原文裡找不到；而「5% 強而可靠、15% 弱而不可靠」這組點值根本不是量測值，是 [[s-manoim-2026-voltage-dependent-machr-b]] 模型的設定。** 三個版本之所以對不起來，根本原因是**兩個不同的量被混用**：套不套「同一氣味五次中要有三次顯著」這道可靠度門檻，差 2 到 4 倍。量法的分歧已另立 [[c-population-sparseness]] 一頁收容。**對本群更直接的貢獻是它的空間分析**：18 隻果蠅、每隻 10,000 次置換檢定，有反應的 Kenyon 細胞在細胞體層既不群集、調諧相近的也不相鄰，而同一批調諧曲線換到 MDS 坐標上就排得出拓樸——**這是本群少數附了陽性對照的陰性結論**。

**2026-12-11 這一群第一次有了一篇「從氣味分子算到 Kenyon 細胞誰先開口」的完整模型，而它把本群最核心的那個前提當成免費的。** [[s-lazar-2026-olfactory-intelligence]] 主張氣味的身分不寫在「哪些 KC 被活化」裡，而寫在**哪些 KC 先發出第一個尖峰**這個順序裡：同一個氣味的四個濃度順序幾乎相同，不同氣味差很多，104 種氣味兩兩比對的錯誤率 0.61%。它也把抑制性的 APL 回饋關掉再量一次（在模型裡，不在果蠅身上）——關掉之後 KC 不再稀疏、輸出重新隨濃度分開。庫內另一筆同型操作是 [[s-minnick-2026-untrained-connectome]]，但那篇的模型把 APL 誤判成興奮性，所以方向相反。**但該篇寫「每顆 KC 從 23 條通道抓 6–7 個爪」就直接開始算，抽法、次數、隨機種子全篇沒有交代**，而 0.61% 是在同一套接線上自己跟自己比出來的，所以它衡量的是代碼穩不穩，不是代碼換一隻果蠅還認不認得。本群的缺口清單因此多一條（見主題頁「第六個缺口」）。

**2026-12-11 的第二篇把這一群的問題換了一個方向問：代碼固定與否不談，先問它寬一點窄一點有沒有差。** [[s-lin-2014-apl-sparse-decorrelation]] 是庫內**唯一一篇直接阻斷 KC–APL 回饋迴路、並在同一篇裡量到稀疏度、氣味間相關與行為三者**的來源（⚠️ 2026-12-11 收工前更正了一次過度宣稱：[[s-chen-2026-sleep-sk-pattern-separation]] 也以睡眠剝奪改變了稀疏度並量了行為辨別，所以本篇不是「唯一」。**本篇真正獨有的是操弄的層次**——直接阻斷 KC–APL 回饋迴路的突觸輸出，並在同一篇裡量到稀疏度、氣味間相關與行為三者；Chen 2026 操弄的是睡眠狀態，其 APL 專一的 SK 敲降組只量行為、沒有任何一組做鈣造影。）它把 [[e-apl-neuron]] 關掉：Kenyon 細胞的代碼變寬（族群稀疏度約 0.966 → 0.924）、不同氣味的樣式變像（相關約 0.097 → 0.235），而果蠅**只**學不會分辨兩種相似的氣味（23.1 掉到 5.9 個百分點），分辨不相似氣味的能力完全不受影響。**關鍵的設計是那個不相似的對照氣味**：作者從 [[e-hallem-carlson-2006]] 的受體反應表裡挑出整體活動最低的 δ-癸內酯，它在失去 APL 之後葉反應照樣變強，**但代碼沒有變寬、也沒有與對手變像，行為就沒事**。所以本篇的結論不是「稀疏重要」，而是**「稀疏之所以重要，只因為它讓表徵彼此不相關」**——這條區分已另立 [[c-pattern-separation]] 一頁收容。它同時關掉本群兩個掛了很久的缺口：[[e-apl-neuron]]「壓稀疏沒有直接證據」自此不成立（但「抑制有多強」仍然空著），而庫內出現「Lin … 2014」的 16 個檔裡，只有 7 個確定指本篇、**5 個確定指同年另一篇水獎賞論文**（另有 3 個只印作者姓與年份、無法判定，1 個是誤命中），已逐檔分清（該來源頁 3.9 節）。

- 概念：[[c-sparse-coding]]、[[c-population-sparseness]]、[[c-pattern-separation]]、[[c-mb-compartment]]、[[c-valence-coding]]、[[c-operant-conditioning]]、[[c-odor-generalization]]、[[c-connectome-model]]、[[c-divisive-normalization]]
- 實體：[[e-kenyon-cell]]、[[e-mbon]]、[[e-accessory-calyx]]、[[e-projection-neuron]]、[[e-hallem-carlson-2006]]、[[e-gmr71g10-gal4]]、[[e-apl-neuron]]、[[e-mb010b]]、[[e-ok107-gal4]]、[[e-gcamp]]
- 來源：[[s-honegger-2011-sparse-coding-population]]、[[s-aso-2014-mb-architecture]]、[[s-aso-2014-mbon-valence]]、[[s-hige-2015-heterosynaptic-plasticity]]、[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-li-2020-mb-connectome]]、[[s-ganguly-2024-visual-inputs-to-kc]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-caron-2013-random-convergence]]、[[s-hige-2015-individualized-mbon-tuning]]、[[s-chan-2026-biased-connectivity-categorization]]、[[s-chen-2026-sleep-sk-pattern-separation]]、[[s-lazar-2026-olfactory-intelligence]]、[[s-lin-2014-apl-sparse-decorrelation]]、[[s-cheng-2025-hybrid-pn-kc-networks]]、[[s-bergmann-2026-conflicting-adaptations-kc-apl]]

---

## 睡眠與激發狀態

**同一批細胞，換一個讀數。** 這是 2026-12-04 成立的問題群（tag `sleep-arousal`），由 [[s-reyes-2026-vpm3-sleep-arousal]] 逼出來：本庫既有的頁面把 γ 型 Kenyon 細胞、PAM 與 PPL1 多巴胺神經元、MBON5（γ4>γ1γ2）、MBON11（γ1pedc>α/β）寫成學習的零件，而這一群的來源用同一批驅動品系、同一批細胞，量的是**睡多久**。這不是學習那一側的延伸，是另一套讀數——所以它自成一群，而不是掛在既有的主題底下。

### [[t-sleep-and-memory]]｜睡眠與記憶：睡不夠一定記不住嗎？

2026-12-13 週日門檻回查正式開頁，並排五篇來源回答同一個問題的不同面向：[[s-yan-2026-pam-dpm-sleep-ltm]] 講**學習之後**的睡眠干擾如何影響長期記憶，但同時給出五項將「睡不夠」與「記不住」脫鉤的操弄；[[s-chen-2026-sleep-sk-pattern-separation]] 講**學習之前**一夜不睡如何經由 [[e-apl-neuron]] 上的 SK 通道加深後超極化、削弱 Kenyon 細胞稀疏編碼，只損及相似氣味的辨別（但跨組直接檢定未達顯著，救回那一步達顯著）；[[s-kumar-2026-amp-sleep-plasticity]] 系統檢驗四群抗菌胜肽缺失突變株，發現突變株睡得少但味覺短期記憶與多項睡眠可塑性大多正常，睡眠與記憶在多個層次上可各自獨立；另並排 [[s-wu-2025-octopamine-brp-heterogeneity]]（γ 葉內源 Brp 區室梯度與章魚胺調控）與 [[s-kurata-2026-clock-neuron-octopamine-ltm]]（把睡眠當作排除混淆的對照）。

**第三篇把這一群的問題換了一個方向：睡眠在學習之前做了什麼。** Chen 2026 讓果蠅一夜不睡，牠分不開**相似**的兩種氣味（**同樣兩種成分 OCT 與 MCH，只是比例一個 4:1、一個 1:4**），分得開不相似的；打開腦看，Kenyon 細胞的族群稀疏度從 0.938 掉到 0.902，兩種相似氣味點亮的細胞群變得更像；Kenyon 細胞自己的內在電性沒有變，變的是壓它們的那顆抑制性神經元——[[e-apl-neuron]] 身上由 **SK 通道**（小電導鈣活化鉀通道）媒介的後超極化在剝奪後變大（−2.5 → −6.1 mV）、補眠後變小，而**只在 APL 裡敲掉 SK 就把剝奪後的辨別力救回來**。**本庫的稽核另外指出：行為那一側的結論全部建立在組內的訓練前後比較上，直接的組間檢定（有睡 vs 剝奪）*p* ＝ 0.1025 與 0.1267 都不顯著，而救回那一步的組間檢定（*p* ＝ 0.0347）成立**——細節與引用建議見該頁「問題與限制」。

**這一群現在最清楚的空缺，是一個只差一個實驗的空缺：** 本庫沒有任何一篇來源在**同一批果蠅**身上同時量過 γ1 區室的睡眠角色與學習角色（已登記於 [[syn-contradictions]]）。γ1 在 [[s-perisse-2016-feedforward-inhibition-toggle]] 是前饋抑制的來源、在 [[s-huang-2024-dopamine-memory-dynamics]] 是長期記憶的閘門，而 Reyes 2026 引用的前人資料說它是章魚胺突觸密度最高、密度還會因睡眠剝奪改變的區室。

- 概念：[[c-sleep-regulation]]（**六篇**量過睡眠的來源怎麼量、分鐘數為什麼不能直接比；[[s-kurata-2026-clock-neuron-octopamine-ltm]] 只把睡眠當成排除混淆的對照，不屬本問題群；Chen 2026 是唯一不用 TriKinetics 活動管、改用影像追蹤的一篇，Kumar 2026 則是繼 Reyes 2026 之後第二篇實測震動喚醒閾值的來源）、[[c-sparse-coding]]（族群稀疏度怎麼算）
- 實體：[[e-fan-shaped-body]]（扇形體，睡眠開關與 MBON 的出口在同一個構造上）、[[e-octopamine-receptor]]、[[e-kir2-1]]、[[e-dtrpa1]]、[[e-w1118]]
- 來源：[[s-reyes-2026-vpm3-sleep-arousal]]、[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-chen-2026-sleep-sk-pattern-separation]]、[[s-kumar-2026-amp-sleep-plasticity]]

---

## 行為讀數與抉擇的動態

**同一個分數，兩種完全不同的過程。** 這是 2026-12-06 成立的問題群（tag `choice-dynamics`），由 [[s-stea-2026-choice-dynamics]] 逼出來：本庫多數行為來源的結論建立在「訓練完、等兩分鐘、數兩邊各有幾隻」這一個數字上（[[c-performance-index]] 的用法表 34 列即為清單，另見 [[e-t-maze]]；少數例外已在該表標出，最接近的是 [[s-aso-2023-upwind-neurons]] 的迎風位移與 [[s-matsuno-2026-age-related-memory-generalization]] 的躲避指數），而這一群的來源問的是**那兩分鐘裡發生了什麼、以及那個數字漏掉了什麼**。它不是任何一條迴路主題的延伸——本篇全文正文沒有出現蕈狀體、Kenyon 細胞、MBON 或多巴胺（本庫已逐一 `grep`），它的全部接點都在讀數這一層。

**本群目前只有一篇，所以沒有主題頁，也沒有概念頁。** 依開頁門檻（`t-` 要兩篇對同一件事說的話不一樣、`c-` 要兩篇實際用它算出東西），停留時長（bout duration）、兩種 PI 並用、個體層次的行為分布這三個候選都只有一篇在用，一律留在來源頁的「待開頁面」清單裡等第二篇。

**與既有頁面最緊的兩個接點：**

- **[[c-performance-index]]**：本篇是該頁用法表的第 34 列，也是表上**唯一一列既不操作迴路也不操作基因、只研究這個分數本身的來源**（查核範圍是該表 34 列；[[s-matsuno-2026-age-related-memory-generalization]] 同樣指出 PI 的盲點並換掉它，但它的主問題是老化對記憶泛化的影響；[[s-aso-2023-upwind-neurons]] 同樣示範了 PI 看不到什麼，但它是在做迴路實驗）。它同時讓該頁的陷阱 20 被更正——「個體層次的讀數」原本被當成 [[s-manna-2026-learning-individuality]] 獨有的一類，實際上「個體層次／有無互換／量訓練期還是測驗期」是三個可分開的維度。
- **[[s-manna-2026-learning-individuality]]**（列在「視覺的學習與記憶」底下）：兩篇都畫得出每一隻果蠅的值，而且引用同一批個體性文獻（De Bivort et al. 2022），但**兩篇都沒有引用對方**，作業（嗅覺古典制約 vs 視覺操作型制約）與讀數也不同。**要不要把兩篇併成一個「行為的個體性」問題群，等第三篇來源進來再定**——本篇沒有量化個體差異本身，所以它還不是那一群的第二篇。

- 概念：[[c-performance-index]]（兩種 PI 的定義、排除規則、陷阱 20 與 21）
- 實體：[[e-t-maze]]（本群存在的理由：它是被對照的那個裝置）、[[e-olfactory-arena]]（庫內第四座圓形場地的比較）、[[e-canton-s]]、[[e-dunce]]
- 來源：[[s-stea-2026-choice-dynamics]]

---

## 攻擊行為與內在狀態

**同一顆細胞，第三種讀數。** 這是 2026-12-10 成立的問題群（tag `aggression`），由 [[s-wang-2026-hunger-aggression-mbon11]] 逼出來。它與「睡眠與激發狀態」那一群的成立理由幾乎相同——用的是本庫既有的細胞與驅動品系（MBON11 ＝ γ1pedc>α/β、PPL101 ＝ PPL1-γ1pedc，驅動品系 [[e-mb085c]]、[[e-mb112c]]、[[e-mb262b]]、[[e-mb502b]]、[[e-mb320c]]、[[e-mb438b]]），量的卻是**雄蠅之間的打架**。它不談學習，依本庫範圍的「蕈狀體本身，即使不談學習」一條收進來。

**這一篇說的事。** 餓著的果蠅比較兇，而且兇到什麼程度跟著餓的「種類」與「程度」走——缺蛋白質的果蠅在有蛋白質的食物上特別兇，缺碳水的在糖水上特別兇，餓得越久越兇。作者把這整個換算追到一顆細胞上：**MBON11 不是攻擊的開關，而是一個乘數。** 光活化它，在有食物的圓室裡撲擊放大約十倍；同樣的活化，圓室裡沒有食物時幾乎什麼都沒發生。乘數的大小被量了出來（光強度 0.5／1／2 mW/cm² 給出斜率 2.27／3.95／4.55；飢餓 0／7／14 小時給出 0.88／1.37／2.00），而乘數的物理身分就是這顆細胞的膜興奮性——飢餓時同樣的注入電流讓它放出更多動作電位（斜率 0.47 對 0.35）。旋鈕由誰轉？同一格的多巴胺神經元 PPL101，而它的訊號方向與 MBON11 相反（**吃飽時釋放多、飢餓時少**）。最後一層最新：**同一顆 MBON11 用兩個多巴胺受體各偵測多巴胺的一個變化方向**——Dop1R1 偵測上升、Dop1R2 偵測下降，敲低兩者對攻擊的效果方向相反。

**本群目前只有一篇，所以沒有主題頁。** 依開頁門檻（`t-` 要兩篇對同一件事說的話不一樣），一篇論文撐不起一條線。`TkFruM`、`撲擊（lunging）`、`gDA3m／gDA3h`、`JAABA` 等候選都只有一篇在用，留在來源頁的「待開頁面」清單裡等第二篇。

**與既有頁面最緊的三個接點：**

- **[[e-mbon-gamma1pedc]]**：這顆細胞現在同時掛著三種讀數——記憶（多篇）、睡眠（[[s-reyes-2026-vpm3-sleep-arousal]] 圖 6F，**陰性**）、攻擊（本篇，**陽性**）。**本庫不裁決**：三者的工具、時間窗與行為讀數都不同，而且沒有任何一篇在同一批果蠅身上量過兩種。
- **[[t-dopamine-to-plasticity]]**（第四環）：該環把選項排成「突觸前」與「突觸後」，兩者講的都是突觸的強弱。本篇加上第三種——多巴胺可以不經突觸，**直接改輸出神經元整顆細胞的興奮性**，而且一次半秒的多巴胺持續一兩百秒。
- **[[s-handler-2019-dopamine-receptor-timing]]**：那一篇在 Kenyon 細胞裡把 Dop1R1 與 Dop1R2 分開（時序敏感性），本篇在 MBON 裡把同兩個受體分開（膜興奮性的兩個方向）。**兩篇量的輸出不同，要再有第三篇才看得出這是不是一條通則。** 兩篇都用了 Gαq 抑制劑 YM-254890。

**本群最清楚的限制。** 本篇所有行為實驗都做**雄蠅**（撲擊是雄蠅之間的行為），而主圖的接線圖來自**雌性**腦（hemibrain、FlyWire），**論文沒有在任何地方標註這個差異**；只有 MBON11 → CRE021 → TkFruM 那一段用了雄性連結體 male-cns v0.9，而中間那顆 CRE021 的 GABA 身分是**預測**出來的。

- 概念：[[c-energy-metabolism-memory]]（代謝狀態的三套飢餓操作與四級蛋白質刻度）、[[c-whole-cell-patch-clamp]]（以「放電率對注入電流的斜率」當成內在狀態讀數）、[[c-valence-coding]]（它推的不是價性而是增益）、[[c-camp-signaling]]（庫內第一筆在 MBON 而非 KC 裡量 cAMP）、[[c-neurotransmitter-prediction]]（正文把圖說的 "predicted" 拿掉了）
- 實體：[[e-mbon-gamma1pedc]]、[[e-ppl1-gamma1pedc]]、[[e-dopamine-receptor]]、[[e-gtacr1]]（2026-12-10 開頁）、[[e-mb085c]]、[[e-mb262b]]、[[e-mb320c]]、[[e-mb502b]]、[[e-mb438b]]（皆 2026-12-10 開頁）、[[e-mb112c]]、[[e-hemibrain]]、[[e-flywire]]
- 來源：[[s-wang-2026-hunger-aggression-mbon11]]

---

## 蕈狀體的發育

**蕈狀體怎麼長出來、軸突怎麼延伸、神經母細胞何時停止分裂。** 這是 2026-12-12 成立的第九個研究問題群（tag `mb-development`），依本庫範圍「蕈狀體本身，即使不談學習」收進來。目前有兩篇來源：[[s-marquilly-2026-appl-vnd-mb-axon]] 以 CRISPR/Cas9 做出不連帶傷及鄰近基因 *vnd* 的乾淨無效等位 `Appl^C2.1`，證明 β 葉軸突生長主要由蕈狀體外圍神經元的 `vnd-A` 非細胞自主調控，並將 *Appl* 在成蟲蕈狀體 24 小時長期記憶中的必要性與發育期軸突缺陷（9%）徹底解離；[[s-chen-2026-kruppel-mb-neuroblast]] 則聚焦於製造 Kenyon 細胞的蕈狀體神經母細胞（MBNBs），證明轉錄因子 *Krüppel*（*Kr*）在蛹期低量表現並透過推動 `Imp → Syp` 轉換與支持 `E93` 表現來促使 MBNB 縮小與退場，與 `Kr-h1` 功能拮抗（零行為或記憶實驗）。

- 實體：[[e-mushroom-body]]、[[e-kenyon-cell]]、[[e-ok107-gal4]]、[[e-mb247-gal4]]、[[e-gal80ts]]
- 來源：[[s-marquilly-2026-appl-vnd-mb-axon]]、[[s-chen-2026-kruppel-mb-neuroblast]]、[[s-chung-2026-e93-kc-identity]]

---

## 實驗工具（實體頁）

不屬於單一主題、但讀實驗細節時常要查的工具：

- [[e-gcamp]]：鈣感測器，神經元活動時會變亮。庫內各篇用了十種左右的版本（逐一列在該頁），各自的亮度變化（ΔF/F：變化量除以基線亮度）不能跨篇比較
- [[e-epac-camp-sensor]]：cAMP 感測器
- [[e-cschrimson]]：紅光活化的光遺傳通道，用來以光代替懲罰或獎賞
- [[e-gtacr1]]：綠光**抑制**的光遺傳通道（2026-12-10 開頁）。它是本庫目前唯一的「照光即時抑制」工具，補的是「在行為的某一秒關掉某一型細胞」這個缺口；shibire^ts^ 要改溫度、Kir2.1 沒有時間解析度。庫內兩篇用它，**而本庫已有一條矛盾正出在這裡**：同一條品系（[[e-mb504b]]）、同一個讀數（天真電擊迴避），GtACR1 抑制讓迴避變弱、shibire^ts1^ 阻斷讓迴避正常（[[syn-contradictions]] 1.20，未裁決）。另一個共同限制是**兩篇都沒有做「不餵視黃醛」的對照**，所以綠光本身對行為的影響沒有被控制
- [[e-chr2-xxl]]：藍光活化的光遺傳通道，表現量高、關得慢，所以在很弱的光下就有效（2026-12-04 開頁）。庫內三篇用它，**而三篇的光強度換算後相差十倍以上、補不補視黃醛也各不相同**，所以「強光」「弱光」這兩個詞跨篇不可比
- [[e-mb054b]]：一次點亮幼蟲 DAN-f1 與 DAN-g1 兩顆細胞的 split-GAL4（2026-12-04 開頁）。它在庫內的角色是「兩顆」這個中間刻度——逐顆做不出懲罰記憶，兩顆一起就做得出
- [[e-3iy]]：餵食式的酪胺酸羥化酶抑制劑，把多巴胺合成擋住（2026-12-04 開頁）。庫內兩篇餵同一個濃度（5 mg/ml）但時機不同；**急性抑制與整個發育期抑制在同一個指標上的效果相反**，所以它不是 TH-RNAi 的替代品
- [[e-split-gal4]]：只在少數幾型神經元表現的驅動品系，決定「活化了誰」。個別品系另有頁：[[e-ok107-gal4]]、[[e-c305a-gal4]]、[[e-vt1211]]、[[e-mb099c]]、[[e-mb504b]]、[[e-mb043c]]、[[e-r58e02]]、[[e-r48b04-gal4]]、[[e-r15a04-gal4]]、[[e-th-gal4]]、[[e-c739-gal4]]、[[e-238y-gal4]]、[[e-mb247-gal4]]、[[e-mb008b]]、[[e-mb010b]]、[[e-r52h09-gal4]]、[[e-mb299b]]；其中 MB099C 與 R58E02 標記了哪些神經元，各篇說法不同，列為待裁決
- [[e-tbh]]：把酪胺變成章魚胺的酵素（2026-12-04 開頁）。**敲掉它不只少了章魚胺，還會讓酪胺堆積**，所以「Tβh 缺陷」的表現型不等於「缺章魚胺」的表現型——庫內兩篇用它的來源都沒有量過酪胺
- [[e-tdc2-gal4]]：標記章魚胺與酪胺神經元的驅動品系。它標的是**兩類**細胞（酪胺是章魚胺的前驅物），所以「活化 Tdc2 神經元」等於同時動兩種傳遞物；成蟲與幼蟲版本涵蓋的細胞數不同，不能互相代入
- [[e-ito-shock-grid]]：鍍在玻璃上的透明電擊格柵（2026-12-05 開頁）。它讓「從地板給電擊」與「從地板給顏色」第一次能同時做到，是庫內全部視覺制約裝置的共同零件。庫內**五篇**用過它（2026-12-08 加入 Chen 2026 後重數），**而五篇的電壓不可互比**——交流 60 V 對直流 30 V 對直流 75 V、脈衝對恆定、電極縫 0.1 mm 對 20 µm；只有一篇報告了電流
- [[e-mecamylamine]]：非選擇性的菸鹼型乙醯膽鹼受體拮抗劑（2026-12-06 開頁）。因為 Kenyon 細胞的輸出是膽鹼性的，它實際上就是「關掉 KC→下游」的開關。庫內四篇用它，**而濃度分兩派**：250 µM 能廢除 KC→MBON 的傳遞，100 µM 只造成強烈但不完全的下降——所以用 100 µM 的那兩篇拿掉的是大部分而非全部的膽鹼性興奮
- [[e-sparc]]：讓工具只在隨機一小部分目標細胞裡被做出來的系統（2026-12-08 開頁）。庫內兩篇用它，**而兩篇的角色相反**——一篇把「標到幾顆、標在哪一側」當成自變項，另一篇只是借它找到看得見的細胞；所以「用了 SPARC」不告訴你結論依賴什麼
- [[e-p2x2]]：遇到 ATP 就打開的通道，用化學方法活化神經元
- [[e-tnt]]：破傷風毒素輕鏈，永久阻斷神經元的化學傳遞（發育期就開始，不能只在某段時間關掉）
- [[e-dtrpa1]]：升溫時打開的通道，用加熱活化神經元，常用來以熱代替電擊或糖
- [[e-gal80ts]]：溫度控制的開關，讓基因操作只在成蟲期生效，避開發育期的影響
- [[e-kir2-1]]：讓神經元難以放電的鉀通道，用來長期靜音一群細胞；它關的是放電，不是傳遞物質的釋放
- [[e-dunce]]：果蠅最早篩出的學習突變之一，壞掉的是分解 cAMP 的酵素。庫內**四篇**用它（2026-12-06 加入 Stea 2026），**四篇的分數刻度互不相同、方向還不一致**（Λ 0–1 愈大愈好、PI 0–100 愈大愈好、T~shocked~ 0–1 愈小愈好、個體 PI −1 到 +1 而嫌惡為負）；其中只有 Manna 2026 與 Stea 2026 用的是同一個 BDSC 品系（6020）
- [[e-dumb2]]：多巴胺受體 DopR 的無效突變，插入片段帶 UAS，所以同一個等位基因既是突變、又能被叫回來表現
- [[e-r13f02]]：一段在幾乎全部 Kenyon 細胞中開啟表現的增強子片段，以 GAL4、LexA 或 split-GAL4 的一半三種形式出現在庫內四篇；三種形式標到的範圍不同
- [[e-vt49246-gal4]]、[[e-vt30604-gal4]]、[[e-r16a06-gal4]]：分別標到 αβ、α′β′、γ 三型 Kenyon 細胞的三條驅動品系（2026-12-04 開頁）。庫內兩篇（Wang 2023、Ullah 2025）用的是同一組品系，所以兩者的結果可以並比——**這是庫內少見的條件對齊**；但三條都沒有任何一篇附上標記範圍的影像或細胞數
- [[e-mb011b]]：標到 M4/M6 群**三型**麩胺酸 MBON（MBON-γ5β′2a、MBON-β′2mp、MBON-β′2mp_bilateral）的 split-GAL4，BDSC #68294（2026-12-04 開頁）。庫內六篇用過它，而它們給它**五種不同的名字**（三型／M4/6 群四型／兩型／MBON-γ5β′2a 一顆／MBON-β′2）；**庫內沒有一條只標 MBON-γ5β′2a 的品系**（最接近的 MB002B 強標的是 MBON-β′2mp），所以 MB011B 的效果一律是三型合起來的效果
- [[e-mbon-beta2mp]]：MBON-β′2mp，舊名 MB-M4／M4β′（2026-12-04 開頁）。M4/M6 群裡與 [[e-mbon-gamma5beta2a]] 配成一對的那一型；庫內五篇用到它，**而只有 Felsenberg 2018 的 R39A05 這一條品系只標它一型**，其餘全是兩型或三型一起，所以多數結論只到群層級
- [[e-mbon-v2-cluster]]：V2 群五型乙醯膽鹼 MBON，樹突都在垂直的 α／α′ 葉（2026-12-04 開頁）。庫內八篇用到，**全部是群層級**；而且「V2」這個名字在不同年代涵蓋三型或五型，舊名 MB-V2 只對到其中三型
- [[c-convergence-neuron]]：匯聚神經元——同時收 MBON 與側角輸入的細胞（2026-12-04 開頁）。Eschbach 2021 在幼蟲造的術語，判定要兩步（兩份下游名單＋「還要收到其他同類的輸入」這個附加條件）；**本庫在成蟲頁面上借用過這個詞，而那幾篇論文沒有用它**
- [[e-mb085c]]、[[e-mb262b]]：同一型（MVP2）的另外兩條 split-GAL4（皆 2026-12-10 開頁）。MB085C 是庫內這一型「功能最多樣」的那一條（四篇來源分別做阻斷、活化、鈣成像、雙向光遺傳＋電生理）；MB262B 一直扮演「第二條確認用品系」。**而這兩條有一個先前沒被記錄的問題：它們用的是同一對增強子，只是 AD 與 DBD 對調**（`R52H01-AD @VK00027, R52B07-DBD @attP2` 對 `R52B07-AD @attP40, R52H01-DBD @attP2`，由 [[s-wang-2026-hunger-aggression-mbon11]] 的補充表 S1 比對得出）。※ 推論：所以「兩條都看到效果」在排除脫靶上的力道弱於「MB085C 加 MB112C」
- [[e-mb320c]]、[[e-mb438b]]、[[e-mb502b]]：PPL1-γ1pedc 的三條 split-GAL4（皆 2026-12-10 開頁）。**MB320C 是庫內被引用最多的 DAN 品系（八篇），也是唯一能把操作限制在這一型的工具**（γ1 格另有一型 PPL1-γ1，較寬的品系會一起動到）；MB438B 另弱標 PPL1-α2α′2，而且它的插入位點 `attP40` 會與某些 LexA 品系衝突（[[s-hige-2015-heterosynaptic-plasticity]] 為此刻意不用它）。**同樣由補充表 S1 比對出：MB320C 與 MB438B 共用同一個 DBD**（`R22B12-DBD @attP2`），所以兩條也不是互相獨立的確認；三條之中只有 MB502B 的 AD 與 DBD 都與另兩條不同
- [[e-mb112c]]：只標 MVP2（MBON-γ1pedc>α/β）一顆的 split-GAL4（2026-12-04 開頁）。**庫內九篇用過它，而庫內各篇在需要「專一性的標準」時幾乎都用它**——Perisse 2016 把它與另一條 `R83A12`（另標六顆食道下神經節細胞）並用，就是為了排除那六顆細胞的貢獻
- [[e-r21d02-gal4]]：標到 M4β、M4β′、M6 **三型**「走開」型 MBON 的 GAL4（2026-12-04 開頁），涵蓋範圍比 [[e-vt1211]]（兩型）與 R66C08（只有 M6）大一級。**它集中了一個引用時的陷阱：涵蓋範圍、操作範圍與量測範圍是三件事。** Owald 2015 用它做行為、卻用 VT1211 做成像，而缺陷最深的是涵蓋較窄的 VT1211；Perisse 2016 用它驅動鈣指示劑，取像卻只取 M4β′ 軸突最腹側的一段
- [[e-r14h06-gal4]]：另一段 KC 增強子片段，庫內**五篇**用它代表 KC（兩篇幼蟲、三篇成蟲；2026-12-04 清點）。**唯一說明它出自哪個基因的是成蟲的一篇**——它取自 *Adcy1*（即 [[e-rutabaga]]）的調控區，而五篇都沒有量它標了幾顆 KC，**各篇對它涵蓋哪幾類 KC 的說法也不一致**（一篇寫 γ ＋ 一部分 α/β、一篇只寫 γ）
- [[e-shibire-ts]]：升溫時暫時阻斷神經元輸出的工具，用來問「哪段時間需要哪群神經元」
- [[e-ricin-cs]]：冷敏型蓖麻毒素 A 鏈，升溫時切斷核糖體的 28S rRNA，**在選定的細胞裡關掉蛋白質合成**（2026-12-04 更正：本行原寫「永久殺掉表現它的神經元」，與該頁及兩篇原文牴觸——兩篇都把它當成轉譯抑制劑，降溫即恢復）。與 shibire^ts^ 相反，它問的是「那群細胞要不要新合成蛋白質」而不是「那段時間需不需要它的輸出」，而庫內兩篇都沒有驗證過它實際把轉譯壓低了多少
- [[e-mb310c]]、[[e-c316-gal4]]：兩條分別用來只操作 MBON-α1 與 DPM 的品系。c316 本身還會標到蕈狀體本體與眼睛，所以實際使用常要再加兩個 GAL80 把那些細胞扣掉
- [[e-t-maze]]、[[e-olfactory-arena]]：兩種量果蠅氣味偏好的行為裝置；T 迷宮的古典制約版本來自 Tully 1985
- [[e-arabinose]]：甜而沒有熱量的糖（2026-12-09 開頁）。它是本庫唯一一把把「糖的甜」與「糖的熱量」拆開的工具，庫內三篇用它，**而三篇問的問題不同**——兩篇拿它當訓練用的糖，一篇拿它當再暴露用的刺激，兩種角色不能互相引用
- [[e-gr64f-gal4]]：標到偵測甜味的味覺受體神經元的驅動品系（2026-12-09 開頁）。庫內三篇用它，**兩篇用來以光代替糖、一篇用來把糖的入口關掉**；而三篇裡沒有一篇清點過它標到幾顆細胞
- [[e-gr43a-neuron]]：腦**內**的果糖感測神經元（2026-12-09 開頁）。糖的熱量要被記住，訊號得從這裡進來——庫內兩篇相隔十一年、用同一個 `Cha-GAL80` 組合把它和嘴上的味覺神經元分開，都得到「只傷長期記憶、不傷短期記憶」；**但兩篇走的下游完全不同（多巴胺 vs 激素），而兩篇都沒有測過它與 PAM 之間有沒有連結**
- [[e-color-conditioning-arena]]：四象限顏色制約場地，地板同時是螢幕與透明的電擊格柵，讓顏色制約能用與氣味制約相同的懲罰
- [[c-ex-vivo-explant]]、[[c-whole-cell-patch-clamp]]：取出整顆腦做實驗、以電極記錄單顆神經元的兩種方法
- [[e-intact]]：把某一型細胞的細胞核貼上標籤再從整顆頭裡撈出來，用來只讀蕈狀體的轉錄體（2026-12-04 開頁，兩篇使用）。**它的代價是只剩細胞核、而且是整群細胞的平均**
- [[c-activity-regulated-gene]]：神經活動一打開就馬上轉錄的基因（*Hr38*、*sr*、*kayak* 等；2026-12-04 開頁）。庫內三篇用到它，**而三篇的用法分成「當成機制」與「當成標記」兩種，不可混引**
- [[c-acquisition-vs-retrieval]]：只在訓練時或只在測驗時阻斷，用來分辨「記憶寫不進去」與「記憶讀不出來」
- [[c-memory-engram]]：「帶著這段記憶的那一小群細胞」。庫內兩篇都用了這個詞，**但用不同的報導基因、不同的學習典範定義出兩群未經比對的細胞**；必要性與充分性也各由一篇提供，沒有一篇兩者都做
- [[c-arm-asm]]：以一次冷休克把記憶切成「被打掉的」與「剩下的」兩半，是庫內四篇用到的一種**可操作的**分類（這裡的「操作」指量測程序，與 [[c-operant-conditioning]] 的操作型制約無關）。**ARM 不是長期記憶**——它一次訓練就能形成、可持續超過 24 小時，卻不需要新的蛋白質合成。四篇施用冷休克的時機各不相同（訓練後 30 分、1 小時、2 小時，另一篇綁在**測驗前** 1 小時），而沒有人檢驗過時機是否重要
- [[e-pam-cluster]]：果蠅腦裡最大的一群多巴胺神經元，末梢幾乎只投射到蕈狀體水平葉。**庫內六篇用到它，而「它有幾顆」有五個數字（12.85、約 100、約 90、約 130、151），差異來自定義而非矛盾**——`TH-GAL4` 只標到約八分之一，各驅動品系涵蓋度不同，電顯重建數的是解剖上的全部
- [[e-nachr]]：菸鹼型乙醯膽鹼受體。乙醯膽鹼是果蠅腦的主要快速傳遞物質，而**十個次單元裡哪一個帶在哪種細胞上，決定了誰收得到 KC 的訊號**。庫內兩篇實際用它做操作，而兩篇在**同一條突觸的下游兩種細胞**上：Pribbenow 2022 做 MBON 的 α5／α2，Yamagata 2026 做 PAM DAN 的 Dα1
- [[c-neurotransmitter-prediction]]：由電顯影像預測突觸用哪一種傳遞物質；連結體研究的「興奮或抑制」多半來自它，而它是預測不是量測
- [[c-connectome-model]]：接線由連結體決定的計算模型。庫內五篇在「接線／強度／正負號」三個層次上的做法完全不同，判讀時要先分開看（2026-12-02 新開）
- [[e-ellipsoid-body]]：中央複合體裡的環狀構造，本庫唯一一個「不經過蕈狀體的學習」的必要腦區
- [[e-ring-neuron]]：把外界線索送進橢球體的環狀神經元；庫內兩篇用到，一篇靜音、一篇只在模型裡，沒有活動量測
- [[e-trackball-assay]]：頭固定、腳踩氣浮球的行為裝置，讓同一隻果蠅一邊被量腦一邊表現行為；可接閉迴路的氣味、視覺或風
- [[e-hemibrain]]、[[e-neuprint]]：半邊中央腦的電顯連結體資料集，與查詢它的網頁介面與資料庫。兩頁分工：資料集涵蓋什麼、缺什麼看前者，怎麼問、問法強加了什麼限制看後者
- [[e-fafb]]、[[e-catmaid]]：另一份成年果蠅全腦的電顯**影像體積**（不是連結體）與追蹤它的平台；庫內多篇在 hemibrain 查不到的東西靠它補
- [[e-flywire]]：以 FAFB 影像為底的全腦連結體，以及同名的校對與發布平台。庫內三篇用到它，但分別是「主資料集」「只是查詢工具」「只是別份連結體的發布平台」——三者的可信度不同
- [[e-nblast]]：比對兩顆神經元形態像不像的演算法，連結體研究拿它分亞型與跨資料集配對；它量的是形狀，不是功能
- [[e-larval-l1-connectome]]：一齡幼蟲全腦的電顯連結體。庫內幼蟲各篇的接線、細胞型命名與傳遞物質標定全部來自它，而**那份標定是推定的，不是量出來的**
- [[c-larval-chemotaxis]]：幼蟲怎麼在氣味梯度裡找方向。兩種策略（邊爬邊比前後的 klinotaxis、同時比左右兩邊的 tropotaxis）對應兩種迴路要求，本庫的幼蟲行為資料都用這組詞解讀
- [[e-accessory-calyx]]、[[e-visual-projection-neuron]]、[[e-lvin]]：三個副萼，以及把視覺訊息送進去的兩類神經元（直接送來的投射神經元，與轉一手的局部中間神經元）
- [[e-radish]]：果蠅身上用來定義「抗麻醉記憶」的那個基因，庫內三篇實際使用（2026-12-10 開頁）。**庫內沒有收錄它的原始論文**，所以本頁關於「序列不含已知功能域」「蛋白質定位在神經氈」都是二手引述；也沒有任何一篇做過組織專一的救援
- [[e-creb]]：把「細胞被刺激了」翻成「開始轉錄新基因」的開關，長期記憶的經典分子環節（2026-12-10 開頁）。庫內三篇實際使用，**而三篇用的是三種完全不同的工具**（顯性負型蛋白質／RNAi／報導品系），所以庫內對它的結論沒有被真正重複驗證過；本頁並釐清 `dCreb2`、`CrebB`、`CrebA` 三種寫法指的不是同一件事
- [[e-superior-protocerebrum]]：SMP／SIP／SLP／CRE 四塊神經氈（2026-12-10 開頁）。庫內十篇在這四塊裡各自量到一塊拼圖——MBON 的末梢、DAN 的樹突、SMP108 與 SMP353 這些中繼站、MBON11 最大的輸出目標——**而「把四塊當成一個分析單位」只有兩篇在做，而那兩篇出自同一個實驗室**（兩篇 Wang 2026，通訊作者都是西湖大學的 Yi Sun）
- [[e-oa-vpm3]]：一對章魚胺神經元（2026-12-10 開頁）。庫內四篇用到它，而**四篇量的是四件不同的事**：糖獎賞（陰性）、睡眠與雄性求偶（陽性，整篇主角）、攻擊（陽性）、價值整合的接線圖（只有解剖）——沒有任何一篇在同一批果蠅身上量過其中兩種
- [[e-lateral-horn]]：嗅覺訊號與蕈狀體**並列**的另一個目的地，庫內十餘篇提到它。**但「它負責先天氣味反應」在本庫是轉引來的前提，沒有一篇來源自己量過側角的氣味反應**（2026-12-03 新開）

---

## 全部來源（依發表年）

每行最後的日期是本庫收錄日，不是發表日。同一年有多篇時依刊出或接受日期排（Vogt 2014 在 2014-08 刊出，兩篇 Aso 2014 都在 2014-12；Ganguly 2024 於 2024-06 接受，Huang 2024 於 2024-07 線上先行）。

- [[s-tully-1985-classical-conditioning]] — Tully & Quinn, *J Comp Physiol A*：建立 T 迷宮的氣味—電擊古典制約測驗，量了時序、消退、非聯結對照與學習突變株的記憶曲線；全文不涉及蕈狀體 · 2026-10-26
- [[s-krashes-2008-appetitive-ltm-single-session]] — Krashes & Waddell, *J Neurosci*：把增強物從電擊換成糖，單次兩分鐘訓練就形成蛋白質合成與 CREB 依賴的長期記憶，推翻「長期記憶一定要間隔訓練」；鞏固在訓練後兩小時內完成，寫入要 DPM 與 α′β′、讀出要 αβ；而這筆記憶**同時需要 *radish***，撞上了當時 ARM 與 LTM 互不相干的架構 · 2026-12-10
- [[s-ofstad-2011-visual-place-learning]] — Ofstad, Zuker & Reiser, *Nature*：自製熱—視覺競技場，證明果蠅能用遠處視覺地標記住一個地點；靜音橢球體 R1 環讓位置學習歸零而氣味學習完好，靜音蕈狀體則相反 · 2026-11-21
- [[s-honegger-2011-sparse-coding-population]] — Honegger, Campbell & Turner, *J Neurosci*：雙光子一次錄一個切面上百餘顆 Kenyon 細胞，第一次在族群層級量蕈狀體的稀疏編碼；一種單體氣味平均讓約 5% 的 KC 可靠反應（跨氣味從 0.5% 到 9.2%），有反應的細胞在細胞體層隨機分布，稀疏程度在濃度、人工混合與天然氣味下都維持住 · 2026-12-09
- [[s-mao-2009-dopaminergic-neuron-types]] — Mao & Davis, *Front Neural Circuits*：單細胞選殖把支配蕈狀體的多巴胺神經元拆成八型，PPL1 五型各占垂直葉一段（舊名 MB-V1、MB-MV1、MB-MP1 的出處）；鈣成像看到各段對電擊與氣味的偏好不同 · 2026-11-13
- [[s-tomchik-2009-camp-dynamics]] — Tomchik & Davis, *Neuron*：在離體腦中直接看到 KC 軸突裡的 cAMP 協同依賴 *rutabaga* 與先後順序 · 2026-10-25
- [[s-gervasi-2010-pka-dynamics]] — Gervasi, Tchénio & Preat, *Neuron*：活果蠅 KC 內的 PKA 成像；多巴胺只在 α 葉打開 PKA，*dunce* 突變中打開全部；配對協同在 *rutabaga* 突變中消失，但只測了配對組 · 2026-11-12
- [[s-burke-2012-octopamine-dopamine-reward]] — Burke et al., *Nature*：獎賞訊號分層，章魚胺只傳遞糖的甜味那一份，經 PAM 多巴胺神經元上的受體接到多巴胺 · 2026-11-13
- [[s-vogt-2014-shared-visual-olfactory-circuits]] — Vogt et al., *eLife*：透明電擊格柵讓顏色制約與氣味制約用同一種懲罰；顏色記憶需要同一批 PAM／PPL1 多巴胺神經元、KC 的 DopR 與 γ 葉，α′/β′ 只管氣味 · 2026-11-21
- [[s-aso-2014-mb-architecture]] — Aso et al. 2014a, *eLife*：蕈狀體區室、DAN 與 MBON 型別與 split-GAL4 品系的解剖總圖譜，含新舊名對照表 · 2026-11-13
- [[s-aso-2014-mbon-valence]] — Aso et al. 2014b, *eLife*：逐型活化 MBON，推動靠近或走開依傳遞物質分邊；各種學習作業需要哪些 MBON · 2026-11-13
- [[s-lin-2014-apl-sparse-decorrelation]] — Lin et al., *Nat Neurosci*：第一篇把稀疏編碼與行為連起來的實驗——以隨機交集取得 APL 專一性，三路操弄確立 KC↔APL 的負回饋迴路；關掉 APL 使 Kenyon 細胞的代碼變寬、不同氣味的樣式變像，而果蠅**只**學不會分辨兩種相似氣味。**庫內「APL 把氣味編碼壓稀疏」這句話的原始出處**，收錄前已被七頁二手轉述 · 2026-12-11
- [[s-yamagata-2015-distinct-reward-dans]] — Yamagata et al., *PNAS*：一口糖裡的兩種獎賞分給兩群 PAM——甜味那一份走 `R48B04` 標到的 stm-PAM 寫短期記憶，熱量那一份經腦內 Gr43a 果糖感測器走 `R15A04` 標到的 ltm-PAM 寫長期記憶，兩群只在 γ5 重疊；20 條 split-GAL4 的相關分析指向 PAM-α1。**庫內「stm-PAM／ltm-PAM」這組切法與 PAM-α1 傳遞長期記憶獎賞的原始出處**，收錄前已被三頁十餘處二手轉述 · 2026-12-09
- [[s-hige-2015-heterosynaptic-plasticity]] — Hige et al., *Neuron*：活體記錄到多巴胺讓 KC→MBON 突觸長期抑制，區室專一、依賴順序 · 2026-10-25
- [[s-cohn-2015-coordinated-neuromodulation]] — Cohn, Morantte & Ruta, *Cell*：多巴胺神經元整群協調活動；同一條 KC 軸突在各格的末梢鈣不同；沒有氣味時活化多巴胺神經元讓突觸變強 · 2026-10-25
- [[s-ichinose-2015-reward-recurrent-circuit]] — Ichinose et al., *eLife*：MBON-α1 與 PAM-α1 形成迴圈，訓練後第一小時需要它，獎賞的長期記憶才會形成 · 2026-10-25
- [[s-barnstedt-2016-kc-cholinergic]] — Barnstedt et al., *Neuron*（CC BY-NC-ND）：**庫內多頁把「KC→MBON 突觸是膽鹼性的」當前提在用，而這一篇就是那個前提的出處**，收錄前已被七頁共 35 處提到。Kenyon 細胞表現 ChAT 與 VAChT，壓低它們會損及氣味記憶；對 MBON 樹突噴六種候選傳遞物質，只有乙醯膽鹼有反應，而且走菸鹼型受體（菸鹼可模擬、蕈毒鹼不行、三種拮抗劑可阻斷）；直接點亮 KC 引起的 MBON 反應被 250 µM mecamylamine 廢除，也被 KC 的 VAChT 敲低削弱過半；在 MBON 裡降低 Dα1、Dα4、Dα5、Dα6 四個次單元，氣味反應變弱、天真氣味躲避翻成趨近。**它也回答了 [[syn-contradictions]] 1.24 的待查項：本篇沒有做過任何只操弄 M6 的行為實驗** · 2026-12-06
- [[s-aso-2016-dan-cell-type-rules]] — Aso & Rubin, *eLife*：各型多巴胺神經元寫入與更新記憶的規則不同；同一型依時序寫入相反的記憶 · 2026-10-25
- [[s-perisse-2016-feedforward-inhibition-toggle]] — Perisse et al., *Neuron*（CC BY）：**本庫「前饋抑制」這個詞的一手來源，被庫內八個頁面引用了一個多月才收錄。** γ1pedc 格那顆放 GABA 的輸出神經元（MVP2／MBON-γ1pedc>α/β）一邊收 Kenyon 細胞的輸入、一邊壓住水平葉那群推動「走開」的輸出神經元：嫌惡學習把它對受訓氣味的反應壓低，壓在下游的手跟著鬆開——**所以同一條規則（多巴胺讓突觸變弱）作用在相鄰兩格，一格表現為壓低、另一格表現為表觀增強**（作者稱為符號反轉）。飢餓則整體抬高它的反應，活化它能讓吃飽的果蠅表現出糖記憶。**但「MVP2 抑制 M4/6」的一手證據只涵蓋 M4β′ 一型、一段軸突**，而補充圖 S2／S4 有三個達顯著的 P 值被標題與正文寫成「不影響」 · 2026-12-04
- [[s-dylla-2017-trace-conditioning-dan-plasticity]] — Dylla et al., *Front Neural Circuits*：痕跡制約中 KC 與 DAN 的鈣反應改變，配對差異多來自不配對組下降 · 2026-11-13
- [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] — Cervantes-Sandoval et al., *eLife*：KC 與 DAN 的軸突互相形成突觸；KC 用乙醯膽鹼就地撐住 DAN 的活動，學習需要這條正回饋 · 2026-12-07
- [[s-takemura-2017-alpha-lobe-connectome]] — Takemura et al., *eLife*：一隻雄蠅 α 葉三格的電顯連結體（983 顆神經元、逐突觸）；每顆 KC 在每格都接到 MBON、連法近似卜瓦松；多巴胺神經元的末梢只貼近 6% 的 KC→MBON 突觸（推論體積傳遞）；新發現 KC→DAN 與 DAN→MBON 突觸，後者在 α1 為慢速興奮 · 2026-11-30
- [[s-felsenberg-2017-re-evaluation]] — Felsenberg et al., *Nature*：再聞受訓氣味不給糖會消退、再聞對照氣味會再鞏固，兩者走不同的迴路 · 2026-10-25
- [[s-felsenberg-2018-memory-extinction]] — Felsenberg et al., *Cell*：懲罰記憶的消退由獎賞型多巴胺神經元寫下一筆相反的記憶，新舊兩筆在一顆叫 M6 的輸出神經元（讀取 γ5 格）上整合 · 2026-10-25
- [[s-handler-2019-dopamine-receptor-timing]] — Handler et al., *Cell*：DopR1 與 DopR2 兩條路徑讓同一突觸依先後變弱或變強 · 2026-10-25
- [[s-aso-2019-nitric-oxide-cotransmitter]] — Aso et al., *eLife*：部分 DAN 以一氧化氮為共同傳遞物，經 cGMP 路徑讓各區室的記憶動態不同 · 2026-11-13
- [[s-li-2020-mb-connectome]] — Li et al., *eLife*：把整塊蕈狀體的突觸層級接線圖攤開，重畫了三份清單——MBON 從 22 型變 34 型（14 型非典型，12 型首次描述）、Kenyon 細胞細分成 14 個亞型、15 個區室底下再拆出 40 個多巴胺神經元亞型；並第一次量化 MBON 回頭接 DAN 的規模與視覺怎麼進蕈狀體 · 2026-11-24
- [[s-eschbach-2020-recurrent-mb-feedback]] — Eschbach, Fushiki, Winding et al., *Nature Neuroscience*（非 CC 作者稿）：**一齡幼蟲全體調節神經元上游第一份突觸級回饋連結體**（102 對強連結中 61 對為一階／二階 MBON 回饋神經元，多數 DAN 逾半數樹突輸入來自回饋），結合離體全細胞電生理驗證 DAN-i1 同區室抑制與跨區室去抑制、單型回饋神經元光遺傳學習，以及連結體約束循環網路消融模型；同時補齊四條幼蟲 split-GAL4 品系原始出處 · 2026-12-15
- [[s-eschbach-2021-learned-innate-valence-integration]] — Eschbach et al., *eLife*（幼蟲）：電顯追蹤 MBON 與側角輸出的下游，找到兩邊匯聚的神經元 · 2026-11-13
- [[s-gkanias-2022-incentive-circuit]] — Gkanias et al., *eLife*：一篇模型論文。提出的突觸更新規則讓 Kenyon 細胞安靜時突觸也會改變（主流的獎賞預測誤差規則不允許），並把六型輸出神經元與六型多巴胺神經元編成一個 12 顆細胞的「動機迴路」，解釋快速學習、短期轉長期與遺忘；但 20 條連結只有 7 條有功能證據、權重是手調的，而核心機制唯一一次對上鈣成像時方向相反 · 2026-12-02
- [[s-pribbenow-2022-postsynaptic-plasticity]] — Pribbenow et al., *eLife*：MBON 上乙醯膽鹼受體次單元是獎賞與熟悉度記憶所需，給出突觸後可塑性的證據 · 2026-11-13
- [[s-aso-2023-upwind-neurons]] — Aso et al., *eLife*：迎風神經元整合 MBON-α1 與 MBON-α3 的輸入，把學到的氣味價值轉成迎風移動 · 2026-11-13
- [[s-yamada-2023-second-order-conditioning]] — Yamada et al., *eLife*：二階制約由 α1 的記憶經兩層中間神經元教別格的多巴胺神經元 · 2026-11-13
- [[s-jovanoski-2023-reward-seeking-despite-punishment]] — Jovanoski et al., *Nature*：用光同時叫醒一大群獎賞多巴胺神經元寫下的記憶，讓飢餓的果蠅一邊挨電擊、一邊放著糖不吃也要去追那個氣味；同一個活化在沒有氣味、沒有學習時也會削弱先天的電擊迴避；但全篇沒有量過懲罰型多巴胺神經元的活動 · 2026-12-01
- [[s-wang-2023-forgotten-memory-retrieval]] — Wang et al., *Nat Commun*：一次電擊訓練的記憶在行為上消失八天後，仍可由一次弱到學不會的再訓練叫回來，腦中痕跡也還在；PPL1-α3 在提取端踩煞車，關掉它分數反而更高 · 2026-12-01
- [[s-ganguly-2024-visual-inputs-to-kc]] — Ganguly & Heckman et al., *Nat Commun*：在 FlyWire 全腦連結體裡逐顆數出視覺訊息怎麼進 Kenyon 細胞；名單固定、通道很窄、連法與隨機取樣相符，但完全沒有測功能 · 2026-11-21
- [[s-huang-2024-dopamine-memory-dynamics]] — Huang et al., *Nature*：電壓成像量到 PPL1 多巴胺神經元的單次放電，喜歡的氣味與糖讓牠們低於平常；短期記憶區的輸出神經元放鬆對長期記憶區多巴胺神經元的抑制，閘控長期記憶寫入；模型的雙向規則與 Hige 2015 牴觸（矛盾 1.9） · 2026-11-13
- [[s-tumkaya-2025-synthetic-memory-inception]] — Tumkaya et al., *iScience*：氣味與增強訊號都換成光，整場訓練沒有自然刺激，果蠅照樣形成記憶；ORN 放電的時間節奏則學不起來 · 2026-11-12
- [[s-kaldun-2025-dop1r2-memory-phases]] — Kaldun et al., *eLife*：細胞專一剔除多巴胺受體 Dop1R2，較晚的記憶在 α/β、α′/β′ 葉需要它 · 2026-11-13
- [[s-basnak-2025-head-direction-cue-learning]] — Basnak et al., *Nat Neurosci*：在虛擬實境中成像中央複合體的頭向細胞；線索越亮越熟，活動峰越窄、羅盤越準，熟悉的線索引導不熟的線索重新對應，部分果蠅在左右反轉的世界裡重新對準；可塑性只在模型裡（環狀神經元→頭向細胞），沒有記錄環狀神經元 · 2026-12-01
- [[s-jones-2025-memory-transcriptome-time-course]] — Jones et al., *Nat Commun*（CC BY）：**庫內第一篇轉錄體來源，也是第一篇用求偶條件化的來源。** 把蕈狀體的細胞核從一整顆頭裡撈出來，在長期記憶形成的八個時間點定序，找到一條**只在蕈狀體、只在訓練後段打開**的轉錄痕跡；再從痕跡裡挑 48 個基因逐一剔除，16 個關掉之後長期記憶就消失，其中 *Hr38* 與 *sr* 兩個轉錄因子三種獨立證據齊備。**但「必需」的判準是「差異不再顯著」，本庫建議一律引用成「篩選命中的候選」** · 2026-12-03
- [[s-ullah-2025-contradictory-memory]] — Ullah, Hwang, Hsu & Chiang, *Sci Adv*（CC BY-NC）：**庫內第一篇把兩筆方向相反的記錄同時塞進同一個氣味的來源。** 同一氣味先配電擊再配糖（或反過來），前 3 小時果蠅跟著最近一次訓練走但幅度只剩一半，3 小時後兩種順序都倒向趨近；只把兩段訓練的順序對調，鞏固期需要的 Kenyon 細胞亞型就在 KCαβ 與 KCα′β′ 之間對調。**但「原本的痕跡不見了」全靠三個不顯著，而九格鈣成像一次跨組比較都沒做**（空缺 3.53）· 2026-12-04
- [[s-minnick-2026-untrained-connectome]] — Minnick et al., *arXiv* 預印本：把整份果蠅連結體原樣跑成脈衝網路並放進模擬身體；蕈狀體的學習讓趨近變成躲避，但原樣網路的 Kenyon 細胞不依賴氣味，那個學習並非聯結式 · 2026-11-12
- [[s-frances-2026-sugar-sensor-ltm]] — Francés et al., *Nature*：嫌惡學習的長期記憶要靠「吃」來授權——間隔訓練把腦內果糖感測神經元騙回飢餓狀態，訓練後進食才放出糖蛋白激素 Gpa2–Gpb5，由蕈狀體 α/β 葉的 Lgr1 接住；同一條路也讓吃飽的果蠅變得愛吃糖 · 2026-11-30
- [[s-yan-2026-pam-dpm-sleep-ltm]] — Yan et al., *eLife*：訓練後那幾小時裡，α1 格的獎賞多巴胺神經元直接抑制一對遍布蕈狀體的 DPM 神經元；活動量太高或太低都讓隔天的記憶壞掉，作者主張途徑是睡眠被切碎，並以促眠藥救回記憶。本庫第一篇以睡眠為核心變數的來源，但它的記憶與睡眠量在不同果蠅上（連性別都不同），而且自己的資料裡有五組操作讓兩者脫鉤 · 2026-11-30
- [[s-matsuno-2026-age-related-memory-generalization]] — Matsuno et al., *PLoS Biology*：**庫內第一篇以老化為主變項的來源**。老果蠅的長期記憶缺陷主要不是記不住，而是記憶失去專一——痕跡細胞照常形成、卻被對照氣味與全新的氣味一起叫醒；原因是鞏固期 PPL1 多巴胺神經元活動升高（膠細胞的麩胺酸轉運蛋白 EAAT1 下降 → 麩胺酸增加 → PPL1 上的 NMDA 受體），最後一棒是痕跡細胞上的 Dop2R · 2026-12-02
- [[s-hiramatsu-2026-vesicle-pool-retrograde-amnesia]] — Hiramatsu, Kabetani, Kondo & Tanimoto, *PNAS*（CC BY）：**庫內第一篇把記憶的兩個成分對應到兩群實體囊泡的來源。** 撞一下頭、吹一口二氧化碳、或給一次冷休克，打掉的都是同一份記憶，而且都讓突觸前的 Synapsin 叢聚散掉；拆掉管囊泡回收的 *synaptojanin* 傷的是易變的那一半，拆掉管活性區囊泡的 *rab3* 傷的是穩定的那一半。把 Rab3 開大，記憶整個倒向穩定那一側。**但三個「選擇性」主張在統計形式上都是接受虛無假設，而且囊泡影像量在投射神經元、行為操作在 Kenyon 細胞** · 2026-12-03
- [[s-yamagata-2026-nachr-dan-odor-choice]] — Yamagata, Takahashi, Ichikawa 等十人, *PLoS Genetics*（CC BY）：**庫內第一篇問「獎賞多巴胺神經元身上接收膽鹼訊號的是哪一個受體次單元」的來源。** 在 PAM 裡逐一敲低十個菸鹼型受體次單元中的九個，收斂到 **Dα1**，再以 CRISPR 剔除複製。缺了 Dα1，**氣味**誘發的末梢活性變弱而糖誘發的大致保留；行為上只有在果蠅必須**在兩個氣味之間選**時才變差。**本篇把「記得住」與「在競爭中選得好」分開了，而庫內幾乎每一條以 T 迷宮二選一為依據的結論都沒有做過這個區分** · 2026-12-03
- [[s-poppinga-2026-no-memory-through-metamorphosis]] — Poppinga, Mika, Schwartz, Schuldiner, Meltzer & Fiala, *Biology Open*（CC BY）：**庫內第一篇處理「記憶能不能撐過變態」的來源，也是第一篇以推翻前人結論為目的的來源。** 幼蟲學得會、也有 5 小時記憶，但成蟲測不到；即使以顯性負型 EcR/Tai 擋掉 γ-KC 的軸突修剪、讓幼蟲型的 γ 葉保留到成蟲，仍然測不到。**它要推翻的 Tully 等 1994 不在庫內，所以依規則不開跨來源矛盾。**
- [[s-hige-2015-individualized-mbon-tuning]] — Hige et al., *Nature*：**庫內唯一一筆蕈狀體輸出神經元的族群生理學普查**（17 型／型別組合，涵蓋 22 型中的 19 型）。兩個結論：**嗅覺編碼的「去相關」到 KC 為止**——MBON 反應寬、彼此高度相關，而相關的分群與輸入 KC 型別、神經傳導物質、投射區都無關；取而代之的是氣味之間出現**負相關**，價性相反的兩群離得最遠。以及**同一顆可唯一指認的 MBON 在不同果蠅身上反應不同，而同一隻左右兩側幾乎相同**——這個對照排除了「上游隨機接線」，而個體差異需要 `rutabaga`，在突變體中消失的方向是「果蠅彼此變得更像」。KC 的整體輸出沒有個體差異，而 α/β KC 對 α2sc 的功能連結機率不到三成
- [[s-owald-2015-mbon-activity-behavior]] — Owald et al., *Neuron*（CC BY）：**庫內被引用最多、最晚才收錄的一篇。** 三型水平葉末端的麩胺酸能 MBON（M4β、M4β′、M6）：阻斷它們損害獎賞與嫌惡記憶的**表現**，訓練雙向改變 CS+ 相對 CS− 的驅動（獎賞 −13 至 −15%、嫌惡 ＋13 至 ＋15%），**直接阻斷就把天真果蠅的氣味躲避翻成趨近**，活化則造成躲避。庫內多頁當成前提的「天真時多條輸出通道淨值為零」出自本篇的討論，**是推論不是測量**
- [[s-caron-2013-random-convergence]] — Caron, Ruta, Abbott & Axel, *Nature*：**庫內最早的一篇，也是「KC 的嗅覺輸入看不出結構」這句話的源頭。** 逐顆光標記 KC、再一爪一爪把染料電穿進去逆向追蹤上游投射神經元；一隻果蠅只能做一顆 KC，所以 200 顆 KC ＝ 200 隻果蠅。四種檢定加七種分組加一次奇異值分解全部與洗牌模型相符。但每顆 KC 平均 7 隻爪、只追到 3.4 條（覆蓋率 47.5%），全篇只有一個 p 值、沒有檢定力分析——而那個唯一的 p 值（α/β 與 γ 的輸入分布不同，p < 0.001）正是七年後 [[s-li-2020-mb-connectome]] 認定的「不是隨機」的來源，當年被當成干擾項處理掉
- [[s-gruntman-2013-kc-claw-integration]] — Gruntman & Turner, *Nature Neuroscience*（非 CC 作者稿）：**庫內 9 頁長期二手引述的稀疏編碼單細胞電生理經典。** 以單顆 KC 樹突爪活體雙光子鈣成像（n = 34）與 `Mz19` 光遺傳全細胞記錄（n = 80／39 連結，另定向篩選 n = 191／13 放電）確立單顆 KC 匯聚氣味偏好各異的輸入、以被動線性至次線性方式相加（無超線性放大）、並需過半數樹突爪（4–6 爪）共活化才穩定放電（容許 2/191 單爪例外）；同時測得同細胞爪相關與 `Mz19` 多爪連結高於隨機預期，直接對位 [[s-caron-2013-random-convergence]] 與 [[s-chan-2026-biased-connectivity-categorization]]。單篇自身不一致 5 項（含作者稿圖 3 分格錯位與紅點不符、圖 4b 5CC 低於 2/3CC） · 2026-12-15
- [[s-bennett-2021-rpe-model]] — Bennett et al., *Nat Commun*：庫內第一篇主張果蠅的多巴胺神經元計算「增強預測誤差」的來源。從「讓誤差最小」推導出可塑性規則，發現它與「每格多巴胺神經元與輸出神經元價性相反」衝突；遷就該限制的版本完全學不起來，加一個常數項可以學但預測值有上限，要拿掉上限則必須提出一條沒人看過的連結。另證明昆蟲缺乏阻斷效應不足以反駁誤差學習。沒有自己的實驗資料；五項預測沒有一項被專門檢驗過（其中兩項有先前研究留下的間接資料） · 2026-12-02
- [[s-jiang-2021-heterogeneous-dopamine-model]] — Jiang & Litwin-Kumar, *PLoS Comput Biol*：庫內第五篇以模型為主要論證的來源（前四篇是 Huang 2024、Minnick 2026、Gkanias 2022、Bennett 2021），也是其中唯一**不預先規定多巴胺神經元報告什麼**的。它只規定網路要會做一階制約、消退、二階制約（以及新奇度、內在狀態、氣味導航），把 Handler 2019 量到的雙相可塑性規則當成唯一能動的部分，用梯度下降調出輸出迴路、凍結，再丟新作業進去。結果：每顆模型多巴胺神經元的調諧都不同，而增強預測誤差浮現為族群活動的一個主成分；一階制約不需要 MBON→DAN 回饋，消退與二階制約需要。**本庫對它最核心的那句「主要模式」有保留**——論文沒報告任何變異解釋量，而且只要多要求網路報告「這氣味聞過沒有」，第一主成分就換成新奇度 · 2026-12-02
- [[s-zimmerman-2026-larval-mb-laterality]] — Zimmerman, de Bivort & Samuel, *Sci Adv*（CC BY）：**庫內第一篇把「左右」當成主變項的來源。** 幼蟲左右各一個鼻子，一側的氣味訊號在蕈狀體裡走到哪一層就不再分左右？KC 幾乎只對同側有反應，送進獎懲訊號的 MBIN 族群已經左右對稱，MBON 則各型不同——有的保留側別、有的抹除。只點亮左右一對 MBON 當中的一顆，幼蟲的轉彎就有左右偏向 · 2026-12-03
- [[s-franke-2026-octopamine-tunes-dan]] — Franke et al., *PNAS*：**庫內第二篇整篇做在幼蟲身上的來源。** 幼蟲傳遞獎賞的多巴胺神經元只有四顆，所以能逐顆量反應：章魚胺興奮這四顆、壓低兩顆傳懲罰的；在其中三顆（`R58e02` 涵蓋的 DAN-h1、i1、j1）把受體 **Octβ3R** 敲低，糖記憶就沒了，補回去又恢復（與成蟲指認的 OAMB 衝突，見矛盾 1.25）。**活化整群章魚胺神經元測不到記憶**，把同一批資料按「光配在第一個還是第二個氣味」拆開才看到方向：**配在第一個是趨近、配在第二個是躲避**。全部生理資料來自離體腦浴灌，KC 要 100 mM 才反應（但論文自己的結論是「有反應、只是要高濃度」）。（2026-12-03 收錄）
- [[s-roussel-2026-nadph-flim-metabolism]] — Roussel, Zhou, Stringari, Preat, Plaçais & Genovesio, *eLife*（CC BY）：**庫內第一篇把「腦在燒什麼燃料」當成主要讀數的來源。** 用的是無標記的方法：細胞裡本來就有的 NAD(P)H 會發螢光，量它「熄得多快」就能算出自由態所佔的比例（f_free），而這個比例高代表偏糖解、低代表偏粒線體。結果層層縮小：神經氈與皮質分得開（靠另一個參數 τ_bound）、萼比細胞本體偏糖解（0.746 對 0.682）、三型 KC 的基礎代謝不同（α/β 0.730 > α′/β′ 0.715 > γ 0.701）。**單次電擊訓練之後只有 α/β 下降（0.735 → 0.718），而 p ＝ 4.99×10⁻²**——期刊的公開評估直接寫「幅度小、只是勉強顯著」。**本篇的主張是「這支量尺架起來了」，不是「記憶形成伴隨代謝轉向」** · 2026-12-04
- [[s-toshima-2026-individual-dan-multifunction]] — Toshima, Behrad, Behnke 等十二人, *eLife*（CC BY）：**庫內第一篇把「一顆神經元同時做幾件事」當成主要問題的來源。** 幼蟲腦裡傳懲罰的 DL1 多巴胺神經元每半腦只有幾顆，所以能逐顆用藍光活化：三顆各自只建立得出「這個氣味代表安全」那一半記憶，要兩顆一起才建立得出懲罰那一半；而「測驗時要不要再活化同一顆細胞」決定記憶提取得到或提取不到，三顆答案不同。同一篇以十七個指標逐隻追蹤爬行，證明這些細胞也即時改變彎曲與前進速度，**而那個改變不是氣味偏好改變的成因**（逐隻相關約為零；相同的運動狀態配上相反的偏好）。本頁稽核出的一條是：**逐顆**的那三顆細胞，記憶與爬行兩類結果來自相差約八倍的光強度，所以「單一顆細胞兼任兩職」沒有在任何單一條件下被同時驗證過（整群的那兩欄不受此限——論文用弱光重做過整群的爬行實驗，並以一整節處理這個張力） · 2026-12-04
- [[s-reyes-2026-vpm3-sleep-arousal]] — Reyes, Lee 等九人, *iScience*（CC BY）：**庫內第一篇以睡眠與激發狀態本身為題的來源**（它不做任何學習實驗；「不做學習實驗」則非首例，[[s-aso-2014-mb-architecture]] 是純解剖、[[s-caron-2013-random-convergence]] 自陳沒做過學習實驗）。一對製造章魚胺的神經元（VPM3）被打開，果蠅夜裡的睡眠從約 580 分鐘掉到約 150 分鐘；把它壓住，白天多睡約 50 分鐘，而且**用震動平台測出牠真的比較叫不醒**，不是只是比較不想動。同一對細胞也推動雄蠅求偶，但**沒有對象時完全不改變爬行**，所以給的是「對眼前這件事提起勁」而不是「動起來」。下游經由 γ 型 Kenyon 細胞、多巴胺神經元與 MBON5——而 MBON10、MBON11 在連結體上同樣是下游、功能上卻用不到。上游是扇形體第 6 層的抑制（本篇唯一的直接生理紀錄）。**本頁稽核出 29 項單篇自身不一致（含正文與圖、圖說與圖面、方法節內部），其中四項直接推翻結論句**（睡眠剝奪後訊號是升或降、哪三個受體、P(wake) 的名單、多巴胺神經元是不是四種受體全部有效），另有一項讓結論句的名單少掉一個受體（MBON5 那一句列三個，圖上 Octβ3R 沒有標記） · 2026-12-04
- [[s-kurata-2026-clock-neuron-octopamine-ltm]] — Kurata, Yoshii & Sakai, *PLoS Genetics*（CC BY）：**庫內第一篇把腦中的生理時鐘接進記憶的來源。** 時鐘神經元早就知道是求偶長期記憶所必需的，但沒有人說得出它們放什麼。本篇把兩個章魚胺合成酵素（*Tdc2*、*Tbh*）逐群敲低：LNd 與分泌 Pdf 的那群各自需要自己做章魚胺，而**階段分工不同**——LNd 在鞏固與維持期都必需、Pdf 神經元只在鞏固期必需（`tub-GAL80ts` 的三個 24 小時窗 ＋ `shibire^ts1^`）；帶 ITP 的那顆 LNd 不必需。另一半結果把兩件事切開：**節律要的是酪胺（*Tdc2* 敲低才壞），記憶要的是章魚胺（*Tbh* 敲低也壞）**，所以記憶缺陷不是「時鐘走壞了」的副作用。全篇沒有量到任何一顆細胞的章魚胺、沒有指認受體、只測第 5 天一個時間點（所以沒有保留曲線）；MI 是組層級的單一數字因此沒有誤差棒 · 2026-12-04
- [[s-jones-2026-bap60-swi-snf-ltm]] — Jones, Raun 等七人, *GENETICS*（CC BY-NC-ND，**禁止改作**）：**庫內第一篇去操作染色質重塑機器的來源。** 訓練要在蕈狀體裡打開一批基因，而打開它們需要 SWI/SNF 這台重塑機器——把它的次單元 Bap60 在成蟲蕈狀體裡敲掉，求偶長期記憶整個消失，468 個基因的訓練後表現跟著消失，包括前作定出的兩個即時早期基因 *Hr38* 與 *sr*。作者再從名單裡挑出轉錄因子 *prospero*，單獨敲掉它就重現了幾乎相同的表型。**本庫的稽核有三項**：所謂「短期記憶被增強」很可能是記憶指數的天花板效應；Brm 與 Bap60 調控基因那個「30%」沒有做任何檢定，用論文自己的數字估基線反而更高；「Sr 比 Hr38 重要」的印象與「Sr 的外部資料測得深四倍」分不開 · 2026-12-04
- [[s-manna-2026-learning-individuality]] — Manna, Brea, Vasconcelos Braga, Modirshanechi, Tomić & Jakšić, *eLife*（CC BY）：**庫內第一篇把「個體差異」當成應變數來量的來源，也是第一篇整篇做操作型制約的來源。** 64 座並行的 Y 迷宮、88 個 DGRP 品系、五千多隻基因完全相同且**同時受測**的果蠅、近五十萬次決定：能學的那一半，行為分布的**形狀**持續地變得更分歧，而分歧可以追溯到「實驗開始那一瞬間果蠅站在哪一臂」這種純粹隨機的初始條件；形狀的改變在不會學習的模擬果蠅身上重現不出來。作者為此造了一個新的量「殘餘個體性」（把分布依自己的值域縮放後取熵），**本庫沒有第二篇用過它**。全篇沒有任何神經層次的量測，遺傳工具只有 *dnc*¹ 與 *norpA*^EE5^ 兩個對照——而 *dunce* 在這個視覺的操作型作業上也失效，是本庫第一筆跨出嗅覺古典制約的 *dunce* 證據。**本頁稽核出 8 項單篇自身不一致**，最重的兩項是圖 2G 的圖說寫「顯著相關」而面板印著 r ＝ 0.014、p ＝ 0.895，以及圖 1F 的圖說把平均值與中位數對調（紅十字才是平均）；另算出三項論文沒並列的衍生量（兩起點的迴歸斜率差在制約組是對照組的 25 倍、四個模型的 ΔBIC、圖 4A 後驗面板 84/90 的逐列判讀），以及三個論文沒交代的算術落差（最重的一個：受測 5,632、分析 5,239，扣除 7.0% 而方法節寫 3.78%） · 2026-12-05

- [[s-stea-2026-choice-dynamics]] — Stea, Brown, Oramas, Hernandez, Azanchi & Kaun, *J Exp Biol*（CC BY）：**庫內唯一既不操作迴路也不操作基因、只研究表現指數本身的來源**（查核範圍：[[c-performance-index]] 用法表 34 列；邊界案例見「行為讀數與抉擇的動態」一節）。 嗅覺古典制約的方法學三十多年沒變——訓練完把果蠅倒進 T 迷宮、等兩分鐘、數兩邊各有幾隻。本篇改成開放式圓形場地、兩側同時送氣味、每秒 30 幀連續錄 135 秒再逐隻追蹤，於是同一批果蠅同時產生群體偏好曲線與每一隻的偏好值，並定義出五個抉擇過程指標（移動距離、停留時長、U 形迴轉、離氣味出口距離、近出口停止次數）。電擊訓練表現為「遠離氣味來源」，蔗糖訓練表現為「靠近並停留」。**本頁最重的一條稽核是：本篇用來反對「單一時間點」的論證，在它自己的統計裡又被套用了一次**——抉擇期佔整段測驗三分之二，而全篇沒有任何回歸、趨勢檢定或混合模型，所以摘要的「果蠅隨時間變得更果斷」沒有對應的檢定。另有**七項**論文自身不一致（摘要說 *dunce*「完全沒有抉擇行為」而圖 S13C 顯示電擊記憶仍顯著、方法節的 PI 文字定義與公式方向相反、電壓在兩節之間寫成 80 V 與 80 mV、圖 1Q 標 `***` 而正文給 P ＝ 0.007、圖 2 的圖說說散點是「總距離」而縱軸寫「平均距離」、圖 3 的圖說說長條只畫抉擇期而圖上有三個相位、圖 5D–F 的圖說把側別寫反） · 2026-12-06
- [[s-charonitakis-2026-dishabituation-circuit]] — Charonitakis, Kolliari-Turner 等七人, *eLife*（CC BY）：**庫內第一篇把「去習慣化」本身當成研究對象的來源，也是第一篇整篇不做任何配對的迴路論文。** 連續吹四分鐘 3-辛醇讓果蠅不再躲它，再用一次 45 V 電擊（跨模態）或一陣酵母氣味（同模態）把躲避叫回來；十四張圖逐個節點沉默或光活化，拼出一張「習慣化與去習慣化是兩組對立零件」的線路圖——α′β′ Kenyon 細胞製造習慣化，αβ 與 γ 製造去習慣化；PAM 與 PPL1 依去習慣化刺激的**價性**分工，APL 依**模態**分工（而且靠的是 GABA 不是章魚胺）；效果在兩分鐘內衰退，所以是覆蓋不是抹除。**全篇沒有任何神經活動量測，全部結論都從「關掉它、行為變了」反推**；顯著門檻是 p < 0.005，而全文只印了五個 P 值、五個全在圖 7 的圖說裡。本頁稽核出十項論文自身不一致，最重的一項是圖 4N：圖說寫「廢除」，而圖上那兩條柱仍帶著 p < 0.005 的星號——「廢除」與「由 32 分削到 6–7 分」是兩種強度不同的主張，而本篇最核心的結構結論就建立在那一格上 · 2026-12-07
- [[s-hsu-2026-lead-ltm]] — Hsu, Lu, Yang, Chen 等十五人（通訊作者江安世）, *PNAS*（CC BY-NC-ND，**禁止改作**）：**庫內第一篇以環境毒物為自變項的來源。** 把果蠅養在含醋酸鉛的食物裡（終生或成蟲三天），間隔訓練形成的隔天記憶壞掉，而當場的學習與集中訓練形成的記憶不壞——也就是只打掉需要新蛋白質合成的那一半。機制那一半是氧化還原：鉛把乙醯膽鹼神經元的粒線體過氧化氫由約 12% 推到約 67%，DAL 神經元裡訓練誘導的新生蛋白質由 ＋230% 掉到 −45%；四種抗氧化劑都救得回來，**而且在暴露結束之後才給、以及用只進得了粒線體的 MitoTEMPO，一樣救得回來**。本頁稽核出七項論文自身不一致，最重的一條是**本篇最核心的細胞型，感測器動態範圍只有 1.7（其他細胞群是 6.0），而這個數字只印在一張正文從未引用的補充圖上** · 2026-12-07
- [[s-chan-2026-biased-connectivity-categorization]] — Chan, Kalle Kossio & Tavosanis, *Cell Reports*（CC BY-NC 4.0）：**庫內第一篇正面挑戰「Kenyon 細胞的輸入是隨機抽來的」這句話的來源。** 做法分三段：先在兩份連結體（雌性 hemibrain、雄性 male-cns）上問九型「食物氣味投射神經元」有沒有被某幾型 KC 多接到——αβ 與 α′β′ 有（*p* < 0.001）、γ 沒有，而且 αβ 的突觸膨大在空間上也離食物氣味通道近一倍（7.1 µm 對 14.7 µm）；再分三型量 KC 細胞體對 12 種氣味的鈣反應，αβ 與 α′β′ 的族群反應可以把食物氣味分成一類，**而分離來自反應的總量而非樣式**（換成餘弦距離後三型全部不顯著）；最後用模型主張偏誤造成了分類能力，**而三種接線的分類正確率只差 1.7 個百分點（0.695 對 0.678），正文一個數字都沒給**。本頁把這三段的強度分開寫。**與 [[s-caron-2013-random-convergence]] 的摘要正面牴觸，已登記為未裁決矛盾**（[[syn-contradictions]] 1.28）。本篇也是本庫第一次真的用作者公開的原始資料與程式碼（Zenodo）回填論文沒報告的參數，並因此查出**五處論文與自己的資料／程式碼不符**，其中最重的一項是模型裡 9 型食物氣味 PN 有 4 型的輸入被設為 0 · 2026-12-08
- [[s-manoim-2026-voltage-dependent-machr-b]] — Manoim Wolkovitz, Tunc, Tauber 等九人, *Current Biology*（CC BY-NC-ND 4.0，**禁止改作**）：**庫內第一篇把「G 蛋白偶聯受體的電壓依賴性」當成學習機制的來源，也是第一篇以毒蕈鹼型乙醯膽鹼受體為主角的來源。** KC 之間的膽鹼性互相壓抑，強度由接收端的膜電位經 mAChR-B 決定；作者主張這讓學習同時避開「學不夠」與「學錯」兩種錯誤。證據最強的一段是活體 γ 葉的 cAMP（但每組只有 5 隻），最弱的一段是唯一直接測到電壓依賴性的卵母細胞實驗（*p* ＝ 0.048，而**本庫由作者公開的原始資料重算得到 0.058**）；全篇沒有量到任何突觸 · 2026-12-08
- [[s-chen-2026-sleep-sk-pattern-separation]] — Chen, Huang, Ortega, Suárez-Grimalt 等九人（通訊 Sha Liu，VIB-KU Leuven）, *Current Biology*（CC BY-NC-ND 4.0，**禁止改作**）：**庫內第一篇以「樣式分離」為主題的來源，也是第一篇把 SK 通道（小電導鈣活化鉀通道）寫進蕈狀體迴路的來源。** 一夜睡眠剝奪之後果蠅分不開**相似**的氣味（**同樣兩種成分 OCT 與 MCH，只是比例一個 4:1、一個 1:4**），不相似的照樣分得開；雙光子造影顯示 Kenyon 細胞的族群稀疏度由 0.938 降到 0.902、兩種相似氣味引發的細胞群相關由 0.48 升到 0.77；全細胞紀錄顯示 KC 自身的內在電性沒變，變的是抑制它們的 [[e-apl-neuron]]——APL 上由 SK 通道媒介的後超極化在剝奪後由 −2.5 mV 加深到 −6.1 mV、補眠後回到 −1.8 mV，而**只在 APL 裡敲降 SK 就救回剝奪後的辨別力**。**本庫的稽核指出全部行為結論都建立在組內的訓練前後比較上**：本庫由作者公開的資料封包重算，直接的組間比較（有睡 vs 剝奪）*p* ＝ 0.1025（圖 1）與 0.1267（圖 5 對照基因型）都不顯著，**而救回那一步的組間比較 *p* ＝ 0.0347 成立**；重建的可信度以逐位重現論文圖 1H 的回歸式為依據。另兩張補充圖本庫未取得 · 2026-12-08
- [[s-warnecke-2026-us-re-exposure-devaluation]] — Warnecke, Schweizer, Zattera, Goldschmidt, Leptien & Felsenberg, *Current Biology*（CC BY 4.0）：**庫內第一篇只給獎賞本身、完全不給受訓氣味，就改變了既有記憶的來源。** 訓練後三小時讓果蠅再吃五分鐘乾蔗糖，六小時與二十七小時的糖記憶都被打折（PI 由約 0.26 掉到約 −0.05），**已鞏固的記憶也一樣**，而且同一次給糖會同時打折當天學的兩筆不同氣味的記憶。效果有方向性（訓練**前**給糖無效）、換成一般食物或甜而無熱量的阿拉伯糖都不行、在 T 迷宮管裡給也不行（情境依賴）。執行它的迴路**沒有找到**：PAM 加上九群神經元逐一阻斷都擋不住，而鈣成像顯示 MBON 上原來的記憶痕跡還在。本頁把它的三個弱點寫出來：「專一於受訓的 US」缺了「有熱量但換身分」的對照、「新學習擋住貶值」的關鍵比較 *p* ＝ 0.067、十個陰性結果沒有一個附阻斷有效的陽性對照（而九群裡的 `Gr64f` 那一格其實 *p* ＝ 0.091）。**同一篇的意外陽性是只阻斷 PAM 三十分鐘、什麼都不給，記憶反而由約 0.26 升到約 0.455**，與 [[s-felsenberg-2017-re-evaluation]] 方向相反，已登記為空缺 3.76 · 2026-12-09
- [[s-wang-2026-sp-convergence-divergence]] — Wang, Yang 等八人（通訊作者 Yi Sun）, *Front Syst Neurosci*（CC BY 4.0）：**純連結體再分析，零功能實驗。** 把 SMP／SIP／SLP／CRE 四塊神經氈合稱上原腦，用「> 85% 的突觸落在這四塊之內」這道門檻圈出 **1,411 顆**成蟲神經元（hemibrain 右半腦；FlyWire 兩側 2,844 顆），再證明它們的上下游數分布顯著偏離三個虛無模型。最具體的一段在 SMP353（＝ Aso 2023 的 UpWiN 之一）與 SIP015 兩顆細胞上：把骨架攤平成樹狀圖、逐個突觸量到軸突起始段的測地距離，得到**蕈狀體的突觸比側角的更靠近輸出端、麩胺酸性的比乙醯膽鹼性的更靠近輸出端**——依分流抑制的邏輯，這就是「習得壓過先天、嫌惡壓過吸引」的結構依據，而 SIP015 的兩個排列都相反。限制：價值的正負號全部從**預測的**傳遞物質讀出（⚠️ 與 Aso 2014b、Ichinose 2015 矛盾）；沒有限制一節；圖 4G 顯示感覺輸入約 97% 是嗅覺，與「多模態是普遍特徵」張力很大 · 2026-12-10
- [[s-wang-2026-hunger-aggression-mbon11]] — Wang, Lv 等十三人（通訊作者 Yi Sun，西湖大學）, *Nature Communications*（CC BY-NC-ND 4.0，**禁止改作**）：**庫內第一篇以攻擊行為為讀數的來源，也是第一篇量到 MBON 的膜興奮性被內在狀態調節的來源。** 餓著的果蠅比較兇，而且兇到什麼程度跟著餓的種類與程度走；作者把這個換算追到 MBON11（γ1pedc>α/β）身上，而它扮演的不是開關而是**乘數**——活化它在有食物時把撲擊放大約十倍、沒有食物時幾乎無效。旋鈕的物理身分是這顆細胞的膜興奮性（飢餓時放電率對電流的斜率 0.47、吃飽 0.35），由同格的 PPL101 以**相反方向**的多巴胺訊號轉動；最新的一層是同一顆細胞用 **Dop1R1 偵測多巴胺上升、Dop1R2 偵測下降**。限制：所有行為做雄蠅而接線圖來自雌性腦（論文未標註）；第二信使那一層四格裡兩格 `ns`；電生理只有 8 隻對 4 隻 · 2026-12-10
- [[s-lazar-2026-olfactory-intelligence]] — Lazar & Zhou, *Biological Cybernetics*（CC BY-NC-ND 4.0，**禁止改作**）：**模型論文，沒有任何新實驗、沒有任何新資料；庫內既有的模型來源都在建模「學習如何改變突觸」，而本篇建模的是「氣味如何被編碼」——從分子一路算到 Kenyon 細胞誰先開口。** 主張氣味的身分不在「哪些 KC 亮」而在**哪些 KC 先發出第一個尖峰**：同一氣味的 50／100／150／200 ppm 四個濃度順序幾乎相同，104 種氣味兩兩比對只有 0.61% 分不開。機制一律是**除法常態化**（[[c-divisive-normalization]]）——嗅葉的跨嗅小球抑制讓 PN 的穩態與濃度無關、萼裡的 APL 回饋讓 KC 稀疏；它也把 APL 關掉再量一次（在模型裡：關掉後活化的 KC 數變約 3 到 4 倍，此數字由本庫從圖 6 判讀；庫內另一筆同型操作見 [[s-minnick-2026-untrained-connectome]]，該篇的 APL 方向是錯的）。限制很重：零實驗、零統計檢定、0.61% 沒有對照組，模型規模與正文引述的解剖數字有三處對不上（24 對 23 個受體、110 對 104 種氣味、約 2,000 對約 1,000 顆 KC），PN→KC 的抽樣規則完全沒有交代 · 2026-12-11
- [[s-cheng-2025-hybrid-pn-kc-networks]] — Cheng, Charng, Chen, Feng, Chiang, Lo & Lee, *Science Advances*（CC BY 4.0）：**直接回應矛盾 1.28（[[s-caron-2013-random-convergence]] vs [[s-chan-2026-biased-connectivity-categorization]]）的一篇。** 在 [[e-hemibrain]] v1.2.1（52 嗅小球、106 uPN、1,745 KC）上沿用保留每球連結數的洗牌（1,000 次），仍測出「L 形混合網路」：Cluster 1（21 球，含費洛蒙）集中匯聚至 γ KC，Cluster 3（15 球，93% 食物相關）發散投射至三類 KC 並由 α/β 專收（$G_\gamma$ vs $G_{\alpha/\beta}$ $r = -0.96$）；降採樣到 200 顆部分連結即可重現 Caron 2013 的隨機結果。空間分隔貫穿嗅葉、萼與側角（CA vs LH $r^2 = 0.61$），並附活體鈣造影驗證（$r^2 = 0.57$）。限制：行為偏好加權相關（$r_s = 0.59$）用同一批 46 種氣味估權重又重測、無交叉驗證；整群層級的相關只出現在 Cluster 1（約 −0.32），Cluster 3 幾乎為零；方法節有數處剪貼筆誤（488 nm 寫成紅光等） · 2026-12-11
- [[s-marquilly-2026-appl-vnd-mb-axon]] — Marquilly, Busto, Pasquer, Zinzen, Hassan, Fradkin, Preat, Boulanger & Dura, *GENETICS*（CC BY-NC-ND 4.0，**禁止改作**）：**第九個問題群「蕈狀體的發育」第一篇。** 以 CRISPR/Cas9 做出不傷及鄰近基因 *vnd* 的乾淨等位 `Appl^C2.1`（~47 kb），證明舊突變株 `Appl^d` 連帶損害 *vnd*；蕈狀體 β 葉軸突生長主要由蕈狀體外圍神經元的 `vnd-A` 非細胞自主調控（MARCM 32 個純合選殖全正常）。`Appl^C2.1` 雄蠅電擊與氣味反應正常，卻完全喪失 24 小時嫌惡長期記憶，且僅於成蟲期在蕈狀體補回 `Appl+` 即可完全救回，將成蟲記憶功能與 9% 發育期 β 葉缺失解離 · 2026-12-12
- [[s-kumar-2026-amp-sleep-plasticity]] — Kumar, Madhav, Balasubramanian, Tadimalla, Lakhiani, Joshi, Jaggi, Pal, Khan & Melnattur, *PLoS Genetics*（CC BY 4.0）：**系統檢驗四群抗菌胜肽（AMP）缺失突變株的睡眠、喚醒閾值（DART）、補眠、睡眠可塑性、Brp 突觸量與嫌惡味覺短期記憶。** 四群皆減少基線睡眠，其中缺 *Mtk* 與 *Drs* 的 Group C 睡得最少卻有 48 小時過度補眠（~91% 對 ~50%），且唯一保留正常 5–30 分鐘味覺記憶、中樞腦 Brp 反而較低；*Mtk*／*Drs* 主要在膠細胞作用（`repo-GAL4` 敲降重現睡眠與補眠表型、未測記憶）。以 Gaboxadol（THIP）或 L14:D10 增眠可改善 Bomanin 突變株味覺記憶。正文完全不提蕈狀體；單篇自身不一致 14 項 · 2026-12-12
- [[s-chen-2026-kruppel-mb-neuroblast]] — Chen, Man, Shu, Shi, Xia, Abula & Kimata, *eLife*（CC BY 4.0，Version of Record 2026-11-24）：**「蕈狀體的發育」問題群第二篇；零行為或記憶實驗。** 證明轉錄因子 *Krüppel*（*Kr*）在蛹期低量表現於蕈狀體神經母細胞（MBNBs），推動 `Imp → Syp` 轉換並支持 `E93` 表現以促使 MBNB 縮小與清除；敲降 *Kr* 或顯性錯亂表現突變 `Kr^If-1^` 使 MBNB 留存至成蟲 19–21 日齡並持續產生 `Elav+` 神經元，共敲降 `Imp` 完全壓制、`Kr-h1` 敲降部分救回而過表現誘發類腫瘤增生。單篇自身不一致 14 項（含圖 4B Syp 紅字與縱軸差逾百倍、圖 3C Cond 6 為 0 正文漏提、圖 6C 缺一列） · 2026-12-12
- [[s-wu-2025-octopamine-brp-heterogeneity]] — Wu, Eno, Jinnai, Abe, Saito, Maekawa, Williams, Yamagata, Kondo & Tanimoto, *PLoS Biology*（CC BY 4.0）：**以 CRISPR split-GFP 標記內源活性區支架蛋白 Bruchpilot（Brp::rGFP），在單一 γ KC 軸突內量出由 γ1 往 γ5 遞增近三倍的 Brp 區室梯度與同向靜息基礎鈣梯度。** 敲降三種多巴胺受體無效；活性區集中於 γ1 的章魚胺神經元經由 Octβ2R 與 Rutabaga/cAMP 調控此異質性，且 48 h 禁食與 12 h 睡眠剝奪會縮小落差（*Tβh* 突變株中不顯著）。限制：零行為／電生理、未做基因型×壓力雙因子交互作用檢定、單篇自身不一致 10 項 · 2026-12-13
- [[s-lin-2014-water-reward-thirsty-drosophila]] — Lin, Owald, Chandra, Talbot, Huetteroth & Waddell, *Nature Neuroscience*（非 CC 作者稿，圖前綴 `lin2014b-`）：**庫內 5 頁長期二手引述的水獎賞經典，亦為 `R48B04-LexA::P65` 與 `R15A04-GAL80` 原始出處。** 確立口渴與飢餓獨立門控水與糖記憶提取，並以交集減法將 `R48B04` 拆為水獎賞學習（PAM-γ4，需 PPK28 與 γ 葉 DopR1、不需章魚胺，不同於 `0104` 糖 DAN）與天生口渴尋水（PAM-β′2，不需 PPK28 與 DopR1，不參與習得尋水）。單篇自身不一致 6 項（摘要 `<40` 顆無正文計數、圖 3k/4e 誤寫 `UAS-shits1`、625 vs 620 nm 等）；補充圖 S1–S9 未取得 · 2026-12-13
- [[s-lozada-perdomo-2025-pam-dual-roles]] — Lozada-Perdomo, Chen, Jacobs, Yeo, Yang, Bhalerao & Devineni, *iScience*（CC BY 4.0）：**光活化全體 PAM（`R58E02`）在進食（optoPAD）、固定伸喙反射、空間光偏好與運動四套範式均驅動急性趨避，同時卻建立強烈食慾學習（終值 PI 約 0.58）；測驗期重啟 PAM 完全壓過習得趨近與 `Gr64f` 甜味吸引。** 七條 PAM 次群皆不重現急性趨避（`MB213B`/`MB196B` 反呈空間吸引），顯示天生與習得效應可分離。稽核：圖 3E 40% 光強對 `UAS-Chrim/+` 為 `ns`、圖 4 總進食柱狀圖全為 `ns`、與 Mohammad 2024 相反結果未解 · 2026-12-14
- [[s-lee-2025-humidity-water-memory-interaction]] — Lee, Chiang, Chao 等十四人（通訊作者吳嘉霖，長庚大學）, *PNAS*（CC BY-NC-ND 4.0，**禁止改作**）：**確立口渴果蠅獨立於水記憶之外的「濕度記憶」（維持不到 30 分鐘，經 `Ir40a/Ir93a → VP1m+VP5 ilPN → γ 葉 rut`），並發現同一群 `PAM-γ4` 多巴胺神經元同時經 `Dop1R1` 建立水記憶、經 `Dop2R` 主動抹除濕度記憶**（沒喝水時配對後 0–30 分鐘自發慢鈣振盪驅動自然遺忘，喝水時大量活化立刻覆寫）。稽核：受體親和力差未於果蠅實測、SI 未取得、單篇自身不一致 11 項 · 2026-12-15
- [[s-huetteroth-2015-sweet-nutrient-pam]] — Huetteroth, Perisse, Lin, Klappenbach, Burke & Waddell, *Current Biology*（CC BY 4.0）：**庫內 ≥6 頁長期二手引述的 PAM 功能細分經典，定義 `oambP-GAL4`（`R48B04`）與 `γ5n`/`γ5b`。** 確立章魚胺經 OAMB 驅動 β′2am/γ4 甜味短期記憶（不依賴飢餓），γ5b 為蔗糖長期記憶所必需，而 α1/β1/β2 雖非必需卻足以人工植入 24 h 長期記憶且獲得與／或提取受飢餓狀態門控（唯 `0273` 可在飽食下植入維持 7 天之記憶）。補充圖 S1–S4 與表 S1 未取得 · 2026-12-14
- [[s-chung-2026-e93-kc-identity]] — Chung, Ku, Chu, Chen & Yu（游宏祥，中央研究院）, *eLife*（CC BY，Version of Record 2026-02-27）：**「蕈狀體的發育」問題群第三篇；推翻晚生 α/β KC 為「預設身分」假說。** 確立轉錄因子 Eip93F（E93）主動開啟晚生 α/β 分子標記（含 T 型鈣通道 `Ca-α1T` 與 `44E04-LexA`）並壓抑早生 γ 標記 `Ab`，由幼蟲期 Chinmo 與蛹期 Mamo 接力壓抑。α/β 敲降 E93 或 `Ca-α1T` 伴隨夜間提早達最低速（2–4 h vs 8 h），但**零學習記憶與標準睡眠量測、圖 2I 缺乏正文統計檢定**；單篇自身不一致 6 項，15 張 figure supplements 未下載 · 2026-12-14
- [[s-lu-2026-ai-csr-operant-ltm]] — Lu, Chen, Yen 等十三人（通訊作者朱麗安、邱士華；含江安世）, *bioRxiv*（**預印本，未經同儕審查**；CC BY-NC-ND 4.0，禁止改作）：**以 OACD 與二階多項式曲面（AI-CSR）尋優 ALTOMS 雷射社交制約參數——古典組 24 h RI 未升（45.2%）但訓練時間減半（1,800 s），操作優化組呈現「立即低（約 37%）→ 24 h 升至 63.3%」反轉並伴隨全腦 scRNA-seq *Hr38* 擴張與預測性 MBON→AstA/NPF Wnt 通訊。** 重大限制：操作驗證僅 **n = 3** 且無統計檢定、標題寫神經網路實為二階多項式、古典預測 72.0% vs 實測 45.2%、scRNA-seq 收集 20,000 vs 過濾後 24,630 細胞、單篇自身不一致 10 項且補充資料全缺 · 2026-12-16
- [[s-chang-2026-vspim-serotonin-psf]] — Chang, Wu, Charng 等十一人（末兩位林頌然、朱麗安；含江安世、羅中泉、陳壁彰）, *bioRxiv*（**預印本，未經同儕審查**；CC BY-NC 4.0）：**建置直立 V 型單光子貝索光束光片顯微系統（vSPIM，~1 Hz、橫向 0.742 µm、1P SNR 3.09 勝 2P 1.48），活體驗證蕈狀體萼 PN 膨大之深度分層與氣味價值空間區隔，並揭露重複電擊停止後爆發（原反應 2–5 倍）、隨老化衰退（90.9%→15.4%）且受血清素拮抗劑消除之左右不對稱「電擊後放電（PsF）」。** 重大限制：正文稱柄部與萼部在 PsF 階段靜止卻與自家圖 4b／3b 巨大尖峰完全相反、電擊／藥理／2P 方法參數全缺、藥理每組僅 **n = 3** 且缺溶劑與陽性對照、零行為實驗、單篇自身不一致 11 項 · 2026-12-16
- [[s-yang-2026-dan-mbon-nociception-escape]] — Yang, Chen, Feng 等九人（共同通訊作者江安世、溫永銳）, *bioRxiv*（**預印本，未經同儕審查**；All rights reserved 非 CC）：**依「蕈狀體本身，即使不談學習」收錄；以 ALTOMS 473 nm 雷射痛覺逃逸結合 `UAS-Kir2.1` 慢性沉默篩選（6 傳導物質、11 DAN、9 MBON）與 `trans-Tango`，主張特定 PPL1/PAM 與 MBON 媒介急性熱痛急跳並推舉 β1 與 γ2 為樞紐。** 重大限制：全篇零 `Gal4/+` 親本對照、零樣本數 `n` 與誤差棒定義、圖 5A/B `DANs`/`MBONs` 標題顛倒、圖 5 圖說誤稱用 `trans-Tango` 提名下游 MBON、`MB504B`/`MB438B` 陰性與 9/9 MBON 全陽性未獲解釋 · 2026-12-16
- [[s-hsu-2025-rrp1-redox-ltm]] — Hsu, Chen, Hung 等十三人（通訊作者江安世）, *PNAS* 122(48): e2507018122（CC BY-NC-ND 4.0）：**確立果蠅 DNA 修復蛋白 Rrp1（人類 APE1 同源蛋白）在 DAL 神經元中扮演氧化還原開關，為 10xS 蛋白質合成依賴型長期記憶與 *per*/*CaMKII* 轉錄所必需（可由人類 APE1 而非 C65A 突變株拯救），過量表現可降低訓練門檻使 3xS（1/4 d）與 1x（1 d）均形成長期記憶並與 CREBA 不對稱互賴。** 重大限制：缺乏直接體外生化活性與生理紀錄、圖 5 圖說 A/B 對調且缺第二 UAS 稀釋對照、圖 1D 10 µM 低於 20 µM 與劑量依賴不符、圖 4A′ vs 4C′ 基準相差近 5 倍、SI Appendix 全缺 · 2026-12-17
- [[s-lin-2022-crebb-5ht1a-mb-gating]] — Lin, Chen, Jhang 等七人（共同通訊作者陳俊朝、江安世；含 Tim Tully）, *PNAS* 119(50): e2211308119（CC BY-NC-ND 4.0）：**提出蕈狀體早期 α/β 神經元（約 420 顆）的「抑制／去抑制」長期記憶門控模型：弱訓練誘導抑制性血清素受體 5-HT1A 阻止 LTM，強間隔訓練（≥ 5xS）誘導 CREBB（`CREBB-c`／嵌合型 `CREBB-a`）壓抑 5-HT1A 以放開煞車。** 重大限制：圖 4B 顯示 10xS 仍顯著誘導 5-HT1A、圖 2–3 缺單親本對照且多處需 2 copies、圖 4C 為持續性表現無 `Gal80ts`、圖 4B vs 4C 基準相差逾一倍、單篇自身不一致 9 項 · 2026-12-17
- [[s-lin-2021-creba-crebb-dal-gating]] — Lin, Chen, de Belle, Tully & Chiang（共同通訊作者 Tim Tully、江安世）, *PNAS* 118(37): e2100624118（CC BY-NC-ND 4.0）：**確立成蟲 2 顆 DAL 神經元中 CREBA（受 10xS 誘導、受 CREBB 壓抑）為長期記憶正調控因子，成蟲期敲低 `crebA` 破壞 10xS LTM，過量表現 `crebA` 或鈉離子通道 `NaChBac` 則使 3xS 與 1x 均形成維持至少 4 天的記憶並開啟 *CaMKII*／*per* 轉錄，補齊 [[e-dal-neuron]] 與 [[e-creb]] 一手來源並關閉 `dCreb2`＝`CrebB` 命名待查。** 重大限制：增強組缺單親本對照、未實測電生理與 1x CXM、多張 KAEDE 圖採非線性斷軸且以 1x 對比 3xM、討論節誤稱測過 4 天 *CaMKII*／*per* 表現 · 2026-12-17
- [[s-wu-2017-sequential-mbon-protein-synthesis]] — Wu, Tai, Feng, Chen, Chen & Chiang（通訊作者江安世）, *Scientific Reports* 7: 7112（CC BY 4.0）：**篩選 183 條 Gal4 確立三類 MBON（`MBON-α3`、`MBON-γ3,γ3β′1`、`MBON-β′2mp`）於 10xS 24 h LTM 鞏固期分別在 0–12 h、2–14 h、4–16 h 依序仰賴 ORB 局部轉譯且於 24 h 提取期皆需輸出（10xM 24 h ARM 無損），並以 GRASP 指向 `MBON-α3` 與 `MBON-β′2mp` 匯聚至 DAL。** 重大限制：全部補充資料（含 183 品系清單與 8/10 h 數據）未附、圖 2 與 3c 缺對照、12 h vs 10 h 動力學悖論未解、圖 5e–l 紅灰配色與圖說矛盾且 Methods 漏寫 `DAL-Gal4` 品系 · 2026-12-18
- [[s-yang-2016-additive-arm-mb-subsets]] — Yang, Shih, Chang, Chiang, Shih, Tsai, Chiang, Fu & Wu（通訊作者吳嘉霖；含江安世）, *PLoS Genetics* 12(5): e1006061（CC BY 4.0）：**確立 3 小時嫌惡冷休克 ARM 由 `DPM(5-HT)–α/β(radish)–MBON-β2β′2a(VGlut)` 與 `APL(OA)–α′/β′(Octβ2R)–MBON-β′2mp(VGlut)` 兩條三層平行迴路加成輸出；定量 Table 1 揭露 `C305a` 僅標 362 顆細胞且漏標 `α′β′m`，並將 α′/β′ 拆分為鞏固型 `α′β′ap` 與提取型 `α′β′m`。** 重大限制：圖 3E 單切 `MBON-β2β′2a` 即歸零與 50%+50% 模型張力、Table 1 `VT30604` 725.10 與 N=8 數學不相容、多圖缺 `GAL4/+` 單親本與感官／23 °C 對照 · 2026-12-18
- [[s-nobel-2025-mate-copying-ltsm]] — Nöbel, Danchin & Isabel, *Scientific Reports* 15: 5262（CC BY 4.0）：**本庫首篇社會觀察學習（交配模仿）長期社會記憶來源；證明無論活體或 2D 照片五輪間隔示範，22–25 h LTSM 皆需在 α/β 與 γ Kenyon 細胞同時表現 `AC-Rut+`（`MB247` 救援，單葉 `C739`/`NP1131` 不足）且對 35 mM CXM 敏感。** 重大限制：活體 64.5%／照片 51.9% 高淘汰率、導言宣稱設缺 Gal4 對照組但實無、事後 Fisher 未校正多重比較、`C739` GLMM df=2 誤報 df=1 尾機率 0.0005 · 2026-12-18
- [[s-qi-2025-dan-c1-d2r-larval-learning]] — Qi, Qian, Steijvers, Colvin & Lee, *eLife* 13: RP100890（CC BY 4.0）：**繪製三齡幼蟲大腦內源 `D2R-GFP` 分布，證實 `DAN-c1` 敲低 D2R 專一損害奎寧嫌惡學習、`201Y` MBN 敲低 D2R 同時損害嫌惡與趨向學習，並以溫控／光遺傳結果提出「雙重煞車」倒 U 型 cAMP 假說。** 重大限制：全程零生理／cAMP／多巴胺量測、單氣味非雙向範式、同合子對照 vs 異合子實驗組、圖 2f 22 °C 即無顯著蔗糖學習、敲低僅驗 DM1 未驗 `DAN-c1`/`201Y` · 2026-12-18
- [[s-weber-2025-larval-taste-punishment-dans]] — Weber, Vogt, Miroschnikow, Pankratz & Thum, *eLife* 12: RP91387（CC BY 4.0）：**整合 L1 微流道鈣成像、L3 雙氣味互惠制約（凋亡剔除／`ChR2^XXL` 光活化／`GtACR2` 急性光抑制）與 L1 全腦 EM 連結體，確立幼蟲 DL1 四對 DAN 對高鹽懲罰之「部分冗餘、非均勻分工」，並指認 `DAN-g1` 為唯一四項全中之核心高鹽懲罰節點（`DAN-f1/g1` 協同且共享最高味覺中介輸入 `FB2IN-12`）。** 重大限制：L1 生理／EM 與 L3 行為發育錯位、圖 5 圖說對 `DAN-c1` 結論與摘要／正文／表 1 矛盾、圖 3E 圖說與原圖 `ns, p = 0.60` 矛盾、圖 1 圖說三處筆誤 · 2026-12-18
- [[s-feng-2021-npf-inhibits-dan-ltm]] — Feng, Weng, Chen, Abubaker, Lin, Charng, Lo, de Belle, Tully, Lien & Chiang（共同通訊作者連正章、江安世）, *iScience* 24: 103506（CC BY-NC-ND 4.0，**禁止改作**）：**提出間隔訓練鞏固期去抑制門控模型——10xS（間隔 10 min）活化一對 NPF 陽性 `DAL2` 神經元，釋放 NPF 抑制 PPL1-α2α′2 與 PPL1-α3 DANs 訓練後的持續干擾活性，使 1 天 LTM 得以鞏固（DAL2 輸出於鞏固與提取期均為必需）。** 重大限制：全部 TARGET-RNAi 行為實驗缺單親本對照（且 `MB058B` 於 20 °C 即見 3 h 記憶異常升高）、PPL1-α3 SFR 未達顯著（*p* = 0.0522）且未測光遺傳、hemibrain 未見直接突觸、全部補充資料 S1–S4 與 Data S1 未取得 · 2026-12-19
- [[s-pai-2013-orb-mb-v3-ltm]] — Pai, Chen, Lin, Chin, Lai, Lee, Tully & Chiang（通訊作者江安世）, *PNAS* 110(19): 7898–7903（非 CC，PNAS 免費開放閱讀）：**補齊全庫逾 13 頁長期二手引述缺篇！首度確立 MB-V3（[[e-mbon-alpha3]]，每半腦 2 顆）為嫌惡 ST 1 天 LTM 新蛋白質合成現場，需 8–16 h 與提取期神經傳導（`shi^ts1`）及 ORB/CaMKII/FMR/STAU/PUM 局部轉譯（非 CREB/NMDAR/ORB2），ST 24 h 後樹突 `log10(ΔF_CS+/ΔF_CS-)` 升高。** 重大對帳與限制：更正庫內「頭 3 小時蛋白質合成」二手誤引；圖 2D 未報原始 CS+/CS− 振幅；標題寫 two 但正文為 two pairs；全篇 12 組 MT 缺單親本對照；SI Methods 與 Figs. S1–S10 未取得 · 2026-12-19
- [[s-zhou-2012-octopamine-oamb-courtship-conditioning]] — Zhou, Huang, Kim, Lin, Meng, Han, Chiang, Wang, Jiao & Rao（通訊作者饒毅；含江安世、林宣文）, *J Neurosci* 32(41): 14281–14287（非 CC，© 2012 the authors）：**確立章魚胺（*Tβh^nM18^*、`Tdc2-Gal4`）與受體 OAMB（自製 knock-in `OAMB-Gal4` 專一標 α/β 葉、`oamb-/-`、`c739` 回補）參與雄蠅短期求偶制約（性拒絕學習），且約 10% α/β 葉 OAMB KC 對 cVA 起反應並於訓練後在低濃度顯著增敏。** 重大限制：僅測立即記憶且無 `Gal80^ts`、圖 3A 單親本 `OAMB-Gal4/+` 於 29 °C（LI ≈ 0.26）與實驗組（0.27）幾乎相同、圖 3D 回補組統計字母 `a,b` 與 `oamb-/-` `b,c` 重疊、圖 3C 誤寫 22 °C、圖 4 缺處女雌蠅假訓練對照 · 2026-12-19
- [[s-lee-2011-serotonin-dpm-arm]] — Lee, Lin, Chang, Fu, Dubnau, Hirsh, Lee & Chiang（通訊作者江安世）, *PNAS* 108(33): 13794–13799（非 CC，PNAS open access option）：**確立果蠅 3 h 嫌惡 ARM 的上游血清素—蕈狀體迴路——中央腦與食道下神經節 ~52 顆血清素神經元中僅兩顆 [[e-dpm-neuron]] 合成並釋放 5HT，作用於 α/β 葉 `d5HT1A` 受體並沿 [[e-radish]] 同路徑形成 ARM（與 `amn^X8` 及冷休克疊加）。** 重大限制：前言宣稱「不影響 LTM」無任何本篇數據支持、遺傳操弄皆未測 24 h ARM、圖 1 圖說列不存在的 `3× ST`、圖 3A 圖說誤稱 `d5HT1B^RNAi` 亦損害記憶、圖 5F `VT64246` 未帶 `Gal80^ts`、SI Methods 與 Figs. S1–S8 未取得 · 2026-12-20
- [[s-tamura-2010-pqbp1-pn-acquisition]] — Tamura, Horiuchi, Chen, Sone, Miyashita, Saitoe, Yoshimura, Chiang & Okazawa（含江安世）, *J Neurosci* 30(42): 14091–14101（非 CC，© 2010 the authors）：**確立人類智力障礙致病基因同源物 *dPQBP1* 在成蟲期投射神經元（`GH146`、`NP225`，而非蕈狀體 `c747`/`OK107`）調控嫌惡嗅覺學習獲得，且突變株 PN 形態正常但嗅葉 GFP 與 `dNR1` 顯著下降，全中樞補回 `dNR1` 或餵食 HDAC 抑制劑（SAHA、PBA）可救回或部分改善。** 重大限制：摘要宣稱「PN 過量表現 NR1 救援」但圖 8A 實為全中樞內源強化子 `GAL4Δ` 驅動、正文誤引圖 6B 為 MB-RNAi、多組比較改用未校正 Welch's *t* test、圖 7A–B 未與 PN 共染、圖 8B 比值與圖說矛盾、Supplemental Figs. 1–4 與 Table 1 未取得 · 2026-12-20
- [[s-wang-2008-early-memory-trace-mb]] — Wang, Mamiya, Chiang & Zhong（含江安世）, *J Neurosci* 28(17): 4368–4376（非 CC，© 2008 Society for Neuroscience）：**以 T 迷宮群體訓練、固定單蠅活體訓練與離體腦 AN＋VNC 配對三種雙光子 `G-CaMP` 製備，確立單次嫌惡訓練後 α′/β′ 葉 5–60 min 早期鈣記憶痕跡（可被 `238Y > Gαs*` 阻斷），並以 `G0050` 驗證 α′/β′ 輸出對 3 min 與 1 h 記憶之貢獻。** 重大限制：第一代 G-CaMP 在 α/β 與 γ 葉低信噪比下限、圖 3B 重複測量誤用非重複 one-way ANOVA（`F(2,15)`）、圖 4B/C 3 min vs 5 min 矛盾、圖 6D 32 °C 維持至測驗混雜鞏固與提取、`G0050` 另有 MB 外表現、Figs. S1–S3 與 Tables S1–S2 未取得 · 2026-12-21
- [[s-wu-2007-ellipsoid-body-nmdar-ltm]] — Wu, Xia, Fu, Wang, Chen, Leong, Chiang & Tully（吳嘉霖共同第一作者、江安世共同通訊作者）, *Nat Neurosci* 10(12): 1578–1586（非 CC，© 2007 Nature Publishing Group，NIH-PA 作者稿）：**以雙重解離主張果蠅系統層級記憶鞏固——橢球體 R4m（`Feb170`）NMDAR 敲低專一消除 24 h／4 d 蛋白質合成依賴型 LTM 鞏固（保留 MTM／ARM），蕈狀體（`OK107`）NMDAR 敲低則專一損害 3 h MTM（保留 LTM／ARM）；過量表現 `dNR2-2` 增強 1×／2× 24 h 記憶。** ⚠️ 與 [[s-krashes-2008-appetitive-ltm-single-session]] 就 `Feb170; shi^ts1` 29 °C 嗅覺趨避與提取功能直接對撞（[[syn-contradictions]] 1.30 未裁決）；稽核另含討論節誤述 Fig. 3e 對照組與誤引 Yu 2005、圖 4 未測 CXM 且 4b 缺單親本對照、圖 5 缺 `GAL4/+`、全部補充圖表未取得 · 2026-12-21
- [[s-xia-2005-nmda-receptors-olfactory-memory]] — Xia, Miyashita, Fu, Lin, Wu, Pyzocha, Lin, Saitoe, Tully & Chiang（通訊作者江安世、含吳嘉霖）, *Curr Biol* 15(7): 603–615（非 CC，© 2005 Elsevier Ltd.，NIH-PA 作者稿）：**果蠅 NMDA 受體奠基之作——選殖 `dNR2`（8 剪接變異／3 蛋白）、於卵母細胞與 S2 細胞確立 `dNR1+dNR2-2` 電壓／20 mM Mg²⁺ 依賴阻斷通道、繪製 3D 腦圖命名 [[e-dal-neuron]]，並以 `EP331`/`EP3511` 柯斯質體救援與成蟲 `P26/EP331` 熱休克急性反義敲低證明成蟲 NMDAR 急性參與學習與間隔 LTM（降 47% 總記憶、保留集中 ARM）。** 達門檻新開 [[e-nmdar]]；稽核含 p. 5 誤引 `Figures 1C and 1D`（實為 4C–D）、行為圖全漏報 n、Fig. 1C 誤標 `glycine`、Fig. 5C 誤寫 `anti-dNR1`、全部補充資料未取得 · 2026-12-21
- [[s-iijima-2004-abeta-drosophila-ad]] — Iijima, Liu, Chiang, Hearn, Konsolaki & Zhong（含江安世）, *PNAS* 101(17): 6623–6628（非 CC，© 2004 NAS，5 圖教學引用 `iijima2004-fig1..5.jpg`）：**早期果蠅阿茲海默症 Aβ 模型經典——以分泌訊號胜肽於全神經元（`elav-GAL4^c155^`）或蕈狀體（[[e-ok107-gal4]]）過度表現人類 Aβ42 與 Aβ40，證明兩者皆引起年齡依賴之 0 h 嫌惡嗅覺學習與 1 h 記憶障礙，但僅 Aβ42 產生類澱粉沉積、神經退化空泡、爬行衰退與壽命縮短（Aβ40 幾乎無結構退化卻仍於第 14 天損害記憶）。** 稽核含無 `Gal80^ts` 無法分離發育與成蟲效應、`OK107` 第 3 天即損學習但未驗證細胞數與感官對照、圖 2 缺 `elav/+` 單親本對照與星號對照對象不明、全部補充資料未取得 · 2026-12-22
- [[s-bergmann-2026-conflicting-adaptations-kc-apl]] — Bergmann, Tan, Greenin-Whitehead, Fischer, Cozens & Lin, *J Physiol* 604(7): 3005–3031（CC BY 4.0，6 圖裁切 `bergmann2026-fig1..6.jpg`）：**測試成蟲蕈狀體 KC↔APL 回饋迴路對 24 h 過度活化（`dTrpA1` 31 °C）之恆定可塑性——在 KC 同時引發兩項互相抵銷的局部適應（γ 葉 KC 氣味鈣反應上升、APL 對 KC 興奮敏感度下降與抑制強度減弱），結果整體族群稀疏度與多數氣味辨別／學習行為大致維持不變。** 同步更新 [[e-apl-neuron]]；稽核含主要雙光子鈣成像與行為多採不同品系／條件、高溫 31 °C 24 h 本身影響基線、單篇自身不一致 7 項 · 2026-12-22
- [[s-greenin-whitehead-2025-nachbac-kc-excitability]] — Greenin-Whitehead, Rozenfeld, Moreno-Sanchez 等（通訊作者 Andrew C. Lin）, *J Physiol* 603(19): 5565–5612（CC BY 4.0，9 圖裁切 `greenin2025-fig1..9.jpg`）：**顛覆 `NaChBac` 一律提高神經元興奮性之慣例——於成蟲 KC（[[e-r13f02]]）誘導表現細菌鈉通道 `NaChBac` 1–4 天，反而經恆定可塑性下調內源鈉通道 `Para`（以 `Para-FlpTag` 驗證）、降低細胞體去極化放電率並徹底阻斷嫌惡嗅覺學習；4 天後軸突末梢鈣反應恢復但學習依然受損。** 同步更新 [[e-r13f02]]（關閉長期 KC 細胞數待查：Fig. A4 實測約 2,000 顆／半腦，與 OK107 一致）；稽核含圖 7/8 部分行為對照變異大、細胞體電生理與軸突鈣成像不同步於同一隻果蠅、單篇自身不一致 8 項 · 2026-12-22
- [[s-pimenov-2026-nep1-cohesin-learning]] — Pimenov, MacMullen, Ezeh, Boto, Zhang, Cervantes-Sandoval, Tomchik, Davis & Phan, *Commun Biol* 9: 441（CC BY 4.0，8 圖裁切 `pimenov2026-fig1..8.jpg`）：**以 DAN 專一 RNA-seq 搭配兩階段 RNAi 篩選，確立金屬肽酶 Neprilysin 1（*Nep1*）受黏連蛋白（Stromalin／SMC1）於發育期正向設定，在成蟲期限制 PPL1-γ1pedc 等 DAN 之突觸囊泡標記（Syt::GFP）與連續電擊多巴胺釋放（`GRAB_DA2m`）以壓抑嫌惡學習（敲降 `Nep1` 提升 3 min 嫌惡記憶與電擊釋放量）。** 同步更新 [[e-th-gal4]]、[[e-ppl1-gamma1pedc]]；稽核含 `Nep1` 雙向操弄並未直接證明底物胜肽、圖 3/5/7 數項表現量與行為分歧、單篇自身不一致與補充資料未下載 · 2026-12-23
- [[s-lee-2026-dan-activity-physiological-states]] — Lee, Chiang, Wu & Wu（通訊作者吳嘉霖，長庚大學／清華大學腦科學研究中心）, *Biomed J* 49: 100907（CC BY 4.0，4 圖裁切 `lee2026-fig1..4.jpg`）：**大型系統性陰性報告——以抗 TH 免疫染色與長期鈣轉錄報告子 TRIC 檢驗 13 類支配蕈狀體之多巴胺神經元（6 類 PPL1＋7 類 PAM）在飽食、16 h 乾燥口渴與 24 h 飢餓（無外在刺激）下之基礎 TH 表現與累積鈣活性，104 組比較全數不顯著（*p* > 0.05），主張生理內在狀態不改變無刺激時之基礎 DAN 活性而是門控感官／行為刺激下之誘發反應。** 稽核含未做統計檢定力分析與等價性檢定、TRIC 時間解析度受限（24 h 累積且僅量 GFP 細胞體/投射總強度）、未校正 104 組多重比較（零顯著反而低於隨機預期 ~5 組） · 2026-12-23
- [[s-sato-2026-confinement-stress-dopamine-courtship]] — Sato, Toyama, Kitamoto & Sakai（通訊作者 Takaomi Sakai，東京都立大學）, *iScience* 29: 115906（CC BY 4.0，5 圖裁切 `sato2026-fig1..5.jpg`）：**建立雄果蠅狹小空間拘束壓力（SS 壓力，3×2 mm 腔室）誘發時長依賴且可逆之雄性求偶抑制模型（1 h 壓力持續抑制 1 h；7–24 h 持續至少 5 天），以 3IY、全神經元 TH RNAi、`TH-GAL4`/`R58E02`/`MB504B` `shi^ts1`、四種 `DopR^KOGAL4` 與 `R13F02` RNAi 證明 PAM＋PPL1 多巴胺釋放與蕈狀體 `Dop1R1`/`Dop2R` 為「維持」1 h 抑制而非「啟動」0 h 立即抑制所必需。** 同步更新 [[e-3iy]]、[[c-courtship-conditioning]]；稽核含零電生理／鈣成像、全篇以單組內 *p* > 0.05 判無抑制且缺跨基因型交互作用檢定、`Dop1R1^KOGAL4` 異型合子即喪失 1 h 抑制卻未獲討論、圖 3E 溫度與討論圖號多處筆誤 · 2026-12-23

---

## 登記簿

- [[numbers]]：數字登記簿。每個具體數字的定義與量測方式
- [[intake]]：收錄登記簿。`papers/` 裡每份 PDF 的處理狀態
- [[log]]：日誌
