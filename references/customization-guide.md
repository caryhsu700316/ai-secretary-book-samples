# Instructions、Prompt、Skill與Agent

| 類型 | 適用情況 | 建議位置 |
|---|---|---|
| Instructions | 整個工作區都要遵守的長期規則 | `.github/copilot-instructions.md` |
| Prompt | 單一、可替換參數的固定問法 | 指令庫或`.github/prompts/` |
| Skill | 可重複的多步驟工作方法 | `.github/skills/<name>/SKILL.md` |
| Agent | 固定角色、工具與權限邊界 | `.github/agents/<name>.agent.md` |

先從Prompt或Skill開始。只有需要固定角色、上下文隔離或不同工具權限時才建立Agent。Skill的`description`要寫明使用時機；資料夾名稱必須和`name`一致。