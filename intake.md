# 收錄登記簿

`papers/` 底下每一份 PDF 的處理狀態。**新論文丟進 `papers/` 之後，這裡是唯一需要人／Claude 手動維護的紀錄。**

其餘的都能從檔案系統推出來，所以這份登記簿只記三件推不出來的事：

1. **哪些 PDF 決定不收錄，以及為什麼**——沒有這一條，每次更新都會重新提議同一份被否決的檔案。
2. **每一份屬於哪個領域**——決定它進 `index.md` 的哪一個 H2。
3. **處理日期與備註**。

「涉及哪些主題」**不記在這裡**，因為它已經在該來源頁的「相關」段與 `index.md` 裡了；
記第三次只會多一個會走鐘的地方。

## 對帳

登記簿會失準，所以不要只信它。查核用：

```bash
python3 tools/scan.py          # 完整報告：待處理／已收錄／不收錄／異常
python3 tools/scan.py --todo   # 只印待處理的檔名，一行一個
```

腳本比對三個來源：`papers/` 實際存在的 PDF、`wiki/sources/*.md` 的 `citation` 欄指向的 PDF、
以及本檔的表格。三者不一致就報異常，**但不自動修正**——修正要判斷，交給人。

三者都以檔名為鍵，因此**同一篇論文換個檔名再丟進來，對帳會把它當成全新的一篇**。
`scan.py` 為此另跑一輪不看檔名的重複偵測：**sha256／DOI／PDF 內嵌標題／逐頁詞組指紋**四道任一成立
即列為異常，另有逐頁重疊 50–80% 與首頁相似度兩個提示。
判定為重複時：狀態填 `不收錄`、備註寫「與 `<原檔名>` 同一篇」，並在下面的判定紀錄補一段。

**判定不收錄之後，那份檔從 `papers/` 消失是預期的收斂結果，`scan.py` 不算它異常**（登記列與判定紀錄留著，下次同一份再丟進來照樣被攔）。
但 `已收錄`／`待處理`／`處理中` 的檔案消失**仍然是異常**——尤其 `已收錄`，那表示某個來源頁的 `citation` 指向一個開不起來的 PDF。

## 狀態的四種值

| 狀態 | 意思 |
|---|---|
| `已收錄` | 來源頁已寫完，且相關主題／概念／實體頁已更新 |
| `待處理` | 已放進 `papers/`，還沒動 |
| `處理中` | 正在寫，尚未完成。**中斷時務必留下這個狀態**，否則下次會被當成待處理重做 |
| `不收錄` | 已判定不收。**必須在備註欄寫出理由**，否則下次會被重新提議 |

## 登記表

