# Organization Public Governance Agent Context Router (`tupynambalucas-dev/.github`)

Layer-1 root context router for `tupynambalucas-dev/.github`, hosting organization-wide community health defaults, public organization profile (`profile/`), reusable GitHub Actions workflows (`.github/workflows/`), and starter workflow templates (`workflow-templates/`).

## Verification Commands (Commands-First)

```bash
# Audit AGENTS.md routers and verify workflow YAML syntax
node ../agent-mesh/plugins/packages/atelier/skills/router-architect/scripts/audit-agents.cjs --repo . --strict
```

## Navigation & Governance Assets

| Layer | Structural Unit | Context Router / Target | Documentation | Responsibility |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Repository Root (`.`)** | [`AGENTS.md`](./AGENTS.md) | [`README.md`](./README.md) | Root community health defaults (`ACCESSIBILITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`, `SECURITY.md`, `SUPPORT.md`, `LICENSE`). |
| **2** | **Public Org Profile (`profile/`)** | [`profile/AGENTS.md`](./profile/AGENTS.md) | [`profile/README.md`](./profile/README.md) | Public landing page rendered on `github.com/tupynambalucas-dev` + SVG brand assets. |
| **CI** | **Reusable Workflows (`.github/workflows/`)** | [`.github/workflows/`](./.github/workflows/) | [`README.md`](./README.md) | Organization-wide `workflow_call` pipelines (Release Please, git-cliff, AGENTS audit). |
| **Tpl** | **Starter Workflows (`workflow-templates/`)** | [`workflow-templates/`](./workflow-templates/) | [`README.md`](./README.md) | Repository onboarding workflow templates and `.properties.json` descriptors. |
| **Ref** | **Governance Reference (`references/`)** | Governed by this router | [`references/README.md`](./references/README.md) | Upstream GitHub `.github` governance reference docs. |

## Operational Guardrails

- **SHA Pinning & Least Privilege**: Every workflow in `.github/workflows/` and `workflow-templates/` MUST pin third-party actions to full 40-char commit SHAs and declare explicit minimal `permissions:`.
- **Org Defaults Impact & Strict Placement**: Keep root community health defaults (`ACCESSIBILITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`, `SECURITY.md`, `SUPPORT.md`, `workflow-templates/`, `profile/`) at repository root. Keep all template directories, forms, and CI config cleanly grouped inside `.github/` (`workflows/`, `ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md`, `PULL_REQUEST_TEMPLATE/*.md`, `DISCUSSION_TEMPLATE/`, `VULNERABILITY_REPORT.yml`, `CODEOWNERS`, `dependabot.yml`, `release.yml`). Never move `ISSUE_TEMPLATE/` or `workflows/` to root.

## Required Skills

- **Atelier**: `plan-architect`, `router-architect`, `hook-architect`.
- **GitHub Governance & Repo**: `readme-architect`, `readme-auditor`, `community-health-architect`, `license-architect`, `github-repo-architect`, `github-starter-workflows`, `ci-workflow-architect`, `github-org-operator`, `github-ruleset-operator`, `github-security-auditor`, `github-flow-operator`.
