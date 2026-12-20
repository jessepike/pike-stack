# Attention-First UI/UX Design Principles and 80/20 Specification

Portable visual and interaction standard for executive, advisory, and technical web interfaces.

## 1. Core thesis: respect scarce human attention

Executives, architects, and operators arrive with split attention and little patience for clutter. Complex architecture, governance, and operating-model work fails when shipped as default AI output: heavy dark sidebars, generic card grids, walls of equal-weight boxes, or pre-expanded prose dumps.

Every page built with this system follows one rule:

> Make the reason the reader is here clear in three seconds, guide their eyes through contrast, and let them pull deeper detail on demand instead of pushing walls of text unasked.

## 2. The 80/20 split

To keep pages fast to build and familiar across projects without making every product look identical, split the design into an 80% reusable base and a 20% project-specific layer.

### The 80% reusable base

1. Calm initial screen. Use a crisp light theme (`#ffffff`, `#f7faff`, `#f6f8fb` surfaces) with generous whitespace and a centered container (`1080px` to `1220px` max width). Keep dark mode out of the shared base; add one inside a project only when asked. Never pre-expand details on load. Every stage, card row, or stepper should arrive quiet and invite a deliberate click.
2. Quiet top bar and honest footer. Keep the top bar under `56px` with the brand mark and context pill on the left, and the role switcher plus utility chips (`Search /`, `Export / Print`, `Trust / Verification`) on the right. Avoid multi-row navbars or permanent sidebars on the landing screen. Put a quiet footer at the bottom stating scope, date, verification status, and honest limits (for example, "Not a ranking" or "Logic verified, field validation open") with a direct link to sources.
3. One clear hero and two pull paths. Pair a bold display sans headline (`SF Pro Display`, `Inter`, or `system-ui`, with tight tracking; use a serif like `Charter` only for long-form print) with one custom SVG emblem drawn for the subject. Never recycle another product's metaphor or drop in stock art. Give the reader two paths: a primary high-contrast pill button to jump straight into the workspace, and a secondary bordered pill button for a guided step-by-step walkthrough. Anchor the bottom of the hero with three summary cards showing live counts and status (`● verified`, `◐ partial`, `○ open`).
4. Spotlight and dim (`has-focus`). When a user selects one step or card in a group of three to five items, dim the unselected siblings (`opacity: 0.35` to `0.42`, `scale(0.985)`) while lifting the active item (`opacity: 1`, accent border, `-3px` lift, soft shadow). The reader should never scan ten identical boxes wondering where to look.
5. Three levels of progressive disclosure. Level 0 is the calm canvas: one headline, one framing sentence, three to five anchor cards, and stacked workflow rows (`Icon + Title` on the left, concise scope pill and chevron on the right). Level 1 is an inline reveal panel below the cards showing a two-column breakdown without leaving the page. Level 2 is a slide-over inspector drawer (`min(760px, 92vw)`) over a blurred backdrop (`Esc` closes it), keeping the reader oriented in the page.
6. Role apertures and clean vocabulary. Different readers need different altitudes from the same underlying facts. Executive (the default) uses plain business language covering outcomes, trade-offs, cost, accountability, and open validation, with zero leaked build or test jargon (`AST`, `parity`, `off-trunk`, `blockers`, `mutants`). Architect covers boundaries, durability zones, interfaces vs. adapters, and standards. Operator covers runbooks, thresholds, failure behavior, and daily execution. Developer covers schemas, contract parity, test gates, and file-level specs. The top-bar switcher (`lens-pill`) updates copy, badges, and footer provenance while keeping the underlying truth identical.
7. Command search and safe keyboard navigation. Pressing `/` opens command search across items; `Esc` closes any drawer or modal; left and right arrow keys move through guided steps without hijacking text inputs or focused buttons.

### The 20% project layer

Reserve 20% of the visual and interaction design strictly for the audience, subject matter, and job to be done:

| Dimension | Example A: Decision workbench | Example B: Interactive talk | Example C: Operating model guide |
| --- | --- | --- | --- |
| Focal accent | Royal blue (`#1d4ed8`) on crisp white | Sky blue (`#0284c7`) with optional project-local projector mode and micro dot grid | Midnight navy (`#172554`) with cool slate (`#f8fafc` to `#eef4fc`), steel blue (`#1d4ed8`), and bronze (`#b45309`) |
| Hero visual anchor | Concentric focal lens SVG | Clean typographic cover and interactive four-surface SVG diagram | Custom abstract equilibrium SVG built for the model |
| Aperture stops | `Executive` \| `Architect` | Presenter cues (`N`) and opt-in detail view (`C`) | `Executive` \| `Architect` \| `Operator` \| `Developer` |
| Primary workflows | Coverage matrix, shortlist builder, side-by-side compare, source trust | Guided narrative stages, interactive layer map, objection rehearsal | Guided walkthrough, interactive explorer, clean reader, live labs |
| Domain badges | Documented / Partial / Not found | Covered (`●`) vs. Gap (dashed amber) toggles | Stability zone badges and live record drawer |

## 3. Anti-patterns

Reject any draft that shows these habits:

- A permanent heavy dark sidebar eating a quarter of the landing screen before the reader sees the main point.
- A grid of six to twelve equal-weight cards with no focal item or spotlight contrast.
- Pre-expanded tables, JSON keys, or dense footnotes dumped on initial load.
- Neon gradients, generic stock icons, or floating metrics tied to no decision.
- Recycled visual metaphors from another product, or internal build and test terms leaking onto an executive view.
- Interactive browser widgets whose calculations drift from the canonical verification scripts they claim to represent.

## 4. Adopting this in a project

1. Copy `assets/design-tokens.json`, `assets/attention-first-base.css`, and this guide into the project.
2. Override only the 20% project tokens (`--accent`, `--accent-soft`, `--accent-border`, `--accent-hover`, `--hero-bg`) and add the project's custom hero SVG, aperture copy, and workflows.
3. Run the 5-second attention audit in a live browser at desktop (`1280x800`) and mobile (`390x844`):
   - Can a distracted reader state why they are here in three seconds?
   - Is there one clear primary action and one guided path?
   - Does every interactive sequence dim unselected siblings when one item is focused?
   - Does switching the aperture change detail level without hiding the truth?
   - Are provenance, verification status, and honest limits visible without clutter?
