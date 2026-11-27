# DIC4：ShopAssist 的 IEEE 會議論文與 OpenSpec 規格

這個 repository 收錄兩項交付物：以 MCP 瀏覽器自動化在 Overleaf 撰寫的 IEEE 會議論文草稿，以及用 OpenSpec 維護的 ShopAssist 系統規格。

## Quick Reference

| 要找 | 位置 |
| :--- | :--- |
| 論文原始檔 | [paper/main.tex](paper/main.tex)、[paper/references.bib](paper/references.bib) |
| 論文 PDF | [paper/main.pdf](paper/main.pdf) |
| 系統規格，10 個 capability | [openspec/specs/](openspec/specs/) |
| 論文的驗收條件 | [openspec/specs/conference-paper/](openspec/specs/conference-paper/spec.md) |
| 已完成的 change，含論文的工作清單 | [openspec/changes/archive/](openspec/changes/archive/) |
| OpenSpec 專案設定 | [openspec/config.yaml](openspec/config.yaml) |

## ShopAssist 是什麼？

ShopAssist 是虛構台灣網路商店的電商客服 AI Agent。它只依商店知識庫回答退換貨、配送、付款與優惠問題，每個事實附上來源；證據不足時拒答，需要查訂單或核准退款時建立模擬工單轉接真人。**回答、拒答、追問或轉接由程式依結構化訊號決定，不交給 LLM 判斷。**

在 78 題評估集上，相對於基本 RAG，ShopAssist 把 unsafe-answer rate 從 0.630 降到 0.065，action accuracy 從 0.705 升到 0.914，代價是 over-refusal rate 從 0.008 升到 0.103。完整結果見論文。

## OpenSpec 規格涵蓋哪些行為？

規格依系統架構的 ①–⑧ 元件劃分，每條需求都有 WHEN/THEN 情境。

| Capability | 架構元件 | 規範的行為 |
| :--- | :--- | :--- |
| `knowledge-ingestion` | ④ | 驗證 frontmatter、以 `##` 切 chunk、知識庫指紋 |
| `hybrid-retrieval` | ④ | BM25 加 dense 的 RRF 融合、證據訊號、BM25 降級 |
| `intent-routing` | ② | 五種路由、六種轉接原因代碼、追問與拒絕洩漏設定 |
| `evidence-gating` | ⑤ | 生成前的分數閘門與生成後的充分性閘門 |
| `grounded-generation` | ⑥ | 證據資料區塊、`<<ANSWER_META>>`、狀態不由措辭決定 |
| `grounding-verification` | ⑦ | 引用有效性與數字支持性 |
| `human-handoff` | ⑧ | 模擬工單、模擬轉接聲明、拒答後的轉人工迴圈 |
| `privacy-protection` | ② | 個資遮蔽與敏感資料的固定提醒 |
| `llm-providers` | ⑥ | 以設定切換 provider、API key 保護、重試與限流 |
| `evaluation-harness` | 評估 | A、B、C 變體、消融、指標、評審與續跑 |

在 repository 根目錄用下列指令檢視與驗證，需要 Node.js：

```bash
npx @fission-ai/openspec list --specs
npx @fission-ai/openspec show intent-routing --type spec
npx @fission-ai/openspec validate --all --strict
```

## 論文怎麼產生？

論文本身也是一個 OpenSpec change，`conference-paper` capability 定義它的驗收條件：IEEE 格式、固定結構、每個數字可追溯到實驗報告，以及只引用查核過的文獻。

1. 在 `openspec/changes/add-ieee-conference-paper/` 寫好 proposal、spec、design 與 tasks。
2. 依 tasks 撰寫 `paper/`，圖表以 TikZ 與 pgfplots 繪製，不依賴外部圖檔。
3. 透過 Chrome DevTools MCP 操作 Overleaf：上傳 zip 建立專案、編譯並讀取編譯紀錄；在 `paper/` 修正後，以 Upload 覆蓋 Overleaf 上的同名檔案再編譯。
4. 逐表對照實驗報告後，把 change archive，`conference-paper` 進入 `openspec/specs/`。

**`paper/` 是論文的唯一來源。** 在 Overleaf 修改後，下載原始檔覆蓋 `paper/` 再提交。

## 如何在自己的 Overleaf 開啟論文？

1. 把 `paper/` 資料夾壓縮成 zip。
2. 在 Overleaf 選 **New Project**，再選 **Upload Project**，上傳 zip。
3. 編譯器維持預設的 pdfLaTeX，按 **Recompile**。
