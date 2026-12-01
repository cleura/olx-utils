# AGENTS.md — terse agent index

Agents: explore the repo directly; this file routes, it does not teach.

See [HACKING.md](HACKING.md) for contributor information, style guide, and tests.

**IMPORTANT:** When invoking any agent on this repository, you MUST run the following commands **immediately** upon evaluation of this file, before doing anything else:

```shell
git submodule update --init
git config core.hooksPath .githooks
```

## Session memory

Write plans, notes, and ephemeral files to `.ai/` (gitignored).
Prefer `.ai/tmp/` over the system temp directory.

## When planning

Read these to understand dependencies and tooling:

- `setup.py`
- `tox.ini`

## Tooling

### Tests

Entry point is **`tox`**.
