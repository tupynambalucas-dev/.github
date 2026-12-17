<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
  <system-instruction>
    AGENT: You are operating in the profile bounded context (.github/profile). If you have not read "../AGENTS.md" in this session, stop now and read it before proceeding. Global and repository constraints are mandatory.
  </system-instruction>
</context-hierarchy>

# Organization Public Profile Agent Context Router (`.github/profile`)

Layer-2 context router governing the public GitHub Organization profile (`https://github.com/tupynambalucas-dev`) and official SVG brand assets in `.github/profile/assets/`.

## Verification Commands (Commands-First)

```bash
node ../../agent-mesh/plugins/packages/atelier/skills/router-architect/scripts/audit-agents.cjs --repo .. --strict
```

## Navigation & Assets

| Structural Unit | Path | Responsibility |
| :--- | :--- | :--- |
| **Public Landing Page** | [`README.md`](./README.md) | Rendered verbatim by GitHub on `@tupynambalucas-dev` overview page. |
| **Brand SVG Assets** | [`assets/`](./assets/) | Official light/dark horizontal wordmarks and monochrome/accent isotype SVGs. |

## Operational & Visual Guardrails

- **Public Landing Page Integrity**: `profile/README.md` is NOT an internal package README; preserve its executive overview, architecture diagram, and technology stack layout.
- **Dual-Theme Rendering**: Embedded logos in [`README.md`](./README.md) MUST use HTML5 `<picture>` with `(prefers-color-scheme: dark)` and `(prefers-color-scheme: light)` media queries and relative `./assets/` paths.
- **Executive Register**: Maintain an authoritative, objective engineering register free of unverified claims.

## Required Skills

- `readme-architect`, `router-architect`.
