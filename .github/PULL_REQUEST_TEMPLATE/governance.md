## Governance / Infrastructure Scope

Summarize the identity, CI/CD, IaC, ruleset, or organization governance change.

## Security & Blast-Radius Review

- **Least Privilege**: Confirm minimal permissions, SHA-pinned actions, and keyless OIDC where supported.
- **Rollback Plan**: State how this change can be safely reverted if drift or regressions occur.

## Verification

- [ ] Schema/manifest validation, IaC `fmt`/`validate`, or `audit-agents` / `audit-readme` checks pass locally.
- [ ] Commits are atomic, SSH-signed (`git commit -S`), and follow Conventional Commits v1.0.0.
- [ ] Zero plaintext secrets, `.pem` keys, tokens, or emojis.
