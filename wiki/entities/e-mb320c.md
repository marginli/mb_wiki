---
title: MB320C 驅動品系（PPL1-γ1pedc，即 MB-MP1、PPL101）
created: 2026-12-10
updated: 2026-12-10
tags: [entity, active, cross-domain]
confidence: high
---

# MB320C 驅動品系（PPL1-γ1pedc，即 MB-MP1、PPL101）

**本頁用語**（每頁可單獨查閱，故重複列出）：

- **蕈狀體（mushroom body, MB）**：果蠅腦中把氣味與好壞經驗連起來的構造；葉沿長度切成一格一格的「區室」。見 [[e-mushroom-body]]、[[c-mb-compartment]]。
- **DAN（多巴胺神經元，dopaminergic neuron）**：把多巴胺送進某一格區室、改寫該格 KC→MBON 突觸強度的細胞。見 [[e-dopaminergic-neuron]]。
- **PPL1-γ1pedc ／ MB-MP1 ／ PPL101**：本品系標到的那一型 DAN，每半腦 1–2 顆，支配 γ 葉最靠近根部的 γ1 與 pedc 兩格。三個名字指同一型細胞：「MB-MP1」是 Aso 2014a 以前的舊名，「PPL101」是 [[s-wang-2026-hunger-aggression-mbon11]] 用的編號。見 [[e-ppl1-gamma1pedc]]。
- **split-GAL4**：把 GAL4 拆成 AD 與 DBD 兩半，兩半都在的細胞才表現外加基因。見 [[e-split-gal4]]。
- **`ple`（pale）**：編碼酪胺酸羥化酶（TH）的基因，多巴胺合成的限速酵素。本品系的 AD 由它的調控序列驅動，而不是由一段編號式的增強子片段。見 [[e-th-gal4]]。
- **標記**：※ 推論＝本庫推得、原文沒明說；？待查＝要靠其他資料確認。

## 是什麼

**MB320C 是只標到 PPL1-γ1pedc 這一型的 split-GAL4，也是本庫被引用次數最多的 DAN 驅動品系。** BDSC 編號 **#68253**（依 [[s-charonitakis-2026-dishabituation-circuit]] 方法節）。建構為 **AD `ple`（即 TH 基因的調控序列）／ DBD `R22B12`**；[[s-wang-2026-hunger-aggression-mbon11]] 的補充表 S1 印出含插入位點的完整基因型：**`ple-AD @attP40, R22B12-DBD @attP2`**，與 [[e-ppl1-gamma1pedc]] 既有的紀錄（`TH-p65ADZp／22B12-ZpGAL4DBD`）是同一條品系的兩種寫法。

**本庫為什麼需要這一頁：八篇來源用過它，而它在本庫扮演的是「一顆細胞的因果操作」這個標準。**（查法：`grep -rln "MB320C" wiki/sources/`；2026-12-10 命中八檔，其中 [[s-gkanias-2022-incentive-circuit]] 只在附錄對照表引用它、沒有做實驗。）

**它為什麼這麼重要：γ1pedc 這一格是本庫最被徹底研究的一格，而「只動一顆細胞」幾乎都靠這條品系。** γ1 格裡除了 PPL1-γ1pedc 之外還有一型 PPL1-γ1（Aso 2014a 表 1 列出，沒有專屬品系），所以 [[e-th-gal4]] 或 `c061-GAL4;MBGAL80` 這類較寬的品系會同時動到兩型。**MB320C 是本庫唯一能把操作限制在 PPL1-γ1pedc 的工具。** 反過來說，凡是用較寬品系得到的 γ1 結果，專一性都沒有被檢驗過（見 [[e-ppl1-gamma1pedc]]）。

**一個新發現的陷阱：MB320C 與 [[e-mb438b]] 共用同一個 DBD。** 兩條品系的 DBD 都是 `R22B12-DBD @attP2`，只有 AD 不同（`ple-AD` 對 `R30E11-AD`，兩者都在 attP40）。※ 推論：這表示「用 MB320C 與 MB438B 兩條都看到效果」在排除脫靶上的力道有限——兩條品系的交集是由同一段 DBD 定義的。**本庫未見任何來源討論這一點**，而 [[s-wang-2026-hunger-aggression-mbon11]] 正是把這兩條（加 [[e-mb502b]]）並列為三條獨立的確認品系。

## 庫內誰用了它

