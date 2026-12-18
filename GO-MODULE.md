# Go module publish flow

Operator guide for shipping [`guides/`](guides/) as the embeddable Go module
`github.com/speakeasy-api/mcp-setup-docs/go`.

Consumer/dev API: [`go/README.md`](go/README.md).

| Workflow | When | What |
| --- | --- | --- |
| [`go-module-guide-validate.yml`](.github/workflows/go-module-guide-validate.yml) | PR touches `guides/**` or `schema/**` | Run the generator + size budget; **do not** require `go/` to be synced |
| [`go-module-ci.yml`](.github/workflows/go-module-ci.yml) | PR/push touches `go/**` (etc.) | Regenerate, fail on drift, vet/test |
| [`go-module-regen.yml`](.github/workflows/go-module-regen.yml) | Push to `main` on `guides/**` or `schema/**` | Regenerate embed; open/update `chore/go-module-regen` |
| [`go-module-regen-merge.yml`](.github/workflows/go-module-regen-merge.yml) | `Go module CI` passes on the regen PR | Merge it if it only changes generated files and its head is the one CI checked |
| [`go-module-release.yml`](.github/workflows/go-module-release.yml) | Publishable `go/` lands on `main` | Verify, then tag `go/vX.Y.Z` + GitHub Release; skip (not fail) if guides moved on |
| [`go-module-consumer-bump.yml`](.github/workflows/go-module-consumer-bump.yml) | A `go/v*` tag is pushed | Open/update a `go.mod` bump PR on `speakeasy-api/aicp`, which serves the dashboard. `speakeasy-api/gram` is aicp's public mirror and gets the bump from aicp |

## One-time setup

### Secrets

| Secret | Required? | What it is |
| --- | --- | --- |
| `GRAM_BOT_APP_ID` | **Yes** for regen, release and consumer bump | App id of the `gram-bot` GitHub App. Copy it from `speakeasy-api/gram`, which stores it as a repo variable and a repo secret. |
| `GRAM_BOT_PRIVATE_KEY` | **Yes** for regen, release and consumer bump | Private key of the same App. Each workflow mints a token valid for an hour and scoped to one repo: `mcp-setup-docs` for regen and release, each consumer for the bump. Generate a second key in the App settings if the value is lost; existing keys stay valid. |

The module workflows use `gram-bot` rather than `GITHUB_TOKEN` because GitHub
does not fire workflows for `GITHUB_TOKEN` pushes: a regen PR would get no
`Go module CI`, and a release tag would not start the consumer bump. The App
must be installed on `mcp-setup-docs` and `aicp`, with **Contents** and
**Pull requests** read and write.

### First tag (manual)

Release automation **no-ops** until this exists:

```bash
git checkout main && git pull
git tag -a go/v0.1.0 -m "mcp-setup-docs Go module v0.1.0"
git push origin go/v0.1.0
# optional: gh release create go/v0.1.0 --title go/v0.1.0 --generate-notes
```

Consumers install `@v0.1.0` (the `go/` prefix is the git tag namespace for the subdirectory module).

### Labels

Created automatically on regen failure if missing:

| Label | Meaning |
| --- | --- |
| `go-module:regen-failed` | Regen workflow failed on `main`; issue opened/commented with the run URL |

## Happy path

