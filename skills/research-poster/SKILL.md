---
name: research-poster
description: Build a conference-style research poster that renders on screen and prints to PDF at a fixed aspect (A0), in one system. Use specifically when the deliverable is a poster — not a scrolling web page, landing page, or dashboard.
---

# research-poster — research-designer

Build a conference poster from one research-designer spec, followed **exactly**.

## 1. Spec

One spec for this archetype:

| Spec | Character |
|---|---|
| `research-poster.md` | Fixed-aspect A0 poster — renders on screen *and* prints to PDF in one system. Tier 0. Requires `@page` + `@media print` and a print-safe static state (no motion in print). |

One spec per page — never mix two.

## 2. Build it

Delegate to the **page-builder** subagent. In the task prompt, pass:

- the spec: `${CLAUDE_PLUGIN_ROOT}/themes/research-poster.md`
- the standing rules: `${CLAUDE_PLUGIN_ROOT}/GUIDELINES.md`
- the output file path (ask the user if they didn't give one)

## 3. Review it

After page-builder returns, delegate to the **design-reviewer** subagent with the same spec path and the built file. Surface its PASS/FAIL checklist — pay attention to the print-state checks. If anything fails, send it back to page-builder to fix before declaring done.
