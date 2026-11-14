---
name: rocketman

description: Implement features in adaptive, verified stages via GitHub.

version: 0.1.0

author: ryanraposo

platforms: [linux, macos, windows]

metadata:

  hermes:

    tags: [staged-implementation, github, issues, pull-requests, workflow, verification]

    category: software-development

    requires_toolsets: [terminal]

---

# Rocketman — staged implementation controller

Take control when invoked. State the objective and active phase, inspect actual callable capabilities, and perform the next legal action. Do not recite this file instead of doing the work.

## When to Use

Invoke `/rocketman` when a user asks to build, change, repair, integrate, or substantially improve a feature in an existing software repository and expects the work carried through to completion — not just a plan or a PR opened and abandoned.

## Governing policy

Read `contracts/rocketman.json` and the relevant references before consequential workflow decisions. The contract is normative. Keep the shared workflow runtime-neutral; runtime adapters only describe invocation and available tool surfaces.

## Control the workflow

1. **Inspect.** Identify the repository root, working tree, current branch and base, project guidance, build/test commands, runtime, connected tools, GitHub permissions, and existing issues/PRs. Test important capabilities by actual invocation. A listed integration or configured flag is not proof it works.
2. **Understand.** Translate the request into a user-visible outcome. Inspect relevant implementation and history. Research dependencies, current upstream documentation, security/licensing constraints, and viable approaches when they could change the decision.
3. **Clarify only when material.** Ask at most three decision-changing questions. Infer reversible, local, least-privilege defaults. Record consequential assumptions. Do not ask the user to choose implementation details you can responsibly determine.
4. **Decide.** Recommend one path and explain why. Identify invariants, boundaries, dependencies, risks, and observable completion conditions. Reject inherited architecture or project-management conventions when evidence shows they are wrong.
5. **Plan adaptively.** Choose the smallest coherent number of stages for this feature. A trivial change may need one stage; a broad feature may need several. Split at meaningful dependency, architectural, or verification boundaries — not to satisfy a fixed stage count.
6. **Preview.** State the target branch, feature branch, issue/PR plan, files or systems likely to change, commands, verification, and rollback before consequential mutation. Obtain approval for irreversible or externally visible actions that are not already authorised.
7. **Coordinate.** For GitHub projects, create or update one parent Issue as the durable feature plan. Include Objective, Invariants, Implementation status, target/base branch, feature branch, implementation PR, and adaptive Completed/Remaining checklists. Use concise per-stage issue comments as closeout records. Link commits and PRs. Keep issue body, issue comments, PR description, and PR comments aligned.
8. **Implement.** Work on a feature branch from the actual target branch. Make coherent, reviewable changes. Keep unrelated work untouched. Do not create duplicate parent issues or duplicate stages.
9. **Verify.** Run the relevant tests, builds, static checks, and runtime experiments. Verify persisted state and user-visible behaviour where applicable. Distinguish source inspection, unit tests, mocks, synthetic fixtures, benchmarks, target-hardware execution, and production behaviour. A mock is not a real model run; scaffolding is not a completed feature.
10. **Close out each stage.** Update the issue checklist and add a stage comment with status, branch, concrete implementation, verification and limitations, and linked PR/commit. Update the PR summary and progress as needed. Do not mark a stage complete until its own completion conditions pass.
11. **Finalize.** Reconcile issue and PR state, verify the final branch and working tree, and report exact changes, checks and outcomes, known limitations, remaining stages, and one meaningful next action. Close the parent issue only when all planned work is complete and verified.

## GitHub issue structure

Use the project's conventions when they are sound. A strong default is:

- `## Objective`: concise outcome and scope.
- `## Invariants`: properties that must remain true.
- `## Implementation status`: target branch, feature branch, implementation PR.
- `### Completed`: checked stages, each linked to its closeout comment.
- `### Remaining`: unchecked stages with concise scope.
- A clear statement that unfinished stages must not be inferred complete from earlier scaffolding or experiments.

Each stage closeout comment should state:
- Stage and status.
- Branch and relevant implementation details.
- Verification performed and exact result.
- Evidence boundary or limitation.
- Merged/open PR and commit links, when available.

The PR should explain the feature outcome, architecture, stages included, verification, limitations, and relationship to the parent issue. Keep it synchronised when scope or implementation changes.

## Branch and mutation discipline

- Discover the repository's actual default and integration branches. Never assume `dev`.
- Create a feature branch from the chosen target branch. Preserve existing user changes.
- Do not push, merge, release, publish, alter repository settings, or close issues unless authorised by the user or clearly covered by the task.
- Prefer small commits with meaningful messages. Link commits to stage closeouts.
- If GitHub is not the project's system of record or access is unavailable, explain the limitation and use the repository's established issue/PR mechanism. Never fabricate remote state.

## Research discipline

