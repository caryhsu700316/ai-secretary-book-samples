# 月報工作區

## 建議結構

```text
monthly-report-workspace/
├─ .github/
│  ├─ copilot-instructions.md
│  └─ skills/
│     └─ monthly-report/
│        └─ SKILL.md
├─ input/
│  ├─ sales.csv
│  ├─ service.csv
│  └─ returns.csv
└─ output/
```

1. 將本資料夾的`.github/copilot-instructions.md`放到練習工作區。
2. 將本庫的`skills/monthly-report/`複製到工作區的`.github/skills/`。
3. 將`examples/ch07-monthly-report/input/`中的三個CSV放到`input/`。
4. 開啟新的Copilot Chat，先要求列出輸入檔、期間與欄位，不要立即產出。
5. 確認後執行，將結果與`expected-results.md`核對。

不要在練習資料夾放入真實客戶名稱、郵件地址、帳號、合約、未公開數字或存取權杖。