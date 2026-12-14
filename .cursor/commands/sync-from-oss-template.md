# Sync from C# OSS template (`main`)

Align this repository's **shared template governance** with the current [csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full) **`main`** branch. Use in **downstream product repos** forked from the template; do not replace [plan/TEMPLATE_SYNC.md](../../plan/TEMPLATE_SYNC.md) (maintainer workflow for the basic template).

Manifest reference: [plan/TEMPLATE_UPSTREAM.md](../../plan/TEMPLATE_UPSTREAM.md).

## Your job

1. Obtain upstream `main` read-only.
2. Apply tiers A–D (and E when confirmed).
3. Validate with this repo's solution name and report a summary table.

Do not open a pull request or commit unless the same request explicitly allows it.

## Obtain upstream

Prefer a shallow clone when `git` and network are available:

```bash
git clone --depth 1 --branch main https://github.com/markheydon/csharp-oss-template-full.git /tmp/csharp-oss-template-full-upstream
```

If a sibling clone exists (for example `../csharp-oss-template-full`), run `git fetch origin main` there and read `origin/main` instead.

If clone fails, fetch individual paths via `https://raw.githubusercontent.com/markheydon/csharp-oss-template-full/main/<path>` or `gh api` for small fixes only.

Never modify the upstream checkout; only read and copy or merge into **this** repo.

## Scope

If the user did not specify, ask once: **full governance sync** (default) versus **deps and Dependabot only** (tier A `update-dependabot`, `update-dependencies` skill, tier D `dependabot.yml`, plus related `AGENTS.md` CPM lines).

## Downstream preservation (mandatory)

- **Solution name:** detect the primary `*.slnx` or `*.sln` at the repo root. When copying command files from upstream, keep **this repo's** solution name in build/test blocks (do not rename the product back to `HugoMatters.slnx`).
- **Stacks removed:** if Aspire or Spec Kit markers are already absent (remove scripts ran), do not reintroduce stack-specific paths or `<!-- BEGIN STACK:* -->` regions from upstream.
- **Stacks never added:** if this repo never had Spec Kit assets, do not add `.specify/` or speckit skills from upstream.
- **Product skills:** do not delete or overwrite tier C paths (see manifest).

## Apply sync

Follow [plan/TEMPLATE_UPSTREAM.md](../../plan/TEMPLATE_UPSTREAM.md):

| Tier | Action |
| --- | --- |
| **A** | Copy verbatim from upstream when the path exists downstream or should be added |
| **B** | Merge `AGENTS.md`, `CONVENTIONS.md`, `.cursor/settings.json` as described in the manifest |
| **C** | Skip overwrite; list files with notable drift in the report |
| **D** | Regenerate `.github/dependabot.yml` using [.cursor/commands/update-dependabot.md](update-dependabot.md) for **this** repo's ecosystems and labels (`gh label list`) |
| **E** | Optional: delete `remove-*` scaffolding per [scripts/README.md](../../scripts/README.md) when the user confirms stack decisions are final |

Produce a summary:

| Status | Paths |
| --- | --- |
| Updated | … |
| Skipped (tier C or not applicable) | … |
| Manual follow-up | … |

## Validate

From this repo root, using the **local** solution file name:

```bash
bash scripts/verify-no-em-dash.sh
dotnet format <Solution>.slnx --verify-no-changes
dotnet build <Solution>.slnx -c Release -warnaserror
dotnet test <Solution>.slnx -c Release --no-build
```

Fix failures caused by the sync before finishing.