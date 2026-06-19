# daylight-studio.md

> Theme: a bright, paper-surfaced annotation **studio** — soft layered shadows, rounded cards, one indigo "signal" accent with a single cyan **live-sync** signal on the synchronized multi-view panel. A calm scroll-document workbench for *authoring and refining* benchmark items, not rating them.
> Archetype: eval-interface (annotation **authoring / dataset-QA** sub-genre).
> Use case: human refinement of an auto-generated multi-view VQA item — edit the question + options, mark the correct answer, run live guideline lint, tick a quality checklist, preview the paired/rephrased counterpart, inspect the stored JSON, then Save / Flag / Finalize.
> Base themes: theme-park.md `spec-minimal` (calm low-distraction surfaces) + `dense-grid-shop` (snappy instant state) — rendered as a bright indigo/paper product shell. A dark IDE sibling of the same tool lives in `dusk-editor.md` (not required to use this spec).
> Icons: Lucide (ISC), stroke 1.5–1.8px — line-style SVG only. No emoji.
> Technique note: a reviewer-facing authoring workbench that sets a sticky multi-view media column beside a live-validated form; stimuli are pre-baked SVG placeholder plates, never live 3D. Borrow techniques, never a single composition.

## 0. Motion & 3D Capability

| Field | Value |
|---|---|
| Highest tier | **0 — native** (vanilla JS + CSS). **No 3D**, no motion library — the job is fast, confident authoring, not spectacle. |
| Libraries | none — vanilla JS; CSS transitions ~120ms only |
| The motion idea | **Settle, then stay.** On load the workspace rises into place **once** (cards fade + 8px rise, 40–200ms stagger, ~0.4s); after that every change is instant — marking an answer, editing options, lint + the stored JSON re-render live on each keystroke. Synchronized view cards lift softly on hover; identity chips **trace** a person across the views by dimming non-matches; a toast confirms each workflow action. |
| The 3D idea | None — Tier 2 excluded. The four camera views are pre-baked static SVG line-art plates, never live WebGL. |
| Reduced-motion | Entrance + all transitions off → the final layout renders immediately; identity-trace dimming still applies (instant state); the toast appears without transition. |
| WebGL fallback | N/A (no WebGL). |
| Screenshot-readiness | The entrance is one-time and settles to the exact resting layout; capture should emulate `prefers-reduced-motion: reduce` (or capture post-settle) so the hero reads as final on load. Keep the entrance subtle — it must never gate legibility. |
| Single theme | Light only (paper/indigo). This theme is not a light+dark toggle; the dark counterpart is its own spec (`dusk-editor.md`). |
| Task flow (static demo) | One sample at a time. Changing the **task type** swaps the question template, options, referenced views, and paired preview; the live lint + JSON track every edit. Workflow advances the status pill **Needs review → Cross-checking** (Flag) **→ Finalized** (Finalize, which also steps the progress counter). |

## 1. Principles

| # | Principle | Implementation |
|---|---|---|
| 1 | Author, don't just judge | The reviewer edits the generated draft — question, options, correct mark — so the tool's center is an editable form, not a single verdict button |
| 2 | Validate as you type | Live lint surfaces guideline issues inline; the stored JSON updates on every keystroke — nothing is hidden until submit |
| 3 | One scene, many synchronized views | A sticky media column shows every camera view; the active task dims the unreferenced ones; identity chips trace one person across views |
| 4 | Calm and bright | Paper surfaces, soft layered shadows, **one** indigo accent for selection/active **plus one** cyan live-sync signal; transitions ~120ms, never attention-grabbing |
| 5 | Confident finalize | Workflow is explicit — Save draft → Flag for cross-check → Finalize; the status pill and progress counter always reflect state |

## 2. Color Tokens

