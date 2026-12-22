# SEAPATH Documentation

This repository contains the source for the [LF Energy SEAPATH documentation](https://seapath.readthedocs.io/). The documentation is maintained as code with Markdown, [MkDocs](https://www.mkdocs.org/), and Read the Docs.

The content was originally hosted on [Confluence](https://lf-energy.atlassian.net/wiki/spaces/SEAP/overview). The Markdown files in this repository are now the source of truth for the published documentation.

## Repository layout

- `docs/` — documentation pages and assets
- `mkdocs.yml` — site configuration and navigation
- `.readthedocs.yaml` — Read the Docs build configuration
- `requirements.txt` — Python dependencies for building the site

## Preview the documentation locally

Requirements: Python 3.12 or newer and pip.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/sync_upstream_docs.py
mkdocs serve
```

Open the local URL printed by MkDocs (usually <http://127.0.0.1:8000/>). To build the static site instead, run:

```bash
python scripts/sync_upstream_docs.py
mkdocs build
```

The generated site is written to `site/`.

The sync step needs network access to GitHub. For Read the Docs branch builds and local builds, it resolves each configured upstream branch to a commit once, then fetches the Ansible Galaxy overview, inventory guide, module reference, every role README, and complete Sphinx-built vm_manager documentation from that commit. For Read the Docs tag builds, add a `revisions` map to each source in `docs/upstream-sources.json`, keyed by Read the Docs version:

```json
{
  "revisions": {
    "1.2.0": "<40-character-upstream-commit-sha>"
  }
}
```

Add corresponding pins for each source and release version that Read the Docs builds. Tag builds fail if a matching pin is missing, preventing release documentation from silently tracking `main`. The Ansible role sidebar is populated from synchronized role pages by `scripts/mkdocs_nav.py`; no per-role navigation edits are needed. Generated pages under `docs/_generated/` are build output and are not committed.
