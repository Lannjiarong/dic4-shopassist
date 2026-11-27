# Tasks

## 1. 對照實作

- [x] 1.1 對照 `src/shopassist/ingest.py` 與 `DESIGN.md` 的知識庫規則，確認 `knowledge-ingestion` 的 frontmatter 欄位、chunk ID 格式與指紋 `1b2026953e2611d6` 一致
- [x] 1.2 對照 `retrieval.py` 與 Algorithm 3，確認 `hybrid-retrieval` 的三種模式、RRF `k` 60、Top-k 5 與 BM25 降級行為一致
- [x] 1.3 對照 `intent.py` 的 `RULES`，確認 `intent-routing` 每個情境的例句會命中對應規則，包括「真人客服幾點上班」被 `none_of` 排除
- [x] 1.4 對照 `gate.py` 的 `GateThresholds` 與 `evaluate_sufficiency`，確認 `evidence-gating` 的門檻與缺少 meta 時的預設行為一致
- [x] 1.5 對照 `generation.py` 與 `grounding.py`，確認全形替換、`<<ANSWER_META>>` 解析規則與中文數字正規化一致
- [x] 1.6 對照 `handoff.py`、`messages.py` 與 `privacy.py`，確認工單格式、模擬轉接聲明與遮蔽樣式一致
- [x] 1.7 對照 `providers/` 與 `evaluation.py`，確認 provider 清單、重試行為、評審與生成模型不同的檢查與續跑規則一致

## 2. 對照測試

- [x] 2.1 確認 design.md 對照表列出的每個測試檔都存在於 ShopAssist 專案的 `tests/`
- [x] 2.2 確認 `DESIGN.md` 記錄的測試結果為 `183 passed, 1 skipped`，略過的是需要真實 LLM 的 `tests/test_live.py`

## 3. 驗證規格

- [x] 3.1 執行 `openspec validate document-shopassist-baseline --strict` 並確認沒有錯誤

## Workflow follow-up

- Archive 這個 change，讓十個 capability 進入 `openspec/specs/`。