| Token | Value | Usage |
|---|---|---|
| `--paper` | #F3F5F7 | App background |
| `--surface` | #FFFFFF | Cards, app bar, fields, chips |
| `--surface-sunken` | #EDF0F3 | Sunken wells, "needs review" pill, hover wash |
| `--ink` | #11151A | Headings, body, stimulus text |
| `--ink-muted` | #5B6671 | Secondary text, meta |
| `--ink-faint` | #9AA4AD | Labels, hints, placeholders |
| `--hairline` | #E3E7EB | 1px rules / card borders |
| `--stage` | #0B0D10 | View canvas (dark media plate), JSON pane bg |
| `--signal` | #3D5AFE | Selected answer, active chip/field, count hero, focus (indigo) |
| `--signal-ink` | #2238C9 | Indigo text on light (ok hint, paired correct) |
| `--signal-soft` | #ECEEFF | Selected/active tint, hover wash |
| `--live` | #36E3FF | **Only** second accent — the live-sync badge + hot identity trace |
| `--warn` #B26A00 · `--warn-soft` #FBF3E2 | — | Lint warnings, remove-option hover |

Focus ring (keyboard): `outline:2px solid var(--signal); outline-offset:2px`. Focused field adds a 3px `rgba(61,90,254,.12)` glow.
Radius: card 14px · button 10px · chip/field 8px. Shadows: rest `0 1px 2px rgba(17,21,26,.04)` · raise adds `0 10px 28px rgba(17,21,26,.06)`.

## 3. Typography

| Role | Font (SIL OFL) | Spec |
|---|---|---|
| UI / body | Figtree | 15px / 1.5; section eyebrows 11px mono uppercase +0.08em, faint |
| Count hero | Figtree | 38px / 800, tabular numerals, indigo |
| Stimulus / question / options | Figtree | 15px / 1.55 in the editor; generous reading size |
| Numerals, ids, scene codes, JSON, view badges, option letters | JetBrains Mono | 12–14px, tabular |

## 4. Layout

- **Sticky app bar** (56px): brand (logo + "Capture") · breadcrumb (study / bench / `annotate`) · spacer · progress pill (`N / total finalized`, mono) · reviewer avatar. Translucent paper with blur.
- **Sample header row**: title + id line (`SPL-NNNN` · scene code · status pill) · contributor avatars (reviewer + cross-checkers) · prev/next icon buttons.
- **Two-column grid** (max 1320px, `~5.2fr / 4.8fr`):
  - **Left — sticky media column**: count hero (identities tagged + identity chips) → reference line → 2×2 synchronized **view cards**.
  - **Right — scrolling panel**: Sample meta card → Question & options card → Quality card (checklist + paired) → collapsible Stored record → Workflow bar.
- **Responsive**: single column < 1100px (media un-sticks); views stack 1-up and fields stack < 768px; breadcrumb/progress pill hide at narrow widths.
- **Footer**: mandated fictional-content disclaimer.

## 5. Components

| Component | Spec |
|---|---|
| App bar | brand · breadcrumb · progress pill · avatar; sticky, translucent + blur |
| Sample header + status pill | title, id/scene line, status pill (needs / cross / final), contributors, prev/next |
| Count hero | big indigo tabular count of "identities tagged" + a hint to trace a person across views |
| Identity chips | one per person; shows which views they appear in; click toggles a cross-view **trace** |
| View card | dark media plate (placeholder SVG), mono sync badge with a static cyan halo, "Not referenced" dim overlay when the task ignores it, soft hover lift |
| Editable meta fields | inline-edit inputs (index, scene, dataset) with a pencil affordance on hover; image-set is read-only mono |
| Task-type select | custom listbox button → fixed popover with check-marked options; switches template + views + paired |
| Question editor | auto-grow textarea, inline-edit styling, pencil affordance |
| Options editor | rows with a mark-correct radio (check when selected), editable text, remove button; "Add option"; **≥2 options enforced** |
| Live lint | inline hints — amber warnings (empty/dup/vague/missing-answer/count-mismatch) or one indigo "ready" line |
| Quality checklist | toggleable rows (clarity, grammar, accuracy, distractor, no-hallucination) |
| Paired preview | the rephrased counterpart + its options for paired tasks; an explicit empty-state for counting |
| Stored record | `<details>` holding the live, syntax-colored `annotation.json` mirroring the form |
| Workflow bar | Save draft (ghost) · Flag for discussion (ghost) · Finalize answer (primary) |
| Toast | bottom-center confirmation on Save / Flag / Finalize / guard messages |

