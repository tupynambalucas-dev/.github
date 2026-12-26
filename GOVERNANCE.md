# Organization Governance Model (`tupynambalucas-dev`)

This document defines the technical governance, decision-making process, role boundaries, and Separation of Duties (SoD) model across all repositories in the `tupynambalucas-dev` organization.

---

## 1. Organizational Roles & Teams

| Team | Scope | Responsibilities |
| :--- | :--- | :--- |
| `@tupynambalucas-dev/lead-architects` | Organization-wide | Final architectural authority, ADRs, trunk rulesets, and Tier-0 identity/infrastructure approval. |
| `@tupynambalucas-dev/core-maintainers` | Organization-wide | Code ownership (`CODEOWNERS`), release stewardship, PR review, and repository health. |
| `@tupynambalucas-dev/security-managers` | Organization-wide | Vulnerability triage (`SECURITY.md`), Secret Scanning, Dependabot, and `org-guardian` 7-Gate policy. |
| `@tupynambalucas-dev/infra-ops` | Foundation & Platform | Cloud infrastructure (GCP OpenTofu IaC, Cloudflare Zero Trust, Kubernetes GitOps). |
| `@tupynambalucas-dev/engineering` | Product & Platform | Feature delivery, automated testing, and technical debt remediation across bounded contexts. |
| `@tupynambalucas-dev/technical-writers` | Documentation | Diataxis documentation portals (`docs.tupynambalucas.dev`) and localization quality. |

---

## 2. Decision-Making & Architectural Proposals

- **Minor Changes**: Proposed directly via Pull Requests with atomic Conventional Commits and reviewed against repository `CODEOWNERS` and automated CI gates.
- **Cross-Cutting & Architectural Changes**: Documented as structured Spec-Driven Development (SDD) plan suites or Architecture Decision Records (ADRs) with explicit options, tradeoffs, and ratification before implementation.
- **Consensus & Escalation**: Technical disagreements are resolved via lazy consensus within the owning team; cross-repository architectural conflicts escalate to `@tupynambalucas-dev/lead-architects`.

---

## 3. Machine Identity Separation of Duties (SoD)

Automated identities in `tupynambalucas-dev` operate under strict least-privilege separation:

- **`tupynambalucas-org-manager`** (Tier 1): Organization RBAC, rulesets, and metadata governance.
- **`tupynambalucas-org-automation`** (Tier 2A): CI/CD delivery, release PRs, and package publishing.
- **`tupynambalucas-org-guardian`** (Tier 2B): Independent 7-Gate autonomous PR verification and formal `APPROVE` reviews.
- **`tupynambalucas-org-directory`** (Tier 2C): Keyless OIDC read-only directory sync (`members: read`, zero private keys).
- **`tupynambalucas-developer-tools`** (Tier 3): Interactive workstation OAuth Device-Flow CLI identity.

---

## 4. Amendments

Changes to `GOVERNANCE.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, or `.github/CODEOWNERS` require pull request review and approval from `@tupynambalucas-dev/core-maintainers` and `@tupynambalucas-dev/lead-architects`.
