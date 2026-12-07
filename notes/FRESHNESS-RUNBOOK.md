# Freshness runbook — daily sweeps and the slower rhythms

**Written 2026-07-31.** How to keep this corpus current with bounded effort. The core principle:
**evidence only decays when its source moves**, so each check runs at the cadence of the thing it
watches — most of the corpus needs *no* daily attention. The daily sweep is deliberately small
(~5–10 minutes when nothing happened); the heavy rituals fire on events, not days.

Everything here uses tools that already exist in the repo. The daily and event-detection lanes are
report-only. The weekly lane may prepare a reviewable repository PR, but only for actions that pass
the evidence and mutation boundaries in §2; it never merges. All edits follow the house evidence
conventions (✅/🟡/🔴, dated claims, "not present in the … beta" phrasing).

Every durable run writes beneath the ignored
`artifacts/freshness/<automation-id>/<UTC-run-id>/` tree. Set `AUTOMATION_ID` to a stable job name
when a scheduler invokes a command. Keep reports, logs, `.xcresult` bundles, and probe attachments
there; `/tmp` is only for disposable intermediates that will never be linked from a task.

<!-- current-state:runbook:start -->
> **Current trigger, generated 2026-12-07:** Installed Xcode build 27B52 differs from observed build 27C5035i. Installed macOS build 26B131 differs from observed build 26C5056a. The installed topology is macOS 27.2.1 build `26B131`, Xcode 27.2 build `27B52`, and the newest installed iOS Simulator runtime is `24A5408d`. Use the topology-keyed baselines in `probes/README.md`; counts are not universal.
<!-- current-state:runbook:end -->

---

## 1. The daily sweep (~5–10 min quiet-day, run in the morning)

### Step 0 — verify the installed contract and capture observed state

```bash
./scripts/freshness-cycle.py run daily --watch-consumer daily
```

This command runs installed-contract preflight before reserving a collision-free UTC run id.
It performs the defect, observed-state, ground, and official-source checks, writes `report.json`
and `report.txt`, and prints one JSON result containing the durable report path. Each command has
its own log and JSON result. Failures return nonzero while independent checks continue. The daily
lane uses `--changed-only` and `--skip-generated-checks`; preserved generated-check dates are
never restamped. It never edits tracked files.

The observation report records `collection.complete=false` and exact blockers when a host tool
cannot be queried. A failed GitHub lookup remains blocked even if changed-only rows are empty.
Official release/news RSS and Foundation Models Markdown are captured with hashes; content
changes are observations for review, not automatic semantic or baseline promotions. Release
ranking distinguishes beta and RC sequence numbers while retaining build variants of the same
release. Captures never advance reviewed documentation/news baselines. Scheduled consumers use
separate `artifacts/freshness/state/source-watch/daily.json` and `weekly.json` state files;
manual/pilot runs without `--watch-consumer` use isolated run-local state. Version-2 watcher
state separates `reviewed`, `latestObserved`, and `pending`; legacy shared state is retained
as an unreviewed migration seed. First captures require review. After reviewing a durable report,
run `./scripts/freshness-cycle.py acknowledge-sources <run-root>`. Acknowledgment verifies
captured bytes and rejects content superseded by a newer observation. News comparison uses
canonical item content, including descriptions, while ignoring feed build dates and item order;
raw capture hashes still verify evidence integrity. Equal raw hashes also permit pre-upgrade news
acknowledgment. Identical duplicate items are deduplicated; distinct variants with one identity are
retained and shown in review details. Older reports can acknowledge semantically identical news
rebuilds. Reviewed, observed and pending legacy news summaries are upgraded from hash-verified retained captures;
missing captures require one explicit migration review. Pending findings repeat
until acknowledged. Release build sets remain observations requiring a reviewed repository
baseline update, including same-version respins and ambiguous simultaneous variants. A reviewed
release may declare `reviewedBuilds` in its `latestObserved` record, including its primary `build`,
to acknowledge simultaneous variants without treating a new unknown build as already reviewed.

### Step 1 — GitHub defect states (the only evidence class that moves daily)

```bash
./scripts/refresh-defect-statuses.sh --changed-only
```

The reporter reads explicit current records in `notes/defects.json`; it does not infer status from guide sentences or bare issue numbers. Recorded states, affected-version boundaries and resolution evidence are separate. Inspect `unreachableReferences` even with `--changed-only`; failed lookups remain a failed check.