| PDF 檔名 | 狀態 | 來源頁 | 領域 | 日期 | 備註 |
|---|---|---|---|---|---|
| `2009-Dynamics of learning-related cAMP signaling and stimulus integration in the Drosophila olfactory pathway.pdf` | 已收錄 | [[s-tomchik-2009-camp-dynamics]] | 學習的訊號機制 | 2026-10-25 | NIH PMC 作者稿（PMC4080329），© Elsevier。**補充資料未取得**：補充方法與補充圖 2、3、5、8，需人工從 https://pmc.ncbi.nlm.nih.gov/articles/PMC4080329/ 下載（自動下載被反機器人驗證擋下） |
| `2015-Heterosynaptic Plasticity Underlies Aversive Olfactory Learning in Drosophila.pdf` | 已收錄 | [[s-hige-2015-heterosynaptic-plasticity]] | 學習的訊號機制 | 2026-10-25 | 出版社排版版，© Elsevier。**補充資料未取得**：補充方法與圖 S1–S7（含 P.I. 公式、LTD 持續時間圖 S4），需人工從 https://pmc.ncbi.nlm.nih.gov/articles/PMC4674068/ 下載 |
| `2019-Distinct dopamine receptor pathways underlie the temporal sensitivity of associative learning.pdf` | 已收錄 | [[s-handler-2019-dopamine-receptor-timing]] | 學習的訊號機制 | 2026-10-25 | HHS PMC 作者稿（PMC9012144），© Elsevier，含 STAR Methods。**補充圖 S1–S8 未取得**，需人工從 https://pmc.ncbi.nlm.nih.gov/articles/PMC9012144/ 下載 |
| `2015-Coordinated and compartmentalized neuromodulation shapes sensory processing in Drosophila.pdf` | 已收錄 | [[s-cohn-2015-coordinated-neuromodulation]] | 學習的訊號機制；記憶寫入之後 | 2026-10-25 | HHS PMC 作者稿（PMC4732734），© Elsevier。**補充資料 S1–S7 與表 S1 未取得**（含 ATP 刺激參數，見 syn-contradictions 1.3），需人工從 https://pmc.ncbi.nlm.nih.gov/articles/PMC4732734/ 下載 |
| `2015-Reward signal in a recurrent circuit drives appetitive long-term memory formation.pdf` | 已收錄 | [[s-ichinose-2015-reward-recurrent-circuit]] | 記憶寫入之後 | 2026-10-25 | *eLife*，CC BY（PMC4643015）。PDF 依規則仍不進 git。**figure supplement 與影片 1 未取得**，見 https://elifesciences.org/articles/10719 |
| `2016-Dopaminergic neurons write and update memories with cell-type-specific rules.pdf` | 已收錄 | [[s-aso-2016-dan-cell-type-rules]] | 記憶寫入之後；學習的訊號機制 | 2026-10-25 | *eLife*，CC BY（PMC4987137）。PDF 依規則仍不進 git。**figure supplement（含其他區室的時間差曲線）與影片未取得**，見 https://elifesciences.org/articles/16135 |
| `2017-Re-evaluation of learned information in Drosophila.pdf` | 已收錄 | [[s-felsenberg-2017-re-evaluation]] | 記憶寫入之後 | 2026-10-25 | 出版社版，© Springer Nature；免費全文為 Europe PMC 作者稿（PMC5392358）。PDF 含方法與延伸圖 1–6；**Supplementary Information 與 Source Data 未取得** |
| `2018-Integration of parallel opposing memories underlies memory extinction.pdf` | 已收錄 | [[s-felsenberg-2018-memory-extinction]] | 記憶寫入之後 | 2026-10-25 | *Cell*，CC BY 4.0（PMC6198041）。PDF 依規則仍不進 git。含補充圖 S1–S7；**表 S1（全部 n 與 p 值）未取得**，需人工從 https://pmc.ncbi.nlm.nih.gov/articles/PMC6198041/ 下載 |
| `TullyQuinn1985.pdf` | 已收錄 | [[s-tully-1985-classical-conditioning]] | 學習的訊號機制；記憶寫入之後 | 2026-10-26 | *J Comp Physiol A* 157(2):263–277（1985），© Springer-Verlag。**無免費全文**（無 PMC），出處只給 DOI 10.1007/BF01350033。掃描版 PDF 無文字層，以 OCR 轉出（`.cache/tullyquinn1985/ocr.txt`）並對照頁面影像校正。**全文不提蕈狀體**，2026-10-26 經使用者同意收錄（理由：本庫 T 迷宮協定與學習指數的源頭，被 Tomchik 2009、Felsenberg 2018 引用）。1985 年無補充資料制度 |
| `2010-PKA Dynamics in a Drosophila Learning Center.pdf` | 已收錄 | [[s-gervasi-2010-pka-dynamics]] | 學習的訊號機制 | 2026-10-27 | 出版社版，© Elsevier（14 頁）。**補充資料 Figure S1–S5 未取得**（含高濃度配對圖 S5）。無 PMC 版；citation 給 DOI 與作者單位 ESPCI 網站的全文 PDF 連結。2026-11-12 完成整合：新開 e-dunce、e-238y-gal4、c-octopamine-reward-signal，新增矛盾 1.7、1.8 |
| `2025-Entirely synthetic memory inception via dual optogenetic activation of sensory and dopaminergic neurons.pdf` | 已收錄 | [[s-tumkaya-2025-synthetic-memory-inception]] | 學習的訊號機制 | 2026-11-12 | *iScience* 28(10):113540，**CC BY-NC 4.0**（PMC12529362）。PDF 依規則仍不進 git。**無補充圖表**，STAR Methods 在正文內；行為資料、共軛焦 Z 堆疊與分析程式在 Zenodo（10.5281/zenodo.13935194），本庫未下載 |
| `2025-Sexual dimorphism in the complete connectome of the Drosophila male central nervous system.pdf` | 不收錄 | — | — | 2026-11-12 | 暫時擱置（2026-11-12 使用者決定）。理由見下方「不收錄的判定紀錄」 |
| `2026-Sensorimotor behaviour from an untrained brain-and-nerve-cord connectome.pdf` | 已收錄 | [[s-minnick-2026-untrained-connectome]] | 學習的訊號機制 | 2026-11-12 | arXiv:2610.33881v1，2026-10-24，42 頁，UC Santa Cruz。**預印本，未經同儕審查**；PDF 未印授權聲明（？待查）。補充討論、補充圖 1–4、補充表 1–8 都在本機 PDF 第 32–42 頁（2026-11-16 確認，原誤記為未取得）。 本頁依本庫範圍只完整處理蕈狀體與學習的部分，導航與運動控制只摘結論；六張主圖重製三張 |
| `2024-Dopamine-mediated interactions between short- and long-term memory dynamics.pdf` | 已收錄 | [[s-huang-2024-dopamine-memory-dynamics]] | 學習的訊號機制；記憶寫入之後 | 2026-11-13 | *Nature* 634(8036):1141–1149，CC BY 4.0（PMC11525173）。本機為 Schnitzer 實驗室網站的版本（41 頁，含方法與延伸圖 1–13；延伸表 1 只有表題）。**Supplementary Information（模型方程式與參數表）、Supplementary Discussion、影片與 Source Data 未取得**，見 https://pmc.ncbi.nlm.nih.gov/articles/PMC11525173/ ；Source Data 為 xlsx，PMC 擋自動下載 |
| `mmc2.pdf` | 不收錄 | — | — | 2026-11-13 | 與 `2015-Heterosynaptic Plasticity Underlies Aversive Olfactory Learning in Drosophila.pdf` 同一篇（Hige 2015），本檔＝正文＋補充資料，較完整。暫時擱置，理由見下方「不收錄的判定紀錄」 |
| `mmc1.pdf` | 不收錄 | — | — | 2026-11-13 | Hige 2015 的補充資料（11 頁），全部內容已在 `mmc2.pdf` 裡。重複 |
| `2014-The neuronal architecture of the mushroom body provides a logic for associative learning.pdf` | 已收錄 | [[s-aso-2014-mb-architecture]] | 學習的訊號機制；記憶寫入之後 | 2026-11-13 | doi:10.7554/eLife.04577。依使用者要求自 learning_memory_fly.docx 參考文獻下載。補充資料（figure supplement、補充檔、Source Data）未取得。**冷讀未做**：使用者 2026-11-13 決定本批跳過冷讀（先前冷讀被安全機制中斷）；Dylla、Mao、Kaldun 三篇已併入中斷前完成的部分改寫 |
| `2019-Nitric oxide acts as a cotransmitter in a subset of dopaminergic neurons to diversify memory dynamics.pdf` | 已收錄 | [[s-aso-2019-nitric-oxide-cotransmitter]] | 學習的訊號機制；記憶寫入之後 | 2026-11-13 | doi:10.7554/eLife.49257。依使用者要求自 learning_memory_fly.docx 參考文獻下載。補充資料（figure supplement、補充檔、Source Data）未取得。**冷讀未做**：使用者 2026-11-13 決定本批跳過冷讀（先前冷讀被安全機制中斷）；Dylla、Mao、Kaldun 三篇已併入中斷前完成的部分改寫 |
| `2014-Mushroom body output neurons encode valence and guide memory-based action selection in Drosophila.pdf` | 已收錄 | [[s-aso-2014-mbon-valence]] | 學習的訊號機制；記憶寫入之後 | 2026-11-13 | doi:10.7554/eLife.04580。依使用者要求自 learning_memory_fly.docx 參考文獻下載。補充資料（figure supplement、補充檔、Source Data）未取得。**冷讀未做**：使用者 2026-11-13 決定本批跳過冷讀（先前冷讀被安全機制中斷）；Dylla、Mao、Kaldun 三篇已併入中斷前完成的部分改寫 |
| `2023-Neural circuit mechanisms for transforming learned olfactory valences into wind-oriented movement.pdf` | 已收錄 | [[s-aso-2023-upwind-neurons]] | 學習的訊號機制；記憶寫入之後 | 2026-11-13 | doi:10.7554/eLife.85756。依使用者要求自 learning_memory_fly.docx 參考文獻下載。補充資料（figure supplement、補充檔、Source Data）未取得。**冷讀未做**：使用者 2026-11-13 決定本批跳過冷讀（先前冷讀被安全機制中斷）；Dylla、Mao、Kaldun 三篇已併入中斷前完成的部分改寫 |
| `2025-Multimodal cue integration and learning in a neural representation of head direction.pdf` | 已收錄 | [[s-basnak-2025-head-direction-cue-learning]] | 視覺的學習與記憶 | 2026-11-13 | doi:10.1038/s41593-024-01823-z。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）。CC BY 4.0；全文 PMC12321575。延伸資料圖 1–8 在 PDF 內。2026-12-01 每日自動收錄；冷讀未做；驗收輪 2 輪（第 2 輪為定點驗收；每日自動 2026-12-01） |
| `2021-Learning with reinforcement prediction errors in a model of the Drosophila mushroom body.pdf` | 已收錄 | [[s-bennett-2021-rpe-model]] | 學習的訊號機制；記憶寫入之後 | 2026-12-02 | *Nat Commun* 12:2569，doi:10.1038/s41467-021-22592-4；**CC BY 4.0**；PMC8105414。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）。2026-12-02 每日自動收錄（mb_daily_report）：**補充資訊（23 頁）與公開同儕審查報告（29 頁）已自出版社下載到 `.cache/supp/bennett2021/`，兩份 Source data 試算表未取得**。冷讀未做；驗收輪 2 輪（每日自動 2026-12-02） |
| `2012-Layered reward signalling through octopamine and dopamine in Drosophila.pdf` | 已收錄 | [[s-burke-2012-octopamine-dopamine-reward]] | 學習的訊號機制；記憶寫入之後 | 2026-11-13 | doi:10.1038/nature11614。依使用者要求自 learning_memory_fly.docx 參考文獻下載。補充資料（figure supplement、補充檔、Source Data）未取得。**冷讀未做**：使用者 2026-11-13 決定本批跳過冷讀（先前冷讀被安全機制中斷）；Dylla、Mao、Kaldun 三篇已併入中斷前完成的部分改寫 |
| `2017-Trace Conditioning in Drosophila Induces Associative Plasticity in Mushroom Body Kenyon Cells and Dopaminergic Neurons.pdf` | 已收錄 | [[s-dylla-2017-trace-conditioning-dan-plasticity]] | 學習的訊號機制；記憶寫入之後 | 2026-11-13 | doi:10.3389/fncir.2017.00042。依使用者要求自 learning_memory_fly.docx 參考文獻下載。補充資料（figure supplement、補充檔、Source Data）未取得。**冷讀未做**：使用者 2026-11-13 決定本批跳過冷讀（先前冷讀被安全機制中斷）；Dylla、Mao、Kaldun 三篇已併入中斷前完成的部分改寫 |
| `2021-Circuits for integrating learned and innate valences in the insect brain.pdf` | 已收錄 | [[s-eschbach-2021-learned-innate-valence-integration]] | 學習的訊號機制；記憶寫入之後 | 2026-11-13 | doi:10.7554/eLife.62567。依使用者要求自 learning_memory_fly.docx 參考文獻下載。補充資料（figure supplement、補充檔、Source Data）未取得。**冷讀未做**：使用者 2026-11-13 決定本批跳過冷讀（先前冷讀被安全機制中斷）；Dylla、Mao、Kaldun 三篇已併入中斷前完成的部分改寫 |
| `2026-Aversive learning hijacks a brain sugar sensor to consolidate memory.pdf` | 已收錄 | [[s-frances-2026-sugar-sensor-ltm]] | 記憶寫入之後（`mb-memory-dynamics`） | 2026-11-30 | doi:10.1038/s41586-026-10306-z；*Nature* 654:476–484（期號 PDF 未印）；授權 CC BY-NC-ND 4.0（只重製整張圖、不改作）；PMC13253336。**補充資料（Supplementary Note、Tables 1–9、Data 1）不在本機 PDF，來源頁相關處標 ？待查**。冷讀未做；驗收輪 1 輪（每日自動 2026-11-30）。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）；第二批，待使用者排定。**2026-12-01 補充資料已下載到 `.cache/supp/frances2026（Supplementary Information、Supplementary Data 1、Source Data）`**，不進 repo。**2026-12-02 已依 Supplementary Note 與補充表 5、7、8 回填來源頁**（FB.5/6＝CB.FB2G0、dFB＝vDeltaA 21 顆、147 個突觸的分母、11 條 RNAi 的敲低幅度）；補充表 1–4、6、9 與 Supplementary Data 1 尚未逐項核對 |
| `2024-Diversity of visual inputs to Kenyon cells of the Drosophila mushroom body.pdf` | 已收錄 | [[s-ganguly-2024-visual-inputs-to-kc]] | 視覺的學習與記憶（`visual-learning`） | 2026-11-21 | doi:10.1038/s41467-024-49616-z。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）。**CC BY 4.0**（© The Author(s) 2024），PMC11228034。**但圖 1A–B″、2A、2D、3D 的神經元骨架與神經氈模型依本篇圖說是 CC BY-NC 4.0**（取自 Dorkenwald et al. 2023、Schlegel et al. 2023），再散布時必須保留 NC 限制；本庫為非商業教學網站，符合該條款。主資料為 FlyWire v630 公開快照 |
| `2022-An incentive circuit for memory dynamics in the mushroom body of Drosophila melanogaster.pdf` | 已收錄 | [[s-gkanias-2022-incentive-circuit]] | 學習的訊號機制；記憶寫入之後 | 2026-12-02 | *eLife* 11:e75611，doi:10.7554/eLife.75611，**CC BY**（PMC8975552）。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）。**模型論文**（庫內第三篇以模型為主要論證），附帶 357 隻果蠅、43 型神經元的鈣成像資料（與 McCurdy et al. 2021 同一批）。**26 張圖補充、兩份 source data 與 Transparent reporting form 全部未取得**（CC BY，可合法下載），影響最大的是 Figure 4—figure supplement 1（判別 PPL1-γ2α′1 兩個終端是否獨立的唯一依據，見 syn-contradictions 3.36）與 Figure 3—figure supplement 1（92 個干預實驗的散布圖）。冷讀未做；驗收輪 2 輪（每日自動 2026-12-02） |
| `2015-A single pair of neurons links sleep to memory consolidation in Drosophila melanogaster.pdf` | 處理中 | — | — | 2026-11-13 | doi:10.7554/eLife.03868。**被擋（2026-12-02）：抽取與讀全文都完成（`.cache/haynes2015/`，含 24 頁 150 dpi 整頁渲染與 plain.txt），在讀完方法節、正要逐張看圖與寫來源頁之前被 Anthropic 安全分類器中止；依規則不繞過、不重送。**2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）；第二批，待使用者排定 |
| `2021-Models of heterogeneous dopamine signaling in an insect learning and memory center.pdf` | 已收錄 | [[s-jiang-2021-heterogeneous-dopamine-model]] | 學習的訊號機制；記憶寫入之後 | 2026-12-02 | *PLoS Comput Biol* 17(8):e1009205，doi:10.1371/journal.pcbi.1009205；**CC BY**；PMC8354444、PMID 34375329。作者為 **Jiang & Litwin-Kumar**（⚠️ mb_wiki `STATE.md` 先前把這份檔案誤記為「Springer & Nawrot 2021」，那是 Huang 2024 參考文獻 32 的另一篇 *eNeuro* 模型論文，本庫沒有收；2026-12-02 已更正）。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）。補充圖 S1–S7（EPS）已於 2026-12-02 自出版社下載到 `.cache/supp/jiang2021/` 並逐張重繪看過，**本篇沒有補充表、補充文字或影片**。**冷讀未做；驗收輪 2 輪（每日自動 2026-12-02）** |
| `2023-Dopaminergic systems create reward seeking despite adverse consequences.pdf` | 已收錄 | [[s-jovanoski-2023-reward-seeking-despite-punishment]] | 記憶寫入之後 | 2026-12-01 | doi:10.1038/s41586-023-06671-8。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）；第二批，待使用者排定。2026-12-01 每日自動收錄（mb_daily_report）第 2/3 篇；*Nature* 623:356–365，CC BY 4.0（PMC10632144）。PDF 28 頁，含方法與延伸資料圖 1–10；**Supplementary Information（全部精確統計值）、Supplementary Tables 1–6 與影片未取得**，故行為數值多為從圖判讀。冷讀未做；驗收輪 1 輪（每日自動 2026-12-01），抓到 7 項從圖判讀的數值偏差與 4 項其他事實問題，已全部回查改正。**2026-12-01 補充資料已下載到 `.cache/supp/jovanoski2023（補充資料 PDF、Source Data csv、影片）`**，不進 repo；尚未用來回填「？待查」 |
| `2025-A temporally restricted function of the dopamine receptor Dop1R2 during memory formation.pdf` | 已收錄 | [[s-kaldun-2025-dop1r2-memory-phases]] | 學習的訊號機制；記憶寫入之後 | 2026-11-13 | doi:10.7554/eLife.99368。依使用者要求自 learning_memory_fly.docx 參考文獻下載。補充資料（figure supplement、補充檔、Source Data）未取得。**冷讀未做**：使用者 2026-11-13 決定本批跳過冷讀（先前冷讀被安全機制中斷）；Dylla、Mao、Kaldun 三篇已併入中斷前完成的部分改寫 |
| `2020-The connectome of the adult Drosophila mushroom body provides insights into function.pdf` | 已收錄 | [[s-li-2020-mb-connectome]] | 學習的訊號機制（`mb-learning`）；記憶寫入之後（`mb-memory-dynamics`）；視覺的學習與記憶（`visual-learning`） | 2026-11-24 | doi:10.7554/eLife.62576。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）。**CC BY**（Copyright Li et al.），PMC7909955，86 頁、主圖 42 張。**補充資料未取得**：53 處被正文引用的 figure supplement（分屬 29 張主圖，最多的是圖 8 的 15 張）、33 支影片、Supplementary file 1 與 2；本機 PDF 只印標題。影響最大的三處：Figure 10—video 1（KCγd 突觸形態，矛盾 1.15 的一側）、Figure 27—figure supplement 4（credit assignment 的唯一數據）、Figure 27—figure supplement 3（DAN 輸入的腦區分布）。**冷讀未做**：使用者 2026-11-21 指示第二批收錄時先不冷讀 |
| `2009-Eight different types of dopaminergic neurons innervate the Drosophila mushroom body neuropil anatomical and physiological heterogeneity.pdf` | 已收錄 | [[s-mao-2009-dopaminergic-neuron-types]] | 學習的訊號機制；記憶寫入之後 | 2026-11-13 | doi:10.3389/neuro.04.005.2009。依使用者要求自 learning_memory_fly.docx 參考文獻下載。補充資料（figure supplement、補充檔、Source Data）未取得。**冷讀未做**：使用者 2026-11-13 決定本批跳過冷讀（先前冷讀被安全機制中斷）；Dylla、Mao、Kaldun 三篇已併入中斷前完成的部分改寫 |
| `2011-Visual place learning in Drosophila melanogaster.pdf` | 已收錄 | [[s-ofstad-2011-visual-place-learning]] | 視覺的學習與記憶（`visual-learning`） | 2026-11-21 | doi:10.1038/nature10131。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）。HHMI 作者稿（PMC3169673），© Macmillan。**補充資料完全未取得**：補充圖 1–8 與補充影片 1–3，需人工從 https://pmc.ncbi.nlm.nih.gov/articles/PMC3169673/ 下載。受影響最大的兩項：嗅覺學習指數的公式（補充圖 6）與羥基脲剝除整個蕈狀體的驗證（補充圖 4，而那是矛盾 1.13 最強的一側）。來源頁 6 處 ？待查 直接源於此 |
| `2022-Postsynaptic plasticity of cholinergic synapses underlies the induction and expression of appetitive and familiarity memories in Drosophila.pdf` | 已收錄 | [[s-pribbenow-2022-postsynaptic-plasticity]] | 學習的訊號機制；記憶寫入之後 | 2026-11-13 | doi:10.7554/eLife.80445。依使用者要求自 learning_memory_fly.docx 參考文獻下載。補充資料（figure supplement、補充檔、Source Data）未取得。**冷讀未做**：使用者 2026-11-13 決定本批跳過冷讀（先前冷讀被安全機制中斷）；Dylla、Mao、Kaldun 三篇已併入中斷前完成的部分改寫 |
| `2017-A connectome of a learning and memory center in the adult Drosophila brain.pdf` | 已收錄 | [[s-takemura-2017-alpha-lobe-connectome]] | 學習的訊號機制（`mb-learning`）；記憶寫入之後（`mb-memory-dynamics`） | 2026-11-30 | doi:10.7554/eLife.26975；PMC5550281；CC BY。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）。PDF 不含 3 份 figure supplement，收錄時自 PMC 取得圖檔、自 Europe PMC XML 取得圖說；影片 11 支與 Supplementary file 1（JSON 連結體）未取得。冷讀未做；驗收輪 2 輪（第 2 輪為定點驗收）（每日自動 2026-11-30）。**2026-12-01 補充資料已下載到 `.cache/supp/takemura2017（連結體資料檔 synapse.json 等與分析程式）`**，不進 repo；尚未用來回填「？待查」 |
| `2014-Shared mushroom body circuits underlie visual and olfactory memories in Drosophila.pdf` | 已收錄 | [[s-vogt-2014-shared-visual-olfactory-circuits]] | 視覺的學習與記憶（`visual-learning`）；學習的訊號機制（`mb-learning`） | 2026-11-21 | doi:10.7554/eLife.02395。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）。**CC BY**（© 2014 Vogt et al.），PMC4135349，圖可依授權重製。**五張 figure supplement 未取得**（分屬圖 1、4、5〔2 張〕、7）。本篇是 MB504B 的原始發表，據此更正了 [[e-mb504b]]（見 syn-changelog 丙類） |
| `2023-Forgotten memory storage and retrieval in Drosophila.pdf` | 已收錄 | [[s-wang-2023-forgotten-memory-retrieval]] | 記憶寫入之後（`mb-memory-dynamics`）；學習的訊號機制（`mb-learning`） | 2026-12-01 | doi:10.1038/s41467-023-42753-x。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）；第二批，待使用者排定。2026-12-01 收錄（每日自動，mb_daily_report）；補充圖 1–7 已自出版社下載並逐張看過，Source Data 與 Reporting Summary 未取得。冷讀未做；驗收輪 1 輪（每日自動 2026-12-01）。**2026-12-01 補充資料已下載到 `.cache/supp/wang2023（Supplementary Information、Source Data xlsx）`**，不進 repo；尚未用來回填「？待查」 |
| `2023-Hierarchical architecture of dopaminergic circuits enables second-order conditioning in Drosophila.pdf` | 已收錄 | [[s-yamada-2023-second-order-conditioning]] | 學習的訊號機制；記憶寫入之後 | 2026-11-13 | doi:10.7554/eLife.79042。依使用者要求自 learning_memory_fly.docx 參考文獻下載。補充資料（figure supplement、補充檔、Source Data）未取得。**冷讀未做**：使用者 2026-11-13 決定本批跳過冷讀（先前冷讀被安全機制中斷）；Dylla、Mao、Kaldun 三篇已併入中斷前完成的部分改寫 |
| `2026-Brief disruption of activity in a subset of dopaminergic neurons during consolidation impairs long-term memory by fragmenting sleep.pdf` | 已收錄 | [[s-yan-2026-pam-dpm-sleep-ltm]] | 記憶寫入之後（`mb-memory-dynamics`） | 2026-11-13 | doi:10.7554/eLife.104862；*eLife* 14:RP104862，正式版 2026-09-23；授權 CC BY；PMC13600697。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文）；第二批。**補充資料（Supplementary files 1–4 與三張 figure supplement）未取得**；Dryad 資料集 doi:10.5061/dryad.ghx3ffc50 未下載。2026-11-30 收錄（每日自動）。冷讀未做；驗收輪 2 輪（每日自動 2026-11-30）。**2026-12-01 補充資料已下載到 `.cache/supp/yan2026（Supplementary files 1–4、三張 figure supplement）`**，不進 repo；尚未用來回填「？待查」 |
| `2026-Creating true and false memories from forgotten information in Drosophila.pdf` | 不收錄 | — | — | 2026-11-13 | doi:10.1038/s41593-026-02381-2。**暫時擱置（2026-11-30 使用者決定）**：收錄時兩次被 Anthropic 安全分類器中止（2026-11-30 早上排程檢查裁圖時、中午續做寫來源頁時），依規則不繞過、不重送。未驗收的來源頁草稿與筆記在 `.cache/yang2026_stage/`（經過見其中 `STATUS.txt`）。理由與重新考慮的條件見下方「不收錄的判定紀錄」。2026-11-13 由 Claude 依使用者要求自 learning_memory_fly.docx 參考文獻下載（合法免費全文） |
| `2026-Aberrant dopaminergic activity during consolidation causes age-related memory generalization in Drosophila.pdf` | 已收錄 | [[s-matsuno-2026-age-related-memory-generalization]] | 記憶寫入之後（`mb-memory-dynamics`）；學習的訊號機制（`mb-learning`） | 2026-12-02 | 2026-11-30 每日找文自動下載（mb_daily_report）；doi:10.1371/journal.pbio.3003752；授權：CC BY（© 2026 Matsuno et al.，PDF 首頁版權聲明）；全文來源：PLOS Biology 出版社 PDF（https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3003752）；PLoS Biol 24(4): e3003752，2026-04-01 發表，PDF 23 頁；**補充圖 S1–S7 與 S1 Data（原始數值試算表）未取得**，頁內需要它們的地方只引圖說文字並標明未取得。2026-12-02 收錄（使用者要求把待收錄清單一篇一篇收完）；冷讀未做；驗收輪 1 輪。新開實體頁 [[e-mb060b]]；新增 [[syn-contradictions]] 矛盾 1.23（葉分成 11 格對 Aso 2014a 的 15 格）與空缺 3.43，單篇自身不一致 7 條。驗收輪抓到 8 處錯誤（最重的四處：圖 4B 兩條顯著線的比較對象寫錯、圖 5A 括號接錯對象、圖 6 的行為實驗也是 18 °C／40 天老蠅、把論文明寫的顯著宣稱寫成「沒有統計支持」）、3 處過度推論、7 處遺漏，全部已改；`numbers.md` 同步更正 3 列、新增 3 列。 |
| `2015-Activity of Defined Mushroom Body Output Neurons Underlies Learned Olfactory Behavior in Drosophila.pdf` | 已收錄 | [[s-owald-2015-mbon-activity-behavior]] | 2026-12-02 | 2026-11-30 | 2026-11-30 每日找文自動下載（mb_daily_report）；doi:10.1016/j.neuron.2015.03.025；授權：CC BY 4.0（PDF 首頁「open access article under the CC BY license」）；全文來源：牛津大學典藏庫 ORA 出版社版（https://ora.ox.ac.uk/objects/uuid:230535e1-6c8a-4aff-ad31-de389e006335），另有 PMC4416108；Neuron 86:417–427，PDF 12 頁；**補充資料（8 張補充圖、3 部影片）未下載**。**2026-12-02 收錄**：整合 17 頁，numbers 新增一節；新增矛盾 1.24（Felsenberg 2018 轉述「只降 M6 就足以翻盤」與本篇不符）、空缺 3.47（「淨零」模型從未被量過），更新空缺 3.21。**補充資料 Figure S1–S8 與 Movie S1–S3 取不到**（PMC 擋自動抓取、Europe PMC 全文 XML 無補充段落），已在來源頁標 ？待查 |
| `2015-Plasticity-driven individualization of olfactory coding in mushroom body output neurons.pdf` | 已收錄 | [[s-hige-2015-individualized-mbon-tuning]] | 2026-12-02 | 2026-11-30 | Hige, Aso, Rubin & Turner 2015, *Nature* 526:258–262, doi:10.1038/nature15396。NIH PMC 作者稿（PMC4860018），29 頁，© Springer Nature。2026-11-30 使用者手動自 PMC 下載（自動下載被反機器人驗證擋下）。mb_wiki STATE「等你決定」第 4 項點名的一手來源（個體化）。注意：與已收錄的 Hige 2015 *Neuron*（異突觸可塑性）是不同篇。**2026-12-02 收錄**：冷讀未做；驗收輪 1 輪。**Extended Data Fig 1–9 與 Table 1 全部含在這份 PDF 裡**，不缺補充資料。整合 14 頁；新增空缺 3.46、更新 3.30（本頁即其「算填上」條件）；3.45 寫成重複後併入 3.30；補上 [[t-stereotypy-to-individualization]] 長期點名欠缺的那一篇 |
| `2013-Random Convergence of Olfactory Inputs in the Drosophila Mushroom Body.pdf` | 已收錄 | [[s-caron-2013-random-convergence]] | 2026-12-02 | 2026-11-30 | Caron, Ruta, Abbott & Axel 2013, *Nature* 497:113–117, doi:10.1038/nature12063。NIH PMC 作者稿（PMC4148081），16 頁，© Springer Nature。2026-11-30 使用者手動自 PMC 下載（自動下載被反機器人驗證擋下）。mb_wiki STATE「等你決定」第 4 項點名的一手來源（KC 隨機匯聚）。**2026-12-02 收錄**：冷讀未做；驗收輪 1 輪。Supplementary Fig 1–11 與 Supplementary Table 1 未取得（PMC 擋自動下載，當日再試一次仍被 reCAPTCHA 擋）。新開 [[e-pa-gfp]]；整合 10 頁；新增空缺 3.44 |
| `2026-Selective octopaminergic tuning of mushroom body circuits during memory formation.pdf` | 待處理 | — | — | 2026-12-01 | 2026-12-01 每日找文自動下載（mb_daily_report）；Franke, Großjohann, Aurich et al. 2026, *PNAS* 123: e2517403123（2026-04-14 出版）；doi:10.1073/pnas.2517403123；授權：CC BY-NC-ND 4.0；全文來源：PMC13099586（PMC 開放資料庫 pmc-oa-opendata 的出版社版 PDF） |
| `2026-The larval Drosophila mushroom body balances lateralized sensing and interhemispheric integration.pdf` | 待處理 | — | — | 2026-12-01 | 2026-12-01 每日找文自動下載（mb_daily_report）；Zimmerman, de Bivort & Samuel 2026, *Sci Adv* 12: eaeg1229（2026-09-02 出版）；doi:10.1126/sciadv.aeg1229；授權：CC BY 4.0；全文來源：PMC13537232（PMC 開放資料庫 pmc-oa-opendata 的出版社版 PDF） |
| `2026-Disruption of a selective vesicle pool upon retrograde amnesia dissociates memory at presynaptic terminals.pdf` | 待處理 | — | — | 2026-12-02 | 2026-12-02 每日找文自動下載（mb_daily_report）；Hiramatsu, Kabetani, Kondo & Tanimoto 2026, *PNAS* 123(10): e2514875123（2026-03-05 線上）；doi:10.1073/pnas.2514875123；授權：CC BY 4.0（PDF 首頁 Creative Commons Attribution License 4.0）；全文來源：PMC12974456（PMC 開放資料庫 pmc-oa-opendata 的出版社版 PDF）；PDF 10 頁，含方法；**SI Appendix 與補充圖未下載**（見 https://www.pnas.org/lookup/suppl/doi:10.1073/pnas.2514875123 ），資料集在 G-Node GIN，未下載 |
| `2026-No evidence for aversive associative olfactory memory through metamorphosis in Drosophila.pdf` | 待處理 | — | — | 2026-12-02 | 2026-12-02 每日找文自動下載（mb_daily_report）；Poppinga, Mika, Schwartz, Schuldiner, Meltzer & Fiala 2026, *Biology Open* 15: bio062512（2026-08-07 出版）；doi:10.1242/bio.062512；授權：CC BY 4.0（PDF 首頁 Open Access 聲明）；全文來源：PMC13488412（PMC 開放資料庫 pmc-oa-opendata 的出版社版 PDF）；PDF 8 頁；**補充資料未下載** |

