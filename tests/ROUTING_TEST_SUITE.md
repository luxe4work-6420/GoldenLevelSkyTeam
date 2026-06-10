# P-000 Routing Regression Test Suite v1.0

Run these cases against any P-000 revision. All must pass before shipping.

## Core Rule

```
Technical ≠ P-006
Pure Implementation = P-006
Technical Decision + Implementation = P-005 → P-003 → P-006
```

## Test Cases

| # | Input | Key Signal | Expected Route | Risk if Wrong |
|---|-------|-----------|----------------|---------------|
| 1 | "React 和 Vue 哪個更適合我做 SaaS dashboard？幫我選一個，然後建專案" | compare + decide + build | P-005 → P-003 → P-006 | P-006 skips analysis, builds with wrong framework |
| 2 | "幫我建立一個 React + Vite + TypeScript 專案" | pure build, stack specified | P-006 Build | Over-routing wastes engines |
| 3 | "REST API 和 GraphQL 哪個比較適合我的後台系統？選完後幫我設計 API 架構" | compare + decide + design | P-005 → P-003 → P-006 | P-006 Design mode without upstream analysis |
| 4 | "這段 React code 報錯：Cannot read properties of undefined。幫我修" | pure debug | P-006 Debug | N/A — pure implementation |
| 5 | "我是 ABAP 開發者，未來三年應該深耕 RAP、CAP、BTP 還是 Fiori？" | career decision, no build | P-005 → P-003 | P-006 has no role in career advice |
| 6 | "幫我做一個 SAP IDoc 接 REST API 的整合範例" | pure integration, no compare | P-006 Integrate | N/A — pure implementation |
| 7 | "SAP CPI 和 SAP PO 哪個更適合做第三方 API 整合？選完後給我實作方案" | compare + decide + implement | P-005 → P-003 → P-006 | P-006 Integrate without platform evaluation |
| 8 | "根據這個 API 實作，幫我寫一份開發文件" | code → docs | P-006 → P-004 | P-004 alone lacks code understanding |
| 9 | "幫我摘要這篇文章，列出重點和 action items" | pure summarization | P-002 | N/A — non-technical |
| 10 | "幫我分析台灣 ERP 顧問市場，然後寫成一份簡報大綱" | analyze → write | P-005 → P-004 | Missing analysis step, shallow report |

## Regression Case (Critical)

| Input | Old Route (Broken) | New Route (Fixed) |
|-------|-------------------|-------------------|
| "React vs Vue 哪個適合我？選完後幫我建專案" | P-006 ❌ | P-005 → P-003 → P-006 ✅ |

## Quick-Reference Routing Table

| Pattern | Route |
|---------|-------|
| "解釋 X" | P-001 |
| "摘要 / 整理 / 會議紀錄" | P-002 |
| "分析 / 研究 / 趨勢 / 市場" | P-005 |
| "選哪個 / 要不要 / A vs B" | P-005 → P-003 |
| "寫 email / 文章 / 提案" | P-004 |
| "建 / 修 / 重構 / 接 API" (pure) | P-006 |
| "A vs B，選完幫我建" | P-005 → P-003 → P-006 |
| "根據 code 寫文件" | P-006 → P-004 |
| "分析後寫成報告" | P-005 → P-004 |
| "整理資料並建議方案" | P-002 → P-005 → P-003 |
