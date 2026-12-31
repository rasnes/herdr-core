# ADRs

Architecture Decision Records for exploration and design notes. Unlike the rest
of `docs/`, these are not user documentation: they record what we considered,
why we chose it, and what we traded away. They live in a subfolder so the docs
tests (which scan `docs/*.md` for `hc` examples) leave them alone.

## Format

One file per decision, `NNNN-short-title.md`, written when the decision is made
and left unchanged after. Supersede with a new record rather than editing.
See `0000-template.md`.

## Index

- [0001: Shared team sessions on herdr-core](0001-shared-team-sessions.md)
- [0002: Two-person test and dogfooding environment](0002-two-person-test-environment.md)