## 不收錄的判定紀錄

### Berg 等 2025，MaleCNS 連結體預印本（2026-11-12，暫時擱置）

bioRxiv 10.1101/2025.10.09.680999（v2026-10-30 版，CC BY 4.0，84 頁）。主題是雄果蠅全中樞神經連結體與性別差異。和本庫範圍有關的只有一段正文和補充圖 S6e：費洛蒙投射神經元輸出到蕈狀體的部分看不出性別差異；嗅覺輸入蕈狀體與多巴胺訊號的性別差異，只預告了兩篇還沒發表的論文（Pleijzier 等、Silva 等，ms in prep）。全文沒有談學習與記憶，撐不起一頁來源頁，所以暫時擱置。

**重新考慮的條件**：收到那兩篇預告中的蕈狀體論文；或庫內有第二篇來源用到 MaleCNS 資料，需要開 MaleCNS 的實體頁。

### Hige 2015 的補充資料 mmc1.pdf、mmc2.pdf（2026-11-13，暫時擱置）

使用者 2026-11-12 放入，來源是 Hige 2015 在 PMC 的補充檔（PMC4674068）。`mmc2.pdf`（26 頁）＝正文 15 頁＋補充資料，`mmc1.pdf`（11 頁）＝只有補充資料，全部頁面都落在 `mmc2.pdf` 裡。兩者都和已收錄的 `2015-Heterosynaptic Plasticity…pdf` 同一篇，不另開來源頁。登記時正在收錄 Huang 2024，為了不擴大那次工作的範圍，先登記為不收錄。

