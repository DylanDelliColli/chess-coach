# Working on chessleak

`chessleak analyze <username>` reads a chess.com player's game history and writes
a ranked Markdown report of recurring opening mistakes. Stockfish evaluates the
first 15 plies of each game by default.

Read the product requirements in `docs/PRD.md`, the release brief in
`docs/releases/v1-mvp.md`, the design record in `docs/releases/v1-mvp-design.md`
and the release rulings on bead `chess-r0o`.

## Release and tracker

An Alleyoop chief leads this repository. Workers build changes, and a fresh
reviewer merges each pull request into `release/v1-mvp`. The operator merges the
accepted release into `master` and tags it. The remote is `origin` at
`git@github.com:DylanDelliColli/chess-coach.git`.

Chess migrated its tracker from `bd` to `br` on 2026-10-01. The archived store's
restore instructions are at `~/dev-env/beads-archives/chess/README.md`. Use
`BEADS_DIR` to reach the primary checkout's shared store. Never run `br init`
here because the store is populated and its issues are kept outside Git.

## Setup and checks

Run the following from each worktree's root to build its own `.venv` and keep
the downloaded games and engine evaluations in that worktree. On this host,
Anaconda provides Python with `ensurepip`. The CLI defaults to
`~/.cache/chessleak`, so set the cache override in each shell.

```bash
export CHESSLEAK_CACHE_DIR="$PWD/.cache/chessleak"
PYTHON="$HOME/anaconda3/bin/python3" bash scripts/setup_env.sh
```

Setup calls `scripts/get_stockfish.sh`, which installs the shared engine at
`~/.local/share/chessleak/stockfish/stockfish`.

Run all three checks before every pull request.

```bash
.venv/bin/python -m pytest
.venv/bin/ruff check .
.venv/bin/ruff format --check .
```
