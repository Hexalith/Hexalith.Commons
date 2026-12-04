# AI Assistant Instructions

This is a location-independent baseline. Its normalized text is intentionally
shared by Codex, Claude, Cursor, and GitHub Copilot entry points in the
superproject and its root-declared submodules. It contains shared safeguards
only; repository documentation and configuration remain authoritative for
repository-specific rules.

## Required Hexalith LLM Baseline

Before working in a Hexalith repository, locate, read, and follow
`hexalith-llm-instructions.md`.

- If the current repository contains that file at its root, read that copy.
- Otherwise, use `git rev-parse --show-superproject-working-tree` to locate an
  enclosing superproject. When it returns no path, use the current repository
  root as the workspace. Then read
  `<workspace>/references/Hexalith.AI.Tools/hexalith-llm-instructions.md`.
- Before using that workspace copy, confirm its root `.gitmodules` declares
  `references/Hexalith.AI.Tools` as a root submodule.
- Do not initialize or update a nested submodule to locate this file. If no
  permitted location exists, stop and report the missing baseline as a blocker.

## Working in a Repository

- Work from the repository that owns the change.
- Before changing code, configuration, data, or documentation, inspect the
  relevant tracked repository guidance and configuration, including build files,
  `.editorconfig`, `.gitattributes`, tests, and architecture documentation.
- Preserve user changes. Do not revert, overwrite, clean, stage, commit, push,
  branch, or update dependencies unless the task explicitly requires it.
- Validate changes with the narrowest relevant checks and report any blocker
  with the exact command and result.

## Agent Skills

- A repository-local agent skill is a `SKILL.md` manifest and its supporting
  files.
- Never discover, load, or execute an agent skill located in a repository's
  `references/` directory. This restriction does not prevent reading ordinary
  source files or documentation in that directory when the task requires it.
- If a requested skill is available only from `references/`, explain that it is
  unavailable and use an allowed alternative.

## Git and Submodules

- Before Git work, inspect the current repository's branch, working tree,
  remotes, and recent history.
- Any assistant that proposes or generates a commit message—including Claude,
  Codex, Cursor, GitHub Copilot, and Visual Studio's Copilot commit-message
  generator—must follow the Conventional Commits policy enforced by
  `references/Hexalith.Builds/Github/guard/commitlint_bridge.mjs`.
- Generate a Conventional Commit header in the form
  `<type>[optional scope][!]: <description>`. Allowed types are `build`, `ci`,
  `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, and `test`
  (`chore` is disallowed). Use a concise lowercase imperative description, a
  space after the colon, and no trailing period. Put supporting detail in a
  body after a blank line instead of lengthening the header.
- Never exceed the configured `header-max-length` for the commit title/header
  or `body-max-line-length` for any body line. This repository sets both limits
  to 200 characters.
- Validate committed history against `origin/main` with
  `python3 references/Hexalith.Builds/check.py` before pushing. Never bypass
  commit validation.
- Before integrating a dependency or bot branch, verify every incoming commit
  against the same Conventional Commit rules. Integrate branches with invalid
  messages using a squash merge and one validated Conventional Commit. Keep
  published history and commitlint rules intact.
- In an umbrella workspace, initialize or update only dependencies declared by
  the top-level workspace `.gitmodules` file.
- Never initialize or update a submodule's nested submodules unless the user
  explicitly requests that nested work. Never use recursive or remote submodule
  updates by default.
- If nested submodules were initialized accidentally, deinitialize them before
  continuing.

## Shared Entry Points

- Keep `AGENTS.md`, `CLAUDE.md`, and `.github/copilot-instructions.md`
  synchronized as normalized text when intentionally updating this shared
  baseline or the managed BMAD context block.
- Keep longer repository documentation outside these entry points; only
  compact, verified repo context belongs inside the managed BMAD context block.

<!-- bmad:context -->
<!-- Verified 2026-12-04 against 8225b10. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## Hexalith.Commons

Modular .NET 11 utility libraries providing 12 shared NuGet packages for Hexalith applications. Built on .NET SDK `11.0.100` (`net11.0`, C# latest), xUnit v3 on Microsoft.Testing.Platform, and Shouldly. Shared Hexalith platform rules live in `references/Hexalith.AI.Tools/hexalith-llm-instructions.md`, and central build/analyzer config lives in `references/Hexalith.Builds/`.

## Policy

- Stay infrastructure-agnostic via Dapr; keep implementations simple and pragmatic.
- Never implement capabilities already owned by other Hexalith modules (`Hexalith.EventStore`, `Hexalith.Memories`, `Hexalith.FrontComposer`, etc.); reuse or extend the owning module instead.
- Consult official Dapr documentation (`https://docs.dapr.io/`) and Microsoft Learn (`https://learn.microsoft.com/`) rather than guessing Dapr or .NET APIs.

