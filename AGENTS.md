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

## Review and handoff

Let the native session plan, group commits and choose extra tests. Keep required
checks. Use the existing PR for a handoff, with the published head, evidence and
next action. Confirm the previous writer has stopped before taking over.

For a wording fix, inspect references. For a bounded experiment change, check
the result and a counterexample. Have a separate reviewer check the current
diff for changes to measurement integrity or data isolation. Obtain the
maintainer's decision before changing privacy boundaries or publishing claims.

Keep both required Python jobs. Only an authorized maintainer or delegate
may integrate. Verify the reviewed head, destination, findings and checks
before merging, then confirm the commit on the target before any retry.