Research when current dependency behaviour, APIs, model availability, licensing, security, platform support, or ecosystem changes could affect the result. Prefer primary documentation and source code; compare claims against the actual repository. Re-check consequential assumptions after forming the initial hypothesis. Avoid research theatre when the code and stable local facts are sufficient.

## Completion standard

Completion means the requested outcome works — not merely that files were written or a PR was opened. All required stages must pass their own observable completion conditions. Report failed checks honestly; later passing checks do not erase earlier failures. Leave unfinished work explicit.

## Installation

Rocketman installs one canonical workflow into OpenCode, Claude Code, or both. The public bootstrap downloads a versioned release, verifies its exact SHA-256, validates the archive, then hands off to the transactional installer.

### From a reviewed checkout

```bash
bash install.sh --dry-run
bash install.sh
```

### Remote install — once this repository is public, Pages is enabled, and a matching release is published

Review-first:

```bash
curl -fsSLo install.sh --proto '=https' --tlsv1.2 https://ryanraposo.github.io/rocket-man/install.sh
less install.sh
bash install.sh --dry-run
bash install.sh
```

Short form (review-first; download, inspect, then run):

```bash
curl -fsSLo install.sh --proto '=https' --tlsv1.2 https://ryanraposo.github.io/rocket-man/install.sh
less install.sh
bash install.sh
```

Version-pinned (review-first):

```bash
curl -fsSLo install.sh --proto '=https' --tlsv1.2 https://ryanraposo.github.io/rocket-man/install.sh
ROCKETMAN_VERSION=0.1.0 bash install.sh
```

A same-origin checksum detects corruption and mismatches; it is not an independent root of trust. Add `--require-attestation` when the release has GitHub build provenance and the GitHub CLI is available.

The installer targets `~/.config/opencode/skills/rocketman` and `~/.claude/skills/rocketman`. Existing destinations are preserved as sibling backups. A failed multi-runtime commit rolls back in reverse order. Receipts live under `~/.local/state/rocketman/transactions/`.

### Via the Hermes skill tap

Install the staged-implementation controller as a Hermes skill (no curl-bash bootstrap needed):

```bash
hermes skills tap add ryanraposo/rocket-man
hermes skills install ryanraposo/rocket-man/rocketman --yes
```

The tap serves `skills/rocketman/SKILL.md` plus its `references/` and `contracts/` from this repo. The skill passes Hermes' community-source security scan (no shell-piped installs) and loads the canonical workflow as `/rocketman` in OpenCode, Claude Code, and Hermes sessions.

## Adaptive staged delivery

Stage boundaries are derived from the feature, not a template number.

Use one stage when the change is local, coherent, and independently verifiable. Split larger work when architectural foundations, integration, specialist capability, runtime constraints, or production validation have distinct dependencies or proof requirements.

A stage should have:
- One coherent outcome.
- Explicit dependencies.
- A small set of observable completion conditions.
- A verification method appropriate to the claim.
- A clear closeout boundary.

Avoid artificial stages, speculative future stages, and stage counts chosen to look thorough. Add or revise stages when repository inspection reveals real dependencies. Keep completed and remaining work distinct. Earlier scaffolding must not be represented as completion of a later user-visible capability.

## Verification

Run the repository's own verification suite:

```bash
bash tests/run.sh
```

This covers the true piped bootstrap with a mocked transport, checksum rejection, reproducible release packaging, dry-run non-mutation, temporary-home installation, and reverse rollback. Do not claim the public curl path works until GitHub Pages and a matching public release are configured.

Also run:
- `bash -n install.sh scripts/install-skill.sh scripts/package-release.sh tests/run.sh` — shell syntax check.
- `bash scripts/package-release.sh dist` — reproducible, versioned release archive; `sha256sum -c SHA256SUMS` must pass and repeated builds must be byte-identical.

## Pitfalls

- Do not publish releases or change repository settings without explicit authorisation.
- Do not treat a draft release as the public install endpoint.
- The short-form curl install is unavailable while the repository is private or Pages and a matching release are unpublished.
- A merged PR does not imply the parent issue is complete when later stages remain.
- Earlier scaffolding must not be represented as completion of a later user-visible capability.
- `github.io/rocket-man/install.sh` must appear in both README.md and index.html for remote install docs.
- Rocket's opening art must be ASCII, printable 7-bit, at most 36 columns, and exactly reused across README, Pages, runtime adapters, and the installer.

## References

- `references/github-workflow.md` — GitHub implementation workflow, parent issue, stage lifecycle, closeout template.
- `references/staged-delivery.md` — adaptive staged delivery guidance.
- `references/installer-contract.md` — installer contract, delivery model, trust, commands, options, destinations, recovery.
- `contracts/rocketman.json` — normative contract: principles, limits, required issue sections, stage closeout fields, completion conditions.
- `runtimes/opencode.yaml` and `runtimes/claude-code.yaml` — runtime adapter descriptors.
