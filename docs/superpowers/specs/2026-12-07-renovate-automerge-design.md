# Renovate: merge non-major updates without the owner

Date: 2026-12-07. Status: approved by the owner.

## Intent

Renovate PRs across the quokkify org wait for a manual merge far more often than the
owner wants. The owner asked for a more automatic mode: everything that is not a major
update should merge itself once it is old enough and CI is green.

## What holds PRs today (verified 2026-12-07)

1. **`presets/hardening/supply-chain.json`** sets `automerge: false` for GitHub Actions,
   Gradle wrapper, custom regex pins, every `docker` datasource update, Gradle plugins,
   Maven build plugins and lock-file maintenance. 13 of 14 active repos extend it. Seven
   of eight sampled open Renovate PRs say "Automerge: Disabled by config".
2. **`allow_auto_merge` is `false` in every repo**, so `platformAutomerge: true` in
   `presets/base.json` has no effect. Renovate falls back to merging on its own next run,
   and only when the branch is up to date with the base branch.
3. **Digest updates can wait forever.** Since Renovate 42 an update with no release
   timestamp never passes `minimumReleaseAge` (default
   `minimumReleaseAgeBehaviour: "timestamp-required"`). `skills#118` (an Actions digest)
   has had `renovate/stability-days` pending since 2026-10-12. GHCR and Quay images never
   return a timestamp. The exact reason for `skills#118` was not traced further.
4. **Own packages wait three days like third-party ones.** There is no exception for
   `dev.quokkify:*`, `dev.quokkify.archgate:*` or `quokkify/*` actions.

`presets/base.json` already merges patch, minor and digest updates of ordinary libraries
after three days, so the base policy itself does not change.

## Goals

- Every non-major update merges itself after its waiting period and green required checks.
- Updates that run inside CI or the build keep a longer waiting period than libraries.
- Own packages merge as soon as checks pass.
- No consumer repository has to edit its `extends` list.

## Non-goals

- Major updates stay behind Dependency Dashboard approval and are never merged automatically.
- No change to grouping, schedules, concurrency limits or vulnerability handling.
- Fixing PRs whose CI is red (`marketdesk#404`, `q4j#948`, `allure-report-action#205`):
  they will not merge until their checks pass.

## Anti-goal

An update merging while a required check is failing or missing.

## Approaches

| | What changes | Trade-off |
|---|---|---|
| **1. Longer wait for build-time updates (chosen by the owner)** | Hardening stops blocking automerge and instead sets a 7-day wait for what runs in CI or the build; libraries keep 3 days | Keeps a real delay in front of workflows that hold publishing keys; a bad release has a week to be pulled |
| 2. Drop hardening | Everything non-major merges after 3 days | Most automatic; an action or build plugin reaches the Maven Central signing keys in q4j three days after release with no look |
| 3. Keep hardening | Only repo auto-merge and own packages change | Actions, images, wrapper, plugins and lock files still wait for a manual merge |

## Design

### 1. `presets/hardening/supply-chain.json`

- In the four rules for execution-sensitive updates (`github-actions` / `gradle-wrapper`
  / `custom.regex`; `docker` datasource; Gradle `plugin`; Maven `build`) replace
  `"automerge": false` with `"minimumReleaseAge": "7 days"`. Automerge then comes from
  the base non-major rule. Major updates of these categories still need approval (base
  rule, unchanged).
- Delete the lock-file maintenance rule. The base rule already merges it as a PR after
  required checks.
- Add a rule for `matchUpdateTypes: ["digest"]` with
  `"minimumReleaseAgeBehaviour": "timestamp-optional"`, so a digest with no publish date
  is not held forever. Where the registry does return a date (Docker Hub), the 7-day wait
  still applies.
- Add the own-package exception as the **last** rule (see 2), so it wins over the 7-day
  rule for `quokkify/*` actions and the archgate Gradle plugin.
- Rewrite the file description: it no longer forbids automerge, it lengthens the wait.
- The `vulnerabilityAlerts` block does not change.

### 2. Own packages

One rule, placed at the end of `presets/base.json` and repeated at the end of
`presets/hardening/supply-chain.json` (hardening is extended last and would otherwise
override it):

