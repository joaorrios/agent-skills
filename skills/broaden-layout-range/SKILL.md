---
name: broaden-layout-range
description: Divergent exploration of screen and flow structure that generates structurally distinct directions and renders them on one board to pick from. Use when designing a new screen or flow and wanting to move past the obvious pattern ("explora layouts", "explore layouts"), or when the user rejects a screen, layout or flow just shown ("não gostei dessa tela", "outras direções").
license: MIT
compatibility: A place to publish an HTML page (an artifact or similar), or a local file as fallback; Figma or Paper only when the user asks for it there; optionally a connector for searching real app screens.
---

# Broaden the layout range

The first familiar pattern (standard dashboard, card grid, linear form) is one direction among many, not the starting point.

**Show, don't tell.** The screens carry the explanation; the board's text only labels and compares them (step 3 lists exactly what text goes on it).

## Principles

1. **Breadth before depth.** Widen the range of directions first; deepen only the ones the user picks.
2. **Grounded.** Provocations may bend rules, but every direction has to work as a real product: real content, real states, a plausible build.

## Workflow

### 1. Read the target, assume, go
Take from the request, the files and the conversation:
- the screen or flow, the user's main job, and where people hesitate, drop off or make mistakes;
- hard constraints (platform, viewport, density, design system, compliance).

Fill in what's missing with assumptions. Ask only when the answer would change the structure of every direction, and then ask at most 1–2 short questions. Done when the screen, the main job and the constraints each fit one line; those lines become the assumptions line on the board.

### 2. Generate with the four lenses

**Range:** set the count before generating: about **8 directions in total** by default, 1–3 per lens. Go to 10–12 when the user asks for broad ideation, and to 4–5 when they ask for "a few".

1. **Remove or add a constraint.** No wizard, no sidebar, no manual entry, no detail page (inline, conversational, automatic). Or force a limit: one viewport with no scroll, one-handed or keyboard-only, only 3 signals at a time.
2. **Blend from another domain.** Import a structural mechanic: aviation checklist, air-traffic board, trading terminal, editorial magazine, music sequencer, triage desk, guided configurator. Optional: when a connector for searching real app screens or flows is available, ground the mechanic in real references, borrowing the mechanic and leaving the look.
3. **Invert the problem.** Start from a recommended state and let the user subtract or override. Or state the outcome first and work backward. Or surface readiness and validation live instead of at submit.
4. **Optimize for facets.** Pick 1–3 facets that matter for this problem (speed/low load, error prevention/auditability, density/power users, trust/clarity, memorability), fewer when the range is small, and push one direction per facet to the extreme, accepting what it costs.

**Dedup pass.** A changed color, column count or padding is a **variant**, not a direction. Compare every pair of directions on 4 axes: interaction model, information hierarchy, spatial organization, step sequence. A direction counts only if it differs from every other on at least 2; merge or replace the rest. Done when every pair passes and the count still meets the range.

### 3. Render the board
Build a single HTML page and publish it wherever the environment can publish a page (an artifact or similar). If nothing can publish, save the HTML file locally and give its path. If the user asked for Figma or Paper instead, build the same board there when the environment can edit that tool; when it cannot, say so in one line and build the HTML board.

- **Fidelity: high by default.** Use the product's real design system, tokens, fonts and components when they exist in the project or conversation, and realistic content. Go low-fi or grayscale when the user asks for it.
- **Screens:** each direction is a real rendered screen at the target viewport, scaled to fit the board. A flow is a horizontal strip of its key steps, 3–5 screens at most.
- **Text on the board is limited to:** the assumptions line; per direction, a number and short memorable name ("3 · Fila de exceções"), the lens it came from as a small tag, and one line each for the gain and the cost (about 10 words per line); and the comparison table.
- **Comparison table** at the end: directions as rows, the chosen facets as columns, scores 1–5, plus build effort.
- **Highlights:** mark 2–3 contrasting directions as recommended on the board itself (badge or outline).

Done when every direction that survived the dedup pass is rendered at the chosen fidelity (each step of a flow, too), the comparison table has a row for each of them, and 2–3 are highlighted.

### 4. Hand off
Your whole chat reply is two lines: the link (or file path), then **one question** asking which directions to take further (by number or name).

When the user picks, go deep only on those: states, edge cases, responsive behavior, real data, components.
