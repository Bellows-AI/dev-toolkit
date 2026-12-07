# Bellows Claude Code plugins

The `bellows-ai` Claude Code marketplace:

- **dt**: development workflows. Fix an issue test-first with planner, implementer and reviewer
  agents, plan an issue into an executable spec, land a pull request, answer its review comments.
- **agent-telemetry**: reports each session's git repo and branch to a local Factory Stats dashboard.

```bash
claude plugin marketplace add Bellows-AI/dev-toolkit
claude plugin install dt@bellows-ai
```

## Source

This repository is generated. The plugins live in [Bellows-AI/bellows](https://github.com/Bellows-AI/bellows)
under `plugins/`. Every stable `vX.Y.Z` release there is published here within the hour by
`.github/workflows/sync.yml`, at the same version and tag. Open issues and pull requests against
bellows, not here.
