# Accessibility Statement (`tupynambalucas-dev`)

The `tupynambalucas-dev` organization is committed to making our documentation portals, web applications, CLI tools, and developer experiences accessible to all users, including people with disabilities.

---

## 1. Conformance Goals

- **Web Applications & Documentation Portals** (`docs.tupynambalucas.dev`, `identity-portal.tupynambalucas.dev`, and ecosystem web apps): Target **WCAG 2.2 Level AA** conformance across keyboard navigation, focus management, semantic landmarks, ARIA attributes, and color contrast (`>= 4.5:1` for normal text, `>= 3:1` for large text and UI components).
- **CLI & Terminal Tools** (`gh-tl`, `gh-ssh`, MCP servers): Provide plain-text, screen-reader-friendly output with zero reliance on color alone and zero decorative Unicode emojis.
- **Documentation & Diagrams**: Include meaningful `alt` text on images and structured text equivalents alongside Mermaid diagrams.

---

## 2. Known Limitations & Continuous Auditing

Accessibility is verified during pull request review and periodic automated audits (Lighthouse / Chrome DevTools accessibility checks). Legacy third-party embeds or external dashboards may have constraints outside our direct control; we document workarounds whenever identified.

---

## 3. Reporting Accessibility Barriers

If you encounter an accessibility barrier in any `tupynambalucas-dev` repository or web property:

1. Open an issue in the affected repository describing the page/command, assistive technology used, and expected behavior.
2. Or contact our support team at `support@tupynambalucas.dev` with the subject `[Accessibility] <repository-or-url>`.

We acknowledge accessibility reports within **5 business days** and prioritize critical keyboard or screen-reader blockers.
