# Changelog

## v0.2.0 — Seven experiments and a model test

New experiments:

- M3 `failure-semantics`: sorts failures of different services into the same
  three classes: nothing happened, unclear, or recorded as done. It ignores each
  service's own error name and uses two facts: did the action take effect, and
  was it recorded as done? Both must be known and correct. An optional crash
  test covers LangGraph and Microsoft Agent Framework.
- M4 `ambiguous-completion`: an operation that is retried with the same number
  takes effect at most once in total, as long as the record of that number is
  kept.
- M5 `operation-provenance`: the few fields a log needs to show afterwards that
  something was retried.
- M6 `concurrent-promotion`: of two competing changes based on the same version
  of an entry, at most one is accepted, if the version is checked and the change
  is saved in a single step.
- M7 `durable-dispatch`: a decision and the order to act on it are saved
  together, so a crash does not lose the order. Something still has to pick it
  up after a restart. It may then be sent twice, which the M4 rule catches.

Also new:

- A model test: one small AI model paid a made-up invoice twice in 49 of 50 runs
  when it had no reference number and the first payment had gone through but its
  confirmation was lost.
- All seven experiments also run on Windows, and CI checks this.

Still an early (alpha) version without a stable API or a PyPI package. It does
not show exactly-once execution, agreement between several machines, one change
that spans several databases, or that an action happens within a certain time.

## v0.1.0 — Evidence & Evaluation

The first public reference boundary of AI Systems Engineering.

This release contains two independently executable experiments:

- M1 `evidence-contracts`
  Demonstrates that valid evidence identity is not sufficient for provenance
  compatibility.
- M2 `evaluation-oracle-integrity`
  Demonstrates that valid citations are not sufficient for claim support.
  Under the explicit atomic support model, every represented requirement must
  be supported before a passing verdict.

Demonstrated guarantees are intentionally narrow and executable.

This release does not establish:

- arbitrary natural-language entailment;
- factual truth of source material;
- retrieval quality or completeness;
- evidence authenticity;
- general LLM-as-judge reliability;
- production-ready provenance or evaluation infrastructure;
- a stable public library API;
- M3–M7 reliability, concurrency, or dispatch properties.

M3–M7 remain planned.

This is an Alpha reference boundary and is not published to PyPI.
