---
name: eval-interface
description: Build a human annotation, rating, verification, or dataset-QA / labeling interface (pairwise A/B, Likert, span/region marking, bounding boxes, or item authoring with live validation) as a single self-contained HTML page. Use for evaluation and annotation tooling — not a read-only dashboard.
---

# eval-interface — research-designer

Build a human annotation / evaluation interface from one research-designer spec, followed **exactly**. First decide the job: **rating/judging** existing items vs **authoring/QA** of items.

## 1. Pick one spec

| Spec | Pick when… |
|---|---|
| `eval-interface.md` | **Rating / verifying** text items — keyboard-first workbench: pairwise / Likert / span error labelling. Light & dark. Tier 0. |
| `eval-interface-image.md` | **Rating images** — same workbench for image stimuli: pairwise reconstruction A/B, image-quality Likert, drag-to-draw bounding boxes. Self-made canvas renders. Light & dark. Tier 0. |
| `daylight-studio.md` | **Authoring / dataset-QA**, calm & bright — paper-surfaced studio for editing a multi-view item (question + options, mark correct, live lint, quality checklist, stored JSON). Light only, Tier 0. |
| `dusk-editor.md` | **Authoring / dataset-QA**, as an IDE — dark violet code-editor shell: activity rail, dirty-dot file tab, live `annotation.json` pane, status-bar problems count. Dark only, Tier 0. (Dark sibling of `daylight-studio`.) |

One spec per page — never mix two.

## 2. Build it

Delegate to the **page-builder** subagent. In the task prompt, pass:

- the chosen spec: `${CLAUDE_PLUGIN_ROOT}/themes/<spec>.md`
- the standing rules: `${CLAUDE_PLUGIN_ROOT}/GUIDELINES.md`
- the output file path (ask the user if they didn't give one)

## 3. Review it

After page-builder returns, delegate to the **design-reviewer** subagent with the same spec path and the built file. Surface its PASS/FAIL checklist. If anything fails, send it back to page-builder to fix before declaring done.
