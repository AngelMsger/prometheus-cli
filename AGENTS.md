# Agent Guide

<!-- fx:begin workspace-context -->
## Workspace context

This repository is a CLI member of the agent-clis family.
Canonical workspace hub: [agent-clis-workspace](https://github.com/AngelMsger/agent-clis-workspace).

If no parent workspace `AGENTS.md` (marked `fx:derived`) is active in this session, discover workspace rules in order:

1. **Sibling hub checkout** (cloud or multi-repo workspace): if `agent-clis-workspace` is mounted alongside this repository (for example `../agent-clis-workspace`), read `AGENTS.md`, `docs/agent-facing-cli-best-practices.md`, `docs/building-an-agent-facing-cli.md` directly from it. If mounted under another name, identify the hub by its Git remote.
2. **Bundled dependency contract** (offline standalone fallback): resolve `agent-cli-kit` (`go list -m -f '{{.Dir}}' github.com/angelmsger/agent-cli-kit`) and read `docs/cli-contract.md` if present. If the pinned version or local cache lacks that file, continue to the next step.
3. **Remote hub or standalone guardrail**: if the local rules are unavailable and network or code-host access is available, consult [agent-clis-workspace](https://github.com/AngelMsger/agent-clis-workspace) (`AGENTS.md`, `docs/agent-facing-cli-best-practices.md`, `docs/building-an-agent-facing-cli.md`) before changing cross-repository contracts; when working offline without sibling repositories, report any unverified cross-repository alignment scope in the handoff.

Standalone invariants:
- Keep maintained documentation, code comments, and commits in English.
- Fix shared kit packages in agent-cli-kit rather than local copies or go.mod replace directives.
- Preserve family stdout/stderr separation, list and error envelopes, exit codes, --dry-run, read-only posture, and Skill sync contracts.
<!-- fx:end workspace-context -->

This file orients coding agents (Claude Code and others) working in this
repository. It is intentionally short.

## Start here

1. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) — project layout, the build/test/
   lint/docs commands, the coding conventions, and the commit/PR expectations
   every change must follow.
2. Then read, only as the task needs them, the docs under [`docs/`](docs/):
   [`technical-design.md`](docs/technical-design.md) (architecture, the
   `internal/` and `pkg/` packages, and the documented divergences — read before
   changing core behavior), [`installation.md`](docs/installation.md)
   (install / setup / distribution UX), [`read-only-mode.md`](docs/read-only-mode.md)
   (the write-safety posture), and [`releasing.md`](docs/releasing.md)
   (versioning, tagging, the release/CI workflows — read before cutting a
   release or touching `.github/workflows/`).

## What this is

`prometheus-cli` is an agent-facing CLI for the Prometheus HTTP API: run PromQL,
discover the metrics/labels/series behind a query, and read scrape targets,
rules, alerts and server status. It is a Go + Cobra CLI that mirrors the
architecture of the sibling `openobserve-cli` / `jenkins-cli` / `confluence-cli`
/ `bitbucket-cli`.

## Layout

- `cmd/prometheus-cli` — entry point; `cmd/gen-docs` — CLI reference generator.
- `internal/app` — one file per noun (query, series, metadata, target, rule,
  alert, status, admin, auth, config, doctor, skill); `root.go` assembles the
  tree; `context.go` holds the shared `appState`.
- `pkg/apiclient` — the Prometheus HTTP surface and normalized models.
- `pkg/errors` — re-exports the shared `CLIError` model and exit-code map (0–11)
  and installs prometheus-cli's hints (`hints.go`).
- `pkg/transport` — re-exports the shared retrying HTTP client with
  prometheus-cli's User-Agent.
- `pkg/timeutil` — human time expressions → Prometheus instants, and the step
  derivation that keeps a range query inside the server's point ceiling.
- `internal/config` — registers prometheus-cli's settings, file location,
  wording and tenant check with the shared config engine, and keeps the YAML
  shape of `config.yaml`.
- `internal/auth` — declares prometheus-cli's auth schemes and recovery wording,
  adds the tenant header, and maps config onto the shared resolver.
- Output rendering, argv correction, the update check, the credential store,
  credential resolution and the configuration engine come from [agent-cli-kit](https://github.com/AngelMsger/agent-cli-kit), shared
  by every CLI in the family. Fix bugs in those there, not here.
- `skills/prometheus` — the companion Skill, embedded into the binary.

## Ground rules

- Run `make test` and `make build` before claiming a change is complete; run
  `make e2e` for anything touching a command, an output shape or a write gate.
- Credential fallback tests (in agent-cli-kit's `credstore`) assert `0600` only
  on non-Windows platforms. Windows tests must verify DPAPI-encrypted on-disk
  data and a store round trip; Windows `FileMode` does not represent POSIX
  access permissions.
- stdout is data only; errors / notices / `--verbose` go to stderr.
- Keep query and monitoring guidance in the companion Skill: discover before
  querying, bound every window, report the step alongside the numbers, and never
  present an empty result as a healthy one. Execute shell recovery examples with
  failing stubs when editing them.
- Never commit credentials, `.env`, or build artifacts.

## Domain rules that are easy to get wrong

These are the places where an "obvious" change would be wrong. They are
enforced by tests; read the reason before altering them.

- **An empty result is a valid answer, and a dangerous one.** Prometheus answers
  an unmatched query with
  `{"status":"success","data":{"resultType":"vector","result":[]}}`. Never
  turn that into an error. But never let a misconfiguration produce one either:
  a 200 without the envelope is `NOT_PROMETHEUS_API`, a success whose data
  names no `resultType` or has no `result` is `DECODE`, and a missing `--tenant`
  on a multi-tenant backend silently empties every result — which is why the
  tenant is a distributed service preset, not a per-person setting.
- **`none` is a real auth scheme, and the default.** Prometheus has no accounts.
  Nothing may require a credential, a keychain read, or a login for it.
- **Response integrity must survive normalization and rendering.** Preserve
  discovery warnings/infos through `OnAdvisory`, and NDJSON continuation cursors
  through stderr notices, including empty filtered pages. `has_more` describes
  cursor pagination, not whether discovery was truncated. Keep mixed float and
  histogram samples in timestamp order and preserve explicit empty strings.
- **Invalid bounds must not become unbounded requests.** Reject negative limits
  and nonpositive explicit query timeouts before network I/O. A bodyless 204 is
  valid only for delete-series and clean-tombstones; read and snapshot endpoints
  require a Prometheus response envelope. Test these contracts with synthetic
  local fixtures, never with internal service addresses in committed tests.
- **The window flags are exclusive on purpose.** `--since` cannot be combined
  with `--from`/`--to`, and `--to` requires `--from`. The shared parser
  (`Range.Resolve` in `pkg/timeutil`) enforces both for every command that
  registers `timeFlags`; do not re-implement the check per command or let one
  flag silently win — on `admin delete-series` a guessed window deletes the
  wrong samples. `--to` is Prometheus' inclusive `end`, not the family's
  exclusive bound; the reason is in `docs/technical-design.md`.
- **PromQL failures are usage errors.** `bad_data` and `execution` classify as
  `usage` (exit 2), not `server`; retrying them unchanged cannot help.
- **`--step` is optional on purpose.** The sibling `openobserve-cli` requires it;
  here the CLI derives and clamps it because Prometheus rejects any range query
  over 11,000 points per series. The divergence, its reason and its tests are in
  `pkg/timeutil/step.go` and `docs/technical-design.md` — do not "align" it away.
- **A `--dry-run` plan must share its request builder with the real call.** A
  preview that is constructed separately can drift from what gets sent.
- **`--yes` never prompts.** An agent or CI run has no terminal; a missing
  confirmation is a structured usage error, not a hang.

## Discoverability — no dead-end inputs

**Every identifier a command accepts as input must be discoverable through
another command in this CLI.** A metric name → `metadata list` or
`labels values __name__`. A label value → `labels values <label>`. A selector →
`series list`. A rule group or file → `rule list`. A scrape pool → `target list`.
A context → `config get-contexts`. When you add a command or flag that takes a new
kind of input, also provide (or point its error `next_steps` at) the command
that lists values of that kind.

## When extending

New write commands must: add `--dry-run` (emitting a plan built from the same
request builder as the call), require `--yes` when destructive, declare the new
client method on `Writer` (never `Reader`) and override it in `readonly.go` to
return `READONLY_BLOCKED` (the build fails until you do), and keep the
`{items,next,has_more}` + structured-error contract. A new read goes on
`Reader`; `TestReadOnlyDelegatesEveryRead` fails until its delegation case is
added.

**Keep the companion Skill in sync — it is the agent-facing source of truth.**
Any new command, subcommand, flag, or alias must be reflected in the embedded
Skill ([`skills/prometheus/`](skills/prometheus/): the `SKILL.md` `## Commands`
list and the relevant `references/` file) **in the same commit**. Agents read the
Skill instead of `--help`, so a capability it omits effectively does not exist
for them; a flag whose help text points at another command must have that command
listed in the Skill, and no Skill claim may contradict the code.

## Team setup contract

Keep service presets separate from personal credentials. `config set-context`
must resolve the named destination (including a new one), ignore personal
variables before scheme inference, remain offline and credential-store-free,
and share one merge for dry-run and execution. Preserve other contexts, personal
usernames and shared defaults. The tenant id is a service field, not an
identity. Login must persist its identity as well as its secret and reject a
different complete service URL before credential writes; a `none` context has
nothing to store and must say so rather than writing an empty secret. Use the
common acquisition guide in all prompt styles and missing-credential recovery;
never request a guide URL with credentials. Cover a fresh config reload,
conflict/idempotent setup, and partial persistence failures when changing this
flow. The canonical behavior is in the installation guide's team setup section.

## Credential retention

A stored secret is keyed by the server's host, path and scheme
(`auth.AccountKey`), so every context on one deployment shares it — a team
preset beside a personal context, or two spellings of the same URL. `config
init` saves and never cleans up; `config delete-context` and `auth logout` are
the paths that remove one. `delete-context` forgets a secret only when no
remaining context resolves the same account key (`forgetUnusedCredential`,
ported from the Atlassian CLIs; it compares account keys, path included, never
URL strings), only after the config write, and never for a `none` context,
which stored nothing. `config_credentials_test.go` drives the real wizard and
`delete-context` to pin that an edit or a delete keeps every secret another
context still resolves.

## Credential reuse

Keep `auth reuse` separate from public service setup. The decision belongs to
agent-cli-kit's `reuse` package; this repository only describes its contexts,
resolves, verifies and writes. Match complete URLs (path included) and the tenant
before credential access, never replace a working login automatically, and
retain operational failures. A username is an identity only under `basic`. A
`none` context is neither a source nor a destination. Verify a reused credential
with the destination's tenant. Never copy secrets, infer identity from environment
variables or activate a context. Cover dry-run, ambiguity, scope mismatch,
concurrent edits and fresh-load credential resolution. Native self-configuration
follows the existing read-only exception.
