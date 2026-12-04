# 工作交接

## 已完成

- 建立 `index.html`：單一檔案、內嵌 CSS 與 JavaScript，可離線開啟。
- 完成七個互動站點：AI-TPACK 自評、AI 倫理情境、ASSURE 工作坊、Prompt 實驗室、Vibe Coding 歷程、微型教學互評、AI 教學宣言。
- 加入 `localStorage` 進度保存、重設、下載學習紀錄與複製摘要。
- 加入教師導學提示、手機版排版、鍵盤 focus 狀態與無外部 API 設計。
- 已完成基本檢查：JavaScript syntax OK，主要互動標記與交付檔案均存在。

## 已知限制

- Prompt 實驗室使用固定本地模擬產出，不連接真正的生成式 AI。
- Vibe Coding 的「截圖」以文字紀錄欄位呈現，未實作圖片上傳。
- 同儕互評目前採單人自評流程，未加入多人同步或分享連結。

## GitHub 發布

- 公開 repository：`https://github.com/sideralinccu2/261204-ai-lesson-design`
- GitHub Pages：`https://sideralinccu2.github.io/261204-ai-lesson-design/`
- 2026-12-04 已推送 `master` 分支；Pages 當時狀態為 `building`，首次建置可能需要稍候。

## 2026-12-04 新增檔案

- `interactive-lesson-designer-SKILL.md`：本次使用的互動教案設計技能檔。
- `AI-教學設計互動網站-完整對話紀錄.pdf`：嵌入繁中字型並完成第一頁渲染檢查的對話紀錄 PDF。
- `build_conversation_pdf.py`：可重新產生對話紀錄 PDF 的腳本。

## 後續可擴充

- 由教師在程式內替換案例、提示詞七欄位與學科範例。
- 加入列印版教案摘要與 ASSURE 六站圖表。
- 若未來需要多人互評，再另行設計後端或課堂平台串接。
