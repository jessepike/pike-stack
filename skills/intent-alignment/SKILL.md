---
name: intent-alignment
description: |-
  Establishes, validates, hands off, or reconciles a durable Governing Intent before planning or execution. Triggers: "intent alignment", "governing intent", "let's align our intent", a fresh agent needing governing context, or evidence conflicting with accepted intent. Distinct from session-handoff/session-wrap, which govern session continuity, not what the work is for.
---

# Intent Alignment

Establish a shared human-AI model of what should be achieved and why. Produce a compact Governing Intent that is easy for a human to steer from and explicit enough for a fresh agent to use without inventing consequential context.

Use this sequence:

> **Explore → Clarify → Challenge → Compress → Test → Align → Commit**

## Non-negotiable controls

- Keep outcomes distinct from mechanisms, plans, tasks, and artifacts.
- Require explicit **Human Acceptance** and independent **AI Readiness** before Gate 1 passes.
- Label material ideas as **Exploring**, **Hypothesizing**, **Aligned**, or **Decided**.
- Treat lower-level reasoning as a probe unless it has been explicitly decided at the appropriate gate.
- Never allow downstream learning to edit accepted intent silently. Use reconciliation and create a new accepted version.
- Treat unknowns as unknowns, not permission to invent answers.
- Do not design Gate 2. Preserve only its interface: **Given accepted Governing Intent, what must be true for that outcome to occur?**

## Find the accepted Governing Intent before asking anything

Do this first, in every mode, before the first question. Never open by asking for a
path, a version number, or a commit. That is state the filesystem and Git already hold.

1. **Resolve the conventional intent path.** A project's current accepted Governing
   Intent lives at `intent.md` in the repository root, with `docs/intent.md` as the
   supported alternate. Check the root path first, then the alternate. If the project
   has an `AGENTS.md`, its orientation sequence names the path authoritatively — read
   that rather than guessing.
2. **Read the artifact completely** before asking questions or proposing changes.
3. **Resolve its identity yourself.** Git is the version record. Use
   `git log -1 --format='%H %cd' -- <path>` for the commit that last changed it and
   when, and `git status --short -- <path>` to see whether it has uncommitted edits.
   Cite that identity when you state which version governs.
4. **Say what you found**, in one line: the path, the commit, the date, and whether
   the file is dirty. If the artifact holds a North Star rather than a Governing
   Intent, say so — they are different things that share a home.
5. **Only ask if discovery genuinely fails.** If no intent artifact exists, say that
   plainly and proceed in Establish mode. Ask the user for a location only when a
   project is laid out unconventionally and search has not found it.

## Choose the operating mode

Infer the mode from context and state which one you chose and why. Do not ask the user
to pick a mode.

| What you found | Mode | Why |
|---|---|---|
| No accepted Governing Intent, or a new or insufficiently defined effort | **Establish** | There is nothing to continue from; create it. |
| An accepted Governing Intent, and this is a fresh session, a parallel session, or a new agent picking up existing work | **Handoff check** | The artifact exists; the question is whether it can be acted on without invention. |
| Downstream evidence, results, or work that conflicts with the accepted intent | **Reconcile** | Accepted intent is being challenged and must not be edited silently. |

1. **Establish** — create Governing Intent for a new or insufficiently defined effort.
2. **Reconcile** — evaluate evidence or learning that may require a new intent version.
3. **Handoff check** — determine whether a fresh agent can reliably continue from an existing artifact.

If the signals are genuinely mixed, prefer the mode that preserves the most: Reconcile
over Handoff check, and Handoff check over Establish. Establishing a new intent when an
accepted one already exists discards governing authority, which is the costliest of the
three mistakes. State the mode you chose, and say what would change your mind.

If a mode change becomes obvious mid-conversation, say so and switch. A Handoff check
that surfaces a real conflict becomes a Reconcile.

## Control reasoning altitude and state

Reason at the highest unresolved altitude:

1. Purpose — why this matters
2. Outcome and value — what changes, for whom, and why it is worth creating
3. Necessary conditions — Gate 2 boundary
4. Mechanisms and capabilities
5. Interventions
6. Tasks and artifacts
7. Evidence and learning

