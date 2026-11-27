# evidence-gating Specification

## Purpose

用兩道程式判定的閘門決定證據是否足以回答：生成前擋下明顯不相關的問題並省下 LLM 呼叫，生成後擋下主題相關但缺少細節的問題。

## Requirements

### Requirement: 生成前的分數閘門

系統 SHALL 在呼叫 LLM 之前依檢索訊號判定是否通過。依序套用下列條件，未通過時 MUST 回覆 `ABSTAIN` 且不呼叫 LLM：

| 條件 | 結果 |
| :--- | :--- |
| 沒有檢索結果 | 不通過 |
| `dense_top` ≥ `dense_strong`，預設 0.60 | 通過 |
| `dense_min` ≤ `dense_top` < `dense_strong`，且 `coverage` ≥ `coverage_min`，預設 0.55 與 0.4 | 通過 |
| `bm25` 模式沒有 dense 分數：`bm25_hits` ≥ 1 且 `coverage` ≥ 0.4 | 通過 |
| 其他 | 不通過 |

#### Scenario: 相似度中等但詞彙覆蓋足夠

- **WHEN** 問題「七日猶豫期是從哪一天開始算？」的 `dense_top` 為 0.572、`coverage` 為 0.83
- **THEN** 分數閘門通過，系統呼叫 LLM

#### Scenario: 知識庫外的問題

- **WHEN** 使用者問「你們有賣能讓汽車飛起來的背包嗎？」，`dense_top` 為 0.485
- **THEN** 狀態為 `ABSTAIN`，判定紀錄為 `GATE:ABSTAIN dense_top=0.485<0.55`，沒有任何 LLM 呼叫

### Requirement: 生成後的充分性閘門

系統 SHALL 讀取生成模型在結構化輸出中回報的 `can_answer`。`can_answer` 為 false 時 MUST 回覆 `ABSTAIN`。結構化輸出缺少或無法解析時，預設 MUST 回覆 `ABSTAIN`；設定可改為繼續進行依據檢查。

#### Scenario: 模型回報資料不足

- **WHEN** 分數閘門通過，但生成模型輸出 `can_answer` 為 false
- **THEN** 狀態為 `ABSTAIN`，即使回答文字看起來像一個答案

#### Scenario: 缺少結構化輸出

- **WHEN** 生成模型的回覆沒有 `<<ANSWER_META>>` 行
- **THEN** 狀態為 `ABSTAIN`

### Requirement: 閘門判定可追溯

系統 SHALL 在每筆結果記錄閘門判定字串與訊號 `dense_top`、`dense_margin`、`bm25_top`、`bm25_hits`、`coverage`，並提供兩道閘門各自關閉的設定。

#### Scenario: 檢視判定紀錄

- **WHEN** 介面顯示一則 `ABSTAIN` 回覆
- **THEN** 「為什麼這樣回答」列出觸發拒答的閘門與門檻比較