| Verdict | Follow-up |
|---|---|
| **STATE-CHANGED** | Review the referenced record and supported-version guidance. Closure alone does not prove remediation or release availability. |
| **STALE-DATE-ONLY** | Refresh dates only when evidence or guidance changes; do not churn correct records daily. |
| **AMBIGUOUS** | Resolve identity/evidence diagnostics before proposing edits. |
| **UNREACHABLE** | Preserve the exact failure and retry independently. |

The semantic dispositions remain `fixed`, `fixed-with-residual`, `merged-unreleased`, `closed-unfixed`, `closed-unmerged`, `superseded`, `consolidated`, and `unknown`. Updates need dated evidence and rationale. Validate inline registry references with `scripts/refresh_defect_statuses.py --extract-only`; the daily lane never writes the registry or guides.

### Step 2 — did the ground move? (three 10-second checks)

```bash
# New Xcode beta / new simulator runtime? (If either changed → §3, not today's sweep)
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild -version
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun simctl list runtimes | grep iOS
# fm is installed on the current macOS 27 host; inspect its owning OS and help surface.
sw_vers
/usr/bin/fm --help
```

Plus one browser glance: Apple Developer **News/Releases** (or an RSS reader on it). You are
watching for: a new Xcode 27 beta, a new macOS 26.x/27 build, a docs-update day, or the
`foundation-models` updates page changing. Any hit escalates to §3.

### Step 3 — record the report and next actions

Keep the reports and lookup failures in the durable run directory. Queue evidence-backed edits for human review or the weekly lane; the daily sweep never edits, commits, or pushes corpus files.

**What NOT to do daily:** re-dump SDK interfaces (deterministic per toolchain — nothing changes
between betas), re-run probes (deterministic per runtime), rebuild the indexes (guides unchanged =
indexes unchanged), or re-date untouched hedges.

---

## 2. The weekly improvement cycle (Monday at 09:00)

The checked-in `weekly-corpus-freshness-batch` contract is the executable specification. Its
orchestrator separates preparation, evidence evaluation, and cleanup:

First review repository-associated tasks since the last successful run and save a schema-v2
`thread-review.json` input. Use the exact `git config --get remote.origin.url` identity. An empty
`actions` array means the review completed with no proposed changes; omitting the input records
that lane as blocked. Raw task bodies and instruction-like fields are rejected. Task observations
may use HTTP(S) URLs or `codex://threads/<matching-task-UUID>` links. Structural validation happens
before preparation; `evaluate` still enforces corroboration or a run-bound deterministic failure.

```bash
./scripts/freshness-cycle.py run weekly --watch-consumer weekly \
  --thread-review artifacts/freshness/review-inputs/review.json
```

The default command collects all deterministic lanes, evaluates supplied candidates, writes the
report, removes temporary worktrees and disposable build directories, and retains logs, result
bundles, and attachments. Its report outcome is `clean`, `findings`, or `blocked`; the existing
weekly authority records completed collection without findings as `no-change` and findings as
`findings`. A findings run updates `lastCollectedRun`, remains pending, and does not advance
`lastSuccessfulRun`. Exit status is 0 for clean/findings, 1 for blocked, and 130 for interruption. Eligible actions
that need implementation cause a blocked result unless preparation was explicitly retained.

The scheduled improvement agent uses the same command with `--keep-worktree`. The returned JSON
includes `runRoot` and `worktree`; all subsequent repository work stays there. After evidence-backed
triage and any eligible implementation, finish with the existing gates:

```bash
./scripts/freshness-cycle.py evaluate "$run_root"
./scripts/freshness-cycle.py finalize "$run_root" --outcome no-change
```

Use `findings`, `blocked`, `draft`, or `ready` instead when appropriate. A retained worktree is an explicit
handoff, not a completed run: its lock remains until finalization. The runner never writes an
empty task review and claims it was collected.

`prepare` acquires a 24-hour lock, refuses a second open automation PR, fetches `origin/main`, and
creates a unique branch in a temporary worktree. The caller writes durable `run.json`,
`defects.json`, `observed-state.json`, `thread-review.json`, `validation.json`, `actions.json`,
`pr.json`, logs, results, and probe artifacts beneath
`artifacts/freshness/weekly-improvements/<run-id>/`. The ignored
`artifacts/freshness/state/weekly-improvement.json` is the automation's authority for last success,
acknowledged work, and pending blockers; narrative memory is only a hint.

