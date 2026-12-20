# Governing Intent

## Control

- **Intent ID:** `[stable identifier]`
- **Version:** `[for example, 1.0]`
- **Lifecycle state:** `draft | accepted | suspended | superseded`
- **Gate 1:** `open | passed`
- **Supersedes:** `[intent ID and version, or none]`
- **Created:** `[date or unknown]`
- **Last reconciled:** `[date or not yet reconciled]`

## Compressed governing intent

> `[One or two sentences a human can remember and use to steer, expressing the desired change, beneficiary value, and critical boundary.]`

**State:** `Exploring | Hypothesizing | Aligned | Decided`

## Purpose

`[Why spending resources on this effort is worthwhile.]`

## Desired outcome

`[The change in reality being pursued. Do not embed an unapproved solution.]`

## Value

`[Why the change is worth creating.]`

## Beneficiaries

| Beneficiary | Value received | Relevant behavior or condition change |
|---|---|---|
| `[who]` | `[value]` | `[observable change]` |

## Observable success

- `[What would be observably different if the effort worked]`
- `[A recognition condition that cannot be satisfied merely by completing a deliverable]`

## Boundaries and constraints

### Must remain true

- `[constraint or invariant]`

### Explicitly out of scope

- `[what this effort is not trying to accomplish]`

### Must not optimize

- `[a tempting proxy, local goal, or tradeoff that would distort the intended outcome]`

## Assumptions

| Assumption | Basis | Consequence if false | Validation owner or path |
|---|---|---|---|
| `[provisional claim]` | `[evidence or rationale]` | `[impact]` | `[owner, method, or unknown]` |

## Unknowns

| Unknown | Blocking? | Why it matters | Resolution path |
|---|---|---|---|
| `[unresolved question]` | `yes | no` | `[consequence]` | `[owner, next inquiry, or intentionally deferred]` |

## State register

Use this section for material content discussed during Gate 1 that must not be mistaken for an accepted decision.

| Item | State | What it may influence | Promotion condition |
|---|---|---|---|
| `[idea, implication, or choice]` | `Exploring | Hypothesizing | Aligned | Decided` | `[inquiry, draft, or downstream scope]` | `[explicit test or decision required]` |

## Dual acceptance

### Human Acceptance

- **Result:** `pending | accepted | withheld`
- **Statement:** `[Record the human's actual acceptance or reason it is withheld. Do not infer.]`
- **Accepted by:** `[name or role, if known]`
- **Date:** `[date or unknown]`

Test:

> Yes. This represents what I am trying to achieve and what I value.

### AI Readiness

- **Result:** `pending | ready | not ready`
- **Statement:** `[Record the AI's readiness or the precise consequential gap.]`
- **Agent or model:** `[identifier if useful]`
- **Date:** `[date or unknown]`

Test:

> Yes. I have sufficient context to reason and act against this intent without filling consequential gaps with assumptions.

## Traceability and handoff

- **Governing sources:** `[links or exact artifact versions]`
- **Downstream items governed:** `[none yet, or references]`
- **Active reconciliation events:** `[none, or references]`
- **Fresh-agent minimum context:** `[additional sources that must accompany this artifact]`

## Revision record

| Version | State | Change rationale | Human Acceptance | AI Readiness | Supersession impact |
|---|---|---|---|---|---|
| `[version]` | `draft | accepted | suspended | superseded` | `[why this version exists]` | `[result/date]` | `[result/date]` | `[items to review or supersede]` |

## Gate result

- **Gate 1:** `open | passed`
- **Reason:** `[which acceptance or readiness conditions are satisfied or unresolved]`
- **Authorized next interface if passed:** `Given accepted Governing Intent, what must be true for that outcome to occur?`
