---
title: 突觸前末梢的鈣（presynaptic calcium）
created: 2026-10-25
updated: 2026-12-07
tags: [concept, active, cross-domain]
confidence: medium
---

# 突觸前末梢的鈣（presynaptic calcium）

**神經元要從軸突末梢（突觸前，送出訊號的一側）放出傳遞物質之前，末梢裡的鈣會先升高；所以在軸突或末梢上量鈣，常被當成「這裡送出了多少訊號」的間接讀數。** 本庫用它來看兩件事：多巴胺有沒有改變 KC 末梢的反應（也就是改變是否發生在突觸前），以及 MBON 輸出端的反應在學習與消退後怎麼變。它是間接指標：鈣升高不等於一定放出更多傳遞物質。

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體、KC、葉、區室**：蕈狀體（mushroom body）是果蠅腦中把氣味和好壞經驗連起來的構造；代表氣味的 Kenyon 細胞（KC）把軸突成束排成幾條「葉」，每條葉沿長度切成一格一格的「區室」（例如 γ1pedc、γ4、α1），細胞以所在區室命名（見 [[e-mushroom-body]]、[[c-mb-compartment]]）。
- **常見詞**：PAM／PPL1＝兩群多巴胺神經元（DAN），分別多傳遞獎賞／懲罰；光遺傳＝讓神經元帶上照光就放電的蛋白（[[e-cschrimson]]）；離體＝把腦取出泡在養液裡，活體＝活果蠅固定後看腦；順向配對＝氣味先、多巴胺後，逆向＝多巴胺先；「未配對」＝兩種刺激錯開、不同時出現；cAMP＝多巴胺受體被活化後在細胞內產生的訊號小分子；※ 推論＝本庫推得、原文沒明說，？待查＝要靠其他資料確認。
- **KC、MBON、DAN**：Kenyon 細胞、蕈狀體輸出神經元、多巴胺神經元（見 [[e-kenyon-cell]]、[[e-mbon]]、[[e-dopaminergic-neuron]]）。
- **GCaMP**：遇鈣變亮的螢光蛋白（見 [[e-gcamp]]）；**sytGCaMP** 是 Cohn 2015 把它接在只待在突觸小泡上的蛋白 synaptotagmin 上，只在末梢發光。
- **forskolin**：直接活化製造 cAMP 的酵素的藥。
- **區室**：葉沿長度切成的一格，例如 γ2–γ5（見 [[c-mb-compartment]]）。
- **CS+／CS−**：訓練時配了電擊的氣味／對照氣味。

## 怎麼算 / 怎麼判定

在軸突所在的葉或區室（不是細胞體）劃範圍，量刺激（乙醯膽鹼或氣味）引起的螢光變化 ΔF/F0；比較多巴胺（或 cAMP 藥物、訓練）前後，或比較同一條軸突在不同區室的反應。sytGCaMP 把讀數限在末梢；一般 GCaMP 量的是整段軸突的胞質鈣。

## 庫內的用法

| 來源 | 怎麼用 | 得到什麼 |
|---|---|---|
| [[s-tomchik-2009-camp-dynamics]] | 離體腦；G-CaMP 1.6 表現於 KC（238Y），乙醯膽鹼噴萼部，在 α、α′ 葉與萼部量鈣；比較 forskolin 或多巴胺前後 | forskolin 使 α 葉反應約 3.2 倍、多巴胺約 2 倍（從圖判讀）；作者稱「突觸前可塑性」，但 forskolin 下萼部（樹突）也增強 |
| [[s-cohn-2015-coordinated-neuromodulation]] | sytGCaMP 表現於 γ KC，雙光子體積成像逐區室量末梢；活體給氣味、離體給乙醯膽鹼；吃糖、活化 58E02 DAN、DopR2 突變 | 活體中同一條軸突 γ2/γ3 末梢反應強、γ4/γ5 弱，界線對齊 γ3/γ4；離體時大致均勻；吃糖或活化 γ4/γ5 DAN 使分布偏向 γ4/γ5；DopR2 突變使樣式倒轉 |
| [[s-felsenberg-2018-memory-extinction]] | 活體 GCaMP 量 M4β′、M6 等 MBON 的**軸突**（輸出端），與樹突比較 | 只訓練時 M6 軸突對 CS+ 的反應較大、樹突沒有差別；消退後 M6 軸突的差別不顯著、M4β′ 軸突仍在；作者的解釋：另一顆會抑制 M6 的 MBON（MVP2）把突觸接在 M6 樹突根部附近，學習讓 MVP2 變安靜，M6 的「煞車」在這個關口鬆開，所以變化只在關口下游的軸突看得到（電顯解剖支持接點位置，見 [[e-mbon-gamma5beta2a]]） |
| [[s-cervantes-sandoval-2017-kc-dan-reciprocal]] | `R82C10-lexA>lexAop-syt::GCaMP6s` 量 α2α′2 **DAN 軸突末梢**的鈣，活體、頭固定；取訓練那一分鐘（60–120 s）的曲線下面積，基線＝前 60 s 內每 10 s 分箱最小值的平均 | **庫內唯一一筆把突觸前鈣當成「上游輸入被切斷」的讀數**：關掉 KC 後，α2α′2 DAN 末梢在氣味＋電擊、只氣味、只電擊三種情形下的鈣分別降 52%、39%、42%，**自發活動也降約 42%**。⚠️ 誘發反應的讀數沒有扣除自發活動，而自發活動被同一個操作壓低了，所以兩個效果混在一起 |

