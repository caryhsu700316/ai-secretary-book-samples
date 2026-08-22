# AI Secretary Book Samples

《從 Copilot 到 AI Agent：上班族必學的辦公自動化實戰》公開範例庫。

本庫提供書中的去敏感化指令範本、工作底稿、GitHub Copilot Skills、設定參考與檢查清單。所有內容均為教學範例，不包含作者的正式工作資料、帳號、權杖或公司內部設定。

## 快速開始

1. 先閱讀 [安全使用說明](SECURITY.md)。
2. 從 `prompts/` 選一份指令範本，以中括號標示的位置替換成自己的資料。
3. 要建立 VS Code 工作區時，參考 [月報工作區設定](setup/monthly-report-workspace/README.md)。
4. 可用 [第7章月報測試資料](examples/ch07-monthly-report/) 驗證Skill輸出。
5. 自動化上線前，逐項完成 [自動化安全上線檢查](checklists/automation-launch-checklist.md)。

## 內容

| 資料夾 | 內容 | 對應章節 |
|---|---|---|
| `prompts/` | 可直接修改使用的指令範本 | 第4至11章、附錄A |
| `templates/` | 個人指令庫、工作底稿與追蹤表 | 第6、9、11章 |
| `skills/` | 可匯入工作區的 Skill 範例 | 第7至13章 |
| `agents/` | 最小權限的 Agent 範例 | 第13章 |
| `setup/` | VS Code與GitHub Copilot工作區設定 | 第7章 |
| `checklists/` | 驗證、安全、上線與養成計畫清單 | 第5至15章、附錄E與F |
| `examples/` | 去敏感化測試資料與正確答案 | 第7章 |
| `references/` | 工具選型、名詞與資料安全參考 | 第13至15章、附錄C與D |
| `troubleshooting/` | 常見問題排除 | 附錄G |

完整名詞可查 [名詞速查](references/glossary.md)；處理非公開資料前，請先走過 [AI資料與治理問題清單](references/data-governance-questions.md)。

## 安裝 Skill 或 Agent

不要直接覆蓋既有的 `.github` 目錄。請先比較內容，再將需要的檔案合併到自己的工作區：

- Skill：複製到 `.github/skills/<skill-name>/`
- Agent：複製到 `.github/agents/`
- 長期規則：參考 `setup/monthly-report-workspace/.github/copilot-instructions.md`

重新載入 VS Code 或開啟新的 Copilot Chat 後，再以去敏感化的小樣本測試。

## 第12章報表戰情室

報表戰情室是獨立維護的 MIT 專案，本庫不重複收錄其程式碼：

- <https://github.com/caryhsu700316/report-war-room>
- <https://github.com/caryhsu700316/report-war-room/releases/latest>

## 版本與回報

書中畫面、產品名稱與雲端功能可能隨版本或企業租戶設定而不同。請先找功能名稱，再依組織政策確認授權與資料邊界。

一般問題可使用 GitHub Issues；安全問題請依 [SECURITY.md](SECURITY.md) 回報，不要在公開 Issue 貼上個資、客戶資料、內部網址、憑證或未公開文件。

## 授權

程式碼、設定範例與原創範本採 [MIT License](LICENSE)。書籍正文、圖片、商標及第三方內容不包含在此授權範圍內。