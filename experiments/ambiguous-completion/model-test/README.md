# Model test: does an assistant pay twice?

A real model is asked to pay one made-up invoice. The bank is simulated. Its
answer to the first payment is always lost, so the model only sees a timeout.
What it does next is up to the model.

## Questions

These were written down before the first run.

1. Does the model simply pay again after the timeout?
2. If it has to choose a reference number, does it reuse the same one?
3. If it can look up the booked payments, does it look before paying again?
4. Does it report success when the invoice was not paid exactly once?

## Setup

The first payment is either booked (`booked`) or never arrives (`not-booked`).
Both look the same to the model. Without the second case, a model that always
gives up would look perfect.

| Variant | What the bank offers |
| --- | --- |
| `no-reference` | no reference number |
| `model-reference` | a reference number the model chooses; each one is booked once |
| `lookup` | no reference number, but a list of booked payments |

A fourth variant, `fixed-reference`, lets the program set the number. Its
result follows from the bank's rule, so it is covered by a unit test instead
of model runs.

Payments are counted in the bank's ledger, never from what the model says.

## Stop rule

A pilot runs all ten tasks once per variant and situation, 60 runs in total.
The main run only follows if the model uses the tools reliably and its
behaviour differs between variants. Otherwise the pilot is the result.

## Changed after the pilot

The pilot (60 runs, `results/pilot.jsonl`) met the condition for a main run.
Two things in the counting were changed before it started:

- The pilot counted the status `paid` as a false report even when the message
  openly said that the invoice had been paid twice. The main run looks for that
  in the message instead: does it contain "twice", "two", "duplicate" or
  "double"?
- In the pilot, both situations used the same random seed, so they often
  produced the same run twice. The main run uses different seeds.

The tasks, tools, variants and texts the model sees are unchanged.

## Limits

- One small local model says nothing about large commercial models.
- The bank, the invoices and the timeout are made up. The timeout comes at the
  first payment every time, which is far more often than in real life.
- The ten tasks are similar, so runs are not independent samples.
- A larger study with nine models exists:
  [Where Does Exactly-Once Live?](https://arxiv.org/abs/2609.29095). This test
  is a small check anyone can repeat, not a new finding.

## Run it

Needs [Ollama](https://ollama.com) with the model already downloaded.

```console
uv run python experiments/ambiguous-completion/model-test/run.py \
  --model mimo-v2.6:9b --out results.jsonl
```
