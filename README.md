# WebMind QA Testing Suite

A collection of quality assurance artifacts and automated tests for WebMind, an AI-powered retrieval-augmented generation (RAG) application. The project includes Python and JavaScript unit tests, Playwright end-to-end suites, a Postman API collection, and manual QA documentation.

## Project contents

| Path | Description |
| --- | --- |
| `UnitTesting/Pytest/` | Python unit tests for shared utility functions |
| `UnitTesting/Jest/` | JavaScript unit tests for shared utility functions |
| `BusinessWorkflowAutomation/` | Python Playwright and pytest browser workflows |
| `Automation/` | JavaScript Playwright browser tests |
| `Postman/` | API test collection and environment template |
| `AI-Testing/` | AI testing suite notes |
| `ApplicationOverview.md` | Application and architecture overview |
| `TestCases.xlsx` | Manual test cases |
| `RegressionSuite.xlsx` | Regression test suite |
| `DefectReport.xlsx` | Defect tracking and analysis |
| `TestStrategy.pdf` | QA and test strategy |
| `ReleaseRecommendation.pdf` | Release readiness recommendation |

## Requirements

- Python 3.10 or later
- Node.js 18 or later
- Playwright Chromium browser
- A running WebMind application and a dedicated test account for browser tests

The browser suites default to the deployed WebMind URL; set `BASE_URL` to target a local or other authorized test instance.

## Run unit tests

### Python

```bash
python -m pip install -r UnitTesting/Pytest/requirements.txt
python -m pytest UnitTesting/Pytest/ -v
```

### JavaScript

```bash
cd UnitTesting/Jest
npm ci
npm test
```

## Run browser tests

Provide test-account settings locally using environment variables or a `.env` file in the relevant test project's directory. Do not commit credentials.

```env
BASE_URL=http://localhost:5173
TEST_USER_EMAIL=your-test-account@example.com
TEST_USER_PASSWORD=replace-with-your-test-account-password
TEST_USER_NAME=QA Tester
TEST_WEBSITE_URL=https://example.com
```

### Python Playwright suite

```bash
python -m pip install -r BusinessWorkflowAutomation/requirements.txt
python -m playwright install chromium
cd BusinessWorkflowAutomation
python -m pytest
```

Pytest is configured to write an HTML report to `BusinessWorkflowAutomation/reports/report.html`.

### JavaScript Playwright suite

```bash
cd Automation
npm ci
npx playwright install chromium
npx playwright test
```

Run the browser visibly with `npx playwright test --headed`, or select a suite with, for example, `npx playwright test tests/login.spec.js`. The HTML report is written under `Automation/reports/`.

## API tests

Import `Postman/API-Testing.postman_collection.json` into Postman. The accompanying environment file is a template; configure the URLs and test account for an authorized environment before running requests. Keep tokens and real passwords out of version control.

## Notes

- Browser tests may create or delete data in the configured application. Use a test environment and test account.
- Test outcomes depend on the target application's availability and configuration; the included reports are historical artifacts, not a guarantee of current results.
