# Tamil Transliteration Playwright Test Suite

[![CI](https://github.com/AK-29-Shay/tamil-transliteration-playwright-suite/actions/workflows/ci.yml/badge.svg)](https://github.com/AK-29-Shay/tamil-transliteration-playwright-suite/actions/workflows/ci.yml)
[![Playwright](https://img.shields.io/badge/Playwright-1.58-2EAD33?logo=playwright&logoColor=white)](https://playwright.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License: ISC](https://img.shields.io/badge/License-ISC-yellow.svg)](LICENSE)

Automated end-to-end **Playwright + TypeScript** test suite verifying Romanized Tamil (**Tanglish**) to **Tamil Unicode (`\u0B80–\u0BFF`)** transliteration on [tamil.changathi.com](https://tamil.changathi.com/).

## Problem Statement

Romanized Tamil input tools must handle everyday vocabulary, tense inflections, mixed English-Tamil ("code-mixed") sentences, punctuation, numbers, and colloquial slang reliably in real time. Manual regression testing across dozens of linguistic edge cases is slow and error-prone. This suite automates **35 structured test cases** covering positive functional, robustness/negative, and live UI update scenarios.

## Key Features & Test Coverage (35 Tests)

| Category | Test IDs | Count | What Is Verified |
| --- | --- | :---: | --- |
| **Positive Functional** | `Pos_Fun_0001` – `Pos_Fun_0024` | 24 | Greetings, present/past/future tenses, imperative requests, interrogatives, negation, plural nouns, slang, phone/number handling, mixed Tanglish-English clauses, and long multi-sentence paragraphs |
| **Negative / Robustness** | `Neg_Fun_0001` – `Neg_Fun_0010` | 10 | Heavy slang abbreviations, vowel omissions, technical jargon code-mixing, regional dialects, special characters/punctuation, elongated movie dialogue slang |
| **Real-Time UI** | `Pos_UI_0001` | 1 | Progressive keystroke updates, Tamil Unicode conversion on word completion, continuous multi-word input, and textarea editability |

## Tech Stack

- **Test Runner:** Playwright (`@playwright/test`)
- **Language:** TypeScript (strict mode, `noUnusedLocals`)
- **CI:** GitHub Actions (typecheck + Playwright test discovery on every push/PR; manual `workflow_dispatch` option for live E2E against `tamil.changathi.com`)

## Architecture

```mermaid
flowchart LR
    A[Playwright Test Runner] --> B[tests/tamil-transliteration.spec.ts]
    B --> C[Chromium Headless Browser]
    C --> D["tamil.changathi.com (#transliterateTextarea)"]
    D --> E["Unicode Range Assertion (U+0B80-U+0BFF)"]
    E --> F[List & HTML Reporter + Trace on Retry]
```

## Project Structure

```text
.
├── .github/workflows/ci.yml           # Typecheck, discovery check & optional live E2E
├── tests/
│   └── tamil-transliteration.spec.ts  # 35 Playwright E2E test cases
├── playwright.config.ts               # Test dir, retries, HTML reporter & trace config
├── tsconfig.json                      # Strict TypeScript checking
├── package.json                       # npm scripts & devDependencies
├── LICENSE                            # ISC License
└── README.md
```

## Setup & Installation

```bash
git clone https://github.com/AK-29-Shay/tamil-transliteration-playwright-suite.git
cd tamil-transliteration-playwright-suite
npm install
npx playwright install chromium
```

## Running Tests & Verification

```bash
# Type-check TypeScript sources
npm run typecheck

# List all discovered tests (offline check)
npm run test:list

# Execute all 35 E2E tests (requires internet access to tamil.changathi.com)
npm test

# Interactive UI mode or headed browser
npm run test:ui
npm run test:headed

# Open HTML report from last run
npm run report
```

## Author

- **Akshayan Ilankovan** — [GitHub (`AK-29-Shay`)](https://github.com/AK-29-Shay)
- Built originally as part of the SLIIT ITPM QA Automation module.

## Limitations & Notes

- Tests target the third-party site `tamil.changathi.com`; live execution depends on external availability and latency, so default CI validates strict TypeScript compilation and test discovery without flaking on third-party uptime. Trigger **Actions → CI → Run workflow (`run_live_e2e=true`)** for live runs.
- Negative/robustness scenarios (`Neg_Fun_0001`–`0010`) verify non-empty handled input without throwing runtime errors because colloquial/abbreviated transliteration output is non-deterministic on the target site.

## License

Licensed under the [ISC License](LICENSE).