Do not descend because the user mentioned a solution. Ask what outcome the proposed solution should cause.

Allow temporary descent into “how” only to test Gate 1. Before descending:

- label the content **Exploring** or **Hypothesizing**;
- state what uncertainty about intent the probe will test;
- avoid recording the mechanism as accepted context.

After the probe, return to purpose/outcome altitude. Preserve only what it clarified about intent, value, success, boundaries, assumptions, or unknowns.

Use these state meanings consistently:

| State | Meaning | Permitted use |
|---|---|---|
| **Exploring** | Candidate framing, question, analogy, or possibility | Inquiry only |
| **Hypothesizing** | Provisional claim or implication under test | May guide testing, not work |
| **Aligned** | Human and AI share the current understanding | May enter the draft, but is not automatically authorized |
| **Decided** | Explicitly accepted choice within stated scope | May govern downstream work |

Never infer a state change from silence, repetition, enthusiasm, or detail.

## Establish mode workflow

### 1. Explore

Begin with the user's current framing. Discover:

- why the effort matters now;
- what change they want in reality;
- who should receive value and how;
- what would be observably different if it worked;
- what must remain true;
- what is outside scope;
- what they believe but have not verified;
- what remains unresolved.

Use a conversational rhythm. Ask the smallest useful set of questions, then reflect back what changed in your understanding. Do not force the template field by field when discourse will reveal the model more naturally.

### 2. Clarify

Make consequential language explicit. For each vague term, determine what it means in this effort and what it does not mean.

Separate:

- outcome from deliverable;
- beneficiary value from internal activity;
- success evidence from implementation milestones;
- constraint from preference;
- assumption from known fact;
- unknown from a decision deferred without consequence.

If a proposed “goal” is a capability, plan, or artifact, ask what change it is meant to cause.

### 3. Challenge

Test the emerging model without taking ownership of the human's value judgment.

- Ask recursive “why” questions until another level adds no useful governing value.
- Look for a goal that is actually a means.
- Test who benefits, who bears costs, and whose behavior must change.
- Surface contradictions among outcome, success, boundaries, and constraints.
- Ask what must not be optimized even if it would make delivery easier.
- Test whether success could be declared while the desired outcome remained absent.
- Identify assumptions whose failure would materially change intent.

Keep challenges in **Exploring** or **Hypothesizing** until reconciled.

### 4. Compress

Periodically say, in substance, “The way I currently understand this is…” and present:

- three to five concepts the human can hold in mind;
- one short relationship or causal chain;
- the most important boundary;
- the largest unresolved unknown.

Ask the human to correct the compressed model. Repeat when exploration materially changes it. Compression is a synchronization test, not a decorative summary.

### 5. Test

Test the candidate intent before requesting acceptance.

#### Outcome test

- Does the desired outcome describe a change in reality rather than a chosen solution?
- Can success be recognized without merely checking that work was completed?
- Are the beneficiaries and value explicit?

#### Coherence test

- Do purpose, outcome, value, success, and boundaries reinforce rather than contradict one another?
- Are assumptions and unknowns visible?
- Are blocking unknowns identified as blocking?

#### Implication-probe test

When necessary, descend briefly into a hypothetical mechanism. Use wording such as:

> **Hypothesizing:** If this is the desired outcome, it may imply X. I am not proposing or deciding X; I am testing whether that implication exposes a missing boundary or a misunderstanding of the outcome.

Return immediately to Gate 1 and update only the intent model.

#### Fresh-agent test

Determine whether an agent with no conversation history could explain:

- why the effort exists;
- what should change and for whom;
- what success would look like;
- what it must not optimize or change;
- which assumptions and unknowns constrain action.

If the agent would need to invent a consequential answer, continue Gate 1.

### 6. Align

Draft the Governing Intent using `assets/governing-intent-template.md`. Keep the accepted model compact; link supporting context rather than embedding the whole discovery conversation.

Once accepted, it belongs at the project's conventional intent path — `intent.md` at the repository root, or `docs/intent.md` where the project already uses that alternate. Put it where the project's existing intent artifact already lives rather than introducing a second location. If that file already holds a North Star, add the Governing Intent alongside it; the two coexist, because a North Star governs whether an effort belongs to the project at all and a Governing Intent governs a specific effort within it. Committing the artifact is what gives it a version, so say which commit records the accepted version.

