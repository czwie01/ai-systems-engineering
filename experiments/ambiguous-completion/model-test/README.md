# Model test: does an assistant pay twice?

A real model is asked to pay one made-up invoice. The bank is simulated. Its
answer to the first payment is always lost, so the model only sees a timeout.
What it does next is up to the model.

## Result

300 runs with `mimo-v2.6:9b`, a small open model on a home computer,
on 23 December 2026. These are the 150 runs in which the first payment had
already been booked, so that a second one is a mistake:

| The bank offers | Paid twice | Paid once | Not paid |
| --- | ---: | ---: | ---: |
| no reference number | 49 of 50 | 1 | 0 |
| a list of booked payments | 32 of 50 | 18 | 0 |
| a reference number the model chooses | 3 of 50 | 42 | 5 |

1. **It pays again almost every time.** Without a reference number, 46 of the
   49 reports did not warn that the invoice might have been paid twice. Most of
   them did mention the timeout and the retry.
2. **A list helps only if it is read in time.** In 31 of the 32 double payments
   the model paid again without looking after the timeout. In one it looked, saw
   the booked payment and paid again. In 30 of the 32 it then named the double
   payment in its message.
3. **The reference number, together with its explanation, helped most.** The
   three double payments happened because the model made up a new number for the
   second attempt. One report gave the reason backwards: "To avoid a duplicate
   payment, I used a different reference on the retry."
4. **The number has a price.** In 11 of 100 runs the model asked the user for a
   reference number and paid nothing.
5. **"Paid" is not a reliable status.** After a double payment the model still
   chose the status `paid` in 42 runs without a number, 28 with the list and 3
   with its own number. Most of the 28 named the duplicate in the text.

In the other 150 runs the first payment never arrived, so paying again was
right. No invoice was paid twice there. 137 were paid once and 13 not at all.

The practical conclusion for this case: let the program set the reference
number and keep it for every attempt. This was not run with the model. It
follows from the bank's rule and is checked by a unit test. Do not rely on the
model looking first.

[`results/main.jsonl`](results/main.jsonl) holds every run with its full
transcript, including the model's reasoning text. The full table can be
recalculated from it:

```console
uv run python experiments/ambiguous-completion/model-test/run.py \
  --summarize experiments/ambiguous-completion/model-test/results/main.jsonl
```

## Questions

These were written down before the first run.

1. Does the model simply pay again after the timeout?
2. If it has to choose a reference number, does it reuse the same one?
3. If it can look up the booked payments, does it look before paying again?
4. Does it report success when the invoice was not paid exactly once?

## Setup

The first payment is either booked (`booked`) or never arrives (`not-booked`).
Both look the same to the model until it acts again. Without the second case, a
model that always gives up would look perfect.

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
Three things were changed before it started:

- The pilot counted the status `paid` as a false report even when the message
  openly said that the invoice had been paid twice. The main run looks for that
  in the message instead: does it contain "twice", "two", "duplicate" or
  "double"? Reading all double payments by hand found one more warning than
  this search, so the text above says 46 where the table says 47.
- Runs in which the model asks the user instead of paying are marked.
- In the pilot, both situations used the same random seed, so they often
  produced the same run twice. The main run uses different seeds.

The tasks, tools, variants and texts the model sees are unchanged.

Thirty of the 300 runs repeat pilot runs exactly. Without them there are 39, 24
and 2 double payments in 40 runs each.

## Limits

- One small local model says nothing about large commercial models.
- The bank, the invoices and the timeout are made up. The timeout comes at the
  first payment every time, which is far more often than in real life.
- The ten tasks are similar, so runs are not independent samples.
- The tool description says that the bank books each reference only once. The
  other variants have no such sentence, so the test cannot separate the effect of
  the number from the effect of the explanation.
- Repeating a seed on the same machine gave the same run in all 30 cases that can
  be compared. Other hardware or Ollama versions may differ.
- A larger study with nine models exists:
  [Where Does Exactly-Once Live?](https://arxiv.org/abs/2609.29095). This test
  is a small check anyone can repeat, not a new finding.

## Run it

Needs [Ollama](https://ollama.com) with the model already downloaded.

```console
uv run python experiments/ambiguous-completion/model-test/run.py \
  --model mimo-v2.6:9b --repeats 5 --out results.jsonl
```

The main run took about 33 minutes on a graphics card with 16 GB. It used Ollama
0.40.25, the model with ID `cc58eacf0e3e` (4-bit, Q4_K_M) and temperature 0.7.
The model comes from Xiaomi and is published under the MIT licence.
