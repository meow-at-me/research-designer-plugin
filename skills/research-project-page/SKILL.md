---
name: research-project-page
description: Build a research paper or project landing page (title, authors, abstract, method, results, BibTeX, optional interactive 3D teaser) as a single self-contained HTML page. Use when the user wants an academic or project homepage / paper teaser site — not a data dashboard, a scrollytelling data essay, or a poster.
---

# research-project-page — research-designer

Build a paper / project landing page from one research-designer spec, followed **exactly**.

## 1. Spec

One spec for this archetype:

| Spec | Character |
|---|---|
| `research-project-page.md` | Title, authors, abstract, interactive 3D teaser, method, results, BibTeX — Tier 2 (three.js). |

One spec per page — never mix two.

## 2. Build it

Delegate to the **page-builder** subagent. In the task prompt, pass:

- the spec: `${CLAUDE_PLUGIN_ROOT}/themes/research-project-page.md`
- the standing rules: `${CLAUDE_PLUGIN_ROOT}/GUIDELINES.md`
- the output file path (ask the user if they didn't give one)

## 3. Review it

After page-builder returns, delegate to the **design-reviewer** subagent with the same spec path and the built file. Surface its PASS/FAIL checklist. If anything fails, send it back to page-builder to fix before declaring done.
