---
name: attention-first-uiux
description: Light-theme, attention-first design system for visual web work: HTML pages, artifacts, dashboards, interactive reports, executive briefs, web apps, and frontends. Uses an 80% portable base (calm arrival, one hero focus, spotlight-and-dim, three-level progressive disclosure, role-based apertures) with a 20% per-project accent layer. Triggers: "build a page", "dashboard", "artifact", "HTML report", "executive brief", "web app", "frontend", "landing page", "make this look right", "design system", "UI/UX", "attention audit".
---

# Attention-First UI/UX

This is a light-theme, attention-first design system for interactive HTML pages, dashboards, reports, briefs, and web apps. It exists because executives and operators arrive with scattered attention, and a page that shows everything at once loses them. The rule it enforces: make the reason the reader is here clear in three seconds, earn their focus through contrast, and let them pull deeper detail on demand instead of pushing it.

The system is split into an 80% base that stays the same across projects and a 20% layer that makes each project look like itself.

## When to use it

Use it for any HTML page, artifact, dashboard, interactive report, executive brief, web app, or frontend, whether new or being restyled. Skip it only when the work is not visual (code with no interface, plain documents) or when a different design standard is specified for that project.

It is light theme only. Do not add a dark theme or follow the operating system's dark setting unless explicitly asked for that project (for example, a dark projector presentation mode, which belongs in that project rather than the shared base).

## The 80% base

- Calm arrival. White and pale blue-grey surfaces, generous whitespace, one centered container about 1120px wide. Nothing arrives pre-expanded.
- Quiet chrome. A single top bar under 56px: brand and context pill on the left, aperture switcher and a few utility chips (search, export, trust) on the right. No heavy permanent sidebar on the landing screen. A whisper-quiet footer states scope, date, verification status, and honest limits, with a link to sources.
- One hero focus and two pull paths. A soft-tinted hero with a bold sans headline and one bespoke SVG emblem built for the subject. A primary pill button goes to the main workspace, and a quieter bordered one offers a guided walkthrough. Three summary cards with live counts sit at the bottom of the hero.
- Spotlight and dim. When one item in a group of three to five is selected, the others drop to about 0.38 opacity and shrink slightly while the selected one lifts and takes the accent border. Use the `.focus-group.has-focus` and `.focus-card.focused` classes.
- Three levels of disclosure. Level 0 is the calm canvas: a headline, one framing sentence, three to five cards, and simple workflow rows. Level 1 is an inline reveal panel under the card. Level 2 is a slide-over drawer, `min(760px, 92vw)`, closed with Esc.
- Role apertures. The same truth at different altitudes: Executive (plain business language, the default), Architect, Operator, Developer. Never leak build or test jargon onto an executive screen.
- Keyboard. `/` opens command search, Esc closes any drawer or modal, the arrow keys move through guided sequences and never take over form fields or focused buttons.

## The 20% you change per project

Override these and nothing else in the base: `--accent`, `--accent-soft`, `--accent-border` (and `--accent-hover` to match), `--hero-bg`, the hero SVG, the aperture copy and stops, and the domain workflows and badge grammar. Example presets are in `assets/design-tokens.json`.

The hero emblem must be drawn for the subject. Never reuse another product's metaphor.

## Anti-patterns

Reject a draft that has any of these: a permanent heavy sidebar eating a quarter of the landing screen; a wall of six to twelve equal-weight cards with no focal item; dense tables or footnotes expanded on arrival; neon gradients, stock icons, or floating KPIs tied to no decision; another product's visual metaphor or leaked engineering terms; interactive widgets whose logic drifts from the canonical source they claim to show; a dark theme nobody asked for.

## The 5-second attention audit

Open the page at 1280x800 and again at 390x844, and answer these:

- Can a distracted reader say why they are here within three seconds?
- Is there one primary pull action and one guided path?
- Does every interactive sequence dim its unselected siblings when one is focused?
- Does switching the aperture change the level of detail without hiding the truth?
- Are provenance, verification status, and limits visible without shouting?

Fix any "no" before sharing or shipping the work.

## Using it in a project

1. Copy `assets/attention-first-base.css` and `assets/design-tokens.json` into the project, and link the stylesheet before any project CSS. For a single-file artifact, inline the CSS.
2. Set the 20% variables in a small `:root` override after the base.
3. Build the hero, summary cards, workflow rows, reveal panel, and drawer with the base's class names (`.shell`, `.topbar`, `.hero`, `.focus-card`, `.workflow-list`, `.wf-row`, `.drawer-backdrop`, `.foot`).
4. Run the audit above.

Read `references/principles.md` for the full reasoning, worked examples of the 20% layer, and the complete anti-pattern list.
