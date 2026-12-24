---
name: uiux-design-intelligence-engine
description: Select industry-matched visual style, verified hex tokens, typography pairing, and layout structure before writing UI code. Use when starting any new web app, SaaS dashboard, marketing site, or mobile UI redesign.
---

# UI/UX Design Intelligence Engine

## When to Activate
Activate automatically when starting any new web app, SaaS dashboard, marketing site, or mobile UI redesign.

## Industry Style & Token Matrix
| Product Category | Surface & Mood | Primary Font Pairing | Accent Strategy |
| :--- | :--- | :--- | :--- |
| Developer / AI Tool | Obsidian `#08080A` / Card `#111114` / `1px` hairline | `Plus Jakarta Sans` + `JetBrains Mono` | Monochrome `#FAFAFA` CTA + Indigo `#818CF8` |
| Editorial / Content Hub | Paper `#FAFAFA` / Ink `#09090B` / `#E4E4E7` borders | `Instrument Serif` + `Plus Jakarta Sans` | Deep slate + single semantic highlight |
| Fintech / Analytics | Slate `#0B0F17` / Elevated `#121826` | `Inter` / `Manrope` + `tabular-nums` | Emerald `#10B981` / Amber `#F59E0B` status only |

## Execution Protocol
1. Identify product category, primary user job, and dark/light default before writing CSS.
2. Lock exact background, surface, border, text, and semantic accent hex tokens first.
3. Select a clean 2-3 font pairing (Display/Sans + Monospace) and verify contrast >= 4.5:1.
4. Choose a layout pattern (Split Workbench, Precision Directory, Bento Grid, or Editorial) suited to the task.

## Anti-Slop & Strict Guardrails
- Never jump into markup without locking a coherent color and typography contract.
- Never mix more than 2 accent colors on a single view.
- Never fabricate file paths, APIs, benchmarks, or verification output.

## Verification
```bash
python tests/verify_site.py
```
