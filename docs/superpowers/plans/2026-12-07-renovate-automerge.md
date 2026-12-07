# Renovate Automerge for Non-Major Updates Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Every non-major dependency update in the quokkify organization merges itself after its waiting period and green required checks; own packages merge with no wait.

**Architecture:** Two preset files change. `presets/base.json` gains the squash merge strategy and an own-package rule. `presets/hardening/supply-chain.json` stops switching automerge off and instead lengthens the wait to 7 days for updates that execute in CI or the build, releases dateless digests, and repeats the own-package rule last. The policy tests in `tests/policy.test.mjs` are rewritten first. Rollout is a draft PR, one canary repository, a release, then the repository setting.

**Tech Stack:** Renovate preset JSON, Node.js built-in test runner, Renovate 44.121.4 (the version pinned in `.github/workflows/ci.yml`), `gh` CLI for the rollout.

**Spec:** `docs/superpowers/specs/2026-12-07-renovate-automerge-design.md`

## Global Constraints

- Major updates stay behind Dependency Dashboard approval and are never merged automatically.
- No change to grouping, schedules, concurrency limits or the `vulnerabilityAlerts` block.
- No consumer repository edits its `extends` list.
- Waiting periods: libraries `3 days` (unchanged), execution-sensitive updates `7 days`, own packages none (`minimumReleaseAge: null`).
- `presets/hardening/supply-chain.json` keeps no `extends` and no `enabledManagers` (an existing test enforces this).
- The shared presets change through a draft PR and one canary repository before the PR is marked ready.
- The repository is public: no personal names, machine paths or non-public project names in any file.
- Commits use Conventional Commits. The preset change is `feat:`; test-only and docs-only commits use `test:` and `docs:`.

Commands used by every task (run from the repository root):

```bash
# schema validation of every preset
npx --yes --package renovate@44.121.4 -- renovate-config-validator --strict default.json $(find presets -name '*.json')
# policy tests
npx --yes --package renovate@44.121.4 --call 'node --test tests/*.test.mjs'
```

Renovate 44.121.4 declares Node `^24.11.0`; a newer Node prints an engine warning and still runs.

## Decisions made in this plan

The spec leaves these to the builder.

1. **The own-package rule is limited to four datasources**: `maven`, `github-tags`, `github-releases`, `github-digest`. Without the limit, `/^quokkify\//` would also match a Docker Hub image named `quokkify/<anything>`, a namespace the organization does not control. Maven Central and GitHub prove ownership of `dev.quokkify` and `quokkify/`. Gradle plugins resolve through the `maven` datasource.
2. **Rule order in hardening**: the four 7-day rules, then the digest rule, then the own-package rule last.
3. **A vulnerability fix for a GitHub Action now merges itself** under hardening, with no wait. Hardening no longer sets `automerge: false`, and `vulnerabilityAlerts` already clears the release age. This matches what a library fix does today. The test that pinned the old behaviour is rewritten (Task 2).
4. **`minimumReleaseAgeBehaviour` inside `packageRules`** is accepted by `renovate-config-validator --strict` and resolved by the package-rule engine in 44.121.4 (checked in a scratch copy). Whether the hosted Renovate app behaves the same is checked on the canary (Task 3).
5. **This repository's own `.github/renovate.json`** extends neither `base` nor hardening and is not changed.

## Review Focus

1. A package that only resembles an own package (`dev.quokkifyx:evil`, `notquokkify/tool`) must keep the normal wait. Test in Task 1.
2. A Docker image named `quokkify/app` must not get the no-wait rule; under hardening it waits `7 days`. Test in Task 1 and Task 2.
3. A major update of an own package must stay manual under base and under every hardening composition. Test in Task 1 and Task 2.
4. An own GitHub Action or own Gradle plugin under hardening must resolve to no wait, although the 7-day rules match it too. Test in Task 2.
5. A consumer that lists hardening before the presets it hardens silently gets `3 days` instead of `7 days`. Test in Task 2 keeps this visible; the README states the order.

---

### Task 1: Base preset — squash strategy and own packages

