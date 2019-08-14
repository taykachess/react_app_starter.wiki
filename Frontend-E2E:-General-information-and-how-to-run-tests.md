# E2E Testing with Cypress.io

To make end-to-end tests for various test scenarios [Cypress.io](https://cypress.io) testing framework is used. Docs can be found at: [docs.cypress.io](https://docs.cypress.io)

## Folder structure

All files related to tests are located in `frontend/cypress/integration` folder. Tests folder structure mimics folder structrure of FE app (`frontend/src/modules/agent` vs `frontend/cypress/integration/agent`). Test files ends with `.spec.js` suffix. Main Cypress configuration file is located in `frontend/cypress.json`.
Many tests share same functionality. Because of the reusability `frontend/cypress/integration/_common_` folder exists. Following helpers are located in the folder:

- assertions: common test assertions, for example `assertCorrectUrl` or `assertElementIsVisible`
- scripts: common scripts that can be reused across tests, for example - `submitForm`, `fillInCorrectBankDetails` etc.
- variables:
  - selectors: DOM selectors for common elements
  - test-data: common data that can be used across tests, for example dummy form data, card details data etc.

## How to run tests

`cd` into `/frontend` and run following commands in console:

- Dashboard mode:
  `npm run cypress:open`

  - visual tests inside chrome browser
  - you can start all tests in one go or run individual tests
  - during development the currently running test is reloaded on file changes and started from scratch

- Headless mode:
  `npm run cypress:run`

  - this command records videos from tests (location: `frontend/cypress/videos`)
  - in case of failed test screenshots are taken (location: `frontend/cypress/screenshots`)

- Log test results to dashboard.cypress.io
  `npm run cypress:record`

## Testing scenarios

see [wiki page for test scenarios](https://github.com/HCInsuranceServices/RU_ONLINE/wiki/Frontend-E2E:-Testovaci-scenare)

## CI Integration

TBD - will be integrated in docker image, tests are planned to be run on push to `dev` branch and reported as failed builds in case of failed test in the github commit detail

## Useful links

* Cypress homepage: [Cypress.io](https://cypress.io)
* Tests dashboard: [dashboard.cypress.io](https://dashboard.cypress.io) (request @zadelak for access)
* Cypress plugins: [docs.cypress.io/plugins](https://docs.cypress.io/plugins/index.html)
* CI Setup: [docs.cypress.io](https://docs.cypress.io/guides/guides/continuous-integration.html#Setting-up-CI)
