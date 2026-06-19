# dusk-editor.md

> Theme: a dark **code-editor** annotation shell in a violet-dusk palette — activity rail, a dirty-dot file tab, a live `annotation.json` pane, and a bottom status bar with a real linter's **problems** count. The same multi-view authoring tool a developer would meet it as: editing a record *file*, not filling a web form.
> Archetype: eval-interface (annotation **authoring / dataset-QA** sub-genre).
> Use case: the same multi-view VQA refinement as `daylight-studio.md`, reframed as an IDE — edit the form on the right, watch the `annotation.json` pane + problems count update live, then Save / Flag / Finalize from the status bar.
> Base themes: theme-park.md `spec-minimal` (calm, low-distraction) + `dense-grid-shop` (snappy instant state) — rendered as a violet-dusk editor shell. A light "studio" sibling of the same tool lives in `daylight-studio.md` (not required to use this spec).
> Icons: Lucide (ISC), stroke 1.5–1.75px — line-style SVG only. No emoji.
> Technique note: a fixed-viewport editor shell (rail · tabs · workspace · status bar) hosting the same authoring form; stimuli are pre-baked static SVG plates. Borrow the IDE *pattern* — never a specific editor's chrome; the palette, spacing, and tokens are our own.

## 0. Motion & 3D Capability

| Field | Value |
|---|---|
| Highest tier | **0 — native** (vanilla JS + CSS). **No 3D**, no motion library — an editor is fast and out of the way, not theatrical. |
| Libraries | none — vanilla JS; CSS transitions ~120ms only |
| The motion idea | **Editor restraint.** The shell paints **fully on load with no entrance animation** (screenshot-ready by construction). Motion is only functional micro-feedback: a soft hover lift on the preview view cards, the task-type popover, a field-focus glow, and a slide-fade toast. Everything a real editor shows instantly stays instant — the tab's **dirty dot**, the status-bar **problems** count, the status dot, and the live `annotation.json` pane all update on the keystroke, never animated. |
| The 3D idea | None — Tier 2 excluded. The four camera views are pre-baked static SVG line-art plates, never live WebGL. |
| Reduced-motion | The few transitions off; instant state is unaffected; the toast appears without transition. |
| WebGL fallback | N/A (no WebGL). |
| Screenshot-readiness | No load entrance → the full shell renders statically on first paint, compliant by construction. |
| Single theme | Dark violet-dusk only. This theme is not a light+dark toggle; the light counterpart is its own spec (`daylight-studio.md`). |
| Task flow (static demo) | One sample at a time. Changing the **task type** swaps the question template, options, referenced views, and paired preview; lint + the JSON pane + the problems count track every edit. Workflow advances the status dot **Needs review → Cross-checking** (Flag) **→ Finalized** (Finalize); the dirty/unsaved indicator clears on Save and Finalize. |

## 1. Principles

| # | Principle | Implementation |
|---|---|---|
| 1 | The record **is** a file | The annotation is `annotation.json`; a dirty-dot tab, a live JSON pane, and a problems count make editing feel like editing source |
| 2 | Live problems, never a gate | Guideline lint surfaces as a status-bar **problems** count (click to jump to the hints) — it informs, it does not block |
| 3 | Dark, dense, violet | Deep violet-dusk surfaces; **one** violet accent for selection/active; syntax tints (key / string / number) appear **only** inside the JSON pane |
| 4 | Instant editor feel | Everything a code editor shows immediately is instant here; motion is reserved for hover / popover / toast |
| 5 | One scene, many synchronized views | A Preview panel shows every camera view; the active task dims the unreferenced ones; identity chips trace one person across views |

## 2. Color Tokens

