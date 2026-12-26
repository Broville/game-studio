# Broville Game Studio
**Handbook v0.1 · December 2026**

A reusable, engine-agnostic production workflow for small game teams and coding agents. Start with a playable loop, choose the smallest suitable toolchain, prove it runs, then improve it.

## Start here
- [AGENTS.md](AGENTS.md) — entry point for humans and coding agents.
- [Production playbook](PLAYBOOK.md) — design, prototype, playtest and release.
- [Asset pipeline](ASSETS.md) — find, author, optimize and attribute reusable art.
- [Skill directory](SKILLS.md) — choose a workflow from [Broville/skills](https://github.com/Broville/skills).
- [Milestone template](templates/MILESTONE.md) — define the goal, acceptance tests and release evidence.
- [Decision template](templates/DECISION.md) — preserve why a choice was made.
- [Contributing](CONTRIBUTING.md) — propose and review reusable improvements.

## Boundaries
This is a public process handbook, not a collection of proprietary games, installed engines, paid services, credentials, or game assets. Each game owns its code, design canon, deployment settings, playtest data and release authority. Keep those in the appropriate project repository. Adopt an engine or dependency because a measured requirement justifies it, not because it appears in a tool list.

## Codex marketplace

The studio marketplace lists the Game Studio handbook plugin and all eleven original Broville/skills category bundles, referenced at a reviewed Git revision. It does not duplicate skill files or install plugins automatically. Register the marketplace in a supported ChatGPT desktop app using **Plugins → Add Marketplace** and `https://github.com/Broville/game-studio`, or the CLI:

```bash
codex plugin marketplace add Broville/game-studio --ref main
codex plugin list --marketplace broville-game-studio --available --json
```

Install the studio plugin, then only the bundles you need (Creative and Software Development are useful starting points). For individual skill listings instead of bundles, the separate [Broville Skills marketplace](https://github.com/Broville/skills) remains available. Avoid installing duplicate copies via both catalogs. The shared bundles are pinned to the reviewed revision, and changes to those references should be reviewed and validated before updating the catalog. This is a Git-backed marketplace, not submission to the universal public Plugins Directory.
