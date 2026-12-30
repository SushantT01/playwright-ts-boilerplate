# Playwright TypeScript Automation Boilerplate

![Playwright](https://img.shields.io/badge/Playwright-TypeScript-2EAD33?logo=playwright&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

A clean, reusable **Playwright (TypeScript)** template repository for web automation testing. It separates core framework mechanics—environment validation, fixtures, authentication state, and reporting—from project-specific Page Objects and test specs.

No demo app code is bundled, so you can clone it as a GitHub Template and start automating any web project in minutes.

---

## Folder Structure

```text
playwright-ts-boilerplate/
├── config/
│   ├── env.schema.ts               # Zod validation for required URLs & optional auth keys
│   └── environments/
│       └── .env.example            # Safe template committed to Git
├── src/
│   ├── api/
│   │   └── ApiClient.ts            # Reusable API client with optional Bearer token
│   ├── fixtures/
│   │   └── base.fixture.ts         # Injects ApiClient & future Page Objects into tests
│   └── pages/
│       └── BasePage.ts             # Shared navigation & assertion helpers
├── tests/
│   ├── setup/
│   │   └── auth.setup.ts           # Prepares reusable storageState before tests run
│   └── smoke/
│       └── starter.spec.ts         # Minimal @smoke check verifying BASE_URL loads
├── .gitignore
├── package.json
├── playwright.config.ts            # Multi-env loading, reporting, guest & auth projects
└── tsconfig.json
```

---

## Key Features

| Feature | How It Works | Why It Matters |
|---|---|---|
| **Multi-Environment Config** | `TEST_ENV=dev/staging` + `.env.local` override | Switch target URLs without changing code or committing secrets |
| **Fail-Fast Validation** | Zod schema in `config/env.schema.ts` | Catches missing or malformed `BASE_URL` values immediately |
| **Reusable Auth State** | `tests/setup/auth.setup.ts` → `test-results/.auth/user.json` | Authenticate once per run instead of repeating UI login in every test |
| **Guest Project Support** | `chromium-guest` runs `*.guest.spec.ts` without auth state | Cleanly separates unauthenticated / negative login tests |
| **Fixture-Based Injection** | `src/fixtures/base.fixture.ts` | Tests receive typed `api` and Page Objects without repetitive imports |
| **Rich Diagnostics** | Traces on first retry, screenshots/videos on failure, HTML + JUnit reports | Fast debugging locally and in CI |
| **Tag-Based Execution** | `@smoke` (and extensible tags) | Run quick sanity checks separately from full regression suites |

---

## Quick Start

### 1. Prerequisites
* Node.js 18+
* npm

### 2. Install & Configure
```bash
git clone [https://github.com/your-username/playwright-ts-boilerplate.git](https://github.com/your-username/playwright-ts-boilerplate.git)
cd playwright-ts-boilerplate
npm install
npx playwright install --with-deps chromium
cp config/environments/.env.example .env.local
```

Update `.env.local` (gitignored):
```env
BASE_URL=[https://example.com](https://example.com)
API_BASE_URL=
AUTH_USER=
AUTH_PASS=
AUTH_TOKEN=
```

### 3. Verify the Setup
```bash
npm run lint         # Type-check with tsc --noEmit
npm run test:smoke   # Run @smoke starter test
npm run report       # Open HTML report
```

---

## Available Scripts

| Command | Description |
|---|---|
| `npm test` | Run all tests across configured projects |
| `npm run test:dev` | Run with `TEST_ENV=dev` |
| `npm run test:staging` | Run with `TEST_ENV=staging` |
| `npm run test:smoke` | Run only `@smoke` tagged tests |
| `npm run test:ui` | Launch Playwright interactive UI mode |
| `npm run report` | Open the latest HTML test report |
| `npm run codegen` | Launch Playwright Codegen recorder |
| `npm run lint` | Run TypeScript type-checking |

---

## Using This Template for a New Project

1. Click **"Use this template"** on GitHub to create a new repository.
2. Copy `config/environments/.env.example` to `.env.local` and set `BASE_URL` (plus optional `API_BASE_URL` and auth variables).
3. Update `tests/setup/auth.setup.ts` with your project's login flow or token injection.
4. Add project-specific Page Objects in `src/pages/` (extending `BasePage`) and register them in `src/fixtures/base.fixture.ts`.
5. Write specs in `tests/` (`*.guest.spec.ts` for unauthenticated flows, standard `*.spec.ts` for authenticated flows).

---

## Security Notes

* Never commit `.env`, `.env.local`, real API keys, or generated `storageState` JSON files.
* `test-results/`, `playwright-report/`, and `.env*` secret files are excluded via `.gitignore`.

---

## License

MIT
