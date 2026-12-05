# Repository Guidelines

## Project Structure

- `src/bkmrks/` contains the Python package. The CLI entry point is `bkmrks:main` in `__init__.py`. Catalog loading and HTML import live in `bkmrks.py`, rendering in `presenter.py` and `md.py`, and file, directory, and URL helpers in `files.py`, `folders.py`, and `urls.py`.
- `src/bkmrks/templates/` contains the packaged HTML, CSS, and JavaScript for the generated bookmark site.
- `tests/` mirrors the package modules. CLI dispatch tests live in `tests/test_init.py`.

## Build, Test, and Development

- `uv sync --dev` installs the project and test dependencies. The package requires Python 3.11 or newer.
- `uv run bkmrks --help` lists CLI commands. `uv run bkmrks render` generates the bookmark site in `public/` under the configured root.
- `make tests` runs pytest with coverage. Run `make report` afterward to see which lines the suite missed.
- `make build` syncs dependencies, clears `dist/`, and builds the distribution artifacts. Use `uv build` to run the build step directly.

## Coding Style and Naming

Use four spaces for Python indentation and `snake_case` for modules, functions, and variables. The release hooks format package code with `uvx isort ./src` followed by `uvx black ./src`. Keep template assets with the package so they ship in the distribution.

## Testing

Use pytest and name files `test_<module>.py` and functions `test_<behavior>`. Run a focused suite with `uv run pytest tests/test_presenter.py`. Use `tmp_path` for filesystem tests and `monkeypatch` to isolate CLI arguments or external calls. CI tests Python 3.11 through 3.13 and builds the distribution. Coverage is collected without a configured minimum.

## Commits and Pull Requests

Follow the history's scoped commit style, such as `fix(folder): Handle missing template files`. Open pull requests against `main` and include the behavior change, verification commands, and any related issue. Include a screenshot when the generated page changes visually.

## Local Configuration

Use `.env_template` as a starting point for `.env`. Set `BKMRKS_DIR_ROOT` to a scratch directory when trying the CLI with sample catalogs or templates.
