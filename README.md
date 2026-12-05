# zhtmike/skills

Personal agent skills — harness-agnostic (pi, OpenCode, Claude Code), self-contained, one concern per skill. Installed as symlinks so this repo stays the single source of truth.

## Skills

| Skill | Load when | Scope |
|---|---|---|
| `spike` | before building anything unproven — new feature, POC, prototype, tricky change, any code whose shape is still being learned | exploration license: make it work, demonstrate with a real run of the claimed behavior (that run is what settles the approach), defer polish and abstraction |
| `propose` | before drafting or materially revising the design for a non-trivial change — any plan others will implement or operate: interface, subsystem, refactor, migration, workflow, RFC — and before implementing a design written elsewhere | smallest behavior contract: pin what must hold, leave names provisional until a first exercise, verify claims, challenge direction, goal, approach, and weight before detail; ends at the anchored, accepted text |
| `coding-style` | before any edit to code that already works, and before a demonstrated change is declared done or committed | the finishing pass: minimal diffs, fail-fast, comment hygiene, tests and docs with the change |
| `commit-gate` | before any git write action (commit / amend / rebase / push) | approval-gated actions on the user's own remote, commit-message conventions, fresh-review commit gate |
| `conversation-gate` | before any PR or issue operation (create / merge / close / reopen / delete / label / text update / comment / reply), and while commits land on a branch with an open PR | approval-gated PR and issue lifecycle: fresh-ask rules, never-bundle destructives, agent text conventions on those surfaces (reader-first bullets, self-contained accounts, body synced with landed commits, PR draft file, AI marker) |
| `code-review` | before reviewing a PR or a review branch on the user's behalf | deep, necessity-first review — every claim and cited link verified, every hunk held to scope; may span multiple dispatched agents; review texts returned in-result (comment/reply/summary), posted only on the user's explicit go |
| `survey` | before any intensive, broad investigation | typed decomposition, budgets, claim-based findings, verification lane only when the answer gates a risky decision, synthesis schema |
| `self-learn` | when a task's lessons are to be encoded into an owning skill — the wind-down pass (task settled, an owning skill misfired; its closing handoff surfaces this, never wind-down alone) or the user's explicit request, whatever the wording; zhtmike's setups only | proposes a one-file edit to a skill owned by this repo only (repo-bundled, harness-default, third-party skills are reported, never edited): scar verbatim, falsifier, firing report, full gates — never new skills, not for fully user-specified edits |
| `h800-env-setup` | before creating or repairing a Python/GPU env on the H800 cluster | conda + cuda-compat, uv vs pip, flashinfer JIT toolkit |
| `h800-run-jobs` | before launching any long-running GPU job — or diagnosing a launch that left no job running | ssh-detach launch pattern, compat exports, GPU selection |
| `h800-monitor-jobs` | while any long-running GPU job is in flight | polling cadence, failure signatures, cleanup checklist |

The `h800-*` skills apply only on H800 cluster nodes (driver 535 / CUDA 12.2) — install them there, not on every machine.

## Install

skills CLI (installs as symlinks; `skills update` propagates):

```bash
npx skills add zhtmike/skills --global -a <agent> --skill spike --skill propose --skill coding-style --skill commit-gate --skill conversation-gate --skill code-review --skill survey --skill self-learn
```

Or manually:

```bash
git clone https://github.com/zhtmike/skills ~/gitlocal/skills
mkdir -p ~/.agents/skills
ln -sfn ~/gitlocal/skills/coding-style ~/.agents/skills/coding-style   # repeat per skill
```

`~/.agents/skills/` is the cross-agent standard directory (pi reads it natively; Claude Code and OpenCode use their own — symlink accordingly). Reload after any change (`/reload` on pi).

## Authoring

See [CONTRIBUTING.md](CONTRIBUTING.md) — trigger-first descriptions, sections by concern, self-containment (one exception: the standard wind-down handoff to `self-learn` closing every body but its own), harness-agnostic wording, rules that state behavior rather than spelling, atomic one-rule lines. Every skill change passes `scripts/check.sh` (wired via pre-commit; see CONTRIBUTING) and the fresh-review commit gate (`commit-gate`).