| [[s-dylla-2017-trace-conditioning-dan-plasticity]] | 活果蠅；GCaMP3 表現於 KC（[[e-ok107-gal4]]），痕跡制約（氣味與電擊不重疊）後量九格的 KC 軸突鈣。ROI 畫在 KC 軸突穿過該格、與 MBON 接觸的位置 | 配對組相對於不配對組，β′1（*）、β′2（**）、junction（*）三格變小，第 10 回合差值 −0.09、−0.10、−0.17；γ 葉各格不顯著（γ1 差值 −0.17，p＝0.068）。作者據此推測 KC→MBON 的突觸前減弱 |
| [[s-zimmerman-2026-larval-mb-laterality]] | **幼蟲**；`syt::GCaMP6s`（突觸小泡蛋白標籤、運到突觸前末梢）表現於 MBIN（`Vmat-T2A-GAL4`，涵蓋全部單胺神經元）與五型 MBON（split-GAL4），以 `MB247-RFP` 當解剖標記做雙色體積成像；單側燒斷觸角神經後給單側氣味 | MBIN 十格的同側／對側峰值差在 Holm 校正後**沒有一格顯著**；五型 MBON 分成三群：c1、a2 同側偏（Padj < 0.01），m1 **對側偏**（Padj < 0.05），i1、h1/h2 對稱。**量到的是一對細胞合併後的突觸前輸出**——同型的左右兩顆軸突樹在光學上分不開，作者自己先講明（來源頁 3.3 節） |
> 對照：[[s-hige-2015-heterosynaptic-plasticity]] 量的是 KC **細胞體**的鈣（離突觸遠，配對後沒有配對專屬的改變）；[[s-handler-2019-dopamine-receptor-timing]] 在 KC 軸突量的是**內質網內**的鈣（ER-GCaMP，變暗＝放鈣），不是胞質鈣。兩者都不是本頁意義的突觸前讀數，故不列入表。數值見 [[numbers]]。

## 引用時的陷阱

1. **Tomchik 2009 的增強不是突觸增強。** 它沒有量 KC→MBON 傳遞，而且萼部也一起變強，「只在突觸前」的說法比資料強（見 [[c-kc-mbon-plasticity]] 陷阱 1）。
2. **Cohn 2015 的末梢樣式是正規化後的相對值。** 四區室的變化加總約為零，一格升高時其他格必然顯得下降；所以活化 γ4/γ5 DAN 後分布偏向 γ4/γ5 時，γ2 末梢的相對「下降」可能只是 γ4/γ5 上升的另一面，不是獨立證據；而且配對（氣味＋DAN）之後的末梢鈣該篇沒有量。因此它推進了「多巴胺會改變末梢鈣」，沒有回答「配對造成的減弱在突觸哪一側」（見 [[t-dopamine-to-plasticity]]）。
3. **Felsenberg 2018 的「抵銷」是不顯著，不是相等**：消退後 M6 軸突對 CS+／CS− 的差別不顯著，不是量到兩者相等；用同時標記 M4β′ 與 M6 的品系 VT1211 量，軸突差別也不顯著，但單看 M4β′ 仍顯著。
4. **鈣感測器版本與讀法不同，數值不能跨篇比**：G-CaMP 1.6、sytGCaMP（GCaMP6s）、GCaMP6f／6m（見 [[e-gcamp]]）。
5. **「末梢鈣升高」與「放出更多傳遞物質」之間還隔一步**，各篇都沒有直接量釋放量。
6. **Dylla 2017 的「突觸前」是從量測位置推來的。** 它用的不是突觸前專用感測器（像 sytGCaMP），而是表現在整顆 KC 的 GCaMP3；ROI 畫在軸突與 MBON 接觸的地方，所以「變弱的是突觸前那一端」是 ※ 推論，不是量到的（來源頁第二節）。
7. **Dylla 2017 的軌跡有基線漂移。** 訓練前後、配對與不配對兩組都有，所以單看一條軌跡的絕對高度沒有意義，要看兩組的差（見 [[e-gcamp]]）。

## 相關

- 概念：[[c-kc-mbon-plasticity]]、[[c-camp-signaling]]、[[c-mb-compartment]]、[[c-ex-vivo-explant]]、[[c-whole-cell-patch-clamp]]
- 實體：[[e-gcamp]]、[[e-kenyon-cell]]、[[e-dopamine-receptor]]、[[e-r58e02]]、[[e-mbon-gamma5beta2a]]
- 主題：[[t-dopamine-to-plasticity]]、[[t-memory-updating]]
- 來源：[[s-dylla-2017-trace-conditioning-dan-plasticity]]、[[s-tomchik-2009-camp-dynamics]]、[[s-cohn-2015-coordinated-neuromodulation]]、[[s-felsenberg-2018-memory-extinction]]、[[s-hige-2015-heterosynaptic-plasticity]]、[[s-handler-2019-dopamine-receptor-timing]]、[[s-cervantes-sandoval-2017-kc-dan-reciprocal]]（2026-12-07 加入）
