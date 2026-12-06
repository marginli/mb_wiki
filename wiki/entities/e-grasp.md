---
title: 跨突觸夥伴 GFP 重組（GFP Reconstitution Across Synaptic Partners, GRASP）
created: 2026-11-13
updated: 2026-12-07
tags: [entity, active, cross-domain]
confidence: medium
---

# 跨突觸夥伴 GFP 重組（GRASP）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **GFP**：綠色螢光蛋白。GRASP 把它拆成兩段，各段單獨不發光。
- **GAL4、LexA**：兩套互不干擾的基因開關，可以在兩群不同的細胞各自表現不同的東西。「LexAop-」「UAS-」分別是受 LexA、GAL4 開啟的基因。
- **突觸前、突觸後**：一個突觸送出訊號的一側與接收的一側。末梢（軸突端）通常是送出，樹突通常是接收。
- **ampr、SIP、SLP**：腦區縮寫。ampr 是前內側原腦（anterior medial protocerebrum；Burke 2012 推測 0104 品系標記的 PAM 多巴胺神經元樹突在此）；SIP、SLP 是上中間與上外側前大腦。
- **PAM、MB-MP1、MBON-α1**：PAM 群多巴胺神經元多傳遞獎賞；MB-MP1 是 PPL1-γ1pedc 的舊名（[[e-ppl1-gamma1pedc]]）；MBON-α1 是 α1 區室的輸出神經元（[[e-mbon-alpha1]]）。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**GRASP 讓兩群細胞各帶 GFP 的一段，只有兩者的細胞膜貼得夠近時，兩段才拼成會發光的 GFP，用來找可能的接觸點。** Ichinose 2015 的試劑是 UAS-CD4::spGFP1-10 與 LexAop-CD4::spGFP11，分別由 GAL4 與 LexA 品系驅動。來源頁都強調：**它顯示的是「相鄰」，不等於有突觸**；作者自己的措辭也只是「可能的突觸接觸位置」（Burke 2012：plausible sites of synaptic contact）與「緊密相鄰」（Ichinose 2015：close juxtaposition）。

**庫內有兩種版本，差別在前半段綁在哪裡，這決定了訊號能不能讀成「突觸」：**

- **一般版（膜綁定）**：兩半都用 `CD4::spGFP1-10` ／ `CD4::spGFP11`，掛在細胞膜上。膜貼近就會發光，所以只能說「相鄰」。本頁多數來源用的是這一種。
- **功能版／突觸版（突觸綁定）**：前半段改綁在突觸小囊蛋白 synaptobrevin 上（`syb::spGFP1-10`），**只有在突觸前的小囊真的聚到釋放位點時才拼得起來**，所以訊號偏向真正的突觸，而且**自帶方向**（帶 syb 的那一邊是突觸前）。[[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 與 [[s-yan-2026-pam-dpm-sleep-ltm]] 都用了這一種（後者稱「活性依賴 GRASP」，用的是 `nSyb-spGFP1-10`）。**它仍然不是突觸的證明**——只是把「相鄰」這個門檻提高了一階。

## 庫內誰用了它

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-burke-2012-octopamine-dopamine-reward]] | Tdc2-LexA（章魚胺神經元）分別配 0104-GAL4（標記一群 PAM 多巴胺神經元的品系）與 c061-GAL4;MBGAL80（MB-MP1）；圖 4i 與補充圖 S10（本庫未取得） | 兩組都在 ampr 出現強訊號；MB-MP1 這組另在蕈狀體腳跟有訊號。用來支持「章魚胺在 ampr 作用於多巴胺神經元」 |
| [[s-ichinose-2015-reward-recurrent-circuit]] | R72D01-LexA（PAM-α1）配 MB310C（MBON-α1），共軛焦影像用 Olympus FV1200 | SIP、SLP 與 α1 區室都有訊號（圖 2F），支持 PAM-α1 與 MBON-α1 有接觸 |
| [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] | **功能版**：`uas-syb::spGFP1-10`（突觸前）配 `lexAop-CD4::spGFP11`，**兩個方向各做一次**——(1) `TH-gal4` 當突觸前、`R13F02-lexA`（KC）當突觸後；(2) 反過來 `R13F02-gal4` 當突觸前、`TH-lexA` 當突觸後。試劑引 Macpherson et al. 2015，果蠅由 Marco Gallio 提供。另以結構照明顯微術（SIM，Zeiss ELYRA PS1）看次繞射解析度的影像與三維重建（Video 1，本庫未取得） | **兩個方向都亮**，所以 KC 與 DAN 之間是互相的。KC 當突觸前時在 α′3、α3、α2α′2、γ1ped、γ1、γ2α′1 六格發光（PAM β2β′2a 另有微弱螢光）。**SIM 顯示訊號落在 KC 軸突與 DAN 軸突之間，不是在 DAN 的樹突上**——這是本頁唯一一筆用 GRASP 指出「軸突對軸突」的結果。只帶一半系統的腦完全不發光（圖 1—圖補充 1）。⚠️ 正文稱兩個方向的樣式「一模一樣」，但它列出的兩份區室清單對不上（見該來源頁） |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | R58E02-GAL4／-LexA（PAM）配 L0111-LexA 或 eyeless-GAL80;MB-GAL80;c316-GAL4（DPM）；同時做一般 GRASP 與活性依賴 GRASP（nSyb-spGFP1-10） | 兩種 GRASP 都在蕈狀體水平葉出現斑點訊號。本篇另以 restricted *trans*-Tango 補上方向性——**GRASP 只說「貼得夠近」，方向與極性要靠別的實驗** |
| [[s-owald-2015-mbon-activity-behavior]] | VT1211-GAL4 配 R48B04-LexA（另一組：R66C08-GAL4 配 R58E02-LexA，見圖 S1B，本機 PDF 缺）。只寫「performed as described」（引 Gordon & Scott 2009、Pitman 2011），**無參數** | **兩處訊號**：葉末端（M4/6 樹突 ↔ PAM 軸突）與 **SMP**（M4/6 軸突 ↔ 多巴胺神經元**樹突**）。作者自陳「GRASP is most reliably a proximity marker」，但指出 SMP 的訊號偏好標在末梢而非非突觸性神經突，所以可能真的是突觸 |
| [[s-reyes-2026-vpm3-sleep-arousal]] | `23E10-LexA`（扇形體背層）配 `24E06-GAL4`（章魚胺神經元 VPM3/4），CD4-spGFP11 ／ CD4-spGFP1-10；**非活性依賴版本**，方法節未給參數 | 重組訊號落在**扇形體第 6 層**，作者據此說 dFB 與 OA-VPM3 有直接突觸。**同篇另以鈣成像補上方向與極性**（刺激 dFB 使 VPM3 的鈣下降），所以 GRASP 在這裡只負責「貼得夠近」那一半——與本頁 [[s-yan-2026-pam-dpm-sleep-ltm]] 一列同樣的分工 |

