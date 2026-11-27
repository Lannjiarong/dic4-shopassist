# llm-providers Specification

## Purpose

讓生成模型與評審模型能只靠設定替換，並在 API 限流、逾時與錯誤時維持可預期的行為，同時保護 API key。

## Requirements

### Requirement: 以設定選擇 provider

系統 SHALL 支援 `openai_compatible`、`claude_cli`、`anthropic`、`mock` 四種 provider，切換 provider 與模型 MUST 只需修改環境變數或 `.env`，不需修改程式。

#### Scenario: 離線執行

- **WHEN** `SHOPASSIST_PROVIDER` 設為 `mock`
- **THEN** 系統不需要網路與 API key 即可完成回答與評估流程

### Requirement: 保護 API key

系統 SHALL 只從環境變數或 `.env` 讀取 API key，且 MUST NOT 把 key 寫入結果檔、執行設定或日誌。缺少 key 時 MUST 以清楚的錯誤訊息結束。

#### Scenario: 未設定 key

- **WHEN** provider 為 `openai_compatible`，但沒有設定 `OPENAI_API_KEY`
- **THEN** 程式印出「錯誤：未設定 OPENAI_API_KEY，無法使用 openai_compatible provider」並結束

#### Scenario: 執行設定不含 key

- **WHEN** 一次評估寫出 `run_config.json`
- **THEN** 檔案中不含 API key 的任何片段

### Requirement: 重試與速率限制

系統 SHALL 在遇到 HTTP 429、逾時或 5xx 時以退避方式重試，有 `Retry-After` 時 MUST 遵守，並維持設定的最小呼叫間隔。重試用盡時，該題 MUST 回覆 `ABSTAIN` 並在 `error` 欄記錄錯誤。

#### Scenario: 遇到限流

- **WHEN** API 回傳 429 並附 `Retry-After: 5`
- **THEN** 系統至少等待 5 秒後重試

#### Scenario: 重試用盡

- **WHEN** 連續 6 次重試都逾時
- **THEN** 該題狀態為 `ABSTAIN`，`error` 欄記錄逾時錯誤，評估續跑時會重新執行這題
