# ECC + GitHub Copilot integration

This fork integrates [Everything Claude Code (ECC)](https://github.com/affaan-m/ECC) with GitHub Copilot CLI.

- Upstream source: `https://github.com/affaan-m/ECC`
- Pinned upstream commit: `a708b41a936c9aeb073f5cf0baaa4b5ff003f7ad`
- Profile: `full`
- Target: `copilot`
- Installer: `node scripts/ecc.js install --profile full --target copilot --no-hooks`

The workflow is isolated at `.github/workflows/ecc-agent.yml`. It installs Copilot-compatible agents, skills, path-specific instructions, and declared helper scripts under `.github/`, then persists those generated assets in Git.

## OpenDesign repository instructions remain authoritative

The ECC integration supplements rather than replaces the repository's existing guidance:

- `AGENTS.md` — repository-wide architecture, development and validation rules.
- `.github/AGENTS.md` — GitHub Actions and automation rules.
- `docs/code-review-guidelines.md` — operational review requirements.
- The nearest directory-level `AGENTS.md` for any source area relevant to a review.

The Copilot review prompt explicitly requires reading these instructions and the relevant directory guidance before reviewing code. ECC agents and skills must not override OpenDesign's ownership, workflow, architecture, security, or validation requirements.

## Automation

The workflow runs on pushes to `main` (excluding ECC-generated files), every Monday at 12:30 UTC, and manually through **Actions → ECC Copilot Review → Run workflow**.

The review job uses GitHub Copilot CLI with read-only repository permissions and `copilot-requests: write` for Copilot requests. It publishes its result in the Actions run summary. It does not edit files, install project dependencies, execute project tests, or push code.

## Runtime and persistence

ECC's source checkout and npm dependencies live only on the temporary Actions runner. Generated Copilot agents, skills, instructions, and declared helpers are committed to this repository. The workflow runner is not a persistent 24/7 agent.

The Copilot target does not install Claude Code runtime hooks or slash commands that depend on another harness's event model.

## Updating ECC

To update ECC, review a new upstream commit and change `ECC_SOURCE_SHA` in `.github/workflows/ecc-agent.yml`. The workflow verifies that the checked-out ECC source exactly matches the pinned SHA before installation.