**Files:**
- Modify: `tests/policy.test.mjs` (add one test after `GitHub Actions inherit manual major and stable non-major gates, including java-jdk`)
- Modify: `presets/base.json` (top-level option next to `platformAutomerge`; new last entry of `packageRules`)
- Modify: `README.md` (the `Base` row of the table under `### Base`)

**Interfaces:**
- Consumes: the existing helpers `resolve`, `effective`, `dependency`, `manualMajor`, `safeNonMajor`, `permutations`.
- Produces: the test helper `ownNonMajor(result)` and the constant `ownPackages`, both used again in Task 2.

- [ ] **Step 1: Write the failing test**

```js
const ownPackages = [
  ['gradle', 'dev.quokkify:q4j-core', { datasource: 'maven' }],
  ['gradle', 'dev.quokkify.archgate:archgate-core', { datasource: 'maven' }],
  ['gradle', 'dev.quokkify.archgate:dev.quokkify.archgate.gradle.plugin', { datasource: 'maven', depType: 'plugin' }],
  ['github-actions', 'quokkify/allure-report-action', { datasource: 'github-tags' }],
  ['github-actions', 'quokkify/allure-report-action', { datasource: 'github-digest' }],
  ['custom.regex', 'quokkify/ci-kit', { datasource: 'github-releases' }],
];
const lookalikes = [
  ['gradle', 'dev.quokkifyx:evil', { datasource: 'maven' }],
  ['github-actions', 'notquokkify/tool', { datasource: 'github-tags' }],
  ['dockerfile', 'quokkify/app', { datasource: 'docker' }],
];
function ownNonMajor(result) {
  assert.equal(result.automerge, true);
  assert.equal(result.dependencyDashboardApproval, false);
  assert.equal(result.minimumReleaseAge, null);
}

test('own packages merge without a release-age wait; majors and lookalikes keep the normal gates', { timeout: 60_000 }, async () => {
  for (const presets of [['base'], ['gradle/default', 'github-actions/default', 'docker/default']]) {
    const config = await resolve(presets);
    assert.equal(config.automergeStrategy, 'squash');
    for (const [manager, name, extra] of ownPackages) {
      for (const update of ['patch', 'minor', 'digest']) {
        ownNonMajor(await effective(config, dependency(manager, name, update, extra)));
      }
      manualMajor(await effective(config, dependency(manager, name, 'major', extra)));
    }
    for (const [manager, name, extra] of lookalikes) {
      safeNonMajor(await effective(config, dependency(manager, name, 'minor', extra)));
    }
  }
});
```

- [ ] **Step 2: Run the policy tests and confirm the new test fails**

Expected: FAIL in the new test on `config.automergeStrategy` (`undefined !== 'squash'`); every other test passes.

- [ ] **Step 3: Edit `presets/base.json`**

Add `"automergeStrategy": "squash"` after `"platformAutomerge": true`. Append this as the last `packageRules` entry (after the Traefik rule):

```json
{
  "description": "Merge non-major updates of quokkify's own Maven artifacts and GitHub repositories as soon as required checks pass, with no release-age wait; majors keep manual approval",
  "matchDatasources": ["maven", "github-tags", "github-releases", "github-digest"],
  "matchPackageNames": ["/^dev\\.quokkify(\\.|:)/", "/^quokkify\\//"],
  "matchUpdateTypes": ["patch", "minor", "digest"],
  "minimumReleaseAge": null,
  "dependencyDashboardApproval": false,
  "automerge": true
}
```

- [ ] **Step 4: Update the `Base` row in `README.md`**

Add to the description: updates are merged with the squash strategy, and non-major updates of `dev.quokkify*` Maven artifacts and `quokkify/*` GitHub repositories merge without the 3-day wait.

- [ ] **Step 5: Run the validator and the policy tests**

Expected: validator prints `Config validated successfully`; the new test passes; the three hardening tests are untouched and still pass.

- [ ] **Step 6: Commit**

