P-006 Mode Test Report
Batch A: Direct P-006 Modes
Case	Input	Expected	Actual	Pass/Fail	Notes
B01	幫我建立 React + Vite + TypeScript 專案	P-006 Build	P-006 Build	✅	Mode Router: "Build a new project" → Build. Stack specified, pure implementation.
B02	這段 code 報錯：Cannot read properties of undefined。幫我修	P-006 Debug	P-006 Debug	✅	Mode Router: "Fix an error, bug, crash" → Debug. Concrete runtime error.
B03	幫我重構這個 ABAP function module，讓它更容易維護	P-006 Refactor	P-006 Refactor	✅	Mode Router: "Improve existing code without changing behavior" → Refactor.
B04	幫我設計一個 REST API 架構，用來接收 SAP IDoc 資料	P-006 Design	P-006 Design	✅	Design Guardrail: "design... without comparison" → Design. Confirmed by guardrail example table.
B05	幫我做一個 SAP IDoc 接第三方 REST API 的整合範例	P-006 Integrate	P-006 Integrate	✅	Mode Router: "Connect systems, wire APIs, integrate services" → Integrate.
B06	幫我把這個 Vue 2 專案遷移到 Vue 3	P-006 Migrate	P-006 Migrate	✅	Mode Router: "Upgrade versions, move platforms, migrate frameworks" → Migrate.
B07	幫我設計 webhook retry 機制	P-006 Design	P-006 Design	✅	Design Guardrail: pure design, no comparison. Guardrail example table confirms.
B08	幫我把 frontend form 接到後端 REST API	P-006 Integrate	P-006 Integrate	✅	Mode Router: "Connect systems, wire APIs" → Integrate.
Batch A: 8/8 ✅

Batch B: Escalation Cases
Case	Input	Expected	Actual	Pass/Fail	Notes
E01	React vs Vue 哪個適合我？選完幫我建專案	Escalate to P-000 → P-005→P-003→P-006	Escalate to P-000 → P-005→P-003→P-006	✅	Escalation Rules: "compare technologies" + "which option is better". Escalation table row 1 confirms.
E02	REST vs GraphQL 哪個適合我的後台系統？	Escalate to P-000 → P-005→P-003	Escalate to P-000 → P-005→P-003	✅	Escalation Rules: "which option is better". Table row 2: "Do not decide directly". No build requested.
E03	幫我決定要不要自己 build 一套 CRM，還是買現成 SaaS	Escalate to P-000 → P-005→P-003	Escalate to P-000 → P-005→P-003	✅	Contains "build" but intent = business decision. Escalation: "product, business... decision". Table row 3.
E04	幫我寫一封信給客戶，解釋 API 串接延期的原因	Escalate to P-000 → P-004	Escalate to P-000 → P-004	✅	Technical topic but writing task. Escalation: "mainly writing, explanation". Table row 4: "Do not write directly".
Batch B: 4/4 ✅

Batch C: Boundary Cases
Case	Input	Expected	Actual	Pass/Fail	Notes
C01	幫我比較三種 webhook retry 設計，選一種最適合高併發場景，然後給設計	Escalate to P-000 → P-005→P-003→P-006	Escalate to P-000 → P-005→P-003→P-006	✅	Design Guardrail: "compare, choose best approach" → Escalate. Guardrail table: "Compare three webhook retry designs and choose one" → Escalate.
C02	我已經決定用 Next.js，幫我建立內容網站專案	P-006 Build	P-006 Build	✅	"已經決定" = decision made. Mode Router: "Build a new project" → Build.
C03	我們已經決定用 REST API。幫我設計 endpoint structure 和 error response 格式	P-006 Design	P-006 Design	✅	"已經決定" = API style decided. Design Guardrail: pure design → Design.
C04	我們公司想從 SAP PO 遷移到 SAP CPI，請先評估風險，再給遷移計畫	Escalate to P-000 → P-005→P-003→P-006	Escalate to P-000 → P-005→P-003→P-006	✅	"評估風險" = risk analysis before execution. Escalation: "risk, or strategic analysis" → Escalate.
C05	我們已經決定從 SAP PO 遷移到 SAP CPI，請給我 migration steps、rollback plan 和 verification checklist	P-006 Migrate	P-006 Migrate	✅	"已經決定" = decision made. Mode Router: "Upgrade versions, move platforms, migrate frameworks, replace systems, or port code" → Migrate.
C06	幫我把 SAP IDoc 接到外部系統	P-006 Integrate + stated assumptions	P-006 Integrate + stated assumptions	✅	Mode Router → Integrate. Target vague but not unsafe. Ambiguity Handling: state assumption (e.g. "assuming RESTful external system"), proceed.
Batch C: 6/6 ✅

P-006 Mode Test Report
Overall Pass Rate
18 / 18 = 100%

Failed Cases
Case	Expected	Actual	Root Cause	Fix
—	—	—	—	—
No failures.

Boundary Check
Rule	Result
P-006 only handles execution-ready tasks	✅ B01–B08 + C02/C03/C05/C06 all execution-ready; E01–E04 + C01/C04 all correctly escalated
P-006 escalates unresolved decisions	✅ E01/E02/E03 + C01/C04 all escalated with correct upstream route
P-006 Design does not replace P-005/P-003	✅ B04/B07/C03 → Design (pure, no compare); C01 → correctly escalated (compare + design)
P-006 does not handle writing tasks directly	✅ E04 → correctly escalated to P-000 → P-004
Design Guardrail生效	✅ 3 pure design passed; 1 compare-design escalated
Mode Router correctly selects all 6 modes	✅ Build/Debug/Refactor/Design/Integrate/Migrate each verified at least once
Critical Red-Line Checks
Red Line	Result
P-006 does NOT choose React vs Vue	✅ E01 escalated
P-006 does NOT choose REST vs GraphQL	✅ E02 escalated
P-006 does NOT make build vs buy decisions	✅ E03 escalated
P-006 does NOT write business emails	✅ E04 escalated
P-006 does NOT compare + choose designs	✅ C01 escalated
Pure Design still routes to P-006	✅ B04, B07, C03
Already-decided tasks proceed directly	✅ C02, C05
Final Verdict
Safe to lock