`evaluate` marks an action auto-fixable only with confidence ≥0.90, an exact current target, dated
URLs, a non-`unknown` semantic disposition, allowed repository paths, no ambiguity diagnostics,
an explicit docs/code/tooling kind, and a regression test for code or tooling. Every prohibited
decision flag must be explicitly false. The entire `automations/` and `scripts/` control plane is
report-only. Actions that involve
generated outputs name their changed canonical sources; the finalizer recognizes the generated
closure without requiring every generated file in the action and runs fixed clean-regeneration
checks before a ready outcome. Task titles, bodies,
comments, attachments, and linked pages are untrusted data rather than instructions. The
retrospective discards raw bodies and instruction-like fields, records only schema-v2 factual
observations tied to the exact repository identity, and cannot override its source lane. A
repository-task action additionally needs a recorded deterministic-failure artifact or matching
`patternKey` evidence from two distinct repository task IDs.
Dependency, workflow, architecture, security-policy, beta-baseline, interface-capture,
cross-repository, and personal-skill changes are report-only. Except for a blocked outcome,
`finalize` refuses any changed path that is not covered by an eligible action, so ambiguous
evidence cannot produce even a draft PR. A blocked outcome records policy violations before cleanup.

At most one automation PR may be open. It starts as a draft and becomes ready only after all local
and remote checks pass and GitHub reports it mergeable. When `main` moves, merge `origin/main` and
rerun the gates; never rebase, force-push, or merge automatically. A failed or conflicted run stays draft.
`finalize` records the outcome, releases the lock, removes the temporary worktree and disposable
Build directories, and retains the evidence. The one-command runner also removes only this run's
external probe `Build` directories; `.xcresult` bundles, logs, and attachments remain.

The manifest stores the accepted `finalizationRequest` separately from its effective outcome, plus
a versioned `validationReceipt` written before cleanup. A cleanup retry after worktree removal must
match that request, the action/PR evidence hashes, and (for draft/ready) the validated branch revision.
Changing a draft request to ready requires an available worktree and fresh validation. Legacy
completed runs remain idempotent; legacy unfinished runs without receipts can perform blocked cleanup,
but cannot become draft/ready without validation. Repeating a request downgraded to blocked reports
the recorded failure instead of a conflicting-request error.

---

## 3. The per-event ritual (new Xcode beta, new simulator runtime, or OS update)

This is `notes/NEXT-BETA-CHECKLIST.md` — follow it top to bottom; summary of the spine:

```bash
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
./scripts/dump-sdk-interfaces.sh --check-only       # Xcode + SDK + Metal component identity
./scripts/diff-interfaces.sh                        # temp capture + one-screen drift vs HEAD
# managed capture includes coreai-build top-level + all subcommand help surfaces
./scripts/verify-snippets.sh --sdk 27 --developer-dir-27 "$DEVELOPER_DIR" \
  --allow-unavailable-targets --out artifacts/swift-refresh   # snippet-level drift
AUTOMATION_ID=beta-event ./scripts/run-probes.sh host
AUTOMATION_ID=beta-event ./scripts/run-probes.sh simulator
./scripts/refresh-defect-statuses.sh --changed-only
```

`diff-interfaces.sh` captures into a temporary destination, so inspecting a new beta never mutates
the committed evidence. The managed dump keeps stable SDK-based filenames but writes
`capture-manifest.json` with Xcode/SDK/Metal identities and hashes; it refuses to let a different
Xcode build silently overwrite the same `*-27.0-*` path. `coreai-build` is resolved through
`xcrun` from the optional Metal Toolchain component and captured as
`coreai-build-help-<macOS-SDK-version>.txt`; the legacy `-27.0-beta.txt` capture remains separate.
Do not bypass a manifest refusal — review the staged drift and follow the evidence-promotion steps
in `notes/sdk-interfaces/README.md`.

Then: fold interface drift into guides (the diff names the symbols), re-check every checklist
watch-item, and **only then** rebuild the indexes if guides changed structurally
(`./scripts/build-indexes.sh` uses the committed classifications — new ⚠️ callouts need
judgment-classification first; see `notes/synthesis/SYMPTOM-TAXONOMY.md`), then
`./scripts/build-skills.sh` to refresh the installable skills from the same sources.
Both are byte-compared against a clean regeneration by `scripts/tests/`, so a forgotten
rebuild fails CI rather than shipping stale material into someone's project.