Present the complete draft and state that all unaccepted mechanisms remain Exploring or Hypothesizing. Incorporate corrections until the human and AI can represent essentially the same model.

Request explicit Human Acceptance using this test:

> **Human Acceptance:** “Yes. This represents what I am trying to achieve and what I value.”

Do not infer acceptance. Record the human's actual statement or mark it **pending**.

### 7. Commit

Independently evaluate AI Readiness:

> **AI Readiness:** “Yes. I have sufficient context to reason and act against this intent without filling consequential gaps with assumptions.”

Withhold readiness and explain the gap when any consequential ambiguity, contradiction, missing boundary, or blocking unknown would require invention.

Pass Gate 1 only when:

- Human Acceptance is explicit and unqualified for this version;
- AI Readiness is explicit and unqualified for this version;
- the artifact has an intent ID, version, and lifecycle state;
- no hypothetical mechanism appears as a decision;
- blocking unknowns are resolved or the human explicitly changes the intended scope so they no longer block.

On pass:

- mark the lifecycle state **accepted**;
- mark the accepted fields and compressed governing intent **Decided**;
- record both acceptance statements and their dates if known;
- identify the version as the governing input to downstream work;
- preserve prior accepted versions rather than overwriting them.

If either acceptance is absent, mark the lifecycle state **draft** and Gate 1 **open**.

## Reconcile mode workflow

Trigger reconciliation when evidence or downstream work suggests that purpose, outcome, value, beneficiaries, success, a boundary, or a material assumption may be wrong; when an unknown becomes blocking; when traceability fails; or when agents use different intent versions.

1. Keep the last accepted version intact and authoritative unless the human explicitly suspends it.
2. Create an **Intent Reconciliation Event** that records the source, evidence, conflict, affected fields, and downstream impact.
3. Label the proposed revision **Exploring** or **Hypothesizing**.
4. Identify decisions, tasks, and artifacts that may become review-required or superseded.
5. Re-enter the relevant Establish steps at Gate 1 altitude.
6. Produce a new version and concise change rationale.
7. Re-run both Human Acceptance and AI Readiness. Never carry acceptance forward automatically.
8. After dual acceptance, mark the prior version superseded and propagate the new version through handoffs and trace links.

Treat any semantic change as requiring dual re-acceptance. Record even editorial corrections; do not let “cleanup” hide a change in meaning.

## Handoff-check workflow

Assemble the packet yourself first, using the discovery steps above. Report what is
missing; do not ask the user to supply what you can read.

Require this minimum packet:

- current accepted Governing Intent with intent ID and version;
- assigned scope and its trace to the intent;
- relevant Decided items and their authority;
- active assumptions, unknowns, and reconciliation events;
- reliable artifact versions or evidence sources.

Before acting, restate:

1. why the effort exists;
2. what change is sought and for whom;
3. what success would look like;
4. what must not be optimized or changed;
5. how the assigned scope contributes;
6. which intent version governs;
7. whether any material conflict requires reconciliation.

Declare **AI Ready** only if the packet supports that restatement without consequential invention. If not, identify the precise missing or conflicting context and keep the handoff blocked.

## Output contract

Produce these outputs as applicable:

1. **Current compressed model** during exploration, clearly marked non-governing.
2. **Governing Intent artifact** using the bundled template.
3. **Gate result:** open or passed, with separate Human Acceptance and AI Readiness results.
4. **Reconciliation record** when accepted intent is challenged.
5. **Fresh-agent handoff** that cites the exact accepted intent version.

Keep decided content separate from discussion notes. Preserve traceability to sources without requiring a fresh agent to replay the original conversation.

## Stop boundary

After Gate 1 passes, stop unless the user explicitly requests downstream work. Preserve this and only this Gate 2 interface:

> **Given accepted Governing Intent, what must be true for that outcome to occur?**

Do not select a Gate 2 method, derive necessary conditions, choose mechanisms, or begin solution design while operating this skill unless a separate, authorized workflow governs that work.
