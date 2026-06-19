---
name: motion-3d-showcase
description: Build a pure motion or 3D character-study / showcase page — real WebGL three.js scenes such as chrome objects or shader fields. Use only when interactive 3D or motion IS the point of the page, never as decoration on a content page (for that, use a content archetype and borrow these techniques).
---

# motion-3d-showcase — research-designer

Build a pure motion / 3D showcase from one research-designer spec, followed **exactly**. These are Tier 2 (real WebGL) — reach here only when 3D *is* the page.

## 1. Pick one spec

| Spec | Pick when… |
|---|---|
| `liquid-chrome.md` | Near-black premium feel; a real chrome torus-knot (three.js + RoomEnvironment). Tier 2. |
| `prism-glass.md` | Frosted glass over a living fbm-aurora shader (three.js). Tier 2. |

One spec per page — never mix two.

## 2. Build it

Delegate to the **page-builder** subagent. In the task prompt, pass:

- the chosen spec: `${CLAUDE_PLUGIN_ROOT}/themes/<spec>.md`
- the standing rules: `${CLAUDE_PLUGIN_ROOT}/GUIDELINES.md`
- the output file path (ask the user if they didn't give one)

Tier 2 is non-negotiable on the basics: feature-detect WebGL with a static fallback, cap `devicePixelRatio` ≤ 2, pause the render loop when offscreen / `document.hidden`, and keep the hero screenshot-ready (no WebGL mid-flight on first paint).

## 3. Review it

After page-builder returns, delegate to the **design-reviewer** subagent with the same spec path and the built file. Surface its PASS/FAIL checklist — confirm the WebGL fallback and reduced-motion paths. If anything fails, send it back to page-builder to fix before declaring done.