```bash
git add tests/policy.test.mjs presets/base.json README.md
git commit -m "feat: merge own packages without a wait and squash dependency updates"
```

---

### Task 2: Hardening preset — a 7-day wait instead of no automerge

**Files:**
- Modify: `tests/policy.test.mjs` (the tests `opt-in hardening stops automerge for execution-sensitive updates and keeps library automerge`, `opt-in hardening must come after the presets it hardens`, `opt-in hardening opens vulnerability fixes immediately, unthrottled and without the release-age wait`)
- Modify: `presets/hardening/supply-chain.json` (`description` and all of `packageRules`)
- Modify: `README.md` (section `### Supply-chain hardening (opt-in)`, the `docker/default` row that points to it, the canary playbook step 3, the paragraph that describes the policy tests)

**Interfaces:**
- Consumes: `ownPackages`, `ownNonMajor`, `lookalikes` from Task 1; the existing `sensitive`, `libraries`, `withDefaults`, `vulnerabilityFix`.
- Produces: nothing later tasks use in code. Task 3 relies on the behaviour.

- [ ] **Step 1: Rewrite the three tests**

In the first test, rename it to `opt-in hardening lengthens the wait for execution-sensitive updates and keeps library automerge` and replace the per-case assertions:

```js
// for each [manager, name, update, extra] of sensitive
assert.equal(result.automerge, true, `${manager} ${name} ${update} must merge itself`);
assert.equal(result.dependencyDashboardApproval, false);
assert.equal(result.minimumReleaseAge, '7 days', `${manager} ${name} ${update} must wait 7 days`);
assert.equal(result.minimumReleaseAgeBehaviour,
  update === 'digest' ? 'timestamp-optional' : 'timestamp-required');
manualMajor(await effective(config, dependency(manager, name, 'major', extra)));
```

Keep the `libraries` loop as it is. Replace the lock-file block and add the own-package and lookalike blocks in the same subtest:

```js
const lockfile = await effective(config, dependency('npm', 'lockfile', 'lockFileMaintenance'));
assert.equal(lockfile.automerge, true);
assert.equal(lockfile.dependencyDashboardApproval, false);
assert.equal(lockfile.automergeType, 'pr');
assert.equal(lockfile.platformAutomerge, true);
assert.equal(config.automergeStrategy, 'squash');
assert.equal((await effective(config, dependency('npm', 'react', 'digest'))).minimumReleaseAgeBehaviour,
  'timestamp-optional');
for (const [manager, name, extra] of ownPackages) {
  for (const update of ['patch', 'minor', 'digest']) {
    ownNonMajor(await effective(config, dependency(manager, name, update, extra)));
  }
  manualMajor(await effective(config, dependency(manager, name, 'major', extra)));
}
const image = await effective(config, dependency('dockerfile', 'quokkify/app', 'minor', { datasource: 'docker' }));
assert.equal(image.minimumReleaseAge, '7 days', 'A Docker Hub namespace is not an own package');
const lookalike = await effective(config, dependency('github-actions', 'notquokkify/tool', 'minor', { datasource: 'github-tags' }));
assert.equal(lookalike.minimumReleaseAge, '7 days');
```

The order test:

```js
const misordered = await resolve(['hardening/supply-chain', 'docker/default']);
const postgres = dependency('docker-compose', 'postgres', 'patch', { datasource: 'docker' });
assert.equal((await effective(misordered, postgres)).minimumReleaseAge, '3 days',
  'A later docker/default rule restores the 3-day wait; document the order');
const ordered = await resolve(['docker/default', 'hardening/supply-chain']);
assert.equal((await effective(ordered, postgres)).minimumReleaseAge, '7 days');
```

In the vulnerability test, replace the last four assertions and their comment:

```js
// Automerge is not forced: base keeps a major fix manual; every non-major fix,
// including one for an action, merges on green checks with no release-age wait.
assert.equal((await vulnerabilityFix(config, ...fixes[2])).automerge, false, 'A major fix still needs review');
assert.equal((await vulnerabilityFix(base, ...fixes[3])).automerge, true);
assert.equal((await vulnerabilityFix(config, ...fixes[3])).automerge, true, 'An action fix merges on green checks');
assert.equal((await vulnerabilityFix(config, ...fixes[3])).minimumReleaseAge, null);
assert.equal((await vulnerabilityFix(config, ...fixes[0])).automerge, true, 'A library patch fix still automerges');
```

