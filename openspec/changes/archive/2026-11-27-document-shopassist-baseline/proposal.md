# Proposal

## Why

ShopAssist 已完成實作與正式實驗，但需求散在 `DESIGN.md` 的 FR 與 NFR 表格裡，沒有一份可驗證、可追蹤變更的行為規格。這個 change 把現有行為整理成 OpenSpec 基線，之後的論文與功能改動都以 delta 的形式疊加在上面。

## What Changes

- 以 OpenSpec 格式記錄 ShopAssist 目前已實作的行為，不修改任何程式。
- 每條需求對應 `DESIGN.md` 的 FR-01 到 FR-15 與 NFR-01 到 NFR-13，並附 WHEN/THEN 情境。
- 門檻、原因代碼與狀態值採用正式實驗使用的設定，例如分數閘門 `dense_strong` 0.60、`dense_min` 0.55、`coverage_min` 0.4。

## Capabilities

### New Capabilities

- `knowledge-ingestion`：載入 Markdown 知識庫、驗證 frontmatter、切成 section-level chunk 並計算版本指紋。
- `hybrid-retrieval`：BM25 與 dense embedding 雙路檢索，以 RRF 融合 Top-k，並回報各分項分數與詞彙覆蓋率。
- `intent-routing`：在檢索之前以規則表把問題分成 SENSITIVE、REFUSE、HANDOFF、CLARIFY、RETRIEVE。
- `evidence-gating`：生成前的分數閘門與生成後的充分性閘門。
- `grounded-generation`：以標示為資料的證據區塊組成 prompt，要求逐句引用並輸出結構化的 `<<ANSWER_META>>`。
- `grounding-verification`：檢查引用屬於本次檢索結果，回答中的數字出現在被引用的 chunk。
- `human-handoff`：建立模擬工單、附原因代碼與有依據的政策說明，並提供拒答後的「轉人工」迴圈。
- `privacy-protection`：在個資送往 LLM、日誌、工單與結果檔之前遮蔽，並對敏感資料回覆固定提醒。
- `llm-providers`：可只靠設定切換的 LLM provider、API key 管理、重試與速率限制。
- `evaluation-harness`：A、B、C 三種變體、消融開關、指標計算、LLM-as-a-judge、重複執行與續跑。

### Modified Capabilities

無。這是第一份基線，`openspec/specs/` 目前沒有任何規格。

## Impact

- 只新增 `openspec/` 下的文件，ShopAssist 程式、資料與實驗結果都不變。
- 之後的 change，例如 IEEE 會議論文與語意支持性檢查，會以 MODIFIED 或 ADDED 疊加在這份基線上。
