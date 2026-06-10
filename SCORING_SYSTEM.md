# Prompt Quality Scoring System

## Purpose

This repository evaluates prompts using a structured scoring framework designed to measure real-world usefulness rather than prompt complexity.

---

## Evaluation Dimensions

| Dimension             | Weight | Description                                   |
| --------------------- | ------ | --------------------------------------------- |
| Task Completion       | 30%    | Does the prompt achieve the intended outcome? |
| Output Quality        | 25%    | Accuracy, depth, clarity, and usefulness      |
| Consistency           | 20%    | Stability across repeated runs and models     |
| Structure & Usability | 15%    | Prompt engineering quality and usability      |
| Efficiency            | 10%    | Token efficiency and simplicity               |

---

## Detailed Criteria

### 1. Task Completion (30%)

Measures whether the prompt successfully completes the intended task.

Examples:

* Does a summarizer actually summarize?
* Does a decision framework provide actionable recommendations?
* Does an explainer improve understanding?

---

### 2. Output Quality (25%)

Measures:

* Accuracy
* Depth
* Relevance
* Practical usefulness

Output should ideally be usable with minimal editing.

---

### 3. Consistency (20%)

The same prompt should produce similar quality outputs when:

* Executed multiple times
* Used on different models
* Applied to different inputs

---

### 4. Structure & Usability (15%)

Strong prompts generally contain:

* Role
* Task
* Context
* Framework
* Constraints
* Output Format
* Quality Check

---

### 5. Efficiency (10%)

Measures:

* Prompt length
* Token usage
* Cognitive load
* Simplicity

A shorter prompt that achieves the same outcome scores higher.

---

## Scoring Levels

| Score  | Grade  |
| ------ | ------ |
| 90-100 | S      |
| 80-89  | A      |
| 70-79  | B      |
| 60-69  | C      |
| <60    | Reject |

---

## Formula

Final Score =
Task Completion × 30%
+
Output Quality × 25%
+
Consistency × 20%
+
Structure & Usability × 15%
+
Efficiency × 10%
