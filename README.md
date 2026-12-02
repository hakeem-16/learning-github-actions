# learning-github-actions
A hands-on repository for learning GitHub Actions.

## Structure

| Folder | What it is | Workflow(s) in `.github/workflows/` |
| --- | --- | --- |
| `01-first-workflow/` | First "Hello World" workflow | `01-first-workflow.yml` (manual) |
| `02-starting-project/` | React + Vite app: test & deploy jobs | `02-starting-project-deploy.yml` |
| `03-finished-project/` | Finished version of the lesson 02 project | `03-finished-project-deploy.yml`, `03-output-github-context.yml` (manual), `03-handle-issues.yml` (on issue opened/edited) |
| `04-practice-project-start/` | Practice project starter (no workflow yet) | — |

GitHub Actions only reads workflows from the root `.github/workflows/` folder, so every
lesson's workflow lives there. Project workflows use `defaults.run.working-directory` to run
inside their lesson folder, and a `paths` filter so a push only triggers the workflow for the
lesson that changed. Every push/manual workflow can also be run from the **Actions** tab.

Conventions used in every workflow:
- `permissions:` grants only what the job needs (read-only, or nothing).
- Contexts that can contain user input (e.g. `github.event`) are passed to `run:` through
  `env:` variables, never interpolated directly with `${{ }}`, to avoid script injection.
