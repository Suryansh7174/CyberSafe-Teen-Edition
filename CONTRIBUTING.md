# Contributing to CyberSafe: Teen Edition

Thank you for contributing. Please keep changes educational, accessible, and verified by TypeScript checks and production builds.

## Local Setup & Checks

Prerequisites: Node.js `20+`.

```bash
npm ci
npx tsc --noEmit
npm run build
```

## Change Guidelines

1. Use short-lived branches and open a pull request against `main`.
2. Keep commits focused and descriptive (`fix: ...`, `feat: ...`, `docs: ...`, `test: ...`).
3. Never commit `.env.local` files or Gemini API keys.
4. Preserve graceful fallback behavior when `GEMINI_API_KEY` is not configured.
5. Keep educational modules honest about scope (avoid portraying demo utilities as production security infrastructure).
