---
name: experiment-dashboard
description: Build a metrics / experiment-tracking / monitoring dashboard or analytics console (training curves, ablations, run comparison, KPI cards, runs table) as a single self-contained HTML page. Use for data dashboards, analytics consoles, and experiment-tracking UIs — not a marketing landing page or a scrollytelling essay.
---

# experiment-dashboard — research-designer

Build a dashboard / console from one research-designer spec, followed **exactly**. Eight specs share this archetype — they differ in visual character, not in genre. Pick the one whose mood fits, then commit to it.

## 1. Pick one spec

| Spec | Pick when… |
|---|---|
| `experiment-dashboard.md` | Default. Dense slate-dark experiment console — topbar + run-list sidebar + canvas, mono numerals, hand-rolled SVG charts. Tier 1 (Motion). |
| `aurora.md` | Light analytics dashboard, dark sidebar, purple accent, donut/bar viz. |
| `graphite.md` | Matte charcoal industrial console; color only in the data; ink-in reveal. |
| `marine-grid.md` | Square-corner corporate sensor board, deep marine blue, hairline panels. |
| `lumen.md` | Navy instrument panel: radial gauges, uniform-ramp heatmaps, mono readouts. |
| `nocturne.md` | Dense slate night-ops board, frost accent, packed 12-column panels. |
| `pulse.md` | Consumer-soft monitor: one blue, springy count-ups, large rounded cards. |
| `lab-console.md` | Light engineering console: dense run tables, live metrics. |

One spec per page — never mix two. (Collection rule: every datapoint is traceable to its source `file:line` on hover — the spec details how.)

## 2. Build it

Delegate to the **page-builder** subagent. In the task prompt, pass:

- the chosen spec: `${CLAUDE_PLUGIN_ROOT}/themes/<spec>.md`
- the standing rules: `${CLAUDE_PLUGIN_ROOT}/GUIDELINES.md`
- the output file path (ask the user if they didn't give one)

## 3. Review it

After page-builder returns, delegate to the **design-reviewer** subagent with the same spec path and the built file. Surface its PASS/FAIL checklist. If anything fails, send it back to page-builder to fix before declaring done.