**六篇都只用它做解剖支持，沒有一篇自己接著用電顯確認突觸。** 不過 [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 的 KC↔DAN 這一組，在庫內另有獨立的電顯支持：[[s-takemura-2017-alpha-lobe-connectome]] 在 α 葉三格數出 KC→DAN 的突觸比 DAN→KC 還多（α3 是 5,037 對 2,982）。**這是本頁唯一一組「GRASP 說有、電顯也數到」的連結**，而兩篇是獨立的實驗室。（2026-12-07 更正：本句原寫「兩篇都只用它…」，當時表格只有兩列，後來長到六列而這句留在原地。見 [[syn-changelog]]。）

## 已知的問題

- **分不出方向。** GRASP 只說兩片膜貼近，不說誰送誰收。Ichinose 2015 的 α1 區室內那團訊號，依兩型細胞在該處的極性推，若是突觸方向會是 PAM-α1 → MBON-α1，與作者要證明的「MBON-α1 回饋到 PAM-α1」相反（※ 推論，見該來源頁）；SIP／SLP 那條訊號才是回饋的候選位置。
- **陽性不等於功能性突觸。** Burke 2012 圖 4i 的訊號集中在 ampr 兩側，但圖上沒有突觸層級的證據。Ichinose 2015 正文先寫「緊密相鄰」，同一節後面卻寫成確定的「單突觸回饋」（⚠️ 該篇自身不一致，見 [[s-ichinose-2015-reward-recurrent-circuit]]）。
- **訊號歸屬取決於品系涵蓋範圍。** 若 R72D01-LexA 另標其他 PAM 型，SIP／SLP 的訊號可能部分來自非 α1 的 PAM（※ 推論，見 Ichinose 2015 來源頁）；Burke 2012 的排除推論同樣建立在品系涵蓋範圍上（見 [[syn-contradictions]] 1.4、1.5）。
- **補充圖未取得。** Burke 2012 的 GRASP 有一部分在補充圖 S10，本庫未取得，只能轉述正文；[[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 的三維 SIM 重建（Video 1）與「只帶一半系統」的陰性對照（圖 1—圖補充 1）同樣未取得。
- **「只帶一半不發光」是必要的對照，而庫內六篇只有一篇記下它。** [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 做了（圖 1—圖補充 1，本庫未取得該圖，只有圖說）。**其餘五篇的來源頁沒有這組對照的紀錄**（2026-12-07 以 `grep -n 'GRASP\|一半\|half'` 掃過五頁）——注意這是「本庫沒有記」，不等於「論文沒有做」：多數來源頁的 GRASP 只佔一兩句，原文的補充圖本庫大半未取得。沒有這組對照，就排除不掉其中一半自己發光或抗體交叉反應。
- **功能版的陰性結果比一般版更難解讀。** 一般版不亮可能只是離得遠；功能版不亮還多一個可能——離得近、但突觸小囊沒有聚到那裡。[[s-cervantes-sandoval-2017-kc-dan-reciprocal]] 在 PAM β2β′2a 只看到「微弱螢光」而未進一步追究，就落在這個模稜兩可的位置。

## 相關

- 比較：[[e-mcfo]]（看形態與重疊）、[[e-hemibrain]]、[[e-catmaid]]（電顯，可數突觸）
- 品系：[[e-split-gal4]]
- 細胞：[[e-mbon-alpha1]]、[[e-pam-alpha1]]、[[e-ppl1-gamma1pedc]]、[[e-kenyon-cell]]、[[e-dopaminergic-neuron]]、[[e-ppl1-alpha2alpha2]]
- 主題：[[t-mbon-dan-feedback]]
- 來源：[[s-burke-2012-octopamine-dopamine-reward]]、[[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（2026-12-07 加入）、[[s-ichinose-2015-reward-recurrent-circuit]]、[[s-yan-2026-pam-dpm-sleep-ltm]]、[[s-owald-2015-mbon-activity-behavior]]、[[s-reyes-2026-vpm3-sleep-arousal]]
- 概念：[[c-octopamine-reward-signal]]
- 待開頁面：[[e-tdc2-gal4]]（2026-12-03 已開頁）、[[e-mb310c]]
