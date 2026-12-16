<!-- SPDX-FileCopyrightText: 2026 Greg Pfountz -->
<!-- SPDX-License-Identifier: GPL-3.0-only -->

# Project guidance

Use Python for new automation. Annotate variables and function signatures, give
functions focused docstrings, and follow the existing formatting conventions.

## Git workflow

- Make every change on its own branch, created from a freshly fetched
  `origin/master`: `git fetch origin && git switch -c <branch> origin/master`.
  Never commit to or push `master` directly.
- When a change is ready, always commit it, push the branch, and open a pull request
  against `master` without waiting to be asked. Further work for an open pull request
  goes on the same branch.
- Merge a pull request only when the user asks. Use a merge commit unless the user names
  squash or rebase. First bring the branch up to date (see below) and confirm CI passes.
- Run the disposable Git integration tests when changing the versioning workflow.

## Application versioning

- `src/gameoflife/__init__.py` is the only application version source; package, About, and bundle metadata read it.
  Never edit the version by hand; keep platform build identifiers separate.
- Install the clone-local hooks before the first commit:
  `.venv/bin/python scripts/app_versioning.py install` (any Python 3.11+ works without the venv).
- Each branch and pull request is one patch increment, applied by the hook at the first
  commit. Further commits to the same branch do not increment again.
- When a change is more than a fix, such as a new user-visible capability or a notable
  behavior change, recommend a minor increment to the user in your reply and the pull
  request description. Apply it only after they agree: run
  `.venv/bin/python scripts/app_versioning.py kind minor`, then commit the staged version.
- Change the major version only on the user's explicit request, using
  `git -c appVersioning.manual=true commit`.
- If `master` moved ahead of an open pull request, run `git fetch origin`,
  `git merge origin/master`, then `git commit --no-edit` if the hook staged a new
  version, and push. Do not use GitHub's "Update branch" button.
- See [APP_VERSIONING.md](APP_VERSIONING.md) for details.

## Licensing

- Original project source is GPL-3.0-only, copyright (C) 2026 Greg Pfountz.
  Preserve contributor notices, the full GPL text, and the About/Legal surface.
- Follow `LICENSING.md` for material exceptions and contribution terms. Resolve
  asset provenance before assigning rights to third-party material.
- Preserve upstream legal snapshots byte for byte. Check `SOURCES.json` hashes
  with `scripts/check_legal_resources.py`; do not refresh hashes just to pass.
- Licensing source does not authorize a deployment, visibility change, or
  binary release. Verify actual release payloads and required source
  separately; package metadata alone does not establish distribution readiness.
