# Contributing to E-Library

Thanks for your interest in improving E-Library. This is a student team project maintained by [Padam Kishore](https://github.com/padam421); contributions, bug reports, and documentation fixes are welcome.

## Ground rules

- **Never commit secrets.** No real `.env` files, Firebase service-account JSON, Drive refresh tokens, Razorpay/Gemini keys, database passwords, or private folder IDs — in code, issues, PRs, or screenshots. See [`SECURITY.md`](SECURITY.md).
- **Never add copyrighted content.** Do not upload books, covers, or media unless they are public domain, self-created, or used with permission.
- **Keep changes focused.** One fix or feature per pull request.

## Getting set up

Follow [`docs/SETUP.md`](docs/SETUP.md). In short:

```bash
cd PDF-Library/backend
npm install
cp .env.example .env   # fill in local values; never commit .env
npm start
```

Serve the frontend statically (e.g. `python -m http.server 5500` inside `PDF-Library/frontend`).

## Before opening a pull request

Run the same checks CI runs:

```bash
cd PDF-Library/backend
npm run check
npm run check:secret-files
```

If you touched the PHP exporter or catalogue:

```bash
php -l PDF-Library/php/export-catalogue.php
php PDF-Library/php/tests/export-catalogue-test.php
node tests/catalogue-export-http.cjs
```

Also sanity-check the affected flow in a browser (homepage, reader, admin, or payment/support) on desktop and mobile widths, and use Razorpay **test** keys for payment changes.

## Pull requests

1. Fork the repo and create a branch from `main` (e.g. `fix/reader-zoom` or `feat/book-filters`).
2. Make your change, keeping the existing code style (ES modules in the backend, no frontend build step).
3. Fill in the PR template: summary, what changed, and how you verified it.
4. Make sure CI is green.

## Reporting bugs / requesting features

Use the [issue templates](.github/ISSUE_TEMPLATE). Include steps to reproduce, expected vs. actual behaviour, and your device/browser. For security issues, do **not** open a public issue — follow [`SECURITY.md`](SECURITY.md).

## Documentation

If your change affects setup, environment variables, routes, or deployment, update the relevant file in `docs/` (and `.env.example` for new variables — names and placeholders only) in the same PR.
