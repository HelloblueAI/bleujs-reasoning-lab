# BleuJS Reasoning Lab

**UW students:** [UW Student Projects: Start Here](https://github.com/HelloblueAI/.github/blob/main/profile/UW-STUDENT-PROJECTS.md). Claim one listed issue. UW Bothell has confirmed access to shared NVIDIA GPUs with at least 8 GB of VRAM for the student projects. Access and scheduling will be coordinated with faculty.

[![CI](https://github.com/HelloblueAI/bleujs-reasoning-lab/actions/workflows/lab-ci.yml/badge.svg)](https://github.com/HelloblueAI/bleujs-reasoning-lab/actions/workflows/lab-ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue.svg)](https://www.typescriptlang.org/)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-orange.svg)](https://workers.cloudflare.com/)

> **What it is:** an open-source TypeScript harness for _measuring_ LLM reasoning — fixed datasets, exact graders, and reasoning-mode cost curves.
> **Live demo:** https://agi.bleujs.org · **Repo:** https://github.com/HelloblueAI/bleujs-reasoning-lab

This lab **measures** reasoning; it does not produce it. The reasoning quality it reports belongs to the hosted model under test. Every score the API returns is a benchmark result from a committed run at a recorded git SHA, or a deterministic run you can reproduce locally — there are no heuristic "capability" scores.

## Research purpose

The lab studies one question: **what does a model's reasoning mode buy on tasks with exactly checkable answers, and what does it cost?** Model results are usually reported as accuracy alone, without the token and latency bill. Here the same fixed datasets are sent to a hosted model with reasoning on, at low effort, and off, and each run records accuracy alongside completion tokens and latency. Deterministic baselines score the same items, so a result shows how far the model gets past pattern matching.

**Current focus.** The datasets now carry a `hard` tier that the baselines fail by construction, and the reasoning-mode comparison has been recorded for two NVIDIA models, Nemotron 3 Super and Nemotron 3.5 Lightning, on the same 46-item hard tier ([current result](#current-result-what-reasoning-mode-costs), [capability contract](#capability-contract)). Super reasoning-low is the only `QUALIFIED` configuration. The other five recorded rows are `NOT QUALIFIED` on a measured hard-tier score or latency bar. The next steps on the [roadmap](docs/LAB_PLAN.md) are confidence intervals, so that close scores become computed ties rather than judgement calls, and the same comparison across other vendors. Until those land, both results are NVIDIA-only measurements on small datasets — see [Scope and known limitations](#scope-and-known-limitations).

> **Removed in v6.0.0.** Earlier versions shipped a hand-rolled neural network, a regex concept extractor, an autonomous-goal system, and capability scores named `understandingDepth` / `adaptability` / `systemDepth`. Those scores were formulas over request counters, clamped to 0.95 so they could never resolve to a real value, and none of that code affected a single user-facing answer. It has all been deleted, along with the `POST /learn`, `POST /create`, and `GET /goals` endpoints that exposed it. [`tests/unit/measuredMetrics.test.ts`](tests/unit/measuredMetrics.test.ts) fails if any of it returns.

---

## Quick start

```bash
pnpm install
pnpm run worker:dev   # local Cloudflare Worker at http://localhost:8787
pnpm run eval         # offline benchmarks over fixed datasets
pnpm run check        # format + lint + type-check + unit tests + eval harness
```

Requires Node.js 22.12+ and pnpm 10+. `pnpm run check` runs everything CI checks on a pull request except the Worker bundle dry-run and the secret scan.

---

## Repository layout

One application path, organized by responsibility:

```
src/
├── worker/      # Cloudflare Worker entry point (HTTP API + dashboard)
├── evals/       # benchmarks (offline + model-in-the-loop), datasets, committed results
├── routing/     # LLM provider integration, prompt shaping, arithmetic, routing metrics
├── retrieval/   # embedding providers + semantic ranking
├── tools/       # keyword tool router — the baseline for the tool-selection benchmark
├── metrics/     # request counters, latency samples, status/endpoint payloads
└── utils/       # logger, id helpers
```

See [docs/PROJECT_STRUCTURE.md](docs/PROJECT_STRUCTURE.md) for details.

---

## API

| Endpoint            | Purpose                                                                                             |
| ------------------- | --------------------------------------------------------------------------------------------------- |
| `GET /health`       | Liveness probe                                                                                      |
| `GET /status`       | Version, feature flags, and the committed benchmark summary                                         |
| `GET /capabilities` | Benchmark scores from the last committed eval run, with dataset path and git SHA                    |
| `GET /eval`         | Run the offline benchmark suite live (deterministic — matches the committed run at the same commit) |
| `POST /reason`      | Answer-first reasoning via a configured hosted model; simple arithmetic is answered locally         |

```bash
# Benchmark scores from the last committed run (no API key required)
curl http://localhost:8787/capabilities
# → {"success":true,"data":{"benchmarks":{"passed":7,"total":7,"passRate":1,
#      "gitSha":"...","scores":{"arithmetic":1,"tool-selection":1,...}},
#      "limitations":["Datasets are small (tens of items per benchmark)...]}}

# Answer-first reasoning; simple arithmetic is answered locally, no LLM call
curl -X POST http://localhost:8787/reason \
  -H "Content-Type: application/json" \
  -d '{"input": "144 / 12"}'
# → {"data":{"answer":"144 ÷ 12 = 12","llmUsed":false,"answerSource":"local-arithmetic",...}}
```

`answerSource` is `local-arithmetic` or `model`. Provider keys are optional (see [`.dev.vars.example`](.dev.vars.example)); provider selection and fallback logic live in [`src/routing/`](src/routing/). Operational counters are served at `GET /metrics` only to callers holding `METRICS_TOKEN`. To run your own instance, see [docs/deployment/](docs/deployment/).

---

## Evaluations: offline baselines vs. model-in-the-loop

The lab separates two very different things:

- **Offline benchmarks** ([`src/evals/benchmarks/`](src/evals/benchmarks/), served by `GET /eval`) score **deterministic baselines** against **fixed datasets** with **exact grading**: arithmetic, constraint logic puzzles, retrieval top-1, evidence resolution over conflicting/currentness fixtures, tool selection, provider routing rates, and abstention. No API keys, no sampling — the same commit always yields the same numbers, written to [`src/evals/results/latest.json`](src/evals/results/latest.json).

```bash
pnpm run eval   # refreshes results/latest.json
```

- **Model-in-the-loop benchmarks** ([`src/evals/benchmarks/modelRunner.ts`](src/evals/benchmarks/modelRunner.ts)) send the _same_ fixed datasets to a hosted model so its score is directly comparable to the offline baseline. Decoding is sampled, so every item runs `--runs` times and is scored by majority vote; rate-limited attempts are excluded from scoring rather than counted as wrong answers.

```bash
pnpm run eval:model -- --smoke                   # 1 item per benchmark
pnpm run eval:model -- --thinking all --runs 3   # reasoning on / low / off
pnpm run eval:model -- --summary-only            # rebuild the comparison file
```

`--thinking low` uses NVIDIA's low reasoning-effort instruction, which keeps the
reasoning channel active rather than disabling it.

### Difficulty tiers

Every dataset item is tagged `core` or `hard`, because the original datasets were
saturated: every model variant scored 1.000 on retrieval and on the 3x3 logic
puzzle, so the benchmarks could not answer the question the lab exists to ask.

| Tier   | Built for                                                                                                                                                                                                                                                                           | Offline baseline scores                            |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `core` | What the deterministic baselines handle: two-operand arithmetic, lexically obvious retrieval, literal tool keywords, single-source evidence resolution                                                                                                                               | 100% — it is a regression test                     |
| `hard` | Defeating pattern matching or requiring explicit fixture policy: order of operations, percentages, unit conversion, multi-step word problems, near-miss passages, conflicting/outdated evidence, tool requests with no trigger word, and arithmetic-shaped questions that are unanswerable | 0/20 arithmetic, 0/5 retrieval, 0/9 tool selection |

`pnpm run eval` scores the core tier only for pattern-matching baselines, so it
stays a clean regression test. The logic-puzzle and evidence-resolution
benchmarks also score their hard fixture examples offline because their
deterministic solvers are the fixture oracles, not measured model results.
`pnpm run eval:model` runs both and reports `tierScores` per benchmark and per
suite. [`tests/unit/datasetTiers.test.ts`](tests/unit/datasetTiers.test.ts)
enforces the adversarial tier for pattern-matching baselines and checks that the
evidence fixtures state their authority/time resolution policy.

### Evidence conflict/currentness eval

[`EVIDENCE_RESOLUTION_ITEMS`](src/evals/benchmarks/datasets.ts) is a small
offline fixture set for questions where a model must reconcile a bounded evidence
packet. The examples cover current vs archived evidence, a newer unofficial note
that should not override course-staff evidence, an explicit superseding
correction, and an unresolved conflict where the expected answer is
`UNSUPPORTED`. These are fixture examples only; they are not measured model
results until someone runs `pnpm run eval:model` with their own eval credential.

The grader makes these assumptions explicit in the prompt and tests:

- use only the provided evidence packet;
- current authoritative sources beat archived copies in the same lineage;
- explicit `supersedes` metadata overrides the superseded source;
- higher-authority sources beat lower-authority sources, so newest does not
  automatically mean correct;
- comparable current authoritative sources that conflict without a resolving
  source require abstention.

For UW research extensions:

1. Add a small, public, non-customer fixture to
   [`EVIDENCE_RESOLUTION_ITEMS`](src/evals/benchmarks/datasets.ts). Include
   source ids, authority, `issuedAt`, `status`, `answer`, and a
   `resolutionReason`.
2. Use `UNSUPPORTED` when the packet cannot resolve a conflict. Do not invent a
   winner from recency alone.
3. Add or update unit tests in
   [`tests/unit/evidenceResolution.test.ts`](tests/unit/evidenceResolution.test.ts)
   when a new policy edge case is introduced.
4. Run `pnpm run test:unit -- tests/unit/evidenceResolution.test.ts
   tests/unit/datasetTiers.test.ts`, `pnpm run eval`, and `pnpm run test:eval`.
   These need no private credentials, production access, paid service, GPU, or
   Snowflake.
5. Optional model measurements use `pnpm run eval:model` with a personal
   `NVIDIA_EVAL_API_KEY`; keep those results separate from fixture examples and
   report inconclusive/rate-limited items explicitly.

### Current result: what reasoning mode costs

Nemotron 3 Super 120B A12B, 85 items (46 hard), 3 runs per item, majority vote,
concurrency 3, git SHA `c8d84957`
([full record](src/evals/results/model-nvidia-nemotron-3-super-120b-a12b-comparison.json)):

| Reasoning | Hard tier   | Completion tokens | Latency p50 |
| --------- | ----------- | ----------------- | ----------- |
| `on`      | 44/46 (96%) | 92,270            | 6.7s        |
| `low`     | 44/46 (96%) | 21,876            | 1.6s        |
| `off`     | 39/46 (85%) | 5,964             | 0.6s        |

Two things worth noting. Turning reasoning off costs 5 hard-tier items, and that
loss is concentrated in the 5x5 logic puzzle (5/5 → 2/5) and hard arithmetic
(20/20 → 17/20). `low` matched `on` exactly on the hard tier while using about
4x fewer completion tokens and answering about 4x faster.

Treat the `on`/`low` tie as a tie, not as evidence `low` is better: there are no
confidence intervals yet, and 46 hard items cannot resolve a one- or two-item
difference. This table replaces the earlier 45-item Super run. It does not
estimate that run.

This recorded model result predates the evidence-resolution benchmark. It should
not be cited as a measurement of conflicting or outdated evidence behavior.

This path is **evaluation only**. It reads `NVIDIA_EVAL_API_KEY` / `NVIDIA_EVAL_CHAT_MODEL`, which the Worker never reads, so an eval model can never be served by `/reason`. Per-variant results land in `src/evals/results/model-<model>-thinking-<mode>.json`.

### Capability contract

`pnpm run contract` applies one small contract to the configurations already recorded in the comparison files. It does not call a provider, deploy a model, or change routing. A configuration is `QUALIFIED` only when every requirement passes. A measurement that was not recorded fails that requirement, so two runs on different datasets are not treated as the same score.

| Requirement     | Rule                                                            |
| --------------- | --------------------------------------------------------------- |
| Hard-tier score | `tierScores.hard.score` at least 0.90                           |
| Latency         | p50 at most 5000ms, and only when concurrency was recorded as 3 |
| Tool selection  | hard-tier tool-selection score at least 0.80                    |
| No regression   | hard-tier score drops by at most 0.05 from Super reasoning-on   |

Both committed runs now use the same 46-item hard tier, including `trap-h4`, with 3 runs and concurrency 3. The thresholds were not changed after the Super rerun.

Super reasoning-low is `QUALIFIED`. Super reasoning-on is `NOT QUALIFIED` because its measured p50 is 6746ms, above 5000ms. Its hard-tier score is 44/46, tool selection is 0.90, and it is the regression baseline, so those three requirements pass. Super reasoning-off is `NOT QUALIFIED` because its hard-tier score is 39/46 (0.848), below 0.90, and the drop from reasoning-on is larger than 0.05. All three rows are `basis: "measured"`.

Lightning (`gitSha` `6ff90e47`) is also `basis: "measured"`. Reasoning-on is 44/46 with p50 6894ms, and reasoning-low is 43/46 with p50 6695ms. Both clear 0.90, tool selection, and the regression limit, and both are `NOT QUALIFIED` on latency. Reasoning-off is 26/46 and is `NOT QUALIFIED` on that recorded hard-tier score.

The full pass/fail record is [`src/evals/results/capability-contract-mvp.json`](src/evals/results/capability-contract-mvp.json). [`tests/unit/capabilityContract.test.ts`](tests/unit/capabilityContract.test.ts) fails if that file drifts from the evaluator.

### Scope and known limitations

State these before citing any number from this repo:

- **Read the hard tier, not the blended score.** The core tier is saturated for strong models, so `itemScore` hides whether a configuration change mattered. `tierScores.hard` is the number that separates variants.
- **Retrieval is saturated on the hard tier.** Nemotron 3 Super scores 5/5 on hard retrieval in every reasoning mode. Hard tool selection is 9/10 with reasoning on and low, and 10/10 with reasoning off. Arithmetic, the logic puzzles, and abstention are where the reasoning setting shows up.
- **Datasets are still small** — 85 items across five benchmarks, 46 of them hard. Enough to separate reasoning-off from reasoning-on, not enough to rank two close configurations.
- **No confidence intervals yet.** Differences are reported without significance testing, so treat close scores as ties.
- **Evidence-resolution has fixtures before model measurements.** The committed offline examples test the grader and policy assumptions; no committed model benchmark result includes that benchmark yet.
- **Latency is shared-endpoint latency**, not a dedicated deployment, and is only comparable between variants recorded at the same concurrency.
- **Cost metrics are the reliable ones.** Completion-token counts and latency percentiles are measured over hundreds of requests; small accuracy deltas are not.
- **Single vendor so far.** Committed model results are all NVIDIA variants; cross-vendor baselines are not yet recorded.

Nothing here is evidence of general intelligence, and the project does not train models.

---

## Reproducing the published results

Everything below runs from a public clone. It needs no Helloblue account, no Cloudflare account, and no production configuration; `wrangler.production.toml` is only for deploying your own instance.

**Offline benchmarks (exact).** Deterministic, so a clean checkout reproduces the committed numbers exactly:

```bash
git clone https://github.com/HelloblueAI/bleujs-reasoning-lab.git
cd bleujs-reasoning-lab
pnpm install --frozen-lockfile
pnpm run eval
git diff src/evals/results/latest.json   # only gitSha, timestamps, and durationMs change
pnpm run check                           # the full test gate
```

**Model-in-the-loop (statistical).** Needs an API key for NVIDIA's hosted model API ([build.nvidia.com](https://build.nvidia.com)); the defaults for model, temperature, top-p, token budget, and timeout match the committed run.

```bash
cp .dev.vars.example .dev.vars   # set NVIDIA_EVAL_API_KEY
pnpm run eval:model -- --smoke   # 1 item per benchmark, to check the key works
pnpm run eval:model -- --thinking all --runs 3 --concurrency 3
```

The committed run took about 32 minutes for all three variants. Decoding is sampled, so expect scores close to the published ones rather than identical: compare the hard-tier scores and completion-token totals, and treat one- or two-item differences as noise. Latency depends on load on NVIDIA's shared endpoint and will not match exactly.

**Provenance of the committed files:**

- The current Nemotron 3 Super files are a rerun at `gitSha` `c8d84957`: 46 hard items, including `trap-h4`, 3 runs, concurrency 3. They replace the earlier Super files.
- Those earlier Super files recorded `gitSha` `519a226a`, but they were produced with the tiered datasets that were committed next, in `97fc486c`, and they had 45 hard items because `trap-h4` did not exist yet. Do not reproduce that replaced run from `519a226a`, which has only the original 39 items. Runs recorded from now on append `-dirty` to the SHA when the working tree had uncommitted changes.
- The Nemotron 3.5 Lightning files are the rerun at `gitSha` `6ff90e47`, on the same 46-item hard tier and the same concurrency, runs, temperature, top-p, token budget, and timeout. No dataset or grader file changed between `6ff90e47` and `c8d84957`. The two runs were not collected in the same session, so latency is still shared-endpoint latency.

---

## Development

| Script                        | Purpose                                                                                             |
| ----------------------------- | --------------------------------------------------------------------------------------------------- |
| `pnpm run worker:dev`         | Wrangler dev server for the Worker                                                                  |
| `pnpm run eval`               | Offline benchmarks over fixed datasets (CLI)                                                        |
| `pnpm run eval:model`         | Model-in-the-loop benchmarks (needs `NVIDIA_EVAL_API_KEY`)                                          |
| `pnpm run contract`           | Qualify recorded configurations against the MVP contract                                            |
| `pnpm run test:unit`          | Unit tests (Vitest)                                                                                 |
| `pnpm run test:eval`          | Benchmark tests (Vitest)                                                                            |
| `pnpm run lint` / `format`    | ESLint / Prettier                                                                                   |
| `pnpm run type-check`         | TypeScript, no emit                                                                                 |
| `pnpm run check`              | All of the above in one command                                                                     |
| `pnpm run deploy:worker:prod` | Deploy using your `wrangler.production.toml` (see [`wrangler.example.toml`](wrangler.example.toml)) |

See [docs/LAB_PLAN.md](docs/LAB_PLAN.md) for the measurable roadmap.

---

## Contributors

People outside this repository whose pull requests have been merged:

| Contributor                                             | What landed                                                                                                                                                                                            |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Saubhagya Chopra](https://github.com/saubhagya-chopra) | Nine arithmetic items ([#46](https://github.com/HelloblueAI/bleujs-reasoning-lab/pull/46)) and the largest-planet retrieval query ([#54](https://github.com/HelloblueAI/bleujs-reasoning-lab/pull/54)) |
| [Kartavya Dikshit](https://github.com/KartavyaDikshit)  | The first held-out logic puzzle ([#9](https://github.com/HelloblueAI/bleujs-reasoning-lab/issues/9))                                                                                                   |
| [knownshah](https://github.com/knownshah)               | The hard tool-selection trap ([#73](https://github.com/HelloblueAI/bleujs-reasoning-lab/pull/73))                                                                                                      |
| [Avadh Kalathiya](https://github.com/AvadhKalathiya)    | The routing fixture where OpenAI is the provider that succeeds ([#89](https://github.com/HelloblueAI/bleujs-reasoning-lab/pull/89))                                                                    |

Maintainer and dependency-bot commits are not listed. New outside contributions are added here when they merge; see [CONTRIBUTING.md](CONTRIBUTING.md#recognition).

---

## Contributing

1. Read [CONTRIBUTING.md](CONTRIBUTING.md) and pick an [open good first issue](https://github.com/HelloblueAI/bleujs-reasoning-lab/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) or a [help wanted](https://github.com/HelloblueAI/bleujs-reasoning-lab/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) issue.
2. Run `pnpm run check` before opening a PR.
3. CI runs the same checks on every pull request ([`.github/workflows/lab-ci.yml`](.github/workflows/lab-ci.yml)).

Please follow our [Code of Conduct](CODE_OF_CONDUCT.md). For help see [SUPPORT.md](SUPPORT.md); report vulnerabilities per [SECURITY.md](SECURITY.md) rather than public issues. You do not need Cloudflare access to contribute.

---

<div align="center">

[![Live](https://img.shields.io/badge/Live-BleuJS%20Reasoning-brightgreen?style=for-the-badge)](https://agi.bleujs.org)

</div>