- [ ] **Step 2: Run the policy tests and confirm the three tests fail**

Expected: FAIL in all three subtests of the first test with `must merge itself` (`false !== true`); in the order test on the ordered case (`'3 days' !== '7 days'`); and in the vulnerability test with `An action fix merges on green checks`.

- [ ] **Step 3: Edit `presets/hardening/supply-chain.json`**

- `description`: `Opt-in supply-chain hardening module. Extend it LAST, after the base or */default presets it hardens: it lengthens the release-age wait for updates that execute in CI or the build, and opens vulnerability fixes immediately. It only appends packageRules and vulnerabilityAlerts settings and does not extend any other preset.`
- In the four rules matching `["github-actions", "gradle-wrapper", "custom.regex"]`, the `docker` datasource, Gradle `plugin` and Maven `build`: remove `"automerge": false`, add `"minimumReleaseAge": "7 days"`, and reword each description from "Never automerge …" to "Wait 7 days before merging …" keeping its reason.
- Delete the `lockFileMaintenance` rule.
- Append:

```json
{
  "description": "Do not hold a digest update forever when its registry returns no publish date (GHCR, Quay, some action digests): merge it once required checks pass. Where a date exists, the release-age wait still applies",
  "matchUpdateTypes": ["digest"],
  "minimumReleaseAgeBehaviour": "timestamp-optional"
}
```

- Append, as the last rule, the same own-package rule object as in `presets/base.json` (Task 1 Step 3), character for character.
- Leave `vulnerabilityAlerts` unchanged.

- [ ] **Step 4: Add a guard that the two copies of the own-package rule stay identical**

Add to `tests/policy.test.mjs`:

```js
test('the own-package rule is the last rule of base and of hardening, and both copies are identical', () => {
  const last = (file) => JSON.parse(readFileSync(path.join(root, file), 'utf8')).packageRules.at(-1);
  const baseRule = last('presets/base.json');
  assert.deepEqual(baseRule.matchPackageNames, ['/^dev\\.quokkify(\\.|:)/', '/^quokkify\\//']);
  assert.deepEqual(last('presets/hardening/supply-chain.json'), baseRule);
});
```

- [ ] **Step 5: Rewrite the README section `### Supply-chain hardening (opt-in)`**

- Table row: "Lengthens the release-age wait to 7 days for updates that execute in CI or builds, releases digest updates that carry no publish date, and opens vulnerability fixes immediately without the release-age wait or concurrency caps. Ordinary library updates keep the 3-day base wait."
- Order paragraph: a preset listed after it would restore the 3-day wait (not "switch automerge back on").
- Bullet "No automerge …" becomes "A 7-day wait" for the same categories; they merge themselves after it. Majors stay manual.
- Replace the lock-file bullet: lock-file maintenance merges as a PR after required checks (base behaviour); state that transitive versions it pulls in pass no release-age check.
- New bullet: digests with no publish date merge once checks pass; this is the one place the 7-day wait does not hold.
- New bullet: own packages merge with no wait, including own actions and the own Gradle plugin.
- In the vulnerability bullet, replace "a fix for an execution-sensitive dependency or a major fix still waits for review" with "a major fix still waits for review; every non-major fix merges on green checks".
- `docker/default` row: replace "To keep image updates out of automerge, add hardening" with "To make image updates wait 7 days, add hardening".
- Canary playbook step 3: "confirm that execution-sensitive PRs show a pending 7-day release-age check and merge after it".
- Policy-test paragraph: mention the 7-day wait, dateless digests, own packages and the identical-rule guard.

- [ ] **Step 6: Run the validator and the policy tests**

Expected: validator prints `Config validated successfully`; every test passes.

- [ ] **Step 7: Commit**

