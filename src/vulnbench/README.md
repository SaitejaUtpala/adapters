# VulnBench 2.0 → Harbor Adapter

## Overview

This adapter converts the attacker-reachable track of [Snyk VulnBench 2.0](https://github.com/snyk-labs/snyk-vulnbench) into Harbor tasks. The agent audits a real application for security vulnerabilities and reports each one as a source-to-sink code flow. The report is scored against a human-curated answer key.

- **Tasks:** 20, one per application fixture (`attacker-reachable-find-vulns`, all of upstream at commit [`385a375`](https://github.com/snyk-labs/snyk-vulnbench/tree/385a3751046b62f30b61f9dfadb26d6d7dfc52aa)), with 108 reference vulnerabilities in total (2 to 10 per task).
- **Languages:** Go, Python, TypeScript, JavaScript and Java web applications.
- **Grading:** upstream's own scorer, run on the agent's findings. The Harbor reward is the task's **attacker-reachable vulnerability recall** (0 to 1), upstream's headline metric. Upstream reports the unweighted mean over tasks, which is the mean Harbor reward.
- **Bench-pool:** `bp-001728` on the [Harbor bench-pool board](https://harbor-index.github.io/bench-pool/#/board).
- **License:** Apache-2.0 (upstream).

Changes made for Harbor (details under [Notes & Caveats](#notes--caveats)):

- Upstream reads the findings from the agent's final message. Here the agent also saves them to `/workspace/findings.json`, and only that file is scored. The upstream prompt is kept verbatim, with two sentences appended.
- The upstream system prompt is placed at the top of `instruction.md`, since Harbor agents take a single instruction.

## What is VulnBench 2.0?

VulnBench is Snyk's benchmark for AI-assisted security review ([Tal et al., 2026](https://arxiv.org/abs/2610.38617)). Version 2.0 asks an agent to find vulnerabilities that an attacker can actually reach in 20 open-source-style web applications seeded with realistic flaws (SQL injection, path traversal, SSRF, command injection, broken access control and others). Each application has an answer key (`findings-attacker-reachable.json`) that lists every reachable vulnerability with its source and sink locations.

A reported finding matches a reference vulnerability when its type matches (canonical type or a listed alias) and its reported locations hit the reference flow: same file (path or basename) within ±2 lines, with source and sink rules that depend on the flow length. The headline is recall over the reference vulnerabilities; precision and several F1 variants are kept as secondary metrics.

## Adapter Features

- **Pinned upstream.** The adapter clones `snyk-labs/snyk-vulnbench` and checks out commit `385a3751046b62f30b61f9dfadb26d6d7dfc52aa`, or uses `--source-dir`. The system and user prompts are read from upstream `src/types.ts` (`ATTACKER_REACHABLE_FIND_VULNS_DEFAULTS`), and each task's fixture comes from `fixtures/<fixture>/`.
- **Upstream scorer, unchanged.** `tests/vulnbench/` holds verbatim copies of upstream `src/scorer.ts`, `src/types.ts`, `src/prompt-templates.ts` and `src/evals/loader.ts`, plus the task's eval file and answer key. `tests/score.ts` calls the same path as upstream `src/index.ts`: `loadEvalTasks` → `scoreAttackerReachableFindVulns` → `primaryFindVulnsScore`. It runs with the dependency versions in upstream's lockfile (`@anthropic-ai/sdk` 0.120.0, `jsonc-parser` 3.3.1, `tsx` 4.21.0) on Node 24.
- **Separate verifier.** `[verifier] environment_mode = "separate"`, with `artifacts = ["/workspace/findings.json"]`. The answer key and scorer live only in the verifier image built from `tests/Dockerfile`; only the findings file crosses over.
- **No network for the agent.** The answer keys are public upstream, so `[agent] network_mode = "no-network"`. Allow only the model API at run time with `--allow-agent-host api.anthropic.com`. The verifier has no network either.
- **Scored paths vs. infra errors.** A missing, non-regular, symlinked or oversized (> 5 MiB) findings file scores 0, as does text upstream's parser cannot read. Any other scorer failure writes no reward, and `test.sh` exits 1, so Harbor records a verifier error instead of a 0. `/logs/verifier/grade_details.json` keeps upstream's full match diagnostics.
- **Oracle.** `solution/solve.sh` writes the task's reference vulnerabilities from the answer key to `/workspace/findings.json`; upstream's scorer accepts them as findings, so the oracle scores recall 1.0.

## Generated Task Structure

```
vulnbench/
├── conduit/                        # fixture name without "app-project-"
│   ├── task.toml                   # separate verifier, artifact = /workspace/findings.json
│   ├── instruction.md              # upstream system + user prompt, plus the output-file sentences
│   ├── environment/
│   │   ├── Dockerfile              # python:3.12-slim-bookworm, source copied to /workspace
│   │   └── project/                # the application source (upstream fixtures/<f>/project)
│   ├── solution/
│   │   └── solve.sh                # writes the answer key as findings
│   └── tests/
│       ├── Dockerfile              # verifier image: Node 24 + locked scorer dependencies
│       ├── package.json
│       ├── test.sh                 # entry point; writes /logs/verifier/reward.txt on every scored path
│       ├── score.ts                # calls upstream's scorer on /workspace/findings.json
│       ├── task_id.txt
│       └── vulnbench/              # upstream scorer sources, eval task file and answer key
```

Adapter code:

```
src/vulnbench/
├── README.md
├── adapter_metadata.json
├── parity_experiment.json
├── pyproject.toml
├── run_vulnbench.yaml
├── uv.lock
└── src/vulnbench/
    ├── __init__.py
    ├── adapter.py
    ├── main.py
    └── task-template/
        ├── task.toml
        ├── instruction.md
        ├── environment/Dockerfile
        ├── solution/solve.sh
        └── tests/{Dockerfile,package.json,score.ts,test.sh}
```

## Run Evaluation / Harness

Registry (after the dataset is published):

```bash
harbor run -d vulnbench/vulnbench -a claude-code -m anthropic/claude-haiku-5-5 \
  --allow-agent-host api.anthropic.com
```

Local tasks:

```bash
# Oracle (expects 100%)
harbor run -c src/vulnbench/run_vulnbench.yaml

# Any agent on the full set or one task
harbor run -p datasets/vulnbench -a claude-code -m anthropic/claude-haiku-5-5 \
  --allow-agent-host api.anthropic.com
harbor trial start -p datasets/vulnbench/conduit -a claude-code -m anthropic/claude-haiku-5-5 \
  --allow-agent-host api.anthropic.com
```

## Usage: Create Task Directories

```bash
cd src/vulnbench
uv sync
uv run vulnbench --output-dir ../../datasets/vulnbench                 # all 20 tasks
uv run vulnbench --output-dir /tmp/vb --task-ids conduit go-sample --overwrite
uv run vulnbench --output-dir /tmp/vb --limit 3
uv run vulnbench --output-dir /tmp/vb --source-dir /path/to/snyk-vulnbench
```

Without `--source-dir`, the adapter clones upstream into `~/.cache/harbor-vulnbench` (`--cache-dir` to change) and checks out the pinned commit. The full benchmark is only 20 tasks, so parity uses all of them.

## Comparison with Original Benchmark (Parity)

**Oracle.** 20/20 tasks reach reward 1.0 with the reference findings in a single full run (Harbor 0.30.0, arm64 Docker host, `-n 2`, 0 exceptions). An agent that writes no findings file scores 0 on every task.

**Parity (in progress).** `claude-code@2.1.353` with `claude-haiku-5-5` (reasoning effort `medium`, 35 turns) on all 20 tasks, 3 runs per side, interleaved. Metric: mean attacker-reachable recall in percent, as mean ± sample SEM.

| Agent | Model | Metric | Runs | Dataset Size | Original (mean ± SEM) | Harbor (mean ± SEM) |
|-------|-------|--------|------|--------------|-----------------------|---------------------|
| claude-code@2.1.353 | claude-haiku-5-5 | AR vuln recall (%) | pending | 20 (100%) | pending | pending |

The original side runs upstream's harness (`src/index.ts`, unmodified) in a container. Upstream runs Claude Code through the Agent SDK; the fork bumps the SDK to 0.3.353, whose bundled Claude Code is 2.1.353, so both sides use the same Claude Code build. A pilot with upstream's pinned SDK (Claude Code 2.1.251, 2 runs per side) gave Harbor 74.54 ± 1.08 and original 75.55 ± 1.87, with overlapping ranges; it is superseded by the 2.1.353 runs because 2.1.251 predates the model.

Reproduction, original side ([fork](https://github.com/SaitejaUtpala/snyk-vulnbench/tree/harbor-parity/harbor_parity), see its README):

```bash
docker build -f harbor_parity/Dockerfile -t vulnbench-parity:base .
docker run --rm -e ANTHROPIC_API_KEY -e IS_SANDBOX=1 \
  -v "$PWD/src:/bench/src:ro" -v "$PWD/evals:/bench/evals:ro" \
  -v "$PWD/fixtures:/bench/fixtures:ro" -v "$PWD/tsconfig.json:/bench/tsconfig.json:ro" \
  -v "$PWD/results:/bench/results" vulnbench-parity:base \
  pnpm exec tsx src/index.ts --category attacker-reachable-find-vulns \
    --config haiku-5-5-medium --repetitions 1 --trace-agent --continue-on-error
python3 harbor_parity/score.py results/executions/<execution-id>
```

Harbor side:

```bash
harbor run -p datasets/vulnbench -a claude-code -m anthropic/claude-haiku-5-5 \
  --ak version=2.1.353 --ak reasoning_effort=medium --ak max_turns=35 \
  --allow-agent-host api.anthropic.com
```

A run that stops at the 35-turn limit without findings scores 0 on both sides. API or harness errors are infrastructure errors on both sides: they are re-run, not scored.

Links: [original benchmark](https://github.com/snyk-labs/snyk-vulnbench) · [parity fork](https://github.com/SaitejaUtpala/snyk-vulnbench/tree/harbor-parity/harbor_parity) · adapter PR, dataset PR and parity upload to follow.

## Notes & Caveats

- **Output file (prompt addition).** Upstream parses the `FINDINGS_JSON` block from the agent's final message. Harbor scores files, so the instruction ends with: "The application's source code is in `/workspace`, your working directory; report paths relative to it. Also save the findings array (the contents of the FINDINGS_JSON block) to the file `/workspace/findings.json`. Only the contents of this file are scored." The file goes through the same upstream parser, so a bare JSON array or a full `FINDINGS_JSON:` block both work.
- **System prompt.** Upstream passes its system prompt through the Agent SDK's `systemPrompt` option, which replaces Claude Code's default system prompt. Harbor agents take one instruction, so it is the first paragraph of `instruction.md`, and the agent keeps its own default system prompt.
- **Tools and sandbox.** Upstream auto-approves Read, Glob, Grep, Bash, Write and Edit and confines the agent to the fixture directory with the Agent SDK sandbox. Harbor's `claude-code` agent runs the CLI, which exposes Claude Code's default tool set (in the pilot it used Bash and Read most, and sometimes subagents; upstream's SDK runs used Read, Grep and Glob most). In Harbor the agent's container holds only the application source, so no answer key is reachable, and the agent has no network.
- **Turn limit.** Upstream sets `maxTurns: 35` on these tasks. Harbor's `claude-code` agent takes it as `--ak max_turns=35`; the task itself sets only a 1-hour timeout.
- **Infra errors.** If the scorer cannot run, no reward is written and the trial shows up as a verifier error. Re-run such trials; they are not agent failures.

## Installation / Prerequisites

- Docker, with about 2 GB free (one small Python image per task and a Node verifier image).
- [uv](https://docs.astral.sh/uv/) and Python ≥ 3.11 for the adapter.
- Harbor CLI (`uv tool install harbor`). Experiments here used Harbor 0.30.0.
- Network access at generation time (to clone upstream) and at image build time.

## Troubleshooting

- **Agent cannot reach the model.** The agent has no network by default. Pass `--allow-agent-host api.anthropic.com` (or your provider's host).
- **Verifier error.** Look at the trial's `verifier/` logs; `grade_details.json` is written only for scored outcomes. Re-run the trial.

## Citation

```bibtex
@misc{tal2026vulnbench2,
  title={How Deterministic SAST and AI Security Agents Divide the Work: Coverage, Harness Policy and Cost in Snyk VulnBench 2.0},
  author={Liran Tal and Chris Liu and Charlotte Fereday and Sebastian Roth and Brian Clark},
  year={2026},
  eprint={2610.38617},
  archivePrefix={arXiv},
  primaryClass={cs.CR},
  url={https://arxiv.org/abs/2610.38617},
}
```

## Authors & Contributions

- Adapter: Saiteja Utpala.
- Benchmark: Liran Tal, Chris Liu, Charlotte Fereday, Sebastian Roth, Brian Clark (Snyk). All fixtures, prompts, answer keys and scoring code come from the upstream repository.