- match: `matchPackageNames: ["/^dev\\.quokkify(\\.|:)/", "/^quokkify\\//"]`,
  `matchUpdateTypes: ["patch", "minor", "digest"]`
- set: `"minimumReleaseAge": null`, `"dependencyDashboardApproval": false`,
  `"automerge": true`

Majors of own packages keep manual approval. Template-owned workflow files stay disabled
for Renovate; ci-kit versions there still arrive through `copier update`.

### 3. Repository setting

Set `allow_auto_merge=true` in every public repo. Before enabling it in a repo, confirm
that its ruleset has at least one required status check: Renovate's docs warn that GitHub
can merge a PR with failing tests when none is required. A repository whose
ruleset has no required status check is skipped and reported.

### 4. Policy tests (`tests/policy.test.mjs`)

Written first, then the JSON:

- "opt-in hardening stops automerge…" becomes: for every execution-sensitive case,
  `automerge === true`, `minimumReleaseAge === '7 days'`,
  `dependencyDashboardApproval === false`; majors still manual; libraries unchanged.
- Lock-file maintenance under hardening: `automerge === true`.
- "hardening must come after the presets it hardens": assert on the 7-day wait instead of
  `automerge === false`.
- New: digest updates resolve `minimumReleaseAgeBehaviour === 'timestamp-optional'`.
- New: every composition resolves `automergeStrategy === 'squash'`.
- New: `dev.quokkify:q4j-core` (gradle), `dev.quokkify.archgate:*` (gradle plugin) and
  `quokkify/allure-report-action` (github-actions) non-major resolve to
  `automerge === true` and no release age, under base alone and under every hardening
  composition; their majors stay manual.

### 5. Rollout

1. Draft PR in `renovate-presets` with tests and presets; `renovate-config-validator
   --strict` and the policy tests green.
2. Canary: point `gh-pages-subdir-action` at the PR branch
   (`…hardening/supply-chain#<branch>`), watch one Renovate cycle, check the Dependency
   Dashboard and that a build-time update shows a 7-day pending state and an eligible one
   merges.
3. Mark the PR ready, merge, release `renovate-presets`. Unpinned consumers pick it up on
   their next Renovate run; ci-kit pins the preset by tag and needs its pin bumped.
4. Enable `allow_auto_merge` repo by repo (check from 3 first).
5. Revert the canary pin.

## Decisions that are my call

- **Digests without a publish date merge with no waiting period** (`timestamp-optional`
  for digest updates). Renovate has no other way to age an update that carries no date;
  the alternative is that such digests keep waiting for a manual merge, which is what the
  owner asked to stop. This is the one place where the 7-day promise does not hold.
- **The own-package rule lives in base and in hardening** rather than in a new preset, so
  no consumer edits its `extends`.
- **`allow_auto_merge` goes on for every public repo**, including the three that stay on
  `main` only.

## Interaction with the dev → main release flow

Independent of it; it can ship before or after. Two shared points:

- **Squash on `dev`.** The release flow lets `dev` accept merge commits (the back-merge
  needs them). Add `"automergeStrategy": "squash"` to `presets/base.json` so every
  dependency update stays one `deps(...)` commit, which is what version calculation and
  release notes read. It is harmless today, when most repositories only allow squash.
- **Untagged presets follow the default branch.** Most consumers reference these presets
  without a tag, and Renovate reads an untagged preset from the default branch. After
  `renovate-presets` moves to the release flow that branch is `dev`. Consumers already
  read merged-but-unreleased presets from `main` today, so the meaning does not change;
  the canary step below matters as much as before.

## Left to the builder

- Exact regexes and rule order, proven by the policy tests.
- Whether the Mend-hosted Renovate version accepts `minimumReleaseAgeBehaviour` inside
  `packageRules` exactly as tested with the pinned CLI version in `ci.yml`.
- The order of repos in step 4.

## Amendments after the final review

- The dateless-digest rule lives in the base preset: base-only consumers could never merge digest updates otherwise.
- The 7-day rules are scoped to patch, minor and digest updates.
- Under hardening a non-major vulnerability fix of an execution-sensitive dependency (action, image, build plugin) now merges by itself with no release-age wait; this narrows the "no change to vulnerability handling" non-goal to the `vulnerabilityAlerts` block.
- Patch and minor updates without a publish date stay manual.
