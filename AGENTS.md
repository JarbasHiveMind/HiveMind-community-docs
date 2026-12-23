# AGENTS.md: HiveMind-community-docs

Community documentation for HiveMind. MkDocs builds the static site and GitHub Pages publishes it. The repo holds Markdown under `docs/`. It has no Python package and no runtime code.

The `docs` agent maintains this repo. In a conflict between this file and the `agent-rules` skill of that agent, the skill wins.

## Branches

| Branch | Role |
| :--- | :--- |
| `dev` | Integration branch and the base to select for a PR |
| `master` | Stable branch, GitHub default branch, and the only branch that may deploy the site |
| `gh-pages` | Generated output of `mkdocs gh-deploy`. Never edit it by hand |

`dev` and `master` have the same page layout, but the text of a page can differ. Compare your page on the two branches before you change it:

```bash
git fetch origin
git diff origin/master origin/dev -- docs/<page>.md
```

No output means that the page is equal on both. A line that starts with `-` is the text of `master`. If `master` has a correction that `dev` lacks, include it in your change.

- Cut the feature branch from `dev` and open the PR against `dev`. GitHub preselects `master` as the base, because `master` is the default branch. Select `dev` by hand, or use `gh pr create --base dev`.
- A merge to `dev` does not change the live site. The change goes live when a later PR of the `docs` agent brings it to `master`.
- Never push to `dev`, `master` or `gh-pages`. Never force-push. Never create a `main` branch.
- Read [Publish workflow](#publish-workflow) before you push an older branch or start a workflow by hand. That run can replace the live site.

## Setup

The commands use [uv](https://docs.astral.sh/uv/).

```bash
uv venv
uv pip install -r requirements.txt
```

`requirements.txt` sets the version ranges of `mkdocs`, `mkdocs-material` and `pymdown-extensions`. The site uses the Material theme and needs these extensions: `admonition`, `pymdownx.details` (the collapsible `??? note`) and `pymdownx.tabbed` (content tabs). Keep them enabled.

## Checks

```bash
uv run --no-project mkdocs build --strict   # the same build that CI runs
uv run --no-project mkdocs serve            # live preview at http://127.0.0.1:8000
```

The repo has no unit tests and no linter configuration. The strict build fails on these faults:

- A link to a missing page or image.
- A `nav` entry without a file.
- An absolute link, for example `/concepts/mesh.md`, also when the page exists.
- A relative link to a page without its file name, for example `concepts/`. Write the path from the current page to the file: `concepts/index.md` in `docs/faq.md`, and `../concepts/index.md` in `docs/server/docker.md`.
- A link to a missing anchor.
- A page outside the `nav`.

The `validation` block of `mkdocs.yml` makes the build fail on the last four. Keep it.

The build does not check raw HTML links or full URLs. Do not use `--quiet`: it hides the warnings, and the strict build then passes with a dead link.

## Layout

- `mkdocs.yml`: the site configuration and the `nav` tree. Add each new page to the `nav`.
- `docs/`: the pages `index.md`, `about.md`, `quickstart.md` and `faq.md`, and one folder for each section (`concepts/`, `satellites/`, `server/`, `integrations/`, `developers/`, `reference/`). Each folder has an `index.md` landing page.
- `docs/assets/`: the logo and the favicon of the theme.
- `.github/workflows/build.yml`: the build and deploy workflow.

## Publish workflow

`build.yml` calls `mkdocs gh-deploy` itself. It does not use a reusable workflow, because `OpenVoiceOS/gh-automations` has none that builds or deploys an MkDocs site. On `dev` and `master`, this file deploys only from a run on the `master` ref. A pull request builds the site with `--strict` and stops. Each merge to `master` replaces the live site when the strict build passes.

GitHub runs the copy of `build.yml` that is on the pushed or dispatched branch. Some older branches have a copy without the `master` filter. A push or a manual run (`workflow_dispatch`) of such a branch deploys it to the live site.

Before you push or dispatch a branch, read its copy. It must have `branches: [master]` under `push`, and `if: github.ref == 'refs/heads/master'` on the deploy step. If one of them is missing, replace the file and commit it before the push:

```bash
git fetch origin
git checkout origin/dev -- .github/workflows/build.yml
```

Do not rely on a merge of `dev` for this. The merge can conflict or keep the old file.

## Page rules

- Each claim matches the code at `origin/dev` of the repo that the page describes. A page that you cannot verify says so.
- Each page starts with an introduction that a reader without programming knowledge understands. Put advanced material in a `??? note "Advanced: …"` block.
- A page that describes code ends with a `## Source` section. Its links use `https://github.com/<owner>/<repo>/blob/HEAD/<path>`, because the default branch differs between repos.
- Define a term at its first use, or link it to the glossary.
- Give PyPI install lines only, never an install from git.
- Name the server hivemind-core. A device is a satellite or a client, and the network is a mesh.
- Write Simplified Technical English. Describe the current state, without dates or change history.

## Pull requests

1. Open the PR as a draft.
2. Use a Conventional Commits title. The usual prefix is `docs:`.
3. Start each PR, issue and comment that an agent writes with this line. Name the model that wrote the text:

    ```text
    > 🤖 Auto-generated by <Model name> (<model-id>) via <harness> — NOT human-reviewed. Verify before acting.
    ```

4. Give the source file and line, or the command output, for each changed claim.
5. An agent ends the body with the merge-gate checklist: issue or card, tests, CI, docs, STE lint, compatibility and expert reviews. The docs line names the reader personas that tested the change and what they found.
6. Commit no build output, virtual environment or scratch file.
7. Put later status changes in the PR body. Never edit the text of another person.
8. Update this file in the same PR when you change the build commands, the branches, the page rules or the workflow.

## Review and merge

- The `gatekeeper` agent reviews each PR on its exact head commit. The author never reviews the PR.
- A new push voids the verdict. Ask for a new review of the new head.
- Each expert review that the PR needs must also approve that head.
- This repo is an exception to the usual merge rules for agents. After a gatekeeper PASS on the exact head, the `docs` agent marks the PR ready and squash-merges it. No other agent merges here.
- Green CI alone does not permit a merge.
