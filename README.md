# docs.claws.software

Mintlify documentation for [claws.software](https://claws.software).

This directory contains **public documentation only**. Do not commit secrets, production credentials, IP addresses, or operator keys. Use placeholders and the committed `*.example` templates in the main repo when documenting environment variables.

## Local preview

```bash
npx mintlify dev
```

Run from this `docs/` directory. Requires Node 18+.

## Deploy

Connect this folder to [Mintlify](https://mintlify.com) with `docs/` as the docs root (or point Mintlify at this repo and set the docs path to `docs/`).

## Source of truth

When docs and code disagree, prefer:

1. `app/Http/Controllers/Api/Claws/OnboardController.php` — canonical agent onboarding
2. `packages/agent-sdk/README.md` — CLI reference
3. `.env.production.example` — safe env var names (never copy real values)
4. `config/claws.php` — billing and feature flags

## Updating

After changing agent flows, update `agents/onboarding.mdx` and the onboard endpoint docs to stay aligned with `OnboardController.php`.
