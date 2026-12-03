---
title: PAM 群多巴胺神經元
created: 2026-12-03
updated: 2026-12-03
tags: [entity, active, mb-learning]
confidence: medium
---

# PAM 群多巴胺神經元（protocerebral anterior medial cluster）

**依胞體位置命名的一群多巴胺神經元，是果蠅腦裡最大的一群 DAN，末梢幾乎只投射到蕈狀體的水平葉。** 庫內多數來源把它當成「送獎賞訊號進來的那一端」——嚐到糖時活躍，把「這是好事」送給 Kenyon 細胞。**這個描述在 2026-12-03 之後不完整了**：[[s-yamagata-2026-nachr-dan-odor-choice]] 顯示 PAM 同時也在**接收氣味訊號**，而且那是正常選擇行為所必需的。

**PAM 不是一個功能單位，而是一個以胞體位置劃出來的集合。** 它底下的亞型按投射的蕈狀體區室分（γ5、β′1、β′2a、α1……），不同亞型接的上游、用的受體與參與的記憶階段都不同。**凡是寫「活化 PAM 會怎樣」的句子，都要先問用的是哪一個驅動品系。**

## 它有幾顆？——五個數字，四種定義

| 數字 | 怎麼數的 | 來源 |
|---|---|---|
| **12.85 ± 0.30 顆／半腦** | `TH-GAL4` 標到的（計 30 個半腦） | [[s-mao-2009-dopaminergic-neuron-types]] 表 1 |
| **約 100 顆／半腦** | 抗 TH 抗體直接染 | 同上 |
| **約 90 顆** | `R58E02-GAL4` 所標 | [[s-aso-2016-dan-cell-type-rules]] 圖 2B 圖說；[[s-jovanoski-2023-reward-seeking-despite-punishment]] 同值，並說約占 PAM 群七成 |
| **約 130 顆** | `0273-GAL4` 標全部，抗 TH 共染計數 | [[s-jovanoski-2023-reward-seeking-despite-punishment]] 圖 3c、3e |
| **151 顆（15 型）** | hemibrain 電顯重建，一個半腦 | [[s-li-2020-mb-connectome]] |

**這些數字的差異不是矛盾，是定義不同**（已登記於 [[numbers]]）：`TH-GAL4` 只標到約八分之一的 PAM（Mao 2009 自己指出的），各驅動品系涵蓋度不同，而電顯重建數的是解剖上的全部細胞。**引用顆數時一定要連同「怎麼數的」一起引**。

## 庫內的用法

| 來源 | 用哪個品系切 | 當成什麼 | 得到什麼 |
|---|---|---|---|
| [[s-burke-2012-octopamine-dopamine-reward]] | PAM 群整體 | 糖獎賞訊號的傳遞者 | PAM 在完全做不出章魚胺的突變株裡照樣形成記憶——**獎賞訊號經由 PAM 的多巴胺，不是直接靠章魚胺** |
| [[s-ichinose-2015-reward-recurrent-circuit]] | PAM-α1 | 迴路的一環 | PAM-α1 與 MBON-α1 構成回饋迴圈，與長期記憶有關 |
| [[s-jovanoski-2023-reward-seeking-despite-punishment]] | `0273-GAL4`、`R48B04-GAL4`、`R58E02-GAL80` 等多組切法 | 獎賞追求的驅動者 | 活化獎賞 DAN 讓果蠅對電擊的躲避下降；**β′2 與 γ4 的 PAM 對沒配對過的氣味本來就有強反應** |
| [[s-yan-2026-pam-dpm-sleep-ltm]] | `R15A04-GAL4`（「LTM-PAM」，末梢在 β2、α1、β′1、γ5 與柄）對 `R48B04-GAL4`（「STM-PAM」，β′2、β1、γ1–5），**兩者只在 γ5 重疊** | 把 PAM 依記憶階段切成兩半（沿用 Yamagata 2015） | 活化 LTM-PAM 傷 24 小時記憶 |
| [[s-li-2020-mb-connectome]] | 電顯重建 | 解剖基準 | 151 顆、15 型、34 個亞型；**KC→PAM 的突觸數很大** |
| [[s-yamagata-2026-nachr-dan-odor-choice]] | `R58E02-GAL4`（行為）、`R15A04-GAL4`（影像） | **訊號的接收端**，不只是發送端 | PAM 需要 **Dα1** 才有正常的氣味誘發末梢活性；三個區室分工不同——**α1 對氣味與糖都有反應、β′1 偏氣味、γ5 偏糖** |

## 已知的問題

1. **⚠️ 「PAM」這個詞在庫內指涉的細胞集合，隨驅動品系而變，而多數來源沒有把這件事寫在結論裡。** 最極端的例子是 `TH-GAL4`：它只標到約八分之一的 PAM，而早期文獻的「DAN 操作」有不少是用它做的。
2. **亞型的命名有兩套並行。** 一套按蕈狀體區室（PAM-γ5、PAM-α1），一套按 hemibrain 的型別編號（PAM01、PAM06、PAM11……），而**兩套的對應只在 [[s-li-2020-mb-connectome]] 與 [[s-yamagata-2026-nachr-dan-odor-choice]] 的補充表裡出現過**。例：PAM11 ＝ α1，PAM01 ＝ γ5，PAM13／PAM14 ＝ β′1。
3. **「LTM-PAM／STM-PAM」這組切法只有一個源頭。** [[s-yan-2026-pam-dpm-sleep-ltm]] 與 [[s-yamagata-2026-nachr-dan-odor-choice]] 都在用 `R15A04-GAL4`，而兩篇都沿用 Yamagata 2015 的分類，**庫內沒有該篇原始來源**：`？待查`。兩篇對同一個品系的用途還不一樣——Yan 2026 用它做長期記憶，Yamagata 2026 用它影像**訓練後立即**的記憶迴路。
4. **PAM 收到什麼，庫內的資料遠少於 PAM 送出什麼。** [[s-li-2020-mb-connectome]] 與 [[s-takemura-2017-alpha-lobe-connectome]] 給了 KC→DAN 的解剖數字，[[s-yamagata-2026-nachr-dan-odor-choice]] 給了第一個受體層次的功能證據（Dα1），**而庫內沒有一篇量過 PAM 實際的突觸後電流或電位**：`？待查`。
5. **數值不可跨篇並比。** 各篇的訓練強度、品系涵蓋度與測量時間點都不同。

## 相關

- [[e-dopaminergic-neuron]]、[[e-pam-alpha1]]、[[e-r58e02]]、[[e-r48b04-gal4]]、[[e-th-gal4]]（只標到約八分之一的 PAM）、[[e-kenyon-cell]]、[[e-mbon]]
- [[c-mb-compartment]]（PAM 亞型以區室為單位組織）、[[c-appetitive-memory]]、[[c-valence-coding]]、[[c-prediction-error]]
- [[e-nachr]]（PAM 身上接收 KC 膽鹼訊號的受體）
- [[t-dopamine-to-plasticity]]、[[t-mbon-dan-feedback]]
- [[numbers]]
- 待開頁面：`e-r15a04-gal4`、`e-0273-gal4`、`e-pam-beta-prime-2a`、`e-pam-gamma5`
