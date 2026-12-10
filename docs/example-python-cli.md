# Example: a cited Python CLI map

This small fixture shows what belongs in the working guide, what belongs in a flow map, and what to mark unknown. The output excerpts are illustrative.

## Fixture

Create `app.py`:

```python
import sys


def format_total(items):
    return str(sum(items))


if __name__ == "__main__":
    print(format_total([int(value) for value in sys.argv[1:]]))
```

From the fixture root, run `python3 app.py 2 3`. It should print `5`. Install Context Builder in this repo, open it in your coding agent, and ask `/build-context` to map the CLI path and verify one command.

## Example AGENTS.md excerpt

> Start at `app.py` for CLI changes. Smoke check: `python3 app.py 2 3` prints `5` (record this as verified after running it). Read `.context/maps/flows/cli.md` for the argument-to-output path.

## Example flow map excerpt

| Step | Evidence |
| --- | --- |
| Parse command-line arguments as integers. | `app.py`, `__main__` block, line 9 |
| Sum the integers and return their string representation. | `app.py`, `format_total`, lines 4–5 |
| Print the formatted total. | `app.py`, `__main__` block, line 9 |

## Example unknown

**Deployment target:** `(unknown)`. This fixture contains a Python entry point and provides no deployment configuration or owner attestation. Record that gap in `.context/UNKNOWN.md`.
