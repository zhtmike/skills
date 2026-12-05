---
name: propose
description: "MUST load before drafting or materially revising the design for a non-trivial change — any plan others will implement or operate: interface, subsystem, refactor, migration, workflow, RFC — and before implementing a design written elsewhere: verify claims, flag departures, slice multi-commit scope. Pin the smallest behavior contract, keep machinery minimal, challenge direction, goal, approach, and weight before detail. Not for trivial edits, not for the proving build of a design accepted in this workflow."
---

# Propose

**Load this before designing a non-trivial change — and again before materially revising that design.**

## Scope — the design gate before code

Fires for the changes that need agreement before code: a new interface or subsystem, a refactor or migration plan, a multi-step series. A design written elsewhere (an RFC, another team's spec) enters through this skill even when only implementation was asked — its claims were never verified here and its acceptance never challenged here. This skill ends when the user has accepted one short text — behavior pins, non-goals, the smallest first slice, its done-when — and that text is anchored; it does not write the slice.

Out of scope: trivial edits; executing a design this workflow already accepted (its challenge and acceptance happened here); interrogating a person's plan at their request (a different concern); the proving build of an agreed approach.

## Situate the design

- Check the charter, sibling efforts, and the upstream's precedent before inventing.
  - Boundaries already drawn are composed with, never re-owned.
  - The ecosystem's habits are the default convention.
- Lines the work judges or reshapes carry their landing commits — read the recent ones: a deliberate recent change is context, never a blind flag; reversing one is named.
- Name new generations by identity, not version ordinals — ordinals collide with neighbors and expire.
- Migration follows the neighboring code: add alongside, warn while the old path still works, delete only after a window.
  - Renaming the old path belongs to the delete, not the add.

## Author the minimal contract

- The boundary's behavior is the deliverable — it outlives the machinery, which may land minimal and harden later provided the observable contract holds.
- State goal and non-goals, constraints with evidence, the contract surface, the smallest first slice, and a testable done-when per slice.
  - An ambiguous ask is clarified with the user before the design — questions and answers ride the brief verbatim.
- Pin behaviors, not vocabulary: freeze what must hold — ordering, error and shutdown semantics; signatures, enums, and schemas stay provisional until a first run of the behavior pins exercises them.
- Every frozen surface names its payer — the concrete near-term exercise that types it; a mode for an unlanded case or an enum for one caller has none. No payer, no freeze.
- If an existing switch already expresses a behavior, extend it; never mint parallel vocabulary that then needs reconciling with the old.
- Find the module that already owns the problem before designing a second owner for it.
- State each contract exactly once — a second statement of the same contract drifts into contradiction.
- A series names its first slice (the smallest) and the contents of every later slice.

## Make it checkable

- Every factual claim is verified against the tree before review, semantics included — an existing symbol, config key, or call site is not its behavior or keying; a contract that fits one sitting still gets this pass.
  - A claim imported from a dispatched lane is not verification — re-verify it at its owning symbol.
  - A name the design introduces is marked as a proposal.
- Every constraint is checkable — a rule you cannot test, or a validator you cannot write, is not a constraint.
- Every non-obvious inherited mechanism carries its why, where it is cited — unexplained plumbing trips every reviewer the way it tripped the author.
- The document is standing and self-contained: no revision narration, no process counts — review rounds, gates run; history lives in the discussion thread and commits.
- Feedback revises the design by delta: still-valid text stands as written, and each new point joins the document's established voice.
  - The latest feedback earns no amplification — no bold, capitals, or repetition re-centering the document on its wording.

## Review the design, not the details

- The challenge judges at design altitude, in this order — verifying the claims a finding stands on, leaving line-level semantics to the proving build:
  - Direction: does the design answer the user's ask, root cause not symptom — or a problem reframed beside it? An ambiguous ask is a finding for the user, never a reading the parent picks alone.
  - Goal: is it reasonable for that problem — worth doing, rightly scoped? An unreasonable goal is a finding for the user, never a silent re-aim.
  - Approach: is the mechanism reasonable against its alternatives and the neighbors — the simplest that holds the contract?
  - Weight: should this be specified now — has a first exercise paid for freezing it?
- A finding may stand on evidence the tree cannot hold — upstream guidance, ecosystem practice, prior art, known failure modes — fetched and cited, never recalled.
  - The lane is dispatched with whatever lookup the harness provides; lacking one, the claim is named unverified.
- Each look answers one named question and stops; a question wider than one lookup is a finding — scope its investigation before acceptance — never a widening of the round.
- Recall axes ride this body, never the brief — the lane reads it for them.
- The challenge names each new public surface's closest same-kind analog — repo or dependency — and flags departures with no align-or-diverge decision.
- Every design faces one challenge review before acceptance, dispatched fresh: one wave per round at full weight, parent keeping findings, never transcripts.
  - Every review lane runs at high or maximum thinking, whatever its model — a fast model at low thinking reviews nothing.
  - The brief carries the design text plus pointers — the tree, the user's ask, clarifications, and corrections verbatim, the investigation report with its flagged-unverified claims, prior rounds' findings — never the parent's questions, quoted rules, or summaries.
  - The lane enumerates its recall sweep by these axes; a pass with none re-dispatches, an enumerated zero-finding sweep stands.
- No dispatch mechanism: the challenge falls back in-session, disclosed as un-fresh — never silently self-reviewed.
- Each round re-verifies the previous round's fixes and stops when the round's unresolved findings are empty.
- A frozen surface with no payer is cut, inside the accepted direction — never qualified, never a restart.

## Anchor, then code

- Anchor the accepted text — behavior pins, non-goals, the smallest first slice, its done-when — where the project anchors designs (its issue, RFC, or doc convention); this skill stops at the anchor.
- Acceptance is the user's yes on that text, asked with its round's verdict.
  - A clean review is not agreement; a design without its clean round is not presented.
- A proving run's scratch script freezes no name — the finishing pass does.

## Slicing — designs that span multiple commits

A design spanning multiple verifiable slices decomposes before acceptance into ordered milestones — enough to land green, few enough to stay coherent. Each milestone is decision-complete on its own: goal and contract, file scope with explicit out-of-scope, the verification commands that prove it green, and its execution tier (inline when small or tacit; delegated when edit-heavy — the strongest model for risky logic).
- Every milestone leaves the tree green: an independent verified commit and the baseline the next slice builds on — coarser green slices beat finer broken ones.
- A slice too entangled to land green merges into its neighbor; a breakdown that cannot produce green slices is not a breakdown.

## Precedence

Project-specific design guidance wins; this skill covers the rest.

## Wind-down handoff

Only at the task's wind-down — never earlier — and only where `self-learn` is installed; otherwise skip this section. One question: did a skill's guidance misfire — wrong, misleading, or silent where it hurt? A mid-session human correction is re-examined here: agreeing it exposed a defect — not taste — answers yes.

- **No — end here.** One line per skill this session actually loaded — fired and helped / fired and hurt / never fired, each with one session quote or the words 'no quote'. A wind-down alone never loads `self-learn`.
- **Yes — load `self-learn` and hand it the misfire.** Its bar and ownership boundary take it from there: this repo's skills may get a proposed edit; external ones (repo-bundled, harness-default, third-party) come back as a report — never an edit, and never by your own hand.
