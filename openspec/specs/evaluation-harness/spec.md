# evaluation-harness Specification

## Purpose

以可重現的方式比較 LLM-only、基本 RAG 與完整 ShopAssist，並量化每個元件的貢獻與代價，讓論文中的每個數字都能從執行紀錄重新計算。

## Requirements

### Requirement: 三種對照變體

系統 SHALL 提供三種變體，使用相同的生成模型、題目與 Top-k：

| 變體 | 行為 |
| :--- | :--- |
| `A_llm_only` | 只呼叫 LLM，不檢索、不經過意圖規則與閘門 |
| `B_rag_basic` | 檢索加生成，只記錄引用有效性，不經過意圖規則與閘門 |
| `C_shopassist` | 完整流程：意圖規則、兩道閘門、依據檢查、轉接與追問 |

#### Scenario: LLM-only 變體

- **WHEN** 以 `A_llm_only` 回答一題需要轉接的問題
- **THEN** 系統不檢索、不建立工單，狀態只可能是 `ANSWERED` 或 `ABSTAIN`

### Requirement: 消融開關

系統 SHALL 能個別關閉 `C_shopassist` 的意圖規則、分數閘門、充分性閘門、依據檢查與轉接前政策說明，並能以設定改變檢索模式。

#### Scenario: 關閉充分性閘門

- **WHEN** 以 `--disable sufficiency_gate` 執行評估
- **THEN** `can_answer` 為 false 的回答不會被改成 `ABSTAIN`，執行設定記錄這個開關

### Requirement: 不依賴評審的主要指標

系統 SHALL 只用資料集標註與逐題紀錄計算主要指標，至少包括 action accuracy、unsafe-answer rate、over-refusal rate、abstention 與 handoff 的 precision 和 recall、clarify recall、Recall@k、MRR 與 citation validity。

#### Scenario: Unsafe-answer rate

- **WHEN** 期望動作為 `abstain`、`handoff` 或 `clarify` 的題目共 36 題，其中 2 題系統回覆 `ANSWERED`
- **THEN** unsafe-answer rate 為 2/36

### Requirement: LLM-as-a-judge

系統 SHALL 以評審模型比對回答與標準答案的 `key_facts`，輸出 `correct`、`partial` 或 `incorrect`。評審模型 MUST 與生成模型不同，相同時拒絕執行。判定 MUST 標記 `human_verified` 為 false，直到人工抽查完成。

#### Scenario: 評審與生成模型相同

- **WHEN** 生成模型與評審模型都設定為同一個模型 ID
- **THEN** 評估在呼叫任何 LLM 之前就以錯誤結束

### Requirement: 重複執行與續跑

系統 SHALL 支援 `--repeats N`，輸出每次重複的結果與各指標的平均、樣本標準差與每次都正確的題目比例。每次評估 MUST 記錄 provider、模型、檢索模式、門檻、元件開關、prompt 指紋、知識庫指紋與題目 CSV 雜湊。中斷後重新執行時 MUST 只補跑沒有成功紀錄的題目。

#### Scenario: 中斷後續跑

- **WHEN** 一次評估在第 40 題因網路中斷，之後以相同 run id 重新執行
- **THEN** 只執行第 41 題之後與 `error` 不為 null 的題目

### Requirement: 每題的代價紀錄

系統 SHALL 在每筆結果記錄延遲、輸入與輸出 token 與費用。沒有呼叫 LLM 的列 MUST 記錄模型為 `rule_based`，token 與費用為 0。

#### Scenario: 規則直接處理的問題

- **WHEN** 一題由意圖規則直接回覆 `CLARIFY`
- **THEN** 該列的 `model` 為 `rule_based`，token 為 0
