# eval-interface-image.md

> Theme: the image-annotation sibling of `eval-interface` — the same calm slate / indigo keyboard-first workbench shell, but the stimuli are **self-made false-colour renders** drawn on `<canvas>`, not text. Three image judgment patterns in one shell: pairwise reconstruction A/B, per-dimension image-quality Likert, and drag-to-draw **bounding-box** region labelling.
> Archetype: eval-interface (image-annotation variant).
> Use case: reconstruction / generation QA — pick the recon closer to a reference view, rate a candidate's geometry/texture/artifacts, and box + label render artifacts. Progress, dwell-guarded submit, skip-with-reason, completion summary, light + dark.
> Base themes: theme-park.md `dense-grid-shop` (keyboard focus discipline, snappy instant state) + `spec-minimal` (calm, low-distraction surfaces), rendered as a slate / indigo task shell. **Parent: `eval-interface.md`** — shares the shell, dock, dwell guard, drawer, progress, keyboard model, and dark mode; this spec swaps text stimuli for image stimuli and adds the bounding-box pattern.
> Icons: Lucide (ISC), stroke 2px — line-style SVG only. No emoji.
> Technique note: stimuli are **deterministic Canvas2D renders** (seeded RNG → reproducible blobs + point-cloud + baseline artifacts), so the page ships zero external images and stays license-clean and screenshot-stable. Borrow techniques, never a single composition.

## 0. Motion & 3D Capability

| Field | Value |
|---|---|
| Highest tier | **0 — native** (vanilla JS + CSS + Canvas2D). **No 3D**, no motion library — the tool's job is fast image judgment, not spectacle. |
| Libraries | none — vanilla JS; CSS transitions (~150ms); Canvas2D for stimuli |
| The motion idea | Keyboard-first item flow (selecting fills instantly; a ~3s **dwell guard** before Submit unlocks discourages reflexive clicking; Submit / Skip advance the item with a toast; live session timer ticks, pausing when the tab is hidden; completion summary ends the batch). Image-specific: pairwise response images **zoom-on-hover** (~200ms `scale(1.06)`); a box is drawn by dragging a dashed ghost rectangle that commits on pointer-up (instant). |
| The 3D idea | None — Tier 2 excluded. Stimuli are **self-made false-colour Canvas2D renders** standing in for 3D reconstructions: a seeded RNG paints colour blobs + a point-cloud, the "baseline" variant is degraded (blur + lower alpha) and seeded with bright floaters so the Regions pattern has artifacts to box. `devicePixelRatio` is capped at 2; canvases repaint debounced on resize. |
| Reduced-motion | All transitions/animations off; the dwell countdown collapses to 0 (instant unlock); image zoom-on-hover off; the timer still ticks; canvases render at their final state on first paint. |
| WebGL fallback | N/A — Canvas2D, not WebGL. (No feature-detect needed; Canvas2D is universal. DPR still capped ≤2.) |
| Dark mode | Light + dark via CSS-variable token sets; **follow `prefers-color-scheme` by default**, with a header toggle that overrides (persisted to `localStorage`, applied before paint via a head script). Bounding-box label colours are theme-agnostic mid tones so chips and boxes read on both surfaces; the toast stays fixed-dark. |
| Screenshot-readiness | All canvases paint statically on load (`paintAll()` at init, again per item advance); no load-time entrance animation. The hero (Pairwise pane) reads as final on first paint. |
| Task flow (static demo) | A shared item counter (`Item N / total`) + progress bar; each **Submit** or **Skip** increments the item, resets the active pattern's inputs, repaints stimuli, and re-arms the dwell guard. Reaching `total` shows a **completion summary** (submitted / skipped / session time) with a restart. The three patterns share the shell via header tabs (Pairwise / Likert / Regions). |

## 1. Principles

| # | Principle | Implementation |
|---|---|---|
| 1 | One judgment at a time | The current stimulus image(s) + response controls own the viewport; a fixed bottom dock holds the verdict + Submit |
| 2 | Keyboard does everything | Number keys select / arm labels, Enter submits, S skips, N marks "no artifacts", ? opens help; mouse is for box-drawing and optional elsewhere |
| 3 | Calm, not flashy | Slate surfaces, one indigo accent for active/selected; transitions ~150ms; image cards sit on a near-black plate so renders pop without chrome competing |
| 4 | No accidental submits | Submit is disabled until a valid response exists **and** a short dwell guard elapses; skipping requires a reason |
| 5 | Multiple patterns, one shell | Pairwise / Likert / Regions share the header, dock, dwell guard, drawer, progress, and keyboard model |
| 6 | Self-made imagery only | Every stimulus is a deterministic Canvas2D render — no external/stock/marketplace images; the page is single-file and license-clean |

## 2. Color Tokens