1. **Guide PR** — edit `guides/<slug>/` only. `Go module guide validate` must be green. Do **not** commit `go/` changes on the guide PR.
2. **Merge to `main`** — `go-module-regen` runs.
3. **Regen PR** — bot opens or updates [`chore/go-module-regen`](https://github.com/speakeasy-api/mcp-setup-docs/compare/main...chore/go-module-regen). Multiple guide merges while it is open are **aggregated** into that same PR. The PR body lists guide-level added/updated/removed drift (and other `go/` files) vs `main`.
4. **Automatic merge** — when `Go module CI` passes on the regen PR, `go-module-regen-merge` merges it. Branch is **machine-owned**; don’t push fixes there (they’ll be overwritten on the next regen).
   No human review is needed because the PR can only hold generator output. CI regenerates `go/` from the reviewed guides, schema and generator on the PR's merge result and fails on any difference. The merge workflow refuses, and leaves the PR for a human, when the PR is not from `app/gram-bot` on the in-repo branch, is a draft, changes anything outside `go/generated/**` and `go/index_gen.go`, or has moved since CI ran. It reads the PR through the API and never runs its code.
   CI regenerates into a clean output tree, so a file the generator wouldn't write shows up as drift. `go/published_server_refs.txt` is append-only generator state: CI rebuilds it from the base branch's copy, and the merge workflow only accepts it when it gains lines.
   `main` requires a pull request with one approval and has **no bypass actors**. Once its guards pass, the merge workflow approves the regen PR with `GITHUB_TOKEN` (as `github-actions[bot]`), pinned to the head CI checked, then merges as `gram-bot`. An App can't approve its own PRs, so every other `gram-bot` PR, including factory guide PRs, needs a human approval. The factory also drops its `gram-bot` git credential before Kit runs, and only re-adds a fresh one to publish.
5. **Release** — `go-module-release` checks that `go/` matches `guides/` on `main`. If a guide merged after the regen PR was cut, it skips with a notice instead of tagging: the regen PR already carries the newer guides, and its merge releases. Otherwise it re-verifies the module, bumps to the next `go/vX.Y.Z` (patch, unless the merge commit message carries `[minor]` or `[major]`), creates a GitHub Release (notes list guide-level added/updated/removed since the previous tag), and best-effort primes `proxy.golang.org`.
6. **Consumer bump** — the `go/vX.Y.Z` tag fires `go-module-consumer-bump`. For `speakeasy-api/aicp` it waits for the module proxy, runs `go get` + `go mod tidy`, and opens or refreshes `chore/bump-mcp-setup-docs-go` there. That branch is **machine-owned** too: the next release rebuilds it from the consumer default branch and force-pushes. A human on aicp reviews and merges it; aicp's required checks and merge queue apply. `speakeasy-api/gram` mirrors aicp, so it picks the bump up when aicp's mirror runs. The dashboard only shows guides from the version aicp pins, so a guide is not live for users until aicp's bump merges and deploys.

```text
guides PR ──validate──► main ──regen──► chore/go-module-regen PR
                                              │
                                              ▼ auto-merge (generated files only, CI green)
                                         main (go/ synced)
                                              │
                                              ▼ release
                                         go/vX.Y.Z + GitHub Release
                                              │
                                              ▼ consumer bump
                              aicp go.mod PR (human review and merge)
```

## Local develop

```bash
mise run generate-go   # sync guides → go/generated + regenerate index
mise run check-go      # regenerate, fail on drift, go test (+ generator tests)
```

## Semver

| Bump | How |
| --- | --- |
| Patch (default) | Automatic on each publishable `go/` merge after `go/v0.1.0` |
| Minor / major | Put `[minor]` or `[major]` in the **merge commit message**; the automatic run reads it |
| Minor / major (after the fact) | Actions → **Go module release** → `workflow_dispatch` → choose bump |

Prefer the merge-commit marker for an API change. A `workflow_dispatch` after
the automatic run leaves a throwaway patch tag behind, because the push-triggered
run already tagged before you dispatched.

A merge is publishable when it touches `go/` outside tests, `go/internal/`,
`go/README.md`, and `go/check.sh`. The release workflow states this as
`go/**` minus those paths, so a new source file releases without anyone
remembering to add it to a list.

Remote ids are append-only after the first tag (`go/published_server_refs.txt`). Removing a published `slug/remote-id` fails generation until restored or the manifest is intentionally rewritten after review.

## Failure modes

| Symptom | What to do |
| --- | --- |
| Guide validate fails | Fix `meta.yaml` / assets / aliases; generator error text is the source of truth |
| Regen fails / `go-module:regen-failed` issue | Fix guides or generator on `main`, then **workflow_dispatch** `Go module regen` (or merge another guides change) |
| Regen fails pushing `chore/go-module-regen` (403) | Confirm `gram-bot` is installed on `mcp-setup-docs` with Contents and Pull requests write |
| Regen PR has no CI | It was not authored by `gram-bot`; confirm `GRAM_BOT_APP_ID` + `GRAM_BOT_PRIVATE_KEY` are set |
| Release says no tags yet | Cut `go/v0.1.0` manually (see above) |
| Release skips with "go/ is behind guides/" | Expected when a guide merges during a regen. The regen PR is refreshed and merged automatically, which releases. If no regen PR is open, dispatch **Go module regen** |
| Regen PR is green but not merged | Read the **Go module regen merge** run: it names the guard that refused (author, branch, draft, a file outside the generated tree, an incomplete file list, or a moved head). Review and merge by hand, or fix the cause. If there's no merge run (the PR was green before this workflow existed, or it was a draft when CI passed), re-run **Go module CI** on the PR's current head to trigger one |
| Release fails with "no regen PR is open" | `go/` is behind `guides/` on `main` and nothing will release it. Run **Go module regen** by hand (workflow_dispatch) |
| Release fails asking for a minor or major bump | The commit asked for `[minor]` or `[major]` while `go/` was behind. Merge the regen PR, then run **Go module release** by hand with that bump |
| No consumer bump PR after a release | Confirm `GRAM_BOT_APP_ID` + `GRAM_BOT_PRIVATE_KEY` are set and the App is installed on the consumer, then Actions → **Go module consumer bump** → `workflow_dispatch` |
| Bump PR cannot use `review:bypass` | `gram-bot` authored it, and GitHub blocks self-approval. Ask a human for the review. |
| Consumer bump says the version never resolved | `proxy.golang.org` was still indexing — re-dispatch the workflow with the version |
| Consumer bump says `go.mod` does not require the module | The consumer dropped the dependency; add it back there or retire this workflow |

## Out of scope here

- Drafting guides — [`FACTORY.md`](FACTORY.md)
- Module API (`Lookup` / `Resolve` / `ByURL`) — [`go/README.md`](go/README.md)
