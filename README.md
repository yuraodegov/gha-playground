# gha-playground

DevOps Experts course, lesson 7 - practice with the instructor's GitHub Actions examples
([EliMutchnik/devops-experts/github-workflows](https://github.com/EliMutchnik/devops-experts/tree/main/github-workflows)).

Each example was copied into `.github/workflows/` one at a time, run, and inspected.
GitHub only runs workflow files from `.github/workflows/`; a folder elsewhere in the repo is ignored.

## Examples

| # | File | Trigger | Topic | Result |
|---|------|---------|-------|--------|
| 01 | `01-init.yaml` | push to main, manual | `container:` job, `workflow_dispatch` inputs, `if:` | Job runs inside `python:3.13` (Debian, root). Manual run prints the custom message; on push the debug step is skipped. |
| 02 | `02-seq-and-para.yaml` | push to main | `needs:` - sequential and parallel jobs | Graph: build -> unit_tests / integration_tests / lint in parallel -> deploy. |
| 03 | `03-matrix.yaml` | push to main | Matrix on two axes | 3 Python versions x Ubuntu/Windows = 6 jobs; job-level `env`. |
| 04 | `04-build-and-push.yaml` + `build-and-push/` | push to main | Docker build and push with Secrets | Image `yuraodegov/myimage-ex4` with tags `latest` and `v0.<run number>` on Docker Hub. |
| 05 | `05-pr-comment.yaml` | pull_request | `permissions`, `GITHUB_TOKEN`, `github-script` | The bot commented on PR #1; the PR was merged (merge to main triggered 01-04). |
| 06 | `06-call-reusable-deploy.yaml` + `06-reusable-deploy.yaml` | manual | Reusable workflow (`workflow_call`) | staging -> prod; prod is skipped when "staging" is chosen. |
| 07 | `07-upload-download.yaml` | manual | Artifacts between jobs | `my-artifact` uploaded by one job and downloaded by another (different machines). |

## Experiments

- **Failing job blocks deploy (02).** `lint` was changed to `exit 1`: build and the other tests
  passed, lint failed, and `deploy` was skipped because one of its `needs` failed.
  The change was undone with `git revert HEAD` (safe for commits already pushed).
- **Feature branch and PR (05).** `git switch -c feature/readme-update` -> push -> PR ->
  checks passed -> merge -> `git branch -d`.

## Problems found in the examples and fixes

1. **06 - wrong path to the reusable workflow.** The caller used
   `./.github/workflows/reusable-deploy.yaml`, but the file is `06-reusable-deploy.yaml`:
   `Invalid workflow file ... failed to fetch workflow: workflow was not found`.
   Fixed the path.
2. **06 - choice input.** `type: string` with `choices:` is silently ignored (a free text field
   is shown). Changed to `type: choice` with `options:` - now a drop-down list.
3. **04 - Docker Hub repository.** The access token used here cannot create repositories, so
   `myimage-ex4` was created on Docker Hub first. Secrets: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`.
4. **Warnings.** Some actions (`checkout@v4`, `setup-python@v5`, `download-artifact@v6`) target
   Node.js 20, which GitHub has deprecated - they still run, with a warning.

## Note

Workflows 01-04 run on every push to `main`, and 04 pushes a new image tag each time.
