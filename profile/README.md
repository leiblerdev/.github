# Leibler

Our mission is to make post-training accessible to everyone.

**[Kullback](https://github.com/leiblerdev/kullback)** (Apache-2.0) turns the traces your agent already produced into
an executable copy of the world it works in: the data it touched, one function per tool, your rules compiled into
checks, a simulated user, and a verifier per task that grades what changed in the world, not how the model talked.
Before anything is released, every task replays its original recording in the rebuilt world.

```bash
git clone https://github.com/leiblerdev/kullback.git && cd kullback && uv sync
uv run kullback fetch leibler/retail --out env-retail
```

With an environment you can run any model on your own tasks, send each task to the cheapest model that clears it,
and post-train a smaller model on it.

## Environments on Hugging Face

| Environment | Tasks | Status |
| --- | --- | --- |
| [leibler/security-analysis](https://huggingface.co/datasets/leibler/security-analysis) | 112 | release |
| [leibler/travel-agency](https://huggingface.co/datasets/leibler/travel-agency) | 65 | release |
| [leibler/retail](https://huggingface.co/datasets/leibler/retail) | 223 | release |
| [leibler/airline](https://huggingface.co/datasets/leibler/airline) | 130 | release |

## Why

Frontier labs post-train their models in environments they build in house. Everyone else runs a general model and
pays for it, often on tasks where a smaller model trained on the right data would do as well. The training
recipes are public. What's missing is the environment.

The claim we're working to earn, and haven't made yet: a 2B parameter model post-trained in an environment Kullback
built performs well on the real tasks. We'll publish the numbers either way.

[leibler.dev](https://leibler.dev) · [Hugging Face](https://huggingface.co/leibler) ·
[Contributing](https://github.com/leiblerdev/kullback/blob/main/CONTRIBUTING.md)
