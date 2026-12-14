# Agent Instructions

These instructions keep agent changes aligned with Hugo Matters' experimental,
local-first CMS direction and existing project workflows.

## Project context

Hugo Matters is an experiment for solo Hugo site owners. It aims to support
editing site content locally, previewing a real Hugo build, and publishing
changes through Git branches and pull requests. It is not a stable product.

Before making a non-trivial change, consult the relevant sources of truth:

- [README.md](README.md) for the project overview and entry points.
- [.specify/memory/constitution.md](.specify/memory/constitution.md) for
  product principles and boundaries.
- The applicable feature documents under [specs/](specs/), especially its
  `spec.md`, `plan.md`, `tasks.md`, and `quickstart.md`.
- The existing implementation and tests for behaviour not specified there.
- [adr/](adr/) for accepted architectural decisions.

Do not assume `GOALS.md`, `SCOPE.md`, or `CONVENTIONS.md` exist; project
principles and feature specifications are maintained in the locations above.

## Language

UK English in documentation, comments, and user-facing text. Do not use the em
dash (U+2014).

## Tech stack

- .NET 10.0 (SDK pinned in [global.json](global.json)).
- xUnit v3 with Microsoft.Testing.Platform; NSubstitute when mocks are required;
  built-in asserts only.

## Architecture and quality

- Preserve the local-first model and Git as the source of truth.
- Follow the boundaries and constraints in the constitution and the applicable
  feature plan. Prefer the smallest design that meets the stated requirement.
- Protect repository credentials and other secrets. Never commit or log them;
  validate untrusted paths and content, and keep preview work confined.
- Keep user-facing errors actionable and show staged progress for operations
  comprising multiple steps.
- Add or update tests for behaviour changes, especially around repository
  operations, session lifecycle, preview isolation, and security-sensitive
  paths.

## Build and validation

The solution is [HugoMatters.slnx](HugoMatters.slnx). Continuous integration
follows [.github/workflows/ci.yml](.github/workflows/ci.yml):

```sh
dotnet restore HugoMatters.slnx
dotnet format HugoMatters.slnx --no-restore --verify-no-changes --verbosity minimal
dotnet build HugoMatters.slnx --no-restore
dotnet test HugoMatters.slnx --no-build --verbosity normal
```

For local application setup, including the Web CSS build, Aspire startup, and
GitHub App configuration, follow the feature
[quickstart](specs/001-hugo-matter-cms/quickstart.md).

## Skills

### Configuration inventory

[`.cursor/settings.json`](.cursor/settings.json) enables Cursor plugin bundles
for **dotnet-agent-skills** and **aspire-skills/aspire**. Plugin skills load from
the Cursor plugin cache, **not** from `.agents/skills/`. Do not pin `gitRef` in
settings unless the user explicitly asks.

| Source | In this repo |
| --- | --- |
| Project skills | [`.agents/skills/`](.agents/skills/) (authored in git) |
| .NET plugin bundles | `dotnet`, `dotnet-blazor`, `dotnet-test`, `dotnet-data`, `dotnet-nuget` |
| Aspire workflow bundle | `aspire-skills/aspire` (also vendored aspire skills under `.agents/skills/`) |
| Spec Kit | [`.cursor/skills/speckit-*`](.cursor/skills/) |
| `dotnet-inspect` companion | Vendored [`.agents/skills/dotnet-inspect/`](.agents/skills/dotnet-inspect/) |

### Project skills

| Skill | Use when |
| --- | --- |
| `aspire` and its related skills | Initialising, wiring, deploying, operating, or monitoring the Aspire app |
| `code-review` | Reviewing a branch, pull request, or local change set |
| `create-architectural-decision-record` | Creating or substantially updating an ADR |
| `documentation-writer` and `project-documentation` | Writing or updating project documentation |
| `dotnet-inspect` | Investigating .NET packages, APIs, assemblies, or version differences |
| `playwright-cli` | Running browser workflows or Playwright tests |
| `update-dependencies` | Updating dependency versions while respecting pinned SDK/TFM and framework-aligned release trains |
| `implementation-guardrails` | Non-trivial implementation, refactors, analyzer/build fixes, new abstractions |

Cursor-specific rules are in [`.cursor/rules/`](.cursor/rules/), and reusable
commands are in [`.cursor/commands/`](.cursor/commands/).

### Precedence (repository guidance wins)

| Topic | Use first | Plugin skill only when |
| --- | --- | --- |
| Implementation / architecture | `implementation-guardrails` + constitution / ADRs | `csharp-refactoring`, `csharp-expert`, `msbuild` for mechanical or build-specific work |
| Pre-merge review | `code-review` | - |
| Tests | `.cursor/rules/testing.mdc`, nearby test patterns | `run-tests`, `platform-detection`, `code-testing`, `test-gap-analysis` |
| NuGet / CPM | Explicit user approval in this file for add/remove packages; version bumps follow `update-dependencies` | `convert-to-cpm` for CPM structure only |
| EF Core | ADRs + feature plans | `optimizing-ef-core-queries` |
| Aspire / AppHost | `aspire` plugin router + vendored aspire skills + `dotnet-inspect` | - |