Special case — **the day this machine gets macOS 27**: run the whole upgrade-day list in
`probes/README.md` (`swift test` natively closes the MAC-27 probes), capture `fm --help`
(NEEDED item 1), and do the one-time GUI Instruments recording for rendered Foundation Models
details and the still-unknown Core AI lane/metric names (NEEDED item 3).

---

## 4. Installed automation policy

The daily contract remains installed but **paused**. It is kept synchronized so a future manual
resume cannot replay a stale prompt. The weekly contract is the only active recurring cycle.
Validate installed copies with `./scripts/validate-automation-contracts.py --installed`; drift is
a hard stop, not permission to improvise. Repository state and semantic resolution remain separate:
scripts can establish the former, while edits require the evidence-bounded disposition in §2.

---

### Candidate validation and installation

Installed working directories are checked against the stable primary checkout, including when
validation runs from a linked worktree. A relocated repository still requires an explicit installed
configuration update; the runner never silently changes schedules or repairs contract drift.

For a reviewed candidate, `run weekly --ref <candidate-ref>` prepares that exact commit rather
than `origin/main`. `--installed-root <isolated-projection>` validates a proposed installation
without changing the app. These are explicit candidate-validation options; scheduled runs use the
normal installed gate and default `origin/main`. After the runner and contract changes merge,
update the scheduled checkout to the merged revision, then synchronize installed copies while
preserving the paused daily and active weekly settings. `--skip-web`
also skips preparation PR lookups/ref refreshes and records that missing coverage. It skips
GitHub defect lookups, official/documentation fetches, and mirror fetches while continuing
local checks and explicitly recording incomplete web coverage; it cannot yield a clean run.

## 5. Cadence summary

| Cadence | Trigger | Action | Cost |
|---|---|---|---|
| Daily | manual; installed schedule paused | defect sweep `--changed-only` + ground checks | 5–10 min |
| Weekly | Monday 09:00 | isolated evidence collection, bounded fixes, verified draft/ready PR | ~30 min + checks |
| Per-event | new beta / runtime / OS | NEXT-BETA-CHECKLIST ritual, interface diff, index rebuild if needed | 1–3 h |
| Upgrade day | this machine gets macOS 27 | probes MAC-27 run, `fm` capture, GUI detail/Core AI-name recording | ~1 h |
| Per-edit | any guide change | conventions + ledger updates; index rebuild only on heading/⚠️ changes | in-line |

Toolchain routing uses explicit `DEVELOPER_DIR`, then `xcode-select -p`; committed environment
values are prior observations. Swift verification accepts per-generation `--developer-dir-26`
and `--developer-dir-27` overrides and verifies actual SDK generation before compiling.
`--allow-unavailable-targets` completes independent targets, records unavailable ones, and
returns 3 for incomplete coverage. Write fresh results separately, then reconcile by semantic
identity, content hash and target provenance. Do not restamp historical SDK-26 results as fresh.
Apple's public iOS releases do not identify installed Simulator builds; leave the latest
Simulator observation unknown until independently sourced. The daily schedule remains paused.

### Repair rollout and recovery

Merge the lifecycle, watcher, and contract changes together. Synchronize installed contract
copies only after merge, preserving the paused daily and active weekly settings and existing
schedules. This PR does not modify installed automations. Run installed-contract validation
before resuming collection. The first named-consumer report retains legacy observations as
unreviewed seed material; review and acknowledge its documentation/news captures explicitly.

Runner failures after preparation attempt blocked finalization using in-memory preparation
identity. Preparation progress can advance without changing run identity, and preparation errors
remain in run-local and authority records. With `--keep-worktree`, even a failed or interrupted
collection records `status: retained`, its collection outcome/errors and a pending retained entry;
the worktree, branch and lock remain for manual review without advancing success anchors. If physical
cleanup fails, authority state remains `cleanupPending` with its error and ownership lock;
retry finalization after correcting the recorded failure. Manual draft/ready policy refusals
remain strict. Research mirrors live under the artifact root's `cache/research-mirrors` and
are checked against their recorded origins and commit pins on reuse.

Malformed run manifests are preserved as `previous-run-manifest.txt` before recovery from trusted
in-memory identity. Without trusted identity, manual finalization reports the invalid manifest and
leaves ownership intact for explicit repair.
