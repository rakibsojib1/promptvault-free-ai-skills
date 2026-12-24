---
name: anti-slop-frontend-art-direction
description: Eliminate generic AI UI clichés—muddy purple gradients, card-in-card soup, and cookie-cutter templates. Use when building or redesigning any frontend interface that looks generic or AI-templated.
---

# Anti-Slop Frontend Art Direction

## When to Activate
Activate automatically when building or redesigning any frontend interface that looks generic or AI-templated.

## Cliché Ban List vs Precision Standard
| Generic AI Slop (Ban) | Precision Art Direction (Use Instead) |
| :--- | :--- |
| Muddy purple-to-cyan gradients everywhere | Deep obsidian `#08080A` or clean `#FAFAFA` with `1px` borders |
| Stretched raster `.jpg` backgrounds behind cards | Crisp `20px` inline SVG icons in matte tinted wells |
| 3 identical generic feature cards in every section | Varied rhythm: Workbench -> Bento Strip -> Directory -> Editorial |
| Nested cards-inside-cards with heavy shadows | Flat stepped surfaces (`#111114` -> `#17171C`) + subtle hairline contrast |

## Execution Protocol
1. Audit existing styles for saturated neon blobs, generic gradients, and noisy shadow stacks.
2. Establish a clear focal hierarchy: one dominant headline/action per viewport.
3. Replace decorative fluff with interactive utility (live inputs, copyable snippets, filters).
4. Verify every component feels intentional across desktop and mobile.

## Anti-Slop & Strict Guardrails
- Never default to rainbow gradients, glowing neon cards, or emoji bullet soup.
- Never repeat the same 3-column generic card layout for every section on a page.
- Never fabricate file paths, APIs, benchmarks, or verification output.

## Verification
```bash
npx playwright test --grep visual
```
