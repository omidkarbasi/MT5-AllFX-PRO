# MT5 AllFX PRO — Windows QA

This public repository is currently a QA bootstrap. The application source archive is **not** included.

## Scope and safety

- Windows CI only; no MetaTrader 5 terminal, broker login, MT5 Python package, or order execution.
- No trading credentials, API keys, personal data, or secrets belong in this repository.
- The workflow runs the project's Python test suite and read-only release preflight only after the corresponding source files are added.
- Until then, a manual run intentionally stops at the source-presence check and reports that the repository contains no application source. This is not a test pass.

## Enablement

Add the reviewed project source and its test files to this repository only after a separate publication review. The workflow excludes the `MetaTrader5` dependency when installing requirements. If tests require an MT5 terminal or live broker integration, they are out of scope and must not be run in this workflow.

## Workflow

Open **Actions → MT5 AllFX PRO Windows QA → Run workflow**. The workflow also runs on pushes and pull requests that change project files or the workflow itself.
