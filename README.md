# infrastructure

Shared CI/CD material for the `shoji-labs` repos: reusable workflow
templates, release-please configuration, and the self-hosted runner setup.

## Contents

| Path | Purpose |
| --- | --- |
| `.github/workflows/dotnet-ci.yml` | Reusable `workflow_call` build+test matrix: Windows, Linux and macOS, every step in pwsh (macOS on `main` only in a private repo). |
| `.github/workflows/dotnet-release.yml` | Reusable `workflow_call` release-please chain, self-contained for private repos (GITHUB_TOKEN only). |
| `release-please/` | Config/manifest templates + the `x-release-please-version` marker pattern. |
| `runners/` | Install script and LaunchAgent for the self-hosted macOS runner on OscarsMacStudio. |

## Consuming the reusable workflows

**This repo must stay public.** GitHub cannot resolve a cross-repo `uses:`
reference to a private reusable workflow - the calling workflow fails
validation before any job is scheduled (verified 2026-11-24 on every event
type). Consumer repos may be private; that direction is fine.

```yaml
# .github/workflows/ci.yml in a consumer repo
name: CI
on:
  push:
    branches: [main]
  pull_request_target:
permissions:
  contents: read
jobs:
  ci:
    uses: shoji-labs/infrastructure/.github/workflows/dotnet-ci.yml@main
```

PRs trigger with `pull_request_target` (workflow evaluated on the base branch,
full repo token). The shared workflow then checks out `refs/pull/N/merge` so
PR code is still what gets built. Safe while branches come only from trusted
authors - which, in this org, they do. Note the trigger must already exist on
`main` to fire: the PR that introduces it cannot have its own green check.

```yaml
# .github/workflows/release.yml in a consumer repo
name: Release
on:
  push:
    branches: [main]
permissions:
  contents: write
  pull-requests: write
jobs:
  release:
    uses: shoji-labs/infrastructure/.github/workflows/dotnet-release.yml@main
```

Pin to a tag instead of `@main` if you want template changes to be explicit
upgrades.

### NuGet packages

A repo whose projects pack (`IsPackable`) can have them checked and published:

```yaml
# ci.yml: a package that no longer packs fails the PR
    uses: shoji-labs/infrastructure/.github/workflows/dotnet-ci.yml@main
    with:
      pack: true

# release.yml: each release pushes its packages to the org's GitHub Packages feed
permissions:
  contents: write
  pull-requests: write
  packages: write
jobs:
  release:
    uses: shoji-labs/infrastructure/.github/workflows/dotnet-release.yml@main
    with:
      publish-packages: true
```

### NativeAOT

A repo whose libraries must work compiled ahead of time names a project that
uses them, and the command that uses what it publishes. CI publishes the
project with NativeAOT to the folder `native-aot` and runs the command, on
Windows and Linux, x64 and ARM64, and on macOS (on pushes to main only, in a
private repo). The command's exit code is the result:

```yaml
    uses: shoji-labs/infrastructure/.github/workflows/dotnet-ci.yml@main
    with:
      native-aot-project: tests/Example.NativeAot/Example.NativeAot.csproj
      # A native library: a script loads it and calls its export.
      native-aot-run: ./tools/Test-NativeLibrary.ps1 -Directory native-aot -Name Example.NativeAot
```

A repo that consumes the feed names it in its `nuget.config` with
`%GITHUB_PACKAGES_TOKEN%` as the password; the shared jobs set that variable
to the run's token, and the caller grants `packages: read`.

Every packable project needs `RepositoryUrl` set to the publishing repo:
GitHub Packages uses it to tie the package to the repo whose token pushes it.
Another repo's workflow reads the packages only after it is given access
under each package's settings ("Manage Actions access").

To make the packages public, add a job to the caller's own `release.yml` that
runs after the shared one and pushes to nuget.org with trusted publishing
(`NuGet/login`, `id-token: write`); nuget.org's policy names that file. The
shared workflow's `tag_name` output is the release to pack, empty when the run
released nothing. See shoji-labs/ShojiTty.

`republish-tag` publishes an existing tag's packages again and does nothing
else.

## macOS

A public repository runs macOS on every event, pull requests included:
GitHub-hosted runners cost a public repository nothing. A private one runs
it on pushes to `main` only: the org is on the free plan, macOS minutes bill
at 10x, and they consumed most of October's quota. A caller leaves macOS out
with `macos-on-main: false`.

The self-hosted ARM64 Mac carries the `macos-latest` label, so for a private
repository it takes those jobs when it is online and no hosted minutes are
spent; offline, the run falls back to the hosted runner. **Its runner group
must not allow public repositories** (the org's runner group setting "Allow
public repositories", off by default): a public repository's pull requests
can come from forks, and their code would run on the Mac. Public
repositories' macOS jobs go to GitHub's hosted runners.

## Shell

Every `run` step is pwsh (`defaults.run.shell`), on Windows, Linux and macOS
alike: one syntax for every runner, `$env:NAME` for variables.

## Release PRs

`dotnet-ci.yml` skips a `release-please--` branch. The release chain
(`dotnet-release.yml`) builds and tests the release PR's branch itself, then
squash-merges it and deletes the branch; the CI run started for the same PR
failed with no job started and ended as the branch was deleted, leaving a
red mark on every release PR (0.22.0, 0.23.0).

## Assets

`assets/` holds pictures that pages outside GitHub show, such as a package's page on nuget.org: this repository is public, so its files load without signing in. `assets/shojitty` has the screenshots the ShojiTty packages' readme uses.
