# conference-paper Specification

## Purpose

定義 ShopAssist IEEE 會議論文的交付條件，讓論文的格式、結構與每個數字都能被檢查，而不是只靠作者記憶。

## Requirements

### Requirement: IEEE 會議格式

論文 SHALL 使用 `IEEEtran` 文件類別的 `conference` 選項，以英文撰寫，雙欄排版。原始檔 MUST 能在 Overleaf 以 pdfLaTeX 編譯，沒有 LaTeX error，也沒有未定義的引用或參照。

#### Scenario: 在 Overleaf 編譯

- **WHEN** 在 Overleaf 以 pdfLaTeX 編譯 `paper/main.tex`
- **THEN** 產生 PDF，編譯紀錄沒有 error，也沒有 `undefined` 的引用或參照

#### Scenario: 不依賴中文字型

- **WHEN** 編譯環境沒有安裝任何 CJK 字型
- **THEN** 論文仍能編譯，中文例句以英文翻譯呈現並註明原文為繁體中文

### Requirement: 論文結構

論文 SHALL 依序包含 Abstract、Index Terms、Introduction、Related Work、System Design、Experimental Setup、Results、Discussion and Limitations、Conclusion 與 References。System Design MUST 包含以 ①–⑧ 編號的架構圖，以及有行號的 pseudocode。

#### Scenario: 架構圖對應八個元件

- **WHEN** 讀者查看架構圖
- **THEN** 圖中依序出現 User/Application Scenario 到 Output & Interaction 八個編號元件，正文逐一說明

### Requirement: 數字可追溯

論文中的每個實驗數字 SHALL 能在 ShopAssist 實驗報告或其分析檔中找到相同的值。論文 MUST NOT 呈現實驗報告沒有的結果。依賴 LLM 評審的指標 MUST 標示為次要指標，並說明人工驗證尚未完成。

#### Scenario: 主結果表

- **WHEN** 論文報告 C 的 unsafe-answer rate
- **THEN** 數值為 0.065 ± 0.032，與實驗報告的三次重複平均與標準差相同

#### Scenario: 評審指標

- **WHEN** 論文報告 truthfulness
- **THEN** 同一段落說明它依賴 LLM 評審，且人工抽查尚未完成

### Requirement: 有查核的引用

論文的引用 SHALL 只使用 ShopAssist 研究筆記中已查核出處的文獻，以 IEEE 數字格式呈現。AI 技術文獻與領域知識文獻 MUST 都有引用，領域知識至少包含台灣消費者保護法。

#### Scenario: 引用法律條文

- **WHEN** 論文提到七日解除權
- **THEN** 該句引用消費者保護法，書目附全國法規資料庫的網址

### Requirement: 單一來源

`paper/` SHALL 是論文的唯一來源。Overleaf 專案的內容 MUST 與 `paper/` 相同；在 Overleaf 上的修改 MUST 同步回 `paper/` 後再提交。

#### Scenario: 在 Overleaf 修改後

- **WHEN** 作者在 Overleaf 修正一個錯字
- **THEN** 作者下載原始檔覆蓋 `paper/` 並提交，repository 與 Overleaf 內容一致