**重新考慮的條件**：補寫 [[s-hige-2015-heterosynaptic-plasticity]] 的補充資料（該頁多處「？待查」指向圖 S1–S7）時，改以 `mmc2.pdf` 為本機 PDF，原檔改標不收錄。

### Yang 等 2026，*Nat Neurosci*《Creating true and false memories from forgotten information》（2026-11-30，暫時擱置）

主題在範圍內（遺忘的記憶再被喚起、偽記憶）。2026-11-30 每日排程收錄時，在檢查裁圖的步驟被 Anthropic 安全分類器中止；同日中午依使用者要求續做，寫來源頁到一半再次被中止。兩次都沒有繞過、沒有換寫法重送。留下的東西：`.cache/yang2026_stage/`（morning_notes.md 筆記、274 行未驗收的來源頁草稿、STATUS.txt 經過），不在 git 裡。排程不會再自動挑這篇。

**重新考慮的條件**：使用者自己讀過這篇並提供重點，由 Claude 依重點寫；或使用者明確要求再試一次（改用較新的模型或不同的處理範圍）。

### learning_memory_fly.docx 參考文獻中範圍外的 7 篇（2026-11-13，使用者決定不收錄，未放入 papers/）

使用者 2026-11-13 裁示：全腦連結體與細胞分型、全腦模擬與身體力學模擬這類「既不談學習記憶、也不專講蕈狀體」的論文不收錄；已撤稿的論文不收錄。這 7 篇雖已下載到 `.cache/download_lmf/pdf/`，但沒有放進 `papers/`：Dorkenwald 2024（FlyWire 全腦接線圖）、Schlegel 2024（全腦註記與跨連結體分型）、Bates 2026（腦與神經索的分散控制迴路）、Scheffer 2020（hemibrain 中央腦連結體）、Shiu 2024（全腦計算模型）、Vaxenburg 2025（全身物理模擬）、Okray 2023（已撤稿）。

**重新考慮的條件**：本庫需要引用某一份連結體資料的細節（例如 hemibrain 的蕈狀體部分已有 Li 2020、Takemura 2017 涵蓋，若不夠時）；或使用者改變範圍。Okray 2023 不再考慮。
