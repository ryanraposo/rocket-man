# rocket-man Hermes skill tap

A [Hermes skill tap](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills#publishing-a-custom-skill-tap) for **rocketman** — the staged implementation controller that turns a feature request into a researched, staged, verifiable implementation coordinated through GitHub Issues and pull requests.

## Subscribe

```bash
hermes skills tap add ryanraposo/rocket-man
hermes skills search rocketman
hermes skills install ryanraposo/rocket-man/rocketman
```

## Skill

- `skills/rocketman/SKILL.md` — canonical workflow (investigate, plan, stage, implement, verify, close out).
- `skills/rocketman/references/` — GitHub workflow, staged delivery, installer contract.
- `skills/rocketman/contracts/rocketman.json` — normative contract.

## Two ways to install rocketman

| Method | Command | Best for |
|---|---|---|
| **Hermes skill tap** | `hermes skills tap add ryanraposo/rocket-man` then `hermes skills install ryanraposo/rocket-man/rocketman` | Installing the staged-implementation controller as a Hermes skill (`/rocketman`); passes Hermes' community-source security scan (no shell-piped installs). |
| **curl-bash bootstrap** | `bash install.sh --dry-run` then `bash install.sh` from a reviewed checkout | Installing rocketman's runtime payloads into OpenCode (`~/.config/opencode/skills/rocketman`) and Claude Code (`~/.claude/skills/rocketman`) with SHA-256 verified releases and reverse rollback. See [`install.sh`](./install.sh) and [`AGENTS.md`](./AGENTS.md). |

## Install rocketman itself (curl-bash bootstrap)

