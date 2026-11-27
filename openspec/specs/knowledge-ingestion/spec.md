# knowledge-ingestion Specification

## Purpose

把商店說明中心的 Markdown 文件載入成可檢索、可引用、有版本指紋的 chunk，讓每個回答都能指回一個固定的段落。

## Requirements

### Requirement: 驗證知識庫文件

系統 SHALL 在載入每份知識庫文件時檢查 YAML frontmatter，必填欄位為 `doc_id`、`title`、`category`、`version`、`updated_at`。`doc_id` MUST 等於檔名去掉 `.md`，`category` MUST 是 `returns`、`shipping`、`payment`、`product`、`account`、`support` 之一。

#### Scenario: 缺少必填欄位

- **WHEN** 一份文件的 frontmatter 沒有 `version`
- **THEN** 載入失敗並指出是哪一份文件、缺少哪個欄位

#### Scenario: 類別不在允許清單

- **WHEN** 一份文件的 `category` 是 `marketing`
- **THEN** 載入失敗，不會產生任何 chunk

### Requirement: 以二級標題切分 chunk

系統 SHALL 把每個 `##` 區段切成一個 chunk，`###` 併入上層區段，第一個 `##` 之前的文字不建立索引。每個 chunk 的 ID MUST 是 `{doc_id}#s{NN}`，NN 是該 `##` 在文件中出現順序的兩位數。

#### Scenario: 產生穩定的 chunk ID

- **WHEN** `returns_policy.md` 的第七個 `##` 區段是「退款時程」
- **THEN** 該區段的 chunk ID 是 `returns_policy#s07`

#### Scenario: 三級標題不另外切分

- **WHEN** 一個 `##` 區段底下有兩個 `###` 小節
- **THEN** 兩個小節的內容都屬於同一個 chunk

### Requirement: 計算知識庫指紋

系統 SHALL 以每個 chunk 的 ID、文件版本與正文計算 SHA-256，取前 16 碼作為 `kb_fingerprint`，並寫入每次評估的執行設定。

#### Scenario: 內容改動使指紋改變

- **WHEN** 任何一個 chunk 的正文被修改
- **THEN** 重新載入後的 `kb_fingerprint` 與修改前不同

#### Scenario: 正式實驗的知識庫

- **WHEN** 載入正式實驗使用的 7 份文件
- **THEN** 產生 47 個 chunk，`kb_fingerprint` 為 `1b2026953e2611d6`
