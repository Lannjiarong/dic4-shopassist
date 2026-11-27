# Tasks

## 1. 撰寫原始檔

- [x] 1.1 建立 `paper/main.tex`，使用 `\documentclass[conference]{IEEEtran}`，並確認只用 Overleaf TeX Live 內建的套件
- [x] 1.2 撰寫 Abstract 與 Introduction，研究問題與貢獻和 `DESIGN.md` 一致
- [x] 1.3 撰寫 Related Work，AI 技術與領域知識各占約一半，每段結尾指出與 ShopAssist 的差異
- [x] 1.4 撰寫 System Design：TikZ 架構圖標出 ①–⑧，Algorithm 1 有行號，消保法對照表列出知識庫區段
- [x] 1.5 撰寫 Experimental Setup：資料集組成、三個變體、模型、指標定義與統計方法
- [x] 1.6 撰寫 Results：主結果表、pgfplots 長條圖、bootstrap 區間表、分類別表、消融表、錯誤分析與評審可靠度
- [x] 1.7 撰寫 Discussion and Limitations 與 Conclusion
- [x] 1.8 建立 `paper/references.bib`，只收錄 `docs/research/reference_map.md` 中的文獻，並確認每個 `\cite` 都有對應條目

## 2. 數字對照

- [x] 2.1 逐格對照主結果表、代價與 bootstrap 區間表和 `docs/EXPERIMENT_REPORT.md`，確認數值一致
- [x] 2.2 逐格對照分類別表、消融表與 confusion matrix，確認數值一致
- [x] 2.3 確認正文與摘要提到的每個數字都出現在實驗報告中

## 3. Overleaf

- [x] 3.1 把 `paper/` 打包成 zip，透過 Chrome DevTools MCP 在 Overleaf 以 Upload Project 建立專案，並確認專案檔案列表與 `paper/` 相同
- [x] 3.2 在 Overleaf 編譯，確認紀錄沒有 error 與 undefined reference，修正後同步回 `paper/`
- [x] 3.3 下載編譯後的 PDF 存成 `paper/main.pdf`，確認頁面為雙欄 IEEE 格式

## Workflow follow-up

- 作者填寫姓名、系所與 email 後重新編譯。
- 論文完成後 archive 這個 change，讓 `conference-paper` 進入 `openspec/specs/`。
