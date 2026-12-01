# Agent instructions

`CLAUDE.md` is a symlink to this file.

- This repository is public and holds only the task spec schema, its examples and its checks.
- Released schema files (listed in `RELEASED.json`) never change. A schema change is a new version:
  a new file `task/<version>.json` with `$id` set to its URL, a matching example in `examples/`,
  a CHANGELOG entry, and, on release, its hash in `RELEASED.json`.
- Before every commit: `python tools/check_schemas.py`.
- Examples use invented data only: no real paths, names, email addresses or private content.
- Never create or move a tag without the maintainer's approval.
