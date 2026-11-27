# Proposal

## Why

ShopAssist 的設計與實驗結果目前只有繁體中文的專案文件，無法投稿或在研討會發表。DIC4 要求以 IEEE 會議格式在 Overleaf 完成論文草稿，因此需要一份英文、可編譯、數字可追溯的論文，並明確定義它必須滿足哪些條件。

## What Changes

- 新增 `paper/`：IEEE 會議格式的 LaTeX 原始檔與 BibTeX 書目。
- 論文內容取自 ShopAssist 的 `DESIGN.md`、實驗報告與研究筆記，不新增任何實驗。
- 以 MCP 瀏覽器自動化在 Overleaf 建立同名專案並編譯，`paper/` 是唯一來源。

## Capabilities

### New Capabilities

- `conference-paper`：ShopAssist 的 IEEE 會議論文必須滿足的格式、結構、數字追溯與引用規則。

### Modified Capabilities

無。論文不改變 ShopAssist 的任何系統行為。

## Impact

- 新增 `paper/main.tex` 與 `paper/references.bib`。
- 新增一個 Overleaf 專案，內容與 `paper/` 相同。
- 不影響 ShopAssist 程式、資料與實驗結果。