| Token | Value | Usage |
|---|---|---|
| `--bg` | #15121E | App background (rail, tab bar, status bar) |
| `--surface` | #1E1A2B | Panels |
| `--surface-2` | #271F39 | Inputs, hover rows, chips, tabs |
| `--editor` | #131019 | View plates, JSON pane, focused-field well |
| `--line` #322A47 · `--line-soft` #2A2440 | — | Borders, dividers |
| `--text` | #E7E2F3 | Primary text |
| `--text-muted` | #ADA4C6 | Secondary text, panel-head labels |
| `--text-faint` | #8B82A8 | Labels, ticks, placeholders, disclaimer |
| `--accent` | #A78BFA | Selected answer, active chip/field, count, rail marker (violet) |
| `--accent-bright` | #C4B5FD | Hot identity trace, "selected" option label, focus ring |
| `--accent-deep` | #7C5CFF | Primary button (Finalize), avatar |
| `--accent-soft` | rgba(167,139,250,.14) | Selected/active tint, focus glow |
| Syntax (JSON pane only) | key #7DCFFF · string #A6E3A1 · number #E8B36B | — |
| `--warn` #FF8F6B · `--warn-soft` rgba(255,143,107,.12) | — | Lint warnings, problems-count "has", remove-option hover |

Focus ring (keyboard): `outline:2px solid var(--accent-bright); outline-offset:2px`. Focused field adds a 3px `--accent-soft` glow.
Radius: panel 12px · option/field 8–10px · pill 9999px. Dark shell — popovers/toast use `0 16px 40px rgba(0,0,0,.45)`, no light shadows.

## 3. Typography

| Role | Font (SIL OFL) | Spec |
|---|---|---|
| UI / body | Space Grotesk | 15px / 1.5; panel heads + eyebrows 11px mono uppercase +0.08em, faint |
| Count readout | JetBrains Mono | 30px / 600, violet |
| Stimulus / question / options | Space Grotesk | 15px / 1.55 in the editor |
| Numerals, ids, file/tab names, JSON, view badges, status bar, option letters | JetBrains Mono | 12–13px, tabular |

## 4. Layout

- **Fixed-viewport shell** (`100vh`, body does not scroll):
  - **Activity rail** (48px): Explorer · Search · **Annotate** (active, with a left accent marker) · Checks · spacer · account avatar.
  - **Tab bar** (42px): `annotation.json` tab with a **dirty dot** + close glyph · breadcrumb (study › bench › `SPL-NNNN`) · spacer · prev/next.
  - **Workspace** (the only scroll region, 2 columns ~`1fr / 1.08fr`):
    - **Left**: Preview panel (count hero + identity chips + 2×2 synchronized **view cards**) → live `annotation.json` panel.
    - **Right**: Sample panel → Question & options panel → Quality panel (checklist + paired).
  - **Status bar** (38px): status dot + label · **problems** count (click to jump) · unsaved indicator · spacer · Save · Flag · Finalize.
- **Responsive**: single column < 1100px; views stack 1-up, fields stack, and the status bar wraps (buttons go full-width) < 768px.
- **Disclaimer**: a muted mono footer line at the bottom of the scrolling workspace (mandated fictional-content text) — keeps the fixed shell intact.

## 5. Components

| Component | Spec |
|---|---|
| Activity rail | icon buttons with an active left-marker; account avatar pinned to the bottom |
| File tab | mono `annotation.json` with a dirty dot (filled when unsaved) + close glyph; breadcrumb beside it |
| Panel | titled head (mono uppercase) + body; optional inline controls in the head |
| Count hero | violet mono count of "identities tagged" + identity chips |
| Identity chips | one per person; shows which views they appear in; click toggles a cross-view **trace** |
| View card | dark plate (placeholder SVG), mono sync badge with a static halo, "not referenced" dim overlay, soft hover lift |
| Editable meta fields | inline-edit inputs (index, scene, dataset) with a pencil affordance; image-set read-only mono |
| Task-type select | custom listbox button → fixed popover with check-marked options; switches template + views + paired |
| Question editor | auto-grow textarea, inline-edit styling, pencil affordance |
| Options editor | mark-correct radio, editable text, remove; "Add option"; **≥2 options enforced** |
| Live lint | inline hints (amber warn / green "ready") **and** a status-bar problems count |
| Live `annotation.json` pane | the form mirrored as syntax-colored JSON in a dedicated panel marked "live" |
| Quality checklist | toggleable rows (clarity, grammar, accuracy, distractor, no-hallucination) |
| Paired preview | rephrased counterpart + options for paired tasks; explicit empty-state for counting |
| Status bar | status dot, problems count (click→jump), unsaved indicator, Save / Flag / Finalize |
| Toast | bottom-center confirmation on Save / Flag / Finalize / guard messages |

