# Contribute

Run all commands from the repository root.

```bash
uv sync
uv run ruff format --check .
uv run ruff check --ignore-noqa .
uv run mypy
uv run pip-audit
uv run pytest
./scripts/build_reproducibly.sh
uv run twine check dist/*
```

`bin/check-local` runs REUSE lint and the type checker comment check, then these
checks on Python 3.11 to 3.13, then CodeQL. Run it before you open a pull request.

Check endpoint names, parameters, examples, and contract headers against the
Xquik OpenAPI schema or public documentation.

Keep credentials in `XquikCredentials` blocks. Never add API keys, guest wallet
keys, `Idempotency-Key` values, or runtime secrets to examples, tests,
documentation, or issues.

## Release

GitHub Actions runs only for releases in `.github/workflows/release.yml` on `v*`
tags and `workflow_dispatch`, never on pull requests. Every action is pinned to
a full 40-character commit SHA. Default `GITHUB_TOKEN` permissions stay empty,
and `build` receives only `contents: read`. Only `publish` receives
`id-token: write` for PyPI OIDC trusted publishing without a stored PyPI API
token.

Bump the version in `pyproject.toml` and `prefect_xquik/_version.py`. Add its
section to `CHANGELOG.md`, and merge the change to `main`.

Configure PyPI to trust `Xquik-dev/prefect-xquik`, `release.yml`, and the
protected `pypi` environment. Push the matching `v<version>` tag. The workflow
checks the version, tests the package, and builds both distributions twice.
Publishing to PyPI waits for approval in `pypi`.

For `workflow_dispatch`, select the version tag. Leave `dry_run` on to inspect
the distributions without publishing. Clear it to request a deployment.

Run `bin/release-local --dry-run` to preview the local release. Use only one
publication path per version.
