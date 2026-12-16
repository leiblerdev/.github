<!-- Add TravelAgg-Bench (leibler/travelagg-bench, preview, 75 tasks) the day it is published, not before.
     Draft of the Hugging Face org card (Space leibler/README). Live version: huggingface.co/leibler.
     Numbers for retail and airline are copied from the live card (build-20260924).
     Publish by copying it to the Space leibler/README. -->

# Leibler

Environments for evaluating and training tool-using agents, rebuilt from real agent traces. Every task is graded
in code on what the agent changed in the world, not on how it talked.

## Environments

| Environment | What the agent does | Tasks | Status |
| --- | --- | --- | --- |
| [leibler/security-analysis](https://huggingface.co/datasets/leibler/security-analysis) | Real-world server security auditing across 7 languages (code inspection, safe runtime probing, 2,688 trajectories) | 112 | release |
| [leibler/travel-agency](https://huggingface.co/datasets/leibler/travel-agency) | Multi-vendor travel customer support from real public complaints | 65 | release |
| [leibler/retail](https://huggingface.co/datasets/leibler/retail) | Retail customer support (orders, returns, exchanges) | 223 | release |
| [leibler/airline](https://huggingface.co/datasets/leibler/airline) | Airline customer support (bookings, changes, cancellations) | 130 | release |

Security Analysis tests autonomous agents on real-world server security audits inside offline Docker containers, graded deterministically in code with zero LLM judge. Travel Agency tests multi-vendor customer support on real public complaints. Retail and airline are rebuilt from the public [tau2-bench](https://github.com/sierra-research/tau2-bench) recordings
(MIT). Every task replays its original recording in the rebuilt world before it is released.

## Use it

```bash
git clone https://github.com/leiblerdev/kullback.git && cd kullback && uv sync
uv run kullback fetch leibler/retail --out env-retail
ls env-retail/tasks                       # pick a task id
uv run kullback run --workdir env-retail --task <task id> --model provider/model
uv run kullback verdict --workdir env-retail --judge-model provider/model
```

Live model calls need `HARNESS_ALLOW_MODEL_REQUESTS=1` and the provider's API key. Without `--judge-model`, items
only a judge can check stay unjudged and the run gets no score. Most environments also ship as
[Harbor](https://github.com/laude-institute/harbor) tasks in their `harbor/` folder.

## Words we use

- **Environment:** a simulated world (database, tools, rules) an agent acts in.
- **Task:** one goal the agent is asked to reach there.
- **Run:** one attempt at a task, recorded step by step.
- **Verifier:** the code check that decides, from the end state, whether a run succeeded.
- **Trusted:** a task whose verifier passed every quality check. The dataset card for each environment gives its count.

## Known issues

Some tasks can be wrong: a verifier can check the wrong thing, or a task can be impossible to finish. Read one
task's result with care and treat the set as a whole as the eval. Report a bad task in that dataset's Community tab.

## Links

[Kullback](https://github.com/leiblerdev/kullback) (the open-source harness, Apache-2.0) ·
[leibler.dev](https://leibler.dev)
