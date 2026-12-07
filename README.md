# tiny-checkers

4 KB packed entry for `tiny-checkers-01-run-20261201`.

Deterministic English-draughts engine: alpha-beta with iterative deepening
under a fixed node budget, quiescence on capture chains, leaf
transposition/quiet-position caching, precomputed jump/step geometry tables.

**Run** `python3 -P -s /bot/main.py` with `MAKEFUN_ENV_URL` set.
