# Working on this repository

How to set it up, run the checks and make a change. Why each tool and setting is
there: [DECISIONS.md](DECISIONS.md).

## Set up, test, lint

```bash
python -m venv .venv && . .venv/bin/activate         # Python 3.12
pip install -r requirements-dev.txt
pip install pre-commit==4.7.0 && pre-commit install  # hooks run before every commit
pytest -q
coverage run -m pytest -q && coverage report         # with coverage, as in CI
python -m maskrt check-data                          # the test set matches its manifest
python -m maskrt smoke                               # rules only, no model
(cd web && npm ci && npm run build)                  # type-check and build the page
pre-commit run --all-files                           # every hook, as CI runs them
```

## Layout

- `maskrt/`: the package. `python -m maskrt` runs its commands, among them `check-data`, `smoke`, `build-data` and `tables`.
- `data/`: the annotated test set (`annotated.txt`), `documents.json` built from it, and `MANIFEST.sha256`.
- `results/`: detection, round trip, answers, and the file the page reads.
- `web/`: the page that shows the results (Vite, TypeScript).
- `tests/`: the tests.

## Rules for every change

- Every number in the README comes from a file in `results/`; `python -m maskrt tables` prints the tables from them. Never type a number by hand.
- Result files are written by the code. Never edit one by hand; run the code again.
- The files in `data/` are hashed in `data/MANIFEST.sha256`. Change them only together with the manifest.
- No dead code: no unused functions, arguments, settings or commented-out code.
- Comments say why, not what: no section banners, no emoji, no docstrings that repeat the signature, no marketing words.
- A new dependency, tool, limit or threshold gets a short entry in DECISIONS.md: why, and which alternative was rejected.
- Commits are authored as `Zuhal Karadavut <94466074+zuhalsicim@users.noreply.github.com>`; a message says what changed and why, with no trailers.
