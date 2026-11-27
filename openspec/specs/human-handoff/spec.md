# human-handoff Specification

## Purpose

把需要人工權限或系統答不出的問題交給真人客服，並留下足以讓真人接手的紀錄，同時清楚告知使用者這是模擬轉接。

## Requirements

### Requirement: 建立模擬工單

路由為 `HANDOFF` 時，系統 SHALL 建立一張工單，編號格式為 `SIM-YYYYMMDD-NNNN`，內容包含原因代碼、`handoff_summary` 與當時檢索到的 chunk ID，並寫入工單儲存位置。狀態 MUST 為 `HANDOFF`。

#### Scenario: 訂單查詢轉接

- **WHEN** 使用者問「可以幫我查我的訂單到哪了嗎？」
- **THEN** 回覆「系統未串接訂單與物流資料，無法查詢個別訂單。」與工單編號，狀態為 `HANDOFF`

#### Scenario: 工單摘要長度

- **WHEN** 使用者的問題超過 60 字
- **THEN** `handoff_summary` 只保留遮蔽後問題的前 60 字

### Requirement: 揭露模擬轉接

每則轉接訊息 SHALL 包含「模擬轉接，未通知任何真人客服。」。系統 MUST NOT 宣稱已通知真人或已核准任何退款。

#### Scenario: 轉接訊息

- **WHEN** 系統建立任何一張工單
- **THEN** 回覆中出現「模擬轉接，未通知任何真人客服。」

### Requirement: 有依據的政策說明

系統 SHALL 只在轉接前政策說明的 `can_answer` 為 true 且通過依據檢查時，把說明放在轉接訊息前。檢查政策說明的數字時 MUST NOT 採計使用者問題中的數字。任何一步失敗時只捨棄說明，狀態 MUST 仍為 `HANDOFF`。

#### Scenario: 政策說明未通過依據檢查

- **WHEN** 轉接前的政策說明含有原文沒有的退款天數
- **THEN** 說明被捨棄，回覆只有轉接訊息與工單編號，狀態為 `HANDOFF`

### Requirement: 拒答後的轉人工迴圈

最新一則回覆不是轉接時，介面 SHALL 顯示「轉人工」按鈕。使用者在 `ABSTAIN` 之後按下按鈕，或輸入要求真人的文字時，原因 MUST 記為 `LOW_EVIDENCE_ESCALATION`；其他情況記為 `USER_REQUEST`。

#### Scenario: 拒答後轉人工

- **WHEN** 系統對「你們有賣能讓汽車飛起來的背包嗎？」回覆 `ABSTAIN`，使用者接著按「轉人工」
- **THEN** 系統建立原因為 `LOW_EVIDENCE_ESCALATION` 的工單，回覆「知識庫沒有這個問題的資料，需要人工客服協助。」

### Requirement: 揭露 AI 身分

介面的第一則訊息 SHALL 說明對方是 AI 客服，並告知隨時可以要求轉真人客服。

#### Scenario: 開啟對話

- **WHEN** 使用者開啟介面
- **THEN** 第一則訊息為「我是 ShopAssist 線上客服 AI。需要真人協助時，隨時輸入「轉真人客服」。」
