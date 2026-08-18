---
name: vibe-coding-skill
description: Help beginners and non-programmers do safer vibe coding by turning a rough software idea into a small, clear, AI-readable project plan before implementation. Use for new project ideas, MVP planning, URD/ADD/MDD/TDD/RMD docs, frontend UI planning when visual design matters, Python uv setup, git checkpoints, PR/merge safety, trace updates, and OKF AI notes.
---

# Vibe Coding Skill

This file is the skill router. Keep the stable project-planning rules in `CORE.md` and load specialized guidance only when the task needs it.

## Required core

Before acting on this skill, read `CORE.md` from this skill directory and follow it as the authoritative core workflow.

The core rules for Idea Brief, Design Split, Building Blocks, Check Plan, Build Path, OKF, STOP/CHECKPOINT behavior, Git safety, traceability, project initialization, Ockham checks, and shipping gates remain in force.

If this router and `CORE.md` appear to conflict, the safety and project-control rules in `CORE.md` win unless the user explicitly changes the requirement.

## Optional frontend UI module

Load `checklists/frontend_ui_design.md` when a user-facing interface materially affects project success or acceptance. Do not load it for backend-only tools, CLIs, APIs, or visually trivial pages merely because they have some HTML.

For UI work, add these rules to the core workflow:

1. Ground visual choices in the actual subject, audience, and surface job before coding.
2. Classify relevant surfaces as **Persuade**, **Operate**, **Read**, or **Experience** so visual expression matches the task.
3. For an existing UI, decide explicitly whether to **preserve**, **extend**, or **replace** the incumbent visual system. Inspect current tokens, components, content structure, accessibility behavior, and analytics-sensitive labels before changing them.
4. Treat common AI-generated visual patterns as warning signs, not blanket bans. The user's brief, existing brand/design system, platform rules, accessibility needs, and product truth take precedence.
5. Use optional **variance / motion / density** dials only when they clarify the intended direction; higher values are not inherently better.
6. Accessibility and responsive behavior are a quality floor: check keyboard focus, contrast, touch targets, relevant loading/error/empty/disabled states, reduced motion, overflow, and representative device classes.
7. Separate **design critique** (hierarchy, composition, product specificity, cognitive load) from **technical audit** (accessibility, responsiveness, states, performance).
8. When rendering or screenshots are available, inspect the real UI instead of judging only JSX/CSS. Batch representative desktop/tablet/mobile checks, fix meaningful findings together, and run at most one confirmation pass by default unless the user requests more iteration.

## Interface Plan policy

Use the friendly name **Interface Plan** for persistent UI design notes.

Create `docs/UI.md` only when visual decisions need to survive across multiple implementation tasks or AI sessions. A simple interface should keep the necessary UI decisions in MDD/TDD instead of adding another document.

A persistent Interface Plan should stay compact and cover only durable decisions:

- surfaces covered and explicitly excluded
- surface modes: Persuade / Operate / Read / Experience
- audience and single job of each important surface
- visual direction and preserve / extend / replace decision
- compact design tokens and responsive behavior
- important interaction states
- one project-specific signature element when justified
- visual verification targets and method

Do not invent a separate UI trace-ID namespace. Link UI decisions through the existing URD/MDD/TDD/RMD IDs defined in `CORE.md`.

## UI handoff into existing core modes

When UI is materially in scope, insert a `design_ui` step after the relevant Building Blocks work and before the Check Plan is finalized.

### mode: design_ui

Goal: produce the smallest Interface Plan needed to guide implementation and verification.

Inputs:

- `docs/URD.md`
- `docs/ADD.md` and `docs/MDD.md` when present
- existing UI code, design tokens, components, screenshots, or brand assets when present
- `checklists/frontend_ui_design.md`

Outputs:

- `docs/UI.md` only when persistence across tasks is justified
- otherwise a concise UI section in the relevant MDD/TDD
- trace updates using existing requirement, design, test, and task IDs

Rules:

- Write a short Design Read: subject, audience, single job, visual direction, constraints, and preserve/extend/replace decision.
- Prefer an incumbent design system when one exists; do not casually introduce a second unrelated system.
- Define a compact token set and, when justified, one project-specific signature element.
- Include responsive behavior, interaction states, accessibility, and reduced-motion expectations.
- Define a bounded visual verification plan for relevant viewport/device classes.
- Separate machine-verifiable checks from visual-review checks.
- Do not create `docs/UI.md` if the same decisions fit cleanly inside MDD/TDD.

### Check Plan extension

When UI is in scope, TDD should distinguish:

- machine-verifiable checks such as contrast, keyboard behavior, overflow, state behavior, and functional interactions
- visual-review checks such as hierarchy, composition, readability, and product specificity

### Build Path extension

For a UI implementation slice, RMD should include one batched visual inspection after implementation and at most one confirmation pass by default. If visual rendering is unavailable, record that visual verification was not performed rather than claiming the UI is finished visually.

## Shipping extension for UI work

Before calling a UI slice complete, verify:

- the Interface Plan exists only if its persistence is justified
- the result follows the user's brief or incumbent design system
- responsive and accessibility checks pass where applicable
- the rendered result was visually reviewed when tooling allowed it
- critique and audit findings that materially affect use have been fixed
- decoration does not compete with the primary task or the project-specific signature element

Then apply every remaining shipping gate from `CORE.md`.
