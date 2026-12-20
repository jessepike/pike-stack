# Attention-First UI/UX Design Principles & 80/20 System Specification

*Portable Interaction & Visual Design Standard for Executive, Advisory, and Technical Web Experiences.*

---

## 1. Core Thesis: Respecting Scarce, Dispersed Human Attention

Modern executives, architects, and operators arrive with fragmented attention and high cognitive load. Complex architecture, governance, and operating-model subjects fail when delivered as "vanilla AI output": dense dark sidebars, generic bento dashboards, walls of unprioritized cards, or pre-expanded prose dumps.

Every interactive artifact built under this system follows one governing discipline:

> **Make the reason the reader is here unmistakable in three seconds, earn their focus through deliberate visual contrast, and let them *pull* the next layer of depth on demand rather than pushing walls of complexity unasked.**

---

## 2. The 80 / 20 Portability Model

To keep work crisp, recognizable, and fast to build across projects *without* making every product look identical, split every interface into an **80% Portable Base** and a **20% Domain-Specific Expression**:

### The 80% Portable Base (Consistent Across Projects)

1. **Calm, Luminous Arrival (`Clean Arrival` Rule):**
   - Default to a crisp, high-legibility light theme (`#ffffff` / `#f7faff` / `#f6f8fb` surfaces; light theme only in the shared base; add dark mode inside a project only when explicitly requested) with generous whitespace and a centered focal container (`1080px-1220px` max width).
   - **Never pre-expand details on arrival.** Every stage, card row, or stepper arrives clean and quiet, presenting just enough signal to trigger curiosity and a deliberate pull.
2. **Quiet Single-Row Chrome & Epistemic Provenance Footer:**
   - **Top bar (`<= 56px`):** Brand mark + active context pill on the left; **Perspective Aperture Switcher**, quiet utility chips (`Search /`, `Export / Print`, `Trust / Verification`) on the right. No bloated multi-row navbars or permanent cramped left sidebars on the landing screen.
   - **Footer:** Whisper-quiet provenance line stating exact scope, version/evaluation date, verification status, and honest epistemic limits (for example, *Not a ranking* or *Logic verified · Field validation open*) with a one-click link to sources or methodology.
3. **One Unmistakable Hero Focus + Two Pull Paths:**
   - Lead with a soft-tinted focal hero canvas pairing a crisp **modern display sans headline** (`SF Pro Display / Inter / system-ui`, bold tight tracking; or an optional refined serif like `Charter` only when explicitly suited to long-form print) with a **bespoke, abstract or domain-native SVG focal emblem** that is never recycled from another app's metaphor and never decorative stock art.
   - Offer **two clear paths**:
     - **Primary pull CTA** (high-contrast pill button) -> go straight to the core interactive workspace or explorer.
     - **Secondary guided CTA** (quiet bordered pill) -> *"Guide me through the problem / model"* step-by-step narrative framing.
   - Anchor the bottom of the hero with **3 scannable summary cards** showing live counts/status (`● verified`, `◐ partial`, `○ open`) and subtle `→` nudges.
4. **Spotlight-and-Dim Contrast (`has-focus` Pattern):**
   - When a user selects one step in a sequence or one card in a group (`3-5` items), **recede all unselected siblings** (`opacity: 0.35-0.42`, `scale(0.985)`) while **elevating the focal item** (`opacity: 1`, strong accent border, `-3px` lift, soft elevation shadow).
   - Guide the eye unambiguously so the reader never scans ten equal-weight boxes wondering where to look.
5. **Three-Level Progressive Disclosure (Zero Spatial Disorientation):**
   - **Level 0 (Calm Canvas):** 1 headline, 1 framing sentence, 3-5 anchor cards, and quiet direct-workflow rows (`Icon + Title` left, `concise scope badge + ›` right).
   - **Level 1 (Inline Reveal Panel):** Clicking a card reveals a structured 2-column insight block right below (`What it delivers` + `Reality check / What would reopen it`) without leaving the screen.
   - **Level 2 (Slide-Over Inspector Drawer, `min(760px, 92vw)`):** Clicking *"See example →"*, *"Inspect evidence →"*, or *"Quick lab →"* slides a focused drawer over a blurred backdrop (`Esc` closes cleanly), keeping the reader's spatial orientation intact.
