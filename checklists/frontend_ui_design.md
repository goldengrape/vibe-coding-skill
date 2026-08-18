# Frontend UI Design Checklist

Use this checklist only when a user-facing interface materially affects project success. Do not create UI-specific planning for backend-only tools, CLIs, APIs, or trivial pages where visual design is not part of acceptance.

The goal is not to make every interface flashy. The goal is to make the intended task clear, the visual choices deliberate, and the result verifiable on real screens.

## 1. Classify the surface by its job

Choose the mode for the surface, not the product as a whole:

- **Persuade** — landing pages, pricing pages, campaigns, marketing. The user decides whether to act.
- **Operate** — dashboards, editors, settings, admin tools, product UI. The user completes a task.
- **Read** — documentation, articles, help, changelogs. The user needs to understand information.
- **Experience** — portfolios, galleries, showcases. The work or artifact itself should lead.

This classification affects hierarchy, density, motion, and how much visual expression is appropriate.

## 2. Write a short Design Read before coding

Record, in one compact paragraph:

- concrete subject or product
- primary audience
- the surface's single main job
- visual direction or reference language
- important constraints such as trust, regulation, accessibility, performance, or an existing brand
- whether the work is greenfield, a preservation-focused redesign, or a visual overhaul

The user's brief and existing product truth override generic design advice.

If the project already has a design system, tokens, components, fonts, or recognizable visual language, inspect them before proposing replacements.

## 3. Preserve, extend, or replace deliberately

For an existing interface, choose one mode:

- **Preserve** — keep identity, information architecture, copy, analytics hooks, and working interaction patterns unless the requirement explicitly changes them.
- **Extend** — keep the incumbent visual system and add the new surface or component consistently.
- **Replace** — keep product truth, required content, behavior, URLs, and constraints, but create a new visual direction.

Do not accidentally produce a half-preserved, half-replaced interface.

Before redesigning, note the current:

- color and type tokens
- spacing, radii, elevation, and component conventions
- navigation and information architecture
- important conversion or task paths
- working accessibility behavior
- analytics-sensitive labels or IDs
- distinctive patterns worth preserving
- patterns that should be retired

## 4. Use three optional design dials

Use these only when they clarify choices. Infer them from the brief rather than asking the user to tune numbers unless the user wants direct control.

- **Variance 1–10** — low means orderly and symmetric; high means asymmetric and experimental.
- **Motion 1–10** — low means mostly static; high means choreographed or physics-driven.
- **Density 1–10** — low means spacious; high means information-dense.

Trust-critical, public-sector, regulated, or accessibility-critical surfaces usually need lower variance and motion. Operational dashboards usually need higher density than marketing pages.

The dials are descriptive controls, not aesthetic goals. Higher is not better.

## 5. Define a compact design system

Before substantial UI code, define only the tokens that matter for the current project:

- semantic color roles, including foreground/background and status colors
- typography roles and scale
- spacing rhythm
- radius and elevation rules
- responsive breakpoints or layout transitions
- motion level and reduced-motion behavior
- one **signature element** that gives the interface a project-specific identity, when appropriate

Prefer an existing project design system over inventing a second one. If an official design system is already required by the product or platform, use it rather than imitating it by hand.

Avoid mixing unrelated design systems in one product tree unless the project is explicitly migrating between them.

## 6. Treat common AI patterns as warnings, not universal bans

When the brief leaves the choice open, challenge these defaults:

- purple/blue gradient used only to signal "AI" or "modern"
- centered hero over an abstract dark mesh with no connection to the product
- three identical icon + heading + paragraph feature cards
- nested cards used as the page's main structure
- glass/blur applied decoratively everywhere
- repeated eyebrows, section numbers, badges, or dividers that carry no information
- the same entrance animation on every section
- decorative statistics or fake-perfect numbers with no source
- vague startup copy such as "revolutionize", "seamless", or "next-gen"
- fake product screenshots assembled from placeholder rectangles
- inconsistent icon families or emoji used as UI icons without a reason
- arbitrary `z-index`, shadows, radii, or hex colors that bypass the token system

These are heuristics. A brief may explicitly justify any of them. Do not override a real brand or a deliberate visual reference merely to satisfy an anti-pattern rule.

## 7. Accessibility and interaction quality floor

For interactive UI, verify:

