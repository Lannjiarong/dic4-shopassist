# hybrid-retrieval Specification

## Purpose

為每個問題取回最相關的 Top-k 知識庫段落，並保留足以判斷證據強弱的分項分數，供證據閘門與實驗分析使用。

## Requirements

### Requirement: 三種檢索模式

系統 SHALL 支援 `hybrid`、`bm25`、`dense` 三種檢索模式，預設為 `hybrid`。`hybrid` 模式 MUST 以 Reciprocal Rank Fusion 融合 BM25 與 dense 兩份排名，常數 `k` 預設 60，Top-k 預設 5。

#### Scenario: 混合檢索

- **WHEN** 模式為 `hybrid`，使用者問「退貨期限是幾天？」
- **THEN** 回傳最多 5 個 chunk，依融合分數排序，每個 chunk 帶有融合分數、BM25 分數、dense 分數與名次

#### Scenario: 只用 BM25

- **WHEN** 模式為 `bm25`，問題的詞彙沒有命中任何 chunk
- **THEN** 回傳空的檢索結果

### Requirement: 回報證據訊號

系統 SHALL 在每次檢索回傳 `coverage` 與 `bm25_hits`。`coverage` 是問題的非停用詞中出現在 Top-k 文字裡的比例；問題沒有非停用詞時 MUST 為 0。

#### Scenario: 詞彙覆蓋率

- **WHEN** 問題有 6 個非停用詞，其中 5 個出現在 Top-k 的文字中
- **THEN** `coverage` 約為 0.83

### Requirement: Embedding 失敗時降級

系統 SHALL 在 embedding model 無法下載或載入時改用 `bm25` 模式繼續服務，並 MUST 在每筆結果記錄實際使用的模式與降級原因。

#### Scenario: 離線環境

- **WHEN** 設定為 `hybrid`，但 embedding model 無法下載
- **THEN** 系統以 `bm25` 模式回應，結果列的 `retriever_mode` 為 `bm25`

### Requirement: 檢索結果可重現

系統 SHALL 對相同的知識庫、問題與設定回傳相同的 Top-k 與分數。

#### Scenario: 重複執行

- **WHEN** 同一題在三次重複實驗中各檢索一次
- **THEN** 三次取回的 chunk 與順序完全相同
