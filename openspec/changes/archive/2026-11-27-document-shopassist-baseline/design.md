# Design

## Context

ShopAssist 的需求原本記在 `DESIGN.md` 的 FR 與 NFR 表格，欄位與列舉的唯一定義在 `docs/CONTRACTS.md`。程式位於 ShopAssist 專案的 `src/shopassist/`，不在這個 repository 裡。這份基線只把既有行為搬進 OpenSpec，不改變任何行為，動機見 proposal.md 的 Why。

## Goals / Non-Goals

**Goals:**

- 每條 FR 與 NFR 都落在一個 capability 中，並有可驗證的 WHEN/THEN 情境。
- 情境中的例句、門檻與訊息文字都取自實作與正式實驗，可以逐條對照。

**Non-Goals:**

- 不描述類別、函式或函式庫的內部結構，那些留在 `DESIGN.md`。
- 不記錄實驗結果數字，結果屬於論文與實驗報告，不是系統行為。

## Decisions

**依架構的 ①–⑧ 元件劃分 capability，而不是依原始碼檔案。** 一個元件可能橫跨多個檔案，例如轉接同時用到意圖規則、工單儲存與介面按鈕。依行為劃分讓之後的 change 只需修改一個 capability。另一個選項是一個檔案一個 spec，但 `agent.py` 會變成無所不包的 spec，違反「避免 catch-all capability」的原則。

| Capability | 架構元件 | 對應需求 | 主要測試 |
| :--- | :--- | :--- | :--- |
| `knowledge-ingestion` | ④ | FR-01 | `tests/test_ingest.py` |
| `hybrid-retrieval` | ④ | FR-02、NFR-09 | `tests/test_retrieval.py` |
| `intent-routing` | ② | FR-03、FR-09 | `tests/test_intent.py` |
| `evidence-gating` | ⑤ | FR-04、FR-06 | `tests/test_gate.py` |
| `grounded-generation` | ⑥ | FR-05、NFR-03、NFR-06 | `tests/test_generation.py`、`tests/test_injection.py` |
| `grounding-verification` | ⑦ | FR-07 | `tests/test_grounding.py` |
| `human-handoff` | ⑧ | FR-08、FR-11、NFR-05、NFR-12 | `tests/test_handoff.py` |
| `privacy-protection` | ② | FR-10、NFR-04 | `tests/test_agent.py` |
| `llm-providers` | ⑥ | NFR-01、NFR-02、NFR-08 | `tests/test_providers.py` |
| `evaluation-harness` | 評估 | FR-13、FR-14、FR-15、NFR-07、NFR-10、NFR-13 | `tests/test_evaluation.py` |

FR-12 是介面顯示，沒有自動化測試，相關行為併入 `human-handoff` 與 `evidence-gating` 的情境。

**門檻寫進 spec。** 分數閘門的 0.60、0.55、0.4 是外部可觀察的行為，改變門檻會改變哪些問題被拒答，因此屬於 spec。檢索的 RRF 常數與 Top-k 也一樣。

## Risks / Trade-offs

- [基線與程式不同步] 之後修改程式卻沒有更新 spec → 每個行為改動都以 OpenSpec change 提出，archive 時同步 spec。
- [門檻依同一份 78 題調整] spec 記錄的是目前的門檻，不代表最佳值 → 論文的限制一節說明這點，未來另建 held-out 題組時以 MODIFIED 更新門檻。