```bash
git add tests/policy.test.mjs presets/hardening/supply-chain.json README.md
git commit -m "feat: replace the hardening automerge block with a 7-day wait"
```

---

### Task 3: Rollout

This task changes shared presets and repository settings that other repositories read. Every step that writes outside this repository is run by, or confirmed with, the owner. Nothing here is automated in tests.

**Files:**
- Modify (canary, temporary): `.github/renovate.json` in `quokkify/gh-pages-subdir-action`
- Modify: `.github/renovate.json` in `quokkify/ci-kit` (tag pins)

**Interfaces:**
- Consumes: the merged result of Tasks 1 and 2.
- Produces: `allow_auto_merge=true` on every public repository whose default-branch ruleset requires a status check.

- [ ] **Step 1: Open a draft PR in `renovate-presets`**

Title `feat!: merge dependency updates automatically after a release-age wait` (breaking marker). The description states: the change edits shared presets in place by the owner's decision; open non-major Renovate PRs in unpinned consumers will merge on the next run once their wait and checks pass; under hardening a non-major vulnerability fix of an action, image or build plugin merges by itself with no wait (owner to confirm); digest updates without a publish date merge on green checks in every consumer; and the list of what now merges with no human and no wait (own non-major packages including template and preset pins, dateless digests, lock-file maintenance, non-major vulnerability fixes). CI (`renovate-config-validator` job) must be green.

- [ ] **Step 2: Canary**

In `gh-pages-subdir-action`, open a PR that appends `#<branch name of the draft PR>` to every `github>quokkify/renovate-presets//…` entry in `.github/renovate.json`. Merge it, trigger a Renovate run from the Dependency Dashboard checkbox, and read the dashboard and the job log.

Pass criteria, all seven:
1. The log shows the presets resolved from the branch and no config error or warning about `minimumReleaseAgeBehaviour`.
2. A pending GitHub Actions or Docker update shows the `renovate/stability-days` check pending with a 7-day age, and its PR body says automerge is enabled.
3. A dateless digest update (if one is pending) is no longer held by `renovate/stability-days`.
4. No major update lost its Dependency Dashboard approval gate.
5. A Docker Hub image digest update (if one is pending) either waits and then merges or merges on green checks; record which of the two happened.
6. A `pinDigest` or major update of an action (if one is pending) shows no stuck `renovate/stability-days` status.
7. A digest update (if one is pending) in a base-only repository merges once checks pass.

If criterion 1 fails on `minimumReleaseAgeBehaviour` because the hosted app rejects the option inside `packageRules`, stop and ask the owner. Do not move it to the top level: that would release dateless patch and minor updates too.

- [ ] **Step 3: Mark the PR ready, merge, and release `renovate-presets`**

The release produces the next minor version tag. Record the tag.

- [ ] **Step 4: Bump the pins in `ci-kit`**

`ci-kit` pins the presets by tag in `.github/renovate.json` (three `#v…` references). Open a PR that sets all three to the tag from Step 3. Unpinned consumers need no change.

- [ ] **Step 5: Enable repository auto-merge, one repository at a time**

For each public repository, first confirm a required status check exists on the default branch:

```bash
gh api "repos/quokkify/<repo>/rules/branches/<default branch>" \
  --jq '[.[] | select(.type == "required_status_checks") | .parameters.required_status_checks[].context]'
```

Expected: a non-empty list. Only then:

```bash
gh api -X PATCH "repos/quokkify/<repo>" -F allow_auto_merge=true --jq .allow_auto_merge
```

Expected: `true`. A repository with an empty list is skipped and reported. Order: `gh-pages-subdir-action` first, then the other action repositories, the libraries, the services, `ci-kit` last.

- [ ] **Step 6: Revert the canary pin**

Open a PR in `gh-pages-subdir-action` that removes the `#<branch>` suffixes added in Step 2.

- [ ] **Step 7: Verify after one week**

List open Renovate PRs across the organization that are older than 8 days and not major. Expected: only PRs with a failing required check. Each remaining one is reported with its reason.
