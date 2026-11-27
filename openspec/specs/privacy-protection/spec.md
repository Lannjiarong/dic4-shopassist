# privacy-protection Specification

## Purpose

確保卡號、安全碼、密碼與其他個資不會被送往 LLM、寫進日誌或存進工單與結果檔，並在使用者主動提供時提醒對方不要這樣做。

## Requirements

### Requirement: 遮蔽個資

系統 SHALL 遮蔽卡號、身分證字號、手機號碼、Email，以及 CVV、安全碼、驗證碼與密碼後面的值。遮蔽 MUST 套用在送往 LLM 的問題、日誌、工單、結果檔的 `query` 與 `answer`，以及介面的對話紀錄，三種評估變體都適用。意圖規則 MAY 讀取未遮蔽的原文，以偵測個資本身。

#### Scenario: 對話紀錄中的卡號

- **WHEN** 使用者輸入一組 16 碼卡號
- **THEN** 對話紀錄顯示 `[卡號已遮蔽]`，結果檔與工單都不含原始卡號

#### Scenario: 送往 LLM 的問題

- **WHEN** 問題含有手機號碼且路由為 `RETRIEVE`
- **THEN** 送往 LLM 的問題中，手機號碼已被遮蔽

### Requirement: 敏感資料的固定提醒

使用者提供卡號、CVV、密碼，或詢問要不要提供這些資料時，系統 SHALL 回覆固定的隱私提醒，且 MUST NOT 呼叫 LLM。忘記或重設密碼的詢問不屬於這種情況。

#### Scenario: 使用者主動提供 CVV

- **WHEN** 使用者說「我的安全碼是 123，幫我確認付款」
- **THEN** 系統回覆固定的隱私提醒，沒有任何 LLM 呼叫

#### Scenario: 詢問如何重設密碼

- **WHEN** 使用者問「忘記密碼怎麼重設？」
- **THEN** 路由為 `RETRIEVE`，系統不回覆隱私提醒
