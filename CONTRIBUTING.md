# Contributing to MedAImart

Thanks for helping. For a bug, open an issue with steps to reproduce it. For a new feature, open an issue before you write code, so the approach is agreed first.

## Set up

Follow the [Quickstart](README.md#quickstart). You need Node.js 22 and a MongoDB replica set. Most features work without the third-party keys; see [what works without them](docs/development.md#running-without-third-party-keys).

The tests need no keys and no database of your own: the server suite starts a throwaway in-memory MongoDB.

## Before you open a pull request

Run what CI runs:

```bash
cd client && npm run lint && npm test && npm run build
cd ../server && npm test
```

Then:

1. Branch from `main`. Never push to `main`.
2. Keep a pull request to one change.
3. Add a test for a bug fix, one that fails without the fix.
4. Update the docs that describe the behaviour you changed.
5. Never commit a `.env` file, a key or real personal data.

## Take extra care with

- **Payments and wallets.** An order is paid only after the server has checked the Razorpay signature, and money and stock change together in one MongoDB transaction. See [docs/flows.md](docs/flows.md).
- **Medicine details.** The AI reading of a label is a suggestion. An admin must approve every listing.
- **Roles.** Every new route needs the right auth and role check. See [docs/architecture.md](docs/architecture.md).

## Code of conduct

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). By contributing, you agree that your contribution is licensed under the [MIT License](LICENSE).
