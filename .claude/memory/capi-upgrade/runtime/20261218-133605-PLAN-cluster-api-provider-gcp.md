# CAPI reconcile — cluster-api-provider-gcp — 2026-12-18 — mode=plan

| field | value |
|--|--|
| source S | `origin/spectro-master` @ 47c7a8bc |
| target T | `v1.13.1` @ e3414407 |
| fork-point F | b9b055d1 |
| upstream U | upstream/main |
| CAPI | v1.12.8 -> v1.13.2 · go 1.25.8 · contract v1beta1 · axis 1(version-bump) · n-3 PASS(gap=1) |
| new branch | `spectro-v1.13.1-master` |
| engine hash | a0585e3f5714ec09e54d560657fff58a |
| ⚠ merges in F..S (evil-merge check) | 47c7a8bcce0864975cc6b539bc4b52abb4e76084 70a3e450ed38f677860542acca182415bb574f9e  |

## ⚠️ Regression Watch
6 parity-review candidate(s) — reviewer/human must confirm the target covers the fork's behavior; set risk L/M/H. **High risk blocks auto-progression and requires explicit human sign-off.**

| sha | decision | files (parity-check) | risk | confirm |
|--|--|--|--|--|
| `4b3ee2a0` | PICK-RESOLVE | main.go  | Med | yes |
| `02904465` | PICK-RESOLVE | Dockerfile   | Med | yes |
| `481b67c8` | PICK-RESOLVE | .github/workflows/spectro-release.yaml   | Low | yes |
| `a9a998e2` | PICK-RESOLVE | webhooks/gcpmachinetemplate_webhook.go   | Med | yes |
| `a4582002` | PICK-RESOLVE | main.go  | Med | yes |
| `2918ce51` | PICK-RESOLVE | Dockerfile   | Low | yes |

## Decisions (baseline=T · cumulative rehearsal)
| # | sha | cat | subject | decision | reason |
|--|--|--|--|--|--|
| 1 | `4b3ee2a0` | M | Support for exclusive webhook and reconcilers | PICK-RESOLVE | force-pick (human-approved; applied cleanly) |
| 2 | `282aec27` | F2 | PCP 1277: Remove Ready event - Cherry Pick | PICK | applies cleanly (fork-only) |
| 3 | `53f416b7` | F2 | Create backport.yaml | PICK | applies cleanly (fork-only) |
| 4 | `02904465` | M | Spectro CICD integration | PICK-RESOLVE | conflict — human-approved resolve; resolver 3-way merge PENDING: Dockerfile  |
| 5 | `481b67c8` | M | Self Hosted runner changes | PICK-RESOLVE | conflict — human-approved resolve; resolver 3-way merge PENDING: .github/workflows/spectro-release.yaml  |
| 6 | `91961567` | F2 | Resolved route delete issue - Cherry Pick | PICK | applies cleanly (fork-only) |
| 7 | `a9a998e2` | F4? | PCP-268: Fix GCPMachineTemplate specs incorrect reference - Cherry Pic | PICK-RESOLVE | conflict — human-approved resolve; resolver 3-way merge PENDING: webhooks/gcpmachinetemplate_webhook.go  |
| 8 | `593650d1` | M* | CVE remediation (Patch G): bump golang.org/x/net -> v0.55.0 [Gate-2 re | SKIP | skip-list (reviewer-applied) |
| 9 | `a4447bc0` | M* | CVE remediation (Patch G): bump go/toolchain -> go1.26.4 (clears 3 std | SKIP | skip-list (reviewer-applied) |
| 10 | `45e54efa` | M* | Reconcile go build-vars -> 1.26.x (match CVE-remediated go.mod 1.26.4; | NEEDS-DECISION | rules.tsv: CVE/vuln remediation — never auto-drop a fix; confirm the fixed version is in T (human) |
| 11 | `36891724` | F4? | Dockerfile: allow GOTOOLCHAIN fetch in builder (go.mod toolchain go1.2 | NEEDS-DECISION | rules.tsv: Go toolchain/builder bump — confirm T's floor actually covers it (human) |
| 12 | `a4582002` | F4? | main: register /healthz + /readyz in controller-only mode (fixes Crash | PICK-RESOLVE | force-pick (human-approved; applied cleanly) |
| 13 | `fc70d977` | F4? | Updating tag for CAPI upgrade (#309) | NEEDS-DECISION | conflict on: Makefile go.mod go.sum  |
| 14 | `2918ce51` | F4? | Updating dockerfile path (#310) | PICK-RESOLVE | conflict — human-approved resolve; resolver 3-way merge PENDING: Dockerfile  |
| 15 | `e84b4d3a` | M* | Fixing vulns (#312) | NEEDS-DECISION | rules.tsv: CVE/vuln remediation — never auto-drop a fix; confirm the fixed version is in T (human) |
| 16 | `07401064` | M | chore(claude): add CAPx upgrade memory scaffolding | PICK | applies cleanly (fork-only) |
| 17 | `ea433395` | M* | chore(claude): CAPx run records — v1.12.0 Gate-1 ledgers + plan reco | PICK | applies cleanly (fork-only) [confidence=heuristic] |
| 18 | `af867085` | M | fix(capx): quote pipe-bearing values in capi-upgrade.conf | PICK | applies cleanly (fork-only) |

## Summary
- PICK=8 (PICK-VERIFY=0 · PICK-RESOLVE=6) · SKIP=2 · REGENERATE=0 · NEEDS-DECISION=4
- INCOMPLETE: unresolved=8 · regen/verify-pending=0 · regression-watch=6 · commit-failures=0
- Branch NOT mergeable while INCOMPLETE>0 or any High regression unconfirmed.
- Legend: PICK auto · PICK-VERIFY auto+verify · PICK-RESOLVE force+resolver · SKIP · NEEDS-DECISION human · REGEN make · MIXED split(human)
