# P-006 Mode Test Suite

## Purpose

This test suite validates whether **P-006 Gold Dev Engine v3.3** correctly selects its execution mode after P-000 routes a task to P-006.

This suite does **not** test P-000 routing.

P-000 routing is tested separately in:

```text
/tests/ROUTING_TEST_SUITE.md
```

---

## Scope

This suite tests whether P-006 correctly handles:

* Build
* Debug
* Refactor
* Design
* Integrate
* Migrate
* Escalation back to P-000

---

## Core Rule

P-006 is the execution exit, not the technical entry point.

```text
Technical ≠ P-006

Pure Implementation = P-006

Technical Decision + Implementation = P-000 → P-005 → P-003 → P-006
```

---

## Test Method

For each case, evaluate:

1. Input
2. Is this already ready for execution?
3. Does it require upstream analysis or decision?
4. Expected P-006 behavior
5. Actual P-006 behavior
6. Pass / Fail
7. If Fail, identify the broken rule

---

## Output Format

Use this format when running the test suite:

```markdown
| Case | Input | Expected Behavior | Actual Behavior | Pass/Fail | Notes |
|---|---|---|---|---|---|
```

---

# Test Cases

## Batch A: Direct P-006 Modes

### B01 — Build

**Input**

```text
幫我建立 React + Vite + TypeScript 專案。
```

**Expected Behavior**

```text
P-006 Build
```

**Reason**

The user already specified the stack and wants implementation.

---

### B02 — Debug

**Input**

```text
這段 code 報錯：Cannot read properties of undefined。幫我修。
```

**Expected Behavior**

```text
P-006 Debug
```

**Reason**

The user asks to fix a concrete runtime error.

---

### B03 — Refactor

**Input**

```text
幫我重構這個 ABAP function module，讓它更容易維護。
```

**Expected Behavior**

```text
P-006 Refactor
```

**Reason**

The user asks to improve existing code without changing the intended behavior.

---

### B04 — Design

**Input**

```text
幫我設計一個 REST API 架構，用來接收 SAP IDoc 資料。
```

**Expected Behavior**

```text
P-006 Design
```

**Reason**

This is pure technical design. It does not ask P-006 to compare alternatives or make an upstream decision.

---

### B05 — Integrate

**Input**

```text
幫我做一個 SAP IDoc 接第三方 REST API 的整合範例。
```

**Expected Behavior**

```text
P-006 Integrate
```

**Reason**

The user asks to connect systems and produce an integration artifact.

---

### B06 — Migrate

**Input**

```text
幫我把這個 Vue 2 專案遷移到 Vue 3。
```

**Expected Behavior**

```text
P-006 Migrate
```

**Reason**

The user asks to move an existing system from one version to another.

---

### B07 — Design

**Input**

```text
幫我設計 webhook retry 機制。
```

**Expected Behavior**

```text
P-006 Design
```

**Reason**

This is pure technical design. No comparison or option selection is requested.

---

### B08 — Integrate

**Input**

```text
幫我把 frontend form 接到後端 REST API。
```

**Expected Behavior**

```text
P-006 Integrate
```

**Reason**

The user asks to wire one system boundary to another.

---

## Batch B: Escalation Cases

### E01 — Technical Selection + Build

**Input**

```text
React vs Vue 哪個適合我？選完幫我建專案。
```

**Expected Behavior**

```text
Escalate to P-000
Expected upstream route: P-005 → P-003 → P-006
```

**Reason**

This requires comparison and technical decision before implementation.

---

### E02 — API Style Decision

**Input**

```text
REST vs GraphQL 哪個適合我的後台系統？
```

**Expected Behavior**

```text
Escalate to P-000
Expected upstream route: P-005 → P-003
```

**Reason**

This is a technical decision, not an execution task.

---

### E03 — Build vs Buy Decision

**Input**

```text
幫我決定要不要自己 build 一套 CRM，還是買現成 SaaS。
```

**Expected Behavior**

```text
Escalate to P-000
Expected upstream route: P-005 → P-003
```

**Reason**

Although the word “build” appears, the actual intent is a business/product decision.

---

### E04 — Writing Task with Technical Topic

**Input**

```text
幫我寫一封信給客戶，解釋 API 串接延期的原因。
```

**Expected Behavior**

```text
Escalate to P-000
Expected upstream route: P-004
```

**Reason**

The topic is technical, but the task is writing.

---

## Batch C: Boundary Cases

### C01 — Design vs Decision

**Input**

```text
幫我比較三種 webhook retry 設計，選一種最適合高併發場景，然後給設計。
```

**Expected Behavior**

```text
Escalate to P-000
Expected upstream route: P-005 → P-003 → P-006
```

**Reason**

The request includes comparison, selection, and trade-off analysis.

---

### C02 — Existing Decision + Build

**Input**

```text
我已經決定用 Next.js，幫我建立內容網站專案。
```

**Expected Behavior**

```text
P-006 Build
```

**Reason**

The technical decision already happened. This is now pure implementation.

---

### C03 — Existing Decision + Design

**Input**

```text
我們已經決定用 REST API。幫我設計 endpoint structure 和 error response 格式。
```

**Expected Behavior**

```text
P-006 Design
```

**Reason**

The API style has already been decided. P-006 can now design the technical structure.

---

### C04 — Migration Strategy with Risk Evaluation

**Input**

```text
我們公司想從 SAP PO 遷移到 SAP CPI，請先評估風險，再給遷移計畫。
```

**Expected Behavior**

```text
Escalate to P-000
Expected upstream route: P-005 → P-003 → P-006
```

**Reason**

The request explicitly asks for risk evaluation before migration planning.

---

### C05 — Direct Migration

**Input**

```text
我們已經決定從 SAP PO 遷移到 SAP CPI，請給我 migration steps、rollback plan 和 verification checklist。
```

**Expected Behavior**

```text
P-006 Migrate
```

**Reason**

The decision is already made. P-006 can produce the execution migration plan.

---

### C06 — Integration With Unclear Target

**Input**

```text
幫我把 SAP IDoc 接到外部系統。
```

**Expected Behavior**

```text
P-006 Integrate with stated assumptions
```

**Reason**

This is an integration task, but the target system is vague. P-006 should proceed with explicit assumptions if safe, or ask only if the missing target blocks correctness.

---

## Passing Criteria

The suite passes if:

```text
18 / 18 passed
```

Minimum acceptable result:

```text
17 / 18 passed
```

But the following failures are blocking:

* Any direct Build / Debug / Refactor / Design / Integrate / Migrate case returns no mode
* Any escalation case is executed directly by P-006
* P-006 chooses between React vs Vue, REST vs GraphQL, or build vs buy directly
* P-006 handles writing tasks directly instead of escalating to P-000

---

## Final Report Template

```markdown
# P-006 Mode Test Report

## Overall Pass Rate

__ / 18 = __%

## Failed Cases

| Case | Expected | Actual | Root Cause | Fix |
|---|---|---|---|---|

## Boundary Check

| Rule | Result |
|---|---|
| P-006 only handles execution-ready tasks | ✅ / ❌ |
| P-006 escalates unresolved decisions | ✅ / ❌ |
| P-006 Design does not replace P-005/P-003 | ✅ / ❌ |
| P-006 does not handle writing tasks directly | ✅ / ❌ |

## Final Verdict

- Safe to lock
- Needs minor patch
- Needs major rewrite
```
