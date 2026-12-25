# Instructions for AI Coding Agents

## README.md

**Never modify or regenerate `README.md` or `readme/README.md.sha256`.**

- `README.md` is a generated file that represents the currently released state of this action.
- It is regenerated automatically as part of the release process only; agents and human
  contributors must not regenerate it in regular development work.
- Do **not** run the Gradle task `updateReadme` and do **not** edit `README.md` by hand.
  The `verifyReadme` task (part of `check`) will fail if `README.md` was tampered with.
- When asked to change the readme, always only modify `readme/README_template.md` as if it were the live readme.
- When reporting documentation issues, point them out in `readme/README_template.md`.

## GitHub Actions workflow YAML files

**Never edit `.github/workflows/*.yaml` directly; they are generated files.**

- Each `*.yaml` workflow is generated from the corresponding `*.main.kts` script that uses the
  [github-workflows-kt](https://github.com/typesafegithub/github-workflows-kt) Kotlin DSL
  (see `.github/workflows/README.adoc` for details).
- When a workflow needs to change, modify the `*.main.kts` script and regenerate the YAML with the
  Gradle task `preprocessWorkflows` (or `preprocess<Name>Workflow` for a single workflow).
- A consistency check workflow fails if a YAML file does not match its `*.main.kts` source, so editing only the YAML is always wrong.

## Tests

**The tests are the Test GitHub workflow itself.**

- The `test` workflow (`.github/workflows/test.yaml`, generated from `test.main.kts`) is the tests; there is no separate test execution outside of it.
- The other workflows only perform their specific checks (e.g. YAML consistency, action typing, dependency versions) and are not tests.
