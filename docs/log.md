# Change log

## docs

- 2026-09-26T09:21:14-05:00 1a816e56dedfca2bd0e3713c5db531c7066be7a2 Research-driven design: tmx engine, constitution, rigor profiles, audit/reduce skills (WIP)
- 2026-09-26T09:24:50-05:00 6e47326c1c3c92467d38113938651da8de871a66 Rigor profiles R1-R5 (spec + gate), research reference, test-plan skill, eval fixtures; fix import-time mutant attribution
- 2026-09-26T09:53:29-05:00 c84e1756b465977a3742c3a4f643721f5f3c266d Mutate numeric string literals (Decimal money constants); trigger evals 48/48; README; license; tracker tasks TS-3..TS-10 linked
- 2026-09-26T09:55:26-05:00 7694d9a2ac35edabe79e4ba07051da5e93905e0d Dogfood: adopt the test constitution in this repo (R3, certificate/gate math at R4); eval runbook; adopt --tests scoping
- 2026-09-26T10:26:02-05:00 35350cafa2103a7c04c7bee8d202d406745bcc5c Tier slow engine tests (Article X, pytest.ini); clone rows in source order; clones/subsumes tests; close TS-1,2,4-10 with evidence
- 2026-09-26T10:31:25-05:00 3e03c90df4bac613bf5fd7cad6a48c0643f9ae19 Close TS-3 (engine) with evidence; score/baseline and broken-harness tests; file TS-11 (engine below its own R4 floor)
- 2026-09-26T11:34:11-05:00 8377e252e708c828cc80fef968e514b1012355af Repo CI (PR tier + constitution gate, nightly slow tier); refresh baseline; untrack local runtime and raw eval output
- 2026-09-26T11:46:19-05:00 4779571f06ad4111711a2b07ad8298d506a50f49 test-skills 0.1.0: sustainable test suites for agentic engineering (#1)
- 2026-09-26T12:03:57-05:00 58c0accf370ecc25bb04851b9dbaab05ce2252aa TS/Stryker path verified on a real project: TS fixture, importer guards (bail, vacuous vitest 5), stable Stryker keys, JS smells; real-report regression tests; close TS-13
- 2026-09-26T12:04:51-05:00 bb5e1309a07de524d1228766bdbe6d5861a3e744 TS-13: verify the JS/TS path on a real Stryker run (#3)
- 2026-09-26T13:14:28-05:00 a492149f28a0c3b0678d4b96d84192a9e3dc6bfe TS-14: skill-creator iteration 1 results (3 runs/arm), grader-driven skill fixes
- 2026-09-26T13:17:04-05:00 91ee73ddcbbbd467a22a386ea3b050ca89d7cfda TS-14: skill-creator evaluation - 3-run benchmark with variance, description optimization (#4)
- 2026-09-26T15:32:59-05:00 57a3b7b1494d8b1e2ced82fe858013b84dbfea5c TS-15: plugin-eval runner with monitored logs; regenerate stale cases (#5)
- 2026-09-26T16:31:14-05:00 1353b03828509ac28ac8782ed801d8821d70aad3 TS-16: project .venv via uv for evals; runner uses it by default (#6)
- 2026-09-26T17:17:27-05:00 a09fbe1d1fe0d9b4352ee90f74943b899d6c70af TS-17: task evals get Bash/Write/Edit and a sandbox-readable toolchain (#7)
- 2026-09-26T17:52:29-05:00 932049da8c0a565fe1895a3f3cddec8232c3569f TS-18: plugin eval fidelity - Stryker in sandbox, judgeable assertions, objective post-pass, pinned model (#8)
- 2026-09-26T21:35:24-05:00 58fd5b87bd0b599cb96b9064ff319a010fbc8778 TS-20: constitution amendment 2 - max_tests 60 -> 70, refresh stale baseline (#10)
- 2026-09-27T09:57:27-05:00 9173051a28b95c0730cdf79d48d3a31bb99cac85 TS-21: test-reduce demotes certified-redundant cases by default (#11)

## docs/stories

- 2026-09-26T10:22:01-05:00 9480522527b2961eeaefd043ca870f128390f026 Exact-id protection from base ref (closes name-glob loophole); adopt --codeowners and protected.txt; evaluation results in story and README
- 2026-09-26T13:14:43-05:00 fab44474ec02c053072d76275cecc8831a763110 TS-14: keep benchmark and run_loop summaries in evals/benchmarks/iteration-1
- 2026-09-26T21:36:05-05:00 9ceb8941dd16dba518e59cfb2689e115c49efe7e TS-19: plugin eval run 3 - grader keeps import mode; test-reduce must not stop after consolidation (#9)

## release

- 2026-10-22 v0.1.1 test-skills 0.1.1 ships the review-fix set on top of v0.1.0: TS-34 901f90b (lore agent profiles), TS-35 856292f (fail-closed state-file path), TS-37 4e13b8d (corrupt-base proof gaps) and TS-38 28bc34b (the gate reads policy and baseline from the gate root)
- 2026-12-29 v0.1.2 test-skills 0.1.2 names every helper script by its skill folder, so Claude Code and Codex both find it, and runs the script with python3 (TS-44). Not yet tested in Codex with a model.