### Curated plugin routing

| Skill or bundle | Use when |
| --- | --- |
| `run-tests` | Choosing correct `dotnet test` / MTP flags for this solution |
| `platform-detection` | Uncertain test platform before running or filtering |
| `code-testing` | Writing or repairing xUnit tests (respect repo assert and mock rules) |
| `test-gap-analysis` | Checking whether tests would catch a production change |
| `csharp-refactoring` | Behaviour-preserving refactors (pair with `dotnet-breaking-changes` if public API) |
| `msbuild` | Build failures, targets, binlogs (not routine feature work) |
| `convert-to-cpm` | Central package management changes |
| `optimizing-ef-core-queries` | EF performance review |
| `aspire`, `aspire-init`, `aspireify`, `aspire-orchestration`, `aspire-monitoring`, `aspire-deployment`, `aspire-project-v2-migration` | AppHost wiring, CLI lifecycle, logs, deploy |

## Aspire and dependencies

When a distributed app is modelled in a .NET Aspire AppHost, consume every
integrated resource through the DI registrations and client types from the
matching Aspire integration package. Do **not** construct connections from guessed
or hard-coded connection strings when AppHost already models that resource.

Do not unit-test Aspire AppHost resource modelling or orchestration.

### Central package management

Do not add or remove NuGet packages unless the user has explicitly instructed
that work. When implementation **does** introduce packages, or when you are
explicitly maintaining central versions:

- Add package versions only in `Directory.Packages.props`.
- Pin each newly introduced package at the **latest stable version** available
  when it is added, using the
  [`update-dependencies`](.agents/skills/update-dependencies/SKILL.md) skill for
  train-aware version selection.
- After version changes, run the full test suite and the pull request
  verification commands in this file.

## Spec Kit

The Dev Container includes the Specify CLI (`spec-kit` feature). This repository
vendors `.cursor/skills/speckit-*` and `.specify/` for feature work. Do not edit
`.specify/` templates or Spec Kit skill sources unless the user explicitly asks.

Typical flow:

```text
/speckit-constitution → /speckit-specify → /speckit-plan → /speckit-tasks
  → (optional) do-analyse-after-tasks → do-implement → (optional) do-converge-after-implement
  → (optional) loop-code-review
```

| Cursor command | Role |
| --- | --- |
| [do-analyse-after-tasks.md](.cursor/commands/do-analyse-after-tasks.md) | Optional pre-implementation audit of spec/plan/tasks |
| [do-implement.md](.cursor/commands/do-implement.md) | Implement `tasks.md` with branch, build/test, and PR conventions |
| [do-converge-after-implement.md](.cursor/commands/do-converge-after-implement.md) | Optional post-implement gap pass |
| [loop-code-review.md](.cursor/commands/loop-code-review.md) | Looped merge-readiness review |

## Task routing

- **Code** (`src/`, `tests/`): constitution, applicable feature plan, and path-scoped rules in `.cursor/rules/`.
- **New product work:** Spec Kit under `specs/`; product code follows constitution and `implementation-guardrails`.
- **Documentation** (`**/*.md` except `adr/`): `documentation-writer` or `project-documentation`.
- **ADRs** (`adr/*.md`): ADR skill only; store as `adr-NNNN-[title-slug].md` at the repository root.
- **Feature specs** (`specs/**`): Spec Kit skills and constitution.
- **Template governance sync:** [sync-from-oss-template.md](.cursor/commands/sync-from-oss-template.md) when aligning with [csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full) `main`.

## Not allowed without explicit instruction

- Add or remove NuGet packages (except updating central versions in `Directory.Packages.props` when the user explicitly asks you to maintain dependencies).
- Modify CI/CD behaviour.
- Commit secrets or API keys.

## Pull request workflow

Follow [plan/PULL_REQUEST_POLICY.md](plan/PULL_REQUEST_POLICY.md) when present.
Use [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) when
that file exists.

Before opening a PR:

```bash
bash scripts/verify-no-em-dash.sh
dotnet format HugoMatters.slnx --verify-no-changes
dotnet build HugoMatters.slnx -c Release -warnaserror
dotnet test HugoMatters.slnx -c Release --no-build
```

Title shape: `[Type] Imperative summary (#NNN)` with labels from
[plan/LABEL_STRATEGY.md](plan/LABEL_STRATEGY.md).

All agent-authored pull requests require human review before merge. Do not
commit, push, or merge unless the user explicitly asks.