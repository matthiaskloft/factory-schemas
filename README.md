# factory-spec-schema

JSON Schema for the task specs written by an agent-driven development workflow and approved by a
person before implementation. Each spec lives in the repository it changes, at
`specs/<issue>-<slug>/task.json`, and names the schema it follows in its `$schema` field.

| Version | File | URL |
|---|---|---|
| task 0.1.0 (not yet released) | [`task/0.1.0.json`](task/0.1.0.json) | `https://raw.githubusercontent.com/matthiaskloft/factory-spec-schema/main/task/0.1.0.json` |

An example spec is in [`examples/`](examples/).

## What a task spec holds

One pull-request-sized change: the problem and what is out of scope; assumptions made without
asking and the answers to questions that were asked; for bug fixes the current, expected and
unchanged behaviour; the public interface that changes; the change level (from 0, no code change,
to 6, a new dependency or breaking change); numbered acceptance criteria and how each is verified;
edge cases; the files to create, modify or delete; dependency changes; risk; size; and the
documentation to update.

A spec is never edited after approval. A changed requirement is a new spec, which may name the one
it `supersedes`. Specs contain no source quotes, private data or literature citations.

## Versions

- A released version is a file that never changes. [`RELEASED.json`](RELEASED.json) lists the
  SHA-256 of every released file, and CI fails if one changes.
- A change to the schema is a new version in a new file, so specs written against an older version
  stay valid.
- Tools that use the schema keep a pinned copy and verify it against these hashes.

## Licence

[MIT](LICENSE).
