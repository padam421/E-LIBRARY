# Security Policy

## Supported scope

This repository contains the public source code for E-Library. Security-sensitive values must be configured through local `.env` files or hosting dashboard environment variables only.

## Reporting a vulnerability

Please report security issues **privately** — do not open a public issue with exploit details.

- Preferred: GitHub private vulnerability reporting on this repository
  (Security tab → "Report a vulnerability"), if enabled.
- Otherwise, contact the maintainer via
  [GitHub](https://github.com/padam421) or
  [LinkedIn](https://www.linkedin.com/in/padam-kishore-031b8b377/)
  with a short description and reproduction steps.

This is a student-maintained project, so fixes are best-effort; please allow
reasonable time for a response before any public disclosure.

## Never commit

Do not commit:

- `.env` files (only `.env.example` with placeholders)
- Firebase service account JSON
- Google Drive refresh tokens or private Drive folder IDs
- Razorpay key secrets or webhook secrets
- Gemini API keys
- database passwords, backups, or exported user data
- session secrets

The repository includes `.gitignore` rules for these common cases, but every
contributor should still review staged changes before committing. Note that
example files must also stay placeholder-only — a real owner email or database
username in `.env.example` or docs is still personal/infrastructure data.

## Pre-commit checks

```bash
cd PDF-Library/backend
npm run check:secret-files
git status --short
git diff --cached
```

## Production hardening

Production should use:

```env
NODE_ENV=production
SESSION_COOKIE_SECURE=true
SESSION_COOKIE_SAME_SITE=none
PUBLIC_INCLUDE_PRIVATE_BOOKS=false
ALLOW_RAW_DRIVE_ROUTES=false
```

Use strong, unique values for `SESSION_TOKEN_SECRET`, `RAZORPAY_KEY_SECRET`,
`RAZORPAY_WEBHOOK_SECRET`, `FIREBASE_SERVICE_ACCOUNT_BASE64`, and
`DRIVE_REFRESH_TOKEN`, and verify with `npm run check:production-env` before
deploying. If a secret is ever committed or shared, rotate it immediately —
deleting it from the latest commit is not enough.

## Maintainer

- GitHub: [padam421](https://github.com/padam421)
- LinkedIn: [Padam Kishore](https://www.linkedin.com/in/padam-kishore-031b8b377/)
