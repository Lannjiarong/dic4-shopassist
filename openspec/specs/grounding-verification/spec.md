# grounding-verification Specification

## Purpose

在回答送出前以程式檢查引用與數字是否真的有依據，因為有引用不等於有依據，而政策題的錯誤多半出在數字與期限。

## Requirements

### Requirement: 引用有效性

系統 SHALL 在回答以 `ANSWERED` 送出前確認至少有一個引用，且每個引用都屬於本次檢索的 Top-k。任一條件不成立時 MUST 改回覆固定拒答，狀態為 `ABSTAIN`。

#### Scenario: 沒有引用

- **WHEN** 生成模型的回答沒有任何 `[chunk_id]`，`citations` 也是空的
- **THEN** 狀態為 `ABSTAIN`

#### Scenario: 引用不在檢索結果中

- **WHEN** 回答引用了 `shipping_policy#s03`，但本次 Top-k 不含這個 chunk
- **THEN** 狀態為 `ABSTAIN`，失敗原因記錄無效的引用

### Requirement: 數字支持性

系統 SHALL 擷取回答中的數字、金額、天數與百分比，每個數字 MUST 出現在被引用的 chunk 或使用者問題中。中文數字與阿拉伯數字 MUST 視為相同，例如「七日」與「7 日」。有不被支持的數字時，狀態 MUST 為 `ABSTAIN`，並記錄這些數字。

#### Scenario: 中文數字對應阿拉伯數字

- **WHEN** 回答寫「收到商品後 7 日內可退貨」，被引用的 chunk 寫「七日」
- **THEN** 數字檢查通過

#### Scenario: 模型自行推算的數字

- **WHEN** 回答把「1 到 2 個工作日」與「3 個工作日」相加寫成「4 到 5 個工作日」，原文沒有 4 與 5
- **THEN** 狀態為 `ABSTAIN`，判定紀錄為 `unsupported numbers: 4,5`

### Requirement: 選用的 LLM 支持性檢查

系統 SHALL 提供預設關閉的 LLM 支持性檢查。開啟時由評審模型判斷每項陳述是否由被引用的 chunk 支持，判定不支持時狀態 MUST 為 `ABSTAIN`。

#### Scenario: 預設不呼叫評審模型

- **WHEN** 使用預設設定回答一個問題
- **THEN** 依據檢查只執行引用與數字檢查，不額外呼叫 LLM
