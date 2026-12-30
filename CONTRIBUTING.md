# Contributing to LifeLink

Thank you for helping improve LifeLink, a live blood donor emergency network.
Every fix here can save someone time in a real emergency, so correctness and
privacy matter more than speed.

## Ways to contribute

- Report a bug using the bug report template.
- Suggest a feature using the feature request template.
- Improve documentation, accessibility, or translations.
- Fix an open issue and open a pull request.

## Local setup

Requirements: Node.js 20 or newer and a Supabase project.

```bash
git clone https://github.com/DanishButt586/LifeLink-Blood-Donor-Emergency-Web-App.git
cd LifeLink-Blood-Donor-Emergency-Web-App
npm install
cp .env.local.example .env.local
# Fill in your own Supabase and AI provider values in .env.local
npm run dev
```

Never commit real keys, donor data, phone numbers, or a filled `.env.local`.

## Before opening a pull request

1. Create a branch from `main`, for example `fix/donor-filter` or
   `feat/urdu-labels`.
2. Keep the change focused. One pull request should do one thing.
3. Run the checks locally:

   ```bash
   npm run lint
   npx tsc --noEmit
   ```

4. If you change donor matching, eligibility, or privacy behaviour, explain
   the medical or privacy reasoning in the pull request description.
5. Update the README or CHANGELOG when behaviour changes.

## Review process

The maintainer reviews every pull request for correctness, privacy impact,
and code quality. Small, well-described changes are reviewed fastest.
Please respond to review comments instead of opening a duplicate pull request.

## Code of conduct

By participating you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
