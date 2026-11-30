---
title: MB043C split-GAL4 品系（PAM-α1）
created: 2026-11-30
updated: 2026-11-30
tags: [entity, active, mb-learning, mb-memory-dynamics]
confidence: medium
---

# MB043C split-GAL4 品系（PAM-α1）

**用來只活化或只阻斷 PAM-α1（管 α1 區室的獎賞型多巴胺神經元）的 split-GAL4 品系，庫內四篇用它，全部是光遺傳「以光代替糖」或阻斷。** 細胞本身見 [[e-pam-alpha1]]；品系原理見 [[e-split-gal4]]。

## 是什麼

split-GAL4 把轉錄活化子切成兩半，只有兩段調控序列都作用到的細胞才會打開外加基因。MB043C 與 [[s-aso-2014-mb-architecture]] 表 1 列為 PAM-α1 品系的 **MB043B 是同一對增強子、AD 半邊插在不同位點的兩個品系**：字尾字母代表 AD 插入位點（A ＝ su(Hw)attP8、B ＝ attP40、C ＝ VK00027，依該篇「本頁用語」表），**不能當成同一個品系引用**。

## 版本與規模

| 來源 | 它對 MB043C 寫了什麼 |
|---|---|
| Aso 2016 | 六組光遺傳品系之一，列為只標 PAM-α1 一型（該篇表格「MB043C｜PAM-α1（一型）｜α1｜獎賞」） |
| Takemura 2017 | 行為實驗以 MB043C × 20xUAS-IVS-CsChrimson-mVenus（attP18）活化 PAM-α1；電生理以 MB043C 驅動 ChrimsonR。另以 R58E02-p65ADZp／R32D11-ZpGAL4DBD 驅動 Chrimson 做鈣成像，**那不是 MB043C** |
| Yamada 2023 | 以它代表 α1 組；但同篇圖 6 顯示活化時 β1 也釋放多巴胺（本庫稽核，見 [[s-yamada-2023-second-order-conditioning]]） |

**沒有任何一篇量它標了幾顆 PAM-α1**（電顯數出的 PAM-α1 是每腦 16 顆，見 [[s-takemura-2017-alpha-lobe-connectome]]；Aso 2014a 寫每半腦 6 顆以上）：品系的涵蓋率 ？待查。

## 庫內誰用了它

| 來源 | 讓細胞帶上什麼 | 得到什麼 |
|---|---|---|
| [[s-aso-2016-dan-cell-type-rules]] | CsChrimson，以光代替糖訓練 | 學得比 γ1pedc 慢；訓練後只活化 DAN 幾乎不削弱記憶；能同時記住兩組配對；與 PPL1-γ1pedc 合併時先躲、一天後喜歡 |
| [[s-takemura-2017-alpha-lobe-connectome]] | CsChrimson（行為）、ChrimsonR（全細胞記錄） | **測試時**活化使獎賞記憶表現變弱（PI 約 0.3 → 約 0.17，※ 從圖判讀，p < 0.05，N＝8）；光刺激 PAM-α1 使 MBON-α1 慢速去極化，D1 拮抗劑使之大幅縮小 |
| [[s-aso-2023-upwind-neurons]] | CsChrimson，以光代替糖訓練後看迎風 | 只放 CS+ 時 α1 組的迎風顯著高於對照（約 0.21）；單獨活化 DAN 本身不引發迎風 |
| [[s-yamada-2023-second-order-conditioning]] | CsChrimson 寫入一階記憶；TNT 阻斷 | 一天後仍能教出二階記憶（約 0.46）；TNT 阻斷使 S1 偏好與二階記憶都下降 |

## 已知的問題

- **專一性只有影像宣告，而且至少一篇看到品系外的效果。** Yamada 2023 的資料顯示活化 MB043C 時 β1 也釋放多巴胺，所以「只活化 α1」在該篇要打折。
- **B 與 C 兩個版本常被混寫。** Aso 2014a 表 1 的是 MB043B，行為實驗用的多是 MB043C；引用表現圖時要確認是哪一個。
- **同一個品系在兩種時機活化，效果方向不同。** 訓練時配氣味活化是寫入獎賞記憶（Aso 2016、Yamada 2023、Aso 2023）；測試時活化則壓低該記憶的表現（Takemura 2017）。引用「活化 PAM-α1 的效果」時要連時機一起引。

## 相關

- 細胞：[[e-pam-alpha1]]、[[e-mbon-alpha1]]、[[e-dopaminergic-neuron]]
- 工具：[[e-split-gal4]]、[[e-cschrimson]]、[[e-olfactory-arena]]
- 概念：[[c-us-substitution]]、[[c-second-order-conditioning]]、[[c-performance-index]]
- 來源：[[s-aso-2014-mb-architecture]]（MB043B 與命名規則）、[[s-aso-2016-dan-cell-type-rules]]、[[s-takemura-2017-alpha-lobe-connectome]]、[[s-aso-2023-upwind-neurons]]、[[s-yamada-2023-second-order-conditioning]]
