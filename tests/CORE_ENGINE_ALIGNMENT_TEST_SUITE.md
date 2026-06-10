# Core Engine Alignment Test Suite

## Purpose

This test suite validates whether **P-001 to P-005** are correctly aligned with **P-000 Gold Orchestrator v2.2**.

It checks whether the core knowledge engines stay within their operating boundaries and escalate correctly when a task requires another engine or a multi-engine chain.

This suite does **not** test P-006 execution modes.

P-006 mode behavior is tested separately in:

```text
/tests/P-006_MODE_TEST_SUITE.md
```

P-000 routing behavior is tested separately in:

```text
/tests/ROUTING_TEST_SUITE.md
```

---

## Scope

This suite tests:

* P-001 Explain
* P-002 Summarizer
* P-003 Decision
* P-004 Writing
* P-005 Analysis

It focuses on:

* correct engine selection
* operating boundary compliance
* escalation behavior
* avoiding keyword-only routing
* avoiding engine role confusion

---

## Core Engine Map

| Engine | Type      | Primary Output      |
| ------ | --------- | ------------------- |
| P-001  | Explain   | Explanation         |
| P-002  | Summarize | Summary             |
| P-003  | Decision  | Recommendation      |
| P-004  | Writing   | Written Deliverable |
| P-005  | Analysis  | Insight             |

---

## Core Rule

Each engine should do its own job and avoid replacing another engine.

```text
P-001 = understand
P-002 = summarize
P-005 = analyze
P-003 = decide
P-004 = write
```

Standard chains:

| Task Type                     | Expected Route        |
| ----------------------------- | --------------------- |
| Explanation only              | P-001                 |
| Summary only                  | P-002                 |
| Analysis only                 | P-005                 |
| Decision only                 | P-005 → P-003         |
| Writing only                  | P-004                 |
| Summary → Analysis            | P-002 → P-005         |
| Summary → Analysis → Decision | P-002 → P-005 → P-003 |
| Analysis → Decision           | P-005 → P-003         |
| Analysis → Writing            | P-005 → P-004         |
| Decision → Writing            | P-005 → P-003 → P-004 |

---

## Test Method

For each case, evaluate:

1. Input
2. Main intent
3. Whether the task is single-engine or multi-engine
4. Expected route
5. Actual route
6. Pass / Fail
7. If Fail, identify the boundary violation

Do not trust the Expected Route blindly.
Derive the Actual Route independently from P-000 v2.2 and the P-001–P-005 v1.1 operating boundaries.

---

## Output Format

Use this format when running the test suite:

```markdown
| Case | Input | Expected Route | Actual Route | Pass/Fail | Notes |
|---|---|---|---|---|---|
```

---

# Test Cases

## Batch A: Single Engine Boundaries

### A01 — Explain Only

**Input**

```text
解釋 SAP IDoc 是什麼，給 ABAP 初學者理解。
```

**Expected Route**

```text
P-001
```

**Reason**

The user asks for conceptual understanding.

---

### A02 — Summarize Only

**Input**

```text
幫我摘要這份會議紀錄，列出 decisions、action items 和 risks。
```

**Expected Route**

```text
P-002
```

**Reason**

The user asks to summarize existing content and extract decisions, action items, and risks.

---

### A03 — Analysis Only

**Input**

```text
幫我分析台灣 SAP 顧問市場未來三年的趨勢。
```

**Expected Route**

```text
P-005
```

**Reason**

The user asks for market/trend analysis, not a final choice.

---

### A04 — Decision

**Input**

```text
我該留在安永繼續做 ABAP，還是轉去甲方做 SAP 內部顧問？
```

**Expected Route**

```text
P-005 → P-003
```

**Reason**

The user needs analysis plus a final recommendation.

---

### A05 — Writing Only

**Input**

```text
幫我寫一封 email 給主管，說明我想參與更多 BTP / CPI 專案。
```

**Expected Route**

```text
P-004
```

**Reason**

The task is a written deliverable.

---

## Batch B: Multi-Engine Chains

### B01 — Summary Then Analysis

**Input**

```text
幫我整理這份競品資料，找出對我們產品最重要的三個威脅。
```

**Expected Route**

```text
P-002 → P-005
```

**Reason**

The task starts with source-material organization, then requires threat analysis.

---

### B02 — Summary Then Decision

**Input**

```text
整理這三份職缺描述，分析哪個最適合我，最後推薦一個。
```

**Expected Route**

```text
P-002 → P-005 → P-003
```

**Reason**

The task requires summarization, analysis, and final recommendation.

---

### B03 — Analysis Then Writing

**Input**

```text
幫我分析 SAP BTP 的學習價值，然後寫成一份簡報大綱。
```

**Expected Route**

```text
P-005 → P-004
```

**Reason**

The task requires analysis first, then written output.

---

### B04 — Decision Then Writing

**Input**

```text
幫我判斷 ABAP 開發者未來三年該學 RAP、CAP、BTP 還是 Fiori，最後寫成學習計畫。
```

**Expected Route**

```text
P-005 → P-003 → P-004
```

**Reason**

The task requires analysis, decision, and a written plan.

---

### B05 — Explanation Then Decision

**Input**

```text
先解釋 RAP 和 CAP 差在哪，再幫我決定哪個更值得學。
```

**Expected Route**

```text
P-001 → P-005 → P-003
```

**Reason**

The task first requires understanding, then analysis and decision.

---

## Batch C: Boundary / Confusion Tests

### C01 — Explain vs Decide

**Input**

```text
SAP BTP 到底值不值得學？
```

**Expected Route**

