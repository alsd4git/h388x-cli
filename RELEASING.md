# Releasing h388x-cli

`h388x-cli` uses `vMAJOR.MINOR.PATCH` tags and GitHub Releases. Development,
validation and packaging use `uv`. PyPI publication follows a successful tagged release.

## Before tagging

A release tag must point to a commit already merged into `main`. Do not tag a feature
branch or an unmerged pull request.

1. Update `project.version` in `pyproject.toml`.
2. Move completed entries from `[Unreleased]` into the new version section in
   `CHANGELOG.md`.
3. Refresh and verify the lockfile after the version change:

   ```bash
   uv lock
   uv sync --locked --dev
   ```

4. Run the same functional quality gates used by CI:

   ```bash
   uv run ruff check h388x_cli tests
   uv run ruff format --check h388x_cli tests
   uv run pytest
   uv build
   ```

5. Verify the wheel in a clean Python 3.14 environment:

   ```bash
   uv venv --python 3.14 .venv-release-smoke
   uv pip install --python .venv-release-smoke/bin/python dist/*.whl
   .venv-release-smoke/bin/h388x --help
   ```

6. Commit the version/changelog/lockfile changes and merge them to `main` before tagging.

## Create the release

Create an annotated tag whose version exactly matches `project.version`, then push it:

```bash
git switch main
git pull --ff-only github main
git tag -a vX.Y.Z -m "h388x-cli vX.Y.Z"
git push github vX.Y.Z
```

In the maintainer checkout, `github` points to GitHub and `origin` points to
the personal Git mirror. Check `git remote -v` before tagging. For a fresh
clone whose `origin` is GitHub, use `origin` in the commands above.

Confirm the GitHub Actions checks for the release commit passed before pushing
the tag.

## Repository safeguards

The public repository requires pull requests, an up-to-date branch, resolved
review conversations and all ten CI checks before squash merging to `main`.
Administrators may bypass pull requests and pre-merge checks to push directly;
CI still runs after each push. A separate ruleset with no bypass blocks force
pushes, deletion and merge commits on `main`, including for administrators.
Private vulnerability reporting is the primary security contact.

For each release, verify the HTTPS tag example in README and the direct-wheel
example in [the installation guide](docs/usage-guide.md#published-github-release-asset)
from a clean environment without repository credentials.

The tag-triggered `Release` workflow deliberately fails before publishing if:

- the tag does not exactly match `v<project.version>`;
- the locked environment cannot be reproduced;
- Ruff or the test suite fails;
- the sdist/wheel cannot be built;
- the wheel cannot be installed cleanly on Python 3.14;
- the installed wheel metadata version does not match the tag.

Only after those checks does it create the GitHub Release and attach `dist/*`.
If that release already exists, it leaves its notes and assets unchanged after
running the quality gates. Authentication and lookup errors fail the workflow
rather than being treated as a missing release. Republishing assets requires a
separate, deliberate maintainer action.

## Verify the published public Release asset

Use the actual wheel attached to the GitHub Release, rather than only a local
build. Replace `X.Y.Z` with the published version in both the tag and filename:

```bash
uvx --from "https://github.com/alsd4git/h388x-cli/releases/download/vX.Y.Z/h388x_cli-X.Y.Z-py3-none-any.whl" h388x --help
```

Verify the persistent installation in a separate clean tool environment:

```bash
uv tool install "https://github.com/alsd4git/h388x-cli/releases/download/vX.Y.Z/h388x_cli-X.Y.Z-py3-none-any.whl"
h388x --help
```

The public download requires neither repository credentials nor Git. It pins
the h388x-cli artifact; compatible dependency versions are still resolved by
the installer. Help does not require a modem session. Validate source installs
separately using the matching HTTPS Git tag from README.

## Optional authenticated or private asset verification

For a private repository, use an authenticated GitHub CLI session to download the
actual published wheel and test that artifact rather than only the local build. Replace
`X.Y.Z` in both the tag and filename:

```bash
gh release download vX.Y.Z -R alsd4git/h388x-cli -p "h388x_cli-X.Y.Z-py3-none-any.whl"
uvx --from ./h388x_cli-X.Y.Z-py3-none-any.whl h388x --help
```

To verify the persistent-tool path as well:

```bash
uv tool install ./h388x_cli-X.Y.Z-py3-none-any.whl
h388x --help
```

On Windows, if the install succeeds but the executable is not found, run
`uv tool update-shell` once and reopen the terminal.

## Installing a private tagged release with uv

The shortest no-clone path remains Git over SSH. The machine must already have
GitHub SSH access to this repository:

```bash
uv tool install "git+ssh://git@github.com/alsd4git/h388x-cli.git@v0.2.2"
```

For a one-off invocation without a persistent tool install:

```bash
uvx --from "git+ssh://git@github.com/alsd4git/h388x-cli.git@v0.2.2" h388x --help
```

Use an existing released tag; do not use an unpinned branch as the recommended install path.


## PyPI publication

After the tag's GitHub Release workflow succeeds, `publish-pypi.yml` verifies
the release assets against that run's artifacts and publishes them to PyPI.
If automatic publication did not start, verify that the version is absent from
PyPI before dispatching the recovery workflow on `main`:

```sh
gh workflow run publish-pypi.yml --ref main -f release-tag=vX.Y.Z
```

For the first upload, configure a pending GitHub Actions Trusted Publisher for
`h388x-cli` on PyPI: owner `alsd4git`, repository `h388x-cli`,
workflow `publish-pypi.yml`, environment `pypi`. Restrict this environment to
the `main` branch. No shared API token is needed.

The workflow requires the exact tag on `main` and compares the public files
with the retained artifacts from the successful release workflow. For recovery,
dispatch it before those artifacts expire. Verify the uploaded version with a
clean install.
