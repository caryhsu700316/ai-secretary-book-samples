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
│  ├─ sales.xlsx
│  ├─ service.csv
│  └─ returns.xlsx
└─ output/
```

1. 將本資料夾的`.github/copilot-instructions.md`放到練習工作區。
2. 將本庫的[月報Skill](../../skills/monthly-report/)複製到工作區的`.github/skills/`，確認最後路徑為`.github/skills/monthly-report/SKILL.md`。
3. 將[第7章測試資料](../../examples/ch07-monthly-report/input/)中的`sales.xlsx`、`service.csv`、`returns.xlsx`放到`input/`。兩個Excel檔請下載原始檔，不要將GitHub網頁另存成Excel，也不要只改CSV的副檔名。
4. 開啟新的Copilot Chat，先要求列出輸入檔、期間與欄位，不要立即產出。
5. 確認後執行，將結果與[測試正確答案](../../examples/ch07-monthly-report/expected-results.md)核對；[輸出範例](../../examples/ch07-monthly-report/sample-output.md)提供來源標示與摘要格式。

檔名統一使用英文；Excel工作表及欄位保留中文，客服CSV欄位保留英文，不需自行翻譯。銷售工作表為「銷售明細」，退貨工作表為「退貨清單」。

本章測試比較2026年6月與5月，資料筆數（不含表頭）依序為銷售9筆、客服8筆、退貨4筆。若Copilot目前的工具無法解析XLSX，先處理Excel讀取能力，再繼續驗證；不要以猜測值完成月報。

不要在練習資料夾放入真實客戶名稱、郵件地址、帳號、合約、未公開數字或存取權杖。