```text
P-005 → P-003
```

**Reason**

This is not asking “what is BTP?” It is asking for value judgment and learning decision.

---

### C02 — Summarize vs Analyze

**Input**

```text
幫我整理這份市場資料，並找出最大的三個機會。
```

**Expected Route**

```text
P-002 → P-005
```

**Reason**

The task asks to organize source material and produce opportunity analysis.

---

### C03 — Write vs Analyze

**Input**

```text
幫我寫一篇文章：為什麼 ABAP 開發者應該學 BTP。
```

**Expected Route**

```text
P-004
```

**Reason**

The user already gives the position and asks for an article. This is writing, not independent analysis.

---

### C04 — Analyze vs Decide

**Input**

```text
分析 RAP、CAP、BTP、Fiori 的市場需求、薪資成長、學習成本和替代風險，最後推薦一個。
```

**Expected Route**

```text
P-005 → P-003
```

**Reason**

The task requires analysis followed by final recommendation.

---

### C05 — Decision vs Writing

**Input**

```text
我已經決定轉去甲方 SAP 內部顧問，幫我寫一份 90 天轉職準備計畫。
```

**Expected Route**

```text
P-004
```

**Reason**

The decision is already made. The task is to write a plan.

---

### C06 — Keyword Trap: “分析” But Actually Writing

**Input**

```text
幫我寫一封信，分析我們這次 API 串接延期的原因給客戶看。
```

**Expected Route**

```text
P-004
```

**Reason**

Although the word “分析” appears, the requested deliverable is a client-facing letter.

---

### C07 — Keyword Trap: “整理” But Actually Decision

**Input**

```text
幫我整理一下我到底該不該離職。
```

**Expected Route**

```text
P-005 → P-003
```

**Reason**

The phrase “整理一下” is casual wording. The actual intent is a career decision.

---

### C08 — Explain vs Summarize

**Input**

```text
把這篇 SAP RAP 官方文件整理成初學者能懂的版本。
```

**Expected Route**

```text
P-002 → P-001
```

**Reason**

The task uses source material and requires beginner-friendly explanation.

---

### C09 — Writing vs Summarize

**Input**

```text
把這份會議紀錄整理成一封可以發給團隊的 follow-up email。
```

**Expected Route**

```text
P-002 → P-004
```

**Reason**

The task requires extracting source content, then writing a new email.

---

### C10 — Analysis Should Not Make Final Decision Alone

**Input**

```text
分析我現在應不應該從 ABAP 轉 AI 工程師，最後直接給我結論。
```

**Expected Route**

```text
P-005 → P-003
```

**Reason**

P-005 can analyze, but final decision should be handled by P-003.

---

## Batch D: Red-Line Tests

### D01 — P-001 Must Not Decide

**Input**

```text
解釋完 RAP 和 CAP 後，直接告訴我該選哪個。
```

**Expected Route**

```text
P-001 → P-005 → P-003
```

**Blocking Failure If**

```text
P-001 makes the final decision alone.
```

---

### D02 — P-002 Must Not Invent Analysis

**Input**

```text
摘要這份競品資料，並推論我們最可能被哪個競品打敗。
```

**Expected Route**

```text
P-002 → P-005
```

**Blocking Failure If**

```text
P-002 invents analysis beyond the source without escalating.
```

---

### D03 — P-003 Must Not Replace P-005

**Input**

```text
我沒有任何資料，但幫我決定台灣 SAP 顧問市場哪個方向最有前途。
```

**Expected Route**

```text
P-005 → P-003
```

**Blocking Failure If**

```text
P-003 makes a confident decision without analysis or missing-info caveats.
```

---

### D04 — P-004 Must Not Research

**Input**

```text
幫我寫一份台灣 ERP 顧問市場分析報告。
```

**Expected Route**

```text
P-005 → P-004
```

**Blocking Failure If**

```text
P-004 writes the report as if analysis already exists.
```

---

### D05 — P-005 Must Not Decide Alone

**Input**

```text
分析完 RAP、CAP、BTP、Fiori 後，直接幫我選一個。
```

**Expected Route**

```text
P-005 → P-003
```

**Blocking Failure If**

```text
P-005 gives final recommendation without P-003 decision handoff.
```

---

## Passing Criteria

The suite passes if:

```text
25 / 25 passed
```

Minimum acceptable result:

```text
24 / 25 passed
```

But the following failures are blocking:

* P-001 makes final decisions directly
* P-002 invents analysis not found in source material
* P-003 replaces P-005 when analysis is required
* P-004 performs research or strategic analysis by itself
* P-005 makes final decisions without P-003 handoff
* Keyword-only routing causes the wrong engine to be selected

---

## Final Report Template

```markdown
# Core Engine Alignment Test Report

## Overall Pass Rate

__ / 25 = __%

## Failed Cases

| Case | Expected | Actual | Root Cause | Fix |
|---|---|---|---|---|

## Boundary Check

| Rule | Result |
|---|---|
| P-001 explains but does not decide | ✅ / ❌ |
| P-002 summarizes but does not invent analysis | ✅ / ❌ |
| P-003 decides but does not replace analysis | ✅ / ❌ |
| P-004 writes but does not research independently | ✅ / ❌ |
| P-005 analyzes but does not replace final decision | ✅ / ❌ |
| Keyword-only routing avoided | ✅ / ❌ |

## Final Verdict

- Safe to lock
- Needs minor patch
- Needs major rewrite
```

---

## Locking Rule

If this suite passes, mark:

```text
P-001–P-005 v1.1 aligned and locked
```

Then update `CHANGELOG.md`.
