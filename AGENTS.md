# AGENTS.md

## Cursor Cloud specific instructions

This repo is the **Academic Research Skills (ARS)** suite: a set of Claude Code
skills (Markdown agent definitions) plus a large Python validation/eval
toolchain under `scripts/`. There is **no server, web app, or GUI** — the
runnable "application" is the CLI tooling and its test/lint/eval suites. Test
everything from the terminal.

### Environment

- Python only. Dev deps are `requirements-dev.txt` + `pytest` (installed by the
  startup update script). No virtualenv is used; packages install to the user
  site.
- Nearly every command needs `PYTHONPATH=.` (see `pyproject.toml`
  `[tool.pytest.ini_options] pythonpath = ["."]`, which covers pytest but not
  the standalone `check_*.py` / `python -m scripts.*` scripts run from CI).
- Non-obvious gotcha: the reference-adapter tests under
  `scripts/adapters/tests/` shell out to the bare command **`python`** (not
  `python3`). This distro only ships `python3`, so a `python -> python3`
  symlink at `/usr/local/bin/python` is required or ~50 adapter tests fail with
  `FileNotFoundError: 'python'`. The startup update script recreates it; if you
  ever see those failures, run `sudo ln -sf /usr/bin/python3 /usr/local/bin/python`.
- Some verification tools (`verify_passport.py`, the eval/citation resolvers)
  make **live network calls** to Crossref / OpenAlex / Semantic Scholar / arXiv.
  A resolver showing `unreachable`/`unmatched` is usually a network/rate-limit
  artifact, not a code failure — Crossref matching is enough to confirm the
  tooling works. No API keys are required for these resolvers.

### Test / lint / build / run

- **Full test suite** (what the `pytest` workflow runs):
  `PYTHONPATH=. GITHUB_DEFAULT_BRANCH=main pytest scripts/ tests/`
  (~2700 tests, ~60s). `GITHUB_DEFAULT_BRANCH=main` mirrors CI so the
  pattern-protection lint can resolve the default branch without `origin/HEAD`.
- **Lint / spec-consistency layer**: the `Spec Consistency` workflow
  (`.github/workflows/spec-consistency.yml`) is the source of truth. Key entry
  points: `python3 scripts/check_spec_consistency.py`,
  `python3 scripts/run_ci_pytest_manifest.py` (runs the manifest in
  `scripts/_ci_pytest_manifest.toml`), and the many `scripts/check_*.py`
  validators. There is no ruff/flake8 — "lint" here means these check scripts.
- **Eval harness**: `PYTHONPATH=. python3 -m scripts.run_evals --output eval_report.json`
  (gold sets under `evals/gold/`; Phase-2 tasks auto-skip when absent).
- **Build**: there is no build/compile step.
- **Adapters (core user workflow)**: e.g.
  `PYTHONPATH=. python3 scripts/adapters/zotero.py --input <export.json> --passport out.yaml --rejection-log rej.yaml`
  turns a literature corpus into a Material Passport (`scripts/adapters/{zotero,obsidian,folder_scan}.py`).

For installation/usage of the skills themselves, see `docs/SETUP.md`,
`QUICKSTART.md`, and `CONTRIBUTING.md`.
