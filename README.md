# Memory Conflict Court

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Python 3 stdlib only](https://img.shields.io/badge/python-3%20stdlib%20only-teal)
![Price: $1](https://img.shields.io/badge/price-%241-b08d3e)

**Old fact vs new fact — decided, not overwritten.** When an
agent's notes, a knowledge base, or a record system holds two
values for the same fact, Memory Conflict Court holds a small
hearing instead of silently keeping the newest.

It checks context first, because work email vs personal email are
both true in their own scope. Then it scores each record openly by
who may change the fact (authority levels: owner, official record,
delegate, secondary source, inferred), source quality, recency,
and stated confidence. Every hearing returns a verdict record with
a score breakdown and plain-sentence reasoning. A clear loser is
marked stale in your own ledger — never deleted — a tie escalates
to the owner instead of being guessed, and disjoint contexts split
so both records stay true.

Honest scope: the court works only on records you hand it. It does
not read any agent's memory store, does not store memory itself,
and promises no permanent memory.

## Verdicts

- `decided` — winner stands, loser marked stale with its reason,
  the winner id, and the verdict id kept in the ledger.
- `split_both_true` — contexts do not overlap; both records stay
  active, each inside its scope.
- `needs_owner_ruling` — totals inside the tie margin; nothing is
  marked stale until the owner rules.
- `no_conflict` — same value; the stronger record is the citation.

An authority gap of three or more levels decides outright, so a
fresh inference never overrules the owner or an official record.

## Package

This is a paid skill ($1) on the Agensi marketplace; this page is a
showcase, not the package. The package contains `SKILL.md` (agent
workflow), `scripts/conflict_court.py` (Python 3 standard library
only; modes: adjudicate, batch, mark-stale; `--json` and exit
codes for tooling), two references (authority/context guide and
verdict record schema), six examples (owner update, context split,
tie, authority gate, batch, ledger), and 46 golden tests, all
passing locally.

Tested locally with Python 3.12. The SKILL.md workflow is adaptable
to Claude, ChatGPT, Cursor, Codex, Gemini, Copilot, Windsurf, and
other environments that can read a SKILL.md-style instruction file
and run a local Python script; it was not tested inside each of
those products.

## License

MIT.

## Agensi

Listed on Agensi: https://agensi.io/skills/memory-conflict-court (pending review at the time of publishing; the page goes live once approved).
