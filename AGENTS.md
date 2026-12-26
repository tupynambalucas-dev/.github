# Organization Public Governance Agent Context Router (`tupynambalucas-dev/.github`)

Layer-1 root context router for `tupynambalucas-dev/.github`, hosting organization-wide community health defaults, public organization profile (`profile/`), reusable GitHub Actions workflows (`.github/workflows/`), and starter workflow templates (`workflow-templates/`).

## Verification Commands (Commands-First)

```bash
node ../agent-mesh/plugins/packages/atelier/skills/router-architect/scripts/audit-agents.cjs --repo . --strict
node ../agent-mesh/plugins/packages/github-repo/skills/readme-auditor/scripts/audit-readme.cjs ./README.md
```

## Architectural Boundaries & Ubiquitous Language

- **Org-Wide Fallback Authority**: Community health files at repository root (`ACCESSIBILITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`, `SECURITY.md`, `SUPPORT.md`) are inherited automatically by all public and private `@tupynambalucas-dev` repositories lacking local overrides.
- **Strict Directory Placement**: Keep community health defaults, `profile/`, and `workflow-templates/` at repository root; keep templates, forms, and reusable workflows grouped inside `.github/`.

## Bounded Context Navigation

| Layer | Structural Unit | Context Router / Target | Documentation | Responsibility |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Repository Root (`.`)** | [`AGENTS.md`](./AGENTS.md) | [`README.md`](./README.md) | Root community health defaults and organization governance standards. |
| **2** | **Public Org Profile (`profile/`)** | [`profile/AGENTS.md`](./profile/AGENTS.md) | [`profile/README.md`](./profile/README.md) | Public landing page rendered on `github.com/tupynambalucas-dev` + SVG brand assets. |
| **CI** | **Reusable Workflows (`.github/workflows/`)** | [`.github/workflows/`](./.github/workflows/) | [`README.md`](./README.md) | Organization-wide `workflow_call` pipelines (Release Please, git-cliff, AGENTS audit). |
| **Tpl** | **Starter Workflows (`workflow-templates/`)** | [`workflow-templates/`](./workflow-templates/) | [`README.md`](./README.md) | Repository onboarding workflow templates and `.properties.json` descriptors. |
| **Ref** | **Governance Reference (`references/`)** | Governed by this router | [`references/README.md`](./references/README.md) | Upstream GitHub `.github` governance reference docs. |

## Operational & Security Guardrails

- **SHA Pinning & Least Privilege**: Every workflow in `.github/workflows/` and `workflow-templates/` MUST pin third-party actions to full 40-char commit SHAs and declare explicit minimal `permissions:`.
- **Template Integrity**: Never move `ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE/`, `DISCUSSION_TEMPLATE/`, or `workflows/` out of `.github/`.
- **Public Visibility**: This repository is public; never include internal endpoints, credentials, or private operational details.

## Architectural Plans & Dual-Storage Matrix

- Execution plans in `pt-BR` reside under `.agents/plans/{pending,backlog,completed,superseded}/<slug>/` and are mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- **Atelier**: `plan-architect`, `router-architect`, `hook-architect`.
- **GitHub Governance & Repo**: `readme-architect`, `readme-auditor`, `community-health-architect`, `license-architect`, `github-repo-architect`, `github-starter-workflows`, `ci-workflow-architect`, `github-org-operator`, `github-ruleset-operator`, `github-security-auditor`, `github-flow-operator`.
