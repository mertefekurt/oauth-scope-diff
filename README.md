# oauth-scope-diff

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check oauth-scope-diff`. This repository is archived.

Detect OAuth scope creep in app manifest changes.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `admin-scope` | high | Administrative scope requested | Require security review and explicit business justification |
| `write-scope` | medium | Write scope requested | Confirm least privilege and limit the token audience |
| `offline-access` | low | Long-lived access requested | Document refresh-token storage and rotation controls |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/oauth-scope-diff.git
cd oauth-scope-diff
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
added scope admin:write offline_access users:read billing:write
```

```bash
oauth-scope-diff examples/sample.txt
```

```text
# oauth-scope-diff report

- risk level: **high**
- score: `9`
- records scanned: `1`

## Findings

- **high** `admin-scope` in `line:1`: administrative scope requested
  - next: Require security review and explicit business justification.
- **medium** `write-scope` in `line:1`: write scope requested
  - next: Confirm least privilege and limit the token audience.
- **low** `offline-access` in `line:1`: long-lived access requested
  - next: Document refresh-token storage and rotation controls.
```

A record that passes every check looks like this:

```text
added scope profile:read email:read
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/oauth_scope_diff/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
