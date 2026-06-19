---
name: scroll-data-story
description: Build a scroll-driven data story / scrollytelling data essay where charts and visuals advance as the reader scrolls. Use for narrative data essays and editorial data pieces — not a static project landing, a metrics dashboard, or a poster.
---

# scroll-data-story — research-designer

Build a scroll-driven data essay from one research-designer spec, followed **exactly**.

## 1. Pick one spec

| Spec | Pick when… |
|---|---|
| `scrolly-data.md` | Light, serif editorial voice; a calm data essay with live charts that reveal on scroll. |
| `dark-editorial-scroll.md` | Research/paper landing energy: sticky title column, bright figure cards on near-black. |

One spec per page — never mix two.

## 2. Build it

Delegate to the **page-builder** subagent. In the task prompt, pass:

- the chosen spec: `${CLAUDE_PLUGIN_ROOT}/themes/<spec>.md`
- the standing rules: `${CLAUDE_PLUGIN_ROOT}/GUIDELINES.md`
- the output file path (ask the user if they didn't give one)

## 3. Review it

After page-builder returns, delegate to the **design-reviewer** subagent with the same spec path and the built file. Surface its PASS/FAIL checklist. If anything fails, send it back to page-builder to fix before declaring done.
