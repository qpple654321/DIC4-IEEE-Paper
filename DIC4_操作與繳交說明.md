# DIC4 目前狀態與最終操作（2026-12-03）

## 已完成

- GitHub Repository： https://github.com/qpple654321/DIC4-IEEE-Paper
- IEEEtran 雙欄 LaTeX 論文原稿（`ICEIB2027-IEEE/`）；本機 pdfLaTeX 編譯為 4 頁。
- 六個章節、BibTeX 引用、E1–E4 實驗設計、英文字型適用的向量架構圖。
- 自己 DIC3 Repository 的來源複本與重新整理稿。
- 論文為 Proposal 階段，沒有捏造已完成的實驗。

## 還未完成：Overleaf 操作（需要登入與 MCP 實際操作）

1. 上傳最新版的 Overleaf 專用 ZIP，或以 GitHub 的 `ICEIB2027-IEEE/` 內容建立 Overleaf Project；`main.tex` 必須在 Overleaf 專案最上層。
2. Overleaf 設定 Compiler 為 **pdfLaTeX**，按 Recompile。**下載修改前 PDF**，命名為 `DIC4-1-before-MCP-edit.pdf`。
3. 本機執行：
   ```powershell
   npx overleaf-web-mcp@1.4.1 login
   codex mcp add overleaf -- npx overleaf-web-mcp@1.4.1 serve
   codex mcp list
   ```
4. 重開 Codex，使用真正 Overleaf Project ID，要求：透過 MCP 讀取 `main.tex` → 修改作者欄一處 → MCP 編譯 → MCP 下載 `DIC4-2-after-MCP-edit.pdf`。
5. 確認 MCP 結果與兩份 PDF，並**將同一處修改同步至 GitHub**。
6. Overleaf **Share → Link sharing → View only**，複製連結，無痕瀏覽器測試不能編輯。

## 繳交

- GitHub Repository URL
- Overleaf view-only URL
- 修改前、修改後 PDF 兩份
- Review 註明 MCP 讀取、寫入、編譯、下載的**實際**結果與是否 0 Error

> 注意：本機 4 頁 PDF 只是預覽，**不能**代替老師要求的 Overleaf MCP 前後兩份操作證明。老師的原版 ICEIB2027 模板尚待核對。
