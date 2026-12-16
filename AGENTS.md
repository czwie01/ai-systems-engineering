# Working on the experiments

Follow the [project scope](README.md). Keep examples reproducible with
synthetic inputs. Separate observations, assumptions and unresolved outcomes.
When an operation might already have succeeded, check its recorded effects
before deciding whether a retry is safe.

Choose the experiment and counterexample affected by the change. Use
`uv sync --locked --all-groups` and `uv run pytest` for the Python suite.
The [CI workflow](.github/workflows/ci.yml) lists supported Python versions,
static checks and CLI smoke tests. Keep live provider credentials and private
traces out of examples, fixtures and test output.