- body text contrast meets WCAG AA; large text meets the appropriate large-text threshold
- keyboard navigation works for all controls
- visible `:focus-visible` treatment is present
- icon-only controls have accessible names
- meaningful images have suitable alt text; decorative images are ignored by assistive technology
- touch targets are approximately 44×44 px or larger when practical
- the experience does not rely on hover alone
- loading, disabled, error, success, and empty states exist where relevant
- form labels remain visible; errors appear near the field and explain recovery
- motion above a minimal level respects `prefers-reduced-motion`
- color is not the only carrier of important state

Accessibility constraints override decorative preferences.

## 8. Responsive behavior is part of the design

Plan and verify at least three representative classes when the platform supports them:

- mobile
- tablet / narrow desktop
- desktop

Check:

- navigation collapse or reflow
- no accidental horizontal scrolling
- text and buttons do not overflow or wrap into unusable shapes
- primary actions remain discoverable
- images and charts reserve space and crop intentionally
- dense layouts simplify rather than merely shrink
- touch targets remain usable on small screens
- content order still matches information priority

Use fluid sizing and layout primitives where possible instead of fixing container widths to one viewport.

## 9. Motion and performance

Use motion to explain hierarchy, continuity, feedback, or state change.

Prefer:

- one or a few authored motion moments over animation everywhere
- `transform` and `opacity` for most frequent animations
- established animation libraries only when the interaction needs them
- lazy loading for heavy below-the-fold assets
- reserved dimensions for images, embeds, and asynchronous content to prevent layout shift

Avoid scroll handlers or animation code that causes layout thrashing or per-frame framework re-renders.

Do not add a heavy motion or 3D dependency merely to decorate a simple page.

## 10. Separate design critique from technical audit

### Design critique

Judge the rendered result for:

- product specificity: could an unrelated product use this unchanged?
- visual hierarchy and eye flow
- information architecture and grouping
- discoverability of actions
- cognitive load and the number of choices shown at once
- typography, composition, rhythm, and color
- emotional fit for the audience and task
- UX copy and naming consistency
- whether the signature element helps or distracts

### Technical audit

Check independently for:

- accessibility
- responsive behavior and overflow
- interaction states
- performance and layout shift
- theming consistency
- keyboard/focus behavior
- content and localization stress, when relevant

Do not let a clean technical audit stand in for a design critique, or vice versa.

## 11. Use a bounded render → inspect → fix loop

When browser rendering or screenshots are available:

1. Build the complete target surface.
2. Render desktop, tablet, and mobile in one inspection batch.
3. Review the images, not only the source code.
4. Combine design critique and technical audit findings.
5. Fix the meaningful issues in one batch.
6. Run at most one confirmation render unless the user explicitly asks for further iteration.

Avoid endless self-polishing loops. They consume time and often create regressions after the important problems are already solved.

If visual rendering is unavailable, state that visual verification was not performed and rely on structural checks only.

## 12. Optional `docs/UI.md` contract

Create `docs/UI.md` only when the interface is complex enough that visual decisions must survive across multiple implementation tasks or AI sessions.

A useful `docs/UI.md` stays short and contains:

```text
# Interface Plan

## Scope
- surfaces covered
- surfaces explicitly not covered

## Surface modes
- page/feature -> Persuade / Operate / Read / Experience

## Design Read
- audience
- single job
- visual direction
- preserve / extend / replace decision
- constraints

## Design tokens
- colors
- typography roles
- spacing/radius/elevation
- motion level

## Layout and responsive behavior
- desktop
- tablet
- mobile

## Interaction states
- loading
- empty
- error
- disabled
- success, if relevant

## Signature element
- one project-specific visual or interaction idea, if justified

## Visual verification
- target viewport classes
- screenshot/browser check method
- acceptance findings that must pass
```

For a simple interface, keep these decisions inside the relevant MDD/TDD sections instead of creating another document.

## 13. Completion gate

Before calling a UI slice complete, verify:

- the surface mode and Design Read are clear
- the result follows the user's brief or incumbent design system
- there is a coherent token system rather than scattered one-off values
- common AI defaults were challenged where the brief left freedom
- keyboard, contrast, touch, reduced-motion, and state requirements pass where applicable
- mobile/tablet/desktop behavior has been checked
- the rendered result was visually reviewed when tooling allowed it
- critique and audit findings that materially affect use have been fixed
- at most one project-specific signature idea carries the expressive weight; decoration does not compete with it
