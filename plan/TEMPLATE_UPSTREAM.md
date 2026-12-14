# Upstream sync manifest (full template)

Canonical source for downstream alignment: [markheydon/csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full) branch **`main`**.

Use [`.cursor/commands/sync-from-oss-template.md`](../.cursor/commands/sync-from-oss-template.md) in a product repo to apply this manifest. Maintainer-only basic variant generation: [TEMPLATE_SYNC.md](TEMPLATE_SYNC.md).

## Tier A - copy verbatim when present downstream

Replace with upstream `main` unless the path does not apply (stack already removed, ecosystem absent).

| Path |
| --- |
| `.cursor/commands/update-dependabot.md` |
| `.cursor/commands/sync-from-oss-template.md` |
| `.cursor/commands/do-analyse-after-tasks.md` |
| `.cursor/commands/do-converge-after-implement.md` |
| `.cursor/commands/do-implement.md` |
| `.cursor/commands/loop-code-review.md` |
| `.agents/skills/update-dependencies/**` |
| `.cursor/rules/skills-location.mdc` |
| `scripts/verify-no-em-dash.sh` |
| `scripts/README.md` |
| `plan/LABEL_STRATEGY.md` |
| `plan/PULL_REQUEST_POLICY.md` |
| `plan/TEMPLATE_UPSTREAM.md` |

After copying commands that mention `Repo.slnx`, preserve the **downstream** solution file name.

## Tier B - merge selectively

Port template-shaped blocks; keep product-specific skills, prose, and extra plugins.

| Path | Merge focus |
| --- | --- |
| `AGENTS.md` | Skills tables, precedence, CPM, template scaffolding rules, PR workflow |
| `CONVENTIONS.md` | Shared sections only when downstream has not intentionally diverged |
| `.cursor/settings.json` | Add missing plugin bundles; do not remove product-only plugins |

## Tier C - do not overwrite

Report drift unless the user explicitly asks.

| Path |
| --- |
| `GOALS.md`, `SCOPE.md` |
| `README.md` (product body) |
| `src/`, `tests/` |
| Root solution and project names |
| `adr/`, `specs/` |
| Product-only `.agents/skills/` (for example `mudblazor`) |
| Customised `code-review/SKILL.md` |

## Tier D - regenerate

| Path | Method |
| --- | --- |
| `.github/dependabot.yml` | Follow [update-dependabot](../.cursor/commands/update-dependabot.md); respect downstream ecosystems and `gh label list` |

## Tier E - hygiene (optional, user confirms)

When stack decisions are final in a product repo: delete `scripts/remove-*.sh`, `scripts/lib/`, `.github/workflows/verify-stack-scripts.yml` per [scripts/README.md](../scripts/README.md).