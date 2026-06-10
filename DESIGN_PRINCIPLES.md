# Prompt Design Principles

## Core Philosophy

A prompt should not simply ask an AI to perform a task.

A prompt should guide the AI through a repeatable thinking process.

---

## Standard Structure

All prompts in this repository follow:

Role
↓
Task
↓
Context
↓
Framework
↓
Constraints
↓
Output
↓
Quality Check

---

## Principle 1

### Role Before Task

Bad:

"Analyze this company."

Better:

"You are a senior strategy consultant. Analyze this company."

---

## Principle 2

### Context Reduces Ambiguity

More context generally produces more relevant outputs.

Always specify:

* Audience
* Goal
* Background
* Constraints

when possible.

---

## Principle 3

### Framework Improves Consistency

Examples:

* SWOT
* PEST
* Five Forces
* Root Cause Analysis
* Cost-Benefit Analysis

Frameworks reduce output variance.

---

## Principle 4

### Explicit Output Format

Never assume the model knows the desired format.

Specify:

* Headings
* Tables
* Lists
* Sections

when needed.

---

## Principle 5

### Quality Checks

Strong prompts include self-validation.

Examples:

* Check for missing information
* Distinguish facts from assumptions
* Verify requirements are satisfied

---

## Principle 6

### Simplicity Wins

A shorter prompt that produces the same result is superior.

Prompt complexity should only be added when it improves outcomes.

---

## Goal

The purpose of prompt engineering is not to write longer prompts.

The purpose is to produce more reliable outcomes.
