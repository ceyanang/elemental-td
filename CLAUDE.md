# Elemental TD — notes for Claude

## Working agreements
- Treat this file and the user's current request as project guidance. Inspect the repository before making changes; don't assume its architecture, scripts, or deployment setup.
- Keep changes focused. After each finished change, summarize what changed and report the checks that were run and their results.
- If a request is ambiguous in a way that could change the implementation, briefly flag the ambiguity instead of silently guessing.
- Never claim a change is live unless the configured deployment workflow has completed successfully.

## Build and test
- Elemental TD is a browser-based tower defense game. The repository is the source of truth for its implementation and tooling.
- Before changing code, inspect the existing files, `package.json` scripts (if present), tests, and CI/deployment workflows.
- Run the relevant project checks before considering work complete. Use the commands actually defined by the project; do not assume scripts exist.
- If the project has no tests or build checks yet, say so clearly and run any available validation (such as a build or basic smoke check) without inventing test results.

## Changes and publishing
- Work on a focused branch when repository tooling supports it. Validate changes before merging them into `main`.
- Publish only through the deployment mechanism configured in this repository. After a push to `main`, check the corresponding deployment workflow and confirm it succeeded before saying the site is updated.
- This repository currently documents a browser game, but no live URL or deployment-specific steps are established here. Confirm those from the repository before publishing; do not infer them from another project.

## Project-specific notes
- Keep gameplay changes consistent with the existing tower, element, wave, and economy rules; inspect the current implementation and tests before changing balance or mechanics.
- Keep browser-facing changes usable on mobile as well as desktop, and verify at a phone-sized viewport when UI is changed.
- Update this file when the project architecture, validation commands, or release process becomes established.
