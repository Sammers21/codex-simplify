# codex-simplify

Codex skill for reviewing local code changes with three parallel review agents:
code reuse, code quality, and efficiency. The main agent aggregates the findings,
applies worthwhile fixes, and reports verification.

## Install

Install the `simplify` skill from this repository path:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" --repo Sammers21/codex-simplify --path simplify
```

## Use

Invoke `$simplify` in Codex when you want a focused cleanup pass over current
local changes before committing or opening a PR.
