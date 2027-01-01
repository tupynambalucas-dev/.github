## Summary

Describe the focused, reviewable change introduced by this stack layer and its role in the overall feature.

## Stack Topology

- **Stack**: `#<stack-number>` (Trunk: `main`)
- **Below (Base)**: `main` / `#<lower-pr>` (`<lower-branch>`)
- **Above (Next)**: `#<upper-pr>` (`<upper-branch>`) or `None (top of stack)`

| Layer | PR | Branch | Scope |
| :---: | :---: | :--- | :--- |
| 1 | #<pr-1> | `<branch-1>` | Core schema / foundation |
| 2 | #<pr-2> | `<branch-2>` | Implementation / service logic |

## Changes in This Layer

-

## Review & Merge Notes

- **Linear History & Signing**: Any cascading rebase MUST be run locally via `gh stack rebase` + `gh stack push` (SSH-signed) rather than server-side **Rebase stack**.
- **Merge Order**: Bottom-up (`Layer 1` -> `Layer N`); each layer requires individual review approval and passing trunk status checks.

## Verification

- [ ] Build, typecheck, lint, and unit/integration tests pass locally for this layer.
- [ ] Commits are atomic, SSH-signed (`git commit -S`), and follow Conventional Commits v1.0.0.
- [ ] Zero plaintext secrets, `.env` files, or emojis in code, docs, or PR metadata.
- [ ] Stack history is linear (`gh stack view --short` / `gh stack rebase`) and linked on GitHub (`gh stack link` or `gh stack submit`).
