# Design

## Context

論文的素材都已存在於 ShopAssist 專案：系統設計在 `DESIGN.md`，實驗數字在 `docs/EXPERIMENT_REPORT.md` 與 `results/analysis/`，77 筆已查核的文獻在 `docs/research/`。限制有兩個：實驗圖表的標籤是中文，無法直接放進英文論文；本機沒有 LaTeX，只能在 Overleaf 編譯。動機見 proposal.md。

## Goals / Non-Goals

**Goals:**

- 一份約六到七頁、可在 Overleaf 直接編譯的會議論文草稿。
- 所有圖表在 LaTeX 內產生，不依賴外部圖檔。

**Non-Goals:**

- 不新增實驗，也不重新計算任何指標。
- 不處理投稿系統的格式檢查，例如 IEEE PDF eXpress，那是定稿後的工作。

## Decisions

**以 pgfplots 與 TikZ 重畫圖表，而不是放入 PNG。** 原始圖檔的軸標題與圖例是中文。重新以 Python 產生英文圖檔也可行，但需要可用的 Python 環境與字型，而且圖檔與數字會分成兩處維護。pgfplots 把數字直接寫在 `.tex` 中，數字追溯時只需看一個檔案。

**以 BibTeX 加 `IEEEtran.bst` 管理書目。** 書目與正文分開，Overleaf 預設的 latexmk 會自動執行 BibTeX。手寫 `thebibliography` 也能編譯，但無法自動依引用順序編號。

**以 `algorithm` 與 `algpseudocode` 寫 pseudocode。** 這組套件預設提供行號，符合作業要求的「有行號的 pseudocode」。

**以 MCP 瀏覽器自動化建立 Overleaf 專案。** 免費帳號不能從 GitHub 匯入，因此把 `paper/` 打包成 zip，透過 Chrome DevTools MCP 在 Overleaf 選擇 Upload Project 上傳，再讀取編譯紀錄確認沒有錯誤。之後的修正一律先改 `paper/`，再以 Upload 覆蓋 Overleaf 上的同名檔案，使 `paper/` 維持唯一來源。

**中文例句改以英文翻譯呈現。** 加入 CJK 套件需要 XeLaTeX 或額外字型，增加編譯失敗的機會；例句的語意不受翻譯影響，因此在表格註明原文為繁體中文即可。

## Risks / Trade-offs

- [頁數超過六頁] 內容涵蓋消融、錯誤分析與評審可靠度 → 草稿允許超出，定稿時把逐題失敗表移到補充材料。
- [手寫數字出錯] pgfplots 與表格的數字是人工輸入 → tasks 中逐表對照實驗報告。
- [作者資訊] 草稿沒有作者姓名與 email → 以佔位文字標示，提交前由作者填寫。