## 5b. Genre components — REQUIRED

| # | Required block | Notes |
|---|---|---|
| 1 | Editor shell | activity rail · file tab with dirty state · status bar |
| 2 | Multi-view preview panel | ≥3 synchronized views, referenced/dimmed, sync badge |
| 3 | Identity trace | chips that highlight one person across the views (counting tasks) |
| 4 | Editable sample metadata | index, scene, dataset, task-type selector, image set |
| 5 | Question editor | editable draft question |
| 6 | Options editor | mark-correct, edit, add/remove, ≥2 enforced |
| 7 | Live lint as a problems count | status-bar count (click to jump) + inline hints |
| 8 | Quality checklist | per-criterion toggles |
| 9 | Paired-question preview | rephrased counterpart, or an explicit empty-state |
| 10 | Live `annotation.json` pane | the form mirrored as syntax-highlighted JSON |
| 11 | Workflow + status | Save / Flag / Finalize in the status bar; dirty/unsaved + Needs → Cross → Final |
| 12 | Toast feedback | confirms each workflow action |
| 13 | Footer disclaimer | mandatory fictional-content text (here: at the foot of the workspace) |

## 6. Motion (detailed)

| Target | Effect | Tier / technique |
|---|---|---|
| Page enter | **none** — the shell paints final on first load | — (screenshot-ready) |
| Selection / active, dirty dot, problems count, status dot, JSON pane | instant | — / state |
| View card hover | translateY(-2px) | 0 / CSS transition ~120ms |
| Field / option / chip hover & focus | border / bg ease; focus 3px accent glow | 0 / CSS ~120ms |
| Task-select popover | opacity + 4px rise | 0 / CSS keyframe `pop` ~140ms |
| Chevron rotate / pencil fade | rotate / fade on hover | 0 / CSS ~150ms / ~120ms |
| Identity trace | non-matching figures dim to ~18% | — / state (instant) |
| Toast | slide + fade in/out | 0 / CSS ~180ms |
| Reduced motion | the few transitions off; instant state unaffected | — |

## 7. 3D

Not applicable — Tier 2 excluded. Camera views are pre-baked static SVG plates so authoring stays fast and the shell stays screenshot-safe.

## 8. Don't

- No entrance animation — the editor is screenshot-ready on first paint; reserve motion for hover / popover / toast only.
- No syntax tints outside the JSON pane; chrome stays violet-on-dusk neutral with **one** violet accent for active/selected.
- Don't clone any specific editor's exact chrome — borrow the rail / tab / status-bar **pattern**; the violet tokens, spacing, and type are our own.
- The problems count **informs**, it never blocks; Finalize still requires a marked answer.
- No pure-black surfaces — violet-dusk only; never swap the single violet accent for a saturated primary.
- No real datasets / methods / reviewers — fictional CatTower canon only (Kitty Park, Ya-ong Kim, Calico Lee; the Whisker-Exo dataset; Multi-View Bench).

---

## CSS tokens

```css
:root{
  --bg:#15121E; --surface:#1E1A2B; --surface-2:#271F39; --editor:#131019;
  --line:#322A47; --line-soft:#2A2440;
  --text:#E7E2F3; --text-muted:#ADA4C6; --text-faint:#8B82A8;
  --accent:#A78BFA; --accent-bright:#C4B5FD; --accent-deep:#7C5CFF; --accent-soft:rgba(167,139,250,.14);
  --syn-key:#7DCFFF; --syn-string:#A6E3A1; --syn-number:#E8B36B; --syn-keyword:#C792EA;
  --warn:#FF8F6B; --warn-soft:rgba(255,143,107,.12);
  --font-ui:"Space Grotesk",system-ui,-apple-system,sans-serif;
  --font-mono:"JetBrains Mono",ui-monospace,SFMono-Regular,Menlo,monospace;
}
@media (prefers-reduced-motion:reduce){ *{ transition:none!important; animation:none!important } }
```