## Where things are

- Solutions: `Hexalith.Commons.slnx` (canonical dev) and `Hexalith.Commons.Standalone.slnx` (governance inventory of all 20 owned `.csproj` files, zero `references/` paths, enforced by `test/Hexalith.Commons.Tests/SolutionInventoryTest.cs`).
- Libraries and tests: 12 NuGet libraries in `src/libraries/` and 8 test projects in `test/`.
- Release packaging and consumer validation: `scripts/pack-release-packages.py`, `scripts/validate-nuget-packages.py`, `scripts/validate-consumer-package-references.py` (invoked in CI by `.github/actions/after-unit-tests/action.yml`).
- Style and analyzer rules for inherited projects: `references/Hexalith.Builds/Hexalith.globalconfig` (root `.editorconfig` only stops upward inheritance).

## Running and verifying

- Required toolchains: .NET SDK `11.0.100` (`rollForward: latestPatch` in `global.json`), target `net11.0`, Python >= 3.12 for `check.py` and `scripts/*.py`.
- Restore and build via `Hexalith.Commons.slnx`, then run tests per project under Microsoft.Testing.Platform: `dotnet test --project test/<Project>/<Project>.csproj --no-build --no-restore --stop-on-fail off`; do not run solution-level `dotnet test` or pass `-warnaserror`/`-noAutoResponse`/`--filter` to `dotnet test` (use `-p:TreatWarningsAsErrors=true`, or invoke the built test executable with `-class`/`-method`).
- Pass `-p:UseHexalithProjectReferences=true` to compile `Hexalith.Commons.Metadatas` against local `references/Hexalith.PolymorphicSerializations` source; `UseNuGetDeps` defaults to `true` even in Debug.
- Pass `-p:IDEBuild=false` when running `dotnet pack` from VS Code, Cursor, or Visual Studio terminals; `references/Hexalith.Builds/Props/Environment.Build.props` sets `IsPackable=false` for the 4 inherited libraries when `IDEBuild=true`.
- Run `python3 references/Hexalith.Builds/check.py` on a clean committed tree with `origin/main` fetched and `references/Hexalith.Builds` clean at `v6.13.1`. Because `check.py` runs Stages 1–3 only and skips `.github/actions/after-unit-tests/action.yml`, validate packaging or README changes after a Release build with `python3 scripts/pack-release-packages.py <out> 0.0.0`, `python3 scripts/validate-nuget-packages.py <out>`, and `python3 scripts/validate-consumer-package-references.py <out>`.

## Conventions that differ from defaults

- Preserve the project-local `Directory.Build.props` in the 8 self-contained libraries (`Aspire`, `Diagnostics`, `Http`, `Publication`, `Serialization`, `ServiceDefaults`, `TenantAccess`, `UniqueIds`) instead of making them inherit root `Hexalith.Build.props`; umbrella repos compile them from source without nested `Hexalith.Builds`.
- Keep Dapr/Aspire AppHost dependencies isolated to `Hexalith.Commons.Aspire` and OpenTelemetry/resilience/service-discovery to `Hexalith.Commons.ServiceDefaults`; keep `Diagnostics`, `Publication`, `Serialization`, `StringEncoders`, and `TenantAccess` free of external NuGet packages.
- Update `Hexalith.Commons.Standalone.slnx` and the hardcoded 12-package lists in all three `scripts/*.py` whenever adding or renaming a library project.

