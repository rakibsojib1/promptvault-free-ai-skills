---
name: shape-then-build-ui-planner
description: Define audience, core user job, named hex palette, type roles, and ASCII wireframe before coding. Use when planning a new landing page, feature screen, or web app layout.
---

# Shape-Then-Build UI Planner

## When to Activate
Activate automatically when planning a new landing page, feature screen, or web app layout.

## Pre-Code Design Brief Template
| Section | Required Specification |
| :--- | :--- |
| Core Job | Single sentence: what the user accomplishes in 30 seconds |
| Visual Palette | Named tokens (`canvas`, `surface`, `border`, `text`, `cta`, `accent`) |
| Type Roles | Hero H1 (`clamp`), Section H2, Body (`1rem`), Mono Meta (`0.75rem`) |
| Wireframe | ASCII block diagram verifying above-the-fold clarity |

## Execution Protocol
1. Write a concise 10-line design brief covering Core Job, Palette, and Type Roles.
2. Sketch an ASCII wireframe of the desktop (`1280px`) and mobile (`375px`) stack.
3. Implement CSS custom properties first, then semantic HTML, then progressive JS enhancements.

## Anti-Slop & Strict Guardrails
- Do not invent uncoordinated one-off inline styles mid-implementation.
- Do not leave above-the-fold viewports filled with giant marketing fluff.
- Never fabricate file paths, APIs, benchmarks, or verification output.

## Verification
```bash
npm run build
```
