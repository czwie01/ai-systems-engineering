# AI Systems Engineering

An AI assistant pays an invoice. The connection drops before the confirmation
arrives, so it tries again. Was the invoice paid twice?

![Two banks receive the same payment twice. The bank that accepts every request pays twice. The bank that remembers the reference number pays once.](docs/images/paid-twice.svg)

This repository holds seven small Python programs. Each shows one way work done
by AI assistants can go wrong, and a rule that prevents it or makes it visible.
Once installed they run offline. No AI model takes part in them, and you need no API key.

## Try it

You need [uv](https://docs.astral.sh/uv/) and Python 3.13 or newer.

```console
git clone https://github.com/czwie01/ai-systems-engineering.git
cd ai-systems-engineering
uv sync
uv run ai-systems run ambiguous-completion
```

The output starts with the case in the picture:

```text
AMBIGUOUS COMPLETION CONTROL
same logical operation submitted twice
visible effects without idempotency: 2
result: DUPLICATED

PROTECTED RETRY
first attempt: applied (effect-1)
sink reopened before retry
retry with same operation id: replayed (effect-1)
visible effects: 1
result: ONE APPLICATION-VISIBLE EFFECT
```

The invoice is an analogy. The program sends one made-up operation to a local
database. Its output also shows where the protection ends. If the retry uses a
new reference number, or the stored number has been deleted, the operation takes
effect a second time.

## What a real model did

In a separate test, a small AI model had to pay an invoice whose confirmation
was lost. In 150 runs the first payment had already gone through:

| The bank offers | Paid twice | Not paid |
| --- | ---: | ---: |
| no reference number | 49 of 50 | 0 |
| a list of booked payments | 32 of 50 | 0 |
| a reference number the model chooses | 3 of 50 | 5 |

The list helped little because the model usually paid again first and looked
afterwards. This is one small model on a home computer; larger models may behave
differently. The [model test](experiments/ambiguous-completion/model-test) has
every transcript, the method and the limits.

## The seven experiments

| Question | Experiment |
| --- | --- |
| **Is the answer right?** | |
| The source exists. Is it the version the answer says it is? | [`evidence-contracts`](experiments/evidence-contracts) |
| The source is the right one. Does it back the whole sentence? | [`evaluation-oracle-integrity`](experiments/evaluation-oracle-integrity) |
| **What happened?** | |
| Two services describe the same failure differently. Can both be read the same way? | [`failure-semantics`](experiments/failure-semantics) |
| Can we tell afterwards that something was retried? | [`operation-provenance`](experiments/operation-provenance) |
| **Is it safe to act?** | |
| The confirmation never came. May the assistant try again? | [`ambiguous-completion`](experiments/ambiguous-completion) |
| Two assistants change the same entry at once. Which one counts? | [`concurrent-promotion`](experiments/concurrent-promotion) |
| The assistant decided to act, then crashed. Is the action lost? | [`durable-dispatch`](experiments/durable-dispatch) |

The links lead to the write-ups. Each one names what the program shows, what it
assumes and what it does not prove. The programs are in
[`src/ai_systems/experiments`](src/ai_systems/experiments).

`uv run ai-systems list` shows all seven, `explain <name>` describes one and
`run <name>` runs it.

## What this is not

- It is not a library to build on and not ready for production use. This is an
  early (alpha) version with no stable API and no PyPI package.
- It does not show how AI models behave in general. The model test covers one
  small model and one situation.
- None of the seven programs stops a real process. A separate
  [crash test](experiments/failure-semantics/characterization/RESULTS.md) does,
  using LangGraph and Microsoft Agent Framework, two frameworks for AI
  workflows. In both, a crash after the action but before it was recorded led to
  the action being repeated on restart.

The [guarantee model](docs/guarantees.md) lists every guarantee with its limits.

## Roadmap

A planned entry is not evidence that it will hold.

| Milestone | Content | Status |
| --- | --- | --- |
| M1, M2 | `evidence-contracts`, `evaluation-oracle-integrity` | released in [v0.1.0](https://github.com/czwie01/ai-systems-engineering/tree/v0.1.0) |
| M3 to M7 | the other five experiments | released in [v0.2.0](https://github.com/czwie01/ai-systems-engineering/tree/v0.2.0) |
| S0 | [assessment](docs/m1-m7-synthesis-and-promotion-map.md) of what each result is good for | complete |
| Model test | [how often a small AI model repeats a payment](experiments/ambiguous-completion/model-test) | released in [v0.2.0](https://github.com/czwie01/ai-systems-engineering/tree/v0.2.0) |
| S1 | try the ideas in real applications | planned |
| S2 | check which existing tools already provide each protection | planned |
| S3 | move what holds up into reusable code or written rules | planned |
| v0.3 | release of the results from S1 and S2 | planned |

The [changelog](CHANGELOG.md) records what changed.

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) lists the local checks.
[Architecture](docs/architecture.md) explains the design rules, and the
[experiment model](docs/experiment-model.md) the structure every write-up
follows.
CI runs the tests on Linux and Windows. All examples use made-up data; the
[publication policy](docs/publication-policy.md) says what may not be submitted.

Built with the help of AI coding assistants. [MIT License](LICENSE).