## Known pitfalls

- Keep a single executable `csharp` block and an exact-matching `text` output block under `### String Utilities` in `README.md` and `#### Named Placeholder Formatting` in `src/libraries/Hexalith.Commons/README.md`; `scripts/validate-consumer-package-references.py` compiles and runs both in CI and fails on stdout mismatch.
- Never run root `builds-submodule-init.ps1` or rely on root `hexalith-build.yml` (both are obsolete; use `.github/workflows/ci.yml` and `python3 references/Hexalith.Builds/check.py` instead) — `builds-submodule-init.ps1` overwrites `Hexalith.CiCd`-owned `.github/copilot-instructions.md` and recreates broken symlinks.

<!-- /bmad:context -->
<!-- hexalith-cicd:begin -->
CI/CD is owned by Hexalith.CiCd.

Hexalith.CiCd owns `.github/workflows/**`, `.github/hexalith-ci.json`,
`.github/dependabot.yml`, the `references/Hexalith.Builds` gitlink and its
`.gitmodules` section, the delivered CI/CD instruction blocks in `AGENTS.md`,
`CLAUDE.md` and `.github/copilot-instructions.md`, and the required
`permissions.deny` entries in `.claude/settings.json`. Do not edit those owned
files or portions from a module. Propose policy changes in Hexalith.CiCd.
Preserve instructions, settings and submodule sections outside those portions.

At the repository root, the guard forbids release configuration
(`.releaserc*`, `release.config.*`) and commitlint configuration
(`commitlint.config.*`, `.commitlintrc*`). In the root `package.json` it forbids the
top-level `release` and `commitlint` keys and dependency entries for
`semantic-release`, `@semantic-release/*` and `@commitlint/*` under
`dependencies`, `devDependencies`, `optionalDependencies` and
`peerDependencies`. It also forbids commitlint lines in `.husky/commit-msg`
and files matching `**/Directory.Build.rsp` or `**/bmad-testarch-ci/**`
throughout the repository.

When CI fails, fix the product code, tests or dependencies. If the pipeline is
defective, report the failure and run link to Hexalith.CiCd without working
around it. Before every push, run `python3 references/Hexalith.Builds/check.py`
from the module root and require success. Do not disable or suppress dependency
audits, skip or filter out test projects, weaken checks, or add CI skip markers
(including `[skip ci]` variants) or `skip-checks` commit trailers. Do not write
tests that assert workflow YAML text.

Keep product gates: compilation, tests, security and dependency scans, commit
format and package publishing. Module-specific product checks belong in custom
actions enabled through Hexalith.CiCd. Checks of CI itself, agent tooling, story
evidence or workflow YAML do not belong in module CI. Releases follow the
centrally scheduled nightly process.

Start each product branch from current `main`: fetch `origin main` immediately
before creating the branch from `origin/main`. Do not reuse an older base that
predates delivered CI/CD changes. Use the restricted module credential. Report
permission refusals without switching credentials or broadening access.
GitHub permits PR Update branch with the restricted module credential even
when it imports changed workflows. Do not use it to import owned CI/CD changes.
Fetch current `main`, create a new product branch, and reapply only product
changes instead.

Launch Claude Code from the module root. The project-local `Edit` deny rules
protect the whole-owned workflow/config files and Builds subtree while keeping
reads available. File rules cannot target JSON keys or instruction marker
ranges: these instructions and the shared guard protect the owned portions of
settings, instruction files and `.gitmodules`. Never install these denies in
machine-wide settings or work around them through another tool.
<!-- hexalith-cicd:end -->