| Token | Value (light) | Value (dark) | Usage |
|---|---|---|---|
| `--surface-page` | #F8FAFC | #0B1120 | App background |
| `--surface-card` | #FFFFFF | #111827 | Cards, header, dock, drawer |
| `--surface-sunken` | #F1F5F9 | #1E293B | Prompt card, inputs, key chips, tab track |
| `--border-default` | #E2E8F0 | #1F2937 | 1px rules / card borders |
| `--border-strong` | #CBD5E1 | #334155 | Control outlines (buttons, scale) |
| `--text-primary` | #0F172A | #F1F5F9 | Headings, stimulus labels |
| `--text-body` | #334155 | #CBD5E1 | Body |
| `--text-muted` | #64748B | #94A3B8 | Labels, meta, counts |
| `--accent` | #4F46E5 | #6366F1 | Selected choice, active scale/tab, progress, focus (indigo) |
| `--accent-soft` | #EEF2FF | #20264A | Hover wash, selected-card tint, pick glow |
| `--success` · `--warning` · `--danger` | #16A34A · #D97706 · #DC2626 | #22C55E · #F59E0B · #F87171 | Rated check · attention · validation/remove |

Image-plate background: `#0b0d12` (both themes — renders sit on a constant dark stage so judgments aren't biased by theme).
Bounding-box label palette (theme-agnostic, read on both): floater `#EC4899` · blur / ghosting `#3B82F6` · wrong colour `#F59E0B`.
Focus ring (keyboard): `outline:2px solid var(--accent); outline-offset:2px`.
Radius: control 8px · card 12px · modal 16px · pill 9999px. Shadows: card / raised / modal (deeper, darker alphas in dark mode).

## 3. Typography

| Role | Font (SIL OFL) | Spec |
|---|---|---|
| UI / body | IBM Plex Sans | 14px / 1.57; section labels 12px uppercase +0.06em; study name 600 |
| Prompt / dimension question | IBM Plex Sans | 16px — generous reading size |
| Numerals, ids, timer, scale buttons, keys, image captions, box coords | JetBrains Mono | 10–14px, tabular |

## 4. Layout

- **Sticky header** (56px): study name · `Item N / total` (mono) · live timer · pattern **tabs** (Pairwise / Likert / Regions) · Instructions · theme toggle. A 4px progress bar sits on top; an inline error **banner** drops below it on validation failure.
- **Canvas** (max 1200px): the active pattern pane.
  - *Pairwise*: a centered reference image card (max 520px) above a 2-col grid of selectable Reconstruction A / B cards.
  - *Likert*: a 2-col reference + candidate-under-review image row, then stacked dimension cards.
  - *Regions*: armable label bar → one large stage image with a crosshair drawing overlay → box list with coordinates.
- **Fixed bottom dock** (≥72px): a per-pattern row with verdict controls, Skip (with reason menu), and the primary Submit. The dock swaps with the tab.
- **Drawer** (right, 420px): per-pattern instructions + payment/contact + fictional disclaimer.
- **Mobile (<768px):** desktop-only notice — box drawing needs a pointer and width.

## 5. Components

| Component | Spec |
|---|---|
| Image card | rounded plate (`#0b0d12`), full-bleed `<canvas>` at 16:10, a mono caption chip top-left (`REFERENCE` / `A` / `B` / `CANDIDATE`) |
| Pairwise response | image card + a method tag pill (bottom-left); selecting adds a 2px accent `pick` border + soft glow + a round check (top-right); whole card is clickable (mirrors the dock choice) |
| Confidence segment | appears after a choice; Low / Medium / High; required before submit |
| Likert dimension card | name + question + a 1–4 `radiogroup` with end anchors; rated cards get an accent left-rail + check; dock shows "n of 3 rated" |
| Region stage | image card + an absolutely-positioned crosshair `overlay`; pointer-drag draws a dashed ghost, commits to a `bbox` on pointer-up (ignores tiny drags) |
| Label chips | armable chips keyed 1–3 (floater / blur / wrong colour); arming one colours it and switches the overlay to crosshair |
| Bounding box | coloured 2px border + label tag + a remove (`×`) handle; hovering its list row outlines it |
| Box list | one mono row per box: swatch · label · `x,y · w×h` (percent coords) · remove |
| "No artifacts" toggle | dock button (key `N`); mutually exclusive with drawn boxes (confirms before clearing) |
| Dock buttons | Submit (primary, dwell-guarded, `Enter`), Skip (`S`, opens reason menu), per-pattern verdict controls with key chips |
| Dwell guard | Submit shows a `(3s…2s…1s)` countdown before it unlocks; collapses to instant under reduced-motion |
| Skip menu | popover: "Image not loading / Cannot judge / Other" → records a skip + advances |
| Toast / banner | toast confirms record + next item; red banner for validation (e.g. missing confidence) |
| Completion summary | submitted / skipped / session-time tiles + restart |
| Drawer (instructions) | per-pattern how-to + payment/contact + fictional disclaimer |
| Theme toggle | header control; persists light/dark, applied before paint |

## 5b. Genre components — REQUIRED

| # | Required block | Notes |
|---|---|---|
| 1 | Sticky header | study name, `Item N / total`, live session timer, pattern tabs, Instructions, theme toggle |
| 2 | Progress bar | advances on each submit/skip |
| 3 | Image pairwise | reference card + Reconstruction A / B image cards + choose (A / Tie / B) + confidence |
| 4 | Image-quality Likert | reference + candidate image row + ≥3 dimensions (geometry / texture / artifacts), each a 1–4 scale with anchors |
| 5 | Region / bounding-box | armable labels + drag-to-draw boxes on the image + box list with coords + "no artifacts" |
| 6 | Per-pattern dock | primary Submit + Skip, keyboard-labelled |
| 7 | Dwell guard | Submit unlocks only after a short countdown |
| 8 | Skip-with-reason | menu of reasons, not a silent skip |
| 9 | Instructions drawer | per-pattern guidance + payment/contact + disclaimer |
| 10 | Completion summary | submitted / skipped / session time + restart |
| 11 | Keyboard model | 1–3 / Enter / S / N / ? |
| 12 | Self-made stimuli | deterministic Canvas2D renders (seeded RNG); no external images |
| 13 | Dark mode | `prefers-color-scheme` + persisted toggle |
| 14 | Footer disclaimer | mandatory fictional-content text (here: in the instructions drawer) |

## 6. Motion (detailed)

| Target | Effect | Tier / technique |
|---|---|---|
| Selection / active state | instant accent fill / pick border | — / class toggle |
| Hover (buttons, scale, tabs) | ~150ms background / border ease | 0 / CSS transition |
| Pairwise image hover | `scale(1.06)` zoom ~200ms (cards marked `zoom`) | 0 / CSS transform |
| Box drawing | dashed ghost follows the pointer, commits on up | 0 / JS pointer events (instant) |
| Submit dwell guard | countdown then unlock | 0 / JS timer (instant under reduced-motion) |
| Item advance | toast in/out, progress width step, canvases repaint | 0 / CSS + Canvas2D |
| Drawer / skip menu | slide / fade ~150ms | 0 / CSS transform |
| Reduced motion | all transitions + dwell + image zoom collapse to 0; timer still ticks; canvases at final state | — |

## 7. 3D

Not applicable — Tier 2 excluded. Stimuli are **self-made false-colour Canvas2D renders** (seeded, deterministic) standing in for 3D reconstructions, so judgment stays fast and the page stays screenshot-stable and license-clean. DPR capped ≤2; repaint debounced on resize.

## 8. Don't

- No external / stock / marketplace images — **every stimulus is a self-made deterministic Canvas2D render**. Treat exactly like the "self-made SVG only" rule.
- No motion library, no 3D, no decorative animation — this is a tool; transitions are functional (~150ms) and image zoom-on-hover is the only flourish.
- No accent beyond the active/selected state, progress, and focus; chrome stays slate/neutral. Bounding-box label colours are semantic only.
- No submit without a valid response **and** the dwell guard; no silent skip (always capture a reason).
- No mixing two patterns in one verdict; the tabs are separate judgment modes.
- No real datasets / methods / metrics / workers — fictional CatTower canon only (Kitty Park, Ya-ong Kim, Calico Lee; CT-Scenes; methods WhiskerSplat-L / PawSplat / FelineGS; study CT-2026-019).

---

## CSS tokens

```css
:root{
  --surface-page:#F8FAFC; --surface-card:#FFFFFF; --surface-sunken:#F1F5F9;
  --border-default:#E2E8F0; --border-strong:#CBD5E1;
  --text-primary:#0F172A; --text-body:#334155; --text-muted:#64748B; --text-inverse:#F8FAFC;
  --accent:#4F46E5; --accent-hover:#4338CA; --accent-soft:#EEF2FF;
  --success:#16A34A; --warning:#D97706; --danger:#DC2626; --danger-soft:#FEF2F2;
  --plate:#0b0d12;                       /* constant image stage, both themes */
  --bb-floater:#EC4899; --bb-blur:#3B82F6; --bb-color:#F59E0B;
  --radius-control:8px; --radius-card:12px; --radius-modal:16px; --radius-pill:9999px;
  --shadow-card:0 1px 2px rgba(15,23,42,.06);
  --shadow-raised:0 4px 12px rgba(15,23,42,.10);
  --shadow-modal:0 16px 48px rgba(15,23,42,.18);
  --font-sans:"IBM Plex Sans",system-ui,sans-serif; --font-mono:"JetBrains Mono",monospace;
}
:root[data-theme="dark"]{
  --surface-page:#0B1120; --surface-card:#111827; --surface-sunken:#1E293B;
  --border-default:#1F2937; --border-strong:#334155;
  --text-primary:#F1F5F9; --text-body:#CBD5E1; --text-muted:#94A3B8;
  --accent:#6366F1; --accent-hover:#818CF8; --accent-soft:#20264A;
  --success:#22C55E; --warning:#F59E0B; --danger:#F87171; --danger-soft:#2A1622;
  --shadow-card:0 1px 2px rgba(0,0,0,.4); --shadow-raised:0 6px 16px rgba(0,0,0,.5); --shadow-modal:0 18px 50px rgba(0,0,0,.6);
}
/* same dark set applied via @media (prefers-color-scheme:dark) for :root:not([data-theme="light"]) */
@media (prefers-reduced-motion:reduce){ *{ transition:none!important; animation:none!important } }
```
