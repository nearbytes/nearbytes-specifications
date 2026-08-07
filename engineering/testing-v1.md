# Testing methodology (normative)

**Status:** normative for all packages under `nearbytes/nearbytes-*`, including `nearbytes-app` and `nearbytes-benchmarks`.
**Version:** 1.0
**Applies to:** every repository in the `nearbytes` organisation that ships code.

---

## 1. Purpose

Testing in this project had grown two disconnected halves: a substantial
end-to-end and benchmark harness in `nearbytes-benchmarks`, and nothing at all
below it. Work therefore accumulated in throwaway scripts that were run once,
believed, and deleted — proving properties that nothing afterwards guarded.

This document defines **one** methodology with three tiers, states which tier a
given check belongs in, and fixes the layout and commands so a check has an
obvious home instead of becoming another scratch file.

---

## 2. The three tiers

| Tier | Name | Runs | Cost | Answers |
|------|------|------|------|---------|
| 1 | **Unit** | in-process, no network, no spawned peers | milliseconds | is this function's logic correct? |
| 2 | **End-to-end** | real nodes over a real transport | seconds–minutes | do two peers actually converge? |
| 3 | **Benchmark** | real nodes, measured | minutes–hours | how fast, and did it regress? |

| Rule | Requirement |
|------|-------------|
| TEST-01 | Every tier MUST report pass/fail through the process exit code. A script that always exits `0` is a measurement, not a test, and belongs in tier 3. |
| TEST-02 | A check MUST live in the cheapest tier that can express it. Protocol *logic* provable from a constructed frame sequence MUST NOT be promoted to tier 2 merely because it concerns sync. |
| TEST-03 | Tiers 1 and 2 MUST be deterministic and independent of machine speed. Timing-sensitive assertions belong in tier 3. |
| TEST-04 | No test may depend on the developer's `~/.nearbytes` configuration, on network peers outside the test, or on another test having run first. |

---

## 3. Tier 1 — unit

| Rule | Requirement |
|------|-------------|
| TEST-10 | Unit tests MUST use the Node built-in runner (`node --test`) with `node:assert/strict`. No test framework dependency is permitted; these packages carry near-zero devDependencies by design and testing MUST NOT change that. |
| TEST-11 | Each package MUST expose `yarn test` running its own unit tests, and `yarn test` MUST NOT require a build step in another repository. |
| TEST-12 | Files MUST be `test/<subject>.test.mjs`, one file per subject, ESM. |
| TEST-13 | A unit test MUST NOT open a socket, spawn a process, or touch the filesystem outside a temporary directory it creates and removes. Use `createInMemoryLog()` where a log is required. |
| TEST-14 | A test that needs configuration MUST sandbox it via `NEARBYTES_CONFIG` and `NEARBYTES_STORAGE_DIR` pointing into `mkdtemp`. Config files MUST be written mode `0600`, since `readConfig` rejects looser permissions and silently falls back to an empty config — which makes assertions pass vacuously. |

---

## 4. Tier 2 — end-to-end

| Rule | Requirement |
|------|-------------|
| TEST-20 | End-to-end scripts live in `nearbytes-benchmarks/tests/e2e/` and are exposed as `yarn e2e:*` targets. |
| TEST-21 | Each e2e script MUST assert its outcome and `process.exit(1)` on failure. Printing "passed" unconditionally is prohibited: such a script detects a crash but not a wrong result. |
| TEST-22 | An e2e script MUST state its success criterion explicitly (objects converged, event observed, cursor advanced), not merely that the run completed. |
| TEST-23 | E2E scripts MUST clean up spawned processes and temporary data directories on both success and failure paths. |

---

## 5. Tier 3 — benchmark

| Rule | Requirement |
|------|-------------|
| TEST-30 | Benchmarks measure; they do not gate. They MAY exit `0` regardless of the numbers. |
| TEST-31 | Benchmark methodology (warm-cache, medians, $n$) is governed by `requirements/benchmark-methodology-v1.md` and is out of scope here. |
| TEST-32 | A regression threshold, if introduced, MUST be expressed as a tier-2 test over a recorded benchmark artifact rather than by making tier 3 fail. |

---

## 6. What MUST have a test

| Rule | Requirement |
|------|-------------|
| TEST-40 | Any behaviour whose failure is **silent** MUST have a tier-1 test. Silent failures are the class this project keeps producing: a dropped signature check still renders a name, a mis-keyed cache still returns rows, a mislabelled trace frame still draws a chart. |
| TEST-41 | Every security property MUST have a tier-1 test asserting the *negative* case — that the forgery is rejected — not only that the honest case succeeds. |
| TEST-42 | A bug fix MUST add a test that fails without the fix. This applies in particular to naming and vocabulary defects, which typecheck cleanly and are invisible to e2e runs that only observe throughput. |
| TEST-43 | Trace and diagnostic projections MUST be tested as pure functions over constructed frame sequences. They are the instrument used to judge everything else; an uninstrumented instrument is worse than none. |

---

## 7. Commands

```sh
yarn test          # tier 1, in any package — fast, safe, no side effects
yarn e2e:local     # tier 2, in nearbytes-benchmarks
yarn bench:*       # tier 3, in nearbytes-benchmarks
```

| Rule | Requirement |
|------|-------------|
| TEST-50 | `yarn test` MUST be safe to run at any time on a developer machine, with no effect on `~/.nearbytes` or on live peers. |
| TEST-51 | Packages with no unit tests yet MUST still define `yarn test` so the command is uniform across repositories; it may exit `0` with no test files. |

---

## 8. Continuous integration (non-normative)

CI is not currently configured. This methodology is written so that adding it
later is mechanical: tiers 1 and 2 already gate on exit codes, so a workflow
running `yarn test` per package and the local `e2e:*` targets is sufficient.
Tier 3 is deliberately excluded from any gate.