## 5b. Genre components — REQUIRED

| # | Required block | Notes |
|---|---|---|
| 1 | Sample header | id, scene, status pill, progress, contributors |
| 2 | Multi-view media panel | ≥3 synchronized views, referenced/dimmed, sync badge |
| 3 | Identity trace | chips that highlight one person across the views (counting tasks) |
| 4 | Editable sample metadata | index, scene, dataset, task-type selector, image set |
| 5 | Question editor | editable draft question |
| 6 | Options editor | mark-correct, edit, add/remove, ≥2 enforced |
| 7 | Live lint | guideline validation surfaced inline as you type |
| 8 | Quality checklist | per-criterion toggles |
| 9 | Paired-question preview | rephrased counterpart, or an explicit empty-state |
| 10 | Stored record | live, syntax-highlighted JSON mirroring the form |
| 11 | Workflow + status | Save / Flag / Finalize with Needs → Cross → Final transitions |
| 12 | Toast feedback | confirms each workflow action |
| 13 | Footer disclaimer | mandatory fictional-content text |

## 6. Motion (detailed)

| Target | Effect | Tier / technique |
|---|---|---|
| Page enter | cards fade + rise 8px, 40–200ms stagger, ~0.4s ease | 0 / CSS keyframe `rise` |
| Selection / active (answer mark, chip on, field focus) | instant accent fill | — / class toggle |
| View card hover | translateY(-2px) + shadow raise | 0 / CSS transition ~120ms |
| Field / button / chip hover & focus | border / bg / shadow ease; focus 3px accent glow | 0 / CSS ~120ms |
| Task-select popover | opacity + 4px rise | 0 / CSS keyframe `pop` ~140ms |
| Chevron / `<details>` disclosure | rotate | 0 / CSS ~150ms |
| Pencil affordance | fade in on field hover | 0 / CSS ~120ms |
| Identity trace | non-matching figures dim to ~18% | — / state (instant) |
| Toast | slide + fade in/out | 0 / CSS ~180ms |
| Reduced motion | entrance + all transitions off; final state renders; traces/toasts instant | — |

## 7. 3D

Not applicable — Tier 2 excluded. Camera views are pre-baked static SVG plates so authoring stays fast and screenshot-safe.

## 8. Don't

- No motion library, no 3D, no decorative animation — the entrance settles **once**; everything after is instant state + ~120ms functional transitions.
- No accent beyond indigo selection/active + the **single** cyan live-sync signal; chrome stays paper/ink neutral. Lint colors are semantic only (amber warn / indigo ok).
- Don't animate the live-sync badge into a pulse — it is a **static** halo; a pulse would read as "recording," which this is not.
- No Finalize without a marked answer; lint never blocks typing, but the checklist + status pill make readiness explicit.
- No real datasets / methods / reviewers — fictional CatTower canon only (Kitty Park, Ya-ong Kim, Calico Lee; the Whisker-Exo dataset; Multi-View Bench).

---

## CSS tokens

```css
:root{
  --paper:#F3F5F7; --surface:#FFFFFF; --surface-sunken:#EDF0F3;
  --ink:#11151A; --ink-muted:#5B6671; --ink-faint:#9AA4AD;
  --hairline:#E3E7EB; --stage:#0B0D10; --stage-soft:#16191E;
  --signal:#3D5AFE; --signal-ink:#2238C9; --signal-soft:#ECEEFF; --live:#36E3FF;
  --warn:#B26A00; --warn-soft:#FBF3E2;
  --r-card:14px; --r-chip:8px; --r-btn:10px;
  --sh-rest:0 1px 2px rgba(17,21,26,.04);
  --sh-raise:0 1px 2px rgba(17,21,26,.04), 0 10px 28px rgba(17,21,26,.06);
  --font-ui:"Figtree",system-ui,-apple-system,sans-serif;
  --font-mono:"JetBrains Mono",ui-monospace,SFMono-Regular,Menlo,monospace;
}
@media (prefers-reduced-motion:reduce){ *{ animation:none!important; transition:none!important } }
```
