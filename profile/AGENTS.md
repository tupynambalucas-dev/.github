<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Organization Public Profile Agent Context Router (`.github/profile`)

Layer-2 context router governing the public GitHub Organization profile (`https://github.com/tupynambalucas-dev`) and official SVG brand assets in `.github/profile/assets/`.

## Verification Commands (Commands-First)

```bash
node ../../agent-mesh/plugins/packages/atelier/skills/router-architect/scripts/audit-agents.cjs --repo .. --strict
```

## Architectural Boundaries & Ubiquitous Language

- **Public Display Surface**: [`README.md`](./README.md) is rendered verbatim by GitHub on the `@tupynambalucas-dev` public overview page; it is NOT an internal package README and MUST preserve its executive landing layout.
- **Brand Asset Isolation**: Official light/dark horizontal wordmarks and monochrome/accent isotypes reside under [`assets/`](./assets/).

## Navigation Table

| Structural Unit | Path | Responsibility |
| :--- | :--- | :--- |
| **Public Landing Page** | [`README.md`](./README.md) | Rendered verbatim by GitHub on `@tupynambalucas-dev` public overview page. |
| **Brand SVG Assets** | [`assets/`](./assets/) | Official light/dark horizontal wordmarks and monochrome/accent isotype SVGs. |

## Operational & Security Guardrails

- **Dual-Theme Rendering**: Embedded logos in [`README.md`](./README.md) MUST use HTML5 `<picture>` with `(prefers-color-scheme: dark)` and `(prefers-color-scheme: light)` media queries and relative `./assets/` paths.
- **Executive Register**: Maintain an authoritative, objective engineering register free of emojis and unverified claims.
- **Public Hygiene**: Never reference internal-only URLs, private cluster hosts, or credentials.

## Architectural Plans & Dual-Storage Matrix

- Plans affecting the public organization profile reside in `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` (mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`).

## Required Skills

- `readme-architect`, `readme-auditor`, `router-architect`.
