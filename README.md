# research-designer (Claude Code plugin)

**No time to design it. Too proud to ship it ugly.**

A pack of **design skills for coding agents.** Describe the page you're building and
Claude Code picks the right design spec, builds one self-contained HTML file that follows
it exactly — motion and 3D included — then audits the result against the spec.

This is the **plugin distribution** of [`research-designer`](https://github.com/meow-at-me/research-designer).
Live interactive gallery: **https://meow-at-me.github.io/research-designer/**

## Install

```text
# community marketplace (once listed):
claude plugin install research-designer@claude-community

# or add this repo as a marketplace:
/plugin marketplace add meow-at-me/research-designer-plugin
/plugin install research-designer@meow-at-me

# or run straight from a clone, no install:
claude --plugin-dir ./research-designer-plugin
```

## What it provides

Six **skills** route "what am I building" to the right spec — triggered automatically when you
describe the page, or invoked directly as `/research-designer:<skill>`:

| Skill | Builds |
|---|---|
| `research-project-page` | Paper / project landing page |
| `scroll-data-story` | Scroll-driven data essay |
| `experiment-dashboard` | Metrics / experiment dashboard (8 variants) |
| `eval-interface` | Annotation / rating / dataset-QA UI (incl. image variant) |
| `research-poster` | Conference poster (screen + print) |
| `motion-3d-showcase` | Pure motion / 3D (WebGL) study |

…and two **subagents** do the heavy work in an isolated context:

- **`page-builder`** — writes one self-contained HTML file, following the chosen spec and the
  repo guidelines (reduced-motion, WebGL fallback, required components, footer disclaimer,
  license-clean pinned CDN, fictional content).
- **`design-reviewer`** — read-only audit of the result against the spec's Don't list and the
  guidelines; returns a pass/fail checklist.

## Usage

Just describe the page:

> build me an experiment dashboard for my training runs

The matching skill picks a spec from `themes/`, `page-builder` writes the HTML, and
`design-reviewer` checks it. Or invoke a skill directly, e.g. `/research-designer:research-poster`.

The 18 design specs live in `themes/*.md` — each one self-contained (color tokens, type, layout,
components, motion, and a Don't list). They are the single source of truth the skills and
subagents read via `${CLAUDE_PLUGIN_ROOT}/themes/<spec>.md`.

## What's inside

```
.claude-plugin/plugin.json   plugin manifest
skills/                       6 architecture-level skills (SKILL.md each)
agents/                       page-builder, design-reviewer
themes/                       18 design specs (+ _TEMPLATE)
GUIDELINES.md                 standing rules the subagents enforce
TOOLING.md · LICENSES.md      dependency catalog + license manifest
```

The plugin ships **no executable code, hooks, or MCP servers** — only Markdown skills and agent
definitions plus the design specs they read.

## License

Docs: CC BY 4.0 · Code samples: MIT · Third-party libraries (used only inside generated demos):
see [`LICENSES.md`](LICENSES.md). Independent design-pattern study. Not affiliated with any real
entity; all demo content (people, companies, datasets, venues, metrics) is fictional.