| 來源 | 效應子與操作 | 得到什麼 |
|---|---|---|
| [[s-aso-2014-mbon-valence]] | 與 `R12G04-LexA` 雙色標記（圖 6K）。**MB320C 不在該篇表 2 的 31 條之內** | PPL1-γ1pedc 的末梢與 MBON-γ1pedc>α/β 的樹突在 γ1 與 pedc 精確重疊——**這一型 DAN 與 MBON 共用一格的直接證據** |
| [[s-hige-2015-heterosynaptic-plasticity]] | 驅動 `CsChrimson`，氣味配光，同時對 MBON-γ1pedc 做活體全細胞記錄 | 正向配對使 CS+ 的放電降 **80% ± 5.7%**、電荷降 **90% ± 3.7%**（1 s 氣味、1 ms × 4 的光脈衝，n ＝ 7）；逆向配對無效。行為上以光代替電擊能學會迴避並類化到相似氣味 |
| [[s-aso-2016-dan-cell-type-rules]] | 驅動 `CsChrimson`，十個時間差的行為掃描與多種更新協定 | 光在氣味開始後 0–20 s → 嫌惡（PI 最低約 −0.45）；提早 20–60 s → 喜好（約 +0.15）。**學得快、記得短**：即時約 0.6、1 日約 0.18、4 日約 0.05（※ 從圖判讀）；未配對的 DAN 活化削弱記憶最多 |
| [[s-aso-2019-nitric-oxide-cotransmitter]] | 驅動 `CsChrimson`（圖 6D）；另在它裡面以 RNAi 壓低一氧化氮合成酶（NOS） | 它表現 **NOS1（22 TPM，受檢細胞型中最高）**；一氧化氮是它的共傳遞物質。⚠️ 該篇圖 6 的其他格用 `VT045661-LexA`，兩套工具的表現量沒有比較 |
| [[s-ullah-2025-contradictory-memory]] | 驅動 `shibire^ts^` 或 `TrpA1`，在牴觸訓練後 20 分鐘開始操作 3 小時 | **方向不對稱：拉得低、拉不高。** 抑制它 3 小時使 24 小時記憶更趨近（*P* ＝ 0.034、0.020、0.029）；活化它則無效 |
| [[s-charonitakis-2026-dishabituation-circuit]] | `MB320C>ChR2-XXL`，在對 OCT 習慣化的果蠅身上以三種光強度活化，取代去習慣化刺激（圖 7D–7F） | **只部分恢復躲避**（與習慣化組有差、與天真組也有差）；另有一格證明它會讓天真果蠅的躲避變弱。BDSC **#68253** |
| [[s-gkanias-2022-incentive-circuit]] | 不做實驗，只在附錄對照表引用 | 把模型的 d_av 放電單元對應到這一型 |
| [[s-wang-2026-hunger-aggression-mbon11]] | 驅動 `GtACR1` 抑制（圖 3d，與 [[e-mb502b]]、[[e-mb438b]] 並列的三驅動品系矩陣） | 抑制它 → 食物圓室裡撲擊頻率比值**上升**（三條品系的 *P* 介於 1.40 × 10⁻⁴ 與 2.77 × 10⁻⁶）。**這是本庫第一筆以這條品系操作「攻擊」這個讀數的紀錄**；該篇另外量到它的鈣與多巴胺釋放都是「吃飽高、飢餓低」 |

## 引用時的陷阱

1. **它與 [[e-mb438b]] 共用同一個 DBD**，所以兩條品系不是互相獨立的確認（見「是什麼」）。
2. **操作的時間窗決定問的是什麼問題。** [[s-hige-2015-heterosynaptic-plasticity]] 與 [[s-aso-2016-dan-cell-type-rules]] 在訓練期間給光（寫入記憶）；[[s-ullah-2025-contradictory-memory]] 在訓練後 20 分鐘才開始操作 3 小時（鞏固／更新）；[[s-wang-2026-hunger-aggression-mbon11]] 在行為進行中抑制（即時調節）。**三者不可互相換算**（見 [[c-acquisition-vs-retrieval]]）。
3. **效應子換了，結論的方向可能跟著換。** 同一條品系在 [[s-ullah-2025-contradictory-memory]] 身上出現「抑制有效、活化無效」的不對稱；在 [[s-charonitakis-2026-dishabituation-circuit]] 身上活化只能部分恢復躲避。引用「活化 PPL1-γ1pedc 造成 X」時要寫明效應子與光強度。
4. **它操作的是 2–4 顆細胞。** PPL1-γ1pedc 每半腦 1–2 顆（[[s-aso-2014-mb-architecture]]），驅動品系不分左右。
5. **「只標這一型」是依 Aso 2014a／2016 的報告，本庫沒有獨立的影像核實。** 八篇來源沒有一篇重新檢查過它的表現範圍。

## 相關

- 細胞：[[e-ppl1-gamma1pedc]]（本品系標到的那一型）、[[e-mbon-gamma1pedc]]（同格的 MBON）、[[e-dopaminergic-neuron]]
- 同一型的其他品系：[[e-mb438b]]、[[e-th-gal4]]（較寬，會同時標到 PPL1-γ1）
- 其他 PPL1 品系：[[e-mb504b]]（四型）、[[e-mb502b]]、[[e-mb058b]]、[[e-mb099c]]
- 工具：[[e-split-gal4]]、[[e-cschrimson]]、[[e-gtacr1]]、[[e-shibire-ts]]、[[e-dtrpa1]]、[[e-chr2-xxl]]
- 概念：[[c-mb-compartment]]、[[c-cs-us-timing]]、[[c-acquisition-vs-retrieval]]、[[c-kc-mbon-plasticity]]
- 主題：[[t-dopamine-to-plasticity]]、[[t-timing-rules]]、[[t-mbon-dan-feedback]]
- 來源：見上表
- 待開頁面：`e-vt045661-lexa`、`e-r12g04-lexa`