6. **Role-Based Aperture Switcher (`Executive` | `Architect` | `Operator` | `Developer`) & Vocabulary Hygiene:**
   - Different stakeholders need different altitudes and vocabulary from the exact same underlying truth:
     - **Executive (Default):** Plain business leadership language covering outcomes, trade-offs, economics, accountability, and open field validation. **Never leak internal authoring, git, or test-harness jargon** (`AST`, `parity`, `off-trunk`, `blockers`, `mutants`) onto executive screens.
     - **Architect:** Structural boundaries, durability zones, interfaces/ports vs. replaceable adapters, standards mappings, and selection contracts.
     - **Operator:** Clocks, runbooks, thresholds, failure behavior, exposure limits, and day-by-day execution.
     - **Developer / Builder:** Machine-checked schemas, contract parity, test gates, and file-level verification specs.
   - Switching aperture lives in the quiet top bar (`lens-pill`) and dynamically adapts hero framing, summary cards, workflow badges, briefs, and footer provenance while keeping the underlying truth 100% consistent.
7. **Command Search (`/`) & Safe Keyboard Navigation:**
   - Pressing `/` opens a clean command-palette search across outcomes, chapters, concepts, and tools; `Esc` closes any drawer/modal; `←` / `→` navigates guided sequences without hijacking form inputs or focused buttons.

### The 20% Domain-Specific Expression (Unique Per Project)

Reserve 20% of the visual and interaction design strictly for the audience, subject matter, and job to be done:

| Dimension | Example A: Decision Workbench | Example B: Interactive Talk | Example C: Operating Model Guide |
| --- | --- | --- | --- |
| **Focal Accent** | Royal Blue (`#1d4ed8`) + crisp white light-only aesthetic | Sky Blue (`#0284c7`) + optional project-local projector mode + micro dot grid | Midnight Navy (`#172554`) + Cool Slate (`#f8fafc → #eef4fc`) + Steel Blue (`#1d4ed8`) & Bronze (`#b45309`) |
| **Hero Visual Anchor** | Concentric Focal Lens SVG | Clean typographic cover + interactive 4-surface SVG diagram | Bespoke abstract equilibrium SVG tailored to the model |
| **Aperture Stops** | `Executive` \| `Architect` | Presenter Cues (`N`) + opt-in Detail View (`C`) | `Executive` \| `Architect` \| `Operator` \| `Developer` |
| **Primary Workflows** | Coverage Matrix, Shortlist Builder, Side-by-Side Compare, Source Trust | Guided Narrative Stages, Interactive Layer Map, Objection Rehearsal | Guided Walkthrough, Interactive Explorer, Distraction-Free Reader, Live Labs |
| **Domain Grammar** | Documented / Partial / Not Found evidence badges | Covered (`●`) vs. Gap (dashed amber) toggles | Stability zone badges + live record drawer |

---

## 3. Anti-Patterns ("No Vanilla AI Output" Checklist)

Reject any UI draft that exhibits these failure modes:
- **Permanent heavy dark sidebar** eating 25-30% of the landing screen before the user has even oriented to the thesis.
- **Equal-weight grid walls** (6-12 identical cards competing with zero focal hierarchy or spotlight contrast).
- **Pre-expanded detail walls** dumping dense tables, JSON keys, or secondary footnotes on initial view.
- **Decorative neon gradients, generic stock icons, or floating KPIs** unconnected to a concrete decision.
- **Recycled domain metaphors or leaked engineering jargon:** Copying another product's visual anchor or letting internal build/test terms (`AST`, `parity`, `off-trunk`, `blockers`) bleed into an executive screen.
- **Duplicate/drifting logic** between interactive browser widgets and canonical verification scripts (interactive widgets must share or test 1:1 parity with canonical artifacts).

---

## 4. How to Transfer This System to Future Projects

1. Copy `assets/design-tokens.json`, `assets/attention-first-base.css`, and this specification into the target project.
2. Override **only** the 20% domain tokens (`--accent`, `--accent-soft`, `--accent-border`, `--hero-bg`) and supply the project's bespoke hero SVG, aperture framing copy, and domain workflows.
3. Run the **5-Second Attention Audit** in a live browser at both desktop (`1280x800`) and mobile (`390x844`):
   - *Can a distracted executive state why they are here in 3 seconds?*
   - *Is there one clear primary pull action and one guided path?*
   - *Does every interactive sequence dim unselected siblings when one item is focused?*
   - *Does switching the aperture meaningfully adapt granularity without hiding truth?*
   - *Are provenance, verification status, and epistemic boundaries visible without shouting?*
